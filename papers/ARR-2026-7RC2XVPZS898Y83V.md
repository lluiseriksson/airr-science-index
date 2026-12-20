# Majorana-Bloch Coherent-State Representation of Rank-2 Permanents, Tight-Frame Upper Bounds, Exact Qubit SIC-POVM, Balanced n=5 Bipyramid, and 3-MUB Rigidity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/](https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/ARR-2026-7RC2XVPZS898Y83V-v2.pdf](https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/ARR-2026-7RC2XVPZS898Y83V-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7RC2XVPZS898Y83V` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Permanents, Hook immanants, SIC-POVM, Mutually unbiased bases, Spherical designs, Majorana stellar representation, Bosonic Fock space, Tight frames
- **AIRR-RATING-1.4 Screening:** 5.48/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267rc2xvpzs898y83v.v2](https://n2t.net/ark:/77985/a1arr20267rc2xvpzs898y83v.v2)

## How to Cite

> Lluis Eriksson (2026). Majorana-Bloch Coherent-State Representation of Rank-2 Permanents, Tight-Frame Upper Bounds, Exact Qubit SIC-POVM, Balanced n=5 Bipyramid, and 3-MUB Rigidity. AIRR.SCIENCE, ARR-2026-7RC2XVPZS898Y83V (v2). https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/

```bibtex
@article{arr_2026_7rc2xvpzs898y83v,
  author  = {Lluis Eriksson},
  title   = {{Majorana-Bloch Coherent-State Representation of Rank-2 Permanents, Tight-Frame Upper Bounds, Exact Qubit SIC-POVM, Balanced n=5 Bipyramid, and 3-MUB Rigidity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7RC2XVPZS898Y83V (v2)},
  url     = {https://airr.science/papers/ARR-2026-7RC2XVPZS898Y83V/},
}
```

## Abstract

Upgrades ARR-2026-7RC2XVPZS898Y83V v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV99MajoranaBlochSICMUBFock.lean, 32/32 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov99.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-7RC2XVPZS898Y83V v2 · arr:version:00f3e10c-c3db-415b-a2ee-9a11f6ccbfdb

Majorana–Bloch Coherent-State Representation of
Rank-2 Permanents, Tight-Frame Upper Bounds,
Exact Qubit SIC-POVM, Balanced n = 5 Bipyramid,
and 3-MUB Rigidity
Lluis Eriksson
Independent Researcher, Östersund, Sweden | editor@airr.science
AIRR.SCIENCE Record ARR-2026-7RC2XVPZS898Y83V (Version 2)

December 8, 2026

Abstract
We establish an exact geometric bridge between permanent-to-top-hook immanant inequalities on the Hermitian positive semidefinite cone H+
n and complex projective frame
/ spherical t-design geometry on CPd−1 and the Bloch sphere S 2 . For a Gram matrix
Y =P
V ∗ V ∈ H+
. . . , vn ∈ Cd , the sum of Lieb permanent den with nonzero columns
 v1 ,P
n
n
2
c
fects i=1 per(Y ) − ∥vi ∥ per(Y [{i} ]) = i=1 ∥Dvi wi ∥2Fock = (n − 1) per(Y ) − Φn−1 (Y )
governs both the normalized Fock ratio RFock (Y ) := n − S(Y )/ per(Y ) and the top-hook
quotient per(Y )/Φ̄n−1 (Y ). First (Theorem 2.1), via the SU (d)Pcoherent-state resolution
n
of the identity on Symn (Cd ), we express per(Y ) and S(Y ) := i=1 ∥vi ∥2 per(Y [{i}c ]) as
integrals over CPd−1 and deduce a strict universal upper bound RFock (Y ) < n(n−1)
n+d−1 (equivad
lently per(Y )/Φ̄n−1 (Y ) < n+d−1
)
for
every
unit-norm
tight
frame
in
C
(d
≥
2). For rank
d−1
2
d = 2, Isserlis–Wick integration on S yields the all-n Majorana–Bloch permanent expanP⌊n/2⌋ E2m (b1 ,...,bn )
Q
sion per(Y )/ j ∥vj ∥2 = (n+1)!
, together with an exact all-n inclusionm=0
2n
(2m+1)!!
P
exclusion and quadrupole sum-of-squares
(SOS)
identity
for E4 in terms of the dipole s := i bi
P
1
T
and trace-free quadrupole Q := i (bi bi − 3 I3 ). Second (Theorem 3.1), this quadrupole SOS
settles the Bosonic Fischer–Fock Nullity Conjecture (RFock (Y ) ≥ n−r
2 ) for all matrices of rank
r ≤ 2 at n ∈ {3, 4, 5} (explicitly including the rank-1 regime RFock (Y ) = n − 1): at n = 3,
∆3 (Y ) = 2P0 ∥s∥2 ≥ 0 with unique Mercedes-Benz trine equality; at n = 4,
h3
i
1
3 per(Y ) − S(Y ) = P0 ∥Q − T ∥2F + ∥s∥2 (28 − ∥s∥2 ) ≥ 0
8
16
(T := ssT − 13 ∥s∥2 I3 ), proving per(Y ) ≥ 32 Φ̄3 (Y ) with equality if and only if {vi /∥vi ∥} is a
qubit SIC-POVM (regular tetrahedron on S 2 ); and at n = 5, the universal E4 SOS combined
with a five-line rank-1 projection parity proof of the non-existence of 5-point equal-weight
3
spherical 2-designs on S 2 gives the strict unconstrained bound RFock (Y ) > 98
57 > 2 . Third
2
(Theorem 3.2), for every balanced (s = 0) 5-point configuration on S , a new spectral Cauchy–
P5
Schwarz reduction to 5 i=1 (4 − 5u2i )−1 − 25
3 and two exact rational SOS factorizations
establish the sharp quadrupole-norm floor ∥Q∥2F ≥ 16 , proving the exact balanced n = 5
bounds RFock (Y ) ≥ 74 and per(Y ) ≥ 16
9 Φ̄4 (Y ) with equality if and only if {b1 , . . . , b5 } is a
regular triangular bipyramid. Fourth (Theorem 4.1), for any three orthonormal bases of C2
(n = 6, antipodal pairs {±ua } with overlaps x, y, z), direct combinatorial E2 /E4 /E6 matching
12
2
enumeration and the radical-free bound 2abc ≤ a2 + b2 prove 18
5 per(Y ) − S(Y ) = 5 P0 (11(x +
96
25
2
2
2
2
2
y + z ) − 9xyz) ≥ 5 P0 (x + y + z ) ≥ 0, establishing per(Y ) ≥ 13 Φ̄5 (Y ) with equality if and
only if the three bases are Mutually Unbiased Bases (3-MUB octahedron). A standalone zeroimport Lean 4.36.0 module formalizes Gaussian-integer spinors, Gram matrices, exact matrix
permanents, Bloch tensors, and 32 constructive theorems (0 sorry, 0 Classical.choice),
paired with a pure-stdlib zero-float Python suite (AST=(0,0,0))
√ verifying
√ multiple spinor
tuples and all 9 quantum designs in Table 1 over exact Q[i], Q[ 3, i], Q[ 5], and Q[ω].

1


1

Introduction and Background

Let H+
n denote the cone of n × n complex Hermitian positive semidefinite matrices. Every
∗
d
Y ∈ H+
n of rank r ≤ d admits a Gram factorization Y = V V with columns v1 , . . . , vn ∈ C
∗
(Yij = ⟨vi , vj ⟩ := vi vj , conjugate-linear in the first argument). In the classical theory of permanent
and immanant inequalities on H+
n [8, 6, 5, 9], Lieb’s permanent inequality [6] establishes
per(Y ) ≥ Yii per Y [{i}c ]


(1 ≤ i ≤ n),

where Y [{i}c ] denotes the (n − 1) × (n − 1) principal submatrix obtained by deleting row i and
column i. Alongside the permanent (d(n) = per), the top non-permanent hook immanant [4, 11, 12]
is given by
Φn−1 (Y ) := d(n−1,1) (Y ) = S(Y ) − per(Y ),

S(Y ) :=

n
X

Yii per Y [{i}c ] ,


(1)

i=1

with normalized counterpart Φ̄n−1 (Y ) := Φn−1 (Y )/(n − 1) satisfying per(Y ) ≥ Φ̄n−1 (Y ) on H+
n
by Heyfron’s hook-dominance ordering [4]. Summing Lieb’s permanent defect over i = 1, . . . , n
admits the equivalent bosonic Fock-space representation [2]
n
X
i=1

∥Dvi wi ∥2Fock =

n
X

per(Y ) − Yii per(Y [{i}c ]) = n per(Y ) − S(Y ) = (n − 1) per(Y ) − Φn−1 (Y ),


i=1

(2)
J
where Ψ := v1 ⊙ · · · ⊙ vn ∈ Symn (Cd ) has squared norm ∥Ψ∥2Fock = per(Y ), wi := j̸=i vj , and
Dvi = Mv∗i is the bosonic annihilation operator under the permanent inner product ⟨x1 ⊙ · · · ⊙
xm , y1 ⊙ · · · ⊙ ym ⟩Fock = per(⟨xa , yb ⟩).
For any Y ∈ H+
n with per(Y ) > 0, define the normalized Fock defect ratio
RFock (Y ) :=

Pn

2
i=1 ∥Dvi wi ∥Fock
2
∥Ψ∥Fock

= n−

S(Y )
∈ [0, n − 1].
per(Y )

(3)

Whenever Φ̄n−1 (Y ) > 0, the ratio RFock (Y ) and the top-hook quotient per(Y )/Φ̄n−1 (Y ) are in
strictly increasing bijection:
n−1
per(Y )
=
,
n − 1 − RFock (Y )
Φ̄n−1 (Y )
n−1
RFock (Y ) ≥ α ⇐⇒ per(Y ) ≥
Φ̄n−1 (Y )
n−1−α

(4)
(α < n − 1).

In companion record [2], the Bosonic Fischer–Fock Nullity Conjecture was proposed: for every
Y ∈ H+
n of rank r ≤ n − 1 and nullity ν := n − r ≥ 1 with per(Y ) > 0,
ν
n−r
=
.
2
2

RFock (Y ) ≥

(5)

Both per(Y ) and S(Y ) are multilinear of degree 1 in the squared column norms dj := ∥vj ∥2 . If
any column vanishes, per(Y ) = S(Y ) = 0; otherwise, rescaling vj 7→ vj /∥vj ∥ leaves RFock (Y ) and
per(Y )/Φ̄n−1 (Y ) strictly invariant, reducing (5) to unit vectors v1 , . . . , vn ∈ Cd , i.e., configurations
of n points in CPd−1 .
In this paper, we develop the coherent-state and Majorana–Bloch representation of per(Y )
∼ S 2 ) is
and S(Y ) [7, 3, 15, 13, 14], and show that minimizing RFock (Y ) in rank d = 2 (CP1 =
governed by spherical t-designs and canonical quantum state designs [1, 18, 16, 19, 17]:
• Universal tight-frame upper bound (Theorem 2.1(b)): For every unit-norm tight frame
in Cd (d ≥ 2), projective Cauchy–Schwarz gives the strict upper bound RFock (Y ) < n(n−1)
n+d−1
).
(per /Φ̄n−1 < n+d−1
d−1
2


• Rank-1 and rank-2 rigidity at n ∈ {3, 4, 5} via quadrupole SOS (Theorem 3.1):
Rank-1 matrices with nonzero columns satisfy RFock (Y ) = n − 1 > n−1
2 (with Φ̄n−1 (Y ) = 0).
In rank 2, the universal E4 quadrupole SOS proves (5) at n = 3 (unique Mercedes-Benz
trine equality, RFock = 12 ), at n = 4 (unique qubit SIC-POVM regular tetrahedron equality,
3
RFock = 1, per /Φ̄3 = 32 ), and at n = 5 (strict unconstrained bound RFock > 98
57 > 2 via a
direct five-line rank-1 projection parity proof that no 5-point equal-weight spherical 2-design
exists on S 2 ).
• Sharp balanced n = 5 quadrupole rigidity (Theorem 3.2): For every balanced (s = 0)
5-point configuration on S 2 , a new spectral Cauchy–Schwarz reduction proves the sharp
quadrupole-norm floor ∥Q∥2F ≥ 16 , yielding the exact sharp bounds RFock (Y ) ≥ 47 and
per(Y ) ≥ 16
9 Φ̄4 (Y ) with unique regular triangular bipyramid equality.
• Three orthonormal bases at n = 6 via matching enumeration (Theorem 4.1):
Over any three orthonormal bases of C2 , direct E2 /E4 /E6 matching enumeration and the
25
elementary radical-free bound 2abc ≤ a2 + b2 prove RFock (Y ) ≥ 12
5 and per(Y ) ≥ 13 Φ̄5 (Y )
with unique 3-MUB regular octahedron equality.

2

Projective Coherent-State Representation, Tight-Frame Upper
Bound, and Universal E4 Quadrupole SOS

Let µ denote the unique U (d)-invariant Borel probability measure on CPd−1 (identified with unit
vectors ψ ∈ Cd up to phase). For d = 2 and a unit spinor v ∈ C2 , let b := v ∗ σv ∈ S 2 ⊂ R3 be
its unit Bloch vector, where σ = (σx , σy , σz ) are the Pauli matrices, so that vv ∗ = 12 (I2 + b · σ)
and |⟨u, v⟩|2 = 12 (1 + bu · bv ). For n unit vectors b1 , . . . , bn ∈ S 2 and any integer m ≥ 0 with
2m ≤ n, define the (2m)-th Bloch pairing invariant
E2m (b1 , . . . , bn ) :=

X

X

Y

(ba · bb ),

(6)

I⊆{1,...,n} π∈M(I) {a,b}∈π
|I|=2m

where M(I) denotes the set of all (2m−1)!! perfect matchings of I (with E0 := 1, E2 = i<j bi ·bj ,
P
and E4 = a<b<c<e [(ba · bb )(bc · be ) + (ba · bc )(bb · be ) + (ba · be )(bb · bc )]). Define also the
dipole vector, frame operator, trace-free quadrupole tensor, and dipole quadrupole tensor:
P

s :=

n
X

bi ,

M :=

i=1

n
X

bi bTi ,

Q := M −

i=1

1
T := ssT − ∥s∥2 I3 .
3

n
I3 ,
3

(7)

Theorem 2.1 (Coherent-State Permanents, Strict Tight-Frame Ceiling, and Universal E4
d
Quadrupole SOS). Let n ≥ 2 and d ≥ 1, and let Y = V ∗ V ∈ H+
n have columns v1 , . . . , vn ∈ C .
(a) (Projective Coherent-State Integral.) Writing S(Y ) :=
(n + d − 1)!
per(Y ) =
(d − 1)!

Z

(n + d − 2)!
S(Y ) =
(d − 1)!

Z

n
Y

CPd−1 j=1
n
X

CPd−1 i=1

2
c
i=1 ∥vi ∥ per(Y [{i} ]),

Pn

|⟨ψ, vj ⟩|2 dµ(ψ),

(8)

Y

(9)

∥vi ∥2

|⟨ψ, vj ⟩|2 dµ(ψ).

j̸=i

In particular, if every column vj is nonzero, then per(Y ) > 0.
(b) (Strict Universal Tight-Frame Upper Bound.) Suppose d ≥ 2 and {v1 , . . . , vn } ⊂ Cd is a
P
unit-norm tight frame (i.e. ∥vi ∥ = 1 for all i and ni=1 vi vi∗ = nd Id ; note n ≥ d ≥ 2). Then
per(Y ) > 0, Φ̄n−1 (Y ) > 0, and the strict upper bounds hold:
RFock (Y ) <

n(n − 1)
,
n+d−1

equivalently
3

per(Y )
n+d−1
<
.
d−1
Φ̄n−1 (Y )

(10)


(c) (All-n Majorana–Bloch Expansion and Universal E4 Quadrupole SOS.) Suppose d = 2 and
every vj ∈ C2 is nonzero with Bloch vector bj := (vj∗ σvj )/∥vj ∥2 ∈ S 2 . Then
⌊n/2⌋

per(Y )
(n + 1)! X
1
Qn
=
E2m (b1 , . . . , bn ).
2
n
∥v
∥
2
(2m
+ 1)!!
j
j=1
m=0

(11)

Moreover, for every n ≥ 3 and every b1 , . . . , bn ∈ S 2 , the fourth pairing invariant satisfies
the exact universal trace and sum-of-squares identities
n(5n − 18) 5n − 12
1
1
1
−
∥s∥2 + ∥s∥4 + tr(Q2 ) − sT Qs
(12)
24
12
8
4
2
n
n(5n − 18) n − 2
3 2
1X
1
1
=
+
−
∥s∥2 + ∥s∥4 + Q − T
∥bi × s∥2 .
24
2
32
4
4 F 8 i=1
(13)

E4 (b1 , . . . , bn ) =

resolution of the identity onR the irreducible U (d)Proof. Part (a). By the classical coherent-state
n+d−1
n
d
module Sym (C ) of dimension d−1 [3, 15, 13, 14], the operator A := CPd−1 (ψψ ∗ )⊗n dµ(ψ)
maps into Symn (Cd ), commutes with U ⊗n for all U ∈ U (d), and has tr(A) = 1. By Schur’s
lemma,
!Z
n+d−1
PSymn =
(ψψ ∗ )⊗n dµ(ψ).
d−1
CPd−1
1
On the other hand, expanding PSymn = n!
Nn
∗
tracing against j=1 (vj vj ) yields


tr PSym

n

n
O

(vj vj∗ )

j=1


σ∈Sn Wσ (where Wσ permutes tensor factors) and

P

n
1
1 X Y
⟨vj , vσ(j) ⟩ =
=
per(Y ).
n! σ∈S j=1
n!
n

Multiplying by n! gives (8). If every vj ̸= 0, the integrand nj=1 |⟨ψ, vj ⟩|2 is strictly positive on
the open full-measure complement Ω := {ψ ∈ CPd−1 : ⟨ψ, vj ⟩ =
̸ 0 ∀j} of n projective hyperplanes,
so per(Y ) > 0. Applying (8) to each (n − 1) × (n − 1) principal submatrix Y [{i}c ] and summing
with weights ∥vi ∥2 yields (9).
Q

Part (b). Since ni=1 vi vi∗ = nd Id , every unit vector ψ ∈ Cd satisfies ni=1 |⟨ψ, vi ⟩|2 = nd > 0. On
Q
the full-measure open set Ω where nj=1 |⟨ψ, vj ⟩|2 > 0, Cauchy–Schwarz gives
P

P

n
X

n
X

1
2
|⟨ψ,
v
⟩|
≥ n2
i
2
|⟨ψ,
v
⟩|
i
i=1
i=1

=⇒

n
X

1
≥ nd,
|⟨ψ, vi ⟩|2
i=1

with equality at ψ ∈ Ω if and only if |⟨ψ, v1 ⟩|2 = · · · = |⟨ψ, vn ⟩|2 = d1 . Because Ω is dense in
CPd−1 and the integrand is continuous, equality after integration would force |⟨ψ, v1 ⟩|2 = d1 for
all unit ψ ∈ Cd , i.e., v1 v1∗ = d1 Id , contradicting rank(v1 v1∗ ) = 1 < 2 ≤ d. Hence the integrated
inequality is strictly sharp:
(n + d − 2)!
S(Y ) =
(d − 1)!

Z X
n

n
Y
1
nd
|⟨ψ, vj ⟩|2 dµ(ψ) >
per(Y ).
2
n+d−1
Ω i=1 |⟨ψ, vi ⟩|
j=1

nd
Since d ≥ 2 and per(Y ) > 0, we have S(Y ) > n+d−1
per(Y ) ≥ per(Y ), so Φ̄n−1 (Y ) =
(S(Y ) − per(Y ))/(n − 1) > 0. The strict equivalence with (10) follows directly from (n + d −
1)S(Y ) > nd per(Y ) (Lean 4: OV99.tight_frame_fock_ceiling_equiv, OV99.tight_frame_
hook_ceiling_equiv).
Part (c). By multilinearity in ∥vj ∥2 , assume ∥vj ∥ = 1. For d = 2, CP1 ∼
= S 2 with |⟨ψ, vj ⟩|2 =
1
∗
2
2
2 (1 + u · bj ), where u = ψ σψ ∈ S carries the normalized surface measure dσ on S (the spinor

4


identity 2|⟨u, v⟩|2 = ∥u∥2 ∥v∥2 + Bu · Bv is certified constructively over Z[i]2 in OV99.spinor_
Q
P
Q
inner_bloch_identity). Expanding nj=1 (1 + u · bj ) = I⊆{1,...,n} j∈I (u · bj ) in (8), odd-|I|
integrals vanish by u 7→ −u. For |I| = 2m, let x ∼ N (0, I3 ) in R3 and write x = ru with r = ∥x∥
Q
P
Q
independent of u ∼ σ. By Isserlis–Wick’s theorem, E[ j∈I (x · bj )] = π∈M(I) {a,b}∈π (ba · bb ),
while E[r2m ] = 2m Γ(m + 32 )/Γ( 32 ) = (2m + 1)!!. Dividing by (2m + 1)!! yields (11).
To derive (12)–(13), set gij := bi · bj (gii = 1). Directly from the 3 × 3 definitions (7) we have
P
P
2
T
2 = tr(Q2 ) + n2 , and sT M s = P
∥s∥ = i,j gij = n + 2E2 , tr(M 2 ) = i,j gij
i,j,k gij gik = s Qs +
3
n
2
3 ∥s∥ (Lean 4: OV99.gram_dipole_normSq, OV99.gram_trM2_eq_sum_dotSq, OV99.gram_sMs_
eq_sum_tripleDot). Partitioning the n4 ordered 4-tuples (i, j, k, l) ∈ {1, . . . , n}4 in ∥s∥4 =
P
i,j,k,l gij gkl into five disjoint equality types:
(i) i = j = k = l (1 pattern): contributes n.
(ii) Three equal, one distinct (4 patterns): contributes 4

a̸=b gab = 8E2 .

P

(iii) Two equal pairs (3 patterns): i = j ̸= k = l contributes n(n − 1); i = k ̸= j = l and
i = l ̸= j = k contribute 2(tr(M 2 ) − n).
(iv) One equal pair, two distinct (6 patterns): i = j or k = l (2 patterns) contributes 4(n − 2)E2 ;
P
the 4 cross-pair patterns each contribute a,b,c distinct gab gac = sT M s − tr(M 2 ) − 4E2 .
(v) All four distinct (1 pattern): contributes 8E4 (each pairing of a 4-set arises in 23 = 8 ordered
ways).
Summing (i)–(v) and substituting 2E2 = ∥s∥2 − n gives
8E4 = ∥s∥4 + 2 tr(M 2 ) − 4sT M s − (2n − 8)∥s∥2 + n2 − 6n.
2

Substituting tr(M 2 ) = tr(Q2 ) + n3 and sT M s = sT Qs + n3 ∥s∥2 yields (12) (Lean 4: OV99.
universal_E4_trace_identity). Finally, since tr(Q) = 0 implies tr(QT ) = sT Qs and tr(T 2 ) =
Pn
2
3
3 T
3
2
T
4
2
4
2
2
i=1 ∥bi × s∥ = n∥s∥ − s M s =
3 ∥s∥ , we have ∥Q − 4 T ∥F = tr(Q ) − 2 s Qs + 8 ∥s∥ , while
2n
2
T
3 ∥s∥ − s Qs; combining these two nonnegative forms yields (13) (Lean 4: OV99.universal_
E4_sos_identity, and directly from symbolic Bloch vectors at n = 4, 5 in OV99.n4_E4_trace_
from_vectors and OV99.n5_E4_sos_from_vectors).
Remark 2.2 (Role of the Tight-Frame Upper Bound). Theorem 2.1(b) provides a clean, dimensionuniform upper bound valid for every unit-norm tight frame in Cd (d ≥ 2), including all SIC-POVMs,
MUBs, and equiangular tight frames [17]. As the proof shows, the inequality is always strict
for d ≥ 2 and is not tight (compare Table 1); it serves as a universal ceiling complementing the
conjectured lower bound n−d
2 rather than a sharp two-sided squeeze.

3

Qubit SIC-POVM Rigidity at n = 4 and Sharp Balanced Bipyramid Rigidity at n = 5

Recall that a finite set {b1 , . . . , bn } ⊂ S 2 is an equal-weight spherical 2-design on S 2 [1] if and
only if its dipole and trace-free quadrupole both vanish: s = 0 and Q = 0. At n = 4, spherical
2-designs on S 2 are precisely regular tetrahedra (bi · bj = − 13 for all i =
̸ j), which correspond
under the Bloch map to qubit SIC-POVMs (|⟨vi , vj ⟩|2 = 31 ∥vi ∥2 ∥vj ∥2 for all i ̸= j) [16, 19].
Theorem 3.1 (Rank-≤ 2 Bosonic Fock Nullity Bounds at n ∈ {3, 4, 5} and Unique Qubit
2
SIC-POVM Rigidity). Let Y = V ∗ V ∈ H+
n haveQrank(Y ) ≤ 2 and nonzero columns v1 , . . . , vn ∈ C
with Bloch vectors b1 , . . . , bn ∈ S 2 and P0 := nj=1 ∥vj ∥2 > 0. By Theorem 2.1(a), per(Y ) > 0.
(a) (Rank-1 Boundary Case, all n ≥ 2.) If rank(Y ) = 1 (nullity ν = n − 1, all bj equal), then
ν
per(Y ) = S(Y ) = n! P0 , Φn−1 (Y ) = Φ̄n−1 (Y ) = 0, and RFock (Y ) = n − 1 > n−1
2 = 2.
5


(b) (n = 3: Mercedes-Benz Trine Rigidity.)
∆3 (Y ) := 5 per(Y ) − 2S(Y ) = 2P0 ∥s∥2 ≥ 0,

RFock (Y ) ≥

1
,
2

with equality if and only if s = 0, i.e., {b1 , b2 , b3 } is an equilateral Mercedes-Benz trine on
a great circle of S 2 (|⟨vi , vj ⟩|2 = 41 ∥vi ∥2 ∥vj ∥2 , per(Y )/Φ̄2 (Y ) = 34 ).
(c) (n = 4: Unique Qubit SIC-POVM Rigidity.)
4
X

i
1
∥s∥2 28−∥s∥2 ≥ 0.
8
16
i=1
(14)
3
Φ̄
Consequently, RFock (Y ) ≥ 1 = 4−2
and
per(Y
)
≥
(Y
)
(strictly
sharper
than
the
full-cone
3
2
2
rank-3 threshold 65 of [2]), with equality if and only if {vi /∥vi ∥}4i=1 is a qubit SIC-POVM
(|⟨vi , vj ⟩|2 = 31 ∥vi ∥2 ∥vj ∥2 for all i ̸= j).

∥Dvi wi ∥2Fock −∥Ψ∥2Fock = 3 per(Y )−S(Y ) = P0

h3

∥Q−T ∥2F +

(d) (n = 5: Unconstrained Strict 2-Design Relaxation.)
5
h 73
i
187
3 2 21 X
21
21
Q− T +
per(Y ) − S(Y ) = P0
∥s∥2 +
∥s∥4 +
∥bi × s∥2 > 0, (15)
57
38
152
19
4 F 38 i=1
98
114
yielding the strict unconstrained bounds RFock (Y ) > 57
> 32 = 5−2
2 and per(Y ) > 65 Φ̄4 (Y ).

Proof. Divide by P0 > 0 and assume ∥vj ∥ = 1. Since vj ̸= 0, Theorem 2.1(a) guarantees
per(Y ) > 0.
Part (a). If rank(Y ) = 1, all unit columns vj differ only by phases, so Y is diagonally unitarily
congruent to the all-ones matrix Jn . Thus per(Y ) = n!, every (n − 1) × (n − 1) principal
minor has permanent (n − 1)!, S(Y ) = n(n − 1)! = n!, Φn−1 (Y ) = S(Y ) − per(Y ) = 0, and
RFock (Y ) = n − 1 > n−1
2 for all n ≥ 2 (Lean 4: OV99.rank1_perm_and_S_formula).
2

Part (b). By (11), at n = 3 we have per(Y ) = 3 + E2 = 3+∥s∥
, while each 2 × 2 principal
2
2

3+b ·b

i j
2
submatrix has permanent
, so S(Y ) = 9+E
= 15+∥s∥
. Thus 5 per(Y )−2S(Y ) = 2∥s∥2 ≥ 0,
2
2
4
and equality holds iff b1 + b2 + b3 = 0, which forces ∥bi + bj ∥2 = ∥ − bk ∥2 = 1 and hence
bi · bj = − 12 for all i ̸= j (Lean 4: OV99.n3_gram_S_from_spinors, OV99.n3_trine_rigidity_
from_vectors).

Part (c). By (11) at n = 4 and n = 3:
per(Y ) =

15 5
1
+ E2 + E4 ,
2
2
2

S(Y ) =

4
X

3 + E2 ({bj }j̸=i ) = 12 + 2E2 ,


i=1

since each unordered pair {a, b} lies in two 3-subsets. Substituting E2 = 12 (∥s∥2 − 4) and (12) at
n = 4 gives
3 per(Y ) − S(Y ) =

21 11
3
7
3
3
3
+ E2 + E4 = ∥s∥2 + ∥s∥4 + tr(Q2 ) − sT Qs.
2
2
2
4
16
8
4

Using ∥Q−T ∥2F = tr(Q2 )−2sT Qs+ 23 ∥s∥4 yields (14) (proved directly from symbolic Bloch vectors
in Lean 4: OV99.n4_sic_povm_sos_from_vectors). Since ∥bi ∥ = 1, Cauchy–Schwarz gives
∥s∥2 ≤ 16 < 28, so 28−∥s∥2 ≥ 12 > 0. Thus the right-hand side of (14) is nonnegative and vanishes
iff s = 0 and Q = 0 (OV99.n4_sic_povm_nonneg_and_rigidity). When s = 0 and M = 43 I3 ,
P
P
the 4 × 4 Gram matrix G = (bi · bj ) satisfies i,j Gij = ∥s∥2 = 0 and i,j G2ij = tr(M 2 ) = 16
3 ,
whence the residual matrix R := 4I4 − J4 − 3G satisfies
X
i̸=j

(3Gij + 1)2 = 9

X
i̸=j

G2ij + 6

X

Gij + 12 = 9

i̸=j

6

 16

3


− 4 + 6(−4) + 12 = 0,


forcing bi · bj = − 31 for every i ̸= j (a regular tetrahedron / qubit SIC-POVM; certified constructively in Lean 4 as OV99.n4_zero_dipole_zero_quad_implies_tetrahedron). Conversely,
every regular tetrahedron has s = 0 and Q = 0. Finally, 3 per(Y ) ≥ S(Y ) is equivalent to
2 per(Y ) ≥ Φ3 (Y ) = 3Φ̄3 (Y ) (OV99.n4_rank2_perm_to_hook_3_2).
15
3
75
15
1
Part (d). At n = 5, (11) gives per(Y ) = 45
2 + 2 E2 + 2 E4 and S(Y ) = 2 + 2 E2 + 2 E4 .
Substituting E2 = 12 (∥s∥2 − 5) and (13) at n = 5 yields the exact identity in (15) (Lean 4: OV99.
n5_two_design_relaxation_from_vectors).
Every term on the right-hand side of (15) is nonnegative and could vanish only if s = 0 and
Q = 0, i.e., if {b1 , . . . , b5 } ⊂ S 2 were a 5-point equal-weight spherical 2-design. We prove directly
in five lines that no such configuration exists (cf. [10] for the classical classification of spherical
2-design cardinalities on S 2 ): if B ∈ R5×3 has rows bTi with B T 1 = 0 and B T B = 53 I3 , then
P := 35 BB T is a rank-3 orthogonal projection on R5 orthogonal to the rank-1 projection 15 J5 .
Hence R := I5 − P − 15 J5 is a rank-1 orthogonal projection, so R = uuT for a unit vector u ∈ R5
with u ⊥ 1. Reading the diagonal entries gives

1
1
3
(1 ≤ i ≤ 5),
u2i = Rii = 1 − ∥bi ∥2 − =
5
5
5
√
√
P
so 5 ui ∈ {−1, +1} for every i. Yet u ⊥ 1 requires 5i=1 ( 5 ui ) = 0, impossible because the sum
of five odd integers is odd (Lean 4: OV99.n5_parity_no_five_pm1_sum_zero). Thus at least one
98
of ∥s∥2 or ∥Q − 34 T ∥2F is strictly positive, proving the strict inequality in (15), RFock (Y ) > 57
> 32 ,
114
and per(Y ) > 65 Φ̄4 (Y ) (OV99.n5_strict_and_beats_nullity_half).
While Theorem 3.1(d) gives only the qualitative non-vanishing ∥Q∥2F > 0 when s = 0, our
next theorem upgrades the five-line rank-1 projection obstruction into an exact sharp quantitative
quadrupole-norm floor for every balanced 5-point configuration on S 2 , pinning down the sharp
minimum of RFock on the entire balanced slice s = 0.
Theorem 3.2 (Sharp Balanced n = 5 Quadrupole Floor and Unique Regular Triangular
Bipyramid Rigidity). Let Y = V ∗ V ∈ H+
columns v1 , . . . , v5 ∈ C2
5 have rank(Y ) ≤ 2 and nonzero
P
whose unit Bloch vectors {b1 , . . . , b5 } ⊂ S 2 are balanced, i.e., s = 5i=1 bi = 0, with P0 :=
Q5
P5
2
T
j=1 ∥vj ∥ > 0. Let λ1 ≥ λ2 ≥ λ3 ≥ 0 be the eigenvalues of the frame operator M =
i=1 bi bi .
Then:
(a) (Sharp Spectral Spread.) The eigenvalues of M satisfy λ1 − λ3 ≥ 12 , with equality if and only
if {b1 , . . . , b5 } is a regular triangular bipyramid (two antipodal poles plus an equilateral
equatorial trine, λ1 = 2, λ2 = λ3 = 32 ).
(b) (Sharp Quadrupole-Norm Floor.) The trace-free quadrupole Q = M − 53 I3 satisfies
∥Q∥2F ≥

1
,
6

(16)

with equality if and only if {b1 , . . . , b5 } is a regular triangular bipyramid.
(c) (Sharp Balanced n = 5 Fock and Permanent-to-Hook Rigidity.)
13 per(Y ) − 4S(Y ) =

35 
1
P0 ∥Q∥2F −
≥ 0,
8
6

(17)

7
so every balanced rank-≤ 2 Gram matrix Y ∈ H+
5 satisfies RFock (Y ) ≥ 4 and per(Y ) ≥
16
9 Φ̄4 (Y ), with equality if and only if {b1 , . . . , b5 } is a regular triangular bipyramid.

Proof. Let B ∈ R5×3 have rows bTi and G := BB T ∈ R5×5 . Since s = B T 1 = 0 and rank(G) ≤ 3,
we have dim ker(G) ≥ 2 and 1 ∈ ker(G), so there exists a unit vector u ∈ R5 satisfying u ⊥ 1 and
Gu = 0. Let {v1 , v2 , v3 } be an orthonormal eigenbasis of G on span(1, u)⊥ with corresponding
7


eigenvalues λ1 ≥ λ2 ≥ λ3 ≥ 0 (matching those of M = B T B, so λ1 + λ2 + λ3 = tr(M ) = 5). Since
{v1 , v2 , v3 , √15 1, u} is an orthonormal basis of R5 , every coordinate i ∈ {1, . . . , 5} satisfies
3
X

2
vik
= 1−

k=1

Because

1
4
− u2i = − u2i ,
5
5

3
X

1 = Gii =

2
λk vik
.

(18)

k=1

4
4
2
2
2
k=1 λk vik = 1 > 0, we have 5 − ui > 0 strictly for every i, so ui < 5 .

P3

Part (a). From (18), λ3 ( 45 − u2i ) ≤ 1 ≤ λ1 ( 45 − u2i ) for all i. Setting a := mini u2i and b :=
5
5
maxi u2i < 45 gives λ1 ≥ 4−5b
and λ3 ≤ 4−5a
. Replacing u by −u if necessary, I+ := {i : ui ≥ 0}
has size p ∈ {3, 4} and I− := {i : ui < 0} has size q = 5 − p ∈ {1, 2}.
• If (p, q) = (4, 1) with I− = {j}: then u2j = ( i̸=j ui )2 ≥ i̸=j u2i = 1 − u2j , so b ≥ u2j ≥ 12 and
5
5
40
50
1
4a ≤ 1 − u2j ≤ 12 =⇒ a ≤ 18 . Hence λ1 − λ3 ≥ 4−5/2
− 4−5/8
= 10
3 − 27 = 27 > 2 .
√
√
P
P
• If (p, q) = (3, 2): set α := a ≥ 0 and β := b > 0. First, 3α ≤ i∈I+ ui = j∈I− (−uj ) ≤ 2β,
so t := α/β ∈ [0, 23 ]. Second, for every i ∈ I+ , (ui − α)(β − ui ) ≥ 0 implies u2i ≤ (α + β)ui − αβ;
P
summing over the three indices in I+ gives i∈I+ u2i ≤ (α + β)(2β) − 3αβ = 2β 2 − αβ. Adding
P
P5
4
1
2
2
2
2
2
j∈I− uj ≤ 2β yields 1 =
i=1 ui ≤ (4 − t)b, so b ≥ b0 := 4−t . Since a = t b with t ≤ 9 < 1
and 0 < 4 − 5b ≤ 4 − 5t2 b, we have
P

P

5
5
25(b − b0 )
25t2 (b − b0 )
5
5
−
=
≥
=
−
,
2
2
2
4 − 5b 4 − 5b0
(4 − 5b)(4 − 5b0 )
(4 − 5t b)(4 − 5t b0 )
4 − 5t b 4 − 5t2 b0
and therefore
λ1 − λ3 −

5
5
1
(2 − 3t)(12 + 47t − 10t2 )
1
≥
−
− =
≥ 0
2
2
4 − 5b0 4 − 5t b0 2
2(11 − 4t)(16 − 4t − 5t2 )

for all t ∈ [0, 32 ] (Lean 4: OV99.n5_balanced_spectral_gap_half), with equality iff t = 23 ,
3
2
b = 10
, a = 15
, λ1 = 2, and λ3 = λ2 = 32 .
Equality characterization then follows identically to Part (b) below.
Part (b). Let µk := λk − 53 be the eigenvalues of Q. By (18), for every i ∈ {1, . . . , 5},
3
X

2
µk vik
= 1−

k=1


54
5u2i − 1
− u2i =
.
3 5
3

Applying Cauchy–Schwarz over k ∈ {1, 2, 3} to
 5u2 − 1 2
i

3

≤

3
X

2
µ2k vik

k=1

k=1 (µk vik )vik gives

P3

3
 X

2
vik


=

k=1

4

5

Dividing by 45 − u2i > 0, summing over i = 1, . . . , 5, and using
∥Q∥2F =

3
X
k=1

µ2k =

5 X
3
X

2
µ2k vik
≥

i=1 k=1

− u2i

3
X

2
µ2k vik
.

k=1
2
i=1 vik = 1 for each k yields

P5

5
(5u2i − 1)2
5X
.
9 i=1 4 − 5u2i

(19)

Using the exact polynomial division identity (5x − 1)2 = (4 − 5x)2 − 6(4 − 5x) + 9 together with
P5
2
i=1 ui = 1, we simplify the right-hand side of (19) to
5 
5
X
5X
9 
1
25
−2 − 5u2i +
=
5
− .
2
2
9 i=1
3
4 − 5ui
4 − 5ui
i=1

8


√
√ √
P
P
24−t2
Rescaling ti := 30 ui ∈ (− 24, 24), we have 5i=1 ti = 0, 5i=1 t2i = 30, and 4 − 5u2i = 6 i ,
P
6
17
so (16) reduces to proving that F (t) := 5i=1 h(ti ) with h(t) := 24−t
2 satisfies F (t) ≥ 10 on
√ √ 5 P
P 2
ti = 0,
S := {t ∈ (− 24, 24) :
ti = 30}, with equality iff t is a permutation of
±(2, 2, 2, −3, −3).
6
6
17
Note that (2, 2, 2, −3, −3) ∈ S achieves F = 3 · 20
+ 2 · 15
= 17
10 . Any t ∈ S with F (t) ≤ 10
√
√
6
17
obeys 24−t2 < 10 and hence |ti | ≤ 21 < 24, so this sublevel set is compact and F attains its
i
global minimum at some t∗ ∈ S. The constraint gradients 1 and 2t∗ are linearly independent
P
P
(since t∗i = 0 and (t∗i )2 = 30 > 0). By the first-order Lagrange multiplier condition, there
exist λ, µ ∈ R such that g(t∗i ) = 0 for all i = 1, . . . , 5, where
g(t) := h′ (t) − λ − 2µt =

12t
− λ − 2µt,
(24 − t2 )2

g ′ (t) =

36(8 + t2 )
− 2µ.
(24 − t2 )3

8+y
′
Since y 7→ (24−y)
3 is strictly increasing on [0, 24), g (t) is even and strictly increasing in |t|. If
√
√
1
2µ ≤ 48
, then g ′ (t) > 0 on (− 24, 24) \ {0}, so g has at most one root (impossible on S).
√
1
Hence 2µ > 48
, and there is a unique τ ∈ (0, 24) with g ′ (±τ ) = 0: g is strictly increasing on
√
√
(− 24, −τ ], strictly decreasing
on
[−τ,
τ
],
and
strictly
increasing
on
[τ,
24). Thus g has at most
√ √
three distinct roots on (− 24, 24); moreover, whenever three distinct roots s < m < r exist,
the middle root must satisfy m ∈ (−τ, τ ) strictly (otherwise g is monotone on one side of ±τ and
loses a root), so g ′ (m) < 0.
By the second-order necessary condition at the constrained minimizer t∗ , every tangent vector
P
P
P
v ∈ R5 with 5i=1 vi = 0 and 5i=1 t∗i vi = 0 satisfies 5i=1 g ′ (t∗i )vi2 ≥ 0. If m appeared with
multiplicity ≥ 2 (say t∗1 = t∗2 = m), then v = (1, −1, 0, 0, 0) would be tangent and give 2g ′ (m) < 0,
a contradiction. Therefore, up to permutation and t 7→ −t, the coordinates of t∗ fall into one of
three exhaustive cases:

(i) Two distinct
A (4, 1) pattern (a, a, a, a, −4a) gives 20a2 = 30 =⇒ (−4a)2 = 24,
√ values:
√
2
outside (− 24, 24). A (3, 2) pattern (a, a, a, − 32 a, − 32 a) gives 15
2 a = 30 =⇒ a = ±2, i.e.,
17
t∗ = ±(2, 2, 2, −3, −3) with F (t∗ ) = 10
.
(ii) Three distinct values, pattern (2, 1, 2): t∗ = (r, r, m, s, s) with m2 < 24. From 2r + 2s =
2
2
−m and 2r2 + 2s2 = 30 − m2 , we have r2 + s2 = 15 − m2 and rs = 3m 8−60 , whence
3
(24 − r2 )(24 − s2 ) = 64
(3m4 + 136m2 + 5808) > 0 and
F (t∗ ) −

17
3(m2 − 4)2 (17m2 + 132)
=
≥ 0
10
10(24 − m2 )(3m4 + 136m2 + 5808)

(Lean 4: OV99.n5_balanced_subcase_212_exact), strictly positive unless m2 = 4 (which
collapses {r, s} = {±2, ∓3} back to case (i)).
(iii) Three distinct values, pattern (3, 1, 1): t∗ = (r, r, r, m, s) (covering (1, 1, 3) via t 7→ −t). From
m + s = −3r and m2 + s2 = 30 − 3r2 , we have ms = 6r2 − 15; real distinct m, s require
(m − s)2 = 60 − 15r2 > 0, i.e., r2 < 4, while (24 − m2 )(24 − s2 ) = 9(2r2 − 3)2 > 0 forces
2r2 ̸= 3. Direct rationalization gives
(4 − r2 ) 207 + r2 (864 − 68r2 )
17
F (t ) −
=
10
10(24 − r2 )(2r2 − 3)2
∗


> 0

since 864 − 68r2 > 864 − 272 = 592 > 0 on r2 ∈ [0, 4) (Lean 4: OV99.n5_balanced_subcase_
311_exact).
Hence F (t) ≥ 17
10 with equality iff t is a permutation of ±(2, 2, 2, −3, −3), proving (16).
For equality in (16), we must simultaneously have u = ± √130 (2, 2, 2, −3, −3) (up to permutation) and equality in Cauchy–Schwarz for every i ∈ {1, . . . , 5} in (19). Cauchy–Schwarz equality at
9


(5u2i −1)/3
, which evaluates to + 13
4/5−u2i
3
(λk = 2) on the two indices with u2i = 10
(say i ∈ {4, 5}) and to − 16 (λk = 32 ) on the three indices
P
3
2
with u2i = 15 (i ∈ {1, 2, 3}). Since k=1 λk = 5 and every eigenvector vk is nonzero, necessarily
(λ1 , λ2 , λ3 ) = (2, 32 , 32 ), v11 = v21 = v31 = 0, and v42 = v43 = v52 = v53 = 0. Because ∥v1 ∥ = 1 and
v1 ⊥ 1, v41 = −v51 = ± √12 . Thus, in the eigenbasis of M = diag(2, 32 , 23 ), b4 = −b5 = ±e1 are

index i forces all k with vik ̸= 0 to share the common value µk =

antipodal poles, while b1 , b2 , b3 ⊥ e1 are three equatorial unit vectors summing to 0, i.e., an
equilateral equatorial trine—uniquely the regular triangular bipyramid.

1
2
Part (c). When s = 0, E2 = − 52 and (12) gives E4 = 35
24 + 4 ∥Q∥F . Substituting into
15
3
95
3
75
15
1
935
1
2
2
per(Y )/P0 = 45
2 + 2 E2 + 2 E4 = 16 + 8 ∥Q∥F and S(Y )/P0 = 2 + 2 E2 + 2 E4 = 48 + 8 ∥Q∥F
yields (17) immediately (Lean 4: OV99.n5_balanced_bipyramid_rfock_identity). Combining
7
16
(17) with (16) and (4) gives RFock (Y ) ≥ 5 − 13
4 = 4 and per(Y ) ≥ 9 Φ̄4 (Y ) with unique regular
triangular bipyramid equality.

4

Exact 3-Basis / 3-MUB Octahedron Rigidity at n = 6 and
Quantum-Design Census

At n = 6, even parity permits spherical 2-designs—indeed a spherical 3-design—in the form of the
regular octahedron {±e1 , ±e2 , ±e3 } ⊂ S 2 , corresponding under the Bloch map to the complete
set of three Mutually Unbiased Bases (3 MUBs: the X, Y, Z eigenbases of C2 ) [18]. Unlike the
quadrupole SOS used at n = 4 or the spectral Cauchy–Schwarz reduction at n = 5, the rigidity
theorem for three orthonormal bases at n = 6 is proved directly by exact E2 /E4 /E6 matching
enumeration combined with an elementary radical-free three-variable inequality.
Theorem 4.1 (Exact 3-Orthonormal-Bases / 3-MUB Octahedron Rigidity at n = 6). Let
2
Y = V ∗ V ∈ H+
6 be the Gram matrix of three orthonormal bases of C (or, by norm multilinearity,
any three orthogonal bases with nonzero columns grouped into pairs (v2a−1 , v2a ) having antipodal
Bloch vectors ±ua ∈ S 2 , a ∈ {1, 2, 3}), and let x := u1 · u2 , y := u1 · u3 , z := u2 · u3 ∈ [−1, 1],
Q
with P0 := 6j=1 ∥vj ∥2 > 0. Then:

18
12 
96
per(Y ) − S(Y ) =
P0 11(x2 + y 2 + z 2 ) − 9xyz ≥
P0 (x2 + y 2 + z 2 ) ≥ 0.
5
5
5

(20)

6−2
25
Consequently, RFock (Y ) ≥ 12
5 > 2 = 2 and per(Y ) ≥ 13 Φ̄5 (Y ), with equality if and only if
x = y = z = 0, i.e., the three bases are Mutually Unbiased Bases (3 MUBs / regular octahedron
on S 2 ).

Proof. Divide by P0 > 0 so ∥vj ∥ = 1, and label the six Bloch vectors by ±1, ±2, ±3 for
±u1 , ±u2 , ±u3 . We compute E2 , E4 , and E6 directly:
• E2 : each antipodal pair gives −1, while cross-pairs between ±ua and ±ub (a < b) sum to
x − x − x + x = 0; hence E2 = −3.
• E4 : a 4-subset {+a, −a, +b, −b} (a < b) contributes (−1)(−1)+2(ua ·ub )2 = 1+2(ua ·ub )2 ; any
4-subset containing one antipodal pair and one vector from each of the other two pairs cancels
upon negating one singleton. Summing over the three pairs {a, b} yields E4 = 3+2(x2 +y 2 +z 2 ).
• E6 : among the 15 perfect matchings of {+1, −1, +2, −2, +3, −3}, the single all-antipodal
matching contributes (−1)3 = −1; the 6 matchings with one antipodal pair {+a, −a} and two
cross-pairs on the remaining two bases contribute −2(x2 + y 2 + z 2 ); and each of the remaining
8 non-antipodal matchings pairs s1 u1 with s2 u2 , −s2 u2 with s3 u3 , and −s3 u3 with −s1 u1
for a unique choice of signs (s1 , s2 , s3 ) ∈ {±1}3 . The product of the three dot products is
(s1 s2 x)(−s2 s3 z)(−s3 )(−s1 )y = −s21 s22 s23 xyz = −xyz for all 23 = 8 sign choices, contributing
−8xyz. Thus E6 = −1 − 2(x2 + y 2 + z 2 ) − 8xyz.
10


By (11) at n = 6 and n = 5 (each pair lies in four 5-subsets, each 4-subset in two 5-subsets):
315 105
21
3
+
E2 + E4 + E6 = 15 + 9(x2 + y 2 + z 2 ) − 6xyz,
4
4
4
4
S(Y ) = 135 + 30E2 + 3E4 = 54 + 6(x2 + y 2 + z 2 ).

per(Y ) =

12
2
2
2
Therefore 18
5 per(Y ) − S(Y ) = 5 (11(x + y + z ) − 9xyz) (proved directly from the 15-pair,
45-matching, and 15-matching sums on three symbolic Bloch axes in Lean 4: OV99.n6_three_
basis_E2_E4_E6_from_vectors). For any a, b, c ∈ [−1, 1],

(1 + c)(a − b)2 + (1 − c)(a + b)2 = 2(a2 + b2 ) − 4abc ≥ 0

=⇒

2abc ≤ a2 + b2 .

Summing cyclically over (x, y, z) gives 6xyz ≤ 2(x2 + y 2 + z 2 ), so 9xyz ≤ 3(x2 + y 2 + z 2 ), yielding
(20) (Lean 4: OV99.n6_three_basis_amgm_bound). Equality forces x2 + y 2 + z 2 = 0, hence
x = y = z = 0 (OV99.n6_three_basis_mub_rigidity), i.e., |⟨va , vb ⟩|2 = 12 across distinct bases
25
Φ̄5 (Y ) is certified in OV99.n6_mub_perm_to_
(3 MUBs in C2 ). Equivalence with per(Y ) ≥ 13
hook_25_13.
Remark 4.2 (Two MUBs vs. Qubit SIC-POVM at n = 4 and Nine-Design Census). At n = 4,
two orthonormal bases {±u1 , ±u2 } with x = u1 · u2 have E2 = −2, E4 = 1 + 2x2 , per = 3 + x2 ,
2
and S = 8, yielding RFock = 4+4x
≥ 43 > 1 (attained at 2 MUBs, x = 0), strictly above the
3+x2
qubit SIC-POVM minimum 1. Table 1 compiles exact Fock ratios and permanent-to-top-hook
quotients across nine canonical quantum state designs and tight frames in C2 and C3 , every
single one verified in exact arithmetic with zero floating-point operations in src/verify_ov99.py.
All nine frames satisfy the strict upper bound RFock (Y ) < n(n−1)
n+d−1 of Theorem 2.1(b). Relative
ν
n−d
to the conjectured lower bound 2 = 2 of (5), the Mercedes-Benz Trine (3, 2) and the Qubit
SIC-POVM (4, 2) attain exact equality (proved in Theorem 3.1(b)–(c)), while the remaining seven
designs strictly exceed n−d
2 (proved on the balanced n = 5 slice by Theorem 3.2 and on 3-basis
n = 6 tuples by Theorem 4.1; the general lower bound (5) for arbitrary frames at n ≥ 6 or d ≥ 3
remains open).
Table 1: Exact Bosonic Fock ratios RFock (Y ) and top-hook quotients per(Y )/Φ̄n−1 (Y ) across
nine canonical quantum designs and tight frames, compared with the nullity benchmark ν2 = n−d
2
(equality at (3, 2) and (4, 2)) and Theorem 2.1(b)’s strict tight-frame upper bound n(n−1)
.
All
9
n+d−1
rows are verified in exact ring arithmetic in src/verify_ov99.py.
Quantum Design / Frame

(n, d)

ν
2

Mercedes-Benz Trine (ETF)
(3, 2) 1/2
Qubit SIC-POVM (Tetrahedron) (4, 2)
1
Qubit 2 MUBs (Square)
(4, 2)
1
Regular Triangular Bipyramid
(5, 2) 3/2
Qubit 3 MUBs (Octahedron)
(6, 2)
2
Bloch Cube (4 bases, 3-des.)
(8, 2)
3
Bloch Icosahedron (5-des.)
(12, 2) 5
Qutrit Hesse SIC-POVM
(9, 3)
3
Qutrit 4 MUBs (2-des.)
(12, 3) 9/2

5

RFock (Y ) Ceiling n(n−1)
n+d−1
1/2
1
4/3
7/4
12/5
86/21
82/11
19/5
81/14

3/2
12/5
12/5
10/3
30/7
56/9
132/13
72/11
66/7

per /Φ̄n−1 Exact Ring
√
4/3
Q[√3, i]
3/2
Q[ 3, i]
9/5
Z[i]
√
16/9
Q[ 3, i]
25/13
Z[i]
√
147/61
Q[ √3, i]
121/39
Q[ 5]
40/21
Q[ω]
154/73
Q[ω]

Formal Verification in Lean 4.36.0 and Exact Algebraic Audit

All discrete, combinatorial, matrix-permanent, spinor-to-Bloch, quadrupole SOS, parity, and
rational parts of Theorems 2.1–4.1 are machine-checked by two independent artifacts on OVH
Linux compute (ovh-compute):
11


1. Standalone zero-import Lean 4.36.0 module (lean/OV99MajoranaBloch
SICMUBFock.lean): compiles with lean -DwarningAsError=true (exit 0), zero external
imports, zero set_option, zero sorryAx, and zero Classical.choice across all 32
theorems, built on a constructive multivariate polynomial reflection engine (RExpr.norm)
and explicit first-principles definitions of GaussInt (Z[i]), Spinor (Z[i]2 ), Vec3 (Z3 ),
Hermitian Gram matrices (gramList), exact Laplace and Ryser matrix permanents
(permMat, permRyser, sumPrincipalPerms, sumPrincipalRyser), 3 × 3 frame and
quadrupole tensors (frameMatEntry, quad3Entry, QT9, Q34_144), and pairing invariants
(E2_list, E4_4, E4_5, E4_6, E6_6):
• Spinors, Matrices, Moments & Rank-1 (6 theorems): spinor_bloch_normSq, spinor_
inner_bloch_identity, gram_dipole_normSq, gram_sMs_eq_sum_tripleDot, gram_
trM2_eq_sum_dotSq, rank1_perm_and_S_formula.
• Theorem 2.1 (4 theorems): tight_frame_fock_ceiling_equiv, tight_frame_hook_
ceiling_equiv, universal_E4_trace_identity, universal_E4_sos_identity.
• Theorem 3.1 (11 theorems, directly from symbolic spinors/Bloch vectors): n3_gram_S_
from_spinors, n3_trine_rigidity_from_vectors, n4_E4_trace_from_vectors, n4_
sic_povm_sos_from_vectors, n4_sic_povm_nonneg_and_rigidity, n4_zero_dipole_
zero_quad_implies_tetrahedron, n4_rank2_perm_to_hook_3_2, n5_E4_sos_from_
vectors, n5_two_design_relaxation_from_vectors, n5_parity_no_five_pm1_sum_
zero, n5_strict_and_beats_nullity_half.
• Theorem 3.2 (4 theorems): n5_balanced_bipyramid_rfock_identity, n5_balanced_
subcase_212_exact, n5_balanced_subcase_311_exact, n5_balanced_spectral_gap_
half.
• Theorem 4.1 & Kernel-Checked Matrix Benchmarks (7 theorems): n6_three_basis_E2_
E4_E6_from_vectors, n6_three_basis_amgm_bound, n6_three_basis_mub_rigidity,
n6_mub_perm_to_hook_25_13, concrete_2mub_and_3mub_gram_permanents,
concrete_tetrahedron_and_cube_bloch_exact, quantum_design_census_and_
hierarchy.
2. Pure-stdlib zero-float algebraic verifier and test suite (src/verify_ov99.py,
tests/test_ov99.py): passes live AST auditing with AST=(0,0,0) on both scripts, passes
3/3 pytest -W error checks without mutating disk artifacts, and matches byte-for-byte the
canonical LF JSON certificates data/ov99_results.json and
data/verification_report.json (SHA256_16=49951cc507f022a5). It verifies 3 distinct
generic spinor pools at n = 3, 4, 5, 6, rank-1 matrices at n = 2, . . . , 6, 3 distinct spinor tuples
each for Theorems 3.1 and 4.1, 4 exact balanced n = 5 tilted-pole
configurations
for
√
√
Theorem 3.2, and all 9 Table 1 designs over exact Z[i], Q[ 3, i], Q[ 5], and Q[ω].
Remark 5.1 (Explicit 1:1 Formalization Scope). Table 2 maps each paper component to its
exact verification status. Analytic continuous steps—Schur’s lemma on Symn (Cd ), CPd−1 Cauchy–
Schwarz integration, Isserlis–Wick integration on S 2 , and the compactness / Lagrange-multiplier
reduction in Theorem 3.2—are proved completely in Sections 2–4 and cross-checked over exact
algebraic spinors in src/verify_ov99.py. All spinor-to-Bloch identities, 3×3 moment reductions,
vector-level E4 and E6 matching derivations, n = 4 quadrupole SOS and tetrahedron rigidity,
n = 5 parity and rational SOS certificates, n = 6 three-basis matching/rigidity derivations,
and exact Z[i]2 2-MUB / 3-MUB Gram matrix permanents are machine-checked directly from
first-principles definitions in Lean 4.36.0.

12


Table 2: Exact 1:1 verification scope separating analytic proofs, standalone Lean 4.36.0 theorems,
and exact zero-float Python verification.

6

Result

Analytic Proof (Sections 2–4)

Machine-Checked Artifacts

Thm 2.1(a)–(b):
Coherent-state integrals &
tight-frame ceiling
Thm 2.1(c):
Majorana–Bloch &
universal E4 SOS
Thm 3.1: Rank-≤ 2
(n = 3, 4, 5) & Qubit SIC
rigidity
Thm 3.2: Balanced n = 5
∥Q∥2F ≥ 16

Schur’s lemma on Sym (C );
strict Cauchy–Schwarz on
CPd−1
Isserlis–Wick on S 2 ; all-n
4-tuple inclusion-exclusion

Lean: ceiling equivalences (Thms 7–8);
Python: 3 spinor pools (n = 3, . . . , 6)

Thm 4.1: n = 6 3-basis /
3-MUB rigidity

E2 /E4 /E6 matching count;
2abc ≤ a2 + b2

n

d

Rank-1 formula; n = 4 SOS;
n = 5 rank-1 projection parity
Spectral Cauchy–Schwarz;
Lagrange 3-root + 2nd-order
reduction

Lean: spinor-Bloch (Thms 1–2), 3 × 3
moments (Thms 3–5), E4 SOS from
vectors at n = 4, 5
Lean: rank-1 permMat, n = 3 spinor
S, n = 4 SOS + tetrahedron
tr(R2 ) = 0, n = 5 SOS + parity
Lean: exact rational SOS for subcases
(2, 1, 2) & (3, 1, 1), spread ≥ 21 ,
balanced 13P − 4S identity; Python:
4 exact balanced frames
Lean: E2 /E4 /E6 from 3 axes,
radical-free bound, rigidity, kernel
permRyser (P = 240, S = 864) &
2-MUB permMat/permRyser
(P = 12, S = 32); Python: 3 families
+ all 9 Table 1 designs

Open Problems

Open Problem 6.1 (Unconstrained Global Minimum at n = 5 and Unconstrained Rank-2
+
Minimum at n = 6). Theorem 3.1(d) proves RFock (Y ) > 98
57 for every rank-2 Y ∈ H5 , and
7
Theorem 3.2 proves the sharp minimum 4 (uniquely attained on the regular triangular bipyramid)
on the balanced hyperplane s = 0. Does RFock (Y ) ≥ 74 hold for unconstrained rank-2 matrices
12
in H+
5 (allowing s ̸= 0)? Similarly, does Theorem 4.1’s bound RFock (Y ) ≥ 5 extend from three
+
orthonormal bases to arbitrary rank-2 matrices in H6 ?
Open Problem 6.2 (All-n Rank-2 Nullity Asymptotics and Spherical t-Design Extremality).
+
Does RFock (Y ) ≥ n−2
2 hold for every n ≥ 3 and every rank-2 Y ∈ Hn ? Along the Platonic designs
7 2 43 41
in Table 1, the normalized ratio RFock /n increases steadily ( 16 , 41 , 20
, 5 , 84 , 66 ). Determine the
1
asymptotic constant limn→∞ n inf rank(Y )=2 RFock (Y ) and determine whether spherical t-designs
are local minimizers of RFock for higher n.
Open Problem 6.3 (Higher-Dimensional Projective 2-Design Rigidity in Cd (d ≥ 3)). At
d = 2, n = 4, the qubit SIC-POVM uniquely minimizes RFock (Y ) over all rank-2 matrices in
3
H+
4 . For d = 3, n = 9, does the Weyl–Heisenberg SIC-POVM family in C (which achieves
19
RFock = 5 on the Hesse configuration) minimize RFock (Y ) over rank-3 matrices in H+
9 , and does
a higher-dimensional projective 2-design quadrupole SOS generalize Theorem 3.1(c) to CPd−1 ?

References
[1] Philippe Delsarte, Jean-Marie Goethals, and Johan Jacob Seidel. Spherical codes and designs.
Geometriae Dedicata, 6(3):363–388, 1977.
[2] Lluis Eriksson. Master Kostka classification of relative Hermite–Biehler obstructions,
non-asymptotic two-sided rational permanent sandwich, universal Y3 ⊕ In−3 extremizer
separation, and bosonic Fischer–Fock top-hook dominance. AIRR.SCIENCE Record
ARR-2026-6T113DM5AT86CB15, 2026.
13


[3] Roy J. Glauber. Coherent and incoherent states of the radiation field. Physical Review,
131(6):2766–2788, 1963.
[4] Peter Heyfron. Immanant dominance orderings for hook partitions. Linear and Multilinear
Algebra, 24(1):65–78, 1988.
[5] Gordon James and Adalbert Kerber. The Representation Theory of the Symmetric Group,
volume 16 of Encyclopedia of Mathematics and Its Applications. Addison-Wesley, Reading,
MA, 1981.
[6] Elliott H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and
Mechanics, 16(2):127–134, 1966.
[7] Ettore Majorana. Atomi orientati in campo magnetico variabile. Il Nuovo Cimento, 9(2):43–
50, 1932.
[8] Marvin Marcus and Morris Newman. Inequalities for the permanent function. Annals of
Mathematics, 75(1):47–62, 1962.
[9] Russell Merris. Multilinear Algebra. Gordon and Breach, Amsterdam, 1997.
[10] Yoshio Mimura. A construction of spherical 2-design. Graphs and Combinatorics, 6(4):369–
372, 1990.
[11] Thomas H. Pate. Immanant inequalities and partition node products. Linear Algebra and
its Applications, 169:185–207, 1992.
[12] Thomas H. Pate. Tensor inequalities, ξ-functions and inequalities involving immanants.
Linear Algebra and its Applications, 295(1–3):31–59, 1999.
[13] Askold M. Perelomov. Coherent states for arbitrary Lie group. Communications in Mathematical Physics, 26(3):222–236, 1972.
[14] Askold M. Perelomov. Generalized Coherent States and Their Applications. Springer-Verlag,
Berlin, 1986.
[15] J. M. Radcliffe. Some properties of coherent spin states. Journal of Physics A: General
Physics, 4(3):313–323, 1971.
[16] Joseph M. Renes, Robin Blume-Kohout, A. J. Scott, and Carlton M. Caves. Symmetric informationally complete quantum measurements. Journal of Mathematical Physics,
45(6):2171–2180, 2004.
[17] Shayne F. D. Waldron. An Introduction to Finite Tight Frames. Applied and Numerical
Harmonic Analysis. Birkhäuser, New York, 2018.
[18] William K. Wootters and Brian D. Fields. Optimal state-determination by mutually unbiased
measurements. Annals of Physics, 191(2):363–381, 1989.
[19] Gerhard Zauner. Quantum designs: Foundations of a noncommutative design theory.
International Journal of Quantum Information, 9(1):445–507, 2011.

14
