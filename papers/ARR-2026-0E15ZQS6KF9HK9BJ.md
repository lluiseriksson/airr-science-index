# The perimeter transition for balanced grid partitions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/](https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/ARR-2026-0E15ZQS6KF9HK9BJ-v1.pdf](https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/ARR-2026-0E15ZQS6KF9HK9BJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0E15ZQS6KF9HK9BJ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave101
- **AIRR-RATING-1.4 Screening:** 6.86/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260e15zqs6kf9hk9bj.v1](https://n2t.net/ark:/77985/a1arr20260e15zqs6kf9hk9bj.v1)

## How to Cite

> Lluis Eriksson (2026). The perimeter transition for balanced grid partitions. AIRR.SCIENCE, ARR-2026-0E15ZQS6KF9HK9BJ (v1). https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/

```bibtex
@article{arr_2026_0e15zqs6kf9hk9bj,
  author  = {Lluis Eriksson},
  title   = {{The perimeter transition for balanced grid partitions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0E15ZQS6KF9HK9BJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-0E15ZQS6KF9HK9BJ/},
}
```

## Abstract

Give each partition of a square grid into connected districts of equal size a weight (L), where L counts edges between districts. The threshold for compactness is =, with the connective constant of the square lattice. This holds even when the district count grows, provided the mean district area tends to infinity. At equality the perimeter exceeds every fixed multiple of its geometric scale with high probability. We compare the partition function to that of a single crossing with an error in the logarithm of surface order. An area preserving construction also gives a large deviation principle for the perimeter, including at possible corners of the limiting pressure. For balanced plans with k we compute the exponential cost of keeping a prescribed fraction of districts compact.

## Full Text

AIRR.SCIENCE · ARR-2026-0E15ZQS6KF9HK9BJ v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

LATTICE MODELS

The perimeter transition
for balanced grid partitions
Lluis Eriksson
Abstract. Give each partition of a square grid into connected districts of equal size a weight
exp(− βL), where L counts edges between districts. The threshold for compactness is β = log µ,
with µ the connective constant of the square lattice. This holds even when the district count
grows, provided the mean district area tends to infinity. At equality the perimeter exceeds
every fixed multiple of its geometric scale with high probability. We compare the partition
function to that of a single crossing with an error in the logarithm of surface order. An area
preserving construction also gives a large deviation principle for the perimeter, including at
possible corners of the limiting pressure. For balanced plans with k → ∞ we compute the
exponential cost of keeping a prescribed fraction of districts compact.

1 The penalty for compactness
Daryl DeFord asks in AIM Problem 5.3 [1] where an exponential penalty on boundary length
produces compact partitions. We take the square grid model with unit populations and use
total internal perimeter to measure compactness.
Tile [0, n]2 by N = n2 unit cells. A district is a nonempty set of cells connected through
shared sides. A plan is an unordered partition into k districts. Holes are allowed. Write L for
the number of shared sides with different districts across them. Put
√
√
r = n/ k,
S = kr = n k,
2 ≤ k = o ( N ).
We call a plan balanced if the sizes differ by at most one. This includes exact equality whenever
k divides N. More generally, let A be any family containing all balanced plans and requiring
every size to be at least aN/k for a fixed 0 < a < 1. All statements are asymptotic as r → ∞.
Use the law
Pt ( P) = etL( P) /Z (t),
Z (t) = ∑ etL( P) ,
t = − β.
P∈A

Let c j count lattice walks of j unit steps from the origin in Z2 with distinct vertices. By
1/j

submultiplicativity µ = lim c j

exists. Write tc = − log µ.

Theorem 1. Always L ≥ c a S for some c a > 0. With constants independent of n, k, A the following

bounds hold for sufficiently large r.
1. If t < tc , then Pt ( L ≥ uS) ≤ e−cuS for u ≥ C, with c, C > 0 depending on t.
2. At t = tc , log Z (t) = o (S). For every fixed M > 0 there is b = b( a, M ) > 0 with Pt ( L ≤
MS) ≤ e−bS . This probability bound holds also along any sequence t → tc , after decreasing b.
3. If t > tc , then Pt ( L ≤ dN ) ≤ e−dN for some d = d(t) > 0.

1


The perimeter transition for balanced grid partitions

Lluis Eriksson

2 Pressure and earlier work
Since each district needs a spanning tree, L ≤ 2n(n − 1) − ( N − k ). Thus the last regime has
perimeter of order N. The sum of district perimeters is 4n + 2L. A penalty on this sum has
critical coefficient 12 log µ. Our critical conclusion concerns loss of compactness. It does not
determine the critical exponent or whether L/N vanishes there.
Let Cu,v (t) sum etj over all walks of j steps without repeated vertices
from (0, 0) to (u, v) inside the lattice rectangle [0, u] × [0, v], including its boundary. Define

The comparison model

p(t) = lim m−2 log Cm,m (t).
m→∞

Madras [6] proved the transition for crossings. In particular p = 0 on t ≤ tc and p > 0 on
t > tc . See also [2, Theorems 1 and 2]. We give the needed comparison and a proof of the sign
criterion below.
Theorem 2. For every real t,

log Z (t) − N p(t) ≤ Ct S.
The constants can be taken uniformly on compact intervals of t. Under Pt , the variables L/N satisfy a
large deviation principle of speed N with good rate function
It (s) = p(t) − ts + sup{vs − p(v)}.
v ∈R

In particular L/N concentrates exponentially at p′ (t) whenever this derivative exists.
Najt, DeFord and Solomon [7, Section IV] identify the role of the
connective constant for districting and investigate population constraints empirically. Their
concluding questions include the effect of balance. A single chord need not bisect the board.
Even in two districts there are also closed interfaces. For many districts the interface need not
be a walk at all.

Where the difficulty enters

Guttmann and Jensen [4, Theorems 3 and 4] prove the common growth constant at t = 0 for
two districts, including bisections. They combine four crossings after sorting by area. The same
idea suggests a weighted lower bound in that setting. We use pairs with prescribed boundary
colours and a small adjustable area. These fit together for every k, including odd counts. On
the upper side a subdivision around the junctions costs only O(S) in the logarithm. This gives
the full pressure estimate without a factor log n per district.
For the critical result, even a loss of order S can obscure the effect. We use Kesten’s bridge
identity to replace straight cuts at a cost o (S). The theorem of Duminil Copin and Hammond [3]
on subballisticity then excludes every fixed compactness bound. This step uses the geometry
of all the districts together.

2


The perimeter transition for balanced grid partitions

Lluis Eriksson

3 How far the interfaces must go
Consider the plane graph formed by the cut edges drawn as sides of cells, together with the
outer square subdivided into unit edges. Its bounded faces are precisely the districts. Indeed
moving between cell interiors in a face gives a path through uncut sides after perturbing
it away from lattice vertices. Conversely every such path stays in a face. In particular the
unlabelled cut set determines the plan.
Lemma 3. The cut edges split into at most 8k simple lattice paths, each incident along its length with

two fixed districts. Write si for the sum of the horizontal and vertical spans of path i and ji for its length.
If the district areas are Ad , then

∑ ji = L,
i

L ≥ ∑ si ≥ ∑
i

p

Ad − n ≥ cS,

d

c=

a
.
4

Proof. Omit isolated vertices. Every degree is at least two, since a circuit around an interior

vertex cannot see just one change of label. A vertex at the frame has at most one cut edge. Let
b count interior vertices of degree at least three, l the ends on the frame and f the number of
graph components. Euler’s formula gives
b + l ≤ ∑(deg v − 2) = 2(k − f ).
v

Trace the cut through vertices of degree two, stopping at junctions and the frame. There are
at most (4b + l )/2 chains with marked ends, plus at most f − 1 separate cycles. Split each
returning chain or cycle into two paths by isolating one edge. This gives the asserted budget.
At an interior vertex of degree two the two changes around the vertex delimit two constant
runs of labels, so the pair of districts persists even around a turn.
For a district with bounding box of width w and height h, every one of its w columns contains
at least two horizontal boundary edges, counting the frame. Retain two per column. A path
incident to this district can supply at most twice its horizontal span to this count. Do the same
for rows and vertical edges. Thus, writing ed for frame length and summing over incident
paths,
p
4 A d ≤ 2( w + h ) ≤ e d + 2 ∑ s i .
i ∼d

Here connectedness ensures there are no skipped columns or rows. Sum over districts and use
√
∑d ed = 4n. Finally T = ∑d Ad satisfies T ≤ S and T 2 ≥ N + aN (k − 1) by its cross terms.
Hence T − n ≥ aN (k − 1)/(2S) ≥ aS/4.
For each possible number q ≤ 8k of paths choose starts as a
multiset of q of the (n + 1)2 lattice vertices. List in sorted order, resolving ties by the direction
words. The positive lengths have sum at most 2N, hence at most (2N
q ) possibilities. After fixing
these data each path has at most c ji choices. We may forget all compatibility conditions for an
upper bound. The total number of choices before the words is
Cost of describing the paths

∑

q≤8k


( n + 1)2 + q − 1
q


2N
q


≤ exp{O(k log(2 + r ))} = eo(S) .

This follows from (mq) ≤ (em/q)q and S = kr. No ordering of the districts is recorded.

3

(1)


The perimeter transition for balanced grid partitions

Lluis Eriksson

4 Short plans and straight cuts
We first bound the weight of the event L ≤ MS at criticality. Call a path fast if si ≥ cji /(2M ).
We may take M ≥ 1. On this event the other paths contribute at most cS/2 in span, so the fast
paths have total length at least cS/2 by Lemma 3. A path of span si reaches Euclidean distance
at least si /4 from its start. By [3, Theorem 1.1] the fraction of j step walks that travel distance
cj/(8M) or more is at most Be−ηj for constants B, η > 0. In (1) specify also the fast indices,
at cost at most 28k . The improvement of the Hammersley and Welsh bound by Hutchcroft [5,
Theorem 1.2] gives
√
√
p
c j µ− j ≤ Bϵ eϵ j (ϵ > 0),
∑ ji ≤ 8k · 2N = 4S.
i

Consequently the sum of µ− L over all plans is at most eo(S) , by sending ϵ to zero after r → ∞. Its
restriction to L ≤ MS is at most exp{−ηcS/2 + o (S)}. This last estimate retains its exponential
saving if t = tc + o (1).
Assign the k sizes ⌊ N/k√
⌋ and ⌈ N/k⌉ in any fixed list with
sum N. Split the√list as equally as possible among p0 = ⌊ k ⌋ bands. Each band has q ≥ 2
entries with q ≍ k. Give it its requested total in consecutive cells of the square read by rows
from top to bottom and within each row from left to right. In each band read columns from left
to right, each from bottom to top, giving consecutive runs their requested areas. Runs may be
individual districts or groups of two or three consecutive districts.

An exactly rounded construction

A band consists of ≍ r full rows, possibly a suffix above and a prefix below. Indeed its area
divided by n is qr2 /n + O(q/n) and rounding costs at most two rows. A run similarly has
≍ r full band columns and at most two partial columns. All complete columns overlap in the
common rows. At the right end a bottom segment attaches to the preceding column, since
the bottom fringe is a prefix. At the left end a top segment attaches to the next column by the
suffix property. This also covers singleton segments. Hence the runs are connected. Removing
the two extreme rows and the two extreme columns of the bounding rectangle leaves a full
rectangle inside the run.
For individual districts this gives a balanced plan of length O(S), since each run has perimeter
O(r ), including its fringe. For t < tc this single plan gives Z (t) ≥ e−Ct S . The critical upper
bound gives weight at most exp{(t − tc )uS + o (S)} for L ≥ uS. This proves part 1 of Theorem 1.
To finish part 2 we need many more plans, constructed in Section 8.

4


The perimeter transition for balanced grid partitions

Lluis Eriksson

5 Rectangles and the pressure upper bound
Write Wu,v (t) for the sum of weights of collections of disjoint simple lattice paths in a u by v
rectangle. They may meet the boundary only at their endpoints, use no edge along it, and are
mutually vertex disjoint. Count unoriented edge sets, including the empty one. We use the
rectangular weighted form of the construction of Edwards described in [2, Section 4, Figure 4].
Lemma 4. For u, v ≥ 1, log Cu,v (t) = uvp(t) + Ot (u + v) and log Wu,v (t) = uvp(t) + Ot (u + v).
Proof. Initially take p to be the limsup over squares. It is finite by edge counting and

nonnegative by the path along two sides. Tile a large square with m columns and l rows
of disjoint copies of [0, u] × [0, v] separated by one lattice step. Choose both counts odd and
maximal subject to fitting. Traverse the array by rows in alternating directions, using reflected
corner crossings. In the first row they start alternately at the bottom left and top left, so the last
ends at the top right. Step up to the next row and repeat with left and right exchanged. The
last exit is at the top right of the array and extends along unused space to the final corner. This
is injective by restriction. The joining cost per tile is one step up to a total error bounded by a
constant times the large side for fixed u, v. Dividing logarithms by the large area gives
log Cu,v (t) + t ≤ (u + 1)(v + 1) p(t).
In the opposite direction subdivide a large square into rectangles of size u by v with shared
seams. Forget seam and frame edges of a corner crossing. Each complete rectangle contains a
collection counted by W since each boundary vertex has at most one edge entering the interior
and a cycle is impossible. The seam edges have at most a factor 1 + et each. The two remaining
strips have negligible area in this limit. Thus uvp(t) ≤ log Wu,v (t) + Ot (u + v).
For the last comparison colour the regions of a collection alternately black and white, fixing
one corner black. These are disks cut by disjoint chords, and every region touches some
boundary edge. Add a black frame one cell thick. Before opening the frame, each white region
has its own simple contour. Open one passage per white region by changing the frame cell
opposite one of its boundary edges to white, choosing deterministically. Distinct passages
are separated by black frame cells, also across corners. Each passage splices an opened white
contour into the outer circuit in place of one edge, using the two sides of the passage. Thus there
is a single simple polygon containing all original paths. With framed box [0, u + 2] × [0, v + 2],
delete the bottom edge from (0, 0) to (1, 0), guaranteed by the black corner cell. Extend the first
end via (−1, 0) to (−1, −1), the other via (1, −1) and (u + 3, −1) to (u + 3, v + 3). Restriction
to the old interior edges recovers the input. All added length is O(u + v), giving
Wu,v (t) ≤ eOt (u+v) Cu+4,v+4 (t).
Combining the three inequalities, shifting both indices back by four for the lower bound on C,
proves the claim and existence of the limit. For a side at most four use the elementary edge
count and a single crossing.

5


The perimeter transition for balanced grid partitions

Lluis Eriksson

Mark all interior junctions of the cut and one vertex
on each component that is a separate cycle. There are O(k) marks by the proof of Lemma 3.
Recursively split rectangles containing a mark strictly inside into four rectangles by halving
both sides as equally as possible. A side of length one precludes an interior mark. In each
final rectangle the internal edges give a collection counted by W. Indeed interior vertices have
degree zero or two and a wholly internal cycle would be a separate component with an interior
mark. A mark on a seam creates no problem because at most one edge there enters any one
rectangle.
Subdivision around exceptional vertices

At depth j at most min(4 j , O(k)) rectangles split, each with sides at most ⌈n/2 j ⌉. Summing
their seam lengths gives
!
O

n ∑ min(2 j , k 2− j )

= O ( S ).

j ≥0

Only depths with 2 j < n enter. Hence the sum of final perimeters is also O(S). The marks can
be specified in eO(k log(2+r)) ways by a binomial bound as in (1). Given them, choose the seam
edges freely. Lemma 4 bounds the total weight by exp{ N p(t) + Ot (S)}. This argument allows
every connected plan, without a population condition.

6 Two crossings with matching areas
A vertical chord of a cell rectangle joins the midpoints of its bottom and top edges and is
otherwise strictly interior. Use even width. It separates two connected sets of cells by the
Jordan curve theorem and the perturbation argument of Section 3. Every left edge cell lies
on its left, and the bottom and top
R rows have a prescribed split at the midpoint. The number
of cells to the left is the integral x dy along the oriented chord with origin at the lower left.
Indeed closing along the top, left and bottom adds zero to the integral. Measuring x from the
centre instead gives the difference from half the area.
Lemma 5. For even w, H sufficiently large there is a family of vertical chords bisecting the w by H

rectangle, with logarithmic weight wH p(t) + Ot (w + H ).
Proof. Write H = 2h. Embed a corner crossing of size (w − 2) by ( h − 4) in the lower half,

translated by (1, 2). From the bottom midpoint step up once, go to (1, 1), then step up into the
crossing. From its exit step up, go along level h − 1 to the centre, then step up. These extensions
are disjoint from the crossing except at the joins. The added length is O(w + 1). Write mi for
the total weight in left area class i. Stack two independently chosen chords in the same class,
reflecting the second about the vertical centre line. Their only meeting is the common midpoint.
The two areas add to wh. Reading back the two paths is unique, and the combined weight is

( ∑ i m i )2
.
wh + 1

∑ m2i ≥
i

It is at most (∑i mi )2 . Apply Lemma 4 to conclude.

6


The perimeter transition for balanced grid partitions

Lluis Eriksson

7 Prescribing every district size
We now use the bands of Section 4 with runs in groups of two, except that a band with an
odd number uses one triple as well. Remove the first and last rows and columns of a group’s
bounding box as in Section 4. Call the resulting full rectangle R. Both sides are ≍ r. At most
O(r ) cells of the group are outside R.
In a w by h box with w, h ≍ r prescribe colours U, V on the left
and right sides, and a split at m = ⌊w/2⌋ on the first and last rows. Any integer demand
D = wh/2 + O(r ) for colour U is possible at logarithmic weight whp(t) + Ot (r ) within the
constructed family. To see this, reserve the two prescribed rows and b further rows at the
top just inside the last row. Choose b bounded, large enough and of the parity of h. In the
remaining rows put a panel from Lemma 5 of width 2m and height h − 2 − b against the left
edge. Fill a possible last column by V. In each of the b rows use a left prefix in [1, w − 1] of
colour U and fill the rest by V. The contribution required from these rows is

Adjusting a rectangle

D − m(h − b) = bw/2 + O(r )
where the error is bounded by | D − wh/2| + h/2. This lies in [b, b(w − 1)] for a sufficiently
large bounded choice. Every integer in this interval is available by successive increments. Fix
one solution. Both colours remain connected down their respective sides. Only O(r ) edges
outside the panel need be charged.
For a pair use one such box in R with the two district colours. For a triple
reserve the top row of R in colour A and split the rest into three vertical boxes of widths as
equal as possible. From left to right the two colours in the boxes are ( A, B), ( B, C ), (C, A). The
middle contacts join the two portions of B and of C. The reserved row joins the two portions of
A.
Pairs and triples

A

A
11 left

B

B

C

C

A

11 left

Figure 1. Two distinct chords of equal left area and their reflected combination with 24 cells on each
side. At right the triple construction is shown schematically before adjusting the three interfaces. White
lines mark box seams.

7


The perimeter transition for balanced grid partitions

Lluis Eriksson

All boundary colours of R have now been specified independently
of the demands. Propagate them by a fixed breadth first search into the cells of the group
outside R. Each added cell attaches to its own colour, since the group was connected. Subtract
these assignments and the reserved row, if present, from the requested totals. For a pair the
needed split differs from half by O(r ). For a triple let the box areas be u, v, w and the remaining
demands P, Q, T. All six numbers are r2 + O(r ), since the entire group has area 3r2 + O(1) and
trimming and rounding cost O(r ). Put
Settling the demands

a1 = ⌊u/2⌋,

a2 = Q − u + a1 ,

a3 = T − v + a2 .

Then the three left demands differ from their respective halves by O(r ) and

( a1 + w − a3 , u − a1 + a2 , v − a2 + a3 ) = ( P, Q, T ).
This completes all assignments with the correct counts and connections.
There are at most k panels, occupying N − O(kr ) cells. All choices are independent and are
recovered from the internal cut edges in each panel even for unordered plans. The complement
and the panel rims have only O(kr ) incident or joining edges to consider outside the panel
interiors. Multiplying the weights proves log Z (t) ≥ N p(t) − Ot (S). All estimates use only
bounded factors in the logarithm per added edge for t in a compact interval. Together with the
subdivision this proves the pressure estimate in Theorem 2.

L = 2254

L = 224

Figure 2. Two constructions on the same 61 by 61 board. Four districts have 532 cells and three have
531. The upper band on the right uses two pairs and the lower band a triple. The crossings here are
deterministic examples.

Using p(t) > 0 for t > tc , the weight on L ≤ dN is at most
(
t
−
t
)
dN
c
e
Z (tc ). Taking d sufficiently small gives part 3 of Theorem 1. The next section includes

Consequence for large perimeters

a direct proof of the strict positivity used here.

8


The perimeter transition for balanced grid partitions

Lluis Eriksson

8 Replacing a straight cut at criticality
A vertical bridge starts at the origin, has positive height h, and all subsequent vertices have
heights in (0, h], ending at height h. As always the vertices are distinct. Such bridges
concatenate after translation, since every new vertex lies strictly above the preceding bridge.
The decomposition into bridges admitting no further nontrivial split is unique. We use Kesten’s
identity [3, Section 2.2, Lemma 2.2]

∑

µ−|γ| = 1,

γ irreducible

where |γ| is the number of steps.
Lemma 6. For every ϵ > 0 there is a fixed rectangle of even width W and height H with a finite family

of vertical chords, each cutting off exactly half the cells and having the same boundary colours as the
straight midline. Their total critical weight is at least e−ϵH . At any fixed t > tc a possibly different such
family has total weight strictly greater than one.
Proof. Choose a finite set of irreducibles of total critical weight D > e−ϵ/2 . For the second

assertion choose it instead with total weight D > 1 at t, possible by strict increase and Kesten’s
identity. Form all ordered strings of m choices. Their bridges have total weight D m . Keep
m
one class
R of weight at least D /B(m) with common displacement (d, h) and common integral
A = x dy. Here B is a polynomial depending on the finite set. Indeed lengths are O(m),
m ≤ h = O(m), |d| = O(m) and A is an integer of magnitude O(m2 ).
Take four independent bridges from this class. With ∗ denoting translated concatenation and
a bar reflection about the vertical axis, form

(u ∗ v̄) ∗ (w ∗ z̄).
Each inner pair has displacement (0, 2h) and integral A − A + dh = dh. The complete bridge
therefore has displacement (0, 4h) and integral zero. Append one upward step to make the
maximum unique. Place the starting point at the bottom centre of an even width rectangle wide
enough to avoid its sides for all choices. The resulting chord has height H = 4h + 1. Section 6
gives the balance and boundary claims. The four pieces are recoverable after deleting the last
step by splitting after every m irreducibles, since reflection preserves irreducibility. Thus the
weight is at least
4
et D m /B(m)
using t = tc in the first case. As H ≥ 4m, taking m large proves both statements.
For t > tc stack the second family in columns of width W in a rectangle
of size jW by jH. This gives j disjoint chords, with independent choices in all j2 slots. If the
family weight is F > 1, Lemma 4 gives p(t) ≥ log F/(W H ) > 0. For t ≤ tc , a square crossing
of side m has length at most (m + 1)2 , so summing c j µ− j up to this bound gives p(t) = 0.
Sign of the pressure

9


The perimeter transition for balanced grid partitions

Lluis Eriksson

9 The cost of balance at the transition
We apply Lemma 6 to the individual district construction of Section 4. We give details of
the available space because a loss proportional to S would invalidate the critical probability
estimate.
Lemma 7. Fix positive integers W, H with W even. In the individual construction one can place

disjoint rectangles of cells of size W by H, allowing rotation, each containing exactly two colours
separated by its axial cut of length H. These midlines cover all but OW,H (k ) cut edges.
Proof. Use coordinates along the cell sides. Between two successive bands the interface is a

horizontal line with at most one unit step. Within a band each separation of successive districts
follows a column line, with at most one unit step to the neighbouring column line when a
column is split. This follows directly by taking a prefix in the indicated reading order. At the
ends of the band some of these lines can be shorter by one row. The total number of straight
pieces and endpoints is O(k ), counting all steps, frame contacts and intersections. Horizontal
interfaces of different band boundaries are separated vertically by ≍ r, and distinct column
separations within a band are separated horizontally by ≍ r. Both assertions follow from the
complete row and column counts in Section 4.
For an explicit placement put D = 10(W + H + 1). On every long vertical piece omit length
D at each end and within distance D in height of the top and bottom levels of its band, including
the frame. On the horizontal band interfaces omit length D near ends and steps and within
horizontal distance D of the column separations of both adjacent bands, using both levels of
every stepped column separation. Also omit length D at frame contacts. This costs O( Dk),
since each column separation is charged on at most two band interfaces. Discard unit steps.
Each surviving interval is in a strip of half width W/2 containing only its straight interface.
The strips do not conflict for sufficiently large r. Parallel portions from a single stepped line
have disjoint longitudinal ranges after trimming, and perpendicular portions are separated by
the omitted margins. Pack each interval with consecutive lengths H, wasting fewer than H
edges per interval. There are O(k ) intervals. This proves the claim.
Replace each midline independently by a chord of the first family in Lemma 6. The two
colours stay connected within the rectangle and have unchanged cells along its rim. Every old
connection through the rectangle can therefore be restored, even for abutting rectangles. No
crossing edge between rectangles changes, and all district sizes are preserved. Reading each
internal cut recovers the choices.
The length covered is at most CS with C absolute. The unaltered cuts cost Oϵ (k ) in the
logarithm, so
log Z (tc ) ≥ −CϵS − Oϵ (k ).
Since k/S = 1/r, letting ϵ decrease gives the desired lower bound. For fixed ϵ the family is
finite, so its weight along t → tc is eventually at least e−2ϵH . The same lower estimate with 2ϵ
applies. Combined with Section 4 this completes Theorem 1.

10


The perimeter transition for balanced grid partitions

Lluis Eriksson

10 Perimeter deviations at all densities
Write Y = L/N. Pressure convergence immediately gives
lim N −1 log Et euL = p(t + u) − p(t).
Here p is convex, nondecreasing and has slopes in [0, 1] by the length bound. For clarity
write h(s) = infv { p(v) − vs}. This is an upper semicontinuous concave function. For odd m a
walk traversing successive rows alternately visits every vertex of the square and ends at the
opposite corner. Hence p(v) ≥ v, and also p(v) ≥ 0. Thus h is finite and nonnegative on [0, 1],
continuous there by concavity and upper semicontinuity, and equals −∞ outside. In particular
It (s) = p(t) − ts − h(s) is good.
On |Y − s| < δ, changing from t to v gives an upper bound on the limiting
upper logarithmic probability divided by N of
Upper bound

p(v) − p(t) + (t − v)s + |t − v|δ.
For a closed set choose v and a neighbourhood at each point to give the negative infimum of It
over the set up to an arbitrarily small error, or any finite negative bound when the infimum
is infinite. A finite subcover suffices since 0 ≤ Y ≤ 2. This gives the closed set bound and
exponential concentration at a unique slope.
Here it matters that a single panel can be split. For fixed 0 < θ < 1 split
every panel in Section 7 horizontally into two panels with the same width, rounding the first
height to the nearest even integer to θ times the original height. Each new height is still ≍ r.
The common trace gives no cut along their join. The left areas still add to the same demand.
The total areas of the two collections divided by N tend to θ and 1 − θ. One collection alone is
also allowed.
Local lower bound

Let αi be these positive proportions and Li the sum of the chord lengths in collection i. All
remaining cut length is O(S). By Lemma 5, under weights evLi the logarithm of the collection
sum divided by N tends to αi p(v) for each v. At a differentiability point vi put si = p′ (vi ).
Tilting separately to vi in each collection gives Li /N → αi si in probability. Indeed apply the
exponential bound with parameters vi ± u for small u > 0 and use the derivative. On the event
| Li /N − αi si | < δ for every i, changing back to t costs an error at most δ ∑i |t − vi | per cell in
the exponent, apart from o (1) for the remaining edges. Injectivity and independence thus give
for every open set G containing ∑i αi si

lim inf N −1 log Pt (Y ∈ G ) ≥ ∑ αi p(vi ) + (t − vi )si − p(t) = ∑ αi (h(si ) + tsi ) − p(t).
i

i

We sent δ to zero after the limit. The equality uses the supporting lines of p.

11


The perimeter transition for balanced grid partitions

Lluis Eriksson

For 0 < s < 1, p(v) − vs tends to infinity at either end of the line,
so it attains its minimum at some v. Then p′− (v) ≤ s ≤ p′+ (v), where the subscripts denote
one sided derivatives. Throughout this slope interval h(z) = p(v) − vz. Approximate the two
endpoints by slopes at differentiability points approaching v from the respective sides, using
monotonicity of the derivative of a convex function. Take the proportions giving s between the
endpoints, omitting a zero proportion. For s ∈ G all sufficiently close approximations still lie
in G. Continuity of h and its affinity on this interval give the lower bound − It (s). The same
follows at 0, 1 by interior approximation. Taking the supremum over s ∈ G proves the open set
bound and finishes Theorem 2.
Corners of the pressure

11 How many districts stay compact?
For a district D let l ( D ) count only its sides incident to other districts, and put
JM = #{ D : l ( D ) ≤ Mr }.
Thus ∑ D l ( D ) = 2L. A large total alone could in principle be caused by a few long interfaces.
The following estimates exclude that explanation.
Theorem 8. Fix 0 < δ ≤ 1 and M > 0. At t = tc there is b = b( a, δ, M ) > 0 with

Pt ( JM ≥ δk ) ≤ e−bS .
At fixed t > tc one has

lim sup N −1 log Pt ( JM ≥ δk ) ≤ − aδp(t).

If only balanced plans are allowed, k → ∞ and M exceeds an absolute constant, then for every fixed t
lim N −1 log Pt ( JM ≥ δk ) = −δp(t).
Proof. For one district count rows and columns containing both a cell of the district and a cell

of its complement. Let the counts be u, v. If u = n or v = n, then u + v ≥ n. Otherwise a pure
row and a pure column exist. They must be of the same colour in the binary classification
by membership, because they intersect. The opposite colour is confined to the product of the
mixed rows and columns. Both colours occupy at least ar2 cells, hence uv ≥ ar2 in this case. In
√
all cases u + v ≥ a r. Each mixed line must see a cut incident to this district. Consequently its
√
incident paths have total span at least a r.
Sum over districts counted by JM . The distinct paths involved have total length at most MS
√
and total span at least δ a S/2 on the event in question, since a path is charged at most twice.
√
√
The paths among them with si ≥ δ a ji /(4M ) therefore carry length at least δ a S/4. The fast
path estimate of Section 4 applies with this new speed. It bounds all lists containing so much
fast length, whatever the length of the other interfaces. Divide by Z (tc ) = eo(S) to get the first
claim.

12


The perimeter transition for balanced grid partitions

Lluis Eriksson

For the volume estimate tile the board by squares of side m = ⌊r1/3 ⌋, leaving strips of area
O(nm). The districts counted by JM cover at least aδN cells. In the balanced case this improves
to δN − k. At most MS squares contain both a cell of such a district and a cell outside that same
district, as each such square contains an internal cut incident to one of the counted districts.
Their combined area is O( MSm2 ) = o ( N ). Thus complete squares with no internal cut cover
area at least aδN − o ( N ), or δN − o ( N ) with balance.
Specify which squares are empty of internal cuts, and which others contain a mark from
2
Section 5 strictly inside. This requires at most 3 N/m possibilities. The marked squares have
area O(km2 ) = o ( N ). Edges in these squares, in the strips and on the seams together cost
eo( N ) in the upper bound. Each remaining nonempty square contributes at most Wm,m (t),
and each empty one contributes one. Lemma 4 bounds the restricted logarithmic weight by
(1 − aδ) N p(t) + o ( N ), with a replaced by one for balanced plans. Subtract the pressure to
obtain the asserted upper bounds.
For the converse take whole groups of Section 7 until their district count first reaches δk,
exceeding it by at most two. In each selected group make the individual straight cuts of Section
4 using the same ordered sizes. The group boundaries coincide exactly in the two constructions,
since all assignments use consecutive runs. The selected districts have l ( D ) ≤ Cr for an
absolute C, including contacts with neighbouring groups. The other groups retain independent
panel choices. Their area is (1 − δ) N + o ( N ) since k → ∞ and k = o ( N ). The contribution of
all fixed edges to the logarithm is Ot (S). The lower bound construction gives weight at least
exp{(1 − δ) N p(t) − o ( N )}, proving the limit.
At criticality the upper bound has the right exponential order for sufficiently
large M, since the individual construction has weight at least e−O(S) . For t > tc the cost of
keeping a proportion δ compact is exactly the loss of the pressure on that proportion of the
area, to leading order. For t < tc , part 1 of Theorem 1 gives JM ≥ (1 − δ)k with probability at
least 1 − e−cS once M is sufficiently large in terms of δ, t.
Interpretation

There is also a spatial consequence of the same pressure comparison. For any
rectangular subboard B of cells let L B count cuts between cells of B and put b = | B|.
Local density

Corollary 9. Fix t and ϵ > 0. With probability at least 1 − e−cS every rectangular subboard with

b ≥ CS satisfies
p′− (t) − ϵ ≤ L B /b ≤ p′+ (t) + ϵ
for some C, c > 0 depending only on t, ϵ. In particular, if t > tc a positive density of cuts is present in
every such rectangle for a suitable C.
Proof. Subdivide the final rectangles of Section 5 once more by the four lines through the sides

of B. Each original rectangle contributes at most a constant times its own perimeter in new
seams. The internal collections still satisfy the conditions for W. Apply the upper estimate
with parameter t + u inside B and t elsewhere, charging the seams at bounded cost per edge.
Use Theorem 2 in the denominator to get

log Et euLB ≤ b p(t + u) − p(t) + Ot,u (S).
Choose small fixed positive and negative u so the secant slopes are within ϵ/2 of the respective
derivatives. Exponential Markov bounds give a saving of order b for large enough C. Sum
over at most n4 rectangles. Finally p′− (t) ≥ p(t)/(t − tc ) > 0 for t > tc by convexity.

13


The perimeter transition for balanced grid partitions

Lluis Eriksson

12 Checks and scope
As a finite check on the convention for counting plans, the polynomial in x = et for exactly
balanced bisections of a square of side four is
2x4 + 12x6 + 24x7 + 16x8 + 8x9 + 8x10 .
It is obtained both by enumerating the sets containing a fixed corner and by tracing boundary
chords. An interior cycle could enclose at most four cells here. The accompanying integer
verifier also extends and recovers all 11 408 path collections on the square of side four. Among
its 8 512 corner crossings the framing in Lemma 5 gives 17 area classes and 10 878 352 ordered
matching pairs.
The file Perimeter.lean uses Lean 4.36.0 with Init. Its theorems
four_bridge and balanced_bridges verify preservation of distinct visits and cancellation of
the signed integral for the four input paths. The theorem pairing_mass verifies the weighted
inequality of Lemma 5 after clearing denominators. Theorems triple_balance and fill_rows
check the integer split and the existence of row increments.
Formal verification

For the length estimates fast_length and selected_fast work with lists of integer spans
and lengths. They take numerical incidence bounds as hypotheses. For instance the former
assumes a common integer lower bound R on the square roots of district areas with 4n ≤ 3kR,
valid for balanced sizes with R = ⌊r ⌋ for sufficiently large r. It certifies a fast length of at
least kR/8 under length budget mkR with speed threshold 1/(8m). The plane geometry, the
estimates on sums over walks and the limiting arguments are proved here on paper. The
computations are independent checks of finite cases.

References
[1] D. DeFord. Problem 5.3, question 29, in Mathematical foundations of sampling connected
balanced graph partitions. American Institute of Mathematics, workshop of June 2025, list
updated May 2026.
[2] M. Bousquet Mélou, A. J. Guttmann and I. Jensen. Self avoiding walks crossing a square. J.
Phys. A 38 (2005), 9159 to 9181.
[3] H. Duminil Copin and A. Hammond. Self avoiding walk is subballistic. Comm. Math. Phys.
324 (2013), 401 to 423.
[4] A. J. Guttmann and I. Jensen. The gerrymander sequence, or A348456. arXiv 2211.14482,
version 2 (2022).
[5] T. Hutchcroft. The Hammersley and Welsh bound for self avoiding walk revisited. Electron.
Commun. Probab. (2018), Theorem 1.2.
[6] N. Madras. Critical behaviour of self avoiding walks that cross a square. J. Phys. A 28 (1995),
1535 to 1547.
[7] E. Najt, D. DeFord and J. Solomon. Empirical sampling of connected graph partitions for
redistricting. Phys. Rev. E 104 (2021), 064130.

14
