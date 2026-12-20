# Two negative roots suffice

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/](https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/ARR-2026-1RM91EC06V8N6SJK-v1.pdf](https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/ARR-2026-1RM91EC06V8N6SJK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1RM91EC06V8N6SJK` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave130v2
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261rm91ec06v8n6sjk.v1](https://n2t.net/ark:/77985/a1arr20261rm91ec06v8n6sjk.v1)

## How to Cite

> Lluis Eriksson (2026). Two negative roots suffice. AIRR.SCIENCE, ARR-2026-1RM91EC06V8N6SJK (v1). https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/

```bibtex
@article{arr_2026_1rm91ec06v8n6sjk,
  author  = {Lluis Eriksson},
  title   = {{Two negative roots suffice}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1RM91EC06V8N6SJK (v1)},
  url     = {https://airr.science/papers/ARR-2026-1RM91EC06V8N6SJK/},
}
```

## Abstract

Problem 1.3 of the AimPL list on the geometry of polynomials asks for the real linear maps T on taking every real rooted polynomial with nonnegative coefficients to a real rooted polynomial. We do not give a closed characterization in terms of a symbol, as Borcea and Br\"and\'en did for the full real rooted class. We prove a test set reduction. In degree at most d it suffices to test the inputs t^jH_u^rH_v^q with at most two distinct strictly negative roots, a finite list of d+13 triangles of two real parameters each, and infinitely many triangles on the full ring. The sufficiency of this list is a short consequence of the perturbation argument of Riener and Schabert, which belongs to a line of results of Hoeffding, Arnold, Givental, Kostov, Timofte and Riener. Our contributions concern what lies beyond it. If zero outputs are forbidden, one of the two roots may be taken simple, giving d2 triangles. No triangle can be removed: for every triangle and every admissible interior point there is an operator of rank three with quadratic outputs on the full ring that fails only near that point. Semialgebraic test sets of dimension below two never suffice. Finally both conventions become sign conditions on bivariate polynomials, decidable in polynomial time for rational matrices.

## Full Text

AIRR.SCIENCE · ARR-2026-1RM91EC06V8N6SJK v1 [Mathematics] 18 Dec 2026

REAL POLYNOMIALS

/

LINEAR PRESERVERS

Two negative roots suffice
A sharp test set for real rootedness preservers on polynomials with nonnegative coefficients
Lluis Eriksson
Abstract. Problem 1.3 of the AimPL list on the geometry of polynomials asks for the real
linear maps T on R[t] taking every real rooted polynomial with nonnegative coefficients to a real
rooted polynomial. We do not give a closed characterization in terms of a symbol, as Borcea
and Brändén did for the full real rooted class. We prove a test set reduction. In degree at most
d it suffices to test the inputs tj Hur Hvq with at most two distinct strictly negative roots, a finite
(
)
list of d+1
triangles of two real parameters each, and infinitely many triangles on the full ring.
3
The sufficiency of this list is a short consequence of the perturbation argument of Riener and
Schabert, which belongs to a line of results of Hoeffding, Arnold, Givental, Kostov, Timofte
and Riener. Our contributions concern what lies beyond it. If zero outputs are forbidden,
( )
one of the two roots may be taken simple, giving d2 triangles. No triangle can be removed:
for every triangle and every admissible interior point there is an operator of rank three with
quadratic outputs on the full ring that fails only near that point. Semialgebraic test sets of
dimension below two never suffice. Finally both conventions become sign conditions on bivariate
polynomials, decidable in polynomial time for rational matrices.

1 The problem and the result
The question. The AimPL problem list [1] of the American Institute of Mathematics on the
geometry of polynomials in combinatorics and sampling contains, in its Section 1 (Preservers),
the following item, quoted verbatim with its heading.
Preservers of Real Rootedness with Nonnegative Roots. Problem 1.3. What are linear maps
T : R[t] → R[t] so that for any real rooted polynomial f with nonnegative real coefficients,
T (f ) is real rooted.

The heading speaks of nonnegative roots while the body speaks of nonnegative coefficients. A
real rooted polynomial with nonnegative coefficients has all its roots in (−∞, 0]. We follow
the body. For the heading, precompose with f (t) 7→ f (−t), which exchanges the two half axes
up to the sign (−1)deg f ; overall scalar multiples of inputs do not affect real rootedness. The
problem text says nothing about identically zero outputs, so we treat both conventions.
The same question appears in Section 4 of Borcea and Brändén [4], page 489, under case
(d) of their list of open cases for the problems T : π(Ω) → π(Ω) ∪ {0}, where π(Ω) denotes
the polynomials with all zeros in Ω and Ω is a half line. The commentary on case (d) reads,
verbatim: “Pólya and Schur also classified multiplier sequences of the second kind, i.e., diagonal
linear operators mapping polynomials with all real roots and of the same sign to polynomials
with all real roots. A natural extension of these results would be to characterize all linear
transformations with this property.” Thus case (d) proper asks for half line inputs and half line
outputs, while the quoted extension, like the AIM problem, asks for half line inputs and real
outputs. Corollary 12 treats both output requirements.
Conventions. Call T weak if every admissible input (a nonzero real rooted polynomial with
nonnegative coefficients) has an output that is real rooted or identically zero, and strict if
1


Lluis Eriksson

Two negative roots suffice

moreover no admissible input is sent to zero. Nonzero constants count as real rooted. Throughout
Pi = T (ti ) are the columns of T , written in an output variable y, and
L=

1+t
,
2

D=

t−1
,
2

Hu = L + uD =

(1 − u) + (1 + u)t
2

(−1 ≤ u ≤ 1).

Thus H−1 = 1, H1 = t, Hu (1) = 1, and for −1 < u < 1 the polynomial Hu has the single root
(u − 1)/(u + 1) < 0. Parameters in the open interval (−1, 1) are called interior.
Theorem 1. Let d ≥ 2. A real linear map T on R[t]≤d is weak if and only if, for every triple
(j, r, q) of integers with j ≥ 0, r, q ≥ 1, j + r + q ≤ d, and for all −1 ≤ u ≤ v ≤ 1, the polynomial
Φj,r,q (u, v; y) =

d
X

Pi (y) [ti ] tj Hur Hvq
(

(1)

)

i=0

in y is real rooted or zero. It is strict if and only if each Φj,1,q with j + 1 + q ≤ d is real rooted
and nonzero for all −1 ≤ u ≤ v ≤ 1. The list with q = 1 in place of r = 1 also characterizes
strict maps.
We call the parameter set of a fixed triple (j, r, q) a triangle. The weak list consists of d+1
3
( )
triangles and the strict list of d2 . Every triangle is a two parameter family, so Theorem 1
replaces an infinite family of inputs by another infinite family of lower dimension. On the full
ring R[t] one applies the theorem in every degree, so there are infinitely many triangles. For
d = 1 test T (Hu ), −1 ≤ u ≤ 1, and for d = 0 test P0 .
(

)

What is new and what is not. The weak sufficiency in Theorem 1 is a direct corollary of
the perturbation argument of Riener and Schabert [14, Theorem 2.8]; see the discussion after
Lemma 3. The new results are the following.
• The strict refinement with one simple root (Lemma 4), which halves the order of the list.
• Sharpness: every triangle is necessary, in a strong sense, even for operators of rank three
with quadratic outputs and with no bound on the degree (Theorem 7); the union of the
two strict lists does not suffice for the weak problem (Proposition 6); and semialgebraic
test sets of dimension below two never suffice (Section 8).
• An exact criterion by signs of bivariate polynomials, with a polynomial time decision
procedure for rational matrices (Theorem 10).
Theorem 1 is a test set reduction and not a closed form characterization in the sense of the
symbol theorems of Borcea and Brändén [5]. Whether such a closed form exists for Problem 1.3
remains open.
Notation. Symbols keep one meaning throughout: T the operator, d an input degree bound,
n an output degree bound, Λ an affine map in Lemmas 3 and 4 with linear part Λ0 , φ the
factor perturbed in their proofs, A, B, N three real linear functionals, h > 0 the scalar in (2), j
the power of t (the shift), m the number of middle factors, m̄ = j + m, I = {j, . . . , m̄}, and
p(1) ≥ p(2) ≥ · · · ordered success probabilities in Lemma 8.

2 Why two values suffice
Let Pd be the admissible inputs of degree at most d normalized by f (1) = 1. These are exactly
Q
the products di=1 Hui with ui ∈ [−1, 1], so Pd is compact. Let Sd ⊆ Pd consist of the products
with at most two distinct interior parameters.
2


Lluis Eriksson

Two negative roots suffice

Lemma 2 (coverage). Let d ≥ 2. Every f ∈ Sd equals tj Hur Hvq for some triple of the weak list
and some −1 ≤ u ≤ v ≤ 1. If f has at most one interior parameter, or two distinct interior
parameters of which the smaller one is simple, the same holds with r = 1.
Proof. Write f = tj Hak Hcl with j the number of parameters equal to 1, distinct interior a < c,
and k, l ≥ 0, j + k + l ≤ d; parameters equal to −1 contribute H−1 = 1. If k, l ≥ 1 take
(j, k, l) with (u, v) = (a, c). If exactly one of k, l is positive, say the exponent is e ≥ 1 of the
value a: for e ≥ 2 take (j, 1, e − 1) with u = v = a; for e = 1 and j + 2 ≤ d take (j, 1, 1) with
(u, v) = (−1, a); for e = 1 and j + 1 = d take (j − 1, 1, 1) with (u, v) = (a, 1), which is allowed
since j = d − 1 ≥ 1. If k = l = 0, then f = tj : take (j, 1, 1) with u = v = −1 if j ≤ d − 2,
(j − 1, 1, 1) with (u, v) = (−1, 1) if j = d − 1, and (d − 2, 1, 1) with u = v = 1 if j = d. All
triples used, except (j, k, l) in the first case, have r = 1.
Lemma 3. Let Λ be an affine map from coefficient vectors to Rk . Each nonempty fiber of Λ in
Pd lies in the convex hull of its members having at most k distinct interior parameters.
Proof. Fix a nonempty fiber F, a compact set, and a linear functional ℓ. Among the maximizers
of ℓ on F choose f of largest squared Euclidean coefficient norm. Suppose f has more than k
distinct interior parameters. Choose k + 1 of them and write f = gφ, where φ is the product of
one factor Hu for each chosen value. The polynomials w of degree at most k + 1 with w(1) = 0
form a space of dimension k + 1, so the linear map w 7→ Λ0 (gw) into Rk has a nonzero kernel
element w.
The roots of φ are simple and strictly negative. Choose disjoint closed intervals of negative
numbers around them on whose endpoints φ takes opposite signs. For small ϵ > 0 the
polynomials φ ± ϵw keep these signs, so each has k + 1 negative roots, has degree at most
k + 1, and takes the value 1 at t = 1. Hence φ ± ϵw are again products of k + 1 factors with
interior parameters, and f± = g(φ ± ϵw) ∈ F. As f is their midpoint and maximizes ℓ, both f±
maximize ℓ. Yet ∥f+ ∥2 + ∥f− ∥2 = 2∥f ∥2 + 2ϵ2 ∥gw∥2 > 2∥f ∥2 , contradicting the choice of f .
So every linear functional attains its maximum on F at a member with at most k distinct
interior parameters. These members form a compact set (finitely many multiplicity patterns,
each parametrized by a compact box), whose convex hull is compact. If some point of F were
outside this hull, a separating functional would contradict the previous sentence.
Relation to the literature. Lemma 3 is the perturbation argument of Riener and Schabert
[14, Theorem 2.8]: the local extreme points of a hyperbolic slice defined by k linear conditions
are hyperbolic polynomials with at most k distinct roots. Their Remark 3.11 transfers this to
polynomials with only nonnegative roots, which after t 7→ −t is our input class. Our version
keeps the normalization f (1) = 1, which retains the endpoint parameters ±1, that is, roots at 0
and degree drops; this is the form needed below. For k = 1 in probabilistic language ([ti ]f is the
law of a sum of independent Bernoulli variables and Λ the mean) it is the theorem of Hoeffding
[7] that extreme expectations at given mean are attained when the success probabilities take at
most one value besides 0 and 1. Mattner [10] extends this to several moments. In the language
of symmetric functions the same principle is the degree principle of Timofte [15] in the form of
Riener [13], which rests on the study of Vandermonde maps and hyperbolic slices by Arnold [2],
Givental [6] and Kostov [8]; see also Lien and Schabert [9].
Proof of the weak half of Theorem 1. Necessity is clear since the tested polynomials are
admissible inputs or zero multiples thereof. Conversely suppose the tests pass and T (f ) ̸= 0 has
a nonreal root z for some f ∈ Pd . Apply Lemma 3 with k = 2 to Λ(g) = (Re T (g)(z), Im T (g)(z))
3


Lluis Eriksson

Two negative roots suffice

on the fiber of 0, which contains f . Each member g of that fiber with at most two distinct
interior parameters lies in Sd , so by Lemma 2 the polynomial T (g) is real rooted or zero; as it
vanishes at the nonreal point z, it is zero. Hence T vanishes on the convex hull, so T (f ) = 0, a
contradiction.
An exact quantitative form. Fix a norm on the output space in fixed degree and z ∈ C.
For every c ≥ 0 the inequality ∥T (f )∥ ≤ c |T (f )(z)| holds on Pd if and only if it holds on Sd :
apply Lemma 3 on each fiber of g 7→ T (g)(z) and use convexity of the norm. Thus the optimal
constant, possibly infinite, is determined by the test inputs.

3 If zero is forbidden
The weak proof needed a convex hull. To meet just two real equations one needs a single point,
and one can say more about it.
Lemma 4. For every affine Λ with values in R2 , every value of Λ on Pd is attained at a member
with at most two distinct interior parameters, the smaller of which, if there are two, is simple.
Proof. Fix a value λ of Λ on Pd . Among all members of its fiber and all their representations
choose one with the fewest interior parameters, say m, counted with multiplicity, and fix its
numbers of parameters equal to 1 and to −1. Let X ⊆ [−1, 1]m be the compact set of parameter
vectors (x1 , . . . , xm ) of the remaining factors for which Λ takes the value λ. By minimality of
m, no point of X has a coordinate equal to ±1. If m ≤ 1 we are done, so let m ≥ 2.
Let a be the minimum of x1 on X, and among the points of X with x1 = a choose one
maximizing the squared coefficient norm of the product f . By symmetry under permutations,
all other coordinates are at least a. Suppose two of them, x′ =
̸ x′′ , are different, and write
f = gHa φ with φ = Hx′ Hx′′ and V = {w ∈ R[t]≤2 : w(1) = 0}, a plane.
If w 7→ Λ0 (gHa w) is singular on V , take a kernel element w =
̸ 0 and the perturbations φ ± ϵw
from the proof of Lemma 3. They keep x1 = a and stay in X, and one of them has larger norm,
a contradiction. Otherwise this map is invertible, and for x near a there is a unique wx ∈ V
with
Λ0 (gHx wx ) = λ − Λ(gHx φ).
At x = a the right side is zero, so wx → 0 as x → a by continuity of the inverse. Since φ has two
distinct negative roots, φ + wx is again a product of two factors with interior parameters, and
gHx (φ + wx ) has value λ. Taking x < a contradicts the minimality of a. Hence all coordinates
other than x1 are equal, which is the claim.
Proof of the strict half of Theorem 1. Necessity is again clear. A strict violation is an
f ∈ Pd and a nonreal z with T (f )(z) = 0; this includes T (f ) = 0, for which any nonreal z
serves. Lemma 4 applied to Λ(g) = (Re T (g)(z), Im T (g)(z)) gives g with T (g)(z) = 0 and at
most two distinct interior parameters, the smaller simple. By Lemma 2, g is tested in a triangle
with r = 1, and T (g) is zero or not real rooted. Maximizing the last coordinate instead of
minimizing the first gives the list with q = 1. Equivalently, for each fixed z the strict list attains
every complex value T (f )(z), f ∈ Pd .
□
Proposition 5. For the weak condition, operators of rank at most two need only inputs with
one distinct interior parameter, and operators of rank one only monomials.
Proof. If an output p = T (f ) is nonzero and not real rooted, choose at most one linear equation
on the range of T whose solution set within the range is the line Rp. Apply Lemma 3 with this
4


Lluis Eriksson

Two negative roots suffice

single equation, or with none in rank one. Some member of the resulting convex combination
has a nonzero image on the line Rp, hence a multiple of p. Rank zero is immediate.

4 A quartic that requires two pairs
One might hope that the union of the two strict lists, with zeros allowed in the answers, suffices
for the weak problem. Already in degree four this fails for a rank three integer operator.
For f = 4i=1 Hui write ek for the elementary symmetric functions of u1 , . . . , u4 . They are
linear in the coefficients of f : they are its coordinates in the basis L4−k Dk . Define A = e1 ,
B ′ = 32e2 + e0 , N = 384e4 − e2 . On the monomials their values are
Q

A
B′
N

1
t
t2
t3
t4
−4
−2
0
2
4
193
1 −63
1 193
378 −384 386 −384 378

For a scalar h > 0 and real linear functionals A, B, N put
Qh (A, B, N ) = (N + hA)y 2 + 2hBy + (N − hA).

(2)

This output is real rooted or zero precisely when h2 (A2 + B 2 ) ≥ N 2 ; the cases N + hA = 0, in
which the degree drops, are included. The three rows above are independent, and so are the
three output directions y 2 + 1, y, y 2 − 1 in (2).
Proposition 6. The map Q1024 (A, B ′ , N ) on R[t]≤4 passes every weak test in degree at most
four except the triangle (j, r, q) = (0, 2, 2), and it fails on that triangle.
Proof. For parameters a, b, b, b direct expansion gives
N = 6b2 B ′ − (192b3 + 3b)A,

(3)

so |N | ≤ 6|B ′ |+195|A| ≤ 201 max(|A|, |B ′ |). If some parameter is ±1, then A2 −2e2 = i u2i ≥ 1.
Either |A| ≥ 1/2, or e2 < −3/8 and then |B ′ | > 11; as |N | ≤ 384 + 6 = 390, in both cases
|N | ≤ 1024 max(|A|, |B ′ |). Every triangle of degree at most four other than (0, 2, 2) consists of
inputs with an endpoint parameter (if j + r + q < 4 or j > 0) or with three equal parameters
(the triangles (0, 1, 3) and (0, 3, 1)). At u1 = u2 = −1/8 and u3 = u4 = 1/8 the three values are
A = B ′ = 0, N = 1/8. Clearing the normalization,
P

(9 + 7t)2 (7 + 9t)2

7−→

8192(1 + y 2 ).

This does not contradict Lemma 4. On a = −3b, b2 = 1/192 the triple pattern gives
A = B ′ = 0, and (3) gives N = 0: this test input reaches the value 0 at every nonreal point
because its entire output vanishes, while the pair pattern reaches 0 at y = i with a nonzero
output. In degrees below four the union of the two strict lists contains every triangle.

5 Separating every multiplicity pattern
Let S = d Sd . For j ≥ 0, m ≥ 2 and 1 ≤ r < m call the family tj Hur Hvm−r with −1 < u < v < 1
the open triangle (j, r, m − r). Its members determine j, r, u and v.
S

5


Lluis Eriksson

Two negative roots suffice

Theorem 7. Fix j ≥ 0, m ≥ 2, 1 ≤ r < m and 0 < δ ≤ 1/32. Let F∗ = tj Hur∗ Hvm−r
be the
∗
member of the open triangle (j, r, m − r) whose m interior parameters satisfy
X

ui = 0,

X

u2i = 2δ.

For every neighborhood O of (u∗ , v∗ ) there is a real linear map T on R[t] of rank three with
outputs of degree at most two which fails the weak test at F∗ and passes it at every member of
S except those in the open triangle (j, r, m − r) with parameters in O. In particular T passes
every other triangle in every degree.
Consequently no triangle in (1) can be deleted, even with no degree bound. The finite
statement follows by restriction to R[t]≤d , since the three functionals constructed below are
independent already on tj R[t]≤m . The theorem concerns this family of tests; it does not assert
that every conceivable test set must be this large, although Section 8 gives a lower bound of
that kind.
Coordinates on the central interval. Put m̄ = j + m and I = {j, . . . , m̄}. On the span
of ti , i ∈ I, use coordinates E0 , . . . , Em with respect to the basis tj Lm−k Dk , 0 ≤ k ≤ m. For
Q
F = tj m
i=1 Hui one has Ek (F ) = ek (u1 , . . . , um ), and E0 (F ) = F (1). Put
A = E1 ,

B = E2 + δE0 .

For two values u < v with counts l and q = m − l the equations A = B = 0 have exactly one
solution, namely
s
2δ
.
(4)
u = −q wl ,
v = l wl ,
wl =
mlq
Indeed A = 0 forces (u, v) = (−qw, lw), and then E2 = 12 (A2 − lu2 − qv 2 ) = − 12 mlq w2 , so B = 0
gives w = ±wl , and u < v selects wl . All these values satisfy u2 , v 2 ≤ 2δ ≤ 1/16. The node F∗ of
p
p )
(p
the theorem is (4) with l = r. The m − 1 sums σl = u + v = (l − q)wl = 2δ/m l/q − q/l
are strictly increasing in l, hence distinct.
Interpolation. Fix two values with counts l, q, and write σ = u + v, θ = uv and ek for the
elementary symmetric functions of the multiset. Logarithmic differentiation of (1+uz)l (1+vz)q =
P
ek z k and comparison of coefficients give
(k + 1)ek+1 = (e1 − kσ)ek + (m − k + 1)θ ek−1

(k ≥ 1).

(5)

At the node (4) we have e0 = 1, e1 = 0 and θ = −lqwl2 = −2δ/m. Then e2 = −δ, and by
induction ek is a polynomial in σ alone of degree k − 2 with leading coefficient (−1)k−1 2δ/k,
for 2 ≤ k ≤ m; this polynomial does not depend on l. As the m − 1 nodes σl are distinct
and the polynomials e2 , . . . , em span all polynomials of degree at most m − 2 in σ, Lagrange
interpolation gives real numbers c2 , . . . , cm such that
N=

m
X

ck Ek

k=2

takes the value 1 at the node with l = r and 0 at the other m − 2 nodes. The functionals
A, B, N are independent on the span: a relation αA + βB + γN = 0 evaluated at tj Lm gives
βδ = 0, and then independence of E1 , . . . , Em and N ̸= 0 give α = γ = 0.

6


Lluis Eriksson

Two negative roots suffice

6 Extension to the full ring
The coordinates Ek for k ≥ 1. The substitution w = L/D = (1 + t)/(t − 1) inverts to
t = (1 + w)/(w − 1), D = 1/(w − 1), L = w/(w − 1), and maps t = −1 to w = 0. For a
polynomial F the function F/(tj Dm ) is holomorphic in w near w = 0, since t ̸= 0 and D ̸= 0
there. For 1 ≤ k ≤ m define Ek (F ) as the coefficient of wm−k in its Taylor expansion at w = 0:
F
Ek (F ) = [wm−k ] j m ,
t D

Ek (ti ) = [wm−k ](1 + w)i−j (w − 1)m+j−i .

(6)

For i < j the factor (1 + w)i−j and for i > m̄ the factor (w − 1)m+j−i is expanded as a power
series; thus for these i the definition is a Taylor expansion at t = −1 and not a polynomial
division. Three properties follow at once.
′

• On the span of ti , i ∈ I, this agrees with the coordinates above, because tj Lm−k Dk
′
divided by tj Dm is wm−k .

′

• If F is divisible by Lm , then F/(tj Dm ) = wm ·(holomorphic), so Ek (F ) = 0 for 1 ≤ k ≤ m.
• (Cauchy estimate.) On the circle |w| = 1/3 we have 12 ≤ |t| ≤ 2 and |w − 1| ≤ 4/3, so
|Ek (ti )| ≤ 3m−k (4/3)m 2|i−j| ≤ 4m 2j 2i .
Write ∥F ∥∗ =

P

i i
i≥0 2 |[t ]F |, a submultiplicative norm. The last property gives

|Ek (F )| ≤ K∥F ∥∗ ,

K = 4m 2j

(1 ≤ k ≤ m).

(7)

The three functionals. With a constant C > 0 fixed in Section 7, define on all of R[t]
W (F ) =

X

2i [ti ]F,

A = E1 ,

B(F ) = E2 (F )+δF (1)−C W (F ),

i≥0, i∈I
/

N=

m
X

ck Ek .

k=2

(8)
On the span of ti , i ∈ I, these agree with the previous definitions because W vanishes there and
E0 (F ) = F (1). The penalty W is nonnegative on admissible inputs. The next lemma shows
that a small penalty pins down all factors outside the middle.
)m̄+1

Lemma 8. Let 0 < η < 1/4 and ρ = η/(4(m̄ + 1))
. Let F = di=1 Hui ∈ Pd with d ≥ m̄
(pad with factors H−1 = 1 if necessary) and W (F ) < ρ. Put pi = (1 + ui )/2 and order them as
p(1) ≥ p(2) ≥ · · · ≥ p(d) . Then
(

X

p(i) < η,

and

Q

1 − p(j) < η

if j ≥ 1.

i>m̄

Let G be the product of the factors at the positions 1, . . . , j and m̄ + 1, . . . , d, and Fmid the
product of the m factors at positions j + 1, . . . , m̄, so that F = GFmid . Then
∥G − tj ∥∗ ≤ 2j (3j + 6)η.

(9)

Proof. Each factor is Hui = (1 − pi ) + pi t, so [ti ]F = Pr(S = i) for a sum S of independent
Bernoulli variables with success probabilities pi (this is Hoeffding’s setting). As 2i ≥ 1,
W (F ) ≥ Pr(S > m̄) + Pr(S < j).
Put α = η/(2(m̄ + 1)), so ρ = (α/2)m̄+1 , and suppose i>m̄ p(i) ≥ η. If p(m̄+1) ≥ α, then
the first m̄ + 1 trials all succeed with probability at least αm̄+1 > ρ. Otherwise every p(i) with
i > m̄ is below α, and we group these trials consecutively into groups of total probability in
P

7


Lluis Eriksson

Two negative roots suffice

[α, 2α), leaving a remainder of total less than α. With g groups, 2(m̄ + 1)α = η ≤ 2gα + α,
hence g ≥ m̄ + 1. Each group contains a success with probability at least 1 − e−α ≥ α/2,
independently, so Pr(S ≥ m̄ + 1) ≥ (α/2)m̄+1 = ρ. Both cases contradict W (F ) < ρ.
If j ≥ 1 and 1 − p(j) ≥ η, then 1 − p(i) ≥ η for all i ≥ j, and the probability that all trials at
Q
positions i ≥ j fail is at least η m+1 i>m̄ (1 − p(i) ) ≥ η m+1 (1 − η). This event forces S ≤ j − 1,
and η m+1 (1 − η) > η m̄+1 4−m̄−1 ≥ ρ, a contradiction.
For (9) note ∥Hu ∥∗ = 1 + p ≤ 2 and ∥t∥∗ = 2. For i ≤ j, Hu(i) − t = (1 − p(i) )(1 − t) has norm
3(1 − p(i) ) ≤ 3(1 − p(j) ) < 3η; telescoping over the j head factors gives a head error at most
Q
3j2j−1 η. For the tail, ∥Hu − 1∥∗ = 3p, the tail product has norm at most (1 + p(i) ) ≤ eη < 2,
and telescoping gives a tail error at most 3ηeη < 6η. Writing G−tj = (head−tj )·tail+tj (tail−1)
gives ∥G − tj ∥∗ ≤ 3j2j η + 2j · 6η.

7 Proof of Theorem 7
Constants. Set
η=

1
,
m
256 K 3 2j (3j + 6)

R = K(2m̄ + 1),

C=

8R
,
ρ

U =1+

m
X

|ck |,

k=2

with K from (7) and ρ from Lemma 8; clearly η < 1/4. Let T = Qh (A, B, N ) with A, B, N
from (8) and
(
)
h = max 256 U R, MO ,
(10)
where MO is the finite number defined in the last step below. At F∗ we have A = B = W = 0
and N = 1, so T (F∗ ) = y 2 + 1, which is not real rooted. By (2), a member F ∈ S fails the weak
test exactly when h2 (A2 + B 2 ) < N 2 , which implies
h max(|A|, |B|) < |N |,

(11)

all functionals being evaluated at F . Assume (11) for some F ∈ S, normalized by F (1) = 1.
Step 1: the penalty is small. Since i [ti ]F = 1, we have ∥F ∥∗ ≤ 2m̄ + W with W = W (F ).
By (7), |Ek (F )| ≤ K(2m̄ + W ) ≤ R(1 + W ) and |N | ≤ (U − 1)R(1 + W ). Hence (11) and
h ≥ 256U R give max(|A|, |B|) < (1 + W )/256. From (8),
P

1
CW = E2 (F ) + δ − B < R(1 + W ) + 32
+ 1+W
256 < 2R(1 + W ),

so 4W < ρ(1 + W ), that is W < ρ/(4 − ρ) < ρ.
Step 2: localization. Apply Lemma 8 and set F0 = tj Fmid . Since ∥Fmid ∥∗ ≤ 2m , (7) and (9)
give, for 1 ≤ k ≤ m,
|Ek (F ) − Ek (F0 )| ≤ K ∥G − tj ∥∗ ∥Fmid ∥∗ ≤ K2m 2j (3j + 6)η =

(2/3)m
1
≤
.
256
256

Here Ek (F0 ) are the elementary symmetric functions of the m middle parameters. Thus
|E1 (F0 )| < |A| + 1/256 < 3/256. Since CW ≥ 0, also E2 (F ) ≥ B − δ > −δ − 2/256 and
E2 (F0 ) > −δ − 3/256. The sum of the squares of the middle parameters is E1 (F0 )2 − 2E2 (F0 ) <
(3/256)2 + 2(δ + 3/256) < 1/4, so all middle parameters lie in (−1/2, 1/2). By Lemma 8 the
parameters at positions 1, . . . , j exceed 1 − 2η > 1/2 and those at positions beyond m̄ are below
−1 + 2η < −1/2.

8


Lluis Eriksson

Two negative roots suffice

Step 3: one middle value. Suppose all middle parameters equal u, so Fmid = Hum with
(
)
|u| < 1/2. Since Ek vanishes on multiples of Lm , Ek (F ) − Ek (F0 ) = Ek (G − tj )(Hum − Lm ) .
(
)
P
From Hum − Lm = i≥1 mi ui Lm−i Di and ∥L∥∗ = ∥D∥∗ = 3/2,
∥Hum − Lm ∥∗ ≤ (3/2)m (1 + |u|)m − 1 ≤ m(3/2)2m−1 |u| ≤ 3m |u|,
(

)

where the last step is 2m 3m−1 ≤ 4m for m ≥ 2. Hence |Ek (F )−Ek (F0 )| ≤ K2j (3j +6)η 3m |u| =
( ) k
|u|/256. As Ek (F0 ) = m
k u ,
|A| ≥ (m − 1/256)|u|,

|N | ≤

X

(( )
m

|ck |

k

)

|u|
|u|k + 256
≤ U (2m + 1)|u|,

k≥2

P (m) 1−k

using |u|k ≤ |u|21−k and k k 2
≤ 2m . If u = 0 then N = 0 and (11) is impossible;
otherwise (11) would give 256U R(m − 1/256) < U (2m + 1), which is false as R ≥ 2m + 1.
Step 4: two middle values. Otherwise the middle parameters take two distinct values u < v,
both in (−1/2, 1/2). Since F ∈ S has at most two distinct interior parameters, every parameter
outside the middle is an endpoint: those at positions 1, . . . , j equal 1 and those beyond m̄ equal
−1. Thus F = tj Hul Hvq lies in the open triangle (j, l, q) with the same j and m, and W (F ) = 0.
On the closed triangle ∆ = {−1 ≤ u ≤ v ≤ 1} the functionals become polynomials A, B, N
in (u, v). As shown after (4), their only common zero in ∆ is the node zl of (4). There the
Jacobian determinant of (A, B) equals lq(u − v) ̸= 0, because 2E2 = A2 − lu2 − qv 2 .
For l ̸= r we have N (zl ) = 0. By the inverse function theorem there are a neighborhood Vl
of zl and cl > 0 with |(u, v) − zl | ≤ cl max(|A|, |B|) on Vl ∩ ∆; with Λl a Lipschitz constant of
N on ∆ this gives |N | ≤ cl Λl max(|A|, |B|) there. On the compact set ∆ \ Vl , and for l = r
on ∆ \ O, the continuous function max(|A|, |B|) has a positive minimum µl , and |N | ≤ νl ; so
|N | ≤ (νl /µl ) max(|A|, |B|). Define
|N (u, v)|
,
1≤l<m (u,v)∈∆O max(|A(u, v)|, |B(u, v)|)

MO = max

sup

l

where ∆O
/ O.
l is the set of (u, v) ∈ ∆ with (A, B) ̸= (0, 0), and for l = r in addition (u, v) ∈
This supremum is finite by the two bounds above. With (10), inequality (11) fails at every
member of ∆O
l ; the remaining points with A = B = 0 are the nodes zl , l ̸= r, where N = 0,
and the node zr ∈ O. This proves the theorem.
□
On the size of h. The constant 256U R is explicit. The second term MO in (10) is the
supremum of a ratio of explicit polynomials over a compact semialgebraic set; for rational δ and
a rational polygon O it is a real algebraic number computable by the procedure of Section 9,
but we give no closed formula for general (j, m, r). For j = 0, m = 4, r = 2, δ = 1/32 and O
the whole open triangle, Section 11 shows that MO ≤ 387, so h = 256U R = 430047232 works.

8 How small can a universal test be?
Theorem 7 forces a set of parameters of positive area in the closure of any sufficient subfamily
of the two value tests. Write a(u) = (1 − u)/(1 + u) for the absolute value of the root of Hu .
Corollary 9. If E ⊆ Sd suffices for all weak maps in degree at most d, then in each open
triangle (j, r, m − r) with j + m ≤ d the parameter pairs of E are dense in the region
0 < log

a(u)
1
< √ .
a(v)
2 m

(12)

The same holds on S for the full ring.
9


Lluis Eriksson

Two negative roots suffice

Proof. The substitution t 7→ ct with c > 0, followed by normalization at 1, acts on parameters
by an increasing homeomorphism of [−1, 1] fixing both endpoints and divides both absolute
root values by c. Given (u, v) in (12), choose c so that the transformed pair (u′ , v ′ ) satisfies
ru′ + (m − r)v ′ = 0; this is possible by continuity, as the weighted sum increases from −m
to m. As a function of log a the parameter (1 − a)/(1 + a) has derivative of absolute value
√
2a/(1 + a)2 ≤ 1/2, so 0 < v ′ − u′ < 1/(4 m). As u′ < 0 < v ′ , the weighted sum of
squares is at most m(v ′ − u′ )2 < 1/16, so Theorem 7 applies with 2δ equal to this sum. If E
missed a neighborhood of (u, v), the separator of Theorem 7 for the transformed neighborhood,
precomposed with the substitution, would pass all of E and fail somewhere. Positive normalizing
factors do not affect any test.
Arbitrary test inputs. Even without the restriction to two values, no semialgebraic subset
of Pd of dimension less than two suffices, for d ≥ 2. Indeed, let ψ(f ) = ([t0 ]f, [t2 ]f ). The image
ψ(Pd ) has interior, as it contains the image of the open set of quadratics with two distinct
negative roots normalized at 1. The closure of the image of a test set of dimension at most one
has dimension at most one by the semialgebraic dimension theorem. Take z in the interior of
ψ(Pd ) outside that closure, and a > 0 smaller than its distance to it. With (A, B) = ψ(f )−zf (1)
and N = af (1), the rank three map Q1 (A, B, N ) passes all those tests and fails at any f with
ψ(f ) = z. For strict testing even f 7→ A(f ) + B(f )y is a counterexample, since its output is
zero exactly over z. This bound concerns semialgebraic test sets; it does not exclude countable
dense test sets for the weak problem.
Why quadratic outputs detect every gap in finite degree. Suppose a test set E ⊆ Pd
misses a weak failure p = T (f ) ̸= 0 with p(z) = 0 for a nonreal z. Write A + iB = T (·)(z) and
choose an output coefficient N of T that is nonzero at f . There is h with |N (g)| ≤ h |T (g)(z)|
for all g ∈ Pd that pass the test. Indeed the output degrees are bounded, and the real rooted
or constant polynomials of unit coefficient norm and bounded degree form a compact set on
which evaluation at z does not vanish; closedness follows from continuity of roots in a small
disk around a nonreal root of a nonzero limit. Then Qh (A, B, N ) passes every test in E and
fails at f . For a strict failure take A + By. So deciding whether a test set is universal in finite
degree may be restricted to outputs of degree at most two.

9 A coefficient criterion and its cost
We now replace the real rootedness of (1) by signs of real bivariate polynomials. Let n ≥ 1
bound the degrees of the Pi . For a triangle put g(y) = Φj,r,q (u, v; y) and define the symmetric
matrix Z of order n, with entries polynomial in (u, v), by
n−1
X

Zab xa y b =

a,b=0

and write det(In + sZ) = 1 +

g(x)g ′ (y) − g(y)g ′ (x)
,
x−y

(13)

k
k=1 bk (u, v)s .

Pn

Theorem 10. Let d ≥ 2. A map T on R[t]≤d with columns of degree at most n is weak if and
only if bk ≥ 0 on the triangle for all 1 ≤ k ≤ n and every weak triple (j, r, q). It is strict if and
P
only if, on every triangle with r = 1, all bk ≥ 0 and nl=0 ([y l ]g)2 > 0. If the matrix of T is
given by rational entries, both properties are decidable in time polynomial in the bit size of the
matrix. Every weak failure has a witness (u, v) in (1) with rational coordinates; a strict failure
caused by a zero output may require irrational coordinates.

10


Lluis Eriksson

Two negative roots suffice

Proof. Exactness. For nonconstant g let α run through its distinct roots with multiplicities mα .
P
P
g(x) g(y)
Since g ′ /g = mα /(y − α), the right side of (13) equals α mα x−α
y−α . If all roots are real
this is a sum of squares of real linear forms, so Z ⪰ 0. Conversely the polynomials g/(y − α)
for distinct α are linearly independent over C (divide by g and use partial fractions). If α, ᾱ is
a nonreal pair, choose a linear functional λ on C[y]<n with λ(g/(y − α)) = i, λ(g/(y − ᾱ)) = −i
and λ = 0 on the other quotients. Replacing λ by the average of λ and p 7→ λ(p̄) keeps these
values and makes λ real on real polynomials. Applying λ in both variables gives −2mα < 0,
so Z ̸⪰ 0. Constant and zero g give Z = 0. Thus g is real rooted or zero if and only if Z ⪰ 0.
Q
Finally det(In + sZ) = i (1 + sλi ) over the eigenvalues, so all bk ≥ 0 if Z ⪰ 0, while a negative
eigenvalue gives the positive root s = −1/λi , impossible when all coefficients are nonnegative.
Combined with Theorem 1, this proves the two criteria.
Input size. Let the matrix have (d + 1)(n + 1) rational entries with numerators and
denominators of absolute value at most 2τ ; its bit size S is at least max((d + 1)(n + 1), τ ).
Multiplying T by the positive product of all denominators changes no condition, and gives
integer entries of absolute value at most 2τ1 , τ1 = ((d + 1)(n + 1) + 1)τ . For a polynomial p in
u, v let ∥p∥1 be the sum of the absolute values of its coefficients; it is submultiplicative.
Degrees and sizes. The polynomial 2r+q tj Hur Hvq = tj ((1 − u) + (1 + u)t)r ((1 − v) + (1 + v)t)q
has coefficients in Z[u, v] of total degree at most r + q ≤ d whose norms ∥ · ∥1 add up to at
most 4r+q ≤ 4d . Replacing g by g̃ = 2r+q g multiplies Z by 4r+q and bk by 4(r+q)k , so signs
are unchanged. Each coefficient of g̃ satisfies ∥[y l ]g̃∥1 ≤ Γ := 2τ1 4d . Each entry of Z is a
P
P
combination
cil [y i ]g̃ [y l ]g̃ with
|cil | ≤ n2 (n + 1), read off from (13). Hence the entries
have degree at most 2d and ∥Zab ∥1 ≤ ζ := n2 (n + 1)Γ2 . The coefficient bk is the sum of the
(n)
(n )
k
k
k principal minors of order k, so deg bk ≤ 2dk and ∥bk ∥1 ≤ k k! ζ ≤ (nζ) . All these are
integer polynomials of bit size O(n log(nζ)) = O(n(τ1 + d + log n)) and with at most (2dn + 1)2
monomials; these bounds are checked on the example of Section 4 by the verifier.
Computing the bk . The algorithm of Berkowitz [3] computes the characteristic polynomial of
an n × n matrix over any commutative ring with O(n4 ) ring additions and multiplications and
no divisions. Over Z[u, v] every intermediate quantity is either an entry of a product Ri Ali Ci
of submatrices of Z, of norm at most (nζ)l+2 with l < n, or a coefficient of the characteristic
polynomial of a principal submatrix, of norm at most (nζ)n ; degrees stay below 2d(n + 1). So
the bk are computed exactly in time polynomial in S.
The sentences. With ∆(u, v) the formula u + 1 ≥ 0 ∧ v − u ≥ 0 ∧ 1 − v ≥ 0, a weak failure
on a triangle is the existential sentence
∃u ∃v ∆(u, v) ∧ b̃k (u, v) < 0
(

)

(1 ≤ k ≤ n),

where b̃k is the integer polynomial computed above. A strict failure on a triangle with r = 1 is
either such a sentence or the separate exact zero query
(

∃u ∃v ∆(u, v) ∧

n
^

)

[y l ]g̃(u, v) = 0 ,

l=0

which has n + 4 atoms of degree at most d and coefficients of bit size at most τ1 + 2d. There
(
)
( )
are at most n d+1
weak queries and (n + 1) d2 strict queries. Each sentence has one block of 2
3
variables, at most max(4, n + 4) atoms of degree at most D = 2dn, and integer coefficients of
bit size L polynomial in S.
Decision. Renegar [12, abstract and Section 1] decides a sentence with ω quantifier blocks of
n1 , . . . , nω variables, µ atoms of degree
at most D and integer coefficients of bit size at most L
Q
2O(ω) k nk
with L(log L)(log log L)(µD)
bit operations. Here ω = 1 and n1 = 2, so each query
11


Lluis Eriksson

Two negative roots suffice

costs L(log L)(log log L)(µD)c0 bit operations for an absolute constant c0 , the constant implicit
in Renegar’s bound for ω = 1, which he does not make explicit. With µ ≤ n + 4, D ≤ 2dn and
L polynomial in S, and polynomially many queries, the total cost is polynomial in S.
Witnesses. If b̃k (u0 , v0 ) < 0 at a point of the triangle, the inequality holds on a relatively
open subset of the triangle, which has nonempty interior and therefore contains rational points.
A common zero of the coefficients of g̃ is a point of a real algebraic set, and can be irrational;
Renegar’s procedure decides its existence without producing a rational witness.

10 Tests using only the matrix entries
It is possible to remove even the two free real parameters, at the cost of a countable list of
inequalities, each involving only finitely many columns. Use u = 2x − 1 and v = 1 − 2y as
parameter coordinates, reserving a different letter for the output variable. Then the triangle is
P
x, y ≥ 0, x + y ≤ 1. For a polynomial Ψ = ψil xi y l and positive integers a1 , a2 , a3 set
Ma1 a2 a3 (Ψ) =

X
i,l

ψil

(a1 )i (a2 )l
,
(a1 + a2 + a3 )i+l

(a)i =

i−1
Y

(a + k).

(14)

k=0

Corollary 11. For every triple (j, r, q) form the bk of Theorem 10 from the columns j through
j + r + q, with n an output degree bound for them. Weak preservation on R[t] is equivalent to
Ma1 a2 a3 (bk ) ≥ 0 for all such k and all positive integers a1 , a2 , a3 . For strict preservation use
only r = 1 and require in addition that on each such triangle the infimum of Ma1 a2 a3 applied to
P
l
2
l ([y ]g) be positive.
Proof. By two beta integrals, (14) is the average of Ψ over the triangle with the Dirichlet density
proportional to xa1 −1 y a2 −1 (1 − x − y)a3 −1 . The infimum over a1 , a2 , a3 equals the minimum of
Ψ on the triangle: with a1 + a2 + a3 → ∞ and a1 , a2 in prescribed proportions, the averages of
each monomial converge to its value at any prescribed point, including boundary points, while
averages never go below the minimum. Apply this to each sign condition.
A negative coefficient test. On the two pair triangle (0, 2, 2) of Section 4 form Ψ =
10242 (A2 + (B ′ )2 ) − N 2 at parameters u, u, v, v; its sign is exactly the quadratic discriminant
test, and it has 25 integer coefficients in x, y. Its value at x = y = 7/16 is −1/64. For k0 = 109
the average (14) is the exact rational number
M7k0 ,7k0 ,2k0 (Ψ) = −

N0
,
D0

where
N0 = 40329505993910429664701390397245382913683678749728627452569948960,
D0 = 3133000192224113542689559665364735761294652474362299159666305882353,
in lowest terms, approximately −0.0128725. Hence −1/77 < M7k0 ,7k0 ,2k0 (Ψ) < −1/78, with
exact margins exceeding 10−4 and 5 · 10−5 respectively. No remainder estimate is involved:
the value is a finite sum of 25 rational terms, computed exactly in rational arithmetic by the
verifier and recomputed in the Lean kernel (theorems moment_bracket and moment_ratio of
Appendix A). The polynomial time decision of Theorem 10 does not search over these indices.

12


Lluis Eriksson

Two negative roots suffice

11 An explicit operator on the full ring
Take m = 4, j = 0, r = 2 and δ = 1/32 in (6) to (8), with N = 384E4 − E2 instead of the
normalized interpolant; at the node F∗ this N equals 1/8, and the nodes for l = 1, 3 are not
needed. Then K = 44 = 256, m̄ = 4, R = 256 · 17 = 4352, U = 1 + 384 + 1 = 386, and we take
h = 256U R = 430047232. All columns of Qh (A, B, N ) are integral by (6), since h is divisible by
32 and C is an integer. Steps 1 to 3 of Section 7 apply verbatim with these constants. In Step
4 only the splits l = 1, 3 remain, the triple patterns, where W = 0 and B ′ = 32B, so (3) gives
|N | ≤ 192|B| + 195|A| ≤ 387 max(|A|, |B|), and h ≥ 387. Thus this h works against all triangles
other than (0, 2, 2) in all degrees, and the quartic of Section 4 still maps to 8192(1 + Y 2 ) in the
output variable Y .

12 The half axis formulation and other output sets
As quoted in Section 1, Borcea and Brändén [4, Section 4, case (d), page 489] single out half
line inputs; the AIM question fixes one of the two signs. For the formulation allowing either
sign, apply the criterion twice, to the columns Pi and to the columns (−1)i Pi .
One may also prescribe the output zero set. Write π(J) for the nonzero univariate polynomials
whose zeros all belong to J ⊆ C; nonzero constants belong to π(J). The arguments below work
verbatim for real and for complex linear maps over their respective fields.
Corollary 12. Let J ⊆ C. A linear map T sends π((−∞, 0]) into π(J) ∪ {0} if and only if
every output in the weak list of Theorem 1 lies in π(J) ∪ {0}. If J =
̸ C, it sends π((−∞, 0]) into
π(J) if and only if every output in the strict list lies in π(J). For real maps and J = (−∞, 0],
which is case (d) of [4] proper, one imposes the output restriction in Theorem 10 by adjoining
the inequalities ([y i ]g)([y l ]g) ≥ 0 for 0 ≤ i, l ≤ n.
Proof. A failure with nonzero image supplies a point z ∈
/ J at which that image vanishes. The
two real equations used in Lemmas 3 and 4 work at this point without change, and Lemma 2
identifies the triangle. An identically zero image in the strict case is caught by Lemma 4 applied
to evaluation at a point outside J. For the last statement, the inequalities say that all nonzero
coefficients have one sign, which excludes positive roots; conversely a real polynomial with all
roots in (−∞, 0] has this property by factorization.
Intervals. For a real interval I in place of the input half axis there is a uniform variant: in
each degree it suffices to test monic inputs with at most four distinct roots in I, for either
convention when J ̸= C. Indeed, place the finitely many roots of a putative failure in a compact
subinterval [β1 , β2 ] ⊆ I. All monic polynomials of that degree with roots there form a compact
family. In Lemma 3 split off three distinct roots in (β1 , β2 ) and perturb their monic cubic by
a polynomial of degree at most two, which keeps the leading coefficient. The same convex
hull argument leaves two endpoints and at most two further roots. A degenerate interval or a
constant input needs no reduction.

13 Context
Which input class matters. The diagonal case is the theory of multiplier sequences of the
second kind of Pólya and Schur [11]. For example T (ti ) = γi y i on the full ring can be tested
on (1 + t)n for every n. Borcea and Brändén characterize the real stability preservers on all
of R[z1 , . . . , zn ] and on the spaces of bounded degree in [5, Theorems 1.4 and 1.2]; these are
multivariate statements, and for one variable, where real stability means real rootedness, they
13


Lluis Eriksson

Two negative roots suffice

characterize the linear maps preserving real rootedness on the entire real rooted class. The
input restriction of [1] changes the problem already in rank two: the map f 7→ f (1)y 2 − f (2)
is strict for our input class, since f (2)/f (1) > 0, but at f = t − 3/2, which is real rooted, its
output −(y 2 + 1)/2 has nonreal roots.
Which part uses the geometry of slices. The elementary perturbation of Lemma 3,
known from [14], gives the weak upper bound. The distinction between meeting a fiber and
controlling its convex hull explains why the strict list can be shorter. The sharpness problem
carries an additional constraint: all unwanted tests, across all shifts and degrees, must have real
rooted outputs or lie in the kernel of all three functionals. The interpolation (5) controls the
central slice, and the extension (6) keeps this control when arbitrarily many factors approach
an endpoint.

14 Verification
The general theorems use no computation. Computation enters only in the integer example of
Section 4, the moment value of Section 10, and the constants of Section 11. Two independent
checks accompany the paper in one archive; Appendix A lists every formal statement.
Scope of the Lean proofs. The Lean development uses Lean 4 version 4.36.0 with no
Mathlib and no other dependency: the single library file RootTests.lean imports only Init,
and Audit.lean prints the axioms of all 22 theorems. All theorems are about integers and
natural numbers. For the quartic of Section 4, write the four parameters with a common
denominator ∆0 as a/∆0 , b/∆0 , c/∆0 , f /∆0 . Clearing denominators, the three rows become
∆30 s,

∆20 (32e + ∆20 ),

384ϖ − ∆20 e,

with s, e, ϖ the elementary symmetric functions of the integer numerators of orders 1, 2, 4. Lean
proves, for all integers a, b, c, f, ∆0 , that the discriminant of Q1024 applied to these rows is
nonnegative in the triple case (b = c = f , |b| ≤ |∆0 |) and in the endpoint case (all numerators
at most |∆0 | in absolute value, one of them equal to it). This covers every rational parameter
point of these faces. The passage to real parameters is by density of the rationals and continuity
of the discriminant, a one line argument that is not formalized, since Lean core has no real
numbers. Lean also proves the failure at (−1, −1, 1, 1) with ∆0 = 8, the exact moment value of
Section 10, the constants 4352, 386, 430047232 and 387 ≤ 430047232 of Section 11, and the
inequality 2m3m−1 ≤ 4m for all m ≥ 2 used in Step 3. Theorems 1, 7 and 10, Lemmas 2 to 8,
and the identities (5) to (7) for general m and j are not formalized.
The exact Python verifier. The files exact.py, verify.py and test_roots.py use only
integers and fractions.Fraction under Python 3.12.3; an abstract syntax tree audit rejects
floating point literals, the division operator and floating point functions. The verifier recomputes
( )
a stored certificate certificate.json. It enumerates all 20
4 = 4845 sorted quadruples of
integers from −8 to 8 with ∆0 = 8, computes the exact discriminant for each, confirms the triple
and endpoint bounds on 225 and 1785 of them, and finds exactly one failure, (−1, −1, 1, 1). It also
checks the identity (3), the formula (6) and the estimate (7) for 2 ≤ m ≤ 12, the interpolation
of Section 5 for 2 ≤ m ≤ 40, the constants of Section 7, the bound ∥Hum − Lm ∥∗ ≤ 3m |u| on a
rational grid, the degree and norm bounds in the proof of Theorem 10 on all ten triangles of
the quartic, and the moment value. The test suite runs under pytest with warnings turned into
errors.
Reproduction. The archive contains a toolchain file pinned to leanprover/lean4:v4.36.0,
a lakefile.toml without dependencies, and a script check.sh that runs the Python verifier
14


Lluis Eriksson

Two negative roots suffice

and tests, lake build with warnings as errors, the axiom audit (only propext and Quot.sound
occur), and a kernel replay with leanchecker. The file SHA256SUMS records the checksums of
all files.

A Formal statements
All statements are in Lean 4.36.0 over Int or Nat, in the namespace RootTests. Here
|x| is Int.natAbs, mgh (A, B, N ) = (hA)2 + (hB)2 − N 2 is the definition margin, and
qr(a, b, c, f, ∆0 ) = mg1024 (∆30 s, ∆20 (32e + ∆20 ), 384ϖ − ∆20 e) with s, e, ϖ the elementary
symmetric functions of a, b, c, f of orders 1, 2, 4 is the definition quartic. Universal quantifiers
over all integer or natural variables are implicit. Every proof is checked by the kernel; the
axioms are listed by Audit.lean, and only propext and Quot.sound occur.
Name

Statement

wedge_left, wedge_right
joint_null
discriminant
sq_le, sq_nn
margin_nonneg
triple_identity
triple_margin, three_equal
wide_first, wide_second
boundary_margin
square_sum
endpoint
split_failure
split_coordinates
moment_bracket
moment_ratio
explicit_constants

a · (a × b) = 0 and b · (a × b) = 0 in Z3
for a, b ∈ Z3 there is v ̸= 0 with a · v = b · v = 0
(hB)2 − (N + hA)(N − hA) = mgh (A, B, N )
|a| ≤ |b| ⇒ a2 ≤ b2 ; 0 ≤ a2
|N | ≤ 1024 max(|A|, |B|) ⇒ 0 ≤ mg1024 (A, B, N )
the identity (3) with denominators cleared by ∆0
|b| ≤ |∆0 | ⇒ 0 ≤ qr(a, b, b, b, ∆0 )
auxiliary bounds for boundary_margin
∆20 ≤ s2 − 2e, |e| ≤ 6∆20 , |ϖ| ≤ ∆40 ⇒ the rows have mg1024 ≥ 0
s2 − 2e = a2 + b2 + c2 + f 2
all of |a|, |b|, |c|, |f | ≤ |∆0 |, one equal ⇒ 0 ≤ qr(a, b, c, f, ∆0 )
qr(−1, −1, 1, 1, 8) = −262144
at that point the three rows are 0, 0, 512
0 < D, −D < 77A, 78A < −D
A · 3133000 . . . 2353 = −40329505 . . . 8960 · D (full digits)
44 (24 + 1) = 4352, 1 + 384 + 1 = 386, 256 · 386 · 4352 = 430047232,
387 ≤ 430047232
2 · 3n+3 ≤ 4n+3
2(n + 2)3n+1 ≤ 4n+2 , that is 2m3m−1 ≤ 4m for m ≥ 2

three_pow_step
growth_bound

In moment_bracket and moment_ratio, D = (16k0 )8 and A is the numerator of (14) for Ψ
over this common denominator, computed from the three integer coefficient tables of A, B ′ and N
on the triangle (0, 2, 2) by the definitions rowA, rowB, rowN, rising, numer and sqMoment. The
Python verifier checks that these tables coincide with the coefficients it extracts independently.
The kernel evaluates both statements by decide +kernel, without native_decide. The
theorem joint_null is the dimension count used in Lemma 3 for k = 2 in integer form; it is
included as a sanity check and is not needed elsewhere.

References
[1] AimPL: The geometry of polynomials in combinatorics and sampling. American Institute of
Mathematics problem list, Section 1 (Preservers), Problem 1.3, aimpl.org/geompolysampling/1.
Accessed December 2026.
[2] V. I. Arnold. Hyperbolic polynomials and Vandermonde mappings. Funktsional. Anal. i Prilozhen.
20 (1986), no. 2, 52 to 53.
[3] S. J. Berkowitz. On computing the determinant in small parallel time using a small number of
processors. Inform. Process. Lett. 18 (1984), 147 to 150.
[4] J. Borcea and P. Brändén. Pólya Schur master theorems for circular domains and their boundaries.
Ann. of Math. (2) 170 (2009), no. 1, 465 to 492. arXiv math/0607416.

15


Lluis Eriksson

Two negative roots suffice

[5] J. Borcea and P. Brändén. The Lee Yang and Pólya Schur programs. I. Linear operators preserving
stability. Invent. Math. 177 (2009), no. 3, 541 to 569. arXiv 0809.0401.
[6] A. B. Givental. Moments of random variables and the equivariant Morse lemma. Russian Math.
Surveys 42 (1987), no. 2, 275 to 276.
[7] W. Hoeffding. On the distribution of the number of successes in independent trials. Ann. Math.
Statist. 27 (1956), 713 to 721.
[8] V. P. Kostov. On the geometric properties of Vandermonde’s mapping and on the problem of
moments. Proc. Roy. Soc. Edinburgh Sect. A 112 (1989), no. 3 and 4, 203 to 211.
[9] A. Lien and R. Schabert. Shellable slices of hyperbolic polynomials and the degree principle. arXiv
2402.05702.
[10] L. Mattner. Extreme expectations of Bernoulli convolutions given their first few moments are
attained at shifted convolutions of as few binomials. arXiv 2204.06040.
[11] G. Pólya and I. Schur. Über zwei Arten von Faktorenfolgen in der Theorie der algebraischen
Gleichungen. J. Reine Angew. Math. 144 (1914), 89 to 113.
[12] J. Renegar. On the computational complexity and geometry of the first order theory of the reals,
Part I. J. Symbolic Comput. 13 (1992), 255 to 299.
[13] C. Riener. On the degree and half degree principle for symmetric polynomials. J. Pure Appl. Algebra
216 (2012), no. 4, 850 to 856.
[14] C. Riener and R. Schabert. Linear slices of hyperbolic polynomials and positivity of symmetric
polynomial functions. J. Pure Appl. Algebra 228 (2024), no. 5, 107552. arXiv 2203.08727.
[15] V. Timofte. On the positivity of symmetric polynomial functions. Part I: General results. J. Math.
Anal. Appl. 284 (2003), no. 1, 174 to 190.

16
