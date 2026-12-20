# Refutation of the Constantinescu-Mateev Conjecture on Pure O-Sequences of Standard Determinantal Schemes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/](https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/ARR-2026-2E882PTZMH80XRBT-v1.pdf](https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/ARR-2026-2E882PTZMH80XRBT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2E882PTZMH80XRBT` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Commutative Algebra, Combinatorics, Formal verification
- **Keywords:** commutative algebra, standard determinantal ideals, pure O-sequences, h-vectors, Eagon-Northcott resolution, level algebras, log-concavity, Constantinescu-Mateev conjecture, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.15/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262e882ptzmh80xrbt.v1](https://n2t.net/ark:/77985/a1arr20262e882ptzmh80xrbt.v1)

## How to Cite

> Lluis Eriksson (2026). Refutation of the Constantinescu-Mateev Conjecture on Pure O-Sequences of Standard Determinantal Schemes. AIRR.SCIENCE, ARR-2026-2E882PTZMH80XRBT (v1). https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/

```bibtex
@article{arr_2026_2e882ptzmh80xrbt,
  author  = {Lluis Eriksson},
  title   = {{Refutation of the Constantinescu-Mateev Conjecture on Pure O-Sequences of Standard Determinantal Schemes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2E882PTZMH80XRBT (v1)},
  url     = {https://airr.science/papers/ARR-2026-2E882PTZMH80XRBT/},
}
```

## Abstract

Constantinescu and Mateev (J. Pure Appl. Algebra 219(9), 2015, 3873-3888; arXiv:1403.1172v1) proved that a standard determinantal scheme of codimension c >= 2 whose degree matrix A has equal rows (equivalently, is level) has a log-concave pure O-sequence as its h-vector h^A, and conjectured the converse (conj:main): if A has no zero entries, then h^A is a pure O-sequence if and only if A has equal rows. We refute this conjecture unconditionally in codimension c = 4 with two explicit 3x6 zero-free, non-equal-row degree matrices A^(1) and A^(2) realized by sparse staircase matrices M^(1) and M^(2) of height 4 over every field k and in every polynomial ring k[x_1,...,x_n] with n >= 4. Both quotients are non-level (Cohen-Macaulay type 10, four distinct shifts in F_4) and have strictly log-concave, flawless h-vectors that are pure O-sequences: A^(1) has h-polynomial degree s = 15, multiplicity 850, pure order ideal O^(1) with 4 generators and 13-generator level monomial ideal J^(1); A^(2) has s = 18, multiplicity 1393, pure order ideal O^(2) with 4 generators and 12-generator level monomial ideal J^(2). Proposition 3.1 proves a general Eagon-Northcott tail formula yielding pure-power deficit slack (c-1)(c-4)/2 (-1 at c=3, 0 at c=4, >0 for c>=5), and Theorem 3.2 proves a codimension-3 obstruction for two maximal rows when b_1 < e_3 <= min(2b_1, b_2 - 1). Supplemented by zero-float Python verification (AST (0,0,0)), 50-digit mpmath numerical cross-check (numerical only), pytest -W error (8 tests), and 46 Pure-Init Lean 4.36.0 declarations (leanchecker --fresh exit 0, axioms subset of {propext, Classical.choice, Quot.sound}).

## Full Text

AIRR.SCIENCE · ARR-2026-2E882PTZMH80XRBT v1 [Mathematics] 19 Dec 2026

Refutation of the Constantinescu-Mateev Conjecture on
Pure O -Sequences of Standard Determinantal Schemes

Lluis Eriksson
December 2026
Abstract
Constantinescu and Mateev (J. Pure Appl. Algebra 219(9), 2015, 3873 to 3888;
arXiv:1403.1172v1) proved that a standard determinantal scheme of codimension c ≥ 2
whose degree matrix A has equal rows (equivalently, is level) has a log-concave pure Osequence as its h-vector hA , and conjectured the converse: if A has no zero entries, then hA is
a pure O-sequence if and only if A has equal rows.
We refute this conjecture unconditionally in codimension c = 4 with two explicit 3 × 6 zerofree, non-equal-row degree matrices A(1) and A(2) realized by sparse staircase matrices M (1)
and M (2) of height 4 over every eld k and in every polynomial ring k[x1 , . . . , xn ] with n ≥ 4.
Both quotients are non-level (Cohen-Macaulay type 10, with four distinct shifts in F4 ), and
both have strictly log-concave, awless h-vectors that are pure O-sequences:
 A(1) has h-polynomial degree s = 15, multiplicity 850, and 4-generator pure order ideal
O(1) = ⟨y415 , y15 y23 y32 y45 , y15 y23 y35 y42 , y13 y25 y33 y44 ⟩;
 A(2) has h-polynomial degree s = 18, multiplicity 1393, and 4-generator pure order ideal
O(2) = ⟨y418 , y16 y22 y34 y46 , y16 y22 y37 y43 , y12 y25 y33 y48 ⟩.
To explain why this pure-power realization rst appears at c = 4, we prove an exact EagonNorthcott tail formula (Proposition 3.1) yielding a pure-power decit slack (c − 1)(c − 4)/2
(equal to −1 at c = 3, 0 at c = 4, and strictly positive for c ≥ 5), and we prove a codimension3 obstruction for two maximal rows when b1 < e3 ≤ min(2b1 , b2 − 1) (Theorem 3.2). All
core algebraic arguments are analytical; supplementary exact integer scripts, a high-precision
numerical cross-check, and 46 Pure-Init Lean 4.36.0 declarations are documented with explicit
scope boundaries in Appendix A.

1 Introduction and Preliminaries
Let k be a eld and S = k[x1 , . . . , xn ] = d≥0 Sd a standard graded polynomial ring, with Sd := 0
for d < 0 and irrelevant maximal ideal m = (x1 , . . . , xn ).
L

Denition 1.1 (Valid degree matrix and standard determinantal ideal). Let t ≥ 1 and c ≥ 2 be

integers and put m = t + c − 1. Given weakly increasing integer sequences a = (a1 , . . . , at ) and
b = (b1 , . . . , bm ), the matrix A = (ai,j ) ∈ Zt×m with ai,j := bj − ai is a valid degree matrix if ai,i > 0
for all 1 ≤ i ≤ t. It is without zeros (or zero-free ) if ai,j ̸= 0 for all i, j . Note that negative entries
are explicitly allowed in [1] and force the corresponding polynomial entry to vanish.
A t × m homogeneous matrix M = (fi,j ) over S with fi,j ∈ Sai,j (so fi,j = 0 whenever ai,j < 0,
and fi,j = 0 is also permitted when ai,j > 0) denes the ideal It (M ) ⊆ S of its maximal (t × t)
minors. Following Constantinescu and Mateev [1], It (M ) is a standard determinantal ideal if
ht(It (M )) = c (and It (M ) ⊊ S ). Since S is Cohen-Macaulay, S/It (M ) is then Cohen-Macaulay
of codimension c: Artinian when n = c, and dening a projective scheme of codimension c and
dimension n − c − 1 ≥ 0 in Pn−1 when n ≥ c + 1.

Note that translating both a and b by −a1 leaves A unchanged, so we normalize a1 = 0
throughout; thus rows of A are weakly increasing left-to-right and columns are weakly decreasing
top-to-bottom.
1


By the Eagon-Northcott complex [2], whenever It (M ) is proper of grade c (equivalently

ht(It (M )) = c), the complex

0 −→ Fc −→ Fc−1 −→ · · · −→ F1 −→ S −→ S/It (M ) −→ 0,

(1)

with free modules (1 ≤ q ≤ c)
Fq =

M

M

q−1
t
 X

X
X
S −
bj +
al +
aku ,

J⊆{1,...,m} 1≤k1 ≤···≤kq−1 ≤t
|J|=t+q−1

j∈J

l=1

(2)

u=1

is an exact graded free resolution of S/It (M ). If, in addition, every entry of M belongs to m (i.e.
M has no nonzero constant entries, which holds automatically when ai,j ̸= 0 for all i, j ), then all
dierentials of (1) have entries in m, so (1) is a minimal graded free resolution of S/It (M ). In that
case its Hilbert series is determined solely by A:
HPA (z)
N A (z)
=
,
N A (z) = (1 − z)c HPA (z),
(3)
(1 − z)n
(1 − z)n−c
P
P A d
P
i
A
where N A (z) = 1 + cq=1 (−1)q d βq,d
z , and HPA (z) = si=0 hA
i z (hs ̸= 0) is the h-polynomial.
A
The integer s isPthe degree of HP (z) (and the largest socle degree of an Artinian reduction of
s
A
S/It (M )), and
i=0 hi is the multiplicity (equal to the degree of the projective scheme when
n ≥ c + 1).
A standard graded Cohen-Macaulay quotient S/It (M ) is level if the last free module in its
minimal graded free resolution is generated in a single degree. For c ≥ 2 and a minimal EagonNorthcott resolution (1), Constantinescu and Mateev [1] proved that S/It (M ) is level if and only
if all rows of A are equal, and proved that equal rows imply hA is a log-concave pure O-sequence.
(When c = 1, every proper standard determinantal ideal is principal, hence Gorenstein and level
with h-vector (1, 1, . . . , 1) regardless of row equality; thus c ≥ 2 is necessary, and Section 3 of [1]
imposes c > 2 while treating c = 2 separately.)
Recall that a nite integer vector h = (h0 , . . . , hs ) is a pure O-sequence if it is the Hilbert
function of an Artinian monomial level algebra k[y1 , . . . , yr ]/J , or equivalently the f -vector of a
pure order ideal O ⊆ Mon(y1 , . . . , yr ) whose maximal monomials under divisibility all have degree
s, so that hi = |Oi | and O = Mon(y1 , . . . , yr ) \ J . Every pure O-sequence is awless by Hibi's
theorem [3], meaning hi ≤ hs−i for 0 ≤ i ≤ ⌊s/2⌋. A sequence is strictly log-concave if h2i > hi−1 hi+1
for all 1 ≤ i ≤ s − 1.
In Section 3 of [1] (labeled conj:main in arXiv:1403.1172v1), Constantinescu and Mateev conHSS/It (M ) (z) =

jectured:
If A is a degree matrix without zeros, then hA is a pure O-sequence if and only if A has
equal rows.
They veried this statement for c = 2, when hA
s = 1, when all entries of A are strictly positive, and
when A has only one maximal row (i.e. a1 < a2 ). They also gave codimension-3 examples with two
maximal rows and a3,1 < 0 < a3,2 that are awless yet not pure O-sequences.
We prove that the conjecture is false in codimension c = 4, in the simplest regime not covered
by [1]: t = 3, m = 6, two maximal rows (a = (0, 0, 2)), and b1 = 1.
Remark 1.2 (Literature check and benchmark). A survey of citing literature from 2015 to 2026
(including arXiv math.AC and public conjecture trackers) found no published resolution of this
conjecture. As a regression benchmark for our implementation of the basic double-link recursion in
Section 2 of [1] (labeled Lemma key in arXiv:1403.1172v1) and (2), we reproduce Example A of [1]:
the 4 × 5 degree matrix (c = 2) with a = (0, 0, 4, 4), b = (2, 2, 5, 5, 5), i.e.


2
2 5
2
2 5
A=
−2 −2 1
−2 −2 1

2

5
5
1
1


5
5
,
1
1


yields hA = (1, 2, 3, 4, 5, 6, 4, 4, 4, 2) and (1 − z)2 HPA (z) = 1 − 3z 6 + 2z 7 − 2z 9 + 2z 11 (checked in
verify_zero_float.py and by Lean declaration cm_exA_h_eq_EN).

2 Two Explicit Codimension-4 Counterexamples
Throughout this section we use 1-based indexing for both rows (1, 2, 3) and columns (1, . . . , 6). Let
S = k[x1 , . . . , xn ] with n ≥ 4 over any eld k, and put P := (x1 , x2 , x3 , x4 ) ⊆ S .

Lemma 2.1 (Staircase radical closure). Let R be a commutative ring, let I ⊆ R be an ideal, and
let x1 , x2 , x3 , x4 ∈ R and e1 , e2 , e3 , e4 ≥ 1 satisfy
xe11 , xe44 ∈ I,

xe22 , xe33 ∈ I + (x1 , x4 ).

Then x1 , x2 , x3 , x4 ∈ rad(I). In particular, if R = S = k[x1 , . . . , xn ] (n ≥ 4), P = (x1 , x2 , x3 , x4 ),
and I ⊆ P , then rad(I) = P and hence ht(I) = ht(P ) = 4.
Proof. Since xe11 , xe44 ∈ I , we have x1 , x4 ∈ rad(I). Because rad(I) is an ideal containing both
I and (x1 , x4 ), it contains I + (x1 , x4 ), and hence contains xe22 and xe33 . By idempotence of the
radical, x2 , x3 ∈ rad(I). If R = S and I ⊆ P , then P ⊆ rad(I) ⊆ rad(P ) = P , so rad(I) = P and
ht(I) = ht(rad(I)) = ht(P ) = 4.

Theorem 2.2 (First counterexample A(1) , s = 15). Take t = 3, m = 6, c = 4, a = (0, 0, 2), and

b = (1, 3, 4, 4, 4, 5), with degree matrix and sparse realization over S = k[x1 , . . . , xn ] (n ≥ 4, any
eld k)




1 3 4 4 4 5
x1 x32 x43 x44 0 0
A(1) =  1 3 4 4 4 5 ,
M (1) =  0 x31 x42 x43 x44 0  .
0 0 x21 x22 x23 x34
−1 1 2 2 2 3

Then:
1. A(1) is a valid zero-free degree matrix with positive diagonal (1, 3, 2) and non-equal rows.
2. I3 (M (1) ) is a proper standard determinantal ideal of codimension 4 in S over every eld k
and every n ≥ 4, and its Eagon-Northcott resolution (1) is minimal.
3. Its last free module is F4(1) = S(−13) ⊕ S(−15)2 ⊕ S(−17)3 ⊕ S(−19)4 (Cohen-Macaulay type
10; Artinian-reduction socle degrees 9, 11, 13, 15 with multiplicities 1, 2, 3, 4), so S/I3 (M (1) )
is not level.
4. The h-vector has degree s = 15, multiplicity
hA

(1)

i=0 hi = 850, and equals

P15

= (1, 4, 10, 20, 35, 56, 81, 104, 119, 121, 109, 85, 57, 31, 13, 4),

which is strictly log-concave (minimum ratio 35/32 = 1.09375 at i = 4) and awless.
5. hA

(1)

is a pure O-sequence, equal to the f -vector of the 4-generator pure order ideal
O(1) = (0, 0, 0, 15), (5, 3, 2, 5), (5, 3, 5, 2), (3, 5, 3, 4) ⊆ Mon(y1 , y2 , y3 , y4 )

and to the Hilbert function of the level Artinian monomial quotient k[y1 , y2 , y3 , y4 ]/J (1) , where
J (1) has the 13 minimal generators
J (1) = y36 , y26 , y16 , y3 y46 , y34 y43 , y2 y46 , y1 y46 ,

y33 y45 , y24 y34 , y14 y24 , y24 y45 , y14 y33 y43 , y416 .

Hence A(1) refutes the conjecture of Constantinescu and Mateev [1] for every eld k and every
n ≥ 4 (Artinian at n = 4, and projective of dimension n − 5 ≥ 0 in Pn−1 for n ≥ 5).

3


Proof. (1) Each entry satises A(1)
i,j = bj − ai ̸= 0, rows are weakly increasing, columns are weakly
decreasing, the diagonal is (1, 3, 2) ∈ Z3>0 , and row 3 diers from rows 1 and 2. Every entry of
M (1) lies in SA(1) ∩ P .
i,j

(2) Since every entry of M (1) belongs to P = (x1 , x2 , x3 , x4 ), every 3 × 3 minor lies in P 3 ⊆ P ,
so I3 (M (1) ) ⊆ P . The minors on columns (1, 2, 3) and (4, 5, 6) are upper- and lower-triangular:
(1)

(1)

det M1,2,3 = x1 · x31 · x21 = x61 ,

det M4,5,6 = x44 · x44 · x34 = x11
4 .

Modulo (x1 , x4 ), the submatrices on columns (2, 3, 4) and (3, 4, 5) reduce to
 3

x2 x43 0
 0 x42 x43  ,
0 0 x22

 4

x3 0 0
x42 x43 0  ,
0 x22 x23

9 10
(1) ) + (x , x ), and Lemma 2.1
with determinants x92 and x10
1 4
3 , respectively. Thus x2 , x3 ∈ I3 (M
gives rad(I3 (M (1) )) = P and ht(I3 (M (1) )) = 4. Because every nonzero entry of M (1) has strictly
positive degree, the Eagon-Northcott resolution (1) is minimal. When n ≥ 5, setting B1 =
k[x1 , . . . , x4 ]/I3 (M (1) ) gives S/I3 (M (1) ) ∼
= B1 [x5 , . . . , xn ], so x5 , . . . , xn is a linear regular sequence
preserving the h-vector and dening a codimension-4 scheme of dimension
5 in Pn−1 .
P n −P
(3) For t = 3, c = 4, and a = (0, 0, 2), the unique subset of size 6 has bj − al = 21 − 2 = 19.
By (2), the shifts in F4(1) are 19−(ak1 +ak2 +ak3 ) for 1 ≤ k1 ≤ k2 ≤ k3 ≤ 3. Choosing j ∈ {0, 1, 2, 3}
copies of a3 = 2 leaves 3 − j entries chosen from the two indices {1, 2} (both with a1 = a2 = 0),
which gives exactly


(3 − j) + 2 − 1
2−1

=4−j

multisets of shift 19 − 2j . Hence F4(1) = S(−13) ⊕ S(−15)2 ⊕ S(−17)3 ⊕ S(−19)4 , which has four
distinct shifts (so S/I3 (M (1) ) is not level) and total rank 1 + 2 + 3 + 4 = 10. Subtracting c = 4
gives the socle degrees 9, 11, 13, 15 of the Artinian reduction, with multiplicities 1, 2, 3, 4.
(4) From (2), since a = (0, 0, 2), the degree-generating polynomial of Fq (1 ≤ q ≤ 4) is compactly
given by
Bq (z) = z −2 eq+2 (z b1 , . . . , z b6 )

q−1
X

(4)

(q − j)z −2j ,

j=0

where ed is the d-th elementary symmetric polynomial (indeed, picking j copies of a3 = 2 leaves
(q − 1) − j entries from {1, 2}, giving (q − j) multisets). Evaluating N1 (z) = 1 − B1 (z) + B2 (z) −
B3 (z) + B4 (z) gives the nonzero terms (d, cd ):
{(0, 1), (6, −3), (7, −4), (9, 1), (10, 4), (11, 3), (12, 6),
(13, −2), (15, −5), (16, −5), (17, 3), (18, −3), (19, 4)}.

Exact division hi = d≤i cd i−d+3
(equivalently (1 − z)4 HPA (z) = N1 (z)) yields hA with
3
zero remainder, degree 15, and sum 850. The interior log-concavity dierences h2i − hi−1 hi+1 (i =
1, . . . , 14) are (6, 20, 50, 105, 301, 737, 1177, 1577, 1670, 1596, 1012, 614, 220, 45), all strictly positive,
with minimum ratio 352 /(20 · 56) = 35/32 = 1.09375 at i = 4; the awlessness dierences h15−i − hi
(i = 0, . . . , 7) are (3, 9, 21, 37, 50, 53, 40, 15), all nonnegative.
(5) The four exponent vectors v (1) , . . . , v (4) of O(1) are distinct and all have coordinate sum 15,
so they form an antichain under coordinatewise domination and their downward closure is a pure
order ideal with four maximal monomials. For each nonempty
2, 3, 4}, let mT be the
Q4 subset T ⊆ {1,
(u)
(m
coordinatewise minimum of {v : u ∈ T } and PmT (z) = ℓ=1 (1+z+· · ·+z T )ℓ ). The alternating
P
(1)
sum ∅̸=T (−1)|T |−1 PmT (z) equals HPA (z) identically (giving cardinality 1360 − 662 + 155 − 3 =
P

(1)


4

(1)


850). The complementary monomial ideal is the irreducible intersection
J (1) =

4
\

v

(u)

y11

+1

v

(u)

, y22

+1

v

(u)

, y33

+1

v

(u)

, y44

+1 

u=1

= (y1 , y2 , y3 , y416 ) ∩ (y16 , y24 , y33 , y46 ) ∩ (y16 , y24 , y36 , y43 ) ∩ (y14 , y26 , y34 , y45 ).

Taking coordinatewise least common multiples and removing redundant multiples yields the stated
13 minimal generators (which contain y16 , y26 , y36 , y416 , conrming Artinianity). Because a nonzero
monomial in k[y1 , . . . , y4 ]/J (1) lies in the socle i all its proper multiples lie in J (1) , the socle basis
is precisely the four maximal monomials of O(1) , all of degree 15; thus k[y1 , . . . , y4 ]/J (1) is level of
type 4.

Theorem 2.3 (Second counterexample A(2) , s = 18). Take t = 3, m = 6, c = 4, a = (0, 0, 2), and

b = (1, 3, 4, 4, 5, 7), with degree matrix and sparse realization over S = k[x1 , . . . , xn ] (n ≥ 4, any
eld k)




1 3 4 4 5 7
x1 x32 x43 x44 0 0
A(2) =  1 3 4 4 5 7 ,
M (2) =  0 x31 x42 x43 x54 0  .
−1 1 2 2 3 5
0 0 x21 x22 x33 x54

Then A(2) is valid, zero-free, with positive diagonal (1, 3, 2) and non-equal rows; I3 (M (2) ) ⊆ P
has height 4 and minimal Eagon-Northcott resolution over every eld k and every n ≥ 4; F4(2) =
S(−16) ⊕ S(−18)2 ⊕ S(−20)3 ⊕ S(−22)4 is non-level (type 10; Artinian-reduction socle degrees
12, 14, 16, 18 with multiplicities 1, 2, 3, 4); the h-vector has degree s = 18, multiplicity 1393, and
equals
hA

(2)

= (1, 4, 10, 20, 35, 56, 82, 110, 136, 156, 165, 161, 145, 119, 88, 57, 31, 13, 4),

which is strictly log-concave (minimum ratio 2312/2145 ≈ 1.07785547786 at i = 8) and awless;
(2)
and hA is realized as a pure O-sequence by the 4-generator pure order ideal
O(2) = (0, 0, 0, 18), (6, 2, 4, 6), (6, 2, 7, 3), (2, 5, 3, 8) ⊆ Mon(y1 , y2 , y3 , y4 ),

whose complementary level Artinian monomial ideal J (2) has the 12 minimal generators
J (2) = y26 , y13 y23 , y23 y34 , y17 , y38 , y35 y44 ,

y3 y49 , y2 y49 , y1 y49 , y13 y47 , y34 y47 , y419 .

Proof. The proof follows Theorem 2.2. Every entry of M (2) lies in P , so I3 (M (2) ) ⊆ P . The
triangular minors on columns (1, 2, 3) and (4, 5, 6) are x61 and x14
4 ; modulo (x1 , x4 ), the triangular
minors on columns (2, 3, 4) and (3, 4, 5) are x92 and x11
.
Lemma
2.1 gives rad(I3 (M (2) )) = P
3
P
P
and ht(I3 (M (2) )) = 4. Since bj − al = 24 − 2 = 22, the multiset count 4 − j gives F4(2) =
S(−16) ⊕ S(−18)2 ⊕ S(−20)3 ⊕ S(−22)4 . By (4), the numerator N2 (z) has nonzero terms
{(0, 1), (6, −2), (7, −2), (8, −1), (10, −1), (11, 3), (12, 3), (13, 1),
(14, 3), (17, −2), (18, −2), (19, −5), (20, 3), (21, −3), (22, 4)}.

Exact division by (1 − z)4 yields hA with degree 18 and sum 1393. The interior log-concavity differences are (6, 20, 50, 105, 266, 564, 948, 1336, 1896, 2109, 1996, 1866, 1401, 961, 521, 220, 45) (minimum ratio 1362 /(110 · 156) = 2312/2145 at i = 8), and the awlessness dierences h18−i − hi
(i = 0, . . . , 9) are (3, 9, 21, 37, 53, 63, 63, 51, 29, 0). The four distinct degree-18 generators of O(2)
(2)
form an antichain whose box-polynomial inclusion-exclusion equals HPA (z) (total cardinality
2074 − 836 + 159 − 4 = 1393), and
(2)

J (2) = (y1 , y2 , y3 , y419 ) ∩ (y17 , y23 , y35 , y47 ) ∩ (y17 , y23 , y38 , y44 ) ∩ (y13 , y26 , y34 , y49 )

reduces to the 12 minimal generators listed above, containing y17 , y26 , y38 , y419 .
5


Exact h-vectors (codimension c = 4)
150

A

(1)

A

(2)

(s = 15, ∑h = 850)
(s = 18, ∑h = 1393)

Log-concavity threshold 1
A (min = 1.09375)
A (min = 1.07786)
(1)

1.5
hi2/(hi − 1hi + 1)

125
100
hi

Strict log-concavity ratios

1.6

75
50

(2)

1.4
1.3
1.2
1.1

25

1.0

0
0.0

2.5

5.0

7.5 10.0 12.5 15.0 17.5
Degree i

2

4

6

8 10 12
Interior degree i

14

16

Figure 1: Left: exact h-vectors of the codimension-4 counterexamples A(1) (s = 15, multiplicity
850) and A(2) (s = 18, multiplicity 1393). Right: interior log-concavity ratios h2i /(hi−1 hi+1 ), all
strictly above 1.

3 Pure-Power Decit Threshold and a Codimension-3 Obstruction
Both counterexamples contain a pure power (y415 and y418 ) among the four maximal generators
of O(k) . The next two results show analytically why this pure-power decit mechanism rst becomes feasible at c = 4 and prove a codimension-3 obstruction for two maximal rows. (Note that
Proposition 3.1 gives a necessary numerical condition for pure-power realizations; it does not assert
existence in every codimension c ≥ 5, nor does Theorem 3.2 settle all of codimension 3.)

Proposition 3.1 (Eagon-Northcott tail formula and pure-power slack). Let A = (bj − ai ) ∈

Zt×(t+c−1) (c ≥ 2, 2 ≤ r < t) be a valid zero-free degree matrix with a = (0r , er+1 , . . . , et ) (0 <
er+1P
≤ · · · ≤ et P
), b1 < er+1 < b2 ≤ · · · ≤ bt+c−1 , and µ = #{k > r : ek = er+1 } ≥ 1. Let
t+c−1
s = j=1 bj − tl=1 al − c be the degree of HPA (z) (note s > er+1 ). With the convention nk = 0
for n < k, we have for every 0 ≤ i ≤ er+1 :


 


r+c−2 i+c−1
r + c − 3 i − b1 + c − 1
r+c−3
A
hs−i =
−
+µ
1i=er+1 .
(5)
c−1
c−1
c−2
c−1
c−2

In particular, when r = 2, b1 = 1, e3 = 2, and µ = 1, the decits Di (A) := c i+c−1
− hA
s−i satisfy
c−1
2
D1 (A) = c − 1 and D2 (A) = (c − 1) . By comparison, any pure order ideal O ⊆ Mon(y1 , . . . , yc ) of
degree s with |Os | = c that contains a pure power ycs satises D2 (O) ≥ c+1
2 − 1, yielding the exact
slack


 c+1
 (c − 1)(c − 4)
D2 (A) −
−1 =
,
(6)
2
2

which equals −1 at c = 3, 0 at c = 4, and is strictly positive for all c ≥ 5.
t
Proof. Set e := er+1 , B := t+c−1
j=1 bj , |a| :=
l=1 al , and L := B − |a|. In the minimal EagonNorthcott resolution (2), every summand of Fq (1 ≤ q ≤ c) indexed by J ⊆ {1, . . . , t + c − 1}
(|J| = t + q − 1) and 1 ≤ k1 ≤ · · · ≤ kq−1 ≤ t has shift d = L − δ , where

P

P

δ=

X
j ∈J
/

bj +

q−1
X

aku ≥ 0.

u=1

Note that b1 = a1,1 ≥ 1 and L = ti=1 (bi − ai ) + t+c−1
j=t+1 bj ≥ t + (c − 1)b2 > e (indeed s = L − c ≥
t − 1 + (c − 1)e > e), so the S(0) term has decit strictly larger than e. We classify all summands
of F1 , . . . , Fc with δ ≤ e:
P

P

6


 Because bj > e for every j ≥ 2, the complement J c satises J c ⊆ {1}, so q ∈ {c − 1, c}.
Pc−1
 If q = c (J c = ∅, sign (−1)c ), then δ =
u=1 aku ≤ e. Since al ≥ e > 0 for all l > r ,
either all ku ∈ {1, . . . , r} (giving δ = 0 with multiplicity r+c−2
c−1 ), or exactly one ku lies in
{l > r : al = e} and the remaining c − 2 lie in {1, . . . , r} (giving δ = e with multiplicity
µ r+c−3
c−2 ).

Pc−2
c = {1}, sign (−1)c−1 ), then δ = b +
 If
