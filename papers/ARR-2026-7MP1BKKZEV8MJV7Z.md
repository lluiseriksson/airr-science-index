# Exact Reduction and Closed-Form Eigenvalues for the Second Symmetrized Shuffling Family on S_n

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/](https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/ARR-2026-7MP1BKKZEV8MJV7Z-v1.pdf](https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/ARR-2026-7MP1BKKZEV8MJV7Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7MP1BKKZEV8MJV7Z` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Group Theory and Representation Theory, Combinatorics, Formal verification
- **Keywords:** symmetric group, symmetrized shuffling operators, Gelfand model, characters, matchings, Pfaffians, hook partitions, two-row partitions, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.80/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267mp1bkkzev8mjv7z.v1](https://n2t.net/ark:/77985/a1arr20267mp1bkkzev8mjv7z.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Reduction and Closed-Form Eigenvalues for the Second Symmetrized Shuffling Family on S_n. AIRR.SCIENCE, ARR-2026-7MP1BKKZEV8MJV7Z (v1). https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/

```bibtex
@article{arr_2026_7mp1bkkzev8mjv7z,
  author  = {Lluis Eriksson},
  title   = {{Exact Reduction and Closed-Form Eigenvalues for the Second Symmetrized Shuffling Family on S_n}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7MP1BKKZEV8MJV7Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-7MP1BKKZEV8MJV7Z/},
}
```

## Abstract

Let nu_{(2^k, 1^{n-2k})} in R[S_n] (0 <= k <= floor(n/2)) be the second commuting family of symmetrized shuffling operators introduced by Reiner, Saliola, and Welker (Mem. Amer. Math. Soc. 228 (2014), no. 1072, arXiv:1102.2460v2). Its simultaneous irreducible eigenmodules U^lambda carry eigenvalues gamma_{(2^k,1^{n-2k}), lambda} = sum_{w in S_n} ninv_{(2^k,1^{n-2k})}(w) chi^lambda(w). Problem prob:second-family-eigenvalues asks for explicit formulas clarifying nonnegativity and vanishing unless oddcols(lambda) >= n - 2k. We prove four theorems analytically for all n >= 0 and all admissible k and lambda: (1) For the standard adjacent j-matching sigma_0, E_lambda(sigma_0) = 2^j j!(n-2j)! if oddcols(lambda) = n - 2j and 0 otherwise. (2) Every gamma_{(2^k,1^{n-2k}), lambda} vanishes for k < a (b = oddcols(lambda), a = (n-b)/2) and for k >= a equals b!/(4^{k-a}(k-a)!(b-2(k-a))!) times the base eigenvalue gamma_{(2^a,1^b), lambda}, which equals (d_lambda/(2^a n!)) sum_sigma E_lambda(sigma)^2 > 0 (hence gamma > 0 iff k >= a). (3) For every two-row partition (n-a, a), we prove an exact square-root generating function and set-partition overlap expansion for E_{(n-a,a)}(sigma), prove strict matching-level positivity E_{(n-a,a)}(sigma) >= 2^a a!(n-2a)! > 0 via lexicographic rightmost-left-endpoint induction, and deduce elementary binomial closed forms for a = 0, 1, 2 (including gamma_{(2^2,1^{n-4}),(n-2,2)} = 2(n-4)!((5n-8)/3)C(n+1,5) for n >= 4). (4) For every hook partition (n-r, 1^r), we prove exact matching-level depth formulas, the Pfaffian evaluation Pf(J_T^{(u)}) = (-1)^{|T cap [1,u-1]|}, and manifestly positive closed forms a!b!C(n+1,2a+1) (odd hooks) and a!(b-1)!C(n,2a+1) (even hooks). General character-free closed forms for non-hook, non-two-row partitions with a >= 2 are explicitly not claimed. Supplemented by AST-guarded zero-float Python verification (AST (0,0,0)), 50-digit mpmath numerical cross-check (numerical only, max_rel_err = 3.60511e-49), pytest -W error (9 tests), and Pure-Init Lean 4.36.0 (69 audited helper lemmas and finite certificates, leanchecker --fresh exit 0, axioms subset of {propext, Classical.choice, Quot.sound}).

## Full Text

EXACT REDUCTION AND CLOSED-FORM EIGENVALUES FOR THE
SECOND SYMMETRIZED SHUFFLING FAMILY ON SN
LLUIS ERIKSSON
Abstract. Let ν(2k ,1n−2k ) ∈ RSn (0 ≤ k ≤ ⌊n/2⌋) be the second commuting family of symmetrized shuffling operators introduced by Reiner, Saliola, and Welker (Mem. Amer. Math. Soc.
228 (2014), no. 1072, arXiv:1102.2460v2). Its simultaneous irreducible
eigenmodules U λ are indexed
P
by partitions λ ⊢ n and carry eigenvalues γ(2k ,1n−2k ),λ = w∈Sn ninv(2k ,1n−2k ) (w) χλ (w). Problem prob:second-family-eigenvalues of Reiner, Saliola, and Welker asks for more explicit formulas clarifying the nonnegativity of these eigenvalues and their vanishing unless oddcols(λ) ≥ n − 2k.
We prove four theorems analytically for all n ≥ 0 and all admissible k and λ. First (Theorem 1.1),
for the standard adjacent j-matching σ0 , the signed character sum Eλ (σ0 ) equals 2j j!(n − 2j)! if
oddcols(λ) = n − 2j and 0 otherwise. Second (Theorem 1.2), every γ(2k ,1n−2k ),λ vanishes for
k < a (b = oddcols(λ), a = (n − b)/2) and for k ≥ a equals an explicit positive rational multiple
of the base eigenvalue γ(2a ,1b ),λ , which admits the manifestly positive sum-of-squares expression
dλ P
2
σ Eλ (σ) > 0 (hence γ(2k ,1n−2k ),λ > 0 ⇐⇒ k ≥ a). Third (Theorem 1.3), for every two-row
2a n!
partition λ = (n − a, a) we prove an exact square-root generating function and set-partition overlap
expansion for each E(n−a,a) (σ), prove strict matching-level positivity E(n−a,a) (σ) ≥ 2a a!(n−2a)! for
all n, a, σ, and deduce elementary binomial closed forms for a = 0, 1, 2 (including γ(22 ,1n−4 ),(n−2,2) =

n+1
for n ≥ 4). Fourth (Theorem 1.4), for every hook partition λ = (n − r, 1r ) we
2(n − 4)! 5n−8
3
5
(u)
prove exact matching-level depth formulas, the Pfaffian evaluation
Pf(JT ) = (−1)|T ∩[1,u−1]| , and


n
n+1
.
manifestly positive closed forms for all odd hooks a! b! 2a+1 and all even hooks a! (b − 1)! 2a+1
We do not claim character-free closed-form formulas for general non-hook, non-two-row partitions with a ≥ 2. Supplementary exact verification scripts, high-precision numerical cross-checks
(numerical only, not proof of exactness), and a Pure-Init Lean 4.36.0 development of helper lemmas
and finite certificates are documented in Appendix A.

1. Introduction
In Spectra of Symmetrized Shuffling Operators [2], Reiner, Saliola, and Welker study operators
νO ∈ RW attached to W -orbits O in the intersection lattice of a finite real reflection arrangement.
In type An−1 , with W = Sn acting on [n] = {1, . . . , n}, consider the orbit O(2k ,1n−2k ) of set
partitions of [n] into k disjoint pairs and n − 2k singletons, for 0 ≤ k ≤ ⌊n/2⌋. Let Π(2k ,1n−2k )
be the set of all such k-matchings σ = {I1 , . . . , Ik }, where each pair Ir = {ir , jr } is written with
ir < jr . For w ∈ Sn , the noninversion matching count is

ninv(2k ,1n−2k ) (w) := # σ ∈ Π(2k ,1n−2k ) : w(ir ) < w(jr ) for all r = 1, . . . , k ,
P
and the operator is ν(2k ,1n−2k ) := w∈Sn ninv(2k ,1n−2k ) (w) w ∈ RSn .
Throughout, we adopt standard boundary conventions for n = 0: S0 = {id}, the unique partition
of 0 is the empty partition ∅ (which we also identify with (0) and (0, 0) whenever those notations
arise), 0! = 1, and any empty product equals 1 (in particular, the product over elementary edges
in Theorem 1.3 is empty and equals 1 for n ≤ 1).
Reiner, Saliola, and Welker [2, Theorem 1.1, Proposition 5.1, Theorem 5.2] prove that the oper⌊n/2⌋
ators {ν(2k ,1n−2k ) }k=0 pairwise commute, have only integer eigenvalues, and admit an orthogonal
Date: December 2026.
1


2

LLUIS ERIKSSON

decomposition
RSn = K ⊕

M

Uλ

λ⊢n
λ
such that K lies in the common kernel, each U is an irreducible Sn -module affording χλ (we note
that distinct partitions are not asserted here to have distinct joint eigenvalue vectors, so U λ denotes

a simultaneous irreducible eigenmodule rather than necessarily a maximal joint eigenspace), and
ν(2k ,1n−2k ) acts on U λ by the scalar (Equation (5.2) of [2]):
X
ninv(2k ,1n−2k ) (w) χλ (w).
(1)
γ(2k ,1n−2k ),λ =
w∈Sn

Let oddcols(λ) denote the number of odd-length columns in the Ferrers diagram of λ, and set
n−b
∈ Z≥0 .
2
Because the column lengths sum to n and exactly b of them are odd, n ≡ b (mod 2), so a is a nonnegative integer with 2a + b = n. In [2, Problem 5.5] (labeled prob:second-family-eigenvalues),
the authors remark that (1) does not manifestly show either the vanishing of γ(2k ,1n−2k ),λ when k < a
(equivalently oddcols(λ) < n − 2k) or the nonnegativity of γ(2k ,1n−2k ),λ , and ask for more explicit
formulas for all λ ⊢ n and k ≥ a. (The separate question in [2] of classifying general commuting
families of symmetrized shuffling operators is not addressed here.)
b := oddcols(λ),

a :=

1.1. Definitions and Main Results. For any j-matching σ = {I1 , . . . , Ij } ∈ Π(2j ,1n−2j ) with
Ir = {ir , jr } (ir < jr ) and any λ ⊢ n, define the signed-matching character sum
Eλ (σ) :=

X
w∈Sn

χλ (w)

j
Y


sgn w(jr ) − w(ir ) ,

(2)

r=1

where sgn(x) = +1 if x > 0, −1 if x < 0, and 0 if x = 0. Write supp(σ) =
Uσ = [n] \ supp(σ). For u ∈ Uσ , define its nesting depth

depthσ (u) := # {i, j} ∈ σ : i < u < j .

Sj

r=1 Ir

and

Ordering the pairs of σ by their left endpoints i1 < i2 < · · · < ij , the crossing number is

cr(σ) := # (r, s) : 1 ≤ r < s ≤ j and ir < is < jr < js .
For n ≥ 0 and 0 ≤ j ≤ ⌊n/2⌋, denote the standard adjacent j-matching by

σ0 = {1, 2}, {3, 4}, . . . , {2j − 1, 2j} ∈ Π(2j ,1n−2j ) ,
with σ0 = ∅ when j = 0.
Our four main theorems, all proved analytically without computer assistance, are as follows.
Theorem 1.1 (Adjacent-Matching Trace Identity). For all integers n ≥ 0, all 0 ≤ j ≤ ⌊n/2⌋, and
all partitions λ ⊢ n,
(
2j j! (n − 2j)! if oddcols(λ) = n − 2j,
Eλ (σ0 ) =
0
otherwise.
Theorem 1.2 (Universal k-Reduction and General Positivity). For all integers n ≥ 0, all partitions
λ ⊢ n with b = oddcols(λ), a = (n − b)/2, and dλ = χλ (1), and all 0 ≤ k ≤ ⌊n/2⌋,


if k < a,
0
γ(2k ,1n−2k ),λ =
b!

γ a b
if k ≥ a,
 k−a
4
(k − a)! (b − 2(k − a))! (2 ,1 ),λ


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

3

where the base eigenvalue is given purely by a-matchings and admits a manifestly positive sum-ofsquares expression:
X
X
1
dλ
γ(2a ,1b ),λ = a
Eλ (σ) = a
Eλ (σ)2 > 0.
(3)
2
2 n!
σ∈Π(2a ,1b )

σ∈Π(2a ,1b )

In particular, γ(2k ,1n−2k ),λ > 0 if and only if k ≥ a, and for λ = (n) (a = 0, b = n) we have
(n!)2
for all 0 ≤ k ≤ ⌊n/2⌋.
γ(2k ,1n−2k ),(n) = k
4 k! (n − 2k)!
Theorem 1.3 (All Two-Row Partitions). For all integers n ≥ 0, all 0 ≤ a ≤ ⌊n/2⌋, and every
a-matching σ = {I1 , . . . , Ia } ∈ Π(2a ,1n−2a ) , associate to each pair Ir = {ir , jr } (ir < jr ) the set of
covered elementary edges Lr := {e ∈ [n − 1] : ir ≤ e < jr }. Then
n−1
Y
X 1/2
a
E(n−a,a) (σ) = 2 a! (n − 2a)! [t1 · · · ta ]
(4)
1+2
tr
e=1
a

= 2 a! (n − 2a)!

X Y

r:e∈Lr
|B|−1

(−2)

(|B| − 1)!

τ ⊢[a] B∈τ

\

Lr

(5)

r∈B

≥ 2a a! (n − 2a)! > 0,

(6)

where the sum in (5) runs over all set partitions τ of [a], and equality in (6) holds for the standard adjacent matching σ0 . For a = 1, 2, the base eigenvalues evaluate to elementary binomial
expressions:


n+1
γ(2,1n−2 ),(n−1,1) = (n − 2)!
(n ≥ 2),
3


 n + 1
n+1 
5n − 8 n + 1
γ(22 ,1n−4 ),(n−2,2) = 2 (n − 4)! 10
+4
= 2 (n − 4)!
(n ≥ 4),
6
5
3
5
and Theorem 1.2 immediately yields γ(2k ,1n−2k ),(n−a,a) for all a ≤ k ≤ ⌊n/2⌋.
Theorem 1.4 (All Hook Partitions). Let n ≥ 1, a ≥ 1, and b = n − 2a ≥ 0. For every a-matching
σ ∈ Π(2a ,1b ) :
(i) Odd hooks. For λ = (b + 1, 12a−1 ) (so oddcols(λ) = b),


Eλ (σ) = 2a (a − 1)! b! (−1)cr(σ) a + # u ∈ Uσ : depthσ (u) is odd ,
and summing over σ ∈ Π(2a ,1b ) yields, for all n ≥ 2a,


n+1
γ(2a ,1b ),(b+1,12a−1 ) = a! b!
.
2a + 1
(ii) Even hooks. When b ≥ 1 and λ = (b, 12a ) (so oddcols(λ) = b),
X
Eλ (σ) = 2a a! (b − 1)! (−1)cr(σ)
(−1)depthσ (u) ,
u∈Uσ

and summing over σ ∈ Π(2a ,1b ) yields, for all n ≥ 2a + 1,


n
γ(2a ,1b ),(b,12a ) = a! (b − 1)!
.
2a + 1
(The remaining hook λ = (n) corresponds to a = 0 and is covered by Theorem 1.2, and all k ≥ a
follow from Theorem 1.2.) Moreover, for every u ∈ [n] and every 2a-subset T ⊆ [n] \ {u} with t =
(u)
|T ∩[1, u−1]|, the skew-symmetric cut matrix JT with (x, y)-entry sgn(y −x) sgn(u−x) sgn(u−y)
(u)
(for x, y ∈ T listed in increasing order) satisfies Pf(JT ) = (−1)t .


4

LLUIS ERIKSSON

Remark 1.5 (Scope). Theorem 1.2 reduces prob:second-family-eigenvalues for every λ ⊢ n
and every k ≥ a to the base eigenvalue γ(2a ,1b ),λ and establishes strict positivity γ(2k ,1n−2k ),λ >
0 ⇐⇒ k ≥ a via a sum of squares of character sums. Theorem 1.3 gives explicit finite combinatorial
formulas (via the square-root coefficient or set-partition overlap expansion) and strict matchinglevel positivity for all two-row shapes, together with elementary binomial closed forms for a = 0, 1, 2.
Theorem 1.4 gives elementary positive binomial closed forms for all hooks. We explicitly do not
claim character-free closed-form formulas for general non-hook, non-two-row partitions with a ≥ 2
(such as (3, 2, 1) at n = 6), nor elementary binomial evaluations of Theorem 1.3 for general a ≥ 3.
2. Proofs of Theorems 1.1 and 1.2
P
2.1. Proof of Theorem 1.1. For j = 0, Eλ (∅) = w∈Sn χλ (w) = n! ⟨χλ , 1⟩, which equals n! if
λ = (n) (equivalently oddcols(λ) = n) and 0 otherwise.
Now assume j ≥ 1. For each r ∈ [j], let sr = (2r − 1, 2r) ∈ Sn swap the r-th pair of σ0 , and let

Nσ0 := StabSn (σ0 ) = w ∈ Sn : w({2p − 1, 2p}) ∈ σ0 for all p ∈ [j] ∼
= (C2 ≀ Sj ) × Sn−2j ,
so |Nσ0 | = 2j j!(n − 2j)!. For each w ∈ Sn , form a directed graph G(w) on [j] with an edge
p → q whenever {w(2p − 1), w(2p)} = {2q − 1, 2q}. Every vertex has out-degree at most 1 and (by
injectivity of w) in-degree at most 1. Thus w ∈ Nσ0 if and only if every vertex has out-degree 1,
equivalently every vertex has in-degree 1.
For w ∈ Sn \ Nσ0 , let r(w) ∈ [j] be the minimum vertex of in-degree 0 in G(w), and define
Φ(w) := sr(w) w sr(w) . Put r = r(w).
(1) Invariance of G(w) and r(w). Right-multiplication by sr preserves every unordered input
block {2p − 1, 2p} (p ∈ [j]), and left-multiplication by sr preserves membership in every
unordered target block {2q − 1, 2q} ∈ σ0 . Thus G(Φ(w)) = G(w) and r(Φ(w)) = r(w).
(2) Fixed-point-free involution. Since r(Φ(w)) = r(w) and s2r = id, Φ(Φ(w)) = w. If Φ(w) = w,
then w commutes with sr , forcing w({2r − 1, 2r}) = {2r − 1, 2r} and contradicting that r
has in-degree 0 in G(w).
λ
λ
(3) Character preservation. Since Φ(w) = sr ws−1
r is conjugate to w, χ (Φ(w)) = χ (w).
(4) Sign reversal. Because r has in-degree 0, {w(2p − 1), w(2p)} =
̸ {2r − 1, 2r} for every p ∈ [j].
Since sr swaps two adjacent integers, it preserves the strict order of any two distinct integers
x, y with {x, y} =
̸ {2r − 1, 2r}, so sgn(sr (y) − sr (x)) = sgn(y − x). Hence for all p ̸= r the
p-th sign factor is unchanged, whereas for p = r right-multiplication by sr swaps the two
inputs and gives


sgn Φ(w)(2r) − Φ(w)(2r − 1) = sgn sr (w(2r − 1)) − sr (w(2r)) = − sgn w(2r) − w(2r − 1) .
Therefore all terms with w ∈
/ Nσ0 cancel in pairs, leaving
Eλ (σ0 ) =

X

λ

χ (w) εj (w),

εj (w) :=

j
Y


sgn w(2r) − w(2r − 1) .

r=1

w∈Nσ0

For u, v ∈ Nσ0 , write v({2r − 1, 2r}) = {2π(r) − 1, 2π(r)}; the sign of uv on pair r is the product
of the sign of v on pair r and the sign of u on pair π(r), so multiplying over r ∈ [j] yields
εj (uv) = εj (u)εj (v). Thus εj is a linear character of Nσ0 equal to −1 on each C2 generator sr and
+1 on the block-permutation subgroup Sj and on Sn−2j .
By character orthogonality and Frobenius reciprocity,
n
Eλ (σ0 ) = |Nσ0 | χλ Nσ , εj Nσ = |Nσ0 | χλ , IndS
Nσ εj Sn .
0

0

0


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

5

2
Because ch(IndS
C2 (sgn)) = e2 , the plethysm rule for wreath-product induction [1, Chap. I, §8, Ex. 1]
and the identity cited in [2, Proposition 5.1] ([3, Exercise 7.28(b)], [1, Chap. I, §5, Ex. 7]) give
X

n
sµ .
ε
=
h
[e
]
h
=
ch IndS
j
j
2
n−2j
Nσ
0

µ⊢n
oddcols(µ)=n−2j
n
Hence ⟨χλ , IndS
Nσ εj ⟩Sn = 1oddcols(λ)=n−2j , completing the proof.

□

0

2.2. Proof of Theorem 1.2. Substituting 1w(i)<w(j) = 21 (1 + sgn(w(j) − w(i))) into (1) and
expanding over all subsets σ ⊆ τ of a k-matching τ ∈ Π(2k ,1n−2k ) gives
γ(2k ,1n−2k ),λ =

=

k
X
1

X

j=0

σ∈Π(2j ,1n−2j )

|Π k−j n−2k ) |
2k (2 ,1

k
X
j=0

(n − 2j)!
4k−j (k − j)! (n − 2k)!

·

1
2j

Eλ (σ)

X

Eλ (σ),

(7)

σ∈Π(2j ,1n−2j )

(n−2j)!
since each j-matching extends to 2k−j (k−j)!(n−2k)!
matchings of type (2k , 1n−2k ).
To show that Eλ (σ) = 0 for every σ ∈ Π(2j ,1n−2j ) whenever oddcols(λ) ̸= n − 2j, set
X
Y

ασ :=
εσ (w) w ∈ RSn ,
εσ (w) :=
sgn w(j) − w(i) .
w∈Sn

{i<j}∈σ

Let Nσ = StabSn (σ). For any u ∈ Nσ , substituting w′ = wu P
gives ασ u = εσ (u−1 )ασ = εσ (u)ασ .
1
Averaging over u ∈ Nσ yields ασ = ασ eεσ , where eεσ := |Nσ | u∈Nσ εσ (u) u is an idempotent in
RSn . Choosing g ∈ Sn sending σ0 to σ while preserving the internal order of each pair gives Nσ =
gNσ0 g −1 and eεσ = geεj g −1 . For any irreducible representation ρλ affording χλ , the idempotent
ρλ (eεσ ) is conjugate to ρλ (eεj ), whose trace is
tr ρλ (eεj ) =

X
Eλ (σ0 )
1
εj (u) χλ (u) =
= 1oddcols(λ)=n−2j
|Nσ0 |
|Nσ0 |
u∈Nσ0

by Theorem 1.1. Since an idempotent over C is diagonalizable with eigenvalues in {0, 1}, trace zero
forces ρλ (eεσ ) = 0, hence ρλ (ασ ) = 0 and Eλ (σ) = tr ρλ (ασ ) = 0.
In (7), oddcols(λ) = n − 2j holds only for j = a = (n − b)/2 (with b − 2(k − a) = n − 2k). Thus
γ(2k ,1n−2k ),λ = 0 for k < a, and for k ≥ a only j = a survives, yielding the first equality in (3) and
the reduction formula. For λ = (n), a = 0, b = n, and γ(1n ),(n) = E(n) (∅) = n!.
Finally, to prove the sum-of-squares identity in (3), let Va have orthonormal basis {eσ : σ ∈
Π(2a ,1b ) } and define ρ(w)eσ := εσ (w) ew(σ) . For any u, w ∈ Sn and any pair {i < j} ∈ σ with
{w(i), w(j)} = {i′ < j ′ } ∈ w(σ), one has sgn(u(j ′ ) − u(i′ )) sgn(w(j) − w(i)) = sgn(uw(j)
P − uw(i)),
so εw(σ) (u)εσ (w) = εσ (uw). Thus ρ is an orthogonal representation of Sn . Set v := σ∈Π a b eσ ,
(2 ,1 )

and let
Pλ :=

dλ X λ −1
χ (w ) ρ(w)
n!
w∈Sn

be the orthogonal isotypic projector onto the χλ -isotypic subspace of Va . Since εw−1 (σ) (w) =
εσ (w−1 ) and χλ is real-valued (χλ (w−1 ) = χλ (w)), substituting u = w−1 yields
dλ X λ
dλ
dλ X λ −1
χ (w ) εw−1 (σ) (w) =
χ (u) εσ (u) =
Eλ (σ).
⟨Pλ v, eσ ⟩ =
n!
n!
n!
w∈Sn

u∈Sn


6

LLUIS ERIKSSON

Because Pλ is an orthogonal projection, ⟨v, Pλ v⟩ = ∥Pλ v∥2 =
X
d2
dλ X
Eλ (σ) = λ 2
n!
(n!)

2
σ ⟨Pλ v, eσ ⟩ , which reads

P

Eλ (σ)2 .

σ∈Π(2a ,1b )

σ∈Π(2a ,1b )

Dividing by 2a dλ /n! gives (3). Because Eλ (σ0 ) = 2a a!b! > 0 by Theorem 1.1, we conclude
γ(2a ,1b ),λ > 0, and hence γ(2k ,1n−2k ),λ > 0 ⇐⇒ k ≥ a.
□
3. Proof of Theorem 1.3 (Two-Row Partitions)
Let S be any finite totally ordered set of size m, written S = {s1 < s2 < · · · < sm }, and
let sgnS (y, x) ∈ {−1, 0, +1} denote the order-comparison sign (+1 if x < y, −1 if y < x, 0 if
x = y). For an a-matching σ = {I1 , . . . , Ia } on S (2a ≤ m) with Ir = {ir , jr } (ir < jr ), let
Lr (S) :=Q{q ∈ [m − 1] : ir ≤ sq < sq+1 ≤ jr } be the set of elementary edges of S covered by Ir . Let
T (σ) = ar=1 Ir Q
be the set of all 2a transversals A = (a1 , . . . , aa ) with ar ∈ Ir , and for A ∈ T (σ)
define ησ (A) := ar=1 (−1)1ar =jr and
a

X
Y 
X
ΨS (A) := [t1 · · · ta ]
D(S, σ) := 2−a
ησ (A) ΨS (A).
1+
tr sgnS (v, ar ) ,
r=1

v∈S\A

A∈T (σ)

In the squarefree commutative ring Ra := Q[t1 , . . . , ta ]/(t21 , . . . , t2a ), define
PS (σ; t) :=

m−1
Y

X

1+2

q=1

tr

1/2

∈ Ra ,

C(S, σ) := [t1 · · · ta ] PS (σ; t),

r:q∈Lr (S)

1/2 d d
2
d≥0 d 2 X terminates since every tr satisfies tr = 0, and the product is

where (1 + 2X)1/2 :=
empty (equal to 1) when m ≤ 1.
P

3.1. Reduction to Transversals. Let λ = (n − a, a) with 0 ≤ a ≤ ⌊n/2⌋ and b = n − 2a. For
w ∈ Sn , let fm (w) be the number of m-subsets of [n] stabilized setwise by w (with f−1 = 0).
The permutation module on m-subsets has Frobenius characteristic hn−m hm and character fm .
By the two-row Jacobi-Trudi identity s(n−a,a) = hn−a ha − hn−a+1 ha−1 , we have χ(n−a,a) (w) =
fa (w) − fa−1 (w). Substituting into (2) on S = [n] gives
X

E(n−a,a) (σ) =

Sσ (A) −

A⊆[n], |A|=a

X

Sσ (A),

Sσ (A) :=

a
X Y


sgn w(jr ) − w(ir ) .

w∈Sn r=1
w(A)=A

A⊆[n], |A|=a−1

If some pair Ir = {ir , jr } satisfies Ir ∩ A = ∅ or Ir ⊆ A, then right-multiplication w 7→ w(ir , jr )
preserves w(A) = A and flips sgn(w(jr ) − w(ir )) while leaving all other factors fixed, so Sσ (A) = 0.
Hence every (a − 1)-subset vanishes, and among a-subsets only the transversals A ∈ T (σ) survive.
Fix A = {a1 , . . . , aa } ∈ T (σ) with complementary elements br ∈ Ir \{ar }, so sgn(w(jr )−w(ir )) =
(−1)1ar =jr sgn(w(br ) − w(ar )). Choosing w with w(A) = A chooses independently a bijection
w|A : A → A (a! choices) and a bijection w|[n]\A : [n] \ A → [n] \ A. Re-indexing the pairs by the
values w(ar ) ∈ A shows that for each fixed w|A , summing over w|[n]\A yields
b!

X

a
Y

v1 ,...,va ∈[n]\A r=1
distinct

sgn(vr − ar ) = b! [t1 · · · ta ]

Y 
v∈[n]\A

1+

a
X


tr sgn(v − ar ) = b! Ψ[n] (A),

r=1

since extracting t1 · · · ta assigns a unique distinct vr ∈ [n] \ A to each r ∈ [a]. Multiplying by a! and
ησ (A) gives Sσ (A) = a! b! ησ (A) Ψ[n] (A), and summing over A ∈ T (σ) yields
E(n−a,a) (σ) = 2a a! b! D([n], σ).

(8)


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

7

3.2. Proof of D(S, σ) = C(S, σ) ≥ 1. For an a-matching σ on S, define its total rank-length
X

ℓS (σ) :=
rankS (j) − rankS (i) ,
{i<j}∈σ

where rankS (sq ) = q. We prove D(S, σ) = C(S, σ) ≥ 1 by lexicographic induction on (|S|, ℓS (σ)).
When a = 0 (σ = ∅), both D(S, ∅) and C(S, ∅) equal 1 (covering |S| ≤ 1 as well). Assume
now that a ≥ 1. Let x be the rightmost (largest) left endpoint of any pair in σ, write its pair
as Ir = {x, y} (x < y), and let x′ be the immediate successor of x in S (which exists because
x < y ∈ S). By maximality of x, x′ is not the left endpoint of any pair in σ. Thus exactly one of
three cases holds.
Case (i): x′ = y (adjacent pair). Put S ′ = S \ {x, y} and σ ′ = σ \ {Ir }, so |S ′ | = |S| − 2 < |S|.
• For D: Fix A′ ∈ T (σ ′ ) and expand [tr ] in ΨS (A′ ∪{ar }) by choosing the element v ∈ S\(A′ ∪
{ar }) carrying tr . For any v ∈ S ′ \ A′ , consecutiveness of x, y gives sgnS (v, x) = sgnS (v, y),
so the terms ar = x (ηr = +1) and ar = y (ηr = −1) cancel. The unique surviving choice
is v = br ∈ {x, y} \ {ar }: for ar = x we obtain (+1) sgnS (y, x) = +1, and for ar = y we
obtain (−1) sgnS (x, y) = +1. Thus D(S, σ) = D(S ′ , σ ′ ).
• For C: The variable tr appears only on the single edge e = (x, y), carrying (1 + 2L + 2tr )1/2 ,
where L is the sum of ts (s ̸= r) covering e. Since t2r = 0, [tr ](1+2L+2tr )1/2 = (1+2L)−1/2 .
If x > min S and y < max S, the two neighboring edges (x− , x) and (y, y + ) also carry L,
so multiplying by (1 + 2L)−1/2 merges them into the single edge (x− , y + ) of S ′ carrying
L. If x = min S or y = max S, then L = 0, (1 + 2L)−1/2 = 1, and deleting x, y drops the
boundary edge(s) carrying 0. In all subcases, C(S, σ) = C(S ′ , σ ′ ).
By induction, D(S, σ) = C(S, σ) ≥ 1.
Case (ii): x′ is unmatched. Since x′ ̸= y and x′ is the immediate successor of x, we have
x < x′ < y. Let τ := (σ \ {Ir }) ∪ {{x′ , y}}, S ′ := S \ {x, x′ }, and σ ′ := σ \ {Ir }. Note that
ℓS (τ ) = ℓS (σ) − 1 < ℓS (σ) (with |S| unchanged) and |S ′ | = |S| − 2 < |S|. We show
D(S, σ) = D(S, τ ) + D(S ′ , σ ′ )

and
C(S, σ) = C(S, τ ) + C(S ′ , σ ′ ).
P
• For D: Fix A′ ∈ T (σ ′ ) and write H := s̸=r ts sgnS (x, as ). By consecutiveness of x, x′ ,
we have sgnS (v, x) = sgnS (v, x′ ) for all v ∈ S ′ , and sgnS (x′ , x) = +1, sgnS (x, x′ ) = −1. In
2a (D(S, σ) − D(S, τ )):
– The transversals selecting ar = y (ηr = −1 in both σ and τ ) yield the same subset
A = A′ ∪ {y}, so both x and x′ lie in S \ A in both matchings, producing identical
comparison polynomials and orientation weights; thus they cancel.
– The transversal A′ ∪{x} (in σ only, ηr = +1, with x′ ∈ S \(A′ ∪{x}) carrying 1+H +tr )
minus A′ ∪ {x′ } (in τ only, ηr = +1, with x ∈ S \ (A′ ∪ {x′ }) carrying 1 + H − tr ) leaves
all factors over v ∈ S ′ \ A′ identical and contributes +2tr multiplied by that common
product, whose [t1 · · · ta ]-coefficient is 2 ΨS ′ (A′ ).
Summing over A′ ∈ T (σ ′ ) and dividing by 2a gives D(S, σ) − D(S, τ ) = D(S ′ , σ ′ ).
• For C: The products PS (σ; t) and PS (τ ; t) agree on every elementary edge except e = (x, x′ ),
where σ carries (1 + 2L + 2tr )1/2 and τ carries (1 + 2L)1/2 (with L the sum of ts for s ̸= r
covering e). In Ra ,
(1 + 2L + 2tr )1/2 − (1 + 2L)1/2 = tr (1 + 2L)−1/2 .
Because tr F (tr ) = tr F (0) in Ra , multiplying by the remaining edge factors sets tr = 0
everywhere else. Since x′ is unmatched, the neighboring edges (x− , x) (if x > min S) and
(x′ , x′+ ) also carry background sum L (note x′+ ≤ y exists). Multiplying by (1 + 2L)−1/2
merges them into the single edge (x− , x′+ ) of S ′ carrying L when x > min S, and drops


8

LLUIS ERIKSSON

(x′ , x′+ ) (with L = 0) when x = min S. Extracting [t1 · · · ta ] yields C(S, σ) − C(S, τ ) =
C(S ′ , σ ′ ).
By induction, D(S, σ) = D(S, τ ) + D(S ′ , σ ′ ) = C(S, τ ) + C(S ′ , σ ′ ) = C(S, σ) ≥ 2 > 1.
Case (iii): x′ is the right endpoint of another pair. Since x′ is the right endpoint of some pair
Iq = {p, x′ } ∈ σ (q ̸= r) and x is the rightmost left endpoint in σ, we must have p < x < x′ < y.
Define σ ′′ := σ \ {Iq , Ir }, S ′ := S \ {x, x′ },


σ̃ := σ ′′ ∪ {p, x}, {x′ , y} ,
σm := σ ′′ ∪ {p, y} .
Observe that ℓS (σ̃) = ℓS (σ) − 2 < ℓS (σ) (with |S| unchanged) and |S ′ | = |S| − 2 < |S|. We prove
D(S, σ) = D(S, σ̃) + D(S ′ , σm )

and

C(S, σ) = C(S, σ̃) + C(S ′ , σm ).

• For D: Assign t1 to {p, x′ } (in σ) and {p,
P x} (in σ̃), and assign t2 to {x, y} (in σ) and
{x′ , y} (in σ̃). Fix A′′ ∈ T (σ ′′ ), set H := s∈{q,r}
ts sgnS (x, as ), and note sgnS (x, p) = +1,
/
′
′
sgnS (x, y) = −1, sgnS (x , x) = +1, sgnS (x, x ) = −1, and sgnS (v, x) = sgnS (v, x′ ) for all
v ∈ S ′ . Comparing the four candidate subsets A′′ ∪ {a1 , a2 } in 2a (D(S, σ) − D(S, σ̃)):
– A = A′′ ∪ {p, y}: η1 η2 = (+1)(−1) = −1 in both σ and σ̃, and ΨS (A) is identical in
both; they cancel.
– A = A′′ ∪ {x, x′ }: η1 η2 = (−1)(+1) = −1 in both σ and σ̃, and ΨS (A) is identical in
both; they cancel.
– The p-terms: A′′ ∪ {p, x} (in σ only, η1 η2 = +1, t1 at p, t2 at x, element x′ ∈ S \ A
carrying 1 + H + t1 + t2 ) minus A′′ ∪ {p, x′ } (in σ̃ only, η1 η2 = +1, t1 at p, t2 at
x′ , element x ∈ S \ A carrying 1 + H + t1 − t2 ). All factors for v ∈ S ′ \ (A′′ ∪
{p}) agree. Subtracting produces +2t2 times that common product, whose [t1 t2 t′′ ]coefficient equals +2 ΨS ′ (A′′ ∪ {p}) (with t′′ denoting the remaining a − 2 variables).
– The y-terms: A′′ ∪ {x′ , y} (in σ only, η1 η2 = +1, t1 at x′ , t2 at y, element x ∈ S \ A
carrying 1 + H − t1 − t2 ) minus A′′ ∪ {x, y} (in σ̃ only, η1 η2 = +1, t1 at x, t2 at
y, element x′ ∈ S \ A carrying 1 + H + t1 − t2 ). All factors for v ∈ S ′ \ (A′′ ∪
{y}) agree. Subtracting produces −2t1 times that common product, whose [t1 t2 t′′ ]coefficient equals −2 ΨS ′ (A′′ ∪ {y}).
Since the merged pair {p, y} in σm has p < y (η(p) = +1, η(y) = −1), summing over
A′′ ∈ T (σ ′′ ) and dividing by 2a yields D(S, σ) − D(S, σ̃) = D(S ′ , σm ).
• For C: Assign t1 , t2 as above, and let x− and x′+ be the immediate predecessor of x and
immediate successor of x′ in S (both exist since p ≤ x− < x < x′ < x′+ ≤ y). Let L be the
sum of ts (s ∈
/ {q, r}) covering the consecutive edge (x, x′ ); then (x− , x) and (x′ , x′+ ) carry
the same background sum L from σ ′′ . Partition all remaining elementary edges of S into
three disjoint products:
– fA (t): elementary edges (sm , sm+1 ) with p ≤ sm < sm+1 ≤ x− (where t1 is active,
empty product = 1 if x− = p);
– fB (t): elementary edges (sm , sm+1 ) with x′+ ≤ sm < sm+1 ≤ y (where t2 is active,
empty product = 1 if x′+ = y);
– fout : elementary edges with sm+1 ≤ p or y ≤ sm (neither t1 nor t2 active).
Setting s0 := (1 + 2L)1/2 , the difference of the three local edge factors (x− , x), (x, x′ ),
(x′ , x′+ ) in PS (σ; t) − PS (σ̃; t) is, in Ra ,


(1 + 2L + 2t1 )1/2 (1 + 2L + 2t2 )1/2 (1 + 2L + 2t1 + 2t2 )1/2 − (1 + 2L)1/2

t2  t1 + t2 t1 t2 
t1 t2
t1 
s0 +
− 3 = (t1 + t2 ) s0 +
.
= s0 +
s0
s0
s0
s0
s0


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

9

Writing the squarefree decompositions fA (t) = A0 + A1 t and fB (t) = B0 + B1 t (with
coefficients in Ra−2 ), we obtain


A0 B 0
[t1 t2 ] fA (t1 ) fB (t2 ) (t1 + t2 ) s0 + t1 t2 /s0 = (A0 B1 + A1 B0 ) s0 +
s0


= [tnew ] fA (tnew ) fB (tnew ) (1 + 2L + 2tnew )1/2 .
Since (1 + 2L + 2tnew )1/2 is the factor of the single merged edge (x− , x′+ ) in S ′ , multiplying
by fout and extracting [t′′ ] yields C(S, σ) − C(S, σ̃) = C(S ′ , σm ).
By induction, D(S, σ) = D(S, σ̃) + D(S ′ , σm ) = C(S, σ̃) + C(S ′ , σm ) = C(S, σ) ≥ 2 > 1.
Combining with (8) proves (4) and (6).
3.3. Overlap Expansion and Closed Forms for a = 1, 2. Taking the logarithm of P[n] (σ; t) in
m−1 m
P
Ra via ln(1 + 2X) = m≥1 (−1) m 2 X m gives
n−1

ln P[n] (σ; t) =

a

1 X X (−1)m−1 2m  X m
tr
=
2
m
e=1 m=1

r:e∈Lr

X

\

(−2)|B|−1 (|B| − 1)!

r∈B

∅̸=B⊆[a]

Lr

Y

tr ,

r∈B

since t2r = 0 leaves only m! times the sum over m-subsets B ⊆ [a] with e ∈ r∈B Lr . Exponentiating
in Ra and extracting [t1 · · · ta ] produces a sum over all set partitions τ ⊢ [a], proving (5).
T

• Case a = 1. For σ = {{i, j}} with d = |L1 | = j − i ∈ {1, . . . , n − 1}, (5) gives C([n], σ) = d.
Since there are n − d pairs with j − i = d,


n−1
X
n+1
γ(2,1n−2 ),(n−1,1) = (n − 2)!
d(n − d) = (n − 2)!
.
3
d=1

• Case a = 2.
P For σ = {I1 , I2 } ∈ Π(22 ,1n−4
P) (n ≥ 4), (5) gives C([n], σ) = |L1 | |L2 |−2 |L1 ∩L2 |.
Set S1 := {I1 ,I2 } |L1 | |L2 | and S2 := {I1 ,I2 } |L1 ∩ L2 | over all unordered 2-matchings of
[n].
For S2 , fixing an elementary edge e ∈ [n − 1], choosing two disjoint pairs both covering
e selects two left endpoints from {1, . . . , e}, two right endpoints from {e + 1, . . . , n}, and
pairs them in 2! ways; hence


n−1
X en − e
n+1
S2 = 2
=2
,
2
2
5
e=1


n+1
x4
= [xn ] (1−x)
6 =
5 .


P
P
For S1 , put hn (u) := v∈[n] |v − u| = u2 + n+1−u
. Since 1≤i<j≤n (j − i) =
2
inclusion-exclusion on the two endpoints of I1 = {i, j} (i < j) gives


X

n+1
|L2 | =
− hn (i) + hn (j) + (j − i).
3
since

Pn−1 e n−e
e=1

2

2

n+1
3 ,


I2 ∩{i,j}=∅

Multiplying by j − i and summing over 1 ≤ i < j ≤ n yields (since
P
hn (j)) = nu=1 hn (u)2 ):


n
X
n+1 2 X
2S1 =
−
hn (u)2 +
(j − i)2 .
3
u=1

1≤i<j≤n

P

i<j (j − i)(hn (i) +


10

LLUIS ERIKSSON

2
2 2
2
2 −8)
P
P
Using 1≤i<j≤n (j−i)2 = n (n12−1) and nu=1 hn (u)2 = n(n −1)(7n
(obtained from u2 =
60


P
= n+2
6 u4 + 6 u3 + u2 and nu=1 u2 n+1−u
5 ), combining over denominator 180 gives
2
 n + 2 n + 1
n(n2 − 1)(5n3 − 21n2 + 10n + 24)
(n + 1)n(n − 1)(n − 2)(n − 3)(5n + 4)
2S1 =
=
=2 8
+2
.
180
180
6
6
Hence for all n ≥ 4,


n+2
n+1
n+1
n+1
n+1
5n − 8 n + 1
,
S1 − 2S2 = 8
+2
−4
= 10
+4
=
3
5
6
6
5
6
5


by Pascal’s identity n+2
= n+1
+ n+1
and 6 n+1
= (n − 4) n+1
6
6
5
6
5 . Multiplying by
2! (n − 4)! completes the proof of Theorem 1.3.
□
4. Proof of Theorem 1.4 (All Hook Partitions)
Let n ≥ 1, a ≥ 1, b = n − 2a ≥ 0, and let λ = (n − r, 1r ) be a hook partition with 0 ≤ r ≤ n − 1.
Put r′ := n − 1 − r.
P′
′
4.1. Hook Character Expansion and Basic Lemmas. By Pieri’s rule, rm=0 (−1)r −m hm en−m =
n
s(r′ +1,1n−1−r′ ) = s(n−r,1r ) . Because IndS
Sm ×Sn−m (1 ⊠ sgn) has Frobenius characteristic hm en−m and
P
character w 7→ A⊆[n], |A|=m, w(A)=A sgn(w|[n]\A ), we obtain
′

(n−r,1r )

χ

(w) =

r
X

′

X

(−1)r −m

m=0

sgn(w|[n]\A ).

A⊆[n], |A|=m
w(A)=A

Substituting into (2) yields
′

E(n−r,1r ) (σ) =

r
X

′

(−1)r −m

m=0

X

Tσ (A),

Tσ (A) :=

X
w∈Sn
w(A)=A

A⊆[n]
|A|=m

sgn(w|[n]\A )

a
Y


sgn w(js ) − w(is ) .

s=1

(9)
If |Uσ \ A| ≥ 2, choose distinct u1 , u2 ∈ Uσ \ A; right-multiplication w 7→ w(u1 , u2 ) preserves
w(A) = A, leaves all pair signs unchanged, and reverses sgn(w|[n]\A ). Hence Tσ (A) = 0 whenever
|A ∩ Uσ | ≤ b − 2.
For any bijection w : D → C between two finite totally ordered sets of the same cardinality, let
sgnord (w) denote the sign of the induced permutation obtained by identifying both D and C with
[|D|] via their unique order-preserving bijections.
Lemma 4.1. Let a ≥ 0, let σ be an a-matching on a finite totally ordered 2a-set B, let u ∈
/ B lie
in a totally ordered (2a + 1)-set D = B ∪ {u}, and let C be any totally ordered (2a + 1)-set. Then
X
Y

sgnord (w)
sgnB w(j), w(i) = 2a a! (−1)cr(σ)
∼

{i<j}∈σ

w:B −
→B

and
X
∼

w:D−
→C

sgnord (w)

Y


sgnC w(j), w(i) = 2a a! (−1)cr(σ)+depthσ (u) .

{i<j}∈σ

Proof. For a = 0, both sides equal 1 by the empty-product convention. For a ≥ 1, write the pairs
of σ as (i1 , j1 ), . . . , (ia , ja ) with i1 < · · · < ia and is < js . In the flat sequence (i1 , j1 , . . . , ia , ja ),
for any s < t, the only possible inversions between pair s and pair t are (js , it ) and (js , jt ): 0
inversions if is < js < it < jt (disjoint), 1 inversion (js , it ) if is < it < js < jt (crossing), and
2 inversions (js , it ), (js , jt ) if is < it < jt < js (nesting). Hence the inversion count is congruent


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

11

to cr(σ) (mod 2), so reordering B from sorted order to (i1 , j1 , . . . , ia , ja ) multiplies by (−1)cr(σ) .
Appending u at the end adds 2a − ku′ inversions, where ku′ := #{x ∈ B : x < u}. Each pair left
of u contributes 2 to ku′ , each pair strictly containing u contributes 1, and each pair right of u
contributes 0; thus 2a − ku′ ≡ ku′ ≡ depthσ (u) (mod 2).
Identifying C order-preservingly with [2a + 1] (and B with [2a]) reduces the two sums to
(−1)cr(σ) E(12a ) (σ0 ) and (−1)cr(σ)+depthσ (u) E(12a+1 ) (σ0 ). Since oddcols((12a )) = 0 and oddcols((12a+1 )) =
1, Theorem 1.1 evaluates both to 2a a!.
□
4.2. Proof of (ii): Even Hooks λ = (b, 12a ). Here b ≥ 1 and r′ = b − 1. In (9), |A| ≤ b − 1,
so the vanishing criterion leaves only m = b − 1 and A = Uσ \ {u} (u ∈ Uσ ). For each such A,
[n]\A = B ∪{u} (where B = supp(σ)) and w|A runs over all (b−1)! bijections of A. By Lemma 4.1,
Tσ (Uσ \ {u}) = (b − 1)! 2a a! (−1)cr(σ)+depthσ (u) . Summing over u ∈ Uσ proves the matching-level
formula for E(b,12a ) (σ).
4.3. Proof of (i): Odd Hooks λ = (b + 1, 12a−1 ). Here r′ = b and B = supp(σ). When b = 0
(λ = (12a )), (9) contains only m = 0 and A = ∅, so Lemma 4.1 immediately gives E(12a ) (σ) =
2a a! (−1)cr(σ) , matching the stated formula since Uσ = ∅.
Assume now that b ≥ 1. Only subsets A with |A ∩ Uσ | ≥ b − 1 survive in (9), giving three disjoint
families:
(1) m = b, A = Uσ : by Lemma 4.1, Tσ (Uσ ) = b! 2a a! (−1)cr(σ) .
(2) m = b − 1, A = Uσ \ {u} (u ∈ Uσ ): entered with sign (−1)b−(b−1) = −1, these contribute
P
−(b − 1)! 2a a! (−1)cr(σ) u∈Uσ (−1)depthσ (u) .
(3) m = b, A = (Uσ \ {u}) ∪ {xs } for u ∈ Uσ , s ∈ [a], and endpoint xs ∈ Is (with partner
ys ∈ Is \ {xs }).
Fix u ∈ Uσ , s ∈ [a], and xs ∈ Is . Set Bu := (B \ {xs }) ∪ {u} = [n] \ A, σ ′ := σ \ {Is },
and D := Bu \ {ys } = supp(σ ′ ) ∪ {u}. Conditioning on p = w(xs ) ∈ A, the restriction
w|A\{xs } :
P
A\{xs } → A\{p} contributes (b−1)! independently of p. Hence Tσ (A) = (b−1)! p∈A G(σ, u, xs , p),
where
X
 Y

G(σ, u, xs , p) :=
sgn(w) εxs sgn w(ys ) − p
sgn w(j) − w(i) ,
{i<j}∈σ ′

w∈SBu

with εxs = +1 if xs = is and εxs = −1 if xs = js .
For w ∈ SBu with w(ys ) = z ∈ Bu , we have sgn(w) = (−1)posBu (ys )+posBu (z) sgnord (w|D ),
where posBu (·) ∈ {0, . . . , 2a − 1} is 0-indexed rank in Bu . Applying Lemma 4.1 to σ ′ on D and
′
Cz := Bu \ {z} (with the value 2a−1 (a − 1)!(−1)cr(σ )+depthσ′ (u) independent of z, valid for a = 1 as
well) gives
X
′
G(σ, u, xs , p) = 2a−1 (a − 1)! (−1)cr(σ )+depthσ′ (u)+posBu (ys ) εxs
(−1)posBu (z) sgn(z − p).
z∈Bu

Set cp := #{z ∈ Bu : z < p}. Since |Bu | = 2a is even,

posBu (z)
= 0, so
z∈Bu (−1)

P

cp −1

X
z∈Bu

posBu (z)

(−1)

sgn(z − p) = −2

X

(−1)q = −2 1cp odd .

q=0

Let rB (x) := #{y ∈ B : y < x} and du := depthσ (u). Modulo 2:
• cr(σ) − cr(σ ′ ) ≡ #{y ∈ B \ {is , js } : is < y < js } = rB (js ) − rB (is ) − 1 ≡ rB (is ) + rB (js ) + 1
(since every pair wholly inside (is , js ) contributes 2 ≡ 0 and every crossing pair contributes
1);
• depthσ′ (u) = du − 1is <u<js ≡ du + 1is <u + 1js <u ;
• posBu (ys ) = rB (ys ) − 1xs <ys + 1u<ys ≡ rB (ys ) + 1xs =is + 1 + 1ys <u .


12

LLUIS ERIKSSON

Adding these three congruences with 1xs =js + 1 yields (in both cases xs = is and xs = js , using
1xs =is + 1xs =js = 1)
cr(σ ′ ) + depthσ′ (u) + posBu (ys ) + 1xs =js + 1 ≡ cr(σ) + du + rB (xs ) + 1xs <u

(mod 2),

and therefore
G(σ, u, xs , p) = 2a (a − 1)! (−1)cr(σ)+du (−1)rB (xs )+1xs <u 1cp odd .
We sum (−1)rB (x)+1x<u 1cp odd over all x ∈ B and p ∈ (Uσ \ {u}) ∪ {x}, splitting into p = x and
p ∈ Uσ \ {u}.
• Terms p = x: Here cx = rB (x) + 1u<x ≡ rB (x) + 1 + 1x<u (mod 2), so (−1)rB (x)+1x<u =
−(−1)cx = +1 whenever cx is odd. Putting ku := #{x ∈ B : x < u} ≡ du (mod 2),
X

s1 (u) :=
(−1)rB (x)+1x<u 1cx odd = # r ∈ {0, . . . , 2a − 1} : r + 1ku ≤r is odd .
x∈B

When ku is even, {0, . . . , ku − 1} contains ku /2 odd integers and {ku + 1, . . . , 2a} contains
a − ku /2 odd integers, totaling a; when ku is odd, {0, . . . , ku − 1} contains (ku − 1)/2 odd
integers and {ku + 1, . . . , 2a} contains a − (ku + 1)/2 odd integers, totaling a − 1. Hence
(−1)du s1 (u) = a(−1)du + 1du odd .
• Terms p ∈ Uσ \{u}: Put kp := #{x ∈ B : x < p} ≡ dp (mod 2). From cp = kp −1x<p +1u<p
P2a−1
we have 1cp odd = 21 (1 − (−1)kp +1u<p (−1)1x<p ). Because r=0
(−1)r = 0,
X

rB (x)+1x<u

(−1)

= −2

x∈B

kX
u −1

(−1)r = −2 1ku odd ,

r=0
max(ku ,kp )−1

X

X

(−1)rB (x)+1x<u +1x<p = −2

x∈B

(−1)r = −2 1ku ̸≡kp (−1)min(ku ,kp ) .

r=min(ku ,kp )

When ku ̸≡ kp (mod 2), both u < p (where min(ku , kp ) = ku and 1u<p = 1) and p < u
(where min(ku , kp ) = kp and 1u<p = 0) give (−1)kp +1u<p +min(ku ,kp ) = +1. Thus
X
s2 (u, p) :=
(−1)rB (x)+1x<u 1cp odd = −1ku odd + 1ku ̸≡kp = (−1)ku 1kp odd = (−1)du 1dp odd ,
x∈B

and hence (−1)du s2 (u, p) = 1dp odd .

P
Combining families 1, 2, and 3 and summing over u ∈ Uσ (|Uσ | = b), the terms ±a u∈Uσ (−1)du
cancel identically:


X

E(b+1,12a−1 ) (σ) = 2a (a−1)! (b−1)! (−1)cr(σ) ab+b
1dp odd = 2a (a−1)! b! (−1)cr(σ) a+# u ∈ Uσ : depthσ (u) is
p∈Uσ

4.4. Pfaffian Evaluation and Closed-Form Sums. Let J2a be the 2a × 2a skew-symmetric
matrix with (p, q)-entry sgn(q − p). By induction on a, Pf(J0 ) = 1, and for a ≥ 1 expanding along
P
j−2 Pf(J
the first row yields Pf(J2a ) = 2a
2a−2 ) = Pf(J2a−2 ) = 1 (since an alternating sum of
j=2 (−1)
odd length 2a − 1 equals +1). For any u ∈ [n] and 2a-subset T ⊆ [n] \ {u} with t = |T ∩ [1, u − 1]|,
(u)
we have JT = DJ2a D where D = diag(+1t , −12a−t ), so
(u) 
Pf JT = det(D) Pf(J2a ) = (−1)2a−t = (−1)t .
Because the inversion count of the flat pair sequence of σ is congruent to cr(σ) (mod 2) (proof
of Lemma 4.1), (−1)cr(σ) is the Pfaffian matching sign of σ. Furthermore, for any pair {i < j} ∈ σ,


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

13

sgn(u − i) sgn(u − j) = (−1)1i<u<j . Hence for every 2a-subset T ⊆ [n] and every u ∈ [n] \ T with
t = |T ∩ [1, u − 1]|,
X
X
(u) 
(−1)cr(σ)+depthσ (u) = Pf JT = (−1)t .
(−1)cr(σ) = Pf(J2a ) = 1,
supp(σ)=T

supp(σ)=T

Grouping (u, T ) by t = |T ∩ [1, u − 1]| ∈ {0, . . . , 2a} and applying Chu-Vandermonde gives
Pn
u−1 n−u
n
u=1
t
2a−t = 2a+1 . Therefore, by (3):
• Even hooks (b ≥ 1):
γ(2a ,1b ),(b,12a ) = a! (b − 1)!

2a
X

t

(−1)

t=0


n
2a + 1


n
= a! (b − 1)!
.
2a + 1

• Odd hooks (b ≥ 0): Writing 1depthσ (u) odd = 21 (1 − (−1)depthσ (u) ) gives
X

cr(σ)

(−1)


n 
X X

u−1
n−u
n
=a
.
# u ∈ Uσ : depthσ (u) odd =
t
2a − t
2a + 1
0≤t≤2a u=1
t odd

σ∈Π(2a ,1b )

P

cr(σ) =
σ (−1)

n
2a


times a yields


 n
n
n+1
γ(2a ,1b ),(b+1,12a−1 ) = (a − 1)! b! a
+a
= a! b!
.
2a
2a + 1
2a + 1

Adding

This completes the proof of Theorem 1.4.

□

5. Comparison with Published Tables for n = 8
Table 1 compares our formulas against the published eigenvalues of ν(2k ,18−2k ) (0 ≤ k ≤ 4) in [2,
Section 5.2]. Entries beyond the operator domain k ≤ 4 are marked N/A. All 110 partition-operator
pairs at n = 8 (including the valid columns omitted from Table 1: (8) at k = 3, 4: 2116800, 264600;
(7, 1) at k = 4: 113400; and (6, 12 ) at k = 4: 12600) agree with Theorem 1.2 and are verified in
Table 2.
Table 1. Base eigenvalues γ(2a ,1b ),λ and k-reduced eigenvalues for selected partitions of n = 8 (0 ≤ k ≤ 4), matching [2, Section 5.2]. Entries with k > 4 are marked
N/A.
λ

(a, b) k = a k = a + 1 k = a + 2 Closed Form

(8)
(7, 1)
(6, 12 )
(6, 2)
(5, 13 )
(4, 14 )
(3, 15 )
(2, 16 )
(18 )

(0, 8) 40320
(1, 6) 60480
(1, 6) 6720
(2, 4) 64512
(2, 4) 6048
(2, 4)
672
(3, 2)
432
(3, 2)
48
(4, 0)
24

564480
453600
50400
193536
18144
2016
216
24
N/A

2116800
680400
75600
48384
4536
504
N/A
N/A
N/A

Theorem

8!
Thm. 1.2
1! 6! 93 Thm. 1.4(i)
1! 5! 83 Thm. 1.4(ii)
9
Thm. 1.3
2 · 4! · 32
3 5
9
2! 4! 5 Thm. 1.4(i)
2! 3! 85 Thm. 1.4(ii)
3! 2! 97 Thm. 1.4(i)
3! 1! 87 Thm. 1.4(ii)
4! 0! 99
Thm. 1.4(i)


14

LLUIS ERIKSSON

Appendix A. Verification, Computational Scope, and Lean 4.36.0 Audit
We separate strictly what is proved analytically, what is checked finitely by exact scripts, what
is cross-checked numerically, and what is checked by the Lean 4.36.0 kernel:
(1) Analytical proofs (Sections 2, 3, and 4). Theorems 1.1, 1.2, 1.3, and 1.4 (including the sum-of-squares positivity in (3) and the strict matching-level bound in (6)) are
proved analytically for all parameters in their statements, without reliance on computer
computation.
(2) Exact integer/rational verifier (scripts/verify zero float.py). A syntactic AST
audit finds (0, 0, 0) occurrences of float literals, float() calls, and true division (/), and
every exponentiation operator in the script uses a provably nonnegative integer exponent;
all arithmetic executes in exact Python int and fractions.Fraction. Table 2 records the
finite verification domains and counts.
(3) High-precision numerical cross-check (scripts/hp check.py). At 50-digit mpmath
precision, the script compares exact integer reference values rhs against: (a) the k-reduction
factor times the integer base eigenvalue for selected rows at n ∈ {6, 7, 8}; (b) exp(log Γ(· · · ))
evaluations of the odd hook formula (2 ≤ n ≤ 30, 1 ≤ a ≤ min(⌊n/2⌋,
 6)) and the even hook
n+1
formula (same range with b = n − 2a ≥ 1); (c) 2(n − 4)! 5n−8
for a = 2, 4 ≤ n ≤ 30;
3
5

1/2 m
and (d) m 2 m! for 1 ≤ m ≤ 12. Relative error is measured as |lhs − rhs|/ max(1, |rhs|)
(all compared values are nonzero; the quantities in (d) equal (−1)m−1 (2m − 3)!!, which are
negative for even m). The observed maximum relative error is 3.60511 × 10−49 (attained at
the odd hook case n = 29, a = 1). This provides numerical cross-checking only, not proof
of exactness.
(4) Unit tests and parity checks. pytest -W error executes 9 unit tests and passes.
scripts/check tex parity.py parses the cells of Tables 1, 2, and 3 directly against script
outputs and lean/audit axioms.log, and checks formatting rules.
(5) Pure-Init Lean 4.36.0 module (lean/SymmetrizedShuffling.lean). Built with warningAsError
= true, no Mathlib, no sorry, no custom axioms, and no native decide, and rechecked independently with lake env leanchecker in fresh mode on SymmetrizedShuffling (exit
code 0). We explicitly state that this module does not formalize the full representationtheoretic proofs of Theorems 1.1 through 1.4; it formalizes only the terminal combinatorial/algebraic helper lemmas (including the binomial convolution, alternating-sum, parityshift, adjacency order-preservation, and a = 2 Pascal/rational identities) and exact finite certificates listed verbatim in Table 3 (note that the Lean Pfaffian certificates cover
t ∈ {0, . . . , a} for a ∈ {1, 2, 3}, i.e. 10 cases, whereas Table 2 covers 0 ≤ a ≤ 3, 0 ≤ t ≤ 2a,
i.e. 16 cases).
References
[1] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford University Press, 1998.
[2] V. Reiner, F. Saliola, and V. Welker, Spectra of Symmetrized Shuffling Operators, Mem. Amer. Math. Soc. 228
(2014), no. 1072, arXiv:1102.2460v2.
[3] R. P. Stanley, Enumerative Combinatorics, Vol. 2, Cambridge University Press, 1999.


EIGENVALUES OF THE SECOND SYMMETRIZED SHUFFLING FAMILY

Table
2. Exact
finite
verification
counts
scripts/verify zero float.py (AST audit: (0, 0, 0)).

15

produced

Finite verification domain

by

Count

Theorem 1.1 cases and full involutions on Sn \ Nσ0 (0 ≤ n ≤ 6)
Theorem 1.2 cases over all λ ⊢ n and 0 ≤ k ≤ ⌊n/2⌋ (0 ≤ n ≤ 6)
Published n = 8 k-reduction checks against [2, Section 5.2]
Theorem 1.3 direct matching evaluations (0 ≤ n ≤ 6; minimum value 1)
Theorem 1.3 (4)=(5) checks for (n, a) ∈ {(7, 3), (8, 3), (8, 4)} (all ≥ 1)
Theorem 1.3 explicit a = 2 closed-form checks (4 ≤ n ≤ 10)
Theorem 1.4 direct matching-level hook evaluations (2 ≤ n ≤ 6)
(u)
Pfaffian cut-matrix evaluations Pf(JT ) = (−1)t (0 ≤ a ≤ 3, 0 ≤ t ≤ 2a)
Hook binomial convolution checks (2 ≤ n ≤ 10, one per nontrivial hook shape)

92
92
110
120
630
7
207
16
45

Table 3. Verbatim list of all 69 declarations audited in lean/audit axioms.log
(Pure-Init Lean 4.36.0, fresh leanchecker exit 0).
Group

Declarations (verbatim)

Pure-Init binomial
API
Thm. 1.1 involution
lemmas
Thm. 1.3 algebraic
lemmas
Thm. 1.4
combinatorial lemmas

binom zero right, binom zero succ, binom succ succ,
binom one right, binom eq zero of lt, binom succ right eq
adjSwap involutive, adjSwap preserves lt, adjSwap sgn neg,
adjSwap pair iff
sgn diff step, caseB squarefree cancel, two row a2 pascal eq,
two row a2 rational eq, two row a1 sum eq choose
binomConv succ, binomConv eq choose, altSum odd len,
count odd le 2a, odd hook binom sum, even hook binom sum,
parity shift odd count, pfaffian cut parity
cert matchCount 6 3, cert matchCount 8 4, cert odd hook 3 1,
cert odd hook 4 1, cert odd hook 5 1, cert odd hook 5 2,
cert odd hook 6 2, cert odd hook 7 3, cert odd hook 8 3,
cert odd hook 8 4, cert even hook 3 1, cert even hook 4 1,
cert even hook 5 1, cert even hook 5 2, cert even hook 6 2,
cert even hook 7 3, cert even hook 8 3
cert two row a2 4, cert two row a2 5, cert two row a2 6,
cert two row a2 7, cert two row a2 8, cert pfaffian J2 0,
cert pfaffian J2 1, cert pfaffian J4 0, cert pfaffian J4 1,
cert pfaffian J4 2, cert pfaffian J4 3, cert pfaffian J6 0,
cert pfaffian J6 1, cert pfaffian J6 2, cert pfaffian J6 3
cert sqrt edge 4 cross, cert sqrt edge 4 nest,
cert sqrt edge 5 32, cert sqrt edge 6 cross,
cert sqrt edge 6 nest, cert sqrt edge 7 cross,
cert sqrt edge 8 cross, cert sqrt edge 8 nest, cert sqrtCoeff 0,
cert sqrtCoeff 1, cert sqrtCoeff 2, cert sqrtCoeff 3,
cert sqrtCoeff 4, cert sqrtCoeff 5

Certificates: matching
& hooks

Certificates: a = 2 &
Pfaffians

Certificates:
GF

√

1 + 2X

Total audited

31 none, 8 [propext], 10 [propext, Quot.sound], 20 [propext,
Classical.choice, Quot.sound]

Count
6
4
5
8

17

15

14

69
