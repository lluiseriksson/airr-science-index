# Maximal Trace and Schatten Norms of Tripartite and r-Partite Matrices and Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/](https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/ARR-2026-4XQ9W9DFT58HBA8A-v1.pdf](https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/ARR-2026-4XQ9W9DFT58HBA8A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4XQ9W9DFT58HBA8A` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Spectral Graph Theory
- **Keywords:** trace norm, graph energy, Schatten p-norm, r-partite graphs, tripartite matrices, Nikiforov Problem 2.19, Hadamard matrices, conference matrices, weighing matrices, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264xq9w9dft58hba8a.v1](https://n2t.net/ark:/77985/a1arr20264xq9w9dft58hba8a.v1)

## How to Cite

> Lluis Eriksson (2026). Maximal Trace and Schatten Norms of Tripartite and r-Partite Matrices and Graphs. AIRR.SCIENCE, ARR-2026-4XQ9W9DFT58HBA8A (v1). https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/

```bibtex
@article{arr_2026_4xq9w9dft58hba8a,
  author  = {Lluis Eriksson},
  title   = {{Maximal Trace and Schatten Norms of Tripartite and r-Partite Matrices and Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4XQ9W9DFT58HBA8A (v1)},
  url     = {https://airr.science/papers/ARR-2026-4XQ9W9DFT58HBA8A/},
}
```

## Abstract

Let C_r, H_r, R_r, S_r denote the classes of complex, Hermitian, real, and real symmetric r-partite square matrices A with ||A||_max <= 1, and let c_r, h_r, rho_r, s_r be their asymptotic maximal normalized trace norms lim_{n->infinity} max_A ||A||_* n^{-3/2} introduced by Nikiforov (2015, 2016). Nikiforov proved the universal upper bound c_r <= sqrt(1 - 1/r), established equality when r is the order of a conference matrix, and posed the determination of c_3 (Problem 13 of Nikiforov 2015; Problem 2.19 of Nikiforov 2016), along with the r-partite graph trace and Schatten p-norm problems (Problems 2.14 and 4.43) and the characterization of equality matrices (Problem 2.17). This paper completely resolves Problem 13 / Problem 2.19 and determines c_r and h_r for every integer r >= 2, while making substantial asymptotic and structural progress on Problems 2.14, 2.17, and 4.43: (1) For every r >= 2, an explicit rank-1 discrete Fourier block construction of order r(r-1) yields an exact Hermitian r-partite equality matrix A with A^2 = (r-1)^2 I_{r(r-1)}, proving c_r = h_r = sqrt(1 - 1/r) and establishing the exact Schatten p-norm limits for all p in [1, 2] and all r >= 2 (in particular c_3 = h_3 = sqrt(2/3)). (2) Replacing the Fourier matrix by a real Hadamard matrix of order r-1 proves rho_r = s_r = sqrt(1 - 1/r) whenever r-1 is a real Hadamard order; at r = 3, an explicit 6x6 real symmetric matrix A_6 with A_6^2 = 4 I_6 proves rho_3 = s_3 = sqrt(2/3) and determines the leading asymptotic constant (1/2)sqrt(2/3) = 1/sqrt(6) for the maximal trace and Schatten p-norms (1 <= p < 2) of tripartite simple graphs. (3) A Monomial-Hadamard Lift from Butson matrices BH(r-1, 2^t) and an Anticommuting-Diagonal (Golden) Doubling theorem via an explicit 8x8 commuting Hadamard-bipartite gadget establish s_r = sqrt(1 - 1/r) and the corresponding leading r-partite graph norm constant (1/2)sqrt(1 - 1/r) (1 <= p < 2) for infinite families in all four residue classes modulo 4, including r = 4, 7, 11, 12, 15, 19, 20 and infinitely many orders r = 2^{t+1} + 2 == 2 (mod 4) (such as r = 34, 130, 514, 2050) where real symmetric conference matrices are provably impossible by Belevitch's theorem. (4) Toward Problem 2.17, we prove that the exact minimum equality order for r = 3 is n_min(3) = 6 in all four matrix classes, establish general real parity obstructions, and give a complete elementary proof that no 8x8 real symmetric 4-partite equality matrix exists despite non-symmetric realization at orders 4 and 8.

## Full Text

Maximal Trace and Schatten Norms of Tripartite and
r-Partite Matrices and Graphs
Lluis Eriksson
December 2026
Abstract
Let Cr , Hr , Rr , Sr denote the classes of complex, Hermitian, real, and real symmetric
r-partite square matrices A with ∥A∥max ≤ 1, and let cr , hr , ρr , sr be their asymptotic
maximal normalized trace norms limn→∞ maxA ∥A∥∗ n−3/2 p
introduced by Nikiforov (2015,
2016). Nikiforov proved the universal upper bound cr ≤ 1 − 1/r, established equality
when r is the order of a conference matrix, and posed the determination of c3 (Problem 13
of Nikiforov 2015; Problem 2.19 of Nikiforov 2016), along with the r-partite graph trace and
Schatten p-norm problems (Problems 2.14 and 4.43) and the characterization of equality
matrices (Problem 2.17).
This paper completely resolves Problem 13 / Problem 2.19 and determines cr and hr
for every integer r ≥ 2, while making substantial asymptotic and structural progress on
Problems 2.14, 2.17, and 4.43: (1) For every r ≥ 2, an explicit rank-1 discrete Fourier block
construction of order r(r − 1) yields an exact
p Hermitian r-partite equality matrix A with
A2 = (r − 1)2 Ir(r−1) , proving cr = hr = 1 − 1/r and establishing the exact Schatten
p
p-norm limits for all p ∈ [1, 2] and all r ≥ 2. In particular, c3 = h3 = 2/3. (2) Replacing
p
the Fourier matrix by a real Hadamard matrix of order r − 1 proves ρr = sr = 1 − 1/r
whenever r − 1 is a real Hadamard order;
at r = 3, an explicit 6 × 6 real symmetric matrix
p
2
Ap
2/3 and determines the leading asymptotic constant
6 with A6 = 4I6 proves ρ3 = s3 =
√
1
2/3 = 1/ 6 for the maximal trace and Schatten p-norms (1 ≤ p < 2) of tripartite simple
2
graphs. (3) Two further real symmetric mechanisms, a Monomial-Hadamard Lift from
Butson matrices BH(r − 1, 2t ) and an Anticommuting-Diagonal (Golden) Doubling
theorem
p
via an explicit 8 × 8 commuting Hadamard-bipartite gadget,
establish
s
=
1
−
1/r and
r
p
1
the corresponding leading r-partite graph norm constant 2 1 − 1/r (1 ≤ p < 2) for infinite
families in all four residue classes modulo 4, including r = 4, 7, 11, 12, 15, 19, 20 and infinitely
many orders r = 2t+1 + 2 ≡ 2 (mod 4) (such as r = 34, 130, 514, 2050) where real symmetric
conference matrices are provably impossible by Belevitch’s theorem. For general r-partite
graphs, exact finite-n maxima and the orders r = 8, 16, 22, . . . remain open. (4) Toward
Problem 2.17, we prove that the exact minimum equality order for r = 3 is nmin (3) = 6 in all
four matrix classes, establish general real parity obstructions, and give a complete elementary
proof that no 8 × 8 real symmetric 4-partite equality matrix exists despite non-symmetric
realization at orders 4 and 8.

1

Introduction

For an n × n complex matrix A with singular values σ1 (A) ≥ · · · ≥ σn (A) ≥ 0, the Schatten p
Pn
p 1/p , and the trace norm (nuclear norm) is ∥A∥ = ∥A∥ .
norm (p ≥ 1) is ∥A∥Sp =
∗
S1
i=1 σi (A)
When A is the adjacency matrix of a simple graph G, ∥G∥∗ = ∥A∥∗ is the graph energy introduced
by Gutman [6]. Following Koolen and Moulton’s sharp bounds for general graphs [8] and bipartite
graphs [9], Nikiforov [10, 11] initiated the systematic study of maximal trace and Schatten
p-norms of r-partite matrices and graphs for r ≥ 3.
Definition 1.1 (Nikiforov [10, 11]). An n × n matrix A is r-partite if there exists a partition
[n] = N1 ∪ · · · ∪ Nr such that the principal submatrix A[Ni , Ni ] is zero for every i ∈ [r]. Write
1


∥A∥max = maxi,j |aij |. For each r ≥ 2, let Cr , Hr , Rr , Sr denote the classes of complex, Hermitian,
real, and real symmetric r-partite matrices A with ∥A∥max ≤ 1, and let Cr (n), Hr (n), Rr (n), Sr (n)
be their subclasses of order n.
For p ∈ [1, 2], define
cr,p (n) := max{∥A∥Sp : A ∈ Cr (n)},

hr,p (n) := max{∥A∥Sp : A ∈ Hr (n)},

ρr,p (n) := max{∥A∥Sp : A ∈ Rr (n)},

sr,p (n) := max{∥A∥Sp : A ∈ Sr (n)},

and
gr,p (n) := max{∥G∥Sp : G is an r-partite simple graph of order n},
writing cr (n), hr (n), ρr (n), sr (n), gr (n) when p = 1 (note that Nikiforov [10] wrote rk (n) and rk
in place of ρr (n) and ρr ; we use ρr to avoid index collision with r). Nikiforov [10, Theorem 2,
Theorem 12] and [11, Theorems 2.16, 4.40, Corollary 4.46] proved that for all n ≥ r ≥ 2 and
p ∈ [1, 2],
r
1
1/2+1/p
∥A∥Sp ≤ n
1−
(A ∈ Cr (n)),
(1)
r
p
with equality (for 1 ≤ p < 2) if and only if every singular value of A equals (1 − 1/r)n, and
for every r-partite simple graph G of order n and p ∈ [1, 2),
r


1 1/2+1/p
1
1
∥G∥Sp ≤ n
1− + 1−
n.
(2)
2
r
r
Furthermore, Nikiforov [10, Theorem 12] proved that the four asymptotic constants
cr := lim cr (n)n−3/2 ,

hr := lim hr (n)n−3/2 ,

−3/2

sr := lim sr (n)n−3/2

n→∞

ρr := lim ρr (n)n
n→∞

n→∞

,

n→∞

p
p
exist and satisfy sr ≤ ρr ≤ cr ≤ 1 − 1/r and sr ≤ hr ≤ cr ≤ 1 − 1/r. Using Kronecker
products C ⊗ H of a conference matrix C of order r with a Hadamard matrix H of order k,
Nikiforov [11, Theorems 2.18, 2.22, 4.41, 4.47] proved:
p
p
 cr = 1 − 1/r whenever r is the order of a complex conference matrix, and ρr = 1 − 1/r
whenever r is the order of a real conference matrix (symmetric or skew-symmetric, thus
covering skew-conference orders r ≡ 0 (mod 4) in Rr and Cr );
p
 sr = 1 − 1/r and matching graph lower bounds up to the linear term whenever r is the
order of a real symmetric conference matrix.
Because no real conference matrix exists for any odd order r ≥ 3 (and no conference matrix of
order 3 exists even over C), and real symmetric conference matrices require r ≡ 2 (mod 4) with
r − 1 a sum of two squares (Belevitch [1]; van Lint and Seidel [13]), Nikiforov’s C ⊗ H method
left open every odd r ≥ 3 in all four matrix classes, and left open every r ≡ 0 (mod 4) and all
non-conference orders r ≡ 2 (mod 4) in the real symmetric class Sr and for simple r-partite
graphs (where Nikiforov obtained only approximate general lower bounds in [10, Propositions 14
and 15]). Nikiforov highlighted four open problems:
 Problem 13 [10] / Problem 2.19 [11]: Find c3 = limn→∞ c3 (n)n−3/2 .
 Problem 1 [10] / Problems 2.14 and 4.43 [11]: Determine the maximal trace norm
and Schatten p-norms (1 ≤ p < 2) of r-partite simple graphs of order n.
 Problem 2.17 [11]: Give a constructive characterization of all r-partite n × n matrices
A with ∥A∥max ≤ 1 achieving equality in (1).

2


1.1

Related Literature and Prior-Art Context

From the perspective of combinatorial design theory (Geramita and Seberry [5]; Craigen and
Kharaghani [3]; Ionin and Kharaghani [7]), a real symmetric equality matrix A ∈ Sr (rm)
satisfying A2 = (r − 1)mIrm is precisely a symmetric weighing matrix W (rm, (r − 1)m) whose
zero pattern is Ir ⊗ Jm , equivalently an orthogonal signing of the complete regular r-partite
graph Kr×m . Orthogonal signings of complete multipartite graphs have also appeared as partner
matrices in the study of thin divisible design graphs (where Kronecker products of symmetric
conference matrices and Hadamard matrices are standard). Note that Bush-type Hadamard
matrices H of order r2 (with diagonal blocks Jr and zero row/column sums in off-diagonal
blocks) yield A = H − Ir ⊗ Jr satisfying A2 =
r2 Ir2 − r(Ir ⊗ Jr ), which has r zero eigenvalues
p
and achieves only ∥A∥∗ = (1 − 1/r)n3/2 < 1 − 1/r n3/2 . A review of the literature citing
Nikiforov [10, 11] through December 2026 indicates that Problem 13 / Problem 2.19 (c3 ) and
the general non-conference constructions for cr , hr , sr presented here remained unresolved.

1.2

Summary of Main Results

The central structural insight is that equality in (1) does not require part size m = 1 (conference
matrices) or full-rank off-diagonal blocks. By allowing structured low-rank or block-coupled offdiagonal blocks
p of size m × m, we completely resolve Problem 13 / Problem 2.19 and determine
cr = hr = 1 − 1/r for every r ≥ 2, determine the asymptotic maximal graph norms for
r = 3 and for infinite families in every residue class modulo 4, and establish new finite-order
obstructions toward Problem 2.17.
Theorem 1.2 (All-r Complex and Hermitian Resolution). For every integer r ≥ 2, there exists
an explicit Hermitian r-partite matrix A ∈ Hr (r(r − 1)) with |auv | = 1 outside its r diagonal
blocks of size (r − 1) × (r − 1) such that A2 = (r − 1)2 Ir(r−1) . Consequently, for every integer
r ≥ 2 and every p ∈ [1, 2]:
1/2+1/p p
1. For all n ≥ r(r − 1), cr,p (n) ≥ n − r(r − 1)
1 − 1/r.
p
2. limn→∞ cr,p (n)n−(1/2+1/p) = limn→∞ hr,p (n)n−(1/2+1/p) = 1 − 1/r.
p
p
3. In particular, cr = hr = 1 − 1/r for every r ≥ 2, and c3 = h3 = 2/3, completely
resolving Problem 13 of [10] and Problem 2.19 of [11].
Theorem 1.3 (Rank-1 Real Hadamard Family and Tripartite Graph Limit). Suppose h =
r − 1 ≥ 1 is the order of a real Hadamard matrix Hh . Then there exists an explicit real
symmetric r-partite (±1)-matrix A ∈ Sr (r(r − 1)) with A2 = (r − 1)2 Ir(r−1) . Consequently,
p
ρr = sr = 1 − 1/r and
r
gr,p (n)
1
1
lim
=
1−
for every p ∈ [1, 2).
n→∞ n1/2+1/p
2
r
2
In particular,
6 real symmetric
p at r = 3, the explicit 6 ×−(1/2+1/p)
p tripartite
√matrix A6 with A6 = 4I6 yields
1
ρ3 = s3 = 2/3 and limn→∞ g3,p (n)n
= 2 2/3 = 1/ 6 for all p ∈ [1, 2), with explicit
p
1 1/2+1/p
finite-order lower bound g3,p (n) ≥ 2 n
2/3 − 23 n whenever n = 6k for a real symmetric
Hadamard order k.

Theorem 1.4 (Monomial-Hadamard Lift). Let r ≥ 3 and q = r − 1. Suppose there exist a
d × d real symmetric Hadamard matrix Sd and a q × q block-orthogonal matrix M = (Pab )qa,b=1 ∈
{0, ±1}dq×dq of d × d signed permutation matrices satisfying M T M = qIdq . Then there exists an
explicit real symmetric r-partite (±1)-matrix A ∈ Sr (rdq) with A2 = q 2 dIrdq = (r − 1)(dq)Irdq .
In particular:
3


1. Whenever q = r − 1 admits a Butson complex Hadamard matrix BH(q, 2t ) (t ≥ 2, cf. [2]),
the faithful negacyclic representation of order d = 2t−1 yields A ∈ Sr (2t−1 r(r − 1)) with
A2 = 2t−1 (r − 1)2 I.
2. Unconditionally, whenever q = r − 1 is the order of a real symmetric conference matrix
Cq (for instance, q = pa + 1 for any odd prime power pa ≡ 1 (mod 4)), the matrix
U = Cq + iIq is a BH(q, 4) matrix, yielding A ∈ Sr (2r(r − 1)) with A2 = 2(r − 1)2 I for
r ∈ {3, 7, 11, 15, 19, 27, 31, . . . }.
Theorem 1.5 (Anticommuting-Diagonal Doubling and Non-Conference Orders r ≡ 2 (mod 4)).
Call a pair (A1 , D1 ) of real symmetric rm1 × rm1 matrices anticommuting-diagonal (or Golden)
if A1 ∈ Sr (rm1 ) satisfies A21 = (r − 1)m1 Irm1 , D1 = diag(K1 , . . . , Kr ) is block-diagonal with
respect to the same r-partite partition of [rm1 ] with each Ki an m1 ×m1 real symmetric Hadamard
matrix, and A1 D1 = −D1 A1 .
1. (Doubling via an 8 × 8 commuting gadget.) Using an explicit 8 × 8 real symmetric
bipartite (±1)-matrix A2 (A22 = 4I8 ) and an explicit 8 × 8 real symmetric Hadamard
matrix H8 (H82 = 8I8 ) satisfying H8 A2 = A2 H8 , every anticommuting-diagonal r-partite
e ∈ S2r (8rm1 ) with
pair (A1 , D1 ) of order rm1 produces an exact 2r-partite matrix A
2
e = (2r − 1)(4m1 )I8rm .
A
1
2. (Infinite family r ≡ 4 (mod 8).) For every real symmetric conference matrix Cs of order
s, the pair (Cs ⊗ H2 , Is ⊗ B2 ) is anticommuting-diagonal, yielding exact equality matrices
in S2s (16s) for every r = 2s ∈ {4, 12, 20, 28, 36, 52, 60, . . . } (explicitly P32 ∈ S4 (32) with
2 = 24I
2
P32
32 and P96 ∈ S12 (96) with P96 = 88I96 ).
3. (Pauli disjoint-support Golden family and Belevitch-impossible orders r ≡ 2 (mod 4).)
For every integer t ≥ 1, setting h = 2t and r0 = h + 1, there is an explicit anticommutingdiagonal r0 -partite pair (A, D) of order r0 h2 = (2t + 1)4t . Doubling yields exact equality
matrices in Sr (8(2t + 1)4t ) for every r = 2t+1 + 2. Whenever t ≡ 0 or 4 (mod 6) with
t ≥ 4 (for example r = 34, 130, 2050, 8194), we have 3 ∥ (r − 1), and even orders with
t ≡ 2 (mod 6) can also fail Belevitch’s criterion (for example t = 8 gives r = 514 with
3 · 19); in all such cases no real symmetric conference matrix of order r
r − 1 = 513 = 3p
exists, yet sr = 1 − 1/r.
Combining Theorems 1.3, 1.4, and 1.5 with Proposition 2.1(2) immediately yields a unified
asymptotic graph corollary covering all four residue classes modulo 4.
Corollary 1.6 (Unified Real Symmetric and r-Partite Graph Limits). Suppose r ≥ 2 belongs to
any of the following classes:
1. r is the order of a real symmetric conference matrix (Nikiforov [10, 11]);
2. r = h + 1 where h is a real Hadamard order (unconditionally including r = 3, all r = 2t + 1,
and all r = pa + 2 for odd prime powers pa ≡ 3 (mod 4), giving an infinite family in r ≡ 1
(mod 4));
3. r = q + 1 where q admits a BH(q, 2t ) matrix (unconditionally including all r = q + 1 for
real symmetric conference orders q, giving an infinite family in r ≡ 3 (mod 4));
4. r = 2s where s is a real symmetric conference order (giving an infinite family in r ≡ 4
(mod 8), including r = 4, 12, 20, 28, 36, . . . );
5. r = 2t+1 + 2 for any integer t ≥ 1 (including infinitely many Belevitch-impossible orders
r ≡ 2 (mod 4), such as r = 34, 130, 514, 2050).

4


p
1 − 1/r, and for every p ∈ [1, 2),
r
ρr,p (n)
sr,p (n)
1
= lim 1/2+1/p = 1 − ,
lim
n→∞ n
n→∞ n1/2+1/p
r

Then ρr = sr =

r
gr,p (n)
1
1
lim
=
1− .
n→∞ n1/2+1/p
2
r
Theorem 1.7 (Finite-Order Obstructions
and Minimum Equality Orders). Call A ∈ Cr (n) an
p
equality matrix if ∥A∥∗ = n3/2 1 − 1/r (equivalently r | n, every part has size m = n/r, every
off-diagonal-block entry has modulus 1, and AA∗ = (r − 1)mIn ).
1. (Tripartite minimum order.) No 3 × 3 matrix in C3 (3) is an equality matrix. Together with
A6 ∈ S3 (6), the exact minimum equality order for r = 3 is nmin (3) = 6 in all four classes
C3 , H3 , R3 , S3 .
2. (General real parity obstructions.) If A ∈ Rr (rm) is an equality matrix, then: (a) m = 1
implies 2 | r (and in Sr , r ≡ 2 (mod 4) and r − 1 is a sum of two squares); (b) m ≥ 2
implies 2 | m; (c) m ≥ 3 implies 4 | (r − 1)m, and in particular 4 | m whenever r is even
and m ≥ 3.
3. (Exact r = 4 symmetric obstructions.) No equality matrix exists in S4 (4), S4 (8), or S4 (12),
whereas non-symmetric equality matrices exist in R4 (4) (the skew conference matrix C4 )
and R4 (8) (C4 ⊗ H2 ), and symmetric equality is achieved in S4 (32) by P32 .
Table 1 summarizes the resolution status across 2 ≤ r ≤ 21 and at r = 34. Over Cr and Hr ,
every integer r ≥ 2 is solved at order r(r − 1) by Theorem 1.2. Over Rr , every integer 2 ≤ r ≤ 21
is solved (for r ≡ 0 (mod 4), via Nikiforov’s conference construction [11, Theorems 2.18,
4.41] applied to skew-symmetric conference matrices C4 , C8 , C12 , C16, C20 obtained from Paley’s
In +Cn
n
construction and skew-conference doubling C2n = −InC+C
). Over Sr and simple rn −Cn
partite graphs, 18 of the 20 integers 2 ≤ r ≤ 21 are resolved; the smallest unresolved order for
sr is r = 8.

2

Asymptotic Reduction for Matrices and Simple Graphs

We record the passage from a single finite equality matrix A0 of order n0 to exact all-n asymptotic
limits for Schatten p-norms (p ∈ [1, 2] for matrices, p ∈ [1, 2) for simple graphs). Whereas [10,
Theorem 12] used short-interval prime gap estimates, the classical Prime Number Theorem in
Arithmetic Progressions [4] already suffices for the asymptotic limit.
Proposition 2.1 (From Finite Equality Matrix to All-n Limits). Let r ≥ 2 and let A0 ∈ Cr (n0 )
be an equality matrix (A0 A∗0 = (1 − 1/r)n0 In0 , with r | n0 and equal parts of size m0 = n0 /r).
1. For every p ∈ [1, 2] and every n ≥ n0 ,
r
cr,p (n) ≥ (n − n0 )1/2+1/p

1
1− ,
r

cr,p (n)
lim
=
n→∞ n1/2+1/p

r

1
1− .
r

If A0 ∈ Hr (n0 ) (respectively A0 ∈ Rr (n0 )),
then limn→∞ hr,p (n)n−(1/2+1/p) =
p
(respectively limn→∞ ρr,p (n)n−(1/2+1/p) = 1 − 1/r) for every p ∈ [1, 2].

p
1 − 1/r

2. If A0 ∈ Sr (n0 ) (whose off-diagonal-block entries automatically lie in {−1, +1}), then for
every real symmetric Hadamard order k and n = kn0 , there is an r-partite simple graph G
of order n satisfying
r


1 1/2+1/p
1
1
1− − 1−
n
for all p ∈ [1, 2).
(3)
∥G∥Sp ≥ n
2
r
r
Moreover, for all p ∈ [1, 2),
sr,p (n)
ρr,p (n)
lim 1/2+1/p = lim 1/2+1/p =
n→∞ n
n→∞ n

r

1
1− ,
r

5

gr,p (n)
1
lim 1/2+1/p =
n→∞ n
2

r

1
1− .
r


r

Mod 4

Class Sr / simple graphs (n0 )

Class Rr (n0 )

2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
34

2
3
0
1
2
3
0
1
2
3
0
1
2
3
0
1
2
3
0
1
2

C2 (2, Nikiforov)
Thm. 1.3, A6 (6, optimal)
Thm. 1.5, P32 (32)
Thm. 1.3, H4 (20)
Paley C6 (6, Nikiforov)
Thm. 1.4, A84 (84)
Open
Thm. 1.3, H8 (72)
Paley C10 (10, Nikiforov)
Thm. 1.4, A220 (220)
Thm. 1.5, P96 (96)
Thm. 1.3, H12 (156)
Paley C14 (14, Nikiforov)
Thm. 1.4, C14 + iI14 (420)
Open
Thm. 1.3, H16 (272)
Paley C18 (18, Nikiforov)
Thm. 1.4, C18 + iI18 (684)
Thm. 1.5, P160 (160)
Thm. 1.3, H20 (420)
Thm. 1.5(3), t = 4 (34816)

C2 (2)
A6 (6, optimal)
Skew C4 (4, Nikiforov)
H4 (20)
C6 (6)
A84 (84)
Skew C8 (8, Nikiforov)
H8 (72)
C10 (10)
A220 (220)
Skew C12 (12, Nikiforov)
H12 (156)
C14 (14)
C14 + iI14 (420)
Skew C16 (16, Nikiforov)
H16 (272)
C18 (18)
C18 + iI18 (684)
Skew C20 (20, Nikiforov)
H20 (420)
Thm. 1.5(3)

Sym. conf. order?
Yes
No
No
No
Yes
No
No
No
Yes
No
No
No
Yes
No
No
No
Yes
No
No
No
Impossible

Table 1: Exact equality orders n0 achieving AA∗ = (1 − 1/r)n0 In0 across 2 ≤ r ≤ 21 and at
r = 34. Over Cr and Hr , every integer r ≥ 2 is solved at order n0 = r(r − 1) by Theorem 1.2.
p
Proof. Since A0 A∗0 = (1−1/r)n0 In0 , every singular value of A0 equals (1 − 1/r)n0 , so ∥A0 ∥Sp =
1/2+1/p p
n0
1 − 1/r. For any complex Hadamard matrix Fk of order k ≥ 1 (for instance, the
discrete Fourier matrix (e2πiab/k )k−1
a,b=0 ), B := A0 ⊗ Fk is r-partite with r zero diagonal blocks
of size km0 , satisfies ∥B∥max = 1, and has BB ∗ = (1 − 1/r)(kn0 )Ikn0 . Taking k = ⌊n/n0 ⌋ and
padding B with n − kn0 < n0 zero rows and columns (absorbing the padded indices into
p the r-th
1/2+1/p
part Nr ) produces
1 − 1/r ≥
p a matrix in Cr (n) whose Schatten p-norm equals (kn0 )
(n − n0 )1/2+1/p 1 − 1/r. Together with (1), this proves the claim for cr,p (n).
For Hermitian, real, and real symmetric matrices, we tensor with a real symmetric Hadamard
matrix Hk so that Hermiticity, reality, and real symmetry are all preserved (note that if
A0 ∈ Rr (n0 ) satisfies A0 AT0 = (1 − 1/r)n0 In0 , then (A0 ⊗ Hk )(A0 ⊗ Hk )T = (1 − 1/r)(kn0 )Ikn0 ).
By Paley’s construction [12, 11], for every prime q ≡ 1 (mod 4), there exists a real symmetric
Hadamard matrix Hk of order k = 2(q + 1). Let ε ∈ (0, 1/2). By the Prime Number Theorem
x
in Arithmetic Progressions [4], π(x; 4, 1) ∼ 2 ln
x as x → ∞, so for all sufficiently large x the
interval [(1 − ε)x, x] contains a prime q ≡ 1 (mod 4). Setting x = 2nn0 − 1 for sufficiently
large n yields a prime q ≡ 1 (mod 4) such that t := 2(q + 1)n0 satisfies (1 − 2ε)n ≤ t ≤ n.
Tensoring A0 ⊗ H2(q+1) and padding with n − t zero rows and columns into Nr gives a matrix
p
in the corresponding class
(Hr (n), Rr (n), or Sr (n)) of Schatten p-norm t1/2+1/p 1 − 1/r ≥
p
(1 − 2ε)1/2+1/p n1/2+1/p 1 − 1/r. Since ε > 0 is arbitrary, (1) gives the stated limits for
hr,p , ρr,p , sr,p .
Now assume A0 ∈ Sr (n0 ) is an equality matrix. Every off-diagonal-block entry of A0 has
modulus 1 (by equality in the Frobenius bound ∥A0 ∥2F ≤ (1 − 1/r)n20 ) and is real, hence lies
in {−1, +1}. Let Hk be any real symmetric Hadamard matrix of order k. With the natural
block ordering of A0 ⊗ Hk (indexing by (i, u, a) with i ∈ [r], u ∈ [m0 ], a ∈ [k]), the matrix
B := A0 ⊗ Hk has r zero diagonal blocks of size km0 and {−1, +1} entries outside them. Let
Kr := Jr − Ir and define

1
M (G) := B + Kr ⊗ Jkm0 .
2
6


Then M (G) is a real symmetric {0, 1}-matrix with r zero diagonal blocks of size km0 , so M (G)
is the adjacency matrix of an r-partite simple graph G of order t = kn0 . Since Kr ⊗ Jkm0 is
the adjacency matrix of the complete regular r-partite graph Tr (t), its nonzero eigenvalues are
(1−1/r)t (multiplicity 1) and −t/r (multiplicity r −1), whence ∥Kr ⊗Jkm0 ∥Sp ≤ ∥Kr ⊗Jkm0 ∥∗ =
2(1 − 1/r)t (cf. [11, Proposition 4.44]). By the reverse triangle inequality,
r


1
1
1 1/2+1/p
1
1
t,
∥G∥Sp ≥ ∥B∥Sp − ∥Kr ⊗ Jkm0 ∥Sp ≥ t
1− − 1−
2
2
2
r
r
proving (3). Finally, for general large n, choosing t = 2(q + 1)n0 ∈ [(1 − 2ε)n, n] as above
′
and adding n − t isolated vertices to part Nr yields
p an r-partite simple graph G of order n
1
′
1/2+1/p
1/2+1/p
with ∥G ∥Sp = ∥G∥Sp ≥ 2 (1 − 2ε)
n
1 − 1/r − (1 − 1/r)n. Since p < 2 implies
1/2+1/p
1/2 + 1/p > 1, the linear term is o(n
), and letting ε → 0 together with (2) completes the
proof.

3

Rank-1 Block Constructions: Complex, Hermitian, and Real
Hadamard Families

We now prove Theorems 1.2 and 1.3 via a single unified rank-1 block principle.
Lemma 3.1 (Universal Rank-1 Orthogonal Block Principle). Let r ≥ 2 and set q = r − 1.
Suppose u1 , . . . , uq ∈ Cq are mutually orthogonal vectors with every coordinate P
of modulus 1 (that
is, the columns of a q × q complex Hadamard matrix U , so u∗a ub = qδab and qa=1 ua u∗a = qIq ).
For each i ∈ [r], choose any bijection πi : [r] \ {i} → [q], and define the rq × rq block matrix
A = (Bij )ri,j=1 with q × q blocks
Bii := 0,

Bij := uπi (j) u∗πj (i)

(i ̸= j).

(4)

Then A is Hermitian, r-partite with r equal parts of size q, has |axy | = 1 outside its r diagonal
blocks, and satisfies A2 = q 2 Irq = (r − 1)2 Ir(r−1) . If U is a real Hadamard matrix, then
A ∈ Sr (r(r − 1)) is real symmetric with off-diagonal-block entries in {−1, +1}.
∗ = (u
∗
∗
∗
∗
Proof. For every i ̸= j, Bji
πj (i) uπi (j) ) = uπi (j) uπj (i) = Bij , so A = A. Each entry of Bij
(i =
̸ j) is the product of two unit-modulus scalars, hence has modulus 1 (and lies in {−1, +1}
when U is real). Compute the (i, k) block of A2 :
X
X

(A2 )ik =
Bij Bjk =
uπi (j) u∗πj (i) uπj (k) u∗πk (j) .
j∈[r]\{i,k}

j∈[r]\{i,k}

If i =
̸ k, then for every j ∈
/ {i, k} the bijection πj satisfies πj (i) ̸= πj (k), so u∗πj (i) uπj (k) = 0, and
therefore (A2 )ik = 0. If i = k, then for every j ̸= i we have u∗πj (i) uπj (i) = q, and as j ranges over
[r] \ {i}, πi (j) ranges bijectively over [q]; hence
2

(A )ii = q

X

uπi (j) u∗πi (j) = q

q
X

ua u∗a = q 2 Iq .

a=1

j̸=i

Thus A2 = q 2 Irq = (1 − 1/r)(rq)Irq .
Proof of Theorem 1.2. For every integer r ≥ 2, set q = r − 1 and ζq = e2πi/q . The q × q
(a−1)(b−1) q
discrete Fourier matrix Fq = (ζq
)a,b=1 satisfies Fq∗ Fq = qIq and has all entries of
modulus 1. Applying Lemma 3.1 to U = Fq yields A ∈ Hr (r(r − 1)) with A2 = (r − 1)2 Ir(r−1) .
Proposition 2.1(1) immediately yields all three assertions of Theorem 1.2.
7


Proof of Theorem 1.3. When h = r − 1 is the order of a real Hadamard matrix Hh , applying Lemma 3.1 to U = Hh yields A ∈ Sr (r(r − 1)) with A2 = (r − 1)2 Ir(r−1) and offp
diagonal-block entries in {−1,p
+1}. Proposition 2.1(2) then yields ρr = sr = 1 − 1/r and
limn→∞ gr,p (n)n−(1/2+1/p) = 12 1 − 1/r for all p ∈ [1, 2).
For r = 3 (h = 2), taking u1 = (1, 1)T , u2 = (1, −1)T (columns of H2 ) and the orderpreserving bijections π1 (2) = 1, π1 (3) = 2; π2 (1) = 1, π2 (3) = 2; π3 (1) = 1, π3 (2) = 2 produces
the explicit 6 × 6 real symmetric tripartite matrix


0 0
1
1
1
1
0 0
1
1 −1 −1


1 1
0
0
1 −1
,

A6 = 
(5)

1
1
0
0
−1
1


1 −1 1 −1 0
0
1 −1 −1

0
p
which satisfies AT6 = A6 , A26 = 4I6 , and ∥A6 ∥∗ = 12 = 63/2 2/3.

4

1

0

The Monomial-Hadamard Lift Theorem

Over R, Lemma 3.1 requires a real Hadamard matrix of order r − 1, which restricts r to a
subset of {2, 3} ∪ {4k + 1 : k ≥ 1} (sufficiency for every 4k + 1 being the Hadamard conjecture,
while Sylvester and Paley Hadamard matrices unconditionally furnish an infinite family in r ≡ 1
(mod 4)). To resolve orders r ≡ 3 (mod 4) with r > 3 (where q = r − 1 ≡ 2 (mod 4) with q > 2
admits no real Hadamard matrix), we lift the rank-1 mechanism to rank-d blocks using signed
permutation matrices paired with a d × d real symmetric Hadamard matrix.
Proof of Theorem 1.4. Write the dq × dq orthogonal matrix M = [M1 , . . . , Mq ] into q vertical
strips Ma ∈ {0, ±1}dq×d (a ∈ [q]). Because each d × d block Pab of M is a signed permutation
matrix, every row of Ma has exactly one nonzero entry, equalP
to ±1. Moreover, M T M = qIdq is
T
T
equivalent to Ma Mb = qδab Id for all a, b ∈ [q] and M M = qa=1 Ma MaT = qIdq .
Set m := dq. For each i ∈ [r], fix any bijection πi : [r] \ {i} → [q], and define the rm × rm
block matrix A = (Bij )ri,j=1 with m × m blocks
Bij := Mπi (j) Sd MπTj (i)

Bii := 0,

(i ̸= j).

(6)

We verify all four equality properties directly:
T =M
T
T
T
1. Symmetry: Because SdT = Sd , we have Bij
πj (i) Sd Mπi (j) = Mπj (i) Sd Mπi (j) = Bji .

2. Entries in {−1, +1}: For any i =
̸ j and row indices x, y ∈ [m], row x of Mπi (j) has the
T
form εx eαx and row y of Mπj (i) has the form εy eTβy with εx , εy ∈ {−1, +1} and αx , βy ∈ [d].
Hence (Bij )xy = εx εy (Sd )αx ,βy ∈ {−1, +1}.
3. Off-diagonal blocks of A2 : For i ̸= k,
X

(A2 )ik =
Mπi (j) Sd MπTj (i) Mπj (k) Sd MπTk (j) = 0,
j ∈{i,k}
/

because πj (i) ̸= πj (k) implies MπTj (i) Mπj (k) = 0.
P
4. Diagonal blocks of A2 : Using MaT Ma = qId , Sd2 = dId , and qa=1 Ma MaT = qIm ,
X

(A2 )ii =
Mπi (j) Sd MπTj (i) Mπj (i) Sd MπTi (j)
j̸=i

= qd

X

Mπi (j) MπTi (j) = qd

q
X
a=1

j̸=i

8

Ma MaT = q 2 dIm .


Since q 2 d = (r − 1)(dq) = (r − 1)m, this proves A ∈ Sr (rdq) and A2 = (r − 1)mIrm .
For part (1), let t ≥ 2, d = 2t−1 , and let Pd ∈ {0, ±1}d×d be the negacyclic shift matrix
with (Pd )k,k+1 = 1 (1 ≤ k ≤ d − 1), (Pd )d,1 = −1, and 0 elsewhere. Then Pd is a signed
permutation matrix with Pdd = −Id and PdT = Pd−1 = −Pdd−1 . Since xd + 1 = Φ2t (x) is the
2t -th cyclotomic polynomial (irreducible over Q), the map ϕ : Z[ζ2t ] → Md (Z) sending ζ2t 7→ Pd
is an injective ∗-homomorphism (ϕ(z̄) = ϕ(z)T ) mapping every 2t -th root of unity ζ2kt to the
signed permutation matrix Pdk . Applying ϕ entrywise to any BH(q, 2t ) matrix U (U ∗ U = qIq )
produces M = (ϕ(Uab ))qa,b=1 with M T M = ϕ(U ∗ U ) = qIdq . Pairing M with the Sylvester real
⊗(t−1)

symmetric Hadamard matrix Sd = H2
yields A ∈ Sr (2t−1 r(r − 1)).
For part (2), if Cq is any real symmetric conference matrix of order q (CqT = Cq , zero diagonal,
off-diagonal ±1, Cq2 = (q − 1)Iq ), then U := Cq + iIq has entries in {±1, i} ⊂ {±1, ±i} and
satisfies
U ∗ U = (Cq − iIq )(Cq + iIq ) = Cq2 + Iq = qIq ,

0 1 ), M = C ⊗ I + I ⊗ P
so U is a BH(q, 4) matrix. At t = 2 (d = 2, S2 = H2 , P2 = −1
q
2
q
2
0
gives an explicit equality matrix in Sr (2r(r − 1)) for r = q + 1. In particular, Paley’s symmetric
conference matrices of order q = pa + 1 (pa ≡ 1 (mod 4) an odd prime power) resolve all
r = pa + 2 ∈ {7, 11, 15, 19, 27, 31, 39, 43, . . . } (explicitly A84 ∈ S7 (84) and A220 ∈ S11 (220)).
Remark 4.1. Over R, the signed-permutation block construction of Theorem 1.4 (and the real
case of Lemma 3.1) cannot produce even r ≥ 4, i.e. odd q = r − 1 ≥ 3 (whereas q = 1, r = 2
trivially works, and over C Lemma 3.1 with Fq handles every odd q). Indeed, for any q ≥ 2
and any q × q block-orthogonal matrix
M = (Pab ) of d × d signed permutation matrices, the offPq
T P = 0 sums q signed permutation matrices; summing
diagonal orthogonality equation c=1 Pc1
c2
across any single row adds q nonzero signs from {−1, +1}, which is congruent to q (mod 2)
and can vanish only when q is even. Solving even r ≥ 4 over Sr therefore requires a genuinely
different mechanism.

5

Golden Doubling and Pauli Disjoint-Support Lifting

We now prove Theorem 1.5, resolving infinite families in both even residue classes r ≡ 4 (mod 8)
and non-conference r ≡ 2 (mod 4).
Lemma
8 × 8 Commuting Hadamard-Bipartite Gadget). Let H4 = H2 ⊗ H2 ,
 5.1 (Explicit

0 H4
A2 =
, and
H4 0


−1 −1 −1 1 −1 −1 1 −1
−1 −1 −1 1
1
1 −1 1 


−1 −1 1 −1 1 −1 −1 −1


1
1 −1 1
1 −1 −1 −1

.
H8 := 
1
1 −1 −1 −1 1 
−1 1

−1 1 −1 −1 −1 1 −1 −1


 1 −1 −1 −1 −1 −1 −1 1 
−1

1

−1 −1

1

−1

1

1

Then A2 ∈ S2 (8) satisfies A22 = 4I8 , H8 is a real symmetric Hadamard matrix (H8T = H8 ,
H82 = 8I8 ), and H8 commutes with A2 : H8 A2 = A2 H8 .
Proof. Direct integer matrix multiplication
verifies H8T = H8 , H82 = 8I8 , and H8 A2 = A2 H8 .

V
Structurally, partitioning H8 = VUT W
into 4 × 4 blocks (with U T = U and W T = W ), the
commutation condition H8 A2 = A2 H8 is equivalent to the pair of linear constraints
1
W = H4 U H4 ,
4

(V H4 )T = V H4 ,
9


while H82 = 8I8 requires U 2 + V V T = 8I4 and U V + V W = 0. Crucially, the blocks U, V, W
cannot themselves be 4 × 4 Hadamard matrices (an exhaustive check confirms zero solutions
with U, V, W Hadamard); instead, U has rank-2-like squared Gram matrix U 2 whose off-diagonal
entries cancel precisely against V V T , with U H4 = H4 W and symmetric V H4 . All entries and
identities are kernel-checked in our companion Lean 4 formalization.
Proof of Theorem 1.5. Part (1). Let (A1 , D1 ) be an anticommuting-diagonal r-partite pair of
order n1 = rm1 , so AT1 = A1 , D1T = D1 , A21 = (r − 1)m1 In1 , D1 = diag(K1 , . . . , Kr ) (aligned
with the r-partite partition of A1 ) with Ki2 = m1 Im1 (D12 = m1 In1 ), and A1 D1 + D1 A1 = 0.
With (A2 , H8 ) from Lemma 5.1, define the 8rm1 × 8rm1 matrix
Araw := A1 ⊗ H8 + D1 ⊗ A2 .

(7)

Symmetry is immediate: ATraw = AT1 ⊗ H8T + D1T ⊗ AT2 = Araw . Because A1 D1 + D1 A1 = 0 and
H8 A2 = A2 H8 , the cross terms cancel identically:
A2raw = (A21 ⊗ H82 ) + (D12 ⊗ A22 ) + (A1 D1 ⊗ H8 A2 + D1 A1 ⊗ A2 H8 )

= (r − 1)m1 · 8 + m1 · 4 I8rm1 + (A1 D1 + D1 A1 ) ⊗ (H8 A2 )
= (8r − 4)m1 I8rm1 = (2r − 1)(4m1 )I8rm1 .
Index the rows and columns of Araw by quadruples (p1 , u1 , p2 , u2 ) ∈ [r] × [m1 ] × [2] × [4], where
(p1 , u1 ) indexes A1 and D1 (part p1 , local index u1 ) and (p2 , u2 ) indexes A2 and H8 (part p2 ,
local index u2 ). Assign each index to one of 2r parts labeled by the pair (p1 , p2 ) ∈ [r] × [2], each
of size 4m1 :
 If p1 =
̸ q1 , then (D1 )(p1 ,u1 ),(q1 ,v1 ) = 0, whereas (A1 )(p1 ,u1 ),(q1 ,v1 ) and (H8 )(p2 ,u2 ),(q2 ,v2 ) belong
to {−1, +1}, so the entry of Araw is in {−1, +1}.
 If p1 = q1 and p2 =
̸ q2 , then (A1 )(p1 ,u1 ),(q1 ,v1 ) = 0, while (D1 )(p1 ,u1 ),(p1 ,v1 ) = (Kp1 )u1 ,v1 and
(A2 )(p2 ,u2 ),(q2 ,v2 ) both lie in {−1, +1}, so the entry of Araw lies in {−1, +1}.
 If p1 = q1 and p2 = q2 , then both A1 and A2 vanish, so the entry of Araw is 0.

e ∈ S2r (8rm1 ) satisfyPermuting indices by (p1 , u1 , p2 , u2 ) 7→ (p1 , p2 , u1 , u2 ) therefore produces A
2
e = (2r − 1)(4m1 )I8rm .
ing A
1

1 −1
1
Part (2). Let H2 = 11 −1
and B2 = −1
−1 . Both are real symmetric Hadamard matrices
of order 2 and satisfy H2 B2 = 20 −2
= −B2 H2 . For any real symmetric conference matrix Cs
0
of order s (Cs2 = (s − 1)Is ), set A1 := Cs ⊗ H2 and D1 := Is ⊗ B2 (part size m1 = 2, order 2s,
with the s diagonal blocks of D1 aligned to the s parts of A1 ). Then A21 = 2(s − 1)I2s , D12 = 2I2s ,
and
A1 D1 = Cs ⊗ (H2 B2 ) = −Cs ⊗ (B2 H2 ) = −D1 A1 .
Hence (A1 , D1 ) is anticommuting-diagonal, and part (1) yields an equality matrix in S2s (16s)
for every symmetric conference order s ∈ {2, 6, 10, 14, 18, 26, . . . }, so that r = 2s covers
{4, 12, 20, 28, 36, 52, 60, . . . }. At s = 2 (with C2 = ( 01 10 )), this gives the explicit 32 × 32
2 = 24I .
matrix P32 ∈ S4 (32) with P32
32
Part (3). Let t ≥ 1, set h := 2t and r0 := h + 1, and denote the columns of Hh = H2⊗t by
0
u0 , u1 , . . . , uh−1 ∈ {−1, +1}h . Define Z2 = 10 −1
and X2 = ( 01 10 ). For each a ∈ {0, 1, . . . , h − 1}
Pt−1
s
with binary expansion a = s=0 as 2 (as ∈ {0, 1}), define the h × h symmetric Pauli word
Qa := Wat−1 ⊗ · · · ⊗ Wa0 ,

W0 := Z2 ,

W1 := X2 .

Three properties follow immediately by induction on t (from Z2 , X2 at t = 1):
(a) Every Qa is symmetric with entries in {−1, 0, +1} and satisfies Q2a = Ih .
10


(b) The supports of Q0 , . . . , Qh−1 partition [h] × [h] disjointly (the support of Qa consists of
all pairs (x, y) ∈ {0, 1}t × {0, 1}t with bitwise XOR x ⊕ y = a).
(c) Writing ā := h − 1 − a (bitwise complement), we have Hh Qa = Qā Hh and Qa Hh = Hh Qā
for every a ∈ {0, . . . , h − 1} (since H2 Z2 = X2 H2 and H2 X2 = Z2 H2 ).
Now identify the r0 = 2t + 1 parts with Z/r0 Z. Because r0 is odd, the ordered pairs (i, j) (i =
̸ j)
decompose cleanly by cyclic differences d ∈ {1, . . . , h/2}: for every d ∈ {1, . . . , h/2} and every
i ∈ Z/r0 Z, let j ≡ i + d (mod r0 ) and assign
ℓ(i, j) := d − 1,

s(i, j) := +1,

ℓ(j, i) := h − d = d − 1,

s(j, i) := −1.

Since r0 = h + 1, the h/2 out-edges and h/2 in-edges at every vertex i cover all j ̸= i without
overlap, and j 7→ ℓ(i, j) is a bijection from (Z/r0 Z) \ {i} onto {0, 1, . . . , h − 1}. Moreover, for
every i ̸= j, ℓ(j, i) = ℓ(i, j) and s(j, i) = −s(i, j).
Set m1 := h2 = 4t and define the r0 m1 × r0 m1 symmetric block matrices A = (Bij ) and
D = diag(K0 , . . . , Kr0 −1 ) by
X


Bii := 0,
Bij := uℓ(i,j) uTℓ(j,i) ⊗ Hh (i ̸= j),
Ki :=
s(i, j) uℓ(i,j) uTℓ(i,j) ⊗ Qℓ(i,j) .
j̸=i

Observe that A is the tensor product of the Rank-1 Real Hadamard matrix of Lemma 3.1 (for Hh
with bijections πi = ℓ(i, ·)) with Hh , so A ∈ Sr0 (r0 h2 ) satisfies A2 = h3 Ir0 h2 = (r0 − 1)m1 Ir0 m1 .
For each Ki :
 Symmetry and (±1) entries: each summand is symmetric, every ua uTa has entries in {±1},
and by (b) the matrices Q0 , . . . , Qh−1 have pairwise disjoint supports covering [h] × [h]
with nonzero entries in {±1}; thus every entry of Ki lies in {−1, +1}.
 Hadamard property: writing sa := s(i, j) for the unique j ̸= i with ℓ(i, j) = a and using
uTa ub = hδab , s2a = 1, and Q2a = Ih ,

Ki2 =

h−1
X

sa sb (ua uTa ub uTb ) ⊗ (Qa Qb )

a,b=0

=

h−1
X
(hua uTa ) ⊗ Ih = h(Hh HhT ) ⊗ Ih = h2 Ih2 = m1 Im1 .
a=0

 Anticommutation AD = −DA: for every i ̸= j, let a = ℓ(i, j) and b = ℓ(j, i) = ā. By
uTc ua = hδca and (c),


Ki Bij = s(i, j) hua uTb ⊗ (Qa Hh ) = s(i, j) hua uTb ⊗ (Hh Qā )

= −s(j, i) hua uTb ⊗ (Hh Qb ) = −Bij Kj .

Thus (A, D) is an anticommuting-diagonal r0 -partite pair of order (2t + 1)4t . Applying part (1)
yields an equality matrix in Sr (8(2t + 1)4t ) for r = 2r0 = 2t+1 + 2.
Finally, check the Belevitch obstruction modulo 9: since 26 = 64 ≡ 1 (mod 9), for every
k ≥ 0 we have 26k+1 + 1 ≡ 3 (mod 9) and 26k+5 + 1 ≡ 6 (mod 9). Hence for every t ≡ 0 or 4
(mod 6) (t ≥ 4), the integer r − 1 = 2t+1 + 1 is divisible by 3 but not by 9, so its 3-adic valuation
is v3 (r − 1) = 1 (odd). Similarly, at t = 8 (t ≡ 2 (mod 6)), r = 514 has r − 1 = 513 = 33 · 19
with odd valuations at both 3 ≡ 3 (mod 4) and 19 ≡ 3 (mod 4). By Fermat’s two-square
theorem, r − 1 is not a sum of two squares, and by Belevitch’s theorem [1, 13], no real symmetric
conference matrix of order r = 2t+1 + 2 exists. Combining with Proposition 2.1(2) completes the
proof.
11


6

Finite-Order Obstructions and Minimum Equality Orders

We now prove Theorem 1.7, establishing exact finite-order obstructions toward Nikiforov’s
Problem 2.17.
Proof of Theorem 1.7. Part (1). Suppose A = (aij ) ∈ C3 (3) is an equality matrix. Then each
part has size m = 1, so a11 = a22 = a33 = 0, every off-diagonal entry satisfies |aij | = 1, and
AA∗ = 2I3 . Taking the (1, 2) entry of AA∗ gives
0 = (AA∗ )12 = a11 a21 + a12 a22 + a13 a23 = a13 a23 ,
contradicting |a13 a23 | = 1. Since A6 ∈ S3 (6) ⊂ R3 (6) ∩ H3 (6) ⊂ C3 (6) achieves equality at n = 6,
we obtain nmin (3) = 6 across all four classes.
Part (2). Let A ∈ Rr (rm) satisfy AAT = (r − 1)mIrm with parts N1 , . . . , Nr of size m.
(a) If m = 1, then A has zero diagonal and ±1 off-diagonal entries; any two distinct rows
overlap in r − 2 nonzero columns, so their inner product is a sum of r − 2 integers in
{−1, +1} and can vanish only if 2 | (r − 2), i.e. 2 | r. When A = AT , A is a real symmetric
conference matrix of order r, so r ≡ 2 (mod 4) and r − 1 is a sum of two squares by
Belevitch’s theorem [1, 13].
(b) If m ≥ 2, then two distinct rows in the same part N1 overlap in (r − 1)m nonzero columns,
forcing 2 | (r − 1)m; two rows in distinct parts N1 , N2 overlap in (r − 2)m nonzero columns,
forcing 2 | (r − 2)m. Subtracting yields 2 | m.
(c) If m ≥ 3, choose three distinct rows u, v, w
Pin N1 . On the
P N := (r − 1)m
P coordinates
j∈
/ N1 , we have uj , vj , wj ∈ {−1, +1} and j ∈N
=
=
u
v
u
w
/ 1 j j
j ∈N
/ 1 j j
j ∈N
/ 1 vj wj = 0.
For each j ∈
/ N1 , (1 + uj vj )(1 + uj wj ) ∈ {0, 4} is divisible by 4, and expands as
(1 + uj vj )(1 + uj wj ) = 1 + uj vj + uj wj + vj wj .
Summing over all N = (r − 1)m coordinates j ∈
/ N1 yields 4 | (r − 1)m. When r is even,
r − 1 is odd, forcing 4 | m.
Part (3). For r = 4, part (2)(a) rules out S4 (4) (4 ̸≡ 2 (mod 4)) and part (2)(b) rules out
S4 (12) (m = 3 is odd). It remains to prove that no equality matrix exists in S4 (8) (m = 2).
Suppose for contradiction that A = (Bij )4i,j=1 ∈ S4 (8) satisfies A2 = 6I8 , where Bii = 0,
T , and B ∈ {−1, +1}2×2 for all i ̸= j. For any 2 × 2 matrix M ∈ {−1, +1}2×2 , let
Bji = Bij
ij
ρ(M ) ∈ {−2, 0, +2} be the inner product of its two rows and γ(M ) ∈ {−2, 0, +2} be the inner
product of its two columns. A direct check of the 16 matrices shows that ρ(M ) = 0 if and
only if γ(M ) = 0 (in which case M is a 2 × 2 Hadamard matrix with M M T = M T M = 2I2 ),
and otherwise ρ(M ), γ(M ) ∈ {−2, +2} (in which case rank(M ) = 1 and M = uv T for some
u, v ∈ {−1, +1}2 ).
P
T = 6I reads
For each i ∈ {1, 2, 3, 4}, the off-diagonal entry of (A2 )ii = j̸=i Bij Bij
2
X
ρ(Bij ) = 0.
j̸=i

Since each summand lies in {−2, 0, +2}, the number of rank-1 blocks Bij incident to i is either 0
or 2. Let Γ be the simple graph on {1, 2, 3, 4} whose edges are the pairs {i, j} with rank(Bij ) = 1.
Since every vertex of Γ has degree 0 or 2, the graph Γ is isomorphic to one of exactly three
4-vertex graphs: ∅, C4 , or K3 ⊔ K1 .
Case 1: Γ = ∅. All six blocks Bij (1 ≤ i < j ≤ 4) are 2 × 2 Hadamard matrices, so
Qij := √12 Bij ∈ O(2) satisfies QTij Qij = Qij QTij = I2 . The off-diagonal equations (A2 )12 =
(A2 )13 = (A2 )14 = 0 yield
Q13 QT23 + Q14 QT24 = 0,

Q23 = −QT12 Q14 QT34 ,
12

Q24 = −QT12 Q13 Q34 .


Substituting QT23 = −Q34 QT14 Q12 and QT24 = −QT34 QT13 Q12 into the first equation and rightmultiplying by −QT12 gives
Q13 Q34 QT14 + Q14 QT34 QT13 = 0.
T
Setting W := Q13 Q34 QT14 ∈ O(2),
 we obtain W + W = 0. The only skew-symmetric orthogonal
0
1
2 × 2 matrices are W = ± −1 0 . Thus

√

T
B13 B34 B14
=2

√ 
0√ 2 2
2W = ±
,
−2 2
0


√
which is impossible because the left-hand side is an integer matrix while 2 2 ∈
/ Z.
Case 2: Γ ∼
= C4 . Relabeling parts if necessary, suppose {1, 2}, {2, 3}, {3, 4}, {4, 1} are the
edges of Γ, so B12 , B23 , B34 , B41 have rank 1 while B13 and B24 are 2 × 2 Hadamard matrices.
At each vertex i ∈ {1, 2, 3, 4}, the two incident rank-1 blocks have ρ-values summing to 0,
2
hence their left column vectors in {−1, +1}2 are orthogonal. Writing ui , u⊥
i ∈ {−1, +1} for an
orthogonal pair at each vertex i, the four rank-1 blocks take the form
B12 = u1 uT2 ,

T
B23 = u⊥
2 u3 ,

T
B34 = u⊥
3 u4 ,

⊥ T
B41 = u⊥
4 (u1 )

⊥ ⊥
(absorbing signs into u1 , u⊥
2 , u3 , u4 , each of which appears in only one block). Now examine the
2
T + B B T = 0:
(1, 2) block equation (A )12 = B13 B23
14 24


T
⊥
⊥ T
B13 u3 (u⊥
.
2 ) = −u1 B24 u4

(8)

Because B13 is a 2 × 2 Hadamard matrix and u3 ∈ {−1, +1}2 , one row of B13 is ±uT3 (inner
T
product ±2) and the other row is ±(u⊥
3 ) (inner product 0). Hence B13 u3 ∈ {±2e1 , ±2e2 }, and
⊥
similarly B24 u4 ∈ {±2e1 , ±2e2 }. Consequently, the left-hand side of (8) has one zero row and
one row of entries ±2 (no zero column), whereas the right-hand side has one zero column and
one column of entries ±2 (no zero row), a contradiction.
Case 3: Γ ∼
= K3 ⊔ K1 . Relabeling parts if necessary, suppose the triangle is {1, 2, 3} and
the isolated vertex is 4, so B12 , B13 , B23 have rank 1 while B14 , B24 , B34 are 2 × 2 Hadamard
matrices. At each vertex i ∈ {1, 2, 3}, the two incident rank-1 blocks have orthogonal left column
2
⊥
vectors ui , u⊥
i ∈ {−1, +1} . Absorbing the signs of B12 and B13 into u1 and u1 , we may write
B12 = u1 uT2 ,

T
B13 = u⊥
1 u3 ,

⊥ T
B23 = ε u⊥
2 (u3 )

for some ε ∈ {−1, +1}. Computing the (1, 2) block of A2 gives
 ⊥ T
T
T
T ⊥
T
T
0 = (A2 )12 = B13 B23
+ B14 B24
= ε u⊥
1 u3 u3 (u2 ) + B14 B24 = B14 B24 ,
T
because uT3 u⊥
3 = 0. However, B14 and B24 are 2×2 Hadamard matrices, so det(B14 B24 ) = ±4 ̸= 0
T
(and in particular B14 B24 ̸= 0), a contradiction.
In contrast, the 4 × 4 Paley skew-symmetric conference matrix C4 satisfies C4T C4 = 3I4
(hence C4 ∈ R4 (4)) and C4 ⊗ H2 ∈ R4 (8) satisfies (C4 ⊗ H2 )T (C4 ⊗ H2 ) = 6I8 , while P32 ∈ S4 (32)
achieves symmetric equality by Theorem 1.5(2).

7

Computational and Formal Verification

All constructions, matrix identities, cyclotomic calculations, and obstructions in this paper
are independently checked across four layers in our public MIT-licensed companion repository
(https://github.com/lluiseriksson/nikiforov-multipartite-trace-norm):

13


1. Exact zero-float arithmetic (verify/verify zero float.py): Pure Python exact integer
and cyclotomic polynomial arithmetic (Z[x]/(Φr−1 (x))), self-audited by AST inspection
to contain zero floating-point literals, zero float() calls, and zero floating-point imports.
Verifies Theorem 1.2 in Z[ζr−1 ] for r = 2, . . . , 10; Theorem 1.3 for r = 3, 5, 9, 13 (orders
6, 20, 72, 156) and simple tripartite graphs G6 , G12 ; Theorem 1.4 for negacyclic representations d = 2, 4, 8, full matrices A84 (r = 7) and A220 (r = 11), and block-orthogonality
for r = 15, 19; Theorem 1.5 for (A2 , H8 ), P32 (r = 4), P96 (r = 12), P160 (r = 20),
Pauli disjoint-support identities for t = 1, 2, 3, 4, full Golden pairs at t = 1, 2, and Belevitch mod-9 obstructions (r = 34, 130, 2050, 8194, . . . ); Table 1 skew-conference witnesses
C4 , C8 , C12 , C16 , C20 ; and Theorem 1.7(3) via an exhaustive search over S4 (8) normalized
without loss of generality by negating rows and columns in parts 2, 3, 4 so that row 1 of
each of B12 , B13 , B14 equals (1, 1) (0 solutions found).
2. High-precision numerical verification (verify/hp check.py): 55-digit mpmath eigendecompositions verifying trace and Schatten p-norms (p = 1, 4/3, 3/2) to tolerance 10−45 for
Theorem 1.2 (r = 2, . . . , 7), tripartite simple graphs G6 , G12 , G24 , P32 , G32 , A84 , and Ag3 .
3. Adversarial test suite (tests/test verify.py): pytest -W error (12 tests) including
adversarial negative controls (sign flips, nonzero diagonal blocks, asymmetric perturbations,
non-anticommuting D1 , skew-conference C4 tested for symmetry, and mismatched r).
4. Lean 4.36.0 Init-only formalization (lean/): Built with -DwarningAsError=true, zero
sorry, zero admit, zero native decide, and all 22 audited theorems depending strictly
on axioms within {propext, Quot.sound} (no Classical.choice). Formally proved in
Lean 4 are: the parametric real parity theorems (2 | N and 4 | N of Theorem 1.7(2)); the
order-3 complex obstruction (Theorem 1.7(1)); the Belevitch mod-9 infinite family theorem
(3 ∥ (2t+1 +1) for all t = 6k, 6k+4); the parametric Golden Doubling algebraic identity (A1 ⊗
H2 + D1 ⊗ A2 )2 = (w1 h2 + d1 w2 )I for arbitrary commuting/anticommuting matrix tuples
2 = 24I ); the parametric Monomial(A1 , D1 , A2 , H2 ) (specialized to H2 = H8 to prove P32
32
Hadamard block-lift symmetry and orthogonality theorem for arbitrary (r, q, m, d) (covering
the core algebra of Theorems 1.3 and 1.4); kernel-checked A6 , (A2 , H8 ), P32 , and 2 × 2
Pauli and J2 identities; and the three 2 × 2 block lemmas underlying Cases 1, 2, and 3 of
the S4 (8) obstruction. (The asymptotic PNT reduction of Proposition 2.1, the complex
DFT instantiation of Lemma 3.1, the general-t Pauli family, and the outer graph-case
assembly of S4 (8) are proved analytically in the manuscript and checked across finite
instances in Python.)

8

Open Questions

Two natural problems remain open following our resolution of cr , hr for all r ≥ 2 and sr across
all four residue classes modulo 4:
p
1. Complete determination of sr for all r ≥ 2: Does sr = 1 − 1/r hold for every integer
r ≥ 2? The smallest unresolved order is r = 8 (followed by r = 16 and r = 22; over
non-symmetric real matrices Rr , r = 8 and r = 16 are solved by skew conference matrices,
leaving r = 22 as the smallest unresolved order under unconditional Paley and Sylvester
constructions).
2. Minimum symmetric order for r = 4: Theorem 1.7(3) rules out m ∈ {1, 2, 3} (n ∈ {4, 8, 12})
in S4 , while P32 attains m = 8 (n = 32). Does an equality matrix exist in S4 (16) (m = 4)?

14


References
[1] V. Belevitch, Theory of 2n-terminal networks with applications to conference telephony,
Electr. Commun. 27 (1950), pp. 231 to 244.
[2] A. T. Butson, Generalized Hadamard matrices, Proc. Amer. Math. Soc. 13 (1962), pp. 894
to 898.
[3] R. Craigen and H. Kharaghani, Hadamard matrices and Hadamard designs, in Handbook
of Combinatorial Designs, 2nd ed., C. J. Colbourn and J. H. Dinitz (eds.), Chapman and
Hall/CRC, 2006, pp. 273 to 280.
[4] H. Davenport, Multiplicative Number Theory, 3rd ed., revised by H. L. Montgomery,
Graduate Texts in Mathematics 74, Springer, New York, 2000.
[5] A. V. Geramita and J. Seberry, Orthogonal Designs: Quadratic Forms and Hadamard
Matrices, Lecture Notes in Pure and Applied Mathematics 45, Marcel Dekker, New York,
1979.
[6] I. Gutman, The energy of a graph, Ber. Math.-Stat. Sekt. Forschungszent. Graz 103 (1978),
pp. 1 to 22.
[7] Y. J. Ionin and H. Kharaghani, Balanced generalized weighing matrices and conference
matrices, in Handbook of Combinatorial Designs, 2nd ed., C. J. Colbourn and J. H. Dinitz
(eds.), Chapman and Hall/CRC, 2006, pp. 306 to 313.
[8] J. H. Koolen and V. Moulton, Maximal energy graphs, Adv. Appl. Math. 26 (2001), pp. 47
to 52.
[9] J. H. Koolen and V. Moulton, Maximal energy bipartite graphs, Graphs Combin. 19 (2003),
pp. 131 to 135.
[10] V. Nikiforov, The trace norm of r-partite graphs and matrices, arXiv:1502.04342 (2015).
[11] V. Nikiforov, Beyond graph energy: norms of graphs and matrices, Linear Algebra Appl.
506 (2016), pp. 82 to 138 (arXiv:1510.02850).
[12] R. E. A. C. Paley, On orthogonal matrices, J. Math. Phys. 12 (1933), pp. 311 to 320.
[13] J. H. van Lint and J. J. Seidel, Equilateral point sets in elliptic geometry, Indag. Math. 28
(1966), pp. 335 to 348.

15