q
=
c
−
1
(
J
1
u=1 aku ≤ e. Since b1 ≥
 1, we have
Pc−2
r+c−3
a
<
e
,
so
all
k
lie
in
{1,
.
.
.
,
r}
,
giving
δ
=
b
with
multiplicity
(for c = 2,
u
1
k
u
u=1
c−2
the empty multiset has multiplicity 1).

Thus L is the unique maximum shift value in Fc (with multiplicity r+c−2
c−1 ), so s = L − c. By
A −1
s
c L A −1
c
−c
the
identity z HP (z ) = (−1) z iN (z )/(1 − z) and the expansion (1 − z) =
P reversal
j+c−1 j
j≥0
c−1 z , extracting the coecient of z for 0 ≤ i ≤ e yields (5).
Specializing (5) to r = 2, b1 = 1, e3 = 2, µ = 1 gives D1 (A) = c − 1 and D2 (A) = (c − 1)c − (c −
1) = (c − 1)2 . For a pure order ideal O = ⟨ycs , m2 , . . . , mc ⟩ in c variables, ycs has
 only one divisor
c+1
of degree s − 2 (namely ycs−2 ), while each
remaining
generator
has
at
most
divisors of degree
2


c+1
c+1
s − 2. Hence |Os−2 | ≤ 1 + (c − 1) 2 , so D2 (O) ≥ 2 − 1. Therefore


c+1
2 D2 (A) −
+ 1 = 2(c − 1)2 − c(c + 1) + 2 = (c − 1)(c − 4),
2

establishing (6). In both counterexamples of Section 2, c = 4 and D2 = 4 52 − 31 = 9, attaining
the pure-power lower bound with slack 0.

Table 1: Pure-power decit slack from Proposition 3.1 for r = 2, b1 = 1, e3 = 2, µ = 1, also checked
nitely for c = 3, . . . , 12 in verify_zero_float.py.

c+1
c D1 (A) D2 (A)
− 1 Slack (c − 1)(c − 4)/2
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

4
9
16
25
36
49
64
81
100
121

5
9
14
20
27
35
44
54
65
77

-1
0
2
5
9
14
20
27
35
44

In codimension c = 3, not only do pure-power ideals fail: for r = 2 and b1 < e3 ≤ min(2b1 , b2 −
1), no pure order ideal at all can realize hA .

Theorem 3.2 (A codimension-three obstruction for two maximal rows). Let A = (bj − ai ) ∈
Zt×(t+2) (c = 3, t ≥ 3) be a valid zero-free degree matrix with r = 2 equal top rows, normalized as
a = (0, 0, e3 , . . . , et ) (0 < e3 ≤ · · · ≤ et ), such that
b1 < e3 ≤ min(2b1 , b2 − 1).

Then hA is not a pure O-sequence.
Proof. Write
P b := b1 ≥ 1, e := e3 , k := e − b ∈ {1, . . . , b}, and µ := #{l ≥ 3 : el = e} ≥ 1. Note
that s = ti=1 (bi − ai ) + bt+1 + bt+2 − 3 ≥ t + 2b2 − 3 ≥ 2e + 2 > e. Every t × t minor has degree

7


− 1)
)
+1
2
2

