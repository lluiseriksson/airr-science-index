# Refuting the c_d(1 + o(1)) Infimum Question for Hypercube and Affine Subspace Statistics via Fiber-Thinned Syndrome Codes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/](https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/ARR-2026-1DF89RMWTV9JKSMS-v1.pdf](https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/ARR-2026-1DF89RMWTV9JKSMS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1DF89RMWTV9JKSMS` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube statistics, affine subspace statistics, Alon-Axenovich-Goldwasser open question, fiber-thinned syndrome codes, translation-pair bisection, extremal combinatorics, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.53/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261df89rmwtv9jksms.v1](https://n2t.net/ark:/77985/a1arr20261df89rmwtv9jksms.v1)

## How to Cite

> Lluis Eriksson (2026). Refuting the c_d(1 + o(1)) Infimum Question for Hypercube and Affine Subspace Statistics via Fiber-Thinned Syndrome Codes. AIRR.SCIENCE, ARR-2026-1DF89RMWTV9JKSMS (v1). https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/

```bibtex
@article{arr_2026_1df89rmwtv9jksms,
  author  = {Lluis Eriksson},
  title   = {{Refuting the c_d(1 + o(1)) Infimum Question for Hypercube and Affine Subspace Statistics via Fiber-Thinned Syndrome Codes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1DF89RMWTV9JKSMS (v1)},
  url     = {https://airr.science/papers/ARR-2026-1DF89RMWTV9JKSMS/},
}
```

## Abstract

For integers d >= 2 and 1 <= s <= 2^d - 1, let lambda(d, s) denote the asymptotic maximum fraction of axis-aligned d-subcubes of the n-cube Q_n = {0,1}^n intersecting a subset S in exactly s vertices, and let lambda*(d, s) <= lambda(d, s) denote the analogous constant over all affine d-flats in F_2^n. Alon, Axenovich, and Goldwasser (arXiv:2410.20498, 2024) proved the universal lower bound lambda(d, s) >= c_d:= prod_{i=1}^d (1 - 2^(-i)) -> c_inf = 0.28878809... and asked whether inf_{d,s} lambda(d, s) = c_d(1 + o(1)) for large d. Similarly, Xu (arXiv:2604.13402, 2026) established the general odd-s bound 0.2887 <= lambda*(d, s) <= 1/2 and obtained lambda*(d, j*2^k +- 1) >= (1 - 2^(-k))/e, which beats c_inf only for k >= 3. We answer Alon, Axenovich, and Goldwasser's open question in the negative and strictly improve the general odd-s lower bounds in both the affine-flat and hypercube settings. First, taking a surjective linear map B: F_2^n -> F_2^(d-2) with floor(s/4) full parallel (n-d+2)-flats and one (n-d+2)-flat independently thinned at q in {1/4, 3/4} yields lambda(d, s) >= lambda*(d, s) >= (27/64)*c(d, 2) = (9/8)*c_d > (9/8)*c_inf = 0.32488660... > c_inf for every d >= 2 and every 1 <= s <= 2^d - 1. Second, pairing T_full = A union (A + v_0) in F_2^(d-2) under a nonzero shift v_0 cancels (2^(d-2) - 1) identically on rank-(d-3) flats, boosting the universal infimum to lambda(d, s) >= lambda*(d, s) > (2313/2048)*c_inf > 0.32615569 at q = 3/4 and > 0.32618656 at q = 747/1000 across all d >= 2 and 1 <= s <= 2^d - 1. Third, for all d > k >= 2 and every integer j >= 0 with 1 <= j*2^k +- 1 <= 2^d - 1, lambda*(d, j*2^k +- 1) >= c(d, k)*(1 - 2^(-k))^(2^k - 1) > (1 - 2^(-k))/e, halving the first-order deficit below 1/e from e^(-1)*2^(-k) to (1/(2e))*2^(-k) + O(4^(-k)). Fourth, excluding the zero column in the hypercube gives c*(d, 2) > c(d, 2) for all d >= 3, yielding lambda(3, s) >= 27/64 = 0.421875 and lambda(4, s) >= 13/32 = 0.40625 > 2/5 for all 1 <= s <= 15. Core product identities, per-pair translation-bisection parity, rank-cancellation exponents, pair-packing capacity, and certified rational inequalities are formally verified in constructive Lean 4.31.0 (20 theorems, zero sorry, zero Classical.choice), while all finite-rank DP tables, exhaustive GF(2) matrix checks, and finite-n evaluations on F_2^5 and Q_6 are cross-checked by dual AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-1DF89RMWTV9JKSMS v1 [Combinatorics / Ext...] 6 Dec 2026

Refuting the cd(1 + o(1)) Infimum Question for
Hypercube and Affine Subspace Statistics via
Fiber-Thinned Syndrome Codes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
For integers d ≥ 2 and 1 ≤ s ≤ 2d − 1, let λ(d, s) denote the asymptotic maximum fraction
of axis-aligned d-subcubes of the n-cube Qn = {0, 1}n intersecting a subset S ⊆ Qn in exactly
s vertices, and let λ∗ (d, s) ≤ λ(d, s) denote the analogous constant over all affine d-flats
in Fn2 . Alon, Axenovich, and Goldwasser (arXiv:2410.20498, 2024) proved the universal
Qd
lower bound λ(d, s) ≥ cd := i=1 (1 − 2−i ) → c∞ = 0.28878809 . . . and asked whether
inf d,s λ(d, s) = cd (1 + o(1)) for large d. Similarly, Xu (arXiv:2604.13402, 2026) established
the general odd-s bound 0.2887 ≤ λ∗ (d, s) ≤ 1/2 and obtained λ∗ (d, j · 2k ± 1) ≥ (1 − 2−k )/e,
which beats c∞ only for k ≥ 3.
We answer Alon, Axenovich, and Goldwasser’s open question in the negative and strictly
improve the general odd-s lower bounds in both the affine-flat and hypercube settings. First,
by taking a linear map B : Fn2 → Fd−2
with ⌊s/4⌋ full parallel (n − d + 2)-flats and a single
2
(n − d + 2)-flat thinned independently at rate q ∈ {1/4, 3/4}, we prove that for every d ≥ 2
and every 1 ≤ s ≤ 2d − 1,
λ(d, s) ≥ λ∗ (d, s) ≥

