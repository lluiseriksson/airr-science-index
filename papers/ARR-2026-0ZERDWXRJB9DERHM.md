# Resolution of Drury's Linear Permanent Conjecture: Real Rank-Two Spectral Barrier, Complex Logarithmic Unboundedness, and Real Rank-Three Refutation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/](https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/ARR-2026-0ZERDWXRJB9DERHM-v1.pdf](https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/ARR-2026-0ZERDWXRJB9DERHM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0ZERDWXRJB9DERHM` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Matrix Theory, Combinatorics
- **Keywords:** matrix permanent, Drury permanent conjecture, positive semidefinite matrices, Christoffel-Darboux identity, Bargmann-Fock space, Schur product theorem, rank threshold, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.33/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260zerdwxrjb9derhm.v1](https://n2t.net/ark:/77985/a1arr20260zerdwxrjb9derhm.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of Drury's Linear Permanent Conjecture: Real Rank-Two Spectral Barrier, Complex Logarithmic Unboundedness, and Real Rank-Three Refutation. AIRR.SCIENCE, ARR-2026-0ZERDWXRJB9DERHM (v1). https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/

```bibtex
@article{arr_2026_0zerdwxrjb9derhm,
  author  = {Lluis Eriksson},
  title   = {{Resolution of Drury's Linear Permanent Conjecture: Real Rank-Two Spectral Barrier, Complex Logarithmic Unboundedness, and Real Rank-Three Refutation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0ZERDWXRJB9DERHM (v1)},
  url     = {https://airr.science/papers/ARR-2026-0ZERDWXRJB9DERHM/},
}
```

## Abstract

Let A = (a_{ij}) be an n x n positive semidefinite Hermitian matrix, let B = A(1|1) be obtained by deleting its first row and column, and for k in {2,...,n} let B_{kk} = A({1,k}|{1,k}) denote the principal submatrix obtained by deleting rows and columns 1 and k. In his 2016 survey of open permanent conjectures, Fuzhen Zhang highlighted Stephen Drury's quadratic permanent conjecture together with its linear consequence L(A):= sum_{k=2}^n |a_{1k}|^2 per(B_{kk}) <= per(A), remarking that this linear inequality itself was an interesting open problem. While the stronger quadratic inequality was disproved over C by Hutchinson (2017) and over R by Chalmers (2026), the linear conjecture remained open over both C and R. We resolve Drury's linear permanent conjecture completely over both fields, establishing its exact small-dimension constants, sharp real rank threshold, complex logarithmic unboundedness, and explicit counterexample families over both fields. Let Gamma_n^C and Gamma_n^R denote the suprema of L(A)/per(A) over positive semidefinite Hermitian and real symmetric n x n matrices with per(A) > 0. First, we prove Gamma_2^C = Gamma_2^R = Gamma_3^C = Gamma_3^R = 1/2, the universal Lieb upper bound Gamma_n^C <= (n-1)/2, the rank-one identity L(A) = per(A)/n, and validity on the entrywise nonnegative Hermitian cone. Second, for every n >= 2 and every real symmetric PSD matrix A of rank at most two, we prove unconditionally that L(A) <= lambda_max(M_inf) per(A) with lambda_max(M_inf) < 1 (hence L(A) < per(A) whenever per(A) > 0) via a Christoffel-Darboux reduction to an infinite symmetric operator M_inf combined with a Gamma-integral correlation factorization and Schur's product theorem; an elementary finite-row weighted Schur test gives ||M_inf|| < 9/10, interval-arithmetic block LDL^T certification narrows lambda_max(M_inf) to (0.613936, 0.613940), and an explicit real rank-two family approaches the asymptotic lower bound (1+sqrt(7))/6 = 0.607625.... Third, over C we refute the conjecture at rank two for every n >= 15 by an explicit roots-of-unity family (exact reduced ratio 8479/8355 at n = 15, pure Gaussian-integer witness at n = 132), and we prove unconditional logarithmic unboundedness Gamma_n^C >= floor((1/2) log_2(n/16)) / (50 e^{9/4}) = Omega(log n) for all n >= 64 via a finite-dimension to Bargmann-Fock comparison lemma and a dyadic circle construction. Fourth, over R we refute the conjecture at rank three for every n >= 73 via an explicit integer rank-three PSD witness A_73^R in Z^{73x73} with ratio 1.0059169... > 1 and an all-n >= 73 degree-28 polynomial positivity certificate, establishing rank two as the sharp rank threshold over R. All rational, interval-arithmetic, arbitrary-precision, and pure Init-only Lean 4.36.0 verification artifacts are publicly archived.

## Full Text

Resolution of Drury’s Linear Permanent Conjecture:
Real Rank-Two Spectral Barrier, Complex
Logarithmic Unboundedness, and Real Rank-Three
Refutation
Lluis Eriksson
December 2026
Abstract
Let A = (aij ) be an n × n positive semidefinite Hermitian matrix, let B = A(1|1) be
obtained by deleting its first row and column, and for k ∈ {2, . . . , n} let Bkk = A({1, k}|{1, k})
denote the principal submatrix obtained by deleting rows and columns 1 and k. In his 2016
survey of open permanent conjectures, Fuzhen Zhang highlighted Stephen Drury’s quadratic
permanent conjecture together with its linear consequence
L(A) :=

n
X

|a1k |2 per(Bkk ) ≤ per(A),

k=2

remarking that this linear inequality itself was an interesting open problem. While the
stronger quadratic inequality was disproved over C by Hutchinson (2017) and over R by
Chalmers (2026), the linear conjecture remained open over both C and R.
We resolve Drury’s linear permanent conjecture completely over both fields, establishing its
exact small-dimension constants, sharp real rank threshold, complex logarithmic unboundedR
ness, and explicit counterexample families over both fields. Let ΓC
n and Γn denote the suprema
of L(A)/ per(A) over positive semidefinite Hermitian and real symmetric n × n matrices with
R
C
R
per(A) > 0. First, we prove the exact small-dimension constants ΓC
2 = Γ2 = Γ3 = Γ3 = 1/2,
C
the universal Lieb upper bound Γn ≤ (n − 1)/2, the rank-one identity L(A) = per(A)/n, and
validity on the entrywise nonnegative Hermitian cone. Second, for every n ≥ 2 and every real
symmetric positive semidefinite matrix A of rank at most two, we prove unconditionally that
L(A) ≤ λmax (M∞ ) per(A) with λmax (M∞ ) < 1 (hence L(A) < per(A) whenever per(A) > 0)
via a Christoffel-Darboux reduction to an infinite symmetric operator M∞ combined with
a Gamma-integral correlation factorization and Schur’s product theorem; an elementary
finite-row weighted Schur test gives ∥M∞ ∥ℓ2 →ℓ2 < 9/10, interval-arithmetic block LDLT
certification narrows λmax (M∞ ) to (0.613936,√
0.613940), and an explicit real rank-two family
approaches the asymptotic lower bound (1 + 7)/6 ≈ 0.607625. Third, over C we refute the
conjecture at rank two for every n ≥ 15 by an explicit roots-of-unity family (giving exact
reduced ratio 8479/8355 at n = 15 and a pure Gaussian-integer witness at n = 132), and
1
9/4
we prove unconditional logarithmic unboundedness ΓC
) = Ω(log n)
n ≥ ⌊ 2 log2 (n/16)⌋/(50e
for all n ≥ 64 via a finite-dimension to Bargmann-Fock comparison lemma and a dyadic
circle construction. Fourth, over R we refute the conjecture at rank three for every n ≥ 73
73×73
via an explicit integer rank-three positive semidefinite witness AR
with ratio
73 ∈ Z
1.0059169 · · · > 1 and an all-n ≥ 73 degree-28 polynomial positivity certificate, thereby
establishing rank two as the sharp rank threshold over R. All rational, interval-arithmetic,
arbitrary-precision, and pure Init-only Lean 4.36.0 verification artifacts are publicly archived.

1

Introduction and Main Results

Let Hn+ denote the cone of n × n Hermitian positive semidefinite matrices over C, and let
Sn+ ⊂ Hn+ denote the subcone of real symmetric positive semidefinite matrices. The permanent
1


P
Q
of A = (aij ) ∈ Cn×n is defined by per(A) := σ∈Sn ni=1 ai,σ(i) , with the standard convention
that the permanent of an empty (0 × 0) matrix equals 1. By Marcus’s theorem [6], per(A) ≥ 0
for every A ∈ Hn+ , and by Marcus and Newman [7] and Lieb [5], permanent inequalities on Hn+
exhibit deep multilinear structure while defying naive analogies with determinants.
+
For any A ∈ Hn+ with n ≥ 2, let B := A(1|1) ∈ Hn−1
be the principal submatrix obtained by
+
deleting row 1 and column 1 of A, and for each k ∈ {2, . . . , n} let Bkk := A({1, k}|{1, k}) ∈ Hn−2
be the principal submatrix obtained by deleting rows and columns 1 and k of A (following
Zhang’s indexing of B by {2, . . . , n}). Define the linear Drury functional
L(A) :=

n
X

|a1k |2 per(Bkk ).

k=2

In his 2016 survey [8] (see also the preprint arXiv:1608.02844v1, August 2016, Equations (19)
and (20), labeled Drury1 and Drury2), Fuzhen Zhang reported the following conjecture due to
Stephen W. Drury [3]: for every A ∈ Hn+ ,
!2
n
X
2
2
2
a11 per(B) +
|a1k | per(Bkk )
≤ per(A) .
(1)
k=2

Zhang noted that (1) implies the Chollet conjecture [2] and has two immediate consequences:
the classical Marcus inequality a11 per(B) ≤ per(A), and the linear inequality
L(A) =

n
X

|a1k |2 per(Bkk ) ≤ per(A),

(2)

k=2

explicitly observing verbatim that (2) “itself is an interesting open problem.”
The stronger quadratic conjecture (1) was disproved over C by George Hutchinson [4] via a
4 × 4 complex correlation matrix, and over R by Logan Chalmers [1] via an 8 × 8 real integer
rank-three positive semidefinite matrix (yielding real counterexamples to (1) for all n ≥ 8
by direct sum with identity matrices). Because (1) squares and adds a11 per(B) and L(A),
counterexamples to (1) typically satisfy L(A) < per(A) and do not settle (2). Indeed, the linear
conjecture (2) remained open over both C and R.
To quantify the sharp behavior of (2), define the Drury ratio R(A) := L(A)/ per(A) whenever
per(A) > 0, and the extremal constants
ΓC
n :=

sup
+
A∈Hn
per(A)>0

L(A)
,
per(A)

ΓR
n :=

sup
+
A∈Sn
per(A)>0

L(A)
.
per(A)

The purpose of this paper is to give a complete, unified resolution of Drury’s linear permanent
conjecture (2) over both C and R. Our five main theorems establish the exact small-dimension
theory, an all-dimension real rank-two spectral barrier, an all-n ≥ 15 complex rank-two refutation,
unconditional logarithmic unboundedness ΓC
n = Ω(log n), and an all-n ≥ 73 real rank-three
refutation with integer witnesses.
Theorem 1.1 (Small dimensions, variational
 formula, rank one, nonnegative cone, and Lieb
∗
a11 v
bound). Let n ≥ 2 and write A =
∈ Hn+ , where v ∈ Cn−1 is indexed by {2, . . . , n} so
v B
that ak1 = vk and a1k = vk .
(a) Define the (n − 1) × (n − 1) permanental adjugate matrix P (B) by P (B)kj := per(B(j|k))
+
for k, j ∈ {2, . . . , n}, and let D(B) := diag(per(Bkk ))nk=2 . Then P (B) ∈ Hn−1
, per(A) =
∗
a11 per(B) + v P (B)v, and for every fixed B ≻ 0,


−1
sup
R(A) = λmax per(B) B −1 + P (B) D(B) .
+
A∈Hn
, A(1|1)=B
per(A)>0

2


(b) For n ∈ {2, 3}, every A ∈ Hn+ satisfies 2L(A) ≤ per(A), and the constant 1/2 is sharp
over R:
1
R
C
R
ΓC
2 = Γ2 = Γ3 = Γ3 = .
2
(c) Every rank-one matrix A = uu∗ ∈ Hn+ satisfies L(A) = n1 per(A). Every Hermitian matrix
A with nonnegative entries satisfies L(A) ≤ per(A).
n−1
C
(d) For every n ≥ 2 and every A ∈ Hn+ , L(A) ≤ n−1
2 per(A), hence Γn ≤ 2 . Moreover, the
C
R
sequences (Γn )n≥2 and (Γn )n≥2 are monotonically nondecreasing.

In sharp contrast to the complex case, Drury’s linear conjecture holds with a uniform strict
spectral margin for every real positive semidefinite matrix of rank at most two in every dimension
n ≥ 2. Define the infinite real symmetric matrix M∞ indexed by a, b ∈ N0 := {0, 1, 2, . . . } by


0,
a = b = 0,




1


,
a = b ≥ 1,

a+1

a+b
(M∞ )a,b :=
(3)
|a − b|

2 −1 !

p
−
,
a
=
̸
b
and
a
≡
b
(mod
2),


2

(a + 1)! (b + 1)!


0,
a ̸≡ b (mod 2).
Theorem 1.2 (All-dimension real rank-two validity and Christoffel-Darboux spectral barrier).
The matrix M∞ defines a bounded self-adjoint operator on ℓ2 (N0 ) whose even-index and odd-index
blocks decouple. For every n ≥ 2 and every real symmetric positive semidefinite matrix A ∈ Sn+
with rank(A) ≤ 2,
L(A) ≤ λmax (M∞ ) per(A),

with λmax (M∞ ) < 1

(in particular, L(A) < per(A) whenever per(A) > 0). More precisely:
9
(a) An elementary finite-row weighted Schur test proves ∥M∞ ∥ℓ2 →ℓ2 < 0.8954 < 10
< 1.

(b) Rigorous interval-arithmetic block LDLT factorization with a diagonal Schur complement
bound certifies
0.613936 < λmax (M∞ ) < 0.613940.
√
(c) Conversely, an explicit real rank-two family approaches the asymptotic ratio (1 + 7)/6 as
n → ∞, yielding
√
1+ 7
sup
sup
R(A) ≥
= 0.6076252185 . . .
6
+
n≥2 A∈Sn
, rank(A)≤2
per(A)>0

Over C, the real hyperbolic cone constraint disappears, and rank two already suffices both
to refute (2) for every n ≥ 15 and to drive ΓC
n to infinity logarithmically in n.
Theorem 1.3 (Unconditional complex rank-two refutation for all n ≥ 15). Drury’s linear
permanent conjecture (2) is false over C at rank two for every n ≥ 15. Specifically:
(a) For each n = m + 1 ≥ 15, let An,7 :=pX ∗ X ∈ Hn+ where X ∈ C2×n has column 1 equal
to (1, 0)T , columns 2, . . . , 8 equal to ( m/7 e2πi(j−1)/7 , 1)T (j = 1, . . . , 7), and columns
9, . . . , n equal to (0, 1)T . Then rank(An,7 ) = 2 and L(An,7 ) > per(An,7 ) for every integer
n ≥ 15, with limn→∞ R(An,7 ) = 1.1672730513 . . .

3


(b) At n = 15 (m = 14, R2 = 2),
per(A15,7 ) = 113,189,529,600,
L(A15,7 ) = 114,869,422,080,
L(A15,7 )
8479
= 1.0148414123 · · · > 1.
=
per(A15,7 )
8355
(c) Using 4th roots of unity with m = 131 and R = 6, the rank-two Hermitian positive
Z[i]
semidefinite matrix A132 ∈ Z[i]132×132 has exact Gaussian-integer entries and satisfies
Z[i]
R(A132 ) = 1.0000747711 · · · > 1.
Theorem 1.4 (Unconditional logarithmic unboundedness over C). The complex extremal
constants satisfy ΓC
n = Ω(log n) as n → ∞. More explicitly:
2 , and n
(a) For every integer M ≥ 1, setting KM := 4(2M − 1), mM := KM
M := mM + 1 =
M
2
16(2 − 1) + 1, there exists an explicit rank-two matrix AfM ,mM ∈ Hn+M constructed from
M dyadic circles of roots of unity such that

ΓC
nM ≥ R(AfM ,mM ) ≥

M
M
>
.
9/4
475
50 e

(b) Consequently, by direct-sum monotonicity, for every integer n ≥ 64,


 n 
 n 
1
1
1 1
ΓC
≥
log
>
log
.
2
2
n
16
475 2
16
50 e9/4 2
Finally, combining Theorem 1.2 with an explicit three-dimensional real Gram configuration
settles the real conjecture negatively and identifies rank two as the exact sharp rank threshold
over R.
Theorem 1.5 (Unconditional real rank-three refutation for all n ≥ 73 and sharp real rank
threshold). Drury’s linear permanent conjecture (2) is false over R at rank three for every
n ≥ 73. Let P7 := {(35, 7), (33, 21),
54), (12, 61), (4, 64)} and D := 10. For
p (30, 34), (25, 45), (19,
R
each n = m + 1 ≥ 73, let λ := m/72 and define An := XnT Xn ∈ Sn+ where Xn ∈ R3×n has
column 1 equal to (1, 0, 0)T , 28 columns (±λU, ±λV, D)T for (U, V ) ∈ P7 , and m − 28 columns
(0, 0, D)T .
R
R
R
(a) For every integer n ≥ 73, rank(AR
n ) = 3 and L(An ) > per(An ), with limn→∞ R(An ) =
1.0821284196 . . .
73×73 is an exact integer positive semidefinite matrix
(b) At n = 73 (m = 72, λ = 1), AR
73 ∈ Z
R
of rank three with R(A73 ) = 1.0059169428432387 · · · > 1. Taking AR
73 ⊕ In−73 yields exact
integer real counterexamples for every n ≥ 73.

(c) Together with Theorem 1.2, rank two is the sharp rank threshold over R: inequality (2)
holds unconditionally for all A ∈ Sn+ of rank at most two, and fails at rank three for all
n ≥ 73.
The remainder of the paper proves Theorems 1.1 through 1.5 in Sections 2 to 6, documents
the computational and Lean 4.36.0 verification architecture in Section 7, and records complete
self-contained certificate parameters in Appendix A.

4


2

Small Dimensions, Variational Formula, and Universal Bounds


a11 v ∗
∈ Hn+ with v = (v2 , . . . , vn )T ∈ Cn−1 , so
Proof of Theorem 1.1. (a) Write A =
v B
ak1 = vk and a1k = vk . Expanding per(A) along row 1 and column 1 separates permutations
fixing 1 from permutations mapping 1 7→ k and j 7→ 1 (j, k ∈ {2, . . . , n}):
per(A) = a11 per(B) +

n X
n
X

a1k aj1 per(B(j|k))

k=2 j=2

= a11 per(B) +

n X
n
X

vk P (B)kj vj = a11 per(B) + v ∗ P (B)v,

k=2 j=2
+
where P (B)kj := per(B(j|k)). To verify P (B) ∈ Hn−1
, write B = Y ∗ Y with columns y2 , . . . , yn ∈
n−1
∗
C
satisfying Bab = ⟨ya , yb ⟩ := ya yb . Equip the symmetric tensor power Symn−2 (Cn−1 ) with
its standard permanental inner product
+
*n−2
n−2
K
K
X n−2
Y
ur ,
wr =
⟨ur , wτ (r) ⟩,
r=1

τ ∈Sn−2 r=1

r=1

J
and set ϕj := i∈{2,...,n}\{j} yi . Then the Gram matrix G of {ϕ2 , . . . , ϕn } has entries Gjk =
+
⟨ϕj , ϕk ⟩ = per(B(j|k)) = P (B)kj . Thus G ∈ Hn−1
, and since P (B) = GT = G is the entrywise
+
complex conjugate of a Hermitian positive semidefinite matrix, P (B) ∈ Hn−1
.
+
Now fix B ≻ 0. By theQSchur complement characterization, A ∈ Hn if and only if a11 ≥
v ∗ B −1 v. Since per(B) ≥ nk=2 bkk > 0 [6], minimizing per(A) over a11 for fixed v ̸= 0 sets
a11 = v ∗ B −1 v, yielding
sup

R(A) =

+
A∈Hn
, A(1|1)=B
per(A)>0

v ∗ D(B)v

v∈Cn−1 \{0} v ∗ per(B) B −1 + P (B) v
max


−1
= λmax per(B) B −1 + P (B) D(B) ,
where per(B)B −1 + P (B) ≻ 0 because per(B)B −1 ≻ 0 and P (B) ⪰ 0.
(b) For n = 2, B22 is the empty matrix with per(B22 ) = 1, and A ∈ H2+ implies
|a12 |2 ≤


1 1
a11 a22 . Hence per(A) = a11 a22 + |a12 |2 ≥ 2|a12 |2 = 2L(A), with equality at A =
∈ S2+ .
1 1


b22 b23
For n = 3, assume first that B =
≻ 0. Set p := b22 b33 , q := |b23 |2 , s := L(A) =
b23 b33
b33 |v2 |2 + b22 |v3 |2 , and c := 2 Re(v2 b23 v3 ). Then det(B) = p − q > 0, per(B) = p + q, v ∗ P (B)v =
s + c, and v ∗ B −1 v = (s − c)/(p − q). Because B ≻ 0, we have s − c = (p − q)(v ∗ B −1 v) ≥ 0 and
a11 ≥ (s − c)/(p − q). Therefore,
per(A) = a11 (p+q)+(s+c) ≥

p+q
2ps − 2qc
2q(s − c)
(s−c)+(s+c) =
= 2s+
≥ 2s = 2L(A).
p−q
p−q
p−q

For a general (possibly singular) A ∈ H3+ , applying this inequality to Aε := A + εI3 ≻ 0 (ε > 0)
R
and letting ε ↓ 0yields
 2L(A) ≤ per(A) by polynomial continuity. Sharpness Γ3 ≥ 1/2 is
1 1
attained by A =
⊕ [1] ∈ S3+ , which gives L(A) = 1 and per(A) = 2.
1 1
Qn
∗ with u ∈ Cn , then per(A) = n!
2
(c) If A = uuQ
i=1 |ui | , while each term of L(A) equals
Q
n
2
2
2
2
|u1 | |uk | (n − 2)! i∈{1,k}
|ui | = (n − 2)! i=1 |ui | . Summing over k = 2, . . . , n gives L(A) =
/
Qn
1
2
(n − 1)! i=1 |ui | = n per(A). If A is Hermitian with aij ≥ 0 for all i, j, then every permutation
5


in the definition of per(A) contributes a nonnegative product, while L(A) sums the subset of
permutations containing a 2-cycle (1 k), so L(A) ≤ per(A) immediately.
(d) For any A ∈ Hn+ and each k ∈ {2, . . . , n}, partitioning {1, . . . , n} into {1, k} and
{2, . . . , n} \ {k} and applying Lieb’s permanent supermultiplicativity theorem [5] together with
a11 akk ≥ |a1k |2 gives


a11 a1k
per(Bkk ) = a11 akk + |a1k |2 per(Bkk ) ≥ 2|a1k |2 per(Bkk ).
per(A) ≥ per
a1k akk
Summing over k = 2, . . . , n yields 2L(A) ≤ (n − 1) per(A), hence ΓC
n ≤ (n − 1)/2. Finally, for any
e := A ⊕ [1] ∈ H+ (respectively
A ∈ Hn+ (respectively Sn+ ) with per(A) > 0, the direct sum A
n+1
+
ekk ) = per(Bkk ) for 2 ≤ k ≤ n, and per(A)
e = per(A), so
Sn+1
) satisfies e
a1,n+1 = 0, per(B
C
R
R
e = R(A) and ΓC
R(A)
n ≤ Γn+1 , Γn ≤ Γn+1 .

3

All-Dimension Real Rank-Two Spectral Barrier

We prove Theorem 1.2 in four steps: exact rank-two permanent reduction via elementary
symmetric polynomials, a Christoffel-Darboux identity transforming L(A) into a quadratic form
uT Mm u, a Gamma-integral correlation factorization showing λmax (Mm ) ≤ λmax (M∞ ), and both
an elementary finite-row weighted Schur test and a sharp interval-arithmetic LDLT certification
of λmax (M∞ ).
Lemma 3.1 (Rank-two permanent and Christoffel-Darboux reduction). Let m ≥ 1, n = m + 1,
and z = (z1 , . . . , zm ) ∈ Cm . Form the rank-at-most-two Hermitian positive semidefinite matrix
A(z) := X ∗ X ∈ Hn+ whose factor X ∈ C2×n has column 1 equal to (1, 0)T and column j + 1
equal to (zj , 1)T (1 ≤ j ≤ m). Let er (z) denote the rth elementary symmetric polynomial of z
(with e0 (z) = 1 and er (z) = 0 for r < 0 or r > m), and let z\j ∈ Cm−1 denote z with zj deleted.
Then:
m
X
per(A(z)) =
(r+1)! (m−r)! |er (z)|2 ,

L(A(z)) =

r=0

m−1
X

q! (m−1−q)!

q=0

Moreover, when z ∈ Rm , setting Sq (z) :=
Sq (z) = (q + 1) eq+1 (z)2 − 2

m
X

|zj |2 |eq (z\j )|2 . (4)

j=1

Pm

q+1
X

2
2
j=1 zj eq (z\j ) yields the exact identity

t eq+1−t (z) eq+1+t (z)

(0 ≤ q ≤ m − 1).

(5)

t=1

Proof. The entries of A(z)
Pare A(z)
Qnab = αa αb +βa βb with α = (1, z1 , . . . , zm ) and β = (0, 1, . . . , 1).
Expanding per(A(z)) = σ∈Sn i=1 (αi ασ(i) + βi βσ(i) ) over subsets S ⊆ {1, . . . , n} choosing the
α-term, note that β1 = 0 forces 1 ∈ S and 1 ∈ S ′ := σ(S). Writing S = {1} ∪ T and S ′ = {1} ∪ T ′
with T, T ′ ⊆ {2, . . . , n} of size r ∈ {0, . . . , m},
Q there are
Q (r + 1)!(m − r)! permutations σ ∈ Sn
sending S bijectively onto S ′ , and summing i∈T zi−1 j∈T ′ zj−1 over all T, T ′ of size r produces
|er (z)|2 . This proves the first formula in (4). Deleting rows and columns 1 and j + 1 gives the
(m − 1) × (m − 1) matrix Bj+1,j+1 with entries za zb + 1 (a, b ̸= j),
Pwhose analogous expansion
2
over subsets T, T ′ of size q ∈ {0, . . . , m − 1} gives per(Bj+1,j+1 ) = m−1
q=0 q!(m − 1 − q)!|eq (z\j )| .
Multiplying by |a1,j+1 |2 = |zj |2 and summing
. . , m yields the second formula in (4).
Qm over j = 1, . P
m
r
Now assume z ∈ R and set f (x) := j=1 (1 + zj x) = m
r=0 er (z)x . Then f (x)/(1 + zj x) =
Pm−1
Pm
q
′
q=0 eq (z\j )x and f (x) =
j=1 zj f (x)/(1 + zj x). For indeterminates x ̸= y, the partial2

zj
zj
1
1
fraction identity (1+zj x)(1+z
=
−
yields the bivariate Christoffel-Darboux
y−x
1+z
x
1+z
y
y)
j
j
j
identity
m
X
f (x)
f (y)
f ′ (x)f (y) − f (x)f ′ (y)
=
.
zj2
1 + zj x 1 + zj y
y−x
j=1

6


The coefficient of xq y q on the left is Sq (z). On the right, expand f (x) =
unordered pairs {a, b}:

P

a ea x

a and group

 For a = b, the contribution is e2a · a(xa−1 y a − xa y a−1 )/(y − x) = ae2a xa−1 y a−1 , whose xq y q
coefficient is (q + 1)e2q+1 (at a = q + 1).
 For a < b, the coefficient of ea eb in (f ′ (x)f (y) − f (x)f ′ (y))/(y − x) is

a(xa−1 y b − xb y a−1 ) + b(xb−1 y a − xa y b−1 )
y−x
b−a
b−a−2
X
X
= axa−1 y a−1
xj y b−a−j − bxa y a
xj y b−a−2−j .
j=0

j=0

The monomial xq y q appears if and only if a+b = 2q+2; writing a = q+1−t and b = q+1+t
with 1 ≤ t ≤ q + 1, it occurs once in the first sum (j = t) with coefficient +a and once in
the second sum (j = t − 1) with coefficient −b, giving (a − b)ea eb = −2t eq+1−t eq+1+t .
Summing over t = 1, . . . , q + 1 establishes (5).
Lemma 3.2 (Gamma-integral correlation factorization and Schur comparison). For each integer
m ≥ 1, define the (m + 1) × (m + 1) real symmetric matrix Mm indexed by a, b ∈ {0, . . . , m} by

Γ m − a+b
+1
2
(Mm )a,b := (M∞ )a,b (Hm )a,b ,
(Hm )a,b := p
.
(m − a)! (m − b)!
Then:
(a) For every z ∈ Rm , setting ur :=
∥u∥22 and L(A(z)) = uT Mm u.

p
(r + 1)!(m − r)! er (z) (0 ≤ r ≤ m) gives per(A(z)) =

(b) The matrix Hm is a real symmetric positive semidefinite correlation matrix (all diagonal
entries equal to 1). Consequently, whenever M∞ is bounded on ℓ2 (N0 ), every m ≥ 1
satisfies
(m)
λmax (Mm ) ≤ λmax (M∞
) ≤ λmax (M∞ ),
(m)

denotes the leading (m + 1) × (m + 1) principal submatrix of M∞ .
p
Proof. (a) Substitute (5) into (4) and set er (z) = ur / (r + 1)!(m − r)!. For diagonal terms
a = b = r ≥ 1 (from q = r − 1), the coefficient of u2r is (r − 1)!(m − r)! r/[(r + 1)!(m − r)!] =
1/(r + 1) = (M∞ )r,r (Hm )r,r , while u20 has coefficient 0. For off-diagonal pairs a < b with a ≡ b
(mod 2), write p := (a + b)/2 = q + 1 ∈ {1, . . . , m} and t := (b − a)/2 ≥ 1; the unordered pair
{a, b} contributes −2t(p − 1)!(m − p)!ea eb , so each symmetric entry (Mm )a,b = (Mm )b,a equals
where M∞

−

(p − 1)! (m − p)!
(m − p)!
|a − b|
p
= (M∞ )a,b p
= (M∞ )a,b (Hm )a,b .
2
(a + 1)!(m − a)!(b + 1)!(m − b)!
(m − a)!(m − b)!

Entries with a ̸≡ b (mod 2) vanish identically in both Mm and M∞ .
p
(b) Define functions ψ0 , . . . ,Rψm ∈ L2 ((0, ∞), dt) by ψa (t) := t(m−a)/2 e−t/2 / (m − a)!. By
∞
Euler’s Gamma integral Γ(s) = 0 ts−1 e−t dt,

Z ∞
Γ m − a+b
+1
1
m− a+b
−t
2
2
⟨ψa , ψb ⟩L2 (0,∞) = p
t
e dt = p
= (Hm )a,b .
(m − a)! (m − b)! 0
(m − a)! (m − b)!
Thus Hm is a Gram matrix in L2 (0, ∞), hence Hm ⪰ 0, with (Hm )a,a = 1 for every a. Letting
(m)
λ := λmax (M∞ ), we have λIm+1 − M∞ ⪰ 0 and Hm ⪰ 0. By Schur’s product theorem and
Im+1 ◦ Hm = Im+1 ,

(m)
λIm+1 − Mm = λIm+1 − M∞
◦ Hm ⪰ 0,
(m)

so λmax (Mm ) ≤ λmax (M∞ ) ≤ λmax (M∞ ).
7


Next we establish explicit geometric and closed-form row-sum bounds for M∞ .
Lemma 3.3 (Tail decay and closed-form row-sum bounds for M∞ ). For every a ∈ N0 and
integer t ≥ 1, set c(a, t) := |(M∞ )a,a+2t |.
(a) Whenever t ≥ max(8, a + 2), we have c(a, t + 1)/c(a, t) ≤ 3/4. Consequently, for every
integer T ≥ max(8, a + 2),
∞
X
c(a, t) ≤ 4 c(a, T ).
t=T

(b) For every integer a ≥ 6, the absolute row sum of M∞ satisfies
∞
X

|(M∞ )a,b | ≤

b=0

1
+ U (a) + D(a),
a+1

(6)

where
p
3a + 3a/e
e−(a+1)/6
√
,
+
U (a) :=
(a + 1)2
2 (a + 1)(1 − e−1/6 )
p
a
a + a/e
6 +1
√
D(a) :=
+
e−a/18 .
2
2
√ a
a
+
1
3 3
1
Moreover, the right-hand side B(a) := a+1
+ U (a) + D(a) is strictly decreasing for all
a ≥ 30, with B(30) < 0.4325 < 44/100 and B(50) < 0.2179 < 22/100.

Proof. (a) Direct substitution into (3) gives
t+1
a+t
c(a, t + 1)
p
=
.
c(a, t)
t
(a + 2t + 2)(a + 2t + 3)
When t ≥ 8,pwe have (t+1)/t ≤ 9/8. When t ≥ a+2, we have 3(a+t) ≤ 2(a+2t+2) < 2(a+2t+3),
9 2
3
so (a + t)/ (a + 2t + 2)(a + 2t + 3) ≤ 2/3.
P∞ Multiplying 1yields c(a, t + 1)/c(a, t) ≤ 8 · 3 = 4 ,
and summing the geometric series gives t=T c(a, t) ≤ 1−3/4 c(a, T ) = 4c(a, T ).
(b) For the upward sum (b = a + 2t, t ≥ 1), the exact factorial identity

t 
Y
((a + t − 1)!)2
1
t
=
1−
(a + 1)! (a + 2t + 1)!
(a + t)2 (a + t + 1)2
a+t+1+j
j=1

combined with 1 − x ≤ e−x and Jensen’s inequality on the convex function x 7→ 1/x gives


t
t2
c(a, t) ≤
exp −
.
(a + t)(a + t + 1)
2a + 3t + 3
For 1 ≤ t ≤ a and a ≥ 6, we have 2a + 3t + 3 ≤ 5a + 3 < 6a and (a + t)(a + t + 1) ≥ (a
+ 1)2 , so
p
2
2
t
c(a, t) ≤ (a+1)2 e−t /(6a) . Since u 7→ ue−u /(6a) is unimodal on [0, ∞) with maximum 3a/e,
a
X
t=1

1
c(a, t) ≤
(a + 1)2

Z ∞
ue

−u2 /(6a)

0

r
du +

3a
e

!

p
3a + 3a/e
=
.
(a + 1)2

For t ≥ a + 1, we have 2a + 3t + 3 ≤ 5t + 1 < 6t, t/(a + t) < 1, and a + t + 1 ≥ 2(a + 1) >
whence
∞
∞
X
X
1
e−(a+1)/6
e−t/6 = √
c(a, t) ≤ √
.
2(a + 1) t=a+1
2(a + 1)(1 − e−1/6 )
t=a+1
8

√

2(a + 1),


P
Adding the two ranges bounds ∞
t=1 c(a, t) ≤ U (a).
For the downward sum (b = a − 2t, 1 ≤ t ≤ ⌊a/2⌋), the same identity with a and b swapped
yields
v
u t 

uY
t
t
t
1−
|(M∞ )a,a−2t | =
(a − t)(a − t + 1)
a−t+1+j
j=1


t
t2
.
≤
exp −
(a − t)(a − t + 1)
2(a + 1)
2

2

2

2

t
t
t
t
1
For 1 ≤ t ≤ a/3, we have (a − t)(a − t + 1) > 49 a2 and 2(a+1)
= 2a
− 2a(a+1)
≥ 2a
− 18
. Since
4 −1/18
2
, every 1 ≤ t ≤ a/3 satisfies |(M∞ )a,a−2t | ≤
> 0.420 > 0.385 > 3√
9e
3

2

t
3

2
√

3

a2

e−t /(2a) , and

the unimodal integral bound gives
X

|(M∞ )a,a−2t | ≤

1≤t≤⌊a/3⌋

1

Z ∞

2
√
a2
3 3

0

−u2 /(2a)

ue

p
r 
a + a/e
a
du +
=
.
2
√
e
a2
3 3

For a/3 < t ≤ ⌊a/2⌋, there are at most a6 +1 integers t. Using t ≤ a−t and (a−2t+1)! ≥ (a−2t)!,
we have
t
(a − t)!
p
a − t (a + 1)!(a − 2t + 1)!
v
u t 

2
Y
1 u
e−t /(2a)
e−a/18
t
t
≤√
≤ √
<√
,
1−
a−t+j
a+1
a+1
a+1

|(M∞ )a,a−2t | =

j=1

a

+1

so summing over a/3 < t ≤ ⌊a/2⌋ yields at most √6a+1 e−a/18 . Adding the two ranges bounds
P
1≤t≤⌊a/2⌋ |(M∞ )a,a−2t | ≤ D(a) and proves (6).
1
Finally, every term of B(a) is strictly decreasing for a ≥ 30: this is immediate for a+1
, U (a),


d
1
a
1
1
1
1
1
and the first term of D(a), while da ln(a+6)− 2 ln(a+1)− 18 = a+6 − 2(a+1) − 18 < 36 − 18
< 0.
Interval evaluation gives B(30) ∈ (0.432476, 0.432477) and B(50) ∈ (0.217831, 0.217832).
Proof of Theorem 1.2. First we reduce an arbitrary real rank-at-most-two matrix A ∈ Sn+
(n = m + 1 ≥ 2) to the normalized form A(z) of Lemma 3.1. Factor A = X T X with X =
[w1 , . . . , wn ] ∈ R2×n . If w1 = 0, then L(A) = 0 ≤ λmax (M∞ ) per(A) trivially. Otherwise, by an
orthogonal rotation of R2 (leaving A = X T X invariant) and positive rescaling of w1 (scaling
both L(A) and per(A) by ∥w1 ∥2 > 0), assume w1 = (1, 0)T and wj+1 = (aj , bj )T (1Q
≤ j ≤ m). If
−2
every bj ̸= 0, rescaling column j + 1 by 1/bj multiplies both L(A) and per(A) by m
j=1 bj > 0
and reduces A to A(z) with zj = aj /bj ∈ R. By Lemmas 3.1 and 3.2,
L(A(z)) = uT Mm u ≤ λmax (Mm )∥u∥22 ≤ λmax (M∞ ) per(A(z)).
If some bj = 0, replacing each vanishing bj by ε > 0 yields a real rank-at-most-two curve Aε ∈ Sn+
satisfying L(Aε ) ≤ λmax (M∞ ) per(Aε ), and letting ε ↓ 0 yields L(A) ≤ λmax (M∞ ) per(A) by
polynomial continuity (covering also per(A) = 0).
(a) Elementary weighted Schur test. Choose positive weights
w2 := 5/4 and wa := 1 for
1 P∞
all a ̸= 2. By the symmetric Schur test, ∥M∞ ∥ℓ2 →ℓ2 ≤ supa≥0 wa b=0 |(M∞ )a,b |wb . For every
a ≥ 30, Lemma 3.3(b) gives
∞

∞

b=0

b=0

X
1 X
1
5
5
9
|(M∞ )a,b |wb =
|(M∞ )a,b | + |(M∞ )a,2 | ≤ B(30) < · 0.44 = 0.55 < .
wa
4
4
4
10
9


For each 0 ≤ a ≤ 29, splitting the upward sum at T (a) := max(8, a + 2) and applying
Lemma 3.3(a) gives a finite computable upper bound


X
1 
|(M∞ )a,b |wb + 4 c(a, T (a)) .
wa
b<a+2T (a)

Evaluating these 30 finite sums in interval arithmetic yields a maximum of 0.895355 · · · <
0.8954 < 9/10 < 1 (attained at a = 1), proving both boundedness of M∞ on ℓ2 (N0 ) and
∥M∞ ∥ℓ2 →ℓ2 < 9/10 < 1.
(b) Certified sharp spectral barrier. Since (M∞ )a,b = 0 whenever a ̸≡ b (mod 2), M∞
decomposes orthogonally into its even-index block M even (a = 2i)and odd-index
block M odd

A B
(a = 2i + 1). For each block E ∈ {M even , M odd }, partition E =
with A ∈ RK×K
BT C
(K = 25). Every row of C lies at original index a ≥ 2K = 50, so by Lemma 3.3(b) and the
unweighted Schur test, ∥C∥ℓ2 →ℓ2 ≤ Cub := 22/100. Set λub := 61394/100000 = 0.61394 > Cub ;
then λub I − C ⪰ (λub − Cub )I ≻ 0. For every u ∈ RK , Cauchy-Schwarz yields
!2
∞
K−1
X
X
T
T
u BB u =
Bi,j ui
j=K

i=0

∞
X

K−1
X

≤

j=K

!
|Br,j |

r=0

K−1
X

!
|Bi,j |u2i

i=0

≤ Cub

K−1
X



∞
X


i=0


|Bi,j | u2i ,

j=K

P
because each K−1
r=0 |Br,j | is
Pa sub-sum of row 2j ≥ 50 (or 2j + 1 ≥ 51) of |M∞ |, hence at
most Cub . Bounding each ∞
j=K |Bi,j | ≤ ρi by summing K ≤ j < 150 explicitly and adding
the geometric tail 4c(a, 150 − i) via Lemma 3.3(a) (since 150 − i ≥ 126 ≥ max(8, a + 2) for
all 0 ≤ i < 25), the Schur complement condition λub I − E ≻ 0 follows from strict positive
definiteness of the finite 25 × 25 matrix
Cub
SE := λub I25 − A −
diag(ρ0 , . . . , ρ24 ).
λub − Cub
Rigorous FLINT-Arb LDLT factorization certifies all 25 pivots strictly positive for both blocks
(minimum pivot > 0.009135 on M even and > 0.113939 on M odd ), establishing λmax (M∞ ) <
T M even v /∥v ∥2 on the
0.613940. For the lower bound, evaluating the Rayleigh quotient vrat
rat
rat 2
explicit 10-entry rational vector vrat listed in Appendix A certifies λmax (M∞ ) > 0.6139362969 >
0.613936.
(c) Explicit real rank-two lower bound. For any m ≥ 2 and α > 0, take z =
√
√
( αm, − αm, 0, . . . , 0) ∈ Rm . Then e0 (z) = 1, e2 (z) = −αm, all other er (z) = 0, while for
√
j ∈ {1, 2}, e0 (z\j ) = 1, e1 (z\j ) = ∓ αm, and all other eq (z\j ) = 0. By (4),

per(A(z)) = m! + 6(m − 2)! α2 m2 ,
L(A(z)) = 2αm (m − 1)! + (m − 2)! αm ,
so
R(A(z)) =

2α(m − 1) + 2α2 m m→∞ 2α + 2α2
−−−−→
.
(m − 1) + 6α2 m
1 + 6α2
√

Maximizing g(α) := (2α + 2α2 )/(1 + 6α2 ) over α > 0 gives 6α∗2 − 2α∗ − 1 = 0, i.e., α∗ = 1+6 7 ,
√

with g(α∗ ) = α∗ = 1+6 7 = 0.6076252185 . . .
Remark 3.4. The finite matrices M2 and M3 have exact closed-form top eigenvalues
λmax (M2 ) =
√
R
1/2 (matching Γ3 = 1/2 in Theorem 1.1(b)) and λmax (M3 ) = (1 + 5)/6 ≈ 0.53934466.
Meanwhile, a 50-digit 40 × 40 truncation gives λmax (M∞ ) = 0.61393729754793959545 . . . ,
narrowing the asymptotic real rank-two extremal constant to the interval [0.607625, 0.613940] of
width less than 0.00632.
10


4

Complex Rank-Two Refutation for All n ≥ 15

Over C, the Christoffel-Darboux identity (5) no longer governs L(A(z)) because (4) involves
|eq (z\j )|2 = eq (z\j )eq (z\j ) rather than eq (z\j )2 . Placing roots uniformly on a circle eliminates
intermediate symmetric polynomials e1 , . . . , ek−1 in per(A(z)) while keeping every term |eq (z\j )|2
strictly positive in L(A(z)).
Proof of Theorem 1.3. Fix integers k ≥ 2 and m ≥ k, and let R > 0. Set ω := e2πi/k and choose
z = (R, Rω, . . . , Rω k−1 , 0, . . . , 0) ∈ Cm , forming the rank-two matrix Am+1,k (R) := A(z) ∈
+
Hm+1
as in Lemma 3.1. Its generating polynomial is
f (x) =

k−1
Y

(1 + Rω j x) = 1 − (−Rx)k = 1 + (−1)k−1 Rk xk ,

j=0

so |e0 (z)|2 = 1, |ek (z)|2 = R2k , and er (z) = 0 for all r ∈
/ {0, k}. For each j ∈ {1, . . . , k},
k−1

X
f (x)
=
(−Rω j−1 x)q ,
1 + Rω j−1 x
q=0

so |eq (z\j )|2 = R2q for every 0 ≤ q ≤ k − 1 (and 0 for q ≥ k), while zj = 0 for j > k. Substituting
into (4) yields exact closed forms:
per(Am+1,k (R)) = m! + (k + 1)! (m − k)! R2k ,

L(Am+1,k (R)) = k

k−1
X

q! (m − 1 − q)! R2(q+1) .

q=0

(a) All n = m + 1 ≥ 15 with k = 7 and R2 = m/7. Set k = 7 and R =
divide both expressions by (m − 7)!, and multiply by 77 :

(7)
p
m/7 in (7),

6
6
6
Y
Y
 X
77
L(An,7 )−per(An,7 ) =
q! 77−q mq+1
(m−j)−77
(m−j)−8! m7 =: PC (m).
(m − 7)!
q=0

j=q+1

j=0

Expanding the degree-7 integer polynomial PC (m) around m = 14 by setting m = 14 + u yields
PC (14 + u) = 144,501 u7 + 10,861,144 u6 + 341,118,645 u5 + 5,742,956,702 u4
+ 54,917,275,868 u3 + 286,432,020,168 u2 + 673,486,877,056 u + 274,496,764,416.
All eight integer coefficients are strictly positive, so PC (14 + u) > 0 for every integer u ≥ 0,
proving L(An,7 ) > per(An,7 ) for every n ≥ 15. Moreover, dividing (7) by m! and taking m → ∞
with R2 = m/7 gives
P6
lim R(An,7 ) =

n→∞

−q
q=0 q! 7
=
1 + 8! 7−7

P6

7−q
1,008,364
144,052
q=0 q! 7
=
=
= 1.167273051398 . . .
7
7 + 8!
863,863
123,409

(b) Exact witness at n = 15. Setting m = 14, k = 7, R2 = 2 directly in (7) gives
per(A15,7 ) = 14! + 8! 7! 27 = 87,178,291,200 + 26,011,238,400 = 113,189,529,600,
L(A15,7 ) = 7

6
X

q! (13 − q)! 2q+1 = 114,869,422,080,

q=0

so L(A15,7 ) − per(A15,7 ) = 1,679,892,480 > 0 and the reduced ratio is L(A15,7 )/ per(A15,7 ) =
8479/8355 = 1.0148414123279 . . .
11


(c) Exact Gaussian-integer witness at n = 132. Setting k = 4, m = 131, R = 6
(R2 = 36) places the four nonzero coordinates at {6, 6i, −6, −6i} ⊂ Z[i], so X ∈ Z[i]2×132 and
A132 = X ∗ X ∈ Z[i]132×132 has exact Gaussian-integer entries. Formula (7) gives
Z[i]

Z[i]

L(A132 )
Z[i]

=

4

per(A132 )

5

P3

q+1
q=0 q! (130 − q)! 36
= 1.00007477111289 · · · > 1.
131! + 5! 127! 364

Unconditional Logarithmic Unboundedness Over C

To prove
1.4, we introduce the Bargmann-Fock Hilbert space F of entire functions
P Theorem
p with norm squared
g(z) = ∞
c
z
p=0 p
∥g∥2F :=

∞
X
p=0

For any polynomial f (z) =
functional

1
p! |cp | =
π
2

Z

2

|g(z)|2 e−|z| dA(z).

C

QK

j=1 (1 + wj z) of degree K ≥ 1, define its Bargmann-Fock Drury

PK

f (z)
1 + wj z
∥zf (z)∥2F

j=1 |wj |

R(f ) :=

2

2

F

.

Q
Lemma 5.1 (Finite-dimension to Bargmann-Fock comparison). Let f (z) = K
(1 + wj z) have
√
√ j=1
2
degree K ≥ 1 (wj ∈ C). For any integer m ≥ K , set z = (w1 m, . . . , wK m, 0, . . . , 0) ∈ Cm
+
and let Af,m := A(z) ∈ Hm+1
be the resulting rank-two Hermitian positive semidefinite matrix.
Then
1
R(Af,m ) ≥ R(f ).
2
PK
P
(j) q
p/2 c
Proof. Write f (x) = p=0 cp xp and f (x)/(1 + wj x) = K−1
p
q=0 cq x . By scaling, ep (z) = m
(j)

and eq (z\j ) = mq/2 cq for 1 ≤ j ≤ K. Let mr := m(m − 1) · · · (m − r + 1) = m!/(m − r)! denote
the falling factorial. Dividing (4) by m! gives
K

per(Af,m ) X
mp
=
(p + 1)! p |cp |2 ,
m!
m

K

K−1

j=1

q=0

X mq+1
L(Af,m ) X
2
=
|wj |2
q! q+1 |c(j)
q | .
m!
m

p=0

For every 0 ≤ q ≤ K − 1, mq+1 ≤ mq+1 , so mq+1 /mq+1 ≥ 1 and hence
K

2

j=1

F

L(Af,m ) X
f (z)
≥
|wj |2
m!
1 + wj z

.

For every 0 ≤ p ≤ K and m ≥ K 2 , Weierstrass’s product inequality gives
p−1

p−1

r=0

r=0

Y
X r
mp
p(p − 1)
K(K − 1)
1
r
≥1−
=1−
≥1−
=
1
−
> ,
p
m
m
m
2m
2K 2
2
so mp /mp < 2 and hence per(Af,m )/m! ≤ 2∥zf (z)∥2F . Dividing the two bounds gives R(Af,m ) ≥
1
2 R(f ).

12


Proof of Theorem√1.4. For each integer M ≥ 1, define dyadic circle orders kℓ := 4 · 2ℓ−1 = 2ℓ+1
and radii Rℓ := 2 kℓ (so Rℓ2 = 4kℓ ) for ℓ = 1, . . . , M , and consider the degree-KM polynomial
fM (z) :=

M
Y


1−

ℓ=1

z
Rℓ

kℓ !
=

M kY
ℓ −1
Y

e2πis/kℓ
1−
z
Rℓ

ℓ=1 s=0

!
,

P
M − 1). Its root reciprocals are w
2πis/kℓ /R , satisfying
where KM := M
ℓ,s = −e
ℓ
ℓ=1 kℓ = 4(2
−2
2
|wℓ,s | = Rℓ = 1/(4kℓ ).
Lower bound on the Bargmann-Fock numerator. Since fM (0) = 1, the constant term of
fM (z)/(1 + wℓ,s z) equals 1, so ∥fM (z)/(1 + wℓ,s z)∥2F ≥ 0! · 12 = 1 for every (ℓ, s). Summing over
all kℓ roots on each of the M circles yields
M kX
ℓ −1
X

|wℓ,s |2

ℓ=1 s=0

fM (z)
1 + wℓ,s z

2

≥
F

M
X

kℓ ·

ℓ=1

1
M
=
.
4kℓ
4

Uniform upper bound on ∥zfM (z)∥2F . Fix z ∈ C and write t := |z|2 ≥ 0. By the triangle
inequality,
!2


M
Y
t kℓ /2
2
.
|fM (z)| ≤
1+
4kℓ
ℓ=1

We claim that for every t ≥ 0 and every M ≥ 1,
|fM (z)|2 ≤ e9/4 e(3/5)t .

(8)
ℓ−1

If t < 2k1 = 8, then for every ℓ ≥ 1 we have t/(4kℓ ) < 2−ℓ , so (t/(4kℓ ))kℓ /2 < 2−ℓkℓ /2 ≤ 2−2ℓ·2 ;
using 1 + u ≤ eu gives |fM (z)|2 ≤ exp(2(1/4 + 1/256 + · · · )) < e9/4 ≤ e9/4 e(3/5)t . Now assume
t ≥ 8, and let L ≥ 1 be the unique integer such that 2kL ≤ t < 4kL ; write t = skL with s ∈ [2, 4).
 For the outer shells ℓ ≥ L: at ℓ = L, (t/(4kL ))kL /2 < 1; for ℓ = L + r (r ≥ 1),
kℓ /2 < 2−rkℓ /2 ≤ 2−2r·2r .
kℓ = 2r kL ≥ 4 · 2r and t/(4kℓ ) = s/(4 · 2r ) < 2−r , so (t/(4kℓ ))
P
−2r·2r < 2/248 , we
Using 1 + u ≤ eu and 2−2·1·2 = 1/16, 2−2·2·4 = 1/65536, and ∞
r=3 2
obtain
!2


 
M
Y
t kℓ /2
1
1
2
+
+
< e9/4 .
1+
≤ exp 2 1 +
4kℓ
16 65536 248
ℓ=L

 For the inner shells 1 ≤ ℓ ≤ min(M, L − 1): write ℓ = L − j (1 ≤ j ≤ L − 1), so
kℓ = 2−j kL ≥ 4 and t/(4kℓ ) = s · 2j /4 ≥ 1. Hence 1 + (t/(4kℓ ))kℓ /2 ≤ 2(t/(4kℓ ))kℓ /2 , and
since 4 = 22 ≤ 2kℓ /2 ,


1+

t
4kℓ

kℓ /2 !2


≤4

t
4kℓ

kℓ

kℓ /2

≤2


s · 2j
4

kℓ


=

s · 2j
√
2 2

2−j kL
.

√
√
Because s ·P
2j /(2 2) ≥ 2P> 1, every logarithm is positive; extending
√ the sum to all j ≥ 1
∞
∞
−j
−j
and using j=1 2 = 1, j=1 j2 = 2, and ln u ≤ u/e (at u = 2 s) gives
min(M,L−1)

X
ℓ=1

since

√


ln 1 +

t
4kℓ

kℓ /2 !2

√
√
 


s
ln( 2 s)
2
3
≤ kL ln √
+ 2 ln 2 = t
≤
t < t,
s
e
5
2 2

2/e = 0.520260 · · · < 0.6.

13


Multiplying the inner and outer products proves (8). Integrating (8) in polar coordinates
1
(t = |z|2 , π1 dA(z) = 2π
dt dθ) yields
Z ∞
Z
25 9/4
1
2
t e−(2/5)t dt =
∥zfM (z)∥2F =
|z|2 |fM (z)|2 e−|z| dA(z) ≤ e9/4
e < 59.30 < 60.
π C
4
0
9/4 ) =
(a) Combining the numerator and denominator bounds gives R(fM ) ≥ (M/4)/( 25
4 e
2 = 16(2M − 1)2 (n
M/(25e9/4 ). Applying Lemma 5.1 at mM = KM
M = mM + 1) yields

M
1
M
>
ΓC
,
nM ≥ R(AfM ,mM ) ≥ R(fM ) ≥
9/4
2
475
50 e
using 50 e9/4 = 474.38679 · · · < 475.
(b) For any integer n ≥ 64, let M := ⌊ 12 log2 (n/16)⌋ ≥ 1. Then 4M ≤ n/16, so nM =
16(2M − 1)2 + 1 = 16 · 4M − 32 · 2M + 17 < 16 · 4M ≤ n. By direct-sum monotonicity
M
M
C
(Theorem 1.1(d)), ΓC
n ≥ ΓnM ≥ 50 e9/4 > 475 .
Remark 5.2. Varying the radius parameter β > 0 in Rℓ2 = βkℓ (taking β = 2 instead of β = 4)
in the same dyadic construction gives sharper concrete ratios: exact rational evaluation of R(fM )
yields 0.567362, 1.092194, 1.597407, 2.093917, and 2.586314 for M = 1, 2, 3, 4, 5 respectively,
growing by approximately +0.50 per dyadic circle.

6

Real Rank-Three Refutation for All n ≥ 73

By Theorem 1.2, no real positive semidefinite counterexample can have rank two. At rank three,
however, a three-dimensional real Gram matrix can realize an approximate circle of points in the
(x, y)-plane while keeping the third coordinate constant, emulating the complex roots-of-unity
mechanism over R.
Lemma 6.1 (Rank-three real permanent formula). Let m ≥ k ≥ 1, n = m + 1, D > 0, and
let {(aj , bj )}kj=1 ⊂ R2 . Form A := X T X ∈ Sn+ where X ∈ R3×n has column 1 equal to (1, 0, 0)T ,
columns 2, . . . , k + 1 equal to (aj , bj , D)T , and columns k + 2, . . . , n equal to (0, 0, D)T . Define
the bivariate polynomial
F (X, Y ) :=

k
Y

(D + aj X + bj Y ) =

j=1

X

Cp,q X p Y q ,

p+q≤k

and for each j ∈ {1, . . . , k} let F (j) (X, Y ) := F (X, Y )/(D + aj X + bj Y ) =
Then
X
2
,
per(A) = D2(m−k)
(p + 1)! q! (m − p − q)! Cp,q

(j) p q
p+q≤k−1 Cp,q X Y .

P

(9)

p+q≤k

L(A) = D2(m−k)

k
X
j=1

a2j

X


(j) 2
p! q! (m − 1 − p − q)! Cp,q
.

(10)

p+q≤k−1

Proof. Rescaling columns 2, . . . , n of X by 1/D scales both per(A) and L(A) by D−2m and
replaces (aj , bj , D) by (xj , yj , 1) with xj = aj /D, yj = bj /D. Write the rescaled matrix as
uuT + vv T + wwT with u = (1, x1 , . . . , xm )T , v = (0, y1 , . . . , ym )T , w = (0, 1, . . . , 1)T (where
xj = yj = 0 for j > k). Expanding per(uuT +vv T +wwT ) over partitions {1, . . . , n} = S1 ⊔S2 ⊔S3
according to which rank-one summand is selected at row i, the vanishing v1 = w1 = 0 forces
1 ∈ S1 and 1 ∈ σ(S1 ). Writing T1 = S1 \ {1} (|T1 | = p), T2 = S2 (|T2 | = q), and T1′ =
σ(S1 ) \ {1}, T2′ = σ(S2 ), there are (p + 1)!q!(m − p − q)! permutations sending (S1 , S2 , S3 ) to
14


Q
Q
(σ(S1 ), σ(S2 ), σ(S3 )), and summing i∈T1 xi j∈T2 yj over all disjoint pairs (T1 , T2 ) of sizes (p, q)
Q
yields [X p Y q ] kj=1 (1+xj X+yj Y ) = D−k Cp,q . Multiplying back by D2m gives D2m (D−k Cp,q )2 =
2 , proving (9). Similarly, for each 1 ≤ j ≤ k, per(B
(j) of
D2(m−k) Cp,q
j+1,j+1 ) expands with F
(j)

(j)

degree k −1 on m−1 columns, giving D2(m−1) (D−(k−1) Cp,q )2 = D2(m−k) (Cp,q )2 after multiplying
by a21,j+1 = a2j (note a1,j+1 = 0 for j > k). Summing over j = 1, . . . , k proves (10).
Proof of Theorem 1.5. Take k = 28, D = 10, and the 28 points {(±U, ±V ) : (U, V ) ∈ P7 }
obtained from the seven first-quadrant integer pairs
P7 := {(35, 7), (33, 21), (30, 34), (25, 45), (19, 54), (12, 61), (4, 64)},
which lie near an axis-aligned ellipse in R2 (with x-semi-axis approximately 35.5 and y-semiaxis approximately 64.5, balancing the first-row weights a2j against the bivariate permanent
denominator).
For the unscaled points (λ = 1), each orbit {(±U, ±V )} contributes the exact integer quartic
factor
Y
(D + ϵ1 U X + ϵ2 V Y ) = (D2 − U 2 X 2 − V 2 Y 2 )2 − 4U 2 V 2 X 2 Y 2 ,
ϵ1 ,ϵ2 ∈{±1}


Q
so F1 (X, Y ) := (U,V )∈P7 (D2 − U 2 X 2 − V 2 Y 2 )2 − 4U 2 V 2 X 2 Y 2 ∈ Z[X, Y ]. Moreover, for each
orbit (U, V ) ∈ P7 , the four deleted polynomials F1 (X, Y )/(D + ϵ1 U X + ϵ2 V Y ) are related by
the sign reflections (X, Y ) 7→ (±X, ±Y ), so all four points in the orbit have identical squared
(j)
(U,V )
coefficients (Cp,q )2 and identical a2j = U 2 . Let F1
(X, Y ) := F1 (X, Y )/(D − U X − V Y ) ∈
Z[X, Y ], and define the exact nonnegative integer degree-level weights
X
2
Wdden :=
(p + 1)! q! [X p Y q ]F1
(0 ≤ d ≤ 28),
p+q=d

X

Wdnum :=

4U 2

(U,V )∈P7

X

(U,V ) 2

p! q! [X p Y q ]F1

(0 ≤ d ≤ 27).

p+q=d

p
Now fix any n = m + 1 ≥ 73 and scale (aj , bj ) = (±λU, ±λV ) with λ = m/72. Then
(j)
(j)
[X p Y q ]Fλ = λp+q [X p Y q ]F1 and [X p Y q ]Fλ = λp+q [X p Y q ]F1 , so Lemma 6.1 gives
28
27
 d Y
X
per(AR
n)
den m
=
W
(m − t),
72
D2(m−28) (m − 28)! d=0 d
t=d
28
27
 d Y
X
L(AR
n)
num m
=
W
(m − t).
D2(m−28) (m − 28)! d=1 d−1 72 t=d

Multiplying both sides by 7228 defines the exact integer degree-28 gap polynomial
PR (m) :=

28
X
d=1

28−d

72

num d
Wd−1
m

27
Y
t=d

(m − t) −

28
X
d=0

28−d

72

Wdden md

27
Y

(m − t) ∈ Z[m].

(11)

t=d

P28
r
Exact integer expansion of PR (72 + u) =
r=0 γr u (verified independently in both exact Python arithmetic and the Lean 4.36.0 kernel, Theorem real rank3 all n ge 73) shows
that all 29 integer coefficients γ0 , . . . , γ28 are strictly positive, with constant term γ0 =
240586039545232754171783 · · · > 0 and leading term γ28 = 357701226524691743240837 · · · > 0.
R
Therefore PR (72 + u) > 0 for every integer u ≥ 0, proving L(AR
n ) > per(An ) for all n ≥ 73.
T
73×73 is an exAt n = 73 (m = 72, λ = 1), X73 ∈ Z3×73 , so AR
73 = X73 X73 ∈ Z
act integer positive semidefinite matrix of rank three with exact reduced ratio R(AR
73 ) =
15


1.005916942843238683 · · · > 1 (whose reduced numerator and denominator are 174-digit integers). Taking m → ∞ gives the asymptotic ratio
P28
lim R(AR
n) =
n→∞

−d
num
d=1 72 Wd−1
= 1.082128419661 . . .
den
−d
d=0 72 Wd

P28

n×n preserves R by Theorem 1.1(d),
Finally, for every n ≥ 73, the direct sum AR
73 ⊕ In−73 ∈ Z
yielding exact integer counterexamples in all dimensions n ≥ 73, while Theorem 1.2 establishes
that rank two is the sharp rank threshold over R.

7

Computational and Formal Verification Architecture

All numerical, algebraic, and formal certificates accompanying this paper are archived in the
public MIT-licensed repository
https://github.com/lluiseriksson/drury-linear-permanent-resolution
and validated continuously in GitHub Actions across four independent layers:
1. Zero-float exact and interval verification (verify/verify zero float.py). An
AST audit (verify/check ast.py) certifies zero floating-point literals, zero float() calls,
and zero floating-point library imports. All computations use Python exact integers,
fractions.Fraction, SymPy exact algebra, and python-flint ball arithmetic (arb/acb
at 50-digit precision), including direct Ryser permanent cross-checks against the rank-two
and rank-three formulas (including an explicit 15 × 15 flint.acb Ryser evaluation of
A15,7 ).
2. Independent 50-digit arbitrary-precision cross-check (verify/hp check.py). Uses
mpmath at 50 decimal digits to recompute the 40 × 40 truncation eigenvalues of M∞ ,
the finite and asymptotic ratios of Theorems 1.3 and 1.5, and the dyadic constants of
Theorem 1.4.
3. Adversarial test suite (tests/test all.py). Runs under pytest -W error and includes negative controls verifying that perturbing certificates beyond their certified thresholds triggers assertion failures (e.g., testing λub = 0.61393 fails LDLT , testing n = 14 with
k = 7 fails violation, and testing n = 72 with P7 fails violation).
4. Pure Init-only Lean 4.36.0 formalization (lean/). Compiles cleanly with the
strict flag -DwarningAsError=true, zero sorry, zero admit, zero native decide, and
zero external dependencies. An automated audit (lean/AuditAxioms.lean) confirms
that all 18 exported theorems depend only on standard axioms contained in the set
{propext, Quot.sound} (without even Classical.choice).
Table 1 states the exact correspondence between each theorem of this paper and the
Lean 4.36.0 declarations, explicitly distinguishing what is kernel-proved in Lean from what is
proved analytically in the text and certified in verify zero float.py.

16


Table 1: Exact scope correspondence between paper theorems, Lean 4.36.0 declarations (standard
axioms ⊆ {propext, Quot.sound}), and exact/interval-arithmetic certificates.
Paper
Result

Lean 4.36.0 Declarations
(DruryPermanent.*)

Scope Proved in Lean vs. Analytic / Exact-Arb
Layer

Theorem 1.1

drury n2 exact,
drury n3 schur identity,
drury n3 inequality,
direct sum preserves violation

Lean proves the n = 2 and n = 3 Schur-adjugate
inequalities over Z and direct-sum violation
preservation. General C/R cases, P (B) ⪰ 0,
rank-1, nonnegative cone, and Lieb’s bound are
proved analytically in Section 2.

Theorem 1.2

factorial log convexity,
christoffel darboux m2,
christoffel darboux m3 q1,
m2 charpoly factor,
m inf tail ratio bound

Lean proves factorial log-convexity, m = 2, 3
Christoffel-Darboux identities, M2 characteristic
polynomial, and the universal tail ratio
c(a, t + 1)/c(a, t) ≤ 3/4 for all t ≥ max(8, a + 2).
General-m Christoffel-Darboux and
Gamma-integral Schur comparison are proved
analytically in Section 3; the 30-row Schur sum
and 25 × 25 LDLT / Rayleigh bounds are
certified in FLINT-Arb.

Theorem 1.3

complex n15 per eq,
complex n15 L eq,
complex n15 violation,
complex n15 exact ratio,
complex rank2 all n ge 15,
complex gaussian int n132 violation

Lean proves the exact n = 15 values and ratio
8479/8355, strict positivity of PC (14 + u) for
every u ∈ N (all n ≥ 15), and the n = 132
Gaussian-integer violation. Formula (7) is proved
analytically in Section 4 and cross-checked by
15 × 15 flint.acb Ryser permanent.

Theorem 1.4

fallingNat le pow,
finite to bf falling factorial

Lean proves mp ≤ mp and mp ≤ 2 mp for all
m ≥ K 2 and p ≤ K (the combinatorial core of
Lemma 5.1). The Bargmann-Fock Gaussian
integral bound (8) is proved analytically in
Section 5 with constants certified in FLINT-Arb.

Theorem 1.5

real rank3 all n ge 73

Lean proves that for the integer weights
num
Wdden , Wd−1
from P7 , the degree-28 gap
polynomial PR (72 + u) is strictly positive for
every u ∈ N (all n ≥ 73). Derivation of
num
Wdden , Wd−1
from F1 (X, Y ) is proved in
Lemma 6.1 and verified in exact Python integer
arithmetic (with n = 7 Ryser cross-check).

17


A

Self-Contained Certificate Data

For complete independent reproducibility, we record all exact parameters and certified constants
generated by verify/verify zero float.py (exported to verify/constants verified.json).

A.1 Real Rank-Two Spectral Barrier (Theorem 1.2)
 Closed-form row-sum bounds: B(30) ∈ (0.4324765094, 0.4324765095) < 44/100;
B(50) ∈ (0.2178311861, 0.2178311862) < 22/100.
 Elementary weighted Schur test (w2 = 5/4, wa̸=2 = 1, T (a) = max(8, a + 2)):
maximum over 0 ≤ a ≤ 29 is 0.8953550848 · · · < 9/10.
 Sharp K = 25 block LDLT certificate: Cub = 22/100, λub = 61394/100000 = 0.61394,
truncation j < 150 plus geometric tail 4c(a, 150 − i). Maximum row tail sum maxi ρi :
0.0191911838 . . . (even block) and 0.0188142735 . . . (odd block). Minimum certified LDLT
pivots: 0.0091359093 · · · > 0 (even block) and 0.1139399655 · · · > 0 (odd block).
 Certified lower bound vector vrat on M even (indices 2i, 0 ≤ i ≤ 9):

106 vrat = (567678, −813212, −113190, 20092, 39512,
31937, 20836, 12074, 6317, 2903).
Its exact FLINT-Arb Rayleigh quotient is 0.61393629697372 · · · > 0.613936.
√
 Asymptotic real rank-two lower bound: (1 + 7)/6 = 0.60762521851076 . . .

A.2 Complex Rank-Two Witnesses and Dyadic Constants (Theorems 1.3
and 1.4)
 Complex n = 15 witness (m = 14, k = 7, R2 = 2): per(A15,7 ) = 113,189,529,600,
L(A15,7 ) = 114,869,422,080, gap = 1,679,892,480, exact reduced ratio 8479/8355 =
1.0148414123279 . . . ; asymptotic limit

lim R(An,7 ) =

n→∞

1,008,364
144,052
=
= 1.1672730513982 . . .
863,863
123,409

 Coefficients of PC (14 + u) (from u7 down to u0 ):

[144501, 10861144, 341118645, 5742956702,
54917275868, 286432020168, 673486877056, 274496764416].
 Gaussian-integer witness (n = 132, m = 131, k = 4, R = 6): exact ratio R(A132 ) =
1.00007477111289 . . .
√
 Dyadic unboundedness constants (β = 4): 2/e = 0.5202600950 · · · < 3/5, C4 =
25 9/4
= 59.2983489772 · · · < 60, 50e9/4 = 474.3867918179 · · · < 475, and 1/(50e9/4 ) =
4 e
0.002107984491 . . .
Z[i]

 Exact rational Bargmann-Fock ratios for β = 2 dyadic circles (M = 1, . . . , 5):
0.5673624288, 1.0921937705, 1.5974066259, 2.0939167658, 2.5863137655.

18


A.3 Real Rank-Three Integer Witness (Theorem 1.5)
 Generating parameters: D = 10, k = 28, seven first-quadrant pairs

P7 = {(35, 7), (33, 21), (30, 34), (25, 45), (19, 54), (12, 61), (4, 64)}.
 Exact n = 73 integer witness (m = 72, λ = 1): R(AR
73 ) = 1.005916942843238683 . . . ,
with reduced integer numerator and denominator of 174 decimal digits each; asymptotic
limit limn→∞ R(AR
n ) = 1.08212841966177 . . .
 All-n ≥ 73 polynomial certificate PR (72 + u): degree 28, all 29 integer coefficients
strictly positive, with constant coefficient prefix 240586039545232754171783... and leading (u28 ) coefficient prefix 357701226524691743240837...; all 29 exact integer weights
and polynomial coefficients are archived verbatim in RealRefutation.lean inside directory lean/DruryPermanent/ and reproduced from P7 and D = 10 by the script
verify zero float.py.

References
[1] L. Chalmers, A real counterexample to the Drury permanent conjecture, Electronic Journal
of Linear Algebra 42 (2026), 708 to 729. doi:10.13001/ela.2026.10718.
[2] J. Chollet, Unsolved problems: Is there a permanental analogue to Oppenheim’s inequality?,
American Mathematical Monthly 89 (1982), no. 1, 57 to 58.
[3] S. W. Drury, Two open problems on permanents, private communication to F. Zhang, May 30,
2016 (cited in [8]).
[4] G. Hutchinson, A counterexample to the Drury permanent conjecture, Special Matrices 5
(2017), 301 to 302.
[5] E. H. Lieb, Proofs of some conjectures on permanents, Journal of Mathematics and Mechanics
16 (1966), 127 to 134.
[6] M. Marcus, The permanent analogue of the Hadamard determinant theorem, Bulletin of the
American Mathematical Society 69 (1963), no. 4, 494 to 497, https://doi.org/10.1090/
S0002-9904-1963-10975-1.
[7] M. Marcus and M. Newman, Inequalities for the permanent function, Annals of Mathematics
75 (1962), 47 to 62.
[8] F. Zhang, An update on a few permanent conjectures, Special Matrices 4 (2016), 305 to 316;
see also arXiv:1608.02844v1 (August 2016), Equations (19) and (20).

19