Pure-power slack D (A) − (( c

Critical codimension identity (Proposition 3.1)

50

(

c − 1)(c − 4)/2

44

40

35

30

27

20

(1)

10
0

−10

20

Tight threshold (c = 4)
A , A live here
(2)

0

2

4

5

9

5

14

-1
Forbidden
(c=3, -1)

3

6

7
8
9
Codimension c

10

11

12

Figure 2: Pure-power decit slack (c − 1)(c − 4)/2 from Proposition 3.1. At c = 3 the slack is −1
(impossible for pure-power ideals); c = 4 attains the tight threshold 0 realized by A(1) and A(2) .
j+2
at least ti=1 (bi − ai ) ≥ t ≥ 3, so hA
for j ≥ 0 and f (j) := 0 for j < 0, and
1 = 3. Set f (j) :=
2
put Di (h) := 3f (i) − hs−i . By Proposition 3.1 with c = 3 and r = 2, we have hA
s = 3,


P

Di (hA ) = 2f (i − b) (0 ≤ i < e),

De (hA ) = 2f (k) − 2µ ≤ 2f (k) − 2.

(7)

Suppose for contradiction that hA is the f -vector of a pure order ideal O = ⟨m1 , m2 , m3 ⟩ ⊆
p
p
p
Mon(y1 , y2 , y3 ) generated by three distinct monomials mu = y1 u,1 y2 u,2 y3 u,3 of degree s.
Put muv := gcd(mu , mv ), d(mu , mv ) := s − deg muv , m123 := gcd(m1 , m2 , m3 ), and
d(m1 , mS
2 , m3 ) := s − deg m123 . Let δi (mu ) := f (i) − | divs−i (mu )|. Inclusion-exclusion on
Os−i = 3u=1 divs−i (mu ) gives
Di (O) =

3
X
u=1

δi (mu ) +

X

| divs−i (muv )| − | divs−i (m123 )|.

(8)

1≤u<v≤3

Since Di (O) = 0 for 0 ≤ i ≤ b − 1, every individual divisor set has maximum size and pairs are
disjoint in those degrees, forcing pu,ℓ ≥ b − 1 for all u, ℓ and d(mu , mv ) ≥ b for all u < v (including
at b = 1, where this is automatic for distinct monomials). Dene the nonnegative integers
gu,ℓ := pu,ℓ − (b − 1) ≥ 0,

ruv := d(mu , mv ) − b ≥ 0,

r123 := d(m1 , m2 , m3 ) − b ≥ max(r12 , r13 , r23 ) ≥ 0.

For i = b + j with 0 ≤ j ≤ k ≤ b (and b ≥ 1), box inclusion-exclusion gives:
P
P
 δb+j (mu ) = 3ℓ=1 f (j −gu,ℓ )−αu (j), with αu (j) = ℓ<ℓ′ f (j −b−gu,ℓ −gu,ℓ′ ), which vanishes
for j < b and at j = b counts pairs of zero-gap coordinates in mu ;
P
 | divs−b−j (muv )| = f (j − ruv ) − βuv (j), with βuv (j) = 3ℓ=1 f (j − ruv − b − min(gu,ℓ , gv,ℓ )),
which vanishes unless j = b and ruv = 0, in which case βuv (b) = #{ℓ : min(gu,ℓ , gv,ℓ ) = 0};
P
 | divs−b−j (m123 )| = f (j − r123 ) − γ(j), with γ(j) = 3ℓ=1 f (j − r123 − b − minu gu,ℓ ), which
vanishes unless j = b, r123 = 0, and minu gu,ℓ = 0 for some ℓ.

(In all three formulas, higher-order truncation arguments are at most j − 2b ≤ −b < 0 and vanish
identically.)
Let C := #{(u, ℓ) : gu,ℓ = 0}, P := #{u < v : ruv = 0}, and T := 1r123 =0 . At j = 0 (since
b ≥ 1 and b < e), all truncation terms vanish and (7) to (8) yield 2 = Db (O) = C + P − T . Because
8


T = 1 forces r12 = r13 = r23 = 0 and hence P = 3, the triple (C, P, T ) must be one of (2, 0, 0),
(1, 1, 0), (0, 2, 0), or (0, 3, 1).
Notice that for every pair (u, v), the triple intersection divs−e (m123 ) is contained in divs−e (muv ),
so | divs−e (muv )| − | divs−e (m123 )| ≥ 0 always. Evaluating (8) at j = k ≤ b therefore yields
De (O) ≥ 2f (k) − 1 directly in all four cases:
 Case (2, 0, 0). All pair gaps are positive, so reserving any pair
(m123 )| with
Pcancels −| divs−eP
nonnegative remainder. The two zero-gap coordinates satisfy u αu (k) ≤ 1, so u δe (mu ) ≥
2f (k) − 1.
 Case (1, 1, 0). Reserve either of the two positive-gap pairs to cancel −| divs−e (m123 )|. The
single zero-gap coordinate has αu (k) = 0 (contributing ≥ f (k)), and the unique zero-gap pair
satises βuv (k) ≤ C = 1 (contributing ≥ f (k) − 1), giving De (O) ≥ 2f (k) − 1.
 Case (0, 2, 0). Since C = 0, every truncation term vanishes. Reserving the unique positivegap pair to cancel −| divs−e (m123 )|, the two zero-gap pairs contribute 2f (k), giving De (O) ≥
2f (k).
 Case (0, 3, 1). Since C = 0, every truncation term vanishes, and the three zero-gap pairs
minus the triple intersection contribute 3f (k) − f (k) = 2f (k), giving De (O) ≥ 2f (k).

In all four cases (including the boundary k = b and the smallest case b = k = 1), De (O) ≥
2f (k) − 1 > 2f (k) − 2 ≥ De (hA ), contradicting (7).

A Verication, Reproducibility, and Lean 4.36.0 Audit
All computational artifacts are archived in the public MIT-licensed repository
https://github.com/lluiseriksson/determinantal-pure-o-sequence-disproof

(Python and Lean index matrix columns from 0, whereas the paper indexes columns from 1). The
evidential roles are separated as follows:
1. Analytical proofs (no computer dependence): Lemma 2.1, Theorems 2.2 and 2.3 (including the compact Betti formula (4) and irreducible decompositions of J (1) and J (2) ),
Proposition 3.1, and Theorem 3.2.
2. Exact zero-oat script (verify_zero_float.py): computes Eagon-Northcott Betti tables
and h-vectors, cross-checks against the basic double-link recursion of [1], computes direct
sparse Gaussian-elimination Hilbert functions of S/I3 (M (k) ) over F1000003 and F2 , enumerates
all 850 monomials in O(1) and all 1393 in O(2) , veries the minimal generating sets of J (1)
(13) and J (2) (12) in degrees 0 to s + 1, checks Example A of [1], evaluates Proposition 3.1 for
c = 3, . . . , 12 (Table 1) and 32 nite instances of (5), and executes the exhaustive 3-monomial
barrier check in Table 2. Its self-audit reports AST = (0, 0, 0), counting (float_literals,
float_calls, banned_float_imports) in the script's Python source AST (this inspects
source syntax only, not imported library internals).
3. High-precision numerical cross-check (hp_check.py): evaluates Nk (z)/(1 − z)4 against
(k)
HPA (z) at z ∈ {1/3, 1/5, 1/7, 1/11, 1/13, 1/17, 1/19} with mpmath at 50 decimal digits,
obtaining maximum absolute error 5.34552942018 × 10−50 . This is a numerical cross-check
only and does not prove exactness.
4. Unit and negative-control tests (tests/test_determinantal.py): 8 tests run via
pytest -W error, locking in counterexample invariants, exact Table 2 counts and minima,
negative controls (equal-row and zero-entry matrices rejected), and artifact consistency.
9