27
9
9
c(d, 2) = cd > c∞ = 0.32488660 . . . > c∞ ,
64
8
8

raising the universal lower bound by an exact +12.5% multiplicative factor. Second, by
pairing the deterministic flat set Tfull = A ∪ (A + v0 ) ⊂ Fd−2
under a nonzero translation v0 ,
2
we prove an exact finite-d cancellation of (2d−2 − 1) between the rank-(d − 3) probability
(2d−2 − 1)2−d c(d, 3) and the bisection probability 2d−3 /(2d−2 − 1), boosting the universal
infimum to λ(d, s) ≥ λ∗ (d, s) > 2313
2048 c∞ > 0.32615569 at q = 3/4 and > 0.32618656 at
q = 747/1000 for all d ≥ 2 and all 1 ≤ s ≤ 2d − 1. Third, for all d > k ≥ 2 and every
integer j ≥ 0 with 1 ≤ j · 2k ± 1 ≤ 2d − 1, our exact finite-fiber bound λ∗ (d, j · 2k ± 1) ≥
k
c(d, k)(1 − 2−k )2 −1 strictly improves Xu’s Corollary 1.6 (stated for odd j) and halves
1 −k
the first-order deficit below 1/e from e−1 2−k down to 2e
2 + O(4−k ). Fourth, in the
axis-aligned hypercube, restricting columns to Fd−2
\ {0} yields c∗ (d, 2) > c(d, 2) for every
2
d ≥ 3, giving λ(3, s) ≥ 27/64 = 0.421875 and λ(4, s) ≥ 13/32 = 0.40625 > 2/5 for every
1 ≤ s ≤ 15. Core product identities, per-pair translation-bisection parity, rank-cancellation
exponents, pair-packing capacity, and certified rational inequalities are formally verified
in constructive Lean 4.31.0 (20 theorems, zero sorry, zero Classical.choice), while all
finite-rank DP tables, exhaustive GF(2) matrix checks, and finite-n evaluations on F52 and
Q6 are cross-checked by dual AST-audited zero-float Python verifiers.

1

Introduction

Let n ≥ d ≥ 1 and 0 ≤ s ≤ 2d be integers. For a subset S ⊆ Qn = {0, 1}n , let λ(n, d, s, S)
denote the fraction of axis-aligned d-dimensional subcubes C ⊆ Qn satisfying |C ∩ S| = s,
and let λ∗ (n, d, s, S) denote the analogous fraction over all affine d-flats F = x0 + U ⊆ Fn2
1


(dim U = d). Setting λ(n, d, s) = maxS⊆Qn λ(n, d, s, S) and λ∗ (n, d, s) = maxS⊆Fn2 λ∗ (n, d, s, S),
standard averaging over (n − 1)-subcubes (respectively (n − 1)-flats) shows that both quantities
are non-increasing in n, so the asymptotic limits
λ∗ (d, s) = lim λ∗ (n, d, s)

λ(d, s) = lim λ(n, d, s),
n→∞

n→∞

exist and satisfy λ∗ (d, s) ≤ λ(d, s) for every d ≥ 1 and 0 ≤ s ≤ 2d [6].
The hypercube statistics program was introduced systematically by Alon, Axenovich, and
Goldwasser [1] (building on Goldwasser and Hansen [5]; see also Bodnár–Pikhurko [2] and [4]).
Defining for integers 0 ≤ k ≤ d the full-rank probability of a (d − k) × d uniform random binary
matrix,
c(d, k) :=

d

Y


1 − 2−i ,

cd := c(d, 0) =

d 
Y


1 − 2−i ,

i=1

i=k+1

with limiting constant c∞ := limd→∞ cd = 0.2887880950 . . . and c∞ (k) := limd→∞ c(d, k) =
c∞ /ck , Alon, Axenovich, and Goldwasser [1, Theorem 2] proved that λ(d, s) = 1 if and only if
s ∈ {0, 2d−1 , 2d }, and that for every admissible s = j · 2k (j odd, 0 ≤ k < d),
λ(d, s) ≥ c(d, k) ≥ cd > c∞ = 0.28878809 . . . .
In their concluding remarks [1, Section 5, p. 8], they posed the central open question on the
global infimum:
Question ([1]): What is the infimum of λ(d, s) over all admissible values of d and
s? Is it cd (1 + o(1)) for large d?
Subsequently, Xu [6] and Chao, Xu, and Zakharov [3] studied the basis-invariant affine
analogue λ∗ (d, s). For even s = j · 2k (k ≥ 1, j odd), Xu proved λ∗ (d, s) = 1 − Θ(2−k ) and
Chao–Xu–Zakharov sharpened this to λ∗ (d, s) = 1−(1−2−(d−k) )2−k +O(2−3k/2 ) for large k (and
d
proved λ∗ (d, 1) = (1 − 2−d )2 −1 exactly, which separates strictly from λ(d, 1) for all d ≥ 2 [4]).
For general odd s, however, Xu [6, Proposition 1.2 and Section 5.1] proved λ∗ (d, s) ≤ 1/2
alongside the same universal lower bound c∞ :
0.2887 ≤ λ∗ (d, s) ≤

1
,
2

and deduced [6, Corollary 1.6] that for s = j · 2k ± 1 (j odd, k ≥ 1), λ∗ (d, s) ≥ (1 − 2−k )/e,
which improves upon c∞ only for k ≥ 3 (since (3/4)/e ≈ 0.2759 < 0.2887).

