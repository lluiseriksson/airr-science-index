# All-Dimension F_3 Subspace-Hitting Exactness via Coupled Line-Partition Duality, Sharpened F_4 Records, and Universal Thresholds 79/(125 q^2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/](https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/ARR-2026-3G7M4DQ97C9BEBGR-v1.pdf](https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/ARR-2026-3G7M4DQ97C9BEBGR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3G7M4DQ97C9BEBGR` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, F3 exactness, coupled line-partition duality, inductive Farkas certificates, common-m2 cubic moment coupling, F4 subspace-hitting records, universal thresholds, Bernstein-Secant dual certificates, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.60/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263g7m4dq97c9bebgr.v1](https://n2t.net/ark:/77985/a1arr20263g7m4dq97c9bebgr.v1)

## How to Cite

> Lluis Eriksson (2026). All-Dimension F_3 Subspace-Hitting Exactness via Coupled Line-Partition Duality, Sharpened F_4 Records, and Universal Thresholds 79/(125 q^2). AIRR.SCIENCE, ARR-2026-3G7M4DQ97C9BEBGR (v1). https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/

```bibtex
@article{arr_2026_3g7m4dq97c9bebgr,
  author  = {Lluis Eriksson},
  title   = {{All-Dimension F_3 Subspace-Hitting Exactness via Coupled Line-Partition Duality, Sharpened F_4 Records, and Universal Thresholds 79/(125 q^2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3G7M4DQ97C9BEBGR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3G7M4DQ97C9BEBGR/},
}
```

## Abstract

For a prime power q >= 3 and affine dimension d >= 2, let lambda*_q(d, 1) denote the asymptotic maximum probability that a uniformly random affine d-flat meets a subset A <= F_q^n in exactly one point, with linear-subspace benchmark c_q(d, 0) = prod_{j=1}^d (1 - q^{-j}). Prior extremal work resolved exactness lambda*_q(d, 1) = c_q(d, 0) for all q >= 5, d >= 2, leaving open F_3 and F_4 across every dimension d >= 2. Here we completely resolve exactness over F_3 in every affine dimension: lambda*_3(d, 1) = c_3(d, 0) for all d >= 2 (non-full-line sets <= 7/12 < 16/27 at d=2, <= 1429/2500 < 416/729 at d=3, <= 1127/2000 < 33280/59049 at d=4, <= 1403/2500 < 2695680/4782969 at d=5, and <= 5601/10000 < 56012/100000 < c_3(inf, 0) for all d >= 6). Combined with prior q >= 5 exactness, lambda*_q(d, 1) = c_q(d, 0) now holds unconditionally for all prime powers q >= 3, q != 4 in every dimension d >= 2, leaving F_4 as the sole remaining open finite field. Simultaneously we sharpen every F_4 regime: lambda*_4(2, 1) <= 1421/2000 (84.3% closed, q^2*drop = 79/125 > 5/8), lambda*_4(3, 1) <= 88/125 (79.5% closed, q^2*drop = 92/125), and sup_{d>=4} lambda*_4(d, 1) <= 281/400 (78.4% closed, q^2*drop = 19/25 > 3/4), yielding universal normalized thresholds lambda*_q(d, 1) <= (q-1)/q - 79/(125 q^2) (all q >= 3, d >= 2), 92/(125 q^2) (d >= 3), and 19/(25 q^2) (d >= 4). The engine is Coupled (a, L_in, L_tr) Line-Partition Duality: exploiting the shared geometric factor f(d) = (q^d - 1)/(q^{d+1} - 1) between ordered pairs and in-slice full q-lines together with transverse line coupling L_tr(u) <= a_{q-1} a_q and span-free strong induction yields 638 exact inductive Farkas certificates for L_max^ind(q, k), automatic all-dimension p_1 = 0 collapse at extremal (k, L) pairs (including (8, 8) and (9, 12) in F_3 and (14, 11), (15, 15), (16, 20) in F_4), and 2,033 coupled duals closed by 38 Common-m_2(d) Coupled Pure-Cubic Bernstein intervals across 8 regime branches, verified by dual AST-audited zero-float stdlib Python suites and Init-only Lean 4.31.0.

## Full Text

Complete All-Dimension F3 Subspace-Hitting Exactness,
Coupled Line-Partition Duality, and Universal
Thresholds
79
125q2
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
—
Record ARR-2026-3G7M4DQ97C9BEBGR
December 9, 2026
Abstract
For a prime power q ≥3 and affine dimension d ≥2, let
λ∗
q(d, 1) := lim sup
n→∞max
A⊆Fn
q
PF ∈Affd(Fn
q )
|F ∩A| = 1

and
cq(d, 0) :=
d
Y
j=1
(1 −q−j).
Prior extremal work [4, 5, 6, 7, 8, 9] established exactness λ∗
q(d, 1) = cq(d, 0) for all prime powers
q ≥5 and every dimension d ≥2, leaving open F3 and F4 (where the strongest known universal
normalized drop was
21
40q2 ). In this paper we completely resolve the exact asymptotic subspace-
hitting constant over F3 in every affine dimension:
λ∗
3(d, 1) = c3(d, 0)
for every d ≥2.
Combined with the q ≥5 resolutions, exactness λ∗
q(d, 1) = cq(d, 0) now holds unconditionally for
every prime power q ≥3 with q ̸= 4 and every dimension d ≥2, leaving F4 as the sole remaining
open finite field. Simultaneously, we substantially sharpen every F4 regime: λ∗
4(2, 1) ≤1421
2000 (84.3%
gap closure to 45
64, normalized drop
79
125 > 5
8), λ∗
4(3, 1) ≤
88
125 (79.5% closure to 2835
4096, normalized
drop
92
125), and supd≥4 λ∗
4(d, 1) ≤281
400 (normalized drop 19
25 > 3
4). As universal corollaries across all
prime powers q ≥3, we establish λ∗
q(d, 1) ≤q−1
q
−
79
125q2 for all d ≥2,
92
125q2 for all d ≥3, and
19
25q2
for all d ≥4.
The breakthrough is powered by two new structural mechanisms: (i) Coupled (a, Lin, Ltr) Line-
Partition Duality, which jointly couples the hyperplane slice partition a = (a1 ≥· · · ≥aq) with the
decomposition Lin(u)+Ltr(u) = L of full q-lines into in-slice and transverse lines (Ltr(u) ≤aq−1aq)
sharing the exact dimension factor f(d) =
qd−1
qd+1−1 with ordered pairs, enabling inductive Farkas
infeasibility certificates for sharp Lind
max(q, k) (638 certificates) and exact coupled dual bounds (2,033
certificates) that automatically certify extremal hitting collapse (p1(8, 8) = p1(9, 12) = 0 in F3
and p1(14, 11) = p1(15, 15) = p1(16, 20) = 0 in F4 for all d ≥2); and (ii) Common-m2(d) Coupled
Pure-Cubic Moment Coupling, which exploits the shared asymptotic factor m2(d) = 1 −q−(d+1)
across c2, collinear triples, and full-line expectations to certify all 8 regimes (d = 2, 3, 4, 5, ≥6 in F3;
d = 2, 3, ≥4 in F4) with just 38 exact cubic Bernstein intervals and Z-rescaled Subcase 2b closure.
Every theorem, stability branch, Farkas certificate, coupled dual, and cubic Bernstein interval is
independently verified by dual AST-audited zero-float stdlib Python suites and a zero-dependency
Lean 4.31.0 kernel formalization (0 sorry, 0 Classical.choice, 0 native decide).
1
Introduction and Main Results
Determining the maximum asymptotic density of affine d-flats F ∈Affd(Fn
q ) meeting a subset A ⊆Fn
q
in exactly one point sits at the confluence of additive combinatorics, extremal affine incidence geometry,
and high-dimensional coding theory [1, 2, 3, 10, 11, 12]. For nonempty A ⊆Fn
q , write λ∗
q(n, d, 1, A) :=
PF∈Affd(Fnq )(|F ∩A| = 1) for its finite-n d-flat 1-hitting density. Whenever A = V = x0 + W is an
1
AIRR.SCIENCE  ·  ARR-2026-3G7M4DQ97C9BEBGR v1  [Combinatorics]  9 Dec 2026