5. Pure-Init Lean 4.36.0 declarations (lean/DeterminantalPureO.lean): zero Mathlib dependencies, compiled with warningAsError = true and autoImplicit = false, audited by lean/AuditAxioms.lean, and re-checked by leanchecker (fresh kernel mode). Every audited declaration uses only axioms in {propext, Classical.choice, Quot.sound} (no
sorryAx, no custom axiom, no native_decide). Scope boundary: these 46 declarations verify
concrete supplied identities: polynomial divisions (1 − z)4 h = N for supplied numerator lists
(not a Lean construction of the Eagon-Northcott complex), 4-box inclusion-exclusion sums,
symbolic 3 × 3 triangular minor identities over an abstract commutative ring CRing, abstract
radical closure, the slack algebra of Proposition 3.1, and scalar inequalities for Theorem 3.2
(using signed Int in thm32_strict_gap and thm32_case3_barrier). They do not constitute
an end-to-end formalization of Theorems 2.2, 2.3, Proposition 3.1, or Theorem 3.2, nor of
nite-eld Hilbert functions or the minimal generating sets of J (1) and J (2) .
A.1

Reproduction Procedure

From the repository root:
python verify_zero_float.py
python hp_check.py
pytest -W error -v
python scripts/check_tex_parity.py
sha256sum -c SHA256SUMS
cd lean && lake build && lake env lean AuditAxioms.lean
lake env leanchecker DeterminantalPureO # plus fresh-check flag in CI
A.2

