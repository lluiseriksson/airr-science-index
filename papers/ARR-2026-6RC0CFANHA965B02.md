# Bell extraction and the four-cut geometry of the seven-party holographic entropy cone

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/](https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/ARR-2026-6RC0CFANHA965B02-v1.pdf](https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/ARR-2026-6RC0CFANHA965B02-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6RC0CFANHA965B02` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Physics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, eqpuzzle_p1
- **AIRR-RATING-1.4 Screening:** 7.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266rc0cfanha965b02.v1](https://n2t.net/ark:/77985/a1arr20266rc0cfanha965b02.v1)

## How to Cite

> Lluis Eriksson (2026). Bell extraction and the four-cut geometry of the seven-party holographic entropy cone. AIRR.SCIENCE, ARR-2026-6RC0CFANHA965B02 (v1). https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/

```bibtex
@article{arr_2026_6rc0cfanha965b02,
  author  = {Lluis Eriksson},
  title   = {{Bell extraction and the four-cut geometry of the seven-party holographic entropy cone}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6RC0CFANHA965B02 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6RC0CFANHA965B02/},
}
```

## Abstract

A graph entropy vector can have mutual information two between two terminals and yet admit no positive Bell subtraction on that pair. We construct a tree addition that makes the entire unit subtraction pass all relabelings of the fourteen explicit Ju and Czech tests, all subadditivities and every valid superbalanced inequality. A twelve-term inequality still rules out every positive subtraction. It defines a facet on its twelve coordinates and forces a further non-superbalanced facet orbit in the full cone. We also determine an exact hexagon relating Bell response to slack on the original graph. At zero slack the optimal response per unit positive weight is 1/9. Its ten-dimensional set of optimizers has 461 vertices and 21 facets. We certify separation from the comparison family for 396 vertices in 102 permutation classes. Four graph constructions force every detecting inequality to use the same four cuts positively. Every proper merging of terminals hides the obstruction.

## Full Text

AIRR.SCIENCE · ARR-2026-6RC0CFANHA965B02 v1 [Mathematics] 17 Dec 2026

Bell extraction and the four-cut geometry of the
seven-party holographic entropy cone
Lluis Eriksson
16 December 2026
Abstract
A graph entropy vector can have mutual information two between two terminals and yet
admit no positive Bell subtraction on that pair. We construct a tree addition that makes
the entire unit subtraction pass all relabelings of the fourteen explicit Ju and Czech tests,
all subadditivities and every valid superbalanced inequality. A twelve-term inequality still
rules out every positive subtraction. It defines a facet on its twelve coordinates and forces a
further non-superbalanced facet orbit in the full cone. We also determine an exact hexagon
relating Bell response to slack on the original graph. At zero slack the optimal response per
unit positive weight is 1/9. Its ten-dimensional set of optimizers has 461 vertices and 21
facets. We certify separation from the comparison family for 396 vertices in 102 permutation
classes. Four graph constructions force every detecting inequality to use the same four cuts
positively. Every proper merging of terminals hides the obstruction.

1

A Bell pair that escapes the listed tests

Let T = {O, A, B, C, D, E, F, G}, with O the purifier. We work with the static graph model of
the holographic entropy cone C = HEC7 [1, 2]. The entropy SZ of a subset of terminals is the
minimum capacity of a cut putting precisely Z on one side at the boundary. Graphs are finite,
undirected and have nonnegative real capacities. Repeated terminal labels must stay together.
We identify complementary subsets, set S∅ = 0 and use the 127 nonempty subsets omitting O
as coordinates. Disjoint union with matching labels adds entropy vectors. Ju and Czech [3]
showed that some graph vectors retain a positive mutual information even after every possible
extraction of Bell pairs on a given pair. We ask how strongly a sparse linear inequality can
detect this obstruction and whether their explicit tests exhaust it.
Write Bij (Z) = 1 if Z separates i and j, and zero otherwise. This is the entropy vector of a
single unit edge. Put B∗ = BAB . A valid inequality is a linear form q with q(S) ≥ 0 on C. It is
superbalanced if q(Bij ) = 0 on every pair. Let J consist of
• every valid superbalanced inequality and every subadditivity SU + SV ≥ SU V on disjoint
blocks,
• all S8 images, using purity, of (14) and (B1) through (B13) in [3].
This includes monogamy of mutual information and the usual cyclic tests. Strong subadditivity
follows by adding subadditivity to monogamy on three disjoint blocks. Superbalance persists
under substitution of disjoint blocks because a Bell edge descends to an edge or to zero.
Theorem 1. The inequality E(S) ≥ 0 given by
5SACDE + 5SACF G + 4SBCDF + 4SBCEG ≥ 4SB + 2SACD + 2SACF + SBCDEF
+ 3SADEG + 2SBCDEG + SBCDF G + SAEF G

(1)

defines a facet of the projection of C onto these twelve coordinates. There is a graph vector S
with I(A, B) = SA + SB − SAB = 2 such that S − B∗ satisfies all of J , while E(S − tB∗ ) = −2t
for every real t. Consequently at least one full facet orbit of C lies outside J and has a positive
Bell evaluation.
1


Validity and projected rank
Write E for left side minus right side. The four cuts in the order
P = (ACF G, BCEG, BCDF, ACDE)
give the terminal incidence words (0, 9, 6, 15, 12, 10, 5, 3) in O, A, . . . , G order, taking the first
cut as the low bit. Here is a contraction proof in the sense of [1]. Take minimum cuts for
P and assign each vertex its incidence word x. Use the following 16-bit words f (x), written
in hexadecimal. The high bit comes first. The output positions follow the right side of (1),
repeating each subset according to its multiplicity.
x
f(x)

0
0000

1
0133

2
008e

3
007f

4
008e

5
0383

6
f08e

7
008f

x
f(x)

8
0474

9
0f71

10
00fd

11
0fff

12
0cfe

13
0fb2

14
009e

15
0f8e

The terminal outputs are the required incidence words. For the 32 cube edges, the Hamming
distance of the outputs is at most the corresponding entry of (5, 4, 4, 5). Shortest paths give the
inequality for all pairs. Multiplying by capacities and summing over graph edges bounds the
total cost of the output cuts by the left side. Minimizing each output separately proves validity.
For U ⊆ T put hU (Z) = min(|U ∩ Z|, |U \ Z|), the unit star on U . In particular hij = Bij .
The eleven stars on
OB, OD, AC, BD, BE, BF, BG, CE, CG, F G, OAF G
are tight. Restrict their rows to the twelve terms in display order. Row reduction gives the
common annihilator
R(5, 5, 4, 4, −4, −2, −2, −1, −3, −2, −1, −1).
Section 5 details the independent kernel check of this small calculation. The row B∗ evaluates
to 2, completing the dimension count.

The separating graph
Write G0 for the entropy vector of Fig. 1 of [3], reserving G for the terminal. Here are all
its edges in an equivalent description. Use bulk vertices u1 , . . . , u4 . Attach terminal leaves
AA, AA, AC, AC respectively, with repeated letters denoting separate unit edges. Each of five
new vertices vij is adjacent to ui , uj and the two indicated terminals.
ij
13
14
23
terminals BD BE BF

24
12
BG BO

Two more vertices have neighbors u1 , D, E, O and u2 , F, G, O. All edges have unit weight. Thus
each coordinate is a minimum over 16 assignments of the ui , with the other seven vertices
minimized independently. Each contributes min(k, 4 − k) if k of its neighbors are on the chosen
side.
Given a terminal j, sets Ui containing j and a weight w, let L(j; U1 , . . . , Uk ; w) denote a tree
with a common bulk vertex replacing the leaf j in each unit star, and a single edge of weight w
from that vertex to j. Repeated terminal colors stay on distinct leaves. Its entropy is
!

L(Z) = min

X

hUi (Z), w +

i

X
i

2

hUi (Z △ {j}) .

(2)


Take

X = L(C; AC, CE, BCF G, BCDE; 2),

S = G0 + X,

Y = S − B∗ .

The tree changes the comparison tests while keeping (1) tight. Here are the coordinates in
display order.
left coordinates
G0
X
Y

8
2
9

8
3
10

9
4
12

9
3
11

right coordinates
5
2
6

10
4
13

10
4
13

11
2
12

12
5
16

11
2
12

11
3
13

12
5
16

left

right

152
53
187

152
53
189

The triples (SA , SB , SAB ) for G0 and X are (6, 5, 9) and (1, 2, 3). Hence IS (A, B) = 2. A
superbalanced form is unchanged by subtracting B∗ . A subadditivity loses zero or two. In the
latter case the two blocks contain A, B separately, so their mutual information is at least two
by strong subadditivity, which holds for cuts by submodularity.
For reproducibility, the remaining finite comparison is given here as a loop with its full list of
minima. Index the source forms by 1 through 13 for (B1) through (B13), then 14 for (14). Use
their printed integer coefficients. For each permutation p of the eight labels and each source
row a, compute
X
X
r=
aZ B∗ (pZ),
v=
aZ Y (pZ).
Z

Z

There are no negative v. The counts with r > 0 include multiplicity. The minima in the table
are over those permutations only.
row

1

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

count divided by 1440
minimum v

18
0

24
4

18
2

18
2

18
0

18
0

1
0

1
0

1
0

1
2

1
2

1
2

1
2

18
0

This integer check uses no claim about the extremality of the source rows or of G0 . Thus the
comparison permits the full unit subtraction. Any larger subtraction fails subadditivity. The
true maximum is zero by (1).
Finally C is polyhedral [1, 2] and full dimensional. For the latter assertion the 127 unit stars
on nonempty even subsets are independent. In the Boolean Fourier expansion of
h , only subsets
 U
P
of U occur. For |U | = 2k its top coefficient multiplied by 22k is j (−1)j 2k
min(j,
2k − j) =
j
2(−1)k 2k−2
k−1 by Pascal’s identity. This gives triangularity on the even subsets, and purity
preserves independence. Some facet must exclude Y . It is tight at S if chosen from a facet
decomposition of E with negative evaluation on Y , since E(S) = 0. It must have positive
response on B∗ . Its orbit cannot meet J . This proves Theorem 1. The full facet normal remains
undetermined.


2

Why 32 graphs suffice

Four necessary positive positions
Why focus on P? Any valid form that detects the unit subtraction must have a positive
coefficient at every one of those positions. This holds even with unrestricted support elsewhere.
Lemma 2. Let eR be the coordinate vector of the cut R, identified with its complement. For
each R ∈ P,
G0 − B∗ + 2eR ∈ C.
(3)
Hence for every valid form q, 2qR ≥ q(B∗ ) − q(G0 ). Every proper merging of terminal labels in
G0 − B∗ or Y admits a graph realization.
3


Proof. Choose the path A, u, v, B in the graph for G0 according to the table. Decrease each
end edge by one unit and increase the middle edge by one unit.
R
u
v

ACF G
u2
v12

BCEG
u1
v14

BCDF
u1
v13

ACDE
u1
v12

+1

−1
A

u

−1
v

B

For clarity, fix a subset Z omitting O and let a, b be its bits at A, B. For each of the 16
assignments let h be the bit of u and k the old count of neighbors of v on side one. Put
d(k) = min(k, 4 − k). In the formula of Section 1 replace the cost c of this assignment by
c − |a − h| − d(k) + d(k − b + h).
This is exact because v still has incident capacity four. Taking the minimum of the sixteen
integers gives G0 (Z) − |a − b| on 126 coordinates and G0 (R) − 1 + 2 on the remaining coordinate
R. This check of 4 × 127 entries is reproduced in the kernel and independently by flows. It
proves (3). Evaluate q to get the claimed bound.
Any two merged terminals are separated by some R ∈ P since the eight incidence words are
distinct. Their merger discards that coordinate. Restrict the graph in (3) to the surviving cuts
by assigning the merged terminals one color. Adding X gives the statement for Y .
Define J + by adjoining to J all valid inequalities missing a strictly positive coefficient at one
or more positions of P. The same Y satisfies J + , since q(Y ) < 0 requires q(G0 − B∗ ) < 0. This
includes every valid inequality with at most three positive terms and every lift from fewer parties
by disjoint grouping, independent of any catalogue. Thus the missing full facet in Theorem 1
must use all four positions positively and cannot be such a lift.

A complete test with four positive positions
We now allow every possible right side. Write q(S) =
qZ ≥ 0

(Z ∈ P),

Z qZ SZ with

P

qZ ≤ 0

(Z ∈
/ P).

(4)

Let W be the cone of valid forms satisfying (4). The four positive positions are exactly those in
(14) of [3]. We keep the graph G0 and these positions fixed throughout. General contraction
techniques are powerful for testing individual forms [1, 4]. The even parity of these particular
incidence words permits a simultaneous description for all coefficients.
Let D consist of pairs of terminals whose words differ in two bits. There are 24 such pairs.
Let H consist of the four neighbors of each odd word, viewed as terminal sets. In increasing
order of the odd word they are
OAF G, OBEG, OBDF, BCF G, OADE, ACEG, ACDF, BCDE.
Lemma 3. Under (4), q ∈ W if and only if q(hU ) ≥ 0 for every U ∈ D ∪ H.
Proof. Necessity follows from the unit stars. For sufficiency, choose the four minimum cuts
and label each vertex by its four-bit word. Merge vertices of equal word. Replace each edge
of capacity c between distinct words by a shortest cube path with capacity c on every step,
then merge equal words again. Subdivision alone preserves every terminal cut minimum, since
a path whose ends disagree must be cut and one edge suffices. Identification can only raise a
minimum. The four bit cuts retain their costs because each differing bit changes exactly once.
Thus all four positive coordinates stay fixed and the other coordinates can only increase. By
(4) it suffices to prove the inequality on this last graph.

4


Every even word is a terminal. The odd vertices are independent, so the resulting entropy
vector is a sum of weighted star vectors, each on one set in H. We give the decomposition of
each such vector. A weight greater than the sum of the others may be reduced to that sum
without changing any minimum. Discard zero stars and normalize the total weight to one. The
four weights now belong to
X
0 ≤ wi ≤ 1/2,
wi = 1.
i

The affine coordinates xj = w1 + wj − 1/2 for j = 2, 3, 4 send this polytope to the octahedron
with vertices ±ej /2. Indeed its six vertices have two weights 1/2 and two zero. Singleton costs
are linear and the three pair costs are 1/2 − |xj |. On each orthant the entropy vector is therefore
affine on a simplex with vertices the origin and three axis endpoints. The origin gives hU /4,
and each endpoint gives hij /2 for a pair in D. This proves sufficiency.

3

The exact Bell response hexagon

For any valid q put m = Z max(qZ , 0), g = q(G0 ) and b = q(B∗ ). A nonzero q has m > 0 by
testing on a star positive on all coordinates. Restrict to q ∈ W and fix m = 1. The slice is
bounded by the same star. Thus the image in (g, b) is a polygon. The graph G0 measures slack
while b measures sensitivity to Bell subtraction. A test detects subtraction of t precisely when
g < tb.
P

Theorem 4. The image is exactly the hexagon with consecutive vertices
(0, 0),

(0, 1/9),

(1/2, 1/2),

(3, 1),

(9, 1),

(3, 0).

In particular the largest Bell response for a tight test is 1/9. Equivalently, on the whole four-cut
family,
max{tb − g} = max{t/9, (t − 1)/2, t − 3}
(t ≥ 0).
m=1

For 0 ≤ t ≤ 1 the same maximum holds over all valid forms with at most four positive terms
and m = 1.
b
(3, 1)

(9, 1)

m=1

( 21 , 12 )

1/9
0

g

(3, 0)

The two highlighted edges determine the maximum over W at each subtraction size.

Proof. Besides b, g ≥ 0, the four sides are
9b ≤ m + 7g,

5b ≤ 2m + g,

b ≤ m,

g ≤ 3m + 6b.

(5)

Here is an integer certificate that can be checked one coordinate at a time. Let MZ = 1 on P
and zero otherwise. Write U ⪰ V if UZ ≥ VZ on P and UZ ≤ VZ elsewhere, so q(U ) ≥ q(V ).

5


Put T = (OB, AC, BD, BE, BF, BG, H) with the eight sets expanded in their listed order.
P
Write R(a) = i ai hTi . Then
2M + 14G0 − 18B∗ ⪰ R(8, 6, 8, 8, 8, 8, 24, 3, 3, 3, 24, 10, 10, 3),
2M + G0 − 5B∗ ⪰ hBC +

X

hU ,

U ∈{OB,AC,BD,BE,BF,BG,OAF G,OADE}

M − B∗ ⪰ 0,

3M − G0 + 6B∗ ⪰ hBC .

Substitution of the 16-choice formula for G0 and hU (Z) = min(|U ∩ Z|, |U \ Z|) verifies the
comparisons for all 127 coordinates. These are also checked in Lean. Applying q proves (5).
For attainment, the following rows use unit coefficients unless shown. A list denotes a sum
of entropies. Divide each row by its positive weight. All 32 tests of Lemma 3 are nonnegative
for each row, and evaluation gives the stated points.
(g, b)
(0, 0)
(0, 1/9)
(1/2, 1/2)
(3, 1)
(9, 1)
(3, 0)

Positive terms

Subtracted terms

ACDE, ACF G
AC, ACDEF G
the row E in (1), divided by 18
P
AB, ACEF, BCEF
P
AB, D, E, F, G, ABDEF G
BCEG
empty
P
2A, 2B

The half-planes and these points give both inclusions. Maximizing the linear objective over the
six points proves the formula. Finally if 0 ≤ t ≤ 1 and tb − g > 0, then b − g > 0 since b ≥ 0.
Lemma 2 forces all four positive positions. With at most four available, q belongs to W.

4

The 461 optimal witnesses

Theorem 5. The face m = 1, g = 0, b = 1/9 of the normalized slice has dimension ten, 461
vertices and 21 facets. Its vertex inequalities occupy 123 orbits under relabeling in the ambient
entropy space. At least 396 of them in 102 orbits do not follow from J + . Among all forms on
this face outside the consequences of J + , the least number of nonzero coordinates is twelve.

Exact reduction and enumeration
One more comparison exposes the face, including its zero coordinates,
2M + 16G0 − 18B∗ ⪰ R(10, 6, 9, 9, 9, 9, 27, 4, 4, 4, 27, 12, 12, 4).
Indeed m + 8g − 9b = 0 forces g = 0 by (5). All fourteen tests in T must be tight and the only
coordinates available are the 24 positions of equality in this comparison. They consist of P, B
and the nineteen sets in K below.
AC
ACD
ACE
ADE
ACF
ACDF
ACEF
BCDEF ACG
ACDG
ACEG ADEG BCDEG AF G
BCDF G AEF G BCEF G

ADEF
ADF G

Conversely, support in these positions and tightness on T give equality for any q ∈ W. The
fourteen rows restricted to the 24 positions have rank 13. The remaining sign conditions and
star tests in this eleven-dimensional nullspace give a pointed cone. The 21 distinct facets after
normalization are qZ ≤ 0 for the nineteen Z ∈ K and the tests on DE and F G. Four sign
facets coincide with tests, in the order
(BCDEF, OG),

(BCDEG, OF ),

(BCDF G, OE),
6

(BCEF G, OD).


Here are full details of the finite enumeration algorithm. All linear systems use rational
row reduction. Clear denominators in a basis of the nullspace and substitute in the remaining
homogeneous inequalities. Remove zero rows and identical positive multiples. Start with eleven
independent rows and use the inverse columns of their matrix as rays. Insert each remaining
half-space a ≥ 0, retaining rays u with a(u) ≥ 0. For every old pair a(u) > 0 > a(v) on a
common two-face add
a(u)v − a(v)u.
Divide by the positive gcd and identify duplicates. A pair is on a two-face exactly when no
third old ray vanishes on all rows common to the two active sets. Indeed those rows expose the
minimal common face, and a pointed two-dimensional cone has exactly two rays. Every new
ray belongs to such a face, since a single hyperplane through a relative interior point reduces
the dimension of its minimal old face by one. This proves completeness by induction. The code
skips pairs having fewer than nine common active rows, which cannot have common active rank
nine.
The output rays span dimension eleven. A remaining input row defines a facet exactly when
the tight output rays have rank ten. Equal tight index sets are counted once. Returning to
the original coordinates and making each ray primitive gives 437 with b = 2 and 24 with b = 4.
Dividing by m gives the vertices. Every primitive positive part is proportional to (5, 4, 4, 5) in P
order. Of the 8! label permutations exactly 32 preserve this weighted set up to complementation.
Taking the least sorted list of coordinate and coefficient pairs under these 32 permutations gives
123 distinct keys. This counts ambient orbits meeting the list, even if a permutation does not
fix G0 .
Each vertex gives a facet on its own support. Otherwise the tight tests restricted to the
support would have kernel dimension at least two, permitting a small perturbation in both
directions preserving signs and validity by Lemma 3. The rank check in the code verifies this
for every vertex. In particular these are facets of possibly different projections.

Simultaneous separation from prior inequalities
The following eleven trees use the notation of (2). They allow the separation test to be repeated
without a search over graphs.
index

j

sets

w

index

j

sets

w

0
1
2
3
4
5

A
D
F
D
E
D

AC, OAFG, OADE
BD, DE, OADE, ACDF
BF, FG, OAFG, ACDF
OBDF, OADE, ACDF
OBEG, OADE, ACEG
OADE, ACDF, BCDE

1
2
2
1
1
1

6
7
8
9
10

E
F
G
F
G

OADE, ACEG, BCDE
OAFG, BCFG, ACDF
OAFG, BCFG, ACEG
OAFG, OBDF, ACDF
OAFG, OBEG, ACEG

1
1
1
1
1

Let S0 = G0 +

U ∈H hU . For each vertex q put Iq = {i : q(Li ) = 0}. Test the vector

P





Yq = 147 S0 +

X

Li  − B ∗ .

i∈Iq

Then q(Yq ) = −b < 0. The vector Yq is the sum of G0 − B∗ and graph vectors, so Lemma 2
handles the extra tests in J + . Subadditivity and superbalance are covered as in Section 1. For
each of the 14 · 8! comparison rows a, check that a(S0 ) and all a(Li ) are nonnegative. They are
P
integers and a(B∗ ) ≤ Z |aZ | ≤ 147. Therefore the only cases requiring a further check have
a(B∗ ) > 0 and a(S0 ) = 0. For each such row store the set {i : a(Li ) > 0}. The comparison
succeeds exactly when Iq intersects every stored set.
7


support size

11

12

13

14

15

total

vertices
separated by Yq

2
0

26
12

105
78

184
162

144
144

461
396

The 396 rows give 102 distinct keys. The separator leaves the other 65 vertices unclassified.
Both eleven-term rows are in the orbit of (14) of [3]. On the whole face, support of a convex
combination is the union of supports with positive weights by (4). Thus every form of size at
most eleven follows from J . The normalization of (1) is a vertex of size twelve. Theorem 1 and
Lemma 2 separate it from J + . This proves Theorem 5. Neither the count of vertices nor the
count of projected orbits is a count of full facet orbits.

5

Verification and scope

Exact arithmetic. In the companion directory, python verify.py reconstructs all points,
incidence lists, orbit keys and tree certificates in data/enumeration.json. Bit zero denotes O,
followed by A through G. Within the JSON, a tree mask has bit i set for i ∈ Iq when the separator
works. A null value records failure. All indices start at zero. The file data/ju_czech.txt uses
the source order specified in Section 1, replacing any set containing O by its complement. Each
signed integer precedes its subset. The comparison uses the formulas as printed in version 1.
No ancillary list of extreme rays is assumed complete.
The verifier uses Python integers and fractions.Fraction. The tests run with pytest
-W error. They recompute the full table and compare the graph formulas on all 256 masks
with independent augmenting-path maximum flows. A separate optional check of the six-party
catalogue [5] found that of 88,161 representatives, only the subadditivity representative has any
nonzero Bell evaluation. Their disjoint-block lifts are thus covered by J . This is a snapshot
observation. The proof of separation does not assume completeness at six or seven parties.
Lean. The companion development uses Lean 4.36.0 and only Init. The main theorem
FourCuts.valid proves (1) for lists of undirected edges of arbitrary natural capacities and a
terminal map on indices 0 through 7. Its premise gives a minimizing cut and the minimum lower
bound for each mask. The proof constructs the output cuts and sums the distance comparison.
The integer annihilator theorem rigidity and star_equalities check the eleven rows. The
theorems separation and excluded evaluate the explicit formulas for G0 , X, Y on the relevant
coordinates and rule out realization of Y in this model. The theorem tradeoff proves the
four homogeneous bounds (5) for signed integer coefficient rows assuming nonnegativity on
the specified test lists. Its pointwise comparisons use all 127 coordinates. The theorems
single_coordinate and forced_positive verify the four modified cost tables and prove the
sign restriction for integer forms nonnegative on those tables.
The interpretation of the graph formulas, passage to real capacities and real ranks, star
reduction, polygon attainment and argument on full facets are mathematical proofs in the text.
Rational capacities scale to integers and each real cut minimum is continuous as a minimum of
finitely many linear forms. Lean does not enumerate the 461 vertices or certify the permutation
comparisons or their transcription. Those computations are in the exact Python layer. The
script check-lean.sh builds with warnings fatal, audits all twenty-three named theorems for
standard axioms and runs a fresh kernel replay.

8


What the comparison establishes. The original graph and failure of Bell extraction are
due to Ju and Czech. Their source comments at the end of the supplementary file also mention
tests of party reductions. The statements proved here use the explicit four identities (3), which
fix the error on every coordinate, and the same tree addition for all relabelings. The optional
source_check.py verifies the fourteen coefficient rows against the version 1 source archive.
One can see the effect of joining the stars without evaluating all permutations. Let D0 =
hAC + hCE + hBCF G + hBCDE . On the twelve coordinates of (1), D0 and X agree. On the full
space, the form (B7) of [3] has values 0, 0, 6, 2 on G0 , D0 , X, B∗ respectively. Thus (B7) detects
the subtraction from G0 + D0 but loses that ability on G0 + X, although all twelve coordinates
of our test remain unchanged. The exhaustive calculation in Section 1 shows that none of the
other listed tests recovers this detection.
The separation is relative to the explicit comparison family and its enlargement in Section
2. It proves the existence of a missing full facet orbit. Identifying a full facet normal and
determining all implications for the remaining 65 vertices are separate questions.

References
[1] N. Bao, S. Nezami, H. Ooguri, B. Stoica, J. Sully and M. Walter. The holographic entropy
cone. JHEP 09 (2015) 130. arXiv 1505.07839.
[2] D. Avis and S. Hernández-Cuenca. On the foundations and extremal structure of the
holographic entropy cone. Discrete Applied Mathematics 328 (2023). arXiv 2102.07535.
[3] X.-X. Ju and B. Czech. Not all holographic entropy inequalities are free of area law ultraviolet
divergences. arXiv 2611.21726v1 (2026), Fig. 1, Eq. (14) and Appendix B.
[4] G. Grimaldi, M. Headrick, V. E. Hubeny and P. Shteyner. Real contraction maps and
holographic entropy inequalities. arXiv 2612.19239 (2026).
[5] S. Hernández-Cuenca and contributors. Holographic Entropy Cone database, six-party facets
at commit 695490ac, accessed 16 December 2026.

9