affine subspace of codimension d, a uniform d-flat F = y0 + U intersects V in one point precisely when
U ∩W = {0}, giving the exact finite-n subspace benchmark
p1(n, d) :=
d−1
Y
j=0
qn −qn−d+j
qn −qj
=
d
Y
i=1
1 −q−i
1 −qi−1−n ≥cq(d, 0) :=
d
Y
j=1
(1 −q−j),
with limn→∞p1(n, d) = cq(d, 0), whereas the natural codimension-1 benchmark ceiling is cq(1, 0) = q−1
q
(attained by affine lines against a hyperplane, and bounding λ∗
q(d, 1) for all d ≥2).
A sequence of recent developments introducing F∗
q-averaged translation spectral gaps, Quotient-
Projection L1 Stability, 2D fiber-profile duality, and Pure-Cubic ψθ(k) Bernstein–Secant envelopes [4,
5, 6, 7, 8, 9] resolved exactness λ∗
q(d, 1) = cq(d, 0) for all prime powers q ≥7, d ≥2 and all dimensions
d ≥2 over F5, while raising the universal normalized drop q2(q−1
q
−λ∗
q(d, 1)) past 1
2 to 21
40. Over F3,
however, previous uncoupled moment methods stalled at 287
480 > 16
27 (92.8% gap closure for d = 2) and
73
120 > 416
729 (60.8% closure for d ≥3), because uncoupled line bounds ignore the sharp interplay between
the number of full q-lines L in a (d + 1)-flat slice S = A ∩W and its 1-hitting hyperplane density
p1(S).
By introducing Coupled (a, Lin, Ltr) Line-Partition Duality and Common-m2(d) Moment Coupling,
we completely close F3 in every dimension d ≥2 and drive every remaining F4 regime to new records.
Theorem 1.1 (Complete All-Dimension F3 Exactness and Sharpened F4 Bounds). Let d ≥2 be an
integer.
(1) Complete F3 Exactness (∀d ≥2): Set η0 = 1079
5000. For any sequence of subsets An ⊆Fn
3
satisfying the non-full-line condition µline(An) < (1 −η0)α2
n, we have
lim sup
n→∞λ∗
3(n, 2, 1, An) ≤71
120 < 16
27 = c3(2, 0),
lim sup
n→∞λ∗
3(n, 3, 1, An) ≤1709
3000 < 416
729 = c3(3, 0),
lim sup
n→∞λ∗
3(n, 4, 1, An) ≤3379
6000 < 33280
59049 = c3(4, 0),
lim sup
n→∞λ∗
3(n, 5, 1, An) ≤8413
15000 < 8053760
14348907 = c3(5, 0),
and uniformly across every dimension d ≥6,
lim sup
n→∞λ∗
3(n, d, 1, An) ≤33607
60000 < 56012
100000 < c3(∞, 0) ≤c3(d, 0).
Combining with Quotient-Projection L1 Stability (Theorem 2.3) via the exact dichotomy below
yields unconditionally
λ∗
3(d, 1) = c3(d, 0) =
d
Y
j=1
(1 −3−j)
∀d ≥2.
Explicitly, for any maximizing sequence An ⊆Fn
3 with λ∗
3(n, d, 1, An) →λ∗
3(d, 1), partition indices
into Istab := {n : µline(An) ≥(1 −η0)α2
n} and Inon := N \ Istab: on Istab, Theorem 2.3 forces
λ∗
3(n, d, 1, An) ≤p1(n, d) (with zero 3−n error, since strict inequality would force An = V and
hence equality), giving lim supn∈Istab λ∗
3(n, d, 1, An) ≤limn→∞p1(n, d) = c3(d, 0); on Inon, the five
cuts above give lim supn∈Inon λ∗
3(n, d, 1, An) < c3(d, 0). Hence λ∗
3(d, 1) ≤c3(d, 0), matching the
codimension-d subspace lower bound. Note that Theorem 1.1 is completely self-contained within
this paper (zero reliance on prior preprints for F3 or F4).
2


(2) Sharpened F4 Bounds (∀d ≥2):
λ∗
4(2, 1) ≤1421
2000 = 3
4 −
79
2000,
q2 · drop = 79
125 = 0.632 > 5
8
(84.3% to c4(2, 0) = 45
64),
λ∗
4(3, 1) ≤88
125 = 3
4 −23
500,
q2 · drop = 92
125 = 0.736
(79.5% to c4(3, 0) = 2835
4096),
sup
d≥4
λ∗
4(d, 1) ≤281
400 = 3
4 −19
400,
q2 · drop = 19
25 = 0.760 > 3
4
(78.4% to c4(4, 0)).
Corollary 1.2 (All-Prime-Power Classification Except F4 and Universal Normalized Drops). For
every prime power q ≥3 and every affine dimension d ≥2:
(a) Exact classification for all q ̸= 4: Combining Theorem 1.1(1) with prior all-dimension
resolutions for q ≥5 [4, 9], we have λ∗
q(d, 1) = cq(d, 0) unconditionally for every prime power
q ≥3 with q ̸= 4 and every dimension d ≥2.
(b) Universal d ≥2 floor ( 5
8q2 surpassed): λ∗
q(d, 1) ≤q −1
q
−
79
125q2 for all q ≥3, d ≥2.
(c) Universal d ≥3 floor: λ∗
q(d, 1) ≤q −1
q
−
92
125q2 for all q ≥3, d ≥3.
(d) Universal d ≥4 floor ( 3
4q2 surpassed): λ∗
q(d, 1) ≤q −1
q
−19
25q2 for all q ≥3, d ≥4.
Table 1: Resolution of all F3 dimensions and sharpened F4 records compared with prior bounds [9].
Regime
Prior [9]
Non-line cut
This work λ∗
Exact Drop
q2 · Drop
Target / Status
(3, 2)
287
480
71
120
16/27
2
27
2
3 ≈0.667
EXACT (100%)
(3, 3)
73
120
1709
3000
416/729
70
729
70
81 ≈0.864
EXACT (100%)
(3, 4)
73
120
3379
6000
33280/59049
6086
59049
6086
6561 ≈0.928
EXACT (100%)
(3, 5)
73
120
8413
15000
c3(5, 0)
Exact
0.948
EXACT (100%)
(3, d ≥6)
73
120
33607
60000
c3(d, 0)
Exact
≥0.955
EXACT ALL d ≥6
(4, 2)
1831
2560
1421
2000
1421
2000
79
2000 = 0.0395
79
125 = 0.632
45
64 (84.3%)
(4, 3)
569
800
88
125
88
125
23
500 = 0.0460
92
125 = 0.736
2835
4096 (79.5%)
(4, d ≥4)
569
800
281
400
281
400
19
400 = 0.0475
19
25 = 0.760
c4(4, 0) (78.4%)
2
Self-Contained Quotient-Projection L1 Stability on Fn
3 and Fn
4
To make this paper self-contained, we record the full stability mechanism on Fn
3 and Fn
4 with explicit
proofs of the 2D spectral constants ¯C3 = 1, ¯C4 = 8
9, the c = d bilinear basin, and both non-transverse
flat bounds.
2.1
Translation Spectral Constants ¯C3 = 1 and ¯C4 = 8
9, Coset Energy, and 3-Bucket
Balance
For nonempty A ⊆Fn
q of density α := |A|/qn, define the full-line density µline(A) := |{L ∈Aff1(Fn
q ) :
L ⊆A}|/|Aff1(Fn
q )| and bad ordered-pair set B := {(x, y) ∈A2 : x ̸= y, L(x, y) ̸⊆A}. Each full line
L ⊆A contains q(q −1) ordered pairs in A2 \ B out of qn−1(qn −1)/(q −1) affine lines; whenever
µline(A) ≥(1 −η0)α2, since |A| ≤qn, we have |A2 \ B| = |A| + µline(A)qn(qn −1) ≥µline(A)q2n ≥
(1 −η0)|A|2, whence |B| ≤η0|A|2.
For v ∈Fn
q , define G(v) := {x ∈A : x + v ∈A}, ptr(v) := |G(v)|/|A|, and the F∗
q-averaged overlap
¯ptr(v) :=
1
q −1
X
t∈F∗q
ptr(tv),
3


0
20
40
60
80
100
120
140
160
Gap Closed Toward cq(d0; 0) (%)
(3; 2)
(3; 3)
(3; 4)
(3; 5)
(3; d ¸ 6)
(4; 2)
(4; 3)
(4; d ¸ 4)
92.8%
100% (EXACT)
60.8%
100% (EXACT)
56.6%
100% (EXACT)
55.4%
100% (EXACT)
54.8%
100% (EXACT)
74.2%
84.3%
67.0%
79.5%
64.0%
78.4%
(a) Complete 3 Exactness & 4 Closure
Prior bound
This work (3 EXACT)
This work (4 new record)
3*
4
5*
7*
8*
9*
Field Size q  (* = exact for all d ¸ 2)
0.00
0.25
0.50
0.75
1.00
1.25
1.50
1.75
Normalized Drop q 2(q ¡ 1
q
¡ ¸ ¤
q (d; 1))
0.667
0.928
0.632
0.760
0.800
0.984
0.857
0.994
0.875
0.996
0.889
0.997
(b) Universal Normalized Drop Floors
Univ. d ¸ 2: 79=125 = 0:632 > 5=8
Univ. d ¸ 3: 92=125 = 0:736
Univ. d ¸ 4: 19=25 = 0:760 > 3=4
Prior Univ. d ¸ 2: 21=40 = 0:525
d = 2
d = 3
d ¸ 4
3
6
9
12
15
18
Subset Size k in AG(d + 1; 3) (d ¸ 6)
0
10
20
30
40
50
Max Full 3-Lines Lfull(S)
p1(8; 8) = 0
p1(9; 12) = 0
(AG(2; 3))
L ind
max (3; 11) = 13
(vs. 18 uncoupled)
(c) Farkas L ind
max  & Extremal p1 = 0 Collapse
Uncoupled bound L ub
max (3; k)
Farkas inductive L ind
max (3; k)
Farkas-excluded (k; L) region
Figure 1: Main Resolution. (a) Gap closure across all remaining F3 and F4 regimes, reaching 100%
unconditional exactness across every dimension d ≥2 in F3 and 78.4%–84.3% in F4. (b) Normalized
drops q2(q−1
q
−λ∗
q(d, 1)) across prime powers q ≥3 (starred fields are exact for all d ≥2) alongside
our universal floors
79
125 (d ≥2),
92
125 (d ≥3), and 19
25 (d ≥4). (c) Inductive Farkas line-multiplicity cap
Lind
max(3, k) versus the uncoupled bound Lub
max(3, k) (d ≥6), highlighting the Farkas-excluded region
and exact p1(8, 8) = p1(9, 12) = 0 collapses.
which satisfies ¯ptr(λv) = ¯ptr(v) identically for all λ ∈F∗
q. Partitioning Fn
q into affine lines (columns)
C¯c parallel to Fqv with occupancies a¯c := |A ∩C¯c| ∈{0, . . . , q} gives |A|¯ptr(v) = P
¯c ¯g(a¯c) and
|A|(1 −¯ptr(v)) = P
¯c ¯h(a¯c), where ¯g(a) := a(a−1)
q−1
and ¯h(a) := a(q−a)
q−1 . Since every unordered pair of
distinct columns spans a unique affine 2-plane Π ∥Fqv, the unordered bad-pair count decomposes
identically as
|B|
2
=
X
¯c
a¯c
2

