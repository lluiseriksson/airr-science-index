# Quadratic-Order Sharp Bounds for Even-Weight Affine Subspace Statistics in F_2^n via a Multi-Scale Bonferroni-Fourier Hierarchy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/](https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/ARR-2026-6EXR6BCV149TARQD-v1.pdf](https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/ARR-2026-6EXR6BCV149TARQD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6EXR6BCV149TARQD` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, hypercube statistics, Bose-Burton theorem, Bonferroni-Fourier hierarchy, concavity certificates, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.50/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266exr6bcv149tarqd.v1](https://n2t.net/ark:/77985/a1arr20266exr6bcv149tarqd.v1)

## How to Cite

> Lluis Eriksson (2026). Quadratic-Order Sharp Bounds for Even-Weight Affine Subspace Statistics in F_2^n via a Multi-Scale Bonferroni-Fourier Hierarchy. AIRR.SCIENCE, ARR-2026-6EXR6BCV149TARQD (v1). https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/

```bibtex
@article{arr_2026_6exr6bcv149tarqd,
  author  = {Lluis Eriksson},
  title   = {{Quadratic-Order Sharp Bounds for Even-Weight Affine Subspace Statistics in F_2^n via a Multi-Scale Bonferroni-Fourier Hierarchy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6EXR6BCV149TARQD (v1)},
  url     = {https://airr.science/papers/ARR-2026-6EXR6BCV149TARQD/},
}
```

## Abstract

