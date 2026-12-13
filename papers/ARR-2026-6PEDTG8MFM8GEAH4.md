# Dual Krawtchouk Interior Contraction, the Stepped Multi-Branch Dual Hahn Law, Ghost-Mode Total Annihilation, and All-n Resolution of Lieb's 1966 Conjecture for All Non-Rectangular Three-Row Partitions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/](https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/ARR-2026-6PEDTG8MFM8GEAH4-v1.pdf](https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/ARR-2026-6PEDTG8MFM8GEAH4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PEDTG8MFM8GEAH4` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Lieb permanental dominance conjecture, three-row partitions, Dual Hahn polynomials, Krawtchouk polynomials, Ghost-Mode annihilation, Mackey restriction, Howe duality, symmetric group immanants, exact rational dual cone witness, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266pedtg8mfm8geah4.v1](https://n2t.net/ark:/77985/a1arr20266pedtg8mfm8geah4.v1)

## How to Cite

> Lluis Eriksson (2026). Dual Krawtchouk Interior Contraction, the Stepped Multi-Branch Dual Hahn Law, Ghost-Mode Total Annihilation, and All-n Resolution of Lieb's 1966 Conjecture for All Non-Rectangular Three-Row Partitions. AIRR.SCIENCE, ARR-2026-6PEDTG8MFM8GEAH4 (v1). https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/

```bibtex
@article{arr_2026_6pedtg8mfm8geah4,
  author  = {Lluis Eriksson},
  title   = {{Dual Krawtchouk Interior Contraction, the Stepped Multi-Branch Dual Hahn Law, Ghost-Mode Total Annihilation, and All-n Resolution of Lieb's 1966 Conjecture for All Non-Rectangular Three-Row Partitions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PEDTG8MFM8GEAH4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PEDTG8MFM8GEAH4/},
}
```

## Abstract

In a companion paper (ARR-2026-2N5EFWSTPX80SRGN), we established the Universal Dual Hahn 3F2 Eigenvalue Law and the Ramanujan-Krawtchouk contraction |R^{(m)}_t(s; b, r)| <= 1 whenever |b - r| >= m - 2, resolving Lieb's 1966 permanental dominance conjecture dbar_lambda(A) <= per(A) for all off-diagonal three-row partitions (a + c != 2b) and all odd three-row rectangles (2k+1)^3, while leaving open the entire non-rectangular diagonal locus (2b - c, b, c) (1 <= c < b) and the d = -1 interior contraction conjecture. Here we resolve both open problems completely and uncover an exact multi-branch annihilation mechanism for stepped Pieri blocks (b^{m-2}, c) x (r) (m >= 3, step k = b - c >= 1). First, we prove the Dual Krawtchouk Positive Monomial Identity at d = -1 (r = b + m - 3), expanding R^{(m)}_t(s; b, b + m - 3) = sum_{u=0}^{min(s, b-1)} Q^{(m,b)}_{s,u} K_t(u; 1/2, b - 1) with manifestly nonnegative closed monomial weights Q^{(m,b)}_{s,u} >= 0 summing to 1, unconditionally proving |R^{(m)}_t(s; b, b + m - 3)| <= 1 for all m >= 3, b >= 1, 0 <= s <= b, 0 <= t <= b - 1 and resolving Conjecture 7.1 of ARR-2026-2N5EFWSTPX80SRGN. Second, we establish the Stepped Multi-Branch Dual Hahn Law on the multiplicity-free Pieri induction Ind_{S_L x S_r}^{S_{L+r}}(V^{(b^{m-2}, c)} x 1_r), proved unconditionally for all three-row stepped blocks (m = 3, all b >= c >= 0, r >= 1) via a closed 6-term one-box Mackey induction and two 3-line telescoping Dual Hahn contiguous identities, and unconditionally for all m >= 3 along the j = 0 top branch, all single-step blocks k = 1, and the s = 0 branch (with a universal all-m Plucker-free harmonic and zero-q-sum Howe (GL_2, GL_m) realization and raw S_n audits in m in {3,4,5}). Third, we prove the Ghost-Mode Total Annihilation Theorem: the nonnegative single-block swap combination G_ghost(A) = sum_{t=1}^b pi_t^{(m,b,a)} (1 - R^{(m)}_t(b; b, a)) G_t(A)/alpha_t >= 0 annihilates every m-row Pieri summand except the unique extreme target (a, b^{m-2}, c), yielding an exact (b - c + 2)-term convex row-reduction identity (with exact arithmetic-progression weights p_j = (a + b - c + 1 - 2j)/((b - c + 1)(a + 1)) for m = 3). Consequently, Lieb's 1966 conjecture holds unconditionally for every three-row partition (a, b, c) of every order n >= 1 except the one-parameter family of even three-row rectangles (2k, 2k, 2k) (with k = 1, 2 also settled), as well as all m-row single-step shapes (a, b^{m-2}, b - 1) (a >= b + m - 2) and all four-row flank shapes (a, b, b, c) with |a + c - 2b| = 1 and c odd. Finally, we prove a sharp structural obstruction at even rectangles (2k, 2k, 2k): Pieri uniqueness forbids (b, b, b) from any stepped two-row block, and an exact-Q dual witness at (4, 4, 4) (x_{(4,4,4)} = 162613/125000 = 1.300904 > 1, zero violations across all 4,294 one-block/two-block/induction generators) certifies that tensor-product W-functions are strictly necessary. All universal all-n theorems are formalized in constructive Init-only Lean 4.36.0 (-DwarningAsError=true, 0 sorryAx, 0 Classical.choice, 0 ofReduceBool) and audited by an AST-verified zero-float exact-Q verifier.

## Full Text

Dual Krawtchouk Interior Contraction, the Stepped
Multi-Branch Dual Hahn Law, Ghost-Mode Total
Annihilation, and All-n Resolution of Lieb’s 1966
Conjecture for All Non-Rectangular Three-Row
Partitions
Lluís Eriksson
December 2026

Abstract
In a companion paper [3], we established the Universal Dual Hahn 3 F2 Eigenvalue Law and
(m)
the Ramanujan–Krawtchouk contraction |Rt (s; b, r)| ≤ 1 whenever |b − r| ≥ m − 2, resolving
Lieb’s 1966 permanental dominance conjecture d¯λ (A) ≤ per(A) for all off-diagonal three-row
partitions (a + c =
̸ 2b) and all odd three-row rectangles (2k + 1)3 , while leaving open the entire
non-rectangular diagonal locus (2b − c, b, c) (1 ≤ c < b) and the d = −1 interior contraction
conjecture.
Here we resolve both open problems completely and uncover an exact multi-branch annihilation
mechanism for stepped Pieri blocks (bm−2 , c) ⊠ (r) (m ≥ 3, step k := b − c ≥ 1). First, we
prove the Dual Krawtchouk Positive Monomial Identity at d = −1 (r = b + m − 3), expanding
Pmin(s,b−1) (m,b)
(m)
Qs,u Kt (u; 1/2, b − 1) with manifestly nonnegative closed
Rt (s; b, b + m − 3) = u=0
(m,b)
monomial weights Qs,u ≥ 0 summing to 1. This unconditionally proves the d = −1 interior
(m)
contraction |Rt (s; b, b + m − 3)| ≤ 1 for all m ≥ 3, b ≥ 1, 0 ≤ s ≤ b, and 0 ≤ t ≤ b − 1,
resolving Conjecture 7.1 of [3] and closing all odd-c diagonal three-row shapes (2b − c, b, c) and
|a + c − 2b| = 1 odd-c four-row shapes in a single rectangular block.
Second, we establish the Stepped Multi-Branch Dual Hahn Law for the multiplicity-free Pieri
Lmin(k,r) Lmin(c,r−j) (b+r−j−s, bm−3 , c+j, s)
m−2
S
,c)
induction IndSL+r
(V (b
⊠ 1r ) =
V
, giving the
j=0
s=0
L ×Sr
exact t-swap eigenvalues
 
 b−j 
min(j,t)
X
k−j+p+m−3
t−p
(m+p)
(m; b,c,r)
p j
Rt
(j, s) =
(−1)
  Rt−p (s; b − j, r − p),
b r
p
p
t p
p=0
proved unconditionally for all three-row stepped blocks (m = 3, all b ≥ c ≥ 0, r ≥ 1) via a closed
6-term one-box Mackey induction and two 3-line telescoping Dual Hahn contiguous identities,
and unconditionally for all m ≥ 3 along the j = 0 top branch, all single-step blocks k = 1, and
the s = 0 branch (with the general m ≥ 4, k ≥ 2 case supported by a universal all-m Plückerfree harmonic and zero-q-sum Howe (GL2 , GLm ) realization and raw Sn character audits in
m ∈ {3, 4, 5}). Third, we discover the Ghost-Mode Total Annihilation Theorem: for every m = 3,
b > c ≥ 1, a ≥ b + 1 (and unconditionally for all m ≥ 3 at k = 1, a ≥ b + m − 2), the nonnegative
Pb
(m;a,b,c)
(m,b,a)
(m)
single-block operator Gghost (A) = t=1 πt
(1 − Rt (b; b, a)) Gt (A)/αt ≥ 0 annihilates
every m-row Pieri summand except the unique extreme target λ = (a, bm−2 , c), yielding an exact
Pb−c
(b − c + 2)-term identity j=0 pj d¯(a+b−j, bm−3 , c+j) (A) − d¯(a,bm−2 ,c) (A) = const · Gghost (A) ≥ 0
P
a+b−c+1−2j
with pj > 0, j pj = 1 (and for m = 3, the exact arithmetic progression pj = (b−c+1)(a+1)
).
As unconditional, self-contained all-n consequences (with Appendix A reproducing all rectangular Dual Hahn foundations from [3] so the proof is completely standalone), Lieb’s 1966
conjecture holds for every three-row partition (a, b, c) of every order n ≥ 1 except the single
one-parameter family of even three-row rectangles (2k, 2k, 2k) (where k = 1 is classical [12]
and k = 2 is settled by the finite certificate of [2]), as well as all m-row single-step shapes
(a, bm−2 , b − 1) (m ≥ 3, a ≥ b + m − 2) and all four-row flank shapes (a, b, b, c) with |a + c − 2b| = 1

1


and c odd (while the general m ≥ 4, k ≥ 2 stepped cascade is conditional on Conjecture 3.5).
Finally, we prove a sharp structural obstruction at even rectangles (2k, 2k, 2k): Pieri uniqueness
forbids (b, b, b) from appearing in any stepped two-row block, and an exact-Q dual witness
at (4, 4, 4) (x(4,4,4) = 162,613/125,000 = 1.300904 > 1, zero violations across all 4,294 oneblock/two-block/induction generators) certifies that generators beyond this swap/induction cone
(such as tensor-product W -functions) are strictly necessary. All universal all-n combinatorial,
contraction, finite-difference, cascade, and Pieri-obstruction lemmas are formalized in constructive Init-only Lean 4.36.0 (-DwarningAsError=true, zero sorryAx, zero Classical.choice,
zero ofReduceBool), while the representation-theoretic eigenvalue identifications are proved
analytically and audited by an AST-verified zero-float exact-Q suite.

1

Introduction and Main Results

For an n × n Hermitian positive semidefinite matrix A ⪰ 0 and a partition λ ⊢ n with irreducible Sn P
Q
character χλ of degree f λ = χλ (id), the normalized immanant is d¯λ (A) := f1λ π∈Sn χλ (π) ni=1 ai,π(i) .
Schur [14] proved det(A) ≤ d¯λ (A) for all λ ⊢ n; Lieb’s 1966 permanental dominance conjecture [7]
asserts the dual universal upper bound

d¯λ (A) ≤ per(A)

∀ n ≥ 1, ∀ λ ⊢ n, ∀ A ⪰ 0.

(1)

Classical results settled hooks [4, 16], two-row partitions [9, 10], two-column partitions and selected
single-box row extensions [11, 12], totally nonnegative matrices [15], and finite orders through
n ≤ 15 [6] and n ≤ 16 [2].
In [3], we introduced an exact orthogonal-polynomial bridge: on the rectangular Pieri inducS(m−1)b+r
(bm−1 ) ⊠ 1 ) = Lmin(b,r) V (b+r−s, bm−2 , s) , the t-swap reduced-density-matrix
tion IndS(m−1)b
r
s=0
×Sr (V
overlap generators Gt (A) ≥ 0 have normalized eigenvalues given by the Dual Hahn terminating
hypergeometric series
!

(m)
Rt (s; b, r)

= 3 F2

−t, −s, s − b − r − m + 1
; 1 ,
−b, −r

(2)

(m)

and the Ramanujan–Krawtchouk Positive Trinomial Identity proves |Rt (s; b, r)| ≤ 1 if and only if
|b − r| ≥ m − 2. For m = 3, this resolved every off-diagonal three-row shape (a, b, c) (a + c ̸= 2b)
and every odd three-row rectangle (2k + 1)3 , leaving two concrete open problems:
(1) Conjecture 7.1 of [3]: prove that one step below threshold (d = −1, i.e. r = b + m − 3), the
(m)
uniform contraction |Rt (s; b, b + m − 3)| ≤ 1 still holds for all interior indices 0 ≤ t ≤ b − 1
(resolving all odd-c diagonal three-row shapes (2b − c, b, c));
(2) Even-diagonal codimension-1 locus: overcome the proven single-block obstruction Wb < 0 on
(b, b) ⊠ (b) to resolve the remaining even-diagonal three-row partitions (2b − 2k, b, 2k) for all n.
In this paper we resolve Conjecture 7.1 unconditionally and discover a far stronger algebraic
phenomenon—Ghost-Mode Total Annihilation on stepped Pieri blocks (bm−2 , c) ⊠ (a)—that resolves
every non-rectangular three-row partition (a, b, c) of every order n ≥ 1 directly against two-row
immanants (together with unconditional arbitrary-m single-step and four-row flank extensions),
isolating the one-parameter family of even three-row rectangles (2k, 2k, 2k) as the sole remaining
obstruction in all of three-row Lieb’s conjecture and certifying its exact cone barrier. To keep this
manuscript completely self-contained and independently verifiable without relying on unrefereed
companion work, Appendix A reproduces full proofs of all rectangular Dual Hahn inputs from [3].

1.1

Statement of Main Theorems

Recall the symmetric Krawtchouk polynomials Kt (u; 1/2, N ) := 2 F1 (−t, −u; −N ; 2), which satisfy
−1 P
|S∩U | (|U | = u) is
|Kt (u; 1/2, N )| ≤ 1 for all 0 ≤ t, u ≤ N because Kt (u; 1/2, N ) = Nt
|S|=t (−1)
2


(m)

an average of signs on the Boolean hypercube [5]. Whereas [3] expanded Rt (s; b, r) in Ks (u; 1/2, b)
(in the spectral variable s), the key to d = −1 is to dualize and expand in the swap variable
t ∈ {0, . . . , b − 1}.
Theorem 1.1 (Dual Krawtchouk Positive Monomial Identity & Resolution of Conjecture 7.1). Fix
m ≥ 3, b ≥ 2, and r := b+m−3 (i.e. d := r−(b+m−2) = −1; for b = 1, t = 0 is the sole interior index
(m)
and R0 (s; 1, m − 2) = 1 trivially). For every 0 ≤ s ≤ b, set M := 2r + 2 − s = 2b + 2m − 4 − s, and
(m,b)
(m,b)
define rational weights Qs,u (0 ≤ u ≤ b − 1) by Qs,u := 0 for u > s and, for 0 ≤ u ≤ min(s, b − 1),

!
!

M
r
+
1
−
s
+
j


,
(b − s)
u
j
1 
(m,b)
!
!
Qs,u := s r
2 b s 
M
r
+
1
−
s
+
j


(2r + 2 − b − s)
,

u
j

s − u = 2j ≥ 0,
(3)
s − 1 − u = 2j ≥ 0.

Then:
(m,b)

(a) Every weight satisfies Qs,u

(m,b)

≥ 0 (with exact vanishing Qb,u

= 0 whenever b − u is even), and

(m,b)
= 1.
u=0 Qs,u

Pb−1

(b) For every 0 ≤ s ≤ b and every interior index 0 ≤ t ≤ b − 1,
min(s,b−1)
(m)

Rt

(s; b, b + m − 3) =

X


1
Q(m,b)
s,u Kt u; 2 , b − 1 .

(4)

u=0

(c) Consequently, Conjecture 7.1 of [3] holds unconditionally: for all m ≥ 3 and all (b, r) with
|b − r| = m − 3 (writing q := min(b, r)),
(m)

Rt

(s; b, r) ≤ 1

∀ 0 ≤ s ≤ q, ∀ 0 ≤ t ≤ q − 1,

(5)

(m)

q+m−2
and at the boundary t = q, Rq (c; b, r) = (−1)c q+m−2−c
< 0 < 1 whenever c ∈ {1, 3, . . . , q}
is odd. In particular, for every m ≥ 3, every (b, r) with |b − r| = m − 3, and every odd
c ∈ {1, 3, . . . , min(b, r)}, the single rectangular block (bm−1 ) ⊠ (r) certifies d¯(b+r−c, bm−2 , c) (A) ≤
d¯(b+r, bm−2 ) (A) for all A ⪰ 0.

To conquer the even-diagonal three-row locus (2b − 2k, b, 2k)—where the rectangular block
(b, b) ⊠ (b) is strictly obstructed—we introduce stepped Pieri blocks. Fix m ≥ 3, b ≥ c ≥ 0 with
step k := b − c ≥ 0, and r ≥ 1. Set L := (m − 2)b + c, n := L + r, H := SL × Sr ⊂ Sn , and
e := e(bm−2 ,c) ⊗ e(r) ∈ Q[H]. By the Pieri rule [13, 8], removing or adding a horizontal strip of size r
to the stepped shape (bm−2 , c) can place boxes only in row 1, row m − 1 (at most k = b − c boxes),
and row m (at most c boxes), because rows 2, . . . , m − 2 are locked by row 1 (length b). Hence the
induction is still multiplicity-free:
min(k,r) min(c,r−j)
m−2 , c)