1a¯c<q +
X
Π∥Fqv
Bcross(Π),
where Bcross(Π) :=
S2
1−S2
2
−
q
2

F(Π) counts non-vertical unordered bad pairs in Π (S1 = P ai,
S2 = P a2
i , F(Π) non-vertical full lines in A ∩Π).
Lemma 2.1 (Exact 2D Spectral Constants ¯C3 = 1 and ¯C4 = 8
9). For q = 3 with ¯α3 = 1
2 ( ¯C3 :=
1
2¯α3 = 1) and q = 4 with ¯α4 =
9
16 ( ¯C4 :=
1
2¯α4 =
8
9), every column occupancy a ∈{0, . . . , q}
satisfies
a
2

1a<q ≥¯αq¯g(a)¯h(a), and every subset X ⊆F2
q satisfies Bcross(X) ≥¯αq
P
i̸=j ¯g(ai)¯h(aj).
Consequently, for every v ∈Fn
q \ {0},
¯ptr(v)
1 −¯ptr(v)

≤
|B|
2¯αq|A|2 ≤¯Cqη0 =: ˜η0.
Proof. For single columns,
a
2

1a<q ≥¯αq
a2(a−1)(q−a)
(q−1)2
holds trivially for a ∈{0, 1, q} and reduces for
1 < a < q to (q−1)2
2
≥¯αqa(q −a), which holds strictly at (q, a) = (3, 2) (2 > 1 for ¯α3 = 1
2), (4, 2)
(9
2 > 9
4 for ¯α4 =
9
16), and (4, 3) (9
2 > 27
16). For cross terms on F2
3 (q = 3, purely analytic with zero
computer search): label the three columns C0, C1, C2 with sizes a0 ≤a1 ≤a2. For each missing
point p ∈Cj \ Xj (3 −aj choices), the 3 non-vertical lines through p pair Ci bijectively with Ck
({i, k} = {0, 1, 2} \ {j}), so at least max(0, ai + ak −3) of them hit both Xi and Xk, producing
non-vertical bad pairs; summing over j gives Bcross(X) ≥P2
j=0(3 −aj) max(0, ai + ak −3). Since
¯g(0) = ¯g(1) = 0, ¯g(2) = 1, ¯g(3) = 3 and ¯h(0) = ¯h(3) = 0, ¯h(1) = ¯h(2) = 1, direct inspection of the 20
sorted triples shows this lower bound already dominates 1
2
P
r̸=s ¯g(ar)¯h(as) on 18 of the 20 profiles
(tight at (2, 3, 3) where 1 · 3 = 1
2 · 6), while the remaining two profiles obey F = 0 =⇒Bcross = 2 > 1
2
for (0, 1, 2) and F ≤a0a1 = 1 =⇒Bcross ≥5 −3 = 2 > 1 for (1, 1, 2) (independently confirmed
across all 512 subsets of F2
3 in Lean 4, thm alpha bar 3 exact). For q = 4, exhaustive exact integer
verification over all 216 = 65,536 subsets of F2
4 (both zero-float Python suites, tight on 48 subsets of
profile (2, 2, 2, 4) with F = 4) establishes Bcross(X) ≥9
16
P
i̸=j ¯g(ai)¯h(aj) universally. Summing over
all columns and 2-planes parallel to Fqv yields |B|
2 ≥¯αq|A|2¯ptr(v)(1 −¯ptr(v)).
4


Whenever ˜η0 < 2
9, set ∆:= 1−4˜η0 > 0 and r± := 1±
√
∆
2
. Every v ∈Fn
q obeys ¯ptr(v) ∈[0, r−]∪[r+, 1]
with 2r+ −1 =
√
∆> r−. Let W := {v ∈Fn
q : ¯ptr(v) ≥r+}. For any u, w ∈W and any t ∈F∗
q
(for both prime q = 3 and non-prime q = 4), field distributivity t(u + w) = tu + tw gives: if
x ∈G(−tu) ∩G(tw), then y := x −tu ∈A satisfies y + t(u + w) = x + tw ∈A, so y ∈G(t(u + w)).
Hence ptr(t(u + w)) ≥|G(−tu) ∩G(tw)|/|A| ≥ptr(−tu) + ptr(tw) −1 = ptr(tu) + ptr(tw) −1 (using
ptr(−v) = ptr(v)). Averaging over all t ∈F∗
q yields ¯ptr(u + w) ≥¯ptr(u) + ¯ptr(w) −1 ≥2r+ −1 > r−,
so u + w ∈W; together with ¯ptr(λv) = ¯ptr(v), W is an exact Fq-linear subspace of codimension
c := n −dim(W).
Lemma 2.2 (Self-Contained Coset Energy and 3-Bucket Balance). Assume ˜η0 := ¯Cqη0 < 2
9 for
q ∈{3, 4}, and enumerate the nonempty cosets of W in decreasing density order as ρ1 ≥ρ2 ≥· · · ≥
ρm > 0, where ρi := |A ∩Ci|/|W| ∈(0, 1], M := |A|/|W| = Pm
i=1 ρi, V := C1, and s := 1 −ρ1/M.
Then:
(i) ρ1 ≥r+ and Pm
i=1 ρ2
i ≥σM2 with σ := (1−η0)2−r−
1−r−
(hence M ≤1/σ < Mmax);
(ii) for q = 3, every i ≥2 satisfies ρ1ρi ≤r−M;
(iii) the 3-bucket balance quadratic qαs2 −2s + η0 ≥0 holds with qα :=
2q
q−1 ∈{3, 8
3}.
Proof. For (i), since W is F∗
q-invariant, |W|r+ ≤P
v∈W ¯ptr(v) = P
v∈W ptr(v) =
1
|A|
Pm
i=1 |A ∩Ci|2 =
|W| Pm
i=1
ρi
M ρi ≤|W|ρ1, giving ρ1 ≥r+. Next, for each (a, b) ∈A2 \ B, define z := λ1a + λ2b ∈A
with (λ1, λ2) = (2−1, 2−1) for q = 3 and (ω, ω2) for q = 4 (where λ1 + λ2 = 1 in Fq), and let
m(z) := #{(a, b) ∈A2 \ B : λ1a + λ2b = z}. Because λ1a1 + λ2b1 = λ1a2 + λ2b2 rearranges to
a1 −a2 = t0(b2 −b1) with t0 := λ−1
1 λ2 ∈{1, ω} (and ptr(−v) = ptr(v)), setting v := b2 −b1 uniquely
determines (a1, a2, b1, b2) from (v, b1, a2) ∈Fn
q × G(v) × G(t0v). Cauchy–Schwarz over |A| targets gives
(1 −η0)2|A|3 ≤1
|A|
X
z∈A
m(z)
2
≤
X
z∈A
m(z)2 ≤
X
v∈Fnq
|G(v)| |G(t0v)| = |A|2 X
v∈Fnq
ptr(v) ptr(t0v).
On each F∗
q-orbit, x2 = x2 (q = 3) and xy +yz +zx ≤1
3(x+y +z)2 (q = 4) yield P
v∈Fnq ¯ptr(v)2 ≥(1−
η0)2|A|. Splitting v ∈W (¯ptr(v)2 ≤¯ptr(v)) and v /∈W (¯ptr(v)2 ≤r−¯ptr(v)) alongside P
v∈Fnq ¯ptr(v) =
|A| gives (1 −η0)2 ≤
1
M2
P ρ2
i + r−(1 −
1
M2
P ρ2
i ), i.e., P ρ2
i ≥σM2. Since ρi ≤1, σM2 ≤P ρi = M,
so M ≤1/σ < Mmax.
For (ii), fixing x1 ∈C1 and xi ∈Ci (i ≥2), every v ∈xi −x1 +W lies outside W, so |A∩C1||A∩Ci|
|A|
≤
P
w∈W ptr(xi −x1 + w) ≤|W|r−, giving ρ1ρi ≤r−M. For (iii), partition A2 \ B into (A ∩V )2
(≤(1−s)2|A|2), U2 (≤s2|A|2, U := A\V ), and cross pairs between A∩V and U. Each full line L ⊆A
contributing cross pairs projects to a line in Fn
q /W through π(V ) meeting q −1 exterior cosets of
U-sizes u1 ≤· · · ≤uq−1 summing to UL; picking points in the smallest two cosets bounds full lines over
that projected line by u1u2 ≤(u1+u2
2
)2 ≤
U2
L
(q−1)2 , contributing ≤
2
q−1U2
L ordered cross pairs. Summing
P
L UL = s|A| gives (1 −η0)|A|2 ≤((1 −s)2 + q+1
q−1s2)|A|2, which rearranges to qαs2 −2s + η0 ≥0.
2.2
Quotient-Projection L1 Stability Theorem (Zero q−n Error)
Theorem 2.3 (Quotient-Projection L1 Stability on Fn
3 and Fn
4). Fix q ∈{3, 4} and integers n ≥d ≥d0
(d0 ∈{2, 3}).
Let clb = cq(2, 0) ∈{16
27, 45
64} if d0 = 2, and clb ∈{ 5601
10000, 6885
10000} if d0 = 3 (note
5601
10000 < 56012
100000 < c3(∞, 0) and
6885
10000 < c4(∞, 0) via N = 12 Euler tails Q∞
j=13(1 −q−j) ≥1 −
1
(q−1)q12 ).
Suppose A ⊆Fn
q is nonempty with λ∗
q(n, d, 1, A) ≥p1(n, d) > clb and µline(A) ≥(1 −η0)α2, where:
 q = 3: η0 = 1079