1.1

Main Results

We resolve Alon, Axenovich, and Goldwasser’s infimum question in the negative and sharpen
Xu’s odd-s bounds across all regimes via a unified fiber-thinned syndrome code construction.
Theorem 1 (Universal Infimum Refutation for Affine Flats and Hypercubes). For every integer
d ≥ 2 and every 1 ≤ s ≤ 2d − 1,
λ(d, s) ≥ λ∗ (d, s) ≥

27
9
9
c(d, 2) = cd > c∞ = 0.32488660 . . . > c∞ .
64
8
8

(1)

In particular, inf d≥2, 1≤s≤2d −1 λ(d, s) ≥ inf d≥2, 1≤s≤2d −1 λ∗ (d, s) ≥ 98 c∞ > 1.125 c∞ , refuting the
cd (1 + o(1)) infimum candidate in [1] and improving the general odd-s lower bound in [6] from
0.2887 to 0.324886.

2


The key observation behind Theorem 1 is that passing from codimension d to codimension
d − 2 replaces 1-point fibers (attained with probability cd ) by 4-point fibers (attained with
probability c(d, 2) = 83 cd ). Packing ⌊s/4⌋ fibers deterministically and independently thinning
a single remaining fiber
at rate 1/4 (if s ≡ 1 (mod 4)) or 3/4 (if s ≡ 3 (mod 4)) achieves
4
exact binomial peak 1 (1/4)(3/4)3 = 27/64 = 0.421875 rather than the crude Poisson limit
8
9
1/e ≈ 0.3679, and 27
64 · 3 = 8 > 1.
Moreover, by imposing a single translation symmetry Tfull = A ∪ (A + v0 ) on the deterministic
flat set inside Fd−2
2 , we capture an exact, dimension-independent bonus from rank-(d − 3) flats.
Theorem 2 (Exact Rank-(d − 3) Translation-Paired Cancellation). For every integer d ≥ 4,
every 1 ≤ s ≤ 2d − 1, and every q ∈ (0, 1),
λ(d, s) ≥ λ∗ (d, s) ≥

i
h
7
c(d, 3) q 3 (1 − q) 1 + (1 − q)4 .
2

(2)

2313
Evaluating (2) at q = 3/4 gives λ∗ (d, s) ≥ 2313
2048 cd > 2048 c∞ > 0.32615569, and evaluating
∗
at q = 747/1000 gives λ (d, s) > 1.129501 c∞ > 0.32618656. Combined with d = 2, 3 (where
Theorem 1 already yields 27/64 = 0.421875 and 189/512 = 0.369140625), we obtain

inf

d≥2, 1≤s≤2d −1

λ(d, s) ≥

inf

d≥2, 1≤s≤2d −1

λ∗ (d, s) > 0.32618656.

For odd weights s lying one unit away from a multiple of 2k (k ≥ 2), the exact finite-fiber
product simultaneously outperforms Xu’s Corollary 1.6 [6] for every k ≥ 2 and halves its
asymptotic deficit below 1/e.
Theorem 3 (Sharp Finite-Fiber Improvement over Xu’s Corollary 1.6). For every integer
d > k ≥ 2 and every integer j ≥ 0 with 1 ≤ j · 2k ± 1 ≤ 2d − 1,


λ(d, j · 2k ± 1) ≥ λ∗ (d, j · 2k ± 1) ≥ c(d, k) 1 − 2−k

2k −1

>

1 − 2−k
.
e

(3)

In the limit d → ∞ followed by k → ∞, the deficit below 1/e satisfies

2k −1
1 −k
1
=
− c∞ (k) 1 − 2−k
2 + O(4−k ),
e
2e

strictly halving the first-order deficit 1e 2−k of Xu’s bound (1 − 2−k )/e (proved in [6, Corollary 1.6]
for odd j) while extending the bound uniformly to all integers j ≥ 0.
Finally, in the axis-aligned hypercube setting λ(d, s), excluding the zero column from
(d−2)×n
B ∈ F2
strictly improves finite-d bounds for every d ≥ 3 and breaks the 2/5 threshold
uniformly at d = 4.
Theorem 4 (Hypercube Non-Zero Column Syndrome Enhancement). For every d ≥ 3 and
every 1 ≤ s ≤ 2d − 1, let c∗ (d, 2) denote the probability that d i.i.d. uniform vectors in Fd−2
\ {0}
2
d−2
27 ∗
∗
span F2 . Then c (d, 2) > c(d, 2) and λ(d, s) ≥ 64 c (d, 2). In particular:
1. For d = 3 and all 1 ≤ s ≤ 7, c∗ (3, 2) = 1 > 7/8 = c(3, 2) and λ(3, s) ≥ 27/64 = 0.421875.
2. For d = 4 and all 1 ≤ s ≤ 15, c∗ (4, 2) = 26/27 > 105/128 = c(4, 2) and
λ(4, s) ≥

27 26
13
2
·
=
= 0.40625 > .
64 27
32
5

3. For d = 5 and all 1 ≤ s ≤ 31, c∗ (5, 2) = 15120/16807 = 0.899625 . . . and λ(5, s) >
0.379529.
Figure 1 summarizes Theorems 1–4 across dimensions d = 3, . . . , 12 and 2-adic shifts
k = 2, . . . , 8.
3


(a) Universal Lower Bounds on ¸ ¤ (d; s) ∙ ¸(d; s)

AAG/Xu limit c1 ¼ 0:2888
Prior universal LB cd = c(d; 0)
Thm. 1: 2764 c(d; 2) > 98 c1 ¼ 0:3249
Thm. 2: paired rank d¡3 (d ¸ 4, > 0:326186)
Thm. 4: cube 2764 c ¤ (d; 2) ( 1332 > 25 at d = 4)
Thm. 3 (k = 3, s ´ § 1 (mod 8)): > 0:3456

