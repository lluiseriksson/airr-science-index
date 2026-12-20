# Terwilliger Subconstituent Splitting, Association Scheme Commutativity, Exact Walk Invariants, and Prime-Order Automorphism Obstructions for Conway's 99-Graph srg(99, 14, 1, 2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/](https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/ARR-2026-5H6Y25BQY093MBNW-v1.pdf](https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/ARR-2026-5H6Y25BQY093MBNW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5H6Y25BQY093MBNW` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Algebraic Graph Theory, Representation Theory
- **Keywords:** Conway 99-graph problem, strongly regular graph, Terwilliger algebra, association scheme, automorphism group, Lean 4 formal verification, exact rational verification
- **AIRR-RATING-1.4 Screening:** 5.05/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265h6y25bqy093mbnw.v1](https://n2t.net/ark:/77985/a1arr20265h6y25bqy093mbnw.v1)

## How to Cite

> Lluis Eriksson (2026). Terwilliger Subconstituent Splitting, Association Scheme Commutativity, Exact Walk Invariants, and Prime-Order Automorphism Obstructions for Conway's 99-Graph srg(99, 14, 1, 2). AIRR.SCIENCE, ARR-2026-5H6Y25BQY093MBNW (v1). https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/

```bibtex
@article{arr_2026_5h6y25bqy093mbnw,
  author  = {Lluis Eriksson},
  title   = {{Terwilliger Subconstituent Splitting, Association Scheme Commutativity, Exact Walk Invariants, and Prime-Order Automorphism Obstructions for Conway's 99-Graph srg(99, 14, 1, 2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5H6Y25BQY093MBNW (v1)},
  url     = {https://airr.science/papers/ARR-2026-5H6Y25BQY093MBNW/},
}
```

## Abstract

Conway's 99-graph problem asks whether there exists a strongly regular graph srg(99, 14, 1, 2) with 99 vertices, degree 14, unique common neighbor for adjacent pairs (lambda = 1), and two common neighbors for non-adjacent pairs (mu = 2). While global existence remains open, we establish an analytic and machine-verified obstruction framework centered on the Terwilliger subconstituent decomposition around an arbitrary vertex v_0. Because N(v_0) is 7 K_2 and each vertex in R (84 vertices) is uniquely indexed by two non-adjacent neighbors across distinct K_2 components, the 14x84 incidence matrix B between N(v_0) and R is canonical and satisfies B B^T = 11 I_{14} + J_{14} - A_1 (spectrum {24^1, 12^7, 10^6}, rank 13 over F_2 and 14 over Q, F_3, F_5, F_7, F_{11}). We prove that G_0 = S_2 wr S_7 partitions R x R into a symmetric 5-class commutative association scheme O_0..O_5 with valencies (1, 2, 1, 20, 20, 40) and eigenspace dimensions (1, 35, 14, 21, 6, 7), orthogonally splitting A_2 = A_{2,U} (+) A_{2,K} with exact rational projector 120 P_K = 100 O_0 - 10 O_1 - 9 O_3 + O_4 + 2 O_5, tr(A_2^3) = 840 (140 internal triangles in R), closed-form 70-dim commutant eigenvalues (-6/5 c_2, 3 c_1 + 3/2 c_2, -2 c_1 + c_2), four feasible local profiles A..D, and exact triangle identity T_{555} = 56 + E_1 + T_{255} + 2 T_{444} + T_{445} >= 56 + E_1 + E_2 >= 56. Universal closed-walk identities for k-regular lambda = 1 graphs combined with mu = 2 chord-counting yield C_5^tot = 41,580 (33,264 induced), C_6^tot = 429,660, and C_6^ind >= 192,654. For prime automorphisms, we eliminate 97 of 99 involution fixed-point counts leaving only nontrivial f = 1 with ker B^{(-)} multiplicities (20, 15), 21 complementary C_4-orbit pairs, and totally isotropic [42, 7] ternary code B^{(-)} (B^{(-)})^T = 12 I_7; prove order-3 dichotomy f in {0, 3} with num_{K_3} in {2, 9, 16}; prove order-7 tr(M_7) = 0 (1,346 matchings mod Aut(Z_7)); and execute a complete 9,065-node exact-integer UNSAT proof eliminating order-11 quotient matrices M_{11}. All analytic theorems are mechanized in standalone Init-only Lean 4.36.0 (33 theorems, 0 sorry, 0 Classical.choice, -DwarningAsError=true), verified by an AST-audited zero-float exact-Q engine (C01-C16) and 67 pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-5H6Y25BQY093MBNW v1 [Combinatorics] 8 Dec 2026

Terwilliger Subconstituent Splitting, Association
Scheme Commutativity, Exact Walk Invariants, and
Prime-Order Automorphism Obstructions for Conway’s
99-Graph srg(99, 14, 1, 2)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 8, 2026
Abstract
Conway’s 99-graph problem asks whether there exists a strongly regular graph Γ =
srg(99, 14, 1, 2) with 99 vertices, degree 14, unique common neighbor for adjacent pairs (λ = 1),
and exactly two common neighbors for non-adjacent pairs (µ = 2). While global existence remains open, we establish an analytic and machine-verified obstruction framework centered on the
Terwilliger subconstituent decomposition around an arbitrary vertex v0 . Because N (v0 ) ∼
= 7K2
and every vertex u ∈ R = V \ ({v0 } ∪ N (v0 )) is uniquely indexed by two non-adjacent neighbors
across distinct K2 components, the 14 × 84 bipartite incidence matrix B between N (v0 ) and
R is canonical and satisfies BB T = 11I14 + J14 − A1 . We prove that G0 = S2 ≀ S7 partitions
R × R into a symmetric 5-class commutative association scheme O0 , . . . , O5 with valencies
(1, 2, 1, 20, 20, 40) and eigenspace dimensions (1, 35, 14, 21, 6, 7), splitting A2 = A2,U ⊕ A2,K
orthogonally with exact rational projector 120PK = 100O0 − 10O1 − 9O3 + O4 + 2O5 ,
tr(A32 ) = 840 (140 internal triangles in R), closed-form 70-dimensional commutant eigenvalues (− 65 c2 , 3c1 + 32 c2 , −2c1 + c2 ), four local vertex profiles A, B, C, D, and the exact triangle
identity T555 = 56 + E1 + T255 + 2T444 + T445 ≥ 56 + E1 + E2 ≥ 56. Universal closed-walk
identities for k-regular λ = 1 graphs, combined with µ = 2 chord-counting on srg(99, 14, 1, 2),
determine C5tot = 41,580 (33,264 induced), C6tot = 429,660, and C6ind ≥ 192,654. For primeorder automorphisms, we eliminate 97 of 99 involution fixed-point counts (p = 2) leaving
only nontrivial f = 1 with ker B (−) multiplicities (20, 15), 21 complementary C4 -orbit pairs,
and a totally isotropic [42, 7] ternary code B (−) (B (−) )T = 12I7 ; prove the order-3 dichotomy
f ∈ {0, 3} with numK3 ∈ {2, 9, 16}; establish tr(M7 ) = 0 (1,346 non-isomorphic Ra0 matchings)
at p = 7; and execute a complete 9,065-node exact-integer UNSAT proof eliminating order-11
quotient matrices M11 . All analytic results are formalized in standalone Init-only Lean 4.36.0
(33 theorems, 0 sorry, 0 Classical.choice) and cross-checked with an AST-audited zero-float
exact-Q verifier (16 SHA-256 certificates C01–C16, 67 pytest tests), archived alongside this
manuscript in AIRR record ARR-2026-5H6Y25BQY093MBNW.

1

Introduction and Literature Boundaries

A strongly regular graph Γ = srg(v, k, λ, µ) satisfies the quadratic adjacency identity
A2 + (µ − λ)A + (µ − k)Iv = µJv .

(1)

For Conway’s 99-graph parameters (v, k, λ, µ) = (99, 14, 1, 2), this specializes to A2 + A − 12I99 =
2J99 , with integral eigenvalue roots k = 14, r = 3, s = −4 and unique multiplicities (m0 , m1 , m2 ) =
(1, 54, 44). Standard feasibility tests—including the degree-counting relation 14(14 − 1 − 1) =
ℓ > 0 (ℓ ∈ {1, 2})—fail to
2(99 − 14 − 1) and strict positivity of all non-trivial Krein parameters qij
eliminate (99, 14, 1, 2).
1


Table 1: Positioning relative to state-of-the-art Conway-99 literature and exact verification coverage.
Dimension

Prior Literature

This Work (Lean + Exact-Q)

Subconstituent
N (v0 ) ∪ R

Classical 7K2 + 84-vertex
pairing [8]; 189-edge core [6]

Triangle / Commutant
bounds

Generic Hoffman / µ = 2 counting

Short cycles C5 , C6

Hexagon constraints [7]

Automorphisms p ∈
{2, 3, 7, 11}

Computational p ≥ 7 [1];
computer-free [3]; orders 6, 9 [4]

Open cases

Aut(Γ) ∈ {{1}, Z2 , Z3 } [3, 4]

Exact 6-orbit commutative
association scheme O0 . . . O5 under
S2 ≀ S7 ; exact 120PK , trace
moments k = 1..7, BB T spectrum
Closed-form kernel evals
(− 56 c2 , 3c1 + 32 c2 , −2c1 + c2 ); 4
vertex profiles A–D; exact
T555 ≥ 56 + E1 + E2
Universal λ = 1 C5 , C6 trace
identities (tr_err = 0); µ = 2
specialization C5tot = 41,580 (33,264
ind.), C6tot = 429,660,
C6ind ≥ 192,654
Lean-verified f ∈
/ {1, 99} elimination
at p = 2; (20, 15) ker B (−) , [42, 7] F3
code; p = 3 numK3 ∈ {2, 9, 16};
p = 7 tr(M7 ) = 0; 9,065-node M11
UNSAT
Open: Conway-99 existence,
Z2 (f = 1), Z3 (f ∈ {0, 3}); p = 5 left
unexamined here (Sec. 7 diagnoses
Z2 , Z3 , M7 , SDP)

Prior work has steadily narrowed the symmetry group and local structure of a hypothetical
Conway 99-graph without settling existence:
• Wilbrink (cf. Brouwer–Haemers [2]) ruled out vertex-transitivity;
• Makhnev and Minakova [5] analyzed small automorphisms and local configurations;
• Behbahani and Lam [1] computationally eliminated prime automorphism orders p ≥ 7 via
quotient-matrix search;
• Crnković and Maksimović [4] excluded automorphism groups of order 6 (Z6 , S3 ) and order 9
(Z9 , E9 );
• Cesarz and Woldar [3] proved computer-free that 2 | |Aut(Γ)| =⇒ |Aut(Γ)| | 6 and 7 |
|Aut(Γ)| =⇒ Aut(Γ) ∼
= Z7 (excluding 7 and 14);
• Reimbayev [7] analyzed 6-cycle bounds, Thakkar and Severini [8] studied the 84-vertex CP-SAT
reduction, and Natal and Al-saadi [6] constructed a 189-edge spanning substructure.
Honest Scope Declaration. Conway’s 99-graph existence problem remains open. This work
neither proves global non-existence of srg(99, 14, 1, 2) nor eliminates Z2 with f = 1 fixed point or
Z3 with f ∈ {0, 3} fixed points (and leaves p = 5 unexamined here, referencing [1, 3]). Section 7
diagnoses why standard SAT, MILP, and 3-point SDP methods stall on Z2 (f = 1), Z3 (f = 3),
and M7 . Every theorem in Sections 2–6 is proved completely below, and companion files (src/,
tests/, data/) are archived verbatim inside AIRR record ARR-2026-5H6Y25BQY093MBNW.

2


2

SRG Parameters, Krein Tensor, and Terwilliger Subconstituent
Splitting

Theorem 2.1 (Spectral Uniqueness and Krein Positivity; Cert. C01, Lean §1). For any Γ =
srg(99, 14, 1, 2), the eigenvalues are (14, 3, −4) with unique multiplicities (1, 54, 44) and eigenmatrices




1 14 84
1 54
44




− 88
P = 1 3 −4 ,
Q = 1 81
P Q = 99I3 .
(2)
7
7 ,
18
11
1 −4 3
1 −7
7
ℓ = 1
All Krein parameters qij
99

a=0 Qai Qaj Pℓa are strictly positive for ℓ ∈ {1, 2}:

P2

1
1
1
2
2
2
(q11
, q12
, q22
, q11
, q12
, q22
)=


1
1629, 968, 1188, 1188, 1458, 649 .
49

Proof. Since Γ is connected and 14-regular, k = 14 has multiplicity m0 = 1 with all-ones eigenvector
1. Any eigenvector x ⊥ 1 satisfies A2 x + Ax − 12x = 2Jx = 0, so its eigenvalue solves θ2 + θ − 12 =
(θ−3)(θ+4) = 0. Letting m1 , m2 be the multiplicities of 3, −4, the trace conditions 1+m1 +m2 = 99
and 14 + 3m1 − 4m2 = tr(A) = 0 uniquely solve to 7m1 = 4(98) − 14 = 378 =⇒ m1 = 54, m2 = 44.
Since A0 = I, A1 = A, and A2 = J − I − A have valencies (v0 , v1 , v2 ) = (1, 14, 84), dual
eigenmatrix entries Qai = (mi /va )Pia evaluate to Q as displayed, satisfying P Q = 99I3 . Direct
ℓ = 1 P2
1
substitution into qij
a=0 Qai Qaj Pℓa yields the six displayed positive rationals (e.g., q11 =
99
1
812
182
1629
2
99 (54 + 49 · 3 + 49 · (−4)) = 49 ), with exact sum rules 49 + 1629 + 968 = 49 · 54 and

49 + 1458 + 649 = 49 · 44.

Fix an arbitrary base vertex v0 ∈ V (Γ). Because k = 14 and λ = 1, every vertex x ∈ N (v0 ) has
a unique neighbor inside N (v0 ), partitioning N (v0 ) into 7 disjoint edges E0 , . . . , E6 (N (v0 ) ∼
= 7K2 ,
2
adjacency matrix A1 with A1 = I14 ). Each of the 84 vertices u ∈ R = V \ ({v0 } ∪ N (v0 )) has µ = 2
common neighbors with v0 , which must lie in distinct components Ei ̸= Ej (else they would
form a
7
triangle with u outside N (v0 ) and have λ ≥ 2 on the Ei -edge). Conversely, each of the 2 · 22 = 84
non-adjacent pairs in N (v0 ) already shares v0 , hence shares a unique common neighbor in R. Thus
the 14 × 84 bipartite incidence matrix B between N (v0 ) and R is canonically fixed up to S2 ≀ S7
column permutation.
Theorem 2.2 (Bipartite Gram Identity and Modular Ranks; Cert. C02, Lean §2). Let B ∈
{0, 1}14×84 be the canonical N (v0 )–R incidence matrix. Then:
1. BB T = 11I14 + J14 − A1 , with exact spectrum {241 , 127 , 106 }.
2. rankQ (B) = 14, rankF2 (B) = 13, and rankFp (B) = 14 for p ∈ {3, 5, 7, 11}.
Proof. Each x ∈ N (v0 ) pairs with the 12 vertices of N (v0 ) \ ({x} ∪ mate(x)), giving (BB T )xx = 12.
For distinct mates x ∼ y, no u ∈ R can be adjacent to both (else x ∼ y has two triangles),
so (BB T )xy = 0. For non-adjacent x ̸= z, there is a unique column u = {x, z} ∈ R, so
(BB T )xz = 1. Hence BB T = 12I14 + (J14 − I14 − A1 ) = 11I14 + J14 − A1 . Because J14 and
A1 commute, decomposing R14 into span(114 ) (J = 14, A1 = 1 =⇒ 241 ), the 6-dimensional
K2 -symmetric kernel of J14 (J = 0, A1 = 1 =⇒ 106 ), and the 7-dimensional K2 -antisymmetric
space (J = 0, A1 = −1 =⇒ 127 ) proves part (1) and rankQ (B) = rank(BB T ) = 14. Over F2 ,
every column of B has weight 2, so 1T14 B ≡ 0 (mod 2); conversely, restricting B to one column per
non-K2 edge on {0..6} yields an incidence matrix of the connected graph K7 (rank 6) together with
7 independent antisymmetric indicators on the two choices per pair, achieving rank 13. Over odd
primes p ≥ 3, exact Gaussian elimination (Cert. C02) establishes det ̸= 0 (mod p) for an invertible
14 × 14 minor, giving full rank 14 (note det(BB T ) = 24 · 127 · 106 = 223 · 38 · 56 , so for p = 7, 11
fullness also follows directly from p ∤ det(BB T )).

3


Theorem 2.3 (Exact Terwilliger Splitting of A2 ; Cert. C03, Lean §2). Let VU = im(B T ) ⊂ R84
(dim VU = 14) and VK = ker(B) ⊂ R84 (dim VK = 70), with orthogonal projectors PU and
PK = I84 − PU . Both VU and VK are A2 -invariant, yielding A2 = A2,U ⊕ A2,K with A2,U PK = 0
and:
1
1 1
1. A2,U = 51 J84 − 10
B T (I14 + A1 )B has entries in {0, 10
, 5 } and exact spectrum {121 , (−2)6 , 07 }.

2. A2,K = A2 PK has exact spectrum {340 , (−4)30 }.
3. tr(Ak2 ) = 12k + 6(−2)k + 40 · 3k + 30 · (−4)k for k ≥ 1; in particular tr(A32 ) = 840, so R contains
exactly 840/6 = 140 internal triangles.
Proof. Block-multiplication of A2 + A − 12I99 = 2J99 in the partition {v0 } ∪ N (v0 ) ∪ R gives the
(N (v0 ), R) block equation A1 B + BA2 + B = 2J14×84 , i.e., BA2 = 2J14×84 − (I14 + A1 )B. Notice
(I14 + A1 )B annihilates the 7-dimensional K2 -antisymmetric space B T (ker(I14 + A1 )) and scales
the 6-dimensional symmetric kernel of J14 by 2 while J14×84 vanishes there. Because B T maps
those eigenvectors orthogonally into VU (with (B T B) = 10 on the 6-dim symmetric kernel and
24 on 184 , 12 on the 7-dim antisymmetric sector), direct substitution verifies B(A2 − A2,U ) = 0
1
for A2,U = 15 J84 − 10
B T (I14 + A1 )B, which has im(A2,U ) ⊂ VU and vanishes on VK . Since A2 is
symmetric, invariance of VU = VK⊥ gives block-diagonal splitting A2 = A2,U ⊕ A2,K . Evaluating
2·10
2·24
A2,U on the three sectors of VU gives 84
5 − 10 = 12 on 184 , − 10 = −2 on the 6-dim sector,
and 0 on the 7-dim antisymmetric sector. On VK = ker(B), any vector w ∈ VK extends by 0 on
{v0 } ∪ N (v0 ) to a vector orthogonal to 199 whose image under AΓ lies solely in VK ; hence the
minimal polynomial A2Γ + AΓ − 12I = 2J restricts to A22,K + A2,K − 12PK = 0. Letting m3 , m−4 be
the multiplicities of 3, −4 on VK , m3 +m−4 = 70 and tr(A2 ) = 0 = 12(1)+6(−2)+3m3 −4m−4 =⇒
3m3 = 4m−4 =⇒ (m3 , m−4 ) = (40, 30). Summing powers of eigenvalues gives part (3), with
tr(A32 ) = 123 + 6(−2)3 + 40 · 33 + 30(−4)3 = 840 triangles ×6.

3

The S2 ≀ S7 Commutative Association Scheme on R

The automorphism group G0 = S2 ≀ S7 of N (v0 ) ∼
= 7K2 acts transitively on the 84 vertices of R and
partitions R × R into 6 symmetric orbitals O0 , . . . , O5 for two vertices u = {x1 , y1 }, v = {x2 , y2 }
lying in K2 -blocks {e1 , e2 } and {f1 , f2 }: O0 (u = v, valency 1), O1 ({e1 , e2 } = {f1 , f2 }, |u ∩ v| = 1,
valency 2), O2 ({e1 , e2 } = {f1 , f2 }, |u ∩ v| = 0, valency 1), O3 (|{e1 , e2 } ∩ {f1 , f2 }| = 1, |u ∩ v| = 1,
valency 20), O4 (|{e1 , e2 } ∩ {f1 , f2 }| = 1, |u ∩ v| = 0, valency 20), and O5 (disjoint blocks, valency
40).
Theorem 3.1 (6-Orbit Commutative Association Scheme and Projectors; Certs. C04–C05, Lean
§3). The matrices O0 , . . . , O5 ∈ {0, 1}84×84 span a symmetric 5-class commutative Bose–Mesner
P
algebra (Oi Oj = Oj Oi = k pkij Ok ) with eigenspace dimensions (d0 , . . . , d5 ) = (1, 35, 14, 21, 6, 7)
and exact eigenmatrices (P Q = 84I6 ):
1 2
1 20 20
40
1 0 −1 −2
2
0 


1 2
1 −4 −4
4 


P =
.
1 −2 1
0
0
0 


1 2
1
6
6
−16
1 0 −1 10 −10
0




(3)

Under this algebra, VU = E0 ⊕ E4 ⊕ E5 (1 + 6 + 7 = 14) and VK = E1 ⊕ E2 ⊕ E3 (35 + 14 + 21 = 70),
with exact identities
10 A2,U = O3 + O4 + 2O5 ,

120 PK = 100 O0 − 10 O1 − 9 O3 + O4 + 2 O5 .

4

(4)


Figure 1: (a) Exact spectral and 6-orbit eigenspace splitting of Γ and R = VU ⊕ VK . (b) Global
(c1 , c2 ) commutant simplex showing contour lines of c5 = 15 + 2c140+c2 and the four extreme local
vertex profiles A, B, C, D.
Proof. Because all six orbitals O0 . . . O5 are symmetric (u ∼ v ⇐⇒ v ∼ u in each relation), the
Bose–Mesner algebra A = span{O0 , . . . , O5 } is closed under transpose and hence commutative
whenever closed under matrix multiplication (verified directly across all 36 products Oi Oj in
Cert. C04). Equivalently, S2 ≀ S7 is a multiplicity-free permutation representation on R (Johnsontype J(7, 2) fibers of 22 = 4 vertices per pair of K2 blocks), splitting into irreducible representations
of dimensions 1 + 6 + 14 (block-symmetric functions) plus antisymmetric representations 7 + 21 + 35
(sign representations on one or both K2 blocks). Direct column-orthogonality against (d0 , . . . , d5 ) =
P
(1, 35, 14, 21, 6, 7) confirms r dr Pra Prb = 84va δab (Lean six_orbit_orthogonality_P_rows),
1 P
2
giving Qar = dr Pra /va and minimal idempotents Er = 84
a Qar Oa satisfying Er = Er and
Er Oa = Pra Er (Cert. C05). For (u, v) in Oa , (B T (I14 + A1 )B)uv counts shared K2 -blocks (‘2‘ for
O0 , O1 , O2 , ‘1‘ for O3 , O4 , ‘0‘ for O5 ), giving 10A2,U = 2J84 − B T (I14 + A1 )B = O3 + O4 + 2O5 .
Evaluating its eigenvalues from columns 3, 4, 5 of P yields (20 + 20 + 80)/10 = 12 on E0 , (6 + 6 −
32)/10 = −2 on E4 , (10 − 10 + 0)/10 = 0 on E5 , and 0 on E1 , E2 , E3 , proving VK = E1 ⊕ E2 ⊕ E3
1
(100O0 − 10O1 − 9O3 + O4 + 2O5 ).
and PK = E1 + E2 + E3 = 120

4

Local Profiles, Commutant Eigenvalues, and Triangle Bounds

Because every edge in O1 ∪ O3 already shares a common neighbor in N (v0 ) (λ = 1), edges inside
O1 ∪ O3 cannot close triangles inside R: exactly 84 edges of R lie in O1 ∪ O3 (14 × 12/2) and the
remaining 420 edges lie in O2 ∪ O4 ∪ O5 , decomposing into 140 edge-disjoint internal triangles in R.
Theorem 4.1 (Vertex Profiles, Closed-Form Kernel Commutant, and T555 Identity; Cert. C06,
Lean §4). The local and global commutant geometry of R obeys three exact laws:
1. Every vertex u ∈ R realizes one of four feasible tuples (d1 , . . . , d5 ) with
A = (1, 0, 1, 1, 9),

B = (0, 0, 2, 2, 8),

C = (0, 1, 2, 0, 9),

i=1 di = 12:

P5

D = (2, 0, 0, 0, 10),

each satisfying d1 + 2d2 + d4 = 2 and forcing d5 ∈ {8, 9, 10}.
1
2. Let ci = 84|O
i|

1−c1
(u,v)∈Oi (A2 )uv denote the global edge density in class Oi . Then c3 = 10 ∈
1
1
1 −c2
[0, 10
], c4 = 1−c10
∈ [0, 10
], c5 = 15 + 2c140+c2 ∈ [ 15 , 14 ], and the PK -projected commutant average
P5
A2,K = i=1 (ci − (A2,U )i )Oi has exact eigenvalues on E1 , E2 , E3 :

P

6
3
λ14 = 3c1 + c2 ,
λ21 = −2c1 + c2 ,
λ35 = − c2 ,
5
2
bounded in [−4, 3], with λ14 = 3 uniquely saturated by Profile D (c1 = 1, c2 = 0).
5

(5)


3. Categorizing the 140 internal R-triangles by orbit signature into T255 , T444 , T445 , T455 , T555 yields
T555 = 56 + E1 + T255 + 2T444 + T445 ≥ 56 + E1 + E2 ≥ 56,

(6)

where E1 ∈ [0, 84] and E2 = T255 ∈ [0, 42] are the numbers of undirected O1 - and O2 -edges in
R.
Proof. For (1), let u = {x, y} ∈ R lie in K2 -blocks {ea , eb } with mates {x′ , y ′ }. Each neighbor
w ∈ N (u) ∩ R has two neighbors in N (v0 ) across distinct K2 ’s; w falls in O1 iff its pair is {x, y ′ }
(d1a ∈ {0, 1}) or {x′ , y} (d1b ∈ {0, 1}), and in O2 iff its pair is {x′ , y ′ } (d2 ∈ {0, 1}). For edges (u, x)
and (u, y), λ = 1 gives a unique common neighbor of u and x (which cannot be x′ ̸∼ u, hence lies
in R with pair {x, y ′ } in O1a or {x, z} with z ∈
/ ea ∪ eb in O3a , yielding d1a + d3a = 1) and similarly
d1b + d3b = 1. Meanwhile, the non-adjacent pairs (u, x′ ) and (u, y ′ ) already share common neighbors
x and y in N (v0 ), respectively, so µ = 2 forces each to share exactly one further common neighbor in
R: for (u, x′ ), pairs {x′ , y} (O1b ), {x′ , y ′ } (O2 ), or {x′ , z} with z ∈
/ ea ∪eb (O4a ) give d1b +d2 +d4a = 1,
′
and symmetrically (u, y ) gives d1a + d2 + d4b = 1, with d1a + d2 ≤ 1 and d1b + d2 ≤ 1. Summing
gives d1 + d3 = 2, d1 + 2d2 + d4 = 2, and d5 = 12 − d1 − d2 − d3 − d4 = 8 + d1 + d2 ∈ {8, 9, 10}. Up
to symmetry in (d1a , d1b ) ∈ {0, 1}2 and d2 ∈ {0, 1} subject to d1a + d2 , d1b + d2 ≤ 1, only the four
tuples A, B, C, D exist.
P
For (2), averaging d1 + d3 = 2, d1 + 2d2 + d4 = 2, and 5i=1 di = 12 over R gives 2c1 +
20c3 = 2 =⇒ c3 = (1 − c1 )/10, 2c1 + 2c2 + 20c4 = 2 =⇒ c4 = (1 − c1 − c2 )/10, and
2c1 + c2 + 20c3 + 20c4 + 40c5 = 12 =⇒ c5 = 15 + 2c140+c2 . Since c1 , c2 , c4 ≥ 0, we have c1 + c2 ≤ 1,
1
locking c3 , c4 ∈ [0, 10
] and c5 ∈ [ 15 , 14 ]. Because G0 = S2 ≀ S7 averages PK A2 PK across conjugacy to
A2,K ∈ A with eigenvalues bounded in [λmin (A2,K ), λmax (A2,K )] = [−4, 3], contracting rows 1, 2, 3 of
P against (ci −(A2,U )i ) gives λ35 = −c2 −2c3 +2c4 = − 65 c2 , λ14 = 2c1 +c2 −4c3 −4c4 +4c5 = 3c1 + 32 c2 ,
and λ21 = −2c1 + c2 . Since 2c1 + c2 ≤ 2 on c1 + c2 ≤ 1 with c1 , c2 ≥ 0, λ14 = 32 (2c1 + c2 ) = 3 holds
iff c1 = 1, c2 = 0 (Profile D).
For (3), in any triangle (u, v, w) inside R, two vertices in O2 have complementary N (v0 ) pairs
{x, y} and {x′ , y ′ }; any third neighbor w of both cannot lie in the same two blocks (O1 forbids
triangles) and shares no block with both endpoints’ O4 -relations (any single-block match forces O3 on
one edge, impossible in an internal triangle), so every O2 -edge belongs to a signature-(2, 5, 5) triangle
(T255 = E2 ). The remaining internal edges lie in O4 ∪ O5 (only (4, 4, 4), (4, 4, 5), (4, 5, 5), (5, 5, 5)
triangles exist, as (2, 4, ∗) cannot close a block cycle of shared vertices), giving E4 = 3T444 +
2T445 + T455 . Summing d1 + 2d2 + d4 = 2 over all 84 vertices counts twice every O1 and O4
edge and four times every O2 edge, yielding 2E1 + 4E2 + 2E4 = 168 =⇒ E1 + 2E2 + E4 = 84.
Substituting E4 = 84 − E1 − 2E2 into T555 = 140 − T255 − (T444 + T445 + T455 ) yields T555 =
140 − E2 − (84 − E1 − 2E2 − 2T444 − T445 ) = 56 + E1 + T255 + 2T444 + T445 ≥ 56 + E1 + E2 ≥ 56.

5

Universal λ = 1 Closed-Walk Identities and Induced Cycles

Theorem 5.1 (Universal Walk Identities and Conway-99 Cycle Counts; Certs. C07–C08, Lean §5).
For any finite k-regular graph G on n vertices whose edges each lie in a unique triangle (λ = 1,
T = nk/6, e = nk/2), total 5- and 6-cycle counts C5 , C6 satisfy the universal identities:
tr(A5 ) = 30T (k − 1) + 10C5 ,

 nk(k − 1)
tr(A6 ) = nk + 12
− 3T + 60T + 12 Claw + 6 P4
2
+
+ 24 K3 + 72 C4 + 12 C4+ + 24 Bow + 12 C6 ,

(7)

(8)

nk(k−2)(k−4)
3
where Claw = n k/2
, K3+ = 3T (k − 2), P4 = e(k − 2)2 − 4C4 , Bow = n k/2
3 ·2 =
6
2 ,
+
and C4 = 4C4 (k − 2). Specializing to Conway’s 99-graph (srg(99, 14, 1, 2), using both λ = 1 and
µ = 2, with tr(A5 ) = 505,890, tr(A6 ) = 7,749,126, T = 231, C4 = 2,079, e = 693) yields:


C5tot = 41,580,

C5chord = 8,316,
6

C5ind = 33,264,

(9)


C6tot = 429,660,

C6chord ≤ 191,268 + 45,738 = 237,006 =⇒ C6ind ≥ 192,654.

(10)

Proof. Every closed walk of length 5 or 6 in G spans a connected subgraph H ⊆ G with at
most 6 vertices whose edges have no pendant dead-ends outside K2 (backtracking) or cycles.
For length 5 in a K4 -free (λ = 1) graph, any non-C5 closed 5-walk traverses either a single
triangle (30 walks per K3 ) or a K3 with one edge traversed three times or attached step (30(k − 2)
additional walks per K3 ), summing to 30T + 30T (k − 2) = 30T (k − 1) plus 10C5 from directed
5-cycles. For length 6, partitioning closed 6-walks by their spanned unlabeled simple subgraph

H gives: (i) K2 : nk walks; (ii) P3 (non-triangle 2-path) and K3 : since P3 counts n k2 − 3T
with 12 closed 6-walks each and K3 has 60 walks each; (iii) 4-vertex subgraphs Claw (weight
12), P4 (weight 6), K3+ (24), C4 (72); (iv) 5-vertex subgraphs C4+ (12), Bow (24); and (v) simple
6-cycles (12C6 ), with spanning walk weights (12, 6, 24, 72, 12, 24) exact by direct 4-/5-vertex walk
enumeration (Cert. C07). Because every vertex has N (v) ∼
= (k/2)K2 , Claw, Bow, K3+ , C4+ , and
2
P4 = e(k − 2) − 4C4 (λ = 1 prevents two triangles sharing an edge) hold for every k-regular
λ = 1 graph, verified to exact residual 0 against DFS enumeration on H(2, 3), L(Petersen), and
H(3, 3) (Cert. C07). Specializing to
Conway’s 99-graph using µ = 2: each of the 99 vertices
2
pairs with 84 non-neighbors via 2 = 1 P2 , giving C4 = 99·84
= 2,079; solving (6)–(7) yields
4
C5tot = 41,580 and C6tot = 429,660. Next, any chorded C5 consists of a triangle (u, v, w) extended
on (u, v) by a 4-cycle (u, v, x, y) where x ∈ N (v) \ {u, w} (k − 2 = 12 choices) uniquely fixes
y ∈ (N (u) ∩ N (x)) \ {v} by µ = 2, giving C5chord = 3T (k − 2) = e(k − 2) = 8,316 and C5ind = 33,264.
Finally, partition all chorded 6-cycles into two disjoint classes: (i) those containing at least one
K3 -chord (distance-2 chord) and (ii) those containing at least one C4 -chord (distance-3 chord)
and no K3 -chord. For (i), in any λ = 1 graph every chorded 5-cycle has exactly one chord
(any two diagonals of a pentagon either meet at a vertex or flank a common pentagon edge,
forcing an edge in two triangles and contradicting λ = 1), and exactly 2 of its 5 cycle edges
have their unique triangle apex inside that 5-cycle. Suppressing the unique apex v1 ∈
/ V (C5 )
on any K3 -chord {v0 , v2 } of a 6-cycle (v0 , v1 , v2 , v3 , v4 , v5 ) establishes an exact bijection between
pairs (C6 , K3 -chord) and pairs (C5 , edge of C5 whose triangle apex lies outside V (C5 )), so there
are exactly 5C5tot − 2C5chord = 191,268 such pairs, bounding class (i) by 191,268 (checked exact on
H(2, 3) [108 pairs] and L(Petersen) [60 pairs]). For (ii), any purely C4 -chorded 6-cycle with distance3 chord e = {v0 , v3 } decomposes into two 4-cycles (v0 , v1 , v2 , v3 ) and (v0 , v5 , v4 , v3 ) disjoint outside
e. Fixing any edge e = {v0 , v3 } with unique common neighbor z, each neighbor v1 ∈ N (v0 ) \ {v3 , z}
(k − 2 = 12 choices) is non-adjacent to v3 (λ = 1) and thus shares a unique second common
neighbor v2 ∈ (N (v1 ) ∩ N (v3 )) \ {v0 , z} with v3 by µ = 2 (v2 ̸= z since v1 ∼ z would violate λ = 1
on {v0 , z}), so e belongs to exactly k − 2 4-cycles (4C4 = e(k − 2)). Taking an unordered pair
of distinct 4-cycles through e yields at most e k−2
= 2C4 (k − 3) = 45,738 pairs (C6 , C4 -chord),
2
bounding class (ii) by 45,738. Summing (i) and (ii) yields C6chord ≤ 191,268 + 45,738 = 237,006
and C6ind = C6tot − C6chord ≥ 192,654.

6

Prime-Order Automorphism Obstructions (p ∈ {2, 3, 7, 11} and
p ≥ 13)

Because |Aut(N (v0 ))| = 27 · 7! = 645,120, any prime p ≥ 11 satisfies p ∤ 645,120 (so fixing a vertex
fixes all N (v0 ), hence all R and V by µ = 2, forcing the identity). Since p ∤ 99 for p ≥ 13, every
prime p ≥ 13 is eliminated immediately.

6.1

Involutions (p = 2): Complete Fixed-Point Classification

Theorem 6.1 (Unique Nontrivial Involution f = 1 and Antisymmetric Kernel; Certs. C09–C11,
Lean §6). Let σ ∈ Aut(Γ) have order 2 and f = |F | fixed points. For every z ∈ F , N (z) ∼
= 7K2
decomposes into p0 (z) fixed K2 ’s, p1 (z) σ-flipped K2 ’s, and q(z) pairs of K2 ’s swapped by σ
(p0 + p1 + 2q = 7), forcing |F | = 1 + 2p0 (z)2 + 2q(z). Furthermore:
7


Figure 2: (a) Exact C5 and C6 decompositions for Conway-99 verified against benchmark λ = 1
graphs. (b) Analytic internal triangle lower bound T555 ≥ 56 + E1 + E2 , illustrating minimal 56,
Profile-C saturation (98), and Profile-D (140).
1. Every value f ∈ {1, . . . , 99} \ {1, 99} is impossible;
2. For the unique nontrivial case f = 1 (v0 fixed), (p0 , p1 , q, eflip , a, b) = (0, 7, 0, 7, 27, 22), all 42
R-two-orbits pair into 21 complementary C4 -pairs, and the σ-antisymmetric incidence matrix
B (−) ∈ {−1, 0, 1}7×42 satisfies
B (−) (B (−) )T = 12I7 ,

B (+) (B (+) )T = 10I7 + 2J7 ,

with rankF2 (B (−) ) = 6, rankFp (B (−) ) = 7 (p ∈ {3, 5, 7, 11}, forming a totally isotropic [42, 7]
ternary code), and ker B (−) splitting across λ ∈ {3, −4} with exact multiplicities (20, 15).
Proof. For each z ∈ F , N (z) splits into p0 (z) fixed K2 ’s (2p0 vertices in F ), p1 (z) internal flipped
K2 ’s ({x, σx} edges), and q(z) pairs of K2 ’s swapped by σ. Every w ∈ F \ ({z} ∪ N (z)) has
σ(N (z) ∩ N (w)) = N (z) ∩ N (w) of size 2 in distinct K2 ’s of N (z), hence its 2 neighbors in N (z)
are either two fixed vertices in distinct fixed K2 ’s (4 p20 = 2p0 (p0 − 1) choices) or one σ-swapped
pair {x, σx} across a swapped K2 -pair (2q choices, since σ commutes with edge adjacency within a
K2 -pair). Counting all w ∈ F gives f = 1 + 2p0 (z) + 2p0 (z)(p0 (z) − 1) + 2q(z) = 1 + 2p0 (z)2 + 2q(z).
For (1), 99 − f = 2m forces f p
odd (killing 49 even values). When f ∈ {19, 33, 51, 73}, checking
p0 + 2q ≤ 7 uniquely forces p0 = (f − 1)/2 ∈ {3, 4, 5, 6} and q = 0 at every z ∈ F , so every nonadjacent pair in F has both common neighbors in F , making G[F ] ∼
= srg(f, 2p0 , 1, 2); eigenvalues
2
solving x + x − (2p0 − 2) = 0 have non-square discriminants ∆ ∈ {17, 33, 41} for p0 ∈ {3, 5, 6}
and non-integral multiplicity 88/5 at p0 = 4 (f = 33). For all other odd f ∈ {3..97}, at most two
values of p0 ∈ {0..7} satisfy 1 + 2p20 + 2q = f with p0 + 2q ≤ 7. Each flipped edge {x, σx} fixes
P
its unique common neighbor z ∈ F , so 2eflip = z∈F 2p1 (z) while edge-disjointness of triangles
P
inside F forces 6 | z∈F 2p0 (z). Meanwhile, on the m = (99 − f )/2 antisymmetric basis vectors
√1 (ex − eσx ), A has trace tr(A| (−) ) = 3a − 4b = −eflip with a + b = m, a ≤ 54, b ≤ 44. Exhausting
V
2
all vertex-type counts (na , nb ) across all odd f ∈ {3..97} yields zero compatible pairs (Lean
involution_only_f1_or_identity, Cert. C09).
For (2), f = 1 forces p0 = 0, q = 0, p1 = 7, hence eflip = 7 and a + b = 49, 4b − 3a = 7 =⇒
(a, b) = (27, 22). The 84 vertices of R partition into 42 two-orbits uo = ({x, y}, {x′ , y ′ }), which
(−)
(+)
pair with {x′ , y} into 21 C4 -pairs. Defining Bi,o = B2i,uo − B2i+1,uo and Bi,o = B2i,uo + B2i+1,uo ,
row i contains 12 nonzeros across j ̸= i with opposite signs on the two j-orbits for B (−) (so
B (−) (B (−) )T = 12I7 ) and matching signs for B (+) (10I7 + 2J7 ). Over F2 , weight-2 columns yield
P
(−) ) = 0 and connected K span gives rank 6; over p ∈ {3, 5, 7, 11} elimination yields
7
i rowi (B
rank 7, and 12 ≡ 0 (mod 3) makes B (−) generate a [42, 7] totally isotropic ternary code. Finally,
(−)
(−)
on the 49-dimensional antisymmetric subspace V (−) = RN (v0 ) ⊕ RR , all 7 K2 ’s of N (v0 )
8


are σ-flipped so A|V (−) =


−I7 B (−)
(−)
(B (−) )T A2


. Because 1 is σ-symmetric, J99 |V (−) = 0; taking the
(−)

(N (v0 )(−) , R(−) ) upper-right block of A2 + A − 12I99 = 2J99 gives (−I7 )B (−) + B (−) A2 + B (−) = 0,
(−)
(−)
i.e., B (−) A2 = 0 (and symmetrically A2 (B (−) )T = 0). Hence {0} ⊕ ker(B (−) ) is an A-invariant
(−)
35-dimensional subspace inside V (−) while A2 vanishes identically on row(B (−) ). Because any
σ-flipped edge {z, σz} fixes its unique common neighbor (λ = 1) and F = {v0 }, zero flipped edges
(−)
lie in R, giving tr(A|ker B (−) ) = tr(A2 ) = 0. Since V (−) only supports eigenvalues 3 and −4,
ker B (−) splits as m3 + m−4 = 35, 3m3 − 4m−4 = 0 =⇒ (20, 15).

6.2

Order 3, Order 7, and Complete Order-11 UNSAT Proof

Theorem 6.2 (Order-3 Dichotomy and Order-7 Trace Obstruction; Certs. C12–C13, Lean §7).
Prime automorphisms of orders 3 and 7 obey strict trace and local obstructions:
1. At p = 3, every fixed vertex has p0 ≡ 1 (mod 3), forcing f ∈ {0, 3} since p0 = 4 yields
srg(33, 8, 1, 2) (excluded via 88/5 ∈
/ Z). At f = 3, 12 of 28 Z3 -orbits on R share vertices in
N (v0 ) and cannot induce internal K3 ’s, restricting numK3 ∈ {2, 9, 16} (a ∈ {18, 17, 16}).
2. At p = 7, 99 ≡ 1 (mod 7) forces f = 1, yielding 15 orbits (v0 , 2 in N (v0 ) with diagonal 0, and
12 in R). Exhausting all 4-regular Z7 -circulants shows every edge lies in ≥ 2 common neighbors
(violating λ = 1), bounding M7 [i, i] ∈ {0, 2} and tr(M7 ) ≤ 24 < 42. Among the three trace
equations (−42, 0, 42), only (m3 , m−4 ) = (6, 8) with tr(M7 ) = 0 survives, forcing M7 [i, i] = 0
everywhere. Consequently, the 12-vertex neighborhood Ra0 = N (a0 ) ∩ R pairs into 6 disjoint
edges on the remaining {ak , bk }6k=1 vertices avoiding self-orbit edges, collapsing valid matchings
from 7,860 to 1,346 orbits modulo Aut(Z7 ) (consistent with [3]).
Proof. At p = 3, an order-3 automorphism cannot flip a K2 internally (2 ∤ 3), so 7 = p0 + 3c3 =⇒
p0 ∈ {1, 4, 7}, with f = 1 + 2p20 ∈ {3, 33, 99}. Since p0 = 4 gives G[F ] ∼
= srg(33, 8, 1, 2) whose
multiplicity 88/5 is non-integral, only f ∈ {0, 3} survive nontrivial. At f = 3, v0 and one K2
are fixed while N (v0 ) has two 3-cycles of K2 ’s; R decomposes into 84/3 = 28 Z3 -orbits, 12 of
which share a vertex in N (v0 ) across their 3-orbit and cannot form an internal triangle (λ = 1).
On the ω-eigenspace χ1 of dimension 32 = a + b (a ≤ 27, b ≤ 22), each K3 -orbit contributes
−1 to tr(A|χ1 ) = 3a − 4b = −numK3 , restricting 0 ≤ 4b − 3a ≤ 16 to numK3 ∈ {2, 9, 16} for
a ∈ {18, 17, 16}.
At p = 7, 99 ≡ 1 (mod 7) ensures at least one fixed vertex v0 ; because a permutation of
order dividing 7 on the 7 K2 ’s of N (v0 ) acts either as a single 7-cycle or trivially (which fixes
all V ), f = 1 is forced with 15 orbits (v0 , 2 in N (v0 ) with diagonal 0, and 12 in R). Every
degree-4 circulant on Z7 has λ ≥ 2 and K7 has λ = 5, limiting M7 [i, i] ∈ {0, 2} across the 12
R-orbits (tr(M7 ) ≤ 24). The quotient spectrum m3 + 6a = 54, m−4 + 6b = 44, m3 + m−4 = 14
allows (m3 , m−4 , tr(M7 )) ∈ {(12, 2, 42), (6, 8, 0), (0, 14, −42)}, of which 0 ≤ tr(M7 ) ≤ 24 isolates
tr(M7 ) = 0 and M7 [i, i] = 0 for all i. Thus a0 ’s 12 R-neighbors are matched avoiding the
3 symmetric a0 -orbit mate restrictions ({(a1 , a6 ), (a2 , a5 ), (a3 , a4 )}); deterministic backtracking
counts 7,860 valid matchings collapsing to 1,346 under Aut(Z7 ) scaling (Cert. C13).
Theorem 6.3 (Complete Order-11 Quotient UNSAT Proof; Certs. C14–C15, Lean §8). At p = 11,
11 ∤ 645,120 forces f = 0, yielding a symmetric 9 × 9 non-negative integer quotient matrix M11 with
2 + M − 12I = 22J , unique trivial eigenspace multiplicities (1, 4, 4), trace tr(M ) = 10, and
M11
11
9
9
11
exactly 7 off-diagonal row profiles (4 at d = 0, 2 at d = 2, 1 at d = 4) across 3 diagonal partitions
(4, 4, 2, 06 ), (4, 2, 2, 2, 05 ), and (25 , 04 ). Exhaustive exact-integer prefix-indexed backtracking (with
lossless row-0 block stabilizer sorting) explores 9,065 proof nodes (5, 4, and 9,056 nodes respectively)
and produces 0 surviving quotient matrices, independently confirming [1].
Proof. Since 11 ∤ |Aut(N (v0 ))|, no vertex is fixed (f = 0), giving 99/11 = 9 orbits of size 11. Let
T
M11 ∈ Z9×9
≥0 be the symmetric orbital degree matrix (M11 = M11 because all orbits have equal
9


Figure 3: (a) Complete p = 2 elimination of 97/99 fixed-point counts f ∈ {1..99}. (b) Prime-order
obstruction map highlighting exact reductions vs remaining open/literature frontier.

Figure 4: (a) Exact 9,065-node order-11 UNSAT proof tree distribution across diagonal partitions.
(b) Empirical solver diagnostics showing why standard SAT, MILP, and 11 × 11 SDP relaxations
fail to refute surviving structures.
size 11). Restricting A2 + A − 12I99 = 2J99 to the 9-dimensional Z11 -invariant subspace gives
2 + M − 12I = 22J . From m + 10a = 54, m
M11
11
9
9
3
−4 + 10b = 44, and 1 + m3 + m−4 = 9, the unique
non-negative integer solution is (a, b, m3 , m−4 ) = (5, 4, 4, 4), forcing tr(M11 ) = 14 + 3(4) − 4(4) = 10.
On row i with diagonal d = M11 [i, i] ∈ {0, 2, . . . } (degree inside an 11-vertex circulant is even), the
2 ) = 22 + 12 − d),
off-diagonal sum is 14 − d and off-diagonal sum of squares is 34 − d − d2 (since (M11
ii
bounding d ∈ {0, 2, 4} (34 − 6 − 36 < 0). Integer partition search yields 4 profiles at d = 0, 2 at
d = 2, and 1 at d = 4 (listed explicitly in Appendix A), while even sums totaling 10 across 9 sorted
diagonals admit only the 3 partitions (4, 4, 2, 06 ), (4, 2, 2, 2, 05 ), and (25 , 04 ). Fixing row 0, any
block-preserving permutation of indices c ≥ 1 sharing equal diagonal values dc preserves symmetry
and all inner products, so sorting row 0 non-increasingly within each diagonal block c ≥ 1 is strictly
lossless. Prefix-indexing rows r by M11 [r, 0..r − 1] and pruning via M11 [p] · M11 [r] + M11 [r, p] = 22
(p < r) proves UNSAT in 9,065 nodes (Cert. C15).

7

Adversarial Diagnostics: Why Open Cases Resist Refutation

Following an adversarial refutation-first workflow, we benchmarked four computational strategies
on the remaining open subspaces (Z2 (f = 1), Z3 (f ∈ {0, 3}), M7 , and the 3-point Terwilliger SDP)
to diagnose what structural freedom survives:
10


Table 2: Exact-Q Verification Certificates (C01–C16) and Lean 4.36.0 Artifact Summary.
ID

Verified Artifact / Theorem Scope

SHA-256 Prefix

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14
C15
C16

ℓ (×49)
SRG(99,14,1,2) eigenvalues (14, 3, −4), P, Q, positive Krein qij
T
B Gram law BB = 11I14 + J14 − A1 , Q/Fp -ranks (13 at F2 , 14 else)
10A2,U = O3 + O4 + 2O5 , 120PK , tr(A21..7 ), BPK = 0
S2 ≀ S7 commutative 6-orbit scheme, full pcab intersection tensor

7ad1b2e631eea9a8...
433cb7e7f0259203...
c9af2ffcf2074f7e...
9cc0408f82d46e23...
3e9ceeb77f60491f...
ca3c8cce63932afd...
7bd27fbcd0bcb6b3...
ea6c5eba5cc4bf64...
b8823cf14308c09e...
f2eac9012ca95f86...
3ea60eb1f921aefc...
b5dfbe3e0ffa9963...
b369cb1970f40f7e...
d6dace2efc77094e...
72700f1461f2539b...
3d801ab90103ca36...

Exact 6 × 6 scheme P, Q, 84 × 84 idempotents E0 ..E5 on dims (1, 35, 14, 21, 6, 7)
Local profiles A..D, commutant evals, and T555 = 56 + E1 + T255 + 2T444 + T445
Exact C5 , C6 walk verification on H(2, 3), L(Petersen), H(3, 3) (tr-err = 0)
Conway-99 invariants: C5tot = 41580, C5ind = 33264, C6tot = 429660, C6ind ≥ 192654
Exhaustive p = 2 elimination of 97 fixed counts (f ∈
/ {1, 99})
Exact B (−) B (−)T = 12I7 , B (+) B (+)T = 10I7 + 2J7 , Fp -ranks (6 at F2 , 7 else)
ker B (−) multiplicities (20, 15) and 21 C4 -orbit pairs
Order-3 dichotomy f ∈ {0, 3}, 12/28 forbidden K3 -orbits, numK3 ∈ {2, 9, 16}
Order-7 tr(M7 ) = 0 uniqueness (4-reg. circulants eliminated), 7860 → 1346 matchings
Order-11 M11 classification: f = 0, tr = 10, 7 row profiles, 3 diag partitions
Order-11 complete exact-integer UNSAT proof replay (9,065 nodes, 0 solutions)
Self-auditing zero-float AST check (0 floats, 0 /, 0 **, 0 numpy) + hash chain

• CDCL SAT (PySAT CardEnc) and Z3 QF_NIA: Cardinality encodings on common-neighbor
P
quadratic products k Aik Ajk ∈ {1, 2} suffer severe variable/clause blowup (> 106 clauses)
across p ∈ {2, 7, 11}.
• MILP (HiGHS McCormick Linearization on M7 ): Relaxing bilinear quotient products
Mik Mjk stalls at node 0 after 32 s due to weak McCormick envelopes around half-integral
values.
• Bounded C++ Edge-Branching: Raw adjacency search achieves ∼ 8,300 nodes/s on M7
(912,056 nodes in 15 s), Z3 (f = 3) (126,976 + 77,824 nodes in 30 s), and Z2 (f = 1) (102,400
nodes in 20.6 s), truncating without closing because global spectral-form pruning on the 42 × 42
kernel operator is absent.
• 11 × 11 Three-Point Terwilliger Cutting-Plane SDP (G3 , G4 ⪰ 0): Iterated eigenvector
cuts converge to λmin = −7.75 × 10−5 at iteration 88, confirming the SDP relaxation remains
1
], c5 ∈ [ 15 , 14 ] rather than refuting existence.
feasible over c1 , c2 ∈ [0, 1], c3 , c4 ∈ [0, 10
Diagnosed Surviving Freedom: At p = 2 (f = 1), the [42, 7] ternary code condition leaves
(−)
a rich 35-dimensional kernel R0 supporting orthogonal symmetric/antisymmetric realizations
across 21 C4 -pairs. Closing Z2 (f = 1) and Z3 likely requires quadratic-form / 4-point Terwilliger
constraints coupled with exact integer eigenvalue pruning on MR .

8

Formal Verification, Zero-Float Purity, and Reproducibility

All 33 formal theorems in src/Conway99Terwilliger.lean compile cleanly under standalone
Init-only Lean 4.36.0 (-DwarningAsError=true) with zero sorry, zero Lean.ofReduceBool,
and zero Classical.choice (audited via #print axioms on every theorem).
The
exact-Q engine src/verify_conway99_terwilliger.py executes purely over Python int
and fractions.Fraction (AST-verified in C16), accompanied by 67 pytest checks in
tests/test_adversarial.py (67 passed in 8.92s). All sources, certificates (data/C01.json–
data/C16.json), and test scripts are packaged verbatim alongside this PDF inside AIRR deposit
ARR-2026-5H6Y25BQY093MBNW (https://airr.science) under master certificate manifest SHA256:
075f62acc483d150995ef8e58aa9f0aadf29b32a70ebf29c7c9b5784e2c87747.

11


A

Formal Artifact Inventory and Order-11 UNSAT Witness

Table 3 inventories all 33 constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice)
together with the explicit order-11 off-diagonal row profiles and exact-integer branch-node counts
referenced in Section 6.
Table 3: All 33 Lean 4.36.0 theorems in Conway99Terwilliger.lean (-DwarningAsError=true,
0 sorry, 0 Classical.choice) and exact order-11 row profiles (C14–C15).
Lean 4.36.0 Theorem Inventory (by §)

Axioms Audited / Explicit M11
Witness Data

§1: srg99_edge_balance, srg99_eigen_roots,
srg99_multiplicities_unique, srg99_trace_second_moment,
srg99_krein_49_scaled_pos
§2: subconstituent_b_bT_evals,
subconstituent_a2_multiplicities, subconstituent_a2_traces,
subconstituent_triangles_split
§3: six_orbit_valency_partition,
six_orbit_eigenspace_dim_partition,
pk_scaled_120_row_sum_and_norm,
six_orbit_orthogonality_P_rows
§4: local_profile_d5_range,
local_profile_count_exactly_4_distinct,
profile_D_saturates_dim14_bound, triangle_t555_lower_bound
§5: srg99_c4_partition, srg99_pentagon_exact,
srg99_hexagon_exact_and_induced_lb
§6: involution_p1_formula, involution_p0_zero_bound,
involution_q0_srg_obstructions, inv_at_most_two_p0_types,
inv_q0_unique_p0_on_19_33_51_73,
involution_only_f1_or_identity,
involution_f1_spectral_unique,
involution_odd_even_ker_multiplicities
§7: order3_fixed_point_srg33_impossible,
order3_f3_k3_orbits_allowed,
order7_trace_forces_diagonal_zero
§8: order11_no_fixed_points, order11_row_profile_counts

[] / [propext] only across all 5 theorems.

M11 Off-Diagonal Row Profiles (d = 0, 2, 4):

[] / [propext] only across all 4 theorems.
[] across all 4 theorems.

[] / [propext] only
(T555 = 56 + E1 + T255 + 2T444 + T445 ).
[] across all 3 theorems.
[] / [propext, Quot.sound] only across all
8 theorems.

[] across all 3 theorems.
[] across both theorems.
d = 0: (0, 0, 2, 2, 2, 2, 3, 3), (0, 1, 1, 1, 2, 3, 3, 3),
(0, 1, 1, 2, 2, 2, 2, 4), (1, 1, 1, 1, 1, 2, 3, 4); d = 2:
(0, 0, 1, 1, 2, 2, 3, 3), (0, 1, 1, 1, 1, 2, 2, 4); d = 4:
(1, 1, 1, 1, 1, 1, 2, 2).
(4, 4, 2, 06 ): 5 nodes; (4, 2, 2, 2, 05 ): 4 nodes;
(25 , 04 ): 9,056 nodes (total 9,065).

M11 Proof Tree Node Counts (0 solutions):

References
[1] Behbahani and Lam, Automorphisms of strongly regular graphs (eliminating primes 7, 11 for
srg(99, 14, 1, 2)), 2011.
[2] Brouwer and Haemers, Spectra of Graphs (incl. Wilbrink’s 1984 non-vertex-transitivity result for
Conway-99), Springer, 2012.
[3] Cesarz and Woldar, On automorphisms of a putative Conway 99-graph, Algebr. Comb.,
arXiv:2308.02978, 2025.
[4] Crnković and Maksimović, Elimination of automorphism groups of order 6 and 9 for srg(99, 14, 1, 2),
2020.
[5] Makhnev and Minakova, On automorphisms of strongly regular graphs with parameters (99, 14, 1, 2),
2004.
[6] Natal and Al-saadi, A 189-edge spanning substructure for Conway’s 99-graph, arXiv:2610.16266, 2026.
[7] Reimbayev, Hexagon bounds on strongly regular graphs and Conway’s 99-graph problem,
arXiv:2409.10620, 2024.
[8] Thakkar and Severini, 84-vertex reduction and constraint programming bounds for Conway’s 99-graph,
arXiv:2608.11211, 2026.

12
