# Lower k-Hitting Edge Densities of the 3-Cube and Doubly-Edge-Punctured Q_3 Separations via Exact Rational Flag Algebras

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/](https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/ARR-2026-590HPBX4ZF8AQ9PJ-v1.pdf](https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/ARR-2026-590HPBX4ZF8AQ9PJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-590HPBX4ZF8AQ9PJ` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube edge k-hitting sets, 3-cube edge Turan density, doubly-edge-punctured 3-cube, Q4 three-way dichotomy, exact integer Cholesky certificate, flag algebras, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.47/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026590hpbx4zf8aq9pj.v1](https://n2t.net/ark:/77985/a1arr2026590hpbx4zf8aq9pj.v1)

## How to Cite

> Lluis Eriksson (2026). Lower k-Hitting Edge Densities of the 3-Cube and Doubly-Edge-Punctured Q_3 Separations via Exact Rational Flag Algebras. AIRR.SCIENCE, ARR-2026-590HPBX4ZF8AQ9PJ (v1). https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/

```bibtex
@article{arr_2026_590hpbx4zf8aq9pj,
  author  = {Lluis Eriksson},
  title   = {{Lower k-Hitting Edge Densities of the 3-Cube and Doubly-Edge-Punctured Q_3 Separations via Exact Rational Flag Algebras}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-590HPBX4ZF8AQ9PJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-590HPBX4ZF8AQ9PJ/},
}
```

## Abstract

For 1 <= k <= 12, let c_e^(k)(Q_3) denote the minimum asymptotic density of an edge subset D of E(Q_n) that intersects every 3-dimensional subcube Q_3 of Q_n in at least k edges (equivalently, 1 - c_e^(k)(Q_3) is the maximum asymptotic edge density of a subgraph of Q_n avoiding subcube-embedded copies of all Q_3-subgraphs with strictly more than 12 - k edges). While Offner 4-coloring gives c_e^(1)(Q_3) <= 1/4, mod-3 edge layers give c_e^(2)(Q_3) <= c_e^(3)(Q_3) <= 1/3, and mod-2 edge layers determine c_e^(6)(Q_3) = 1/2 exactly, no strict separations across the higher steps k = 3, 4, 5 were previously certified, nor was any 10-edge doubly-edge-punctured 3-cube Q_3 \ {e_1, e_2} separated below pi_e(Q_3) >= 3/4. Using seven compact Q_4-lifted three-way flag-algebra exact integer Cholesky certificates (21,494 bytes total at scale S = 4,000, denominator D_4 = 6,144,000,000), we certify the entire lower Q_3 edge k-hitting hierarchy (3 <= k <= 6): c_e^(1)(Q_3) <= 1/4 < 3/10 < 77,060,223/256,000,000 <= c_e^(3)(Q_3) <= 1/3, c_e^(3)(Q_3) <= 1/3 < 38/100 < 1,532,271/4,000,000 <= c_e^(4)(Q_3) <= 1/2, and 5/12 < 9/20 < 702,872,917/1,536,000,000 <= c_e^(5)(Q_3) <= c_e^(6)(Q_3) = 1/2, establishing unconditional strict separations c_e^(1)(Q_3) < c_e^(3)(Q_3) (ruling out any 4-coloring hitting every Q_3 in >= 3 edges) and c_e^(3)(Q_3) < c_e^(4)(Q_3) across the mod-3 threshold 1/3. We further classify all four isomorphism classes of doubly-edge-punctured 3-cubes Q_3 \ {e_1, e_2}: deleting two adjacent edges (P_3) strictly separates below 3/4, 2/3 <= pi_e(Q_3 \ P_3) <= 23,356,387/32,000,000 = 0.72988709375 < 73/100 < 3/4 <= pi_e(Q_3), whereas antipodal, skew, and opposite-C_4 deletions satisfy pi_e <= 195,982,013/256,000,000 < 77/100, pi_e <= 49,000,203/64,000,000 < 77/100, and pi_e <= 4,955,601/6,400,000 < 78/100. Every certificate yields an explicit all-n finite-dimension envelope (for example, ex_e(Q_n, Q_3 \ P_3)/e(Q_n) < 3/4 for all n >= 145, and 3-hitting density > 1/4 for all n >= 35), verified by dual AST-audited zero-float pure-stdlib Python scripts (including verbatim exact Fraction global-to-local SOS identity audits) and a zero-dependency Lean 4.31.0 formalization.

## Full Text

AIRR.SCIENCE · ARR-2026-590HPBX4ZF8AQ9PJ v1 [Combinatorics] 5 Dec 2026

Lower k-Hitting Edge Densities of the 3-Cube and
Doubly-Edge-Punctured Q3 Separations via Exact
Rational Flag Algebras
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
(k)
For 1 ≤ k ≤ 12, let ce (Q3 ) denote the minimum asymptotic density of an edge subset

D ⊆ E(Qn ) that intersects every 3-dimensional subcube Q3 ⊆ Qn in at least k edges
(k)
(equivalently, 1 − ce (Q3 ) is the maximum asymptotic edge density of a subgraph of Qn
avoiding subcube-embedded copies of all Q3 -subgraphs with strictly more than 12−k edges).
(3)
(2)
(1)
While Offner’s 4-coloring gives ce (Q3 ) ≤ 1/4, mod-3 edge layers give ce (Q3 ) ≤ ce (Q3 ) ≤
(6)
1/3, and mod-2 edge layers determine ce (Q3 ) = 1/2 exactly, no strict separations across the
higher steps k = 3, 4, 5 were previously certified, nor was any 10-edge doubly-edge-punctured
3-cube Q3 \ {e1 , e2 } separated below πe (Q3 ) ≥ 3/4.
Using seven compact Q4 -lifted three-way flag-algebra exact integer Cholesky certificates
(21,494 bytes total at scale S = 4,000, denominator D4 = 6,144,000,000), we certify the
entire lower Q3 edge k-hitting hierarchy (3 ≤ k ≤ 6):
1
3
77,060,223
1
<
<
≤ c(3)
e (Q3 ) ≤ ,
4
10
256,000,000
3
38
1,532,271
1
1
<
<
≤ c(4)
c(3)
e (Q3 ) ≤ ,
e (Q3 ) ≤
3
100
4,000,000
2
9
702,872,917
1
5
(6)
<
<
≤ c(5)
e (Q3 ) ≤ ce (Q3 ) = ,
12
20
1,536,000,000
2

c(1)
e (Q3 ) ≤

(1)

(3)

establishing unconditional strict separations ce (Q3 ) < ce (Q3 ) (ruling out any 4-coloring
(4)
(3)
hitting every Q3 in ≥ 3 edges) and ce (Q3 ) < ce (Q3 ) across the mod-3 threshold 1/3. We
further establish exact bounds and the subcube-rigidity dichotomy for all four isomorphism
classes of doubly-edge-punctured 3-cubes Q3 \ {e1 , e2 }: deleting two adjacent edges (P3 )
strictly separates below 3/4,
2
23,356,387
73
3
≤ πe (Q3 \ P3 ) ≤
= 0.72988709375 <
< ≤ πe (Q3 ),
3
32,000,000
100
4
whereas antipodal, skew, and opposite-C4 deletions satisfy πe ≤ 195,982,013/256,000,000 <
77/100, πe ≤ 49,000,203/64,000,000 < 77/100, and πe ≤ 4,955,601/6,400,000 < 78/100.
Every certificate yields an explicit all-n finite-dimension envelope derived symbolically in
Section 3 (for example, exe (Qn , Q3 \ P3 )/e(Qn ) < 3/4 for all n ≥ 145, and 3-hitting density > 1/4 for all n ≥ 35). The exhaustive Q4 certificate evaluations and verbatim exact
Fraction SOS checks are audited by dual AST-audited zero-float pure-stdlib Python scripts,
while modular counting, the 27-case 3-coloring, Cholesky dot-product positivity, rational reductions, strict inequalities, and universal all-n envelope monotonicity are formally proved
in zero-dependency Lean 4.31.0.

1


1

Introduction

Let Qn denote the n-dimensional hypercube graph with vertex set {0, 1}n and e(Qn ) = n2n−1
edges. Edge-Turán and subcube edge-hitting problems in Qn —initiated by Erdős [3] and developed by Alon–Krech–Szabó [1], Offner [8], Baber [2], and Goldwasser et al. [7]—study the
minimum asymptotic density of an edge set D ⊆ E(Qn ) intersecting every Qd -subcube in at
least k edges.
Definition (Edge k-hitting density of Q3 -subcubes). For 1 ≤ k ≤ 12 and n ≥ 3, an edge set
D ⊆ E(Qn ) is a k-hitting edge set for Q3 if |D ∩ E(C)| ≥ k for every Q3 -subcube C ⊆ Qn ;
equivalently, its complement G = (V (Qn ), E(Qn ) \ D) avoids all subcube-embedded copies of
the family F>12−k (Q3 ) of Q3 -subgraphs having strictly more than 12 − k edges (note that for
k ≥ 3 this is weaker than avoiding arbitrary global subgraph copies in Qn , e.g. C8 ∈ F>7 (Q3 )
(k)
has global edge Turán density 0). Let ce (Qn ) := minD |D|/e(Qn ) over all (Q3 , k)-hitting edge
(k)
sets D ⊆ E(Qn ). By subcube averaging, ce (Qn ) is non-decreasing in n, so
(k)
c(k)
e (Q3 ) := lim ce (Qn )
n→∞

(k)

(k+1)

exists and satisfies k/12 ≤ ce (Q3 ) ≤ ce
(Q3 ). For any fixed subgraph H ⊆ Q3 , πe (H) :=
limn→∞ exe (Qn , H)/e(Qn ) denotes its global edge Turán density in Qn .
(1)

For k = 1, Offner’s 4-coloring [8] yields ce (Q3 ) ≤ 1/4 (equivalently πe (Q3 ) ≥ 3/4), and a
(1)
companion Q4 -lifted certificate proved ce (Q3 ) > 4/25 [4]. For k = 2 (equivalently Q3 \ e), a
(2)
companion certificate established ce (Q3 ) ≥ 1,490,841/6,400,000 > 23/100 alongside the vertexpunctured separation πe (Q3 \ v) < 7/10 < 3/4 ≤ πe (Q3 ) [6]. In the upper half 7 ≤ k ≤ 12, star
(10)
(11)
(12)
double-counting immediately settles ce (Q3 ) = ce (Q3 ) = ce (Q3 ) = 1: if |E(G)∩E(C)| ≤ 2
for every Q3 -subcube C, then every vertex v ∈ V (Qn ) has degree degG (v) ≤ 2 (any three edges
incident to v span a unique Q3 ), forcing |E(G)| ≤ 2n = n2 e(Qn ) → 0. In contrast, the lower
(6)

edge-hitting hierarchy 3 ≤ k ≤ 5 (up to the exact parity threshold ce (Q3 ) = 1/2) and the four
10-edge doubly-edge-punctured 3-cubes Q3 \ {e1 , e2 } remained completely open.

1.1

Main Results

Mirroring our companion vertex-hitting study of Q4 [5], we certify the entire lower Q3 edge khitting hierarchy (3 ≤ k ≤ 6) and classify all four doubly-edge-punctured 3-cubes Q3 \ {e1 , e2 }.
Theorem 1.1 (Lower Q3 edge k-hitting hierarchy (3 ≤ k ≤ 6) and strict separations). The
edge k-hitting densities of 3-cubes in Qn satisfy the exact rational bounds
1
3
77,060,223
1
<
<
= 0.30101649609375 ≤ c(3)
,
e (Q3 ) ≤
4
10
256,000,000
3
1
38
1,532,271
1
c(3)
<
<
= 0.38306775 ≤ c(4)
,
e (Q3 ) ≤
e (Q3 ) ≤
3
100
4,000,000
2
5
9
702,872,917
1
(6)
<
<
= 0.457599555338541 . . . ≤ c(5)
e (Q3 ) ≤ ce (Q3 ) = .
12
20
1,536,000,000
2

c(1)
e (Q3 ) ≤

(1)

(3)

In particular, both ce (Q3 ) < ce (Q3 ) (closing 61.22% of [1/4, 1/3]) and the modular jump
(3)
(4)
(5)
ce (Q3 ) < ce (Q3 ) are unconditionally strict, and ce (Q3 ) closes 49.12% of [5/12, 1/2]. Explicit
(3)
(4)
all-n finite-dimension envelopes (2) prove ce (Qn ) > 1/4 for n ≥ 35, ce (Qn ) > 1/3 for n ≥ 64,
(5)
and ce (Qn ) > 5/12 for n ≥ 38 (all sharp for the envelope (2); Table 2).
Theorem 1.2 (Bounds and rigidity dichotomy for all four doubly-edge-punctured 3-cubes). Up
to B3 -automorphism, deleting two edges from Q3 yields exactly four 10-edge graphs: adjacent
2


(a) Lower Q3 Edge k-Hitting Hierarchy (1 ≤ k ≤ 6)

Edge k-hitting density ce(k)(Q3)

0.5
Strict jumps:
(1)
(3)
ce ≤ 1/4 < 3/10 < ce
(3)
(4)
ce ≤ 1/3 < 38/100 < ce

0.4
0.3
0.2

Trivial Q3-averaging (k/12)
This work: certified LB on ce(k)(Q3) (3 ≤ k ≤ 5)
Prior companion LB (k = 1, 2)
Coloring/layer UB (1/4, 1/3, 1/2)
Exact parity value (ce(6)(Q3) = 1/2)

0.1
k

=1

k

=2

k

=3

k

=4

k

=5

k

Certified upper bound on edge density

(b) Explicit All-n Finite-Dimension Envelopes
∖ P3 ( < 3/4 for n ≥ 145)
3-hitting ( < 3/4 for n ≥ 35)
4-hitting ( < 2/3 for n ≥ 64)
5-hitting ( < 7/12 for n ≥ 38)
Q3

0.85
0.80
n

0.75 3/4
0.70

= 35

n

n

= 145

= 64

2/3

0.65
0.60
0.55

=6

7/12
n

= 38

104

102
103
Hypercube dimension n (log scale)

Figure 1: Summary of Theorems 1.1 and 1.2. (a) Lower Q3 edge k-hitting hierarchy (1 ≤ k ≤ 6),
distinguishing prior companion lower bounds (k = 1, 2 [4, 6], dashed) from this work (3 ≤ k ≤ 5,
(6)
solid), exact parity ce (Q3 ) = 1/2, trivial Q3 -averaging (k/12), and coloring/layer upper bounds
(1/4, 1/3, 1/2). (b) Explicit all-n finite-dimension envelopes for k = 3, 4, 5 and Q3 \ P3 with
labeled thresholds 3/4, 2/3, and 7/12.
(−2,anti)

(−2,skew)

edges (Q3 \ P3 ), antipodal parallel edges (Q3
), orthogonal skew edges (Q3
), and
(−2,opp)
opposite edges of a 4-cycle (Q3
). Their global edge Turán densities in Qn satisfy
2
23,356,387
73
3
≤ πe (Q3 \ P3 ) ≤
= 0.72988709375 <
<
≤ πe (Q3 ),
3
32,000,000
100
4
2
195,982,013
77
(−2,anti) 
≤ πe Q3
≤
= 0.76555473828125 <
,
3
256,000,000
100
2
49,000,203
77
(−2,skew) 
≤ πe Q3
≤
= 0.765628171875 <
,
3
64,000,000
100
1
4,955,601
78
(−2,opp) 
≤ πe Q3
≤
= 0.77431265625 <
.
2
6,400,000
100
In particular, Q3 \ P3 separates strictly below πe (Q3 ) ≥ 3/4 (and already satisfies exe (Qn , Q3 \
P3 )/e(Qn ) < 3/4 for every finite dimension n ≥ 145, sharp for the envelope (2) at n = 144),
while the other three beat Q3 -averaging 5/6 for all n ≥ 19, n ≥ 19, and n ≥ 28 respectively
(Table 2).

2

Modular Edge-Layer Constructions and Rigidity of Q3 \{e1 , e2 }

Proposition 2.1 (Modular edge layers and global lower bounds). For every n ≥ 3:
(3)

(3)

(a) Mod-3 edge layers (ce (Q3 ) ≤ 1/3): Partition E(Qn ) into three classes En,r = {uv ∈
E(Qn ) : min(|u|1 , |v|1 ) ≡ r (mod 3)} (r ∈ {0, 1, 2}). In any Q3 -subcube of base vertex
weight w, the 12 edges split into 3 edges at level w, 6 at level w + 1, and 3 at level w + 2.
(3)
(3)
Thus every En,r hits every Q3 in 3, 6, or 3 edges (≥ 3), giving ce (Q3 ) ≤ 1/3 by three-way
pigeonhole.
(6)

(2)

(b) Mod-2 edge layers (ce (Q3 ) = 1/2): Each parity edge class En,r = {uv : min(|u|1 , |v|1 ) ≡
(4)
(5)
r (mod 2)} hits every Q3 in either 3 + 3 = 6 or 6 edges, proving ce (Q3 ) ≤ ce (Q3 ) ≤
(6)
(6)
ce (Q3 ) ≤ 1/2, while Q3 -averaging yields ce (Q3 ) ≥ 6/12 = 1/2. Moreover, in any C4 -face
(2)
of base weight w, two edges lie at level w and two at level w + 1, so each En,r is globally
C4 -free of density 1/2.
3


(c) Global lower bounds for all four Q3 \ {e1 , e2 }: For Q3 \ P3 , under the simple 3edge-coloring χ(e) = (l(e) − r(e)) (mod 3) [7, 6] (where l(e) and r(e) count 1-bits strictly
left and right of the edge’s direction coordinate), every color class contains a 2-matching in
every Q3 -subcube (verified exhaustively across all 27 cases); deleting the smallest color class
leaves a (Q3 \ v)-free subgraph of density ≥ 2/3, which is globally (Q3 \ P3 )-free because
(−2,anti)
(−2,skew)
Q3 \ v ⊂ Q3 \ P3 . For the two rigid 10-edge graphs Q3
and Q3
, deleting
(3)
the smallest mod-3 edge layer En,r of part (a) leaves a subgraph of density ≥ 2/3 with
at most 12 − 3 = 9 edges in every Q3 -subcube; by Proposition 2.2(a), every global copy
of either graph spans a unique Q3 -subcube and has 10 edges, so both are avoided globally.
(−2,opp) ∼
For Q3
= P4 □K2 , the same mod-3 deletion shows its subcube-embedded edge Turán
(−2,opp)
(2)
density is ≥ 2/3, while globally C4 ⊂ Q3
and the C4 -free parity layer En,0 of part (b)
(−2,opp)

yield πe (Q3

) ≥ πe (C4 ) ≥ 1/2.

Proposition 2.2 (Subcube rigidity and global monotonicity for Q3 \ {e1 , e2 }). In Qn (n ≥ 3):
(−2,anti)

(a) Every subgraph copy of Q3

(−2,skew)

or Q3

in Qn spans a unique Q3 -subcube.

(−2,opp) ∼
(b) Neither Q3 \ P3 (which has a degree-1 pendant vertex) nor Q3
= P4 □K2 is subcuberigid for n ≥ 4: in Q4 , the eight vertices p = (1000, 1100, 0100, 0110) and q = (1001, 1101,
(−2,opp)
(3)
0101, 0111) span all four coordinates as a copy of Q3
inside Q4 \ E4,0 . Nevertheless,
(−2,opp)

for either H ∈ {Q3 \ P3 , Q3
}, any global H-free subgraph G ⊆ Qn avoids H inside
every Q3 -subcube, so our local Q4 -lifted upper bounds hold globally by subcube inclusion.
Proof. Write binary vertex labels as x2 x1 x0 ∈ {0, 1}3 . For (a), recall that in Qn every C4
(−2,anti)
spans a unique Q2 -face and two C4 ’s sharing an edge span a unique Q3 . In Q3
(missing
edges 000-001 and 110-111), the two intact faces {x0 = 0} (000-010-110-100) and {x0 = 1}
(001-011-111-101) are vertex-disjoint and joined by 010-011 and 100-101. Let {a, b} be the
two coordinates spanned by {x0 = 0}; then 010 and 100 are antipodal in {x0 = 0}, so they
differ in {a, b}. Neither 010-011 nor 100-101 can flip a or b (which would land inside {x0 = 0},
contradicting vertex distinctness). If they flipped distinct coordinates d1 ̸= d2 outside {a, b},
then 011 and 101 would differ in {a, b, d1 , d2 } (dH (011, 101) = 4), contradicting that 011 and
101 are antipodal in the intact C4 -face {x0 = 1} (dH = 2). Hence d1 = d2 = c ∈
/ {a, b},
so 011 ⊕ 101 = ea ⊕ eb forces {x0 = 1} to span {a, b} as well, placing all 8 vertices in the
(−2,skew)
unique Q3 spanned by {a, b, c}. In Q3
(missing {000-001, 010-110}), the faces {x2 = 1}
(100-110-111-101) and {x0 = 1} (001-011-111-101) share edge 101-111, fixing a unique Q3 subcube C containing six vertices including 100 and 011 at Hamming distance 3; the remaining
two vertices 000 and 010 form a length-3 path 100-000-010-011, and every geodesic of length
3 between vertices at Hamming distance 3 in Qn uses only the three coordinates where they
differ, forcing 000, 010 ∈ V (C). For (b), the three path edges on p, three path edges on q, and
four rungs pi qi give 10 edges of Q4 isomorphic to P4 □K2 whose vertex weights lie in {1, 2, 3}
(3)
(hence every edge has minimum endpoint weight in {1, 2}, avoiding E4,0 ); global validity of the
Q4 -lifted upper bounds follows from inclusion of subcube copies inside global copies.

3

Q4 -Lifted Three-Way Dichotomy and Exact Integer Certificates

Building on Razborov’s flag-algebra calculus [9] and Baber’s hypercube adaptation [2], we deploy
a self-contained Q4 -lifted three-way edge flag-algebra dichotomy (following [4, 6]) at integer
Cholesky scale S = 4,000 (D3 := 48S 2 = 768,000,000, D4 := 384S 2 = 6,144,000,000). Each
(t)

(t)

certificate stores exact integer Cholesky factors: L01 ∈ Z2×r01 , L12 ∈ Z8×r12 (t ∈ {0, 1}),
4


L02 ∈ Z10×r02 indexed by the 10 swap-symmetry classes of 4-bit edge masks on a vertex-rooted
Q2 -face modulo swapping its two incident directions (4 swap-fixed masks plus (16 − 4)/2 = 6
(τ )
swapped pairs), and L23 ∈ Znτ ×rτ supported on a sparse active set A of 10–12 tight Q3 -orbits
(τ ∈ {0, 1, 3, 5, 7, 15}, the 6 canonical B2 -orbits of Q2 edge subsets). From these factors we form
exact integer PSD Gram matrices Q = LL⊤ and StabB2 (τ )-invariant blocks
X
16
(τ )
(τ )
Q23,sym :=
P ⊤ Q Pg ,
|StabB2 (τ )| g∈Stab (τ ) g 23
B2

where |B2 | = 8 so |StabB2 (τ )| | 8 | 16; choosing numerator 16 = 2|B2 | ensures exact integer
entries while cancelling the factor of 2 between ordered and unordered adjacent Q3 -pairs in
Proposition 3.1.
For each admissible Q3 -orbit o, define its Q3 -level integer score
q3 (o) := 4S 2 |E(o)| +

(t )

Q12g [f1g , f2g ] + Q01 [ag , bg ] .

X


g∈B3

For every admissible Q4 -subcube H, letting kA (H) ∈ {0, . . . , 8} count its Q3 -facets in A, define
its Q4 -level local score
F4 (H) :=

q3 (orb(F )) +

X
F facet of H

+8

X

(τ )

Q23,sym [F1 , F2 ] 1F1 ,F2 ∈A

(F1 ,F2 ) adj.

Q02 [R̄1 , R̄2 ],

X
(R1 ,R2 ) disj. Q2 at v∈H

where the adjacent-facet sum ranges over all 24 unordered pairs of adjacent Q3 -facets of H and
the (0, 2) sum ranges over all 48 vertex-rooted unordered pairs of coordinate-disjoint Q2 -faces
in H (16 vertices ×3 complementary pairs of directions). Because Q23,sym vanishes whenever
F1 ∈
/ A or F2 ∈
/ A and every entry of Q02 satisfies Q02 [i, j] ≤ dmax
:= maxr Q02 [r, r] (by
02
Cauchy–Schwarz for PSD Q02 ), maximizing F4 (H) over all admissible Q4 -subcubes partitions
exhaustively into three finite cases (as any two non-opposite facets of Q4 are adjacent):
• Case 2a (kA (H) ≤ 1): Zero (2,
3) contribution, bounded directly by max maxo∈A q3 (o) +

7 maxo∈A
q
(o),
8
max
q
(o)
+
384 dmax
3
3
/
o∈A
/
02 .
• Case 2b (kA (H) = 2 on opposite Q3 -facets): Zero (2, 3) contribution; every opposite
pair of A-facets and all compatible non-A side facets are exhaustively enumerated (up to
45,993 valid profiles).
• Case 1 (≥ 1 pair of adjacent A-facets): Every canonical StabB2 (τ )-orbit of unordered
adjacent A-pairs glued along a shared Q2 -face τ (P = 201–343 canonical pairs) is extended
across all 212 bit assignments to the remaining 12 edges of Q4 (up to 1,209,414 admissible
Q4 subgraphs), evaluating F4 (H) exactly in integer arithmetic.
Proposition 3.1
(Symbolic global-to-local SOS identity and universal all-n envelope). Let n ≥

4, Nd (n) := nd 2n−d , and let G ⊆ Qn be any admissible subgraph. Define the four nonnegative
global SOS forms
X
1
G01 := n
u01 (v)⊤ Q01 u01 (v) ≥ 0,
2 n(n − 1)S 2 v∈V (Q )
n

X X
1
(t )
u12 (v, i)⊤ Q12v,i u12 (v, i) ≥ 0,
G12 := n
2
2 n(n − 1)(n − 2)S v∈V (Q ) i∈[n]
n

G02 :=

1
2n n2

X

 n−2
2

S2

u02 (v)⊤ Q02 u02 (v) ≥ 0,

v∈V (Qn )

X
1
(τR )
G23 :=
u23 (R)⊤ Q23,sym
u23 (R) ≥ 0,
2
N2 (n)(n − 2)(n − 3) · 16S R∈Q (Q )
2

5

n


where u01 (v) ∈ Z2 counts the n incident edges of v by membership in G, u12 (v, i) ∈ Z8 counts
the n − 1 Q2 -extensions j ̸= i of oriented edge (v, v ⊕ ei ) by their 3-bit remaining edge mask,
u02 (v) ∈ Z10 counts the n2 Q2 -faces rooted at v by swap class, and u23 (R) ∈ ZnτR counts
the n − 2 Q3 -extensions of R that belong to A (mapped canonically to τR ). Then the exact
global-to-local SOS identity
X
|E(G)|
1
(1)
(2)
F4 (H)+E01 +E12 +E02 +E02 +E23 (1)
+G01 +G12 +G02 +G23 =
e(Qn )
N4 (n) D4 H∈Q (Q )
4

n

(2)

holds identically for all n ≥ 4, where E01 , E12 , E02 , E23 are the diagonal (i = j, j = k,
(1)
A = B, F1 = F2 ) sums and E02 is the overlap-1 (|A ∩ B| = 1) sum in the expansions of
G01 , G12 , G02 , G23 . In particular, defining the four exact matrix diagonal maxima
(t)

dmax
01 := max Q01 [i, i],

dmax
12 := max Q12 [f, f ],

(τ )
dmax
23 := max Q23,sym [i, i],
τ,i

dmax
Q02 [r, r],
02 := max
r

i

t,f

and setting Mtot := maxH F4 (H) yields the universal all-n envelope (n ≥ 4):
|E(G)|
C1
C2
C3
C4
≤ L+
+
+
+
,
e(Qn )
n − 1 n − 2 n − 3 (n − 2)(n − 3)

(2)

2
max
2
max
2
max
2
where L = Mtot /D4 , C1 = dmax
01 /S , C2 = d12 /S , C3 = d23 /(16S ) + 4d02 /S , and
max
2
C4 = 2d02 /S (Tables 1–2).

Proof. Each edge of Qn belongs to the same number of Q3 - and Q4 -subcubes, so |E(G)|
e(Qn ) =
P
P
1
2
2
2
H∈Q4
F ⊂H 4S |E(F )| (since 8 · 4S · 12 = 384S = D4 ). Expanding the four
N4 (n)D4
global quadratic forms: (i) In G01 , each ordered pair (v, i, j) (i ̸= j) lies in n − 2 subcubes
P
1
Q3 , and N3 (n) · 48 = 2n n(n − 1)(n − 2), matching the Q01 term of N3 (n)D
F ∈Q3 q3 (F ) =
3
P
P
2n n dmax
dmax
1
n
01
01
H∈Q4
F ⊂H q3 (F ); the 2 n diagonal terms (i = j) give E01 ≤ 2n n(n−1)S 2 = (n−1)S 2 .
N4 (n)D4

(ii) In G12 , each ordered triple (v, i, j, k) (j ̸= k distinct from i) determines a unique Q3
with N3 (n) · 48 = 2n n(n − 1)(n − 2), matching Q12 ; the 2n n(n − 1) diagonal terms (j = k)
2

dmax

[n]
12
(A ∩ B = ∅) at
give E12 ≤ (n−2)S
2 . (iii) In G02 , each ordered disjoint pair (A, B) ∈
2
v spans a unique Q4 , so each of the 48 unordered disjoint pairs per Q4 appears twice and
P
8
8
receives coefficient 2n n 2n−2 S 2 = N4 (n)·384S
Q02 in F4 (H). The
2 = N (n)D , matching 8
4
4
( 2 )( 2 )
2n n(n − 1)(n − 2) overlap-1 pairs (|A ∩ B| = 1) satisfy Q02 [i, j] ≤ dmax
by Cauchy–Schwarz,
02
4dmax
n(n−1)(n−2)dmax
(1)
n
n
02
02
yielding E02 ≤
= (n−3)S 2 , while the 2 2 diagonal pairs (A = B) yield
S2
(n2 )(n−2
2 )
max
max
d02
2d02
(2)
E02 ≤ n−2
= (n−2)(n−3)S
2 . (iv) In G23 , StabB2 (τR )-invariance makes each summand inde( 2 )S 2
pendent of the canonical map of R. Every unordered adjacent pair of Q3 -facets sharing R inside
(τR )
a Q4 appears twice in u23 (R)⊤ Q23,sym
u23 (R); because N2 (n)(n − 2)(n − 3) = 48N4 (n), its coeffi2
1
1
cient is 48N4 (n)·16S 2 = N4 (n)·384S 2 = N4 (n)D
, matching Q23,sym in F4 (H), while the N2 (n)(n − 2)
4
dmax

23
diagonal terms (F1 = F2 ) yield E23 ≤ 16(n−3)S
2 . Dropping G01 + G12 + G02 + G23 ≥ 0 and
replacing F4 (H) by Mtot proves (2).

4

Dual Zero-Float Verification and Lean 4.31.0 Scope Audit

All seven compact certificates (21,494 bytes total) are audited completely outside the floatingpoint SDP solver in three independent layers:
6


Table 1: Exact Q4 -lifted integer Cholesky certificates for Theorems 1.1–1.2 (S = 4,000, D4 =
6,144,000,000, 21,494 bytes total).
Problem
(3)

ce (Q3 )
(4)
ce (Q3 )
(5)
ce (Q3 )
Q3 \ P3
(−2,anti)
Q3
(−2,skew)
Q3
(−2,opp)
Q3

Orbits |A|
138
129
111
141
141
141
141

Certified πe UB

Certified ce LB

Size Case-1 Valid Q4

10
178,939,777/256,000,000
77,060,223/256,000,000 3,749 B
10
2,467,729/4,000,000
1,532,271/4,000,000 2,788 B
12 833,127,083/1,536,000,000 702,872,917/1,536,000,000 2,535 B
10
23,356,387/32,000,000
8,643,613/32,000,000 4,071 B
10
195,982,013/256,000,000
60,017,987/256,000,000 3,910 B
10
49,000,203/64,000,000
14,999,797/64,000,000 1,714 B
10
4,955,601/6,400,000
1,444,399/6,400,000 2,727 B

832,136
623,024
520,344
729,913
1,209,414
726,091
758,179

Table 2: Exact all-n finite-dimension envelope constants (C1 , C2 , C3 , C4 ) in (2) and sharp
crossover dimensions n0 (beating Offner’s 3/4, mod-3 2/3, or Q3 -averaging 7/12, 5/6).
Problem
(3)
ce (Q3 )
(4)
ce (Q3 )
(5)
ce (Q3 )

Q3 \ P3
(−2,anti)
Q3
(−2,skew)
Q3
(−2,opp)
Q3

Exact C1

Exact C2

Exact C3

Exact C4

Target Sharp n0

567,009/16,000,000 19,113,107/16,000,000 1,262,633/3,200,000 153,567/4,000,000 < 3/4 n ≥ 35
0
1,074,313/400,000 5,508,409/16,000,000
0 < 2/3 n ≥ 64
0
4,125,693/3,200,000 1,419,333/8,000,000
0 < 7/12 n ≥ 38
1/640,000 18,237,333/8,000,000 2,294,103/4,000,000 313,209/8,000,000 < 3/4 n ≥ 145
0 11,102,623/16,000,000 1,691,709/4,000,000
12,973/250,000 < 5/6 n ≥ 19
0 10,022,777/16,000,000 7,246,781/16,000,000
0 < 5/6 n ≥ 19
1,147,041/4,000,000
3,130,313/8,000,000 6,587,087/8,000,000 380,691/8,000,000 < 5/6 n ≥ 28

Layer 1. Primary AST-audited zero-float Python verifier.
The script verify/verify_zero_float.py audits its own AST (forbidding float,
complex, non-path /, and non-stdlib imports) and recursively verifies that every numeric value in all seven JSON certificates is an exact integer. From scratch, it enumerates all 4,096 Q3 edge-subsets and B3 -orbits, reconstructs exact PSD Gram matrices
Q = LL⊤ and StabB2 (τ )-symmetrized (2, 3) blocks, executes the exhaustive three-way
Q4 dichotomy (Case 2a, Case 2b, and all Case-1 extensions across all 7 certificates),
checks every finite-n residual constant and sharp crossover of Table 2, and verifies
modular edge-layer counts and the 27-case simple 3-coloring (6/6 checks PASS).
Layer 2. Independent cross-verifier and verbatim SOS identity audit.
The script verify/verify_cross_and_invariance.py independently verifies Burnside’s Lemma orbit counts (Q2 : 6, Q3 : 144), checks exact StabB2 (τ )-invariance, (0, 2)
swap invariance, and Cauchy–Schwarz diagonal domination, evaluates both sides of
the global-to-local SOS identity (1) in exact Fraction arithmetic across all seven
certificates on Q4 , Q5 , and asymmetric Q5 mod-2 edge-layer witnesses (obtaining
LHS − RHS = 0 identically and confirming every per-term residual bound), and audits all strict hierarchy inequalities (5/5 checks PASS in 0.36 s).
Layer 3. Zero-dependency Lean 4.31.0 formalization.
The module lean/Q3EdgeKHit/HierarchyAndEnvelopes.lean compiles under
Lean 4.31.0 with zero external dependencies, zero sorry/admit/native_decide, and
standard axioms only. It formally proves modular edge-layer counts on N (mod3_hits_
every_q3_at_least_three and mod2_hits_every_q3_exact_six), three-way pigeonhole,
the 27-case 3-coloring theorem (simple3Color_all27_two_matching), integer Cholesky
PSD positivity (dotInt_self_nonneg), all rational reductions and strict inequalities,
and universal all-n 4-term envelope monotonicity (env4_strict_below_of_step) establishing all seven sharp crossovers of Table 2.
For transparency of scope: exhaustive Case-1/Case-2b Q4 dichotomy scans execute in
7


Layer 1, while Burnside orbit counts, StabB2 -invariance, and verbatim exact Fraction globalto-local SOS identity audits execute in Layer 2, and modular counting, 27-case 3-coloring,
Cholesky positivity, rational reductions, and universal all-n crossover monotonicity are formally
proved in Layer 3 (Lean 4).

5

Open Problems
(3)

(4)

(5)

Open Problem 5.1 (Exact values of ce (Q3 ), ce (Q3 ), and ce (Q3 )). Theorem 1.1 proves
(3)
(4)
(5)
(3)
ce (Q3 ) ∈ [0.3010, 1/3], ce (Q3 ) ∈ [0.3830, 1/2], and ce (Q3 ) ∈ [0.4575, 1/2]. Does ce (Q3 ) =
(5)
(5)
1/3 hold identically (analogous to γ4 = 1/3 [5]), and does ce (Q3 ) = 1/2 hold identically?
Open Problem 5.2 (Minimum-degree-2 doubly-edge-punctured 3-cubes vs. 3/4). Theorem 1.2
separates Q3 \ P3 strictly below 3/4 (πe ≤ 0.7299 < 3/4), whereas all three minimum-degree-2
(−2,anti)
(−2,skew)
(−2,opp)
deletions (Q3
, Q3
, Q3
) yield upper bounds in (0.765, 0.775) at 10-orbit Q4
lift. Do any of these three minimum-degree-2 10-edge graphs also satisfy πe < 3/4 under larger
active sets or Q5 -lifted flag algebras?
Reproducibility. All source code, all seven exact integer certificates, both AST-audited zerofloat verifiers, and the zero-dependency Lean 4.31.0 project are publicly archived under the MIT
license at:
https://github.com/lluiseriksson/hypercube-edge-khitting-q3-hierarchy.

References
[1] Noga Alon, Anja Krech, and Tibor Szabó. Turán’s theorem in the hypercube. SIAM Journal
on Discrete Mathematics, 21(1):66–72, 2007.
[2] Rahil Baber. Turán densities of hypercubes. arXiv preprint arXiv:1201.3587, 2012.
[3] Paul Erdős. On some problems in graph theory, combinatorial analysis and combinatorial number theory. In Graph Theory and Combinatorics (Cambridge, 1983), pages 1–17.
Academic Press, 1984.
[4] Lluis Eriksson. Breaking Offner’s edge-Turán barrier for the 3-cube via exact rational flag
algebras. AIRR Preprint ARR-2026-3GKGF2C5WP9DVBHM, 2026.
(5)

[5] Lluis Eriksson. Exact 5-hitting density γ4 = 1/3 with quantitative stability and the lower
k-hitting hierarchy of the 4-cube. AIRR Preprint ARR-2026-6VSCMMVKZY9EQARZ,
2026.
[6] Lluis Eriksson. Strict edge-Turán separation for punctured 3-cubes via exact rational flag
algebras. AIRR Preprint ARR-2026-6XF48RRN6Q82PB87, 2026.
[7] John Goldwasser, Bernard Lidický, Ryan R. Martin, David Offner, John Talbot, and Michael
Young. Polychromatic colorings on the hypercube. Journal of Combinatorics, 9(4):631–657,
2018.
[8] David Offner. Polychromatic colorings of subcubes of the hypercube. SIAM Journal on
Discrete Mathematics, 22(2):450–454, 2008.
[9] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.

8
