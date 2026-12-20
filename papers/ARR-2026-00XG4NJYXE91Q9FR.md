# How far can one interpolate a permanent?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/](https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/ARR-2026-00XG4NJYXE91Q9FR-v1.pdf](https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/ARR-2026-00XG4NJYXE91Q9FR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-00XG4NJYXE91Q9FR` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave58
- **AIRR-RATING-1.4 Screening:** 6.96/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202600xg4njyxe91q9fr.v1](https://n2t.net/ark:/77985/a1arr202600xg4njyxe91q9fr.v1)

## How to Cite

> Lluis Eriksson (2026). How far can one interpolate a permanent?. AIRR.SCIENCE, ARR-2026-00XG4NJYXE91Q9FR (v1). https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/

```bibtex
@article{arr_2026_00xg4njyxe91q9fr,
  author  = {Lluis Eriksson},
  title   = {{How far can one interpolate a permanent?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-00XG4NJYXE91Q9FR (v1)},
  url     = {https://airr.science/papers/ARR-2026-00XG4NJYXE91Q9FR/},
}
```

## Abstract

Let U be the uniform doubly stochastic matrix. We prove Barvinok's prediction that the permanent on the line from U to any doubly stochastic matrix has a common complex neighborhood free of zeros up to every fixed point before halfway. With entries bounded by 1/d, the optimal endpoint is d/(d+1) for every positive integer d. We characterize the sequences attaining it and prove that the closest possible zeros are at distance of order n^-1/2 from the closed interval. More generally, the first obstruction is given by a reciprocal moment of the limiting distribution of squared matching roots. A bound on the probability of two unmatched vertices gives control even when a few roots approach zero very rapidly. We also obtain a deterministic fully polynomial approximation scheme for permanents and hafnians of a uniform background plus a nonnegative matrix with bounded row and column sums and entries below one by a fixed margin.

## Full Text

AIRR.SCIENCE · ARR-2026-00XG4NJYXE91Q9FR v1 [Mathematics] 19 Dec 2026

How far can one interpolate a permanent?
Lluis Eriksson
Abstract
Let U be the uniform doubly stochastic matrix. We prove Barvinok’s prediction that
the permanent on the line from U to any doubly stochastic matrix has a common complex
neighborhood free of zeros up to every fixed point before halfway. With entries bounded by 1/d,
the optimal endpoint is d/(d + 1) for every positive integer d. We characterize the sequences
attaining it and prove that the closest possible zeros are at distance of order n−1/2 from the closed
interval. More generally, the first obstruction is given by a reciprocal moment of the limiting
distribution of squared matching roots. A bound on the probability of two unmatched vertices
gives control even when a few roots approach zero very rapidly. We also obtain a deterministic
fully polynomial approximation scheme for permanents and hafnians of a uniform background
plus a nonnegative matrix with bounded row and column sums and entries below one by a fixed
margin.

1

The interpolation problem

Write Um for the matrix of order m with every entry 1/m. For A doubly stochastic of order n
consider
qA (z) = per((1 − z)Un + zA).
Barvinok [1, Section 9.2, p. 29] reports numerical evidence for a common neighborhood of [0, 1/2 − ε]
free of zeros, for every fixed 0 < ε < 1/2 and all sufficiently large n. We refer to this informal
conjecture as the halfway prediction. His convention multiplies qA by nn . Wu and Kontorovich [5,
Section 3] had already identified the obstruction at 1/2 for permutation matrices via the partial
sums of the exponential series. They also used the matching polynomial to get a disk at zero for a
related problem [5, Section 4]. The issue is uniform control all the way up to the obstruction.
Theorem 1. Fix a positive integer d. For doubly stochastic matrices with entries at most 1/d, the
following statements hold.
1. For each 0 ≤ b < d/(d + 1), there is a ρ > 0 depending only on b, d such that qA (z) ̸= 0
whenever dist(z, [0, b]) < ρ. The endpoint is sharp.
2. Suppose the orders tend to infinity. Zeros approach d/(d + 1) along the sequence if and only if,
after separate row and column permutations, A differs in entrywise ℓ1 norm by o(n) from a
direct sum of copies of Ud and one zero block of order less than d.
3. Put xd = d/(d + 1). The infimum of the distance of a zero to [0, xd ] over this class at order n
is of order n−1/2 as n → ∞. There is an ad > 0 such that every zero satisfies
|z − x| ≥ ad (xd − x + n−1/2 )

(0 ≤ x ≤ xd ).

(1)

In part 2 the assertion means that the distance to the nearest zero tends to zero, with distance
infinity for a constant polynomial. In particular any family staying a fixed normalized distance from
these blocks admits an extension past the endpoint, for all sufficiently large orders.
Why should a bound on the largest entry locate a complex zero? In a random partial matching,
deleting one vertex changes the expected value of any bounded sum over uncovered vertices by at
most the largest absolute summand. Applied to one row, this puts a lower bound on the density
of uncovered vertices. The same density determines whether the maximum in a real integral for
the permanent lies in the interior. Its motion to the boundary is exactly the first obstruction to
interpolation.
1


Theorem 2. Fix D ≥ 1 and 0 < δ < 1. Given a nonnegative rational matrix W of order m with
row and column sums at most D and entries at most 1 − δ, one can approximate
per(Um + W ),

or

haf(Um + W )

to relative error ε ∈ (0, 1) given as a rational deterministically in time polynomial in the input
length and 1/ε. For the hafnian, m is even, W is symmetric and the diagonal is ignored. More
generally, the same polynomial time conclusion holds on any family of nonnegative rational matrices
W with bounded row and column sums and a common complex neighborhood of [0, 1] free of zeros of
per(Um + yW ) or haf(Um + yW ), respectively. The algorithm need not be given this neighborhood.
For instance the permanent conclusion applies to doubly stochastic inputs with entries at least
b/n and at most b/n + b(1 − δ) for any fixed rational 0 < b < 1, by division by b. It includes the
whole range in Theorem 1, part 1, with fixed slack by taking W = zA/(1 − z) for rational z in the
interval and rational A. The ratio of largest to smallest entry may grow linearly. This is a sufficient
condition for approximation. The zeros obstruct a particular interpolation, with no implication of
computational hardness.
Barvinok’s approximation theorem [1] treats positive matrices with bounded entry ratios. Yi
[6] gives fully polynomial algorithms allowing zeros under minimum degree and bounded ratio
assumptions on the positive entries. Our algorithm permits individual entries of constant size above a
dense background of order 1/m. It integrates a positive function and uses deterministic compression
as in Yin and Zhang [7, Section 2.2]. We give all details of the algorithm here. For unweighted
regular graphs the comparison of matching occupancy with complete bipartite components is due to
Davies, Jenssen, Perkins and Roberts [2, Theorem 3]. That comparison already implies the reciprocal
moment bound below for regular graphs with constant edge weight. We need arbitrary weights and
a rigidity statement at a limiting value of the activity.

2

The first obstruction

Represent the permanent by a bipartite graph on N = 2n vertices with edge weights wij = Wij
between the two parts, where W has order n. For the hafnian take the graph on N = 2n vertices
with weights given by the symmetric matrix of order 2n. In either case use undirected edges without
loops, nonnegative weights and weighted degrees at most a fixed D ≥ 1. Write mk for the sum of
products of weights over matchings with k edges and m0 = 1. Define λj and µn by
n
X
k=0

mk tn−k =

n
Y

(t + λj ),

j=1

µn =

n
1X
δλ .
n j=1 j

(2)

Lemma 3. All λj are in [0, 4D]. The moment λk dµn is the mean over starting vertices of the
weight of closed walks of length 2k from the root of the tree of simple paths. An extension by edge e
and the corresponding return together contribute we .
R

Proof. Here is the path tree argument of Heilmann and Lieb and Godsil [4, 3] in these normalizations.
P
′ = P H
Put HG (x) = k (−1)k mk x|V (G)|−2k . We have HG
i G−i by marking an unmatched vertex.
Separating the edge at i gives
X
HG
HG−i−j
=x−
wij
,
HG−i
HG−i
j
with the sum over neighbors. By elimination at the root, HG−i /HG equals the root diagonal of
√
(xI − T )−1 for the tree of simple paths starting at i, with adjacency T of weights we . Indeed each
child uses the same formula on G − i, starting at that child. At an isolated root the ratio is 1/x,
starting the induction. The map sending each
√ vertex basis vector to the weighted sum√of its children
has orthogonal images of norm at most D. Adding the transpose gives ∥T ∥ ≤ 2 D. All zeros
p
′ /H and hence real in this interval about zero. They are the pairs ± λ
of HG are poles of HG
j
G
including multiplicities. Expanding at infinity gives the moment identity.
2


Set Pn (y) = per(Un + yW ) or haf(U2n + yW ) and take α = 1 or 1/2, respectively. Then
n
X

Z ∞
n
Y
nα
k (α)n−k
α−1 −nt
Pn (y) =
mk y
t
e
(t + yλj ) dt.
=
nn−k
Γ(α) 0
j=1
k=0

(3)

Indeed, after choosing the marked edges, the remaining uniform matching contributes r!/nr or
(2r − 1)!!/(2n)r with r = n − k, giving the rising factorial on the left. The integral is then termwise
exact. In particular
qA (z) = (1 − z)n Pn (z/(1 − z)) (W = A, z ̸= 1).
(4)
Theorem 4. Suppose µn converges weakly to µ along a sequence of growing orders. Set
Z

Rn (s) =

dµn (λ)
,
s+λ

dµ(λ)
,
s+λ

Z

R(s) =

L = R(0+) ∈ (0, ∞].

Every compact subinterval of [0, L) has a common complex neighborhood free of zeros of Pn . If L is
finite, zeros of Pn approach L.
Here and below, a common neighborhood refers to a fixed open set containing the indicated
compact interval. The order of limits matters. An outlying very small root in (2) need not affect L.
For limit measures without an atom at zero, even a divergent reciprocal integral is allowed.
Proof. First fix x ∈ [0, L). The function
F (t, y) = −t +

Z

log(t + yλ) dµ(λ)

has at y = x a unique stationary point t0 > 0 on the positive ray. For x > 0 this follows from
R(t0 /x) = x, and for x = 0 we have t0 = 1. It is a strict maximum with Ftt < 0. Define Fn using
µn . In a small complex product of disks about (t0 , x) all logarithms are principal and Fn and their
derivatives converge uniformly on smaller closed disks, by compactness of the support. Hence for
y near x and large n there are simple stationary points tn (y) close to t0 with ℜ(−Fn,tt ) bounded
below by a positive constant throughout the smaller product. This follows by applying Rouché’s
theorem to Fn,t on a small circle, then shrinking the y disk.
For clarity, the following estimates justify use of just this point in (3). Choose 0 < h < t0 /4
small enough for the local bounds, then choose the y disk so that the shift tn (y) − t0 is sufficiently
small compared with h. Translate [t0 − h, t0 + h] by that shift and use straight connectors. The
integrand is analytic there. On the connectors the real part of the exponent divided by n is smaller
than ℜFn (tn (y), y) by a fixed amount, by continuity from y = x and the strict gap at t0 ± h. On
both remaining real tails the product is bounded in modulus by using |y| in place of y. For Fn (t, |y|)
the same gaps at the endpoints persist, and concavity gives outward slopes bounded above by a
negative constant. This controls infinity and the integrable factor tα−1 at zero. On the translated
√
interval the real part falls at least quadratically from the stationary value. Scaling by n, Taylor
expansion with uniformly bounded third derivative and Gaussian domination give, after removal of
the prefactor in (3),
s
2π
nFn (tn (y),y)
α−1
e
tn (y)
(1 + o(1))
−nFn,tt (tn (y), y)
uniformly, with the square root positive at positive real data. The errors are uniform by first
restricting the scaled coordinate to a fixed compact interval and then bounding its complement. This
proves local nonvanishing. Use compactness and positivity for each of the finitely many remaining
orders.
For necessity take x > 0 real and put t = xs. The real Laplace principle gives
{

lim n−1 log Pn (x) = log x + sup −xs +
n

Z

}

log(s + λ) dµ(λ) .

(5)

s>0

For a lower bound integrate on a short interval about any fixed s > 0. On compact intervals away
from zero there is uniform convergence. The upper tail is controlled by −xs + log(s + 4D) and on
3


(0, h) one may bound the logarithm by its value at h and drop −xs, losing at most xh relative to
the supremum in the limit.
The factors outside the exponential cost o(n) in the logarithm.
R
If L < ∞, then C = log λ dµ is finite. The supremum is C for x ≥ L and strictly larger for
0 < x < L, by the derivative R(s) − x. Thus the limit fails to be real analytic at L. If some
subsequence avoided a disk around L, its normalized logarithms, chosen real at L, would be locally
bounded on the concentric disk of half the radius. Indeed the derivative is a sum over at most n
zeros divided by n, and the values at L converge. A locally uniform analytic subsequential limit
contradicts (5).

3

From an entry bound to a reciprocal moment
Q

Assign each matching M probability proportional to e∈M (we /u) for u > 0. Let pi denote the
P
probability that i is uncovered, p = N −1 i pi , and Jij the probability that both i and j are
uncovered. Differentiating (2) and deleting one occupied edge give
p = uRn (u),

wij Jij = u Pr(ij ∈ M )

(i ̸= j).

(6)

Lemma 5. If wij ≤ c for c > 0, then for every u, η > 0
Rn (u) ≥

1
.
c + Dη + u(1 + 1/η)

(7)

There is also a bound linear in u in the denominator,
Rn (u) ≥

1
.
c + (1 + 2D/c)u

(8)

Consequently L ≥ 1/c for every limit measure.
Proof. For a test |fi | ≤ c let B(G) = i fi pi . Deletion of one vertex changes B by at most c. Indeed,
condition on the status of vertex i. Relative to B(G − i) the conditional changes are fi if uncovered
and B(G − i − j) − B(G − i) if matched to j. Induct from the empty graph.
Call j low if pj ≤ η. For a fixed i use fj = wij 1{j low} , with wii = 0. Then B(G) ≤ Dη. Given
that i is uncovered the law on the remainder is that on G − i, so
P

X

wij Jij = pi B(G − i) ≤ pi (c + Dη).

j low

After summing in i the left side is u j low (1 − pj ) ≥ N u(1 − p − p/η). Rearrangement gives (7).
To avoid the loss p/η, take η = 2u/c. For a high vertex i the sum over low j is at most u by (6).
Even after adding u to this row it is at most cpi . These additions pay for all omitted high columns,
each of sum at most u. Thus u(1 − p) ≤ (c + Dη)p, proving (8). Pass to a weak limit at fixed u and
then let u decrease to zero.
P

For the equality analysis we record the slack in this argument. Take an independent copy M ′ and
superimpose the two matchings, keeping doubled edges. For distinct i, j let Cij be the probability
that both are uncovered in M and joined by a path of the superposition. Set Cii = 0. Each uncovered
vertex can have at most one other endpoint. Switching the colors of the component of j when it
is separate from i gives an injection into the event that i is uncovered in M and j in M ′ . Isolated
vertices are unchanged. Hence
X

Cij ≤ pi ,

Jij ≤ pi pj + Cij

(i ̸= j).

(9)

j

For 0 < γ < c let H have the edges of weight at least c − γ. Summing (9) with weights over low j
yields
X
1
u(1 − p − p/η) ≤ (Dη + c)p − γS,
S=
Cij .
(10)
N i,j: j low, ij ∈H
/
4


Proposition 6. For doubly stochastic matrices with entries at most c ≤ 1, equality L = 1/c along
a weakly convergent sequence forces 1/c to be an integer d, and forces the block approximation of
Theorem 1. Conversely that approximation implies weak convergence with L = d.
Proof. Choose γ small enough that ⌊1/(c − γ)⌋ = ⌊1/c⌋ = d. Thus H has degree at most d. In the
equality case choose u = un ↓ 0 slowly enough that p/u → 1/c, by convergence for each fixed u
√
followed by a diagonal choice. Take η = u. We have S = o(u) by (10), and only o(N ) vertices
are high. Moreover the expected number of occupied edges outside H is o(N ). For those with low
endpoints, (6) and (9) bound the expected directed count divided by N by (Dηp + cS)/u. The
others are incident to a high vertex.
Write m(a) for the mate of a covered vertex in M . We claim
E

X

wab 1{a or b uncovered, or m(a)m(b)∈H}
= o(N ).
/

(11)

a,b

Terms with an uncovered vertex, a high mate, or ab occupied already contribute o(N ) by the degree
bound and the preceding estimates. For the other terms put i = m(a) and j = m(b). Replace ia, jb
by ab, exposing i, j. The ratio of new to old probability is uwab /(wia wjb ) on the contributing terms.
Thus u times this remaining sum in expectation is bounded by
X

E[Ui Uj Kij ],

i,j low, i̸=j, ij ∈H
/

X

Kij =

wia wjb ,

(12)

(a,b): ab∈M

where Ui is the uncovered indicator in the new matching, again denoted by M , and the inner sum
uses both orientations. Indeed the ordered vertices specify the inverse replacement uniquely. The
row and column sums of K are at most D2 since M is a matching.
Superimpose M ′ once more. Terms where i, j are connected contribute at most D2 N S. Otherwise,
for each summand of Kij , at least one of the two components at i, j avoids the edge ab. Split the
terms according to whether the component at j avoids it. In that case switch at j, preserving ab ∈ M
and Ui = 1 and making j uncovered in M ′ . For fixed indices this is injective, so these terms cost at
P
most i,j low pj E[Ui Kij ] ≤ ηD2 N p. Switching at i in the other case gives the same bound. Thus
(12) is o(N u), proving (11).
The mate map on covered vertices is injective. For each a at most d neighbors b can have
m(a)m(b) ∈ H. As the row weight is one, (11) implies 1 ≤ dc, so c = 1/d. Rows with fewer than d
successful neighbors lose at least c. In a row with d successes but fewer than d edges in H, the loss
is at least γ. Thus all but o(N ) vertices have degree d in H. This holds for every sufficiently small
fixed γ.
We justify the block structure. Call a vertex defective for M if its degree in H is less than d,
its mate is missing or outside its H neighborhood, or some incident edge of H fails the test in (11).
The expected number of defects is o(N ), since each failed heavy edge costs at least c − γ. For a
nondefective vertex a in the row part,
m(NH (a)) = NH (m(a))

(13)

by injectivity and the degree bound. Fix b ∈ NH (a) other than i = m(a). With j = m(b), the
four edges ai, jb, ab, ji are in H. Switch the first pair to the second. Apart from an expected o(N )
ordered choices (a, b), vertex a is still nondefective after this switch. Indeed the ratio of old to new
probability is at most (c/(c − γ))2 . Given a new matching and a defective a in it, b is its mate and
the former i has at most d choices, each determining j and the inverse switch.
In (13) the set on the left is unchanged by the switch since the images of i, b are interchanged.
Hence NH (i) = NH (b). There exists a matching for which all but o(n) row vertices are nondefective
and pass every such switch, by the expectation bounds. For each passing row all its d neighbors have
the same neighborhood of size d by (13). They constitute a component Kd,d with that neighborhood.
Thus all but o(n) rows lie in these components. For fixed γ each such row is within 2dγ in ℓ1 of
its uniform block. Grouping the leftover rows and columns arbitrarily into further blocks and a
remainder costs o(n). Letting γ decrease to zero proves the approximation, since we can minimize
over the permutations at each order.
5


Conversely, an entrywise change of size o(n) between matrices with row and column sums at
most one changes each fixed moment by o(1). To see this, group the walks in Lemma 3 by their
sequences of extensions and returns. Each sequence describes an ordered rooted tree with k edges.
Sum products of weights over vertex labels distinct along each ancestral line, starting with factor
1/N at the root. Telescope the k factors. For each changed edge drop the label restrictions after
taking absolute values, fix its two labels and sum the other labels from the leaves toward that edge
at cost at most one. The total difference per edge is bounded by twice the matrix change divided
by N . Thus the limit is the measure for a single Ud by compact support. Its reciprocal moment is
md−1 /(dmd ) = d by counting, since md = d!/dd and md−1 = d2 (d − 1)!/dd−1 .
Proof of Theorem 1, parts 1 and 2. By compactness, any proposed failure of part 1 in growing orders
has a subsequence with a limit measure. Apply Lemma 5, Theorem 4 and (4). Bounded orders
are covered by compactness of the matrices and strict positivity on the interval. For part 2, zeros
approaching the endpoint force L = d on every weakly converging subsequence, so Proposition 6
applies. Its converse and Theorem 4 give the other direction and show sharpness.
□

4

The distance to the endpoint

We prove part 3 of Theorem 1. Use y = z/(1 − z), and for this section take W = A and α = 1. For
each r > 0 let K have probabilities proportional to the terms in the sum in (3) at r. The support is
an initial integer interval. Newton’s inequalities applied to (2) imply that
n
mk+1 / k+1
(k + 1) Pr(K = k + 1)
(
)
= nr
h(k) =
Pr(K = k)
mk / nk

(

)

is decreasing in the weak sense, setting h = 0 at the final index. Consequently Eh(K) = EK and
E[Kh(K)] = E[K(K − 1)] ≤ (EK)2 , by pairing independent copies. Hence Var K ≤ n. Taking the
real part after centering the characteristic function gives
|Pn (reiθ )|
≥ 1 − nθ2 /2.
Pn (r)

(14)

If (1) fails along a sequence with the ratio of the two sides tending to zero, we must have n → ∞
and x → xd by part 1 and compactness at bounded orders. In the y plane the zeros would satisfy
|y − r| = o(d − r + n−1/2 ),
r = x/(1 − x) → d.
√
A bounded subsequence of n(d − r) would give arg y = o(n−1/2 ), contradicting (14) applied at
√
modulus |y|. Thus n(d − r) → ∞. Write y = b + iτ , so d − b ∼ d − r and |τ | = o(d − b).
For ℜy > 0 the integral in (3) with t = ys equals, up to a nonzero factor,
Z ∞

e−nys

Y

0

(s + λj ) ds.

j

This follows for positive real y by substitution and elsewhere by analytic continuation. Let s0 solve
Rn (s0 ) = b. Existence and the lower bound follow from (8) since 0 < b < d and Rn decreases to
zero. Specifically
1/b − 1/d
≤ s0 ≤ 1/b,
1 + 2d

Z

and κ =

(s0 + λ)−2 dµn ≥ b2

by the mean square inequality. In particular nκs20 → ∞. For
f (s) = −ys +

Z

log(s + λ) dµn

we have f ′ (s0 ) = −iτ and, for |v| ≤ s0 /16,
|f ′′ (s0 + v) + κ| ≤ 4κ|v|/s0 ,
6

|f ′′′ (s0 + v)| ≤ 4κ/s0 .


These follow by factoring s0 + λ out of each denominator. There is a stationary point s∗ =
s0 + O(|τ |/κ) = s0 + o(s0 ), using Rouché on the circle of radius 2|τ |/κ for f ′ when τ ̸= 0.
Translate the real interval of radius h = s0 /32 about s0 to center s∗ . The loss in real part at
the original endpoints from ℜf (s0 ) is at least 3κh2 /8. The changes on the connectors and at the
center are o(κh2 ), by the derivative bounds. On the real tails concavity gives outward slopes at most
−3κh/4. Thus the total tail and connector error divided by |enf (s∗ ) | is
(

2

)

O (h + (nκh)−1 )e−nκh /4 = o((nκ)−1/2 ).
√
2
On the translated interval use v = (s − s∗ ) nκ. The normalized exponential is dominated by e−3v /8
√
2
and tends to e−v /2 p
at fixed v, as the cubic error is O(|v|3 /(s0 nκ)). The integral is therefore
asymptotic to enf (s∗ ) 2π/(nκ), a contradiction.
For the matching upper order take copies of Ud with one block Ud+r replacing a copy if r = n mod d
is nonzero. All λj belong to a fixed finite set of strictly positive numbers by factorization over
P
components and the existence of perfect matchings. Thus Rn (0) = d + O(1/n), and n−1 j λ−2
j →
2
2
Kd = d (d + 1)/2. Indeed for one block the sum of reciprocal squares is (md−1 /md ) − 2md−2 /md
( )2
by (2), with mk = kd k!/dk and m−1 = 0. Put
q

p

y = d + w Kd /n,
Divide the last integral by

Q

j λj and multiply by

s = v/ nKd .
√

q

−wv + v n/Kd (Rn (0) − d) −

nKd . The exponent is

√
v 2 X −2
λj + Od (v 3 / n)
2nKd j

for bounded v. This gives the locally uniform limit
Z ∞

B(w) =

2

e−wv−v /2 dv.

0

For domination use log(1 + s/λ) − s/λ ≤ −Cd min(s2 , s) for all these finitely many λ and some
√
Cd > 0. For w in a compact set the resulting exponent has real part at most Cv − C ′ min(v 2 , n v)
with C ′ > 0, giving integrable tails for large n. The entire function B has a zero. Otherwise
its entire logarithm real on the real axis would be a polynomial of degree at most two, since
log |B(w)| ≤ C + |w|2 by completing the square. For example, on a circle of radius R, the mean of the
real part of the logarithm equals its value at zero, so its mean absolute real part is O(1 + R2 ). Fourier
coefficients bound each Taylor coefficient of degree k ≥ 1 by O((1 + R2 )/Rk ). Such a polynomial
is incompatible with B(w) ∼ 1/w along the positive ray, by substitution. Rouché on a fixed circle
around a zero now gives the upper order after (4).
□

5

A deterministic approximation scheme

We prove Theorem 2 by using (3) on the real axis. We may enlarge D to an integer and shrink δ to a
positive rational. All operations below can be performed on rational numbers. The main complexity
issue is estimating logarithmically many moments when the number of neighbors is unbounded.
Lemma 7. For either graph and 0 < ξ < 1, the moment (λ/(4D))k dµn can be computed to additive
error ξ in deterministic time polynomial in N, 4k , 1/ξ and the bit length of the weights and accuracy.
R

Proof. Take k ≥ 1. Enumerate the at most 4k sequences of extensions and returns in Lemma 3,
equivalently rooted ordered trees of k edges. For each, label the root uniformly, then each child
independently given its parent i by j with probability Tij = wij /D. Missing mass kills the trial. A
success requires no killing and no repeated label along any ancestral line. Siblings may coincide.
The sum of success probabilities divided by 4k is exactly the required moment.

7


We describe the deterministic computation for one tree. A history h = (i0 , . . . , il ) at depth l
carries the subprobability
νl (h) = N −1

l
Y

Tia−1 ,ia .

a=1

This measure allows repetitions. For a tree vertex v let Fv (h) be the success probability below v,
checking only newly appended labels for repetitions against the full past. It equals one at leaves and
otherwise is
Y
X
Fv (h) =
Til j 1{j ∈h}
(15)
/ Fv ′ (h, j).
v ′ child of v j

For each final label separately, store mixtures of functions taking values zero or one, each a
product of indicators of allowed sets for the individual coordinates of h. Include the zero function
to fill missing mass. The child sum preserves this form by fixing the last label in a child term
and intersecting the earlier sets with the complement of {j}. Products use intersections and
multiplication of coefficients. Keep size bounded by compressing after each child sum and each
successive multiplication.
Here are details of the compression step of Yin and Zhang [7, Algorithm 1 and Proposition
P
P
ai gi , ai ≥ 0,
ai = 1, use the norm in L2 (νl ) conditional on the
4]. Given a mixture G =
fixed last label. Zero mass endpoints may use zero. Start with V = 0. At step r choose a term
gi minimizing ∥V + gi − rG∥2 , and add it to V . Averaging with probabilities ai gives a value
√ at
most ∥V − (r − 1)G∥2 + 1 before the addition. Thus V /M after M steps has error at most 1/ M .
Pairwise inner products just restrict the Markov path sum to intersections of allowed sets. They are
computable by forward summation in O((l + 1)N 2 ) arithmetic operations, dividing by the endpoint
mass. Ties can use the first term.
Combining endpoints gives the same error bound for the unconditioned subprobability norm.
The child sum contracts this norm from level l + 1 to level l by Cauchy and Schwarz, since row sums
are at most one. Product errors add by telescoping in [0, 1]. At most 2k compressions contribute
along the recursion counting all tree edges, so M = ⌈(2k/ξ)2 ⌉ suffices by averaging at the root.
Before compression there are at most N M + 1 terms for a sum and M 2 for a product. Afterward
the coefficients are multiples of 1/M . The unrestricted path sums have common denominators
dividing N times the lth power of a common denominator of T , obtainable by multiplying its input
denominators. Conditioning and the greedy comparisons thus need only polynomially many bits.
The coordinate sets themselves use at most (k + 1)N bits per term.
Proof of Theorem 2 for the entry bound. We evaluate the integral in (3) at y = 1 and divide by the
corresponding integral for zero edge weights, multiplying by (α)n /nn . This removes the normalizing
constant including the half integer case. Write
g(t) = −t +

Z

log(t + λ) dµn ,

η = δ/(8D),

b = η2,

σ = ε/100.

For 0 < t ≤ 2b, (7) gives g ′ (t) = Rn (t) − 1 ≥ δ/2, since Dη + 2b + 2b/η ≤ δ/2. For t ≥ 2, g ′ (t) ≤ −1/2.
These bounds apply to both integrals.
The portion below b divided by the integral on [b, 4] is at most (8/b)e−nδb/4 , comparing with
[3b/2, 2b] where tα−1 ≥ 1/2. The upper tail beyond 4 has ratio at most 4e−n/2 /n by comparison
with [2, 3]. Use the following procedure only for n sufficiently large that each bound is at most σ,
testing with base 2 in place of e and rounding decay exponents down. In the complementary range
n = OD,δ (1 + log(1/ε)), exact recursion on subsets by the partner of the first remaining vertex takes
22n poly(n) arithmetic operations. A common denominator for the original entries raised to power n
suffices for the subset answers, whose numerators have polynomial bit length.
2
On [b, 4] set t = r2 . The integrand in r is 2r2α−1 eng(r ) . Its logarithmic derivative is bounded in
absolute value by B = 1/η + 4n(1 + 1/b). Use equal rational steps of length at most σ/B from η to
2. The rectangle sum at left endpoints has logarithmic error at most σ.

8


For each node use
(

e

ng(t)

n

= (t + 4D) exp

[

−n t+

X 1 ( 4D
k≥1

k

t + 4D

)k Z

])
k

(1 − λ/(4D)) dµn

.

With q = 4D/(b + 4D) < 1, choose K ≥ 1 so nq K+1 /(1 − q) ≤ σ. One can take K = OD,δ (log(n/σ)).
Expand the first K powers by the binomial theorem and use Lemma 7 with ξ = σ/(nK2K ), taking
moment zero exactly. This adds at most σ error to the exponent besides the σ truncation error.
Both 4K and 1/ξ are polynomial in n/ε. All moments may be reused at all nodes.
For an approximate exponent a, take an integer m ≥ 1 + 2|a| by rounding up. Compute exp(a/m)
through degree l with 2−l ≤ σ/(4m). The absolute remainder is at most 2−l by the geometric tail,
the true value is above 1/2, and taking the mth power costs at most σ in logarithmic error. Here m
is polynomially bounded since the exact series is bounded by q/(1 − q). Products, powers and sums
of the indicated rationals need polynomial bit length, including sums over the polynomial number of
mesh points, by taking products of denominators as needed. Each integral has logarithmic error at
most 6σ including both tails. The quotient has relative error at most e12σ − 1 < ε.
Proposition 8. For a family of either kind with bounded weighted degrees, a common neighborhood
of [0, 1] free of zeros of Pn exists if and only if there are constants b, ρ > 0 with
Rn (2b) ≥ 1 + ρ

(16)

on all members of sufficiently large order.
Proof. If the test holds, each weak subsequential limit has L > 1. A sequence of zeros approaching
the interval would contradict Theorem 4 after taking a subsequence. As before, bounded orders
cause no problem since entries are bounded and the constant term is fixed and positive. Conversely,
if no such constants exist, choose growing orders with Rn (2/j) < 1 + 1/j at step j. Pass to a weakly
convergent subsequence. For every t > 0, monotonicity gives R(t) ≤ 1, so L ≤ 1. The last assertion
of Theorem 4 gives the contradiction.
Completion of Theorem 2. Take D to be the larger of one and the ceiling of the maximum weighted
degree. For l = 1, 2, . . . try η = 2−l , b = η 2 and ρ = 2−l . Compute a rational estimate of Rn (2b)
within ρ/4. For each fixed stage and bounded D this takes polynomial time. In fact expand
X
1
1
4D
=
2b + λ
2b + 4D k≥0 2b + 4D
(

)k

(1 − λ/(4D))k .

Truncate when the geometric tail is at most ρ/8. The remaining polynomial has fixed degree at this
stage. Compute its moments exactly by enumerating the walks of Lemma 3. Accept the stage if the
estimate is at least 1 + 3ρ/4. This certifies g ′ (t) ≥ ρ/2 on (0, 2b] by monotonicity. The reference
integral also passes this derivative bound since 2b ≤ 1/2. Apply the preceding integration algorithm
using the chosen b, η and substituting ρ for δ in the tail bound.
Interleave the procedure step for step with exact subset evaluation and return the first result.
Each output is valid even off the specified families. On a family as in Proposition 8, monotonicity
ensures acceptance by a fixed stage for all sufficiently large orders, unless exact evaluation has
already returned. At bounded orders exact evaluation costs polynomial time in bit length. This
proves the claimed adaptive guarantee. For example, take W diagonal with half its entries equal to
two and the rest zero. Here Rn (t) ≥ 1/(2t), so the procedure applies beyond the entry condition.□

6

Finite examples and scope

For a concrete check on the change of variables, the following disks each contain one zero of qA for
n = 240 and A a direct sum of Ud blocks. The centers are (X + iY )/1012 and all radii are 10−10 .
No assertion about which zero is closest is needed.
9


d

X

Y

xd

1
2
3
4

470402316711
635833137186
721098966432
773393762311

47239398319
53766985914
54083306260
52919233089

1/2
2/3
3/4
4/5

Here is a short integer certificate specification. Compute ak as the coefficient of tk in
( d ( )2
X d
j=0

j

)n/d
j j

j!(n/d) t

.

By (3) and (4), nn qA (z) = k ak (n − k)!z k (1 − z)n−k . Substitute z = (X + iY + v)/1012 into this
last sum and multiply by 1012n . Writing bj for the resulting Gaussian integer coefficients in v, the
four rows satisfy
X
100 max(|ℜb1 |, |ℑb1 |) >
100j (|ℜbj | + |ℑbj |).
P

j̸=1

The check uses ordinary polynomial multiplication or the Horner recurrence in the accompanying
code. Rouché on |v| = 100 then proves the assertion.
The analytic criterion concerns one complex parameter. It does not assert nonvanishing for
independent perturbations of each entry. Nor does the algorithm cover all nonnegative matrices.
The runtime exponent depends on the fixed margins or on the family in Proposition 8.
The accompanying Lean development constructs the rational matching partition function by
deletion at the first vertex, proves the recurrence at any vertex, and proves Lemma 5 in cleared
form by the bounded test argument. The exact computations check small matching laws, path
counts, switch identities, compression and the integral coefficients. The limiting analysis, rigidity
and complexity arguments are proved here on paper.

References
[1] A. Barvinok. Approximating permanents and hafnians. Discrete Analysis (2017), paper 2, 34 pp.
[2] E. Davies, M. Jenssen, W. Perkins and B. Roberts. Independent sets, matchings, and occupancy
fractions. J. London Math. Soc. 96 (2017), 47 to 66.
[3] C. D. Godsil. Matchings and walks in graphs. J. Graph Theory 5 (1981), 285 to 297.
[4] O. J. Heilmann and E. H. Lieb. Theory of monomer dimer systems. Commun. Math. Phys. 25
(1972), 190 to 232.
[5] H. Wu and M. Kontorovich. REU project on the complex roots and approximation of permanents.
University of Michigan, 10 June 2016.
[6] Z. Yi. Diffuse Gaussian truncation for deterministic approximate counting. Preprint, arXiv
2609.04079, 2026.
[7] Y. Yin and X. Zhang. Deterministic approximate counting beyond bounded degree. Preprint,
arXiv 2611.41741, 2026.

10
