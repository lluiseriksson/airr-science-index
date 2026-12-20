# Uniform distance to the complex cube for homogeneous holomorphic polynomials in a fixed number of variables

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/](https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/ARR-2026-7CWDMCEGER8SSBME-v1.pdf](https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/ARR-2026-7CWDMCEGER8SSBME-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7CWDMCEGER8SSBME` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Complex Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P077, Complex Analysis, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267cwdmceger8ssbme.v1](https://n2t.net/ark:/77985/a1arr20267cwdmceger8ssbme.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform distance to the complex cube for homogeneous holomorphic polynomials in a fixed number of variables. AIRR.SCIENCE, ARR-2026-7CWDMCEGER8SSBME (v1). https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/

```bibtex
@article{arr_2026_7cwdmceger8ssbme,
  author  = {Lluis Eriksson},
  title   = {{Uniform distance to the complex cube for homogeneous holomorphic polynomials in a fixed number of variables}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7CWDMCEGER8SSBME (v1)},
  url     = {https://airr.science/papers/ARR-2026-7CWDMCEGER8SSBME/},
}
```

## Abstract

For each fixed d 2 we prove a degree-independent bound on the complex Banach--Mazur distance from the homogeneous holomorphic polynomials on the unit sphere of ^d, with the supremum norm, to the complex cube of the same dimension. The proof uses a flag of complete intersections. Uniform linear extensions along this flag split off point values. A finite difference identity expresses the remaining summand in terms of much smaller degrees, with terms on both sides of an isomorphism. A direct sum argument handles both signs while keeping the distortion independent of the depth of the degree induction.

## Full Text

AIRR.SCIENCE · ARR-2026-7CWDMCEGER8SSBME v1 [Mathematics] 14 Dec 2026

Uniform distance to the complex cube for homogeneous
holomorphic polynomials in a fixed number of variables
Lluis Eriksson

Abstract
For each fixed d ≥ 2 we prove a degree-independent bound on the complex Banach–Mazur
distance from the homogeneous holomorphic polynomials on the unit sphere of Cd , with the
supremum norm, to the complex cube of the same dimension. The proof uses a flag of complete
intersections. Uniform linear extensions along this flag split off point values. A finite difference
identity expresses the remaining summand in terms of much smaller degrees, with terms on
both sides of an isomorphism. A direct sum argument handles both signs while keeping the
distortion independent of the depth of the degree induction.

1

Statement and plan

Write k = d − 1, let Xn be the space of degree n homogeneous holomorphic polynomials on Ck+1 ,
and put
!
n+k
∥f ∥ = max |f (z)|,
Dn =
,
Qa = ℓa∞ (C).
k
|z|2 =1
The unit ball of Qa is the complex cube, a polydisc. We use Q0 = {0}. All Banach space
isomorphisms are complex linear.
Theorem 1. For every integer k ≥ 1 there is Mk < ∞ such that for every n ≥ 0 there is a linear
bijection Jn : Xn → QDn with
∥Jn ∥∥Jn−1 ∥ ≤ Mk .
Bourgain [1] proved this for k = 1 and left the several-variable case aside. Theorem 1 addresses
the extension recorded as P077 in the Bourgain problems bank [2]. The constant may depend on
the number of variables. The construction imposes no orthogonality condition on the basis.
L

We use the maximum norm on every direct sum. The notation U ←→ V means that an
isomorphism and its inverse both have norm at most L. Such bounds take their maximum under
direct sums and multiply under composition. Equalities of spaces below allow canonical linear
isometries, including permutations of summands.
The argument views polynomials as sections on projective space. A cut by one equation of
degree m produces two spaces. In one the degree drops by m, and in the other the complex
dimension of the variety drops by one. After k drops in dimension we have a space of arbitrary
values at mk points. We make at most T cuts along any path, with T fixed and n close to
(T + 1)m. Only Ok (T k−1 ) paths can use all T cuts and still have positive-dimensional varieties.
Their remaining degrees are at most (k + 1)m. The proof absorbs these spaces using some of the
point coordinates already obtained.
1


We first prove the direct sum argument and the requisite counts. We then construct the cuts
geometrically. The analytic difficulty is that the varieties vary with m. Adjunction gives a positive
line bundle after each cut, and a localized energy estimate gives uniform control of the extension
in the supremum norm.

2

An induction with a fixed isomorphism bound

The following version of finite decomposition is inspired by the rearrangement in [1, Lemma 4.1].
Here smaller spaces occur on both sides of a relation.
Lemma 2. Let Xi be a sequence of finite-dimensional spaces, Di = dim Xi . Suppose L ≥ 1 and
C ≥ 1 are fixed. Assume that for every i there is a space Fi with
L

Xi ⊕ Fi ←→ Qui ,

ui ≤ CDi .

(1)

L

For each n suppose either Xn ←→ QDn or that there are a space R, an integer p, and two finite
sums E, O of spaces Xi with i < n, repetitions allowed, such that
L

Xn ←→ Qp ⊕ R,

L

L

R ⊕ E ←→ O,

Xn ⊕ E ←→ Qp ⊕ O,

(C + 2)(dim E + dim O) ≤ p ≤ Dn .

(2)
(3)

L4

Then Xn ←→ QDn for every n.
Proof. Call (a, b) admissible for Y if there exist U, V with
L

L

U ←→ Qa ,

V ←→ Qb ,

L

Y ⊕ U ←→ V.

(4)

These three maps are kept separate. Admissible pairs add under direct sums. If p ≥ a, three
successive maps give
L

L

L

Qp ⊕ Y ←→ Qp−a ⊕ Y ⊕ U ←→ Qp−a ⊕ V ←→ Qp−a+b .

(5)

We show by strong induction that Xn has an admissible pair with both entries at most 2Dn .
In the first case take (0, Dn ). In the other case put w = dim E + dim O. By induction, write
L

L

O ⊕ A′ ←→ B ′ ,

E ⊕ A ←→ B,

where A, B, A′ , B ′ are individually L-isomorphic to cubes of sizes a, b, a′ , b′ respectively. We have
L
L
a, b ≤ 2 dim E and a′ , b′ ≤ 2 dim O. By (1) take E ⊕ F ←→ Qu , O ⊕ G ←→ Qv with u + v ≤ Cw.
L

Whenever Y ⊕ E ←→ Qs ⊕ O, apply the following four maps in parallel.
Y ⊕E
B
O ⊕ A′
F ⊕G

−→
−→
−→
−→

Qs ⊕ O
E⊕A
B′
F ⊕ G.

The second map uses the inverse and the last is the identity. Regrouping gives (4) with
U = (E ⊕ F ) ⊕ (O ⊕ G) ⊕ B ⊕ A′ ,

V = Qs ⊕ (E ⊕ F ) ⊕ (O ⊕ G) ⊕ A ⊕ B ′ .
2

(6)


Thus (u + v + b + a′ , s + u + v + a + b′ ) is admissible. In particular every one of the three bounds
in (4) is still L.
Use (Y, s) = (Xn , p) to close the induction, since the entries are at most (C + 2)w and
p + (C + 2)w respectively. Use (Y, s) = (R, 0) to get an admissible pair for R with first entry at
most p. Combine the first map in (2) with (5). The resulting cube has dimension Dn by bijectivity.
The maps of cost L4 are used only for the conclusion. The induction uses (4) throughout.

3

How the flag gives the induction hypotheses

Suppose (1) holds for our polynomial spaces with a fixed integer C and a fixed bound. Set
b = k + k!(C + 2)3k−1 2k (k + 1)k ,

T = 2b.

(7)

It suffices to treat large n, since any two complex normed spaces of the same finite dimension are
linearly isomorphic. Write n = (T + 1)m + r with 0 ≤ r ≤ T and take m > T . Consider spaces
Hc,j for 0 ≤ c ≤ k, j ≥ 0, c + j ≤ T , with
H0,j = X(j+1)m+r ,

Hk,j = Qmk ,

K

Hc,j+1 ←→ Hc,j ⊕ Hc+1,j

(8)

(c < k, c + j < T ).

(9)

Here K ≥ 1 must be independent of m, r. We prove that these data suffice.
Expand H0,T = Xn by (9) until c = k or j = 0. Starting from (c, j) the number of point spaces
j
obtained is k−c
by Pascal’s identity, including the boundary value one at c = k. The paths

ending at (c, 0) for c < k occur with multiplicity Tc . Thus
T

KT

!

Xn ←→ Qp ⊕ R,

p=

T
mk ,
k

R=

(c)
k−1
MM

Hc,0 .

(10)

c=0 ν=1

In particular p ≤ Dn .
To treat R, we use (9) in the opposite direction. Say that Y has a representation of cost
B
w and bound B if Y ⊕ E ←→ O with E, O sums of lower degree spaces as in Lemma 2 and
K
B
B
dim E + dim O ≤ w. Given Z ←→ Y ⊕ W and representations Y ⊕ E1 ←→ O1 , Z ⊕ E2 ←→ O2 ,
we have
B

W ⊕ O1 ⊕ E2 ←→ W ⊕ Y ⊕ E1 ⊕ E2
K

B

←→ Z ⊕ E1 ⊕ E2 ←→ E1 ⊕ O2 .
Consequently the costs add and the new bound is BKB. This realizes a difference using actual
maps.
For j < k, H0,j = Xi has i = (j + 1)m + r < n and
Di ≤ (i + 1)k ≤ M,

M = ((k + 1)m)k ,

by counting the possible exponents of k variables. Take E = 0, O = Xi . Applying the preceding
difference rule to (9) inductively, Hc,j for c + j < k has cost 2c M and bound Bc , where B0 = 1,
Bc+1 = Bc KBc . For the induction use Y = Hc,j , Z = Hc,j+1 and W = Hc+1,j .
3


There are at most (T + 1)k−1 subsets of {1, . . . , T } of cardinality less than k, by listing their
B

k
elements in order and padding with zeros. Summing the representations in (10) gives R ⊕ E ←→
O
with
w = dim E + dim O ≤ (T + 1)k−1 2k M.

As T + 1 ≤ 3b and each factor in T (T − 1) · · · (T − k + 1) is at least b,
(C + 2)w ≤ (C + 2)(3b)k−1 2k (k + 1)k mk ≤

bk mk
≤ p.
k!

(11)

The last map in (2) follows by composing the two others. All bounds fit one constant L chosen at
least K T Bk , the bound in (1), and the finitely many bounds needed for small n. This proves the
implication from (8) and (9) to Theorem 1 under (1).

4

A complement of proportional dimension

Here we give the precise form of (1) used above. On Pk (C) let δ([z], [w]) = (1 − |⟨z, w⟩|2 )1/2 for
unit representatives. This is the operator norm distance between the corresponding orthogonal
projections of rank one. With normalized invariant measure, a ball of radius a ≤ 1 has mass a2k .
Indeed |⟨z, w⟩|2 for uniform w has density k(1 − t)k−1 on [0, 1], as follows by normalizing k + 1
independent complex Gaussians.
√
Take n ≥ 1. A maximal δ-separated net of spacing ϵ = 1/(16 n) has cardinality
u ≤ (2/ϵ)2k = 322k nk ≤ CDn ,

C = 322k k!.

Evaluation J : Xn → Qu on chosen unit representatives satisfies ∥J∥ ≤ 1 and ∥(J : Xn →
JXn )−1 ∥ ≤ 2. In fact, for orthogonal unit vectors z, v, the polynomial f (z + ζv) has modulus at
√
√
most e1/2 ∥f ∥ on |ζ| = 1/ n. The derivative at zero is bounded by e1/2 n∥f ∥. Along the unit
speed arc z cos t + v sin t the same bound holds at every point. Adjusting phase, a maximizer
and a nearest net point are joined by such an arc of length at most arcsin ϵ ≤ 2ϵ. Phase changes
preserve absolute values. This proves the assertion.
On the sphere with normalized measure σ, take the projection
Z

Πf (z) = Dn

f (w)⟨z, w⟩n dσ(w)

with the first argument linear. It fixes Xn by monomial orthogonality and the moment |wα |2 dσ =
k!α!/(n + k)! for |α| = n, which also follows from Gaussian polar integration. Using the same
density as above,
R

∥Π∥∞→∞ ≤ Dn k

Z 1

tn/2 (1 − t)k−1 dt =

0

k
Y
n+j

n/2 + j
j=1

≤ 2k .

We construct a continuous approximate extension of the inverse on JXn by Hahn–Banach and a
partition of unity. For each sphere point z, extend the functional Jf 7→ f (z) with norm at most 2
on Qu . On a sufficiently small neighborhood the original evaluation functionals on JXn differ from
the one at z by at most 2−k−1 in norm, by finite dimensionality. Blend a finite selection of these
extensions using a subordinate continuous partition of unity. The resulting S : Qu → C(S 2k+1 ) has

4


norm at most 2 and ∥SJf − f ∥ ≤ 2−k−1 ∥f ∥. Thus ∥ΠSJ − idXn ∥ ≤ 1/2, and P = (ΠSJ)−1 ΠS
satisfies P J = idXn , ∥P ∥ ≤ 2k+2 . The maps
(f, h) 7−→ Jf + h,

y 7−→ (P y, y − JP y)

give (1) with Fn = ker P and uniform bounds. For n = 0 take u = 1 and F0 = 0.

5

A uniformly transverse flag

Write Z = Pk (C) and equip O(1) with the Fubini–Study metric, so the norm of the value of a
degree n polynomial at [z] is |f (z)|/|z|n2 . Put ω = iΘ(O(1)), where Θ is Chern curvature, and use
the Kähler metric of ωm = mω for all differential and volume estimates below. In Sections 5 and
6, C denotes a positive constant that may change from line to line. It can depend on k, T but
is independent of m and the degree in the stated ranges. Write dm for ambient distance. Local
holomorphic frames for O(a), 0 ≤ a ≤ (T + k + 3)m, of uniformly comparable norm are available
√
on fixed-radius rescaled charts. Indeed after a unitary rotation the chart is z 7→ [1 : z/ m], and
the squared frame norm is (1 + |z|2 /m)−a . The metric coefficients and their inverses are uniformly
bounded there with all fixed orders of derivatives on bounded coordinate balls.
Lemma 3. For all sufficiently large m one can choose sections s1 , . . . , sk of O(m) on Z such that,
with Y0 = Z and Yc = {s1 = · · · = sc = 0}, the following properties hold uniformly in m.
1. All si and their derivatives of every fixed order are bounded in the rescaled geometry. Each Yc
is smooth of dimension k − c. On Yc the least singular value of the differential of (s1 , . . . , sc ),
as a surjection, is bounded below for c ≥ 1.
2. On Yc for c < k, the section s = sc+1 |Yc has ∥∇s∥ bounded below wherever |s| is sufficiently
small. In a fixed-size neighborhood of every point of Yc+1 there are uniform holomorphic
coordinates on Yc in which s in a local frame is the last coordinate. Away from the union of
any fixed small rescaled balls about Yc+1 , |s| is bounded below.
3. In the induced metric on Yc there are uniform local graph charts. For all x ∈ Z and R ≥ 0,
volωm (Yc ∩ Bdm (x, R)) ≤ Ck′ (1 + R)2k .

(12)

The zero-dimensional variety Yk consists of mk distinct points.
Proof. We need a uniform version of transversality for every initial tuple s(c) = (s1 , . . . , sc ). For a
matrix A with c rows put µ(A) = inf |λ|=1 |A∗ λ|. Our target is a fixed η > 0 with
|s(c) | ≤ η

=⇒

µ(∇1,0 s(c) ) ≥ η

(1 ≤ c ≤ k).

(13)

This fits the jet avoidance framework of Mohsen [4, Theorem 24]. For each c the forbidden jets have
their first c values zero and their first c derivative rows of rank less than c, a locus of codimension
c + (k − c + 1) = k + 1. We give a direct proof of (13) on projective space.
Localized polynomials. Take a maximal 1-separated set Λ for dm . Balls of radius R contain at most
C(1 + R)2k centers, by packing disjoint half-unit balls. This uses only scaling of a fixed compact
Riemannian metric. At each center x rotate homogeneous coordinates so that x = [1 : 0 : · · · : 0],
and take the k + 1 sections
√
px,0 = Z0m ,
px,i = m Zi Z0m−1 (1 ≤ i ≤ k).
5


For each fixed derivative order a their covariant derivatives satisfy
|∇a px,i (y)| ≤ Ca exp(−γa dm (x, y)2 )

(14)

with γa > 0 independent of m ≥ 2. Indeed, on unit representatives set t = (1 − |Z0 |2 )1/2 , so
√
m t is comparable to dm (x, y) by the projective angle formula. The values are bounded by
√
(1 + m t)(1 − t2 )(m−1)/2 . Apply Cauchy estimates in a chart centered at y, using the frame
bounds above and the decay on a fixed neighborhood, to obtain the derivative estimates. The
connection coefficients in these rescaled frames have uniform bounds with all fixed derivatives by
the explicit metric formula.
Independently for every center, component and index choose complex coefficients uniformly
in the unit disc. For each of the k components sum the corresponding multiples of px,i over all
centers and indices. Every partial sum over centers has uniformly bounded derivatives of every
fixed order by (14) and packing.
A local probability estimate. For a center x let Sx denote the tuple formed by retaining only centers
at distance at most R from x, with R ≥ 2. For any y in the closed unit ball about x, the joint
density of the value and first covariant derivative of Sx at y in orthonormal frames is bounded by a
constant depending only on k. Indeed condition on all coefficients except those at x. In the chart
P
centered at x the retained random term in each component has coefficient function a0 + ki=1 ai zi .
The map to its value and ordinary first derivative is triangular with determinant one. Conversion
to the covariant jet adds a multiple of the value to the derivative and changes frames by uniformly
bounded invertible matrices with uniformly bounded inverses. The rescaled coordinates of y are
bounded for all sufficiently large m. This proves the density assertion. It holds also for each initial
tuple by the same argument.
At a fixed y and 0 < h < 1, the probability that the first c values have norm at most h and
the derivative matrix of those components has µ ≤ h is at most Ch2k+2 . To see this, the value
variables cost a volume factor Ch2c . For a unit vector realizing µ some coefficient has modulus at
√
√
least 1/ c, so the corresponding row has distance at most c h to the span of the other rows. For
fixed other rows, the volume of this tube in a bounded ball is at most Ch2(k−c+1) , by orthogonal
coordinates. All jets have bounded support. Integrating the density and summing over the choice
of row proves the estimate.
Let the bad event at x be that somewhere in its closed unit ball one initial tuple of Sx has
both quantities at most 2η. The two quantities are uniformly Lipschitz there by parallel transport,
the derivative bounds through order two, and |µ(A) − µ(B)| ≤ ∥A − B∥. By packing, the unit ball
has a net with at most Cη −2k points and mesh η divided by a fixed common Lipschitz bound of
at least one. A bad event forces both quantities to be at most 3η at a net point. Thus each event
has probability at most Cη 2 , uniformly in R.
Simultaneous avoidance. Events depend on disjoint coefficient sets beyond distance 2R. Each
event therefore has at most D ≤ C(1 + R)2k neighbors and is independent of the family of all
nonneighbors. Take η = R−2k and then fix R sufficiently large. We have Cη 2 ≤ 1/(4(D + 1)). By
the symmetric Lovász local lemma there is an outcome with no bad event. For completeness, if
p bounds the event probabilities and p ≤ 1/(4(D + 1)), the conditional probability of any event
given avoidance of any subfamily of the others is at most 2p. Induct on the size of the conditioning
family, first conditioning on avoidance of nonneighbors. The numerator for the event together
with avoidance of the remaining neighbors is at most p, and the denominator is at least 1 − 2pD
by induction and the union bound if any neighbors remain. With no neighbors the assertion is
independence. The conditioning probabilities are positive by the preceding smaller cases and the
6


chain rule, which also gives positive probability of avoiding all events.
2
On the unit ball at x the discarded terms contribute at most C ′ e−γR in value and first
derivative by (14) and packing. Increase the initial choice of R so this error is less than η in the
tuple and operator norms. The unit balls cover Z, so the full sections satisfy (13).
Geometry of the zero sets. On Yc , apply (13) to the next tuple. The distance of its last row
from the span of the other rows is at least η when |s| ≤ η, by considering combinations with
last coefficient one. This distance is the norm on the common kernel of the first c rows. The
holomorphic inverse function theorem with the uniform second derivative bound now gives the
stated coordinates. More explicitly, complete the relevant rows by an orthonormal system on their
kernel. The resulting coordinate map has uniformly bounded inverse derivative at the center. On
a small fixed ball its derivative differs from the central one by less than half the reciprocal inverse
bound. Here we use the centered frame, in which the connection form vanishes at the center. The
map is injective there and its image contains a fixed smaller ball by contraction. Applying this
also at points with |s| small on Yc puts a zero at distance at most a fixed multiple of |s|. The same
chart argument on Z gives a single graph for all of Yc in a small ambient ball centered on Yc , with
bounded first derivatives and uniformly comparable induced metric.
Each such small ball therefore has bounded Yc volume. A ball of radius R can be covered on
Yc using at most C(1 + R)2k such balls, by taking a separated set of centers and packing disjoint
smaller ambient balls. Indeed small ambient balls have a uniform lower volume at fixed radius,
and ambient volume up to radius R + 1 is at most C(1 + R)2k by scaling theR fixed compact metric.
This proves (12). Finally the transverse common zero set has cardinality Z c1 (O(m))k = mk by
the intersection formula.

6

Extension with a uniform supremum bound

Fix c < k and use Y = Yc , W = Yc+1 , s = sc+1 |Y , q = k − c. All section spaces below carry the
supremum of the specified pointwise metric. We write O(a) also for its restrictions.
Proposition 4. If (c + 2)m ≤ l ≤ (T + 2)m then restriction
H 0 (Y, O(l)) −→ H 0 (W, O(l))
has a linear right inverse of norm bounded in terms of k, T . Multiplication by s maps H 0 (Y, O(l−m))
onto the kernel with uniformly bounded norm and inverse norm.
Proof. We first record the division estimate. In the coordinates of Lemma 3, division of a
holomorphic function vanishing on the coordinate hyperplane by the last coordinate is bounded
on a smaller polydisc by the Cauchy estimate, with the original supremum on the larger one. All
frames can be taken as compatible tensor powers. Off a fixed neighborhood of W use the lower
bound on |s|. Thus a section in the kernel divides holomorphically by s with the claimed norm
bound. The quotient is unique by density of Y \ W . Multiplication is bounded by the supremum
of |s|.
A smooth extension. For f ∈ H 0 (W, O(l)), put A = ∥f ∥. We construct a linear smooth extension
F to Y with
¯ = s g,
¯ = 0,
|F | ≤ C1 A,
∂F
∂g
|g| ≤ C1 A,
(15)

7


where g is a smooth (0, 1)-form with values in O(l − m). Take fixed-radius product charts along
W as above. Extend the coefficient function of f constantly in the last holomorphic coordinate in
each chart. These local holomorphic extensions Fi have size at most CA on smaller charts.
For detail on the gluing, choose centers on W separated by a small fixed distance ρ and
maximal with this property. Choose ρ so that balls of radius 10ρ at the centers are in the domains
of the local extensions with a uniform margin. Cutoffs supported in the 4ρ balls and one on the 2ρ
balls may be chosen with uniformly bounded first derivatives, using the rescaled ambient charts.
Overlap is bounded by ambient packing. Normalize these cutoffs to functions χi summing to one
near W and vanishing outside the union of the 4ρ balls, with uniformly bounded derivatives. For
example multiply each by a smooth function of their sum equal to its reciprocal for sums at least
P
one and zero for sums below 1/2. Set F = i χi Fi .
¯ = P (∂χ
¯ i )(Fi − Fj ). Each
Near W subtract one local extension Fj in the derivative, giving ∂F
i
difference divides holomorphically by s on the overlap. At points sufficiently close to W where the
terms are active, a uniform ball about a nearby zero lies inside both larger extension domains.
The preceding local Cauchy estimate bounds the quotients there by CA. Elsewhere |s| is bounded
below. This gives a smooth global quotient g with the estimate in (15). It is closed off W and
hence everywhere. This construction works also when W is a finite set.
A spectral gap in a comparable metric. Write a = l − m. The determinant of the normal differential
of (s1 , . . . , sc ) identifies det NY /Z with O(cm)|Y . In the metric of ωm the norm and inverse norm
of this identification are bounded by Lemma 3. By adjunction
KY = KZ |Y ⊗ det NY /Z ←→ O(cm − k − 1)|Y .
The determinant metric on KZ from ωm agrees with the usual metric on O(−k − 1) up to a
constant depending on m, by unitary invariance. Normalize the holomorphic identification by
a constant so it is isometric on Z. The adjunction isomorphism then has norms bounded in
both directions uniformly, because the determinant identity for a Hermitian exact sequence with
quotient metric is isometric.
Consequently O(a) is holomorphically KY ⊗ B with B = O(a + k + 1 − cm)|Y . The product
metric, using the induced canonical metric and the standard metric on B, is uniformly comparable
with the original one. Use the product metric for Hilbert space operations. Its purpose is that
iΘ(B) =

a + k + 1 − cm
ωm |Y ≥ ωm |Y .
m

In this metric O(a)-valued (0, 1)-forms identify with B-valued (q, 1)-forms, by the canonical tensor
identification with consistent ordering of forms. The Bochner–Kodaira–Nakano identity [3, Chapter
VII, Section 1] gives
¯ 2 + ∥∂¯∗ v∥2 ≥ ∥v∥2 .
E(v) := ∥∂v∥
(16)
2
2
2
Indeed the curvature commutator on (q, 1)-forms is the scalar (a + k + 1 − cm)/m, and the other
Laplacian is nonnegative.
Localization. Let □ = ∂¯∂¯∗ + ∂¯∗ ∂¯ on these (0, 1)-forms. By compact elliptic Hodge theory and (16),
¯ = 0 since ∂v
¯ is both harmonic and exact. Thus
v = □−1 g is smooth and linear in g. Then ∂v
2
∗
¯
¯
u = ∂ v satisfies ∂u = g. The global L norm of g could grow with the volume, so we localize the
estimate at an arbitrary x ∈ Y .
Let ψ(y) = exp(−ϵdm (x, y)) with ϵ > 0 a fixed small number. The distance is ambient
¯ ∂¯∗ ) the commutator [D, ψ] is exterior
and |dψ| ≤ ϵψ almost everywhere on Y . For D = (∂,
8


multiplication and contraction by components of dψ. In particular its pointwise operator norm is
bounded by C|dψ| independently of the bundle. The product rule gives
E(ψv) = Re⟨g, ψ 2 v⟩L2 + ∥[D, ψ]v∥22 .

(17)

Indeed expand ∥ψDv + [D, ψ]v∥22 and use [D, ψ 2 ] = 2ψ[D, ψ]. Both (16) and the integration by
parts hold for these Lipschitz multipliers by first-order Sobolev approximation on each compact Y .
Taking C 2 ϵ2 ≤ 1/2 and using (16) yields ∥ψv∥2 ≤ 2∥ψg∥2 and then E(ψv)1/2 ≤ C ′ ∥ψg∥2 . The
product rule for ∂¯∗ therefore gives
∥ψu∥2 ≤ E(ψv)1/2 + Cϵ∥ψv∥2 ≤ C ′′ ∥ψg∥2 ≤ C ′′′ A.
The last bound uses (12) on successive ambient annuli, since j≥0 e−2ϵj (j + 2)2k is finite. In
particular u has uniformly bounded local L2 norm on each unit ball, also in the original metric.
Finally F − su is holomorphic and restricts to f . On a fixed small chart centered at x its
2
L norm is bounded by CA by (15) and the estimate just proved. The holomorphic mean value
inequality in the uniformly comparable frame gives |(F − su)(x)| ≤ C ′ A. The choices of charts and
cutoffs were fixed independently of f . The solution u was defined before the weight was introduced
and is the same at every center. Thus f 7→ F − su is the required bounded linear extension.
P

7

Conclusion

Proof of Theorem 1. Return to the fixed value C = 322k k! as in Section 4 and choose T as in (7).
For m large as in Lemma 3 and 0 ≤ r ≤ T take
Hc,j = H 0 (Yc , O((c + j + 1)m + r)).
The projective identification of homogeneous polynomials with sections is isometric for the chosen
norm. At c = k choose a unit vector in the fiber at each point. Sections on this reduced finite set
are arbitrary values in these fibers. This gives both edges in (8).
For c < k and c + j < T , put l = (c + j + 2)m + r. Then (c + 2)m ≤ l ≤ (T + 2)m since r < m.
Let El be the extension in Proposition 4. An explicit map from Hc,j ⊕ Hc+1,j to Hc,j+1 and its
inverse are


g − El (g|Yc+1 )
(h, f ) 7−→ sc+1 h + El f,
g 7−→
, g|Yc+1 .
sc+1
If multiplication, division on the kernel and extension have bounds at most A ≥ 1, both maps
have norm at most K = A(1 + A). This establishes (9) with one constant. Section 3 and Lemma
2 now give the required isomorphisms, with Mk = L8 . All choices precede the induction on n.

References
[1] J. Bourgain, Homogeneous polynomials on the ball and polynomial bases, Israel J. Math. 68
(1989), 327–347. doi:10.1007/BF02764988.
[2] P. Ivanisvili, ed., Bourgain problems, problem P077, snapshot aefd7e3c7fc7.
[3] J.-P. Demailly, Complex Analytic and Differential Geometry, online monograph, Chapter VII.
[4] J.-P. Mohsen, Construction of negatively curved complete intersections, arXiv:1805.10411v4,
Section 5.3, Theorem 24.

9
