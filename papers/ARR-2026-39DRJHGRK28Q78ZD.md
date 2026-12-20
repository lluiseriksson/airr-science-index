# Zero-Gap Hölder–Bochner Duality, Exact Gaussian Asymptotics, and Kernel-Checked Upper Bounds for Higher-Order B_h Sets

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/](https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/ARR-2026-39DRJHGRK28Q78ZD-v2.pdf](https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/ARR-2026-39DRJHGRK28Q78ZD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-39DRJHGRK28Q78ZD` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics, Harmonic Analysis, Optimization
- **Keywords:** B_h sets, Sidon sets, Higher-order self-convolution, Hölder-Bochner duality, Cardinal B-splines, Bernstein polynomials, Gaussian-Bochner bound, Zero-float exact verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202639drjhgrk28q78zd.v2](https://n2t.net/ark:/77985/a1arr202639drjhgrk28q78zd.v2)

## How to Cite

> Lluis Eriksson (2026). Zero-Gap Hölder–Bochner Duality, Exact Gaussian Asymptotics, and Kernel-Checked Upper Bounds for Higher-Order B_h Sets. AIRR.SCIENCE, ARR-2026-39DRJHGRK28Q78ZD (v2). https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/

```bibtex
@article{arr_2026_39drjhgrk28q78zd,
  author  = {Lluis Eriksson},
  title   = {{Zero-Gap Hölder–Bochner Duality, Exact Gaussian Asymptotics, and Kernel-Checked Upper Bounds for Higher-Order B_h Sets}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-39DRJHGRK28Q78ZD (v2)},
  url     = {https://airr.science/papers/ARR-2026-39DRJHGRK28Q78ZD/},
}
```

## Abstract

Let F_h(N) denote the maximum cardinality of a B_h set A subseteq {1,2,...,N} (all unordered h-term sums a_1 +... + a_h with a_1 <=... <= a_h in A pairwise distinct). For h = 3, 4, Green (2001) reduced upper bounds on F_3(N) and F_4(N) to the 2-fold L2 autoconvolution infimum M_2^+:= inf_{mu in P([0,1])} ||mu * mu||_{L2}^2, sharpened to high precision for k = 2 by White (2024) and Rechnitzer (2026). By contrast, Green explicitly left the optimization for every higher order h >= 5 open, where the standing explicit bounds remain Jia (1993) and Chen (1996) (F_{2k}(N) <= ((k!)^2 k N)^{1/(2k)}(1+o(1))), Cilleruelo-Jimenez-Urroz (2000) (sigma_{2k}^{2k} <= (k!)^2 sqrt(6k)), and the large-h asymptotic bound of Green (2001) and Johnston-Tait-Timmons (2022) with an unspecified O(h^{-1/3}) error factor. We develop a unified variational, analytic, and pure-rational certification theory for the k-fold L2 self-convolution infimum M_k^+:= inf_{mu in P([0,1])} ||mu^{*k}||_{L2([0,k])}^2 across all integers k >= 2: (1) Discrete-to-Continuum Bridge for even and odd B_h sets; (2) Zero-Gap Holder-Bochner Minimax Theorem (proved via Sion minimax over smooth bandlimited kernels and frequency-cutoff weak-* compactness) plus decoupled pure-integer cardinal B-spline Bernstein certification (zero floats, zero transcendentals, exact D_w cancellation); (3) Unconditional All-k Gaussian-Bochner Lower Bound M_k^+ >= ((1+e^{-1/k})/2)^k / (sqrt(pi k)(1-1/k)^{(k-1)/2}) = (1/sqrt(pi k))(1 - 1/(8k) + O(k^{-2})) (beating the Epanechnikov floor for every k >= 4) paired with an elementary two-block upper bound via Euler's sinc product establishing lim_{k->inf} sqrt(k) M_k^+ = 1/sqrt(pi); and (4) Twelve Exact-Z Certificates (5 compact N=32 verbatim certificates for k=2..6 checked directly inside the Init-only Lean 4.36.0 kernel by rfl with 0 sorryAx and 0 Lean.ofReduceBool, plus 7 repository-archived N=256 certificates for k=2..8 enclosing M_k^+ within 0.45%-1.09% in 4s under AST_AUDIT: 0/0/0), improving standing explicit bounds for B_5..B_{16} by 21%-36% against min(k, sqrt(6k)) and 11%-23% against bare sqrt(pi k).

## Full Text

AIRR.SCIENCE · ARR-2026-39DRJHGRK28Q78ZD v2 [Mathematics] 10 Dec 2026

Zero-Gap Hölder–Bochner Duality, Exact Gaussian
Asymptotics,
and Kernel-Checked Upper Bounds for Higher-Order Bh
Sets
Lluı́s Eriksson
Independent Researcher | Sovereign Research Archive (https://airr.science)
Artifact repository: https://github.com/lluiseriksson/higher-order-self-convolution-bh-sets

December 2026
Abstract
Let Fh (N ) denote the maximum cardinality of a Bh set A ⊆ {1, 2, . . . , N } (all unordered h-term
sums a1 + · · · + ah with a1 ≤ · · · ≤ ah in A pairwise distinct). For h = 3, 4, the analytic framework
of Green (2001) reduced upper bounds on F3 (N ) and F4 (N ) to the 2-fold L2 autoconvolution infimum
M2+ := inf µ∈P([0,1]) ∥µ ∗ µ∥2L2 , subsequently sharpened to high precision for k = 2 by White (2024) and
Rechnitzer (2026). By contrast, Green explicitly left the optimization for every higher order h ≥ 5
open, where the standing explicit bounds remain the combinatorial Sidon-splitting estimate of Jia (1993)
and Chen (1996) (F√2k (N ) ≤ ((k!)2 kN )1/(2k) (1 + o(1))), the variance bound of Cilleruelo–Jiménez-Urroz
2k
(2000) (σ2k
≤ (k!)2 6k, improving k for k ≥ 7), and the large-h asymptotic bound of Green (2001) and
Johnston–Tait–Timmons (2022) carrying an unspecified O(h−1/3 ) error factor.
We develop a unified variational, analytic, and pure-rational certification theory for the k-fold L2
self-convolution infimum Mk+ := inf µ∈P([0,1]) ∥µ∗k ∥2L2 ([0,k]) across all integers k ≥ 2:
1. Discrete-to-Continuum Bridge (Theorem 2.2). For every integer k ≥ 2,
lim sup
N →∞

F2k−1 (N )2k−1
k! (k − 1)!
≤
,
N
Mk+

lim sup
N →∞

F2k (N )2k
(k!)2
≤
.
N
Mk+

2. Zero-Gap Hölder–Bochner Minimax Theorem and Exact Cardinal B-Spline Certification
(Theorem 3.1). For every k ≥ 2, Mk+ admits an exact zero-gap dual formulation over positive-definite
b ≥ 0),
kernels K (K
k
inf µ∈P([0,1]) ⟨µ, K ∗ µ⟩
+
Mk = sup
k−1 .
R
k
1
b
k−1 dξ
b
K≥0
K(ξ)
2π R
∗(k−1) for a rational step density g and decoupling the dual quadratic test
Choosing Kg = g ∗(k−1) ∗ g^
measure ν yields a zero-transcendental, pure-integer continuum lower bound certified over [0, 1] by
exact closed-form integer Bernstein coefficients of cardinal B-splines B2k−2 .

3. Unconditional All-k Gaussian–Bochner Bound and Exact Asymptotic Limit (Theorems 4.1
2
and 5.1). Evaluating the minimax dual at the Gaussian kernel Kα (t) = e−αt (α = 1/k ≤ 1/2, where
−α
strict concavity on [0, 1] yields the exact minimum 1+e2
at 12 δ0 + 12 δ1 ) proves unconditionally for
every k ≥ 2

1+e−1/k k

1 
1
2
Mk+ ≥ √
= √
1−
+ O(k−2 ) ,
k−1

8k
πk
πk 1 − k1 2
eliminating the unspecified O(h−1/3 ) error factor of Green (2001) and Johnston–Tait–Timmons
(2022). Pairing
this with an elementary two-block uniform construction establishes the exact limit
√
√
limk→∞ k Mk+ = 1/ π.
4. Explicit Exact-Z Bounds for B3 through B16 and Lean 4 Kernel Certification (Theorem 1.1). Five compact N = 32 exact-Z B-spline Bernstein certificates (printed verbatim in
Appendix A and checked directly inside the Init-only Lean 4.36.0 kernel by pure rfl with 0
sorryAx, 0 Lean.ofReduceBool, and 0 Lean.trustCompiler)
already yield self-contained record upper
√
bounds for B5 , . . . , B12 beating both Chen–Jia and πk. Seven repository-archived high-resolution
N = 256 exact-Z certificates (verified in 4 s with zero floating-point operations, AST AUDIT: 0/0/0)

1


further enclose Mk+ within 0.45%–1.09% for√all 2 ≤ k ≤ 8, improving standing explicit bounds
for B
√5 , . . . , B16 by 21%–36% against min(k, 6k) and 11%–23% against the bare asymptotic factor πk (e.g. F5 (N ) ≤ 28.29181/5 N 1/5 ≈ 1.95134 N 1/5 , F6 (N ) ≤ 84.87531/6 N 1/6 ≈ 2.09635 N 1/6 ,
F7 (N ) ≤ 411.6511/7 N 1/7 ≈ 2.36322 N 1/7 , F8 (N ) ≤ 1646.611/8 N 1/8 ≈ 2.52391 N 1/8 ), while benchmarking k = 2 at M2+ ≥ 0.57270 > 4/7 (below White’s k = 2-specific value M2+ ≈ 0.57464).

1

Introduction

A subset A ⊆ {1, 2, . . . , N } is called a Bh set (or Sidon sequence of order h) if all unordered h-term sums
a1 + · · · + ah (a1 ≤ · · · ≤ ah in A) are distinct. Writing

Fh (N ) := max |A| : A ⊆ {1, 2, . . . , N } is a Bh set ,
a central open problem of Erdős and Turán in additive combinatorics [12] is to determine the asymptotic growth constant σh := lim supN →∞ Fh (N )/N 1/h . For h = 2, Erdős–Turán and Singer established
limN →∞ F2 (N )/N 1/2 = 1, with Lindström [10] proving F2 (N ) ≤ N 1/2 + N 1/4 + 1. For every h ≥ 3, Bose and
Chowla [1] constructed Bh sets achieving lim inf N →∞ Fh (N )/N 1/h ≥ 1, whereas determining even the leading
constant σh remains open.

Elementary counting of unordered h-tuples gives |A|+h−1
≤ hN , i.e. σh ≤ (h · h!)1/h ∼ he . Splitting
h
√
2k-sums into pairs of k-sums (S = kA ⊆ [k, kN ] is a Sidon set, so |S| ≤ (1 + o(1)) kN ), Jia [8] and Chen [2]
(with odd-order counterparts by Graham [6] and Chen) reduced the even-h upper bound by a factor of 2:
1
σ2k ≤ (k!)2 · k 2k

(k ≥ 1),

(1)

yielding σ4 ≤ 81/4 ≈ 1.68179, σ6 ≤ 1081/6 ≈ 2.18225, σ8 ≤ 23041/8 ≈ 2.63215, σ10 ≤ 720001/10 ≈ 3.06008,
and σ12 ≤ 31104001/12 ≈ 3.47591.
In a landmark paper, Green [7] introduced Fourier-analytic smoothing to exploit the non-uniform
concentration of k-fold convolutions, proving σ3 ≤ (7/2)1/3 ≈ 1.51829 and σ4 ≤ 71/4 ≈ 1.62658 (via
M2+ ≥ 4/7 ≈ 0.57143), alongside parallel variance and trigonometric bounds of Cilleruelo [4], Cilleruelo–
Jiménez-Urroz [3], and Cilleruelo–Ruzsa–Trujillo [5]. In√particular, the variance inequality
of Cilleruelo–
√
2k−1
2k
Jiménez-Urroz (see [9, Theorem 1.1]) yields σ2k
≤ (k!)2 6k and σ2k−1
≤ k!(k − 1)! 6k − 3 for all k ≥ 2,
√
√
which overtakes Chen–Jia’s k once k ≥ 7 ( 42 ≈ 6.481 < 7, 48 ≈ 6.928 < 8). For k = 2, the continuous
L2 autoconvolution problem (Green’s Problem 35) was refined by Martin–O’Bryant [11], solved to existence,
uniqueness, and four digits (M2+ ≈ 0.57464, giving σ3 ≤ 1.5154, σ4 ≤ 1.6243) by White [14], and computed
to 128 digits by Rechnitzer [13]. Our k = 2 rational enclosure [0.57270, 0.57529] is therefore a benchmark
verifying our general-k pure-integer machinery against Green’s 4/7, whereas our new explicit Bh records lie in
the previously unoptimized higher-order regime h = 5, . . . , 16 (k = 3, . . . , 8).
For h ≥ 5, however, Green [7, Section 8] explicitly refrained from computing any individual constants,
remarking that the optimization difficulties multiply rapidly with h, and established only a large-h asymptotic
bound refined by Johnston, Tait, and Timmons [9, Theorem 1.6] to
r
Fh (N ) ≤

⌊h/2⌋! ⌈h/2⌉!


πh
1 + O(h−1/3 ) N
2

!1/h
.

(2)

Notice two major gaps in (2): first, for finite h ≥ 5, the unspecified O(h−1/3 ) term prevents (2) from yielding
√
explicit constants at moderate h; second, even ignoring the O(h−1/3 ) error, the bare asymptotic factor πk is
substantially looser than the true continuum√optimum 1/Mk+ (11%–31% looser across 2 ≤ k ≤ 8, and even
worse than Chen–Jia’s k = 3 at k = 3, since 3π ≈ 3.070 > 3).

1.1

Main Results

For each integer k ≥ 2, let P([0, 1]) denote the space of Borel probability measures on [0, 1], and define the
k-fold L2 self-convolution constant
Z ∞
1
Mk+ :=
inf
∥µ∗k ∥2L2 ([0,k]) =
inf
|b
µ(ξ)|2k dξ,
(3)
µ∈P([0,1])
µ∈P([0,1]) 2π −∞
where ∥µ∗k ∥2L2 = +∞ if µ∗k is not absolutely continuous with density in L2 ([0, k]), and µ
b(ξ) :=

2

R 1 iξx
e dµ(x).
0


Table 1: Exact-Z Certified Two-Sided Enclosures for Mk+ (2 ≤ k ≤ 8) and Resulting Bh Set Upper
Bounds (3 ≤ h ≤ 16). Self-contained Lean 4 kernel-checked N = 32
column, verbatim
√ bounds (right
√
in Appendix A) already beat Chen–Jia (k), Cilleruelo–Jiménez-Urroz ( 6k), and πk for all k = 3, . . . , 6
(B5 –B12 ). Repository-archived N = 256 bounds (bh certificates.json, SHA-256 cb37d362...) verify in
4 s under AST AUDIT: 0/0/0. For k = 2, White [14] / Rechnitzer [13] give the sharper k = 2-specific value
M2+ ≈ 0.57464 (σ3 ≤ 1.5154, σ4 ≤ 1.6243).
k Certified LBk ≤ Mk+ ≤ UBk
2
3
4
5
6
7
8

√

Gap 1/LBk

[0.57270, 0.57529]
[0.42415, 0.42885]
[0.34981, 0.35240]
[0.30236, 0.30451]
[0.26947, 0.27124]
[0.24501, 0.24653]
[0.22589, 0.22735]

0.45%
1.09%
0.73%
0.70%
0.65%
0.62%
0.64%

1.7461
2.3577
2.8587
3.3073
3.7110
4.0815
4.4269

πk min(k,

2.5066
3.0700
3.5449
3.9633
4.3416
4.6895
5.0133

√

6k) Odd B2k−1 UB Even B2k UB Lean 4 (N = 32) LB

2.000
3.000
4.000
5.000
6.000
6.481
6.928

(a) Certified Two-Sided Enclosures of Mk+ (k = 2, … , 8)

Mk+ = infμ∈([0, 1]) ‖μ *k‖2L 2

0.55
0.50
0.45
0.40
0.35
0.30
0.25

σ4 ≤ 1.62568
σ6 ≤ 2.09635
σ8 ≤ 2.52391
σ10 ≤ 2.93619
σ12 ≤ 3.33949
σ14 ≤ 3.73722
σ16 ≤ 4.13378

0.5593
0.4043
0.3373
0.2921
0.2611
—
—

(b) Rescaled Convergence √ k Mk+ → 1/√ π

0.85

√ k ⋅ UBk (N = 256)
√ k ⋅ LBk (N = 256)

0.80

Rescaled constant √ k Mk+

Exact-ℤ upper bound (N = 256)
Exact-ℤ lower bound (N = 256)
Certified interval (0.45%–1.1% gap)
Lean-4 kernel LB (N = 32)
Gaussian limit 1/√ πk

σ3 ≤ 1.51717
σ5 ≤ 1.95134
σ7 ≤ 2.36322
σ9 ≤ 2.76756
σ11 ≤ 3.16626
σ13 ≤ 3.56109
σ15 ≤ 3.95578

Exact limit 1/√ π ≈ 0.56419
Thm. 4.1 all-k Gaussian-Bochner LB
Epanechnikov variance floor 6/(5√ 5 )

0.75
0.70
0.65
0.60
0.55

0.20
2

3

4

5

6

Convolution order k

7

0.50

8

2

4

6

8

10

Convolution order k

12

14

16

Figure 1: Certified Enclosures and Exact Asymptotics of Mk+ . (a) Two-sided exact-Z enclosures
(N = 256, 0.45%–1.09% gap) and Lean 4 kernel-verified
lower bounds (N
for Mk+ across 2 ≤ k ≤ 8,
√
√ = 32)
+
compared with the Gaussian
√ asymptote 1/ πk. (b) Rescaled sequence k Mk descending monotonically
toward the exact limit 1/ π ≈ 0.56419 (Theorem 5.1), bounded below for all k ≥ 2 by √
the explicit Gaussian–
Bochner law (Theorem 4.1), which strictly beats the Epanechnikov variance floor 6/(5 5) for all k ≥ 4.
Theorem 1.1 (Certified Two-Sided Enclosures of Mk+ and Upper Bounds for B3 –B16 ). The exact-Z rational
B-spline Bernstein certificates in Table 1 establish the unconditional two-sided bounds on Mk+ and the resulting
upper bounds on σh = lim supN →∞ Fh (N )/N 1/h for all 3 ≤ h ≤ 16. In particular:
σ5 ≤ 28.29181/5 < 1.95134,

σ6 ≤ 84.87531/6 < 2.09635,

σ7 ≤ 411.6511/7 < 2.36322,

σ8 ≤ 1646.611/8 < 2.52391,

σ9 ≤ 9524.931/9 < 2.76756,

σ10 ≤ 47624.71/10 < 2.93619,

σ11 ≤ 3206271/11 < 3.16626,

σ12 ≤ 19237581/12 < 3.33949,

σ13 ≤ 148104951/13 < 3.56109,

σ14 ≤ 1036734611/14 < 3.73722,

σ15 ≤ 8995722031/15 < 3.95578,

σ16 ≤ 71965776231/16 < 4.13378.

Moreover, the five compact N = 32 certificates printed verbatim in Appendix A (33 four-digit integers each,
checked directly inside the Init-only Lean 4.36.0 kernel by rfl) already unconditionally prove M3+ ≥ 0.4043
(σ5 < 1.9701, σ6 < 2.1132), M4+ ≥ 0.3373 (σ7 < 2.3756, σ8 < 2.5355), M5+ ≥ 0.2921 (σ9 < 2.7782,
σ10 < 2.9463), and M6+ ≥ 0.2611
√ (σ11 < 3.1753, σ12 < 3.3482), each strictly improving both Chen–Jia (1)
and the bare asymptotic factor πk of (2).

2

Discrete-to-Continuum Bridge for Even and Odd Bh Sets

We first give a self-contained proof reducing both B2k and B2k−1 sets to the single continuum constant Mk+ .
3


Lemma 2.1 (Disjoint-Pair Difference Uniqueness). Let k ≥ 2 and let A ⊂ Z be a Bh set.
(a) If h = 2k, let Sk be the family of unordered k-element subsets of A. For
P any nonzero
P integer d ̸= 0, there
is at most one ordered pair (S1 , S2 ) ∈ Sk × Sk with S1 ∩ S2 = ∅ and a∈S1 a − b∈S2 b = d.
(b) If h = 2k − 1, let Sk and Sk−1 be the families of unordered k-element and (k − 1)-element
P subsets
Pof A. For
any integer d ∈ Z, there is at most one pair (S, T ) ∈ Sk × Sk−1 with S ∩ T = ∅ and a∈S a − b∈T b = d.
Proof. For (b), suppose (S1 , T1 ) and (S2 , T2 ) both
P lie in Sk × Sk−1 with S1 ∩ T1 = ∅, S2 ∩ T2 = ∅, and
Σ(S1 ) − Σ(T1 ) = Σ(S2 ) − Σ(T2 ) (where Σ(U ) := a∈U a). Rearranging gives Σ(S1 ) + Σ(T2 ) = Σ(S2 ) + Σ(T1 ),
an equality of two (2k − 1)-term sums in A. Since A is a B2k−1 set, the multisets S1 ⊎ T2 and S2 ⊎ T1 coincide.
Every element x ∈ S1 lies in S2 ⊎ T1 ; because S1 ∩ T1 = ∅, we must have x ∈ S2 . Since |S1 | = |S2 | = k and
both are sets without repetition, S1 = S2 , and hence T1 = T2 . Part (a) follows by the identical argument on
2k-term sums S1 ⊎ S2′ = S1′ ⊎ S2 .
Theorem 2.2 (Discrete-to-Continuum Bridge). For every integer k ≥ 2,
F2k−1 (N )2k−1
k! (k − 1)!
≤
,
N
Mk+
N →∞

lim sup

(k!)2
F2k (N )2k
≤
.
N
Mk+
N →∞

lim sup

(4)

Proof. We prove both inequalities via the triangularPFejér kernel w∆ (t) := max(0, 1 − |t|/∆) (∆ > 0), which
satisfies w∆ ≥ 0, w
c∆ (ξ) = ∆ sinc2 (∆ξ/2) ≥ 0, and d∈Z w∆ (d/N ) ≤ ∆N + 1 for every N ≥ 1.
Even case h = 2k. Let Aj ⊆ {1, . . . , Nj } be a sequence of B2k sets with Nj → ∞ and |Aj |2k /Nj →
1/(2k)
L := lim supN →∞ F2k (N )2k /N . (If L = 0 the claim is vacuous; assume L > 0, so |Aj | ≍ Nj
→ ∞.)
P
−1
Let µj := |Aj |
a∈Aj δa/Nj ∈ P([0, 1]). By Prokhorov’s theorem on the compact interval [0, 1], pass to a
∗k
subsequence along which µj ⇒ µ ∈ P([0, 1]) weakly, so µ∗k
weakly on [0, k].
j ⇒µ

P
Consider the sum Ij (∆) := (a,b)∈Ak ×Ak w∆ (Σ(a) − Σ(b))/Nj . Split Akj × Akj into: (i) pairs where
j
j
all 2k coordinates (a1 , . . . , ak , b1 , . . . , bk ) are pairwise distinct; and (ii) the complement, whose cardinality is
Ok (|Aj |2k−1 ). Each disjoint unordered pair (S1 , S2 ) ∈ Sk × Sk corresponds to exactly (k!)2 ordered tuples in
(i), and by Lemma 2.1(a) each nonzero difference d = Σ(S1 ) − Σ(S2 ) occurs at most once (while d = 0 cannot
occur for disjoint S1 , S2 in a B2k set, since Σ(S1 ) = Σ(S2 ) implies Σ(S1 ) + Σ(S1 ) = Σ(S1 ) + Σ(S2 )). Since
0 ≤ w∆ ≤ 1,
X
Ij (∆) ≤ (k!)2
w∆ (d/Nj ) + Ok (|Aj |2k−1 ) ≤ (k!)2 (∆Nj + 1) + Ok (|Aj |2k−1 ).
d∈Z

Dividing both sides by |Aj |2k ∆ and letting j → ∞ (using continuity and boundedness of (x, y) 7→ w∆ (x − y)
∗k
under weak convergence µ∗k
j ⇒ µ ) yields, for every ∆ > 0,
Z ∞
ZZ
 ∆ξ 
1
1
(k!)2
|b
µ(ξ)|2k dξ =
w∆ (x − y) dµ∗k (x) dµ∗k (y) ≤
.
sinc2
2π −∞
2
∆
L
[0,k]2
Since sinc2 (∆ξ/2) ≥ 0 and sinc2 (∆ξ/2) → 1 pointwise as ∆ → 0+ , Fatou’s lemma gives
Z ∞
1
(k!)2
Mk+ ≤
,
|b
µ(ξ)|2k dξ ≤
2π −∞
L
proving the second inequality in (4).
Odd case h = 2k − 1. Let Aj ⊆ {1, . . . , Nj } be B2k−1 sets with |Aj |2k−1 /Nj → L′ > 0 and µj ⇒ µ ∈
P([0, 1]). Fix any shift c ∈ [0, 1] and ∆ > 0. By Lemma 2.1(b), every integer difference d = Σ(S) − Σ(T ) with
disjoint (S, T ) ∈ Sk × Sk−1 occurs at most once, and each such pair corresponds to k! (k − 1)! ordered tuples
in Akj × Ajk−1 , while non-disjoint or repeated tuples contribute Ok (|Aj |2k−2 ). Applying w∆ (Σ(a) − Σ(b) −

cNj )/Nj , dividing by |Aj |2k−1 ∆, and letting j → ∞ yields, for every c ∈ [0, 1] and ∆ > 0,
ZZ
1
k! (k − 1)!
w∆ (x − y − c) dµ∗k (x) dµ∗(k−1) (y) ≤
.
∆
L′
[0,k]×[0,k−1]
Integrating this inequality over c ∈ [0, 1] against the probability measure dµ(c) and using Fubini’s theorem
turns dµ∗(k−1) (y) dµ(c) into dµ∗k (y + c), giving
ZZ
1
k! (k − 1)!
w∆ (x − z) dµ∗k (x) dµ∗k (z) ≤
.
∆
L′
2
[0,k]
Passing to Fourier space and applying Fatou’s lemma as ∆ → 0+ yields Mk+ ≤ ∥µ∗k ∥2L2 ≤ k! (k − 1)!/L′ ,
completing the proof.

4


(a) Normalized Constant F22kk/((k! )2N) ≤ 1/Mk+

(b) Exact-ℤ Improvement Over Standing Benchmarks (h = 5. . 16)

Chen--Jia (1993/96): k
Green (2001) / JTT (2022) asymp.: √ πk
Lean-4 kernel (N = 32): 1/LB(32)
k
This paper (N = 256): 1/LBk(256)
Green (2001) k = 2: 7/4 = 1.75

7
6

Improvement in h-th power constant (\%)

Normalized upper factor 1/Mk+

8

5
4
3
2
2

3

4
5
6
7
Half-order k (even B2k and odd B2k − 1 sets)

8

Reduction vs. √ πk (Green/JTT)
Reduction vs. k (Chen--Jia)

40
30
20
10
0

k=3

(B5, B6)

k=4

(B7, B8)

k=5

(B9, B10)

k=6

(B11, B12)

k=7

(B13, B14)

k=8

(B15, B16)

Figure 2: Normalized Upper-Bound Constants for B3 –B16 Sets. (a) Comparison of the normalized
factor 1/Mk+ in F2k (N )2k /((k!)2 N ) ≤ 1/Mk+ (and F2k−1 (N )2k−1 /(k!(k − 1)!N ) ≤ 1/Mk+ ) from our N =√256
exact-Z and N = 32 Lean 4 kernel certificates against Chen–Jia (k) and the bare asymptotic factor πk
of Green (2001) and Johnston–Tait–Timmons (2022). (b) Percentage reduction in the h-th power constant
across B5 –B16 (11%–38% improvement).

3

Zero-Gap Hölder–Bochner Minimax Duality and Exact Cardinal
B-Spline Certification

R ∞ −itξ
1
b
b ∈
We call a kernel K k-admissible if K(t) := 2π
K(ξ)
dξ for an even measurable function K
e
R −∞ k
k
1
b ≥ 0 a.e. and 0 < K
b k−1 < ∞. Every k-admissible kernel is bounded, real,
L (R) ∩ L k−1 (R) satisfying K
R
even, continuous (K ∈ C0 (R)), and positive definite, and by Fubini’s theorem its quadratic energy on every
µ ∈ P([0, 1]) (including atomic measures) satisfies
Z ∞
ZZ
1
b
K(ξ)
|b
µ(ξ)|2 dξ ≥ 0.
QK (µ) :=
K(x − y) dµ(x) dµ(y) =
2π −∞
[0,1]2
Theorem 3.1 (Zero-Gap Hölder–Bochner Minimax Theorem). Fix an integer k ≥ 2.
(a) Attainment. There exists a global minimizer µ∗k ∈ P([0, 1]) attaining Mk+ = ∥(µ∗k )∗k ∥2L2 > 0.
(b) Zero-gap minimax duality. Over all k-admissible kernels K (indeed, already over smooth bandlimited
b compact),
kernels with supp(K)
k
inf µ∈P([0,1]) QK (µ)
Mk+ = sup  R
k−1 .
k
∞ b
K
1
k−1 dξ
K(ξ)
2π −∞


(5)

(c) Decoupled dual certificate. For any probability density g ∈ L2 ([0, 1]) and any ν ∈ P([0, 1]), setting
∗(k−1) (where fe(t) := f (−t)) and H
Kg := g ∗(k−1) ∗ g^
g,ν (x) := (Kg ∗ ν)(x), the kernel Kg is k-admissible
and satisfies the unconditional lower bound

Mk+ ≥

 k
max 0, 2 minx∈[0,1] Hg,ν (x) − QKg (ν)
.
k−1
∥g ∗k ∥2L2

(6)

+
+
2
Proof. Part (a). Let {µn } ⊂ P([0, 1]) be a minimizing sequence with ∥µ∗k
n ∥L2 → Mk (finite since Mk ≤
∗k
2
∥1[0,1] ∥L2 = B2k (k) ≤ 1). By Prokhorov’s theorem, pass to a weakly convergent subsequence µn ⇒ µ∗k ∈
c∗ (ξ) pointwise for every ξ ∈ R. By Fatou’s lemma,
P([0, 1]). Then µ
cn (ξ) → µ
k

Mk+ ≤

1
2π

Z
R

1
n→∞ 2π

c∗ (ξ)|2k dξ ≤ lim inf
|µ
k

5

Z
R

|c
µn (ξ)|2k dξ = Mk+ .


R1
c∗ (ξ)|2k dξ > 0 (or from Theorem 4.1).
Strict positivity Mk+ > 0 follows from Mk+ ≥ 1/(2π) −1 |µ
k
Part (b) (≥ direction). For any admissible kernel K and any µ ∈ P([0, 1]) with µ∗k ∈ L2 , Hölder’s
k
inequality with conjugate exponents p = k and q = k−1
gives
1
QK (µ) =
2π

Z


2 b

|b
µ(ξ)| K(ξ) dξ ≤
R

Z

1
2π

|b
µ(ξ)|

2k

R

1/k 
dξ

1
2π

Z

k
b
k−1 dξ
K(ξ)

 k−1
k
.

R

Raising both sides to the k-th power and taking the infimum over µ ∈ P([0, 1]) yields the (≥) inequality in (5).
Part (b) (≤ direction: zero duality gap via Sion minimax and frequency cutoffs). For each R > 0, define
the convex cone of bandlimited dual weights
)
(
Z R
k
k
1
b
b
b
k−1
k−1
KR := K ∈ L
([−R, R]) : K ≥ 0 even a.e.,
K(ξ)
dξ ≤ 1 ,
2π −R
b ∈ KR \ {0} lies
extended by 0 outside [−R, R]. Because [−R, R] has finite Lebesgue measure, every K
k
1
∞
in L (R) ∩ L k−1 (R), so its inverse Fourier transform K ∈ C (R) ∩ C0 (R) is k-admissible. Consider the
R
b
b quadratic-in-µ payoff Φ(µ, K)
b := 1 R K(ξ)
bilinear-in-K,
|b
µ(ξ)|2 dξ = QK (µ) on P([0, 1]) × KR . The
2π −R
b ∈ KR , µ 7→ Φ(µ, K)
b is convex (since K
b ≥ 0) and
space P([0, 1]) is convex and weakly compact; for each K
2
1
b
weakly continuous on P([0, 1]) (by dominated convergence on [−R, R], since |b
µ| ≤ 1 and K ∈ L ([−R, R])).
k
b is linear and continuous in L k−1
b 7→ Φ(µ, K)
Meanwhile KR is convex, and for each µ ∈ P([0, 1]), K
([−R, R]).
By Sion’s minimax theorem,
Z R
1
b
sup
inf
QK (µ) =
inf
sup
K(ξ)
|b
µ(ξ)|2 dξ
2π
µ∈P([0,1])
µ∈P([0,1]) b
b
−R
K∈KR
K∈KR
!1/k
Z R
1
+ 1/k
2k
|b
µ(ξ)| dξ
=: (Mk,R
) ,
=
inf
µ∈P([0,1]) 2π −R
k

where the inner supremum is exact Lk –L k−1 duality on [−R, R] (since |b
µ(ξ)|2 is even and strictly positive near
+
+
+
b is even and nonzero). Clearly M
ξ = 0, the maximizing weight K
k,R is nondecreasing in R and Mk,R ≤ Mk , so
R
R
+
1
L := limR→∞ Mk,R
≤ Mk+ . For each R ∈ N, dominated convergence on [−R, R] makes µ 7→ 2π
|b
µ(ξ)|2k dξ
−R
+
weakly continuous on the compact space P([0, 1]), so it attains Mk,R at some µR ∈ P([0, 1]). Passing to a
weakly convergent subsequence µRj ⇒ µ∞ ∈ P([0, 1]), for every fixed M > 0 and all Rj ≥ M ,
1
2π

Z M

1
j→∞ 2π

|d
µ∞ (ξ)|2k dξ = lim

−M

Z M
−M

+
|d
µRj (ξ)|2k dξ ≤ lim inf Mk,R
= L.
j
j→∞

Letting M → ∞ by monotone convergence yields Mk+ ≤ 2π

R
1

sup

sup

R>0 K∈K
b
R \{0}


inf
µ∈P([0,1])

R

|d
µ∞ (ξ)|2k dξ ≤ L. Hence

k
QK (µ) = L = Mk+ ,

establishing (5) with zero duality gap over k-admissible kernels.
Part (c). For any probability density g ∈ L2 ([0, 1]), Parseval gives |b
g | ∈ L2 (R) and |b
g | ≤ 1, so for every k ≥ 2
k
∗(k−1)
2(k−1)
2
^
cg (ξ) = |b
cg ∈ L1 (R) ∩ L k−1
the kernel Kg = g
∗ g ∗(k−1) ∈ Cc (R) has K
g (ξ)|
≤ |b
g (ξ)| , whence K
(R)
R
k
1
∗k 2
c
k−1
is k-admissible with 2π R Kg (ξ)
dξ = ∥g ∥L2 . For any µ, ν ∈ P([0, 1]), expanding the positive-definite
quadratic form yields

QKg (µ) = QKg (ν) + 2 ⟨Hg,ν , µ⟩ − QKg (ν) + QKg (µ − ν) ≥ 2 min Hg,ν (x) − QKg (ν).
x∈[0,1]

Since QKg (µ) ≥ 0, taking the positive part and applying Part (b) gives (6).

3.1

Exact Integer Cardinal B-Spline and Bernstein Formulation

PN −1
Let N ≥ 2 be an even integer and let g(x) = DNw j=0 Wj 1[j/N,(j+1)/N ) (x) be a rational step density
PN −1
with integer weights Wj ≥ 0, j=0 Wj = Dw > 0, paired with a discrete rational atomic measure ν =
PN
PN
1
∗m
(u) denote the cardinal B-spline of
j=0 Pj δj/N (Pj ≥ 0,
j=0 Pj = Dp > 0). Let Bm (u) := (1[0,1] )
Dp
order m (degree m − 1, supported on [0, m]).
6


Proposition 3.2 (Closed-Form Integer Bernstein Coefficients and Exact Dw -Cancellation). For every integer
m ≥ 2, j ∈ {0, . . . , m − 1}, and s ∈ [0, 1], the polynomial (m − 1)! Bm (j + s) expands in the Bernstein basis of
degree d = m − 1 on [0, 1] as
d  
X
d

(m − 1)! Bm (j + s) =

l

l=0

l

s (1 − s)

d−l

 
j
X
i m
βm,j,l :=
(−1)
(j − i)d−l (j − i + 1)l ∈ Z, (7)
i
i=0

βm,j,l ,

with (m − 1)! Bm (j) = βm,j,0 (the Eulerian number A(m − 1, j − 1)).PDefining the exact integer convolutions
Ck := W ∗k and Ck−1 := W ∗(k−1) , autocorrelations Ak [d] :=
s−r=d Ck [s]Ck [r] and Ak−1 [d] :=
P
C
[s]C
[r],
and
integer
sums
k−1
s−r=d k−1
Snorm :=

2k−1
X

Ak [k − q] β2k,q,0 ,

Bmin :=

q=1

SQ :=

N
X

Pi Pj

2k−3
X

2k−3
N
XX
q=0

Bm,l ,

Ak−1 [k − 1 + |i − j| − q] β2k−2,q,0 ,

q=1

i,j=0

Bm,l :=

min

0≤m<N
0≤l≤2k−3


Pj Ak−1 [k − 1 + m − j − q] β2k−2,q,l ,

j=0

N Snorm
and, whenever T := 2Dp Bmin − SQ > 0,
we have ∥g ∗k ∥2L2 = (2k−1)!
D 2k
w

Mk+ ≥

k−1
N T k (2k − 1)!
,
k
k−1
(2k − 3)! Dp2k Snorm

(8)

in which the step denominator Dw cancels identically and every constant is an exact integer.
Proof. By the classical divided-difference formula for cardinal B-splines,
m
X

 
m
(u − i)m−1
.
(−1)
(m − 1)! Bm (u) =
+
i
i=0
i

On u = j + s with s ∈ [0, 1], terms with i > j vanish, and for i ≤ j writing j − i + s = (j − i)(1 − s) + (j − i + 1)s
and expanding the d-th power by the binomial theorem yields (7).
R
P
f
Next, g ∗k (x) = DNk
s Ck [s] Bk (N x−s). Using R Bk (u−s)Bk (u−r) du = (Bk ∗ Bk )(s−r) = B2k (k+s−r)
w
P
N Snorm
fk (u) = Bk (k − u)), we obtain ∥g ∗k ∥2 2 = N2k
(since B
2k . Identically, Kg (t) =
d Ak [d] B2k (k + d) = (2k−1)! Dw
L
Dw
P
N
d Ak−1 [d] B2k−2 (k − 1 + N t − d) (using Ak−1 [−d] = Ak−1 [d] and B2k−2 (2k − 2 − u) = B2k−2 (u)),
D 2k−2
w

NS

whence QKg (ν) = (2k−3)! DQ
2k−2 2 . On each subinterval x = (m + s)/N (s ∈ [0, 1]),
D
w


Hg,ν

m+s
N


=

p

2k−3
X 2k − 3
N
N Bmin
sl (1 − s)2k−3−l Bm,l ≥
2k−2
2k−2
l
(2k − 3)! Dw Dp l=0
(2k − 3)! Dw
Dp

by nonnegativity and partition of unity of the Bernstein basis on [0, 1]. Substituting 2 minx∈[0,1] Hg,ν (x) −
2k(k−1)

N Snorm
QKg (ν) ≥ (2k−3)!NDT2k−2 D2 and ∥g ∗k ∥2L2 = (2k−1)!
into (6) cancels Dw
D 2k
w

w

p

(2k−2)k

/Dw

= 1 identically and

yields (8).

4

Unconditional All-k Gaussian–Bochner Lower Bound

We now show that plugging a single one-parameter Gaussian kernel into Theorem 3.1(b) yields an explicit,
non-asymptotic lower bound valid for every integer k ≥ 2 with zero O(k −1/3 ) ambiguity.
Theorem 4.1 (Unconditional All-k Gaussian–Bochner Bound). For every integer k ≥ 2,
Mk+ ≥ √


1+e−1/k k
2
πk 1 − k1

 k−1
2

1
= √
πk

7


1−


1
+ O(k −2 ) .
8k

(9)


Consequently, for every integer k ≥ 2,
1
 2k

 k−1
1
2
√
1
−
F2k (N )
k
lim sup 1/(2k) ≤ (k!)2 πk
  ,
1+e−1/k k
N →∞ N

2

(10)

1


F2k−1 (N )
≤ k! (k − 1)!
1/(2k−1)
N
N →∞

 k−1  2k−1

√

lim sup

πk

1 − k1 2
 
1+e−1/k k
2

.

2
cα (ξ) =
Proof. For any α > 0, consider the Gaussian kernel Kα (t) := e−αt , whose Fourier transform is K
p π −ξ2 /(4α)
> 0. Computing the Hölder–Bochner denominator in closed form gives
α e


1
2π

Z ∞

k
cα (ξ) k−1
K
dξ

k−1


=

−∞

=

 k−1
k
ξ 2 dξ
4α(k − 1)
−∞
!k−1 r 
r
 k−1
k
1  π  2(k−1)
4πα(k − 1)
π
1 2
=
1−
.
2π α
k
α
k

k
1  π  2(k−1)
2π α

Z ∞


exp −

We next determine inf µ∈P([0,1]) QKα (µ) exactly for every α ∈ (0, 12 ]. Let ν0 := 12 δ0 + 12 δ1 ∈ P([0, 1]). Its
2
2
2
2
potential is hα (x) := (Kα ∗ν0 )(x) = 12 (e−αx +e−α(1−x) ). For f (t) := e−αt , we have f ′′ (t) = 2α(2αt2 −1)e−αt .
When 0 < α ≤ 12 and t ∈ [0, 1], 2αt2 ≤ 1, so f ′′ (t) ≤ 0 on [0, 1]. Hence hα is concave on [0, 1], and therefore
attains its global minimum on [0, 1] at the endpoints x ∈ {0, 1}:
min hα (x) = hα (0) = hα (1) =

x∈[0,1]

1 + e−α
= QKα (ν0 ).
2

By positive-definiteness of Kα (as in Theorem 3.1(c)), for every µ ∈ P([0, 1]),

1 + e−α
,
QKα (µ) = QKα (ν0 ) + 2 ⟨hα , µ⟩ − QKα (ν0 ) + QKα (µ − ν0 ) ≥
2
with equality at µ = ν0 . Setting α = k1 ≤ 12 (valid for every k ≥ 2) and applying Theorem 3.1(b) gives (9).
The asymptotic expansion follows from
 1 + e−1/k 
1
1
k ln
=− +
+ O(k −3 ),
2
2 8k

k−1 
1
1
1
ln 1 −
=− +
+ O(k −2 ),
2
k
2 4k

1
whose difference is − 8k
+ O(k −2 ). Finally, (10) follows immediately from Theorem 2.2.

Remark 4.2 (Comparison with the Epanechnikov Variance Floor). Since Var(µ) ≤ 14 for every µ ∈ P([0, 1])
(Popoviciu’s inequality, formalized in Lean 4 as popoviciu quarter bound), any density g = µ∗k has variance
≤ k/4. Minimizing ∥g∥2L2 among all densities of variance ≤ k/4 yields the Epanechnikov parabola with
√
∥g∥2L2 ≥ 5√56√k ≈ 0.53666
. Theorem 4.1 exploits the k-fold convolution structure to climb all the way from
k
√
√
√
0.53666/ k to the sharp Gaussian constant 1/ πk ≈ 0.56419/ k, strictly beating the Epanechnikov floor for
−u
every integer k ≥ 4. Indeed, setting u := 1/k ∈ (0, 1/4], the elementary inequalities 1+e2 = e−u/2 cosh(u/2) ≥
P
2
∞
1
1
un
1
u
u2
u3
e−u/2 (1 + u8 ) (with ln(1 + t) ≥ t − t2 /2) and − 1−u
n=1 n(n+1) ≥ 2 − 4 − 12 − 24(1−u)
2u ln(1 − u) = 2 − 2
cancel ± 21 identically and yield
ln

5


1+e−u 1/u
2
(1 − u)

1−u
2u

!
≥ −

u u2
u3
u3
−
−
−
8
12 128 24(1 − u)

 √ 
1
1
1
1
6 π
≥ − −
−
−
> −0.0375 > ln √
≈ −0.0500.
32 192 8192 1152
5 5

Exact Asymptotic Limit limk→∞
Structure

√

√
k Mk+ = 1/ π and Extremizer

√
We next prove that the Gaussian–Bochner constant 1/ π of Theorem 4.1 is asymptotically exact as k → ∞.

8


Theorem 5.1 (Exact Large-k Asymptotic Limit). As k → ∞,
√

1
k Mk+ = √ .
k→∞
π
q
k
< 12 ,
More precisely, for every integer k ≥ 12, setting ϵk := 3 ln
k
lim

√

k Mk+

1
≤ √
π (1 − ϵk )


 
1
1+O
.
k

(11)

√
√
Proof. The lower bound lim inf k→∞ k Mk+ ≥ 1/ π is immediate from Theorem 4.1. For the matching upper
bound, consider the symmetric two-block probability measure
µk,ϵ :=

1
1
1[0,ϵ] + 1[1−ϵ,1] ∈ P([0, 1])
2ϵ
2ϵ

(0 < ϵ < 12 ).

Its Fourier transform has modulus


(1 − ϵ)ξ
|µd
k,ϵ (ξ)| = cos
2


ϵξ
· sinc
2


,

sinc(v) :=

sin v
.
v

(2m−1)π (2m+1)π
π
Setting ω := 1−ϵ
, 2ω ]
2 , partition [0, ∞) into the main lobe I0 := [0, 2ω ] and the side lobes Im := [
2ω

R
π/2
2k −k
2
2k
for m ≥ 1. On I0 , using | sinc(ϵξ/2)| ≤ 1 and the Wallis integral identity π 0 cos u du = k 4 < √1πk
 −k √
(valid for all k ≥ 1 by 2k
πk < 1), we obtain
k 4

1
π

Z
I0

2k
|µd
dξ ≤
k,ϵ (ξ)|

1
πω

Z π/2

cos2k u du =

0

 
2k −k
1
1
√ .
4
<
1−ϵ k
(1 − ϵ) πk

(2m−1)πϵ
On each side lobe Im (m ≥ 1), every ξ ∈ Im satisfies ξ ≥ (2m−1)π
≥ (2m − 1)π, so v := ϵξ
. We
1−ϵ
2 ≥
2

2
−v /6 1
use the elementary inequality | sinc(v)| ≤ max e
, π for all v > 0: indeed, for v ∈ (0, π], every factor of
Q∞
2 
Euler’s product sinc(v) = r=1 1 − r2vπ2 lies in [0, 1), so 1 − u ≤ e−u yields
!
∞
2
v2 X 1
0 ≤ sinc(v) ≤ exp − 2
= e−v /6 ,
2
π r=1 r
2
while for v > π, | sinc(v)| ≤ v1 < π1 . Moreover, for m ≥ m0 := ⌈ 2ϵ ⌉, we have v ≥ mπϵ
| sinc(v)| ≤ mπϵ
.
2 ≥ π, soq

R
2k −k
2
1
2√
3 ln k
2k
Since π Im cos (ωξ) dξ = 1−ϵ k 4 < (1−ϵ) πk , summing over all m ≥ 1 with ϵ = ϵk =
yields:
k


2
π2
kπ 2 ϵ2
 For 1 ≤ m < m0 : | sinc(v)|2k ≤ max exp(− 12 k (2m − 1)2 ), π −2k = max k − 4 (2m−1) , π −2k . Since
π2
−2.46
) and the tail over m ≥ 2 is O(k −22 ).
4 ≈ 2.4674 > 2, the m = 1 term is O(k
2k
2k−2 P
P
2
4
−2k
 For m ≥ m0 :
≤ π1
/ϵk ).
m≥m0 mπϵk
m≥m0 π 2 ϵ2 m2 = O(π
k

Combining I0 and

P

m≥1 Im gives (11), and taking k → ∞ gives lim supk→∞

√

√
k Mk+ ≤ 1/ π.

Remark 5.2 (Heuristic Observation on Beta(a, a) Endpoint Cusps). Inspecting the certified N = 256
extremizers gk (Figure 3) numerically suggests that µ∗k develops symmetric endpoint cusps resembling
1
(x(1 − x)) k −1 . As a non-rigorous heuristic, evaluating the family Beta(λ/k, λ/k) on [0, 1]—whose Fourier
1
λ
1
modulus is Γ( λk + 12 )( 4ξ ) 2 − k |J λ − 1 ( 2ξ )| with Var = 4(1+2λ/k)
and integer-peak amplitude |b
µ(2πm)|2k →
k
2
√
ln k
exp(−2λ Cin(2π|m|))—and tuning λ ∼ 2 Cin(2π)
numerically points to a tighter rate k Mk+ = √1π (1+O( lnkk )),
motivating Open Problem 1 in Section 7.

6

Exact-Z Verification, Lean 4.36.0 Kernel Certification, and Adversarial Audit

Unlike Laplace–Fourier duality problems requiring interval enclosures of transcendental functions (exp, ln,
cos, sin), Proposition 3.2 reduces the entire continuum verification over x ∈ [0, 1] to exact arbitrary-precision
integer arithmetic with zero floating-point operations and zero transcendentals.
9


(a) Certified Extremizer Densities gk (N = 256, Beta(1/k, 1/k) cusps)
k = 2 ( B3 , B4 )
k = 3 ( B5 , B6 )
k = 4 ( B7 , B8 )

Step density gk(x)

5

k = 8 (B15, B16)

4
3
2
1
0

0.0

0.2

0.4
x

∈ [0, 1]

0.6

(b) Endpoint Condensation of Optimal Dual Measure νk
1.0

k = 6 (B11, B12)

Boundary atomic mass p0 + pN

6

0.8

0.8
0.6
0.4
0.2
0.0

1.0

Endpoint atoms 2p0 in νk (N = 256)
Endpoint atoms 2p0 in νk (N = 32)
Asymptotic condensation 12 δ0 + 12 δ1

2

3

4

5

6

7

Convolution order k

8

Figure 3: Extremizer Cusps and Boundary Condensation. (a) Optimal step densities gk (x) from
our N = 256 exact-Z certificates for k ∈ {2, 3, 4, 6, 8}, displaying symmetric Beta(1/k, 1/k)-type endpoint
singularities and strictly positive interior density. (b) Total boundary atomic mass p0 + pN = 2P0 /Dp of the
optimal dual measure νk on {0, 1/N, . . . , 1}, condensing steadily toward 21 δ0 + 12 δ1 as k increases.

(a) Lean-4 Kernel Certificate (k = 3, N = 32)

0.433

0.431

Exact potential (Kg * ν)(x)
Subinterval Bernstein floor min
bm, l
l
Qg(ν) = 0.42788
Global Bernstein min = 0.42758

0.42950
0.42925

Dual potential (Kg * ν)(x)

0.432

Dual potential (Kg * ν)(x)

(b) High-Resolution Certificate (k = 3, N = 256)

Exact potential (Kg * ν)(x)
Subinterval Bernstein floor min
bm, l
l
Qg(ν) = 0.42630
Global Bernstein min = 0.42510

0.430
0.429
0.428
0.427
0.426

0.42900
0.42875
0.42850
0.42825
0.42800
0.42775

0.425
0.0

0.2

0.4

0.6

x ∈ [0, 1]

0.8

0.42750

1.0

0.0

0.2

0.4

0.6

x ∈ [0, 1]

0.8

1.0

Figure 4: Exact Dual Potential and Bernstein Continuum Certification (k = 3). Reconstructed
piecewise-cubic dual potential Hg,ν (x) = (Kg ∗ ν)(x) on [0, 1] together with its exact subinterval Bernstein
lower bounds minl bm,l for (a) the Lean 4 kernel-checked N = 32 certificate (M3+ ≥ 0.4043) and (b) the
high-resolution N = 256 certificate (M3+ ≥ 0.42415).

6.1

Pure-Integer Standalone Verifier (AST AUDIT: 0/0/0)

Our standalone verifier scripts/verify bh exact.py performs an AST self-audit confirming 0 float literals, 0 true-division operators /, and 0 imports of math, numpy, scipy, mpmath, decimal, or fractions.
Given any JSON certificate (k, N, Dw , Dp , Whalf , Phalf ), it computes Ck , Ck−1 , Ak , Ak−1 , Snorm , SQ , and
every Bernstein coefficient Bm,l across all N subintervals [m/N, (m + 1)/N ] in exact Python int arithmetic and verifies (8) by exact cross-multiplication. All 12 certificates (5 compact N = 32 verbatim in
Appendix A and 7 high-resolution N = 256 archived in certificates/bh certificates.json, SHA-256
cb37d3623bb18c553bd62bbacaa0b83608b8596ed988a27e25a30abd949ec5fc) pass in 4 s.

6.2

Standalone Init-Only Lean 4.36.0 Kernel Certification (34 Theorems)

The standalone Lean 4.36.0 module lean/HigherOrderSelfConvolution.lean (zero Mathlib imports, compiled under -DwarningAsError=true) formally proves 34 theorems covering:
 Abstract
duality
and
Bernstein
soundness:
convex quadratic min sound,
holder bochner cert sound, bh transfer sound, bernstein convex hull min (for arbitrary degree d ∈ N and arbitrary s ∈ [0, 1] over exact Q), and Popoviciu’s inequality popoviciu quarter bound;

10


 Cardinal B-spline Eulerian partition of unity:
{4, 6, 8, 10, 12, 14, 16} (proved by rfl with zero axioms);

bspline partition of unity m for m ∈

 Direct in-kernel verification of all five compact N = 32 certificates: cert k2 N32 verified
through cert k6 N32 verified — executing the complete exact-integer convolution, autocorrelation,
quadratic energy, and all-N -subinterval Bernstein verification verifyBSplineCert directly inside the
Lean 4.36.0 kernel by pure rfl (zero native decide, zero Lean.ofReduceBool);
 Record dominance inequalities: exact arithmetic
verifications beating Green’s 4/7 (k = 2), Chen–Jia
√
(k = 3, . . . , 6), and the bare Gaussian factor πk (k = 2, . . . , 8).

Axiom auditing via lean/AuditAxioms.lean confirms 0 occurrences of sorryAx, Lean.ofReduceBool, or
Lean.trustCompiler across all 34/34 theorems: 7 Eulerian B-spline theorems depend on zero axioms, 22
theorems (including all abstract duality, Bernstein convex-hull, Popoviciu, and record dominance theorems)
depend solely on [propext, Quot.sound] (0 Classical.choice), and the 5 in-kernel rfl certificate theorems
depend only on the three standard Lean axioms [propext, Classical.choice, Quot.sound].

6.3

Adversarial Test Suite (16/16 Passed)

The suite tests/test adversarial.py passes 16/16 in 4.9 s, verifying AST zero-float compliance, all 12
certificates, exact B-spline Eulerian and Bernstein partition-of-unity identities, 6 tampering attacks (negative
W /P , perturbed sums Dw /Dp , inflated lower bounds, deflated upper bounds), a uniform-distribution negative
control, exact uniform-measure L2 identity ∥U ∗k ∥22 = B2k (k), independent numerical checks of Theorems 4.1
and 5.1, and strict monotonicity M2+ > M3+ > · · · > M8+ .

7

Open Problems

Three sharp problems emerge naturally from our framework:
√
1
1. Exact second-order asymptotic constant of Mk+ . We proved 1 − 8k
+ O(k −2 ) ≤ πk Mk+ ≤
p
√
1 + O( (ln k)/k), while the symmetric Beta(λ/k, λ/k) family numerically suggests πk Mk+ = 1 + Θ( lnkk ).
√
Determining the exact second-order term (and proving πk Mk+ > 1 for every k ≥ 2) remains open.
2. Signed vs. nonnegative k-fold self-convolution (Mk± vs. Mk+ ). For k = 2, White [14] proved that
the unconstrained minimizer over signed unit-mass functions f ∈ L1 ([0, 1]) is nonnegative (M2± = M2+ ).
Does Mk± = Mk+ hold for all k ≥ 3, or does a sign-changing phase transition occur at large k?
3. Tightening Bh bounds beyond Mk+ . Theorem 2.2 captures the L2 energy of k-fold convolutions
of A,
√
which is bounded below by the Bose–Chowla construction (σh ≥ 1) and capped above by (k!2 πk)1/(2k) ∼
h
h
2e . Breaking the 2e barrier for large-h Bh sets requires genuinely non-continuum or higher-order additivecombinatorial constraints beyond L2 convolution energy.

References
[1] R. C. Bose and S. Chowla, Theorems in the additive theory of numbers, Comment. Math. Helv. 37 (1962),
141–147.
[2] S. Chen, On the size of finite Sidon sequences, Proc. Amer. Math. Soc. 121 (1994), 353–356; and A note
on B2k sequences, J. Number Theory 56 (1996), 1–3.
[3] J. Cilleruelo and J. Jiménez-Urroz, Bh [g] sequences, Mathematika 47 (2000), 109–115.
[4] J. Cilleruelo, New upper bounds for finite Bh sequences, Adv. Math. 159 (2001), 1–17.
[5] J. Cilleruelo, I. Z. Ruzsa, and C. Trujillo, Upper and lower bounds for finite Bh [g] sequences, J. Number
Theory 97 (2002), 26–34.
[6] S. W. Graham, Bh sequences, in Analytic Number Theory, Vol. 1 (Allerton Park, IL, 1995), Progr. Math.
138, Birkhäuser, Boston, 1996, pp. 431–449.
[7] B. Green, The number of squares and Bh [g] sets, Acta Arith. 100 (2001), 365–390.
[8] X.-D. Jia, On finite Sidon sequences, J. Number Theory 44 (1993), 84–92.

11


[9] G. Johnston, M. Tait, and C. Timmons, Upper and lower bounds on the size of Bk [g] sets, Australas. J.
Combin. 83 (2022), 129–140.
[10] B. Lindström, An inequality for B2 -sequences, J. Combin. Theory 6 (1969), 211–212.
[11] G. Martin and K. O’Bryant, The symmetric minimum overlap problem, Discrete Math. 309 (2009),
2131–2139 (and L2 autoconvolution bounds in arXiv:0809.3456).
[12] K. O’Bryant, A complete annotated bibliography of work related to Sidon sequences, Electron. J. Combin.
Dynamic Survey DS11 (2004), 39 pp.
[13] A. Rechnitzer, The first 128 digits of an autoconvolution inequality, arXiv:2602.07292 (February 2026).
[14] E. P. White, An optimal L2 autoconvolution inequality, Canad. Math. Bull. 67 (2024), 400–410
(arXiv:2210.16908).

12


A

Complete Verbatim Lean 4 Kernel-Checked Certificates (N = 32,
k = 2, . . . , 6)

To make our improvements over Chen–Jia (1) and Green–JTT (2) for B5 , . . . , B12 completely self-contained
and verifiable directly from the manuscript, Table 2 prints in full all five compact N = 32 rational certificates
(Dw = Dp = 10,000). Each certificate specifies the symmetric half-vectors


W = W0 , . . . , W15 , W15 , . . . , W0 ∈ Z32
P = P0 , . . . , P15 , P16 , P15 , . . . , P0 ∈ Z33
≥0 ,
≥0 ,
P31
P15
P32
P15
satisfying j=0 Wj = 2 j=0 Wj = 10,000 and j=0 Pj = P16 +2 j=0 Pj = 10,000. Plugging (W, P ) directly
into Proposition 3.2 yields the certified integer lower and upper bounds listed in the table, each checked
in exact integer arithmetic by scripts/verify bh exact.py and directly inside the Init-only Lean 4.36.0
kernel by pure rfl (cert k2 N32 verified through cert k6 N32 verified).
Table 2: Complete Verbatim Compact Certificates (N = 32, Dw = Dp = 10,000) for k = 2, 3, 4, 5, 6.
Every integer entry is exact and verified both by verify bh exact.py (AST AUDIT: 0/0/0) and by pure
kernel reduction (rfl, zero ofReduceBool) in lean/HigherOrderSelfConvolution.lean.
Order k

Exact symmetric half-vectors Whalf (16 entries) and Phalf (17 entries), plus kernel-certified bounds

k=2
(B3 , B4 )

Certified: 0.5593 ≤ M2+ ≤ 0.5799
(σ3 ≤ 3.57591/3 < 1.5292, σ4 ≤ 7.15181/4 < 1.6353).
Whalf = [1118, 420, 390, 321, 291, 268, 252, 239, 229, 222, 216, 212, 208, 206, 204, 204]
Phalf = [1486, 160, 368, 287, 272, 251, 237, 226, 218, 211, 206, 201, 198, 196, 194, 193, 192]

k=3
(B5 , B6 )
k=4
(B7 , B8 )
k=5
(B9 , B10 )
k=6
(B11 , B12 )

Certified: 0.4043 ≤ M3+ ≤ 0.4341
(σ5 ≤ 29.6811/5 < 1.9702, σ6 ≤ 89.0431/6 < 2.1132; beats Chen–Jia
√
1/6
108
& 3π).
Whalf = [1790, 332, 403, 273, 256, 222, 207, 193, 183, 175, 169, 164, 161, 159, 157, 156]
Phalf = [2777, 0, 96, 115, 218, 176, 180, 168, 163, 157, 153, 149, 147, 145, 143, 142, 142]
Certified: 0.3373 ≤ M4+ ≤ 0.3575
(σ7 ≤ 426.921/7 < 2.3756, σ8 ≤ 1707.71/8 < 2.5355; beats Chen–Jia
√
1/8
2304
& 4π).
Whalf = [2305, 214, 407, 222, 231, 185, 178, 161, 154, 145, 140, 136, 133, 131, 129, 129]
Phalf = [3405, 0, 0, 0, 149, 121, 154, 132, 136, 127, 126, 122, 120, 118, 117, 116, 114]
Certified: 0.2921 ≤ M5+ ≤ 0.3093
(σ9 ≤ 9859.71/9 < 2.7782, σ10 ≤ 492991/10 < 2.9463; beats Chen–Jia
√
1/10
72000
& 5π).
Whalf = [2703, 102, 407, 177, 215, 156, 159, 137, 134, 125, 121, 117, 114, 112, 111, 110]
Phalf = [3766, 0, 0, 0, 23, 79, 138, 106, 120, 106, 109, 103, 103, 100, 100, 99, 96]
Certified: 0.2611 ≤ M6+ ≤ 0.2758
(σ11 ≤ 3309081/11 < 3.1753, σ12 ≤ 19854471/12 < 3.3482; beats
√
Chen–Jia & 6π).
Whalf = [3017, 4, 407, 141, 203, 132, 145, 119, 120, 109, 108, 102, 101, 98, 98, 96]
Phalf = [4011, 0, 0, 0, 0, 0, 121, 87, 107, 91, 97, 89, 91, 88, 88, 87, 86]

13
