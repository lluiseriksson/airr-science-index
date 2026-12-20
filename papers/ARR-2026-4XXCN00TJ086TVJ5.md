# Sign bias and balanced cuts on random regular graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/](https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/ARR-2026-4XXCN00TJ086TVJ5-v1.pdf](https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/ARR-2026-4XXCN00TJ086TVJ5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4XXCN00TJ086TVJ5` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave167
- **AIRR-RATING-1.4 Screening:** 8.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264xxcn00tj086tvj5.v1](https://n2t.net/ark:/77985/a1arr20264xxcn00tj086tvj5.v1)

## How to Cite

> Lluis Eriksson (2026). Sign bias and balanced cuts on random regular graphs. AIRR.SCIENCE, ARR-2026-4XXCN00TJ086TVJ5 (v1). https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/

```bibtex
@article{arr_2026_4xxcn00tj086tvj5,
  author  = {Lluis Eriksson},
  title   = {{Sign bias and balanced cuts on random regular graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4XXCN00TJ086TVJ5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4XXCN00TJ086TVJ5/},
}
```

## Abstract

10pt sea 10pt Assign independent signs of mean a to the edges of a uniform regular graph of degree d. Does the best balanced spin assignment satisfy the same fraction of edges for every a? Zdeborov\'a and Boettcher predicted this in 2009. We prove it throughout \[ |a| (d 1)^ 1/2 \] for every fixed d 3. At positive temperature the limiting log partition function per vertex is also independent of bias. In both results removing balance leaves the limiting value unchanged. The interval is sharp for this joint statement on symmetric intervals. The unrestricted pressure separates from the balanced one outside it at a suitable temperature on the positive side. For the entire range of biases we prove an ordering. In particular the sum of the maximum cut and minimum bisection is at most the number of edges up to a sublinear error. The reverse bound remains open. We also find the exact temperature range in which the balanced pressure equals its annealed value for every bias. At the ferromagnetic endpoint the strict inequality above reconstruction answers a conjecture of Gheissari, Perkins and Yap. The proof tests a proposed partition on edges that were hidden when the partition was estimated. sea Two uses of reconstruction A random change of spin coordinates hides the bias up to the tree threshold. A separate experiment tilts the graph law by the balanced partition function. In this experiment exhaustive guessing of a small fixed density of spins suffices to expose a strict pressure loss above the threshold. The two experiments have different planted laws.

## Full Text

AIRR.SCIENCE · ARR-2026-4XXCN00TJ086TVJ5 v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

RANDOM GRAPHS

Sign bias and balanced cuts on
random regular graphs
Lluis Eriksson
Assign independent signs of mean a to the edges of a uniform regular graph of degree
d. Does the best balanced spin assignment satisfy the same fraction of edges for every
a? Zdeborová and Boettcher predicted this in 2009. We prove it throughout
|a| ≤ (d − 1)−1/2
for every fixed d ≥ 3. At positive temperature the limiting log partition function
per vertex is also independent of bias. In both results removing balance leaves the
limiting value unchanged. The interval is sharp for this joint statement on symmetric
intervals. The unrestricted pressure separates from the balanced one outside it at a
suitable temperature on the positive side.
For the entire range of biases we prove an ordering. In particular the sum of the
maximum cut and minimum bisection is at most the number of edges up to a sublinear
error. The reverse bound remains open.
We also find the exact temperature range in which the balanced pressure equals its
annealed value for every bias. At the ferromagnetic endpoint the strict inequality
above reconstruction answers a conjecture of Gheissari, Perkins and Yap. The proof
tests a proposed partition on edges that were hidden when the partition was estimated.
Two uses of reconstruction
A random change of spin coordinates hides the bias up to the tree threshold. A
separate experiment tilts the graph law by the balanced partition function. In this
experiment exhaustive guessing of a small fixed density of spins suffices to expose a
strict pressure loss above the threshold. The two experiments have different planted
laws.


Lluis Eriksson

Sign bias and balanced cuts

1 The conjecture and the conclusions
Let G be uniform simple on n labelled vertices of degree d, with n even and d ≥ 3
√
fixed. Put m = nd/2, b = d − 1 and c = 1/ b. With independent signs Je of mean
a ∈ [−1, 1] set
HJ (x) =

X

Juv xu xv ,

B = {x ∈ U :

X

xi = 0},

U = {±1}n .

i

uv∈E

For S = B, U write ZS =
PnS (a, β) = n−1 E log ZS ,

P

x∈S exp(βHJ (x)) and

FnS (a, β) = PnS (a, β)/β,

FnS (a, ∞) = n−1 E max HJ (x).
x∈S

Here β > 0 for F , and logs are natural. Each satisfied edge has Juv xu xv = 1. Thus
the best satisfied count is (m + max HJ )/2.
Theorem 1 (Bias). For each 0 < β ≤ ∞ there is fd (β) such that
lim FnB (a, β) = n→∞
lim FnU (a, β) = fd (β)

n→∞

(|a| ≤ c).

For c < a < 1, at β = arctanh a we have lim inf n (PnU − PnB ) > 0. For a = 1 the same
separation holds at any β > arctanh c, by comparison with a = tanh β in Theorem 2.
Theorem 2 (Order). For either constraint and a1 ≤ a2 ,
FnS (a1 , β) ≤ FnS (a2 , β) + Od (n−1/2 ).
For a ≤ 0 the two values have a common limit at that a. Consequently
MaxCut(G) + MinBis(G) ≤ m + oP (n).
All limiting value assertions also hold in probability before taking expectations.
These results address equation (5) of [1] with a = 1 − 2ρ. By the ordering, equality in
the last display up to oP (n) would imply the full balanced conjecture by squeezing. It
is the missing direction of equation (1) of [1].

2


Lluis Eriksson

Sign bias and balanced cuts

2 Where the annealed value stops
Define A(β) = log 2 + (d/2) log cosh β. The following transition concerns the expected
log relative to the log of the mean.
Theorem 3 (Temperature). For every a and 0 ≤ β < ∞,
lim n−1 log EZB = A(β).
n

If tanh β ≤ c then PnB (a, β) → A(β). If tanh β > c then, for some η(d, β) > 0,
lim sup sup PnB (a, β) ≤ A(β) − η(d, β).
n

a

At and below the threshold the limiting expected balanced Gibbs energy per vertex is
(d/2) tanh β for every bias.
In the convention of [7], the inverse temperature is 2β and the exponent counts
equal endpoints. At a = 1 the pressure in their convention is PnB (1, β) + dβ/2. This
gives exactly their conjectured strict gap on page 4 above their βr . The derivative
assertion follows by convexity. At the threshold use the limiting values on the left
and the annealed upper bound on the right to trap the derivative between secants.
At β = 0 use the even annealed bound on both sides, changing a to −a for negative
temperatures.
Background. Huang [4] obtained convergence for hybrid bisections on one side of the
fair sign law. Aronow and Lopatto [5] proved that the largest cut costs only a sublinear
amount to balance. Dembo, Montanari and Sen [2] compared the two extremal cuts
at large degree. The pure antiferromagnetic transition is due to Coja Oghlan and
collaborators [6], and [7] established the positive endpoint below reconstruction. We
give the argument for all signs here, including an elementary second moment bound.
Mossel, Sly and Sohn [10] relate weak recovery to exponential testing for sparse block
models. Here testing must respect the degree constraint and the exact spin counts.
The additional results in Sections 13 and 16 quantify the onset of sensitivity to bias.

3


Lluis Eriksson

Sign bias and balanced cuts

3 An order from unused half edges
Initially use a uniformly random pairing of the nd labelled half edges. Loops and
repeated edges count with multiplicity. Conditioning on simplicity gives the desired
law and costs a bounded probability factor for fixed degree [8]. A change of one signed
edge by replacement changes log ZS /β or the maximum by at most two. Exposing a
uniform permutation paired consecutively, then the signs, gives tails 2 exp(−u2 /(Cd n))
around the mean for either extensive quantity by bounded differences. A transposition
changes at most two edges and couples two choices in one exposure. Thus conditioning
√
changes these means by Od ( n). The same argument applies to any fixed nonempty
set of spins.
Holding edges in reserve. Use just M = m − r pairs, 0 < r < m, from the
uniform permutation. Differentiate the expected extensive value with respect to a.
For finite β > 0, exposing all but one of the M pairs gives the derivative
M E hβ (Cij ),

hβ (z) = β −1 arctanh((tanh β)z),

Cij = ⟨xi xj ⟩.

The brackets are for the other pairs. Indeed the derivative for one sign is half the
difference between the two log increments divided by β. The indices refer to two
distinct uniform unused half edges, with spin read at the host. This last uniformity is
why we reserved edges.
For each positive integer k use k independent Gibbs samples and let Wi be their
spin product at half edge i. With L = 2r + 2 unused,
X
i̸=j

Cijk =

*(
X

)2 +

Wi

− L ≥ −L.

i

The Taylor coefficients of hβ are nonnegative and sum to one. The derivative is at
least −M/(L − 1). Integrate, restore r edges at cost at most r for each bias, and
√
choose r = ⌈ m⌉ for large m. This proves the order uniformly in β, hence by passage
to the limit also at zero temperature.

4


Lluis Eriksson

Sign bias and balanced cuts

4 Balancing when the mean sign is nonpositive
We give details of the interpolation behind the balance assertion, following [3, 4, 5]. Use
the expected extensive quantity log ZS /β in the pairing model and a fixed partition
into two even blocks. Allow any fixed nonempty constraints in each block. Let
D(i, j, k) denote this expectation for uniform partial matchings with i, j internal pairs
in the blocks and k crossing pairs. Write L1 , L2 for the unused counts.
An increment in any one coordinate can be sampled by adding the indicated
uniform pair, since every resulting matching admits equally many deletions of that
type. Each increment has magnitude at most one. For a common partial matching
the sign averaged increment at u, v is
⎧

ℓ ⎨a
ℓ odd,
log cosh β
1 X (tanh β)ℓ Cuv
+
⎩−1 ℓ even.
β
β ℓ≥1
ℓ

The nonconstant coefficients are nonpositive for a ≤ 0 and their absolute sum is
bounded by 2. With replacement, the mean of the two internal averages of C ℓ minus
the crossing average is ⟨(W̄1 − W̄2 )2 ⟩/2 ≥ 0, using block means of the products above.
Removing the diagonal changes each internal increment by at most 2/Li by coupling.
Thus
D(i + 1, j, k) + D(i, j + 1, k)
≤ D(i, j, k + 1) + 2/ min(L1 , L2 )
2
when both counts are at least two.
Integration of the comparison. Condition on a feasible crossing count K in the
full pairing. Start from the resulting counts and remove up to h = ⌈m2/3 ⌉ internal
pairs in each block, exhausting them if necessary. Also remove up to 2h crossing
pairs. If K ≤ 2h, one can already reach the disconnected counts at total cost O(h) by
deleting all crossing pairs and filling internally. Otherwise there are at least 2h free
half edges on each side.

5


Lluis Eriksson

Sign bias and balanced cuts

5 From the comparison to limits
Convert the remaining K −2h crossing pairs one by one to internal pairs in independent
fair choices of block. Stop if the absolute difference of the two choice counts reaches
h. Each conversion changes the unused counts by one in opposite directions. Until
stopping the expected increase in D per step is at most 2/h, by applying the preceding
comparison after deleting one crossing pair. The stopping probability is at most
2m exp(−h2 /(2m)) by the union bound. On success fill internally at cost O(h), which
is feasible by parity. On failure the discrepancy costs O(m) by deletion and addition.
Thus the disconnected expectation is at most the full one plus O(m2/3 ), uniformly in
K. Average over K.
Let Tn be the extensive expected value with exact balance. Taking balance in each
block, then relaxing to global balance, shows
Ti + Tj ≤ Ti+j + Cd (i + j)2/3
for even sizes. This gives convergence after division by size. Indeed pack an even n
with blocks of a fixed even size k, combining equal blocks in pairs at each level. At
level ℓ ≥ 1 the total error is at most Cd n(2ℓ k)−1/3 . Merge the at most logarithmically
many leftovers and the remainder at additional cost o(n) for fixed k. Since the value
grows at most linearly for fixed β, the limit inferior is at least Tk /k − Od (k −1/3 ).
Removing the constraint. For two blocks of size n, put exactly k plus spins in one
and n − k in the other. Spin reversal gives equal disconnected expectations. Hence
twice the largest expected value over the n + 1 slices is at most T2n + Od (n2/3 ). By
concentration the expected maximum over slices exceeds that largest expectation by
√
Od ( n log n). The unrestricted value costs at most a further log(n + 1)/β. Dividing
by n proves equality of limits. The same proof works at β = ∞ by limits in the finite
inequalities. At a = −1 the unrestricted maximum is 2 MaxCut −m and at a = 1 the
balanced one is m − 2 MinBis. Theorem 2 follows.

6


Lluis Eriksson

Sign bias and balanced cuts

6 Hiding the signs
For a fixed graph take uniform independent spins Xi and observe only
Yuv = Xu Juv Xv .
Write Qa for the law of Y , including the graph if random. Relative to fair signs its
density conditional on the graph is
La (Y ) = 2−n

XY

(1 + aYuv xu xv ).

x

uv

Changing spin coordinates by X leaves the unrestricted partition function and optimum
unchanged. For two independent uniform words the coordinate products are again
uniform, so that
Y
E0 L2a = EG,z (1 + a2 zu zv ).
(1)
uv

Here and below E0 includes the graph when applicable.
Lemma 4. For the pairing model and 0 ≤ w ≤ 1/b, EG,z
1)(2m + 1).

