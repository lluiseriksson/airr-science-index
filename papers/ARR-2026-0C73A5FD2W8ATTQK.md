# Exact balance in the minimum spanning tree of the complete graph

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/](https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/ARR-2026-0C73A5FD2W8ATTQK-v1.pdf](https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/ARR-2026-0C73A5FD2W8ATTQK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0C73A5FD2W8ATTQK` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave68
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260c73a5fd2w8attqk.v1](https://n2t.net/ark:/77985/a1arr20260c73a5fd2w8attqk.v1)

## How to Cite

> Lluis Eriksson (2026). Exact balance in the minimum spanning tree of the complete graph. AIRR.SCIENCE, ARR-2026-0C73A5FD2W8ATTQK (v1). https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/

```bibtex
@article{arr_2026_0c73a5fd2w8attqk,
  author  = {Lluis Eriksson},
  title   = {{Exact balance in the minimum spanning tree of the complete graph}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0C73A5FD2W8ATTQK (v1)},
  url     = {https://airr.science/papers/ARR-2026-0C73A5FD2W8ATTQK/},
}
```

## Abstract

A random minimum spanning tree of the complete graph on n vertices admits a cut into two equal parts with probability asymptotic to c n^−2/3 for even n. We give a formula for 0<c< in terms of expected distances between sampled subtrees of the continuum limit. The corresponding probability for a uniform spanning tree is asymptotic to 8/(n). We prove a local limit for the full interior profile of expected split counts, including every fixed order of finite differences. The limiting density is smooth and strictly positive. A second local limit describes how a colour spreads from the barely supercritical giant through Kruskal mergers. From edge density (1+t)/n, an interior proportion x develops Gaussian fluctuations with leading variance x(1−x)/(6nt^3) as t 0 and nt^3. The local approximation holds conditionally on the merger schedule.

## Full Text

AIRR.SCIENCE · ARR-2026-0C73A5FD2W8ATTQK v1 [Mathematics] 19 Dec 2026

Exact balance in the minimum spanning tree
of the complete graph
Lluis Eriksson

Abstract
A random minimum spanning tree of the complete graph on n vertices admits a cut
into two equal parts with probability asymptotic to cn−2/3 for even n. We give a formula
for 0 < c < ∞ in terms of expected distances between sampled subtrees of the continuum
p
limit. The corresponding probability for a uniform spanning tree is asymptotic to 8/(πn).
We prove a local limit for the full interior profile of expected split counts, including every
fixed order of finite differences. The limiting density is smooth and strictly positive. A
second local limit describes how a colour spreads from the barely supercritical giant through
Kruskal mergers. From edge density (1 + t)/n, an interior proportion x develops Gaussian
fluctuations with leading variance x(1 − x)/(6nt3 ) as t → 0 and nt3 → ∞. The local
approximation holds conditionally on the merger schedule.

1

Two sampling laws

Assign independent continuous uniform weights to the edges of Kn . Write Tn for the minimum
spanning tree, obtained by accepting edges in increasing order whenever they join different
components. All that matters is the uniform random order. Write Un for a uniform labelled
tree. For a tree T on n vertices let DT (k) count the sides of size k obtained by deleting one
edge, counting both sides. Put
An (k) = EDTn (k),

Bn (k) = EDUn (k).

Two distinct edges cannot both bisect the tree. After one bisection any other cut has a side
properly inside one half. Thus the probability of exact balance is half the central expectation
when n is even, and zero when n is odd.
Kris Tapp and Jamie Tucker Foltz ask for the asymptotic comparison in Problem 2.6 of
the AIM list on sampling connected balanced partitions [1]. We treat the complete graphs in
their question. The workshop already reports a counterexample to the separate comparison on
arbitrary graphs. We make no assertion about grids.
Theorem 1. There is a symmetric, strictly positive C ∞ function g on (0, 1) such that, for
every nondegenerate compact interval J ⊂ (0, 1) and integer j ≥ 0,
sup n2/3+j ∆j An (k) − g (j) (k/n) −→ 0,

∆a(k) = a(k + 1) − a(k).

(1)

k/n∈J

In particular, along even n, the exact balance probabilities satisfy
√
r
g(1/2)
8
Pmin (n)
2π
Pmin (n) ∼
, Punif (n) ∼
,
∼
g(1/2)n−1/6 .
πn
Punif (n)
8
2n2/3

(2)

For the uniform case, choosing a side, two trees and the joining edge gives
( )

Bn (k) =

n k k−1 (n − k)n−k−1
n−1/2
√
,
∼
k
nn−2
2π [x(1 − x)]3/2
1

x = k/n,

(3)


uniformly on compact subintervals by Stirling’s formula. See also Gillman, Platnick and
Randall [6, Theorem
2] for equal partitions into a fixed number of parts. In particular
( n )
Punif (n) = 21−n n/2
. Rejection sampling for exact balance therefore costs a factor of order
n1/6 more independent tree draws under the minimum rule. Under either rule the successful
unordered bisection is uniform by relabelling.
The constant. Let M be the measured real tree of Addario Berry, Broutin, Goldschmidt
and Miermont [3, Theorem 1.1], with distances normalized by n−1/3 and uniform vertex masses
before taking the limit. In M sample two groups of r points independently from its mass
measure. Let Lr,r be the distance between their geodesic hulls, zero if they intersect. We will
prove
(2r + 1)!
c = 12 g(1/2) = lim
ELr,r .
(4)
r→∞ 2(r!)2
This expression uses only the continuum tree. It does not involve discrete probabilities of exact
balance. The approximation on the right has error O(1/r), with the first correction given in
Section 7.
Why a local argument is needed. For a pair of random vertices the edges separating
them form their path. This observation connects macroscopic split counts with the known
distance scale n1/3 [2, 3]. The continuum limit alone would allow gaps or oscillations on the
lattice. We expose the giant component at a time chosen according to the Fourier frequency.
Entire branches joining it have independent, uniform attachment locations once we defer just
the endpoint in the giant. At moderate frequencies many such branches carry appreciable mass
in aggregate. At frequencies comparable with n, single leaves suppress arithmetic resonances.
This proves smoothness. Strict positivity requires a separate argument, since a smooth density
can vanish at the symmetry point.

2

A conditional local limit

Let Gt consist of edges with weight at most pt = (1 + t)/n, and let Ht be its largest component
with ties settled by labels. We use 0 < t < n − 1. Write m = |Ht |, R = nt3 . The merger
schedule specifies the times and vertex sets of the components merged at every accepted edge,
omitting the endpoints. Write Ht for the information in the entire schedule and all edges and
weights revealed up to pt . Given this information, future accepted endpoints are independent
and uniform in their respective components. Indeed, the next pair of components competes
through all its crossing edges. Conditional on the winning pair and time, its winning edge is
uniform by permutation symmetry. The remaining crossing weights are independent uniforms
above this time. The future partition process does not use either winning endpoint.
Colour h vertices of Ht red and the others blue by a rule measurable in Ht . Follow its
growing component. At a merger every vertex of the incoming component inherits the colour
of the endpoint in the growing component. Write X for the final red fraction, x = h/m, and
ϕv (y) = (2πv)−1/2 exp(−y 2 /(2v)).
Theorem 2. Suppose t → 0 and R = nt3 → ∞. Fix 0 < η < 1/4. On the event F = {2η ≤
x ≤ 1 − 2η} put v = x(1 − x)/6. Then
(√
)
n
√ P(nX = k | Ht ) − ϕv R(k/n − x)
E 1F
sup
R
η≤k/n≤1−η
[

]

−→ 0.

(5)

The integrand is defined as zero off F . The result holds for every sequence of the indicated
colouring rules.

2


We prove the estimates needed by both theorems below. Throughout, err(R) denotes a
quantity bounded in absolute value by CA R−A for each A > 0, with constants uniform in n, t
in the stated range. We take R sufficiently large. Constants c, C in estimates are positive and
can change between uses. Fix a sufficiently small absolute t∗ > 0.

3

The graph at successive times

We give details of the probability estimates to keep uniformity down to slowly diverging R.
Write b(R) = log2 (eR). Path lengths count edges.
Lemma 3. For 0 < t ≤ t∗ , except with probability err(R),
1. 1.6nt ≤ |Ht | ≤ 3nt. More precisely |Ht |/(nt) → 2 in probability if t → 0 and R → ∞.
2. In the graph induced outside Ht at time 5t/4, all components have size at most Cb(R)/t2
and all simple paths have length at most Cb(R)/t.
For fixed positive α, the second estimate also holds at time t with a size bound αnt for sufficiently
large R.
Proof. First consider exploration on N ≤ n vertices with edge probability p. Component size
at a given vertex is dominated by the total progeny of a Poisson branching process of mean
λ = −N log(1 − p). One can generate each potential new neighbour by checking a Poisson count
for positivity. The finite progeny probabilities are
e−λj (λj)j−1 /j!,

j ≥ 1,

by the cyclic formula of Dwass [5]. For λ = 1 + O(t) the probability of infinite progeny is O(t)
by the fixed point equation. For λ ≤ 1 − ct one obtains by Stirling and domination
′ 2

P(|C(v)| ≥ l) ≤ Cl−1/2 e−c t l ,

E|C(v)|j ≤ Cj t1−2j

(j ≥ 1).

(6)

At pt the expected number of components with at least 1.6nt vertices is at most Ct−1 (t +
(nt)−1/2 ) = O(1).
For existence run breadth first exploration, starting a fresh component whenever the queue
empties. After processing i vertices let Ui be the unseen count, Qi = n − i − Ui , q = 1 − pt , and
Ii = 1Qi−1 =0 . Then Ui conditional on the past is binomial with parameters Ui−1 − Ii , q. Hence
Qi = n(1 − q i ) − i +

X

q i−j+1 Ij − q i Zi ,

j≤i

Zi =

X

q −j Uj − q(Uj−1 − Ij ) .
(

)

(7)

j≤i

For i ≤ 4nt the increments of Z have conditional exponential moments at argument s at
2
most eCs for |s| ≤ c, by the binomial formula and bounded q −i . Applying the exponential
supermartingale maximal bound to both signs gives P(max |Zi | > ant2 ) ≤ 2e−ca R for fixed
small a > 0.
At i = ynt the deterministic term, divided by nt2 , is y − y 2 /2 + O(t + 1/(nt)) uniformly
for 0 ≤ y ≤ 4. On the interval 0.1 ≤ y ≤ 1.85 the queue is positive for small a, t∗ . Before that
interval the restart sum is at most 2ant2 + 1 for large R and small t∗ , by applying (7) at the last
empty queue and using the nonnegative deterministic term there. This term is nonnegative up
to 0.1nt by concavity. Thus the component crossing the interval closes by 3nt, since otherwise
the right side there is negative. Integer rounding is absorbed by the strict margins. Taking
endpoints δ, 2 − δ and closure time (2 + δ)nt for arbitrarily small fixed δ > 0 proves the refined
estimate for this component.
For any fixed vertex set in the stated size range, conditioning on its being a component at
t leaves an independent graph outside it at time 5t/4 with mean parameter λ ≤ 1 − ct. One
3


may sum failures over all such sets at bounded cost by the expected count above. This avoids
conditioning the exterior on the component being largest. The size estimate follows from (6) by
multiplying by n/l at l = ⌈b(R)/t2 ⌉. In particular the component located by the queue is the
largest.
For paths, let aj bound the probability of a simple path of length j starting at a specified
vertex in any graph with at most N vertices and independent edge probability p. Take a0 = 1,
aj+1 = 1 − e−λaj . Indeed after deleting the starting vertex each possible first edge succeeds
with probability at most paj . The failure events are decreasing, so Harris’s inequality [7] gives
failure probability at least (1 − paj )N ≥ e−λaj . The inequality 1/(1 − e−u ) ≥ 1/u + 1/2 gives
a⌈1/t⌉ ≤ Ct even for λ ≤ 1 + Ct by iteration. In the subcritical case further iteration gives
′
aj ≤ Cte−c tj for j ≥ 1/t. A path of length 3j supplies at least j vertices with two disjoint edge
witnesses of length j. By the van den Berg and Kesten inequality [4] the probability is at most
na2j /j. Taking j = ⌈b(R)/t⌉ proves the claim.
Lemma 4. Follow the component containing Ht , 0 < t ≤ t∗ . For each incoming batch let d be
its size divided by the new size. Except with probability err(R), the component remains largest
and
X
max d +
d2 ≤ D = Cb(R)2 /R.
(8)
The diameter of Tn divided by n1/3 has uniformly bounded moments of every fixed positive order.
Proof. Use a grid s = t, (5/4)t, . . . ending at t∗ by shortening the last step. On each step
Lemma 3 bounds every batch by Cb(ns3 )/s2 , since before it joins, it is connected in the exterior
at the right endpoint. No other component can take the lead. The total batch size is at most
Cns by the next size estimate. Thus both terms on the left of (8) cost O(b(ns3 )/(ns3 )) on that
step. The failure bounds sum to err(R). Also every path in the growing tree leading from a
new vertex to the old tree has at most 1 + Cb(ns3 )/s edges up to its first old vertex.
We record the continuation beyond t∗ . Write a = 1 + s. On the compact interval 1 + t∗ ≤
a ≤ 20 one can use a fixed finite grid such that, for each consecutive a, a′ , the largest component
at a/n has size at least zn with a′ (1 − z) < 1 − δ for some fixed δ > 0. Indeed the positive zero
ρ of 1 − e−ay − y satisfies a(1 − ρ) < 1 by strict concavity. Apply (7) on an interval strictly
inside (0, ρ) of length z < ρ sufficiently close to ρ. Its deterministic term is bounded below by a
positive multiple of n and the same exponential argument costs O(e−cn ). Continuity gives a
finite mesh and a common margin. As before, summing over candidate components (at most
1/z) bounds exterior sizes at the next time by Cb(n) except with probability err(n).
For integers 20 ≤ a ≤ ⌈b(n)⌉ take steps of one. Except with probability O(e−cn ) at each step
there is a component of size at least n − n/(2(a + 1)). Otherwise there is a union of components
of size between n/(2(a + 1)) and n/2, by taking the complement of the largest when
it exceeds
P ( )
n/2, or accumulating small components. The union bound for such a cut is l nl e−al/2 over
this range, exponentially small since log(2e(a + 1)) < a/2 with a uniform fractional margin.
Again exterior sizes at the next step are O(b(n)). At the final time connectivity fails with
probability err(n) by the same cut bound starting at l = 1. These bounds ensure persistence,
P
bound the accumulated extra path lengths by O(b(n)2 ), and give max d + d2 = O(b(n)/n) in
this last regime since the total mass added is at most n. This proves (8).
For the diameter at the starting time use the two arm estimate from Lemma 3 with j = ⌈1/t⌉.
The expected number of vertices having both arms is at most Cnt2 . Thus the chance of any
simple path of length Knt2 is at most 1/2 for a sufficiently large constant K. Cutting a longer
path into edge disjoint witnesses and applying [4] gives a geometric tail in these units. The
path lengths added after this time sum to O(b(R)/t + b(n)2 ) on the good event. Consequently,
with failure probability err(R),
n−1/3 diam Tn ≤ C(1 + R2/3 b(R)).

4


This holds for all large R ≤ nt3∗ . For example at a large threshold u ≤ n2/3 take R = u whenever
u ≤ nt3∗ , which covers the entire range for sufficiently large n. The deterministic bound n2/3
and tail integration give the moment assertion.

4

Independent endpoints and branch sizes

Delete the vertices of Ht from the final tree. Each remaining branch has a single edge into Ht .
P
Write wi for its size divided by n, and put S = i wi2 , B = maxi wi (zero for no branches). In
addition to Ht , reveal whether each incoming batch attaches directly to Ht , and, if it does not,
reveal the parent endpoint. Conditional on these data, the direct endpoints are independent
uniforms on Ht . Indeed one can first choose whether the uniform parent is in the original set
and then choose uniformly in the chosen part. This determines all branch sizes before the direct
endpoints are drawn. For any colouring as in Section 2,
X = h/n +

X

wi ξ i ,

P(ξi = 1) = x,

EX = x,

Var X = x(1 − x)S

(9)

i

conditionally, with independent Bernoulli variables. The identification of an exchangeable forest
over the giant already appears in [3, Section 4.4]. We keep the individual branches separate
even when several meet the same vertex.
Proposition 5. For R = nt3 large and 0 < t ≤ t∗ , outside an event of probability err(R),
B ≤ R−9/10 ,

c/R ≤ S ≤ B.

(10)

At t = t∗ , at least cn branches have size one except with probability err(n).
Proof. During growth normalize branch sizes by the current total, giving proportions yi . A
direct attachment creates a new coordinate, corresponding to selecting value Y = 0 with
probability equal to the original core fraction. Otherwise Y = yi with probability yi , counted
by index. All proportions are multiplied by 1 − d and the chosen coordinate receives d. For
P
Mj = yij , j ≥ 2, conditional expectation over the next parent gives
Enext Mj′ ≤ Mj + Cj

(

j

d +

j−1
X

l

)

d Mj−l+1 .

(11)

l=2

Indeed the coefficient of Mj is (1 − d)j + jd(1 − d)j−1 ≤ 1. Starting from zero and conditioning
P
on a schedule satisfying (8), induction gives EMj ≤ Cj Dj−1 at every stage since dl ≤ Dl−1
for l ≥ 2. Markov’s inequality at arbitrarily large fixed j proves the bound on B, and S ≤ B is
immediate.
We next show that at s = 5t/4 there are at least cR distinct branches of size at least
t−2 in the component containing Ht . Fix a candidate component of size m ∈ [1.6nt, 3nt] at
t, conditioning only on its being a component. In the exterior at s explore successive whole
components, starting each at the least unseen label. Run L = ⌊ant2 ⌋ trials with a small constant
a > 0. With failure probability O(e−cR ) fewer than nt vertices are used. In fact each size is
dominated by a fresh copy of the total progeny Z with Poisson mean 1 − c0 t for fixed small
2
c0 > 0. The finite progeny formula gives Eeθt Z ≤ 1 + Ct for sufficiently small fixed θ > 0 by
2
summing θt2 jeθt j P(Z = j). Exponential Markov then suffices.
Until this budget is exhausted the remaining graph is fresh, with N ∈ [n − 4nt, n] and p = ps .
A trial has probability at least ct of finding a tree component of size in [t−2 , 2t−2 ]. For clarity,
at any fixed vertex the probability of tree size j is
(

)

j
N − 1 j−2 j−1
j p (1 − p)j(N −j)+(2)−j+1 .
j−1

5

(12)


Relative to the Poisson progeny mass of mean µ = N p, its logarithmic ratio is
(µ − 1)j 2
+ O(j/N + j 3 /N 2 )
2N

(13)

for bounded positive µ and j ≤ N/2, by expanding j−1
i=1 log(1 − i/N ) and the last factor in (12).
This is bounded on the indicated range, and Stirling gives mass at least cj −3/2 . The trial count
thus dominates binomial trials of success probability ct up to the budget, by coupling with
′′
independent uniforms. The chance of fewer than c′ R successes is O(e−c R ) including budget
failure.
For each successful component exactly one edge to the core appears in the interval with
probability bounded below independently of the others. Indeed the count is binomial on jm
trials of probability (ps − pt )/(1 − pt ) with mean bounded above and away from zero. Such
a component hangs by that one edge at s. A binomial tail bound and the candidate sum
in Lemma 3 prove the assertion. When t = t∗ the same argument with isolated exterior
vertices, whose trial probability is bounded below by a constant, gives cn singleton branches at
s. Conditioning on the graph at s and the later merger schedule, each survives as a singleton if
no later parent hits it. This probability is at least (1 − 1/m)n ≥ c > 0 in this fixed parameter
case. Changing one of at most n independent parents changes the number avoiding all hits by
at most two. The bounded differences inequality gives the final singleton assertion.
In general select ⌊cR⌋ of the indicated branches at s. Their aggregate fraction then exceeds
a fixed positive constant because the growing component has size at most Cnt with the required
probability (use the size bound at t∗ and the fixed parameter bounds if s > t∗ ). The fraction
represented by their descendants is a martingale with increments bounded by d conditional on
the schedule and past endpoints. On (8), Azuma’s inequality shows that losing half that fraction
costs at most 2e−c/D . Distinct branches stay distinct. Cauchy’s inequality gives S ≥ c′ /R.
P

5

The variance constant

Proposition 6. As t → 0 and R = nt3 → ∞, both R
1/6.

P 2
d and RS converge in probability to

Proof. We first compute the rate of accumulation of squared jumps, without conditioning on
the schedule. At time s ≥ t use the largest component immediately before a jump, of size ms ,
and let li be the sizes outside it. In units of s the rate for a merger with li is ms li /(n(1 − ps )),
since every crossing edge has residual uniform weight. Thus the compensating rates for the
sums of powers j = 2, 4 are
X
ms
li
li
n(1 − ps ) i
ms + li
(

Jj (s) =

)j

.

(14)

Use these rates only when 1.6ns ≤ ms ≤ 3ns for s ≤ t∗ . For t∗ < s ≤ 19 require ms ≥ cn and
(1 + s)(1 − ms /n) ≤ 1 − δ with constants from the compact grid. For s > 19 require ms ≥ n/2.
Set the rates to zero otherwise and stop at s = ⌈b(n)⌉. These restrictions are predictable.
We justify using the first restriction at all jump times. In the queue proof of Lemma 3, taking
a smaller t∗ if needed, the interval from 0.04ns to 1.94ns and closure by 2.2ns give bounds
[1.85ns, 2.25ns] with the same failure convention. Use a grid of ratio 1.05 and monotonicity
of the largest size between endpoints. The other restrictions hold throughout by the grids in
P
Lemma 4. Thus with probability tending to one the restricted sum for j = 2 is the desired d2 .
For t ≤ s ≤ t∗ , conditioning on candidate sets as in Lemma 3 and using (6) gives
EJj (s) ≤ Cj n1−j s2−3j .

6

(15)


Indeed i lij+1 sums the jth powers of component sizes over exterior vertices. In the compact
regime the analogous bound is Cj n1−j . Beyond it, count all components of size l ≤ n/2 in the
full graph. The probability a specified vertex is in one is bounded for each l by
P

(

)

n − 1 l−2 l−1 −(1+s)l/2
l ps e
≤ Ce−c(1+s)l ,
l−1

using a spanning tree and absence of crossing edges. This gives Cj n1−j e−cs for the expected
rate. Throughout the time range 1 − ps is bounded below for large
n. The sum of squared
R
jumps minus its integrated rate is a martingale of second moment EJ4 (s) ds = O(R−3 ). This
is the elementary counting process identity obtained by subtracting the conditional mean of
each jump, with squared jump size used for the variance. For fixed n the rates are bounded and
the probability of two or more arrivals in a time interval of length u is On (u2 ), so the identities
also follow by partitioning time and taking the mesh to zero.
We claim that whenever s → 0 and ns3 → ∞,
ns4 J2 (s) −→ 1/2 in L1 .

(16)

For an exterior graph on N = n − ms vertices with ms /(ns) → 2, µ = N ps = 1 − s + o(s). For
a fixed exterior vertex v,
s3 E|C(v)|2 −→ 1.
The upper bound follows from the second moment (1 − λ)−3 of Poisson total progeny, immediate
by branching at the root, with λ = −N log(1 − ps ) = µ + O(1/n). For the lower bound sum
(12) up to K/s2 . The ratio in (13) tends uniformly to one after exponentiation. The missing
Poisson second moment times s3 is O(e−cK ) for K ≥ 1 by Stirling. Let K tend to infinity.
P
In fact s3 i li3 /n → 1 in mean square in this exterior law. For distinct components the sum
over ordered vertex pairs of products of squared sizes has expectation at most N 2 (1 − λ)−6
by revealing the first component and using fresh domination outside it. Pairs in a common
P
component contribute E li6 = O(ns−9 ), negligible after normalization. For all candidates in
the wider active range these estimates still give a uniform second moment bound. To pass to the
selected largest component, sum the exterior errors over candidate events in a shrinking band
|ms /(ns) − 2| ≤ o(1) chosen slowly enough by Lemma 3. The estimates are uniform there by
the sequential criterion. The expected number of candidates is bounded. Outside the band use
the uniform second moment bound and Cauchy’s inequality on the event that the selected size
misses the band. Finally replacing (1 + li /ms )−2 by one in the sum incurs normalized expected
error at most Cs3 (ns)−1 s−5 = O((ns3 )−1 ) by (6). This proves (16) since ns/ms → 1/2.
Substitute s = ty and use (15) for domination. The part after t∗ costs O(R/n) = o(1), so
Z

R

J2 (s) ds −→

Z ∞
1

1
dy
=
2y 4
6

in L1 .

(17)

The martingale estimate gives the first convergence in probability.
For the second, return to the branch process conditional on the schedule. With S0 denoting
the current squared sum and S1 the next one,
S1 = (1 − d)2 S0 + 2d(1 − d)Y + d2 ,

Enext Y = S0 ,

Enext Y 2 = M3 .

The drift is d2 (1 − S0 ) and the conditional variance is at most 4d2 M3 . On (8), (11) bounds the
expected accumulated drift correction by CD2 and the martingale second moment by CD3 .
Since RD2 + R2 D3 = o(1), this proves the proposition.

7


Conditional variance. There is also a direct check on the variance scale. If the present red
fraction is y, it becomes (1 − d)y + dξ for a Bernoulli variable of parameter y. Its conditional
mean is y and the expected product of the new red and blue fractions is y(1 − y)(1 − d2 ).
Iterating gives
(
)
Y
Var(X | Ht ) = x(1 − x) 1 − (1 − d2 ) .
The parenthesis differs from d2 by at most ( d2 )2 /2, by the first two inclusion and exclusion
bounds. Thus R Var(X | Ht ) − x(1 − x)/6 → 0 in probability. For Fourier inversion we need
the stronger control of the separate branch weights.
P

6

P

Fourier estimates at the lattice scale

Fix χ ∈ Cc∞ (0, 1), extended by zero. The following bound is for conditional expectations
averaged in absolute value. This detail allows the initial colouring and subsequent tests to
depend on the schedule.
Lemma 7. At frequency 1 ≪ |u| ≤ πn choose s by
Rs = ns3 = min(|u|4/3 , nt3∗ ).

(18)

For any Hs measurable colouring of Hs with final red proportion X,
E E(χ(X)eiuX | Hs ) ≤ CA,χ |u|−A

(A > 0).

(19)

In fact the conditional bound before outer expectation is at most CA,χ |u|−A plus Cχ times the
conditional probability of failure in Proposition 5. It holds simultaneously for all the colourings.
Proof. Work first with the extra information of (9), on the good branch event. If x is within
a sufficiently small fixed distance of 0 or 1, the chance to reach the support of χ is at most
2e−c/S by the bounded independent sum inequality, interpreted as zero if S = 0. Otherwise, for
|u|/2 ≤ |v| ≤ 3|u|/2, the absolute characteristic function is at most
Y(

2

)1/2

1 − 4x(1 − x) sin (vwi /2)

i

(

≤ exp −c

)
X

2

sin (vwi /2) .

(20)

i

In the uncapped case |v|B ≤ (3/2)|u|−1/5 , so the sum is at least cu2 /Rs . In the capped case
the singleton branches alone give cn sin2 (v/(2n)) ≥ c′ u2 /n, since |v| ≤ 3πn/2. Both exponents
are at least c|u|2/3 by (18). Fourier inversion of χ convolves with a rapidly decreasing function.
The part of this convolution shifting by more than |u|/2 costs OA (|u|−A ). Averaging proves the
assertion, since Rs ≥ c|u|.
Corollary 8. If a colouring starts at t and extends by inheritance, (19) holds with Ht in place
of Hs for every t > 0 with t ≤ s. It remains true with a multiplier of modulus at most one
measurable in Ht .
Proof. When Ht ⊆ Hs , the colours on Hs are known given Hs and the tower property applies.
Otherwise Ht lies in one final branch off Hs . More precisely, delete all edges of its tree at time
t in the final tree. All vertices of Hs stay together and project onto a single vertex of Ht . Every
vertex outside the one final branch containing Ht has this same projection. Projection means
the first point reached on the path into the connected subtree. Its colour equals the inherited
colour by induction on mergers. Thus X or 1 − X is at most B for the later core. On the good
event of Proposition 5, χ(X) = 0 for large |u|.

8


Proof of Theorem 2. Take√χ equal to one on [η, 1 − η]. On F let f denote the conditional
characteristic function of R(X − x) given Ht , with multiplier χ(X). We show
Z πn/√R
√ E
−πn/ R

[

2

1F f (z) − e−vz /2

]

dz −→ 0.

(21)

√
For |u| = |z| R ≥ R3/4 , (18) gives s ≥ t eventually. Corollary 8 makes the integral of the
first term there o(1), as is the Gaussian tail. For the remaining range use (9) at t. Removing
the cutoff costs at most Ce−c/B on the good event, and |u|B ≤ R−3/20 . Thus (20) bounds
2
the uncut function by e−cz there. The exceptional probability integrated over this range is
O(R1/4 ) err(R).
At fixed z the logarithm of the centred product, using the branch of the logarithm near one
for each factor, is
(
)
− 21 z 2 x(1 − x)RS + O |z|3 R3/2 BS .
This follows by expanding
each centred Bernoulli factor through degree two, uniformly in x.
√
Proposition 6 and RB → 0 in probability give convergence of the difference from the Gaussian
to zero in probability, hence in mean for the bounded functions. Conditional averaging is a
contraction
in mean absolute value. Domination proves (21). Fourier inversion at spacing
√
R/n now gives (5), since χ(k/n) = 1 on the tested sites and the omitted Gaussian tails tend
uniformly to zero.

7

From sampled distances to exact split counts

Define the expected measure
νn = n−1/3

n−1
X

ρn ( dx) = x(1 − x)νn ( dx).

An (k)δk/n ,

k=1

For integers a, b ≥ 1 sample two groups of a, b vertices independently with replacement. An
edge contributes to the distance between the two hulls precisely if the groups lie on opposite
sides. Thus
Z
(n)
xa (1 − x)b νn ( dx) = n−1/3 ELa,b −→ ELa,b ,
(22)
where the superscript refers to Tn and the limit uses M. To see continuity, the hulls are unions
of paths between group members, allowing repeated endpoints. The distance between paths
[i, j] and [k, l] in a real tree is
1
2

(

)

min(dik + djl , dil + djk ) − dij − dkl + .

This follows by contracting the two paths if disjoint and by the four point property if they
meet. Taking the minimum over path pairs is continuous in the sampled distance matrix. The
convergence in [3, Theorem 1.1] gives convergence in law of this matrix, and Lemma 4 gives
uniform integrability. In particular ρn converges weakly on [0, 1] to a finite measure ρ, by
polynomial approximation using b = 1. Let ν = ρ/(x(1 − x)) on the open interval.
Lemma 9. For every χ ∈ Cc∞ (0, 1), A > 0 and |u| ≤ πn,
Z

eiux χ(x)νn ( dx) ≤ CA,χ (1 + |u|)−A .

(23)

Proof. For a deterministic tree of size N the number of oriented sides with fraction in [a, 1 − a],
0 < a < 1/2, is at most diam(T )/(a(1 − a)) by the two sample identity in (22). This handles
bounded frequencies and, by Cauchy’s inequality and Lemma 4, bounds the normalized expected
√
contribution on any event of probability p by Cχ p.
9


For large |u| use Hs from (18). On (10), edges outside its internal tree, including joining
edges, have a side of fraction at most B. They contribute nothing. For internal edges take the
initial colourings given by their two sides in the core. Choose a > 0 so that the support of χ is
inside [2a, 1 − 2a]. If x ∈ [a, 1 − a], apply the simultaneous conditional bound in Lemma 7, or
its proof restricted to the good branch event. The number of these orientations is bounded by
the core diameter divided by a(1 − a). This diameter is known at time s and bounded by the
final diameter.
There may be many more edges with x < a. To keep their sum uniform in n we need a
factor x. Given the branch sizes on the good event, h/n ≤ x < a and
E[X1X≥2a ] ≤ Cxe−c/B .
Indeed the deterministic term uses the ordinary tail bound about the mean x. For each term
wi ξi condition on ξi = 1. The conditional mean increases by at most B < a/2, so the same tail
bound with a smaller exponent applies, and the term comes with probability x. Divide by 2a
to bound the probability. The sum of x over these orientations is bounded by the core diameter
divided by 1 − a, by the same two sample identity. Apply the complementary argument for
x > 1 − a. Finally discard the bad branch event by the first paragraph. This proves (23).
Proof of Theorem 1 except strict positivity. By weak convergence on the support of χ, the left
transform in (23) converges pointwise to that of χν. Rapid decay of the limit gives a smooth
density there by Fourier inversion. Exhausting the interval gives the symmetric nonnegative
density g of ν. On a neighbourhood of J take χ = 1. For large n the expression n2/3+j ∆j An (k)
equals
(Z
)
Z
]j
1 πn −iuk/n [ −iu/n
e
n(e
− 1)
eiux χ(x)νn ( dx) du.
2π −πn
The multiplier converges to (−iu)j and has modulus at most |u|j . Dominated convergence in
the integral of the absolute error gives uniformity in k.
R
For r ≥ 2 the limiting moment in (22) at a = b = r equals 01 [x(1 − x)]r g(x) dx even if ρ
has endpoint atoms. Normalizing gives a beta average of g. Its expansion is
(2r + 1)!
g ′′ (1/2)
EL
=
g(1/2)
+
+ O(r−2 ).
r,r
(r!)2
8(2r + 3)

(24)

Indeed, for the beta law with both parameters r + 1, the second and fourth central moments
are 1/(4(2r + 3)) and 3/(16(2r + 3)(2r + 5)), by integration. Taylor expand through the cubic
term on a symmetric neighbourhood of 1/2. The tails there omitted are exponentially small by
finiteness of ρ and Stirling’s formula. This proves (4).

8

Strict positivity

We need a source of cuts with initial fractions near any specified z ∈ (0, 1). At a fixed large
value of R, tree components are rare but still sufficiently frequent. The following comparison
keeps the rarity separate from the error in the local limit.
Lemma 10. Fix R > 0 and t = (R/n)1/3 . Conditional on the vertex partition of Gt , any
component of size m ≤ 3nt is a tree with probability at least cR > 0 for all large n. Given that
it is a tree, it is uniform. Both statements persist on additionally conditioning on the future
merger schedule.
Proof. The induced law is that of G(m, pt ) conditioned on connectivity. Fix a root and a
deterministic search order in depth first search. Every extra edge joins an ancestor to a
descendant. For a spanning tree T let P (T ) be the sum of depths. Summing the possible extra
edge weights in the Bernoulli graph law bounds the ratio of connectivity probability to tree
10


probability by EUm (1 − pt )−P (Um ) . Indeed each connected graph has one search tree and for
each candidate tree there are at most P (T ) possible extra pairs. Jensen’s inequality bounds the
expectation by E exp(2mpt D) for the depth D of a uniform vertex of Um . For a fixed vertex
other than the root the depth law at 1 ≤ j < m is
j

j+1 Y
(1 − i/m).
m i=2
To obtain it, order the j − 1 internal vertices of the path and use probability (j + 1)/mj for
a fixed path. The latter follows by contracting the path and summing trees weighted by the
endpoint choices at its contracted vertex using the Prüfer code, including the spanning path
√
case directly. The formula gives uniform exponential moments of D/ m at any fixed argument.
Since m3/2 pt = OR (1) the ratio is bounded. Uniformity follows from equal tree probabilities.
Future mergers use only the partition and the remaining crossing weights.
Completion of Theorem 1. Fix z ∈ (0, 1) and k = ⌊nz⌋. For t = (R/n)1/3 let E be the event
1.6nt ≤ m ≤ 3nt, and take
Im = {h ∈ Z : |h/m − z| ≤ R−1/2 }.
On E, for each h ∈ Im let ph be the conditional probability given Ht of final red size k when
any specified h core vertices are red. Set the tested minimum to zero off E. It depends only on
the batch sizes along the schedule
√ and h. For R large and then n large, Im stays in the interior
in fraction on E and |Im | ≥ m/ R.
For all sufficiently large fixed R,
n
lim inf E 1E √ min ph ≥ cz > 0.
n→∞
R h∈Im
[

]

(25)

To check the order of quantifiers, choose a minimizing h measurably on E and any colouring off E.
Along every sequence R → ∞, n/R → ∞, Lemma 3 gives P(E) → 1. The√Gaussian term in (5)
is bounded below uniformly by a positive constant depending on z, since | R(k/n − h/m)| ≤ 2
and x stays in a compact interior interval. Choose cz to be half that lower bound. Failure
of (25) at arbitrarily large fixed R would yield a contradicting diagonal sequence by taking n
arbitrarily large at each such R.
Now fix one such R. Conditional on the partition and future schedule, keep only the event
that the largest component at t is a tree. By Lemma 10 and independence of later endpoints
its contribution gives
[

An (k) ≥ cR E 1E

X

]

Bm (h)ph

h∈Im

]
√
m
≥ cR,z E 1E √ min ph
R h∈Im
[

by (3). Since m ≥ 1.6R1/3 n2/3 on E, (25) gives lim inf n2/3 An (k) > 0. Thus g(z) > 0. In
particular the central asymptotics in (2) follow.

9

Finite calculation

Here is an exact recurrence independent of the limiting argument. A state consists of a list
P
P of component sizes. Let W = i<j Pi Pj . Among the W ! orders of crossing edges let F (P )
count all future oriented sides of final size k, with multiplicity. For a state (a + b, Q) with one
distinguished component already coloured, let M (a, b, Q) count the orders giving final red size
k. The terminal values on one component are zero and 1a=k , respectively.

11


When a particular edge joining sizes a, b is first, d = ab edges become internal. Each order of
the surviving edges has e(W, d) = (W − 1)!/(W − d)! extensions. Thus, summing over unordered
pairs of positions of P with remaining list Q,
F (P ) =

X

[

]

ab e(W, ab) F (a + b, Q) + M (a, b, Q) + M (b, a, Q) .

In the marked recursion a pair c, d outside the distinguished component with remainder Q′
contributes cd e(W, cd)M (a, b, (c + d, Q′ )). Each single position c of Q with remaining list Q′
contributes
[
]
c e(W, (a + b)c) aM (a + c, b, Q′ ) + bM (a, b + c, Q′ ) .
Divide F (1, . . . , 1) by n2 ! for An (k). For instance the first three oriented counts on six vertices
are 3868808832000, 1886453452800, 1566219110400. The bisection probability uses half the
central expectation.
(( ))

n

Pmin (n)

Punif (n)

4
6
8
10

11/15
53951/90090
533239961/1035788325
453405002539399649/993928957446048624

3/4
5/8
35/64
63/128

The accompanying integer calculation checks all sizes through n = 18. Independent checks
use labelled merger histories through n = 6 and Prüfer words through n = 7. The Lean file
proves finite urn identities, the deferred generating product, the centred second moment, the
single factor Fourier loss on rational circle points, and energy inequalities. It proves the product
formula for conditional colour mixing after clearing denominators and evaluates the central
recursions for four and six vertices as well as the other two reported counts on six vertices. The
interpretation of the recursions as tree counts, the random graph estimates and the limiting
arguments are mathematical proofs in this paper.

References
[1] American Institute of Mathematics. Mathematical foundations of sampling connected balanced
graph partitions. June 2025 workshop, Section 2, Problem 2.6, question 23. http://aimpl.
org/connectedbalanced/2/.
[2] L. Addario Berry, N. Broutin and B. Reed. Critical random graphs and the structure of a
minimum spanning tree. Random Structures and Algorithms 35 (2009), 323 to 347.
[3] L. Addario Berry, N. Broutin, C. Goldschmidt and G. Miermont. The scaling limit of the
minimum spanning tree of the complete graph. Annals of Probability 45 (2017), 3075 to
3144.
[4] J. van den Berg and H. Kesten. Inequalities with applications to percolation and reliability.
Journal of Applied Probability 22 (1985), 556 to 569.
[5] M. Dwass. The total progeny in a branching process and a related random walk. Journal of
Applied Probability 6 (1969), 682 to 686.
[6] D. Gillman, J. Platnick and D. Randall. Splittable spanning trees and balanced forests in
dense random graphs. arXiv 2507.12707v5 (2026).
[7] T. E. Harris. A lower bound for the critical probability in a certain percolation process.
Proceedings of the Cambridge Philosophical Society 56 (1960), 13 to 20.

12
