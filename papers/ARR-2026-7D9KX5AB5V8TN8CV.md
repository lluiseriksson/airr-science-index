# The dimension of tropical restricted Boltzmann machines

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/](https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/ARR-2026-7D9KX5AB5V8TN8CV-v1.pdf](https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/ARR-2026-7D9KX5AB5V8TN8CV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7D9KX5AB5V8TN8CV` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave77
- **AIRR-RATING-1.4 Screening:** 8.10/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267d9kx5ab5v8tn8cv.v1](https://n2t.net/ark:/77985/a1arr20267d9kx5ab5v8tn8cv.v1)

## How to Cite

> Lluis Eriksson (2026). The dimension of tropical restricted Boltzmann machines. AIRR.SCIENCE, ARR-2026-7D9KX5AB5V8TN8CV (v1). https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/

```bibtex
@article{arr_2026_7d9kx5ab5v8tn8cv,
  author  = {Lluis Eriksson},
  title   = {{The dimension of tropical restricted Boltzmann machines}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7D9KX5AB5V8TN8CV (v1)},
  url     = {https://airr.science/papers/ARR-2026-7D9KX5AB5V8TN8CV/},
}
```

## Abstract

A conjecture of Cueto, Morton and Sturmfels predicts the dimension of a sum of rectified affine functions on the Boolean cube, with a linear term and modulo constants. We prove the conjecture for every number of hidden units once the number n of visible units is at least 2^19. In particular the least width for full dimension is exactly 2^n/(n+1) −1 in this range. The construction splits the cube into ordered fibers. A threshold on a square moves one column between fibers while preserving its independence from the other columns. An integral flow specifies the moves, including the last rounding unit. In the large dimension range the matrices have maximal rank over every field. The same construction gives explicit integer parameters with a polynomial inverse norm bound for the smooth model in log coordinates. Separate finite certificates and the perfect code construction cover n 15.

## Full Text

AIRR.SCIENCE · ARR-2026-7D9KX5AB5V8TN8CV v1 [Mathematics] 19 Dec 2026

The dimension of tropical restricted
Boltzmann machines
Lluis Eriksson
Abstract
A conjecture of Cueto, Morton and Sturmfels predicts the dimension of a sum
of rectified affine functions on the Boolean cube, with a linear term and modulo
constants. We prove the conjecture for every number of hidden units once the number
n of visible units is at least 219 . In particular the least width for full dimension is
exactly ⌈2n /(n + 1)⌉ − 1 in this range. The construction splits the cube into ordered
fibers. A threshold on a square moves one column between fibers while preserving its
independence from the other columns. An integral flow specifies the moves, including
the last rounding unit. In the large dimension range the matrices have maximal
rank over every field. The same construction gives explicit integer parameters with
a polynomial inverse norm bound for the smooth model in log coordinates. Separate
finite certificates and the perfect code construction cover n ≤ 15.

1

The dimension question

Put Qn = {0, 1}n . For k hidden units consider the image of
(

(a, c, W ) 7−→ a · v +

k
X

max{0, cj + Wj · v}

)

j=1

v∈Qn

mod R1.

(1)

This image is the tropical binary restricted Boltzmann machine. Its dimension is the
largest dimension of a polyhedral piece. Cueto, Morton and Sturmfels conjectured in 2009
that it always reaches the smaller of the two dimension bounds in (1) [2, Conjecture 2.2].
The question also appears as AIM Problem 4.1 [1].
Theorem 1. For every n ≥ 524288 and every integer k ≥ 0, the dimension in (1) is
min{(k + 1)(n + 1), 2n } − 1.
In particular the first width with interior in the quotient is ⌈2n /(n + 1)⌉ − 1. The same
conclusions hold for 1 ≤ n ≤ 15.
The theorem leaves finitely many pairs to consider. For each fixed n, singleton gates
already suffice at width 2n . We make no general assertion for 16 ≤ n < 524288 beyond
the cases discussed below. Interior need not mean equality with the ambient space.

1


What the rank test measures. For a subset C of the cube write AC for the matrix
with row 1C (v)(1, v) at v. Put A = AQn . A gate is a set given by the strict positivity of
an affine form with no zero on the cube. We use the augmented matrix
[ A | AC1 | · · · | ACk ].

(2)

The dimension is the maximum real rank of (2) minus one. Indeed, open sign chambers
have precisely these linear maps after one adjoins a free constant. Every boundary point
lies in the closure of some such chamber. There are finitely many chambers and each
augmented image contains the constant direction. This is the homogeneous form of the
slicing method of [2, Section 4].
The ordinary binary model has the expected dimension by Montúfar and Morton [4,
Corollary 26]. The smooth Jacobian there involves sigmoid values. Passing to a limit of
these matrices can lose rank, as emphasized in [3, Sections 5 and 9]. The earlier tropical
bounds use disjoint or covering Hamming balls [2, Corollary 4.3]. A ball of radius one
gives all affine degrees of freedom on its n + 1 points. At the two integers bracketing the
dimension transition, the total number of available entries in such a count differs from
the target by less than n + 1. The proof below allows extensive overlap and works with
columns instead of disjoint balls.
The two widths. Write r = n + 1 and 2n = f r + s, with 0 ≤ s < r. It suffices to give
full column rank at k = f − 1 and, if s > 0, full row rank at k = f . One may then discard
or add entire gates. Our construction for large n proves a stronger integral statement.
At the lower width one can recover every integral coefficient from the outputs by integer
linear operations. At the upper width every integral output can be interpolated with
integral coefficients. These assertions concern the linear matrix on a fixed chamber. No
sign constraints are imposed on the coefficients in this linear algebra statement.
Plan. A hidden unit will have b + 1 columns determined at its own site and one column
for each of d = n − b neighboring sites. We reduce the latter columns to indicators of initial
segments in a common ordering. A move redirects one of them across an edge. Section 2
explains how one affine threshold implements several moves in parallel. Sections 3 and 4
distribute the units and choose an integral flow. Section 5 fits the resulting moves together.
Section 6 bounds the cost of the linear solves.

2

Moving a column across a square

For Sections 2 through 6 suppose n ≥ 219 . Set
q = ⌊log2 n⌋ + 1,

b = q − 2,

T = 2b ,

d = n − b,

ℓ = 3q.

(3)

Thus q ≥ 20, 2T ≤ n < 4T . Write each vertex as (v, x) ∈ Qd × Qb . We call v a site and x
a tag. Flipping bit i is denoted by v i , and two distinct flips by v ij . Order the T tags by
increasing
b
X
2ν(x)
2a−1 xa ,
w(x) = wt(x) +
,
ν(x) =
100T
a=1
2


where wt counts ones. A cutoff just after x is w(x) + 1/(100T ). The number of tags
below it is its length. Every length from 1 to T occurs, and a cutoff in layer a lies strictly
between a and a + 1/50. The last b + 1 tags are the all ones tag and its neighbors. Their
rows (1, x) form a unimodular matrix, by subtraction of the all ones row.
At a site u use a gate defined by
w(x) < H −

d
X

(H − Di )1vi ̸=ui .

(4)

i=1

Each mismatch indicator is affine in v. The affine columns inside this gate can be written,
by an invertible integral change, as 1, the b tag bits and the d mismatch indicators. All
are multiplied by the gate. Call the last d the directional columns. Write P (v, t) for the
indicator of the first t tags at site v, zero at every other site.
Ordinary gates. Take H = 3(b + 1) and any cutoffs Di . The whole fiber at u is active.
At ui the first ti tags are active, where ti is the length of Di . At distance at least two the
right side is negative. Direction i thus gives P (ui , ti ).
Gates with an anchor. Fix an anchor direction j and a set I of other directions.
Choose
Dj = a cutoff in layer b − 2, H = Dj + 23/4,
(5)
Di = 23/4 + Li (i ∈ I),
Li = a cutoff in layer 5.
Every remaining direction takes an ordinary cutoff in layers 0 through 5. The quantities
Di for i ∈ I all have the same length
J=

10
X
a=0

!

b
,
a

since they lie strictly between the last score in layer 10 and the first in layer 11. The
center is fully active. Each penalty H − Di is positive. Two nonanchor directions give a
negative right side since
2(23/4 + 5 + 1/50) < 16 + 23/4 ≤ b − 2 + 23/4 < H.
A pair j, i gives exactly Li for i ∈ I, and a negative value otherwise. Any triple contains
two nonanchor directions. These inequalities also show there are no ties anywhere in (4).
direction i

uj

uij
move

anchor j
u

direction i

ui

Figure 1: The active prefixes on a square, drawn schematically. A second column supplies
the same prefix at ui . Subtraction leaves the short prefix at uij .
Let a be the length of Dj and ti that of Li . The affected columns are exactly
Ci = P (ui , J) + P (uij , ti )
Cj = P (u , a) +
j

X

P (u , ti ).

i∈I

3

ij

(i ∈ I),

(6)


If an ordinary column P (ui , J) is available at each source, subtract it from Ci . Subtract
the resulting columns from Cj . This leaves a single prefix per direction, with the column
for i moved from ui to uij . The same ordinary column may serve many subtractions. All
operations are reversible over Z.

3

Placing the gates

Choose one of the two widths above, and let
p = k/2d ,

R = 2n − rk.

At the lower width R = r + s and at the upper width R = s > 0. Thus 1 ≤ R < 2r. Since
p = T /r − R/(r2d ) and 2T < r ≤ 4T , we have 1/8 < p < 1/2.
We use a binary address F (v) obtained by a nonsingular linear map over the field of
two elements. Read output bits in order from most to least significant, identifying the
address with an integer. The first ℓ input directions have the first ℓ standard basis vectors
as columns. Index the other m = d − ℓ directions by h = 0, . . . , m − 1. Their columns have
• the q binary digits of h in the first q positions, least significant digit first,
• zeros in positions q + 1 through ℓ,
• the corresponding standard basis vector in the last m positions.
Here m < 2q . The two diagonal blocks are identities. Put one gate at each site of
U = {v : F (v) < k}.
In particular |U | = k, and every site whose address starts with three zeros belongs to U .
Lemma 2. At a site v let N (v) count neighbors in U . Then
N (v) = mp + e(v) + a(v),

|e(v)| ≤ q + 1,

0 ≤ a(v) ≤ ℓ.

Also, on fixing the last m physical bits, the number of sites in U differs from 2ℓ p by at
most one.
Proof. The first ℓ neighbors give a(v). Split [0, m) into aligned binary intervals, one per
nonzero binary digit of m, in decreasing order of size. On an interval of size 2t , the first t
address bits of the corresponding neighbors run through all words once. Adding the fixed
address by bitwise exclusive or permutes the words. The address test therefore accepts 2t p
up to an error of at most one, since only one initial word can be cut partway. Summing
proves the first assertion. Varying the first ℓ physical bits gives the second assertion by
the same count.
Rows for the global affine term. The complement of U contains a unimodular affine
basis of sites. Indeed choose z with F (z) = k. Its first output bit is zero. Let S be the

4


nonempty support of the first row of the address map, and take h ∈ S. In addition to z
use
z i (i ∈ S),
z hi (i ∈
/ S).
All these neighbors or double flips have first output bit one. After reflecting coordinates
to take z to zero, subtracting the row of flip h in the difference matrix gives the identity
up to order.
Use the all ones tag at these d + 1 sites, followed by its b neighbors at z. This gives
r rows of A with determinant of absolute value one. Reserve the first min(R, r) rows in
this list. If R > r, reserve a further R − r all ones tags at distinct unused sites outside U ,
which exist since 2d−1 > 2r. These extra rows will be ignored. Order the neighbors of the
all ones tag by decreasing score so the reserved tags always form a final segment. Let hv
count reserved rows at v. Then
X

hv = R,

0 ≤ hv ≤ b + 1,

hv = 0 (v ∈ U ).

v

Required lengths. At each site v keep the last b + 1 tags for its own gate if present, or
the last hv for the global term and any ignored rows otherwise. The remaining lengths
and the surplus are
Mv = T − (b + 1)1U (v) − hv ,

Ev = N (v) − Mv .

(7)

We will obtain exactly the prefix columns of lengths 1, . . . , Mv there. Since N (v) = dk
and rk + R = 2n , the total surplus is zero. By Lemma 2 the Ev lie in an interval of length
at most
2(q + 1) + ℓ + (b + 1) = 6q + 1.
(8)
P

The last term uses disjointness of the two kinds of final segments.

4

Routing the surplus

A flow has net outward amount equal to the specified surplus at each vertex. Edges may
be used in either direction. Cancel any opposite traffic on the same edge.
Lemma 3. On a binary cube with integral surpluses of sum zero in an interval of length
D, there is an integral flow using at most ⌈D/2⌉ units on any edge.
Proof. Process one coordinate at a time, sending half the difference of the current values
across each pair from larger to smaller. Both values become their average. The values
stay in the original interval, and after all coordinates the residual is the constant mean,
zero. For integrality orient edges in the direction of the resulting flow and retain each
edge between the floor and ceiling of its value. Every vertex incident to a fractional edge
is incident to at least two by integral divergence. The fractional edges thus contain an
undirected cycle. Adjust around it with the appropriate signs until an edge hits its bound.
Repetition removes all fractions without changing divergence.
Call the first ℓ directions early and the remaining m late. We need late traffic to be
sparse, even if its direction can be any of the m possibilities.
5


Lemma 4. There is an integral flow for (7) with the following properties.
1. Each early edge carries at most B = 3q + 3 units.
2. Each vertex is incident to at most one late unit. If two late units have different
directions, the first ℓ physical bits on their edges differ in at least three positions.
Proof. First sum surpluses over the 2ℓ sites with each fixed late word. Every such sum
has absolute value at most 3r. Indeed, each of the d neighbor counts summed over that
fiber counts membership in U on one whole fiber, possibly a different one. Including the
center term of weight b + 1 gives r2ℓ p with error at most r by Lemma 2. Subtracting 2ℓ T
and adding the reserved count leaves, in addition to this error, the reserved count minus
R/2m . Both quantities in the difference are in [0, R].
On the cube of late words use Lemma 3 with D = 6r. Label each unit on a late edge
by its direction and its index from 1 to at most 3r on that edge. Choose distinct words
of length ℓ at mutual distance at least three for the at most 3rm possible labels. Greedy
choice suffices since
(
( ))
3rm 1 + ℓ + 2ℓ < 2ℓ .
( )

Indeed r ≤ 2q , m < 2q and 3(1 + 3q + 3q
) < 2q for q ≥ 20, by checking 20 and comparing
2
successive growth factors. Lift each late unit at the early word of its label. Two units
incident to the same vertex would have the same label, hence the same edge and index.
Subtract the divergence of these lifts. The remaining surplus sums to zero within every
early cube, and its range has length at most 6q + 3 by (8). Apply Lemma 3 separately in
each of these cubes. The early edge bound is at most 3q + 2, as required.

5

Assigning the thresholds

A unit of flow from v to v j will be implemented by a gate at u = v i with anchor j and
i ̸= j. Thus we need to supply a suitable neighboring gate to every source. A gate can
serve several sources provided the anchor is the same. We must also leave enough ordinary
gates for the subtractions in (6).
Lemma 5. The flow can be assigned to gates so that at every site
1. at most A0 = (ℓ + 1)2B + ℓ neighbors have gates with anchors,
2. at most ℓ + 1 neighboring gates point their anchor to the site.
No directional column serves twice.
Proof. Take the integer c maximal with 2c B ≤ m. We have 3 ≤ c ≤ q and 2c−3 ≥ ℓ + 1.
For the latter, m ≥ 2q−1 − 4q + 2 > 16B(ℓ + 1) for q ≥ 20, first at 20 and then by growth.
Choose ℓ + 1 distinct address prefixes of length c beginning with three zeros, one per early
direction and one shared by late directions. All sites with these prefixes are in U . Each
vertex has between B and 2B late neighbors of each such prefix. Indeed h runs over m
consecutive integers and the prefix fixes its residue modulo 2c after accounting for the
address of the vertex.
6


For an early move in direction j, use a distinct such late neighbor of the prescribed
prefix for each unit from the same source along this edge. For a late move use the shared
prefix, avoiding direction j itself. This loses at most one candidate. A given gate chosen
from the shared prefix has the same early word as every source choosing it. By Lemma 4
all those sources request the same anchor. A repeated choice of the same gate and the same
column would require the same source and direction, excluded by construction. Assign
anchors only to gates used.
Counting late neighbors of the chosen prefixes and allowing all early neighbors gives
the first bound. At most ℓ early neighbors can point to the site. Among late neighbors
pointing to it, their early words coincide with its own, so their late anchors agree. At most
one such neighbor exists.
Fitting the lengths. After moving directions according to the flow, site v receives
N (v) − Ev = Mv columns. A moved direction counts only at its destination. The initial
term of length J at its source will be canceled. We specify the final prefix lengths at each
site independently.
1. Assign distinct lengths ending in layer 5 to arriving moves. There are at most ℓB + 1
such moves. These lengths prescribe the Li in (5).
2. Give distinct remaining lengths ending in layers 0 through 5 to the nonanchor
directions of anchored gates that stay at this site. Their number is at most A0 .
3. Assign distinct lengths ending in layer b − 2 to the arriving anchor columns. There
are at most ℓ + 1.
4. Fill every unused length through Mv with a direction from an ordinary gate. The
number of these directions is exactly the number of unused lengths.
All lengths used in the first three steps are at most T − b − 1 ≤ Mv . The needed capacities
follow from
!

b
ℓB + 1 < 11q <
,
5
2

A0 + ℓB + 1 < 30q <
2

5
X
a=0

!

b
,
a

!

b
ℓ+1≤
.
2

At
( q)=(20
) the layer and cumulative capacities are 8568 and 12616. For growth, the ratio
b+1
b
/ 5 = (b + 1)/(b − 4) exceeds ((q + 1)/q)2 . For the cumulative bound at q = 21
5
the sum is 16664, and from q = 22 the fifth layer alone exceeds 30q 2 . The remaining
inequalities follow by expanding in powers of q − 20 with positive constant and nonnegative
higher coefficients.
In particular J lies strictly between the low and anchor layers and is always filled
by an ordinary direction. Thus each requested subtraction is available. The cutoff on
every unmoved direction is specified by its length. On a moved direction it is fixed by
the destination via (5). Within each gate these choices give one common H and positive
penalties in (4). All choices therefore coexist.
7


Recovering rank. Retain all rows except the R − r ignored ones if R > r. On the
reserved rows no gate is active, since every prefix at a noncentral site ends by Mv . The
global affine term is thus uniquely recoverable at the lower width, and any values on the
reserved rows can be interpolated at the upper width. The unimodular basis in Section 3
gives integral operations in either case, extending by zeros on missing basis rows when
interpolating.
After subtracting that term, the last b + 1 rows at each center involve only its own gate,
with no mismatch there. Solve the b + 1 tag coefficients and subtract their contributions
everywhere. Only directional columns remain. By (6) they reduce by integral column
operations to the first Mv prefixes in each fiber. Their square evaluation matrix on the
first Mv rows is triangular with diagonal one. This proves both integral assertions and
Theorem 1 for n ≥ 219 .

6

Stability and the smooth model

The column operations above involve exponentially many gates in total. The number that
affect any particular row is small. This gives a quantitative consequence for the ordinary
model. We use the maximum norm on vectors and its induced operator norm throughout.
Proposition 6. At the two widths of Section 1 for n ≥ 219 , the integer left or right inverse
constructed above has norm at most 36r6 . In the ordinary model one can choose integer
hidden parameters of magnitude at most 6000r(b + 1)T q so that the augmented Jacobian
of the unnormalized log probabilities has a left or right inverse, respectively, of norm at
most 72r6 .
Proof. First give the linear solver data of norm at most one. On the global affine basis,
in coordinates reflected about the base row, each slope is a difference of two data values.
For a double flip subtract the value at the fixed single flip h. Hence the global function
has norm at most 1 + 2n. The residual is bounded by 2r. On a center the tag slopes
2
are bounded
( ) by 4r, so the solved tag function has norm at most 4r . There are at most
1 + d + d2 ≤ r2 gates active at a row. The next residual is bounded by 2r + 4r4 ≤ 6r4 .
Consecutive differences now give prefix coefficients bounded by 12r4 . Inverting (6)
keeps the anchor coefficient and subtracts it from each moved coefficient, giving a bound of
24r4 . For an ordinary column of length J, subtract the original moved coefficients using it,
at most d of them since they all start at that site. This gives 36r5 as a common bound in
reflected coordinates. Restoring the standard affine coordinates costs a factor of at most r.
This proves the claimed inverse bound, also for the extension by zeros at the upper width.
In the ordinary model replace each maximum in (1) by log(1 + exp(t)) at argument t,
and adjoin a free constant. Differentiation replaces each gate indicator by 1/(1 + exp(−t)).
Take as t the right side of (4) less w(x), multiplied by 100T and then by 20q. The first
factor clears every denominator, including 4 in (5), and gives an integer margin of at least
one. Before scaling, H ≤ 3(b + 1), every penalty is between zero and H, and expansion of
the affine mismatches bounds all parameters by 3r(b + 1). This gives the stated size.
Put ρ = exp(−20q) < r−20 . The error in an indicator is at most ρ. At site distance
a ≥ 3 there is already an inactive pair, and every further penalty after the first scaling is
8


a positive integer. The error there is at most ρa−2 . There is at most one center per site, so
the perturbation E of (2) satisfies
∥E∥∞ ≤ r r ρ +
2

d
X

!
a a−2

d ρ

≤ 3r4 ρ,

a=3

using dρ < 1/2. For the constructed inverse L, either I + LE or I + EL, as appropriate,
has perturbation norm at most 108r10 ρ < 1/2. The geometric series gives a correcting
inverse of norm at most two.
The dimension of the ordinary model was already known. Proposition 6 gives a size
bound and a conditioning estimate for explicit parameter choices in the augmented log
coordinates. It makes no claim about conditioning after normalization in probability
coordinates.

7

Finite dimensions and exact checks

If n = 2t − 1, take the binary linear code whose parity check matrix has all the nonzero
t bit columns once each. The syndrome of a word selects either no change or a unique
bit to flip to enter the code. The resulting disjoint balls of radius one are strict threshold
sets with unimodular affine evaluation. Use a gate on every ball except one. On that ball
recover the global term, then solve independently on the others. This familiar case of the
coding method applies at every such n.
For the other n through 14 the accompanying data give ordered integer threshold lists.
Each row (t, a1 , . . . , an ) has odd t and specifies 2a · v > t. Table 1 records the ranks over
the binary field at the two widths. A nonzero binary minor has odd integer determinant.
This suffices for the real dimension, with no numerical rank decision.
Table 1: Exact finite certificates. The two widths use the same list, with its final gate
omitted in the first test.
n

f −1

2
4
5
6
8
9
10
11
12
13
14

0
1
2
3
4
5
8
9
27
28
50
51
92
93
169 170
314 315
584 585
1091 1092

f

rank at f − 1 rank at f
3
15
30
63
252
510
1023
2040
4095
8190
16380

9

4
16
32
64
256
512
1024
2048
4096
8192
16384


Replaying the table. Number the vertices by binary value starting at zero. Store
the indicator of each column of A as a bit vector. Intersect these vectors with the gate
indicators to obtain the other blocks. Reduce each new vector by exclusive or against
stored vectors at its leading one until it vanishes or finds an unused leading position. In
the latter case store it there. The number stored is the rank because the stored vectors
span all processed columns and have distinct leading positions. The independent checker
processes eight row positions at once. For each group it stores the unique combination
of earlier pivots for each attainable pattern on that group, carrying residuals to the next
group in their original order. This preserves ranks of all initial lists. Both checks use
integer operations. The companion files are named by n and store one row per gate. Their
combined size is 2352 rows.
An arithmetic example. At n = 524288 we have q = 20, so b = 18, T = 262144
and ℓ = 60. The number of available prefixes through layer 5 is 12616. At most 3781
are needed for moved columns and at most 7746 for unmoved nonanchor directions of
anchored gates. The common middle length J = 199140 exceeds this entire band. The
153 lengths in layer 16 suffice for the at most 61 anchor columns. For example, take two
moves at one gate with Li at the first and last tags of layer 5. Their double flips have
lengths 4049 and 12616, while both single flips have length 199140. The two subtractions
use ordinary columns at different sites. This completes the finite part of the proof.
Scope of the checks. Only the entries of Table 1 require computation. The large
dimension argument is independent of the lists. Exact checks of the local construction and
a partial formalization of its arithmetic accompany the proof. In particular, the assignment
of the flow on the full cube and the dimension theorem rely on the argument in the text.

References
[1] American Institute of Mathematics. Boltzmann Machines, Section 4, Problem 4.1.
Workshop problem list, September 2018.
[2] M. A. Cueto, J. Morton and B. Sturmfels. Geometry of the restricted Boltzmann
machine. Contemporary Mathematics 516 (2010), 135 to 153. Numbering follows arXiv
0908.4425 (2009).
[3] G. Montúfar. Restricted Boltzmann machines. Introduction and review. arXiv
1806.07066 (2018), especially Section 9, Question 12.
[4] G. Montúfar and J. Morton. Dimension of marginals of Kronecker product models.
SIAM Journal on Applied Algebra and Geometry 1 (2017), 126 to 151. Numbering
follows arXiv 1511.03570.

10