Exhaustive Abstract 3-Monomial Barrier Check

Table 2 reports the exact count and minimum De3 over all unordered triples {m1 , m2 , m3} of
distinct degree-d0 monomials in three labeled variables matching the prex Di = 2 i−b21 +2 for
0 ≤ i < e3 , for 1 ≤ b1 ≤ 3 and b1 < e3 ≤ 2b1 . (Note that d0 tests the abstract combinatorial
barrier and need not satisfy the stronger determinantal lower bound s ≥ b1 + 3e3 + 1.) The script
uses only two exact lossless necessary lters: (i) pu,ℓ ≥ b1 − 1 and δi (pu ) ≤ 2 i−b21 +2 for 0 ≤ i < e3
P
(by the union bound), and (ii) d(pu , pv ) ≥ b1 and 3u=1 δb1 (pu ) ≤ 2 (since P − T ≥ 0 at i = b1 ).
For (b1 , e3 ) = (3, 5) at d0 = 16, the triple (2, 4, 10), (4, 8, 4), (8, 2, 6) attains D5 = 15 (and D4 = 6
for (3, 4)); for (2, 4) at d0 = 14, (1, 4, 9), (1, 9, 4), (6, 4, 4) attains D4 = 12.
d0 +2

Table 2: Exhaustive abstract 3-monomial barrier check over all ( 32 ) unordered triples (280840
at d0 = 14; 585276 at d0 = 16) in verify_zero_float.py.
(b1 , e3 ) d0 Matching triples min De3 Bound 2f (k) − 1 CM max 2f (k) − 2
(1, 2)
(2, 3)
(2, 4)
(3, 4)
(3, 5)
(3, 6)