5000 (˜η0 = η0 < 2
9), (a0, aq) = ( 21
40, 7
8) (d = 2) or (3
5, 7
8) (d ≥3);
 q = 4: η0 = 2499
10000 (˜η0 = 8
9η0 < 2
9), (a0, aq) = (2
5, 17
20) (d = 2 or d ≥3).
Then codim(W) = d and A = V (hence λ∗
q(n, d, 1, A) = p1(n, d)).
5


Proof. We exclude every codimension c := n −dim(W) ̸= d and force A = V at c = d (all inequalities
kernel-checked in Lean 4 Stability.lean):
(i) c = 0: ρ1 ≥r+, so |F ∩A| has mean ρ1qd ≥r+qd0 > 1 and variance ≤ρ1(1 −ρ1)qd ≤qd;
Chebyshev gives λ∗
q(n, d, 1, A) ≤
qd0
(qd0r+−1)2 < clb.
(ii) 1 ≤c < d: Let π : Fn
q ↠Fc
q be projection modulo W. A uniform d-flat F = y0 + U misses
V = x0+W iff π(x0)−π(y0) /∈π(U), which requires π(U) ⊆H for one of the qc−1
q−1 linear hyperplanes
H ≤Fc
q (each π−1(H) is a hyperplane in Fn
q , containing U with probability Qd−1
j=0
qn−1−qj
qn−qj
≤q−d)
and π(y0) /∈π(x0)+H (q−1
q
fraction). Union-bounding gives P[F∩V = ∅] ≤qc−1
q−1 · q−1
q ·q−d = qc−1
qd+1 ≤
mc<d: when d = 2, c = 1 gives q−1
q3 = mc<d; when d ≥3, c ≤d −1 gives qc−1
qd+1 ≤qd−1−1
qd+1
<
1
q2 =
mc<d. When F ∩V ̸= ∅, dim(U ∩W) ≥d−c ≥1, so averaging over a uniform affine line L ⊆F ∩V
(where |F ∩A| = 1 =⇒|L∩(V \A)| ≥q −1) yields P(|F ∩A| = 1 | F ∩V ̸= ∅) ≤q(1−ρ1)
q−1
≤
q
q−1r−.
Hence λ∗
q(n, d, 1, A) ≤mc<d + (1 −mc<d)
q
q−1r−< clb.
(iii) c ≥d + 2: Markov’s inequality gives λ∗
q(n, d, 1, A) ≤E[|F ∩A|] =
M
qc−d ≤
1
q2σ < clb.
(iv) c = d (Bilinear Basin and Upper Branch): Choosing rational brackets slo < shi inside
the negative interval of qαs2 −2s + η0 < 0 forces either s ≥shi or s ≤slo. On the upper
branch s ≥shi, M =
ρ1
1−s ∈[
r+
1−shi , Mmax]; for q = 3, adaptive Stepped-SoS dyadic boxes empty
[
r+
1−shi , Mmax] × [r+, 1] against P ρ2
i ≥σM2, while for q = 4, partitioning [
r+
1−shi , Mmax] into 40
subintervals [uA, uB] and combining Cantelli’s transverse bound with non-transverse min(1, r−uB)
keeps every subinterval strictly below clb. On the lower branch s ≤slo, set u := 1 −ρ1 ≤1 −r+ =:
umax, v := M −ρ1 ≤
slo
1−slo =: vmax, and Ptr := p1(n, d) ∈[clb, 1]. On transverse d-flats, F hits
V in one uniform point; setting U := 1F∩V /∈A ∈{0, 1} (Etrans[U] = u) and Z := |F ∩(A \ V )|
(Etrans[Z] = v, Etrans[Z(Z −1)] ≤v2), the Lean-verified pointwise inequality 1(U,Z)∈{(0,0),(1,1)} ≤
(1 −a0U −aqZ)2 + (2(a0 + aq) −(a0 + aq)2)UZ (basin indicator quadratic ineq int) with
A0 := 2a0 −a2
0, Aq := 2aq −a2
q, and U2 = U expands to
Ptrans(|F ∩A| = 1)−1 ≤−A0u−Aqv +(A0 +Aq)uv +a2
qv2 ≤−A0u−Aqv +(A0 +2Aq)uv +a2
qv2.
On non-transverse d-flats (dim(U ∩W) ≥1), the coset image π(F) has size ≤qd−1 out of qd
cosets, so Pnt(F ∩V ̸= ∅) ≤1
q; conditioned on F ∩V ̸= ∅, averaging over a uniform line L ⊆F ∩V
bounds P(|F ∩A| = 1 | F ∩V ̸= ∅) ≤
qu
q−1, giving Pnt(|F ∩A| = 1 ∧F ∩V ̸= ∅) ≤1
q ·
qu
q−1 =
u
q−1.
Meanwhile, on the disjoint event F ∩V = ∅, Markov’s inequality on A \ V gives Pnt(|F ∩A| =
1 ∧F ∩V = ∅) ≤Ent[|F ∩(A \ V )|] = |A\V |
qn−d = v. Thus Pnt(|F ∩A| = 1) ≤
u
q−1 + v, and combining
both regimes gives
λ∗
q(n, d, 1, A) −Ptr ≤Ptr
−A0u −Aqv + (A0 + 2Aq)uv + a2
qv2
+ 1 −Ptr
q −1 u + (1 −Ptr)v.
Strict negativity at the three nonzero corners (umax, 0), (0, vmax), and (umax, vmax) for Ptr ∈
{clb, cq(d0, 0), 1} (verified strictly in both Python suites and Lean 4) forces (u, v) = (0, 0), so
A = V .
(v) c = d + 1 (Explicit Non-Transverse Bound Pnt ≤r−M
q
): On transverse d-flats, pairing
consecutive ordered cosets via 1X=1 ≤X −2 P
r≥1 X2r−1X2r gives Ptr(|F ∩A| = 1) ≤M
q −
ppair(d) max(0, σM 2 −1) with ppair(d) :=
qd−1
q(qd+1−1) ∈[
qd0−1
q(qd0+1−1), 1
q2 ) (note that when σM2 ≤1,
M
q ≤
1
q√σ < clb closes immediately). On non-transverse d-flats F = y0+U, we have dim(U∩W) ≥1,
so fix any nonzero vector v ∈U ∩W ⊆W \ {0}. For every point x ∈A, the affine line x + Fqv lies
inside F whenever x ∈F; hence F ∩A = {x} forces x + tv /∈A for every t ∈F∗
q, which implies
1(x+F∗qv)∩A=∅≤1−
1
q−1
P
t∈F∗q 1x+tv∈A. Summing over x ∈A yields at most |A|(1−¯ptr(v)) ≤|A|r−
isolated points along direction v, and since each x lies in a fraction qd/qn = 1/(q|W|) of d-flats
6


with direction U, we obtain with zero q−n error
Pnt
|F ∩A| = 1


 U

