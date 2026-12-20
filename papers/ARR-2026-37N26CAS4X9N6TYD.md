# All-Dimension Indefinite-Hermitian Trace Inequalities for the Refined Bessis-Moussa-Villani Conjecture: Unconditional Resolution of Open Cases E_{3,4}, E_{4,4}, L_{3,4}, L_{4,3}, and L_{4,4} via Weighted Matrix-Trace Sum-of-Squares

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/](https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/ARR-2026-37N26CAS4X9N6TYD-v1.pdf](https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/ARR-2026-37N26CAS4X9N6TYD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-37N26CAS4X9N6TYD` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Information, Optimization
- **Keywords:** Bessis-Moussa-Villani conjecture, Open Quantum Problem 40, Trace inequalities, Golden-Thompson inequality, Araki-Lieb-Thirring inequality, Sum of squares, Semidefinite programming, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.32/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202637n26cas4x9n6tyd.v1](https://n2t.net/ark:/77985/a1arr202637n26cas4x9n6tyd.v1)

## How to Cite

> Lluis Eriksson (2026). All-Dimension Indefinite-Hermitian Trace Inequalities for the Refined Bessis-Moussa-Villani Conjecture: Unconditional Resolution of Open Cases E_{3,4}, E_{4,4}, L_{3,4}, L_{4,3}, and L_{4,4} via Weighted Matrix-Trace Sum-of-Squares. AIRR.SCIENCE, ARR-2026-37N26CAS4X9N6TYD (v1). https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/

```bibtex
@article{arr_2026_37n26cas4x9n6tyd,
  author  = {Lluis Eriksson},
  title   = {{All-Dimension Indefinite-Hermitian Trace Inequalities for the Refined Bessis-Moussa-Villani Conjecture: Unconditional Resolution of Open Cases E_{3,4}, E_{4,4}, L_{3,4}, L_{4,3}, and L_{4,4} via Weighted Matrix-Trace Sum-of-Squares}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-37N26CAS4X9N6TYD (v1)},
  url     = {https://airr.science/papers/ARR-2026-37N26CAS4X9N6TYD/},
}
```

## Abstract

Let A_{n,m}(A,B):= binom(n+m, m)^{-1} Tr S_{n+m,m}(A,B) denote the average trace of all words containing n letters A and m letters B. Problem 40 of the Open Quantum Problems collection asks whether the refined Bessis-Moussa-Villani lower bound A_{n,m}(e^alpha, e^beta) >= Tr e^{n alpha + m beta} (L_{n,m}) holds for all Hermitian d x d matrices alpha, beta and all d >= 1, while its strengthened form A_{n,m}(A,B) >= Tr((A^{n/m} B)^m) (E_{n,m}) for A, B >= 0 implies L_{n,m} via the Araki-Lieb-Thirring inequality. In October 2026, Hagele (arXiv:2611.00129) proved L_{n,m} for min(n,m) <= 2 (all d), d <= 2, and d = 3 with n + m <= 7, leaving E_{3,4} open for all d >= 3 (L_{3,4} <=> L_{4,3} open for d >= 4) and (4,4) open even in dimension d = 3. We resolve the open cases E_{3,4}, E_{4,4}, L_{3,4}, L_{4,3}, and L_{4,4} unconditionally in every dimension d >= 1. For even m = 2k, our Even-m Weighted Matrix-Trace Sum-of-Squares Principle factorizes D_4-symmetrized 4-cycle traces across opposite vertices into Hermitian norms squared valid for all d >= 1 and arbitrary indefinite Hermitian B = B^*, yielding exact rational strictly positive-definite block-Gram certificates (23 blocks, lambda_min > 10^{-3}, all printed in full including Appendix A for E_{3,4}) for E_{1,4}^{Herm}, E_{2,4}^{Herm}, E_{3,4}^{Herm}, and E_{4,4}^{Herm}, as well as direct all-dimension proofs of E_{n,2}^{Herm} and E_{1,2k}^{Herm}. For odd m = 3 and B >= 0, we prove a Schur-Slice Reduction Principle, illustrate it via a one-line Cauchy-Schur proof of E_{1,3}, derive an exact rational kernel decomposition of 30 Delta_{3,3} with a closed-form Bochner z -> 0^+ positivity proof, and establish an elementary Cauchy-Taylor obstruction on D(2, 9/4) ruling out complex right-half-plane RKHS certification for Q_1^{d1_5}. All polynomial identities, exact LDL^T pivots, and all-dimension integer/Gaussian-integer trace theorems are verified by an AST-audited zero-float pure-stdlib Python verifier and a standalone Init-only Lean 4.36.0 formalization (0 sorryAx, 0 Lean.ofReduceBool, -DwarningAsError=true).

## Full Text

AIRR.SCIENCE · ARR-2026-37N26CAS4X9N6TYD v1 [Mathematics] 10 Dec 2026

All-Dimension Indefinite-Hermitian Trace Inequalities
for the Refined Bessis–Moussa–Villani Conjecture:
Unconditional Resolution of Open Cases E3,4, E4,4, L3,4,
L4,3, and L4,4 via Weighted Matrix-Trace
Sum-of-Squares
Lluis Eriksson
Eriksson Lab — Independent Mathematical Research

December 2026

Abstract
n+m −1
Tr Sn+m,m (A, B) denote the average trace of all words containing
m

Let An,m (A, B) :=
n letters A and m letters B. Problem 40 of the Open Quantum Problems collection asks whether
the refined Bessis–Moussa–Villani lower bound An,m (eα , eβ ) ≥ Tr enα+mβ (Ln,m ) holds for
all Hermitian d × d matrices α, β and all d ≥ 1, while its strengthened form An,m (A, B) ≥
Tr (An/m B)m (En,m ) for A, B ⪰ 0 implies Ln,m via the Araki–Lieb–Thirring inequality. In
October 2026, Hägele (arXiv:2611.00129) proved Ln,m for min(n, m) ≤ 2 (all d), d ≤ 2, and
d = 3 with n + m ≤ 7, leaving E3,4 open for all d ≥ 3 (L3,4 ⇔ L4,3 open for d ≥ 4) and (4, 4)
open even in dimension d = 3.
We resolve the open cases E3,4 , E4,4 , L3,4 , L4,3 , and L4,4 unconditionally in every dimension
d ≥ 1. For even m = 2k, our method reveals that En,2k extends without positivity hypotheses
on B to arbitrary indefinite Hermitian matrices B = B ∗ (whereas for odd m, the sign reversal
B 7→ −B negates both sides trivially, and even imposing Tr(B 3 ) > 0 fails at d = 2). Specifically:
1. We establish the Even-m Weighted Matrix-Trace Sum-of-Squares Principle, factorizing 4-cycle
traces across opposite vertices (i, k) into non-negative Hermitian norms squared valid in all
Herm
dimensions d ≥ 1 and for all B = B ∗ , and prove the infinite families En,2
(∀n, d ≥ 1) and
Herm
E1,2k (∀k, d ≥ 1) directly.
2. Using Newton-boundary facial reduction, we construct strictly interior exact-Q block-diagonal
Herm
Herm
Herm
Herm
positive-definite Gram certificates (λmin > 10−3 ) proving E1,4
, E2,4
, E3,4
, and E4,4
∗
for all d ≥ 1, all A ⪰ 0, and all Hermitian B = B , with all four certificates printed in full
(Section 3.3 and Appendix A). By Araki–Lieb–Thirring and An,m (A, B) = Am,n (B, A), this
resolves Open Quantum Problem 40 for (3, 4), (4, 3), and (4, 4) in every dimension d ≥ 1.
3. For odd m = 3 and B ⪰ 0, we establish a Schur-Slice Reduction Principle, illustrate it via
an elementary one-line Cauchy–Schur proof of the known inequality E1,3 , derive an exact
rational kernel decomposition of 30∆3,3 (x, y, z) with a closed-form Bochner positivity proof
in the z → 0+ limit, and establish an elementary Cauchy–Taylor obstruction on D(2, 9/4)
showing that this specific z = 1 kernel Qd1_5
(z, w̄) cannot extend to a positive semidefinite
1
kernel on the right half-plane Re(z) > 0.
Every polynomial identity, strict LDL⊤ positivity certificate, and all-dimension matrix trace
theorem is dually certified by an AST-audited zero-float pure-stdlib exact-Q Python verifier
and a standalone Init-only Lean 4.36.0 formalization (0 sorryAx, 0 Lean.ofReduceBool,
-DwarningAsError=true).


1

Introduction and 2026 State of the Art

In 1975, Bessis, Moussa, and Villani (BMV) conjectured that for any Hermitian d × d matrix H
and any positive semidefinite matrix V ⪰ 0, the partition function t 7→ Tr eH−tV is the Laplace
1


transform of a positive measure on R [3]. Lieb and Seiringer [12] proved that this conjecture is
equivalent to the non-negativityof Tr Sp,m (A, B) for all A, B ⪰ 0 and all integers 0 ≤ m ≤ p, where
p
Sp,m (A, B) is the sum of all m
matrix words of length p with m factors B and p − m factors A.
After a sequence of partial results [8, 10, 11], Stahl proved the BMV conjecture in full generality in
2013 [15].
Motivated by the Golden–Thompson inequality Tr eα+β ≤ Tr(eα eβ ) [7, 16], Hägele proposed a
quantitative refinement, recorded as Problem 40 of the Open Quantum Problems collection [14].
Setting
!−1
n+m
An,m (A, B) :=
Tr Sn+m,m (A, B),
(1)
m
Problem 40 originally asked whether, for all Hermitian d × d matrices α, β and all n, m ≥ 1,
Tr enα+mβ ≤ An,m (eα , eβ ) ≤ Tr(enα emβ ).

(2)

The upper bound in (2) was disproved in 2026 by Cha and Lee [5] (see also Dinh [6]), who exhibited
explicit 3 × 3 counterexamples at (n, m) = (5, 5). By contrast, the lower bound
An,m (eα , eβ ) ≥ Tr enα+mβ

(Ln,m )

remains open in general and interpolates directly between Golden–Thompson (n = m = 1) and
Stahl’s theorem. Note that An,m (A, B) = Am,n (B, A), so (Ln,m ) is symmetric: Ln,m ⇐⇒ Lm,n .
All known proofs of (Ln,m ) beyond n = m = 1 proceed through the stronger algebraic inequality
for positive semidefinite matrices A, B ⪰ 0:
An,m (A, B) ≥ Tr (An/m B)m ,


(En,m )

which implies (Ln,m ) for A = eα , B = eβ by the Araki–Lieb–Thirring inequality [1, 13] and the Lie–
Trotter formula (see [9, Lemma 2]). Crucially, while Ln,m is symmetric in (n, m), the strengthened
inequality En,m is not symmetric in (n, m).
Exact October 2026 Frontier. In October 2026, Hägele [9] established the sharpest prior
results on (Ln,m ) and (En,m ):
• En,m holds for 1 ≤ m ≤ 2 (all d, n ≥ 1), for d ≤ 2 (all n, m ≥ 1), and for d = 3, m = 3, n ∈ {3, 4}.
• Consequently, Ln,m holds for min(n, m) ≤ 2 (all d), for d ≤ 2 (all n, m), and for d = 3 with
n + m ≤ 7 (covering {n, m} = {3, 3} and {3, 4} only in dimension d = 3).
Hägele’s proof for m = 3, d = 3 exploits the fact that a 3 × 3 matrix has only one index triangle
(1, 2, 3) whose cyclic weight B12 B23 B31 can be non-positive, allowing a single AM–GM pairing
followed by a two-variable Bernstein-box verification. That mechanism is intrinsically locked to
d = 3 and B ⪰ 0. Consequently, as of October 2026:
• E3,4 was open for all d ≥ 3, and L3,4 ⇔ L4,3 was open for all d ≥ 4;
• E4,4 and L4,4 (at n + m = 8) were open for all d ≥ 3 — the first case of Open Quantum
Problem 40 not covered even for 3 × 3 matrices;
• E3,3 and L3,3 remained open for d ≥ 4.
Main Contributions. In this paper we introduce a dimension-independent algebraic positivity
principle — the Weighted Matrix-Trace Sum-of-Squares Principle — that completely bypasses 3 × 3
triangle combinatorics. Rather than bounding individual matrix entries Bij by AM–GM, we exploit
the 4-cycle dihedral symmetry D4 and group opposite vertices (i, k) of the cycle (i, j, k, ℓ) so that the
P
2
summation over (j, ℓ) collapses into an exact Hermitian norm squared
j Bij Bjk F (ai , aj , ak ) ≥ 0
in every dimension d ≥ 1. Remarkably, this factorization never uses B ⪰ 0: it requires only
Hermiticity B = B ∗ . Table 1 and Figure 1 summarize our results.

2


(a) Strengthened Conjecture En, m (and En,Herm
m )
6

open

open

open

open

open

open

6

prior
∀d

prior
∀d

open
d≥3

open
d≥3

open
d≥3

open
d≥3

open

open

open

open

open

5

prior
∀d

prior
∀d

open
d≥3

open
d≥3

open
d≥3

open
d≥3

open

open

4

prior
∀d

prior
∀d

open
d≥3

open
d≥3

3

prior
∀d

prior
∀d

Häg.
d≤3

open
d≥3

open
d≥3

NEW!
∀d

NEW!
∀d

(was d ≥ 4)

(was d ≥ 3)

NEW!

NEW!

Herm

Herm

∀d, B *

∀d, B *

3

Schur
∀d

open
d≥3

Häg.
d≤3

Häg.
d≤3

open

open

2

Herm
∀d

Herm
∀d

Herm
∀d

Herm
∀d

Herm
∀d

Herm
∀d

2

prior
∀d

prior
∀d

prior
∀d

prior
∀d

prior
∀d

prior
∀d

1

triv.

triv.

triv.

triv.

triv.

triv.

1

prior
∀d

prior
∀d

prior
∀d

prior
∀d

prior
∀d

prior
∀d

1

2

3

4

5

6

3

4

5

6

4

SOS

SOS

Degree n in A

Degree m in e β

Degree m in B

5

LT

Herm

(b) Open Quantum Problem #40 Lower Bound Ln, m

Herm
New all-d resolution (E3,Herm
4 , E4, 4 )

New all-d B = B * extension

1

Hägele (2026), d ≤ 3 only

New all-d resolution (L3, 4 , L4, 3 , L4, 4 )

2

NEW!
∀d
(was d ≥ 4)

Prior ∀d (B ≽ 0)
Open

Degree n in e α

Figure 1: The 2026 frontier for (a) Hägele’s strengthened conjecture En,m (and its indefiniteHerm ) and (b) Open Quantum Problem 40 lower bound L
Hermitian strengthening En,m
n,m .
Herm
Herm
Our Weighted Matrix-Trace SOS certificates resolve the open cases E3,4 , E4,4 and hence
L3,4 , L4,3 , L4,4 unconditionally in every dimension d ≥ 1, including the first d = 3 open case (4, 4).
Table 1: Summary of unconditional all-dimension (d ≥ 1) theorems and obstructions proved in this
work.
Result

Scope

Hypotheses on A, B

Method & Certification

Herm
En,2
(Thm. 2.1(b))
Herm
E1,2k
(Thm. 2.1(b))
Herm
Herm
E1,4
, E2,4
(Thm. 3.1)
Herm
E3,4
(OPEN ∀d ≥ 3)
Herm
E4,4 (OPEN ∀d ≥ 3)
L3,4 , L4,3 , L4,4 (OQP #40)
Odd-m Example (Thm. 2.1(c))
E1,3 Illustration (Thm. 4.1(b))
Qd1_5
Obstruction (Thm. 4.1(c))
1

All n ≥ 1, all d ≥ 1
All k ≥ 1, all d ≥ 1
All d ≥ 1
All d ≥ 1
All d ≥ 1
All d ≥ 1
d = 2, (n, m) = (3, 3)
All d ≥ 1 (known via ALT)
Specific E3,3 kernel

A ⪰ 0, B = B ∗
A ⪰ 0, B = B ∗
A ⪰ 0, B = B ∗
A ⪰ 0, B = B ∗
A ⪰ 0, B = B ∗
α = α∗ , β = β ∗
A ≻ 0, B = B ∗ (Tr B 3 > 0)
A ⪰ 0, B ⪰ 0
z → 0+ vs. z = 1

Pair-squaring; Lean 4 (hagele_En2_herm_all_dim)
Polar decomp. + Schatten Hölder + ALT
4 blocks / 5 sq, L = 32; Exact-Q + Lean 4
8 blocks / 30 sq, L = 24576; Exact-Q + Lean 4
7 blocks / 17 sq, L = 2048; Exact-Q + Lean 4
Corollary of Thm. 3.1 + ALT + symmetry
Failure persists under Tr B 3 > 0 (−27 < 0); Lean 4
1-line Cauchy–Schur proof; Lean 4
Exact Bochner > 0; Aronszajn D(2, 9/4) no-go

2

The Weighted Matrix-Trace SOS Principle and Indefinite-Hermitian
Extensions

We first recall the exact composition representation of An,m (A, B) (see [9, Lemma
3]). Let
n+m−1
m
Cn,m := {c = (c1 , . . . , cm ) ∈ N0 : c1 + · · · + cm = n}, which has cardinality m−1 . By cyclicity
of the trace,
!−1
X
n+m−1
An,m (A, B) =
Tr(BAc1 BAc2 · · · BAcm ).
(3)
m−1
c∈C
n,m

If A ⪰ 0 is unitarily diagonalized as A = U diag(λ1 , . . . , λd )U ∗ with λi ≥ 0, replacing B by U ∗ BU
preserves both Hermiticity (B = B ∗ ) and positive semidefiniteness (B ⪰ 0) as well as every trace in
1/p
n/m
n/ gcd(n,m)
(3) and Tr((An/m B)m ). Setting ai := λi ≥ 0 (where p = m/ gcd(n, m) so that λi
= ai
is an integer power of ai ), we have for m = 4:
d

X
n+3 
n/4
4
An,4 (A, B) − Tr (A B)
=
Bij Bjk Bkℓ Bℓi ∆n,4 (ai , aj , ak , aℓ ),
3
i,j,k,ℓ=1

!

(4)

where the homogeneous symmetric polynomial ∆n,4 is given by
n+3
∆n,4 (x, y, z, w) := hn (x , y , z , w ) −
(xyzw)np/4 ,
3
!

p

p

p

3

p

(5)


with hn (u1 , u2 , u3 , u4 ) := c1 +c2 +c3 +c4 =n uc11 uc22 uc33 uc44 the complete homogeneous symmetric polynomial of degree n, and p = 4 for odd n (n = 1, 3), p = 2 for n ≡ 2 (mod 4) (n = 2) or n = 4
(taking p = 2 for n = 4 gives λi = a2i , so ∆4,4 (x, y, z, w) = h4 (x2 , y 2 , z 2 , w2 ) − 35(xyzw)2 of degree
8, which is already even in all four variables and reduces the Gram problem size drastically).
Let D4 denote the dihedral group of order 8 acting on (x, y, z, w) by the four cyclic rotations
(x, y, z, w), (y, z, w, x), (z, w, x, y), (w, x, y, z) and four reflections (x, w, z, y), (w, z, y, x), (z, y, x, w),
(y, x, w, z). For any P : R4 → R, define its D4 -symmetrization
P

(D4 P )(x, y, z, w) :=

X

(6)


P σ(x, y, z, w) .

σ∈D4

Theorem 2.1 (Even-m Weighted Matrix-Trace SOS Principle and Indefinite-Hermitian Extensions).
Let d ≥ 1 be any integer, A ⪰ 0 a positive semidefinite d × d matrix, and B = B ∗ ∈ Md (C) an
arbitrary (possibly indefinite) Hermitian matrix.
(a) Weighted 4-Cycle Matrix-Trace SOS Principle. Let A = diag(ap1 , . . . , apd ) with ai ≥ 0.
For any exponents r, s ∈ N0 , any scalar C ≥ 0, and any real polynomial F ∈ R[x, y, z],
Re

d
X

Bij Bjk Bkℓ Bℓi D4 C xr z s F (x, y, z)F (x, w, z) (ai , aj , ak , aℓ )


i,j,k,ℓ=1
d
X

= 8C

ari ask

d
X

Bij Bjk F (ai , aj , ak )

2

≥ 0. (7)

j=1

i,k=1

rt st
Consequently, if M > 0 and K
t=1 D4 [Ct x z Ft (x, y, z)Ft (x, w, z)] = M ∆n,4 (x, y, z, w) identiHerm
cally in R[x, y, z, w] with Ct ≥ 0, then En,4 holds for all d ≥ 1, all A ⪰ 0, and all Hermitian
B = B∗:

Herm )
An,4 (A, B) ≥ Tr (An/4 B)4 .
(En,4

P

(b) Infinite Indefinite-Hermitian Families (m = 2 and n = 1, m = 2k). For every d ≥ 1,
every A ⪰ 0, and every indefinite Hermitian B = B ∗ :
An,2 (A, B) ≥ Tr (An/2 B)2


A1,2k (A, B) ≥ Tr (A1/(2k) B)

2k 

for all n ≥ 1

Herm
(En,2
),

(8)

for all k ≥ 1

Herm
(E1,2k
).

(9)

(c) Failure for Odd m Even Under Tr(B 3 ) > 0 (d = 2). For odd m, replacing B 7→ −B negates
both sides of (En,m ) and trivially reverses any strict inequality, so an indefinite-Hermitian
strengthening can only hold for even m. Even restricting to indefinite Hermitian matrices with
Herm : taking A = diag(1, 4) ≻ 0
positive trace normalization Tr(B 3 ) > 0 does not salvage E3,3

1 , one has Tr(B 3 ) = 10 > 0 yet
and the real symmetric matrix B = 21 −1
10 A3,3 (A, B) − Tr((AB)3 ) = −27 < 0.


(10)

Proof. Part (a). For any function P : R4 → R, set T (P ) := di,j,k,ℓ=1 Bij Bjk Bkℓ Bℓi P (ai , aj , ak , aℓ ).
Cyclic relabeling (i, j, k, ℓ) 7→ (j, k, ℓ, i) leaves the product Bij Bjk Bkℓ Bℓi unchanged, so T (P ◦ ρ) =
T (P ) for every cyclic rotation ρ ∈ C4 ⊂ D4 . For the reversal τ (x, y, z, w) = (x, w, z, y), Hermiticity
B = B ∗ gives
P

T (P ) =

X

Bij Bjk Bkℓ Bℓi P (ai , aj , ak , aℓ ) =

i,j,k,ℓ

X

Biℓ Bℓk Bkj Bji P (ai , aj , ak , aℓ ) = T (P ◦ τ )

i,j,k,ℓ

upon swapping the dummy indices j ↔ ℓ. Hence Re T (P ◦ τ ) = Re T (P ) = Re T (P ). Combining
the four rotations with τ , every σ ∈ D4 satisfies Re T (P ◦σ) = Re T (P ), and therefore Re T (D4 P ) =
8 Re T (P ).
4


Now take P (x, y, z, w) = C xr z s F (x, y, z)F (x, w, z). Since Bkℓ Bℓi = Biℓ Bℓk by Hermiticity and
F is real-valued, factoring the inner sums over j and ℓ yields
T (P ) = C

d
X

ari ask

d
X
j=1

i,k=1

=C
=C

d
X

d
X

Bij Bjk F (ai , aj , ak )

ari ask

d
X

i,k=1

j=1

d
X

d
X

ari ask


Bkℓ Bℓi F (ai , aℓ , ak )

ℓ=1
d
X

Bij Bjk F (ai , aj , ak )


Biℓ Bℓk F (ai , aℓ , ak )

ℓ=1

Bij Bjk F (ai , aj , ak )

2

≥ 0,

j=1

i,k=1

which is real and non-negative because C ≥ 0 and ai , ak ≥ 0. Multiplying by 8 gives (7).
Finally, since ∆n,4 is real-valued and D4 -invariant, T (∆n,4 ) is already real (T (∆n,4 ) = T (∆n,4 )), so
M · T (∆n,4 ) = Re T (M ∆n,4 ) ≥ 0 implies T (∆n,4 ) ≥ 0 for all d ≥ 1.
Herm , diagonalize A = diag(a2 , . . . , a2 ) with a ≥ 0. Using B B = |B |2 ≥ 0,
Part (b). For En,2
i
ij ji
ij
1
d
d
X

(n + 1) An,2 (A, B) − Tr((An/2 B)2 ) =


|Bij |2

n
X

2(n−r)

a2r
i aj


− (n + 1)ani anj .

r=0

i,j=1

Pairing r with n − r in the inner sum gives
2

n
X

2(n−r)
a2r
− (n + 1)ani anj
i aj


r=0

=

n
X

ari an−r
− an−r
arj
j
i

2

≥ 0,

r=0

proving (8) for all n, d ≥ 1 and all Hermitian B = B ∗ .
Herm , write the spectral polar factorization of Hermitian B as B = |B|1/2 S|B|1/2 , where
For E1,2k
|B| = (B 2 )1/2 ⪰ 0 and S = sgn(B) is Hermitian with operator norm ∥S∥∞ ≤ 1. Set P := A1/(4k) ⪰ 0
and X := |B|1/2 P . Then H := P BP = X ∗ SX is Hermitian, so by cyclicity of trace and Schatten
Hölder’s inequality (∥U V W ∥p ≤ ∥U ∥2p ∥V ∥∞ ∥W ∥2p for p = 2k; see [4, Chapter IV]),
∥H∥2k = ∥X ∗ SX∥2k ≤ ∥X ∗ ∥4k ∥S∥∞ ∥X∥4k ≤ ∥X∥24k = ∥X ∗ X∥2k = ∥P |B|P ∥2k .
Raising both sides
to the 2k-th power and applying the Araki–Lieb–Thirring inequality [1],

r/2
r
r/2
q
Tr (Y Z Y ) ≤ Tr (Y 1/2 ZY 1/2 )rq , with Y = A ⪰ 0, Z = |B|2k = B 2k ⪰ 0, r = 1/(2k) ∈
(0, 1], and q = 2k, we obtain
Tr (A1/(2k) B)2k


1/(4k)
= Tr(H 2k ) = ∥H∥2k
|B|A1/(4k) )2k
2k ≤ Tr (A


≤ Tr(AB 2k ) = A1,2k (A, B).
Part (c). For m = 3, n = 3, the set C3,3 has cardinality 52 = 10, consisting of 3 permutations of
(3, 0, 0), 6 permutations of (2, 1, 0), and 1 permutation of (1, 1, 1). For real symmetric B, cyclicity
and transposition give equal traces for all 6 permutations of (2, 1, 0), whence


10 A3,3 (A, B) − Tr((AB)3 ) = 3 Tr(A3 B 3 ) + 6 Tr(A2 BAB 2 ) − 9 Tr((AB)3 ).


For A = diag(1, 4) and B =

2 1
1 −1

!

B =
2

5 1
,
1 2


, direct matrix multiplication yields
!

B =
3

11 4
,
4 −1

!

AB =

2 1
,
4 −4

!

(AB) =
3

8
16
,
64 −88

so Tr(B 3 ) = 10> 0, Tr(A3 B 3 ) = 1 · 11 + 64(−1) = −53, and Tr((AB)3 ) = 8 − 88 = −80. Likewise
2
2
2
2 1
51
A2 B = 16
−16 and AB = 4 8 give Tr(A BAB ) = 10 + 4 + 16 − 128 = −98. Therefore
10 A3,3 (A, B) − Tr((AB)3 ) = 3(−53) + 6(−98) − 9(−80) = −159 − 588 + 720 = −27 < 0.


5


Remark 2.2 (Extension from Integer Polynomials to All Real/Complex Matrices). In TheoP
rt st
rem 2.1(a), once a polynomial identity M ∆n,4 (x, y, z, w) = K
t=1 D4 [Ct x z Ft (x, y, z)Ft (x, w, z)]
is certified in the integer polynomial ring Z[x, y, z, w] with M > 0 and Ct ≥ 0, it automatically
holds identically in R[x, y, z, w] (via the canonical ring homomorphism Z ,→ R). Therefore (7)
applies directly to arbitrary real eigenvalues ai ≥ 0 and arbitrary complex Hermitian matrices
B = B ∗ ∈ Md (C) without any approximation argument. In our Lean 4 formalization (Section 5),
both the exact Z[x, y, z, w] polynomial identity and the all-dimension matrix trace inequality over
Z≥0 eigenvalues and Z[i]-Hermitian matrices are kernel-checked.

3

Herm
Herm
All-Dimension Resolutions of E1,4
–E4,4
and Open Quantum
Problem 40

3.1

Block-Symmetry and Newton-Boundary Facial Reduction

To express ∆n,4 (x, y, z, w) in the Weighted Matrix-Trace SOS cone of Theorem 2.1(a), observe
that for fixed opposite-vertex weight (r, s) ∈ {(0, 0), (1, 1)}, any positive semidefinite Gram matrix
G ⪰ 0 on a basis {b1 (x, y, z), . . . , bq (x, y, z)} of homogeneous polynomials of degree D = np−r−s
2
produces the trace-SOS polynomial
h

⊤

i

D4 x z b(x, y, z) G b(x, w, z) =
r s

q
X

λu D4 xr z s Fu (x, y, z)Fu (x, w, z) ,


(11)

u=1

where G = L diag(D1 , . . . , Dq )L⊤ is the exact rational LDL⊤ factorization of G with Du > 0.
Three structural symmetries block-diagonalize the Gram search and guarantee strict interiority
(λmin (G) > 0) so that numerical SDP solutions round cleanly to exact Q-certificates:
1. Diagonal vanishing (x = y = z = w). Since ∆n,4 (1, 1, 1, 1) = 0, every basis polynomial
F (x, y, z) must vanish on the diagonal x = y = z, i.e., F (1, 1, 1) = 0.
2. Involution and y-parity symmetry. Both the reflection (x, z) ↔ (z, x) (symmetric S vs.
antisymmetric A in x ↔ z) and sign-flip y 7→ −y (since ∆n,4 (x, y, z, w) is even in y and w
for p ∈ {2, 4}: even y-degree b0 vs. odd y-degree b1) commute with (11). Thus each weight
(r, s) ∈ {(0, 0), (1, 1)} splits into at most 4 decoupled blocks: b0S, b0A, b1S, b1A.
3. Newton-boundary facial reduction. Along the coordinate edges where x = 0 or z = 0
or y = 0, ∆n,4 vanishes to specific orders; any monomial in b(x, y, z) whose square would
produce a monomial outside the Newton polytope of ∆n,4 (or on an exposed face where ∆n,4
vanishes identically, such as y-degree 1 or y 2 without xz for E3,4 , and odd-y boundary monomials
y 3 , x3 y, z 3 y for E4,4 ) is forced to have zero Gram weight and must be pruned from the basis.
After pruning these exposed-face dead monomials, the affine slice intersects the strict interior of
the PSD cone!

3.2

Main Resolution Theorem and OQP #40 Corollary

Herm , E Herm , E Herm , E Herm ). For every dimension
Theorem 3.1 (All-Dimension Resolution of E1,4
2,4
3,4
4,4
d ≥ 1, every positive semidefinite matrix A ⪰ 0, every (possibly indefinite) Hermitian matrix
B = B ∗ ∈ Md (C), and every n ∈ {1, 2, 3, 4},

An,4 (A, B) ≥ Tr (An/4 B)4 .


(12)

Specifically, with A = diag(api ) (p = 4 for n ∈ {1, 3} and p = 2 for n ∈ {2, 4}), each polynomial
∆n,4 (x, y, z, w) admits an exact rational Weighted Matrix-Trace SOS decomposition
Bn
h
i
1 X
∆n,4 (x, y, z, w) =
D4 xrb z sb vb (x, y, z)⊤ (Ln Gb ) vb (x, w, z) ,
Ln b=1

(13)

where every Ln Gb is a symmetric integer matrix whose exact rational LDL⊤ pivots are strictly
positive (Gb ≻ 0), summarized in Table 2.
6


Table 2:
Exact-Q strictly positive-definite Weighted Trace-SOS certificates for
Herm
Herm
Herm , E Herm . Every block has strictly positive exact LDL⊤ pivots and strict
E1,4 , E2,4 , E3,4
4,4
minimum eigenvalue λmin (Gb ) > 10−3 .
Theorem

deg ∆n,4

Denom. Ln

Blocks Bn

Block Sizes

Total Sq.

minb λmin (Gb )

Herm
E1,4
Herm
E2,4
Herm
E3,4
(OPEN)
Herm
E4,4
(OPEN)

4 (p = 4)
4 (p = 2)
12 (p = 4)
8 (p = 2)

32
32
24576
2048

4
4
8
7

[2, 1, 1, 1]
[2, 1, 1, 1]
[8, 5, 2, 3, 4, 5, 2, 1]
[5, 3, 1, 2, 2, 3, 1]

5
5
30
17

3.125 × 10−2
3.125 × 10−2
1.015 × 10−3
2.182 × 10−3

Corollary 3.2 (Unconditional All-Dimension Resolution of Open Quantum Problem 40 for
(3, 4), (4, 3), (4, 4)). For every dimension d ≥ 1 and all Hermitian d × d matrices α, β,
A3,4 (eα , eβ ) ≥ Tr e3α+4β ,

A4,3 (eα , eβ ) ≥ Tr e4α+3β ,

A4,4 (eα , eβ ) ≥ Tr e4α+4β .

(14)

In particular, Ln,m holds in every dimension d ≥ 1 for all n + m ≤ 7 except possibly (n, m) = (3, 3)
(d ≥ 4), as well as for the first n + m = 8 case (4, 4) in every dimension d ≥ 1 (including d = 3,
where L4,4 was previously open).
Proof. Apply Theorem 3.1 with A = eα ≻ 0 and B = eβ ≻ 0 (in particular B = B ∗ ) to obtain E3,4
and E4,4 for all d ≥ 1. By Araki–Lieb–Thirring and Lie–Trotter [9, Lemma 2], En,m implies Ln,m ,
giving L3,4 and L4,4 in all dimensions d ≥ 1. Finally, L4,3 follows from L3,4 via the letter-exchange
symmetry A4,3 (eα , eβ ) = A3,4 (eβ , eα ) [9, Lemma 1].

3.3

Herm
Herm
Herm
Explicit Exact Rational Gram Certificates (E1,4
, E2,4
, E4,4
, and Appendix A)

To make Theorem 3.1 completely self-contained and verifiable directly from this manuscript (in
addition to our machine-checked Lean 4 and exact-Q Python artifacts), we print below the compact
Herm , E Herm , and the previously open d ≥ 3 case E Herm ,
exact integer Gram matrices Ln Gb for E1,4
2,4
4,4
and we print in full all eight blocks, basis polynomials, integer matrices 24576 Gb , and exact
Herm in Appendix A.
Sylvester leading principal minors for E3,4
Herm and E Herm (L = L = 32). Both cases share the same four
1. Exact Certificate for E1,4
1
2
2,4
small bases:
(0,0)

= −x2 + 2y 2 − z 2 , −x2 + 2xz − z 2

(0,0)

= −xy + yz ,

v0
v2

⊤

,


(0,0)

= −x2 + z 2 ,

(1,1)

= −x + z .

v1
v3


Herm (∆
4
4
4
4
For E1,4
1,4 = x + y + z + w − 4xyzw):

32G0 =

2 −2
−2 5

!

(det = 6 > 0),

32G1 = (5),

32G2 = (8),

32G3 = (12).

32G2 = (20),

32G3 = (36).

Herm (∆
2 2 2
2
For E2,4
2,4 = h2 (x , y , z , w ) − 10xyzw):

!

32G0 =

3 −5
−5 14

(det = 17 > 0),

32G1 = (1),

By Sylvester’s criterion every block is strictly positive definite, and expanding (13) reproduces ∆1,4
and ∆2,4 identically.

7


Exact 2 × 2 cex:
10Δ = −27 < 0

(a) Strict Interiority of All 23 Exact-ℚ Gram Blocks
λmin (Gb ) > 0 (strict PD)
λmax (Gb )

E3,Herm
3 (odd m: FAILS)

Sample Count (600 random B = B * , d = 2. . 6)

Gram Block Eigenvalue Range [λmin , λmax ]

102

(b) Even- vs. Odd-m Indefinite-Hermitian Dichotomy

101

100

10−1

10−2
10−3

10−3
E1,Herm
4

E2,Herm
4

E3,Herm
4

E4,Herm
4

(L = 32)

(L = 32)

(L = 24576)

(L = 2048)

E3,Herm
4 (even m: ≥ 0 proved)

30

E4,Herm
4 (even m: ≥ 0 proved)

25
20
15
10
5
0

−0.4

−0.2

0.0

0.2

0.4

0.6

0.8

1.0

Normalized Trace Defect (An, m − tr((A n/m B)m ))/max(|An, m |, |tr|)

Figure 2: (a) Eigenvalue spans [λmin (Gb ), λmax (Gb )] for all 23 exact-Q Gram blocks across
Herm , E Herm , E Herm , E Herm ; every block is strictly positive definite (λ
−3
E1,4
min > 10 ). (b) Empirical
2,4
3,4
4,4
Herm
validation over 600 random indefinite Hermitian matrices B = B ∗ across d ∈ {2, 3, 4, 5, 6}: E3,4
Herm
Herm
and E4,4 remain unconditionally non-negative, while odd-m E3,3 frequently turns negative
(explicit 2 × 2 integer counterexample highlighted).

8


Herm (L = 2048, 7 Strictly PD Blocks, 17 Squares).
2. Exact Certificate for Open Case E4,4
4
2
2
2
2
For ∆4,4 (x, y, z, w) = h4 (x , y , z , w ) − 35(xyzw)2 , the seven decoupled bases and integer Gram
matrices 2048 Gb are:
• Block 0 (weight (0, 0), b0S, λmin = 2.182 × 10−3 ): v0 = −2x4 + 2x2 y 2 + 2y 2 z 2 − 2z 4 , −x4 +

2y 4 − z 4 , −2x4 + 2x3 z + 2xz 3 − 2z 4 , −x4 + 2xy 2 z − z 4 , −x4 + 2x2 z 2 − z 4

⊤

,

122
129 −10 −218 −183
 129
292
0
−328 −350




0
64
42
−98  .
2048 G0 =  −10


−218 −328 42
516
432 
−183 −350 −98 432
704




• Block 1 (weight (0, 0), b0A, λmin = 7.041 × 10−3 ): v1 = (−x4 + z 4 , −x2 y 2 + y 2 z 2 , −x3 z + xz 3 )⊤ ,
140 416
0


2048 G1 = 416 1424 192  .
0
192 1184




• Block 2 (weight (0, 0), b1S, λmin = 0.2422): v2 = y(x + z)(y 2 − xz) , 2048 G2 = (496).
• Block 3 (weight (0, 0), b1A, λmin = 0.2018): v3 = (−xy 3 + y 3 z, −x2 yz + xyz 2 )⊤ ,


!

1024 496
.
496 816

2048 G3 =

• Block 4 (weight (1, 1), b0S, λmin = 7.8125 × 10−3 ): v4 = (−2x3 + 2xy 2 + 2y 2 z − 2z 3 , −2x3 +
2x2 z + 2xz 2 − 2z 3 )⊤ , 2048 G4 = diag(16, 16).
• Block 5 (weight (1, 1), b0A, λmin = 1.144 × 10−2 ): v5 = (−x3 + z 3 , −xy 2 + y 2 z, −x2 z + xz 2 )⊤ ,
80 448
48


2048 G5 = 448 4512 1392 .
48 1392 1152




• Block 6 (weight (1, 1), b1S, λmin = 0.4141): v6 = y(y 2 − xz) , 2048 G6 = (848).
Every leading principal minor of all seven integer matrices is strictly positive: for 2048 G0 ,
(122, 18983, 1185712, 59558404, 2314371920); for 2048 G1 , (140, 26304, 25982976); for 2048 G2 ,
(496); for 2048 G3 , (1024, 589568); for 2048 G4 , (16, 256); for 2048 G5 , (80, 160256, 79073280); and
for 2048 G6 , (848). Moreover, expanding (13) reproduces ∆4,4 (x, y, z, w) identically.


Herm (L = 24576, 8 Strictly PD Blocks, 30 Squares;
3. Summary of Open Case E3,4
3
Printed in Full in Appendix A). With p = 4, ∆3,4 (x, y, z, w) = h3 (x4 , y 4 , z 4 , w4 ) − 20(xyzw)3
has degree 12. Dropping the exposed-face monomials of y-degree 1 and boundary y 2 monomials
(x4 y 2 , z 4 y 2 ) reduces the (0, 0) and (1, 1) bases to sizes [8, 5, 2, 3] and [4, 5, 2, 1] across the four symmetry sectors (b0S, b0A, b1S, b1A). Exact Douglas–Rachford interior-point rounding at common
denominator L3 = 24576 yields 8 integer Gram matrices 24576 Gb with minimum eigenvalues
{1.015, 5.517, 4.609, 1.401, 4.190, 4.481, 4.063, 416.0} × 10−3 . All eight basis vectors, integer Gram
matrices, and strictly positive Sylvester leading principal minors are printed in full in Appendix A
and formally verified in exact Q and in the Lean 4.36.0 kernel (Section 5).

4

Odd m = 3: Schur-Slice Reduction, E1,3 , and the Aronszajn
Complex-Extension Obstruction for E3,3

Because Theorem 2.1(c) rules out any indefinite-Hermitian proof for odd m = 3, an all-dimension
proof of En,3 must invoke B ⪰ 0. The natural all-dimension mechanism that uses B ⪰ 0 directly is
the Schur product theorem.
9


Theorem 4.1 (Schur-Slice Reduction, E1,3 , and E3,3 Obstruction). (a) Schur-Slice Reduction
(m = 3). Let A = diag(a1 , . . . , ad ) ⪰ 0 and B ⪰ 0. If a symmetric function P : R3≥0 → R
satisfies
X
P (x, y, z) =
g(x, z) g(y, z) Kz (x, y),
(15)
cyc

where for every fixed z > 0, the kernel (x, y) 7→ Kz (x, y) is positive semidefinite on (0, ∞)2 .
Then for every d ≥ 1 and every B ⪰ 0,
d
X

Bij Bjk Bki P (ai , aj , ak ) ≥ 0.

(16)

i,j,k=1

(b) Illustrative Elementary Proof of E1,3 for All d ≥ 1. While E1,3 for A, B ⪰ 0 already
follows directly from the Araki–Lieb–Thirring inequality Tr((A1/3 B)3 ) ≤ Tr(AB 3 ), it provides
a transparent illustration of Part (a): for all u, v, w > 0,
u3 + v 3 + w3 − 3uvw =

X (2u2 − uw − w2 )(2v 2 − vw − w2 )
cyc

u+v+w

.

(17)

Since Kw (u, v) = (u+v +w)−1 = 0∞ e−t(u+v+w) dt is positive semidefinite on (0, ∞)2 , Part (a)
immediately recovers E1,3 for all d ≥ 1 and A, B ⪰ 0.
R

(c) Exact Rational Kernel for E3,3 , Bochner z → 0+ Positivity, and Aronszajn ComplexExtension Obstruction. Let 30∆3,3 (x, y, z) := 3(x3 + y 3 + z 3 + x2 y + xy 2 + y 2 z + yz 2 +
P
z 2 x + zx2 − 9xyz) (so 10(A3,3 − Tr((AB)3 )) = 13 i,j,k Bij Bjk Bki 30∆3,3 (ai , aj , ak )). Then for
all x, y, z > 0,
X
30∆3,3 (x, y, z) =
(x − z)(y − z) Qd1_5
(x, y),
(18)
z
cyc

where Qd1_5
(x, y) := z Qd1_5
(x/z, y/z) and
z
1
Qd1_5
(x, y) :=
1

3(4x + 1)(4y + 1)
12
(x − y)2 (x − 1)(y − 1)
+
.
2x + 2y + 1
5 (x + y + 1)(x + 2y + 2)(2x + y + 2)

(19)

Furthermore:
(i) Strict Bochner Positivity at z → 0+ : In logarithmic coordinates x = eu , y = ev , t = u−v,
the scale-invariant limit kernel (xy)−1/2 Qd1_5
(x, y) = f0 (u − v) has strictly positive
0
Fourier transform
√
√

9π
9π(8 − 4 2)
b
f0 (ω) =
8 + 4 2 cos(ω ln 2) ≥
> 0 (∀ω ∈ R), (20)
5 cosh(πω)
5 cosh(πω)
so Q0d1_5 (x, y) is strictly positive definite on (0, ∞)2 .
(ii) Aronszajn Complex-Extension Obstruction: The Hermitian-analytic kernel Qd1_5
(z, w̄)
1
is holomorphic in z and anti-holomorphic in w on Ω1 × Ω1 , where Ω1 := {z ∈ C :
Re(z) > −1/4}. At the real rational points x1 = −2499/10000 and x2 = 3 — both lying
strictly inside the open disk D(2, 9/4) ⊂ Ω1 — the 2 × 2 principal minor satisfies
Qd1_5
(x1 , x1 ) Qd1_5
(x1 , x2 )
1
1
det
d1_5
d1_5
Q1 (x2 , x1 ) Q1 (x2 , x2 )

!

< 0.

(21)

Consequently, the specific kernel Qd1_5
(z, w̄) is not positive semidefinite on any open
1
neighborhood of z = 2 (and in particular not on the right half-plane C+ = {Re(z) > 0}):
no Hardy-space, Pick/Nevanlinna, or Laplace-Stieltjes analytic kernel representation on
C+ can certify Qd1_5
⪰ 0 (leaving E3,3 for d ≥ 4 open to real-line spectral methods or
1
alternative kernel choices).
10


Proof. Part (a). By continuity it suffices to assume ai > 0. By cyclic symmetry of Bij Bjk Bki and
Hermiticity Bki = Bik ,
d
X

Bij Bjk Bki P (ai , aj , ak ) = 3

d X
d
X

(k)

vi

 (k)

Bij Kak (ai , aj ) vj ,

k=1 i,j=1

i,j,k=1
(k)

d

where vi := Bik g(ai , ak ). For each fixed k, both B ⪰ 0 and the Gram matrix Kak (ai , aj ) i,j=1 ⪰ 0
are positive semidefinite, so their Hadamard product B ◦ Kak is positive semidefinite by the Schur
product theorem. Hence (v (k) )∗ (B ◦ Kak )v (k) ≥ 0 for every k.
Part (b). Clearing the symmetric denominator u + v + w reduces (17) to the polynomial identity
P
(u + v + w)(u3 + v 3 + w3 − 3uvw) = cyc (2u2 − uw − w2 )(2v 2 − vw − w2 ), verified directly (and


1/3

kernel-checked in Lean 4 as hagele_E13_cauchy_identity). Applying Part (a) with u = ai and
Kw (u, v) = (u + v + w)−1 proves E1,3 for all d ≥ 1.
Part (c). Set d1 := 2x + 2y + z, d2 := 2y + 2z + x, d3 := 2z + 2x + y. Direct polynomial
expansion (kernel-checked in Lean 4 as hagele_E33_rational_identity) gives
30∆3,3 (x, y, z) d1 d2 d3 =

X

3(4x + z)(x − z)(4y + z)(y − z) d2 d3 + 12(x − y)2 (y − z)2 (z − x)2 .

cyc
1
Since d1 + d2 + d3 = 5(x + y + z), we have d1 d122 d3 = 12
cyc (x+y+z)d2 d3 . Distributing the symmetric
5
numerator (x − y)2 (y − z)2 (z − x)2 = (x − z)(y − z) · (x − y)2 (x − z)(y − z) into the cyclic sum
yields (18)–(19).
For (i), letting z → 0+ in Qzd1_5 (x, y) gives

P

24xy
12
xy(x − y)2
+
.
x+y
5 (x + y)(x + 2y)(2x + y)

Qd1_5
(x, y) =
0

Setting r = x/y = et and applying exact partial fractions,
(r − 1)2
4
3
3
= −
+
+
,
(r + 1)(r + 2)(2r + 1)
r + 1 r + 2 2r + 1
whence
f0 (t) =

Q0d1_5 (et , 1)
8
4
4
9
+ t
+ t
.
= et/2 t
t/2
5
e + 1 e + 2 2e + 1
e


t/2

∞ e
π
−iωt dt =
t
s
Using the standard residue integral −∞
et +1 e
cosh(πω) and substituting e = 2e (resp.
2et = es ) in the second (resp. third) term gives

R


√

9π
4
9π
8 + √ (e−iω ln 2 + eiω ln 2 ) =
8 + 4 2 cos(ω ln 2) .
5 cosh(πω)
5 cosh(πω)
2
√
√
Since 8 − 4 2 = 4(2 − 2) > 2.343 > 0, fb0 (ω) > 0 for all ω ∈ R, so Bochner’s theorem implies
√
that (x, y) 7→ Qd1_5
(x, y) = xy f0 (ln x − ln y) is strictly positive definite on (0, ∞)2 .
0
For (ii), if z, w ∈ Ω1 = {Re(ζ) > −1/4}, then every denominator of Qd1_5
(z, w̄) has strictly
1
positive real part: Re(2z +2w̄+1) > 0, Re(z + w̄+1) > 1/2, and Re(z +2w̄+2), Re(2z + w̄+2) > 5/4.
Thus Qd1_5
(z, w̄) is holomorphic in z and anti-holomorphic in w on Ω1 × Ω1 . In particular, on the
1
open disk D(2, 9/4) ⊂ Ω1 , it admits a convergent double power series

fb0 (ω) =

Q1d1_5 (z, w̄) =

∞
X

q

cpq (z − 2)p (w − 2)

p,q=0

converging absolutely for all z, w ∈ D(2, 9/4). Suppose for contradiction that Qd1_5
(z, w̄) were
1
positive semidefinite on some open disk D(2, ε) (ε > 0). By Aronszajn’s reproducing kernel
Hilbert space theorem [2], there exists a Hilbert space H of holomorphic functions on D(2, ε) with
11


reproducing kernel kw (z) = Qd1_5
(z, w̄). Differentiating the reproducing identity f (w) = ⟨f, kw ⟩H
1
q
p
1
via Cauchy’s integral formula on a circle inside D(2, ε) yields cpq = p!q!
⟨∂w̄
k2 , ∂w̄
k2 ⟩H , so the infinite
Taylor matrix [cpq ]p,q≥0 is positive semidefinite. By absolute convergence on D(2, 9/4), for any
finite set z1 , . . . , zm ∈ D(2, 9/4) and u1 , . . . , um ∈ C,
m
X

N
X

ui uj Q1d1_5 (zi , zj ) = lim

N →∞

i,j=1

cpq

m
X

p,q=0

ui (zi − 2)p

m
X

i=1

uj (zj − 2)q


≥ 0.

j=1

However, x1 = −2499/10000 and x2 = 3 satisfy |x1 − 2| = 2.2499 < 9/4 and |x2 − 2| = 1 <
9/4, so both lie in D(2, 9/4), whereas exact rational evaluation (kernel-checked in Lean 4 as
aronszajn_negative_minor_Q1) gives (21), a contradiction.
(a) Exact z → 0 + Bochner Spectral Density for Qzd1_5

102

(b) Aronszajn Complex-Extension Obstruction of Q1d1_5
Negative 2 × 2 minor (Aronszajn obstruction)

80

Principal 2 × 2 Minor det Q1d1_5 (x1 , 3)

Spectral Density f0̂ (ω)

101

100

10

−1

10−2
Envelope

10−3

10−4

9π(8 ± 4√ 2 )
5cosh(πω)

9π
f0̂ (ω) = 5cosh(πω)
(8 + 4√ 2 cos(ωln 2))

−2

−1

0

Mellin Frequency ω

1

60
40
20
0
−20

Certified ℚ witness:
x1 = −2499/10000

−40

Strict lower bound > 0 (8 − 4√ 2 ≈ 2.343)

−3

det[Q1d1_5 (xi , xj )]2i, j = 1 (x2 = 3)

2

3

−0.25

−0.20

−0.15

−0.10

−0.05

First Node x1 (pole at x1 = −1/4)

0.00

0.05

Figure√3: (a) Exact z → 0+ Bochner spectral density fb0 (ω) for Qd1_5
, strictly bounded below by
z

9π(8−4 2)
d1_5
(xi , xj )]2i,j=1 along x1 ∈ [−0.25, 0.08] at x2 = 3,
5 cosh(πω) > 0. (b) Principal 2 × 2 minor det[Q1
crossing zero near x1 ≈ −0.245 and becoming strictly negative at the certified rational witness

x1 = −2499/10000 ∈ D(2, 9/4), establishing the Aronszajn complex-extension obstruction.

Remark 4.2 (Real-Line Positivity vs. Complex-Plane Obstruction for E3,3 ). Although Theorem 4.1(c)(ii) rules out any complex right-half-plane RKHS proof for Qd1_5
, numerical discretiza1
d1_5
tions on the real half-line (0, ∞) indicate that Q1 (x, y) is strictly positive definite on [0, ∞)2 :
writing Qd1_5
= T0 + ∆ with T0 the strictly PD z → 0+ convolution operator (Theorem 4.1(c)(i)),
1
−1/2
−1/2
the perturbation ∆ is Hilbert–Schmidt on L2 (R+ ) (∥∆∥HS ≈ 0.3407) and T0
∆T0
has nu−1/2
−1/2
merical minimum eigenvalue λmin ≈ −0.1279 > −1. Proving I + T0
∆T0
⪰ 0 on the real
half-line (without complex extension to C+ ) would immediately close E3,3 and L3,3 for all d ≥ 4
via Theorem 4.1(a).

5

Dual Zero-Float Exact-Q and Init-Only Lean 4.36.0 Certification

All algebraic claims and all-dimension trace inequalities in this paper are independently verified at
two complementary levels, with zero floating-point arithmetic in the trusted verification chain:
1. AST-Audited Pure-Stdlib Exact-Q Python Verifier (verify_zero_float.py). Using
only Python’s standard library (ast, fractions, json, os), the script first runs a self-audit on
its own abstract syntax tree confirming zero floating-point literals and zero third-party imports
(numpy, scipy, sympy). It then verifies: (i) exact polynomial identity diff ≡ 0 and exact rational
LDL⊤ positivity (Du > 0 for all 5 + 5 + 30 + 17 = 57 pivots across all 23 blocks) for all four
certificates cert_E{1,2,3,4}4_clean_Q.json; (ii) exact Q[i] indefinite-Hermitian matrix trace
identity checks on d = 2, 3, 4; and (iii) exact-Q verification of (17), (18), (21), and (10).
12


2. Standalone Init-Only Lean 4.36.0 Formalization (HageleTraceSOS). Compiled with
-DwarningAsError=true and zero external dependencies (not even Mathlib), our Lean 4.36.0
library builds Gaussian-integer matrices CInt, proves dihedral D4 invariance and the Weighted
Matrix-Trace SOS theorem for arbitrary dimension d : Nat over Z≥0 eigenvalues and Z[i]Hermitian matrices (Core.lean; the passage from exact Z[x, y, z, w] identities to arbitrary
real/complex data follows by the ring homomorphism Z ,→ R in Remark 2.2, which is mathematical rather than formalized in Init), certifies symmetric integer Gram matrices directly via integer
Cholesky plus strictly diagonally dominant remainders S 2 (Ln Gb ) = Rb⊤ Rb + Eb with S ≤ 16
(GramBlock.lean), and kernel-checks all 23 blocks across all four theorems (CertE14.lean–
CertE44.lean) via modular rfl and decide reduction (no native_decide). Every main theorem in Table 3 is audited by AuditAxioms.lean with 0 sorryAx and 0 Lean.ofReduceBool,
relying solely on Lean’s standard core axioms (propext, Classical.choice, Quot.sound); in
particular, weighted_trace_sos_nonneg and hagele_En2_herm_all_dim use only [propext,
Quot.sound] and aronszajn_negative_minor_Q1 is axiom-free.
Table 3:
Paper-to-Lean 4.36.0 theorem correspondence (HageleTraceSOS, Init-only,
-DwarningAsError=true).
Paper Result

Lean 4 Theorem Name

Module

Theorem 2.1(a) (Weighted SOS & Gram Blocks)
Herm
Theorem 2.1(b) (En,2
, all n, d)
Theorem 2.1(c) (d = 2 odd-m cex)
Herm
Herm
Theorem 3.1 (E1,4 , E2,4 )
Herm
Herm
Theorem 3.1 (E3,4
, E4,4
, OPEN)
Theorem 4.1(b) (E1,3 identity)
Theorem 4.1(c) (E3,3 identity)
Theorem 4.1(c)(ii) (Aronszajn minor)

weighted_trace_sos_nonneg, trace4_gramBlockPoly_nonneg
hagele_En2_herm_all_dim
odd_m_hermitian_counterexample_d2
hagele_E14_herm_all_dim, hagele_E24_herm_all_dim
hagele_E34_herm_all_dim, hagele_E44_herm_all_dim
hagele_E13_cauchy_identity
hagele_E33_rational_identity
aronszajn_negative_minor_Q1

Core.lean, GramBlock.lean
OddMAndObstructions.lean
OddMAndObstructions.lean
CertE14.lean, CertE24.lean
CertE34.lean, CertE44.lean
OddMAndObstructions.lean
OddMAndObstructions.lean
OddMAndObstructions.lean

6

Open Problems and Future Directions

Our results immediately suggest three concrete next milestones for Open Quantum Problem 40:
1. Closing E3,3 and L3,3 for d ≥ 4 via Real-Line Mellin–Hilbert–Schmidt Positivity.
Because Theorem 4.1(c)(ii) proves that Qd1_5
cannot be certified by complex right-half-plane
1
−1/2
−1/2
methods, a real-variable spectral proof of I + T0
∆T0
⪰ 0 on L2 (R+ ) (for instance via a
finite-rank Laguerre/Mellin projection plus an explicit Hilbert–Schmidt tail bound strictly below
1 − 0.128) would completely resolve (3, 3) in every dimension d ≥ 1, closing all cases n + m ≤ 7
in all dimensions.
Herm , E Herm ). Preliminary numerical Douglas–Rachford experiments
2. Higher n at m = 4 (E5,4
6,4
indicate that ∆6,4 (degree 12 at p = 2) also lies in the Weighted Matrix-Trace SOS cone with
residual ∼ 10−6 after Newton-boundary pruning. Extracting exact-Q interior certificates for
Herm and E Herm would resolve L , L , L , L
E5,4
5,4
4,5
6,4
4,6 in all dimensions d ≥ 1.
6,4
3. Higher Even m = 2k ≥ 6. The opposite-vertex factorization in Theorem 2.1(a) generalizes
directly to 2k-cycles by grouping opposite vertices (i1 , ik+1 ) and summing over the two half-paths
of length k:
X
i1 ,ik+1

ari1 asik+1

X

Bi1 i2 · · · Bik ik+1 F (ai1 , . . . , aik+1 )

2

≥ 0

i2 ,...,ik

Herm holds for
for every indefinite Hermitian B = B ∗ and every d ≥ 1. Investigating whether En,2k
Herm and E Herm ) is a compelling structural conjecture.
all n, k ≥ 1 (including E3,6
6,6

Artifact Availability. All source code, the exact-Q certificate files (cert_E14_clean_Q.json
through cert_E44_clean_Q.json), the AST-audited zero-float verifier (verify_zero_float.py),
and the standalone Lean 4.36.0 project (HageleTraceSOS) are publicly archived under the MIT
license at https://github.com/lluiseriksson/hagele-bmv-trace-sos.
13


References
[1] H. Araki, On an inequality of Lieb and Thirring, Lett. Math. Phys. 19 (1990), 167–170.
[2] N. Aronszajn, Theory of reproducing kernels, Trans. Amer. Math. Soc. 68 (1950), 337–404.
[3] D. Bessis, P. Moussa, and M. Villani, Monotonic converging variational approximations to the
functional integrals in quantum statistical mechanics, J. Math. Phys. 16 (1975), 2318–2325.
[4] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[5] M. Cha and H. Lee, Counterexamples to the upper bound of the refined Bessis–Moussa–Villani
conjecture, preprint, arXiv:2603.19927 (2026).
[6] T.-H. Dinh, On the refined Bessis–Moussa–Villani conjecture, preprint, arXiv:2605.17782
(2026).
[7] S. Golden, Lower bounds for the Helmholtz function, Phys. Rev. 137 (1965), B1127–B1128.
[8] D. Hägele, Proof of the cases p ≤ 7 of the Lieb–Seiringer formulation of the Bessis–Moussa–
Villani conjecture, J. Stat. Phys. 127 (2007), 1167–1171.
[9] D. Hägele, On the lower bound of the refined Bessis–Moussa–Villani conjecture: proof of the
cases S6,3 and S7,3 for 3 × 3 matrices, preprint, arXiv:2611.00129v1 (29 Oct 2026).
[10] C. J. Hillar, Advances on the Bessis–Moussa–Villani trace conjecture, Linear Algebra Appl.
426 (2007), 130–142.
[11] I. Klep and M. Schweighofer, Sums of Hermitian squares and the BMV conjecture, J. Stat.
Phys. 133 (2008), 739–760.
[12] E. H. Lieb and R. Seiringer, Equivalent forms of the Bessis–Moussa–Villani conjecture, J. Stat.
Phys. 115 (2004), 185–190.
[13] E. H. Lieb and W. E. Thirring, Inequalities for the moments of the eigenvalues of the Schrödinger
Hamiltonian and their relation to Sobolev inequalities, in Studies in Mathematical Physics,
Princeton Univ. Press, 1976, pp. 269–303.
[14] Open Quantum Problems, Problem 40:
Refinement of the Bessis–Moussa–
Villani conjecture (proposed by D. Hägele),
https://oqp.iqoqi.oeaw.ac.at/
refinement-of-the-bessis-moussa-villani-conjecture.
[15] H. R. Stahl, Proof of the BMV conjecture, Acta Math. 211 (2013), 255–290.
[16] C. J. Thompson, Inequality with applications in statistical mechanics, J. Math. Phys. 6 (1965),
1812–1813.

A

Herm
Complete Exact Rational Gram Certificate for E3,4
(L3 =
24576)

To make Theorem 3.1 completely self-contained and verifiable directly from this manuscript without
external files, we print all eight decoupled basis vectors vb (x, y, z), integer Gram matrices 24576 Gb ,
and exact leading principal minors ∆1 , . . . , ∆qb > 0 certifying ∆3,4 (x, y, z, w) = h3 (x4 , y 4 , z 4 , w4 ) −
20(xyzw)3 via (13).

14


Block 0 (w(0,0)b0S, weight (0, 0), size 8 × 8, λmin (G0 ) ≈ 0.001015).
v0,1 = −2x6 + 2x2 y 4 + 2y 4 z 2 − 2z 6 ,
v0,3 = −2x6 + 2x5 z + 2xz 5 − 2z 6 ,
v0,5 = −x6 + 2xy 4 z − z 6 ,
v0,7 = −x6 + 2x2 y 2 z 2 − z 6 ,
2850
 621
 −553

−1212
24576 G0 = 
−1362

 −549

−1824
917



621
804
0
0
0
0
−1530
−516

−553
0
626
207
333
−270
240
−161

v0,2 = −x6 + 2y 6 − z 6
v0,4 = −2x6 + 2x3 y 2 z + 2xy 2 z 3 − 2z 6
v0,6 = −2x6 + 2x4 z 2 + 2x2 z 4 − 2z 6
v0,8 = −x6 + 2x3 z 3 − z 6
−1212
0
207
1182
960
192
−162
−912

−1362
0
333
960
1056
272
108
−1188

−549
0
−270
192
272
912
480
−480

−1824
−1530
240
−162
108
480
4464
576

917
−516 
−161 

−912 
.
−1188

−480 

576
2400



Exact leading principal minors (all > 0):
∆1 = 2850,
∆4 = 521620028685,

∆2 = 1905759,

∆3 = 947134698,

∆5 = 75394704448350,

∆7 = 23317823450150832888,

∆6 = 31205289548116440,

∆8 = 7139145746053626479424.

Block 1 (w(0,0)b0A, weight (0, 0), size 5 × 5, λmin (G1 ) ≈ 0.005517).
v1,1 = −x6 + z 6 ,

v1,2 = −x2 y 4 + y 4 z 2

v1,3 = −x5 z + xz 5 ,

v1,4 = −x3 y 2 z + xy 2 z 3

v1,5 = −x4 z 2 + x2 z 4 .
2032 4992 −960 1248 384
 4992 19728 2016 4848 3840




24576 G1 = −960 2016 4416 288 336  .


 1248 4848
288 1392 1440
384
3840
336 1440 7056




Exact leading principal minors (all > 0):
∆1 = 2032,

∆2 = 15167232,

∆4 = 3822512504832,

∆3 = 21215969280,

∆5 = 15657030641516544.

Block 2 (w(0,0)b1S, weight (0, 0), size 2 × 2, λmin (G2 ) ≈ 0.004609).
v2,1 = −2x3 y 3 + 2xy 5 + 2y 5 z − 2y 3 z 3 ,

v2,2 = −2x3 y 3 + 2x2 y 3 z + 2xy 3 z 2 − 2y 3 z 3
!

24576 G2 =

132 −24
.
−24 144

Exact leading principal minors (all > 0): (132, 18432).
Block 3 (w(0,0)b1A, weight (0, 0), size 3 × 3, λmin (G3 ) ≈ 0.001401).
v3,1 = −x3 y 3 + y 3 z 3 ,

v3,2 = −xy 5 + y 5 z

v3,3 = −x2 y 3 z + xy 3 z 2 .
1152 −432 −4944


24576 G3 =  −432 2832 1632  .
−4944 1632 21936




Exact leading principal minors (all > 0): (1152, 3075840, 2151677952).
15


Block 4 (w(1,1)b0S, weight (1, 1), size 4 × 4, λmin (G4 ) ≈ 0.00419).
v4,1 = −2x5 + 2xy 4 + 2y 4 z − 2z 5 ,

v4,2 = −2x5 + 2x4 z + 2xz 4 − 2z 5

v4,3 = −2x5 + 2x2 y 2 z + 2xy 2 z 2 − 2z 5 ,

v4,4 = −2x5 + 2x3 z 2 + 2x2 z 3 − 2z 5

624
240 −384 −384
 240
384 −432
48 


24576 G4 = 
.
−384 −432 768
−48 
−384
48
−48
816




Exact leading principal minors (all > 0): (624, 182016, 46338048, 19184615424).
Block 5 (w(1,1)b0A, weight (1, 1), size 5 × 5, λmin (G5 ) ≈ 0.004481).
v5,1 = −x5 + z 5 ,
v5,3 = −x4 z + xz 4 ,

v5,2 = −xy 4 + y 4 z
v5,4 = −x2 y 2 z + xy 2 z 2

v5,5 = −x3 z 2 + x2 z 3 .
960
 1344


24576 G5 = −1200

 672
−384


1344 −1200 672 −384
8400 1632 4992 2544 


1632 4176 1344 1584  .

4992 1344 3216 1968 
2544 1584 1968 5520


Exact leading principal minors (all > 0):
∆1 = 960,

∆2 = 6257664,

∆4 = 1316885299200,

∆3 = 6214938624,

∆5 = 3968438029516800.

Block 6 (w(1,1)b1S, weight (1, 1), size 2 × 2, λmin (G6 ) ≈ 0.004063).
v6,1 = −x2 y 3 + 2y 5 − y 3 z 2 ,

v6,2 = −x2 y 3 + 2xy 3 z − y 3 z 2
!

24576 G6 =

1152 −384
.
−384 240

Exact leading principal minors (all > 0): (1152, 129024).
Block 7 (w(1,1)b1A, weight (1, 1), size 1 × 1, λmin (G7 ) ≈ 0.416).
v7,1 = −x2 y 3 + y 3 z 2 .


24576 G7 = 10224 .
Exact leading principal minors (all > 0): (10224).

16
