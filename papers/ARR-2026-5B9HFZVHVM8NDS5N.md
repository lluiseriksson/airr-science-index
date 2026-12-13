# The Squared-Minor Polytope Hierarchy for the Marcus-de Oliveira Conjecture: Refutation of Orthogonal Convex Hull Lifting for All n >= 6 via Tao's S_6 and Out(S_6), Exact Spin(6) = SU(4) Spectral Projector Decomposition, and Universal DFT Permutation Measures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/](https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/ARR-2026-5B9HFZVHVM8NDS5N-v1.pdf](https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/ARR-2026-5B9HFZVHVM8NDS5N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5B9HFZVHVM8NDS5N` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Matrix Analysis, Combinatorics
- **Keywords:** Marcus-de Oliveira conjecture, squared-minor polytope, Tao complex Hadamard matrix S_6, outer automorphism Out(S_6), Spin(6) = SU(4), two-qubit Pauli GQ(2,2), discrete Fourier transform, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.35/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265b9hfzvhvm8nds5n.v1](https://n2t.net/ark:/77985/a1arr20265b9hfzvhvm8nds5n.v1)

## How to Cite

> Lluis Eriksson (2026). The Squared-Minor Polytope Hierarchy for the Marcus-de Oliveira Conjecture: Refutation of Orthogonal Convex Hull Lifting for All n >= 6 via Tao's S_6 and Out(S_6), Exact Spin(6) = SU(4) Spectral Projector Decomposition, and Universal DFT Permutation Measures. AIRR.SCIENCE, ARR-2026-5B9HFZVHVM8NDS5N (v1). https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/

```bibtex
@article{arr_2026_5b9hfzvhvm8nds5n,
  author  = {Lluis Eriksson},
  title   = {{The Squared-Minor Polytope Hierarchy for the Marcus-de Oliveira Conjecture: Refutation of Orthogonal Convex Hull Lifting for All n >= 6 via Tao's S_6 and Out(S_6), Exact Spin(6) = SU(4) Spectral Projector Decomposition, and Universal DFT Permutation Measures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5B9HFZVHVM8NDS5N (v1)},
  url     = {https://airr.science/papers/ARR-2026-5B9HFZVHVM8NDS5N/},
}
```

## Abstract

Let m(U) = (|det U[I,J]|^2)_{1<=k<=n-1, |I|=|J|=k} denote the full vector of squared minor moduli of a unitary matrix U in U(n), which governs det(A + U B U^*) linearly in the Marcus-de Oliveira conjecture (1973/1982). Define the permutation squared-minor polytope M_n:= conv{m(P_sigma): sigma in S_n}, the real orthogonal hull conv(O_n):= conv{m(O): O in O(n)}, and the unitary hull conv(U_n):= conv{m(U): U in U(n)}. While Birkhoff-von Neumann and Jacobi complementarity yield M_n = conv(O_n) = conv(U_n) for n <= 3, and Dongzhe Zheng's October 2026 preprint for n = 4 relies critically on U_4 subseteq conv(O_4), we establish the higher-dimensional structure of M_n subseteq conv(O_n) subseteq conv(U_n) (with n = 5 open) via four main theorems: (1) Unconditional Refutation of Orthogonal Hull Lifting for All n >= 6: U_n not subseteq conv(O_n), already at order-2 minors alone, witnessed by Tao's isolated 6x6 complex Hadamard matrix S_6 (2004). Its 45 zero 2x2 minors Z_2(S_6) form the duad-syntheme incidence graph of Sylvester's outer automorphism Phi in Aut(S_6) \ Inn(S_6); over any formally real field (more generally any field with y^2 + y + 1 != 0), no orthogonal matrix O in O(6) vanishes on Z_2(S_6) (support rigidity eliminates all non-full supports including the 36-element arrowhead orbit, and a 25-equation cyclotomic chain forces y^3 = 1 => rank(O) = 1), and S_6 (+) I_{n-6} lifts the refutation to all n >= 6. (2) Exact Spin(6) = SU(4) Spectral Projector Identity: under Lambda^2(R^6) = su(4), Z_2(S_6) maps to 45 commuting two-qubit Pauli pairs of GQ(2,2), the Lambda^2(C^4) sector collapses to 15/8, and K_sym = (5/16)I_100 - 2 Pi_10 (spectrum {-27/16^(10), +5/16^(90)}, trace 45/4) gives F_{Z2}(O(W)) = 5 - 2 ||Pi_10 vec(Sym^2 W)||_F^2 <= 5, with permutation spectrum F_{Z2}(P_sigma) in {1, 5} (360 each). (3) Strict Separation M_n subsetneq conv(O_n) for All n >= 4: a 4-term simplicial codimension-1 facet of the 13-dimensional polytope M_4 is violated by an explicit denominator-5 matrix O_4 in SO(4) by +14/625. (4) Universal Eigenvalue-Independent DFT Permutation Measures: H_4, F_4, F_5 (20 AGL(1,F_5) permutations over Q(sqrt(5))), and F_6 (54 permutations in 3 coupled dihedral orbits over Q satisfying all 661 equations) lie in M_n across all minor orders. Backed by 21 standalone Mathlib-free Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 native_decide) and an AST-audited zero-float SymPy suite.

## Full Text

AIRR.SCIENCE · ARR-2026-5B9HFZVHVM8NDS5N v1 [Mathematics] 8 Dec 2026

The Squared-Minor Polytope Hierarchy for the
Marcus–de Oliveira Conjecture:
Refutation of Orthogonal Convex Hull Lifting for All
n ≥ 6 via Tao’s S6 and Out(S6), Exact Spin(6) ∼
= SU(4)
Spectral Projector Decomposition, and Universal DFT
Permutation Measures
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract

Let m(U ) = | det U [I, J]|2 1≤k≤n−1, |I|=|J|=k denote the full vector of squared minor
moduli of a unitary matrix U ∈ U (n), which governs the determinant det(A + U BU ∗ ) linearly
in the Marcus–de Oliveira conjecture (1973/1982). Define the permutation squared-minor
polytope Mn := conv{m(Pσ ) : σ ∈ Sn }, the real orthogonal hull conv(On ) := conv{m(O) :
O ∈ O(n)}, and the unitary hull conv(Un ) := conv{m(U ) : U ∈ U (n)}. While Birkhoff–
von Neumann and Jacobi complementarity yield Mn = conv(On ) = conv(Un ) for n ≤ 3,
and Dongzhe Zheng’s recent preprint for n = 4 (October 2026) relies critically on the
inclusion U4 ⊆ conv(O4 ), we establish the higher-dimensional structure of the hierarchy
Mn ⊆ conv(On ) ⊆ conv(Un ) (with the n = 5 threshold open) through four main theorems:
1. Unconditional Refutation of Orthogonal Hull Lifting for All n ≥ 6: For every
n ≥ 6, Un ̸⊆ conv(On ), already at order-2 minors alone: m2 (S6 ) ∈
/ conv{m2 (O) : O ∈
O(6)}, where S6 ∈ U (6) is Tao’s P
isolated 6 × 6 complex Hadamard matrix (2004). The
separating functional FZ2 (U ) := (I,J)∈Z2 (S6 ) | det U [I, J]|2 sums over the 45 zero 2 × 2
minors of S6 , which form the exact duad–syntheme incidence graph of Sylvester’s outer
automorphism Φ ∈ Aut(S6 ) \ Inn(S6 ) (representing the nontrivial coset in Out(S6 )). We
prove over any formally real field (in particular R) that no orthogonal matrix O ∈ O(6)
vanishes on Z2 (S6 ): support-level orthogonality forces full support (eliminating the
unique 36-element orbit of arrowhead supports), after which a 25-equation cyclotomic
chain forces y 3 = 1 =⇒ y = 1 =⇒ rank(O) = 1, a contradiction. Block embedding
S6 ⊕ In−6 lifts the refutation to all n ≥ 6.
2. Exact Spin(6) ∼
= SU(4) Spectral Projector Identity: Under Λ2 (R6 ) ∼
= su(4), the 15
duads map to the 15 two-qubit Pauli operators and the 15 rows of Z2 (S6 ) are exact
maximal commuting stabilizer triples of GQ(2, 2) (45/45 commuting pairs). Splitting
C4 ⊗ C4 = Sym2 (C4 ) ⊕ Λ2 (C4 ) collapses the Λ2 sector to the constant 15/8, while the
5
100 × 100 symmetric-sector operator Ksym = 16
I100 − 2Π10 has exact two-eigenvalue
(10)
(90)
spectrum {−27/16 , +5/16 } (trace 45/4), giving the exact identity
2

FZ2 (O(W )) = 5 − 2 Π10 vec(Sym2 W ) F = 5 − 2

9
X

|qr (W )|2 ≤ 5

(W ∈ SU(4)),

r=0

P9
where Π10 = r=0 ur uTr is an explicit rank-10 rational orthogonal projector. Over all
720 permutations σ ∈ S6 , FZ2 (Pσ ) ∈ {1, 5} (360 each), giving the exact permutation
floor minM6 FZ2 = 1 (conjectured to equal minO(6) FZ2 (O)).

1


3. Strict Permutation-Orthogonal Separation for All n ≥ 4: Every v ∈ M4 satisfies
the 4-term simplicial facet m2 [{0, 3}, {0, 1}] ≤ m1 [2, 2] + m1 [3, 1] + m2 [{0, 2}, {1, 3}]
(certified codimension 1 in the 13-dimensional polytope M4 ), whereas an explicit
denominator-5 matrix O4 ∈ SO(4) ∩ 15 Z4×4 violates it by +14/625 > 0, proving
Mn ⊊ conv(On ) for all n ≥ 4.
4. Universal Eigenvalue-Independent DFT Permutation Measures: Despite these
obstructions, the discrete Fourier matrices F4 , F5 , F6 (and the real Hadamard H4 =
I4 − 12 J4 ) lie in Mn simultaneously across all minor orders k = 1, . . . , n − 1, with explicit
√
exact probability measures supported on 8, 20 (affine AGL(1, F5 ) over Q( 5)), and 54
(three orbits of the index-2 coupled dihedral subgroup of D6 × D6 over Q) permutations
respectively, proving the Marcus–de Oliveira conjecture unconditionally for F4 , F5 , F6
with universal eigenvalue-independent weights.
All finite algebraic and combinatorial cores are machine-checked in standalone Mathlib-free
Lean 4.36.0 (0 sorry, 0 native_decide, standard Lean 4 core axioms only) and an ASTaudited zero-float SymPy suite at
https://github.com/lluiseriksson/marcus-oliveira-squared-minor-polytopes.

MSC 2020: 15A15, 15A42, 15B10, 52B12, 20B30, 05B20.
Keywords: Marcus–de Oliveira conjecture, squared-minor polytope, Tao complex Hadamard
matrix S6 , outer automorphism Out(S6 ), Spin(6) ∼
= SU(4), discrete Fourier transform, formal
verification (Lean 4).

1

Introduction and Main Results

The Marcus–de Oliveira conjecture (MOC), proposed independently by Marcus [1] and de
Oliveira [2], asserts that for any two n × n normal matrices A, B ∈ Mn (C) with eigenvalues
a0 , . . . , an−1 and b0 , . . . , bn−1 respectively (indexing coordinates by [n] := {0, 1, . . . , n − 1}),
(

det(A + B) ∈ conv zσ :=

n−1
Y

)

(ai + bσ(i) ) : σ ∈ Sn .

(1)

i=0

Diagonalizing A = diag(a0 , . . . , an−1 ) and B = U diag(b0 , . . . , bn−1 )U ∗ with U ∈ U (n), the
Cauchy–Binet formula expands det(A + U BU ∗ ) as a linear functional of the squared minor
moduli of U :


det(A + U BU ∗ ) =

n
X

X

Y


k=0 I,J⊆[n]
|I|=|J|=k

i∈I
/

ai

Y

bj  | det U [I, J]|2 ,

(2)

j∈J

where U [I, J] denotes the k × k submatrix of U with rows I and columns J.
n
n
For each k ∈ {1, . . . , n − 1}, let mk (U ) ∈ R(k )×(k ) denote the doubly stochastic
matrix

2
with entries mk (U )I,J := | det U [I, J]| , and let m(U ) := m1 (U ), . . . , mn−1 (U ) be the complete squared-minor vector. By Jacobi’s complementary minor theorem for unitary matrices,
| det U [I, J]|2 = | det U [I c , J c ]|2 , so mn−k (U ) is a fixed coordinate permutation of mk (U ) and
only 1 ≤ k ≤ ⌊n/2⌋ are independent. This motivates the natural nested hierarchy of convex hulls:
Mn ⊆ conv(On ) ⊆ conv(Un ),

(3)

where
Mn := conv{m(Pσ ) : σ ∈ Sn },

On := {m(O) : O ∈ O(n)},

Un := {m(U ) : U ∈ U (n)}.

Notice the immediate implication of (2):
• If m(U ) ∈ Mn , then m(U ) = σ∈Sn λσ m(Pσ ) yields det(A + U BU ∗ ) = σ λσ zσ for all
normal spectra (a, b) simultaneously, with universal eigenvalue-independent weights λσ .
P

P

2


• If m(U ) ∈ conv(On ), then proving (1) for U ∈ U (n) reduces immediately to proving (1)
for real orthogonal matrices O ∈ O(n).
For n ≤ 3, Jacobi complementarity reduces m(U ) entirely to m1 (U ), so the Birkhoff–von
Neumann theorem gives Mn = conv(On ) = conv(Un ) and settles (1) (first proved for n = 3 by
Bebiano, Merikoski, and da Providência [3]). For n = 4, Drury [4] first observed that universal
permutation weights fail for unitary compounds (M4 ⊊ conv(U4 )), and the conjecture itself
resisted proof for over fifty years until Dongzhe (Denzel) Zheng [10] (October 2026 preprint)
resolved n = 4 in two steps: first proving that U4 ⊆ conv(O4 ) (in fact every m(U ) for U ∈ U (4)
is a convex combination of m(O1 ) and m(O2 ) for two real orthogonal matrices, via Gale duality
and linear series on elliptic curves), and second establishing the real orthogonal n = 4 case.
A fundamental open question immediately posed by [10] is whether the orthogonal convex
hull reduction Un ⊆ conv(On ) persists for n ≥ 5, or whether complex unitary phases create
genuinely non-orthogonal squared-minor vectors in higher dimensions. The central result of this
paper answers this question definitively for all n ≥ 6 and maps the polytope hierarchy (3) across
all dimensions (leaving n = 5 as the unique open threshold).

1.1

Statement of Main Results

Definition 1.1 (Tao’s Matrix S6 and the Duad–Syntheme Set Z2 (S6 )). Let ω := e2πi/3 satisfy
ω 2 + ω + 1 = 0. Define the 6 × 6 exponent matrix E = (eij )0≤i,j≤5 ∈ (Z/3Z)6×6 and Tao’s
isolated complex Hadamard matrix S6 ∈ U (6) [7] by
0
0

0

E := 
0

0
0


0
0
1
1
2
2

0
1
0
2
2
1

0
1
2
0
1
2

0
2
2
1
0
1

0
2

1

,
2

1
0


1
(S6 )ij := √ ω eij .
6

(4)

Let P2 := [6]
2 be the 15 unordered pairs (duads) of [6]. Define the zero-minor incidence set
Z2 (S6 ) ⊆ P2 × P2 and linear squared-minor functional FZ2 by


Z2 (S6 ) := (I, J) ∈ P22 : det S6 [I, J] = 0 ,


FZ2 (U ) :=

X

| det U [I, J]|2 .

(5)

(I,J)∈Z2 (S6 )

Directly from (4), |Z2 (S6 )| = 45: each duad I ∈ P2 is incident to exactly 3 pairwise disjoint
duads J1 , J2 , J3 forming a 1-factor (syntheme) F(I) of K6 , and the induced S6 -equivariance on
Z2 (S6 ) realizes Sylvester’s exceptional outer automorphism Φ ∈ Aut(S6 ) \ Inn(S6 ) [5] (compare
the Hadamard construction of Out(S6 ) in Gillespie, Ó Catháin, and Praeger [9]). On the
remaining 180 pairs (I, J) ∈
/ Z2 (S6 ), | det S6 [I, J]|2 = 1/12.
Theorem 1.2 (Unconditional Refutation of Un ⊆ conv(On ) for All n ≥ 6). Let F be any formally
real field (or more generally, any field in which y 2 + y + 1 ̸= 0 for all y ∈ F , such as R or Q).
Then no orthogonal matrix O ∈ O(6, F ) satisfies det O[I, J] = 0 for all 45 pairs (I, J) ∈ Z2 (S6 ).
Consequently:
1. Over R, by compactness of O(6),
min FZ2 (O) > 0 = FZ2 (S6 ),

O∈O(6)

so m2 (S6 ) ∈
/ conv{m2 (O) : O ∈ O(6)}.
2. For every n ≥ 6, the block unitary Un := S6 ⊕ In−6 ∈ U (n) satisfies m(Un ) ∈
/ conv(On ).
Thus conv(On ) ⊊ conv(Un ) for all n ≥ 6, refuting any direct lifting of Zheng’s orthogonal
convex hull reduction [10] to dimensions n ≥ 6.
3


The proof of Theorem 1.2 is completely algebraic and elementary (Section 2). First, supportlevel orthogonality alone forces any O ∈ O(6, F ) vanishing on Z2 (S6 ) to have all 36 entries
nonzero (indeed, even dropping orthogonality and retaining only a permutation transversal leaves
exactly 37 valid binary supports: full support plus the single 36-element orbit of “arrowhead”
supports, each immediately contradicting OOT = I6 ). Second, on full-support matrices, 25 of
the 45 equations of Z2 (S6 ) collapse all 36 normalized entries to powers of a single cross-ratio y
satisfying y 3 = 1, forcing y = 1 over F and hence rank(O) = 1, contradicting orthogonality.
To explain the remarkably rigid extremal behavior of FZ2 on O(6) and S6 , we uncover an
exact representation-theoretic identity via the exceptional double cover Spin(6) ∼
= SU(4).
Theorem 1.3 (Exact Spin(6) ∼
= SU(4) Spectral Projector Identity). Let Z2 ∈ {0, 1}15×15 be the
incidence matrix of Z2 (S6 ) and let π : SU(4) ↠ SO(6) be the canonical double cover acting on
the 6-dimensional real self-dual subspace of Λ2 (C4 ). Then:
1. Z2 is symmetric with exact characteristic polynomial det(λI15 − Z2 ) = λ5 (λ − 3)(λ −
2)5 (λ + 2)4 ; under the standard vertex-incidence S6 -action on duads (v 7→ B T ev where
B ∈ {0, 1}6×15 is the vertex–edge incidence matrix of K6 ), ker(Z2 ) = {B T w : w ∈
P
R6 , v wv = 0} ∼
= 5std .
∼ su(4), the 15 duads correspond bijectively to the 15 non-identity two-qubit
2. Under Λ2 (R6 ) =
Pauli matrices {Hp }14
p=0 , and for every p, the three operators {Hq : (Z2 )pq = 1} pairwise
commute (45/45 commuting pairs), forming a maximal stabilizer triple of the two-qubit
Pauli generalized quadrangle GQ(2, 2) [8].
3. Under C4 ⊗ C4 = Sym2 (C4 ) ⊕ Λ2 (C4 ) ∼
= C10 ⊕ C6 , the Λ2 -sector contribution to FZ2 (π(W ))
is identically constant and equal to 15/8, while the 100 × 100 symmetric-sector operator
Ksym satisfies
5
I100 − 2 Π10 ,
Ksym =
16
where Π10 = ΠT10 = Π210 is an exact rational orthogonal projector of rank 10 with entries
in {0, ± 41 , ± 12 }. Consequently, for every W ∈ SU(4) and O = π(W ) ∈ SO(6) (and for
any O ∈ O− (6), choosing W ∈ SU(4) with π(W ) = diag(−1, 1, 1, 1, 1, 1) O ∈ SO(6), which
leaves m2 (O) unchanged),
FZ2 (O) = 5 − 2 Π10 vec(Sym

2

2
W) F

= 5−2

9
X

|qr (W )|2 ≤ 5,

(6)

r=0

where q0 (W ), . . . , q9 (W ) are explicit 2-to-4-term holomorphic quadratic forms in W (Section 3).
4. Over all 720 permutation matrices Pσ (σ ∈ S6 ), FZ2 (Pσ ) takes only the two values 1 and 5,
with exact multiplicity 360 each (180 even and 180 odd permutations in each value). In
particular, minv∈M6 FZ2 (v) = 1, separating m2 (S6 ) from M6 by exact margin 1.
Theorem 1.4 (Strict Separation Mn ⊊ conv(On ) for All n ≥ 4). The polytope M4 has affine
dimension 13, and every vector v = (m1 , m2 ) ∈ M4 satisfies the 4-term simplicial codimension-1
facet inequality (tight on 13 affinely independent permutations of S4 )
m2 [{0, 3}, {0, 1}] ≤ m1 [2, 2] + m1 [3, 1] + m2 [{0, 2}, {1, 3}].

(7)

The explicit rational special orthogonal matrix
2
2
4 −1

1
−1 −4 2 −2
O4 := 
 ∈ SO(4) ∩ 51 Z4×4
5 −2 2 −1 −4
4 −1 −2 −2




4

(8)


strictly violates (7) by exact margin +14/625 > 0. Via O4 ⊕ In−4 , this certifies Mn ⊊ conv(On )
directly over Q for every n ≥ 4 (sharpening Drury’s non-existence of universal permutation
weights for unitary compounds [4] to an explicit rational orthogonal witness and codimension-1
simplicial facet).
Theorem 1.5 (Exact Universal DFT Permutation Measures for H4 , F4 , F5 , F6 ). Let Fn :=
√1 e2πirc/n
∈ U (n) be the discrete Fourier transform matrix, and H4 := I4 − 12 J4 ∈ O(4)
0≤r,c≤n−1
n
the symmetric real Hadamard matrix. Then m(U ) ∈ Mn simultaneously across all minor orders
k = 1, . . . , n − 1 with explicit sparse probability measures:
1. H4 ∈ M4 : uniform weight 1/8 on the 8 three-cycles of S4 (52 exact equations over Q).
2. F4 ∈ M4 : uniform weight 1/8 on 8 explicit permutations (52 exact equations over Q).
3. F5 ∈ M5 : exact 20-permutation
affine measure on AGL(1,
F5 ) = {x 7→ ax + b mod 5 : a ∈
√
√
×
5− 5
5+ 5
F5 , b ∈ F5 } with weights 100 for a ∈ {1, 4} and 100 for a ∈ {2, 3} (125 exact equations
√
over Q( 5)).
4. F6 ∈ M6 : exact 54-permutation rational measure supported on three orbits of sizes 12, 36,
and 6 under the index-2 coupled dihedral subgroup {(s, a, b) ∈ {±1} × Z6 × Z6 } ⊂ D6 × D6 ,
with per-permutation weights 1/72, 1/48, and 1/72 respectively (661 exact equations over
Q, including all 400 order-3 minors).
Consequently, for U ∈ {H4 , F4 , F5 , F6 } and arbitrary normal spectra (a, b), the Marcus–de Oliveira
conjecture (1) holds with an explicit, universal, eigenvalue-independent convex combination.
Table 1 summarizes the resulting dimensional phase diagram of (3).
Table 1: Dimensional phase diagram of the squared-minor polytope hierarchy Mn ⊆ conv(On ) ⊆
conv(Un ).
n

Hierarchy Status

Witness / Mechanism

Reference

2, 3
4
5
≥6

Mn = conv(On ) = conv(Un )
M4 ⊊ conv(O4 ) = conv(U4 )
M5 ⊊ conv(O5 ) ⊆ conv(U5 ) (open)
Mn ⊊ conv(On ) ⊊ conv(Un )

Birkhoff–von Neumann + Jacobi
O4 ∈ SO(4) (+14/625); Zheng preprint
O4 ⊕ I1 ; F5 ∈ M5 (Haagerup)
Tao S6 ⊕ In−6 , Out(S6 ), FZ2 (S6 ) = 0

Classical
Thm. 1.4, [10]
Thms. 1.4, 1.5; Conj. 6.1
Thms. 1.2, 1.4

2

Proof of Theorem 1.2: Refutation of Un ⊆ conv(On ) for All
n≥6

2.1

Exact Z[ω] Properties of Tao’s S6 and Out(S6 ) Equivariance

Lemma 2.1 (Unitarity and Minor Profile of S6 ). The matrix S6 of (4) is unitary (S6 S6∗ = I6 ).
For I = {i1 , i2 } and J = {j1 , j2 } in P2 ,
0

(

| det S6 [I, J]| =
2

1
12

if ei1 j1 + ei2 j2 ≡ ei1 j2 + ei2 j1
otherwise.

(mod 3),

Exactly 45 pairs (I, J) ∈ P22 lie in Z2 (S6 ) (3 per row I, forming a 1-factor F(I) of K6 ) and 180
lie outside Z2 (S6 ).
Proof. For i ̸= j, the row difference (eik − ejk mod 3)5k=0 takes each residue 0, 1, 2 exactly twice
(as verified directly from (4)), so (S6 S6∗ )ij = 16 (2 + 2ω + 2ω 2 ) = 0, while (S6 S6∗ )ii = 1. For a
√
2 × 2 submatrix, det( 6S6 [I, J]) = ω ei1 j1 +ei2 j2 − ω ei1 j2 +ei2 j1 , whose squared modulus is 0 when
5


the exponents agree modulo 3 and |1 − ω|2 = 3 otherwise; dividing by 62 = 36 gives 0 and
3/36 = 1/12. Direct inspection of the 15 × 15 table (formalized in Lean 4 as tao_S6_unitary,
Z2_card_45, tao_S6_Z2_vanishes, tao_S6_nonZ2_norm_three) confirms the 45/180 split and
that each row I yields a 1-factor of K6 .
Lemma 2.2 (Out(S6 ) Transitivity on Entries). Let τ01 := (0 1) and c6 := (0 1 2 3 4 5) generate S6 ,
and define Φ(τ01 ) := (0 1)(2 3)(4 5) and Φ(c6 ) := (0 3)(2 4 5) (in one-line notation [3, 1, 4, 0, 5, 2]).
Then Φ extends to an outer automorphism of S6 preserving Z2 (S6 ):
(I, J) ∈ Z2 (S6 ) ⇐⇒ σ(I), Φ(σ)(J) ∈ Z2 (S6 )


(∀σ ∈ S6 ).

Moreover, the diagonal action σ · (r, c) := (σ(r), Φ(σ)(c)) of S6 on [6] × [6] is transitive, with
point stabilizer of order 20.
Proof. First, the 15 rows F(I) := {J ∈ P2 : (I, J) ∈ Z2 (S6 )} (I ∈ P2 ) are pairwise distinct
1-factors of K6 , and the column action of S6 on the ordered 15-tuple (F(I))I∈P2 is faithful:
because Z2 is symmetric and each column has weight 3, every edge J ∈ P2 is the unique common
edge of the three 1-factors {F(I) : (I, J) ∈ Z2 (S6 )} (no two distinct edges share all three incident
1-factors, as distinct columns of Z2 are distinct), so any τ ∈ S6 fixing every F(I) fixes every edge
T
J and hence every vertex v = J∋v J. For each σ ∈ S6 , there is a unique Φ(σ) ∈ S6 satisfying
Φ(σ)(F(I)) = F(σ(I)) for all I ∈ P2 , verified exhaustively across all 720 elements of S6 in our
zero-float SymPy audit together with the homomorphism identity Φ(g ◦ σ) = Φ(g) ◦ Φ(σ) on the
generating pair g ∈ {τ01 , c6 } (and directly in Lean 4 on the generators as gens_valid). Since Φ is
a bijection and maps the single transposition τ01 to the triple transposition Φ(τ01 ) = (0 1)(2 3)(4 5)
(different cycle type), Φ ∈ Aut(S6 ) \ Inn(S6 ) represents the nontrivial coset in Out(S6 ) [5, 9].
Transitivity on all 36 cells (r, c) ∈ [6]2 is witnessed explicitly by 36 words of length at most 9 in
these two generators taking (0, 0) to (r, c) (Lean theorem rcWord_hits), and the stabilizer has
order 720/36 = 20.

2.2

Orthogonal Support Rigidity

Let O ∈ O(6, F ) over any field F satisfy det O[I, J] = 0 for all (I, J) ∈ Z2 (S6 ), and define its
binary support matrix Sij := 1Oij ̸=0 ∈ {0, 1}. Orthogonality (OOT = OT O = I6 ) and the 45
vanishing minors immediately impose three purely combinatorial axioms on S:
(S1) Every row and every column of S contains at least one 1 (since

P
2
2
k Oik = 1 =
k Oki ̸= 0).

P

(S2) No two distinct rows (nor two distinct columns) of S overlap in exactly one position: if
P
r1 ̸= r2 and Sr1 c = Sr2 c = 1, then k Or1 k Or2 k = 0 forces a second column c′ ̸= c with
Sr1 c′ = Sr2 c′ = 1 (and dually for columns).
(S3) For every ((i1 , i2 ), (j1 , j2 )) ∈ Z2 (S6 ), Oi1 j1 Oi2 j2 = Oi1 j2 Oi2 j1 implies the Boolean biconditional
(Si1 j1 ∧ Si2 j2 ) ⇐⇒ (Si1 j2 ∧ Si2 j1 ).
Lemma 2.3 (Orthogonal Support Rigidity). The unique binary matrix S ∈ {0, 1}6×6 satisfying
(S1)–(S3) is the all-ones matrix S = J6 .
Proof. Suppose for contradiction that Src = 0 for some (r, c) ∈ [6]2 . By Lemma 2.2, pulling
back S along a generator word (σ, Φ(σ)) with σ(0) = r and Φ(σ)(0) = c preserves all three
′ = 0. Unit propagation on (S1)–(S3)
axioms (S1)–(S3) and produces a support matrix S ′ with S00
′
starting from S00 = 0 closes in a finite proof-carrying DPLL refutation tree of 264 leaves and
maximum branch depth 36 (2,472 elementary propagation/contradiction steps), with every leaf
terminating in a direct violation of (S1), (S2), or (S3). The complete refutation certificate
and a structural soundness proof of its verifier are formally machine-checked in Lean 4.36.0
(MarcusOliveira.orth_support_must_be_full, using pure kernel decide with zero sorry and
zero native_decide).
6


Remark 2.4 (Classification of All 37 Invertible Supports). If one drops (S2) and requires only
(S3) plus the existence of a permutation transversal (necessary for det A ̸= 0 in GL6 (F )), an
exhaustive backtracking enumeration (archived in scripts/exploratory_probes.py) reveals
exactly 37 solutions: the full support J6 plus the single 36-element (σ, Φ(σ))-orbit of arrowhead
supports A(r,c) consisting of full row r, full column c, and the unique 5 × 5 permutation matrix πr,c
outside (r, c) determined by matching each 1-factor F({r, i}) to the unique pair containing c. For
instance, A(0,0) has ones on row 0, column 0, and the diagonal (i, i) (1 ≤ i ≤ 5), which is indeed
realizable in GL6 (R) (e.g., determinant −4 ̸= 0 with all entries 1 on the support!). However,
for every arrowhead support A(r,c) , any two rows i1 =
̸ i2 distinct from r overlap exclusively
in column c, giving ⟨Oi1 ,· , Oi2 ,· ⟩ = Oi1 c Oi2 c =
̸ 0 and immediately violating (S2). This explains
conceptually why orthogonality is strictly necessary for Theorem 1.2.

2.3

Cyclotomic Rigidity on Full-Support Matrices and Completion of Proof

Lemma 2.5 (Cyclotomic Rigidity). Let F be any field in which y 2 + y + 1 ̸= 0 for all y ∈ F . If
A ∈ M6 (F ) has all 36 entries nonzero and satisfies det A[I, J] = 0 for all (I, J) ∈ Z2 (S6 ), then
rank(A) = 1: specifically, A00 Aij = Ai0 A0j for all 0 ≤ i, j ≤ 5.
Proof. Define the diagonally normalized matrix Bij := (A00 Aij )/(Ai0 A0j ) ∈ F × . Then B0j =
Bi0 = 1 for all i, j, and B inherits all 45 vanishing 2 × 2 minors of Z2 (S6 ): Bi1 j1 Bi2 j2 = Bi1 j2 Bi2 j1 .
Set x := B12 ̸= 0, y := B14 ̸= 0, and u := B21 ̸= 0. We read off 25 equations in Z2 (S6 )
sequentially:
• From I = (0, 1) with J ∈ {(0, 1), (2, 3), (4, 5)}: B11 = 1, B13 = x, B15 = y.
• From I = (0, 2) with J ∈ {(0, 2), (1, 5), (3, 4)}: B22 = 1, B25 = u, B24 = B23 .
• From I = (1, 2) with J = (0, 4): B24 = y (hence B23 = y); with J = (1, 3): 1·B23 = B13 B21 ,
so y = xu.
• From I = (0, 3) with J ∈ {(0, 3), (1, 4), (2, 5)}: B33 = 1, B34 = B31 , B35 = B32 .
• From I = (1, 3) with J = (0, 5): B35 = B15 = y (hence B32 = y); with J = (1, 2):
1 · B32 = xB31 , so xB31 = y = xu, whence B31 = u and B34 = u.
• From I = (2, 3) with J = (2, 4): B22 B34 = B24 B32 , giving u = y 2 .
• From I = (0, 4) with J ∈ {(0, 4), (1, 2), (3, 5)}: B44 = 1, B42 = B41 , B45 = B43 .
• From I = (1, 4) with J = (0, 3): B43 = B13 = x (hence B45 = x).
• From I = (2, 4) with J = (0, 5): B45 = B25 , hence x = u.
Combining y = xu, x = u, and u = y 2 yields y = y 4 , and since y ̸= 0,
0 = y 3 − 1 = (y − 1)(y 2 + y + 1).
By hypothesis y 2 + y + 1 ̸= 0 in F , forcing y = 1, hence u = x = 1. Returning to I = (1, 4), J =
(2, 4) gives x · 1 = yB42 =⇒ B42 = B41 = 1. Finally, row 5 follows from I = (0, 5) with
J ∈ {(0, 5), (1, 3), (2, 4)} (B55 = 1, B53 = B51 , B54 = B52 ), I = (1, 5), J = (0, 2) (B52 = x = 1,
hence B54 = 1), and I = (1, 5), J = (1, 4) (B54 = yB51 =⇒ B51 = B53 = 1). Thus Bij = 1 for
all 0 ≤ i, j ≤ 5, i.e., A00 Aij = Ai0 A0j .
Proof of Theorem 1.2. Suppose O ∈ O(6, F ) vanishes on all 45 pairs of Z2 (S6 ). By Lemma 2.3,
Oij ̸= 0 for all i, j. By Lemma 2.5, O00 Oij = Oi0 O0j for all i, j. Multiplying the orthogonality
P
relation 5k=0 O0k O1k = 0 by O00 gives
0 =

5
X

O0k (O00 O1k ) = O10

k=0

5
X
k=0

7

2
O0k
= O10 · 1 = O10 ,


contradicting O10 ̸= 0. (This entire argument is formalized over an abstract FormallyRealField
in Lean 4 as no_orthogonal_vanishes_on_Z2.)
Over F = R, the continuous function FZ2 : O(6) → R≥0 never vanishes on the compact group
O(6), hence attains a strictly positive minimum µ6 := minO∈O(6) FZ2 (O) > 0. By linearity, every
v ∈ conv{m2 (O) : O ∈ O(6)} satisfies ⟨Z2 , v⟩ ≥ µ6 > 0 = FZ2 (S6 ), proving part (1).
P
For part (2), let n ≥ 6 and Un := S6 ⊕ In−6 ∈ U (n). Suppose m(Un ) = M
r=1 λr m(Or )
P
with λr > 0,
λr = 1, and Or ∈ O(n). Every off-block entry (i, j) with (i < 6 ≤ j) or
(j < 6 ≤ i) satisfies m1 (Un )ij = 0; by nonnegativity of m1 (Or )ij = (Or )2ij , every Or must also be
(6)

(n−6)

(6)

block-diagonal: Or = Or ⊕ Or
with Or ∈ O(6). Restricting m2 to subsets I, J ⊆ {0, . . . , 5}
PM
(6)
yields m2 (S6 ) = r=1 λr m2 (Or ) ∈ conv{m2 (O) : O ∈ O(6)}, contradicting part (1).

3

Proof of Theorem 1.3: Exact Spin(6) ∼
= SU(4) Spectral Projector
Identity

We now unveil the representation-theoretic structure of FZ2 on O(6). First note that multiplying
row 0 of any O ∈ O− (6) by −1 produces O′ ∈ SO(6) with identical squared minors m2 (O′ ) =
m2 (O), so FZ2 (O(6)) = FZ2 (SO(6)).

3.1

Two-Qubit Pauli Realization of Λ2 (R6 ) ∼
= su(4)

Equip Λ2 (C4 ) with the Hodge-star reality condition (⋆B)ab = 12 c,d εabcd Bcd , whose fixed space
is 6-dimensional over R with orthonormal basis B0 , . . . , B5 ( 12 Tr(Bj∗ Bk ) = δjk ):
P

B0 = √12 (E01 + E23 ),

B1 = √i2 (E01 − E23 ),

B2 = √12 (E02 − E13 ),

B3 = √i2 (E02 + E13 ),

B4 = √12 (E03 + E12 ),

B5 = √i2 (E03 − E12 ),

where Eab := ea eTb − eb eTa . The canonical double cover π : SU(4) ↠ SO(6) is given by π(W )jk =
1
∗
T
6 ∼
2
2 Tr(Bj W Bk W ). Its induced action on the 15-dimensional exterior square Λ (R ) = su(4) is
realized on the 15 Hermitian involutions
H(a,b) := i Ba∗ Bb − Bb∗ Ba


(0 ≤ a < b ≤ 5),

satisfying Hp∗ = Hp , Hp2 = I4 , Tr(Hp ) = 0, and HpT = εp Hp with εp ∈ {±1}. Since
(W Ba W T )∗ (W Bb W T ) = W Ba∗ Bb W T , the exterior-square action sends Hq 7→ W Hq W T , yielding
the exact matrix entries
C2 (π(W ))pq =


1
1
εp εq
Tr Hp W Hq W T = Tr (Hp W Hq W T )T =
Tr Hp W Hq W ∗ ,
4
4
4

1
so C2 (π(W ))2pq = 16
Tr(Hp W Hq W ∗ )2 identically (verified in exact rational arithmetic over Q(i)
on a non-diagonal W ∈ SU(4) in verify_zero_float.py). Explicitly, the 15 operators Hp are
signed two-qubit Pauli tensor products ±σα ⊗ σβ :

(0, 1) 7→ −ZI,
(1, 2) 7→ +XX,
(2, 4) 7→ −IY ,

(0, 2) 7→ −Y X,
(1, 3) 7→ +XY ,
(2, 5) 7→ +ZX,

(0, 3) 7→ −Y Y ,
(1, 4) 7→ −XZ,
(3, 4) 7→ +IX,

(0, 4) 7→ +Y Z,
(1, 5) 7→ −Y I,
(3, 5) 7→ +ZY ,

(0, 5) 7→ −XI,
(2, 3) 7→ −IZ,
(4, 5) 7→ −ZZ.

Inspecting each row p of Z2 (S6 ), all three Pauli operators {Hq : (Z2 )pq = 1} pairwise commute
(45/45 commuting pairs, Lean theorem pauli_45_commute and exact SymPy verification),
confirming that the duad–syntheme graph Z2 (S6 ) is precisely the point–line duality of the
two-qubit Pauli generalized quadrangle GQ(2, 2).

8


3.2

The Sym2 (C4 ) ⊕ Λ2 (C4 ) Splitting and Rank-10 Projector Π10

Proof of Theorem 1.3. Part (1): Symmetry Z2 = Z2T and the minimal polynomial Z24 − 3Z23 −
4Z22 + 12Z2 = 0 are verified directly over Z (Lean theorems Z2_symmetric, Z2_minpoly_zero),
while the full characteristic polynomial λ5 (λ − 3)(λ − 2)5 (λ + 2)4 is certified over Z[λ] in SymPy.
P
For each vertex v ∈ [6], every 1-factor F(I) covers v in exactly one edge, so q:v∈Jq (Z2 )pq = 1
P
for all p (Lean theorem Z2_annihilates_5std); hence Z2 B T w = ( v wv )115 = 0 for every
T
⊥
w ⊥ 16 . Moreover, BB T = 5I6 + J6 has eigenvalue 5 ̸= 0 on 1⊥
6 , so B is injective on 16 and
T
dim{B w : w ⊥ 16 } = 5 = dim ker(Z2 ) (from the characteristic polynomial), proving equality
ker(Z2 ) = 5std .
Part (2) follows from the explicit Pauli identification above.
Part (3): For any W ∈ SU(4), using Tr(X)2 = Tr(X ⊗ X),
FZ2 (π(W )) =


1 X
Tr (Hp ⊗ Hp )(W ⊗ W )(Hq ⊗ Hq )(W ∗ ⊗ W ∗ ) .
16 (p,q)∈Z
2

Since every Hp ⊗ Hp commutes with the tensor swap on C4 ⊗ C4 , both Hp ⊗ Hp and W ⊗ W
∼ C10 ⊕ C6 :
block-diagonalize cleanly across C4 ⊗ C4 = Sym2 (C4 ) ⊕ Λ2 (C4 ) =
Hp ⊗ Hp = A(10)
⊕ A(6)
p
p ,

W ⊗ W = V10 ⊕ V6 ,

where V10 = Sym2 (W ) ∈ U (10) and V6 = π(W ) ∈ SO(6). In the orthonormal basis {B0 , . . . , B5 }
(6)
of Λ2 (C4 ), each Ap for p = (a, b) is diagonal with +1 on {a, b} and −1 on {a, b}c (trace −2).
Because the three duads q ∈ Z2 (p) partition [6], each coordinate appears in exactly one of
P
(6)
the three duads, giving the exact identity q∈Z2 (p) Aq = (+1 − 1 − 1)I6 = −I6 for every p.
Therefore, the Λ2 -sector collapses to a constant independent of W :
F (6) (π(W )) =

14
14
1 X
1 X
15
∗
Tr A(6)
V
(−I
)V
=
−
(−2) =
.
6
6 6
p
16 p=0
16 p=0
8

On the 10-dimensional symmetric sector, ordering the orthonormal basis of Sym2 (C4 ) by the 10
unordered pairs S = {(0, 0), (1, 1), (2, 2), (3, 3), (0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3)} and using
column-major vectorization vec(V10 ) ∈ C100 (∥ vec(V10 )∥22 = 10) gives
F (10) (W ) = vec(V10 ), Ksym vec(V10 ) ,

Ksym :=

T
1 X
A(10)
⊗ A(10)
q
p .
16 (p,q)∈Z
2

(10)

(Note that because Z2 = Z2T and each Ap is real symmetric, Ksym defines the same quadratic
form under both column-major and row-major vectorization.) Exact rational matrix algebra
5
in SymPy certifies that Π10 := 32
I100 − 12 Ksym has entries strictly in {0, ± 41 , ± 12 } and sat5
T
2
isfies Π10 = Π10 , Π10 = Π10 , and Tr(Π10 ) = 10. Hence Ksym = 16
I100 − 2Π10 (spectrum
(10)
(90)
{−27/16 , +5/16 }, trace 45/4), and
FZ2 (π(W )) =

15
5
2
2
+
· 10 − 2 Π10 vec(V10 ) F = 5 − 2 Π10 vec(Sym2 W ) F ≤ 5.
8
16

Moreover, Π10 = 9r=0 ur uTr decomposes explicitly into 10 sparse orthonormal eigenmodes
ur ∈ R10×10 (indexed by S × S, with Eα,β the (α, β) matrix unit):
P

u0 = 21 E(0,0),(0,2) + E(1,1),(0,2) + E(2,2),(1,3) + E(3,3),(1,3) ,


u1 = 12 E(0,0),(0,3) − E(1,1),(0,3) − E(2,2),(1,2) + E(3,3),(1,2) ,


u2 = 12 E(0,0),(1,2) − E(1,1),(1,2) − E(2,2),(0,3) + E(3,3),(0,3) ,


u3 = 12 E(0,0),(1,3) + E(1,1),(1,3) + E(2,2),(0,2) + E(3,3),(0,2) ,


u4 = √12 E(0,1),(0,1) − E(2,3),(2,3) ,

u5 = √12 E(0,1),(2,3) − E(2,3),(0,1) ,


9


!

A B
and u6+k =
(k = 0, 1, 2, 3). Writing W =
in 2 × 2 blocks, exact symbolic
C D
√
TU
T
expansion in Q( 2)[Wij ] (verify_zero_float.py) confirms U10
10 = I10 , U10 U10 = Π10 , and
2
qr (W ) := ⟨ur , Sym W ⟩F :
√
2 q0 (W ) = W00 W02 + W10 W12 + W21 W23 + W31 W33 ,
√
2 q1 (W ) = W00 W03 − W10 W13 − W21 W22 + W31 W32 ,
√
2 q2 (W ) = W01 W02 − W11 W12 − W20 W23 + W30 W33 ,
√
2 q3 (W ) = W01 W03 + W11 W13 + W20 W22 + W30 W32 ,
√
√
2 q4 (W ) = perm(A) − perm(D),
2 q5 (W ) = perm(B) − perm(C),
uTk

with q6+k (W ) = qk (W T ) (k = 0, 1, 2, 3), establishing (6) identically for all W ∈ SU(4). At
W =√
I4 we have q(I4 ) = 0 (FZ2 (I6 ) = 5), while at Wmin = diag(eiπ/4 , eiπ/4 , e−iπ/4 , e−iπ/4 ) only
q4 = 2 i is nonzero, giving ∥q(Wmin )∥2 = 2 and FZ2 (π(Wmin )) = 1.
Part (4): Exhaustive exact evaluation over all 720 permutations σ ∈ S6 (Lean theorem
FZ2_perm_spectrum and SymPy audit) confirms FZ2 (Pσ ) ∈ {1, 5} with 360 permutations at
each value (180 even, 180 odd).
Remark 3.1 (Why minO(6) FZ2 (O) = 1 Uses Sym2 (SU(4)) Specifically). Over arbitrary uni2
taries V ∈ U
√(10), ∥Π10 vec(V )∥F easily exceeds 2: indeed, the explicit Treal orthogonal matrix V0 := 2(u0 + u1 + u6 + u7 + u4 ) ∈ O(10) ⊂ U (10) satisfies V0 V0 = I10 and lies
entirely in Im(Π10 ), attaining the global U (10) maximum ∥Π10 vec(V0 )∥2F = 10 (checked in
scripts/exploratory_probes.py). Yet across exploratory numerical Cayley/Riemannian descents on O(6) and U (4) (unarchived preliminary searches), no point below FZ2 = 1 was observed.
iπ/4 , eiπ/4 , e−iπ/4 , e−iπ/4 ) (where F (π(W
At the point Wmin = diag(e
min )) = 1), along X = t ZI
Z2
√
it
ZI
one has q4 (Wmin e
) = 2 i cos(2t) and FZ2 = 5 − 4 cos2 (2t) = 1 + 16t2 + O(t4 ) (second derivative +32), and across the 15 Hermitian Pauli generators {σα ⊗ σβ } \ {II} of isu(4) the Hessian of
FZ2 (π(Wmin eiX )) has exact signature (0(10) , +32(5) ) (strictly positive on {ZI, IX, IY, ZX, ZY }
and flat along the remaining 10 Pauli directions), motivating Conjecture 6.2.

4

Proof of Theorem 1.4: Strict Separation Mn ⊊ conv(On ) for
All n ≥ 4

Proof of Theorem 1.4. To prove (7) on M4 , it suffices to check all extreme points Pσ (σ ∈ S4 ).
Suppose the left-hand side is 1, i.e., σ({0, 3}) = {0, 1}.
• If σ(3) = 1, then m1 (Pσ )[3, 1] = 1, so the right-hand side is at least 1.
• Otherwise σ(3) = 0 and σ(0) = 1, forcing σ(2) ∈ {2, 3}. If σ(2) = 2, then m1 (Pσ )[2, 2] = 1;
if σ(2) = 3, then σ({0, 2}) = {1, 3} so m2 (Pσ )[{0, 2}, {1, 3}] = 1.
Thus the right-hand side is always at least 1, proving (7) on M4 (Lean: M4_four_term_facet).
Exact rational linear algebra over Q (verify_zero_float.py) further computes that the 24
vertices {m(Pσ ) : σ ∈ S4 } have homogeneous rank 14 (so dim(M4 ) = 13) while the 13 tight
permutations achieving equality in (7) have homogeneous rank 13 (affine dimension 12), proving
that (7) defines a genuine simplicial codimension-1 facet of M4 .
Now consider M4 := 5 O4 from (8). Direct integer multiplication gives M4 M4T = M4T M4 =
25 I4 and det M4 = 625 (Lean theorems O4_rat_orthogonal, O4_rat_det), so O4 ∈ SO(4).
Evaluating (7) on O4 :
det O4 [{0, 3}, {0, 1}] =

2(−1) − 2(4)
10
2(−4) − (−1)(2)
6
= − , det O4 [{0, 2}, {1, 3}] =
=− ,
25
25
25
25
10


while (O4 )2,2 = −1/5 and (O4 )3,1 = −1/5. Hence
m2 (O4 )[{0, 3}, {0, 1}] − m1 (O4 )[2, 2] − m1 (O4 )[3, 1] − m2 (O4 )[{0, 2}, {1, 3}]
100 − 25 − 25 − 36
14
=
=
> 0
625
625
(Lean theorem O4_rat_violates_M4_facet). For any n ≥ 4, embedding O4 ⊕ In−4 ∈ SO(n)
and repeating the off-block m1 -vanishing argument from Theorem 1.2 forces any permutation
decomposition to restrict to S4 on {0, 1, 2, 3}, yielding Mn ⊊ conv(On ).

5

Proof of Theorem 1.5: Universal DFT Permutation Measures

Proof of Theorem 1.5. By Jacobi complementarity, checking mk (U ) = σ λσ mk (Pσ ) for all
1 ≤ k ≤ ⌊n/2⌋ implies equality for all k = 1, . . . , n − 1.
(1) H4 = I4 − 12 J4 ∈ M4 : Every 2 × 2 minor of H4 has squared modulus 0 when I = J or
I = J c , and 1/4 on the remaining 24 pairs. Averaging uniformly with weight 1/8 over the 8
three-cycles of S4 assigns 1/4 to every entry (i, j) (each three-cycle has one fixed point, and each
i is fixed by 2 three-cycles; each i ̸= j appears in 2 three-cycles) and maps each duad I uniformly
to the 4 duads other than I and I c (Lean theorem H4_in_M4_exact).
(2) F4 ∈ M4 : Let SF4 ⊂ S4 be the 8 permutations (in one-line notation)
P

[0, 2, 1, 3], [0, 3, 1, 2], [1, 0, 2, 3], [1, 3, 2, 0], [2, 0, 3, 1], [2, 1, 3, 0], [3, 1, 0, 2], [3, 2, 0, 1].
Each entry (i, j) occurs in 2 of these 8 permutations (weight 2/8 = 1/4 = |(F4 )ij |2 ). For k = 2,
exact Gaussian-integer computation confirms | det F4 [I, J]|2 = 18 #{σ ∈ SF4 : σ(I) = J} across
all 36 pairs (Lean theorem F4_in_M4_exact).
(3) F5 ∈ M5 : For σa,b (x) := ax + b (mod 5) in AGL(1, F5 ) (20 permutations), split into
G1 := {a√∈ {1, 4}} (10 permutations)√ and G2 := {a ∈ {2, 3}} (10 permutations), with weights
5
5+ 5
w1 := 5−
100 > 0 on G1 and w2 := 100 > 0 on G2 . Clearly 10w1 + 10w2 = 1. For k = 1, each
(i, j) is hit by 2 permutations in G1 and 2 in G2 , giving 2w1 + 2w2 = 1/5 = |(F5 )ij |2 . For k = 2,
∼
write δ(I) := i2 − i1 ∈√ F×
5 /{±1} = {1, 2}. Every σ ∈ G1 preserves δ, hitting each compatible
5− 5
(I, J) twice (2w1 = 50 ), while every σ ∈ G2 swaps the two classes, hitting each swapped (I, J)
√

twice (2w2 = 5+50 5 ). On the other hand,
4
π δ(I)δ(J)
| det F5 [I, J]| =
sin2
25
5
2


(

=

√
5− 5
50
√
5+ 5
50

if δ(I) = δ(J),
if δ(I) ̸= δ(J),

(using δ(I)δ(J)
≡ ±1 (mod 5) ⇐⇒ δ(I) = δ(J)), matching all 125 equations identically
√
over Q( 5) (Lean theorem F5_in_M5_exact,
and independently verified directly from the 5-th
√
cyclotomic field Q[ζ5 ]/(Φ5 (ζ5 )) via 5 = 2(ζ5 + ζ54 ) + 1 in verify_zero_float.py).
(4) F6 ∈ M6 : The coupled dihedral action (s, a, b) ∈ {±1} × Z6 × Z6 acts on S6 by
x 7→ s σ(sx + a) + b (mod 6), leaving m(F6 ) invariant. Consider the three orbits O1 , O2 , O3
generated by
σ1 = [0, 1, 4, 5, 2, 3] (|O1 | = 12),

σ2 = [0, 2, 4, 1, 5, 3] (|O2 | = 36),

σ3 = [0, 5, 4, 3, 2, 1] (|O3 | = 6).
Assigning weights 1/72 on O1 , 1/48 on O2 , and 1/72 on O3 gives total mass 12/72+36/48+6/72 =
1/6 + 3/4 + 1/12 = 1. Representing eiπ/3 = 1 + ω ∈ Z[ω], exact integer arithmetic verifies all
36 + 225 + 400 = 661 equations for k = 1, 2, 3 simultaneously (Lean theorem F6_in_M6_exact
and zero-float SymPy audit).

11


6

Computational Landscape, Open Conjectures, and Verification
Audit

Our exploratory floating-point probes (provided in scripts/exploratory_probes.py and
strictly separated from our exact proofs and zero-float audit) reveal three sharp open problems
alongside an important sanity check on the Marcus–de Oliveira conjecture itself:
• Sanity Check on MOC for Tao’s S6 : Across 150 pairs of normal spectra (a, b)
(Gaussian, unit-circle, and perturbed cube roots of unity), the linear-program distance
from det(diag(a) + S6 diag(b)S6∗ ) to conv{zσ } vanished identically to floating-point precision (max_escape = 0.000e+00 in scripts/exploratory_probes.py). Thus, while Theorem 1.2 proves rigorously that any resolution of MOC in dimension n ≥ 6 must go beyond
eigenvalue-independent orthogonal convex hull mixtures, these exploratory tests give no
indication that S6 violates MOC itself.
• Dimension n = 5 Threshold: By Haagerup’s classification [6], F5 is the unique 5 × 5
complex Hadamard matrix up to equivalence, and Theorem 1.5 proves F5 ∈ M5 ⊂ conv(O5 ).
Unarchived preliminary cutting-plane tests on structured and random U (5) matrices
observed no violation of U5 ⊆ conv(O5 ), sharpening the open threshold question:
Conjecture 6.1 (Dimension-5 Orthogonal Hull Threshold). The inclusion U5 ⊆ conv(O5 ) holds,
making n = 6 (the unique dimension possessing Out(S6 ) and the first dimension with an isolated
non-Fourier complex Hadamard matrix) the exact breakdown threshold of orthogonal convex hull
lifting.
Conjecture 6.2 (Exact Orthogonal Floor of FZ2 ). For every O ∈ O(6), FZ2 (O) ≥ 1; equivalently,
2
for every W ∈ U (4), Π10 vec(Sym2 W ) F ≤ 2.
Conjecture 6.3 (Universal DFT Polytope Conjecture). For every integer n ≥ 1, the discrete
Fourier transform matrix satisfies m(Fn ) ∈ Mn simultaneously across all minor orders k =
1, . . . , n − 1. (Beyond our exact proofs for n ≤ 6, an exploratory floating-point HiGHS linear
program in scripts/exploratory_probes.py finds a feasible numerical weight vector for m(F7 )
across all 1,715 equations k = 1, 2, 3 with max residual 5.80 × 10−14 and support size 429.)

6.1

Machine-Checked Lean 4.36.0 and Zero-Float SymPy Verification

All artifacts are released under the MIT license at https://github.com/lluiseriksson/
marcus-oliveira-squared-minor-polytopes. Table 2 maps the exact 21 audited Lean 4.36.0
theorems (-DwarningAsError=true, zero sorry, zero native_decide, standard core axioms
only: [], [propext], or [propext, Classical.choice, Quot.sound]; the abstract formally
real field in Theorem 1.2 is formalized via a self-contained Mathlib-free FormallyRealField typeclass encoding commutative field axioms plus a2 + b2 = 0 =⇒ a = b = 0) and the AST-audited
zero-float SymPy suite (6/6 pytest passed). Topological compactness of O(6), explicit linear
separation by FZ2 , and block-diagonal lifting (n ≥ 6, n ≥ 4) are proved analytically in Sections 2
and 4; exploratory probes (including the 37-support enumeration, V0 ∈ O(10) witness, 150-trial
MOC LP check, Wmin Hessian, and F7 LP) are isolated in scripts/exploratory_probes.py.
AI Assistance and Licensing Disclosure. This research was directed by Lluis Eriksson with
computational exploration, algebraic simplification, Lean 4 formalization, and manuscript drafting
assisted by Google Antigravity. All finite algebraic and combinatorial cores are independently
machine-checked by the standalone Lean 4.36.0 proof kernel and the AST-audited zero-float
SymPy suite; analytic steps (compactness, linear separation, and block-diagonal lifting) are
proved in Sections 2 and 4. The manuscript is licensed under CC-BY-4.0 and all code/Lean
artifacts under the MIT License.
12


Table 2: Exact audit of formally verified Lean 4.36.0 theorems (MarcusOliveira) and zero-float
SymPy tests.
Lean 4 Theorem / Suite

Certified Mathematical Statement

Axioms / Status

tao_S6_unitary, Z2_card_45
tao_S6_Z2_vanishes,
tao_S6_nonZ2_norm_three
FZ2_perm_spectrum
orth_support_must_be_full
cyclotomic_rigidity_full_support,
rank_one_not_orthogonal
no_orthogonal_vanishes_on_Z2
M4_four_term_facet, O4_rat_orthogonal,
O4_rat_det, O4_rat_violates_M4_facet
H4_in_M4_exact, F4_in_M4_exact,
F5_in_M5_exact, F6_in_M6_exact
Z2_symmetric, Z2_minpoly_zero,
Z2_annihilates_5std, pauli_45_commute
tests/test_marcus_oliveira.py

S6 S6∗ = I6 over Z[ω]; |Z2 (S6 )| = 45
| det S6 [I, J]|2 = 0 on Z2 , 1/12 on Z2c

None ([])
Core only

∀σ ∈ S6 , FZ2 (Pσ ) ∈ {1, 5} (360/360)
Orthogonality + Z2 support law =⇒ S = J6
Full support + Z2 =⇒ rank(A) = 1
(contradiction)
Thm. 1.2: ∄O ∈ O(6, F ) vanishing on Z2
Thm. 1.4: O4 ∈ SO(4) violates M4 by +14/625

None ([])
Core only
[propext]

Thm. 1.5: all 52, 52, 125, 661 eqs. (F5 Q[ζ5 ] in
SymPy)
Thm. 1.3: Z2 minpoly, 5std ⊆ ker(Z2 ), 45/45
Paulis
T
AST 0-float/0-/ audit + charpoly + Π10 = U10 U10
+ Out(S6 ) + facet rank

Core only

Core only
Core / []

Core only
6/6 pytest PASS

References
[1] M. Marcus, Derivations, Plücker relations, and the numerical range, Indiana Univ. Math. J.
22 (1973), 1137–1149.
[2] G. N. de Oliveira, Research problem: Normal matrices, Linear and Multilinear Algebra 12
(1982), 153–154.
[3] N. Bebiano, J. K. Merikoski, and J. da Providência, On a conjecture of G. N. de Oliveira
on determinants, Linear and Multilinear Algebra 20 (1987), 167–170.
[4] S. W. Drury, A counterexample to a question of Merikoski and Virtanen on the compounds
of unitary matrices, Linear Algebra Appl. 168 (1992), 251–257.
[5] J. J. Sylvester, Elementary researches in the analysis of combinatorial aggregation, Philos.
Mag. 24 (1844), 285–296.
[6] U. Haagerup, Orthogonal maximal abelian ∗-subalgebras of the n × n matrices and cyclic
n-roots, in Operator Algebras and Quantum Field Theory (Rome, 1996), Int. Press, 1997,
pp. 296–322.
[7] T. Tao, Fuglede’s conjecture is false in 5 and higher dimensions, Math. Res. Lett. 11 (2004),
251–258.
[8] M. Saniga and M. Planat, Multiple qubits as symplectic polar spaces of order two, Adv. Stud.
Theor. Phys. 1 (2007), 1–4.
[9] N. I. Gillespie, P. Ó Catháin, and C. E. Praeger, Construction of the outer automorphism of S6
via a complex Hadamard matrix, Math. Comput. Sci. 12 (2018), 453–458 (arXiv:1805.01273).
[10] D. Zheng, The Marcus–de Oliveira conjecture for n = 4, Preprint (October 2026, ResearchGate).

13
