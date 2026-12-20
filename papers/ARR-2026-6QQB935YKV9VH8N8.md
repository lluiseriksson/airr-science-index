# Iterated axial reblocking for Wilson SU(N): Link supports, small fields and the blocked transfer spectrum

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/](https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/ARR-2026-6QQB935YKV9VH8N8-v1.pdf](https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/ARR-2026-6QQB935YKV9VH8N8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6QQB935YKV9VH8N8` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, astraymwall1x
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266qqb935ykv9vh8n8.v1](https://n2t.net/ark:/77985/a1arr20266qqb935ykv9vh8n8.v1)

## How to Cite

> Lluis Eriksson (2026). Iterated axial reblocking for Wilson SU(N): Link supports, small fields and the blocked transfer spectrum. AIRR.SCIENCE, ARR-2026-6QQB935YKV9VH8N8 (v1). https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/

```bibtex
@article{arr_2026_6qqb935ykv9vh8n8,
  author  = {Lluis Eriksson},
  title   = {{Iterated axial reblocking for Wilson SU(N): Link supports, small fields and the blocked transfer spectrum}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6QQB935YKV9VH8N8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6QQB935YKV9VH8N8/},
}
```

## Abstract

For straight segments of length 128 we give an exact recursion for finite-volume Wilson densities in four dimensions. At | | 1/8192 the interaction part of the logarithm decreases by a factor at most 2^-126 per step in a pinned link norm. A missing fine edge removes a whole coarse variable from a Taylor coefficient. This permits another nonlinear integration with all generated interactions present. For arbitrary positive coupling we give a separate finite-depth theorem for conditional small fields with a shrinking entrance radius. We bound prescribed exterior events, their influence across a good region and the density of high-action plaquettes. On the strong-coupling interval the centered transfer norm at spacing D=128^k is at most 16^-D in infinite time. We supply a continuous Euclidean-ray estimate for the actual retained plaquette. All estimates are in lattice units.

## Full Text

AIRR.SCIENCE · ARR-2026-6QQB935YKV9VH8N8 v1 [Mathematics] 19 Dec 2026

Iterated axial reblocking for Wilson SU(N )
Link supports, small fields and the blocked transfer spectrum
Lluis Eriksson
16 December 2026
Abstract
For straight segments of length 128 we give an exact recursion for finite-volume Wilson
densities in four dimensions. At |β| ≤ 1/8192 the interaction part of the logarithm decreases
by a factor at most 2−126 per step in a pinned link norm. A missing fine edge removes a whole
coarse variable from a Taylor coefficient. This permits another nonlinear integration with all
generated interactions present. For arbitrary positive coupling we give a separate finite-depth
theorem for conditional small fields with a shrinking entrance radius. We bound prescribed
exterior events, their influence across a good region and the density of high-action plaquettes.
On the strong-coupling interval the centered transfer norm at spacing D = 128k is at most 16−D
in infinite time. We supply a continuous Euclidean-ray estimate for the actual retained plaquette.
All estimates are in lattice units.

1

Statement and conventions

Take a four-dimensional periodic rectangle with periods divisible by Dk = 128k , with at least four
sites left in each direction. Put Dj = 128j . A positive edge carries Ue ∈ G = SU(N ), N ≥ 2, with
independent probability Haar reference law. Reverse edges use inverses. For each of the six positive
faces at a site let
√
hp = 1 − ℜ Tr(U∂p )/N = 21 rad(U∂p )2 ,
rad(g) = ∥I − g∥F / N .
P

The weight is W0 = exp(−β p hp ). At stage j the sites are the aligned Dj -sublattice. Write RL for
the parallel transports along all positive, straight, length-L segments starting on the next sublattice,
in the coordinates of the current lattice.
P
Write a density as exp(c + A̸=∅ KA ), where KA uses only the edges in A. Sum equal labels
before applying the norm
X
∥K∥b = max
b|A| ∥KA ∥∞ .
(1)
e

A∋e

The suprema are on the full product or on the stated product support. Labels may overestimate
dependence. Constants with empty label go into c and are always retained. The labels charge actual
edge arguments, which need not form a connected spatial set. Connectedness below refers to the
overlap graph of the input factors. This differs from the face-base norm with a collar in Wall 1W
[1]. Its 2−23 estimate for large labels alone would leave the next integration uncontrolled.
Theorem 1.1. At every real coupling the recursion in Section 2 gives the exact unnormalized
pushforward at every j ≤ k. For |β| ≤ 1/8192, including complex values, it admits the expansion of
Section 3 with
∥K0 ∥4 ≤ 1536|β|,

∥Kj+1 ∥4 ≤ 2−126 ∥Kj ∥4 ,
1

∥Kj ∥4 ≤ 1536|β| 2−126j .


At 0 < β ≤ 1/8192 the infinite-time centered OS operator at spacing Dj has spectrum in [0, 16−Dj ]
uniformly in spatial volume. At any β > 0, set δ∗ = (32768β)−1/2 . A conditional interior with fine
cut δ ≤ δ∗ /(16 · 5122k ) has a separate exact product-law recursion with contraction 1/2 per step in
the scale-dependent norms of Theorem 4.1. The larger cut δ∗ /Dk suffices for a simultaneous bound
by direct disintegration.
The factors are explicit upper bounds. We do not optimize them. The construction is straightlink axial integration. It does not identify this transformation with the full large-field operation of
Bałaban. There is no unrestricted weak-coupling spectral conclusion.

2

An exact tower of integrals

For current side ratio L, fix the first L − 1 links on each retained segment to the identity and the last
to its prescribed Ve . Denote by ιL (V, z) this section with the remaining links z. For L = 128 define
Z

Wj+1 (V ) =

Wj (ιL (V, z)) dH(z).

(2)

Here and below H denotes the appropriate Haar product.
Lemma 2.1. Against every continuous test f , the integral of f Wj is the fine integral of (f ◦ RDj )W0 .
Equation (2) agrees pointwise with a single section integral of width Dj+1 . The density remains
invariant under gauge transformations of the remaining sites.
Proof. Different segments have disjoint edges and disjoint interior vertices. Their initial and final
vertices are retained. The ordered initial portions form a rooted forest. In the integral of (f ◦ RL )Wj
condition on the next forest edge g and change frame by g at its fresh endpoint. In the convention
Uxy 7→ ux Uxy u−1
y this sets that edge to I. Other unfixed edges undergo Haar translations. Earlier
fixed edges and the tested products are unchanged. The section integral is independent of g.
Iterating this argument and splitting off the last links proves the one-step assertion. A coarse frame
lifts by using the initial frame throughout each segment interior and the identity at unused sites.
Translation of z proves gauge invariance. Ordered concatenation gives RL RDj = RDj+1 . Induction
and full support of Haar on the continuous densities prove both identities. The argument works
with any continuous gauge-invariant input. Normalization is preserved by taking f = 1.
Reflection in an aligned site plane reverses and inverts the normal segments. A future test
pulls back to a future test. On compatible even tori this preserves site reflection positivity of the
full positive Wilson measure. In particular the reflection assertion does not require positivity of
individual terms in a logarithm.

3

Nonlinear contraction on the full group

3.1

A product estimate with a root at a prescribed coordinate

Let Q be any finite product of probability laws. A coordinate may itself be a tuple. Consider
bounded
factors Ka supported on nonempty coordinate sets Aa , da = |Aa |, and put Z(z) =
R
P
exp( a za Ka ) dQ. The za are independent complex parameters. Write Cν = [z ν ] log Z for the
P
S
germ at zero, u(ν) = a νa da and Xν = νa >0 Aa . Coefficients may depend on external parameters
indexing the laws or the functions. Use common sup bounds wa for |Ka | and take the supremum
also over those parameters.
2


Lemma 3.1. For t ≥ 1 assume P = maxe
X

P

da
a:e∈Aa (2t) wa ≤ 1/4. Then for each coordinate e,

tu(ν) ∥Cν ∥∞ ≤

ν:e∈Xν

X

(2t)da wa .

(3)

a:e∈Aa

The series gives a logarithm on |za | ≤ tda with value zero at the origin. A disconnected family of
occupied factors has zero coefficient.
Proof. Use formal normalized expectation Ez and let Hi resample coordinate i from Q. For a test
with a list of s > 0 support coordinates take its head i. Cancellation of the entire incident weight
gives


Ez f = Ez Hi f + Ez [(Hi f )Ti ] − Ez [f Ti ],

X

Ti = exp −

za Ka  − 1.

a:i∈Aa

Indeed 1 + Ti removes all factors involving i and the remaining unweighted integral in i is unchanged
by Hi . The formal denominator has constant term one.
Charge 2s times the test cap, with each monomial occurrence of za marked by tda . The first
branch deletes the head and costs at most half. Expand Ti in positive total degrees with its Taylor
factorials. In each of the two remaining branches keep the old list and append da − 1 coordinates
per occurrence, omitting i. Duplicates are allowed. The sum of relative costs of each such branch is
bounded by
X
ey − 1,
y=
2da −1 tda wa ≤ 1/8.
a:i∈Aa

Thus the total relative cost is at most 1/2 + 2/7 = 11/14 by ey ≤ (1 − y)−1 . Stop on the empty list.
At depth n active cost is at most (11/14)n times the initial cost and all terminal costs together are
at most the initial cost, by induction and monotone summation. The same tree of numerical caps
works before taking suprema. Formal coefficients of fixed degree terminate after finitely many levels
because every insertion uses positive degree and each erasure shortens the list.
Now za ∂a log Z = za Ez Ka . The root on the right has marked cost (2t)da wa . Summing these
P
bounds for a incident to e counts a coefficient on the left with multiplicity a:e∈Aa νa ≥ 1 whenever
e ∈ Xν . This proves (3) without a translation assumption. Summation over the finitely many pins
gives absolute convergence. Exponentiating gives Z first near zero by formal agreement and then
throughout by analyticity and continuity. This proves zero-freeness as well. Setting unoccupied
parameters to zero factors Z across disjoint coordinate families, so taking the logarithm removes
disconnected coefficients.

3.2

The complete-segment rule

At the entrance take c0 = −β#{p} and K∂p = βℜ Tr(U∂p )/N . Each edge is in six faces. Hence
∥K0 ∥4 ≤ 6 · 44 |β| ≤ 3/16. At an arbitrary stage use gauge-invariant KA and independent parameters
for the different labels. Apply Lemma 3.1 with t = 2 to the section integral, using point masses on
fixed edges. Keep the original declared supports, even for point masses.
For each ν let Yν consist of exactly the coarse edges whose entire length-L segment lies in Xν .
Define the new interaction by
KY′ =

X

Cν

(Y ̸= ∅),

c′ = c +

ν:Yν =Y

X
ν:Yν =∅

Lemma 3.2. Cν is gauge invariant and depends only on V |Yν .
3

Cν .

(4)


Proof. Turn off every parameter outside the occupied family. For all remaining parameters the
input is gauge invariant, so Lemma 2.1 identifies its section density with the actual pushforward. A
segment missing an edge from the union of occupied supports has a fine Haar coordinate g absent
from the weight. Condition on all other fine edges. Its retained product is agb for fixed a, b and thus
has Haar law independently of the remaining retained links. This works simultaneously by choosing
one missing edge per incomplete segment. The joint density is independent of those products, first
almost everywhere and then everywhere by continuity. The assertion survives the logarithmic germ
and coefficient extraction. Gauge invariance follows in the same way. Using the last link in the
pinned section alone would not justify this support rule.
For a coarse pin e choose its first fine edge i. Every contributing ν covers i, and disjointness
gives u(ν) ≥ |Xν | ≥ L|Yν |. For L ≥ 2,
2L−2 4|Yν | ≤ 2u(ν)

(e ∈ Yν ).

Consequently (3) gives ∥K ′ ∥4 ≤ 22−L ∥K∥4 whenever ∥K∥4 ≤ 1/4. The rule (4) therefore closes
on its own inputs. This proves the asserted iteration including every small label. The constant
increment is bounded in absolute value by the number of input edges times ∥K∥4 , by summing (3).
The same lemma with unchanged product laws gives zero-freeness for the full partition function.
The single width-Dj representation has the alternative bound 22−Dj ∥K0 ∥4 for j ≥ 1. The two label
decompositions need not agree term by term.
Corollary 3.3. For a fixed lattice the map on the nonempty labels at L = 128 is Lipschitz with
constant at most 2−124 on the ball of radius 3/16 in (1) with b = 4.
Proof. Use all possible labels, allowing zero factors. On every complex line in a unit direction
through this ball the circle of radius 1/16 stays in the 1/4 ball. The coefficient sums are holomorphic
inside that circle by local absolute majorization (enlarge the caps slightly within the budget). On
smaller concentric circles the image norm is at most 2−126 /4. The Cauchy derivative estimate,
taking the radii up to 1/16, and integration on a line segment give the claim.

4

Small fields for a prescribed number of steps

Fix β > 0 and a frame. Call a link good when rad(Ue ) ≤ δ with δ > 0. Write B for the bad set, FB
for faces meeting B and JB for all edges on these faces. Every bad edge is in JB . Condition on the
links in JB and on the statuses, leaving IB as the complementary set. Denote the good-ball Haar
probability by a. The unnormalized sector is exactly


1DB dHJB a|IB | exp −β


X



hp  exp −β

p∈FB


X

hp  dQ0 .

(5)

p∈F
/ B

Here DB imposes the specified statuses on JB , and Q0 uses independent normalized good-ball laws
on IB , with point masses at the prescribed exterior if all coordinates are displayed. The formula
follows by partition and Fubini. a > 0 since a nonempty open neighborhood has positive Haar
measure. Zero sectors can be omitted. For a fixed final axial section the same formula holds on its
free links with prescribed statuses respected and all counting and integration of random coordinates
restricted to free ones.
The following recursion on unpinned fine links allows all intermediate marginals to be computed
within a common sector. Put Qj+1 = (R128 )∗ Qj . This remains a product since different segments
4


are disjoint. Given the coarse products, group the input edges into their segments and the unused
singletons. The conditional reference law is a product over these groups, with the conditional law of
each segment given its own product. This follows by testing rectangles and using regular conditional
probabilities on compact metric spaces. For the interior density relative to Qj , use

B
Wj+1
(V ) = EQj [WjB | R128 = V ],

W0B = exp −β


X

hp  .

(6)

p∈F
/ B

Equalities are almost everywhere and suprema can be essential suprema. Null fibers may be omitted.
Exterior factors in (5) stay outside this recursion. The tower property gives the direct conditional
integral at width Dj . Integrating the exterior and summing B gives exactly the measures of Section
2. Within a sector the reference is generally not Haar and the forest gauge change cannot be made
for free.
Theorem 4.1. Put D = Dk and δ∗ = (32768β)−1/2 . For δ ≤ δ∗ /D, every retained product with
only good constituents at level j ≤ k has radius at most Dj δ. Every face of four such products
satisfies βh ≤ 1/4096. At every j the nonempty labels of a direct logarithmic representation of (6)
satisfy
3Dj
KjB,dir ≤ 6144Dj βδ 2 ≤
.
2
16D2
For the smaller entrance cut δ ≤ δ∗ /(16 · 5122k ) one can instead update the logarithm step by step,
with
bj = 4 · 512k−j ,
ρj = KjB ,
ρ0 ≤ 6b40 4βδ 2 ≤ 3/4096,
ρj+1 ≤ 12 ρj .
bj

The bounds are uniform over consistent prescribed exterior values. They concern the interior density
relative to its evolving product law and exclude the scalar sector weights.
Proof. Unitary invariance gives rad(gh) ≤ rad(g)+rad(h) and rad(g −1 ) = rad(g). Thus h ≤ 8(Dj δ)2
on the stated faces. On the active fine faces use Kp = β(4δ 2 − hp ), moving −4βδ 2 per face to the
constant. Each cap is 4βδ 2 even when some good links are prescribed.
For the direct integral group the original edges into segments of length Dj and remaining
singletons. A factor touches at most four groups and each group meets at most 6Dj factors. In
Lemma 3.1 take t = 2 on these independent conditional coordinates. Then P ≤ 6Dj 44 4βδ 2 . A
coefficient can depend only on the retained groups touched by the occupied factors, since other
conditional laws integrate one. Label by those groups, collecting the empty labels in the constant.
The number of groups in a nonempty label is at most u(ν). A fixed output pin is a single group,
proving the direct bound.
For the recursive estimate suppose ρj ≤ 1/512. For each input label A let dA count the groups
it touches in a single step. Set t = 256bj+1 so 2t = bj . For a group g,
X

(2t)dA ∥KA ∥∞ ≤

A:A∩g̸=∅

X X |A|

bj ∥KA ∥∞ ≤ 128ρj ≤ 1/4.

i∈g A∋i

Apply Lemma 3.1 and (4) with the touched-group rule in place of complete coverage. For m = |Yν | ≥ 1
u(ν) . At a fixed output pin this gives ρ
we have 256bm
j+1 ≤ 128ρj /256. The stated cut yields
j+1 ≤ t
the entrance bound by substitution, closing the induction. This proof includes interactions meeting
just one member of a segment. Enforcing the full-group coverage rule for restricted laws would lose
them.

5


5

What the exterior can contribute

Theorem 5.1. For the uncut real Wilson law, including a fixed axial section with its free coordinates,
let
(1 − a)C
2
C = e12β ,
pδ =
,
a ≥ (1 + 2/δ)−2N .
a + (1 − a)C
For any specified s distinct free edges the normalized contribution of sectors making them all bad is at
s
most psδ . Among M specified free edges the contribution with at least s bad is at most min(1, M
s pδ )
for 1 ≤ s ≤ M . For an insertion of absolute cap b multiply this bound by b, and for an unnormalized
integral multiply also by the partition function of that section. These estimates include bounded
pullbacks at every scale.
2

Proof. In the normalized Frobenius metric G lies on the unit sphere in R2N . A maximal set of
points separated by more than δ has disjoint open ambient balls of radius δ/2 inside a ball of radius
1 + δ/2. Volume comparison and the cover by closed group balls give the bound on a. Given all
other edges, at most six face energies vary through intervals of length at most two. The section
weight therefore lies between some ℓ > 0 and Cℓ. The good integral is at least aℓ and the bad
integral at most (1 − a)Cℓ. This proves the conditional odds bound. Integrate successively against
the events on the other edges and take a union bound.
This bound can be close to one. In fact, for a < 1, the opposite comparison bounds the
probability that all M links are good by [aC/(1 − a + aC)]M . Thus a small absolute error for
omitting every nonempty bad set uniformly in volume would be false for this cut. For example
at N = 2, β = 1/8192, δ = δ∗ = 1/2, write cos θ = 1 − δ 2 /2. Haar on the unit three-sphere gives
a = (θ − sin θ cos θ)/π. Then 0.974 < pδ < 0.975 and p128
< 0.035.
δ
Lemma 5.2 (Influence through a good region). Use the graph on fine links joining links of a
common face. Consider two normalized interior laws from (5) at δ ≤ δ∗ , possibly with different
exteriors. Suppose their one-coordinate laws agree at distance less than r from the listed links of a
test f , and every face incident to these coordinates has the same active or deleted status and the
same local action function. Use the same good support on endpoints of active faces. For s listed
links,
|E1 f − E2 f | ≤ 2s+1 ∥f ∥∞ 16−r .
In particular a common buffer of free good links through distance r suffices. The estimate holds
against any probability mixture of such exterior conditions. For a test of s0 retained edges at level j
one may take s = Dj s0 .
Proof. Run the cancellation of Lemma 3.1 with individual factors e−βhp on active faces. Use the
unshifted hp here. Expand the inverse star as a product of 1 + (eβhp − 1). A nonempty subset of
incident faces produces two branches. Charge 2s 16l times the cap after l face insertions. Each costs
at most 8 · 16(e1/4096 − 1) ≤ 128/4095 < 1/31, since only three other links need to be appended.
The child ratio is bounded by 1/2 + 2((32/31)6 − 1) ≤ 25/26. Empty lists terminate. Before r
insertions the lists and operations coincide, since each insertion advances the support by at most
one graph edge. Stop at the first crossing of r, allowing an overshoot. Common terminal values
cancel. At a stop each remaining mean is bounded by its cap, and the stopped costs sum to at most
the initial cost, by induction on depth. The depth remainder tends to zero by the child ratio. This
proves the estimate and integration preserves it.

6


There is also a gauge-invariant bound on high action in the full unconditioned model. For any
η > 0 and h0 > 0,
!

1 X
8η 2 + (4N 2 /(3β)) log(1 + 2/η)
.
Pβ (hp ≥ h0 ) ≤ min 1,
#{p} p
h0
2

(7)
2

Indeed, with V sites, restricting all 4V links to radius η gives Z ≥ (1+2/η)−8V N e−48V βη . Convexity
P
of log Z and Z(0) = 1 give βEβ p hp ≤ − log Z(β). Use Markov’s inequality and 6V faces. Taking
η = β −1/2 gives decay at fixed N, h0 as β grows. This does not control the probability of a link cut
shrinking with β.

6

The blocked OS space and a nonzero channel

Except in Corollary 6.2, take 0 < β ≤ 1/8192. Time is axis 3. We give details of the fine transfer
input from Wall 1W [1] to specify the limits used.
Theorem 6.1. In infinite time at fixed spatial periods and in the bulk OS limit, the vacuumnormalized transfer TD of the exact marginal at D = Dj obeys
0 ≤ TD |1⊥ ≤ 16−D ,

gap(I − TD ) ≥ 1 − 16−D ,

(D)

mlat ≥ D log 16.

Proof. The proof of Lemma 5.2 applies to the full group since βhp ≤ 1/4096. For bounded tests f, g
on slices separated by circular time distance d, resample only the list of f until it meets g. Until
then the chosen integration leaves g outside. Subtract the parallel expansion of Ef Eg. Empty lists
cancel and a meeting requires at least d insertions. Thus
| Cov(f, g)| ≤ 2s+1 ∥f ∥∞ ∥g∥∞ 16−d .

(8)

The same stopped calculation compares cylinder means in two tori when their rooted neighborhoods
agree through fewer than r insertions. The error is at most 2s+1 ∥f ∥∞ 16−r . This gives local limits
by increasing periods. Time can first be taken to infinity at fixed space.
For spatial slices u, v let M multiply by the square root of the spatial weight, P average site
frames, and set
Y
C(u, v) =
exp((β/N )ℜ Tr(ue ve∗ )).
e spatial

Integration of the time links gives M CP M up to a constant. C commutes with P by simultaneous
invariance. The exponential of the real entry inner product has a nonnegative tensor feature
expansion. Thus C and M CP M are positive operators. The latter has a continuous strictly positive
kernel on a compact probability space. A top eigenfunction can be taken positive by absolute values,
and strict positivity precludes any sign-changing top eigenfunction. Normalize the top eigenvalue
to one, with operator T and unit positive vacuum ψ. Since T is Hilbert–Schmidt, exterior powers
converge in trace norm to the vacuum projection. The periodic trace ratio for slice tests therefore
tends to ⟨f ψ, T d gψ⟩ for real tests.
Bounded centered slice tests times ψ are dense in the centered space, by strict positivity and
compactness. By (8) their diagonal moments decay at rate 16−d with test-dependent prefactors.
A nonzero projection onto any [a, 1] with a > 1/16 would contradict this for some test. Finite
future slabs give the same representation by integrating their interior links conditional on the initial
slice and sewing the reflected copy. For bulk tests the one-step positive form and squared norm
7


inequality pass through spatial local limits, then to the completion. Finally the marginal future
tests pull back isometrically by Lemma 2.1 and reflection. The time shift intertwines with T D on
this image. This proves the assertion. A periodic time trace at finite period need not be a vacuum
matrix element.
Corollary 6.2 (Homogeneous good sector at arbitrary coupling). Let β > 0 and impose the same
cut 0 < δ ≤ δ∗ on every fine link in the chosen frame, using the normalized ball law. For the resulting
all-good sector and D = 128j with j ≥ 1, the conclusions of Theorem 6.1 hold for its exact marginal
in infinite time. This also applies at every positive level of Theorem 4.1 with B = ∅.
Proof. All active faces satisfy the bound of Lemma 5.2, giving (8) and local limits. In the slice
construction use the spatial product of the ball laws. Integrate the time links gx independently
against the same ball law. The temporal factor for e = (x, y) contains the real trace of ue gy ve∗ gx−1 .
Interchanging u, v and inverting all g preserves this trace by inversion and cyclicity. The slab kernel
including the two factors M is therefore real symmetric, continuous and strictly positive pointwise.
Work on the compact support of the slice law. Absolute values in the quadratic form give a simple
positive top eigenvalue of maximal modulus. Equality at its negative would require opposite signs
on almost every pair of points in the support of a real eigenfunction, which is impossible. The
vacuum limit and sewing thus work as before. In (8) use even separations to rule out spectral mass
at |λ| > 1/16 off the vacuum. Even powers are positive operators. Since D is even, pullback and
the spatial limit give the stated OS conclusion. There is no assertion of positivity of the one-step
operator in this sector, or of such a gap with arbitrary exterior data.

6.1

Propagation in the unrestricted strong-coupling model

Return to the hypotheses of Theorem 6.1. Let F = ℜ Tr U∂R for a spatial D by D square, f = F −EF
and ℓ = 4D. This is an actual retained plaquette. Its centered spectral measure has mass at most
M0 = N 2 . To exclude a pure zero-transfer contact term we record a uniform lower bound. Set
cN = (1 + 1N =2 )/128,

Bℓ = N 2 + 2ℓ−1 N ℓ (N/β)ℓ ,

bℓ = e−ℓβ c2N /Bℓ .

Then
D−1
⟨f ψ, T D f ψ⟩ ≥ bD
> 0.
ℓ /M0

(9)

Indeed, writing v = M ψ, the one-step correlation equals ⟨f v, Cf v⟩/⟨v, Cv⟩ by gauge invariance. On
the loop edges l, the degree-one feature from each link has joint kernel coefficient (β/N )ℓ . The trace
uses 2ℓ−1 N ℓ distinct signed tensor coordinates, by even imaginary parity and the free cyclic matrix
indices. The edges are distinct and adjoints only transpose indices and change signs. Including
the constant feature for centering, Cauchy–Schwarz gives Cl ⪰ f ⊗ f /Bℓ as positive kernels. Also
Cl ≤ eℓβ pointwise.
R
R
For fixed other links put a0 = v dHl and b0 = f 2 v dHl . Since v is proportional to M 2 Cv,
varying one edge changes four spatial factors and one temporal factor, with ratio at most e10β ≤ 64.
On one Haar edge the real loop trace has mean zero and variance (1 + 1N =2 )/2 by Haar orthogonality
(the fundamental is self-dual only at rank two). Comparison on that edge gives b0 ≥ cN a0 . With C ′
the positive, pointwise positive kernel on the complement, the numerator is at least ⟨b0 , C ′ b0 ⟩/Bℓ and
the denominator at most eℓβ ⟨a0 , C ′ a0 ⟩. This proves the fine lag-one bound bℓ . Jensen’s inequality
for the normalized spectral measure gives (9), also in the spatial limit. By the intertwining, the left
side is the coarse lag-one moment.

8


7

Supplying the ray for M4, Paper 10, Theorem 5.2

Compare two infinite-time boxes of minimum fine spatial period at least S, or one such box and
the bulk. Center the retained spatial trace separately. Write µi for its TD spectral measures.
For
R
positive transfer values push forward by E = − log λ to measures ρi and put Si (z) = e−zE dρi (E)
for ℜz > 0. This leaves any zero-transfer contact term outside the continuation. We use the
unrestricted model throughout this section. The measures are nonzero by (9).
Theorem 7.1. Take integers n, r ≥ 1 with D + 2r + 4 ≤ S and set
q = 9 · 16D−1 ,
(

ε = M0 min

m = log q,

AD = 28D+1 + 24D+2 ,
)

9 (16/7)2
, √
+ AD (1 + 2q)n 16−r .
16
n

Then |S1 (τ ) − S2 (τ )| ≤ εe−mτ on the full real ray τ ≥ 1. For z = τ + is, τ > 0, set
ω=

2
2τ
p
arcsin p
.
2
2
π
(τ + 1) + s + (τ − 1)2 + s2

The continuation and Gaussian boundary estimates are
|S1 (z) − S2 (z)| ≤ e−mτ εω (2M0 )1−ω ,
|(S1 (i ·) − S2 (i ·))(φσ,s0 )| ≤ 4M0 e−mu (ε/(2M0 ))3/16
where
the second √
estimate uses the unit Gaussian of mean s0 , standard deviation σ and u =
p
σ log(2M0 /ε)/(2 2) ≥ 4 max(1, |s0 |).
Proof. For moment l use the two uncentered loops at fine separation Dl with 8D listed links, then
subtract the square of each mean. The spatial buffer ensures matching stars up to the stopping
threshold, since the initial span is at most D and each insertion moves a link base by at most
one per coordinate. Use equal temporal periods tending to infinity. The product error is at most
28D+1 M0 16−r and the mean error at most 24D+1 N 16−r . Thus for all l ≥ 0, including the full zeroth
moments,
Z
(qλ)l d(µ1 − µ2 ) ≤ AD M0 q l 16−r .

Theorem 6.1 gives 0 ≤ qλ ≤ 9/16. On [0, 1] the function min(y, 9/16)τ has Lipschitz constant
at most (16/7)2 . Indeed the largest slope is at most τ (9/16)τ −1 , whose maximum for τ ≥ 1
is 16/(9e log(16/9)) < (16/7)2 . The degree-n Bernstein polynomial has uniform error at most
√
(16/7)2 /(2 n) by the binomial variance. Its absolute coefficient sum with monomial weights q l is
P
bounded by j nj q j (1 + q)n−j = (1 + 2q)n . Integrate at y = qλ using both mass bounds. The
other branch of the minimum follows from positivity. The choice r = 2D(n + 1) makes the second
error term at most 3(2/16D )n , since AD ≤ 3 · 162D and 1 + 2q ≤ 2 · 16D .
We now have exactly the mass, lower energy and real-ray hypotheses of M4, Theorem 5.2(b,c),
with τ0 = 1 [2]. In particular emz (S1 − S2 ) is bounded by 2M0 in the right half-plane and by ε
on the slit. The harmonic measure of the slit is ω. For the shifted Gaussian the central interval
2
2
2
2
|s − s0 | ≤ 2u has ω ≥ 1/4. The tail costs at most e−2u /σ and the contour shift costs eu /(2σ )−mu ,
giving the displayed exponent.
For D = 128, N = 3, n = 1024, r = 262400 and sufficiently large compatible boxes, interval
arithmetic gives 1.469 < ε < 1.470. At z = 2 + 3i the bound is below 10−305 . With σ = 16 and
s0 = 0 the Gaussian bound is below 10−1300 . These are bounds on differences in coarse time units.
Two such Euclidean steps already span 256 fine steps.
9


8

Proof concordance and limitations

The new Lean declarations are under DyadicBianchi.Wilson.Bulk.RG. The development uses the
inherited scalar, group, admissibility and product integration records. The SU(N ) layer uses the
equivalent factor e2β e−βhp per face. The proof carries that scalar throughout. It does not construct
real analysis or Haar existence in Init.
Source

Kernel-checked content

Paper input or additional argument

Tower

Preservation, exact single and iterated
weighted tests, Wilson tests and partition
function for SU(N ), ordered
concatenation on changing tori.
Two-sided Haar integration of an unused
coordinate, segment counts, finite pinned
inequality and bootstrap.
Star budget, exponential excess, child
costs, depth remainder and finite
derivative charges given a tree majorant.

Realize the plan on aligned grids, with
endpoint, section, unweighted Fubini,
frame lift and regularity data.
Rectangles and pointwise equality.
Conditional independence, support of
log coefficients, an incident root bound
and passage to infinite sums.
Formal series, construction of the
arbitrary-factor tree, derivative
identification, convergence and
Lipschitz estimate.
Conditional product disintegration,
touched labels and their analytic
estimates.
Frobenius geometry, sector equality,
Haar covering, buffer argument and
high-action bound.
Signed cancellation, separation,
operator construction and completion,
nonzero coarse moment, ray
approximation and M4 continuation.

Footprint

Majorant

Restricted

Stability

Wall1X

Reweighting, conditional pin from the
root bound, shrinking entrance cut and
iterative scalar bound.
Link and face inequalities given a
subadditive radius, scale budgets, odds
from section bounds and event iteration.
One-star cancellation in the nonnegative
cone, OS vector convexity and decay
given separation, Bernstein amplification
given the moment recurrence.

The audited graph includes all 1,054 inherited theorems and 42 new ones. The exact coefficient
tests include a separate one-dimensional SU(2) convolution example. They are consistency checks.
Neither the tests nor the formal conditional lemmas alone prove the analytic claims.
The continuation concerns a two-point spectral function at fixed lattice spacing. No relativistic
reconstruction, uniform weak-coupling control of the recombined flow, or trajectory of renormalized
fields as the spacing vanishes is established. The small-field entrance radius deteriorates with depth.
A fixed positive lattice exponent alone supplies no finite physical mass along a continuum limit.
The continuum Yang–Mills mass gap remains open here.

References
[1] L. Eriksson, Exact axial reblocking and spectral bounds for four-dimensional Wilson SU(N ), Wall
1W, private review manuscript, 16 December 2026, Sections 2 through 7.
[2] L. Eriksson, Polymer Reblocking Phase Transitions, Reflection-Positivity Obstructions, Perturbed
Spectral Ceilings, and Quantitative OS-to-Wightman Continuation, M4 Paper 10, private release
0bb1f6d1f6dc, Theorem 5.2.

10