For integers n >= d >= 2 and 0 <= s <= 2^d, let lambda*(n, d, s) denote the maximum over all subsets A of F_2^n of the fraction of affine d-flats intersecting A in exactly s points, and set lambda*(d, s):= lim_{n -> infinity} lambda*(n, d, s). For even weights s = j * 2^k (j odd, 1 <= k <= d - 1), the parallel-flat construction gives lambda*(d, s) >= c(d, k):= prod_{i=k+1}^d (1 - 2^(-i)) = 1 - alpha_{d,k} + (1/3)*(1 - 2^(-(d-k)))*(1 - 2^(1-(d-k)))*2^(-2k) + O(2^(-3k)), where alpha_{d,k}:= (1 - 2^(-(d-k)))*2^(-k). Prior upper bounds established lambda*(d, s) <= 1 - (2/3)*alpha_{d,k} + O(2^(-2k)) + o_d(1) (Xu, 2026) and lambda*(d, s) <= 1 - alpha_{d,k} + O(2^(-3k/2)) for sufficiently large k (Chao-Xu-Zakharov, 2026), leaving an O(2^(-3k/2)) error exponent at large k and leaving small k in {1, 2, 3} either uncovered or weaker than Xu's recurrence. We introduce a multi-scale Bonferroni-Fourier hierarchy over (d+m)-flats that couples exact coset-subspace double counting at all intermediate codimensions 1 <= r <= m with Bose-Burton Fourier-support lower bounds. First (Theorem 1), for every d > k >= 3 and odd j with s = j*2^k < 2^d, already at explicit finite ambient dimension n = d + 2^k - 3, lambda*(d, s) <= lambda*(d + 2^k - 3, d, s) <= 1 - (1 - 2^(3 - 2^k))*alpha_{d,k} + (3/4)*(1 - 2^(-(d-k)))*(1 - 2^(1-(d-k)))*2^(-2k), improving the error exponent from O(2^(-3k/2)) to the exact second-order scale O(2^(-2k)), reducing the gap lambda*(d, s) - c(d, k) to at most (5/12)*(1 - 2^(-(d-k)))*(1 - 2^(1-(d-k)))*2^(-2k) + (1/21)*2^(-3k) + 2^(3 - 2^k)*alpha_{d,k} (up to 68.6x tighter at k = 8), and at the boundary d = k + 1 (s = 2^(d-1)) extending to m = 2^d - 3 with doubly-exponential residual 2^(3 - d - 2^d) for all d >= 3. Second (Theorem 2), via a d-independent normalization y = t'/(2^(d+m) - 1) and pure-rational concavity certificates, we strictly improve all prior bounds across every small k in {1, 2, 3, 4}: lambda*(d, 2j) <= 68407/100000 = 0.68407 for all d >= 20 (with closed-form 89/128 = 0.6953125 limit already at n = d + 2), breaking the 4/5 barrier at k = 2 via lambda*(d, 4j) <= 1599/2000 = 0.79950 < 4/5 for all d >= 9 (79833/100000 = 0.79833 for d >= 20), and lambda*(d, 8j) <= 44341/50000 = 0.88682 for all d >= 20. Third (Theorem 3), combining our certified bounds with exact hypercube statistics of Bodnar-Pikhurko (2025) and nonzero-column syndrome codes yields explicit gaps at (3, 2), (4, 2), (4, 4) and an exponential (3/2)^d deficit separation for s = 2^(d-2) (d >= 5). All algebraic, pointwise-Bonferroni, subspace-normalization, q-binomial, concavity-certificate, and boundary/separation pillars (33 theorems) are constructively formalized in dependency-free Lean 4.31.0 (zero sorry, zero warnings, zero Classical.choice), and all numerical bounds and discrete hierarchies are independently cross-checked by two AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-6EXR6BCV149TARQD v1 [Combinatorics (math...] 6 Dec 2026

Quadratic-Order Sharp Bounds for Even-Weight Affine
Subspace Statistics in Fn2 via a Multi-Scale
Bonferroni–Fourier Hierarchy
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026
Abstract
For integers n ≥ d ≥ 2 and 0 ≤ s ≤ 2d , let λ∗ (n, d, s) denote the maximum over all
subsets A ⊆ Fn2 of the fraction of affine d-flats intersecting A in exactly s points, and set
λ∗ (d, s) := limn→∞ λ∗ (n, d, s). For even weights s = j · 2k (j odd, 1 ≤ k ≤ d − 1), the parallelQd
flat construction gives λ∗ (d, s) ≥ c(d, k) := i=k+1 (1 − 2−i ) = 1 − αd,k + 13 (1 − 2−(d−k) )(1 −
21−(d−k) )2−2k + O(2−3k ), where αd,k := (1 − 2−(d−k) )2−k . Prior upper bounds established
λ∗ (d, s) ≤ 1 − 23 αd,k + O(2−2k ) + od (1) (Xu, 2026) and λ∗ (d, s) ≤ 1 − αd,k + O(2−3k/2 ) for
sufficiently large k (Chao–Xu–Zakharov, 2026), leaving an O(2−3k/2 ) error exponent at large k
and leaving small k ∈ {1, 2, 3} either uncovered or weaker than Xu’s recurrence.
We introduce a multi-scale Bonferroni–Fourier hierarchy over (d+m)-flats that couples exact
coset-subspace double counting at all intermediate codimensions 1 ≤ r ≤ m with Bose–Burton
Fourier-support lower bounds. We obtain three main results:
1. Optimal quadratic-order bound for all k ≥ 3 and d > k (Theorem 1): Already at
explicit finite ambient dimension n = d + 2k − 3,
k
3
λ∗ (d, j·2k ) ≤ λ∗ (d+2k −3, d, j·2k ) ≤ 1−(1−23−2 )αd,k + (1−2−(d−k) )(1−21−(d−k) )2−2k .
4

This improves the error exponent of Chao–Xu–Zakharov from O(2−3k/2 ) to the exact
second-order scale O(2−2k ) with zero asymptotic hypothesis on k, narrows the gap
k
5
1 −3k
λ∗ (d, s) − c(d, k) to at most 12
(1 − 2−(d−k) )(1 − 21−(d−k) )2−2k + 21
2
+ 23−2 αd,k (up
to 68.6× tighter at k = 8), and at the boundary d = k + 1 (s = 2d−1 ) has βk+1,k = 0
identically and extends to m = 2d − 3, matching Xu’s exact identity λ∗ (d, 2d−1 ) = 1 − 2−d
d
up to a doubly-exponential residual 23−d−2 for all d ≥ 3.
2. Uniform concavity-certified bounds for k ∈ {1, 2, 3, 4} (Theorem 2): Via a dindependent normalization y = t′ /(2d+m − 1) and pure-rational concavity certificates,
we strictly improve all prior bounds across every small k: for k = 1 (s ≡ 2 (mod 4)),
λ∗ (d, 2j) ≤ 68407/100000 = 0.68407 for all d ≥ 20 (versus Xu’s 0.71121, with a closedform 89/128 = 0.6953125 limit already at n = d + 2); for k = 2 (s ≡ 4 (mod 8)), we
break the 4/5 barrier uniformly for all d ≥ 9 via λ∗ (d, 4j) ≤ 1599/2000 = 0.79950 < 4/5
(79833/100000 = 0.79833 for d ≥ 20, versus Xu’s 0.84485 and Chao–Xu–Zakharov’s
0.90625); and for k = 3, λ∗ (d, 8j) ≤ 44341/50000 = 0.88682 for all d ≥ 20.
3. Strict hypercube–affine separation for even weights (Theorem 3): Combining our
certified bounds with exact hypercube statistics of Bodnár–Pikhurko and nonzero-column
syndrome codes yields explicit gaps at (3, 2), (4, 2), (4, 4) and an exponential (3/2)d deficit
separation for s = 2d−2 (d ≥ 5).
All algebraic, pointwise-Bonferroni, subspace-normalization, q-binomial, concavity-certificate,
and boundary/separation pillars (33 theorems) are constructively formalized in dependency-free
Lean 4.31.0 (zero sorry, zero warnings, zero Classical.choice), and all numerical bounds
and discrete hierarchies are independently cross-checked by two AST-audited zero-float Python
verifiers.

1


Keywords: Affine subspace statistics, hypercube statistics, Bose–Burton theorem, discrete Fourier
analysis over Fn2 , Bonferroni inequalities, formal verification in Lean 4.
MSC 2020: 05D05, 05B25, 42C10, 03B35.
Record & Code: AIRR ID ARR-2026-6EXR6BCV149TARQD; MIT-licensed code and Lean 4 proofs
at https://github.com/lluiseriksson/affine-subspace-even-quadratic.

1

Introduction and Main Results

Let n ≥ d ≥ 1 and 0 ≤ s ≤ 2d be integers. For a subset A ⊆ Fn2 , let λ(n, d, s, A) denote the fraction
of axis-aligned d-subcubes Q ⊆ {0, 1}n with |Q ∩ A| = s, and let λ∗ (n, d, s, A) denote the fraction
of affine d-flats F ∈ Aff(n, d) with |F ∩ A| = s. Setting
λ∗ (n, d, s) := maxn λ∗ (n, d, s, A),

λ(n, d, s) := maxn λ(n, d, s, A),
A⊆F2

A⊆F2

both sequences are monotone non-increasing in n by averaging over codimension-1 subcubes or
hyperplanes, so the asymptotic limits λ(d, s) := limn→∞ λ(n, d, s) and λ∗ (d, s) := limn→∞ λ∗ (n, d, s)
exist and satisfy λ∗ (d, s) ≤ λ(d, s) and λ∗ (d, s) = λ∗ (d, 2d − s).
The axis-aligned problem was introduced systematically by Alon, Axenovich, and Goldwasser [1],
extending the induced-configuration framework of Goldwasser and Hansen [7], with exact smallparameter values subsequently determined via flag algebras by Bodnár and Pikhurko [2]. The
basis-invariant affine analogue λ∗ (d, s) was introduced by Xu [8], who discovered that for even
intersection sizes s = j · 2k (j odd, 1 ≤ k ≤ d − 1), the defect 1 − λ∗ (d, s) is governed up to
constants by the 2-adic valuation k = ν2 (s):
• Lower bound (parallel flats [1, 8]): Taking A = π −1 (T ) for a surjective linear map π : Fn2 →
F2d−k and any subset T ⊆ F2d−k of size j gives
λ∗ (d, j·2k ) ≥ c(d, k) :=

d
Y

(1−2−i ) = 1−αd,k +

i=k+1

where αd,k := (1 − 2−(d−k) )2−k = (2d−k − 1)/2d .


1
1−2−(d−k) 1−21−(d−k) 2−2k +O(2−3k ),
3
(1)

• Xu’s recurrence [8, Theorem 1.1 and Eq. (1)]: Iterating a (d + 1)-flat Bose–Burton bound
gives
∞ m−1
Y 1
1 X
2d−k − 1
− d+i+1
λ (d, j · 2 ) ≤
2 m=0 i=0 2 2
−1
∗

k

!

2
= 1 − αd,k + O(2−2k ) + od (1),
3

(2)

and at the top even weight s = 2d−1 (k = d−1), λ∗ (d, 2d−1 ) = 1−2−d exactly [8, Theorem 1.4].
• Chao–Xu–Zakharov [4, Theorem 1.2 and Proposition 3.1]: Using “nice” a-subspaces in a
single (d + 1)-flat W ⊂ Fd+a
for 2 ≤ a ≤ k, Chao, Xu, and Zakharov proved
2
λ∗ (d + a, d, j · 2k ) ≤ 1 − 2−k 1 − 2−(d−k) (1 − 2−a )


a−1
Y

(1 − 2i−k ),

(3)

i=1

and setting a = ⌊k/2⌋ yielded λ∗ (d, j · 2k ) ≤ 1 − αd,k + O(2−3k/2 ) for sufficiently large k.
d
They also determined λ∗ (d, 1) = (1 − 2−d )2 −1 exactly via Gowers–Cauchy–Schwarz.
i

2 −1
For odd weights s (k = 0), Xu proved λ∗ (d, s) ≤ 1/2; letting cd := d−1
i=1 (1 − 2d −1 ) denote the
nonsingularity probability of a random d × d binary matrix with nonzero columns (with limit
Q
−i
c∞ := ∞
i=1 (1 − 2 ) ≈ 0.288788), recent companion works [5, 6] established universal lower bounds
9
exceeding 8 cd > 0.326186 via fiber-thinned syndrome codes and uniformly broke the 1/2 barrier
across all odd s via parity-sum obstructions and self-convolution.
For even weights s = j · 2k (k ≥ 1), however, two major gaps remained open after [8, 4]:

Q

2


1. The O(2−3k/2 ) vs. O(2−2k ) error exponent gap: The lower bound (1) deviates from 1 − αd,k at
order Θ(2−2k ), whereas (3) incurs an O(2−3k/2 ) loss because choosing a linearly independent
vectors outside T + span(v1 , . . . , vi ) balances 2−a against 2a−k at a = ⌊k/2⌋.
2. The small-k gap (k = 1, 2, 3): Because (3) requires 2 ≤ a ≤ k, it is vacuous at k = 1 (s ≡ 2
(mod 4)), and yields weaker bounds than Xu’s recurrence (2) for every d at both k = 2
(0.90625 vs. 0.84485 as d → ∞) and k = 3 (0.92969 vs. 0.91959).

1.1

Main Results

We resolve both gaps simultaneously via a multi-scale Bonferroni–Fourier hierarchy inside (d + m)flats V ⊆ Fn2 . Instead of isolating a single (d + 1)-flat and seeking nice subspaces avoiding sumsets,
we work directly inside V ∼
: when |V ∩ A| = 2m s, Fourier inversion on cosets of L⊥ forces
= Fd+m
2
100% bad cosets when |L ∩ (TV \ {0})| = 1 and at least 50% bad cosets when |L ∩ (TV \ {0})| = 2. A
single pointwise quadratic Bonferroni inequality averaged over all r-subspaces L ≤ Vb (1 ≤ r ≤ m)
yields a factor where 22r cancels identically against the Grassmannian denominator, eliminating
the 2a−k blowup of [4] and dropping the error directly to O(2−2k ).
Throughout, for integers d > k ≥ 1, set

2d−k − 1
= 1 − 2−(d−k) 2−k ,
d
2


3 (2d−k − 1)(2d−k − 2)
3
βd,k := ·
= 1 − 2−(d−k) 1 − 21−(d−k) 2−2k .
2d
4
2
4

αd,k :=

(4)

Theorem 1 (Optimal Quadratic-Order Bound for All k ≥ 3 and d > k). Let d > k ≥ 3 be integers
and let s = j · 2k < 2d with j ≥ 1 odd. Set mk := 2k − 3. Then for every n ≥ d + mk ,
k

λ∗ (d, s) ≤ λ∗ (n, d, s) ≤ λ∗ (d + 2k − 3, d, s) ≤ 1 − 1 − 23−2 αd,k + βd,k .


(5)

In particular:
(a) Exact second-order error scale: Combining (5) with (1), for every d > k ≥ 3 and every odd j
with j · 2k < 2d ,
0 ≤ λ∗ (d, j · 2k ) − c(d, k) ≤


1
5
k
1 − 2−(d−k) 1 − 21−(d−k) 2−2k + 2−3k + 23−2 αd,k . (6)
12
21

Hence λ∗ (d, j · 2k ) = 1 − (1 − 2−(d−k) )2−k + O(2−2k ) uniformly over all d > k ≥ 3, with upper
constant approaching 3/4 doubly exponentially fast (already < 0.752 for all k ≥ 4).
(b) Boundary behavior at d = k + 1 (s = 2d−1 ): When d = k + 1, we have αk+1,k = 2−d and
βk+1,k = 0 identically, and the Regime-2 induction extends to m = 2d − 3 for every d ≥ 3,
yielding
d

λ∗ (d, 2d−1 ) ≤ λ∗ (d + 2d − 3, d, 2d−1 ) ≤ 1 − 1 − 23−2 2−d


(∀d ≥ 3),

which matches Xu’s exact identity λ∗ (d, 2d−1 ) = 1 − 2−d [8, Theorem 1.4] up to a doublyd
exponential residual 23−d−2 (already 2−17 at d = 4).
For small k ∈ {1, 2, 3, 4}, normalizing the Fourier support density by y := t′ /(2d+m − 1) removes
all d-dependence from the multi-scale quadratic bounds and lets us certify sharp uniform bounds
for all d ≥ d0 via finite pure-rational concavity covers.
Theorem 2 (Uniform Concavity-Certified Bounds for Small k ∈ {1, 2, 3, 4}). Let j ≥ 1 be odd and
s = j · 2k < 2d .

3


Table 1: Asymptotic (d → ∞) comparison for even weights s = j · 2k (j odd). Lower bounds are
truncated strictly downward; upper bounds and the exact gap min(Thm. 1, Thm. 2) − c(∞, k) are
rounded strictly upward to 6 decimal places. The rightmost column reports the factor by which
our best upper bound reduces the gap relative to min(Xu, CXZ).
k

LB c(∞, k)

Xu (2)

CXZ (3)

Thm. 1

Thm. 2 (d ≥ 20)

Best gap

Gain

1
2
3
4
5
6
7
8

> 0.577576
> 0.770101
> 0.880116
> 0.938790
> 0.969074
> 0.984456
> 0.992207
> 0.996098

0.711212 vacuous
0.844848 0.906250
0.919594 0.929688
0.959072 0.958985
0.979352 0.977570
0.989630 0.987584
0.994804 0.993453
0.997399 0.996536

—
—
0.890625
0.940438
0.969483
0.984559
0.992234
0.996106

0.684070
0.798330
0.886820
0.940500
—
—
—
—

0.106494
0.028229
0.006704
0.001647
0.000409
0.000102
0.000026
0.000007

1.25×
2.65×
5.89×
12.26×
20.80×
30.68×
48.88×
68.58×

(a) Closed-form dimension-(d + 2) bound for k = 1: For every d ≥ 2,
3(2d−1 − 1) 4(2d+1 − 1) − 3(2d−1 − 2)
λ (d, 2j) ≤ λ (d + 2, d, 2j) ≤ 1 −
,
4(2d+2 − 1)(2d+1 − 1)
∗


∗

(7)

whose right-hand side strictly improves Xu’s finite-d bound (2) for every d ≥ 2, already beats
Xu’s d → ∞ limit (0.711212) for all d ≥ 5, and converges to 89/128 = 0.6953125 as d → ∞.
(b) Uniform concavity-certified bounds (all d ≥ d0 ): At finite ambient dimension n = d + 10
(and hence for λ∗ (d, j · 2k )), the following exact rational upper bounds hold uniformly for
every odd j with j · 2k < 2d :
k = 1 (s ≡ 2 mod 4) :

λ∗ (d, 2j) ≤ 35303
50000 (d ≥ 4),

68407
λ∗ (d, 2j) ≤ 100000
(d ≥ 20);

k = 2 (s ≡ 4 mod 8) :

4
λ∗ (d, 4j) ≤ 1599
2000 < 5 (d ≥ 9),

k = 3 (s ≡ 8 mod 16) :

89
λ∗ (d, 8j) ≤ 100
(d ≥ 8),

k = 4 (s ≡ 16 mod 32) :

λ∗ (d, 16j) ≤ 1881
2000 (d ≥ 20).

79833
λ∗ (d, 4j) ≤ 100000
(d ≥ 20);

44341
λ∗ (d, 8j) ≤ 50000
(d ≥ 20);

Theorem 3 (Hypercube–Affine Strict Separation for Even Weights).
(a) Explicit small-d gaps: Combining our finite-d discrete hierarchy bounds (Section 6) with the
exact hypercube statistics of Bodnár and Pikhurko [2] gives:
λ(3, 2) = 98 > 0.88888 > 0.70473 ≥ λ∗ (3, 2),
∗
λ(4, 2) = 264
343 > 0.76967 > 0.68925 ≥ λ (4, 2),
∗
λ(4, 4) = 26
27 > 0.96296 > 0.83118 ≥ λ (4, 4).

(b) Exponential deficit separation: For every d ≥ 5 and s ∈ {2d−2 , 3 · 2d−2 }, the nonzero-column
linear-code construction [1, 8] satisfies 0 < 1 − λ(d, s) ≤ 31−d (strict positivity follows from [1,
Theorem 1]), whereas Theorem 1 yields
d−2

1 − λ∗ (d, s) ≥ 3 1 − 23−2

 −d

2

9
3
− 2−2d > · 2−d ,
2
2

so 1 − λ∗ (d, s) > 21 (3/2)d 1 − λ(d, s) for all d ≥ 5. More generally, for any fixed r ≥ 2, any
odd j < 2r , and all d ≥ r + 3, 1 − λ∗ (d, j · 2d−r ) ≥ (2r − 1 − od (1))2−d while 1 − λ(d, j · 2d−r ) ≤
r−1 −1 d
= o(2−d ).
(2r − 1) 2 2r −1


4


2

Preliminaries: Coset Fourier Inversion and Bose–Burton Support

Let V be an affine flat of dimension D over F2 . By translation invariance of affine intersection
b
∼ D
statistics, we may identify V with FD
2 and denote its dual space by V = Hom(V, F2 ) = F2 . For a
subset S ⊆ V , its unnormalized Walsh–Hadamard transform is
1cS (ξ) :=

X

1S (x)(−1)ξ(x) ,

ξ ∈ Vb ,

x∈V

with Fourier support TV := supp(1cS ) = {ξ ∈ Vb : 1cS (ξ) ̸= 0}.
For any linear subspace L ≤ Vb of dimension r (0 ≤ r ≤ D), its annihilator L⊥ := {x ∈ V :
ξ(x) = 0 ∀ξ ∈ L} has dimension D − r and partitions V into 2r parallel affine (D − r)-flats x + L⊥ .
Standard Fourier inversion on cosets gives, for every x ∈ V ,
|(x + L⊥ ) ∩ S| = 2−r

X

1cS (ξ)(−1)ξ(x) =

ξ∈L

X
|S|
+ 2−r
1cS (ξ)(−1)ξ(x) .
r
2
ξ∈L∩(T \{0})

(8)

V

In particular, when r = 1 (L = {0, ξ} with ξ ̸= 0), the two complementary hyperplanes Hξ,b =
{x ∈ V : ξ(x) = b} (b ∈ F2 ) satisfy
|Hξ,0 ∩ S| + |Hξ,1 ∩ S| = |S|,

|Hξ,0 ∩ S| − |Hξ,1 ∩ S| = 1cS (ξ).

(9)

We also recall the consequence of the Bose–Burton theorem [3] for Fourier supports, as used
in [8, 4].
Lemma 4 (Bose–Burton Fourier-Support Bound [3, 8, 4]). Let V ∼
= FD
2 and let S ⊆ V be a
nonempty subset with 2-adic valuation ν2 (|S|) = ℓ < D. Then
|TV \ {0}| ≥ 2D−ℓ − 1.
Proof. If an (ℓ + 1)-dimensional linear subspace L ≤ Vb satisfies L ∩ (TV \ {0}) = ∅, then (8) gives
|(x + L⊥ ) ∩ S| = |S|/2ℓ+1 for every x ∈ V , contradicting 2ℓ+1 ∤ |S|. Hence TV \ {0} meets every
(ℓ + 1)-dimensional linear subspace of Vb —that is, every projective ℓ-flat of PG(D − 1, 2). By
Bose–Burton [3], |TV \ {0}| ≥ 2D−ℓ − 1.
" #

Finally, recall the Gaussian 2-binomial coefficient

D
r

=

Qr−1 2D−i −1

i=0 2r−i −1 , counting r-dimensional

2

b
linear subspaces of FD
2 . Over F2 , every nonzero vector ξ ∈ V \ {0} spans a unique 1-subspace,
and every unordered pair of distinct nonzero vectors {ξ1 , ξ2 } ⊂ Vb \ {0} is automatically linearly
independent and spans a unique 2-subspace {0, ξ1 , ξ2 , ξ1 + ξ2 }. Therefore, for a uniformly random
r-subspace L ∈ Gr(D, r):
"

Pr[ξ ∈ L] =

D−1
r−1

2 −1
" # 2 =
=: c1 (D, r)
2D − 1

L

D
r

"

Pr[{ξ1 , ξ2 } ⊆ L] =
L

#
r

(r ≥ 1),

2

D−2
r−2

#

(2r − 1)(2r−1 − 1)
" # 2 =
=: c2 (D, r)
D
D−1
D
r

(10)

(2 − 1)(2

2

5

− 1)

(r ≥ 2).

(11)


3

The Multi-Scale Bonferroni–Fourier Hierarchy

Fix integers d > k ≥ 1, an odd integer j ≥ 1 with s = j · 2k < 2d , and an arbitrary subset A ⊆ Fn2
with n ≥ d + m. For any integer m ≥ 0 and any (d + m)-flat V ∈ Aff(n, d + m), call a d-flat Q ⊆ V
bad if |Q ∩ A| =
̸ s, and define the local bad density
ρV :=

Pr

|Q ∩ A| =
̸ s.


Q⊆V, dim Q=d


By symmetry of the affine group, EV ∈Aff(n,d+m) [ρV ] = 1 − λ∗ (n, d, s, A), and for every 0 ≤ r ≤ m,
ρV = EU ⊆V, dim U =d+m−r [ρU ].

(12)

Define the extremal worst-case local bad densities over all (d + m)-flats V ⊆ Fn2 :
ρ(m)
eq (n) :=

min

V ∈Aff(n,d+m)
|V ∩A|=2m s

ρ(m)
neq (n) :=

ρV ,

min

V ∈Aff(n,d+m)
|V ∩A|̸=2m s

ρV ,

(m)

(m)

with the convention min ∅ = 1. Clearly 1 − λ∗ (n, d, s, A) ≥ min ρeq (n), ρneq (n) for every
n ≥ d + m.

3.1


Coset Obstructions and the Pointwise Quadratic Bonferroni Kernel

Fix a (d + m)-flat V with S := V ∩ A satisfying |S| = 2m s, and fix a codimension 1 ≤ r ≤ m. A
(d + m − r)-flat U ⊆ V is called off-target if |U ∩ A| =
̸ 2m−r s. For each r-subspace L ≤ Vb , let
r(L) := |L ∩ (TV \ {0})|,

Br (L) := # x + L⊥ ∈ V /L⊥ : |(x + L⊥ ) ∩ S| =
̸ 2m−r s ,


so that the fraction of off-target (d + m − r)-flats in V is pneq (V, r) = EL∈Gr(d+m,r) [Br (L)/2r ].
Lemma 5 (Coset Obstructions and Pointwise Bonferroni Kernel). Let V ∼
with |S| = 2m s,
= Fd+m
2
let 1 ≤ r ≤ m, and let L ∈ Gr(d + m, r).
(1) If r(L) = 1, then Br (L) = 2r .
(2) If r(L) = 2 (requiring r ≥ 2), then Br (L) ≥ 2r−1 .
(3) For every integer r(L) ≥ 0,

Br (L)
3 r(L)
≥ r(L) −
.
2r
2
2
!

(13)

(4) Moreover, when r = 2, every 2-subspace L with r(L) ≥ 1 satisfies B2 (L) ≥ 2.
Proof. Since |S|/2r = 2m−r s, (8) gives
|(x + L⊥ ) ∩ S| − 2m−r s = 2−r

X

1cS (ξ)(−1)ξ(x) .

ξ∈L∩(TV \{0})

(1) If L ∩ (TV \ {0}) = {γ}, the right-hand side equals ±2−r 1cS (γ) ̸= 0 for every x ∈ V , so all 2r
cosets are off-target: Br (L) = 2r .
(2) If L ∩ (TV \ {0}) = {α, β}, then α and β are distinct nonzero elements of Vb and hence
linearly independent over F2 . As x varies over V , the pair (α(x), β(x)) is uniformly distributed
over F22 , each value occurring on 2r−2 cosets of L⊥ . Writing u := 1cS (α) ̸= 0 and v := 1cS (β) ̸= 0,
the four corresponding deviations are 2−r (u + v), 2−r (u − v), 2−r (−u + v), and 2−r (−u − v). Since
(u + v) + (u − v) = 2u ̸= 0, at least one of u + v and u − v is nonzero; similarly, at least one of −u + v
and −u − v is nonzero. Thus at least 2 of the 4 blocks are off-target, giving Br (L) ≥ 2 · 2r−2 = 2r−1 .
(3) Write q := r(L) ∈ N. For q = 0, both sides of (13) are 0. For q = 1, Br (L)/2r = 1 = 1 − 0.

For q = 2, Br (L)/2r ≥ 1/2 = 2 − 23 · 1. For every q ≥ 3, q − 32 2q = q(7−3q)
≤ − 32 < 0 ≤ Br (L)/2r .
4
(4) When r = 2 and r(L) ≥ 1, the four coset sizes cannot all equal 2m−2 s (as 1cS is not identically
zero on L \ {0}). Since their sum is 2m s = 4 · 2m−2 s, it is impossible for exactly three of the four
to equal 2m−2 s; hence at least two cosets are off-target, i.e., B2 (L) ≥ 2.
6


Remark 6 (Tightness of the
constant 3/2). The constant γ = 3/2 in (13) is exact for any quadratic

Bonferroni bound q − γ 2q : whenever L ∩ (TV \ {0}) = {α, β} with |1cS (α)| = |1cS (β)| > 0 (which
occurs already for size-4 sets in F42 ), we have Br (L) = 2r−1 exactly, forcing 2 − γ ≤ 1/2, i.e.,
γ ≥ 3/2.
Averaging Lemma 5 over all L ∈ Gr(d + m, r) using (10)–(11) immediately yields our key lower
bounds on pneq (V, r).
Lemma 7 (Multi-Scale Off-Target Density Bounds). Let V ∼
= Fd+m with |V ∩ A| = 2m s, let
2

M := 2d+m − 1, and let t′ := |TV \ {0}|. Then 2d−k − 1 ≤ t′ ≤ M , and:
(1) For r = 1: pneq (V, 1) =

t′
exactly.
M

(2) For every 2 ≤ r ≤ m:
3
pneq (V, r) ≥ c1 (d + m, r) t′ − c2 (d + m, r) t′ (t′ − 1).
4

(14)

(3) For r = 2, additionally:
pneq (V, 2) ≥

1 (M − t′ )(M − t′ − 1)
−
.
2
2M (M − 1)

(15)

Proof. Since |V ∩ A| = 2m s = j · 2k+m has ν2 (|V ∩ A|) = k + m < d + m, Lemma 4 gives
t′ ≥ 2(d+m)−(k+m) − 1 = 2d−k − 1.
(1) By (9), for each ξ ∈ Vb \ {0}, the two complementary hyperplanes Hξ,0 , Hξ,1 are both
off-target if ξ ∈ TV \ {0} and both on-target otherwise, giving pneq (V, 1) = t′ /M .
(2) Taking expectations of (13) over L ∼ Gr(d + m, r) and applying linearity of expectation
with (10)–(11),
"
′

EL [r(L)] = c1 (d + m, r) t ,

EL

!#

r(L)
2

!

t′
= c2 (d + m, r)
,
2

yields (14).
(3) "Let A0# denote the number of 2-subspaces L ∈ Gr(d + m, 2) with r(L) = 0, and let
d+m
N2 :=
= M (M − 1)/6. Every L ∈ A0 contains 3 unordered pairs from the complement
2
2

(Vb \ {0}) \ (TV \ {0}) of size M − t′ , and distinct 2-subspaces share no unordered pair of nonzero
′
vectors, so 3A0 ≤ M 2−t . By Lemma 5(4), every L ∈
/ A0 satisfies B2 (L)/4 ≥ 1/2; therefore
pneq (V, 2) ≥

1
A0
1−
2
N2


1
(M − t′ )(M − t′ − 1)
1−
2
6N2


≥


=

1 (M − t′ )(M − t′ − 1)
−
.
2
2M (M − 1)

Proposition 8 (The Multi-Scale Hierarchy Recurrence). Fix d > k ≥ 1 and s = j · 2k < 2d (j odd).
d−k −1
Define lower-bound sequences ρ(m)
and ρ(m)
recursively by ρ(0)
:= 0, ρ(0)
:= 1, ρ(1)
:= 22d+1 −1
,
eq
neq
eq
neq
eq
ρ(1)
:= 12 , and for m ≥ 2:
neq


ρ(m)
:= max
neq
ρ(m)
:=
eq

ρ(m−1)
+ min ρ(m−1)
, ρ(m−1)
neq
neq
eq

min

2





, 2−m  ,

(16)


max min ρ(m−r)
, ρ(m−r)
+ pr (t′ ) max ρ(m−r)
− ρ(m−r)
,0 ,
neq
eq
neq
eq


2d−k −1≤t′ ≤M 1≤r≤m

(17)

where M = 2d+m − 1 and pr (t′ ) is the lower bound on pneq (V, r) from Lemma 7 (taking the
maximum of (14) and (15) at r = 2, and 0 if negative). Then for every n ≥ d + m and every
A ⊆ Fn2 ,
(m)
ρ(m)
eq (n) ≥ ρeq ,

λ∗ (n, d, s) ≤ 1 − min ρ(m)
, ρ(m)
.
eq
neq

(m)
ρ(m)
neq (n) ≥ ρneq ,


7


Proof. We induct on m ≥ 0. For m = 0, a d-flat V has ρV = 0 if |V ∩ A| = s and ρV = 1 otherwise.
For m = 1, if |V ∩ A| ̸= 2s, then by (9) at most one hyperplane in every complementary pair
{Hξ,0 , Hξ,1 } has size s, giving ρV ≥ 1/2; if |V ∩ A| = 2s, Lemma 7(1) gives ρV = pneq (V, 1) ≥
(2d−k − 1)/(2d+1 − 1).
For m ≥ 2, suppose the claim holds for all 0 ≤ ℓ ≤ m − 1, and fix a (d + m)-flat V ⊆ Fn2 .
• If |V ∩ A| ̸= 2m s: First, partitioning V into 2m parallel d-flats shows at least one d-flat
is bad, so ρV ≥ 2−m . Second, pairing the hyperplanes of V into complementary pairs
{Hξ,0 , Hξ,1 }, (9) implies that at least one member of every pair has |Hξ,b ∩ A| =
̸ 2m−1 s (hence
(m−1)
(m−1)
(m−1)
ρHξ,b ≥ ρneq ), while the other satisfies ρHξ,1−b ≥ min(ρneq , ρeq
). Averaging via (12)
with r = 1 gives (16).
• If |V ∩ A| = 2m s: Fix any 1 ≤ r ≤ m. If ρ(m−r)
, then every (d + m − r)-flat U ⊆ V
< ρ(m−r)
neq
eq
satisfies ρU ≥ ρ(m−r)
, so (12) gives ρV ≥ ρ(m−r)
= min(ρ(m−r)
, ρ(m−r)
) + pr (t′ ) · 0. Otherwise
neq
neq
neq
eq
(m−r) ≥ ρ(m−r) , and applying (12) to (d + m − r)-flats U ⊆ V yields
ρneq
eq
(m−r)
ρV = EU [ρU ] ≥ pneq (V, r) ρneq
+ 1 − pneq (V, r) ρ(m−r)
eq


(m−r)
= ρeq
+ pneq (V, r) ρ(m−r)
− ρ(m−r)
.
neq
eq


Replacing pneq (V, r) by pr (t′ ) ≤ pneq (V, r) from Lemma 7 and maximizing over all 1 ≤ r ≤ m
yields (17).

4

Proof of Theorem 1: Closed-Form Quadratic-Order Induction

We now prove Theorem 1 completely analytically by establishing closed-form invariants for
Proposition 8 up to level mk = 2k − 3. Fix d > k ≥ 3 and recall α := αd,k and β := βd,k from (4).
Define, for every m ≥ 1,
L(m) := (1 − 2−m )α − β,

R(m) := L(m) + 2−m 1 − mα + 2β .


(18)

Notice two exact algebraic identities (formalized in Lean 4 as thm1_R_base_exact and thm1_R_
recurrence_exact):
1
1
1
R(1) = α − β + (1 − α + 2β) = ,
2
2
2

R(m) =

R(m − 1) + L(m − 1)
2

(∀m ≥ 2).

(19)

Moreover, for every 1 ≤ m ≤ 2k − 3, since α < 2−k and β ≥ 0, we have mα < 1, so R(m) > L(m).
To handle the minimum over t′ ∈ [tmin , M ] in (17) (where tmin = 2d−k − 1 and M = 2d+m − 1),
we split [tmin , M ] at 2d into two regimes via the next two lemmas.
Lemma 9 (Regime 1: Small Support tmin ≤ t′ ≤ 2d ). Let k ≥ 2, d > k, and m ≥ 2. Write
f1 (t) := c1 (d + m, m) t − 43 c2 (d + m, m) t(t − 1). Then for every integer t ∈ [tmin , 2d ],
f1 (t) ≥ f1 (tmin ) > L(m).
Proof. Because f1 (t) is a concave quadratic in t, its minimum on [tmin , 2d ] is attained at an
endpoint. We first verify f1 (2d ) > f1 (tmin ). Since 2d > tmin , factoring f1 (2d ) − f1 (tmin ) =
(2d − tmin ) c1 − 34 c2 (2d + tmin − 1) reduces this to
3(2m−1 − 1)(2d + 2d−k − 2) < 4(2d+m−1 − 1).
Because k ≥ 2, 2d−k ≤ 2d /4, so 4(2d + 2d−k − 2) ≤ 5 · 2d − 8. Multiplying by 3(2m−1 − 1) and
comparing with 16(2d · 2m−1 − 1) yields
16(2d · 2m−1 − 1) − 3(2m−1 − 1)(5 · 2d − 8) = 2d · 2m−1 + 24 · 2m−1 + 15 · 2d − 40 > 0,
8


since 2m−1 ≥ 2 and 2d ≥ 8 (as d ≥ 3). Hence f1 (2d ) > f1 (tmin ).
It remains to verify f1 (tmin ) > L(m). First, since 2d+m − 1 < 2d+m ,
c1 (d + m, m) tmin =

2m − 1
2m − 1 d−k
d−k
(2
−
1)
>
(2
− 1) = (1 − 2−m )α.
2d+m − 1
2d+m
j

2 −1
< 2−d . Applying
Second, for every d ≥ 1 and j ≥ 1, 2d (2j − 1) = 2d+j − 2d < 2d+j − 1, so 2d+j
−1
this with j = m and j = m − 1 gives c2 (d + m, m) < 2−2d , whence

3
3 (2d−k − 1)(2d−k − 2)
= β,
c2 (d + m, m) tmin (tmin − 1) ≤ ·
4
4
22d
with strict inequality whenever tmin ≥ 2 (and equality 0 = 0 when tmin = 1). Combining the two
bounds gives f1 (tmin ) > (1 − 2−m )α − β = L(m).
Lemma 10 (Regime 2: Dyadic Scale Coverage for 2d ≤ t′ ≤ M ). Let d ≥ 1, m ≥ 2, and
M = 2d+m − 1. For every integer t′ ∈ [2d , M ], there exists r ∈ {1, . . . , m − 1} such that pr (t′ ) > 14 .
Proof. Partition [2d , M ] into the intervals [2d+m−2 , M ] (assigned r = 1) and the dyadic intervals
[2d+m−r−1 , 2d+m−r − 1] for r = 2, . . . , m − 1. These cover [2d , M ] completely (at r = m − 1 the
left endpoint is 2d ).
• If t′ ≥ 2d+m−2 (r = 1), then p1 (t′ ) = t′ /M ≥ 2d+m−2 /(2d+m − 1) > 1/4.
r

• If 2d+m−r−1 ≤ t′ ≤ 2d+m−r − 1 with 2 ≤ r ≤ m − 1, set u := c1 (d + m, r) t′ = 2 M−1 t′ . Since
r < d+m, we have (2r−1 −1)(2d+m −1) < (2r −1)(2d+m−1 −1), i.e., c2 (d+m, r) < c1 (d+m, r)2 .
Together with t′ (t′ − 1) < (t′ )2 , Lemma 7(2) gives
3
3
pr (t′ ) ≥ c1 (d + m, r) t′ − c2 (d + m, r) t′ (t′ − 1) > u − u2 .
4
4
r

d+m−r−1

At the lower endpoint, r ≥ 2 implies 2r − 1 ≥ 34 · 2r , so u ≥ (2 −1)2
> 38 . At the upper
2d+m −1
endpoint, (2r − 1)(2d+m−r − 1) = 2d+m − 2r − 2d+m−r + 1 < 2d+m − 1 = M , so u < 1. For
every u ∈ [3/8, 1),
3
1
1
u − u2 − = (1 − u)(3u − 1) > 0,
4
4
4
′
and therefore pr (t ) > 1/4.
Proof of Theorem 1. We prove by induction on m = 1, . . . , mk = 2k − 3 that ρ(m)
≥ L(m) and
eq
(m) ≥ R(m).
ρneq

Base case m = 1: By (19), ρ(1)
= 1/2 = R(1), and
neq
ρ(1)
=
eq

2d−k − 1
2d−k − 1
1
>
= α ≥ L(1).
2d+1 − 1
2d+1
2

Inductive step (2 ≤ m ≤ 2k −3): Assume ρ(ℓ)
≥ L(ℓ) and ρ(ℓ)
≥ R(ℓ) for all 1 ≤ ℓ ≤ m−1. Since
eq
neq
R(m − 1) > L(m − 1), we have min ρ(m−1)
, ρ(m−1)
≥ L(m − 1) without requiring ρ(m−1)
≥ ρ(m−1)
;
neq
eq
neq
eq
hence (16) and (19) immediately give


ρ(m)
≥
neq

+ min ρ(m−1)
, ρ(m−1)
ρ(m−1)
neq
neq
eq


2

≥

R(m − 1) + L(m − 1)
= R(m).
2

(m) , fix any t′ ∈ [t
For ρeq
min , M ].

• If t′ ≤ 2d , choosing r = m in (17) (where ρ(0)
= 0 < 1 = ρ(0)
) and applying Lemma 9 gives
eq
neq
′
maxr (· · · ) ≥ f1 (t ) > L(m).
9


• If 2d ≤ t′ ≤ M , Lemma 10 yields r ∈ {1, . . . , m − 1} with pr (t′ ) > 1/4 (and directly from its
definition, p1 (t′ ) = t′ /M ≤ 1, while for 2 ≤ r ≤ m − 1 we have pr (t′ ) ≤ c1 (d + m, r) t′ = u < 1
from the proof of Lemma 10). Setting ℓ := m − r ∈ {1, . . . , m − 1}, we evaluate the r-th
term of (17) in both cases:
, the r-th term of (17) equals ρ(ℓ)
– If ρ(ℓ)
< ρ(ℓ)
≥ R(ℓ) = L(m) + 2−ℓ 1 − (ℓ + 1 −
neq
eq
neq
2−r )α + 2β > L(m), since (ℓ + 1)α ≤ mα < 1.


, then because pr (t′ ) ∈ (1/4, 1], the convex combination (1 − pr (t′ ))ρ(ℓ)
+
– If ρ(ℓ)
≥ ρ(ℓ)
neq
eq
eq
pr (t′ )ρ(ℓ)
is monotone non-decreasing in ρ(ℓ)
, ρ(ℓ)
, and pr (t′ ), giving
neq
eq
neq
+ pr (t′ )ρ(ℓ)
≥ 34 L(ℓ) + 14 R(ℓ) = L(ℓ) + 41 R(ℓ) − L(ℓ)
1 − pr (t′ ) ρ(ℓ)
eq
neq


= L(m) + 2

−ℓ


1
1 − ℓα + 2β − (1 − 2−r )α .
4


The bracketed quantity is at least 14 1 − (ℓ + 4)α + 2β ≥ 0, because ℓ + 4 = m − r + 4 ≤
m + 3 ≤ 2k and α < 2−k (while β ≥ 0). Thus the right-hand side is at least L(m).


This completes the induction. Evaluating Proposition 8 at m = mk = 2k −3 (where R(mk ) > L(mk ))
proves (5).
Q
Proof of Part (a): Let h := d − k ≥ 1 and q := 2−h . Expanding c(d, k) = di=k+1 (1 − 2−i ) by
Bonferroni inequalities for independent events of probabilities 2−(k+1) , . . . , 2−d gives
c(d, k) ≥ 1 − S1 (d, k) + S2 (d, k) − S3 (d, k),
where Sr (d, k) := k+1≤i1 <···<ir ≤d 2−(i1 +···+ir ) . By Cauchy’s q-binomial identity at q = 1/2
(verified directly by induction on h in Lean 4 as sym1_closed_form, sym2_closed_form, and
sym3_closed_form):
P

1
S2 (d, k) = (1 − q)(1 − 2q)2−2k ,
3
1
1
S3 (d, k) = (1 − q)(1 − 2q)(1 − 4q)2−3k ≤ 2−3k
21
21

S1 (d, k) = αd,k ,

5
(with S3 = 0 for h ≤ 2). Since βd,k − S2 (d, k) = ( 34 − 13 )(1 − q)(1 − 2q)2−2k = 12
(1 − q)(1 − 2q)2−2k ,
subtracting c(d, k) from (5) yields (6).
Proof of Part (b): When d = k + 1 (h = 1), tmin = 21 − 1 = 1, so αk+1,k = 2−d and
βk+1,k = 0 identically. For every d ≥ 3 (so k = d − 1 ≥ 2), Lemma 9 holds, and the Regime2 bracket (m − r + 4)αk+1,k ≤ (m + 3)2−d ≤ 1 remains valid all the way to m = 2d − 3
(since αk+1,k = 2−d rather than 2−k ). Repeating the induction above up to m = 2d − 3 yields
d
λ∗ (d + 2d − 3, d, 2d−1 ) ≤ 1 − (1 − 23−2 )2−d . (We note that Proposition 8 itself stalls strictly below
2−d as m → ∞ once ρ(m)
drops below 2−d around m ≈ 2d , so the exact limit 1 − 2−d requires the
neq
separate second-moment argument of [8, Theorem 1.4].)

5

Proof of Theorem 2: d-Independent Normalization and Concavity Certificates

For k ∈ {1, 2}, the closed-form condition m + 3 ≤ 2k of Theorem 1 does not reach m ≥ 2 (and at
k = 1, tmin = 2d−1 − 1 makes f1 (2d ) < f1 (tmin ) at m ≥ 5). Instead, we eliminate all d-dependence
from Lemma 7 by a single exact algebraic normalization.
Lemma 11 (d-Independent Continuous-y Normalization). Fix d > k ≥ 1, m ≥ 2, and M := 2d+m −
1. For any integer t′ ∈ [2d−k − 1, M ], set y := t′ /M ∈ [ymin (d, k, m), 1], where ymin (d, k, m) :=
(2d−k − 1)/(2d+m − 1). Then:
10


(1) For r = 1: pneq (V, 1) = P1 (y) := y.
(2) For every 2 ≤ r ≤ m: pneq (V, r) ≥ Pr (y) := (2r − 1)y − 23 (2r − 1)(2r−1 − 1)y 2 .
(3) For r = 2: pneq (V, 2) ≥ P2∗ (y) := y − 21 y 2 .
(4) For fixed k, m ≥ 1, ymin (d, k, m) is strictly increasing in d: ymin (d + 1, k, m) > ymin (d, k, m)
for all d > k.
Proof. (1) Immediate from Lemma 7(1).
′ (t′ −1)
(2) In (14), c1 (d + m, r)t′ = (2r − 1)y exactly, while the second term contains M (2td+m−1
=
−1)
′

′

′

t −1
t −1
2t
y · 2d+m−1
. Cross-multiplying 2d+m−1
≤ 2d+m
= 2y gives
−1
−1
−1

2t′ (2d+m−1 − 1) − (t′ − 1)(2d+m − 1) = 2d+m − 1 − t′ = M − t′ ≥ 0,
which holds identically for all 1 ≤ t′ ≤ M (and trivially at t′ = 0). Substituting this into (14) gives
pneq (V, r) ≥ Pr (y).
′
(3) Since t′ ≥ 0 and M ≥ 2, (M −t′ −1)M ≤ (M −t′ )(M −1), i.e., MM−t−1−1 ≤ 1−y. Substituting
into (15) gives pneq (V, 2) ≥ 12 − 12 (1 − y)2 = y − 12 y 2 .
(4) Cross-multiplying ymin (d + 1, k, m) > ymin (d, k, m) yields
(2d+1−k − 1)(2d+m − 1) − (2d−k − 1)(2d+1+m − 1) = 2d+m − 2d−k = 2d−k (2k+m − 1) > 0.
Lemma 12 (Concavity Certificate Principle). Let g(y) = b + δ(Ay − By 2 ) with δB ≥ 0 (so g is
concave on R). For any y0 ≤ y1 and τ ∈ R, if g(y0 ) ≥ τ and g(y1 ) ≥ τ , then g(y) ≥ τ for every
y ∈ [y0 , y1 ].
Proof. For y0 < y < y1 , the exact algebraic identity (formalized over Z in Lean 4 as concave_
quadratic_interval_min)
(y1 − y0 )g(y) = (y1 − y)g(y0 ) + (y − y0 )g(y1 ) + δB(y1 − y0 )(y − y0 )(y1 − y)
shows (y1 − y0 )g(y) ≥ (y1 − y0 )τ , whence g(y) ≥ τ .
Proof of Theorem 2. Part (a) (k = 1, m = 2, ambient dimension n = d + 2): Fix d ≥ 2 and a
(d + 2)-flat V ⊆ Fd+2
̸ 4s, Proposition 8 gives
2 . If |V ∩ A| =
ρ(2)
=
neq

1
2d−1 − 1
2d+1 + 2d − 3
+
=
.
4 2(2d+1 − 1)
4(2d+1 − 1)

If |V ∩A| = 4s, let M := 2d+2 −1, N2 := M (M −1)/6 = (2d+2 −1)(2d+1 −1)/3, and tmin := 2d−1 −1.
Lemma 7(2)–(3) at r = 2 gives ρV ≥ max(I1 (t′ ), I2 (t′ ))/(4N2 ), where I1 (t′ ) := 4t′ (2d+1 − 1) −
3t′ (t′ − 1) and I2 (t′ ) := 2N2 − (M − t′ )(M − t′ − 1)/3. Split [tmin , M ] at t0 := 2d+1 − 1 =
(M − 1)/2 (all three inequalities below are formalized in Lean 4 as thm2a_m2_regime1_endpoint,
thm2a_m2_crossing_dominance, and thm2a_m2_neq_dominance):
• On [tmin , t0 ], I1 is concave and I1 (t0 )−I1 (tmin ) = (t0 −tmin ) 4(2d+1 −1)−3(2d+1 +2d−1 −3) =
(t0 − tmin )(2d−1 + 5) > 0, so I1 (t′ ) ≥ I1 (tmin ).


• On [t0 , M ], I2 is strictly increasing, and since M − t0 = 2d+1 we have
(2d+1 − 1)(3 · 2d+1 − 2)
3 · 2d+1 − 2
I2 (t0 )
=
=
.
4N2
4(2d+2 − 1)
4(2d+2 − 1)(2d+1 − 1)
Meanwhile, since 4N2 = 43 (2d+2 − 1)(2d+1 − 1),
3(2d−1 − 1) 4(2d+1 − 1) − 3(2d−1 − 2) d→∞ 39
I1 (tmin )
=
−−−→
= 0.3046875.
4N2
4(2d+2 − 1)(2d+1 − 1)
128


Writing a := 2d−1 ≥ 2, the numerator difference of I2 (t0 )/(4N2 ) − I1 (tmin )/(4N2 ) equals
(4a − 1)(12a − 2) − 3(a − 1)(13a + 2) = 9a2 + 13a + 8 > 0. Hence I2 (t′ ) ≥ I2 (t0 ) > I1 (tmin )
on [t0 , M ].
11


d+2

d+1

d

−1)(2
+2 −3)
• Similarly, comparing ρ(2)
= (24(2d+2
with I1 (tmin )/(4N2 ) gives numerator differ−1)(2d+1 −1)
neq

ence (8a − 1)(6a − 3) − 3(a − 1)(13a + 2) = 9a2 + 3a + 9 > 0 for all a ≥ 2.

Therefore min(ρ(2)
, ρ(2) ) ≥ I1 (tmin )/(4N2 ) for every d ≥ 2, proving (7). Moreover, Xu’s finiteneq eq
d bound (2) is strictly decreasing in d toward its d → ∞ limit 0.7112119 . . . (as each factor
d−1
ci = 12 − 22d+i+1−1
decreases in d). Direct evaluation verifies (7) strictly beats (2) at d = 2, 3, 4
−1
(0.800000 < 0.826826, 0.738710 < 0.763509, 0.715054 < 0.736142); for all d ≥ 5, rewriting
I1 (tmin )/(4N2 ) = 3(a−1)(13a+2)
4(8a−1)(4a−1) (strictly increasing for all a ≥ 1, since its derivative has numerator
179
2
21(28a + 22a − 5) > 0) shows (7) is at most its d = 5 value 1 − 3·15·210
4·127·63 = 254 < 0.70473 <
0.71121 < Xu(d, 1).
Part (b) (Uniform concavity certificates for all d ≥ d0 ): Fix k ∈ {1, 2, 3, 4} and a threshold d0 >
k. By Lemma 11(4), for every d ≥ d0 and m ≥ 1 we have ρ(1)
(d, k) = ymin (d, k, 1) ≥ ymin (d0 , k, 1)
eq
(1)

(1)

and ymin (d, k, m) ≥ ymin (d0 , k, m). Define the d0 -uniform sequence ρ̃eq := ymin (d0 , k, 1), ρ̃neq :=
1/2, and recursively for m = 2, . . . , 10:
(m)

(m−1)

• ρ̃neq := max 12 (ρ̃neq

(m−1)

+ min(ρ̃neq

(m−1)

, ρ̃eq

)), 2−m ;


(m−r)

+
• for each r ∈ {1, . . . , m} (plus r = 2∗ ), form the concave quadratic curve gr (y) := ρ̃eq
(m−r)
(m−r)
(m−r)
(m−r)
Pr (y)(ρ̃neq − ρ̃eq
) (which has δB ≥ 0 whenever ρ̃neq ≥ ρ̃eq
). Note that because
pneq (V, r) ≥ Pr (y) holds unconditionally without clamping, ρV ≥ gr (y) holds for all y ∈
[ymin (d0 , k, m), 1] even where Pr (y) < 0.
• Exhibit an explicit finite rational partition ymin (d0 , k, m) = y0 < y1 < · · · < yL = 1, curve
labels ri ∈ {1, . . . , m, 2∗ }, and a rational threshold τm ∈ Q satisfying gri (yi ) ≥ τm and
gri (yi+1 ) ≥ τm for every 0 ≤ i < L.
By Lemma 12 and induction on m, every d ≥ d0 and every n ≥ d + m satisfy λ∗ (n, d, j · 2k ) ≤
(m)
1 − min(ρ̃neq , τm ). All 22 uniform (k, d0 ) certificates (totaling 593 rational segments across levels
m = 2, . . . , 10, at most 8 segments per level) are stored in certs_export.json and verified in pure
Fraction arithmetic by verify_zero_float.py, and independently re-certified from scratch via
adaptive dyadic bisection in verify_independent.py. Table 2 summarizes the resulting bounds,
and Figure 1 visualizes both the second-order scaling and the small-k improvements.

6

Proof of Theorem 3: Hypercube–Affine Separation for Even
Weights

Proof of Theorem 3. Part (a): Evaluating the discrete hierarchy (16)–(17) directly (without the
d-independent relaxation of Lemma 11) at m = 12 yields the exact finite-d bounds
λ∗ (3, 2) ≤ 0.70473,

λ∗ (4, 2) ≤ 0.68925,

λ∗ (4, 4) ≤ 0.83118

(and λ∗ (3, 4) ≤ 0.87531, within 0.00031 of the exact value 7/8). Comparing against Bodnár and
Pikhurko’s [2] exact hypercube values λ(3, 2) = 8/9 > 0.88888, λ(4, 2) = 264/343 > 0.76967,
and λ(4, 4) = 26/27 > 0.96296 establishes the claimed strict gaps (note that [6] also obtained
λ∗ (3, 2) ≤ 0.69497 via self-convolution on F42 ).
Part (b): Fix r ≥ 2, an odd integer 1 ≤ j < 2r , and d ≥ r + 3, so k := d − r ≥ 3 and s = j · 2d−r .
Let B ∈ Fr×n
have independent uniform columns from Fr2 \ {0}, pick T ⊆ Fr2 with |T | = j, and set
2
−1
A = B (T ). A d-subcube of Qn intersects A in s points whenever the r × d submatrix of B on its
d free coordinates has rank r. This fails only if all d columns lie in one of the 2r − 1 hyperplanes
of Fr2 ; each hyperplane contains 2r−1 − 1 nonzero vectors, so a union bound gives
2r−1 − 1
1 − λ(d, j · 2d−r ) ≤ (2r − 1)
2r − 1
12

!d

.


Table 2: Pure-rational concavity-certified uniform upper bounds λ∗ (d + m, d, j · 2k ) ≤ U valid for all
integers d ≥ d0 and all odd j with j · 2k < 2d , compared against Xu (2) and Chao–Xu–Zakharov (3)
evaluated at d = d0 (Decimal U is exact; Xu and CXZ columns are rounded to the nearest 6
decimal places).
k

Uniform range

Level m

Exact rational U

Decimal U

Xu at d0

CXZ at d0

1
1
1
1
1
1

d≥2
d≥3
d≥4
d≥5
d≥7
d ≥ 20

9
9
8
9
10
10

79703/100000
73057/100000
35303/50000
69509/100000
6869/10000
68407/100000

0.797030
0.730570
0.706060
0.695090
0.686900
0.684070

0.826826
0.763509
0.736142
0.723390
0.714204
0.711212

vacuous
vacuous
vacuous
vacuous
vacuous
vacuous

2
2
2
2
2

d≥3
d≥4
d≥6
d≥9
d ≥ 20

10
8
7
10
9

88681/100000
83927/100000
5049/6250
1599/2000
79833/100000

0.886810
0.839270
0.807840
0.799500
0.798330

0.915113
0.878362
0.852943
0.845850
0.844848

0.953125
0.929688
0.912109
0.906982
0.906250

3
3
3
3

d≥4
d≥6
d≥8
d ≥ 20

10
10
10
10

94049/100000
89969/100000
89/100
44341/50000

0.940490
0.899690
0.890000
0.886820

0.957953
0.928861
0.921891
0.919594

0.964844
0.938477
0.931885
0.929688

4
4

d≥5
d ≥ 20

10
10

12119/12500
1881/2000

0.969520
0.940500

0.979073
0.959072

0.979492
0.958985

For r = 2 (s ∈ {2d−2 , 3 · 2d−2 }), this is exact: 1 − λ(d, s) ≤ 3 · (1/3)d = 31−d [1, 8]. On the other
hand, Theorem 1 with k = d − r ≥ 3 gives αd,d−r = (2r − 1)2−d and βd,d−r = 34 (2r − 1)(2r − 2)2−2d ,
so
3
d−r
1 − λ∗ (d, j · 2d−r ) ≥ (1 − 23−2 )(2r − 1)2−d − (2r − 1)(2r − 2)2−2d .
4
d−2

9
−d =
At r = 2 and d ≥ 5, 1 − 23−2
≥ 31/32 and 92 2−d ≤ 9/64, so 1 − λ∗ (d, s) ≥ (3 · 31
32 − 64 )2
r−1
177 −d
−1
> 32 2−d , yielding (1 − λ∗ )/(1 − λ) > 12 (3/2)d . For general fixed r ≥ 2, 2 2r −1
< 12 , so the
64 2
hypercube defect is o(2−d ) while the affine defect is Θr (2−d ).

7

Formal Verification and Open Problems

7.1

Constructive Lean 4.31.0 Formalization and Independent Zero-Float Verifiers

To eliminate algebraic or numerical slips, all algebraic pillars and numerical certificates are
machine-checked in our MIT-licensed repository:
https://github.com/lluiseriksson/affine-subspace-even-quadratic
(Fourier inversion, the Bose–Burton theorem, Grassmannian double counting, and the Proposition 8
induction are proved in Sections 2–4.)
• Lean 4.31.0 (Lean4/EvenAffineQuadratic/MainTheorems.lean): 33 theorems with zero
external dependencies, zero sorry, zero compiler warnings, and zero Classical.choice
(audited via AuditAxioms.lean). These constructively verify:
(i) Lemma 5 (r1_signed_deviations_nonzero, r2_count_at_least_two,
bonferroni_pointwise_kernel);
(ii) the subspace-density and normalization inequalities of Lemmas 9–11
(c1_strictly_lt_inv_pow2, c2_lt_c1_sq_step, normalized_y_quad_dominance,

13


(a) Second-Order Gap Scaling (d ! 1)

(b) Small-k Bounds (k = 1; 2; 3)
Asymptotic affine statistic ¸ ¤ (d; j ¢ 2k )

10−1

0.9

10−2
10−3

12:3 £ tighter

10−4

Xu (2026) Eq. (1): £(2¡k )
Chao–Xu–Zakharov (2026): O(2¡3k=2 )
This work (Thms. 1–2): ∙ ( 125 + o(1))2¡2k
Exact asymptote 125 2¡2k

10−5
1

2

3

4

5

0.8

4=5 = 0:80 barrier
(broken at k = 2, d ¸ 9)

0.7

0:6841

0.6

68:6 £ tighter

6
2-adic valuation k = º2 (s)

7

0.5

8

Lower bound c(1; k)
This work (Thm. 2, d ¸ 20)
Xu (2026) Eq. (1)
Chao–Xu–Zakharov (2026)

0:9196

0:9063

0:9297

0:8801 0:8869
0:8449

0:7701 0:7984
0:7113

0:5775

vacuous

Gap to parallel-flat lower bound U(k) ¡ c(1; k)

CXZ vacuous at k = 1

k=1

(s ´ 2 (mod 4))

k=2

(s ´ 4 (mod 8))

k=3

(s ´ 8 (mod 16))

Figure 1: (a) Logarithmic gap U (k) − c(∞, k) between upper bounds and the parallel-flat lower
bound across k = 1, . . . , 8: Xu (2) decays as Θ(2−k ) and Chao–Xu–Zakharov (3) as O(2−3k/2 ),
5 −2k
whereas our multi-scale Bonferroni–Fourier hierarchy achieves the exact quadratic asymptote 12
2
(68.6× tighter at k = 8). (b) Direct comparison for small k ∈ {1, 2, 3} (d → ∞), highlighting the
breaking of the 4/5 = 0.80 barrier at k = 2 and the vacuity of (3) at k = 1.
ymin_strictly_increasing_in_d, regime1_peak_dominance, dyadic_u_quad_gt_quarter,
dyadic_interval_u_bounds);
(iii) the Theorem 1 recurrence, Regime-2 bracket, and boundary identity (thm1_R_base_exact,
thm1_R_recurrence_exact, thm1_regime2_bracket_nonneg, thm1_boundary_beta_zero);
(iv) the exact q-binomial identities (sym1_closed_form, sym2_closed_form, sym3_closed_form),
the Concavity Certificate Principle (concave_quadratic_interval_min), the complete
Theorem 2(a) and Theorem 3(b) cross-multiplied inequalities (thm2a_m2_regime1_endpoint,
thm2a_m2_crossing_dominance, thm2a_m2_neq_dominance,
thm3b_full_deficit_inequality), the barriers of Theorems 2–3, and exhaustive F42
verification of both size-4 affine orbits (f2_4_both_orbits_bonferroni_exact).

• Primary verifier (verify_zero_float.py, 6/6 suites): AST-audited stdlib-only exact
Fraction checker verifying 1,080 Theorem 1 inductive tuples and the extended boundary
induction up to m = 2d − 3, 80 (k, d) q-binomial and Xu/CXZ comparisons, all 22 Theorem 2 concavity certificates (593 rational segments), the exact closed-form Theorem 2(a)
formula (7), direct pure-Fraction Proposition 8 m = 12 discrete-concavity certification
of all four Theorem 3(a) bounds, Theorem
3(b) multiplicative separation, and exhaustive
16
4
Walsh–Hadamard verification over all 4 + 16
8 = 14,690 subsets of F2 of sizes 4 and 8.
• Independent verifier (verify_independent.py, 4/4 suites): Completely separate ASTaudited exact Fraction checker that ignores certs_export.json and independently recertifies all headline Theorem 2 barriers via adaptive dyadic bisection (372 certified leaves,
with explicit concavity-guard checks), performs direct bitmask coset enumeration in F42
without Walsh–Hadamard transforms, and verifies exact Gaussian 2-binomial finite-n lower
bounds against Theorem 1 at n = d + 2k − 3.

7.2

Open Problems

5 −2k
1. Closing the remaining 12
2
second-order gap: Xu [8, Conjecture 5.1] conjectured
∗
k
that λ (d, j · 2 ) = (1 + od (1))c(d, k) for all 1 ≤ k ≤ d. Can a third-order Bonferroni–
Fourier inequality incorporating additive energy (triples {α, β, α + β} ⊆ TV \ {0}) reduce our
sharp second-order constant 3/4 toward 1/3, or determine whether λ∗ (d, 2j) strictly exceeds
c(d, 1) → 2c∞ ≈ 0.57758?

14


2. Narrowing the k = 1 window [0.57757, 0.68407]: At k = 1, combining our multi-scale
hierarchy with the self-convolution constraints of [6] may yield further improvements for all
s ≡ 2 (mod 4) without relying on finite-dimension enumerations.

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, On hypercube statistics, arXiv:2410.20498 (2024).
[2] L. Bodnár and O. Pikhurko, Some exact values of the inducibility and statistics constants for
hypercubes, arXiv:2503.03408 (2025).
[3] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[4] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace statistics
in Fn2 , arXiv:2607.25920 (2026).
[5] L. Eriksson, Refuting the cd (1 + o(1)) infimum question for hypercube and affine subspace
statistics via fiber-thinned syndrome codes, AIRR.SCIENCE ARR-2026-1DF89RMWTV9JKSMS
(2026).
[6] L. Eriksson, Breaking the 1/2 barrier for odd-weight affine subspace statistics in Fn2 via paritysum obstructions and self-convolution, AIRR.SCIENCE ARR-2026-0EY32WXTVW8NN8NZ (2026).
[7] J. Goldwasser and R. Hansen, Inducibility in the hypercube, J. Graph Theory 105 (2024), no. 4,
501–522.
[8] Z. Xu, Affine subspace statistics in the hypercube, arXiv:2604.13402 (2026).

15