13 = 0:40625 > 2
32
5

Lower bound

0.40
0.38
0.36

0.496× def.
0.492× def.

0.36

Asymptotic lower bound (d ! 1)

0.42

(b) Sharp Finite-Fiber Bounds for s = j ¢ 2k § 1 (k ¸ 2)

0.38

0.34

0.484× def.
0.467× def.

0.32

0.34

0.30

0.32
Universal infimum > 0:326186

0.30

Poisson limit 1=e ¼ 0:3679
Prior infimum c1 ¼ 0:2888
Xu (2026) Cor. 1.6: (1 ¡ 2¡k )=e
Thm. 3: c1 (k)(1 ¡ 2¡k )2 ¡ 1

0.28

k

0.28

3

4

5

6

7

8

Dimension d

9

10

11

12

2

3

4
5
6
2-adic shift parameter k

7

8

Figure 1: (a) Universal lower bounds on λ∗ (d, s) ≤ λ(d, s) across d = 3, . . . , 12, comparing
9
the prior cd → c∞ ≈ 0.2888 baseline [1, 6], Theorem 1 ( 27
64 c(d, 2) > 8 c∞ ), Theorem 2 (rank(d − 3) translation-paired bound > 0.326186), Theorem 4 (hypercube nonzero-column bound
27 ∗
64 c (d, 2), giving 13/32 > 2/5 at d = 4), and Theorem 3 for k = 3 (s ≡ ±1 (mod 8), > 0.3456).
(b) Comparison of Theorem 3 against Xu’s Corollary 1.6 [6] for s = j · 2k ± 1 (k = 2, . . . , 8),
demonstrating strict halving of the deficit below 1/e.

2

Fiber-Thinned Syndrome Construction (Proofs of Theorems 1
and 3)