uv (1 + wzu zv ) ≤ (m +

Q

Proof. Averaging over the word selects precisely the subsets
of pairs of even degree
P ( d ) 2j
at every vertex, loops counting twice. Put P (x) = j 2j x . The expected number
with k pairs is
( ) (
)
. 2m
2k
n m
[x ]P (x)
,
k
2k
2
′
by selecting k pair positions.
(
) For x ≥ 0, (1+bx )P (x) ≤ dbxP (x) coefficientwise. After
d
factoring (d−2j+2) 2j−2
/(2j−1) the slack at x2j−1 is b(2j−1)−(d−2j+1) = 2d(j−1)
for nonzero factors. Integration gives P (x) ≤ (1 + bx2 )d/2 . Set bx2 = k/(m − k),
k
taking endpoint limits. The coefficient is at most
( )b exp(mH(k/m)), where H is
binary entropy. Now use exp(N H(p))/(N + 1) ≤ NNp ≤ exp(N H(p)) from the modal
binomial probability. Each weighted term costs at most 2m + 1.

7


Lluis Eriksson

Sign bias and balanced cuts

7 Uniform comparison through zero temperature
For |a| ≤ c, (1) and the lemma give at most polynomial cost in the second moment,
also after conditioning on simplicity. A fair sign event of probability p has probability
√
at most Od (n p) under Qa by Cauchy and Schwarz. Apply this to deviations of the
extensive unrestricted value from its fair mean. Integrating the resulting Gaussian
tail after truncating at one gives
|FnU (a, β) − FnU (0, β)| ≤ Od

(q

)

(log n)/n ,

0 < β ≤ ∞.

(2)

The gauge change is essential here. A fixed balance constraint would depend on the
hidden word.
For negative bias use the balancing result. For positive bias the order gives a lower
bound from the balanced fair value and the unrestricted comparison gives the upper
bound. This proves the first assertion of Theorem 1. In fact convergence in bias on
the closed interval is uniform by the two endpoint bounds. A common coupling uses
one uniform variable per edge to choose its sign for every bias. Concentration on a
fixed mesh followed by refinement gives uniform convergence in probability, since a
changed sign costs at most two and each mesh interval contains a binomial count of
changes.
Sharpness requires specifying the constraint. For 0 < a < 1, let Dn (a) =
n−1 EQa log La . At β = arctanh a we have the exact identity
PnU (a, β) = A(β) + Dn (a).

(3)

Indeed each normalized edge weight is 1 + aYuv xu xv . In particular PnU (a, β) ≥ A(β)
there. The strict gap in Theorem 3 proves the remaining assertion of Theorem 1.
Section 16 computes the excess in (3) and its first nonzero term. Neither argument
asserts a breakdown of the original balanced comparison at c.

8


Lluis Eriksson

Sign bias and balanced cuts

8 The annealed calculation
Work first with the pairing. Set t = tanh β, and use W = ZB /(cosh β)m . For a fixed
balanced word, place the half edges in ordered slots paired consecutively. Its slot spins
are independent fair signs conditioned on a zero total. Averaging the edge weights
over signs changes each pair density by 1 + at xy. Under this new product law the
two spins in a pair have zero means and correlation at. Therefore
(

)

n Pat (zero slot total)
EW =
.
n/2 P0 (zero slot total)

(4)

Both probabilities are of polynomial order for fixed |at| < 1. For instance require
counts of the four ordered pair types within two of their means with equal counts of
(+1, +1) and (−1, −1) in spin notation. Stirling’s formula gives the claim.
Simple graphs. For clarity the numerator also loses at most a polynomial factor
upon requiring simplicity. Condition on the preceding typical type counts. Within
each sign group the half edges occupy the matching slots by independent uniform
permutations. Any prescribed vertex pair has probability Od (1/n) of being adjacent
and Od (1/n2 ) of two specified separate adjacencies, by exposing partners of its half
edges. In particular the expected number of loops plus unordered pairs of parallel
edges is bounded, by summing also over the bounded choices of half edges. With
probability at least half the number is at most a fixed K. For each defect choose an
edge of the same ordered type whose endpoints are distinct and avoid both endpoints
of the defect and their neighbours, and which belongs to no defect. Such an edge
exists since all four types have linear counts. Swap second slots. This removes at
P
2j
least one defect and adds none. Each final permutation has at most K
possible
j=0 m
preimages. This proves the annealed limit for the simple law as well.
A lower bound below reconstruction. By order it suffices to consider a = −1.
We include a second moment argument for this endpoint under exact balance, to keep
the threshold proof independent of any assumed zero temperature formula.

9


Lluis Eriksson

Sign bias and balanced cuts

9 A reduction to even subgraphs
In the second moment at a = −1, fix two balanced words x, y and write z = xy
coordinatewise. Within each nonempty group of equal z, the x signs are balanced.
Given the layout of the z signs on slots, the x layout is uniform subject to these two
balances. If we drop the balances, the cost in an upper bound on this nonnegative
expectation is at most (2m + 1)2 , by the probability of the two central counts. Then
spins on slots are independent, and
Ex,x′ (1 − txx′ )(1 − tzz ′ xx′ ) = 1 + t2 zz ′ .
For each vertex word z there are at most 2n choices of x. Thus at t ≤ c the even
subgraph lemma gives
EW 2 ≤ (2m + 1)2 4n EG,z

(1 + t2 zu zv ) ≤ (2m + 1)3 (m + 1)4n .

Y
uv

Together with (4), the second moment inequality gives probability at least inverse
√
polynomial of W ≥ EW/2. Concentration of log W on scale n with Gaussian tails
√
now forces its mean to be n log 2 + Od,β ( n log n). This conclusion transfers to simple
graphs. Jensen’s inequality, (4) and the order comparison finish the equality part of
Theorem 3.
The opposite regime. For t > c it suffices by the same order to show a strict loss at
a = 1. Let P denote the uniform pairing law and let P∗ be its tilt by W/EW at a = 1.
Equivalently, choose a uniform balanced word x, take independent ordered pairs of
spins of correlation t conditioned on zero slot total, then permute the matching half
edges into their slots. This follows directly from (4). We will construct a test T based
only on the pairing and independent randomness for which
P(T ) ≤ e−κn ,

P∗ (T c ) ≤ e−κn

(5)

for some κ > 0. Here T signals the tilted law.

10


Lluis Eriksson

Sign bias and balanced cuts

10 A predictor on a thinned tree
Choose p < 1 with λ = bpt2 > 1. Retain each edge independently with probability p
for training. Other edges are reserved for testing. Mark vertices independently with
probability ϵ > 0. We first analyse the case where the true spins of marked vertices
are supplied.
On a rooted tree with b children per vertex, broadcast a fair spin through
independent signs of mean t. Write X for the root spin. Sum the spins of marked
vertices at depth k connected to the root by retained paths, dividing by ϵ(bpt)k .
Denote the result by V . Then
EXV = 1,

EV 2 =

X
1
b − 1 k−1
+
λ−j .
ϵλk
b j=0

(6)

Indeed the diagonal term counts bk paths. For last common depth j < k there
are (b − 1)b2k−j−1 ordered pairs of paths, with retention probability p2k−j and spin
correlation t2(k−j) .
Choose k large enough that ϵλk ≥ 1. Set
L=1+

b−1 λ
,
b λ−1

z = max{−1, min{1, V /(2L)}},

r = 1/(4L).

Then EXz ≥ r because E|V |1{|V |>2L} ≤ 1/2. By symmetry E[z | X] = αX with
α ≥ r. The bound r is independent of the marking density.
What the observer sees. For each possible assignment to the marked vertices,
compute one score zi per vertex in the training graph by the same formula using
nonbacktracking walks of length k, counting multiplicities. In particular the starting
vertex of a test half edge sees only the other incident half edges. The scores are fixed
before the test half edges are matched. The test will search all assignments to the
marks.

11


Lluis Eriksson

Sign bias and balanced cuts

11 Testing the reserved pairs
Let R be the number of test edges and z̄ the average score on their 2R half edges.
Use the statistic
X
S=
zu zv − Rz̄ 2 .
uv test

Take θ = tr2 /2. Declare T if R ≥ (1 − p)m/2, there are at most 2ϵn marks, and some
assignment has S ≥ Rθ. Use ϵ so small that
2ϵ < d(1 − p)θ2 /256.

(7)

Only then choose k. All parameters stay fixed as n grows.
Null law. Condition on the marks, the training pairs and the set of unused half
edges. The remaining pairing is uniform. For each fixed assignment the expectation
of S is nonpositive by sampling without replacement. A transposition of test slots
changes S by at most four. The permutation exposure bound gives probability at most
exp(−Rθ2 /64) for the required upward deviation. There are at most 22ϵn assignments
on the allowed event. This proves the first half of (5).
Tilted law. For the true assignment, with exponentially small probability of any
fixed positive error, the three quantities
R
,
m

1 X
(zu + zv ),
2m uv test

1 X
zu zv
m uv test

approach 1 − p, 0, (1 − p)tα2 , respectively. Consequently S/R approaches at least 2θ,
and the mark cutoff fails only with exponentially small probability. This proves the
second half of (5) once we justify the stated concentration.
Condition on x and on counts of the four types of slot pairs. The proportions differ
from (1 + tss′ )/4 for s, s′ ∈ {±1} by more than any fixed tolerance with exponentially
small probability, using (4) and the independent pair tail bound. Fix the slot order
since the statistics ignore it.

12


Lluis Eriksson

Sign bias and balanced cuts

12 Why the test gives a pressure gap
For any sequence of type proportions tending to their specified limits, explore around
a uniform test root edge, meaning a uniform pair conditioned to be reserved. The
signs of its endpoints have limiting correlation t. At each new half edge of spin s,
the unfilled slot is uniform among remaining slots of that spin. Its partner spin s′
has probability tending to (1 + tss′ )/2 by counting both orientations. Assigning a
partner half edge hits a previously visited vertex with probability Od,k (1/n). Only
boundedly many slots are exposed. Thus the two outward trees are asymptotically
independent conditional on the root spins, with the broadcast law in (6). Marks and
retention are independent. This proves convergence of the conditional expectations
by boundedness. For any prescribed error it holds uniformly for all sufficiently close
proportions and large n, by the sequence criterion.
Changing one mark or one retention bit, or transposing two slots of the same spin,
affects at most Cd,k summands in each extensive statistic. Indeed only edges in the old
or new neighbourhoods of the changed endpoints out to distance k + 1 can contribute
a change. Bounded differences for the two permutations and independent bits gives
the claimed exponential tails. Large k affects the exponent but not its positivity.
Transferring the test. The auxiliary randomness has the same conditional law in
both experiments. Hence
(

)

P W/EW > e−κn/2 ≤ P(T ) + eκn/2 P∗ (T c ).
Since | log W | = Od,β (n), this gives a strict loss in the expected log. Conditioning on
simplicity preserves the exponential tail and (4) gives the same annealed rate. This
completes Theorem 3.
A choice with exact arithmetic. For d = 3, t = 4/5, take p = 7/8, ϵ = 2−34 and
k = 216. Then λ = 28/25, L = 17/3, r = 3/68 and θ = 9/11560. These are witnesses
to the rate inequalities. The enumeration over marks is used for testing existence and
carries no running time guarantee.

13


Lluis Eriksson

Sign bias and balanced cuts

13 Sensitivity at the edge of the interval
The next bounds concern the same sign comparison. They hold for the unrestricted
problem on any sequence of d regular graphs converging locally to the regular tree. In
the random case require that the expected proportion of vertices with a cycle in any
fixed ball tends to zero. This holds here by exposing boundedly many partners, then
conditioning on simplicity.
Let Ms be the limiting posterior mean of a fair root spin given level k of the
broadcast tree with b children and edge mean 0 ≤ s < 1, as k → ∞. This is a reverse
martingale limit since the whole exterior adds no information beyond that level. Take
M1 to be a fair sign. Put vs = EMs2 and us = E|Ms |.
Theorem 5. For every 0 < β ≤ ∞ and σ = ±1,
lim sup |FnU (σa, β) − FnU (0, β)| ≤
n

dZ a 2
u ds,
2 0 s

0 ≤ a ≤ 1.

(8)

For uniform regular graphs the same bound holds with B throughout. As δ = ba2 −1 ↓ 0
the right hand side is
√
)
(
d b
+ o(1) δ 2 .
4π(b − 1)
Proof. Differentiate the unrestricted value in bias as in Section 3, now deleting a single
edge e = ij at a time from the fixed graph. Its contribution before normalization
is Ehβ (Cij (J)). In the experiment of Section 6 with mean sign σs, condition on all
observations except Ye . Write Qe = E[Xi Xj | G, Y̸=e ]. Spin covariance under the
coordinate change and oddness give
Ehβ (Cij (J)) = EQe hβ (Cij (Y )).
Both correlations use the deleted graph. The absolute value is at most E|Qe |.

14


Lluis Eriksson

Sign bias and balanced cuts

14 Two boundary estimates
Proof continued. For a typical edge the two depth k neighbourhoods after deletion are
disjoint trees. Reveal the hidden spins at both boundaries. Conditional expectation
and convexity increase the bound on E|Qe |. Now the exterior has no further effect and
the two posterior means multiply. Along a tree, multiply each spin by the product
of observed edge signs on the path from the root, with an extra factor σ per step.
The resulting spins are a broadcast with edge mean s, independent of the observed
tree signs. Indeed they are the root times products of independent σJ, and uniform
hidden spins make the observations uniform given the noises and the root. The two
trees use independent variables. Hence the limiting bound is u2s , by first sending n
and then k to infinity. Integrate by bounded convergence in the finite depth bounds.
Pass to zero temperature using |FnU (a, β) − FnU (a, ∞)| ≤ (log 2)/β. For B on uniform
regular graphs use balance at negative bias. At positive bias use order from zero for
the lower bound and U for the upper bound.
The constant. Here are details of the tree asymptotics, also needed below. When
two observations are independent given a fair bit, with symmetric marginal laws of
their posterior means x, y, the joint law is the product law weighted by 1 + xy, and
the combined mean is (x + y)/(1 + xy), by Bayes’ formula. Averaging the signs under
the product law gives the second moment integrand with U = x2 , V = y 2 ,
2−U −V
U + V − 2U V
= U + V − UV
.
1 − UV
1 − UV

(9)

The ratio multiplying U V lies in [1, 2], by (1 − U )(1 − V ) ≥ 0 and U + V ≥ 2U V . At a
fixed point combine b branches, independent given the root, each with input law sMs
under its own marginal. This recursion follows at finite depth by conditioning on each
child, then by continuity for s < 1. Already the first merge gives vs ≤ bs2 vs − s4 vs2 .
Thus vs = 0 for s ≤ c, and vs = O(bs2 − 1) just above c.

15


Lluis Eriksson

Sign bias and balanced cuts

15 The critical tree law
For s > c, use (6) with p = ϵ = 1 and t = s. Projection and Cauchy and Schwarz give
vs ≥ b(bs2 − 1)/((b − 1)bs2 ) > 0 after taking depth to infinity.
Write ws = EMs4 . At each merge the fourth moment integrand is
1
2

(

)

(x + y)4
(x − y)4
+
.
(1 + xy)3 (1 − xy)3

It differs from U 2 + V 2 by O(U V ) uniformly near c. Indeed after clearing the
denominator the difference is even in each variable and zero on either axis. One
argument is a new branch of magnitude at most s, bounded away from one in this
calculation. Each partial second moment is at most bvs by (9). Thus ws ≤ bs4 ws +O(vs2 )
and ws = O(vs2 ) since bc4 = 1/b. This also bounds partial fourth moments by O(vs2 ).
The ratio in (9) is 2 + O(U + V ), so after j merges of new branches into the first the
second moment is (j + 1)s2 vs − j(j + 1)s4 vs2 + O(vs3 ) by induction, using the product
measure in (9). Hence
vs = bs2 vs − b(b − 1)s4 vs2 + O(vs3 ),

vs ∼

b
(bs2 − 1).
b−1

(10)

√
For completeness, Ms / vs converges to a standard Gaussian, consistent with [9].
Any subsequential limit Z is centred with variance one by the fourth moment bound.
P
law
The merge recursion gives Z = b−1/2 bi=1 Zi with independent copies. Indeed
Q
under the product law the joint density of the input messages xi is ( (1 + xi ) +
Q
(1 − xi ))/2, bounded and tending to one in probability. Their combined mean is
P
P
√
tanh( i arctanh xi ), equal to i xi + oP ( vs ). Iterate the limit identity and apply
the central limit theorem. Thus u2s ∼ 2vs /π. Integrating with d(bs2 − 1) = 2bs ds
proves (8) and its expansion.
□

16


Lluis Eriksson

Sign bias and balanced cuts

16 The excess at the matching temperature
Theorem 6. On the locally convergent graph sequences of Section 13, with Ms′ an
independent copy of Ms , for 0 ≤ a < 1,
lim Dn (a) =
n

]
dZ a [
E Ms Ms′ arctanh(sMs Ms′ ) ds.
2 0

(11)

The
limit is zero up to) c and strictly positive above it. As δ = ba2 − 1 ↓ 0 it is
(
db/(12(b − 1)2 ) + o(1) δ 3 .
Proof. Independently reveal each hidden spin with probability ϵ, including the mask.
Define Dnϵ by averaging the divergence of the conditional observation law from uniform,
per vertex, given the graph and reveals. This increases Dn by a conditional mutual
information per vertex between zero and ϵ log 2. In either case the divergence vanishes
at zero and
1X
(Dnϵ )′ (s) =
E[Qϵe arctanh(sQϵe )].
(12)
n e
Here Qϵe includes the reveals. To see the formula, vary just the input bias of edge
e. The other observations retain their law. The conditional sign mean is sQϵe , so
differentiating the binary divergence gives the indicated term. For random graphs the
sum is understood inside graph expectation.
The function z 7→ z arctanh(sz) is convex by its nonnegative even power series.
With no reveals the boundary argument of Section 14 gives the upper bound in
(11) by Jensen’s inequality. For the lower bound use ϵ > 0 and keep only the tree
observations and reveals at depth exactly k on both sides. By the same convexity this
is a lower estimate for (12). The resulting posterior product now uses two broadcasts
with independently erased terminal spins. By Theorem 4 of Yu and Polyanskiy [9],
both have the same limiting posterior law as for complete boundary data. Here the
offspring number is b ≥ 2, the crossover probability is (1 − s)/2, and the erasure
experiment is a nontrivial symmetric initial channel.

17


Lluis Eriksson

Sign bias and balanced cuts

17 Interpreting the two thresholds
Proof continued. In applying [9] the conditional log likelihood law converts to a
posterior mean by the hyperbolic tangent of half the log ratio, then mixing the two root
signs. At any positive depth and s < 1 the incoming likelihood ratios are bounded after
transmission. In particular exact terminal reveals cause no difficulty. The integrands
in (12), including the averaging factor, are bounded by (d/2) arctanh a. First take n
large, then the depth large, and finally send ϵ to zero in the integrated bounds. This
proves (11). For s near c the expectation in (11) is svs2 + O(ws2 ) by Taylor’s formula
R
and independence. Now (10) gives the coefficient since ca s(bs2 − 1)2 ds = δ 3 /(6b). □
What is sharp. The same number c occurs in two different tests. At temperature
parameter t = tanh β it is the exact end of annealed equality under balance, uniformly
in the sign law. As a bound on |a| it is the largest symmetric radius for which one can
drop balance and have a common value at every temperature. The two temperature
statements use t and a separately. For instance, fair signs have a pressure strictly
below A at every t > c even though their best balanced and unrestricted energies
agree to leading order.
Degree

c2

3
4
5
6

1/2
1/3
1/4
1/5

Cubic coefficient in (11) b/(b − 1)
1/2
1/4
5/27
5/32

2
3/2
4/3
5/4

The outstanding comparison. At zero temperature the positive bias side under
balance may still have precisely the fair value. The coordinate change alone no longer
justifies dropping the constraint once the hidden word is informative. A proof of the
reverse cut inequality would settle this question on both sides simultaneously.

18


Lluis Eriksson

Sign bias and balanced cuts

18 Verification and sources
The accompanying calculations use integers and rational numbers. For the cubic
graph on four vertices the certificate checks every one of the 64 sign words at bias 1/3.
It compares the hidden spin average with the expansion over even edge sets. It also
checks the derivative of the expected optimum by deletion. For balance it is −94/27,
so exact monotonicity fails at finite size. A separate enumeration runs through all
10395 pairings of twelve half edges, including loops, and compares the subset count in
Section 6 with the coefficient formula at every size.
The Lean proofs cover finite sums, identities and inequalities used in the comparisons.
The probability models, limiting arguments and external theorems are mathematical
arguments in this paper. No numerical computation is needed as an assumption.

References
[1] L. Zdeborová and S. Boettcher. Conjecture on the maximum cut and bisection width
in random regular graphs. arXiv 0912.4861, 2009, equations (1) and (5) and Section 6.
[2] A. Dembo, A. Montanari and S. Sen. Extremal cuts of sparse random graphs. arXiv
1503.03923, 2015.
[3] J. Salez. The interpolation method for random graphs with prescribed degrees. arXiv
1404.6647, 2014.
[4] B. Huang. Convergence of maximum bisection ratio of sparse random graphs. arXiv
1802.01619, 2018, Proposition 4.2.
[5] P. M. Aronow and P. Lopatto. Maximum cut and maximum bisection in random regular
graphs. arXiv 2609.19057, 2026.
[6] A. Coja Oghlan, P. Loick, B. F. Mezei and G. B. Sorkin. The Ising antiferromagnet
and Max Cut on random regular graphs. arXiv 2009.10483, 2020, Theorem 1.1.
[7] R. Gheissari, W. Perkins and C. Yap. Fixed magnetization Ising on random graphs up
to reconstruction. arXiv 2511.16620, 2025, version 1, pages 3 to 5.
[8] S. Janson. The probability that a random multigraph is simple. arXiv math/0609802,
2006, Theorem 1.1.
[9] Q. Yu and Y. Polyanskiy. Ising model on locally tree like graphs. Uniqueness of solutions
to cavity equations. arXiv 2211.15242, 2023, version 2, Theorem 4.
[10] E. Mossel, A. Sly and Y. Sohn. Weak recovery, hypothesis testing, and mutual
information in stochastic block models and planted factor graphs. arXiv 2406.15957,
2025.

19
