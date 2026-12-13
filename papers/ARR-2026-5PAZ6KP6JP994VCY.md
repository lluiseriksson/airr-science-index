# Rank-2 Relative Hermite--Biehler Dominance in S_4, Qubit SIC-POVM Rigidity, Direct-Sum Fock Additivity, and the Sharp 1/6 Balanced Five-Vector Quadrupole Floor

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/](https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/ARR-2026-5PAZ6KP6JP994VCY-v2.pdf](https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/ARR-2026-5PAZ6KP6JP994VCY-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5PAZ6KP6JP994VCY` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Hermite-Biehler, Immanants, Permanents, SIC-POVM, Spherical designs, Bloch quadrupole, Bosonic Fock space, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265paz6kp6jp994vcy.v2](https://n2t.net/ark:/77985/a1arr20265paz6kp6jp994vcy.v2)

## How to Cite

> Lluis Eriksson (2026). Rank-2 Relative Hermite--Biehler Dominance in S_4, Qubit SIC-POVM Rigidity, Direct-Sum Fock Additivity, and the Sharp 1/6 Balanced Five-Vector Quadrupole Floor. AIRR.SCIENCE, ARR-2026-5PAZ6KP6JP994VCY (v2). https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/

```bibtex
@article{arr_2026_5paz6kp6jp994vcy,
  author  = {Lluis Eriksson},
  title   = {{Rank-2 Relative Hermite--Biehler Dominance in S_4, Qubit SIC-POVM Rigidity, Direct-Sum Fock Additivity, and the Sharp 1/6 Balanced Five-Vector Quadrupole Floor}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PAZ6KP6JP994VCY (v2)},
  url     = {https://airr.science/papers/ARR-2026-5PAZ6KP6JP994VCY/},
}
```

## Abstract

Upgrades ARR-2026-5PAZ6KP6JP994VCY v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV100Rank2S4HBSICAdditivityPinch.lean, 29/29 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov100.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5PAZ6KP6JP994VCY v2 · arr:version:df519039-01db-40ae-a10d-2fb44ec3a890 · 8 Dec 2026

Rank-2 Relative Hermite–Biehler Dominance in S4,
Qubit SIC-POVM Rigidity, Direct-Sum Fock
Additivity, and the Sharp 61 Balanced Five-Vector
Quadrupole Floor
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
We establish four self-contained theorems unifying rank-2 relative Hermite–Biehler immanant dominance in S4 with exact spherical-design rigidity in the bosonic Fischer–Fock
program on the Hermitian positive semidefinite cone H+
n.
First (Theorem 2.1), for every Y ∈ H+
4 , we derive directly from S4 character values and
S3 -restriction vanishing the splitting d(2,2) (I4 + itY ) = Φ2 (I4 + itY ) − det(I4 + itY ) + t4 K4 (Y ),
where
X
K4 (Y ) = 2
det(Y [I]) det(Y [I c ]) − 2Φ2 (Y ),
{I,I c }∈P2
(2,2)

C2

(Φ )

(Y ) = C2 2 (Y ) − tr(Y ) K4 (Y ).

For every rank-≤ 2 matrix Y = λ1 vv ∗ + λ2 uu∗ ∈ H+
4 with arbitrary eigenvalues λ1 , λ2 ≥ 0, a
four-line Plücker-free Cauchy–Schwarz and AM–GM argument establishes the sharp inequality
(2,2)
(Φ )
C2 (Y ) ≥ 12 C2 2 (Y ) ≥ 0, attained on λ21 J2 ⊕ λ22 J2 for all λ1 , λ2 > 0.
Second (Lemma 3.1, Theorem 3.2, Proposition 3.3), after giving a self-contained Pauli–
Bloch derivation of rank-2 permanents and the universal quadrupole E4 identity for n ≤ 5,
∗
we prove that every equal-diagonal rank-≤ 2 matrix Y = c VP
V ∈ H+
0, unit columns
4 (c >P
1
2
2
T
v1 , . . . , v4 ∈ C with Bloch vectors b1 , . . . , b4 ∈ S , s :=
b
,
Q
:=
i
i
i (bi bi − 3 I3 ),
1
T
2
T := ss − 3 ∥s∥ I3 ) obeys the exact double-zero sum-of-squares identity
(3,1)

C2

(Φ )
4

(Y ) − 43 C2 2 (Y )
1
1 2
3X
1
=
Q
−
T
+
∥bi × s∥2 + ∥s∥2 16 − ∥s∥2 ≥ 0.
5
c
2
4 F 4 i=1
16

Equality holds if and only if all three nonnegative summands vanish simultaneously, which
occurs precisely at rank-1 (Y ∼ cJ4 ) or at a qubit SIC-POVM (regular tetrahedron on S 2 ,
(3,1)
(Φ )
s = 0, Q = 0). We further extend C2
≥ 43 C2 2 to the arbitrary-diagonal zero-column
boundary Y = Y3 ⊕ 01 (with the stronger sharp constant 53 ) and to arbitrary diagonally
weighted qubit SIC-POVMs D1/2 GSIC D1/2 , while leaving general unequal-diagonal rank-2
and higher-rank matrices open.
Third (Theorem 4.1), we prove exact direct-sum additivity RFock (A ⊕ B) = RFock (A) +
⊕b
RFock (B) for RFock (Y ) := n − S(Y )/ per(Y ). Using block sums G⊕a
⊕ Im , this
SIC ⊕ Y3
ν
yields the upper bound inf rank(Y )=r RFock (Y ) ≤ 2 (ν := n − r) across the half-cone regime
r ≥ ν + (ν mod 2).
Fourth (Theorem 4.2, our main Version 2 upgrade), we prove the exact sharp balanced
P5
five-vector quadrupole floor on S 2 : every five unit vectors b1 , . . . , b5 ∈ S 2 with i=1 bi = 0
satisfy
1
∥Q∥2F ≥ ,
6

1


with equality if and only if {b1 , . . . , b5 } is a regular triangular bipyramid (two antipodal poles
plus an orthogonal equatorial equilateral triangle). The proof combines a Moore–Penrose
pseudoinverse Cauchy–Schwarz trace bound on G = BB T with an elementary centered cubic
discriminant identity and exact rational AM–GM quadratic reduction. Consequently, every
rank-2 Gram matrix Y = V ∗ V ∈ H+
5 with nonzero columns (Yii > 0) and balanced Bloch
vectors obeys the sharp bound RFock (Y ) ≥ 74 with unique triangular bipyramid equality,
7
closing 100% of the gap between the 2-design relaxation 98
57 and 4 (superseding the non-sharp
25
3598
216 / 2067 pinch of Version 1).
All exact Q[i] and Q[ω] matrix identities—including concrete extremal and non-extremal
balanced 5 × 5 rank-2 Gram matrices—are independently verified by a pure-stdlib zero-float
Python suite (AST=(0,0,0), 3/3 read-only pytest checks, SHA256_16=7dc6310f76cde9f6),
accompanied by 29 standalone zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.
choice, 0 warnings) covering S4 permutation tables, concrete 4×4 Gaussian-integer immanants,
5 × 5 Eisenstein-integer bipyramid permanents, 3D vector Lagrange identities, and end-to-end
composed algebraic certificates for Theorems 2.1–4.2.

1

Introduction

Let H+
n denote the cone of n × n complex Hermitian positive semidefinite matrices. For any
partition λ ⊢ n with irreducible Sn -character χλ , the associated immanant is
dλ (A) :=

X

χλ (σ)

n
Y

Ai,σ(i) .

i=1

σ∈Sn

Classical inequalities comparing immanants on H+
n —notably Schur’s determinant floor, Lieb’s
permanent dominance theorem [7], Marcus’s permanent analogue of Hadamard’s inequality [8],
and hook-immanant dominance orderings [6, 9]—motivate studying the relative Hermite–Biehler
polynomial
Im dλ (In + itY ) det(In − itY ) =


n−1
X

(λ)

Ck (Y ) t2k+1 ,

t ∈ R,

(1)

k=1
(λ)

where Ck (Y ) ∈ R is homogeneous of degree 2k + 1 in Y . For n = 4, the hook partitions (2, 1, 1)
and (3, 1) yield the second and third hook immanants Φ2 := d(2,1,1) and Φ3 := d(3,1) , while the sole
non-hook non-trivial partition is λ = (2, 2). Motivating background in companion preprints [2, 4]
(λ)
(λ)
shows that boundary coefficients C1 and Cn−1 as well as all coefficients of Φ2 are nonnegative on
+
Hn , whereas partitions of excess n − ℓ(λ) ≥ 3 fail all-k positivity; at n = 4, the interior coefficient
k = 2 for the two excess-2 partitions λ = (2, 2) and λ = (3, 1) is therefore the central testing
ground. Every proof in the present manuscript is completely self-contained and does not rely on
any unrefereed companion record.
In parallel, for any Y ∈ H+
n with per(Y ) > 0, the bosonic Fischer–Fock ratio
RFock (Y ) := n −

S(Y )
,
per(Y )

S(Y ) :=

n
X

Yii per Y [{i}c ] ,


(2)

i=1

aggregates the normalized Lieb permanent defects 1 − Yii per(Y [{i}c ])/ per(Y ) ≥ 0 [7]. On
2×n with nonzero columns), the
rank-2 Gram matrices Y = V ∗ V ∈ H+
n (V = [v1 , . . . , vn ] ∈ C
1
normalized column states ρj = vj vj∗ /∥vj ∥2 = 2 (I2 + bj · σ) map Y to an n-point configuration
{b1 , . . . , bn } ⊂ S 2 on the Bloch sphere, linking permanent optimization directly to spherical
2-designs [1, 5] and qubit symmetric informationally complete POVMs (SIC-POVMs) [10, 11].
Our four main contributions—each proved from first principles below—are:
(2,2)

1. All-Rank-2 Dominance for C2
(Section 2, Theorem 2.1): A self-contained S4
character splitting and S3 -branching derivation followed by a four-line Plücker-free Cauchy–
(2,2)
(Φ )
Schwarz and AM–GM proof of C2 (Y ) ≥ 12 C2 2 (Y ) ≥ 0 for every rank-≤ 2 matrix
2


Y ∈ H+
4 with arbitrary eigenvalues λ1 , λ2 ≥ 0, with complete pair-by-pair equality analysis
on λ21 J2 ⊕ λ22 J2 .
2. Self-Contained Pauli–Bloch Calculus and Double-Zero Qubit SIC-POVM Rigidity
(3,1)
for C2
(Section 3, Lemma 3.1, Theorem 3.2, Proposition 3.3): A self-contained
derivation of rank-2 permanents and the universal quadrupole E4 identity for n ≤ 5; the exact
(3,1)
(Φ )
double-zero Bloch–quadrupole SOS proving C2 (Y ) ≥ 43 C2 2 (Y ) ≥ 0 on all equal-diagonal
+
rank-≤ 2 matrices Y ∈ H4 with full simultaneous-vanishing rigidity characterization (rank-1
or qubit SIC-POVM); and two exact unequal-diagonal extensions (zero-diagonal boundary
with constant 53 , and arbitrary diagonally weighted SIC-POVMs with constant 43 ).
3. Direct-Sum Additivity and Half-Cone Upper-Bound Extremizers (Section 4,
Theorem 4.1): Exact additivity RFock (A ⊕ B) = RFock (A) + RFock (B) and explicit block⊕b
direct-sum matrices G⊕a
⊕ Im proving inf rank(Y )=r RFock (Y ) ≤ n−r
across r ≥
SIC ⊕ Y3
2
ν + (ν mod 2).
4. Sharp 16 Balanced Five-Vector Quadrupole Floor and Unique Regular Triangular
25
Bipyramid Rigidity (Section 4, Theorem 4.2): Upgrading Version 1’s non-sharp 216
1
2
2
pinch to the exact sharp bound ∥Q∥F ≥ 6 for all balanced 5-point unit frames on S (giving
a quantitative, sharp strengthening of the non-existence of 5-point spherical 2-designs on
S 2 [1, 5]), yielding RFock (Y ) ≥ 74 with unique regular triangular bipyramid equality and 100%
7
closure of the gap from 98
57 to 4 .

2

Exact K4 Character Splitting and Plücker-Free All-Rank-2
(2,2)
Dominance for C2

For Y ∈ H+
denote the elementary symmetric polynomials in
4 , let er := er (Y ) (1 ≤ r ≤ 4)
P
the eigenvalues of Y , di := Yii ≥ 0, dI := r∈I dr , and mI := det(Y [I]) ≥ 0 for each 2-subset
I ⊂ {1, 2, 3, 4}. Let
P2 :=

{{1, 2}, {3, 4}}, {{1, 3}, {2, 4}}, {{1, 4}, {2, 3}}


be the three complementary partitions of {1, 2, 3, 4} into pairs.
(2,2)

Theorem 2.1 (Exact K4 Character Splitting and All-Rank-2 Dominance for C2

). Let Y ∈ H+
4.

(a) (Self-Contained All-H+
4 Character and Branching Splitting.) Define K4 (Y ) := d(2,2) (Y ) −
Φ2 (Y ) + det(Y ). Then
K4 (Y ) = 2

det(Y [I]) det(Y [I c ]) − 2Φ2 (Y ),

X

(3)

{I,I c }∈P2

d(2,2) (I4 + itY ) = Φ2 (I4 + itY ) − det(I4 + itY ) + t4 K4 (Y )

(∀ t ∈ R),

(4)

and the interior relative Hermite–Biehler coefficients obey
(2,2)

C2

(Φ )

(Φ )

(Y ) = C2 2 (Y ) − tr(Y ) K4 (Y ),

C2 2 (Y ) = e2

X

(5)


dI c mI − e1 Φ2 (Y ) + 3e1 e4 − e3 e2 + 2

X


di dj .

(6)

1≤i<j≤4

|I|=2

(b) (Four-Line Plücker-Free Dominance for Arbitrary Rank-≤ 2 Matrices.) If rank(Y ) ≤ 2 (i.e.
Y = λ1 vv ∗ + λ2 uu∗ for orthonormal v, u ∈ C4 and arbitrary eigenvalues λ1 , λ2 ≥ 0), then
(2,2)

C2
(2,2)

Equality C2

1 (Φ2 )
C
(Y ) ≥ 0.
2 2

(Y ) ≥

(Φ )

(7)

(Y ) = 12 C2 2 (Y ) > 0 is attained on Y = λ21 J2 ⊕ λ22 J2 for every λ1 , λ2 > 0.
3


Proof. Part (a). On the five conjugacy classes ((14 ), (2, 12 ), (2, 2), (3, 1), (4)) of S4 , the irreducible
characters take values
χ(2,2) = (2, 0, 2, −1, 0),

χ(2,1,1) = (3, −1, −1, 0, 1),

χ(14 ) = (1, −1, 1, 1, −1).

Expanding {I,I c }∈P2 det(Y [I]) det(Y [I c ]) yields a class function ψpairs with values (3, −1, 1, 0, 0):
the identity fixes all three pair partitions with sign +1; each transposition lies in the unique pair
partition coupling its moved indices with sign −1; each double transposition lies in the unique
partition pairing its two 2-cycles with sign (−1)(−1) = +1; and 3- and 4-cycles belong to none.
Comparing class by class gives
P

χ(2,2) − χ(2,1,1) + χ(14 ) = (0, 0, 4, 0, −2) = 2ψpairs − 2χ(2,1,1)
(verified across all 24 permutations of S4 in Lean 4: OV100.s4_K4_character_identity_all_
24), establishing (3).
To prove (4) directly from first principles, expand any immanant as
dλ (I4 + itY ) =

4
X

(it)r

X

r=0

dλ↓Sr Y [S] ,


|S|=r

where λ ↓ Sr denotes the restriction of χλ to permutations fixing {1, 2, 3, 4} \ S pointwise.
Any permutation σ fixing at least one index has cycle type in {(14 ), (2, 12 ), (3, 1)}, on which
χ(2,2) − χ(2,1,1) + χ(14 ) = (0, 0, 0) vanishes identically (Lean 4: OV100.s4_K4_vanishes_on_S3).
Hence every (it)r term for r ∈ {0, 1, 2, 3} cancels, leaving only (it)4 K4 (Y ) = t4 K4 (Y ) and proving
(4).
Multiplying (4) by det(I4 − itY ) = 1 − ie1 t − e2 t2 + ie3 t3 + e4 t4 and extracting Im[t5 ] yields (5),
since det(I4 + itY ) det(I4 − itY ) is real for all t ∈ R and Im[t4 K4 (Y ) det(I4 − itY )]t5 = −e1 K4 (Y ).
P
For (6), note that χ(2,1,1) + χ(14 ) = (4, −2, 0, 1, 0) equals the induced character 4i=1 IndSS4{i}c (sgn),
so
4
X

Φ2 (I4 + itY ) + det(I4 + itY ) =

(1 + itdi ) det I3 + itY [{i}c ] .


i=1


(i)
(i)
(i)
Writing er := er (Y [{i}c ]) (r = 1, 2, 3), the coefficient of t5 in Im (1 + itdi )(1 + ie1 t − e2 t2 −

(i)
ie3 t3 )(1 − ie1 t − e2 t2 + ie3 t3 + e4 t4 ) is
(i)

(i)

(i)

(i)

(i)

(i)

(di + e1 )e4 − (e2 + di e1 )e3 + (e3 + di e2 )e2 − (di e3 )e1 .
(i)

(i)

Summing over i = 1, 2, 3, 4 using i di = e1 , i e1 = 3e1 , i e2 = 2e2 ,
P
P
P
P
(i)
(i)
2 i<j di dj , i di e2 = |I|=2 dI c mI , and i di e3 = Φ2 (Y ) + e4 gives
P


(Φ )

C2 2 (Y ) = 4e1 e4 − e3 2e2 + 2

P

X

P


di dj + e2 e3 +

i<j

P

P
(i)
(i)
i e3 = e3 ,
i di e1 =


dI c mI − e1 (Φ2 (Y ) + e4 ),

X
|I|=2

which simplifies immediately to (6).
(2,2)

(Φ )

Part (b). If λ1 λ2 = 0, then rank(Y ) ≤ 1 and C2 (Y ) = C2 2 (Y ) = 0. Assume λ1 , λ2 > 0,
write Y = λ1 vv ∗ + λ2 uu∗ with ∥v∥ = ∥u∥ = 1, v ⊥ u, and set P := vv ∗ + uu∗ . Since rank(Y ) = 2,
we have e3 = e4 = Φ2 (Y ) = 0, e1 = λ1 + λ2 , e2 = λ1 λ2 , and by Cauchy–Binet mI = λ1 λ2 |pI |2 ,
where pI := va ub − vb ua for I = {a, b}. Equations (3) and (6) reduce to
K4 (Y ) = 2(λ1 λ2 )2

X

(Φ )

C2 2 (Y ) = (λ1 λ2 )2 λ1 F (v) + λ2 F (u) ,

|pI |2 |pI c |2 ,


{I,I c }∈P2

where F (v) := {I,I c }∈P2 (1 − sI )|pI |2 + sI |pI c |2 with sI :=
P
2
r∈I |ur | ∈ [0, 1] (so sI c = 1 − sI , tI c = 1 − tI ).
P


4

2
r∈I |vr |

P

∈ [0, 1] and tI :=


For each complementary pair {I, I c } ∈ P2 , two-term Cauchy–Schwarz gives
|pI |2 = |va ub − vb ua |2 ≤ |va |2 + |vb |2 |ua |2 + |ub |2


= sI tI ,

|pI c |2 ≤ (1 − sI )(1 − tI ).

Multiplying
these bounds and using tI (1 − tI ) ≤ 14 yields |pI |2 |pI c |2 ≤ 14 sI (1 − sI ), hence
p
2 sI (1 − sI ) ≥ 4|pI ||pI c |. Applying AM–GM gives
q

(1 − sI )|pI |2 + sI |pI c |2 ≥ 2 sI (1 − sI ) |pI | |pI c | ≥ 4 |pI |2 |pI c |2

(8)

(certified radical-free in Lean 4 as OV100.rank2_pair_cs_amgm_sharp). Summing (8) over
P
{I, I c } ∈ P2 yields F (v) ≥ 4 {I,I c } |pI |2 |pI c |2 = 2K4 (P ), and by symmetry F (u) ≥ 2K4 (P ).
(Φ )

Combining with λ1 , λ2 ≥ 0 gives C2 2 (Y ) ≥ 2(λ1 + λ2 )(λ1 λ2 )2 K4 (P ) = 2 tr(Y )K4 (Y ), which by
(5) is equivalent to (7) (composed end-to-end in Lean 4: OV100.rank2_c22_dominance_end_to_
end).
For equality on Y = λ21 J2 ⊕ λ22 J2 (λ1 , λ2 > 0), take v = √12 (1, 1, 0, 0)T and u = √12 (0, 0, 1, 1)T :
• For the vanishing complementary partition {{1, 2}, {3, 4}}: s{1,2} = 1, t{1,2} = 0, and
p{1,2} = p{3,4} = 0, so every term in (8) is identically 0 = 0 = 0.
• For the two non-degenerate complementary partitions {{1, 3}, {2, 4}} and {{1, 4}, {2, 3}}: all
four minors satisfy |pI |2 = 14 and sI = tI = 12 , so (8) attains 12 · 14 + 12 · 14 = 14 = 4 · 14 · 41 with
exact equality.
(2,2)

Hence F (v) = F (u) = 12 = 2K4 (P ) > 0 and C2

3

(Φ )

(Y ) = 12 C2 2 (Y ) = 14 (λ1 + λ2 )(λ1 λ2 )2 > 0.

Pauli–Bloch Calculus and Double-Zero Qubit SIC-POVM
(3,1)
Rigidity for C2

We first give a completely self-contained derivation of the rank-2 Bloch permanent and quadrupole
identities used throughout Sections 3 and 4.
Lemma 3.1 (Self-Contained Pauli–Bloch Representation for n ≤ 5 and Universal E4 Identity).
2×n ) with positive
Let Y = V ∗ V ∈ H+
n be a rank-≤ 2 Gram matrix (V = [v1 , . . . , vn ] ∈ C
diagonals di := ∥vi ∥2 > 0. Write ui := vi /∥vi ∥ ∈ C2 , G := U ∗ U (so Y = D1/2 GD1/2 with
D = diag(d1 , . . . , dn )), and let bi := u∗i σui ∈ S 2 be the unit Bloch vectors (so ρi := ui u∗i =
1
2 (I2 + bi · σ)). Define
s :=

n
X

bi ,

M :=

i=1

E2 :=

X

n
X

Q := M −

bi bTi ,

i=1

bi · bj ,

E4 :=

1≤i<j≤n

X

n
I3 ,
3

(bi · bj )(bk · bℓ ).

{{i,j},{k,ℓ}}
disjoint pairs

Then:
n
(a) (Positive Diagonal Invariance.) per(Y ) =
i=1 di per(G) and S(Y ) =
RFock (Y ) = RFock (G) whenever di > 0 for all i.

Q


Qn


i=1 di S(G); hence

(b) (Universal All-n Quadrupole E4 Identity.) For every n ≥ 4, E2 = 21 (∥s∥2 − n) and
E4 =


1
1
n2  1  T
n
3
(∥s∥2 − n)2 + ∥Q∥2F +
− s Qs + ∥s∥2 + ∥s∥2 − n.
8
4
3
2
3
4

(9)

In particular, at n = 4: E4 = 13 − 23 ∥s∥2 + 18 ∥s∥4 + 14 ∥Q∥2F − 12 sT Qs; and at n = 5 with s = 0:
1
2
E2 = − 25 and E4 = 35
24 + 4 ∥Q∥F .
5


(c) (Exact Rank-2 Permanents for n ∈ {3, 4, 5}.)
n=3:
n=4:
n=5:

per(G) = 3 + E2 ,
15 5
1
per(G) =
+ E2 + E4 ,
2
2
2
45 15
3
per(G) =
+ E2 + E4 ,
2
2
2

(10)
S(G) = 12 + 2E2 ,
S(G) =

(11)

75 15
1
+ E2 + E4 .
2
2
2

(12)

Consequently, for balanced n = 5 (s = 0, q := ∥Q∥2F ),
per(Y )
95 3
=
+ q,
16 8
i=1 di

S(Y )
935 1
=
+ q,
48
8
i=1 di

Q5

RFock (Y ) = 5 −

Q5

935 + 6q
.
285 + 18q

(13)

Proof. (a) By row and column multilinearity of the permanent, per(D1/2 GD1/2 ) = ( i di ) per(G),
Q
Q
and similarly di per(Y [{i}c ]) = di ( j̸=i dj ) per(G[{i}c ]) = ( j dj ) per(G[{i}c ]).
P
(b) Since ∥bi ∥2 = 1, ∥s∥2 = n + 2E2 , so E2 = 12 (∥s∥2 − n). Squaring E2 = i<j bi · bj
partitions ordered pairs of edges {i, j}, {k, ℓ} into identical edges, adjacent edges sharing one
vertex, and disjoint edges (counted twice):
Q

E22

n X
2 X
X
1X
=
(bi · bj )2 +
bi · bj −
(bi · bj )2 + 2E4 .
2 i̸=j
i=1
j̸=i
j̸=i


Now i̸=j (bi ·bj )2 = tr(M 2 )−n and j̸=i bi ·bj = bi ·s−1, so i (bi ·s−1)2 = sT M s−2∥s∥2 +n.
Solving for E4 yields E4 = 12 E22 + 14 (tr(M 2 ) − n) − 12 (sT M s − 2∥s∥2 + n). Substituting tr(M 2 ) =
2
∥Q∥2F + n3 and sT M s = sT Qs + n3 ∥s∥2 gives (9).
Q
(c) For any k-cycle c = (i1 · · · ik ), kr=1 Gir ,ir+1 = tr(ρi1 · · · ρik ). Because 3 + 3 = 6 > 5, every
permutation σ ∈ Sn with n ≤ 5 contains at most one cycle of length ≥ 3, while every 1- or 2-cycle
has real trace (1 and 12 (1 + bi · bj )). Pairing each σ with σ −1 (which conjugates the cycle product)
P
Q
Q
therefore gives per(G) = σ∈Sn c∈σ Re tr( j∈c ρj ). Using σa σb = δab I2 + iεabc σc , traces of odd
products of Pauli matrices are purely imaginary, while
P

P

tr(I2 ) = 2,

P

tr (ba · σ)(bb · σ) = 2(ba · bb ),


tr (ba · σ)(bb · σ)(bc · σ)(bd · σ) = 2 (ba · bb )(bc · bd ) − (ba · bc )(bb · bd ) + (ba · bd )(bb · bc ) .


Hence a k-cycle contributes21−k 1 + r<s bir · bis + r<s<t<u [(bir · bis )(bit · biu ) − (bir · bit )(bis ·
biu ) + (bir · biu )(bis · bit )] . Summing over all cycle types of Sn :
P

P

• n = 3 (types (13 ), (2, 1), (3) with counts 1, 3, 2): constant 1 + 32 + 24 = 3; E2 -coefficient
1
1
2 + 2 · 4 = 1, giving (10).
• n = 4 (types (14 ), (2, 12 ), (2, 2), (3, 1), (4) with counts 1, 6, 3, 8, 6): summing over the 6 oriented
4-cycles (3 unoriented pairs) cancels the minus signs in the 4-Pauli trace, giving 2 · 18 (+1)
per matching, while the three (2, 2) involutions contribute 14 per matching. Thus constant
1
1
1
1
5
1
1
1
= 1 + 3 + 34 + 2 + 34 = 15
2 , E2 -coeff = 2 + 4 + 4 · 4 + 6 · 8 = 2 , E4 -coeff = 4 + 4 = 2 . Summing
(10) over all four 3-subsets yields S(G) = 4 · 3 + 2E2 = 12 + 2E2 , proving (11).
• n = 5 (types (15 ), (2, 13 ), (2, 2, 1), (3, 12 ), (3, 2), (4, 1), (5) with counts 1, 10, 15, 20, 20, 30, 24):
24
15
for any fixed pair, the counts in these classes give E2 -coefficient 12 + 34 + 32 +( 14 + 34 )+ 18
8 + 16 = 2 ;
for any fixed disjoint pair matching, (2, 2, 1) contributes 14 , (3, 2) contributes 4 · 81 = 12 (2
choices of which pair forms the 2-cycle times 2 orientations of the 3-cycle), (4, 1) contributes 14 ,
1
and (5) contributes 8 · 16
= 12 (each of the 3 cyclic orders on the 4 vertices occurs in 8 oriented
5-cycles, summing with signs +1 + 1 − 1 = +1), giving E4 -coefficient 14 + 12 + 14 + 12 = 32 ; and
5
15
3
45
the constant term is 1 + 5 + 15
4 + 5 + 2 + 4 + 2 = 2 . Summing (11) over all five 4-subsets
5
1
75
15
1
yields S(G) = 5 · 15
2 + 3 · 2 E2 + 2 E4 = 2 + 2 E2 + 2 E4 , proving (12).
6


1
Substituting E2 = − 25 and E4 = 35
24 + 4 q into (12) yields (13).

We now turn to the second excess-2 partition λ = (3, 1) of S4 (Φ3 := d(3,1) ). For any
equal-diagonal rank-≤ 2 matrix Y = c V ∗ V ∈ H+
(c > 0, unit columns v1 , . . . , v4 ∈ C2 with
P4 4
P4
4
2
T
Bloch vectors b1 , . . . , b4 ∈ S ), let s :=
i=1 bi , M :=
i=1 bi bi , Q := M − 3 I3 , and
T := ssT − 31 ∥s∥2 I3 .
Theorem 3.2 (Double-Zero Bloch–Quadrupole Identity and Qubit SIC-POVM Rigidity for
(3,1)
C2 ). Let Y = c V ∗ V ∈ H+
4 (c > 0) be any equal-diagonal rank-≤ 2 matrix with unit columns
v1 , . . . , v4 ∈ C2 and Bloch vectors b1 , . . . , b4 ∈ S 2 . Then
(3,1)

C2

(Φ )

4

(Y ) − 43 C2 2 (Y )
1
1 2
3X
1
=
Q− T
+
∥bi × s∥2 + ∥s∥2 16 − ∥s∥2 ≥ 0.
5
c
2
4 F 4 i=1
16
(3,1)

(14)

(Φ )

Consequently, C2 (Y ) ≥ 34 C2 2 (Y ) ≥ 0, and equality holds if and only if all three nonnegative
P
terms vanish simultaneously (Q − 14 T = 0, 4i=1 ∥bi × s∥2 = 0, and ∥s∥2 (16 − ∥s∥2 ) = 0), which
occurs in precisely two cases:
(i) rank(Y ) = 1 (∥s∥2 = 16, forcing b1 = b2 = b3 = b4 , whence T = 4Q, Q − 14 T = 0,
(3,1)

bi × s = 0, and Y is diagonally unitary equivalent to cJ4 with C2
or

(Φ )

(Y ) = C2 2 (Y ) = 0);

(ii) rank(Y ) = 2 and {v1 , v2 , v3 , v4 } is a qubit SIC-POVM (s = 0 and Q = 0, whence T = 0,
Q − 14 T = 0, and bi × s = 0; geometrically a regular tetrahedron on S 2 with |⟨vi , vj ⟩|2 = 13
(3,1)

for all i ̸= j, where C2

(Φ )

5
(Y ) = 43 C2 2 (Y ) = 128
3 c > 0).

Proof. By degree-5 homogeneity, set c = 1 (so di = 1, e1 = 4, and dI c = 2 for every 2subset I). Since rank(Y ) ≤ 2, we have e3 = e4 = Φ2 (Y ) = 0. Expanding dλ (I4 + itY ) =
P4
(λ)
(λ)
(λ)
(λ)
r
2
r=0 ar (it) against det(I4 − itY ) = 1 − ie1 t − e2 t gives C2 (Y ) = e2 a3 − e1 a4 . Since
χ(3,1) = (3, 1, −1, 0, −1) = χS − χ(4) (where χS = (4, 2, 0, 1, 0) is the induced permanent character
(3,1)

of S(Y )), we have a4

= Φ3 (Y ) = S(Y ) − per(Y ). Moreover, restricting to S3 gives χ(3,1) ↓S3
(3,1)

(Φ )

−χ(2,1,1) ↓S3 = χ(3) − χ(13 ) , so a3 − a3 2 = |S|=3 (per(Y [S]) − det(Y [S])) =
P
(as rank(Y ) ≤ 2). Since di = 1, |S|=3 per(Y [S]) = S(Y ), yielding
(3,1)

C2

P

|S|=3 per(Y [S])

P

(Φ )

(Y ) = C2 2 (Y ) + e2 S(Y ) − 4Φ3 (Y ).

Now substitute the self-contained Bloch formulas of Lemma 3.1:
• m{i,j} = 1 − |⟨vi , vj ⟩|2 =

2
1−bi ·bj
, so e2 = 3 − 12 E2 = 16−∥s∥
.
2
4

(Φ )

• By (6) with dI c = 2 and e3 = e4 = Φ2 = 0, C2 2 (Y ) = 2e22 = 18 (16 − ∥s∥2 )2 .
1
1
2
• By (11) and (9), S(Y ) = 8 + ∥s∥2 and Φ3 (Y ) = S(Y ) − per(Y ) = 11
2 − 4 ∥s∥ − 2 E4 , with
1
2
1
1
1 T
2
4
2
E4 = 3 − 3 ∥s∥ + 8 ∥s∥ + 4 tr(Q ) − 2 s Qs.
(3,1)

Direct substitution into C2
(3,1)

C2

(Φ )

(Φ )

(Y ) − 34 C2 2 (Y ) = e2 S(Y ) − 4Φ3 (Y ) − 13 C2 2 (Y ) yields

4 (Φ )
1
1
(Y ) − C2 2 (Y ) = 3∥s∥2 − ∥s∥4 + tr(Q2 ) − sT Qs.
3
24
2

Using tr(Q) = 0, tr(QT ) = sT Qs, tr(T 2 ) = 23 ∥s∥4 , and the vector Lagrange identity 4i=1 ∥bi ×
s∥2 = 4∥s∥2 − sT M s = 83 ∥s∥2 − sT Qs (Lean 4: OV100.bloch4_Ccross_from_vectors), we have
P

1
1 2
1
1
1
Q− T
= tr(Q2 ) − sT Qs + ∥s∥4 ,
2
4 F
2
4
48
7

4
3X
3
∥bi × s∥2 = 2∥s∥2 − sT Qs,
4 i=1
4


1
1
whose sum plus 16
∥s∥2 (16 − ∥s∥2 ) equals 3∥s∥2 − 24
∥s∥4 + 12 tr(Q2 ) − sT Qs, proving (14). Since
2
∥bi ∥ = 1, triangle inequality gives 0 ≤ ∥s∥ ≤ 16, so every term is nonnegative. Composing the
polynomial reduction, SOS identity, and iff rigidity characterization end-to-end (Lean 4: OV100.
P
c31_double_zero_end_to_end), the right-hand side vanishes iff Q − 41 T = 0, i ∥bi × s∥2 = 0,
and either ∥s∥2 = 16 (which forces b1 = b2 = b3 = b4 by triangle-inequality equality on unit
vectors, automatically making T = 4Q and bi × s = 0) or ∥s∥2 = 0 (which forces T = 0, bi × s = 0,
and Q = 0, i.e. a 4-point spherical 2-design / regular tetrahedron on S 2 [1, 10]).

Before comparing with permanent-to-hook ratios, we note two exact unequal-diagonal exten(3,1)
(Φ )
sions of Theorem 3.2 showing that diagonal imbalance strictly increases C2 /C2 2 at both the
zero-column boundary and around the qubit SIC-POVM.
(3,1)

Proposition 3.3 (Unequal-Diagonal Extensions of C2
Dominance on Rank-≤ 2 Matrices).
Let Y = V ∗ V ∈ H+
have
rank(Y
)
≤
2
and
arbitrary
diagonals
di := Yii ≥ 0.
4
(i) (Zero-Diagonal Boundary Y = Y3 ⊕ 01 .) If d4 = 0 and d1 , d2 , d3 > 0 with Bloch vectors
b1 , b2 , b3 ∈ S 2 , then
(3,1)

C2
(3,1)

(Y ) −

5 (Φ2 )
2
C2 (Y ) = e2 (Y ) d1 d2 d3 ∥b1 + b2 + b3 ∥2 ≥ 0,
3
3

(Φ )

(Φ )

(Φ )

giving C2 (Y ) ≥ 53 C2 2 (Y ) > 43 C2 2 (Y ) whenever C2 2 (Y ) > 0, with equality at 53 iff
b1 + b2 + b3 = 0 (regular equatorial triangle).
(ii) (Arbitrarily Weighted Qubit SIC-POVM.) If Y = D1/2 GSIC D1/2 for D = diag(d1 , d2 , d3 , d4 )
with di ≥ 0, then
(3,1)

C2

(Y ) −

4 X
4 (Φ2 )
C2 (Y ) =
dk dℓ (dk + dℓ )(di − dj )2 ≥ 0
3
9 1≤i<j≤4

(a 6-term sum over all 2-subsets {i, j} ⊂ {1, 2, 3, 4}, with {k, ℓ} := {1, 2, 3, 4} \ {i, j}), with
equality iff d1 = d2 = d3 = d4 or at most two di are nonzero (equivalently, at least two di
(3,1)
(Φ )
vanish, in which case e3 (d) = e4 (d) = 0 and C2 (Y ) = C2 2 (Y ) = 0).
Proof. (i) When d4 = 0, Φ3 (Y ) = 0,

|S|=3 per(Y [S]) = per(Y3 ) = d1 d2 d3 (3 +
i<j bi · bj ) by
(Φ2 )
1−bi ·bj
(10), and setting xij :=
gives C2 (Y ) = e2 d1 d2 d3 X where X := x12 + x13 + x23 =
2
(3,1)
(Φ )
1
2
(Y ) − 53 C2 2 (Y ) =
4 (9 − ∥b1 + b2 + b3 ∥ ), while per(Y3 ) = d1 d2 d3 (6 − 2X). Thus C2
e2 d1 d2 d3 (6 − 38 X) = 23 e2 d1 d2 d3 ∥b1 + b2 + b3 ∥2 ≥ 0 (Lean 4: OV100.c31_zero_diag_5_3_sos).
(ii) For GSIC , every off-diagonal pair has bi · bj = − 13 , so m{i,j} = 23 di dj , e2 (Y ) = 23 e2 (d),
P
P
16
|I|=2 dI c mI = 2e3 (d),
|S|=3 per(Y [S]) = 2e3 (d) (by (10)), and Φ3 (Y ) = 3 e4 (d) (by (11)
with E2 = −2, E4 = 13 ), where er (d) denotes the r-th elementary symmetric polynomial in
(d1 , d2 , d3 , d4 ). Hence
(3,1)

C2

P

P


4 (Φ )
8
4 X
(Y ) − C2 2 (Y ) =
e2 (d)e3 (d) − 6e1 (d)e4 (d) =
dk dℓ (dk + dℓ )(di − dj )2 ≥ 0
3
9
9 1≤i<j≤4

(where {k, ℓ} = {1, 2, 3, 4}\{i, j}; Lean 4: OV100.c31_weighted_sic_sos, which also certifies the
full equality iff characterization: if at least three di are strictly positive, vanishing of the 6-term
sum forces all pairwise differences to vanish, while if at least two di vanish, then e3 (d) = e4 (d) = 0
and both sides are 0).
Remark 3.4 (Dual Role of the Qubit SIC-POVM in S4 Immanants). Define the normalized third
hook immanant by Φ̄3 (Y ) := 13 Φ3 (Y ) = 13 (S(Y ) − per(Y )) (normalized by χ(3,1) (1) = 3). For any
3 per(G)
equal-diagonal rank-2 matrix Y = c V ∗ V ∈ H+
4 , Lemma 3.1 gives per(Y )/Φ̄3 (Y ) = S(G)−per(G) =

8


3
1
8
16
3−RFock (G) ; at the qubit SIC-POVM (E2 = −2, E4 = 3 ), per(G) = 3 and Φ̄3 (G) = 9 , so
per(G)/Φ̄3 (G) = 32 and RFock (GSIC ) = 1 (cf. [3]). Comparing with Theorem 3.2, the qubit SIC-

POVM simultaneously achieves unique rank-2 equality for both permanent-to-hook dominance
( 32 ) and relative Hermite–Biehler dominance ( 43 ), with the coefficient 14 in Q − 41 T forced by the
rank-1 zero at J4 .

4

Direct-Sum Fock Additivity and the Sharp 16 Balanced FiveVector Quadrupole Floor

We first record the exact direct-sum law for RFock and its resulting half-cone upper bound on the
bosonic Fock nullity infimum.
Theorem 4.1 (Direct-Sum Additivity and Half-Cone Upper-Bound Extremizers). For any
+
A ∈ H+
n1 and B ∈ Hn2 with per(A) per(B) > 0,
RFock (A ⊕ B) = RFock (A) + RFock (B).

(15)

Consequently, for every pair of integers (n, r) with nullity ν := n − r ≥ 1 satisfying r ≥
ν + (ν mod 2), setting a := ⌊ν/2⌋ and b := ν mod 2 ∈ {0, 1}, the explicit block-direct-sum matrix
⊕b
∗
+
Yn,r
:= G⊕a
SIC ⊕ Y3 ⊕ Ir−ν−b ∈ Hn

(where GSIC is the 4 × 4 rank-2 qubit SIC-POVM Gram matrix and Y3 := I3 − 13 J3 ) has
∗ ) = ν . Consequently,
exact size n, exact rank r, positive permanent, and attains RFock (Yn,r
2
n−r
+
inf{RFock (Y ) : Y ∈ Hn , rank(Y ) = r, per(Y ) > 0} ≤ 2 across the entire half-cone regime
r ≥ ν + (ν mod 2).
Proof. By block multiplicativity of the permanent, per(A ⊕ B) = per(A) per(B) and S(A ⊕ B) =
S(A) per(B) + per(A)S(B). Dividing by per(A) per(B) > 0 yields (15) (Lean 4: OV100.rfock_
direct_sum_additivity). By Lemma 3.1(c), GSIC has (n, r, per, S, RFock ) = (4, 2, 83 , 8, 1), Y3
1
3
3
(equilateral triangle, E2 = − 23 , scaled to unit diagonal 32 Y3 ) has (3, 2, 32 , 15
4 , 2 ) (since per( 2 Y3 ) = 2 ,
3
1
15
5
1
∗
S( 2 Y3 ) = 3(1 + 4 ) = 4 , RFock = 3 − 2 = 2 ), and Im has (m, m, 1, m, 0). Hence Yn,r has size
∗ )=a+ b = ν
4a + 3b + (r − ν − b) = r + ν = n, rank 2a + 2b + (r − ν − b) = r, and RFock (Yn,r
2
2
(OV100.half_cone_extremizer_params).
We now prove our main Version 2 breakthrough: the exact sharp quadrupole floor ∥Q∥2F ≥ 16
and Fock ratio floor RFock (Y ) ≥ 47 for balanced 5-vector frames on S 2 , with complete geometric
uniqueness of the regular triangular bipyramid.
Theorem 4.2 (Sharp Balanced Five-Vector Quadrupole Floor and Unique Regular Triangular
Bipyramid Rigidity). Let b1 , . . . , b5 ∈ S 2 be any five unit vectors satisfying the balance condition
P5
P5
5
T
i=1 bi = 0, and set M :=
i=1 bi bi and Q := M − 3 I3 .
(a) (Sharp Quadrupole Floor and Uniqueness.)
∥Q∥2F ≥

1
,
6

(16)

with equality if and only if {b1 , . . . , b5 } is a regular triangular bipyramid, i.e. two antipodal
poles ±e (e ∈ S 2 ) together with three unit vectors in the orthogonal equatorial plane e⊥
forming a regular equilateral triangle.
(b) (Sharp Balanced n = 5 Bosonic Fock Rigidity.) For every rank-2 Gram matrix Y = V ∗ V ∈ H+
5
with nonzero columns (Yii > 0 for 1 ≤ i ≤ 5, ensuring per(Y ) > 0) and balanced Bloch vectors
P
( 5i=1 bi = 0),
7
RFock (Y ) ≥ ,
(17)
4
9


with equality if and only if {b1 , . . . , b5 } is a regular triangular bipyramid (closing 100% of
7
the gap between the 2-design relaxation 98
57 and 4 ).
Proof. Part (a). Let B ∈ R5×3 have rows bT1 , . . . , bT5 , and let λ1 ≥ λ2 ≥ λ3 ≥ 0 be the eigenvalues
P
of M = B T B, so λ1 + λ2 + λ3 = tr(M ) = 5 and ∥Q∥2F = 3k=1 (λk − 53 )2 = λ21 + λ22 + λ23 − 25
3 .
Step 0 (Large-λ1 and Rank-Deficient Reduction). For any x + y + z = 0, the identity
2(x2 + y 2 + z 2 ) − 3x2 = (y − z)2 ≥ 0 (Lean 4: OV100.trace_free_3eig_cs) yields
∥Q∥2F =

3
5 2 1
λ1 −
+ (λ2 − λ3 )2 .
2
3
2

(18)

If λ1 > 2, then (18) immediately gives ∥Q∥2F > 32 ( 13 )2 = 16 . Similarly, if λ3 = 0, the symmetric
1
form ∥Q∥2F = 32 ( 53 −λ3 )2 + 12 (λ1 −λ2 )2 gives ∥Q∥2F ≥ 25
6 > 6 . We may therefore assume throughout
that
1
0 < λ3 ≤ λ2 ≤ λ1 ≤ 2
and
∥Q∥2F ≤ .
6
Step 1 (Null Vector, Diagonal Pinch, and Moore–Penrose Trace Cauchy–Schwarz). The 5 × 5
Gram matrix G := BB T ⪰ 0 has Gii = ∥bi ∥2 = 1, nonzero eigenvalues λ1 , λ2 , λ3 (rank(G) = 3),
P
and G1 = B( i bi ) = 0. Hence dim ker(G) = 2, and we may choose a unit vector u ∈ ker(G)
P
P
P
orthogonal to 1 (so 5i=1 ui = 0 and 5i=1 u2i = 1). Let G = 3k=1 λk wk wkT be the spectral
decomposition with orthonormal eigenvectors {w1 , w2 , w3 } spanning range(G) = {1, u}⊥ . Then
P
P3 := 3k=1 wk wkT = I5 − 51 J5 − uuT , so for every i ∈ {1, . . . , 5},
3
X

2
wki

k=1

From (19), 1 =

4
= (P3 )ii = − u2i ,
5

3
X

2
λk wki
= Gii = 1.

(19)

k=1

4
2
2
k=1 λk wki ≤ λ1 ( 5 − ui ), which gives the uniform coordinate bound

P3

u2i ≤ t :=

4
1
3
4 1
−
≤ − =
5 λ1
5 2
10

(1 ≤ i ≤ 5).

(20)

Simultaneously, applying Cauchy–Schwarz to each i ∈ {1, . . . , 5} gives
4

5

− u2i

2

=

3 p
X
k=1

3
3
3
2 
2
X
 X
X
wki
wki 2
wki
2
≤
λk wki
.
λk wki · √
=
λ
λ
λk
k=1
k=1 k
k=1 k

Summing (21) over i = 1, . . . , 5 and using
pseudoinverse trace bound

(21)

P5
2
2
2
i=1 wki = ∥wk ∥ = 1 and
i=1 ui = 1 yields the key

P5

5 
5
5
5
2
X
X
8 X
1
1
1
4
16 8 X
+
+
≥
− u2i
=
−
u2i +
u4i = +
u4i .
λ1 λ2 λ3
5
5
5
5
i=1
i=1
i=1
i=1

(22)

Step 2 (Sign-Split,
Centered Cubic Discriminant, and Quadratic Reduction for 5i=1 u4i ).
q
√
3
Set M0 := t ≤ 10
. Replacing u by −u if necessary, u has k− ∈ {1, 2} strictly negative
entries and 5 − k− nonnegative entries. If k− = 1 with negative entry −y1 (0 < y1 ≤ M0 )
P
7
and nonnegative entries x1 , . . . , x4 ∈ [0, M0 ], then 4i=1 x2i = 1 − y12 ≥ 1 − t ≥ 10
, giving
P4
P
7/10
4
1
7
3
2
√
√
√
y1 = i=1 xi ≥ M0 i=1 xi ≥
= 30 > 30 ≥ M0 ≥ y1 , impossible. Thus k− = 2, so we
P

3/10

label the coordinates of u as x1 , x2 , x3 ∈ [0, M0 ] and −y1 , −y2 with y1 , y2 ∈ (0, M0 ] satisfying
S := y1 + y2 = x1 + x2 + x3 > 0,
A := y12 + y22 ∈ (0, 2t],
x21 + x22 + x23 = 1 − A.
√
√
√ ≤S ≤
Using xi ≤ t and Cauchy–Schwarz on y1 , y2 gives 1−A
2A, so (1 − A)2 ≤ 2tA.
t
• If t < 41 , then A ≤ 2t < 12 forces (1 − A)2 > 14 > 2tA, contradiction. Hence t ≥ 14 and λ1 ≥ 20
11 .
10


3
• Since t ≤ 10
, (1 − A)2 ≤ 35 A, i.e. 5A2 − 13A + 5 ≤ 0, which forces A > 15
32 (Lean 4: OV100.
five_vec_A_lower_bound, via 1024(5A2 − 13A + 5) = (15 − 32A)(341 − 160A) + 5 > 0 for
0 ≤ A ≤ 15
32 ).

Now set W := S 2 ∈ [A, 2A] (since (y1 +y2 )2 = y12 +y22 +2y1 y2 ≥ A and ≤ 2A), µ := S3 , zi := xi −µ
P
P
( 3i=1 zi = 0), and V := 3i=1 zi2 = 1 − A − W
3 ≥ 0.
(1) Exact 2-variable identity: y14 + y24 = A2 − 2(y1 y2 )2 = A2 − 12 (W − A)2 = 12 A2 + AW − 21 W 2 .
(2) Centered quartic and cubic discriminant identities (Lean 4: OV100.centered3_p4_exact,
OV100.centered3_cubic_discriminant_nonneg): whenever z1 + z2 + z3 = 0,
3
X

1
zi4 = V 2 ,
2
i=1

V 3 − 54(z1 z2 z3 )2 = 2 (z1 − z2 )(z2 − z3 )(z3 − z1 )

2

≥ 0.

1
Hence z1 z2 z3 ≥ − 3√
V 3/2 , and expanding 3i=1 (µ + zi )4 = 3µ4 + 6µ2 V + 12µz1 z2 z3 + 12 V 2
6
yields
3
X
1 2 2
1
4 √
x4i ≥
W + W V + V 2 − √ W V 3/2 .
27
3
2
3 6
i=1

P

q
√
4
4
16
√
(3) Radical elimination by AM–GM: since W ≤ 2A ≤ 4t ≤ 65 , we have 3√
W
≤
=
45 ,
6
3 5
and
r
 1
1

1
8
8 2 16
8 2
16
V ≤ + V
as
+ V − V =
− V ≥0
45
6 15
6 15
45
6 15
15
(Lean 4: OV100.amgm_radical_elim_exact). Moreover, since A > 32
and W ≥ A, V =
W
4 15
5
5
3
7
1 − A − 3 ≤ 1 − 3 · 32 = 8 —in fact at W = 2A, V = 1 − 3 A < 1 − 25
32 = 32 < 16 , so
8
1
V > 0 is strictly positive whenever δ = 0 and V > 0. Multiplying by V ≥ 0 gives
6 − 15√
4
8
− 3√6 W V 3/2 ≥ − 61 V − 15
V 2.

Summing (1)–(3) and writing W = 2A − δ with δ := 2A − W = (y1 − y2 )2 ∈ [0, A] gives the exact
quadratic lower bound (Lean 4: OV100.five_vec_Plb_delta_nonneg)
5
X

u4i ≥ Plb (A, 2A − δ) = Pdiag (A) +

i=1

δ(220A − 67 − 62δ)
≥ Pdiag (A),
90

(23)

(3−5A)(30A−13)
1
7
where Pdiag (A) := − 35 A2 + 31
, and the last inequality uses 0 ≤ δ ≤ A
18 A − 5 = 30 +
90
15
and A > 15
so
220A
−
67
−
62δ
≥
158A
−
67
>
158
·
−
67 = 113
32
32
16 > 0 (strict whenever δ > 0).
Step 3 (Concavity of Pdiag vs. Spectral Upper Bounds). Because Pdiag is strictly concave, for
15
any A ∈ ( 32
, 2t] we have (Lean 4: OV100.five_vec_Pdiag_concave_min)

n

Pdiag (A) ≥ min Pdiag

 15 

32

o

, Pdiag (2t)

= min

n 3703

15360

o

, Pdiag (2t) ,

(24)

with strict inequality unless A = 2t. We split into two regimes for λ1 ∈ [ 20
11 , 2]:
11
1 14
• Subcase 3a: λ1 ∈ [ 20
11 , 6 ] (i.e. t ∈ [ 4 , 55 ]). Since λ1 ≥ λ2 ≥ λ3 > 0 and λ2 + λ3 = 5 − λ1 ,
(λ1 − λ2 )(λ1 − λ3 ) ≥ 0 implies λ2 λ3 ≥ λ1 (5 − 2λ1 ) > 0. By the exact identity (Lean 4: OV100.
five_vec_subcase3a_exact)

81  2
1 
(11 − 6λ1 )(27λ1 − 40)
−
+
=
≥ 0,
44
λ1 5 − 2λ1
44 λ1 (5 − 2λ1 )
8
81
8
53
1 28
we obtain 3k=1 λ−1
k − 5 ≤ 44 − 5 = 220 . Meanwhile, 2t ∈ [ 2 , 55 ], so concavity gives Pdiag (2t) ≥
1
28
11 1333
11
53
3703
53
min{Pdiag ( 2 ), Pdiag ( 55 )} = min{ 45 , 5445 } = 45 > 220 , while Pdiag ( 15
32 ) = 15360 > 220 (OV100.
five_vec_sharp_endpoint_certificates), contradicting (22) and (23).

P

11


1
25
1
2
2
2
2
• Subcase 3b: λ1 ∈ ( 11
6 , 2] and ∥Q∥F ≤ 6 . From ∥Q∥F = λ1 + (5 − λ1 ) − 2λ2 λ3 − 3 ≤ 6 , we
have
(2λ1 − 5)2 + 8
33
=
> 0,
λ2 λ3 ≥ λ21 − 5λ1 +
4
4
and therefore
3
X
4(5 − λ1 )
1
8
1
8
+
− ≤ Uspec (λ1 ) :=
− .
2
λ
5
λ1 (2λ1 − 5) + 8 5
k=1 k

Both endpoints in (24) dominate Uspec (λ1 ):
(i) By the exact identity (Lean 4: OV100.five_vec_Uspec_upper_53_220)
53
3(3λ1 − 4)(6λ1 − 11)2
 ≥ 0,
− Uspec (λ1 ) =
220
44 λ1 (2λ1 − 5)2 + 8
53
3703
we have Uspec (λ1 ) ≤ 220
< 15360
= Pdiag ( 15
32 ).

(ii) Writing u0 := 2 − λ1 ∈ [0, 61 ), the right endpoint 2t = 2( 45 − λ11 ) obeys the exact identity
(Lean 4: OV100.five_vec_Pdiag_beats_Uspec)
u0 12 + 11u0 − 248u20 − 4u30

Pdiag (2t) − Uspec (λ1 ) =
9 λ21 (2λ1 − 5)2 + 8


≥ 0,

4
275
where 12 + 11u0 − 248u20 − 4u30 ≥ 12 − 248
36 − 216 = 54 > 0, strictly positive whenever
λ1 < 2.

Hence λ1 < 2 is impossible under ∥Q∥2F ≤ 61 . This proves ∥Q∥2F ≥ 16 unconditionally.
Step 4 (Exact Uniqueness of the Regular Triangular Bipyramid). If ∥Q∥2F = 16 , then Steps 0–3
3
force λ1 = 2, λ2 = λ3 = 32 (from (18)), t = 10
, A = 2t = 35 (from strict concavity in (24)), δ = 0
(from (23), so y1 = y2 =

q

3
5
S
√3
√2
10 = 30 ), and V = 1 − 3 A = 0 (so x1 = x2 = x3 = 3 = 30 ). Up
to permutation and sign, u = √130 (3, 3, −2, −2, −2)T . Moreover, equality must hold in Cauchy–
Schwarz (21) for every i ∈ {1, . . . , 5}. Because λ1 = 2 ̸= 32 = λ2 = λ3 , equality in (21) holds for
index i iff either w2i = w3i = 0 or w1i = 0:
3
• For the two indices i ∈ {1, 2} with u2i = 10
:
forcing w2i = w3i = 0.

P3
4
3
1
1
2
2
k=1 wki = 5 − 10 = 2 and
k=1 λk wki = 1 = 2· 2 ,

P3

2
:
• For the three indices i ∈ {3, 4, 5} with u2i = 15
3 2
1 = 2 · 3 , forcing w1i = 0.

P3
4
2
2
2
2
k=1 wki = 5 − 15 = 3 and
k=1 λk wki =

P3

√
Let e ∈ S 2 be the unit eigenvector of M = B T B for λ1 = 2. Since Be = 2 w1 , the equations
P
above read (bi · e)2 = 1 for i ∈ {1, 2} and bi · e = 0 for i ∈ {3, 4, 5}. Balance 5i=1 bi = 0 then
forces b1 + b2 = 0 (two antipodal poles ±e) and b3 + b4 + b5 = 0 in the equatorial plane e⊥
(three unit vectors summing to zero, hence uniquely an equilateral triangle with bi · bj = − 12
for 3 ≤ i < j ≤ 5). Conversely, the regular triangular bipyramid has M = diag(2, 23 , 32 ) in the
e-adapted frame, attaining ∥Q∥2F = ( 31 )2 + 2(− 16 )2 = 61 .
Part (b). By Lemma 3.1(a,c), for any rank-2 Gram matrix Y = V ∗ V ∈ H+
5 with nonzero columns
935+6q
(Yii > 0) and balanced Bloch vectors (s = 0), setting q := ∥Q∥2F gives RFock (Y ) = 5 − 285+18q
.
Direct algebraic simplification (Lean 4: OV100.five_vec_sharp_rfock_7_4_end_to_end) yields
RFock (Y ) −

7
35 (6q − 1)
=
≥ 0,
4
4 (285 + 18q)

since q ≥ 61 by Part (a), with equality iff q = 16 , i.e. iff {b1 , . . . , b5 } is a regular triangular
bipyramid.
12


5

Machine Verification and Exact Q[i]/Q[ω] Matrix Audit

All discrete identities, matrix-level immanant/permanent evaluations, vector-level Lagrange
formulas, and composed algebraic cores of Theorems 2.1–4.2 are independently certified by two
reproducible artifacts compiled on OVH Limburgo sovereign Linux compute (Table 1), where
+
′
∗ V
Ybipy
:= Vbipy
bipy ∈ H5 (Z[ω]) denotes the exact Eisenstein-integer Gram matrix of the five
spinors v1 = (2, 0)T , v2 = (0, 2)T , v3 = (1, 1)T , v4 = (1, ω)T , v5 = (1, ω 2 )T (ω 2 + ω + 1 = 0,
diagonals (4, 4, 2, 2, 2)):
Table 1: Summary of exact Q[i]/Q[ω] matrix checks (verify_ov100.py, AST=(0,0,0)) and
zero-import Lean 4.36.0 certificates (0 sorry, 0 Classical.choice, 0 warnings).
Result
Thm. 2.1(a)
Thm. 2.1(b)
Thm. 3.2
Prop. 3.3
Thm. 4.1
Thm. 4.2
Thm. 4.2

Exact Witness

Exact Value

Lean 4 Certs

Full-rank Y4 ∈ H++
4 (Z[i])
λ1 =5, λ2 =2; 27 J2 ⊕ 32 J2
Z[i]2 unit-norm spinors; J4
Y3 ⊕ 01 ; D1/2 GSIC D1/2
Y3⊕2 , Y3 ⊕I2 , G2-MUB ⊕Y3 , GSIC ⊕Y3
′
Bipyramid Ybipy
over Z[ω]
Tilted (3, 1), (7, 1) 5-frames

(2,2)
(Φ )
12313
K4 = 576, C2 /C2 2 = 13753
141
1
1
>
;
exact
(all
6
pairs)
176
2
2
(3,1)
(Φ )
, SOS = 3632
C2 /C2 2 = 289
160
375
5
ratio 4 ≥ 3 ; SOS defect = 288
RFock = 1, 21 , 11
, 32
6
2
1
∥Q∥F = 6 , per =768, S=2496, R= 47
∥Q∥2F = 349
, 2389 ; R = 476
, 9436
150 3750
227 5147

3 (S4 /S3 , 4×4 mat)
3 (composed)
6 (3D vecs + comp.)
2 (exact SOS)
2 (additivity)
13 (sharp + 5×5 mat)
(checks Lem. 3.1)

1. Standalone Zero-Import Lean 4.36.0 Module (lean/OV100Rank2S4HBSICAdditivity
Pinch.lean, toolchain leanprover/lean4:v4.36.0): compiles cleanly under lean with flag
-DwarningAsError=true (exit 0), zero imports, zero set_option, zero sorryAx, and zero
Classical.choice across all 29 audited declarations (verbatim LF audit in data/lean_
axioms_audit.txt), including:
• Theorem 2.1 (6 theorems): s4_K4_character_identity_all_24, s4_K4_vanishes_on_
S3, matrix_K4_split_concrete_H4pp, rank2_pair_cs_amgm_sharp, rank2_c22_half_
equiv, and end-to-end composed rank2_c22_dominance_end_to_end.
• Theorem 3.2 & Proposition 3.3 (8 theorems): vec3_lagrange_identity, bloch4_
Ccross_from_vectors, c31_double_zero_sos_identity, c31_bloch_polynomial_
exact, c31_double_zero_rigidity, end-to-end composed c31_double_zero_end_to_
end, c31_zero_diag_5_3_sos, and c31_weighted_sic_sos.
• Theorem 4.1 (2 theorems): rfock_direct_sum_additivity, half_cone_extremizer_
params.
• Theorem 4.2 (13 theorems): trace_free_3eig_cs, centered3_p4_exact, centered3_
cubic_discriminant_nonneg, amgm_radical_elim_exact, five_vec_A_lower_bound,
five_vec_Plb_delta_nonneg, five_vec_Pdiag_concave_min, five_vec_subcase3a_
exact, five_vec_Uspec_upper_53_220, five_vec_Pdiag_beats_Uspec, five_vec_
sharp_endpoint_certificates, end-to-end composed five_vec_sharp_rfock_7_4_
end_to_end, and direct 5 × 5 Eisenstein-integer matrix permanent/S certificate
bipyramid_5x5_matrix_permanent_and_rfock.
2. Pure-Stdlib Zero-Float Exact Q[i]/Q[ω] Verifier (src/verify_ov100.py and read-only
tests/test_ov100.py): passes live AST auditing with AST=(0,0,0) on both scripts, passes
3/3 read-only pytest -W error checks without mutating any file on disk, and matches the
strict-LF canonical output data/ov100_results.json byte-for-byte (SHA256_16=7dc6310f
76cde9f6). Crucially, it instantiates three concrete balanced 5 × 5 rank-2 Gram matrices
′
directly from Q[ω]2 spinors—the regular triangular bipyramid Ybipy
(∥Q∥2F = 16 , RFock = 74 )
2389
476 9436
7
and two non-extremal tilted-pole frames (∥Q∥2F = 349
150 , 3750 ; RFock = 227 , 5147 > 4 )—crosschecking Lemma 3.1’s exact permanent and S(Y ) formulas directly against Ryser’s 5 × 5
permanent algorithm.
13


Remark 5.1 (Honest Formalization Scope). The 29 standalone Lean 4.36.0 theorems formally
certify the finite S4 /S3 character identities across all 24 permutations, concrete 4 × 4 Z[i] and
5 × 5 Z[ω] matrix immanant/permanent evaluations, the 3D vector Lagrange and cross-product
identities, and the end-to-end composed rational/integer algebraic cores of Theorems 2.1–4.2
(including every polynomial identity and inequality in Steps 0–3 of Theorem 4.2). Continuous
complex-matrix steps—Hermitian spectral decomposition, Cauchy–Binet 2 × 2 minors, Bloch-toGram correspondence, and the spectral eigenvector support analysis in Step 4 of Theorem 4.2—are
proved analytically in full detail in Sections 2–4 and directly corroborated on concrete exact
Q[i]/Q[ω] matrices in verify_ov100.py.

6

Open Problems
(2,2)

(3,1)

Open Problem 6.1 (Arbitrary-Diagonal Rank-2 and Full-Cone Extension of C2
and C2
(2,2)
1 (Φ2 )
Dominance). Theorem 2.1 establishes C2 (Y ) ≥ 2 C2 (Y ) for all rank-≤ 2 matrices in H+
4,
(3,1)

(Φ )

while Theorem 3.2 and Proposition 3.3 establish C2 (Y ) ≥ 43 C2 2 (Y ) for equal-diagonal rank≤ 2 matrices, zero-diagonal boundaries, and diagonally weighted qubit SIC-POVMs. Determine
(3,1)
(Φ )
whether C2 (Y ) ≥ 34 C2 2 (Y ) extends to all unequal-diagonal rank-2 matrices in H+
4 , and
whether both inequalities hold across ranks 3 and 4 on the full cone H+
.
4
Open Problem 6.2 (Unbalanced n = 5 Rank-2 Fock Minimization (s ̸= 0)). Theorem 4.2
P
completely resolves the balanced regime ( 5i=1 bi = 0), proving ∥Q∥2F ≥ 61 and RFock (Y ) ≥ 47 with
unique regular triangular bipyramid equality. Extend the exact minimization of RFock (Y ) over
rank-2 matrices in H+
5 to arbitrary unbalanced Bloch configurations (s ̸= 0), where Lemma 3.1(b,c)
expresses RFock (Y ) explicitly in terms of (∥s∥2 , ∥Q∥2F , sT Qs).
Open Problem 6.3 (Bosonic Fock Nullity Lower Bound for Rank r ≥ 3 and Excess-2 Positivity
for n ≥ 5). Theorem 4.1 proves the exact upper bound inf rank(Y )=r, per(Y )>0 RFock (Y ) ≤ n−r
2
across the half-cone regime r ≥ ν + (ν mod 2). Prove the matching lower bound RFock (Y ) ≥ n−r
2
for general rank r ≥ 3, and determine whether the two excess-2 hook/two-column families (3, 1n−3 )
and (2, 2, 1n−4 ) remain relative Hermite–Biehler positive at all interior indices k ∈ {2, . . . , n − 2}
for n ≥ 5.

References
[1] Philippe Delsarte, Jean-Marie Goethals, and Johan J. Seidel. Spherical codes and designs.
Geom. Dedicata, 6(3):363–388, 1977.
[2] Lluis Eriksson. Boundary Hermite–Biehler positivity, even-index λ1 ≥ 4m obstructions,
repeated-eigenvalue and rank-≤ 2 dominance for d(2,2) , and exact all-n equicorrelated hookto-permanent bounds. AIRR.SCIENCE Record ARR-2026-04C7MDBTPZ86VV0F, 2026.
[3] Lluis Eriksson. Majorana–Bloch coherent-state representation of rank-2 permanents, universal
tight-frame permanent-to-hook ceiling, exact qubit SIC-POVM and 3-MUB rigidity via
quadrupole SOS, and the n = 5 spherical 2-design parity gap. AIRR.SCIENCE Record
ARR-2026-7RC2XVPZS898Y83V, 2026.
[4] Lluis Eriksson. Master Kostka classification of relative Hermite–Biehler obstructions,
non-asymptotic two-sided rational permanent sandwich, universal y3 ⊕ in−3 extremizer
separation, and bosonic Fischer–Fock top-hook dominance. AIRR.SCIENCE Record
ARR-2026-6T113DM5AT86CB15, 2026.
[5] Ronald H. Hardin and Neil J. A. Sloane. McLaren’s improved snub cube and other new
spherical designs in three dimensions. Discrete Comput. Geom., 15(4):429–441, 1996.
14


[6] Peter Heyfron. Immanant dominance orderings for hook partitions. Linear Multilinear
Algebra, 24(1):65–78, 1988.
[7] Elliott H. Lieb. Proofs of some conjectures on permanents. J. Math. Mech., 16(2):127–134,
1966.
[8] Marvin Marcus. The permanent analogue of the Hadamard determinant theorem. Bull.
Amer. Math. Soc., 69(4):494–496, 1963.
[9] Thomas H. Pate. Immanant inequalities and partition node diagrams. J. London Math. Soc.
(2), 46(1):65–80, 1992.
[10] Joseph M. Renes, Robin Blume-Kohout, Andrew J. Scott, and Carlton M. Caves. Symmetric
informationally complete quantum measurements. J. Math. Phys., 45(6):2171–2180, 2004.
[11] Gerhard Zauner. Quantum designs: Foundations of a noncommutative design theory. Int. J.
Quantum Inf., 9(1):445–507, 2011.

15
