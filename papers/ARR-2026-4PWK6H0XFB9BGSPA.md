# Exact All-Dimension Non-Abelian Envelope Rigidity via Non-Commutative Sum-of-Squares, Self-Contained Odd-Rank SU(2k+1) Floors, and General Constant-Link SU(2) Positivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/](https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/ARR-2026-4PWK6H0XFB9BGSPA-v1.pdf](https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/ARR-2026-4PWK6H0XFB9BGSPA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4PWK6H0XFB9BGSPA` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Differential geometry, Functional analysis
- **Keywords:** lattice Yang-Mills, spectral-envelope defect, non-commutative sum-of-squares, four-cell linear envelope conjecture, all-dimension rigidity, QCD SU(3), odd-rank separation, constant-link SU(2), Clifford crystal, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264pwk6h0xfb9bgspa.v1](https://n2t.net/ark:/77985/a1arr20264pwk6h0xfb9bgspa.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Dimension Non-Abelian Envelope Rigidity via Non-Commutative Sum-of-Squares, Self-Contained Odd-Rank SU(2k+1) Floors, and General Constant-Link SU(2) Positivity. AIRR.SCIENCE, ARR-2026-4PWK6H0XFB9BGSPA (v1). https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/

```bibtex
@article{arr_2026_4pwk6h0xfb9bgspa,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Dimension Non-Abelian Envelope Rigidity via Non-Commutative Sum-of-Squares, Self-Contained Odd-Rank SU(2k+1) Floors, and General Constant-Link SU(2) Positivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4PWK6H0XFB9BGSPA (v1)},
  url     = {https://airr.science/papers/ARR-2026-4PWK6H0XFB9BGSPA/},
}
```

## Abstract

We resolve the two principal open conjectures and substantially tighten the physical 4D QCD SU(3) window left open by companion preprint ARR-2026-0QX7AHEHNQ9M3TDG for the sixth-moment spectral-envelope defect Delta_D(U) of discrete lattice gauge fields on periodic hypercubic tori Lambda = (Z/L)^D (D >= 3, L >= 7). (1) We discover an exact two-line non-commutative sum-of-squares (NC-SOS) identity in the group algebra R[Z_2^{*D}] for arbitrary self-adjoint unitary involutions T_0,..., T_{D-1} on any finite-dimensional Hilbert space, and construct an explicit covariant directional reflection bridge on the unit D-hypercube {0,1}^D x {1,...,N} for arbitrary non-commuting U(N) link variables. This immediately yields an exact all-dimension parabolic ceiling S_h_bar <= 8 - (4/(D-2))(1 + m)((D-1)m - 1) with an exact spatial plaquette-variance remainder, strictly improving the quartic ceiling of ARR-2026-0QX7AHEHNQ9M3TDG on the entire open interval m in (1/(D-1), 1), and proves the Four-Cell Linear Envelope Conjecture (Conjecture 1 of ARR-2026-0QX7AHEHNQ9M3TDG) unconditionally for every N >= 1: sum_{Q in d[0,1]^4} (S_h(Q) - (4/3) S_f(Q)) <= 64/3. (2) From the parabolic ceiling we prove the exact unconditional all-dimension non-abelian infimum Delta_D(U)/(|Lambda| C(D,3)) >= -4 - 4/(D-1)^3 for all D >= 3, N >= 1, L >= 7, closing 100% of the remaining four-dimensional gap [-16.89, -448/27] and eliminating the O(D^-4) residual in every dimension D >= 3, together with bilateral linear stability in |m - 1/(D-1)|, simultaneous control of the star penalty P_star, the NC-SOS residual, and spatial cell-plaquette variance, complete iff rigidity, and full inductive and matrix-level Lean 4.36.0 verification of the even-D odd-L Clifford crystals of ARR-2026-3WW6NMXAKE8H5RH4 Theorem 2(d). (3) Combining the parabolic ceiling with the odd-rank cap S_h_bar <= 4(1 + cos(pi/N)) (with zero external import of the three-cube gap M_SU(3) = 4/3, and with the N = 3 trace bound proved self-containedly in this archive), we prove the closed-form odd-rank floor Delta_D/(|Lambda| C(D,3)) >= -4 c_N - 4 m_*(D, c_N)^3, sharpening the 4D QCD SU(3) floor from -8494/729 ~ -11.6516 to (136 - 160 sqrt(7))/27 ~ -10.6415 > -1065/100 (closing 61.2% of [-8494/729, -10] and widening the 4D SU(3) separation against SU(4) for all L >= 7, and against SU(2) on even-L tori, to 3209/540 > +5.94, exact > +5.9511) and establishing strict monotonic convergence to the permanent large-D QCD SU(3) floor 3 - 3 sqrt(3) ~ -2.1962 > -2.20. (4) We resolve Conjecture 2 of ARR-2026-0QX7AHEHNQ9M3TDG for general (non-traceless) constant-link SU(2) gauge fields in every dimension D >= 4: via an exact non-traceless quaternion skew-hexagon identity, SO(3) upper-triangularization, parallel Yang-Mills staple current projection, a singularity-free Titu star bound, and a 32-term strictly positive shifted cubic discriminant, we prove Delta_D(U) >= 0 unconditionally for all D >= 4, with equality iff all link matrices pairwise commute. All 39 core theorems are machine-checked in Lean 4.36.0 (zero sorry, standard axioms [propext, Classical.choice, Quot.sound] only) and cross-verified by an independent zero-float Python suite (AST=(0,0,0), 5/5 pytest -W error). All theorems are strictly discrete finite-lattice results; no claim is made regarding continuum Yang-Mills existence or mass gap.

## Full Text

AIRR.SCIENCE · ARR-2026-4PWK6H0XFB9BGSPA Mathematical physics [v1] 13 Dec 2026

Exact All-Dimension Non-Abelian Envelope Rigidity
via
Non-Commutative Sum-of-Squares, Self-Contained
Odd-Rank SU(2k + 1)
Floors, and General Constant-Link SU(2) Positivity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · AIRR.SCIENCE
Code & Lean 4.36.0 Archive:
https://github.com/lluiseriksson/exact-all-d-nonabelian-envelope-sos-lean4

December 13, 2026

Abstract
We resolve the two principal open conjectures and substantially tighten the physical 4D
QCD SU(3) window left open by [14] for the sixth-moment spectral-envelope defect ∆D (U)
of discrete lattice gauge fields on periodic hypercubic tori Λ = (Z/L)D (D ≥ 3, L ≥ 7).
First, we discover an exact two-line non-commutative sum-of-squares (NC-SOS) identity
in the group algebra R[Z∗D
2 ] for arbitrary self-adjoint unitary involutions T0 , . . . , TD−1
on any finite-dimensional Hilbert space, and construct an explicit covariant directional
reflection bridge on the unit D-hypercube {0, 1}D × {1, . . . , N } for arbitrary non-commuting
U(N ) link variables. This immediately
yields an exact all-dimension parabolic ceiling

4
S̄h ≤ 8 − D−2
(1 + m) (D − 1)m − 1 with an exact spatial plaquette-variance remainder,
1
strictly improving the quartic ceiling of [14] on the entire open interval m ∈ ( D−1
, 1), and
proves the Four-Cell
Linear
Envelope
Conjecture
(Conjecture
1
of
[14])
unconditionally
for

P
4
64
every N ≥ 1:
S
(Q)
−
(Q)
≤
.
Second,
from
the
parabolic
ceiling
we
S
4
h
f
Q∈∂[0,1]
3
3
prove the exact unconditional all-dimension non-abelian infimum
∆D (U)
4
 ≥ −4 −
D
(D − 1)3
|Λ| 3

(∀ D ≥ 3, N ≥ 1, L ≥ 7),

closing 100% of the remaining four-dimensional gap [−16.89, −448/27] and eliminating the
O(D−4 ) residual of [14] in every dimension D ≥ 3, together with bilateral linear stability in
1
|m − D−1
|, simultaneous control of the star penalty Pstar , the NC-SOS residual, and spatial
cell-plaquette variance, complete iff rigidity, and full inductive and matrix-level Lean 4.36.0
verification of the even-D odd-L Clifford crystals of [13, Theorem 2(d)]. Third, combining the
parabolic ceiling with the odd-rank cap S̄h ≤ 4(1 + cos(π/N )) (with zero external import of
the three-cube gap MSU(3) = 4/3, and with the N = 3 trace bound proved self-containedly in

3
this archive), we prove the closed-form odd-rank floor ∆D /(|Λ| D
N − 4m∗ (D, cN ) ,
3 ) ≥ −4c√
8494
136−160 7
sharpening the 4D QCD SU(3) floor from − 729 ≈ −11.6516 to
≈ −10.6415 >
27
− 1065
(closing
61.2%
of
[−8494/729,
−10]
and
widening
the
4D
SU(3)
separation
against
100
SU(4) for all L ≥ 7, and against SU(2) on even-L tori, to 3209
+5.94)
and
establishing
>
540
√
a permanent large-D QCD SU(3) floor 3 − 3 3 ≈ −2.1962 > −2.20. Fourth, we resolve
Conjecture 2 of [14] for general (non-traceless) constant-link SU(2) gauge fields in every
dimension D ≥ 4: via an exact non-traceless quaternion skew-hexagon identity, SO(3)
upper-triangularization, parallel Yang-Mills staple current projection, a singularity-free Titu

1


star bound, and a 32-term strictly positive shifted cubic discriminant, we prove ∆D (U) ≥ 0
unconditionally for all D ≥ 4, with equality if and only if all link matrices pairwise commute.
All 39 core theorems are machine-checked in Lean 4.36.0 (zero sorry, standard axioms only)
and cross-verified by an independent zero-float Python suite (AST=(0,0,0)). All theorems
are strictly discrete finite-lattice results; no claim is made regarding continuum Yang-Mills
existence or mass gap.

Contents
1 Introduction and Main Results
1.1 Statements of the Four Main Theorems . . . . . . . . . . . . . . . . . . . . . . .

2
3

2 Lattice Setup and the Master Defect Identity

7

3 Universal D-Involution NC-SOS and Proof of Conjecture 1 (Theorem 1.1)
3.1 Proof of the Two-Line D-Involution NC-SOS Identity . . . . . . . . . . . . . . .
3.2 Covariant Directional Reflections on [0, 1]D and Cell-to-Torus Averaging . . . . .

8
8
9

4 Exact Unconditional All-D Floor, Stability, and Rigidity (Theorem 1.2)

10

5 Self-Contained Odd-Rank SU(2k + 1) Floors and 4D QCD SU(3) (Theorem 1.3) 11
6 General Constant-Link SU(2) Positivity in All D ≥ 4 (Theorem 1.4)
6.1 Exact Non-Traceless Quaternion Skew-Hexagon Identity and SO(3) Reduction .
6.2 Parallel Yang-Mills Current Projection and Singularity-Free Titu Star Bound . .
6.3 AM-GM Cubic Lower Bound, 32-Term Discriminant, and All-D ≥ 4 Positivity .

12
13
13
14

7 Formal Verification, Zero-Float Certificates, and Open Problems
7.1 Lean 4.36.0 Formalization and Zero-Float Python Suite . . . . . . . . . . . . . .
7.2 Explicit Formalization Boundary . . . . . . . . . . . . . . . . . . . . . . . . . . .
7.3 Remaining Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

16
16
16
17

1

Introduction and Main Results

The sixth-moment spectral-envelope defect ∆D (U) of a discrete lattice gauge field U on a periodic
hypercubic torus Λ = (Z/L)D (D ≥ 3, L ≥ 7) quantifies the variational
competition between the
D
mean plaquette m (which enters the cubic reference envelope 4 3 (1 − m3 )) and the four-equator
skew-hexagon frustration Rhex (U) on unit three-cubes, stabilized by the non-negative Yang-Mills
star penalty Pstar (U) ≥ 0 [10, 11, 12, 13, 14]. This discrete gauge-invariant functional connects
Wilson’s lattice action [1], Lüscher’s geometric lattice invariants [2], Balaban’s small-field stability
framework [3], twisted and center-vortex gauge backgrounds [4, 5, 6], and frustration geometry
on discrete cubic complexes [7, 8, 9].
In the preceding paper [14], four major advances were established over [13]: (i) a shifted
2
non-abelian Frobenius trading lemma yielding the quartic ceiling S̄h ≤ 8 − 2 (1+m)((D−1)m−1)
,
D−2
4
−4 ) and improved the universal
which pinned the universal all-D infimum to −4 − (D−1)
−
O(D
3
4D non-abelian floor from −17.20 to −16.89 (leaving a 0.2974 gap above the exact Turán crystal
value − 448
27 ≈ −16.5926); (ii) the odd-rank SU(2k + 1) equator cap S̄h ≤ 4(1 + cos(π/N )), which
combined with the imported three-cube constant MSU(3) = 4/3 [12] yielded the 4D QCD SU(3)
448
window [− 8494
729 , −10] ≈ [−11.6516, −10]; (iii) exact unconditional 4D Z2 optimality at − 27 and
4
classification of all 10 extremizers on ∂[0, 1] ; and (iv) exact Cauchy-Binet positivity ∆D (U) ≥ 0
for traceless constant-link SU(2) gauge fields in all D ≥ 3.
That paper isolated three primary open frontiers:
2


(a) Four-Cell Linear Envelope Conjecture (Conjecture 1 of [14]) and exact all-D closure: Does
P
4
64
Q∈∂[0,1]4 (Sh (Q) − 3 Sf (Q)) ≤ 3 hold for all U(N ), closing the remaining 0.2974 gap
[−16.89, −448/27] in 4D and eliminating the O(D−4 ) residual in all D ≥ 4?
(b) Sharpening 4D QCD SU(3) without external imports: Can the 4D QCD SU(3) window
[− 8494
729 , −10] be narrowed substantially by a self-contained all-D mechanism, without importing the external 3D constant MSU(3) = 4/3 of [12], and what is the permanent large-D
floor for odd-rank SU(2k + 1)?
(c) General (non-traceless) constant-link SU(2) positivity (Conjecture 2 of [14]): Does ∆D (U) ≥
0 survive when the tracelessness restriction Tr Uµ = 0 is dropped entirely, allowing arbitrary
unit quaternions qµ = wµ + vµ ∈ S 3 ?
The present work resolves frontier (a) completely and unconditionally in every dimension
D ≥ 3 and every unitary rank N ≥ 1, resolves frontier (c) completely and unconditionally
for general constant-link SU(2) in every dimension D ≥ 4 (with exact iff zero classification),
and closes 61.2% of frontier (b) completely self-containedly while establishing a sharp finite-D
sandwich and permanent large-D QCD SU(3) separation. Table 1 summarizes the progression
across [13], [14], and the present paper.
Table 1: Progression of unconditional discrete spectral-envelope theorems across [13], [14], and
the present paper (L ≥ 7, zero equator or small-field assumptions).
Regime

Paper #4 [13]

Paper #5 [14]

Present Paper

Upper Bound / Crystal

All U(N ), 4D
All U(N ), D ≥ 3 (per cube)
1
Stability around m = D−1
4-cell α = 43 (Conj. 1)
4D QCD SU(3)
4D SU(3) vs SU(4) (all L) / SU(2) (even L)
Large-D QCD SU(3) (per cube)
Const.-link SU(2), D ≥ 4

≥ −17.20 (56.8%)
≥ −4.30 (D ≥ 4)
None
Open
≥ − 12688
729 (imp.)
None
None
Open

≥ −16.89 (78.9%)
4
−4 )
≥ −4 − (D−1)
3 − O(D
None (right-endpoint only)
Z2 only (α ≤ 2)
≥ − 8494
729 ≈ −11.6516 (imp.)
> +4.94
4247
≥ − 1458
≈ −2.9129 (imp.)
Traceless (Tr Uµ = 0) only

≥ − 448
27 (exact, 100%)
4
≥ −4 − (D−1)
3 (exact)
3
1
Bilateral linear (D−1)
2 |m − D−1 |
64
Proved for
all
U(N
)
(≤
)
3
√
7
≥ 136−160
≈ −10.6415 (self-cont.)
27
> +5.94√( 3209
;
+5.9511
exact)
540
≥ 3 − 3 3 ≈ −2.1962 (self-cont.)
All general qµ ∈ S 3 , ∆D ≥ 0

− 448
27 ≈ −16.5926
4
−4 − (D−1)
3
1
Sharp m = D−1
, S̄h = 8
64
(Turán
crystal)
3
−10 (Z3 -center crystal)
+6.5926
Open
0 (iff commuting)

1.1

Statements of the Four Main Theorems

Let Λ = (Z/L)D (D ≥ 3, L ≥ 7) and let U = {Uµ (x) ∈ G} (G ⊆ U(N ), N ≥ 1) be a lattice gauge
field with mean plaquette m ∈ [−1, 1], mean three-cube skew-hexagon action S̄h ∈ [0, 8], and
non-negative Yang-Mills star penalty Pstar (U) ≥ 0 (reviewed in Section 2). The spectral-envelope
defect ∆D (U) satisfies the exact equation-of-motion decomposition [10, 13]
∆D (U)
=
|Λ|

D
3

!

4(1 − m3 ) − S̄h +


Pstar (U)
.
|Λ|

(1)

For any finite-dimensional complex matrix A ∈ Mn (C), we write tr(A) := Re Tr(A) and
ns(A) := tr(A∗ A) = ∥A∥2F ≥ 0.
Theorem 1.1 (Universal D-Involution NC-SOS, Covariant Hypercube Bridge, and Proof of
Conjecture 1). Let D ≥ 2 and let T0 , . . . , TD−1 ∈ Mn (C) be arbitrary self-adjoint unitary
involutions (Ti∗ = Ti and Ti2 = In ). Define the palindromic triple sums Xijk := Ti Tj Tk + Tk Tj Ti
for pairwise distinct i, j, k ∈ {0, . . . , D − 1}, and for any real parameter c0 ∈ R define the
non-negative NC-SOS functional
SD (T, c0 ) :=

D−1
X
i=0



nsc0 Ti −


X

Tj Ti Tj  +

j̸=i

1 X
ns(Xijk − Xjki ) ≥ 0.
4 i,j,k
distinct

3

(2)


(a) Exact two-line NC-SOS identity. For every D ≥ 2 and every c0 ∈ R,
SD (T, c0 ) = D c20 + (D − 1)2 n − (2c0 + D − 2)


X

tr (Ti Tj )2 +


i̸=j

with equality SD (T, c0 ) = 0 if and only if c0 Ti =
all pairwise distinct i, j, k.

X

tr (Ti Tj Tk )2


≥ 0,

i,j,k
distinct

(3)
T
T
T
for
all
i
and
X
=
X
for
ijk
jki
j̸=i j i j

P

(b) Covariant hypercube reflection bridge. For any U(N ) gauge configuration U on the unit
D-hypercube [0, 1]D (D ≥ 3, N ≥ 1), the directional covariant reflections Tµ ∈ M2D N (C)
D
eµ (v) ψ(v ⊕ eµ ) (Section 3) are self-adjoint unitary
acting on C{0,1} ⊗ CN by (Tµ ψ)(v) = U
involutions satisfying
X

tr (Ti Tj )2


= D(D − 1) 2D N m[0,1]D ,

(4)

2

S̄h ([0, 1]D )
= D(D − 1)(D − 2) 2 N 1 −
,
4

i̸=j

!

tr (Ti Tj Tk )

X
i,j,k
distinct

D

(5)

where m[0,1]D is the average plaquette trace on [0, 1]D and S̄h ([0, 1]D ) is the average skew
D
hexagon action over all 2D−3 D
3 three-cubes Q ∈ ∂3 [0, 1] .
(c) Exact parabolic ceiling and sharp linear family. Setting c0 = (D − 1)m[0,1]D in (3) yields
the exact identity on every unit D-cell C ∼
= [0, 1]D :
S̄h (C) +

4 S̄D (C)

= 8−

D
3


4
1 + mC (D − 1)mC − 1 ,
D−2

(6)

where S̄D (C) := SD (T (C) , (D − 1)mC )/(6 · 2D N ) ≥ 0. Averaging over all |Λ| unit D-cells
Cx = x + [0, 1]D on Λ = (Z/L)D gives the global torus identity
S̄h +

4 S̄D

+

D
3

1
with S̄D := |Λ|


4(D − 1)
4
Varx∈Λ (mCx ) = 8 −
(1 + m) (D − 1)m − 1 ,
D−2
D−2

x∈Λ S̄D (Cx ) ≥ 0.

P

(7)

4
In particular, S̄h ≤ 8 − D−2
(1 + m)((D − 1)m − 1)

2

holds for all m ∈ [−1, 1] and strictly dominates the quartic ceiling 8 − 2 (1+m)((D−1)m−1)
D−2


1
2D
of [14] on the entire open interval m ∈ ( D−1
, 1). Furthermore, for every α ∈ 0, 3(D−2)
D
(equivalently β := D−2
2 α ∈ 0, 3 in the involution-algebra bound Envelope6.involution_
linear_family_sharp),


X


Sh (Q) − αSf (Q)


Q∈∂3 [0,1]D

≤ 2

D−3

D
3

!

D−2
8 − 6α
.
D−1


(8)

2D
(d) Unconditional resolution of Conjecture 1 of [14]. At D = 4 and α = 3(D−2)
= 43 , every
N ≥ 1 and every U(N ) gauge field on ∂[0, 1]4 satisfies

X


4
64
Sh (Q) − Sf (Q) ≤
,
3
3
4


(9)

Q∈∂[0,1]

with equality attained at the 4D Z2 Turán crystal (Sf = 4, Sh = 8 on all 8 boundary
three-cubes).
4


Theorem 1.2 (Exact Unconditional All-D Non-Abelian Infimum, Bilateral Linear Stability,
and Rigidity). Let D ≥ 3, N ≥ 1, L ≥ 7, and let U be any U(N ) lattice gauge field on
)
4
4
Λ = (Z/L)D . Write ED (U) := ∆D (U
+ 4 + (D−1)
3 for the per-cube excess above −4 − (D−1)3 ,
|Λ|(D
)
3

¯ := Pstar (U)/(|Λ| D ) ≥ 0, and SeD := S̄D + D(D−1)2 Varx∈Λ (mCx ) ≥ 0.
Pstar
3
6
(a) Exact unconditional global floor (zero residual in all D ≥ 3).
4
∆D (U)
.
≥ −4 −
D
(D − 1)3
|Λ| 3

(10)

In D = 4, this proves ∆4 (U)/|Λ| ≥ − 448
27 unconditionally for all U(N ) (N ≥ 1), closing
100% of the remaining gap [−16.89, −448/27] of [14]. In D = 3, it reproves the exact 3D
non-abelian floor ∆3 (U)/|Λ| ≥ − 92 of [12, 13] directly from the NC-SOS identity.
(b) Quantitative bilateral linear stability and complete rigidity. For every m ∈ [−1, 1],
¯ +
ED (U) ≥ Pstar

1
3
m−
.
(D − 1)2
D−1

(11)

1
More sharply, on the right branch m ∈ [ D−1
, 1],

e
4D(D2 − 3D + 3)
1
¯ + 4 SD
ED (U) ≥ Pstar
+
m−
,

D
2
(D − 2)(D − 1)
D−1
3


(12)

1
and on the left branch m ∈ [−1, D−1
],

¯ + (8 − S̄h ) +
ED (U) ≥ Pstar

3
(D − 1)2


1
−m .
D−1


(13)

1
Consequently, ED (U) = 0 holds if and only if m = D−1
, S̄h = 8, Pstar (U) = 0,
1
Varx∈Λ (mCx ) = 0, and S̄D = 0 (so every unit D-cell satisfies mCx = D−1
and the exact
operator equations of Theorem 1.1(a) at c0 = 1).

(c) Exact sharpness across all D ≥ 3. The floor (10) is attained for every D ≥ 3 on even-L tori
by the balanced-polygon crystals of [13, Theorem 2(c)]. Moreover, for every even dimension
D = 2k ≥ 4 and every side length L ≥ 7 (including odd L), the translation-invariant twoclique Clifford crystals Kk ⊔ Kk introduced in [13, Theorem 2(d)] (constructed inductively
and verified at the matrix level in Lean 4.36.0 in U(22⌊k/2⌋ ), and realizable in SU(22⌊k/2⌋ ))
1
4
satisfy m = 2k−1
, S̄h = 8, Pstar = 0, and attain ∆2k /(|Λ| 2k
3 ) = −4 − (2k−1)3 identically.
Theorem 1.3 (Self-Contained All-D Odd-Rank SU(2k + 1) Floors and Sharpened 4D QCD
SU(3) Floor). Let D ≥ 3, L ≥ 7, and let N = 2k + 1 ≥ 3 be odd, with cN := cos(π/N ) ∈ [ 12 , 1).
Define the exact parabolic-intersection abscissa
m∗ (D, c) :=

−(D − 2) +

q

(D − 2)2 + 4(D − 1) (D − 2)(1 − c) + 1
2(D − 1)


∈ (0, 1).

(14)

(a) Self-contained all-D odd-rank floor (zero external 3D import). Every SU(N ) gauge field U
on (Z/L)D obeys S̄h ≤ 4(1 + cN ) together with the parabolic ceiling (7), and hence satisfies
∆D (U)
≥ −4cN − 4 m∗ (D, cN )3 .
D
|Λ| 3

5

(15)


(b) Sharpened 4D QCD SU(3) floor and widened separation. For D = 4 and N = 3 (c3 = 12 ,
m∗ (4, 12 ) =

√

7−1
4
3 ), every SU(3) gauge field on (Z/L) satisfies

√
136 − 160 7
1065
∆4 (U)
≥
≈ −10.64149 > −
= −10.65.
|Λ|
27
100

(16)

This closes 61.2% of the 4D QCD SU(3) window [− 8494
729 , −10] of [14] without importing
MSU(3) = 4/3, and widens the proved 4D separation between SU(3) and SU(4) (where − 448
27
is attained for every L ≥ 7, even or odd, by Theorem 1.2(c)) to
inf

U ∈SU(3)

∆4 (U)
3209
∆4 (U)
− inf
≥
> +5.94
|Λ|
540
U ∈SU(4) |Λ|

(exact > +5.9511),

(17)

with the identical bound inf SU(3) − inf SU(2) ≥ 3209
540 holding on every even-L torus (2 | L,
L ≥ 8, where the 4D Z2 ⊂ SU(2) Turán crystal attains − 448
27 ).
√

(c) Sharp finite-D sandwich and permanent large-D QCD SU(3) gap. With m∞ (c) :=
every D ≥ 3 and c ∈ [0, 1] satisfy
m∞ (c) ≤ m∗ (D, c) ≤ m∞ (c) +

5−4c−1
,
2

1 − m∞ (c)2
,
D−2

(18)

with m∗ (D + 1, c) √< m∗ (D, c) strictly decreasing in D. In particular, for QCD SU(3)
(c3 = 12 , m∞ ( 12 ) = 3−1
2 ), the per-cube floor converges strictly monotonically as D → ∞ to
the permanent finite limit
√

(19)
lim −4c3 − 4 m∗ (D, c3 )3 = 3 − 3 3 ≈ −2.19615 > −2.20,
D→∞

maintaining a strict +1.80-per-cube separation above the universal U(N ) large-D limit −4
(the limit of the exact finite-D floor −4 − 4/(D − 1)3 , attained in every D ≥ 4 on even-L
tori and in every even D on all L ≥ 7).
Theorem 1.4 (Unconditional Positivity and Zero Classification for General Constant-Link
SU(2) in All D ≥ 4). Let D ≥ 4, L ≥ 7, and let U be an arbitrary constant-link SU(2) gauge
field on (Z/L)D : Uµ (x) = wµ I2 − i(vµ · σ) with arbitrary unit quaternions qµ = (wµ , vµ ) ∈ S 3
(wµ2 + ∥vµ ∥2 = 1, µ = 0, . . . , D − 1; zero tracelessness assumption). Write rµ := ∥vµ ∥2 ∈ [0, 1],
PD−1
P
P
R := µ=0
rµ ∈ [0, D], E := 0≤µ<ν<D ∥vµ × vν ∥2 ≥ 0, and dµ := ν̸=µ ∥vµ × vν ∥2 (so
P
µ dµ = 2E).
(a) Exact non-traceless quaternion skew-hexagon identity and factor-2 bound. For any three
unit quaternions q0 , q1 , q2 ∈ S 3 , the plaquette trace is pµν = 1 − 2∥vµ × vν ∥2 and the
three-cube skew-hexagon action satisfies the exact identity


2 

Sh (q0 , q1 , q2 ) = 8 w02 ∥v1 × v2 ∥2 + w12 ∥v0 × v2 ∥2 + w22 ∥v0 × v1 ∥2 + det[v0 , v1 , v2 ]

, (20)

yielding the exact factor-2 deficit bound
2Sf (q0 , q1 , q2 ) − Sh (q0 , q1 , q2 ) ≥ 16 det[v0 , v1 , v2 ]

2

≥ 0.

(21)

(b) Exact parallel Yang-Mills current projection and singularity-free Titu star bound. For each
P
link µ, the staple sum Ξµ = ν̸=µ (Pfwd (qµ , qν ) + Pbwd (qµ , qν )) satisfies
Im(Ξµ ) =

X


−4wµ (vµ × vν ) × vν − 4(vµ · vν )(vµ × vν ) ,


ν̸=µ

6

(22)


whose projection onto vµ is identically vµ · Im(Ξµ ) = 4wµ dµ . Consequently, 8wµ2 d2µ ≤
rµ · 21 ∥ Im(Ξµ )∥2 for every µ, and whenever R > 0 (with d¯ := 2E/D),
D−1
X
Pstar (U)
¯ 2 + 1 ∥ Im(Ξµ )∥2
=
8(dµ − d)
|Λ|
2
µ=0


D
≥ 8Dd¯2
−1 .
R


(23)

(c) Global positivity and exact zero classification in all D ≥ 4. For every D ≥ 4 and every
constant-link SU(2) gauge field U on (Z/L)D ,
∆D (U) ≥ 0,

(24)

with equality ∆D (U) = 0 if and only if E = 0, that is, if and only if all link matrices
U0 , . . . , UD−1 pairwise commute (flat abelian constant-link field).
Remark 1.5 (Scope and Relation to Continuum Yang-Mills). All results in this paper are
strictly discrete, finite-lattice algebraic and geometric theorems on (Z/L)D (L ≥ 7). They make
no claim regarding the continuum limit, reflection positivity, renormalization-group convergence,
or the continuum Yang-Mills mass gap.

2

Lattice Setup and the Master Defect Identity

We follow the exact conventions of [10, 13, 14]. On the periodic hypercubic torus Λ = (Z/L)D
(D ≥ 3, L ≥ 7), a lattice gauge field U assigns a unitary matrix Uµ (x) ∈ G ⊆ U(N ) (N ≥ 1) to
each directed edge (x, x + µ̂), with reversed-edge convention U−µ (x + µ̂) := Uµ (x)∗ = Uµ (x)−1 .
For distinct directions µ, ν ∈ {0, . . . , D − 1}, the oriented plaquette at x ∈ Λ is
Pµν (x) := Uµ (x) Uν (x + µ̂) Uµ (x + ν̂)∗ Uν (x)∗ ,
with normalized real trace pµν (x) := N1 Re Tr Pµν (x) ∈ [−1, 1] and global mean plaquette
P P
m := 1D
x
µ<ν pµν (x) ∈ [−1, 1].
|Λ|( 2 )
On each unit three-cube Q = x + [0, 1]3{i,j,k} (0 ≤ i < j < k < D), there are six plaquettes
p ∈ ∂Q and four unoriented 6-link skew-hexagon equators W1 (Q), . . . , W4 (Q) (each traversing the
six edges of Q not incident to a chosen pair of antipodal vertices of Q, equivalently the periodicdirection words (i, j, k, i, j, k) and their cyclic/sign variants around the four body diagonals;
see [13, 14]). The face and skew-hexagon actions of Q are
4 
X

1
Sf (Q) :=
1−
Re Tr Pp ∈ [0, 12],
N
p∈∂Q
X

1
Sh (Q) :=
1−
Re Tr Wγ (Q) ∈ [0, 8].
N
γ=1


(25)

P
Summing over all |Λ| D
unit
three-cubes
yields
R
(U)
:=
S
(Q)
and
the
per-cube
average
hex
Q h
3
P
1
S̄h := Rhex (U)/(|Λ| D
)
∈
[0,
8],
while
S̄
:=
S
(Q)
=
6(1 − m).
f
3
|Λ|(D
) Q f

P3
For each directed link l = (x, µ), let Ξl := ν̸=µ Pµ,ν (x, +1) + Pµ,ν (x, −1) be the sum of the
2(D−1) adjacent plaquettes starting along l (traversing +µ̂ then ±ν̂), where Pµ,ν (x, +1) = Pµν (x)
and Pµ,ν (x, −1) = Uµ (x) Uν (x + µ̂ − ν̂)∗ Uµ (x − ν̂)∗ Uν (x − ν̂). The non-negative Yang-Mills star
penalty is
1 X
2
Pstar (U) :=
Ξl − 2(D − 1)m IN F ≥ 0,
(26)
2N l
which vanishes if and only if every link obeys the constant-trace lattice Yang-Mills equation
Ξl = 2(D − 1)m IN . As proved in [10, Theorem 1] and recalled in [13, 14], the sixth-moment
spectral-envelope defect ∆D (U)
:= ED (m) − (Rrect (U) + Rchair (U) + Rhex (U)) with ED (m) :=
D
2
2
2D(D − 1) |Λ|(1 − m ) + 4 3 |Λ|(1 − m3 ) obeys the exact master decomposition (1) on every
periodic torus (Z/L)D with L ≥ 7.
7


3

Universal D-Involution NC-SOS and Proof of Conjecture 1
(Theorem 1.1)

The central algebraic breakthrough of this paper is that the quartic trading ceiling of [14] was a
shadow of an exact quadratic non-commutative sum-of-squares identity in the group algebra
D
R[Z∗D
2 ] of D involutions, which transfers directly to arbitrary U(N ) gauge fields on [0, 1] via
covariant directional reflections.

3.1

Proof of the Two-Line D-Involution NC-SOS Identity

Proof of Theorem 1.1(a). Let T0 , . . . , TD−1 ∈ Mn (C) satisfy Ti∗ = Ti and Ti2 = In . Then each
P
Tj Ti Tj is self-adjoint unitary, so Yi := c0 Ti − j̸=i Tj Ti Tj is self-adjoint, and each palindromic
∗ = T T T + T T T = X ).
triple sum Xijk := Ti Tj Tk + Tk Tj Ti is self-adjoint (Xijk
i j k
k j i
ijk
P
Step 1: Expansion of the corner squares i ns(Yi ). For each fixed i, expanding Yi∗ Yi = Yi2
and using tr(Ti2 ) = n, tr((Tj Ti Tj )2 ) = tr(Tj Ti2 Tj ) = n, and tr(Ti (Tj Ti Tj )) = tr((Ti Tj )2 ) gives
ns(Yi ) = c20 tr(Ti2 ) − 2c0

X

tr (Ti Tj )2 +


X

j̸=i

=

tr (Tj Ti Tj )2 +


j̸=i

c20 + (D − 1) n − 2c0


X

tr(Tj Ti Tj Tk Ti Tk )

j,k̸=i
j̸=k

tr (Ti Tj )2 +


j̸=i

X

X

tr(Tj Ti Tj Tk Ti Tk ).

(27)

j,k̸=i
j̸=k

Summing (27) over i = 0, . . . , D − 1 produces
D−1
X

ns(Yi ) = D c20 + D − 1 n − 2c0


i=0

X

tr (Ti Tj )2 +


i̸=j

Step 2: Expansion of the palindromic triple squares 14
distinct triple (i, j, k), using Ta2 = In and cyclicity of tr,

tr(Tj Ti Tj Tk Ti Tk ).

X

(28)

i,j,k
distinct

P

ns(Xijk − Xjki ). For any pairwise

2
tr(Xijk
) = tr (Ti Tj Tk )2 + Ti Tj Tk2 Tj Ti + Tk Tj Ti2 Tj Tk + (Tk Tj Ti )2


= 2n + 2 tr (Ti Tj Tk )2 ,


2 ) = 2n +
since tr((Tk Tj Ti )2 ) = tr(((Ti Tj Tk )2 )∗ ) = tr((Ti Tj Tk )2 ).
Similarly, tr(Xjki
2 tr((Tj Tk Ti )2 ) = 2n + 2 tr((Ti Tj Tk )2 ). For the cross term, expanding Xijk Xjki into
four products and cancelling adjacent squares (Tk2 = Ti2 = In ) gives

tr(Xijk Xjki ) = tr(Ti Tj Tk Tj Tk Ti ) + tr(Ti Tj Tk Ti Tk Tj ) + tr(Tk Tj Ti Tj Tk Ti ) + tr(Tk Tj Ti Ti Tk Tj )
= 2 tr (Tj Tk )2 + tr(Ti Tj Tk Ti Tk Tj ) + tr(Tk Tj Ti Tj Tk Ti ),


using tr(Ti Tj Tk Tj Tk Ti ) = tr((Tj Tk )2 ) and tr(Tk Tj Ti2 Tk Tj ) = tr((Tk Tj )2 ) = tr((Tj Tk )2 ) by
2 ) +
cyclicity and adjoint invariance of tr. Substituting into 14 ns(Xijk − Xjki ) = 14 tr(Xijk

2 ) − 2 tr(X X ) yields the exact local identity
tr(Xjki
ijk jki

 1
1
1
ns(Xijk − Xjki ) = n − tr (Tj Tk )2 + tr (Ti Tj Tk )2 − tr(Ti Tj Tk Ti Tk Tj ) − tr(Tk Tj Ti Tj Tk Ti ).
4
2
2
(29)
Summing (29) over all D(D −1)(D −2) pairwise distinct ordered triples (i, j, k), each ordered pair
P
(j, k) appears in D − 2 triples (giving −(D − 2) j̸=k tr((Tj Tk )2 )). Moreover, by trace cyclicity
alone, each cross-hexagon term in (29) already equals tr(Tj Ti Tj Tk Ti Tk ) term-by-term (specifically
tr(Ti Tj Tk Ti Tk Tj ) = tr(Tj Ti Tj Tk Ti Tk ) upon shifting Tj to the front, and tr(Tk Tj Ti Tj Tk Ti ) =
P
tr(Tj Ti Tj Tk Ti Tk ) upon shifting Tk to the back), so their sum equals − i̸=j̸=k tr(Tj Ti Tj Tk Ti Tk )
and cancels identically against the last sum in (28). Meanwhile D(c20 + D − 1)n + D(D − 1)(D −
2)n = D(c20 + (D − 1)2 )n, and −2c0 − (D − 2) = −(2c0 + D − 2). Adding (28) and the sum
of (29) therefore yields (3) verbatim. Since ns(A) = 0 ⇐⇒ A = 0, the equality characterization
follows immediately.

8


3.2

Covariant Directional Reflections on [0, 1]D and Cell-to-Torus Averaging

Given an arbitrary U(N ) gauge configuration U on the unit D-hypercube [0, 1]D (where edge
(v, v ⊕ eµ ) with vµ = 0 carries Uµ (v) ∈ U(N )), define for every v ∈ {0, 1}D and µ ∈ {0, . . . , D − 1}
the oriented link matrix
(
Uµ (v),
if vµ = 0,
e
Uµ (v) :=
∗
Uµ (v ⊕ eµ ) , if vµ = 1,
eµ (v ⊕ eµ ) = U
eµ (v)∗ and U
eµ (v) U
eµ (v ⊕ eµ ) = IN . Define the 2D N × 2D N covariant
so that U
D
directional reflection matrix Tµ on C{0,1} ⊗ CN by its block entries
eµ (v)
Tµ (v,a), (w,b) := δw, v⊕eµ U
a,b


v, w ∈ {0, 1}D , a, b ∈ {1, . . . , N } .


(30)

eµ (v ⊕
Proof of Theorem 1.1(b)–(d). Part (b): Because w = v ⊕ eµ ⇐⇒ v = w ⊕ eµ and U
∗
∗
∗
e
e
eµ ) = Uµ (v) , each Tµ is self-adjoint: (Tµ )(v,a),(w,b) = (Tµ )(w,b),(v,a) = δv,w⊕eµ (Uµ (w) )a,b =
2
eµ (v))a,b = (Tµ )
e
e
δw,v⊕eµ (U
(v,a),(w,b) . Similarly, (Tµ )(v,a),(w,b) = δw,v (Uµ (v)Uµ (v ⊕ eµ ))a,b = δw,v δa,b ,
2
so Tµ = I2D N .
For any word (µ1 , . . . , µℓ ), (Tµ1 · · · Tµℓ ) transports a state from v ⊕ eµ1 ⊕ · · · ⊕ eµℓ to v along
eµ (v) U
eµ (v ⊕ eµ ) · · · . Whenever each index appears an even number of
the directed path U
1
2
1
times, the endpoint equals v, so the trace sums the real traces of the closed holonomies at all 2D
vertices v ∈ {0, 1}D :
2
• For i ̸= j, (T
i Tj ) traverses the 4-link plaquette in the (i, j) plane based at v. Each of

D
the 2D−2 2 unoriented 2-faces of [0, 1]D is counted 8 times (4 corners × 2 orientations
(i, j), (j, i)), giving (4).

• For pairwise distinct (i, j, k), (Ti Tj Tk )2 traverses a 6-link skew-hexagon equator on the
unique unit three-cube Q ∈ ∂3 [0, 1]D spanned by {i, j, k} containing v. Each of the 2D−3 D
3
three-cubes Q ⊂ [0, 1]D contains 8 vertices and 6 ordered permutations of its 3 axes (48
closed walks), covering each of its 4 unoriented skew-hexagon equators exactly 12 times (6
P
P
vertices × 2 orientations). Hence i̸=j̸=k tr((Ti Tj Tk )2 ) = 12N Q∈∂3 [0,1]D (4 − Sh (Q)), which
rearranges to (5).
The involution property and ordered-walk trace evaluations on finite matrices over C are
formalized in Envelope6.covReflection_isInv, Envelope6.covReflection_pair_sq_trace, and
Envelope6.covReflection_triple_sq_trace (while the 8-fold plaquette and 12-fold equator multiplicity identifications above relate those vertex-summed walk traces to unoriented 2-faces and
3-cubes).
Part (c): Substituting (4)–(5)
and n = 2D N into (3) at c0 = (D − 1)mC and dividing by
D D
D
D(D − 1)(D − 2)2 N = 6 3 2 N gives
S̄D (C)
D
3

=

(D − 1)2 (m2C + 1) (2(D − 1)mC + D − 2)mC
S̄h (C)
−
+1−
,
(D − 1)(D − 2)
D−2
4

and multiplying by 4 simplifies algebraically to (6). On the periodic torus Λ = (Z/L)D ,
every plaquette lies in exactly 2D−2 unit D-cells Cx = x + [0, 1]D and every unit three-cube
1 P
1 P
lies in exactly 2D−3 unit D-cells; hence |Λ|
x mCx = m and |Λ|
x S̄h (Cx ) = S̄h . Because
1 P
2
2
x mCx = m + Varx∈Λ (mCx ), averaging (6) over x ∈ Λ yields (7) identically.
|Λ|
1
Writing u := (1+m)((D−1)m−1)
, on m ∈ ( D−1
, 1) we have 0 < u < 2 (since 2(D − 2) − (1 +
D−2
m)((D − 1)m − 1) = (1 − m)((D − 1)m + 2D − 3) > 0), so 4u > 2u2 , whence 8 − 4u < 8 − 2u2
1
strictly everywhere on ( D−1
, 1).
For the linear family (8), on [0, 1]D each
plaquette belongs to D − 2 unit three-cubes in

P
∂3 [0, 1]D , so Q∈∂3 [0,1]D Sf (Q) = 6 · 2D−3 D
(1
− mC ). In the involution algebra, setting c0 = 1
3

9


2

D
D
2
2
in (3) gives D
i<j tr((Ti Tj ) ) −
i<j<k tr((Ti Tj Tk ) ) ≤
3
3 + 6 n, while ns(Xijk ) ≥ 0 gives

P
3β
− i<j<k tr((Ti Tj Tk )2 ) ≤ D
3 n. Taking the convex combination with weight θ = D ∈ [0, 1] for
any β ∈ [0, D
3 ] proves (Envelope6.involution_linear_family_sharp)

P


P

!

β

X
i<j

tr (Ti Tj )

2

−

X

tr (Ti Tj Tk )

2

i<j<k

≤


!

D
D
+ β n.
3
2

(31)

D
2D
Substituting (4)–(5) into (31) with β = D−2
2 α ∈ [0, 3 ] (equivalently α ∈ [0, 3(D−2) ]) yields (8)
directly (Envelope6.d_cell_linear_family_all_alpha).
Part (d): Specializing (8) (or completing the square in (6), where at the tangent slope
4D
1
2D
4
2
α = 3(D−2)
we have S̄h (C) − 6α(1 − mC ) ≤ 8 − D−1
− 4(D−1)
D−2 (mC − D−1 ) ) to D = 4 and α = 3
64
gives 24−3 43 (8 − 16
3 ) = 3 , establishing (9) unconditionally for all N ≥ 1 (Envelope6.d_cell_
linear_envelope_bound, Envelope6.four_cell_conjecture_one).


4

Exact Unconditional All-D Floor, Stability, and Rigidity (Theorem 1.2)

With the exact parabolic ceiling (7) in hand, the universal all-dimension infimum, bilateral linear
stability, and complete rigidity collapse to two elementary polynomial factorizations.
4
1
Proof of Theorem 1.2. Write m0 := D−1
, so 4(1 − m30 ) − 8 = −4 − (D−1)
3 . By the master
decomposition (1), the per-cube excess is

ED (U) =

¯ + 4 + 4m3 = Pstar
¯ + (8 − S̄h ) + 4(m3 − m3 ).
4(1 − m3 ) − S̄h + Pstar
0
0


(32)

Left branch (m ∈ [−1, m0 ]): Since S̄h ≤ 8, we have 8 − S̄h ≥ 0. The exact cubic factorization

3
(m0 − m) = (m0 − m) 4m2 + 4mm0 + m20 = (m0 − m)(2m + m0 )2 ≥ 0
2
(D − 1)
(33)
immediately yields (13) (formalized in Envelope6.quantitative_stability_left).

4(m30 − m3 ) −

SD
4
Right branch (m ∈ [m0 , 1]): By (7), 8 − S̄h = 4 D
+ D−2
(1 + m)((D − 1)m − 1). Setting
(3)
u := m − m0 ∈ [0, 1 − m0 ], a direct algebraic verification gives the exact factorization

e


4
4D(D2 − 3D + 3)
(1 + m) (D − 1)m − 1 − 4(m3 − m30 ) −
u
D−2
(D − 2)(D − 1)2


D−3
≥ 0,
= 4u(1 − m) u +
(D − 1)(D − 2)

(34)

since u ≥ 0, 1 − m ≥ 0, and D ≥ 3 (formalized in Envelope6.quantitative_stability_right).
Combining (34) with (32) proves (12).
Global bilateral stability, exact floor, and rigidity: For every D ≥ 3,
4D(D2 − 3D + 3)
3
4(D − 3)3 + 24(D − 3)2 + 45(D − 3) + 33
−
=
> 0,
2
2
(D − 2)(D − 1)
(D − 1)
(D − 2)(D − 1)2
so (12) and (13) merge into the global bilateral linear stability bound (11) (Envelope6.
quantitative_stability_global). Dropping the non-negative terms gives the exact unconditional all-D floor (10) (Envelope6.exact_unconditional_floor_all_D), and specializing to
D = 4 gives ∆4 (U)/|Λ| ≥ − 448
27 (Envelope6.exact_4d_unconditional_floor).

10


¯ = 0 and m = 1 , hence S̄h = 8 from (32), and hence
If ED (U) = 0, then (11) forces Pstar
D−1
2

SeD = S̄D + D(D−1)
Varx (mCx ) = 0 from (7), forcing both Varx (mCx ) = 0 and S̄D = 0. The
6
converse is immediate (Envelope6.exact_rigidity_iff).
Part (c) (Odd-L Clifford crystal verification): As introduced in [13, Theorem 2(d)], for any
even dimension D = 2k ≥ 4 let Γ0 , . . . , Γk−1 ∈ U(2⌊k/2⌋ ) be pairwise anticommuting self-adjoint
unitary involutions, constructed inductively in Lean 4.36.0 (Envelope6.exists_anticommuting_
inv_step, Envelope6.exists_anticommuting_inv_family) via the Kronecker doubling step Aj 7→
Aj ⊗ σx , plus I ⊗ σy and I ⊗ σz . Setting constant link matrices Uµ (x) = Γµ ⊗ I (0 ≤ µ < k)
and Uk+µ (x) = I ⊗ Γµ (0 ≤ µ < k) on (Z/L)2k for any L ≥ 7 (even or odd) yields k(k − 1)
anticommuting intra-clique planes (Pµν = −I), k 2 commuting cross-clique planes (Pµν = +I),
2 −k(k−1)
1
mean plaquette m = k k(2k−1)
= 2k−1
, and uniform staple sum Ξµ = 2(k − (k − 1))I = 2I =
2(2k − 1)mI (Pstar = 0). On every unit three-cube in the two-clique Turán graph Kk ⊔ Kk , an
odd number of opposite face pairs are frustrated (one frustrated pair for cross-clique triples, three
frustrated pairs for intra-clique triples when k ≥ 3), so all four skew-hexagon equators equal −I
and Sh = 8 on every triple. All four matrix-level identities (unitary involution, plaquettes ±I,
all four equators equal to −I on every triple, and staple sum Ξµ = 2I) are formalized directly
on the tensor-product matrices in Envelope6.two_clique_clifford_crystal_verified, together
4
with the scalar evaluation −4 − (2k−1)
3 in Envelope6.even_D_turan_clifford_crystal.

5

Self-Contained Odd-Rank SU(2k + 1) Floors and 4D QCD SU(3)
(Theorem 1.3)

In [14], the 4D QCD SU(3) floor − 8494
729 ≈ −11.6516 relied on importing the exact 3D three-cube
gap MSU(3) = 43 from [12] and applying the dimension-independent bound S̄h ≤ min(6, 4+ 43 ·6(1−
m)). The parabolic ceiling (7) supersedes that approach completely: it is dimension-sensitive,
sharper in every D ≥ 4, and requires zero external 3D constants.
Proof of Theorem 1.3. Part (a): For any odd N = 2k + 1 ≥ 3 and any W ∈ SU(N ), the
P
1
eigenvalues eiθ1 , . . . , eiθN satisfy N
j=1 θj ∈ 2πZ, which forces N Re Tr W ≥ − cos(π/N ) = −cN
(for N = 3, proved self-containedly in Envelope6.su3_trace_lower_bound; for general odd N ,
see [14, Theorem 2(a)]). Hence every skew-hexagon equator satisfies 1 − N1 Re Tr Wγ ≤ 1 + cN ,
giving the odd-rank cap S̄h ≤ 4(1 + cN ).
Combine this cap with the universal parabolic ceiling (7):


S̄h ≤ min 4(1 + cN ), 8 −


4
(1 + m) (D − 1)m − 1 .
D−2


The two curves intersect on m ∈ (0, 1) at the unique positive root m∗ := m∗ (D, cN ) of the
quadratic equation
(D − 1)m2∗ + (D − 2)m∗ − (D − 2)(1 − cN ) + 1


= 0,

(35)

1
given explicitly by (14). Observe that m∗ ∈ ( D−1
, 1) for all D ≥ 3 and cN ∈ [0, 1), because the
1
quadratic evaluates to −(D − 2)(1 − cN ) < 0 at m = D−1
and to (D − 2)(1 + cN ) > 0 at m = 1.
3
¯ with Pstar
¯ ≥ 0:
Now consider the per-cube defect F (m) := 4(1 − m ) − S̄h + Pstar

• On m ∈ [−1, m∗ ]: since S̄h ≤ 4(1 + cN ) and m3 ≤ m3∗ ,
F (m) ≥ 4(1 − m3 ) − 4(1 + cN ) = −4cN − 4m3 ≥ −4cN − 4m3∗ .

11


• On m ∈ [m∗ , 1]: using (7) and (35), write u := m − m∗ ≥ 0 and compute the exact difference


4(1 − m3 ) − 8 +
=


4
(1 + m) (D − 1)m − 1 − −4cN − 4m3∗
D−2

i
4u h
(D − 1)(m + m∗ ) + (D − 2) − (D − 2)(m2 + mm∗ + m2∗ ) .
D−2

(36)

Denote the bracket by B(m) := (D − 1)(m + m∗ ) + (D − 2) − (D − 2)(m2 + mm∗ + m2∗ ).
Because B(m) is concave in m (B ′′ (m) = −2(D − 2) < 0), it suffices to check both endpoints
of [m∗ , 1]:
– At m = 1: B(1) = (D − 1)(1 + m∗ ) + (D − 2) − (D − 2)(1 + m∗ + m2∗ ) = (1 + m∗ ) + (D −
2)(1 − m2∗ ) > 0.
– At m = m∗ : B(m∗ ) = q(m∗ ), where q(x) := 2(D − 1)x + (D − 2) − 3(D − 2)x2 is
concave in x with q(0) = D − 2 > 0 and q(1) = 2(D − 1) − 2(D − 2) = 2 > 0. Hence
q(x) ≥ (1 − x)(D − 2) + 2x > 0 for every x ∈ [0, 1], and in particular B(m∗ ) = q(m∗ ) > 0.
Thus B(m) > 0 for all m ∈ [m∗ , 1], completing the proof of (15) (Envelope6.odd_rank_parabolic_
floor_all_D).
√
Part (b): At D = 4 and c3 = 12 , (14) gives m∗ (4, 12 ) =
√

4 −4c3 − 4m3∗

= −8 − 16

7−1
3

!3

−2+

4+12(2)
=
6

√
7−1
3 . Hence

√
√
136 − 160 7
16(10 7 − 22)
=
.
= −8 −
27
27

√
Because (160·100)2 ·7 = 1,792,000,000 < 1,793,946,025 = 423552 , we have 160 7 < 42355
100 = 136+
√

136−160 7
> − 1065
27 · 1065
100 , and therefore
27
100 = −10.65 (with exact decimal value −10.641489 . . .).
448
1065
448
Subtracting − 27 gives − 100 + 27 = 3209
540 > 5.9425 (formalized in Envelope6.su3_4d_exact_
floor_sqrt7√and Envelope6.su3_4d_rational_floor_and_separation; the exact decimal separa7
= +5.951103 . . . > +5.9511 is cross-checked in src/verify_zero_float.py).
tion 584−160
27
√

Part (c): Let m∞ := m∞ (c) = 5−4c−1
∈ [0, 1), the unique non-negative root of m2∞ + m∞ −
2
(1 − c) = 0. Evaluating the quadratic QD (x) := (D − 1)x2 + (D − 2)x − ((D − 2)(1 − c) + 1)
at x = m∞ gives QD (m∞ ) = m2∞ − 1 ≤ 0, hence m∗ (D, c) ≥ m∞ (c). Evaluating QD at
2
∞
xu := m∞ + 1−m
D−2 yields
(1 − m2∞ ) 2(D − 1)m∞ + (D − 2) + (D − 1)(1 − m2∞ )/(D − 2)
QD (xu ) =
− (1 − m2∞ ) > 0,
D−2


2
since 2(D − 1)m∞ + (D − 2) ≥ D − 2 and D−1
D−2 (1 − m∞ ) > 0 (as m∞ ∈ [0, 1)), proving the exact
finite-D sandwich (18) (Envelope6.odd_rank_large_D_sandwich). Moreover, rewriting QD (x) = 0
as (D−2)(x2 +x−(1−c)) = 1−x2 shows that m∗ (D, c) < 1 satisfies m∗ (D, c)2 +m∗ (D, c)−(1−c) =
(1 − m∗ (D, c)2 )/(D − 2) > 0, so QD+1 (m∗ (D, c)) = m∗ (D, c)2 + m∗ (D, c) − (1 − c) > 0, forcing
m∗ (D + 1, c) < m∗ (D, c) strictly for every D ≥ 3 and c ∈ [0, 1] (Envelope6.mStar_strict_
anti). Hence the per-cube floor −4c√− 4m∗ (D, c)3 increases
strictly monotonically with D to
√
√
√

3−1
3−1 3
1
1
1
3
−4c−4m∞ (c) . At c = 2 , m∞ ( 2 ) = 2 , and −4( 2 )−4 2
= −2−(3 3−5) = 3−3 3 ≈
−2.19615 > −2.20 (Envelope6.su3_large_D_permanent_separation).

6

General Constant-Link SU(2) Positivity in All D ≥ 4 (Theorem 1.4)

We now remove the tracelessness hypothesis Tr Uµ = 0 of [14, Theorem 4] completely, proving
Conjecture 2 of [14] for general constant-link SU(2) gauge fields in every dimension D ≥ 4.
12


6.1

Exact Non-Traceless Quaternion Skew-Hexagon Identity and SO(3) Reduction

Identify U ∈ SU(2) with a unit quaternion q = (w, v) ∈ S 3 ⊂ R × R3 via the standard
Hamilton group isomorphism U = wI2 − i(v · σ), with w2 + ∥v∥2 = 1, 12 Re Tr U = w, and
exact quaternion product (w1 , v1 )(w2 , v2 ) = (w1 w2 − v1 · v2 , w1 v2 + w2 v1 + v1 × v2 ) (since
(−iσa )(−iσb ) = −δab I2 + εabc (−iσc )). For a constant-link field Uµ (x) ≡ qµ , the forward and
backward plaquettes in the (µ, ν) plane are Pfwd (qµ , qν ) = qµ qν q̄µ q̄ν and Pbwd (qµ , qν ) = qµ q̄ν q̄µ qν .
Proof of Theorem 1.4(a). Direct expansion of Pfwd (p, q) = pq p̄q̄ using pp̄ = q q̄ = 1 gives
Pfwd (p, q) =

1 − 2∥c∥2 , 2s c + 2 m × c ,


(37)

where c := vp × vq , s := wp wq − vp · vq , and m := wp vq + wq vp (Envelope6.Quat.general_su2_
plaq_re, Envelope6.Quat.pfwd_eq_compact). Thus every plaquette trace is pµν = 1 − 2∥vµ × vν ∥2
and every three-cube face action is Sf (q0 , q1 , q2 ) = 4(∥v0 × v1 ∥2 + ∥v0 × v2 ∥2 + ∥v1 × v2 ∥2 ).
For the four skew-hexagon equators of a constant-link three-cube (q0 , q1 , q2 ), the first three
equators are W1 = (q0 q1 q2 )(q2 q1 q0 ), W2 = (q0 q2 q1 )(q1 q2 q0 ), W3 = (q2 q0 q1 )(q1 q0 q2 ), and the
fourth equator satisfies the exact commutator identity W4 = (q0 q2 q̄0 q̄2 )(q2 q1 q̄2 q̄1 )(q1 q0 q̄1 q̄0 ) =
Pfwd (q0 , q2 ) Pfwd (q2 , q1 ) Pfwd (q1 , q0 ) (Envelope6.Quat.general_su2_w4_eq_plaq_prod). Because
quaternion multiplication and conjugation are equivariant under simultaneous SO(3) rotation
P
of (v0 , v1 , v2 ), both Sh (q0 , q1 , q2 ) = 4 − 4γ=1 Re Wγ and the right-hand side of (20) are SO(3)invariant. Choosing a right-handed orthonormal frame (e1 , e2 , e3 ) (Envelope6.Vec3.exists_
upper_tri_frame) in which v0 = (a, 0, 0), v1 = (b, c, 0), v2 = (d, e, f ) reduces the 12-variable identity (20) to a 6-variable polynomial identity using w02 = 1−a2 , w12 = 1−b2 −c2 , w22 = 1−d2 −e2 −f 2 ,
certified cleanly in Envelope6.Quat.general_su2_equators_sum.
Substituting wi2 = 1 − ∥vi ∥2 into (20) gives
2Sf − Sh = 8 ∥v0 ∥2 ∥v1 × v2 ∥2 + ∥v1 ∥2 ∥v0 × v2 ∥2 + ∥v2 ∥2 ∥v0 × v1 ∥2 − (det[v0 , v1 , v2 ])2
≥ 16 det[v0 , v1 , v2 ]

2


≥ 0,

by Hadamard’s inequality (det[vi , vj , vk ])2 ≤ ∥vi ∥2 ∥vj × vk ∥2 applied to each of the three cyclic
permutations (Envelope6.Quat.general_su2_factor_two).

6.2

Parallel Yang-Mills Current Projection and Singularity-Free Titu Star
Bound

Proof of Theorem 1.4(b). Direct quaternion expansion of Pfwd (p, q) +
P (p, q) gives scalar
 bwd
part 2 − 4∥vp × vq ∥2 and imaginary part −4wp (vp × vq ) × vq − 4(vp · vq )(vp × vq )
(Envelope6.Quat.general_su2_pbwd_plus_pfwd). Summing over ν =
̸ µ yields (22). Taking the
dot product with vµ , the second term vanishes identically (vµ · (vµ × vν ) = 0) while the triple
cross product satisfies vµ · ((vµ × vν ) × vν ) = −∥vµ × vν ∥2 , giving the exact projection identity
vµ · Im(Ξµ ) = 4wµ dµ .
By Cauchy-Schwarz in R3 , 16wµ2 d2µ = (vµ · Im(Ξµ ))2 ≤ ∥vµ ∥2 ∥ Im(Ξµ )∥2 = rµ ∥ Im(Ξµ )∥2 , so
dividing by 2 yields 8(1 − rµ )d2µ ≤ rµ · 12 ∥ Im(Ξµ )∥2 (Envelope6.general_su2_vhat_projection).
To establish (23) without ever dividing by rµ (which may vanish for individual links), write
sµ := 12 ∥ Im(Ξµ )∥2 ≥ 0, so 8d2µ ≤ rµ (8d2µ + sµ ) for every µ. Notice first the exact variance identity
8

D−1
X

D−1
X

µ=0

µ=0

¯2+
(dµ − d)

sµ =

D−1
X
µ=0

13


8d2µ + sµ − 8Dd¯2 .


√
Because 8d2µ ≤ rµ (8d2µ + sµ ) for every µ, taking non-negative square roots gives 8 dµ ≤
√ q 2
rµ 8dµ + sµ . Summing over µ ∈ {0, . . . , D − 1} and applying Cauchy-Schwarz yields the
division-free bound


2





8D2 d¯2 = 

8 dµ 

≤ 

rµ  

D−1
X√

D−1
X

D−1
X

µ=0

µ=0



(8d2µ + sµ ) = R

µ=0

D−1
X

(8d2µ + sµ ).

µ=0

Dividing by R > 0 and subtracting 8Dd¯2 yields (23) (Envelope6.general_su2_star_titu_bound).

AM-GM Cubic Lower Bound, 32-Term Discriminant, and All-D ≥ 4
Positivity

6.3

2
Proof of Theorem 1.4(c). Summing (20) over all D
1 − ri and
3 triples {i, j, k} and using wi =
P
PD−1
2
⊤
{i,j,k} (det[vi , vj , vk ]) = det M (by the 3 × D Cauchy-Binet identity, where M =
µ=0 vµ vµ
has Tr M = R) gives


Rhex (U)
= 8 (D − 2)E − Γ + det M ,
|Λ|

Γ :=

(R − ri − rj )∥vi × vj ∥2 .

X

(38)

0≤i<j<D

4E
3
Since m = 1 − s with s := D(D−1)
∈ [0, 2], the cubic envelope satisfies 4 D
3 (1 − m ) =


2
3 = 8(D − 2)E − 4 D s2 (3 − s). Combining with (38) cancels the linear term
4 D
3 3s − 3s + s
3
8(D − 2)E identically. Defining the geometric surplus G := 8(Γ − det M ), we obtain the exact
global identity
!
D 2
Pstar (U)
∆D (U)
s (3 − s) +
= G−4
.
(39)
3
|Λ|
|Λ|


Notice two key lower bounds on G:
(i) Non-negativity G ≥ 0: By (21), summing 2Sf − Sh ≥ 16(det)2 over all triples gives
P
G = 8(Γ − det M ) = {i,j,k} (2Sf − Sh ) ≥ 16 det M ≥ 0.
(ii) AM-GM / Newton surplus bound G ≥ 64
Let λ1 , λ2 , λ3 ≥ 0 be the eigenvalues
9 RE − 16E:
PD−1
of the positive semidefinite 3 × 3 matrix M = µ=0 vµ vµ⊤ . Then e1 (M ) = Tr M = R,
P
e2 (M ) = λ1 λ2 + λ1 λ3 + λ2 λ3 = i<j ∥vi × vj ∥2 = E (by the 2 × D Cauchy-Binet identity),
and e3 (M ) = det M = λ1 λ2 λ3 . By the AM-GM / Newton inequality e1 (M )e2 (M ) ≥ 9 e3 (M )
(equivalently (λ1 + λ2 + λ3 )(λ1 λ2 + λ1 λ3 + λ2 λ3 ) − 9λ1 λ2 λ3 = λ1 (λ2 − λ3 )2 + λ2 (λ3 − λ1 )2 +
λ3 (λ1 − λ2 )2 ≥ 0), we have det M ≤ 19 RE. Meanwhile ri + rj ≤ 2 for every pair (i, j), so
P
Γ = i<j (R − ri − rj )∥vi × vj ∥2 ≥ (R − 2)E. Therefore
1
G = 8(Γ − det M ) ≥ 8 (R − 2)E − RE
9


=

64
RE − 16E.
9

(40)

Now suppose E > 0 (which forces R > 0). We split into two exhaustive ranges of R ∈ (0, D]
around the threshold R0 (D) := D(D−1)
2D−3 ∈ (2, D):
D
D−2
Range 1 (0 < R ≤ R0 (D)): Since R ≤ D(D−1)
2D−3 , we have R − 1 ≥ D−1 . Substituting
4E
d¯ = 2E/D and s = D(D−1)
into (23) gives

Pstar (U)
2E
≥ 8D
|Λ|
D


2

14

D−2
D 2
= 12
s .
D−1
3
!


Therefore (39) and G ≥ 0 immediately yield
D 3
∆D (U)
D 3
≥ G+4
s ≥ 4
s > 0.
|Λ|
3
3
!

!

Range 2 (R0 (D) < R ≤ D): Substituting (40) and (23) into (39) expresses the lower bound
as E times a quadratic polynomial in E:

∆D (U)
≥ E c2 E 2 + c1 E + c0 ,
|Λ|

(41)

where
128(D − 2)
> 0,
3D2 (D − 1)2
32(D2 − 2DR − D + 3R)
c1 :=
,
DR(D − 1)
16(4R − 9)
c0 :=
.
9
c2 :=

Notice that the discriminant 4c2 c0 − c21 factors exactly as
4c2 c0 − c21 =

1024 P (D, R)
,
27D2 R2 (D − 1)2

(42)

with cubic polynomial
P (D, R) := 32(D − 2)R3 + (252D − 99 − 108D2 )R2 + (108D3 − 270D2 + 162D)R − 27D2 (D − 1)2 .
At R = D, P (D, D) = D2 (D − 2)(5D − 18) > 0 for all D ≥ 4. For R ∈ [R0 (D), D), introduce
0 (D)
the non-negative parameters d := D − 4 ≥ 0 and u := R−R
≥ 0, so that R = R0 (D)+uD
.
D−R
1+u
Direct rational expansion yields the exact 32-term strictly positive identity
(2d + 5)3 (u + 1)3 P (d + 4, R) =

32d7 + 592d6 + 4536d5 + 18512d4
+ 42904d3 + 55152d2 + 34560d + 6912


+ 192d7 + 3600d6 + 28248d5 + 120000d4
+ 297288d3 + 427920d2 + 329472d + 103680 u


+ 168d7 + 3084d6 + 23646d5 + 97929d4
+ 235788d3 + 328260d2 + 242400d + 72000 u2


+ 40d7 + 716d6 + 5310d5 + 21017d4
+ 47452d3 + 59940d2 + 37600d + 8000 u3 > 0


(43)

(every single one of the 32 integer coefficients is strictly positive, formalized in Envelope6.general_
4c2 c0 −c21
c1 2
su2_discriminant_pos). Hence 4c2 c0 − c21 > 0, so c2 E 2 + c1 E + c0 = c2 (E + 2c
)
+
> 0,
4c2
2
giving ∆D (U) > 0 whenever E > 0 (Envelope6.general_su2_all_D_ge_4_positivity).
Conversely, if E = 0, then all vµ × vν = 0, so all link matrices Uµ = wµ I2 − i(vµ · σ) pairwise
commute, every plaquette and skew hexagon equals I2 (m = 1, Rhex = 0, Pstar = 0), and
∆D (U) = 0 (Envelope6.general_su2_all_D_ge_4_eq_zero_iff).

15


7

Formal Verification, Zero-Float Certificates, and Open Problems

7.1

Lean 4.36.0 Formalization and Zero-Float Python Suite

All core theorems of this paper have been machine-checked in Lean 4.36.0 with Mathlib v4.36.0
in the repository https://github.com/lluiseriksson/exact-all-d-nonabelian-envelopesos-lean4 (lake build Envelope6 –wfail, zero sorry, zero admit, zero custom axiom, zero
native_decide, zero unsafe). Executing lean/Audit.lean via lean/run_lean_checks.sh verifies
that all 39 public theorems across the four modules depend exclusively on the three standard
axioms [propext, Classical.choice, Quot.sound]. Table 2 gives the exact theorem-to-artifact
correspondence.
Table 2: Exact theorem-to-artifact map between the manuscript, Lean 4.36.0 library (Envelope6),
and zero-float exact Python verifier (src/verify_zero_float.py).
Manuscript Result

Audited Lean 4.36.0 Identifier(s) (Envelope6.*)

Zero-Float Python Check

Thm 1.1(a) NC-SOS identity & iff
Thm 1.1(b) Hypercube reflection bridge
Thm 1.1(c) Parabolic ceiling & linear family
Thm 1.1(d) Conjecture 1 (α = 4/3)
Thm 1.2(a) Exact all-D & 4D floor
Thm 1.2(b) Stability & iff rigidity
Thm 1.2(c) Even-D Clifford crystal
Thm 1.3(a) Self-contained odd-rank floor
Thm 1.3(b) 4D SU(3) floor & separation
Thm 1.3(c) Large-D sandwich & limit
Thm 1.4(a) Quat. skew-hex & factor-2
Thm 1.4(b) Current proj. & Titu bound
Thm 1.4(c) Discriminant & D ≥ 4 pos.

involution_sos_identity, involution_sos_nonneg, involution_sos_eq_zero_iff
covReflection_isInv, covReflection_pair_sq_trace, covReflection_triple_sq_trace
d_cell_parabolic_ceiling, d_cell_linear_envelope_bound, d_cell_linear_family_all_alpha, involution_linear_family_sharp
four_cell_conjecture_one
exact_unconditional_floor_all_D, exact_4d_unconditional_floor, parabolic_strictly_beats_quartic
quantitative_stability_right, quantitative_stability_left, quantitative_stability_global, exact_rigidity_iff
exists_anticommuting_inv_step, exists_anticommuting_inv_family, two_clique_clifford_crystal_verified, even_D_turan_clifford_crystal
su3_trace_lower_bound, odd_rank_parabolic_floor_all_D
su3_4d_exact_floor_sqrt7, su3_4d_rational_floor_and_separation
odd_rank_large_D_sandwich, mStar_strict_anti, su3_large_D_permanent_separation
Quat.general_su2_plaq_re, Quat.general_su2_w4_eq_plaq_prod, Quat.general_su2_equators_sum, Quat.general_su2_factor_two
Quat.general_su2_pbwd_plus_pfwd, general_su2_vhat_projection, general_su2_star_titu_bound
general_su2_discriminant_pos, general_su2_all_D_ge_4_positivity, general_su2_all_D_ge_4_eq_zero_iff

verify_theorem_1()
verify_theorem_1()
verify_theorem_1()
verify_theorem_1()
verify_theorem_2()
verify_theorem_2()
verify_theorem_2()
verify_theorem_3()
verify_theorem_3()
verify_theorem_3()
verify_theorem_4()
verify_theorem_4()
verify_theorem_4()

Independently of Lean 4, src/verify_zero_float.py (audited by its own AST gate to contain zero float literals, zero float() calls, and zero floating-point imports, AST=(0,0,0), and
exercised by pytest -W error -v tests/) cross-verifies concrete rational instances and algebraic
identities across all four theorems in exact Q, Q[i], and Z[ω] arithmetic: direct matrix-level
NC-SOS verification on non-commuting U(2) and U(1) four-cell configurations (verify_theorem_
1); exact rational verification of the all-D floors, left/right stability factorizations, bilateral gap,
rigidity, and matrix-level 4D/6D/8D SU(N ) Clifford crystals (verify_theorem_2); exact rational
verification of the SU(3)√trace SOS
√ identity, odd-rank intersection quadratic, finite-D sandwich, concavity bracket, 7 and 3 integer-square bounds, and 4D Z3 -center crystal (verify_
theorem_3); and exact bivariate integer polynomial verification of all 32 coefficients of the shifted
cubic discriminant (43), rational discriminant factorization (42), and non-traceless rational S 3
quaternion configurations across Range 1, Range 2, 5D, and the commuting zero locus (verify_
theorem_4).

7.2

Explicit Formalization Boundary

For full transparency, we state the exact boundary between what is proved from scratch inside
Envelope6 and what enters via prose bridges or prior papers in the series:
(i) Master decomposition (1): The equivalence between the sixth-moment spectral-envelope
3
D
defect ∆D (U) and D
3 (4(1 − m ) − S̄h ) + Pstar (U)/|Λ| on periodic tori (Z/L) (L ≥ 7) is
imported from [10, Theorem 1] and [13].
(ii) Theorem 1.1 (multiplicity counts and cell-to-torus variance identity): Inside Envelope6.
InvolutionSOS, the NC-SOS identity (3), the covariant directional reflection bridge on
[0, 1]D , the cell parabolic ceiling (6) (proved as an inequality in d_cell_parabolic_ceiling
without carrying the explicit non-negative remainder), the general-α linear family (d_
2D
cell_linear_family_all_alpha for every α ∈ [0, 3(D−2)
]), and Conjecture 1 (four_cell_
conjecture_one) are proved directly from arbitrary unitary matrices on {0, 1}D . The Lean
definitions cellPlaqAvg and cellShBar are vertex-summed ordered-pair and ordered-triple
16


walk averages (with cellSfSum and cellShSum defined by the corresponding closed formulas
in those averages); the 8-fold plaquette and 12-fold equator combinatorial multiplicity
identifications with mC and S̄h (C) in (4)–(5), together with the uniform torus cell-averaging
variance identity (7), are proved in prose in Section 3.
(iii) Theorem 1.3 (odd-rank trace bound and scalar Lean interface): No external 3D constant
(MSU(3) = 4/3) is used anywhere in the paper or Lean library. The N = 3 trace bound
1
1
3 Re Tr W ≥ − 2 is proved self-containedly inside this archive (Envelope6.su3_trace_lower_
1
bound); the general odd-N > 3 trace bound N
Re Tr W ≥ − cos(π/N ) is cited from [14,
Theorem 2(a)] (which is formalized in Envelope5.odd_rank_su_trace_lower_bound, not vendored here). The elementary step from the per-equator trace bound to the average cap
S̄h ≤ 4(1 + cN ) feeding the scalar Lean theorems in Theorems 1.2 and 1.3 is proved in prose
in Section 5.
(iv) Theorem 1.4 (global constant-link reductions to scalar Lean lemmas): Inside Envelope6.
GeneralConstantSU2, the quaternion plaquette and staple-sum formulas, the non-traceless
skew-hexagon identity (20), the factor-2 bound (21), the parallel current projection vµ ·
Im(Ξµ ) = 4wµ dµ , the division-free Titu star bound (23), the 32-term positive shifted discriminant (43), and the scalar positivity and zero-classification theorems (general_su2_all_
D_ge_4_positivity and general_su2_all_D_ge_4_eq_zero_iff) are formalized from scratch.
The bridges connecting those component lemmas to the scalar hypotheses (R, E, G, Pstar ) of
those two theorems are proved in prose in Section 6: specifically, the Hamilton isomorphism
U = wI2 − i(v · σ), the summed skew-hexagon identity (38), the master reduction (39), the
closed-form star penalty (23) linking general_su2_star_titu_bound to hPtitu, the 2 × D
and 3 × D Cauchy-Binet and Newton inequalities giving det M ≤ 19 RE together with
Γ ≥ (R − 2)E for (40) (the 3 × D Cauchy-Binet identity is formalized in Envelope5.cauchy_
binet_3xD [14]), and the flat-field implication E = 0 =⇒ G = 0 ∧ Pstar = 0.
(v) Credit for even-D odd-L Clifford crystals: The construction of the translation-invariant
two-clique Clifford crystals Kk ⊔ Kk in even dimensions D = 2k ≥ 4 originates in [13,
Theorem 2(d)]; here we provide its full inductive and matrix-level Lean 4.36.0 verification in U(22⌊k/2⌋ ) (exists_anticommuting_inv_step, exists_anticommuting_inv_family,
two_clique_clifford_crystal_verified, and even_D_turan_clifford_crystal; the det =
+1 refinement to SU(22⌊k/2⌋ ) is verified in prose and for D = 4, 6, 8 in src/verify_zero_
float.py) complementing our unconditional exact lower bound (10).

7.3

Remaining Open Problems

The present results narrow the discrete spectral-envelope program to four concrete open problems:
√

7
Problem 1. Closing the remaining 4D QCD SU(3) window [ 136−160
, −10] ≈ [−10.6415, −10]. Ex27
P
4
ploratory Riemannian optimization on ∂[0, 1] for SU(3) suggests that Q∈∂[0,1]4 (Sh (Q) −
αSf (Q)) ≤ 8(6 − 3α) holds sharply at the Z3 -center crystal (Sf = 3, Sh = 6) up to α ≈ 1.8,
which (if proved at α = 43 via an SU(3)-specific NC-SOS certificate incorporating det U = 1)
would prove that −10 is the exact global 4D SU(3) infimum.

Problem 2. General non-traceless constant-link SU(2) in D = 3, and constant-link SU(3). Theorem 1.4
resolves Conjecture 2 of [14] for general constant-link SU(2) in every D ≥ 4, leaving D = 3
(where P (3, 3) = −27 < 0 in (42) so the Range 2 discriminant changes sign near R = 3,
even though numerical search and the traceless boundary [14] remain non-negative) and
constant-link SU(3) in D ≥ 3 open.
Problem 3. Higher-degree NC-SOS thresholds on ∂[0, 1]4 . Degree-3 NC-SOS in R[Z∗4
2 ] proves
P
4
(S
(Q)
−
αS
(Q))
≤
8(8
−
4α)
up
to
α
=
,
whereas
exploratory
optimization
4
h
f
Q∈∂[0,1]
3
17


in U(1) indicates a larger threshold αmax = 95 . Can degree-5 or higher NC-SOS in R[Z∗4
2 ]
capture αmax ?
Problem 4. Odd-dimension (D = 5, 7, . . . ) attainment on odd-L tori. While Theorem 1.2(a) proves the
4
exact floor −4 − (D−1)
3 for all D ≥ 3 and all L ≥ 7, sharp attainment on odd-L tori is
presently established for even D = 2k ≥ 4 (and D = 3 [13]), leaving odd D ≥ 5 with odd
L open.

References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] M. Lüscher, Topology of lattice gauge fields, Commun. Math. Phys. 85 (1982), 39–48.
[3] T. Balaban, Propagators and renormalization transformations for lattice gauge theories, I,
Commun. Math. Phys. 95 (1984), 17–40.
[4] G. ’t Hooft, A property of electric and magnetic flux in non-abelian gauge theories, Nucl.
Phys. B 153 (1979), 141–160.
[5] J. Groeneveld, J. Jurkiewicz, and C. P. Korthals Altes, Twist as a probe for phase structure,
Phys. Scr. 23 (1981), 1022–1031.
[6] A. Gonzalez-Arroyo and M. Okawa, The twisted Eguchi-Kawai model: a reduced model for
large-N lattice gauge theory, Phys. Rev. D 27 (1983), 2397–2411.
[7] G. Toulouse, Theory of the frustration effect in spin glasses: I, Commun. Phys. 2 (1977),
115–119.
[8] E. Fradkin, B. A. Huberman, and S. H. Shenker, Gauge symmetries in random magnetic
systems, Phys. Rev. B 18 (1978), 4789–4814.
[9] P. Turán, On an extremal problem in graph theory, Mat. Fiz. Lapok 48 (1941), 436–452.
[10] L. Eriksson, Sharp non-abelian SU(2) three-cube spectral-curvature inequality, abelian
zero-monopole dichotomy, exact d-dimensional Yang-Mills equation-of-motion deficit, and
critical 4D non-perturbative block-decimation monotonicity, AIRR.SCIENCE Archive,
ARR-2026-4A9TXTTCS18BWV2A (December 2026).
[11] L. Eriksson, Exact U(N ) and QCD SU(3) three-cube constants, a universal 8/3 ratio, and the
high-rank breakdown of the SU(2) embedding at SU(6), SU(19), and SU(43), AIRR.SCIENCE
Archive, ARR-2026-211HGS5FG89JF8SQ (December 2026).
[12] L. Eriksson, The exact QCD SU(3) three-cube gap 4/3, the holonomy-conditioned U(1)
profile, a sharp SU(6) product transition, and the exact three-dimensional spectral-envelope
floor −9/2, AIRR.SCIENCE Archive, ARR-2026-42P4AG8WSV9818ZN (December 2026).
[13] L. Eriksson, Universal non-abelian four-dimensional spectral-envelope gap, exact −448/27 Z2
Yang-Mills crystal, 3D −9/2 rigidity, and even-dimensional Turán crystals, AIRR.SCIENCE
Archive, ARR-2026-3WW6NMXAKE8H5RH4 (December 2026).
[14] L. Eriksson, Asymptotically exact all-dimension non-abelian envelope rigidity, odd-rank
SU(2k + 1) separation, unconditional 4D Z2 exactness, and Cauchy-Binet positivity of traceless SU(2) gauge fields, AIRR.SCIENCE Archive, ARR-2026-0QX7AHEHNQ9M3TDG (December
2026).

18


[15] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in:
Automated Deduction (CADE 28), Lecture Notes in Comput. Sci. 12699, Springer (2021),
625–635.
[16] The mathlib Community, The Lean mathematical library, in: Proc. 9th ACM SIGPLAN
Int. Conf. on Certified Programs and Proofs (CPP 2020), 367–381.

19
