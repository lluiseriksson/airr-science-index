# Power domination in random regular graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/](https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/ARR-2026-3TM7BVV2FG8YXA6R-v1.pdf](https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/ARR-2026-3TM7BVV2FG8YXA6R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3TM7BVV2FG8YXA6R` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave116v2
- **AIRR-RATING-1.4 Screening:** 7.73/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263tm7bvv2fg8yxa6r.v1](https://n2t.net/ark:/77985/a1arr20263tm7bvv2fg8yxa6r.v1)

## How to Cite

> Lluis Eriksson (2026). Power domination in random regular graphs. AIRR.SCIENCE, ARR-2026-3TM7BVV2FG8YXA6R (v1). https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/

```bibtex
@article{arr_2026_3tm7bvv2fg8yxa6r,
  author  = {Lluis Eriksson},
  title   = {{Power domination in random regular graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TM7BVV2FG8YXA6R (v1)},
  url     = {https://airr.science/papers/ARR-2026-3TM7BVV2FG8YXA6R/},
}
```

## Abstract

.65pt In a regular graph of order n and degree d, how many fewer sensors can we use if a monitored vertex can reveal its last hidden neighbor? We prove that on a uniform random graph the saving is \[ nd d (d+1+o(1)) \] as n tends to infinity and then d tends to infinity. A single parallel round achieves this precision. We determine the cost of a budget on the number of vertices revealed by propagation and the exponential growth of the number of solutions just above this cost. Rules using independent labels within radius o(n) lose an entire term of order n d/d. We also give explicit bounds at fixed degrees.

## Full Text

AIRR.SCIENCE · ARR-2026-3TM7BVV2FG8YXA6R v1 [Mathematics] 19 Dec 2026

RANDOM GRAPHS

/

COMBINATORIAL OPTIMIZATION

Power domination in random regular graphs
How much does propagation save?
Lluis Eriksson
In a regular graph of order n and degree d, how many fewer sensors can we use if a monitored
vertex can reveal its last hidden neighbor? We prove that on a uniform random graph the
saving is
)
n (
log log d + 1 + o(1)
d log d
as n tends to infinity and then d tends to infinity. A single parallel round achieves
this precision. We determine the cost of a budget on the number of vertices revealed
by propagation and the exponential growth of the number of solutions just above this
cost. Rules using independent labels within radius o(log n) lose an entire term of order
n log log d/d. We also give explicit bounds at fixed degrees.

1 The cost of monitoring
Power domination arose in the study of electric networks by Haynes et al. [1]. A set S of
seeds monitors its closed neighborhood N [S] immediately. Thereafter, a monitored vertex
with just one unmonitored neighbor can monitor it. Call such a move a force. The minimum
size of a successful S is the power domination number γP . Write γ for ordinary domination
and γ1 for the minimum allowing one parallel round of forces after the initial observation.
Daniela Ferrero asks in AIM Problem 2.4 [2] whether the cubic result extends to regular
graphs of other degrees. We take this to mean bounds on the typical minimum, as in Kang
and Wormald [3]. They obtained the cubic bounds 1/29.7 and 0.067801 in units of n. Our
bounds depend on d. We do not assert these same numbers for every degree or compute a
limiting density for each fixed d.
Let G be uniform on simple labelled regular graphs with nd even. All high probability
statements take n to infinity for fixed d. Estimates in d use
L = log d,

ℓ = log L,

R = ℓ2 /L2 .

All logarithms are natural. An assertion with error O(R) means that for every sufficiently
large fixed d the indicated event holds with probability tending to one, with an absolute
constant unless specified otherwise.

1


Lluis Eriksson

Power domination in random regular graphs

2 Results and approach
For 0 ≤ ρ ≤ 1 impose the additional constraint
|V \ N [S]| ≤ ρnL/d.
Write γP (ρ) and γ1 (ρ) for the constrained optima. Every vertex outside N [S] must be the
target of one force. Define
Aρ = L − 2ℓ +

3ℓ − 1 − ρ(ℓ + 1 − log ρ)
,
L

0 log 0 = 0.

Theorem 1. With high probability, simultaneously for 0 ≤ ρ ≤ 1,
dγP (ρ)
= Aρ + O(R),
n

dγ1 (ρ)
= Aρ + O(R).
n

Without any budget, both estimates hold with A1 . Also dγ/n = A0 + O(R), even for total
domination where each seed needs a seed neighbor.
In particular d(γ − γP )/n = (ℓ + 1)/L + O(R). To see why most of the saving comes
early, take any set realizing the unrestricted optimum. It must leave (L + O(ℓ))n/d vertices
unmonitored at first, as proved below. Almost this many can be left while arranging that
all have a witness for an immediate force.
Theorem 2. Fix u > 0 and 0 ≤ ρ ≤ 1. Let Z count successful sets of size at most
n(Aρ + u/L)/d under this budget. Then with high probability
d
log Z = uL + Ou (ℓ2 ).
n
The same estimate holds with just one parallel round. Both conclusions hold without a
budget using ρ = 1 in the size bound.
Theorem 3. Consider a common measurable rule at each vertex using only its rooted
neighborhood of radius o(log n) with independent identically distributed vertex labels,
invariant under rooted isomorphisms. The rule can depend on n, d. If it outputs a power
dominating set S with high probability, then for every fixed ϵ > 0 and all sufficiently large d,
with high probability
d|S|/n ≥ L − ℓ − log ℓ − ϵ.
There are rules of bounded radius with d|S|/n ≤ L − ℓ + od (1) with high probability, using
only one parallel round.
The gap between local and unrestricted placement is therefore (1 + od (1))nℓ/d. The
lower bound allows arbitrarily many propagation rounds after placement.

2


Lluis Eriksson

Power domination in random regular graphs

3 What has to be counted
Fix a prospective seed density x and put p = (1 − x)d . For much of the proof
dx = L − 2ℓ + O(ℓ/L),

(1)

p ∼ L2 /d.

A typical candidate leaves about np vertices unseen. We need unusually good coverage.
The exponent for reducing the unseen fraction to w ≤ 6L/d will be
F (x, w) = h(x) − p + g(w),

g(w) = w(1 + log(p/w)),

g(0) = 0,

(2)

where h denotes binary entropy. The first term counts the choices. The last two give the
leading terms in a binomial lower tail. The difficulty with using this estimate directly is
twofold. Coverage events for different choices are dependent, and the number of vertices
that can be forced is itself part of the optimization.
The lower bound. After exposing the seeds, look at the first 2nℓ/d forces. Their senders
cannot touch any still unseen vertex. The cost of this missing rectangle in the adjacency
matrix cancels the increase in g beyond L/d, to an error O(ℓ2 /d). This uses the conditional
pairing left after observing N [S].
The upper bound. We prescribe the distribution of the seed labels around a vertex.
The distribution keeps the correct marginal at each neighbor and suppresses the event of
no seed neighbor. In the second moment calculation we must control every coupling of two
such distributions. We prove that independent copies maximize the entropy functional.
The proof uses a cancellation of degree one and a separate estimate for nearly identical
copies. A local calculation in the resulting conditioned pairing then handles the forces.
The point of prescribing a full star. Counting just the pairs of colors at the ends of
an edge would fix the mean number of seed neighbors. The fraction with no such neighbor
depends on the entire distribution. We need both that fraction and the law seen by following
a stub. Sections 6 and 10 derive these two ingredients in the same counting model.

3


Lluis Eriksson

Power domination in random regular graphs

Ordinary domination and the first moment. The closed neighborhoods of a simple
regular graph form a family of n sets of size d + 1. The transversal estimate of Alon [4,
Proposition 2.1] gives γ ≤ n(1 + log(d + 1))/(d + 1). Indeed select vertices with probability
log(d + 1)/(d + 1) and add one vertex for each neighborhood missed. In random regular
graphs Duckworth and Wormald [5] bound the size of an independent dominating set,
while Hoppen and Mansan [9] study total domination. These conditions on seeds differ.
Independence forbids edges within the set, whereas total domination requires a seed neighbor
at every vertex.
There is a useful comparison with independent edges. Wieland and Godbole [6] and
Glebov, Liebenau and Szabó [7] prove concentration on two values for domination in G(n, pe )
√
in denser regimes. For example, the latter result assumes pe ≫ (log n)2 / n. For pe = d/n
and xn integral the expected number of dominating sets of size xn equals
(

)

i(1−x)n
n h
1 − (1 − d/n)xn
.
xn

Each outside vertex tests its own disjoint set of edges to the seeds. At fixed d the limiting
logarithm per vertex is
h(x) + (1 − x) log(1 − e−dx ) = h(x) − p + O(L4 /d2 )
in (1), since p = e−dx (1 + O(dx2 )). This rate increases on 0 < x < 1/2 by differentiation.
By (5) with ρ = 0 it changes sign at dx = A0 + O(R). The coincidence is at the precision
of the expansion. Neither this calculation nor the cited concentration results establish
existence in the regular model.
Stars and local decisions. The entropy criterion of Backhausz, Bordenave and Szegedy
[10, Theorem 1.11, p. 5] uses the same coupling comparison at radius one. Their conclusion
concerns typicality and entropy of the associated tree process. We give a direct finite pairing
proof of Lemma 3, including the estimate for a retained family. The choice of star law, its
comparison over all couplings and the force calculation occupy Sections 7 to 10.
Bal et al. [8] study zero forcing without the initial neighborhood step. For local placement,
Gamarnik and Sudan [11] obstruct local independent sets via coupled outputs of forbidden
overlap. We adapt the use of many outputs by Rahman and Virág [12] and the control
of successive additions to their union by Wein [13]. Here the obstruction counts vertices
missed by at least one set.

4


Lluis Eriksson

Power domination in random regular graphs

4 Exposure and the obstruction to long propagation
Use a uniform pairing of nd distinguishable stubs, d at each vertex. Interpret adjacency by
the existence of an edge. Multiplicity is ignored for forcing. Loops do not add unobserved
neighbors. Conditional on simplicity the law is the required one, and simplicity has
probability bounded away from zero for fixed d [14]. We prove high probability results
before conditioning. In exponential estimates for fixed d, write exp{n[f + on (1)]} for a
quantity of rate f . Rounding vertex counts affects only on (1) in the rate.
Lemma 1. With high probability every set of size at most 12nL/d spans at most CnL2 /d
edges for an absolute C. Also every successful set leaves at most 6nL/d vertices outside its
closed neighborhood.
Proof. Enlarge the set in the first assertion to size an with a = 12L/d. The probability of
j = ⌈CnL2 /d⌉ or more internal edges for a fixed set is at most
(and)2j
≤
2j j!(nd − 2j)j

(

e(and)2
2j(nd − 2j)

)j

.

This counts disjoint prescribed pairs. For C sufficiently large the bound beats exp(nh(a)).
For disjoint sets of size bn each with b = 3L/d, expose stubs of the first until exhausted.
On the sparsity event this takes at least ndb − CnL2 /d trials. Until the first hit on the
second set each trial has probability at least b of a hit. Thus the probability of avoidance
together with sparsity is at most
2

(1 − b)ndb−CnL /d+O(1) .
The exponent per vertex is at most −(9 + od (1))L2 /d while 2h(b) = (6 + od (1))L2 /d. If more
than 2bn vertices were initially unseen, the first bn forces would supply the first set and a
subset of the remaining unseen vertices the second. Indeed senders are distinct since each
has exhausted its unseen neighbors. They have no edge to the remaining unseen vertices.
Parallel rounds can be serialized by choosing one sender per target.
Denote this sparsity and coverage event by E. For a fixed S of density x expose all pairs
incident to it. Put W = V \ N [S] and w = |W |/n. Conditional on the number of crossing
pairs, their outside stubs form a uniform subset of the (1 − x)nd outside stubs. The residual
pairing is uniform.

5


Lluis Eriksson

Power domination in random regular graphs

Lemma 2. Under (1), the expected number of sets of density x with given w ≤ 6L/d that
succeed, counted only on E, has rate at most
F (x, w) −

2ℓ
(dw − L)+ + O(ℓ2 /d).
d

(3)

Here and below a rate upper bound is a bound on the limit superior, also valid along
converging densities with their limiting values.
Proof. The probability of at most wn misses increases with the number of stubs marked by
crossings. Use the maximum xnd as an upper bound on this number, marking extra stubs
uniformly if necessary. Equivalently mark stubs independently with probability x/(1 − x)
and condition on their total being its mean. This costs a polynomial factor by the binomial
mass at the mean. Before conditioning, the count of missed vertices is binomial with
parameters (1 − x)n and p′ = (1 − x/(1 − x))d . Thus the rate for that tail is at most
(

)

−(1 − x) D Ber(w/(1 − x)) ∥ Ber(p′ ) = −p + g(w) + O(L4 /d2 ).
Indeed p′ /p = 1 + O(dx2 ) and the expansion of the terms involving complements costs
O((p + w)2 ). The whole range is below the mean for large d.
Suppose dw > L, and set t = 2ℓ/d. For success there must be a set B ⊂ W of the first
tn targets, and a set T of tn distinct senders outside S and disjoint from W \ B. There are
at most exp{n[h(t) + wh(t/w)]} choices up to rounding. After exposure at S every vertex
of W still has d free stubs. On E at most CnL2 /d stubs in T have been used by S, and at
most that many internal edges of T occur. Thus avoiding W \ B in the residual pairing
costs a factor at most
2
(1 − w + t)ndt−2CnL /d+O(1) .
This bound holds conditionally on the exposed pairs for the joint event of avoidance and
sparsity. We do not condition the pairing on sparsity. The trial estimate applies until the
required number of trials or exhaustion, which cannot occur earlier on the joint event.
Now h(t) ≤ tL + O(ℓ2 /d), wh(t/w) ≤ t log(ew/t) = O(ℓ2 /d) and dt2 = O(ℓ2 /d). Adding
the rate h(x) for choosing S proves (3). For dw ≤ L the coverage estimate alone suffices.
V

senders T

other vertices
×

W

targets B

still hidden W \ B

Figure 1. Each sender reaches its assigned target and has no edge to the remaining hidden set.
A target may itself send later in the same sequence. The two rows order their vertices separately.

6


Lluis Eriksson

Power domination in random regular graphs

5 Locating the minimum
For a budget use w0 = ρL/d. Without a budget use w0 = L/d. Since g ′ (w) = log(p/w), g
increases up to 6L/d and its derivative at L/d is ℓ + od (1). Consequently the maximum of
the bound (3) over permitted w is at most
F (x, w0 ) + O(ℓ2 /d).

(4)

For the unrestricted problem there is a loss of at least ℓ|w − L/d|/2 away from L/d, before
the error. This follows by the tangent bound for the concave function g on both sides, using
the penalty in (3) on the right.
Write dx = L − 2ℓ + ξ/L with |ξ| ≤ C0 ℓ for a fixed sufficiently large C0 . Taylor expansion
gives, uniformly in ρ,
dh(x) = L2 − 3Lℓ + L + O(ℓ2 ),
dp = L2 − ξL + O(ℓ2 ),
dg(w0 ) = ρL(1 + ℓ − log ρ) + O(ℓ2 ).
Here we use ρ = 1 for the unrestricted problem. For example dh(x) = dx(L − log(dx) +
1) + O(dx2 ) and log(dp) = 2ℓ − ξ/L + O(L2 /d). Thus
dF (x, w0 ) = L2 (dx − Aρ ) + O(ℓ2 ).

(5)

Consequences. A successful set remains successful upon adding seeds, since a force can
be skipped if its target is already observed. The constraint on misses persists. Thus for
the minimum it suffices to exclude a single size with dx = Aρ − KR for a sufficiently large
absolute K, using (4), (5), the at most n + 1 possible miss counts and Markov’s inequality.
For the upper estimate on log Z in Theorem 2, apply the same bound at the largest allowed
size. In counting smaller
( ) sets one must account for multiplicity.( For
) i ≤ j ≤ n/2 each
n−i
j
successful i set has j−i extensions and each j set has at most i such subsets. Their
ratio is

( ) ( )
n
j

/ ni ≥ 1. Hence a factor n + 1 suffices.

The same calculation with the loss after (4) shows that all successful sets within KR of
A1 in scaled size dx leave (L + OK (ℓ))n/d unseen, with high probability. One may sum the
estimates over all integer sizes, since the exposure bounds are uniform on the stated ranges.
This will give the assertion about every optimizer once the upper bound is proved.

7


Lluis Eriksson

Power domination in random regular graphs

6 Prescribing every neighborhood
Use a fixed finite palette A and distinguish the d stubs at a vertex. The star of a
uniformly sampled vertex records its color C and the colors Y1 , . . . , Yd of the partner
vertices in uniformly permuted stub order. Thus its empirical law averages over vertices
and permutations. Multiple edges count with multiplicity and a loop supplies two entries.
For a law P invariant under neighbor permutations let λP denote the law of (C, Y1 ). Call
P admissible if also λP (a, b) = λP (b, a). Write H for entropy, D for relative entropy and ⊗
for independent product. Set
d
Σ(P ) = H(P ) − H(λP ).
2
We call the empirical law a type. It is feasible at n if realized by some coloring of some
pairing. We use 0 log 0 = 0 throughout.
Lemma 3. Let Xn count colorings of a uniform pairing with prescribed feasible type Pn .
Uniformly over such types,
log EXn = nΣ(Pn ) + Od,A (log(n + 1)).
Every admissible P has feasible approximations Pn with ∥Pn − P ∥1 = O(1/n) for all nd
even. Suppose that for every admissible law Q on stars with palette A2 whose two projections
are P ,
Σ(Q) ≤ 2Σ(P ).
(6)
For any feasible sequence Pn → P , let Yn count any subfamily of the colorings counted by
Xn , allowed to depend on the pairing. If EYn /EXn → 1, then
P{Yn ≥ 12 EYn } ≥ exp{−o(n)},

1
EYn = exp{nΣ(P ) + o(n)}.
2

Proof. Write k = (kb )b∈A for neighbor multiplicities with sum d. Let na,k be the prescribed
P
number of vertices of each unordered type and mab = k kb na,k . The requirements are
nonnegative integral counts summing to n, symmetry of m and even maa . Indeed mab stubs
at centers of color a request a partner of color b. Pairing them to the reverse class, or
internally on the diagonal, is necessary and sufficient.

8


Lluis Eriksson

Power domination in random regular graphs

Exact count and uniform errors. Let M (2j) = (2j)!/(2j j!), including M (0) = 1.
Assign the unordered types to vertices, then assign requests to stubs at each vertex. Choose
a bijection for each pair of opposite classes and a matching for each diagonal class. Every
marked pairing (a pairing and a coloring) determines all these choices uniquely. Consequently
(

Y
n!
d!
EXn = Q
Q
a,k na,k ! a,k
b kb !

)na,k Q

a<b mab !

a M (maa )

Q

M (nd)

.

(7)

Write wa,k = na,k /n, N = nd and λab = λPn (a, b) = mab /N . For integers 0 ≤ j ≤ N the
error in replacing log j! by j log j − j is at most 1 + log(N + 1). At zero it vanishes, and for
j ≥ 1 monotonicity on each unit interval gives
j log j − j + 1 =
Thus for even j,

Z j
1

log u du ≤ log j! ≤

Z j
1

log u du + log j.

| log M (j) − 12 (j log j − j)| ≤ 2(1 + log(N + 1)),

including zero. There are only boundedly many factorials to approximate. We keep the
stub multinomials inside the powers in (7) exact.
The first two factors have combined logarithm, up to Od,A (log(n + 1)),
nH(w) + n

X

d!
= nH(Pn ),
b kb !

wa,k log Q

a,k

since conditional on an unordered type the words are uniform. By symmetry of m, the log
of the last factor, to the same accuracy, is
1
2

X

(mab log mab − mab ) − 12 (N log N − N ) = − N2 H(λ).

a,b

For k colors and J possible unordered types the total absolute error is at most
(

1+J +

( )
k
2

)

+ 2k + 2 (1 + log(N + 1)).
( )

Indeed the vertex multinomial uses 1 + J factorials, and matching uses k2 factorials and
k + 1 matching counts. This proves the first assertion and applies unchanged with k = |A|2
to joint types with small or empty cells.

9


Lluis Eriksson

Power domination in random regular graphs

Approximation on the entire admissible sequence. In unordered coordinates an
admissible law solves Aw = b, w ≥ 0, with integral coefficients from total mass one and the
equalities of opposite stub masses. It is a finite convex combination of rational solutions.
Indeed if the columns on its support are independent, elimination gives a rational solution.
Otherwise take a nonzero null vector supported there. It has both signs by the mass
equation. Move along the vector in both directions up to the first zero coordinate in the
support. The original point lies between these two solutions of smaller support, so induction
proves the claim.
Write w = i θi wi in this form. Twice a common denominator of wi gives an even
block size Di with integral counts Di wi and even diagonal stub totals. Use ⌊nθi /Di ⌋ such
P
blocks for each i. The remaining r < i Di vertices have rd even because nd is even. Give
them one common color and request only that color. The combined counts are feasible by
(7), with error in normalized ℓ1 distance at most 2r/n (the removed and inserted masses).
Uniformly ordering neighbors preserves this distance. In particular a zero cell may receive
a bounded number of vertices.
P

Pairs and retention. An ordered pair of colorings on the same pairing is one coloring by
ordered pairs. At each stub read both partner colors together, using the same permutation
for the two words. Projecting the resulting type onto either coordinate gives exactly its
individual type. Hence EXn2 is the sum of (7) on the product palette over feasible Qn with
both projections Pn . There are at most (n + 1)J summands, with J the fixed number of
unordered types on that palette.
The largest Σ(Qn ) in this sum has limit superior at most 2Σ(P ). Otherwise a subsequence
of maximizers would converge, after extraction in the finite simplex, to an admissible coupling
of P with itself violating (6). The constraints pass to limits by linearity and entropy is
continuous even at zero. Thus
EYn2 ≤ EXn2 ≤ exp{2nΣ(P ) + o(n)},

EYn = exp{nΣ(P ) + o(n)}.

The second relation uses the assumed ratio. Put An = {Yn ≥ EYn /2}. Bounding the
contribution off An and applying the inequality of Cauchy and Schwarz gives
1
EYn ≤ E[Yn 1An ] ≤
2

q

EYn2 P(An ).

Thus P(An ) ≥ (EYn )2 /(4EYn2 ) ≥ exp{−o(n)}, as claimed.

10


Lluis Eriksson

Power domination in random regular graphs

7 A distribution with few misses
We work under (1). The center is an independent Ber(x) bit, with one denoting a seed. We
prescribe a law P∗ for its d neighbors. Every individual neighbor must have mean x. We
want the probability of the all zero word to be β, with 0 ≤ β ≤ L/d. The construction
treats even the centers in the seed set this way.
Let ν = Ber(x) and choose c ∈ [0, 2p] solving
(1 − x + cx)d − c = (1 − c)β.
The difference of the two sides is positive at zero and negative at 2p, since (1 − x + 2px)d =
p(1 + O(Lp)). In particular
c = p − β + O(Lp2 ).
Set fu (b) = 1 − u(b − x)/(1 − x) for a bit b and put
r(b) =

Q

j fc (bj ) − c

j f1 (bj )

Q

1−c

,

P∗ = r ν ⊗d .

(8)

This subtracts mass only at the zero word from the product with parameter x(1 − c) before
normalizing. The zero mass is exactly β. Each fu has mean one, and integrating out all
but one bit in (8) leaves the constant one. Thus P = ν ⊗ P∗ is a valid star law with edge
law ν ⊗ ν.
Lemma 4. Writing D = D(P∗ ∥ν ⊗d ), one has
Σ(P ) = h(x) − D,

D = p − g(β) + O(Lp2 ).

Proof. The first identity follows from the one bit marginals. On nonzero words the log
density is affine in the number of ones. That number has expectation dx and is zero on the
omitted word. Therefore
D = β log(β/p) − (1 − β) log(1 − c)
+ dx log(1 − c) + d(1 − β − x) log(1 + cx/(1 − x)).
The second line is O(Lp2 ) by cancellation of the terms linear in c up to O(dxβc). The first
line is β log(β/p) + c + O(p2 ). This proves the claim including β = 0.
We next show that the small gain needed to make Σ(P ) positive suffices even after
accounting for correlated choices of two seed sets.

11


Lluis Eriksson

Power domination in random regular graphs

8 A comparison for pairs of stars
Let π be any coupling of ν with itself, with π(1, 1) = χ. Let ω be any law on bit pairs and
define
|χ − x2 |
θ=
,
Φ(θ) = (1 + θ)d − 1 − dθ.
(1 − x)2
For d independent pairs of law ω, read the two resulting words as the two rows of a matrix.
Write M (ω) for the expected product of their r values and M1 (ω) for the expectation using
only the first word.
Lemma 5. Uniformly over these laws, for large d,
log M1 (ω) ≤ d2 D(ω∥π),
log M (ω) ≤ d2 D(ω∥π) + (1 + O(Lp))p2 Φ(θ).

(9)

A zero expectation gives a trivial bound. We need only consider ω supported on the support
of π.
Proof. Put Auv (ω) = Eω fu (Y )fv (Y ′ ). With τ = (χ−x2 )/(1−x)2 , we have Auv (π) = 1+uvτ
and
(1 − c)2 M (ω) = Adcc − cAdc1 − cAd1c + c2 Ad11 .
(10)
At π the coefficient of
and

( )
d
j

τ j on the right is (cj − c)2 . In particular the linear term vanishes,
M (π) ≤ 1 +

c2
Φ(θ).
(1 − c)2

Also M1 (π) = 1 and its first variation vanishes, by the one bit marginal property.
Localizing the comparison. Since r ≤ (1 + cx/(1 − x))d /(1 − c), either logarithm is
at most O(Lp). We may assume D(ω∥π) ≤ CLp/d for a sufficiently large constant. Let
∆ = ∥ω − π∥1 . Then
D(ω∥π) ≥ c0 ∆2 /x,

∆=O

(q

)

xLp/d ,

d∆ = od (1).

(11)

Indeed the three cells other than (0, 0) have π mass at most 2x in total. The entropy
P
dominates i (ωi − πi )2 /(2 max(ωi , πi )) by Taylor’s inequality, omitting common zeros. On
the three cells the absolute differences sum to at least ∆/2. Cauchy’s inequality gives a
lower bound ∆2 /(8(2x + ∆)). Since Lp/d = o(x), this implies (11).

12


Lluis Eriksson

Power domination in random regular graphs

Derivative bounds. Use derivatives along π + ς(ω − π) for 0 ≤ ς ≤ 1. At ς = 0
the derivative of (10) would be zero if all factors Ad−1
uv were replaced by one. Indeed
fc − cf1 = 1 − c pointwise. To bound the difference, use
(

|A′uv | ≤ C(u + v)∆,

)

|(1 + uvτ )d−1 − 1| ≤ uv (1 + θ)d − 1 .

The first bound subtracts a constant in the integrand, and the second follows by expansion.
Hence, with U = (1 + θ)d − 1,
|M ′ (π)| ≤ Cdc2 U ∆.
Throughout the segment, Ad−2
and both mixed powers are bounded because dcθ = o(1)
cc
and d∆ = o(1). The last power Ad−2
is O(1/p) since θ ≤ x/(1 − x). For ∆ > 0 the
11
four contributions to the second derivative divided by d2 ∆2 are bounded respectively by
constants times
c2 , c, c, c2 /p.
Thus |M ′′ | ≤ Cd2 p∆2 . The same bound for M1 follows by using v = 0 in the two terms for
the first word.
Absorption. As dxp = o(1), the quadratic remainders cost at most (d/4) D(ω∥π) by (11).
Using log y ≤ y − 1 proves the first assertion. For the other, the linear term after paying
the remaining entropy costs at most
(

)

c0 d 2
z ≤ C ′ dxc4 U 2 .
sup Cdc U z −
4x
z≥0
2

For dθ ≤ 1, U 2 = O(Φ(θ)) by the quadratic term of Φ. For dθ ≥ 1 that term gives
Φ(θ) ≥ dθ/4, so U 2 = O(Φ(θ)/p) using U ≤ 1/p. The cost is therefore O(Lp3 Φ(θ)).
Together with c ≤ p + O(Lp2 ) this proves (9).
Why the precision matters. For example, when χ = x2 the law of the two center bits
is independent. Even in this case their neighboring pairs may depend on the center pair.
The cost dJ/2 defined on the next page pays for precisely this possibility. At independence
(9) has no additional error because Φ(0) = 0.
The absence of a term linear in τ is essential. An additive estimate of size od (p) alone
would leave an exponential error in the second moment for every fixed d.

13


Lluis Eriksson

Power domination in random regular graphs

9 All overlaps
Proposition 1. Under (1), if h(x) − D ≥ ℓ2 /d, then (6) holds for the star law in (8) for
all sufficiently large d.
Proof. Let Q be an admissible coupling as in (6), and let π denote the law of its pair of
centers. Given center pair z, let Rz be the law of the d neighbor pairs and ωz their common
P
marginal. The edge symmetry gives z πz ωz = π. Write
I = D(π∥ν ⊗ ν),

J=

X

πz D(ωz ∥π),

C∗ =

X

z

πz D(Rz ∥ωz⊗d ).

z

All sums ignore null centers. The edge entropy is 2H(π) − J. The star entropy is H(π) +
d(H(π) − J) − C∗ . Hence
Σ(Q) = 2h(x) − I − dJ/2 − C∗ .

(12)

Apply D(R∥R0 ) ≥ ER log f − log ER0 f with R = Rz , R0 = ωz⊗d and f the product of the
two r values. This inequality is nonnegativity of relative entropy after tilting. The product
is positive on the sampled words by the required marginals. The first term averages to 2D.
By (9), putting U∗ = (1 + CLp)p2 Φ(θ) for a suitable constant,
C∗ + dJ/2 ≥ 2D − U∗ .
Using just one r and the first assertion of Lemma 5 also gives C∗ + dJ/2 ≥ D. Thus it is
enough to prove
I ≥ min(D, U∗ ).
(13)
Small overlap. If χ ≤ x/4, the single cell (1, 1) gives I ≥ (χ − x2 )2 /(2 max(χ, x2 )) by
the same scalar entropy bound as in (11). Since Φ(θ) ≤ (dθ)2 edθ and dθ ≤ (1/4 + o(1))L,
we have U∗ ≤ od (1)I because xp2 d2 edθ = o(1). This includes independence, where both
sides vanish.
Larger overlap. Let χ ≥ x/4 and z = d(x − χ). In this range θ is positive with
p2 (1 + θ)d = (1 − 2x + χ)d ≤ pe−z .
Thus U∗ ≤ (1 + O(Lp))pe−z . Grouping the other three cells in the relative entropy gives
I ≥ χ log(χ/x2 ) − χ + x2 ≥ (1/4 − o(1))p. This settles z ≥ 2.

14


Lluis Eriksson

Power domination in random regular graphs

For 0 ≤ z ≤ 2, conditioning one bit on the other gives
h(x) − I = xh(z/(dx)) + (1 − x)h(z/(d(1 − x))) ≤ 2h(z/d).
For z ≤ 20ℓ/L this is O(ℓ/d), so I ≥ D by hypothesis. For 20ℓ/L ≤ z ≤ 2 it is O(L/d). Here
D ≥ p − (1 + o(1))Lℓ/d by Lemma 4. Thus I ≥ p − (2 + o(1))Lℓ/d, whereas 1 − e−z ≥ z/3
gives U∗ < I. This proves (13) and the proposition.

10 Forcing in the prescribed pairing
Take β = min{w0 , (L − 4ℓ)/d}. Then g(w0 ) − g(β) = O(ℓ2 /d) by the derivative on the
short interval where they differ. Fix d sufficiently large. Use P = ν ⊗ P∗ from (8) and a
feasible sequence Pn → P from Lemma 3. We count original colorings that can be repaired
by adding at most ηn seeds, where η = d−5 . All limits in this section are first in n.
Which probability measures enter the count. Let Cn (G) be the set of binary colorings
b is uniform over all
of type Pn on a pairing G, so Xn (G) = |Cn (G)|. The planted law P
n
pairs (G, σ) with σ ∈ Cn (G). For any property R of marked pairings, direct summation
gives
P P
X
EYn
G
σ∈Cn (G) 1R (G, σ)
b
,
Yn (G) =
1R (G, σ).
Pn (R) =
=
P
EXn
G Xn (G)
σ∈Cn (G)
Here E uses uniform pairings. The planted marginal on G weights it by Xn (G). The ratio
in this identity is exactly the one required in Lemma 3.
Sampling and the limiting tree. Under the planted law, choose the vertex types and
then the stub requests uniformly as in (7). Given these choices, the bijections and diagonal
pairings are independent and uniform. Indeed their product count in (7) is constant over
the assignments and the construction is bijective.
(n)

Write wa,k for the unordered type frequencies, with limit wa,k . The root of the limiting
tree draws its type from w. At a center of color a, follow a request for b. The new center
has color b and draws its vector with probabilities
Tab (k) =

ka wb,k
.
dλP (b, a)

Use one request for a on the entering edge and branch on the remaining requests. Each
draw uses fresh randomness given the two colors. The denominator sums the numerators
and is positive since λP = ν ⊗ ν and 0 < x < 1.

15


Lluis Eriksson

Power domination in random regular graphs

Convergence for one and two roots. We justify this construction at any fixed depth
h. Condition on any assignment of types and requests. Start at one uniform vertex or at
two independent uniform vertices, allowing coincidence with probability 1/n in the second
case. Expose all requests from depths below h in order of distance, leaving out the entering
stub. One may order the remaining requests at each vertex by an independent uniform
permutation. There is a constant C = C(d, h) bounding the numbers of discovered vertices
and pairing queries together, even with two roots.
Write mba = ndλPn (b, a). All four pool sizes are at least κn for large n, with κ > 0
depending on the fixed law. Given the history, the partner for a request from a to b is
uniform among the unused stubs at b requesting a, excluding the querying stub itself on a
diagonal. This follows by counting completions of the remaining bijection or matching. The
denominator differs from mba by at most 2C + 1. At most dC candidates are at discovered
vertices. Thus a collision, including a loop or a second visit by the other exploration, has
conditional probability Od,h,P (1/n).
Before any collision, the probability of finding a fresh center of vector k in that query is
(n)

(n)

ka wb,k
ka nwb,k + Od,h (1)
=
+ Od,h,P (1/n).
mba + Od,h (1)
dλPn (b, a)
Only discovered vertices have been removed from the numerator. The estimate is additive
and covers vanishing cells. The finite list of probabilities converges uniformly over histories to
Tab . Root types have law w(n) , independently for two draws with replacement. Multiplying
successive conditional probabilities over the bounded exploration, and summing over the
finitely many type histories, proves convergence to the stated tree, or to two independent
copies. For induced balls one can explore one level further and restrict. The argument is
uniform in the initial assignment.
For any local indicator let Fn be its vertex average and f its tree probability. Sampling
b F → f and E
b F 2 → f 2 , since conditional on the
the roots with replacement gives E
n n
n n
marked pairing the chance both draws qualify is Fn2 . Thus the variance tends to zero and
Fn → f in probability. In particular initial misses and failures after one round are covered,
since radius three determines both.

16


Lluis Eriksson

Power domination in random regular graphs

A witness for one immediate force. The limiting fraction of initial misses is (1 − x)β ≤
w0 . Suppose first that β > 0 and condition the limiting root to be missed. Its center and
all its requests have color zero. Let pj be the probability of j ones under P∗ . At an adjacent
vertex the incoming edge uses one request for zero. By T00 its number K of seed neighbors
has law
(d − j)pj
β
P(K = j) =
,
P(K = 0) =
=: ζ.
d(1 − x)
1−x
This uses independence of the center under P and j jpj = dx. For this neighbor to
force the root immediately it must have K ≥ 1 and every other neighbor must be initially
observed. Given K = j ≥ 1 there are d − 1 − j further unseeded neighbors. Each is reached
by another edge of colors (0, 0) and is missed with probability ζ, independently by the tree
construction. Hence the success probability of one branch is
P

ψ=

(d − j)pj
(1 − ζ)d−1−j ≥ (1 − ζ)d .
j=1 d(1 − x)

d−1
X

The root type is fixed by the conditioning, so its d branches are independent. The conditional
failure probability is at most
(1 − ψ)d ≤ exp{−d(1 − ζ)d } ≤ exp{−L4 /2},
since dζ ≤ L − 4ℓ + od (1) and dζ 2 = od (1).
Retaining colorings. Let W be the initial misses and U the vertices still unseen after
one round. For β > 0 the limiting proportion of U is at most exp{−L4 /2} < η/3 for large d.
Add U as seeds, then add enough remaining misses to meet the budget. This costs at most
(

|U | + |W | − ⌊nw0 ⌋

)
+

.

The second term divided by n tends to zero in planted probability even if the limiting
missed fraction equals the budget. Adding seeds keeps every initial observation. Each old
force whose target is still hidden remains legal, as all other neighbors are observed. Thus
the enlarged set succeeds in one round.

17


Lluis Eriksson

Power domination in random regular graphs

When β = 0 we avoid conditioning on a null event. The fraction of vertices with no seed
neighbor, including any such seeds themselves, is prescribed by Pn and tends to zero. Add
a neighbor of each such vertex, allowing a loop to supply that neighbor in a pairing. Every
vertex now has a seed neighbor, so total domination holds.
In either case take R to mean that the indicated repair is possible with at most ηn
b (R) → 1. Hence EY = (1 − o(1))EX . If
additions. The preceding estimates give P
n
n
n
2
Σ(P ) ≥ ℓ /d, Proposition 1 and Lemma 3 give an event Dn of uniform pairing probability at
least exp{−o(n)} on which at least exp{nΣ(P ) − o(n)} original colorings admit the repair.
From many marked pairs to typical graphs. Let Dn be the distance to Dn in switches
that rematch two pairs. The distance is finite since a desired pair can be installed by
switching its two incident pairs without disturbing already installed pairs. Expose the
partner of the first remaining stub successively. Completions for two possible partners
correspond bijectively by switching the exposed pair with the pair of the other candidate.
The distances differ by at most one. Thus the conditional expectation martingale has
increments bounded by one over nd/2 steps. Azuma’s inequality gives
P{|Dn − EDn | ≥ an} ≤ 2 exp(−a2 n/d) (a > 0).
Since P(Dn = 0) ≥ exp{−o(n)}, the mean is o(n), and Dn ≤ ηn with high probability.
Choose one nearby pairing in Dn for the given graph. To each repaired set add the at
most 4ηn vertices touched by the switches. At every vertex outside this set of endpoints
all incident edges are unchanged. Initial observations therefore persist. A force to a still
hidden target persists even if its sender is an endpoint, since any new neighbor of the sender
is seeded. For total domination also add a current neighbor for each endpoint. All other
vertices retain their seed neighbors.
The original seed density is Pn (C( =) 1) → x and at most (1 + 4 + 4)ηn seeds were added.
P
Each final set has at most j≤10ηn nj originals since all changes were additions. The sum
is at most exp{nh(10η)} by the binomial bound. Thus with high probability the number
Nn of resulting distinct sets satisfies
|S| ≤ n(x + 10η) (S resulting),

log Nn
≥ Σ(P ) − h(10η) − on (1).
n

(14)

Only now do we condition on simplicity, which preserves this high probability conclusion.

18


Lluis Eriksson

Power domination in random regular graphs

11 Completing the estimates
By Lemma 4, (5) and the choice of β,
dΣ(P ) = L2 (dx − Aρ ) + O(ℓ2 ).
For the upper bound in Theorem 1 take dx = Aρ + KR with a sufficiently large absolute
K. Then dΣ(P ) ≥ ℓ2 , so (14) applies, and the extra 10dη in scaled size is o(R). When
ρ = 0 this gives the claimed total domination estimate as well. For Theorem 2 take
dx = Aρ + u/L − 11dη. Then dΣ(P ) = uL + Ou (ℓ2 ) > ℓ2 for large d. The repairs fit in the
size allowance and dh(10η) = o(1). Equation (14) now supplies the required lower bound
on the number, proving Theorem 2 together with Section 5.
The constants above can be chosen uniformly over ρ. For simultaneity in Theorem 1,
use a finite grid depending only on d for which consecutive values of Aρ differ by at most
R. Apply monotonicity of the constraint and continuity of Aρ between grid points. This
proves Theorem 1.

12 Local placement
The rule for the upper bound of Theorem 3 uses independent seeds of probability
s=

L − ℓ + 5ℓ/L
,
d

q = 1 − s.

It then adds as seeds the vertices that would still be unseen after one round. This is a rule
of radius three. On a tree, given that the root is missed, a neighbor can force it when all
d − 1 children are initially monitored and at least one is a seed. This has probability
(1 − q d )d−1 − (q − q d )d−1 .
In fact dq d = L − 5ℓ + o(1), so the first term is (1 + o(1))L5 /d. The second is at most q d−1 =
O(L/d). The conditional failure probability over the d branches is at most exp(−L5 /2) for
large d. Frequencies of bounded neighborhoods converge to their tree probabilities by the
one and two root argument of Section 10 with one color. Independent labels on disjoint
trees give independent decisions. This proves the upper bound.
For the converse, a single local output with small density would yield a family of sets on
the same graph with carefully limited additions to their union. We show that such families
leave too many vertices unobserved. This will use only the very rough coverage part of
Lemma 1.

19


Lluis Eriksson

Power domination in random regular graphs

√
Lemma 6. Fix ϵ > 0, set k = ⌈L/ ℓ⌉, δ = ℓ + log ℓ and a = (L − ℓ − log ℓ − ϵ)/d. For large
d, with high probability there are no k successful sets Si of densities at most a satisfying,
for 2 ≤ i ≤ k,
[
δ/d ≤ |Si \
Sj |/n ≤ (δ + 2)/d.
(15)
j<i

√
Proof. The union U has density u ≤ a + k(δ + 2)/d = O(L ℓ/d). The logarithmic count
per vertex for candidate families is at most
h(a) + (k − 1)h((δ + 2)/d) + kumax log 2 + on (1) ≤ (1 + od (1))kLℓ/d + on (1),
where umax = a + k(δ + 2)/d. Each set can choose its√old part arbitrarily in the previous
union. The first cost O(L2 /d) and the last cost O(kL ℓ/d) are both negligible here.
Simultaneous misses. Color vertices in U by their nonempty membership patterns. For
each stub outside U record the color it hits, or the empty pattern for an outside partner.
Given the totals, this is a uniform arrangement by symmetry. For a color of density σ
among all vertices, its recorded total is at most σnd. Replace empty patterns uniformly by
extra colors to reach exactly these maxima for all colors, possible since u < 1/2. This can
only decrease misses. The augmented arrangement is uniform by permutation symmetry.
It has the law of independent patterns with probabilities σ/(1 − u) and the remaining
probability on the empty pattern, conditioned on the exact mean totals. Dropping this
conditioning costs at most a polynomial in n by Stirling’s formula, since d and hence the
number of patterns are fixed.
Before conditioning, an outside vertex misses Si with probability at least
(1 − a/(1 − u))d = (1 + od (1))eϵ Lℓ/d.
Given a miss of Si , the probability of missing a later Sj is at most e−δ , since each independent
draw still has probability at least δ/d of hitting the fresh part of Sj . Thus by the first two
inclusion and exclusion terms the probability of at least one miss is at least
(1 − ke−δ )k(1 − a/(1 − u))d = (1 + od (1))keϵ Lℓ/d.
On E, success requires at most 6knL/d outside vertices with any miss. For independent
draws the count is binomial on (1 − u)n vertices. This cutoff is a vanishing fraction of its
mean as d grows. The lower tail has rate at most −(1 + od (1))keϵ Lℓ/d, by the binomial
entropy bound. It beats the family count, proving the lemma.

20


Lluis Eriksson

Power domination in random regular graphs

Producing the forbidden family. We complete Theorem 3. For fixed d let yn be the
inclusion probability on the infinite regular tree. In the random graph the output density
differs from yn by on (1) in probability. Indeed a ball of twice the radius has size no(1) and
the chance of a collision in its exposure is n−1+o(1) . Two random vertices have disjoint tree
neighborhoods with probability tending to one. The argument applies to any fixed number
of jointly sampled labels per vertex, independent across vertices, and any Boolean function
of the corresponding root decisions.
If the claimed lower bound fails for some ϵ > 0 and arbitrarily large fixed d, pass to a
subsequence in n for each such d with yn ≤ (L − ℓ − log ℓ − 3ϵ/4)/d. By Theorem 1 we also
have yn ≥ L/(2d) eventually. Apply Lemma 6 with ϵ/2. Keep the first field of labels and
construct successive fields by independently resampling each label of the first field with a
common probability α, using fresh randomness at each stage. The probability on the tree
that the new output includes the root but all earlier outputs omit it is continuous in α, by
finiteness of the radius. At zero this probability is zero. At one it is at least
yn (1 − kyn ) > (δ + 1)/d.
Choose α at each stage to attain (δ + 1)/d. All fields individually have the required
independent law. By concentration of their joint frequencies the sets obey (15) and the size
bound with high probability. They also all succeed with high probability, a contradiction.

S1
outside
vertices

S2
S3
previous union

fresh part

Figure 2. The old part of each new set can be arbitrary. The fresh part makes simultaneous
misses sufficiently rare for the count in Lemma 6. The widths are schematic.

21


Lluis Eriksson

Power domination in random regular graphs

13 Bounds at a fixed degree
Here are two formulas that require no large degree approximation. For 0 < b < 1 put
a = (1 − b)/2 and let v > 0. For a seed probability s ∈ (0, 1) put q = 1 − s and m = d − 1.
Proposition 2. If b(1 + 2/d) < 1 and
(2a2 + 4abv + b2 v 2 )d < a4a b2b v 2db ,

(16)

then γP /n > b/d with high probability. Starting at x0 = q, iterate
ui = qxm
i ,

xi+1 = q (1 − (1 − ui )m + (xi − ui )m ) .

(17)

For each fixed i and ϵ > 0, with high probability γP /n ≤ s + qxdi + ϵ.
Proof. A successful set of size j ≤ bn/d initially monitors r ≤ (d + 1)j < (a + b)n vertices.
Stop when (a + b)n vertices have been observed. The seeds and the (a + b)n − r senders
are distinct and inside, with no neighbors outside. Their number is at least an. Thus there
is a partition of proportions a, b, a with no edges between the outer classes, up to bounded
rounding.
Use the counting in (7) for edge proportions alone. For vertex proportions µ = (a, b, a) and
symmetric directed edge proportions E with marginals µ, the rate is H(µ)−(d/2) D(E∥µ⊗µ).
Indeed one may assign neighbor colors to the stubs of each color in all multinomial ways,
then match as in (7). Tilt the product measure on allowed pairs by weights v at each middle
endpoint. The normalizer is Z = 2a2 + 4abv + b2 v 2 . Nonnegativity of relative entropy gives
D(E∥µ ⊗ µ) ≥ 2b log v − log Z. Now (16) gives strictly negative rate even after summing
polynomially many types.
For the other direction, use independent seeds. In a tree branch keep the parent
unobserved and unseeded. Count a seed as sending at time zero. By time i the branch root
has failed to send to its parent with probability xi and is itself unobserved with probability
ui . The latter event requires no seed at the root and no message from its children. To
send by the next round a nonseed needs all children observed and at least one to have
sent. In this calculation each child ignores help from the root. This is exact until the first
child sends. Even afterwards a nonseed root cannot force a child while the parent and that
child are both unobserved. Independence gives (17). At the unrestricted root the miss
probability is qxdi . Add all misses as seeds and use local convergence as in Section 12.

22


Lluis Eriksson

Power domination in random regular graphs

14 Finite certificates
In the table B = 1000b, V = 1000v, S = 1000s. Each row proves
B
γP
S
1
<
<
+
1000d
n
1000 1000000
with high probability. The cubic row is included to calibrate the formulas. Both cubic
estimates of Kang and Wormald are stronger.
d

B

V

S

rounds i

107 xbi

3
4
5
6
7
8
10
12
16
20
30
50

69
145
211
267
315
356
423
475
551
605
691
779

519
542
566
588
609
629
664
693
738
771
824
878

86
97
99
98
96
93
88
83
74
67
55
41

180
53
43
40
35
51
30
24
25
21
13
10

31700
190131
168837
270240
24984
114560
26564
2716415
4515
3129250
636
7558010

For (16) raise both sides to power 1000 and clear denominators. For (17) start at q and
round each new value upwards to the grid of step 1/107 . The map is nondecreasing on [0, 1].
With u = qxm its derivative divided by qm is
(

)

(x − u)m−1 + u′ (1 − u)m−1 − (x − u)m−1 ≥ 0.
The map takes 1 to q. Thus xbi ≥ xi and in each row q xbdi < 1/1000000. A positive lower
bound at every d ≥ 3 follows from (16) by taking v = 1 and b sufficiently small, since at
zero the limiting comparison is 2−d < 1/4. The upper formula already gives a bound below
one at i = 0.
Reproducing the table. The attachment Wave116Checks.zip in this PDF contains the
source and exact certificates. The next page lists the results checked by Lean and explains
how to replay the checks.

23


Lluis Eriksson

Power domination in random regular graphs

15 Verification record
Save Wave116Checks.zip from the attachments panel of this PDF or extract it with
Poppler’s pdfdetach. Unzip it into an empty directory and run bash replay.sh there.
The archive includes checksums, the toolchain pin and a guide in VERIFICATION.md. The
replay uses Python 3.12.3, pytest 9.2.0 and Lean 4.36.0 (commit 611c117bfaf7). The Lean
source imports only Init, with no Mathlib dependency.
Lean theorem index. All 39 theorems below are in the namespace Monitoring of
Monitoring.lean. The script builds with warnings as errors, compares the output of
#print axioms in Audit.lean with axioms.txt, and runs leanchecker in ordinary and
fresh modes. The only dependencies reported are drawn from propext, Quot.sound and
Classical.choice.
Names

Content

lengthEq, grow, spent, disjoint,
distinct, takePrefix, noEdge,
sendersCount, separatorSize

Trace lengths, exhaustion of senders, distinctness
within each list, prefixes, missing edges and
separator arithmetic.

startRepair, senderRepair,
traceRepair, oneRoundRepair,
switchEdits, switchStart,
switchRepair

Persistence of initial coverage, simulation of forces
to still hidden targets and parallel repair for
relations with the prescribed edits.

remainderParity, cauchyList,
splitSum, squareMono, paleyZygmund

Parity after removing an even block and the finite
list inequality used at half the mean in Lemma 3.

mixLinear, aveLinear, aveScale,
tensorPower, tensorMul, tensorTilt,
fourTerms, oneBit, twoBits,
cancelLinear, absorb

Rational product expectations, the numerator in
(10), bit identities, the square coefficient and a
quadratic inequality.

separatorPolynomial,
budgetCoefficient

Formal polynomial identities for (16) and (5),
treating logarithms as variables.

powerMono, powerIncrement,
silentBound, branchMono, rounding

Monotonicity in (17) on the rational unit interval
and comparison with an upper sequence under
the stated range and step hypotheses.

For example, paleyZygmund gives ( i xi − N t)2 ≤ |{i : xi ≥ t}| i x2i for a list of N
P
rationals when 0 ≤ N t ≤ i xi and t ≥ 0. Use the list of retained counts over uniform
pairings. Entropy estimates, probability limits, concentration and Theorems 1 to 3 are
proved on paper.
P

P

24


Lluis Eriksson

Power domination in random regular graphs

Exact arithmetic. The script verify.py reconstructs certificate.json byte for byte
from exact.py. The arithmetic uses integers, rational fractions and integer powers. A
syntax check rejects floating or complex literals, true division and the exponentiation
operator. The 55 tests in test_exact.py run with warnings as errors. The certificate has
six fields.
• bounds gives the twelve rows in Section 14. For each row the code checks the separator
size condition, compares the rational powers in (16) and checks each rounded step in
(17) up to the first certified stopping time.
• atlas compares sequential reachability with parallel closure for 33866 choices of graph
and seeds on the 1099 labelled simple graphs of orders one to five. It also checks
repair and compares minima after a single edge edit.
• stars compares (7) before division by M (12) with direct enumeration for four cubic
vertices. Each of the 10395 pairings is tested with 16 binary and 24 bijective four color
assignments, giving 415800 colored pairings. For the 139106 distinct assignments of
colors and stub requests that occur, the code checks the product count of compatible
pairings in Section 10.
• moments compares direct summation over bit pairs with (10) at 32 rational inputs.
• laws checks 63 rational triples (d, x, c) for the tilt, size bias and branch bound in
Section 10.
• blocks checks feasibility and approximation error for 2440 combinations of rational
laws and admissible orders, including orders just below and above three full blocks.
A separate test on four vertices of degree two projects each joint type of two binary
colorings. It compares the count obtained by (7) with the sum of squares of individual
type counts over all 105 pairings. Retaining only colorings successful in one round gives a
further check of the probability inequality in Lemma 3. These are finite calculations. The
Lean proofs are independent of their implementation.

16 Discussion
The saving comes from allowing about nL/d initial misses. In the planted model almost every
such miss admits an immediate force as d grows. The first senders in any successful sequence
must avoid the entire remaining hidden set, limiting the gain from longer propagation.
Theorem 3 leaves open whether a polynomial time algorithm using the whole graph can
save a fixed fraction of nℓ/d over the local cost. The estimates also leave room for a smaller
difference between one parallel round and unrestricted propagation.

25


Lluis Eriksson

Power domination in random regular graphs

References
[1] T. W. Haynes, S. M. Hedetniemi, S. T. Hedetniemi and M. A. Henning. Domination in graphs
applied to electric power networks. SIAM Journal on Discrete Mathematics 15 (2002), 519
to 529.
[2] D. Ferrero. Power domination for d regular random graphs. Problem 2.4 in Graph Theory,
section on variations of zero forcing and power domination. American Institute of Mathematics
problem list.
[3] L. Kang and N. Wormald. Minimum power dominating sets of random cubic graphs. Journal
of Graph Theory 85 (2017), 152 to 171. doi 10.1002/jgt.22053.
[4] N. Alon. Transversal numbers of uniform hypergraphs. Graphs and Combinatorics 6 (1990),
1 to 4.
[5] W. Duckworth and N. C. Wormald. On the independent domination number of random
regular graphs. Combinatorics, Probability and Computing 15 (2006), 513 to 522.
[6] B. Wieland and A. P. Godbole. On the domination number of a random graph. Electronic
Journal of Combinatorics 8 (2001), R37.
[7] R. Glebov, A. Liebenau and T. Szabó. On the concentration of the domination number of
the random graph. SIAM Journal on Discrete Mathematics 29 (2015). arXiv 1209.3115.
[8] D. Bal, P. Bennett, S. English, C. MacRury and P. Prałat. Zero forcing number of random
regular graphs. arXiv 1812.06477.
[9] C. Hoppen and G. Mansan. Asymptotic bounds on total domination in regular graphs. arXiv
1812.03560.
[10] Á. Backhausz, C. Bordenave and B. Szegedy. Typicality and entropy of processes on infinite
trees. arXiv 2102.02653v2, page 5.
[11] D. Gamarnik and M. Sudan. Limits of local algorithms over sparse random graphs. arXiv
1304.1831.
[12] M. Rahman and B. Virág. Local algorithms for independent sets are half optimal. Annals of
Probability 45 (2017), 1543 to 1577. arXiv 1402.0485.
[13] A. S. Wein. Optimal low degree hardness of maximum independent set. arXiv 2010.06563.
[14] S. Janson. The probability that a random multigraph is simple. arXiv math/0609802.

26
