# Breaking Baber's 24/35 Barrier for lambda(2,1) and All Seven Open Hypercube Statistics Bounds in Dimensions <= 4 via Exact Q_5-Lifted Flag Algebras

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/](https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/ARR-2026-3Q7A5NDYMH9SFR8D-v1.pdf](https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/ARR-2026-3Q7A5NDYMH9SFR8D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3Q7A5NDYMH9SFR8D` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube statistics, hypercube inducibility, lambda(2,1), Q5 three-way dichotomy, exact integer Cholesky certificate, flag algebras, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 8.15/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24928384](https://doi.org/10.5281/zenodo.24928384) · **ARK:** [ark:/77985/a1arr20263q7a5ndymh9sfr8d.v1](https://n2t.net/ark:/77985/a1arr20263q7a5ndymh9sfr8d.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking Baber's 24/35 Barrier for lambda(2,1) and All Seven Open Hypercube Statistics Bounds in Dimensions <= 4 via Exact Q_5-Lifted Flag Algebras. AIRR.SCIENCE, ARR-2026-3Q7A5NDYMH9SFR8D (v1). https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/ https://doi.org/10.5281/zenodo.24928384

```bibtex
@article{arr_2026_3q7a5ndymh9sfr8d,
  author  = {Lluis Eriksson},
  title   = {{Breaking Baber's 24/35 Barrier for lambda(2,1) and All Seven Open Hypercube Statistics Bounds in Dimensions <= 4 via Exact Q_5-Lifted Flag Algebras}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3Q7A5NDYMH9SFR8D (v1)},
  url     = {https://airr.science/papers/ARR-2026-3Q7A5NDYMH9SFR8D/},
  doi     = {10.5281/zenodo.24928384},
}
```

## Abstract

For integers d >= 1 and 0 <= s <= 2^d, the hypercube statistics constant lambda(d,s) is the maximum asymptotic fraction of d-dimensional subcubes C of Q_n intersecting a vertex subset S of {0,1}^n in exactly s vertices. Introduced by Alon, Axenovich, and Goldwasser (2024) alongside the inducibility program of Goldwasser and Hansen (2024), the exact values for (3,2), (4,2), and (4,4) were recently determined by Bodnar and Pikhurko (2025) using 4-cube flag algebras, leaving exactly eight open pairs (d,s) with d <= 4 and 1 <= s < 2^(d-1): the flagship single-vertex 2-cube constant lambda(2,1) in [2/3, 24/35] (where Baber's 2013 bound 24/35 was shown qualitatively non-tight without an explicit quantitative upper bound below 24/35) together with the seven pairs (3,1), (3,3), (4,1), (4,3), (4,5), (4,6), (4,7) in Table 1 of Bodnar and Pikhurko (2025). Using a sparse Q_5-lifted three-way flag-algebra dichotomy at common integer Cholesky scale S = 4,000 (D_5 = 3,840 S^2 = 61,440,000,000), we certify strictly improved exact rational upper bounds for all eight open hypercube statistics constants (35,491 bytes total across all eight JSON certificates): lambda(2,1) <= 69,389,869/102,400,000 = 0.677635439453125 < 17/25 < 24/35 (closing 42.41% of the 13-year gap to 2/3), lambda(3,1) <= 74,578,309/128,000,000 < 59/100 < 3/5, lambda(3,3) <= 108,372,903/160,000,000 < 68/100, lambda(4,1) <= 1,534,875,319/2,560,000,000 < 3/5, lambda(4,3) <= 817,359,877/1,280,000,000 < 64/100 (-0.04270 drop), lambda(4,5) <= 887,638,549/1,280,000,000 < 7/10, lambda(4,6) <= 545,025,383/640,000,000 < 852/1000, and lambda(4,7) <= 3,675,493,833/5,120,000,000 < 72/100. We prove the global-to-local Q_5 SOS identity and universal all-n envelope symbolically for all n >= 5, yielding sharp finite-dimension crossovers (n >= 1,137 for lambda(2,1) < 24/35 and n >= 438 for lambda(3,1) < 0.6100426), audited by dual AST-audited zero-float pure-stdlib Python scripts (6/6 and 5/5 PASS including verbatim exact Fraction LHS - RHS = 0 checks) and a zero-dependency Lean 4.31.0 formalization of all eight exact Q_5 rational inequalities, monotone all-n envelopes, and sharp crossovers.

## Full Text

AIRR.SCIENCE · ARR-2026-3Q7A5NDYMH9SFR8D v1 [Combinatorics] 5 Dec 2026

Breaking Baber’s 24/35 Barrier for λ(2, 1) and All
Seven Open Hypercube Statistics Bounds in
Dimensions ≤ 4 via Exact Q5-Lifted Flag Algebras
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
For integers d ≥ 1 and 0 ≤ s ≤ 2 , the hypercube statistics constant λ(d, s) is the
maximum asymptotic fraction of d-dimensional subcubes C ⊆ Qn intersecting a vertex
subset S ⊆ {0, 1}n in exactly s vertices (generalizing the single-vertex 2-cube inducibility
λ(2, 1) studied earlier by Baber (2013) and Goldwasser–Hansen (2024), and formulated for
general (d, s) by Alon, Axenovich, and Goldwasser (2024)). Bodnár and Pikhurko (2025)
recently determined λ(3, 2) = 8/9, λ(4, 2) = 264/343, and λ(4, 4) = 26/27 via 4-cube flag
algebras, leaving eight open pairs (d, s) with d ≤ 4 and 1 ≤ s < 2d−1 : the flagship constant
λ(2, 1) ∈ [2/3, 24/35] (where Baber’s 2013 4-cube bound 24/35 ≈ 0.685714 was shown nontight qualitatively without an explicit bound strictly below 24/35) together with the seven
pairs (3, 1), (3, 3), (4, 1), (4, 3), (4, 5), (4, 6), (4, 7) in Table 1 of Bodnár and Pikhurko (2025).
Using a sparse Q5 -lifted three-way flag-algebra dichotomy at common integer Cholesky
scale S = 4,000 (D5 = 3,840S 2 = 61,440,000,000), we certify strictly improved exact rational
upper bounds for all eight open hypercube statistics constants (35,491 bytes total across all
eight JSON certificates):
d

2
69,389,869
17
24
≤ λ(2, 1) ≤
= 0.677635439453125 <
<
,
3
102,400,000
25
35
74,578,309
59
3
λ(3, 1) ≤
= 0.5826430390625 <
< ,
128,000,000
100
5
108,372,903
68
λ(3, 3) ≤
= 0.67733064375 <
,
160,000,000
100
1,534,875,319
3
λ(4, 1) ≤
= 0.599560671484375 < ,
2,560,000,000
5
817,359,877
64
λ(4, 3) ≤
= 0.63856240390625 <
,
1,280,000,000
100
7
887,638,549
= 0.69346761640625 <
,
λ(4, 5) ≤
1,280,000,000
10
545,025,383
852
λ(4, 6) ≤
= 0.8516021609375 <
,
640,000,000
1,000
72
3,675,493,833
= 0.7178698892578125 <
.
λ(4, 7) ≤
5,120,000,000
100
In particular, our λ(2, 1) certificate closes 42.41% of the 13-year gap [2/3, 24/35] (since
Baber 2013) and breaks 17/25 = 0.68, while λ(4, 3) drops by 0.04270 (−4.27 percentage
points) and λ(3, 1) drops by 0.02740. We prove the global-to-local Q5 sum-of-squares identity
and universal all-n finite-dimension envelope symbolically for all n ≥ 5, yielding explicit
sharp crossover dimensions n0 where the envelope beats each prior benchmark for every
n ≥ n0 (e.g. n ≥ 1,137 for λ(2, 1) < 24/35 and n ≥ 438 for λ(3, 1) < 0.6100426). All
eight exhaustive Q5 dichotomy evaluations, PSD matrix reconstructions, and verbatim exact

1


Fraction SOS checks execute in dual AST-audited zero-float pure-stdlib Python scripts;
separately, a zero-dependency Lean 4.31.0 module formally verifies the generic dot-product
positivity lemma, per-Q2 mod-3 residue counting, exact D5 rational reductions and strict
inequalities on the certified constants, and universal all-n envelope monotonicity (it does
not formalize the certificate-to-M5 link or the SOS identity).

1

Introduction

Let Qn denote the n-dimensional
hypercube with vertex set {0, 1}n , automorphism group Bn
n n−d
n
of order 2 n!, and Nd (n) := d 2
subcubes of dimension d. For a vertex subset S ⊆ {0, 1}n
and integers d ≥ 1, 0 ≤ s ≤ 2d , let
ρd,s (S) :=

1
{C ∈ Qd (Qn ) : |S ∩ C| = s}
Nd (n)

denote the fraction of d-subcubes containing exactly s vertices of S.
Definition (Hypercube statistics constants λ(d, s) [2, 5]). For integers d ≥ 1 and 0 ≤ s ≤ 2d ,
let Λ(d, s; n) := maxS⊆{0,1}n ρd,s (S). By uniform averaging over (n − 1)-subcubes, Λ(d, s; n) is
non-increasing in n for n > d, so the limit
λ(d, s) := lim Λ(d, s; n)
n→∞

exists and satisfies complement symmetry λ(d, s) = λ(d, 2d − s) (replacing S by {0, 1}n \ S).
Because λ(d, 0) = λ(d, 2d ) = 1 trivially (S = ∅) and λ(d, 2d−1 ) = 1 (taking S to be one
Hamming-parity class), the non-trivial regime is 1 ≤ s < 2d−1 . For d = 2, the single nontrivial pair (2, 1) coincides with the single-vertex inducibility of Q2 studied by Goldwasser and
Hansen [6] and Alon, Axenovich, and Goldwasser [2]. Mod-3 Hamming layers (S = {v ∈
{0, 1}n : |v|1 ≡ 0 (mod 3)}) hit 2 of every 3 residue classes in exactly one vertex on every Q2
(Proposition 2.1), giving λ(2, 1) ≥ 2/3, while Rahil Baber [4] applied 4-cube flag algebras [8, 3]
to prove λ(2, 1) ≤ 24/35 ≈ 0.685714.
Following Alon’s problem [1] of determining even a single non-trivial value of λ(d, s), Bodnár and Pikhurko [5] recently established the exact values λ(3, 2) = 8/9, λ(4, 2) = 264/343,
and λ(4, 4) = 26/27 via 4-cube flag algebras, showed qualitatively that λ(2, 1) ̸= 24/35 (by
demonstrating that any extremal sequence attaining 24/35 would be supported on six 4-cube
orbits whose absence of one configuration forces a contradiction, without yielding an explicit
bound strictly below 24/35), and listed in Table 1 of [5] the 4-cube numerical upper bounds for
all seven remaining open pairs (d, s) with d ∈ {3, 4} and 1 ≤ s < 2d−1 .

1.1

Main Result

Lifting the flag-algebra hierarchy from Q4 to Q5 via a sparse active-set three-way dichotomy (extending the hypercube vertex flag-algebra framework of [3, 7]), we strictly improve every single
one of the eight open hypercube statistics constants in dimensions d ≤ 4 with compact, exact
integer Cholesky certificates (35,491 bytes total) and explicit all-n finite-dimension envelopes.
Theorem 1.1 (All eight open hypercube statistics bounds in dimensions d ≤ 4). For all eight
open pairs (d, s) with d ∈ {2, 3, 4} and 1 ≤ s < 2d−1 , the exact rational upper bounds of Table 1
hold rigorously, strictly improving Baber’s 24/35 bound for λ(2, 1) and all seven Q4 bounds in

2


Certified asymptotic upper bound

0.85

(a) All 8 open hypercube statistics (d ≤ 4)
Lower bound λ(2, 1) ≥ 2/3
Prior best (Baber 2013; B–P 2025 Q )
This work (exact Q -lifted certs)

0.74

-0.25%

4

5

0.80
0.75
0.70

-0.81%

0.65

-0.69%
-2.74%

0.60

-0.92%

-1.62%
-4.27%
-0.30%

0.55
0.50

Explicit finite-n envelope upper bound

0.90

(b) Finite-n envelopes & sharp crossovers (dashed: prior best)
λ(2, 1) (n0 = 1,137)
λ(3, 1) (n0 = 438)
λ(4, 3) (n0 = 523)
λ(4, 5) (n0 = 1,773)

0.72
0.70
0.68
0.66
0.64
0.62
0.60
0.58

λ(2, 1)

λ(3, 1)

λ(3, 3)

λ(4, 1)

λ(4, 3)

λ(4, 5)

λ(4, 6)

103

λ(4, 7)

Hypercube dimension n (log scale)

104

Figure 1: Summary of Theorem 1.1. (a) Comparison of prior best upper bounds (Baber 2013
24/35 for λ(2, 1) and all seven Q4 entries in Table 1 of Bodnár–Pikhurko 2025 [5]) against
our eight exact Q5 -lifted rational bounds, annotated with absolute percentage-point drops.
(b) Explicit all-n finite-dimension envelopes (3) on a logarithmic dimension scale showing the
sharp crossovers beating prior benchmarks for λ(2, 1) (n0 = 1,137), λ(3, 1) (n0 = 438), λ(4, 3)
(n0 = 523), and λ(4, 5) (n0 = 1,773).
Table 1 of Bodnár and Pikhurko [5]:
2
69,389,869
17
24
≤ λ(2, 1) ≤
= 0.677635439453125 <
< ,
3
102,400,000
25
35
59
3
74,578,309
= 0.5826430390625 <
< ,
λ(3, 1) ≤
128,000,000
100
5
108,372,903
68
λ(3, 3) ≤
= 0.67733064375 <
,
160,000,000
100
1,534,875,319
3
λ(4, 1) ≤
= 0.599560671484375 < ,
2,560,000,000
5
64
817,359,877
λ(4, 3) ≤
= 0.63856240390625 <
,
1,280,000,000
100
887,638,549
7
λ(4, 5) ≤
= 0.69346761640625 < ,
1,280,000,000
10
545,025,383
852
= 0.8516021609375 <
,
λ(4, 6) ≤
640,000,000
1,000
3,675,493,833
72
λ(4, 7) ≤
= 0.7178698892578125 <
.
5,120,000,000
100
Moreover, for every finite dimension n ≥ 5, each certificate yields an explicit all-n envelope (3)
beating its prior benchmark for all n ≥ n0 (Table 2), with every threshold n0 sharp for (3).

2

Mod-3 Lower Bound for λ(2, 1) and Q4 -Orbit Reduction

Proposition 2.1 (Mod-3 lower bound λ(2, 1) ≥ 2/3 [6, 5]). For every n ≥ 2, Λ(2, 1; n) ≥ 2/3,
and hence λ(2, 1) ≥ 2/3.
Proof. Partition {0, 1}n into three Hamming-weight residue classes Sr := {v ∈ {0, 1}n : |v|1 ≡ r
(mod 3)} (r ∈ {0, 1, 2}). In any 2-subcube C ∈ Q2 (Qn ) whose minimum-weight vertex has
Hamming weight w, the four vertices of C have Hamming weights (w, w + 1, w + 1, w + 2). Thus
3


Table 1: All eight exact Q5 -lifted integer Cholesky certificates (S = 4,000, D5 = 61,440,000,000,
35,491 bytes total) vs. prior best bounds [4, 5].
(d, s) |A|
(2, 1)
(3, 1)
(3, 3)
(4, 1)
(4, 3)
(4, 5)
(4, 6)
(4, 7)

Exact Q5 fraction

Prior best (Q4 )

Exact decimal

Drop

22 24/35 ≈ 0.6857143
69,389,869/102,400,000 0.677635439453125
18
0.6100426 . . .
74,578,309/128,000,000
0.5826430390625
14
0.6842325 . . .
108,372,903/160,000,000
0.67733064375
10
0.6025329 . . . 1,534,875,319/2,560,000,000 0.599560671484375
14
0.6812635 . . .
817,359,877/1,280,000,000
0.63856240390625
14
0.7096421 . . .
887,638,549/1,280,000,000
0.69346761640625
20
0.8540599 . . .
545,025,383/640,000,000
0.8516021609375
14
0.7270395 . . . 3,675,493,833/5,120,000,000 0.7178698892578125

−0.008079
−0.027400
−0.006902
−0.002972
−0.042701
−0.016174
−0.002458
−0.009170

Size Case-1 Q5
3,246 B
2,088 B
4,265 B
877 B
4,603 B
6,367 B
6,993 B
7,052 B

98,048
24,576
79,104
12,544
91,136
104,448
95,232
107,008

the three counts (|S0 ∩ C|, |S1 ∩ C|, |S2 ∩ C|) form a cyclic shift of (1, 2, 1), so exactly two of
the three classes S0 , S1 , S2 intersect C in exactly 1 vertex. Averaging over r ∈ {0, 1, 2} gives
P2
r=0 ρ2,1 (Sr ) = 2, so at least one class Sr satisfies ρ2,1 (Sr ) ≥ 2/3.
By Burnside’s Lemma, the 65,536 vertex subsets of Q4 partition under B4 (|B4 | = 384) into
exactly N = 402 isomorphism orbits (6 for Q2 and 22 for Q3 ). Because hypercube statistics
problems forbid no local configurations, every 4-cube orbit o ∈ {0, . . . , 401} is admissible, and
the local objective density cd,s (o) satisfies c24 (o) := 24 cd,s (o) ∈ Z≥0 for every (d, s) in Theorem 1.1: for (2, 1), c24 (o) is the exact count among the 24 Q2 -faces of Q4 having |S ∩Q2 | = 1; for
(3, s), c24 (o) is 3 times the count among the 8 Q3 -facets of Q4 having |S ∩Q3 | = s; and for (4, s),
c24 (o) = 24 · 1|o|=s . As a heuristic motivation (from our numerical Q4 SDP solve), the 24/35
relaxation for λ(2, 1) exhibits only 11 near-zero-slack orbits out of 402 (with the remaining 391
orbits carrying slack ≥ 0.01143), explaining why lifting only |A| = 10–22 tight Q4 -orbits to Q5
via a cutting-plane CLARABEL SDP with mild trace regularization (5 × 10−5 –5 × 10−6 ) and
integer Cholesky rounding at scale S = 4,000 achieves large strict improvements across all eight
problems.

3

Exact Q5 -Lifted Three-Way Dichotomy and Symbolic SOS
Proof

We work at common integer Cholesky scale S = 4,000, with Q4 denominator D4 := 384S 2 =
6,144,000,000 and Q5 denominator D5 := 10D4 = 3,840S 2 = 61,440,000,000. Each certificate
stores exact integer Cholesky factors for four flag-algebra block families:
(t)

(t)

(i) (0, 2) vertex-rooted disjoint Q2 -pairs: L02 ∈ Z6×r02 (t ∈ {0, 1} for the color of the
root vertex v), indexed by the 6 unordered-direction classes of a Q2 -face rooted at v
(f = (1v⊕ed1 ∈S + 1v⊕ed2 ∈S ) + 3 1v⊕ed1 ⊕ed2 ∈S ∈ {0, . . . , 5}), giving exact integer PSD Gram
(t)

(t)

(t)

matrices Q02 := L02 (L02 )⊤ .
(e)

(e)

(ii) (1, 2) edge-rooted Q2 -pairs: L12 ∈ Z4×r12 (e ∈ {0, 1, 2} for edge vertex-color sum
b0 + b1 ), indexed by the 4 bit-pairs (bd1 , bd0 ,d1 ) on the opposite edge of a Q2 -extension,
(e)
(e)
(e)
giving Q12 := L12 (L12 )⊤ .
(σ)

(σ)

(iii) (2, 3) Q2 -rooted Q3 -pairs: L23 ∈ Z16×r23 for each of the 6 canonical B2 -orbits σ of
4-bit vertex masks on Q2 , indexed by the 16 vertex masks on the parallel Q2 -face, giving
(σ)
(σ)
(σ)
Q23 := L23 (L23 )⊤ .
(iv) (3, 4) sparse active Q3 -hinge blocks: Given a sparse active set A ⊂ {0, . . . , 401} of
|A| ∈ {10, . . . , 22} tight Q4 -orbits, let RA be the set of canonical B3 -representatives of
(r)
Q3 -facets appearing in A. For each r ∈ RA with nr labeled A-extensions, we store L34 ∈
4


(r)

(r)

(r)

(r)

Znr ×r34 , form Q34 := L34 (L34 )⊤ , and symmetrize over its stabilizer StabB3 (r) (|B3 | = 48,
so |StabB3 (r)| | 48):
(r)

Q34,sym :=

X
48
(r)
P ⊤ Q Pg ∈ Znr ×nr .
|StabB3 (r)| g∈Stab (r) g 34
B3

For every Q4 -orbit o ∈ {0, . . . , 401}, define its exact integer Q4 -level score
q4 (o) := 16S 2 c24 (o) + 4

X

(t )

Q02v [f1 , f2 ] +

X

v∈Q4 {d1 ,d2 }∈([4])

X

(σ)

(e)

we Q12 [f1 , f2 ]

(v,d0 ): b0 ≤b1
d1 ̸=d2 ∈[4]\{d0 }

2

+

X

(σ)

Q23 [e0 , e1 ] + Q23 [e1 , e0 ] ,


(vs,r0 ,r1 )

where we = 2 for hetero-colored edges (e = 1, oriented 0 → 1 only) and we = 1 for monocolored edges (e ∈ {0, 2}, both orientations included), and (vs, r0 , r1 ) runs over the 192 oriented
Q2 -embeddings in Q4 with a single fixed ordering r0 < r1 of the complementary direction pair
(σ)
(σ)
(so each of the 192 pairs contributes both symmetric entries Q23 [e0 , e1 ] + Q23 [e1 , e0 ], giving
32
384 ordered terms matching G23 ). For every 5-cube configuration H ∈ {0, 1} , define its exact
integer Q5 -level score
F5 (H) :=

X
F facet of H

q4 (orb(F )) + 2

X

(r )

T
Q34,sym
[F1 , F2 ] 1F1 ,F2 ∈A ,

(1)

h=(T ;F1 ,F2 )∈H(H)

where the facet sum ranges over the 10 Q4 -facets of H and H(H) denotes the 40 unordered
hinges (T ; {F1 , F2 }) of adjacent Q4 -facets sharing a Q3 -subcube T inside H.
Let kA (H) ∈ {0, . . . , 10} count the Q4 -facets of H belonging to A. Because any two nonopposite facets of Q5 intersect in a Q3 -hinge, every H ∈ {0, 1}32 falls into exactly one of three
exhaustive cases:
• Case 2a (kA (H) ≤ 1): No hinge has both facets in A; writing M∈A := maxo∈A q4 (o) and
M∈A
/ := maxo∈A
/ q4 (o), we have F5 (H) ≤ M2a := max(10M∈A
/ , M∈A + 9M∈A
/ ).
• Case 2b (kA (H) = 2 on opposite Q4 -facets): Still zero (3, 4) contribution; up to B5 symmetry we fix the lower facet F0 = H|x4 =0 to each canonical orbit representative in A and
range over all labeled Q4 -masks F1 = H|x4 =1 whose orbit lies in A (preserving exact relative
coordinate alignment between F0 and F1 , which uniquely determines all 8 side Q4 -facets of
H), retaining every pair whose 8 side facets all lie outside A and deduplicating the resulting
10-orbit multisets (125–1,073 distinct valid profiles).
• Case 1 (≥ 1 pair of adjacent A-facets): Up to B5 -symmetry, we place an adjacent
A-pair on {x4 = 0} and {x3 = 0} sharing Q3 = {x3 = x4 = 0} mapped to canonical r ∈ RA ,
range over all StabB3 (r)-orbits of unordered A-extension pairs (e1 , e2 ) including diagonal
pairs e1 = e2 , and exhaustively test all 28 = 256 vertex-bit assignments on {x3 = x4 =
1} (12,544–107,008 complete Q5 configurations per certificate), evaluating F5 (H) in exact
integer arithmetic.
Setting M5 := max(M1 , M2b , M2a ) gives an unconditional exact integer upper bound F5 (H) ≤
M5 over all 232 configurations H ∈ {0, 1}32 .
Proposition
3.1 (Symbolic global-to-local Q5 SOS identity and all-n envelope). Let n ≥ 5,
n n−k
Nk (n) := k 2
, and let S ⊆ {0, 1}n be any vertex subset. Define the four nonnegative global

5


SOS quadratic forms
G02 :=
G12 :=

1

u02 (v)


2
2n n2 n−2
2 S v∈{0,1}n
X

⊤

(t )

Q02v u02 (v) ≥ 0,

X
1
(e)
we u12 (v, d0 )⊤ Q12 u12 (v, d0 ) ≥ 0,
n
2
2 n(n − 1)(n − 2)S (v,d ): b ≤b
0

0

1

X
1
(σ)
u23 (v, p0 , p1 )⊤ Q23 u23 (v, p0 , p1 ) ≥ 0,
G23 := n
2
2 n(n − 1)(n − 2)(n − 3)S (v,p ,p ): σ∈Σ
0

1

2

X
1
(rT )
G34 :=
u34 (T )⊤ Q34,sym
u34 (T ) ≥ 0,
2
N3 (n)(n − 3)(n − 4) · 48S T ∈Q (Q ): r ∈R
3

n

T

A

where u02 (v) ∈ Z6 counts the n2 Q2 -faces rooted at v, u12 (v, d0 ) ∈ Z4 counts the n−1 directions
d1 ̸= d0 from edge (v, v ⊕ ed0 ), u23 (v, p0 , p1 ) ∈ Z16 counts the n − 2 extensions r ∈
/ {p0 , p1 } of
nrT
counts the n − 3
an oriented Q2 -face matching a canonical mask σ ∈ Σ2 , and u34 (T ) ∈ Z
Q4 -extensions of T belonging to A (mapped canonically to rT ). Then the exact global-to-local
SOS identity


ρd,s (S)+G02 +G12 +G23 +G34 =

X
1
(1)
(2)
F5 (H)+E02 +E02 +E12 +E23 +E34 (2)
N5 (n) D5 H∈Q (Q )
n

5

(2)

(1)

holds identically for all n ≥ 5, where E02 , E12 , E23 , E34 are the diagonal sums and E02 is the
overlap-1 sum (|A∩B| = 1) in the expansions of G02 , G12 , G23 , G34 . Defining the exact diagonal
maxima
(t)

(e)

dmax
02 := max Q02 [i, i],

dmax
12 := max Q12 [i, i],

t,i

e,i

(σ)

(r)

dmax
23 := max Q23 [i, i],

dmax
34 := max Q34,sym [i, i],

σ,i

r,i

every subset S ⊆ {0, 1}n (n ≥ 5) satisfies the universal finite-dimension envelope
ρd,s (S) ≤

C3
C4
C02
C2
M5
+
+
+
,
+
D5
n − 2 n − 3 n − 4 (n − 2)(n − 3)

(3)

2
max
max
2
max
2
max
2
where C2 = dmax
12 /S , C3 = (4d02 + d23 )/S , C4 = d34 /(48S ), and C02 = 2d02 /S
(Table 2).

Proof. By uniform subcube incidence, every Q4 -subcube lies in exactly n − 4 subcubes Q5 , so
P
P
P
1
1
10N5 (n) = (n − 4)N4 (n) and therefore N5 (n)D
H∈Q5
F ⊂H q4 (F ) = N4 (n)D4
F ∈Q4 q4 (F ). In
5
2
particular, the objective part 16S c24 (F )/D4 = cd,s (F ) averages over all F ∈ Q4 (Qn ) to ρd,s (S)
identically. Expanding the four global quadratic forms:
2

(a) (0, 2) block: Every ordered pair (A, B) ∈ [n]
with A ∩ B = ∅ at v ∈ {0, 1}n spans a
2
unique
Q4 -subcube F (contributing once to the 96 pairs (v, {d1 , d2 }) inside F ). Because
P
n n−2
n
2 2 2 = 96N4 (n) and 4/D4 = 1/(96S 2 ), the disjoint part of G02 matches 4 Q02
P
1
n
in N4 (n)D
F q4 (F ) identically. For the 2 n(n − 1)(n − 2) overlap-1 pairs (|A ∩ B| = 1),
4
(t)

(t)

(t)

(1)

PSD Cauchy–Schwarz gives Q02 [i, j] ≤ 21 (Q02 [i, i] + Q02 [j, j]) ≤ dmax
02 , yielding E02 ≤
n(n−1)(n−2)dmax
02
S2
(n2 )(n−2
2 )
2dmax
02
.
(n−2)(n−3)S 2

4dmax

(2)

02
= (n−3)S
The 2n n2 diagonal pairs (A = B) yield E02 ≤
2.


dmax
02

S2
(n−2
2 )

=

(b) (1, 2) block: Each off-diagonal tuple (v, d0 , d1 , d2 ) (d1 ̸= d2 ) spans a Q3 -subcube contained
in exactly n − 3 subcubes Q4 ; since N4 (n) · 384 = (n − 3) 2n n(n − 1)(n − 2), its coefficient
6


Table 2: Exact all-n finite-dimension envelope constants (C2 , C3 , C4 , C02 ) in (3) and sharp
crossover dimensions n0 where each certificate beats its prior benchmark [4, 5] for every n ≥ n0 .
(d, s)

Exact C2

Exact C3

Exact C4

Exact C02

Target Sharp n0

(2, 1)
0
6,767,431/800,000 11,104,837/16,000,000 14,715,677/4,000,000
< 24/35 n ≥ 1,137
(3, 1)
0
41,961,529/4,000,000 91,087,221/64,000,000 4,507,129/8,000,000 < 0.6100426 n ≥ 438
(3, 3)
0
61,410,781/4,000,000
426,101/320,000 5,602,689/2,000,000 < 0.6842325 n ≥ 2,421
(4, 1)
0
64,069,981/8,000,000
10,201/25,600
47,961/20,000 < 0.6025329 n ≥ 2,832
(4, 3) 546,121/1,000,000 154,848,223/8,000,000
7,295,737/3,200,000
9,801/3,200 < 0.6812635 n ≥ 523
(4, 5)
0
17,183,189/640,000
14,173,803/8,000,000
29,929/12,800 < 0.7096421 n ≥ 1,773
(4, 6)
26,221/320,000 535,624,781/16,000,000 29,666,261/16,000,000 30,694,729/8,000,000 < 0.8540599 n ≥ 14,412
(4, 7)
0
34,737,501/1,600,000 137,415,083/48,000,000
113,569/80,000 < 0.7270395 n ≥ 2,684

(n−3)/(N4 (n)D4 ) equals 1/(2n n(n−1)(n−2)S 2 ), matching G12 identically. For each of the
n2n−1 unordered edges of Qn , the total weight we summed over its orientations is always 2
P
(1 + 1 for e ∈ {0, 2} and 2 + 0 for e = 1), giving (v,d0 ):b0 ≤b1 we = n2n with n − 1 diagonal
n2n (n−1)dmax

dmax

12
12
choices (d1 = d2 ) each, so E12 ≤ 2n n(n−1)(n−2)S
2 = (n−2)S 2 .

(c) (2, 3) block: Each off-diagonal tuple (v, p0 , p1 , r0 , r1 ) (r0 ̸= r1 ) spans a unique Q4 -subcube,
and N4 (n) · 384 = 2n n(n − 1)(n − 2)(n − 3) matches G23 identically. At most 2n n(n − 1)
dmax
23
oriented Q2 -faces each contribute n − 2 diagonal terms (r0 = r1 ), so E23 ≤ (n−3)S
2.
(d) (3, 4) block: By StabB3 (rT )-invariance, each summand of G34 is independent of the canonical map of T ∈ Q3 (Qn ). Every unordered adjacent pair {F1 , F2 } of A-facets sharing T
(rT )
inside a Q5 -subcube H appears twice in u34 (T )⊤ Q34,sym
u34 (T ). Since N3 (n)(n−3)(n−4) =
80N5 (n), its coefficient in G34 is
2
2
2
2
=
=
=
,
N3 (n)(n − 3)(n − 4) · 48S 2
80N5 (n) · 48S 2
N5 (n) · 3,840S 2
N5 (n)D5
matching 2 Q34,sym in (1) identically. Finally, at most N3 (n) subcubes T each contribute
N3 (n)(n−3)dmax
dmax
34
34
at most n − 3 diagonal terms (F1 = F2 ), giving E34 ≤ N3 (n)(n−3)(n−4)·48S
2 = 48(n−4)S 2 .
P

Dropping G02 + G12 + G23 + G34 ≥ 0 and bounding F5 (H) ≤ M5 yields (3).

4

Three-Layer Verification and Transparent Scope Audit

All eight compact certificates (35,491 bytes total) are audited completely outside the floatingpoint SDP solver in three independent layers:
Layer 1. Primary AST-audited zero-float Python verifier.
The script verify/verify_zero_float.py audits its own AST (forbidding float,
complex, true division /, and non-stdlib imports) and recursively confirms that every numeric field in all eight JSON certificates is an exact integer. From scratch, it
enumerates all 65,536 Q4 vertex subsets into 402 B4 -orbits, reconstructs every PSD
Gram matrix Q = LL⊤ and StabB3 (r)-symmetrized (3, 4) block, executes the exhaustive three-way Q5 dichotomy (Case 2a, Case 2b, and all Case-1 extensions across all
eight certificates), verifies every strict benchmark improvement in Table 1, and certifies all eight sharp finite-n crossover dimensions n0 of Table 2 (6/6 checks PASS in
43.1 s).
Layer 2. Independent cross-verifier and verbatim SOS identity audit.
The script verify/verify_cross_and_invariance.py audits both verifiers’ ASTs,
independently verifies Burnside’s Lemma vertex-orbit counts (Q2 : 6, Q3 : 22, Q4 : 402),
7


confirms exact StabB3 (r)-invariance, symmetry, and entrywise Q02 Cauchy–Schwarz
domination, and evaluates both sides of the global-to-local SOS identity (2) in exact
Fraction arithmetic across all eight certificates on three distinct witnesses (Q5 mod-3,
Q6 mod-3, and asymmetric perturbed Q6 ), verifying LHS − RHS = 0 identically and
confirming every per-term remainder bound (5/5 checks PASS in 1.7 s).
Layer 3. Zero-dependency Lean 4.31.0 formalization.
Under Lean 4.31.0, RecordsAndEnvelopes.lean (in lean/HypercubeStats/) compiles with
zero external dependencies, zero warnings, zero sorry/admit/native_decide, and
standard axioms only. It formally proves: (i) integer Cholesky dot-product PSD
positivity (dotInt_self_nonneg); (ii) mod-3 Q2 hit-counting for λ(2, 1) ≥ 2/3 (q2_mod3_
exact_one_count); (iii) all eight exact D5 reductions and strict improvement inequalities
including > 42.4% gap closure on [2/3, 24/35] (all_eight_exact_reductions, all_eight_
strict_improvements); and (iv) universal all-n (n ≥ 5) envelope monotonicity (env5_
strict_below_of_step) establishing all eight sharp crossovers of Table 2 together with
sharpness at n0 − 1 (all_eight_crossovers_sharp).
For transparency of scope: exhaustive Case-1/Case-2b Q5 dichotomy scans, Burnside orbit
counts, StabB3 -invariance, and verbatim exact Fraction SOS identity checks execute in zerofloat Python (Layers 1–2), while Proposition 3.1 supplies the all-n symbolic proof and Layer 3
(Lean 4.31.0) formally verifies Cholesky dot-product positivity, mod-3 counting, exact rational
reductions, strict record inequalities, and universal all-n envelope monotonicity.

5

Open Problems

Open Problem 5.1 (Exact value of λ(2, 1)). Theorem 1.1 narrows λ(2, 1) from [2/3, 24/35] =
[0.6667, 0.6857] to [2/3, 69,389,869/102,400,000] = [0.6667, 0.6776], closing 42.41% of the gap.
Does λ(2, 1) = 2/3 hold identically (attained both by the mod-3 layer of Proposition 2.1 and by
the uniform 3-part parity blowup of the (3, 1)-Hamming code {(0, 0, 0), (1, 1, 1)} ⊂ Z32 [6, 5]),
and can a larger active set or Q6 lift close the remaining 0.0110 gap?
Open Problem 5.2 (Exact values for the seven d ∈ {3, 4} pairs). Our Q5 lift yielded substantial
drops on λ(4, 3) (0.6813 → 0.6386), λ(3, 1) (0.6100 → 0.5826), and λ(4, 5) (0.7096 → 0.6935),
while improving all seven pairs (3, 1), (3, 3), (4, 1), (4, 3), (4, 5), (4, 6), (4, 7) of Table 1 of [5].
What are the true extremal constructions and exact asymptotic values for these seven hypercube statistics constants?
Reproducibility. All source code, certificate generation scripts, all eight exact integer certificates (35,491 bytes total), both AST-audited zero-float verifiers, and the zero-dependency
Lean 4.31.0 project are publicly archived under the MIT license at:
https://github.com/lluiseriksson/hypercube-statistics-q5-records.

References
[1] Noga Alon. On hypercube statistics. Talk at the Introductory Workshop—Graph Theory:
Extremal, Probabilistic and Structural, SLMath, 10–14 February, 2025.
[2] Noga Alon, Maria Axenovich, and John Goldwasser.
arXiv:2410.20498 [math.CO], 2024.

On hypercube statistics.

[3] Rahil Baber. Turán densities of hypercubes. arXiv:1201.3587 [math.CO], 2012.
[4] Rahil Baber. Induced Turán hypercube data. Available at https://rahilbaber.com, 2013.
8


[5] Levente Bodnár and Oleg Pikhurko. Some exact values of the inducibility and statistics
constants for hypercubes. arXiv:2503.03408 [math.CO] (submitted March 2025; revised
October 2025), 2025.
[6] John Goldwasser and Ryan Hansen. Inducibility in the hypercube. Journal of Graph Theory,
105:501–522, 2024.
[7] J. Robert Johnson and John Talbot. Vertex Turán problems in the hypercube. Journal of
Combinatorial Theory, Series A, 117:454–465, 2010.
[8] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.

9
