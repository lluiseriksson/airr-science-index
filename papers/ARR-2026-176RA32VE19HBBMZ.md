# Exact recovery with hidden Gaussian neighbours

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/](https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/ARR-2026-176RA32VE19HBBMZ-v1.pdf](https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/ARR-2026-176RA32VE19HBBMZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-176RA32VE19HBBMZ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave124v2
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026176ra32ve19hbbmz.v1](https://n2t.net/ark:/77985/a1arr2026176ra32ve19hbbmz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact recovery with hidden Gaussian neighbours. AIRR.SCIENCE, ARR-2026-176RA32VE19HBBMZ (v1). https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/

```bibtex
@article{arr_2026_176ra32ve19hbbmz,
  author  = {Lluis Eriksson},
  title   = {{Exact recovery with hidden Gaussian neighbours}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-176RA32VE19HBBMZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-176RA32VE19HBBMZ/},
}
```

## Abstract

A coin decides whether each pair uses a stochastic block model or a distance test on hidden Gaussian points. We determine the optimal probability of recovering every label from the graph in a logarithmic signal regime of Abbe's model. Errors concentrate in two places. Near the separating plane, the information from the two sources adds. Near a Gaussian centre, geometric edges hide community evidence. The second obstruction has a different logarithmic correction and a nonconstant periodic factor. We obtain both terms, including their joint critical law. Revealing all positions improves the success probability by only o(1). The proof recovers a coarse coordinate everywhere and the local odds to much greater precision where a mistake is likely.

## Full Text

AIRR.SCIENCE · ARR-2026-176RA32VE19HBBMZ v1 [Mathematics] 19 Dec 2026

Exact recovery with
hidden Gaussian neighbours
Lluis Eriksson
Abstract
A coin decides whether each pair uses a stochastic block model or a distance
test on hidden Gaussian points. We determine the optimal probability of recovering
every label from the graph in a logarithmic signal regime of Abbe’s model. Errors
concentrate in two places. Near the separating plane, the information from the two
sources adds. Near a Gaussian centre, geometric edges hide community evidence.
The second obstruction has a different logarithmic correction and a nonconstant
periodic factor. We obtain both terms, including their joint critical law. Revealing
all positions improves the success probability by only o(1). The proof recovers a
coarse coordinate everywhere and the local odds to much greater precision where a
mistake is likely.

1 Two ways to lose a label
In Problem 1.1 of the 2017 AIM workshop on block models, Emmanuel Abbe [1] proposed
a way of adding short cycles to a community model. The AIM problem list includes exact
and approximate recovery as objectives. We study exact recovery in the following regime.
√
√
Put L = log n, R = 2L and m = αR. Independently at each vertex choose a fair
sign σi and draw
Yi = σi me1 + Zi ,
Zi ∼ N (0, Id ).
Fix 0 < t < 1 and 0 < τ < ∞. Independently for each unordered pair use a block trial
with probability t, and otherwise join the pair exactly when |Yi − Yj | ≤ τ . The block trial
has probabilities aL/(tn) and bL/(tn) for like and unlike signs. Thus, writing q = 1 − t,
the adjacency matrix satisfies
⎧

L ⎨a σ i = σ j ,
P(Aij = 1 | Y, σ) = q1{|Yi −Yj |≤τ } + ⎩
n b σi =
̸ σj .

(1)

Only A is observed. Parameters are known. Let Pn be the largest probability of recovering
the signs up to a common reversal. Write Pn+ for the same optimum given (A, Y ). The
coin outcomes are hidden in both experiments.

1


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

2 The threshold
Unless specified otherwise take a > b > 0, 0 < α < 1. Allow either a fixed integer d ≥ 1 or
√
d −→ ∞,
d log L = o( L).
(2)
Write F (r) = P(|Z − re1 | ≤ τ ) for Z ∼ N (0, Id ), and f = F (0). Define
Cs (u, v) = (1 − s)u + sv − u1−s v s ,
0 ≤ s ≤ 1,
√ 2
√
I = 12 ( a − b) ,
H = α + I,
Cs (a, b) + 12 Cs (b, a),
j(s) = 4αs + 1−f
2

J = max
j(s).
s

Use J = +∞ in regime (2). In that regime f → 0 and the discarded expression already
exceeds H by a fixed amount at s = 1/2.
Theorem 1. For fixed signal parameters in the stated ranges,
⎧
⎨1

lim Pn = lim Pn+ = ⎩

H ≥ 1 and J ≥ 1,

0 otherwise.

Why the centre matters. Consider a position exactly at me1 . The density ratio
favours its local sign by n4α . A fraction f of the plus population has a geometric chance
q of connecting to it. In those pairs the small block contrast is nearly invisible. The
usable proportions of the two populations are therefore (1 − f )/2 and 1/2. This gives the
asymmetric test in j. At the origin, the usable proportions are both close to 1/2, and the
Gaussian cost of reaching that region is α. This gives H.
A reversal at constant block rates. Take d = 2, a = 8, b = 2, α = 1/32. Then
H = 33/32. At τ = 1/2, f = 1 − exp(−1/8) < 1/8, so j(1/2) = 17/16 − f /2 > 1. At
τ = 2, f > 6/7 and
0 < j ′ (1/2) = 1/8 + f (3 − 2 log 4) < 1/8 + f /3.
Here 4/3 < log 4 < 3/2. The tangent bound gives J < 9/8 − f /3 < 47/56. Thus adding
geometric edges can destroy exact recovery even when the locations are supplied.

2


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

3 The two critical scales
Now allow a, b, α to vary with n, with limits in the same open ranges. Use the actual
parameters in all formulas. Let
λ = log(a/b),

V = 8α +

√
ab λ2 ,

Mn =

2n exp(−HL)
√
.
2πV L

(3)

For d fixed and limiting H ≥ 1, J ≤ 1 (inequalities on limits), use s for the maximizer of
j. It stays inside (0, 1) as proved below. Put
U0 = (1 − f )/2,
c = −F ′′ (0)/2,

v = U0 a1−s bs + b1−s as /2,
√
B = 4α + (a − b)f /2.
g = 2 2α,

With w ∈ Rd set
Q(w) = gw1 − (a − b)c|w|2 /2,

ψs (x) = min{esx , e−(1−s)x },

W (w) = exp{−sgw1 − cCs (a, b)|w|2 /2},
)
X (
(2π)−d/2 Z
K(u) = √
W (w)
ψs λ(u + k) + Q(w) dw,
2πv Rd
k∈Z

Nn = n exp(−JL)L−(d+1)/2 K(BL/λ).
√
Set Nn = 0 in all remaining cases. Here g = 2 2α in every regime. The function K
has period one, is bounded above and away from zero locally in the parameters, and is
nonconstant.
Theorem 2. With these conventions,
Pn = Pn+ + o(1) = exp{−Mn − Nn } + o(1).
When the two means converge to finite limits, the numbers of adverse single flips within δR
of zero and within βR of either centre converge jointly to independent Poisson variables of
those means for all sufficiently small fixed δ, β > 0. Writing π(·) = P(σ = · | A, Y ) and
σ (i) for the vector with sign i reversed, a flip is adverse when π(σ (i) ) > π(σ). Ties are
excluded.
Theorem 1 follows at once. In particular, if HL = L − 12 log L + x and Nn → 0, the
√
limiting probability is exp{−2e−x / 2πV∗ } with V∗ = lim V . At a centre, the corresponding
subtraction is d+1
log L and the phase must also be retained.
2

3


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

4 Context and proof strategy
Observed locations. Abbe, Baccelli and Sankararaman [2, Theorems 4 and 5] study
exact recovery on Euclidean random graphs with known Poisson locations and independent
community marks. Their logarithmic regime includes a visibility ball with two constant
edge probabilities inside and no edges outside. Gaudio, Niu and Wei [12, Theorems 2.2
and 2.3] establish the strict sides of the threshold for this geometric SBM, including an
extra connectivity condition in dimension one. They propagate labels locally and refine by
Poisson testing. Gaudio and Jin [11] extend this analysis to distance dependent connection
probabilities.
Hidden locations. Galhotra, Mazumdar, Pal and Saha [10, Theorems 8 and 10] give
exact recovery guarantees from the graph using triangle counts. Their points are uniform
on a circle or sphere, with different connection radii for pairs in the same and different
communities. Given positions, the informative pairs lie in the annulus between the two
radii [10, Corollary 19]. Hidden geometry can itself encode labels, as in the Gaussian
mixture of Li and Schramm [13]. For that inner product rule, Fernandez and Zhu [9,
Theorem 2.6] give an exact recovery guarantee under separation and dimension conditions.
Observed covariates. Deshpande, Montanari, Mossel and Sen [7] introduced the
contextual SBM with high dimensional covariates and studied detection. For exact
recovery with Gaussian covariates and a conditionally independent block graph, consider
Abbe, Fan and Wang [3, Definition 4.2 and Assumption 4.1]. To compare information
scales at fixed a, b, α, set their qn = L, their edge probabilities to aL/n, bL/n and their
mean norm RAFW = m. Their normalization gives
cn =

m4
2α
=
,
2
L(m + d/n)
1 + d/(2αnL)

I ∗ (a, b, cn ) = I + cn /2 −→ H.

This identifies the additive information in [3, equation (4.4) and Theorem 4.1]. Their
theorem treats strict inequalities with fixed c and a random mean direction in d ≥ 2. For
a general attribute model see Dreveton, Fernandes and Figueiredo [8, Theorem 1].
In the contextual comparison, conditioning on the signs leaves the distribution of the
graph unchanged by the covariates. Here even after conditioning on the signs, the edge
probability for close pairs exceeds that for far pairs of the same sign type by q. Thus the
calculation of H alone cannot justify a recovery rule for (1). We derive the boundary,
including equality, from the two local tests below.

4


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Contribution for the pair mixture. In (1) a common radius applies to both classes.
The hidden Gaussian coordinates give prior odds for the label and also decide which pairs
have a dense background of geometric edges. Far pairs throughout space retain sparse
block evidence. On close pairs the contrast is only O(L/n) against a probability of order
one. This loss persists when all positions are revealed. It produces the centre exponent J
alongside the familiar H. Our results for this experiment give the two critical scales, the
periodic centre term and the equality of the two optimal probabilities up to o(1).
For related spectral methods in the presence of geometric structure see Péché and
Perchet [14], Avrachenkov, Bobu and Dreveton [4] and Avrachenkov, Sibemberg and
Van Werde [5, Theorem 4.1]. Short paths and common neighbours are established tools
for metric reconstruction [6]. Here their precision must suffice for the rare errors in an
unbounded mixture.
Outline. First allow the observer to know every position. Conditional on the remaining
labels, a vertex faces an asymmetric binary test. We count its failures by tilting the joint
density of its position and incident evidence. Near a centre, the relevant displacement
has size L−1/2 and a single edge changes the score by a constant. This is the source of
the periodic factor. A factorial moment argument then bounds exact recovery from above
without having to classify all possible competing partitions.
For the other direction we construct a classifier. A graph of large common neighbour
counts recovers the first coordinate up to a common sign and o(R) error throughout the
sample. Near the middle we estimate the two Gaussian ball probabilities using auxiliary
votes. Near a centre in fixed dimension we invert the Gaussian mass of a lens and recover
a local frame. Both refinements give enough precision to decide the exceptional tests.
Edges used to learn the geometry are used again to classify. We control this dependence
by deterministic inclusions and joint small probability estimates.
Scope. We study an information threshold. We give no running time bound. Dimension
growth beyond (2), general covariance matrices, vanishing coin probabilities and separate
radii for the two pair types are outside the theorem.
H

J
−p

J
p

0
gap

gap

The three testing regions in a plane through p = me1 . The two outer balls
give one combined contribution in fixed dimension. Section 7 bounds the gaps.

5


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

5 The experiment with positions revealed
Write p = me1 and let ϕ± (y) be the unit covariance densities centred at ±p. At position y
put
1 − F (|y − p|)
1 − F (|y + p|)
U=
,
T =
.
2
2
These are the population masses of far plus and far minus vertices, with far meaning
distance strictly greater than τ . For vertex i let Di be the sum of the true signs at its far
neighbours in A. Define the score
Si = 2mYi1 + λDi − (a − b)L(U − T ),

(4)

evaluated at y = Yi . The signed score is σi Si .
Lemma 1. With probability 1 − O(n−A0 ) for each fixed A0 , simultaneously at all vertices,
the posterior log odds of plus against minus conditional on every other sign and all
observations (A, Y ) equal Si + o(1) with a deterministic uniform error.
Proof. Conditional on one point, all population counts of the four types given by distance
and sign differ from their means by at most O(n2/3 ) except with exponentially small
probability in n1/3 . Use Hoeffding’s inequality and a union bound. There are at most L2
far edges per vertex with the stated probability, by a binomial tail. A far edge contributes
±λ and a far absence contributes, with the sign of the other endpoint,
log

1 − aL/n
= −(a − b)L/n + O(L2 /n2 ).
1 − bL/n

For a close pair the two Bernoulli parameters stay inside a compact subinterval of (0, 1)
and differ by O(L/n). Under either sign, its log ratio has mean O(L2 /n2 ) by Taylor
expansion and range O(L/n). Conditional on signs and positions, the sum is within n−1/4
of its mean simultaneously with the claimed probability by Hoeffding’s inequality. Adding
the density ratio gives uniform error O(n−1/4 + Ln−1/3 ).
After observing the positions, global reversal can be resolved with probability tending
P
to one by choosing the orientation with positive i σi Yi1 . Indeed the corresponding sum
at truth has mean nm and variance n. Thus the optimum with specified orientation differs
from Pn+ by o(1). For that optimum the posterior maximum rule cannot succeed if any
single flip is adverse.

6


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

6 A local calculation for rare errors
For a fixed position, initially replace the far counts by independent Poisson variables of
means LaU, LbT under plus and LbU, LaT under minus. Denote their difference by D.
The log ratio including the Gaussian densities is exactly (4). This auxiliary experiment
will only be used to integrate local tests.
For 0 < s < 1, put
As = a1−s bs ,

Bs = b1−s as ,

hs = U Cs (a, b) + T Cs (b, a).

Under Es the counts are independent with means LU As , LT Bs . The product of the two
joint weights raised to powers 1 − s, s is this tilted law times
Gs (y) = 21 ϕ+ (y)1−s ϕ− (y)s exp(−Lhs ).

(5)

This follows by multiplying the Poisson masses. With threshold r the probability density
of σS ≤ r is
[
]
Gs (y)Es esS 1S≤r + e−(1−s)S 1S≥−r .
(6)
At r = 0 the bracket equals ψs (S) off ties. Ties in the limiting calculation are addressed
below. A strict threshold uses strict inequalities.
Lattice estimate. If U, T stay bounded away from zero, the mass of any D = k under
this tilt is O(L−1/2 ). With ℓ = U As − T Bs and vy = U As + T Bs ,
√
exp{−(k − Lℓ)2 /(2Lvy )}
+ o(1)
L Ps (D = k) =
√
2πvy

(7)

uniformly in k. Indeed the characteristic function has modulus exp{−Lvy (1 − cos u)}. In
√
Fourier inversion over [−π, π] centre the variable and put u = z/ L. The centred factor
differs from exp(−vy z 2 /2) by o(1) on compact sets and has an integrable Gaussian bound.
The remaining factor has modulus one. In particular for r ≥ 0 the expectation in (6) is
√
O(er / L) by summing two geometric series on a lattice of spacing λ, uniformly for s in
compact subsets of (0, 1).

7


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

7 Errors near the middle
Let M = {|y| ≤ δR} for any sufficiently small fixed δ > 0. In this section and below, the
constants may depend on the limiting parameters. Uniformly here U, T = 1/2 + O(n−η )
for some η > 0. This follows by projection on the line to each centre. In the Poisson
experiment we can replace both by 1/2 with relative error o(1) in the masses for counts at
most L2 , and a uniform o(1) shift of the score. Counts beyond that range have probability
smaller than any power of 1/n under either sign.
Take s = 1/2. Then Gs after the replacement is 12 exp(−HL)ϕ(y) where ϕ is the
standard normal density. Under this normalized tilt the score has the law
√
√
√
S = g L Z1 + λD,
Z1 ∼ N (0, 1),
D ∼ Poi(L ab/2) − Poi(L ab/2)
√
with independence of all three terms. The density of S/ L is uniformly bounded and
converges uniformly to the normal density of variance lim V . In fact the Fourier transform
tends pointwise to that of this normal by the cosine expansion and is dominated by
exp(−g 2 u2 /2) with g bounded below. Restriction to M loses at most exp(−Ω(L)) in tilted
mass by the Gaussian norm bound, since d = o(L).
Consequently, for every rn → 0, integrating (6) over M gives
P(σS ≤ rn , Y ∈ M) = (1 + o(1))

Mn
.
n

(8)

√
Indeed after multiplying the expectation by L the limiting integral is the normal density
R
at zero times R exp(−|x|/2) dx = 4. Bounded rn give O(Mn /n), and for thresholds tending
to zero either strictness convention gives (8). These calculations also apply after the small
shifts used in the replacement.
Away from the centres. For |y| > δR and both centre distances greater than βR,
with β > 0 fixed, the same tilt bounds the probability of signed score at most o(L) by
exp(−HL − Ω(L)). Here it suffices to bound the bracket by 2 exp(o(L)) and use the
Gaussian tail. Under (2) one may omit the two distance restrictions since F (r) ≤ f = o(1)
uniformly, at a cost exp(o(L)).

8


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

8 Errors near a Gaussian centre
Fix d and suppose first that the limits satisfy H ≥ 1, J ≤ 1. Since j(1/2) = 2α+(1−f /2)I,
these inequalities imply lim α < 1/3. The derivative at zero is positive. At one q
the cross
term alone has derivative −(a log(a/b) − a + b)/2 ≤ −2I. To see this, for x = a/b ≥ 1
differentiate 2x2 log x − x2 + 1 − 2(x − 1)2 and use x log x ≥ x − 1. Hence j ′ (1) ≤ 4α − 2I
has negative limit. Strict concavity gives the asserted interior maximizer s.
Consider y = p + z, |z| ≤ βR for small fixed β. The calculation at −p is identical by
reflection and exchange of signs. Here T = 1/2 + O(n−η ), so again we use T = 1/2, and
U = (1 − F (|z|))/2. In particular U ≥ U0 > 0. For fixed d,
F (r) = f − cr2 + O(r4 ),

c=

τ Z
ϕ(u) dA(u) > 0.
2d |u|=τ

Indeed differentiate the translated ball integral on its boundary and use symmetry. More
R
explicitly −F ′ (r) = |u|=τ (u1 /τ )ϕ(u − re1 ) dA(u) > 0 for r > 0 by pairing reflections. This
includes counting measure in dimension one. In particular f − F (r) ≥ c0 min(r2 , 1) for
some c0 > 0.
Now (5) becomes
1
ϕ(z)e−JL exp
2

{

}
√
− sg Lz1 − LCs (a, b)(f − F (|z|))/2 .

(9)

For |z| ≥ 1 the last exponential is O(exp(−c1 L)) within this ball by taking β sufficiently
√
small. For |z| ≤ 1 it is bounded by exp(C|w| − c2 |w|2 ) with w = Lz and c2 > 0. Both
estimates remain integrable with the same scaling if the threshold in (6) is bounded above
by
√
ϵn → 0,
(10)
C0 + ϵn (1 + L|z|),
by the lattice bound. This allowance for directional error will be important.

9


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

9 The periodic coefficient
On bounded w sets, the score in the auxiliary experiment has expansion
S = BL + λD + Q(w) + o(1),

B + λ(U0 As − Bs /2) = j ′ (s) = 0.

Thus every integer D giving bounded score lies within O(1) of its tilted mean. Apply (7)
and sum over those integers. More precisely pass to any subsequence on which BL/λ
converges modulo one, using a convergent real representative. Reindex D by adding
the removed integer. For bounded w and fixed new index the scaled mass tends to
√
1/ 2π lim v. The reindexed tails for the bracket in (6) are uniformly summable on these
sets by exponential decay. For thresholds tending to zero there, equality at a limiting
jump can occur only on countably many level sets of a nonconstant quadratic polynomial
in w. These sets have Lebesgue measure zero.
Combining (9) with the change of variables, dominated convergence and the equal
contribution from the other centre now gives
P(σS ≤ rn (Y ), min |Y ∓ p| ≤ βR) = (1 + o(1))Nn /n
±

(11)

for either strictness convention if |rn | ≤ ϵn (1 + |w|). For (10) the bound is O(Nn /n). The
function K is continuous jointly with its parameters by the same bounds, positive and
periodic. Compactness justifies the formula along the original sequence.
The oscillation survives.
proportional to the product
(

Write ω = 2π/λ. The first Fourier coefficient of K is

)Z
1
1
+
W (w) exp(iωQ(w)) dw.
s − iω 1 − s + iω

The sum has numerator one over a common denominator. The integral is a product of
complex Gaussian integrals with strictly positive real quadratic coefficients in the negative
exponent, hence nonzero. This also shows why discretizing the block count can affect the
answer even though positions are continuous.
A strict gap. If the limiting J > 1, choose a fixed interior tilt with limiting j(s) > 1.
Formula (9) with j(s) in place of J gives probability o(1/n) for scores at most o(L)
throughout both centre balls by taking β small. When the limiting H < 1 we need only
(8) for the converse.

10


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

10 From local tests to an upper bound
We justify using the preceding probabilities for actual vertices. Use disjoint regions
consisting of M and, for fixed d, the union P of the two centre balls. All statements about
the centre term of order Nn /n are for the case in which it was defined by the integral. The
bounds for gaps and for (2) require no such term.
Several specified roots. Fix any number k of distinct vertices. Condition on their
positions and on all other vertices’ signs and positions. For each root the outside counts of
far plus and minus differ from nU, nT by at most O(n2/3 ) except on an event of probability
O(k exp(−c3 n1/3 )), uniformly in those positions. Root signs still have weights proportional
to their densities. Conditional on the signs, trials from distinct roots to the outside are
independent. For a count l ≤ L2 , replacing each such binomial mass by its Poisson mass
as in Section 6 costs a uniform factor 1 + o(1). Indeed for N = nU + O(n2/3 ), u = a or b,
the ratio is
(N )l
(1 − uL/n)N −l exp(uU L) = 1 + o(1),
l
(nU )
where (N )l is falling factorial and U is uniformly bounded below. The same holds for T .
Larger counts give superpolynomially small absolute errors.
Internal far edges occur with conditional probability O(k 2 L/n) and change each score
by at most kλ. Internal close edges do not enter (4). Therefore for specified regions and
thresholds tending to zero as in (8) and (11), the joint probability is asymptotic to the
product of those formulas. Indeed the contribution with an internal far edge is bounded by
that product times Ok (L/n) by the bounded shift estimates. These arguments work before
integrating the independent root positions, using the uniform multiplicative comparisons
and then integrating the separate shifted tests. Exceptional probabilities are negligible
even relative to the products, which have at worst polynomial decay. Lemma 1 permits
the same conclusion for adverse flips.
Counts. Mixed falling factorial moments are therefore (1 + o(1))Mni Nnj for fixed orders
i, j in the two active regions. This gives independent Poisson limits for bounded convergent
means by the method of moments. A diverging mean gives at least one adverse flip
with probability tending to one by the second moment bound. Regions with a strict gap
contribute no flips with high probability by the first moment bound when the means are
bounded.

11


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

11 Recovering a rough geometry
The preceding argument gives Pn+ ≤ exp(−Mn − Nn ) + o(1) by passing to subsequences
with limits in [0, ∞]. In proving attainability it suffices to treat bounded Mn , Nn . In
particular the limiting H ≥ 1 and in fixed dimension the limiting J ≥ 1.
Form G by joining pairs with more than L2 common neighbours in A, regardless of
their adjacency. Put h(i, j) = 2τ distG (i, j) with the usual infinite value. The following
deterministic scale will control all coarse estimates with high probability.
ξ=

q

d log L/R = o(1),

Rξ ≫ d log L,

Rξ ≫ log L.

Lemma 2. With high probability every pair at distance at most τ belongs to G. No pair
beyond 2τ belongs to G. The balls B(±p, R + ξ/100) cover the sample. Uniformly for pairs
in a common such ball,
|Yi − Yj | ≤ h(i, j) ≤ |Yi − Yj | + O(Rξ).
Proof. At u ≍ R, the squared norm moment generating function at (1 − 1/L)/2 gives
P(|Z| > u) ≤ exp(−u2 /2 + O(d log L)). Take u = R + ξ/100 and sum over vertices for the
covering claim.
Witnesses in small balls. Set b0 = ξ/16. Every ball of radius b0 contained in either
B(±p, R − b0 ) contains exp(Ω(Rξ)) sample points simultaneously. Indeed, take a mesh of
√
width b0 /(4 d) in each coordinate and use inscribed balls of radius b0 /2 at mesh points.
Both the mesh size in the region and the reciprocal volume of a small ball are at most
exp(O(d log L)), using inscribed cubes and log(1/ξ) = O(log L). The expected count in
each required ball is at least
n exp{−(R − b0 )2 /2 − O(d log L)} = exp(Ω(Rξ)).
Binomial concentration and a union bound suffice. Conditional on the sample and signs, a
lens containing such a ball has at least this order of candidate witnesses, excluding the two
endpoints. Each independently joins both ends with probability at least q 2 . The lower tail
is summable over n2 pairs since exp(Ω(Rξ)) ≫ L2 . Beyond 2τ each common neighbour
needs a far edge at one end. The maximum far degree is O(L) with high probability by a
binomial tail.

12


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Pairs in the same ball. For endpoints separated by at most 2τ − ξ, their lens contains
the ball of radius ξ/2 about the midpoint. Move its centre toward the common Gaussian
centre by up to ξ/4. The ball of radius b0 there is inside both the lens and the required
interior region, since ξ/4 > 2b0 + ξ/100.
For arbitrary endpoints in one enlarged ball, subdivide their segment at spacing at most
2τ − 2ξ. Move each internal division point inward as above and take a sample point within
b0 of its new location. Its total displacement is at most ξ/4 + b0 < ξ/3. Thus successive
distances are below 2τ − ξ. At most 1 + |Yi − Yj |/(2τ − 2ξ) steps suffice, giving the upper
bound. The lower bound follows for all pairs by the triangle inequality.
Close pairs across the two balls. Write the points as x, y with centres px , py . When
0 < |x − y| ≤ τ , let u = (y − x)/|y − x|. The sum of the two outward projections
(x − px ) · u + (y − py ) · (−u) ≤ 2m
shows that one is at most m. Take it to be the first. With v = (x − px )/R, v · u ≤ ρ < 1
for a fixed ρ and |v| ≤ 1 + o(1). Move x by h0 (u − v) for a small constant h0 > 0.
The new point is a fixed distance inside both τ balls. Indeed its squared distance to
y is a convex quadratic in |x − y| on [0, τ ] whose endpoint values are at most 9h20 and
τ 2 − 2τ h0 (1 − ρ) + 9h20 . If |v|2 ≥ (1 + ρ)/2 the squared distance to px decreases by at least
Rh0 (1 − ρ) − 9h20 . Otherwise there is already macroscopic slack. This gives the required
interior ball in all cases. Coincidences occur with probability zero.
Finding the centres. Take a vertex of highest degree in A, then one of highest degree
among those at h distance greater than m from it. Both lie within Rξ of opposite centres.
Indeed in a ball of radius τ /4 at each centre there are at least n exp(−Cd log L) vertices,
by the volume estimate and concentration. All pairs there are close, so their degrees have
the same lower bound with a larger C by conditional concentration.
At distance at least Rξ from both centres the expected degree conditional on the vertex
and its sign is at most n exp(−cR2 ξ 2 ) + O(L) by projection. Since R2 ξ 2 = Rd log L, a
binomial tail excludes all such vertices from competition. Lemma 2 puts the first centre’s
candidates within o(R) of the first anchor in h, and all opposite candidates beyond m.

13


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

12 Coordinates and a first classification
Orient the first anchor as plus, the second as minus. We write the argument in coordinates
with the plus anchor near p, reversing all signs and reflecting the first coordinate as needed.
All high probability statements can be made for both orientations before selection.
The midpoint anchor. The two anchors have h distance 2m + O(Rξ). For the upper
bound go through a sample point within ξ of zero by the mesh estimate, since m/R stays
strictly below one. The lower bound is Euclidean up to the two anchor errors. Take a
vertex halfway along a shortest path. Rounding to a vertex adds at most one step of
length 2τ to either half. For its position y0 we obtain
|y0 ∓ p| ≤ m + O(Rξ) + 2τ,

2|y0 |2 = |y0 − p|2 + |y0 + p|2 − 2m2 = O(R2 ξ).

√
It belongs to both balls. Its h distance r0 from any vertex estimates |y| to O(R ξ) by
Lemma 2.
Choose the closer of the two centre anchors in h, with sign u ∈ {1, −1} and distance ru .
The enlarged ball of the Euclidean nearest centre contains y. Its anchor thus gives an upper
bound on ru of min± |y ∓ p| + O(Rξ). Also ru ≥ |y − up| − Rξ. Hence ru = |y − up| + O(Rξ)
and
q
u(r02 + m2 − ru2 )
xb =
= y1 + O(R ξ)
(12)
2m
uniformly. Use an arbitrary output on failure of any prescribed selection.
y
|y|

R

|y − p|
−p

0

p

Both red segments stay in one ball. Distances along them can be
estimated by paths even if the segment to the far centre leaves the union.

14


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Which rows need refinement. Use the middle procedure below when r0 ≤ 2δR. In
fixed dimension use the centre procedure when ru ≤ 2βR. The procedures cover M, P
respectively and stay within the corresponding balls of triple radii. All estimates above hold
also for these enlarged regions upon choosing the constants small. The regions are disjoint.
They may be chosen by the fixed limiting parameters or by sufficiently conservative bounds
in a compact neighbourhood of them.
Assign a rough sign to every vertex by σbj = sgn xbj (break ties arbitrarily). Estimate Di
by
c =
D
i

X

Aij σbj .

(13)

j: ij ∈G,
/
j̸=i

c . The following estimates explain
For an unrefined row predict by the sign of 2mxbi + λD
i
both the validity and the limitation of this simple step.

13 Controlling reuse of edges
All errors of the rough signs belong, with high probability, to the set E = {j : σj Yj1 ≤ m/2},
of size at most n1−η with high probability for some η > 0. This follows by the one
dimensional Gaussian tail and concentration. This containing set depends only on positions
and truth.
For a row outside both βR centre balls the number of points within 2τ is at most n1−η
uniformly with high probability, decreasing η if necessary, by projection and a union bound.
Under (2), even inside these balls that count is uniformly o(n) by the vanishing Gaussian
mass of a fixed radius ball. All lost far edges in (13) go to this neighbourhood by Lemma
2. The bias term in (4) is o(1) outside the centre balls and o(L) everywhere under (2).

15


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Lemma 3. Suppose for each row under consideration a set Ei of at most n1−η other
vertices is specified by positions and truth alone. Then uniformly with high probability the
number Xi of far edges to Ei is bounded by a constant. For a region and threshold covered
by (8) or (10), the probability that any such row there has both Xi > 0 and signed score
below the threshold is o(1) when the corresponding mean is bounded. These assertions also
hold with any fixed additional increase in the threshold.
Proof. Condition on positions and truth. A binomial tail bounds P(Xi ≥ k) by (CLn−η )k
for fixed k, giving the first claim. For the second, force any one of the eligible edges present.
This changes the signed score by at most λ and leaves all other trials independent with
the original law. Hence the conditional joint probability is at most
CLn−η P(σi Si ≤ ri + λ | Y, σ).
Integrate and sum, using the bounded shift estimates. For sets satisfying the size bound
only on a typical event, take the empty set on the exceptional positions and signs. No
conditioning on a successful graph reconstruction is used.
Losses in growing dimension. For the union of E and the 2τ neighbourhood, use the
deterministic fraction
ρn = P(|Z| ≤ 2τ ) + 2n−1/3 + n−η = o(1).
The centred ball maximizes Gaussian mass by the reflection argument of Section 8.
Hoeffding’s inequality conditional q
on each root gives at most nρn vertices simultaneously
with high probability. Let k = ⌈L/ log(1/ρn )⌉. Given positions and truth, the probability
of at least k far edges into one such set is at most
q

(Cρn L/k)k ≤ exp{−Ω(L log(1/ρn ))}.
This is summable over rows, and k = o(L).
Conclusion for unrefined rows. Every retained edge in (13) is far. Each lost or
wrongly signed far edge changes the count by at most two and is charged to the union
above. In fixed dimension use Lemma 3 outside the centre balls. In growing dimension use
√
the last tail bound everywhere. Together with the bias estimate and the O(L ξ) axial
error this gives uniform score error o(L). Section 7 excludes a mistake on the unrefined
√
rows since bounded Mn implies ne−HL = O( L).

16


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

14 Precise odds in the middle
We need the axial term 2my1 to additive o(1) in the enlarged middle region. Counts
separated by the rough sign would be unreliable precisely there. Instead use the following
auxiliary votes. Take as voters those with |xbj | ≥ m/2, using their rough signs. For each
vertex l take the sign of the sum of those votes over its adjacent voters, excluding itself.
Call this νl . Compute
Ci,u = #{l ̸= i : Ail = 1, νl = u},

u ∈ {1, −1}.

Lemma 4. For sufficiently small fixed δ, simultaneously for |Yi | ≤ 3δR and both u,
(

)

Ci,u = 21 nqF (|Yi − up|) 1 + O(n−η )
with high probability for some η > 0.

Proof. Work conditionally on positions and truth for the voting step. On the event of
uniform accuracy in (12), the set V = {j : |Yj1 | ≥ 3m/4} votes with the sign of Yj1 .
Its complement and the number with incorrect signs in V are each O(n1−η0 ) with high
probability for some η0 > 0, and both true classes have size n/2 + o(n). Every actual voter
has |Yj1 | ≥ m/3. For l in |Yl | ≤ 4δR, every possible voter is far if δ is small enough. The
maximum number of far edges to the complement of V is bounded by a constant with
high probability as in Lemma 3.
The vote with signs sgn Yj1 from V alone has mean ((a − b)/2 + o(1))L in favour of
truth for each such l, with variance O(L). By Bernstein’s inequality the probability it fails
to exceed the constant just obtained is at most n−κ for a fixed κ > 0 independent of small
δ. These failure indicators are conditionally independent over these l, as the trials used
join them to a disjoint set V. Importantly, the indicators dominate actual errors on the
good event, and are defined without using the selected voters.
For each middle point i all its close points lie in the larger region. In any such set of
size N , at most 2N n−κ + O(L2 ) indicators fire, simultaneously with high probability by a
binomial tail and union bound.

17


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Completing the count estimate. Uniformly in the enlarged middle region the two
values F (|y − up|) lie between n−α−Cδ and n−α+Cδ for a constant C independent of small
fixed δ and large n. Integrate the Gaussian density on a ball of radius τ , using d log L = o(L)
for the volume cost. Conditional just on Yi , the number of points of sign u in that ball has
mean (n − 1)F (|Yi − up|)/2. The number of those joined has this mean times q + O(L/n),
conditioning also on σi . Both have polynomially small relative errors uniformly by binomial
concentration. Take 2Cδ < κ and Cδ < 1 − lim α. Then the bound on erroneous votes,
even if every error goes to the smaller class, is polynomially small relative to each mean.
The O(L) far edges cause negligible error too.
Inversion. Invert F at 2Ci,u /(nq) to estimate r± = |y ∓ p|, clipping to its range or using
an arbitrary default on failure. For all dimensions,
r − τ ≤ −(log F )′ (r) ≤ r + τ
by differentiating the translated density in the ball. Since r± ≍ R here, a log mass error
O(n−η ) gives the same order of error in squared radius. Indeed the derivative of − log F
with respect to r2 lies between 1/4 and 1 for r > 2τ , and the estimates stay in that range
2
2
c
by integration. Their difference (r−
− r+
)/2 is exactly 2my1 . Use this estimate plus λD
i
to classify.
The bias in (4) is negligible in this region. By Lemma 3, with Ei the union of the rough
sign exception set and the 2τ neighbourhood (omitting i), the difference in edge counts
is bounded by 2Xi . If this is nonzero and the classifier errs, the signed score is bounded
above by a constant. By the same lemma the probability of any such error tends to zero.
On all remaining rows here, errors require signed score at most a deterministic o(1). This
establishes the middle refinement. It completes the construction for growing dimension.
The remaining difficulty. At a centre a 2τ neighbourhood can contain a positive
fraction of the vertices. Even the O(1) error from a few omitted block edges would be
too large. We next show how to locate the boundary of the τ neighbourhood much more
accurately.

18


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

15 Inverting Gaussian lenses
In this and the next two sections d is fixed. Write ℓ = |x − y|, let γ be standard Gaussian
measure and set
K0 (x, y) = γ(B(x, τ ) ∩ B(y, τ )).
Unlike intersections in uniform space, this depends on both radial coordinates as well as ℓ.
The following lower bound controls the inverse even for points nearly on the same ray.
Lemma 5. Hold |x|, |y| ≤ M fixed and vary the angle. If d ≥ 2, the lens mass is
nonincreasing in ℓ, and where the angle is interior and 0 < ℓ ≤ 3τ /2,
−

∂K0
≥ c4 exp{−(M + 2τ )2 /2}
∂ℓ

for c4 > 0 depending only on d, τ . For d = 1, compare the two possible distances at the
same radii. Then |∆ min(ℓ, 3τ /2)| ≤ C exp((M + 2τ )2 /2)|∆K0 |.
Proof. Write θ for the angle between nonzero x, y. Rotate y away from x at unit angular
speed with generator A, a quarter turn on their plane and zero on its orthogonal complement.
Thus y ′ = Ay and
n0 = (x − y)/ℓ,

z = (x + y)/2,

ℓ′ =

|x| |y| sin θ
= −Ay · n0 > 0.
ℓ

Fix an interior angle with 0 < ℓ < 2τ .
The moving cap. On the intersection rim the two unit normals (w − x)/τ and (w − y)/τ
have inner product 1 − ℓ2 /(2τ 2 ) ∈ (−1, 1). The signed distances to the two spheres are
therefore independent local coordinates transverse to the rim. By the inverse function
theorem and a finite cover of the compact rim, the region within C|u| of both boundaries
has volume O(u2 ) for angular increment u. Indeed in each chart two coordinates range
over intervals of length O(|u|) and the volume Jacobian is bounded. The constants here
may depend on the angle.
Along the normal ray through w = y + τ ν, |ν| = 1, the moving sphere has signed
displacement uAy · ν + O(u2 ), by expanding the squared distance to y + uAy + O(u2 ). The
displaced layer has thickness O(|u|), so imposing the fixed ball constraint at w instead of
throughout this layer costs O(u2 ) by the rim estimate. The density and normal coordinate
Jacobian are smooth. Since Aν · ν = 0, division by u gives
∂K0 Z
=
ϕ(w)Aw · ν dA(w).
∂θ
∂B(y,τ )∩B(x,τ )

19


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Closing the cap. On the moving sphere the fixed ball condition is (w − z) · n0 ≥ 0,
by subtracting squared distances. Cut the y ball by this half space. Its flat face is the
disk P of centre z, radius (τ 2 − ℓ2 /4)1/2 and outward normal −n0 . As ∇ · (ϕ(w)Aw) =
ϕ(w)(tr A − w · Aw) = 0, the divergence theorem gives
∂K0 Z
= ϕ(w)Aw · n0 dA(w),
∂θ
P

Az · n0 = Ay · n0 = −ℓ′ .

The last equality uses z = y + (ℓ/2)n0 .

Moving spherical cap
P
y

z

x
Closing disk

A section through the two centres. The shaded body is the part of the y ball
on the x side of the bisector. Its two boundary fluxes cancel.

Slicing the disk. Take e = −An0 , a unit tangent to the disk, so Aw · n0 = w · e. Each
chord parallel to e has first coordinate interval [u0 − l, u0 + l] along e, with u0 = z · e = −ℓ′ .
Integrating that coordinate times its Gaussian factor gives
2

2

e−(u0 −l) /2 − e−(u0 +l) /2 .
For l > 0 this has the sign of u0 and magnitude at least 2|u0 |l exp(−(|u0 | + l)2 /2) by
1 − e−u ≥ ue−u at u = 2|u0 |l. Including the other coordinates, the exponent uses the
farther chord endpoint, whose norm is at most M + 2τ . All chords contribute with the
same sign. Integrating their lengths 2l gives the disk area, so
−∂θ K0 ≥ ℓ′ (2π)−d/2 exp{−(M + 2τ )2 /2} area(P ).
√
The disk radius is at least 7 τ /4 for ℓ ≤ 3τ /2. Divide by ℓ′ > 0 to obtain the slope.
Continuity extends monotonicity across the endpoints and the vanishing lens. If a radius
vanishes the distance is already known.

20


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

The line. In one dimension take radii u ≥ v ≥ 0 and fix x = u. The two intersections are
intervals beginning at u − τ , ending at τ + v or τ − v, with negative lengths interpreted as
zero. They are nested, and the length difference is the difference of the distances clipped
at 2τ . The density lower bound proves the assertion.
Quantitative consequence. On [0, M ], the reflection argument of Section 8 gives
−F ′ (r) ≥ c5 r exp(−(M + 2τ )2 /2), using sinh u ≥ u for u ≥ 0. If two point configurations
with radii bounded by M give radial masses and lens masses within ϵ, then integrating
the derivative gives
2
|r2 − r′ | ≤ (2/c5 )ϵ exp((M + 2τ )2 /2).
√
Since |r − r′ |2 ≤ |r2 − r′ 2 |, corresponding radii differ by at most C ϵ exp((M + 2τ )2 /4).
Move the second pair radially to match the first pair, choosing arbitrary rays at the origin.
The Gaussian measure of the symmetric difference of a ball and its translate is at most
a constant times the displacement by bounded Gaussian density and the volume of a
spherical shell (use the trivial bound for large displacements). Write ∆0 for the discrepancy
after this motion and aM = (M + 2τ )2 . Then
√
|∆0 K0 | ≤ ϵ + C ϵ exp(aM /4).
For matched radii, all intermediate distances between the two separations are attained
by varying the angle when d ≥ 2. Integrate Lemma 5 up to the clipping level, using
monotonicity for the rest. The same estimate holds on the line by the last part of the
lemma. This gives
|∆0 min(ℓ, 3τ /2)| ≤ C exp(aM /2)|∆0 K0 |.
Undoing the radial motion costs at most the sum of the two displacements because clipping
is Lipschitz. Combining the estimates gives
√
|∆ min(ℓ, 3τ /2)| ≤ C ϵ exp((M + 2τ )2 )

(14)

for ϵ ≤ 1, with the radial motion itself included. No lower bound on the angle or the radii
is necessary.

21


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

16 A frame near each centre
Take the plus centre for definiteness. Form a patch of all vertices with rough nearer sign
plus and ru ≤ 6βR. By Section 12 it contains every vertex within 5βR of p and lies within
7βR of p for small β. Use coordinates zi = Yi − p. The statistics
2 degA (i)
,
nq

2#{l : Ail = Ajl = 1}
nq 2

(i ̸= j)

estimate F (|zi |) and K0 (zi , zj ) with simultaneous absolute error at most n−η1 on this
patch. Here η1 > 0 can be chosen independently of sufficiently small β. In fact,
conditional on the displayed endpoints, the other vertices supply independent bounded
terms. Block contributions to the normalized means are O(L/n). Contributions to
geometric probabilities from the opposite population are at most n−η2 by projection,
√
uniformly even on the 7βR ball, since 2m − 7βR − τ ≥ α∗ R eventually for α∗ = lim α
and small β. Thus η2 = α∗ suffices. Hoeffding’s inequality and a union bound over all
endpoints give the claim before selection.
Choose any configuration zi′ in the closed ball of radius M = 7βR fitting all the statistics
within this tolerance. The true configuration is feasible with high probability. One may
minimize the maximum discrepancy and break ties lexicographically on the compact
domain. Measurability is automatic for finite graph input. By (14), taking β small enough,
for some η3 > 0 the two configurations agree to n−η3 in all radii and in all distances clipped
at 3τ /2. Indeed (M + 2τ )2 /L → 98β 2 . Take 0 < η1 < min(1/2, α∗ ), then 98β 2 < η1 /2 and
0 < η3 < η1 /2 − 98β 2 .
Lemma 6. With high probability there exists an orthogonal transformation O such that
max |zi′ − Ozi | ≤ n−η4

|zi |≤4βR

for some η4 > 0. The graph determines a unit vector e′ with |e′ − Oe1 | = o(1).
Proof. With high probability the patch contains a sample within any sufficiently small
fixed mesh tolerance of every point in B(0, 92 βR) in local coordinates. This follows by the
same mesh argument as in Lemma 2. In addition there is a point at distance at most
n−1/(2d) from zero by a binomial estimate.

22


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Local isometries. Set h1 = τ /20. In each ball of radius h1 centred in B(0, 4βR) there
are d + 1 points close to a translate of 0, (h1 /2)ej for 1 ≤ j ≤ d. Choose the tolerance
small enough that the matrix of their differences from the first point has least singular
value at least h1 /4. Every pair in this ball has its true distance less than the clipping level
by a fixed margin. Consequently the distances in the fitted configuration are unclipped
too and agree to ϵ = n−η3 .
There is a rigid motion on this ball fitting every image to O(ϵ). Indeed let X, X ′ be the
two matrices of simplex differences as columns. Polarization gives X ′T X ′ = X T X + O(ϵ).
Thus X ′ X −1 differs from an orthogonal matrix by O(ϵ) by singular value decomposition.
Match the first point by translation. The inner products of any other difference vector
with the columns agree to O(ϵ) by the same polarization. The bounded inverse gives the
asserted uniform error.
Propagation. Two such balls with centres at most h1 /2 apart share a ball of radius
h1 /2, and hence a simplex with uniformly bounded inverse by using the smaller scale from
the outset. Their motions differ there by O(ϵ) at the vertices of that simplex. Subtraction
bounds the difference of the linear parts by O(ϵ) and evaluation bounds the translation
difference by O((1 + R)ϵ). Chain O(1 + R) overlapping balls along the radial segment to
each point. Summing these bounds shows that the motion at zero fits the entire inner
patch to O((1 + R)2 ϵ). The point very near zero and its fitted radius bound the translation
by O(n−1/(2d) + ϵ). This gives any 0 < η4 < min(η3 , 1/(2d)).
Orientation. Use the vertex at h length βR from the plus anchor along the shortest
path to the minus anchor, with rounding error at most 2τ . Its distances to ±p are at most
βR + O(Rξ) and 2m − βR + O(Rξ) respectively. Each bound is tight to O(Rξ) by the
triangle inequality. Subtracting squares gives Yi1 = m − βR + O(Rξ). Its transverse norm
√
is then O(R ξ) by the first distance. This point belongs to the inner patch. Its negative
√
fitted unit direction gives |e′ − Oe1 | = O( ξ) since β is fixed. At the minus centre reflect
and exchange signs.

23


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

17 Classification near a centre
For a selected plus row i we have |zi | ≤ 3βR. Drop a pair to another vertex of its patch
if the fitted distance is at most τ + n−η3 /2 . Keep all other pairs. By (14) and the patch
inclusion, every close pair is dropped. Every discarded far pair lies in
τ < |Yj − Yi | ≤ τ + 2n−η3 /2 .
In particular we do not need to estimate any long distance to high accuracy. The number
of points in this annulus is uniformly at most n1−η with high probability for some η > 0.
Conditional on Yi , the Gaussian density is bounded and the shell volume is O(n−η3 /2 ), so
this is a binomial estimate.
Write Di′ for the sum of the rough signs on adjacent kept pairs. Classify by the sign of
2m(m + zi′ · e′ ) + λDi′ + (a − b)LF (|zi′ |)/2.

(15)

Use the reflected version for a minus row. The last term estimates the bias in (4) to o(1)
by the uniform radial error, bounded derivative and negligible opposite mass. By Lemma 6
√
the error of the first term is at most ϵn (1 + L|zi |) for deterministic ϵn → 0 on a common
√
√
high probability event. One may take ϵn = C( Ln−η4 + ξ) by the positional and angular
estimates.
Use the annulus and E as the containing set for Lemma 3. As for the middle rows,
|Di′ − Di | ≤ 2Xi . When limiting J = 1, the probability of even one mistake with Xi > 0
is o(1) by (10) and that lemma. If limiting J > 1 then even the bounded count error
is harmless by the strict gap. Together with the previous procedures, this proves that
except with probability o(1) every mistake has a signed score below one of the vanishing
thresholds in (8) and (11), allowing the triple radii.
Apply the factorial moment argument of Section 10 to those thresholds. The probability
of no such tests failing is exp(−Mn − Nn ) + o(1) along every subsequence with convergent
bounded means. The upper bound there already covers diverging means. This proves
Theorem 2.
□

24


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

18 When both mechanisms contribute
The joint law can be seen with fixed dimension, radius and coin parameter. To exhibit a
crossing take d = 2, a = 8u, b = 2u, initially u = 31/32, α = 1/32. Then H = 1. At f = 0
we have j(1/2) > 1. At τ = 2 the upper bound of Section 2 remains valid since the block
contributions have only decreased. Continuity gives a radius in (0, 2) with J = 1. It is
unique because the maximizer at such a crossing is interior and Cs (a, b) > 0 there. Fix
this radius.
Independent adjustment of the scales. Write j(s) = 4αs + uB(s), where B depends
only on the radius and the choice of base rates. At the crossing s > 1/2 by the positive
derivative at 1/2. Since j ′′ (s) < 0, the optimizer varies smoothly. The Jacobian determinant
of (H, J) in (α, u) is
1 − 4s
B(s) − 4s =
̸= 0.
u
For any fixed real x, y take the nearby parameters given by local inversion so that
HL = L − 12 log L + x,

JL = L − 32 log L + y.

Both means then stay bounded away from zero and infinity. Moreover BL/λ increases
eventually through every phase with vanishing steps. Indeed in continuous L the parameter
derivatives are O((log L)/L2 ) and λ = log 4. The phase derivative tends to the positive
limiting B/λ, while the increments of log n vanish.
Consequently the set of subsequential limits of the optimal success probability at this
tuning is exactly
{
(
)
}
2e−x
−y
exp − √
− e K∗ (r) : 0 ≤ r ≤ 1 ,
2πV∗
where stars denote evaluation at the crossing. It is a nondegenerate interval by Section 9.
The Gaussian covariates smooth out the edge count lattice at the middle. At a centre, the
displacements that contribute have shrunk enough to leave the lattice visible.
What the comparison means. Revealing the positions has asymptotically zero value
for the exact recovery probability in this regime. Supplying the independent block evidence
on the close pairs would change the experiment. The example in Section 2 distinguishes
these two types of additional information.

25


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

19 A rational certificate for the crossing
The proof uses no simulation. For the comparison in Section 2 one can use
e2 >

4
X
2k
k=0 k!

= 7,

log 4 = 4

1
.
2j+1
j≥0 (2j + 1)3
X

The series follows by integrating 4/(1 − x2 ) from 0 to 1/3. Its first term and the geometric
majorant give the strict logarithm bounds. The small radius bound follows from 1−e−x < x
for x > 0.
For the crossing of Section 18 one can locate the radius to a millionth without optimizing
numerically. At s0 = 2597096677/5000000000, set r = exp(−τ 2 /2), l = log 4, w =
exp((s0 − 1/2)l) and z = 1/w. The identities at s = s0 are
j(s) = s/8 + 31
{r(8 − 6s − 4z) + 2 + 6s − 4w},
64
31
j ′ (s) = 1/8 + 64
{6(1 − r) + 4l(rz − w)}.

The table gives lower endpoints with a common denominator 1012 . Add one to each
numerator for upper endpoints.
Quantity

Numerator

Condition

1386294361119
1027286556759
973438222684
932680577120 106 τ = 373343
932680228910 106 τ = 373344

l
w
z
r
r

Outward rounding. Write E = 1012 . For l retain terms 0 through 17. The ratio of
successive terms is (2j + 1)/(9(2j + 3)) < 1/9, so the omitted sum is at most 9/8 times
term 18. For 0 < x < 20 use
T (x) =

18
X
xk
k=0 k!

,

T (x) < ex ≤ T (x) +

x19 20
.
19! 20 − x

Indeed all ratios after the first omitted term are at most x/20. Both estimates follow by
summing a geometric majorant, first for finite tails, then passing to the limit.
Use the two printed endpoints for l in (s0 − 1/2)l to obtain lower and upper exponential
bounds for w. Invert those rational bounds in reverse order for z before rounding w. For
each r invert the bounds at x = (106 τ )2 /(2E). For every row with numerator k, the two
resulting rational bounds a0 /b0 , a1 /b1 satisfy
0 < b0 , b1 ,

kb0 < Ea0 ,

a0 b1 ≤ a1 b0 ,

Ea1 < (k + 1)b1 .

26


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

Propagation to the maximum. Use subscripts 0, 1 on r, w, z, l for the lower and upper
endpoints in the table, with r taken at the radius in question. Write
31
{r(8 − 6s0 − 4z) + 2 + 6s0 − 4w},
V0 (r, w, z) = s0 /8 + 64

D0 (r, p, w, z, l) = 1/8 + 31
{6(1 − r) + 4l(pz − w)}.
64
The two slots r, p let us bound the two occurrences of the same quantity separately. Since
8 − 6s0 − 4z1 > 0, substitution gives
V0 (r0 , w1 , z1 ) ≤ j(s0 ) ≤ V0 (r1 , w0 , z0 ).
At the larger radius r1 z1 < w0 , so the logarithm multiplies a negative quantity. Hence
D0 (r1 , r0 , w1 , z0 , l1 ) ≤ j ′ (s0 ) ≤ D0 (r0 , r1 , w0 , z1 , l0 ).
With denominators 64E 2 for the values and 64E 3 for the derivatives, the following are
integer comparisons.
106 τ
373343
373344
373344
373344

Bound from the indicated endpoints
158099 < E{V0 (r0 , w1 , z1 ) − 1}
E{V0 (r1 , w0 , z0 ) − 1} < −8828
6007 < ED0 (r1 , r0 , w1 , z0 , l1 )
ED0 (r0 , r1 , w0 , z1 , l0 ) < 6019

At the smaller radius J ≥ j(s0 ) > 1 + 10−7 . At the larger radius the slope satisfies
6007 < Ej ′ (s0 ) < 6019. We need only the absolute bound. Since 1/2 < s0 < 13/25, every
s ∈ [0, 1] has |s − s0 | ≤ 13/25. Concavity gives
13
E{J − 1} ≤ E{j(s0 ) − 1} + 13
E|j ′ (s0 )| < −8828 + 25
6019 = −
25

142453
< −5000.
25

Thus even allowing either sign for the slope gives J < 1 − 1/200000000. The unique radius
of Section 18 is strictly between 373343/106 and 373344/106 . The inequalities concern the
rescaled rates 31/4, 31/16.

27


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

20 An exhaustive check on four vertices
Consider a discrete check of the likelihood convention. Take four fair signs and independent
sites given the signs. At y ∈ {0, 1, 2, 3} the conditional mass is cs (y)/40 with c+ (y) = 3y
and c− (y) = 33−y . Given sites and signs, the six pairs are independent. For a graph G put
bij = 41{|yi −yj |≤1} + 1 + 21{si =sj } ,
WG (y, s) =

Y

csi (yi )

i

Y
ij∈G

bij

(12 − bij ).

Y
i<j, ij ∈G
/

This implements (1) with q = 4/12 and effective block probabilities 3/12, 1/12. The total
mass is T = 804 126 = 122305904640000.
Loop over all 26 · 44 · 24 = 262144 triples (G, y, s). For each i, record an adverse flip if
WG (y, s) < WG (y, s(i) ), and a tie for equality. These are counts of oriented comparisons
without weighting. For recovery up to reversal put BG (y, s) = WG (y, s) + WG (y, −s). The
two success numerators are
A=

X
G

max

X

s1 =+

BG (y, s),

y

A+ =

X
G,y

max BG (y, s).
s1 =+

The maximum ranges over the eight vectors with first sign fixed. Splitting each sum by
the number of edges gives the following subtotals.
Edges

Adverse

Ties

Graph

Sites revealed

0
1
2
3
4
5
6

8192
48672
120576
159288
118248
46728
7672

0
960
4608
9104
9264
4848
1040

1543397608832
11625782929152
22109358440064
11486493576704
3950720842368
1962878813952
426973242752

5534634163600
21131368289760
28525184528064
17315942040192
6341091943536
2107562715360
427524669824

Total

509376

29824

53105605453824

81383308350336

Reversing the flip pairs strict wins with strict losses. Indeed 2 · 509376 + 29824 = 1048576.
Dividing by T gives the respective optima
A/T =

8643490471
,
19906560000

A+ /T =

2616490109
.
3932160000

28


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

21 Reproducing the finite checks
The PDF contains the attachment verification.zip. Save it from the attachments panel
or extract all attachments with Poppler’s pdfdetach. Its SHA256 digest, read across the
space, is
9f8848c58821cfca997dce4b6cde6ac0 62cbf1f21bb3b36ba2eb74b46ab74f96

Unzip in an empty directory and run bash replay.sh there with Python 3.12, pytest,
Lean 4.36.0 and GNU shell tools. No external data or Mathlib is used. The archive
includes a manifest, the Lean project, both Python sources, certificate.json and the
expected axiom reports.
Exact computation. In verify.py, rounded and grid_certificate evaluate Section
19 by integer and rational operations. A separate check in test_hidden.py uses log 4 =
P
k
u
k≥1 (3/4) /k and repeated squaring of 1 + u ≤ e ≤ 1/(1 − u) for 0 ≤ u < 1. It
encloses the same slope more tightly, 6012 < Ej ′ (s0 ) < 6013. The routine posterior(4)
checks incident likelihoods grouped into eight cells against all full weights. The test
test_four_sites_direct recomputes every subtotal from the two coin outcomes without
the grouping or cache.
Lean coverage. The file Audit.lean lists all 46 theorems in Hidden.lean and requests
their axioms. The following names indicate how to locate the checks.
• grouped_likelihood, flip_test, tilt_kernel and error_count cover finite
products, cancellation, a tilt identity with denominators cleared and a vote error
bound.
• log_ratio, exp_ratio and geometric_tail check the successive term inequalities
and the bound for any finite tail after clearing denominators. Five theorems ending
in _enclosure compute the rational bounds and check the cross products for the
table in Section 19.
• left_certificate, slope_certificate, right_certificate and tangent_bound
check the endpoint arithmetic and the bound for either slope sign. flip_counts
and bayes_fractions check arithmetic on the totals supplied by Python.
The series identities, passage to real limits, monotonicity and concavity arguments
are proved on paper. The enumeration runs in Python. The probability estimates,
reconstruction and recovery theorems are paper proofs.

29


Lluis Eriksson

Exact recovery with hidden Gaussian neighbours

References
[1] E. Abbe. Adding loops to SBM. Problem 1.1 in Connecting communities via the block model.
American Institute of Mathematics, 2017. See also the workshop problem list.
[2] E. Abbe, F. Baccelli and A. Sankararaman. Community detection on Euclidean random
graphs. arXiv 1706.09942, version 5.
[3] E. Abbe, J. Fan and K. Wang. An ℓp theory of PCA and spectral clustering. arXiv 2006.14062,
version 3.
[4] K. Avrachenkov, A. Bobu and M. Dreveton. Higher order spectral clustering for geometric
graphs. arXiv 2009.11353.
[5] K. Avrachenkov, L. S. Sibemberg and A. Van Werde. Spectral graph clustering with
inhomogeneous latent geometry. arXiv 2608.11321, version 1.
[6] V. Dani, J. Díaz, T. P. Hayes and C. Moore. Reconstruction of random geometric graphs.
Breaking the Ω(r) distortion barrier. arXiv 2107.14323.
[7] Y. Deshpande, A. Montanari, E. Mossel and S. Sen. Contextual stochastic block models.
NeurIPS, 2018. arXiv 1807.09596.
[8] M. Dreveton, F. S. Fernandes and D. R. Figueiredo. Exact recovery and Bregman hard
clustering of node attributed stochastic block model. arXiv 2310.19854.
[9] M. Fernandez V and Y. Zhu. Spectral concentration and recovery in sparse high dimensional
random geometric graphs. arXiv 2607.14304, version 2.
[10] S. Galhotra, A. Mazumdar, S. Pal and B. Saha. Community recovery in the geometric block
model. Journal of Machine Learning Research 24(338), 2023.
[11] J. Gaudio and A. Jin. Exact recovery in the geometric SBM. arXiv 2512.22773.
[12] J. Gaudio, X. Niu and E. Wei. Exact community recovery in the geometric SBM. arXiv
2307.11196, version 2.
[13] S. Li and T. Schramm. Spectral clustering in the Gaussian mixture block model. arXiv
2305.00979.
[14] S. Péché and V. Perchet. Robustness of community detection to random geometric
perturbations. arXiv 2011.04298.

30
