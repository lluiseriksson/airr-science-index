# Crowding and holes in Riesz polarization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/](https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/ARR-2026-5G3B5WVYQD9FX9WB-v1.pdf](https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/ARR-2026-5G3B5WVYQD9FX9WB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5G3B5WVYQD9FX9WB` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave81v2
- **AIRR-RATING-1.4 Screening:** 7.34/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265g3b5wvyqd9fx9wb.v1](https://n2t.net/ark:/77985/a1arr20265g3b5wvyqd9fx9wb.v1)

## How to Cite

> Lluis Eriksson (2026). Crowding and holes in Riesz polarization. AIRR.SCIENCE, ARR-2026-5G3B5WVYQD9FX9WB (v1). https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/

```bibtex
@article{arr_2026_5g3b5wvyqd9fx9wb,
  author  = {Lluis Eriksson},
  title   = {{Crowding and holes in Riesz polarization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5G3B5WVYQD9FX9WB (v1)},
  url     = {https://airr.science/papers/ARR-2026-5G3B5WVYQD9FX9WB/},
}
```

## Abstract

How many optimal sources can fit in a ball of the natural spacing? For constrained Riesz polarization with s>d, we give the sharp general answer up to constants. The worst count grows as (N)^s/(s−d), even on compact bodies of positive volume with null boundary. The largest hole can exceed the usual spacing by a factor (N)^1/(s−d). One fixed set forces both losses for every optimum along a subsequence. In positive codimension we also construct Ahlfors regular examples with a unique optimal multiset having (N)^s/(s−d) copies of one point. In the other direction we prove weak separation with multiplicity at most d on smooth hypersurfaces satisfying a sufficient curvature condition, including ellipsoids of axis ratio below 2. These results address a question of Borodachov. The complete source of the finite machine checked certificate is reproduced in the appendices.

## Full Text

AIRR.SCIENCE · ARR-2026-5G3B5WVYQD9FX9WB v1 [Mathematics] 19 Dec 2026

Crowding and holes in Riesz polarization
Lluis Eriksson

Abstract
How many optimal sources can fit in a ball of the natural spacing? For constrained Riesz
polarization with s > d, we give the sharp general answer up to constants. The worst count
grows as (log N )s/(s−d) , even on compact bodies of positive volume with null boundary.
The largest hole can exceed the usual spacing by a factor (log N )1/(s−d) . One fixed set
forces both losses for every optimum along a subsequence. In positive codimension we also
construct Ahlfors regular examples with a unique optimal multiset having ≳ (log N )s/(s−d)
copies of one point. In the other direction we prove weak separation with multiplicity
at most d on smooth hypersurfaces
satisfying a sufficient curvature condition, including
√
ellipsoids of axis ratio below 2. These results address a question of Borodachov. The
complete source of the finite machine checked certificate is reproduced in the appendices.

1

The constrained problem

For compact A ⊂ Rp and a multiset ω in A, put
Vω (y) =

X
x∈ω

|y − x|−s ,

PN (A) = max min Vω (y),
#ω=N y∈A

ρ(ω) = max dist(y, ω).
y∈A

Use the Euclidean norm and 0−s = ∞. We count repetitions throughout. On an infinite
compact set the extrema exist. Indeed the kernel is continuous with values in [0, ∞], and
one can truncate above a uniform finite bound on the minima, obtained by testing at N + 1
distinct points with disjoint small neighborhoods.
Fix s > d > 0. Write λ = N −1/d and γ = s/(s − d). Weak separation means that some
ball radius ηλ, with η > 0 independent of N , gives a uniform bound on the count in every
such ball. Borodachov asks in AIM Problem 1.45 [1] for further sets enjoying this property.
Theorem 1. Suppose Hd (A) > 0 and every A ∩ B(x, r) can be covered by at most C(r/u)d
balls of radius u, for 0 < u ≤ r. Every optimum satisfies
#(ω ∩ B(x, r)) ≲ N rd + (log(2N ))γ ,

(1)

ρ(ω) ≲ λ(log(2N ))1/(s−d) .

(2)

Both exponents are best possible, simultaneously, in each of the following classes.
1. For each integer d = p ≥ 1 there is a compact set of positive volume, equal to the closure
of its interior, with boundary of Lebesgue measure zero.
2. For each real 0 < d < p there is a compact Ahlfors d regular set. This means some
probability on it gives every ball centered there, up to the diameter, mass comparable to
the radius to the power d.
In each case the set is fixed once p, d, s have been chosen. For infinitely many N , every
optimum has ≳ (log N )γ points in a ball of radius o(λ) and ρ ≳ λ(log N )1/(s−d) . In the second
case the optimal multiset is unique at those sizes and the crowded points coincide at the origin.
1


Previous results, as stated in the sources. We record the exact statements that we rely
on or compare with. Theorem and definition numbers refer to the arXiv versions listed in the
references. In this paragraph only, PN∗ (A) denotes the free problem, in which the N sources
range over all of Rp while the minimum is still taken over A.
The problem list. The text of [1] immediately preceding Problem 1.45 attributes to Reznikov,
Saff and Volberg the statement that an optimal configuration “on a set with boundary of
measure zero will contain no more than k(d) points in any ball of radius cN −1/d ”, and calls
this weak separation. Problem 1.45 then reads “Prove weak separation for the maximal
polarization configurations on more general sets.” We quote this wording because the first
class of Theorem 1 consists of sets with boundary of measure zero. For those sets the count
is unbounded. Hence the hypothesis in the quoted sentence cannot be read literally as null
boundary alone for the constrained problem. The theorems of [2], quoted next, have stronger
hypotheses and are not affected.
Reznikov, Saff and Volberg [2]. Definition 2.1 calls a family Ω of multisets weakly
well separated with parameter η if for some M every ω ∈ Ω and every z satisfy #(ω ∩
B(z, η(#ω)−1/d )) ≤ M . Definition 2.2 calls A admissible in dimension d if A ⊂ Rd is a strongly
convex body (convex, with C 2 boundary of nondegenerate Gaussian curvature, Definition
1.6), or A is the sphere S d ⊂ Rd+1 , or A is a spherical cap. Theorem 2.3 states that for
integer d, s > d and admissible A the family of all constrained optima is weakly well separated
with M = 2d − 1. The remark after it gives M = 1 for A = [0, 1] and s > 1. Corollary
2.4 gives the count 2d − 1 near any point z of a compact A ⊂ Rd with B(z, r) ⊂ A, with
η depending on r. Theorem 2.5 gives M = 2d − 1 for the cube [0, 1]d , d ≥ 2, under the
restriction s > 3d − 4. Theorem 2.6 concerns a configuration on A with at most M points in
every B(z, ηN −1/d ), z ∈ A, whose potential is at least ps N s/d on A for some ps > 0. It states
that then ρ ≤ Rs N −1/d , with Rs depending on ps , η, M, s, d and A, when A has positive Hd
measure and lies in a compact Ahlfors d regular set. It is stated there for integer s > d.
Hardin, Petrache and Saff [3]. The hypotheses of their Theorem 1.11, which Proposition
4.2 inherits, are as follows. The numbers p ≥ 2 and 1 ≤ d ≤ p are integers, A ⊂ Rp is
compact, and either (i) s > max{d, p − 2} and Hd (A) > 0, or (ii) a second alternative with
p − 2 ≤ s < d that we do not use. Proposition 4.2 states that under these conditions there is
η > 0 depending on s, d, A such that the family of all optimal configurations of the free problem,
∗ (A)}, is weakly well separated in the sense of their Definition 4.1 for
{ω ⊂ Rp : minA Vω = P#ω
dimension d, parameter η and M = p. That definition is the count above for multisets in Rp .
This is a count for every open ball B(x, ηN −1/d ), x ∈ Rp , and for every free optimum. It is not
only a bound on the multiplicity of a point. Remark 4.3 states that M = p is optimal there,
by their Proposition 2.1 (for N ≤ p the free optimum for the sphere S p−1 is N copies of the
center), and that the bound is obtained from the argument of [2] by a simplex perturbation.
Consequence for convex bodies. Let A ⊂ Rp be compact and convex with nonempty
interior, p ≥ 2 and s > p. The nearest point projection onto A does not increase the distance
from a source to any point of A. So PN∗ (A) = PN (A), and a constrained optimum ω ⊂ A
attains PN∗ (A). It is therefore a free optimum. Alternative (i) holds with d = p, since
s > p = max{p, p − 2} and Hp (A) > 0. Proposition 4.2 of [3] then bounds by p the count of ω
in every ball of radius ηN −1/p . No smoothness of the boundary is used. This is the precise
sense in which convex bodies are covered for p ≥ 2. For p = 1 a convex body is an interval,
covered by the remark in [2] quoted above. This deduction uses [3, Proposition 4.2] exactly as
stated and nothing else from that paper.
Anderson, Reznikov, Vlasiuk and White [4]. Their Theorem 5 states that for every compact
(Hd , d) rectifiable A ⊂ Rp whose Hausdorff measure equals its Minkowski content, and in
particular for every compact A ⊂ Rd , both PN (A) and PN∗ (A) divided by N s/d converge to
σs,d Hd (A)−s/d when s > d. Theorem B of their introduction is the earlier case Hd (∂A) = 0.
2


Theorem 6 states that any sequence of configurations in Rp attaining this limit, when Hd (A) > 0,
has empirical measures converging weakly to normalized Hd on A. Theorem 10 bounds the
covering radius of free optima when s > p. The second Theorem B, in their Section 7.3,
restates [3, Proposition 4.2] as a count of at most p in balls of radius ηN −1/d for configurations
attaining PN∗ (A). Thus their local statements concern free optima. Their global statements
apply to our first example: its constrained optima have the usual leading asymptotics and
equidistribute. This is consistent with Theorem 1, since a count of order (log N )γ is o(N ).
A consequence of the comparison. Let p = d ≥ 2 and let A be the set of the first class.
Along the subsequence of Theorem 1 every constrained optimum has an unbounded count
in a ball of radius o(λ), whereas every free optimum has count at most p in balls of radius
ηλ. So for all large N in that subsequence no constrained optimum is a free optimum and
PN (A) < PN∗ (A), although the two have the same leading asymptotics.
Idea of the proof. To disperse a crowd, cover a succession of annuli. A point moved to a
larger scale loses almost its full contribution at a smaller scale. A point moved to a smaller
scale does much less damage. If F points still have to be sent outwards, it costs about F d/s
points on the current annulus to make up the loss. Iterating gives the exponent γ.
To force that cost we prescribe targets with just enough potential from a reference
configuration. One group on the opposite side of the origin forces anyone dispersing the crowd
to send at least one source past every positive scale. Each scale then demands a payment. A
central difficulty is that all other sources may also move. Section 4 controls these movements
by testing the potential on opposite sides of each source. We first give the universal bound
and a geometric sufficient condition for genuine weak separation.

2

Replacing a crowd

Implicit constants may depend on the fixed set, dimensions and exponent. We use closed balls.
The hypotheses of Theorem 1 imply
cλ−s ≤ PN (A) ≤ Cλ−s .

(3)

For the lower bound take centers in A of a cover at radius C1 λ, enlarging balls by a factor two
to recenter them. For the upper bound use a probability with µ(B(x, t)) ≤ C2 td , which exists
by Frostman’s lemma [5]. Delete balls of radius c1 λ about all sources, leaving mass at least
1/2. Integrating each summand on the remainder costs O(λd−s ) by summing geometric annuli.
This proves (3). For full dimension the covering assumption is automatic, and for regular sets
it follows by packing disjoint balls.
Proof of the upper bounds. Increase r to λ if necessary and assume r < diam A. Suppose a
ball B(x, r) contains many points. We give a replacement of a specified number of them. First
spend m0 = ⌈C3 N rd ⌉ points to cover A ∩ B(x, 4r) at radius c2 λ so small that the new potential
there strictly exceeds PN (A). Put unused points of this allocation in the same region.
Use shells 2j+1 r < |y − x| ≤ 2j+2 r for j = 1, . . . , L with L = O(log(2N )) sufficient to cover
the remainder. For each shell reserve
l

(

mj = K (L + 1 − j)γ−1 + (2−j m0 )d/s

)m

.

(4)

The total cost is O(m0 + Lγ ). On a nonempty shell place its allocation there to cover the
−1/d
targets at distance C4 2j r mj
. On an empty shell place its allocation at a point of A in the
original ball.
s/d
Fix y on shell j and measure contributions in units of (2j r)−s . We gain at least c3 mj
from the new points on this shell. The old contributions of the corresponding sources and
3


all later allocations cost at most C L
i=j mi . For each earlier point the possible decrease is
O(2i−j ) by the triangle inequality and the mean value theorem applied to the inverse power of
the distance. Only an upper bound on the new distance is needed. Thus the loss is bounded
by
P

(

−j

C 2

m0 +

X

2

i−j

mi +

L
X

)

(

mi ≤ C ′ K (L + 1 − j)γ + 2−j m0

)

i=j

1≤i<j

for K ≥ 1. Indeed the earlier polynomial terms have a geometric weight and the earlier
exponential terms sum with ratio 2d/s−1 < 1. Use v d/s ≤ 1 + v at the end. Since (γ − 1)s/d = γ,
a fixed large K gives strict improvement everywhere. The minimum is attained, so this is
impossible if the ball contains the full allocation. This gives (1).
At the center of a hole of radius ρ > 0, summing (1) over doubled radii starting at ρ gives
cλ−s ≤ C N ρd−s + (log(2N ))γ ρ−s .
(

)

Either term now gives (2).

3

A curvature condition for weak separation

Let A be a compact embedded C 3 hypersurface without boundary in Rd+1 . Write νx for a local
unit normal, Px for tangent projection and Hx = divA νx for the sum of principal curvatures,
positive on an outward oriented sphere.
Theorem 2. If, for all distinct x, y ∈ A and some fixed δ > 0,
(s + 2)

|Px (x − y)|2
− d + Hx ⟨νx , x − y⟩ ≥ δ,
|x − y|2

(5)

every ball of radius ηλ contains at most d points of any optimum, for some η > 0 depending
on
√ A and s and not on N . This includes every ellipsoid whose largest semiaxis is less than
2 times its smallest.
The condition (5) is sufficient. We do not claim that it is necessary.
The remarks after the
√
proof delimit what is and is not asserted about the constants 2 and d.
Proof. The left side of (5) times s|x − y|−s−2 is the surface Laplacian in x of fy (x) =
|x − y|−s . Indeed, with v = x − y the ambient gradient and Hessian of fy are −s|v|−s−2 v
(
)
and s|v|−s−2 (s + 2)vv T /|v|2 − I . The surface Laplacian is the trace of the Hessian over the
tangent space minus Hx times the normal derivative. This is the identity ∆A x = −Hx νx
applied to the coordinate functions.
Uniform charts. Since A is compact, embedded and C 3 , there are r0 ∈ (0, 1] and CA
such that for every x0 ∈ A the set A ∩ B(x0 , 2r0 ) is contained in the graph of a C 3 function
over the tangent plane at x0 , defined on the tangent ball of radius 2r0 , whose graph over
the ball of radius r0 is contained in A, vanishing with its gradient at the center, and with
derivatives up to order three bounded by CA . Write X for the graph map, so X(0) = x0 and
|X(v) − X(v ′ )| ≤ 2|v − v ′ |. All constants below depend only on A, s, d. Recall λ ≤ 1.
Fix 0 < η ≤ t ≤ r0 /4, to be made small. Suppose d + 1 points of an optimum lie in a ball
of radius ηλ and write them as X(vi ) in the chart at the first one, so v1 = 0 and |vi | ≤ 2ηλ.
Replace them by X(v̄ + tλui ) where v̄ is their coordinate mean and the ui are the unit vertices
of a regular simplex centered at zero in Rd . They sum to zero and their average outer product
is I/d. All arguments of X have norm at most 3tλ < r0 . This uses the simplex perturbation
of [3] in local coordinates.
4


At a minimizing target y for the new configuration every new source is at distance at least
cλ, by the upper bound in (3). Take t so small that the new sources lie within cλ/2 of X(0).
Then D = |X(0) − y| ≥ cλ/2, and for |v| ≤ 3tλ the distance |X(v) − y| lies between D/2 and
2D once t is small. The ambient derivatives of fy of order k ≤ 3 at such points are O(D−s−k ).
By the chain rule the derivatives of fy ◦ X of order k = 2, 3 are sums of products of these
with bounded derivatives of X, of size O(D−s−j ) with 1 ≤ j ≤ k. Since D ≤ diam A, each is
O(D−s−k ). This is the only place where the boundedness of D is used.
The trace of the Hessian of fy ◦ X at zero equals the surface Laplacian there, since the
graph has horizontal tangent at the center and the metric in these coordinates is the identity to
first order. By (5) it is at least sδD−s−2 . The third derivative bound and |v̄| ≤ 2ηλ ≤ 4ηD/c
show that at v̄ the trace is at least 12 sδD−s−2 for small η. Expand to second order about
v̄. For the old points the linear terms cancel because v̄ is the mean, and the second order
remainder is at most Cη 2 λ2 D−s−2 per point. For the new points the linear terms cancel,
1 2 2
the quadratic terms average to 2d
t λ times the trace, and the cubic remainder is at most
3
3
−s−3
′
3
2
−s−2
Ct λ D
≤Ct λ D
. The increase per point on average is at least
2

λ D

−s−2

(

sδ 2
t − Cη 2 − Ct3 > 0
4d
)

by choosing t first, then η. At this target the old potential was already at least PN (A), so the
new minimum exceeds PN (A), a contradiction.
For A = {x : xT Qx = 1} with Q positive definite, put v = x − y and z = ⟨νx , v⟩2 /|v|2 . We
have νx = Qx/|Qx|, Hx = tr(Px Q)/|Qx| and 2⟨Qx, v⟩ = v T Qv. Consequently
Hx ⟨νx , v⟩ = 2z

λmin (Q)
tr(Px Q)|v|2
≥ 2zd
= 2zdκ.
v T Qv
λmax (Q)

Since |Px v|2 /|v|2 = 1 − z, the left side of (5) is at least (s + 2)(1 − z) − d + 2zdκ. This is
affine in z ∈ [0, 1], with values s + 2 − d at z = 0 and d(2κ − 1) at z = 1. So (5) holds with
−1/2 of extreme semiaxes is
δ = min{s
√ + 2 − d, d(2κ − 1)}, positive exactly when the ratio κ
below 2.
√
Remarks on the scope of Theorem 2. (a) The constant 2. It is the exact range of the
criterion (5) for the class of all ellipsoids with a given bound on the axis ratio, not a threshold
for weak separation. Take semiaxes a in d directions and b < a in the last, let x be an end of
the short axis and y = −x. Then Px (x − y) = 0, Hx = db/a2 and
√⟨νx , x − y⟩ = 2b. The left
2 /a2 − 1), which is not positive when a/b ≥
side
of
(5)
equals
d(2b
2. So the method stops at
√
2. Whether weak separation holds or fails on more eccentric ellipsoids is not decided here.
(b) The multiplicity d. It arises because the tangent space carries a regular simplex with
d + 1 vertices. For d = 1 the conclusion is that distinct optimal points on the curve are at least
ηλ apart with no repetition, which cannot be improved. For d ≥ 2 we do not know whether d
can be lowered, and we make no claim. The optimality of M = p noted in [3, Remark 4.3]
concerns free sources and very small N and does not transfer.
(c) The sphere. On the unit sphere z = |x − y|2 /4 and κ = 1, so (5) holds with δ =
min{s + 2 − d, d}. The conclusion with count d agrees with [2, Theorem 2.3] for d = 1 and
lowers their count 2d − 1 for d ≥ 2. The mechanism is the simplex perturbation of [3]. What is
new in Theorem 2 is its use for sources confined to a hypersurface that need not be a sphere,
through the sign of the surface Laplacian along every chord. Caps and bodies are not treated
by Theorem 2.

5


4

How to force a crowd

We work in units in which the required potential is one. The following finite arrangement will
be used twice. Let e be the first coordinate vector. Choose a large base b, a number H ≥ 1
and an integer L ≥ 1. Write
M = ⌈H s ⌉,

rj = bj H

(1 ≤ j ≤ L),

R = rL .

There is a central set containing zero, in {|z| ≤ H, ⟨z, e⟩ ≥ |z|/2}. All other sets, called cells,
have centers xi , contain their centers and are contained in B(xi , 2). There are L positive
groups and one negative group of cells. Every group is nonempty, so there are at least two
cells. The centers of the cells of positive group j and of the negative group lie respectively in
B(rj e/3, rj /20),

B(−4Re, R/4).

(6)

The cells themselves, including their tips defined below, then lie in the balls with the same
centers and radii increased by two. Since rj ≥ b this enlargement is harmless for large b, and
the proof uses (6) only in this enlarged form. Assume, with the origin included as an additional
center in this sum only, that
X
sup
|xi − xl |−s ≤ ξ.
(7)
i

l̸=i

Within positive group j the number of centers is at least c∗ rjd , and the number of centers of
that group in any ball of radius u ≥ 1 is at most C∗ ud .
Order of the constants. The dependence is as follows, and each item is chosen after those
preceding it.
1. Preliminary thresholds ξ0 > 0 and b′0 < ∞ depend only on p, s. They include the
smallness of Cs (ξ0 + b′0−s ) used in Section 5 and in the calibration of Section 7.
2. The constant C1 of the lemma is obtained under ξ ≤ ξ0 and b ≥ b′0 and depends only on
p, s. Then b0 = max{b′0 , C1 + 1}. The standing assumptions are ξ ≤ ξ0 and b ≥ b0 .
3. The counting constants c∗ , C∗ are any positive numbers for which the two counting
assumptions hold. They may depend on b and on the construction.
4. The constants C0 and C2 depend only on p, s, d, b, c∗ , C∗ .
None of these depends on H, L or τ . The thresholds in the first item never depend on c∗ , C∗ .
This is what allows b and ξ to be fixed before the counting constants are known, in Sections 6
and 7.
The reference multiset has one source at each center and M copies of zero. Assume that
its potential is at least one throughout the sets. In every cell and for every signed coordinate
direction v require a target
y = xi + tv,

1 ≤ t ≤ 2,

Vref (y) = 1.

(8)

We call these targets tips. Each can test a different movement of a source.
Lemma 3. With C1 = C1 (p, s) and C0 = C0 (p, s, d, b, c∗ , C∗ ) as above, suppose
0 ≤ τ Rs+1 ≤ 1.

L > C0 M 1−d/s ,

(9)

Then any multiset in the given sets of at most the reference size with potential at least 1 − τ at
all tips has exactly the reference size, one source per cell and M central sources. The central
P
sources satisfy |z| ≤ C1 τ Rs+1 . If τ = 0 the multiset equals the reference.
6


Proof. We first take the full size. The constants in the proof up to the use of c∗ , C∗ depend
only on p, s, and so do the smallness of ξ0 and the largeness of b0 required along the way. We
use C for such constants, allowing enlargement. The minimum center distance is at least ξ −1/s .
Vacancies. In each occupied cell mark one source. Let ei be the number of extras there,
and vi the indicator of vacancy. Denote the sums over a group by Ej , Dj or E− , D− , and the
totals by E, D. If Z is the multiset of central sources, then
#Z + E = M + D.

(10)

At a tip of a vacant cell the marked sources contribute at most Cξ, by (7). Summing the
requirement over vacant cells, each extra or central source contributes at most Cξ in total,
also by (7), since H ≪ r1 . Thus D ≤ Cξ(M + D), so #Z + E ≤ 2M . At a vacancy the total
from central sources and extras of other groups is now at most CM r1−s ≤ Cb−s . Summing
within each group gives
Dj ≤ CξEj
(11)
including the negative group. In particular any group without extras has exactly one source
per cell.
Motion of the marked sources. Write dil = |xi − xl | and ail = d−s−1
off the diagonal,
il
aii = 0. Let ui denote the distance of the mark from xi , zero in a vacant cell. At a singleton cell
choose the tip opposite a coordinate of largest absolute displacement, breaking ties arbitrarily.
√
Its new distance from the mark is at least t + ui / p. Thus the local contribution drops by at
least cui .
For comparisons with the reference, use the function
Fy (z) = |y − z|−s − |y|−s .
By (10) the external changes apart from marked displacements are a sum of Fy (z) for extras
and central sources, and of −Fy (xl ) for vacancies. More precisely let Gi (y) denote that signed
sum omitting sources and vacancies of cell i (used at singleton cells). Put gi equal to ei plus
the sum of the suprema of the positive parts of the individual signed terms over the tips in cell
i, still omitting its own extras and vacancy. At any singleton cell, for the tip chosen above,
cui ≤ τ + Gi (y) + C

X

ail ul .

(12)

l

This is the mean value theorem for the other marked sources. In particular ui ≤ C(τ + gi +
P
≥ 1 at multiple cells.
l ail ul ) for all cells, since ui ≤ 2 and gi P
For a fixed singleton cell k write U = i aki ui . The triangle inequality, splitting according
to the larger of dki , dil , gives
X

aki ail ≤ Cξakl

(l ̸= k),

X

i

aki aik ≤ Cξ.

i

Indeed the other factor sums to at most ξ. Multiplying the unsigned bound by aki and summing
P
gives U ≤ C(ξτ + i aki gi + ξU + ξuk ). Absorb the U term and substitute in (12) to obtain
0 ≤ Cτ + Gk (y) + C

X

aki gi .

(13)

i

Indeed the substituted term in uk on the right is at most Cξuk , so the remaining nonnegative
multiple of uk on the left can be discarded. The sign of Gk is essential.
The negative group. Suppose E− = 0. Choose a negative cell k and put
W =

X

|z| +

L
X
j=1

z∈Z

7

rj Ej .


For its tip y, (6) gives Fy (z) ≤ −c|z|R−s−1 throughout the central and positive sets. This
follows by squaring the distance, since ⟨y, z⟩ ≤ −cR|z| and |y − z| ≤ 5R. The absolute value
is also bounded by C|z|R−s−1 . Thus Gk (y) ≤ −c′ W R−s−1 by (11).
Here and below we use the following elementary estimates on the terms of gi . Each extra at
z in cell l contributes at most 1 at l, and otherwise at most Cd−s
il . A vacancy at l contributes at
most C|xi |−s off l and zero there. A central source contributes at most C|z||xi |−s−1 . Therefore
the sums over i for one extra or vacancy are at most 1 + Cξ and Cξ, respectively, and for a
central source at most Cξ|z|.
For positive i, aki ≤ CR−s−1 , so their weighted sum is at most CR−s−1 (ξ + r1−1 )W . At
P
negative cells only vacancies can contribute a positive term, at most CR−s−1 j rj Dj per cell.
Equation (13) now yields
W ≤ C1 τ Rs+1 .
(14)
Since τ Rs+1 ≤ 1 and rj ≥ bH ≥ b, this gives bE ≤ W ≤ C1 . As b ≥ b0 > C1 by the order of
the constants, E = 0. Then D = 0 by (11) and #Z = M by (10). If τ = 0 all central sources
are zero, and gi = 0 throughout. Taking a maximum in the unsigned motion bound forces
every ui = 0.
A test on a positive scale. Suppose instead E− ≥ 1. Put
Aj = E− +

X

Bj = b−j

El ,

X

|z|/H +

z∈Z

l>j

X

bl−j El ,

l<j

where numbered sums run over positive groups. We claim
s/d )

Aj ≤ C2 Bj + Ej
(

(15)

.

The constant can now depend on b, d, c∗ , C∗ . Since Aj ≤ 2M ≤ 4H s , we can assume Ej ≤ c4 rjd
for an arbitrarily small fixed c4 > 0.
We may choose a singleton k in group j such that
s/d

−s
el d−s
kl ≤ C3 rj Ej .

X

(16)

l in j, l̸=k

For Ej = 0 this is immediate. Otherwise discard vacant centers and all centers within
−1/d
u = c5 rj Ej
of an extra’s center. Choose c5 small and then c4 small so u ≥ 1 and at
least half the centers remain, by the counting bounds and (11). For each extra the sum over
survivors is at most Cud−s by doubled annuli. Divide the total by the number remaining to
get (16).
Write r = rj . Each extra in a later or negative group loses at least cr−s relative to zero,
since its distance to any tip in group j is at least twice the tip’s norm. Vacancies there offset
at most CξAj r−s . Earlier and central changes are bounded above by Cr−s Bj by the mean
value theorem and (11). Within the group use (16) and Dj ≤ CξEj . Thus
s/d

rs Gk (y) ≤ −cAj + CBj + C4 Ej .

(17)

For precision we bound the last sum of (13) in two parts. Outside group j, the weights are
at most Cr−s−1 . The summed bounds following the definition of W give, after multiplication
by rs , a bound
X
(
)
Cr−1 (E + D + ξ
|z|) ≤ C Bj + Ej + r−1 Aj ,
z∈Z

using rl ≥ 1 on earlier groups. Inside group j, central and earlier terms contribute at most
CξBj in these units. Later and negative extras have no positive contribution there, and
8


vacancies of those groups cost at most CξAj . Vacancies in the group cost at most CξEj . For
an extra in cell l of this group its weighted contribution before rescaling is at most
akl + C

X

−s
aki d−s
il ≤ Cdkl .

i̸=l

This follows by the same triangle split as in the motion bound. Use (16) again. Consequently
the coefficients of Aj from errors in (13) are O(ξ + b−1 ), independent of the counting constants.
Also τ rs ≤ 1/R and Aj ≥ 1. Absorption proves (15).
Summing the costs. Define Qj = Aj + Ej + Bj , and QL+1 = E− + b−1 (EL + BL ). Then
Qj − Qj+1 = (1 − b−1 )(Ej + Bj ),
d/s

As Qj ≥ 1, (15) implies Ej + Bj ≥ cQj
1−d/s

Qj

1−d/s

− Qj+1

Q1 ≤ 2M.

(18)

(split at Ej + Bj = 1). Concavity of v 1−d/s gives
−d/s

≥ (1 − d/s)Qj

(Qj − Qj+1 ) ≥ c′ > 0.

This contradicts (9) for a sufficiently large C0 . This proves the lemma for multisets of full size.
Smaller multisets. No multiset of smaller size satisfies the hypothesis. Adding sources
does not decrease the potential, so any padding of such a multiset to full size, by sources at
cell centers, still satisfies the hypothesis and by the above has exactly one source in every
cell. Recall that there are at least two cells, with centers x1 ̸= x2 say. If exactly one point is
missing, pad once at x1 and, alternatively, once at x2 . The first padding has one source in the
second cell, which therefore belongs to the original multiset. The second padding then has two
sources in the second cell, a contradiction. If at least two points are missing, pad all of them
at x1 . That cell then has at least two sources, again a contradiction. This is the only place
where two cells are needed.

5

Realizing the equalities

For a center xi as above place a tip in direction v at xi + tv v, at the unique radius between 1
and 3/2 where the reference potential equals one. Indeed in B(xi , 2) the potential from other
sources and its gradient are Os (ξ + b−s ) by (7) and M r1−s ≤ 2b−s . The radial derivative of the
own term on [1, 3/2] is bounded away from zero in absolute value. Thus the radii exist, vary
continuously with the centers and are strictly above one.
One possible cell is the union of the core B(xi , 1/2) and the following closed cones, one at
each tip yv ,
{yv − uv + w : 0 ≤ u ≤ 1/100, w ⊥ v, |w| ≤ 4u}.
(19)
All are inside B(xi , 2). On a cone the squared radius falls by at least 2tv u − 17u2 ≥ u. The
resulting increase of the own term dominates the possible drop of the other terms, at most
Cs (ξ + b−s )u. Thus the entire cell has potential at least one. Any compact subset retaining
the center and tips also works. The central set needs no calibration since M ≥ H s .

6

A fixed body with null boundary

Here p = d. The order of the choices is as follows. First fix b ≥ b0 (p, s). Then fix the lattice
spacing K so large that (7) holds with ξ ≤ ξ0 (p, s). The counting constants c∗ , C∗ then depend
on K, and Lemma 3 supplies C0 . The number α in (20) is chosen after C0 . Only then do L
and H vary. In (6) use one negative center −4Re and, for each positive group, a cubic lattice
of large fixed spacing K restricted to B(rj e/3, rj /40). Include the origin in checking (7). The
9


A cell in the plane

One test on each scale
M

⊖

0

1

2

···

L

Figure 1 Tests for a proposed redistribution. Left: the M central sources at 0, the negative
group ⊖ and the positive groups 1, . . . , L, each drawn as one cell with its center and four
tips. Each positive group measures what is lost to larger scales. The opposite group detects
movement away from zero. Right: a cell with its core, center, and the cone at each tip. It
keeps its center and all its tips even when refined. Distances are schematic. The figure is
drawn by the source of this file and needs no external file.
centers are at least K apart for large H, so the sum is O(K −s ) by packing and s > d. This
gives the required constants independent of H, L. Each positive group is nonempty for large
H, with at least c∗ rjd centers. Use the solid cells of Section 5. Use as central set the closed
ball of radius H/8 centered at He/2 together with the closed truncated cone
{z : |z| ≤ H/4, ⟨z, e⟩ ≥ |z|/2}.
It contains 0 and He/2. Take

H = αL1/(s−d)

(20)

for fixed α > 0 sufficiently small that the first inequality of (9) holds for large L. Let J be the
reference size of this arrangement. Then J ≤ CRd , including M , for large L.
Adding one arrangement. Begin with a closed unit ball centered at −e. At any finite
stage let F be the current compact set. It contains zero and the initial ball. Pick a point w on
the positive first axis arbitrarily near zero and at distance ∆ > 0 from F . This is possible
since all earlier additions are finitely many compact sets a positive distance from zero.
Put pn = Pn (F ), p0 = 0 and q = s/d. There are arbitrarily large n such that
pn − pl ≥ cF (n − l)nq−1

(0 ≤ l < n).

(21)

Indeed, by (3), pn − cF nq has unbounded record highs for small cF > 0. At such a record use
lq ≤ lnq−1 . This choice controls losses of many points as well as of one.
For such n use
T = pn − cF nq−1 /4,

a = T −1/s ≍ n−1/d ,

L = ⌊κ logb n⌋,

R = bL H.

Choose κ > 0 with κ(s + 1) < s/d − 1. Then R = nκ+o(1) , so aR → 0, κd < s/d − 1, and
J = o(n) (indeed κd < 1). Insert the arrangement scaled by a and translated by w. Denote
this addition by G. Choose n so large that G is at distance at least ∆/2 from F and
(J + 1)(3/∆)s < cF nq−1 /4,

τ Rs+1 < 1,

τ = (n + J)(3/∆)s /T.

(22)

The second left side tends to zero by the choice of κ. At stage m require it below 1/m as well.
Freezing the count. A compact set F ′ obtained by adjoining to F points sufficiently close
to zero still satisfies
|Pl (F ′ ) − pl | < cF nq−1 /8
(0 ≤ l ≤ n).
10


Indeed, at each fixed positive count l bound the minima uniformly using l + 1 fixed targets
in F . Cap the kernel at a number above this bound. The minimum of the capped sum is
unchanged, and uniform continuity allows moving each new source or target to zero with
uniformly vanishing error. Require also dist(F ′ , G) ≥ ∆/3.
Use N = n + J. The reference arrangement and an optimum on F ′ give potential at least
T on F ′ ∪ G. Any optimum there must have at least n points on F ′ . Otherwise with l < n
such points the minimum on F ′ is at most
pl + cF nq−1 /8 + (J + n − l)(3/∆)s < T
by (21) and (22), using J + n − l ≤ (J + 1)(n − l).
Thus at most J points are on G. The remaining sources contribute at most τ T on G.
Scaling back divides the potential by T . Lemma 3 now forces the full count J there, with
M sources within C1 a/m of w in original units. The target w + aHe/2 has distance at least
aH/3 from the configuration for large m.
Passage to a single set. Repeat, taking every future addition inside all earlier allowed
neighborhoods of zero and inside B(0, 1/m) at step m, with strictly increasing sizes N . The
union with the initial ball is compact. It is the closure of its interior, and its boundary lies in
the countable union of the constituent boundaries and {0}, hence is null. The estimates apply
to the final set at every chosen size. The constants comparing a to N −1/d can be uniform,
by the initial ball for the upper estimate on pn and a fixed containing ball for the lower.
We may choose cF uniformly small and require J ≤ n. Now (20) gives M ≍ (log N )γ and
H ≍ (log N )1/(s−d) , proving the first assertion of sharpness.

7

Exact repetition on an Ahlfors regular set

Fix 0 < d < p and s > d. We construct a tree with branching number m and scale ratio b−1 ,
where b = m1/d . Here the inequality d < p supplies room between siblings. The construction
below works even when s ≤ p.
Order of the choices.
1. First the integer m ≥ 2p + 2 is fixed so large that the four requirements (R1) to (R4)
stated below hold. Each of them holds for all large m and involves only p, d, s. In
particular b = m1/d ≥ b0 (p, s) and the constant in (7) is at most ξ0 (p, s).
2. With m fixed, the counting constants are c∗ = 1 − 1/m and C∗ = 4d m.
3. Lemma 3 then supplies C0 , depending on p, s, d and on m through b, c∗ , C∗ .
4. Then D = 2C0 + 1.
5. Only then do the integers k vary. They parametrize the selected levels.
Nothing chosen at one step depends on a later step.
Nested sets. At depth n ≥ 0 the scale is an = b−n . A node is a compact set. There are
three kinds of nodes.
• Containers. The two roots B(0, 1) and B(−4e, 1/5) at depth zero, and the distinguished
balls B(0, an ) for n ≥ 1. Containers only enclose their descendants. They do not have
the shape of Section 5, carry no tips, and their radii are not tied to the cell convention.
The scale a0 = 1 attached to the roots is the unit in which the positions and spacing of
their children are measured. The radius 1/5 of the second root is chosen only so that
the second tree lies in B(−4e, 1/4), as (6) requires with R = bn in units an .
11


• Standard nodes. Every other node of depth n ≥ 1 has a center x and the shape of
Section 5 at scale an , namely the core B(x, an /2) and the 2p cones (19) scaled by an at
the tips x + tv an v. For now the tip lengths tv may be arbitrary in [1, 3/2]. A standard
node lies in B(x, 2an ).
The children are as follows. The ball B(0, an ), n ≥ 0, has the child B(0, an+1 ) and m − 1
standard children with centers in B(an e/3, an /40). The second root has m standard children
with centers in B(−4e, 1/8). A standard node of depth n with center x has m standard
children of three types.
• The central child has center x.
• For each of the 2p tips yv there is a tip child. It retains yv as its own tip in direction v.
So its center is yv − t′v an+1 v, where t′v is the child’s own length in direction v.
• The remaining m − 1 − 2p grid children have centers in B(x, an /4).
In every case the centers that are not tip children are placed, for instance on a grid, with
mutual distances at least cp m−1/p times the parent scale, and for a distinguished parent at
least that far from 0. A volume count shows that this is possible with a small constant cp
depending only on p. In particular cp ≤ 1/4, which is all that is used below.
Nesting. Requirement (R1) is b ≥ 400. All choices of lengths work for nesting. The entire
tip child in its own units lies in the infinite cone from the retained tip of slope four directed
along −v. For its own cone this is the definition. Its core is at axial depth at least 1/2 with
transverse radius at most 1/2. The other cones have depth at least 1 − 4/100 and transverse
distance at most 3/2 + 5/100. The maximum depth is less than four child units, so the child
fits in the parent’s truncated cone since 4/b ≤ 1/100. Central and grid children lie within
an /4 + 2an+1 ≤ an /2 of x, hence in the core. Standard children of a container lie inside it,
again by (R1).
Separation of siblings of every type. We claim that the centers of any two children of one
parent of depth n are at least cp m−1/p an apart. For two centers that are not tip children this
holds by construction. A tip child’s center is x+αv with α = tv an −t′v an+1 ≥ an − 32 an+1 ≥ 34 an .
It is therefore at least an /2 from the central and grid centers, which lie in B(x, an /4). Two
tip children have centers x + αv and x + α′ v ′ with distinct signed coordinate directions and
α, α′ ≥ 34 an , hence at distance at least an . Since cp ≤ 1/4 the claim follows. For a distinguished
parent the child B(0, an+1 ) is at distance at least an /4 from the other centers.
Requirement (R2) is 8/b ≤ cp m−1/p . It holds for large m because m1/p /b = m1/p−1/d → 0.
Every child lies within 2an+1 of its center, so by (R2) two sibling sets are at distance at least
1
−1/p a ≥ 4a
n
n+1 . Moreover, fix a point z in one child and order the other children by
2 cp m
distance from z. If the kth of them meets B(z, ϱ) then k centers that are cp m−1/p an separated
lie in B(z, ϱ + 2an+1 ), and ϱ ≥ 12 cp m−1/p an . Packing disjoint balls gives k ≤ (Cp ϱm1/p /an )p .
Hence
the kth nearest sibling set is at distance at least c′p an (k/m)1/p .
(23)
This argument uses only the separation of the centers and the size of the children. It therefore
applies equally to tip, central and grid children and to the children of containers. Nodes of
equal depth that are not siblings lie in distinct children of their last common ancestor, so they
are at least as far apart as those.
The set. Let A be the intersection over n of the union of the nodes of depth n. It is
compact. The center of a standard node is the center of its central child, and each tip is
retained by a tip child. By induction centers and tips, once prescribed, belong to every level
union and so to A. Also 0 ∈ A.

12


Regularity. For any choices of lengths A is Ahlfors d regular with constants depending
only on m. Let µ be the probability on A giving every node of depth n mass m−n /2. Fix
x ∈ A and an ≤ r < an−1 with n ≥ 1. Distinct nodes of depth n − 1 are at distance at least
1
−1/p a
n−2 ≥ 4an−1 by (R2) when n ≥ 2, and the two roots are at distance more than two.
2 cp m
So B(x, r) meets only the node of depth n − 1 containing x, hence at most m nodes of depth
n, and
µ(B(x, r)) ≤ m · m−n /2 ≤ (m/2) rd .
The node of depth n + 1 containing x has diameter at most 4an+1 ≤ an ≤ r, so
µ(B(x, r)) ≥ m−n−1 /2 ≥ rd /(2m2 ).
Radii between one and the diameter change the constants by a bounded factor. The same
upper bound gives the counting constant. Work in units an and let a ball of radius u ≥ 1
contain q ≥ 1 centers of depth n. A ball of radius 2u + 2 ≤ 4u about one of these centers, a
point of A, contains the q nodes, of total mass qm−n /2. If 4uan < 1 the upper bound gives
q ≤ 4d mud . Otherwise q ≤ 2mn ≤ 2(4u)d . So C∗ = 4d m.
Inverse powers. We need (7) with constant at most ξ0 . For a fixed center of depth n,
classify other centers in the same tree by the scale bl of their last common ancestor in units an ,
1 ≤ l ≤ n. Each other child of that ancestor contains ml−1 centers of depth n. By (23), which
holds for every type of child, the kth other child is at distance at least cbl (k/m)1/p , including
its whole set. Hence the sum at this ancestor is at most
Cml−1 b−ls ms/p

m
X

k −s/p .

k=1

The ratio between successive bounds is mb−s = m1−s/d < 1. Their sum is at most a constant
P
times m−s/d ms/p k≤m k −s/p , which tends to zero as m → ∞ since s/d > max(1, s/p). The
opposite tree adds O(mn b−ns ), at most O(m1−s/d ). The origin is itself the center of the
distinguished node of depth n, so it is included. All bounds are uniform in n and in the choices
of lengths, and remain valid after discarding centers. Requirement (R3) is that the resulting
bound is at most ξ0 (p, s). Requirement (R4) is b ≥ b0 (p, s).
Selected levels. Take H = bk for arbitrarily large integers k ≥ 1, and take
L = ⌈DH s−d ⌉,

n = L + k.

In units an we have R = bn and rj = bk+j . The central set consists of the points of A in the
distinguished ball of depth L, of radius H in these units. Every such point other than zero
lies in a standard child of some B(0, aj ) with j ≥ L, hence within aj /20 of aj e/3, and so in
the prescribed cone about e. The central set contains a point z0 with |z0 | ≥ H/4, namely the
center of a standard child of the distinguished ball of depth L.
The cells are the sets A ∩ Q for the nodes Q of depth n outside this ball. Since k ≥ 1 they
are standard nodes with standard parents. The positive group j, 1 ≤ j ≤ L, consists of those
descending from a standard child of the distinguished ball of depth L − j. Their centers lie
within rj /40 + 4rj /b ≤ rj /20 of rj e/3, as (6) requires, and their number is
(m − 1)mk+j−1 = (1 − 1/m)rjd ,
since bd = m. The negative group consists of the nodes of depth n in the second tree, with
centers in B(−4Re, R/5). Every group is nonempty. Thus c∗ = 1 − 1/m, and all hypotheses
on the arrangement hold with constants independent of k. Since M = ⌈H s ⌉ ≤ 2H s we have
M 1−d/s ≤ 2H s−d , so D = 2C0 + 1 gives L > C0 M 1−d/s , which is (9) with τ = 0.
13


Simultaneous calibration. Choose an increasing sequence of selected levels with each new
L larger than the preceding n. Proceed by increasing depth. Use tip lengths one at unselected
depths, and for the nodes inside the central ball at a selected depth. When depth n is reached,
all nodes of smaller depth, with their centers and tips, have been fixed. Let I be the number
of cells at the selected depth n and let B = [1, 3/2]2pI be the box of trial lengths t = (ti,v ).
The centers. Given t ∈ B, the center xi (t) of cell i is fixed if the node is a central
or grid child. If it is the tip child of its parent at the parent’s tip y in direction v, then
xi (t) = y − ti,v an v. So every center is an affine function of t.
The map. Let Vt be the potential, in units an , of one source at each xi (t) and M sources
at zero. For each i and v consider
gi,v (ϱ; t) = Vt xi (t) + ϱv = ϱ−s + Ei,v (ϱ; t),
(

)

1 ≤ ϱ ≤ 3/2.

Here Ei,v > 0 is the contribution of all sources other than the one at xi (t). For every t ∈ B
the nodes form an admissible stage of the construction. So (7) holds with constant ξ0 , the
−1/s
other centers are at distance at least ξ0
− 2 from the point tested, and the central sources
are at distance at least r1 /4. As in Section 5, Ei,v and ∂ϱ Ei,v are bounded by Cs (ξ0 + b−s )
uniformly in i, v, ϱ and t. This is the precise meaning of uniformity on the box. Since the
derivative of ϱ−s is at most −s(2/3)s+1 on the interval, the smallness in (R3) and (R4) gives
∂ϱ gi,v ≤ −cs < 0,

gi,v (1; t) > 1,

gi,v (3/2; t) < 1.

So there is exactly one ϱ = Φi,v (t) ∈ (1, 3/2) with gi,v (ϱ; t) = 1.
Continuity. There are finitely many sources. Each xl (t) is affine in t, and each tested point
stays at distance at least one from every source. So gi,v is jointly continuous on [1, 3/2] × B.
For t, t′ ∈ B put ϱ = Φi,v (t) and ϱ′ = Φi,v (t′ ). The derivative bound gives
cs |ϱ − ϱ′ | ≤ |gi,v (ϱ; t′ ) − gi,v (ϱ′ ; t′ )| = |gi,v (ϱ; t′ ) − gi,v (ϱ; t)|,
and the right side tends to zero as t′ → t by uniform continuity on the compact set [1, 3/2] × B.
Hence Φ = (Φi,v ) is a continuous map of the compact convex box B into itself, and Brouwer’s
theorem supplies a fixed point t = Φ(t).
The fixed point. Use these lengths and the centers xi (t) at depth n. Then every tip
xi + ti,v v has reference potential exactly one. For a tip child, the tip in its inherited direction
is xi + ti,v an v = y, the anchor inherited from its parent, by the definition of xi (t). So all center
and tip requirements hold simultaneously, and nesting holds since every choice of lengths is
admissible for it.
Conclusion. Continue indefinitely and let A be the resulting set. Fix a selected level. Deeper
levels do not move the centers and tips of depth n, which belong to A, and do not change
the reference potential, which involves only these centers and zero. Each cell A ∩ Q lies in
the shape of Section 5 with the calibrated lengths, where the reference potential is at least
one, and the central set is within H of the M ≥ H s central sources. So the reference multiset
is admissible and its potential is at least one on A in scaled units, with equality at the tips.
Hence PN (A) ≥ a−s
n where
N = 2mn − mk + M,

M = ⌈bks ⌉

is the reference size. Any optimum has N points and potential at least one at all tips. Lemma 3
with τ = 0 shows that it equals the reference. So the optimum is unique and PN (A) = a−s
n
exactly.
Since N ≍ mn we have an ≍ N −1/d , log N ≍ L and M ≍ Lγ . The optimum has M
coincident points at the origin. For the hole, the point z0 belongs to A and |z0 | ≥ H/4. The
14


sources of the optimum are the origin, with multiplicity M , and the centers of the cells. No cell
center lies in the central ball, and every cell center has norm at least r1 /4 = bH/4. So every
source is at distance at least H/4 from z0 in scaled units, and ρ ≥ an H/4 ≳ λ(log N )1/(s−d) .
This proves the second sharpness assertion and completes Theorem 1.

8

A finite example and the scope of the checks

This section is an illustration of the mechanism of Lemma 3 on a set of fourteen points. No
step in the proofs of Theorems 1 and 2 depends on it.
Take s = 2 on the line. For each center c in the table let tc be the tabulated radius. Let
A consist of the two points 0, 1 and the triples c − tc , c, c + tc . The reference ω0 has three
sources at 0 and one at each of the four centers.
c

1032 tc

−108
102
104
106

100000000000000029900469800000908
100014708152529583028991601516080
100000002009800105781469545009551
100000000000251029602421384280977

Proposition 4. Among the multisets of seven points of the fourteen point set A, the reference
ω0 is the unique maximizer of miny∈A Vω (y), and
1 + 86883243 · 10−40 ≤ P7 (A) ≤ 1 + 86883250 · 10−40 .
The value is slightly above one, and not equal to one, because each radius is the largest point
of the grid 10−32 Z at which the reference potential is still at least one. The radii are obtained
by bisection on that grid between one and two. On each side of a center the reference potential
decreases out to distance two, as the derivative from the other sources has magnitude at most
12/983 .
Integer form. Let D = 1040 . Multiply the sites by 1032 and translate them so that the
least becomes zero. The fourteen resulting integers are listed in Appendix A. For two sites at
squared integer distance q > 0 put
(

j

l(q) = min D, D 1064 /q

k)

(

l

u(q) = min D, D 1064 /q

,

m)

,

and use D for both at q = 0. Write u(y, x) and l(y, x) for the entries at sites y, x. They
enclose D min(1, |x − y|−2 ), with the convention that this is D when x = y. For a multiset
P
P
with counts wx the row sums x l(y, x)wx and x u(y, x)wx therefore enclose D times the
P
capped potential V̂ω (y) = x wx min(1, |x − y|−2 ). Capping does not change feasibility at level
one: Vω (y) ≥ 1 if and only if V̂ω (y) ≥ 1, because a capped term already equals one. Also
V̂ω ≤ Vω . Consequently:
• if minA Vω ≥ 1 then every upper row sum of ω is at least D;
• if every lower row sum of ω is at least D + σ then minA Vω ≥ 1 + σ/D.
Proof of Proposition 4. Lower bound. The fourteen lower row sums of ω0 minus D are listed
in Appendix A. The least is 86883243, at the site 102 + t100 . This gives the lower bound for
P7 (A). At that site no term is capped, and the upper row sum is D + 86883250. This gives
the upper bound for minA Vω0 , which equals P7 (A) once uniqueness is proved.
Uniqueness. Let w be a count vector of total seven all of whose upper row sums are at
least D. We show in four steps that w is the count vector of ω0 . Every optimum has minimum
15


at least P7 (A) ≥ 1 and so has such a count vector. The entries used are the eight upper rows
at the tips c ± tc . They are printed in full in Appendix B as the statements row2 to row13.
Call the triple at −108 negative and the others positive. Inequalities between decimal numbers
below are strict and were obtained by rounding the exact integers in the safe direction.
Step 1. Every triple is occupied. In the row of a tip y of a triple T , every entry u(y, x)
with x ∈
/ T is at most 1.0413 · 1036 . The largest occurs for y = 100 − t100 and x = 1. Seven
such entries sum to less than D.
Step 2. A triple with exactly one source has it at the center. If the source is at a tip y ′ , the
row of the opposite tip y receives u(y, y ′ ) ≤ D/4, the two tips being more than two apart, and
at most 6 · 1.0413 · 1036 from the other six sources. The sum is below D.
Step 3. The negative triple has exactly one source. Suppose it has at least two. Let T be
a positive triple with center c. We claim that T has at least two sources. If not, by Steps 1
and 2 it has one source, at c. Test the row of the outer tip y = c + tc . The other six sources
lie outside T . At least two are in the negative triple and at least one is in each of the two
other positive triples, by Step 1. Bound each of these four by the largest entry of the row in
its triple, and the two unconstrained sources by the largest entry of the row outside T . The
requirement D − u(y, c) and this bound on what is available are as follows.
c
102
104
106

required, at least

available, at most

margin, at least

2.9409 · 1036
4.0196 · 1032
5.0205 · 1028

2.0001 · 1036
3.0611 · 1032
4.0614 · 1028

9.408 · 1035
9.585 · 1031
9.591 · 1027

In each case the row sum is below D, a contradiction. So each positive triple has at least
two sources and the total is at least eight, which is impossible. Note that the three cases are
independent of one another. Each uses only the two negative sources and Step 1 for the two
other positive triples, so no ordering of the cases and no running budget is needed.
Step 4. The remaining six sources. By Steps 2 and 3 the negative triple has one source, at
−108 . Test the row of its outer tip y = −108 − t. Write u(x) for u(y, x). The exact requirement
is
∆ = D − u(−108 ) = 5980093960000178917885717.
The other six sources lie outside the negative triple, at sites to the right of y whose entries
decrease with the distance: u(0) > u(1) > u(100 − t100 ) > · · · . All are near 1024 , so all six are
needed and the comparison is delicate. This is where the explicit margins matter.
First, every positive triple is a singleton. Otherwise at least four of the six sources lie in
positive triples, with one in each. Then at most two are at 0 or 1 and the row sum of the six
is at most
2u(0) + 2u(100 − t100 ) + u(104 − t104 ) + u(106 − t106 ) = ∆ − 1920585373290586641.
So each positive triple has one source, at its center by Step 2, and three sources are at 0 or 1.
For the reference,
3u(0) + u(102 ) + u(104 ) + u(106 ) = ∆ + 97863068.
Each source at 1 in place of 0 lowers this by
u(0) − u(1) = 19999999100000028.
So a source at 1 leaves a deficit of at least 19999999100000028 − 97863068 > 0, and all three
sources are at 0. In units of the potential the reference passes this row by 9.8 · 10−33 , while a
single source at 1 loses 2.0 · 10−24 . Thus w is the reference count vector.
16


Three independent verifications. The proof above can be checked by hand from Appendix
A and the eight rows in Appendix B. Second, the Lean statement unique_counts in Appendix
B proves the same uniqueness for every count vector of total seven from the same eight rows,
following Steps 1 to 4, and reference_feasible, reference_slack and reference_tight
prove the lower bound and the two slack values. It needs no enumeration. Third, the Python
module in Appendix C recomputes the radii by bisection, rebuilds both integer matrices, and
( )
loops over all 20
7 = 77520 weakly increasing lists of seven site indices, rejecting a list as soon
as the sum of the selected entries in some upper row is below D. Exactly one list survives, the
reference. The least lower row sum is D + 86883243. The files are identical to the appendices,
and the verification script compares them character by character.
Scope of the machine checks. The Lean file imports only the core library. It proves the
integer enclosure of the capped kernel for arbitrary sites (off_diagonal, on_diagonal), the
lower feasibility and slack of the reference, and the uniqueness of the reference count vector.
It also proves discrete inequalities that mirror parts of the argument: a quadratic version of
the payment argument, the telescoping identity and a record margin. Precisely, for s = 2d
and common denominator D′ , a budget q/D′ dropping by v/D′ with qD′ ≤ Kv 2 at each step
satisfies L2 D′ ≤ 9Kqinitial for the number L of steps. These are statements about integers only.
The geometric estimates providing such inequalities, the construction of the compact sets,
Lemma 3, Theorem 2 and all asymptotic results are proved in the manuscript and are not
formalized. The finite code does not establish them. The sharp rates concern worst cases over
the indicated sets. The proof leaves open the optimal occupancy bound for Ahlfors regular
sets of full ambient dimension.

References
[1] S. Borodachov. Problem 1.45 in Minimal energy problems with Riesz potentials. American
Institute of Mathematics problem list, workshop of May 2021. Problem list, Section 1.
[2] A. Reznikov, E. B. Saff and A. Volberg. Covering and separation of Chebyshev points for
nonintegrable Riesz potentials. arXiv 1703.00106, 2017. Journal of Complexity 46 (2018),
pages 19 to 44.
[3] D. Hardin, M. Petrache and E. B. Saff. Unconstrained polarization (Chebyshev) problems.
Basic properties and Riesz kernel asymptotics. arXiv 1902.08497, version 4, 2021.
[4] A. Anderson, A. Reznikov, O. Vlasiuk and E. White. Polarization and covering on sets of
low smoothness. arXiv 2106.11956, version 2, 2022.
[5] P. Mattila. Geometry of Sets and Measures in Euclidean Spaces. Cambridge University
Press, 1995.

A

Data of the finite example

The fourteen sites, scaled by 1032 and translated so that the least is zero, and the lower row
sums of the reference minus D = 1040 . The letters are the names of the count variables in
Appendix B.

17


scaled, translated coordinate

lower row sum minus D

10000000100000000000000029900469800000908
10000000200000000000000029900469800000908
0
100000000000000029900469800000908
200000000000000059800939600001816
10000009999985291847470446871478198484828
10000010100000000000000029900469800000908
10000010200014708152529612929461401516988
10000999999999997990199924119000254991357
10001000100000000000000029900469800000908
10001000200000002009800135681939345010459
10099999999999999999749000298048415719931
10100000100000000000000029900469800000908
10100000200000000000251059502891184281885

20001000100010001000000000000000000000000
20001020404080611101310171219182516301824
97863061
5980094079405921386048822
238811488414809013
120041622747081479251493986978962811
3000102040408061006131019121910221629
86883243
161224371342284755079745498697
402040609101014191816222926223038
138736586
201236447310049980287207
50206021102160221022602310235
95023668

site
z
h
a
b
c
d
e
f
g
i
j
k
l
m

0
1
−108 − tc
−108
−108 + tc
102 − tc
102
102 + tc
104 − tc
104
104 + tc
106 − tc
106
106 + tc

The translation is 1040 + t with t = 100000000000000029900469800000908 the first radius.
Every entry l(q) and u(q) is determined by these integers through the formulas of Section 8.
The first two slacks are large because three sources lie at 0 and at distance one from 1.

B

The Lean source

The complete file Crowding.lean for Lean 4.36.0, with no dependency beyond the core library.
In this listing the subtraction sign of the source is printed as a minus sign. The file contains
no proof placeholders. The axiom audit reports only propext and Quot.sound.
import Init
namespace Crowding
set_option maxHeartbeats 1500000
set_option maxRecDepth 8000
/− A kernel checked integer enclosure for the finite example. −/
def scale : Nat := 100000000000000000000000000000000
def unit : Nat := 10000000000000000000000000000000000000000
def weight (up : Bool) (x y : Nat) : Nat :=
let q := ((x−y)+(y−x))^2
if q = 0 then unit else
min unit ((unit * scale^2 + (if up then q−1 else 0)) / q)
def sites : List Nat := [
10000000100000000000000029900469800000908,
10000000200000000000000029900469800000908,
0,
100000000000000029900469800000908,
200000000000000059800939600001816,
10000009999985291847470446871478198484828,
10000010100000000000000029900469800000908,
10000010200014708152529612929461401516988,
10000999999999997990199924119000254991357,
10001000100000000000000029900469800000908,
10001000200000002009800135681939345010459,
10099999999999999999749000298048415719931,
10100000100000000000000029900469800000908,
10100000200000000000251059502891184281885]
structure Counts where
z : Nat
h : Nat
a : Nat
b : Nat
c : Nat
d : Nat
e : Nat
f : Nat
g : Nat
i : Nat
j : Nat
k : Nat
l : Nat
m : Nat

18


def total (w : Counts) : Nat :=
w.z + w.h + w.a + w.b + w.c + w.d + w.e + w.f + w.g + w.i + w.j + w.k + w.l + w.m
def value (up : Bool) (y : Nat) (w : Counts) : Nat :=
weight up 10000000100000000000000029900469800000908 y * w.z +
weight up 10000000200000000000000029900469800000908 y * w.h +
weight up 0 y * w.a +
weight up 100000000000000029900469800000908 y * w.b +
weight up 200000000000000059800939600001816 y * w.c +
weight up 10000009999985291847470446871478198484828 y * w.d +
weight up 10000010100000000000000029900469800000908 y * w.e +
weight up 10000010200014708152529612929461401516988 y * w.f +
weight up 10000999999999997990199924119000254991357 y * w.g +
weight up 10001000100000000000000029900469800000908 y * w.i +
weight up 10001000200000002009800135681939345010459 y * w.j +
weight up 10099999999999999999749000298048415719931 y * w.k +
weight up 10100000100000000000000029900469800000908 y * w.l +
weight up 10100000200000000000251059502891184281885 y * w.m
def passes (up : Bool) (w : Counts) : Prop :=
∀ y, y ∈ sites → unit ≤ value up y w
def reference : Counts := ⟨3, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0⟩
theorem reference_size : total reference = 7 := by decide
theorem reference_feasible : passes false reference := by
intro y hy
simp only [sites, List.mem_cons, List.not_mem_nil, or_false] at hy
rcases hy with rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl <;> decide
theorem row2 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 999999980000000299999991 * w.z +
999999960000001199999963 * w.h +
10000000000000000000000000000000000000000 * w.a +
9999999999999994019906039999821082114283 * w.b +
2499999999999998504976509999955270528571 * w.c +
999998000005941617681049 * w.d +
999997980003060295878796 * w.e +
999997960000179574250629 * w.f +
999800029996000901779459 * w.g +
999800010001999600019998 * w.i +
999799990007998898020596 * w.j +
980296049406920890157537 * w.k +
980296029995118219850018 * w.l +
980296010583316126130683 * w.m := by
exact h 0 (by simp [sites])
theorem row4 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 1000000020000000300000010 * w.z +
1000000000000000000000006 * w.h +
2499999999999998504976509999955270528571 * w.a +
9999999999999994019906039999821082114283 * w.b +
10000000000000000000000000000000000000000 * w.c +
999998040005822818092789 * w.d +
999998020002940296118815 * w.e +
999998000000058374318975 * w.f +
999800069984004500899707 * w.g +
999800049990001999620077 * w.i +
999800029996000098100556 * w.j +
980296088230527960439770 * w.k +
980296068818724136955815 * w.l +
980296049406920890060090 * w.m := by
exact h 200000000000000059800939600001816 (by simp [sites])
theorem row5 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 1020307082288100241870222329998535066 * w.z +
1041235945096354696139657148005454403 * w.h +
999998000005941617681049 * w.a +
999998020005881917888107 * w.b +
999998040005822818092789 * w.c +
10000000000000000000000000000000000000000 * w.d +
9997059018356086850914156982936960067108 * w.e +
2499264754589021712728539245734240016777 * w.f +
102030402029448159424161984085829 * w.g +
102009792949550337525757096379559 * w.i +
101989190113251587312518459449352 * w.j +
10002000297097491879874672319 * w.k +
10001980291126312421009022846 * w.l +
10001960285215156727990222302 * w.m := by
exact h 10000009999985291847470446871478198484828 (by simp [sites])

19


theorem row7 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 980293194295569651083642712706824367 * w.z +
999997058375983963191985580789470514 * w.h +
999997960000179574250629 * w.a +
999997980000118674286014 * w.b +
999998000000058374318975 * w.c +
2499264754589021712728539245734240016777 * w.d +
9997059018356086850914156982936960067108 * w.e +
10000000000000000000000000000000000000000 * w.f +
102071644996330225086807324783723 * w.g +
102051023419825598349561996427655 * w.i +
102030408091968157683360030141518 * w.j +
10002040315104984612204848660 * w.k +
10002020309013739244335629372 * w.l +
10002000302982518122623965479 * w.m := by
exact h 10000010200014708152529612929461401516988 (by simp [sites])
theorem row8 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 100020003000802130639286174623574 * w.z +
100040012003603001485717582215453 * w.h +
999800029996000901779459 * w.a +
999800049990002401459541 * w.b +
999800069984004500899707 * w.c +
102030402029448159424161984085829 * w.d +
102051020387646782395801258305908 * w.e +
102071644996330225086807324783723 * w.f +
10000000000000000000000000000000000000000 * w.g +
9999999598039990961595161868577954873618 * w.i +
2499999899509997740398790467144488718405 * w.j +
10203040506070394888776309368 * w.k +
10203019893898582839606988915 * w.l +
10202999281789231759411262418 * w.m := by
exact h 10000999999999997990199924119000254991357 (by simp [sites])
theorem row10 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 99980002999198210536738381931504 * w.z +
99999999999598039978844917879938 * w.h +
999799990007998898020596 * w.a +
999800010001999198180558 * w.b +
999800029996000098100556 * w.c +
101989190113251587312518459449352 * w.d +
102009795979891891022621370703359 * w.e +
102030408091968157683360030141518 * w.f +
2499999899509997740398790467144488718405 * w.g +
9999999598039990961595161868577954873618 * w.i +
10000000000000000000000000000000000000000 * w.j +
10203081730602231333201161859 * w.k +
10203061118305496586469184546 * w.l +
10203040506071223313447953489 * w.m := by
exact h 10001000200000002009800135681939345010459 (by simp [sites])
theorem row11 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 10000020000030000090206121103 * w.z +
10000040000120000370207021723 * w.h +
980296049406920890157537 * w.a +
980296068818724137004539 * w.b +
980296088230527960439770 * w.c +
10002000297097491879874672319 * w.d +
10002020306071217293871866297 * w.e +
10002040315104984612204848660 * w.f +
10203040506070394888776309368 * w.g +
10203061118305082372878171040 * w.i +
10203081730602231333201161859 * w.j +
10000000000000000000000000000000000000000 * w.k +
9999999999949794079515912191388474882029 * w.l +
2499999999987448519878978047847118720508 * w.m := by
exact h 10099999999999999999749000298048415719931 (by simp [sites])
theorem row13 (w : Counts) (h : passes true w) :
10000000000000000000000000000000000000000 ≤ 9999980000029999909794280134 * w.z +
9999999999999999949794079516 * w.h +
980296010583316126130683 * w.a +
980296029995118219801295 * w.b +
980296049406920890060090 * w.c +
10001960285215156727990222302 * w.d +
10001980294068816713329875346 * w.e +
10002000302982518122623965479 * w.f +
10202999281789231759411262418 * w.g +
10203019893898997050687624603 * w.i +
10203040506071223313447953489 * w.j +
2499999999987448519878978047847118720508 * w.k +
9999999999949794079515912191388474882029 * w.l +

20


10000000000000000000000000000000000000000 * w.m := by
exact h 10100000200000000000251059502891184281885 (by simp [sites])
theorem pin0 (w : Counts) (n : total w = 7) (h : passes true w) :
1 ≤ w.a + w.b + w.c ∧ (w.a + w.b + w.c = 1 → w.b = 1) := by
have x := row2 w h
have y := row4 w h
unfold total at n
constructor
· omega
· intro hs
omega
theorem pin1 (w : Counts) (n : total w = 7) (h : passes true w) :
1 ≤ w.d + w.e + w.f ∧ (w.d + w.e + w.f = 1 → w.e = 1) := by
have x := row5 w h
have y := row7 w h
unfold total at n
constructor
· omega
· intro hs
omega
theorem pin2 (w : Counts) (n : total w = 7) (h : passes true w) :
1 ≤ w.g + w.i + w.j ∧ (w.g + w.i + w.j = 1 → w.i = 1) := by
have x := row8 w h
have y := row10 w h
unfold total at n
constructor
· omega
· intro hs
omega
theorem pin3 (w : Counts) (n : total w = 7) (h : passes true w) :
1 ≤ w.k + w.l + w.m ∧ (w.k + w.l + w.m = 1 → w.l = 1) := by
have x := row11 w h
have y := row13 w h
unfold total at n
constructor
· omega
· intro hs
omega
theorem unique_counts (w : Counts) (n : total w = 7) (h : passes true w) :
w = reference := by
have na := (pin0 w n h).1
have nd := (pin1 w n h).1
have ng := (pin2 w n h).1
have nk := (pin3 w n h).1
have hb := n
unfold total at n
have ne : w.a + w.b + w.c = 1 := by
rcases Nat.eq_or_lt_of_le na with v | v
· exact v.symm
have t1 : 2 ≤ w.d + w.e + w.f := by
rcases Nat.eq_or_lt_of_le nd with e | e
· have d := (pin1 w hb h).2 e.symm
have := row7 w h
omega
· exact e
have t2 : 2 ≤ w.g + w.i + w.j := by
rcases Nat.eq_or_lt_of_le ng with e | e
· have g := (pin2 w hb h).2 e.symm
have := row10 w h
omega
· exact e
have t3 : 2 ≤ w.k + w.l + w.m := by
rcases Nat.eq_or_lt_of_le nk with e | e
· have k := (pin3 w hb h).2 e.symm
have := row13 w h
omega
· exact e
omega
have hn := (pin0 w hb h).2 ne
have ht := row2 w h
have sd : w.d + w.e + w.f = 1 := by omega
have sg : w.g + w.i + w.j = 1 := by omega
have sk : w.k + w.l + w.m = 1 := by omega
have hd := (pin1 w hb h).2 sd
have hg := (pin2 w hb h).2 sg
have hk := (pin3 w hb h).2 sk
clear h hb

21


cases w
simp only [Counts.mk.injEq, reference]
simp only at *
repeat’ apply And.intro
all_goals omega
/− The least lower row sum of the reference is unit + 86883243,
attained at the outer tip of the triple centered at 100. −/
theorem reference_slack : ∀ y, y ∈ sites → unit + 86883243 ≤ value false y reference := by
intro y hy
simp only [sites, List.mem_cons, List.not_mem_nil, or_false] at hy
rcases hy with rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl | rfl <;> decide
theorem reference_tight :
value false 10000010200014708152529612929461401516988 reference = unit + 86883243 ∧
value true 10000010200014708152529612929461401516988 reference = unit + 86883250 := by
decide
/− Integer enclosure of the normalized, capped inverse square.
The denominator q is the squared spacing in grid units. −/
theorem round_down (m q : Nat) :
min unit (m / q) * q ≤ min (unit*q) m := by
apply Nat.le_min.mpr
constructor
· exact Nat.mul_le_mul_right q (Nat.min_le_left _ _)
· exact Nat.le_trans (Nat.mul_le_mul_right q (Nat.min_le_right _ _))
(Nat.div_mul_le_self m q)
theorem round_up (m q : Nat) (hq : 0 < q) :
min (unit*q) m ≤ min unit ((m + (q−1)) / q) * q := by
have he := Nat.div_add_mod (m + (q−1)) q
have hr := Nat.mod_lt (m + (q−1)) hq
rw [Nat.mul_comm q] at he
rcases Nat.le_total unit ((m + (q−1))/q) with h | h
· rw [Nat.min_eq_left h]
exact Nat.min_le_left _ _
· rw [Nat.min_eq_right h]
exact Nat.le_trans (Nat.min_le_right _ _) (by omega)
theorem off_diagonal (x y : Nat) (hne : x ̸= y) :
let q := ((x−y)+(y−x))^2
weight false x y * q ≤ min (unit*q) (unit*scale^2) ∧
min (unit*q) (unit*scale^2) ≤ weight true x y * q := by
have h := Nat.pow_pos (a := (x−y)+(y−x)) (n := 2) (by omega)
simp only [weight, ite_eq_right (Nat.ne_of_gt h), Bool.false_eq_true, ite_false, ite_true,
Nat.add_zero]
exact ⟨round_down .., round_up _ _ h⟩
theorem on_diagonal (x : Nat) (up : Bool) : weight up x x = unit := by
simp [weight]
/− A trajectory is read from the innermost positive scale outwards.
q/D is the current budget and v/D its drop. −/
inductive Payments (D K : Nat) : Nat → Nat → Prop
| stop (q : Nat) : Payments D K 0 q
| pay {n q v : Nat} (tail : Payments D K n q) (pos : 0 < v)
(cost : (q + v)*D ≤ K*v*v) : Payments D K (n+1) (q+v)
theorem scale_bound (q n v D K : Nat) (pos : 0 < v)
(ih : n*n*D ≤ 9*K*q) (cost : (q+v)*D ≤ K*v*v) :
(n+1)*(n+1)*D ≤ 9*K*(q+v) := by
have hD : D ≤ K*v := by
apply Nat.le_of_mul_le_mul_right _ pos
rw [Nat.mul_comm D]
exact Nat.le_trans (Nat.mul_le_mul_right D (Nat.le_add_left v q)) cost
have hn : n*D ≤ 3*K*v := by
apply Nat.mul_self_le_mul_self_iff.mp
calc
_ = n*n*D*D := by ac_rfl
_ ≤ 9*K*q*D := Nat.mul_le_mul_right D ih
_ ≤ 9*K*((q+v)*D) := by
rw [← Nat.mul_assoc]
exact Nat.mul_le_mul_right D (Nat.mul_le_mul_left _ (Nat.le_add_right q v))
_ ≤ 9*K*(K*v*v) := Nat.mul_le_mul_left _ cost
_ = 3*K*v*(3*K*v) := by
rw [show (9:Nat) = 3*3 by decide]
ac_rfl
rw [Nat.mul_add (9*K), Nat.add_mul, Nat.mul_add n, Nat.one_mul, Nat.mul_one,
Nat.add_mul, Nat.add_mul, Nat.add_mul, Nat.one_mul]
rw [Nat.mul_assoc 3] at hn
rw [Nat.mul_assoc 9 K v]
omega

22


theorem payment_length {D K L q : Nat} (p : Payments D K L q) :
L*L*D ≤ 9*K*q := by
induction p with
| stop => simp
| pay _ hv hc ih => exact scale_bound _ _ _ _ _ hv ih hc
theorem quadratic_obstruction {D K L q M : Nat}
(p : Payments D K L q) (start : q ≤ 2*M*D) (hd : 0 < D) :
L*L ≤ 18*K*M := by
apply Nat.le_of_mul_le_mul_right _ hd
calc
_ ≤ 9*K*q := payment_length p
_ ≤ 9*K*(2*M*D) := Nat.mul_le_mul_left _ start
_ = 18*K*M*D := by
rw [show (18:Nat) = 9*2 by decide]
ac_rfl
theorem recurrence (b x a e f r : Nat)
(old : x = a+e+f) (new : b*r = b*a+(e+f)) :
b*x = b*r + (b−1)*(e+f) ∨ b = 0 := by
cases b with
| zero => exact Or.inr rfl
| succ b =>
left
rw [old, Nat.add_assoc, Nat.mul_add, new, Nat.succ_sub_one, Nat.succ_mul b (e+f)]
omega
theorem record_margin (old now loss step allowance outside : Nat)
(hl : 1 ≤ loss) (gap : old + loss * (4*step) ≤ now)
(cap : (allowance+1)*outside ≤ step) (hs : 0 < step) :
old + (allowance+loss)*outside + 2*step < now := by
have g : allowance + loss ≤ loss * (allowance+1) := by
rw [Nat.mul_add, Nat.mul_one]
exact Nat.add_le_add_right (Nat.le_mul_of_pos_left _ hl) _
have j := Nat.le_trans (Nat.mul_le_mul_right outside g)
(by rw [Nat.mul_assoc]; exact Nat.mul_le_mul_left loss cap :
loss * (allowance+1) * outside ≤ loss * step)
rw [Nat.mul_left_comm loss] at gap
have := Nat.le_mul_of_pos_left step hl
omega
end Crowding

C

The exact enumeration

The complete module finite.py. It uses integers and exact fractions only. The function
enumeration is the loop over the 77520 multisets.
"""Reconstruct the fourteen sites, the two integer bounds and their Lean expressions."""
from fractions import Fraction as Q
from functools import cache
from pathlib import Path
from itertools import combinations_with_replacement
from math import comb
SCALE = 10**32
UNIT = 10**40
CENTERS = (−10**8, 100, 10000, 10**6)
NAMES = ’z h a b c d e f g i j k l m’.split()
ROOT = Path(__file__).resolve().parent
def require(condition, detail):
if not condition:
raise ArithmeticError(detail)
def good(y, sources):
return y in sources or sum((Q(1, (x−y)**2) for x in sources), Q(0)) >= 1
REFERENCE = (0, 0, 0, *CENTERS)
INDICES = (0, 0, 0, 3, 6, 9, 12)
def passes(center, r):
return all(good(center+sign*Q(r, SCALE), REFERENCE) for sign in (−1, 1))

23


@cache
def radii():
answer = []
for c in CENTERS:
l, r = SCALE, 2*SCALE
require(passes(c, l) and not passes(c, r), c)
while l+1 < r:
mid = (l+r)//2
if passes(c, mid):
l = mid
else:
r = mid
require(passes(c, l) and not passes(c, l+1), (c,l))
answer.append(l)
return tuple(answer)
def sites():
return (0, SCALE, *(c*SCALE+v for c,t in zip(CENTERS,radii(),strict=True)
for v in (−t,0,t)))
def weight(dist, upper):
if dist == 0:
return UNIT
den = dist*dist
return min(UNIT, (UNIT*SCALE*SCALE+(den−1 if upper else 0))//den)
@cache
def matrix(upper):
return tuple(tuple(weight(x−y,upper) for x in sites()) for y in sites())
def mask(rows, choices):
return all(sum(row[i] for i in choices) >= UNIT for row in rows)
def enumeration():
"""All nonnegative integer count vectors via sorted lists of positions."""
rows = matrix(True)
require(mask(matrix(False), INDICES), ’lower certificate’)
survivors = []
visited = 0
for v in combinations_with_replacement(range(len(rows)), 7):
visited += 1
if mask(rows, v):
survivors.append(v)
require(visited == comb(20,7) and survivors == [INDICES], (visited,survivors))
return visited
def lean_data():
points = [x−min(sites()) for x in sites()]
lines = [’def scale : Nat := ’+str(SCALE), ’def unit : Nat := ’+str(UNIT),
’def weight (up : Bool) (x y : Nat) : Nat :=’,
’ let q := ((x−y)+(y−x))^2’,
’ if q = 0 then unit else’,
’
min unit ((unit * scale^2 + (if up then q−1 else 0)) / q)’, ’’,
’def sites : List Nat := [\n ’+’,\n ’.join(map(str,points))+’]’, ’’,
’structure Counts where’]
lines += [’ ’+v+’ : Nat’ for v in NAMES]
lines += [’’, ’def total (w : Counts) : Nat :=’,
’ ’+’ + ’.join(’w.’+v for v in NAMES), ’’,
’def value (up : Bool) (y : Nat) (w : Counts) : Nat :=’]
lines += [’ ’+’ +\n ’.join(f’weight up {x} y * w.{v}’ for x,v in zip(points,NAMES,strict=True)),
’’, ’def passes (up : Bool) (w : Counts) : Prop :=’,
’ ∀ y, y ∈ sites → unit ≤ value up y w’, ’’,
’def reference : Counts := ⟨’+’, ’.join(str(INDICES.count(i)) for i in range(len(points)))+’⟩’,
’’, ’theorem reference_size : total reference = 7 := by decide’, ’’,
’theorem reference_feasible : passes false reference := by’,
’ intro y hy’,’ simp only [sites, List.mem_cons, List.not_mem_nil, or_false] at hy’,
’ rcases hy with ’+’ | ’.join([’rfl’]*len(points))+’ <;> decide’,’’]
for i in (2,4,5,7,8,10,11,13):
form = ’ +\n
’.join(f’{a} * w.{v}’ for a,v in zip(matrix(True)[i],NAMES,strict=True))
lines += [f’theorem row{i} (w : Counts) (h : passes true w) :’,
f’
{UNIT} ≤ {form} := by’,f’ exact h {points[i]} (by simp [sites])’,’’]
return ’\n’.join(lines)

24