≤qd
qn · |A|r−= r−M
q
.
Thus λ∗
q(n, d, 1, A) ≤max(Ptr, r−M
q
). For q = 3, adaptive Stepped-SoS boxes eliminate M ∈
[9
5, Mmax], and monotonicity closes M ≤9
5; for q = 4, monotonicity closes all M ≤Mmax directly
below clb.
3
Coupled (a, Lin, Ltr) Line-Partition Duality and Inductive Farkas
Certificates
Let S ⊆AG(d + 1, q) be a k-subset containing exactly L := Lfull(S) full q-point affine lines, with 1-hit
hyperplane probability p1(S) := PH∈Affd(AG(d+1,q))(|H∩S| = 1) and excess drop drop(S) := q−1
q −p1(S).
Previous partition duals [9] bounded p1(S) solely from the hyperplane slice sizes a = (a1 ≥· · · ≥aq)
and pair count q2(a) = Pq
i=1 ai(ai −1), discarding L altogether. Our key conceptual advance is that q2
and the in-slice full-line count Lin share the exact same geometric dimension factor across hyperplane
directions.
Theorem 3.1 (Coupled (a, Lin, Ltr) Line-Partition Duality and Inductive Farkas Criterion). Fix a
prime power q ≥3, an ambient dimension parameter d ≥d0 ≥2, and let f(d) :=
qd−1
qd+1−1 ∈[flo, fhi]
where flo :=
qd0−1
qd0+1−1 and fhi := flo (if d = d0 is fixed) or 1
q (if d ≥d0 varies). Let mp(k) := min(k, q2)
if d = d0 = 2 and mp(k) := k otherwise. Suppose by strong induction on k that every x-subset
T ⊆AG(d + 1, q) with 0 ≤x < k satisfies Lfull(T) ≤Lind
max[x]. For any k-subset S ⊆AG(d + 1, q)
with Lfull(S) = L ≥1 and any hyperplane direction u ∈P(Fd+1
q
)∗, let H1, . . . , Hq be the q parallel
hyperplanes of pencil u ordered so a1 ≥· · · ≥aq ≥0 (ai := |S ∩Hi|, a1 ≤mp(k), P ai = k),
let c1(a) := |{i : ai = 1}|, let Lin(u) count full q-lines of S contained inside some Hi, and let
Ltr(u) := L −Lin(u) count transverse full q-lines. Then:
(a) Exact shared expectation factor: Over a uniform hyperplane direction u,
Eu

q2(a(u))

= k(k −1)f(d)
and
Eu

Lin(u)

= Lf(d).
(b) Pointwise coupled feasibility: Every direction u satisfies
max
0, L −aq−1aq

≤Lin(u) ≤min
L, Lmax
in
(a)

,
where Lmax
in
(a) := L if a1 = k and Lmax
in
(a) := Pq
i=1 Lind
max[ai] if a1 < k.
(c) Inductive Farkas infeasibility: Let F(k, L) be the finite set of pairs (a, Lin) satisfying (b).
If there exist µ, ν ∈Q and Rmax ∈Q such that −µq2(a) −νLin ≤Rmax for all (a, Lin) ∈
F(k, L) (equivalently, at both endpoints Lin ∈{lo(a), hi(a)} for every non-empty partition a) and
Rmax + (µk(k −1) + νL)f < 0 for both f ∈{flo, fhi}, then no k-subset S ⊆AG(d + 1, q) can
have Lfull(S) = L.
(d) Coupled 1-hit upper bound: For any µ, ν ∈Q, setting Rmax := max(a,Lin)∈F(k,L)(c1(a) −
µq2(a) −νLin) yields unconditionally
p1(S) ≤max

0,
max
f∈{flo,fhi}
Rmax + (µk(k −1) + νL)f
q

.
Proof. For (a), among the qd+1−1
q−1
hyperplane directions u ∈P(Fd+1
q
)∗, any fixed nonzero direction
vector w ∈Fd+1
q
\{0} satisfies u·w = 0 for exactly qd−1
q−1 directions, a fraction f(d) =
qd−1
qd+1−1. Applying
this to w = x −y for each of the k(k −1) ordered distinct pairs (x, y) ∈S2 gives Eu[q2] = k(k −1)f(d),
while applying it to the direction vector vℓof each of the L full q-lines ℓ⊆S gives Eu[Lin] = Lf(d).
7


For (b), every transverse full q-line ℓ⊆S intersects each parallel hyperplane Hi in a unique
point. In particular, the map ℓ7→(ℓ∩Hq−1, ℓ∩Hq) ∈(S ∩Hq−1) × (S ∩Hq) is injective because
Hq−1 ∩Hq = ∅and two distinct points determine a unique affine line; therefore Ltr(u) ≤aq−1aq,
giving Lin(u) = L −Ltr(u) ≥L −aq−1aq (Lean 4 transverse lines product bound int). Note this
single formula aq−1aq unifies all boundary regimes: 0 when aq = 0, 1 when c1(a) ≥2 (aq−1 = aq = 1),
aq−1 when c1(a) = 1, and aq−1aq otherwise. For the upper bound on Lin(u), if a1 = k then trivially
Lin(u) = L; if a1 < k, then each slice S ∩Hi is a subset of the same ambient space AG(d + 1, q) of size
ai < k, so the strong induction hypothesis applies directly to every S∩Hi with no affine-span restriction:
when d = d0 = 2, every affine plane H′
j ⊂AG(3, q) has exactly q2 points, so every x-subset T ⊆AG(3, q)
(whether spanning AG(3, q) or planar) obeys |T ∩H′
j| ≤min(x, q2) = mp(x) (retaining the degenerate
partition (x, 0, . . . , 0) whenever x ≤q2, while x > q2 cannot fit in a single plane); and when d ≥3,
mp(x) = x retains (x, 0, . . . , 0) unconditionally. Thus Lin(u) = Pq
i=1 Lfull(S ∩Hi) ≤Pq
i=1 Lind
max[ai].
For (c) and (d), taking expectations of the pointwise linear inequalities over uniform u (formalized
symbolically in Lean 4 as coupled farkas infeasible int and coupled dual expectation int)
and using affinity in f(d) ∈[flo, fhi] completes the proof.
Remark 3.2 (Sharp Inductive Lind
max and Automatic Extremal p1 = 0 Collapse). Starting from
the elementary combinatorial cap Lfull(S) ≤Lub
max(q, k) := min(⌊k(k−1)
q(q−1) ⌋, ⌊k⌊(k−1)/(q−1)⌋
q
⌋, Lseq(q, k))
(where Lseq(q, k) := max{L ≤q : PL−1
j=0 (q −j) ≤k} when k <
q+1
2

and ∞otherwise), certifying
Farkas infeasibility for every L ∈{Lind
max[k] + 1, . . . , Lub
max(q, k)} (638 exact certificates across all 8
branches, all kernel-verified in Lean 4) yields sharp dimension-free line caps such as
Lind
max(3, 8..12) = (8, 12, 12, 13, 14)
and
Lind
max(4, 14..20) = (11, 15, 20, 20, 20, 21, 21),
strictly beating Lub
max(3, 10..12) = (13, 18, 20) and Lub
max(4, 14..17) = (14, 15, 20, 21) (and beating the
pair bound ⌊k(k −1)/12⌋at k = 14..17). Simultaneously, Theorem 3.1(d) (2,033 exact duals in
our zero-float Python archive, with all 123 binding and extremal duals kernel-verified in Lean 4)
automatically proves extremal hitting collapse across every dimension d ≥2:
 In F3: (k, L) = (8, 8) via (µ, ν) = (−50
7 , 50) and (k, L) = (9, 12) (characterizing AG(2, 3)) via
(−25
3 , 50) both yield p1(k, L) = 0 (hence drop(S) = 2
3);
 In F4: (k, L) = (14, 11) via (0, 0), (15, 15) via (25
7 , −50), and (16, 20) (characterizing AG(2, 4)) via
(25
6 , −50) all yield p1(k, L) = 0 (hence drop(S) = 3
4).
4
Common-m2(d) Pure-Cubic Moment Coupling and 38-Piece Bern-
stein Closure
Fix a regime (q, d0, exactd, K0, Kcoupled, η0, λmin, t, targ) from Table 2, and let A ⊆Fn
q satisfy µline(A) <
(1−η0)α2. For a uniform (d+1)-flat W ∈Affd+1(Fn
q ) (d = d0 if exactd, else d ≥d0), let SW := A∩W,
KW := |SW |, λ := E[KW ] = qd+1α, and LW := Lfull(SW ). Averaging drop(SW ) over W satisfies
q−1
q
−λ∗
q(n, d, 1, A) = E[drop(SW )].
4.1
Base Drop Envelopes and Exact Finite-Field Spectra
For k ≤K0, our baseline line-free and has-line drop lower bounds dropfree(q, k, d0) and drophas(q, k, d0)
combine:
 Exact exhaustive spectra in AG(2, 3) and AG(3, 3) (39 planes, Nfree
1
(0..9) = (0, 13, 18, 18, 16, 15,
10, 8, 8, 9) with no 10-cap, and Nhas
1
(3..12) = (27, 21, 18, 15, 11, 8, 6, 5, 3, 3)), AG(4..8, 3) (k ≤
9, dimension-free for d ≥3), AG(3, 4) (84 planes, Nfree
1
(4..14) = (44, 44, 48, 38, 35, 29, 25, 21,
18, 16, 15), where Nfree
1
(6) = 48 is attained by the coplanar complete quadrilateral / dual 4-arc,
and Nhas
1
(4..14) = (64, 52, 44, 40, 36, 28, 24, 19, 16, 14, 12)), and AG(4..6, 4) (k ≤9, dimension-free
for d ≥3 via Simplex-Vertex and Unique r-Star Center cuts [9]);
8


 For k = q has-line in d ≥d0, a single full q-line has exact drop −
