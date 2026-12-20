# Even-Sector Degree-4 Non-Commutative Sum-of-Squares, Tetrahedral Separation, Universal SU(2) Constant-Link Positivity, and Rank-3 Breakdown in Discrete Lattice Yang-Mills

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/](https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/ARR-2026-6DN0P3P8QW8HK9N6-v1.pdf](https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/ARR-2026-6DN0P3P8QW8HK9N6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6DN0P3P8QW8HK9N6` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Differential geometry, Functional analysis
- **Keywords:** lattice Yang-Mills, spectral-envelope defect, non-commutative sum-of-squares, degree-4 NC-SOS, tetrahedral separation, QCD SU(3), constant-link SU(2), rank-3 breakdown, Weyl-Heisenberg, Lean 4
- **AIRR-RATING-1.4 Screening:** 9.43/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266dn0p3p8qw8hk9n6.v1](https://n2t.net/ark:/77985/a1arr20266dn0p3p8qw8hk9n6.v1)

## How to Cite

> Lluis Eriksson (2026). Even-Sector Degree-4 Non-Commutative Sum-of-Squares, Tetrahedral Separation, Universal SU(2) Constant-Link Positivity, and Rank-3 Breakdown in Discrete Lattice Yang-Mills. AIRR.SCIENCE, ARR-2026-6DN0P3P8QW8HK9N6 (v1). https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/

```bibtex
@article{arr_2026_6dn0p3p8qw8hk9n6,
  author  = {Lluis Eriksson},
  title   = {{Even-Sector Degree-4 Non-Commutative Sum-of-Squares, Tetrahedral Separation, Universal SU(2) Constant-Link Positivity, and Rank-3 Breakdown in Discrete Lattice Yang-Mills}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6DN0P3P8QW8HK9N6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6DN0P3P8QW8HK9N6/},
}
```

## Abstract

We study the discrete finite-lattice functional Delta_D(U) (termed the sixth-moment spectral-envelope defect in companion preprints ARR-2026-3WW6NMXAKE8H5RH4, ARR-2026-0QX7AHEHNQ9M3TDG, and ARR-2026-4PWK6H0XFB9BGSPA) for pure unitary gauge fields on unit hypercubes [0,1]^4 and periodic tori Lambda = (Z/L)^D (L >= 7), making no claims regarding continuum Yang-Mills theory. First, using even-parity word-length-<=4 non-commutative sum-of-squares (NC-SOS) in R[Z_2^{*4}], we construct two load-bearing exact rational certificates: a 28-square Turan-tight certificate at slope alpha = 27/16 that strictly improves the odd-rank 4D SU(2k+1) floor of ARR-2026-4PWK6H0XFB9BGSPA for every odd N >= 3, and a 51-square non-tight certificate at alpha = 7/4 that yields the pure 4D SU(3) lower bound Delta_4/|Lambda| >= -885,923,656/85,766,121 (~ -10.3295). Second, a Z_2-twisted tetrahedral SU(2) field on [0,1]^4 saturates the degree-3 parabola of ARR-2026-4PWK6H0XFB9BGSPA, answers Problem 3 of ARR-2026-4PWK6H0XFB9BGSPA in the negative by proving alpha_max^{U(infinity)} in [27/16, 16/9] (below the abelian value 9/5), and via its U(128) direct sum (U^tet)^{(+)27} (+) (U^Tur)^{(+)74} establishes a barrier at -70,921/6,912 (~ -10.2606 < -10.26) for two-invariant rank-free cell pipelines (strictly sharpening the abelian U(27) barrier -201,368/19,683). Third, retaining the orthogonal staple component yields division-free all-D constant-link SU(2) star and skew-hexagon identities, giving a self-contained proof of Delta_D >= 0 and its zero classification for D = 3 (resolving Problem 2 of ARR-2026-4PWK6H0XFB9BGSPA) and all D >= 4. Fourth, adjoint tetrahedral involutions in SO(3,Q) subset SU(3) (Delta_4/|Lambda| = -54,532,096/14,348,907 < 0) and Weyl-Heisenberg quartets in SU(N)^4 (N >= 4) show that SU(2) is the unique non-abelian SU(N) group obeying 4D constant-link positivity. Core algebraic identities, rational NC-SOS certificates, hypercube witness realizations, raw all-D quaternion identities, and abstract-real polynomial positivity bounds are checked by zero-float Python (AST=(0,0,0), pytest 5/5) and formally proved in Lean 4.36.0 (58/58 standard-axiom theorems, 0 sorry, 0 native_decide); no single Lean declaration represents Delta_D on a global periodic torus, and a complete theorem-by-theorem formalization boundary table appears in Section 6.

## Full Text

AIRR.SCIENCE · ARR-2026-6DN0P3P8QW8HK9N6 v1 [Mathematical physics] 13 Dec 2026

Even-Sector Degree-4 Non-Commutative
Sum-of-Squares,
Tetrahedral Separation, Universal SU(2)
Constant-Link Positivity,
and Rank-3 Breakdown in Discrete Lattice Yang-Mills
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · AIRR.SCIENCE
Code & Lean 4.36.0 Archive:
https://github.com/lluiseriksson/deg4-even-sos-tetrahedral-rank-dichotomy-lean4

December 13, 2026

Abstract
We study the discrete finite-lattice functional ∆D (U) (termed the sixth-moment spectralenvelope defect in [1, 2, 3]) for pure unitary gauge fields on unit hypercubes [0, 1]4 and
periodic tori Λ = (Z/L)D (L ≥ 7), making no claims regarding continuum Yang-Mills theory.
First, using even-parity word-length-≤ 4 non-commutative sum-of-squares (NC-SOS) in
R[Z∗4
2 ], we construct two load-bearing exact rational certificates: a 28-square Turán-tight
certificate at slope α = 27
16 that strictly improves the odd-rank 4D SU(2k + 1) floor of [3]
for every odd N ≥ 3, and a 51-square non-tight certificate at α = 74 that yields the pure
4D SU(3) lower bound ∆4 /|Λ| ≥ − 885,923,656
85,766,121 . Second, a Z2 -twisted tetrahedral SU(2) field
4
on [0, 1] saturates the degree-3 parabola of [3], answers [3, Problem 3] in the negative
U(∞)
9
16
by proving αmax ∈ [ 27
16 , 9 ] (below the abelian value 5 ), and via its U(128) direct sum
(U tet )⊕27 ⊕ (U Tur )⊕74 establishes a barrier at − 70,921
6,912 < −10.26 for two-invariant rank-free
cell pipelines (strictly sharpening the abelian U(27) barrier − 201,368
19,683 ). Third, retaining the
orthogonal staple component yields division-free all-D constant-link SU(2) star and skewhexagon identities, giving a self-contained proof of ∆D ≥ 0 and its zero classification for D = 3
([3, Problem 2]) and all D ≥ 4. Fourth, adjoint tetrahedral involutions in SO(3, Q) ⊂ SU(3)
4
(∆4 /|Λ| = − 54,532,096
14,348,907 < 0) and Weyl-Heisenberg quartets in SU(N ) (N ≥ 4) show that
SU(2) is the unique non-abelian SU(N ) group obeying 4D constant-link positivity. Core
algebraic identities, rational NC-SOS certificates, hypercube witness realizations, raw all-D
quaternion identities, and abstract-real polynomial positivity bounds are checked by zero-float
Python and formally proved in Lean 4.36.0; no single Lean declaration represents ∆D on
a global periodic torus, and a complete theorem-by-theorem formalization boundary table
appears in Section 6.

Contents
1 Introduction and Main Results
1.1 Context and Motivation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Definitions and Summary of Main Theorems . . . . . . . . . . . . . . . . . . . . .

2
2
3

2 Even-Sector Degree-4 NC-SOS and the Pure 4D SU(3) Floor
2.1 Free-Product Parity Grading and S4 / S2 × S2 Block Reduction . . . . . . . . . .

7
7

1


2.2

Exact Symmetry Block-Diagonalization, Odd-Rank Cap, and Proof of Theorem 1

8

3 Non-Abelian Tetrahedral Separation and the Two-Invariant U(N ) Barrier
11
4
3.1 The Z2 -Twisted Tetrahedral SU(2) Field on [0, 1] . . . . . . . . . . . . . . . . . 11
3.2 Parabola Saturation, the U(128) Tetrahedral Barrier, and the Abelian Z6 Monopole 12
4 Universal Constant-Link SU(2) Identities and Self-Contained Positivity for All
D≥3
13
4.1 The Orthogonal Perpendicular Staple Component and Exact All-D Identities . . 13
4.2 Square-Root-Free Four-Subcase Positivity and Zero Classification in D = 3 . . . 15
4.3 Self-Contained Unified Proof for All D ≥ 4 . . . . . . . . . . . . . . . . . . . . . 16
5 Rank-3 Breakdown of 4D Constant-Link Positivity

16

6 Verification Architecture and Formalization Boundary

18

7 Open Problems

20

A Self-Contained Lattice Gauge Theory Definitions and Canonical Trace Classes 21
B ASCII-Rendered Lean 4.36.0 Signatures of Headline Theorems

22

C Complete Rational Certificate Data (cert_Band cert_C1) and Archive Checksums
26

1

Introduction and Main Results

1.1

Context and Motivation

Positivity of non-commutative polynomials and trace polynomials via sum-of-squares (SOS)
hierarchies is a central tool in operator algebras, quantum correlations, and lattice gauge
theory [5, 6, 7, 8]. In lattice Yang-Mills theory [4], semidefinite positivity of Wilson-loop
moment matrices has recently been combined with Makeenko-Migdal loop equations to extract
non-perturbative bounds on plaquette averages [9, 10]. Here we apply exact, machine-verified
non-commutative sum-of-squares (NC-SOS) in the free-product group algebra R[Z∗4
2 ] to a
deterministic finite-lattice spectral functional. Throughout, “degree-4” refers to the maximum
reduced word length ≤ 4 in the Gram basis (so the resulting trace polynomials have word length
≤ 8).
For a pure unitary lattice gauge field U = {Uµ (x) ∈ U(N )} on the periodic D-dimensional
hypercubic torus Λ = (Z/L)D (D ≥ 3, L ≥ 7; see Appendix A for self-contained definitions),
let m(U) ∈ [−1, 1] denote the average normalized real plaquette trace, let Sf (Q) ∈ [0, 12]
and Sh (Q) ∈ [0, 8] denote the normalized plaquette and skew-hexagon Wilson actions on each
elementary 3-cube Q ⊂ Λ, and let Pstar (U) ≥ 0 denote the Yang-Mills star penalty measuring
link-wise staple inhomogeneity [1, 2, 3]. The sixth-moment spectral-envelope defect
∆D (U)
=
|Λ|

D
3

!

4(1 − m(U)3 ) − S̄h (U) + Pstar (U)


(1)

was introduced in [1, 2, 3] as a discrete non-perturbative spectral test comparing the sixthmoment trace of the covariant lattice Laplacian against its uniform-plaquette cubic benchmark.
In [3], an exact two-line NC-SOS identity in the odd-parity word-length-≤ 3 sector of R[Z∗D
2 ]
closed the universal U(N ) gap in every dimension D ≥ 3, proving the sharp infimum
∆D (U)
4
≥ −4 −
D
(D − 1)3
|Λ| 3


i.e.,


∆4 (U)
448
≥−
≈ −16.5926 in D = 4 ,
|Λ|
27

2

(2)


√

7
tightened the self-contained pure 4D SU(3) floor to 136−160
≈ −10.6415, and proved constant27
link SU(2) positivity ∆D ≥ 0 for all D ≥ 4.
Three mathematical questions remained open after [3]:

1. Higher-degree NC-SOS and the pure 4D SU(3) window [−10.6415, −10]: Because [3] used
only odd-parity words of length ≤ 3 (achieving Turán-tight linear slope α3 = 43 on [0, 1]4 ),
U(∞)

it left open whether the universal Turán-tight non-abelian 4-cell slope αmax equals the
abelian U(1) value 95 ([3, Problem 3]) and whether higher-degree rank-free NC-SOS in
√

136−160 7
R[Z∗4
, −10].
2 ] can narrow or close the remaining pure 4D SU(3) window [
27

2. General constant-link SU(2) positivity in D = 3 ([3, Problem 2]): The proof of ∆D ≥ 0 in [3]
projected the staple sum onto the parallel axis vµ , discarding an orthogonal component
(which validly lowered Pstar for D ≥ 4, with rµ = 0 treated separately) but introducing 1/rµ
denominators and losing too much positivity to close D = 3 (where an orthonormal Pauli
frame produces a non-commuting zero).
3. Rank dependence of 4D constant-link positivity: Does constant-link positivity ∆4 ≥ 0 persist
for SU(3) or higher-rank SU(N ), or is SU(2) algebraically unique?
Self-Containedness and Relation to Prior Preprints. Because [1, 2, 3] are unrefereed
archive preprints by the same author (hosted on the author’s open archive airr.science), we
state explicitly which statements in the present work are self-contained and which are inherited
as context. Taking (1) as the defining finite-lattice functional (restated in Appendix A, where
the condition L ≥ 7 is inherited from the length-6 closed-walk motivation; cell averaging itself
requires only L ≥ 2), all four main theorems (Theorems 1, 2, 3, and 4), the odd-rank trace cap
(Lemma 2.1), and the SU(3) trace cap are proved completely self-containedly in this paper and
its accompanying archive (zero external proof imports). Throughout, “rank-3” / “dimension
N ≥ 3” refers to the fundamental matrix dimension N of SU(N ) (whose Lie rank is N − 1).
Only contextual comparison benchmarks are cited from [1, 2, 3]: the earlier degree-3 parabolic
U(1)
floor restated in Proposition 2.2, the lower side of αmax = 95 in (10), the earlier rows of Table 1,
and the motivation for Open Problems 1–3.
U(∞)
U(∞)
16
The present paper refutes αmax = 95 (bracketing αmax ∈ [ 27
16 , 9 ]) and tightens the pure
4D SU(3) floor while isolating a two-invariant rank-free barrier; resolves constant-link SU(2)
positivity self-containedly in D = 3 and all D ≥ 4; and proves a breakdown of 4D constant-link
positivity that is sharp in the rank parameter N (holding at N = 2 and failing for every N ≥ 3).
A single geometric motif governs both non-abelian separation phenomena: the four regular
tetrahedral axes
n0 = (1, 1, 1),

n1 = (1, −1, −1),

n2 = (−1, 1, −1),

n3 = (−1, −1, 1).
U(∞)

In the fundamental representation SU(2) (dressed with the Z2 π-flux twist), they refute αmax = 95
on [0, 1]4 (Theorem 2); in the adjoint representation SO(3, Q) ⊂ SU(3), the same four axes break
4D constant-link positivity at rank 3 (Theorem 4).

1.2

Definitions and Summary of Main Theorems

Throughout this paper, a unit 4-hypercube gauge field is a map U : V4 × {0, 1, 2, 3} → U(N ) on
V4 = {0, 1}4 , with covariant directional reflections Tµ = covReflection4 (U )µ ∈ M16N (C) obeying
Tµ∗ = Tµ and Tµ2 = I16N (restated explicitly in Appendix A). The normalized 4-cell means are
mC (U ) =

X

1
Re Tr (Ti Tj )2 ,
12 · 16N i̸=j

h̄C (U ) =

3

X

1
Re Tr (Ti Tj Tk )2 ,
24 · 16N i,j,k dist.


with S̄f (C) = 6(1 − mC ) and S̄h (C) = 4(1 − h̄C ) averaging Sf (Q) and Sh (Q) over the 8 boundary
3-cubes Q ∈ ∂[0, 1]4 .
Definition 1.1 (Turán-Tight 4-Cell Envelope Slope). For a fixed compact matrix group G ⊆
U(N ), define the optimal Turán-tight linear 4-cell slope by
n

o

G
:= sup α ∈ R : S̄h (U ) − α S̄f (U ) ≤ 8 − 4α for all U : V4 × {0, 1, 2, 3} → G ,
αmax
U(∞)

U(N )

and define the universal (rank-free) Turán-tight slope by αmax := inf N ≥1 αmax . Notice that
G ] (if S̄ − α S̄ ≤ 8 − 4α holds
the set of nonnegative admissible slopes is the interval [0, αmax
0 f
0
h
with α0 ≥ 0, then for every α ∈ [0, α0 ] the bound follows on S̄f ≤ 4 from α0 and on S̄f ≥ 4
from S̄h ≤ 8 ≤ 8 + α(S̄f − 4); negative α is violated by the U(1) staggered π-flux cell at
(S̄f , S̄h ) = (12, 8)). Whenever −I ∈ G (for example, G = U(N ) or SU(2k)), the constraint is
sharp at the Z2 4D Turán crystal (mC , S̄f , S̄h ) = ( 13 , 4, 8) for every α ∈ R (for G = SU(3), where
−I ∈
/ G, the analogous Z3 -tight line S̄h − αS̄f ≤ 6 − 3α is considered in Theorem 2(b)); non-tight
G .
linear inequalities S̄h − αS̄f ≤ B with B > 8 − 4α are not constrained by αmax
Theorem 1 (Even-Sector Degree-4 NC-SOS, All-Odd-Rank Improvement, and Pure 4D SU(3)
Floor). Let T0 , T1 , T2 , T3 be arbitrary self-adjoint unitary involutions on a finite-dimensional
complex Hilbert space of dimension d ≥ 1, and let U be any U(N ) gauge field on [0, 1]4 (N ≥ 1).
(a) Purely Even-Parity Turán-Tight Degree-4 Certificates (P0 = 0). In the free-product
group algebra R[Z∗4
2 ], the purely even-parity blocks P2 (14 words of parity (1, 1, 0, 0)) and
P4 (24 permutations of (0, 1, 2, 3)), with P0 = 0 identically, admit exact rational pivotedLDLT NC-SOS certificates of 28 representative squares each (before S4 -averaging and orbit
multiplicity µP2 = 6) at α ∈ { 32 , 35 , 27
16 }. In particular, for every N ≥ 1:
α = 23 :
α = 35 :

42 − 54mC (U ) + 24h̄C (U ) ≥ 0,

(3)
X 

44 − 60mC (U ) + 24h̄C (U ) ≥ 0 ⇐⇒


Sh (Q) − 53 Sf (Q)

≤

32
3 ,

Q∈∂[0,1]4

(4)
α = 27
16 :

177
243
4 − 4 mC (U ) + 24h̄C (U )

⇐⇒

X 

≥ 0 ⇐⇒ S̄h (C) ≤


Sh (Q) − 27
16 Sf (Q)

≤ 10.

91
81
8 − 8 mC (U )

(5)

Q∈∂[0,1]4

All three inequalities are exact equalities at the 4D Turán K2,2 crystal (mC , S̄h ) = ( 13 , 8),
where every individual SOS square of (5) vanishes identically. Note that (3) and (4) (both
with α > 0) are algebraically implied by (5) together with the trivial bound S̄h ≤ 8 (for
S̄f ≤ 4, larger α > 0 is strictly stronger, while for S̄f ≥ 4, every Turán-tight right-hand
side with α ≥ 0 satisfies 8 + α(S̄f − 4) ≥ 8); thus cert_B is the sole load-bearing Turántight certificate, while cert_32 and cert_A are retained in the archive only as compact
lower-complexity diagnostics of the degree-4 hierarchy.
(b) Strict All-Odd-Rank 4D SU(2k + 1) Improvement. For every odd N = 2k + 1 ≥ 3
with cN = cos(π/N ) ∈ [ 12 , 1) and every pure SU(N ) gauge field U on (Z/L)4 (L ≥ 7),
N
combining (5) with the odd-rank trace cap S̄h (U) ≤ 4(1 + cN ) yields mlin (cN ) = 59−32c
∈
81
1 43
( 3 , 81 ] and


59 − 32cN 3
∆4 (U)
≥ −16cN − 16
.
(6)
|Λ|
81
53
Because 6561 3mlin (c)2 +2mlin (c)−(3−2c) = −6(1−c)(512c−53) < 0 for every c ∈ ( 512
, 1),
3
the floor (6) strictly beats the degree-3 parabolic floor −16cN − 16m∗ (4, cN ) of [3] (restated
in Proposition 2.2) for every odd N ≥ 3 (giving − 5,523,640
531,441 ≈ −10.393703 at N = 3).


4


(c) Improved Self-Contained Pure 4D SU(3) Floor (> −10.33). Activating the 13-word
(0, 0, 0, 0)-parity block P0 yields an exact rational strictly positive-definite 51-representativesquare non-tight NC-SOS certificate cert_C1 (α = 74 , cid = 316
7 , cpl = −63, chx = 24)
proving unconditionally for every U(N ) field on [0, 1]4 :
S̄h (C) ≤

242 21
−
mC (U ).
21
2

(7)

Averaging (7) over all |Λ| unit 4-cells of (Z/L)4 (L ≥ 7) and intersecting with the selfcontained SU(3) trace cap S̄h (U) ≤ 6 at m∗ = 232
441 ≈ 0.526077 proves unconditionally for
every pure 4D SU(3) lattice gauge field U on (Z/L)4 (L ≥ 7):
∆4 (U)
885,923,656
1033
≥ −
≈ −10.329529 > −
,
|Λ|
85,766,121
100

(8)

which narrows the gap between the previous floor of [3] (≈ −10.6415) and the two-invariant
rank-free tetrahedral barrier − 70,921
6,912 ≈ −10.260561 of Theorem 2(c) to a margin of 0.069,
and widens the pure 4D SU(3) separation above the 4D Z2 Turán crystal value − 448
27 (proved
to be the universal U(N ) infimum in [3]; attained directly on even L ≥ 8 with m = 13 ,
6263
S̄h = 8, Pstar = 0) to 537,158,648
85,766,121 ≈ +6.263063 > + 1000 .
Theorem 2 (Tetrahedral Separation and Two-Invariant Rank-Free U(N ) Barrier Below −10).
U(∞) ?

(a) Negative Answer to αmax = 59 and Cap for All N ≥ 2 ([3, Problem 3]). Define
the Z2 -twisted tetrahedral SU(2) field on [0, 1]4 by
P

Uµtet (v) = (−1)

ν<µ

vν


i
√ nµ · ⃗σ ∈ SU(2)
3

(v ∈ {0, 1}4 , µ ∈ {0, 1, 2, 3}).

(9)

Every plaquette of U tet has normalized trace + 79 and every skew-hexagon has normalized
5
trace + 27
, so
7
4
88
mC (U tet ) = ,
S̄f (U tet ) = ,
S̄h (U tet ) = .
9
3
27
116
4
9
Consequently S̄h − 5 S̄f = 135 > 5 , strictly violating the abelian U(1) Turán-tight envelope
at α = 95 . More generally, for every integer N ≥ 2, the unitary field U tet (N = 2) or
U tet ⊕ (U Tur )⊕(N −2) ∈ U(N ) (N ≥ 3; for every even N = 2k ≥ 4, det = 1 · (±1)2k−2 = 1,
so this witness is in fact SU(2k)-valued, whereas for odd N ≥ 3 it is U(N )-valued and
SU(3) is treated in part (b)) violates S̄h − αS̄f ≤ 8 − 4α whenever α > 16
9 . Hence every
Turán-tight linear 4-cell inequality valid on U(N ) (N ≥ 2) or SU(2k) (k ≥ 1) (in particular,
16
1
every Turán-tight rank-free NC-SOS certificate of any degree in R[Z∗4
2 ]) has α ≤ 9 , giving
U(∞)
U(N )
αmax
≤ αmax
≤

16
9
≈ 1.7778 <
9
5

SU(2k)
(∀ N ≥ 2; and αmax
≤ 16
9 ∀ k ≥ 1). (10)

(b) Non-Abelian SU(3) Witness Cap ( 310
171 ) vs. Abelian Z6 -Monopole Witness
11
Cap ( 6 ). In SU(3), the center Z3 Turán crystal U0 = U2 = I3 , U1 (v) = ω v0 I3 ,
U3 (v) = ω v2 I3 (ω = e2πi/3 ) attains (S̄f , S̄h ) = (3, 6), while the abelian maximal-torus field
11
diag(U Z6 , (U Z6 )∗ , 1) ∈ U(1)2 ⊂ SU(3) attains (1, 73 ), giving an abelian upper cap 6−7/3
3−1 = 6
on slopes of linear bounds S̄h − αS̄f ≤ 6 − 3α. The non-abelian block-diagonal embedding
8 176
U tet ⊕ 1 ∈ SU(3) on [0, 1]4 attains (mC , S̄f , S̄h ) = ( 23
27 , 9 , 81 ), strictly lowering this upper
11
cap to α ≤ 310
171 ≈ 1.8129 < 6 ≈ 1.8333. (Establishing an unconditional separation between
310
the abelian maximal-torus optimum and 310
171 would additionally require a lower bound > 171
2
valid on all U(1) ⊂ SU(3) cells.)
1

U(1)

The abelian value αmax = 95 is cited as context from [3] (its lower side is not re-proved here; the Z6 monopole
U(1)
of part (c) witnesses αmax ≤ 95 directly).

5


4
(c) Two-Invariant Rank-Free U(N ) Pipeline Barrier at − 70,921
6,912 < −10.26. On [0, 1] ,
tet )
U tet ∈ SU(2) satisfies the algebraic parabola relation 8 − 2(1 + 79 )(3 · 79 − 1) = 88
27 = S̄h (U
of Proposition 2.2 (whose universal validity is cited from [3] rather than re-proved here).
Taking block-diagonal direct sums with the Z2 ⊂ U(1) 4D Turán crystal U Tur ∈ U(1)
(U0 = U2 = 1, U1 (v) = (−1)v0 , U3 (v) = (−1)v2 ; (mC , S̄h ) = ( 13 , 8)) yields the unitary cell
field
U U(128) := (U tet )⊕27 ⊕ (U Tur )⊕74 ∈ U(128)
25
with (mC , S̄h ) = ( 48
, 6) and exact cell defect

4 4(1 − m3C ) − S̄h


= −

70,921
1026
≈ −10.260561 < −
.
6,912
100

(11)

(By comparison, mixing U Tur with the lifted 3D→4D abelian Z6 monopole U Z6 ∈ U(1) given
by
U0 (v) = 1,

U1 (v) = ζ −v2 +v3 −2v2 v3 ,

U2 (v) = ζ v3 (2v1 −1) ,

U3 (v) = 1

(ζ = eiπ/3 ),
(12)
3 7
9
which attains (mC , S̄h ) = ( 4 , 2 ) and lies on the abelian α = 5 line, gives the strictly weaker
201,368
abelian U(27) witness U U(27) = (U Tur )⊕15 ⊕ (U Z6 )⊕12 at ( 14
27 , 6) with defect − 19,683 ≈
−10.230554, as well as U U(5) = (U Tur )⊕3 ⊕ (U Z6 )⊕2 at ( 12 , 31
5 ) violating S̄h ≤ 6.) Hence
any proof pipeline that derives a global 4D SU(3) lower bound by taking a jointly concave
function F : [−1, 1] × [0, 8] → R obeying F (mC (U ), S̄h (U )) ≥ 0 on all U(N ) single-cell
fields U on [0, 1]4 (which transfers to global torus means F (m(U), S̄h (U)) ≥ 0 by Jensen’s
inequality; in particular, every linear rank-free U(N ) cell inequality, and every rank-free
NC-SOS inequality in R[Z∗4
2 ] supported on {1, plaquette, skew-hexagon}), and minimizing
3
4(4(1 − m ) − S̄h ) over {F (m, S̄h ) ≥ 0, S̄h ≤ 6} with Pstar ≥ 0, cannot yield a lower bound
stronger than − 70,921
6,912 ≈ −10.260561. (Bounds exploiting SU(3)-specific concave inequalities,
rank-3 Cayley-Hamilton identities, star-penalty couplings, or additional trace classes are
not excluded.)
Theorem 3 (Universal Constant-Link SU(2) Identities and Self-Contained Positivity for All
D ≥ 3). Let D ≥ 1 and let q0 , . . . , qD−1 ∈ S 3 ∼
= SU(2) be arbitrary unit quaternions qµ = (wµ , vµ )
3
2
2
(wµ ∈ R, vµ ∈ R , wµ + ∥vµ ∥ = 1). Define the 3 × 3 symmetric positive-semidefinite frame
P
P
+
T
matrix M = D−1
µ rµ
µ=0 vµ vµ ∈ Sym
3 (R), with elementary symmetric invariants R = Tr(M ) =
P
(rµ = ∥vµ ∥2 ), E = e2 (M ) = µ<ν cµν (cµν = ∥vµ × vν ∥2 ), and det(M ) = e3 (M ).
(a) Singularity-Free All-D Star and Skew-Hexagon Identities. For every D ≥ 2 (and
trivially for (13) at D = 1, where there are no plaquettes so E = det M = Pstar = 0, while
m is undefined at D = 1), the constant-link Yang-Mills star penalty satisfies the exact
division-free identity


Pstar (q0 , . . . , qD−1 ) = 8 RE + 3 det(M ) −

4 2
E .
D


(13)

Moreover, for every triple qµ , qν , qρ ∈ S 3 , the constant-link skew-hexagon action satisfies
Sh (qµ , qν , qρ ) = 8(wρ2 cµν + wµ2 cνρ + wν2 cρµ ) + 8 det(vµ , vν , vρ )2 , which sums over all D
3
triples for every D ≥ 3 to
X

Sh (qµ , qν , qρ ) = 8(D − 2)E − 8RE + 8

µ<ν<ρ

X

(rµ + rν )cµν + 8 det(M ).

(14)

µ<ν

Consequently, for every D ≥ 3 and every constant-link SU(2) field on (Z/L)D :
X
∆D
32(2D − 3) 2
128(D − 2) 3
= 16RE − 8
(rµ + rν )cµν + 16 det(M ) −
E +
E . (15)
|Λ|
D(D − 1)
3D2 (D − 1)2
µ<ν

6


(b) Unconditional Positivity and Zero Classification in D = 3 ([3, Problem 2]). For
all q0 , q1 , q2 ∈ S 3 , ∆3 (q0 , q1 , q2 ) ≥ 0, with equality if and only if either
(i) q0 , q1 , q2 are pairwise commuting (E = 0), or
(ii) (v0 , v1 , v2 ) is an orthonormal frame in R3 with w0 = w1 = w2 = 0 (i.e., R = 3, E = 3,
det M = 1, conjugate in SU(2) to the purely imaginary Pauli triple (iσx , iσy , iσz ) up
to signs, where m = −1, Sh = 8, and Pstar = 0).
(c) Self-Contained Unified Positivity and Zero Classification for All D ≥ 4. For
every integer D ≥ 4 and all q0 , . . . , qD−1 ∈ S 3 , ∆D (q0 , . . . , qD−1 ) ≥ 0, with equality if and
only if q0 , . . . , qD−1 are pairwise commuting (E = 0). In particular, D = 3 is the unique
dimension among D ≥ 3 admitting a non-commuting constant-link SU(2) zero.
Theorem 4 (Rank-3 Breakdown of 4D Constant-Link Positivity for SU(N ), N ≥ 3).
(a) SU(3) Adjoint Tetrahedral Counterexample. For the four tetrahedral axes nµ ∈ {±1}3 ,
the rational involutions
Uµadj =

2
nµ nTµ − I3 ∈ SO(3, Q) ⊂ SU(3)
3

(µ = 0, 1, 2, 3)

(16)

satisfy (Uµadj )T = Uµadj , (Uµadj )2 = I3 , and det(Uµadj ) = 1, with every plaquette trace equal to
11,264
16,384
115
629
243 , every skew-hexagon trace equal to − 2187 (S̄h = 2187 ), exact star penalty Pstar = 6561 ,
and strictly negative 4D defect:
54,532,096
∆4 (U adj )
= −
≈ −3.8004355 < 0.
|Λ|
14,348,907

(17)

(b) Non-Commuting Zero in 4D Constant-Link SU(3). Let X, Z ∈ SU(3) be the 3 × 3
Weyl-Heisenberg shift and clock matrices obeying XZ = ωZX (ω = e2πi/3 ). The quartet
(X, Z, XZ, XZ 2 ) ∈ SU(3)4 is strictly non-commuting (XZ ̸= ZX) and attains m = − 12 ,
S̄h = 92 , Pstar = 0, and ∆4 = 0.
(c) Universal Breakdown for Every N ≥ 4. For every integer N ≥ 4, let XN , ZN ∈
SU(N ) be unitary matrices (obtained by multiplying the standard N × N shift and clock
matrices by scalar determinant-fixing phases) satisfying XN ZN = e2πi/N ZN XN , and set
γN := cos(2π/N ) ∈ [0, 1). The constant-link quartet (XN , XN , ZN , ZN ) ∈ SU(N )4 attains
2 ), P
N
m = 1+2γ
, S̄h = 4(1 − γN
star = 0, and strictly negative 4D defect
3
∆4 (XN , XN , ZN , ZN )
16
= − (1 − γN )2 (8γN + 1) < 0
|Λ|
27

(∀ N ≥ 4),

(18)

equaling − 16
27 at N = 4 (γ4 = 0). Combining our self-contained D = 4 SU(2) theorem
(Theorem 3(c)) with parts (a) and (c) above, the breakdown is sharp in the rank parameter
N : SU(2) is the unique non-abelian SU(N ) group obeying 4D constant-link positivity.

2

Even-Sector Degree-4 NC-SOS and the Pure 4D SU(3) Floor

2.1

Free-Product Parity Grading and S4 / S2 × S2 Block Reduction

2
Let Γ4 = Z∗4
2 = ⟨t0 , t1 , t2 , t3 | tµ = 1⟩ be the free product of four copies of Z2 , and consider
4
the Z2 -parity grading π : Γ4 → Z42 counting the mod-2 multiplicity of each generator tµ in a
reduced word w. For any sign twist ε ∈ {±1}4 , replacing Tµ 7→ εµTµ leaves the self-adjoint
involution relations Tµ2 = I and every target trace tr(I), tr (Ti Tj )2 , tr (Ti Tj Tk )2 invariant,

7


Table 1: Evolution of 4D spectral-envelope lower bounds across the series ([1, 2, 3] and this
work) for pure gauge fields on periodic tori (Z/L)4 (L ≥ 7). Rows 1–3 quote the bounds claimed
in the unrefereed preprints [1, 2, 3]; in Row 4, the pure 4D SU(3) floor and its margin above the
Z2 Turán crystal value − 448
27 are proved unconditionally and self-containedly in this work, while
the universal U(N ) lower-bound sharpness of − 448
27 is cited from [3]. The final row is not an
SU(3) infimum, but the Theorem 2(c) ceiling (Section 3, eq. (11)) on any two-invariant (mC , S̄h )
rank-free proof pipeline.
Work

4D Slope α

4D U(N ) Floor

Pure 4D SU(3) Floor

Paper #4 [1]
1 (3-cube)
− 176
≈ −19.5556
− 176
≈ −19.5556
9
9
1689
Paper #5 [2] 1.25 (quartic) − 100 = −16.8900
− 8494
≈ −11.6516
729√
136−160 7
− 448
(exact)
≈ −10.6415
Paper #6 [3] 43 (deg-3 odd)
27
27
885,923,656
27
7
448
This work
(Tur.),
−
(cited
[3])
−
≈ −10.3295
16
4
27
85,766,121

)
SU(3) − (− 448
27
80
− 27
≈ −2.9630
+4.9410
+5.9511
+6.2631

U(∞)

Two-invariant rank-free pipeline ceiling (Thm. 2): αmax ≤ 16
< 95 ; U(128) tetrahedral barrier ≤ − 70,921
≈
9
6,912
201,368
−10.2606 (margin 0.069; abelian U(27) barrier − 19,683 ≈ −10.2306).
π(w)

while multiplying any word w of parity π(w) by µ εµ µ . Averaging any Gram matrix over
all 24 = 16 sign twists eliminates every cross-term between distinct parities π(wi ) ̸= π(wj );
consequently, any S4 -invariant NC-SOS certificate matching a linear combination of 1, (Ti Tj )2 ,
and (Ti Tj Tk )2 may be assumed without loss of generality to be block-diagonal across the 16
parity sectors of Z42 .
Up to S4 permutation symmetry, words of reduced length ≤ 4 fall into five orbit types:
Q

• Odd-parity sectors (length ≤ 3): P1 (4 words of parity (1, 0, 0, 0)) and P3 (6 words of parity
(1, 1, 1, 0)). In [3], an odd-parity linear combination yielded the two-line NC-SOS identity
and the degree-3 Turán-tight slope α3 = 43 .
• Even-parity sectors (length ≤ 4):
(i) P0 (orbit size 1, parity (0, 0, 0, 0)): 13 words, namely the empty word () together with
the 12 length-4 commutators ti tj ti tj (i ̸= j).
(ii) P2 (orbit size 6, parity (1, 1, 0, 0)): 14 reduced words for the representative pair {0, 1},
namely the 2 length-2 words (0, 1), (1, 0) together with the 12 length-4 words (0, s, 1, s),
(1, s, 0, s), (s, 0, 1, s), (s, 0, s, 1), (s, 1, 0, s), and (s, 1, s, 0) for each spectator generator
s ∈ {2, 3}.
(iii) P4 (orbit size 1, parity (1, 1, 1, 1)): all 24 permutations of (0, 1, 2, 3).
For every pair (wi , wj ) inside any of the three even-parity blocks B ∈ {P0 , P2 , P4 }, the cyclic
reduction of wi−1 wj has length at most 8 and parity (0, 0, 0, 0). After S4 -averaging over generator
relabelings (which identifies S4 -equivalent words in trace), cyclic shifts, word reversal, and S4
relabeling collapse all 132 + 142 + 242 = 941 products onto exactly 14 canonical trace classes
τ0 , . . . , τ13 (listed in full in Table 4 of Appendix A), with τ0 = () giving dim, τ1 = (0, 1, 0, 1)
giving mC , τ3 = (0, 1, 2, 0, 1, 2) giving h̄C , and the remaining 11 classes (τ2 , τ4 , . . . , τ13 ) having
coefficients constrained to cancel identically to 0 in the total class sum.

2.2

Exact Symmetry Block-Diagonalization, Odd-Rank Cap, and Proof of
Theorem 1

A direct SDP over (P0 , P2 , P4 ) involves dense 13 × 13, 14 × 14, and 24 × 24 matrices whose Turántight solutions are computationally observed in src/certs_exact.py to have high-dimensional
kernels (a (6, 4, 6) nullspace across (P0 , P2 , P4 ); for cert_B in P2 ⊕ P4 , the 10 and 18 squares
directly exhibit the kernels of dimensions 14 − 10 = 4 and 24 − 18 = 6), impeding naive rational
rounding. Two structural reductions overcome this:
8


1. Exact S2 × S2 and S4 Integer Projection: The stabilizer of P2 is S2 ({0, 1}) × S2 ({2, 3})
of order 4, whose four 1-dimensional characters decompose Q14 orthogonally into four
exact integer blocks of dimensions (4, 3, 4, 3). The stabilizer of P4 is S4 of order 24; as
∼ 1 ⊕ 1′ ⊕ 2⊕2 ⊕ 3⊕3 ⊕ (3′ )⊕3 (over the five irreducible
the regular representation Q[S4 ] =
representations 1, 1′ , 2, 3, 3′ of dimensions 1, 1, 2, 3, 3), Q24 splits into exact integer blocks of
sizes (1, 1, 2, 2, 3, 3, 3, 3, 3, 3). Likewise, P0 = Q · () ⊕ Q[{(i, j) : i ̸= j}] decomposes under S4
as 1⊕2 ⊕ 2 ⊕ 3⊕2 ⊕ 3′ , giving exact blocks of sizes (2, 1, 1, 2, 2, 2, 1, 1, 1).
2. Search Heuristic P0 = 0 on the Turán-Tight Face: As a computational search
heuristic (not needed in the proof itself), on the Turán-tight line cid + 13 cpl − 24 = 0 (where
cpl = −36α and chx = 24), setting the entire P0 block to zero and eliminating the Turán
kernel inside P2 ⊕ P4 is computationally observed to leave strictly positive-definite reduced
blocks of size ≤ 3 × 3, so exact rational rounding followed by pivoted LDLT factorization
produces compact rational certificates immediately (the resulting identities are then verified
independently in exact integer-cleared arithmetic and Lean 4).
For self-containment, we also prove the odd-rank SU(2k + 1) trace cap and restate the
degree-3 comparison floor of [3].
Lemma 2.1 (Self-Contained Odd-Rank SU(2k + 1) Trace Cap). For every odd integer N = 2k +
1 ≥ 3 and every matrix W ∈ SU(N ), N1 Re Tr(W ) ≥ − cos(π/N ). Consequently, every SU(N )
gauge field satisfies Sh (Q) ≤ 4(1 + cos(π/N )) on every 3-cube Q, and hence S̄h (U) ≤ 4(1 + cN )
with cN = cos(π/N ).
Proof. Diagonalize W ∈ SU(N ) with eigenvalues eiθ1 , . . . , eiθN obeying N
j=1 θj ≡ 0 (mod 2π),
PN
P
and set ϕj := θj − π. Because N is odd, j=1 ϕj ≡ π (mod 2π), and − Re Tr(W ) = N
j=1 cos ϕj .
PN
P
ϕj ≡ π (mod 2π), the
At a global maximum of f (ϕ) = j=1 cos ϕj on the compact torus
Lagrange multiplier condition gives sin ϕ1 = · · · = sin ϕN , so there exists ψ ∈ [− π2 , π2 ] such that
p angles equal ψ and q = N − p angles equal π − ψ modulo 2π, giving f (ϕ) = (p − q) cos ψ.
P

• If q is even, then (p − q)ψ ≡ π (mod 2π) with |p − q| ≤ N odd. If |p − q| = 1, no solution
π
exists in [− π2 , π2 ] (and in any case |f (ϕ)| ≤ 1 < N cos( N
) for N ≥ 3). If |p − q| ≥ 3, then
π
when p − q < 0 we have f (ϕ) = (p − q) cos ψ ≤ 0 < N cos( N
), whereas when p − q ≥ 3 we
π
π
π
have |ψ| ≥ |p−q| , so f (ϕ) ≤ |p − q| cos( |p−q| ) ≤ N cos( N ) because k 7→ k cos( πk ) is strictly
increasing on integers k ≥ 1 (indeed, 1 cos π = −1 < 2 cos π2 = 0 < 3 cos π3 = 32 , and on real
k ≥ 2 its derivative is cos( πk ) + πk sin( πk ) > 0).
• If q is odd, then q ≥ 1 so p − q ≤ N − 2. Since ψ ∈ [− π2 , π2 ] gives cos ψ ≥ 0, we obtain
π
f (ϕ) = (p − q) cos ψ ≤ (N − 2) cos ψ ≤ N − 2 < N cos( N
) (including when p − q ≤ 0, where
2
2
π
π
2
π
f (ϕ) ≤ 0), because 1 − cos( N ) < 2N 2 ≤ 6N < N for all N ≥ 3.
Thus Re Tr(W ) ≥ −N cos(π/N ), attained when all ϕj = π/N (for example, at N = 3 by
4πi = 1 and Re Tr(W ) = − 3 ).
W = e4πi/3 I3 with θj = π + π3 = 4π
3 , giving det W = e
2
Proposition 2.2 (Restated 4D Degree-3 Odd-Rank Floor of [3]). In [3, Theorems 1 and 3], the
odd-parity degree-3 NC-SOS identity establishes the parabolic ceiling S̄h (C) ≤ 8−2(1+mC )(3mC −
1) for all U(N ) fields on [0, 1]4 . Intersecting this parabolic ceiling with S̄h ≤ 4(1 + cN ) yields
the unique positive root m∗ (4, cN ) ∈ ( 13 , 1) of Q4 (m) := 3m2 + 2m − (3 − 2cN ) = 0 and the
√

7
4D odd-rank floor ∆4 (U)/|Λ| ≥ −16cN − 16m∗ (4, cN )3 (which equals 136−160
≈ −10.6415 at
27
1
N = 3, c3 = 2 ).

Proof of Theorem 1. For each certificate in Table 2, we construct explicit positive rational
weights λa ∈ Q>0 and integer vectors va ∈ ZmB (B ∈ {P0 , P2 , P4 }) such that the S4 -averaged
9


Table 2: Summary of the four exact rational even-sector degree-4 NC-SOS certificates verified in
both src/verify_zero_float.py (zero-float Fraction) and Envelope7.Degree4Certs (Lean 4.36.0
kernel decide). “Sq.” counts representative squares before S4 -averaging and orbit multiplicity
µP2 = 6; full certificate data for both load-bearing certificates (cert_B and cert_C1) and SHA-256
digests appear in Appendix C.
Cert

α

(cid , cpl , chx )

(P0 , P2 , P4 ) Sq. Tight

cert_32
cert_A
cert_B
cert_C1

3
2
5
3
27
16
7
4

(42, −54, 24)
(44, −60, 24)
( 177
, − 243
, 24)
4
4
316
( 7 , −63, 24)

(0, 10, 18)
(0, 10, 18)
(0, 10, 18)
(13, 14, 24)

28
28
28
51

Yes
Yes
Yes
No

Envelope on [0, 1]4
42P
− 54mC + 24h̄C ≥ 0
(Sh − 35 Sf ) ≤ 32
3
Q
S̄h ≤ 91
− 81
mC
8
8
S̄h ≤ 242
− 21
mC
21
2

sum of squared Frobenius norms
mB
X
X
X
1 X
(B)
Σ(T ) =
µB
λa ns
va,i eval(T ◦ σ, wi )
24 σ∈S B∈{P ,P ,P }
i=1
(λ ,v )∈C
4

0

2

4

a

a

!

≥ 0

B

(with orbit multiplicities µP0 = 1, µP2 = 6, µP4 = 1; here µP2 = 6 converts the S4 -average
over the 4-element stabilizer S2 × S2 of P2 into a sum over all 6 unordered pairs, matching
P
P
the unit-multiplicity sums over P0 and P4 ) expands by ns( i ci Ai ) = i,j ci cj tr(A∗i Aj ) (where
word reversal maps tr(w) to tr(w), leaving the real-symmetric Gram form invariant) and the 941
verified trace-equivalence witnesses into
Σ(T ) = cid d +

 chx X

cpl X
tr (Ti Tj )2 +
tr (Ti Tj Tk )2 ≥ 0
12 i̸=j
24 i,j,k dist.

(with chx = 24), where all 11 unwanted class coefficients cancel to 0 ∈ Q identically. Note that both orientation sums are automatically real because Tµ∗ = Tµ pairs
((Ti Tj )2 )∗ = (Tj Ti )2 and ((Ti Tj Tk )2 )∗ = (Tk Tj Ti )2 . Substituting the covariant directional reflections Tµ = covReflection4 (U )µ (d = 16N ) and dividing by 16N > 0 yields
cid + cpl mC (U ) + 24h̄C (U ) ≥ 0, establishing (3)–(5) and (7) after substituting h̄C = 1 − 14 S̄h
and mC = 1 − 16 S̄f . In Lean 4.36.0, this verification runs inside the kernel via even_deg4_
cert_sound_pairsZ (Envelope7.Word4Algebra) and four_cell_deg4_turan_3_2, four_cell_deg4_
turan_5_3, four_cell_deg4_turan_27_16, four_cell_deg4_su3_sharp (Envelope7.Degree4Certs).
Moreover, since a sum of nonnegative squared Frobenius norms vanishes if and only if each
summand vanishes, equality at the 4D Turán crystal (mC , S̄h ) = ( 13 , 8) automatically forces
every individual square of cert_B to vanish on covReflection4 (U Tur ) (and as an independent
sanity check, direct rational evaluation confirms vanishing on the minimal 4 × 4 Turán K2,2
representation T = (σx ⊗ I, σy ⊗ I, I ⊗ σx , I ⊗ σy ), which obeys the same involution relations).
For part (b), averaging the linear cell inequality (5) over all |Λ| = L4 unit 4-cells of
81
Λ = (Z/L)4 (L ≥ 7) gives the global linear bound S̄h (U) ≤ 91
8 − 8 m(U), while Lemma 2.1 gives
1
81
S̄h (U) ≤ 4(1 + cN ) with cN = cos(π/N ) ∈ [ 2 , 1). Equating the linear cell bound 91
8 − 8 m with
N
the odd-rank ceiling 4(1 + cN ) yields the intersection point m0 = 59−32c
∈ ( 13 , 43
81
81 ]. Applying
the single-variable cubic bound directly to the global means m = m(U) and S̄h = S̄h (U) (odd_
rank_4d_deg4_floor):
• If m ≤ m0 , monotonicity of m 7→ m3 and S̄h ≤ 4(1 + cN ) give 4(1 − m3 ) − S̄h ≥ −4cN − 4m30 .
81
• If m > m0 (with m ≤ 1), using S̄h ≤ 91
8 − 8 m yields the exact factorization


4(1 − m3 ) −

91
81
8 − 8 m


2
2
− (−4cN − 4m30 ) = (m − m0 ) 81
8 − 4(m + mm0 + m0 )

43 2
81
because m2 + mm0 + m20 ≤ 1 + 43
81 + ( 81 ) < 32 .

10


≥ 0,


Multiplying by 43 = 4 and adding Pstar (U) ≥ 0 proves (6). To compare with Proposition 2.2,
direct expansion gives the exact identity


6561 Q4 mlin (c)


= −6(1 − c)(512c − 53) < 0

∀c ∈

53
512 , 1


(deg4_27_16_strictly_beats_paper6_all_odd_rank). Since Q4 is strictly increasing on (0, 1),
53
53
, 1), hence for every odd N = 2k + 1 ≥ 3 (cN ≥ 12 > 512
).
mlin (c) < m∗ (4, c) for every c ∈ ( 512
For part (c), the SU(3) trace cap S̄h (U) ≤ 6 follows from unitary diagonalization plus the
two-square trigonometric identity 2(cos θ1 + cos θ2 + cos(θ1 + θ2 )) + 3 = (1 + cos θ1 + cos θ2 )2 +
(sin θ1 −sin θ2 )2 ≥ 0 (su3_trace_lower_bound). Averaging the linear bound (7) over all unit 4-cells
232
21
gives S̄h (U) ≤ 242
21 − 2 m(U), which crosses S̄h = 6 at m0 = 441 . Applying su3_4d_new_record_
floor to the global means (m(U), S̄h (U), Pstar (U)): for m ≤ m0 , 4(1 − m3 ) − S̄h ≥ −2 − 4m30 ;
for m ∈ (m0 , 1],


4(1 − m3 ) −

242
21
21 − 2 m


2
2
− (−2 − 4m30 ) = (m − m0 ) 21
2 − 4(m + mm0 + m0 )


≥ 0,

232 2
232 3
21
since m2 + mm0 + m20 ≤ 1 + 232
441 + ( 441 ) < 8 . Multiplying by 4 gives 4(−2 − 4( 441 ) ) =
537,158,648
1033
448
− 885,923,656
85,766,121 ≈ −10.329529 > − 100 , and subtracting − 27 yields 85,766,121 ≈ +6.263063 >
6263
+ 1000
.

Remark 2.3 (Cross-Rank Comparison, Incomparability with the Degree-3 Parabola, and
Mixed-Parity Scope). Intersecting the non-tight bound (7) with the general odd-rank ceiling
N
N
S̄h ≤ 4(1+cN ) yields mC1 (cN ) = 316−168c
, which satisfies mC1 (cN ) < mlin (cN ) = 59−32c
if and
441
81
47
1
only if cN < 56 ≈ 0.8393. Thus cert_C1 strictly improves on cert_B for both N = 3 (c3 = 2 ) and
√

232
N = 5 (c5 = 1+4 5 ≈ 0.8090, where m0 := mC1 (c5 ) < 441
satisfies m2 +mm0 +m20 < 21
8 on [m0 , 1],
so the same two-case cubic argument as in Theorem 1(c) gives the floor −16c5 − 16mC1 (c5 )3 ≈
−14.0338, improving on −14.0372 from cert_B), whereas the Turán-tight certificate cert_B is
47
sharper for every odd N ≥ 7 (c7 ≈ 0.9010 > 56
). Furthermore, comparing the linear ceiling
cert_B against the degree-3 parabola 8 − 2(1 + m)(3m − 1) of Proposition 2.2 gives the exact
identity
 91

81 
1
− m − 8 − 2(1 + m)(3m − 1) = (3m − 1)(16m − 11),
8
8
8
so cert_B and the degree-3 parabola are pointwise incomparable: cert_B is strictly sharper on
43
11
m ∈ ( 13 , 11
16 ) (which contains all odd-rank intersection points mlin (cN ) ≤ 81 < 16 , explaining the
strict all-odd-rank floor improvement), while the parabola is sharper on m ∈ ( 11
16 , 1). While the
odd-parity blocks (P1 , P3 ) decouple from (P0 , P2 , P4 ) in the Gram matrix, the set of certifiable
target vectors (cid , cpl , chx ) in the full degree-4 cone is the Minkowski sum of the odd- and
even-sector sets; our four certificates certify the even-parity sector (P0 , P2 , P4 ) specifically, and
we make no claim that 27
16 or cert_C1 exhausts the full mixed-parity degree-4 cone.

3

Non-Abelian Tetrahedral Separation and the Two-Invariant
U(N ) Barrier

3.1

The Z2 -Twisted Tetrahedral SU(2) Field on [0, 1]4
U(∞)

In [3, Problem 3], it was asked whether the universal Turán-tight 4-cell non-abelian slope αmax
equals the abelian U(1) value 95 (witnessed on the U(1) boundary by the chord from the Turán
crystal (4, 8) to the lifted Z6 monopole ( 32 , 72 ) constructed in part (c)). Theorem 2(a) answers
this question in the negative for every rank N ≥ 2.
Proof of Theorem 2(a)–(b). Set Aµ = √i3 (nµ ·⃗σ ) = i(⃗uµ ·⃗σ ) ∈ SU(2) for the four unit tetrahedral
√
vectors ⃗uµ = nµ / 3 with nµ ∈ {(1, 1, 1), (1, −1, −1), (−1, 1, −1), (−1, −1, 1)}, and let εµ (v) =
11


P

v

(−1) ν<µ ν ∈ {±1} be the Z2 π-flux gauge field on [0, 1]4 . Then A∗µ = −Aµ , A2µ = −I2 , and
det(Aµ ) = 1. For every pair µ ̸= ν, we have ⃗uµ · ⃗uν = − 13 and ∥⃗uµ × ⃗uν ∥2 = 1 − 19 = 89 , so the
quaternion product Aµ Aν = (−⃗uµ · ⃗uν , −⃗uµ × ⃗uν ) has scalar part + 13 and squared vector norm
8
9 , giving
 2

1
7
1
−1 = − .
Re Tr (Aµ Aν )2 = 2
2
3
9
4
Similarly, for any distinct triple (µ, ν, ρ), det(nµ , nν , nρ ) = ±4, so Aµ Aν Aρ has scalar part ± 3√
3

(w2 = 16
27 ), giving


16
5
1
Re Tr (Aµ Aν Aρ )2 = 2 ·
−1 = + .
2
27
27
tet
Now dress Aµ by the Z2 twist: Uµ (v) = εµ (v)Aµ ∈ SU(2). Along every 4-link plaquette
(i, j, i, j) starting at v ∈ V4 , the twist product is −1 (all 24 plaquettes carry π-flux), while the
two backward links contribute (−1)2 = +1 from A∗ = −A; hence every plaquette holonomy is
−(Ai Aj )2 with normalized trace + 79 , giving mC = 79 and S̄f = 6(1 − 97 ) = 43 . Along every 6-link
skew-hexagon (i, j, k, i, j, k) (which bounds three plaquettes of a 3-cube), the Z2 twist product
is (−1)3 = −1, and the three backward links contribute (−1)3 = −1 from A∗ = −A; the two
5
5
minus signs cancel, leaving +(Ai Aj Ak )2 with normalized trace + 27
, giving S̄h = 4(1 − 27
) = 88
27 .
9
9
88
116
4
12
108
Testing the abelian α = 5 envelope gives S̄h − 5 S̄f = 27 − 5 = 135 > 135 = 5 . More generally,
4
any Turán-tight linear inequality S̄h − αS̄f ≤ 8 − 4α satisfied by U tet obeys 88
27 − 3 α ≤ 8 − 4α,
8
128
16
9
i.e., 3 α ≤ 27 , forcing α ≤ 9 < 5 . For every higher rank N = 2 + k ≥ 3 (k ≥ 1), note that the
naive embedding U tet ⊕ IN −2 does not violate α = 95 at N = 3; instead, forming the unitary
direct sum U (N ) := U tet ⊕ (U Tur )⊕k ∈ U(N ) with k copies of the U(1) Turán crystal (which
satisfies S̄h (U Tur ) − αS̄f (U Tur ) = 8 − 4α identically) averages normalized traces linearly with
N −2
weights N2 and NN−2 , giving S̄f (U (N ) ) = N2 43 + NN−2 · 4 and S̄h (U (N ) ) = N2 88
27 + N · 8, and hence
the exact excess

S̄h (U (N ) ) − α S̄f (U (N ) ) − (8 − 4α) =


16 
16 
α−
> 0
3(2 + k)
9

∀α >

16
9
U(∞)

(verified in Lean 4 by refute_turan_tight_above_16_9_all_N_ge_3), establishing αmax ≤
U(N )
αmax ≤ 16
9 for every N ≥ 2.
For part (b), the center Z3 ⊂ SU(3) Turán crystal U0 = U2 = I3 , U1 (v) = ω v0 I3 , U3 (v) =
v
ω 2 I3 (ω = e2πi/3 , det = ω 3 = 1) has plaquette holonomies ωI3 in the (0, 1) and (2, 3) planes
1
(trace − 12 ) and I3 in the other four planes, giving mC = 4−1
6 = 2 (S̄f = 3), and every skew±1
hexagon holonomy equals ω I3 , giving S̄h = 6. Using the lifted Z6 monopole U Z6 from part (c)
below (S̄f = 32 , S̄h = 72 ), the abelian maximal-torus field diag(U Z6 , (U Z6 )∗ , 1) ∈ U(1)2 ⊂ SU(3)
11
attains (S̄f , S̄h ) = ( 3/2+3/2+0
, 7/2+7/2+0
) = (1, 73 ), yielding the abelian cap 6−7/3
3
3
3−1 = 6 . In
contrast, U tet ⊕ 1 ∈ SU(3) averages (mC , S̄f , S̄h ) with weights ( 23 , 13 ) against the trivial field:
8
176
mC = 23
27 , S̄f = 9 , S̄h = 81 . Any SU(3) linear bound S̄h − αS̄f ≤ 6 − 3α therefore obeys
176
8
19
310
310
11
81 − 9 α ≤ 6 − 3α, i.e., 9 α ≤ 81 , forcing α ≤ 171 < 6 .

3.2

Parabola Saturation, the U(128) Tetrahedral Barrier, and the Abelian Z6
Monopole

Why did our degree-4 certificate cert_C1 reach −10.329529 for pure 4D SU(3) without reaching
−10? Theorem 2(c) reveals an explicit rank-independence barrier for the two-invariant (mC , S̄h )
rank-free cell proof pipeline, governed most sharply by our own tetrahedral field U tet .
Proof of Theorem 2(c). First, the 4D Turán crystal U Tur ∈ U(1) on [0, 1]4 with U0 = U2 = 1,
U1 (v) = (−1)v0 , U3 (v) = (−1)v2 has plaquette holonomies −1 in the (0, 1) and (2, 3) planes and

12


+1 in the other four planes, giving mC = 13 . Every triple {i, j, k} ⊂ {0, 1, 2, 3} contains exactly
one of {0, 1} or {2, 3}, so every skew-hexagon holonomy equals −1, giving h̄C = −1 and S̄h = 8.
Second, U tet ∈ SU(2) from part (a) attains (mC , S̄h ) = ( 79 , 88
27 ), which saturates the degree-3
294
parabola 8 − 2(1 + m)(3m − 1) = 10 − 4m − 6m2 of Proposition 2.2 identically (10 − 28
9 − 81 =
264
88
81 = 27 ; note that any cell on this parabola has Turán chord slope 1 + m). By block-diagonal
trace linearity of covReflection4 (cellPlaqMean4_directSum, cellHexMean4_directSum), mixing
27 copies of U tet (rank 54) with 74 copies of U Tur (rank 74) produces the unitary single-cell
54 74
37
field U U(128) := (U tet )⊕27 ⊕ (U Tur )⊕74 ∈ U(128) with weights ( 128
, 128 ) = ( 27
64 , 64 ) and exact cell
invariants
mC (U U(128) ) =

25
27 7 37 1
· +
·
=
,
64 9 64 3
48

S̄h (U U(128) ) =

27 88 37
·
+
· 8 = 6,
64 27 64

70,921
1026
3
giving cell defect 4 4(1 − ( 25
48 ) ) − 6 = − 6,912 ≈ −10.260561 < − 100 (verified in Lean 4 by
universal_u128_tetrahedral_barrier).
For comparison with√ the abelian sector, the lifted 3D→4D Z6 monopole U Z6 ∈ U(1) in (12)
with ζ = eiπ/3 = 12 + 23 i (ζ 3 = −1, Re ζ = 12 ) has 12 plaquettes of holonomy 1 and 12 of
holonomy ζ ±1 (mC = 34 ), and 8 skew-hexagons of holonomy −1 and 24 of holonomy ζ ±1 (h̄C = 18 ,
S̄h = 72 ; verified in Z[ω] and Lean 4 decide in z6U1_pair_sum_Z, z6U1_hex_sum_Z). Mixing a
31
U(27)
copies of U Tur with b copies of U Z6 gives U U(5) at (a, b) = (3, 2) with ( 12 , 31
5 ) ( 5 > 6) and U
201,368
at (a, b) = (15, 12) with ( 14
27 , 6) and weaker abelian barrier − 19,683 ≈ −10.230554 (universal_
1
u5_and_u27_obstruction_barrier; mixing with a chord of slope α hits S̄h = 6 at mC = 13 + 3α
,
16
9
25
14
so 9 < 5 explains why 48 > 27 ).
Finally, let F : [−1, 1] × [0, 8] → R be any jointly concave function satisfying
F (mC (U ), S̄h (U )) ≥ 0 for all U(N ) single-cell fields U on [0, 1]4 (in particular, any linear cell
bound or rank-free NC-SOS inequality in R[Z∗4
2 ] supported on {1, plaquette, skew-hexagon}).
By Jensen’s inequality applied to the uniform average over all |Λ| cells on (Z/L)4 , F transfers
to global torus means as F (m(U), S̄h (U)) ≥ 0. Because U U(128) achieves (mC , S̄h ) = ( 25
48 , 6) on
25
25
4
[0, 1] , we have F ( 48 , 6) ≥ 0, so ( 48 , 6) lies in the relaxed region {F (m, S̄h ) ≥ 0, S̄h ≤ 6}. Hence
minimizing 4(4(1 − m3 ) − S̄h ) over that region (with Pstar ≥ 0) is capped above by − 70,921
6,912 .


Remark 3.1 (Strategic Implication for the Remaining Pure 4D SU(3) Window). Theorem 2(c)
shows that cert_C1 (−10.329529) lies within 0.069 of the U(128) tetrahedral barrier − 70,921
6,912 ≈
−10.260561. Pushing a pure 4D SU(3) lower bound past −10.260561 toward −10 requires
moving outside the two-invariant rank-free pipeline, for instance by incorporating SU(3)-specific
concave bounds, Cayley-Hamilton identities in M3 (C), higher trace classes, or direct couplings
to the star penalty Pstar .

4

Universal Constant-Link SU(2) Identities and Self-Contained
Positivity for All D ≥ 3

4.1

The Orthogonal Perpendicular Staple Component and Exact All-D Identities

Let qµ = (wµ , vµ ) ∈ S 3 (µ = 0, . . . , D − 1) represent a constant-link SU(2) field. In [3], the
fwd + P bwd was projected onto the parallel direction v , discarding the orthogonal
staple sum Pµν
µ
µν
perpendicular vector component Ξµ,⊥ (a valid lower bound on Pstar since ∥Ξµ,⊥ ∥2 ≥ 0, with the
rµ = 0 locus handled separately), which left too little positivity to close D = 3. Retaining the
full quaternion staple sum yields an exact division-free identity valid across every dimension.
Lemma 4.1 (Exact Closed-Form Quaternion Staple Sum and Per-Triple Skew-Hexagon Identity).
For any unit quaternions a = (wa , va ), b = (wb , vb ), g = (wg , vg ) ∈ S 3 , with rb = ∥vb ∥2 and
cab = ∥va × vb ∥2 :
13


(i) The forward-plus-backward staple sum Sab := aba−1 b−1 + ab−1 a−1 b equals
Sab =


2 − 4cab , 4wa rb va − (va · vb )vb − 4(va · vb )(va × vb ) .


(19)

(ii) The constant-link skew-hexagon action Sh (a, b, g) := 4 − Re(h1 + h2 + h3 + h4 ) over the four
oriented skew-hexagons h1 = abgāb̄ḡ, h2 = agbāḡ b̄, h3 = abḡāb̄g, h4 = ab̄gābḡ satisfies
2

Sh (a, b, g) = 8 wg2 cab + wa2 cbg + wb2 cga + 8 det(va , vb , vg ) .


(20)

Proof. Both (19) and (20) follow by direct polynomial expansion using a−1 = ā = (wa , −va )
and wa2 = 1 − ∥va ∥2 (and likewise for b, g). Both identities are formally proved in Lean 4 by
Quat.pbwd_plus_pfwd_exact and Quat.quat_skew_hexagon_exact.
Proof of Theorem 3(a). At D = 1, there are no plaquettes or staples, so E = 0, det M = 0,
and Pstar = 0 trivially. Assume D ≥ 2. Since each unit-quaternion plaquette has real part
Re(qµ qν q̄µ q̄ν ) = 1 − 2cµν (Quat.pfwd_w_eq), averaging over all D(D − 1) ordered distinct pairs
P
P
4
1
(µ, ν) gives m = D(D−1)
µ̸=ν (1 − 2cµν ) = 1 − D(D−1) E (Quat.mPlaq_eq), where dµ =
ν cµν
P
satisfies µ dµ = 2E. Fix µ ∈ {0, . . . , D − 1} and sum (19) over all ν ̸= µ (noting that the
P
P
ν = µ vector summand vanishes identically). Writing M = ν vν vνT and R = Tr(M ) = ν rν ,
P
the shifted star quaternion Ξshift
= ν̸=µ Sµν − 2(D − 1)m simplifies exactly to
µ
Ξshift
=
µ


8
D E − 4dµ ,


4wµ uµ − 4pµ ,

uµ := Rvµ − M vµ ,

pµ := vµ × (M vµ )

(proved directly from the raw quaternion staple sum and raw plaquette average in Lean 4 by
2
Quat.XiShift_eq_staple_sum and Quat.stapleShift_eq_XiShift). Expanding ∥Ξshift
µ ∥ gives an
exact cancellation:
• uµ · pµ = (Rvµ − M vµ ) · (vµ × M vµ ) = 0 identically;
• ∥pµ ∥2 = rµ ∥M vµ ∥2 −(vµ ·M vµ )2 , while wµ2 ∥uµ ∥2 = (1 −rµ )(R2 rµ −2R(vµ ·M vµ )+∥M vµ ∥2 );
• substituting vµ · M vµ = rµ R − dµ , the R2 rµ2 and 2Rrµ dµ terms cancel identically, and −16d2µ
8
E − 4dµ )2 , leaving
cancels +16d2µ from the scalar square ( D

1 shift 2
32
32
∥Ξµ ∥ = 8 ∥M vµ ∥2 − R2 rµ + 2Rdµ + 2 E 2 − Edµ .
2
D
D

Summing over µ = 0, . . . , D − 1 uses µ ∥M vµ ∥2 = Tr(M 3 ), µ rµ = R, µ dµ = 2E, and
Newton’s cubic trace identity Tr(M 3 ) = R3 − 3RE + 3 det(M ) (Quat.newton_trM3):
P

P

Pstar = 8 (R3 − 3RE + 3 det M ) − R3 + 4RE +


P

32 2 64 2
4
E − E = 8 RE + 3 det(M ) − E 2 ,
D
D
D


proving (13) directly on the raw shifted staple sums (Quat.universal_su2_star_identity_raw
and Quat.universal_su2_star_identity).
Next, for D ≥ 3, sum (20) over all D
3 unordered triples µ < ν < ρ. For each unordered pair
{µ, ν}, the coefficient of 8cµν is
X
ρ∈{µ,ν}
/

wρ2 =

X

(1 − rρ ) = (D − 2) − (R − rµ − rν ),

ρ∈{µ,ν}
/

and summing over µ < ν yields 8(D − 2)E − 8RE + 8 µ<ν (rµ + rν )cµν . For the determinant
P
term, the 3 × 3 Cauchy-Binet identity gives µ<ν<ρ det(vµ , vν , vρ )2 = det(M ) (Quat.cauchy_
binet_detM), establishing (14) (Quat.sum_skew_hexagon_all_D). Finally, substituting m = 1 −
P
D
4
3
µ<ν<ρ Sh + Pstar cancels 8(D − 2)E identically
D(D−1) E, (13), and (14) into 4 3 (1 − m ) −
and yields (15) (Quat.delta_D_su2_exact).
P

14


4.2

Square-Root-Free Four-Subcase Positivity and Zero Classification in
D=3

For D = 3, (15) specializes to
X
∆3
32
(rµ + rν )cµν + 16 det(M ) − 16E 2 + E 3 .
= 16RE − 8
|Λ|
27
µ<ν

(21)

Because rµ ∈ [0, 1] and D−1
µ=0 rµ = R, for every D ≥ 3 we have rµ + rν ≤ min(2, R), so
P
+
µ<ν (rµ + rν )cµν ≤ min(2, R) E. Furthermore, since M ∈ Sym3 (R) has nonnegative eigenvalues
λ1 , λ2 , λ3 ≥ 0 with R = e1 (λ), E = e2 (λ), det(M ) = e3 (λ), we have Maclaurin’s inequality
3E ≤ R2 and Schur’s degree-3 inequality [11] (schur_degree3_nonneg):
P

9 det(M ) ≥ 4RE − R3 .

(22)

Proof of Theorem 3(b). Partition the feasible domain 0 ≤ R ≤ 3, 0 ≤ E ≤ R2 /3 into four
polynomial regions (formally verified over abstract reals satisfying the frame hypotheses in
const_link_su2_d3_positivity and const_link_su2_d3_eq_zero_dichotomy):
Subcase A: (R ≤ 2, 4E ≤ R2 .) Using (rµ + rν )cµν ≤ RE and det(M ) ≥ 0, 2E ≤ R2 /2 ≤ R,
32 3
3
so ∆3 ≥ 8E(R − 2E) + 32
27 E ≥ 27 E ≥ 0, strictly positive for all E > 0.
P

Subcase B: (R ≤ 2, 4E > R2 .) Since E > 0 and 3E ≤ R2 , we have R > 0; write E = tR2
P
with t ∈ ( 14 , 31 ]. Using
≤ RE and Schur (22),
∆3 ≥


8 3
R 4R3 t3 − 54Rt2 + 51t − 6 .
27

Because (4R3 t3 − 54Rt2 ) − (32t3 − 108t2 ) = (2 − R)t2 54 − 4t(R2 + 2R + 4) ≥ 0 for
R ≤ 2 and t ≤ 13 , the bracket is minimized at R = 2, where setting s = 12t − 3 ∈
5
1
5
(0, 1] yields 32t3 − 108t2 + 51t − 6 = 27
+ 108
(1 − s)(34 + 61s − 2s2 ) ≥ 27
> 0.
Hence ∆3 > 0 strictly.


2
Subcase C: (R ∈ (2, 3], 4E ≤ R2 .) Using
≤ 2E and det(M ) ≥ 0, ∆3 ≥ 16
27 E(2E −
27E + 27R − 27). Since E ≤ R2 /4 ≤ 9/4, 2E 2 − 27E is decreasing in E and
bounded below by its value at E = R2 /4; writing rC := R − 2 ∈ (0, 1] gives
3 + 8r 2 − 30r + 32) ≥ 2 > 0. Hence
2(R2 /4)2 − 27(R2 /4) + 27R − 27 = 2 + 18 rC (rC
C
C
∆3 > 0 whenever E > 0.

P

b
Subcase D: (R ∈ (2, 3], 4E > R2 .) Parametrize R = 3 − a and E = ( 13 − 12
)R2 with
P
2
(a, b) ∈ [0, 1] . Using
≤ 2E and Schur (22) gives ∆3 ≥ PD (a, b) := 16(R − 1)E +
16
32 3
3
2
9 (4RE − R ) − 16E + 27 E , a bivariate polynomial of bidegree (6, 3). Every
unweighted bivariate Bernstein monomial ap (1 − a)6−p bq (1 − b)3−q is nonnegative
on [0, 1]2 . Expanding PD (a, b) in these 28 basis monomials (d3_hard_corner_
bernstein_lb) yields 26 strictly positive rational coefficients and exactly two
vanishing coefficients (at basis indices (p, q) = (0, 0) and (1, 0)). Because every
omitted term is nonnegative on [0, 1]2 , isolating the (0, 3) and (6, 3) terms gives

PD (a, b) ≥

9
32
(1 − a)6 b3 + a6 b3 ≥ 0.
2
27

(23)

If ∆3 = 0 with E > 0, then PD (a, b) = 0, so (23) forces both (1 − a)6 b3 = 0
and a6 b3 = 0, hence b = 0 (as a and 1 − a cannot both vanish). At b = 0,
16 2
PD (a, 0) = 729
a (3 − a)2 (2a2 − 24a + 27) = 0 forces a = 0 (since 2a2 − 24a + 27 ≥ 5
on [0, 1]), yielding R = 3 and E = 3; equality in Maclaurin’s inequality 3E = R2
then forces all three eigenvalues of M to coincide (λ1 = λ2 = λ3 = 1), so
det(M ) = 1.
15


rµ = 3 force r0 = r1 = r2 = 1 (wµ = 0), and
At (R, E, det M ) = (3, 3, 1), rµ ≤ 1 and
P
2
3 = E = µ<ν (1 − (vµ · vν ) ) forces vµ · vν = 0 for µ =
̸ ν: an orthonormal purely imaginary
Pauli frame. Conversely, both E = 0 and any orthonormal purely imaginary Pauli frame give
∆3 = 0.
P

4.3

Self-Contained Unified Proof for All D ≥ 4

Proof of Theorem 3(c). Let D ≥ 4 and set d := D − 4 ≥ 0. Clearly E = 0 gives ∆D = 0;
assume E > 0 and apply the same four-subcase partition to (15) (formally verified over abstract
reals satisfying the frame hypotheses in const_link_su2_all_D_ge_4_strict_pos, const_link_
su2_all_D_ge_4_positivity, and const_link_su2_all_D_ge_4_eq_zero_iff):
2
2
Subcase A: (R ≤ 2, 4E ≤ R2 .) Since D ≥ 4, 2(2D − 3) ≤ D(D − 1), so 32(2D−3)
D(D−1) E ≤ 16E ≤
128(D−2)
3
8RE, and the cubic term 3D
2 (D−1)2 E > 0 gives ∆D > 0 strictly.

Subcase B: (R ≤ 2, 4E > R2 .) Since E > 0 and 3E ≤ R2 , we have R > 0; write E = tR2
40
with t ∈ ( 14 , 31 ]. For D ≥ 4, 32(2D−3)
and E 2 = t2 R4 ≤ 2t2 R3 . Dropping the
D(D−1) ≤ 3 P
strictly positive cubic term and applying
≤ RE and Schur (22) yields
∆D >


8 1 1
8 3
8 3
R (17t − 2 − 30t2 ) = R3
+
− t (30t − 7) ≥
R > 0.
9
9
3
3
27

Subcase C: (R ∈ (2, D], 4E ≤ R2 .) Using
≤ 2E and det M ≥ 0, ∆D ≥ E · gC (E) where
128(D−2)
gC (E) := 16(R − 1) − κD E + λD E 2 with κD := 32(2D−3)
D(D−1) and λD := 3D2 (D−1)2 .

Factoring the difference gives gC (E)−gC (R2 /4) = (R2 /4−E) κD −λD (E +R2 /4) .
For E ≤ R2 /4 ≤ D2 /4, we have E + R2 /4 ≤ D2 /2 and
P

κD − λD ·

32(4D2 − 11D + 9)
D2
=
> 0
2
3D(D − 1)2

23
2
2
2
(since 4D2 − 11D + 9 = (2D − 11
4 ) + 16 > 0), so gC (E) ≥ gC (R /4) on [0, R /4].
Parametrizing R = 2 + x(2 + d) with x ∈ [0, 1] and u = 1 − x, the exact Bernstein expansion of 3D2 (D − 1)2 gC (R2 /4) in {xp u4−p }4p=0 has all 5 coefficients
equal to polynomials in d with strictly positive integer coefficients and constant
terms (1408, 8960, 14208, 8192, 1792) ≥ 1408 (d_ge_4_subcase_C_bernstein), giving 3D2 (D − 1)2 gC (R2 /4) ≥ 1408(u4 + x4 ) > 0, hence ∆D > 0.
b
Subcase D: (R ∈ (2, D], 4E > R2 .) Parametrize R = 2 + x(2 + d) and E = ( 13 − 12
)R2 with
P
2
(x, b) ∈ [0, 1] , u = 1 − x, v = 1 − b. Applying
≤ 2E and Schur (22), the
2
2
exact bivariate Bernstein expansion of 81D (D − 1) PD (x, b) in {xp u6−p bq v 3−q }
has all 28 coefficients equal to polynomials in d with strictly positive integer
coefficients and minimum constant term 38,016 at (p, q) = (0, 3) (d_ge_4_subcase_
D_bernstein). In particular,

81D2 (D − 1)2 PD (x, b) ≥ 38,016 (u6 + x6 )(v 3 + b3 ) > 0
for every d ≥ 0 and (x, b) ∈ [0, 1]2 , proving ∆D > 0 strictly.
Hence ∆D ≥ 0 for all D ≥ 4, with equality if and only if E = 0.

5

Rank-3 Breakdown of 4D Constant-Link Positivity

Having established constant-link SU(2) positivity in every D ≥ 3 self-containedly, we now show
that 4D constant-link positivity fails for SU(N ) at every rank N ≥ 3.
16


Proof of Theorem 4. (a) SU(3) Adjoint Tetrahedral Counterexample. For each regular
tetrahedral axis nµ ∈ {±1}3 (∥nµ ∥2 = 3), the matrix Uµadj = 23 nµ nTµ − I3 is a 180◦ rotation
about nµ (with eigenvalues +1 of multiplicity 1 along nµ and −1 of multiplicity 2 on n⊥
µ ), so
adj
T
adj
adj
2
adj
2
adj
(Uµ ) = Uµ , (Uµ ) = I3 , and det(Uµ ) = (+1)(−1) = 1; thus Uµ ∈ SO(3, Q) ⊂ SU(3).
Because nµ · nν = −1 for all µ ̸= ν, the angle θ between distinct tetrahedral axes satisfies
cos θ = − 13 ; since Uµadj and Uνadj are 180◦ rotations, their product Uµadj Uνadj ∈ SO(3) is a rotation
4θ
by 2θ with eigenvalues {1, e±2iθ }, so (Uµadj Uνadj )2 has normalized trace 1+2 cos
= 1+2(17/81)
= 115
3
3
243 .
Direct rational 3 × 3 matrix multiplication (verified in Lean 4 decide by tetSO3_plaq, tetSO3_
hex, tetSO3_pstar) gives:
115
• Every plaquette (Uµadj Uνadj )2 (µ ̸= ν) has normalized trace 13 Tr = 115
243 , so m = 243 .
629
,
• Every one of the 16 oriented skew-hexagons across all 4 triples has normalized trace − 2187

11,264
629
so S̄h = 4 1 − (− 2187 ) = 2187 .

• The shifted staple matrices Ξshift
=
µ
16,384
1 P3
shift
2
µ=0 ∥Ξµ ∥F = 6561 .
6

ν̸=µ 2(Uµ Uν )

P

2 − 6mI

3 have total star penalty Pstar =

Therefore


3 
∆4 (U adj )
= 4 4 1 − 115
− 11,264
243
2187
|Λ|


+ 16,384
6561 = −

54,532,096
≈ −3.8004355 < 0.
14,348,907

(b) Non-Commuting Zero in 4D SU(3) (Failure of the D = 4 Zero Classification). As
a separate observation showing that even the zero-classification part of Theorem 3(c) (∆4 = 0 ⇒
commuting) fails at N = 3, let X, Z ∈ SU(3) be the standard Weyl-Heisenberg shift and clock
matrices with XZ = ωZX (ω = e2πi/3 ), and set U = (X, Z, XZ, XZ 2 ) ∈ SU(3)4 . Then U0 U1 =
XZ =
̸ ZX = U1 U0 , and every ordered pair (Uµ , Uν ) (µ ̸= ν) satisfies Uµ Uν = ω ±1 Uν Uµ . Hence
every plaquette commutator is ω ±1 I3 (normalized real trace Re(ω ±1 ) = − 12 , so m = − 12 ), and
every forward-plus-backward staple pair equals (ω+ω̄)I3 = −I3 , so Ξµ −6mI3 = −3I3 −(−3I3 ) = 0
identically (su3_wh_plaquettes_and_pstar), giving Pstar = 0. Across the 4 triples, evaluating all
16 oriented skew-hexagons in Z[ω] (verified in exact arithmetic in src/verify_zero_float.py)
gives sum of normalized real traces −2, hence average − 18 and S̄h = 4(1 − (− 18 )) = 92 , so
∆4 /|Λ| = 4(4(1 − (− 12 )3 ) − 92 ) + 0 = 0.
(c) Universal Breakdown for Every N ≥ 4. For any integer N ≥ 4, let SN , CN ∈ U(N )
j
be the standard cyclic shift and clock matrices (SN )j,k = δj+1≡k (mod N ) , (CN )j,k = ωN
δj,k
with ωN = e2πi/N , satisfying SN CN = ωN CN SN . Multiplying SN and CN by scalar N th
roots of det(SN )−1 , det(CN )−1 ∈ {±1} produces XN , ZN ∈ SU(N ) obeying the same relation
XN ZN = ωN ZN XN without altering any commutator, plaquette, or skew-hexagon. For U =
(XN , XN , ZN , ZN ) and γN := cos(2π/N ) ∈ [0, 1):
• By wh_pair_commutators, the two equal-pair plaquettes (0, 1) and (2, 3) equal IN (trace 1),
while the four cross-pair plaquettes (0, 2), (0, 3), (1, 2), (1, 3) equal ωN IN (normalized real
N
N
trace γN ), giving m = 2·1+4γ
= 1+2γ
.
6
3
• For every µ ∈ {0, 1, 2, 3}, the staple sum is 2IN + 2(ωN + ω̄N )IN = (2 + 4γN )IN = 6mIN ,
so Ξshift
= 0 and Pstar = 0 identically.
µ
−1 ∗
2 BA2 , A2 B ∗ =
• Writing A = XN , B = ZN (AB = ωN BA, AB ∗ = ωN
B A, A2 B = ωN
−2 ∗ 2
2 B 2 A), triples (0, 1, 2) and (0, 1, 3) have link pattern (a, b, g) =
ωN
B A , and AB 2 = ωN
(A, A, B), whereas triples (0, 2, 3) and (1, 2, 3) have pattern (a, b, g) = (A, B, B). Evaluating

17


the four oriented skew-hexagon words of Lemma 4.1(ii) directly gives:
2
2
Pattern (A, A, B) : h1 = A2 B(A∗ )2 B ∗ = ωN
BA2 (A∗ )2 B ∗ = ωN
IN ,

h2 = ABAA∗ B ∗ A∗ = IN ,

−2
h3 = A2 B ∗ (A∗ )2 B = ωN
IN ,

h4 = AA∗ BA∗ AB ∗ = IN ;
2
2
Pattern (A, B, B) : h1 = h2 = AB 2 A∗ (B ∗ )2 = ωN
B 2 AA∗ (B ∗ )2 = ωN
IN ,

h3 = ABB ∗ A∗ B ∗ B = IN ,

h4 = AB ∗ BA∗ BB ∗ = IN .

In both patterns, the multiset of normalized real traces is {1, 1, cos(4π/N ), cos(4π/N )}.
2 I , and
(In Lean 4, wh_pair_hexagons proves the three distinct words h4 = IN , h1 = ωN
N
h2 = IN for arbitrary unitary X, Z ∈ U(N ) obeying XZ = ωN ZX, while h3 = h∗1 has the
−2
conjugate trace ωN
IN with identical real part Re tr(W ∗ ) = Re tr(W ), and pattern (A, B, B)
follows by cube-direction relabeling together with the swap (X, Z, ωN ) 7→ (Z, X, ω̄N ).) Their
)
2 , so S̄ = 4(1 − γ 2 ).
= cos2 (2π/N ) = γN
average normalized real trace is 2+2 cos(4π/N
h
N
4
Hence
∆4
= 4 4 1−
|Λ|


1 + 2γN
3

3 !

!
2
− 4(1 − γN
)

= −

16
(1 − γN )2 (8γN + 1) < 0
27

for every γN ∈ [0, 1), i.e., for every integer N ≥ 4 (suN_wh_all_N_ge_4_negative), specializing to
16
− 27
at N = 4 (γ4 = 0, wh4_comm_and_unitary).

6

Verification Architecture and Formalization Boundary

To ensure full reproducibility and auditability, the archive provides a four-layer verification
pipeline in the public MIT repository:
1. Layer 1: Zero-Float Exact Rational Python Verifier (src/verify_zero_float.py).
Enforces an AST gate banning all floating-point literals and imports (AST=(0,0,0)), verifies
Theorem 1(a),(c), the exact rational polynomial comparison in c of Theorem 1(b), Theorem 2 (including the U(128) tetrahedral barrier − 70,921
6,912 and parabola saturation), and
Theorem 4(a),(b) together with Theorem 4(c) at N = 4 (plus exact
√ rational verification of
the algebraic identity in γN ) in exact arithmetic over Q, Q[i], Q[ 3, i], and Q[ω], and independently cross-checks the all-D identities of Theorem 3 on exact rational S 3 configurations
for D ∈ {2, 3, 4, 5} (while Lean 4 proves the symbolic identities for all D ≥ 3).
2. Layer 2: Strict Regression Test Suite (tests/test_verify_zero_float.py). Runs
pytest -W error -v tests/ (all 5 test functions pass in < 5 s, also executed in GitHub
Actions CI).
3. Layer 3: Lean 4.36.0 Formalization (lean/Envelope7/ + lean/Audit.lean) [12, 13].
Six modular Lean files plus root Envelope7.lean and Audit.lean (8 .lean files total)
pinned to leanprover/lean4:v4.36.0 and Mathlib4 commit
fc4f59e577feb1a4956671bc04ac18aaaf8cd842, compiled with lake build –wfail (zero
sorry, zero native_decide, all 58 directly audited theorem declarations strictly within
[propext, Classical.choice, Quot.sound]). All four NC-SOS certificates use
integer-cleared (Int) encodings checked by kernel decide via even_deg4_cert_sound_pairsZ
and pass GitHub Actions CI.
4. Layer 4: Self-Contained Printed Certificates, Bernstein Tables, and Archive Pinning. Appendix B provides exact, untruncated ASCII Lean 4 signatures for a representative
subset of the 58 audited theorem declarations (plus their core definitions), and Appendix C
prints all 28 squares of cert_B, all 51 squares of cert_C1, all Bernstein coefficient tables for
Theorem 3(b)–(c), and 64-character SHA-256 digests for all 11 Python and Lean source
files (3 .py and 8 .lean files).
18


Complete Formalization Boundary and Theorem-by-Theorem Audit Matrix. To
avoid any overstatement of what is mechanically proved inside the Lean 4.36.0 kernel versus
what relies on prose arguments or exact Python arithmetic, Table 3 gives a complete theoremby-theorem mapping of every claim in Theorems 1–4 to its Lean declarations and residual prose
steps. In particular, we highlight seven explicit bridges:
(B1) Torus-to-Cell and Torus-to-Quaternion Reductions: Passing from the periodictorus definitions of Appendix A to single-cell covReflection4 means on [0, 1]4 (using
incidence counting and multiplicities 8 for plaquettes and 12 for skew-hexagons) and to
constant-link quaternion tuples q : Fin D → Q (using constancy in x, the P bwd convention,
∥A∥2F = 2∥q∥22 , and identification of the four oriented hexagons h1 , . . . , h4 ) is a substantive
prose step, not merely definitional inspection.
(B2) Global Torus Averaging and Jensen Transfer: Uniform linear averaging of cell
inequalities onto global means (m(U), S̄h (U)) in Theorem 1(b)–(c), the sup/inf bracket
step in Theorem 2(a), and the Jensen feasibility meta-argument in Theorem 2(c) are
proved in prose (Lean proves the matrix-level single-cell bounds and single-variable global
cubic inequalities separately).
(B3) Spectral Diagonalization and Odd-Rank Cap: Unitary diagonalization of W ∈ SU(3)
to eigen-angles (θ1 , θ2 , −θ1 − θ2 ) (invoking su3_trace_lower_bound) and the general oddrank trace cap (Lemma 2.1) are proved in prose.
(B4) Theorem 2(b) Abelian Witnesses: Lean formalizes U tet ⊕ 1 ∈ SU(3) (tetSU3Field_
unitary_and_means) and the Z6 monopole invariants (mC , S̄h ) = ( 34 , 72 ) (z6U1Field_means,
also checked in Python); the Z3 Turán crystal (3, 6) and the three-block diagonal combination diag(U Z6 , (U Z6 )∗ , 1) at (1, 37 ) are verified in prose.
(B5) Frame Spectral Bounds and Geometric Converses in Theorem 3: Lean proves
the all-D quaternion identities directly on raw plaquette averages Quat.mPlaq and raw
shifted staple sums Quat.stapleShift, and proves the four-subcase positivity and
zero-implication theorems (const_link_su2_d3_positivity, const_link_su2_d3_eq_zero_
dichotomy, const_link_su2_all_D_ge_4_strict_pos, const_link_su2_all_D_ge_4_
positivity, const_link_su2_all_D_ge_4_eq_zero_iff) over abstract reals
P
(D, R, E, det M, µ<ν (rµ + rν )cµν ) obeying the frame hypotheses. Connecting q to those
hypotheses uses the real spectral theorem on M ∈ Sym+
3 (R) (to invoke schur_degree3_
nonneg and 3E ≤ R2 ) and rµ + rν ≤ min(2, R) in prose. Crucially, both Lean
zero-classification lemmas prove only the nontrivial implication (∆ = 0 ⇒ E = 0 or
(3, 3, 1)); the geometric converses (E = 0 ⇒ cµν = 0 ⇒ det M = 0 and ∆ = 0, and
(3, 3, 1) ⇔ orthonormal purely imaginary Pauli frame) are proved in prose.
(B6) Matrix-to-Defect Assembly in Theorem 4: In all three parts (a)–(c), the Lean
headline defect lemmas (tetrahedral_so3_4d_negative_defect, su3_wh_noncommuting_
zero, suN_wh_all_N_ge_4_negative) evaluate the defect formula on let-bound rational
or real invariant values; aggregating the kernel-verified per-plaquette, per-hexagon, and
staple matrix identities (tetSO3_*, su3_wh_plaquettes_and_pstar, wh_pair_commutators,
wh_pair_hexagons, using orientation-reversal invariance Re tr(W ∗ ) = Re tr(W )) into those
averaged invariants is prose, as are the 16-hexagon Z[ω] sum in part (b) (verified in
Python) and general-N shift/clock construction in part (c) (Lean proves N = 4 in wh4_
comm_and_unitary and arbitrary-N commutator/hexagon algebra in wh_pair_commutators,
wh_pair_hexagons).
(B7) Archived Diagnostics and Checksum Pinning: Both load-bearing certificates (cert_B,
cert_C1) are printed in full in Appendix C together with the deterministic canonicalization

19


rule for all 941 witnesses; diagnostic certificates cert_32, cert_A and all 11 Python and
Lean source files are checksum-pinned in Appendix C.
Table 3: Complete theorem-by-theorem formalization coverage matrix mapping every claim of
Theorems 1–4 to directly audited Lean 4.36.0 theorems (selected from the 58 declarations in
lean/Audit.lean) and residual prose bridges (B1)–(B7).
Claim

Directly Audited Lean 4.36.0 Theorems (from 58 in

Thm 1(a)

Thm 1(b)
Thm 1(c)

Thm 2(a)

Thm 2(b)
Thm 2(c)

Thm 3(a)

Thm 3(b)–(c)

Thm 4(a)–(c)

Residual Prose / Python Bridges

Audit.lean)
even_deg4_cert_sound_Z, even_deg4_cert_
(B1) torus-to-cell; Turán vanishing
sound_pairsZ, four_cell_deg4_turan_{3_2,5_ automatic + 4 × 4 Python check
3,27_16}
deg4_27_16_strictly_beats_paper6_all_odd_ (B1)–(B3) cell avg., Lemma 2.1,
rank, odd_rank_4d_deg4_floor
Prop. 2.2 citation
four_cell_deg4_su3_sharp, four_cell_su3_
(B1)–(B3) cell avg., unitary
new_record_floor, su3_trace_lower_bound,
diagonalization of W ∈ SU(3)
su3_4d_new_record_floor, su3_4d_rational_
floor_and_separation
U(1)
tetField_in_SU2, tetField_means, refute_
(B1)–(B2) sup/inf bracket; αmax = 59
lower side cited
abelian_nine_fifths, refute_turan_tight_
above_16_9_all_N_ge_3
tetSU3Field_unitary_and_means, z6U1Field_ (B4) Z3 crystal (3, 6) and
means
diag(U Z6 , (U Z6 )∗ , 1) at (1, 37 ) in prose
turanU1Field_means, z6U1Field_means,
(B2) Jensen concave-transfer feasibility
universal_u5_and_u27_obstruction_barrier, meta-argument
universal_u128_tetrahedral_barrier
(B1) torus-to-quaternion constant-link
Quat.pfwd_w_eq, Quat.mPlaq_eq, Quat.pbwd_
reduction; trivial D = 1 case
plus_pfwd_exact, Quat.XiShift_eq_staple_
sum, Quat.stapleShift_eq_XiShift,
Quat.universal_su2_star_identity_raw,
Quat.quat_skew_hexagon_exact, Quat.cauchy_
binet_detM, Quat.sum_skew_hexagon_all_D,
Quat.delta_D_su2_exact
(B5) spectral theorem on M (3E ≤ R2 ,
schur_degree3_nonneg, d3_hard_corner_
bernstein_lb, const_link_su2_d3_positivity, Schur), rµ + rν ≤ min(2, R), geometric
const_link_su2_d3_eq_zero_dichotomy, d_ge_ converses E = 0 ⇒ ∆ = 0 and Pauli
4_subcase_{C,D}_bernstein, const_link_su2_ frame
all_D_ge_4_strict_pos, const_link_su2_all_
D_ge_4_positivity, const_link_su2_all_D_
ge_4_eq_zero_iff
(B6) matrix-to-invariant counting into
tetSO3_{symm,invol,det,plaq,hex,pstar},
let-bound defect lemmas; part (b)
tetrahedral_so3_4d_negative_defect, su3_
16-hex sum in Python; general-N
wh_plaquettes_and_pstar, su3_wh_
shift/clock existence
noncommuting_zero, wh4_comm_and_unitary,
wh_pair_commutators, wh_pair_hexagons, suN_
wh_all_N_ge_4_negative

All theorems hold strictly for discrete finite-lattice pure gauge fields and make no assertions
about continuum Yang-Mills existence or the continuum mass gap.

7

Open Problems

1. Rank-3-Specific Closure of the Remaining Pure 4D SU(3) Window [−10.3295, −10].
By Theorem 2(c), closing [−10.3295, −10] cannot be accomplished within the two-invariant
(mC , S̄h ) rank-free pipeline (capped at − 70,921
6,912 ≈ −10.260561). Can SU(3)-specific concave
cell bounds, det U = 1 / Cayley-Hamilton identities on M3 (C), star-penalty couplings,
or higher trace classes lift the pure 4D SU(3) floor past the U(128) tetrahedral barrier
−10.260561 to the exact floor −10 conjectured in [1, 2] (attained on periodic tori with 3 | L
by the abelian Z3 Turán crystal of Theorem 2(b), where Pstar = 0 and ∆4 /|Λ| = −10)?
U(∞)

16
2. Exact Value of αmax Inside [ 27
16 , 9 ]. Theorems 1(a) and 2(a) bracket the universal
16
Turán-tight non-abelian 4-cell slope rigorously inside [ 27
16 , 9 ] = [1.6875, 1.7778]. Because

20


U tet satisfies the degree-3 parabola relation at m = 79 and any cell on that parabola has chord
slope 1 + m, this asks, for instance, whether any U(N ) cell field saturates (or approaches)
7
the degree-3 parabola at some m ∈ [ 11
16 , 9 ), or whether mixed-parity / higher-degree NC-SOS
27 16
certificates narrow [ 16 , 9 ] from below.
3. Exact Constant-Link SU(3) Infimum in D = 4. As non-rigorous floating-point numerical
exploration (independent of our zero-float verification suite), a 100-start BFGS search over
SU(3)4 (parametrized by 32 real Gell-Mann Lie-algebra coordinates drawn uniformly from
[−π, π]32 , gradient tolerance 10−10 ) reached a minimum across 5 independent basins matching
the exact rational adjoint tetrahedral SO(3, Q) defect − 54,532,096
14,348,907 ≈ −3.800435531431 to
−14
adj
1.02 × 10 , with no lower value observed. Is U
the global constant-link SU(3) minimizer
in D = 4?

A

Self-Contained Lattice Gauge Theory Definitions and Canonical Trace Classes

For completeness, we restate the discrete finite-lattice definitions used throughout the paper
(originally introduced in [1, 2, 3]) and list all 14 canonical trace classes of Section 2.
1. Periodic Hypercubic Torus and the Condition L ≥ 7. Let Λ = (Z/L)D with D ≥ 3
and L ≥ 7. A pure U(N ) lattice gauge field assigns a unitary matrix Uµ (x) ∈ U(N ) to
each directed nearest-neighbor link (x, x + êµ ) (x ∈ Λ, µ ∈ {0, . . . , D − 1}), with backward
link U−µ (x + êµ ) := Uµ (x)∗ . The length condition L ≥ 7 ensures that every closed walk of
length ≤ 6 (in particular, all 4-link plaquettes, 6-link skew-hexagons, and length-6 walks
appearing in the sixth moment of the covariant lattice Laplacian) is contractible on the
torus and does not wrap around any periodic cycle.
2. Plaquettes, Skew-Hexagons, and Cell Means. For each x ∈ Λ and µ ̸= ν, the forward
fwd (x) = U (x)U (x + ê )U (x + ê )∗ U (x)∗ and the backward
plaquette holonomy is Pµν
µ
ν
µ
µ
ν
ν
bwd (x) = U (x)U (x + ê − ê )∗ U (x − ê )∗ U (x − ê ).
plaquette in the (µ, −ν) plane is Pµν
µ
ν
µ
ν
µ
ν
ν
ν
P
P
1
fwd (x)) ∈
Re
Tr(P
The global normalized real plaquette trace is m(U) =
µν
x∈Λ
µ<ν
|Λ|(D
N
2)
[−1, 1]. Each elementary 3-cube Q spanned by directions
{i, j, k} carries 6 boundary

P
plaquettes with action Sf (Q) = P ∈∂Q 1 − N1 Re Tr(P ) ∈ [0, 12] and 4 oriented 6-link skewhexagons (closed paths traversing all six edges of a Hamiltonian 6-cycle on the cubeavoiding
P
one antipodal vertex pair) with total action Sh (Q) = H∈H(Q) 1 − N1 Re Tr(H) ∈ [0, 8].

The lattice average of Sh (Q) over all |Λ| D
3 elementary 3-cubes is denoted S̄h (U). By
uniform incidence counting on (Z/L)4 (L ≥ 7) (each plaquette lies in exactly 4 unit 4-cells,
each cell containing 24 plaquettes, and each 3-cube lies in exactly 2 unit 4-cells, each cell
containing 8 boundary 3-cubes), the global means m(U) and S̄h (U) equal the uniform
averages of mC (U |C ) and S̄h (U |C ) over all |Λ| = L4 unit 4-cells C ⊂ Λ.
3. Shifted Staple Sum, Star Penalty Pstar , and Global Defect ∆D . For each directed

P
fwd (x) + P bwd (x) ∈
link (x, µ), the forward-plus-backward staple sum is Ξµ (x) := ν̸=µ Pµν
µν
MN (C), and its mean-shifted version is Ξshift
µ (x) := Ξµ (x)−2(D−1)m(U) IN . The normalized
Yang-Mills star penalty per lattice site is
Pstar (U) :=

X
1 X D−1
2
Ξshift (x) F ≥ 0,
2N |Λ| x∈Λ µ=0 µ

where ∥A∥2F = Tr(A∗ A) (for a constant-link SU(2) quaternion field qµ ∈ S 3 with N = 2
P
shift 2
and ∥A∥2F = 2∥q∥22 , this reduces identically to Pstar = 12 D−1
µ=0 ∥Ξµ ∥2 ; for constant-link
P
2
SU(3) with N = 3, Pstar = 16 3µ=0 ∥Ξshift
µ ∥F ). In this paper, eq. (1) is adopted directly
21


as the defining discrete functional ∆D (U) from [1] (where it is motivated by comparing
the closed-walk decomposition of the sixth moment N1 Tr(A6U ) of the covariant adjacency
operator on (Z/L)D , L ≥ 7, against its uniform-plaquette cubic benchmark).
4. Covariant Directional Reflections on [0, 1]4 . Given a gauge field U : V4 × {0, 1, 2, 3} →
U(N ) on V4 = {0, 1}4 , define the oriented link orientLink4 (U, v, µ) := Uµ (v) if vµ = 0 and
Uµ (flipµ (v))∗ if vµ = 1 (where flipµ toggles bit µ). The covariant directional reflection
Tµ = covReflection4 (U )µ ∈ M16N (C) acts on CV4 ⊗ CN by
(

covReflection4 (U )µ (v,a),(w,b) :=


orientLink4 (U, v, µ)a,b ,
0,

w = flipµ (v),
otherwise.

Since Uµ (v) ∈ U(N ), each Tµ satisfies Tµ∗ = Tµ and Tµ2 = I16N . By direct vertex-andorientation counting on V4 = {0, 1}4 , each of the 24 unoriented plaquettes of [0, 1]4 appears
with uniform multiplicity 8 (4 starting
vertices × 2 orientations) among the 12 · 16 = 192

P
vertex-pair terms of i̸=j Tr (Ti Tj )2 , and each of the 32 unoriented skew-hexagons appears
with uniform multiplicity 12 (6 starting vertices
× 2 orientations) among the 24 · 16 = 384

P
2
vertex-triple terms of i,j,k dist. Tr (Ti Tj Tk ) , matching the definitions of mC (U ) and h̄C (U )
in Section 1.
Table 4: All 14 canonical even-parity trace classes τ0 , . . . , τ13 arising from the 132 +142 +242 = 941
products wi−1 wj across (P0 , P2 , P4 ) in R[Z∗4
2 ].

B

Idx

Representative Word

Role

Idx

Representative Word

Role

τ0
τ1
τ2
τ3
τ4
τ5
τ6

()
(0, 1, 0, 1)
(0, 1, 0, 2, 1, 2)
(0, 1, 2, 0, 1, 2)
(0, 1, 0, 1, 0, 1, 0, 1)
(0, 1, 0, 1, 0, 2, 0, 2)
(0, 1, 0, 1, 2, 3, 2, 3)

dim (target)
plaquette mC (target)
eliminated (= 0)
skew-hex h̄C (target)
eliminated (= 0)
eliminated (= 0)
eliminated (= 0)

τ7
τ8
τ9
τ10
τ11
τ12
τ13

(0, 1, 0, 2, 0, 1, 0, 2)
(0, 1, 0, 2, 1, 3, 2, 3)
(0, 1, 0, 2, 3, 1, 2, 3)
(0, 1, 0, 2, 3, 1, 3, 2)
(0, 1, 2, 0, 3, 1, 2, 3)
(0, 1, 2, 0, 3, 2, 1, 3)
(0, 1, 2, 3, 0, 1, 2, 3)

eliminated (= 0)
eliminated (= 0)
eliminated (= 0)
eliminated (= 0)
eliminated (= 0)
eliminated (= 0)
eliminated (= 0)

ASCII-Rendered Lean 4.36.0 Signatures of Headline Theorems

To allow direct inspection of the exact quantifiers and hypotheses proved inside the Lean 4.36.0
kernel, we list the exact, untruncated type signatures of a representative subset of the 58 headline
theorem declarations directly audited in lean/Audit.lean (together with the core def/abbrev
definitions appearing in their statements; all 58 audited theorem names are enumerated in
lean/Audit.lean). For pdflatex compatibility, Lean’s Unicode tokens are rendered in ASCII
P
(forall for ∀, /\ for ∧, \/ for ∨, <= for ≤, /= for ̸=, x for ×, sum for , Nat/Rat/Real/Complex
for N/Q/R/C). Every theorem declaration listed below is directly present in lean/Audit.lean
and audits strictly to [propext, Classical.choice, Quot.sound].
-- Envelope7/Word4Algebra.lean (oriented links, covariant reflections & 4-cell means)
def orientLink4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) (v : V4) (mu : Fin 4) :
Matrix (Fin N) (Fin N) Complex :=
if v mu = false then U v mu else star (U (flipBit4 v mu) mu)
def covReflection4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) (mu : Fin 4) :
M (V4 x Fin N) :=
Matrix.of fun (v, a) (w, b) =>
if w = flipBit4 v mu then orientLink4 U v mu a b else 0

22


def cellPlaqMean4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) : Real :=
pairSum (covReflection4 U) / (12 * dim (V4 x Fin N))
def cellHexMean4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) : Real :=
hexSum (covReflection4 U) / (24 * dim (V4 x Fin N))
def cellSfBar4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) : Real :=
6 * (1 - cellPlaqMean4 U)
def cellShBar4 {N : Nat} (U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex) : Real :=
4 * (1 - cellHexMean4 U)
-- Key auxiliary definitions in TetrahedralObstruction, ConstLinkSU2AllD & Rank3Breakdown
def tetField : V4 -> Fin 4 -> Matrix (Fin 2) (Fin 2) Complex :=
fun v mu => ((z2TwistZ v mu : Int) : Complex) . tetMat mu
def Quat.mPlaq {D : Nat} (q : Fin D -> Q) : Real :=
(sum mu : Fin D, sum nu in univ.erase mu, (pfwd (q mu) (q nu)).w) /
((D : Real) * ((D : Real) - 1))
def Quat.stapleShift {D : Nat} (q : Fin D -> Q) (mu : Fin D) : Q :=
<(sum nu in univ.erase mu, (add (pfwd (q mu) (q nu)) (pbwd (q mu) (q nu))).w)
- 2 * ((D : Real) - 1) * mPlaq q,
sum nu in univ.erase mu, (add (pfwd (q mu) (q nu)) (pbwd (q mu) (q nu))).x,
sum nu in univ.erase mu, (add (pfwd (q mu) (q nu)) (pbwd (q mu) (q nu))).y,
sum nu in univ.erase mu, (add (pfwd (q mu) (q nu)) (pbwd (q mu) (q nu))).z>
def Quat.sumSkewHexDistinct {D : Nat} (q : Fin D -> Q) : Real :=
(1 / 6 : Real) * sum mu, sum nu in univ.erase mu, sum rho in (univ.erase mu).erase nu,
skewHexQ (q mu) (q nu) (q rho)
-- equals sum_{mu < nu} (r_mu + r_nu) c_{mu,nu} because cross_sq (q mu) (q mu) = 0
def Quat.sumRC {D : Nat} (q : Fin D -> Q) : Real :=
(1 / 2 : Real) * sum mu, sum nu, (rsq (q mu) + rsq (q nu)) * cross_sq (q mu) (q nu)
def tetPstar : Rat :=
((1 : Rat) / 6) * sum mu : Fin 4, sum r : Fin 3, sum c : Fin 3, (tetXiShift mu r c) ^ 2
-- Envelope7/Word4Algebra.lean (Nat-nonneg SOS term, witness checker & integer-cleared NC-SOS engine)
abbrev SosTermZ (m : Nat) := Nat x (Fin m -> Int)
-- first entry Nat enforces nonneg weight by type
def checkWitness (w : Word4) (k : Fin 14) (sigma : Equiv.Perm (Fin 4))
(rev : Bool) (rot : Nat) : Bool :=
let r0 := cycReduce w
let r1 := if rev then r0.reverse else r0
decide ((rotN rot r1).map sigma = canonWords k)
theorem even_deg4_cert_sound_pairsZ {m0 m2 m4 : Nat}
(ws0 : Fin m0 -> Word4) (c0 : Fin m0 -> Fin m0 -> Fin 14) (p0 : Fin 14 -> List (Fin m0 x Fin m0))
(ws2 : Fin m2 -> Word4) (c2 : Fin m2 -> Fin m2 -> Fin 14) (p2 : Fin 14 -> List (Fin m2 x Fin m2))
(ws4 : Fin m4 -> Word4) (c4 : Fin m4 -> Fin m4 -> Fin 14) (p4 : Fin 14 -> List (Fin m4 x Fin m4))
(hp0 : forall k : Fin 14, p0 k = (List.finRange m0).flatMap fun i =>
((List.finRange m0).filter fun j => decide (c0 i j = k)).map fun j => (i, j))
(hp2 : forall k : Fin 14, p2 k = (List.finRange m2).flatMap fun i =>
((List.finRange m2).filter fun j => decide (c2 i j = k)).map fun j => (i, j))
(hp4 : forall k : Fin 14, p4 k = (List.finRange m4).flatMap fun i =>
((List.finRange m4).filter fun j => decide (c4 i j = k)).map fun j => (i, j))
(T : Fin 4 -> M iota) (hT : IsInvFamily T)
(hc0 : forall i j, symAvgTr T ((ws0 i).reverse ++ ws0 j) = symAvgTr T (canonWords (c0 i j)))
(hc2 : forall i j, symAvgTr T ((ws2 i).reverse ++ ws2 j) = symAvgTr T (canonWords (c2 i j)))
(hc4 : forall i j, symAvgTr T ((ws4 i).reverse ++ ws4 j) = symAvgTr T (canonWords (c4 i j)))
(t0 : List (SosTermZ m0)) (t2 : List (SosTermZ m2)) (t4 : List (SosTermZ m4))
(cidZ cplZ chxZ : Int)
(hmatch : forall k : Fin 14,
accumBlockPairsZ p0 1 t0 k + accumBlockPairsZ p2 6 t2 k + accumBlockPairsZ p4 1 t4 k =
if k = 0 then cidZ else if k = 1 then cplZ else if k = 3 then chxZ else 0) :
0 <= (cidZ : Real) * dim iota + ((cplZ : Real) / 12) * pairSum T + ((chxZ : Real) / 24) * hexSum T
-- Envelope7/Degree4Certs.lean (Theorem 1(a) and 1(c), matrix-level on [0,1]^4)
theorem four_cell_deg4_turan_27_16 {N : Nat} (hN : 0 < N)
(U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex)
(hU : forall v mu, U v mu * star (U v mu) = 1 /\ star (U v mu) * U v mu = 1) :
0 <= (177 / 4 : Real) + (-(243 / 4) : Real) * cellPlaqMean4 U + 24 * cellHexMean4 U

23


theorem four_cell_deg4_su3_sharp {N : Nat} (hN : 0 < N)
(U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex)
(hU : forall v mu, U v mu * star (U v mu) = 1 /\ star (U v mu) * U v mu = 1) :
0 <= (316 / 7 : Real) + (-63 : Real) * cellPlaqMean4 U + 24 * cellHexMean4 U
theorem four_cell_su3_new_record_floor {N : Nat} (hN : 0 < N)
(U : V4 -> Fin 4 -> Matrix (Fin N) (Fin N) Complex)
(hU : forall v mu, U v mu * star (U v mu) = 1 /\ star (U v mu) * U v mu = 1)
(hm_lo : -1 <= cellPlaqMean4 U) (hm_hi : cellPlaqMean4 U <= 1)
(hcap : cellShBar4 U <= 6) (Pstar : Real) (hP : 0 <= Pstar) :
-(885923656 : Real) / 85766121 <=
4 * (4 * (1 - cellPlaqMean4 U ^ 3) - cellShBar4 U) + Pstar
-- Envelope7/OddRank4DSU3.lean (Theorem 1(b)-(c), global real-variable bounds)
theorem su3_trace_lower_bound (theta1 theta2 : Real) :
-(3 : Real) / 2 <= Real.cos theta1 + Real.cos theta2 + Real.cos (theta1 + theta2)
theorem deg4_27_16_strictly_beats_paper6_all_odd_rank (c : Real)
(hc_lo : (53 : Real) / 512 < c) (hc_hi : c < 1) :
let m_lin : Real := (59 - 32 * c) / 81
3 * m_lin ^ 2 + 2 * m_lin - (3 - 2 * c) < 0
theorem su3_4d_new_record_floor (m Sh Pstar : Real)
(hm_lo : -1 <= m) (hm_hi : m <= 1) (hcap : Sh <= 6)
(hcert : Sh <= 242 / 21 - (21 / 2 : Real) * m) (hP : 0 <= Pstar) :
-(885923656 : Real) / 85766121 <= 4 * (4 * (1 - m ^ 3) - Sh) + Pstar
-- Envelope7/TetrahedralObstruction.lean (Theorem 2(a)-(c), matrix-level on [0,1]^4)
theorem refute_abelian_nine_fifths :
cellShBar4 tetField - (9 / 5 : Real) * cellSfBar4 tetField = 116 / 135 /\
(4 / 5 : Real) < cellShBar4 tetField - (9 / 5 : Real) * cellSfBar4 tetField /\
(forall alpha : Real, cellShBar4 tetField - alpha * cellSfBar4 tetField <= 8 - 4 * alpha ->
alpha <= 16 / 9) /\ ((16 : Real) / 9 < 9 / 5)
theorem refute_turan_tight_above_16_9_all_N_ge_3 (k : Nat) (hk : 0 < k) :
(forall v mu, tetPlusTuranField k v mu * star (tetPlusTuranField k v mu) = 1 /\
star (tetPlusTuranField k v mu) * tetPlusTuranField k v mu = 1) /\
forall alpha : Real, (16 / 9 : Real) < alpha ->
8 - 4 * alpha < cellShBar4 (tetPlusTuranField k) - alpha * cellSfBar4 (tetPlusTuranField k)
theorem universal_u5_and_u27_obstruction_barrier :
(forall v mu, u5ObstructionField v mu * star (u5ObstructionField v mu) = 1 /\
star (u5ObstructionField v mu) * u5ObstructionField v mu = 1) /\
(forall v mu, u27ObstructionField v mu * star (u27ObstructionField v mu) = 1 /\
star (u27ObstructionField v mu) * u27ObstructionField v mu = 1) /\
cellPlaqMean4 u5ObstructionField = 1 / 2 /\ cellShBar4 u5ObstructionField = 31 / 5 /\
cellPlaqMean4 u27ObstructionField = 14 / 27 /\ cellShBar4 u27ObstructionField = 6 /\
4 * (4 * (1 - cellPlaqMean4 u27ObstructionField ^ 3) - cellShBar4 u27ObstructionField) =
-(201368 : Real) / 19683 /\
4 * (4 * (1 - cellPlaqMean4 u27ObstructionField ^ 3) - cellShBar4 u27ObstructionField) <
-(1023 : Real) / 100
theorem universal_u128_tetrahedral_barrier :
(forall v mu, u128ObstructionField v mu * star (u128ObstructionField v mu) = 1 /\
star (u128ObstructionField v mu) * u128ObstructionField v mu = 1) /\
cellPlaqMean4 u128ObstructionField = 25 / 48 /\ cellShBar4 u128ObstructionField = 6 /\
4 * (4 * (1 - cellPlaqMean4 u128ObstructionField ^ 3) - cellShBar4 u128ObstructionField) =
-(70921 : Real) / 6912 /\
4 * (4 * (1 - cellPlaqMean4 u128ObstructionField ^ 3) - cellShBar4 u128ObstructionField) <
-(1026 : Real) / 100 /\
cellShBar4 tetField = 8 - 2 * (1 + cellPlaqMean4 tetField) * (3 * cellPlaqMean4 tetField - 1)
-- Envelope7/ConstLinkSU2AllD.lean (Theorem 3(a)-(c), raw plaquette/staple & all D >= 3)
theorem Quat.mPlaq_eq (hD : 2 <= D) (hq : forall mu, norm2 (q mu) = 1) :
mPlaq q = 1 - (4 / ((D : Real) * ((D : Real) - 1))) * Eval q
theorem Quat.stapleShift_eq_XiShift (hD : 2 <= D) (hq : forall mu, norm2 (q mu) = 1) (mu : Fin D) :
stapleShift q mu = XiShift q mu
theorem Quat.universal_su2_star_identity_raw (hD : 2 <= D) (hq : forall mu, norm2 (q mu) = 1) :
(1 / 2 : Real) * sum mu : Fin D, norm2 (stapleShift q mu) =
8 * (Rval q * Eval q + 3 * detM q - (4 / (D : Real)) * Eval q ^ 2)

24


theorem Quat.delta_D_su2_exact (hD : 3 <= D) (hq : forall mu, norm2 (q mu) = 1) :
let binom3 : Real := (D : Real) * ((D : Real) - 1) * ((D : Real) - 2) / 6
let Pstar : Real := (1 / 2 : Real) * sum mu : Fin D, norm2 (stapleShift q mu)
4 * binom3 * (1 - (mPlaq q) ^ 3) - sumSkewHexDistinct q + Pstar =
16 * Rval q * Eval q - 8 * sumRC q + 16 * detM q (32 * (2 * (D : Real) - 3) / ((D : Real) * ((D : Real) - 1))) * Eval q ^ 2 +
(128 * ((D : Real) - 2) / (3 * (D : Real) ^ 2 * ((D : Real) - 1) ^ 2)) * Eval q ^ 3
theorem const_link_su2_d3_positivity (R E detM sum_rc : Real)
(hR0 : 0 <= R) (hR3 : R <= 3) (hE0 : 0 <= E) (hE_le : 3 * E <= R ^ 2)
(hdet0 : 0 <= detM) (hschur : 4 * R * E - R ^ 3 <= 9 * detM)
(hrc_R : sum_rc <= R * E) (hrc_2 : sum_rc <= 2 * E) :
0 <= 16 * R * E - 8 * sum_rc + 16 * detM - 16 * E ^ 2 + (32 / 27 : Real) * E ^ 3
theorem const_link_su2_d3_eq_zero_dichotomy (R E detM sum_rc : Real)
(hR0 : 0 <= R) (hR3 : R <= 3) (hE0 : 0 <= E) (hE_le : 3 * E <= R ^ 2)
(hdet0 : 0 <= detM) (hschur : 4 * R * E - R ^ 3 <= 9 * detM)
(hrc_R : sum_rc <= R * E) (hrc_2 : sum_rc <= 2 * E)
(hzero : 16 * R * E - 8 * sum_rc + 16 * detM - 16 * E ^ 2 + (32 / 27 : Real) * E ^ 3 = 0) :
E = 0 \/ (R = 3 /\ E = 3 /\ detM = 1)
theorem const_link_su2_all_D_ge_4_positivity (D : Real) (hD4 : 4 <= D)
(R E detM sum_rc : Real)
(hR0 : 0 <= R) (hRD : R <= D) (hE0 : 0 <= E) (hE_le : 3 * E <= R ^ 2)
(hdet0 : 0 <= detM) (hschur : 4 * R * E - R ^ 3 <= 9 * detM)
(hrc_R : sum_rc <= R * E) (hrc_2 : sum_rc <= 2 * E) :
0 <= 16 * R * E - 8 * sum_rc + 16 * detM (32 * (2 * D - 3) / (D * (D - 1))) * E ^ 2 +
(128 * (D - 2) / (3 * D ^ 2 * (D - 1) ^ 2)) * E ^ 3
theorem const_link_su2_all_D_ge_4_eq_zero_iff (D : Real) (hD4 : 4 <= D)
(R E detM sum_rc : Real)
(hR0 : 0 <= R) (hRD : R <= D) (hE0 : 0 <= E) (hE_le : 3 * E <= R ^ 2)
(hdet0 : 0 <= detM) (hschur : 4 * R * E - R ^ 3 <= 9 * detM)
(hrc_R : sum_rc <= R * E) (hrc_2 : sum_rc <= 2 * E)
(hzero : 16 * R * E - 8 * sum_rc + 16 * detM (32 * (2 * D - 3) / (D * (D - 1))) * E ^ 2 +
(128 * (D - 2) / (3 * D ^ 2 * (D - 1) ^ 2)) * E ^ 3 = 0) :
E = 0
theorem d3_hard_corner_bernstein_lb (a b : Real) (ha0 : 0 <= a) (ha1 : a <= 1)
(hb0 : 0 <= b) (hb1 : b <= 1) :
(9 / 2 : Real) * (1 - a) ^ 6 * b ^ 3 + (32 / 27 : Real) * a ^ 6 * b ^ 3 <=
16 * ((3 - a) - 1) * ((1 / 3 - b / 12) * (3 - a) ^ 2) +
16 * (4 * (3 - a) * ((1 / 3 - b / 12) * (3 - a) ^ 2) - (3 - a) ^ 3) / 9 16 * ((1 / 3 - b / 12) * (3 - a) ^ 2) ^ 2 +
(32 / 27 : Real) * ((1 / 3 - b / 12) * (3 - a) ^ 2) ^ 3
theorem d_ge_4_subcase_C_bernstein (d x : Real) (hd : 0 <= d) (hx0 : 0 <= x) (hx1 : x <= 1) :
0 < 16 * ((2 + x * (2 + d)) - 1) (32 * (2 * (4 + d) - 3) / ((4 + d) * ((4 + d) - 1))) * ((2 + x * (2 + d)) ^ 2 / 4) +
(128 * ((4 + d) - 2) / (3 * (4 + d) ^ 2 * ((4 + d) - 1) ^ 2)) *
((2 + x * (2 + d)) ^ 2 / 4) ^ 2
theorem d_ge_4_subcase_D_bernstein (d x b : Real) (hd : 0 <= d)
(hx0 : 0 <= x) (hx1 : x <= 1) (hb0 : 0 <= b) (hb1 : b <= 1) :
let D : Real := 4 + d; let R : Real := 2 + x * (2 + d); let E : Real := (1 / 3 - b / 12) * R ^ 2
0 < 16 * (R - 1) * E + 16 * (4 * R * E - R ^ 3) / 9 (32 * (2 * D - 3) / (D * (D - 1))) * E ^ 2 +
(128 * (D - 2) / (3 * D ^ 2 * (D - 1) ^ 2)) * E ^ 3
theorem const_link_su2_all_D_ge_4_strict_pos (D R E detM sum_rc : Real) (hD4 : 4 <= D)
(hR0 : 0 <= R) (hRD : R <= D) (hEpos : 0 < E) (hE_le : 3 * E <= R ^ 2)
(hdet0 : 0 <= detM) (hschur : 4 * R * E - R ^ 3 <= 9 * detM)
(hrc_R : sum_rc <= R * E) (hrc_2 : sum_rc <= 2 * E) :
0 < 16 * R * E - 8 * sum_rc + 16 * detM (32 * (2 * D - 3) / (D * (D - 1))) * E ^ 2 +
(128 * (D - 2) / (3 * D ^ 2 * (D - 1) ^ 2)) * E ^ 3
-- Envelope7/Rank3Breakdown.lean (Theorem 4(a)-(c), matrix-level + defect arithmetic)
theorem tetSO3_plaq (mu nu : Fin 4) (h : mu /= nu) :
Matrix.trace (tetSO3 mu * tetSO3 nu * tetSO3 mu * tetSO3 nu) / 3 = (115 : Rat) / 243

25


theorem tetSO3_hex (mu nu rho : Fin 4) (h1 : mu /= nu) (h2 : mu /= rho) (h3 : nu /= rho) (p : Fin 4) :
Matrix.trace (hexWord3 (tetSO3 mu) (tetSO3 nu) (tetSO3 rho) p) / 3 = -(629 : Rat) / 2187
theorem tetSO3_pstar : tetPstar = (16384 : Rat) / 6561
theorem wh_pair_commutators {N : Nat} (X Z : Matrix (Fin N) (Fin N) Complex) (omega : Complex)
(hXu : X * star X = 1 /\ star X * X = 1) (hZu : Z * star Z = 1 /\ star Z * Z = 1)
(homega : omega * star omega = 1) (hXZ : X * Z = omega . (Z * X)) :
(X * Z * star X * star Z = omega . (1 : Matrix (Fin N) (Fin N) Complex)) /\
(X * star Z * star X * Z = (star omega) . (1 : Matrix (Fin N) (Fin N) Complex)) /\
(Z * X * star Z * star X = (star omega) . (1 : Matrix (Fin N) (Fin N) Complex)) /\
(Z * star X * star Z * X = omega . (1 : Matrix (Fin N) (Fin N) Complex))
theorem wh_pair_hexagons {N : Nat} (X Z : Matrix (Fin N) (Fin N) Complex) (omega : Complex)
(hXu : X * star X = 1 /\ star X * X = 1) (hZu : Z * star Z = 1 /\ star Z * Z = 1)
(hXZ : X * Z = omega . (Z * X)) :
(X * star X * Z * star X * X * star Z = 1) /\
(X * X * Z * star X * star X * star Z = (omega ^ 2) . 1) /\
(X * Z * X * star X * star Z * star X = 1)
theorem tetrahedral_so3_4d_negative_defect :
let m : Rat := 115 / 243; let Sh : Rat := 4 * (1 - (-629 / 2187))
Sh = 11264 / 2187 /\
4 * (4 * (1 - m ^ 3) - Sh) + tetPstar = -(54532096 : Rat) / 14348907 /\
4 * (4 * (1 - m ^ 3) - Sh) + tetPstar < -(38 : Rat) / 10
theorem su3_wh_noncommuting_zero :
let U : Fin 4 -> Matrix (Fin 3) (Fin 3) Complex := ![whX3, whZ3, whX3 * whZ3, whX3 * whZ3 * whZ3]
(forall mu, U mu * star (U mu) = 1 /\ star (U mu) * U mu = 1) /\
(forall mu, (U mu).det = 1) /\ U 0 * U 1 /= U 1 * U 0 /\
(let m : Real := -(1 / 2); let Sh : Real := 9 / 2; let Pstar : Real := 0;
4 * (4 * (1 - m ^ 3) - Sh) + Pstar = 0)
theorem suN_wh_all_N_ge_4_negative (N : Nat) (hN : 4 <= N) :
let c : Real := Real.cos (2 * Real.pi / (N : Real))
let m : Real := (1 + 2 * c) / 3; let Sh : Real := 4 * (1 - c ^ 2)
0 <= c /\ c < 1 /\ 4 * (4 * (1 - m ^ 3) - Sh) < 0

C

Complete Rational Certificate Data (cert_B and cert_C1) and
Archive Checksums

To make Theorem 1(a)–(c) self-contained and verifiable directly from this manuscript, we
reproduce all 28 exact rational representative squares (λa , va ) of cert_B (α = 27
16 , P0 = 0, 10
squares in P2 with orbit multiplicity µP2 = 6, 18 squares in P4 with µP4 = 1) and all 51
exact rational representative squares of cert_C1 (α = 74 , 13 squares in P0 , 14 in P2 , 24 in P4 ),
together with the ordered word bases WP0 , WP2 , and WP4 . The deterministic canonicalization
rule generating all 941 trace-equivalence witnesses for (wi , wj ) ∈ WB × WB is: (1) form the
concatenated word wirev · wj ; (2) repeatedly cancel adjacent equal generators (t2µ = 1) and
matching first/last generators (cyclic trace invariance); (3) over all cyclic shifts, word reversal
(using Tµ∗ = Tµ ), and S4 permutations of {0, 1, 2, 3}, select the lexicographically minimal word,
which always lies in {τ0 , . . . , τ13 } (Table 4). The auxiliary diagnostic certificates cert_32 and
cert_A are archived in src/certs_exact.py and lean/Envelope7/Degree4Certs.lean with the
exact SHA-256 checksums and toolchain versions pinned below.
-- Toolchain & Mathlib4 Pinning
lean-toolchain: leanprover/lean4:v4.36.0
mathlib4 rev:
fc4f59e577feb1a4956671bc04ac18aaaf8cd842
-- SHA-256 Archive Checksums (all 3 Python files and all 8 Lean files; 64 hex chars each)
src/certs_exact.py:
e7ee39fef0b30082e8cc362fa5bf827d9bcde5079f17435091ee53ef5612a38c
src/verify_zero_float.py:
87fa1a1598c63b57f57cf610ac55de6a073e2927f5610d00e635bae1534d254f
tests/test_verify_zero_float.py:

26


5babd9a9942c94c03a8a970cb656c5bb81958184a5661f90e4a28f53943a5bd1
lean/Audit.lean:
a8279bc261ad51b57ab9c683057684f572e58e47b2047754d789bcbf4c65a3ab
lean/Envelope7.lean:
5a87ce7ac1e36d7f42422bc162618dd3bbc67a1eba2367a77e04ac20df3d0c9c
lean/Envelope7/Word4Algebra.lean:
24fcedd5c60cb7c43a2da38ca31ac1c19536456e07ff59c3a4d7712a9222834e
lean/Envelope7/OddRank4DSU3.lean:
60c04ca05045c70a67fecebb060bc5df86fd3cb4a987698f68fc650ef6d016d8
lean/Envelope7/Degree4Certs.lean:
09afb7f0718f5d25ca05c7d693134fd0c0896d79bf3d24c8a0803eab41ffc2c1
lean/Envelope7/ConstLinkSU2AllD.lean:
19de7a1c809fe3cc70d2450a3e2fa77a0610deeff550f1d596268f15da0f4118
lean/Envelope7/TetrahedralObstruction.lean:
a4885670142f107e8ae5d47f2724ef8156b3210543571f27c831e7ada45d58ed
lean/Envelope7/Rank3Breakdown.lean:
086e0b6d7975c989bbd1702c431c98290190f667bb48f880d6ff02796eb0aa46
-- Ordered Word Bases for cert_B (P0 = 0)
W_P2 = [(0,1),(1,0),(0,2,1,2),(0,3,1,3),(1,2,0,2),(1,3,0,3),(2,0,1,2),
(2,0,2,1),(2,1,0,2),(2,1,2,0),(3,0,1,3),(3,0,3,1),(3,1,0,3),(3,1,3,0)]
W_P4 = [(0,1,2,3),(0,1,3,2),(0,2,1,3),(0,2,3,1),(0,3,1,2),(0,3,2,1),
(1,0,2,3),(1,0,3,2),(1,2,0,3),(1,2,3,0),(1,3,0,2),(1,3,2,0),
(2,0,1,3),(2,0,3,1),(2,1,0,3),(2,1,3,0),(2,3,0,1),(2,3,1,0),
(3,0,1,2),(3,0,2,1),(3,1,0,2),(3,1,2,0),(3,2,0,1),(3,2,1,0)]
-- cert_B Block P2 (10 representative squares, orbit multiplicity mu_P2 = 6)
P2[ 1] 1/62259200
[-1738,-1738,2432,2432,2432,2432,-869,-704,-869,-704,
-869,-704,-869,-704]
P2[ 2] 1/82368921600
[-82730,-82730,0,0,0,0,-41365,84672,-41365,84672,
-41365,84672,-41365,84672]
P2[ 3] 918551/1083801600 [2,2,0,0,0,0,1,0,1,0,1,0,1,0]
P2[ 4] 1/6886400
[0,0,538,-538,538,-538,-427,352,-427,352,427,-352,427,-352]
P2[ 5] 1/61986208000
[0,0,0,0,0,0,-20797,36005,-20797,36005,20797,-36005,20797,-36005]
P2[ 6] 272571/921728000
[0,0,0,0,0,0,1,0,1,0,-1,0,-1,0]
P2[ 7] 1/121241600
[9472,-9472,-2469,-2469,2469,2469,224,-2491,-224,2491,
224,-2491,-224,2491]
P2[ 8] 1/834224531046400 [0,0,6880679,6880679,-6880679,-6880679,-730400,-6150279,
730400,6150279,-730400,-6150279,730400,6150279]
P2[ 9] 6503421/880726912 [0,0,0,0,0,0,1,-1,-1,1,1,-1,-1,1]
P2[10] 9/640
[0,0,0,0,0,0,1,0,-1,0,-1,0,1,0]
-- cert_B Block P4 (18 representative squares, orbit multiplicity mu_P4 = 1)
P4[ 1] 239/19200
[1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
P4[ 2] 4321/25600
[1,0,-1,0,-1,1,0,1,-1,1,-1,0,0,-1,1,-1,1,0,1,-1,0,-1,0,1]
P4[ 3] 4321/76800
[-1,2,-1,2,-1,-1,2,-1,-1,-1,-1,2,2,-1,-1,-1,-1,2,-1,-1,2,-1,2,-1]
P4[ 4] 1/247142400
[4827,4827,-2165,2352,-2165,2352,-4827,-4827,2165,-2352,
2165,-2352,-6992,-2475,6992,2475,4517,-4517,-6992,-2475,
6992,2475,4517,-4517]
P4[ 5] 1/506955049420800 [0,0,2051267,-251409,2051267,-251409,0,0,-2051267,251409,
-2051267,251409,2051267,-251409,-2051267,251409,-2302676,2302676,
2051267,-251409,-2051267,251409,-2302676,2302676]
P4[ 6] 8279797/6564054400 [0,0,0,1,0,1,0,0,0,-1,0,-1,0,1,0,-1,1,-1,0,1,0,-1,1,-1]
P4[ 7] 1/4510310400
[-23271,-197,29364,17827,17348,-17263,-23271,-197,29364,17827,
17348,-17263,-6093,-17630,-6093,-17630,-85,-85,5529,-29082,
5529,-29082,23553,23553]
P4[ 8] 1/9251850883276800 [6153801,-1283429,0,3718615,-3334696,7821149,6153801,-1283429,0,
3718615,-3334696,7821149,-6153801,-2435186,-6153801,-2435186,
-4486453,-4486453,-5385963,5769882,-5385963,5769882,-383919,-383919]
P4[ 9] 8279797/19692163200 [0,2,0,-1,2,-1,0,2,0,-1,2,-1,0,-1,0,-1,-1,-1,2,-1,2,-1,-1,-1]
P4[10] 1/206131200
[-1807,5368,-1807,5368,-5199,-5199,-1807,5368,-1807,5368,
-5199,-5199,-1807,5368,-1807,5368,-5199,-5199,
1638,1638,1638,1638,1638,1638]
P4[11] 1/337131494092800 [-451505,0,-451505,0,1635519,1635519,-451505,0,-451505,0,
1635519,1635519,-451505,0,-451505,0,1635519,1635519,
-1184014,-1184014,-1184014,-1184014,-1184014,-1184014]
P4[12] 8279797/7850491200 [1,0,1,0,0,0,1,0,1,0,0,0,1,0,1,0,0,0,-1,-1,-1,-1,-1,-1]
P4[13] 7/67788800
[-637,637,1324,-687,-1324,687,-637,637,1324,-687,-1324,687,
-687,50,-687,50,637,637,687,-50,687,-50,-637,-637]
P4[14] 3044797/67788800
[1,-1,0,-1,0,1,1,-1,0,-1,0,1,-1,2,-1,2,-1,-1,1,-2,1,-2,1,1]
P4[15] 7/519628800
[3383,-2105,733,-94,733,-2650,-3383,2105,-733,94,-733,2650,
-2650,2011,2650,-2011,-3383,3383,-94,2011,94,-2011,2105,-2105]
P4[16] 3044797/519628800 [0,4,-3,5,-3,-3,0,-4,3,-5,3,3,-3,1,3,-1,0,0,5,1,-5,-1,-4,4]

27


P4[17] 7/25420800
P4[18] 3044797/25420800

[-25,662,25,-662,25,-25,25,-662,-25,662,-25,25,
-25,662,25,-662,25,-25,-662,662,662,-662,-662,662]
[1,0,-1,0,-1,1,-1,0,1,0,1,-1,1,0,-1,0,-1,1,0,0,0,0,0,0]

-- Ordered Word Basis W_P0 (13 words; W_P2 and W_P4 are listed above)
W_P0 = [(),(0,1,0,1),(0,2,0,2),(0,3,0,3),(1,0,1,0),(1,2,1,2),(1,3,1,3),
(2,0,2,0),(2,1,2,1),(2,3,2,3),(3,0,3,0),(3,1,3,1),(3,2,3,2)]
-- cert_C1 Block P0 (13 representative squares, orbit multiplicity mu_P0 = 1)
P0[ 1] 11/600000
[0,1,1,1,1,1,1,1,1,1,1,1,1]
P0[ 2] 1/5000
[1,0,0,0,0,0,0,0,0,0,0,0,0]
P0[ 3] 11/400000
[0,1,-1,0,1,0,-1,-1,0,1,0,-1,1]
P0[ 4] 11/1200000
[0,1,1,-2,1,-2,1,1,-2,1,-2,1,1]
P0[ 5] 1/32101600000
[0,26754,40127,40127,-26754,-40127,-40127,13373,-13373,0,
13373,-13373,0]
P0[ 6] 1431339/32101600
[0,1,0,0,-1,0,0,-1,1,0,-1,1,0]
P0[ 7] 1/353143200000
[0,-53500,147143,13381,-53500,147143,13381,-93643,-93643,
-26762,-66881,-66881,133762]
P0[ 8] 477113/117714400
[0,3,0,2,3,0,2,-3,-3,-4,1,1,-2]
P0[ 9] 1/24077400000
[0,-13375,-13375,40129,-13375,-13375,40129,-13375,-13375,
40129,-13379,-13379,-13379]
P0[10] 477113/32103200
[0,1,1,0,1,1,0,1,1,0,-2,-2,-2]
P0[11] 9/800000
[0,0,1,-1,0,1,-1,-1,-1,2,1,1,-2]
P0[12] 3/800000
[0,2,1,-3,-2,-1,3,-1,1,0,3,-3,0]
P0[13] 3/100000
[0,1,-1,0,-1,1,0,1,-1,0,0,0,0]
-- cert_C1 Block P2 (14 representative squares, orbit multiplicity mu_P2 = 6)
P2[ 1] 1/32181290400000
[-1655682,-1655682,1915553,1915553,1915553,1915553,-826098,
-258636,-826098,-258636,-826098,-258636,-826098,-258636]
P2[ 2] 1/1825480071798171000000
[-14284464836,-14284464836,0,0,0,0,-7127034648,14294671605,
-7127034648,14294671605,-7127034648,14294671605,
-7127034648,14294671605]
P2[ 3] 1/178281264190584573500000
[2332247443,2332247443,0,0,0,0,3367404489,0,3367404489,0,
3367404489,0,3367404489,0]
P2[ 4] 114759358277/673480897800000
[1,1,0,0,0,0,0,0,0,0,0,0,0,0]
P2[ 5] 1/206880000
[0,0,-2575,2575,-2575,2575,2586,-2576,2586,-2576,-2586,2576,
-2586,2576]
P2[ 6] 1/329081688600000 [0,0,181793,-181793,181793,-181793,0,75971,0,75971,0,-75971,
0,-75971]
P2[ 7] 1690079/27268950000
[0,0,0,0,0,0,0,1,0,1,0,-1,0,-1]
P2[ 8] 1/102249600000
[255624,-255624,-60565,-60565,60565,60565,10338,-60548,
-10338,60548,10338,-60548,-10338,60548]
P2[ 9] 1/18052200179286400000
[0,0,-464537717,-464537717,464537717,464537717,1059301954,
-464013156,-1059301954,464013156,1059301954,-464013156,
-1059301954,464013156]
P2[10] 1/3151317725277877943272200000
[0,0,-9883147265710,-9883147265710,9883147265710,
9883147265710,0,9916334410531,0,-9916334410531,0,
9916334410531,0,-9916334410531]
P2[11] 4889798682324749/41648604524230200000
[0,0,1,1,-1,-1,0,0,0,0,0,0,0,0]
P2[12] 1/8800000
[0,0,1,-1,-1,1,22,0,-22,0,-22,0,22,0]
P2[13] 1/434557200000
[0,0,4703,-4703,-4703,4703,0,462,0,-462,0,-462,0,462]
P2[14] 8373/188120000
[0,0,0,0,0,0,0,1,0,-1,0,-1,0,1]
-- cert_C1 Block P4 (24 representative squares, orbit multiplicity mu_P4 = 1)
P4[ 1] 319/30000
[1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
P4[ 2] 1/100000
[1,-1,-1,1,1,-1,-1,1,1,-1,-1,1,1,-1,-1,1,1,-1,-1,1,1,-1,-1,
1]
P4[ 3] 1/24209200000
[60523,21,-60523,-21,-60502,60502,21,60523,-60502,60502,
-60523,-21,-21,-60523,60502,-60502,60523,21,60502,-60502,
-21,-60523,21,60523]
P4[ 4] 21161/1210460000
[0,1,0,-1,1,-1,1,0,1,-1,0,-1,-1,0,-1,1,0,1,-1,1,-1,0,1,0]
P4[ 5] 1/11616720000
[-24191,48403,-24191,48403,-24212,-24212,48403,-24191,
-24212,-24212,-24191,48403,48403,-24191,-24212,-24212,
-24191,48403,-24212,-24212,48403,-24191,48403,-24191]
P4[ 6] 63483/4840300000
[1,0,1,0,-1,-1,0,1,-1,-1,1,0,0,1,-1,-1,1,0,-1,-1,0,1,0,1]
P4[ 7] 1/47630400000
[59538,59538,-29513,29719,-29513,29719,-59538,-59538,29513,

28


-29719,29513,-29719,-89051,-29819,89051,29819,59232,-59232,
-89051,-29819,89051,29819,59232,-59232]
P4[ 8] 1/111729153691200000
[0,0,2345753,340259,2345753,340259,0,0,-2345753,-340259,
-2345753,-340259,2345753,340259,-2345753,-340259,-2005494,
2005494,2345753,340259,-2345753,-340259,-2005494,2005494]
P4[ 9] 3996293/234575300000
[0,0,0,1,0,1,0,0,0,-1,0,-1,0,1,0,-1,1,-1,0,1,0,-1,1,-1]
[-295979,-261,370873,223014,222023,-221554,-295979,-261,
370873,223014,222023,-221554,-74894,-222753,-74894,-222753,
-469,-469,73434,-370143,73434,-370143,296709,296709]
P4[11] 1/19085877897237600000
[5083287,21442513,0,-8179613,19748084,-4790755,5083287,
21442513,0,-8179613,19748084,-4790755,-5083287,-13262900,
-5083287,-13262900,-14957329,-14957329,18053655,-6485184,
18053655,-6485184,-11568471,-11568471]
P4[12] 3996293/6432753900000
[6,0,0,3,-2,7,6,0,0,3,-2,7,-6,-3,-6,-3,-5,-5,-4,5,-4,5,-1,
-1]
P4[13] 1/40100400000
[22147,-66611,22147,-66611,66834,66834,22147,-66611,22147,
-66611,66834,66834,22147,-66611,22147,-66611,66834,66834,
-22370,-22370,-22370,-22370,-22370,-22370]
P4[14] 1/56967390147600000
[-861907,1420619,-861907,1420619,0,0,-861907,1420619,
-861907,1420619,0,0,-861907,1420619,-861907,1420619,0,0,
-558712,-558712,-558712,-558712,-558712,-558712]
P4[15] 3996293/213092850000
[1,0,1,0,0,0,1,0,1,0,0,0,1,0,1,0,0,0,-1,-1,-1,-1,-1,-1]
P4[16] 1/129039200000
[-75271,75271,161299,-86168,-161299,86168,-75271,75271,
161299,-86168,-161299,86168,-86028,10897,-86028,10897,
75131,75131,86028,-10897,86028,-10897,-75131,-75131]
P4[17] 1/837529160515756000000
[-6477080083,6477080083,0,6490501805,0,-6490501805,
-6477080083,6477080083,0,6490501805,0,-6490501805,
6477080083,-12967581888,6477080083,-12967581888,6490501805,
6490501805,-6477080083,12967581888,-6477080083,12967581888,
-6490501805,-6490501805]
P4[18] 28969069683/649050180500000
[1,-1,0,0,0,0,1,-1,0,0,0,0,-1,1,-1,1,0,0,1,-1,1,-1,0,0]
P4[19] 1/1008235200000
[-269254,420098,-247313,322735,-247909,21643,269254,-420098,
247313,-322735,247909,-21643,21941,-97363,-21941,97363,
269552,-269552,323033,-96767,-323033,96767,-419800,419800]
P4[20] 1/1633162997894265600000
[12958587424,0,-3245239603,9724533315,-3237782607,
-16200098529,-12958587424,0,3245239603,-9724533315,
3237782607,16200098529,-16203827027,9724533315,16203827027,
-9724533315,-12962315922,12962315922,9720804817,9717076319,
-9720804817,-9717076319,-3728498,3728498]
P4[21] 9656356561/2591717484800000
[0,0,3,-3,-1,1,0,0,-3,3,1,-1,3,-3,-3,3,2,-2,-1,1,1,-1,2,-2]
P4[22] 1/48463200000
[80772,-5444,-80772,5444,-80693,80693,-80772,5444,80772,
-5444,80693,-80693,80772,-5444,-80772,5444,-80693,80693,
5523,-5523,-5523,5523,5523,-5523]
P4[23] 1/4906364172240600000
[0,809911714,0,-809911714,-562127,562127,0,-809911714,0,
809911714,562127,-562127,0,809911714,0,-809911714,-562127,
562127,-810473841,810473841,810473841,-810473841,
-810473841,810473841]
P4[24] 9656356561/323964685600000
[0,0,0,0,1,-1,0,0,0,0,-1,1,0,0,0,0,1,-1,1,-1,-1,1,1,-1]
P4[10] 1/890095200000

-- =====================================================================================
-- COMPLETE BERNSTEIN COEFFICIENT TABLES FOR THEOREM 3(b)-(c) (ConstLinkSU2AllD.lean)
-- =====================================================================================
-- 1. D = 3 Subcase D: Exact Bivariate Bernstein Expansion of P_D(a,b) (u=1-a, v=1-b)
-All 28 coefficients of a^p u^(6-p) b^q v^(3-q) (only (0,0) and (1,0) vanish):
(0,0): 0
(1,0): 0
(0,3): 9/2
(6,3): 32/27
+ (8) * u ^ 6 * b * v ^ 2
+ (13) * u ^ 6 * b ^ 2 * v
+ (44) * a * u ^ 5 * b * v ^ 2
+ (70) * a * u ^ 5 * b ^ 2 * v
+ (24) * a * u ^ 5 * b ^ 3
+ (16 / 3) * a ^ 2 * u ^ 4 * v ^ 3

29


+ (108) * a ^ 2 * u ^ 4 * b * v ^ 2
+ (159) * a ^ 2 * u ^ 4 * b ^ 2 * v
+ (53) * a ^ 2 * u ^ 4 * b ^ 3
+ (352 / 27) * a ^ 3 * u ^ 3 * v ^ 3
+ (3676 / 27) * a ^ 3 * u ^ 3 * b * v ^ 2
+ (5024 / 27) * a ^ 3 * u ^ 3 * b ^ 2 * v
+ (60) * a ^ 3 * u ^ 3 * b ^ 3
+ (304 / 27) * a ^ 4 * u ^ 2 * v ^ 3
+ (268 / 3) * a ^ 4 * u ^ 2 * b * v ^ 2
+ (1040 / 9) * a ^ 4 * u ^ 2 * b ^ 2 * v
+ (36) * a ^ 4 * u ^ 2 * b ^ 3
+ (320 / 81) * a ^ 5 * u * v ^ 3
+ (256 / 9) * a ^ 5 * u * b * v ^ 2
+ (320 / 9) * a ^ 5 * u * b ^ 2 * v
+ (32 / 3) * a ^ 5 * u * b ^ 3
+ (320 / 729) * a ^ 6 * v ^ 3
+ (272 / 81) * a ^ 6 * b * v ^ 2
+ (112 / 27) * a ^ 6 * b ^ 2 * v
-- 2. D >= 4 Subcase C: Exact Bernstein Expansion of 3*D^2*(D-1)^2 * g_C(R^2/4)
-(D = 4 + d, R = 2 + x*(2 + d), u = 1 - x; all 5 polynomials > 0 for d >= 0):
(48 * d ^ 4 + 480 * d ^ 3 + 1680 * d ^ 2 + 2528 * d + 1408) * u ^ 4
(48 * d ^ 5 + 768 * d ^ 4 + 4560 * d ^ 3 + 12736 * d ^ 2 + 17088 * d + 8960)
* x * u ^ 3
(96 * d ^ 5 + 1368 * d ^ 4 + 7560 * d ^ 3 + 20352 * d ^ 2 + 26976 * d + 14208)
* x ^ 2 * u ^ 2
(48 * d ^ 5 + 688 * d ^ 4 + 3872 * d ^ 3 + 10752 * d ^ 2 + 14848 * d + 8192)
* x ^ 3 * u
(8 * d ^ 5 + 120 * d ^ 4 + 712 * d ^ 3 + 2096 * d ^ 2 + 3072 * d + 1792) * x ^ 4
-- 3. D >= 4 Subcase D: Exact Remainder 81*D^2*(D-1)^2*P_D - 38016*(u^6+x^6)*(v^3+b^3)
-(D = 4 + d, R = 2 + x*(2 + d), E = (1/3 - b/12)*R^2, u = 1 - x, v = 1 - b;
-every monomial x^p u^(6-p) b^q v^(3-q) has strictly nonnegative d-polynomial,
-giving total minimum constant term 38016 at (p,q) = (0,3)):
[u ^ 6 * v ^ 3] 2112 * d ^ 4 + 20352 * d ^ 3 + 66624 * d ^ 2 + 91136 * d + 6016
[u ^ 6 * b * v ^ 2]:
5520 * d ^ 4 + 54240 * d ^ 3 + 184080 * d ^ 2 + 266112 * d + 140544
[u ^ 6 * b ^ 2 * v]:
4704 * d ^ 4 + 46848 * d ^ 3 + 162816 * d ^ 2 + 243360 * d + 134784
[u ^ 6 * b ^ 3] 1296 * d ^ 4 + 12960 * d ^ 3 + 45360 * d ^ 2 + 68256 * d
[x * u ^ 5 * v ^ 3]:
4032 * d ^ 5 + 58752 * d ^ 4 + 317376 * d ^ 3 + 796416 * d ^ 2 + 940032 * d +
417792
[x * u ^ 5 * b * v ^ 2]:
10656 * d ^ 5 + 157536 * d ^ 4 + 871776 * d ^ 3 + 2270880 * d ^ 2 + 2831616 * d +
1368576
[x * u ^ 5 * b ^ 2 * v]:
9216 * d ^ 5 + 137664 * d ^ 4 + 774720 * d ^ 3 + 2068416 * d ^ 2 + 2666304 * d +
1347840
[x * u ^ 5 * b ^ 3]:
2592 * d ^ 5 + 38880 * d ^ 4 + 220320 * d ^ 3 + 593568 * d ^ 2 + 772416 * d +
393984
[x ^ 2 * u ^ 4 * v ^ 3]:
2448 * d ^ 6 + 50400 * d ^ 5 + 401040 * d ^ 4 + 1587072 * d ^ 3 +
3308160 * d ^ 2 + 3466752 * d + 1425408
[x ^ 2 * u ^ 4 * b * v ^ 2]:
6516 * d ^ 6 + 136008 * d ^ 5 + 1104948 * d ^ 4 + 4505616 * d ^ 3 +
9799488 * d ^ 2 + 10902528 * d + 4893696
[x ^ 2 * u ^ 4 * b ^ 2 * v]:
5688 * d ^ 6 + 119952 * d ^ 5 + 989352 * d ^ 4 + 4119120 * d ^ 3 +
9209952 * d ^ 2 + 10615968 * d + 4987008
[x ^ 2 * u ^ 4 * b ^ 3]:
1620 * d ^ 6 + 34344 * d ^ 5 + 285444 * d ^ 4 + 1200096 * d ^ 3 +
2713824 * d ^ 2 + 3164832 * d + 1503360
[x ^ 3 * u ^ 3 * v ^ 3]:
480 * d ^ 7 + 14784 * d ^ 6 + 170976 * d ^ 5 + 1000832 * d ^ 4 +
3256576 * d ^ 3 + 5944320 * d ^ 2 + 5672960 * d + 2179072
[x ^ 3 * u ^ 3 * b * v ^ 2]:
1284 * d ^ 7 + 40224 * d ^ 6 + 475908 * d ^ 5 + 2870280 * d ^ 4 +
9715824 * d ^ 3 + 18697248 * d ^ 2 + 19169280 * d + 8151552
[x ^ 3 * u ^ 3 * b ^ 2 * v]:
1128 * d ^ 7 + 35808 * d ^ 6 + 430968 * d ^ 5 + 2655360 * d ^ 4 +
9229824 * d ^ 3 + 18351360 * d ^ 2 + 19574784 * d + 8736768

30


[x ^ 3 * u ^ 3 * b ^ 3]:
324 * d ^ 7 + 10368 * d ^ 6 + 126036 * d ^ 5 + 785592 * d ^ 4 + 2766096 * d ^ 3 +
5575392 * d ^ 2 + 6027264 * d + 2723328
[x ^ 4 * u ^ 2 * v ^ 3]:
864 * d ^ 7 + 19584 * d ^ 6 + 183936 * d ^ 5 + 925920 * d ^ 4 + 2692608 * d ^ 3 +
4517184 * d ^ 2 + 4041216 * d + 1471488
[x ^ 4 * u ^ 2 * b * v ^ 2]:
2412 * d ^ 7 + 56376 * d ^ 6 + 549036 * d ^ 5 + 2889072 * d ^ 4 +
8883216 * d ^ 3 + 16009776 * d ^ 2 + 15737472 * d + 6531840
[x ^ 4 * u ^ 2 * b ^ 2 * v]:
2196 * d ^ 7 + 52506 * d ^ 6 + 524466 * d ^ 5 + 2840760 * d ^ 4 +
9031248 * d ^ 3 + 16915680 * d ^ 2 + 17376768 * d + 7589376
[x ^ 4 * u ^ 2 * b ^ 3]:
648 * d ^ 7 + 15714 * d ^ 6 + 159246 * d ^ 5 + 875448 * d ^ 4 + 2825280 * d ^ 3 +
5369328 * d ^ 2 + 5588352 * d + 2467584
[x ^ 5 * u * v ^ 3]:
288 * d ^ 7 + 6144 * d ^ 6 + 54816 * d ^ 5 + 264576 * d ^ 4 + 744768 * d ^ 3 +
1220352 * d ^ 2 + 1072128 * d + 380928
[x ^ 5 * u * b * v ^ 2]:
972 * d ^ 7 + 21600 * d ^ 6 + 202572 * d ^ 5 + 1039896 * d ^ 4 +
3160944 * d ^ 3 + 5705280 * d ^ 2 + 5679360 * d + 2405376
[x ^ 5 * u * b ^ 2 * v]:
1008 * d ^ 7 + 22932 * d ^ 6 + 220860 * d ^ 5 + 1168272 * d ^ 4 +
3671712 * d ^ 3 + 6873984 * d ^ 2 + 7119360 * d + 3151872
[x ^ 5 * u * b ^ 3]:
324 * d ^ 7 + 7452 * d ^ 6 + 72576 * d ^ 5 + 388152 * d ^ 4 + 1232496 * d ^ 3 +
2327616 * d ^ 2 + 2426112 * d + 1078272
[x ^ 6 * v ^ 3]:
32 * d ^ 7 + 688 * d ^ 6 + 6240 * d ^ 5 + 30928 * d ^ 4 + 90368 * d ^ 3 +
155136 * d ^ 2 + 143360 * d + 15232
[x ^ 6 * b * v ^ 2]:
132 * d ^ 7 + 2964 * d ^ 6 + 28284 * d ^ 5 + 148812 * d ^ 4 + 466752 * d ^ 3 +
873600 * d ^ 2 + 903168 * d + 396288
[x ^ 6 * b ^ 2 * v]:
156 * d ^ 7 + 3570 * d ^ 6 + 34770 * d ^ 5 + 186960 * d ^ 4 + 600000 * d ^ 3 +
1150464 * d ^ 2 + 1221120 * d + 552960
[x ^ 6 * b ^ 3]:
54 * d ^ 7 + 1242 * d ^ 6 + 12150 * d ^ 5 + 65556 * d ^ 4 + 210816 * d ^ 3 +
404352 * d ^ 2 + 428544 * d + 155520

References
[1] L. Eriksson, Universal non-abelian four-dimensional spectral-envelope gap, exact −448/27 Z2
Yang-Mills crystal, 3D −9/2 rigidity, and even-dimensional Turán crystals, AIRR.SCIENCE
Archive, ARR-2026-3WW6NMXAKE8H5RH4 (December 2026).
[2] L. Eriksson, Asymptotically exact all-dimension non-abelian envelope rigidity, odd-rank
SU(2k + 1) separation, unconditional 4D Z2 exactness, and Cauchy-Binet positivity of traceless SU(2) gauge fields, AIRR.SCIENCE Archive, ARR-2026-0QX7AHEHNQ9M3TDG (December
2026).
[3] L. Eriksson, Exact All-Dimension Non-Abelian Envelope Rigidity via Non-Commutative Sumof-Squares, Self-Contained Odd-Rank SU(2k + 1) Floors, and General Constant-Link SU(2)
Positivity, AIRR.SCIENCE Archive, ARR-2026-4PWK6H0XFB9BGSPA (December 2026).
[4] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[5] J. W. Helton and S. A. McCullough, A Positivstellensatz for non-commutative polynomials,
Trans. Amer. Math. Soc. 356 (2004), no. 9, 3721–3737.
[6] M. Navascués, S. Pironio, and A. Acín, A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations, New J. Phys. 10 (2008), 073013.
[7] S. Burgdorf, I. Klep, and J. Povh, Optimization of Polynomials in Non-Commuting Variables,
SpringerBriefs in Mathematics, Springer (2016).
31


[8] I. Klep, V. Magron, and J. Volčič, Optimization over trace polynomials, Ann. Henri Poincaré
23 (2022), 67–100.
[9] P. D. Anderson and M. Kruczenski, Loop equations and bootstrap methods in the lattice,
Nucl. Phys. B 921 (2017), 702–726.
[10] V. Kazakov and Z. Zheng, Bootstrap for lattice Yang-Mills theory, Phys. Rev. D 107 (2023),
L051501.
[11] G. H. Hardy, J. E. Littlewood, and G. Pólya, Inequalities, Cambridge University Press
(1934).
[12] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in:
Automated Deduction (CADE 28), Lecture Notes in Comput. Sci. 12699, Springer (2021),
625–635.
[13] The mathlib Community, The Lean mathematical library, in: Proc. 9th ACM SIGPLAN
Int. Conf. on Certified Programs and Proofs (CPP 2020), 367–381.

32
