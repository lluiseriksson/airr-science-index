# The smallest limit point of the norms of idempotent Schur multipliers is 4/pi

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/](https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/ARR-2026-1YRXXBV6FP8XQS2K-v1.pdf](https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/ARR-2026-1YRXXBV6FP8XQS2K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1YRXXBV6FP8XQS2K` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional analysis, Operator theory, Combinatorics
- **Keywords:** idempotent Schur multiplier, Schur multiplier norm, Levene question, limit points, bipartite graph, Ramsey lemma, Haagerup factorization, exact rational certificate, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.38/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261yrxxbv6fp8xqs2k.v1](https://n2t.net/ark:/77985/a1arr20261yrxxbv6fp8xqs2k.v1)

## How to Cite

> Lluis Eriksson (2026). The smallest limit point of the norms of idempotent Schur multipliers is 4/pi. AIRR.SCIENCE, ARR-2026-1YRXXBV6FP8XQS2K (v1). https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/

```bibtex
@article{arr_2026_1yrxxbv6fp8xqs2k,
  author  = {Lluis Eriksson},
  title   = {{The smallest limit point of the norms of idempotent Schur multipliers is 4/pi}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1YRXXBV6FP8XQS2K (v1)},
  url     = {https://airr.science/papers/ARR-2026-1YRXXBV6FP8XQS2K/},
}
```

## Abstract

Let N be the set of norms of the idempotent Schur multipliers on B(l^2), that is, of the Schur multipliers whose symbol is a 0/1 matrix. Livshits showed that N has a gap above 1, and Levene showed that N intersect [0, eta_6] consists of seven explicit numbers, where eta_6 is approximately 1.231. Levene asked whether the infimum of the limit points of N is 4/pi (Question 4.8 of his 2014 paper, repeated as Question 6.3 in 2026). We answer this question in the affirmative. In fact, for every L < 4/pi the set N intersect [0, L] is finite, so N intersect [0, 4/pi) is a strictly increasing sequence converging to 4/pi. The proof combines three exact lower bounds, ||J_3 - I_3||_S = 4/3, ||T_4||_S > 1.304 for the 4x4 half graph and ||[1; I_7]||_S >= sqrt(7)/2 for a spider, with a Ramsey lemma for 0/1 matrices with distinct rows and with Levene's formula for the norms of paths. Together these force a connected twin free pattern of norm at most L to have bounded degree and bounded diameter. The certificates are checked in exact rational arithmetic and in Lean 4.

## Full Text

AIRR.SCIENCE · ARR-2026-1YRXXBV6FP8XQS2K v1 [Mathematics] 13 Dec 2026

THE SMALLEST LIMIT POINT OF THE NORMS OF IDEMPOTENT
SCHUR MULTIPLIERS IS 4/π
LLUIS ERIKSSON
Abstract. Let N be the set of norms of the idempotent Schur multipliers on B(ℓ2 ), that is, of
the Schur multipliers whose symbol is a 0/1 matrix. Livshits showed that N has a gap above 1,
and Levene showed that N ∩ [0, η6 ] consists of seven explicit numbers, where η6 ≈ 1.231. Levene
asked whether the infimum of the limit points of N is 4/π (Question 4.8 of his 2014 paper,
repeated as Question 6.3 in 2026). We answer this question in the affirmative. In fact, for every
L < 4/π the set N ∩ [0, L] is finite, so N ∩ [0, 4/π) is a strictly increasing sequence converging
to 4/π. The proof combines three exact
lower bounds, ∥J3 − I3 ∥S = 4/3, ∥T4 ∥S > 1.304 for the
√
4 × 4 half graph and ∥[1; I7 ]∥S ≥ 7/2 for a spider, with a Ramsey lemma for 0/1 matrices
with distinct rows and with Levene’s formula for the norms of paths. Together these force a
connected twin-free pattern of norm at most L to have bounded degree and bounded diameter.
The certificates are checked in exact rational arithmetic and in Lean 4.

1. Introduction
For index sets I, J and a matrix B = [bij ], the Schur norm of B is
∥B∥S = sup{∥B • X∥ : X ∈ B(ℓ2J , ℓ2I ), ∥X∥ ≤ 1},
where B • X = [bij xij ] is the entrywise product and ∥·∥ is the operator norm. If B is a 0/1 matrix
with ∥B∥S < ∞, the map X 7→ B • X is an idempotent Schur multiplier, and every idempotent
Schur multiplier arises in this way. We identify a 0/1 matrix with the bipartite graph whose
row vertices are I, whose column vertices are J, and whose edges are the pairs ij with bij = 1.
Following Levene [5, 6], let
N = {∥B∥S : B is a 0/1 Schur multiplier indexed by N × N}.
The set N is closed under multiplication and under suprema of bounded sets [4] (wep
do not use
this), and its structure has been studied in detail. Livshits [7] proved that N ∩ (1, 4/3) = ∅.
Levene [5, Theorem 1.1] extended this: with
q
q
p
p
√
√
√
1
1
2
η2 = 4/3, η3 = 2 (1 + 2), η4 = 15 169 + 38 19, η5 = 3/2, η6 = 5 5 + 2 5 ≈ 1.231,
one has N ∩ [0, η6 ] = {0, 1, η2 , η3 , η4 , η5 , η6 }. Levene also showed that the numbers
2
π
(1)
σn =
cot
,
n ≥ 1,
n+1
2n + 2
are the norms of the paths with 2n vertices [5, Theorem 4.2]. They increase strictly to 4/π, so
4/π is a limit point of N [5, Corollary 4.6]. Consequently the infimum of the limit points of N
lies in [η6 , 4/π], and Levene asked:
Question 1.1 ([5, Question 4.8], [6, Question 6.3]). Is the infimum of the limit points of N
equal to 4/π?
In a recent paper [6] Levene showed that N contains a half line [t, ∞), which answers the
other parts of his Question 4.9. Question 1.1 was left open there. We answer it.
Date: December 13, 2026.
1


2

LLUIS ERIKSSON

Theorem 1.2. For every L < 4/π the set N ∩ [0, L] is finite.
Corollary 1.3. The set N ∩ [0, 4/π) is an infinite strictly increasing sequence ν0 < ν1 < ν2 < · · ·
with νk → 4/π. In particular, 4/π is the smallest limit point of N , and the answer to Question 1.1
is yes.
The first seven terms of the sequence are 0, 1, η2 , . . . , η6 by Levene’s theorem, and infinitely
many of the remaining terms are path norms σn . The proof of Theorem 1.2 is short once three
facts are in place.
(1) Three small patterns have norm larger than 4/π (Proposition 2.3): the six cycle J3 − I3 ,
the 4 × 4 half graph T4 , and the spider [1; I7 ].
(2) A Ramsey lemma for 0/1 matrices with distinct rows (Lemma 3.1) shows that a twin-free
pattern with a vertex of huge degree contains one of the three patterns.
(3) Long induced paths have norm close to 4/π by (1), so a pattern of norm at most L < 4/π
has bounded diameter.
Bounded degree and bounded diameter bound the number of vertices of a connected pattern.
The bound we obtain is effective but astronomically large (Remark 5.1), so the theorem does not
list the elements of N between η6 and 4/π.
2. Preliminaries
All matrices in this section are finite unless stated otherwise. A line is a row or a column.
Two rows of a 0/1 matrix are twins if they are equal, and similarly for columns. A 0/1 matrix is
twin free if it has no zero line and no twins, and it is connected if its bipartite graph is connected.
Induced subgraphs of the bipartite graph of B correspond exactly to submatrices of B.
We use Haagerup’s description of the Schur norm (see [8, Theorem 5.1] and the discussion
in [5, Section 1]): for an m × n matrix B,
n
o
(2)
∥B∥S = min max∥si ∥ max∥rj ∥ : bij = ⟨si , rj ⟩ for all i, j ,
i

j

where the vectors si , rj lie in a Hilbert space of dimension at most min{m, n}.
Lemma 2.1. Let B be a 0/1 matrix, finite in (3) and (4) and finite or indexed by N × N
otherwise.
(1) If B ′ is a submatrix of B, then ∥B ′ ∥S ≤ ∥B∥S . Adding zero lines does not change ∥B∥S ;
in particular the norm of every finite 0/1 matrix belongs to N .
(2) ∥B∥S is unchanged by permuting rows, permuting columns and transposing.
(3) ∥B∥S is unchanged by deleting a zero line or one line of a pair of twins.
(4) If B is block diagonal, B = B1 ⊕ B2 , then ∥B∥S = max{∥B1 ∥S , ∥B2 ∥S }.
(5) If B is indexed by N × N, then ∥B∥S = supk ∥Bk ∥S , where Bk is the upper left k × k
corner of B.
Proof. (1) If X ′ is a contraction indexed like B ′ , extend it by zeros to a contraction X indexed
like B; then B ′ • X ′ is a submatrix of B • X, so ∥B ′ • X ′ ∥ ≤ ∥B • X∥. If B is obtained from
B ′ by adding zero lines, then B • X is B ′ • X ′ padded by zeros, where X ′ is the corresponding
compression of X, so the two norms agree. (2) is clear, since permutations and transposition
preserve the operator norm and commute with the entrywise product. (3) By (1) deleting a line
can only decrease the norm. Conversely, given a factorisation bij = ⟨si , rj ⟩ as in (2), a repeated
row is factorised by repeating the vector si , and a zero row by the vector 0; neither changes
maxi ∥si ∥. (4) By (1) the norm is at least the maximum. For the reverse inequality, scale the
1/2
factorisations of B1 and B2 so that both factors of Bk have maximal norm ∥Bk ∥S , and place the
vectors of the two factorisations in orthogonal subspaces; this factorises B with zero off diagonal


THE SMALLEST LIMIT POINT OF THE NORMS OF IDEMPOTENT SCHUR MULTIPLIERS IS 4/π

3

blocks. (5) By (1), ∥Bk ∥S is nondecreasing and bounded by ∥B∥S . Conversely, for a contraction
X with corners Xk , the operators Bk • Xk = Pk (B • X)Pk (Pk the coordinate projections)
converge to B • X in the weak operator topology, and the operator norm is lower semicontinuous
for this topology, so ∥B • X∥ ≤ supk ∥Bk • Xk ∥ ≤ supk ∥Bk ∥S ; see also [5, Section 1].
□
A lower bound for the Schur norm is obtained from any contraction X and any nonzero vector
y:
(3)

∥B∥S ≥ ∥B • X∥ ≥

∥(B • X)y∥
.
∥y∥

Definition 2.2. For n ≥ 1 let In be the identity, Jn the all ones matrix, Tn the upper triangular
0/1 matrix with (Tn )ij = 1 if and only if j ≥ i (the half graph), and Ln the strictly lower
triangular matrix with (Ln )ij = 1 if and only if j < i. Let Sn = [1; In ] be the (n + 1) × n matrix
whose first row is all ones and whose remaining rows form In ; its graph is the spider obtained by
subdividing every edge of the star K1,n . Finally, Σ(n, n) is the n × n matrix with ones exactly in
positions (i, i) and (i, i + 1); its graph is the path with 2n vertices.
Proposition 2.3.
∥J3 − I3 ∥S ≥ 34 ,

9749
∥T4 ∥2S ≥ 5733
,

√

∥S7 ∥S ≥

7
2 .

Each of the three numbers on the right is larger than 424/333, and 424/333 > 4/π.
Proof. For J3 − I3 take the reflection X = 23 J3 − I3 , which is orthogonal, and y = (1, 1, 1). Then
(J3 − I3 ) • X = 23 (J3 − I3 ) and ∥(J3 − I3 ) • X y∥2 /∥y∥2 = 16/9.
For S7 take the 8 × 7 matrix
 3 T 
81
X=
.
I7 − 18 J7
9
7
The jth column of X is ( 38 , ej − 81 1), and the inner product of columns j and k is 64
+δjk − 82 + 64
=
δjk . Hence the columns of X are orthonormal, so X is a contraction. Now S7 • X has first row
3 T
7
21 2
7 2
49
2
8 1 and the diagonal matrix 8 I7 below it, so with y = 1 we get ∥(S7 •X)y∥ = ( 8 ) +7( 8 ) = 4
7
and the ratio 49
4 /7 = 4 .
For T4 take X = Y /21 with


17
6
10
4
−10 15
4
10
,
Y =
 −6 −12 15
6
4
−6 −10 17

the Cayley transform (I − K)(I + K)−1 of the skew matrix K with entries in 14 Z and K12 =
K13 = K23 = K24 = K34 = − 14 , K14 = 0. One checks Y T Y = 441 I4 , so X is orthogonal, and
with y = (2, 2, 3, 3) one finds ∥(T4 • X)y∥2 /∥y∥2 = 19498/11466 = 9749/5733.
The three values satisfy 16/9, 7/4, 9749/5733 > (424/333)2 = 179776/110889, which is a
comparison of integers. Finally 4/π < 424/333 is equivalent to π > 1332/424, and 1332/424 <
3.14151 < π. All bounds now follow from (3).
□
1
Remark 2.4. The construction for S7 is the case n = 7 of the family X = [α1T ; In − n+1
Jn ]
√
2
with α = n + 2/(n + 1), which has orthonormal columns
p and gives ∥Sn ∥S ≥ 2n/(n + 1). Levene
states that equality holds [5, Remark 5.3]. The value 2n/(n + 1) exceeds 4/π exactly when
n ≥ 5, and α is rational when n + 2√is a perfect square; we use n = 7 because its certificate is
1
rational. Similarly ∥T3 ∥S = 15
(9 + 4 6) ≈ 1.2532 < 4/π by [5, Proposition 5.1(7)], which is why
the half graph enters with n = 4. Numerical optimisation suggests ∥T4 ∥S ≈ 1.32612; only the
certified lower bound is used.


4

LLUIS ERIKSSON

Lemma 2.5 (Levene [5, Theorem 4.2]). ∥Σ(n, n)∥S = σn , and (σn ) is strictly increasing with
limit 4/π.
The monotonicity and the limit follow from (1) and cot x = 1/x − x/3 + O(x3 ), which gives
4/π − σn = π/(3(n + 1)2 ) + O(n−4 ). For instance σn > 1.27 first for n = 17, and σn > 1.2732
first for n = 162.
3. A Ramsey lemma for distinct rows
Let R(n) denote the diagonal Ramsey number: every 2 colouring of the pairs of a set with R(n)

elements has a monochromatic n element subset. By Erdős and Szekeres [3], R(n) ≤ 2n−2
n−1 .
Lemma 3.1. Let n ≥ 1 and let M be a 0/1 matrix with at least 22R(n) pairwise distinct rows.
Then M has an n × n submatrix, with distinct rows and distinct columns, equal to one of In ,
Jn − In , Tn , Ln .
Proof. Put ℓ = 2R(n) and let F0 be the set of rows of M , so |F0 | ≥ 2ℓ . We construct
rows ρ0 , . . . , ρℓ−1 , columns x0 , . . . , xℓ−1 , bits b0 , . . . , bℓ−1 and families F0 ⊇ F1 ⊇ · · · with
|Fi+1 | ≥ 21 |Fi |. Suppose Fi has at least two rows. Since they are distinct, there is a column xi on
which Fi is not constant. Split Fi according to the value in column xi , let Fi+1 be a larger part
and bi its value in column xi , and let ρi be a row of the other part. By induction |Fi | ≥ 2ℓ−i ≥ 2
for i < ℓ, so all ℓ steps can be carried out.
For i < j we have ρj ∈ Fj ⊆ Fi+1 , hence
(4)

ρi (xi ) = 1 − bi ,

ρj (xi ) = bi

(j > i).

In particular the columns xi are distinct, because Fj is constant on xi for j > i while it is not
constant on xj ; and the rows ρi are distinct, since they lie in disjoint parts of the splitting. By
the pigeonhole principle there is a set A of at least ℓ/2 = R(n) indices with a common bit bi = b.
Colour a pair i < j of elements of A by ρi (xj ). By Ramsey’s theorem there is H ⊆ A with
|H| = n on which this colour is a constant c. Let i1 < · · · < in be the elements of H. By (4) the
submatrix on rows ρi1 , . . . , ρin and columns xi1 , . . . , xin has entries b below the diagonal, 1 − b
on the diagonal and c above the diagonal. The four cases (b, c) = (0, 0), (1, 1), (0, 1), (1, 0) give
In , Jn − In , Tn and Ln .
□
Lemma 3.2. Let B be a twin free 0/1 matrix and suppose some row w of B contains at least
∆0 = 22R(7) ones. Then B has a submatrix equal, up to permutations of rows and columns and
transposition, to J3 − I3 , T4 or S7 . The same holds for a column.
Proof. Let C be the set of columns j with bwj = 1, so |C| ≥ ∆0 . Since B is twin free, the
columns in C are pairwise distinct as vectors indexed by the rows. Apply Lemma 3.1 with n = 7
to the transpose of the submatrix on the columns C. We obtain columns c1 , . . . , c7 ∈ C and
distinct rows u1 , . . . , u7 of B such that the submatrix P = [buk cl ] is, up to transposition, one of
I7 , J7 − I7 , T7 , L7 . If P is J7 − I7 , its upper left 3 × 3 corner is J3 − I3 . If P is T7 or L7 or a
transpose of one of them, it contains T4 up to transposition: T7 contains T4 on its last four rows
and columns, and L7 restricted to rows 2, . . . , 5 and columns 1, . . . , 4 is the transpose of T4 . If P
is I7 , then w is not among the uk , because row w is all ones on c1 , . . . , c7 ; the submatrix on rows
w, u1 , . . . , u7 and columns c1 , . . . , c7 is S7 . For a column apply the argument to B T .
□
4. Proof of the main results
Theorem 4.1. Let L < 4/π and let m = m(L) be the least integer with σm > L. Let B be a
finite connected twin free 0/1 matrix with ∥B∥S ≤ L. Then every row and every column of B


THE SMALLEST LIMIT POINT OF THE NORMS OF IDEMPOTENT SCHUR MULTIPLIERS IS 4/π

5

has fewer than ∆0 = 22R(7) ones, the bipartite graph of B has diameter at most 2m − 2, and
#rows + #columns ≤

2m−2
X

∆0i .

i=0

Proof. By Proposition 2.3 and Lemma 2.1(1),(2), B has no submatrix equal, up to permutations
and transposition, to J3 − I3 , T4 or S7 , since such a submatrix would give ∥B∥S > 4/π > L. By
Lemma 3.2 every line of B has fewer than ∆0 ones, that is, every vertex of the graph G of B has
degree less than ∆0 .
Let u, v be vertices of G and let P be a shortest path from u to v; it exists since G is connected.
A shortest path is an induced path. If P had at least 2m vertices, then G would contain an
induced path with exactly 2m vertices. Such a path has m row vertices and m column vertices,
and its matrix is Σ(m, m) up to permutations and transposition. By Lemma 2.1(1),(2) and
Lemma 2.5 we would get ∥B∥S ≥ σm > L, a contradiction. Hence P has at most 2m − 1 vertices,
and the diameter of G is at most 2m − 2.
Fix a vertex v0 and let Di be the set of vertices at distance i from v0 . Then |D0 | = 1 and
|Di+1 | ≤ ∆0 |Di |, so |Di | ≤ ∆0i , and Di = ∅ for i > 2m − 2. Summing over i gives the bound. □
For L < 1 we have m(L) = 1 and the theorem only allows matrices without lines, consistent
with N ∩ [0, 1) = {0}.
Proof of Theorem 1.2. Fix L < 4/π and let GL be the set of norms of finite connected twin free
0/1 matrices with norm at most L. By Theorem 4.1 such matrices have a bounded number of
lines, so up to permutations there are finitely many of them, and GL is finite.
Let B be a 0/1 matrix indexed by N × N with ∥B∥S ≤ L, and let Bk be its corners. Delete from
Bk the zero lines and repeatedly one line of each pair of twins. Deleting a duplicate row does
not make two distinct columns equal, and vice versa, so the result Bk′ is twin free or empty, and
∥Bk′ ∥S = ∥Bk ∥S by Lemma 2.1(3). After permuting lines, Bk′ is the direct sum of its connected
components, each of which is twin free, and by Lemma 2.1(1),(4) each component has norm
at most L and ∥Bk ∥S is the largest of these norms. Hence ∥Bk ∥S ∈ GL ∪ {0} for every k. By
Lemma 2.1(5), ∥B∥S is the supremum of a subset of the finite set GL ∪ {0}, so it belongs to this
set. Thus N ∩ [0, L] ⊆ GL ∪ {0} is finite.
□
Proof of Corollary 1.3. By Theorem 1.2, every bounded interval [0, L] with L < 4/π meets N
in a finite set. Hence N ∩ [0, 4/π) can be listed increasingly as ν0 < ν1 < · · · , every element
has finitely many predecessors, and no point of [0, 4/π) is a limit point of N : if a < 4/π were a
limit point, the finite set N ∩ [0, 21 (a + 4/π)] would contain infinitely many points near a. By
Lemma 2.5 the path norms σn are infinitely many distinct elements of N ∩ [0, 4/π) converging to
4/π, so the sequence (νk ) is infinite, it converges to 4/π, and 4/π is a limit point of N . Therefore
the smallest limit point of N is 4/π.
□
5. Remarks

1848 , and
Remark 5.1. The proof is effective. With R(7) ≤ 12
6 = 924 we may take ∆0 = 2
Theorem
4.1 bounds the number of lines of every connected twin free pattern of norm at most L
P
by i≤2m(L)−2 21848i . In principle N ∩ [0, L] can therefore be computed by a finite search, but
the boundp
is far beyond reach. The excluded patterns can be sharpened (for example S5 already
has norm 5/3 > 4/π), but determining the elements of N in (η6 , 4/π) explicitly remains open,
as do the other parts of Levene’s Question 6.3: whether N is closed, and whether some limit
point of N is a limit from above but not from below.


6

LLUIS ERIKSSON

Remark 5.2. The argument shows a little more: every limit point of N is at least 4/π, and
every element of N below 4/π is the norm of a finite connected twin free pattern of bounded
size, without long induced paths and with bounded degree. In the language of [6], the norms
below 4/π are rigid; they can only accumulate where long induced paths are allowed.
Remark 5.3 (Verification). The accompanying repository checks the computational content
in five layers. Exact rational arithmetic verifies the certificates of Proposition 2.3, eleven path
certificates for Σ(n, n), 2 ≤ n ≤ 12, Machin bounds for π with a guarded geometric tail, the
chain invariants of Lemma 3.1 on random families, the finite pattern facts of Lemma 3.2, and the
reductions used in the proof of Theorem 1.2. A 50 digit computation cross checks Lemma 2.5,
the spider family of Remark 2.4 for n ≤ 30, and Levene’s factorisation for T3 . A test suite
includes negative controls (non contractions, T3 , small spiders and paths are rejected). A Lean 4
file without Mathlib checks the integer forms of the three certificates in the kernel, proves that
the four homogeneous patterns of Lemma 3.1 are In , Jn − In , Tn , Ln for all n, checks the finite
facts of Lemma 3.2, and proves the counting lemmas (halving chain, pigeonhole, geometric
growth of distance layers) in general; all of its theorems depend only on the axioms propext
and Quot.sound. The graph theoretic deductions of Lemma 3.1 (Ramsey’s theorem itself),
Lemma 3.2 and Theorem 4.1 are not formalised.
References
[1] J. R. Angelos, C. C. Cowen and S. K. Narayan, Triangular truncation and finding the norm of a Hadamard
multiplier, Linear Algebra Appl. 170 (1992), 117-135.
[2] G. Bennett, Schur multipliers, Duke Math. J. 44 (1977), 603-639.
[3] P. Erdős and G. Szekeres, A combinatorial problem in geometry, Compositio Math. 2 (1935), 463-470.
[4] A. Katavolos and V. I. Paulsen, On the ranges of bimodule projections, Canad. Math. Bull. 48 (2005), 97-111.
[5] R. H. Levene, Norms of idempotent Schur multipliers, New York J. Math. 20 (2014), 325-352; arXiv:1302.4849.
[6] R. H. Levene, A half line of Schur idempotent norms, preprint, arXiv:2611.08419, 2026.
[7] L. Livshits, A note on 0-1 Schur multipliers, Linear Algebra Appl. 222 (1995), 15-22.
[8] G. Pisier, Similarity problems and completely bounded maps, 2nd expanded ed., Lecture Notes in Math. 1618,
Springer, Berlin, 2001.