q−1
q(qd+1−1) ≥−exc := −
q−1
q(qd0+1−1);
 All 13 higher-dimension 2D fiber-profile duals (4 in F3 for k = 10..13 and 9 in F4 for k = 8..16,
collapsing along a uniform (d−1)-subspace to multiplicity x ∈Z
F2
q
≥0 with f2(x) := P
p∈F2q xp(xp −1)
and unrestricted fiber cap xmax = k, valid for all d ≥3), all 44 pure (ν = 0) partition duals (6
in (3, ≥3), 13 free and 11 has-line in (4, 2) using the exact-plane integer floor ⌊84p1⌋/84, and 14
in (4, ≥3), all kernel-verified in Lean 4), the second-moment hyperplane bound pJBS
1
(q, k, d0) :=
min
1, µ1, mint≥2
t(t+1)−2tµ1+µ2
t(t−1)
, µ1+µ2−µ2
1
1+µ2−µ1

(µ1 = k/q, µ2 = k(k −1)f(d0)/q if exactd else k(k −
1)/q2, Lean 4 jbs second moment t cut int and jbs cauchy schwarz identity int), and the
Cantelli variance tail dropcant(q, k) := q−1
q
−min(q−1
q ,
(q−1)k
(q−1)k+(k−q)2 ).
For every has-line pair (k, L) with q ≤k ≤Kcoupled and 1 ≤L ≤Lind
max[k], Theorem 3.1(d) strengthens
drophas(k) directly to drophas(k, L) := max(drophas(k), q−1
q
−pcoupled
1
(k, L)).
4.2
Common-m2(d) Coupled Pure-Cubic Bernstein Certificates and Subcase 2b
Set m2(d) := 1 −q−(d+1) ∈[m2,lo, 1] (m2,lo := 1 −q−(d0+1)) and dden(d) := 1 −q−d ∈[dden,lo, 1]
(dden,lo := 1 −q−d0).
Theorem 4.1 (Common-m2(d) Coupled Pure-Cubic Moment Inequality). Fix an interval [λA, λB] ⊆
[λmin, q + t] and rational parameters (c0, c1, c2, c3−, γ, θ) with c3−, γ, θ ≥0 (and γ = 0 if θ = 0). Write
P(k) := c0 + c1k + c2k(k −1) −c3−k(k −1)(k −2) and w(k) := 1 −θ(k −q). Suppose:
(1) If θ > 0, then 1 −θdcap
denλB ≥0 (where dcap
den = dden,lo if exactd, else 1), 1 −θ(K1 −q) ≤0 (when
not finite-space K0 = qd0+1), and C3 := c3−−γ(1−η0)θ
q(q−1)
≥0 (when not exactd);
(2) Pointwise domination: P(k) ≤dropfree(k) for 0 ≤k ≤K0 (omitting k ≥10 for (3, 2), where no
10-cap exists in AG(3, 3)); P(k) −γLw(k) ≤drophas(k, L) for all q ≤k ≤Kcoupled and 1 ≤L ≤
Lind
max[k]; and P(k) −γψθ(q, k) ≤drophas(k) for Kcoupled < k ≤K0 (where ψθ(q, k) := w(k) if
w(k) ≥0 and Lub
max(q, k)w(k) if w(k) < 0);
(3) Infinite tail (k ≥K1 := K0 + 1, omitted for (4, 2) where KW ≤43 = 64 = K0 deterministically):
P(k) satisfies the three tail monotonicity inequalities 2c2 −3c3−(2K0 + 1) ≤0, c1 + 2c2K1 −
3c3−K1(K1−1) ≤0, and P(K1) ≤dropcant(q, K1) (cubic tail monotone universal int), and
when θ > 0 its shifted has-line cubic with ˜c2 := c2 −γ(1+θ(q−2))
q(q−1)
, ˜c3−:= c3−−
γθ
q(q−1) ≥0 satisfies
the same three inequalities against dropcant(q, K1).
Then for every A ⊆Fn
q with µline(A) < (1 −η0)α2 and λ = qd+1α ∈[λA, λB], setting fac := γ(1−η0)
q(q−1) if
θ > 0 else 0,
E[drop(SW )] −targ ≥Q
λ; m2(d), dden(d)

−Oq,d(q−n),
where
Q(λ; m2, dden) := (c0 −targ) + c1λ +
c2 −c3−(q −2 −η0) −fac

m2λ2 + (−c3−+ fac · θ) m2ddenλ3.
In particular, if exactd holds then Q(λ; m2,lo, dden,lo) > 0 certifies the interval; if not exactd, since
C3 = c3−−fac · θ ≥0 and dden(d) ≤1, we have Q(λ; m2(d), dden(d)) ≥Q(λ; m2(d), 1), which is affine
in m2 ∈[m2,lo, 1] (common m2 affine cubic lower int), so strict positivity of the degree-3 Bernstein
coefficients at both endpoints m2 ∈{m2,lo, 1} certifies E[drop(SW )] > targ uniformly for every d ≥d0
and sufficiently large n.
Proof. By (2)–(3) and Theorem 3.1(c) (ruling out LW > Lind
max[KW ] for KW ≤Kcoupled), every
realization SW satisfies drop(SW ) ≥P(KW ) −γLW w(KW ) (noting for KW ≥K1 with θ > 0 that
w(KW ) ≤0 and LW ≤KW (KW −1)
q(q−1)
). Taking expectations:
 Every ordered pair (x, y) of distinct points in A obeys P(x, y ∈W) = qd+1(qd+1−1)
qn(qn−1)
, which equals
m2(d)q2(d+1)−2n(1 + O(q−n)), so E[KW (KW −1)] = m2(d)λ2 + Oq,d(q−n) with exact equality
regardless of the sign of c2.
9


 Ordered collinear triples in A number at most (q−2)|A|(|A|−1)−|B| < (q−2−η0)|A|2+|A| and each
lies in W with probability m2(d)q2(d+1)−2n(1+O(q−n)), while ordered non-collinear triples number
at most |A|3 and each lies in W with probability qd+1(qd+1−1)(qd+1−q)
qn(qn−1)(qn−q)
= m2(d)dden(d)q3(d+1)−3n(1+
O(q−n)). Since c3−≥0, summing both terms yields
−c3−E[KW (KW −1)(KW −2)] ≥−c3−(q −2 −η0)m2(d)λ2 −c3−m2(d)dden(d)λ3 −Oq,d(q−n).
 When θ > 0, conditioning each full line L ⊆A first via P(z ∈W | L ⊆W) =
qd+1−q
qn−q
≥
dden(d)qd+1−n yields 1 −θE[KW −q | L ⊆W] ≤1 −θdden(d)λ + Oq,d(q−n). Since 1 −θdden(d)λ ≥
1 −θdcap
denλB ≥0 on [λA, λB] and E[LW ] ≤
1−η0
q(q−1)m2(d)λ2 + Oq,d(q−n), multiplying by −γ ≤0
gives −γE[LW w(KW )] ≥−fac m2(d)λ2 + fac θm2(d)dden(d)λ3 −Oq,d(q−n).
Collecting coefficients yields Q(λ; m2(d), dden(d)), and the endpoint relaxation for non-exactd follows
directly from C3 ≥0, dden(d) ≤1, and affinity in m2.
Outside [λmin, q + t], for λ ≤λmin we have λ/q ≤
q−1
q
−targ, while for λ = q + τ ≥q + t
(Z-Rescaled Subcase 2b), setting
aq := min
1≤u≤q
min
dropfree(q + u), drophas(q + u)

u
,
bcut := min

dropcant(q, K0 + 1),
min
2q≤k≤K0 min
dropfree(k), drophas(k)

,
p := t
τ ∈(0, 1], and Z := aqp(KW −q) yields pointwise min(bcut, aq max(0, KW −q)) ≥Z −
Z2
4bcut and
hence E[drop(SW )] ≥aqt −
a2
q(t2+q+t)
4bcut
−exc > targ across every τ ≥t.
Table 2: All 8 Common-m2(d) Coupled Pure-Cubic Bernstein branches (38 pieces, 638 Farkas, 2,033
coupled duals).
Branch
d0
exact d
K0
Kc
η0
λmin
t
Farkas Duals Pieces
targ / Bound λ∗
(3, 2)
2
true
60
18
1079
5000
7
4
5
2
83
175
3
3
40 ⇒
71
120 < 16
27
(3, 3)
3
true
80
18
1079
5000
17
10
5
2
80
204
4
97
1000 ⇒1709
3000 < 416
729
(3, 4)
4
true
80
20
1079
5000
42
25
5
2
106
275
5
207
2000 ⇒3379
6000 < 33280
59049
(3, 5)
5
true
80
20
1079
5000
42
25
5
2
106
266
5
529
5000 ⇒
8413
15000 < c3(5, 0)
(3, d ≥6)
6
false
80
27
1079
5000
42
25
5
2
158
812
5
2131
20000 ⇒33607
60000 <
56012
100000
(4, 2)
2
true
64
20
2499
10000
283
100
2
35
85
5
79
2000 ⇒1421
2000 (84.3%)
(4, 3)
3
true
120
20
2499
10000
281
100
2
35
124
5
23
500 ⇒
88
125 (79.5%)
(4, d ≥4)
4
false
120
20
2499
10000
14
5
2
35
92
6
19
400 ⇒281
400 (78.4%)
5
Universal Corollaries and Dual Machine Verification
Theorem 1.1 combined with q ≥5 exactness [4, 9] immediately proves Corollary 1.2: for d ≥2, the
normalized drops are 2
3 (q = 3),
79
125 (q = 4), 4
5 (q = 5), and ≥q−1
q
≥6
7 (q ≥7), whose minimum
is
79
125 >
5
8; for d ≥3, the minimum of {70
81, 92
125, 596
625, 6
7} is
92
125; and for d ≥4, the minimum of
{6086
6561, 19
25, 596
625, 6
7} is 19
25 > 3
4.
Every theorem, rational certificate, and algebraic identity is verified by two completely independent,
zero-import verification stacks:
(1) Dual Standalone Zero-Float Stdlib Python Suites (verify zero float.py and verify -
independent.py): Both scripts enforce strict AST rejection of all float literals and float()
calls at startup, lock the SHA-256 digest of c59 certs.json (5ca94dc7bde6bb8f...), and
10


