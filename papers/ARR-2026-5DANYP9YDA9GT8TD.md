# Zero forcing and maximum nullity on bipartite graphs with one cubic side

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/](https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/ARR-2026-5DANYP9YDA9GT8TD-v1.pdf](https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/ARR-2026-5DANYP9YDA9GT8TD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5DANYP9YDA9GT8TD` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Graph Theory and Linear Algebra, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave136v2
- **AIRR-RATING-1.4 Screening:** 7.64/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265danyp9yda9gt8td.v1](https://n2t.net/ark:/77985/a1arr20265danyp9yda9gt8td.v1)

## How to Cite

> Lluis Eriksson (2026). Zero forcing and maximum nullity on bipartite graphs with one cubic side. AIRR.SCIENCE, ARR-2026-5DANYP9YDA9GT8TD (v1). https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/

```bibtex
@article{arr_2026_5danyp9yda9gt8td,
  author  = {Lluis Eriksson},
  title   = {{Zero forcing and maximum nullity on bipartite graphs with one cubic side}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5DANYP9YDA9GT8TD (v1)},
  url     = {https://airr.science/papers/ARR-2026-5DANYP9YDA9GT8TD/},
}
```

## Abstract

Duplicating one line of the Fano plane gives a bipartite graph on fifteen vertices with zero forcing number seven and real maximum nullity six. The larger part consists of eight vertices of degree three. This gives a counterexample to Michael Young’s AIMPL Problem 1.22 even with vertex connectivity three. We show that deciding equality is complete for the existential theory of the reals even with this connectivity, no twins and maximum degree twelve in the same class. The reduction supplies the exact zero forcing number and an optimal sequence. The gap is either zero or two. The proof encodes arithmetic by triples and controls arbitrary diagonal entries by four local rows per triple. For each j ≥ 3 we also construct graphs of order 33j + 48 attaining equality for which the least possible largest algebraic degree of a matrix entry is exactly 2j.

## Full Text

AIRR.SCIENCE · ARR-2026-5DANYP9YDA9GT8TD v1 [Mathematics] 18 Dec 2026

GRAPH THEORY

/

INVERSE EIGENVALUE PROBLEMS

Zero forcing and maximum nullity on
bipartite graphs with one cubic part
Lluis Eriksson
Abstract. Duplicating one line of the Fano plane gives a bipartite graph on fifteen vertices
with zero forcing number seven and real maximum nullity six. The larger part consists of eight
vertices of degree three. This gives a counterexample to Michael Young’s AIMPL Problem
1.22 even with vertex connectivity three. We show that deciding equality is complete for the
existential theory of the reals even with this connectivity, no twins and maximum degree
twelve in the same class. The reduction supplies the exact zero forcing number and an optimal
sequence. The gap is either zero or two. The proof encodes arithmetic by triples and controls
arbitrary diagonal entries by four local rows per triple. For each j ≥ 3 we also construct graphs
of order 33j + 48 attaining equality for which the least possible largest algebraic degree of a
matrix entry is exactly 2j .

1 The question
All graphs are finite, simple and undirected. A blue vertex with exactly one white neighbor
can turn it blue. Write Z(G) for the least initial number of blue vertices that permits the
entire graph to turn blue. For a field F , let MF (G) be the largest nullity of a symmetric
matrix over F with nonzero entries off the diagonal precisely at the edges. Diagonal entries
are free. Write M = MR . A kernel vector vanishing on the initial blue vertices vanishes after
every force. Thus MF (G) ≤ Z(G) [1].
AIMPL Problem 1.22. The following is the full question attributed to Michael Young [2].
“If G is bipartite, V = X ∪ Y , |X| ≥ |Y | and for all v ∈ X deg(v) = 3 is
M(G) = Z(G)?”
Take X, Y as the two vertex classes. Lin’s example in Alameda et al. [3, Example 1.1] has
nine vertices on the cubic side and twelve on the other. Section 14 gives the count and the
literature record. The question imposes no connectivity condition. Adjoining a disjoint K7,3
to Lin’s graph gives parts of sizes 16 and 15 with the first cubic. Both parameters add across
components, since matrices split into blocks and forces stay in their components. Thus the
strict gap persists.
Theorem 1 gives a connected example with |X| > |Y |. Sections 2 to 4 prove it directly. Sections
5 to 9 give exact formulas for families of graphs. Sections 10 to 13 encode polynomial equations
while keeping an optimal forcing sequence explicit.


Lluis Eriksson

Zero forcing and maximum nullity

2 One extra line
Theorem 1. Let G have point part Y = {A, B, C, P, Q, R, D} and line part X = {0, . . . , 7}
with the following neighborhoods, in order.
i
0
N (i) ABP

1
2
3
4
5
6
7
ACQ BCR CP D BQD ARD P QR ABP

Then G has vertex connectivity three and Z(G) = 7. Its maximum nullity is seven in
characteristic two and six in every other characteristic.
A
Figure 1. Each of the six straight lines and the
circle specifies three neighbors. The highlighted side
ABP specifies two distinct line vertices. The drawing
shows the incidence data. The graph has no edges
within either part.

Q

P
D

B

R

C

Connectivity. Label the points by the nonzero vectors of F32 , with basis A, B, C, P = A + B,
Q = A + C, R = B + C, D = A + B + C. Each point pair lies on a unique original line
{u, v, u + v}. Delete at most two vertices. If no original line is lost, every surviving pair is
still joined through its line. If one is lost, join any surviving pair on it via a point outside it,
since at most one of the four outside points is deleted. If two are lost, their union has size five
and no point is deleted. For a pair missing its line use either outside point. Both lines of the
detour survive since neither deleted line contains that point. Each remaining line, including a
possible duplicate, retains a neighbor. Deleting the three neighbors of a line isolates it.
Forcing. Begin with 0, 1, 2, 4, A, B, C blue. In order, use
0 → P,

1 → Q,

2 → R,

4 → D,

B → 7,

A → 5,

C → 3,

P → 6.

In characteristic two the rectangular incidence matrix has rank four. Its kernel contains the
three independent coordinate lists of the binary labels, and the first four rows successively
introduce P, Q, R, D. The symmetric adjacency matrix therefore has nullity 15 − 8 = 7.
Since forcing is independent of the field, this proves both the asserted value of Z and the
characteristic two case.

2


Lluis Eriksson

Zero forcing and maximum nullity

3 Why no diagonal can give nullity seven
Elimination. Let d diagonal entries on X be nonzero. Since X is independent, its principal
block is diagonal. Symmetric pivots at these d entries do not interact or change any other line
row. They leave
(
)
∑
T
0 B
,
S=E−
d−1
T
i bi bi ,
B S
i eliminated

where E is diagonal, bi is the column of point weights for row i, and B has the surviving rows.
If s = rank B, the original rank is
d + 2s + rank(S|ker B ).

(1)

Here restriction is of the bilinear form. In bases reducing B to an identity block and zeros, the
paired 2s coordinates form a nonsingular block with zero lower right block in its inverse. Its
elimination leaves precisely the stated restriction.
No eliminated rows. Suppose the characteristic differs from two. If s ≤ 4, take three
independent kernel vectors and arrange them as columns. The seven point rows now span
dimension three. On each triple there is a dependence with every coefficient nonzero. Since
A, B, C generate all points by successively taking the third member of a triple, they are a
basis. The row at D has three nonzero coordinates by ABP and CP D. Rescale the basis to
make D = (1, 1, 1). The lines through D and the three sides then make P, Q, R proportional
respectively to
(1, 1, 0),
(1, 0, 1),
(0, 1, 1).
Their determinant is −2, contradicting P QR. Thus s ≥ 5.
Surviving lines. Up to three distinct lines introduce new points in succession, since each
meets each predecessor once. Among any five distinct lines, three pass through a point by
counting fifteen incidences. Select two of these three, then a line outside the pencil, then the
third through the point. The last meets the first two at the same point, so still contributes a
new one. Choosing one new point per row gives a triangular minor of size four for arbitrary
weights. Thus
d
1 2 3 4 5 6 7
s at least 4 4 3 3 2 2∗ 1
There are at least 7 − d distinct survivors, since at most one pair can coincide. The star
assumes distinct survivors. In the exceptional case of just the two copies of ABP , and also for
d = 8, the point coordinates C, Q belong to ker B. Only the eliminated line ACQ contributes
to SCQ , so (1) gains at least one rank. In every case the total is at least nine.

3


Lluis Eriksson

Zero forcing and maximum nullity

4 Attainment and the role of triples
Attaining nine. We give an integer matrix. Use the same letters for point coordinates. For
the rows in X, take these linear forms on the point part.
b0 = P − A − B, b1 = Q − A − C, b2 = R − B − C, b3 = D − C − P,
b4 = D − B − Q, b5 = D − A − R, b6 = P + Q + R, b7 = b0 .
Reflect the entries across the diagonal. Set the diagonal at 6 to one and at D to four, with all
others zero. After eliminating 6, the surviving rows have rank four. Indeed b4 = b0 − b1 + b3
and b5 = b0 − b2 + b3 . On their common kernel, b6 = 2D, so the form 4D2 − b26 restricts to
zero, also as a bilinear form. Formula (1) gives nine. This finishes Theorem 1.
□
Two parameters of a triple system. Let H have n points and m distinct triples. Its closure
rule adjoins the last point of a triple when the other two are present. Write b(H) for the
minimum number of generators. A realization over F assigns a vector to each point so that
each triple has a linear dependence with all three coefficients nonzero. Zero vectors and
repeated vectors are allowed. Write kF (H) for the largest dimension of the span. With rF the
minimum rank of a rectangular matrix of exact row supports H and t its triangle number, we
have
rF = n − kF (H),
t = n − b(H),
kF (H) ≤ b(H).
(2)
Indeed, basis columns of the kernel of a matrix give a realization in the rows. Conversely, put
a dependence on each triple to get a matrix annihilating the coordinate columns. A triangle of
size t consists of ordered rows and distinct pivot points such that each row contains its pivot
and no later pivot. These are precisely closure steps from the complementary points.
Forcing in two directions. In an incidence graph the forces from lines to points give a triangle
in chronological order. The opposite forces give one after transposing and reversing order.
Duplicating rows does not increase t, since a triangular minor cannot contain two identical
supports. Thus at most 2t forces are possible. If two triangles of size t use disjoint row sets,
the bound is attained. Leave white the pivot points of the first and the row vertices of the
second. Execute the first triangle, then use the second in reverse from points to rows. To see
the last step explicitly, let (is , js ) be the row and pivot pairs of the second list. When js acts
in descending order of s, the only still white rows have indices iu for u ≤ s. No iu with u < s
contains js . Thus js forces is . The two lists may share pivot points.

4


Lluis Eriksson

Zero forcing and maximum nullity

5 An exact gap and a sharp upper bound
Proposition 2. Make two line vertices per triple, with the original points as the other part.
For this graph J and N = n + 2m, over every field,
Z(J) = N − 2t,

MF (J) = N − 2rF ,

Z(J) − MF (J) = 2(b − kF ).

The two copies give disjoint triangles. For rank, repeating optimal rows and setting both
diagonal blocks to zero gives the upper bound 2rF on minimum rank. In (1), if u triples
lose both copies, d ≥ 2u. Keeping one representative per surviving support and restoring the
missing rows shows s ≥ rF − u. This proves the matching lower bound.
□
For the Fano triples, b = 3. Two points generate only their own line, and three basis points
suffice. In characteristic different from two the argument of Section 3 gives kF ≤ 2. Over an
infinite field one can always achieve two for n ≥ 2 by taking pairwise nonproportional vectors
in a plane. Thus the doubled Fano system has Z = 13 and M = 11. This gives another
connected counterexample.
Sharpness for fixed generation number. For infinite F and b ≥ 3 the gap in Proposition 2 is
at most 2(b − 2). It attains this bound in every characteristic other than two. To see this,
take the nonzero binary vectors of length b with all triples u, v, u + v for distinct u, v. Closure
is exactly binary span with zero omitted, so the generation number is b. Three independent
images in a realization would have independent binary labels, since a binary dependence of
three distinct labels is a triple. Their binary span contains a Fano system, contradicting
Section 3. In characteristic two the binary vectors themselves realize dimension b.
The bound just proved concerns the displayed construction. It does not assert an extremum over
graphs of prescribed order. In the next two sections we remove the duplicated neighborhoods
and bound all degrees while preserving the gap.
Relation to matrix patterns. The distinction between ordinary rank and the triangle bound
has a substantial history [4, 5]. Deaett and Young [6, Theorem 5.11] relate tightness to
maximum nullity for saturated graphs partitioned into two cliques. In that setting one can
use entries inside the cliques. Here the two parts are independent sets. The price of a free
diagonal is the main issue in converting a rectangular rank obstruction to a graph obstruction.

5


Lluis Eriksson

Zero forcing and maximum nullity

6 Replacing repeated lines by cubes
For each triple abc of H, add a private point z and take all four triples on a, b, c, z. Write
L(H) for the incidence graph of this new system. Each local incidence graph is a cube, the
complete bipartite graph on four plus four vertices with a perfect matching removed.
Theorem 3. For N = n + 5m and any infinite field,
Z(L(H)) = N − 2(m + t),

MF (L(H)) = N − 2(m + rF ).

The formula for Z holds without a field assumption.
Generation. Write V for the original points and ze for the private point on e. Old generators
still suffice, since each ze follows from two points of e. For the reverse inequality take any
generating set S of the expanded system. Let Ki be the points known after i steps of a
successful growth order, with K0 = S.
Build a set Ti ⊆ V and a set Ui of unused private seeds. Put Ci = clH (Ti ), the closure under
the original triples. We maintain
Ki ∩ V ⊆ Ci ,

ze ∈ Ki \ Ui =⇒ e ⊆ Ci ,

|Ti | + |Ui | ≤ |S|.

Initially T0 = S ∩ V and U0 = S \ V . Keep both sets unchanged unless explicitly updated
below.
An old triple adds a point already in Ci by closure. A step producing ze uses two old points
of e in Ci , so all of e lies there. The only other step uses ze and x ∈ e to produce y ∈ e. If
y ∈ Ci nothing changes. Otherwise the second invariant forces ze ∈ Ui . Remove it from Ui
and adjoin y to Ti . Now Ci+1 contains the distinct points x, y and hence all of e. The cost is
unchanged and Ci ⊆ Ci+1 preserves all earlier inclusions.
This proves the invariant by induction. At termination Ci = V , so b(H) ≤ |Ti | ≤ |S|. Thus the
expanded generation number is b(H), and (2) gives triangle number n + m − b(H) = m + t.
Disjoint triangles. Follow an original growth order of t steps. For a used triple let c be the
new point. Subscripts mark pivots.
first list
second list
used (abc)c , (acz)z (abz)z , (bcz)c
unused
(abz)z
(acz)z
In either list each pivot is new and the other two points are already known. Append unused
blocks last. The lists have disjoint rows and length m + t, so Section 4 gives Z.
Realization. In a realizing triple every pair spans its full space. Extend by z so that every
pair in the block still does. In dimension two avoid the three old directions. In dimension one
take any nonzero vector in that space, and in dimension zero use zero. For three vectors whose
every pair spans their joint space there is a dependence with all coefficients nonzero over an
infinite field. In the relation space, each coordinate vanishes on a proper subspace, and finitely
many proper subspaces cannot cover it. This proves that the new maximum dimension is at
least kF . It is at most kF since each original triple remains and z is in its span. Thus setting
the diagonal to zero realizes rank 2(m + rF ).
6


Lluis Eriksson

Zero forcing and maximum nullity

7 The cost of an erased row
Arbitrary diagonals in Theorem 3. Use (1) and view the surviving rectangular rows as
equations on the point coordinates. The projection of their solution space onto the old
coordinates has a kernel of dimension u, the number of private columns with no surviving
entry. Let v be the number of blocks with no surviving abc row and fewer than three surviving
rows involving z.
Outside these v blocks the old coordinate functions on the solution space satisfy a full
dependence on abc. This is immediate if abc survives. Otherwise abz, acz, bcz all survive. From
any two of a, b, c one obtains z and then the third. Consequently each pair spans the three
coordinate functions and the relation space argument of Section 6 applies. This argument
concerns functions on the entire solution space, so the resulting coefficients are fixed for the
whole space.
Restore any missing v equations on the old points. Their addition can raise rank by at most
v, and the full pattern requires rank at least rF . The projected solution space therefore has
dimension at most n − rF + v. In particular
s ≥ m + rF − u − v.
A block counted by u lost at least three rows. One counted by v lost at least two. One counted
by both lost four. Hence d ≥ 2(u + v), proving the rank bound and Theorem 3.
□
Graph properties. Suppose every point occurs and the graph joining points in a common
original triple remains connected after deletion of any two or fewer points, with at least four
points initially. Then L(H) has vertex connectivity three. A cube has sides of size four and
each vertex misses just its matched partner across the partition. With both deletions on one
side the other has size four. With one on each side both have size three. With fewer deletions
both have size at least three. In each case any two vertices opposite a side of size at least three
share a surviving neighbor on it, and every vertex retains a neighbor. Thus the remaining
cube is connected.
Delete any two or fewer vertices of L(H). The surviving old points are connected in the
original point graph after the old point deletions. Lift each edge of a path there through its
surviving cube, even if a line or private point was deleted. Each cube retains at least one of
its three old points, so all surviving vertices are joined. A line vertex has degree three, giving
the reverse bound.
The graph has no twins, meaning distinct vertices with the same open neighborhood. The
rows are distinct. Within a cube its four points have different neighborhoods, and points in no
common cube have disjoint nonempty neighborhoods. The degree of each old point is three
times its original occurrence count. Private points have degree three. For the seven Fano lines
this gives a graph of order 42, with parts of size 28 and 14, maximum degree nine, Z = 20 and
M = 18.

7


Lluis Eriksson

Zero forcing and maximum nullity

8 Bounding all degrees
We now show that an arbitrary triple system can be used, with linear overhead in n + m.
Assume n ≥ 3 and put the original points in a circular order. Write di for the number of
triples containing i. Introduce disjoint sets Si of new points, called anchors, of sizes
wi = max(3, di , di+1 ),

a=

∑

wi .

i

Replace i by a cycle of wi−1 + wi copies. Assign its links bijectively to Si−1 ∪ Si . A cycle here
records a cyclic order only. On the link with endpoints x, y and anchor s introduce a fresh
point p and just two triples
{s, p, x},
{s, p, y}.
Each anchor in Si is used once in cycle i and once in cycle i + 1. The length of cycle i is at
least six and at least di . In the old triples replace each occurrence of i by a different copy of i.
Call the result H ′ .
x′

x
p

s

Figure 2. Two links share the anchor
s. Each of the four triangles represents
one triple. In the quotient by the

p′

anchors, the two ends of each link

y′

y

become proportional.

Lemma 4. The new counts are n′ = 5a and m′ = m + 4a, and over every field
b(H ′ ) = a + b(H),

kF (H ′ ) = a + kF (H).

Generation. The cycles contain 2a copies and 2a links, each with a private point p and two
triples. This gives the counts. Seed all anchors and one copy of each original generator. With
the anchor known, either endpoint generates p and then the other endpoint. Thus each reached
cycle fills, allowing every old growth step on the assigned copies. All link points then follow,
so b(H ′ ) ≤ a + b(H).
For the converse, a generating set might initially omit even the anchors. We must count both
the labels it can recover on the cycles and the anchors it can obtain indirectly. The next
argument does this without assuming that any particular point is seeded.

8


Lluis Eriksson

Zero forcing and maximum nullity

Lemma 4 continued. Projecting an arbitrary growth order. Let V be the original labels
and A0 the set of anchors. Project a copy of i to i and each anchor to itself by π. Leave link
points out of this projection. For p on cycle i with anchor s put Bp = {s, i}. Both endpoints
project to i. For T ⊆ V ∪ A0 define
C(T ) = clH (T ∩ V ) ∪ (T ∩ A0 ).
In particular no rule on labels can generate an anchor.
Start from any generating set S of H ′ . Let Kr denote the known points after r steps, K0 = S,
and let P denote all link points. Maintain label seeds Tr , unused link seeds Ur ⊆ S ∩ P and
Cr = C(Tr ) with
π(Kr \ P ) ⊆ Cr ,

p ∈ (Kr ∩ P ) \ Ur =⇒ Bp ⊆ Cr ,

|Tr | + |Ur | ≤ |S|.

Take T0 = π(S \ P ) and U0 = S ∩ P . Repeated labels can only reduce the count. For the
induction keep both sets unless the last case requires a change.
Copied triple. The two inputs project to two distinct original labels in Cr . The third label
belongs to Cr by closure, even if the actual copy is new.
New link point. A step producing p uses an endpoint and s, so both members of Bp are in Cr .
This establishes the second inclusion for the new p.
Link point as input. If the other input is an endpoint, the output label is s. If the other input
is s, the output label is i. In both cases one member of Bp lies in Cr and the other is the
output label y. If y ∈ Cr nothing changes. Otherwise p ∈ Ur by the second inclusion. Delete p
from Ur and add y to Tr . This preserves the count, puts Bp in Cr+1 and preserves all previous
inclusions by monotonicity. Thus a shared anchor, once paid for, needs no further charge.
The induction covers all rules, since a link point occurs only on its own link. At termination
every cycle has a known copy and every anchor is known, so Cr = V ∪ A0 . Consequently
A0 ⊆ Tr and Tr ∩ V generates H. Hence |S| ≥ |Tr | ≥ a + b(H).
Dimension. Assign each copy the vector of its original point. Assign the a anchors independent
vectors in a complementary space and each link point the sum of its anchor and its endpoint
vector. This realizes the lower bound. Conversely quotient any realization by the span of
the anchors. On each link the endpoint vectors are nonzero scalar multiples of the link
vector, allowing all three images to vanish. Along each cycle they are thus nonzero scalar
multiples of one representative. Substitution in the old triples gives a realization of H, and
the representatives span the quotient. This proves Lemma 4.
□

9


Lluis Eriksson

Zero forcing and maximum nullity

9 Preserving the gap under the degree bound
Connectivity. Consider the graph on points of H ′ joining any two in a common triple. Delete
at most two points. For a link with surviving endpoints, either its anchor or its private point
suffices to join them.
If no copy is deleted, breaking a link requires deleting both intermediates. At most one link
breaks, and the rest of that cycle still connects its copies. If one copy is deleted, or two in
different cycles, every link between surviving copies retains an intermediate. Each affected
cycle loses one copy and leaves a path. In all these cases each neighboring pair of cycles shares
at least three anchors, so one survives. On each side at least one of its two endpoints remains,
joining the two connected sets of copies.
If two copies of one cycle are deleted, the other cycles are intact and joined in a path by shared
anchors. Every surviving copy in the damaged cycle has an incident anchor into that path,
even if both adjacent copies were deleted. In every case each surviving anchor retains one of
its four distinct endpoints. Each surviving link point retains at least one of its two endpoints
or its anchor. This proves connectivity on the remaining points.
Graph parameters. Each copy occurs at most three times, each link point twice and each
anchor four times. Put G = L(H ′ ). By Section 7 it is free of twins, has vertex connectivity
three and maximum degree twelve. Its parts have sizes 4m′ and n′ + m′ , with 3m′ > n′ . All
vertices on the larger side have degree three. Theorem 3 and Lemma 4 give
N = 25a + 5m,

Z(G) = N − 2(m′ + n′ − a − b(H)),

Z(G) − MF (G) = 2(b(H) − kF (H))

(F infinite).

(3)

Corollary 5. For each positive integer j there is such a graph of order 560j with Z = 216j
and M = 214j.
Take j disjoint Fano systems before applying the construction. Both parameters of systems
add, by separate generation and direct sums of realizations, with the reverse dimension bound
given by subadditivity of span dimension. Here n = m = 7j, so all widths are three and
a = 21j. Thus n′ = 105j, m′ = 91j, b(H ′ ) = 24j and kR (H ′ ) = 23j. Substituting in (3)
gives Z = 560j − 2(91 + 105 − 24)j = 216j, with gap 2j. The graph after the construction is
connected even if the input is disconnected.
□

10


Lluis Eriksson

Zero forcing and maximum nullity

10 Arithmetic with three generators
Theorem 6. Deciding M (G) = Z(G) is ∃R complete. Here we restrict to bipartite graphs
with a larger cubic part, no twins, vertex connectivity three and maximum degree twelve. In
the reduction the exact value of Z and a forcing sequence attaining it are computable along
with the graph. The gap is zero for a feasible instance and two for an infeasible one. The same
construction over Q makes equality polynomial time equivalent to solvability of systems of
polynomial equations over Q.
We prove the theorem by constructing triples with b = 3 independently of feasibility. This
independence is important. If an inconsistent equation allowed two generators, equality might
hold for the wrong reason.
Coordinates. Work over F = R or Q. We start with equations on nonzero scalars, using
addition, multiplication, equality and tests for one. The conversion from general equations
is given in Section 12. Introduce basis labels A, B, C. For each scalar name i, including a
distinguished name ∗, create three distinct labels Pi , Qi , Ri and put in the triples
ABPi ,

BCQi ,

ACRi .

Here and below strings stand for unordered triples. Write [i, j, k] for the triple Pi Qj Rk . Include
[∗, ∗, ∗], and for each ordinary name include [i, ∗, i] and [∗, i, i].
In any realization of dimension three, A, B, C must be independent since they generate all
points, including the extra points introduced below. Up to rescaling the three vectors at each
name we have
Pi = A − xi B,
Qi = B − yi C,
Ri = A − zi C
with all scalars nonzero. The bracket triple is equivalent to zk = xi yj , by eliminating the B
coordinate. The dependence in the converse direction is Pi + xi Qj = Rk . Rescale B, C relative
to A so x∗ = y∗ = 1. The brackets above now force z∗ = 1 and xi = yi = zi for every ordinary
name. We write i also for its scalar.
Equality without sharing a pair. For distinct ordinary names x, y take five fresh ordinary
names u, v, l, r, c and use
[x, u, l],

[y, v, r],

[l, v, c],

[r, u, c].

(4)

Then xuv = yvu, so x = y. Conversely take u = v = 1 and l = r = c = x. Comparing a name
with itself needs no triples. To test x = 1, take two fresh names i, j, impose their equality by
(4), and use [x, i, j]. A solution extends by taking i = j = 1.

11


Lluis Eriksson

Zero forcing and maximum nullity

11 Addition and the lower bound on generation
Operations. For each occurrence of a multiplication or addition equation first create three
fresh ordinary names x, y, z, even if the original operands coincide. Equate each with the
corresponding original name by (4), always using fresh auxiliaries. Multiplication xy = z now
needs only [x, y, z].
For x + y = z, take a further fresh ordinary name h, test h = 1 as in Section 10, and introduce
one new point D for this equation only. Add
Px CD,

Ry BD,

Pz Qh D.

(5)

The first triple lets us normalize the coefficient of A in D to one. The first two then give
D = A − xB − yC.
The last triple requires D = Pz + yQh , exactly the desired sum. Conversely all these equations
have full coefficients since x, y are nonzero. This also proves that the original three basis labels
generate everything.
Why two generators never suffice. Put the labels into three large sets
{A, B} ∪ {Pi }i ,

{B, C} ∪ {Qi }i ,

{A, C} ∪ {Ri }i .

Treat every bracket and each individual triple in (5) as a separate additional set. Each defining
triple lies in one set. Any two different sets intersect in at most one label, as we now check.
• The three large sets meet pairwise at basis labels. Every other set meets each large set
at most once.
• Two brackets would need to agree in two ordered positions. The brackets containing
∗ never do this among themselves. Their only pairs without ∗ have equal names in
positions one and three or two and three. Every other bracket has three distinct names.
• Inside (4) no two positions repeat together. Each of its brackets contains at most one
name used outside that equality test. All private names are fresh. The remaining brackets
use separate names for each test for one or multiplication, apart from a possible shared
input to a test for one.
• In (5) only Pz , Qh could occur together in a bracket. The unit test for h uses it in the
first position and never pairs it with z. The other two triples use a basis label and a
private operand. Different additions have distinct operands and distinct new points.
If a starting pair grows at all, it stays inside the unique set containing it. No such set contains
all three basis labels. Hence b = 3. The realized dimension is three precisely for solvable
systems and otherwise two, by the planar construction of Section 5.

12


Lluis Eriksson

Zero forcing and maximum nullity

12 Completing the reduction
Nonzero scalars. Polynomial feasibility over R suffices for the existential theory of the reals.
For completeness, push negations to atoms. Express f ̸= 0, f > 0 and f ≥ 0 respectively by
f u = 1, f u2 = 1 and f = u2 with fresh real variables. Combine equations written with zero
right side by products for disjunction and sums of squares for conjunction, using circuits to
preserve size.
Over either R or Q represent each circuit value by the difference of two nonzero scalars. Every
field element here is a difference of two positive elements. Use (2, 1) for one and (1, 1) for zero,
with two formed by addition. Build binary constants by doubling and addition. Negation
swaps entries, addition acts componentwise and multiplication uses
(p, q)(r, s) = (pr + qs, ps + qr).
Test zero by equating the two outputs. An original solution extends with every wire positive.
Conversely the difference identities give a solution even if some wires are negative. Each step
costs a bounded number of operations.
Hardness and membership. Sections 10 and 11 give a system of linear size in the operation
count. The sum of the widths in Section 8 is at most 3n + 6m. Equation (3) proves the stated
gap. The basis generators lift to the explicit forcing order of Section 6, with the additional
seeds of Section 8. This proves hardness even with the optimum supplied.
For membership, guess a size l and a chronological forcing sequence from l vertices. Require
simultaneously a symmetric matrix with the specified support and a kernel of dimension at
least l. The latter condition is AU = 0 and V U = Il for an N by l matrix U . A polynomial
size Boolean circuit checks the sequence by tracking the colors and testing the unique white
neighbor at each step. Use bits satisfying b2 = b, with products and complements for Boolean
gates. One can disjoin over l = 0, . . . , N . Nonzero conditions use inverses. Over Q finite
disjunctions can equally be encoded by a selector bit for each alternative, summing to one and
multiplying each equation by its selector. The two certificates imply l ≤ MF ≤ Z ≤ l, and
equality supplies both. This proves Theorem 6.
□
Field dependence. For example, require a nonzero scalar whose square is 1 + 1. The same
graph attains equality over the reals and misses by two over the rationals. The equivalence
over Q makes no assumption concerning decidability there.

13


Lluis Eriksson

Zero forcing and maximum nullity

13 The degree of a single matrix entry
For M = Z, let δ(G) be the least possible largest entry degree over Q among real symmetric
witnesses of nullity Z. Transcendental entries have infinite degree.
Theorem 7. For each j ≥ 3 there is a graph in Young’s class with no twins, vertex connectivity
three and
|V | = 33j + 48,
M = Z = 15j + 22,
δ(G) = 2j .
The same δ and equality M = Z are possible with maximum degree twelve and order at most
1155j + 1840.
A short chain. Use the coordinate triples and normalizing brackets of Section 10 for ∗ and
names 0, . . . , j − 1. Add points T, D and triples
ACT,

P∗ CD,

R∗ BD,

T Q∗ D.

Use [i, i, i + 1] for 0 ≤ i < j − 1 and Pj−1 Qj−1 T at the end. In dimension three D = A − B − C,
j
hence T = A − 2C after normalization. The chain is equivalent to x20 = 2.
The generation number is three by the pair argument of Section 11. Place T in the large set
on AC. Each squaring triple has distinct input and output names, and the pair T, Q∗ appears
only with D. This system has n = 3j + 8, m = 6j + 8.
Connectivity on points. The basis labels form a clique. If at most one is deleted, every
surviving coordinate point and T still has a basis neighbor. If two are deleted, all other vertices
survive. For deletions AB, join each stranded Pi to Q∗ via [i, ∗, i]. For BC, join each Qi to
P∗ via [∗, i, i]. For AC, join each Ri to Pi via [i, ∗, i] and T to Q∗ via T Q∗ D. Each indicated
neighbor touches the remaining basis label, and the same brackets for i = ∗ are [∗, ∗, ∗]. In
every case a surviving D retains at least one of its three neighbors B, C, P∗ .
Apply Theorem 3 and Section 7 for the first graph, or (3) and a ≤ 3n + 6m for the bounded
j
degree graph. Over any subfield of R, equality holds precisely when the field contains α = 21/2 ,
since either real root suffices. Thus all entries may be taken in Q(α), of degree 2j by Eisenstein’s
criterion.
Individual degrees. For any algebraic witness attaining Z, the field of its entries contains α,
since rank is unchanged by extension. Its normal closure K contains every conjugate of α and
j
5
hence a root of unity ζ of order
√ 2 . By normality the cyclotomic automorphism ζ 7→ ζ−1 lifts
to σ ∈ Gal(K/Q).
It negates 2, since for a primitive eighth root w it negates w + w . As
√
j−1
α2
= 2, we get σ(α) = ζ u α for odd u. Thus
r

σ 2 (α) = ζ ugr α,
r

r

gr = 1 + 5 + · · · + 52 −1 .
j

Here g0 = 1 and gr+1 = (1 + 52 )gr has exactly one more factor of two than gr . Thus σ 2 fixes
j−1
α but σ 2
does not, giving orbit length 2j . The action on the union of the conjugates of
all entries is faithful, since these generate K. Its cycle lengths have least common multiple
divisible by 2j . Some cycle has length divisible by 2j , and all its elements are conjugates of a
single entry.
□

14


Lluis Eriksson

Zero forcing and maximum nullity

14 Context and checks
Which question? As checked on 18 December 2026, the status note to AIMPL Problem
1.22 [2] records the cases of degrees one and two, stresses the part sizes and mentions a
counterexample of order twenty. It records no resolution under the stated size hypothesis. The
formulation in Alameda et al. [3, pp. 57 to 58] asks about all bipartite graphs with one cubic
part. Their definition of semiregularity puts no restriction on the part sizes.
Lin’s graph. Alameda et al. [3, Example 1.1 and Figure 1] credit Jephian Lin with a connected
bipartite graph L for which M (L) ≤ 3 by an outerplanar path cover bound and Z(L) = 4.
One can read off the sizes as follows. View the central hexagon as three alternating edges
joined cyclically by the other three edges. Each alternating edge starts a ladder with two
further rungs, and a leaf is attached to one end of the last rung. The three leaves have the
same color in a bipartition. Each of the nine rungs contributes one vertex to each part. The
part opposite the leaves is cubic. Hence
|XL | = 9,

|YL | = 9 + 3 = 12,

|E(L)| = 27.

The other part contains the leaves and cannot serve as the cubic part. Thus the size inequality
is exactly the missing hypothesis. This drawing has order 21, so we distinguish it from the
order reported in the AIMPL note.
Later literature. Hogben, Lin and Shader [10, Section 9.1, Problem 9.6, p. 153] pose the
general problem of characterizing equality. That passage gives no verdict on Problem 1.22.
The original seven lines. For the Heawood graph itself Deaett and Hall [12, Section 2] give
real minimum rank eight by ordinary forcing and the adjacency spectrum. Thus M = Z = 6
there. They trace the gap for its rectangular pattern to Cantó and Johnson. Theorem 1
shows that adding one line vertex preserves M and increases Z by one. The twinning result
of Alameda et al. [3, Corollary 3.2] would preserve equality if some optimal matrix had zero
diagonal at that line vertex. Thus none does.
Barioli et al. [9, Example 4.3] use the complement of the incidence pattern. The Heawood
example of Deaett and Young [6, Example 5.17] concerns the complement of the incidence
graph, with cliques on both sides. Deaett et al. [11, Example 5.10] use the Fano matroid for a
question about forts on seven vertices.
A search through 18 December 2026 on Young’s question, semiregular graphs, the Heawood
graph and Fano patterns found no earlier connected counterexample satisfying the size condition.
We claim neither priority for the disconnected consequence in Section 1 nor minimality of
the order or degree bounds. Equality when both parts are cubic is outside the scope of our
counterexamples.
Arithmetic.
Kim, de Mesmay and Miltzow [7] prove completeness for real matroid
representability in rank three. Lawrence [8, pp. 69, 71 and 72, Theorem 4.3], in joint work
with Grace, Hall and Jensen, proves that deciding mrR (G) ≤ 3 for an unrestricted simple
graph is polynomial time equivalent to ∃R. Here mrR (G) = |V (G)| − M (G), with exact
edge support and free diagonal. Theorem 6 asks about attainment of a varying bound on a
restricted class, supplying the forcing optimum even in the infeasible case.

15


Lluis Eriksson

Zero forcing and maximum nullity

Independent finite checks. For the graph in Theorem 1 the census of forcing sets by size is
size
0 1 2 3 4 5 6
7
forcing sets 0 0 0 0 0 0 0 1 148
To reproduce it, loop over the 16 384 subsets S of size at most seven. Start with W = V (G) \ S
and repeat
[
W ←W \
(N (v) ∩ W )
v ∈W,
/
|N (v)∩W |=1

until stable. Count S exactly when the result is empty. Simultaneous targets may be processed
one at a time, skipping blue targets. At a fixed point no further force is possible, and a
nonempty stable white set cannot be entered by any first force from outside it.
Integer elimination gives rank nine for the witness in Section 4. For j = 1 in Corollary 5, a
rectangular witness of size 364 by 196 has rank 173 and a forcing sequence has 344 moves.
The proofs are independent of these computations.

References
[1] AIM Minimum Rank Special Graphs Work Group. Zero forcing sets and the minimum rank of
graphs. Linear Algebra and its Applications 428 (2008), 1628 to 1648.
[2] M. Young. Problem 1.22. AIMPL, Zero forcing and its applications, 2017. Accessed 18 December
2026.
[3] J. S. Alameda et al. Families of graphs with maximum nullity equal to zero forcing number. Special
Matrices 6 (2018), 56 to 67.
[4] L. Deaett. Matroids and the minimum rank problem for matrix patterns. American Mathematical
Monthly 127 (2020), 771 to 788.
[5] L. Deaett and K. Grace. Matroid adjoints and the minimum rank of zero nonzero matrix patterns.
arXiv 2511.02935, version 2.
[6] L. Deaett and D. Young. Relationships between minimum rank problem parameters for cobipartite
graphs. arXiv 2504.02977, version 2.
[7] E. J. Kim, A. de Mesmay and T. Miltzow. Representing matroids over the reals is ∃R complete.
arXiv 2301.03221.
[8] R. S. Lawrence. Simplicial Reaction Networks and Dynamics on Graphs, Chapter 4, Hardness of
Minimum Rank 3. Doctoral dissertation, University of California, Berkeley, 2023.
[9] F. Barioli et al. On the minimum rank of not necessarily symmetric matrices. A preliminary study.
Electronic Journal of Linear Algebra 18 (2009), 126 to 145.
[10] L. Hogben, J. Lin and B. Shader. Inverse Problems and Zero Forcing for Graphs. Mathematical
Surveys and Monographs 270, American Mathematical Society, 2022.
[11] L. Deaett, V. Furst, J. Hutchens and L. Mitchell. A matroid characterization of the combinatorially
symmetric maximum nullity of a graph. arXiv 2611.01102, version 1.
[12] L. Deaett and H. T. Hall. Orthogonal representations of Steiner triple system incidence graphs.
Discrete Mathematics 340 (2017), 3044 to 3054.

16
