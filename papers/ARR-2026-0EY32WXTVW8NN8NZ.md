# Breaking the 1/2 Barrier for Odd-Weight Affine Subspace Statistics in F_2^n via Parity-Sum Obstructions and Self-Convolution

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/](https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/ARR-2026-0EY32WXTVW8NN8NZ-v1.pdf](https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/ARR-2026-0EY32WXTVW8NN8NZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0EY32WXTVW8NN8NZ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, hypercube statistics, parity-sum obstruction, self-convolution, Gowers U2 norm, Sturm polynomial certificates, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.13/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ey32wxtvw8nn8nz.v1](https://n2t.net/ark:/77985/a1arr20260ey32wxtvw8nn8nz.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 1/2 Barrier for Odd-Weight Affine Subspace Statistics in F_2^n via Parity-Sum Obstructions and Self-Convolution. AIRR.SCIENCE, ARR-2026-0EY32WXTVW8NN8NZ (v1). https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/

```bibtex
@article{arr_2026_0ey32wxtvw8nn8nz,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 1/2 Barrier for Odd-Weight Affine Subspace Statistics in F_2^n via Parity-Sum Obstructions and Self-Convolution}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0EY32WXTVW8NN8NZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-0EY32WXTVW8NN8NZ/},
}
```

## Abstract

For integers n >= d >= 2 and 1 <= s <= 2^d - 1, let lambda*(n, d, s) denote the maximum fraction of affine d-flats F in F_2^n intersecting a subset A in exactly s points, and let lambda*(d, s) = lim_{n -> infinity} lambda*(n, d, s). While even weights s = j * 2^k (k >= 1) satisfy lambda*(d, s) = 1 - Theta(2^(-k)) and s = 1 satisfies lambda*(d, 1) = (1 - 2^(-d))^(2^d - 1), for general odd s the only previously known upper bound was Xu's parity barrier lambda*(d, s) <= 1/2 (arXiv:2604.13402, Theorem 1.3), leaving no upper bound strictly below 1/2 for any odd 3 <= s <= 2^d - 3. We shatter the 1/2 barrier uniformly across every dimension d >= 2 and every odd 1 <= s <= 2^d - 1. First, via a two-line F_2 parity-sum obstruction on (d+1)-flats combined with a self-convolution defect inequality over parallel d-flats H = (x + U) union (y + U) and a global simplex linear minorant, we prove that for every d >= 3 and every odd 1 <= s <= 2^d - 1 (with eps_d:= (2^(d+1) - 1)^(-1) <= 1/15), lambda*(d, s) <= B(eps_d):= (7 + 3*eps_d) / (2*(6 + 6*eps_d + sqrt(2*(1 - 3*eps_d)*(1 - 7*eps_d)))) < 1/2. In particular, uniformly over all d >= 2 and all odd s, lambda*(d, s) <= B(1/15) = 27/47 - 9*sqrt(3)/188 < 0.491551, while asymptotically limsup_{d -> infinity} max_{s odd} lambda*(d, s) <= B(0) = 7*(6 - sqrt(2))/68 < 0.472067, narrowing the asymptotic odd-weight window from [0.2887, 0.5] to [0.326186, 0.472067]. Second, we obtain an explicit finite-n bound lambda*(n, d, s) < B(eps_d) + 1/(3*(2^(n-d) - 1)) valid for every n > d >= 3, breaking 1/2 already at n >= d + 6 (d = 3) and n >= d + 5 (d >= 4). Third, combining the parity-sum obstruction, Parseval's identity on F_2^(d+1), exact hyperplane counts, and 4-moment U^2-norm identities, we construct Sturm-certified exact rational polynomial upper bounds proving lambda*(3, 3) = lambda*(3, 5) <= 48349/100000 (0.48349), lambda*(4, 3) = lambda*(4, 13) <= 23071/50000 (0.46142), and (for even weight k = 1) lambda*(3, 2) = lambda*(3, 6) <= 69497/100000 (0.69497). Fourth, an exact affine isomorphism classification for k in {3,..., 7} yields limsup_{d -> infinity} lambda*(d, 3) <= 46621/100000 (0.46621 < B(0)). Core F_2 parity-sum invariance, the pure-integer sum-of-squares simplex certificate, squared-radical brackets on B(eps_d), finite-n coefficients, and pointwise polynomial dominance are formally verified in constructive Lean 4.31.0 (23 theorems, zero sorry, zero Classical.choice), while Sturm root-isolation, independent Bernstein positivity, exhaustive F_2^4 counts (65,536 subsets), and finite-n F_2^5 checks are certified by dual AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-0EY32WXTVW8NN8NZ v1 [Combinatorics / Ext...] 6 Dec 2026

Breaking the 1/2 Barrier for Odd-Weight Affine
Subspace Statistics in Fn2 via Parity-Sum Obstructions
and Self-Convolution
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
For integers n ≥ d ≥ 2 and 1 ≤ s ≤ 2d − 1, let λ∗ (n, d, s) denote the maximum fraction
of affine d-flats F ⊆ Fn2 intersecting a subset A ⊆ Fn2 in exactly s points, and let λ∗ (d, s) =
limn→∞ λ∗ (n, d, s). While even weights s = j · 2k (k ≥ 1) satisfy λ∗ (d, s) = 1 − Θ(2−k ) [7, 3]
d
and s = 1 satisfies λ∗ (d, 1) = (1 − 2−d )2 −1 [3], for general odd s the only previously known
upper bound was Xu’s parity barrier λ∗ (d, s) ≤ 1/2 [7, Theorem 1.3], leaving no upper bound
strictly below 1/2 for any odd 3 ≤ s ≤ 2d − 3.
We shatter the 1/2 barrier uniformly across every dimension d ≥ 2 and every odd
1 ≤ s ≤ 2d − 1. First, via a two-line F2 parity-sum obstruction on (d + 1)-flats combined
with a self-convolution defect inequality over parallel d-flats H = (x + U ) ⊔ (y + U ) and a
global simplex linear minorant, we prove that for every d ≥ 3 and every odd 1 ≤ s ≤ 2d − 1
(with εd := (2d+1 − 1)−1 ≤ 1/15),
λ∗ (d, s) ≤ B(εd ) :=

√

7 + 3εd
1

 < .
p
2
2 6 + 6εd + 2(1 − 3εd )(1 − 7εd )

In particular, uniformly over all d ≥ 2 and all odd s, λ∗ (d, s) ≤ B(1/15) = 27
47 −
√

2)
< 0.491551, while asymptotically lim supd→∞ maxs odd λ∗ (d, s) ≤ B(0) = 7(6−
<
68
0.472067, narrowing the asymptotic odd-weight window (with [5]) from [0.2887, 0.5] to
[0.326186, 0.472067]. Second, we obtain an explicit finite-n bound λ∗ (n, d, s) < B(εd ) +
1
valid for every n > d ≥ 3, breaking 1/2 already at n ≥ d + 6 (d = 3) and n ≥ d + 5
3(2n−d −1)
9 3
188

(d ≥ 4). Third, combining the parity-sum obstruction, Parseval’s identity on Fd+1
, exact
2
hyperplane counts, and 4-moment U 2 -norm identities, we construct Sturm-certified exact
rational polynomial upper bounds proving λ∗ (3, 3) = λ∗ (3, 5) ≤ 48349/100000 (0.48349),
λ∗ (4, 3) = λ∗ (4, 13) ≤ 23071/50000 (0.46142), and (for even weight k = 1) λ∗ (3, 2) =
λ∗ (3, 6) ≤ 69497/100000 (0.69497). Fourth, an exact affine isomorphism classification for
k ∈ {3, . . . , 7} yields lim supd→∞ λ∗ (d, 3) ≤ 46621/100000 (0.46621 < B(0)). Core F2 paritysum invariance, the pure-integer sum-of-squares simplex certificate, squared-radical brackets
on B(εd ), finite-n coefficients, and pointwise polynomial dominance are formally verified in
constructive Lean 4.31.0 (23 theorems, zero sorry, zero Classical.choice), while Sturm
root-isolation, independent Bernstein positivity, exhaustive F42 counts (65,536 subsets), and
finite-n F52 checks are certified by dual AST-audited zero-float Python verifiers.

1

Introduction

Let n ≥ d ≥ 1 and 0 ≤ s ≤ 2d be integers. Motivated by the axis-aligned hypercube statistics
program of Alon, Axenovich, and Goldwasser [1] (building on Goldwasser–Hansen [6]; see also

1


Bodnár–Pikhurko [2] and [4, 5]), Xu [7] introduced the basis-invariant affine subspace statistics
constant
λ∗ (n, d, s, A) := PF ∈Aff(n,d) |F ∩ A| = s ,

λ∗ (n, d, s) := maxn λ∗ (n, d, s, A),


A⊆F2

where Aff(n, d) is the family of all affine d-flats F = x0 + U ⊆ Fn2 (dim U = d). Standard
averaging over (n − 1)-flats shows that λ∗ (n, d, s) is non-increasing in n, so the asymptotic
limit λ∗ (d, s) := limn→∞ λ∗ (n, d, s) exists and satisfies λ∗ (d, s) ≤ λ(d, s) against the axis-aligned
hypercube constant [7].
The asymptotic behavior of λ∗ (d, s) splits sharply by the 2-adic valuation of s:
• For even s = j · 2k (j odd, k ≥ 1), Xu [7, Theorem 1.1, Proposition 1.2] established
λ∗ (d, s) = 1 − Θ(2−k ) and exact λ∗ (d, 2d−1 ) = 1 − 2−d (Theorem 1.4), and Chao, Xu, and
Zakharov [3, Theorem 1.2] determined the sharp leading term λ∗ (d, j · 2k ) = 1 − (1 −
2−(d−k) )2−k + O(2−3k/2 ) for large k.
• For s = 1 (and 2d − 1 by complementation), Chao, Xu, and Zakharov [3, Theorem 1.3]
used the Gowers–Cauchy–Schwarz inequality to prove the exact identity λ∗ (d, 1) = (1 −
d
2−d )2 −1 → 1/e, which strictly separates from λ(d, 1) for all d ≥ 2 [4].
• For general odd s ∈ {3, 5, . . . , 2d − 3}, however, Xu [7, Lemma 4.1, Theorem 1.3] proved
the parity upper bound
PF ∈Aff(n,d) |F ∩ A| is odd ≤


1
1
+
,
2 2(2n−d+1 − 1)

hence

λ∗ (d, s) ≤

1
,
2

leaving open whether λ∗ (d, s) could even approach 1/2 for odd s ≥ 3. On the lower-bound
side, Alon–Axenovich–Goldwasser [1] and Xu [7] gave λ∗ (d, s) ≥ cd → c∞ ≈ 0.288788,
which was recently lifted to λ∗ (d, s) ≥ 98 cd and further to > 0.32618656 via fiber-thinned
syndrome codes and rank-(d − 3) translation-pair bisection [5].

1.1

Main Results

In this paper we shatter Xu’s 1/2 upper barrier uniformly for every dimension d ≥ 2 and every
odd weight s, and derive sharper exact polynomial certificates for small dimensions and s = 3.
Theorem 1 (Universal Uniform Breaking of the 1/2 Barrier). For every integer d ≥ 3 and every
odd integer 1 ≤ s ≤ 2d − 1, let εd := (2d+1 − 1)−1 ≤ 1/15. Then
λ∗ (d, s) ≤ B(εd ) :=

7 + 3εd


2 6 + 6εd +

p

2(1 − 3εd )(1 − 7εd )

 <

1
.
2

(1)

The function B(ε) is strictly increasing on [0, 1/15]. Consequently:
1. Across every d ≥ 2 and every odd 1 ≤ s ≤ 2d − 1,
√
 
27 9 3
1
∗
1
sup λ (d, s) ≤ B 15 =
−
= 0.49155075 . . . < 0.491551 < .
47
188
2
d≥2, s odd
2. Asymptotically as d → ∞, uniformly over all odd s,
√
7(6 − 2)
1
∗
= 0.47206625 . . . < 0.472067 < .
lim sup max λ (d, s) ≤ B(0) =
d
68
2
d→∞ 1≤s≤2 −1
s odd

2


The exact mechanism behind Theorem 1 is elementary and completely general. Passing
from a random d-flat F to a random (d + 1)-flat H ⊃ F reveals a sharp parity-sum obstruction
(Lemma 5): whenever |A ∩ H| is even and not equal to 2s, at most 2d out of 2(2d+1 − 1) affine
d-subflats of H can hit A in s points (an upper cap of 14 + ε4d , half the 1/2 parity ceiling!).
Writing H = (x + U ) ⊔ (y + U ) as a pair of parallel d-flats then forces the self-convolution of the
coset-cardinality distribution p(U ) to place substantial mass on {Y even, Y ̸= 2s} (Lemma 6),
which feeds back into λ∗ (n, d, s, A) = EU [ps (U )] via an exact global linear minorant on the
probability triangle (Lemma 7).
Because every step of the proof operates directly at finite n, we immediately obtain a
quantitative finite-n refinement of Xu’s Lemma 4.1 [7].
Theorem 2 (Explicit Quantitative Finite-n Bound).pFor every integer n > d ≥ 3 and every
d
odd integer 1 ≤ s ≤ 2d − 1, letting m(εd ) := 1−3ε
− 18 2(1 − 3εd )(1 − 7εd ),
4
λ∗ (n, d, s) ≤ B(εd ) +

1 + εd
1
< B(εd ) +
.
n−d
n−d
4(1 − m(εd ))(2
− 1)
3(2
− 1)

(2)

In particular, λ∗ (n, d, s) < 1/2 holds strictly already at n ≥ d + 6 for d = 3 and at n ≥ d + 5 for
every d ≥ 4.
Next, combining Lemma 5 with Parseval’s identity on Fd+1
2 , exhaustive hyperplane counts in
F42 , and the exact 4-moment U 2 -norm identities of |A ∩ H|, we construct explicit rational degree-4
(and degree-3) dominating polynomials certified globally over all subset densities α ∈ [0, 1] by
exact rational Sturm root-isolation and independently by Bernstein subdivision.
Theorem 3 (Sturm-Certified Global Polynomial Upper Bounds). The following explicit upper
bounds hold:
1. λ∗ (3, 3) = λ∗ (3, 5) ≤

48349
= 0.48349 (improving Theorem 1’s 0.491551 by > 0.0080).
100000

2. λ∗ (4, 3) = λ∗ (4, 13) ≤

23071
= 0.46142 (improving Theorem 1’s 0.481063 by > 0.0196).
50000

3. For even weight s ∈ {2, 6} at d = 3 (2-adic valuation k = 1), λ∗ (3, 2) = λ∗ (3, 6) ≤
69497
= 0.69497, closing to within 0.03872 of the lower bound c(3, 1) := (1 − 2−2 )(1 −
100000
2−3 ) = 21/32 = 0.65625 [7].
Finally, classifying all affine isomorphism classes of k-point subsets of Fm
2 for k ∈ {3, 4, 5, 6, 7}
gives exact limiting hyperplane densities c∞,3 (k), breaking B(0) = 0.472066 . . . < 0.472067
asymptotically for s = 3.
Theorem 4 (Exact Small-k Limiting Densities and Poisson-Scale Bound for s = 3). Let c∞,3 (k)
denote the limiting (d → ∞) maximum fraction of affine d-subflats of Fd+1
intersecting a
2
k-element subset B ⊆ Fd+1
in
exactly
3
points.
Then
2
1
c∞,3 (3) = ,
8

1
c∞,3 (4) = ,
4

3
c∞,3 (5) = ,
8

1
c∞,3 (6) = ,
2

c∞,3 (7) =

7
.
16

Combining these exact values with Parseval’s bound for k ≥ 8, a single Sturm-certified rational
cubic-plus-parity certificate on λ ∈ [0, 18], and Chebyshev’s inequality on λ > 18 yields
lim sup λ∗ (d, 3) ≤
d→∞

46621
= 0.46621 < B(0) = 0.472066 . . . .
100000

(3)

Figure 1 illustrates the narrowed odd-weight window across d = 3, . . . , 12 and the exact F42
hyperplane profile c3,3 (k) alongside the Sturm certificate P3,3 (k).
3


(b) Exact 42 Profile c3; 3 (k) and Degree-4 Certificate P3; 3 (k)

(a) Universal Odd-Weight Affine Window vs. Dimension d
d = 3: B( 151 ) ¼ 0:4916

0.45

0.7

¸ ¤ (4; 3) ∙ 0:46142

Prior UB (Xu 2026): 1=2 = 0:5000
p
Thm. 1 limit B(0) = 7(6 ¡68 2) ¼ 0:4721
Thm. 1 universal UB B("d ) (all odd s)
Thm. 3 Sturm UB (s = 3): 0:48349, 0:46142
Thm. 4 limit (s = 3): ∙ 0:46621
Eriksson [5] universal LB ( > 0:326186)
Prior LB cd ! c1 ¼ 0:2888

0.40

0.35

Max fraction of 3-subflats with size 3

Bounds on ¸ ¤ (d; s) (s odd)

0.50

0.30
3

4

5

6

Sturm cert. P3; 3 (k) (max
[P3; 3 ] < 0:48349)
®
Lemma 5 cap at k = 2s: 158 ¼ 0:5333
Lemma 5 cap at even k ≠ 2s: 154 ¼ 0:2667
Exact c3; 3 (k) (red: k = 6; blue: other even; orange: odd)

7

8

Dimension d

9

10

11

0.6

k = 6: 16
30

0.5
0.4

Even k ≠ 6 capped at 308

0.3
0.2
0.1
0.0

12

0

1

2

3

4

5

6

7

8

9

10

Intersection size k = jA \ Hj in a random 4-flat H

11

12

Figure 1: (a) Closing the universal odd-weight affine-subspace window√across d = 3, . . . , 12: Xu’s

2)
≈ 0.4721, Theorems 3–
1/2 barrier [7], Theorem 1’s closed-form upper bound B(εd ) → 7(6−
68
4’s sharper s = 3 bounds (0.48349 at d = 3, 0.46142 at d = 4, 0.46621 asymptotic), and the
fiber-thinned universal lower bound (> 0.326186) [5]. (b) Exact F42 hyperplane-count profile
c3,3 (k) for k = 0, . . . , 12 (c3,3 (k) = 0 for k ∈ {12, . . . , 16}) showing the sharp Lemma 5 drop from
16/30 at k = 6 down to ≤ 8/30 for all other even k, dominated by the Sturm-certified degree-4
polynomial P3,3 (k).

2

Parity-Sum Obstruction and Self-Convolution (Proofs of Theorems 1 and 2)

Fix integers n > d ≥ 2 and an odd integer 1 ≤ s ≤ 2d − 1. For any affine (d + 1)-flat H ⊆ Fn2
and any subset B ⊆ H, let Ms (B; H) denote the number of affine d-subflats F ⊂ H satisfying
|F ∩ B| = s. Since H has exactly 2(2d+1 − 1) affine d-subflats (partitioned into 2d+1 − 1 parallel
pairs), define cd,s (k) to be the maximum of Ms (B; H)/(2(2d+1 − 1)) over all k-element subsets
B ⊆ H.
Lemma 5 (Fd+1
Parity-Sum Obstruction and Parseval Cap). Let d ≥ 2, let 1 ≤ s ≤ 2d − 1 be
2
odd, set εd := (2d+1 − 1)−1 , and let B ⊆ Fd+1
have cardinality k = |B| ∈ {0, 1, . . . , 2d+1 }. Then:
2
1. If k < s or k > s + 2d , then Ms (B; Fd+1
2 ) = 0.
d+1 − 1, i.e.,
2. If k is odd, then Ms (B; Fd+1
2 )≤2

d+1 , i.e.,
3. If k = 2s, then Ms (B; Fd+1
2 )≤2

Ms (B; Fd+1
1
2 )
≤ .
d+1
2(2
− 1)
2

Ms (B; Fd+1
1 εd
2 )
≤ + .
d+1
2(2
− 1)
2
2

d
4. If k is even and k ̸= 2s, then Ms (B; Fd+1
2 ) ≤ 2 , i.e.,

$

5. For every k ̸= 2s, Ms (B; Fd+1
2 )≤

1 εd
Ms (B; Fd+1
2 )
≤ + .
d+1
2(2
− 1)
4
4

%

k(2d+1 − k)
.
(k − 2s)2

Proof. Identify H ∼
by translating one point of H to 0. The 2(2d+1 − 1) affine d-subflats
= Fd+1
2
of Fd+1
partition into 2d+1 − 1 parallel pairs (Fξ,0 , Fξ,1 ) indexed by ξ ∈ Fd+1
\ {0}, where
2
2
Fξ,b = {x ∈ Fd+1
:
⟨ξ,
x⟩
=
b}.
Write
a
=
|B
∩
F
|
and
b
=
|B
∩
F
|,
so
a
+
bξ = k and
ξ
ξ,0
ξ
ξ,1
ξ
2
0 ≤ aξ , bξ ≤ 2d .
4


Part (1) is immediate because aξ ≤ k and aξ = k − bξ ≥ k − 2d . For part (2), when k is
odd, aξ + bξ = k is odd, so at most one of {aξ , bξ } is odd and hence at most one can equal s;
d+1
summing over all 2d+1 − 1 nonzero ξ gives Ms (B; Fd+1
2 ) ≤ 2 P − 1.
For parts (3) and (4), suppose k is even and define vB := x∈B x ∈ Fd+1
(which is invariant
2
under translating B 7→ B + x0 because |B| = k is even). Whenever either aξ = s or bξ = s,
parity of aξ + bξ = k forces both aξ and bξ to be odd, and in particular
⟨ξ, vB ⟩ =

X

⟨ξ, x⟩ ≡ |B ∩ Fξ,1 | = bξ ≡ 1

(mod 2).

x∈B

If vB = 0, no ξ ̸= 0 satisfies ⟨ξ, vB ⟩ = 1, so Ms (B; Fd+1
2 ) = 0. If vB ̸= 0, the linear functional
ξ 7→ ⟨ξ, vB ⟩ is surjective onto F2 , so exactly 2d vectors ξ ∈ Fd+1
\ {0} satisfy ⟨ξ, vB ⟩ = 1. When
2
d
d+1 .
k = 2s, each such ξ contributes 2 subflats (aξ = bξ = s), giving Ms (B; Fd+1
2 ) ≤ 2·2 = 2
When k ̸= 2s, at most one of {aξ , bξ } can equal s, so each such ξ contributes at most 1 subflat,
d
giving Ms (B; Fd+1
2 )≤2 .
P
d+1
For part (5), let ∆ξ := aξ − bξ = x∈B (−1)⟨ξ,x⟩ for ξ ∈ Fd+1
2 . By Parseval’s identity on F2 ,
∆2ξ = 2d+1

X
ξ∈Fd+1
\{0}
2

1B (x)2 − ∆20 = k(2d+1 − k).

X
x∈Fd+1
2

Whenever k =
̸ 2s and aξ = s or bξ = s, at most one of {aξ , bξ } equals s and |∆ξ | = |aξ −
bξ | = |k − 2s| ≥ 1. Hence each contributing ξ adds (k − 2s)2 to the Parseval sum, giving
d+1 − k)/(k − 2s)2 ⌋.
Ms (B; Fd+1
2 ) ≤ ⌊k(2
Now fix A ⊆ Fn2 and sample a uniformly random affine (d + 1)-flat H ⊆ Fn2 by first choosing
a uniformly random d-dimensional linear subspace U ∈ Gr(n, d) and then choosing an unordered
pair of distinct cosets {x + U, y + U } uniformly from the N := 2n−d ≥ 2 parallel cosets of U ,
setting H = (x + U ) ⊔ (y + U ). Conditional on U , let Xx := |A ∩ (x + U )| ∈ {0, 1, . . . , 2d } and
let pr (U ) := Px (Xx = r) denote its empirical distribution. Set
a(U ) := ps (U ),

b(U ) :=

X

pr (U ),

e(U ) :=

pr (U ) = 1 − a(U ) − b(U ),

X
r even

r odd
r̸=s

so that λ∗ (n, d, s, A) = EU [a(U )] and Y := |A ∩ H| = Xx + Xy .
Lemma 6 (Self-Convolution Defect Inequality). For every U ∈ Gr(n, d) and every odd 1 ≤ s ≤
2d − 1, letting a = a(U ), b = b(U ), e = e(U ), N = 2n−d ≥ 2, and f (a, b) := 12 e2 + 2ab + 12 b2 =
1
2
2
2 (1 − a) + (3a − 1)b + b :
P(Y is even | U ) ≤ (a + b)2 + e2 ,
1−a
1
≥ f (a, b) −
.
P(Y is even and Y ̸= 2s | U ) ≥ f (a, b) −
N −1
N −1

(4)
(5)

Proof. Let (X, X ′ ) denote two i.i.d. draws from p(U ). First compute the i.i.d. probabilities:
• Piid (X + X ′ is even) = (a + b)2 + e2 .
• Since s is odd, no even integer r satisfies r = 2s − r. Thus the even integers in {0, . . . , 2d }
partition into disjoint pairs {r, 2s − r} (r < s, r even) together with unpaired even integers
that cannot sum to 2s. By 2uv ≤ 21 (u+v)2 and superadditivity of squaring on non-negative
reals,
Piid (X, X ′ even, X + X ′ = 2s) =

X

2pr p2s−r ≤

r<s
r even

whence Piid (X, X ′ even, X + X ′ ̸= 2s) ≥ 21 e2 .
5

1 X
1
(pr + p2s−r )2 ≤ e2 ,
2 r<s
2
r even


• Similarly, among odd pairs (X, X ′ ) (total weight (a + b)2 = a2 + 2ab + b2 ), every cross-pair
with exactly one coordinate equal to s has X + X ′ ̸= 2s (weight 2ab), and the odd integers
r ̸= s again pair disjointly into {r, 2s − r} (r < s, r odd), giving
Piid (X, X ′ odd, X + X ′ = 2s) = a2 +

X

2pr p2s−r ≤ a2 +

r<s
r odd

1 2
b ,
2

whence Piid (X, X ′ odd, X + X ′ ̸= 2s) ≥ 2ab + 12 b2 .
Summing gives Piid (X + X ′ even, X + X ′ ̸= 2s) ≥ 21 e2 + 2ab + 12 b2 = f (a, b).
To pass from i.i.d. draws to distinct cosets x ̸= y, note that for any event E of (Xx , Xy ),
decomposing by whether x = y (probability 1/N ) or x ̸= y gives
P̸= (E) = Piid (E) +

Piid (E) − Pdiag (E)
.
N −1

For E1 = {Xx + Xy is even}, the diagonal Xx = Xy always has 2Xx even (Pdiag (E1 ) = 1 ≥
Piid (E1 )), yielding (4). For E2 = {Xx + Xy is even and ̸= 2s}, the diagonal lies in E2 if and only
1−a
if Xx ̸= s (Pdiag (E2 ) = 1 − a), so P̸= (E2 ) ≥ Piid (E2 ) − N1−a
−1 ≥ f (a, b) − N −1 , proving (5).
Lemma 7 (Global Simplex Linear Minorant). For every ε ∈ [0, 1/15], define on the probability
triangle ∆ := {(a, b) ∈ R2 : a ≥ 0, b ≥ 0, a + b ≤ 1} the quadratic functional
Gε (a, b) :=


ε
1+ε
f (a, b) − (a + b)2 + (1 − a − b)2 ,
4
2

together with the scalars
1 − 3ε
1 − 3ε 1 q
,
m(ε) :=
−
2(1 − 3ε)(1 − 7ε).
v0 (ε) :=
16
4
8
Then Gε (a, b) ≥ v0 (ε) − m(ε) a holds for every (a, b) ∈ ∆.
Proof. Set Dε (a, b) := Gε (a, b) − (v0 (ε) − m(ε) a). Expanding (a + b)2 + (1 − a − b)2 = 1 − 2(a +
b) + 2(a + b)2 and f (a, b) = 12 (1 − a)2 + (3a − 1)b + b2 shows that the coefficient of b2 in Dε (a, b)
is 1−3ε
4 > 0 (since ε ≤ 1/15 < 1/3). Thus for every fixed a ∈ [0, 1], b 7→ Dε (a, b) is strictly convex
with unique unconstrained minimizer
b∗ (a) =

(1 − 3ε) − (3 − 5ε)a
.
2(1 − 3ε)

3 1
∗
Note that b∗ (a) ≥ 0 if and only if a ≤ acut := 1−3ε
3−5ε ∈ [ 10 , 3 ], and on [0, acut ] we have 0 ≤ b (a) ≤
1
2
∗
2 < 3 ≤ 1 − a, so b (a) lies in [0, 1 − a]. We split into two intervals:

1. a ∈ [acut , 1]: Here b∗ (a) ≤ 0, so by strict convexity in b, minb∈[0,1−a] Dε (a, b) = Dε (a, 0).
Direct algebra gives
Dε (a, 0) =
where a∗ :=

q

1 − 7ε 2 1 q
1 − 3ε
1 − 7ε
a −
2(1 − 3ε)(1 − 7ε) a +
=
(a − a∗ )2 ≥ 0,
8
8
16
8

√
3
1−3ε
√1
2(1−7ε) ∈ [ 2 , 2 ] ⊂ (0, 1) (since 1 − 7ε ≥ 8/15 > 0).

2. a ∈ [0, acut ]: Here minb∈[0,1−a] Dε (a, b) = Dε (a, b∗ (a)), which is a quadratic polynomial in
a with leading coefficient
−

(1 + ε)(7 − 17ε)
< 0
16(1 − 3ε)

(since ε ≤ 1/15 < 7/17).

Hence a 7→ Dε (a, b∗ (a)) is strictly concave on [0, acut ]. At the left endpoint a = 0,
b∗ (0) = 1/2 and Dε (0, 1/2) = Gε (0, 1/2) − v0 (ε) = 0. At the right endpoint a = acut ,
∗ 2
∗
b∗ (acut ) = 0 and Dε (acut , 0) = 1−7ε
8 (acut − a ) > 0. By concavity, Dε (a, b (a)) ≥ 0 for all
a ∈ [0, acut ].
6


Combining both cases proves Dε (a, b) ≥ 0 on all of ∆.
Proof of Theorems 1 and 2. Fix n > d ≥ 3, odd 1 ≤ s ≤ 2d − 1, and any subset A ⊆ Fn2 , and
set ε = εd = (2d+1 − 1)−1 ≤ 1/15. Since a uniformly random d-flat F ∈ Aff(n, d) is generated by
choosing H ∈ Aff(n, d + 1) uniformly and then choosing a uniformly random d-subflat F ⊂ H,
Lemma 5(2)–(4) yields
Ms (A ∩ H; H)
λ (n, d, s, A) = EH
2(2d+1 − 1)


1 ε
1
1 ε
≤ P(Y odd) +
P(Y = 2s) +
P(Y even, Y ̸= 2s).
+
+
2
2 2
4 4
∗


Using P(Y odd) = 1 − P(Y even) and P(Y = 2s) = P(Y even) − P(Y even, Y ̸= 2s) simplifies
the right-hand side identically to
λ∗ (n, d, s, A) ≤

1 ε
1+ε
+ P(Y even) −
P(Y even, Y ̸= 2s).
2 2
4

Conditioning on U ∈ Gr(n, d) and applying Lemma 6 gives


1+ε
1
− EU Gε (a(U ), b(U )) +
.
n−d
2
4(2
− 1)

λ∗ (n, d, s, A) ≤

By Lemma 7, EU [Gε (a(U ), b(U ))] ≥ v0 (ε) − m(ε) EU [a(U )] = v0 (ε) − m(ε) λ∗ (n, d, s, A). Rearranging (noting m(ε) ≤ 14 < 1) gives
1 − m(ε) λ∗ (n, d, s, A) ≤


1
Dividing by 1 − m(ε) = 3+3ε
4 + 8
1−3ε
1
2 − 16

1 − m(ε)

=

p

1
1+ε
− v0 (ε) +
.
n−d
2
4(2
− 1)

2(1 − 3ε)(1 − 7ε) and simplifying
7 + 3ε


2 6 + 6ε +

p

 = B(ε)

2(1 − 3ε)(1 − 7ε)

immediately yields the first inequality of (2).
For the simplified finite-n error bound in Theorem 2, note that m(ε) is strictly increasing on
[0, 1/15] (since m′ (ε) = − 34 + √ 10−42ε
> 0 because (10 − 42ε)2 − 72(1 − 3ε)(1 − 7ε) =

8 2(1−3ε)(1−7ε)
√
1
2
28−120ε+252ε ≥ 20 > 0). Hence m(ε) ≤ m(1/15) = 15 − 153 < 10
(as 152 = 225 < 300 = 3·102 ),

so

1+ε
1 + 1/15
8
1
≤
=
< ,
4(1 − m(ε))
4(1 − 1/10)
27
3

establishing (2). Taking n → ∞ yields (1).
To verify strict monotonicity ofpB(ε) on [0, 1/15], observe that the numerator 7 + 3ε is strictly
increasing while h(ε) := 6 + 6ε + 2(1 − 3ε)(1 − 7ε) satisfies h′ (ε) = 6 − √ 10−42ε
< 0 by
2(1−3ε)(1−7ε)

2 ≥ 20 > 0. Thus B(ε) is strictly increasing on [0, 1/15],
the same inequality 28 − 120ε + 252ε
√
√

7(6− 2)
9 3
with maximum B(1/15) = 27
=
47 − 188 = 0.49155075 . . . < 1/2 and infimum B(0) =
68
0.47206625 . . . < 1/2. Finally, for d = 2 and odd s ∈ {1, 3}, λ∗ (2, 1) = λ∗ (2, 3) = 27/64 =
0.421875 < B(1/15) [3], completing Theorem 1. Table 1 lists exact algebraic expressions and
strictly upward-rounded six-digit bounds across d = 3, . . . , 10 and d → ∞.

7


Table 1: Exact closed-form universal upper bounds B(εd ) from Theorem 1 valid for every odd
1 ≤ s ≤ 2d −1, alongside the fiber-thinned universal lower bound of [5]. All upper-bound decimals
are rounded strictly upward and all lower-bound decimals are truncated strictly downward.
d

εd

Exact B(εd )

Thm. 1 UB (≤)

Gap below 1/2 (≥)

Odd-s window

0.491551
0.481063
0.476420
0.474211
0.473131
0.472597
0.472199

0.008449
0.018937
0.023580
0.025789
0.026869
0.027403
0.027801

[0.369140, 0.491551]
[0.347454, 0.481063]
[0.336596, 0.476420]
[0.331336, 0.474211]
[0.328748, 0.473131]
[0.327464, 0.472597]
[0.326505, 0.472199]

0.472067

0.027933

[0.326186, 0.472067]

√

3

3
4
5
6
7
8
10

1/15
1/31
1/63
1/127
1/255
1/511
1/2047

∞

0

27
3
− 9188
47
√
11 21
22
− 444
37
√
444
105
− 372932
733
√
465
1784
− 223
2917
35004
√
149 217
2384
− 15516
3879
√
5728
889
− 179
9297
37188√
3583 130305
458624
− 8915964
742997
√
7(6− 2)
68

Sturm-Certified Global Degree-4 Polynomial Bounds (Proof
of Theorem 3)

For any subset A ⊆ Fn2 of density α := |A|/2n ∈ [0, 1] with indicator f = 1A and Gowers
U 2 -norm ∥f ∥4U 2 := Ex,a,b∈Fn2 [f (x)f (x + a)f (x + b)f (x + a + b)], let H ∈ Aff(n, d + 1) (d ≥ 2,
M := 2d+1 ) be uniformly random and set Y := |A ∩ H|.
Lemma 8 (Exact Four-Moment Identities and U 2 -Norm Upper Envelope). As n → ∞ (with
d ≥ 2 fixed and M = 2d+1 ), for any A ⊆ Fn2 of density α ∈ [0, 1],
"

E
"

E

Y
j

!#

Y
4

!#

!

=

M
αj + Od (2−n )
j

=


M (M − 1)(M − 2) 
∥f ∥4U 2 + (M − 4) α4 + Od (2−n ),
24

(j = 1, 2, 3),

(6)
(7)

and ∥f ∥4U 2 satisfies the sharp universal envelope
α4 ≤ ∥f ∥4U 2 ≤ umax (α) := min α3 , α − 3α2 + 3α3 .


(8)

Proof. Every 1-, 2-, or 3-tuple of distinct points in an affine (d + 1)-flat (d + 1 ≥ 3) is affinely
independent, so its marginal distribution over H ∈ Aff(n, d + 1) is uniform over all distinct
tuples in Fn2 , giving (6). Among all M (M − 1)(M − 2)(M − 3) ordered 4-tuples of distinct points
(x1 , x2 , x3 , x4 ) ∈ H 4 , exactly M (M − 1)(M − 2) satisfy x1 + x2 + x3 + x4 = 0 (forming a uniform
affine 2-flat in Fn2 , whose probability of lying in A is ∥f ∥4U 2 + O(2−n )), while the remaining
M (M − 1)(M − 2)(M − 4) are affinely independent (probability α4 + O(2−n )); dividing by
4! = 24 yields (7).
P
For (8), the lower bound ∥f ∥4U 2 = γ fb(γ)4 ≥ fb(0)4 = α4 drops all γ ̸= 0. Since f (x +
a + b) ∈ {0, 1}, we have f (x)f (x + a)f (x + b)f (x + a + b) ≤ f (x)f (x + a)f (x + b), whose
expectation over independent uniform x, a, b ∈ Fn2 is α3 . Applying the identical upper bound
to the complement 1 − f (density 1 − α) gives ∥1 − f ∥4U 2 ≤ (1 − α)3 ; expanding ∥1 − f ∥4U 2 =
1 − 4α + 6α2 − 4α3 + ∥f ∥4U 2 (using E[f (x)f (x + a)f (x + b)] = α3 and pairwise independence)
yields ∥f ∥4U 2 ≤ (1 − α)3 − 1 + 4α − 6α2 + 4α3 = α − 3α2 + 3α3 . Note that α3 ≤ α − 3α2 + 3α3
for α ∈ [0, 1/2] and α − 3α2 + 3α3 ≤ α3 for α ∈ [1/2, 1].
Proof of Theorem 3. For any polynomial-plus-parity upper function P (k) = y0 + y1 k + y2 k2 +


y3 k3 + y4 k4 + yodd 1k odd with y4 ≥ 0, yodd ≥ 0, and P (k) ≥ cd,s (k) for every k ∈ {0, . . . , M },


8


Lemma 8 together with Xu’s parity bound P(Y odd) ≤ 1/2 + on (1) yields for any A ⊆ Fn2 of
density α ∈ [0, 1],
λ∗ (n, d, s, A) ≤ E[P (Y )] ≤ QP (α) + on (1),
where
!

!

yodd
M 2
M 3
QP (α) := y0 +
+ y1 M α + y2
α + y3
α
2
2
3
+ y4


M (M − 1)(M − 2)
umax (α) + (M − 4)α4 .
24

Taking the maximum over A ⊆ Fn2 and letting n → ∞ gives λ∗ (d, s) ≤ supα∈[0,1] QP (α). Because
umax (α) equals α3 on [0, 1/2] and α − 3α2 + 3α3 on [1/2, 1], QP is an explicit rational polynomial
QL (α) on [0, 1/2] and QR (α) on [1/2, 1]. Showing T − QL (α) > 0 on [0, 1/2] and T − QR (α) > 0
on [1/2, 1] via exact Sturm sequence sign variations (and independently via exact Bernstein-basis
subdivision) proves λ∗ (d, s) ≤ T unconditionally for all α ∈ [0, 1]:
1. λ∗ (3, 3) = λ∗ (3, 5) ≤ 48349/100000: Exhaustive enumeration over all 216 = 65,536 subsets
of F42 (verified in verify_independent.py) gives the exact hyperplane-count profile
30 c3,3 (0, . . . , 16) = (0, 0, 0, 3, 8, 12, 16, 14, 8, 6, 2, 1, 0, 0, 0, 0, 0).
Choosing the single four-term certificate
(y0 , y1 , y2 , y3 , y4 , yodd ) =


132733 357
3309
2083
0,
,
, −
,
, 0 ,
6
6
10
10
200000 500000


direct integer verification (formalized in Lean 4, thm3_poly33_dominates_all_k) confirms P3,3 (k) ≥ c3,3 (k) for all 0 ≤ k ≤ 16, and exact rational Sturm isolation confirms
48349/100000 − QL (α) > 0 on [0, 1/2] and 48349/100000 − QR (α) > 0 on [1/2, 1] (global
maximum 0.483488 at α = 1).
2. λ∗ (4, 3) = λ∗ (4, 13) ≤ 23071/50000: For d = 4 (M = 32, denominator 62), Lemma 5
combined with the exact small-k bounds of Proposition 9 below (c4,3 (3) ≤ 7/62, c4,3 (5) ≤
24/62, c4,3 (7) ≤ 28/62) bounds c4,3 (k) for every 0 ≤ k ≤ 32. Using the two-piece rational
certificate
41549
483
109
23369
y
= 0,
, −
, −
,
, 0
250000
15625
62500 20000000


56742547
60421
5479
1001
10827
(R)
y
=
, −
,
, −
, 0,
31000000
250000 250000
1000000
1000000
(L)


on α ∈ [0, 1/2],
on α ∈ [1/2, 1],

pointwise dominance holds for all 0 ≤ k ≤ 32 (thm3_poly43_dominates_all_k), and
exact Sturm certification yields QL (α) < 23071/50000 = 0.46142 on [0, 1/2] and QR (α) <
6677/100000 = 0.06677 on [1/2, 1].
3. λ∗ (3, 2) = λ∗ (3, 6) ≤ 69497/100000: Exhaustive enumeration over all 65,536 subsets of F42
gives
30 c3,2 (0, . . . , 16) = (0, 0, 7, 12, 24, 12, 15, 6, 4, 1, 1, 0, 0, 0, 0, 0, 0).
Choosing the single three-term cubic certificate
(y0 , y1 , y2 , y3 , y4 , yodd ) =


31923
17929
37361
0,
, −
,
, 0, 0 ,
100000
250000 1000000


pointwise dominance holds for all 0 ≤ k ≤ 16 (thm3_poly32_dominates_all_k) and
Sturm certification proves Q(α) < 69497/100000 for all α ∈ [0, 1].
9


4

Exact Small-k Hyperplane Densities and Poisson Limit (Proof
of Theorem 4)

For any k-element subset B ⊆ Fd+1
(k > s) whose affine span W := aff(B) has dimension
2
m ≤ min(k − 1, d + 1), an affine hyperplane F ⊂ Fd+1
satisfies |F ∩ B| = s only if F ∩ W is
2
m
∼
an affine hyperplane of W = F2 (since F ⊇ W gives |F ∩ B| = k > s and F ∩ W = ∅ gives 0).
Every affine hyperplane of W extends to exactly 2d+1−m affine hyperplanes of Fd+1
2 , so
Ms (B; Fd+1
2d+1−m Ms (B; W )
Ms (B; W )
2 )
.
=
= (1 + εd )
d+1
2(2
− 1)
2(2d+1 − 1)
2m+1

(9)

Thus the limiting constant c∞,s (k) := limd→∞ cd,s (k) for k > s equals
c∞,s (k) = max

m≤k−1

maxm

B⊆F2
|B|=k, aff(B)=Fm
2

Ms (B; Fm
2 )
,
m+1
2

while for k = s we have c∞,s (s) = max⌈log2 s⌉≤m≤s−1 2−(m+1) = 2−(⌈log2 s⌉+1) .
Proposition 9 (Exact Small-k Limiting Densities for s = 3). For s = 3 and k ∈ {3, 4, 5, 6, 7},
1
c∞,3 (3) = ,
8

1
c∞,3 (4) = ,
4

3
c∞,3 (5) = ,
8

1
c∞,3 (6) = ,
2

c∞,3 (7) =

7
,
16

and for every finite d ≥ 3 and
+ εd ) c̄∞,3 (k), where c̄∞,3 (k) = c∞,3 (k)
 every k ≥ 0, cd,3 (k) ≤ (1 
1
1
k
for k ≤ 7 and c̄∞,3 (k) = min 4 if k even else 2 , 2(k−6)2 for k ≥ 8.
Proof. We classify all spanning affine isomorphism classes for each k ∈ {3, . . . , 7}:
• k = 3: Any 3 distinct points in Fd+1
span an affine 2-flat (m = 2), which lies in 2d−1 − 1
2
1
2d−1 −1
affine hyperplanes, giving cd,3 (3) = 2(2
d+1 −1) < 8 and c∞,3 (3) = 1/8.
• k = 4: By Lemma 5(4), cd,3 (4) ≤ (1 + εd )/4, attained by any 4 affinely independent points
(m = 3, 4 good hyperplanes out of 14 in F32 , ratio 4/16 = 1/4).
• k = 5: Since 5 > 22 , m ∈ {3, 4}. For m = 3, the complement F32 \ B has 3 points (all
affinely independent), so exactly 6 of the 14 hyperplanes of F32 miss 2 points of F32 \ B (i.e.,
hit B in 3 points), giving ratio 6/16 = 3/8. For m = 4, any 5 spanning points are affinely
independent (unique class {0, e1 , e2 , e3 , e4 }), giving 42 + 43 = 10 good hyperplanes and
ratio 10/32 = 5/16 < 3/8. Hence c∞,3 (5) = 3/8.
• k = 6: By Lemma 5(3), cd,3 (6) ≤ (1 + εd )/2, attained by any union of 3 parallel pairs
{xi , xi + v} (v ̸= 0), so c∞,3 (6) = 1/2.
• k = 7: Since 7 > 22 , m ∈ {3, 4, 5, 6}. For m = 3, F32 \ B is a single point, lying in 7 of
the 14 hyperplanes,
so M3 (B; F32 ) = 7 and ratio 7/16. For m = 4, exhaustive enumeration
16
over all 7 = 11,440 subsets of F42 gives max M3 (B; F42 ) = 14, ratio 14/32 = 7/16. For
m = 5, any 7 spanning points contain an affine basis {0, e1 , . . . , e5 } plus a seventh point v
classified up to coordinate permutation by its Hamming weight w(v) ∈ {2, 3, 4, 5}; checking
all 4 classes gives max M3 (B; F52 ) = 19 (at w(v) ∈ {2, 3}), ratio 19/64 < 7/16. For m = 6,
all 7 points are affinely independent (unique class {0, e1 , . . . , e6 }), giving 62 + 63 = 35
good hyperplanes and ratio 35/128 < 7/16. Hence c∞,3 (7) = 7/16.
−k)
k
k
For k ≥ 8, Lemma 5(2),(4),(5) and 2(Mk(M
≤ MM−1 2(k−6)
2 = (1 + εd ) 2(k−6)2 give cd,3 (k) ≤
−1)(k−6)2
(1 + εd )c̄∞,3 (k) for every d ≥ 3.

10


Proof of Theorem 4. Fix d ≥ 4, set M = 2d+1 , let A ⊆ Fn2 have density α ∈ [0, 1], and set
λ := M α = E[Y ]. We split into two regimes:
1. Regime 1 (λ ∈ [0, 18]): Define the rational cubic-plus-parity function
14467
2727 k
k
513
3677
P∞ (k) :=
k−
1k odd .
+
+
100000
100000 2
250000 3
500000
!

!

Direct integer checks (thm4_poisson_s3_dominance_and_chebyshev) confirm P∞ (k) ≥
c̄∞,3 (k) for all 0 ≤ k ≤ 35. Moreover, writing Peven (k) for the cubic part (dropping the nonnegative parity term), at k = 29 we have Peven (29) > 1/2, ∆Peven (29) > 0, ∆2 Peven (29) > 0,
513
and constant ∆3 Peven = 250000
> 0, so P∞ (k) ≥ Peven (k) > 1/2 ≥ c̄∞,3 (k) for every integer
k ≥ 29. By Proposition 9, Lemma 8, and Xu’s parity bound P(Y odd) ≤ 1/2 + on (1), we
have
3677 14467
2727
1 λ2
λ (n, d, 3, A) ≤ (1 + εd )
+
λ
−
1
−
106
105
105
M 2


 3
513
1
2 λ
+
1−
1−
+ on (1).
250000
M
M 6


∗


Because λ ∈ [0, 18] is bounded, the bracketed expression converges uniformly over λ ∈ [0, 18]
2727 2
513
to QP (λ) := 3677
+ 14467
λ − 200000
λ + 1500000
λ3 with error O(2−d ). Exact pure-Fraction
106
105
Sturm isolation (and independent Bernstein subdivision) certifies QP (λ) < 46621/100000
for all λ ∈ [0, 18] (maximum 0.46620573 . . .).
2. Regime 2 (λ > 18): By Lemma 8, Var(Y ) = M α(1 − α) + Od (2−n ) = λ(1 − α) + Od (2−n ) ≤
λ + Od (2−n ). By Chebyshev’s inequality and monotonicity of t 7→ t/(t − 11)2 for t > 11,
P(Y ≤ 11) ≤ P |Y − λ| ≥ λ − 11 ≤


λ + Od (2−n )
18
≤
+ on (1).
2
(λ − 11)
49

12
k
1
1
For every k ≥ 12, c̄∞,3 (k) ≤ 2(k−6)
2 ≤ 2·36 = 6 , while c̄∞,3 (k) ≤ 2 for all k ≤ 11. Hence
by Proposition 9,

1
λ (n, d, 3, A) ≤ (1 + εd ) +
6
∗


1 1
−
P(Y ≤ 11)
2 6


≤ (1 + εd )

85
+ on (1).
294

Taking the maximum over A ⊆ Fn2 , letting n → ∞ (where both regimes are bounded by
max(46621/100000 + O(2−d ), (1 + εd ) · 85/294) = 46621/100000 + O(2−d ) for all sufficiently
large d), and then sending d → ∞ proves lim supd→∞ λ∗ (d, 3) ≤ 46621/100000 = 0.46621.

5

Formal Verification and Reproducibility

All algebraic identities, global simplex and polynomial certificates, and finite-space enumerations
are verified across three independent layers in the public MIT-licensed companion repository
https://github.com/lluiseriksson/affine-subspace-odd-half-barrier:
1. Constructive Lean 4.31.0 Formalization (lean/AffineOddBarrier/): Pure
Lean 4.31.0 core (zero Mathlib, zero sorry, zero warnings, zero Classical.choice
across all 23 theorems audited in AuditAxioms.lean).
Lean formally proves
the F2 parity-sum identity (hitParity_eq_dot_vecSum) and even-subset translation invariance (vecSum_shift_pair), the exact self-convolution defect identity
(self_conv_defect_identity), the pure-integer sum-of-squares global triangle bound
2929
f (a, b) ≥ 41 − 10000
a yielding the asymptotic upper bound < 0.472068 <
11


1/2 (thm1_asymptotic_triangle_sos, thm1_asymptotic_rational_ub), exact squaredradical brackets on B(0), B(1/15), B(1/31), B(1/63), and B(1/127), the finiten error coefficient bound < 1/3 and n ≥ d + 6 / n ≥ d + 5 thresholds
(thm2_finite_n_coeff_lt_one_third), pointwise polynomial dominance P (k) ≥ c(k)
for all k in Theorems 3 and 4, and the forward-difference and Chebyshev bounds
(85/294 < 46621/100000). The probabilistic averaging step, Parseval’s identity, Lemma 8,
finite-d Gε concavity, and real-interval Sturm/Bernstein polynomial positivity are proved
in prose and cross-checked in exact rational arithmetic below.
2. Primary Zero-Float Exact Verifier (verify_zero_float.py): Pure stdlib
fractions.Fraction suite (AST-audited for zero floats, 5/5 checks PASS) implementing
an exact pure-rational Sturm sequence engine certifying T − Q(α) > 0 across [0, 1/2] and
[1/2, 1] for all three certificates of Theorem 3 and across [0, 18] for Theorem 4, exact 90-bit
rational brackets on B(εd ) across d = 3, . . . , 12, ∞, Theorem 2 checks, and exhaustive
verification of Lemma 5 on all 256 subsets of F32 and Lemma 6 on 252 rational simplex
points.
3. Independent Cross-Check Verifier (verify_independent.py): Distinct algorithms
(AST-audited, 4/4 checks PASS): exhaustive sweep over all 216 = 65,536 subsets of F42
confirming exact c3,3 (k) and c3,2 (k); affine isomorphism classification verifying c∞,3 (3, . . . , 7)
in F32 , . . . , F62 ; an independent exact Bernstein-basis subdivision positivity prover confirming
all 7 polynomial intervals of Theorems 3–4 without Sturm’s theorem; and direct evaluation
over all 620 affine 3-flats of F52 confirming Theorem 2.

6

Discussion and Open Problems

Together with [5], Theorem 1 narrows the universal odd-weight affine-subspace window from
[0.2887, 0.5000] to [0.326186, 0.472067] asymptotically (and [0.326186, 0.491551] uniformly for all
d ≥ 2), while Theorem 3 and Theorem 4 push specific weights even lower (λ∗ (4, 3) ≤ 0.46142,
lim supd→∞ λ∗ (d, 3) ≤ 0.46621). Three open problems stand out:
1. Is supd≥2, s odd λ∗ (d, s) = 27/64 = 0.421875? Every known odd-weight lower bound
satisfies λ∗ (d, s) ≤ 27/64 (attained at d = 2, s = 1, 3), and asymptotically all known
linear/thinned constructions stay below 1/e ≈ 0.3679. Can (d + 2)-flat obstructions or
higher Gowers norms push the uniform asymptotic ceiling below 1/e?
2. Exact value of λ∗ (3, 3) and λ∗ (3, 2): Theorem 3 traps λ∗ (3, 3) ∈ [0.369140, 0.48349] and
λ∗ (3, 2) ∈ [0.65625, 0.69497]; closing either interval via flag-algebra or higher-flat bounds is
a natural next target.
3. Uniform odd-weight hypercube vs. affine separation: Since Alon, Axenovich, and
Goldwasser’s mod-3 layer construction gives λ(d, s) ≥ 2/3−od (1) for s ∈ {⌊2d /3⌋, ⌈2d /3⌉} [1,
7], Theorem 1 sharpens the asymptotic gap λ(d, s) − λ∗ (d, s) to ≥ 2/3 − B(0) > 0.1946.
Determining whether λ(d, s) > λ∗ (d, s) holds for every odd s and every d ≥ 2 remains
open.

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, On hypercube statistics, preprint,
arXiv:2410.20498, 2024.
[2] L. Bodnár and O. Pikhurko, Some exact values of the inducibility and statistics constants
for hypercubes, preprint, arXiv:2503.03408, 2025.
12


[3] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , preprint, arXiv:2607.25920, July 2026.
[4] L. Eriksson, Disproving Goldwasser–Hansen Conjecture 9.5, Separating Hypercube from Affine
Subspace Inducibility, and Breaking the 1/2 and 2/5 Modular Barriers, AIRR.SCIENCE,
ARR-2026-5PQDQNK5EZ9498D9, December 2026.
[5] L. Eriksson, Refuting the cd (1 + o(1)) Infimum Question for Hypercube and
Affine Subspace Statistics via Fiber-Thinned Syndrome Codes, AIRR.SCIENCE,
ARR-2026-1DF89RMWTV9JKSMS, December 2026.
[6] J. Goldwasser and R. Hansen, Inducibility in the hypercube, Journal of Graph Theory 105(4)
(2024), 501–522, doi:10.1002/jgt.23053. (Preprint arXiv:2209.04740.)
[7] Z. Xu, Affine Subspace Statistics in the Hypercube, preprint, arXiv:2604.13402, April 2026.

13
