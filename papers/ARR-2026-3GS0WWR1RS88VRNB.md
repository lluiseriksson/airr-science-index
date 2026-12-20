# Rare cross edges and the limits of community recovery

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/](https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/ARR-2026-3GS0WWR1RS88VRNB-v1.pdf](https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/ARR-2026-3GS0WWR1RS88VRNB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3GS0WWR1RS88VRNB` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave166
- **AIRR-RATING-1.4 Screening:** 7.17/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263gs0wwr1rs88vrnb.v1](https://n2t.net/ark:/77985/a1arr20263gs0wwr1rs88vrnb.v1)

## How to Cite

> Lluis Eriksson (2026). Rare cross edges and the limits of community recovery. AIRR.SCIENCE, ARR-2026-3GS0WWR1RS88VRNB (v1). https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/

```bibtex
@article{arr_2026_3gs0wwr1rs88vrnb,
  author  = {Lluis Eriksson},
  title   = {{Rare cross edges and the limits of community recovery}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3GS0WWR1RS88VRNB (v1)},
  url     = {https://airr.science/papers/ARR-2026-3GS0WWR1RS88VRNB/},
}
```

## Abstract

8pt sea 11pt How much extra signal does it take to recognize communities when edges between them first appear? We study the symmetric stochastic block model in which vertices draw labels independently and uniformly from q groups. The edge probabilities within and across groups are a/n and b/n. An estimator sees only the graph. For fixed q, let a_*(b) be the infimum of a>b allowing weak recovery. Abbe and Sandon conjectured that their bound gives the first order behavior near a_*(0)=q. Its increment is of order b (1/b). The true increment has order b. This discrepancy already follows from their own spectral benchmark and a percolation bound. Our main quantitative result for fixed q concerns the much smaller distance from the percolation line a=q+b. Put D_q(b)=(a_*(b) q b)/(qb). We obtain \[ 1 _q q\, _b 0D_q(b) _q q\, _b 0D_q(b) 2.8215. \] The lower bound uses Gu and Polyanskiy. For the upper bound we count subgraphs left after removing long paths from a barely supercritical core. This gives recovery strictly below the Kesten and Stigum bound for every q 1371 and all sufficiently small b>0. At b=1/9 we give an explicit crossing for all q 1250. When the number of groups grows For q, q=o(n) and fixed s=(a b)/q and b>0, weak recovery is possible exactly when s>1. We also identify the largest fraction of vertices that one can label with a vanishing fraction of errors while abstaining elsewhere. It is the density of the two core in a random graph of mean degree s. The proof compares the cycles of two possible explanations of the observed edges. A change to one hidden edge proves optimality. If b instead tends to zero during the graph limit, the recoverable fraction increases to the density of the entire signal giant for s>1.

## Full Text

AIRR.SCIENCE · ARR-2026-3GS0WWR1RS88VRNB v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

STATISTICAL INFERENCE

Rare cross edges and the limits of
community recovery
Lluis Eriksson
How much extra signal does it take to recognize communities when edges between
them first appear? We study the symmetric stochastic block model in which vertices
draw labels independently and uniformly from q groups. The edge probabilities within
and across groups are a/n and b/n. An estimator sees only the graph.
For fixed q, let a∗ (b) be the infimum of a > b allowing weak recovery. Abbe and
Sandon conjectured that their bound gives the first order behavior near a∗ (0) = q. Its
increment is of order b log(1/b). The true increment has order b. This discrepancy
already follows from their own spectral benchmark and a percolation bound.
Our main quantitative result for fixed q concerns the much smaller distance from
the percolation line a = q + b. Put Dq (b) = (a∗ (b) − q − b)/(qb). We obtain
1 ≤ lim
inf log q lim inf Dq (b) ≤ lim sup log q lim sup Dq (b) ≤ 2.8215.
q→∞
b↓0

q→∞

b↓0

The lower bound uses Gu and Polyanskiy. For the upper bound we count subgraphs
left after removing long paths from a barely supercritical core. This gives recovery
strictly below the Kesten and Stigum bound for every q ≥ 1371 and all sufficiently
small b > 0. At b = 1/9 we give an explicit crossing for all q ≥ 1250.
When the number of groups grows. For q → ∞, q = o(n) and fixed s = (a−b)/q
and b > 0, weak recovery is possible exactly when s > 1. We also identify the largest
fraction of vertices that one can label with a vanishing fraction of errors while
abstaining elsewhere. It is the density of the two core in a random graph of mean
degree s. The proof compares the cycles of two possible explanations of the observed
edges. A change to one hidden edge proves optimality. If b instead tends to zero
during the graph limit, the recoverable fraction increases to the density of the entire
signal giant for s > 1.


Lluis Eriksson

Rare cross edges and community recovery

1 The question at fixed alphabet size
Write d = s + b, λ = s/d and N = n/q. All logarithms are natural. Conditional on
the labels σ, edges on distinct unordered pairs are independent. For a full output τ
define agreement by
A(σ, τ ) = n−1 max
π∈Sq

X

1{σv = π(τv )}.

v

At fixed q ≥ 2 we require A ≥ 1/q + δ with probability tending to one for some fixed
δ > 0. We impose no running time bound. Section 5 also gives the binary output
of Definition 3 in [2]. We work on the assortative side only. At fixed b, a larger a
can simulate a smaller a′ in (b, a) by keeping each pair observation with probability
(a′ − b)/(a − b) and otherwise resampling it at probability b/n.
Theorem 1. Let aAS
q (b) denote the branch at q in Remark 3 of [2]. For fixed q,
3(q − 1)
b log(1/b),
aAS
q (b) − q ∼
log q

q + b ≤ a∗ (b) ≤ b + q

1+

√
1 + 4b
.
2

For q ≥ 3 and t > log 3, put
X = 2(1 − (1 + t)e−t ),
R = X/Y,

Y = 2/3 − 2e−t ,

B = R + 2 + log(X 3 /(18Y 2 )).

If log q > B, then
(1 − 1/q)R 1
1
≤ lim inf Dq (b) ≤ lim sup Dq (b) ≤
− .
b↓0
log q
log q − B
q
b↓0

(1)

The lower bound holds without the restriction on B.
In particular the ratio of the two increments at q tends to zero, with the true
increment in the numerator. The ratio of the two uncentered thresholds tends to one.
We interpret the conjecture as referring to the first correction, as indicated also by
item 4 on page 3 of [2] and its discussion on page 34. Abbe repeats the conjecture in
Remark 6 of [1]. We do not determine the exact slope for general fixed q.

2


Lluis Eriksson

Rare cross edges and community recovery

2 The threshold when the number of groups grows
Write oP (n) for a quantity whose ratio to n tends to zero in probability. Fix b, s > 0.
Take q → ∞ with N → ∞. Generate an unobserved graph S by joining pairs with
the same label independently with probability p = qs/(n − b). Add an independent
graph Z with edge probability b/n and report G = S ∪ Z. Then
p + (1 − p)b/n = (qs + b)/n = a/n.
This is the signal representation of Chin, Mossel, Sohn and Wein [5]. The two core
C(H) of a graph H is its maximal subgraph of minimum degree at least two, with the
empty graph allowed. Write ρm for the largest solution in [0, 1] of ρ = 1 − e−mρ , and
set
xm = 1 − (1 + mρm )e−mρm ,
em = mρ2m /2,
ym = em − xm .
Theorem 2. The following hold under the preceding assumptions.
1. A graph based rule can achieve A > δ with probability tending to one for some
constant δ > 0 if and only if s > 1.
2. An estimator may report labels on a random set U and abstain elsewhere. Measure
errors on U after one optimal permutation. There is a rule making oP (n) errors
with
|U △ V (C(S))| = oP (n).
It also estimates the core edges within oP (n) symmetric difference. Conversely,
every rule with oP (n) errors has |U \ V (C(S))| = oP (n). Thus the sharp limiting
coverage is xs .
3. The label information satisfies I(σ; G)/(n log q) → s/2 − ys .
Theorem 1.7 of [5] gives achievability for s > 14 and impossibility for s < 1. We
prove both directions here, including equality, and allow N to grow arbitrarily slowly.
Coverage with vanishing errors differs from the best agreement of a full assignment.
A guess about a vertex on a tree may carry information even if it is too uncertain for
inclusion in the reported set. When b tends to zero with n, coverage jumps from xs
to ρs for s > 1 by Theorem 10.

3


Lluis Eriksson

Rare cross edges and community recovery

3 Expanding the proposed bound
Put L = log q, u = 1 − 1/q. In the convention of [2], a = q(d − ub). The left side of
the defining equation just before Corollary 3 is
F =

(d − ub) log(q(d − ub)) + ub log b − d log d
.
2L

The right side is the smaller of
f (d) =

1−θ
,
1 − θ/d

(

1 − e−a/q 1 − (1 − e−b/q )q−1

) log 2

L

,

where 0 < θ < 1 satisfies θe−θ = de−d for d > 1. The second expression tends to
1 − (log 2)/(eL) > 1/2. For d = 1 + w the nontrivial branch has
θ = 1 − w + 23 w2 + O(w3 ),

f (1 + w) = 12 + 31 w + O(w2 ).

q

Indeed (z−1) 2(z − 1 − log z)/(z − 1)2 is analytic with derivative one at 1. Changing
its sign exchanges the branches, giving these expansions. Thus F − f is
w/6 −

ub log(1/b)
+ O(b + w2 ).
2L

Its derivative in w tends to 1/6, giving a unique local root with the asymptotic in
Theorem 1.
Known bounds. By Corollary 1 of [2], s2 > d suffices, giving the stated upper
bound. Theorem 7 of [6] rules out recovery if dη < 1, where η is the relative entropy
contraction coefficient at uniform input for the q state Potts channel of eigenvalue
λ. Convexity gives η ≤ λ since the channel mixes with uniform measure. For q ≥ 3,
Proposition 2 and (13) of [6] give η ≤ λ1+1/L . Hence recovery requires
s ≥ (1 + b/s)1/L .
Taking the infimum and using s = 1 + O(b) at the threshold gives the lower bound in
(1). At b = 0, the same bounds with λ = 1 give a∗ (0) = q for fixed q.

4


Lluis Eriksson

Rare cross edges and community recovery

4 How a rare event yields a partition
The following use of a second moment keeps only pairs of labelings that are nearly
unrelated. It is useful when the event itself carries no label information in its
description. Related moment and overlap estimates appear in [3].
Lemma 3. Let P denote the graph law at fixed q, a, b and let Q have independent edge
probability d/n. If P (En ) → 1 and Q(En ) ≤ e−αn for some α > 0, an independent
posterior sample given the graph achieves weak recovery.
Proof. Let Lσ be the graph likelihood ratio given labels σ, and L = Eσ Lσ with
expectation under the prior. Define Kij (σ) = q1{σi = σj } − 1. Edge independence
gives
)
(
Y
s2 Kij (σ)Kij (τ )
.
EQ Lσ Lτ =
1+
nd(1 − d/n)
i<j
For the joint frequency table M of the two assignments with margins r, c, the sum of
the kernel products over ordered pairs including the diagonal, divided by n2 , is
q 2 ∥M ∥2F − q∥r∥2 − q∥c∥2 + 1 ≤ q 2 ∥M − J/q 2 ∥2F ,
where J is all ones. The diagonal is nonnegative. By 1 + z ≤ ez , on the label event
B = {∥M − J/q 2 ∥F ≤ ξ} the moment is at most eαn/4 for fixed small ξ and large n.
On En the P probability of L < eαn/2 is at most e−αn/2 . Above that level, the
probability of B for the truth and a posterior draw is bounded by
e−αn/2 Eσ,τ 1B EQ Lσ Lτ ≤ e−αn/4
under independent prior averaging on the right. This follows by cancelling one factor
of L in the two posterior densities against dP/dQ. Both margins tend to uniform in
probability. On tables with uniform margins, all permutation sums average 1/q and
can be equal only at J/q 2 , by exchanging two columns on two rows. Compactness gives
a fixed positive agreement gain off B for margins sufficiently close to uniform.

5


Lluis Eriksson

Rare cross edges and community recovery

5 Binary output and a subgraph count
Selecting one column. A binary split separating the fractions of two groups by
a fixed amount yields agreement above chance by giving the two sides two distinct
names and using the empirical balance of the true groups. For the other direction at
our sufficient parameters, we give an explicit validation argument. All inequalities
used for achievability are strict and persist if we multiply both a, b by a factor 1 − η
sufficiently close to one. In the small b argument one first fixes b and uses the same
witness sizes, or uses the continuity of the strict slope condition with h as in Section
7.
Assign each observed edge to validation with probability η independently and use
the remaining graph to construct a full assignment. If it achieves positive gain, one of
P
its q classes T has i (|T ∩ Ωi | − |T |/q)2 of order n2 , where Ωi are the true groups.
Indeed, otherwise every permutation sum would be 1/q + o(1) after
normalization.
( )
|T |
For each class count its internal validation edges and subtract ηd 2 /n. Given the
training graph and labels the conditional mean of this score is
ηqs X
(|T ∩ Ωi | − |T |/q)2 + O(1)
2n i
on the event of at most Cn training edges for sufficiently large fixed C. A pair of original
probability pij absent from training has validation probability ηpij /(1 − (1 − η)pij ).
Conditional independence gives variance O(n). Taking the largest score separates two
group fractions with high probability. One may choose η = o(b) in the slope argument,
with η fixed as n grows.
Counting the witnesses. Under Q, let Zv,l count subgraphs on v vertices with
minimum degree two or more and l edges. With f (z) = ez − 1 − z, for any z > 0,
( )

n (2l)!
EQ Zv,l ≤
v 2l l!

( )l

d
n

f (z)v
.
z 2l

(2)

For prescribed degrees, every simple graph is counted by the product of their factorials
among pairings of distinguishable stubs. Sum the reciprocal products using the
coefficient of z 2l in f (z)v and bound it by positivity. We do not require induced
subgraphs.

6


Lluis Eriksson

Rare cross edges and community recovery

6 A census of paths in a random core
Consider a binomial random graph on M vertices at edge probability m/M for fixed
m > 1. Write µ = mρm and θ = me−µ < 1. In its two core, suppress degree two
vertices to form paths between branch vertices of degree at least three. The two
endpoints may coincide. Keep cycle components separate. Let J count internal
vertices on such a path.
Lemma 4. Per original vertex, the counts of core vertices, core edges and paths
converge in probability to xm , em and km = em (1 − θ). The limiting distribution of J
over paths is P(J = j) = (1 − θ)θj for j ≥ 0, with convergence of its mean. Cycle
components occupy oP (M ) vertices. The same statements hold for mean parameters
tending to m.
Proof. Use local convergence to the Poisson tree together with the two core test in
[4], Lemmas 11.4, 11.5 and 11.9 and (11.8). In a fixed ball the core mark converges
to the indicator of at least two infinite directions. For clarity, two disjoint arms of
length L approximate the mark with error tending to zero as M and then L tend
to infinity. This follows from (11.8), the tree limit for the arms and the absence of
short cycles near the root. Errors on a vanishing fraction of vertices affect a vanishing
fraction of balls of fixed radius by Proposition 8.11 there. The two root limit gives
convergence of proportions. Bounded second moments of degrees justify counting
incidences by truncation. For varying means mM → m, couple by common uniform
pair variables. The graph at mM differs from that at m by oP (M ) edges, so fixed
radius neighbourhoods agree except at oP (M ) roots by the same incidence bound. For
the core marks, sandwich the graph between the graphs at m ± δ for fixed small δ > 0.
Core membership is monotone and xm+δ − xm−δ → 0. This gives the same local limit
including the marks.
At the root the number of infinite directions is Poisson of mean µ. A root with
at least two has core degree equal to that number. Thus the core degree sum per
vertex tends to µρm = 2em , and the density of degree two is µ2 e−µ /2 = em θ. Halving
the branch degree sum gives km . Along an outgoing core edge from a branch, the
next vertex has a Poisson number of forward infinite directions conditioned to be
positive. The chance of exactly one is µe−µ /ρm = θ. Repeating by branching gives
the geometric law for every fixed length, counting both orientations. Its predicted
density of internal vertices is km θ/(1 − θ) = em θ. This exhausts the degree two mass,
so the tail mass and the cycle component mass vanish in the stated limits.

7


Lluis Eriksson

Rare cross edges and community recovery

7 Trimming the graph within a group
Fix q, let a = q(1 + h) with h = cb, c > 0, and first let n grow at fixed b. In the graph
induced by one true group the mean parameter tends to m = 1 + h, since the size
divided by N tends to one. Here we use all within group edges. In Section 10 we will
instead use the latent graph S.
Cost and saving. Trim the core of this group by removing every path with
J > k = ⌊t/h⌋, including its edges and internal vertices. Keep the two ends. Then
repeatedly remove vertices of degree zero or one. Denote the final vertex and edge
counts by v, l, and write x = v/N , y = (l − v)/N . A removed path costs just one
unit of excess, regardless of length. Peeling after the removal cannot decrease excess.
Conversely the sum of positive degree surpluses over two in the final core cannot
exceed the initial sum. Thus, by Lemma 4,
(

x ≤ xm − k m θ

k+1

θ
k+1+
1−θ

)

+ oP (1),

(3)

ym − km θk+1 − oP (1) ≤ y ≤ ym + oP (1).
The first deduction uses the mean on the tail of the geometric distribution. The path
length cutoff is fixed for the random graph limit.
As h ↓ 0, θ = 1 − h + 2h2 /3 + O(h3 ) as in Section 3 and µ = m − θ. Consequently
xm ∼ 2h2 ,

em ∼ 2h2 ,

km ∼ 2h3 ,

ym ∼ 23 h3 .

For the last identity use ym = ρm ((m + θ)/2 − 1). Also θk+1 → e−t . For arbitrary
small fixed ϵ > 0, all sufficiently small b therefore give, with probability tending to
one,
0 < x ≤ (X + ϵ)h2 ,
(Y − ϵ)h3 ≤ y ≤ (2/3 + ϵ)h3 .
(4)
Take ϵ < Y . The event that some such subgraph exists depends on the observed
graph alone. Its construction in the proof uses the unknown labels only to show that
its planted probability tends to one.

8


Lluis Eriksson

Rare cross edges and community recovery

8 The cost of a false witness
Here d = 1 + wh where(w)= 1 + u/c and u = 1 − 1/q. Use (2) with z = ζ h, where
ζ = 6Y /X. The bound nv ≤ (en/v)v and Stirling’s formula give, uniformly in (4),
(

N

−1

)

2(x + y)d
log EQ Zv,l ≤ x log(eq/x) + (x + y) log
−1
q
+ x log f (z) − 2(x + y) log z + o(1).

Use log f (z) = 2 log z − log 2 + z/3 + O(z 2 ) and x log(1 + y/x) ≤ y. This leaves the
upper bound
2(x + y)d
x(log d + z/3) + y log
+ O(xz 2 ) + o(1).
(5)
2
qz
In particular no lower bound of order h2 on x is needed. The logarithm multiplying y
is bounded above by log(X 3 /(18Y 2 q)) + O(ϵ + h). When
log q > Rw + 2 + log(X 3 /(18Y 2 )) = B + uR/c,

(6)

this upper bound is negative. Use the lower bound on y and the upper bound on x to
get, after division by h3 ,
Xw + 2Y + Y log

X3
+ O(ϵ + h) + on (1).
18Y 2 q

The last error tends to zero at fixed h. Choose ϵ and then h small enough to keep this
strictly negative. There are only polynomially many pairs (v, l), so Lemma 3 applies.
This proves weak recovery under (6). The condition stays strict after sufficiently slight
thinning as required in Section 5, since the thinned value of h is (1 − η)(1 + h) − 1.
Taking c down to uR/(log q − B) yields (1), since Dq (b) = c − 1/q on the tested
line. This proves Theorem 1. For q tending to infinity after the slope bounds, the
best leading constant from this family minimizes R. Its derivative has the sign of
tY − X = 2(t − 3 + 3e−t )/3. There is one zero on t > log 3, between 2.8214 and 2.8215.
There R = t.

9


Lluis Eriksson

Rare cross edges and community recovery

9 Explicit crossings and the role of cycles
Corollary 5. At every fixed q ≥ 1371 the line a = q(1 + b) allows weak recovery
for all sufficiently small b > 0. At q ≥ 2048 one may take a = q(1 + 22b/25). Both
statements are strictly below s2 = d in this range of b.
Proof. Choose t = 5/2. Then X = 2 − 7e−5/2 and Y = 2/3 − 2e−5/2 . The following
rational bounds are rounded outwards.
0.082084998 <
R<
3
2
X /(18Y ) <
log 1371 >

e−5/2 < 0.082084999,
2.83665,
0.63721 < e−0.4506 ,
7.223,
log 2048 > 7.624.

For c = 1 and 22/25 respectively, even replacing u by one in (6) leaves margins greater
than 3/10000 and 6373/440000. For these bounds and the derivative signs in Section
8, enclose ez for positive z by the sum through degree 26 and the same sum plus
z 27 28
.
27! 28 − z
This majorizes the remaining terms by a geometric series. Finally at c = 1 we have
q 2 (d − s2 ) = qb − (q − 1)2 b2 > 0 for small b. Decreasing c decreases s2 /d.
Why change the argument when q grows?. A false witness bound at fixed q
need only give some positive advantage. That advantage could shrink to zero. To
obtain positive coverage uniformly we ask which edges are shared by two explanations
of the data. The useful quantity is the cycle rank
r(H) = |E(H)| − |V (H)| + κ(H),
where κ counts components including isolates. It is the number of edges outside a
spanning forest, increases weakly under adding edges and is unchanged by peeling. In
the next sections b, s > 0 are fixed and q, N → ∞.

10


Lluis Eriksson

Rare cross edges and community recovery

A crossing with specified probabilities
The slope calculation uses a limit in b. We give a separate example in which every
parameter of the graph law is specified.
Corollary 6. For every fixed integer q ≥ 1250, weak recovery holds at
a = 11q/10,

b = 1/9.

Here s2 < d.
Proof. Take m = 11/10, k = 25, z = 21/100. We have
s2 < m2 < 109/90 − 1/(9 · 1250) ≤ d < 109/90.
The positive solution of (m − µ)eµ = m satisfies
0.19374755 < µ < 0.19374756.
At the left endpoint the product exceeds m, at the right it is smaller, and it decreases
throughout the interval. Use θ = m − µ and
em =

µ2
,
2m

ym =

µ(m + θ − 2)
,
2m

xm = em − ym .

Substitution in (3) gives, with probability tending to one,
x < 0.01210,

0.0004268 < y < 0.000551.

For explicit rounding, lower bound the removed vertex term by using the lower
endpoints for em , 1 − θ, θ26 and 26 + θ/(1 − θ) separately. Upper bound the removed
excess by using upper endpoints for the first three factors.
Use the counting bound before expanding f (z) in Section 8. The inequality
x log(1 + y/x) ≤ y gives an upper bound on the exponent per N of
x log

2df (z)
2(x + y)d
+ y log
+ o(1).
2
z
qz 2

The logarithms are less than 0.263 and −7.49, respectively. All exponential
comparisons here follow from the same degree 26 enclosures as on page 10.
Consequently the limiting upper bound is at most
0.01210 · 0.263 − 0.0004268 · 7.49 = −0.000014432.
Apply Lemma 3. The strict inequalities and continuity at fixed k also allow the
validation in Section 5.

11


Lluis Eriksson

Rare cross edges and community recovery

10 Passing from one group to many
In the notation of Section 2, the group sizes Mi need not concentrate uniformly. A
random vertex sees size 1 + Bin(n − 1, 1/q) in its group, so Mσv /N → 1 in mean square.
Call a group regular if |Mi /N − 1| ≤ N −1/4 . Irregular groups occupy oP (n) vertices
by the same variance bound. They contain oP (n) signal edges since the expected
signal degree of a vertex given its class size is (Mi − 1)p and this family is uniformly
integrable. The degrees in G have uniformly bounded second moments, since the
incident edge indicators at one vertex are independent with marginal d/n.
Conditional on labels, the signal graph on each regular group has mean parameter
Mi p → s. For s > 1, Lemma 4 holds uniformly for regular sizes by the sequence
formulation. More precisely, for any fixed tolerance the expected mass fraction of
groups failing a conclusion tends to zero, by conditioning on the size seen from a
random vertex. For incidence counts use uniform integrability again. Section 13 treats
the cut bound separately.
Cycle rank and components. For any fixed K, the proportion of vertices in
signal cycles of length at most K tends to zero by the local tree limit. The number of
vertex disjoint cycles of greater length is at most n/K. In particular every subgraph
of S of minimum degree two has oP (n) components, simultaneously. Therefore
|V (C(S))|/n → xs ,

|E(C(S))|/n → es ,

r(S)/n → ys

(7)

in probability. For s ≤ 1 the same conclusion with all limits zero follows since the
component of a random vertex converges locally to a finite Poisson tree. For any
fixed K one may test size at most K in radius K, then send K to infinity. In all
cases |E(S)|/n → s/2 by conditioning on labels and concentration, or by pairwise
independence. The convergences in (7) hold in mean as well.
Two explanations. Given G, draw (τ, S ′ ) independently of the truth from the
conditional law of (σ, S). All the preceding marginal estimates apply to both
explanations. Their overlap will follow from a uniform bound that does not treat the
second explanation as independent of the noise.

12


Lluis Eriksson

Rare cross edges and community recovery

11 Colours pay for the noise
Lemma 7. Let W be any vertex set, F ⊆ S[W ] a spanning subgraph on W and χ a
colouring into q classes of size at most 2N , constant on each component of F . Write
T for the number of edges of Z[W ] monochromatic under χ. Uniformly over these
choices,
T ≤ κ(F ) + oP (n).
Proof. Condition on S with at most Cn edges, for fixed C > s/2. Fix W, F . For any
admissible colouring there are at most nN eligible pairs. Hence
E[q T | S] ≤ (1 + (q − 1)b/n)nN ≤ ebn .
There are at most q κ(F ) colourings. For a violation by at least δn Markov’s inequality
and the union bound give
2(1+C)n ebn q −δn
after summing also over W, F . This tends to zero for each δ > 0.
Proposition 8. For I = S ∩ S ′ on all vertices,
r(S) − r(I) = oP (n),

r(S ′ ) − r(I) = oP (n).

Proof. Let H be the core of S ′ restricted to the union of regular τ groups. This
just drops entire components of the core. It loses oP (n) edges and κ(H) = oP (n),
counting only its own vertices. On W = V (H) take F with edge set E(H) ∩ E(S),
retaining isolates. Use τ in Lemma 7. Every edge in H outside F belongs to Z and is
monochromatic. Thus
r(S ′ ) = |E(H)| − |W | + oP (n) ≤ |E(F )| − |W | + κ(F ) + oP (n) ≤ r(I) + oP (n).
The two signal ranks agree to within oP (n) by (7). Monotonicity proves both claims.

This cancellation is the reason to count components of the common graph before
counting colourings. Paying for one colour per vertex would lose the entire contribution
from its forests.

13


Lluis Eriksson

Rare cross edges and community recovery

12 Recovering the hidden core
Cycle rank by itself cannot see a bridge. For example, two cycles joined by a long
path have the same rank after removing the path. We now show why this ambiguity
costs only oP (n) edges in the model.
Lemma 9. For s > 1 and any random I ⊆ S with r(S) − r(I) = oP (n), the difference
between C(S) and C(I) has oP (n) edges and vertices.
Proof. Write dv , fv for the two core degrees, extending by zero. The smaller core lies
in the larger. Since each core has oP (n) components, the rank identity gives
X(

)

(dv − 2)+ − (fv − 2)+ = 2(r(S) − r(I)) + oP (n).

v

At dv ≥ 3 the lost degree dv − fv is bounded by three times the corresponding
summand, including fv = 0. Each path of Section 6 survives in full or loses every
edge, since an internal vertex has just two possible incident core edges. Every missing
path charges at least one lost incidence at a branch. Thus oP (n) paths are lost. By
Lemma 4 and Section 10, paths with more than K internal vertices carry an arbitrarily
small proportion of the edges for large fixed K, and cycle components carry oP (n)
edges. The shorter missing paths cost at most K + 1 edges each. This proves the edge
claim and hence the vertex claim.
Matching the groups. Apply the lemma on both sides of Proposition 8. For fixed
mean greater than one, Lemma 11.10 of [4] rules out a cut of vanishing edge density
with both parts macroscopic in the core. This extends to varying means tending to
s > 1. Couple to the graph of fixed mean s − δ > 1 below the actual graph. Take
δ small enough that the smaller core misses fewer than ϵN/4 vertices of the larger
one with high probability by the census and continuity. A cut with both sides of
size at least ϵN/2 then restricts to a cut with both sides of size at least ϵN/4 in the
smaller core, with no more crossing edges. Apply the fixed mean lemma there, using
Mi /N → 1 to convert units.
If no component after deletion covers all but ϵN original core vertices, one can
group the remaining components, including isolated vertices, into two sets of at least
ϵN/2 each. Either take a single component of this size or accumulate smaller ones up
to this size. Here ϵ < xs /4 and the original core size is close to xs N .

14


Lluis Eriksson

Rare cross edges and community recovery

13 One permutation suffices
Choose a random vertex independently. For its true group the fraction of edges lost
from the signal core on passing to the common core tends to zero in probability, where
we divide by N . Indeed the number of regular groups losing at least δN edges is oP (q)
for every fixed δ > 0. The sampled group is regular with probability tending to one.
Here is a direct way to use the cut estimate. For fixed ϵ > 0 there is a deterministic
ηn ↓ 0 so that the loss in the sampled group is at most ηn N with probability tending
to one. The probability that an original core on a regular group has an ϵN/2 balanced
cut of at most ηn N edges tends to zero uniformly in its size. Otherwise choose a
sequence of sizes witnessing failure with probability bounded away from zero. The
comparison in Section 12 along that sequence gives a contradiction since Mi p → s
and Mi /N → 1. This only tests the original graph, so no independence of the deletion
is needed.
It follows that, outside groups of total size oP (n), each true group has a common
core component of size greater than 3xs N/4 and total signal core size less than 5xs N/4.
The same holds for the posterior groups. Each such common component lies in just
one group on either side. Discard components meeting exceptional groups on either
side. Among those remaining, two different components above the cutoff cannot share
a group, since 2(3xs /4) > 5xs /4. They define a partial matching, extendible to a
permutation. For arbitrarily small fixed ϵ the unmatched vertex mass in the true core
is at most ϵn + oP (n) by the preceding cut argument. The same holds in the posterior
core.
Report U = V (C(S ′ )) with labels τ and edges E(C(S ′ )). This proves the constructive
assertion of Theorem 2, since the core sets differ by oP (n) on both sides. Filling in all
abstentions arbitrarily achieves every fixed agreement guarantee below xs when s > 1.
Randomized rules here and in Lemma 3 suffice. For existence of deterministic rules
one may fix their random seeds at each n by averaging bounded normalized errors,
including the symmetric differences with normalization by n and truncation at one.
What is observable. Only a conditional sample is used by the rule. The common
graph and the matching in this argument use the truth for assessing the error. Neither
is supplied to the estimator.

15


Lluis Eriksson

Rare cross edges and community recovery

14 Why finite components cannot be labelled
We first give the estimator S itself in addition to the data. A signal component is
monochromatic. Conditional on S, possible assignments of colours to components
have weights proportional to
P M
i
(1 − p) i ( 2 ) .
(8)
Indeed, present signal edges contribute a common factor, and all prior labelings
have equal weight. Revealing Z and any independent random seed changes nothing.
Given the colours of all other components, a component of size j has probabilities
proportional to (1 − p)jmi , where mi excludes that component. At least half the
indices have mi ≤ 2N . Since N p → s,
max P(colour i | the others, S, Z) ≤ 2(1 − p)−2N K /q ≤ CK /q
i

(j ≤ K).

(9)

Fix K and δ > 0. If some permutation makes at least δn predictions correct on
components of size at most K, one can choose at least ⌈δn/K⌉ correct vertices from
distinct such components. For a specified subset and permutation the probability is at
most (CK /q)⌈δn/K⌉ by conditioning successively, since (9) holds for every assignment
of the other colours. Summing gives at most
2n q q (CK /q)⌈δn/K⌉ = o(1).
Here q = o(n) suffices even if q log q is larger than n. Therefore the maximum number
correct on bounded components is oP (n). This proves impossibility at and below s = 1
by Section 10. For every s, a rule with oP (n) errors selects only oP (n) vertices in these
components, also in expectation.
A consequence for entropy. By the same conditional bound and the chain rule,
H(σ | S) is at least the expected number of components of size at most K times
log q − log CK . It is at most Eκ(S) log q. At most n/K components were omitted.
Using (7) and then sending K to infinity gives the limit 1 − s/2 + ys after division
by n log q. Conditional on S, the observation is independent of the labels. Also
H(S | G) ≤ E|E(G)| log 2 = O(n) since S ⊆ G. This proves the information assertion
in Theorem 2.

16


Lluis Eriksson

Rare cross edges and community recovery

15 Detaching a tree without changing the observation
Assume s > 1. First consider signal components disjoint from the core. Those of size
at most K are covered by Section 14. For a random vertex the probability of lying in
any component larger than K tends to the probability that a Poisson tree of mean
s exceeds K vertices. This decreases to ρs as K grows. The largest components of
the regular groups already account for a fraction tending to ρs , by Theorem 3.1 of [4]
and Section 10. Except in groups of total size oP (n) they meet the core, since Section
13 gives a core component of linear size in the group and Theorem 3.6 of [4] gives
uniqueness at this scale. Thus the remaining large components have arbitrarily small
expected mass fraction for large K.
It remains to exclude reliable predictions on the trees hanging off the core. Here
the estimator sees only G and its independent random seed. For a vertex v outside
the core in a component meeting it, there is a unique edge e from v towards the core.
Deleting it detaches a tree T containing v. Indeed a cycle or two distinct paths back
to the core would enlarge the core.
Size of the detached tree. The expected fraction of vertices as above with |T | > K
tends to zero as n and then K tend to infinity. Here is a local proof that includes
vertices with many descendants at the first step.
Test whether there is an incident edge such that, after deleting it, the two ends
lie in disjoint connected sets each of size K. This is a fixed radius test. An off core
vertex with |T | > K passes using its parent edge unless the other side has fewer than
K vertices. That other side contains a cycle, so an exception requires a cycle within
distance K + 1 of the vertex, an event of vanishing probability at a random root. Also
core vertices pass except for a vanishing fraction, since in a tree neighbourhood two
directions in the core allow two disjoint segments of the required size.
The limiting probability of passing is the probability of the same event at the root
of the Poisson tree. As K increases, this decreases to the probability of an incident
edge with infinite trees on both sides, exactly xs . Here we use local finiteness at
the root. Subtracting the core density proves the assertion. We may further require
degG (v) ≤ D with loss tending to zero as D → ∞.
Switch. For each selected v as above with these bounds, remove e from S, put it in
Z and recolour T with any one of the at least q/2 colours of size at most 2N outside
T . This does not change G or the selection. Compare the original probability of the
labelled marked graph with that of each image. The factor for the removed signal
edge is p, the noise ratio is at most n/b, and at most 2N K extra absent signal pairs
within a colour can appear. The ratio is at most
(pn/b)(1 − p)−2N K ≤ CK,b,s q.

17


Lluis Eriksson

Rare cross edges and community recovery

16 The cost of abstention
Fixing the selected vertex v in a target state, its tree is now its signal component, of
size at most K. There are at most D possibilities for the former parent edge. For
each, the old tree colour must equal the parent colour and there are two possibilities
for its former noise status. No other data are lost. Let AK,D count eligible selected
vertices in the source and BK count all selected vertices on signal components of size
at most K. For a fixed estimator seed, sum the probability bound of Section 15 over
the switches. The multiplicities just computed give
(q/2)EAK,D ≤ 2DCK,b,s qEBK ,

EAK,D ≤ 4DCK,b,s EBK .

After averaging over seeds, Section 14 makes the last bound o(n) for fixed K, D
whenever the errors are oP (n). Taking the size and degree cutoffs to infinity proves
the converse of Theorem 2. It is essential that the rule acts on the unchanged graph.
Giving it the actual signal edges would invalidate this step.
Discussion. Cycle rank controls the number of hidden edges that can be replaced
at low probability cost. It does not by itself control which vertices are lost. The
degree estimate of Section 12 uses the path tails to supply that information. In the
reverse direction, discarding the label on a single branch can look harmless because
the group names are arbitrary. The small component argument pays explicitly for all
permutations before using the switch.
The limit at fixed q followed by b ↓ 0 tests a different scale. In that case the error
from a union bound over all subgraphs of S in Section 11 could swamp the cycle
rank. Counting only short paths in a candidate dense subgraph avoids that bound.
The factor between the two extreme constants in Section 1 remains. In particular we
have no proof that an optimal test near the percolation line must use a subgraph of
minimum degree two. Optimizing t describes just the displayed family of bounds.
Scope of the threshold. At fixed q the probability of success need only tend to
one for a gain depending on a, b, q. At growing q we obtain a fixed positive agreement.
No assertion here requires a fixed gain as s itself tends to one. The estimates on
both sides leave open the finite size scaling in a joint limit where s varies with n.
The exhaustive choice of a witness and posterior sampling are information theoretic
procedures.

18


Lluis Eriksson

Rare cross edges and community recovery

17 The limit of rare cross edges
For increasing q the order in which the noise vanishes matters. Unlike the upper
bound in Section 16, the small component estimate is uniform down to zero noise.
Here is the resulting distinction.
Theorem 10. Let q, N → ∞, s > 0 be fixed and b = bn ≥ 0 tend to zero. The sharp
fraction that can be labelled with oP (n) errors is ρs . Even if errors are allowed, no
full assignment has agreement exceeding ρs + oP (1), and agreement converging to ρs is
attainable.
Proof. The conditional bound (9) and its permutation argument are unchanged. For
fixed K, the proportion in signal components larger than K converges in probability
to the probability that a Poisson tree of mean s has more than K vertices. This
follows by the same regular group argument as in Section 10, using a local event.
As K → ∞ the probability decreases to ρs . This proves the upper bound, including
s ≤ 1.
For s > 1, take the same posterior draw. Now |E(S) △ E(S ′ )| = oP (n) since the
number of noise edges in either explanation has expectation at most bn n/2. In each
explanation mark the largest signal component of each regular group, breaking ties by
vertex order. Their sizes are within ϵN of ρs N except on groups of total size oP (n),
for each fixed ϵ > 0. The second largest component in these groups has size at most
ϵN with the same exception by Theorems 3.1 and 3.6 of [4].
Apply Theorem 3.9 of [4] to deletion of the edges absent from the other explanation.
The sampled group argument of Section 13 applies with the largest component in
place of the core. Thus in both explanations, outside exceptional groups of total size
oP (n), the intersection graph has a component of size at least (ρs − ϵ)N inside each
marked component. Take ϵ < ρs /4. Such a component, unless in an exceptional group
on the opposite side, must lie in its marked component there too. There is room for
only one such intersection on each side.
Match along these components. Reporting the posterior labels on the posterior
marked components loses at most 2ϵn + oP (n) vertices, for every such ϵ. Filling in the
other vertices gives the full assignment result.

19


Lluis Eriksson

Rare cross edges and community recovery

18 Finite verification
The asymptotic results are proved in the preceding sections. The companion
calculations check the following finite parts. The integer representation of a graph
uses one bit per unordered pair.
Object checked

Count

Graphs on five vertices
Path cutoffs on these graphs
Nested graph pairs on five vertices
Nonempty size and edge count bins on six vertices for (2)
Pairs of ternary assignments on four vertices
Joint label, signal and noise states on four vertices
Admissible colourings in the noise sum on four vertices
Marked tree changes with all three target colours

1024
5120
59049
20
6561
33792
144
6912

For the assignment checks n = 4, q = 3, s = 9/8, b = 1/2. Thus the signal
probability within groups is 27/28 and the noise probability is 1/8. The observed
probabilities are 31/32 and 1/8. The largest ratio in the tree changes is 189. The
small sample is deliberately dense so that the common core and tree cases can both
occur. The colour sum check uses a cap of two vertices per colour. Independent tests
compare peeling with enumeration of subgraphs and count even subgraphs to recover
cycle rank.
The Lean proofs cover finite statements, including the peeling inequality, degree
charges, a path length bound, the cancellation of colour counts, algebra of the two
sample estimate, and the cleared rational tests on pages 10 and 11. They take numerical
incidence relations and probability inequalities as hypotheses where indicated. Neither
random graph limits nor the two recovery theorems have been formalized. The Taylor
remainder estimate uses the analytic argument on page 10.
Relation to earlier bounds. The comparison in Section 3 is elementary once the
published bounds are used. The steps responsible for the upper estimate in (1) are
trimming within a group, bounding the cost of the resulting witness and using an
exponentially unlikely null event. For increasing q the critical step is the comparison
with the common graph in Section 11. Both the latent graph representation and
the idea of using small components in the converse occur in [5]. The proof here
accounts for the dependence on class sizes in (8) and the permutation chosen after
the observations.

20


Lluis Eriksson

Rare cross edges and community recovery

References and source notes
[1] E. Abbe. Community detection and stochastic block models: recent developments.
arXiv 1703.10146v1 (2017), Section 4.6.1, Corollary 4 and Remark 6. The parallel
statement in arXiv 1703.10146v3 is Remark 8. We use the notation for edge
probabilities from the first version.
[2] E. Abbe and C. Sandon. Detection in the stochastic block model with multiple
clusters: proof of the achievability conjectures, acyclic BP, and the information
computation gap. arXiv 1512.09080v4 (2016). Definitions 1 to 4, Corollary 1,
and the equation immediately preceding Corollary 3. The conjecture under
consideration is Remark 3 on page 13. Section 3 expands their typicality bound.
[3] J. Banks, C. Moore, J. Neeman and P. Netrapalli. Information theoretic thresholds
for community detection in sparse networks. arXiv 1607.01760v1 (2016). See their
overlap calculation and Lemma 1, and the discussion of the strongly assortative
limit. We give the restricted likelihood argument in full in Section 4.
[4] B. Bollobás, S. Janson and O. Riordan. The phase transition in inhomogeneous
random graphs. arXiv math/0504589v3 (2006). Theorems 3.1, 3.6 and 3.9,
Proposition 8.11, Lemmas 11.4, 11.5, 11.9 and 11.10 and equation (11.8). Our
application within a regular group uses a single type, so the irreducibility condition
holds automatically.
[5] B. Chin, E. Mossel, Y. Sohn and A. S. Wein. Stochastic block models with
many communities and the Kesten and Stigum bound. arXiv 2503.03047v3 (2026).
Definition 1.1 and Theorem 1.7. Section 4 gives the representation by adding
independent noise. We adopt their independent label convention.
[6] Y. Gu and Y. Polyanskiy. Nonlinear logarithmic Sobolev inequalities for the Potts
semigroup and applications to reconstruction problems. arXiv 2005.05444v2 (2022).
Proposition 2, equation (13) and Theorem 7. Their impossibility statement for
gain in expectation also rules out gain with probability tending to one.

21