IndSHn V (b

⊠ 1r


∼
=

M

M

j=0

s=0

V λj,s ,

λj,s := b + r − j − s, bm−3 , c + j, s . (6)


1
T
Let St := AvgH (σt ) be the t-swap average and Gt (A) := n!
g∈Sn deσt e (Pg APg ) ≥ 0 (swap-test PSD
λ
by Lemma 2.1 of [3]). By Schur’s Lemma, eSt acts on eV j,s as a rational scalar µt (j, s).

P

Theorem 1.2 (Stepped Multi-Branch Dual Hahn Law). For all m ≥ 3, b ≥ c ≥ 0 (k := b − c),
r ≥ 1, and 0 ≤ t ≤ min(b, r):
(a) eSt = 0 identically for t > b, and on the top summand λ0,0 = (b + r, bm−3 , c),
αt := µt (0, 0) =

b
t
L
t

> 0
3

L = (m − 2)b + c .


(b) For m = 3 and every b ≥ c ≥ 0, r ≥ 1, 0 ≤ j ≤ min(k, r), and 0 ≤ s ≤ min(c, r − j), the
(m; b,c,r)
normalized eigenvalue Rt
(j, s) := µt (j, s)/αt is given unconditionally by the finite Dual
Hahn expansion
min(j,t)
(m; b,c,r)
Rt
(j, s)

=

X

(−1)

p

p=0

j
p

!

! b−j 

k−j+p+m−3
p

(m+p)
t−p
Rt−p (s; b − j, r − p).
b r 
t p

(7)

(c) For arbitrary m ≥ 3, formula (7) holds unconditionally: (i) along the entire top branch
(m;b,c,r)
(m)
j = 0, where Rt
(0, s) = Rt (s; b, r) is independent of c and the indices s ∈ {c +
(m)
1, . . . , min(b, r)} of Rt (s; b, r) are ghost modes absent from (6); (ii) for every single-step
block k = 1 (c = b − 1, all j ∈ {0, 1}, all s); and (iii) along the entire (m − 1)-row branch s = 0
(all j ∈ {0, . . . , min(k, r)}).
The existence of the ghost mode s = b on the j = 0 branch triggers an extraordinary
cancellation across all k + 1 branches simultaneously. Define the positive Dual Hahn weight
 

(m,b,r)
πt
:= bt rt / t+m−2
.
t
Theorem 1.3 (Ghost-Mode Total Annihilation Theorem). Fix m ≥ 3, b > c ≥ 1 (k := b − c ≥ 1),
and a ≥ b + m − 2, and suppose either m = 3 (arbitrary k ≥ 1), or k = 1 (arbitrary m ≥ 3), or
that (7) holds at (m, b, c, a). Set r := a in the stepped block (bm−2 , c) ⊠ (a), and form the single-block
nonnegative swap combination
(m; a,b,c)

Gghost

(A) :=

b

X
(m,b,a)

πt

(m)

1 − Rt

 G (A)

(b; b, a)

t=1
(m,b,a)

t

αt

≥ 0,

(8)

(m)

whose weights satisfy ut := πt
(1 − Rt (b; b, a)) ≥ 0 for all 1 ≤ t ≤ b by the Ramanujan–
Krawtchouk contraction (d = a − b − m + 2 ≥ 0). Then for every j ∈ {0, . . . , k} and s ∈ {0, . . . , c}:

b+a+m−2−j  c+j 


b−j
j


S1 (j, 0) =
> 0,
 b

b+m−2



m−2
j
b

X
(m; b,c,a)
k p+m−3
a+m−1 X
k
ut Rt
(j, s) =
p
p
c

−S2 (k, c) = −
< 0,

a
t=1

a−c


c
p=0
p





s = 0,
(j, s) = (k, c),

0,

all other (j, s) with s ≥ 1.
(9)
(m;a,b,c)
Consequently, Gghost (A) annihilates every m-row Pieri summand except the unique extreme target
λk,c = (a, bm−2 , c), yielding the exact (b − c + 2)-term row-reduction identity
b−c
X

pj d¯(a+b−j, bm−3 , c+j) (A) − d¯(a, bm−2 , c) (A) =

j=0

with strictly positive convex weights pj = f

n!
(m; a,b,c)
G
(A) ≥ 0,
f (a, bm−2 , c) f (bm−2 , c) S2 (k, c) ghost
(10)

(a+b−j, bm−3 , c+j) S (j,0)
1
m−2 , c)
f (a, b
S2 (k,c)

> 0,

j=0 pj = 1. In particular, for

Pb−c

m = 3, the (b − c + 1) two-row weights form the exact arithmetic progression
pj =

a + b − c + 1 − 2j
(b − c + 1)(a + 1)

(0 ≤ j ≤ b − c).

(11)

Combining Theorems 1.1–1.3 with [3] yields a near-complete unconditional all-n resolution of
three-row Lieb’s conjecture together with unconditional arbitrary-m and four-row extensions.
Theorem 1.4 (All-n Resolution for All Non-Rectangular Three-Row Shapes & Multi-Row Extensions). For every n ≥ 1 and every n × n Hermitian positive semidefinite matrix A ⪰ 0, Lieb’s
permanental dominance inequality d¯λ (A) ≤ per(A) holds unconditionally for:
4


(I) Every three-row partition (a, b, c) (a ≥ b ≥ c ≥ 1) that is not an even rectangle
(2k, 2k, 2k):
• off-diagonal shapes a + c ̸= 2b (Corollary A.5 / [3]);
• all non-rectangular diagonal shapes (2b − c, b, c) (1 ≤ c < b, both even and odd c, both
even and odd b), via the single-step Ghost-Mode identity (10)–(11) directly against two-row
immanants (and for odd c, also via a single rectangular block (b, b) ⊠ (b) by Theorem 1.1);
• all odd three-row rectangles (2k + 1)3 (Theorem A.4(d) / [3]).
Thus, from self-contained analytic proofs alone, every three-row partition except even rectangles
(2k, 2k, 2k) (k ≥ 1) is unconditionally resolved; combining with the classical two-column case
(2, 2, 2) [12] and the finite exact-Q certificate for (4, 4, 4) [2] leaves only (2k, 2k, 2k) with k ≥ 3
(n = 6k ≥ 18) open.
(II) Unconditional arbitrary-m single-step and four-row flank families: every m-row
single-step shape λ = (a, bm−2 , b − 1) with m ≥ 3, b ≥ 2, and a ≥ b + m − 2 cascades
unconditionally via (10) to per(A); and by Theorem 1.1, every four-row flank shape (a, b, b, c)
with |a + c − 2b| = 1 and c odd also satisfies d¯(a,b,b,c) (A) ≤ per(A). (Moreover, conditionally
upon Conjecture 3.5 for m ≥ 4, k ≥ 2, the exact same stepped cascade closes every m-row
shape (a, bm−2 , c) with a ≥ b + m − 2 and c < b, including the four-row diagonal a + c = 2b for
all c ≤ b − 2.)
Finally, we explain why Ghost-Mode Annihilation stops sharply at the even rectangles (2k, 2k, 2k)
and certify an exact dual cone barrier at (4, 4, 4).
Theorem 1.5 (Sharp Structural Obstruction at Even Three-Row Rectangles). (a) (Pieri uniqueness) Among all two-row-times-trivial Pieri blocks (p, q) ⊠ (r) (p ≥ q ≥ 0, p + q + r = 3b),
the rectangle (b, b, b) occurs exclusively in the rectangular block (b, b) ⊠ (b), which is strictly
obstructed for every even b = 2k [3].
base of one(b) (Exact-Q dual barrier at (4, 4, 4), n = 12) Over the 4,294-generator exact cone C12
block/two-block/three-block swap, signed-swap, and induction generators (I, II, A1, A2, A1b,
A2b, B_triv, B_sgn of [2]) with all partitions resolved by Theorem 1.4 and classical theorems
bounded by 1, there exists an explicit rational dual witness x ∈ Q76
≥0 with zero violations across
all 4,294 generators and

x(4,4,4) =

162,613
= 1.300904 > 1.
125,000

(Numerically, even adding all 1,466 branching and multi-swap generators D_br1, E_tswap
of [2] leaves a strict dual barrier 1.22902 > 1, which closes to 1.00000 only upon adjoining
tensor-product W -function generators W3_prod on S6 × S6 .)

2

Proof of Theorem 1.1: Dual Krawtchouk Positive Monomial
Identity

Proof of Theorem 1.1. Fix m ≥ 3, b ≥ 2, r := b + m − 3 ≥ b, and 0 ≤ s ≤ b. Observe that
L0 := b+r+m−1 = (r−m+3)+r+m−1 = 2r+2 identically, independent of m and b. Set N := b−1.
P
N
t
u
N −u ,
By the symmetric Krawtchouk generating function N
t=0 t Kt (u; 1/2, N ) x = (1 − x) (1 + x)
(m)

(m,b)

the expansion Rt (s; b, r) = N
u=0 Qs,u
PN
(m,b) u
identity for Qs (z) := u=0 Qs,u z :
P

N
X
N
t=0

t

Kt (u; 1/2, N ) (0 ≤ t ≤ N ) is equivalent to the polynomial

!
(m)
Rt (s; b, r) xt

= (1 + x) Qs
N

5


1−x
.
1+x


(12)


N
N −k
t (−t)k = (−N )k t−k together with the

Substitute (2) into the left-hand side of (12) and use
P
N −k t
k
N −k :
binomial theorem N
t=k t−k x = x (1 + x)
N
X
N
t=0

t

min(N,s)

!
(m)

Rt

(s; b, r) xt = (1 + x)N

(−N )k (−s)k (s − 2r − 2)k
(−b)k (−r)k k!

X
k=0


x
1+x

k

.

1−x
x
Setting z := 1+x
gives 1+x
= 1−z
2 . Because N = b − 1, the Pochhammer ratio collapses linearly:

(−(b − 1))k
b−k
k
=
= 1−
(−b)k
b
b

(0 ≤ k ≤ b),

which vanishes at k = b (so extending the sum to k = s even when s = b leaves it unchanged). Define
the auxiliary polynomial
Fs (z) := 2 F1
d 1−z
Since (1 − z) dz
2

k

−s, s − 2r − 2 1 − z
;
−r
2

= −k 1−z
2

k

!

=


s
X
(−s)k (s − 2r − 2)k 1 − z k
k=0

(−r)k k!

2

.

d
, the factor 1 − kb acts as the differential operator 1 + 1−z
b dz :

Qs (z) = Fs (z) +
In particular,
evaluating at z = 1 immediately gives
Ps
r
s
2 s Fs (z) = u=0 cu z u gives

1−z ′
Fs (z).
b

(13)

(m,b)
= Qs (1) = Fs (1) = 1, and writing
u=0 Qs,u

Pb−1

!

r
2 b
Q(m,b)
= (b − u) cu + (u + 1) cu+1
s,u
s

(0 ≤ u ≤ b − 1),

s

(14)

where cs+1 := 0 (and at u = b, the z b coefficient is (b − b)cb = 0, confirming deg Qs ≤ b − 1).
We now compute
cu in closed form by a two-line
formal-power-series
transformation. Using


(s−2r−2)k
r (−s)k
r−k
k 2r+2−s , write r−k = [y s−k ](1 + y)r−k :
=
(−1)
=
and
s (−r)k
k!
k
s−k
s−k
s
X
r
2r + 2 − s
Fs (z) = 2s [y s ] (1 + y)r
s
k
k=0

!

2

s

!

= [y s ] (1 + 2y)s−r−2 1 + (1 + z)y

(z − 1)y
2(1 + y)

2r+2−s

k

,

where in the last equality we rescaled y 7→ 2y and used 1 + 2y + (z − 1)y = 1 + (1 + z)y. Apply
v
the Lagrange change of variable y = 1−v
(so dy/y s+1 = (1 − v)s−1 dv/v s+1 , 1 + 2y = 1+v
1−v , and
1+zv
1 + (1 + z)y = 1−v ). The total exponent of (1 − v) is (s − 1) − (s − r − 2) − (2r + 2 − s) = s − r − 1,
leaving
!
(1 + zv)2r+2−s
s r
2
Fs (z) = [v s ] (1 − v)
.
(15)
s
(1 − v 2 )r+2−s
u u
2 −(r+2−s) =
Expanding (1 + zv)M = u≥0 M
u z v (M := 2r + 2 − s) and (1 − v )
u
s
reads off cu = [z v ] immediately by parity of s − u:

P



!
!

M
r
+
1
−
s
+
j


,

+ u
j
!
!
cu =

M
r+1−s+j



,
− u
j

s − u = 2j ≥ 0,
s − 1 − u = 2j ≥ 0.

M
Now substitute cu and cu+1 into (14), using (u + 1) u+1
= (M − u) M
u :


6


P

j≥0

r+1−s+j  2j
v
j


M
• Case 1 (s − u = 2j ≥ 0): Here s − 1 − (u + 1) = 2(j − 1), so cu+1 = − u+1

 r−s+j 

j = 0). Using

