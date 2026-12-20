# Sharp distortion for sparse matching on grids

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/](https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/ARR-2026-5VJTPV2X7E8RT8GV-v1.pdf](https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/ARR-2026-5VJTPV2X7E8RT8GV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5VJTPV2X7E8RT8GV` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave92
- **AIRR-RATING-1.4 Screening:** 7.83/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265vjtpv2x7e8rt8gv.v1](https://n2t.net/ark:/77985/a1arr20265vjtpv2x7e8rt8gv.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp distortion for sparse matching on grids. AIRR.SCIENCE, ARR-2026-5VJTPV2X7E8RT8GV (v1). https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/

```bibtex
@article{arr_2026_5vjtpv2x7e8rt8gv,
  author  = {Lluis Eriksson},
  title   = {{Sharp distortion for sparse matching on grids}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5VJTPV2X7E8RT8GV (v1)},
  url     = {https://airr.science/papers/ARR-2026-5VJTPV2X7E8RT8GV/},
}
```

## Abstract

How much does one lose by representing optimal matching costs as distances in L_1? On a grid with at least two axes, write m for the smaller of the number of occupied sites and the number of vacant sites. Put h= (2+m). For the taxicab metric the answer is of order h. For the Euclidean metric it is of order \h, h (2)\, where is the side length. The constants are universal. We encode changes of conditional means with multiplicities. In the Euclidean case a random probability vector with bounded expected entropy lets us charge the cost over many scales to one information budget. For the lower bound we transfer a grid inequality for signed measures to sets of distinct points by averaging over random orders in auxiliary coordinates.

## Full Text

AIRR.SCIENCE · ARR-2026-5VJTPV2X7E8RT8GV v1 [Mathematics] 19 Dec 2026

Sharp distortion for sparse matching on grids
Lluis Eriksson
Abstract
How much does one lose by representing optimal matching costs as distances in L1 ? On
a grid with at least two axes, write m for the smaller of the number of occupied sites and the
number of vacant sites. Put h = log(2 + m). For
p the taxicab metric the answer is of order h.
For the Euclidean metric it is of order min{h, h log(2∆)}, where ∆ is the side length. The
constants are universal. We encode changes of conditional means with multiplicities. In the
Euclidean case a random probability vector with bounded expected entropy lets us charge
the cost over many scales to one information budget. For the lower bound we transfer a grid
inequality for signed measures to sets of distinct points by averaging over random orders in
auxiliary coordinates.

1 The matching metric
Write [a] = {1, . . . , a} and X = [∆]d . For 1 ≤ s ≤ |X| let Yp consist of the uniform probability
measures on subsets of size s, with transportation distance W1 for the ground norm ℓp . We
work with sW1 , the minimum sum of distances in a bijection. We use natural logarithms. The
distortion c1 is the infimum of ratios of upper to lower Lipschitz constants into L1 , with value
one on a singleton.
Theorem 1. Let m = min{s, ∆d − s} and h = log(2 + m). For d ≥ 2,
c1 (Y1 ) ≍ h,

c1 (Y2 ) ≍ min{h,

q

h log(2∆)}.

All comparison constants are absolute. For d = 1 both distortions equal one.
This answers Waingarten’s AIM Problem 6.2 [1]. In particular the optimal bound in terms of
s alone has order log(2 + s) for either norm. The Euclidean cube of side two has a different law
from the plane. For√example, when half the sites are occupied, the two answers on that cube
are√of orders d and d respectively. For arbitrary side and half occupancy the Euclidean order
is d log ∆.
For a signed measure of total mass zero let ∥ · ∥TC,p denote the least cost of moving its
positive part to its negative part. Cancellation of common mass follows by shortcutting paths,
and integrality for integer masses follows by splitting into unit atoms and using the doubly
stochastic matrix theorem. Thus complements preserve matching costs, and common sites can
be added freely. This explains the appearance of m. On the line, matching in increasing order
is optimal by uncrossing.

2 What has to be represented
Andoni, Indyk and Krauthgamer [2] obtain an upper bound of order log(2s) log(2d∆) for the
first metric. Chen, Jayaram, Levi and Waingarten [3, 4] analyze a random hierarchy using
distances to centers of mass in the union of the two inputs. Their analysis motivates our use of
centers. An embedding needs to assign coordinates to each input separately. Even an accurate
estimate of each pairwise cost by a procedure that sees both sets leaves this requirement open.
Gartland and Ostrovskii [5, Theorems 1.1 and 5.2] prove the sharp logarithmic lower bound
for full planar grids and for uniform subsets in the plane. We use their work, including the
discretization approach of Giladi, Naor and Schechtman [7]. Thus the upper bound here also


Lluis Eriksson

Sparse matching on grids

gives the matching order for the planar question of Indyk discussed in [5]. For arbitrary finite
planar configurations one can approximate by a scaled grid and pass to the closed cone of
cut metrics. For the whole plane one can first take a countable dense family, realize all finite
restrictions with the same bounds and use compactness as explained below.
The grid theorem of Gartland, Ostrovskii, Rabani and Young [6] applies to unrestricted
masses. A lower bound on that space need not survive restriction to sets. We use their random
measures and scalar inequality, together with a transfer proved in Section 5. The quotient
construction of Khot and Naor [8] suffices on binary cubes. Section 6 accounts for the side
length and the available number of coordinates in all regimes.
2.1 Coordinates on a tree
An input is a list of s vectors, up to permutation, with repetitions allowed. A common rooted
tree sends each possible vector to a probability distribution on leaves. Each leaf identifies the
vector. At a node C let aC be the mass arriving there from the list, each entry starting with
mass one, and let uC be its weighted mean. Values on empty nodes can be taken to be zero.
Use the root coordinate suroot and on the edge from P to C use the function
t 7−→ 10<t≤aC (uC − uP ),

t ∈ R+ .

(1)

We take sums and integrals of norms. For random trees we integrate over the common seed as
well. A second input has data bC , vC . For increments U, V the distance on an edge is exactly
min(a, b)∥U − V ∥ + (a − b)+ ∥U ∥ + (b − a)+ ∥V ∥.

(2)

Both ground norms are L1 norms, using a normalized Gaussian linear functional for the
Euclidean norm.
There is a reason to keep the interval in (1). On the line compare the lists (−2, 1, 1) and
(−1, −1, 2), first splitting by sign and then by position. Both root means are zero. On the
two sign edges the integrals of the increments are −2 and 2 for both lists, and all subsequent
increments vanish. The functions themselves have distance two on each sign edge, recovering
the exact matching cost four.
Lemma 2. There is a coupling of the leaf masses with mass min(aC , bC ) paired inside each C.
Consequently the sum of the distances above dominates the matching cost.
Proof. Pair as much as possible at leaves, then pair remaining opposite masses inside each
parent, proceeding toward the root. Only one sign exits any subtree. For each pair, the
difference between the two leaf values is the difference of the root means plus the successive
differences of increments. The sum of the triangle inequalities gives exactly (2) on each edge.
Projecting the pairs to the input gives a transport plan.
Trees with finitely many distinct input sites and almost surely finite separation time can be
stopped at separation. Empty coordinates and increments on subsequent unary paths contribute
zero.
For clarity, the compactness assertion above needs only the following argument. For a
countable enumeration starting at a base point, use cut indicators vanishing there. Encode finite
embeddings by measures on the compact binary sequence space with unused bits zero. On cuts
whose first one is at position i, the masses are bounded by a constant times the distance of point
i to the base point. Extract weak limits on these compact pieces by a diagonal subsequence.
Each pair tests finitely many pieces by continuous functions. Sum the measures and extend the
embedding by continuity.
2


Lluis Eriksson

Sparse matching on grids

3 A logarithmic bound for all finite subsets of L1
Theorem 3. For lists of s points in any fixed finite subset of L1 , the matching metric admits
an L1 embedding of distortion at most 1 + 100 log s.
Proof. Write the ground distances as nonnegative combinations of cut metrics by integrating
level sets. Use the resulting weighted bit vectors as points in ℓ1 , and denote the sum of the
weights by L > 0. Draw independent cuts with probabilities proportional to their weights. The
probability that a cut separates x, y is δ/L for δ = ∥x − y∥1 . Prefixes of the bit observations
give partitions. Starting at length zero, retain lengths ni = ⌊2i U ⌋, i ≥ 0, with a common
independent U uniform on [1, 2). Distinct points eventually separate. Apply (1).
It suffices by an optimal bijection and the triangle inequality to replace one point x by y.
For the list containing x let Mj count the entries agreeing with x through j cuts, and Dj be
their average distance from x. These quantities use every prefix. Conditioning on the first j
cuts gives
∑
E[1 − Mj+1 /Mj | prefix] = Dj /L,
EDj ≤ L log s.
j≥0

Indeed 1 − z ≤ − log z and Mj ≥ 1. The same estimate holds in any sublist containing the
marked point.
Consider consecutive retained lengths l, n. While x, y agree through n, the cost of changing
the coordinates on this transition equals 2δ(1 − Mn /Ml ). The path child contributes half and
the siblings the other half, by subtracting the change of the parent mean. The sum is at most
2δ log s. If the two points have separated, compare both lists with the common list after deletion.
For the x list the deletion cost on this transition is at most
2(Dl + Dn ).

(3)

Indeed, on each of the parent and path child the change in mean times the remaining mass
equals the distance of x to the original mean when the remaining mass is positive. The lost
unit slot costs at most Dl + Dn . This argument includes a child that disappears.
To estimate (3) on the separation event, sum over all possible separating draws among the
first n. For j = l or n, if the specified draw occurs after j, the contribution is (δ/L)EDj .
Otherwise, fixing its cut leaves j − 1 ordinary draws on the sublist on the x side of that cut.
Let fj = EDj and let gj be the corresponding expectation on this sublist averaged over a
separating cut. Assume δ > 0. Both sequences have sum at most L log s. With g−1 = 0 the
cost in expectation for fixed lengths is at most
(2δ/L)n(fl + gl−1 + fn + gn−1 ).
For a nonnegative sequence a, uniformity on each dyadic block gives i E[ni ani ] ≤ 2 j aj .
Also n ≤ 3l for l > 0, and the first transition has n = 1. Thus the last display sums to at most
32δ log s for each list. Add the common path cost and δ at the root. Lemma 2 gives the other
direction.
∑

∑

4 Euclidean grids and random observations
We now use fractional masses in (1). At each scale we want a noisy measurement with two
properties. It should distinguish distant vectors, and moving a point slightly should vary its
distribution smoothly. There is a third requirement. Given the public randomness, a single
point should have little remaining uncertainty about its label. This last property will let us
sum squared radii over the scales.
3


Lluis Eriksson

Sparse matching on grids

Lemma 4. Let q be a positive probability vector on a finite alphabet. There is a random
probability vector Q given by a common smooth rule in q, with
EQ = q,

E

∑

Qa log(1/Qa ) ≤ C,

a

E

∑

Q̇2a /Qa ≤ 4

a

∑

q̇a2 /qa .

a

The dots refer
to any differentiable path. For two inputs, the expected affinity E
∑ p
at most a qa qa′ .

Qa Q′a is

∑ p
a

√

Proof. Take independent positive Za with Laplace transform e− t , and put Va = qa2 Za , S = Va ,
√
Qa = Va /S. The density of Z is e−1/(4z) /(2 πz 3/2 ) on the positive axis, as follows
by the
√
√
−tS
−
t
Gaussian integral. Then S has the same law as Z. Integrating EVa e
= qa e
/(2 t) over
t > 0 proves the first assertion.
∑
For 1/2 < α < 1, the gamma integral for S −α gives a uniform bound on a EQαa . Indeed the
density of Va is at most Cqa z −3/2 , so for qa ≤ 1/2,
∑

√

E[Vaα e−tS ] ≤ Cα qa t1/2−α e− t/2 .
Multiplication by tα−1 gives an integrable majorant after summation. There is at most one
larger atom, with Qαa ≤ 1. Take α = 3/4 and use u log(1/u) ≤ Cuα . Finally Q̇a /Qa is twice
q̇a /qa centered under Q. Dropping the squared mean and using EQ = q proves the derivative
bound. Cauchy and Schwarz give the affinity assertion.
4.1 The hierarchy
√
Assume ∆ ≥ 2. The radii r decrease by factors of two from R = 2J ∆ ≥ ∆ d to the last radius
in (1/2, 1]. Take J minimal. Use a fresh independent seed at each level, common to all nodes of
that level. For x ∈ [1, ∆]d a trial at coordinate j is a bit with success probability 1/4 + xj /(2∆).
Set pr = min{1, ∆2 /r2 }.
• For r > ∆ retain coordinates independently with probability pr in a public mask and take
one trial on each retained coordinate.
• For r ≤ ∆ use (∆/r)2 independent trials on each coordinate. The mask is full.
Apply Lemma 4 to the joint product law of these bits conditional on the mask. Call the resulting
transition probabilities Qr (· | x). Append one final deterministic level disclosing x itself, with
radius 1/2 for accounting purposes. Only the original grid points need this last level. For fixed
seeds the probability of a prefix is the product of the transitions. The tree and all coordinates
are common to every input.
Two bounds for a random level will be useful. For some absolute c > 0,
E

∑q

Qr (a | x)Qr (a | z) ≤ exp(−c∥x − z∥22 /r2 ).

(4)

a

For a bit the deficit of affinity is half the sum of the squared differences of square roots, at least
c(xj −zj )2 /∆2 . Multiply the factors and average the mask, using Lemma 4. Along x(t) = x+tw,
write Ir for the conditional second moment of ∂t log Qr (a | x(t)) under the indicated transition,
at fixed seed. With δ = ∥w∥2 , independence of the original bits and the derivative bound give
EIr ≲ δ 2 /r2 ,

E[Ir | Ar ] ≲ ∥wAr ∥22 /∆2

(r > ∆),

(5)

where Ar is the public mask. In fact each original score has mean zero and second moment at
most Cwj2 /∆2 .
4


Lluis Eriksson

Sparse matching on grids

4.2 Which norm to use on an edge
For 0 < p ≤ 1 write

Np (v) = p−1/2 E∥vA ∥2 ,

using an independent Bernoulli mask of rate p. This norm is realized by an L1 map. We have
√
Np (v) ≤ min{∥v∥2 , p∥v∥1 },

√
∥v∥2 − Np (v) ≤ ∥v∥∞ / p.

(6)

The first assertions follow by the second moment and the triangle inequality. For the last,
∥vA ∥22 /p has mean ∥v∥22 and variance at most ∥v∥2∞ ∥v∥22 /p. Divide the mean absolute deviation
by ∥v∥2 if positive.
Use the Euclidean norm at the root and on the final level. At radius r use Npr on (1). Also
include the scalar coordinate raC at every nonroot node, including the final level. Denote the
resulting integrated distance by F . The separate norm masks have already been integrated in
Np .
Lemma 5. The matching cost is at most CF .
Proof. Use the coupling of Lemma 2. Measure the difference of the two current means along
each pair in the current norm. At a transition, the triangle inequality charges the increments
exactly as in (2). We must also pay for any increase of norm on the parent difference v. There
is none at the first or final step, or if both norms are Euclidean. Otherwise the child rate is
p = pr and the parent rate p/4. Pairs in different parents cost at most 2r each by (6), covered
∑
by the parent mass coordinates since the total mass of such pairs is 12 P |aP − bP |.
For pairs in the same parent take Jv to index the largest 1/p absolute coordinates of v, or all
if fewer. By splitting off these coordinates in (6),
√ ∑
Np (v) − Np/4 (v) ≤ 3 p
|vj |.

(7)

j∈Jv

Indeed on the remaining vector the maximum is at most p times that sum, and dropping
coordinates can only reduce the parent norm. Condition on all past seeds and let mP =
min(aP , bP ) > 0. With probability at least p/4 coordinate j is the only one of Jv sampled. This
includes p = 1, when the transition in question has r = ∆. On this event the expected child
distribution, averaged over the fresh stable variables and projected onto that bit, has success
mass aP (1/4 + uP,j /(2∆)) for the first input. There is an identical formula for the second.
Hence
|
[
]
mP |vj |/(2∆) ≤ E

∑

|
|
|

|aC − bC | | j alone in Jv + |aP − bP |.

C⊂P

Here and below C ⊂ P in a transition means an immediate child. Sum after weighting by the
√
event probabilities. They are disjoint, and rp = ∆ p. Thus the total charge in (7) on the
matched part of P is covered in expectation by a constant times the mass coordinates at the two
levels. Summing the transitions gives the claim since the final means identify the endpoints.
4.3 A budget for the radii
Fix a marked entry x of a list, possibly at an intermediate position in the real box. Draw a
path according to this entry. Expectations below include seeds and observations. At a prefix of
radius r, let wr (z) be the posterior weights on the list indices z with uniform prior, and set
Dr =

∑

wr (z)∥z − x∥2 ,

Br =

z

∑
z

5

wr (z)∥z − x∥22 .


Lluis Eriksson

Sparse matching on grids

At the root use the uniform weights, Broot ≤ R2 . Write H = log(2s). For any consecutive
interval I of random levels,
∑

EBr /r2 ≲ H + |I|,

E[Br | Aj ] ≲ r2 H

(8)

r∈I

for any one fixed mask at any random level j.
For the first assertion condition on the past, with previous weights w0 . Write qz = Qr (a | z)
∑
for the observed
symbol and Z = z w0 (z)qz /qx . By (4) the conditional expectation of
p
∑
2 2
z w0 (z) qz /qx exp(c∥z − x∥2 /r ) is at most one. The logarithm of this sum, by Jensen under
wr , is at least
log Z + 21

∑

wr (z) log(qx /qz ) + cBr /r2 ≥ log Z + 12 log qx + cBr /r2 .

z

Now − log Z = log wr (x)−log w0 (x) uses the marked index. These terms telescope in expectation
and the sum is at most log s since expected log posterior of the marked entry is nondecreasing
by EZ = 1. The entropy term is bounded by Lemma 4. For the second assertion, wr (z) is
bounded by both one and the prefix likelihood ratio to x, hence also by its square root. Even
conditioning on one mask we can use at least one of the last two independent affinity bounds,
with the other factor at most one. At the first level the diameter suffices. Thus the expected
posterior mass at distances above t is at most min(1, s exp(−ct2 /(4r2 ))). Integrating in t2 proves
(8). This conditional estimate allows one unusually sparse mask to be fixed without losing a
dimension factor.
4.4 The cost of replacing one entry
Proposition 6. If log(2∆) ≤ H, then F is bounded above by a constant times
times the matching cost.

H log(2∆)

p

Proof. Move a single point along x(t) = x + tw with endpoints in the grid and δ = ∥w∥2 ≥ 1.
For a random level of radius r ≥ δ use the length of this path in the coordinates at that level.
Let Sr be the sum of the scores from the root to this observation, with Sroot = 0. At node C
let βC be the prefix probability for the moving entry. Then
ȧC = βC Sr ,

aC u̇C = βC w + ȧC (x(t) − uC ).

For fixed seeds all masses at these nodes are smooth and positive. The distance due to the
varying endpoint of the interval in (1) is bounded in length by integrating |ȧC |Npr (uC − uP ).
This follows also by bounding a partition sum via (2) and refining. On common slots the
velocity costs aC Npr (u̇C − u̇P ). Write r− for the parent. After summing and including the
scalar coordinates, the cost per unit time is bounded by
2Npr (w) + CE [(|Sr | + |Sr− |)(r + Dr + Dr− )] .

(9)

Indeed C⊂P |βC − aC βP /aP | ≤ 2βP , and ∥x(t) − uC ∥2 ≤ Dr . These bounds apply before
integration over t, with constants uniform in the intermediate position. All level sums are finite.
The bounds below justify integrability by Tonelli applied to the nonnegative estimates.
On δ ≤ r ≤ ∆δ there are O(log(2∆)) levels. By the zero conditional means and (5),
ESr2 ≲ δ 2 /r2 . Apply the inequality of Cauchy and Schwarz first in probability and then over
2
levels
p in (9), using Dr ≤ Br and (8) also on the shifted interval of parents. The sum is
O(δ H log(2∆)).
∑

6


Lluis Eriksson

Sparse matching on grids

At r > ∆δ use ∥w∥1 ≤ δ 2 by integrality of the displacement. Bound each prefix score by the
sum of absolute scores from radii j ≥ r. Condition on the single mask Aj for each such term.
By (5) and (8), its contribution inside the expectation in (9) is at most
√
√
Cr H E∥wAj ∥2 /∆ ≤ Cr H ∆δ 2 /j 2 .
√
Summing first in j, then over these r, costs O(δ H). The norm term costs O(δ) by (6).
At finer levels r < δ compare the endpoints via deletion. For fractional masses the proof of (3)
applies with the lost mass βC on each edge. Explicitly, the change in mean times the remaining
mass is bounded by βC Dr at a child, and likewise at its parent. The erased interval costs
√ at
most βC (Dr + Dr− ). The resulting cost per endpoint is at most r + 2E(Dr + Dr− ) ≲ r H.
This includes the deterministic level with Dr = 0 and parent radius at most one. The geometric
sum and root cost complete the proof.
Together Theorem 3, Lemma 5 and Proposition 6 prove both upper bounds after taking
complements.

5 From sets to linear inequalities
To see the obstruction, suppose a site of a smaller grid needs a copies. One can give them
different auxiliary labels. Changing the multiplicities by one at two adjacent sites might then
move a label across the entire auxiliary cube. That cost would spoil the lower bound in large
dimension. We will average discrete derivatives over labels. Crucially, a derivative sampled on a
small part of a fiber can be compared with the full average using scalar cuts.
Fix k ≥ 3, L = 2n with n ≥ 64 divisible by four, V = [L]k , N = Lk . Use the following
auxiliary box and integer sizes:
b = L1/4 ,

A = [b]640k ,

K = |A| = N 160 ,

W = N 60 ,

B = N 20 ,

T = N 80 ,

H0 = N 100 ,

M = N H0 .

(10)

Let G = V × A × [2] with the ℓp metric, p = 1 or 2. Its diameter R0 is at most N 2 . The first
layer holds the selected labels. The second layer supplies padding from a fixed order.
Lemma 7. Suppose F0 maps the M element subsets of G into L1 , with distances between the
matching cost and D times that cost. There is one linear map U on RV into an L1 space
satisfying
∥U (eu − ev )∥1 ≤ 2D

(u, v grid neighbors),
(

∥U z∥1 ≥ 12 ∥z∥TC,p − CDb∥z∥1

z ∈ ZV ,

∑

(11)
)

zu = 0, ∥z∥1 ≤ N 5 .

(12)

5.1 Sampling a derivative
Consider any occupied first layer S having at most H0 labels per site and |S| < M . Pad with
the first M − |S| second layer sites and denote the value of F0 there by f (S). At u set
gu,a (S) = f (S ∪ {(u, a)}) − f (S)
for each free label a, suppressing the layer index. Here f extends to all first layer subsets of size
at most M by the same padding rule. Use ḡu for the mean over free labels. Each vector has
norm at most DR0 . Differences of two such vectors at any sites have norm at most D times the
distance of the added points, since the padding cancels. In particular
∥ḡu − ḡv ∥1 ≤ D(1 + 4R0 H0 /K)
7

(13)


Lluis Eriksson

Sparse matching on grids

for neighbors, by coupling uniform free labels identically on their common part and bounding
the remaining probability by 2H0 /K.
Lemma 8. If J is a uniform subset of h′ free labels at u, 1 ≤ h′ ≤ K − #Su , where Su denotes
the occupied fiber, then
‖
‖
(
)
q
‖1 ∑
‖
‖
‖
20
′
EJ ‖ ′
gu,a − ḡu ‖ ≲ D b + R0 H0 /K + R0 N /h .
‖
‖h
a∈J

1

Proof. Extend gu,a by zero on occupied labels. For uniform a ∈ A let a′ resample one uniform
coordinate independently. We first record an elementary estimate for any cut of density ρ in
the full box, with indicator I:
ρ log(1/ρ) ≤ C log K E|I(a) − I(a′ )|.

(14)

For ρ > 0 take a uniform point of the cut. Its entropy is log(Kρ). By the chain rule this is
at least the sum over coordinates of their entropies conditional on all other coordinates. On
a line of cut density t the conditional entropy is log(bt), and the line is sampled with density
t/ρ relative to the uniform line law. Rearrangement bounds the left side by the sum of line
averages of t log(1/t). Since positive t is at least 1/b, this is at most C log b times the sum of
averages of 2t(1 − t), proving (14).
Work on one real coordinate of g. Subtract a median over the free labels, and integrate its
positive and negative threshold cuts, using the same thresholds on the full box. Each chosen
side has free density
α ≤ 1/2. For the empirical density on J, its mean absolute error is at
p
′ ) by the variance for sampling without replacement. If α ≥ N −20 this is at
most min(2α,
α/h
p
most α N 20 /h′ . Integrated over thresholds and coordinates, the factor α costs at most DR0
by median minimality against zero.
Otherwise the full density is at most N −20 + H0 /K ≤ N −19 and at least α/2. By (14) the
error is bounded by a universal multiple of the cut crossing probability. Integrating recovers
at most a constant times E∥gu,a − gu,a′ ∥1 . This is at most D(b + 2R0 H0 /K) since a single
resampling moves by at most b and each endpoint is occupied with probability at most H0 /K.
All threshold integrations take place in the given L1 representation, using Fubini. In particular
we take the scalar median separately at each coordinate.
5.2 A common background for the differences
For every u independently take a uniform permutation πu of its labels. Split the ranks into
consecutive blocks of W . For an integer count vector a with 0 ≤ au ≤ H0 select all full blocks
below the count, then a uniform subset of the next block to fill the count. These choices
are independent over sites. Let fπ (a) be the conditional average of f (S) with the indicated
padding, also using the same definition at total size M with no padding. For au < H0 write
∂u fπ (a) = fπ (a + eu ) − fπ (a). Couple the two selections by adding one uniform unused label of
the current block. At a block boundary start a fresh block. This gives
∂u fπ (a) = ES|π,a

1 ∑
gu,j (S),
hu j∈J

hu = W − (au mod W ).

(15)

u

Here Ju is the unused part of the block. When the permutations are also random, conditional
on S, a, the set Ju is uniform among hu element subsets of the free labels by permutation
symmetry. Importantly gu,j (S) then depends on S, j alone.
Use the output space integrating over a uniform on {0, . . . , H0 − 1}V , over the permutations,
and over the conditional selections S. Define
Uz =

∑
u

8

zu ḡu (S).


Lluis Eriksson

Sparse matching on grids

The probability law here is independent of the direction to be tested. Equation (13) proves
−1/2
(11). From Lemma 8, (15), and Ehu
≤ 2W −1/2 , we have
‖
‖
‖∑
‖
‖
‖
Ea,π ‖ zu ∂u fπ (a)‖ ≤ ∥U z∥1 + CDb∥z∥1 .
‖ u
‖

(16)

1

The same conditional selection serves all the differences. Taking the norm before averaging over
the background keeps this estimate in the required direction.
5.3 Recovering long displacements
Here are details connecting the discrete differences to the original distances. Smooth fπ by
averaging fπ (a + q) over independent uniform integer shifts 0 ≤ qu < B to obtain fπ∗ (a). Put
l = ∥z∥1 with 0 < l ≤ N 5 , and take a starting vector a with coordinates between 2T N 5 and
H0 − 2T N 5 − 1. All shifts used below stay within the box. At a point a′ = a + iz, 0 ≤ i < T ,
expand a step z along l signed coordinate moves. Each forward difference is evaluated at a
translate of a′ + q by a vector of ℓ1 norm at most l, including the shift for a negative move. The
variation distance from the original shift law is at most l/B, by overlap of the boxes. Since
every difference has norm at most DR0 ,
‖
‖∑

‖
∥fπ∗ (a′ + z) − fπ∗ (a′ )∥1 ≤ Eq ‖
‖

u

‖
‖
‖
zu ∂u fπ (a + q)‖ + 2DR0 l2 /B.
‖
′

(17)

1

At either endpoint v = a, a + T z, compare the smoothed value with the actual subset using the
first vu ranks at each site. At fixed counts at most N W swaps are needed inside partial blocks.
Varying counts by the shift requires at most N B further swaps with the padding, using first
∑
ranks. Thus the error at each endpoint is at most DR0 N (W + B). As zu = 0, the actual
endpoints have identical padding. After cancellation and projection onto V their distance is at
least T ∥z∥TC,p .
Sum (17), divide by T , and average over uniform allowed starts and permutations. Each
translated start, even with fixed i, q, has density at most (1 − 4T N 5 /H0 )−N ≤ 2 relative to the
full box. Thus
‖
‖
‖∑
‖
(
)
‖
‖
∥z∥TC,p ≤ 2Ea,π ‖ zu ∂u fπ (a)‖ + 2DR0 l2 /B + N (W + B)/T .
‖
‖
u

1

Indeed 4T N 6 /H0 ≤ 1/2 bounds the excluded fraction of starts by a union bound. Moreover
R0 l/B ≤ N −13 and R0 N (W + B)/T ≤ 2N −17 . Thus the last term is at most CDl. Together

with (16) this proves Lemma 7, including the trivial case z = 0.

6 The lower bounds
6.1 Many coordinates and a growing side
We state precisely the input from [6, Section 2, Theorems 3.2 and 4.1], using version two and
interchanging the letters for dimension and scale. At scale 24 ≤ j ≤ n, split V into cubes of
side L/2j . On each cube independently choose XQ = ±1 with probability η/2 each and zero
otherwise, where η = 2−4k . For v ∈ Q put
µj (v) = 2j XQ /(N η),

νj (v) = µj (v) − µj (V )/N.

For every scalar f on V their results give
E∥νj ∥TC,1 ≥ ckL,

n
∑
j=24

|
|
|∑
|
|
|
E | f (v)νj (v)| ≤ CL Euv∈E(V ) |f (u) − f (v)|,
| v
|
9

(18)


Lluis Eriksson

Sparse matching on grids

where the edge is uniform. In the second inequality we dropped nonnegative terms at lower
scales. Note that E∥νj ∥1 ≤ 2j+1 , and N 2 νj has integer coordinates with ℓ1 norm at most
2N 2 L24k ≤ N 5 .
Apply (12) to these integer directions, divide by N 2 and use ∥ · ∥TC,p ≥ k 1/p−1 ∥ · ∥TC,1 . On
summing only through n/2, the scalar inequality integrated on U and (11) give
c(n/2 − 23)k 1/p L ≤

n/2
∑

√
E∥U νj ∥1 + CDb L ≤ C ′ DL.

j=24

As b = L1/4 , this forces D ≳ k 1/p log L. Using only the first half of the scales absorbs the loss
from the label fibers.
6.2 Two boundary regimes
We record the sizes needed from the plane and the binary cube.
Plane. For every sufficiently large integer a, one can use subsets of size a12 in a square of side
a15 to force distortion ≳ log a for both metrics. We include the finite grid bookkeeping in the
argument of [5, Theorem 5.2]. On [a]2 with grid distance take a maximal a−6 separated net in
the unit ball of the transportation norm. By [7, Corollary 1.3, preprint] and [5, Theorem 1.1] it
has distortion ≳ log a, since the dimension is a2 − 1 and the admissible mesh for a fixed factor
is at least a constant times (a2 − 1)−5/2 . Add the signed measures divided by a2 to the uniform
probability. Each negative coordinate before division has magnitude at most one. Distances
are scaled by a−2 . Round the masses to multiples of a−12 , preserving their sum by rounding
the appropriate number up. The cost error at each endpoint is at most 2a−9 , compared with
separation a−8 .
For each grid site use a horizontal row of a12 consecutive sites, spacing row origins by 4a12
in both directions. Use initial segments for counts. Common units cancel. Each remaining
intersite distance is within fixed factors of the scaled grid distance for either norm. The resulting
square fits the asserted side. In particular with available side ∆ and capacity m this gives
≳ min{log(2∆), h} by taking the integer part of min(∆1/15 , m1/12 ) when sufficiently large.
Unused points can be padded outside the construction since its square can be taken of side at
most ∆/2 by a constant reduction in a.
Binary cube. For all sufficiently large q the cube of dimension q contains a family of sets of
size 2⌊q/2⌋ with distortion at least cq 1/p . Here is the quotient argument of [8]. Choose a binary
linear subspace C of dimension ⌊q/2⌋ whose orthogonal space has no nonzero vector of weight
below cq. For small fixed c > 0 the ball of that radius has at most 2q/3 vectors by the binomial
bound. A random subspace works by a union bound. Use whole cosets as the sets. Translation
by a shortest representative gives matching cost per point equal to the minimum Hamming
weight in the difference coset raised to 1/p. A random difference has weight distance at least cq
with probability at least half, again by the ball bound. For a cut constant on cosets, its Walsh
expansion is supported on C ⊥ . The probability of crossing on a random coordinate flip is four
times the sum of squared coefficients weighted by relative Hamming weight, whereas on two
independent points it is twice the nonconstant squared mass. Integration over cuts gives the
claimed distortion since coordinate flips cost at most one per point. We may take q ≤ d − 1 so
at least half the ambient sites are available for padding.

10


Lluis Eriksson

Sparse matching on grids

6.3 Fitting the parameters
Assume 1 ≤ m ≤ ∆d /2 and d ≥ 2. The cases of bounded m are immediate. For ∆ < 268 choose
q = min(d − 1, ⌊log2 m⌋) in the binary construction. Here log2 m ≤ 68d, so q ≳ h when m is
large. The binary lower bound yields the required orders, since then log(2∆) is bounded above
and below by positive constants.
For ∆ ≥ 268 take n the largest multiple of four with 2n ≤ ∆. If log m ≤ 104 log ∆ the planar
estimate suffices. Otherwise put
⌋
⌊
log m
.
k=
1000 log ∆
Then 641k + 1 ≤ d − 1, N 101 ≤ m and G fits in the ambient grid while leaving half the
sites free. Add m − M common sites and apply Lemma 7 and (18). The result is of order
(log m)1/p (log ∆)1−1/p . Taking complements if needed completes the proof of Theorem 1.

7 Scope and checks
The bounds concern distortion up to universal factors. The construction uses a common
probability space of coordinates and makes no assertion about storage or the time needed
to evaluate them. The accompanying rational computations check (finite
trees, masked
56)
measurements and the averaging over unused labels. For instance, for all 2 pairs of triples on
the binary cube in three dimensions and all six coordinate orders, using one coordinate at each
step, the largest ratio of the distance in (1) including the root to optimal matching cost is nine.
The ratio is one in 72 of the 9240 comparisons. These are individual trees.
The Lean file proves the scalar inequality underlying Lemma 2 for integer increments and
unit rows, given the path identities and the common mass condition. It also checks finite sum,
variance and translation identities. The coupling construction, analytic estimates and passage
to the asymptotic orders are proved in the text.

References
[1] E. Waingarten. Problem 6.2 in Metric embeddings, American Institute of Mathematics,
workshop of July 2025.
[2] A. Andoni, P. Indyk and R. Krauthgamer. Earth mover distance over high dimensional
spaces. SODA, 2008.
[3] X. Chen, R. Jayaram, A. Levi and E. Waingarten. An improved analysis of the quadtree
for high dimensional EMD. Manuscript, 2020.
[4] X. Chen, R. Jayaram, A. Levi and E. Waingarten. New streaming algorithms for high
dimensional EMD and MST. arXiv 2111.03528.
[5] C. Gartland and M. Ostrovskii. Lower estimates for L1 distortion of transportation cost
spaces. arXiv 2602.14852, version 1.
[6] C. Gartland, M. Ostrovskii, Y. Rabani and R. Young. L1 distortion of earth mover distances
and transportation cost spaces on high dimensional grids. arXiv 2602.19434, version 2.
[7] O. Giladi, A. Naor and G. Schechtman. Bourgain’s discretization theorem. arXiv 1110.5368.
[8] S. Khot and A. Naor. Nonembeddability theorems via Fourier analysis. arXiv math/0510547.

11
