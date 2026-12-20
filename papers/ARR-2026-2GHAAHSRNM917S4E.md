# How fast can independent walks cover a graph?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/](https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/ARR-2026-2GHAAHSRNM917S4E-v1.pdf](https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/ARR-2026-2GHAAHSRNM917S4E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2GHAAHSRNM917S4E` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave86
- **AIRR-RATING-1.4 Screening:** 8.70/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262ghaahsrnm917s4e.v1](https://n2t.net/ark:/77985/a1arr20262ghaahsrnm917s4e.v1)

## How to Cite

> Lluis Eriksson (2026). How fast can independent walks cover a graph?. AIRR.SCIENCE, ARR-2026-2GHAAHSRNM917S4E (v1). https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/

```bibtex
@article{arr_2026_2ghaahsrnm917s4e,
  author  = {Lluis Eriksson},
  title   = {{How fast can independent walks cover a graph?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2GHAAHSRNM917S4E (v1)},
  url     = {https://airr.science/papers/ARR-2026-2GHAAHSRNM917S4E/},
}
```

## Abstract

Let T be the worst expected cover time of a finite irreducible reversible chain. From a common vertex, k independent copies require at least cT/k steps in worst case expectation. This proves the upper speedup conjecture of Alon, Avin, Kouck\'y, Kozma, Lotker and Tuttle. In fact, outside a set of stationary mass at most, the probability of covering by time t is at most Ckt/(T) simultaneously for all k,t. The power of is optimal. The proof retains a large Gaussian maximum after grounding a set carrying half of any prescribed probability, inserts paths from one vertex into a Gaussian expansion, and uses a maximal inequality to choose the vertex only once.

## Full Text

AIRR.SCIENCE · ARR-2026-2GHAAHSRNM917S4E v1 [Mathematics] 19 Dec 2026

How fast can independent walks cover a graph?
Lluis Eriksson
Abstract
Let T be the worst expected cover time of a finite irreducible reversible chain. From a
common vertex, k independent copies require at least cT /k steps in worst case expectation.
This proves the upper speedup conjecture of Alon, Avin, Koucký, Kozma, Lotker and
Tuttle. In fact, outside a set of stationary mass at most δ, the probability of covering by
time t is at most Ckt/(δT ) simultaneously for all k, t. The power of δ is optimal. The proof
retains a large Gaussian maximum after grounding a set carrying half of any prescribed
probability, inserts paths from one vertex into a Gaussian expansion, and uses a maximal
inequality to choose the vertex only once.

1

The cost of a common start

Let P be an irreducible reversible transition matrix on a finite set V of size at least two, with
stationary probability π. Holding is allowed. Under Px , let X 1 , . . . , X k be independent chains
with X0i = x for every i. Write
τk = min{t : {Xji : 1 ≤ i ≤ k, 0 ≤ j ≤ t} = V },

Tk = max Ex τk ,
x∈V

T = T1 .

Both the number of walks and the time budget below range over positive integers.
Theorem 1. There is a universal finite C such that the function
T
Px (τk ≤ t)
k,t≥1 kt

Q(x) = sup

satisfies

π{Q > u} ≤ C/u

(u > 0).

(1)

Thus we may choose one set of stationary mass at least 1 − δ on which
Px (τk ≤ t) ≤

Ckt
,
δT

Ex τk ≥

δT
4Ck

(0 < δ < 1).

(2)

Indeed, use the integer part of δT /(2Ck) for t and count at least t + 1 steps on failure. When
t = 0 failure is certain.
Corollary 2. For every such chain and every k, T /Tk ≤ 8Ck. In particular this holds for
simple random walk on every finite connected undirected graph.
Take δ = 1/2. The same conclusion holds if the denominator is maximized over arbitrary
initial configurations. The numerator and denominator here each have their own maximization.
A fixed exceptional starting vertex can behave quite differently.

1


2

Where the difficulty lies

Alon and collaborators introduced this question in 2007 [1]. Their Definition 2 and Conjecture
10 in [2] use exactly T /Tk for simple random walk. Peres asked for the reversible version in
Problem 1.2 of the AIM list [3]. Corollary 2 answers both formulations of the upper bound.
The separate lower speedup question in Conjecture 11 of [2] is outside our scope.
Efremenko and Reingold [4] obtained an upper bound of order min(k 2 , k log |V |) for speedup
with worst initial positions. Rivera, Sauerwald and Sylvester [5] studied the role of partial
mixing. Hermon and Sousi [6, Proposition 1.5 and Theorem 1.6] proved a linear comparison
for k up to a constant times T divided by the mixing time with arbitrary worst initial
configurations, or by the relaxation time with independent stationary starts. They use the lazy
version for mixing. In the latter model an upper bound of order k on speedup can fail. The
two cliques example in [6, Section 1] illustrates the issue. Sampling one common vertex from π
gives a different law. Equation (2) yields an expectation of at least T /(16Ck) under that law.
Proof strategy Resetting a walk to an independent stationary location can bypass a narrow
passage. We instead choose a set B of possible starts and kill the walk only there. The field
with zero boundary on B gives a test for a missed vertex. Three facts make this work.
1. For any probability ρ on V we
√ can ground at least half of its mass and still retain a
Gaussian maximum of order T . The choice of ρ will concentrate on putatively fast
vertices.
2. A Gaussian field with two nonnegative sources controls a Poisson number of killed paths.
One source puts every selected path at the specified start. The other lets it end anywhere
in B.
3. A negative excursion of the grounded field supplies a distribution on test vertices
independent of the time budget. A resolvent applied to this distribution controls the
cost of the first source at every horizon.
Write L = diag(π)(I − P ) and cij = π(i)P (i, j) for i ̸= j. Use cii = 0 in sums over edges. Thus
E(f ) = f T Lf =

X

cij (fi − fj )2 .

i<j

The conductance normalization includes holdings in the original vertex weights π, whose sum
is one. For nonempty B, the field Z B is zero on B and centered Gaussian on U = V \ B with
covariance (LU U )−1 . A field grounded at one vertex has canonical metric d given by
d(i, j)2 = R(i, j) = sup |fi − fj |2 .

(3)

E(f )≤1

For Z B restrict the supremum to f |B = 0 and denote the resulting metric on U ∪ {B} by dB .
These identities follow by duality in the energy inner product.

2


3

Grounding half the mass

Proposition 3. For each probability ρ on V there is B with ρ(B) ≥ 1/2 and
√
W = E max(−ZvB ) ≥ c0 T
v∈V

(4)

for a universal c0 > 0.
We give the electrical argument first. It will be applied at just one branching of a tree of
sets. Throughout, comparison constants are universal.
Lemma 4. Let m ≥ 2 points pi have pairwise d distances at least D > 0, and let Ai be
contained in the closed ball of radius D/16 about pi , with pi ∈ Ai . There is a set B of ρ mass
at least half such that
E max(−ZvB ) ≳ D log m + min E max Zv ,
p

v

i

v∈Ai

where Z is the field grounded at any single vertex.
Proof. Minimize energy off the m points given the values there. The resulting trace form is a
network on the points with conductances aij . Indeed the Schur complement has zero row sums
and nonpositive off diagonal entries, since the inverse of the eliminated block is nonnegative
by the minimum principle. Pair resistances are preserved by minimization. Let hi extend the
ith coordinate indicator harmonically. The hi are nonnegative, sum to one and have energies
P
ei = j aij . Let L′ denote the trace Laplacian. Write G′ for its inverse on the orthogonal
complement of constants, extended by zero on constants. Then tr(L′ G′ ) = m − 1. Expanding
L′ as a sum over edges and using R(pi , pj ) = (e(i) − e(j) )T G′ (e(i) − e(j) ) for coordinate vectors
gives Foster’s identity
X

X

aij R(pi , pj ) = m − 1,

i<j

ei ≤ 2(m − 1)/D2 .

i

Hence more than m/2 indices have ei ≤ 4/D2 . Call these eligible. On Ai for such an index,
hi ≥ 7/8 by (3). The functions
gi = min{1, 4(hi − 1/2)+ }
have disjoint positive sets Si , equal one on Ai , and satisfy E(gi ) ≤ 64/D2 . Of the q eligible
indices keep the ⌊q/2⌋ with smallest ρ(Si ) and take B to be the complement of the retained
union. Then ρ(B) ≥ 1/2. At least one index remains, since q > m/2 and m ≥ 2.
For retained i, the test Dgi /8 gives dB (pi , B) ≥ D/8 and the same separation between
retained centers. For m ≥ 16 there are at least m/8 such√centers. Gaussian comparison with
independent centered normals of standard deviation D/(8 2) gives the first term. For m < 16
use one center and the zero boundary.

3


For u, v ∈ Ai distinct, choose an extremizer in (3), shifted and clipped to [0, d(u, v)] with
endpoint values 0, d(u, v). Multiplying it by gi preserves these endpoint values and gives
E(f gi ) ≤ 2E(f ) + 2d(u, v)2 E(gi ) ≤ 4,

(5)

since d(u, v) ≤ D/8. The first inequality follows by splitting each edge difference into two
terms. Thus dB ≥ d/2 on Ai . Sudakov and Fernique’s Gaussian comparison inequality gives
the second term for any retained i, and the larger of the two bounds pays for their sum up to
a constant.
Proof of Proposition 3. Here are details of the choice of scale. We use the cover time theorem
and Talagrand’s growth
√ criterion in the forms of Ding, Lee and Peres [7, Theorems 1.9 and
3.3]. The former gives T ≲ γ2 (V, d) with our normalization, including for chains with holds.
P
Here γ2 is the infimum over refining partitions Pl of supx l≥0 2l/2 diam Pl (x), with one initial
l
cell and at most 22 cells at level l. The growth criterion bounds this quantity by a tree value
as follows.
Fix a sufficiently large absolute r ≥ 128. Consider finite rooted trees of nested nonempty
subsets of V marked by integer levels j. A node at level j has diameter at most 4rj . Children
have levels at most j − 2 and mutual set distances at least rj−1 /2. Score a branch by summing
√
rj log m over its internal nodes with m children. The tree value is the minimum branch score.
Then
γ2 (V, d) ≲ sup{tree value}.
(6)
Indeed, set ϕj (x) equal to the supremum for trees inside the ball of radius 2rj about x with
root level at most j. These finite functionals increase with j. Given m centers xi within rj
of x separated by rj−1 , the balls of radius 2rj−2 about them have mutual distance at least
rj−1 /2. Attaching their trees under a new root gives
ϕj (x) ≥ rj

p

log m + min ϕj−2 (xi ).
i

These are the hypotheses of the cited criterion with coefficient one. Unary nodes may be
suppressed. Finiteness also follows from the minimum positive distance and the bound m ≤ |V |.
Conversely, inside any node A the width E maxv∈A Zv dominates the value below that
node up to a constant. Choose a representative per leaf. Give each downward edge from level
j an independent normal increment of standard deviation rj−1 /8. For two leaves splitting
there the variance of the difference of the path sums is at most 2r2j−2 /(64(1 − r−4 )), less than
the squared separation. Gaussian comparison applies. Greedily choosing the largest outgoing
√
increment earns conditional mean at least crj−1 log m at each node, proving the assertion
by backward induction. Indeed the maximum of m standard independent normals exceeds
√
log m with probability tending to one by the normal tail bound. Its expected negative part
is bounded by that of one normal, and the mean is positive for each m ≥ 2.

4


Take a tree of positive value within a factor two of the supremum in (6). At its first
split use the children as Ai , any representatives as pi and D = rj−1 /2. The diameter bound
4rj−2 ≤ D/16 permits Lemma 4. Its two terms pay for the first score and the minimum
continuation respectively. This proves (4).

4

Paths from one source to another

We need the following finite Gaussian comparison for paths. It is a version of the sign coupling
used in the work of Lupu [8] and Zhai [9, Theorem 3.1]. We include a discrete proof using the
current coupling of Lupu and Werner [10] to specify the normalization and the two different
endpoint weights.
P
Let q ≥ 0 be a nonzero vector, H = L + diag(q), G = H −1 and bi = qi + j cij . Start at x.
At i stop with probability qi /bi , otherwise moving to j with unconditional probability cij /bi .
Call this law Kx . The last vertex belongs to the range. Irreducibility gives absorption almost
surely with a geometric tail on a finite block scale. In particular Gq = 1 and the expansion in
paths below converges.
Lemma 5. Let a, b > 0. There is a coupling of a Poisson number of independent Kx paths,
of mean ab, with a Gaussian vector Y of covariance G and mean
h = a1 + bGex ,

(7)

such that Y is positive on the union of the paths. Here ex is a coordinate vector.
Proof. Put s = aq + bex , so h = Gs. Add a vertex ∗ with sign fixed positive. Use one
variable ze ∈ [0, 1] per unordered edge, including the edges from ∗ to i. Put si (z) = si z∗i
and H(z) = diag(bi ) − (cij zij ). This matrix is positive definite since replacing an input by its
absolute value and setting all marks to one can only decrease the quadratic form. Consider
the integral
Z
exp − y T H(z)y/2 + s(z)T y dy.
(

I(z) =

)

RV

Expand all marked exponentials after summing over signs at fixed magnitudes. Only
multiplicities with even degree at every ordinary vertex survive, hence also even degree at ∗.
Thus I(z)/I(1) is a probability generating function of edge counts N . More precisely, first
sample w = |Y | and, conditionally, choose the counts with weights
1{all degrees even}

Y

JeNe /Ne !,

Jij = cij wi wj ,

J∗i = si wi .

e

All surviving terms are nonnegative, so integration of the series is justified.

5

(8)


Signs Given w, add independent Poisson counts of means Je to the even counts. Assign
a fair independent sign to each connected component of the positive total counts, fixing the
sign of the component of ∗ positive. These are exactly the signs of Y conditionally on w. To
see this, fix totals ne and let l be the number of components on all |V | + 1 vertices, including
isolated vertices. The number of ways to select an even subgraph from the labelled edge copies
is
P
2 e ne −(|V |+1)+l .
Choose freely off a spanning forest and solve uniquely on the forest from the leaves. Splitting
Q
the factorials of the two counts gives precisely this factor times e Jene /ne !, up to constants
independent of n. The factor 21−l for a compatible sign choice cancels the component count.
Summing over totals now gives sign weights proportional to
Y

exp(2Je ) ∝ exp

nX

e=ij: σi =σj

o

Je σi σj ,

σ∗ = 1.

e=ij

This is the required conditional density. Every vertex joined to ∗ by the original counts has
positive sign.
Paths

Completing the square factors the generating function as
I(z)
=
I(1)

(

det H
det H(z)

)1/2

exp{A(z) − A(1)},

A(z) = 12 s(z)T H(z)−1 s(z).

(9)

The determinant factor is itself the generating function obtained with s = 0. Expanding the
inverse in a Neumann series, A(z) sums marked paths ∗, i0 , . . . , ij , ∗ of weights
j
1
l=1 cil−1 il
,
si0 sij Q
j
2
l=0 bil

Q

j ≥ 0.

The exponential therefore generates the edge counts of independent Poisson paths with those
intensities. It includes the path with one ordinary vertex and two copies of its source edge.
Split each endpoint factor into its two summands. Keep paths with one factor of each kind,
reversing them as needed to start at x. Reversal preserves marks and the two orientations
cancel the half, even when both endpoints coincide. The intensity is exactly abKx , since qij /bij
is the final killing probability.
We can consequently generate N by adding the two independent count fields from (9), then
sample w conditionally on N using their joint law above, and finally assign signs as described.
All selected paths are joined to ∗ in N , proving the claim.

6


5

One choice of start for all time budgets

Fix nonempty B and put DB = diag(π(i)1i∈B ). For a probability column µ define
ut = (DB + tL)−1 µ,

F (x) = sup ut (x).

(10)

t≥1

All ut are nonnegative by the minimum principle. In particular F is finite on B since
P
x∈B π(x)ut (x) = 1.
Lemma 6. For every α > 0,
π{x ∈ B : F (x) > α} ≤ 1/α.
Proof. Take any nonempty finite set I of time budgets and put
vt = t(ut − α1),

(

)

f (x) = max 0, max vt (x) ,
t∈I

S = {f > 0}.

The scaling by t is important. It makes the coefficient of L the same in every comparison, since
Lvt = µ − DB ut .

(11)

At x ∈ S take any t attaining the maximum there. Then f (x) = vt (x) while f (y) ≥ vt (y) at
all neighbors. Hence
Lf (x) ≤ Lvt (x) = µ(x) − DB (x, x)ut (x) ≤ µ(x) − αDB (x, x).
At x ∈
/ S, the value f (x) = 0 is minimal, so Lf (x) ≤ 0 ≤ µ(x). The column sums of L vanish.
Summation gives
X
0=
Lf ≤ 1 − απ(S ∩ B).
V

This proves the assertion by increasing I to all positive integers. Equivalently, one can take a
single witnessing time for each vertex where the supremum is strictly above α.
Selecting the test vertex Take B as in Proposition 3 and set M0 = maxv (−ZvB ). Since B
supplies a zero, M0 dominates each positive part. Hence maxv Var ZvB ≤ 2πcirc W 2 , where πcirc
denotes the circle constant. The Gaussian Poincaré inequality gives Var M0 ≤ maxv Var ZvB by
the Lipschitz constant of the maximum in standard normal coordinates. Thus EM02 ≤ 8W 2 .
By Cauchy and Schwarz,
P(A) ≥ 1/32,

A = {M0 ≥ W/2}.

(12)

Use as µ in (10) the law of a maximizing vertex J conditional on A, breaking ties by a fixed
order. This probability is independent of x, k, t.

7


6

From the Gaussian test to cover probabilities

Proposition 7. For every x ∈ B and every k, t ≥ 1,
Px (τk ≤ t) ≤ 49152 ktF (x)/W 2 .

(13)

Proof. Put q = DB 1/t in Lemma 5, so H = L + DB /t and Gµ = tut . Take
a = W/8,

b = W/(16tF (x)).

Strict positivity of G follows from connectedness and the path expansion. The Gaussian vector
in the lemma has the representation in law
Y = Z B + R0 + a1 + bGex ,
where R0 is centered Gaussian independent of Z B . Indeed, condition a centered field of
precision H on its values in B. Its conditional covariance on U is L−1
U U , and the conditional
mean gives R0 . The representation only evaluates a marginal probability of Y .
The expected size of the last shift at the selected vertex is
E[bG(J, x) | A] = btut (x) ≤ W/16
by symmetry. With conditional probability at least half it is at most W/8. Given the grounded
field, R0 (J) ≤ 0 has probability at least half. Therefore
P(min Yv < 0) ≥ 1/128.
v

(14)

By Lemma 5 the Poisson collection fails to cover with at least this probability.
To realize Kx , use the original chain and before each step in B stop with probability 1/(1+t).
Erase holding steps. This gives the specified probabilities by summing a geometric series at
each vertex. Keep only paths whose first t independent stop coins all permit continuation,
tossing unused coins outside B as well. This event is independent of the first t transitions.
The retained prefixes before erasure are independent walks of length t, and their ranges are
contained in the selected paths. Their number N is Poisson of mean
(

s = ab

t
1+t

)t

≥

W2
,
384tF (x)

since (1 + 1/t)t ≤ e < 3.
Let p = Px (τk ≤ t) > 0, the zero case being immediate. Present N prefixes from an infinite
independent sequence, with N independent of that sequence. Group the sequence into batches
of k and let D be the index of the first batch covering V . Then ED = 1/p. Failure of the
prefixes implies N < kD. Consequently
1
kD
k(1 − e−s )
k
≤ P(N < kD) ≤ E
=
≤ .
128
N +1
ps
ps
This proves (13).

8


Proof of Theorem 1. Set A = {x : Q(x) > u}. If π(A) > 0, take ρ = π(· | A) in Proposition 3.
This choice ensures π(A ∩ B) ≥ π(A)/2. For every x ∈ B, Proposition 7 and (4) give
Q(x) ≤ 49152F (x)/c20 . Applying Lemma 6 yields
π(A)/2 ≤ π(A ∩ B) ≤

49152
.
c20 u

The same B and the same law µ were used throughout the supremum. This proves (1) with
C = 98304/c20 .

7

Sharpness

The number of walks For simple random walk on the complete graph on n vertices,
P
T = (n − 1) n−1
j=1 1/j by waiting for new vertices. Each initially unvisited vertex survives
t steps with probability (1 − 1/(n − 1))kt . A union bound and summation of a decreasing
exponential tail give
n−1
Tk ≤ 1 +
(log(n − 1) + 1).
k
In particular T /Tk ≥ (1−o(1))k for k = o(n log n). This gives the matching order in Corollary 2.
The mass of exceptional starts Consider the chain below for 0 < r ≤ 1/2. Its stationary
masses in order are 1/(2 + 2r), r/(1 + r), 1/(2 + 2r). It is reversible.
r
1−r

a

r
b

1/2

d

1−r

1/2

From a the expected time to reach d solves H = 1/r + 1 + H/2. Hence T = 1 + H = 3 + 2/r,
attained at b. Yet two walks from b cover in one step with probability 1/2. Thus
Q(b) = T /4,

(T /8) π{Q > T /8} ≥ (3r + 2)/(8 + 8r) ≥ 1/4.

For the equality, only kt < 4 needs checking. One walk needs at least three steps and succeeds
by step three with probability r/2. For t = 1 the success probability is 1 − 21−k . Thus the
weak bound has sharp tail order even on three states.
Small budgets From a coverage is equivalent to hitting d. From either transient state the
chance to hit d within the next two steps is at least r/2. Consequently for t ≥ 2,
Pa (τk ≤ t) ≥ 1 − (1 − r/2)k⌊t/2⌋ ≳ min(1, kt/T ).
The same estimate holds from d. These two starts carry mass at least 2/3, so the dependence
on the total budget in (2) is necessary even for a fixed small exceptional mass.

9


8

Verification and scope

The argument is uniform in the size of the state space, and uses no numerical fit. The explicit
factor in (13) records the losses after localization. We make no claim of an optimal numerical
constant in Conjecture 10.
The accompanying exact calculations check the normalization by two different descriptions
of finite killed walks. One sums transitions while recording the visited set. The other deletes
vertices in the quadratic form in (9). For example, for A ⊆ V , x ∈ A, the coefficient of ab in
the exponent before subtracting its value at one, with only edges in A ∪ {∗} enabled, is
−1
eT
x (HAA ) qA = Kx {range ⊆ A}.

The diagonal entries of H here are unchanged. Recomputing the degrees on A would discard
paths leaving A. Further checks concern the counts in (8), effective resistances, the resolvent
equation, scaled maxima and the three state example.
There is also a finite check of (1) on all 43 labelled connected simple graphs of orders
two through four. For each vertex, once the best ratio found through total budget m reaches
T /(m + 1), all later budgets can be discarded. The largest weak constant found is 5/4. Indeed
on the path of order three, T = 5, and every vertex gives success probability 1/2 at cost two
using one walk from an end or two from the middle. Thus any universal C in (1) is at least
5/4.
The Lean file proves finite algebraic and order lemmas. In particular, given rational
solutions of the systems in (10) for any finite list of positive rational times, it proves Lemma 6
after clearing denominators for that list with arbitrary nonnegative diagonal weights and
right side of total mass one. The Gaussian comparison, tree localization, probability laws and
universal conclusion require the mathematical proof above.

References
[1] N. Alon, C. Avin, M. Koucký, G. Kozma, Z. Lotker and M. R. Tuttle. Many Random Walks Are
Faster Than One. 2007, Section 8. arXiv 0705.0467.
[2] N. Alon, C. Avin, M. Koucký, G. Kozma, Z. Lotker and M. R. Tuttle. Many Random Walks
Are Faster Than One. Combinatorics, Probability and Computing 20 (2011), 481 to 502. Author
manuscript, Definition 2 and Conjecture 10.
[3] Y. Peres. Problem 1.2 in the AIM list on self interacting processes, supersymmetry and Bayesian
statistics, 2019. AIM problem list.
[4] K. Efremenko and O. Reingold. How well do random walks parallelize? RANDOM 2009, Lecture
Notes in Computer Science 5687, 476 to 489.
[5] N. Rivera, T. Sauerwald and J. Sylvester. Multiple random walks on graphs: mixing few to cover
many. Combinatorics, Probability and Computing 32 (2023), 594 to 637. arXiv 2011.07893.
[6] J. Hermon and P. Sousi. Covering a graph with independent walks. arXiv 2104.00665, version 3,
2025.
[7] J. Ding, J. R. Lee and Y. Peres. Cover times, blanket times, and majorizing measures. Annals of
Mathematics 175 (2012), 1409 to 1471. arXiv 1004.4371, version 5, for theorem numbers.
[8] T. Lupu. From loop clusters and random interlacements to the free field. arXiv 1402.0298.
[9] A. Zhai. Exponential concentration of cover times. arXiv 1407.7617.
[10] T. Lupu and W. Werner. A note on Ising random currents, Ising FK, loop soups and the Gaussian
free field. arXiv 1511.05524.

10