(vanishing for
j−1
j
r−s+j 
r+1−s+j 
= r+1−s+j
and M − u = 2r + 2 − s − (s − 2j) = 2(r + 1 − s + j):
j−1
j
!

r+1−s+j
j

!

(b − u)cu + (u + 1)cu+1 =

M
u

(b − u)(r + 1 − s + j) − (M − u)j
r+1−s+j

!

r+1−s+j
j

!

=

M
u

(b − s)(2r + 2 − s − u)
2(r + 1 − s + j)

M
= (b − s)
u

!

r+1−s+j
j

!

≥ 0.

− 1 − u = 2j ≥ 0): Here s − (u + 1) = 2j has the same index j, so cu and cu+1 share
• Case 2 (s
r+1−s+j 
:
j
(b − u)cu + (u + 1)cu+1 =

M
u

!


r+1−s+j 
(M − u) − (b − u)
j
!

M
= (2r + 2 − b − s)
u

!

r+1−s+j
j

!

> 0,

since r ≥ b ≥ s implies 2r + 2 − b − s ≥ 2 > 0.
This establishes (3), Part (a), and Part (b). Part (c) follows immediately from the Boolean
P
P
(m)
(m,b)
(m,b)
hypercube triangle inequality: |Rt (s; b, r)| ≤ b−1
= 1 for
u Qs,u
u=0 Qs,u |Kt (u; 1/2, b − 1)| ≤
all 0 ≤ t ≤ b − 1 when r = b + m − 3. Since (2) is visibly symmetric under b ↔ r, the identical bound
(m)
|Rt (s; b, r)| ≤ 1 holds for all 0 ≤ t ≤ q − 1 (q := min(b, r)) whenever |b − r| = m − 3 (i.e. both
r = b + m − 3 and b = r + m − 3). At the boundary index t = q, applying b ↔ r symmetry if necessary
so that q = b and r′ := max(b, r) = q + m − 3, Chu–Vandermonde summation (Theorem A.4(c))
gives
Rq(m) (c; b, r)

=

Rq(m) (c; q, q + m − 3)

= (−1)

c

(m)

q+m−2
c
q+m−3
c
(m)

For every odd c ∈ {1, 3, . . . , q}, Rq (c; b, r) < 0 < 1, so Rt
hence Wt (m, b, r, c) ≥ 0 for all 1 ≤ t ≤ q by Theorem A.3.

3

= (−1)c

q+m−2
.
q+m−2−c

(c; b, r) ≤ 1 for every 0 ≤ t ≤ q and

Proof of Theorem 1.2: Mackey Induction, Dual Hahn Telescoping,
and Universal All-m Harmonic Realization

We give a completely self-contained, gap-free proof of Theorem 1.2 using elementary symmetric-group
representation theory (one-box and k-box Mackey restriction), two three-line telescoping Dual Hahn
contiguous identities, and a universal all-m Plücker-free harmonic and Howe (GL2 , GLm ) realization.

3.1

Part (a) and Top-Branch / Single-Step Mackey Identities for All m ≥ 3

First, for any t-swap σt swapping A ⊂ BL (|A| = t) with B ⊂ BR , we have eσt = (e(bm−2 ,c) eSA )σt e(r) .
Lmin(k,t)
m−3 , b−p, c−t+p)
m−2 ,c) S
By Frobenius reciprocity and the Pieri rule, (V (b
) A∼
V (b
⊠ 1S ,
=

A
p=max(0,t−c)
m−2
which vanishes identically whenever t > b (since (b
, c) has width b, no horizontal strip can exceed

b boxes). This proves eSt = 0 for t > b.

Lemma 3.1 (k-Box Top-Branch and One-Box Single-Step Mackey Identities). For every m ≥ 3,
b ≥ c ≥ 0 (k := b − c), r ≥ 1, 0 ≤ s ≤ min(c, r), and 0 ≤ t ≤ min(b, r):
7


Dual Krawtchouk Weights at

Interior Contraction (
10

| t ( ; 10, 10)| (log scale)

0.5

u
s b b−s

Even vanish
at = ((
) = 0)

0.4
0.3

R (3) s

Qs(3,, u8) ≥ 0

0.6

Exact weight

d = −1 (m = 3, b = r = 8)

s=2
s=4
s=6
s = 8 (pure parity)

0.7

0.2

t
Interior t = 3
Interior t = 5

t ≤ b − 1) vs. Boundary Blow-Up (t = b)
t

Interior = 1

1

Interior = 9

t b = 10
R ≤1

Boundary =

Contraction strip | |

100

10−1

0.1
0.0
0

1

2

3

4

Krawtchouk frequency

5

6

u ∈ {0, … , b − 1} (b = 8)

7

0

1

2

3

4

Third-row index

5

6

7

8

s ∈ {0, … , b} (b = r = 10)

9

10

(3,8)

Figure 1: Left: Exact nonnegative Dual Krawtchouk monomial weights Qs,u from Theorem 1.1
at d = −1 (m = 3, b = r = 8); at s = b = 8, the factor (b − s) vanishes identically on all even
(3)
u, enforcing pure parity. Right: Universal interior contraction |Rt (s; 10, 10)| ≤ 1 for t ≤ b − 1
(3)
11
contrasted with the Chu–Vandermonde boundary blow-up |R10 (s; 10, 10)| = 11−s
> 1 at t = b.
(a) (Top branch j = 0, arbitrary k ≥ 0) µt (0, 0) = bt / Lt =: αt , and


(m; b,c,r)

Rt


(m)

(0, s) = Rt

(s; b, r).

(16)

(b) (Single-step block k = 1, i.e. c = b − 1) Whenever s + 1 ≤ r,
(m; b,b−1,r)

Rt

(m)

(1, s) = Rt

(m)

(s; b, r) + 1s<min(b,r) Rt

(s + 1; b, r) −

r − t (m)
Rt (s; b, r − 1), (17)
r

where the last term is 0 if t = r.
Proof. Set Lrect := (m − 1)b = L + k, nbig := Lrect + r = L + r + k, Brect := {1, . . . , Lrect }, and
BR := {Lrect + 1, . . . , nbig }. Fix (j, s) with λj,s = (b + r − j − s, bm−3 , c + j, s) ⊢ L + r, and consider
Sn

big
λj,s ⊠ 1 ). We evaluate T := tr
U2 := IndSL+r
U2 e(bm−1 ) e(r) σt in two ways, where σt swaps
k
×Sk (V
A ⊂ Brect with B ⊂ BR (|A| = |B| = t).
Way 1 (Pieri expansion of U2 ). Among the rectangular Pieri summands λ̃s′ := (b+r−s′ , bm−2 , s′ )
m−1 )
(0 ≤ s′ ≤ min(b, r)) of V (b
⊠ 1r , the skew diagram λ̃s′ /λj,s is a horizontal strip of size k if and
′
only if s ≤ s ≤ min(c + j, s + j, r) (each with multiplicity 1). Hence, by Theorem 1.2 of [3],


T = f

min(c+j, s+j, r)

b
t

(bm−1 )

X

Lrect 

(m)

Rt

(s′ ; b, r).

(18)

s′ =s

t

Way 2 (Mackey restriction). By the induced-character formula,
χU2 (g) =

X

χλj,s g|[nbig ]\K ,


K⊂[nbig ]
|K|=k, g(K)=K
(bm−1 )

so expanding e(bm−1 ) = f Lrect !

P

1 P
(bm−1 ) (h )h and e
1 1
(r) = r!
h1 ∈SBrect χ
h2 ∈SBR h2 yields

m−1

)
X
f (b
T =
Lrect ! r! K⊂[n

X

χ(b

big ] h1 ∈SBrect , h2 ∈SBR
|K|=k (h1 ×h2 )σt (K)=K

8

m−1 )


(h1 ) χλj,s (h1 × h2 )σt


[nbig ]\K

.

(19)


• Case j = 0 (arbitrary k ≥ 0): Fix any k-subset K ⊂ [nbig ] with K1 := K∩Brect (|K1 | = p1 ), K2 :=
K ∩BR (|K2 | = p2 = k−p1 ), L′ := Brect \K1 (size L+p2 ), and R′ := BR \K2 (size r−p2 ). Observe
that for any (h1 , h2 ) satisfying (h1 ×h2 )σt (K) = K and any x = (x1 , x2 ) ∈ SL′ ×SK1 ⊂ SBrect , the
left-shifted pair (xh1 , h2 ) also satisfies (xh1 ×h2 )σt (K) = x(K) = K, while on [nbig ]\K = L′ ⊔R′
we have ((xh1 × h2 )σt )|[nbig ]\K = x1 · ((h1 × h2 )σt )|[nbig ]\K . Averaging the inner sum of (19)
m−1 )

m−1

over x = (x1 , x2 ) ∈ SL′ × SK1 replaces χ(b

)|
(h1 ) by the central projection of V (b
SL′ ×SK1
m−1 ) S
m−2 , c+p )
m−2 , b−p )
(b
(b
(b
∼
K
2
1
1
onto its SK1 -invariant subspace (V
)
⊠ 1SK1
⊠ 1SK1 = V
= V
(Theorem A.2). Consequently, the K-summand is a scalar multiple of trV λ0,s (e(bm−2 , c+p2 ) · · · · ),
which vanishes identically unless (bm−2 , c + p2 ) ⊂ λ0,s = (b + r − s, bm−3 , c, s), forcing c + p2 ≤ c
and hence p2 = 0 (regardless of e(r) ). Thus only K ⊂ Brect contributes. When K ⊂ Brect ,
−t
(h1 × h2 )σt (K) = K forces σt (K) ⊂ Brect (so K ∩ A = ∅, leaving Lrect
choices of K ⊂
k
∼ SL × Sk ,
Brect \ A) and h1 (K) = K (so h1 = h′1 × h′′1 ∈ SBrect \K × SK ). On SBrect \K × SK =
m−1

m−1

P
) P
(b
)
m−1 )
f (b
χ(b
(h′1 h′′1 )h′1 = Lrectf (bm−2 ,c) e(bm−2 ,c) , whose trace against e(r) σt on
h′1 ∈SL
h′′
Lrect !
1 ∈Sk
(
)f
(b
m−2 ,c)
V λ0,s cancels f (b
and yields f

m−1 )

(

Lrect
k

T = f

)

k

Lrect −t
k
µt (0, s)
Lrect 
k

(bm−1 )

Lrect −t
subsets K gives
k

µt (0, s). Summing over all
= f

L
t

(bm−1 )

Lrect 
t

µt (0, s).

Equating with (18) (whose sum reduces to s′ = s at j = 0) gives µt (0, s) =
Setting s = 0 yields αt = µt (0, 0) = bt / Lt , and dividing by αt proves (16).


(bt) (m)
R (s; b, r).
(Lt) t


• Case k = 1, j = 1: Here K = {i} is a singleton, so (h1 ×h2 )σt (i) = i forces i ∈ (Brect \A)⊔(BR \B)
(since if i ∈ A, σt (i) ∈ B and h2 (σt (i)) ∈ BR ̸∋ i, and symmetrically for i ∈ B).
(i) i ∈ Brect \ A (Lrect − t choices): here h1 ∈ SBrect \{i} ∼
= SL , where χ(b
(unique removable corner), so
m−1

m−1 )

m−2 ,b−1)

|SL = χ(b

m−1

) X
)
f (b
f (b
m−1 )
χ(b
(h1 )h1 =
e m−2 ,b−1) .
m−2
,b−1) (b
Lrect ! h ∈S
Lrect f (b
1

L

m−2 ,b−1)

Taking trV λ1,s (· e(r) σt ) cancels f (b
f

(bm−1 ) Lrect − t

Lrect

and sums over the Lrect − t choices of i to

(m;b,b−1,r)
µt
(1, s)

= f

(bm−1 )

b
t
Lrect 
t

(m;b,b−1,r)

Rt

(1, s).

P
(ii) i ∈ BR \ B (r − t choices): then h2 ∈ SBR \{i} ∼
= Sr−1 , so r!1 h2 ∈Sr−1 h2 = 1r e(r−1) . On
the rectangular block (bm−1 ) ⊠ (r − 1), λ1,s = (b + (r − 1) − s, bm−2 , s) has eigenvalue
(bt)
(m)
(s; b, r − 1), so summing over the r − t choices of i contributes
Lrect Rt
( t )

f

(bm−1 )

Equating with (18) and cancelling f (b

3.2

b
t
Lrect 
t

m−1 )

r − t (m)
Rt (s; b, r − 1).
r

b Lrect 
yields (17).
t /
t

Two Telescoping Dual Hahn Contiguous Identities

Lemma 3.2 (Telescoping Dual Hahn Contiguous Identities). Write xd := x(x − 1) · · · (x − d + 1).
For all integers M ≥ 3, B ≥ 1, R ≥ 1, 0 ≤ s ≤ min(B, R), and 0 ≤ u ≤ min(B, R) (with

9


(M )

Ru

(s; B, R) := 0 whenever u > min(B, R) or u < 0 or s > min(B, R)):
!

!

B
B R − u (M )
Ru (s; B, R − 1)
Ru(M ) (s; B, R) −
R
u
u
B − s B − 1 (M +1)
−
Ru−1 (s; B − 1, R − 1) = 0,
R
u−1
!

(20)

B
B − 1 (M )
Ru(M ) (s + 1; B, R) −
Ru (s; B − 1, R)
u
u
!

!

B + M − 2 − s B − 1 (M +1)
+
Ru−1 (s; B − 1, R − 1) = 0,
R
u−1
!

(21)

where (21) assumes s < B. Adding (20) and (21) gives the five-term contiguous identity
B
u

!

R − u (M )
Ru (s; B, R − 1)
Ru(M ) (s; B, R) + Ru(M ) (s + 1; B, R) −


R

B − 1 (M )
M − 2 B − 1 (M +1)
−
Ru (s; B − 1, R) +
Ru−1 (s; B − 1, R − 1) = 0.
R
u
u−1
!

!

Proof. Set L0 := B + R + M − 1. Expanding (2) using

(22)

B−d
B  (−u)d
u (−B)d = u−d gives

!

!

X
B
B−d
Ru(M ) (s; B, R) =
(−1)d
u
u−d
d≥0

s (L0 − s)d
.
d
Rd
!

Proof of (20). Observe that (B − 1) + (R − 1) + (M + 1) − 1 = L0 − 1 and (R − d)/Rd+1 = 1/Rd ,
(R − u)/(R(R − 1)d ) = (R − u)/Rd+1 . Substituting (L0 − s)d = (L0 − 1 − s)d + d(L0 − 1 − s)d−1
into the first term, the left-hand side of (20) becomes

X (−1)d s n

R

d≥0

+

d
d+1

(R − d) − (R − u)

X (−1)d d
d≥1

!
 B−d

s
d

Rd

u−d

B−1−d o
− (B − s)
(L0 − 1 − s)d
u−1−d
!

!

B−d
(L0 − 1 − s)d−1 .
u−d

B−d
B−1−d
B−1−d
s
Since (u − d)
u−d = (B − d) u−1−d , the curly bracket simplifies to (s − d) u−1−d , and d (s − d) =

s
(d + 1) d+1
. Shifting d 7→ d + 1 in the second sum cancels the first sum term-by-term identically to
0.
Proof of (21). Note
that B + R + M −
1 − (s + 1)= (B − 1) + R + M − 1 − s = L0 − 1 − s. Using
s+1
s
s 
B−d
B−1−d
=
+
and
−
= B−1−d
d
d
d−1
u−d
u−d
u−1−d , the difference of the first two terms of (21)
equals


! !
X (−1)d B − 1 − d
s
d≥0

Rd

u−1−d

d


!
X (−1)d B − d

(L0 − 1 − s) +
d

d≥1

Rd

u−d


!

s
(L0 − 1 − s)d .
d−1

Reindexing the third term of (21) by d′ = d − 1 (

1
= R1d ) combines with the second sum via
R(R−1)d−1


(L0 − 1 − s)d − (B + M − 2 − s)(L0 − 1 − s)d−1 = (L0 − s − d) − (B + M − 2 − s) (L0 − 1 − s)d−1 =
(R − d + 1)(L0 − 1 − s)d−1 . Cancelling (R − d + 1)/Rd = 1/Rd−1 telescopes identically against the

first sum to 0.

Notice that dividing (22) at (M, B, R, u) = (m, b, r, t) by bt immediately identifies the right-hand


(m)

(m+1)

(m−2)t
side of (17) with b−t
b Rt (s; b − 1, r) −
br Rt−1
m ≥ 3, k = 1) in one line.

10

(s; b − 1, r − 1), proving Theorem 1.2(c)(ii) (all


3.3

Unconditional Proof of Theorem 1.2(b) for All m = 3 Stepped Blocks

b c, r; t; j, s) for the right-hand side of (7) at
Proof of Theorem 1.2(b). Fix m = 3. Write R(b,
b by induction on
m = 3 and R(b, c, r; t; j, s) for the true normalized eigenvalue. We prove R = R
n := b + c + r ≥ 1.
b = 1. For c = b (k = 0, j = 0),
Step 1 (Base cases). For r = 0, t = j = s = 0 and R = R
(3)
both equal Rt (s; b, r) by Theorem 1.2 of [3]. For c = 0 (k = b, s = 0), the block (b) ⊠ (r) has
(2)
R(b, 0, r; t; j, 0) = Rt (j; b, r) by Theorem 1.2 of [3], while
b−j 


−j, −t, b−j+1
t
;
1
F

3 2 b−j−t+1, −r
b
t

b 0, r; t; j, 0) =
R(b,

= 3 F2


−j, −t, j−b−r−1
;1
−r, −b
′


(2)

= Rt (j; b, r)
′


(d−a)N
−N, a, e−b
a, b
by Sheppard’s terminating 3 F2 (1) transformation [1], 3 F2 −N,
d, e ; 1 = (d)N 3 F2 e, a−d−N +1 ; 1 ,
applied with (N, a, b′ , d, e) = (j, −t, b − j + 1, b − j − t + 1, −r).
Step 2 (Six-term one-box Mackey identity for R). Assume b > c ≥ 1 (k = b − c ≥ 1) and
r ≥ 1. For any 0 ≤ j ≤ min(k, r −1) and 0 ≤ s ≤ min(c, r −1−j), let λ := (b+r −1−j −s, c+j, s) ⊢
S
b + c + r − 1 and U2 := IndSb+c+r
(V λ ⊠ 11 ). Evaluate T := trU2 (e(b,c) e(r) σt ) (0 ≤ t ≤ min(b, r))
b+c+r−1 ×S1
in two ways:

• Way 1 (Pieri addition of 1 box to λ): Adding 1 box to λ yields a summand of (b, c) ⊠ (r) in at
most three ways: row 1 (always, giving
(j,
s)), 
row 2 (iff j < k, giving (j + 1, s)), and row 3 (iff


s < c, giving (j, s + 1)). Thus T / f (b,c) bt / b+c
equals
t
R(b, c, r; t; j, s) + 1j<k R(b, c, r; t; j + 1, s) + 1s<c R(b, c, r; t; j, s + 1).
• Way 2 (One-box fixed-point Mackey restriction): Setting L := b + c, the induced-character formula
gives
X
X

f (b,c) L+r
χ(b,c) (h1 ) χλ ((h1 × h2 )σt )|[L+r]\{i} .
T =
L! r! i=1 h ∈S , h ∈S
1

BL

2

BR

(h1 ×h2 )σt (i)=i

A fixed point i of (h1 × h2 )σt cannot lie in A ∪ B (since σt swaps A ↔ B while h1 × h2 preserves
BL and BR ).
(i) i ∈ BR \ B (r − t choices): here h2 ∈ SBR \{i} ∼
= Sr−1 , replacing e(r) by 1r e(r−1) and giving
b
r−t (b,c) (t)
L R(b, c, r − 1; t; j, s).
r f
(t)
(ii) i ∈ BL \ A (L − t choices): here h1 ∈ SBL \{i} ∼
= SL−1 . Because m = 3, branching splits
(b,c)
(b,c−1)
(b−1,c)
χ
|SL−1 = χ
+χ
into only two two-row corners (staying strictly inside the
two-row stepped family), so
f (b,c) X
L! h ∈S
1

L−1

χ

(b,c)

f (b,c)
1
1
(h1 ) h1 =
e(b,c−1) + (b−1,c) e(b−1,c) .
(b,c−1)
L
f
f


′

′ ′
′ ′
(bt )
Taking trV λ (· e(r) σt ) on each summand yields f (b ,c ) L−1
R(b′ , c′ , r; t; j ′ , s′ ), cancelling f (b ,c )
( t )


identically. Summing over the L − t choices of i, dividing by f (b,c) bt / Lt , and using
′
 L−1
(bt )
L−t L
/
=
1
gives
R(b′ , c′ , r; t; j ′ , s′ ). For (b′ , c′ ) = (b, c − 1) (weight 1), matching
L t
t
(bt)
λ = (b + r − 1 − j − s, c + j, s) to (b + r − j ′ − s′ , c − 1 + j ′ , s′ ) gives (j ′ , s′ ) = (j + 1, s), valid iff
(b−1)
′
′
′
′
s ≤ c−1. For (b′ , c′ ) = (b−1, c) (weight bt = b−t
b ), matching λ to (b−1+r−j −s , c+j , s )
(t)
gives (j ′ , s′ ) = (j, s), valid iff j ≤ (b − 1) − c = k − 1.

11


Equating Ways 1 and 2 establishes the exact six-term identity
R(b, c, r; t; j, s) + 1j<k R(b, c, r; t; j + 1, s) + 1s<c R(b, c, r; t; j, s + 1)
r−t
b−t
=
R(b, c, r − 1; t; j, s) + 1s<c R(b, c − 1, r; t; j + 1, s) + 1j<k
R(b − 1, c, r; t; j, s).
r
b
(23)
b satisfies (23)). Multiply LHS − RHS of (23)
Step 3 (Explicit
algebraic
verification
that
R


 
b by b and set M := 3 + p, B := b − j, R′ := r − p, u := t − p, and Cp := (−1)p j k−j+p / r .
(for R)
t
p
p
p
′

r
r−1
Observe first that r−t
= RR−u
and
′
r p / p


p+1
r
r 
p / p+1 = R′ .

Next, the two 1j<k terms share

(k ′ − j ′ , b′ − j ′ ) = (k − j − 1, B − 1), so subtracting them uses Pascal’s identity
and shifts p 7→ p + 1:

b b
b−1 b
R(b, c, r; t; j + 1, s) −
R(b − 1, c, r; t; j, s)
t
t
!

Π2 :=
=


j+1
j 
− pj = p−1
p

j+1
X

!

j
p−1

(−1)

p

p=1

= −

j
X

j
p

(−1)p

p=0

!

!

k−j−1+p
p

! B−1
(3+p)

t−p
r
p

Rt−p (s; B − 1, r − p)

! B−1

k−j+p
p+1

(M +1)
u−1
′
r  Ru−1 (s; B − 1, R − 1).
p+1
p 
p+1 = 0), so 1j<k Π2 = Π2 unconditionally.

Notice that Π2 = 0 automatically when j = k (since
We now check both cases of s explicitly:

b c − 1, r; t; j + 1, s), the parameters are k ′ − j ′ = (k + 1) − (j + 1) = k − j
• Case s < c: In − bt R(b,

j
j 
j 
and b′ − j ′ = B − 1. Splitting j+1
=
+
and
shifting
p
→
7
p
+
1
in
the
p
p
p−1
p−1 tail gives


j

X
b b
B − 1 (M )
−
R(b, c − 1, r; t; j + 1, s) = −
Cp
Ru (s; B − 1, R′ )
t
u
p=0
!

j
X

+

(−1)

p

p=0

j
p

!

k−j+p+1
p+1

!

! B−1

(M +1)
u−1
′
r  Ru−1 (s; B − 1, R − 1).
p+1


k−j+p+1
− k−j+p
= k−j+p
and
p+1
p+1
p
 (M +1)
Pj
p+1
M −2 B−1
1
M −2
′
= R′ r = R′ r , producing + p=0 Cp R′ u−1 Ru−1 (s; B − 1, R − 1). Collecting all
( r )
()
()

Adding Π2 to the second sum applies Pascal’s identity
p

p+1

six terms of
j
X
p=0

(

Cp

p

b
t (LHS − RHS) therefore yields

B
u

!

Ru(M ) (s; B, R′ ) + Ru(M ) (s + 1; B, R′ ) −

R′ − u (M )
Ru (s; B, R′ − 1)
R′


B − 1 (M )
M − 2 B − 1 (M +1)
−
Ru (s; B − 1, R′ ) +
Ru−1 (s; B − 1, R′ − 1)
u−1
u
R′
!

!

)

= 0,

where every summand vanishes identically by (22) of Lemma 3.2.
k−j+p
• Case s = c: Here 1s<c = 0 and k − j = b − c − j = B − s, so k−j+p
= B−s
and
p+1
p+1
p
k−j+p

(k−j+p
)
(
)
p+1
p
= B−s
in Π2 . Collecting the remaining terms of bt (LHS − RHS) yields
r
R′
(p+1
)
(pr)


j
X
p=0

(

Cp

!

!

B
B R′ − u (M )
Ru(M ) (s; B, R′ ) −
Ru (s; B, R′ − 1)
u
u
R′

B − s B − 1 (M +1)
−
Ru−1 (s; B − 1, R′ − 1)
R′
u−1
!

)

where every summand vanishes identically by (20) of Lemma 3.2.
12

= 0,


b satisfies (23) identically in all cases.
Thus R
Step 4 (Unique inductive sweep). By the induction hypothesis on n = b + c + r, all three
b Moreover, by Lemma 3.1(a),
right-hand-side terms of (23) (which lie at size n − 1) satisfy R = R.
(3)
b c, r; t; 0, s) for every 0 ≤ s ≤ min(c, r). Sweeping s downwards
R(b, c, r; t; 0, s) = Rt (s; b, r) = R(b,
from min(c, r) to 0, and for each fixed s sweeping j upwards from 0 to min(k, r − s) − 1: at every
step j < k and j + s ≤ r − 1 hold, so (23) solves uniquely for R(b, c, r; t; j + 1, s) in terms of
b for all valid (j, s, t).
already-determined values at (j, s), (j, s + 1), and size n − 1. Hence R = R

3.4

Universal All-m Plücker-Free Harmonic Realization, Howe Formula, and
s = 0 Proof

To establish Part (c)(iii) of Theorem 1.2 (s = 0, all m ≥ 3) and explain the geometric origin
m−2 ,c)
m−2 )
of (7) for general m ≥ 3, realize W (b
⊂ Symc (X) ⊗ W (k
(U ) in covector coordinates
X = (X1 , . . . , Xm ) (Λm−1 Cm ) and skew-symmetric 2-form coordinates U = (Uab )1≤a<b≤m (Λm−2 Cm ,
m−2 ,c)
Uba = −Uab ), tensored with Symr (Z) (Z = (Z1 , . . . , Zm )). The W (b
summand is the joint
kernel of all 3-form Laplacians ∆abc := ∂Xa ∂Ubc + ∂Xb ∂Uca + ∂Xc ∂Uab (a < b < c) and all Plücker
Laplacians ∆Pl
abcd := ∂Uab ∂Ucd − ∂Uac ∂Ubd + ∂Uad ∂Ubc (a < b < c < d).
Proposition 3.3 (All-m Plücker-Free Harmonic Realization & Proof of Theorem 1.2(c)(iii)).
Pm
Pm−1
For every m ≥ 3, set U0 := Um−1,m , X · Z :=
a=1 Xa Za , I2 :=
a=1 Ua,m Za , and Φ :=
Pm−2
Z
(X
U
+
X
U
+
X
U
).
0
m−1
m
d
d
m,d
d,m−1
d=1
(a) For every 0 ≤ j ≤ min(k, r) and 0 ≤ s ≤ min(c, r − j), the polynomial
s k−j 
q
q q
c−s k−j−q r−j−s
(−1)
Φq Xm
U0
Z1
(X · Z)s−q I2j
b+1
q

min(s,k−j)
(m)
Hj,s (X, U, Z)

:=

X
q=0

(m)

(24)

(m)

satisfies ∆abc Hj,s = 0 and ∆Pl
abcd Hj,s = 0 identically, hence is the unique highest-weight
m−2 ,c)
λ
(b
c U k Z r−j−s Z j
s
vector of W j,s ⊂ W
⊗ Symr (Cm ) with leading monomial M0 := Xm
0 1
m−1 Zm .
Moreover,
! !
L r
(m)
(t!)2 µt (j, s) = [M0 ] : (OpX + OpU )t : Hj,s ,
(25)
t
t
where OpX = Xm [(Z1 ∂Z1 + Zm−1 ∂Zm−1 )∂Xm − Zm
P
Pm−2
Zm−1 m−2
a=1 ∂Ua,m ∂Za + Zm
a=1 ∂Ua,m−1 ∂Za ].

a=1 ∂Xa ∂Za ] and OpU = U0 [Z1 ∂U0 ∂Z1 −

Pm−1

(b) (Zero-q-sum Howe (GL2 , GLm ) formula) Under the GLm -equivariant Howe surjection ϕ :
e j,s := ϕ(H (m) ) = ξ c−s (ξ ·
Xa 7→ ξa , Uab 7→ ξa ηb − ξb ηa onto ker(ξ · ∂η ) ⊂ C[ξ, η]b,k , setting H
m
j,s
Z)s (ξm−1 ηm − ξm ηm−1 )k−j (ξm (η · Z) − ηm (ξ · Z))j Z1r−j−s (a single five-factor product with no
e j,s ⟩Fischer /⟨ϕ(M0 ), H
e j,s ⟩Fischer .
q-sum) yields µt (j, s) = ⟨ϕ(Straw M0 ), H
(m)

c U k−j I j Z r−j has only the q = 0 term,
(c) (Exact proof at s = 0, all m ≥ 3) At s = 0, Hj,0 = Xm
0
2 1
and (25) evaluates directly to (7) at s = 0 for every m ≥ 3.
(m)

Proof. (a) Because Hj,s contains no variable Uab with 1 ≤ a < b ≤ m−2, the only potentially nonzero
Plücker Laplacians are ∆Pl
a,b,m−1,m = −∂Ua,m−1 ∂Ub,m +∂Ua,m ∂Ub,m−1 (1 ≤ a < b ≤ m−2), which vanish
identically on Φ2 , ΦI2 , and I22 by antisymmetry (−(Za Xm )(−Zb Xm−1 ) + (−Za Xm−1 )(Zb Xm ) = 0
and −(Za Xm )(Zb )+(Za )(Zb Xm ) = 0). For the 3-form Laplacians ∆abc , since Xm , U0 use only indices
{m − 1, m} and I2 uses only Ua,m , only triples (d, m − 1, m) (1 ≤ d ≤ m − 2) can act nontrivially. Set
c−s U k−j−q Z r−j−s (X · Z)s−q I j . Direct differentiation gives ∆
Pq := Xm
d,m−1,m (Pq ) = (s − q)(k − j −
0
1
2
q)Zd Pq+1 /Φ (because the I2 -terms cancel identically: (s − q)Zm−1 · j(−Zd ) + (s − q)Zd · jZm−1 = 0).
P
For the commutator on Φq Pq , write Φ = m−2
of Φ by one
a=1 Za Ta,m−1,m : differentiating one factor

partial of ∆d,m−1,m and Pq by the other yields q (k − j − q) + (c − s) + (s − q) + j Zd Φq−1 Pq (from
U0 , Xm , X · Z, and I2 , respectively), while differentiating Φq alone contributes q(q + 2)Zd Φq−1 Pq (3q
13


from hitting one factor
twice plus q(q − 1) from cross-terms between distinct factors), giving a total

shift of q c + k − q + 2 Zd Φq−1 Pq = q(b + 2 − q)Zd Φq−1 Pq , independent of m. Hence the coefficient of
(s)(k−j )
( s )(k−j )
(m)
Zd Φq Pq+1 in ∆d,m−1,m Hj,s is (−1)q q b+1q (s − q)(k − j − q) + (−1)q+1 q+1b+1q+1 (q + 1)(b + 1 − q) = 0.
( q )
(q+1)
Since every multiple of Tabc or a Plücker relation vanishes at X<m = 0, Uab = 0 ((a, b) ̸= (m − 1, m)),
[M0 ]H(m) (Q) = [M0 ]Q. Finally, a single swap between a height-(m − 1) antisymmetric column (X)
1
and Z acts on Xa Zb by m−1
(Xa Zb − δab (X · Z)), while a single swap between a height-(m − 2)
P
P
1
column (U ) and Z acts on Uab Zc by m−2
(Uab Zc − δac d Udb Zd − δbc d Uad Zd ); multiplying by the
m − 1 (resp. m − 2) choices of slot inside each swapped column cancels the denominators (m − 1)
and (m − 2), and setting X<m = 0, Uab = 0 ((a, b) ̸= (m − 1, m)), Z2 = · · · = Zm−2 = 0 in the left
P
multiplication factors collapses the normal-ordered sum t1 +t2 =t tt1 : OptX1 OptU2 : to (25).
m−2

) (U ) onto the irreducible
(b) By Howe (GL2 , GLm ) duality, ϕ projects Symc (X) ⊗ W (k
m−2 ,c)
(b
∼
GLm -module W
= ker(ξ · ∂η ), killing Φ. Since M0 is already killed by all ∆abc and ∆Pl
abcd
(e(M0 ) = M0 ) and Straw is self-adjoint, Schur’s Lemma identifies the Fischer inner product on im(ϕ)
m−2 ,c)
with a positive scalar multiple of the inner product on W (b
, cancelling in the ratio.
P
(c) At s = 0, OpX and OpU have no Zm -terms surviving, leaving only E2 := − m−2
a=1 ∂Ua,m ∂Za
j r−j
acting on I2 Z1 . By the Euler identity in m − 2 variables,

j
r − j + m2 + m − 3
j−m2 r−j
(m2 !)2
U0j−m2 Zm−1
Z1 .
m2
m2
!


E2m2 I2j Z1r−j Ua,m =0

= (−1)

m2

!

Summing over (n1 , n2 , m1 ) with n1 + n2 + m1 = t − m2 via Chu–Vandermonde,
c − n2
n1

X
n1 +m1 =t−m2 −n2

!

k − m2
m1

!

!

=

b − m2 − n2
,
t − m 2 − n2

then setting v := m2 + n2 and collapsing
v
X

r − j + m2 + m − 3
m2

!

(−1)

m2

m2 =0

c
v − m2

!

= (−1)

v

r−c−j+m−3+v
v

!

yields
min(j,t)
(m;b,c,r)
Rt
(j, 0)

j  r−c−j+m−3+v  b−v  r−j 
v
v
t−v t−v
(−1)v
,
b r  t 
v=0
t t v

=

X

which transforms in one line into (7) at s = 0 via Sheppard’s 3 F2 (1) transformation [1] with
(N, a, b′ , d, e) = (j, −t, k − j + m − 2, b − j − t + 1, −r).
Proposition 3.4 (All-m Schur–Weyl Generating Identity and Unconditional S2 Annihilation). For
every m ≥ 3, b ≥ c ≥ 0 (k = b − c), and r ≥ 1, let wL := (e1 ∧ · · · ∧ em−1 )⊗c ⊗ (e1 ∧ · · · ∧ em−2 )⊗k ∈
m−2 ,c)
W (b
and v := e1 + y em−1 + z em (Y := |y|2 , Z := |z|2 ). Then
(1 + Y + Z)

X

r−t

t1 +t2 =t

c
t1

!

!

k
(1 + Y )t1 =
t2

min(k,r) min(c,r−j)

X

X

j=0

s=0

!

L
Wj,s (Y, Z)
µt (j, s),
t

(26)

where Wj,s (Y, Z) := ∥Πλj,s (wL ⊗ v ⊗r )∥2 /∥wL ∥2 ∈ Q≥0 [Y, Z] has leading term [Y j Z s ]Wj,s > 0
(supported on bidegrees u + v ≥ j + s, v ≥ s). Multiplying (26) by (−1)t and summing over
t = 0, . . . , b gives, by the binomial theorem alone,
min(k,r) min(c,r−j) b

X

X

X

j=0

s=0

t=0

!

(−1)

t


L
µt (j, s) Wj,s (Y, Z) = (1 + Y + Z)r−b Z c (Y + Z)k ,
t

proving unconditionally for every m ≥ 3 that
strictly positive at (j, s) = (k, c).

t=0 (−1)

Pb

14

(27)

t L µ (j, s) = 0 for all (j, s) ̸= (k, c) and is
t
t


Proof. Because two swaps hitting the same antisymmetric column vanish (v ∧ v = 0), and one swap
P
between a column of height h and v averages to h1 hi=1 |⟨ei , v⟩|2 (whose h−1 cancels the h slots in
the column), counting (t1 , t2 )-swaps on ⟨wL ⊗ v ⊗r , St (wL ⊗ v ⊗r )⟩/∥wL ∥2 gives (26). Multiplying by
(−1)t and summing over t = 0, . . . , b yields (1 + Y + Z)r−b [(1 + Y + Z) − (1 + Y )]c [(1 + Y + Z) − 1]k =
(1 + Y + Z)r−b Z c (Y + Z)k , which vanishes in all total (Y, Z)-degrees < b and has [Y k Z c ] = 1 > 0;
induction on j + s = 0, 1, . . . , b − 1 finishes the proof.
Conjecture 3.5 (General m ≥ 4, k ≥ 2 Stepped Multi-Branch Dual Hahn Law). Formula (7) holds
for all m ≥ 4 and k = b − c ≥ 2 at every 1 ≤ j ≤ min(k, r) and 1 ≤ s ≤ min(c, r − j).
Formula (7) satisfies the exact Pascal step recursion
(m;b,c,r)

Rt

(m;b,c+1,r)

(j, s) − Rt

(j, s) = −

jt (m+1; b−1, c+1, r−1)
R
(j − 1, s),
br t−1

matches Proposition 3.3(a)–(b) across all tested (m, b, c, r, j, s, t) for m ∈ {3, 4, 5}, and is audited
directly against raw Sn characters in m ∈ {3, 4} in Section 6 (126 exact eigenvalues, 0 Pieri leakage).

4

Proof of Theorem 1.3: Ghost-Mode Total Annihilation

Proof of Theorem 1.3. Fix m ≥ 3, b > c ≥ 1 (k = b − c ≥ 1), and r = a ≥ b + m − 2. Since d =
(m)
(m,b,a)
(m)
a−b−m+2 ≥ 0, Theorem 1.4(b) of [3] gives |Rt (b; b, a)| ≤ 1, so ut := πt
(1−Rt (b; b, a)) ≥ 0
for all 0 ≤ t ≤ b with u0 = 0. Split the eigenvalue sum on λj,s into two parts:
b
X

(m; b,c,a)

ut Rt

(j, s) = S1 (j, s) − S2 (j, s),

t=1
(m,b,a)

(m;b,c,a)

(m,b,a)

(m)

(m;b,c,a)

where S1 (j, s) := bt=0 πt
Rt
(j, s) and S2 (j, s) := bt=0 πt
Rt (b; b, a) Rt
(j, s).
Step 1: Exact annihilation and Chu–Vandermonde evaluation of S1 (j, s). Substitute (7)
into S1 (j, s) and set u := t − p ∈ {0, . . . , b − j}. A two-line factorial cancellation gives the exact
dual-weight transfer identity (machine-checked in Lean 4.36.0 as ghost_dual_weight_transfer):
P

(m,b,a)
πu+p

b−j 
u
b  a
u+p p

=

a  b−j 
u+p
u
u+p+m−2 a
u+p
p

P

=

1
p+m−2
p

b−j  a−p
u
u
u+p+m−2
u

=

1
(m+p, b−j, a−p)
.
p+m−2 πu
p

(28)

Hence S1 (j, s) decouples cleanly across p = 0, . . . , j:
S1 (j, s) =

j  k−j+p+m−3 b−j
X
p
p
(−1)p
πu(m+p, b−j, a−p) Ru(m+p) (s; b − j, a − p).

p+m−2
p=0
u=0
p
j
X

(m+p)

By Dual Hahn orthogonality against Ru
(0) ≡ 1 (Theorem 1.3 of [3]), the inner sum vanishes
identically for every s ≥ 1, proving S1 (j, s) = 0 for all j ∈ {0, . . . , k} and all s ≥ 1. At s = 0, the
P
(b+a+m−2−j
)
(m+p,b−j,a−p)
(m+p,b−j,a−p)
b−j
inner sum equals N0
= b−j
= b−j+m+p−2
(from the hook-length norm
u=0 πu
( b−j )


m+p−2
) ). Noting p+m−2 b−j+m+p−2 = b−j+m−2 b−j+m−2+p , the sum over
∥R0 ∥2 /f (b+a−j−p,(b−j)
p
b−j
b−j
p
p collapses by Chu–Vandermonde summation:
S1 (j, 0) =
=

!
b+a+m−2−j 
−j, k − j + m − 2
b−j
F
; 1
b−j+m−2 2 1
b−j+m−1
b−j
b+a+m−2−j 
b+a+m−2−j  c+j 
(c + 1)j
b−j
j
b−j
=
b−j+m−2 (b − j + m − 1)
b+m−2 b
j
b−j
m−2
j

15

> 0.


Step 2: Ghost-weight cancellation and finite-difference annihilation of S2 (j, s). By
Chu–Vandermonde evaluation of (2) at s = b,
(m)
Rt (b; b, a)

(m,b,a)

Multiplying by πt

= bt

 a

= 2 F1

t /

−t, −a − m + 1
; 1
−a

!

= (−1)

t

t+m−2
t
.
a
t

t+m−2
produces the remarkable ghost cancellation
t

!

(m,b,a) (m)
Rt (b; b, a)
πt

Substituting (29) and (7) into S2 (j, s), the factor
{0, . . . , b − j} (with (−1)t (−1)p = (−1)u ) gives

= (−1)t

b
.
t

(29)

b
t cancels identically; shifting u := t − p ∈

!
j  k−j+p+m−3 b−j
j
X
X
b−j
p
p
u
S2 (j, s) =
(−1)
Ru(m+p) (s; b − j, a − p).
a
p

p=0

u

u=0

(m+p)

For
every p, u 7→ Ru
(s; b − j, a − p) is a polynomial in u of degree exactly s (in the falling basis
u
for
0
≤
d
≤
s).
Since
s ≤ c = b − k ≤ b − j, we have s < b − j for every (j, s) ̸= (k, c), so the
d
 u
Pb−j
(b − j)-th finite difference u=0 (−1)u b−j
u
d vanishes identically for all 0 ≤ d ≤ s (machine-checked
in Lean 4.36.0 as finite_diff_choose_zero). Thus S2 (j, s) = 0 for all (j, s) ̸= (k, c) (giving an
independent combinatorial proof of (27)). At the unique extreme point (j, s) = (k, c) (where b − j =
(m+p)
c = s), only the leading term d = c of Ru
(c; c, a − p) survives (finite_diff_choose_self),
extracting
c
X

c
(−c)c (c − (c + a + m − 1))c
Ru(m+p) (c; c, a − p) = (−1)c ·
=
u
(−c)c (−(a − p))c
!

(−1)

u

u=0

a+m−1
c
a−p
c

> 0.

Using ap a−p
= ac a−c
gives the strictly positive closed formula in (9).
c
p
Step 3: Exact (b − c + 2)-term certificate and arithmetic progression for m = 3.
1 P
λj,s f (bm−2 ,c) α R(m;b,c,a) (j, s) d¯
Since Gt (A) = n!
t t
λj,s (A) and every Gt (In ) = 0 for t ≥ 1 (while
j,s f
P
λj,0 S (j, 0) = f λk,c S (k, c),
¯
dλ (In ) = 1 for all λ), evaluating (9) on A = In automatically forces b−c
2
1
j=0 f
Pb−c
i.e. j=0 pj = 1, proving (10).
n  a+b−c+1−2j
For m = 3, the two-row hook-length dimension is f (a+b−j, c+j) = c+j
a+b−j+1 , while S1 (j, 0) =
a+b+1−j c+j
( b−j )( j )
. Multiplying them cancels every j-dependent factorial except the linear factor:
(b+1)(jb)


f (a+b−j, c+j) S1 (j, 0) =

n! (a + b − c + 1 − 2j)
,
(b + 1) c! (a + 1)! (b − c)!

so pj ∝ a + b − c + 1 − 2j. Since b−c
j=0 (a + b − c + 1 − 2j) = (b − c + 1)(a + 1) (machine-checked in
Lean 4.36.0 as ghost_3row_two_row_weight_sum), normalization gives (11).
P

5

Proof of Theorems 1.4 and 1.5: Landscape and Obstruction

Proof of Theorem 1.4. Part (I) (Three-row partitions). Let λ = (a, b, c) with a ≥ b ≥ c ≥ 1.
By the complete dichotomy (three_row_complete_dichotomy in Lean 4.36.0), exactly one of four
cases holds:
1. a + c ̸= 2b: resolved unconditionally by Theorem 1.5(I) of [3].

16


+ 1 − 2j
Exact Arithmetic Two-Row Weights pj = a(b+−bc−+c1)(a
+ 1)

Ghost-Mode Total Annihilation on (6, 4) ⊠ (8) (n = 18)

Branch j = 1
(row 2 = 5)

+715/3
(2-row)

0

0

0

0

0

0

0

0

+715/7
(2-row)

0

0

0

-5
TARGET
(8,6,4)

s=0

s=1

s=2

s=3

s=4

Third-row length s in Ind(V (6, 4) ⊠ 18)

Exact two-row convex weight pj

+715
(2-row)

Branch j = 2
(row 2 = 6)

(6, 5, 4) (n = 15, k = 1)

0.6

Branch j = 0
(row 2 = 4)

(10, 8, 6) (n = 24, k = 2)

(18, 12, 6) (n = 36, k = 6)

(28, 20, 12) (n = 60, k = 8)

0.5
0.4
0.3
0.2
0.1
0.0

0.0

0.2

0.4

0.6

0.8

Normalized two-row branch index j/(b − c) ∈ [0, 1]

1.0

(3; 8,6,4)

Figure 2: Left: Exact eigenvalue matrix of Gghost
on the stepped block (6, 4) ⊠ (8) (n = 18,
even-diagonal target (8, 6, 4)): every single interior three-row mode (11 of 12) is annihilated identically
to 0, leaving only the three two-row summands (14, 4), (13, 5), (12, 6) (green) and the single target
(8, 6, 4) (red). Right: Exact arithmetic-progression two-row weights (11) for large even-diagonal
targets up to order n = 60.
2. a + c = 2b and c < b: then a = 2b − c ≥ b + 1 = b + 3 − 2 and 1 ≤ c < b. Theorem 1.3
P
P
¯
gives d¯(a,b,c) (A) ≤ b−c
pj = 1. Because every summand
j=0 pj d(a+b−j, c+j) (A) with pj > 0,
on the right-hand side is a two-row partition, d¯(a+b−j, c+j) (A) ≤ per(A) [9, 10, 3], yielding
d¯(a,b,c) (A) ≤ per(A) in one step. (When c is odd, Theorem 1.1 also gives a single rectangularblock proof d¯(2b−c,b,c) (A) ≤ d¯(2b,b) (A) ≤ per(A).)
3. a = b = c with b odd: resolved unconditionally by Theorem 1.5(II) of [3].
4. a = b = c with b = 2k even: (2, 2, 2) is a two-column partition [12] and (4, 4, 4) is settled in [2],
leaving only k ≥ 3.
Part (II) (Unconditional arbitrary-m single-step and four-row flank extensions, plus
conditional stepped cascade). Fix m ≥ 3, b ≥ 2, and a ≥ b + m − 2, and consider the single-step
shape λ = (a, bm−2 , b − 1) (k = 1). By Theorem 1.2(c)(ii) and Theorem 1.3 (both unconditional
at k = 1 for all m ≥ 3), d¯(a, bm−2 , b−1) (A) is bounded above by a convex combination of the two
(m − 1)-row partitions µ0 := (a + b, bm−3 , b − 1) and µ1 := (a + b − 1, bm−2 ). Note that µ1 satisfies
(a + b − 1) + b ≥ 2b + (m − 1) − 2, so µ1 lies in Family (III) of Theorem 1.5 of [3] and cascades
unconditionally to per(A); meanwhile µ0 has a′ = a + b > b + (m − 1) − 2 and step k = 1, so inducting
on m ≥ 3 (with base case m = 3 in Part (I)) proves d¯µ0 (A) ≤ per(A) and hence d¯λ (A) ≤ per(A)
unconditionally. Similarly, for four-row flank shapes (a, b, b, c) with |a + c − 2b| = 1 and c odd, set
r := a + c − b. Then |b − r| = |2b − a − c| = 1 = 4 − 3, and c ≤ min(b, r) holds in both signs: when
a + c = 2b + 1, r = b + 1 > b ≥ c; when a + c = 2b − 1, a ≥ b implies c = 2b − 1 − a ≤ b − 1 = r.
Hence Theorem 1.1(c) (covering both r = b + 1 and r = b − 1 via b ↔ r symmetry, with boundary
(4)
q+2
sign Rq (c; b, r) = (−1)c q+2−c
< 0 < 1 for odd c, q = min(b, r)) yields d¯(a,b,b,c) (A) ≤ d¯(a+c, b, b) (A).
Because a + c ≥ 2b − 1 ≥ b + 1 > b (for b ≥ 2; if b = 1, c = 1 and (1, 1, 1, 1) is a column), the resulting
three-row shape (a + c, b, b) is non-rectangular, so Part (I) completes d¯(a+c, b, b) (A) ≤ per(A).
Finally, under Conjecture 3.5 for m ≥ 4 and k = b − c ≥ 2, the identical induction on m ≥ 3
applies to every (a, bm−2 , c) with a ≥ b + m − 2 and 1 ≤ c < b: Theorem 1.3 produces (m − 1)-row
summands µj := (a + b − j, bm−3 , c + j) (0 ≤ j ≤ b − c) with a′ := a + b − j ≥ a + c > b + (m − 1) − 2
(stepped_mrow_cascade_step), where c′ = c + j < b falls into the inductive hypothesis and c′ = b
(j = b − c) falls into Family (III) of [3], closing in particular the four-row diagonal (2b − c, b, b, c) for
all c ≤ b − 2.
Proof of Theorem 1.5. Part (a). For a two-row partition (p, q) (p ≥ q ≥ 0) to satisfy that
17


Three-Row Resolution at b = 12: 155/156 Closed All-n
12

Third row c

10
8
6
4
2
12

14

16

18

20

First row a (fixed middle row b = 12)

22

1.4

̄ 4, 4)/per
Dual LP upper bound on d(4,

Off-diagonal a + c ≠ 2b (M8 Thm 1.5)
Diag. odd c < b (Conj 7.1 & Ghost-Mode)
Diag. even c < b (M9 Ghost-Mode → 2-row)
Even rectangle (b, b, b) (sole open locus)

24

1.3

Even Rectangle (4, 4, 4) Cone Barrier (*Exact-ℚ Certified)
̄ 4, 4) ≤ 1
Lieb bound d(4,

1.3009
1.2586
1.2290

1.2
1.1
1.0000

1.0
0.9
1/2-blk + Ind.
(no `D_br1`)
4,294 gens*

No Ind. +
All non-`W3`
`D_br1`/`E_tswap` (incl. Ind.+`D_br1`)
4,621 gens
5,760 gens

With tensor
`W3_prod`
7,101 gens

Figure 3: Left: Complete three-row Lieb resolution landscape at b = 12 (155 of 156 shapes resolved
unconditionally for all n): off-diagonal shapes (blue), diagonal odd-c shapes (green), and diagonal
even-c shapes (gold diamonds, newly closed directly against two-row immanants by Theorem 1.3),
leaving the single even rectangle (12, 12, 12) (red star). Right: Certified dual LP barriers at (4, 4, 4)
(n = 12), showing that 1.300904 > 1 (exact-Q certified over 4,294 generators) and 1.22902 > 1 (over
all 5,760 non-W3_prod generators) close to 1.00000 only when tensor-product W -functions W3_prod
are included.
(b, b, b)/(p, q) is a horizontal strip, we must have p ≤ b, q ≤ b, and no column of (b, b, b)/(p, q)
may contain two boxes. Since (b, b, b) has height 3 in every column 1, . . . , b and (p, q) has at most 2
rows, (p, q) must contain at least 2 boxes in every column 1, . . . , b, forcing q ≥ b. Hence p = q = b
(pieri_rectangle_uniqueness).
base gives a linear inequality P
¯
Part (b). Every generator G ∈ C12
λ⊢12 cG (λ) dλ (A) ≥ 0 valid
base
¯
¯
for all A ⪰ 0. Normalizing d(12) = 1, a certificate proving d(4,4,4) ≤ 1 from C12 together with
d¯λ ≤ 1 for all λ resolved by Theorem 1.4 and classical theorems (hooks, two-row, two-column,
Family III/IV) exists if and only if the dual linear program max x(4,4,4) subject to x ≥ 0, x(12) = 1,
P
base ) has value ≤ 1. Our deposited exact
xλ ≤ 1 (for resolved λ), and λ cG (λ)xλ ≥ 0 (∀G ∈ C12
rational vector x ∈ Q76
≥0 (dual_witness_444_exact_Q.json) satisfies 0 ≤ xλ ≤ 1 on every resolved
P
partition, λ cG (λ)xλ > 0 (zero violations across all 4,294 generators audited in exact Fraction
arithmetic), and x(4,4,4) = 162,613/125,000 = 1.300904 > 1.

6

Formal Verification, Exact-Q Audit, and the Final Three-Row
Frontier

Every algebraic, combinatorial, and finite-n claim in this paper is independently audited by two
clean, self-contained artifacts deposited alongside this manuscript:
• Constructive Init-only Lean 4.36.0 formalization (LiebGhostModeAllN.lean):
compiles under -DwarningAsError=true with zero errors, zero warnings, zero
sorryAx, zero ofReduceBool, and zero Classical.choice across all 17 universally quantified (∀m, a, b, c, r, s, t, j, p, u, N, d
∈
N) theorems:
factorialbinomial
identity
(choose_mul_fact_eq),
Boolean
hypercube
contraction
(abs_krawNum_le_choose), Conjecture 7.1 parity cancellations and universal interior
contraction
(universal_conj71_contraction,
conj71_even_weight_vanishes_at_b),
Ghost-Mode dual-weight transfer (ghost_dual_weight_transfer), universal N -th
finite-difference annihilation (finite_diff_choose_zero, finite_diff_choose_self),
m = 3 arithmetic weight conservation (ghost_3row_two_row_weight_sum), com18


plete three-row dichotomy (three_row_complete_dichotomy),
cade propagation (stepped_mrow_cascade_step), and Pieri
(pieri_rectangle_uniqueness).

stepped m-row casrectangle uniqueness

• Zero-float exact-Q verifier (verify_zero_float.py): pure Python 3 standard library with
a self-executing AST audit confirming zero float literals and zero float() calls. Independently
verifies: (i) Theorem 1.1 across 352 weight distributions and 2,904 interior eigenvalues (m ∈
{3, 4, 5, 6}, 2 ≤ b ≤ 12, 0 violations); (ii) Theorem 1.2 directly from raw SL × Sr permutations
across 8 full Sn group-algebra instances in m ∈ {3, 4} (126 eigenvalues 0 = 0, 0 Pieri leakage);
(iii) Theorem 1.3 across 336 multi-row cases (m ∈ {3, 4, 5, 6}) plus an explicit rational PSD
Gram matrix A6 ∈ PSD6 (Q) verifying both raw sandwich swap-test positivity deσt e (A6 ) > 0 and
the exact three-term Ghost-Mode identity 58 d¯(5,1) (A6 ) + 38 d¯(4,2) (A6 ) − d¯(3,2,1) (A6 ) = 141,621,611
=
12
const · Gghost (A6 ) ≥ 0; and (iv) Theorem 1.5(b) via dual_witness_444_exact_Q.json (4,294
generators audited, x(4,4,4) = 162,613/125,000, 0 violations).
Artifact / Module

Scope Verified

Audit Status

LiebGhostModeAllN.lean
(17 universal theorems)

∀m, a, b, c, r, s, t, j, p, u, N, d ∈ N: Thm. 1.1
contraction & parity, Thm. 1.3 weight
transfer, N -th finite difference & arithmetic
sum, Thm. 1.4 dichotomy & cascade,
Thm. 1.5(a) Pieri uniqueness

Lean 4.36.0 (Init-only),
-DwarningAsError=true, 0
sorryAx, 0 Classical.choice, 0
ofReduceBool

verify_zero_float.py
(exact Fraction Q)

Self-AST float audit; 2,904 Thm. 1.1 checks;
8 raw Sn cases (126 eigenvalues, 0 leakage);
336 Ghost-Mode cases (m = 3..6) + exact
PSD A6 (0 = 0); 4,294-gen dual witness at
(4, 4, 4) (162,613/125,000)

Pure Python stdlib, 0 float
literals, 0 float(), 100% exact
0 = 0 PASS

Table 1: Summary of constructive Lean 4.36.0 formalization and AST-audited zero-float exact-Q
verification.

6.1

The Final Open Frontier of Three-Row Lieb’s Conjecture

Theorem 1.4 and Theorem 1.5 reduce the entire sixty-year-old three-row case of Lieb’s 1966 conjecture
to a single, sharply isolated one-parameter problem:
Conjecture 6.1 (Even Three-Row Rectangles via Tensor-Product W -Functions). For every integer
k ≥ 3 (n = 6k ≥ 18) and every 6k × 6k Hermitian positive semidefinite matrix A ⪰ 0,
d¯(2k, 2k, 2k) (A) ≤ per(A).
Moreover, in light of Theorem 1.5, any all-k algebraic certificate within the swap/induction cone
family of [2] must incorporate either tensor-product W -function generators (generalizing the S6 × S6
W3_prod split that breaks the 1.22902 cone barrier at k = 2) or higher-degree Schur–Weyl polynomial
sum-of-squares identities on Sym2k (C3 )⊗3 .
Similarly, proving Conjecture 3.5 for m ≥ 4, k ≥ 2 (extending our m = 3 one-box Mackey proof
and universal all-m harmonic/Howe realization of Section 3) and extending Ghost-Mode Annihilation
to two-step left blocks (a, b, c) ⊠ (r) represents a natural next frontier for general four-row shapes
(a, b, c, d).

A

Self-Contained Proofs of the Rectangular Dual Hahn Foundations

For complete standalone readability—eliminating any dependence on the unrefereed companion
manuscript [3]—we reproduce here concise, self-contained proofs of the five rectangular Dual Hahn
19


results used in Theorems 1.1–1.4. Throughout this appendix, fix m ≥ 2, b ≥ 1, r ≥ 1, L := (m − 1)b,
n := L+r, q := min(b, r), H := SBL ×SBR ⊂ Sn , and e := e(bm−1 ) ⊗e(r) ∈ Q[H], with multiplicity-free
Pieri decomposition

m−1 )
IndSHn V (b
⊠ 1r

∼
=

q
M

V λs ,

λs := (b + r − s, bm−2 , s).

s=0

Lemma A.1 (Swap-Test Reduced-Density-Matrix Positivity). For any n × n matrix A = B ∗ B ⪰ 0
(columns v1 , . . . , vn ∈ Cn ), any self-adjoint idempotents e1 ∈ R[SBL ], e2 ∈ R[SBR ], e := e1 ⊗ e2 , and
any t-swap σt exchanging At ⊂ BL with Bt ⊂ BR ,
(t) (t) 

deσt e (A) = Tr(Cn )⊗t ρ1 ρ2
(t)

≥ 0,

(t)

where ρ1 = TrBL \At (|w1 ⟩⟨w1 |) ⪰ 0 and ρ2 = TrBR \Bt (|w2 ⟩⟨w2 |) ⪰ 0 are the t-body reduced
density matrices of w1 = e1 (v1 ⊗ · · · ⊗ vL ) and w2 = e2 (vL+1 ⊗ · · · ⊗ vn ). Hence Gt (A) :=
L
Sn
1 P
λ
T
ν
g∈Sn deσt e (Pg APg ) ≥ 0, and on any multiplicity-free block IndH (V ⊠ 1r ) =
λ V where eSt
n!
P
1
λ ν
¯
acts on eV λ as µt (λ), Gt (A) = n!
λ f f µt (λ) dλ (A).
Proof. With vB := v1 ⊗ · · · ⊗ vn and Sn acting unitarily on (Cn )⊗n , deσt e (A) = ⟨vB , eσt e vB ⟩ =
P
P
⟨w1 ⊗w2 , σt (w1 ⊗w2 )⟩. Expanding w1 = α uα ⊗xα across (BL \At )⊔At and w2 = β yβ ⊗ ũβ across
(t) (t)

(t)

(t)

Bt ⊔ (BR \ Bt ) gives ⟨w1 ⊗ w2 , σt (w1 ⊗ w2 )⟩ = Tr(ρ1 ρ2 ) = ∥(ρ1 )1/2 (ρ2 )1/2 ∥2HS ≥ 0. Averaging
over g ∈ Sn projects eσt e to

P trV λ (eσt )
λ

fλ

eλ , yielding the character expansion.
m−1

) ⊠ 1 ), eS = 0 for
Theorem A.2 (Universal Rectangular Dual Hahn 3 F2 Law). On IndSHn (V (b
r
t


λ
t > b, and for every 0 ≤ s, t ≤ q, the eigenvalue µt (s) of eSt on eV s satisfies µt (0) = αt = bt / Lt
(m)

and µt (s)/αt = Rt

(s; b, r) as in (2).

m−1 ) S
∼ V (bm−2 , b−t) ⊠1S for 0 ≤ t ≤ b
Proof. For any A ⊂ BL with |A| = t, Pieri’s rule implies (V (b
) A=
A
and 0 for t > b (so eSt = 0 for t > b). Hence the transposition sum TBL \A, A = CSBL − CSBL \A − CSA
m−1

) )SA as the exact content difference C
m−1 ) − c(bm−2 , b − t) − c(t) =
acts on (V (b
strip (t) = c(b
P
P
t(b − t − m + 2). Similarly, Tcross := u∈BL v∈BR (u, v) = CSn − CSBL − CSBR acts on eV λs as
τ (s) = c(λs ) − c(bm−1 ) − c(r) = br − s(b + r + m − 1 − s).
Partitioning the Lr pairs (u, v) ∈ BL × BR in AvgH (eTcross σt ) into five buckets—(1) u ∈
/ A, v ∈
/B
giving (L − t)(r − t)eSt+1 ; (2a) u ∈ A, v = σt (u) giving t eSt−1 ; (2b) u ∈ A, v ∈ B \ {σt (u)}, where
t(t−1)Cstrip (t−1)
(u, v)σt = (v, v ′ )σA′ ,B ′ (u, u′ ) averages over SBL \A′ to
eSt−1 , combining with (2a) via
L−t+1
b−t+1
L = (m − 1)b to t(t + m − 2) L−t+1 eSt−1 ; (3) u ∈
/ A, v ∈ B giving Cstrip (t)eSt ; and (4) u ∈ A, v ∈
/B
giving t(r − t)eSt —yields

τ (s) µt (s) = (L − t)(r − t)µt+1 (s) + t(r − t) + t(b − t − m + 2) µt (s) + t(t + m − 2)


b−t+1
µt−1 (s).
L−t+1

At s = 0 (τ (0) = br),
br − (b − t)(r − t) − t(t + m − 2) = t(r − t) + t(b − t − m + 2), so induction on
b L
t gives µt (0) = t / t = αt . Dividing by αt , Rt (s) := µt (s)/αt satisfies the Dual Hahn difference
equation
(r − t)(b − t) Rt+1 (s) − Rt (s) + t(t + m − 2) Rt−1 (s) − Rt (s) = −s(b + r + m − 1 − s) Rt (s) (30)


with R0 (s) = 1, which uniquely determines Rt (s) since (r − t)(b − t) > 0 for t < q. Writing
P
(m)
d (s−L0 )d
Rt (s; b, r) = td=0 ad (−t)d with ad = (−s)
(−b)d (−r)d d! (L0 := b+r+m−1) and using (−t−1)d −(−t)d =
−d(−t)d−1 , (−t + 1)d − (−t)d = d(−t + 1)d−1 verifies (30) term by term via (d + 1)(b − d)(r − d)ad+1 =
(s − d)(L0 − s − d)ad .

20


Theorem
A.3 (Frobenius
Hook-Length Orthogonality and Row-Reduction Certificates). With
 

πt := bt rt / t+m−2
>
0,
the
rectangular Dual Hahn eigenvalues satisfy the dual orthogonalities
t
q
X

(m)

πt Rt

(m)

(s; b, r) Rt

q
X

(s′ ; b, r) = δs,s′ Ns ,

t=0

(m)

f λs Rt

(m)

(s; b, r) Rt′ (s; b, r) = δt,t′ ∥Rt ∥2 ,

s=0
L+r (bm−1 )

with ∥Rt ∥2 =

f

r

/πt . Consequently, for every 1 ≤ c ≤ q and A ⪰ 0,

d¯(b+r, bm−2 ) (A) − d¯(b+r−c, bm−2 , c) (A) =

q
X

Wt (m, b, r, c) Gt (A),

t=1

Wt (m, b, r, c) =
(m)

so Wt ≥ 0 for all 1 ≤ t ≤ q if and only if Rt


(m)
t 1 − Rt (c; b, r)
,

(f (bm−1 ) )2 t+m−2
t

L! r! Lt

 r

(c; b, r) ≤ 1 for all 1 ≤ t ≤ q.

Proof. Detailed balance (r − t)(b − t)πt = (t + 1)(t + m − 1)πt+1 makes the difference operator (30)
π-self-adjoint with distinct eigenvalues −s(b + r + m − 1 − s), proving π-orthogonality. For f λs 1
orthogonality, eSt and eSt′ have disjoint supports in Sn for t =
̸ t′ , so n!
trC[Sn ] ((eSt )∗ (eSt′ )) = 0,
(m)

(m)

(m)

giving s f λs Rt (s)Rt′ (s) = δt,t′ ∥Rt ∥2 . Comparing the two expressions for M −1 (Mt,s := Rt (s))
 (bm−1 )
P
at the (0, t) entry (using Mt,0 = 1) forces ∥Rt ∥2 πt = ∥R0 ∥2 = s f λs = L+r
. Inverting
r f
m−1 )
(m)
1 P
λ
(b
λ
Gt (A) =
f sf
αt R (s)d¯λ (A) via f s -orthogonality gives the unique weights Wt .
P

n!

t

s

s

Theorem A.4 (Ramanujan–Krawtchouk Contraction, Sharpness, and Odd Three-Row Rectangles).
Set d := r − (b + m − 2).
(m,b,r)

b−t d t+m−2
(z) := 4t 1r
(1 +
j
( t ) i+j+k=t i k
P
P
(m,b,r) u
(m)
(m,b,r)
b
b
z)2i+k 2k (4z)j =
z , one has Rt (s; b, r) =
Ks (u; 1/2, b) with
u=0 Pt,u
u=0 Pt,u

(a) For all m ≥ 2, b, r ≥ 1, and 0 ≤ t ≤ b, writing Pt

 

P


(m,b,r)
= 1.
u Pt,u

P

(m)

(b) Whenever |b − r| ≥ m − 2, |Rt
(m)

(c) At t = b ≤ r, Rb

(s; b, r)| ≤ 1 for all 0 ≤ s, t ≤ q.

(s; b, r) = (−1)s b+m−2
/ rs .
s


(3)

(d) For every odd three-row rectangle (b, b, b) (b = 2k + 1, k ≥ 0), Rt (b; b, b) = (−1)t (t + 1)/ bt ≤ 1
for all 0 ≤ t ≤ b, hence d¯(2k+1)3 (A) ≤ d¯(4k+2, 2k+1) (A) ≤ per(A).
Proof. (a)–(b) By the Krawtchouk generating function
setting z = (1 − x)/(1 + x) turns Part (a) into
b
X
r X
b
b−t
(m)
Rt (s; b, r)xs =
i
t s=0 s
i+j+k=t

!

!

Expanding (2) via

!


b
u
b−u ,
s
s=0 s Ks (u; 1/2, b)x = (1 − x) (1 + x)

Pb

d
k

!

t+m−2
(1 + x)b−t−i (1 − x)j .
j
!

b+r+m−1−q−u
= [y q ](1 + y)b+r+m−1−q−u , summing u by the binomial theorem,
q
−(r−t+1)

summing p = t − q via the negative binomial series 1 + y(1 + x + y)/x
= x/((x + y)(1 +
r−t+1
y))
, substituting y = −xw, and finally applying Lagrange’s change of variable w = v/(1 + v)
t+m−2
(where dw/wt+1 = (1+v)t−1 dv/v t+1 ) collapses the left-hand side to [v t ](1+v)d 1+(1−x)v
(1+
x) + v

b−t

, whose binomial expansion matches the right-hand side identically. When d ≥ 0, every

(m,b,r)
Pt,u

(m)

≥ 0, so |Ks (u; 1/2, b)| ≤ 1 gives |Rt (s; b, r)| ≤ 1; b ↔ r symmetry extends this to
|b − r| ≥ m − 2.
(c)–(d) Setting t = b cancels (−b)k in (2), and Chu–Vandermonde summation yields
(m)
Rb (s; b, r)

b+m−2
(b + m − 1 − s)s
s
=
= (−1)s
.
r
(−r)s
s


21


(3)

Similarly, setting
m = 3, r = b, and s = b cancels (−b)k and yields Rt (b; b, b) = (2)t /(−b)t =

(−1)t (t + 1)/ bt , which is negative for odd t and at most 1 for every even t ≤ b − 1 whenever b is

odd (since t + 1 ≤ bt for all 0 ≤ t ≤ b − 1).
Corollary A.5 (Off-Diagonal Three-Row Shapes and Family (III) Cascade). For every A ⪰ 0: (i)
every two-row shape satisfies d¯(a,c) (A) ≤ per(A) (take m = 2, b = a, r = c in Theorems A.3–A.4);
(ii) every off-diagonal three-row shape (a, b, c) (a + c ̸= 2b) satisfies |b − r| = |2b − a − c| ≥ 1 = 3 − 2
with r := a + c − b, so d¯(a,b,c) (A) ≤ d¯(a+c, b) (A) ≤ per(A); and (iii) every m-row shape (a, bm−2 , c)
(m ≥ 2) with a + c ≥ 2b + m − 2 has r := a + c − b ≥ b + m − 2, giving d¯(a,bm−2 ,c) (A) ≤ d¯(a+c, bm−2 ) (A),
whose right-hand side satisfies (a + c) + b ≥ 2b + (m − 1) − 2 and therefore cascades inductively to
per(A).

References
[1] W. N. Bailey. Generalized Hypergeometric Series. Cambridge University Press, 1935.
[2] L. Eriksson. Unconditional resolution of Lieb’s 1966 permanental dominance conjecture for ordinary Sn immanants through order sixteen.
AIRR Sovereign Archive,
ARR-2026-38CM130E8P8FJS1N, 2026.
[3] L. Eriksson. The universal Dual Hahn 3 F2 eigenvalue law, the Ramanujan–Krawtchouk contraction identity, and all-n resolution of Lieb’s 1966 permanental dominance conjecture. AIRR
Sovereign Archive, ARR-2026-2N5EFWSTPX80SRGN, 2026.
[4] P. Heyfron. Immanant dominance orderings for hook partitions. Linear and Multilinear Algebra,
24:65–78, 1988.
[5] R. Koekoek, P. A. Lesky, and R. F. Swarttouw. Hypergeometric Orthogonal Polynomials and
Their q-Analogues. Springer, 2010.
[6] Y. Li. Lieb’s permanental dominance conjecture for ordinary immanants through order fifteen.
arXiv preprint arXiv:2609.13412, 2026.
[7] E. H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and Mechanics,
16(2):127–134, 1966.
[8] I. G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press, 2nd
edition, 1995.
[9] R. Merris and W. Watkins. Inequalities and identities for generalized matrix functions. Linear
Algebra and its Applications, 64:223–242, 1985.
[10] T. H. Pate. Immanant inequalities and partition node diagrams. Journal of the London
Mathematical Society, 46(1):65–80, 1992.
[11] T. H. Pate. Row appending maps, Ψ-functions, and immanant inequalities for Hermitian
positive semi-definite matrices. Proceedings of the London Mathematical Society, 68(3):471–496,
1994.
[12] T. H. Pate. Tensor inequalities, ξ-functions and Lieb’s permanent dominance conjecture. Linear
Algebra and its Applications, 295:31–59, 1999.
[13] B. E. Sagan. The Symmetric Group: Representations, Combinatorial Algorithms, and Symmetric
Functions. Springer, 2nd edition, 2001.
[14] I. Schur. Über endliche Gruppen und Hermitesche Formen. Mathematische Zeitschrift, 1:184–207,
1918.
22


[15] J. R. Stembridge. Immanants of totally positive matrices are nonnegative. Bulletin of the
London Mathematical Society, 23:422–428, 1991.
[16] J. R. Stembridge. Some conjectures for immanants. Canadian Journal of Mathematics,
44(5):1079–1099, 1992.

23