A.3

14
14
14
16
16
16

73920
23191
3574
8793
255
0

5
6
12
6
15
none

5
5
11
5
11
19


4
4
10
4
10
18

Complete List of Audited Lean 4.36.0 Declarations

The le lean/AuditAxioms.lean runs #print axioms on the following 46 declarations in namespace DeterminantalPureO:
10


binom_zero_right, binom_eq_zero_of_lt, binom_self, binom_one_right, two_mul_binom_two,
tri_formula, tri_mono, A1_valid, A1_h_eq_EN, A1_h_sum, A1_h_len, A1_strictLC,
A1_flawless, O1_all_deg15, O1_antichain, O1_f_eq_h1, A1_F4_nonlevel, A2_valid,
A2_h_eq_EN, A2_h_sum, A2_h_len, A2_strictLC, A2_flawless, O2_all_deg18, O2_antichain,
O2_f_eq_h2, A2_F4_nonlevel, cm_exA_h_eq_EN, CRing.det3_upper_tri, CRing.det3_lower_tri,
CRing.M1_det012, CRing.M1_det345, CRing.M1_det123_at_x1x4_zero,
CRing.M1_det234_at_x1x4_zero, CRing.M2_det012, CRing.M2_det345,
CRing.M2_det123_at_x1x4_zero, CRing.M2_det234_at_x1x4_zero,
CRing.staircase_radical_closure, prop31_slack_twice, prop31_slack_c3, prop31_slack_c4,
prop31_slack_pos, thm32_case12_barrier, thm32_case3_barrier, thm32_strict_gap.

References
[1] A. Constantinescu and M. Mateev, Determinantal schemes and pure O-sequences, J. Pure Appl.
Algebra 219(9) (2015), 3873 to 3888. arXiv:1403.1172v1.
[2] J. A. Eagon and D. G. Northcott, Ideals dened by matrices and a certain complex associated
with them, Proc. Roy. Soc. London Ser. A 269 (1962), 188 to 204.
[3] T. Hibi, What can be said about pure O-sequences?, J. Combin. Theory Ser. A 50(2) (1989),
319 to 322.

11
