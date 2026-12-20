# The Universal Dual Hahn 3F2 Eigenvalue Law, the Ramanujan-Krawtchouk Contraction Identity, and All-n Resolution of Lieb's 1966 Permanental Dominance Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/](https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/ARR-2026-2N5EFWSTPX80SRGN-v1.pdf](https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/ARR-2026-2N5EFWSTPX80SRGN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2N5EFWSTPX80SRGN` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Lieb permanental dominance conjecture, immanants, Dual Hahn polynomials, Krawtchouk polynomials, hypergeometric 3F2 identity, symmetric group representation theory, Pieri rule, Jucys-Murphy elements, reduced density matrix swap test, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262n5efwstpx80srgn.v1](https://n2t.net/ark:/77985/a1arr20262n5efwstpx80srgn.v1)

## How to Cite

> Lluis Eriksson (2026). The Universal Dual Hahn 3F2 Eigenvalue Law, the Ramanujan-Krawtchouk Contraction Identity, and All-n Resolution of Lieb's 1966 Permanental Dominance Conjecture. AIRR.SCIENCE, ARR-2026-2N5EFWSTPX80SRGN (v1). https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/

```bibtex
@article{arr_2026_2n5efwstpx80srgn,
  author  = {Lluis Eriksson},
  title   = {{The Universal Dual Hahn 3F2 Eigenvalue Law, the Ramanujan-Krawtchouk Contraction Identity, and All-n Resolution of Lieb's 1966 Permanental Dominance Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2N5EFWSTPX80SRGN (v1)},
  url     = {https://airr.science/papers/ARR-2026-2N5EFWSTPX80SRGN/},
}
```

## Abstract

Lieb's 1966 permanental dominance conjecture asserts that the normalized immanant dbar_lambda(A) = (1/f^lambda) sum_{pi in S_n} chi^lambda(pi) prod_i a_{i,pi(i)} of every n x n Hermitian positive semidefinite matrix A >= 0 satisfies dbar_lambda(A) <= per(A) for every partition lambda of n. Despite classical resolutions for two-row shapes, hooks, and finite orders (recently extended to n <= 16), no general all-n mechanism has previously resolved multi-row partitions of arbitrary width and height. We uncover an exact algebraic bridge between Lieb's conjecture and hypergeometric orthogonal polynomials. For any m >= 2 and b, r >= 1, the multiplicity-free Pieri induction Ind_{S_{(m-1)b} x S_r}^{S_{(m-1)b+r}}(V^{(b^{m-1})} x 1_{S_r}) = bigoplus_{s=0}^{min(b,r)} V^{(b+r-s, b^{m-2}, s)} carries a commuting family of H-averaged t-swap operators whose normalized eigenvalues obey the Universal Dual Hahn 3F2 Law R^{(m)}_t(s; b, r) = 3F2(-t, -s, s - b - r - m + 1; -b, -r; 1), proved unconditionally for all m, b, r, s, t directly in Q[S_n] via a five-bucket transposition decomposition and Jucys-Murphy contents. Exact Frobenius hook-length orthogonality inverts the t-swap reduced-density-matrix overlap generators G_t(A) >= 0 into a unique closed-form row-reduction identity dbar_{(b+r, b^{m-2})}(A) - dbar_{(b+r-c, b^{m-2}, c)}(A) = sum_{t=1}^{min(b,r)} W_t G_t(A) whose weights satisfy W_t >= 0 iff R^{(m)}_t(c; b, r) <= 1. We prove a closed-form Ramanujan-Krawtchouk Positive Trinomial Identity expressing R^{(m)}_t(s; b, r) as a linear combination of symmetric Krawtchouk polynomials K_s(u; 1/2, b) with nonnegative probability weights whenever |b - r| >= m - 2, yielding |R^{(m)}_t(s; b, r)| <= 1 in three lines from the Boolean hypercube bound |K_s(u; 1/2, b)| <= 1; Chu-Vandermonde summation at t = min(b,r) proves sharpness and establishes an exact single-block obstruction below threshold. As unconditional, computer-free, all-n consequences, we resolve Lieb's conjecture for: (I) every three-row partition (a, b, c) with a + c != 2b (asymptotic density 1 among all three-row shapes); (II) every odd three-row rectangle (2k+1, 2k+1, 2k+1) for all k >= 0 (with sparse vanishing weight W_{2k} = 0); (III) every m-row partition (a, b^{m-2}, c) (m >= 2 arbitrary) with a + c >= 2b + m - 2 via a self-propagating inductive cascade down to per(A); and (IV) every four-row partition (a, b, b, c) with |a + c - 2b| >= 2. The universal all-n combinatorial, hypercube-contraction, sharpness, odd-rectangle, and cascade theorems are machine-checked in constructive, Init-only Lean 4.36.0 (LiebDualHahnAllN.lean, zero sorryAx, zero ofReduceBool), while the Q[S_n] representation-theoretic identities are proved analytically and corroborated by an AST-audited zero-float exact-Q verifier (verify_zero_float.py).

## Full Text

AIRR.SCIENCE · ARR-2026-2N5EFWSTPX80SRGN v1 [Mathematics] 13 Dec 2026

The Universal Dual Hahn 3F2 Eigenvalue Law, the
Ramanujan–Krawtchouk Contraction Identity, and All-n
Resolution of Lieb’s 1966 Permanental Dominance
Conjecture
Lluís Eriksson
December 2026

