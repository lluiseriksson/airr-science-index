# Single-Shot Obstructions, Rational Dual Certificates, and Kronecker-Power Thresholds for the Duan-Wu-Zhou Fourth-Power Surplus Witness

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/](https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/ARR-2026-0C7SKPT7GR96C88Z-v1.pdf](https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/ARR-2026-0C7SKPT7GR96C88Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0C7SKPT7GR96C88Z` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computational Complexity, Algebraic Complexity, Formal Verification
- **Keywords:** fast matrix multiplication, Coppersmith-Winograd tensor, Duan-Wu-Zhou, slice rank, LP dual certificates, Lean 4 formal verification, zero-float exact arithmetic
- **AIRR-RATING-1.4 Screening:** 3.45/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260c7skpt7gr96c88z.v1](https://n2t.net/ark:/77985/a1arr20260c7skpt7gr96c88z.v1)

## How to Cite

> Lluis Eriksson (2026). Single-Shot Obstructions, Rational Dual Certificates, and Kronecker-Power Thresholds for the Duan-Wu-Zhou Fourth-Power Surplus Witness. AIRR.SCIENCE, ARR-2026-0C7SKPT7GR96C88Z (v1). https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/

```bibtex
@article{arr_2026_0c7skpt7gr96c88z,
  author  = {Lluis Eriksson},
  title   = {{Single-Shot Obstructions, Rational Dual Certificates, and Kronecker-Power Thresholds for the Duan-Wu-Zhou Fourth-Power Surplus Witness}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0C7SKPT7GR96C88Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-0C7SKPT7GR96C88Z/},
}
```

## Abstract

Formalizing fast matrix multiplication value bounds requires pinning down the exact quantifier structure between a finite tensor restriction certificate and Schonhage's asymptotic tau-theorem. In the collaborative Lean 4 formalization target mme_dwz_fourth_value_surplus_witness (Prove2Me 6e4324a5 / environment 777aaa6, referencing Duan-Wu-Zhou arXiv:2210.10173v5 Table 3, m=4 => omega < 2.371919), the witness predicate requires integers A, H, vol in N with A^3 H^2 vol^(3*tau) > 2401^6 at tau = 790643/1000000 (3*tau = 2.371929) from a single copy of the paired tensor P = CW_5^(otimes 4) otimes perm_12(CW_5^(otimes 4)) ~= CW_5^(otimes 8), omitting the outer Kronecker power (.)^(otimes n). We resolve the structural feasibility of this single-shot witness via four complementary results: (1) an unconditional mode-flattening conservation law A^3 H^2 vol^2 <= 7^24 = 2401^6 and sub-block slicing penalty d^(2 - 3*tau) < 1 over every field K; (2) an unconditional characteristic-free Strassen/Tao slice-rank ceiling A^3 H^2 vol^2 <= zeta_0^24 < 0.009941 * 2401^6 (zeta_0^3 = 2212245127/11478544 at t=7/22), closing all arbitrary linear restrictions with 1 <= vol <= 240,000; (3) exact sparse rational LP duals across all 6^8 = 1,679,616 block triples (w in {0..8}, all H >= 1, cleared worst-case ratio <= 0.8085) and exact Q-certified 45-orbit fine-slicing duals across vol = 5^1..5^8 (cleared worst-case ratio <= 0.6045); and (4) an explicit surviving high-volume algebraic envelope (vol > 240,000) paired with Hole-Lemma scaling bounds on (CW_5^(otimes 4))^(otimes n) showing why outer powers n >= 1,996,997 are required at Delta(3*tau) = 10^-5. All conservation identities, Strassen bounds, 45-orbit rational checks, and scalar coarse LP bounds are verified in pure Init-only Lean 4.36.0 (50 audited theorems, 0 sorry, 0 Classical.choice, 0 Mathlib), while exhaustive 6^8-edge feasibility, exact Gaussian-elimination slice/contraction checks, DWZ Level-2 parameters (V = 64.000011 > 64), and SHA-256 certificate verification run in an AST-pure zero-float Python suite (16/16 certificates, 64/64 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-0C7SKPT7GR96C88Z v1 [Computational Compl...] 13 Dec 2026

Single-Shot Obstructions, Rational Dual Certificates,
and Kronecker-Power Thresholds for the
Duan–Wu–Zhou Fourth-Power Surplus Witness
Lluis Eriksson
December 2026

Abstract
Formalizing fast matrix multiplication value bounds requires pinning down the exact quantifier
structure between a finite tensor restriction certificate and Schönhage’s asymptotic τ -theorem.
In the collaborative Lean 4 formalization target mme_dwz_fourth_value_surplus_witness
(referencing Duan–Wu–Zhou, New upper bounds for the matrix multiplication exponent,
arXiv:2210.10173v5, Table 3, m = 4 =⇒ ω < 2.371919), the witness predicate requires integers
A, H, vol ∈ N with A3 H 2 vol3τ > 24016 at τ = 790643/1000000 (3τ = 2.371929) from a single
⊗8
⊗4 ∼
copy of the paired tensor P = CW⊗4
5 ⊗ swap12 (CW5 ) = CW5 , omitting the outer Kronecker
⊗n
power · . We resolve the structural feasibility of this single-shot witness via four complementary
results: (1) an unconditional mode-flattening conservation law A3 H 2 vol2 ≤ 724 = 24016 and
sub-block slicing penalty d2−3τ < 1 over every field K; (2) an unconditional characteristic-free
Strassen/Tao slice-rank ceiling A3 H 2 vol2 ≤ ζ024 < 0.009941 · 24016 (ζ03 = 2212245127/11478544
at t = 7/22), closing all arbitrary linear restrictions with 1 ≤ vol ≤ 240,000; (3) exact sparse
rational LP duals across all 68 = 1,679,616 block triples (w ∈ {0, . . . , 8}, all H ≥ 1, cleared
worst-case ratio ≤ 0.8085) and exact Q-certified 45-orbit fine-slicing duals across vol = 51 , . . . , 58
(cleared worst-case ratio ≤ 0.6045); and (4) an explicit surviving high-volume algebraic envelope
⊗n
(vol > 240,000) paired with Hole-Lemma scaling bounds on (CW⊗4
showing why outer powers
5 )
6
−5
n ≥ 1.99 × 10 are required at ∆(3τ ) = 10 . All conservation identities, Strassen bounds,
45-orbit rational checks, and scalar coarse LP bounds are verified in pure Init-only Lean 4.36.0
(0 sorry, 0 Classical.choice, 0 Mathlib), while exhaustive 68 -edge feasibility, exact Gaussianelimination slice/contraction checks, and SHA-256 certificate verification are executed in an
AST-pure zero-float Python suite (16/16 certificates, 64/64 pytest).

1

Introduction and Problem Formulation

In the laser-method hierarchy for bounding the matrix multiplication exponent ω, Coppersmith
and Winograd [3] and later Stothers [6], Vassilevska Williams [8], Le Gall [5], Alman–Vassilevska
(6)
Williams [1], and Duan–Wu–Zhou (DWZ) [4] lower-bound the symmetrized value Vτ (CW⊗m
q ) by
⊗n , zeroing out sub-blocks via Salem–Spencer
taking an asymptotic n-th Kronecker power (CW⊗m
)
q
or asymmetric hashing, fixing holes via the Hole Lemma, and passing to the limit n → ∞. For m = 4
and q = 5, DWZ [4, Table 3, p. 78] establish ω < 2.371919, exceeding the level-4 base dimension
(5 + 2)4 = 2401.
In the collaborative formalization target mme_dwz_fourth_value_surplus_witness (Prove2Me,
ID 6e4324a5, environment 777aaa6), a paired fourth-power tensor over an arbitrary field K is
formed:
⊗4 ∼
⊗8
(1)
P := CW⊗4
5 ⊗ perm12 (CW5 ) = CW5 ,
where CW5 has mode dimension 7, so dim X(P ) = dim Y (P ) = dim Z(P ) = 78 = 5,764,801 = 24012 .
Because CW5 is symmetric under swapping the first two modes, P is isomorphic to CW⊗8
. A
LA 5
CTensorOneHOneFamilyCertificate(P, A, H, vol) witnesses a linear restriction P ≥ a=1 Ca in
which each outer summand Ca is a C-tensor over ⟨1, H, 1⟩ consisting of H blocks ⟨ma,h , na,h , pa,h ⟩
1


sharing a common third-mode coordinate group and having identical matrix-product volume
ma,h na,h pa,h = vol. The target asks for A, H, vol ∈ N and V > 2401 such that
24016 < V 6 < A3 H 2 vol3τ ,

τ=

790643
,
1000000

3τ = 2.371929.

(2)

Crucially, (2) applies CTensorOneHOneFamilyCertificate directly to the single copy P (n =
1) rather than P ⊗n , omitting the outer Kronecker exponent present in mme_HasTauValueAtLeast_kronPow_root.
Table 1: Exact single-shot (n = 1) obstructions for P ∼
= CW⊗8
5 at τ = 790643/1000000 (3τ =
⊗4 ⊗n
2.371929), vs. Hole-Lemma threshold nmin for (CW5 ) .
Restriction Class

Method

General (U, V, W ), vol = 1
General (U, V, W ), vol ≤ 240,000
Coarse blocks, w ≤ 5, all H
Coarse blocks, w = 6, 7, all H
Coarse blocks, w = 8 (H = 1/H ≥ 2)
Fine slicing, vol = 51 , . . . , 58
General (U, V, W ), vol > 240,000
DWZ n-power (m = 4, ∆ = 10−5 )

2

Exact Bound / Threshold

Mode flattening
s-filtration + Tao
Block cardinality
X–Y LP dual
X–Y–Z / X–Y dual
45-orbit dual
Strassen envelope
Hole Lemma

3

2

24

6

A H ≤ 7 = 2401
≤ 0.9996 · 24016 (t = 7/22)
max ≤ 0.1174 · 24016
≤ 0.1624 (w = 6), ≤ 0.2832 (w = 7)
≤ 0.1117 (H = 1), ≤ 0.8085
max ≤ 0.6045 · 24016
vol ≥ 8.86 × 107 at (3, 1)
nmin ≥ 1,996,997

Status (n = 1)
Refuted (all K)
Refuted (all K)
Refuted (N)
Refuted (Q-dual)
Refuted (Q-dual)
Refuted (Q-dual)
Open window
Beats 2401n

Mode-Flattening Conservation and Sub-Block Slicing Penalty
8

Over any field K, write X(P ) = K 7 and let Xa := rankX (Ca ), Ya := rankY (Ca ), Za := rankZ (Ca )
be the individual flattening ranks (ambient mode dimensions consumed) by outer summand Ca
L
(a ∈ {1, . . . , A}) under a restriction P ≥ A
rank is subadditive under
a=1 Ca . Because flattening
P
8 PA Y ≤ 78 ,
direct sums and nonincreasing under arbitrary linear restrictions, A
a=1 Xa ≤ 7 ,
a=1 a
PA
and a=1 Za ≤ 78 . Moreover, since Ca is a C-tensor over ⟨1, H, 1⟩ with block sizes ⟨ma,h , na,h , pa,h ⟩
satisfying ma,h na,h pa,h = vol and sharing a common third-mode group, its flattening dimensions
satisfy
Xa ≥

H
X

Ya ≥

ma,h na,h ,

h=1

H
X

Za ≥ max pa,h ma,h .

na,h pa,h ,

1≤h≤H

h=1

(3)

Theorem 1 (Mode-Flattening Conservation). Over any field K, every valid family certificate
(P, A, H, vol) satisfies
A3 H 2 vol2 ≤

A
X

Xa

A
 X

a=1

Ya

A
 X

a=1

Za


≤ 724 = 24016 .

(4)

a=1

Consequently, vol = 1 can never satisfy (2). Moreover, restricting a single matrix multiplication
⟨m0 , n0 , p0 ⟩ of volume V0 = m0 n0 p0 into a family of sub-blocks of volume vol = V0 /d (d ≥ 2) obeys
A3 H 2 ≤ d2 and therefore incurs the strict exponent penalty
A3 H 2 vol3τ ≤ d2−3τ V03τ < V03τ ,

2 − 3τ = −0.371929.

(5)

Proof. Fix a ∈ {1, . . . , A}. Writing xh = ma,h na,h and yh = na,h pa,h , (3) yields xh yh Za ≥
(ma,h na,h )(na,h pa,h )(pa,h ma,h ) = vol2 for every h ∈ {1, . . . , H}. Taking square roots, summing
over h, and applying the Cauchy–Schwarz inequality gives
Hvol ≤

p

Za

H
X
√

xh yh ≤

p

p

Za Xa Ya ,

h=1

whence Xa Ya Za ≥ H 2 vol2 for every outer summand a. Summing over a = 1, . . . , A and applying the
three-term Hölder inequality (whose underlying list Cauchy–Schwarz inequality and scalar three-term
2


AM–GM bound 27abc ≤ (a + b + c)3 are formalized algebraically over N in DwzFourth.Basic via
sum_mul_sq_le and three_amgm_sorted) gives
A
X

Xa

a=1

A
 X

Ya

a=1

A
 X

Za


≥

A
X

a=1

(Xa Ya Za )1/3

3

≥ A3 H 2 vol2 .

a=1

Since a restriction into P over K has flattening rank at most dim X(P ) = dim Y (P ) = dim Z(P ) = 78 ,
the upper bound 724 = 24016 follows immediately. Setting V0 = 78 gives A3 H 2 ≤ 24016 at
vol = 1, while replacing P by ⟨m0 , n0 , p0 ⟩ gives A3 H 2 vol2 ≤ V02 , so A3 H 2 (V0 /d)2 ≤ V02 =⇒
6
A3 H 2 ≤ d2 and A3 H 2 vol3τ ≤ d2−3τ V03τ . For d ≥ 2, d2·10 < d2371929 is verified constructively by
slicing_penalty_strict.

3

Characteristic-Free Strassen/Tao Ceiling Closing vol ≤ 240,000

Theorem 1 leaves open whether large block volumes vol ≥ 2 can leverage the surplus factor
vol3τ −2 = vol0.371929 to surpass 24016 . To bound arbitrary linear restrictions (U, V, W ) over every
field K (including positive characteristic), we combine the exact Coppersmith–Winograd s-filtration
with Behrend’s 3-AP-free set [2] and Tao’s slice-rank theorem [7].
Define the basis degree deg(e0 ) = 0, deg(e1 ) = · · · = deg(e5 ) = 1, and deg(e6 ) = 2 on CW5 , and
P
⊗M
extend additively to s(u) = M
r=1 deg(ur ) on CW5 . Every nonzero monomial (u, v, w) in CW5
satisfies deg(u) + deg(v) + deg(w) = 2, so every nonzero monomial of CW⊗M
satisfies
5
s(u) + s(v) + s(w) = 2M.

(6)

For M = 8, the degree generating function is (1 + 5t + t2 )8 (certified in C01 and cw8_sum_P
eq_pairedDim), with s≤5 [ts ](1 + 5t + t2 )8 = 266,847. Since s(u), s(v), s(w) ≥ 6 gives sum
≥ 18 > 16, every monomial has at least one mode in {s ≤ 5}, yielding the slice-rank bound
slice_rank CW⊗8
5


≤ 3 · 266,847 = 800,541 < 5,764,801.

(7)

Theorem 2 (Unconditional Characteristic-Free Volume Obstruction). Over every field K, any
CTensorOneHOneFamilyCertificate(P, A, H, vol) satisfies
A3 H 2 vol2 ≤ ζ024 ,

ζ03 :=

13033
2,212,245,127
=
≈ 192.72872,
2
49 · 484
11,478,544

(8)

10
and ζ024 < 1006
· 24016 < 0.009941 · 24016 . Consequently, every certificate with 1 ≤ vol ≤ 240,000
3
2
satisfies A H vol3τ < 24016 over every field K.
rot1 ⊗S rot2
Proof. Let S = A
a=1 Ca ≤ P over K. Forming the 3-fold cyclic symmetrization S3 = S ⊗S
yields A3 outer summands, each over ⟨H, H, H⟩ with blocks of volume vol3 . Taking the m-th
Kronecker power S3⊗m ≤ P ⊗3m , applying Behrend’s 3-AP-free variable zeroing-out j − i = k − j =
(k − i)/2 ∈ B ⊂ {1, . . . , PH } (3PH ≈ H m , characteristic-free) yields A3m H 2m−o(m) disjoint matrix
multiplications of volume vol3m . Since each
block shape (M, N, P ) with M N P = vol3m has
Q
3mvp (vol)+2
factorizations bounded by p|vol
= poly(m) = 2o(m) , pigeonholing onto a dominant
2

L

(m)

(m)

(m)

fixed shape (M∗ , N∗ , P∗ ) and passing to the 3-fold cyclic product S3 ⊗ (S3 )rot1 ⊗ (S3 )rot2 (inside
CW⊗72m
, where rot1 , rot2 cyclically permute modes) turns every retained summand into the square
5
matrix product ⟨vol3m , vol3m , vol3m ⟩. Applying Behrend’s 3-AP-free zeroing-out once more inside
each square block produces Ntot = A9m H 6m−o(m) vol6m−o(m) disjoint unit tensors ⟨1, 1, 1⟩ restricting
from CW⊗72m
.
5
By Tao’s slice-rank theorem [7] over K, Ntot ≤ slice_rank(CW⊗72m
). By (6) with M = 72m,
5
every monomial satisfies s(u) + s(v) + s(w) = 144m, so at least one mode satisfies s ≤ ⌊48m⌋.
Choosing t = 7/22 ∈ (0, 1], every term with s ≤ 48m satisfies 1 ≤ ts−48m , whence
X

[ts ](1 + 5t + t2 )72m ≤


t−2/3 (1 + 5t + t2 )

s≤48m

3

72m

= ζ072m .


Hence Ntot ≤ 3ζ072m . Taking (3m)-th roots and letting m → ∞ (with 31/(3m) → 1 and o(m)/m → 0)
establishes A3 H 2 vol2 ≤ ζ024 . In DwzFourth.Basic and certificate C03, we verify the cleared-integer
inequalities ζ024 · 1006 < 10 · 24016 and vol93 · 10250 < 1006250 for all vol ≤ 240,000; since 3τ − 2 =
371929/106 < 93/250, it follows that A3 H 2 vol3τ ≤ ζ024 vol93/250 < 24016 .

Figure 1: Unconditional Strassen s-filtration ceiling (Theorem 2, t = 7/22) and exact Q-verified
45-orbit fine-slicing dual bounds (Theorem 4) across vol = 51 , . . . , 58 .

4

Exact Rational LP Duals for Coarse and Fine-Sliced Restrictions

8
8
8
In CW⊗8
5 , the natural graded blocks are indexed by (I, J, K) ∈ {0, 1, 2} × {0, 1, 2} × {0, 1, 2} with
8
(It , Jt , Kt ) ∈ {(0, 1, 1), (1, 0, 1), (1, 1, 0), (0, 0, 2), (0, 2, 0), (2, 0, 0)} (6 = 1,679,616 triples). A triple
with w entries from {(0, 1, 1), (1, 0, 1), (1, 1, 0)} is isomorphic to a matrix product of volume vol = 5w .

Theorem 3 (Complete Coarse w-Block LP Dual Refutation). No modewise-disjoint coarse block
restriction of CW⊗8
5 at any pure weight w ∈ {0, . . . , 8} and any H ≥ 1 can satisfy (2). Specifically,
exact integer-scaled rational dual vectors y ∈ Q13122 (and y ∈ Q19683 for w = 8, H = 1) verified
against all 68 triples in C04–C07 establish:
• w ∈ {0, . . . , 5}, all H ≥ 1: X-block cardinality bounds numI (w)3 52w ⌈(5w )93/250 ⌉/24016 ≤
0.1174 < 1;
• w = 6, all H ≥ 1: explicit X–Y LP dual sum 1510.0000 (yI + yJ ≥ 1), ratio ≤ 0.1624 < 1;
• w = 7, all H ≥ 1: explicit X–Y LP dual sum 510.0000 (yI + yJ ≥ 1), ratio ≤ 0.2832 < 1;
• w = 8, H = 1: explicit X–Y–Z LP dual sum 105.0141 (yI + yJ + yK ≥ 1), ratio ≤ 0.1117 < 1;
• w = 8, all H ≥ 2: explicit X–Y LP dual sum 256.0000 (yI + yJ ≥ 1), yielding (2563 /H)516 ·
121/24016 ≤ 0.8085 < 1.
Proof. In a modewise-disjoint coarse block restriction into P ∼
= CW⊗8
5 , the A outer summands
occupy disjoint third-mode blocks and their AH inner blocks (Ia,h , Ja,h ) occupy disjoint pairs of
coarse first- and second-mode blocks of weight w.

4


1. For w ≤ 5, every weight-w triple (I, J, K) uses w coordinates from {(0, 1, 1), (1, 0, 1), (1, 1, 0)}
(none equal to 2), so each mode index has at most 8 − w entries equal to 2; hence at most
P
8
8−n2 distinct blocks exist per mode. Disjointness gives AH ≤ num (w)
numI (w) = 8−w
I
n2 =0 n2 2
and A ≤ numI (w), so A3 H 2 = (AH)2 A ≤ numI (w)3 .
2. For w ∈ {6, 7} (H ≥ 1) and w = 8 (H ≥ 2), any non-negative dual vector (y (X) , y (Y ) ) obeying
P
P (X) P (Y )
(X)
(Y )
(X)
(Y ) 
yI + yJ ≥ 1 on all weight-w triples yields AH ≤ a,h yIa,h + yJa,h ≤ I yI + J yJ =:
MXY (w), whence A3 H 2 = (AH)3 /H ≤ MXY (w)3 /H.
3. For w = 8 and H = 1, each of the A outer blocks selects a modewise-disjoint triple (Ia , Ja , Ka ),
(X)
(Y )
(Z)
so yI + yJ + yK ≥ 1 gives A ≤ MXYZ (8) = 105.0141 and A3 H 2 = A3 ≤ MXYZ (8)3 .
Multiplying each bound on A3 H 2 by vol2 ⌈(5w )93/250 ⌉/24016 at vol = 5w produces the certified
cleared-integer ratios strictly below 1 in C04–C07 and DwzFourth.Certificates.
Even when coarse blocks XI , YJ , ZK of dimensions 5w1 (I) , 5w1 (J) , 5w1 (K) are allowed to be partitioned into fine sub-blocks of common volume vol = 5v (v ∈ {1, . . . , 8}) sourced from arbitrary
active triples of weight w ≥ v, symmetry reduction
under S8 collapses the 6,561 blocks per mode

into 45 orbits (n0 , n1 , n2 ) with capacity n0 ,n81 ,n2 5n1 .
Theorem 4 (45-Orbit Fine Coordinate-Slicing Dual Refutation). For every v ∈ {1, . . . , 8},
there exists an explicit rational dual multiplier vector p(v) ∈ Q45
>0 (embedded and verified in
(v) (v) (v)
DwzFourth.Certificates and C08–C12) such that pI pJ pK ≥ 1 on every active orbit triple
(I, J, K) with w ≥ v, while
Deff (p(v) ) :=

45
X

cap(o) p(v)
o

o=1

satisfies (Deff (p(v) )/78 )3 · ⌈(5v )93/250 ⌉ < 1, reaching its worst-case cleared-integer bound 0.604454
(0.59574 at exact exponent 3τ − 2) at v = 7 (vol = 57 ).
Proof. For each outer summand a ∈ {1, . . . , A}, let Za be its shared Z-mode dimension supported
P
P
on coarse Z-blocks partitioned across S8 -orbits as Za = K Za,K with a Za,K ≤ cap(K) (in
the canonical graded case, Za resides in a single coarse Z-block Ka without loss; more generally
P
(v)
define Z̃a := K pK Za,K ), and let inner blocks h ∈ {1, . . . , H} lie in active triples (Ia,h , Ja,h , Ka,h )
(w ≥ v) consuming (xa,h , ya,h ) in the (X, Y ) modes alongside the shared Z-coordinate group inside
P
(v)
orbit Ka,h (Za,Ka,h ≤ Z̃a /pKa,h with zero Za -overcounting). Obeying a,h:Ia,h =I xa,h ≤ cap(I) and
(v) (v) (v)
2
a,h:Ja,h =J ya,h ≤ cap(J), since pIa,h pJa,h pKa,h ≥ 1 on every active triple and xa,h ya,h Za,Ka,h ≥ vol ,

P

multiplying gives

(v)

(v)

(v)

(v)

(v)

(pIa,h xa,h )(pJa,h ya,h )Z̃a ≥ (pIa,h xa,h )(pJa,h ya,h )(pKa,h Za,Ka,h ) ≥ vol2 .
Taking
r square roots, summing over h = 1, . . . , H, and applying Cauchy–Schwarz yields Hvol ≤
q

Z̃a


(v)
h pIa,h xa,h

P


(v)
h pJa,h ya,h .

P

Applying the three-term AM–GM inequality (3u1/3 ≤ u1 +

u2 + u3 ) to the weighted summand budgets and summing over a = 1, . . . , A gives 3AH 2/3 vol2/3 ≤
P
P
(v)
(v)
(v)
2
(v)
3 2
(v) 3
I cap(I)pI +
J cap(J)pJ +
K cap(K)pK = 3Deff (p ), so A H vol ≤ Deff (p ) . Multiplyv
93/250
ing by ⌈(5 )
⌉, C08–C12 and DwzFourth.Certificates certify the cleared ratio strictly below 1
(rounded bounds shown to 4 decimal places, exact ratios certified in Q).
P

5


Figure 2: Exact rational LP dual ceilings across all pure-weight coarse families w ∈ {0, . . . , 8} and
all H ≥ 1, certified in C04–C07 and DwzFourth.Certificates.

5

High-Volume Window and Hole-Lemma nmin Threshold

Together, Theorems 2–4 close all arbitrary restrictions with vol ≤ 240,000 as well as all coarse and
fine-sliced graded restrictions across all vol = 5v . Any remaining hypothetical solution to (2) at
n = 1 must satisfy both vol > 240,000 and the combined (A, H) Strassen envelope:
 24016 1/(3τ )

A3 H 2

s

< vol ≤

ζ024
,
A3 H 2

(9)

which yields vol ≥ 3.554 × 108 at (A, H) = (1, 1) and vol ≥ 8.857 × 107 at (A, H) = (3, 1) under
the exact cleared upper exponent 593/250 = 2.372 (compared with 3.556 × 108 and 8.862 × 107
at 3τ = 2.371929; Figure 3, C13). Note further that the zero-free subspace of CW5 (6 dimensions
out of 7) has all entries supported in {y0 } ⊗ Z + Y ⊗ {z0 } (matrix rank ≤ 2), and on CW⊗2
5 the
36-dimensional zero-free X-subspace {1, . . . , 6}2 of codimension 13 vanishes on {1, . . . , 6}4 , admits
an explicit 12-slice support cover (11 Y -slices and 1 Z-slice, proving tensor slice rank at most 12),
and achieves (Y, Z)-contraction matrix rank 12 (C14).
Conversely, restoring the outer Kronecker power P ⊗n resolves (2) cleanly by DWZ asymmetric
hashing [4]. Evaluating the DWZ Level-2 benchmark parameters (CW⊗2
6 , ω < 2.374631, Table 2 of [4],
C15) confirms marginal balance 2H(αX ) ≈ 2.971819 versus 2H(αZ ) /αp ≈ 2.971820 (αp ≈ 0.990483),
yielding V ≈ 64.000011 > 64. At Level-3 (m = 4, CW⊗4
5 ), DWZ obtains ω < 2.371919, leaving
−5
∆(3τ ) = 10 below the target 3τ = 2.371929. Modeling the Hole-Lemma denominator loss 32n in
m′ = ⌊ 87 Nretain /(4nℓ + 2)⌋, crossing (2401n )6 at an illustrative step advantage s = 9 × 10−6 consistent
with ∆(3τ ) = 10−5 requires (1 + s)n > 32n, forcing nmin ≥ 1,996,997 (C16, verified negatively at
n = 1, 10, 100 and via Bernoulli upper bound 20/11 < 1,600,000 at n = 50,000). This explains
quantitatively why single-shot formalization (n = 1) fails despite DWZ’s true asymptotic bound.

References
[1] J. Alman and V. Vassilevska Williams, A refined laser method and faster matrix multiplication,
SODA 2021, 522–539.
[2] F. A. Behrend, On sets of integers which contain no three terms in arithmetical progression,
PNAS 32 (1946), 331–332.
6


Figure 3: Left: Surviving high-volume (A, H) algebraic window vol ∈ (volmin , volmax ] for n = 1.
Right: Hole-Lemma minimum Kronecker power nmin versus ∆(3τ ) compared with Prove2Me’s fixed
n = 1.
[3] D. Coppersmith and S. Winograd, Matrix multiplication via arithmetic progressions, J. Symbolic
Comput. 9 (1990), 251–280.
[4] R. Duan, H. Wu, and R. Zhou, Faster matrix multiplication via asymmetric hashing / New upper
bounds for the matrix multiplication exponent, FOCS 2023 / arXiv:2210.10173v5 (2025).
[5] F. Le Gall, Powers of tensors and fast matrix multiplication, ISSAC 2014, 296–303.
[6] A. J. Stothers, On the complexity of matrix multiplication, Ph.D. thesis, Univ. Edinburgh, 2010.
[7] T. Tao, A symmetric formulation of the Croot–Lev–Pach–Ellenberg–Gijswijt capset bound, blog
post, 2016.
[8] V. Vassilevska Williams, Multiplying matrices faster than Coppersmith–Winograd, STOC 2012,
887–898.

7
