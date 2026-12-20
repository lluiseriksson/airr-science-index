# Orthogonal quantum Latin squares of maximal cardinality in every sufficiently large order

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/](https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/ARR-2026-7GER0KBCHX86ATWM-v1.pdf](https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/ARR-2026-7GER0KBCHX86ATWM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7GER0KBCHX86ATWM` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Sergio Hernandez Lopez
- **Subjects:** Combinatorics, Quantum information, Formalized mathematics
- **Keywords:** quantum Latin squares, mutually orthogonal quantum Latin squares, maximal cardinality, Wilson construction, combinatorial designs, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.22/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267ger0kbchx86atwm.v1](https://n2t.net/ark:/77985/a1arr20267ger0kbchx86atwm.v1)

## How to Cite

> Sergio Hernandez Lopez (2026). Orthogonal quantum Latin squares of maximal cardinality in every sufficiently large order. AIRR.SCIENCE, ARR-2026-7GER0KBCHX86ATWM (v1). https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/

```bibtex
@article{arr_2026_7ger0kbchx86atwm,
  author  = {Sergio Hernandez Lopez},
  title   = {{Orthogonal quantum Latin squares of maximal cardinality in every sufficiently large order}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7GER0KBCHX86ATWM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7GER0KBCHX86ATWM/},
}
```

## Abstract

A quantum Latin square of order n has an orthonormal basis on each row and column. Its cardinality is maximal if all n² entries represent different rays. We prove that for every fixed r ≥ 2 there exist r pairwise orthogonal squares of maximal cardinality in every sufficiently large order. Here orthogonality means that the cellwise tensor products form an orthonormal basis. We construct the squares on three factors, then combine arrays sharing a blank subsquare. An elementary sieve gives the explicit sufficient condition n ≥ 2²⁰(2r)¹⁰⁰. A sharper sieve gives a uniform lower bound of order n^(5/114) on the largest family size. Conversely, we show that this size is at most n/3 and is O(nloglog n/log n). For pairs we give explicit examples of orders 27 and 32, a direct argument for every order at least 5639 and a finite certificate reducing this threshold to 1239. We exclude orders two through nine by a combination of finite enumeration and subspace arguments. The minimum therefore lies between 10 and 27. It is exactly 27 within the three-factor model used for the construction. Lean proofs cover the polynomial threshold, the pair constructions including the bound 1239, and both upper bounds.

## Full Text

Orthogonal quantum Latin squares of maximal
cardinality in every sufficiently large order
Sergio Hernandez Lopez
Independent researcher
17 December 2026
Abstract. A quantum Latin square of order n has an orthonormal basis on each row and column.
Its cardinality is maximal if all n2 entries represent different rays. We prove that for every fixed
r ≥ 2 there exist r pairwise orthogonal squares of maximal cardinality in every sufficiently large order.
Here orthogonality means that the cellwise tensor products form an orthonormal basis. We construct
the squares on three factors, then combine arrays sharing a blank subsquare. An elementary sieve
gives the explicit sufficient condition n ≥ 220 (2r)100 . A sharper sieve gives a uniform lower bound
of order n5/114 on the largest family size. Conversely, we show that this size is at most n/3 and is
O(n log log n/ log n). For pairs we give explicit examples of orders 27 and 32, a direct argument for
every order at least 5639 and a finite certificate reducing this threshold to 1239. We exclude orders two
through nine by a combination of finite enumeration and subspace arguments. The minimum therefore
lies between 10 and 27. It is exactly 27 within the three-factor model used for the construction. Lean
proofs cover the polynomial threshold, the pair constructions including the bound 1239, and both
upper bounds.
2020 Mathematics Subject Classification. Primary 05B15. Secondary 81P45, 11N36.
Keywords. Quantum Latin square, orthogonal array, transversal design, unitary matrix.

1

Introduction

A classical Latin square arranges n symbols in an n by n grid so that every row and column
contains every symbol once. In quantum language the symbols can be represented by an
orthonormal basis. Each state then occurs n times. At the opposite extreme one can ask for
a different state in every cell while retaining an orthonormal basis on every line. The extra
difficulty in doing this twice is that the two states at a cell, taken together, must distinguish
it perfectly from all the other cells.
Formally, a quantum Latin square of order n is an array (vxy ) of unit vectors in Cn whose
rows and columns are orthonormal bases [15]. We count entries up to scalar phase, so the state
of a cell is its one-dimensional complex subspace or ray. A square has maximal cardinality if it
represents n2 distinct rays. Throughout, maximal refers to this property of each square. Two
squares v, w are orthogonal if the vectors vs ⊗ ws , indexed by cells s, form an orthonormal
basis of Cn ⊗ Cn [16]. Equivalently,
⟨vs , vt ⟩⟨ws , wt ⟩ = 0

for all distinct cells s, t.

For classical symbols this recovers the condition that each ordered pair occurs once.
Write Mr (n) for the existence of r pairwise orthogonal maximal squares of order n, and
Cr (n) for the existence of r mutually orthogonal classical Latin squares of that order. We
allow Mr (1) and Cr (1) as one-cell ingredients for every r. For n ≥ 2 let Qmax (n) denote the
largest attainable family size, interpreted as zero if no maximal square exists. A support
argument below proves finiteness.
For a single square, Zhang and Cao [20] proved existence at composite and sufficiently
large orders, and Zang, Zheng, Tian and Shan [19] gave a construction for every n ≥ 4. For
several squares the product basis imposes a further restriction on every pair of cells. Lv,
Zhang and Cao [12, §5] ask for the smallest order n ≥ 2 admitting an orthogonal maximal
pair and whether all sufficiently large orders admit such a pair. Their constructions include
1


Orthogonal quantum Latin squares of maximal cardinality

§1

order 64, its multiples and families obtained from two fields. The following theorem answers
their second question for any prescribed family size.
Theorem 1.1. For every integer r ≥ 2, Mr (n) holds for every sufficiently large n. In
particular, it suffices to have
n ≥ 220 (2r)100 .
For some absolute c > 0 and all sufficiently large n,
Qmax (n) ≥ c n5/114 .
Theorem 1.2. The property M2 (n) holds for n = 27, 32 and for every n ≥ 1239. It fails for
every 2 ≤ n ≤ 9 by a computer-assisted exclusion. Consequently the least order of a pair lies
in [10, 27].
The existence threshold and the least individual order are different parameters. Neither
endpoint 1239 nor 27 is asserted to be best possible. In particular, the unrestricted problem
at order 10 is open in this work. Appendix B shows that 27 is optimal if one square uses all
rays of the three-factor formula (3.1), even when its partner is allowed to repeat rays.
Our upper bounds use the dimensions of the spans of the one-dimensional projections
defined by the cells. In particular, the proportion of the classical upper bound n − 1 attainable
by a family of maximal squares tends to zero.
Theorem 1.3. For all n ≥ 2 we have 3Qmax (n) ≤ n. As n → ∞,
Qmax (n) ≤

)︁
n (︁
log log n − log log log n + O(1) .
log n

Before the proof in Section 6, we give a short elementary estimate. It uses two ways of
expanding a given cell, once along a row and once along a column. This estimate suffices to
exclude a pair through order six and also admits a formal proof.
Proposition 1.4. For n ≥ 2 every family counted by Qmax (n) satisfies
5r < 2(n − 1).
In particular a maximal pair requires n ≥ 7.
Proof. Fix a cell and consider a single maximal square. Write x for its entry and remove its
row and column. On the remaining m by m grid, m = n − 1, put
wij = |⟨vij , x⟩|2 .
Each row and column sum is one by Parseval, since the omitted entries are orthogonal to x.
Let di , ej denote the numbers of positive weights on row i and column j. Each is at least
two, as a one-term expansion would repeat a ray.
If wij > 0, then di and ej cannot both equal two. Indeed, subtract ⟨vij , x⟩vij from x.
The residual is nonzero and the two expansions would make it proportional both to another
entry of row i and to another entry of column j. Those entries occupy different cells. Thus
di + ej ≥ 5 on the support. Writing K for its size, we obtain
2K =

∑︂

wij (di + ej ) ≥ 5m.

i,j

Equality would give degrees 2 and 3, in either order, at the ends of every support edge. At
every vertex the sum of the degrees of its neighbors would then be six. Summing this last
2


Orthogonal quantum Latin squares of maximal cardinality

§2

identity over the 2m vertices counts di +ej = 5 once per edge. Hence 5K = 12m, incompatible
with 2K = 5m for m > 0.
For different squares the supports on this same grid are pairwise disjoint by product
orthogonality. They have total size at most m2 . Summing the strict inequality 2K > 5m
over a nonempty family gives 5rm < 2m2 as required. The empty family also satisfies the
bound.

Strategy and related work
There are two obstacles to passing from isolated examples to all large orders. First, repeating
an entry in two different blocks can destroy maximal cardinality even when every line and
every product basis is correct. Second, products of known orders have restrictive factorizations.
We deal with the first obstacle by moving the vectors within designated subspaces and with
the second by keeping a common blank subsquare through successive constructions. The size
of this hole can absorb a prescribed remainder.
The construction in Section 3 uses only classical squares in three factors. The symbol
used in each Fourier coordinate depends on whether the next coordinate is zero. This cyclic
dependence allows the ray to identify a whole cell. It also forces one of two inner products to
vanish. The character constructions of [12] and the families with classical companions of Ball
and Simoens [2] provide related examples. At order 27 we choose the rows and columns on
the full product, where they need not consume any of the four local symbol directions.
Section 4 develops a quantum version of the weighted construction of Brouwer and van
Rees [6]. Han et al. [10] use related constructions for nonclassical quantum squares. Zhang
and Cao [21, Construction 4.6] give a singular direct product for a maximal square with
a classical companion. Here all specified quantum outputs must have distinct rays. We
keep track of the entire missing tensor subspace to allow another maximal family to fill it.
Section 5 uses first the Chinese remainder theorem and then a sieve to prove Theorem 1.1.
On prime-power cubes, Proposition 7.1 uses this freedom to give ⌊(q + 1)/2⌋ outputs at
order q 3 for every prime power q ≥ 3 except 5. The count is best possible within its specified
model.
Sections 7–9 prove the existence assertions of Theorem 1.2. For the exclusions we study
the zero patterns of transitions between bases, extending the support approach used by Ball
and Simoens at order six [1]. The finite calculations retain necessary conditions only. At order
nine even those conditions are too weak by themselves. Incidence constraints on repeated
subspaces eliminate the remaining patterns.
Later work on the construction of [12] concerns its input groups. Donahue [3] gives
obstructions and examples for abelian and nonabelian groups, and He [4] shows that 27 is
the least order of a nonabelian group satisfying Donahue’s conditions. These results concern
the order of the input group and do not address the existence of pairs in every large order.

2

Methodology

Derivation and scope. The proof of Theorem 1.1 consists of general constructions and
number theory. No finite search is needed. The bound 5639 for pairs uses classical design
results and the explicit constructions below. The smaller sufficient bound 1239 uses a finite
list of deductions and a separate argument for the infinite tail. For the exclusions through
order nine, the search enumerates supports of possible unitary matrices, with exact integer
operations. It makes no discretization of complex amplitudes. An inconclusive branch is
retained. The final contradictions use orthogonality and dimension over C. The restriction at
orders 10 and 11 in Appendix A depends on an additional symmetry assumption.
3


Orthogonal quantum Latin squares of maximal cardinality

§3

Formal verification. The Lean 4 project uses Mathlib. The theorems eventual_hilbert
and effective_hilbert in the namespace QuantumLatin prove eventual existence and the
explicit polynomial threshold of Theorem 1.1. They use orthonormal bases on lines and
in the complex tensor product, and injectivity up to complex scalar multiplication. Both
constructions use only weights zero and one. For the 5/114 exponent the formal argument
assumes the residue avoidance statement proved in Lemma 5.4. Lean also verifies the pairs
of orders 27 and 32, both sufficient thresholds for pairs, Proposition 1.4, inequality (6.4)
and both assertions of Theorem 1.3. In particular pairs_hilbert proves existence for every
n ≥ 1239, including the classical inputs and the continuation to all larger orders. The
exclusions through order nine use separate arguments.
Computational checks. A JavaScript verifier checks each deduction in the positive
certificate. A separate Python verifier checks the deductions and constructs the finite classical
inputs. A third program derives the coverage without reading the certificate. C++ and
Python programs implement the exclusions. Alternative enumerations check the small cases
and the list of initial comparisons at order nine. For each discarded comparison a second
search checks all indicated deletions and the resulting failure of Hall’s condition. A separate
partition test checks the final classification. Appendix C describes what the programs share
and how to reproduce the computations.
Use of AI. The proofs, computations, formalization and draft were developed using AI
under the direction of Sergio Hernandez Lopez. External peer review is pending.
Licence.

© 2026 Sergio Hernandez Lopez. Manuscript licensed under CC BY 4.0.

Data availability. The Lean sources and dependency manifest, the finite certificate,
verification code, residual cases, selected logs and reproduction instructions are available
at https://github.com/droidosergioh/quantum-latin-maximal. The README maps
each claim to its evidence.

3

A construction on three factors

Recall that r mutually orthogonal classical squares of order k give k 2 words
(R, C, L1 , . . . , Lr ),
with each letter in a k-element alphabet. The first two coordinates name the cell. Any two
coordinates specify one word uniquely. Conversely this property gives the squares. For a
finite field of order q, the symbols R + cC with c running through the nonzero field elements
prove Cq−1 (q). Taking coordinates componentwise shows that Cs (a) and Cs (b) imply Cs (ab).
Proposition 3.1. If C2r (nj ) holds for j = 0, 1, 2 with nj ≥ 2, then Mr (n0 n1 n2 ) holds. In
particular Mr (q 3 ) holds for every prime power q ≥ 2r + 1.
Proof. Set N = n0 n1 n2 and read j cyclically modulo three. Label the 2r classical squares in
factor j by (i, b) with 1 ≤ i ≤ r and b ∈ {0, 1}. Write Lj,i,b for their symbols at a local cell,
using integers 0, . . . , nj − 1. A global row or column is a tuple of three local rows or columns,
so a cell specifies one local cell in every factor. Write e(z) = exp(2πiz).

4


Orthogonal quantum Latin squares of maximal cardinality

§4

For square i use the vector whose coordinates are
⎞

⎛

2 t L
∑︂
1
j j,i,[tj+1 ̸=0]
⎠,
√ e⎝
n
N
j
j=0

0 ≤ tj < nj .

(3.1)

Brackets denote an indicator. Every coordinate has modulus N −1/2 , so these are unit vectors.
Write v for one such vector and ej for the triple with a single one at j. Two phase-invariant
ratios give
v(ej )
v(ej + ej+1 )
= e(Lj,i,0 /nj ),
= e(Lj,i,1 /nj ).
v(0)
v(ej+1 )
These two symbols determine the local cell by classical orthogonality. Hence the ray determines
all three cells.
For two cells and a fixed i, let δj,b indicate agreement in symbol Lj,i,b . Form the matrices
(︄

Tj =

1

)︄

1

nj δj,0 − 1 nj δj,1 − 1

.

Their row index is [tj ̸= 0] and their column index is [tj+1 ̸= 0]. Summing the phase difference
over the allowed tj gives exactly the displayed entry. Summation over the eight patterns of
zero and nonzero coordinates therefore gives N times the inner product as tr(T0 T1 T2 ).
An unchanged local cell gives Ej and a change of both symbols gives D, where
(︄

Ej =

)︄

1
1
,
nj − 1 n j − 1

(︄

D=

)︄

1
1
,
−1 −1

Ej D = D2 = 0.

In a common row or column each changed cell gives D in every square. The trace is then zero
for distinct cells, using cyclic invariance and the factor Ej D or D2 . To check a pair of squares,
at each changed cell at most one of their four classical symbols can agree. Thus at least one
of the two matrices there is D. If only some cells change, choose a change immediately after
an unchanged cell. The factor Ej D kills one trace. If all three change, some square has D
at least twice. Two of three cyclic positions are adjacent, giving D2 . This proves product
orthogonality.

4

Maximal arrays with a hole

Definition 4.1. For m ≥ 2 and d ≥ 0, let Ir (m, d) denote the following structure. There
are r arrays of side m + d sharing a blank d by d subsquare in their last rows and columns.
In array i the output space is Ui ⊕ Vi with dimensions m, d. Each filled cell contains a unit
vector. We require the following properties.
1. Every ordinary row and column (one of the first m) is an orthonormal basis of Ui ⊕ Vi .
The filled part of each of the last d rows and columns is an orthonormal basis of Ui .
2. In arrays i ̸= j the cellwise products form an orthonormal basis of
(Ui ⊗ Uj ) ⊕ (Ui ⊗ Vj ) ⊕ (Vi ⊗ Uj ).
3. Within each array the rays in filled cells are all distinct. If d = 1, no filled entry lies
entirely in Vi .
Here m counts the ordinary rows and d is the hole size. In particular Ir (m, 0) = Mr (m).

5


Orthogonal quantum Latin squares of maximal cardinality

§4

For r ≥ 2 an immediate necessary condition is m ≥ 2d. The 2md cells with exactly one
index in the last d positions give orthonormal tensors in Ui ⊗ Uj , of dimension m2 .
The last restriction in Definition 4.1 allows us to move each ray within a part of dimension
at least two. The following finite choice argument also works with more than two summands.
Lemma 4.2 (Separating rays). Let W be a finite orthogonal direct sum of finite-dimensional
complex spaces with fixed orthonormal coordinates. Given a finite list of nonzero vectors,
suppose each has nonzero projection to some summand of dimension at least two. For any
finite set of forbidden rays in an ambient space containing W , there is a direct sum of
unitaries on the summands carrying every listed vector away from all forbidden rays. The
matrices may be chosen with algebraic entries. Distinct rays within the list stay distinct by
invertibility.
Proof. In each summand of dimension s ≥ 2 apply
Fs diag(1, z, . . . , z s−1 ),

(Fs )ab = s−1/2 e(ab/s),

0 ≤ a, b < s.

For a nonzero projected vector every resulting coordinate is a nonzero polynomial in z of
degree at most s − 1. There are finitely many roots to avoid, so a root of unity can be chosen
making all such coordinates nonzero. Choose one suitable summand for each vector. Now
apply diag(1, w, 1, . . . , 1) in every summand of dimension at least two, with the same w. In
its chosen summand the ratio of the second to the first coordinate of each vector is a nonzero
constant times w. Each possible collision thus excludes at most one w. Choose a root of unity
outside this finite set. Both choices can use a grid of roots larger than the corresponding sum
of degree bounds or count of forbidden pairs.
All subsequent applications act on an entire local array in one output at a time. This
preserves its inner products, distinctness within that array and all indicated subspaces,
including tensor subspaces. When inserting multiple local arrays we apply Lemma 4.2
successively with the rays already placed in that output as forbidden rays. Only the
summands used by the new local array need to be moved.
Lemma 4.3 (Deleting and filling). For m ≥ 2, Mr (m + 1) implies Ir (m, 1). If Ir (m, d) and
Mr (d) hold with d ≥ 1, then Mr (m + d) holds.
Proof. Delete the bottom right cell after using one unitary in each output to make its vector
span Vi . The last row and column lose just that direction. Each product basis loses exactly
the direction Vi ⊗ Vj . By maximality no surviving ray lies in the deleted one-dimensional
summand.
Conversely, put the filler in the Vi spaces. It supplies exactly the missing parts of the rows,
columns and product bases. Fix the filler and apply Lemma 4.2 to the original arrays. The
one-dimensional restriction in the definition handles d = 1.

4.1

The weighted construction

Theorem 4.4. Suppose Cr+1 (k) holds. Choose k nonnegative integers d1 , . . . , dk for which
Ir (m, da ) holds for every a. Then
Ir (mk, h),

h=

k
∑︂

da ,

a=1

holds. In particular, zero weights require Mr (m) only when they are used.

6


Orthogonal quantum Latin squares of maximal cardinality

§4

Product subspaces

Grid addresses

L2

C
0

1

2

3

4

E0 E1

0

0

0

1

1

R 2

L1 2

3

3

4

4

E0
E1

1

2

3

4

E0 E1

E0
hole

E1

hole

Figure 1 One word of a master of order five, with two extra groups E0 , E1 of positive sizes. The
three dark blocks on the left hold a local array. Its products form a basis of the direct sum of the
three dark blocks on the right. Individual products need not lie in a single block. Group widths are
schematic.

Proof. Let the classical master words be
(R, C, L1 , . . . , Lr , H).
In each of the first r + 2 coordinates replace each symbol by m ordinary positions. To each
H-value a assign a separate set of da extra positions, shared as labels across all the first r + 2
coordinates. For the output spaces, positions index orthonormal coordinate vectors. Thus
different groups of positions represent orthogonal summands.
For each word with H = a, insert a copy of Ir (m, da ) on its ordinary and extra groups.
The local ordinary rows and columns have labels R, C and the ordinary part of output i has
label Li . Local extra rows, columns and summands use the group for a. No extra-by-extra
address is filled.
Every ordinary-by-ordinary address appears exactly once by the pair (R, C). The pairs
(R, H) and (H, C) give the two kinds of mixed addresses. In a fixed ordinary row, the labels
Li occur once each, as do the labels H. Thus complete local row bases give a full basis. In
a fixed extra row only words with its value of H occur. Their local partial rows are bases
of the ordinary summands, once each by (H, Li ). Using C in place of R proves the column
assertions.
For outputs i, j, each local product basis covers three summands indexed by
(Li , Lj ),

(Li , H),

(H, Lj ),

with a zero-dimensional summand allowed. Each ordered pair of labels occurs exactly once in
its category. Across the words these summands are mutually orthogonal, and their orthogonal
direct sum is exactly (Vi ⊗ Vj )⊥ for the assembled extra spaces. A product vector can have
components in more than one of its three summands. What matters here is the span of each
entire local product basis.
Apply Lemma 4.2 to the local ordinary and extra parts before each insertion. If h = 1,
exactly one group has positive size. Every surviving ray in a local array using that group has
a nonzero ordinary part by the definition of Ir (m, 1). Thus the one-dimensional condition
survives assembly.
For example, let L1 = R + C, L2 = R + 2C and H = C − R modulo five and index groups
from zero. Give positive weights only to H = 0, 1. In Figure 1 the word with (R, C) = (1, 2)
7


Orthogonal quantum Latin squares of maximal cardinality

§5

has (L1 , L2 , H) = (3, 0, 1). In each diagram the extra labels name the groups for those two
values of H. One can take m = 224, d0 = 32, d1 = 64 and then fill the hole of size 96,
obtaining order 1216. Section 9 supplies the weights and 96 = 32 · 3 is covered by scaling.
Corollary 4.5. Suppose Mr (m) and Mr (m + 1) hold, m ≥ 2. If Cr+1 (k), 0 ≤ h ≤ k and
either h = 0 or Mr (h), then Mr (mk + h) holds.
Proof. Use h ones and k − h zeros in Theorem 4.4, then apply Lemma 4.3 if the hole is
nonempty.
Lemma 4.6 (Scaling). For k ≥ 1, if Ir (m, d) and Cr (k) hold, then Ir (km, kd) holds. In
particular Mr (m) and Cr (k) imply Mr (km) for m ≥ 2.
Proof. Use master words (R, C, L1 , . . . , Lr ). Give each symbol in every coordinate its own
ordinary group of size m and extra group of size d. Insert the local arrays using the two
groups of each indicated symbol. For any two different coordinates the symbol pair occurs
once. The local covering on these groups supplies all ordinary-ordinary and both mixed
parts and omits the extra-extra part. This gives address coverage, the bases on lines and the
required product bases. Apply Lemma 4.2. If kd = 1 the input condition is unchanged.

5

All sufficiently large orders

5.1

An elementary proof

Proof of the qualitative part of Theorem 1.1. Fix r. If each primary factor ℓvℓ (t) of an integer
t > 1 is at least r + 2, then Cr+1 (t) follows from finite fields and direct products. Choose
distinct primes p, q > 2r + 1 and set A = p3 , B = q 3 . Proposition 3.1 gives Mr (A) and
Mr (B). For every prime ℓ ≤ r + 1 let eℓ be the least exponent with ℓeℓ ≥ r + 2, and set
∏︁
D = ℓ≤r+1 ℓeℓ , with the product over primes.
Choose the least nonnegative m such that
m≡0

(mod A),

m ≡ −1

(mod BD).

The Chinese remainder theorem applies since gcd(A, BD) = 1. The multiplier m/A is coprime
to D and (m + 1)/B is a multiple of D. We have A ≤ m < ABD, and a multiplier equal to
one is allowed. The primary-factor test and Lemma 4.6 give Mr (m) and Mr (m + 1).
For an arbitrary target n, take the unique 0 ≤ y < mD satisfying
1
0

if ℓ | n,
if ℓ ∤ n

{︄

By ≡ n

(mod m),

y≡

(mod ℓeℓ )

(ℓ | D).

Here gcd(m, BD) = 1. Put h = By and k = (n − h)/m. For positive y, each prime ℓ | D
dividing y has ℓeℓ | y. Thus y passes the primary-factor test, with y = 1 requiring no
multiplication. Thus h = 0 or Mr (h) holds. For every prime ℓ | D the two cases make n − By
nonzero modulo ℓ. Hence k is coprime to D. For n ≥ (m + 1)BmD, we have h < BmD and
k ≥ BmD > h, so Cr+1 (k) holds. Corollary 4.5 finishes the proof.
Remark 5.1. This elementary proof already gives a uniform logarithmic lower bound. Choose
p, q ≤ 4(2r + 1) by Bertrand’s postulate. Since each factor of D is at most (r + 2)2 , the
elementary Chebyshev bound π(x) = O(x/ log x) gives log D = O(r). Hence the sufficient
threshold (m + 1)BmD ≤ A2 B 3 D3 is at most exp(Cr) for an absolute C. Taking r =
⌊C −1 log n⌋ gives Qmax (n) ≫ log n.
8


Orthogonal quantum Latin squares of maximal cardinality

5.2

§5

Two applications of residue avoidance

The exponential cost in the first proof comes from prescribing a single residue modulo each
prime power in D. We now leave all but two classes available at each small odd prime.
Write Av(z, L) if, for every choice of at most two forbidden residues at each odd prime up
to z, there exists an integer in [0, L) avoiding all forbidden residues. Translation then gives
the same conclusion on any interval of L consecutive integers.
Lemma 5.2. Let r ≥ 2, z ≥ 2r and L ≥ 1 be integers. If Av(z, L), then
Mr (n)

(n ≥ 220 z 10 L3 ).

Proof. Call an integer rough if it has no prime divisor at most z. A rough integer greater
than one satisfies C2r by the primary-factor test. Let P be the least power of two greater
than z, and choose primes z < p < 2z < q < 4z by Bertrand’s postulate. Put A = p2 and
B = P q. By the Chinese remainder theorem choose 0 ≤ w < 2AB such that
w≡0

(mod A),

w ≡B−1

(mod 2B).

Thus w = At0 and w + 1 = Bv0 with t0 , v0 both odd. Set
t = t0 + 2Bs,

v = v0 + 2As,

m = At.

At each odd prime up to z both slopes are invertible. We may choose L ≤ s < 2L so that t
and v are rough. Each is greater than one. Now
m = p · p · t,

m+1=P ·q·v

both satisfy Mr by Proposition 3.1. Since t < 4BL, we have m + 1 ≤ 4ABL ≤ 128z 4 L.
Let D′ = q 2 for even n and D′ = P q for odd n. In either case gcd(D′ , m) = 1. Choose
0 ≤ y0 < 2m odd with D′ y0 ≡ n (mod m), using the oddness of m. Put y = y0 + 2ms′ . Since
m is rough, at most two classes of s′ at each small odd prime make either y or n − D′ y zero
modulo that prime. Apply Av(z, L) again to choose L ≤ s′ < 2L avoiding all these classes.
With h = D′ y we have
h ≤ 64z 2 mL,

(m + 1)h ≤ 1282 · 64z 10 L3 ≤ n.

It follows that k = (n − h)/m is an integer at least h > 1. It is odd by the choice of D′ ,
and rough by the exclusions. Thus Cr+1 (k) holds. Also y is rough and greater than one, so
Proposition 3.1 gives Mr (h). Corollary 4.5 applies, including the case h = k.

5.3

An explicit polynomial bound

The next argument gives absolute constants for every family size and can be verified in its
entirety in Lean. We first give a version of Brun’s elementary sieve with the constants needed
here.
Lemma 5.3. For every integer z ≥ 2 we have Av(z, z 30 ).
Proof. For each odd prime p ≤ z let Rp be its set of forbidden residues and put wp = |Rp |/p.
For a set S of these primes write
V (S) =

∏︂

(1 − wp ),

Cb (S) =

p∈S

∏︂
p∈S

9

(1 + bwp ).


Orthogonal quantum Latin squares of maximal cardinality

§5

In [0, X) take the integers congruent to a modulo d, where X, d are positive integers and d is
coprime to every prime under consideration. Write Y = X/d. Let N (S) count those integers
avoiding the forbidden classes for every p ∈ S. The error is E(S) = N (S) − Y V (S). Call S
accurate to δ above M if
|E(S)| ≤ δY V (S)

whenever Y ≥ M

for all such progressions.
Adding a block. Suppose A is accurate to δ ≥ 0 above M , and S is disjoint from A. For
any nonnegative integer k,
|E(A ∪ S)| ≤ Y V (A) δC1 (S) + 4−k C4 (S)
(︁

)︁

(Y ≥ M z k ).

(5.1)

For k = 0 use 0 ≤ N (A ∪ S) ≤ N (A) and V (S) ≤ 1. For S = ∅ the claim follows directly.
Otherwise choose p ∈ S and put T = S \ {p}. From N (A ∪ T ) subtract the counts on
|Rp | progressions of modulus dp, one per forbidden class. The main terms obey the same
subtraction, since the new length parameter is Y /p. Induct on |S|, using depth k in the first
term and k − 1 on the subtracted terms. The latter have Y /p ≥ M z k−1 . On adding absolute
errors the multipliers of C1 (T ) and C4 (T ) are respectively 1 + wp and 1 + 4wp , as required.
√
For S ⊆ ( z, z] we claim

The cost of a block.

C1 (S) ≤ 405V (S),

C4 (S) ≤ 620000V (S).

(5.2)

If z ≤ 8, then S ⊆ {3, 5, 7}. Each factor in the two ratios is at most 5 and 11 respectively,
which suffices. Otherwise every p ∈ S is at least 5. The positive multiples up to z of different
∑︁
primes in S are disjoint, so p∈S ⌊z/p⌋ ≤ z. Also ⌊p/3⌋ is distinct for these primes, since
in each triple 3j, 3j + 1, 3j + 2 at most one entry is a prime above three. These positive
quotients are at most ⌊z/3⌋. Consequently
∑︂

1/p ≤ 4/3.

p∈S

For 0 ≤ x ≤ 1/5 one has
1 + 2x
≤ e9x/2 ,
1 − 2x

1 + 8x
≤ e10x .
1 − 2x

Indeed, replacing the exponentials by their Taylor polynomials of degrees three and two and
clearing denominators gives the nonnegative differences
x

(︂

1
243 3
2 − 8 x

)︂

+ x2

(︂

9
81
8 − 16 x

)︂

,

x2 (30 − 100x).

Using wp ≤ 2/p now bounds the ratios by e6 < 405 and e40/3 < 620000, proving (5.2).
Iteration. We show by strong induction on z ≥ 2 that every set of odd primes up to z is
accurate to
99 −10t
δt =
2
above z 10t+30
(t = 0, 1, . . .).
100
For z = 2, 3 at most one prime is present. The error is at most three by counting the original
progression and at most two subprogressions. Here V ≥ 1/3 and Y ≥ 10 · 210t , as needed.

10


Orthogonal quantum Latin squares of maximal cardinality

§5

√
For z ≥ 4 split the primes into A up to ⌊ z⌋ and the remaining block S. Use the induction
hypothesis for A with t + 1 and (5.1) with k = 5t + 10. The length suffices since
√
z 5t+10 ⌊ z⌋10(t+1)+30 ≤ z 10t+30 .
By (5.2) the error divided by Y V (A ∪ S) is at most
405δt+1 + 620000 4−(5t+10) ≤ δt .
This completes the induction. Take all odd primes up to z, with d = 1, X = z 30 and t = 0.
Since δ0 < 1 and the main term is positive, an integer survives.
Proof of the explicit bound in Theorem 1.1. Use Lemmas 5.2 and 5.3 with z = 2r and L =
z 30 . In particular, if n ≥ 2220 and x = (n/220 )1/100 , then r = ⌊x/2⌋ is at least two and
Qmax (n) ≥ r ≥ x/4.

5.4

An improved asymptotic exponent

For the asymptotic result we use the following sharper form of residue avoidance.
Lemma 5.4. Set α = 64/15. For sufficiently large integers z, prescribe at most two forbidden
residue classes for each odd prime ℓ ≤ z. Every interval of ⌈z α ⌉ consecutive integers contains
an integer avoiding all these classes. The threshold is uniform in the interval and the residue
choices.
Proof. Enlarge the forbidden sets to two distinct classes at each odd prime. Put Z = z + 1,
∏︁
PZ = 2<ℓ<Z ℓ over primes, and X = ⌈z α ⌉. Encode each interval member by the product
of those primes for which it belongs to a forbidden class, keeping multiplicities of identical
products. For d | PZ the number of these products divisible by d is
g(d) =

Xg(d) + rd ,

2ω(d)
,
d

|rd | ≤ 2ω(d) ,

where ω counts distinct prime factors. Indeed the Chinese remainder theorem gives 2ω(d)
classes modulo d, each with a counting error of at most one.
We apply the dimension-two lower-bound sieve of Diamond, Halberstam and Richert [7,
Theorem 9.1], in the form recorded in [8, (20)]. Here the sieve input is a finite multiset with
squarefree-divisor counts Xg(d) + rd . The multiplicative density satisfies 0 ≤ g(ℓ) < 1 at
every prime, with g(2) = 0 and g(ℓ) = 2/ℓ for odd primes. The dimension condition follows
from Mertens’ estimate, uniformly for 2 ≤ w < W ≤ Z,
(1 − g(ℓ))

∏︂

−1

w≤ℓ<W

(︃

≤

log W
log w

)︃2

(1 + O(1/ log w)) .

For odd ℓ the ratio of the individual factor to (1 − 1/ℓ)−2 equals 1 + 1/(ℓ(ℓ − 2)). This also
∏︁
gives V = ℓ|PZ (1 − g(ℓ)) ≍ (log Z)−2 , with absolute constants.
Take u = 4.2666 and Y = Z u , so 2 ≤ Z ≤ Y and log Y / log Z = u. The interval calculation
of Booker and Browning [5, ancillary table, row 2] gives the sifting limit β2 < 4.266451, so
the lower sieve function satisfies f2 (u) > 0. The number of products coprime to PZ is at least
(︄

XV

f2 (u) − O

(︄

(log log Y )2
(log Y )1/6

11

)︄)︄

−2

∑︂
d|PZ
d<Y

4ω(d) |rd |.


Orthogonal quantum Latin squares of maximal cardinality

§6

In this form the dimension is fixed, the constant in the dimension condition is absolute,
and the implicit sieve constant is uniform for our multisets. For squarefree d the weight
8ω(d) counts ordered factorizations into eight positive integers. Summing over the first seven
factors bounds the last term in absolute value by 2Y (1 + log Y )7 . Relative to XV this is
O(z −1/15000 (log z)9 ) since α − u = 1/15000. Thus the lower bound is eventually positive. All
estimates are independent of the choices of residues.
Completion of the proof of Theorem 1.1. Take z = 2r+1 and L = ⌈z 64/15 ⌉. For all sufficiently
large r, Lemmas 5.4 and 5.2 give Mr (n) whenever
n ≥ Cz 114/5 ,

C = 223 ,

since L ≤ 2z 64/15 and 10 + 3(64/15) = 114/5. For a given large n take
r=

⌊︂

5/114
1
3 (n/C)

⌋︂

.

Then 2r + 1 ≤ 3r, and eventually r ≥ 16 (n/C)5/114 . This proves the claimed uniform
bound.

6

An upper bound from subspaces and projections

The other squares in a family limit how many entries of one square can lie in a given subspace.
We will apply this first to planes and then to subspaces of growing dimension.
Lemma 6.1. Let x = (xs ) be a member of a family of r ≥ 1 pairwise orthogonal maximal
quantum Latin squares of order n ≥ 2, and put q = n/(r + 1). For every d-dimensional
subspace W ⊆ Cn , d ≥ 1, and every a ∈ W ,
∑︂

|⟨a, xs ⟩|2 ≤ q d−1 ∥a∥2 .

(6.1)

s: xs ∈W

In particular W contains at most dq d−1 entries.
Proof. For any unit vector f ⊥ xs ,
∑︂

|⟨f, xt ⟩|2 ≥ r + 1.

(6.2)

t: xt ⊥xs

Indeed, for each other square y, expanding f ⊗ ys in the product basis gives
1=

∑︂

|⟨f, xt ⟩|2 |⟨ys , yt ⟩|2 .

t

At t = s the first factor is zero, and elsewhere on the row or column of s the second is zero.
At a contributing cell the second factor is positive, so orthogonality of the product vectors at
s, t gives xt ⊥ xs . The same product orthogonality applied to two other squares y, y ′ makes
their contributing sets disjoint. Dropping the second factors therefore gives at least r − 1,
and the row and column of s each supply one more.
We prove (6.1) by induction. The case d = 1 is maximality. For d ≥ 2 and xs ∈ W , sum
2
(6.2) over an orthonormal basis of W ∩ x⊥
s . Multiply by |⟨a, xs ⟩| and sum over these s. For
ut = PW xt ̸= 0, put Ht = W ∩ u⊥
t , where PW denotes orthogonal projection. When xs ∈ W
we have ⟨xs , ut ⟩ = ⟨xs , xt ⟩. Thus for xt ⊥ xs the projection of xt on W ∩ x⊥
s is ut . Also

12


Orthogonal quantum Latin squares of maximal cardinality

§6

∥ut ∥2 ∥PHt a∥2 = ∥ut ∥2 ∥a∥2 − |⟨a, xt ⟩|2 . Interchanging the sums and applying induction to
PHt a gives
(d − 1)(r + 1)

∑︂

∑︂

|⟨a, xs ⟩|2 ≤

s: xs ∈W

≤q
=q

d−2

|⟨a, xs ⟩|2

s: xs ∈Ht

t: ut ̸=0
d−2

∑︂

∥ut ∥2
∑︂ (︁

∥ut ∥2 ∥a∥2 − |⟨a, xt ⟩|2

)︁

t

n(d − 1)∥a∥2

by the row bases. This proves (6.1). Summing over an orthonormal basis of W gives the cell
count.
Proof of the finite bound in Theorem 1.3. Suppose we have r ≥ 1 pairwise orthogonal maximal squares. Write m = n − 1, p = m/r and q = n/(r + 1). Fix a grid row E. Off E, a cell
uses at least two coordinates of E in each square by maximality. We compare the supports
as sets of column indices on E, using the basis of the corresponding square in each case. The
supports are pairwise disjoint and avoid the cell’s own column, so p ≥ 2 and 1 < q < p.
Dimensions of the projector spans. For each square x put Ps = xs x∗s , Dx =
dimC span{Ps : s a cell}. As B varies over traceless complex matrices, the arrays (tr(BPs ))s
∑︁
form a space of dimension Dx − 1 by nondegeneracy of the trace pairing and s Ps = nI.
Indeed the image of all matrices has dimension Dx , and its constant direction comes from
scalar matrices. The arrays from traceless matrices have zero row and column sums, so they
lie in a space of dimension m2 . The spaces for different squares are mutually orthogonal.
∑︁
Indeed, for another square with projections Qs , the product basis gives s Ps ⊗ Qs = I.
Hence
∑︂
tr(BPs ) tr(B ′ Qs ) = tr(B ∗ ) tr(B ′ ) = 0
s

for traceless B, B ′ . Thus

∑︁

2
x (Dx − 1) ≤ m , or

(Dx − n) ≤ rm(p − 1).

∑︂

(6.3)

x

Two coordinates. Suppose 3r > m. Then q < 3 and every plane contains at most five cells
of one square by Lemma 6.1. In a fixed square x there are at most Dx − n distinct pairs of E
coordinates occurring as exact supports of entries off E. Indeed, the n diagonal projectors
already occur on E, and one projector for each such pair adds independent off-diagonal
entries. Each pair allows at most three cells off E since its plane already contains both basis
rays. At each cell off E at least 3r − m squares use two coordinates by the support budget.
Therefore
nm(3r − m) ≤ 3rm(p − 1) = 3m(m − r).
Since 3(m − r) < 2m < 2n, this gives 3r − m < 2 and hence 3r ≤ n by integrality.
Several coordinates.

Take an integer k ≥ 2 with k + 1 > p, and put
α=

k+1−p
,
k−1

C=

k(p − 1)
.
α

Call an entry off E small if its support in E has size at most k. At least a fraction α of the
rnm entries off E are small, since the average support size is at most p, every size is at least
two and the remaining sizes are at least k + 1.
13


Orthogonal quantum Latin squares of maximal cardinality

§6

In one square x, take a basis vector a of E. Let Va be the span of a and the small entries
using its coordinate. Put
ga = dim Va − 1,

ba =

∑︂

|⟨a, xs ⟩|2 .

s: xs small

We have

∑︂

ga ≤ k(Dx − n).

a∈E

Indeed, start with the n diagonal projectors from E and add projectors of small entries
until they span all the latter, adding only linearly independent ones. Applying the selected
matrices to a spans Va , since Ps a is a nonzero multiple of xs precisely when xs uses a. Each
added projector acts nontrivially on at most k coordinates.
∑︁
In each square a∈E ba counts the small entries by Parseval, and ba = 0 exactly when
ga = 0. Hence we can choose a square and coordinate with
0 < ga < C,

ba ≥ nga /C,

since over the family the total ba is at least αrnm, the total ga by (6.3) is at most krm(p − 1),
and each ba ≤ m < n by summing over the other rows.
Write g = ga . On Va choose g coordinates besides a so that restriction to these g + 1
coordinates is injective. This is possible by extending the coordinate functional
at a to a
(︁ g )︁
basis of the dual. If g ≥ k − 1, each small entry using a lies in one of k−1
subspaces of
dimension k containing a, obtained by setting all but k − 1 of the other chosen coordinates
to zero. By (6.1) each contributes at most q k−1 − 1 to ba , subtracting the entry a itself. If
g < k − 1 use ba ≤ q g − 1 and monotonicity of (q g(︁− 1)/g,
which
is (q − 1) times the mean of
(︁g−1)︁
g )︁
the first g powers of q starting from one. Since k−1 /g = k−2 /(k − 1) for g ≥ k − 1 and
g < C with C ≥ k (as p ≥ 2 and α ≤ 1), in either case
⌈C⌉ − 2
C
(q k−1 − 1).
n≤
k−1 k−2
(︄

)︄

(6.4)

For example, if p ≤ 3, use k = 3. Then C ≤ 12 and q < 3 give n < 6 · 10 · 8 = 480. In
particular 3Qmax (n) < n − 1 for every n ≥ 480.
For use in Section 6.1 note that p → ∞ as n → ∞ along any sequence of nonempty
families. Otherwise take k = ⌈2p⌉ in (6.4) along a subsequence on which p is bounded. Then
α ≥ 1/2 and the right side is bounded. We prove the asymptotic part next.

6.1

Concentration of supports

The binomial coefficient in (6.4) allows the supports to range over a set of order p2 even when
k is close to p. We will reduce the number of available coordinates by removing groups of
cells, controlling the loss by the dimension of a space of projected matrices.
Proof of the asymptotic part of Theorem 1.3. Keep p = (n − 1)/r. We prove
log n ≤ p log p + O(p).

(6.5)

We may assume log n ≥ p log p and p large. Choose uniformly a square x from the family, an
ordered pair E, F of distinct rows, and a cell s on F . Call this a test. Write Ss ⊆ E for the
support of xs in the basis on E and K = |Ss |. As before, 2 ≤ K and EK ≤ p.

14


Orthogonal quantum Latin squares of maximal cardinality

§6

The reverse change of basis. Call a ∈ Ss heavy if the basis vector a uses more than 2p
entries of F . Call a test good if it has at most 4p/5 heavy coordinates. Write ∆ = E(p − K)+ ,
so that E(K − p)+ ≤ ∆. The expected number of heavy coordinates per test is E[K1{K>2p} ]
by exchanging E and F and counting the same incidences. In fact a occurs in the expansion
of xs precisely when xs occurs in that of a. This is at most 2∆. Hence
Pr(bad) ≤

5∆
,
2p

E[(p − K)+ 1{bad} ] ≤ ∆/2,

(6.6)

since a bad test has K > 4p/5.
For an integer 2 ≤ k ≤ 2p put α = Pr(good, K ≤ k). Under the standing assumptions
log n ≥ p log p and p sufficiently large, we claim that
α ≥ 1/ log p

=⇒

log n ≤ k log p + O p log(2/α)
(︁

)︁

(6.7)

with an absolute constant. Suppose the hypothesis holds.
A simultaneous dimension bound. For each x, E let N count the cells s off E that
give a good test with K ≤ k. Then EN = αn(n − 1) and EDx ≤ 1 + (n − 1)p ≤ np by (6.3).
Choose x, E with N > 0 and D/N ≤ p/(α(n − 1)), writing D = Dx . Such a choice exists
since pN/(α(n − 1)) − Dx has nonnegative mean and is negative when N = 0. Put
H = 256p/α ≥ 128nD/N,

L = spanC {Ps : s a cell}.

For a subspace V put L(V ) = {A ∈ L : im A ⊆ V }. Maximize dim L(V )−H dim V over V and
write PV for orthogonal projection onto V , and set π = I − PV . A maximum exists since only
finitely many dimension pairs occur. Comparison with zero gives dim V ≤ D/H ≤ N/(128n).
For any set of cells U put WU = span{xs : s ∈ U } and m(U ) = dim πWU . Then
dim span{(πxs )x∗s : s ∈ U } ≤ dim L(V + WU ) − dim L(V ) ≤ Hm(U ).

(6.8)

Indeed, left multiplication by π on L(V + WU ) has kernel L(V ). The second inequality follows
by the choice of V .
Discard cells among the N with xs ∈ V . This costs at most n dim V by the row bases.
Also discard those failing
∑︂
∥PV a∥2 ≤ 9p/10.
(6.9)
a∈Ss

Heavy coordinates contribute at most 4p/5 in each test. Each a is used as a light coordinate at
most 2pn times across the rows, so the total light contribution is at most 2pn dim V ≤ pN/64.
At most 10N/64 tests are therefore lost in this second discard. At least N/2 cells remain.
For a ∈ E let Ta consist of the remaining cells using a, and put ga = dim WTa and
∑︁
∑︁
∑︁
ba = s∈Ta |⟨a, xs ⟩|2 . As in the finite argument, a ba ≥ N/2, ba ≤ n and a ga ≤ kD. For
the last bound apply a basis selected from the remaining projectors to each a. Thus some a
with ba > 0 has ga /ba ≤ 2kD/N ≤ kH/n. With T = Ta we obtain
1 ≤ m(T ) ≤ kH.

|T | ≥ n/(kH),

Reducing the coordinate set. Start with U = T . Within any nonempty U ⊆ T remove
groups Ai successively, each consisting of all remaining cells using some chosen coordinate ai .
For every such sequence,
∑︂
m(Ai ) ≤ Hm(U ).
(6.10)
i

15


Orthogonal quantum Latin squares of maximal cardinality

§6

In fact the matrices (πxs )x∗s of group i applied to ai give images spanning πWAi , whereas
every later matrix sends ai to zero. Adding groups in reverse order therefore increases the
dimension of the matrix span by at least m(Ai ) at each step. Apply (6.8).
Fix C = 104 . At the start of a stage put m = m(U ) and A = max(CH, m/2). Keep m, A
fixed throughout the stage. While the current union of supports has size above A and the
projected dimension exceeds m/2, remove the group using a least used coordinate of that
union. Each removal costs at most a fraction k/A ≤ 1/4 of the cells then present. There are
at most Hm groups by (6.10), since every remaining cell has nonzero projection. At most
2H of the groups have projected dimension above m/2.
The groups of dimension at most m/2 together with the final remainder have total size at
least
|U |(1 − k/A)2H ≥ |U | exp(−4kH/A).
Indeed each removal of a larger-dimensional group takes away at most the fraction k/A even
if the earlier smaller-dimensional groups are counted as retained. Choose the largest among
the smaller-dimensional groups and the final remainder as the next U . Its size is at least
|Uold |
exp(−4kH/A).
1 + Hm
Either m(U ) ≤ m/2 or its union of supports has size at most CH. For if A = m/2 then a
remainder supported on at most A coordinates also has projected dimension at most m/2.
Stop as soon as the union has size at most CH, and denote the resulting set by U∗ . The
number of stages is at most 1 + log2 (kH). The denominators 1 + Hm together cost O((log p)2 )
in the logarithm since H ≤ 256p log p. The logarithmic cost of the exponentials is at most
∑︂ 4kH
stages

A

≤

4k
(1 + log2 (kH)).
C

There are at most (eCH/k)k exact supports in U∗ . Indeed put t = k/(CH) < 1 and bound
the sum of the binomial coefficients through degree k by t−k (1 + t)⌊CH⌋ . Their logarithmic
number is O(p log(2/α)), using k log(p/k) ≤ p/e.
If m(U∗ ) ≤ p/20, then the vectors on each exact support S span a space of dimension at
most 19p/20. To see this, dim(V ∩ span S) ≤ 9p/10 by (6.9), since the sum there is the trace
of the compression of PV to span S. The projected span adds at most p/20. By Lemma 6.1
and q < p, comparison with the lower bound on |U∗ | gives
log n ≤

19p
4k
log p + O(p log log p) + (1 + log2 (kH)).
20
C

The last term is below (p log p)/100 for large p since k ≤ 2p. This contradicts log n ≥ p log p.
Thus m(U∗ ) > p/20. For stages with m > 2CH sum 8kH/m geometrically, at cost O(k).
There are at most 1 + log2 (40CH/p) = O(log(2/α)) further stages since the dimensions
at least halve before the last stage. Each of these later stages costs at most 4k/C in the
exponential. Including the initial loss log(kH) and the O((log p)2 ) from the denominators
gives
(︁
)︁
|U∗ | ≥ n exp − O(p log(2/α)) .
Each exact support now accounts for at most kpk−1 entries by Lemma 6.1. This proves (6.7).
Completing the estimate. Applying (6.7) to k = ⌊p − u⌋ and using log n ≥ p log p gives,
for some absolute c > 0 and 0 ≤ u ≤ p,
Pr(good, p − K ≥ u) ≤ 1/ log p + 2 exp(−cu log p/p).
16


Orthogonal quantum Latin squares of maximal cardinality

§7

The estimate is automatic when k < 2. Integrate in u and use (6.6) to get ∆ ≤ O(p/ log p) +
∆/2. Consequently Pr(bad) = O(1/ log p) and E(K − p)+ = O(p/ log p). For a sufficiently
large absolute C ′ , the choice k = ⌈p+C ′ p/ log p⌉ therefore has α ≥ 1/2 by Markov’s inequality.
Now (6.7) gives (6.5).
Finally put w = log n and l = log w. If p ≥ 2w/l the asserted bound follows directly.
Otherwise log p ≤ l − log l + log 2, so (6.5) gives w/p ≤ l − log l + O(1). Since r = (n − 1)/p,
this proves the theorem.

7

Small pairs and families on cubes

7.1

Order 27 by changing the row and column coordinates

We use the three-factor formula with local cells in F23 . There are four linear directions, enough
to supply the four symbols for two outputs if no directions are reserved for local rows and
columns. We choose rows and columns on the full product instead.
Write H = (F23 )3 , ω = e(1/3) and J(a, b) = (a + b, a − b), also acting on each plane of H.
For x ∈ F33 define a point of A by the rule
{︄

(uj , vj ) =

(xj , 0) xj+1 = 0,
(0, xj ) xj+1 ̸= 0.

B = JA.

Indices are cyclic. For each cell label h ∈ H use the vectors
27−1/2 ω h·a a∈A ,
(︁

27−1/2 ω h·b b∈B .

)︁

(︁

)︁

In each plane, writing the components of h as (λ, µ), the four symbols in (3.1) are λ, µ, λ +
µ, λ − µ. Any two determine the plane label. The ray recovery and the product proof of
Proposition 3.1 use only that fact, so they apply verbatim.
For row t and column w in F33 , set
D(t)j = (tj , −tj−1 ),

h = D(t) + JD(w).

The two index spaces are complementary. Indeed D(t) = JD(w) implies wj +2wj−1 −wj−2 = 0.
∑︁
Summing gives j wj = 0, and substituting this relation back gives wj = 0 for every j,
whence t = 0.
Put π(u, v)j = uj − vj+1 . Then
D(t) · (u, v) =

∑︂

tj (uj − vj+1 ) = t · π(u, v).

j

On A, zero and singletons map to themselves. Nonzero s, t in consecutive positions j, j + 1
give (0, t, −s) in cyclic order from j. For full support the output is (−xj+1 )j . These are
bijections on their respective support sizes.
On B a singleton of value s at j gives (s, 0, −s), two consecutive values s, t give (s − t, t, s),
and full support gives (xj + xj+1 )j . To see that this map is bijective, observe the following
disjoint output classes.
Input

Output

Count

0
Singleton
s = t ̸= 0 on a pair
s = −t ̸= 0 on a pair
Full, all equal
Full, two equal and one different

0
Two opposite nonzeros
Two equal nonzeros
Full, two equal and one different
Full, all equal
Singleton

1
6
6
6
2
6

17


Orthogonal quantum Latin squares of maximal cardinality

§7

For a pair of inputs the zero or exceptional output position determines the start j, and the
displayed formula recovers s, t. For a singleton input the zero determines j as well. On full
support the linear map x ↦→ (xj + xj+1 )j has zero kernel since the cycle is odd and 2 ̸= 0.
Thus π is bijective on both lists. Character orthogonality gives bases when t varies and w
is fixed. Since J is symmetric and J 2 = 2I, the other direction interchanges A, B up to an
invertible scalar, proving the row conditions as well. This gives M2 (27).

7.2

Orders 32 and 64

Use the group G = Z24 × Z22 . We use the following factorization from Lv, Zhang and Cao [12,
Eq. (4.1)], related to the small-group results of Haanpää, Östergård and Szabó [9]. Strings
list the four coordinates.
A 0000 0001 0100 0301 1000 1110 3001 3311
B 0000 0010 1200 1311 2110 2300 3101 3210
Both sets contain zero, generate G and give 64 different sums a + b. For (x, y, z, w) ∈ G put
p = x mod 2, q = y mod 2, u = z ⊕ w, where ⊕ is bitwise addition modulo two. In each list
(p, q, u) ranges over all eight triples. Holding p, q fixed and toggling u changes x by 2p on A
and y by 2q on B, modulo four. For a short check of the sums, encode the three low bits
by c = 4p + 2q + u and the remaining bits by b = 4⌊x/2⌋ + 2⌊y/2⌋ + z. At target c add the
point of A labeled j to the point of B labeled c ⊕ j for j = 0, . . . , 7, using bitwise exclusive
or. At c = 0, . . . , 7 the eight resulting strings of b values are
01456723 10763254 65037412 56120347
27140536 72631405 34256170 43705261.
Every string is a permutation. Generation follows on each list by spanning the quotient G/2G
over F2 , as can be checked on the four coordinates modulo two. Indeed a subgroup K with
K + 2G = G satisfies K + 4G = G by substitution.
For order 32 use ten independent bits r, s, t, ρ, σ, b, c, g, h, d. The row and column indices
are
(r, s, t, ρ, σ),
(r ⊕ b, s ⊕ c, t ⊕ g, g ⊕ h, d ⊕ b ⊕ c).
They recover all ten bits in the order b, c, g, h, d after reading the row. Put ζ = e(1/3) and set
χ = irx+sy (−1)tz+ρp+σq+du ,

Lℓ,m (P, Q, u) = ζ ℓu+mP (−1)ℓP +m(Q+uP ) .

Use standard basis vectors eα,β of C4 and assign
1
√ eg,c ⊗ (χLh,b (p, q, u))A ,
8

1
√ eh,b ⊗ (χLg,c (q, p, u))B .
8

(7.1)

Products. Different outer labels in either output give orthogonality. When both labels
are fixed, the L factors are fixed and χ runs through all 64 characters. Its frequencies are
r + 2ρ, s + 2σ, t ⊕ d, d in the four coordinates. On the products, evaluation at (a, b) evaluates
the character at a + b up to the fixed factors. Hence the products for fixed outer labels are a
rephased normalized character table.
Rays. The zero point of either list fixes the phase. The factorization into third and fourth
roots of unity is unique. The third-root factors at (P, u) = (0, 1) and (1, 0) recover ℓ, m.
Together with the outer label this recovers g, c, h, b. Removing L then gives a character on a
generating set, which recovers the six remaining bits.
18


Orthogonal quantum Latin squares of maximal cardinality

§7

Rows. In the first output fix a row and g, c. Only h, b, d vary. In the ratio comparing two
entries a change of b contributes (−1)q , with every other factor independent of q at fixed
p, u. This gives cancellation over q. If b agrees and h changes, the ratio at fixed u contains
(−1)p with the other factors independent of p. If only d changes, the ratio is (−1)u . In the
second output fix h, b in the row. The varying bits g, c, d give the same three cancellations
over p, q, u respectively when c changes, when only g, d may change with g changing, and
when only d changes.
Columns. In the first output fix the column and g, c. This fixes s, t, h. If b changes, r and
d change as well. At fixed p, q toggle u. In the ratio, the factor irx changes by (−1)p since the
difference in r is odd. The sign from the bup term changes by the same factor. They cancel
each other and the du term reverses the sign. All remaining factors of the ratio are constant
under this toggle. If b agrees, only ρ, σ may differ, and a nontrivial sign character in p, q
sums to zero. In the second output fix the column and h, b. Now g, t, r are fixed. A change of
c changes s, d, with isy and the cuq sign both contributing (−1)q under the toggle. Again du
reverses the sign. When c agrees the cancellation is over p, q as before. This proves M2 (32).
The known order 64. We recall the argument of [12, Lemma 4.3] to make the numerical
inputs explicit. Put T (x, y, z, w) = (2x, 2y, u, u). Here
ker T = im T = {(2p, 2q, u, u) : p, q, u ∈ {0, 1}}.
The three bits (p, q, u) label the cosets of this subgroup, and both A and B are transversals.
Hence T 2 = 0 and each of a + T b and T a + b takes 64 different values as (a, b) ranges over
A × B. In G2 the sets A × B and B × A generate the group and their sums exhaust it exactly
once. Apply the automorphism (x, y) ↦→ (x + y, x + T y), invertible since I − T is invertible.
Both coordinate projections are now bijective on each image. Index the cells by pairs of
characters of G and use the normalized restrictions of each product character to the two
images. The zero point and generation recover each character from its ray. The projections
give the row and column bases, and the sum property gives the product basis by character
orthogonality.

7.3

Using all local directions on prime-power cubes

We can free both directions normally used for local rows and columns on a prime-power cube.
We retain cyclic integer phases in (3.1), using any bijection from field symbols to integers.
Proposition 7.1. For every prime power q ≥ 3 other than 5,
Qmax (q 3 ) ≥ ⌊(q + 1)/2⌋.
This is optimal among families using (3.1) with common local cell labels. More precisely,
assume the q 6 cells have a common bijective labeling by triples from sets of size q 2 , and the
two symbols of each output at position j depend only on label j. Neither linearity of the
symbols nor any particular placement on the grid is required for this upper bound.
We first give the elementary arrangement of residues used in the proof.
Lemma 7.2. Suppose N = q − 1, with q ≥ 4 a power of two or q ≥ 7 odd. Write m = ⌊N/2⌋
and let η be zero for N odd and N/2 for N even. There are m triples (a0 , a1 , a2 ) in Z3N , each
with a nonzero increment ρ, such that
a0 + a1 + a2 + ρ = η.
For each j the m pairs {aj , aj + ρ} are disjoint.
19


Orthogonal quantum Latin squares of maximal cardinality

§7

Proof. For q a power of two at least four, m = q/2 − 1 is odd. For odd q, m = (q − 1)/2 is
even just when q ≡ 1 mod 4, in which case q ≥ 9. Suppose first that m = 2h + 1 is odd. Take
the m triples
(i, b, 3h − i − b),
0 ≤ i < m, b = (i + h) mod m
using least residues for b. Each column permutes 0, . . . , 2h. The third column lists the evens
in decreasing order followed by the odds in decreasing order. Double all three columns, add a
fixed offset to the first to give row sum η − 1 modulo N , and take ρ = 1. The disjointness
follows from 2m ≤ N .
In the remaining case N = 4k with k ≥ 2. Form 2k rows with three columns
(i, i + s, −2i − s)

(mod k),

0 ≤ i < k,

s = 0, 1.

Use least residues. Each symbol occurs twice in each column, since 2i + s runs once through
0, . . . , 2k − 1. Join the rows of each such pair of occurrences by an edge. The first two columns
alone give a cycle through all 2k vertices. For a row v let hv be its integer row sum divided
by k.
For an edge e choose a bit be . At its two ends choose opposite bits cv,e . In the entry x
belonging to row v and edge e put
y = x + k(be + 2cv,e )

(mod 4k).

In each column the pairs {y, y + k} partition Z4k , regardless of the choices. We want the sum
of the three y’s in each row to be 0 or k modulo 4k. This holds precisely when
∑︂

⌊︃

cv,e ≡

e∋v

hv +

∑︁

e∋v be

2

⌋︃

(mod 2).

(7.2)

For fixed be the only condition on the right sides is that their sum be congruent to the number
3k of edges. Indeed a flip of the two bits on an edge changes the parities at both ends. One
can correct the parities from the leaves of a spanning tree towards its root, where the total
ensures the final parity.
To obtain this total, vary the two bits be on the first and second column edges at a single
vertex. Since the cycle has length 2k ≥ 4, these edges have just that vertex in common.
Summing the total over all four choices gives an odd result. At the common vertex the four
terms are ⌊H/2⌋, twice ⌊(H + 1)/2⌋, and ⌊(H + 2)/2⌋ for an integer H, while every other
vertex contributes an even sum. Thus both total parities occur.
For a row with sum k use its y’s as the aj and take ρ = k. For sum zero use aj = yj + k
and ρ = −k. Both choices give η = 2k and preserve the pairs.
Proof of Proposition 7.1. For the lower bound at q = 3 use Section 7.1. In the remaining
η
cases label cells by h ∈ (F2q )3 . Write g for a generator of F×
q , so g = −1. In each plane a
direction (a, b) denotes the linear form (λ, µ) ↦→ aλ + bµ. The two directions for an output
are used for its symbols with subscripts zero and one in (3.1), in that order. For one output
use (1, 0), (0, 1) at each position. For each triple in Lemma 7.2 put
τj = g aj ,

σj = g aj +ρ = −

1
.
τj−1 τj+1

Use (1, σj ), (1, τj ) in plane j. We have 1 + τ0 τ1 τ2 =
̸ 0, since ρ =
̸ 0. At each position all the
directions across the family are different. Two distinct directions determine a point, and at
most one direction vanishes on a nonzero difference. These are precisely the facts used in the
proof of Proposition 3.1 for ray recovery and product orthogonality. We will verify the row
and column conditions separately. The number of outputs is m + 1 = ⌊(q + 1)/2⌋.
20


Orthogonal quantum Latin squares of maximal cardinality

§8

Take distinct nonzero b0 , b1 , b2 ∈ Fq . At row r and column w, both in F3q , set
hj = (rj + bj wj , rj−1 + bj wj−1 ).
The two appearances of each (rj , wj ) with distinct coefficients give a bijection. Between cells
in the same row or column a direction (a, b) in plane j thus acts on the varying index by
the form aej + bej−1 , up to a nonzero scalar. For fixed row the scalar is bj and for fixed
column it is one, in both cases common to the two directions at j. Here ej denotes coordinate
evaluation, with indices cyclic.
In any one output write Vj , Uj for the resulting forms of the symbols with subscripts zero
and one, ignoring the common scalar. The Uj form a basis, and
span(Uj−1 , Vj ) = span(Uj−1 , Uj+1 ).
For the first output this follows from Vj = ej = Uj+1 . For the others the determinant is
−1
1 + τ0 τ1 τ2 , and Vj = σj Uj−1 + τj+1
Uj+1 .
Finally, for a nonzero line difference let δj,0 , δj,1 indicate vanishing of Vj , Uj . Expansion of
the trace in Proposition 3.1 gives q 3 times the inner product as
q3

∏︂
j

δj,1 + q 2

(δj,0 − δj,1 )δj−1,1 .

∑︂
j

The first term vanishes by independence. In the sum one can replace δj,0 δj−1,1 by δj+1,1 δj−1,1
by the span identity. These terms and the subtracted terms run over the same three unordered
pairs. Thus the inner product vanishes.
For optimality with common labels, compare two cells differing only at position j. If both
symbols of an output agree there, two rays coincide. Thus the two symbols give a bijection
on that local label set. By the trace formula the inner product in this comparison equals
δj,0 + (q − 1)δj,1
.
q
It is nonzero if either symbol agrees. Pairwise product orthogonality therefore ensures that no
two symbols among the 2r at position j can agree simultaneously on two different labels. Fix
one of the q 2 labels. Each symbol agrees with it on q − 1 others, and these sets are disjoint.
Hence 2r(q − 1) ≤ q 2 − 1, as claimed.

8

Ingredients for the explicit cutoff

8.1

A switch using classical companions

A classical companion of a quantum square is a classical Latin square orthogonal to it. Within
each symbol class the quantum vectors then form a basis, and conversely. Write R(b) if a
maximal quantum square of order b has two mutually orthogonal classical companions. This
is maximal 2-resolvability in [21]. The following construction, motivated by [12, Theorem
4.2], needs just one companion in the first factor.
Lemma 8.1 (Asymmetric switch). Suppose a maximal square of order a ≥ 2 has one
orthogonal classical companion. If R(b) holds with b ≥ 3, then M2 (ab) holds.
Proof. Use pairs of rows and pairs of columns. At cells p, q of the two factors write vp , wq
for the quantum entries, Xp for the first companion and L0 (q), L1 (q) for the second pair of

21


Orthogonal quantum Latin squares of maximal cardinality

§8

companions. Choose distinct roots of unity ηp , one per first cell. Use vp ⊗ wq and the vector
with coordinates
sXp tL[s̸=0] (q)
e
+
ηp[t=0] ,
a
b
(︄

−1/2

(ab)

)︄

0 ≤ s < a,

0 ≤ t < b.

The first ray recovers both factors. In the second, comparing t = 2, 1 at s = 0, 1 recovers
both L symbols, hence q. Comparing t = 0, 1 at s = 0 now recovers ηp , hence p.
The first output has line bases by tensoring. Compare distinct cells in a common row or
column, or with nonorthogonal first vectors. A change of p forces X to change, and a change
of q forces both L symbols to change. On a line this follows by the Latin property. In the
nonorthogonal case both local inner products are nonzero, so the companion property gives
the same conclusion. In the second inner product the sum over t after removing the s-phase is
ηp ηp′ − 1 + b[q = q ′ ].
It is independent of s. If p =
̸ p′ , summing over s gives zero. If p = p′ , the displayed expression
already vanishes. This proves the line conditions, and the (ab)2 orthogonal unit product
vectors form a basis by dimension.
Two companions at odd prime powers q ≥ 9. We recall the field argument related
to [2, 12]. Let U ⊂ F×
q be the nonzero squares. Fix distinct α, β ∈ U and put f (x) = αx on
U and f (x) = βx elsewhere. This permutes the field. For any nontrivial additive character χ
use the vectors
(︁
)︁
q −1/2 χ(rx + cf (x)) x∈Fq
in row r and column c. They have line bases by character orthogonality. Their rays are
distinct. Indeed the coordinate x = 0 fixes the phase, and the graph of f generates F2q
additively. Each of the two multiplicative classes spans the field over its prime field by size,
so the graph spans both directions of slopes α and β. A character identically one on the
graph must therefore be trivial.
For v ∈ U \ {1, α/β} set
d = (α − vβ)/(1 − v).
Since (α − d)/(β − d) = v, the map f (x) − dx permutes the field. Thus r + dc is a classical
companion. The fractional linear map gives at least two distinct nonzero d, proving R(q).
One companion at orders seven and eight. At order seven let f (x) = x on the
nonzero squares of F7 and f (x) = 2x elsewhere. Use the normalized vectors with exponents
(rx + cf (x))/7 over x ∈ F7 , and the companion r + 3c. Both f (x) and f (x) − 3x permute the
field. This gives the three kinds of bases, and the graph contains zero and spans the plane.
At order eight identify 0, . . . , 7 with triples of bits, least significant bit first. Use the
binary dot product ⟨x, y⟩ as a bit, and use ⊕ for binary addition. Let T multiply by z in
F2 [z]/(z 3 + z + 1) in the same bit order. For row r, column c, take the companion r ⊕ c.
With ω = e(1/3) the entry at coordinate x is
(−1)⟨r,x⟩+⟨c,T x⟩ ⟨c,1⟩⟨x,7⟩+⟨c,4⟩⟨x,5⟩+⟨r,4⟩⟨x,2⟩
√
ω
.
8
The zero coordinate fixes the phase. The signs and third roots are separately recoverable.
Since the three masks 7, 5, 2 give distinct nonzero binary linear forms, their indicator functions
are linearly independent over F3 . Indeed their Gram matrix has diagonal 4 and off-diagonal
22


Orthogonal quantum Latin squares of maximal cardinality

§8

2, with determinant 32. Thus the third roots recover the bits of c with masks 1, 4 and the bit
of r with mask 4. The sign at x = 4, using T 4 = 3, gives the remaining bit of c. The other
signs then determine r.
On each of the three kinds of lines, the eight cell vectors form the rows of a square matrix.
Compare columns x, x′ of this matrix, and set h = x ⊕ x′ ̸= 0. For fixed r, fixed c and
fixed r ⊕ c, respectively, translate the free variable by the following masks. In the third case
translate both variables.
h
r fixed
c fixed
r ⊕ c fixed

1
2
1
2

2
4
2
2

3
2
1
1

4
2
4
2

5
1
1
4

6
1
2
1

7
4
1
2

In each column ratio the translation reverses the sign and leaves the third root unchanged. To
check a mask, its dot product with T h, h, h ⊕ T h, respectively, is one. A bit in the third-root
exponent needs to be held fixed only if the corresponding mask 7, 5, 2 has dot product one
with h. The table meets those conditions. The column inner products vanish in pairs, so
each matrix is unitary.

8.2

Classical inputs and a construction with three factors

For the finite proof we use C2 (k) for k ≥ 3, k =
̸ 6, and C3 (k) for k ≥ 4, k ∈
/ {6, 10}. For
C4 (k) we use k ≥ 5, k ∈
/ {6, 10, 22}. These ranges are recorded in [10, Lemma 1.1(3)–(5)].
Section 9.5 gives a constructive check.
An incomplete classical pair of ordinary size v and hole size s consists of words in four
coordinates, each with v ordinary and s extra symbols. Every projection onto two coordinates
lists every ordered pair once except those in which both symbols are extra, which never occur.
Thus the row and column coordinates leave a blank s by s subsquare. Heinrich and Zhu [11]
give these pairs for s ≥ 1, v ≥ 2s and (v, s) ̸= (5, 1). See also [10, Lemma 2.4(2)].
Lemma 8.2 (Inflating an incomplete pair). Suppose M2 (a) with a ≥ 2. For the preceding
v, s, I2 (av, as) holds.
Proof. Replace each symbol of the incomplete classical pair, including each hole symbol, by a
group of size a. Place a copy of M2 (a) at every present word, using the indicated groups of
the four coordinates. The two-coordinate covering gives all the required row, column and
product bases. Separate rays in each group by Lemma 4.2. Here as ≥ 2.
We next construct incomplete pairs even when no smaller maximal pair is available to
inflate. Each output stores one symbol of the middle cell in its support and phases, and
the other in the phases of a separate tensor factor. The switch in the last factor makes
comparisons between different cells orthogonal in at least one output.
Lemma 8.3. Let C2 (u) and C4 (k) hold, with u ≥ 3 and k ≥ 5. Use either C2 (v) with
s = 0, or two incomplete classical squares of order v + s with common hole s > 0 in the
four-coordinate sense. Assume v ≥ 2. If s = 1, assume also k ∈ {11, 13}. Then
I2 (uvk, usk)
holds. In particular, if u, v ≥ 3 and k ≥ 5, then C2 (u), C2 (v), C4 (k) imply M2 (uvk).

23


Orthogonal quantum Latin squares of maximal cardinality

§8

Proof. Write n = v + s and ej (x) = e(x/j). Use tuples of three rows and tuples of three
columns, with local orders u, n, k. A row or column is extra precisely when its middle index
is extra. Use the classical output symbols
(X, Y ),

(Z, W ),

(L0 , L1 , M0 , M1 )

at the three cells. Number the symbols from zero, with the s extra symbols last in the middle
factor. In that alphabet use the ordinary and extra sets as separate blocks, dropping an
empty block.
For 0 ≤ a < u put
Aa (X, W ) = u−1/2 eu (aX)en ([a = 2]W ).
For the first output take the block containing Z, of size B, and let z be the index of Z within
it. In this block, for 0 ≤ b < B and 0 ≤ t < k, put
Pb,t (Z, Y ) = (Bk)−1/2 eB (bz)eu ([t = 0]Y )ek (tL[b̸=0] ).
Use A(X, W ) ⊗ P (Z, Y ) in the indicated block and zero elsewhere. The case B = 1 will
require one alteration below. For the second output interchange X, Y and Z, W and replace
L by M in the same formula. Each vector has norm one and the two block dimensions in
each output are uvk, usk.
First consider the formula on blocks of size at least two. The ray of A recovers X, W by
comparing a = 1, 2 with a = 0. In the ray of P , comparing t = 2 with t = 1 first for b = 0
and then for b = 1 recovers L0 , L1 , hence the last cell. The ratios at t = 0, 1 for b = 0 and
at b = 1, 0 for t = 0 now recover Y and z. The support identifies the block, so the first ray
determines the cell. The other output has the same recovery property.
For two cells let ∆ denote a difference and let δi indicate agreement of their Li symbols.
In a common block the unnormalized inner product in the P factor is
B−1
∑︂

eB (b∆z) eu (∆Y ) − 1 + kδ[b̸=0] .
(︁

)︁

b=0

In different blocks the inner product vanishes. We use three consequences of the formula.
When the last cell is unchanged or both L symbols differ, a nonzero inner product requires
Z = Z ′ . When both L symbols differ it also requires Y =
̸ Y ′ . Finally a nonzero A inner
′
′
product with W = W requires X = X , by summing over a.
In a common row or column the last cell either agrees or changes both L symbols. Thus
a nonzero first inner product forces Z = Z ′ , so the middle cell agrees and W = W ′ . Now
X = X ′ forces agreement of the first cell, hence Y = Y ′ , which also forces agreement of the
last cell. This proves line orthogonality, and the same argument applies to the second output.
For the product suppose both inner products are nonzero. If the last cell changes, at least
one of the pairs L0 , L1 and M0 , M1 changes both its symbols. Say it is the first. Then Z = Z ′
and Y ̸= Y ′ , contradicting the second A factor. The other possibility is symmetric. If the
last cell agrees, the two sums give Z = Z ′ and W = W ′ . Both A factors then give X = X ′
and Y = Y ′ , as required.
When s = 1, the formula on a singleton block never uses L1 or, in the second output, M1 .
To recover the last cell, we modify it as follows. Over Fk with local row r and column c use
r + dc for the four symbols, in the order d = 8, 18, 4, 9. These slopes are distinct and nonzero
modulo both 11 and 13, so the four squares are mutually orthogonal. Use the same indexing
in all blocks. Let f (t) = t on the nonzero squares and f (t) = 3t elsewhere. For a singleton
block replace tL[b̸=0] by rt + cf (t) in the first output, or tM[b̸=0] by rt + 2cf (t) in the second.
In both fields 3 is a square (52 in F11 and 42 in F13 ), while 2 is a nonsquare. Thus the three
24


Orthogonal quantum Latin squares of maximal cardinality

§9

points (t, f (t)) for t = 1, 2, 3 are not collinear. Thus the ratios at nonzero t determine r, c,
and the coordinate at zero recovers Y or X as before.
The maps t, f (t), f (t) − 4t, f (t) − 9t are permutations. The pairs of coefficients on the two
multiplicative classes are (1, 1), (1, 3), (−3, −1), (−8, −6). All coefficients are nonzero and the
ratios are squares. With Y = Y ′ , the P factors in the singleton block of the first output are
therefore orthogonal for distinct last cells in a common line or agreeing in either M symbol.
With X = X ′ , the singleton block of the second output has the same property for the two L
symbols, since 2 · 4 = 8 and 2 · 9 = 18 in Fk .
On a line, two entries in the first singleton already have Z = Z ′ , so the middle cell agrees,
then the first cell must agree for a nonzero inner product. The singleton orthogonality just
proved handles the last cell. For the product, suppose the first block is the singleton at both
cells. Since Z = Z ′ , nonvanishing of the second A product gives Y = Y ′ . The W symbols are
ordinary, since an extra-extra output pair is absent. If the last cell changes, nonvanishing of
the first singleton product forces both M symbols to differ. The ordinary second P sum now
forces W = W ′ and X ̸= X ′ , contradicting the first A product. If the last cell agrees, the
second P sum forces W = W ′ , and the first A product gives X = X ′ . The second singleton
case follows by symmetry. A change of block always gives orthogonality in that output.
Finally every ordinary line has unk entries. Each extra line has uvk entries, all in the
ordinary output block by the middle classical pair. No product lies outside the sum of the
three allowed tensor blocks. Their total dimension is (unk)2 − (usk)2 , precisely the number of
filled cells. Thus all the orthogonal systems are bases of the prescribed spaces. Any positive
hole has size usk > 1.

9

An explicit cutoff for pairs

9.1

A bound without a search

We first prove M2 (n) whenever n ≥ 5639. At ordinary size 80 we have weights 0, 1, 40. For
0 and 40 use Lemma 8.3 with (u, v, k, s) = (4, 4, 5, 0) and (4, 4, 5, 2). For weight one delete
from 81 = 3 · 3 · 9, using the same lemma.
Choose 5 ≤ y ≤ 84 with 9y ≡ n mod 80, possible since gcd(9, 80) = 1. Add 80 to y if it
equals 6, 10 or 22. Now y ≤ 102 and C4 (y) holds. Thus h = 3 · 3 · y ≤ 918 admits a pair by
Lemma 8.3. Write h = 40a + b, 0 ≤ b < 40. Then a + b ≤ 60, since a ≤ 22 and a = 22 forces
b ≤ 38. The integer
k = (n − h)/80 ≥ (5639 − 918)/80 > 59
is large enough for a weights of size 40 and b unit weights. Use zeros for the remaining slots.
Now C3 (k) holds. Theorem 4.4 followed by filling the hole gives the required pair.

9.2

Two deductions in the finite proof

The smaller cutoff uses several ordinary sizes. For example, take 1382 = 90 · 11 + 392. Delete
one cell at 91 = 7 · 13, available from Lemma 8.1. At size 90 take also weights 30 and 45 from
Lemma 8.3 with (u, v, k, s) = (3, 6, 5, 2), (3, 6, 5, 3). Since
392 = 2 · 1 + 30 + 8 · 45,
all eleven slots are positive. Thus I2 (990, 392) follows without a complete pair at 90. The
filler 392 = 4 · 14 · 7 follows from Lemma 8.3.

25


Orthogonal quantum Latin squares of maximal cardinality

§9

The singleton modification of that lemma is used, for instance, at 1318 = 195 · 5 + 343.
Here 343 = 45 + 2 · 65 + 78 + 90, with the following inputs.
Weight u
45
65
78
90

v

k s

3 13 5 3
5 3 13 1
3 5 13 2
3 13 5 6

Again all positions are used. The order 73 provides the filler.

9.3

Finite certificate and infinite continuation

Write (m, d) for I2 (m, d), with (m, 0) meaning M2 (m) and (1, 0) the trivial filler. The certificate
is a list of 1285 records, each justified by the following rules using only earlier records and
the specified inputs. Put P = {11, 13, 17, 19, 23, 29, 41}.
Rule

Uses

Justification

unit
layer
switch
delete
scale
inflate
weigh
fill

1
295
33
19
5
1
466
465

(1, 0)
Lemma 8.3, complete or incomplete
Lemma 8.1, a ∈ P ∪ {7, 8} and b ∈ P
Lemma 4.3, remove one cell
Lemma 4.6, positive hole
Lemma 8.2, (a, v, s) = (45, 3, 1)
Theorem 4.4
Lemma 4.3, insert a complete filler

For weigh, the recorded positive weights with their multiplicities must sum to the claimed
hole size and occupy at most k slots. If fewer than k slots are used the ordinary size with
zero hole must already be proved. The master size must pass the C3 test. Of the 52 steps
with all slots occupied, six have no earlier record of a complete pair at the ordinary size.
For the infinite continuation use ordinary size 120, with weights
0, 1, 30, 40, 48, 60.
Weight one comes from 121 = 112 . The others follow from Lemma 8.3. For each residue j
modulo 120, the certificate gives kj ≥ 11 and a filler hj ≡ j mod 120 with either hj = 0 or
M2 (hj ). It represents hj with at most kj positive weights. Hence all orders
Nj + 120t,

Nj = 120kj + hj ,

t≥0

are covered by padding with zeros, since every master order kj + t ≥ 11 is available. The
largest Nj is
N14 = 4214 = 120 · 24 + 1334,

1334 = 30 + 2 · 40 + 3 · 48 + 18 · 60.

Thus every order from 4214 − 120 + 1 = 4095 belongs to a progression. For each j it remains
to check the integers n ≡ j mod 120 with 1239 ≤ n < Nj . There are 539 such integers in
total. Each has a complete record. In particular 1239 = 3 · 59 · 7 follows from Lemma 8.3.
This proves the positive assertion of Theorem 1.2. No failure of a search is used to infer
nonexistence.

26


Orthogonal quantum Latin squares of maximal cardinality

9.4

§9

An independent way to reproduce the coverage

The program build_certificate.py generates the records, and check_certificate.js
and check_alt.py verify their premises independently. The JavaScript program also extracts
a derivation for any specified order above the cutoff, including the endpoint. We give a short
alternative calculation here so that the finite argument can be reproduced without handling
the file format. It is implemented in coverage.py.
Let F be a set of complete orders and Dm a set of available positive weights at size m.
Start with 1 and the products from the switch row in F . Add all complete outputs of
Lemma 8.3 up to 4094 with k ≤ 67. For uvk ≤ 364 and k ≤ 67, add usk to Duvk by the
same lemma, using only
(v, s) ∈ {(3, 1), (4, 1), (4, 2), (5, 2), (6, 2), (6, 3), (7, 2), (7, 3),
(8, 2), (9, 2), (10, 3), (11, 5), (13, 2), (13, 3), (13, 5), (13, 6)}.
Use the classical tests of Section 8, including the restriction at s = 1. Perform the following
additional steps.
1. Add 1 to Dm when 2 ≤ m ≤ 364 and m + 1 ∈ F . Scale weight one at 44 by 3, 5, 7, at 80 by
4 and at 98 by 3. Add 45 at 135 by inflation and 82 at 320 by weighting with 1, 1, 40, 40
at 80.
2. For 80 ≤ m ≤ 364 let Em = Dm ∪{0} if m ∈ F and Em = Dm otherwise. Form Hm,0 = {0}
and
Hm,k+1 = {h + d : h ∈ Hm,k , d ∈ Em }.
Go up to ⌊4094/m⌋. Twice, using the current F at the start of each pass, adjoin every
mk + h ≤ 4094 with h ∈ Hm,k ∩ F and C3 (k) for k ≥ 4.
3. For m = 120 continue the recurrence through k = 35. For each residue j take the least
120k + h in that residue with 11 ≤ k ≤ 35 and h ∈ H120,k ∩ (F ∪ {0}). Check that all
these minima exist, their maximum is 4214 and all earlier integers in each residue starting
at 1239 belong to F .
This recurrence counts the exact number of slots even when no zero weight is available.

9.5

Verification of the classical inputs

The classical results invoked in Section 8 admit a further check for the precise ranges in the
certificate. We describe it to separate the inputs that depend on large existence theorems
from those that can be reconstructed directly. An array with six coordinates in this paragraph
means a classical system of words with the property of Section 3, equivalent to four mutually
orthogonal Latin squares.
Finite witnesses. The Python verifier develops explicit words and checks all six coordinate
pairs for each of the 17 distinct incomplete inputs (the 16 listed above and one for order 10).
In a cyclic development the u ordinary symbols have labels in Zu and the s hole symbols
are fixed. Every starter has at most one hole symbol. Translating its ordinary symbols by a
common group element gives u words. The check compares all projections with the exact
complements of the hole squares. The additional instance (u, s) = (9, 1) gives C2 (10) on filling
its hole. The orders 3 and 4 needed for the weaker classical conditions come from fields.
For C4 the verifier constructs six-coordinate arrays for every 5 ≤ v ≤ 487 other than 6
and 10. The 481 arrays use 235 direct primary-factor cases, 22 explicit bases, 106 further
products and 118 weighted constructions. The certificate does not invoke C4 (22), but the
supplementary reconstruction at 22 uses four squares even where only two or three are needed.
27


Orthogonal quantum Latin squares of maximal cardinality

§ 10

The numerical bases include normalized data from the SageMath design database [18] and the
order-22 construction of [17]. The file verification/INPUTS.md identifies the data and the
transformations. In particular at order 22, developing 23 words over Z21 with a fixed extra
symbol, then adding the constant extra word, gives 484 words. Each of the 15 projections is
verified to be a bijection. The expanded run checks all 579 284 010 projected pairs across the
481 arrays.
Classical recursion. For completeness, take an eight-coordinate classical master of order
k, retaining six ordinary coordinates. Select s symbols of its seventh coordinate and t of its
eighth. Allocate m ordinary positions per ordinary symbol and a separate extra point for
each selected symbol. In a word meeting e = 0, 1, 2 selections, take a six-coordinate array
of order m + e. Map e words differing everywhere to the extra constant words and remove
them. For e = 2, after fixing the first word there are
(m + 2)2 − 1 − 6(m + 1) = (m + 1)(m − 3) > 0
choices for the second when m ≥ 5. Indeed the six sets of other words agreeing in a coordinate
are disjoint. Pair coverage by the master supplies all pairs except those internal to one of
the two extra groups. Fill each nonempty group with a six-coordinate array of its size. This
gives order mk + s + t. An ingredient for a value of e is needed only if some word meets that
many selections.
For v ≥ 488 choose an integer k coprime to 30 in
[v/8, (v − 11)/7].
The length (v − 88)/56 exceeds six, the largest gap between consecutive integers coprime to
30. The master exists by the primary-factor test since the prime factors of k are at least
seven. Set m = 7, s = v − 7k and t = 0. Now 11 ≤ s ≤ k < v and only the field orders 7
and 8 are needed locally. Induction supplies the filler of order s. This proves the unbounded
classical premise for the progressions from the finite arrays as well.

10

Exclusion through order eight

10.1

Orders two through seven

The support method below is motivated by Ball and Simoens [1]. Proposition 1.4 already
excludes orders through six. We include them in the first enumeration as checks.
Compare two distinct grid rows. In each square the two bases have a unitary transition
matrix. Let U, V be the two zero-one support matrices, indexed by grid columns on both
sides. They have zero diagonal by column orthogonality and disjoint supports by product
orthogonality. Every row and column has weight at least two by maximality, and therefore at
most n − 3. In either matrix two different rows have supports intersecting in zero or at least
two positions, since a single nonzero term cannot cancel. The same holds for columns. Each
support has a perfect matching by the determinant.
Regard each support as a bipartite graph. A component has equally many vertices on each
side by the matching. Its size below counts one side. Exhaustion of the preceding necessary
conditions gives
n
2, 3, 4, 5
6
7

Labeled ordered pairs (U, V ) Component sizes in each matrix
0 none
270 2, 2, 2
47 250 2, 2, 3
28


Orthogonal quantum Latin squares of maximal cardinality

§ 10

Here is the complete enumeration procedure implemented in supports.cpp. For row i
enumerate disjoint subsets of {0, . . . , n − 1} \ {i}, each of size at least two. Reject a singleton
intersection with any earlier row in the same matrix. For a column with current counts a, b
the number of unprocessed rows off its diagonal must be at least max(0, 2 − a) + max(0, 2 − b).
At completion check the column weights, the column intersections and the two matchings.
Record the component sizes by graph traversal.
For speed, in row zero with weights a, b we take the first a nonzero indices for U and the
next b for V . Simultaneous permutations of both index sets fixing zero carry any such choice
to any other and preserve every test. Thus the number of completions is multiplied by
(n − 1)!
.
a! b! (n − 1 − a − b)!
The reported counts retain the labels.
Lemma 10.1. If every transition between different rows of a maximal square has all components of size at most three, a component of size two cannot occur.
Proof. Suppose rows E, P share a component of size two. It gives a common space W with
bases e1 , e2 in E and p1 , p2 in P . Both p vectors use both e vectors.
Compare a third row R to E. If e1 , e2 are in different components then each p vector uses
at least four vectors of R, since the two expansions have disjoint supports of size at least two.
This exceeds the component bound for the transition from P to R.
If the two e vectors lie in a component of size three with a third vector e3 , the corresponding
R triple spans W ⊕ Ce3 . Each p vector uses at least two members of that triple and the
supports intersect. Together they use all three, since an unused member would be the ray of
e3 . They therefore belong to one component of size three in the P, R transition. Its third P
vector is in W ⊕ Ce3 and perpendicular to W , again repeating the ray of e3 .
The only remaining case is a size-two component spanning W . Every row thus splits into
vectors in W and in W ⊥ . In the grid column containing e1 , a basis must have a second
member in W . This repeats the ray of e2 , a contradiction.
At orders six and seven every possibility in the table has a two-block and no larger block
than three. This contradicts Lemma 10.1.

10.2

Order eight

For order eight the preceding test admits larger components. We compare three grid lines,
namely a row E and two columns A, B. This gives an exclusion for arbitrary complex entries.
For a vector in one square, its support in a line is the set of members of that line having
nonzero inner product with it. A cell gives a pair of such supports. The following test is
central. If two vectors have supports S, T in a common orthonormal basis, then
|S ∩ T | = 0 =⇒ orthogonal,

|S ∩ T | = 1 =⇒ nonorthogonal.

(10.1)

This follows by expanding the inner product in the basis. We leave both possibilities open
for larger intersections.
The catalog. List the supports of A in E, with members of A indexing rows and those
of E indexing columns. Their one common cell has a singleton support in both directions.
On removing its row and column we obtain two disjoint 7 by 7 supports. They encode one
ternary matrix with colors 0, 1, 2 for neither, first or second. For each of the two nonzero
colors require the following.
29


Orthogonal quantum Latin squares of maximal cardinality

§ 10

1. Every row and column has weight at least two. Every pair of distinct rows, and every pair
of distinct columns, avoids a singleton intersection.
2. Any set of t rows meets at least t columns. In case of equality all other rows avoid those
columns.
Indeed, two remaining cells on opposite lines are distinct, so a weight of one would repeat a
ray. The second test holds because t orthonormal vectors in t coordinates span the entire
coordinate subspace.
Two such arrays have the same type if independent row and column permutations identify
them. We can also exchange the two squares, or transpose the grid and exchange the roles
of the intersecting lines. The latter operation transposes their support matrix. We call the
orbits under the two further operations classes.
Extension test. Put the common cell of A, E first on both lines. Restore the singleton row
and column in the two colors, obtaining matrices P1 , P2 with Pℓ (i, j) = 1 for nonorthogonality
of Ai , Ej in square ℓ. Fix one of the seven other members Ek of E. The grid column B
through Ek has B0 = Ek . Try all types belonging to active classes for B, E, in both color
orders and both orientations, inserting the singleton in row zero and column k. Denote
the two resulting supports by Q1 , Q2 . Try all permutations of the seven columns before
insertion. We can leave the other seven members of B in sorted order since we will allow the
correspondence of their grid rows with those of A to vary freely.
Seek disjoint supports Z1 , Z2 for B in A. Require all rows and columns to have weight at
least two in each color and forbid singleton intersections between two rows or two columns
of either color. Require a common zero at (0, 0) and at least one common zero in positions
1, . . . , 7 of each other row and column. The latter is necessary because the two members in a
common grid row must be orthogonal in both squares. We need not test that the common
zeros admit a simultaneous choice of a full diagonal.
Test (10.1) must hold no matter which of the three bases we expand in. More explicitly,
define F (D, P, Q) to mean that
(P QT )ij = 0 =⇒ Dij = 0,

(P QT )ij = 1 =⇒ Dij = 1.

Use ordinary integer multiplication. In each color, dropping the subscript, require
F (Z, Q, P ),

F (Q, Z, P T ),

F (P, Z T , QT ).

The three products count intersections of supports in E, A, B respectively.
The search can be performed with sixteen lists, one for each row and column of the ternary
matrix Z. For a row enumerate pairs of disjoint subsets of eight positions satisfying the
weight and common-zero conditions. Retain the row if it meets the first two F tests for
that row. For a column use the first and third tests. Branch on a shortest remaining list,
pruning all other lists by the singleton rule on parallel lines and equality at the crossing for
perpendicular lines. An empty list fails the branch. This procedure tries every possible Z
subject to the stated tests.
Elimination. Start with all classes active. To keep a class, for each k require at least one
extension using an active class for B, E. Repeat for the transpose of the representative. The
tests commute with independent permutations of the reduced lines and swapping the colors.
In particular it suffices to do this for one representative and its transpose. Any actual solution
retains all its classes after every round. A witness for each test is given by the corresponding
lines of the solution, with the grid transposed when needed.
30


Orthogonal quantum Latin squares of maximal cardinality

§ 11

Order-eight computation

Count

Initial matrices before identification
Row-sorted matrices after column permutations
Types up to row and column permutations
Classes after color swap and transposition
Classes retained after one simultaneous round
Classes retained after two simultaneous rounds

679
827 960
585
171
1
0

The complete enumeration is in obstruction8.cpp. To generate the catalog, read the
ternary arrays in row order and keep at least the lexicographically greatest array under row
and column permutations. At each step sort the new row in descending order within each
consecutive block of columns identical so far. Restrict every future row to have sorted version
under those same blocks at most the chosen row. Both conditions hold for a lexicographic
maximum. Check weight feasibility and the singleton test while adding rows, then test the
full arrays as specified above. This gives 679 arrays before deduplication. Sorting the rows
after each of the 7! column permutations identifies types. The 827 960 matrices count the
resulting distinct row-sorted patterns across all types. Thus the empty last round proves
M2 (8) impossible.
An alternative computation lists row multisets directly, without pruning by column
symmetry. For each occupied position it checks for a perfect matching containing that
position. This is equivalent to the second catalog test by Hall’s theorem applied after fixing
the edge. For extensions it assigns rows of Z and checks the columns at completion. The
programs agree on the row-sorted patterns, both partitions of the catalog, and the two
elimination counts.

11

The exclusion at order nine

At order nine it is useful to study the transitions between all pairs of parallel lines as a
pair of graphs. First we bound how often the same subspaces can occur. We then state the
finite information needed and give the graph argument. The computation establishing this
information follows in Section 12.
Theorem 11.1. At order nine there is no orthogonal pair in which both squares have maximal
cardinality.
Assume for contradiction that there is a pair at order nine. Refer to the two squares X, Y
as colors and their entries at a cell s as xs , ys . Each of the 18 grid lines is a basis in each
color. Compare the bases of two parallel lines E, A, initially two rows. In the first color form
the binary matrix
Pij = [⟨xAi , xEj ⟩ ̸= 0].
Form Q in the second color. We may order the cells of each row independently. The grid
columns give a perfect matching of common zeros of P, Q. Product orthogonality also gives
Pij Qij = 0 at every position. Each support is that of a unitary matrix. Every row and
column has weight at least two by distinctness of the rays, hence at most six.
A block of a support means a connected component of its bipartite graph. Each block
gives a common coordinate subspace of the two bases. Indeed, the vectors on either side are
orthogonal to the complementary set on the other side, so their two spans agree. The size of
a block is the number of vertices on either side. A block of size two is full. A block of size
three is full or has just one zero. Two zeros would have to be in different rows and columns,
giving a singleton intersection of two rows, impossible by unitarity.
31


Orthogonal quantum Latin squares of maximal cardinality

11.1

§ 11

Common subspaces

Say a row uses a d-space W in one color if d of its vectors form a basis of W . We work in
color X without loss of generality.
Lemma 11.2. No three rows use the same two-dimensional subspace.
Proof. Suppose they do. Call the six cells in this subspace anchors and denote their vectors
by xi , yi , 1 ≤ i ≤ 6. Vectors from different anchor rows in W cannot be orthogonal. Otherwise
one repeats the ray of the other’s mate in its row. Thus all six columns are distinct, and
y1 , . . . , y6 are orthonormal, using product orthogonality between rows and Latin orthogonality
within each row. Write D for their three-dimensional orthogonal complement.
For each i let wi be the mate of xi in W in its row. Say a cell s contributes to i if
⟨wi , xs ⟩⟨yi , ys ⟩ ̸= 0.
No anchor contributes. At a contributing cell the projection of xs to W is a nonzero multiple
of wi , because xs must be orthogonal to xi . Its norm is strictly less than one by distinctness
of rays. Also ys is orthogonal to every yj for j ̸= i, since a nonzero projection cannot be
perpendicular to two different anchor rays. No cell in an anchor column contributes. In
column i the Y inner product vanishes, and in another anchor column the projection would
be perpendicular to two different anchor rays.
Expanding wi ⊗ yi in the product basis gives
1=

∑︂

|⟨wi , xs ⟩|2 |⟨yi , ys ⟩|2 .

s

Each of the three remaining columns contributes strictly less than one. Indeed its second
factors sum to one and all contributing first factors are strictly smaller than one. Thus each
i needs at least two columns. But in a single column choose one contributing cell for each
label i present. Their ys lie in Cyi ⊕ D. Their projections onto D are nonzero by distinctness
of rays and mutually orthogonal by the column condition and the distinct labels. There are
at most three such labels. The total number of incidences is at least 12 and at most nine, a
contradiction.
Lemma 11.3. No four rows use the same three-dimensional subspace.
Proof. Consider the twelve cells of such a subspace. Between any two triples at most one pair
is orthogonal in X, by the size-three observation in Section 11. At least three pairs of cells
from different rows share a column, as there are just nine columns. They are orthogonal in
both colors.
The graph on these twelve cells joining nonorthogonal Y vectors therefore has at
(︁ )︁
most 42 − 3 = 3 edges. Distinct components span orthogonal subspaces. A component with
k ≥ 2 vertices and e edges has rank at least two, so the loss of rank is at most k − 2 ≤ e − 1.
If the graph has an edge the total loss is at most 3 − 1 = 2, and otherwise it is zero. This
gives rank at least ten in either case, which is impossible.
Write T for the support type with three blocks of size three.
Lemma 11.4. Four rows cannot have all six of their transitions of type T in the same color.
Proof. Fix one of the rows E. Each other row partitions the nine labels of E into three
triples. Consider two such rows A, B and the partitions they induce. Let I be an A-triple
which is not a B-triple. It cannot meet three B-triples. Indeed any member of the A-basis on
I uses at least two coordinates of E. Each nonzero singleton in a different B-triple supplies
at least two nonzero B-coordinates, exceeding three.
32


Orthogonal quantum Latin squares of maximal cardinality

§ 11

Thus I = L ∪ {e} with |L| = 2, where L lies in one B-triple and e in another. Every Avector using e has a nonzero projection on span L and already uses at least two B-coordinates
from the triple containing e. Its projection on span L must therefore be a multiple of a
single B-vector lying in span L. There is at most one such B-ray, since two would give
two zeros in the same column of a three-block. All A-vectors using e consequently lie in
one two-dimensional space. There are exactly two of them. The third lies in span L and is
perpendicular to the indicated B-ray.
In particular e is determined by A, I alone, as the unique column of weight two in the
block. The B-ray in span L is also determined by A, I, as the ray perpendicular there to the
third vector. If two other rows both change this same triple of A, they repeat a ray.
If all three partitions agree, Lemma 11.3 applies to any triple. Otherwise choose a partition
different from both others, naming its row A. Each other partition changes at least two of the
three A-triples. They change at least one in common, which is impossible by the preceding
argument.

11.2

The finite information used

Call a support small if it has one of the following forms, up to independent permutations on
the two sides.
• U consists of blocks of sizes 2, 2, 2, 3.
• T consists of blocks of sizes 3, 3, 3.
• V consists of two blocks of size two and a block of size five. On five letters a, b, c, d, e the
latter has rows
abcd, abcd, abe, abe, cd.
The transpose of the displayed block is equivalent to it. In particular every row and column
of a V support has weight at most four. The size list 2, 2, 5 alone does not suffice for this
designation.
For rows E, A, a small path in color X is a third row B such that the two transitions A, B
and B, E in X are small. A path induces a pair of partitions, one of the A-basis and one
of the E-basis, from those two transitions. We use H, G for connected supports of size nine
with roles specified below. These labels depend on the comparison in the other color.
Proposition 11.5 (Computer-assisted classification). For a pair of distinct rows the two
types, in either order, are among
U U,

T T,

T H,

V H,

U G.

The following conditions hold in either color.
1. A transition labeled G has no small path with both steps of type U .
2. For H a small path is possible only with two T steps. At most one pair of induced endpoint
partitions is possible. For the H opposite a V there is no small path at all.
3. A transition U has no small path.
4. Fix a transition V and distinguish either endpoint E. On a small path the step at E is of
type V or T . For the former, all induced partitions at E contain one fixed pair as a part.
For the latter, all induced partitions at E contain one fixed triple as a part.
The finite verification of Proposition 11.5 is given in Section 12. It uses Lemma 11.2,
which was proved independently of this classification.
Corollary 11.6. In either color, an H transition has at most one small path, and a V
transition has at most three.
33


Orthogonal quantum Latin squares of maximal cardinality

§ 11

Proof. Suppose two paths through B, C exist for H between E, A. Both have type T T and
give identical partitions on each end. Thus B, C both use the same three triple subspaces
from E. Their transition has these three blocks, each connected since it cannot split into
smaller blocks of size at least two. The same applies using A. Connected components of
the B, C transition are unique. Hence the decompositions from E, A give the very same
subspaces, contradicting connectedness of their transition.
For V , Lemma 11.2 permits at most one intermediate row using the fixed pair at E.
Lemma 11.3 permits at most two using the fixed triple there.

11.3

The two graphs

Proof of Theorem 11.1 from Proposition 11.5. On the nine rows define two graphs by joining
a pair if the transition is small in the corresponding color. Every pair belongs to at least one
graph. The degrees therefore satisfy dX (v) + dY (v) ≥ 8 at each vertex. A small path between
two vertices is precisely a common neighbor in the graph. The labels of the nonedges are
G, H.
First, the U edges form a matching in either graph. If two meet, their opposite side of
the triangle cannot be small, since a U edge would have a small path. It cannot be H or G
either, by the conditions on those types.
Now let EF be a U edge in X. For any other X neighbor R of E, the pair F R is outside
the graph and cannot be H, as the path through E uses a U . Thus F R is G, so it is a U
edge in Y . By the matching property there is at most one such R. Both endpoints have X
degree at most two. Neither can be incident to a U edge in Y , since that would also give it
Y degree at most two. In particular F cannot be incident with an edge F R of type U in Y .
Hence no such R exists at either end.
It follows that in Y both E and F are adjacent to all seven remaining vertices. Among these
seven, every pair has two common Y neighbors, so none can be H there by Corollary 11.6.
The missing Y edges among the seven are G and hence form a matching, being U in X. The
Y graph on the seven contains a clique of four, by omitting one endpoint of each missing
edge. Every edge in this clique has at least four common Y neighbors, two within the clique
and E, F outside it. Thus each is T , contradicting Lemma 11.4. This eliminates U and G
entirely.
Suppose next that EF is V in X. It is H with no small path in Y . Thus every other
vertex must be adjacent in X to at least one of E, F . Adjacency to just one would give an H
in X with a small path containing a V . Consequently all seven are common neighbors in X,
contrary to Corollary 11.6.
Only T T and T H remain. In either graph a nonedge has at most one common neighbor.
The same holds for an edge. Otherwise two common neighbors would have to be adjacent
themselves, giving a four-clique of type T . Counting common neighbors in the two graphs
gives
(︄ )︄
(︄(︄
)︄ (︄
)︄)︄
(︄ )︄
9
∑︂
9
dX (v)
dY (v)
4
72 = 2
≥
+
≥ 9·2
= 108,
2
2
2
2
v=1
a contradiction.

34


Orthogonal quantum Latin squares of maximal cardinality

12

The finite computation at order nine

12.1

Catalog of parallel supports

§ 12

We detail the finite computations proving Proposition 11.5. The inputs are binary supports.
All choices of complex entries with such supports must pass the tests, regardless of possible
cancellations when there are two or more summands.
Single-support tests
Rows of a unitary support never meet in a singleton, and the same holds for columns. For a
subset S of rows let J be the set of columns touched and K the columns hit at least twice.
1. |J| ≥ |S|. In equality no row outside S meets J, since the selected rows span all its
coordinates.
2. The rows of S touching K, restricted to K, are nonzero and mutually orthogonal, since
every common coordinate belongs to K. Their number is at most |K|. In equality they
form a basis after normalization. Thus no two columns in K can meet in exactly one of
these rows, since the rescaled submatrix is unitary.
Use these tests and their transposes. It suffices to check proper subsets. For the second test
subsets of size less than three need no further checks after the singleton tests. For supports
of intersecting lines used below a known entry of weight one is allowed at the intersection.
The subset assertions still hold.
Enumeration and symmetry
For two parallel rows E, A, list pairs P, Q as in Section 11 with these single-support tests.
Identify row and column permutations applied to the two matrices together, simultaneous
transposition and interchange of colors. This is valid because the matching of grid positions
is sought later. A description of the enumeration in order9.cpp follows.
1. Put the lighter support first, so its weight is at most 9 · 8/2 = 36. List its rows in
nondecreasing weight order, each of weight two through six. For each fixed weight order we
may maximize the row strings lexicographically under column permutations and allowed
row permutations. Within columns still identical on the prefix, sort the new row with ones
first. A future row of the same weight, similarly sorted using the groups before this step,
cannot exceed the new row. Otherwise choosing it now would improve the string. These
rules retain a representative. Check singleton intersections, the total weight budget and
that each column can still reach weight two. Check the transposed weights and singleton
tests and then the subset tests.
2. Canonicalize a binary support up to row and column permutations. At each step choose
the largest next row after sorting within tied column groups. Branch over all rows attaining
it, ignoring identical duplicates. Each branch refines the groups and fixes that row. Keep
the largest complete string. For a pair of matrices use the same procedure with the P
mask first and the Q mask second in the comparison at each row. Within a group place
P first, Q second and common zeros last. All permutations preserving earlier rows are
available within the tied groups, so this procedure really does compute a canonical form.
3. For P take the lesser of the binary forms of P and its transpose and discard duplicates.
For speed reorder the rows by decreasing weight with equal strings contiguous. List rows
of Q disjoint from P with weight at least two and leaving a common zero. Require total
weight at least that of P . Sort within equal P rows and within tied columns that are

35


Orthogonal quantum Latin squares of maximal cardinality

§ 12

identical in P and in the Q prefix. These simultaneous restrictions hold at a lexicographic
maximum under the corresponding permutations. A pair of columns that has met once
in Q must have room to meet again in a later row outside P . Require at least t distinct
common-zero columns in the first t rows.
4. Apply the remaining single-support tests to Q and find a perfect matching of common
zeros by exhaustive assignment. When weights tie, the minimum binary form across
transposition and color choices must be that chosen for P . Of the orientations giving this
same first binary form retain the least canonical pair under a fixed order. Deduplicate.
No completeness argument depends on removing all duplicates.
The first pass gives 12 676 019 row strings, 57 909 after the transposed simple tests and
21 093 after the subset tests. This gives 3 858 first supports. The total catalog contains
1 078 227 pairs. The implementation uses two separate ordering conventions. During generation the first column is the low bit of each mask. Canonicalization places the first tied group
in the high bits. These separate maximizations need not pick the same representative.
A class handled before testing the other lines
We can test cheaply whether a connected support could arise through two U steps. In
coordinates of the intermediate basis, fix the first U support, once for each possible threeblock. On the other side choose the three coordinates for the triple, its possible missing letter
in one row (or none), and any partition into pairs of the six remaining coordinates. Orders of
rows at either endpoint do not matter.
For a pair of endpoint vectors, disjoint supports force a zero inner product and a singleton
intersection forces a nonzero inner product. Enumerate both possibilities at all remaining
positions. Apply the single-support, weight and connectivity tests and take the canonical
binary forms. The implementation sorts the rows of the two masks of forced and possible
nonzeros and, between equal such rows, orders the choices of the final support. If the possible
support is disconnected, its subgraphs cannot give a connected support. The 241 distinct
mask templates give 49 connected support forms. The list contains every connected transition
through two U steps that could occur in an orthogonal maximal pair, in particular with all
weights at most six.
When one matrix has type U and the other is connected and outside that list, label the
latter G. Set all 179 767 such pairs aside. They are retained throughout the proof and can
serve as column transitions in later tests. This establishes part 1 of Proposition 11.5. The
remaining 898 460 cases are the initial input for the next step. These include U with a
connected partner inside the list of 49 forms. All such comparisons must be eliminated.

12.2

Crossing columns

A single crossing column
For a common zero (i, j), try the column B containing Ej , Ai . Every other member b of B
has a word of four binary masks, its supports
(x, y, a, b′ )

in

(EX , EY , AX , AY ).

Here subscripts indicate colors. The first two masks are disjoint and avoid j, the last two are
disjoint and avoid i. They all have weights two through six. The two fixed members have
known words, with the appropriate singleton in their own basis. The following tests are used
by Transform and Solver.

36


Orthogonal quantum Latin squares of maximal cardinality

§ 12

One member. For a triangle of unit vectors expand an inner product through an orthonormal basis. If the corresponding supports have empty intersection, the result must vanish.
With exactly one term it must be nonzero. We use both directions, for example to test (x, a)
by expanding through EX and through AX . Explicitly, with pu denoting row u of P ,
{u : |pu ∩ x| = 1} ⊆ a ⊆ {u : pu ∩ x ̸= ∅}.
Apply the same test to P ⊤ with a, x exchanged. A further rule concerns a triangle in which
two of the three expansions reduce to one term at the same three vectors. If the three absolute
inner products are α, β, γ, the two equalities α = βγ and β = αγ with positive factors force
γ = 1. Reject this when the two vectors defining γ are in different cells. Known coincident
endpoints are exempt. Repeat in Y with Q.
Several members. List seven words, allowing repetitions. For two of them forbid singleton
intersections in any of the four masks by orthogonality in B. For a block of P , the inner
product of the projections on its common subspace can be computed in either of its coordinate
sets. Thus an empty intersection within the block on one side and a singleton on the other
are forbidden. Apply this also to Q.
For a subset of d chosen nonendpoint members of B in the X color let J and I be the
unions of their E and A masks. If L is the actual unitary with support P taking E coordinates
to A coordinates, then
rank LI c ,J ≤ |J| − d.
Indeed, d independent vectors on J map to zero outside I. To bound this rank below, choose
a row with fewest positive remaining hits, record one hit, delete all columns hit by that row,
and repeat. The recorded entries give a triangular minor with nonzero diagonal. A rank
bound of one also forces all nonzero rows of the submatrix to have identical supports. Test
both directions in both colors, and apply the subset dimension tests whenever useful.
Completion and pruning. Including the two fixed words gives four transition supports
from B to the two original rows. Use the single-support tests. In each support all coordinates
must appear, at least twice except for the known intersection coordinate. Any pair of
coordinates appearing together must occur together at least twice. For every Au , Ev also
expand through B. A nonzero entry of P or Q requires at least one term. A zero entry permits
zero or at least two terms. If a nonendpoint b would be the sole term for γ = |⟨xAu , xEv ⟩|, put
α = |⟨xb , xAu ⟩| and β = |⟨xb , xEv ⟩|. Then γ = αβ. If also α = βγ or β = αγ by a one-term
expansion, one of α, β is one, repeating a ray. In such a case a second term is required. The
same applies in Y .
The program stores these requirements using sets of features, with flags for seen once,
seen at least twice and requiring a second occurrence by the triangle rule. A required feature
must still have a compatible word supplying it. Choose a missing requirement, breaking ties
in the feature order by index. For each available word covering it, try a branch in which
that word is the least covering word used by the remaining multiset. Remove incompatible
words and only those earlier words covering that same requirement. Leave the selected word
available for repetitions when compatible with itself. When no requirement remains, try each
possible least word of the remaining multiset. This tries every feasible multiset, since the
seven positions have no prescribed order. In the next part tests on a different column likewise
use only the existence of a matching to these positions.
Delete a common zero when the column is impossible, also deleting copies from identical
rows or columns of the original paired support. Such copies are equivalent under a permutation
preserving P, Q. Discard the pair if available common zeros lose their perfect matching.
37


Orthogonal quantum Latin squares of maximal cardinality

§ 12

Two crossing columns
Suppose the first test has retained a family of supports. It applies equally to parallel columns
by transposing the entire grid. This permits a stronger test with a second column B ′ through
Ek , Al , where k ̸= j and l ̸= i. Figure 2 shows the two proposed matches.
Signatures. View a pair of disjoint supports as a matrix with letters 0, X, Y . For ordered
rows r, s and distinct matched zero columns c, d, record the nine counts
#{u : (Mru , Msu ) = (α, β)}

(α, β ∈ {0, X, Y })

and the two letters Mrd , Msc . Record also the signature of the rows c, d of the transpose
with marked columns r, s. Require the two marked zeros to extend to a perfect matching
of common zeros. Make a list of individual signatures and of ordered pairs of signatures
obtained together. Include both color orders and both orientations for every surviving pair,
including all U G pairs. These records are invariant under reordering the unmarked positions.
Each count is at most six, since each of X and Y occurs at least twice and at most six times.
Three bits per count and four bits for the cross letters suffice. For a partially assigned line,
subtract the contributions of the two marked positions and store all coordinatewise smaller
histograms with the same cross letters.
Comparison of A with E

Three rows of the grid
′

B

B

E

Ej

Ek

A

Ai

Al

R

v

..
.

w

j

k

i

···

0

Mik

···

l

···

Mlj

0

···

The two zeros mark B and B ′ .
Cross letters lie in {0, X, Y }.

..
.

Figure 2 A proposed second crossing column. The indices on E and A are local to those bases. The
common-zero matching tells which entries lie in the same grid column. The row pairing of the seven
extra members, such as v and w, is still to be determined.

Testing the columns. For each possible second match (l, k) perform the following necessary
checks.
1. From the words already assigned in B, read the two support rows of Ek , Al against B.
In the parallel comparison B ′ , B, they must give a listed signature with the cells Ej , Ai
marked. This applies also to partial histograms while building B.
2. Build B ′ by the single-column test. For each of its additional words w try every possible
partner v in B in the same grid row R. These two cells are orthogonal in both colors.
Use the same singleton and block projection tests as for two members of a column. Their
supports in E must give a listed signature of R, E with j, k marked. Their supports in A
must do likewise with i, l marked.
3. For w enumerate possible supports against B itself. In each color intersect the two lists
given by the single-member tests through E and through A. Require the two masks to be
disjoint, with a common zero at the proposed partner v. Paired with each of Ek , Al in
turn, this row against B must give a listed signature with the corresponding marked cells.

38


Orthogonal quantum Latin squares of maximal cardinality

§ 12

Keep all possible partner labels. These masks need not be made consistent across different
w, a relaxation.
4. At the end require a matching of the seven extra cells of B ′ to the seven in B using the
partner labels. Also read the two support rows of Ej , Ai against B ′ and require that this
signature and the one in step 1 appear together in the list of paired signatures. The
partial-histogram test on B ′ can be used throughout, with (i, j) required as a match.
Whenever a partial histogram test is made, require the possible matches on the remaining
positions to admit a perfect matching. During a test of the second column, force the original
match (i, j) in this check. Any actual ordering of the grid supplies such a matching.
For a completed first column B, the retained possibilities for (l, k) must contain a perfect
matching of the eight remaining positions of A and E. Each second column can be tested
independently. Failure of this requirement rejects this completion of B. For a given first
match all possible completions have to fail before the match is deleted. Identical-row or
identical-column symmetry remains valid since the existence of the initial matching is invariant
under those permutations.
Limits and bookkeeping. All positive tests are used as necessary conditions only. The
finite work limits in the implementation are conservative. Exhausting any local budget retains
that possibility. A case deferred altogether is included both when forming the next list of
signatures and in the final analysis if still present. A rejected case always lacks a matching
after complete failures of individual tests. To see the validity of iteration, suppose a pair
of squares exists. At the start every one of its parallel comparisons occurs up to symmetry.
Every signature it needs is then available. Its actual columns and matchings pass all tests, so
all of its comparisons are retained at the next step as well. This argument also permits using
information from deletions earlier in a single test of a fixed pair.
Pass
Initial
One column
One column
One column
Two columns
Two columns

First nodes

Stops

Second nodes

First completions

Retained

–
450
1500
6500
9000
32 000

–
2
5
9
3
6

–
–
–
–
200
1000

–
–
–
–
30
120

898 460
14 962
1187
432
266
242

Table 1 A run of the support reduction. The counts omit the reserved U G cases throughout. Work
limits apply per first match or per second match, as appropriate. The stops column limits how many
inconclusive first matches are needed before retaining a comparison.

Table 1 reports the computation. Its finite conclusion is the following.
Proposition 12.1 (Output of the support reduction). From the 898 460 comparisons outside
the reserved class, the crossing-column tests leave a list of 242 comparisons. In particular
every parallel comparison in a hypothetical solution is equivalent either to a reserved pair or
to a member of this list.
The complete enumeration and reductions are implemented in order9.cpp. The program
can leave T T, U U, T H and V H for the final test as soon as the single-column rounds finish,
since the argument below checks the extra conditions on V, H. A different ordering in the
enumeration may change the intermediate counts. The program reports failure if any other

39


Orthogonal quantum Latin squares of maximal cardinality

§ 12

type remains after all rounds. In the reported run, the residual cases, including all those
deferred in this way, have the following types.
UU TT TH V H
Retained 68 86
66
22
Rechecking the discarded comparisons
For each pass we store a list in the order of its input comparisons. An empty record means
that the comparison is retained. For a discarded comparison the record gives just the common
zeros whose tests failed, in the order of deletion. A position has code 9i + j, with indices
starting at zero. The record contains neither a proof of failure nor information about the
search tree.
The separate program columns.cpp starts from a second computation of the reserved
class. At each indicated position it constructs the domain of four-mask words anew. It
uses the same necessary conditions, with a different traversal. For the least supplier chosen
in a branch it fixes the entire multiplicity before moving on. This multiplicity is bounded
by the smallest of the four mask sizes, since orthogonal vectors with the same support are
independent in that coordinate subspace. At a complete assignment it tests the rank bounds
for every subset of at least two nonendpoints. In the last two passes it reconstructs the
signature sets from all cases still present at the start of the pass, including the reserved class.
A secondary search that reaches its limit returns a possible extension. A first-column search
that finds a possible extension or reaches its limit fails to verify the proposed deletion.
After deleting a position and all its copies under permutations of identical rows and columns,
the checker proceeds with the diminished graph of possible matches for that comparison. For
a discard it ultimately requires a set of rows with fewer common-zero neighbors than rows, by
direct enumeration of subsets. In the five successive passes it checks 974 204, 17 521, 912, 229
and 35 indicated deletions. The 898 218 discards and the remaining list of 242 comparisons
agree with Proposition 12.1.

12.3

Small paths and partitions

The file profiles.py checks the remaining assertions of Proposition 11.5. It first checks
the number and distinctness of the cases, the weights, singleton and subset conditions in
both orientations, component balance, disjoint colors, the common-zero matching and the
identity of the archived list. It checks the forms of the residual supports, including the precise
five-block of V .
The tests
Let P denote the support between A and E in one color. Its row Pi is identified with a set of
column labels. For a proposed intermediate row B on a small path, let R, C be the partitions
of the labels of A, E induced by their transitions to B. Use the following necessary conditions.
1. Neither partition contains a pair already a two-block of P on the corresponding side.
Otherwise three rows use the same plane, contrary to Lemma 11.2.
2. For i, i′ in different parts of R and J ∈ C, the number |Pi ∩ Pi′ ∩ J| cannot be one. Indeed
the projections of these two A-vectors onto the span of EJ are orthogonal, since in B they
have disjoint support and that subspace is a coordinate subspace of B. Use the transposed
rule as well.
3. In a rectangle I × J of R × C containing a nonzero of P at least two rows and at least
two columns are nonzero. The two subspaces are spanned by subsets of B, which must
40


Orthogonal quantum Latin squares of maximal cardinality

§ 13

intersect if the rectangle is nonempty. A common B-vector uses at least two coordinates
on each side. Each corresponding A-vector projects nontrivially onto the E subspace, and
conversely.
4. For a pair {i, i′ } in R, each of the two corresponding B-vectors has nonzero coordinates on
both A entries. Its E support contains the symmetric difference Pi △ Pi′ . This difference
has size at most the maximum row weight of the step from B to E, which is three for U, T
and four for V . Use the transposed rule too.
List all partitions of the labels 0, . . . , 8 of each shape by taking successive subsets of the
prescribed sizes from the unused letters. For equal sizes choose increasing bit masks to remove
repetitions. There are 1260, 280, 378 partitions for U, T, V , respectively. For each ordered
pair test the conditions above. In the program a bit set holds possible partitions on the other
side. Step 2 intersects this set with the precomputed set of partitions keeping a specified
pair together. Steps 1 and 4 also act on one partition at a time. Then apply step 3 to every
remaining pair.
Results
For either form of U (full triple or one missing entry) there are no partition pairs. Among
the T H cases, 52 of the H supports allow none and 14 allow exactly one, each of type T T .
Each of the V H cases gives none on its H side. These counts refer to occurrences in the
retained list, allowing repetitions of the same single-color support.
∑︁
To make the last check explicit, encode subsets by the integer i∈S 2i . Use the following
row masks for V .
(480, 480, 400, 400, 96, 12, 12, 3, 3).
The only successful pairs of shapes (R, C) are V V, V T, T V , with counts 8, 4, 4, respectively.
For the indicated endpoint the common part over all successful pairs of a given last shape is
shown below.
Endpoint labels
Step V Step T
Columns of the displayed matrix
384
400
Rows of the displayed matrix
3
19
The first column of answers gives pairs, and the second gives triples. These conclusions
are preserved under all permutations of the labels. This proves part 4 and completes the
verification of Proposition 11.5, hence of Theorem 11.1. Together with Section 10, this
completes Theorem 1.2.

13

Consequences and remaining problems

Theorem 1.1 shows that requiring every local state to be different is compatible with a growing
number of pairwise orthogonal squares in every sufficiently large dimension. On prime-power
cubes n = q 3 with q ≥ 3, q =
̸ 5, Proposition 7.1 gives ⌊(q + 1)/2⌋ squares, the maximum in
its specified model. There is a large gap between the uniform power bound, the order n1/3
attained on these cubes and the sublinear upper bound of Theorem 1.3. One way to improve
the uniform estimate would be to construct more possible hole sizes at a given ordinary order,
reducing the size of the master needed to realize a remainder.
Let nmin be the least nontrivial order admitting a maximal pair, and let nall be the least
integer from which on every order admits such a pair. Our results give
10 ≤ nmin ≤ 27,

nmin ≤ nall ≤ 1239.

41


Orthogonal quantum Latin squares of maximal cardinality

§A

An exact value for either parameter remains to be determined. By Theorem B.1, reaching a
smaller order than 27 requires leaving the three-factor model in both squares. At orders 10
and 11 the restriction in Appendix A excludes constructions with a common regular action on
rows. Removing the symmetry hypothesis would require new information about interactions
between bases. The order-nine argument suggests studying how often several lines can use
the same subspace, even when the supports of individual transitions are feasible.

A

A restriction at orders nine through eleven

The exclusions through order nine use no symmetry assumption. The following further
exclusion concerns a common regular action on rows with columns fixed. For example, in a
construction by normalized character restrictions with a common subgroup of row characters,
translating a row index acts by a fixed diagonal unitary in each square.
Proposition A.1. For n ∈ {9, 10, 11} no pair witnessing M2 (n) has the following property.
There is a group G of order n indexing the rows such that simultaneous left translation of
the two row indices preserves whether the entries of two cells are orthogonal, in each square
separately.
Proof. For distinct grid columns i, j and one square, write Sij ⊂ G for the set such that the
−1
entries at (g, i) and (h, j) are nonorthogonal precisely when g −1 h ∈ Sij . Thus Sji = Sij
,
the two sets for the two squares are disjoint, and each set avoids the identity and has size
between 2 and n − 3. Use Sii = {1} with 1 the group identity.
For three columns i, j, k, put a = Sij , b = Sik and c = Sjk . Define T (a, b, c) by requiring
that for z ∈ G the number
#{(x, y) ∈ a × b : x−1 y = z}
is nonzero if z ∈ c and differs from one if z ∈
/ c. This follows from (10.1) in column i, since
for fixed row indices g, h in columns j, k, the intermediate index u gives x = u−1 g, y = u−1 h
and z = g −1 h. Require also T (a−1 , c, b) and T (b−1 , c−1 , a).
The program regular.cpp first lists the sets a satisfying the size and identity conditions
and T (a, a, {1}), T (a−1 , a−1 , {1}). A label is an ordered pair of disjoint listed sets. Fix one
column i and use the labels for (i, j), j ̸= i. Two labels are allowed together only if there exists
a third label on (j, k) meeting the three T tests in both squares. For each square the incidence
matrix of the n − 1 sets against G \ {1} is also a reduced support of two intersecting grid
lines. Indeed, compare column i with the row indexed by the identity and invert the indices
in column i. Thus the row and column weights lie in [2, n − 3] and singleton intersections of
two rows or two columns are forbidden.
For orders 9 and 10 enumerate nondecreasing lists of n − 1 pairwise compatible labels,
allowing a repeat exactly when the label is compatible with itself. The order of the other
grid columns is arbitrary. Apply the incidence tests, pruning as soon as the remaining places
cannot meet a weight bound. An order-nine group is abelian. At order ten the normal
subgroup of order five is acted on by an involution, either trivially or by inversion. This gives
the following list, with D10 denoting the symmetry group of a pentagon.
G
Z9 Z23 Z10 D10
Labels
6 24 204 1532
Surviving lists
0
0
0
0
For order ten an alternative enumeration counts all compatible length-nine multisets before
applying the incidence test. There are 18 in the cyclic group and 4 027 730 in the dihedral
group. None covers every nonidentity element even once in both colors.
42


Orthogonal quantum Latin squares of maximal cardinality

§B

At order eleven we can give a direct proof. Work in F11 with a label (A, B). For either
set D every nonzero difference has multiplicity zero or at least two by row orthogonality.
We first show |D| ≥ 5. If there is a three-term progression, normalize it affinely to 0, 1, 2.
With at most four points, repeating difference 2 requires a fourth point in {−2, −1, 3, 4}, and
then difference 3 occurs only once. In the absence of a progression, two pairs repeating a
nonzero difference have disjoint endpoints. With at most four points we can normalize to
{0, 1, t, t + 1}. The differences up to sign are 1, t, t + 1, t − 1 with multiplicities 2, 2, 1, 1 before
coincidences. If t + 1 = ±1 or t + 1 = ±t, either points coincide or t = −2, −1/2. These last
values give progressions (−2, −1, 0) and (0, 1/2, 1), respectively. Repetition would therefore
require t + 1 = ±(t − 1), impossible for four distinct points.
Thus both sets have size five. If a difference d =
̸ 0 were absent, the cyclic gaps in units of
d would be 2, 2, 2, 2, 3 in some order. Then 3d would occur just once. Hence all ten nonzero
differences occur exactly twice by counting. Since B is the complement of A ∪ {0}, for d =
̸ 0
we have
2 = |B ∩ (B + d)| = 11 − 12 + 2 + 1A (d) + 1A (−d).
Thus A takes one from each opposite pair and
(︂ ∑︂ )︂2

−2

a

=

a∈A

∑︂

∑︁

a∈A a

2 = 0. Consequently

(a − b)2 = 2

a,b∈A

∑︂

d2 = 0.

d̸=0

The nonzero squares S = {1, 3, 4, 5, 9} likewise sum to zero and take one from each opposite
pair. Choose the sign of A to differ from S in at most two choices. Changing one or two signs
in S cannot preserve its sum. Thus the label is S, −S in one order.
In the color with support h − g ∈ S, let Ps be the sum of the arguments of the eleven
entries in positions (g, g + s), modulo 2π. For d ∈ S, rows g, g + d share exactly two positions
with offsets (4d, 3d) and (5d, 4d) in the two rows. Indeed dS = S. The two terms in row
orthogonality must be opposite. Summing their phase differences over g gives
2P4d − P3d − P5d ≡ 11π

(mod 2π).

Each of 4, 3, 5 permutes S by multiplication. Summing over d ∈ S gives 0 ≡ 55π (mod 2π),
a contradiction.

B

The exact minimum for the three-factor formula

The example at order 27 uses the vectors in (3.1) in both squares. We now allow any
placement of those rays in one square and impose no construction on its partner. Even the
zero pattern alone gives a sharp bound.
For n0 , n1 , n2 ≥ 2 put N = n0 n1 n2 and read subscripts modulo three. For every word
h = ((hj,0 , hj,1 ))2j=0 , with hj,b ∈ Znj , let
⎛

ξh (t) = N −1/2 e ⎝

2 t h
∑︂
j j,[tj+1 ̸=0]

j=0

nj

⎞
⎠,

t∈

2
∏︂

Znj .

j=0

The two ratios used in Proposition 3.1 recover the word. Call a square of order N a threefactor square here if in some orthonormal coordinates it uses these N 2 rays once each. No
conditions are imposed on the letters of the words along lines.
Theorem B.1. Suppose the cells of an orthogonal pair X, Y of quantum Latin squares of
order N can be labeled bijectively by the words so that
⟨Xh , Xh′ ⟩ = 0

=⇒
43

⟨ξh , ξh′ ⟩ = 0.

(B.1)


Orthogonal quantum Latin squares of maximal cardinality

§B

If one factor is 2, both other factors are at least 4. In particular, among all choices of the
factors, the least order of an orthogonal pair with at least one three-factor square is 27, even
allowing repeated rays in the partner. The bound is attained with both squares maximal.
Proof. For two words put aj = nj [hj,1 = h′j,1 ] and dj = nj [hj,0 = h′j,0 ]. The character sums
give
F (h, h′ ) := N ⟨ξh , ξh′ ⟩ = a0 a1 a2 +

2
∑︂

(dj − aj )aj−1 .

(B.2)

j=0

Indeed, write χj,b (x) = e(x(h′j,b − hj,b )/nj ). In the sum for F , each summand is the product
over j of
(︁
)︁
χj,1 (tj ) + [tj+1 = 0] χj,0 (tj ) − χj,1 (tj ) .
Each correction requires zero in the next coordinate, which makes the next correction vanish.
Thus no two corrections contribute together. The base term sums to a0 a1 a2 and the single
correction at j to (dj − aj )aj−1 .
On every grid line both the X and the Y vectors form orthonormal bases of CN . By (B.1),
distinct cells on a line have F = 0. For any two distinct cells with F ̸= 0, their X vectors
have nonzero inner product. Orthogonality of the products Xh ⊗ Yh then forces their Y
vectors to be orthogonal.
Suppose a factor is 2 and another is at most 3. By cyclic rotation write the factors as
(2, m, k), taking m = 2 if two factors are binary. Write the words as (p, r; q, s; u, v) with p, r
bits. Set
b = [q = q ′ ],

B = [s = s′ ],

c = [u = u′ ],

C = [v = v ′ ],

′

e = (−1)p−p ,

′

f = (−1)r−r .

Substitution in (B.2) gives
F = m(1 + f )(b − B) + mkB(c + f C) + kC(e − f ).

(B.3)

Three binary factors. For m = k = 2, write the word difference as (p, r; q, s; u, v) ∈ F62 .
By (B.3), F/4 is an integer whose reduction modulo two is
Q = (1 + r)(s + q) + (1 + s)(u + v) + (1 + v)(r + p).
For distinct words |F | < 8 by distinctness of the model rays, so F = 0 exactly when Q = 0.
The polar form β(x, y) = Q(x+y)−Q(x)−Q(y) is nondegenerate. Pairing with the coordinate
vectors for p, q, u first forces v, r, s to vanish in the radical, and pairing with the remaining
three forces q, u, p to vanish.
Translate labels to put a chosen cell at zero. Its row and column each span a totally
isotropic space for β, since Q vanishes on the labels and their pairwise sums. Each span
has dimension at most three and contains eight labels, so the two lines are complementary
three-spaces A, B meeting only at zero. The pairing between them is nondegenerate. In the
transition between their Y bases remove the common vector. A row indexed by x ∈ A \ {0}
can be nonzero only at y ∈ B \ {0} with β(x, y) = 0. Two distinct nonzero elements of A
induce independent functionals on B with just one common nonzero kernel element. Thus
two rows overlap in at most one position, hence in none by orthogonality. Seven disjoint
nonempty supports in seven positions are singletons. The two lines therefore have the same
set of Y rays.
Applying this at every cell shows that all lines have the same set of eight Y rays. The
eight cells with the Y ray of the origin have pairwise orthogonal X entries. Their labels
therefore form a third three-space on which Q vanishes, meeting A and B only at zero. It
44


Orthogonal quantum Latin squares of maximal cardinality

§B

is the graph of an isomorphism T : A → B. But Q(x + T x) = 0 implies β(x, T x) = 0,
making (x, y) ↦→ β(x, T y) a nondegenerate alternating form on a three-space, impossible since
alternating forms have even rank.
Two bases from opposite bits. We now have k ≥ 3. For fixed r, s, u, (B.3) gives
F = 2m(b − 1) + mk(1 + C) + kC(e − 1) > 0.
The lower bounds for C = 0, 1 are m(k − 2) and 2mk − 2m − 2k respectively. Thus the N
vectors of Y obtained by varying p, q, v form a basis. Also, each line contains exactly one cell
for every triple (r, s, u), since there are N triples and none can repeat.
Between this basis and the one with r reversed, keeping s, u fixed, we have F = mk(1 −
C) + kC(e + 1). It vanishes precisely when v ′ = v and p′ = 1 − p. Hence
spanq {Yp,r;q,s;u,v } = spanq {Y1−p,1−r;q,s;u,v }.

(B.4)

Indeed, each vector on the left is orthogonal to all vectors outside the indicated block of the
second basis, and both spans have dimension m. In every line the two cells with the same
s, u and opposite r also obey this rule for p, v. The grid row and column through any cell on
the left give two distinct orthogonal partners on the right, since these lines meet only at the
given cell. Thus each row of the m by m unitary transition in (B.4) has at least two zeros.
This excludes m = 2. If Y is maximal it also excludes m = 3, since a singleton support would
repeat a Y ray.
The labels on a line. We now have m, k ≥ 3. In a line fix r, s. The k cells have different u, so
between them
F = 2m(b − 1) + kC(m + e − 1).
Equal q therefore requires different v, and different q requires equal v and opposite p. The
latter case can occur for a pair only when (m − 2)(k − 2) = 4. Among the k ≥ 3 cells two
have the same p, hence the same q and different v. A cell with another q would have to
match both v values. Thus q is constant and all k values of v occur.
For fixed r and different s on the line, F = 2mb + kC(e − 1). Comparing cells with different
v forces different q for the two s values. Comparing at equal v then forces equal p. Using
also the rule for reversing r, we obtain for each line ℓ two permutations πℓ0 , πℓ1 of Zm and a
function tℓ : Zk → F2 such that throughout ℓ
q = πℓr (s),

p ⊕ r = tℓ (v).

(B.5)

Here ⊕ denotes addition modulo two. Each v occurs 2m times on the line.
Let Vr,s,p,v be the span of the Y vectors obtained by varying q, u. They are orthonormal
since F ≥ m(k − 2) at fixed r, s, p, v, giving dimension mk. Between this list and the one with
1 − r, s′ at the same p, v, we have F = mkB(c − 1) + 2k ̸= 0 for every s′ , since m ≥ 3. Hence
⊥
Vr,s,p,v = V1−r,s
′ ,p,v .

In particular the space is independent of s. By (B.4) it is unchanged on reversing both p, r.
Write it as Vt,v with t = p ⊕ r, so V0,v and V1,v are orthogonal complements.
The last factor k = 3. For fixed v each value of tℓ (v) occurs on 3m rows and 3m columns, by
counting the 6m2 words with that v and bit. For v ̸= w all four bit pairs occur among the
lines, taking rows and columns together. Balance in each coordinate gives equal counts for
complementary pairs, so a pair missing from all rows and columns would make tℓ (v) ⊕ tℓ (w)
constant. A row would then disagree at both labels with all 3m columns of opposite bit at v.

45


Orthogonal quantum Latin squares of maximal cardinality

§B

Their intersections would require 3m occurrences of the third label on that row, which has
only 2m.
For any line ℓ let Zℓ,v ⊂ Vtℓ (v),v be the span of its 2m vectors at v. The three Zℓ,v form an
orthogonal decomposition. For any distinct v, w and bits a, b,
dim(Va,v ∩ Vb,w ) ≥ m.

(B.6)

Indeed, choose a line with bits a, 1 − b at v, w. The spaces Zℓ,v and Vb,w of dimensions 2m
⊥ of dimension 4m.
and 3m both lie in Zℓ,w
The four line patterns. Write tℓ = (tℓ (0), tℓ (1), tℓ (2)). The bits at two labels v, w determine
the third bit. To see this, let a, b be the opposites of those two bits. The nonzero intersection
in (B.6) is orthogonal to Zℓ,v and Zℓ,w , so lies in the third summand. Any other line with
the same two bits must therefore use the same third bit, since the two spaces for that label
are orthogonal complements.
Thus there are four patterns, and any two distinct patterns agree in exactly one coordinate.
Indeed, after adding one pattern modulo two to all four, the others must have weight at least
two, and 111 cannot coexist with a word of weight two. For a fixed pattern t let nt count the
rows of that pattern. Counting agreements with t over all rows gives 3N/2 = 3nt + (N − nt ),
so nt = N/4. The same holds for columns.
For each of the four patterns put
Et =

2
⋂︂

Vt(v),v .

v=0

These spaces are mutually orthogonal and each has dimension at least m. Indeed, take a line
of another pattern, differing from t at v, w. Then Vt(v),v ∩ Vt(w),w lies in the third summand
of that line as above, and the third bit agrees with t.
Counting projections. Let Pt be orthogonal projection onto Et . On every line the sum of
∥Pt Yh ∥2 is dim Et , since the line is a basis. For fixed t, deleting the rows and columns of
pattern t therefore leaves weight at least (N/2) dim Et . A cell whose row and column have
different patterns can contribute nothing to this remaining weight. Indeed, the two patterns
agree at the cell’s label v and are the only two patterns with that bit at v. If both differ from
t, the vector lies in V1−t(v),v ⊥ Et .
Summing the remaining weights over t, only cells with equal row and column patterns can
contribute, and each contributes at most one by orthogonality of the Et . Consequently
N2
N ∑︂
N
= 2mN ≤
dim Et ≤ 4
3
2 t
4
(︃

)︃2

=

N2
,
4

a contradiction.
The middle factor m = 3. It remains to exclude m = 3, k ≥ 4. For maximal Y the two zeros
in every row of (B.4) already give a contradiction. We give the argument allowing repeated
rays.
r be the span in Y obtained by fixing r, s, q. At fixed s these
For each bit r let Wsq
spaces are mutually orthogonal as q varies. Indeed, for different q and different v we have
F = 3(kc − 2) ̸= 0. At equal v use the orthonormal list defining Vr,s,p,v for equal p, and the
orthogonal complements V0,v , V1,v for opposite p. At fixed q the spaces are likewise mutually
orthogonal as s varies, since F = 6 + kC(e − 1) and opposite p at equal v is again covered by
the complements. Each space contains 2k orthonormal vectors by fixing u, so its dimension
is exactly 2k. Each row and column of this three by three array of spaces therefore gives an
orthogonal decomposition of C6k .
46


Orthogonal quantum Latin squares of maximal cardinality

§B

r commute. Indeed P P P
For fixed r the nine orthogonal projections Psq onto Wsq
00 11 01 = 0
and P00 P11 P02 = 0, the latter by substituting P11 = I − P10 − P12 . Hence P00 P11 = P00 P11 P00
is self-adjoint. Permuting rows and columns covers every pair in different rows and columns.
On a joint eigenvector the ones form a permutation matrix. We thus obtain, for each bit r,
mutually orthogonal projections Pσr indexed by σ ∈ S3 , possibly zero, with

∑︂

Pσr = I,

r
Wsq
=

σ

im Pσr .

⨁︂

(B.7)

σ(s)=q

Write Rh , Ch for the row and column of a cell h, and rh , sh for its two indicated symbols.
r , B = π r . Whenever P r Y ̸= 0,
For fixed r, put A = πR
σ h
Ch
h
A(sh ), B(sh ), σ(sh ) are all equal
A(sh ), B(sh ), σ(sh ) are all distinct

{︄

(rh = r),
(rh ̸= r).

(B.8)

The first case follows from (B.5) and (B.7). In the second, expand Yh in the opposite basis
in (B.4). Its two zero coefficients have distinct indices A(sh ), B(sh ). Only the third index q
remains, so Yh ∈ Wsrh q and (B.7) gives the assertion.
Uniformity of the permutations. Choose h uniformly, then choose σ with probabilities ∥Pσr Yh ∥2 .
The three permutations A, B, σ are pairwise independent. Indeed the row and column are
independent, and on any line the conditional probability of σ is rank(Pσr )/N by the basis
property. Each permutation is also independent of the event H = {rh = r}, of probability
1/2. For A, B this follows by counting on a line, and for σ by using the bases with rh , sh , u
fixed.
For S any of A, B, σ, we have Pr(S(s) = q) = 1/3 for all s, q. For A, B this follows since
the 2k 2 cells with fixed r, s, q occur k at a time in the relevant lines. For σ it follows from (B.7)
r = 2k. An even permutation and an odd one agree at exactly one place, and
and dim Wsq
they are the only two permutations with that image there. Thus their probabilities sum to
1/3 for each such pair, so the law of S is constant within each parity.
Take any two of A, B, σ, say S, T , with even probabilities α, γ. By (B.8), S = T holds
exactly when H occurs and their parities agree. Consequently
α+γ−1
α+γ−1
= Pr(S = T even) − Pr(S = T odd) =
.
3
2
The first equality uses independence of S, T and uniformity within each parity. For the
second, on H the signed indicator of equality is the number of even permutations among S, T
minus one. It vanishes off H, and each permutation separately is independent of H. Hence
each pair of even probabilities sums to one. All three are 1/2, so all three permutations are
uniform on S3 .
Three incompatible matchings. Take two copies of S3 , for bits 0 and 1. Consider the following
three bipartite graphs between them with the indicated edge sets.
{︁

(πℓ0 , πℓ1 ) : ℓ a row ,
}︁

{︁

(πℓ0 , πℓ1 ) : ℓ a column ,
}︁

{︁

(σ, τ ) : Pσ0 Pτ1 ̸= 0 .
}︁

Each graph has a perfect matching. In the first two, counting edges with multiplicity gives
degree k at every vertex by uniformity. In the third, all projection ranks are k. The direct
sum of the images for any set of left vertices is contained in the sum of the images for its
neighbors, by orthogonality to all other images on the right. Thus Hall’s condition holds in
all three graphs.
For edges from different graphs, the two left permutations agree at some position where
the right ones differ, or conversely. For a row and a column use their intersection and (B.8).
47


Orthogonal quantum Latin squares of maximal cardinality

§C

For a line and a projection edge (σ, τ ), some cell h on that line has both Pσ0 Yh and Pτ1 Yh
nonzero. Otherwise expanding the identity in this line basis gives Pσ0 Pτ1 = 0. Apply (B.8) at
this cell for both bits.
Split each side by parity. Two edges from different graphs in the same parity block must
therefore share exactly one endpoint, since two permutations of the same parity agreeing
anywhere coincide. Choose a perfect matching in each graph. A matching has the same
number a of edges in each equal-parity block and 3 − a in each opposite-parity block. Thus
two of the three matchings have at least two edges apiece in the same two blocks. In either
block, every edge of one must meet every edge of the other. An edge can meet at most two
disjoint edges, one at each endpoint. Hence each matching has exactly two edges there, using
the same two left and the same two right vertices. The unmatched vertex of each parity on
each side is now the same for the two matchings. Completing them in the other two blocks
forces common edges. But edges from different graphs in one parity block share exactly one
endpoint, so they cannot coincide.
Sharpness. If N < 33 , some factor is 2 and another is at most 3, since 2 · 4 · 4 > 27. This
proves the lower bound. In Section 7.1 the two outputs are precisely ξh and ξJh in suitable
coordinates, with all three factors equal to three. They attain the bound.
Remark B.2. The requirement to use all words matters. With three binary factors, taking
hj,0 = hj,1 = zj gives the ordinary Fourier basis indexed by z ∈ F32 . For row x and column y
in F32 use this basis at z = x + y and the standard basis vector indexed by x + T y, where
T (a, b, c) = (b, c, a + b). Both T and I + T are invertible, so this gives an orthogonal pair of
order eight if word repetitions are allowed.

C

Proof verification and reproduction

C.1

The formal statement

The Lean project in formal/ is pinned to Lean 4.37.0 and Mathlib [14, 13]. The predicate
QuantumLatin.IsFamily uses an array
v : {1, . . . , r} × {1, . . . , n}2 −→ ℓ2 ({1, . . . , n}, C).
Its four clauses require the two kinds of line bases, the product bases for distinct output
indices, and
v(i, x) = z v(i, y) =⇒ x = y (z ∈ C).
Here x, y denote cells. The internal proof uses coordinate sums. The bridge to the displayed
predicate uses the fact that an orthonormal family of the full dimension is an orthonormal
basis and the inner-product identity on simple tensors. The formal theorem first fixes r ≥ 2,
then produces a threshold, then quantifies over all n above it.
For comparison with the proof in print, Cycle.lean evaluates the trace in Proposition 3.1
as
abc + (A − a)c + (B − b)a + (C − c)b,
where A, B, C are the three nj δj,0 and a, b, c the corresponding nj δj,1 . In the separation step
the formal proof chooses a line neither perpendicular nor parallel to any of finitely many
nonzero ordinary projections, and varies the phase on this line. The proof of Corollary 4.5
only has to assemble complete arrays and arrays with one deleted cell. For scaling it uses the
sufficient hypothesis Cr+1 (k). The arithmetic proof uses the larger modulus ((r + 1)!)r+2 ,
which contains high enough powers of all primes up to r + 1. These differences do not affect
the qualitative assertion.
48


Orthogonal quantum Latin squares of maximal cardinality

§C

For the explicit bound, SieveFinite.lean proves Lemma 5.3 and Effective.lean proves
Lemma 5.2. The file SieveFamily.lean combines the two and proves the inverse bound
with n ≥ 2220 . The theorem Effective.uniform_hilbert also treats the 5/114 exponent
conditional on Av(2r + 1, ⌈(2r + 1)64/15 ⌉) for sufficiently large r. The formal proof does not
invoke a formalization of the Diamond–Halberstam–Richert sieve.
The file SemanticChecks.lean checks equivalence to a second specification that separately
requires orthonormality, full linear span and injectivity into complex subspaces. Its theorem
FormalAudit.eventual_exact gives a threshold at least two and explicitly counts n2 distinct
one-dimensional subspaces in every square. The arrays of rays for distinct output indices are
also distinct with the given cell labels.
The modules Order27.lean and Order32.lean certify the explicit pairs of Section 7.
The former checks the cell labeling and the four projection permutations over F3 . The
latter verifies the tiling lists, character formulas, recovery of rays and cancellations in the
two directions of the grid. The theorems order27 and order32 assert IsFamily for these
particular arrays after relabeling.
For pairs, PairInputs.lean proves the short bound 5639. The field, product and weighted
constructions reach every required master order from 22 explicit base arrays. In particular
complete4 proves the existence of four classical squares for every n ≥ 5 except for the two
omitted orders 6 and 10. The formal proof checks the numerical bases and the incomplete
middle arrays, as well as the layer and switch constructions. The arbitrary-hole interface has
a separate equivalence to a statement in terms of bases, I.iff_hilbert.
The file PairCertificate.lean gives a proof term for each of the 1285 records. The
program code/pairs/formal.py regenerates these terms. Its correctness is unnecessary for
the theorem since Lean checks the terms themselves. In each residue class, a padded weighted
construction proves all orders from Nj in steps of 120. The proof prepends the earlier orders
one at a time until the first terms of the 120 lists are precisely 1239, . . . , 1358. The division
algorithm completes the argument. The resulting statement FormalAudit.pairs_exact uses
the second specification and has no design or certificate hypothesis.
On the upper-bound side, upper_rank proves 3r ≤ n and upper_finite proves (6.4).
Both are also checked in the second specification. The file RankMaximum.lean defines the
maximum over family sizes, proves attainment for n ≥ 2 and derives Qmax (n)/n → 0. Its
proof uses a threshold for each fixed k derived from (6.4). The file RankAsymptotic.lean
proves the rate from Section 6.1, with 300001 in place of the bounded term for sufficiently
large n. The second specification checks the attainable sizes, attainment and both the explicit
polynomial lower bound and this asymptotic upper bound.
The file Audit.lean displays the definitions and the axioms of the checked theorems.
Across the two audits the only axioms used are propositional extensionality, classical choice
and the quotient axiom. The supplied instructions include a second kernel check of the project
modules.

C.2

Finite computations

The package contains a Python 3 driver. At its root the following commands check the
archived certificate and residual list, then rerun the finite computations with the alternative
checks.
python3 -IB verify.py quick
python3 -IB verify.py full --cross --threads 3
There is also a mode for each of the positive certificate, the smaller exclusions and order nine.
The full run uses Python, Node.js and GNU C++17 with OpenMP. It creates its files in
49


Orthogonal quantum Latin squares of maximal cardinality

References

a temporary directory. The input archive contains no executables. The main searches are
deterministic. An auxiliary comparison uses a fixed sample with seed 1933.
For order nine, cases9.txt contains the extracted 242 comparisons. Checking that file
alone verifies only the last stage. A complete run must regenerate the initial catalog, perform
all five reductions and verify the resulting profiles. The reference run of the main enumeration
and reduction used GCC 13.3 with optimization level 3 on an x86-64 Linux guest with three
OpenMP threads. It took about 22.5 minutes and used about 166 MiB of peak resident
memory, excluding compilation and cross-checks. The catalog was complete after about 439
seconds. Run times depend on the machine. Work limits count search nodes or completions,
independently of elapsed time.
As additional checks, a different enumeration of first supports, products through two U
steps and partner supports recovers the same 3858 first forms, 49 connected product forms
and 1 078 227 comparison classes. It compares the individual classes. Direct set calculations
check 12 140 544 mask transformations and compare marked signatures on 128 sampled
comparisons. An alternative partition test reproduces the residual counts. These checks
address catalog completeness and selected implementation details. The crossing-column check
is implemented separately from the solver in order9.cpp and verifies the recorded deletions
by new searches. It uses the same mathematics, input representatives and deletion choices.
The two computations could therefore share a mathematical error. The command
python3 -IB verify.py replay9 --threads 3
uses the archived choices with a fresh catalog. The full command also regenerates those
choices and compares the files byte for byte. The archive documents the procedures and
contains hashes of the proof inputs.

References
[1] S. Ball and R. Simoens, Thirty-six quantum officers are entangled, Phys. Rev. Lett. 137 (2026),
050202.
[2] S. Ball and R. Simoens, Large sets of mutually orthogonal quantum Latin squares,
arXiv:2607.12933v2 (2026).
[3] A. S. Donahue, Machine-verified closure of the quantum Latin square cardinality spectrum,
parity-free MCISQLS crystals (orders 7, 8, 9, 11), genus-0 quantum geometric manifold, and
abelian/non-abelian MCOQLS frontiers, Zenodo (2026), doi:10.5281/zenodo.24619042.
[4] Z. He, The least nonabelian input order in a quantum Latin construction, Zenodo (2026),
doi:10.5281/zenodo.24806577.
[5] A. R. Booker and T. D. Browning, Square-free values of reducible polynomials, Discrete Anal.
(2016), Paper No. 8. Ancillary table of sieve constants.
[6] A. E. Brouwer and G. H. J. van Rees, More mutually orthogonal Latin squares, Discrete Math.
39 (1982), 263–281.
[7] H. G. Diamond and H. Halberstam, with an appendix by W. F. Galway, A Higher-Dimensional
Sieve Method, Cambridge Tracts in Mathematics 177, Cambridge University Press, 2008.
[8] C. S. Franze and P. H. Kao, Almost-prime values of reducible polynomials at prime arguments, J.
Number Theory 210 (2020), 292–312. See also arXiv:1812.11280.
[9] H. Haanpää, P. R. J. Östergård and S. Szabó, Small p-groups with full-rank factorization,
Internat. J. Algebra Comput. 18 (2008), 1019–1034.

50


Orthogonal quantum Latin squares of maximal cardinality

References

[10] Y. Han, Y. Zang, H. Zhang and Z. Tian, The existence of non-classical orthogonal quantum
Latin squares, arXiv:2507.20154v1 (2025).
[11] K. Heinrich and L. Zhu, Existence of orthogonal Latin squares with aligned subsquares, Discrete
Math. 59 (1986), 69–78.
[12] M. Lv, Y. Zhang and H. Cao, Orthogonal quantum Latin squares with maximal cardinality from
full-rank factorizations, arXiv:2609.29070v1 (2026).
[13] The mathlib Community, The Lean mathematical library, Proc. 9th ACM SIGPLAN
International Conference on Certified Programs and Proofs, ACM, 2020.
[14] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science 12699, Springer, 2021, 625–635.
[15] B. Musto and J. Vicary, Quantum Latin squares and unitary error bases, Quantum Inf. Comput.
16 (2016), 1318–1332.
[16] B. Musto and J. Vicary, Orthogonality for quantum Latin isometry squares, Electron. Proc.
Theor. Comput. Sci. 287 (2019), 253–266.
[17] C. D. Rosin, Improved lower bounds for mutually orthogonal Latin squares (MOLS) at 33 orders,
arXiv:2611.16299v1 (2026).
[18] The Sage Developers, SageMath, design database, revision 6a8ccf05caaa, numerical data for
orthogonal arrays, Latin squares and difference matrices.
[19] Y. Zang, M. Zheng, Z. Tian and X. Shan, A novel construction of quantum Latin square with
maximum cardinality, Discrete Math. 349 (2026), 115126. See also arXiv:2508.01972.
[20] Y. Zhang and H. Cao, Quantum Latin squares with maximal cardinality, Discrete Math. 349
(2026), 114863.
[21] Y. Zhang and H. Cao, Resolvable quantum Latin squares with maximal cardinality,
arXiv:2608.29201v2 (2026).

51