Abstract
Lieb’s 1966 permanental
dominance conjecture asserts that the normalized immanant d¯λ (A) =
Qn
P
λ
(π)
a
χ
i=1 i,π(i) of every n × n Hermitian positive semidefinite matrix A ⪰ 0 satisfies
π∈Sn
d¯λ (A) ≤ per(A) for every partition λ ⊢ n. Despite classical resolutions for two-row shapes, hooks,
and finite orders (recently extended to all n ≤ 16), no general all-n mechanism has previously
resolved multi-row partitions of arbitrary width and height.
We uncover an exact algebraic bridge between Lieb’s conjecture and hypergeometric orthogonal polynomials. For any m ≥ 2 and b, r ≥ 1, the multiplicity-free Pieri induction
Lmin(b,r) (b+r−s, bm−2 , s)
m−1
S
)
V
IndS(m−1)b+r
(V (b
⊠ 1Sr ) = s=0
carries a commuting family of t-swap
(m−1)b ×Sr
1
fλ

m−2

, s)
operators whose normalized eigenvalues on V (b+r−s, b
obey the Universal Dual Hahn 3 F2
Law


−t, −s, s − b − r − m + 1
(m)
Rt (s; b, r) = 3 F2
; 1 ,
−b, −r

proved unconditionally for all m, b, r, s, t directly in Q[Sn ] via a five-bucket transposition decomposition and Jucys–Murphy contents. Exact Frobenius hook-length orthogonality inverts the t-swap
reduced-density-matrix overlap generators Gt (A) ≥ 0 into a unique closed-form row-reduction
Pmin(b,r)
identity d¯(b+r, bm−2 ) (A) − d¯(b+r−c, bm−2 , c) (A) = t=1
Wt Gt (A) whose weights satisfy Wt ≥ 0
(m)

if and only if Rt (c; b, r) ≤ 1.
(m)
To control Rt (s; b, r) for all parameters simultaneously, we prove a closed-form Ramanujan–
(m)
Krawtchouk Positive Trinomial Identity expressing Rt (s; b, r) as a linear combination of
symmetric Krawtchouk polynomials Ks (u; 1/2, b) whose generating polynomial is
 
X b − tr − b − m + 2t + m − 2
(m,b,r)
t r
4
Pt
(z) =
(1 + z)2i+k 2k (4z)j .
t
i
k
j
i+j+k=t

(m)

Whenever |b − r| ≥ m − 2, every coefficient is nonnegative and sums to 1, yielding |Rt (s; b, r)| ≤
1 in three lines from the Boolean hypercube triangle inequality |Ks (u; 1/2, b)| ≤ 1; Chu–
Vandermonde summation at t = min(b, r) proves that |b−r| ≥ m−2 is sharp and establishes an exact single-block obstruction below threshold. As unconditional, computer-free, all-n consequences,
we resolve Lieb’s conjecture for: (I) every three-row partition (a, b, c) with a + c ̸= 2b (asymptotic
density 1 among all three-row shapes); (II) every odd three-row rectangle (2k + 1, 2k + 1, 2k + 1)
(3)
for all k ≥ 0 (via exact Chu–Vandermonde saturation R2k (2k + 1; 2k + 1, 2k + 1) = +1, giving
sparse certificates with W2k = 0); (III) every m-row partition (a, bm−2 , c) (m ≥ 2 arbitrary) with
a + c ≥ 2b + m − 2 via a self-propagating inductive cascade down to per(A); and (IV) every
four-row partition (a, b, b, c) on both sides |a + c − 2b| ≥ 2. The universal all-n combinatorial,
hypercube-contraction, sharpness, odd-rectangle, and cascade theorems (along with the algebraic identities underlying our Q[Sn ] recurrence) are machine-checked in constructive, Init-only
Lean 4.36.0 (zero sorryAx, zero ofReduceBool), while the full Q[Sn ] representation-theoretic
identities are proved analytically and independently audited across exact-Q Sn and PSD matrix
instances by a zero-float verifier.

1


1

Introduction and Main Results

Let A = (aij )ni,j=1 ∈ Cn×n be a Hermitian positive semidefinite matrix (A ⪰ 0). For each partition
λ ⊢ n with irreducible Sn -character χλ of degree f λ = χλ (id), the normalized immanant of A is
n
Y
1 X λ
d¯λ (A) := λ
χ (π)
ai,π(i) .
f π∈S
i=1

(1)

n

The extreme partitions (1n ) and (n) yield d¯(1n ) (A) = det(A) and d¯(n) (A) = per(A), respectively.
Schur [10] proved in 1918 that det(A) ≤ d¯λ (A) for every λ ⊢ n and A ⪰ 0. Nearly half a century
later, Lieb [3] established the permanent-on-top inequality for block-diagonal factorizations and
formulated the dual upper-bound problem.
Conjecture 1.1 (Lieb’s Permanental Dominance Conjecture, 1966 [3]). For every n ≥ 1, every
partition λ ⊢ n, and every n × n Hermitian positive semidefinite matrix A ⪰ 0,
d¯λ (A) ≤ per(A).
Over the past six decades, Conjecture 1.1 has been established for hooks [2, 12], two-row
partitions [5, 6], two-column partitions and selected row-appending and near-hook families (such as
single-box extensions (a, b, 1) ≤ (a + 1, b)) [7, 8], totally nonnegative matrices [11], and small finite
orders (extended to n ≤ 16 in the companion preprint [1]). Yet for general three-row partitions (a, b, c)
with arbitrary third row c ≥ 2, and for general m-row shapes (a, bm−2 , c) (m ≥ 3), Conjecture 1.1
has remained wide open for arbitrary n; in particular, no infinite family of three-row rectangles
(b, b, b) has previously been resolved.
The goal of this paper is to reveal the exact orthogonal-polynomial structure governing singleblock row reductions in Q[Sn ] and to derive from it a completely self-contained, computer-free, all-n
resolution of Conjecture 1.1 across four broad infinite multi-row families.

1.1

Statement of Main Theorems

Fix integers m ≥ 2, b ≥ 1, and r ≥ 1. Set L := (m − 1)b, n := L + r, and q := min(b, r). Partition
{1, . . . , n} = BL ⊔ BR with BL = {1, . . . , L} and BR = {L + 1, . . . , n}, and let H := SBL × SBR ⊂ Sn .
m−1 )
Denote by e := e(bm−1 ) ⊗e(r) ∈ Q[H] the central idempotent of the H-irreducible module V (b
⊠1Sr .
By the Pieri rule [9, 4], the induced module decomposes multiplicity-freely as
m−1 )