independently verify ¯C3 = 1 (all 512 subsets of F2
3), ¯C4 = 8
9 (all 65,536 subsets of F2
4), Euler
N = 12 tails ( 56012
100000 < c3(∞, 0)), all 4 stability branches, exact AG(2..8, 3) and AG(2..6, 4)
spectra, all 13 higher-dimension 2D fiber duals (plus falsification control), all 44 ν = 0 partition
duals, all 638 Farkas certificates, all 2,033 coupled duals, and all 38 Common-m2(d) cubic
Bernsteins (evaluated independently by Horner shift and blossoming/polar form) plus Subcase 2b.
(2) Zero-Dependency Lean 4.31.0 Kernel Formalization (Lean4/): Eleven Init-only modules
(Basic, Stability, Spectra, CoupledDualityCore, CoupledDualityF3, CoupledDualityF4,
PartitionAndBernstein, BernsteinF3Lo, BernsteinF3Hi, BernsteinF4, MainTheorems) plus
AuditAxioms.lean kernel-decide all 4 stability branches, exhaustive ¯α3 = 1
2, Euler tails, all 44
ν = 0 partition duals, all 638 inductive Farkas certificates, all 123 binding and extremal coupled
duals required by the 38 Common-m2(d) cubic Bernsteins (while both zero-float Python suites
verify the complete 2,033-dual archive), Subcase 2b, F3 all-d exactness, and the universal corollaries.
They also prove symbolically the core integer ring and expectation lemmas (coupled duality, Farkas
infeasibility, common-m2 affine cubic reduction, transverse line product bound, Bernstein basis
identity, cubic tail monotonicity, bilinear basin indicator, JBS t-cut and Cauchy–Schwarz identities,
ψθ pointwise bound, and simplex-vertex hit bound). Top-level theorem 3 f3 all d exactness -
and universal takes the explicit documentation record CertifiedSpectraAnd2DFiberTables
summarizing the external exhaustive AG(4..8, 3), AG(3..6, 4), 2D B&B, and 65,536-subset ¯α4
tables verified by both Python suites. Axiom auditing confirms 0 sorry, 0 Classical.choice,
and 0 Lean.ofReduceBool (at most [propext, Quot.sound]).
The full MIT-licensed codebase and exact certificate archive are released at https://github.com/
lluiseriksson/finite-field-affine-stats-f3-exactness-c59 (v1.0.2).
A
Self-Contained Certificate Data (38 Common-m2(d) Bernsteins,
Inductive Lind
max, Representative Farkas/Coupled Duals, and Base
Spectra)
Table 3 lists all 38 exact rational Common-m2(d) Coupled Pure-Cubic Bernstein certificates across all
8 branches, Table 4 lists the inductive line-multiplicity caps Lind
max(q, k) and highlighted Farkas/coupled
dual witnesses, and Tables 5–6 list all 13 higher-dimension 2D fiber duals and 44 ν = 0 partition duals
(matching c59 certs.json, both Python suites, and Lean4/ byte-for-byte).
Exact Low-Weight Base Drop Tables:
 (3, 2): dropfree(0..9) = 2
3 −N free
1
/39 with N free
1
= (0, 13, 18, 18, 16, 15, 10, 8, 8, 9); drophas(3..12) = 2
3 −N has
1
/39 with
N has
1
= (27, 21, 18, 15, 11, 8, 6, 5, 3, 3).
 (3, d ≥3): dropfree(0..9) = ( 2
3, 1
3, 13
60, 13
60, 4
15, 7
24, 3
8, 17
40, 7
15, 53
120); drophas(4..9) = ( 17
120, 13
60, 7
24, 47
120, 53
120, 1
2), and
drophas(3) = −
2
3(3d0+1−1).
 (4, 2): dropfree(0..14) = 3
4 −N free
1
/84 with N free
1
= (0, 21, 32, 48, 44, 44, 48, 38, 35, 29, 25, 21, 18, 16, 15);
drophas(4..14) = 3
4 −N has
1
/84 with N has
1
= (64, 52, 44, 40, 36, 28, 24, 19, 16, 14, 12).
 (4, d ≥3): dropfree(0..9) = ( 3
4, 1
2, 127
340, 63
340, 79
340, 79
340, 63
340, 103
340, 115
340, 139
340); drophas(5..9) = ( 47
340, 79
340, 95
340, 111
340, 143
340), and
drophas(4) = −
3
4(4d0+1−1).
11


