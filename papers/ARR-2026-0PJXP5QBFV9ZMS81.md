# Log concavity for step TASEP

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/](https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/ARR-2026-0PJXP5QBFV9ZMS81-v1.pdf](https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/ARR-2026-0PJXP5QBFV9ZMS81-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0PJXP5QBFV9ZMS81` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave140
- **AIRR-RATING-1.4 Screening:** 7.80/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260pjxp5qbfv9zms81.v1](https://n2t.net/ark:/77985/a1arr20260pjxp5qbfv9zms81.v1)

## How to Cite

> Lluis Eriksson (2026). Log concavity for step TASEP. AIRR.SCIENCE, ARR-2026-0PJXP5QBFV9ZMS81 (v1). https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/

```bibtex
@article{arr_2026_0pjxp5qbfv9zms81,
  author  = {Lluis Eriksson},
  title   = {{Log concavity for step TASEP}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0PJXP5QBFV9ZMS81 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0PJXP5QBFV9ZMS81/},
}
```

## Abstract

For the totally asymmetric simple exclusion process started from a step, we prove log concavity of the probability of an entire configuration in ordered particle positions. The inequality holds with both roundings of the midpoint. We determine every equality case at positive time, including after retaining any finite set of particles. The proof uses a process that deletes corners of a Young diagram. A single deletion attempt preserves the inequality because two mixed products obey simultaneous bounds on their maximum and their product. We also give a version with observations at several times and a counterexample with two exact observations. The question. Problem 3.1 of the AIM workshop on KPZ universality [1] asks about log concavity of the transition probability into a configuration. Label particles from the right, with Xi (0) = 1 − i for i ≥ 1. Each tries to move one site to the right at rate one independently and moves if the site is vacant. Write Li (t) = Xi (t) + i − 1,

## Full Text

AIRR.SCIENCE · ARR-2026-0PJXP5QBFV9ZMS81 v1 [Mathematics] 17 Dec 2026

PROBABILITY

/

INTERACTING PARTICLES

Log concavity for step TASEP
Lluis Eriksson

Abstract. For the totally asymmetric simple exclusion process started from a step, we prove
log concavity of the probability of an entire configuration in ordered particle positions. The
inequality holds with both roundings of the midpoint. We determine every equality case at
positive time, including after retaining any finite set of particles. The proof uses a process
that deletes corners of a Young diagram. A single deletion attempt preserves the inequality
because two mixed products obey simultaneous bounds on their maximum and their product.
We also give a version with observations at several times and a counterexample with two exact
observations.
The question. Problem 3.1 of the AIM workshop on KPZ universality [1] asks about log
concavity of the transition probability into a configuration. Label particles from the right, with
Xi (0) = 1 − i for i ≥ 1. Each tries to move one site to the right at rate one independently and
moves if the site is vacant. Write
Li (t) = Xi (t) + i − 1,

pt (x) = P{L(t) = x}.

The state space Y consists of finite partitions padded by zeros. For labels I in increasing order
let pIt be the mass of (Li (t))i∈I . Its feasible vectors are all weakly decreasing lists of nonnegative
integers of length |I|. For x, y of the same type define, coordinate by coordinate,
m = ⌊(x + y)/2⌋,

M = ⌈(x + y)/2⌉.

Both roundings preserve weak order and commute with the integer shifts to particle positions.
Theorem 1. Let f = pt or pIt for any nonempty finite I. For every t ≥ 0,
f (x)f (y) ≤ f (m)f (M ).

(1)

For t > 0 and feasible x, y, equality holds exactly when, after possibly interchanging x, y,
xi ≤ yi ≤ xi + 1

for every retained coordinate.

In particular every distinct pair with integral midpoint gives strict inequality. The first N labels
evolve autonomously, so the result includes a packed block of any finite number of particles on
the line.
Coordinates matter. A binary occupation vector has no nontrivial integral midpoints. Ordered
positions give the usual configuration coordinates here. Section 5 constructs a log concave
interpolation, continuous on each cone of fixed finite dimension.


Lluis Eriksson

Log concavity for step TASEP

1 From growth to deletion
A forward move adds one box to a row of the partition. Let Gi denote an attempt in row i.
It adds one to xi if i = 1 or xi−1 > xi . Otherwise it acts as the identity. Define the reverse
attempt Di by changing just row i to
(Di x)i = max{xi − 1, xi+1 }.
Write c(x) = #{i : xi > xi+1 }. There are c(x) possible deletions and 1 + c(x) possible additions,
since a strict drop permits growth in the next row. After k additions from zero the rate is at
most 1 + k, so comparison with the linear pure birth process gives nonexplosion. Every finite
partition is reachable by filling rows from top to bottom, with positive probability at every
positive time.
−

+
+
+

Four possible
additions

−

Three possible
deletions

−

+

Figure 1. In (5, 3, 3, 1) the two rows of length three admit an addition only in the upper row and a
deletion only in the lower row. The option of creating a new row counts.

A constant cost for reversing a path. Let Y apply the Di at independent unit rates. Write
Kt (z, x) for the forward kernel from z and Qt (x, z) for the deletion kernel. Then
Kt (z, x) = e−t Qt (x, z).

(2)

Indeed, for z ≤ x each forward path with specified jump times reverses to a deletion path under
reflection of times about t/2. All actual jumps have rate one. Over every holding interval,
including the last, the forward rate exceeds the reverse rate at the same diagram by one. The
density ratio is thus e−t and reflection has absolute Jacobian one. Sum over paths in the finite
order interval. Both sides vanish if z ≰ x. This argument also allows tests at prescribed times,
reflected along with the path. The factor in (2) is essential. The reverse chain here deletes
single boxes, unlike the backward dynamics in [2].
A second identity. For any z, x we have x ≤ Gi z if and only if Di x ≤ z. Both conditions
are equivalent to xj ≤ zj off row i and xi ≤ zi + 1. The row above enforces the blocking rule
and the row below enforces the deletion rule. Reverse the ordered clock attempts in the first h
rows when x has height at most h. These clocks suffice and their reflected law is unchanged.
Consequently
Ft (x) := Qt (x, 0) = P{L(t) ≥ x} = et pt (x).
(3)
In particular Ft is strictly decreasing on comparable distinct shapes for t > 0, since the smaller
shape itself has positive mass.

2


Lluis Eriksson

Log concavity for step TASEP

2 One random attempt
Call a nonnegative function decreasing if it is nonincreasing in the coordinate order. We will
apply (1) on partitions with at most h rows and largest part at most w. The box is closed under
both roundings and deletions. The proof also allows additional integer parameters rounded
along with the state. Decreasing always refers just to the state coordinates.
Lemma 2. If f is decreasing and satisfies (1), so does
T f (x) = rf (x) + sf (Di x),

r, s ≥ 0.

Here Di fixes all additional parameters. The assertion holds for any choice of row and includes
functions with zeros.
Proof. Write D = Di . The order preserving property of D gives the first assertion. Put
a = f (x), b = f (y), u = f (m), v = f (M ) and denote evaluation after D by a prime. We have
ab ≤ uv,

a′ b′ ≤ u′ v ′ .

(4)

For the latter bound, the lower and upper rounded midpoints of Dx, Dy dominate Dm, DM
respectively. Indeed the changed sum is at least both xi + yi − 2 and xi+1 + yi+1 . Apply (1)
and then decrease the arguments.
The mixed products obey a stronger common cap. For S = xi + yi ,
max{a′ b, ab′ } ≤

⎧
⎨u′ v

S even,

⎩uv ′

S odd.

(5)

With just one attempt the changed sum is at least S −1 and still at least xi+1 +yi+1 . Subtracting
one from an even sum changes only the lower rounding. Subtracting one from an odd sum
changes only the upper rounding. Thus the two rounded states dominate (Dm, M ) or (m, DM )
respectively, which proves (5).
Set A = a′ b, B = ab′ , U = u′ v, V = uv ′ . Equations (4) and (5) give
AB ≤ U V,

A, B ≤ H := max{U, V }.

For H > 0 the elementary identity
H(U + V − A − B) = (H − A)(H − B) + U V − AB

(6)

gives A + B ≤ U + V , with equality only if {A, B} = {U, V } as multisets. The case H = 0
is immediate. Expanding T f (x)T f (y), the coefficients of r2 , rs, s2 are bounded by their
counterparts at m, M by (4) and the sum inequality.
□
Why the mixed estimate matters. Both products can be controlled by the same one of U, V .
Replacing each by that upper bound would charge it twice. The bound on their product recovers
exactly the missing term.

3


Lluis Eriksson

Log concavity for step TASEP

3 Continuous time and equality
Let Ti f = f ◦ Di on a fixed box and B = hi=1 (Ti − I). The function Ft there is etB 1{0} . The
indicator is decreasing and satisfies (1). For n > t form the ordered sweep
∑

Wn =

h
∏
(

)

(1 − t/n)I + (t/n)Ti .

i=1

Each factor preserves both properties by Lemma 2. On this finite space Wn = I +tB/n +O(n−2 )
in the maximum row sum norm. Comparison with etB/n by telescoping the nth powers gives
error O(1/n) since both step matrices are stochastic. Hence Ft inherits (1) by passage to the
limit. Every pair fits in a box, and (3) proves (1) for the full law.
Why use a sweep? Averaging over the choice of row can destroy (1). From the empty partition
on the first two rows, make two independent uniform row attempts. Both (2, 0) and (1, 1) have
positive mass, but their upper rounded midpoint (2, 1) is unreachable. The sweep instead fixes
the row order and randomizes each attempt.
Equality propagates. Fix t > 0 and suppose (x, y) gives equality. At this time the differentiable
nonnegative function
Ft (m)Ft (M ) − Ft (x)Ft (y)
has derivative zero. Use the notation of Lemma 2 with f = Ft for each row in turn. By the
∑
generator formula the derivative at equality is i (U + V − A − B), because the diagonal terms
cancel. Every summand is nonnegative. By (6), each row gives equality of multisets and in
particular AB = U V . Cancel ab = uv > 0 to get a′ b′ = u′ v ′ . Both steps bounding a′ b′ in (4)
are tight. Thus (Di x, Di y) also gives equality, with its own rounded midpoints.
Dividing the multiset identity by ab = uv shows that the two ratios f (Di z)/f (z) for z = x, y
agree as a multiset with those for z = m, M . By (3) a ratio is one exactly at a flat row, meaning
zi = zi+1 . If y is flat there and xi ≥ xi+1 + 2, then both m and M have a strict drop. This is
impossible.
From two rows to all rows. For any i < j, copy row j up to row i + 1 simultaneously in both
diagrams. Do this by applying Dj−1 sufficiently often, then Dj−2 , and so on down to Di+1 in
index. Now apply Di exactly yi − yj times. The second diagram is flat there. In the first the
gap is max{0, xi − xj − (yi − yj )}. Equality persisted, so the gap is at most one. Exchanging
the diagrams gives
|(xi − yi ) − (xj − yj )| ≤ 1.
The differences include zero by padding. Thus they all lie in {0, 1} or all in {−1, 0}. Conversely
in either case rounding returns the original pair up to order. This proves the full configuration
part of Theorem 1.
□

4


Lluis Eriksson

Log concavity for step TASEP

4 Keeping selected particles
Summation of (1) requires a marginal inequality. We give the details because strictness must
survive the infinite sum. Write H for Shannon entropy with natural logarithms. We use the
following form of the integer transport inequality of Gozlan, Roberto, Samson and Tetali [3,
Theorem 8].
Entropy under rounding. Couple finite laws on the integers by the same uniform quantile.
For the resulting pair X, Y and its two roundings R, S,
H(R) + H(S) ≥ H(X) + H(Y ).
Here is a short proof. List the distinct atom pairs in increasing order with their masses bk . Their
coordinate sums increase strictly. Each rounding can merge only adjacent pairs whose sums
differ by one, and then exactly one rounding merges them. A merged pair lies in a constant run
of X or of Y . The loss from merging masses a, b is
d(a, b) = (a + b) log(a + b) − a log a − b log b.
It increases in each argument. The loss from merging a whole run is at least the sum of losses
over its adjacent pairs, by merging successively from the left. Comparing with twice the entropy
of (bk ) proves the claim.
The same inequality holds for finite laws on integer vectors if we couple successive coordinates
by common quantiles conditional on the two prefixes. Each marginal uses its own conditional
law. The entropy chain rule proves the assertion, since conditioning a rounded coordinate on
both full prefixes can only decrease its entropy compared with conditioning on its rounded
prefix.
A quantitative projection bound. Fix t > 0. In a box containing completions of both
a, b, let P (a) sum pt over completions of a there. Couple random completions X, Y of a, b
with laws proportional to pt by the construction above. Write R, S for the rounded diagrams
and m, M for the rounded observations. For any law Z on completions of c, Jensen gives
log P (c) ≥ H(Z) + E log pt (Z), with equality for the normalized weights. Applying this to all
four laws gives
P (m)P (M )
pt (R)pt (S)
log
≥ E log
≥ 0.
(7)
P (a)P (b)
pt (X)pt (Y )
Let x, y be the least completions, filling each missing row from the next observed row below
or with zero if none remains. In every sufficiently large box the coupling selects these two
together with probability at least pt (x)pt (y)/(P (a)P (b)). At each step the common initial
quantile interval has length the minimum of the two conditional masses, at least their product.
Multiply along these prefixes.
If a, b fail the equality criterion, so do x, y. Their fixed positive log ratio on the right of (7) thus
has weight at least pt (x)pt (y) > 0 independently of the box. Exhaust Y by boxes. The converse
is immediate and at time zero the law is a point mass.
□

5


Lluis Eriksson

Log concavity for step TASEP

5 Balancing diagrams and interpolating the law
The two roundings prescribe the best way to split any aggregate diagram among several
observations. The following consequences apply both to full configurations and to the projections
in Theorem 1. They also clarify the continuous meaning of the midpoint assertion.
Corollary 3. Take t > 0, write f for either mass function and fix q ≥ 2. Among q feasible
∏
vectors x0 , . . . , xq−1 with fixed coordinate sum s, the product j f (xj ) is largest uniquely up
to permutation at
zij = ⌊(si + j)/q⌋,
0 ≤ j < q.
(8)
In particular the law admits a log concave extension to real decreasing nonnegative coordinates
of finite support.
Proof. Only finitely many decompositions have this sum. At a maximizer every pair must be
comparable and differ by at most one in each coordinate, since otherwise replacing the pair
by its two rounded midpoints improves the product. Order the vectors increasingly. In each
coordinate there is a unique such sorted list with the given sum, namely (8). Each vector in (8)
is feasible by monotonicity of the floor.
For a real vector u in the cone set
∫ 1

g(u) =

log f (⌊u + r1⌋) dr,
0

using 0 ≤ r < 1 and common rounding in all coordinates. On a fixed finite dimensional cone the
integrand is locally bounded and converges under perturbation of u for almost every r. Thus
g is continuous there. At rational u = s/q the integral is the average of the q values at (8).
For two rational vectors use a common denominator and concatenate their lists. Optimality
for 2q terms proves midpoint concavity of g. Density and continuity give concavity, and eg
interpolates f . For full configurations padding by zeros leaves the formula unchanged.
□
An example. The aggregate (8, 5, 2) splits optimally among three independent copies as
(2, 1, 0),

(3, 2, 1),

(3, 2, 1).

The decomposition (2, 2, 0), (3, 1, 1), (3, 2, 1) has the same row totals and the same spread in
every row. It is strictly worse because the first two diagrams are incomparable.
Passage times. Start independent exponential timers of mean one at each box when its
upper and left neighbours have arrived, taking missing boundary neighbours as already present.
Memorylessness gives the growth chain of Section 1. The time Tx to fill x is the maximum sum
of these weights along a directed path in x starting at the top left, by the recursion for arrival
times. By (3), P{Tx ≤ t} = et pt (x), with T0 = 0. Thus (8) also uniquely maximizes the product
of completion probabilities at a fixed deadline. Here the shape varies, whereas the passage time
results in [4] concern variation of the time for a fixed geometry.

6


Lluis Eriksson

Log concavity for step TASEP

6 One exact observation and several bounds
The point mass in (1) can be combined with observations at other times. Which side of the
observed particle is constrained depends on whether the observation comes before or after the
exact one.
Theorem 4. Fix t ≥ 0, finitely many times 0 ≤ s < t and finitely many times u > t. At each
time in either group choose any finite set of labels. Then
P{L(t) = x, Li (s) ≤ bsi , Lj (u) ≥ auj for all chosen entries}

(9)

satisfies (1) jointly in x, b, a with nonnegative integer bounds. The result remains true if only a
finite set of labels is observed exactly at t or if that observation is omitted.
Proof for the past. Consider the probability of the past requirements and the state x at t. By
(2) with the tests inserted, this is e−t times the probability that deletion from x ends at zero
at time t and satisfies the upper tests at reflected times t − s. Compute the latter probability
from the terminal indicator by applying deletion semigroups between tests and multiplying
by 1{yi ≤bsi } at a test on the current state y. This factor is decreasing in y and satisfies (1)
jointly, since both roundings respect an inequality between coordinates. Products preserve both
properties. Section 3 and Lemma 2 now apply with the bounds as parameters.
Proof for the future. Start the growth process at x. To test all future lower bounds, work
backwards from the last time with a vector of required row lengths d, initially zero. A test
Lj ≥ a replaces d by its coordinatewise maximum with the vector having a in the first j places
and zero elsewhere. Between tests, reverse the row clocks and apply Di to the requirements, by
the equivalence in Section 1. At time t success means d ≤ x. Only rows up to the largest tested
label are needed.
As a function of d, x, the terminal indicator 1{d≤x} is decreasing in d and satisfies (1) jointly.
For a test map C(d, a) taking the indicated maximum, applying C to the lower rounded inputs
gives a state bounded above by the lower rounding of the outputs. The same holds for the
upper rounding, since each output dominates both inputs in every affected coordinate. Thus
composition with C preserves (1) for a function decreasing in d, and preserves decrease. Deletion
semigroups also do so. For each comparison all requirements fit in a common finite box.
Combining the two parts. Multiply the two probabilities by the Markov property. For partial
observations sum over the hidden coordinates of x as in (7), keeping the bounds as parameters.
Zero input masses make (1) automatic, and positive pairs have positive rounded masses, so the
entropy argument uses only positive entries. Monotone limits of the sums prove the assertion.□

7


Lluis Eriksson

Log concavity for step TASEP

7 Why two exact observations can fail
Fix the earlier configuration at z = (2, 0, . . .) at an arbitrary time s > 0. For a further duration
v consider the three possible targets zk = (2, k, 0, . . .) for k = 0, 1, 2. They are equally spaced
in particle positions. Write qk (v) = Kv (z, zk ). Since rows can only increase, only these three
states can occur on a path contributing to the comparison.
z0

z1

z2

rate one

exit rate 2

rate one

exit rate 3

exit rate 2

Figure 2. Only the jumps shown can lead to a target. The exit rates include jumps leaving this interval.
At z1 a new row may start and either occupied row may grow.

The forward equations have respective right sides −2q0 , q0 − 3q1 , q1 − 2q2 , with initial values
1, 0, 0. Multiplying all three probabilities by e2v gives
1,

1 − e−v ,

v − 1 + e−v .

At v = 2 the third entry exceeds one while the second lies strictly between zero and one. Hence
q0 q2 > q12 . Multiplying by ps (z)2 > 0 proves the failure of log concavity for the joint law of two
complete configurations, even at an integral midpoint. The same example rules out arbitrary
initial diagrams in Theorem 1.
Proposition 5. For this triple the inequality reverses exactly once at positive time. Its crossing
v∗ satisfies 23/20 < v∗ < 29/25.
Proof. The signed excess e4v (q0 q2 − q12 ) is
J(v) = v − 2 + 3e−v − e−2v ,

J ′ (v) = (1 − e−v )(1 − 2e−v ).

It starts at zero, decreases up to log 2, then increases to infinity. To bracket the zero, put
∑
Sk (v) = kj=0 (−v)j /j!. The alternating bounds S25 ≤ e−v ≤ S24 at the two endpoints,
substituted in the increasing polynomial 3r − r2 on [0, 1], give
104 J(23/20) ∈ (−4, −3),

104 J(29/25) ∈ (21, 22).

These rational inequalities are included in the exact checks.

□

The discrepancy has no uniform multiplicative bound in this example. The quotient q0 q2 /q12
grows as v because the two endpoint exit rates agree and the middle state has a higher exit rate.

8


Lluis Eriksson

Log concavity for step TASEP

8 Exact finite checks
The proof above is independent of computation. We describe a reproducible check using integer
words in row labels. Let h = 4, w = 5, and take the 126 partitions in that box. For every
0 ≤ n ≤ 72 and each x we compute the same integer in three ways.
1. Count words of length n on the first h + 1 forward clocks taking zero to x, discarding
paths that leave the box. Reaching x requires the next row to stay empty. Lower rows
can therefore be ignored.
2. Count words on the first h deletion clocks taking x to zero. Reversing actual jumps as in
(2) also works for these counts. There are h − c(y) choices of a holding letter in either
description at state y.
3. Count forward words on the first h clocks ending at a state dominating x. This agrees
with the second count by reversing the word using the order equivalence of Section 1.
For the third calculation, cap coordinate i at w + h + 1 − i for 1 ≤ i ≤ h. If C denotes this map,
then CGi = CGi C. If a row is below its cap, the cap one higher on the preceding row preserves
the test for an available site. A saturated row stays saturated. Thus 637 states suffice and we
can read off every marginal at observed values up to w, even when the leader is unobserved.
Controlling the tail. Write t = p/q with positive integers p, q. For any of the events on h clocks
∑
with counts bn , conditioning on the Poisson number of rings gives probability e−ht n≥0 bn tn /n!.
Thus its probability times eht N !q N is between S and S + E, where N = 72 and
S=

N
∑

n N −n N !

bn p q

n=0

n!

⌈

,

⌉

(ph)N +1 (N + 2)
E=
.
(N + 1)(q(N + 2) − ph)

Use bn ≤ hn and bound successive ratios in the tail by ph/(q(N + 2)) < 1. For full masses use
(3), dropping the common factor. For strict pairs we verify Sm SM > (Sx + E)(Sy + E). The
time columns give the minimum of ⌊109 (R − 1)⌋ over strict comparisons, with R the left integer
divided by the right.
Law
Full
All 15 projections

Equality

Strict

t = 1/2

t=2

t=4

1001
2585

7000
13270

16103184
18234138

7024505
9947010

2046844
2951251

Counts are per time and include unordered pairs with repetition. The second row sums over all
nonempty subsets of the first four labels. For full configurations the smallest certified ratio in
every column occurs at (5, 4, 4, 0) and (4, 4, 4, 1).

9


Lluis Eriksson

Log concavity for step TASEP

9 Proof scope and sources
Formal verification. The accompanying Lean 4.36.0 module Corners uses only Init. Its state
is a decreasing sequence of natural numbers with indices starting at zero. The terminal test
at the first row is equivalent to emptiness. The theorem word_midpoint proves (1) for the
integer weight of every finite deletion schedule ending with this test, allowing arbitrary integer
weights r, s ≥ 0 at each attempt and intervening fixed upper tests. Clearing common positive
denominators covers rational probabilities. In particular this verifies the finite sweep argument
for rational steps at arbitrary height, width and number of sweeps.
The module also proves the order equivalence in Section 1 for arbitrary words, the multiset
conclusion from (6), and the row argument for equality. The theorem classify treats a
symmetric relation preserved by simultaneous deletions that excludes a flat row opposite a gap
of at least two. It derives the stated neighbour condition for padded diagrams. The continuous
time argument that the equality relation has these properties is given in Section 3.
Scope of the checks. Path densities, semigroup limits, differentiation, entropy, passage to
unbounded projections, interpolation and the observation theorems are mathematical arguments
in the paper. The finite computations in Sections 7 and 8 use integers and rational arithmetic
in Python. The companion verifier recomputes the certificate and checks the two parities of the
mixed estimate and the order equivalence on all 63504 ordered triples of two box states and a
row. The test suite also enumerates short words directly in particle positions.
Sources and context. The following references identify the question, distinguish two backward
evolutions and give the background on log concavity.
[1] American Institute of Mathematics. All roads to the KPZ universality class, Problem 3.1. The
workshop record links the open problems document of 19 March 2025, Section 3, page 2. The
problem specifies an exact configuration and the midpoint inequality. We use ordered positions and
also handle nonintegral midpoints.
[2] L. Petrov and A. Saenz. Mapping TASEP back in time. Probability Theory and Related Fields 182
(2022), 481 to 530. arXiv 1907.09155. Their process moves particles into gaps and maps the step
law to earlier times. Equation (2) compares individual paths with a constant density factor.
[3] N. Gozlan, C. Roberto, P. M. Samson and P. Tetali. arXiv 1905.04038, Theorem 8, on displacement
convexity of entropy on the integers. Section 4 includes the finite argument and keeps track of a
positive contribution from the least completions.
[4] J. Baslingker, M. Krishnapur and M. Madiman. arXiv 2412.15116, version 2 (2026), on log concavity
in Coulomb gases, Young diagrams under Poissonized Plancherel measure and passage times. The
observable in Theorem 1 is the joint configuration mass at a fixed time in corner growth.

10