Let n ≥ d ≥ r ≥ 1 be integers and fix any surjective linear map B : Fn2 → Fr2 (for example,
projection onto the first r coordinates). For a uniformly random affine d-flat F = x0 + U ⊆ Fn2
(where U ⊆ Fn2 is a uniformly random d-dimensional linear subspace and x0 ∈ Fn2 is an
independent uniformly random offset), choosing an ordered basis (u1 , . . . , ud ) of U uniformly
at random is equivalent to conditioning d i.i.d. uniform vectors (v1 , . . . , vd ) in Fn2 on linear
Q
i−n ) = 1 − O(2d−n ). Since B is surjective,
independence, an event of probability d−1
i=0 (1 − 2
(Bv1 , . . . , Bvd ) has the exact distribution of d i.i.d. uniform columns in Fr2 , so the matrix
M = [Bu1 | · · · | Bud ] ∈ Fr×d
of B|U converges in total variation at rate O(2d−n ) to a uniform
2
random matrix in Fr×d
(jointly with its image W = B(U )). Furthermore, the GLr (F2 )-symmetry
2
of Fr2 lifts to GLn (F2 ) preserving the uniform distribution of U , so even at every finite n ≥ d,
conditional on rank(B|U ) = r − 1, the image W = B(U ) is exactly uniform over all 2r − 1 linear
hyperplanes of Fr2 .
Lemma 5 (Exact Fiber Cardinalities and Rank-Drop Probability). Let n ≥ d ≥ r ≥ 1, let
B : Fn2 → Fr2 be surjective, let F = x0 + U ⊆ Fn2 be a uniformly random affine d-flat, and let
M ∈ Fr×d
have i.i.d. uniform columns in Fr2 . Then:
2
1. P(rank(M ) = r) = c(d, d − r) = di=d−r+1 (1 − 2−i ). Whenever rank(B|U ) = r, every fiber
B −1 (u) (u ∈ Fr2 ) intersects F = x0 + U in exactly 2d−r points.
Q

2. For r ≥ 2,

P(rank(M ) = r − 1) = (2r − 1) 2−d c(d, d − r + 1).

(4)

Conditional on rank(B|U ) = r−1, the linear image W = B(U ) is uniformly distributed over
all 2r − 1 linear hyperplanes of Fr2 , and the offset B(x0 ) is uniformly distributed on Fr2 and
independent of B|U ; consequently, conditional on W , the affine image B(F ) = B(x0 ) + W
is uniform over the two affine cosets of W , and marginally B(F ) is uniformly distributed
over all 2(2r − 1) affine hyperplanes of Fr2 . Moreover, every fiber B −1 (u) intersects F in
2d−r+1 points if u ∈ B(F ) and in 0 points otherwise.
4


Proof. Part (1) is the standard sequential independence count: given that the first j rows of
M are linearly independent, the (j + 1)-st row (of length d) avoids their 2j -element span with
Q
probability 1 − 2j−d ; multiplying over j = 0, . . . , r − 1 gives di=d−r+1 (1 − 2−i ) = c(d, d − r).
When B|U is surjective onto Fr2 , every coset of ker(B|U ) has size | ker(B|U )| = 2d−r .
For part (2), the rank of M equals r − 1 if and only if the columns of M span a unique
(r − 1)-dimensional subspace W ⊂ Fr2 . There are exactly 2r − 1 such subspaces W (corresponding
to nonzero dual vectors ξ ∈ Fr2 \ {0} via W = ξ ⊥ ). For each fixed W , all d i.i.d. uniform columns
of M lie in W with probability (2r−1 /2r )d = 2−d , and conditional on lying in W ∼
= Fr−1
2 , they
span W with probability c(d, d − (r − 1)) = c(d, d − r + 1) by part (1). Summing over the
2r − 1 disjoint choices of W yields (4). Since x0 ∈ Fn2 is uniform and independent of U , B(x0 ) is
uniform on Fr2 , so B(F ) = B(x0 ) + W is uniform over the two cosets of W , and each u ∈ B(F )
has fiber size | ker(B|U )| = 2d−r+1 .
Proof of Theorem 1. By complementation symmetry λ∗ (d, s) = λ∗ (d, 2d − s), we handle d = 2
and d ≥ 3 separately:
• For d = 2: s = 2 achieves λ∗ (2, 2) = 3/4 = c(2, 1) > 27/64 (taking S to be an affine
hyperplane; note that unlike the hypercube value λ(2, 2) = 1, in the affine 2-flat model
λ∗ (2, 2) = 3/4), and s ∈ {1, 3} achieves λ∗ (2, 1) = λ∗ (2, 3) = (3/4)3 = 27/64 = 0.421875 >
9
8 c∞ by uniform Bernoulli sampling at rate 1/4 (or 3/4) [3]. Note also c(2, 2) = 1, so
27
27
9
64 c(2, 2) = 64 = 8 c2 holds with equality.
• For d ≥ 3 and even s: write s = j · 2k with k ≥ 1 and j odd. Taking j parallel
(n − d + k)-flats [1, 6] yields λ∗ (d, s) ≥ c(d, k) ≥ c(d, 1) = 2cd > 98 cd .
• For d ≥ 3 and odd s: write s = 4ℓ+t with t ∈ {1, 3} and 0 ≤ ℓ ≤ 2d−2 −1. Set r = d−2 ≥ 1
d−2
and fix a surjective linear map B : Fn2 → Fd−2
of cardinality
2 . Choose a subset Tfull ⊂ F2
d−2 ). Define a
ℓ and a single additional syndrome u0 ∈ Fd−2
\
T
(possible
since
ℓ
+
1
≤
2
full
2
random subset S ⊆ Fn2 by including all points of B −1 (Tfull ) deterministically and retaining
each point of B −1 (u0 ) independently with probability q = t/4 ∈ {1/4, 3/4}.
For any affine d-flat F ⊆ Fn2 on which B|U has full rank d − 2, Lemma 5(1) gives
|F ∩ B −1 (Tfull )| = 4ℓ and |F ∩ B −1 (u0 )| = 4, so
P(|F ∩ S| = s) = P Bin(4, t/4) = t =


4
t

!  
t

t
4

t
1−
4

4−t

=

27
.
64

Taking expectations over S, choosing a deterministic realization achieving at least the
expectation, and sending n → ∞ gives λ∗ (d, s) ≥ 27
64 c(d, 2). Because cd = (1 − 1/2)(1 −
27 8
9
1/4) c(d, 2) = 38 c(d, 2), we have 27
c(d,
2)
=
·
c
=
d
64
64 3
8 cd . Finally, cd is strictly decreasing
9
in d with limit c∞ = 0.2887880950 . . ., yielding 8 cd > 98 c∞ = 0.32488660 . . ..
Since λ(d, s) ≥ λ∗ (d, s), (1) follows for every d ≥ 2 and every 1 ≤ s ≤ 2d − 1.
Proof of Theorem 3. By complementation λ∗ (d, s) = λ∗ (d, 2d − s), it suffices to treat s = j · 2k + 1
with j ≥ 0 and s ≤ 2d − 1 (since 2d − (j · 2k − 1) = (2d−k − j)2k + 1). Set r = d − k ≥ 1, fix a
d−k
surjective linear map B : Fn2 → Fd−k
of size j ≤ 2d−k −1 and u0 ∈ Fd−k
\Tfull ,
2 , choose Tfull ⊂ F2
2
−1
−k
and thin B (u0 ) independently at rate q = 2 . On every affine d-flat where B|U has full
rank d − k (asymptotic fraction c(d, k)), |F ∩ B −1 (Tfull )| = j · 2k and |F ∩ B −1 (u0 )| = 2k , so
k
k
the thinned fiber hits 1 point with probability 2k · 2−k (1 − 2−k )2 −1 = (1 − 2−k )2 −1 . Sending
k
n → ∞ gives λ∗ (d, s) ≥ c(d, k)(1 − 2−k )2 −1 .
To prove the strict inequality against Xu’s bound (1 − 2−k )/e for every d > k ≥ 2, observe
that:
1. c(d, k) = di=k+1 (1 − 2−i ) ≥ 1 − di=k+1 2−i = 1 − 2−k + 2−d > 1 − 2−k by the union bound
(Weierstrass product inequality, with equality in the first step when d = k + 1);
Q

P

5


Table 1: Exact comparison of Theorem 3 against Xu’s Corollary 1.6 [6] for s = j · 2k ± 1
(k = 2, . . . , 8, asymptotic d → ∞). All six-digit lower bounds are truncated downward; the
deficit ratio is (e−1 − Thm. 3)/(e−1 − Xu) < 1/2, converging to 1/2.
k

Residue class

Xu (2026) (1 − 2−k )/e

Theorem 3

Gain over Xu

2
3
4
5
6
7
8

s ≡ ±1 (mod 4)
s ≡ ±1 (mod 8)
s ≡ ±1 (mod 16)
s ≡ ±1 (mod 32)
s ≡ ±1 (mod 64)
s ≡ ±1 (mod 128)
s ≡ ±1 (mod 256)

0.275909 (< c∞ )
0.321894
0.344886
0.356383
0.362131
0.365005
0.366442

0.324886 (> c∞ )
0.345617
0.356564
0.362176
0.365016
0.366445
0.367161

+0.048977
+0.023723
+0.011677
+0.005793
+0.002885
+0.001439
+0.000719

Deficit ratio
0.4675
0.4841
0.4921
0.4961
0.4980
0.4990
0.4995

k

2. (1 − 2−k )2 −1 > e−1 because g(N ) = (1 − 1/N )N −1 is strictly decreasing in N ≥ 2 with
limit e−1 .
k

Multiplying these two strict inequalities gives c(d, k)(1 − 2−k )2 −1 > (1 − 2−k )/e for every
d > k ≥ 2.
For the asymptotic deficit as k → ∞, Euler’s q-series identity for (a; q)∞ yields
c∞ (k) =

∞
Y

(1 − 2−i ) = 1 − 2−k +

i=k+1
k

1 −k
4 + O(8−k ),
3

while (1−2−k )2 −1 = exp (2k −1)(−2−k − 21 4−k +O(8−k )) = e−1 1+ 12 2−k +O(4−k ) . Multiplying
gives


2k −1
1
1
c∞ (k) 1 − 2−k
=
1 − 2−k + O(4−k ) ,
e
2


halving the first-order deficit e−1 2−k of (1 − 2−k )/e. Table 1 displays exact downward-truncated
comparisons for k = 2, . . . , 8.

3

Translation-Paired Rank-(d − 3) Cancellation (Proof of Theorem 2)

To push the universal infimum strictly past 98 c∞ , we exploit the rank-(d − 3) flats in Lemma 5(2)
with zero-variance bisection of Tfull .
Lemma 6 (Zero-Variance Translation-Pair Bisection). Let r ≥ 2, fix a nonzero shift vector
v0 ∈ Fr2 \ {0}, and let Tfull = A ∪ (A + v0 ) ⊂ Fr2 be a disjoint union of j translation pairs
{x, x + v0 } (|Tfull | = 2j). For every affine hyperplane H = {y ∈ Fr2 : ⟨ξ, y⟩ = b} with ⟨ξ, v0 ⟩ = 1,
|H ∩ Tfull | = j.
Moreover, among all 2r − 1 nonzero dual vectors ξ ∈ Fr2 \ {0}, exactly 2r−1 satisfy ⟨ξ, v0 ⟩ = 1.
Proof. For every x ∈ A, linearity of the inner product gives ⟨ξ, x+v0 ⟩ = ⟨ξ, x⟩+⟨ξ, v0 ⟩ = ⟨ξ, x⟩+1
(mod 2), so exactly one of {x, x + v0 } satisfies ⟨ξ, y⟩ = b. Summing over the j disjoint pairs gives
|H ∩ Tfull | = j. Since v0 ̸= 0, the linear functional ξ 7→ ⟨ξ, v0 ⟩ is surjective onto F2 , so exactly
2r−1 of the 2r − 1 nonzero vectors ξ satisfy ⟨ξ, v0 ⟩ = 1.
Proof of Theorem 2. Fix d ≥ 4 and any 1 ≤ s ≤ 2d −1. If s is even, λ∗ (d, s) ≥ c(d, 1) > 0.577576.
If s ≡ ±1 (mod 8), writing s = j · 23 ± 1 with an integer j ≥ 0 (covering s = 1, s = 2d − 1,
and both even and odd j), Theorem 3 with k = 3 gives λ∗ (d, s) ≥ c(d, 3)(7/8)7 > 0.345617.
6


This strictly exceeds the right-hand side of (2) for every q ∈ (0, 1), because on (0, 1) we have
max q 3 (1 − q) = 27/256 (at q = 3/4) and max q 3 (1 − q)5 = 33 55 /88 (at q = 3/8), whence
i
h
7 3
7 27
84,375
q (1 − q) 1 + (1 − q)4 ≤
+
2
2 256 16,777,216


< 0.3868 <

7
8

 7

≈ 0.3927.

It therefore remains to treat s ≡ 3 or 5 (mod 8). By complementation symmetry s ↔ 2d − s
(and since 2d ≡ 0 (mod 8) for d ≥ 3), replacing s by 2d − s if necessary we may assume without
loss of generality that s = 8j + 3 with 0 ≤ s ≤ 2d − 5. Then
8j + 3 ≤ 2d − 5 =⇒ 2j + 2 ≤ 2d−2 .
Set r = d − 2 ≥ 2 and fix a nonzero vector v0 ∈ F2d−2 \ {0}, which partitions Fd−2
into
2
2d−3 disjoint pairs {x, x + v0 }. Since j ≤ 2d−3 − 1, we may choose j of these pairs to form
Tfull = A ∪ (A + v0 ) (|Tfull | = 2j) and pick u0 ∈ Fd−2
\ Tfull from an unused pair. Fix a surjective
2
−1 (T
linear map B : Fn2 → Fd−2
,
include
B
)
deterministically,
and retain each point of B −1 (u0 )
full
2
independently with probability q ∈ (0, 1).
Consider a uniformly random affine d-flat F = x0 + U ⊆ Fn2 as n → ∞:
1. Rank d − 2 (probability c(d, 2)): By Lemma 5(1), |F ∩ B −1 (Tfull )| = 4(2j) = 8j and
|F ∩ B −1 (u0 )| = 4, so P(|F ∩ S| = 8j + 3) = 4q 3 (1 − q).
:
2. Rank d − 3 (probability (2d−2 − 1)2−d c(d, 3)): By Lemma 5(2), B(F ) = H = {y ∈ Fd−2
2
d−2
⟨ξ, y⟩ = b} is a uniformly random affine hyperplane of F2 with fiber size 8 on H and 0
2d−3
outside H. By Lemma 6, ⟨ξ, v0 ⟩ = 1 occurs with exact probability 2d−2
, and conditional
−1
on ξ, the independent uniform offset b puts u0 ∈ H with exact probability 1/2. On this
event, |H ∩ Tfull | = j deterministically
(contributing 8j points) and |F ∩ B −1 (u0 )| = 8, so
8 3
P(|F ∩ S| = 8j + 3) = 3 q (1 − q)5 = 56q 3 (1 − q)5 .
The factor (2d−2 − 1) cancels identically for every finite d ≥ 4:


(2d−2 − 1) 2−d c(d, 3) ·

2d−3
1
2d−3
1
·
=
c(d, 3) =
c(d, 3).
2d−2 − 1 2
2d+1
16

Using c(d, 2) = 78 c(d, 3) and summing the two disjoint rank contributions gives
7
1
λ (d, s) ≥ c(d, 3) · 4q 3 (1 − q) +
· 56q 3 (1 − q)5
8
16
∗


=

h
i
7
c(d, 3) q 3 (1 − q) 1 + (1 − q)4 ,
2

257
establishing (2). At q = 3/4, 1 + (1 − q)4 = 257/256 and c(d, 3) = 64
21 cd , yielding 256 ·
2313
2313
9
8 cd = 2048 cd > 2048 c∞ > 0.32615569. At q = 747/1000, exact rational evaluation gives
7 3
64
4
∗
2 q (1 − q)(1 + (1 − q) ) · 21 > 1.129501, whence λ (d, s) > 1.129501 c∞ > 0.32618656.

Remark 7 (Stronger Bound for s ≡ ±1 (mod 8)). For s = 8j + 1, the identical rank-(d − 2) +
rank-(d − 3) calculation gives 12 c(d, 3)q(1 − q)3 [7 + (1 − q)4 ] > 0.340004 at q = 239/1000, while
Theorem 3 at k = 3 already gives > 0.345617. Thus the worst-case residue class for our method
is strictly s ≡ ±3 (mod 8).

4

Hypercube Non-Zero Column Enhancement (Proof of Theorem 4)

In the affine-flat model λ∗ (d, s), the projection of a random d-subspace U ⊆ Fn2 under B : Fn2 →
Fd−2
inevitably allows zero columns (vectors u ∈ U ∩ker B). In the axis-aligned hypercube model
2
λ(d, s), however, we are free to assign every coordinate j ∈ [n] a nonzero column bj ∈ Fd−2
\ {0}
2
(repeating the observation for c∗ (d, k) in [1, Section 2]).
7


Table 2: Exact finite-d universal lower bounds across all 1 ≤ s ≤ 2d − 1 for d = 3, . . . , 10,
comparing the prior baseline cd , Theorem 1 ( 27
64 c(d, 2)), Theorem 2 (q = 747/1000, valid for
∗ (d, 2) for hypercubes). All six-digit entries are truncated downward.
c
d ≥ 4), and Theorem 4 ( 27
64
d

Prior cd

c(d, 2)

3
4
5
6
7
8
9
10

0.328125
0.307617
0.298004
0.293347
0.291056
0.289919
0.289352
0.289070

0.875000 (7/8)
0.369140 (189/512)
0.820312 (105/128)
0.346069
0.794677 (3255/4096) 0.335254
0.782260
0.330016
0.776149
0.327438
0.773117
0.326159
0.771607
0.325521
0.770854
0.325204

∞ 0.288788

0.770101

Thm. 1 (aff./cube)

0.324886 ( 89 c∞ )

Thm. 2 (paired d−3)

Thm. 4 (cube c∗ )

—
0.347454
0.336596
0.331336
0.328748
0.327464
0.326824
0.326505

0.421875 (27/64)
0.406250 (13/32 > 2/5)
0.379529
0.358400 (224/625)
0.344530
0.336092
0.331162
0.328354

0.326186

0.324886

Proof of Theorem 4. Fix d ≥ 3 and set r = d − 2 ≥ 1. Partition [n] into 2r − 1 balanced
coordinate blocks corresponding to the nonzero vectors in Fr2 \ {0}, forming B ∈ Fr×n
. For any
2
r×d
d-subcube with free coordinates I ⊂ [n] whose column matrix BI ∈ F2 has full rank r, every
syndrome u ∈ Fr2 appears exactly 4 times in the d-subcube regardless of the fixed-coordinate offset
BI¯xI¯. Choosing Tfull ⊂ Fr2 of size ⌊s/4⌋ and u0 ∈
/ Tfull thinned at q = (s mod 4)/4 ∈ {1/4, 3/4}
∗
(for odd s; even s already satisfy λ(d, s) ≥ c(d, 1) > 0.5775 > 27/64 ≥ 27
64 c (d, 2)) yields expected
27 ∗
27 ∗
2
r
density 64 c (d, 2) − O(d 2 /n) as n → ∞, hence λ(d, s) ≥ 64 c (d, 2).
To see that c∗ (d, 2) > c(d, 2) for every d ≥ 3, couple d i.i.d. uniform columns in Fr2 with
d i.i.d. uniform columns in Fr2 \ {0} by first sampling the number Z ∼ Bin(d, 2−r ) of zero
columns, and then sampling the remaining d − Z columns i.i.d. uniformly from Fr2 \ {0}. Let
f (m) be the probability that m i.i.d. uniform vectors in Fr2 \ {0} span Fr2 . Clearly f (m) is
non-decreasing in m with f (0) = · · · = f (r − 1) = 0 < f (r) ≤ · · · ≤ f (d) = c∗ (d, 2), and
P(d − Z ≤ r − 1) ≥ P(Z = d) = 2−rd > 0, whence
c(d, 2) = E[f (d − Z)] ≤ 1 − 2−rd f (d) < f (d) = c∗ (d, 2)


for every d ≥ 3 (including d = 3, r = 1, where f (0) = 0 and f (1) = f (2) = f (3) = 1). Evaluating
the exact rank DP over Fd−2
\ {0} gives:
2
• d = 3 (r = 1, 1 nonzero vector): every 3-tuple spans F12 , so c∗ (3, 2) = 1 and λ(3, s) ≥
27/64 = 0.421875.
• d = 4 (r = 2, 3 nonzero vectors): 4 vectors in F22 \ {0} fail to span F22 if and only if all
26
13
4 are equal (probability 3/34 = 1/27), so c∗ (4, 2) = 26/27 and λ(4, s) ≥ 27
64 · 27 = 32 =
0.40625 > 2/5.
• d = 5 (r = 3, 7 nonzero vectors): exact rank enumeration over all 75 = 16,807 tuples
gives 15,120 spanning 5-tuples, so c∗ (5, 2) = 15120/16807 = 0.899625 . . . and λ(5, s) ≥
27 15120
64 · 16807 = 0.37952936 . . ..
Table 2 tabulates the exact finite-d comparison for d = 3, . . . , 10.

5

Formal Verification and Reproducibility

All algebraic identities, exact finite-rank probabilities, and finite-dimensional checks are verified
across three independent layers in the public MIT-licensed companion repository https://
github.com/lluiseriksson/hypercube-affine-statistics-infimum:

8


1. Constructive Lean 4.31.0 Formalization (lean/HypercubeInfimum/): Pure
Lean 4.31.0 core (zero Mathlib, zero sorry, zero warnings, zero Classical.choice across
all 20 theorems audited in AuditAxioms.lean). Lean formally proves the exact product factorizations c(d, 0) = 38 c(d, 2) for all d ≥ 2 and c(d, 2) = 78 c(d, 3) for all d ≥ 3,
9
the universal identity 27
64 c(d, 2) = 8 c(d, 0) > c(d, 0) (thm1_strictly_beats_cd), the
per-pair parity flip of translation-pair bisection (translation_pair_exact_bisection,
while the 2r−1 dual count of Lemma 6 is proved in prose and exhaustively verified in
Python), the exact 1/16 exponent cancellation (thm2_rank_drop_exact_one_sixteenth),
pair-packing capacity 2j + 1 < 2d−2 (thm2_pair_capacity), the exact rational multipliers 2313/2048 and q = 747/1000 (> 1.1295), the 10-factor union-bound tail on c∞
(c_inf_ten_factor_tail_bound), and certified rational inequality checks for k = 2, 3
against Xu (thm3_beats_xu_k2_k3) and d = 3, 4 hypercube bounds (13/32 > 2/5,
thm4_hypercube_nonzero_d3_d4). The probabilistic method step, asymptotic n → ∞
total-variation convergence, Lemma 5, the derivation of c∗ (d, 2) and 1/e, and the asymptotic O(4−k ) expansion of Theorem 3 are proved in prose and cross-checked in exact
rational arithmetic below.
2. Primary Zero-Float Exact Verifier (verify_zero_float.py): Pure stdlib
fractions.Fraction suite (AST-audited for zero floats, 6/6 checks PASS) verifying exact
32-factor brackets on c∞ , alternating-series brackets on 1/e, Theorem 1 (d = 2, . . . , 15),
Theorem 2 (d = 4, . . . , 14), Theorem 3 (k = 2, . . . , 10), Theorem 4 (d = 3, . . . , 10), exhaustive hyperplane bisection in F22 , F32 , F42 , and direct finite-n evaluation on Q6 (d = 4,
s = 3, 5).
3. Independent Cross-Check Verifier (verify_independent.py): Independently implemented algorithms (AST-audited, 5/5 checks PASS): exhaustive GF(2) Gaussian elimination over all 8, 256, and 32,768 matrices for (d, r) ∈ {(3, 1), (4, 2), (5, 3)}; brute-force
enumeration of all 62 affine 4-flats in F52 ; direct rank-2 hyperplane averaging in F32 ; exhaustive complementation and pair-packing capacity checks for 4 ≤ d ≤ 10; and exact rational
verification of the deficit-halving ratio in (0.49, 0.50) for k = 4, . . . , 11.

6

Discussion and Open Problems

Theorem 1 and Theorem 2 prove that the global infimum of both affine-subspace statistics
λ∗ (d, s) and hypercube statistics λ(d, s) lies strictly above 0.326186 > 98 c∞ , narrowing Xu’s
general odd-s affine window from [0.2887, 0.5] to [0.326186, 0.5] and answering Alon, Axenovich,
and Goldwasser’s cd (1 + o(1)) question in the negative. Two natural problems remain open:
1. True value of inf d,s λ∗ (d, s) and inf d,s λ(d, s): Our worst-case residue class is s ≡ ±3
(mod 8), where λ∗ (d, s) ∈ [0.326186, 0.5]. Can non-linear subsets of Fn2 (or axis-aligned
modular codes in Qn ) surpass 1/e ≈ 0.3679 uniformly for all (d, s), or is inf d,s λ∗ (d, s) <
1/e?
2. Higher-rank multi-subspace pairing: For s whose 2-adic structure permits pairing
under a t-dimensional subspace Vt ⊂ Fd−2
(t ≥ 2), the bisection probability increases from
2
1/2 to 1 − 2−t and rank-(d − 4) terms also contribute positively; determining the optimal
multi-rank profile for every residue class modulo 2m remains open.

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, On hypercube statistics, preprint,
arXiv:2410.20498, 2024.
9


[2] L. Bodnár and O. Pikhurko, Some exact values of the inducibility and statistics constants
for hypercubes, preprint, arXiv:2503.03408, 2025.
[3] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , preprint, arXiv:2607.25920, July 2026.
[4] L. Eriksson, Disproving Goldwasser–Hansen Conjecture 9.5, Separating Hypercube from Affine
Subspace Inducibility, and Breaking the 1/2 and 2/5 Modular Barriers, AIRR.SCIENCE,
ARR-2026-5PQDQNK5EZ9498D9, December 2026.
[5] J. Goldwasser and R. Hansen, Inducibility in the hypercube, Journal of Graph Theory 105(4)
(2024), 501–522, doi:10.1002/jgt.23053. (Preprint arXiv:2209.04740.)
[6] Z. Xu, Affine Subspace Statistics in the Hypercube, preprint, arXiv:2604.13402, April 2026.

10
