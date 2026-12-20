# Total Nonnegativity of Stacked Binomial Matrices and Unconditional Uniqueness of Betti Numbers for Triplets of Pure Free Squarefree Complexes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/](https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/ARR-2026-3W38AGT7SN8KTR2N-v1.pdf](https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/ARR-2026-3W38AGT7SN8KTR2N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3W38AGT7SN8KTR2N` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Commutative Algebra, Formal verification
- **Keywords:** commutative algebra, squarefree modules, pure complexes, Alexander duality, Betti numbers, total nonnegativity, Lindstrom-Gessel-Viennot, Floystad conjecture, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.03/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263w38agt7sn8ktr2n.v1](https://n2t.net/ark:/77985/a1arr20263w38agt7sn8ktr2n.v1)

## How to Cite

> Lluis Eriksson (2026). Total Nonnegativity of Stacked Binomial Matrices and Unconditional Uniqueness of Betti Numbers for Triplets of Pure Free Squarefree Complexes. AIRR.SCIENCE, ARR-2026-3W38AGT7SN8KTR2N (v1). https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/

```bibtex
@article{arr_2026_3w38agt7sn8ktr2n,
  author  = {Lluis Eriksson},
  title   = {{Total Nonnegativity of Stacked Binomial Matrices and Unconditional Uniqueness of Betti Numbers for Triplets of Pure Free Squarefree Complexes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3W38AGT7SN8KTR2N (v1)},
  url     = {https://airr.science/papers/ARR-2026-3W38AGT7SN8KTR2N/},
}
```

## Abstract

Gunnar Floystad (J. Commut. Algebra 5 (2013), no. 1, 101-139; arXiv:1207.2071v3) introduced triplets of pure free squarefree complexes (F, AD(F), (AD)^2(F)) over S = K[x_1,...,x_n] and conjectured: (a) for every balanced degree triplet (A, B, C) of type n, such a triplet of complexes exists, and (b) its Betti numbers are uniquely determined up to a common scalar multiple. Floystad proved that (a) implies (b). We prove part (b) unconditionally for every integer n >= 0 and every balanced degree triplet (A, B, C) of type n, together with strict positivity of all resulting Betti numbers and an explicit determinant formula. Our proof rests on a total nonnegativity theorem for the (2n+1) x (n+1) stacked binomial matrix B_tilde_n via an exact diagonal equivalence B_tilde_n = D_n C_n D_tilde_n^{-1} to the triangular-grid path matrix C_n, a self-contained Lindstrom-Gessel-Viennot argument using diagonal-coordinate order, and a constructive backward anti-diagonal sweep yielding an exact positivity criterion: det B_tilde_n[I, J] > 0 iff i_k - n <= x_k <= i_k for all k and |{i in I: |i - n| <= d}| <= d + 1 for all 0 <= d <= n. Floystad's three balancing conditions imply both inequalities for every maximal minor of the reduced system. As a corollary via Cauchy-Binet, the integer dual-power system ((1-t)^n,..., (1-t), 1, t,..., t^n) is totally nonnegative on [0, 1]. Part (a) remains open. Verified analytically for all n >= 0, by AST-guarded zero-float Python scripts (14,776 minors for 0 <= n <= 5, 5,600 balanced triplets for 0 <= n <= 6, five concrete certificates), 50-digit mpmath numerical cross-check, pytest -W error, and Pure-Init Lean 4.36.0 (52 audited declarations, leanchecker --fresh exit 0, axioms subset of {propext, Classical.choice, Quot.sound}).

## Full Text

Total Nonnegativity of Stacked Binomial Matrices and
Unconditional Uniqueness of Betti Numbers for Triplets of Pure
Free Squarefree Complexes
Lluis Eriksson
December 19, 2026
Abstract
Gunnar Fløystad (J. Commut. Algebra 5 (2013), no. 1, 101-139; arXiv:1207.2071v3) introduced triplets of pure free squarefree complexes (F, AD(F ), (AD)2 (F )) over S = K[x1 , . . . , xn ]
and conjectured: (a) for every balanced degree triplet ∆ = (A, B, C) of type n, such a triplet
of complexes exists, and (b) its Betti numbers are uniquely determined up to a common
scalar multiple. Fløystad proved that (a) implies (b), leaving unconditional uniqueness open
whenever more than one complex in the triplet is nonlinear.
We prove part (b) unconditionally for every integer n ≥ 0 and every balanced degree
triplet ∆ = (A, B, C) of type n, together with strict positivity of all resulting Betti numbers
and an explicit determinant formula. Our proof rests on a total nonnegativity
theorem for

en with entries n−x (0 ≤ i ≤ n) and x
the (2n + 1) × (n + 1) stacked binomial matrix B
n−i
i−n
en = Dn Cn D
e n−1 , where
(n ≤ i ≤ 2n). Specifically, we establish an exact diagonal equivalence B
Cn counts East/North lattice paths in the triangular grid Tn = {(x, y) ∈ Z2≥0 : x + y ≤ n}
from the left and bottom boundary sources to the anti-diagonal sinks. By a self-contained
Lindström-Gessel-Viennot argument and a constructive backward anti-diagonal sweep, every
en is nonnegative, and det B
en [I, J] > 0 holds if and only if the sorted indices
minor of B
satisfy ik − n ≤ xk ≤ ik for all k and |{i ∈ I : |i − n| ≤ d}| ≤ d + 1 for all 0 ≤ d ≤ n.
Fløystad’s three balancing conditions imply both inequalities for every maximal minor of the
en [IA , A]. As a corollary via the Cauchy-Binet formula, the integer
reduced constraint matrix B
dual-power system ((1 − t)n , . . . , (1 − t), 1, t, . . . , tn ) is totally nonnegative on [0, 1]. Part (a)
of Fløystad’s conjecture (existence of realizing squarefree complexes in the multi-sided case)
remains open.
We distinguish analytically proved results from machine-checked components. Theorems 3.2,
3.3, 4.1, and Corollary 5.1 are proved analytically for all n ≥ 0. Independent exact-arithmetic
scripts (integer addition, subtraction, multiplication, and exact floor division only, enforced
by an AST guard forbidding float, true division /, and floating-point libraries) verify all
en for 0 ≤ n ≤ 5, all 5,600 balanced degree triplets for 0 ≤ n ≤ 6 (without
14,776 minors of B
symmetry breaking), and five concrete multi-sided certificates. A 50-digit mpmath script provides a high-precision numerical cross-check of the Bernstein-Vandermonde identity (it does
not substitute for the analytic proof). Finally, a Pure-Init Lean 4.36.0 library formally verien = Dn Cn D
e n−1 , the
fies 52 audited declarations covering the universal diagonal equivalence B
universal backward anti-diagonal sweep for all n ≥ 0, the integer-cardinality balancing-to-Hall
and degree inequalities, total sign-law parity, and concrete certified instances, using only the
standard axioms {propext, Classical.choice, Quot.sound}.

1

Introduction

Let K be a field and S = K[x1 , . . . , xn ] be the standard Nn -graded polynomial ring. On the category of bounded complexes of finitely generated free squarefree S-modules [7], the composition
AD of standard canonical duality D = HomS (−, S(−1, . . . , −1)) and squarefree Alexander duality
A (taking a squarefree module to its Alexander dual followed by a minimal free squarefree resolution) satisfies (AD)3 ∼
= [n], where [n] denotes the n-th cohomological shift [8]. Moreover, AD
1


cyclically rotates the three homological invariants: the i-th homology module of F • is transferred
to the i-th linear strand of AD(F • ), and since taking the degree-d squarefree part is exact with

dimK S(−R)d = n−|R|
n−d , equating alternating sums yields the linear transformation β̂ = Mn α̂
of Section 2 [2]. Fløystad [2] studied complexes F • such that F • , AD(F • ), and (AD)2 (F • ) are
all pure as singly graded complexes, naming such objects triplets of pure free squarefree complexes. The classical case of a pure resolution of a Cohen-Macaulay squarefree module occurs
when AD(F • ) and (AD)2 (F • ) are linear.
Fløystad [2] (in arXiv:1207.2071v3, Section 2, Conjecture PurecxConj) formulated the following necessary combinatorial condition and conjecture. For d ∈ Z and D ⊆ Z, write d = n − d
and D = {n − d : d ∈ D}.
Definition 1.1 (Balanced degree triplet, [2, Sec. 2]). Given an integer n ≥ 0, a triple (A, B, C) of
nonempty subsets of Z≥0 is a balanced degree triplet of type n if there exist integers 0 ≤ a, b, c ≤ n
such that:
1. A ⊆ [c, b] with c, b ∈ A; B ⊆ [a, c] with a, c ∈ B; and C ⊆ [b, a] with b, a ∈ C.
2. Setting eA = |[c, b] \ A|, eB = |[a, c] \ B|, and eC = |[b, a] \ C|, we have
a + b + c + eA + eB + eC = n.
3. The pairs (A, B), (B, C), and (C, A) are balanced with respect to their common endpoints
c, a, and b, respectively:
|A ∩ [c, v]| > |[c, v] \ B|

for all c ≤ v ≤ n,

(1)

|B ∩ [a, v]| > |[a, v] \ C|

for all a ≤ v ≤ n,

(2)

|C ∩ [b, v]| > |[b, v] \ A|

for all b ≤ v ≤ n.

(3)

Note that in (1), for v ∈ [n − b, n] the left-hand side stays constant at |A| = a + eB + eC + 1
while the right-hand side reaches |[c, n] \ B| = (n − c + 1) − |B| = a + eB = |A| − 1 − eC ≤ |A| − 1
at v = n. Thus the condition holds automatically for v ∈ [n − b, n]; the substantive inequalities
occur on [c, n − b − 1], and analogously for (2) and (3).
Fløystad’s conjecture ([2, Conjecture PurecxConj]) asserts:
(a) For every balanced degree triplet (A, B, C) of type n, there exists a triplet of pure free
squarefree complexes over S = K[x1 , . . . , xn ] whose degree sequences are A, B, and C.
(b) The Betti numbers of this triplet of complexes are uniquely determined by (A, B, C), up to
a common scalar multiple.
In [2, Sec. 3, Theorem NumTeoremAB], Fløystad proved that part (a) implies part (b) by
an induction on e = eA + eB + eC : his inductive step required the nonvanishing of a single
maximal minor of the reduced coefficient matrix, which he deduced from the assumed existence
of a realizing pure complex.

Main contributions
We bypass existence altogether and resolve part (b) unconditionally for all n ≥ 0 and all balanced
degree triplets:
1. Stacked binomial total nonnegativity (Theorems 3.2 and 3.3). We introduce the
en and factor it diagonally as B
e n = D n Cn D
e −1 ,
(2n + 1) × (n + 1) stacked binomial matrix B
n
where Cn is the planar triangular-grid path-count matrix. A self-contained Lindströmen [I, J] ≥ 0 for all square submatrices, and a construcGessel-Viennot argument gives det B
en [I, J] > 0 if
tive backward anti-diagonal sweep proves the exact positivity criterion: det B
and only if (C1) ik − n ≤ xk ≤ ik for all k and (C2) |{i ∈ I : |i − n| ≤ d}| ≤ d + 1 for all
0 ≤ d ≤ n.
2


2. Unconditional uniqueness, strict positivity, and minor formula (Theorem 4.1).
en [IA , A], show
We identify Fløystad’s reduced r×(r+1) system directly as a row-submatrix B
that the three balancing conditions (1)-(3) imply (C1) and (C2) for every column-deleted
en [IA , A \ {ak }], and deduce that the solution space over Q is unconditionally
submatrix B
en [IA , A \ {ak }] > 0 and exact
one-dimensional with strictly positive minor vector αk = det B
sign-law transition to strictly positive β and γ. (Note that the converse fails for the fixed
matrix IA : for example, at n = 2, a = b = c = 0, A = {0, 1, 2}, B = C = {0, 2}, balancing
condition (2) fails at v = 1, yet IA = {1, 3} has maximal minors 2, 4, 2 > 0. Only the
forward implication is needed.)
3. Dual-power total nonnegativity (Corollary 5.1). Via the exact identity fn,i (t) =
P
(1 − t)n nx=0 (Cn )i,x sx (s = t/(1 − t)) and the Cauchy-Binet formula, every minor of the
integer dual-power system ((1 − t)n , . . . , (1 − t), 1, t, . . . , tn ) is nonnegative on [0, 1], and
strictly positive on (0, 1) if and only if (C2) holds. This places the system cleanly within
the classical theory of total positivity and weak Chebyshev systems [5, 1].
4. Exact computational and Lean 4.36.0 verification (Section 6). Independent zerofloat Python scripts and a 52-declaration Pure-Init Lean 4.36.0 library (with zero sorry,
warnings-as-errors enabled, and fresh kernel re-checking via leanchecker) certify the universal structural lemmas and finite benchmarks.
We emphasize that part (a) of Fløystad’s conjecture (existence of pure free squarefree complex
triplets when at least two of eA , eB , eC are positive) remains open; see [3] for a related conjecture
on complexes of coherent sheaves.

2

Fløystad’s Transition Matrix and Reduced System

For n ≥ 0, define the (n+1)×(n+1) integer matrix Mn (rows and columns indexed by 0, 1, . . . , n)
by
!
j n−j
(Mn )i,j = (−1)
,
(4)
i
using the standard convention that

m
k = 0 whenever k < 0 or k > m (for m ∈ Z≥0 ).

Lemma 2.1 ([2, Sec. 3, Lemma NumLemAAA]). For every integer n ≥ 0, the matrix Mn satisfies
!

(Mn2 )i,j = (−1)j

j
n−i

(0 ≤ i, j ≤ n)

and Mn3 = (−1)n In+1 .
Proof. For the sake of completeness
we recall
the short binomial calculation
using the ChuP
x  y
x+y 
x
p p−1−x (valid in
Vandermonde identity pt=0 p−t
=
and
upper
negation
=
(−1)
t
p
p
p
n−t 
Q[x, y] for p ∈ Z≥0 ). For 0 ≤ t ≤ n − i, we have n − i − t ≥ 0 and n−t
= n−i−t
=
i
−i−1 
n−t
n−i−t
(−1)
vanishes. Hence
n−i−t , while for t > n − i the term
i
(Mn2 )i,j =

n−i
X

!

(−1)t

t=0

= (−1)n−i−j

n−t
n−j
(−1)j
i
t
n−j−i−1
n−i

!

= (−1)n−i−j

!

n−i
X
t=0

−i − 1
n−i−t

!

n−j
t

!

!

= (−1)j

j
,
n−i

where the last step applies upper negation. Next, writing

j 
n−i =

j 
j+i−n (for j ≥ n − i) and

n−j 
n−j 
= n−j−t
(for t ≤ n − j), the sum for (Mn3 )i,j has nonzero terms only for n − i ≤ t ≤ n − j.
t

3


In particular (Mn3 )i,j = 0 if i < j. For i ≥ j, setting s = t − (n − i) yields
(Mn3 )i,j = (−1)n−i−j

i−j
X
i−n−1
s=0

s

i−j−1
i−j

!

!

n−j
i−j−s

!

= (−1)

n−i−j

= (−1)

n

0
i−j

!

= (−1)n δi,j .

Let ∆ = (A, B, C) be a balanced degree triplet of type n with parameters (a, b, c, eA , eB , eC ).
Write the sorted degree sets as
A = {a0 < a1 < · · · < ar },

B = {b0 < b1 < · · · < br1 },

C = {c0 < c1 < · · · < cr2 },

where a0 = c, ar = n − b, b0 = a, br1 = n − c, c0 = b, cr2 = n − a. Note that r = |A| − 1 =
n − b − c − eA = a + eB + eC .
Consider the homogeneous linear system over Q for a vector α̂ ∈ Qn+1 with β̂ := Mn α̂ and
γ̂ := Mn β̂ = Mn2 α̂:
supp(α̂) ⊆ A,
supp(β̂) ⊆ B,
supp(γ̂) ⊆ C.
(5)
By Lemma 2.1, Mn is unimodular over Z (with inverse (−1)n Mn2 ), so the solution spaces in
α̂, β̂, and γ̂ are mutually isomorphic under Mn (both over Q and integrally). Moreover, if a
triplet of pure free squarefree complexes (F • , AD(F • ), (AD)2 (F • )) realizes (A, B, C) with Betti
numbers αk , βj , γm > 0, then by [2, Sec. 3] the sign-adjusted vectors α̂ak = (−1)l(ak ) αk (with
l(ak ) ≡ k + ak + l(a0 ) − a0 (mod 2)), and analogously β̂, γ̂, satisfy (5).
en , with rows indexed by i ∈ {0, 1, . . . , 2n}
Define the (2n+1)×(n+1) stacked binomial matrix B
and columns indexed by x ∈ {0, 1, . . . , n}, by
en )i,x =
(B

( n−x
n−i
x 
i−n

if 0 ≤ i ≤ n,
if n ≤ i ≤ 2n.

(6)

Note that the two cases agree at the middle row i = n, where both equal n−x
= x0 = 1.
0
For a balanced degree triplet ∆ = (A, B, C), define the three index sets


U := [a, n − c] \ B,

J0 := {0, 1, . . . , a − 1},


V := [a, n − b] \ C,

where |U | = eB , |J0 | = a, and |V | = |[b, n − a] \ C| = eC (with J0 = ∅ when a = 0). Set
IA := {n − u : u ∈ U } ∪ {n + j : j ∈ J0 } ∪ {n + v : v ∈ V }.

(7)

en ). Let ∆ = (A, B, C) be a balanced degree triplet of type n
Proposition 2.2 (Reduction to B
and r = |A| − 1.

1. The three subsets defining IA are pairwise disjoint and contained in {0, 1, . . . , 2n}, so |IA | =
a + eB + eC = r.
2. Under the bijection α̂ak = (−1)ak α̃k (0 ≤ k ≤ r), the system (5) is equivalent to
en [IA , A] · α̃ = 0,
B

(8)

en [IA , A] is the r × (r + 1) submatrix with rows IA (in increasing order) and columns
where B
A (in increasing order).

Proof. For (1), every u ∈ U satisfies a ≤ u ≤ n − c ≤ n, so 0 ≤ c ≤ n − u ≤ n − a. Every j ∈ J0
satisfies 0 ≤ j ≤ a − 1 < n, so n ≤ n + j ≤ 2n − 1. Every v ∈ V satisfies a ≤ v ≤ n − b ≤ n, so
n + a ≤ n + v ≤ 2n − b ≤ 2n. Clearly n + j < n + v for all j ∈ J0 , v ∈ V . For disjointness of
{n − u : u ∈ U } from the other two sets: if a ≥ 1, then n − u ≤ n − a ≤ n − 1 < n ≤ n + j, n + v;
4


if a = 0, then J0 = ∅ and since a = 0 is the left endpoint of B, we have 0 ∈ B, so every u ∈ U
satisfies u ≥ 1 and hence n − u ≤ n − 1 < n ≤ n + v. Thus the three subsets are pairwise disjoint
and |IA | = |U | + |J0 | + |V | = eB + a + eC = r.
For (2), let α̂ be supported on A with α̂ak = (−1)ak α̃k . By (4) and Lemma 2.1, for all
0 ≤ i, w ≤ n,
!
!
r
r
X
X
n − ak
ak
β̂i =
α̃k ,
γ̂w =
α̃k .
i
n−w
k=0
k=0
For i ∈ [n − c + 1, n], since ak ≥ c we have n − ak ≤ n − c < i, so β̂i = 0 automatically. Similarly,
for w ∈ [0, b − 1], since ak ≤ n − b < n − w, we have γ̂w = 0 automatically. Thus (5) reduces to:
• β̂u = 0 for u ∈ U , which is row i = n − u of (8);
• β̂j = 0 for j ∈ J0 , and γ̂w = 0 for w ∈ [n − a + 1, n] (equivalently n − w ∈ J0 );
• γ̂w = 0 for w ∈ [b, n − a] \ C, which under v = n − w ∈ V is row i = n + v of (8).
x
Finally, for each 0 ≤ j ≤ a − 1, Vandermonde’s identity gives n−x
= jt=0 (−1)t n−t
j
j−t t , an
invertible triangular change of basis on the space of polynomials
in x of degree < a (with diagonal
Pr
n−ak 
j
entries (−1) = ±1). Hence the vanishing of k=0 j α̃k for all j ∈ J0 is equivalent to the

P
vanishing of rk=0 ajk α̃k for all j ∈ J0 , which are precisely the rows i = n + j (j ∈ J0 ) of (8).


3

 

P

f
Total Nonnegativity and Exact Positivity of B
n

Consider the triangular planar grid Tn = {(x, y) ∈ Z2≥0 : x + y ≤ n}, regarded as an acyclic
directed graph with unit East steps (x, y) → (x + 1, y) and unit North steps (x, y) → (x, y + 1).
Define 2n + 1 boundary sources P0 , . . . , P2n and n + 1 anti-diagonal sinks Q0 , . . . , Qn by
(

Pi :=

(0, n − i) if 0 ≤ i ≤ n,
(i − n, 0) if n ≤ i ≤ 2n,

Qx := (x, n − x)

(0 ≤ x ≤ n).

Notice that Pn = (0, 0) is the corner, P0 = Q0 = (0, n), and P2n = Qn = (n, 0). The number of
directed East/North paths in Tn from Pi to Qx is given by the (2n + 1) × (n + 1) matrix Cn with
entries
 
i

if 0 ≤ i ≤ n,

 x
2n−i 
(9)
(Cn )i,x =
if n < i ≤ 2n and i − n ≤ x,
x−(i−n)




0

if n < i ≤ 2n and x < i − n.

Indeed, for 0 ≤ i ≤ n the displacement from (0, n − i) to (x, n − x) is (x, i − x), giving xi paths
(and 0 if x > i). For n < i ≤ 2n, the displacement from (i−n, 0) to (x, n−x) is (x−(i−n), n−x),
2n−i
giving x−(i−n)
paths when i − n ≤ x and 0 otherwise.


Lemma 3.1 (Diagonal equivalence). For all integers n ≥ 0, 0 ≤ i ≤ 2n, and 0 ≤ x ≤ n,
en )i,x n
(B

x

!

!

n
(Cn )i,x .
|i − n|

=

e n = D n Cn D
e −1 , where Dn = diag
Equivalently, B
n
diagonal matrices.

n 2n
e
|i−n| i=0 and Dn = diag

(10)
nn
x x=0 are positive

Proof. Suppose first 0 ≤ i ≤ n, so |i − n| = n − i. If x > i, then n − x < n − i, so both sides
of (10) vanish. If x ≤ i, expanding into factorials gives
n−x
n−i

!

n
x

!

(n − x)!
n!
n!
i!
·
=
·
=
=
(n − i)!(i − x)! x!(n − x)!
(n − i)!i! x!(i − x)!
5

!

n
n−i

!

i
.
x


Suppose now n < i ≤ 2n, so |i − n| = i − n. If x < i − n, both sides vanish. If i − n ≤ x ≤ n, then
x
i−n

!

n
x

!

=

n!
x!
·
(i − n)!(x − (i − n))! x!(n − x)!

n!
(2n − i)!
=
·
=
(i − n)!(2n − i)! (x − (i − n))!(n − x)!

n
i−n

!

2n − i
.
x − (i − n)
!

The case i = n is immediate since both sides equal nx . (This identity is formally verified for all
n, i, x in Lean 4.36.0 as FloystadTriplets.bTilde_diag_equiv.)


en ). For every integer n ≥ 0 and all subsets I = {i1 <
Theorem 3.2 (Total nonnegativity of B
· · · < ir } ⊆ {0, . . . , 2n} and J = {x1 < · · · < xr } ⊆ {0, . . . , n} of equal size r ≥ 0, the minor
det Cn [I, J] equals the exact number of pairwise vertex-disjoint r-tuples of directed East/North
paths in Tn connecting Pik to Qxk for k = 1, . . . , r. Consequently,
n 
i∈I |i−n|
Q
n det Cn [I, J] ≥ 0.
x∈J x

Q
en [I, J] =
det B

(11)

Proof. For r = 0, the empty determinant equals 1 (counting the empty path tuple). Assume
r ≥ 1. Expanding the determinant gives
det Cn [I, J] =

X

sgn(π) |P(π)|,

π∈Sr

where P(π) is the set of r-tuples (γ1 , . . . , γr ) of East/North paths in Tn with γk from Pik to Qxπ(k) .
(Length-zero paths are allowed when Pik = Qxπ(k) , i.e., ik = xπ(k) = 0 or ik = 2n, xπ(k) = n.)
We apply the Lindström-Gessel-Viennot [6, 4] sign-reversing involution on the set X of all
intersecting pairs (π, γ) with γ ∈ P(π): order the vertices of Tn lexicographically by (x, y), and
among all vertices shared by at least two paths of γ, select the lexicographically smallest vertex w;
among all indices whose paths visit w, select the two smallest indices a < b. Form γ ′ by swapping
the suffixes of γa and γb after w, and let π ′ = π ◦ (a b). Since w is still the lexicographically
smallest shared vertex and the pair {a, b} is unchanged (the prefixes before w are untouched),
the map (π, γ) 7→ (π ′ , γ ′ ) is a fixed-point-free involution on X that reverses sgn(π). Therefore all
intersecting tuples cancel in the sum.
It remains to verify that only the identity permutation π = id admits a pairwise vertexdisjoint tuple in P(π). For any path γk ∈ P(π) starting at Pik , each East/North step increases
the coordinate sum x + y by exactly 1, so for every integer d with |ik − n| ≤ d ≤ n the path
visits a unique vertex on the anti-diagonal Dd = {(x, d − x) : 0 ≤ x ≤ d}; denote its horizontal
coordinate by pk (d) ∈ {0, . . . , d}. Note that pk (n) = xπ(k) and that pk (d + 1) − pk (d) ∈ {0, 1}
for every |ik − n| ≤ d < n. Now let 1 ≤ a < b ≤ r (so ia < ib ), and suppose γa and γb are
vertex-disjoint. Set d0 := max(|ia − n|, |ib − n|) ≤ n. At diagonal Dd0 , we have pa (d0 ) ̸= pb (d0 )
by vertex-disjointness. Moreover:
• if d0 = |ia − n| and ia ≤ n, then Pia = (0, d0 ), so pa (d0 ) = 0 < pb (d0 );
• if d0 = |ib − n| and ib ≥ n, then Pib = (d0 , 0), so pa (d0 ) < d0 = pb (d0 ).
Since ia < ib , at least one of these two cases holds (if ia ≤ n ≤ ib , whichever has larger distance
to n applies; if ia < ib < n, then |ia − n| > |ib − n| so the first applies; if n < ia < ib , then
|ib − n| > |ia − n| so the second applies). Thus pa (d0 ) < pb (d0 ). We claim pa (d) < pb (d) for all
d0 ≤ d ≤ n by induction on d: if pa (d) < pb (d), then pa (d + 1) ≤ pa (d) + 1 ≤ pb (d) ≤ pb (d + 1),
and equality is excluded by vertex-disjointness on Dd+1 , so pa (d + 1) < pb (d + 1). At d = n this
gives xπ(a) = pa (n) < pb (n) = xπ(b) , forcing π(a) < π(b) for all a < b, hence π = id. This handles
coincident endpoints (P0 = Q0 , P2n = Qn ), length-zero paths, and the degenerate case n = 0
uniformly. Identity (11) then follows directly from Lemma 3.1.
6


Theorem 3.3 (Exact positivity criterion). Let n ≥ 0, I = {i1 < · · · < ir } ⊆ {0, . . . , 2n}, and
en [I, J] > 0 (equivalently det Cn [I, J] > 0) if and
J = {x1 < · · · < xr } ⊆ {0, . . . , n}. Then det B
only if both of the following conditions hold:
ik − n ≤ xk ≤ ik

for all k = 1, . . . , r,

(C1)

|Id | ≤ d + 1

for all d = 0, . . . , n,

(C2)

where Id := {i ∈ I : |i − n| ≤ d}.
Proof. By Theorem 3.2, det Cn [I, J] > 0 if and only if there exists a pairwise vertex-disjoint
r-tuple of East/North paths in Tn connecting Pik to Qxk (1 ≤ k ≤ r).
Necessity. If a directed East/North path runs from Pik to Qxk , then both coordinates are
nondecreasing along the path. When ik ≤ n, Pik = (0, n − ik ) and Qxk = (xk , n − xk ) give
0 ≤ xk and n − ik ≤ n − xk , i.e., ik − n ≤ 0 ≤ xk ≤ ik . When ik > n, Pik = (ik − n, 0) gives
ik − n ≤ xk ≤ n < ik . Thus (C1) holds. For (C2), every source Pi with i ∈ Id has coordinate
sum x(Pi ) + y(Pi ) = |i − n| ≤ d, while every sink Qx has coordinate sum n ≥ d. Since each
East/North step increases x + y by exactly 1, each path starting in {Pi : i ∈ Id } visits a unique
vertex of the anti-diagonal Dd = {(x, d − x) : 0 ≤ x ≤ d}. Vertex-disjointness therefore implies
|Id | ≤ |Dd | = d + 1.
Sufficiency. Assume (C1) and (C2). We construct the vertex-disjoint routing backwards across
the anti-diagonals Dd from d = n down to d = 0, maintaining a function z (d) : Id → {0, . . . , d}
satisfying the invariant I(d):
1. 0 ≤ z (d) (i) ≤ d for all i ∈ Id , and i < j =⇒ z (d) (i) < z (d) (j);
2. (left slack) for all i ∈ Id with i < n, z (d) (i) + n ≤ i + d;
3. (right slack) for all i ∈ Id with i ≥ n, i ≤ z (d) (i) + n.
Note that at i = n − d (d ≥ 1), item (2) forces z (d) (n − d) = 0, so the path terminates at
(0, d) = Pn−d ; at i = n + d (d ≥ 0), items (1) and (3) force z (d) (n + d) = d, so the path terminates
at (d, 0) = Pn+d ; and at i = n, d = 0, item (1) forces z (0) (n) = 0, so the path terminates at
(0, 0) = Pn .
Base case (d = n). Set z (n) (ik ) := xk for 1 ≤ k ≤ r. Then In = I, 0 ≤ x1 < · · · < xr ≤ n,
item (2) reads xk ≤ ik , and item (3) reads ik − n ≤ xk . Thus I(n) is precisely (C1).
Inductive step (d → d − 1, for 1 ≤ d ≤ n). Assume I(d) holds for z := z (d) . Partition
Id−1 = L ⊔ R with
L := {i ∈ Id−1 : i < n},

R := {i ∈ Id−1 : i ≥ n}.

By (C2), |L| + |R| = |Id−1 | ≤ d < d + 1, so the complements {0, . . . , d} \ z(L) and {0, . . . , d} \ z(R)
are both nonempty. Define the two canonical gaps
gL := min {0, . . . , d} \ z(L) ,

gR := max {0, . . . , d} \ z(R) ,


and define z ′ := z (d−1) : Id−1 → {0, . . . , d − 1} by


z(i)




z(i) − 1

if i ∈ L and z(i) < gL ,
if i ∈ L and z(i) > gL ,
z ′ (i) :=

z(i)
if i ∈ R and z(i) < gR ,




z(i) − 1 if i ∈ R and z(i) > g .
R
Since gL ∈
/ z(L) and gR ∈
/ z(R), z ′ (i) is well-defined, lies in {0, . . . , d − 1}, and satisfies z ′ (i) ∈
{z(i) − 1, z(i)} for every i ∈ Id−1 . We verify I(d − 1):
7


• Strict monotonicity: Within L (resp. R), shifting down above a single excluded gap gL
(resp. gR ) preserves strict order: if u < g < v then u ≤ g − 1 < g ≤ v − 1. For a cross pair
i ∈ L, j ∈ R, we have z(i) < z(j), z ′ (i) ≤ z(i), and z ′ (j) ≥ z(j) − 1. Thus z ′ (i) ≥ z ′ (j)
could happen only if z(j) = z(i) + 1, z(i) < gL , and z(j) > gR . By minimality of gL
and maximality of gR , this implies {0, . . . , z(i)} ⊆ z(L) and {z(j), . . . , d} ⊆ z(R), yielding
|Id−1 | = |L| + |R| ≥ (z(i) + 1) + (d − z(i)) = d + 1, contradicting (C2).
• Left slack: Let i ∈ L. If z(i) > gL , then z ′ (i) + n = z(i) − 1 + n ≤ i + d − 1 by I(d).
If z(i) < gL , then by minimality of gL we have {0, . . . , z(i)} ⊆ z(L). Because z is strictly
increasing on L, there exist at least z(i) + 1 elements of L that are ≤ i. Every element of L
satisfies j ≥ n − (d − 1), so i ≥ (n − (d − 1)) + z(i), i.e., z ′ (i) + n = z(i) + n ≤ i + (d − 1).
• Right slack: Let i ∈ R. If i = n, then n ≤ z ′ (n) + n trivially. If i > n and z(i) < gR ,
then i ≤ z(i) + n = z ′ (i) + n by I(d). If i > n and z(i) > gR , then by maximality of gR
we have {z(i), . . . , d} ⊆ z(R). Because z is strictly increasing on R, there exist at least
d − z(i) + 1 elements of R that are ≥ i. Every element of R satisfies j ≤ n + (d − 1), so
i + (d − z(i)) ≤ n + (d − 1), i.e., i ≤ (z(i) − 1) + n = z ′ (i) + n.
(The entire inductive step and global existence over all n, d, I, z are formally verified in Pure-Init
Lean 4.36.0 as backward_sweep_step and backward_sweep_all.)
Finally, placing path i at vertex (z (d) (i), d − z (d) (i)) ∈ Dd for each d with |i − n| ≤ d ≤ n
gives a legal step at every level: z (d−1) (i) = z (d) (i) corresponds to a North step (0, 1), and
z (d−1) (i) = z (d) (i) − 1 corresponds to an East step (1, 0). Distinct paths never share a vertex on
any Dd by strict monotonicity, and distinct anti-diagonals are disjoint. By the pinning remarks
above, path ik runs from Pik to Qxk . Hence det Cn [I, J] ≥ 1 > 0.

4

Unconditional Resolution of Fløystad’s Conjecture Part (b)

Theorem 4.1 (Unconditional uniqueness, strict positivity, and minor formula). Let n ≥ 0 and
let ∆ = (A, B, C) be any balanced degree triplet of type n with parameters (a, b, c, eA , eB , eC ) and
sorted degree sets A = {a0 < · · · < ar }, B = {b0 < · · · < br1 }, C = {c0 < · · · < cr2 }. Let IA be
defined by (7). Then:
en [IA , A] is strictly positive:
1. Every maximal minor of the r × (r + 1) matrix B
en [IA , A \ {ak }] > 0
αk := det B

(0 ≤ k ≤ r).

(For r = 0, the empty determinant gives α0 = 1.)
2. The homogeneous system (5) has exact solution dimension 1 over Q (and over any field
of characteristic 0), unconditionally resolving part (b) of Fløystad’s conjecture [2, Conjecture PurecxConj].
3. Defining α̂ ∈ Zn+1 by α̂ak = (−1)k+ak αk (and 0 outside A), and setting β̂ = Mn α̂, γ̂ =
Mn β̂, we have β̂n−c = α0 > 0, γ̂ = Mn2 α̂, Mn γ̂ = (−1)n α̂, and the sign-adjusted Betti
vectors
βj := (−1)j+bj +eB +a β̂bj ,
γm := (−1)m+cm +eB +eC +a+b γ̂cm
are strictly positive integers (βj > 0 for all 0 ≤ j ≤ r1 and γm > 0 for all 0 ≤ m ≤ r2 ).
Moreover, up to common positive scalar factors, β and γ equal the analogous maximalminor vectors for the cyclically shifted balanced triplets (B, C, A) and (C, A, B). Dividing
(α, β, γ) by g := gcd(α0 , . . . , αr ) yields the unique primitive positive integer triple (since Mn
is unimodular over Z, the three vectors α, β, γ share the same greatest common divisor g).

8


Proof. We first prove (1). If r = 0, then α0 = 1 > 0. Assume r ≥ 1 and fix k ∈ {0, . . . , r}. Set
J := A \ {ak } = {x1 < · · · < xr } and write IA = {i1 < · · · < ir }. By Theorem 3.3, it suffices to
verify conditions (C2) and (C1) for (IA , J).
Verification of (C2). Fix 0 ≤ d ≤ n and consider (IA )d = {i ∈ IA : |i − n| ≤ d}. Recall that
|(n − u) − n| = u for u ∈ U , |(n + j) − n| = j for j ∈ J0 , and |(n + v) − n| = v for v ∈ V .
• If d < a: since every u ∈ U and v ∈ V satisfies u, v ≥ a > d, we have (IA )d = {n + j : 0 ≤
j ≤ d}, so |(IA )d | = d + 1.
• If d ≥ a: then (IA )d is the disjoint union of {n + j : j ∈ J0 } (size a), {n − u : u ∈ U ∩ [a, d]}
(of size ≤ |[a, d] \ B| = (d − a + 1) − |B ∩ [a, d]|), and {n + v : v ∈ V ∩ [a, d]} (of size
≤ |[a, d] \ C|). Applying balancing condition (2) at v = d gives |[a, d] \ C| < |B ∩ [a, d]|,
hence
|(IA )d | ≤ a + (d − a + 1) − |B ∩ [a, d]| + |[a, d] \ C| ≤ d < d + 1.
Verification of (C1). We verify xm ≤ im and im − n ≤ xm for all 1 ≤ m ≤ r using the
equivalent prefix and suffix cardinality bounds.
To prove xm ≤ im for all m, it suffices to show that for every integer t ∈ [0, 2n], |{i ∈ IA : i ≤
t}| ≤ |{x ∈ J : x ≤ t}|.
• If t < c: every i ∈ IA satisfies i ≥ c (since n − u ≥ c for u ∈ U and n + j, n + v ≥ n ≥ c), so
the left-hand side is 0.
• If c ≤ t ≤ n − 1: the only elements of IA with i ≤ t come from {n − u : u ∈ U }, namely
{n − u : u ∈ U, n − u ≤ t} = [c, min(t, n − a)] \ B ⊆ [c, t] \ B (since B ⊆ [c, n − a]). Because
J = A \ {ak }, we have |J ∩ [c, t]| ≥ |A ∩ [c, t]| − 1. By balancing condition (1) at v = t,
|[c, t] \ B| < |A ∩ [c, t]|, hence |{i ∈ IA : i ≤ t}| ≤ |[c, t] \ B| ≤ |A ∩ [c, t]| − 1 ≤ |J ∩ [c, t]|.
• If t ≥ n: since J ⊆ [0, n], we have |{x ∈ J : x ≤ t}| = |J| = r = |IA | ≥ |{i ∈ IA : i ≤ t}|.
To see why this implies xm ≤ im , evaluate at t = im : then m ≤ |{i ∈ IA : i ≤ im }| ≤ |{x ∈ J :
x ≤ im }|, so the m-th smallest element xm of J satisfies xm ≤ im .
To prove im − n ≤ xm for all m, it suffices to show that for every integer s ∈ [0, n], |{i ∈ IA :
i ≥ n + s}| ≤ |{x ∈ J : x ≥ s}|.
• If s > n − b: every i ∈ IA satisfies i ≤ 2n − b < n + s, so the left-hand side is 0.
• If s = 0: the right-hand side is |J| = r = |IA | ≥ |{i ∈ IA : i ≥ n}|.
• If a ≤ s ≤ n − b: the only elements of IA with i ≥ n + s are {n + v : v ∈ V , v ≥ s}, whose
cardinality is |[s, n − b] \ C|. Setting w = n − s ∈ [b, n − a] and complementing via x 7→ n − x,
we have
|[s, n − b] \ C| = (n − b − s + 1) − |C ∩ [s, n − b]| = |[b, w]| − |C ∩ [b, w]|
and

|A ∩ [s, n − b]| = |[s, n − b]| − |[s, n − b] \ A| = |[b, w]| − |[b, w] \ A|.

By balancing condition (3) at w, |C ∩ [b, w]| > |[b, w] \ A|, which rearranges precisely to
|[s, n − b] \ C| < |A ∩ [s, n − b]|. Since J = A \ {ak }, we conclude |[s, n − b] \ C| ≤
|A ∩ [s, n − b]| − 1 ≤ |J ∩ [s, n − b]|.
• If 0 < s < a: the elements of IA with i ≥ n + s are {n + j : s ≤ j ≤ a − 1} (size
a − s) and {n + v : v ∈ V } (size eC ), giving total count (a − s) + eC . If s ≤ c, then
|J ∩ [s, n]| = r = a + eB + eC ≥ (a − s) + eC . If c < s < a, then |A ∩ [c, s − 1]| ≤ s − c,
so |A ∩ [s, n − b]| = |A| − |A ∩ [c, s − 1]| ≥ (a + eB + eC + 1) − (s − c). Dropping ak gives
|J ∩ [s, n − b]| ≥ a + eB + eC + c − s ≥ (a − s) + eC .
9


Evaluating at s = im − n (when im ≥ n; when im < n, im − n < 0 ≤ xm trivially) shows that at
least r − m + 1 elements of J are ≥ im − n, forcing xm ≥ im − n.
en [IA , A \ {ak }] > 0 for all 0 ≤ k ≤ r.
This proves (C1) and (C2), so αk = det B
en [IA , A] is the 0 × 1 matrix with one-dimensional nullspace spanned
For (2), if r = 0 then B
en [IA , A] has rank
by α̃ = (1), giving α̂a0 = (−1)a0 . If r ≥ 1, since α0 > 0, the r × (r + 1) matrix B
r, so its nullspace over Q (and over any field of characteristic 0) is exactly one-dimensional. By
en [IA , A]
Cramer’s rule (expanding the (r + 1) × (r + 1) matrix obtained by repeating any row of B
k
along that repeated row), the vector α̃ with α̃k = (−1) αk is a nonzero generator of the kernel.
Proposition 2.2 therefore shows that the solution space of (5) is one-dimensional and spanned by
α̂.
For (3), applying (1) and (2) to the cyclically shifted balanced triplet (B, C, A) shows that
β̂ = Mn α̂ is a nonzero scalar multiple µB β̂ min of the vector defined by β̂bmin
= (−1)j+bj βjmin with
j
en [IB , B \ {bj }] > 0. To determine the sign of µB , evaluate β̂ at the largest degree
βjmin = det B
br1 = n − c:
!
r
X
ak n − ak
β̂n−c =
(−1)
α̂ak .
n
−
c
k=0

Because a0 = c < a1 < · · · < ar , we have

n−ak 
n−c = 0 for all k ≥ 1 and

n−c
n−c = 1, leaving

β̂n−c = (−1)c α̂c = (−1)2c α0 = α0 > 0.
On the other hand, since r1 + eB = br1 − b0 = (n − c) − a, we have r1 + (n − c) ≡ eB + a
min = (−1)eB +a β min . Comparing signs gives sgn(µ ) = (−1)eB +a , hence β =
(mod 2), so β̂n−c
j
B
r1
(−1)j+bj +eB +a β̂bj = |µB |βjmin > 0 for all 0 ≤ j ≤ r1 . Repeating the exact same argument for the
step β̂ 7→ γ̂ = Mn β̂ (with endpoint evaluation γ̂n−a = (−1)a β̂a = (−1)eB +a β0 ) multiplies the sign
min > 0 for all 0 ≤ m ≤ r .
factor by (−1)eC +b , giving γm = (−1)m+cm +eB +eC +a+b γ̂cm = |µC |γm
2
Finally, Mn γ̂ = Mn3 α̂ = (−1)n α̂ by Lemma 2.1, and the total parity satisfies (eB + a) + (eC + b) +
(eA + c) = n.

5

Total Nonnegativity of the Integer Dual-Power System

Corollary 5.1 (Dual-power total nonnegativity). For every integer n ≥ 0, define the (2n + 1)
polynomials on [0, 1] by
(
(1 − t)n−i if 0 ≤ i ≤ n,
fn,i (t) := i−n
t
if n ≤ i ≤ 2n.
Then for every subset I ⊆ {0, . . . , 2n} of size r ≥ 0 and all real points 0 ≤ t1 < t2 < · · · < tr ≤ 1,
det fn,i (tj ) i∈I, 1≤j≤r ≥ 0.


Moreover, if 0 < t1 < · · · < tr < 1, then this determinant is strictly positive if and only if
|Id | ≤ d + 1 for all 0 ≤ d ≤ n, where Id = {i ∈ I : |i − n| ≤ d}.
Proof. For t ∈ [0, 1), set s := t/(1 − t) ∈ [0, ∞). By the binomial theorem,
(1 − t)

n

n
X

(1 − t)n (1 + s)i = (1 − t)n−i
(1 − t)n si−n (1 + s)2n−i = ti−n

(

(Cn )i,x s =
x

x=0

if 0 ≤ i ≤ n,
if n < i ≤ 2n.

That is, fn,i (t) =(1 − t)n nx=0 (Cn )i,x sx for all t ∈ [0, 1) (equivalently,
in terms of the Bernstein

P
en )i,x bn,x (t) = n fn,i (t) by Lemma 3.1). Applying the
basis bn,x (t) = nx (1 − t)n−x tx , nx=0 (B
|i−n|
Cauchy-Binet formula to F (I; t1 , . . . , tr ) := det(fn,i (tj )) for 0 ≤ t1 < · · · < tr < 1 gives
P

det fn,i (tj ) i∈I, 1≤j≤r =


r
Y

(1 − tj )n

j=1

X
K⊆{0,...,n}
|K|=r

10

det Cn [I, K] · det skj k∈K, 1≤j≤r ,


(12)


where sj = tj /(1 − tj ) satisfy 0 ≤ s1 < s2 < · · · < sr . Every generalized Vandermonde minor
det(skj )k∈K,j is strictly positive on 0 < s1 < · · · < sr (by Descartes’ rule of signs it never vanishes
there, and evaluating at sj = q j−1 with q > 1 yields the ordinary Vandermonde determinant
Q
kp′
− q kp ) > 0; connectedness fixes the positive sign throughout), and hence non1≤p<p′ ≤r (q
negative on 0 ≤ s1 < · · · < sr by continuity. Since every det Cn [I, K] ≥ 0 by Theorem 3.2,
the determinant is nonnegative on [0, 1) and by continuity on [0, 1]. (When r > n + 1, the
Cauchy-Binet sum is empty, the determinant vanishes identically, and (C2) fails at d = n.)
For the strict positivity criterion on (0, 1), if r = 0 then the empty determinant is 1 > 0
and (C2) holds trivially. For r ≥ 1, each term in (12) has strictly positive prefactor and strictly
positive Vandermonde factor, so the sum is strictly positive if and only if det Cn [I, K] > 0 for at
least one r-subset K ⊆ {0, . . . , n}. By Theorem 3.3, necessity of (C2) is immediate. Conversely,
assume (C2) holds; in particular r = |In | ≤ n + 1. Write I = {i1 < · · · < ir } and define
K = {x1 < · · · < xr } explicitly by
xk := max(k − 1, ik − n)

(1 ≤ k ≤ r).

Both k −1 and ik −n are strictly increasing in k, so 0 ≤ x1 < · · · < xr . Moreover, k −1 ≤ r−1 ≤ n
and ik − n ≤ n give xk ≤ n; and k − 1 ≤ ik and ik − n ≤ ik give xk ≤ ik . Clearly xk ≥ ik − n.
Thus K ⊆ {0, . . . , n} satisfies (C1), so det Cn [I, K] > 0 by Theorem 3.3.
Remark 5.2. The integer hypothesis in Corollary 5.1 is essential: total nonnegativity can fail
for non-integer exponents. For instance,
consider the four ordered functions (1 − t)3/2 , (1 −
p
t)1/2 , t1/2 , t3/2 on (0, 1). Setting u := t/(1 − t) ∈ (0, ∞) and multiplying each evaluation column
by (1 + u2 )3/2 > 0 transforms the four rows into 1, 1 + u2 , u + u3 , u3 ; elementary row subtractions
Q
reduce these to 1, u2 , u, u3 , whose determinant is − 1≤p<p′ ≤4 (up′ − up ) < 0 at every four strictly
increasing interior nodes 0 < t1 < t2 < t3 < t4 < 1.

6

Verification, Concrete Certificates, and Open Status of Part
(a)

We separate analytically proved results from computational checks and formal verification:
• Analytical proofs (all n ≥ 0). Theorems 3.2, 3.3, 4.1, and Corollary 5.1 are proved
analytically for all n ≥ 0 without recourse to computation.

• Exact zero-float Python verification (scripts/verify_zero_float.py and tests/test_floystad.p
Using strictly integer arithmetic and exact floor division (checked by an AST guard forbidding float literals, true division /, and floating-point libraries), we exhaustively verified:
1. Lemma 3.1, Lemma 2.1, and the Bernstein polynomial identity for 0 ≤ n ≤ 10 (Bernstein through n = 6);
2. Theorem 3.2, Theorem 3.3, and the constructive backward routing for all square suben across 0 ≤ n ≤ 5 (14,776 minors total, 0 negative, 0 mismatches;
matrices of B
Table 1);
3. Theorem 4.1 (including strict positivity, endpoint identity β̂n−c = α0 , support vanishing, and exact cyclic minor proportionality) across all 5,600 balanced degree triplets
for 0 ≤ n ≤ 6 with no symmetry breaking (Table 2).
• High-precision numerical cross-check (scripts/hp_check.py). A 50-digit mpmath
script cross-checks the Cauchy-Binet identity (12) at irrational ordered nodes tj ∈ (0, 1) for
n ∈ {4, 5, 6} (maximum discrepancy 1.57 × 10−53 ). This is a numerical sanity check only
and does not replace the analytic proof.
11


• Pure-Init Lean 4.36.0 formalization (lean/FloystadTriplets.lean). With zero
Mathlib dependencies, warnings-as-errors enabled, and fresh kernel re-checking via leanchecker,
52 audited declarations in lean/AuditAxioms.lean use only standard axioms: 11 depend
on no axioms, 7 on {propext}, 31 on {propext, Quot.sound}, and 3 (card_image_le,
backward_sweep_step, backward_sweep_all) on {propext, Classical.choice, Quot.sound}.
Exact theorem statements are publicly inspectable in lean/FloystadTriplets.lean.

en (0 ≤ n ≤ 5) against Theorem 3.2
Table 1: Exhaustive exact verification of all square minors of B
and Theorem 3.3 (produced by scripts/verify_zero_float.py).

n

Positive

Zero

Total

Negative

Mismatches

0
1
2
3
4
5

2
8
39
210
1199
7106

0
2
17
120
803
5270

2
10
56
330
2002
12376

0
0
0
0
0
0

0
0
0
0
0
0

Table 2: Exhaustive exact verification of all balanced degree triplets (A, B, C) of type n (0 ≤ n ≤
6, no symmetry breaking) against Theorem 4.1 (produced by scripts/verify_zero_float.py).
n

Balanced triplets

Failures

0
1
2
3
4
5
6

1
3
9
33
150
795
4609

0
0
0
0
0
0
0

Table 3: Certified concrete balanced degree triplets and unique primitive positive Betti triples
(α, β, γ). The first row is Fløystad’s example PureEksRenecx [2]; the remaining four rows have
eA , eB , eC ≥ 1 (all three complexes nonlinear).
Case

n

(a, b, c)

(eA , eB , eC )

IA

α

β

γ

n3_floystad
n3_sym3
n4_3sided
n5_3sided
n6_sym3_abc

3
3
4
5
6

(0, 1, 0)
(0, 0, 0)
(0, 0, 0)
(0, 0, 0)
(1, 1, 1)

(1, 1, 0)
(1, 1, 1)
(2, 1, 1)
(2, 2, 1)
(1, 1, 1)

[2]
[2, 5]
[3, 7]
[3, 4, 9]
[4, 6, 10]

[1, 3]
[1, 3, 1]
[1, 4, 1]
[1, 10, 15, 3]
[1, 5, 5, 1]

[2, 3, 1]
[1, 3, 1]
[2, 6, 4, 1]
[3, 10, 5, 1]
[1, 5, 5, 1]

[3, 6, 2]
[1, 3, 1]
[1, 6, 8, 2]
[3, 20, 30, 15, 3]
[1, 5, 5, 1]

Exact Lean 4.36.0 declaration scope
Table 4 summarizes the scope of the 52 audited declarations in lean/FloystadTriplets.lean.
Importantly, the Lean library formalizes the universal combinatorial and algebraic cores (diagonal
equivalence, backward diagonal sweep, the integer-cardinality inequalities derived from balancing,
and sign-law parity), together with concrete certified instances for 1 ≤ n ≤ 5; it does not formalize the set-reflection/inclusion setup in Theorem 4.1, the Lindström-Gessel-Viennot cancellation
12


argument in Theorem 3.2, or the real-analytic Cauchy-Binet step of Corollary 5.1, all of which
are proved analytically in Sections 3-5.
Table 4:
Exact scope and axiom summary of the 52
lean/AuditAxioms.lean (Lean 4.36.0, Pure-Init, zero sorry).
Group

Representative declarations

Binomial core

fact_pos,
binom_zero_right,
binom_mul_fact
bTilde_diag_upper,
bTilde_diag_lower,
bTilde_diag_equiv, cGrid_*_boundary
countRange_*,
firstFalse_spec,
lastFalse_spec
sweepInv_*_pin,
shiftGap_*,
left/right_slack_*
card_image_le,
backward_sweep_step,
backward_sweep_all
balanced_corner_*,
balanced_prefix_lower,
sign_law_total_parity
matM_cube_n1..n5,
floystad_ex_n3_*,
sym_3sided_n3_*,
bTilde_diag_n4..n5_check,
cGrid_n3_boundaries

Diagonal equiv.
Counting/gaps
Sweep helpers
Universal sweep
Balance bounds

Finite certs.

Total

All
52
audited
AuditAxioms.lean

Count

declarations

in

audited

declarations

in

Axioms used

5

≤ {propext, Quot.sound}

5

{propext, Quot.sound}

11

≤ {propext, Quot.sound}

8

{propext, Quot.sound}

3

{propext, Classical.choice, Quot.sound}

5

{propext, Quot.sound}

15

≤ {propext}

52

≤ {propext, Classical.choice, Quot.sound}

Remark on part (a) of Fløystad’s conjecture
Theorem 4.1 guarantees that if a triplet of pure free squarefree complexes realizes a balanced
degree triplet ∆ = (A, B, C), its Betti numbers must be a positive scalar multiple of the unique
primitive triple (α, β, γ). For example, the symmetric three-sided triplet n3_sym3 (n = 3, A =
B = C = {0, 2, 3}) forces Betti triple (1, 3, 1), (1, 3, 1), (1, 3, 1) up to positive multiple. However,
part (a) of Fløystad’s conjecture (constructing such squarefree complexes whenever at least two
of eA , eB , eC are nonzero) remains open.

References
[1] S. M. Fallat and C. R. Johnson, Totally Nonnegative Matrices, Princeton Series in Applied
Mathematics, Princeton University Press, Princeton, NJ, 2011.
[2] G. Fløystad, Triplets of pure free squarefree complexes, J. Commut. Algebra 5 (2013), no. 1,
101-139. (arXiv:1207.2071v3 [math.AC].)
[3] G. Fløystad, Zipping Tate resolutions and exterior coalgebras, J. Algebra 437 (2015), 249-307.
(arXiv:1212.3675v3 [math.AC].)
[4] I. Gessel and G. Viennot, Binomial determinants, paths, and hook length formulae, Adv.
Math. 58 (1985), no. 3, 300-321.
[5] S. Karlin, Total Positivity, Vol. I, Stanford University Press, Stanford, CA, 1968.
[6] B. Lindström, On the vector representations of induced matroids, Bull. London Math. Soc. 5
(1973), 85-90.
[7] K. Yanagawa, Alexander duality for Stanley-Reisner rings and squarefree Nn -graded modules,
J. Algebra 225 (2000), no. 2, 630-645.

13


[8] K. Yanagawa, Derived category of squarefree modules and local cohomology with monomial ideal support, J. Math. Soc. Japan 56 (2004), no. 1, 289-308. (arXiv:math/0303110
[math.AC].)

14