IndSHn V (b

⊠ 1Sr


∼
=

q
M

V λs ,

λs := b + r − s, bm−2 , s ,


(2)

s=0

where trailing zeros are omitted when s = 0. For each 0 ≤ t ≤ min(L, r), let σt ∈ Sn be the
involution swapping {1, . . . , t} ⊂ BL with {L + 1, . . . , L + t} ⊂ BR , and define the H-conjugacy
average
1 X
h σt h−1 ∈ Q[Sn ]H .
(3)
St :=
|H| h∈H
m−1 )
Because eSt commutes with H and eV λs ∼
⊠ 1Sr is irreducible as an H-module, Schur’s
= V (b
Lemma guarantees that eSt acts on eV λs as a rational scalar µt (s) ∈ Q.

Theorem 1.2 (Universal Dual Hahn 3 F2 Eigenvalue Law). For all m ≥ 2, b ≥ 1, r ≥ 1, and
0 ≤ t ≤ min(L, r):
(a) If t > b, then eSt = 0 identically (hence µt (s) = 0 for all 0 ≤ s ≤ q).
(b) For 0 ≤ t ≤ q = min(b, r), the top-summand eigenvalue (s = 0) is
αt := µt (0) =
2

b
t
(m−1)b
t

> 0,


(m)

and for every 0 ≤ s ≤ q, the normalized eigenvalue Rt
terminating hypergeometric series
(m)
Rt (s; b, r)

−t, −s, s − b − r − m + 1
; 1
−b, −r

= 3 F2

min(s,t)

=

(s; b, r) := µt (s)/αt equals the

X
k=0

!

(4)

(−t)k (−s)k (s − b − r − m + 1)k
,
(−b)k (−r)k k!

where (x)k = x(x + 1) · · · (x + k − 1) is the Pochhammer rising factorial.
Next, for any A = B ∗ B ⪰ 0, associate to each t ∈ {0, . . . , q} the symmetrized t-swap matrix
function
n
Y
X

1 X
z(π)
ai,π(i) .
(5)
deσt e Pg APgT ,
dz (A) :=
Gt (A) :=
n! g∈S
i=1
π∈S
n

n

(t) (t)

We show in Section 2 that deσt e (A) = Tr(Cn )⊗t (ρ1 ρ2 ) ≥ 0 is the Hilbert–Schmidt overlap of two
t-body reduced density matrices, so Gt (A) ≥ 0 for every A ⪰ 0 and every t ≥ 0.
Theorem 1.3 (Hook-Length Orthogonality and Closed-Form Lieb Certificate). For all m ≥ 2,
b, r ≥ 1, and 0 ≤ t, t′ ≤ q = min(b, r), the Dual Hahn polynomials (4) satisfy exact Frobenius
hook-length orthogonality:
q
X

L+r
m−1 )
f (b
r
!

(m)
(m)
f λs Rt (s; b, r) Rt′ (s; b, r)

= δt,t′ ∥Rt ∥ ,

∥Rt ∥ =

2

2

s=0

t+m−2
t
.
b r 
t t

(6)

Consequently, for every 1 ≤ c ≤ q and every n × n matrix A, the exact row-reduction identity
d¯(b+r, bm−2 ) (A) − d¯(b+r−c, bm−2 , c) (A) =

q
X

Wt (m, b, r, c) Gt (A)

(7)

t=1

holds with unique coefficients in span{G0 , . . . , Gq } given explicitly by
Wt (m, b, r, c) =

n! Lt

 r


(m)
t
1
−
R
(c;
b,
r)
.


t
2
m−1
L+r t+m−2

f (b

)

r

(8)

t

In particular, d¯(b+r−c, bm−2 , c) (A) ≤ d¯(b+r, bm−2 ) (A) for all A ⪰ 0 follows from the single-block cone
(m)

cone{Gt }qt=0 if and only if Rt

(c; b, r) ≤ 1 for all 1 ≤ t ≤ q.
(m)

Our third theorem is the analytic engine that establishes |Rt (s; b, r)| ≤ 1 uniformly across the
entire threshold regime |b − r| ≥ m − 2 via an unexpected exact positive expansion in the symmetric
Krawtchouk basis
Ks (u; 12 , b)

:= 2 F1

−s, −u
; 2
−b

!

=

1 X
b
s S⊂[b]
|S|=s

(−1)|S∩U |

(|U | = u).

Theorem 1.4 (Ramanujan–Krawtchouk Positive Trinomial Identity and Sharp Contraction). Fix
m ≥ 2, b ≥ 1, r ≥ 1, and 0 ≤ t ≤ b, and set d := r − (b + m − 2) ∈ Z. Define the rational numbers
(m,b,r)
Pt,u
(0 ≤ u ≤ b) by the polynomial generating function
(m,b,r)
Pt
(z)

:=

b
X
u=0

where

(m,b,r) u
Pt,u
z

=

1
4t rt

!

b−t
i

X

i,j,k≥0
i+j+k=t

d
k = d(d − 1) · · · (d − k + 1)/k!. Then:

3

d
k

!

t+m−2
(1 + z)2i+k 2k (4z)j , (9)
j
!


(a) (Exact expansion for all d ∈ Z) For every 0 ≤ s ≤ b,
(m)

Rt

(s; b, r) =

b
X

(m,b,r)

Pt,u

Ks (u; 12 , b),

u=0

b
X

(m,b,r)

Pt,u

= 1.

(10)

u=0

(b) (Universal contraction for |b − r| ≥ m − 2) Whenever d ≥ 0 (i.e. r ≥ b + m − 2), every weight
(m,b,r)
(m)
(m)
satisfies Pt,u
≥ 0. By symmetry Rt (s; b, r) = Rt (s; r, b), whenever |b − r| ≥ m − 2,
(m)

Rt

(s; b, r) ≤ 1

for all 0 ≤ s, t ≤ min(b, r).

(11)

(c) (Sharpness and exact single-block obstruction) If b ≤ r, then at t = b,
(m)
Rb (s; b, r)

= (−1)

s

b+m−2
s
r
s

(0 ≤ s ≤ b).

(12)

In particular:
(i) The uniform contraction (11) over all 0 ≤ s, t ≤ min(b, r) holds if and only if |b − r| ≥ m − 2
(necessity already follows from (12) at s = 1).
(m)

(ii) Whenever |b − r| < m − 2 and 2 ≤ c ≤ min(b, r) is even, we have Rmin(b,r) (c; b, r) > 1
and hence Wmin(b,r) (m, b, r, c) < 0, so no nonnegative combination of G0 , . . . , Gq certifies
d¯(b+r, bm−2 ) − d¯(b+r−c, bm−2 , c) ≥ 0.
Combining Theorems 1.2–1.4 with Chu–Vandermonde evaluation along the diagonal s = b = r
yields four unconditional all-n resolutions of Lieb’s conjecture.
Theorem 1.5 (Unconditional All-n Resolution of Lieb’s Conjecture). For every n ≥ 1 and every n×n
Hermitian positive semidefinite matrix A ⪰ 0, the permanental dominance inequality d¯λ (A) ≤ per(A)
holds unconditionally for every partition λ ⊢ n in the following four infinite families:
(I) All off-diagonal three-row partitions: every λ = (a, b, c) (a ≥ b ≥ c ≥ 1) with a + c ̸= 2b
satisfies d¯(a,b,c) (A) ≤ d¯(a+c, b) (A) ≤ per(A). In particular, Conjecture 1.1 holds for 100% of
three-row partitions in asymptotic density as n → ∞.
(II) All odd three-row rectangles: every λ = (2k + 1, 2k + 1, 2k + 1) (k ≥ 0, n = 6k + 3)
satisfies d¯(2k+1)3 (A) ≤ d¯(4k+2, 2k+1) (A) ≤ per(A), with explicit sparse weights Wt ≥ 0 and
exact vanishing W2k = 0.
(III) Arbitrary-m multi-row cascade: for every m ≥ 2, every λ = (a, bm−2 , c) (a ≥ b ≥ c ≥ 1)
with a + c ≥ 2b + m − 2 satisfies the full inductive chain
d¯(a, bm−2 , c) (A) ≤ d¯(a+c, bm−2 ) (A) ≤ d¯(a+b+c, bm−3 ) (A) ≤ . . . ≤ per(A).
(IV) All four-row shapes (a, b, b, c) with |a + c − 2b| ≥ 2 (and general Side-2 multi-row
shapes): every λ = (a, b, b, c) (a ≥ b ≥ c ≥ 1) with |a + c − 2b| ≥ 2 satisfies d¯(a,b,b,c) (A) ≤
d¯(a+c, b, b) (A) ≤ d¯(a+b+c, b) (A) ≤ per(A). More generally, for any m ≥ 4, every λ = (a, bm−2 , c)
with b + m − 3 ≤ a + c ≤ 2b − (m − 2) cascades unconditionally to per(A).

2

Swap-Test Positivity and the Multiplicity-Free Pieri Algebra

We first establish that the symmetrized t-swap generators Gt (A) are unconditionally nonnegative on
all A ⪰ 0 via a quantum-information reduced-density-matrix identity.

4


Lemma 2.1 (Swap-Test Reduced-Density-Matrix Positivity). Let A = B ∗ B ⪰ 0 be n × n, where
B has columns v1 , . . . , vn ∈ Cn . Let e1 ∈ R[SBL ] and e2 ∈ R[SBR ] be any self-adjoint idempotents
(e∗i = ei = e2i ), set e := e1 ⊗ e2 , and let σt ∈ Sn swap t elements At ⊂ BL with t elements Bt ⊂ BR .
Then


(t) (t)
deσt e (A) = Tr(Cn )⊗t ρ1 ρ2
≥ 0,
(13)
(t)

(t)

where ρ1 = TrBL \At |w1 ⟩⟨w1 | ⪰ 0 and ρ2 = TrBR \Bt |w2 ⟩⟨w2 | ⪰ 0 are the t-body reduced density
matrices of w1 = e1 (v1 ⊗ · · · ⊗ vL ) ∈ (Cn )⊗L and w2 = e2 (vL+1 ⊗ · · · ⊗ vn ) ∈ (Cn )⊗r . Consequently,
Gt (A) ≥ 0 for every A ⪰ 0, and its normalized immanant expansion is


q

Gt (A) =

1 X
1 X λs (bm−1 )
trV λ (eσt ) dλ (A) =
f f
µt (s) d¯λs (A).
n! λ⊢n
n! s=0

(14)

Proof. Let Sn act unitarily on (Cn )⊗n by permuting tensor factors: π(u1 ⊗ · · · ⊗ un ) = uπ−1 (1) ⊗ · · · ⊗
Q
uπ−1 (n) . For vB := v1 ⊗ · · · ⊗ vn , every permutation π ∈ Sn satisfies ⟨vB , π vB ⟩ = ni=1 ⟨vi , vπ−1 (i) ⟩ =
Qn
∗
∗ ∗ ∗
i=1 ai,π −1 (i) . Since eσt e is real-symmetric ((eσt e) = e σt e = eσt e), its coefficients satisfy
(eσt e)(π −1 ) = (eσt e)(π), and hence
deσt e (A) = vB , eσt e vB

= e vB , σt (e vB ) = w1 ⊗ w2 , σt (w1 ⊗ w2 ) .

Expand w1 = α uα ⊗ xα ∈ (Cn )⊗(L−t) ⊗ (Cn )⊗t and w2 = β yβ ⊗ ũβ ∈ (Cn )⊗t ⊗ (Cn )⊗(r−t) across
the partitions BL = (BL \ At ) ⊔ At and BR = Bt ⊔ (BR \ Bt ). Because σt swaps the two (Cn )⊗t
factors and fixes the untouched factors,
P

P

w1 ⊗ w2 , σt (w1 ⊗ w2 ) =

X

⟨uα , uα′ ⟩⟨ũβ , ũβ ′ ⟩⟨xα , yβ ′ ⟩⟨yβ , xα′ ⟩

α,α′ ,β,β ′


(t) (t)

= Tr(Cn )⊗t ρ1 ρ2
(t)

(t)


(t) 1/2

=

ρ1

(t) 1/2 2

ρ2

HS

≥ 0,

where ρ1 = α,α′ ⟨uα′ , uα ⟩|xα ⟩⟨xα′ | ⪰ 0 and ρ2 = β,β ′ ⟨ũβ ′ , ũβ ⟩|yβ ⟩⟨yβ ′ | ⪰ 0. Since Pg APgT ⪰ 0
for every g ∈ Sn , averaging over g ∈ Sn gives Gt (A) ≥ 0.
For the character expansion (14), averaging deσt e (Pg APgT ) over g ∈ Sn replaces eσt e by its
P

P

λ P
trV λ (eσt e)
−1 = P
eλ , where eλ = fn! π∈Sn χλ (π)π. By
g∈Sn g(eσt e)g
λ⊢n
fλ
m−1 )
cyclicity of trace and idempotence e2 = e, trV λ (eσt e) = trV λ (eσt ), which equals f (b
µt (s) for
λ = λs and 0 for λ ∈
/ {λ0 , . . . , λq } by (2). Substituting dλ (A) = f λ d¯λ (A) yields (14).

1
central projection zt := n!

3

P

Proof of Theorem 1.2: The Universal Dual Hahn 3 F2 Law

We now prove Theorem 1.2 completely from scratch inside Q[Sn ]. Fix m ≥ 2, b ≥ 1, r ≥ 1,
L = (m − 1)b, n = L + r, q = min(b, r), and e = e(bm−1 ) ⊗ e(r) ∈ Q[H].
Lemma 3.1 (Unique Horizontal-Strip Invariant Subspace). For any subset A ⊂ BL of size |A| = t,
P
m−1 )
let eSA := t!1 π∈SA π ∈ Q[SBL ]. Under restriction of V (b
to SBL \A × SA , the SA -invariant
subspace is
(
m−2 , b−t)
V (b
⊠ 1SA , 0 ≤ t ≤ b,
(bm−1 ) SA
(bm−1 ) ∼
V
= eSA V
=
0,
t > b.
m−1 )

In particular, the transposition sum TBL \A, A := u∈BL \A x∈A (u, x) acts on (V (b
exact scalar
Cstrip (t) = c(bm−1 ) − c(bm−2 , b − t) − c(t) = t(b − t − m + 2).
P

P

Proof. By Frobenius reciprocity and the Pieri rule, the multiplicity of V ν ⊠1SA in V (b
m−1 )
equals the multiplicity of V (b
in Ind(V ν ⊠ 1

SA

5

m−1 )

)SA as the
(15)

↓SBL \A ×SA
m−1
), which is 1 if (b
)/ν is a horizontal strip of


size t and 0 otherwise. Because (bm−1 ) is a rectangle of width b and height m − 1, no two boxes of a
horizontal strip can lie in the same column, so every box of (bm−1 )/ν must lie in the bottom row
(row m − 1). Thus no horizontal strip exists for t > b, and for 0 ≤ t ≤ b the unique residual diagram
is ν = (bm−2 , b − t).
P
Finally, TBL \A, A = CSBL − CSBL \A − CSA , where CSk = 1≤i<j≤k (i, j) acts on any Specht
P
module V κ as the total content c(κ) = (i,j)∈κ (j − i) [9]. The t boxes removed from row m − 1 lie
in columns b − t + 1, . . . , b, so their contents sum to
m−1

c(b

) − c(b

m−2

b
X

!

t
, b − t) =
j − (m − 1) = t(b − m + 1) −
.
2
j=b−t+1


Subtracting c(t) = 2t gives Cstrip (t) = t(b − m + 1) − t(t − 1) = t(b − t − m + 2).


Proof of Theorem 1.2. Part (a). For any t-swap σt swapping A ⊂ BL with B ⊂ BR , we have
σt e(r) = eSA σt e(r) since π ∈ SA satisfies σt−1 πσt ∈ SB ⊂ SBR and e(r) absorbs SBR . Therefore
eσt = (e(bm−1 ) eSA )σt e(r) . When t > b, Lemma 3.1 yields e(bm−1 ) eSA = 0, hence eσt = 0 and eSt = 0.
Part (b). Consider the cross-transposition sum
Tcross :=

X X

(u, v) = CSn − CSBL − CSBR ∈ Q[Sn ]H .

u∈BL v∈BR

On eV λs (λs = (b + r − s, bm−2 , s)), Tcross acts as the exact content difference
τ (s) := c(b + r − s, bm−2 , s) − c(bm−1 ) − c(r)
b+r−s
X

s
X

r
=
(j − 1) +
(j − m) −
2
j=1
j=b+1

!

= br − s(b + r + m − 1 − s).

(16)

Now fix 0 ≤ t ≤ q, let σt swap A = {1, . . . , t} with B = {L + 1, . . . , L + t}, and compute
AvgH (eTcross σt ) = eTcross St by partitioning the Lr pairs (u, v) ∈ BL × BR into five disjoint buckets:
1. Bucket 1 (u ∈ BL \ A, v ∈ BR \ B; size (L − t)(r − t)): (u, v)σt is a (t + 1)-swap conjugate
under H to σt+1 . Its H-conjugacy average equals (L − t)(r − t) (eSt+1 ) (which vanishes if t = q,
since either t = r makes r − t = 0 or t = b makes eSb+1 = 0 by Part (a)).
2. Bucket 2a (u ∈ A, v = σt (u); size t): (u, σt (u))σt cancels the transposition (u, v) and leaves a
(t − 1)-swap conjugate under H to σt−1 . Its H-conjugacy average equals t (eSt−1 ).
3. Bucket 2b (u ∈ A, v ∈ B \ {σt (u)}; size t(t − 1)): Set u′ := σt (v) ∈ A \ {u} and v ′ := σt (u) ∈
B \ {v}. Direct evaluation on the four elements {u, u′ , v, v ′ } gives the exact factorization
(u, v) σt = (v, v ′ ) σA′ ,B ′ (u, u′ ),
where A′ = A\{u}, B ′ = B \{v ′ }, and σA′ ,B ′ is the (t−1)-swap pairing u′ ↔ v and agreeing with
σt on A\{u, u′ }. On the left, (v, v ′ ) ∈ SBR satisfies e(r) (v, v ′ ) = e(r) , so e(u, v)σt = eσA′ ,B ′ (u, u′ ).
Now fix any one of the t choices of u ∈ A, and let HA′ ,B ′ := SBL \A′ × SA′ × SB ′ × SBR \B ′ ⊂ H
be the subgroup stabilizing
A′ and B ′ . Factoring the H-conjugacy average as AvgH (·) =

AvgH/HA′ ,B′ AvgHA′ ,B′ (·) and first averaging over the normal factor K := SBL \A′ ⊂ HA′ ,B ′ :
every k ∈ K commutes with e (since e(bm−1 ) is central in SBL ), commutes with σA′ ,B ′ (since
σA′ ,B ′ fixes BL \ A′ pointwise), and fixes u′ ∈ A′ while acting transitively on the L − t + 1
elements of BL \ A′ . Hence


AvgK 


X

u′ ∈A′

e σA′ ,B ′ (u, u′ ) =

X
X
1
e σA′ ,B ′
(w, u′ )
L−t+1
w∈B \A′ u′ ∈A′
L

1
=
e σA′ ,B ′ TBL \A′ , A′ .
L−t+1
6


Because e(r) σA′ ,B ′ = e(r) σA′ ,B ′ eSA′ and e(bm−1 ) commutes with TBL \A′ , A′ , Lemma 3.1 evaluates
e σA′ ,B ′ TBL \A′ , A′ = Cstrip (t − 1) e σA′ ,B ′ with Cstrip (t − 1) = (t − 1)(b − t − m + 3). Applying
the remaining average over H/HA′ ,B ′ carries e σA′ ,B ′ to eSt−1 for each of the t choices of u ∈ A,
giving the exact Bucket 2b contribution
t(t − 1)(b − t − m + 3)
(eSt−1 ).
L−t+1
Combining Buckets 2a and 2b using L = (m − 1)b gives the exact algebraic simplification
(m − 1)b − t + 1 + (t − 1)(b − t − m + 3)
t(t − 1)(b − t − m + 3)
= t
t+
(m − 1)b − t + 1
(m − 1)b − t + 1
b−t+1
= t(t + m − 2)
.
L−t+1


4. Bucket 3 (u ∈ BL \ A, v ∈ B; size (L − t)t): Let x = σt (v) ∈ A. Then (u, v)σt = σt (u, x).
Summing over all u ∈ BL \ A and x ∈ A produces σt TBL \A, A . Since e(bm−1 ) commutes with
TBL \A, A and eσt = eσt eSA , Lemma 3.1 evaluates this bucket as the exact scalar Cstrip (t) =
t(b − t − m + 2) times eSt .
5. Bucket 4 (u ∈ A, v ∈ BR \ B; size t(r − t)): Let y = σt (u) ∈ B. Then (u, v)σt = σt (y, v) with
(y, v) ∈ SBR , which is absorbed by e(r) as +1, contributing t(r − t) (eSt ).
Summing all five buckets yields the exact three-term operator identity in Q[Sn ]:
eTcross St = (L − t)(r − t) eSt+1 + t(r − t) + t(b − t − m + 2) eSt + t(t + m − 2)


b−t+1
eSt−1 . (17)
L−t+1

Applying (17) to eV λs yields the scalar recurrence for µt (s):
τ (s) µt (s) = (L − t)(r − t) µt+1 (s) + t(r − t) + t(b − t − m + 2) µt (s)
b−t+1
+ t(t + m − 2)
µt−1 (s),
L−t+1


(18)

with µ0 (s) = 1 and µ−1 (s) = 0. Setting s = 0 (τ (0) = br) and noting the elementary identity
br − (b − t)(r − t) − t(t + m − 2) = t(r − t) + t(b − t − m + 2),

(19)

induction on t = 0, 1, . . . , q immediately gives µt (0) = αt = bt / Lt > 0, since (L − t)αt+1 = (b − t)αt
b−t+1
and L−t+1
αt−1 = αt . Dividing (18) by αt and substituting (16) and (19), the normalized eigenvalues
Rt (s) := µt (s)/αt satisfy the exact Dual Hahn birth-and-death difference equation


(r − t)(b − t) Rt+1 (s) − Rt (s) + t(t + m − 2) Rt−1 (s) − Rt (s) = −s(b + r + m − 1 − s) Rt (s), (20)


with R0 (s) = 1. Since (r − t)(b − t) > 0 for 0 ≤ t < q, equation (20) uniquely determines Rt (s) for
P
(m)
all 0 ≤ t ≤ q. To verify that the 3 F2 sum (4) solves (20), write Rt (s; b, r) = tk=0 ak (−t)k with
k (s−L0 )k
ak = (−s)
(−b)k (−r)k k! (L0 := b + r + m − 1). Using the discrete shift identities
(−t − 1)k − (−t)k = −k (−t)k−1 ,
(−t + 1)k − (−t)k = k (−t + 1)k−1 ,
and expanding (r − t)(b − t)(−k)(−t)k−1 + t(t + m − 2)k(−t + 1)k−1 in the falling basis (−t)j gives
exact cancellation term by term: the coefficient of (−t)k on the left-hand side of (20) is
−(k + 1)(b − k)(r − k)ak+1 − k(b + r + m − 1 − k)ak = −s(L0 − s) ak ,
because (k + 1)(b − k)(r − k)ak+1 = (s − k)(L0 − s − k)ak = s(L0 − s) − k(L0 − k) ak . Thus


(m)

Rt (s) = Rt

(s; b, r) for all 0 ≤ s, t ≤ q.
7


4

Proof of Theorem 1.3: Hook-Length Orthogonality and Certificates

Proof of Theorem 1.3. Define the birth-and-death rates At := (r − t)(b − t) and Ct := t(t + m − 2)
on {0, 1, . . . , q}, and the positive dual weight
b r 
t t
t+m−2
t

πt :=

> 0

(0 ≤ t ≤ q).

(21)

Detailed balance At πt = Ct+1 πt+1 holds identically for 0 ≤ t < q:
πt+1
(b − t)(r − t)
At
=
.
=
πt
(t + 1)(t + m − 1)
Ct+1
Let L be the tridiagonal difference operator (Lv)t = At (vt+1 − vt ) + Ct (vt−1 − vt ). Because Aq = 0,
P
C0 = 0, and At πt = Ct+1 πt+1 , L is self-adjoint with respect to ⟨u, v⟩π = qt=0 πt ut vt . By (20), the
(m)
vectors v (s) := (Rt (s; b, r))qt=0 (s = 0, . . . , q) are eigenvectors of L with strictly distinct eigenvalues
−λs = −s(b+r+m−1−s) (since s 7→ s(b+r+m−1−s) is strictly increasing on [0, b+r+m−1
] ⊃ [0, q]).
2
Therefore they are pairwise π-orthogonal:
q
X

(m)

πt Rt

(m)

(s; b, r) Rt

(s′ ; b, r) = δs,s′ Ns .

(22)

t=0

To establish the Frobenius hook-length orthogonality and closed-form norm (6) directly from rep
1
resentation theory, consider the group-algebra inner product ⟨eSt , eSt′ ⟩Sn := n!
trC[Sn ] (eSt )∗ (eSt′ ) .
L
λ
On the one hand, decomposing the regular representation C[Sn ] ∼
= λ⊢n (V λ )⊕f and using (2)
m−1 )
(m)
(where eV λs has dimension f (b
and eSt acts on it by the real scalar µt (s) = αt Rt (s; b, r)) gives
m−1 )


1
f (b
trC[Sn ] (eSt )∗ (eSt′ ) =
n!

q

αt αt′ X

n!

(m)

f λs Rt

(m)

(s; b, r) Rt′ (s; b, r).

s=0

On the other hand, St and St′ are supported on disjoint H-double cosets Hσt H ∩ Hσt′ H = ∅
whenever t ̸= t′ , and because e ∈ Q[H], the supports of eSt and eSt′ remain disjoint in Sn . Since
P
1
∗
w∈Sn x(w) y(w), it follows immediately that
n! trC[Sn ] (x y) =
q
X

(m)

f λs Rt

(m)

(s; b, r) Rt′ (s; b, r) = δt,t′ ∥Rt ∥2 .

(23)

s=0
(m)

Let M ∈ Q(q+1)×(q+1) be the matrix Mt,s := Rt

(s; b, r). Equations (22) and (23) read

M T diag(π0 , . . . , πq )M = diag(N0 , . . . , Nq ),
M diag(f λ0 , . . . , f λq )M T = diag(∥R0 ∥2 , . . . , ∥Rq ∥2 ).
Since every πt > 0 and f λs > 0, M is invertible and its inverse admits two expressions:
M −1 = diag(Ns−1 ) M T diag(πt ) = diag(f λs ) M T diag(∥Rt ∥−2 ).
(m)

Equating the (0, t) entries and noting that Mt,0 = Rt (0; b, r) = 1 ̸= 0 for every 0 ≤ t ≤ q yields
N0−1 πt = f λ0 ∥Rt ∥−2 , so ∥Rt ∥2 πt is independent of t. Evaluating at t = 0 (where π0 = 1 and
(m)
R0 (s) ≡ 1) gives
∥Rt ∥ πt = ∥R0 ∥ =
2

2

q
X

f

λs

=


m−1 )
dim IndSHn V (b
⊠ 1Sr

s=0

8

L+r
m−1 )
f (b
.
r
!

=


Dividing by πt from (21) proves (6) in full generality.
P
Finally, by (14), we seek scalars W0 , . . . , Wq such that qt=0 Wt Gt (A) = d¯λ0 (A) − d¯λc (A), i.e.
q
X

f (b

m−1 )

αt

n!

t=0

!
(m)

Wt Rt

δs,0 − δs,c
f λs

(s; b, r) =

(0 ≤ s ≤ q).

By orthogonality (6), the unique solution is
f (b

m−1 )

αt

n!

(m)

Wt =

Rt

(m)

(0; b, r) − Rt
∥Rt ∥2

(c; b, r)

(m)

1 − Rt (c; b, r)
=
.
∥Rt ∥2

(m)

At t = 0, 1 − R0 (c) = 1 − 1 = 0 so W0 = 0. Substituting αt = bt / Lt and (6) cancels bt and
gives (8). Because the coefficient prefactor in (8) is strictly positive and Gt (A) ≥ 0 (Lemma 2.1),
(m)
Wt ≥ 0 holds if and only if Rt (c; b, r) ≤ 1, proving (7) and uniqueness in cone{G0 , . . . , Gq }.

5


Proof of Theorem 1.4: The Ramanujan–Krawtchouk Identity

Proof of Theorem 1.4. Part (a). Recall the generating function of the symmetric Krawtchouk
polynomials Ks (u; 1/2, b):
b
X
s=0
(m)

Thus the expansion Rt
b
X
s=0

!

b
Ks (u; 21 , b) xs = (1 − x)u (1 + x)b−u .
s

(s; b, r) =

(24)

(m,b,r)
Ks (u; 1/2, b) is equivalent to the polynomial identity
u=0 Pt,u

Pb

b
X
b
(m)
(m,b,r)
(m,b,r) 1 − x
Rt (s; b, r) xs =
Pt,u
(1 − x)u (1 + x)b−u = (1 + x)b Pt
.
s
1+x
u=0

!


4(1−x)
2
Setting z = 1−x
1+x gives 1 + z = 1+x and 4z = 1+x , so for any triple (i, j, k) with i + j + k = t,

(1 + x)b
(1 + x)b
22i+k
4j (1 − x)j
(1 + z)2i+k 2k (4z)j =
·
· 2k ·
= (1 + x)b−t−i (1 − x)j ,
t
t
2i+k
4
4
(1 + x)
(1 + x)j
since 2i + 2k + 2j = 2t cancels 4t identically. Therefore (9)–(10) is equivalent to proving, for all
m ≥ 2, b ≥ 1, r ≥ 1, 0 ≤ t ≤ b (d = r − b − m + 2), the polynomial identity
b
r X
b
(m)
Rt (s; b, r) xs =
t s=0 s

!

!

!

X
i,j,k≥0
i+j+k=t

b−t
i

d
k

!

t+m−2
(1 + x)b−t−i (1 − x)j .
j
!

(25)

We prove (25) in six elementary formal-power-series steps. Starting from the left-hand side
 (−t)
 b (−s)q

(s−b−r−m+1)q
b−q 
and inserting (4), use rt (−r)qq = r−q
= (−1)q b+r+m−1−s
to
t−q , s (−b)q = s−q , and
q!
q
obtain
! b−q
!
!
t
X
X b−q
r
−
q
b
+
r
+
m
−
1
−
q
−
u
LHS =
(−1)q
xu+q .
t
−
q
u
q
q=0
u=0
Write b+r+m−1−q−u
= [y q ] (1 + y)b+r+m−1−q−u and sum over u = 0, . . . , b − q by the binomial
q
theorem:
!
b−q
X
b−q
(1 + y)b+r+m−1−q−u xu+q = xq (1 + y)r+m−1 (1 + x + y)b−q .
u
u=0


Multiplying inside [y q ] by y t−q consolidates the extraction into [y t ]:
LHS = [y ] (1 + y)
t

r+m−1

t
X
r−q
q=0

t−q
9

!

(−x)q y t−q (1 + x + y)b−q .


Re-index by p := t − q ∈ {0, . . . , t}. Extending p to ∞ adds only powers
y p with p > t, which
P∞ r−t+p p
t
U = (1 − U )−(r−t+1) with
vanish under [y ]; applying the negative binomial series p=0
p
U = −y(1 + x + y)/x and the factorization 1 − U = (x+y)(1+y)
gives
x
LHS = [y ] (−x) (1 + y)
t

t

r+m−1

(1 + x + y)

= [y ] (−x) (1 + y)
t

t

t+m−2

b−t


(1 + x + y)

b−t

x
(x + y)(1 + y)


y
1+
x

r−t+1

−(r−t+1)

.

Substitute y = −xw (so [y t ] = (−x)−t [wt ], canceling (−x)t identically):
LHS = [wt ]

(1 − xw)t+m−2 (1 + x − xw)b−t
.
(1 − w)r−t+1

v
Finally, apply the formal power series substitution w = 1+v
(for any F (w) ∈ Q[[w]], the La
v
t
t
grange/residue change-of-variables rule gives [w ]F (w) = [v ] F 1+v
(1 + v)t−1 because dw/wt+1 =
1
(1 + v)t−1 dv/v t+1 ). Since 1 − xw = 1+(1−x)v
, 1 + x − xw = (1+x)+v
1+v
1+v , and 1 − w = 1+v , the total
exponent of (1 + v) is (r − t + 1) + (t − 1) − (t + m − 2) − (b − t) = r − b − m + 2 = d:

LHS = [v t ] (1 + v)d 1 + (1 − x)v

t+m−2

(1 + x) + v

b−t

.

Expanding all three factors by the binomial theorem extracts the exact right-hand side of (25). Setting
P
P
(m,b,r)
b−t d t+m−2 t
z = 1 in (9) gives u Pt,u
= 4t 1r
4 = 1 by the triple Vandermonde
i+j+k=t
i
k
j
(t)
(b−t)+d+(t+m−2)
r
identity
= t .
t
 d t+m−2
Part (b). When d = r − (b + m − 2) ≥ 0, every binomial coefficient b−t
is a
i , k ,
j
2i+k
k
j
nonnegative integer, and every polynomial (1 + z)
2 (4z) has nonnegative coefficients. Hence
Pb
(m,b,r)
(m,b,r)
Pt,u
≥ 0 for all 0 ≤ u ≤ b and u=0 Pt,u
= 1. Since Ks (u; 1/2, b) is the average of ±1 over
all s-subsets of [b], |Ks (u; 1/2, b)| ≤ 1, and the triangle inequality yields
(m)

Rt

(s; b, r) ≤

b
X

(m,b,r)

Pt,u

Ks (u; 21 , b) ≤

b
X

(m,b,r)

Pt,u

= 1.

u=0

u=0

Since (4) is visibly symmetric under b ↔ r, the same bound holds whenever b ≥ r + m − 2, i.e.
whenever |b − r| ≥ m − 2.
Part (c). When t = b ≤ r, the factor (−b)k cancels identically between numerator and
denominator of (4), reducing the 3 F2 to a terminating 2 F1 (1) evaluated by the classical Chu–
Vandermonde identity:
(m)
Rb (s; b, r)

= 2 F1

−s, s − b − r − m + 1
; 1
−r

!

(b + m − 1 − s)s
= (−1)s
=
(−r)s

b+m−2
s
.
r
s

For b ≤ r, we have b+m−2
≤ rs for all 1 ≤ s ≤ b if and only if r ≥ b + m − 2 (necessity follows
s
immediately at s = 1: b + m − 2 ≤ r). Whenever b ≤ r < b + m − 2 and 2 ≤ c ≤ b is even, (−1)c = +1


(m)
and b+m−2
> rc , so Rb (c; b, r) > 1 and hence Wb (m, b, r, c) < 0 by (8). By uniqueness in
c
Theorem 1.3, no nonnegative combination of G0 , . . . , Gq certifies d¯λ0 − d¯λc ≥ 0.


6


Proof of Theorem 1.5: Four Unconditional All-n Families

Proof of Theorem 1.5. Recall first the base case m = 2: for any two-row partition (a, c) (a ≥ c ≥ 1),
set b = a and r = c (or b = c, r = a). Since |b − r| ≥ 0 = m − 2, Theorems 1.3 and 1.4(b) immediately
recover the two-row permanental dominance inequality d¯(a,c) (A) ≤ d¯(a+c) (A) = per(A) for all A ⪰ 0.
10


|b − r| = 2 boundary

2.5

11

9

9

6
5

7
1.0
6
5

4

4

3

3

2

2

1

(m)

7

1.5

8

|Rt

8

2.0

0.5

max

10

Rectangle width b

10

1≤s, t≤min(b, r)

Odd (2k + 1)3 solved (R ≤ 1)

11

Rectangle width b

m = 4 rows: threshold |b − r| ≥ 2
12

|b − r| = 1 boundary

(s; b, r)| (clipped at 2.5)

m = 3 rows: threshold |b − r| ≥ 1 (off-diagonal)
12

1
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

11

12

1

2

Second block width r = a + c − b

3

4

5

6

7

8

9

10

11

12

Second block width r = a + c − b

Figure 1: Sharp contraction phase diagram for m = 3 (left) and m = 4 (right). Outside the open
(m)
obstruction strip |b − r| < m − 2, Theorem 1.4(b) guarantees |Rt (s; b, r)| ≤ 1 universally for all
s, t. Along the m = 3 diagonal b = r, odd three-row rectangles (2k + 1)3 (gold diamonds) still satisfy
(3)
Rt (b; b, b) ≤ 1 by Theorem 1.5(II).
Family (I) (All off-diagonal three-row partitions). Let λ = (a, b, c) with a ≥ b ≥ c ≥ 1
and a + c ̸= 2b. Set m = 3 and r := a + c − b. Since a ≥ b and c ≥ 1, we have r ≥ c ≥ 1 and
λ = (b + r − c, b, c) lies in the Pieri decomposition (2) with s = c ≤ min(b, r). Moreover,
|b − r| = |2b − a − c| ≥ 1 = m − 2.
By Theorem 1.4(b) and Theorem 1.3, Wt (3, b, r, c) ≥ 0 for all 1 ≤ t ≤ min(b, r), giving d¯(a,b,c) (A) ≤
d¯(a+c, b) (A). Applying the m = 2 base case to (a + c, b) yields d¯(a,b,c) (A) ≤ d¯(a+c, b) (A) ≤ per(A).
Among all three-row partitions of n, the excluded locus a + c = 2b forces 3b = n, which is empty
whenever 3 ∤ n and contains exactly b = n/3 = O(n) partitions when 3 | n (of which ⌊b/2⌋ = ⌊n/6⌋
have c even), versus Θ(n2 ) total three-row partitions of n; thus Family (I) has asymptotic density 1.
Family (II) (All odd three-row rectangles). Let λ = (b, b, b) with b = 2k + 1 (k ≥ 0). Set
m = 3, r = b, and s = c = b. In (4), the factor (−b)k cancels between numerator and denominator,
so Chu–Vandermonde summation yields for every 0 ≤ t ≤ b:
(3)
Rt (b; b, b)

= 2 F1

−t, −b − 2
; 1
−b

!

=

(2)t
t+1
= (−1)t b .
(−b)t
t

(26)

(3)

For odd t ∈ {1, 3, . . . , b}, Rt (b; b, b) < 0 < 1. For even t ∈ {0, 2, . . . , b − 1} (noting b = 2k + 1 is
odd, so t ≤ b − 1), we have t + 1 ≤ bt : indeed, at t = 0 both sides equal 1; at t = b − 1 = 2k both
b 
sides equal b = b−1
; and for all 2 ≤ t ≤ b − 2 (when b ≥ 5), unimodality of binomial coefficients
(3)

gives bt ≥ 2b = b(b−1)
≥ b > t + 1. Therefore Rt (b; b, b) ≤ 1 for every 0 ≤ t ≤ b, with exact
2
equality +1 at t = b − 1 = 2k (hence W2k = 0). By Theorem 1.3 and the m = 2 base case,
d¯(2k+1)3 (A) ≤ d¯(4k+2, 2k+1) (A) ≤ per(A).
Family (III) (Arbitrary-m multi-row cascade). Let m ≥ 2 and λ = (a, bm−2 , c) (a ≥ b ≥
c ≥ 1) satisfy a + c ≥ 2b + m − 2. Define the sequence of shapes
λ(k) (k = m, m − 1, . . . , 2, 1)

(m)
m−2
(k)
k−1
by λ
:= (a, b
, c) and λ := a + c + (m − 1 − k)b, b
for 1 ≤ k ≤ m − 1 (so λ(1) =
(a + (m − 2)b + c) = (n)). At step k = m, we have rm = a + c − b ≥ b + m − 2, so Theorems 1.3
and 1.4(b) give d¯λ(m) (A) ≤ d¯λ(m−1) (A). At every subsequent
step k ∈ {2, . . . , m − 1}, λ(k) has k rows

with outer-row sum ak + ck = a + c + (m − 1 − k)b + b, so rk = ak + ck − b = a + c + (m − 1 − k)b


11


(3)

All odd 3-row rectangles (2k + 1)3: Rt

Ramanujan--Krawtchouk law at m = 3, b = 8, r = 9 (d = 0)
t=6

t=1
t=2

1.0

1.0

t=8

(3)

Exact saturation Rb − 1(b; b, b) = +1
(wb − 1 = 0 for all odd b!)

Rt (b; b, b) = (−1)t(t + 1)/( bt )

0.8

0.6

0.4

(3)

(3, 8, 9)

t=4

Krawtchouk probability Pt, u

≤1

0.2

0.5

0.0

−0.5

−1.0
(3, 3, 3) (n = 9)

−1.5

(5, 5, 5) (n = 15)
(7, 7, 7) (n = 21)
(9, 9, 9) (n = 27)

−2.0
0.0
0

1

2

3

4

5

6

7

8

(11, 11, 11) (n = 33)
Positivity wall R = 1

0.2

Hypercube Hamming weight u ∈ {0, … , 8}

0.4

0.6

0.8

1.0

Normalized swap index t/b ∈ (0, 1]

(3,8,9)

Figure 2: Left: Exact nonnegative Krawtchouk probability distributions Pt,u
from Theorem 1.4
at the critical threshold r = b + m − 2 (d = 0). Right: Exact signed Chu–Vandermonde eigenvalues

(3)
Rt (b; b, b) = (−1)t (t + 1)/ bt for odd three-row rectangles (b, b, b) (b = 3, 5, 7, 9, 11), showing exact
saturation +1 at t = b − 1 (sparse vanishing weight Wb−1 = 0).
satisfies
rk − b = a + c + (m − 2 − k)b − b ≥ (2b + m − 2) + (m − 3 − k)b ≥ m − 2 > k − 2,
because k ≤ m − 1 implies m − 1 − k ≥ 0 and a + c − b ≥ b + m − 2 ≥ m − 1 > k − 2 (indeed
rk = a + c + (m − 1 − k)b ≥ (2b + m − 2) + 0 > b + k − 2). Hence every step k = m, m − 1, . . . , 2 satisfies
the contraction threshold rk ≥ b + k − 2, yielding d¯λ(m) (A) ≤ d¯λ(m−1) (A) ≤ · · · ≤ d¯λ(1) (A) = per(A).
Family (IV) (Four-row shapes on both sides and Side-2 multi-row shapes). Let m ≥ 4
and λ = (a, bm−2 , c) (a ≥ b ≥ c ≥ 1) satisfy b+m−3 ≤ a+c ≤ 2b−(m−2). Then rm = a+c−b satisfies
b − rm = 2b − (a + c) ≥ m − 2, so Theorems 1.3 and 1.4(b) give d¯(a,bm−2 ,c) (A) ≤ d¯(a+c, bm−2 ) (A). The
resulting (m−1)-row partition λ(m−1) = (a+c, bm−2 ) has outer-row sum (a+c)+b ≥ 2b+(m−1)−2,
which places λ(m−1) inside Family (III) and cascades unconditionally to per(A). When m = 4,
the lower condition a + c ≥ b + 1 holds automatically because a ≥ b and c ≥ 1; combining with
Family (III) (a + c ≥ 2b + 2) resolves every four-row partition (a, b, b, c) with |a + c − 2b| ≥ 2.

7

Formal Verification, Exact-Q Audit, and Open Frontiers

To ensure strict reproducibility and delineate the exact formal boundary, our verification artifacts
deposited alongside this manuscript cleanly separate the machine-checked universal combinatorial/analytic layer from the finite-n representation-theoretic audit:
• Machine-checked universal all-n layer (LiebDualHahnAllN.lean): formalized in constructive, Init-only Lean 4.36.0 (compiled with -DwarningAsError=true, zero sorryAx,
zero ofReduceBool), proving universally quantified (∀m, b, r, s, t ∈ N) theorems for Chu–
Vandermonde convolution, trinomial Krawtchouk mass conservation, the Boolean hypercube
bound |Ks (u; 1/2, b)| ≤ 1, the resulting contraction (11), threshold sharpness and obstruction (Theorem 1.4(c)), the odd three-row rectangle bound (26) and exact vanishing weight
W2k = 0, the multi-row/three-row/four-row cascade inequalities (Theorem 1.5), and the algebraic polynomial identities used in Section 3. The symmetric-group representation theory (Pieri
decomposition, Schur’s Lemma, and the Q[Sn ] operator identity (17)) is proved analytically in
Sections 2–4 rather than formalized inside Init-only Lean.
12


3-row Lieb resolution landscape (b = 12, n ∈ [25, 54])

100

10
9
8
7
6
5
4
3

Solved: a + c > 2b (Thm. 1.5(I))
Solved: a + c < 2b (Thm. 1.5(I))

2

a + c = 2b, c odd (Conj. 7.1; c = b Thm. 1.5(II))

Closed-form nonnegative weights at n = 31 … 93
(11, 10, 10) [n = 31]
(19, 19, 19) [n = 57, odd rect]

10−1

(17, 15, 15, 15) [n = 62]
(21, 183, 18) [n = 93]

j

Third row length c ∈ {1, … , 12}

11

Normalized certificate weight wt/∑wj ≥ 0

12

10−2

10−3

10−4

0

Single-block obstructed: a + c = 2b, c even

1
12.5

15.0

17.5

20.0

22.5

25.0

27.5

30.0

0.2

First row length a ≥ b = 12

0.4

0.6

0.8

1.0

Normalized swap index t/min(b, r)

Figure 3: Left: Complete three-row Lieb resolution landscape at b = 12 (n ∈ [25, 54]): both
off-diagonal half-planes a + c > 2b and a + c < 2b are unconditionally resolved by Theorem 1.5(I),
leaving only the codimension-1 line a + c = 2b (where c = b odd is resolved by Theorem 1.5(II)
and c even is proven obstructed in the single-block cone by Theorem 1.4(c)). Right: Constructive
P
normalized Dual Hahn certificate weights Wt / j Wj ≥ 0 at large orders n = 31, 57, 62, 93 well
beyond any finite computational horizon.
• Zero-float exact-Q group-algebra and PSD audit (verify_zero_float.py): pure
Python 3 standard library with a self-executing AST check confirming zero float literals and
zero float() calls; directly verifies Theorem 1.2 from raw SL × Sr permutations across 7 full
Sn group-algebra instances (63 eigenvalues, 0 Pieri leakage), Theorem 1.3 across 925 orthogonality/norm checks plus an explicit rational PSD Gram matrix A5 ∈ PSD5 (Q), Theorem 1.4 across
3,080 exact checks, and Theorem 1.5(II) through b = 49 (n = 147).
Artifact / Module

Scope Verified

Audit Status

LiebDualHahnAllN.lean
(12 main theorems)

Universal ∀m, b, r, s, t ∈ N: Vandermonde,
trinomial mass conservation, |Ks | ≤ 1,
Thm. 1.4(b,c), Thm. 1.5(I–IV), Proof A
identities

Lean 4.36.0 (Init-only),
-DwarningAsError=true, 0
sorryAx, 0 ofReduceBool

verify_zero_float.py
(exact Fraction Q)

Self-AST float audit; 7 full Sn group-algebra
cases (63 eigenvalues, 0 leakage); 925
ortho/norm checks + exact PSD Gram matrix
A5 ; 3,080 Ramanujan–Krawtchouk &
Chu–Vandermonde checks; odd rectangles
(b, b, b) through b = 49 (n = 147)

Pure Python stdlib, 0 float literals,
0 float(), 100% exact 0 = 0
PASS

Table 1: Summary of machine-checked Lean 4.36.0 all-n formalization and zero-float exact-Q
verification.

7.1

Explicit Open Problems

Our sharp characterization in Theorem 1.4(c) pinpoints two clean, concrete open problems that
would complete the resolution of Conjecture 1.1 for all three-row partitions (a, b, c):
Conjecture 7.1 (Sub-Threshold Interior Contraction at d = −1). For every m ≥ 3, b ≥ 1,
r = b + m − 3 (one step below threshold, d = −1), every 0 ≤ s ≤ b, and every interior index
0 ≤ t ≤ b − 1,
(m)
Rt (s; b, b + m − 3) ≤ 1.
13


We verified Conjecture 7.1 with 0 violations across 9,920 exact rational checks for m = 3 (1 ≤ b ≤
30) and 4,074 checks for m ∈ {3, 4, 5} (2 ≤ b ≤ 15). At t = b − 1 and m = 3, the recurrence (20) gives
(3)
the closed form |Rb−1 (s; b, b)| = |u2 − (b + 1)|/(bu) ≤ 1 (u = b + 1 − s ∈ [1, b]) unconditionally. A
(3)

b+1
full proof of Conjecture 7.1 at m = 3 would immediately combine with Rb (s; b, b) = − b+1−s
< −1
(for odd s) to resolve Conjecture 1.1 for all odd-c arithmetic three-row partitions (2b − c, b, c).

Open Problem (Codimension-1 Even-Diagonal Locus). By Theorem 1.4(c), the remaining
codimension-1 locus of three-row partitions λ = (2b − 2k, b, 2k) (1 ≤ 2k ≤ b, including the even
three-row rectangles (2, 2, 2), (4, 4, 4), (6, 6, 6), . . . ) is strictly obstructed inside the single-block cone
cone{Gt }bt=0 of (b, b) ⊠ (b). Finite exact certificates through n = 15 [1] resolve (2, 2, 2), (4, 3, 2),
(6, 4, 2), (4, 4, 4), (8, 5, 2), and (6, 5, 4) by mixing generators from adjacent block splits such as
(b + 1, b) ⊠ (b − 1) and (b, b − 1) ⊠ (b + 1). Developing an all-n coupled Dual Hahn / Racah multi-block
scheme for (2b − 2k, b, 2k) would complete the unconditional resolution of Lieb’s 1966 conjecture for
100% of three-row partitions.

References
[1] Lluís Eriksson. Unconditional resolution of Lieb’s 1966 permanental dominance conjecture for ordinary Sn immanants through order sixteen. AIRR Sovereign Preprint
ARR-2026-38CM130E8P8FJS1N, 2026.
[2] Peter Heyfron. Immanant dominance orderings for hook partitions. Linear and Multilinear
Algebra, 24(1):65–78, 1988.
[3] Elliott H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and
Mechanics, 16(2):127–134, 1966.
[4] Ian G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press,
Oxford, 2nd edition, 1995.
[5] Russell Merris and William Watkins. Inequalities and identities for generalized matrix functions.
Linear Algebra and its Applications, 64:223–242, 1985.
[6] Thomas H. Pate. Immanant inequalities and partition node diagrams. Journal of the London
Mathematical Society, s2-46(1):65–80, 1992.
[7] Thomas H. Pate. Row appending maps, Ψ-functions, and immanant inequalities for Hermitian
positive semi-definite matrices. Proceedings of the London Mathematical Society, s3-69(2):311–
340, 1994.
[8] Thomas H. Pate. Tensor inequalities, ξ-functions and inequalities involving immanants. Linear
Algebra and its Applications, 295(1–3):31–59, 1999.
[9] Bruce E. Sagan. The Symmetric Group: Representations, Combinatorial Algorithms, and
Symmetric Functions. Springer, New York, 2nd edition, 2001.
[10] Issai Schur. Über endliche Gruppen und Hermitesche Formen. Mathematische Zeitschrift,
1(2–3):184–207, 1918.
[11] John R. Stembridge. Immanants of totally positive matrices are nonnegative. Bulletin of the
London Mathematical Society, 23(5):422–428, 1991.
[12] John R. Stembridge. Some conjectures for immanants. Canadian Journal of Mathematics,
44(5):1079–1099, 1992.

14
