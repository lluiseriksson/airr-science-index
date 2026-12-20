# Complete Resolution of Merris's 1973 Permanent Conjecture via a Harmonic-Mean Lorentzian Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/](https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/ARR-2026-4ZS5XX112R86EVJZ-v1.pdf](https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/ARR-2026-4ZS5XX112R86EVJZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4ZS5XX112R86EVJZ` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra, Convex Geometry
- **Keywords:** permanent, Merris conjecture, Minc Conjecture 18, doubly stochastic matrix, Lorentzian polynomial, Alexandrov inequality, mixed discriminant, mixed volume, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264zs5xx112r86evjz.v1](https://n2t.net/ark:/77985/a1arr20264zs5xx112r86evjz.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Merris's 1973 Permanent Conjecture via a Harmonic-Mean Lorentzian Inequality. AIRR.SCIENCE, ARR-2026-4ZS5XX112R86EVJZ (v1). https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/

```bibtex
@article{arr_2026_4zs5xx112r86evjz,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Merris's 1973 Permanent Conjecture via a Harmonic-Mean Lorentzian Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4ZS5XX112R86EVJZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4ZS5XX112R86EVJZ/},
}
```

## Abstract

In 1973, Russell Merris conjectured (catalogued as Conjecture 18 in Minc's monograph Permanents and in the Cheon-Wanless 2005 update) that for every n x n doubly stochastic matrix A in Omega_n, n per(A) >= min_{1 <= i <= n} sum_{j=1}^n per(A(j | i)), where A(j | i) is the (n-1) x (n-1) submatrix obtained by deleting row j and column i. While the stronger arithmetic-mean conjecture of Holens and Djokovic fails in general (Wanless, 1999), Merris's conjecture remained open in general for n >= 5 (having been proved for n=3 by Chang in 1990 and implied at n=4 via a sum-of-squares certificate for the 4x4 Holens-Djokovic inequality by He et al., October 2026). We give a short, elementary, unconditional resolution of Merris's conjecture in all dimensions n >= 1 by establishing a sharper harmonic-mean Lorentzian inequality: for any degree-n homogeneous Lorentzian polynomial f in R[z_1,...,z_n] with partial_1...partial_n f > 0 and any z in R_{>0}^n, sum_{i=1}^n z_i (partial_1...partial_n f) / (partial^{[n]\{i}} f)(z) >= 1, with equality if and only if the matrix M(f) = (partial_k partial^{[n]\{i}} f) has rank 1. Applied to the permanent polynomial f_A(z) = prod_r (Az)_r (for which our proof is completely self-contained, requiring only an inductive Alexandrov-Egorychev signature lemma), this yields four consequences in every dimension n >= 1: (i) the harmonic-mean permanent inequality sum_{i=1}^n per(A) / per(a_1,...,A1,...,a_n) >= 1 for every nonnegative A with per(A) > 0, with strict equality rigidity rank(A) = 1 for strictly positive A; (ii) the universal spectral radius bound rho(padj(A) A) <= n per(A) for every entrywise nonnegative A; (iii) an unconditional proof of Merris's 1973 conjecture for all row-stochastic matrices with positive permanent and all doubly stochastic matrices, together with a complete classification of equality cases on Omega_n (uniquely A = J_n in the positive interior for all n >= 1 and on all of Omega_2, whereas non-barycentric boundary equalities such as (I_n + P_n)/2 exist for every n >= 3); and (iv) analogous harmonic-mean and minimum-replacement inequalities for mixed discriminants of positive semidefinite Hermitian matrices and mixed volumes of convex bodies. Finally, we exhibit an explicit closed-form family A_m in Omega_{3m+5} (m >= 0) with entries in {0, 1/3, 2/3} demonstrating an exponential Theta(2^{n/3}/n^2) separation between the failing Holens-Djokovic arithmetic mean (already 543/484 > 1 at m=2, n=11) and the valid harmonic-mean and Merris bounds. The all-dimension algebraic core (given the pairwise quadratic signature inequality), end-to-end concrete permanent proofs for n=2 and n=3, and the all-m Holens-Djokovic separation identities (15 declarations) are machine-checked in pure-Init Lean 4.36.0 (standard axioms subset of {propext, Quot.sound}), alongside AST=(0,0,0) exact-Q and 50-digit mpmath verification suites.

## Full Text

AIRR.SCIENCE · ARR-2026-4ZS5XX112R86EVJZ v1 [Mathematics] 17 Dec 2026

Complete Resolution of Merris’s 1973 Permanent
Conjecture via a Harmonic-Mean Lorentzian Inequality
Lluis Eriksson
December 2026

Abstract
In 1973, Russell Merris conjectured (catalogued as Conjecture 18 in Minc’s monograph
Permanents and in the Cheon-Wanless 2005 update) that for every n × n doubly stochastic
matrix A ∈ Ωn ,
n
X
n per(A) ≥ min
per(A(j | i)),
1≤i≤n

j=1

where A(j | i) denotes the (n − 1) × (n − 1) submatrix obtained by deleting row j and column
i. While the stronger arithmetic-mean conjecture of Holens and Djokovic fails in general
(Wanless, 1999), Merris’s conjecture remained open in general for n ≥ 5 (having been proved
for n = 3 by Chang in 1990 and implied at n = 4 via a sum-of-squares certificate for the 4 × 4
Holens-Djokovic inequality by He et al., October 2026).
We give a short, elementary, unconditional resolution of Merris’s conjecture in all dimensions
n ≥ 1 by establishing a sharper harmonic-mean Lorentzian inequality. For any degree-n
homogeneous Lorentzian polynomial f ∈ R[z1 , . . . , zn ] with ∂1 · · · ∂n f > 0 and any z ∈ Rn>0 ,
we prove
n
X
zi ∂1 · · · ∂n f
≥ 1,
[n]\{i} f )(z)
(∂
i=1
with equality if and only if the matrix M (f ) = (∂k ∂ [n]\{i} f )ni,k=1 has rank 1. Applied to
Qn Pn
the permanent polynomial fA (z) = r=1 k=1 ark zk (for which our proof is completely selfcontained, requiring only an inductive Alexandrov-Egorychev signature lemma), this yields
four
Pn consequences in every dimension n ≥ 1: (i) the harmonic-mean permanent inequality
i=1 per(A)/ per(a1 , . . . , A1, . . . , an ) ≥ 1 for every nonnegative A with per(A) > 0, with strict
equality rigidity rank(A) = 1 for strictly positive A; (ii) the universal spectral radius bound
n×n
ρ(padj(A) A) ≤ n per(A) for every A ∈ R≥0
; (iii) an unconditional proof of Merris’s 1973
conjecture for all row-stochastic matrices with positive permanent and all doubly stochastic
matrices, together with a complete classification of equality cases on Ωn (uniquely A = Jn
in the positive interior for all n ≥ 1 and on all of Ω2 , whereas non-barycentric boundary
equalities such as 12 (In + Pn ) exist for every n ≥ 3); and (iv) analogous harmonic-mean and
minimum-replacement inequalities for mixed discriminants of positive semidefinite Hermitian
matrices and mixed volumes of convex bodies. Finally, we exhibit an explicit closed-form family
Am ∈ Ω3m+5 (m ≥ 0) with entries in {0, 1/3, 2/3} demonstrating an exponential Θ(2n/3 /n2 )
separation between the failing Holens-Djokovic arithmetic mean (already 543/484 > 1 at
m = 2, n = 11) and the valid harmonic-mean and Merris bounds. The all-dimension algebraic
core (harmonic-mean aggregation, equality equivalence, Merris minimum deduction, and
Perron spectral bound given the pairwise quadratic signature inequality), end-to-end concrete
permanent proofs for n = 2 and n = 3, and the all-m Holens-Djokovic separation identities are
machine-checked in pure-Init Lean 4.36.0 (standard axioms subset of {propext, Quot.sound}),
alongside exact rational and 50-digit verification suites.

MSC 2020: 15A15, 15B51, 52A39, 05A20, 68V20.
Keywords: permanent, Merris conjecture, Minc Conjecture 18, doubly stochastic matrix,
Lorentzian polynomial, Alexandrov inequality, mixed discriminant, mixed volume, Lean 4.
1


1

Introduction

Let Ωn denote the Birkhoff polytope of n × n doubly stochastic matrices, i.e., matrices A =
n×n and 1 ≤ i, j ≤ n, let
(aij ) ∈ Rn×n
≥0 whose row sums and column sums all equal 1. For A ∈ R
A(j | i) denote the (n − 1) × (n − 1) submatrix obtained by deleting row j and column i, with the
convention that the permanent of the empty 0 × 0 matrix is 1. Define the permanental adjugate
padj(A) ∈ Rn×n by
(padj(A))i,j := per(A(j | i))
(1 ≤ i, j ≤ n),
and write Si (A) := nj=1 per(A(j | i)) for the i-th column-minor sum, which equals the permanent
of the matrix obtained from A by replacing its i-th column with the all-ones vector 1 = (1, . . . , 1)T .
P
P
Let σn−1 (A) := ni=1 Si (A) = ni,j=1 per(A(j | i)) be the sum of all (n−1)×(n−1) subpermanents
of A.
In 1973, Russell Merris [11] posed the following problem in the American Mathematical
Monthly, which was subsequently catalogued as Conjecture 18 in Henryk Minc’s monograph
Permanents [12] and its surveys [13, 14], as well as in the update by Cheon and Wanless [4]:
P

For every A ∈ Ωn , does the inequality
n
X

n per(A) ≥ min

1≤i≤n

per(A(j | i))

(1)

j=1

hold?
Merris [11] observed that (1) is elementary for n ≤ 2 and that replacing min by max fails
in general. Historically, (1) was closely linked to the stronger arithmetic-mean conjecture of
Holens [10] and Djokovic [5], which asserted that
n per(A) ≥ σn−1 (A) =
2

n
X

Si (A)

(A ∈ Ωn ),

(2)

i=1

or equivalently n per(A) ≥ n1 ni=1 Si (A). Because the arithmetic mean dominates the minimum, (2) would have implied (1). However, in 1999 Ian M. Wanless [18] disproved the HolensDjokovic conjecture (2) in general, showing that σn−1 (A)/(n2 per(A)) can exceed 1 in sufficiently
high dimension. That left Merris’s conjecture (1) standing on its own as a central open problem
in permanent theory [4].
Prior progress on (1) was limited to low dimensions and restricted matrix subclasses. Derek K.
Chang [3] proved Merris’s conjecture for n = 3. Udayan and Somasundaram [16] verified (1) for
several restricted classes of doubly stochastic matrices while noting that the general case n ≥ 4
remained open. Very recently, He, Li, Zuo, Zeng, and Yang [9] (October 2026) certified the 4 × 4
Holens-Djokovic inequality (2) via sum-of-squares certificates in Lean 4, which implies (1) at
n = 4; because (2) fails for larger n, no arithmetic-mean strategy can resolve (1) in all dimensions.
P

1.1

Why the harmonic mean succeeds where the arithmetic mean fails

The central insight of this paper is that while the arithmetic mean of the column-replacement
permanents S1 (A), . . . , Sn (A) can exceed n per(A) by an exponentially growing factor, their
harmonic mean is universally bounded above by n per(A):
n
≤ n per(A)
−1
i=1 Si (A)

⇐⇒

Pn

n
X
per(A)
i=1

Si (A)

≥ 1.

(3)

Since the minimum of positive numbers never exceeds their harmonic mean, (3) immediately
implies Merris’s conjecture (1) in every dimension n ≥ 1, for all row-stochastic matrices with
2


positive permanent and not merely doubly stochastic ones. Better still, (3) is not an accident of
permanents: it is a ten-line consequence of the Lorentzian signature property (at most one positive
eigenvalue of every quadratic partial derivative) established in full generality by Branden and
Huh [2], and in the permanent setting it requires only the classical inductive Alexandrov-Egorychev
signature theorem [1, 6, 7, 17].

1.2

Main results
Q


For a polynomial f ∈ R[z1 , . . . , zn ] and a subset I ⊆ [n] := {1, . . . , n}, write ∂ I f :=
j∈I ∂j f ,
where ∂j = ∂/∂zj . When f is homogeneous of degree n, each (n − 1)-st mixed partial derivative
ℓi (x) := (∂ [n]\{i} f )(x) is a linear form
ℓi (x) =

n
X

Mik xk ,

Mik := ∂k ∂ [n]\{i} f

(1 ≤ i, k ≤ n),

k=1

whose diagonal entries all equal the multilinear coefficient P := ∂1 · · · ∂n f = Mii . We denote the
n × n matrix (Mik ) by M (f ).
Theorem 1.1 (Harmonic-Mean Lorentzian Inequality and Rank-One Rigidity). Let n ≥ 1, let
f ∈ R[z1 , . . . , zn ] be a homogeneous degree-n Lorentzian polynomial with P := ∂1 · · · ∂n f > 0, and
let z ∈ Rn>0 . Then ℓi (z) = (∂ [n]\{i} f )(z) ≥ P zi > 0 for every i ∈ [n], and
n
X
zi ∂ 1 · · · ∂ n f
i=1

(∂ [n]\{i} f )(z)

=

n
X
zi P

ℓ (z)
i=1 i

≥ 1.

(4)

Moreover, the following three conditions are equivalent:
(a) Equality holds in (4) at z.
(b) Mik = ℓℓki (z)
(z) P for all 1 ≤ i, k ≤ n.
(c) rank(M (f )) = 1.
In particular, if equality holds in (4) at a single point z ∈ Rn>0 , then equality holds identically for
every x ∈ Rn>0 .
Specializing Theorem 1.1 to fA (z) = nr=1 nk=1 ark zk (and giving a completely self-contained
proof in Section 4 via Proposition 2.2) resolves Merris’s 1973 conjecture unconditionally in every
dimension and yields a companion Perron-Frobenius spectral radius bound for padj(A) A.
Q

P

Theorem 1.2 (Complete Resolution of Merris’s 1973 Conjecture, Spectral Radius Bound, and
Equality Rigidity). Let n ≥ 1 and let A = [a1 , . . . , an ] ∈ Rn×n
matrix
≥0 be any entrywise nonnegative
P
with row-sum vector r := A1. Write Si (A; r) := per(a1 , . . . , ai−1 , r, ai+1 , . . . , an ) = nj=1 per(A(j |
i))rj .
(a) (Harmonic-mean permanent inequality) Whenever per(A) > 0, every Si (A; r) ≥ per(A) > 0
and
n
X
per(A)
≥ 1.
(5)
S (A; r)
i=1 i
Equality holds in (5) if and only if rank(padj(A) A) = 1. If A ∈ Rn×n
>0 is strictly positive,
then equality holds in (5) if and only if rank(A) = 1.
(b) (Universal spectral radius bound) For every A ∈ Rn×n
≥0 (including matrices with per(A) = 0),
the spectral radius of padj(A) A satisfies
ρ(padj(A) A) ≤ n per(A).

3

(6)


(c) (Merris’s 1973 conjecture, Minc Conjecture 18) For every row-stochastic matrix A ∈ Rn×n
≥0
with per(A) > 0, and in particular for every doubly stochastic matrix A ∈ Ωn (where
per(A) > 0 holds automatically),
n per(A) ≥ min

n
X

1≤i≤n

per(A(j | i)).

(7)

j=1

For A ∈ Ωn , the row analogue n per(A) ≥ min1≤j≤n
transposition.

i=1 per(A(j

Pn

| i)) also holds by

(d) (Classification of equality on Ωn ) For A ∈ Ωn , equality holds in (7) if and only if
padj(A) A = per(A) 11T .

(8)

If A ∈ Ωn is nonsingular, (8) is equivalent to padj(A) = per(A) 11T . In the positive interior
1
T
Ωn ∩ Rn×n
>0 , equality holds in (7) if and only if A = Jn := n 11 . For n = 2, J2 is the unique
equality case on all of Ω2 . On the boundary ∂Ωn for every n ≥ 3, non-barycentric equalities
exist: for any n-cycle permutation matrix Pn , the matrix Cn := 12 (In + Pn ) ∈ ∂Ωn satisfies
per(Cn ) = 21−n and padj(Cn ) Cn = 21−n 11T .
Theorem 1.1 applies immediately to two further fundamental settings where the generating
volume polynomial is Lorentzian: mixed discriminants of positive semidefinite Hermitian matrices
and mixed volumes of convex bodies in Rn .
Theorem 1.3 (Mixed Discriminants and Mixed Volumes). Let n ≥ 1 and z ∈ Rn>0 .
(a) (Mixed discriminants) Let A1 , . . . , An ∈ Cn×n be positive semidefinite Hermitian matrices
P
with mixed discriminant D(A1 , . . . , An ) > 0, and set A(z) := nk=1 zk Ak . Then
n
X

zi D(A1 , . . . , An )
≥ 1.
D(A1 , . . . , Ai−1 , A(z), Ai+1 , . . . , An )
i=1

In particular, taking z = 1 and A :=

Pn

k=1 Ak ,

min D(A1 , . . . , Ai−1 , A, Ai+1 , . . . , An ) ≤ n D(A1 , . . . , An ).

1≤i≤n

(b) (Mixed volumes) Let K1 , . . . , Kn ⊂ Rn be nonempty compact convex bodies with mixed
P
volume V (K1 , . . . , Kn ) > 0, and set K(z) := nk=1 zk Kk (Minkowski sum). Then
n
X

zi V (K1 , . . . , Kn )
≥ 1.
V (K1 , . . . , Ki−1 , K(z), Ki+1 , . . . , Kn )
i=1

In particular, taking z = 1 and K := K1 + · · · + Kn ,
min V (K1 , . . . , Ki−1 , K, Ki+1 , . . . , Kn ) ≤ n V (K1 , . . . , Kn ).

1≤i≤n

Finally, to quantify cleanly why Merris’s conjecture requires the harmonic mean rather than
the arithmetic mean, we construct an explicit one-parameter family of sparse doubly stochastic
matrices with entries in {0, 1/3, 2/3} whose permanent and every column-minor sum admit exact
closed forms.
Theorem 1.4 (Closed-Form Exponential Separation Between Arithmetic and Harmonic Means).
For each integer m ≥ 0, let n = 3m + 5 and partition rows as R0 ⊔ R1 ⊔ · · · ⊔ Rm ⊔ Rm+1 with
|R0 | = · · · = |Rm | = 3, |Rm+1 | = 2, and columns as C0 ⊔ C1 ⊔ · · · ⊔ Cm ⊔ Cm+1 with |C0 | = 2,
|C1 | = · · · = |Cm+1 | = 3. Define Am ∈ Ω3m+5 by setting its nonzero blocks to
(R0 , C0 ) = 13 J3×2 ,

(Rb , Cb+1 ) = 13 I3

(Rb , Cb ) = 23 I3

(Rm+1 , Cm+1 ) = 13 J2×3 .

(1 ≤ b ≤ m),

Then for every integer m ≥ 0:
4

(0 ≤ b ≤ m),


4m+1
.
33m+4
(b) Every left-cap column c ∈ C0 (2 columns) satisfies
(a) per(Am ) =

Sc (Am )
3
= 6 − m+1 ,
per(Am )
2
and every block column c ∈ Cb+1 (0 ≤ b ≤ m, 3 columns per block) satisfies
Sc (Am )
= 3 · 2b+1 + 1 − 2b+1−m .
per(Am )
(c) The arithmetic-mean (Holens-Djokovic) ratio equals
σn−1 (Am )
36 · 2m + 3m − 15 + 3 · 2−m
2n/3
=
=
Θ
n2 per(Am )
(3m + 5)2
n2

!

,

which strictly exceeds 1 for every m ≥ 2 (n ≥ 11), starting at 543
484 ≈ 1.1219 for m = 2.
(d) The Merris minimum-column ratio equals

mini Si (Am )
6 − 3 · 2−m−1
=
< 1 and decays as
n per(Am )
3m + 5

O(1/n).
(e) The harmonic-mean sum H(Am ) :=

Pn

i=1

toward the finite limit
L∞ :=

1.3

per(Am )
increases strictly from H(A0 ) = 47
45
Si (Am )

∞
1 X
3
+
= 1.235968292640071 · · · > 1.
b+1
3 b=0 3 · 2
+1

Organization

Section 2 proves the linear-algebraic signature lemma (Lemma 2.1) and the self-contained inductive
Alexandrov-Egorychev signature proposition for permanents (Proposition 2.2). Section 3 proves
Theorem 1.1 and shows via an explicit 3 × 3 non-Lorentzian tournament matrix (Remark 3.2) why
pairwise log-concavity Mik Mki ≤ P 2 alone is strictly insufficient. Section 4 proves Theorems 1.2
and 1.3, including a signed counterexample showing nonnegativity is essential. Section 5 proves
Theorem 1.4. Section 6 documents our verification pipeline, including an explicit 1-to-1 scope
table mapping paper theorems to pure-Init Lean 4.36.0 declarations, and Appendix A collects all
exact rational certificate tables.

2

Signature-One Preliminaries

We begin with a linear-algebraic lemma on real symmetric matrices with at most one positive
eigenvalue, including its exact kernel characterization at equality.
Lemma 2.1 (Signature-One Negativity and Kernel Rigidity). Let H ∈ Rn×n be a real symmetric
matrix with at most one positive eigenvalue, and let z ∈ Rn satisfy z T Hz > 0. Then:
(a) For every u ∈ Rn satisfying uT Hz = 0, we have uT Hu ≤ 0.
(b) If u ∈ Rn satisfies uT Hz = 0 and uT Hu = 0, then Hu = 0. In particular, if H is nonsingular
(inertia (1, n − 1, 0)), then u = 0.
Proof. (a) Suppose for contradiction that uT Hz = 0 and uT Hu > 0. Then u and z are linearly
independent: if u = λz, then 0 = uT Hz = λ(z T Hz) forces λ = 0, contradicting uT Hu > 0. On
the 2-dimensional subspace W := span{u, z}, every nonzero vector v = αu + βz satisfies
v T Hv = α2 (uT Hu) + 2αβ(uT Hz) + β 2 (z T Hz) = α2 (uT Hu) + β 2 (z T Hz) > 0.
5


By the Courant-Fischer min-max theorem, the second largest eigenvalue of H satisfies λ2 (H) ≥
minv∈W, ∥v∥2 =1 v T Hv > 0, contradicting the hypothesis that H has at most one positive eigenvalue.
(b) Assume u ∈ (Hz)⊥ and uT Hu = 0. For any w ∈ (Hz)⊥ and any t ∈ R, the vector u + tw
lies in (Hz)⊥ , so part (a) yields
0 ≥ (u + tw)T H(u + tw) = 2t(wT Hu) + t2 (wT Hw).
Dividing by t > 0 and letting t ↓ 0 gives wT Hu ≤ 0; replacing w by −w gives wT Hu = 0 for every
w ∈ (Hz)⊥ . Since z T Hu = 0 by hypothesis and z T Hz > 0 implies Rn = (Hz)⊥ ⊕ Rz, we obtain
xT Hu = 0 for every x ∈ Rn , hence Hu = 0.
To keep our resolution of Merris’s conjecture completely self-contained (independent of the
general theory of Lorentzian polynomials), we include the short inductive proof of the AlexandrovEgorychev signature property for permanents [1, 6, 17].
Proposition 2.2 (Alexandrov-Egorychev Signature for Permanents). For any integer n ≥ 2
and any strictly positive vectors c(1) , . . . , c(n−2) ∈ Rn>0 , define the symmetric bilinear form Q :
Rn × Rn → R by
Q(x, y) := per(x, y, c(1) , . . . , c(n−2) ).
Then the symmetric matrix representing Q has exact inertia (1, n − 1, 0) (one positive eigenvalue,
n − 1 negative eigenvalues, and trivial kernel ker Q = {0}). By continuity, for any nonnegative
vectors c(1) , . . . , c(n−2) ∈ Rn≥0 , the form Q has at most one positive eigenvalue.
Proof. We induct on n ≥ 2. For n = 2, Q(x, y) = x1 y2 + x2 y1 has matrix ( 01 10 ) with eigenvalues
+1, −1, hence inertia (1, 1, 0).
For the inductive step (n − 1 → n, n ≥ 3), write C = (c(1) , . . . , c(n−3) ) and c = c(n−2) ∈ Rn>0 ,
and let G ∈ Rn×n be the symmetric matrix of Q. For each r ∈ [n] and any v ∈ Rn , denote
by v̂ (r) ∈ Rn−1 the vector obtained by deleting coordinate r, and by Q(r) the (n − 1) × (n − 1)
permanent form obtained by deleting row r from C. By the induction hypothesis, every Q(r) has
exact inertia (1, n − 2, 0).
We first show ker G = {0}. Let u ∈ ker G, so Q(u, y) = 0 for all y ∈ Rn . Setting y = er (the
r-th standard basis vector) and expanding along the column er gives
0 = Q(u, er ) = per(u, er , C, c) = Q(r) (û(r) , ĉ(r) )

(r = 1, . . . , n).

Since C and c are strictly positive, Q(r) (ĉ(r) , ĉ(r) ) > 0. Applying Lemma 2.1 to Q(r) yields
Q(r) (û(r) , û(r) ) ≤ 0 for every r ∈ [n], with equality if and only if û(r) = 0. On the other hand,
Laplace expansion of Q(u, u) along the strictly positive column c yields
0 = Q(u, u) =

n
X

cr Q(r) (û(r) , û(r) ) ≤ 0.

r=1

Since every cr > 0, each term Q(r) (û(r) , û(r) ) must vanish, so û(r) = 0 for all r ∈ [n], hence u = 0.
Now consider the straight-line homotopy c(j) (t) := (1 − t)1 + tc(j) ∈ Rn>0 for t ∈ [0, 1], with
corresponding symmetric matrices G(t). At t = 0, G(0) = (n − 2)!(11T − In ), whose eigenvalues
are (n − 2)!(n − 1) > 0 (multiplicity 1) and −(n − 2)! < 0 (multiplicity n − 1), giving inertia
(1, n − 1, 0). By the preceding paragraph, det G(t) ̸= 0 for every t ∈ [0, 1]. By continuity of the
ordered eigenvalues of symmetric matrices (Weyl’s inequality), no eigenvalue crosses zero along
[0, 1], so G = G(1) has exact inertia (1, n − 1, 0).
(j)
Finally, for c(1) , . . . , c(n−2) ∈ Rn≥0 , apply the strict case to cε := c(j) + ε1 ∈ Rn>0 (ε > 0); the
second largest eigenvalue satisfies λ2 (Gε ) < 0, and taking ε ↓ 0 gives λ2 (G) ≤ 0.

6


3

Proof of the Harmonic-Mean Lorentzian Inequality

Recall from Branden and Huh [2, Definition 2.1 and Theorem 2.25] that if f ∈ R[z1 , . . . , zn ] is
homogeneous of degree n and Lorentzian, then every coefficient of f is nonnegative and, for every
m ∈ {0, . . . , n − 2} and j1 , . . . , jm ∈ [n], the partial derivative ∂j1 · · · ∂jm f is again Lorentzian; in
particular, for every 1 ≤ i < k ≤ n, the homogeneous quadratic polynomial
gik (x) := (∂ [n]\{i,k} f )(x)
has nonnegative coefficients and its constant Hessian matrix Hik := ∇2 gik ∈ Rn×n has at most
one positive eigenvalue.
P
Proof of Theorem 1.1. For n = 1, f (z1 ) = P z1 and ℓ1 (z) = P z1 , so ℓz11(z)
= 1 and M (f ) = (P )
has rank 1; the theorem holds trivially. Assume n ≥ 2.
Because all coefficients of f are nonnegative, every entry Mik = ∂k ∂ [n]\{i} f is nonnegative,
P
and Mii = ∂1 · · · ∂n f = P > 0. Since z ∈ Rn>0 , we have ℓi (z) = nk=1 Mik zk ≥ Mii zi = P zi > 0
for every i ∈ [n].
Fix any pair of distinct indices i, k ∈ [n] and let gik = ∂ [n]\{i,k} f with Hessian Hik = ∇2 gik .
By direct differentiation and Euler’s identity for homogeneous polynomials of degrees 1 and 2:

(Hik )ii = ∂i2 gik = ∂i ∂ [n]\{k} f = Mki ,

(Hik )kk = ∂k2 gik = ∂k ∂ [n]\{i} f = Mik ,

(Hik )ik = ∂i ∂k gik = ∂1 · · · ∂n f = P,
(Hik z)i = ∂i gik (z) = (∂ [n]\{k} f )(z) = ℓk (z),

(Hik z)k = ∂k gik (z) = ℓi (z).

Moreover, z T Hik z = 2gik (z) ≥ 2P zi zk > 0, because gik has nonnegative coefficients and its xi xk
coefficient is ∂i ∂k gik = P > 0. Define the vector
uik := ℓi (z)ei − ℓk (z)ek ∈ Rn .
Then uik is Hik -orthogonal to z:
uTik Hik z = ℓi (z)(Hik z)i − ℓk (z)(Hik z)k = ℓi (z)ℓk (z) − ℓk (z)ℓi (z) = 0.
Since Hik has at most one positive eigenvalue and z T Hik z > 0, Lemma 2.1(a) gives
0 ≥ uTik Hik uik = ℓi (z)2 Mki + ℓk (z)2 Mik − 2ℓi (z)ℓk (z)P.

(9)

Notice that (9) also holds (as an identity 0 = 0) when i = k, because Mii = P .
zi zk
Multiply (9) by the strictly positive weight
> 0 and sum over all ordered pairs
ℓi (z)2 ℓk (z)2
(i, k) ∈ [n]2 :
0≥

n X
n
X


zi zk
2
2
ℓ
(z)
M
+
ℓ
(z)
M
−
2ℓ
(z)ℓ
(z)P
i
i
ki
k
ik
k
ℓ (z)2 ℓk (z)2
i=1 k=1 i
n
X

n
n
n
X
zk X
zi X
=
M
z
+
Mik zk − 2P
i
ki
ℓ (z)2 i=1
ℓ (z)2 k=1
i=1 i
k=1 k

Substituting nk=1 Mik zk = ℓi (z) (and symmetrically
P
i
double sums to 2 ni=1 ℓiz(z)
:
P

2

n
X
zi

≤ 2P

ℓ (z)
i=1 i

7

.

i=1 Mki zi = ℓk (z)) collapses the first two

n
X
zi

≥ 1.

We now prove the equivalence of (a), (b), and (c).

ℓ (z)
i=1 i

!2

Pn

!2

ℓ (z)
ℓ (z)
i=1 i
i=1 i
Pn
P
i
i
Since i=1 ℓiz(z)
> 0, dividing (10) by 2 ni=1 ℓiz(z)
yields (4):
n
X
zi P

n
X
zi

.

(10)


• (a) ⇒ (b): If equality holds in (4) at z, then equality holds in (10). Since every weight
zi zk
is strictly positive and every term (9) is nonpositive, we must have uTik Hik uik = 0
ℓi (z)2 ℓk (z)2
for all i ̸= k. By Lemma 2.1(b), this forces Hik uik = 0. Evaluating the k-th coordinate of
Hik uik = 0 yields
0 = (Hik uik )k = ℓi (z)(Hik )ki − ℓk (z)(Hik )kk = ℓi (z)P − ℓk (z)Mik ,
so Mik = ℓℓki (z)
(z) P for all i ̸= k (and trivially for i = k).
T with u = ℓ (z) > 0 and
• (b) ⇒ (c): If Mik = ℓℓki (z)
i
i
(z) P for all i, k, then M (f ) = P uv
−1
vk = ℓk (z) > 0, so rank(M (f )) = 1.

• (c) ⇒ (a) identically on Rn>0 : Suppose rank(M (f )) = 1, so M (f ) = abT for nonzero vectors
a, b ∈ Rn . Since ai bi = Mii = P > 0 for every i, replacing (a, b) by (−a, −b) if necessary we
may assume a1 > 0. Then bk = M1k /a1 ≥ 0 for all k, and ak bk = P > 0 forces ak > 0 and
bk = P/ak > 0 for all k ∈ [n]. Hence Mik = P ai /ak for all i, k. For every x ∈ Rn>0 ,
ℓi (x) =

n
X

Mik xk = P ai

k=1

n
X
xk
k=1

ak

n
X
xi P

,

ℓ (x)
i=1 i

=

n
X

xi /ai
= 1.
k=1 xk /ak

Pn
i=1

Remark 3.1 (Minimal hypothesis used in Theorem 1.1). The proof of Theorem 1.1 does not
require the full recursive definition of Lorentzian polynomials: it uses only that f is homogeneous

of degree n with nonnegative coefficients, P = ∂1 · · · ∂n f > 0, and that each of the n2 quadratic
partial derivatives gik = ∂ [n]\{i,k} f (1 ≤ i < k ≤ n) has Hessian Hik = ∇2 gik with at most one
positive eigenvalue. Lorentzian polynomials [2] provide the natural unified class enjoying this
property across permanents, mixed discriminants, and mixed volumes.
Remark 3.2 (Why pairwise log-concavity Mik Mki ≤ P 2 alone is insufficient). By (9) and the
AM-GM inequality, the Lorentzian signature√condition implies the 2 × 2 determinant bound
Mik Mki ≤ P 2 for every pair (i, k) (since 2ℓi ℓk Mik Mki ≤ ℓ2i Mki + ℓ2k Mik ≤ 2ℓi ℓk P ). One might
P
ask whether the weaker condition Mii = P and Mik Mki ≤ P 2 already suffices for i P/Si ≥ 1,
mini Si ≤ nP , or ρ(M ) ≤ nP . It does not: consider the 3 × 3 positive tournament matrix
1
2 1/2


2 .
B := 1/2 1
2 1/2 1




Here Bii = 1 and Bik Bki = 1 for all i, k, yet every row sum is Si = 7/2 > 3, yielding 3i=1 1/Si =
6/7 < 1, mini Si = 7/2 > 3, and ρ(B) = 7/2 > 3. The coupled signature-one inequality (9) fails
for B because S12 B21 + S22 B12 = (49/4)(5/2) > 2(49/4). Thus the full signature-one structure of
the Hessians Hik is genuinely necessary.
P

4

Resolution of Merris’s Conjecture and Mixed Volume Corollaries

Proof of Theorem 1.2. For n = 1, A = (a11 ) with a11 ≥ 0, per(A) = a11 , padj(A) = (1),
padj(A) A = (a11 ), and all parts hold immediately. Assume n ≥ 2.
Q
P
Consider the homogeneous degree-n polynomial fA (z) := nr=1 nk=1 ark zk . Expanding the
product shows that
∂1 · · · ∂n fA = per(A),
Mik = ∂k ∂ [n]\{i} fA =

n
X

per(A(j | i))ajk = (padj(A) A)i,k = per(a1 , . . . , ak , . . . , an ),
col i

j=1

8


so M (fA ) = padj(A) A, and for any z ∈ Rn>0 with w := Az,
ℓi (z) = (∂ [n]\{i} fA )(z) =

n
X

Mik zk = per(a1 , . . . , w , . . . , an ) = Si (A; w).
col i

k=1

Furthermore, for each distinct pair i =
̸ k, writing Cik for the n × (n − 2) matrix obtained by
deleting columns i and k from A, the quadratic form gik (x) = (∂ [n]\{i,k} fA )(x) satisfies
2gik (x) = xT Hik x = per(Ax, Ax, Cik ) = QCik (Ax, Ax),

(11)

where QCik (x′ , y ′ ) := per(x′ , y ′ , Cik ). By Proposition 2.2, QCik has at most one positive eigenvalue
on Rn , and hence the pulled-back symmetric matrix Hik = AT GCik A has at most one positive
eigenvalue (by Sylvester’s inertia monotonicity under congruence). Thus every step of the proof
of Theorem 1.1 applies to fA completely self-containedly, without invoking general Lorentzian
polynomial theory.
Proof of (a). Assume per(A) > 0. Setting z = 1 (so w = A1 = r) in Theorem 1.1 gives
Pn
i=1 per(A)/Si (A; r) ≥ 1, with equality if and only if rank(padj(A) A) = 1.
Now suppose A ∈ Rn×n
>0 is strictly positive. If rank(A) = 1, then padj(A) A has rank 1 and
equality holds. Conversely, suppose equality holds in (5). As shown in the proof of Theorem 1.1,
for every i ̸= k the vector uik = Si ei − Sk ek (where Si = Si (A; r)) satisfies uTik Hik 1 = 0 and
uTik Hik uik = 0. Setting yik := Auik = Si ai − Sk ak , equation (11) gives
QCik (yik , r) = uTik Hik 1 = 0

and

QCik (yik , yik ) = uTik Hik uik = 0.

Since A > 0, both r and every column of Cik are strictly positive, so QCik (r, r) > 0 and
Proposition 2.2 guarantees that QCik has exact inertia (1, n − 1, 0) (trivial kernel). Lemma 2.1(b)
therefore forces yik = 0, i.e., Si ai = Sk ak for all i ̸= k. Thus all columns of A are positive scalar
multiples of a1 , proving rank(A) = 1.
Proof of (b). Assume first that A ∈ Rn×n
>0 . Then P = per(A) > 0 and every entry of
M = padj(A) A is strictly positive. By the Perron-Frobenius theorem, the spectral radius
ρ := ρ(M ) > 0 is an eigenvalue of M possessing a strictly positive right eigenvector v ∈ Rn>0 , so
ℓi (v) = (M v)i = ρvi

(i = 1, . . . , n).

Applying Theorem 1.1 to fA at z = v ∈ Rn>0 yields
1≤

n
X
vi P

ℓ (v)
i=1 i

=

n
X
vi P
i=1

ρvi

=

nP
,
ρ

and therefore ρ(padj(A) A) ≤ n per(A). For a general nonnegative matrix A ∈ Rn×n
≥0 (possibly
n×n
with per(A) = 0), let Aε := A + εJn ∈ R>0 for ε > 0. As ε ↓ 0, padj(Aε ) Aε → padj(A) A
and per(Aε ) → per(A); since the spectral radius is continuous on Cn×n , taking ε ↓ 0 gives
ρ(padj(A) A) ≤ n per(A).
Proof of (c). Let A ∈ Rn×n
≥0 be row-stochastic (r = A1 = 1) with per(A) > 0. Then
P
Si (A; r) = Si (A) = nj=1 per(A(j | i)) > 0, and part (a) gives
1≤

n
X
per(A)
i=1

Si (A)

≤

n per(A)
,
min1≤i≤n Si (A)

whence min1≤i≤n Si (A) ≤ n per(A). Every A ∈ Ωn automatically has per(A) > 0 by the BirkhoffP
P
von Neumann theorem: writing A = σ cσ Pσ with cσ ≥ 0 and σ cσ = 1, picking any permutation
Q
σ with cσ > 0 gives ar,σ(r) ≥ cσ > 0 for every r ∈ [n], whence per(A) ≥ nr=1 ar,σ(r) ≥ cnσ > 0.
Since A ∈ Ωn =⇒ AT ∈ Ωn , applying (7) to AT yields the row-sum version.
9


Proof of (d). Let A ∈ Ωn (so P = per(A) > 0 and Si = Si (A) > 0). Suppose first that
mini Si = nP , i.e., Si ≥ nP for all i ∈ [n]. Then
1≤

n
X
P
i=1

Si

≤

n
X
P
i=1

nP

= 1.

Hence equality holds throughout: Si = nP for every i ∈ [n], and equality holds in (5). By
Theorem 1.1(b), every entry of M = padj(A) A satisfies Mik = SSki P = P , i.e., padj(A) A =
per(A) 11T . Conversely, if padj(A) A = per(A) 11T , multiplying on the right by 1 gives Si =
(padj(A) A1)i = n per(A) for every i ∈ [n], so mini Si = n per(A).
If A ∈ Ωn is nonsingular, then 1T A = 1T implies 1T A−1 = 1T , so right-multiplying (8) by A−1
shows padj(A) A = per(A) 11T ⇐⇒ padj(A) = per(A) 11T . If A ∈ Ωn ∩ Rn×n
>0 satisfies equality
in (7), then equality holds in (5), so part (a) gives rank(A)
=

 1; the unique rank-1 matrix in Ωn is
t 1−t
1
T
Jn = n 11 . For n = 2, every A ∈ Ω2 has the form 1−t t
with t ∈ [0, 1], so S1 (A) = S2 (A) = 1
2
2
2
and 2 per(A) − 1 = 2t + 2(1 − t) − 1 = (2t − 1) ≥ 0, with equality uniquely at t = 1/2, i.e.,
A = J2 .
Finally, for n ≥ 3 and any n-cycle permutation matrix Pn , let Cn = 12 (In + Pn ) ∈ ∂Ωn (note
Cn has n − 2 ≥ 1 zero entries per row, so Cn ∈ ∂Ωn and Cn ̸= Jn ). By permutation invariance,
index rows and columns by Z/nZ with (Pn )r,r+1 = 1. The bipartite support graph G(Cn ) is a
single simple 2n-cycle alternating between row vertices and column vertices, so it has exactly two
perfect matchings (corresponding to In and Pn ), each of weight 2−n , giving per(Cn ) = 21−n . For
any j, i ∈ Z/nZ, deleting row vertex j and column vertex i from the 2n-cycle leaves either a single
path of 2n − 2 vertices (when (j, i) is an edge of G(Cn )) or two vertex-disjoint paths (when (j, i)
is not an edge). Because j and i belong to opposite bipartition classes and the 2n-cycle alternates
between rows and columns, every resulting path begins at a vertex adjacent to i (a row vertex)
and ends at a vertex adjacent to j (a column vertex), hence has an even number of vertices and
admits a unique perfect matching. Combining these matchings yields a unique perfect matching
of Cn (j | i) consisting of n − 1 edges of weight 1/2, so per(Cn (j | i)) = 21−n for all j, i. Therefore
padj(Cn ) = 21−n 11T and padj(Cn ) Cn = 21−n 1(1T Cn ) = per(Cn ) 11T .
Remark 4.1 (Nonnegativity is essential). Theorem 1.2(c) fails if entrywise nonnegativity is
dropped, even for affine doubly stochastic matrices with positive permanent and all Si > 0.
Consider the 3 × 3 circulant matrix
−1/3 2/3
2/3


Asign :=  2/3 −1/3 2/3  .
2/3
2/3 −1/3




Every row sum and column sum of Asign equals 1, per(Asign ) = (−1/3)3 +2(2/3)3 +3(−1/3)(2/3)2 =
1/9 > 0, yet every column-minor sum equals Si (Asign ) = 1 = 9 per(Asign ) > 3 per(Asign ), giving
P3
i=1 per(Asign )/Si = 1/3 < 1.
Remark 4.2 (Markov interpretation and nilpotency when per(A) = 0). When A ∈ Rn×n
≥0 has
per(A) > 0, the rescaled matrix T (A) := diag(S(A; r))−1 padj(A) A is row-stochastic with diagonal
entries Tii = per(A)/Si (A; r), so (5) states concisely that tr(T (A)) ≥ 1. At the opposite extreme
per(A) = 0, Theorem 1.2(b) yields ρ(padj(A) A) = 0, meaning padj(A) A is necessarily nilpotent
(consistent with the Frobenius-Konig zero block structure of matrices with vanishing permanent).
Proof of Theorem 1.3. (a) Let A1 , . . . , An ∈ Cn×n be positive semidefinite Hermitian matrices.
The volume polynomial
f (z1 , . . . , zn ) := det

n
X
k=1

n
X

!

zk Ak

=

i1 ,...,in =1

10

D(Ai1 , . . . , Ain ) zi1 · · · zin


is homogeneous of degree n and real-stable (see Gurvits [8]), hence Lorentzian by Branden-Huh [2,
Proposition 2.2] (equivalently, each quadratic partial derivative has at most one positive eigenvalue
by Alexandrov’s mixed-discriminant theorem [1], cf. Remark 3.1). By multilinearity and symmetry
of the mixed discriminant,
∂1 · · · ∂n f = n! D(A1 , . . . , An ) > 0,

(∂ [n]\{i} f )(z) = n! D(A1 , . . . , Ai−1 , A(z), Ai+1 , . . . , An ).

Applying Theorem 1.1 cancels the common factor n! and yields the stated harmonic-mean
inequality; setting z = 1 and bounding the harmonic mean below by the minimum gives
mini D(A1 , . . . , A, . . . , An ) ≤ nD(A1 , . . . , An ).
(b) Let K1 , . . . , Kn ⊂ Rn be nonempty compact convex bodies. By Minkowski’s theorem [15,
Theorem 5.1.7], the volume polynomial
f (z1 , . . . , zn ) := voln

n
X

n
X

!

=

zk K k

V (Ki1 , . . . , Kin ) zi1 · · · zin

i1 ,...,in =1

k=1

is homogeneous of degree n, and by Branden-Huh [2, Theorem 4.1] (equivalently, each quadratic
partial derivative has at most one positive eigenvalue by the Alexandrov-Fenchel inequality [15,
Section 7.3], cf. Remark 3.1) f is Lorentzian. Again ∂1 · · · ∂n f = n! V (K1 , . . . , Kn ) > 0 and
(∂ [n]\{i} f )(z) = n! V (K1 , . . . , Ki−1 , K(z), Ki+1 , . . . , Kn ), so Theorem 1.1 immediately yields both
inequalities.

5

Exponential Separation Between Arithmetic and Harmonic
Means
(a) Exponential separation on Am ∈ Ω3m + 5

100

5

8

11

14

17

20

Matrix order n = 3m + 5

Merris bound = 1
m = 2 (n = 11, HD = 543/484)
m = 3 (n = 14, HD = 2259/1568)

3.5

Column ratio Si(Am)/(nper(Am))

Normalized ratio (log scale)

(b) Column-minor profile: harmonic vs. arithmetic mean

Threshold = 1
L∞ ≈ 1.2360
Holens-Dokovic σn − 1/(n2per)
Harmonic sum H(Am) = ∑per/Si
Merris min
Si/(nper)
i
m = 2, n = 11: 543
484 ≈ 1.122

101

23

26

3.0
2.5
2.0
1.5
1.0
0.5
0.0

29

Merris-safe region
Si ≤ nper(Am)

0.0

0.2

0.4

0.6

0.8

Normalized column index (i − 1)/(n − 1)

1.0

Figure 1: Separation between the Holens-Djokovic arithmetic-mean ratio, the harmonic-mean
sum H(Am ), and Merris’s minimum-column ratio on the closed-form family Am ∈ Ω3m+5 of
Theorem 1.4. Panel (a) shows the exponential Θ(2n/3 /n2 ) blowup of the Holens-Djokovic ratio
(exceeding 1 at m = 2, n = 11 with exact value 543/484) alongside H(Am ) ↑ L∞ ≈ 1.2360 and the
decaying Merris ratio. Panel (b) displays the normalized column profile Si (Am )/(n per(Am )) for
m = 2 and m = 3.
Proof of Theorem 1.4. First verify that Am ∈ Ω3m+5 : rows in R0 have sum 2( 13 ) + 13 = 1; rows
in Rb (1 ≤ b ≤ m) have sum 23 + 13 = 1; rows in Rm+1 have sum 3( 13 ) = 1. Columns in C0 have
sum 3( 13 ) = 1; columns in Cb (1 ≤ b ≤ m) have sum 13 + 23 = 1; columns in Cm+1 have sum
1
1
3 + 2( 3 ) = 1.
11


View the intermediate blocks R1 , . . . , Rm and C1 , . . . , Cm as three parallel tracks indexed by
t ∈ {1, 2, 3}: at block b, track t has a diagonal edge (Rb , t) → (Cb , t) of weight 2/3 and a rightward
crossing edge (Rb , t) → (Cb+1 , t) of weight 1/3. Whenever k ∈ {0, 1, 2} tracks cross from Rb−1
into Cb and the same k tracks cross out from Rb into Cb+1 , the remaining 3 − k tracks must use
the diagonal edges (Rb , s) → (Cb , s), yielding a deterministic per-block transfer weight
wk :=

 3−k  k
1
2

3

3

=

23−k
27

8
4
2
(w0 = 27
, w1 = 27
, w2 = 27
).

(a) Exact permanent. In any perfect matching of Am , the 2 columns of C0 have neighbors only
in R0 and match 2 of the 3 rows of R0 in 3 · 2 = 6 ways (weight (1/3)2 ), leaving a unique track
t ∈ {1, 2, 3} to cross (R0 , t) → (C1 , t) (weight 1/3). This single crossing track propagates rigidly
across blocks b = 1, . . . , m with weight w1m = (4/27)m , arriving at (Cm+1 , t). The remaining 2
columns of Cm+1 match the 2 rows of Rm+1 in 2! = 2 ways (weight (1/3)2 ). Therefore
1
per(Am ) = 6 · 3 ·
3


4
27

m

·2·

1
12 · 4m
4m+1
=
=
.
32
33m+5
33m+4

(b) Exact column-minor sums Sc (Am ) = nj=1 per(Am (j | c)).
Case 1: c ∈ C0 (2 symmetric columns). Deleting c leaves 1 column in C0 . Partition the deleted
row j by its block:
P

• j ∈ R0 (3 choices): R0 \ {j} has 2 rows, so C0 \ {c} matches 1 of them (2 ways, weight
1/3), sending 1 track through blocks 1, . . . , m (weight w1m ) and ending with 2/9 in Rm+1 .
Contribution: 3 · 2 · 312 · w1m · 29 = 3 per(Am ).
• j ∈ Rb (1 ≤ b ≤ m): C0 \ {c} matches 1 row of R0 on some track u (weight 1/3), sending the
other 2 tracks S = {1, 2, 3} \ {u} into C1 (weight (1/3)2 ). These 2 tracks propagate through
blocks 1, . . . , b − 1 (weight w2b−1 ). At block b, column (Cb , u) matches (Rb , u) (weight 2/3), so
the deleted row j must lie in S (2 choices of j for each of the 3 choices of u, giving 6 pairs
(u, j)), and the remaining track in S \ {j} crosses to Cb+1 (weight 1/3). From block b + 1 to
m, 1 track propagates (weight w1m−b ), ending with 2/9 at Rm+1 . Contribution for fixed b:
6·

1
·
33


2
27

b−1

·

2
·
9


4
27

m−b

·

2
= 3 · 2−b per(Am ).
9

Summing over b = 1, . . . , m gives 3(1 − 2−m ) per(Am ).
• j ∈ Rm+1 (2 choices): 2 tracks cross all the way from R0 (3 choices for u) to Cm+1 (weight
w2m ), leaving 1 column in Cm+1 to match the 1 row in Rm+1 \ {j} (weight 1/3). Contribution:
3
2 · 3 · 313 · w2m · 31 = 2m+1
per(Am ).
Summing the three regimes yields Sc (Am )/ per(Am ) = 3 + 3(1 − 2−m ) + 3 · 2−m−1 = 6 − 3 · 2−m−1 .
Case 2: c = (Cb+1 , t0 ) ∈ Cb+1 (0 ≤ b ≤ m, 3 symmetric columns per block). Again partition
the deleted row j:
• j ∈ R0 (3 choices): C0 matches all of R0 \ {j} (2! ways, weight (1/3)2 ), sending 0 tracks into C1 .
Hence blocks 1, . . . , b use all 3 diagonals (weight w0b ), and 0 tracks cross from Rb to Cb+1 . The
remaining 2 columns of Cb+1 \ {c} force 1 crossing track from Rb+1 onward (if b < m: weight
w1m−b · 29 ; if b = m: Cm+1 \ {c} matches Rm+1 directly with weight 29 = w10 · 29 ). Contribution:
3·2·

1
·
32


8
27

b 

·

4
27

m−b

·

2
= 3 · 2b per(Am ).
9

• j ∈ Ra with 1 ≤ a ≤ b (empty when b = 0): 1 track t crosses from R0 to Ca (6 ways
for (t, R0 -matching), weight (1/3)3 · w1a−1 ). At block a, deleting j absorbs track t (forcing
12


j = (Ra , t)), the other 2 diagonals contribute (2/3)2 , and 0 tracks cross into Ca+1 ; blocks
a + 1, . . . , b contribute w0b−a , and everything right of Cb+1 contributes w1m−b · 92 . Contribution
for fixed a:
1
6· 3 ·
3


4
27

a−1

4
· ·
9


8
27

b−a 

·

4
27

m−b

·

2
= 3 · 2b−a per(Am ).
9

Summing over a = 1, . . . , b gives 3(2b − 1) per(Am ).
̸ t0 crosses from R0 into
• j ∈ Ra with b + 1 ≤ a ≤ m (empty when b = m): 1 track t =
3
b
Cb+1 \ {c} (2 choices of t, 2! ways in R0 , weight (1/3) · w1 ). In Cb+1 \ {c}, only the third track
u∈
/ {t0 , t} remains, matching (Rb+1 , u) (weight 2/3) and sending 2 tracks {t0 , t} rightward;
blocks b + 1, . . . , a − 1 have 2 crossing tracks (weight w2a−b−1 ), block a deletes j ∈ {t0 , t} (2
choices) and emits 1 track (weight 23 · 31 ), and blocks a + 1, . . . , m plus Rm+1 contribute w1m−a · 92 .
Contribution for fixed a:
1
2·2·2· 3 ·
3


4
27

b 

·

2
27

a−b−1

2
· ·
9


4
27

m−a

·

2
= 2b+2−a per(Am ).
9

Summing over a = b + 1, . . . , m gives (4 − 2b+2−m ) per(Am ) (which also equals 0 when b = m).
• j ∈ Rm+1 (2 choices): 1 track t ̸= t0 reaches Cb+1 \ {c} (2 · 2! ways, weight (1/3)3 · w1b ), then
2 tracks propagate through blocks b + 1, . . . , m (weight w2m−b ), leaving 1 column of Cm+1 to
match Rm+1 \ {j} (weight 1/3). Contribution:
1
2·2·2· 3 ·
3


4
27

b 

·

2
27

m−b

·

1
= 2b+1−m per(Am ).
3

Summing all four regimes for every 0 ≤ b ≤ m gives
Sc (Am )
= 3 · 2b + 3(2b − 1) + (4 − 2b+2−m ) + 2b+1−m = 3 · 2b+1 + 1 − 2b+1−m .
per(Am )
(c) Holens-Djokovic ratio. Summing the column ratios over the 2 columns of C0 and the 3
P
b+1 = 2m+2 − 2 and Pm 2b+1−m =
columns in each block Cb+1 (0 ≤ b ≤ m), and using m
b=0 2
b=0
4 − 21−m , we obtain
σn−1 (Am )
3
= 2 6 − m+1
per(Am )
2


+3

m 
X

3 · 2b+1 + 1 − 2b+1−m


b=0

= 12 − 3 · 2−m + 9(2m+2 − 2) + 3(m + 1) − 3(4 − 21−m )


= 36 · 2m + 3m − 15 + 3 · 2−m .
Dividing by n2 = (3m + 5)2 yields the stated ratio, which equals 543
484 ≈ 1.1219 at m = 2 (n = 11).
By induction on m ≥ 2, 36 · 2m > 9m2 + 27m + 40 (at m = 2, 144 > 130; passing from m
to m + 1 doubles the left side while increasing the right side by 18m + 36 ≤ 36 · 2m ), whence
36 · 2m + 3m − 15 + 3 · 2−m > (3m + 5)2 for every m ≥ 2.
(d) Merris ratio. For m = 0, Sleft / per = 9/2 < 5 = S0 / per; for m ≥ 1, Sb / per is strictly
increasing in b and S0 / per = 7 − 21−m ≥ 6 > 6 − 3 · 2−m−1 = Sleft / per. Thus the minimum is
always attained on C0 , giving mini Si (Am )/(n per(Am )) = (6 − 3 · 2−m−1 )/(3m + 5) < 1.
(e) Strict monotonicity and limit of H(Am ). We have
H(Am ) =

m
X
3
2
+
.
−m−1
b+1
6−3·2
3·2
+ 1 − 2b+1−m
b=0

8
1
3
533
47
At m = 0, H(A0 ) = 49 + 35 = 47
45 , and at m = 1, H(A1 ) = 21 + 2 + 11 = 462 > 45 . For every
3
3
1 −m
m ≥ 1, passing from m to m + 1 adds the positive (b = m + 1) term 3·2m+2
> 12·2
,
m = 42
−1
while decreasing the left-cap term and the existing 0 ≤ b ≤ m terms. Bounding those decreases:

13


• Left-cap decrease:

3 · 2−m−1
3 · 2−m−1
16 −m
≤
=
2 .
(6 − 3 · 2−m−1 )(6 − 3 · 2−m−2 )
(21/4)(45/8)
315

• Block b = 0 decrease:

3 · 2−m
3 · 2−m
1 −m
≤
=
2 .
1−m
−m
(7 − 2
)(7 − 2 )
6 · (13/2)
13

• Blocks 1 ≤ b ≤ m decrease: since m ≥ 1, we have 2b+1−m ≤ 2b and 2b−m ≤ 2b−1 , so the
b
denominators exceed 5 · 2b and 11
2 · 2 , yielding total decrease at most
m
X

m
6 −m X
3 · 2b−m
6 −m
=
2
2 .
2−b <
11
b
b
55
55
(5 · 2 )( 2 · 2 )
b=1
b=1

Therefore the combined decrease is strictly less than


16
1
6
315 + 13 + 55


−m < 1 2−m ,
2−m = 10667
45045 2
4

3
proving H(Am+1 ) > H(Am ) for all m ≥ 0. Finally, every summand satisfies 3·2b+1 +1−2
b+1−m ≤
P
∞
3 −b
1
3
uniformly in m, so dominated convergence yields limm→∞ H(Am ) = L∞ = 3 + b=0 3·2b+1
.
52
+1
P∞
3
−80
Truncating the series at b = 79 with tail bound b=80 3·2b+1 +1 < 2
certifies the 15-digit prefix
L∞ = 1.235968292640071 . . . .

6

Formal Verification and Reproducibility

To eliminate algebraic or numerical oversight, our results are accompanied by an open MIT-licensed
four-layer verification repository available at https://github.com/lluiseriksson/merris-per
manent-conjecture-lorentzian-lean4:
(1) Pure-Init Lean 4.36.0 formalization (lean/MerrisLorentzian.lean and lean/Audit
Axioms.lean): compiles with -DwarningAsError=true, zero Mathlib dependencies, zero
sorry, zero admit, zero native_decide, and all 15 audited declarations using only standard
axioms subset of {propext, Quot.sound} (no Classical.choice).
(2) Zero-float exact-Q and SymPy audit (verify/verify_zero_float.py): self-enforces
AST_AUDIT=(0,0,0) (zero float literals, zero float imports, zero float/round/eval calls),
verifies all symbolic polynomial identities, verifies Theorems 1.1 through 1.4 over exact
fractions.Fraction (including exact Sturm-sequence spectral-radius certification, exact
3 × 3 and 4 × 4 mixed discriminants, exact 3D non-box zonotope mixed volumes, and exact
sparse-DP verification of Am for m = 0, . . . , 4, n = 5, . . . , 17), and cross-checks all rational
constants against paper/main.tex.
(3) 50-digit mpmath check (verify/hp_check.py): certifies L∞ to 50 digits (tail < 5.6 ×
10−76 ), checks H(Am ) monotonicity up to m = 200, and verifies Theorems 1.2 and 1.3
on transcendental Sinkhorn-scaled doubly stochastic matrices and positive definite mixed
discriminants.
(4) Adversarial pytest -W error suite (tests/test_adversarial.py): verifies negative
controls (Remark 3.2 tournament matrix, Remark 4.1 signed circulant matrix, failure of
the max variant on A1 , A2 , Holens-Djokovic failure on A2 , A3 , and interior perturbation
breaking boundary equality Cn ).
Table 1 states the exact, honest scope of what is machine-checked in Lean 4 versus what is
proved analytically in the paper and verified symbolically/rationally in Python.

A

Exact Rational Benchmark Certificates

All rational values reported in Tables 2 and 3 are independently reproduced digit-for-digit
by verify/verify_zero_float.py (with AST_AUDIT=(0,0,0)) and verified to 50 digits by
verify/hp_check.py.
14


Paper Result

Lean 4.36.0 Declaration

Exact Scope & Axioms

Ordered field
non-vacuity (Q)
Lemma 2.1 (3 × 3 Schur
form)

instOrderedFieldQ

Theorem 1.1 (all n ∈ N)

harmonic_mean_master_all_n
harmonic_mean_equality_iff_all_n
harmonic_mean_rank1_sufficiency_all_n

Theorem 1.2(b) (all
n ∈ N)
Theorem 1.2(c),(d) (all
n ∈ N)

spectral_radius_perron_bound_all_n

Constructive Q; [propext,
Quot.sound]
Pure ordered-field 3 × 3
Schur-complement negativity, kernel
rigidity, and equality vanishing;
[propext]
All dimensions n ≥ 1 over any
OrderedField given pairwise
quadratic inequality; [propext,
Quot.sound]
All n ≥ 1 given positive eigenvector
v > 0; [propext]
All n ≥ 1 deduction from harmonic
mean to mini Si ≤ nP and uniform
equality; [propext, Quot.sound]
End-to-end from raw matrix entries
for all 2 × 2 nonnegative and 3 × 3
positive matrices; [propext,
Quot.sound]
Exact closed-form sum identity and
Holens-Djokovic violation > 1 for all
m ≥ 2; [propext, Quot.sound]

signature1_negativity_3x3
signature1_kernel_rigidity_3x3
signature1_block_zero_3x3

merris_min_column_all_n
merris_equality_iff_all_n

Proposition 2.2 (n = 3)
& n = 2, 3 permanents

alexandrov3_nonpos_of_orth
perm2_harmonic_mean
perm3_harmonic_mean_and_merris

Theorem 1.4(c) (all
m ∈ N)

identity_chain_hd_exact_all_m
identity_chain_hd_violates_all_m

Table 1: Exact 1-to-1 scope table between paper results and pure-Init Lean 4.36.0 declarations in
lean/MerrisLorentzian.lean. Analytical steps outside the Init-only kernel (Courant-Fischer /
Weyl eigenvalue continuity in Proposition 2.2 for general n ≥ 4, Perron-Frobenius existence in
Theorem 1.2(b), Lorentzianity of mixed discriminants and mixed volumes in Theorem 1.3, and
the matching bijection in Theorem 1.4(a) and (b)) are proved in full in Sections 2 through 5 and
independently cross-checked over exact Q in verify/verify_zero_float.py.

per(Am )

m

n

0
1
2
3
4

5
4/81
8
16/2187
11
64/59049
14
256/1594323
17 1024/43046721

(Am )
HD ratio nσ2n−1
per(Am )

i Si (Am )
Merris ratio min
n per(Am )

Harmonic sum H(Am )

24/25
123/128
543/484
2259/1568
9171/4624

9/10
21/32
45/88
93/224
189/544

47/45
533/462
64451/53820
3192649/2622600
461341319/376049520

Table 2: Exact rational values for the Identity-Chain family Am ∈ Ω3m+5 (m = 0, . . . , 4) computed
directly by sparse exact-Q permanent evaluation in verify/verify_zero_float.py. The HolensDjokovic ratio exceeds 1 for all m ≥ 2, while the Merris ratio stays strictly below 1 and H(Am )
increases strictly toward L∞ = 1.23596829264007175864691197535816305421197538099363 . . . .

15


Instance

Description

Jn (n = 2, . . . , 6)
Cn = 21 (In + Pn )
(n = 3, . . . , 7)
PosDS3×3

Barycenter of Ωn
Boundary n-cycle average

J 2 ⊕ J 2 ∈ Ω4
3D PD mixed
discriminants
3D zonotope mixed
volumes
B (Remark 3.2)
Asign (Remark 4.1)

Positive DS with rows (1/2, 1/3, 1/6),
(1/3, 1/2, 1/6), (1/6, 1/6, 2/3)
Singular block-diagonal DS
Three rational 3 × 3 Gram matrices
Three 5-generator zonotopes in R3
(V0 = 161/3)
Non-Lorentzian tournament
(Bik Bki = 1)
Signed circulant (−1/3, 2/3, 2/3)

Harmonic sum H

Status

1
1

Equality
Equality

2263/1863

Strict > 1

2
797394/694595

Strict > 1
Strict > 1

469721/432846

Strict > 1

6/7

Neg. control

1/3

Neg. control

Table 3: Summary of exact-Q positive benchmarks and adversarial negative controls certified in
verify/verify_zero_float.py and tests/test_adversarial.py.

References
[1] A. D. Alexandrov, On the theory of mixed volumes of convex bodies IV: Mixed discriminants
and mixed volumes, Mat. Sb. (N.S.) 3 (1938), 227-251 (Russian).
[2] P. Branden and J. Huh, Lorentzian polynomials, Ann. of Math. (2) 192 (2020), no. 3, 821-891.
[3] D. K. Chang, On two permanental conjectures, Linear and Multilinear Algebra 26 (1990),
no. 3, 207-213.
[4] G.-S. Cheon and I. M. Wanless, An update on Minc’s survey of open problems involving
permanents, Linear Algebra Appl. 403 (2005), 314-342.
[5] D. Z. Djokovic, On a conjecture by van der Waerden, Mat. Vesnik 4(19) (1967), 566-569.
[6] G. P. Egorychev, The solution of van der Waerden’s problem for permanents, Adv. in Math.
42 (1981), no. 3, 299-305.
[7] D. I. Falikman, Proof of the van der Waerden conjecture regarding the permanent of a doubly
stochastic matrix, Mat. Zametki 29 (1981), no. 6, 931-938 (Russian).
[8] L. Gurvits, Van der Waerden/Schrijver-Valiant like conjectures and stable (aka hyperbolic)
homogeneous polynomials: one theorem for all, Electron. J. Combin. 15 (2008), no. 1, Research
Paper R66.
[9] G. He, J. Li, R. Zuo, X. Zeng, and Z. Yang, IneqAgent: Agentic inequality proving in Lean
with symbolic computation, preprint, arXiv:2610.20681 (October 14, 2026).
[10] D. Holens, Two aspects of doubly stochastic matrices: Permutation matrices and the minimum
of the permanent function, Master’s thesis, University of Manitoba, 1964.
[11] R. Merris, Research problems: The permanent of a doubly stochastic matrix, Amer. Math.
Monthly 80 (1973), no. 7, 791-793.
[12] H. Minc, Permanents, Encyclopedia of Mathematics and its Applications, Vol. 6, AddisonWesley, Reading, MA, 1978.
[13] H. Minc, Theory of permanents 1978-1981, Linear and Multilinear Algebra 12 (1983), 227-263.
16


[14] H. Minc, Theory of permanents 1982-1985, Linear and Multilinear Algebra 21 (1987), 109-148.
[15] R. Schneider, Convex Bodies: The Brunn-Minkowski Theory, 2nd expanded ed., Cambridge
University Press, Cambridge, 2014.
[16] D. K. Udayan and K. Somasundaram, The inequalities of Merris and Foregger for permanents,
Symmetry 13 (2021), no. 10, 1782.
[17] J. H. van Lint, The van der Waerden conjecture: two proofs in one year, Math. Intelligencer
4 (1982), no. 2, 72-77.
[18] I. M. Wanless, The Holens-Djokovic conjecture on permanents fails!, Linear Algebra Appl.
286 (1999), 273-285.

17
