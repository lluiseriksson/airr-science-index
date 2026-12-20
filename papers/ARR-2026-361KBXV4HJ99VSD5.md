# Exact Phase Transitions n_*(6) = 8 and n_*(7) = 11, Exact Word-Wise 2x2 Transfer-Matrix Law, and Constructive Upper-Bound Refutations (m >= 20) for the Recht-Re Noncommutative AM-GM Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/](https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/ARR-2026-361KBXV4HJ99VSD5-v1.pdf](https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/ARR-2026-361KBXV4HJ99VSD5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-361KBXV4HJ99VSD5` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Optimization and Control
- **Keywords:** Recht-Re conjecture, Noncommutative AM-GM inequality, Random reshuffling, Noncommutative sum of squares, Specht modules, Dixon p-adic lifting, Transfer matrix, Upper-bound refutation, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.45/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026361kbxv4hj99vsd5.v1](https://n2t.net/ark:/77985/a1arr2026361kbxv4hj99vsd5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Phase Transitions n_*(6) = 8 and n_*(7) = 11, Exact Word-Wise 2x2 Transfer-Matrix Law, and Constructive Upper-Bound Refutations (m >= 20) for the Recht-Re Noncommutative AM-GM Conjecture. AIRR.SCIENCE, ARR-2026-361KBXV4HJ99VSD5 (v1). https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/

```bibtex
@article{arr_2026_361kbxv4hj99vsd5,
  author  = {Lluis Eriksson},
  title   = {{Exact Phase Transitions n_*(6) = 8 and n_*(7) = 11, Exact Word-Wise 2x2 Transfer-Matrix Law, and Constructive Upper-Bound Refutations (m >= 20) for the Recht-Re Noncommutative AM-GM Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-361KBXV4HJ99VSD5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-361KBXV4HJ99VSD5/},
}
```

## Abstract

Given n positive semidefinite Hermitian matrices A_1,...,A_n in C^{D x D} with sum_{i=1}^n A_i <= nI, the Recht-Re noncommutative arithmetic-geometric mean (NC AM-GM) conjecture (COLT 2012) asks whether the m-factor without-replacement average W_{m,n}(A) satisfies -I <= W_{m,n}(A) <= I. While disproved starting at (5,5) by Lai-Lim (ICML 2020) and De Sa (NeurIPS 2020), Zhong (arXiv:2610.04874, 2026) proved sufficiency for n >= 2 ceil(m/2)^2, and prior work resolved m <= 5 (n_*(5) = 6) and sharpened the Boolean-harmonic sufficiency ceiling to n >= csc^2(pi/(2m)) ~ (4/pi^2) m^2. We establish three main results: (1) Exact phase transitions for degrees m = 6 and m = 7: for all D >= 1, -I <= W_{6,n}(A) <= I holds if and only if n >= 8 (n_*(6) = 8), and -I <= W_{7,n}(A) <= I holds if and only if n >= 11 (n_*(7) = 11), with one-sided upper bounds W_{6,7} <= I and W_{7,n} <= I (n >= 9) also holding universally. Every integer below Zhong's arXiv threshold 2 ceil(m/2)^2 -- namely n in {8..17} for m = 6 and n in {11..31} for m = 7, plus (6,7), (7,9), (7,10) upper bounds -- is closed by explicit degree-7 Specht-reduced noncommutative sum-of-squares certificates over Q (65 exact-Q certificates, 41,340 zero-residual orbit equations, 780 Gram blocks, 7,311 strictly positive exact-Q LDL^T pivots); (2) Exact word-wise 2x2 transfer-matrix law and uniform lower refutation: for a one-parameter rank-(n-1) S_n-equivariant real symmetric PSD family A_i(lambda) in R^{n x n} with sum A_i = nI_n, every individual repetition-free word satisfies <u, A_{i_m}...A_{i_1} u> = (T(n,lambda)^m)_{1,1} without averaging, where det T = 1 and Tr(T)/2 = 1 - 1/n at lambda_crit = 3 - 2/n. This proves lambda_min(W_{m,n}) < -1 for all m >= 5 and all m <= n < (1/2) csc^2(pi/(2m)) = 1/(1 - cos(pi/m)) = (2/pi^2) m^2 + 1/6 + O(m^-2) -- strictly improving Zhong's 1/(1 - cos(pi/(m-1))) and matching n_*(m) = max(m, ceil((1/2) csc^2(pi/(2m)))) across all seven resolved degrees 1 <= m <= 7; (3) First explicit constructive refutations of the one-sided upper bound W_{m,n} <= I for all m >= 20 and all m <= n < (1/2) csc^2(pi/m) = 1/(1 - cos(2*pi/m)) = (1/(2*pi^2)) m^2 + 1/6 + O(m^-2), beginning at (20,20) with exact rational witness lambda = 11/4 achieving > +1.038027 > 1, verified by direct 20x20 rational matrix multiplication and zero-axiom Lean 4.36.0 kernel reduction.

## Full Text

AIRR.SCIENCE · ARR-2026-361KBXV4HJ99VSD5 v1 [Mathematics] 13 Dec 2026

Exact Phase Transitions n∗(6) = 8 and n∗(7) = 11, Exact
Word-Wise 2 × 2 Transfer-Matrix Law, and
Constructive Upper-Bound Refutations (m ≥ 20) for
the Recht–Ré Noncommutative AM–GM Conjecture
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Public Record ID: ARR-2026-361KBXV4HJ99VSD5

December 8, 2026
Abstract
Pn
Given n positive semidefinite Hermitian matrices A1 , . . . , An ∈ CD×D with i=1 Ai ⪯ nI,
the Recht–Ré noncommutative arithmetic–geometric mean (NC AM–GM) conjecture (COLT
2012) asks whether the m-factor without-replacement average
Wm,n (A1 , . . . , An ) :=

(n − m)!
n!

X

Ai 1 · · · Ai m

i1 ,...,im ∈[n]
distinct

satisfies −I ⪯ Wm,n (A) ⪯ I. While disproved starting at (5, 5) by Lai–Lim (ICML 2020) and
De Sa (NeurIPS 2020), Zhong (arXiv:2610.04874, 2026) proved sufficiency for n ≥ 2⌈m/2⌉2 , and
subsequent work resolved m ≤ 5 (n∗ (5) = 6) and sharpened the Boolean-harmonic sufficiency
ceiling to n ≥ csc2 (π/(2m)) ∼ π42 m2 . The exact validity threshold n∗ (m) for every m ≥ 6, as
well as explicit refutations of the one-sided upper bound Wm,n ⪯ I, remained open.
We establish three main results:
1. Exact phase transitions for degrees m = 6 and m = 7: Unconditionally for all D ≥ 1,
−I ⪯ W6,n (A) ⪯ I holds if and only if n ≥ 8 (n∗ (6) = 8), and −I ⪯ W7,n (A) ⪯ I holds
if and only if n ≥ 11 (n∗ (7) = 11). Moreover, the upper bound W6,7 ⪯ I and W7,n ⪯ I
(n ≥ 9) hold universally. Every integer below Zhong’s arXiv threshold 2⌈m/2⌉2 —namely
n ∈ {8, . . . , 17} for m = 6 and n ∈ {11, . . . , 31} for m = 7, together with (6, 7), (7, 9), and
(7, 10) upper bounds—is closed by explicit degree-7 Specht-reduced noncommutative sumof-squares certificates over Q (65 certificates in total: 41,340 exact orbit equations with
zero residual, 780 Gram blocks, and 7,311 strictly positive exact-Q LDL⊤ pivots), making
the finite-range resolution completely independent of any unrefereed tail sharpening.
2. Exact word-wise 2 × 2 transfer-matrix law and uniform lower refutation
1
2
rank-(n − 1) Sn -equivariant real symmetric PSD
2 csc (π/(2m)): For a one-parameter
Pn
family Ai (λ) ∈ Rn×n ( i=1 Ai = nIn ), we prove in five lines that every individual
repetition-free word satisfies ⟨u, Aim · · · Ai1 u⟩ = (T (n, λ)m )1,1 without averaging, where
T (n, λ) ∈ R2×2 has critical point λcrit = 3−2/n (det T = 1, 12 Tr T = 1−1/n). This yields
π
1
λmin (Wm,n ) < −1 for all m ≥ 5 and all m ≤ n < 12 csc2 ( 2m
) = 1−cos(π/m)
= π22 m2 +
1
1
−2
)—strictly improving Zhong’s 1−cos(π/(m−1)) , mirroring the Boolean-harmonic
6 + O(m
π
2 π
ceiling csc ( 2m ) by an exact factor of 2, and matching n∗ (m) = max(m, ⌈ 12 csc2 ( 2m
)⌉)
across all seven resolved degrees m ∈ {1, . . . , 7}.
3. First explicit constructive refutations of the upper bound Wm,n ⪯ I (m ≥ 20):
Setting the eigen-argument of T (n, λ) to 2π/m proves λmax (Wm,n ) > +1 for all m ≥ 20
π
1
and all m ≤ n < 12 csc2 ( m
) = 1−cos(2π/m)
= 2π1 2 m2 + 16 + O(m−2 ). At the threshold
degree (m, n) = (20, 20), the rational witness λ = 11
4 yields ⟨u, W20,20 u⟩ ≈ +1.038028 > 1,
verified directly by exact 20 × 20 rational matrix multiplication and by zero-axiom kernel
reduction in Lean 4.36.0.

1


All certificates, raw word expansions, rational refutations, and threshold inequalities are
audited across three independent layers: a standalone Init-only Lean 4.36.0 formalization
(21/21 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool), an AST-audited
pure-stdlib zero-float Python verifier, and a pytest suite.

1

Introduction and Main Results

Let A1 , . . . , An ∈ CD×D be Hermitian positive semidefinite (PSD) matrices satisfying the normalized
arithmetic-mean constraint
Ai ⪰ 0

n
X

(i = 1, . . . , n),

Ai ⪯ nID ,

(1)

i=1

and let A0 := nID − ni=1 Ai ⪰ 0 denote the slack matrix. Motivated by comparing random
reshuffling (without-replacement stochastic gradient descent) against with-replacement sampling
on quadratic objectives, Recht and Ré [1] conjectured that for all 1 ≤ m ≤ n and all dimensions
D ≥ 1, the symmetrized without-replacement m-factor product
P

Wm,n (A1 , . . . , An ) :=

X
(n − m)!
Ai1 Ai2 · · · Aim
n!
i ,...,i ∈[n]
1

(2)

m

distinct

satisfies the two-sided spectral bound
−ID ⪯ Wm,n (A1 , . . . , An ) ⪯ ID .

(3)

Since the index set of distinct m-tuples is invariant under tuple reversal (i1 , . . . , im ) 7→ (im , . . . , i1 )
and each Ai is Hermitian, Wm,n (A) is always Hermitian; moreover, (3) is equivalent to the
operator-norm bound ∥Wm,n (A)∥op ≤ 1.
Historical arc and state of the art. The cases m = 1 and m = 2 are elementary, and Israel,
Krahmer, and Ward [2] established m = 3 for all n ≥ 3 (see also Zhang [3]). For eight years the
general conjecture remained open until Lai and Lim [4] (via the noncommutative Positivstellensatz
and semidefinite programming) and De Sa [5] (via explicit rank-deficient block constructions)
independently disproved (3) starting at (m, n) = (5, 5), exhibiting λmin (W5,5 ) < −1.
In October 2026, Zhong [6] initiated the quantitative phase-transition theory of (3), proving via
Boolean harmonic decomposition and Chebyshev vertex measures that (3) holds unconditionally
1
whenever n ≥ 2⌈m/2⌉2 ∼ 21 m2 , while constructing counterexamples for n < 1−cos(π/(m−1))
∼ π22 m2 .
Two recent working papers sharpened the low-degree and Boolean-harmonic boundaries: Eriksson [8]
π
π
lowered the Boolean-harmonic sufficiency ceiling to n ≥ csc2 ( 2m
) ∼ π42 m2 and proved that csc2 ( 2m
)
is unimprovable within the level-wise Boolean-harmonic quadrature framework, while Eriksson [9]
resolved degrees m = 4 (n∗ (4) = 4) and m = 5 (n∗ (5) = 6) via the degree-5 quadratic module.
Three fundamental questions remained open:
(Q1) What are the exact validity thresholds n∗ (m) := min{n0 ≥ m : (3) holds ∀n ≥ n0 , D ≥ 1}
for degrees m ≥ 6, where the Boolean-harmonic framework is provably stuck at n ≥ 15
(m = 6) and n ≥ 21 (m = 7)?
1
(Q2) Can the lower counterexample threshold 1−cos(π/(m−1))
be sharpened uniformly for all m ≥ 5,
and does the resulting barrier predict the true phase transition n∗ (m)?

(Q3) Does the one-sided upper bound Wm,n (A) ⪯ I ever fail for PSD matrices satisfying (1)—and
if so, at what explicit degree m does the first constructive upper-bound violation occur?

2


Main theorems. We answer (Q1) completely for m = 6 and m = 7, answer (Q2) for all m ≥ 5,
and answer (Q3) constructively for all m ≥ 20.
Theorem 1.1 (Exact Phase Transition for Degree m = 6). Let n ≥ 6. The Recht–Ré inequality
−ID ⪯ W6,n (A1 , . . . , An ) ⪯ ID holds for all D ≥ 1 and all Hermitian PSD tuples satisfying (1) if
and only if n ≥ 8:
n∗ (6) = 8.
Specifically:
(a) For n = 6 and n = 7, there exist explicit rational rank-(n − 1) real symmetric PSD matrices
P
in Rn×n with ni=1 Ai = nIn satisfying
λmin (W6,6 ) ≤ −

176
= −1.408 < −1,
125

λmin (W6,7 ) ≤ −

1,982,251
≈ −1.147136 < −1.
1,728,000

(b) For every n ∈ {8, 9, . . . , 17}, both I −W6,n and I +W6,n admit explicit exact-Q decompositions
(7)
in the degree-7 Specht-reduced pure quadratic module Qn (12 active isotypic blocks, 636
canonical orbits, strictly positive exact-Q LDL⊤ factorizations). For every n ≥ 18, (3) holds
by Zhong’s theorem [6] (n ≥ 2⌈6/2⌉2 = 18).
(7)

(c) The upper bound W6,7 (A) ⪯ I also holds unconditionally via an exact-Q certificate in Q7 .
Theorem 1.2 (Exact Phase Transition for Degree m = 7). Let n ≥ 7. The Recht–Ré inequality
−ID ⪯ W7,n (A1 , . . . , An ) ⪯ ID holds for all D ≥ 1 and all Hermitian PSD tuples satisfying (1) if
and only if n ≥ 11:
n∗ (7) = 11.
Specifically:
(a) For n ∈ {7, 8, 9, 10}, explicit rational rank-(n − 1) real symmetric PSD tuples in Rn×n with
Pn
i=1 Ai = nIn violate the lower bound, reaching
λmin (W7,7 ) ≤ −

337
≈ −1.560185,
216

λmin (W7,10 ) ≤ −

1,859,375
≈ −1.050808 < −1.
1,769,472

(b) For every n ∈ {11, 12, . . . , 31}, both I − W7,n and I + W7,n admit explicit exact-Q certificates
(7)
in Qn with zero orbit residual and strictly positive exact-Q LDL⊤ factorizations. For every
n ≥ 32, (3) holds by Zhong’s theorem [6] (n ≥ 2⌈7/2⌉2 = 32).
(c) The upper bound W7,n (A) ⪯ I also holds unconditionally for n = 9 and n = 10 via exact-Q
(7)
certificates in Qn .
π
Remark 1.3 (Dependence on prior tail bounds). In [8], the Boolean-harmonic ceiling csc2 ( 2m
)
already yields n ≥ 15 for m = 6 and n ≥ 21 for m = 7. By extending our exact-Q degree-7
certificates all the way to n = 17 (m = 6) and n = 31 (m = 7), Theorems 1.1 and 1.2 rely only on
Zhong’s arXiv preprint [6, Theorem 1.1] (n ≥ 2⌈m/2⌉2 ) for the infinite tails while independently
confirming n ∈ {15, 16, 17} and n ∈ {21, . . . , 31} by noncommutative sum of squares.

Theorem 1.4 (Exact Word-Wise 2 × 2 Transfer-Matrix Law and Bilateral All-m Refutations).
√1 (1, . . . , 1)⊤ ∈ Rn , P ⊥ := In − uu⊤ ,
For any n ≥ 3 and λ ∈ [1, n], let µ := n−λ
1
n−2 ≥ 0, u :=
n
√
−1/2
−1
ẽi := P1⊥ ei /∥P1⊥ ei ∥2 , and wi := λ
u + 1 − λ ẽi . Define the Sn -equivariant real symmetric
PSD matrices

n×n
Ai (λ) := λwi wi⊤ + µ P1⊥ − ẽi ẽ⊤
(i = 1, . . . , n).
(4)
i ∈R
Then Ai (λ) ⪰ 0,

i=1 Ai (λ) = nIn , and:

Pn

3


(a) Word-wise transfer law: For every 1 ≤ m ≤ n and every individual tuple (i1 , . . . , im ) of
distinct indices in [n] (with no averaging required),


1

T (n, λ) := 


⟨u, Aim (λ) · · · Ai1 (λ) u⟩ = T (n, λ)m 1,1 ,


1

λ−1
−
n−1 
.
n + 2 − 2λ 
n−2


(5)

Consequently, ⟨u, Wm,n (A(λ))u⟩ = (T (n, λ)m )1,1 .
(b) Uniform lower refutation (all m ≥ 5): Whenever m ≥ 5 and
1
1
π
m≤n<
= csc2
1 − cos(π/m)
2
2m


=

2 2 1
m + + O(m−2 ),
π2
6

(6)

there exists λ∗ ∈ (1, 3 − 2/n) such that λmin (Wm,n (A(λ∗ ))) ≤ −(det T (n, λ∗ ))m/2 < −1. In
π2
484
particular, since m(1 − cos(π/m)) ≤ 2m
< 98m
< 1 for every m ≥ 5, λmin (Wm,m ) < −1 for
every m ≥ 5.
(c) First explicit upper-bound refutation (all m ≥ 20): Whenever m ≥ 20 and
1
1
π
m≤n<
= csc2
1 − cos(2π/m)
2
m


=

1
1
m2 + + O(m−2 ),
2
2π
6

(7)

there exists λ+ ∈ (1, 3 − 2/n) such that λmax (Wm,n (A(λ+ ))) ≥ +(det T (n, λ+ ))m/2 > +1,
2
968
refuting the one-sided upper bound Wm,n ⪯ I. Because m(1 − cos(2π/m)) ≤ 2π
m < 49m < 1
holds for every m ≥ 20, Wm,m ̸⪯ I for all m ≥ 20. At the exact first degree (m, n) = (20, 20),
the rational witness λ = 11
4 yields
⟨u, W20,20 (A(11/4))u⟩ =

677746672864785552414082890617999
≈ +1.03802775 > 1.
652917681394503647788073710780416

Corollary 1.5 (Complete Classification of Degrees 1 ≤ m ≤ 7). Combining Theorems 1.1 and 1.2
with [2, 9], the exact Recht–Ré validity threshold n∗ (m) for every degree m ∈ {1, 2, 3, 4, 5, 6, 7} is
given by

n∗ (1), n∗ (2), n∗ (3), n∗ (4), n∗ (5), n∗ (6), n∗ (7) = (1, 2, 3, 4, 6, 8, 11),
which satisfies the closed-form law


n∗ (m) = max m,


1
π
csc2
2
2m


∀ m ∈ {1, 2, 3, 4, 5, 6, 7}.

(8)

π
Notice the striking exact factor-of-2 duality between our lower refutation barrier 12 csc2 ( 2m
)
π
2
and the sharp Boolean-harmonic sufficiency ceiling csc ( 2m ) of [8] (Figure 1). Moreover, nu(7)

merical Clarabel SDP experiments on Qn indicate agreement to ∼ 10−6 between our transfermatrix minimum minλ (T (n, λ)m )1,1 and the degree-7 NC-SOS lower bound across all tested pairs
(6, 6), (6, 7), (6, 8), (6, 9), (7, 7), (7, 10), (7, 11) (empirical observation, not proved analytically for
m ≥ 6).

2

The Word-Wise 2 × 2 Transfer-Matrix Law and Bilateral Refutations

We give the complete self-contained proof of Theorem 1.4, which requires no averaging and reduces
the noncommutative product of m distinct n × n matrices to the m-th power of a single 2 × 2
matrix.
4


(a) Global (m, n) phase diagram of Recht–Ré (2012)

Number of PSD matrices n

120
100

(b) Exact-ℚ bridge closing m = 6 ([8, 17]) & m = 7 ([11, 31])

Proved (Chebyshev): n ≥ csc2 (π/2m) ∼ π42 m2
Open band [ 12 csc2 (π/2m), csc2 (π/2m)) (m ≥ 8)
Lower refuted (Thm. 3): n < 12 csc2 (π/2m) ∼ π22 m2
Upper refuted (λmax (Wm, n) > 1, m ≥ 20): n < 12 csc2 (π/m)
Prior refutation 1 − cos(π1/(m − 1))
Prior exact n * (m) (m ≤ 5)
This work: n * (6) = 8, n * (7) = 11

80
60
First upper violation
(20, 20) : > +1.038

40

Boolean-harmonic csc2 (π/2m) (15, 21)
Exact lower barrier 12 csc2 (π/2m)
Proved prior (m ≤ 5)
Zhong tail 2⌈m/2⌉2 (n ≥ 18, 32)
65 exact-ℚ deg-7 SOS certs ([8, 17], [11, 31])
Exact-ℚ refutations (λmin (Wm, n) < −1)

30

Number of PSD matrices n

140

25
20
15

n * (7) = 11
n * (6) = 8

10

20
5
0

5

10

15

20

Word degree m

4

5

Word degree m

6

7

Figure 1: (a) Global (m, n) phase diagram of the Recht–Ré conjecture for 1 ≤ m ≤ 24, showing
the exact factor-2 mirror between our uniform lower refutation barrier 12 csc2 (π/(2m)) and the
Boolean-harmonic ceiling csc2 (π/(2m)), together with the newly discovered upper-bound refutation
wedge n < 12 csc2 (π/m) beginning at (20, 20). (b) Zoom on m ∈ {4, 5, 6, 7} showing all 65 exact-Q
degree-7 Specht-SOS certificates covering n ∈ [8, 17] (m = 6) and n ∈ [11, 31] (m = 7) up to
Zhong’s tail 2⌈m/2⌉2 (n ≥ 18, 32).
feasibility and sum-to-nIn ). For λ ∈ [1, n] we have
Proof of Theorem 1.4. Step 1 (PSD
√
n−λ
−1/2
µ = n−2 ≥ 0 and wi = λ
u + 1 − λ−1 ẽi is a unit vector since u ⊥ ẽi . Because P1⊥ − ẽi ẽ⊤
i is
the orthogonal projection onto 1⊥ ∩ ẽ⊥
,
each
A
(λ)
is
a
nonnegative
linear
combination
of
rank-1
i
i
and rank-(n − 2) orthogonal projections; hence Ai (λ) ⪰ 0 (with rank Ai (λ) = n − 1 for λ ∈ [1, n)).
P
P
n
Using ni=1 ẽi = 0 and ni=1 ẽi ẽ⊤
i = n−1 P1⊥ , we compute
n
X
i=1

Ai (λ) =

n
X

u+

√

λ − 1 ẽi u +


√

λ − 1 ẽi

⊤


+µ n−

i=1

= n uu⊤ +

n
P1⊥
n−1


n
(λ − 1) + (n − 2)µ P1⊥ = n uu⊤ + n P1⊥ = nIn ,
n−1

since (λ − 1) + (n − 2)µ = (λ − 1) + (n − λ) = n − 1.
1
Step 2 (Exact word-wise 2 × 2 recurrence). Observe that ⟨ẽi , ẽj ⟩ = − n−1
for all i ̸= j.
Direct action of Ai (λ) on u and on ẽj (j ̸= i) gives
√
Ai (λ) u = u + λ − 1 ẽi ,
(9)
√
λ−1
µ − (λ − 1)
Ai (λ) ẽj = −
u + µ ẽj +
ẽi
(j ̸= i).
(10)
n−1
n−1
Fix any repetition-free tuple (i1 , . . . , im ) of distinct indices in [n]. We prove by induction on
k ∈ {0, 1, . . . , m} that
Aik (λ) · · · Ai1 (λ) u = αk u +

√

λ−1

k
X

βk,r ẽir ,

r=1

where the pair (αk , Bk )⊤ with Bk := kr=1 βk,r satisfies (α0 , B0 )⊤ = (1, 0)⊤ and (αk+1 , Bk+1 )⊤ =
T (n, λ)(αk , Bk )⊤ . The base case k = 0 is immediate. For the induction step, since ik+1 ∈
/
{i1 , . . . , ik }, applying (9) and (10) yields
P

αk+1 = αk −

k
λ−1 X
λ−1
βk,r = αk −
Bk ,
n − 1 r=1
n−1

5


√
while the coefficient of λ − 1 ẽir becomes µβk,r for 1 ≤ r ≤ k and αk + µ−(λ−1)
n−1 Bk for r = k + 1.
Summing over r = 1, . . . , k + 1 gives
nµ − (λ − 1)
µ − (λ − 1)
Bk = αk +
Bk+1 = αk + µ +
Bk .
n−1
n−1


Substituting µ = n−λ
n−2 , the numerator simplifies identically:
n(n − λ) − (λ − 1)(n − 2) = (n − 1)(n + 2 − 2λ),
⊤
k
⊤
yielding Bk+1 = αk + n+2−2λ
n−2 Bk . Hence (αk , Bk ) = T (n, λ) (1, 0) . Because u ⊥ ẽir for every
m
r, it follows that ⟨u, Aim · · · Ai1 u⟩ = αm = (T (n, λ) )1,1 . Averaging over all n!/(n − m)! distinct
tuples gives the same value, proving (a).
Step 3 (Spectral geometry of T (n, λ) and critical point λcrit = 3−2/n). Direct expansion
yields

(n − 1)(n + 2 − 2λ) + (n − 2)(λ − 1) − (n − 1)(n − 2)
(3 − λ)n − 2
=
, (11)
(n − 1)(n − 2)
(n − 1)(n − 2)
1
n−λ
Tr T (n, λ) =
= µ.
(12)
2
n−2

det T (n, λ) − 1 =

Thus det T (n, λ) > 1 if and only if λ < λcrit := 3 − n2 . At λ = λcrit (which lies strictly inside (1, n)
for all n ≥ 3), we have identically
1
1
Tr T (n, λcrit ) = 1 − ∈ (0, 1).
2
n

det T (n, λcrit ) = 1,

Hence at λ = λcrit the eigenvalues of T are a complex conjugate pair e±iϕcrit with cos ϕcrit = 1 − n1 ,

0
n
while at λ = 1 we have T (n, 1) = 11 n/(n−2)
with distinct positive real eigenvalues 1 and n−2
.
√
Whenever T (n, λ) has nonreal eigenvalues re±iϕ (r = det T ), writing T11 = 1 and 12 Tr T = r cos ϕ
sin(m−1)ϕ 
mϕ T
in the Chebyshev basis T m = rm sin
I gives the closed-form expression
sin ϕ · r −
sin ϕ
T (n, λ)

m
1,1

=r

m


1 − r cos ϕ
sin mϕ .
cos mϕ +
r sin ϕ


(13)

Notice that whenever sin mϕ = 0, the second term vanishes identically and (T m )1,1 = rm cos(mϕ) =
(det T )m/2 (−1)k at ϕ = kπ/m!
Step 4 (Proof of (b) and (c)). On [1, λcrit ], the discriminant ∆(λ) := ( 12 Tr T (n, λ))2 −
2
n
1
− n−2
det T (n, λ) is continuous and satisfies ∆(1) = n−1
= (n−2)
2 > 0 and ∆(λcrit ) = (1 −
n−2
1 2
2n−1
n ) − 1 = − n2 < 0.

Let λ0 := max{λ ∈ [1, λcrit ] : ∆(λ) = 0}. Since ∆(1) > 0 > ∆(λcrit ),
we have the strict inequalities 1 < λ0 < λcrit and ∆(λ) < 0 for all λ ∈ (λ0 , λcrit ]. Moreover,
1
n−λ
2
2 Tr T (n, λ) = n−2 > 0 throughout [1, λcrit ] (as n − λcrit = n − 3 + n > 0 for all n ≥ 3).

Consequently, the eigen-argument ϕ(λ) := arccos √Tr T (n,λ)
varies continuously on [λ0 , λcrit ]
2

det T (n,λ)

from ϕ(λ0 ) = 0 to ϕ(λcrit ) = arccos(1 − n1 ), and every λ ∈ (λ0 , λcrit ) automatically satisfies
1 < λ0 < λ < 3 − n2 .
π
• For (b): condition (6) is equivalent to 1 − n1 < cos(π/m), i.e., ϕcrit > m
. By the intermediate
value theorem there exists λ∗ ∈ (λ0 , λcrit ) with ϕ(λ∗ ) = π/m. Since λ∗ < λcrit , det T (n, λ∗ ) >
1, so (13) gives (T (n, λ∗ )m )1,1 = −(det T (n, λ∗ ))m/2 < −1. Because 1 − cos x ≤ x2 /2 and
π2
484
π < 22/7, for all m ≥ 5 we have m(1 − cos(π/m)) ≤ 2m
< 98m
< 1 (since 98 · 5 = 490 > 484),
so n = m satisfies (6).

• For (c): condition (7) is equivalent to 1 − n1 < cos(2π/m), i.e., ϕcrit > 2π
m . By continuity
there exists λ+ ∈ (λ0 , λcrit ) with ϕ(λ+ ) = 2π/m, whence (13) yields (T (n, λ+ )m )1,1 =
2
+(det T (n, λ+ ))m/2 > +1, refuting Wm,n ⪯ I. For all m ≥ 20, m(1 − cos(2π/m)) ≤ 2π
m <
968
49m < 1 (since 49 · 20 = 980 > 968 > 931 = 49 · 19), so n = m satisfies (7) for every m ≥ 20.
Exact integer matrix powering of T (20, 11/4)20 gives the stated fraction > 1.038027 > 1.
6


(a) Sharp lower transitions at n * (6) = 8 and n * (7) = 11

(b) First constructive upper-bound refutations (λmax (Wm, m) > 1)

(6, 6): min −1.4088 < −1
(6, 7): min −1.1472 < −1
(6, 8): min −0.9926 > −1 (n * (6) = 8)
(7, 10): min −1.0512 < −1
(7, 11): min −0.9715 > −1 (n * (7) = 11)

0.5

0.0

−0.5
−1.0
−1.5

1.2
Exact ℚ witness λ = 11/4
f20, 20(11/4) ≈ + 1.0380 > 1

1.1

(T(m, λ)m)1, 1 = ⟨u, Wm, m(A(λ))u⟩

(T(n, λ)m)1, 1 = ⟨u, Wm, n(A(λ))u⟩

1.0

1.0
0.9
0.8
0.7

m = n = 18: max < 1
m = n = 19: max < 1
m = n = 20: max +1.0383 > 1 (first!)
m = n = 21: max +1.0893 > 1
m = n = 22: max +1.1375 > 1

0.6
1.0

1.5

2.0

2.5

3.0

Equivariant family parameter λ

3.5

4.0

2.0

2.2

2.4

2.6

2.8

Equivariant family parameter λ ∈ [2, 3]

3.0

Figure 2: (a) Transfer-matrix curves (T (n, λ)m )1,1 across the sharp phase transitions n∗ (6) = 8
and n∗ (7) = 11. (b) First constructive violations of the upper bound Wm,m ⪯ I: m = 18, 19 stay
below 1, whereas m = 20 crosses +1 to +1.03835 (with exact rational witness λ = 11/4 achieving
+1.03803).
Remark 2.1 (Empirical zero-slack optimality in the 4-parameter Sn -equivariant class). The most
general Sn -equivariant real symmetric PSD tuple in Rn×n takes the form Ai = auu⊤ + b(uẽ⊤
i +
⊤
⊤
⊤
2
ẽi u ) + cẽi ẽi + d(P1⊥ − ẽi ẽi ) with a, c, d ≥ 0, b ≤ ac, a ≤ 1, and c + (n − 2)d ≤ n − 1. The exact
−b2 /(n−1) 
same word-wise proof gives Tgen = a1 (nd−c)/(n−1)
. Numerical grid sweeps across 4 ≤ m ≤ 20
indicate empirically that both extremal values are attained with zero slack (a = 1, b2 = c,
c + (n − 2)d = n − 1, i.e., A0 = 0), recovering (4); we leave a general analytic proof of zero-slack
optimality for all m as an open exercise.

3

Specht-Reduced Degree-7 Quadratic Module and Dixon ExactQ Synthesis

To prove −I ⪯ Wm,n (A) ⪯ I universally over all matrix dimensions D ≥ 1, we certify I ± Wm,n in
the degree-7 pure quadratic module
Q(7)
n :=

(
X
ℓ

Q∗ℓ A0 Qℓ +

n X
X

)
∗
Ri,ℓ
Ai Ri,ℓ

: Qℓ , Ri,ℓ ∈ C⟨A1 , . . . , An ⟩≤3 ,

(14)

i=1 ℓ

where A0 = nI − ni=1 Ai ⪰ 0. Notice that pure unweighted squares P ∗ P (deg P ≤ 3) are
P
(7)
(7)
automatically redundant since nP ∗ P = P ∗ A0 P + ni=1 P ∗ Ai P ∈ Qn . Every polynomial in Qn
is manifestly PSD on all Hermitian PSD n-tuples satisfying (1) in every dimension D ≥ 1.
P

3.1

Exact Sn /Sn−1 Isotypic Reduction via Finite-Support Specht Vectors

Since I ± Wm,n is invariant under the symmetric group Sn (permuting A1 , . . . , An ) and under
Hermitian adjoint reversal w 7→ w∗ , averaging any certificate over Sn ×{id, ∗} preserves membership
(7)
in Qn and block-diagonalizes the Gram matrices of Q∗ A0 Q under Sn and of R1∗ A1 R1 under Sn−1 .
Every noncommutative monomial of degree ≤ 3 involves k ∈ {0, 1, 2, 3} distinct external indices.
Consequently, for all N ≥ 6 (where N = n for A0 and N = n − 1 for A1 ), only the seven Specht
irreps of SN with |λ/λ1 | ≤ 3 occur:
triv = (N ),

std = (N − 1, 1),

sym2 = (N − 2, 2),
7

anti2 = (N − 2, 1, 1),


sym3 = (N − 3, 3),

hook21 = (N − 3, 2, 1),

anti3 = (N − 3, 1, 1, 1).

By Schur’s lemma, each isotypic block is completely captured by a single weight vector eα in the
Specht module, and every eα has exact integer support on at most 6 indices {1, . . . , 6}:
• triv: constant 1 on all injective k-tuples Inj(k, N );
• std: δir ,1 − δir ,2 in each slot r ∈ {1, . . . , k} (k multiplicities);
• sym2: s(i, j) = (δi,1 − δi,2 )(δj,3 − δj,4 ) + (δi,3 − δi,4 )(δj,1 − δj,2 ) on each pair of slots (1 in V2 ,
3 in V3 );
• anti2: a(i, j) =
• sym3:

π∈S3 sgn(π)δi,π(1) δj,π(2) on each pair of slots (1 in V2 , 3 in V3 );

P

σ∈S3 (δiσ(1) ,1 − δiσ(1) ,2 )(δiσ(2) ,3 − δiσ(2) ,4 )(δiσ(3) ,5 − δiσ(3) ,6 ) (1 in V3 );

P

• hook21: the 2-dimensional traceless subspace {c0 h0 + c1 h1 + c2 h2 : c0 + c1 + c2 = 0} spanned
by h0 − h2 and h1 − h2 , where h0 (i1 , i2 , i3 ) = a(i2 , i3 )(δi1 ,4 − δi1 ,5 ) and cyclic shifts (projecting
out h0 + h1 + h2 ∈ Λ3 (RN ) = anti2 ⊕ anti3).
Numerically and algebraically, anti3 is completely redundant for all targets I ± Wm,n (m ∈ {6, 7}),
leaving 12 active isotypic blocks of n-independent sizes for all n ≥ 7:
Isotypic block
A0 (Sn -reduced)
A1 (Sn−1 -reduced)

triv

std

sym2

anti2

sym3

hook21

9×9
23 × 23

14 × 14
28 × 28

7×7
10 × 10

7×7
10 × 10

1×1
1×1

2×2
2×2

Under Sn × {id, ∗}, all noncommutative words of degree ≤ 7 partition into exactly 636 canonical
orbits for all n ≥ 7 (635 at n = 6, where the 7-distinct-index orbit vanishes). Using the (Sn ×{id, ∗})
1 P
∗
orbit-average basis BC := 2n!
g∈Sn (g(C) + g(C) ), every word w maps to 1 · Bcanon(w) with no
combinatorial normalization factors. Because each unnormalized integer Specht basis element
P
has at most 3 free summation indices (and multiplying by A0 = nI − ni=1 Ai introduces at
most 1 further free index), the coefficient of every canonical orbit in Avg(p∗a Amid pb ) is a Z-linear
combination of falling factorials (n − c)r with r ≤ 7, hence an exact integer polynomial in Z[n] of
degree ≤ 7 for all n ≥ 7. By Lagrange uniqueness, exact Newton interpolation over the 9 values
n = 7, . . . , 15 determines all 12,953 nonzero polynomial entries identically for every n ≥ 7 (further
cross-checked with 0 discrepancies against direct raw-word expansion at n = 16, and independently
re-checked from scratch at n = 7, 8 in Layer 2).

3.2

Exact Integer Facial Reduction and Dixon p-Adic Rational Certification
(7)

Two exact rational nullspaces govern strict interiority of Qn :
1. Structural nullvector on A1_anti2 (10 × 10 → 9 × 9): Independently of n and of the
target polynomial, the n-independent integer vector
vanti2 = (0, 1, −1, 0, 1, 0, 0, −1, 1, −1)⊤ ∈ Z10
lies in the exact kernel of the A1_anti2 Gram block. Restricting to an exact integer orthogonal
complement Uanti2 ∈ Z10×9 reduces the total symmetric variable count from 1,006 to 996.
2. Upper-bound boundary nullvector on A1_triv (23 × 23 → 22 × 22): For I − Wm,n
(UPPER), equality holds at A1 = · · · = An = I (A0 = 0), forcing GA1_triv vhi (n) = 0,
(n−1)!
where vhi (n)a = (n−1−k
∈ Z is the number of monomials in the a-th basis polynomial
a )!
(ka ∈ {0, 1, 2, 3} external indices). Restricting via an integer complement Uhi (n) ∈ Z23×22
yields 973 symmetric variables.
8


After this exact integer facial reduction, all 12 reduced Gram blocks are strictly positive definite
(λmin > 0) for every target (m, n, mode) in Theorems 1.1 and 1.2. Our synthesis pipeline proceeds
in four steps:
1. Modular Gaussian elimination mod p = 1,000,003 extracts a full-row-rank subset of r
independent orbit equations (r = 625 for LOWER, r = 624 for UPPER), pivot columns P , and
the exact modular inverse A−1 mod p.
2. On the equilibrated full-row-rank system (eliminating all KKT singularities from the 11–
12 dependent orbit rows), Clarabel computes a strictly interior floating-point solution
(λmin > 10−10 across all 12 blocks).
3. Free variables are rounded to rationals with common denominator D = 10k (k ∈ {7, 9, 11}),
and the pivot variables are solved exactly over Q in < 1 second via Dixon’s p-adic lifting [7]
and Wang’s rational reconstruction.
4. Every certificate is then verified directly in pure Q (without invoking Dixon or any floatingpoint arithmetic): all 636 orbit equations match with exact residual 0, and all 12 reduced
Gram blocks pass exact-Q LDL⊤ factorization with every diagonal pivot strictly positive.

4

Proof of Theorems 1.1 and 1.2 and Complete Degree Classification

Proof of Theorems 1.1 and 1.2. Lower refutations (Part (a)). By Theorem 1.4(a), any rational
P
λ = p/q ∈ [1, n] defines a valid PSD family A1 (λ), . . . , An (λ) ∈ Rn×n with ni=1 Ai (λ) = nIn and
⟨u, Wm,n (A(λ))u⟩ = (T (n, p/q)m )1,1 . Direct exact integer matrix powering of D(n, q)T (n, p/q)
(with D(n, q) = q(n − 1)(n − 2) > 0) yields the values in Table 2: for m = 6, λ = 2 at n = 6 gives
9
1982251
21 12 5
− 176
125 < −1 and λ = 4 at n = 7 gives − 1728000 < −1; for m = 7, λ = 2, 10 , 5 , 2 at n = 7, 8, 9, 10 all
1859375
yield values strictly below −1, down to − 1769472 < −1 at (7, 10). All eight refutations are verified
both by zero-axiom kernel reduction in Lean 4.36.0 and by direct n × n exact rational-similarity
P
matrix multiplication Bm−1 · · · B0 with ni=1 Bi = nIn in verify_zero_float.py.
Finite-range exact-Q certificates (Parts (b) and (c)). For m = 6, we synthesize and
verify all 21 exact-Q certificates covering (6, 7) UPPER and both LOWER and UPPER for every integer
n ∈ {8, 9, . . . , 17}. For m = 7, we synthesize and verify all 44 exact-Q certificates covering
(7, 9), (7, 10) UPPER and both LOWER and UPPER for every integer n ∈ {11, 12, . . . , 31}. Each of
the 65 certificates satisfies all 636 canonical orbit equations identically over Q (41,340 exact
zero-residual identities in total) and all 12 reduced Specht Gram blocks have strictly positive
exact-Q LDL⊤ pivots (780 blocks, 7,311 pivots). Thus −I ⪯ W6,n ⪯ I holds unconditionally for
8 ≤ n ≤ 17 (and W6,7 ⪯ I), and −I ⪯ W7,n ⪯ I holds unconditionally for 11 ≤ n ≤ 31 (and
W7,9 , W7,10 ⪯ I).
Infinite tails (n ≥ 18 for m = 6, n ≥ 32 for m = 7). By Zhong [6, Theorem 1.1],
−I ⪯ Wm,n (A) ⪯ I holds unconditionally whenever n ≥ 2⌈m/2⌉2 , which gives n ≥ 2 · 32 = 18 for
m = 6 and n ≥ 2 · 42 = 32 for m = 7. Combining the finite exact-Q certificates with Zhong’s
infinite tail proves n∗ (6) = 8 and n∗ (7) = 11 unconditionally.
Exact algebraic confirmation of Boolean-harmonic tail ceilings. For cross-comparison
π
π
with [8], the minimal polynomials of x6 = sin2 ( 12
) and x7 = sin2 ( 14
) are P6 (x) = 16x2 − 16x + 1
1
1
1
3
2
and P7 (x) = 64x − 80x + 24x − 1. Exact rational evaluation gives P6 ( 15
) = 225
> 0 and P6 ( 14
)=
3
π
1
293
1
1
2
− 49 < 0 (hence ⌈csc ( 12 )⌉ = 15), and P7 (0) = −1 < 0, P7 ( 21 ) = − 9261 < 0, P7 ( 20 ) = 125 > 0,
π
P7 ( 12 ) = −1 < 0, P7 (1) = 7 > 0 (isolating all three real roots and proving ⌈csc2 ( 14
)⌉ = 21 without
floats). Thus our exact-Q certificates overlap and independently confirm the Boolean-harmonic
region on n ∈ {15, 16, 17} (m = 6) and n ∈ {21, . . . , 31} (m = 7).

9


Table 1: Complete classification of the Recht–Ré conjecture across degrees 1 ≤ m ≤ 8 and m = 20.
π
For every resolved degree m ∈ {1, . . . , 7}, n∗ (m) matches max(m, ⌈ 12 csc2 ( 2m
)⌉) identically.
m

1
π
csc2 ( 2m
)
2

π
csc2 ( 2m
)

2⌈ m
⌉2
2

Exact n∗ (m)

Status

Method / Source

1
2
3
4
5
6
7

0.50
1.00
2.00
3.41
5.24
7.46
10.10

1.00
2.00
4.00
6.83
10.47
14.93
20.20

2
2
8
8
18
18
32

1
2
3
4
6
8
11

Complete
Complete
Complete
Complete
Complete
Complete
Complete

Trivial
Elementary (Ai ⪰ 0)
Israel–Krahmer–Ward [2]
Deg-5 NC-SOS [9]
Deg-5 NC-SOS [9]
Thm. 1.1: 21 deg-7 Q-certs + [6]
Thm. 1.2: 44 deg-7 Q-certs + [6]

8
20

13.14
81.22

26.27
162.43

32
200

∈ [14, 27]
≥ 82

Open (n ≥ 14)
Upper refuted at 20

Refuted n ≤ 13 (Thm. 1.4)
W20,20 ̸⪯ I (Thm. 1.4(c))

Table 2: Selected exact rational refutations certified by zero-axiom kernel reduction in Lean 4.36.0
and direct exact n × n matrix multiplication over Q (full 33–49 digit fractions for m ≥ 20 are
recorded in Theorem 1.4(c) and verification_report.json).

5

(m, n)

Side

λ∈Q

Exact (T (n, λ)m )1,1

Decimal

Significance

(5, 5)
(6, 6)
(6, 7)
(7, 7)
(7, 10)
(8, 13)

Lower
Lower
Lower
Lower
Lower
Lower

2
2
9/4
2
5/2
27/10

−19/16
−176/125
−1,982,251/1,728,000
−337/216
−1,859,375/1,769,472
−4.7216 × 1016 /4.5919 × 1016

−1.187500
−1.408000
−1.147136
−1.560185
−1.050808
−1.028259

Classic m = 5 refutation
Degree-6 diagonal
Sharp border for n∗ (6) = 8
Degree-7 diagonal
Sharp border for n∗ (7) = 11
Beats Zhong (n ≤ 10)

(20, 20) Upper
(21, 22) Upper
(22, 24) Upper

11/4
11/4
11/4

> 1038/1000 (exact Q)
> 1036/1000 (exact Q)
> 1038/1000 (exact Q)

+1.038028 First upper violation
+1.036512 Off-diagonal upper violation
+1.038925 Growing upper-violation band

Three-Layer Verification Architecture, Scope Disclosure, and
Open Problems

Verification architecture. Every computational and algebraic claim is independently audited
across three layers in the public MIT companion repository:
1. Layer 1 (Lean 4.36.0, pure Init):
The files RechtReHigherDegrees.lean
and AuditAxiomsHigher.lean (in lean/) compile with -DwarningAsError=true and
prove 21/21 theorems (14 with zero axioms, 7 using only [propext, Quot.sound];
0 Classical.choice, 0 sorryAx, 0 Lean.ofReduceBool). Specifically, Layer 1 kernelverifies all 11 rational refutations (including (6, 7), (7, 10), (8, 13), and the first upperbound violation (20, 20)), the symbolic integer identities for det T , Tr T , the critical point
λcrit = 3 − 2/n, and the Sn -frame sum, together with the two integer Archimedes inequalities
222 < 2 · 72 m (m ≥ 5) and 2 · 222 < 72 m (m ≥ 20).
2. Layer 2 (Pure-stdlib zero-float exact-Q verifier): The script verify_zero_float.py
(in verify/) uses only Python standard library modules (ast, fractions.Fraction, gzip,
hashlib) and passes a strict self-AST audit (0 float literals, 0 ast.Div operators, 0 thirdparty imports). It independently reconstructs 25,906 raw noncommutative word entries from
scratch at n = 7, 8, verifies all 65 compressed exact-Q certificates (41,340 orbit equations,
780 Gram blocks, 7,311 strictly positive exact-Q LDL⊤ pivots), verifies all 11 refutations by
direct n × n rational matrix multiplication, checks the minimal polynomials P6 , P7 ∈ Z[x] of
the Chebyshev tail ceilings, and records the deterministic master SHA-256 digest 62021b14
104d6e1103ff17a55c66f4e284f09ed42cec5edc90d93016e3d973ff.
3. Layer 3 (pytest & independent numerics): The test suite tests/test_c33.py (5/5
10


passed) validates the Layer 2 report SHA-256, checks floating-point word-wise matrix products
without averaging, verifies the threshold identities for 5 ≤ m ≤ 29, and checks the Lean
sources for absence of sorry, admit, and custom axiom declarations.
Honest scope disclosure. We state explicitly the verification boundary between proof components: (i) the word-wise 2 × 2 transfer-matrix recurrence and the continuous intermediate-value /
arccos argument of Theorem 1.4(b)–(c) are proved analytically in Section 2, while all underlying
rational/polynomial identities, integer Archimedes threshold inequalities (222 < 98m for m ≥ 5
and 2 · 222 < 49m for m ≥ 20), and all 11 concrete rational refutations (including (20, 20)) are
kernel-verified in Init-only Lean 4.36.0 (Layer 1 does not formalize real-analytic cos/arccos or
the intermediate-value theorem); (ii) the 65 finite-range degree-7 NC-SOS certificates for m = 6
(n ∈ {7, . . . , 17}) and m = 7 (n ∈ {9, . . . , 31}) are verified by exact-Q arithmetic in Layer 2 (stored
in the companion MIT repository rather than printed in full or re-checked inside the Lean 4 kernel,
due to the 41,340 orbit equations); (iii) the infinite tails n ≥ 18 (m = 6) and n ≥ 32 (m = 7)
invoke Zhong’s arXiv preprint [6, Theorem 1.1], and Corollary 1.5 cites the author’s prior working
paper [9] for m = 4, 5 (whereas Theorems 1.1, 1.2, and 1.4 do not depend on [8] or [9]). Finally, our
(7)
degree-7 relaxation Qn did not close the one-sided upper bound at (6, 6), (7, 7), or (7, 8) (yielding
numerical relaxation values +1.354, +1.806, +1.163); whether W6,6 ⪯ I, W7,7 ⪯ I, and W7,8 ⪯ I
hold via higher-degree NC-SOS (deg ≥ 9) remains open.
Open problems.

Our findings isolate four concrete frontier problems:

π
)⌉ hold for every
1. Universal half-Boolean conjecture: Does n∗ (m) = max m, ⌈ 12 csc2 ( 2m
m ≥ 1, and in particular is n∗ (8) = 14?


2. Breaking the π42 m2 asymptotic barrier: Since the Boolean-harmonic quadrature method
π
cannot beat csc2 ( 2m
) ∼ π42 m2 [8], while our degree-7 NC-SOS certificates cut 15 → 8 (m = 6)
and 21 → 11 (m = 7), can a uniform family of noncommutative sum-of-squares certificates
prove n∗ (m) ≤ ( π22 + o(1))m2 for all m?
+
3. Exact first degree m+
∗ of upper-bound failure: Theorem 1.4(c) proves m∗ ≤ 20 and
Theorems 1.1–1.2 show Wm,n ⪯ I holds for m ≤ 5 (n ≥ m), m = 6 (n ≥ 7), and m = 7
(n ≥ 9). Does Wm,m ⪯ I hold for all m ≤ 19, or does a non-equivariant PSD construction
violate Wm,m ⪯ I before m = 20?

4. Sharp asymmetric upper constant C∗+ : Does the one-sided upper bound Wm,n ⪯ I hold
whenever n ≥ ( 2π1 2 + o(1))m2 (a factor of 4 below the lower-bound threshold π22 m2 )?

References
[1] B. Recht and C. Ré, Toward a noncommutative arithmetic–geometric mean inequality: Conjectures, case-studies, and consequences, Proc. 25th Annual Conference on Learning Theory
(COLT), PMLR 23 (2012), 11.1–11.24.
[2] A. Israel, F. Krahmer, and R. Ward, An arithmetic–geometric mean inequality for products of
three matrices, Linear Algebra Appl. 488 (2016), 1–12.
[3] T. Zhang, A note on the non-commutative arithmetic–geometric mean inequality,
arXiv:1402.4567 (2014).
[4] Z. Lai and L.-H. Lim, Recht–Ré noncommutative arithmetic–geometric mean conjecture is
false, Proc. 37th International Conference on Machine Learning (ICML), PMLR 119 (2020),
5608–5617.

11


[5] C. De Sa, Random reshuffling is not always better, Advances in Neural Information Processing
Systems (NeurIPS) 33 (2020), 5957–5967.
[6] Y. Zhong, When the noncommutative AM–GM inequality holds, arXiv:2610.04874v2 (2026).
[7] J. D. Dixon, Exact solution of linear equations using p-adic expansions, Numer. Math. 40
(1982), 137–141.
[8] L. Eriksson, The sharp Boolean-harmonic threshold n ≥ csc2 (π/(2m)), Chebyshev measure
rigidity, and Neumann–Laplacian Poincaré bounds for the noncommutative AM–GM inequality,
AIRR.SCIENCE working paper ARR-2026-00KMYD0W1K9MWAVD (2026).
[9] L. Eriksson, Complete resolution of the degree-4 Recht–Ré noncommutative arithmetic–geometric
mean conjecture, exact phase transition n∗ (5) = 6, and globally sharp lower constants,
AIRR.SCIENCE working paper ARR-2026-5YG0TT1H3V9EP97Z (2026).

12
