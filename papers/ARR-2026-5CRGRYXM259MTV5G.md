# Hidden quartets in a planted parity problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/](https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/ARR-2026-5CRGRYXM259MTV5G-v1.pdf](https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/ARR-2026-5CRGRYXM259MTV5G-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5CRGRYXM259MTV5G` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics and Theoretical Computer Science, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave145v2
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265crgryxm259mtv5g.v1](https://n2t.net/ark:/77985/a1arr20265crgryxm259mtv5g.v1)

## How to Cite

> Lluis Eriksson (2026). Hidden quartets in a planted parity problem. AIRR.SCIENCE, ARR-2026-5CRGRYXM259MTV5G (v1). https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/

```bibtex
@article{arr_2026_5crgryxm259mtv5g,
  author  = {Lluis Eriksson},
  title   = {{Hidden quartets in a planted parity problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5CRGRYXM259MTV5G (v1)},
  url     = {https://airr.science/papers/ARR-2026-5CRGRYXM259MTV5G/},
}
```

## Abstract

Can short loops on a small set of vertices improve recovery throughout a planted random formula? We give a ternary parity problem with correlated scopes in which they do. Bayesian sum product initialized at the prior and rounded to coordinate modes returns the all zero solution, with expected Hamming loss 3n/5. We also bound its loss from below for initial means of order 1/d with a small explicit constant. We make no comparison for general random starts. A nearly linear algorithm starts from products of observations on hidden quartets. It satisfies every clause and achieves any prescribed positive expected error fraction at sufficiently large fixed mean degree. For growing degree we determine the leading optimal loss and the limiting error law at the threshold for exact recovery. In an asymptotic regular construction with very large fixed degree, the gap persists even as neighbourhoods of growing radius become trees with high probability. The question. Andrea Montanari asked in AIM Problem 1.6 [1] for a planted random constraint satisfaction problem where an algorithm taking n logO(1) n time improves on belief propagation by a linear amount in expected Hamming distance. We take belief propagation to mean Bayesian sum product with prior initialization and coordinate modes. Both outputs satisfy every clause, even when recovery fails. Section 3 controls perturbations within 1/(80⌈100d⌉) in each initial

## Full Text

AIRR.SCIENCE · ARR-2026-5CRGRYXM259MTV5G v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

STATISTICAL INFERENCE

Hidden quartets in a planted parity problem
Lluis Eriksson
Abstract. Can short loops on a small set of vertices improve recovery throughout a planted
random formula? We give a ternary parity problem with correlated scopes in which they do.
Bayesian sum product initialized at the prior and rounded to coordinate modes returns the all
zero solution, with expected Hamming loss 3n/5. We also bound its loss from below for initial
means of order 1/d with a small explicit constant. We make no comparison for general random
starts. A nearly linear algorithm starts from products of observations on hidden quartets. It
satisfies every clause and achieves any prescribed positive expected error fraction at sufficiently
large fixed mean degree. For growing degree we determine the leading optimal loss and the
limiting error law at the threshold for exact recovery. In an asymptotic regular construction with
very large fixed degree, the gap persists even as neighbourhoods of growing radius become trees
with high probability.
The question. Andrea Montanari asked in AIM Problem 1.6 [1] for a planted random constraint
satisfaction problem where an algorithm taking n logO(1) n time improves on belief propagation
by a linear amount in expected Hamming distance. We take belief propagation to mean Bayesian
sum product with prior initialization and coordinate modes. Both outputs satisfy every clause,
even when recovery fails. Section 3 controls perturbations within 1/(80⌈100d⌉) in each initial
mean. Starts of fixed positive magnitude as d grows and models with independent uniform scopes
alone lie outside this comparison.
The mechanism. A hidden variable is a sign or zero. Each clause reports the product of three
signs, with a fair coin replacing the product if any entry is zero. Every single clause leaves each
marginal unchanged. Four vertices carrying all four triples have a different property. Multiply
the reports on the three faces incident to one vertex. Each of the other variables occurs twice, so
the result estimates the sign at the chosen vertex.
j
Zi = Yijk Yijl Yikl
E[Xi Zi ] = (3/5)4 = 81/625

i
k

l

A single signed report has zero overlap.

The raw quartet estimate actually loses more coordinates than the constant solution. Its value
lies in its signed correlation. Successive sums of products amplify that correlation. Finally a rare
false sign can implicate several correct neighbours. A local comparison of vote counts resolves
those conflicts down to the optimal Poisson limit.


Lluis Eriksson

Hidden quartets in a planted parity problem

1 The formula and the results
Let X1 , . . . , Xn be independent, each taking values in {−1, 0, 1} with
P(Xi = 0) = s = 2/5,

P(Xi = 1) = P(Xi = −1) = a/2 = 3/10.

Call a nonzero vertex active. A clause on an unordered triple e of distinct vertices with sign
∏
y ∈ {1, −1} accepts x if i∈e xi ∈ {0, y}. Draw the sign uniformly from those accepting the
plant. Independently over occurrences conditional on X and the scopes,
(

P(Ye = y | X) = 12

1+y

)
∏

Xi .

(1)

i∈e

Here and below an edge denotes an occurrence when counting observations.
Scopes. Fix C = 223 and d > C. Independently of X, take a uniformly random collection of
(
)
⌊Cn/(4d)⌋ disjoint quartets. Include all four triples of each. Independently put Pois(d/ n−1
2 )
additional occurrences on every triple. We call these the bulk. Given d, the decoder sees only the
signed multiset. There are nd/3 bulk clauses in expectation and at most Cn/d others. These
extra clauses have exactly the same predicate and law (1). When d grows they occupy a vanishing
fraction even of the vertices.
Theorem 1. At every sufficiently large fixed d the following statements hold as n → ∞. Bayesian
belief propagation from the prior returns zero everywhere, with expected loss an. From a whole
neighbourhood of starting messages its expected loss is at least (a − od (1) − on (1))n, uniformly in
the number of rounds. There is a randomized algorithm taking n logO(1) n bit operations whose
output H satisfies the formula and
lim sup
n→∞

E Ham(H, X)
≤ (2s + od (1))e−λ ,
n

λ = 21 a2 d = 9d/50.

Here od (1) tends to zero as d → ∞. In particular one may fix a single density giving a gap
greater than n/2 for all large n.
Theorem 2. Let d → ∞ with λ ≤ (6/5) log n. Even allowing unrestricted estimates G,
inf E Ham(G, X) ∼ E Ham(H, X) ∼ (4/5)ne−λ .
G

If λ = log n + c + o(1) for fixed real c, put Pc ∼ Pois((4/5)e−c ). For every fixed integer k ≥ 0,
lim sup P(Ham(G, X) ≤ k) = lim P(Ham(H, X) ≤ k) = P(Pc ≤ k).
n

G

n

Exact recovery thus has limiting probability exp(−(4/5)e−c ). For λ − log n → ±∞ in the
indicated range the optimal probability tends respectively to one and zero. All logarithms are
natural unless a base is displayed.

2


Lluis Eriksson

Hidden quartets in a planted parity problem

2 Which belief propagation is being compared?
With prior p as on page 2, the posterior is proportional to the product of the priors and (1).
Scope probabilities cancel because the scopes are independent of X. Write mi→e for the mean
of a variable message. Given messages from the other two endpoints j, k, the factor sends a
likelihood proportional to 1 + te x at i, where
te = Ye mj→e mk→e .
For outgoing messages omit the destination factor. For a decision use all incident factors. In
either case the three unnormalized weights in order 0, 1, −1 are
4,

3

∏

(1 + te ),

e

3

∏

(1 − te ).

(2)

e

Normalize to form the next message. Use simultaneous rounds, and the most probable symbol
for decisions. Break ties in a fixed order. To ensure feasibility from arbitrary starts, set all
endpoints of violated clauses to zero. This last operation can only increase the number of zeros.
Exact starts. All the prior means vanish. Thus (2) always gives the prior and the unique mode
is zero. The same holds after pinning any previously chosen zeros, since such factors become
constant. Hence choosing modes sequentially with reinitialization gives the same answer in any
order. If instead sum product uses the acceptance indicator as the factor with the given prior,
each factor attains its maximum at zero whatever its input messages. Zero is again the unique
variable mode. The comparison excludes preprocessing the graph for loops, informative starts,
and decoding from the graph by an additional algorithm after reading the messages.
Small means. If u = e |te | ≤ 1/10, each product in (2) differs from one by at most 2u. This
follows by adding one factor at a time, since each partial product has modulus at most two by
the same induction. The mode is zero, the denominator exceeds six and the absolute new mean
is at most 2u. In particular the derivative of the simultaneous mean update at the prior is zero.
On a graph of maximum degree D ≥ 1, initial means of modulus at most 1/(10D) keep all modes
at zero forever. For growing d in Theorem 2 we can take D = 100⌈d + log n⌉ with probability
tending to one by a Poisson tail bound.
∑

The issue at fixed density. The maximum degree diverges with n. We next give a radius
depending on d only. The proof allows arbitrary dependence of the initial messages on the
observations within that radius. In particular there is no restriction on the precision of the
messages or on how a stopping time depends on their trajectory.

3


Lluis Eriksson

Hidden quartets in a planted parity problem

3 Stability at constant mean degree
Group each quartet into one unit, leaving other vertices as singletons. Set D = ⌈100d⌉. Initially
mark the units containing a vertex of total degree exceeding D, and all units meeting a bulk triple
with two vertices from the same unit. Iteratively mark any unit with at least two contacts with
already marked units. Count one contact for each pair consisting of a vertex in the candidate
unit and a vertex in a marked unit in one bulk occurrence. Write F for the final union of marked
vertices.
Lemma 3. For all sufficiently large fixed d, |F | ≤ 8d−12 n with probability tending to one.
Proof. Condition on the units and put b = ⌈d−12 n⌉. Each pair lies in a Poisson number of bulk
occurrences of mean 2d/(n − 1). There are at most 3Cn/(2d) pairs within units. Thus at most
4C bulk occurrences in expectation have a repeated unit. By Markov’s inequality these mark at
most 2 log n units with high probability.
∑

Let V = i ξi count vertices of degree above D, with indicators ξi . Degree is a Pois(d) variable
plus a fixed offset of zero or three. The Poisson tail bound e−d (ed/x)x at x = 100d − 3 gives
EV ≤ ne−100d ≤ b/64 for large d. For i ̸= j let S count bulk occurrences containing both
vertices. Deleting these gives independent indicators ξi′ , ξj′ since their remaining Poisson families
are disjoint. They can only decrease and are unchanged when S = 0. Hence
E[ξi ξj ] ≤ E[ξi′ ]E[ξj′ ] + P(S > 0) ≤ E[ξi ]E[ξj ] + 2d/(n − 1).
Summing yields Var V ≤ (1 + 2d)n. By Chebyshev’s inequality P(V > b/32) ≤ 642 (1 + 2d)n/b2 =
o(1) for fixed d. With high probability at most b/32 + 2 log n ≤ b/16 units are initial.
Suppose the process reaches b units. The first b receive at least 2(b − b/16) contacts at their times
of addition. Every unit meeting a bulk triple with a repeated unit is initial, so these contacts
come from transversal triples. Let Nj count transversal bulk triples having exactly j endpoints
( )
among these units. Each contributes at most 2j contacts. Thus N2 + 3N3 ≥ 15b/8 and hence
N2 + 2N3 ≥ 5b/4. For a fixed set of b units the two counts are independent Poisson variables
with means bounded by Kdb2 /n and Kdb3 /n2 for an absolute K. With w = n/(db) > 1, the
union bound gives
( )

ib
n −5b/4 N2 +2N3 h 1+2K 5/4
w
Ew
≤ e
d (b/n)1/4 = o(1),
b

where the moment on the left can be replaced by its maximum over sets. Each unit contains at
most four vertices. This proves the claim.
□
A uniform bound for all rounds. Let r = 1/(20D). Start all variable means with modulus
at most r/4 = 1/(80⌈100d⌉). Outside F maintain the bounds r on all outgoing means and r/4
on means sent to any edge touching F . Indeed a vertex outside has at most one such edge
and it has just one marked endpoint. Omitting that edge gives u ≤ Dr2 and hence mean at
most 2Dr2 ≤ r/4. Including it gives u ≤ Dr2 + r/4, since its other unmarked endpoint sends a
small mean to that edge. This gives mean below r and mode zero. The bounds hold inductively
regardless of the messages inside F . The expected loss is at least an − E|F |, proving the stability
assertion.

4


Lluis Eriksson

Hidden quartets in a planted parity problem

4 Finding and using the quartets
Discovery. Enumerate all sets of four spanning all triples, ignoring multiplicity. Except with
probability O((1 + d)4 /n4 ) these are precisely the hidden quartets. A false set contains at most
one supplied triple since two of its triples have union the entire set. The number of sets containing
one supplied triple is O(n2 ) and the number containing none is O(n4 ). A missing triple appears
independently with probability O(d/n2 ). This proves the bound, conditional even on the quartet
locations.
For each discovered set reserve one occurrence of each triple, chosen independently of signs.
When occurrences are indistinguishable as to origin we first randomly order them. For the proof
use an auxiliary experiment reserving on the actual quartets, with the same ordering. Conditional
on X and the counts, the signs on any repeated scope are exchangeable and independent. Thus
the auxiliary experiment has independent reserved and bulk data given the plant and locations,
with the original laws. The true procedure agrees with it when discovery is correct. We never
condition the remaining graph on successful discovery.
Starting scores. For each member i of a quartet put Zi equal to the product of the three
reserved signs incident to it. Else put Zi = 0. Given the plant, the conditional mean of Xi Zi is
the product of Xi4 and the squares of the other three variables. It is the indicator that all four
are active. Hence the mean is a4 . On a quartet the error probability of the raw sign is
1 − (a + a4 )/2 = 397/625 > 3/5.
Write r(z) = n−1 i Xi zi , q(z) = n−1 i zi2 , R(z) = r(z)2 /q(z), setting the ratio to zero at
the zero vector. By independence between quartets and Hoeffding’s inequality, except with
probability smaller than any inverse power of n,
∑

∑

R(Z) ≥

Ca8
,
2d

r(Z) > 0.

(3)

Indeed, given the locations, let m = ⌊Cn/(4d)⌋ and let Wg average Xi Zi over quartet g. These
∑
m variables are independent, lie in [−1, 1] and have mean a4 . Since r(Z)/q(Z) = m−1 g Wg ,
(

r(Z)
3a4
<
P
q(Z)
4

)

≤ exp(−ma8 /32).

Here m = Ω(n/ log n) and q(Z) = 4m/n ≥ 8C/(9d) for large n. On the complementary event
R(Z) ≥ q(Z) · 9a8 /16, giving (3).
Estimates on disjoint data. Thin the bulk into two equal parts by fair coins. From each part
independently, using the common Z, construct a preliminary ternary estimate as described next.
The estimate from each part will be used to interpret the observations of the other part. Each
testing half is independent of the estimate used on it conditional on the plant and locations. This
uses every bulk occurrence. The reserved clauses also participate in the final correction.

5


Lluis Eriksson

Hidden quartets in a planted parity problem

5 Amplifying a small correlation
An oriented layer of intensity b consists of independent lists at each vertex i. The list has Pois(b)
entries. Each consists of a uniformly random distinct unordered pair j, k from the other vertices,
with the sign from (1) on the triple. From either half of the bulk, assigning a fraction 6b/d to
this layer and orienting towards a uniform endpoint realizes exactly this law. Disjoint categories
in Poisson thinning give independent layers conditional on X.
Set T = ⌈log2 log2 d⌉. In each half use the intensities
bt = d/(32 · 2t )

(0 ≤ t < T ),

blast = d/16.

Their sum is less than d/8, so the allocation fits. Unassigned edges remain in their half. Start at
z = Z. At each layer replace z simultaneously by the integer scores
Ui =

∑

Y z j zk .

(4)

(j,k,Y ) at i

b i = sgn Ui if 4U 2 > q(U ) and zero otherwise.
After the last layer output X
i

Lemma 4. There is an absolute K such that each preliminary estimate has at most Kn/d
errors except with probability O(n−4 ) in the auxiliary experiment, for all sufficiently large d and
n in the two regimes of the theorems.
One layer. For f ∈ Rn write Pi (f ) for the average of fj fk over the allowed pairs. With X and
past layers fixed, Ui are independent and
EUi = bXi Pi (Xz),

2

Var Ui = bPi (z ),

Pi (f ) =

(

∑
2
2
j̸=i fj ) −
j̸=i fj

∑

(n − 1)(n − 2)

.

Products of vectors are coordinatewise. The variance uses the second moment of one summand
because the list length is Poisson.
Concentration. With failure probability O(n−8 ) the active proportion is within n−1/3 of a,
and all bulk degrees are at most L = ⌈log2 n⌉2 for large n. Without conditioning on the degree
event, truncate each new list at L for the moment estimates. With earlier lists so truncated,
T +1
∥z∥∞ ≤ L2
= no(1) , by induction from (4). Truncation changes first and second moments by
less than any inverse power of n, by the Poisson tail and the fourth moment of the list length.
Let F be generated by X, Z and the earlier layers. Put µ = br(z)2 . Take Vi in turn to be Xi Ui ,
Ui2 or (Ui − µXi )2 , using truncated lists. Given F these variables are independent across i and
T +3
bounded in modulus by Bn = (L + 1)2
= no(1) since b ≤ L. Thus
(

P

1∑
(Vi − E[Vi | F]) > n−1/4 | F
n i

)

√ )
n
≤ 2 exp − 2 .
2Bn
(

6


Lluis Eriksson

Hidden quartets in a planted parity problem

6 Why the amplification reaches constant overlap
Put r = r(z), q = q(z) and µ = br2 . Hoeffding’s inequality for the truncated averages and the
pair formula give, simultaneously through the last layer,
r(U ) = aµ + O(n−1/4 ),
n

−1

∑

2

2

(Ui − µXi ) = bq + O(n

−1/4

q(U ) = bq 2 + aµ2 + O(n−1/4 ),

).

(5)
(6)

i

Indeed deleting an index and the diagonal costs n−1+o(1) uniformly in each pair average. Replacing
the active proportion costs n−1/3+o(1) . The preceding conditional bound is uniform in the past.
Average it and sum over the three statistics and the 2(T + 1) layers in the two halves. Including
the exceptional degree and label events gives total failure probability O(n−7 ).
All nonzero leading terms used for division are at least n−o(1) . To see this, initially r, q ≥ (10d)−1
on the concentration event. Both new values are at least a quarter of the square of the old one
whenever the errors in (5) are smaller than a quarter of that square, since b ≥ 1. The resulting
T +1
lower bounds are at least (40d)−2
= n−o(1) , validating the induction.
Growth. Set u = bR(z)2 = µ2 /(bq 2 ). From (5), uniformly,
R(U ) = (1 + o(1))

a2 u
4u
1
≥
≥
min(u, 1).
1 + au
25(1 + u)
16

Write z0 = Z and let zt+1 be the scores produced by the layer of intensity bt , for 0 ≤ t < T . The
last layer acts on zT . Every intensity is at least bT −1 > d/(32 log2 d) ≥ 256 for sufficiently large
d. Hence once a ratio R(zt ) reaches 1/16 we have u ≥ 1 in that layer and in every later one, and
the ratio stays at 1/16 or higher. Define the auxiliary weights βt = d/(32 · 2t ) for 0 ≤ t ≤ T , so
that βt = bt for t < T and βt+1 = βt /2. We use βT only to scale R(zT ). Put St = βt R(zt ). We
have S0 ≥ Ca8 /64 > 64 by (3). If R(zt+1 ) < 1/16 for some 0 ≤ t < T , then u < 1 in layer t and
R(zt+1 ) ≥ bt R(zt )2 /16, that is St+1 ≥ St2 /32. If R(zt ) < 1/16 for all 1 ≤ t ≤ T , induction would
T
give ST ≥ 32 · 22 ≥ 32d. Yet ST ≤ βT < d by Cauchy Schwarz. Therefore R(zT ) ≥ 1/16.
Reading the signs. In the last layer
u = blast R(zT )2 ≥ d/4096. Consequently q(U )/µ2 =
p
a + O(1/d) + o(1) and the threshold q(U )/2 lies between µ/4 and 3µ/4. Each mistake costs at
least µ2 /16 in (6). The error fraction is at most 16/u + o(1/d), proving Lemma 4.
□
Bit operations. Abort to the all zero solution on overlapping discoveries or any degree exceeding
L + 3, stopping the input scan after n(L + 3) occurrences if necessary. Neighbour lists and
sorted triples allow quartet enumeration in O(n(L + 3)3 log n) word operations. Scores need
O(2T log(L + 2)) bits. The thinning probabilities are dyadic. For uniform choices draw the
minimum number of bits covering the range, rejecting overflow. Capping each draw at 16⌈log2 n⌉
attempts costs O(n−5 ) in total failure. Only the schedule and integer parts of decision thresholds
need be supplied for a real parameter d.

7


Lluis Eriksson

Hidden quartets in a planted parity problem

7 Votes and correction of disagreements
Each bulk triple sends a vote to each endpoint i. With j, k the other endpoints, its vote is
bj X
b k using the estimate from the opposite half. Ignore zero votes. Count the two signs at i
Ye X
+
as Ai , A−
i , and let Mi be their maximum. Put η = 1/10000. Form a tentative assignment z by
the rule
⎧
⎨the sign with more votes, min(A+ , A− ) ≤ ηλ < M ,
i
i
i
zi =
⎩0,
otherwise.
Inspect all clauses, including reserved ones. For each violated triple mark all its endpoints of
minimum M on that triple. Simultaneously replace marked symbols by zero to get H. Every
violation disappears and no new one can occur.
Ideal counts. Let Ni+ , Ni− count ideal votes computed with X in place of each preliminary
estimate and including reserved clauses. Write Ji for their maximum. For an active vertex all its
ideal votes are its true sign. For a zero vertex the signs of its nonzero votes are independent fair
coins conditional on the scopes and labels. Define
W = {i : Xi = 0, min(Ni+ , Ni− ) ≤ 2ηλ},
B = {i : Xi = 0, min(Ni+ , Ni− ) = 0, Ji ≥ λ/2}.
The decoder does not know either set. We will show that its error set agrees with B up to an
error negligible on the scale ne−λ .
Three local conditions. Call a vertex defective if any of the following requirements fails there.
1. Both observed counts differ from the corresponding ideal counts by at most ηλ/4.
2. An active vertex has Ji > λ/10. A vertex in W has λ/2 ≤ Ji ≤ 7λ/5.
3. On each incident triple there is at most one member of W. If there is one, every active
endpoint on the triple has J > 8λ/5.
Let D consist of the defective vertices and all their neighbours in any clause.
Lemma 5. Outside D we have Hi ̸= Xi exactly when i ∈ B.
Proof. At any nondefective vertex an active sign is tentatively correct. A tentative nonzero at
a zero vertex requires membership in W. A vertex of B receives the unanimous sign tentatively.
These statements follow directly from the first two conditions.

8


Lluis Eriksson

Hidden quartets in a planted parity problem

8 The cost of local exceptions
Consider a vertex outside D. Any incident violation involves a single tentative false sign, with the
other two endpoints genuinely active. In that case the false sign has strictly smaller score than
either neighbour, since 7/5 + η/4 < 8/5 − η/4. Hence an active centre is safe. If the centre itself
carries a tentative false sign, the violations incident to it are exactly the ideal votes dissenting
from that sign. One dissent suffices for removal. A unanimous sign survives and the second
condition then places the vertex in B. This proves Lemma 5.
□
Lemma 6. In either regime, for all sufficiently large d and then sufficiently large n, the algorithm
satisfies
E |{i : Hi ̸= Xi } △ B| ≤ O(ne−1.01λ ) + O(n−2 ).
(7)
Proof. It suffices to bound the number of defects, with weight one plus twice the total degree
at each defective vertex. Degrees larger than 100d contribute O(ne−10d ) in expectation even
with this weight, by the Poisson tail. The rest cost at most 1 + 200d per vertex. A failure of
discovery, a preliminary bound or the algorithmic caps costs at most n in (7), giving O(n−2 )
after averaging. We work in the auxiliary experiment.
Errors in votes. Condition on the plant and the opposite preliminary estimate, with at most
Kn/d errors. For each fixed centre the number of occurrences in this testing half hitting any
erroneous other endpoint is Poisson of mean at most 2K for large n. This uses the opposite half
only for the conditioning. In each half the probability of exceeding ηλ/16 is exp(−Ω(d log d)).
Each affected occurrence changes each count by at most one, and omitting at most three reserved
votes still leaves room below ηλ/4 for large d. A union bound combines the halves. No joint
independence between the two tests is required.
Ideal count tails. Fix the labels with active proportion within n−1/3 of a, discarding an
event of probability exp(−Ω(n1/3 )). Conditional on these labels the bulk count at an active
centre is Poisson with mean 2λ + o(1). At a zero centre the two bulk counts are independent
Poisson of means λ + o(1) by thinning. Indeed the partner pair must be active, with probability
a2 + O(n−1/3 ). All errors here are uniform even after fixing the quartet locations. Reserved
counts shift each coordinate by at most three.

9


Lluis Eriksson

Hidden quartets in a planted parity problem

9 The joint tail at a disputed triple
For b, v > 0 put Ib (v) = b − v + v log(v/b). For a Poisson variable of mean bλ + o(1) the tail
beyond vλ + O(1) on the side away from b is bounded by exp(−Ib (v)λ + O(1)), by exponential
Markov with parameter log(v/b). Write w = I1 (2η). We give the exponents used in the proof,
with rational lower bounds rounded down.
Event

Exponent

Lower bound

Small active count
Membership in W for a zero
Member with low maximum
Member with high maximum
Member beside low active count
Two members together

I2 (1/10)
w
w + I1 (1/2)
w + I1 (7/5)
w + I2 (8/5)
2w

1.600426
0.998096
1.151522
1.069157
1.041066
1.996193

The two rows involving a maximum use independence of the two signs and a union over which is
smaller. Membership alone has exponent less than one. This is why keeping every tentative sign,
or erasing an entire triple on a single dissent, would not justify (7).
Joint estimates. Count offending bulk occurrences by inserting a distinguished edge and
multiplying its bad event probability by its intensity. This identity follows by shifting the Poisson
mass by one, using jP(N = j) = EN P(N = j − 1). Give the inserted edge its own independent
sign conditional on the plant. A reserved occurrence can instead be considered directly. In either
case discard the distinguished edge, all reserved edges and all bulk occurrences touching two
or more of the three endpoints when bounding the required lower tails. Discarding helps those
events. The remaining counts at distinct endpoints come from disjoint Poisson families, each
losing O(d/n) in bulk mean. Thus the two exponents in each of the last two rows add. This
argument also covers repeated triples.
Summing the last two bounds over endpoint choices costs only an absolute constant per occurrence.
There are O(nd) occurrences in expectation. Combining these estimates with the preceding
page, the expected weighted count is bounded by O(nd2 e−1.04λ ) plus the stated exceptional costs.
Absorbing the polynomial in d proves (7).
□
Why the estimates separate. Conditioning a zero to have very few votes of one sign leaves the
opposite sign count near λ. At an active neighbour the typical count is 2λ. This factor of two
pays for distinguishing the endpoints, even though a single dissent provides no such distinction
by itself.

10


Lluis Eriksson

Hidden quartets in a planted parity problem

10 How many errors remain?
Write B = |B| and DH = Ham(H, X). Lemma 6 bounds E|DH − B| by the right side of (7).
Conditional on X and the quartets, the ideal counts at distinct zero vertices are independent.
Indeed any occurrence informative for a zero has exactly one zero endpoint. This also applies to
the reserved signs.
Let m be the number of active vertices. For a zero outside the quartets the exact conditional
probability of membership in B is
−v

2e

d m
2
v = (n−1
).
2 2
( )

P{Pois(v) ≥ λ/2},

(8)

One sign must be absent and the other plentiful. For any zero in a quartet the probability
is at most 2e−v by absence of one bulk sign. On the typical label event v = λ + o(1). The
exceptional label probability is negligible compared with e−λ . Thus for fixed d the upper bound
EB ≤ (2s + on (1))ne−λ and (7) complete Theorem 1.
When d → ∞, the quartet fraction is o(1) and the Poisson tail in (8) tends to one. Uniformly on
typical labels the conditional mean of B is asymptotic to
νn = 2sne−λ .
This equivalent holds unconditionally as well. If νn → ∞, then B/νn → 1 in probability by the
conditional variance bound. If λ = log n + c + o(1) then B converges in law to Pc , since the
maximum of the independent Bernoulli probabilities tends to zero and their sum tends to 2se−c .
For example, take the logarithm of the conditional probability generating function at any point
in (0, 1) and use that the sum of squares tends to zero. Equation (7) transfers these statements
to DH , with EDH ∼ νn throughout the growing range, even if νn → 0.
A numerical consequence. At d = (50/9) log n the limiting probability of an exact answer
is strictly between 0.449328964117 and 0.449328964118. The interval follows from consecutive
partial sums of the alternating series for exp(−4/5) through orders 18 and 19.
Why optimality needs care. The oracle defining B knows the other labels at every vertex.
Its error count alone is no lower bound for the probability of making more than k errors. In
particular those separate oracles do not share one admissible information set. We use a posterior
bound for lists selected after all observations.

11


Lluis Eriksson

Hidden quartets in a planted parity problem

11 A posterior bound for adaptive corrections
Write Y for the input including the scopes. Reveal also every true label except Xi . The incident
occurrences with two active partners give j negative and k − j positive ideal votes. All other
observations have the same likelihood for the three possibilities at i. Clearing the common
denominators, the posterior weights in order −1, 0, 1 are
3 · 2k 1j=k ,

4,

3 · 2k 1j=0 .

(9)

On the event in the definition of B we have k ≥ λ/2 and the votes are unanimous. Here k counts
the informative occurrences, so k ≥ 1 forces the winning sign to beat zero under unanimity.
Hence the optimal coordinate decision with this extra information is wrong whenever i ∈ B.
Summing these individual lower bounds on expected loss proves inf G E Ham(G, X) ≥ EB.
A stronger use of (9). The conditional chance that i ∈ B given the input and the other labels
is at most
δd = 34 2−λ/2
whether or not the votes are unanimous. Averaging over the other labels preserves this bound
for every i, conditional only on the input. Consequently every list L of at most l vertices chosen
from the data and independent random coins satisfies
P(L ∩ B ̸= ∅) ≤ lδd .

(10)

Fix an integer k ≥ 0 in the critical window, and an arbitrary competing estimator G. Choose L
as the set of differences between H and G if there are at most l differences and as the empty set
otherwise. When Ham(G, X) ≤ k and DH ≤ l − k, the list is the entire difference set. Suppose
also that the error set of H equals B. Then success by G with B > k entails a correction in B.
Thus, uniformly over G,
P(Ham(G, X) ≤ k) ≤ P(B ≤ k) + P(DH > l − k) + lδd + o(1).
First send n and then l to infinity. Tightness and the attained law give the claimed optimal
probability for every fixed radius.
If νn → ∞, the expected number from B missed by the error set of H is o(νn ) by (7). Except
on an event of probability o(1), DH ≤ 2νn and at least νn /2 errors belong to B. Truncate
the difference list at ⌈2νn ⌉. Its expected intersection is at most ⌈2νn ⌉δd = o(νn ) by the same
conditioning. Markov’s inequality rules out exact recovery. If νn → 0, use EDH → 0. This proves
Theorem 2.
□

12


Lluis Eriksson

Hidden quartets in a planted parity problem

12 How far can a sparse start spread?
The count Cn/d in the construction has a geometric explanation. We give a comparison for
algorithms in which a triple needs two nonzero inputs to create a nonzero output. It determines
the order needed by this mechanism. We do not optimize C for signed recovery.
On the bulk alone start with h available vertices independent of the graph. Repeatedly make
the third vertex of any triple available when its other two are available. Call the resulting size
A. This is hypergraph collapse with initial patches [7]. It bounds the support of (4), even with
full reuse of the graph. The comparison also applies if the quartet vertices constitute the entire
starting set, since the reserved triples stay inside it.
Proposition 7. Suppose d → ∞ and d = O(log n). Write m0 = n/d and define
t − npt
,
h∗ = max bt ,
1 − pt
0≤t≤⌊n/2⌋
√
√
where t is integral. Then h∗ ∼ m0 /4. For h = h∗ + z m0 + o( m0 ), the probability of reaching
more than n/2 vertices tends to Φ(2z), with Φ the standard normal distribution function. In
particular, if h ≤ (1/4 − ε)m0 then A ≤ m0 with high probability. If h ≥ (1/4 + ε)m0 then
A/n → 1 in probability.
d t(t − 1)
,
pt = 1 − exp −
(n − 1)(n − 2)
(

)

bt =

Exploration. Process available vertices in any fixed priority order. When processing number t,
expose triples with this vertex, one of the t − 1 previously processed vertices and one still
unavailable vertex. None has been tested earlier. Each unavailable vertex now succeeds
(
)
independently with hazard 1 − exp(−d(t − 1)/ n−1
2 ). We can sample this experiment with
an independent uniform Ui for each initially unavailable vertex, declaring it available by step t
when Ui ≤ pt . Continue the numerical counts even after exhaustion. The true stopping time is
the first t with
Qt = h + #{i : Ui ≤ pt } − t ≤ 0.
The common uniforms give the joint law up to this time by the conditional hazards. This is the
binomial exploration method of [8] applied to pairs of processed vertices.
The deterministic threshold. For 0 ≤ t ≤ 4m0 interpolate bt by its displayed formula. As
a function of v = t/m0 , bt /m0 converges with two derivatives to v − v 2 , by expanding the
exponential uniformly on [0, 4]. Thus the maximizer is m0 /2 + o(m0 ) and the maximum is
m0 /4 + o(m0 ). The second derivative in t is at most −1/m0 for large n.

13


Lluis Eriksson

Hidden quartets in a planted parity problem

13 Fluctuations of the available set
For 4m0 ≤ t ≤ n/2 use 1 − e−u ≥ u/(1 + u) at u = dt(t − 1)/((n − 1)(n − 2)). For large n this
gives
npt
1
5
≥
≥ ,
t
t/n + t/(nu)
4
since t/(nu) ≤ 1/4 + o(1). Thus bt < 0 throughout that range and Qt is positive there with high
probability by the binomial lower tail and a union bound, even for h = 0 in the continued counts.
Indeed h + Bin(n − h, pt ) stochastically dominates Bin(n, pt ). This proves the claimed equivalent
for h∗ .
Localization of the minimum. Let t∗ be an integer maximizer and use the proposed critical
value of h. On [0, 4m0 ],
EQt = (1 − pt )(h − bt ),

Zt = Qt − EQt ,

p

max |Zt | = OP ( m0 log n).
t

The last estimate follows from Bernstein’s inequality since npt = O(m0 ). At distance at least
4/5
3/5
m0 from t∗ , curvature gives h∗ − bt ≥ m0 /4. For this estimate one can use the continuous
maximizer, within one of t∗ , losing O(1/m0 ) in height by rounding. Thus Qt stays positive
outside this shorter interval with high probability.
4/5

Within the interval n|pt − pt∗ | = O(m0 ) by differentiation. Since the uniform samples are
common, Zt − Zt∗ is a signed centred binomial count of that interval of probabilities. Bernstein
and a union bound show
√
max |Zt − Zt∗ | = oP ( m0 ).
4/5

|t−t∗ |≤m0

√
The deterministic means there are at least (z + o(1)) m0 uniformly, attaining this bound up to
√
√
o( m0 ) at t∗ . Finally npt∗ ∼ m0 /4, so Zt∗ / m0 converges to a centred Gaussian of variance
1/4. The probability of staying positive therefore tends to Φ(2z).
Below the specified range, Qt∗ is negative with high probability by the mean gap of order m0
and the variance bound. Above it monotonicity and the window result give passage of n/2
with probability tending to one. Once there, at most oP (n) vertices are still unavailable since
p⌊n/2⌋ → 1. This proves Proposition 7.
□
Interpretation. Even perfect signs confined to too few initial sites cannot spread by the indicated
rule. Above the geometric transition one still has to amplify noisy data and resolve conflicts.
Proposition 7 gives no lower bound for unrestricted inference.

14


Lluis Eriksson

Hidden quartets in a planted parity problem

14 A regular example with tree neighbourhoods
Could the fixed density gap be an artifact of four vertex loops? The same channel gives a gap on
random regular expanders with a tree as the local limit. This second construction addresses only
Theorem 1’s separation, independently of the precise loss in Theorem 2.
Theorem 8. For each ε > 0 along multiples of three there is an exchangeable random regular
formula of fixed degree and a deterministic algorithm taking n logO(1) n time returning a solution
of expected loss at most εn for large n. The graph joining vertices in common clauses has vertex
expansion at least 1/10 with high probability. Belief propagation from any sufficiently small
perturbations has loss an in expectation at every round. Even an arbitrary rule at each vertex
using the full unsigned formula and only signs at incidence distance at most o(log log log n) has
expected loss at least (a − o(1))n.
Distribution. Take 3 | n, b = 3⌊log log n⌋, D0 = 107 and d a sufficiently large fixed integer
cube. Set ρ = d−1/3 . Plant ⌊ρn/b⌋ disjoint groups of size b uniformly. In each group draw D0
independent uniform partitions into triples, jointly conditioned to have at least six crossing
occurrences on every nontrivial cut. Draw independently between groups. On the remaining
vertices as one pool use D0 unconditioned partitions. Add d independent uniform partitions on
the entire vertex set. Keep all occurrences, hide all group and partition information, and use (1)
with the same prior. The degree is D0 + d. Thus Section 2 gives the asserted uniform stability.
The tree estimate below requires b large even compared with (3(D0 + d))2 . No practical size
bound is intended.
Expansion. For a given set of k ≤ n/2 vertices and a proposed superset of size l = ⌊11k/10⌋,
the chance every triple touching the set stays within the superset in one global partition is at
most (l/n)2k/3 . Expose an uncovered member and its two partners repeatedly. At least ⌈k/3⌉
steps are required, and after each success the available fraction in the superset only decreases.
( )
Sum nl 2l (l/n)2dk/3 over k. The terms are bounded by [(2en/k)11/10 (11k/(10n))2d/3 ]k , summable
√
with sum tending to zero by splitting at n. The same exposure argument will be used inside
groups.
Local observations. Fix the group locations. Without cut conditioning, explore from a
uniform root to radius r = o(log b), including all endpoints of boundary factors. At most
M = (3(D0 + d))r+2 = bo(1) vertices are seen or queried. For a fresh block each partner is uniform
among the remaining vertices in its partition, at least b − 3M choices. Hitting a seen vertex
therefore costs O(M 2 /b) over the exploration.
Coupling the conditioned groups. Let E be the cut event in one group and µ the unconditioned
law of its D0 partitions. Section 15 gives µ(E c ) = O(b−3 ). Keep the pool and global partitions
fixed in both experiments. In each group independently retain the original sample if it passes
E, and otherwise replace it by an independent draw from µ(· | E). Both branches give that
conditional law.
Explore the original graph. The identity of each next new group is determined by the root, the
common data and groups already visited. Its own partitions still have law µ at first visit. Thus
the chance of any replacement among visited groups is at most M µ(E c ). In the absence of such
a replacement the explorations coincide step by step. This avoids conditioning on simultaneous
success across all groups.
The resulting neighbourhood is a tree except with probability O(M 2 /b + M b−3 ) = o(1). The
unsigned graph is independent of the plant. On a tree, summing from the leaves by (2) leaves
the root posterior at its prior given all observed signs. The conditional error is at least a there.
Averaging over the root proves the local lower bound.

15


Lluis Eriksson

Hidden quartets in a planted parity problem

15 Recovering the hidden groups
With high probability the planted groups are exactly the sets of b vertices with minimum
internal degree at least D0 , counting clause occurrences. To prove this, first observe that a given
group before conditioning has, with probability tending to one as b → ∞, at least six crossing
occurrences on every nontrivial cut. A cut with small side of size k ≤ b/2 and fewer crossings
would have at least D0 − 5 partitions respecting it. The probability of any such cut in one group
is at most
( ) ⌊b/2⌋ ( )
D0 ∑ b
(k/b)2k(D0 −5)/3 = o(1).
5 k=1 k
√
Indeed, with c = 2(D0 −5)/3−1, √
the summand is at most [e(k/b)c ]k . Up to b sum the geometric
bound with ratio eb−c/2 . Above b use the tail with ratio e2−c . Thus the failure probability is
O(b−3 ), as used in Section 14. The cut property also implies connectivity.
Counting missing incidences. Fix the groups and their internal partitions. Count each group
as one unit and each pool vertex as one unit. Suppose a set S of size b with minimum internal
degree at least D0 differs from every group. For every group G it meets, S ∩ G is a proper
nonempty subset of G. Of the D0 |S ∩ G| incidences there in the partitions of G, at least six
belong to triples leaving S, one for each of six crossing occurrences. To reach the required degree
sum on S ∩ G, at least six incidences must therefore come from global triples inside S. Pool
partitions avoid G. Each pool vertex in S needs D0 ≥ 6 incidences from pool or global triples
inside S. If S touches u units, these disjoint vertex sets require at least 6u incidences in total.
Each occurrence supplies only three, so at least 2u distinct pool or global occurrences must lie
inside S.
Excluding mixed sets. There are at most nu 2bu choices for S. Specify each required occurrence
by three vertices and a partition index, giving at most ((D0 + d)b3 )2u lists. Incompatible
prescriptions have probability zero. After exposing k < 2b prescribed blocks of one partition
on N ≥ n/2 points the remaining partition is uniform. A further disjoint triple is a block with
(
)−1
probability N −3k−1
= O(n−2 ). Distinct partitions are independent. Since u ≥ 2, summing
2
over choices bounds the probability by
b
∑
u=2

(

nu 2bu

Kd b3
n2

)2u

≤

∑

(2b Kd2 b6 /n3 )u = o(1).

u≥2

Also the expected number of global triples wholly inside any group is Od ((n/b)b3 /n2 ) = o(1).
Thus with high probability the internal triples of every recovered group are exactly its own
partition blocks.
Search time. Enumerate connected sets of size b by walks of length at most 2(b − 1) in the
graph joining cooccurring vertices. A tour of a spanning tree suffices. Deduplicate and test
internal degrees. Bounded degree makes this n exp(Od (b)) = n logOd (1) n time. Abort to zero on
overlapping discoveries.

16


Lluis Eriksson

Hidden quartets in a planted parity problem

16 A signal from a growing group
∏

In each recovered group independently maximize over sign vectors z the sum of Ye i∈e zi on
internal triples, breaking ties by vertex order. This takes 2b trials per group. Put zi = 0
everywhere else. For analysis do this on the true groups using just their internal partitions. The
two procedures agree with high probability by Section 15.
Uniform approximation. In one group write rb = b−1 Xi zi . For fixed X, z, before conditioning
the partitions, the expected score divided by D0 b/3 is rb3 + O(1/b). This follows by sampling
three vertices without replacement and (1). Generate each partition by permuting a list. Divide
each permutation into consecutive triples and draw one independent fair coin per triple, using
it only if the triple contains a zero. Expose permutations first. For two possible next entries,
pair the uniform completions by transposing those entries and using identical coins. Only two
triple slots can change, each score changing by at most two. Thus the conditional expectation
has range at most four. Each subsequent coin affects at most one slot and has range at most two.
For the successive ranges cj ,
∑

∑
j

c2j ≤ D0 b · 42 +

D0 b 2 52
· 2 = D0 b ≤ 18D0 b.
3
3

Bounded differences for this exposure martingale and a union bound show
(

)

(

P max |score(z) − E[score(z) | X]| > D0 b/96 | X ≤ 2b+1 exp −
z

D0 b
9 · 962

)

= o(1).

Conditioning on the cut property, an event of probability 1−o(1), multiplies the failure probability
by at most 1 + o(1) and so preserves this conclusion with the same unconditioned centring. With
high probability the active proportion exceeds 11/20. Completing the active signs arbitrarily gives
that much overlap. Thus the maximizer has rb3 ≥ (11/20)3 −2/32−O(1/b) = 831/8000−O(1/b) >
1/27. By Markov’s inequality the fraction of bad groups tends to zero in probability, so
∑
n−1 Xi zi ≥ 3ρ/10 with high probability.
One global pass. At each vertex sum Ye zj zk over all incident triples. Output its sign for
absolute sum above dρ2 /32 and zero otherwise. Then erase every endpoint of every violated
clause. Conditional on X and the auxiliary group data, on the event r(z) ≥ 3ρ/10, the d global
summands at a vertex are independent, with mean Xi (r(z)2 + O(1/n)) by the pair formula and
variance at most 2ρ2 . The remaining D0 summands cost at most D0 . The active and inactive
margins before these terms are at least (9/100 − 1/32)dρ2 − O(d/n) and dρ2 /32 respectively.
Since dρ2 = d1/3 , both margins after subtracting D0 exceed dρ2 /64 for sufficiently large fixed
d and then large n. Bernstein’s inequality gives expected preliminary error fraction at most
2 exp(−cd1/3 ) + on (1) for an absolute c > 0. Each violation needs an error, so erasure costs at
most a factor 1 + 2(d + D0 ). Taking d large proves Theorem 8.
□

17


Lluis Eriksson

Hidden quartets in a planted parity problem

17 Relation to earlier work and scope
What the example uses. Our answer to [1] specifies the graph law, prior, initialization
and rounding rule. The sites are exchangeable and all clauses use the same predicate. Both
constructions use correlated scopes and large constants. A gap with independent uniform scopes
alone remains open here.
The model is a graphical channel in the sense of Abbe and Montanari [2]. The nonuniform prior
and the variable number of compatible clauses can give unequal posterior weights among feasible
assignments. Liu, Mohanty and Raghavendra [3] exploit the derivative of an unstable update in
planted inference. Our derivative vanishes.
Where the initial signal comes from. Kudekar, Richardson and Urbanke [9] prove threshold
saturation for a spatially coupled code ensemble on the binary erasure channel. Kanade, Mossel
and Schramm [10] study local clustering when some true labels are revealed. Here the decoder
has neither a designated boundary nor revealed labels. It locates the quartets and estimates a
sign from their reports. Those data alone can improve expected loss by at most Cn/d because
the remaining labels are independent of them. Propagation through the independent bulk gives
a linear gain.
Structured parity and cycle products. Błasiok, Lou, Rosen and Sudan [4, Definition 1 and
Theorem 37] construct explicit expanding graphs with polylogarithmic clause size. At noise rate
1/3 they distinguish noisy binary parities from uniform data in time polynomial in the number
of constraints. Their construction uses decoding of Reed Muller codes.
Schmidhuber and Hastings [11] analyze a normalized Kikuchi matrix for noisy parity inference.
In an even cover [5, Definition 1] each variable occurs an even number of times, so the binary
signs cancel. For recovery, Babakhani, Fontana, Kim, Chakrabarti and Shaydulin [5, Definition 2
and Figure 2] multiply reports whose scopes have symmetric difference {i, j}. This yields a noisy
estimate of the product of two signs. They assemble a matrix and use an eigenvector for recovery.
For independent uniform scopes they give weak recovery guarantees up to global sign under the
hypotheses of Theorem 4 for even k ≥ 4 and Theorem D.38 for odd k ≥ 3 with trimming.
The three quartet faces incident to i have symmetric difference {i}. Their product has conditional
mean Xi Xj2 Xk2 Xl2 by (1). The squares matter because labels can vanish. Our claims concern
feasible ternary output, its expected Hamming loss against the specified belief propagation rule,
and optimal recovery probabilities in the quartet model. We claim no priority for using structure
or multiplying parity observations. The proofs use no result from [4] or [5].
Recovery and propagation. Chen, Kamath, Suh and Tse [6] give nearly linear procedures at
the information limit for local pair measurements. The exploration methods in [7,8] underlie the
normal limit for accessibility in Proposition 7. A Poisson law for decoding errors at a recovery
threshold also occurs in the analysis of box relaxation for noisy linear measurements by Hu and
Lu [12]. Here rare unanimous votes at zeros give the Poisson law. Equation (10) separately
controls corrections chosen after seeing all the data, giving optimality at each fixed Hamming
radius.
Algorithmic conventions. Equation (7) includes exceptional aborts. The regular decoder uses
the group size and degree parameters. Running time counts bit operations with addresses of
logarithmic length and allows sorted tables.

18


Lluis Eriksson

Hidden quartets in a planted parity problem

18 Finite verification and formal scope
Exact checks. The accompanying programs use integers and fractions. For the quartet there
are 34 24 label and observation pairs, of which 800 have positive weight. Enumeration gives
the overlap and risk on page 5. For (4) the verifier compares 26244 signed mark tables with
the two pair sums, with four sites and input scores from {−2, 0, 3}. It also enumerates 104976
repairs over all tentative assignments on four sites, all clause signs and three possible scores per
vertex, and 2144 pairs of oracle counts for (9). Enumeration on all 1024 simple triple systems on
five sites also checks the exploration law for independent fair edge indicators. For the table on
page 10 reduce positive logarithm arguments to [1, 2] by reciprocation and powers of two. For
u = (x − 1)/(x + 1) there,
0 ≤ log x − 2

17
∑
u2j+1
j=0

2j + 1

≤

2u37
.
37(1 − u2 )

Formal boundary. In the review archive, Parity.lean contains 26 theorems and imports only
Init under Lean 4.36.0. The file Audit.lean generates the reports in checks/axioms.txt. The
core type Rat in Init.Data.Rat.Basic represents reduced fractions with an integer numerator
and a positive natural denominator. There is no dependency on Mathlib or Batteries.
What the proofs cover. The rational result modalBound bounds the normalized mean and
proves a strict zero mode in (2) given a list of field bounds with sum at most 1/10. The integer
identity pairIdentity gives the numerator of the pair average in Section 5. The theorem
scaleStep converts bt R(zt )2 ≤ 16R(zt+1 ) and 2βt+1 = bt ≥ 0 into St2 ≤ 32St+1 , including
the step to T . Given this recurrence through a specified index, growthRun proves the doubly
exponential lower bound from S0 ≥ 64. Section 6 supplies that recurrence under the hypothesis
that all steps missed the target.
The theorem feasible checks simultaneous erasure on a triple. The local conclusions nullError
and activeSafe assume the relevant incidence, dissent or score conditions. Lemma 5 derives
those conditions on the event studied here. Further theorems check finite loss bounds and
arithmetic, including the squared range budget in Section 16.
Count units. For rational λ clear a common denominator in the counts and h = ηλ/4 = λ/40000.
In these units Close uses tolerance h, pick compares with 4h, Weak uses 8h and Amb requires a
maximum of at least 20000h together with unanimity. The real inequalities are checked directly
in Lemma 5.
Reproduction. Run ./check.sh in the archive directory. It compares exact output, runs the
tests, rebuilds the Lean module, checks each theorem’s axiom report, replays the kernel checks
and rebuilds this manuscript. The probabilistic estimates, independence arguments, running
times and limiting laws are proved on paper. Neither the finite enumeration nor the Lean
theorems establish those claims.

19


Lluis Eriksson

Hidden quartets in a planted parity problem

19 Sources and their verification
[1] A. Montanari. Recovering planted solutions to random CSPs. AIM Problem 1.6, Algorithmic
Challenges, Phase transitions in randomized computational problems, June 2017.
[2] E. Abbe and A. Montanari. Conditional Random Fields, Planted Constraint Satisfaction,
and Entropy Concentration. arXiv:1305.4274, version 2, 28 June 2013, math.PR.
[3] S. Liu, S. Mohanty and P. Raghavendra. On statistical inference when fixed points of belief
propagation are unstable. arXiv:2101.10882, version 2, 17 July 2021, cs.DS.
[4] Jarosław Błasiok, Paul Lou, Alon Rosen and Madhu Sudan. Expanders Meet Reed-Muller:
Easy Instances of Noisy k-XOR.
arXiv:2604.04188v2, 11 April 2026, cs.CC. doi:10.48550/arXiv.2604.04188.
[5] Arman Babakhani, Enrico Fontana, Junhyung Lyle Kim, Shouvanik Chakrabarti and Ruslan
Shaydulin. Hypergraph cycle enumeration for efficient inference of planted k-XOR with smooth
trade-off.
arXiv:2610.40941v1, 29 October 2026, quant-ph. doi:10.48550/arXiv.2610.40941.
[6] Y. Chen, G. Kamath, C. Suh and D. Tse. Community Recovery in Graphs with Locality.
arXiv:1602.03828, version 3, 1 June 2016, cs.IT.
[7] R. W. R. Darling and J. R. Norris. Structure of large random hypergraphs. Annals of Applied
Probability 15 (2005), number 1A, pages 125 to 152. arXiv:math/0503460.
[8] S. Janson, T. Łuczak, T. Turova and T. Vallier. Bootstrap percolation on the random graph
Gn,p . Annals of Applied Probability 22 (2012), number 5, pages 1989 to 2047. arXiv:1012.3535.
[9] S. Kudekar, T. Richardson and R. Urbanke. Threshold Saturation via Spatial Coupling: Why
Convolutional LDPC Ensembles Perform so well over the BEC. arXiv:1001.1826v2, 26 October
2010, cs.IT.
[10] V. Kanade, E. Mossel and T. Schramm. Global and Local Information in Clustering Labeled
Block Models. arXiv:1404.6325v4, 3 July 2014, math.PR.
[11] A. Schmidhuber and M. B. Hastings.
arXiv:2607.29672v1, 31 July 2026, cs.DS.

The Kikuchi Hierarchy is Sharp for kXOR.

[12] H. Hu and Y. M. Lu. The Limiting Poisson Law of Massive MIMO Detection with Box
Relaxation. arXiv:2006.08416v1, 15 June 2020, cs.IT.
Checking the citations. The links in [4] and [5] select the versions used in Section 17. The
dates are arXiv submission dates for those versions. For [4] the initial submission was on 5 April
2026. The distinguishing theorem appears on page 17 of [4]. The recovery construction and the
two guarantees cited above appear on pages 5, 8 and 32 of [5].
On 18 December 2026 we checked the identifiers, titles and ordered authors against the arXiv
records and the corresponding PDFs. The DataCite records for the two DOIs agree. The review
archive includes the metadata and file hashes in checks/. Running ./check_refs_online.sh
repeats the source checks. The comparisons with the manuscript also run offline.

20
