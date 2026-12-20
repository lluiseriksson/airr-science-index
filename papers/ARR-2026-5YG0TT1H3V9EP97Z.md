# Complete Resolution of the Degree-4 Recht-Re Noncommutative Arithmetic-Geometric Mean Conjecture, Exact Phase Transition n_*(5) = 6, and Globally Sharp Lower Constants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/](https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/ARR-2026-5YG0TT1H3V9EP97Z-v1.pdf](https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/ARR-2026-5YG0TT1H3V9EP97Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5YG0TT1H3V9EP97Z` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Optimization and Control
- **Keywords:** Recht-Re conjecture, noncommutative AM-GM inequality, random reshuffling, noncommutative sum of squares, symmetry-reduced SDP, exact rational certificates, Sylvester minors, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265yg0tt1h3v9ep97z.v1](https://n2t.net/ark:/77985/a1arr20265yg0tt1h3v9ep97z.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of the Degree-4 Recht-Re Noncommutative Arithmetic-Geometric Mean Conjecture, Exact Phase Transition n_*(5) = 6, and Globally Sharp Lower Constants. AIRR.SCIENCE, ARR-2026-5YG0TT1H3V9EP97Z (v1). https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/

```bibtex
@article{arr_2026_5yg0tt1h3v9ep97z,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of the Degree-4 Recht-Re Noncommutative Arithmetic-Geometric Mean Conjecture, Exact Phase Transition n_*(5) = 6, and Globally Sharp Lower Constants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5YG0TT1H3V9EP97Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-5YG0TT1H3V9EP97Z/},
}
```

## Abstract

Given n positive semidefinite Hermitian matrices A_1,...,A_n satisfying sum A_i <= nI, the Recht-Re noncommutative arithmetic-geometric mean (NC AM-GM) conjecture asks whether the m-factor without-replacement average W_{m,n}(A) satisfies -I <= W_{m,n}(A) <= I. While Lai-Lim (ICML 2020) and De Sa (NeurIPS 2020) disproved the conjecture at (m,n) = (5,5) and Lai-Lim left the degree-4 conjecture for all n >= 4 (and the exact validity threshold n_*(5)) as explicit open problems, we settle both completely and unconditionally over Q(n): (1) For every n >= 4, -c_4^*(n) I <= W_{4,n}(A) <= I holds universally, where c_4^*(n) = n^3(3n-4)^3 / (108(n-1)^4(n-2)^2) decreases strictly from c_4^*(4) = 2048/2187 < 1 to 1/4, and both bounds are globally sharp for every n >= 4 (attained by an explicit rank-2 S_n-equivariant family whose exact 2x2 Krylov reduction gives f_{4,n}(s) = (1-s)^2(1-K_n s)); (2) For degree 5, W_{5,n}(A) <= I holds universally for all n >= 5, the lower bound fails at (5,5) via an explicit rational 5x5 rank-2 PSD family achieving -470844/390625 = -1.20536064 < -1, and -I <= W_{5,n}(A) holds strictly (c_5^-(n) < 1) for every n >= 6, establishing the exact phase transition n_*(5) = 6 and classifying all 1 <= m <= 5, n >= m: -I <= W_{m,n} <= I holds if and only if (m,n) != (5,5); (3) We identify the even-degree cancellation obstruction explaining why degree-4 proofs require the linear-weighted quadratic module Sigma_2(L), construct its exact S_n/S_{n-1} isotypic 8-block reduction (sizes (4,4,1,1,8,6,1,1), independent of n), apply exact facial reduction and unit-simplex asymptotic kernel pinning, and print all four explicit RREF-independent Q(n) Gram certificates in full in Appendix A. All 204 symbolic word-orbit identities, 97 Z[n] Sylvester leading principal minors, and 13 brute-force exact-Q 3x3 noncommuting matrix cross-checks pass an AST-audited zero-float Python suite (2/2 pytest), backed by a standalone Init-only Lean 4.36.0 formalization (0 sorryAx, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-5YG0TT1H3V9EP97Z v1 [Mathematics] 13 Dec 2026

Complete Resolution of the Degree-4 Recht–Ré
Noncommutative Arithmetic–Geometric Mean
Conjecture, Exact Phase Transition n∗(5) = 6, and
Globally Sharp Lower Constants
Lluís Eriksson
Eriksson Lab, Barcelona, Spain
lluis@airr.science

December 8, 2026

Abstract
Given n Hermitian
positive semidefinite matrices A1 , . . . , An ⪰ 0 of arbitrary finite dimenPn
sion satisfying i=1 Ai ⪯ nI, let
Wm,n (A1 , . . . , An ) :=

(n − m)!
n!

X

Ai1 Ai2 · · · Aim

1≤i1 ,...,im ≤n
pairwise distinct

be the m-factor without-replacement matrix average conjectured by Recht and Ré (COLT
2012) to satisfy −I ⪯ Wm,n ⪯ I for all 1 ≤ m ≤ n. While m ≤ 3 was proved for all n ≥ m
(Recht–Ré 2012; Israel–Krahmer–Ward 2016; Zhang 2018) and m ≥ 5 was disproved at n = m
(Lai–Lim, ICML 2020; De Sa, NeurIPS 2020), the degree-4 conjecture for all n ≥ 4 remained
explicitly open (Lai–Lim 2020, Section 6), as did the exact phase-transition threshold n∗ (5)
for degree m = 5.
We completely resolve both problems unconditionally via exact Sn -symmetry-reduced
noncommutative sum-of-squares certificates over the rational function field Q(n), requiring no
external preprint lemmas and no floating-point bounds:
1. Globally sharp degree-4
theorem (all n ≥ 4): For every integer n ≥ 4 and all
Pn
A1 , . . . , An ⪰ 0 with i=1 Ai ⪯ nI,
−

n3 (3n − 4)3
I ⪯ W4,n (A1 , . . . , An ) ⪯ I,
108 (n − 1)4 (n − 2)2

and both constants are globally sharp for every n ≥ 4. The lower constant c∗4 (n) :=
n3 (3n−4)3
2048
16384
∗
∗
108(n−1)4 (n−2)2 decreases strictly from c4 (4) = 2187 < 1 (λ2 (4, 4) =
729 ) through
166375
343
1
∗
∗
∗
c4 (5) = 248832 and c4 (6) = 625 to limn→∞ c4 (n) = 4 , and is attained at every n ≥ 4 by
an explicit rank-2 Sn -equivariant matrix family. In particular, the degree-4 Recht–Ré
conjecture holds for all n ≥ 4.
2. Complete classification of degree 5 and all m ≤ 5: For every n ≥ 5, the upper
inequality W5,n ⪯ I holds unconditionally (including at n = 5). The lower inequality −I ⪯
W5,n fails at n = 5 (with explicit rational counterexample λu (W5,5 ) = −470844/390625 =
−1.20536064 < −1) and holds strictly (c−
5 (n) < 1) for every n ≥ 6. Thus the exact
threshold is n∗ (5) = 6, and across all 1 ≤ m ≤ 5 and n ≥ m, the Recht–Ré inequality
holds if and only if (m, n) ̸= (5, 5).
3. Even-degree Positivstellensatz cancellation obstruction: By a short scalar test,
for every even m = 2d ≥ 2 and all n ≥ m, neither λI − W2d,n nor λI + W2d,n lies in the
degree-2d truncated quadratic module Σ(d,d−1,d−1) (L); degree-(2d + 1) localizing terms
with top-degree cancellation in Σd (L) are necessary.

1


4. Exact Krylov lower envelopes for m = 3, 4, 5: We derive closed-form 2×2 Krylov lower
−
bounds csym
m (n) ≤ cm (n) that numerically match the full Sn -symmetric Positivstellensatz
−12
SDP to 10
for m ∈ {3, 4, 5} (and are proved globally optimal for m = 4), giving
sym
sym
sym
exact values
c
3 (5) = 125/432 (λ2 (3, 5) = 625/36)√and asymptotic limits c3 (∞) =
√
sym
∗
(17 + 7 7)/216, c4 (∞) = 1/4, and c5 (∞) = (11 + 5 5)/64.
Every universal certificate is verified over Z[n] (all 204 noncommutative word-orbit identities
identically zero in Q(n), all facial kernels identically zero, all 97 Sylvester leading principal
minors proved strictly positive via nonnegative shifted coefficients in y = n − n0 ≥ 0), crosschecked on concrete noncommuting rational 3 × 3 matrices to exact 0/1 error, accompanied by
an AST-audited zero-float verifier and a standalone Init-only Lean 4.36.0 formalization, and
printed explicitly as RREF-independent Q(n) Gram matrices in Appendix A.

1

Introduction and Main Results

In their influential 2012 study of without-replacement stochastic gradient methods and randomized
Kaczmarz iterations, Recht and Ré [7] proposed a noncommutative arithmetic–geometric mean
(NC-AGM) inequality for positive semidefinite matrices. Given Hermitian positive semidefinite
P
(PSD) matrices A1 , . . . , An ∈ CN ×N of arbitrary dimension N ≥ 1 satisfying ni=1 Ai ⪯ nI, define
the normalized m-factor without-replacement average
Wm,n (A1 , . . . , An ) :=

1
(n)m

X

(n)m :=

Ai1 Ai2 · · · Aim ,

1≤i1 ,...,im ≤n
pairwise distinct

n!
.
(n − m)!

(1)

Because reversing each tuple (i1 , . . . , im ) 7→ (im , . . . , i1 ) sends Ai1 · · · Aim to (Ai1 · · · Aim )∗ , the
matrix Wm,n is always Hermitian. Recht and Ré [7] conjectured that ∥Wm,n ∥op ≤ 1 for every
1 ≤ m ≤ n, which for Hermitian Wm,n is equivalent to the two-sided Loewner inequality
−I ⪯ Wm,n (A1 , . . . , An ) ⪯ I.

(2)

The history of (2) splits sharply by product degree m:
• m = 1, 2: Trivial for m = 1; proved for m = 2 and all n ≥ 2 by Recht–Ré [7], and sharpened
on the lower side to − 14 I ⪯ W2,n ⪯ I by Lai–Lim [6].
• m = 3: Proved for (3, 3) by Recht–Ré [7] and Israel–Krahmer–Ward [5], and for all n ≥ 3 by
n
Zhang [8] and Lai–Lim [6] (who obtained the non-sharp lower bound − 4(n−2)
I ⪯ W3,n and
tabulated numerical SDP optima for n ≤ 5).
• m ≥ 5: Famously disproved at (m, n) = (5, 5) by Lai and Lim [6] via the noncommutative
Positivstellensatz of Helton [3] and Helton–McCullough–Putinar [4] (finding numerical SDP
optimum λ2 (5, 5) ≈ 144.6488 > 120 = 5!), and systematically refuted for n = m ≥ 5 by De
Sa [1].
• m = 4 (the unique remaining open degree): Lai and Lim [6, Section 6] explicitly asked
whether (2) holds for m = 4 and all n ≥ 4 (stating that their SDP checked (4, 4) and (4, 5) and
conjecturing validity for all n ≥ 4). Without symmetry reduction, their semidefinite programs
grew rapidly in n, permitting floating-point checks only for (4, 4) (λ2 ≈ 22.4746 < 24) and
(4, 5) (λ2 ≈ 80.2349 < 120). Recent Boolean-harmonic quadrature methods [9, 2] establish (2)
for quadratic pool sizes n ≥ csc2 (π/(2m)) ∼ π42 m2 , which still leaves (4, 4), (4, 5), (4, 6) open
at m = 4 and (5, 6), . . . , (5, 10) open at m = 5.

1.1

Statement of Main Theorems

Define the optimal one-sided constants
c+
m (n) :=

sup

(A1 ,...,An )∈Bn

c−
m (n) :=

λmax Wm,n (A) ,


2

sup

(A1 ,...,An )∈Bn

λmax −Wm,n (A) ,


where Bn := {(A1 , . . . , An ) : Ai = A∗i ⪰ 0, ni=1 Ai ⪯ nI} ranges over all finite matrix dimensions
N ≥ 1. Clearly c+
m (n) ≥ 1 by taking A1 = · · · = An = I.
P

Theorem 1.1 (Globally Sharp Degree-4 Recht–Ré Theorem). For every integer n ≥ 4 and every
(A1 , . . . , An ) ∈ Bn of arbitrary dimension N ≥ 1,
−c∗4 (n) I ⪯ W4,n (A1 , . . . , An ) ⪯ I,

c∗4 (n) :=

n3 (3n − 4)3
.
108 (n − 1)4 (n − 2)2

(3)

−
∗
Moreover, both inequalities are globally sharp for every n ≥ 4: c+
4 (n) = 1 and c4 (n) = c4 (n).
1
∗
The sequence c∗4 (n) decreases strictly from c∗4 (4) = 2048
2187 ≈ 0.936443 to limn→∞ c4 (n) = 4 , and
1
∗
satisfies 4 < c4 (n) < 1 for all n ≥ 4. In particular, the degree-4 Recht–Ré conjecture (2) holds
unconditionally for all n ≥ 4.

Theorem 1.2 (Complete Classification of Degree 5 and Exact Threshold n∗ (5) = 6). For every
integer n ≥ 5 and every (A1 , . . . , An ) ∈ Bn of arbitrary dimension N ≥ 1:
(a) (Universal upper bound, including n = 5): W5,n (A1 , . . . , An ) ⪯ I, so c+
5 (n) = 1 for all n ≥ 5.
(b) (Sharp failure at n = 5): There exists an explicit rational 5-tuple (A1 , . . . , A5 ) ∈ B5 of 5 × 5
P
real symmetric PSD matrices with 5i=1 Ai = 5I and unit eigenvector u = √15 (1, 1, 1, 1, 1)⊤
such that
λmin W5,5 (A1 , . . . , A5 ) ≤ u, W5,5 (A1 , . . . , A5 ) u = −


470844
= −1.20536064 < −1.
390625

(c) (Unconditional validity for all n ≥ 6): For every integer n ≥ 6, −I ⪯ W5,n (A1 , . . . , An ), so
c−
5 (n) < 1 for all n ≥ 6.
Hence the exact degree-5 validity threshold is n∗ (5) = 6.
Combining Theorems 1.1 and 1.2 with the classical m ≤ 3 theorems [7, 8] yields a complete
classification of the Recht–Ré conjecture through degree 5:
Corollary 1.3 (Complete Classification for m ≤ 5). Among all pairs (m, n) with 1 ≤ m ≤ 5
and n ≥ m, the Recht–Ré noncommutative AM–GM inequality −I ⪯ Wm,n ⪯ I holds for all
(A1 , . . . , An ) ∈ Bn if and only if (m, n) ̸= (5, 5).
To place our degree-5 localizing representation in context, let L = {1, X1 , . . . , Xn , S} with
P
S := n − ni=1 Xi , and let
Σ(d0 ,d1 ,d2 ) (L) :=

nX
j

p∗j pj +

n X
X

∗
qk,j
Xk qk,j +

k=1 j

X

rj∗ Srj

j

: deg pj ≤ d0 , deg qk,j ≤ d1 , deg rj ≤ d2

o

in the free real ∗-algebra R⟨X1 , . . . , Xn ⟩, writing Σd (L) := Σ(d,d,d) (L).
Proposition 1.4 (Even-Degree Positivstellensatz Cancellation Obstruction). For every even
degree m = 2d ≥ 2, every integer n ≥ m, and every scalar λ ∈ R, neither λ − W2d,n nor λ + W2d,n
belongs to Σ(d,d−1,d−1) (L). Thus any noncommutative sum-of-squares certificate for even m = 2d
necessarily employs degree-d multipliers on the linear constraints Xk or S, producing degree-(2d+1)
terms that cancel identically.
Finally, we analyze the explicit rank-2 Sn -equivariant matrix family inspired by De Sa [1] via
an exact 2 × 2 Krylov reduction:

3


Theorem 1.5 (Exact Krylov Lower Envelopes for m = 3, 4, 5). For every n ≥ m ≥ 3, the
sym
Sn -equivariant PSD family of Section 2 yields the unconditional lower bounds c−
m (n) ≥ cm (n),
where:
∗
3
3
4
2
(a) For m = 4: csym
4 (n) = c4 (n) = n (3n − 4) / 108(n − 1) (n − 2) , which equals the global
−
optimum c4 (n) for every n ≥ 4 by Theorem 1.1, with exact values λ∗2 (4, 4) = 16384/729,
λ∗2 (4, 5) = 831875/10368, λ∗2 (4, 6) = 24696/125, and limn→∞ c∗4 (n) = 1/4.


2
3
2
(b) For m = 5: csym
5 (n) = − mins∈[0,1] (1 − s) 1 − (2Rn − Rn )s − Rn s(1 − s) with Rn =
sym
sym
2(n − 1)/(n − 2), yielding c5 (5)
√ ≈ 1.20540628 > 1, c5 (6) ≈ 0.93498438 < 1, and exact
limit limn→∞ csym
(n)
=
(11
+
5
5)/64 ≈ 0.34656781.
5


n−2(n−1)s
2
(c) For m = 3: csym
, yielding exact value csym
3 (n) = − minc,s∈[0,1] c c − 2cs − s
3 (5) =
n−2
sym
sym
125/432
(i.e. (5)3 c3 (5) = 625/36 ≈ 17.361111) and exact limit limn→∞ c3 (n) = (17 +
√
7 7)/216 ≈ 0.16444564.


Figure 1 displays the exact sharp lower constants csym
m (n) for m = 3, 4, 5 alongside the complete
classification grid for m ≤ 5.
(b) Complete Classification for m ≤ 5

(a) Sharp c4* (n) & Krylov Bounds (m = 3, 5)
(5, 5): 1.2054 > 1

1.0

(5, 6): 0.9350 < 1

0.8

(4, 4): 2048/2187

0.6
0.4

(11 + 5√ 5)/64

1/4

0.2

(17 + 7√ 7)/216

2.5

5.0

7.5

10.0

12.5

Number of matrices n

15.0

17.5

20.0

5

Product degree m

Lower constant (c4* , c3sym, c5sym)

1.2

Recht-Re threshold c = 1
m = 5: c5sym(n) (fails only at n = 5)
− 4)3
m = 4: exact c4* (n) = 108(nn3(3n
− 1)4(n − 2)2
sym
m = 3: c3 (n)

4

3
Previously known TRUE
Newly proved TRUE (this paper)
Unique failure (5, 5) for m ≤ 5
Boolean-harmonic n = csc2 (π/2m)

2
2

3

4

5

6

7

8

9

Number of matrices n

10

11

12

Figure 1: (a) Exact sharp lower constants c∗m (n) for m = 3, 4, 5 and their closed-form n → ∞
∗
asymptotes. For m = 4, c∗4 (n) ≤ 2048
2187 < 1 for all n ≥ 4; for m = 5, c5 (n) crosses 1 uniquely at
n = 5 before dropping to 0.9350 < 1 at n = 6. (b) Complete (m, n) classification of the Recht–Ré
conjecture for m ≤ 5, showing the newly resolved pairs (4, 4), (4, 5), (4, 6) and (5, 6), . . . , (5, 10)
below the Boolean-harmonic barrier n = csc2 (π/(2m)).

1.2

Method Overview

Our proofs of Theorems 1.1 and 1.2 rest on four ideas that reinforce one another cleanly:
1. Exact n-independent Sn /Sn−1 isotypic block-diagonalization: Because Σ2 (L) is a
P
convex Sn -invariant cone and I = n1 (S + k Xk ), any Sn -invariant polynomial of degree ≤ 5
admits an exact representation using only 8 PSD blocks of sizes (4, 4, 1, 1, 8, 6, 1, 1)—completely
independent of n! Its 51 symmetric word-orbit equations over Q(n) eliminate by exact RREF
into a 30-parameter affine subspace of Q(n)81 .
2. Exact algebraic facial reduction over Q(n): On sharp boundaries (W4,n ⪯ I, W5,n ⪯ I,
and −c∗4 (n)I ⪯ W4,n ), Slater’s condition fails on the full cone, obstructing rational rounding. By computing the exact rational kernel vectors at Ai = I (for upper bounds) and
at the extremal rank-2 tuple A∗i (n) plus the n-independent antisymmetric degree-5 vector
[0, −1, 1, 0, −1, 1] (for 4L_sharp), we eliminate these kernels symbolically over Q(n) and prove
exact rank-1 and rank-2 facial reduction lemmas reducing PSD-ness to strictly full-rank
principal submatrices.
4


3. Unit-simplex scaling and O(1) asymptotic kernel pinning: Rescaling to the nP
(b)
independent unit simplex Yi = Xi /n ( Yi ⪯ I) reveals the exact leading scaling Ga,b (n) ∼
n−(da +db +1) . For 4L_sharp, pinning three exact integer n → ∞ kernel vectors ([2, 0, 1, −1],
[0, 1, 0, 1] on S_triv and [−2, 2, −3, 1, 1, 3, −2] on X_triv[1:8]) removes all O(1) rounding
drift and guarantees a uniform Ω(1/n) spectral margin across [4, ∞).
4. Exact Z[n] Sylvester minor certification: Rounding the reduced low-degree polynomials
in u = 1/n (or 1/(n − 2)) to tiny denominators (den ∈ {4, 8}) yields four explicit rational
certificates (4L_sharp, 4U, 5L, 5U) whose 204 word-orbit identities vanish identically in
Q(n) and whose 97 integer-polynomial leading principal minors have strictly positive shifted
coefficients in y = n − n0 ≥ 0—an elementary proof requiring no real-root isolation or
floating-point arithmetic.

2

Exact Sn -Equivariant Krylov Reduction and Extremal Bounds

We first prove Theorem 1.5 and the lower-bound half of Theorem 1.1 and Theorem 1.2(b) by an
elementary, self-contained 2 × 2 matrix reduction.
Proposition 2.1 (Sn -Equivariant Rank-2 PSD Family). Let n ≥ 3 and d := n − 1. Let e1 , . . . , en
be the standard orthonormal basis of Rn , set u := n−1/2 (1, . . . , 1)⊤ , and define unit vectors
zi :=

r

n
(I − uu⊤ )ei
d

(i = 1, . . . , n),

so that ∥u∥ = ∥zi ∥ = 1, u ⊥ zi , ni=1 zi = 0, zi⊤ zj = − d1 for i ̸= j, and
√
For real parameters a, c, e ≥ 0 and b := ce, define
P

n
⊤
⊤
i=1 zi zi = d (I − uu ).

Pn

Ai := a (I − uu⊤ − zi zi⊤ ) + (c1/2 u + e1/2 zi )(c1/2 u + e1/2 zi )⊤

(i = 1, . . . , n).

(4)

Then each Ai is real symmetric PSD, and ni=1 Ai ⪯ nI if and only if c ≤ 1 and (n−2)a+e ≤ n−1.
P
In particular, taking s ∈ [0, 1], e = ds, and a = d(1−s)
yields ni=1 Ai = nc uu⊤ + n(I − uu⊤ ) ⪯ nI
d−1
P
(with exact equality ni=1 Ai = nI whenever c = 1).
P

Proof. Since u ⊥ zi are unit vectors, I − uu⊤ − zi zi⊤ is the orthogonal projector onto span{u, zi }⊥ ,
hence PSD, and (c1/2 u + e1/2 zi )(c1/2 u + e1/2 zi )⊤ ⪰ 0. Thus Ai ⪰ 0 for all a, c, e ≥ 0. Summing
P
P
over i = 1, . . . , n and using ni=1 zi = 0 and ni=1 zi zi⊤ = nd (I − uu⊤ ),
n (n − 2)a + e
na ne 
Ai = nc uu + na −
+
(I − uu⊤ ) = nc uu⊤ +
(I − uu⊤ ).
d
d
n
−
1
i=1

n
X

⊤


This is ⪯ nI if and only if c ≤ 1 and (n − 2)a + e ≤ n − 1. Substituting e = (n − 1)s and
a = (n−1)(1−s)
gives (n − 2)a + e = n − 1 identically.
n−2
Lemma 2.2 (Exact 2×2 Krylov Similarity for the u-Eigenvalue). For the matrices (4) with e = ds
and a = d(1−s)
d−1 (s ∈ [0, 1], c ∈ [0, 1]), the unit vector u is an eigenvector of Wm,n (A1 , . . . , An ) for
every 1 ≤ m ≤ n, with exact eigenvalue
λu (m, n; c, s) = (M )1,1 ,
m

M :=

√ !
c
− cs
√
,
cs
t

t :=

n − 2(n − 1)s
.
n−2

(5)

Proof. Since Wm,n commutes with the permutation action of Sn on Rn and Ru is the unique trivial
Sn -isotypic line, u is an eigenvector of Wm,n . Fix any tuple (i1 , . . . , ir ) of r < n distinct indices

5


and any vector v = U u + rp=1 γp zip with sum T := rp=1 γp . For any fresh index j ∈
/ {i1 , . . . , ir },
1
⊤
⊤
⊤
⊤
we have zj v = − d T . Expanding (4) as Aj = aI + (c − a)uu + b(uzj + zj u ) + (e − a)zj zj⊤ gives
P

P


Aj v =

r

X
e−a 
b 
cU − T u + a
γp zip + bU −
T zj .
d
d
p=1

Hence the scalar pair (U, T )⊤ updates by the exact j-independent 2 × 2 linear recurrence
U′
T′

!

!

f U ,
= M
T

!

f :=
M

c
−b/d
.
b (an − e)/d

Starting from u = (U0 , T0 )⊤ = (1, 0)⊤ , after m distinct factors Ai1 · · · Aim u has u-component
fm )1,1 for every distinct tuple (i1 , . . . , im ), so averaging over all (n)m distinct tuples yields
(M
√
fm )1,1 . Finally, conjugating M
f by diag(1, d) replaces (−b/d, b) by (−√cs, √cs) since
λu =√(M
b = cds, while
an − e
n(1 − s)
n − 2(n − 1)s
=
−s =
= t.
d
n−2
n−2
Since diagonal conjugation preserves the (1, 1) entry of M m , equation (5) follows.
Proof of Theorem 1.5 and Theorem 1.2(b). Direct multiplication of M =
M

2


√ 
c − cs
√
gives
cs
t

!
√
c2 − cs
− cs(c + t)
√
.
cs(c + t)
t2 − cs

=

Case m = 4 (setting c = 1): Note that 1 + t = 1 + n−2(n−1)s
= 2(n−1)
n−2
n−2 (1 − s) = Rn (1 − s), where
4(n−1)
2
4
2 2
2
2
Rn := 2(n−1)
n−2 and Kn := Rn = (n−2)2 . Computing (M )1,1 = (M )1,1 + (M )1,2 (M )2,1 gives
2

f4,n (s) := λu (4, n; 1, s) = (1 − s)2 − s(1 + t)2 = (1 − s)2 (1 − Kn s).

(6)

We have the exact polynomial SOS identity (verified in Lean 4, degree4_extremal_sos_identity):
27Kn2 (1 − s)2 (1 − Kn s) + 4(Kn − 1)3 = (3Kn s − Kn − 2)2 (4Kn − 1 − 3Kn s).

(7)

n −1)
For s ∈ [0, 1] and Kn > 4 > 1, the factor 4Kn − 1 − 3Kn s ≥ Kn − 1 > 0, so f4,n (s) ≥ − 4(K
2
27Kn
with exact equality at the unique interior minimizer

s∗ (n) =

3n2 − 8n + 6
Kn + 2
=
∈ (0, 1).
3Kn
6(n − 1)2

−(n−2)
n −1)
Since Kn − 1 = 4(n−1)
= n(3n−4)
, substituting into 4(K
yields
(n−2)2
(n−2)2
27K 2
2

2

3

n

c∗4 (n) =

4(Kn − 1)3
n3 (3n − 4)3
=
.
2
27Kn
108 (n − 1)4 (n − 2)2

Setting n = 4 + y (y ≥ 0) gives the exact positive-coefficient polynomial identities
108(n − 1)4 (n − 2)2 − n3 (3n − 4)3 = 2224 + 20208y + 31116y 2 + 20656y 3
+ 6984y 4 + 1188y 5 + 81y 6 > 0,
4n3 (3n − 4)3 − 108(n − 1)4 (n − 2)2 = 96080 + 164112y + 111732y 2 + 37904y 3
+ 6408y 4 + 432y 5 > 0,

6

3

(8)


proving 1/4 < c∗4 (n) < 1 for every n ≥ 4 (and limn→∞ c∗4 (n) = 27/108 = 1/4). Moreover,
logarithmic differentiation gives the exact identity
3
9
4
2
4(3n2 − 8n + 6)
d
ln c∗4 (n) =
+
−
−
= −
< 0
dn
n 3n − 4 n − 1 n − 2
n(3n − 4)(n − 1)(n − 2)
for every real n > 2, since 3(3n2 − 8n + 6) = (3n − 4)2 + 2 > 0 (verified in Lean 4 as c4_log_deriv
_numerator and c4_log_deriv_quad_strictly_pos). Hence c∗4 (n) decreases strictly on [4, ∞).
Evaluating at n = 4, 5, 6 yields c∗4 (4) = 2048/2187 (λ∗2 = 16384/729), c∗4 (5) = 166375/248832
(λ∗2 = 831875/10368), and c∗4 (6) = 343/625 (λ∗2 = 24696/125).
Case m = 5 (setting c = 1): Computing (M 5 )1,1 = (M 2 )1,1 (M 3 )1,1 + (M 2 )1,2 (M 3 )2,1 with
1 + t = Rn (1 − s) and t = Rn (1 − s) − 1 gives
f5,n (s) := λu (5, n; 1, s) = (1 − s)2 1 − (2Rn − Rn2 )s − Rn3 s(1 − s) .


(9)

1
At n = 5, R5 = 83 yields f5,5 (s) = 27
(1 − s)2 (16s − 1)(32s − 27). Evaluating at the rational point
s = 7/25 (i.e. a = 24/25 > 0, e = 28/25 > 0, 3a + e = 4 = n − 1) gives

182 · (112 − 25) · (224 − 675)
470844
= −
= −1.20536064 < −1,
4
25
27 · 25
390625
proving Theorem 1.2(b) (similarly, s = 23/80 with a = 19/20, e = 23/20 gives f5,5 (23/80) =
−96387/80000 = −1.2048375 < −1; the exact minimum of f5,5 occurs at the smaller root of
1024s2 − 1208s + 259 = 0, giving −1.20540628). At n = 6, R6 = 52 gives f5,6 (s) = 18 (1 −
s)2 (125s2 − 115s + 8), whose minimum on [0, 1] is −0.93498438 > −1. As n → ∞, Rn → 2 and
√
f5,n (s) → (1 − s)2 (1 − 8s + 8s2 ), whose derivative 2(s − 1)(16s2 − 20s + 5) vanishes at s∗ = 5−8 5 ,
7

f5,5

=

√

5
≈ −0.34656781.
giving − 11+5
64
Case m = 3: Direct multiplication gives f3,n (c, s) := (M 3 )1,1 = c(c2 − 2cs − st). At n = 5,
taking s = 58 makes t = 0, and minimizing c2 (c − 54 ) yields c = 56 and f3,5 ( 56 , 58 ) = − 125
432 , so
625
2c+1
(5)3 · 125
=
≈
17.361111.
As
n
→
∞,
t
→
1
−
2s;
setting
∂
f
=
0
gives
s
=
s 3,∞
432
36
4 , and
√

√

7
12c −8c−1
= 0 gives c∗ = 2+6 7 and −f3,∞ (c∗ , s∗ ) = 17+7
≈ 0.16444564.
∂c f3,∞ (c, 2c+1
4 )=
8
216
2

Figure 2 plots f4,n (s) and f5,n (s) on [0, 1], illustrating why degree 4 stays strictly above −1
for all n ≥ 4 whereas degree 5 dips below −1 exclusively at n = 5.
(a) Degree-4 Krylov Curve f4, n(s) ≥ − c4* (n) > −1

1.0

−0.9364)
n = 5 (min −0.6686)
n = 6 (min −0.5488)
n → ∞ (min −1/4)
Recht-Re bound −1
n = 4 (min

0.75
0.50
0.25
0.00

−0.25
−0.50
−0.75
−1.00
0.0

(b) Degree-5 Krylov Curve: Unique Violation at n = 5
−1.2054)
−0.9350)
n = 7 (min −0.7914)
n → ∞ (min −0.3466)
Recht-Re bound −1
n = 5 (min
n = 6 (min

Eigenvalue (M 5)1, 1 = f5, n(s)

Eigenvalue (M 4)1, 1 = (1 − s)2(1 − Kns)

1.00

0.5
0.0

−0.5
−1.0

Exact (5, 5) counterexample
s = 7/25, λ =

0.2

0.4

0.6

0.8

Extremal parameter s = e/(n − 1) ∈ [0, 1]

1.0

0.0

0.2

0.4

−470844/390625

0.6

0.8

Extremal parameter s = e/(n − 1) ∈ [0, 1]

1.0

Figure 2: Exact 2 × 2 Krylov eigenvalue curves on s ∈ [0, 1] for the Sn -equivariant rank-2 PSD
family (4). (a) Degree 4: f4,n (s) = (1 − s)2 (1 − Kn s) ≥ −c∗4 (n) > −1 for every n ≥ 4. (b)
Degree 5: f5,n (s) crosses −1 uniquely at n = 5 (marked rational counterexample s = 7/25,
λ = −470844/390625), staying strictly above −1 for all n ≥ 6.
Table 1 summarizes the exact values of c∗4 (n) and csym
m (n) alongside the full Sn -symmetric
Positivstellensatz SDP optima of Section 3, confirming agreement to 10−12 across every tested
(m, n) for m ∈ {3, 4, 5} and reproducing all printed entries of Lai–Lim [6, Table 1].
7


Table 1: Exact values of the sharp lower constant c∗4 (n) (proved globally sharp for all n ≥ 4 in
Theorem 1.1), together with the Krylov lower bounds csym
m (n) and numerical Σ2 (L) SDP optima
for m = 3, 5. Every entry matches the Sn -symmetric SDP to < 10−11 (for n ≤ 11) and matches
Lai–Lim [6, Table 1] to all four printed decimal places.
n

c∗4 (n)

csym
(n)
3

λ∗2 (4, n)

csym
(n)
5

λSDP
(3, n)
2

λSDP
(5, n)
2

4
2048/2187 (0.9364)
16384/729 (22.4746)
0.355696
8.5367
—
—
5 166375/248832 (0.6686)
831875/10368 (80.2349)
125/432 (0.2894)
17.3611
1.205406
144.6488
6
343/625 (0.5488)
24696/125 (197.5680)
0.257120
30.8544
0.934984
673.1888
0.237705
49.9181
0.791380
1994.2776
7 1685159/3499200 (0.4816) 11796113/29160 (404.5306)
8 256000/583443 (0.4388)
20480000/27783 (737.1414)
0.225542
75.7821
0.703114
4724.9258
10 274625/708588 (0.3876) 38447500/19683 (1953.3354)
0.210006
151.2040
0.600947
18172.6322
√
√
∞
1/4 (0.2500)
∼ 41 n4
(17 + 7 7)/216 ∼ 0.1644n3 (11 + 5 5)/64 ∼ 0.3466n5

3

The Even-Degree Barrier and Sn /Sn−1 Decomposition of Σ2 (L)

3.1

Proof of Proposition 1.4 (The Even-Degree Cancellation Obstruction)

Proof of Proposition 1.4. Suppose for contradiction that for some even m = 2d ≥ 2, n ≥ m,
ϵ ∈ {+1, −1}, and λ ∈ R, the polynomial F := λ + ϵW2d,n lies in Σ(d,d−1,d−1) (L):
λ + ϵW2d,n (X) =

X

pj (X)∗ pj (X) +

j

n X
X

qk,j (X)∗ Xk qk,j (X) +

k=1 j

X

rj (X)∗ Srj (X),

j

∗ X q
∗
with deg pj ≤ d and deg qk,j , deg rj ≤ d − 1. Every term qk,j
k k,j and rj Srj has total degree at
most 2(d − 1) + 1 = 2d − 1 < 2d. Equating homogeneous components of degree 2d yields

ϵW2d,n (X) =

X

pj,d (X)∗ pj,d (X),

j

where pj,d denotes the homogeneous degree-d part of pj . Evaluating this polynomial identity
on arbitrary commuting real scalars x = (x1 , . . . , xn ) ∈ Rn (not restricted to xi ≥ 0) forces
P
ϵW2d,n (x) = j pj,d (x)2 ≥ 0 for all x ∈ Rn . However:
• at x+ = (1, . . . , 1, 0, . . . , 0), we have (n)2d W2d,n (x+ ) = +(2d)! > 0;
| {z }

2d
−
• at x = (1, . . . , 1, −1, 0, . . . , 0), we have (n)2d W2d,n (x− ) = −(2d)! < 0.

| {z }
2d−1

Since both signs occur, ϵW2d,n (x) ≥ 0 fails on Rn for both ϵ = +1 and ϵ = −1, a contradiction.

3.2

Exact 8-Block Sn /Sn−1 Isotypic Decomposition of Σ2 (L)

Theorem 1.4 dictates that any noncommutative SOS proof for m = 4 (and automatically for
P
m = 5, since 2 · 2 + 1 = 5) must work inside Σ2 (L). Note first that because I = n1 (S + nk=1 Xk )
P
P
with S = n − ni=1 Xi , every unweighted square p∗ p = n1 p∗ Sp + n1 nk=1 p∗ Xk p is absorbed without
loss of generality into the S- and Xk -weighted cones:
Σ2 (L) =


X


j

rj∗ Srj +

n X
X




∗
qk,j
Xk qk,j : deg rj ≤ 2, deg qk,j ≤ 2 .

(10)



k=1 j

Let V := R⟨X1 , . . . , Xn ⟩≤2 be the vector space of noncommutative words of length ≤ 2, of
dimension dim V = 1 + n + n2 . By convexity of Σ2 (L) and Reynolds averaging over Sn , any
Sn -invariant polynomial F ∈ Σ2 (L) admits a representation whose S-Gram matrix is Sn -invariant
and whose Xk -Gram matrix is invariant under the stabilizer Sn−1 ∼
= StabSn (k).
1
1
We write Mij := 2 (Xi Xj + Xj Xi ) and Nij := 2 (Xi Xj − Xj Xi ) for i =
̸ j, and decompose V
orthogonally into explicit rational isotypic bases:
8


1. Decomposition of V under Sn (4 blocks for the S-cone, n ≥ 4).
• S_triv ([n], mult. 4, dim 1): e := 1,

P

i Xi ,

2 P
i Xi ,
i̸=j Xi Xj .


P

• S_std ([n − 1, 1], mult. 4, dim n − 1): For each i ∈ [n],
ui := Xi − n1


P

2 1
a Xa , Xi − n

1
j̸=i Xi Xj − n

2
a Xa ,

P

P

P

a̸=b Xa Xb ,

• S_sym2 ([n − 2, 2], mult. 1, dim n(n−3)
): For i ̸= j, with Ri :=
2
sij := Mij −

1
j̸=i Xj Xi − n

P


P

a̸=b Xa Xb .

r̸=i Mir and T :=

P

a̸=b Mab ,

P

1
1
(Ri + Rj ) +
T.
n−2
(n − 1)(n − 2)

• S_alt2 ([n − 2, 1, 1], mult. 1, dim (n−1)(n−2)
): For i ̸= j, with Ci :=
2
aij := Nij −

r̸=i Nir ,

P

1
(Ci − Cj ).
n

Dimension check: 4 · 1 + 4(n − 1) + n(n−3)
+ (n−1)(n−2)
= 1 + n + n2 = dim V .
2
2
2. Decomposition of V under Sn−1 = StabSn (k) (4 blocks for the Xk -cone, m := n−1 ≥ 3).
• X_triv ([m], mult. 8, dim 1):


wk :=

1, Xk ,

P
P
2 P
2 P
i̸=j Xi Xj
i̸=k Xi , Xk ,
i̸=k Xk Xi ,
i̸=k Xi Xk ,
i̸=k Xi ,
i,j̸=k

P


.

• X_std ([m − 1, 1], mult. 6, dim m − 1): For each i ̸= k, centering each component over a =
̸ k
1
(subtracting m times the sum over a ̸= k),
vk,i := centi̸=k Xi , Xk Xi , Xi Xk , Xi2 ,


P

j̸=k,i Xi Xj ,

P

j̸=k,i Xj Xi


.

): For i =
̸ j in [n] \ {k}, with Rk;i :=
• X_sym2 ([m − 2, 2], mult. 1, dim m(m−3)
2
P
and Tk := a̸=b; a,b̸=k Mab ,
sk;ij := Mij −

P

r̸=k,i Mir

1
1
(Rk;i + Rk;j ) +
Tk .
m−2
(m − 1)(m − 2)

• X_alt2 ([m−2, 1, 1], mult. 1, dim (m−1)(m−2)
): For i ̸= j in [n]\{k}, with Ck;i :=
2
ak;ij := Nij −

r̸=k,i Nir ,

P

1
(Ck;i − Ck;j ).
m

Dimension check: 8·1+6(m−1)+ m(m−3)
+ (m−1)(m−2)
= 1+(m+1)+(m+1)2 = 1+n+n2 = dim V .
2
2
Given any tuple of real symmetric matrices
G = (GS,triv , GS,std , gS,sym2 , gS,alt2 , GX,triv , GX,std , gX,sym2 , gX,alt2 )
of sizes (4, 4, 1, 1, 8, 6, 1, 1) (total 81 scalar parameters), define the associated Sn -invariant noncommutative polynomial
Φn (G; X) := e∗ GS,triv Se +

n
X

u∗i GS,std Sui + gS,sym2

+
+

wk∗ GX,triv Xk wk +

k=1
n 
X

gX,sym2

k=1

where b∗ GM b :=

s∗ij Ssij + gS,alt2

i̸=j

i=1
n 
X

X

X

∗
vk,i
GX,std Xk vk,i

X

a∗ij Saij

i̸=j


i̸=k

X

s∗k;ij Xk sk;ij + gX,alt2

i̸=j
i,j̸=k

X
i̸=j
i,j̸=k

∗
a,b′ Ga,b′ ba M bb′ .

P

9


a∗k;ij Xk ak;ij ,

(11)


Lemma 3.1 (Elementary Soundness and n = 4 Boundary Validity). Let n ≥ 4. If every matrix in
G is real symmetric PSD, then Φn (G; A1 , . . . , An ) ⪰ 0 for every (A1 , . . . , An ) ∈ Bn of arbitrary finite
dimension N ≥ 1. Moreover, all denominators in the basis definitions (n, n−1, n−2, m−2 = n−3)
are strictly positive for n ≥ 4, and at n = 4 (m = 3) the polynomial sk;ij vanishes identically while
the 5-distinct orbit O(0,1,2,3,4) is empty, so any polynomial identity Φn (G(n); X) = λ(n)I +ϵW4,n (X)
over Q(n) specializes validly to n = 4.
Proof. If G ∈ Rr×r is symmetric PSD, write G = rℓ=1 µℓ ξℓ ξℓ⊤ with µℓ ≥ 0. For any Hermitian
PSD matrix M ∈ CN ×N (M = S or M = Ak ) and any tuple of N × N matrices B1 , . . . , Br , let
P
Pℓ := ra=1 (ξℓ )a Ba . Then
P

r
X

Ga,b Ba∗ M Bb

a,b=1

=

r
X

µℓ Pℓ∗ M Pℓ

=

ℓ=1

r
X

µℓ (M 1/2 Pℓ )∗ (M 1/2 Pℓ ) ⪰ 0.

ℓ=1

Summing over all 8 blocks yields Φn (G; A) ⪰ 0. For the n = 4 specialization: every denominator in
ui , sij , aij , vk,i , sk;ij , ak;ij is a product of factors from {n, n − 1, n − 2, n − 3}, all positive at n = 4.
When expanding Φn (G; X) into the 76 canonical word-orbit sums Op of length ≤ 5 (indexed by
P
set partitions, 5r=0 Br = 1 + 1 + 2 + 5 + 15 + 52 = 76, or 51 symmetric pairs {p, prev }), each
combinatorial multiplicity is a falling factorial (n − sw )s−sw (where s is the total number of distinct
summed indices and sw is the number of distinct indices appearing in the word). For n = 4,
any term with s = 5 has (4 − sw )5−sw = 0, matching the empty sum over 5 distinct indices in
{1, 2, 3, 4}, and for m = 3 the space [m − 2, 2] has dimension m(m−3)
= 0, so sk;ij ≡ 0.
2
Notice that Lemma 3.1 makes our proofs of Theorems 1.1 and 1.2 completely self-contained:
we never invoke the Helton–McCullough–Putinar Positivstellensatz to deduce positivity, only
elementary Hermitian factorization P ∗ M P ⪰ 0.

4

Exact Facial Reduction, Asymptotic Pinning, and Z[n] Proofs

4.1

Exact Q(n) Elimination of the 51 Word-Orbit Equations

Expanding (11) into the 51 symmetric word-orbit pairs {p, prev } of length ≤ 5 produces a 51 × 81
linear system M8 (n) x = b(n) over Q(n) (and a 51 × 79 system M6 (n) x = b(n) when setting
gS,alt2 = gX,alt2 = 0). Exact fraction-free RREF over Q(n) (DomainMatrix over Q(n)) yields:
• For the 8-block system M8 (n): full row rank 51 and nullity 30, giving exact particular solutions
xI (n), xW4 (n), xW5 (n) ∈ Q(n)81 and an exact nullspace basis N8 (n) ∈ Q(n)81×30 (polynomial
degrees ≤ 5 in n).
• For the 6-block system M6 (n): row rank 50 and nullity 29, still consistent for all targets
(6)
(6)
I, W3 , W4 , W5 , yielding exact xI (n), xW4 (n) ∈ Q(n)79 and N6 (n) ∈ Q(n)79×29 . In particular,
the degree-5 orbit equation forces the exact identities
gS,sym2 − gX,sym2 = 0

4.2

(for m = 4),

gS,sym2 − gX,sym2 =

2
(n)5

(for m = 5, upper).

Exact Algebraic Facial Reduction Lemmas

For any boundary certificate where an extremal matrix tuple attains equality, exact positivity
requires exact facial reduction.
Lemma 4.1 (Rank-1 and Rank-2 Exact Facial Reduction). Let G ∈ Rr×r be symmetric.
(a) If Gw = 0 for a vector w ∈ Rr with w0 ̸= 0, then G ⪰ 0 if and only if the (r − 1) × (r − 1)
principal submatrix G[1:r,1:r] is PSD.
10


(b) If Gw(1) = Gw(2) = 0 for w(1) , w(2) ∈ Rr whose leading 2 × 2 submatrix W0:2 =


(1)

w0

(1)

w1

w0
w1

(2)


(2)

is

invertible, then G ⪰ 0 if and only if the (r − 2) × (r − 2) principal submatrix G[2:r,2:r] is PSD.
Proof. For (a), any v ∈ Rr decomposes uniquely as v = u+(v0 /w0 )w with u0 = 0; since Gw = 0 and
r
G = G⊤ , v ⊤ Gv = u⊤ Gu = u⊤
[1:r] G[1:r,1:r] u[1:r] . For (b), since det W0:2 ̸= 0, any v ∈ R decomposes

uniquely as v = u + c1 w(1) + c2 w(2) with u0 = u1 = 0, whence v ⊤ Gv = u⊤ Gu = u⊤
[2:r] G[2:r,2:r] u[2:r] .
(Formalized in Lean 4 as rank1_facial_reduction and rank2_facial_reduction.)
We apply Lemma 4.1 to our three boundary theorems:
1. Upper bounds 4U (I − W4,n , n ≥ 4) and 5U (I − W5,n , n ≥ 5): Equality holds at
A1 = · · · = An = I, where S = 0 and ui , sij , aij , vk,i , sk;ij , ak;ij all vanish, while the 8-vector
wk evaluates to
⊤

w(I) = 1, 1, n − 1, 1, n − 1, n − 1, n − 1, (n − 1)(n − 2)

.

Enforcing the 8 linear equations GX,triv w(I) = 0 over Q(n) eliminates 7 free variables (leaving
23 free variables in Q(n)). Since w(I)0 = 1 ̸= 0, Lemma 4.1(a) reduces PSD-ness of GX,triv to
its 7 × 7 principal submatrix GX,triv [1 : 8, 1 : 8].
2. Globally sharp degree-4 lower bound 4L_sharp (c∗4 (n)I +W4,n , n ≥ 4): Equality holds at
2 −8n+6
∗
∗
the extremal tuple A∗i (n) of Proposition 2.1 with c = 1, s∗ (n) = 3n6(n−1)
2 , e (n) = (n−1)s (n),
n(3n−4)
and a∗ (n) = 6(n−1)(n−2)
, acting on the unit vector u (where S = 0 identically). Since A∗k (n) acts
on span{u, zk } as the rank-1 matrix (u + b∗ zk )(u + b∗ zk )⊤ (with (b∗ )2 = e∗ ) and on {u, zk }⊥ as
∗ G
∗
a∗ I ≻ 0, vanishing of ⟨u, wk∗ GX,triv A∗k wk u⟩ and ⟨u, vk,i
X,std Ak vk,i u⟩ forces GX,triv κtriv (n) = 0
∗
and GX,std κstd (n) = 0, where explicit evaluation of wk (A )u and vk,i (A∗ )u yields the exact
rational kernel vectors

κtriv (n) =


1,

n(3n − 2) n(3n − 4) n2 (3n − 2)2 n2 (3n − 4)(3n − 2)
,
,
,
,
6d
6d
36d2
36d2

n2 (3n − 4)(3n − 2) n2 (3n − 4)(3n − 2)
n2 (3n − 4)
,
,
−
36d2
36d2
18d2
κstd (n) =


1, a∗ (n), a∗ (n),

⊤

,

⊤
n(3n − 2)
, (n − 3)a∗ (n), (n − 3)a∗ (n)
6d


(d = n − 1).

Working in the 6-block system (gS,alt2 = gX,alt2 = 0) further enforces the n-independent
antisymmetric degree-5 cancellation vector κalt := (0, −1, 1, 0, −1, 1)⊤ ∈ ker(GX,std ). Eliminating all 20 equations over Q(n) leaves 18 free parameters

 and pins gS,sym2 = gX,sym2 =
1
0
2
uniquely. Since κtriv,0 = 1 and det a∗ (n) −1 = −1 ̸= 0, Lemma 4.1 reduces
n2 (n−1)(n−2)(n−3)
PSD-ness of GX,triv to its 7 × 7 principal submatrix [1 : 8, 1 : 8] and PSD-ness of GX,std to its
4 × 4 principal submatrix [2 : 6, 2 : 6].
3. Unit-simplex scaling and exact O(1) asymptotic pinning for 4L_sharp: Rescaling
P
Xi = nYi maps Bn onto the n-independent unit simplex {Yi ⪰ 0 : Yi ⪯ I}, under which
(b)
every Gram entry Ga,b of polynomial degrees (da , db ) ∈ {0, 1, 2}2 scales as n−(da +db +1) . For
4L_sharp, taking the exact n → ∞ limit of the unit-simplex scaled blocks Db (n)G(b) (n)Db (n)
reveals zero blowups and three exact integer O(1) asymptotic kernel vectors:
v1

(S)

= (2, 0, 1, −1)⊤ ,

(X)

= (−2, 2, −3, 1, 1, 3, −2)⊤ ∈ ker GX,triv[1:8] .

v1

(S)

v2

(∞)

= (0, 1, 0, 1)⊤ ∈ ker GS,triv ,
(∞)

Enforcing these three equations over Q on the u0 constant term c0 ∈ Q18 eliminates 10 degrees
of freedom (leaving 8 free α ∈ Q8 for c0 plus 18 × 2 subleading parameters for u = 1/n and
11


u2 = 1/n2 ). This removes all O(1) rounding drift and yields a uniform Ω(1/n) spectral margin
across the entire half-line [4, ∞).
Remark 4.2 (Sufficiency vs. Necessity of Facial Constraints). The kernel conditions GX,triv w(I) =
0 (for 4U, 5U), GX,triv κtriv = 0 and GX,std κstd = GX,std κalt = 0 (for 4L_sharp), as well as the
three O(1) asymptotic kernels on c0 , serve solely to construct the explicit rational Gram matrices
displayed in Appendix A. Our proofs of Theorems 1.1 and 1.2 never require claiming that these
kernels exhaust all possible equality vectors or that κalt is forced: by Lemma 4.1, once an explicit
symmetric matrix G(n) ∈ Q(n)r×r satisfies G(n)w(n) = 0 identically and its reduced principal
submatrix is strictly positive definite, G(n) ⪰ 0 follows unconditionally by sufficiency alone.

4.3

Proof of Theorems 1.1 and 1.2 via Z[n] Sylvester Certification

To prove that every reduced symmetric Gram matrix G(b) (n) ∈ Q(n)r×r is strictly positive definite
for all integers n ≥ n0 , we clear its positive common denominator Db (n) ∈ Z[n] (verified > 0
for all n ≥ n0 ) to obtain an integer polynomial matrix Mb (n) := Db (n)G(b) (n) ∈ Z[n]r×r , and
compute its exact leading principal minors ∆b,k (n) := det Mb (n)[1:k,1:k] ∈ Z[n] (k = 1, . . . , r). By
Sylvester’s criterion, G(b) (n) ≻ 0 if and only if ∆b,k (n) > 0 for all k = 1, . . . , r.
We establish ∆b,k (n) > 0 for all n ≥ n0 by an elementary coefficient test requiring zero
P
j
real-root isolation: we expand ∆b,k (n0 + y) = deg
j=0 aj y ∈ Z[y] and check that a0 > 0 and aj ≥ 0
for all j ≥ 1 (designated ALL+). Whenever a minor has a single small negative coefficient at
y = 0, we directly verify ∆b,k (n0 + r) > 0 for r = 0, . . . , s − 1 (with s ∈ {1, 2, 4}) and confirm that
∆b,k (n0 + s + z) ∈ Z[z] is ALL+.
Completion of Proofs of Theorems 1.1 and 1.2. We take the explicit RREF-independent Q(n)
Gram matrices G(n) displayed entry-by-entry in Appendix A (whose complete Z[n] verification
summary is given in Table 2):
• 4L_sharp (c∗4 (n)I + W4,n , n ≥ 4): All 51 symmetric word-orbit identities vanish identically in
Q(n); all 3 facial kernel identities GX,triv κtriv (n) = 0, GX,std κstd (n) = 0, GX,std κalt = 0 vanish
identically in Q(n); and all 21 leading principal minors across the 6 reduced blocks (S_triv
4 × 4, S_std 4 × 4, S_sym2 1 × 1, X_triv[1 : 8] 7 × 7, X_std[2 : 6] 4 × 4, X_sym2 1 × 1) are ALL+
directly at n0 = 4. By Lemmas 3.1 and 4.1, c∗4 (n)I + W4,n (A) ⪰ 0 for all n ≥ 4 and all A ∈ Bn .
∗
Combined with the matching rank-2 construction of Section 2, c−
4 (n) = c4 (n) for every n ≥ 4.
• 4U (I − W4,n , n ≥ 4): All 51 word-orbit identities and GX,triv w(I) = 0 vanish identically in
Q(n); all 25 leading principal minors across the 8 blocks (with X_triv[1 : 8] 7 × 7) are strictly
positive for all n ≥ 4 (24 directly ALL+ at n0 = 4, and S_std M4 positive at n = 4, 5 and ALL+
at n ≥ 6). Thus W4,n (A) ⪯ I for all n ≥ 4.
• 5U (I − W5,n , n ≥ 5): All 51 word-orbit identities and GX,triv w(I) = 0 vanish identically in
Q(n); all 25 leading principal minors are strictly positive for all n ≥ 5 (21 directly ALL+ at
n0 = 5, three X_std minors ALL+ at n ≥ 6, and X_sym2 positive at n ∈ {5, 6, 7, 8} and ALL+ at
n ≥ 9). Thus W5,n (A) ⪯ I for all n ≥ 5, establishing Theorem 1.2(a).
• 5L (I + W5,n , n ≥ 6): All 51 word-orbit identities vanish identically in Q(n); all 26 full-rank
leading principal minors across all 8 blocks are strictly positive for all n ≥ 6 (25 directly ALL+
at n0 = 6, and X_sym2 positive at n = 6 and ALL+ at n ≥ 7). Thus I + W5,n (A) ⪰ 0 for all
n ≥ 6. Moreover, because both GS,triv (n) and GX,triv (n) are strictly positive definite for every
n ≥ 6, there exists δ(n) > 0 such that GS,triv (n) − δ(n)E00 ⪰ 0 and GX,triv (n) − δ(n)E00 ⪰ 0,
P
Pn
∗ A w
where E00 is the (0, 0) matrix unit. Since e∗0 Se0 + nk=1 wk,0
k k,0 = S +
k=1 Ak = nI,
−
Lemma 3.1 gives I + W5,n (A) ⪰ nδ(n)I, proving the strict bound c5 (n) ≤ 1 − nδ(n) < 1 for
every n ≥ 6 and completing Theorem 1.2(c).

12


Table 2: Summary of the four universal Z[n] noncommutative SOS certificates displayed explicitly
in Appendix A. Here den denotes the rational rounding denominator of the free Q[1/n] parameters
prior to RREF back-substitution (the full explicit Gram entries in Appendix A carry the RREF
common denominators). Every certificate satisfies all 51 word-orbit identities identically in Q(n)
and passes exact Z[n] Sylvester minor positivity for all n ≥ n0 .

5

Certificate

Inequality

Domain

Reduced block sizes

den degu Orbit eqs

Z[n] minors

4L_sharp
4U
5L
5U

−c∗4 (n)I ⪯ W4,n
W4,n ⪯ I
−I ⪯ W5,n
W5,n ⪯ I

∀n ≥ 4
∀n ≥ 4
∀n ≥ 6
∀n ≥ 5

6: (4, 4, 1, 7, 4, 1)
8: (4, 4, 1, 1, 7, 6, 1, 1)
8: (4, 4, 1, 1, 8, 6, 1, 1)
8: (4, 4, 1, 1, 7, 6, 1, 1)

8
8
4
4

2
2
2
3

51/51
51/51
51/51
51/51

21/21 (ALL+)
25/25 (ALL+)
26/26 (ALL+)
25/25 (ALL+)

Total

All m ∈ {4, 5}

All n ≥ n0

—

—

—

204/204

97/97

Independent Verification, Lean 4 Formalization, and Open
Problems

To eliminate any possibility of algebraic, combinatorial, or boundary-case errors (particularly the
n = 4 specialization where sk;ij ≡ 0), we built a three-layer independent verification suite archived
in our open MIT repository (https://github.com/lluiseriksson/recht-re-degree-4-5-r
esolution):
1. AST-audited zero-float exact-Q symbolic verifier (scripts/verify_zero_float.py):
Audited by pytest to contain 0 floating-point literals, 0 calls to float(), and 0 ast.Div
nodes. Rebuilds the entire 51-equation Q(n) orbit system from scratch, loads certificat
es/certificates.json, and verifies all 204 symbolic word-orbit identities, all facial kernel
equations, and all 97 Z[n] Sylvester leading principal minors:
cert_sha256: e396b33652ebb1af1a8af2d30cf7284a5994b9e72c3ba59a3c1189f38d193e7d
master_sha256: 6e22b00ed5db22b00b69a5d0decfde3f4dd6c23382fb5d2f5a012126a7f8353b

2. Independent brute-force exact-Q noncommuting matrix cross-check: Using completely independent nested loops over concrete full-rank noncommuting rational PSD 3 × 3
P
matrices A1 , . . . , An ∈ Q3×3 (with strictly positive slack S = nI − Ai ≻ 0), evaluates
the literal matrix sum of squares (11) and checks entrywise exact 0/1 equality against
λ(n)I ± Wm,n (A) across 13 concrete instances (n ∈ {4, 5, 6, 7} for 4L_sharp, 4U; n ∈ {6, 7} for
5L; n ∈ {5, 6, 7} for 5U), including explicit verification that sk;ij (A) = 0 identically at n = 4.
3. Standalone Init-only Lean 4.36.0 formalization (lean/RechtReComplete45.lean):
Compiles with lean flag -DwarningAsError=true, zero sorryAx, zero Lean.ofReduceBool,
and standard core axioms only:
lean_sha256:

c2b31aaa9330153dc0b89457d158570f8040e5e151bb779f00754b1d3f004eb0

Formalizes the exact Sn /Sn−1 isotypic dimension counts, the degree-4 SOS minimization
identity (7), the universal shifted-polynomial proofs 1/4 < c∗4 (n) < 1 and strict monotonic
decrease of c∗4 (n) for all n ≥ 4, the exact rational (5, 5) counterexamples (−96387/80000
and −470844/390625), the even-degree cancellation obstruction (Proposition 1.4), the rank-1
and rank-2 facial reduction lemmas (Lemma 4.1), the Horner positive-coefficient polynomial
lemma, the 2 × 2 Sylvester soundness lemma, and the complete m ≤ 5 classification predicate.

5.1

Open Problems

Open Problem 5.1 (Exact Degree-6 Phase Transition n∗ (6) and General n∗ (m)). Our Sn /Sn−1
symmetry reduction applies directly to Σ3 (L) (degree ≤ 7, covering m = 6 and m = 7) with
Sn -block sizes still independent of n. What are the exact validity thresholds n∗ (6) and n∗ (7), and
does the upper bound Wm,n ⪯ I hold for all n ≥ m at m = 6 or fail for some n ≥ 6?
13


Open Problem 5.2 (Global Extremality of the Rank-2 Sn -Equivariant Family). Theorem 1.1
proves that the rank-2 Sn -equivariant family (4) is globally extremal for c−
4 (n) across all matrix
dimensions N ≥ 1 and all n ≥ 4, and our SDP sweeps match csym
(n)
to
10−12 for m = 3 and
m
−
sym
m = 5 as well. Does cm (n) = cm (n) hold for all m ≥ 3 and np≥ m, and can the exact algebraic
sym
optima csym
3 (n) and c5 (n) be certified uniformly over Q(n)[ ∆m (n)]?
Open Problem 5.3 (Exact Asymptotic Threshold Constant C∗ = limm→∞ n∗ (m)/m2 ). Since
n∗ (5) = 6 sits just above the Krylov counterexample curve 2m2 /π 2 ≈ 5.066 and far below the levelwise Boolean-harmonic threshold csc2 (π/(2m)) ∼ π42 m2 , does the true asymptotic phase-transition
constant satisfy C∗ = π22 ?

References
[1] C. M. De Sa, Random reshuffling is not always better, Advances in Neural Information
Processing Systems (NeurIPS), 33 (2020), pp. 5957–5967.
[2] L. Eriksson, The sharp Boolean-harmonic threshold n ≥ csc2 (π/(2m)), Chebyshev measure
rigidity, and Neumann-Laplacian Poincaré bounds for the noncommutative AM–GM inequality,
AIRR.SCIENCE Record ARR-2026-00KMYD0W1K9MWAVD (2026).
[3] J. W. Helton, “Positive” noncommutative polynomials are sums of squares, Annals of Mathematics, 156 (2002), pp. 675–694.
[4] J. W. Helton, S. McCullough, and M. Putinar, A non-commutative Positivstellensatz on
isometries, Journal für die reine und angewandte Mathematik, 568 (2004), pp. 71–80; see also
J. W. Helton, I. Klep, and S. McCullough, The convex Positivstellensatz in a free algebra,
Advances in Mathematics, 231 (2012), pp. 516–534.
[5] A. Israel, F. Krahmer, and R. Ward, An arithmetic-geometric mean inequality for products of
three matrices, Linear Algebra and its Applications, 488 (2016), pp. 1–12.
[6] Z. Lai and L.-H. Lim, Recht–Ré noncommutative arithmetic-geometric mean conjecture is false,
Proceedings of the 37th International Conference on Machine Learning (ICML), PMLR 119
(2020), pp. 5608–5617.
[7] B. Recht and C. Ré, Toward a noncommutative arithmetic-geometric mean inequality: Conjectures, case-studies, and consequences, Proceedings of the 25th Annual Conference on Learning
Theory (COLT), JMLR W&CP 23 (2012), pp. 11.1–11.24.
[8] T. Zhang, A note on the matrix arithmetic-geometric mean inequality, Electronic Journal of
Linear Algebra, 34 (2018), pp. 283–287.
[9] Y. Zhong, When the noncommutative AM–GM inequality holds,
arXiv:2610.04874v2 (2026).

14

arXiv preprint


A

Explicit RREF-Independent Q(n) Gram Matrices

To make all four universal theorems (4L_sharp, 4U, 5L, and 5U) 100% independently verifiable
directly from this manuscript without any reliance on software RREF pivot ordering or external
(b)
files, we record below the literal explicit entries Ga,b (n) ∈ Q(n) (upper triangle 0 ≤ a ≤ b,
symmetric Gb,a = Ga,b ) of every block in (11) for all four certificates, together with the exact
Sylvester minor degrees and ALL+ positivity thresholds over Z[y]. Any single word-orbit identity
or concrete specialization at n ∈ {4, 5, 6, . . . } can be checked directly by substituting the displayed
rational functions into (11).

A.1

Certificate 4L_sharp: Sharp Degree-4 Lower Bound c∗4 (n) I + W4,n (n ≥ 4)

6-block certificate (gS,alt2 = gX,alt2 = 0). Satisfies GX,triv κtriv (n) = 0 and GX,std κstd (n) =
GX,std κalt = 0 identically in Q(n); Sylvester minors are reported for the reduced principal
submatrices X_triv[1 : 8] (7 × 7) and X_std[2 : 6] (4 × 4). All 21/21 minors are ALL+ at n0 = 4.
Block S_triv (4 × 4, reduced-block denominator D = 1728n8 (n − 3)2 (n − 2)2 (n − 1)5 ).
• G0,0 = (27n5 − 108n4 + 144n3 − 64n2 )/(108(n − 2)2 (n − 1)4 ).
• G0,1 = (−540n11 + 7965n10 − 95799n9 + 941562n8 − 5985186n7 + 23933695n6 − 61622047n5 + 103447468n4 − 112153596n3 +
75404374n2 − 28482072n + 4604184)/(864n4 (n − 3)2 (n − 2)2 (n − 1)5 ).
• G0,2 = (72n11 − 1668n10 + 50898n9 − 706821n8 + 5201221n7 − 23048525n6 + 65295741n5 − 120731426n4 + 144606388n3 −
107818328n2 + 45346080n − 8193600)/(576n6 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,3 = (360n11 − 4920n10 + 56742n9 − 540477n8 + 3388109n7 − 13958433n6 + 39255937n5 − 76276898n4 + 100152596n3 −
83889944n2 + 40010592n − 8193600)/(576n6 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G1,1 = (19n2 + 2490)/(8n5 ).
• G1,2 = (−54n9 +891n8 −22524n7 +204780n6 −852426n5 +1865738n4 −2251555n3 +1494793n2 −526641n+87030)/(48n7 (n−
3)2 (n − 2)(n − 1)3 ).
• G1,3 = (−114n10 + 1473n9 − 23361n8 + 229869n7 − 1209739n6 + 3705955n5 − 7017307n4 + 8403447n3 − 6249691n2 +
2643144n − 483660)/(48n7 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G2,2 = (7n4 − 80n3 + 3143n2 − 3223n − 1807)/(8n8 (n − 1)).
• G2,3 = (9n4 − 54n3 + 2820n2 − 2899n − 1512)/(8n8 (n − 1)).
• G3,3 = (19n9 − 217n8 + 3662n7 − 34718n6 + 157392n5 − 355200n4 + 345695n3 + 35211n2 − 307872n + 156060)/(8n8 (n −
3)2 (n − 2)2 (n − 1)2 ).
• Sylvester minors of D · Gred : M1 (deg 16, ALL+ at n0 = 4); M2 (deg 30, ALL+ at n0 = 4); M3 (deg 41, ALL+ at n0 = 4); M4
(deg 52, ALL+ at n0 = 4).

Block S_std (4 × 4, reduced-block denominator D = 288n7 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,0 = (288n10 + 19971n9 − 423408n8 + 3571312n7 − 16893138n6 + 49945677n5 − 95990102n4 + 120044176n3 − 94249928n2 +
42168720n − 8193600)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,1 = (−66n8 − 1484n7 + 26924n6 − 166171n5 + 537527n4 − 1013393n3 + 1123787n2 − 681168n + 174060)/(48n6 (n −
3)2 (n − 2)2 (n − 1)2 ).
• G0,2 = (−45n9 − 1830n8 + 38472n7 − 302163n6 + 1304394n5 − 3447449n4 + 5724375n3 − 5808998n2 + 3273924n −
780696)/(48n6 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G0,3 = (−57n8 + 995n7 − 14218n6 + 114469n5 − 491662n4 + 1173716n3 − 1559227n2 + 1073004n − 297036)/(48n6 (n −
3)2 (n − 2)2 (n − 1)2 ).
• G1,1 = (22n2 + 131n + 1807)/(8n7 ).
• G1,2 = (5n2 + 329n − 761)/(8n7 ).
• G1,3 = (23n2 − 233n + 2273)/(8n7 ).
• G2,2 = (19n7 − 145n6 + 1515n5 − 13509n4 + 58314n3 − 123938n2 + 125760n − 48024)/(8n7 (n − 3)2 (n − 2)2 (n − 1)).
• G2,3 = (n7 + 33n6 − 351n5 + 1003n4 − 36n3 − 4348n2 + 6864n − 3168)/(2n7 (n − 3)2 (n − 2)2 (n − 1)).
• G3,3 = (39n7 − 595n6 + 5948n5 − 36852n4 + 127805n3 − 240149n2 + 226488n − 82692)/(8n7 (n − 3)2 (n − 2)2 (n − 1)).
• Sylvester minors of D · Gred : M1 (deg 12, ALL+ at n0 = 4); M2 (deg 22, ALL+ at n0 = 4); M3 (deg 32, ALL+ at n0 = 4); M4
(deg 42, ALL+ at n0 = 4).

Block S_sym2 (1 × 1, reduced-block denominator D = n2 (n − 3)(n − 2)(n − 1)).
• G0,0 = 2/(n2 (n − 3)(n − 2)(n − 1)).
• Sylvester minors of D · Gred : M1 (deg 0, ALL+ at n0 = 4).

15


Block X_triv (8 × 8, reduced-block denominator D = 288n7 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,0 = (648n11 − 9153n10 + 101019n9 − 953302n8 + 5999506n7 − 23942719n6 + 61624351n5 − 103447468n4 + 112153596n3 −
75404374n2 + 28482072n − 4604184)/(432n3 (n − 3)2 (n − 2)2 (n − 1)5 ).
• G0,1 = (−4212n11 − 6255n10 + 571926n9 − 4395756n8 + 15933600n7 − 31362115n6 + 29582710n5 + 3469430n4 − 40430568n3 +
43455752n2 − 20655264n + 3840768)/(1728n4 (n − 3)2 (n − 2)2 (n − 1)5 ).
• G0,2 = (−4212n11 + 63414n10 − 785499n9 + 7106904n8 − 39521382n7 + 136444718n6 − 302834939n5 + 440089268n4 −
416587920n3 + 247565168n2 − 83950608n + 12415104)/(1728n4 (n − 3)2 (n − 2)2 (n − 1)5 ).
• G0,3 = (162n10 + 8154n9 − 143071n8 + 1027735n7 − 4394583n6 + 12593089n5 − 24879512n4 + 33124486n3 − 27984244n2 +
13377336n − 2729520)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,4 = (270n10 − 1770n9 + 2532n8 + 2704n7 − 39617n6 + 388045n5 − 1660043n4 + 3454753n3 − 3722726n2 + 1985052n −
409176)/(144n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,5 = (216n10 + 5265n9 − 124345n8 + 1098474n7 − 5643122n6 + 18626753n5 − 40283113n4 + 56216052n3 − 48349908n2 +
23155632n − 4701888)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,6 = (162n10 − 3300n9 + 69915n8 − 700085n7 + 3611337n6 − 10720809n5 + 19323030n4 − 21405014n3 + 14205060n2 −
5193720n + 813456)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G0,7 = (378n10 − 4692n9 + 49932n8 − 375233n7 + 1566939n6 − 3493905n5 + 3701103n4 − 451826n3 − 2707920n2 + 2288520n −
573264)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G1,1 = (2160n10 − 5073n9 − 30403n8 − 482239n7 + 6056949n6 − 26404756n5 + 61102994n4 − 82635724n3 + 65439660n2 −
28045728n + 5002128)/(288n5 (n − 3)2 (n − 2)2 (n − 1)4 ).
• G1,2 = (41n2 + 228n + 4015)/(8n5 ).
• G1,3 = (−207n9 + 670n8 − 13404n7 + 229313n6 − 1439916n5 + 4524967n4 − 7919373n3 + 7802946n2 − 4020300n +
835272)/(48n6 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G1,4 = (−204n9 +285n8 +2289n7 +61703n6 −598323n5 +2178534n4 −4092066n3 +4199310n2 −2227824n+476280)/(48n6 (n−
3)2 (n − 2)2 (n − 1)3 ).
• G1,5 = (−43n2 + 49n − 4468)/(8n6 ).
• G1,6 = (−75n9 + 1623n8 − 36880n7 + 366113n6 − 1821288n5 + 5091836n4 − 8346313n3 + 7909724n2 − 3978948n +
814176)/(48n6 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G1,7 = (−49n2 + 62n − 6472)/(16n6 ).
• G2,2 = (46n2 − 33n + 5755)/(8n5 ).
• G2,3 = (−31n2 − 376n − 4954)/(16n6 ).
• G2,4 = (−228n9 + 2856n8 − 38619n7 + 354974n6 − 1786634n5 + 5147540n4 − 8794803n3 + 8826974n2 − 4816308n +
1104264)/(48n6 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G2,5 = (−15n2 − 142n − 983)/(4n6 ).
• G2,6 = (−25n2 + 186n − 8422)/(16n6 ).
• G2,7 = (−49n2 + 40n − 7150)/(16n6 ).
• G3,3 = (29n3 + 7n2 + 4710n − 6706)/(8n7 (n − 1)).
• G3,4 = (7n3 + 121n2 + 831n − 1777)/(4n7 (n − 1)).
• G3,5 = (16n3 − 169n2 + 2629n − 3294)/(4n7 (n − 1)).
• G3,6 = (7n3 − 102n2 + 3034n − 4899)/(8n7 (n − 1)).
• G3,7 = (9n3 − 82n2 + 2752n − 4315)/(8n7 (n − 1)).
• G4,4 = (38n8 −408n7 +5269n6 −48925n5 +239355n4 −637815n3 +939946n2 −718116n+220680)/(8n7 (n−3)2 (n−2)2 (n−1)2 ).
• G4,5 = (23n8 −151n7 +2800n6 −35837n5 +204240n4 −600760n3 +957853n2 −783492n+255348)/(8n7 (n−3)2 (n−2)2 (n−1)2 ).
• G4,6 = (9n3 − 59n2 + 2519n − 2042)/(8n7 (n − 1)).
• G4,7 = (19n8 −240n7 +3741n6 −35305n5 +171544n4 −455707n3 +672856n2 −516876n+159984)/(8n7 (n−3)2 (n−2)2 (n−1)2 ).
• G5,5 = (29n8 −449n7 +5301n6 −40567n5 +177766n4 −446504n3 +636548n2 −477120n+145008)/(4n7 (n−3)2 (n−2)2 (n−1)2 ).
• G5,6 = (9n3 − 77n2 + 3081n − 5076)/(8n7 (n − 1)).
• G5,7 = (19n8 −260n7 +4191n6 −39738n5 +194887n4 −525198n3 +789067n2 −617604n+194652)/(8n7 (n−3)2 (n−2)2 (n−1)2 ).
• G6,6 = (7n2 − 73n + 3092)/(8n7 ).
• G6,7 = (9n2 − 45n + 2803)/(8n7 ).
• G7,7 = (19n2 + 11n + 2758)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 12, ALL+ at n0 = 4); M2 (deg 24, ALL+ at n0 = 4); M3 (deg 34, ALL+ at n0 = 4); M4
(deg 44, ALL+ at n0 = 4); M5 (deg 54, ALL+ at n0 = 4); M6 (deg 64, ALL+ at n0 = 4); M7 (deg 73, ALL+ at n0 = 4).

Block X_std (6 × 6, reduced-block denominator D = 8n7 (n − 3)2 (n − 2)(n − 1)).
• G0,0 = (1296n9 − 11955n8 + 108371n7 − 994531n6 + 5350269n5 − 16203478n4 + 28554704n3 − 29118964n2 + 15942336n −
3628080)/(288n5 (n − 3)2 (n − 2)2 (n − 1)3 ).
• G0,1 = (−198n8 + 3065n7 − 34207n6 + 243085n5 − 985633n4 + 2277578n3 − 2959138n2 + 2000544n − 545112)/(48n6 (n −
3)2 (n − 2)2 (n − 1)2 ).
• G0,2 = (−84n8 − 681n7 + 12598n6 − 49402n5 + 35800n4 + 206607n3 − 559826n2 + 542964n − 187992)/(48n6 (n − 3)2 (n −
2)2 (n − 1)2 ).
• G0,3 = (−150n3 − 525n2 − 9311n + 9662)/(48n6 (n − 1)).
• G0,4 = (−84n8 − 681n7 + 12598n6 − 49402n5 + 35800n4 + 206607n3 − 559826n2 + 542964n − 187992)/(48n6 (n − 3)2 (n −
2)2 (n − 1)2 ).
• G0,5 = (−198n8 + 3065n7 − 34207n6 + 243085n5 − 985633n4 + 2277578n3 − 2959138n2 + 2000544n − 545112)/(48n6 (n −
3)2 (n − 2)2 (n − 1)2 ).
• G1,1 = (47n6 − 549n5 + 4922n4 − 27008n3 + 73789n2 − 92571n + 41346)/(8n7 (n − 3)2 (n − 2)(n − 1)).
• G1,2 = (3n6 + 27n5 − 279n4 + 445n3 + 854n2 − 2640n + 1584)/(2n7 (n − 3)2 (n − 2)(n − 1)).
• G1,3 = (23n2 − 233n + 2273)/(8n7 ).
• G1,4 = (n6 + 33n5 − 279n4 + 445n3 + 854n2 − 2640n + 1584)/(2n7 (n − 3)2 (n − 2)(n − 1)).

16


• G1,5 = (39n6 − 525n5 + 4922n4 − 27008n3 + 73789n2 − 92571n + 41346)/(8n7 (n − 3)2 (n − 2)(n − 1)).
• G2,2 = (27n6 − 139n5 + 1309n4 − 10891n3 + 36532n2 − 50874n + 24012)/(8n7 (n − 3)2 (n − 2)(n − 1)).
• G2,3 = (5n2 + 329n − 761)/(8n7 ).
• G2,4 = (19n6 − 115n5 + 1309n4 − 10891n3 + 36532n2 − 50874n + 24012)/(8n7 (n − 3)2 (n − 2)(n − 1)).
• G2,5 = (n6 + 33n5 − 279n4 + 445n3 + 854n2 − 2640n + 1584)/(2n7 (n − 3)2 (n − 2)(n − 1)).
• G3,3 = (22n2 + 131n + 1807)/(8n7 ).
• G3,4 = (5n2 + 329n − 761)/(8n7 ).
• G3,5 = (23n2 − 233n + 2273)/(8n7 ).
• G4,4 = (19n2 + 64n + 1334)/(8n7 ).
• G4,5 = (n2 + 44n + 88)/(2n7 ).
• G5,5 = (39n2 − 166n + 2297)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 6, ALL+ at n0 = 4); M2 (deg 12, ALL+ at n0 = 4); M3 (deg 18, ALL+ at n0 = 4); M4
(deg 24, ALL+ at n0 = 4).

Block X_sym2 (1 × 1, reduced-block denominator D = n2 (n − 3)(n − 2)(n − 1)).
• G0,0 = 2/(n2 (n − 3)(n − 2)(n − 1)).
• Sylvester minors of D · Gred : M1 (deg 0, ALL+ at n0 = 4).

A.2

Certificate 4U: Universal Degree-4 Upper Bound I − W4,n (n ≥ 4)

8-block certificate satisfying GX,triv w(I) = 0 identically in Q(n); Sylvester minors of X_triv are
reported for the reduced 7 × 7 principal submatrix [1 : 8].
Block S_triv (4 × 4, reduced-block denominator D = 32n8 (n − 3)(n − 2)(n − 1)2 ).
• G0,0 = 1/(n).
• G0,1 = (−39n8 +404n7 −4215n6 +33161n5 −138552n4 +304260n3 −346464n2 +184587n−33174)/(16n6 (n−3)(n−2)(n−1)2 ).
• G0,2 = (34n9 − 8n8 + 1175n7 − 27677n6 + 162689n5 − 458947n4 + 714684n3 − 597646n2 + 231512n − 25752)/(32n8 (n −
3)(n − 2)(n − 1)2 ).
• G0,3 = (4n9 + 968n8 − 11156n7 + 45947n6 − 63699n5 − 86085n4 + 396049n3 − 487852n2 + 231512n − 25752)/(32n8 (n −
3)(n − 2)(n − 1)2 ).
• G1,1 = (65n2 + 683n − 3532)/(8n5 ).
• G1,2 = (−126n6 − 3396n5 + 43140n4 − 165769n3 + 252888n2 − 129157n + 11178)/(32n7 (n − 3)(n − 2)(n − 1)).
• G1,3 = (−11n7 − 2393n6 + 29188n5 − 137866n4 + 326521n3 − 404052n2 + 235679n − 47058)/(16n7 (n − 3)(n − 2)(n − 1)2 ).
• G2,2 = (21n4 + 1156n3 − 5946n2 + 4431n + 1478)/(8n8 (n − 1)).
• G2,3 = (3n4 + 594n3 − 2799n2 + 2366n − 668)/(4n8 (n − 1)).
• G3,3 = (7n6 + 1155n5 − 10918n4 + 36230n3 − 54084n2 + 47706n − 37776)/(8n8 (n − 3)(n − 2)(n − 1)).
• Sylvester minors of D · Gred : M1 (deg 11, ALL+ at n0 = 4); M2 (deg 20, ALL+ at n0 = 4); M3 (deg 27, ALL+ at n0 = 4); M4
(deg 34, ALL+ at n0 = 4).

Block S_std (4 × 4, reduced-block denominator D = 32n8 (n − 3)(n − 2)(n − 1)2 ).
• G0,0 = (86n7 − 1068n6 + 4411n5 + 3600n4 − 65547n3 + 145284n2 − 112472n + 25752)/(16n7 (n − 3)(n − 2)(n − 1)).
• G0,1 = (−132n5 + 1236n4 − 5877n3 + 16786n2 − 23173n + 11178)/(32n6 (n − 3)(n − 2)(n − 1)).
• G0,2 = (−192n6 + 4184n5 − 35393n4 + 135155n3 − 246597n2 + 206465n − 63606)/(32n6 (n − 3)(n − 2)(n − 1)2 ).
• G0,3 = (−4n5 + 1360n4 − 13247n3 + 45298n2 − 63935n + 30510)/(32n6 (n − 3)(n − 2)(n − 1)).
• G1,1 = (16n2 + 153n − 739)/(4n7 ).
• G1,2 = (32n2 − 166n + 587)/(8n7 ).
• G1,3 = (8n2 − 202n + 749)/(8n7 ).
• G2,2 = (154n6 − 3096n5 + 26384n4 − 96937n3 + 150858n2 − 77359n − 6)/(16n8 (n − 3)(n − 2)(n − 1)).
• G2,3 = (−24n6 − 86n5 + 2574n4 − 13307n3 + 27008n2 − 16169n + 6)/(16n8 (n − 3)(n − 2)(n − 1)).
• G3,3 = (68n6 + 1596n5 − 18202n4 + 61019n3 − 78622n2 + 34145n − 6)/(16n8 (n − 3)(n − 2)(n − 1)).
• Sylvester minors of D · Gred : M1 (deg 9, ALL+ at n0 = 4); M2 (deg 16, ALL+ at n0 = 4); M3 (deg 23, ALL+ at n0 = 4); M4
(deg 30, ALL+ at n ≥ 6 (> 0 at n < 6)).

Block S_sym2 (1 × 1, reduced-block denominator D = 8n7 ).
• G0,0 = (18n2 + 2083n − 7308)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 4).

Block S_alt2 (1 × 1, reduced-block denominator D = 8n7 ).
• G0,0 = (6n2 − 6n + 1)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 4).

17


Block X_triv (8 × 8, reduced-block denominator D = 32n7 (n − 3)(n − 2)(n − 1)2 ).
• G0,0 = (47n8 − 460n7 + 4351n6 − 33297n5 + 138600n4 − 304260n3 + 346464n2 − 184587n + 33174)/(8n5 (n − 3)(n − 2)(n − 1)2 ).
• G0,1 = (−328n8 + 1600n7 − 1822n6 + 29829n5 − 228927n4 + 659205n3 − 896641n2 + 570840n − 133884)/(32n6 (n − 3)(n −
2)(n − 1)2 ).
• G0,2 = (−106n6 − 583n5 + 6457n4 − 1766n3 − 54055n2 + 89954n − 39909)/(16n6 (n − 3)(n − 1)).
• G0,3 = (156n7 + 472n6 − 13390n5 + 48893n4 − 38204n3 − 77839n2 + 134130n − 67536)/(32n7 (n − 3)(n − 2)(n − 1)).
• G0,4 = (162n8 − 932n7 + 962n6 − 1441n5 + 43331n4 − 212413n3 + 436185n2 − 384910n + 119040)/(32n7 (n − 3)(n − 2)(n − 1)2 ).
• G0,5 = (11n7 − 178n6 + 694n5 − 222n4 + 187n3 − 18418n2 + 49702n − 29760)/(8n7 (n − 3)(n − 2)(n − 1)).
• G0,6 = (44n7 + 674n6 − 9691n5 + 35966n4 − 42233n3 − 16412n2 + 58770n − 33768)/(16n7 (n − 3)(n − 2)(n − 1)).
• G0,7 = (6n7 + 572n6 − 6481n5 + 24013n4 − 31843n3 − 7283n2 + 52792n − 29760)/(8n7 (n − 3)(n − 2)(n − 1)).
• G1,1 = (352n6 + 662n5 − 30801n4 + 153343n3 − 317115n2 + 296685n − 103062)/(16n5 (n − 3)(n − 2)(n − 1)2 ).
• G1,2 = (97n2 + 1908n − 8128)/(8n5 ).
• G1,3 = (−364n5 − 4294n4 + 65379n3 − 255308n2 + 385907n − 187122)/(32n6 (n − 3)(n − 2)(n − 1)).
• G1,4 = (−312n6 − 1632n5 + 37359n4 − 176233n3 + 362491n2 − 344507n + 122850)/(32n6 (n − 3)(n − 2)(n − 1)2 ).
• G1,5 = (−31n2 − 884n + 3610)/(8n6 ).
• G1,6 = (−84n5 − 2651n4 + 32666n3 − 124005n2 + 186446n − 90282)/(16n6 (n − 3)(n − 2)(n − 1)).
• G1,7 = (−15n2 − 1707n + 7017)/(8n6 ).
• G2,2 = (66n2 + 2329n − 9050)/(8n5 ).
• G2,3 = (−45n2 − 1515n + 6190)/(8n6 ).
• G2,4 = (−95n5 − 1957n4 + 18792n3 − 50791n2 + 48714n − 14655)/(16n6 (n − 3)(n − 1)2 ).
• G2,5 = (−18n2 − 1071n + 3728)/(8n6 ).
• G2,6 = (−7n2 − 416n + 1652)/(2n6 ).
• G2,7 = (−13n2 − 1802n + 6620)/(8n6 ).
• G3,3 = (53n3 + 1398n2 − 8004n + 7693)/(8n7 (n − 1)).
• G3,4 = (38n3 + 950n2 − 4437n + 2441)/(8n7 (n − 1)).
• G3,5 = (14n3 + 938n2 − 4239n + 2279)/(8n7 (n − 1)).
• G3,6 = (21n3 + 1124n2 − 6220n + 6215)/(8n7 (n − 1)).
• G3,7 = (3n3 + 574n2 − 2595n + 1514)/(4n7 (n − 1)).
• G4,4 = (168n6 − 1060n5 + 8776n4 − 62229n3 + 204048n2 − 292043n + 142338)/(16n7 (n − 3)(n − 2)(n − 1)2 ).
• G4,5 = (−10n6 + 2036n5 − 19726n4 + 65987n3 − 77758n2 − 1373n + 30846)/(16n7 (n − 3)(n − 2)(n − 1)2 ).
• G4,6 = (6n3 + 1156n2 − 5392n + 3777)/(8n7 (n − 1)).
• G4,7 = (7n5 + 1090n4 − 9305n3 + 22528n2 − 5999n − 24408)/(8n7 (n − 3)(n − 2)(n − 1)).
• G5,5 = (82n6 + 3804n5 − 45194n4 + 184899n3 − 341344n2 + 278421n − 80670)/(16n7 (n − 3)(n − 2)(n − 1)2 ).
• G5,6 = (6n3 + 1180n2 − 5356n + 3615)/(8n7 (n − 1)).
• G5,7 = (7n5 + 1133n4 − 11608n3 + 42518n2 − 64987n + 31344)/(8n7 (n − 3)(n − 2)(n − 1)).
• G6,6 = (21n2 + 1177n − 4737)/(8n7 ).
• G6,7 = (3n2 + 597n − 2182)/(4n7 ).
• G7,7 = (7n2 + 1197n − 3726)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 8, ALL+ at n0 = 4); M2 (deg 16, ALL+ at n0 = 4); M3 (deg 22, ALL+ at n0 = 4); M4
(deg 28, ALL+ at n0 = 4); M5 (deg 34, ALL+ at n0 = 4); M6 (deg 40, ALL+ at n0 = 4); M7 (deg 46, ALL+ at n0 = 4).

Block X_std (6 × 6, reduced-block denominator D = 32n7 (n − 3)(n − 2)(n − 1)).
• G0,0 = (35n7 + 286n6 − 5521n5 + 27621n4 − 64866n3 + 79657n2 − 50056n + 12876)/(8n7 (n − 3)(n − 2)(n − 1)).
• G0,1 = (−96n5 − 2145n4 + 26429n3 − 97749n2 + 142899n − 69354)/(32n6 (n − 3)(n − 2)(n − 1)).
• G0,2 = (−120n5 − 845n4 + 14823n3 − 58453n2 + 87497n − 42918)/(32n6 (n − 3)(n − 2)(n − 1)).
• G0,3 = (−26n2 − 176n + 921)/(8n6 ).
• G0,4 = (−23n2 + 155n − 39)/(8n6 ).
• G0,5 = (−14n2 − 137n + 1063)/(8n6 ).
• G1,1 = (92n4 + 3689n3 − 32298n2 + 78451n − 49932)/(16n7 (n − 3)(n − 1)).
• G1,2 = (−12n4 + 1895n3 − 15400n2 + 38343n − 24828)/(16n7 (n − 3)(n − 1)).
• G1,3 = (8n2 − 202n + 749)/(8n7 ).
• G1,4 = (−24n4 − 146n3 + 229n2 + 2840n − 2901)/(16n7 (n − 3)(n − 1)).
• G1,5 = (68n4 + 1708n3 − 16755n2 + 42992n − 28011)/(16n7 (n − 3)(n − 1)).
• G2,2 = (178n4 − 831n3 + 3248n2 − 8413n + 5820)/(16n7 (n − 3)(n − 1)).
• G2,3 = (32n2 − 166n + 587)/(8n7 ).
• G2,4 = (154n4 − 2812n3 + 18791n2 − 43872n + 27741)/(16n7 (n − 3)(n − 1)).
• G2,5 = (−24n4 − 146n3 + 229n2 + 2840n − 2901)/(16n7 (n − 3)(n − 1)).
• G3,3 = (16n2 + 153n − 739)/(4n7 ).
• G3,4 = (32n2 − 166n + 587)/(8n7 ).
• G3,5 = (8n2 − 202n + 749)/(8n7 ).
• G4,4 = (77n2 − 1086n + 5841)/(8n7 ).
• G4,5 = (−12n2 − 115n + 735)/(8n7 ).
• G5,5 = (34n2 + 1002n − 3451)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 7, ALL+ at n0 = 4); M2 (deg 12, ALL+ at n0 = 4); M3 (deg 17, ALL+ at n0 = 4); M4
(deg 22, ALL+ at n0 = 4); M5 (deg 27, ALL+ at n0 = 4); M6 (deg 32, ALL+ at n0 = 4).

Block X_sym2 (1 × 1, reduced-block denominator D = 8n7 ).
18


• G0,0 = (18n2 + 2083n − 7308)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 4).

Block X_alt2 (1 × 1, reduced-block denominator D = 8n7 ).
• G0,0 = (6n2 − 6n + 1)/(8n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 4).

A.3

Certificate 5L: Universal Degree-5 Lower Bound I + W5,n (n ≥ 6)

8-block strictly full-rank positive definite certificate for all n ≥ 6 (no facial reduction needed).
Block S_triv (4 × 4, reduced-block denominator D = 16n8 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G0,0 = 1/(n).
• G0,1 = (−27n6 + 237n5 − 202n4 − 4974n3 + 26505n2 − 58591n + 31852)/(8n4 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,2 = (42n8 −428n7 +1702n6 −6181n5 +10687n4 +78427n3 −227475n2 +168618n−25400)/(16n6 (n−4)(n−3)(n−2)(n−1)2 ).
• G0,3 = (46n7 − 530n6 + 2946n5 − 12320n4 + 37299n3 − 54973n2 − 19210n + 25400)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G1,1 = (78n2 + 23n − 282)/(4n5 ).
• G1,2 = (−312n7 + 3050n6 − 8614n5 − 5338n4 + 75003n3 − 159341n2 + 172654n − 36776)/(16n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G1,3 = (−144n8 + 1525n7 − 4848n6 − 2073n5 + 46118n4 − 107648n3 + 109372n2 − 86058n + 43752)/(8n7 (n − 4)(n − 3)(n −
2)(n − 1)2 ).
• G2,2 = (96n4 − 103n3 − 235n2 + 96n − 114)/(4n8 (n − 1)).
• G2,3 = (79n4 − 82n3 − 256n2 + 282n − 981)/(4n8 (n − 1)).
• G3,3 = (82n8 −939n7 +4106n6 −9415n5 +15455n4 −26046n3 +57597n2 −123200n+82352)/(4n8 (n−4)(n−3)(n−2)(n−1)2 ).
• Sylvester minors of D · Gred : M1 (deg 12, ALL+ at n0 = 6); M2 (deg 22, ALL+ at n0 = 6); M3 (deg 30, ALL+ at n0 = 6); M4
(deg 38, ALL+ at n0 = 6).

Block S_std (4 × 4, reduced-block denominator D = 16n8 (n − 4)(n − 3)(n − 2)2 (n − 1)2 ).
• G0,0 = (126n6 − 1222n5 + 4898n4 − 16631n3 + 53929n2 − 77442n + 25400)/(8n5 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,1 = (−322n6 + 3172n5 − 12132n4 + 30821n3 − 74723n2 + 100902n − 36776)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,2 = (−188n7 + 2176n6 − 10958n5 + 31105n4 − 52200n3 + 87083n2 − 135418n + 78392)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G0,3 = (−78n6 + 892n5 − 4420n4 + 10539n3 − 4997n2 − 3766n − 9112)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G1,1 = (121n2 + 25n + 114)/(4n7 ).
• G1,2 = (51n2 − 72n + 675)/(4n7 ).
• G1,3 = (21n2 − 22n + 153)/(2n7 ).
• G2,2 = (112n8 −1220n7 +4964n6 −7744n5 −8879n4 +56423n3 −44738n2 −85808n+97824)/(8n8 (n−4)(n−3)(n−2)2 (n−1)).
• G2,3 = (120n7 − 866n6 + 2518n5 − 15539n4 + 91043n3 − 221298n2 + 230880n − 97824)/(8n8 (n − 4)(n − 3)(n − 2)2 (n − 1)).
• G3,3 = (122n8 − 1276n7 + 3928n6 + 4392n5 − 60309n4 + 162039n3 − 149242n2 − 46544n + 97824)/(8n8 (n − 4)(n − 3)(n −
2)2 (n − 1)).
• Sylvester minors of D · Gred : M1 (deg 11, ALL+ at n0 = 6); M2 (deg 20, ALL+ at n0 = 6); M3 (deg 29, ALL+ at n0 = 6); M4
(deg 38, ALL+ at n0 = 6).

Block S_sym2 (1 × 1, reduced-block denominator D = 4n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,0 = (50n6 − 1375n5 + 19449n4 − 125415n3 + 372557n2 − 492530n + 227256)/(4n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• Sylvester minors of D · Gred : M1 (deg 6, ALL+ at n0 = 6).

Block S_alt2 (1 × 1, reduced-block denominator D = 4n7 ).
• G0,0 = (26n2 + 187n − 2038)/(4n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 6).

Block X_triv (8 × 8, reduced-block denominator D = 16n7 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G0,0 = (31n6 − 277n5 + 342n4 + 4774n3 − 26409n2 + 58591n − 31852)/(4n3 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,1 = (−189n7 + 2050n6 − 7999n5 + 14636n4 − 11036n3 − 47144n2 + 108494n − 58808)/(8n4 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G0,2 = (−64n2 + 21n + 198)/(4n4 ).
• G0,3 = (262n7 − 2926n6 + 13080n5 − 40955n4 + 117372n3 − 150203n2 − 9542n + 72904)/(16n5 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G0,4 = (57n2 − 7n − 98)/(4n5 ).
• G0,5 = (31n2 + 9n − 323)/(4n5 ).
• G0,6 = (36n2 − 20n − 167)/(4n5 ).
• G0,7 = (33n2 − 15n − 126)/(4n5 ).
• G1,1 = (348n2 − 84n − 333)/(4n5 ).
• G1,2 = (204n2 − 149n − 353)/(4n5 ).

19


• G1,3 = (−1068n5 + 6818n4 − 13590n3 + 9625n2 − 6727n − 7460)/(16n6 (n − 3)(n − 2)(n − 1)).
• G1,4 = (−732n7 +8580n6 −39126n5 +88929n4 −115576n3 +154759n2 −223330n+126488)/(16n6 (n−4)(n−3)(n−2)(n−1)2 ).
• G1,5 = (−151n2 + 84n + 524)/(4n6 ).
• G1,6 = (−252n6 + 2774n5 − 10266n4 + 10267n3 + 20392n2 − 45827n + 36044)/(8n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G1,7 = (−111n2 + 79n + 621)/(4n6 ).
• G2,2 = (179n2 − 13n − 583)/(4n5 ).
• G2,3 = (−144n2 + 163n + 85)/(4n6 ).
• G2,4 = (−282n6 + 2604n5 − 7352n4 + 2703n3 + 22220n2 − 51437n + 31540)/(8n6 (n − 4)(n − 3)(n − 1)2 ).
• G2,5 = (−113n2 + n + 464)/(4n6 ).
• G2,6 = (−118n2 + 15n + 325)/(4n6 ).
• G2,7 = (−113n2 + 17n + 487)/(4n6 ).
• G3,3 = (217n3 − 320n2 − 50n − 107)/(4n7 (n − 1)).
• G3,4 = (65n3 − 149n2 + 350n − 745)/(2n7 (n − 1)).
• G3,5 = (121n3 − 261n2 + 303n − 1121)/(4n7 (n − 1)).
• G3,6 = (96n3 − 224n2 − 139n + 7)/(4n7 (n − 1)).
• G3,7 = (79n3 − 175n2 − 47n − 815)/(4n7 (n − 1)).
• G4,4 = (276n6 − 1994n5 + 5194n4 − 6334n3 − 2253n2 + 30185n − 21424)/(8n7 (n − 3)(n − 2)(n − 1)2 ).
• G4,5 = (164n6 − 1336n5 + 4264n4 − 5880n3 − 10885n2 + 60811n − 50788)/(8n7 (n − 3)(n − 2)(n − 1)2 ).
• G4,6 = (79n3 − 133n2 − 91n − 509)/(4n7 (n − 1)).
• G4,7 = (82n7 − 995n6 + 4661n5 − 11482n4 + 17514n3 − 8877n2 − 31931n + 31036)/(4n7 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G5,5 = (286n6 − 2010n5 + 4094n4 + 1402n3 − 22739n2 + 53857n − 31240)/(8n7 (n − 3)(n − 2)(n − 1)2 ).
• G5,6 = (79n3 − 124n2 − 119n − 140)/(4n7 (n − 1)).
• G5,7 = (82n7 − 1000n6 + 4679n5 − 10928n4 + 12554n3 + 6918n2 − 53149n + 40852)/(4n7 (n − 4)(n − 3)(n − 2)(n − 1)2 ).
• G6,6 = (96n2 − 7n − 121)/(4n7 ).
• G6,7 = (79n2 − 3n − 166)/(4n7 ).
• G7,7 = (86n2 − 13n + 218)/(4n7 ).
• Sylvester minors of D · Gred : M1 (deg 11, ALL+ at n0 = 6); M2 (deg 20, ALL+ at n0 = 6); M3 (deg 29, ALL+ at n0 = 6); M4
(deg 36, ALL+ at n0 = 6); M5 (deg 43, ALL+ at n0 = 6); M6 (deg 50, ALL+ at n0 = 6); M7 (deg 57, ALL+ at n0 = 6); M8
(deg 64, ALL+ at n0 = 6).

Block X_std (6 × 6, reduced-block denominator D = 16n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,0 = (106n2 − 85n + 1113)/(4n5 ).
• G0,1 = (−276n6 + 3448n5 − 24083n4 + 116110n3 − 319421n2 + 417742n − 193512)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,2 = (−212n6 + 3338n5 − 33639n4 + 196420n3 − 571745n2 + 755262n − 349416)/(16n6 (n − 4)(n − 3)(n − 2)(n − 1)).
• G0,3 = (−102n2 + 55n − 687)/(4n6 ).
• G0,4 = (−47n2 + 39n − 763)/(4n6 ).
• G0,5 = (−25n2 − 79)/(2n6 ).
• G1,1 = (198n4 − 1368n3 + 9871n2 − 35401n + 23050)/(8n7 (n − 3)(n − 1)).
• G1,2 = (24n4 − 1062n3 + 16459n2 − 62421n + 50650)/(8n7 (n − 3)(n − 1)).
• G1,3 = (21n2 − 22n + 153)/(2n7 ).
• G1,4 = (96n5 + 576n4 − 18631n3 + 104235n2 − 204350n + 129032)/(8n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G1,5 = (122n6 − 1108n5 + 3212n4 − 5781n3 + 21923n2 − 35366n + 6056)/(8n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G2,2 = (188n4 − 1392n3 + 10915n2 − 38865n + 25504)/(8n7 (n − 3)(n − 1)).
• G2,3 = (51n2 − 72n + 675)/(4n7 ).
• G2,4 = (112n6 − 1072n5 + 4320n4 − 15701n3 + 53513n2 − 77802n + 25688)/(8n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G2,5 = (96n5 + 576n4 − 18631n3 + 104235n2 − 204350n + 129032)/(8n7 (n − 4)(n − 3)(n − 2)(n − 1)).
• G3,3 = (121n2 + 25n + 114)/(4n7 ).
• G3,4 = (51n2 − 72n + 675)/(4n7 ).
• G3,5 = (21n2 − 22n + 153)/(2n7 ).
• G4,4 = (26n2 + 13n − 12)/(2n7 ).
• G4,5 = (−4n2 + 24n + 91)/(4n7 ).
• G5,5 = (57n2 + 58n − 433)/(4n7 ).
• Sylvester minors of D · Gred : M1 (deg 8, ALL+ at n0 = 6); M2 (deg 14, ALL+ at n0 = 6); M3 (deg 20, ALL+ at n0 = 6); M4
(deg 26, ALL+ at n0 = 6); M5 (deg 32, ALL+ at n0 = 6); M6 (deg 38, ALL+ at n0 = 6).

Block X_sym2 (1 × 1, reduced-block denominator D = 4n7 ).
• G0,0 = (58n2 − 795n + 9469)/(4n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n ≥ 7 (> 0 at n < 7)).

Block X_alt2 (1 × 1, reduced-block denominator D = 4n7 ).
• G0,0 = (26n2 + 187n − 2038)/(4n7 ).
• Sylvester minors of D · Gred : M1 (deg 2, ALL+ at n0 = 6).

20


A.4

Certificate 5U: Universal Degree-5 Upper Bound I − W5,n (n ≥ 5)

8-block certificate satisfying GX,triv w(I) = 0 identically in Q(n); Sylvester minors of X_triv are
reported for the reduced 7 × 7 principal submatrix [1 : 8].
Block S_triv (4 × 4, reduced-block denominator D = 16n6 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,0 = 1/(n).
• G0,1 = (−27n8 + 275n7 − 819n6 − 1939n5 + 23784n4 − 79460n3 + 107590n2 − 28660n − 20760)/(8n4 (n − 3)(n − 2)3 (n − 1)2 ).
• G0,2 = (50n11 − 778n10 + 4133n9 − 3387n8 − 60488n7 + 374015n6 − 1378467n5 + 3561858n4 − 6020954n3 + 5915662n2 −
2912460n + 520912)/(16n6 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,3 = (46n10 − 642n9 + 3298n8 − 7207n7 + 6743n6 − 4056n5 − 121059n4 + 835565n3 − 1778138n2 + 1326002n −
260456)/(16n6 (n − 4)(n − 3)(n − 2)3 (n − 1)2 ).
• G1,1 = (78n3 − 472n2 + 947n − 1270)/(4n3 (n − 2)3 ).
• G1,2 = (−318n8 + 5164n7 − 35124n6 + 129555n5 − 263358n4 + 199486n3 + 249649n2 − 502646n + 56648)/(16n5 (n − 4)(n −
3)(n − 2)4 (n − 1)).
• G1,3 = (−147n9 + 2487n8 − 17821n7 + 74012n6 − 215241n5 + 498038n4 − 882616n3 + 976752n2 − 463356n + 27888)/(8n5 (n −
4)(n − 3)(n − 2)4 (n − 1)2 ).
• G2,2 = (95n5 − 678n4 + 1810n3 − 3304n2 + 210n + 6516)/(4n6 (n − 2)3 (n − 1)).
• G2,3 = (85n5 − 613n4 + 1612n3 − 2906n2 + 1317n + 1642)/(4n6 (n − 2)3 (n − 1)).
• G3,3 = (89n9 − 1481n8 + 10252n7 − 38848n6 + 90209n5 − 143962n4 + 218502n3 − 423487n2 + 626742n − 338024)/(4n6 (n −
4)(n − 3)(n − 2)4 (n − 1)2 ).
• Sylvester minors of D · Gred : M1 (deg 13, ALL+ at n0 = 5); M2 (deg 24, ALL+ at n0 = 5); M3 (deg 33, ALL+ at n0 = 5); M4
(deg 42, ALL+ at n0 = 5).

Block S_std (4 × 4, reduced-block denominator D = 16n6 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,0 = (108n8 − 1340n7 + 6363n6 − 16248n5 + 34970n4 − 112373n3 + 364382n2 − 571138n + 260456)/(8n5 (n − 4)(n −
3)(n − 2)3 (n − 1)).
• G0,1 = (−286n6 + 3768n5 − 20179n4 + 61322n3 − 123546n2 + 141873n − 28324)/(16n4 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G0,2 = (−180n7 +2018n6 −3737n5 −44041n4 +289070n3 −728917n2 +806671n−320876)/(16n4 (n−4)(n−3)(n−2)3 (n−1)2 ).
• G0,3 = (−74n6 + 1508n5 − 15881n4 + 95714n3 − 310402n2 + 487495n − 292988)/(16n4 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G1,1 = (106n3 − 655n2 + 2416n − 6516)/(4n5 (n − 2)3 ).
• G1,2 = (53n3 − 177n2 − 771n + 2371)/(4n5 (n − 2)3 ).
• G1,3 = (33n3 − 290n2 + 1657n − 4013)/(4n5 (n − 2)3 ).
• G2,2 = (104n8 − 1074n7 − 976n6 + 60177n5 − 342434n4 + 858962n3 − 949221n2 + 197442n + 211656)/(8n6 (n − 4)(n −
3)(n − 2)4 (n − 1)).
• G2,3 = (10n8 − 272n7 + 3568n6 − 23049n5 + 67562n4 − 43990n3 − 183815n2 + 357038n − 211656)/(8n6 (n − 4)(n − 3)(n −
2)4 (n − 1)).
• G3,3 = (110n8 − 1782n7 + 12572n6 − 49421n5 + 110520n4 − 130820n3 + 117271n2 − 235470n + 211656)/(8n6 (n − 4)(n −
3)(n − 2)4 (n − 1)).
• Sylvester minors of D · Gred : M1 (deg 11, ALL+ at n0 = 5); M2 (deg 20, ALL+ at n0 = 5); M3 (deg 29, ALL+ at n0 = 5); M4
(deg 38, ALL+ at n0 = 5).

Block S_sym2 (1 × 1, reduced-block denominator D = 4n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G0,0 = (40n6 − 1113n5 + 15538n4 − 107305n3 + 366458n2 − 571954n + 298344)/(4n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• Sylvester minors of D · Gred : M1 (deg 6, ALL+ at n0 = 5).

Block S_alt2 (1 × 1, reduced-block denominator D = 4n5 (n − 2)3 ).
• G0,0 = (26n3 + 166n2 − 3241n + 8819)/(4n5 (n − 2)3 ).
• Sylvester minors of D · Gred : M1 (deg 3, ALL+ at n0 = 5).

Block X_triv (8 × 8, reduced-block denominator D = 16n5 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,0 = (31n8 − 319n7 + 1015n6 + 1487n5 − 23216n4 + 79092n3 − 107494n2 + 28660n + 20760)/(4n3 (n − 3)(n − 2)3 (n − 1)2 ).
• G0,1 = (−368n10 + 6084n9 − 41064n8 + 141467n7 − 221191n6 − 154258n5 + 1527779n4 − 3287731n3 + 3392170n2 −
1498824n + 135744)/(16n4 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,2 = (−128n8 + 1804n7 − 9789n6 + 23958n5 − 11746n4 − 89394n3 + 272160n2 − 351025n + 164164)/(8n4 (n − 4)(n −
3)(n − 2)3 (n − 1)).
• G0,3 = (256n8 − 2982n7 + 13014n6 − 21359n5 − 26472n4 + 171298n3 − 265149n2 + 176126n − 116976)/(16n5 (n − 3)(n −
2)4 (n − 1)).
• G0,4 = (220n10 − 3306n9 + 16760n8 − 13547n7 − 192425n6 + 897500n5 − 2134737n4 + 3832317n3 − 5440918n2 + 4547872n −
1509728)/(16n5 (n − 4)(n − 3)(n − 2)4 (n − 1)2 ).
• G0,5 = (31n9 − 518n8 + 3407n7 − 9891n6 + 928n5 + 88381n4 − 323413n3 + 646779n2 − 776306n + 377432)/(4n5 (n − 4)(n −
3)(n − 2)4 (n − 1)).

21


• G0,6 = (74n9 − 1280n8 + 9580n7 − 41139n6 + 111863n5 − 194738n4 + 194018n3 − 32830n2 − 188448n + 233952)/(8n5 (n −
4)(n − 3)(n − 2)4 (n − 1)).
• G0,7 = (33n9 − 552n8 + 3863n7 − 15028n6 + 36538n5 − 51116n4 − 24825n3 + 327695n2 − 647234n + 377432)/(4n5 (n −
4)(n − 3)(n − 2)4 (n − 1)).
• G1,1 = (662n7 −10018n6 +63679n5 −231531n4 +553660n3 −877865n2 +779289n−277972)/(8n3 (n−4)(n−3)(n−2)3 (n−1)2 ).
• G1,2 = (208n3 − 1314n2 + 2335n − 2042)/(4n3 (n − 2)3 ).
• G1,3 = (−1006n6 + 12474n5 − 66829n4 + 213792n3 − 430446n2 + 461481n − 154414)/(16n4 (n − 3)(n − 2)4 (n − 1)).
• G1,4 = (−748n7 +10630n6 −55765n5 +122419n4 −50158n3 −199221n2 +220895n−48044)/(16n4 (n−4)(n−3)(n−2)3 (n−1)2 ).
• G1,5 = (−150n3 + 1134n2 − 3826n + 7265)/(4n4 (n − 2)3 ).
• G1,6 = (−254n7 +4364n6 −31829n5 +130813n4 −334698n3 +532570n2 −460350n+124120)/(8n4 (n−4)(n−3)(n−2)4 (n−1)).
• G1,7 = (−116n3 + 798n2 − 1699n + 1915)/(4n4 (n − 2)3 ).
• G2,2 = (182n3 − 1098n2 + 1875n − 1764)/(4n3 (n − 2)3 ).
• G2,3 = (−149n3 + 982n2 − 2037n + 2622)/(4n4 (n − 2)3 ).
• G2,4 = (−288n7 +4133n6 −22008n5 +47762n4 −2112n3 −173744n2 +291985n−145732)/(8n4 (n−4)(n−3)(n−2)3 (n−1)2 ).
• G2,5 = (−120n3 + 744n2 − 1331n + 1495)/(4n4 (n − 2)3 ).
• G2,6 = (−122n3 + 793n2 − 1943n + 3405)/(4n4 (n − 2)3 ).
• G2,7 = (−118n3 + 714n2 − 1267n + 1523)/(4n4 (n − 2)3 ).
• G3,3 = (201n4 − 1545n3 + 5642n2 − 15307n + 15658)/(4n5 (n − 2)3 (n − 1)).
• G3,4 = (138n4 − 929n3 + 1571n2 − 1117n + 1474)/(4n5 (n − 2)3 (n − 1)).
• G3,5 = (118n4 − 1022n3 + 4112n2 − 9929n + 7858)/(4n5 (n − 2)3 (n − 1)).
• G3,6 = (95n4 − 784n3 + 2571n2 − 6375n + 9142)/(4n5 (n − 2)3 (n − 1)).
• G3,7 = (85n4 − 699n3 + 2165n2 − 4259n + 3845)/(4n5 (n − 2)3 (n − 1)).
• G4,4 = (282n7 − 3136n6 + 9910n5 + 13537n4 − 163392n3 + 431872n2 − 511463n + 210850)/(8n5 (n − 3)(n − 2)4 (n − 1)2 ).
• G4,5 = (188n7 − 2716n6 + 16842n5 − 55509n4 + 80018n3 + 49606n2 − 285339n + 208450)/(8n5 (n − 3)(n − 2)4 (n − 1)2 ).
• G4,6 = (85n4 − 666n3 + 1875n2 − 2602n − 168)/(4n5 (n − 2)3 (n − 1)).
• G4,7 = (89n8 − 1538n7 + 11042n6 − 41844n5 + 81011n4 − 24197n3 − 237379n2 + 463112n − 250288)/(4n5 (n − 4)(n − 3)(n −
2)4 (n − 1)2 ).
• G5,5 = (288n7 − 3832n6 + 22090n5 − 74437n4 + 156862n3 − 182802n2 + 75897n − 5606)/(8n5 (n − 3)(n − 2)4 (n − 1)2 ).
• G5,6 = (85n4 − 646n3 + 1988n2 − 5030n + 6216)/(4n5 (n − 2)3 (n − 1)).
• G5,7 = (89n8 − 1541n7 + 11396n6 − 48618n5 + 135810n4 − 250674n3 + 257512n2 − 70134n − 33832)/(4n5 (n − 4)(n − 3)(n −
2)4 (n − 1)2 ).
• G6,6 = (95n3 − 583n2 + 1333n − 2626)/(4n5 (n − 2)3 ).
• G6,7 = (85n3 − 528n2 + 1170n − 2203)/(4n5 (n − 2)3 ).
• G7,7 = (85n3 − 502n2 + 846n − 1123)/(4n5 (n − 2)3 ).
• Sylvester minors of D · Gred : M1 (deg 10, ALL+ at n0 = 5); M2 (deg 20, ALL+ at n0 = 5); M3 (deg 28, ALL+ at n0 = 5); M4
(deg 36, ALL+ at n0 = 5); M5 (deg 44, ALL+ at n0 = 5); M6 (deg 52, ALL+ at n0 = 5); M7 (deg 60, ALL+ at n0 = 5).

Block X_std (6 × 6, reduced-block denominator D = 16n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G0,0 = (95n8 − 1484n7 + 11914n6 − 64671n5 + 226526n4 − 471248n3 + 583233n2 − 414641n + 130228)/(4n5 (n − 4)(n −
3)(n − 2)3 (n − 1)).
• G0,1 = (−250n6 + 4291n5 − 37867n4 + 205352n3 − 634979n2 + 956489n − 493044)/(16n4 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G0,2 = (−206n6 + 3427n5 − 30149n4 + 168474n3 − 541229n2 + 840711n − 441036)/(16n4 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G0,3 = (−89n3 + 553n2 − 2043n + 5357)/(4n4 (n − 2)3 ).
• G0,4 = (−48n3 + 205n2 − 82n + 768)/(4n4 (n − 2)3 ).
• G0,5 = (−46n3 + 416n2 − 2399n + 6261)/(4n4 (n − 2)3 ).
• G1,1 = (176n5 − 2079n4 + 13670n3 − 54958n2 + 104745n − 50014)/(8n5 (n − 3)(n − 2)3 (n − 1)).
• G1,2 = (24n5 − 1241n4 + 18704n3 − 104546n2 + 234067n − 158548)/(8n5 (n − 3)(n − 2)3 (n − 1)).
• G1,3 = (33n3 − 290n2 + 1657n − 4013)/(4n5 (n − 2)3 ).
• G1,4 = (10n6 − 266n5 + 4055n4 − 34468n3 + 151670n2 − 316409n + 230020)/(8n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G1,5 = (110n6 − 1628n5 + 10523n4 − 39922n3 + 92242n2 − 103493n + 7540)/(8n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G2,2 = (170n5 − 1407n4 + 4202n3 − 7544n2 + 12019n + 4100)/(8n5 (n − 3)(n − 2)3 (n − 1)).
• G2,3 = (53n3 − 177n2 − 771n + 2371)/(4n5 (n − 2)3 ).
• G2,4 = (104n6 − 932n5 − 1633n4 + 45364n3 − 190140n2 + 321525n − 208916)/(8n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G2,5 = (10n6 − 266n5 + 4055n4 − 34468n3 + 151670n2 − 316409n + 230020)/(8n5 (n − 4)(n − 3)(n − 2)3 (n − 1)).
• G3,3 = (106n3 − 655n2 + 2416n − 6516)/(4n5 (n − 2)3 ).
• G3,4 = (53n3 − 177n2 − 771n + 2371)/(4n5 (n − 2)3 ).
• G3,5 = (33n3 − 290n2 + 1657n − 4013)/(4n5 (n − 2)3 ).
• G4,4 = (56n3 − 5n2 − 2405n + 8439)/(4n5 (n − 2)3 ).
• G4,5 = (9n3 − 74n2 + 796n − 1031)/(4n5 (n − 2)3 ).
• G5,5 = (59n3 − 329n2 + 1024n − 580)/(4n5 (n − 2)3 ).
• Sylvester minors of D · Gred : M1 (deg 8, ALL+ at n0 = 5); M2 (deg 14, ALL+ at n0 = 5); M3 (deg 20, ALL+ at n0 = 5); M4
(deg 26, ALL+ at n ≥ 6 (> 0 at n < 6)); M5 (deg 32, ALL+ at n ≥ 6 (> 0 at n < 6)); M6 (deg 38, ALL+ at n ≥ 6 (> 0 at
n < 6)).

Block X_sym2 (1 × 1, reduced-block denominator D = 4n5 (n − 2)3 ).
• G0,0 = (32n3 − 825n2 + 8298n − 24862)/(4n5 (n − 2)3 ).
• Sylvester minors of D · Gred : M1 (deg 3, ALL+ at n ≥ 9 (> 0 at n < 9)).

22


Block X_alt2 (1 × 1, reduced-block denominator D = 4n5 (n − 2)3 ).
• G0,0 = (26n3 + 166n2 − 3241n + 8819)/(4n5 (n − 2)3 ).
• Sylvester minors of D · Gred : M1 (deg 3, ALL+ at n0 = 5).

23