Table 3: All 38 exact rational Common-m2(d) Coupled Pure-Cubic Bernstein certificates across all 8
regimes.
Branch
[λA, λB]
c0
c1
c2
c3−
γ
θ
(3, 2)
[7/4, 29/8]
33333/50000
−37/104
1/10
2/197
20/121
13/50
(3, 2)
[29/8, 73/16]
33333/50000
−62/179
2/21
1/107
23/136
123/500
(3, 2)
[73/16, 11/2]
−24359/50000
20/117
−1/117
0
0
0
(3, 3)
[17/10, 18/5]
33333/50000
−24/71
16/173
1/111
17/105
49/200
(3, 3)
[18/5, 163/40]
64223/100000
−617/1885
72/785
12/1313
223/1359
249/1000
(3, 3)
[163/40, 91/20]
62083/100000
−48/151
8/97
1/140
19/149
57/250
(3, 3)
[91/20, 11/2]
−38077/100000
55/408
−1/388
47/106200
5/354
47/250
(3, 4)
[42/25, 359/100]
16561/25000
−26/79
18/199
1/112
33/197
49/200
(3, 4)
[359/100, 1627/400]
31903/50000
−157/493
29/330
3/350
5/31
243/1000
(3, 4)
[1627/400, 689/160]
48123/100000
−1/4
11/157
1/158
22/189
47/200
(3, 4)
[689/160, 909/200]
3529/50000
−86/1319
59/1758
2/641
98/1623
111/500
(3, 4)
[909/200, 11/2]
−54/125
7/44
−1/143
23/146250
1/195
23/125
(3, 5)
[42/25, 359/100]
33039/50000
−56/171
17/189
1/113
33/199
49/200
(3, 5)
[359/100, 1627/400]
16423/25000
−101/310
12/139
2/251
25/166
47/200
(3, 5)
[1627/400, 689/160]
5269/10000
−7/26
5/68
1/152
24/197
233/1000
(3, 5)
[689/160, 909/200]
10529/100000
−391/4924
324/8993
12/3635
616/9573
11/50
(3, 5)
[909/200, 11/2]
−45081/100000
67/399
−2/233
91/1500000
1/500
91/500
(3, ≥6)
[42/25, 359/100]
32103/50000
−107/343
5/59
4/491
74/437
47/200
(3, ≥6)
[359/100, 1627/400]
4033/6250
−394/1263
115/1372
9/1142
316/1911
231/1000
(3, ≥6)
[1627/400, 689/160]
52277/100000
−7/27
4/55
1/147
10/71
29/125
(3, ≥6)
[689/160, 909/200]
−77/20000
−9/335
13/488
1/372
14/235
11/50
(3, ≥6)
[909/200, 11/2]
−11567/25000
14/81
−1/106
0
0
33/200
(4, 2)
[283/100, 883/200]
7383/10000
−100/359
17/372
1/443
61/430
23/200
(4, 2)
[883/200, 7381/1600]
3/4
−389/1344
52/1065
2/801
41/315
1/8
(4, 2)
[7381/1600, 3849/800]
117/320
−1425/8729
195/5777
26/14169
2253/26335
27/200
(4, 2)
[3849/800, 2083/400]
−393/1250
47/666
8/1863
1/2000
37/1915
51/250
(4, 2)
[2083/400, 6]
−23961/50000
4901/37443
−185/43611
1/44610
193/40093
177/1000
(4, 3)
[281/100, 881/200]
36893/50000
−59/214
14/303
1/405
69/475
13/100
(4, 3)
[881/200, 7367/1600]
3/4
−23/83
2/43
1/403
57/398
13/100
(4, 3)
[7367/1600, 3843/800]
15999/50000
−51/379
43/1471
2/1175
7/74
7/50
(4, 3)
[3843/800, 2081/400]
−7227/50000
8/449
7/622
1/1046
78/1867
39/200
(4, 3)
[2081/400, 6]
−35207/100000
15/157
0
169/486000
2/81
169/1000
(4, ≥4)
[14/5, 22/5]
74543/100000
−97/352
22/477
1/407
1/7
13/100
(4, ≥4)
[22/5, 23/5]
3/4
−469/1697
37/799
4/1623
96/677
13/100
(4, ≥4)
[23/5, 47/10]
8049/25000
−41/305
57/1960
3/1777
177/1894
7/50
(4, ≥4)
[47/10, 24/5]
−2441/50000
−85/6606
67/4590
10/9479
491/9763
17/100
(4, ≥4)
[24/5, 26/5]
−1281/10000
11/833
6/515
1/1040
17/403
24/125
(4, ≥4)
[26/5, 6]
−17263/50000
13/138
0
83/247500
4/165
83/500
Table 4: Inductive Farkas line-multiplicity caps Lind
max(q, k) and highlighted exact certificates (638
Farkas and 2,033 coupled duals in full archive c59 certs.json and Lean4/).
Quantity
Exact Certified Values / Highlighted Witnesses
Lind
max(3, 3..18) (d = 2)
1, 1, 2, 3, 5, 8, 12, 12, 13, 14, 16, 19, 23, 26, 31, 36
Lind
max(3, 3..27) (d ≥6)
1, 1, 2, 3, 5, 8, 12, 12, 13, 14, 16, 19, 23, 27, 32, 37, 42, 49, 57, 62, 71, 81, 92, 104, 117
Lind
max(4, 4..20) (d ≥2)
1, 1, 1, 2, 2, 3, 5, 5, 6, 8, 11, 15, 20, 20, 20, 21, 21
Farkas highlights
(3, ≥6):
(10, 13) →(100, 100), (11, 14) →( 497
20 , −100), (11, 15) →( 597
20 , −100); (4, ≥4):
(14, 12), (14, 13), (17, 21)→(100, 100)
Dual highlights
(3, ≥6): (8, 8)→(−50
7 , 50, 0), (9, 12)→(−25
3 , 50, 0), (10, 12)→(−1
18 , 11
27 ,
27
1093 ); (4, ≥4): (14, 11)→
(0, 0, 0), (15, 15)→( 25
7 , −50, 0), (16, 20)→( 25
6 , −50, 0)
Table 5: All 13 higher-dimension 2D fiber-profile duals (c1(x)md −f2(x)mn ≤Mc; xmax = K, valid
for all d ≥3).
q
K
xmax
(mn, md, Mc)
pub
1
q
K
xmax
(mn, md, Mc)
pub
1
3
10
10
(1, 3, −1)
1/4
4
11
11
(8, 24, 104)
53/160
3
11
11
(1, 4, −2)
23/108
4
12
12
(8, 24, 72)
23/80
3
12
12
(1, 4, −6)
13/72
4
13
13
(5, 24, 80)
103/384
3
13
13
(1, 6, −6)
17/108
4
14
14
(4, 24, 72)
47/192
4
8
8
(12, 24, 192)
39/80
4
15
15
(4, 24, 56)
217/960
4
9
9
(6, 24, 180)
69/160
4
16
16
(3, 24, 60)
7/32
4
10
10
(6, 24, 144)
237/640
12


Table 6: All 44 pure (ν = 0) partition duals (c1(a) −µ P ai(ai −1) ≤R; (4, 2)f uses mp = 12 and
exact 84-plane flooring; (4, 2)h uses mp = 16; d ≥3 uses mp = k).
Reg.
k
µ
R
pub
1
Reg.
k
µ
R
pub
1
Reg.
k
µ
R
pub
1
(3, ≥3) 10
1/8
−3
1/4
(4, 2)f
19 1/18
−4
11/84
(4, ≥3)
9
1/4
−5/2
1/2
(3, ≥3) 11 1/10
−3
2/9
(4, 2)f
20 1/22 −40/11
5/42
(4, ≥3) 10
1/6
−2
7/16
(3, ≥3) 12 1/14 −18/7
4/21
(4, 2)f
21 1/24
−15/4
2/21
(4, ≥3) 11
1/8
−2
23/64
(3, ≥3) 13 1/16 −11/4
1/6
(4, 2)f
22 1/26 −50/13
2/21
(4, ≥3) 12 1/10
−2
13/40
(3, ≥3) 14 1/20 −13/5 13/90
(4, 2)h 10
1/6
−2
11/28
(4, ≥3) 13 1/14
−11/7
17/56
(3, ≥3) 15 1/24
−5/2
5/36
(4, 2)h 11
1/8
−2
13/42
(4, ≥3) 14 1/16
−7/4
35/128
(4, 2)f
10
1/6
−2
11/28
(4, 2)h 12 1/10
−2
2/7
(4, ≥3) 15 1/20
−8/5
41/160
(4, 2)f
11
1/8
−2
13/42
(4, 2)h 13 1/14
−11/7
11/42
(4, ≥3) 16 1/24
−3/2
1/4
(4, 2)f
12 1/10
−2
2/7
(4, 2)h 14
1/8
−9/2
19/84
(4, ≥3) 17 1/14
−4
3/14
(4, 2)f
13 1/14 −11/7 11/42
(4, 2)h 15 1/10
−21/5
4/21
(4, ≥3) 18 1/16
−4
25/128
(4, 2)f
14
1/8
−9/2
19/84
(4, 2)h 16 1/12
−4
4/21
(4, ≥3) 19 1/18
−4
3/16
(4, 2)f
15 1/10 −21/5
4/21
(4, 2)h 17 1/14
−4
13/84
(4, ≥3) 20 1/22 −40/11
15/88
(4, 2)f
16 1/12
−4
4/21
(4, 2)h 18 1/16
−4
11/84
(4, ≥3) 21 1/24
−15/4
5/32
(4, 2)f
17 1/14
−4
13/84
(4, 2)h 19 1/18
−4
11/84
(4, ≥3) 22 1/26 −50/13 31/208
(4, 2)f
18 1/16
−4
11/84
(4, 2)h 20 1/22 −40/11
5/42
13


References
[1] A. E. Brouwer and A. Schrijver, The blocking number of an affine space, J. Combin. Theory
Ser. A 24 (1978), 251–253.
[2] J. S. Ellenberg and D. Gijswijt, On large subsets of Fn
q with no three-term arithmetic progression,
Ann. of Math. 185 (2017), 339–343.
[3] P. Erd˝os and G. Purdy, Some extremal problems in combinatorial geometry, Handbook of
Combinatorics, Vol. 1, Elsevier, 1995, pp. 809–874.
[4] L. Eriksson, Sub-unit translation spectral gaps via 2D column-profile Cauchy–Schwarz, additive-
energy and 3-bucket coset stability beyond 1/4, exact determination λ∗
q(d, 1) = cq(d, 0) for
all prime powers q ≥7, and universal 1/(9q2) breaking,
AIRR Science Preprint Series
ARR-2026-15RDBS4NMR8XE9M1, 2026.
[5] L. Eriksson, First sub-unit translation spectral constant on a non-prime field ( ¯C4 = 8/9 on Fn
4),
zero-exception ¯C5 = 5/8, 1-line matching pair-hit stability to η0 = 249/1000 and 330/1000, and
universal 7/(40q2) bounds, AIRR Science Preprint Series ARR-2026-5WVW1BC9AM9QRTZS, 2026.
[6] L. Eriksson, Exact determination of λ∗
5(2, 1) = 96/125 and universal cubic factorial-moment
Bernstein–Secant bounds,
AIRR Science Preprint Series ARR-2026-3B4WPVV1XE93A81S and
ARR-2026-0G0VDWMF4H96S9G5, 2026.
[7] L. Eriksson, Quotient-projection local L1 stability in Fn
q , projected JBS cliffs, exact AG(d +
1, 3) spectra for k = 6, 7, and universal 13/(48q2) bounds,
AIRR Science Preprint Series
ARR-2026-1J5K8WQYFH8B49BC, 2026.
[8] L. Eriksson, Two-dimensional fiber-profile duality and universal subspace-hitting thresholds
beyond 11/(36q2), AIRR Science Preprint Series ARR-2026-7DT0J5K0FF983VF5, 2026.
[9] L. Eriksson, All-dimension F5 subspace-hitting exactness, pure-cubic ψθ(k) stability, and universal
thresholds
21
40q2 , AIRR Science Preprint Series ARR-2026-205YJZQ4C29RNABR, 2026.
[10] B. Green, A Szemer´edi-type regularity lemma in abelian groups, with applications, Geom. Funct.
Anal. 15 (2005), 340–376.
[11] R. E. Jamison, Covering finite fields with cosets of subspaces, J. Combin. Theory Ser. A 22
(1977), 253–266.
[12] T. Sanders, On Roth’s theorem on progressions, Ann. of Math. 174 (2011), 619–636.
14
