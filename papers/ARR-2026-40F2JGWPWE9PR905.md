# Disproof of the Daurat-Gardner Ridge-Function Problem for Planar Convex Bodies and Exact Switching Families for Four-Direction X-Rays

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/](https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/ARR-2026-40F2JGWPWE9PR905-v1.pdf](https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/ARR-2026-40F2JGWPWE9PR905-v1.pdf)
- **AIRR Identifier:** `ARR-2026-40F2JGWPWE9PR905` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.MG, Functional Analysis, Combinatorics
- **Keywords:** geometric tomography, X-rays of convex bodies, ridge functions, additive sets, switching components, Gardner-McMullen theorem, Daurat-Gardner problem, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.34/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202640f2jgwpwe9pr905.v1](https://n2t.net/ark:/77985/a1arr202640f2jgwpwe9pr905.v1)

## How to Cite

> Lluis Eriksson (2026). Disproof of the Daurat-Gardner Ridge-Function Problem for Planar Convex Bodies and Exact Switching Families for Four-Direction X-Rays. AIRR.SCIENCE, ARR-2026-40F2JGWPWE9PR905 (v1). https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/

```bibtex
@article{arr_2026_40f2jgwpwe9pr905,
  author  = {Lluis Eriksson},
  title   = {{Disproof of the Daurat-Gardner Ridge-Function Problem for Planar Convex Bodies and Exact Switching Families for Four-Direction X-Rays}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-40F2JGWPWE9PR905 (v1)},
  url     = {https://airr.science/papers/ARR-2026-40F2JGWPWE9PR905/},
}
```

## Abstract

In 2007, A. Daurat and R. J. Gardner posed Problem 1.46 of the American Institute of Mathematics (AIM) problem list on Fourier Analytic Methods in Convex Geometry: for the four directions U_2 = {(1,0), (0,1), (2,1), (-1,2)}--which by the Gardner-McMullen theorem uniquely determine every planar convex body by parallel X-rays--is every planar convex body K in R^2 representable as a nonnegative level set K = {x in R^2: (f_1 + f_2 + f_3 + f_4)(x) >= 0} of a sum of four ridge functions f_i(x) = g_i(<x, v_i>)? We answer this question completely in the negative via an explicit 16-point integer switching component P = C_4(3,5) U C_4(4,1), Q = C_4(4,3) U C_4(5,-1) having identical projections with respect to all four direction normals of U_2 while satisfying max(|4x+y|, |-x+4y|) = 17 on P and = 19 on Q. This single finite witness proves that an entire Hausdorff-open neighborhood of planar convex bodies--including the rotated square S_18 and the strictly convex degree-8 real-analytic algebraic body K_8 = {(4x+y)^8 + (-x+4y)^8 <= 15,500,000,000}--fails to be additive for U_2, even up to Lebesgue measure zero and for arbitrary (not necessarily measurable) univariate functions g_1,...,g_4: R -> R. Moreover, epsilon-disk thickening constructs compact regular sets K' != K with lambda_2(K Delta K') > 0 and identically equal parallel X-rays with respect to U_2, demonstrating that U_2 uniquely determines convex bodies among convex bodies yet fails to determine even smooth strictly convex algebraic bodies among measurable sets. Generalizing this mechanism, we construct an exact two-parameter infinite family of 4(m_1+m_2)-point switching components for every four-direction set V(kappa) = {(1,0),(0,1),(1,1),(1,-kappa)} with integer cross-ratio parameter kappa = m_1 m_2 >= 1 and every real parameter alpha > 1, strictly separated by a continuum of centrally symmetric parallelograms Pi_{m_1,m_2}(alpha) with uniform Minkowski gauge ratio 1 + 2(alpha-1)/(kappa*alpha^2 + 1). By the Gardner-McMullen and Gardner-Gritzmann theorems, every integer kappa >= 4 yields a four-direction convex-uniqueness set exhibiting the same dichotomy, with sharp optimal separation gap g_max(kappa) = sqrt(1 + 1/kappa) - 1 hitting the exact quadratic ellipse barrier (1 + g_max(1))^2 = 2 at kappa = 1. We further lift all obstructions to R^d (d >= 2) against sums sum_{i=1}^4 g_i(<x, v_i>) + H(x_3,...,x_d) with arbitrary H, and give a self-contained proof of an exact 8-point harmonic rigidity theorem: a four-direction set admits a simple 8-point switching component if and only if its cross-ratio is harmonic. All exact algebraic computations are independently certified by an AST-pure zero-float exact-Q Python suite, and the pointwise non-additivity theorems for S_18, K_8, rational-slope parallelograms Pi_{m_1,m_2}(a/b) (universally for all m_1, m_2 >= 1 and a > b > 0), and higher-dimensional lifting are formally verified in pure-Init Lean 4.36.0 without sorry or Classical.choice.

## Full Text

AIRR.SCIENCE · ARR-2026-40F2JGWPWE9PR905 v1 [math.MG] 15 Dec 2026

Disproof of the Daurat–Gardner Ridge-Function
Problem for Planar Convex Bodies and Exact
Switching Families for Four-Direction X-Rays
Lluis Eriksson
December 2026

Abstract
In 2007, A. Daurat and R. J. Gardner posed Problem 1.46 of the American Institute of
Mathematics (AIM) problem list on Fourier Analytic Methods in Convex Geometry: for the
four directions U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}—which by the Gardner–McMullen theorem
uniquely determine every planar convex body by parallel X-rays—is every planar convex body
K ⊂ R2 representable as a nonnegative level set K = {x ∈ R2 : (f1 + f2 + f3 + f4 )(x) ≥ 0}
of a sum of four ridge functions fi (x) = gi (⟨x, vi ⟩)?
We answer this question completely in the negative via an explicit 16-point integer
switching component P = C4 (3, 5) ∪ C4 (4, 1), Q = C4 (4, 3) ∪ C4 (5, −1) having identical
projections with respect to all four direction normals of U2 while satisfying max(|4x+y|, |−x+
4y|) = 17 on P and = 19 on Q. This single finite witness proves that an entire Hausdorff-open
neighborhood of planar convex bodies—including the rotated square S18 and the strictly
convex degree-8 real-analytic algebraic body K8 = {(4x+y)8 +(−x+4y)8 ≤ 15,500,000,000}—
fails to be additive for U2 , even up to Lebesgue measure zero and for arbitrary (not necessarily
measurable) univariate functions g1 , . . . , g4 : R → R. Moreover, ε-disk thickening constructs
compact regular sets K ′ ̸= K with λ2 (K△K ′ ) > 0 and identically equal parallel X-rays
with respect to U2 , demonstrating that U2 uniquely determines convex bodies among convex
bodies yet fails to determine even smooth strictly convex algebraic bodies among measurable
sets.
Generalizing this mechanism, we construct an exact two-parameter infinite family of
4(m1 + m2 )-point switching components for every four-direction set V (κ) = {(1, 0), (0, 1),
(1, 1), (1, −κ)} with integer cross-ratio parameter κ = m1 m2 ≥ 1 and every real parameter
α > 1, strictly separated by a continuum of centrally symmetric parallelograms Πm1 ,m2 (α)
with uniform Minkowski gauge ratio 1 + 2(α − 1)/(κα2 + 1). By the Gardner–McMullen and
Gardner–Gritzmann theorems, every integer κ ≥ 4 yields a four-direction convex-uniqueness
p
set exhibiting the same dichotomy, with sharp optimal separation gap gmax (κ) = 1 + 1/κ−1
hitting the exact quadratic ellipse barrier (1 + gmax (1))2 = 2 at κ = 1. We further lift all
P4
obstructions to Rd (d ≥ 2) against sums i=1 gi (⟨x, vi ⟩) + H(x3 , . . . , xd ) with arbitrary
H, and give a self-contained proof of an exact 8-point harmonic rigidity theorem: a fourdirection set admits a simple 8-point switching component if and only if its cross-ratio is
harmonic. All exact algebraic computations are independently certified by an AST-pure
zero-float exact-Q Python suite, and the pointwise non-additivity theorems for S18 , K8 ,
rational-slope parallelograms Πm1 ,m2 (a/b) (universally for all m1 , m2 ≥ 1 and a > b > 0),
and higher-dimensional lifting are formally verified in pure-Init Lean 4.36.0 without sorry
or Classical.choice.

MSC 2020: 52A10, 52A20, 44A12, 15A39, 52C35.
Keywords: geometric tomography, X-rays of convex bodies, ridge functions, additive sets,
switching components, Gardner–McMullen theorem.

1


1

Introduction and Main Results

A central theme of geometric tomography, initiated by P. C. Hammer’s X-ray problem [9] and
systematically developed in R. J. Gardner’s monograph [5], is the contrast between uniqueness
of sets among convex bodies and uniqueness among arbitrary measurable sets from finitely
many parallel X-rays. Given a nonzero direction v ∈ R2 \ {0}, the parallel X-ray of a bounded
measurable set E ⊂ R2 along lines orthogonal to v (equivalently, parallel to v ⊥ ) assigns to
each t ∈ R the one-dimensional Lebesgue measure of the slice {x ∈ E : ⟨x, v⟩ = t}. In their
landmark theorem, Gardner and McMullen [7] proved that three directions never suffice to
uniquely determine all planar convex bodies by their X-rays, whereas four directions suffice if
and only if they are not linearly equivalent to a subset of the directions of the sides and diagonals
of a regular polygon. A canonical concrete example is the four-direction set
U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}.

(1)

On the measure-theoretic side, Fishburn, Lagarias, Reeds, and Shepp [3, 4] (together with
Kuba and Volčič [11] and Kemperman [10]) studied additive sets: bounded measurable sets
E ⊂ R2 representable in the form
E =

n

x ∈ R2 :

k
X

o

gi (⟨x, vi ⟩) ≥ 0

(2)

i=1

for univariate functions g1 , . . . , gk : R → R (each fi (x) = gi (⟨x, vi ⟩) is called a ridge function
with direction normal vi ). Every bounded measurable additive set with integrable ridge functions
is automatically a set of uniqueness among all bounded measurable sets: if E ′ has the
same
R
′
parallel X-rays as E along lines orthogonal to v1 , . . . , vk , then λ2 (E ) = λ2 (E) and (1E −
P
1E ′ ) ki=1 gi (⟨x, vi ⟩) dx = 0 with an integrand that is nonnegative everywhere and strictly positive
on E ′ \ E, forcing λ2 (E ′ \ E) = 0 and hence λ2 (E△E ′ ) = 0 [3].
This connection motivated the following open problem posed by A. Daurat and R. J. Gardner
during the 2007 AIM workshop on Fourier Analytic Methods in Convex Geometry (paraphrased
from [1, Problem 1.46]):
Problem 1.46 (A. Daurat and R. J. Gardner, 2007 [1]). Call f : R2 → R
a ridge function if f (x) = g(⟨x, v⟩) for some univariate function g : R → R and
direction vector v ̸= 0. Four directions suffice to uniquely determine every planar
convex body by parallel X-rays, for instance v1 = (1, 0), v2 = (0, 1), v3 = (2, 1), and
v4 = (−1, 2). Is it possible to represent every planar convex body K ⊂ R2 in the form
K = {x ∈ R2 : (f1 + f2 + f3 + f4 )(x) ≥ 0},
where f1 , . . . , f4 are ridge functions in the above four directions?
Notice that U2 is closed under 90◦ rotation: (1, 0)⊥ = R(0, 1) and (2, 1)⊥ = R(−1, 2). Hence
taking ridge functions with normals in U2 and taking X-rays parallel to U2 refer to the exact
same four lines through the origin, and there is no convention ambiguity between directions and
orthogonal normals for U2 .
In this paper, we resolve Daurat–Gardner Problem 1.46 completely in the negative, establish
an infinite two-parameter generalization covering all four-direction sets of integer cross-ratio, lift
the obstructions to all dimensions d ≥ 2, and prove an exact 8-point harmonic rigidity lower
bound.

2


1.1

Summary of Main Theorems

Throughout, for (x, y) ∈ R2 , let C4 (x, y) = {(x, y), (−y, x), (−x, −y), (y, −x)} denote its orbit
under 90◦ rotation, and for R > 0 define the rotated square
SR = {(x, y) ∈ R2 : |4x + y| ≤ R and | − x + 4y| ≤ R}.

(3)

Theorem 1.1 (Disproof of Daurat–Gardner Problem 1.46). For U2 = {(1, 0), (0, 1), (2, 1),
(−1, 2)}, define the disjoint 8-element integer sets
PU2 = C4 (3, 5) ∪ C4 (4, 1)
= {(−5, 3), (−4, −1), (−3, −5), (−1, 4), (1, −4), (3, 5), (4, 1), (5, −3)},
QU2 = C4 (4, 3) ∪ C4 (5, −1)
= {(−5, 1), (−4, −3), (−3, 4), (−1, −5), (1, 5), (3, −4), (4, 3), (5, −1)}.
Then:
(a) For every v ∈ U2 , the multisets {{⟨p, v⟩ : p ∈ PU2 }} and {{⟨q, v⟩ : q ∈ QU2 }} coincide identically, with all 8 values pairwise distinct: {−5, −4, −3, −1, 1, 3, 4, 5} for v ∈ {(1, 0), (0, 1)}
and {−11, −9, −7, −2, 2, 7, 9, 11} for v ∈ {(2, 1), (−1, 2)}.
(b) Every p ∈ PU2 satisfies max(|4x + y|, | − x + 4y|) = 17, whereas every q ∈ QU2 satisfies
max(|4x + y|, | − x + 4y|) = 19.
(c) Consequently, every convex body K ⊂ R2 satisfying S17 ⊆ K ⊆ int(S19 )—in particular, the
rotated
square S18 and every convex body in the Hausdorff-open ball {K : dH (K, S18 ) <
√
P
1/ 17}—fails to be representable as {x ∈ R2 : 4i=1 gi (⟨x, vi ⟩) ≥ 0} (or with strict inequality
> 0).
(d) Furthermore, the smooth, strictly convex, real-analytic degree-8 algebraic body
K8 =


(x, y) ∈ R2 : (4x + y)8 + (−x + 4y)8 ≤ 15,500,000,000

(4)

satisfies PU2 ⊂ int(K8 ) (with maximum value 13,951,514,882) and QU2 ⊂ R2 \ K8 (with
minimum value 17,000,340,257), and hence K8 is not representable by four ridge functions
in U2 .
The separation in Theorem 1.1 yields far stronger obstructions than mere pointwise nonadditivity: it rules out arbitrary non-measurable functions, measure-zero equality, and uniqueness
among measurable sets.
Theorem 1.2 (Measure-Zero Non-Additivity and Non-Uniqueness Among Measurable Sets).
Let U = {v1 , . . . , vk } ⊂ R2 \ {0} be a finite set of direction normals, and let K ⊂ R2 be a convex
body admitting a simple finite nonempty U -switching component (P, Q) (meaning finite nonempty
disjoint subsets P, Q ⊂ R2 with |P | = |Q| ≥ 1 and {{⟨p, vi ⟩ : p ∈ P }} = {{⟨q, vi ⟩ : q ∈ Q}} as
multisets for all i = 1, . . . , k) with P ⊂ int(K) and Q ⊂ R2 \ K. Set


δ = min min dist(p, ∂K), min dist(q, K)
p∈P

q∈Q

> 0,


η = min δ, 12

min ∥a − b∥2

a,b∈P ∪Q
a̸=b


> 0.

Then:
(a) (Non-additivity up to measure zero for unrestricted functions.) There do not exist any
functions g1 , . . . , gk : R → R (measurable or non-measurable) such that the set E = {x ∈
P
R2 : ki=1 gi (⟨x, vi ⟩) ≥ 0} (or with > 0) satisfies λ2 (K△E) = 0.
3


(b) (Failure of uniqueness among measurable sets.) For every 0 < ε < η, letting B(a, ε) and
B(a, ε) denote the open and closed Euclidean disks of radius ε centered at a, the compact
regular set

 [
[
B(q, ε)
Kε′ = K \
B(p, ε) ∪
p∈P

q∈Q

satisfies λ2 (K△Kε′ ) = 2|P |πε2 > 0, yet K and Kε′ have identically equal parallel X-rays
along every line orthogonal to vi , for all i = 1, . . . , k.
Next, recall that every set of four distinct directions in R2 is GL2 (R)-equivalent (after
ordering the four lines cyclically and mapping two separating directions to (1, 0), (0, 1) and a
third to (1, 1)) to the canonical normal form
V (κ) = {(1, 0), (0, 1), (1, 1), (1, −κ)},

κ > 0,

(5)

uniquely determined up to κ ↔ 1/κ by its negative cross-ratio −κ. In particular, rescaling
x 7→ mx shows that Um = {(1, 0), (0, 1), (m, 1), (−1, m)} is GL2 (R)-equivalent to V (m2 ), so
Daurat–Gardner’s U2 corresponds to κ = 4. Our third theorem constructs an exact switching
family for every positive integer κ and every factorization κ = m1 m2 .
Theorem 1.3 (Infinite Two-Parameter Switching Family for All Integer Cross-Ratios). Let
m1 , m2 ∈ Z≥1 , set κ = m1 m2 , and let α ∈ (1, ∞) be any real number. Define β = κα, ∆2 = 2,
∆1 = 2m2 , and
x0 = κ(m2 α − 1),

x′0 = −κ(m2 α + 1),

y0 = κα + m2 ,

y0′ = κα − m2 .

Define the two 2(m1 + m2 )-point centrally symmetric sets
Pm1 ,m2 (α) =

m[
1 −1


±(x0 + j∆1 , y0 − jα∆1 )

j=0

∪
Qm1 ,m2 (α) =

m[
2 −1


±(x′0 + kβ∆2 , y0′ + k∆2 ) ,

k=0
m[
1 −1


±(x0 + (j + 1)∆1 , y0 − jα∆1 − ∆1 )

j=0

∪

m[
2 −1


±(x′0 + kβ∆2 + κ∆2 , y0′ + (k + 1)∆2 ) ,

k=0

and the centrally symmetric parallelogram
Πm1 ,m2 (α) =

(x, y) ∈ R2 : |αx + y| ≤ R1 and | − x + καy| ≤ R2 ,


where R1 = m2 (κα2 + 1) and R2 = m1 R1 = κ(κα2 + 1). Then:
(a) (Pm1 ,m2 (α), Qm1 ,m2 (α)) is an exact V (κ)-switching component of total cardinality 4(m1 +
m2 ).
(b) Let ρΠ (x, y) = max(|αx + y|/R1 , | − x + καy|/R2 ) be the Minkowski gauge of Πm1 ,m2 (α).
Then
ρΠ (p) = 1

(∀p ∈ Pm1 ,m2 (α)),

ρΠ (q) = 1 +

4

2(α − 1)
> 1
κα2 + 1

(∀q ∈ Qm1 ,m2 (α)). (6)


(c) Consequently, for every real scale τ ∈ (1, 1 + 2(α − 1)/(κα2 + 1)), the dilated parallelogram
τ Πm1 ,m2 (α)—as well as every smooth real-analytic L2r -body
K2r (α, σ) =


(x, y) ∈ R2 :

 αx + y 2r

R1

+

 −x + καy 2r

R2


≤σ

(7)

2r

with 2 < σ < 1 + 2(α−1)
—is neither V (κ)-additive (even up to measure zero for
κα2 +1
unrestricted functions) nor uniquely determined among measurable sets by its X-rays in
V (κ).
Three immediate corollaries follow from Theorem 1.3.
Corollary 1.4 (Square-Symmetry Subfamily Um and Continuum of Rotated Squares). For every
integer m ≥ 1 and every real γ > m, setting m1 = m2 = m and α = γ/m > 1 in Theorem 1.3
and rescaling (x, y) 7→ (x/m2 , y/m) yields a C4 -symmetric 8m-point simple switching component
(Pm (γ), Qm (γ)) for Um = {(1, 0), (0, 1), (m, 1), (−1, m)}, given by
Pm (γ) =

m−1
[


2γj 
2j
, γ+1−
,
m
m


2(j + 1)
2γj
, γ+1−
−2 ,
m
m

C4 γ − 1 +

j=0

Qm (γ) =

m−1
[

C4 γ − 1 +

j=0

strictly separated by every rotated square S(γ, R) = {|γx + y| ≤ R, | − x + γy| ≤ R} with
γ 2 + 1 < R < γ 2 + 1 + 2(γ − m)/m. In particular, for every rotation angle θ ∈ (0, arctan(1/m)),
squares rotated by angle θ are non-additive for Um (and non-unique among measurable sets).
Taking m = 2, γ = 4 recovers Theorem 1.1.
Corollary 1.5 (Infinite Gardner–McMullen Dichotomy). For every integer κ ≥ 4, the fourdirection set V (κ) (and in particular Um for every integer m ≥ 2) uniquely determines every
planar convex body among planar convex bodies by its parallel X-rays, yet fails both to represent
even parallelograms and smooth strictly convex algebraic bodies via sums of four ridge functions
and to uniquely determine them among measurable sets.
Corollary 1.6 (Optimal Factorization, Sharp Gap, and Quadratic Ellipse Barrier). For each
integer κ ≥ 1:
(a) The minimal switching-component cardinality attained by Theorem 1.3 over all factorizations
√
κ = m1 m2 is 4 mind|κ (d + κ/d), achieving 8 κ whenever κ = m2 is a perfect square.
(b) The normalized separation gap g(α) = 2(α−1)
is uniquely maximized on (1, ∞) at
κα2 +1
∗

α (κ) = 1 +

r

1
1+ ,
κ

1
p
gmax (κ) =
=
κ + κ(κ + 1)

r

1+

1
− 1.
κ

(8)

(c) Consequently, (1 + gmax (κ))2r = (1 + 1/κ)r . At κ = 1, this hits the exact quadratic identity
(1 + gmax (1))2 = 2: the smooth body K2r (α∗ , σ) strictly separates (P, Q) for every integer r
with (1 + 1/κ)r > 2, giving 2r0 (1) = 4 and 2r0 (4) = 8, matching the universal additivity of
degree-2 ellipses (Proposition 2.3).
Our fourth theorem lifts every planar obstruction to arbitrary Euclidean dimension d ≥ 2,
allowing a completely arbitrary function H(x3 , . . . , xd ) of the remaining d − 2 coordinates (which
subsumes arbitrarily many, even infinitely many, ridge functions in {0}2 × Rd−2 ).

5


Theorem 1.7 (Higher-Dimensional Lifting to Rd ). Let d ≥ 2, m1 , m2 ∈ Z≥1 with κ = m1 m2 ,
α > 1, and r ∈ Z≥1 with (1 + g(α))2r > 2. Choose σ ∈ 2, (1 + g(α))2r , and define the smooth,
strictly convex, real-analytic body Kd ⊂ Rd by

d

 αx + x 2r  −x + καx 2r X
1
2
1
2
+
+
x2r
≤σ .
Kd = (x1 , . . . , xd ) ∈ Rd :
j


R1
R2



j=3

Let ṽ1 , . . . , ṽ4 ∈ R2 × {0}d−2 be the embedded directions of V (κ). Then:
(a) There do not exist any four functions g1 , . . . , g4 : R → R and any function H : Rd−2 → R
(measurable or non-measurable) such that the set
E =

n

x ∈ Rd :

4
X

o

gi (⟨x, ṽi ⟩) + H(x3 , . . . , xd ) ≥ 0

i=1

(or with > 0) satisfies λd (Kd △E) = 0.
(b) For any (finite or infinite) subset W ⊂ ({0}2 × Rd−2 ) \ {0}, there exists a compact regular
set Kd′ ⊂ Rd with λd (Kd △Kd′ ) > 0 whose hyperplane projections (marginal integrals over
⟨x, w⟩ = t) coincide identically with those of Kd for every w ∈ {ṽ1 , . . . , ṽ4 } ∪ W .
Finally, we address the sharpness of switching-component cardinalities. For discrete lattice
sets, algebraic switching-polynomial decompositions of this type were systematically analyzed
by Hajdu and Tijdeman [8]; here we establish an unconditional rigidity bound over all of R2 .
For κ = 1, Theorem 1.3 with (m1 , m2 ) = (1, 1) produces an 8-point switching component
(|P | = |Q| = 4); for κ = 2 with (2, 1), a 12-point witness (|P | = |Q| = 6); and for κ = 4 (U2 )
with (2, 2), our 16-point witness (|P | = |Q| = 8). Our fifth theorem proves that 8-point simple
switching components are rigid to the harmonic cross-ratio.
Theorem 1.8 (Exact 8-Point Harmonic Rigidity). Let U = {v1 , v2 , v3 , v4 } ⊂ R2 \{0} be any four
pairwise non-parallel directions. Then U admits a simple unweighted 8-point switching component
(i.e., disjoint 4-element subsets P, Q ⊂ R2 with equal X-rays in all four directions of U ) if and only
if U has harmonic cross-ratio, i.e., U is GL2 (R)-equivalent to V (1) = {(1, 0), (0, 1), (1, 1), (1, −1)}.
Consequently, every non-harmonic four-direction set—in particular every Gardner–McMullen
convex-uniqueness set V (κ) with κ ≥ 4—requires |P | = |Q| ≥ 5 for any simple switching
component, and |P | = |Q| ≥ 6 (total cardinality ≥ 12, attained sharply at κ = 2) for any
simple switching component that is centrally symmetric about a common center (c − P = P and
c − Q = Q).
Table 1 summarizes the conceptual landscape established by Theorems 1.1–1.8 alongside the
classical positive results.
Planar convex body K ⊂ R2
Ellipses (degree 2)
U2 -aligned polygons & 45◦ /71.6◦ diamonds
Rotated squares S(γ) (γ > 2, e.g. S18 )
Degree-8 smooth strictly convex K8
Open Hausdorff neighborhood of S18

Unique among
convex bodies?

Additive for U2
(4 ridge functions)?

Unique among
measurable sets?

Yes [7]
Yes [7]
Yes [7]
Yes [7]
Yes [7]

Yes (Prop. 2.3)
Yes (Prop. 2.3)
No (Thms. 1.1–1.2)
No (Thms. 1.1–1.2)
No (Thms. 1.1–1.2)

Yes [3]
Yes [3]
No (Thm. 1.2)
No (Thm. 1.2)
No (Thm. 1.2)

Table 1: Sharp dichotomy for Daurat–Gardner’s four directions U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}:
uniqueness among convex bodies does not imply either ridge-function additivity or uniqueness
among measurable sets.

6


2

Preliminaries, Switching Obstructions, and Proof of Theorem 1.2

Definition 2.1 (Direction Normals, Ridge Functions, and Switching Components). Let U =
{v1 , . . . , vk } ⊂ Rd \ {0} be a finite set of nonzero vectors.
(i) A ridge function with normal v ∈ U is a function f : Rd → R of the form f (x) = g(⟨x, v⟩)
for some univariate function g : R → R. Thus f is constant on every affine hyperplane
{x ∈ Rd : ⟨x, v⟩ = t} orthogonal to v.
(ii) For a bounded measurable set E ⊂ Rd , its hyperplane projection (for d = 2, its parallel
X-ray along lines parallel to v ⊥ ) with respect to v ∈ U is the function
Xv E(t) = Hd−1 {x ∈ E : ⟨x, v⟩ = t} ,


t ∈ R.

(iii) A finite U -switching component is a pair (P, Q) of finite nonempty multisets of points in
Rd with |P | = |Q| such that for every v ∈ U , the projected multisets coincide:
{{⟨p, v⟩ : p ∈ P }} = {{⟨q, v⟩ : q ∈ Q}}.
Equivalently, p∈P g(⟨p, v⟩) = q∈Q g(⟨q, v⟩) for every function g : R → R and every
v ∈ U . A switching component is simple if P and Q are disjoint sets of distinct points (all
multiplicities equal to 1).
P

P

Remark 2.2 (Affine Equivariance and Self-Orthogonality of U2 ). If A ∈ GLd (R) is an invertible linear map, then ⟨Ax, (A−1 )⊤ v⟩ = ⟨x, v⟩. Therefore, a set K ⊂ Rd is representable
by ridge functions with normals U = {v1 , . . . , vk } if and only if A(K) is representable by
ridge functions with normals (A−1 )⊤ U , and (P, Q) is a U -switching component separated by
K if and only if (A(P ), A(Q)) is an (A−1 )⊤ U -switching component separated by A(K). In
R2 , the parallel X-ray along line direction w depends only on the orthogonal linear functional ⟨x, v⟩ (v ⊥ w). For U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}, the map v 7→ v ⊥ permutes
U2 (sending (1, 0) ↔ (0, 1) and (2, 1) ↔ (−1, 2)), so U2 is self-orthogonal. For general
V (κ) = {(1, 0), (0, 1), (1, 1), (1, −κ)}, rotating every vector by 90◦ maps V (κ) onto the orthogonal
line directions V (κ)⊥ = {(0, 1), (−1, 0), (−1, 1), (κ, 1)}, which share the identical cross-ratio −κ
and are therefore GL2 (R)-equivalent to V (κ).
We now give the self-contained proof of Theorem 1.2.
Proof of Theorem 1.2. (a) Suppose for contradiction that there exist functions g1 , . . . , gk : R → R
P
such that E = {x ∈ R2 : F (x) ≥ 0}, where F (x) = ki=1 gi (⟨x, vi ⟩), satisfies λ2 (K△E) = 0.
(The proof for E = {x : F (x) > 0} is identical upon reversing strict and non-strict inequalities
below.)
By definition of δ > 0, for every translation vector t ∈ B(0, δ) = {t ∈ R2 : ∥t∥2 < δ} we have
p + t ∈ int(K) ⊂ K for all p ∈ P and q + t ∈ R2 \ K for all q ∈ Q. Define the bad translation sets
Np = {t ∈ B(0, δ) : p + t ∈
/ E} ⊆ (K△E) − p

(p ∈ P ),

Mq = {t ∈ B(0, δ) : q + t ∈ E} ⊆ (K△E) − q

(q ∈ Q).

By translation invariance of Lebesgue measure, λ2 (Np ) = 0 for each p ∈ P and λ2 (Mq ) = 0 for
each q ∈ Q. Because P ∪ Q is finite, the union
Z =

[


Np ∪

p∈P

[
q∈Q

7

Mq


satisfies λ2 (Z) = 0 < πδ 2 = λ2 (B(0, δ)). Hence there exists t0 ∈ B(0, δ) \ Z (in fact, almost
every t0 ∈ B(0, δ) qualifies). For this t0 , we have p + t0 ∈ E for all p ∈ P and q + t0 ∈
/ E for all
q ∈ Q, whence
F (p + t0 ) ≥ 0 (∀p ∈ P ),
F (q + t0 ) < 0 (∀q ∈ Q).
Summing over the finite nonempty sets P and Q gives
0 ≤

X

F (p + t0 )

and

X

p∈P

F (q + t0 ) < 0.

q∈Q

On the other hand, translating a switching component preserves its projection multisets because
⟨x + t0 , vi ⟩ = ⟨x, vi ⟩ + ⟨t0 , vi ⟩. Therefore, for each i = 1, . . . , k,
X

gi (⟨p + t0 , vi ⟩) =

p∈P

X

gi (⟨q + t0 , vi ⟩),

q∈Q

and summing over i = 1, . . . , k yields p∈P F (p + t0 ) = q∈Q F (q + t0 ), contradicting 0 ≤
P
P
q∈Q F (q + t0 ) < 0. Note that no measurability assumption on g1 , . . . , gk is
p∈P F (p + t0 ) =
used anywhere in this argument (only λ2 (K△E) = 0).
P

P

(b) Fix 0 < ε < η. By the definition of η and simplicity of (P, Q), the closed disks B(p, ε) (p ∈ P )
and B(q, ε) (q ∈ Q) are pairwise disjoint, every B(p, ε) lies inside int(K), and every B(q, ε) lies
inside R2 \ K. Hence Kε′ is a compact regular set (equal to the closure of its interior) and
K△Kε′ =

[


B(p, ε) ⊔


[

p∈P

B(q, ε) ,

q∈Q

whose Lebesgue measure is λ2 (K△Kε′ ) = (|P | + |Q|)πε2 = 2|P |πε2 > 0. Moreover, away from
the measure-zero union of the circles ∂B(p, ε), the difference of indicator functions is
1Kε′ (x) − 1K (x) =

X

1B(q,ε) (x) −

q∈Q

X

1B(p,ε) (x).

p∈P

For any fixed direction normal vi ∈ U and any t ∈ R, the one-dimensional slice length of a
translated closed disk B(a, ε) along the line Lvi ,t = {x ∈ R2 : ⟨x, vi ⟩ = t} depends only on the
signed distance |t − ⟨a, vi ⟩|/∥vi ∥2 :
H1 B(a, ε) ∩ Lvi ,t


q

= φi t − ⟨a, vi ⟩ ,

φi (s) = 2 max 0, ε2 − s2 /∥vi ∥22 .


Since the boundary circles ∂B(p, ε) intersect every line in at most two points (H1 -measure zero),
integrating over Lvi ,t yields, for every t ∈ R and every i = 1, . . . , k,
Xvi Kε′ (t) − Xvi K(t) =

X


φi t − ⟨q, vi ⟩ −

q∈Q

X

φi t − ⟨p, vi ⟩ = 0,


p∈P

because {{⟨p, vi ⟩ : p ∈ P }} = {{⟨q, vi ⟩ : q ∈ Q}}.
To highlight the sharpness of our counterexamples, we record the elementary positive contrast
showing why degree-2 smooth bodies (ellipses) and direction-aligned polygons are always additive.
Proposition 2.3 (Universal Additivity of Ellipses and U -Aligned Polygons). Let U ⊂ R2 \ {0}
be any set of k ≥ 3 pairwise non-parallel directions.
(a) Every planar ellipse K = {x ∈ R2 : (x − x0 )⊤ M (x − x0 ) ≤ 1} (M ≻ 0) is U -additive, and
hence uniquely determined among all measurable sets by its X-rays in U .
(b) Every convex polygon K = ki=1 {x ∈ R2 : ai ≤ ⟨x, vi ⟩ ≤ bi } whose edge normals lie in
U , as well as every diamond {x ∈ R2 : c1 |⟨x, vi ⟩ − t1 | + c2 |⟨x, vj ⟩ − t2 | ≤ 1} (c1 , c2 > 0,
vi ∦ vj ∈ U ), is U -additive.
T

8


Proof. (a) Pick any three pairwise non-parallel directions v1 , v2 , v3 ∈ U . By an invertible linear
transformation (Remark 2.2), we may assume v1 = (1, 0), v2 = (0, 1), and v3 = (1, 1). Any
quadratic polynomial q(x, y) = ax2 + 2bxy + cy 2 + dx + ey + f decomposes identically as
q(x, y) = (a − b)x2 + dx + f


+ (c − b)y 2 + ey + b(x + y)2 ,


so K = {(x, y) : −q(x, y) ≥ 0} is a nonnegative level set of a sum of three ridge functions in
{v1 , v2 , v3 } ⊆ U .
(b) For K = ki=1 {ai ≤ ⟨x, vi ⟩ ≤ bi }, define gi (t) = 0 if t ∈ [ai , bi ] and gi (t) = −1 otherwise; then
Pk
i=1 gi (⟨x, vi ⟩) ≥ 0 ⇐⇒ x ∈ K. For the diamond {c1 |⟨x, vi ⟩ − t1 | + c2 |⟨x, vj ⟩ − t2 | ≤ 1}, take
gi (t) = 1 − c1 |t − t1 |, gj (t) = −c2 |t − t2 |, and all other gℓ ≡ 0.
T

Remark 2.4 (Chirality of U2 on Rotated Squares). For U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)},
Proposition 2.3(b) implies that squares rotated by 0◦ , arctan(1/2) ≈ 26.6◦ , 45◦ (|x| + |y| ≤ 1),
and arctan(1/2) + 45◦ = arctan(3) ≈ 71.6◦ (|2x + y| + | − x + 2y| ≤ 1) are all U2 -additive. By
contrast, U2 is chiral (invariant under C4 but not under reflections): the mirror image of the
additive 71.6◦ diamond has edge-normal angle arctan(1/3) ≈ 18.4◦ ∈ (0, arctan(1/2)), and is
therefore non-additive for U2 by Corollary 1.4 with m = 2, γ = 3.

3

Disproof of Daurat–Gardner Problem 1.46: Proof of Theorem 1.1

We now verify every assertion of Theorem 1.1 explicitly by elementary integer arithmetic. Table 2
lists all 16 integer points of PU2 and QU2 together with their projections along all four directions
of U2 and their evaluations under both the rotated-square norm max(|4x + y|, | − x + 4y|) and
the degree-8 strictly convex polynomial f8 (x, y) = (4x + y)8 + (−x + 4y)8 .
Point (x, y)

x

y

2x + y

−x + 2y

|4x + y|

| − x + 4y|

(4x + y)8 + (−x + 4y)8

Interior witness set PU2 = C4 (3, 5) ∪ C4 (4, 1) (|PU2 | = 8):
(3, 5)
3
5
11
7
17
(−5, 3)
−5
3
−7
11
17
(−3, −5)
−3 −5
−11
−7
17
(5, −3)
5 −3
7
−11
17
(4, 1)
4
1
9
−2
17
(−1, 4)
−1
4
2
9
0
(−4, −1)
−4 −1
−9
2
17
(1, −4)
1 −4
−2
−9
0

17
17
17
17
0
17
0
17

13,951,514,882
13,951,514,882
13,951,514,882
13,951,514,882
6,975,757,441
6,975,757,441
6,975,757,441
6,975,757,441

Exterior witness set QU2 = C4 (4, 3) ∪ C4 (5, −1) (|QU2 | = 8):
(4, 3)
4
3
11
2
19
(−3, 4)
−3
4
−2
11
8
(−4, −3)
−4 −3
−11
−2
19
(3, −4)
3 −4
2
−11
8
(5, −1)
5 −1
9
−7
19
(1, 5)
1
5
7
9
9
(−5, 1)
−5
1
−9
7
19
(−1, −5)
−1 −5
−7
−9
9

8
19
8
19
9
19
9
19

17,000,340,257
17,000,340,257
17,000,340,257
17,000,340,257
17,026,609,762
17,026,609,762
17,026,609,762
17,026,609,762

Table 2: Complete exact integer verification of the 16-point switching component (PU2 , QU2 )
for Daurat–Gardner’s four directions U2 . In each of the four projection columns, PU2 and QU2
realize the exact same set of 8 distinct integers.

9


Proof of Theorem 1.1. (a) Direct inspection of Table 2 confirms that PU2 and QU2 are disjoint
8-element subsets of Z2 whose projections in all four directions of U2 are identical 8-element sets
with no repeated values:
• Along v1 = (1, 0) and v2 = (0, 1): both PU2 and QU2 project bijectively onto the set {−5, −4,
−3, −1, 1, 3, 4, 5}.
• Along v3 = (2, 1) and v4 = (−1, 2): both PU2 and QU2 project bijectively onto the set {−11,
−9, −7, −2, 2, 7, 9, 11}.
(The four exact matchings are also shown geometrically in Figure 1(b).)
(b) By C4 -invariance of the functional Φ(x, y) = max(|4x + y|, | − x + 4y|), it suffices to evaluate
Φ on the four orbit generators:
Φ(3, 5) = max(17, 17) = 17,

Φ(4, 1) = max(17, 0) = 17,

Φ(4, 3) = max(19, 8) = 19,

Φ(5, −1) = max(19, 9) = 19.

(c) Let K ⊂ R2 be any convex body with S17 ⊆ K ⊆ int(S19 ). Then PU2 ⊂ S17 ⊆ K and
P
P
QU2 ⊂ ∂S19 ⊂ R2 \ K. If K = {x : 4i=1 gi (⟨x, vi ⟩) ≥ 0}, summing F (x) = 4i=1 gi (⟨x, vi ⟩) over
PU2 and QU2 gives the immediate contradiction
0 ≤

X

F (p) =

p∈PU2

X

F (q) < 0,

q∈QU2

√
√
and analogously for > 0. For S18 , write u1 = (4, 1)/ 17 and u2 = (−1, 4)/ 17 (an orthonormal
basis of R2 ). The support function of SR is hSR (u) = √R17 (|⟨u, u1 ⟩| + |⟨u, u2 ⟩|). Since |⟨u, u1 ⟩| +
√
√
|⟨u, u2 ⟩| ≥ ∥u∥2 = 1 for every u ∈ S 1 , we have hS17 (u) + 1/ 17 ≤ hS18 (u) ≤ hS19 (u) − 1/ 17 on
S 1√
. Hence any convex body K with Hausdorff distance dH (K, S18 ) = supu∈S 1 |hK (u)−hS18 (u)| <
1/ 17 satisfies hS17 (u) < hK (u) < hS19 (u) on S 1 , which implies S17 ⊂ int(K) and K ⊂ int(S19 )
(in particular PU2 ⊂ int(K) and QU2 ⊂ R2 \ K).√Thus Theorem 1.2 applies to every convex body
in this Hausdorff ball; for K = S18 itself, δ = 1/ 17 > 1/10 (since 17/100 < 1) and the minimum
pairwise distance among the 16 points of PU2 ∪ QU2 is 2, so any disk radius 0 < ε ≤ 1/10 is
explicit in Theorem 1.2(b).
(d) Let f8 (x, y) = (4x + y)8 + (−x + 4y)8 . The map (x, y) 7→ (4x + y, −x + 4y) is a nonsingular
linear isomorphism of R2 , and s 7→ s8 is strictly convex and coercive on R. For any distinct
w1 =
̸ w2 ∈ R2 and t ∈ (0, 1), at least one linear coordinate differs, whence f8 (tw1 + (1 − t)w2 ) <
tf8 (w1 ) + (1 − t)f8 (w2 ). Therefore K8 = {f8 ≤ 15,500,000,000} is a smooth, real-analytic, strictly
convex body. By Table 2,
max f8 (p) = 2 · 178 = 13,951,514,882 < 15,500,000,000,

p∈PU2

min f8 (q) = 198 + 88 = 17,000,340,257 > 15,500,000,000.

q∈QU2

Hence PU2 ⊂ int(K8 ) and QU2 ⊂ R2 \ K8 , so Theorem 1.2 proves that K8 is neither U2 -additive
(even up to measure zero for arbitrary functions) nor uniquely determined among measurable
sets by its X-rays in U2 .
Remark 3.1 (Degree-6 Boundary on the 16-Point Witness). On the specific witness (PU2 , QU2 ),
degree 8 is sharp among L2r -balls (4x + y)2r + (−x + 4y)2r ≤ σ: at 2r = 6, we have maxPU2 =
2 · 176 = 48,275,138 > 47,308,025 = 196 + 86 = minQU2 , missing separation by less than 2.05%.

10


(a) Exact 16-Point Integer Witness for U2 (S18 & K8)

(b) Exact 4-Regular Bipartite X-Ray Matching (8 Distinct Lines/Dir)
6

6
(1,5)
(3,5)

(-3,4)

4

4

(-1,4)

(4,3)
(-5,3)

2

2
(-5,1)

Rotated square S18

(4,1)

Outer shell ∂S19

y

y

Degree-8 body K8

0

0

P ⊂ int(K) (|P| = 8)
Q ⊂ K c (|Q| = 8)

(-4,-1)

(5,-1)

−2

−2
(5,-3)

(-4,-3)
(1,-4)

−4

−4

(3,-4)

x = const (v1 = (1, 0))

(-3,-5)

y = const (v2 = (0, 1))
2x + y = const (v3 = (2, 1))

(-1,-5)

−6
−6

−4

−2

−6
0

2

4

6

−x + 2y = const (v4 = (−1, 2))

−6

−4

−2

0

x

2

4

6

x

Figure 1: (a) The exact 16-point integer switching component (PU2 , QU2 ) for Daurat–Gardner’s
four directions U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}, strictly separated by both the rotated square
S18 (solid navy) and the smooth strictly convex degree-8 algebraic body K8 (dashed green).
Translucent ε-disks around each point illustrate the non-uniqueness construction Kε′ of Theorem 1.2(b). (b) The exact 4-regular bipartite X-ray matching between PU2 and QU2 , realizing 8
distinct parallel lines in each direction of U2 .

4

Infinite Two-Parameter Family: Proof of Theorem 1.3 and
Corollaries

We now prove Theorem 1.3 for arbitrary positive integers m1 , m2 ≥ 1 (κ = m1 m2 ) and arbitrary
real α > 1.
(1)

Proof of Theorem 1.3. Write E1 = {pj
(1)

where pj

(2)

: 0 ≤ j ≤ m1 − 1} and E2 = {pk : 0 ≤ k ≤ m2 − 1},

= (x0 + j∆1 , y0 − jα∆1 ),
(1)


(0 ≤ j ≤ m1 − 1),

qk = x′0 + kβ∆2 + κ∆2 , y0′ + (k + 1)∆2

(0 ≤ k ≤ m2 − 1),

qj

= x0 + (j + 1)∆1 , y0 − jα∆1 − ∆1

(2)

pk = (x′0 + kβ∆2 , y0′ + k∆2 ), and
(2)


with β = κα, ∆2 = 2, and ∆1 = 2m2 . Thus Pm1 ,m2 (α) = E1 ∪ (−E1 ) ∪ E2 ∪ (−E2 ), and notice
that m1 ∆1 = 2m1 m2 = 2κ = κ∆2 and m2 ∆2 = 2m2 = ∆1 .
Part (a): Exact four-direction X-ray identities. We verify that the multisets {{⟨p, v⟩ : p ∈
Pm1 ,m2 (α)}} and {{⟨q, v⟩ : q ∈ Qm1 ,m2 (α)}} coincide for every v ∈ V (κ) = {(1, 0), (0, 1), (1, 1),
(1, −κ)}.
Direction v3 = (1, 1):
(1)

(1)

• On E1 (and symmetrically −E1 ): for every 0 ≤ j ≤ m1 − 1, qj − pj

= (∆1 , −∆1 ) ⊥ (1, 1),

(1)
(1)
so ⟨qj , v3 ⟩ = ⟨pj , v3 ⟩ pointwise.

• On E2 ∪ (−E2 ): for every 0 ≤ k ≤ m2 − 1, set k ′ = m2 − 1 − k ∈ {0, . . . , m2 − 1}. Then
(2)

(2)

⟨pk , v3 ⟩ + ⟨qk′ , v3 ⟩ = 2x′0 + 2y0′ + (m2 − 1)(β + 1)∆2 + (κ + 1)∆2
= (−2κm2 α − 2κ) + (2κα − 2m2 ) + 2(m2 − 1)(κα + 1) + 2(κ + 1) = 0.
11


(2)

(2)

(2)

(2)

Hence ⟨pk , v3 ⟩ = ⟨−qm2 −1−k , v3 ⟩ and ⟨−pk , v3 ⟩ = ⟨qm2 −1−k , v3 ⟩, establishing an exact
bijection on E2 ∪ (−E2 ).
Direction v4 = (1, −κ):
(2)

(2)

• On E2 (and symmetrically −E2 ): for every 0 ≤ k ≤ m2 − 1, qk − pk = (κ∆2 , ∆2 ) ⊥ (1, −κ),
(2)
(2)
so ⟨qk , v4 ⟩ = ⟨pk , v4 ⟩ pointwise.
• On E1 ∪ (−E1 ): for every 0 ≤ j ≤ m1 − 1, set j ′ = m1 − 1 − j ∈ {0, . . . , m1 − 1}. Then
(1)

(1)

⟨pj , v4 ⟩ + ⟨qj ′ , v4 ⟩ = 2x0 − 2κy0 + (m1 − 1)(1 + κα)∆1 + (1 + κ)∆1
= 2κ(m2 α − 1) − 2κ(κα + m2 )
+ 2m2 (m1 − 1)(1 + κα) + 2m2 (1 + κ) = 0,
since 2m2 m1 (1 + κα) = 2κ + 2κ2 α and −2m2 (1 + κα) + 2m2 (1 + κ) = 2κm2 (1 − α). Thus
(1)
(1)
(1)
(1)
⟨pj , v4 ⟩ = ⟨−qm1 −1−j , v4 ⟩ and ⟨−pj , v4 ⟩ = ⟨qm1 −1−j , v4 ⟩.
Direction v1 = (1, 0) (x-coordinate):
(1)

(1)

• On E1 : x(qj ) = x0 + (j + 1)∆1 = x(pj+1 ) for 0 ≤ j ≤ m1 − 2, telescoping all interior terms
(1)

(1)

and leaving the unpaired +x(p0 ) = x0 in P and +x(qm1 −1 ) = x0 + m1 ∆1 = κm2 α + κ = −x′0
in Q. Together with −E1 , the net unmatched x-multiset from E1 ∪ (−E1 ) is {±x0 } − {±x′0 }.
• On E2 : for every 1 ≤ k ≤ m2 − 1,
(2)

(2)

x(pk ) + x(qm2 −k ) = 2x′0 + m2 β∆2 + κ∆2 = −2κ(m2 α + 1) + 2κm2 α + 2κ = 0,
(2)

(2)

(2)

(2)

so x(pk ) = x(−qm2 −k ) and x(−pk ) = x(qm2 −k ) for all 1 ≤ k ≤ m2 − 1. The only
(2)

(2)

unmatched terms on E2 are k = 0: +x(p0 ) = x′0 in P and +x(q0 ) = x′0 + κ∆2 =
−κm2 α + κ = −x0 in Q. Together with −E2 , the net unmatched x-multiset from E2 ∪ (−E2 )
is {+x′0 , +(−x′0 )} − {+(−x0 ), +x0 }, which cancels the net E1 ∪ (−E1 ) remainder identically.
Direction v2 = (0, 1) (y-coordinate):
(2)

(2)

• On E2 : y(qk ) = y0′ + (k + 1)∆2 = y(pk+1 ) for 0 ≤ k ≤ m2 − 2, telescoping and leaving
(2)

(2)

+y(p0 ) = y0′ in P and +y(qm2 −1 ) = y0′ + m2 ∆2 = κα + m2 = y0 in Q. Together with −E2 ,
the net y-remainder is {±y0′ } − {±y0 }.
• On E1 : for every 1 ≤ j ≤ m1 − 1,
(1)

(1)

y(pj ) + y(qm1 −j ) = 2y0 − m1 α∆1 − ∆1 = 2(κα + m2 ) − 2κα − 2m2 = 0,
(1)

(1)

leaving only j = 0: +y(p0 ) = y0 in P and +y(q0 ) = y0 − ∆1 = κα − m2 = y0′ in Q.
Together with −E1 , the net y-remainder is {±y0 } − {±y0′ }, cancelling E2 ∪ (−E2 ) identically.
Part (b): Exact Minkowski gauge values. Let L1 (x, y) = αx + y and L2 (x, y) = −x + καy.
Direct substitution gives
(1)

L1 (pj ) = αx0 + y0 = ακ(m2 α − 1) + (κα + m2 ) = m2 (κα2 + 1) = R1 ,
(1)

L2 (pj ) = −x0 + καy0 − j∆1 (1 + κα2 ) = R2 − 2jR1 ,
(2)

L2 (pk ) = −x′0 + καy0′ = κ(m2 α + 1) + κα(κα − m2 ) = κ(κα2 + 1) = R2 ,
(2)

L1 (pk ) = αx′0 + y0′ + k∆2 (κα2 + 1) = −R1 + 2k(κα2 + 1).
12


(1)

Because R2 = m1 R1 > 0, for 0 ≤ j ≤ m1 − 1 we have −R2 < R2 − 2(m1 − 1)R1 ≤ L2 (pj ) ≤ R2 ,
(2)

and for 0 ≤ k ≤ m2 − 1 we have −R1 ≤ L1 (pk ) ≤ R1 − 2(κα2 + 1) < R1 . Thus the four
sets E1 , −E1 , E2 , −E2 lie on four pairwise disjoint half-open edges of ∂Πm1 ,m2 (α) (each edge
containing strictly monotone distinct values of its complementary linear form), so all 2(m1 + m2 )
points of Pm1 ,m2 (α) are pairwise distinct and satisfy ρΠ (p) = max(|L1 (p)|/R1 , |L2 (p)|/R2 ) = 1.
For Qm1 ,m2 (α), we compute:
2(α − 1) 
,
κα2 + 1

2(α − 1) 
(2)
(2)
L2 (qk ) = L2 (pk ) + κ∆2 (α − 1) = R2 + 2κ(α − 1) = R2 1 +
.
κα2 + 1
(1)


(1)

L1 (qj ) = L1 (pj ) + ∆1 (α − 1) = R1 + 2m2 (α − 1) = R1 1 +

Moreover, the complementary coordinates remain strictly inside (−R2 , R2 ) and (−R1 , R1 ) for
every α > 1:
(1)

(1)

L2 (qj ) = L2 (pj ) − 2m2 (1 + κα)
∈ −R2 + 2κm2 α(α − 1), R2 − 2m2 (1 + κα) ⊂ (−R2 , R2 ),


(2)


(2)

L1 (qk ) = L1 (pk ) + 2(1 + κα)
∈ −R1 + 2(1 + κα), R1 − 2κα(α − 1) ⊂ (−R1 , R1 ).


Hence the four blocks of Qm1 ,m2 (α) lie on four pairwise disjoint open edges of the dilated
boundary ∂((1 + g(α))Πm1 ,m2 (α)), so (Pm1 ,m2 (α), Qm1 ,m2 (α)) is a simple switching component
> 1 identically on all of Qm1 ,m2 (α).
with ρΠ (q) = 1 + 2(α−1)
κα2 +1
Part (c): Separation by parallelograms and smooth L2r -bodies. For τ ∈ (1, 1 +
g(α)), we immediately have Pm1 ,m2 (α) ⊂ int(τ Πm1 ,m2 (α)) and Qm1 ,m2 (α) ⊂ R2 \ τ Πm1 ,m2 (α).
For the smooth, strictly convex, real-analytic body K2r (α, σ) of (7), every p ∈ Pm1 ,m2 (α)
satisfies (L1 (p)/R1 )2r + (L2 (p)/R2 )2r ≤ 12r + 12r = 2 < σ, while every q ∈ Qm1 ,m2 (α) satisfies
(L1 (q)/R1 )2r + (L2 (q)/R2 )2r ≥ (1 + g(α))2r > σ. Applying Theorem 1.2 completes the proof.
Proof of Corollary 1.4. Set m1 = m2 = m (so κ = m2 ) and α = γ/m > 1 in Theorem 1.3.
Divide the first coordinate by m2 and the second by m: specifically, apply the invertible
map T (x, y) = (x/m2 , y/m) to the points of Pm,m (γ/m) and Qm,m (γ/m). Since T ⊤ (1, 0) =
(1/m2 , 0), T ⊤ (0, 1) = (0, 1/m), T ⊤ (m, 1) = (1/m, 1/m) ∝ (1, 1), and T ⊤ (−1, m) = (−1/m2 , 1) ∝
(1, −m2 ), Remark 2.2 guarantees that (T (Pm,m ), T (Qm,m )) is a Um -switching component. Direct
(1)
(2)
computation gives T (pj ) = (γ − 1 + 2j/m, γ + 1 − 2γj/m), T (pj ) = (−(γ + 1) + 2γj/m, γ −
(1)

(1)

(1)

1 + 2j/m) = R90 (T (pj )) (where R90 (u, v) = (−v, u)), T (qj ) = T (pj ) + (2/m, −2), and
(2)

(1)

T (qj ) = R90 (T (qj )). Under T , the parallelogram inequalities |αx + y| ≤ R1 and | − x +
καy| ≤ R2 become |γX + Y | ≤ γ 2 + 1 and | − X + γY | ≤ γ 2 + 1, with Qm (γ) lying at
max(|γX + Y |, | − X + γY |) = γ 2 + 1 + 2(γ − m)/m. As γ ranges over (m, ∞), the edge-normal
angle θ = arctan(1/γ) sweeps the entire open interval (0, arctan(1/m)).
Proof of Corollary 1.5. By the Gardner–McMullen theorem [7] and the classification of rational
cross-ratios of four directions of a regular polygon due to Gardner and Gritzmann [6] (building
on Conway and Jones’s theorem on vanishing sums of roots of unity [2]; see also [5]), four
directions in R2 whose slopes in cyclic order have rational cross-ratio λ > 1 uniquely determine
all planar convex bodies by their X-rays if and only if λ ∈
/ {4/3, 3/2, 2, 3, 4}. For V (κ) =
{(1, 0), (0, 1), (1, 1), (1, −κ)} (κ > 0), ordering the slopes −κ < 0 < 1 < ∞ yields the ordered
cross-ratio
(1 − (−κ))(∞ − 0)
= 1 + κ.
λ =
(1 − 0)(∞ − (−κ))
13


Hence 1 + κ ∈ {4/3, 3/2, 2, 3, 4} occurs among positive integers κ if and only if κ ∈ {1, 2, 3}
(realized respectively by the regular square for κ = 1 and the regular hexagon for κ ∈ {2, 3}).
For every integer κ ≥ 4, we have 1 + κ ≥ 5 ∈
/ {4/3, 3/2, 2, 3, 4}, so V (κ) uniquely determines
all planar convex bodies among planar convex bodies. Combining this with Theorem 1.3 and
Theorem 1.2 yields the dichotomy.
Proof of Corollary 1.6. (a) follows immediately from |Pm1 ,m2 | + |Qm1 ,m2 | = 4(m1 + m2 ) and
√
√
√
AM–GM: m1 + m2 ≥ 2 m1 m2 = 2 κ, with equality when m1 = m2 = κ.
(b) Differentiating g(α) = 2(α − 1)/(κα2 + 1) gives
2 −κα2 + 2κα + 1
g (α) =
.
(κα2 + 1)2


′

The quadratic −κα2 + 2κα + 1 has a unique root α∗ (κ) = 1 + 1 + 1/κ on (1, ∞),p
with g ′ (α) > 0
∗
′
∗
∗
2
∗
on (1, α )pand g (α) < 0 on (α , ∞). Since κ(α ) + 1 = 2κα + 2 = 2κ + 2 + 2 κ(κ + 1) and
α∗ − 1 = (κ + 1)/κ, simplifying and rationalizing the denominator yields
p

1
2 (κ + 1)/κ
p
p
 =
=
gmax (κ) =
2 κ + 1 + κ(κ + 1)
κ + κ(κ + 1)
p

r

1+

1
− 1.
κ

(c) From (8) we have 1 + gmax (κ) = 1 + 1/κ, so (1 + gmax (κ))2r = (1 + 1/κ)r . At κ = 1,
this hits the exact quadratic barrier (1 + gmax (1))2 = 2. In general, 2 < (1 + gmax (κ))2r holds
if and only if (1 + 1/κ)r > 2, giving r0 (1) = 2 (degree 4) and r0 (4) = 4 (degree 8, since
(5/4)3 = 125/64 < 2 < 625/256 = (5/4)4 ). Table 3 tabulates the optimal parameters for
1 ≤ κ ≤ 12, and Figure 2 displays both the κ = 6 parallelogram witness and the (gmax (κ), 2r0 (κ))
landscape.
p

κ Opt. (m1 , m2 ) |P | + |Q| Gardner–McMullen?
1
2
3
4
5
6
7
8
9
10
11
12

(1, 1)
(2, 1)
(3, 1)
(2, 2)
(5, 1)
(3, 2)
(7, 1)
(4, 2)
(3, 3)
(5, 2)
(11, 1)
(4, 3)

8
12
16
16
24
20
32
24
24
28
48
28

No (4-gon)
No (6-gon)
No (6-gon)
Yes (U2 )
Yes
Yes
Yes
Yes
Yes (U3 )
Yes
Yes
Yes

α∗ (κ)
gmax (κ) Min deg 2r0
√
√
1p
+ 2 ≈ 2.4142
2 − 1 ≈ 0.41421
4
1 + 3/2
≈
2.2247
0.22474
4
√
1 +√2/ 3 ≈ 2.1547
0.15470
6
0.11803
8
1 + 5/2 ≈ 2.1180
2.0954
0.09545
8
2.0801
0.08012
10
2.0690
0.06904
12
2.0607
0.06066
12
2.0541
0.05409
14
2.0488
0.04881
16
2.0445
0.04447
16
2.0408
0.04083
18

Table 3: Exact optimal switching cardinality 4(m1 + m2 ), Gardner–McMullen convex-uniqueness
status, optimal slope parameter α∗ (κ), maximum separation gap gmax (κ), and minimal smooth
L2r -degree 2r0 (κ) for κ = 1, . . . , 12. Daurat–Gardner’s U2 (κ = 4) is highlighted in bold.

5

Higher-Dimensional Lifting: Proof of Theorem 1.7

Proof of Theorem 1.7. Let (P, Q) = (Pm1 ,m2 (α), Qm1 ,m2 (α)) ⊂ R2 be the switching component
from Theorem 1.3, and embed it into the coordinate 2-plane R2 × {0}d−2 ⊂ Rd :
Pe = {(p, 0) ∈ R2 × Rd−2 : p ∈ P },

e = {(q, 0) ∈ R2 × Rd−2 : q ∈ Q}.
Q

14


Shift (κΔ2, Δ2) ⟂ (1, − 6)

Shift (Δ1, − Δ1) ⟂ (1, 1)

y

Π3, 2(2) (ρΠ = 1)

Dilated shell (ρΠ = 27/25)
P3, 2(2) (10 pts)
Q3, 2(2) (10 pts)

0

−5
−10

20

Quadratic barrier: (1 + gmax (1))2 = 2

0.4

10
5

(b) Sharp Separation Gap & Smooth Degree vs. κ

Regular-polygon κ ∈ {1, 2, 3}
Gardner-McMullen uniqueness (κ ≥ 4)
Max separation gap gmax (κ)
Daurat-Gardner U2 (κ = 4)
Min smooth degree 2r0(κ)

0.3

18

Minimum algebraic degree 2r0(κ)

15

(a) Parallelogram Family V(6): (m1, m2) = (3, 2), α = 2, 20 pts

Optimal normalized gap gmax (κ)

20

16
14

U2: deg 2r0 = 8

12
10

0.2

8
6
0.1

4

−15

2

−40

−30

−20

−10

0

x

10

20

30

0.0

40

1

2

3

4

5

6

7

8

9

Cross-ratio parameter κ = m1m2

10

11

12

Figure 2: (a) The C2 -symmetric parallelogram switching component (P3,2 (2), Q3,2 (2)) for V (6)
(20 points, uniform Minkowski gauge ratio 27/25), showing the directional shifts along E1 and
E2 . (b) Optimal separation gap gmax (κ) (solid blue) and minimal smooth algebraic degree 2r0 (κ)
(dashed red) across κ = 1, . . . , 12, illustrating the exact quadratic barrier (1 + gmax (1))2 = 2, the
three regular-polygon cross-ratios κ ∈ {1, 2, 3}, and the infinite Gardner–McMullen uniqueness
regime κ ≥ 4.
By Theorem 1.3(c), every p̃ = (p, 0) ∈ Pe satisfies
 αp + p 2r
1
2

R1

+

 −p + καp 2r
1
2

R2

+ 0 ≤ 2 < σ,

e satisfies
so Pe ⊂ int(Kd ), whereas every q̃ = (q, 0) ∈ Q
 αq + q 2r
1
2

R1

+

 −q + καq 2r
1
2

R2

+ 0 ≥ (1 + g(α))2r > σ,

e ⊂ Rd \ Kd . Because Kd is a sublevel set of a smooth strictly convex coercive real-analytic
so Q
function on Rd , Kd is a smooth strictly convex real-analytic body in Rd , and there exists δ > 0
e
such that Bd (p̃, δ) ⊂ int(Kd ) for all p̃ ∈ Pe and Bd (q̃, δ) ⊂ Rd \ Kd for all q̃ ∈ Q.

(a) Suppose for contradiction that E = {x ∈ Rd : F (x) ≥ 0} with F (x) = 4i=1 gi (⟨x, ṽi ⟩) +
H(x3 , . . . , xd ) satisfies λd (Kd △E) = 0. Repeating the translation-averaging argument of Theorem 1.2(a) on Bd (0, δ) ⊂ Rd , the finite union of measure-zero sets {t ∈ Bd (0, δ) : p̃ + t ∈
/ E}
e
e
(p̃ ∈ P ) and {t ∈ Bd (0, δ) : q̃ + t ∈ E} (q̃ ∈ Q) has d-dimensional Lebesgue measure zero. Hence
there exists t0 = (t′ , t′′ ) ∈ Bd (0, δ) ⊂ R2 × Rd−2 such that F (p̃ + t0 ) ≥ 0 for all p̃ ∈ Pe and
e For every p̃ ∈ Pe and q̃ ∈ Q,
e the last d − 2 coordinates of p̃ + t0 and
F (q̃ + t0 ) < 0 for all q̃ ∈ Q.
′′
e
e
q̃ + t0 are identically equal to t . Since |P | = |Q|, the H-contributions cancel identically:
P

X

′′
e
H(t′′ ) = |Pe |H(t′′ ) = |Q|H(t
) =

e
p̃∈P

X

H(t′′ ),

e
q̃∈Q

and the four ridge sums cancel because (P + t′ , Q + t′ ) is a V (κ)-switching component. Hence
P
P
0 ≤ p̃∈Pe F (p̃ + t0 ) = q̃∈Qe F (q̃ + t0 ) < 0, a contradiction. The > 0 case is identical.
(b) Let 0 < ε < min δ, 12 mina̸=b∈Pe∪Qe ∥a − b∥2 , and set


Kd′ =


Kd \

[


Bd (p̃, ε) ∪

e
p̃∈P

[
e
q̃∈Q

15

B d (q̃, ε).


Then λd (Kd △Kd′ ) = 2|Pe |ωd εd > 0 (where ωd = λd (B d (0, 1))). For any w ∈ {ṽ1 , . . . , ṽ4 } ∪ W and
any t ∈ R, the (d−1)-dimensional measure of B d (a, ε)∩{x : ⟨x, w⟩ = t} depends only on t−⟨a, w⟩.
For w = ṽi (i ∈ {1, 2, 3, 4}), the multisets {{⟨p̃, ṽi ⟩}} and {{⟨q̃, ṽi ⟩}} coincide by Theorem 1.3(a);
e satisfies ⟨p̃, w⟩ = 0 = ⟨q̃, w⟩,
for any w ∈ W ⊂ ({0}2 × Rd−2 ) \ {0}, every p̃ ∈ Pe and every q̃ ∈ Q
′
e
e
so the multisets coincide trivially because |P | = |Q|. Thus Xw Kd (t) = Xw Kd (t) identically for
all t ∈ R and all w ∈ {ṽ1 , . . . , ṽ4 } ∪ W .

6

Exact 8-Point Harmonic Rigidity: Proof of Theorem 1.8

Proof of Theorem 1.8. If U has harmonic cross-ratio, then by Remark 2.2 we may assume
U = V (1), and Theorem 1.3 with m1 = m2 = 1 (and any α > 1, e.g. α = 2) explicitly produces
a simple 8-point switching component (|P | = |Q| = 4, P ∩ Q = ∅).
Conversely, suppose U = {v1 , v2 , v3 , v4 } admits a simple unweighted 8-point switching
component (P, Q) with |P | = |Q| = 4 and P ∩ Q = ∅. By Remark 2.2, we may assume
U = V (κ) = {(1, 0), (0, 1), (1, 1), (1, −κ)} for some κ ∈ R \ {0, −1} (allowing negative κ ̸= −1
covers all permutations of the four directions simultaneously; harmonic cross-ratios correspond
precisely to the orbit κ ∈ {1, −1/2, −2}).
Step 1: Reduction to 4 × 4 Latin squares. Fix any direction va ∈ U . The affine lines
orthogonal to va intersecting P ∪ Q partition P and Q into blocks of equal sizes n1 ≥ n2 ≥
P
· · · ≥ ns ≥ 1 with sr=1 nr = 4. Let L be a line orthogonal to va containing m = n1 points of P
and m points of Q. Because all 2m points on L are pairwise distinct, for every other direction
vb ∈ U \ {va } (which is not parallel to va ), the 2m values {⟨x, vb ⟩ : x ∈ (P ∪ Q) ∩ L} are pairwise
distinct. Consequently, in direction vb , none of the m points of P ∩ L can be paired with any
point of Q ∩ L; every point of P ∩ L must lie on a vb -line with at least one point of Q \ L.
• If m ≥ 3, then |P ∩ L| = m > 4 − m = |Q \ L|, which is impossible because the m points of
P ∩ L have m distinct vb -projections and therefore require at least m distinct points in Q \ L.
This eliminates partitions (4) and (3, 1).
• If m = 2, pick any point p0 ∈ P ∩ L. For each of the three remaining directions vb ∈ U \ {va },
p0 must share a vb -line with some point q (b) ∈ Q \ L. Since p0 ∈
/ Q, the vector p0 − q (b) =
̸ 0
can be orthogonal to at most one direction in U ; hence the three points {q (b) : vb ∈ U \ {va }}
must be pairwise distinct elements of Q \ L. This is impossible because |Q \ L| = 4 − 2 = 2 < 3.
This eliminates partitions (2, 2) and (2, 1, 1).
Therefore, in every direction va ∈ U , the partition must be (1, 1, 1, 1): every line contains
at most one point of P and one point of Q. Labeling P = {p0 , p1 , p2 , p3 }, Q = {q0 , q1 , q2 , q3 },
and U = {v0 , v1 , v2 , v3 }, each direction va defines a bijection (perfect matching) Ma ⊂ P × Q.
Because distinct points pi =
̸ qj determine a unique line, the four matchings M0 , M1 , M2 , M3
are pairwise edge-disjoint and therefore partition all 16 edges of K4,4 . Encoding the index
a ∈ {0, 1, 2, 3} of the unique direction linking pi to qj in entry (i, j) yields a 4 × 4 Latin square
L ∈ {0, 1, 2, 3}4×4 .
Step 2: Complete algebraic classification of both 4 × 4 isotopy classes. It is a classical
elementary fact that every 4 × 4 Latin square is isotopic (i.e., equivalent up to permuting rows
P , columns Q, and symbols U ) to one of precisely two Cayley tables: the Klein four-group
Z2 × Z2 or the cyclic group Z4 . Permuting the four directions of U merely applies a GL2 (R)transformation that moves the normal form V (κ) within the six-element cross-ratio orbit of U ,
keeping κ ∈ R \ {0, −1} and preserving harmonicity (κ ∈ {1, −1/2, −2}). Thus, after translating
so that p0 = (0, 0), relabeling P , Q, and U , and applying a GL2 (R)-normalization (Remark 2.2),
we may assume that v0 = (1, 0), v1 = (0, 1), v2 = (1, 1), v3 = (1, −κ) with κ ∈ R \ {0, −1}, and
that L is one of the two Cayley tables below.
16


Case 1: L is the Cayley table of Z2 × Z2 . The rows of L are (0, 1, 2, 3), (1, 0, 3, 2), (2, 3, 0, 1),
(3, 2, 1, 0). Using the v0 = (1, 0) and v1 = (0, 1) matchings with p0 = (0, 0) yields q0 = (0, b0 ),
q1 = (a1 , 0), p1 = (a1 , b0 ), p2 = (a2 , b2 ), q2 = (a2 , b3 ), q3 = (a3 , b2 ), p3 = (a3 , b3 ). The four
v2 = (1, 1) equations give
a2 + b3 = 0,

a3 + b2 = a1 + b0 ,

a2 + b2 = b0 ,

a3 + b3 = a1 ,

a2 − κb2 = a1 ,

a3 − κb3 = −κb0 .

and the four v3 = (1, −κ) equations give
a3 − κb2 = 0,

a2 − κb3 = a1 − κb0 ,

From a2 + b3 = 0 and a2 − κb3 = a1 − κb0 we get (1 + κ)a2 = a1 − κb0 ; from a3 − κb2 = 0 and
a3 + b2 = a1 + b0 we get (1 + κ)b2 = a1 + b0 . Adding via a2 + b2 = b0 gives
(1 + κ)b0 = (1 + κ)(a2 + b2 ) = 2a1 + (1 − κ)b0 =⇒ a1 = κb0 .
Hence (1 + κ)a2 = 0 and (1 + κ)b2 = (1 + κ)b0 , so substituting into (1 + κ)(a2 − κb2 ) = (1 + κ)a1
yields −κ(1 + κ)b0 = κ(1 + κ)b0 , i.e., 2κ(1 + κ)b0 = 0. Since κ ∈
/ {0, −1}, this forces b0 = 0 and
hence all 14 coordinates vanish, contradicting P ∩ Q = ∅.
Case 2: L is the Cayley table of Z4 . The rows of L are (0, 1, 2, 3), (1, 2, 3, 0), (2, 3, 0, 1),
(3, 0, 1, 2). With p0 = (0, 0) and pi = (ai , bi ) (i = 1, 2, 3), the v0 = (1, 0) and v1 = (0, 1) matchings
fix q0 = (0, b1 ), q1 = (a3 , 0), q2 = (a2 , b3 ), and q3 = (a1 , b2 ). The v2 = (1, 1) matching (p0 , q2 ),
(p1 , q1 ), (p2 , q0 ), (p3 , q3 ) gives
b3 = −a2 ,

a3 = a1 + b1 ,

b2 = b1 − a2

(the fourth equation a3 + b3 = a1 + b2 is then an identity). The first v3 = (1, −κ) equation
⟨p0 − q3 , v3 ⟩ = 0 gives a1 = κb2 = κ(b1 − a2 ), whence a3 = (κ + 1)b1 − κa2 . Substituting into
the remaining two v3 -equations ⟨p1 − q2 , v3 ⟩ = 0 and ⟨p3 − q0 , v3 ⟩ = 0 gives
0 = (a1 − κb1 ) − (a2 − κb3 ) = −κa2 − (1 + κ)a2 = −(2κ + 1)a2 ,
0 = (a3 − κb3 ) − (−κb1 ) = (κ + 1)b1 + κb1 = (2κ + 1)b1 .
If 2κ + 1 ̸= 0, then a2 = b1 = 0, forcing a1 = a3 = b2 = b3 = 0 and collapsing all 8 points to (0, 0),
a contradiction. Therefore 2κ + 1 = 0, i.e., κ = −1/2, which lies in the harmonic cross-ratio orbit
{−1/2, −2, 1}. Thus U has harmonic cross-ratio. (As an independent computational cross-check,
verify_zero_float.py in Section 7 also verifies symbolically over Q[κ] across all 4 × 24 = 96
reduced 4 × 4 Latin-square linear systems that the exact set of non-degenerate rank-deficiency
roots is {−2, −1/2, 1}.)
Finally, for any non-harmonic four-direction set, |P | = |Q| ≤ 3 is impossible (any p ∈ P
requires 4 distinct partners in Q across the 4 directions, forcing |Q| ≥ 4), and |P | = |Q| = 4 is
excluded above, so |P | = |Q| ≥ 5. If (P, Q) is centrally symmetric about a common center c
(c − P = P and c − Q = Q), then since P ∩ Q = ∅, at most one of P, Q can contain c; the fixed
point c would make |P | and |Q| have opposite parity, contradicting |P | = |Q|. Hence c ∈
/ P ∪ Q,
so |P | = |Q| is even, forcing |P | = |Q| ≥ 6 and |P | + |Q| ≥ 12.

7

Computational Certification, Lean 4 Formalization, and Open
Problems

7.1

Exact-Q Python Certification and Pure-Init Lean 4.36.0 Formalization

To ensure zero arithmetic or algebraic gaps, every quantitative theorem in this paper has been
independently verified at two formal layers:
17


(1) AST-Pure Zero-Float Exact-Q Python Verifier.
The scripts verify_zero_float.py and test_verify.py are audited via Python’s ast
module to forbid all floating-point literals, float constructors, and numerical libraries (numpy,
scipy, math). Using exact int, fractions.Fraction, and exact SymPy polynomials over
Q[α] and Q[κ], the suite certifies:
• Theorem 1.1: exact 16-point coordinates, pairwise distinctness, exact 4-direction bijections,
max(|4x + y|, | − x + 4y|) = 17 vs. 19, exact margin 17/100 < 1, minimum squared spacing
4, and degree-8 separation 13,951,514,882 < 15,500,000,000 < 17,000,340,257 (plus failure
at degrees 2, 4, 6).
• Theorem 1.3 and Corollaries 1.4, 1.6: exact symbolic Q[α] identities for all 25 pairs
1 ≤ m1 , m2 ≤ 5; 400 exact-Q instances across 1 ≤ m1 , m2 ≤ 10 and α ∈ {3/2, 2, 7/3, 5/2};
40 exact-Q instances of Um (1 ≤ m ≤ 20); and exact symbolic proof of gmax (κ) and
(1 + gmax (1))2 = 2.
• Theorem 1.7: exact Rd lifting for d ∈ {3, 4, 5}.
• Theorem 1.8: exact symbolic rank and determinant-root computation across all 4×24 = 96
reduced 4 × 4 Latin-square linear systems over Q[κ], certifying the exact non-degenerate
root set {−2, −1/2, 1}.
• Five adversarial red controls verifying that perturbing any single point breaks the U2
X-ray match, α = 1 collapses the separation gap, α = 1/2 breaks exterior separation,
degree 6 fails on (PU2 , QU2 ), and κ = 4 has full rank 14 across all 96 Latin-square systems
(pytest -q -W error: 11/11 passed).
(2) Pure-Init Lean 4.36.0 Formalization.
The file DauratGardnerDisproof.lean compiles cleanly under strict warning-as-error checking
(-DwarningAsError = true), with zero external libraries (no Mathlib), zero sorry, zero
Classical.choice, and zero Lean.ofReduceBool. Working over an abstract linearly ordered
abelian group OrderedAddCommGroup G (subsuming (R, +, ≤)) on integer and homogeneous rational lattice coordinates (which implies pointwise non-additivity on R2 and Rd by restriction
of arbitrary functions gi : R → R), the file formally proves:
• Pointwise non-additivity in Theorem 1.1 for both S18 and K8 , for both ≥ 0 and > 0,
against arbitrary unrestricted functions g1 , . . . , g4 : Z → G:
u2_square_not_ge_additive,
u2_degree8_not_ge_additive,

u2_square_not_gt_additive,
u2_degree8_not_gt_additive.

• Pointwise non-additivity of the exact closed parallelograms Πm1 ,m2 (a/b) in Theorem 1.3,
universally quantified over all m1 , m2 ∈ N with m1 , m2 ≥ 1 and all rational slope
parameters α = a/b > 1 (a > b > 0 in homogeneous integer form), proved constructively
by induction on m1 and m2 :
v_kappa_parallelogram_not_ge_additive,

v_kappa_parallelogram_not_gt_additive.

• Pointwise (≥ 0) higher-dimensional lifting in Theorem 1.7, universally quantified over
arbitrary auxiliary spaces Aux and arbitrary functions H : Aux → G, together with the
concrete lifting of K8 to Z2 × Zn for all n ∈ N:
higher_dim_lifting_not_ge_additive,

u2_higher_dim_degree8_not_ge_additive.

All eight main theorems depend solely on the kernel axioms [propext, Quot.sound].
The measure-theoretic arguments (Theorem 1.2, measure-zero lifting, and non-uniqueness
sets Kε′ , Kd′ ), the Gardner–McMullen dichotomy (Corollary 1.5), calculus optimization
(Corollary 1.6), and 8-point rigidity (Theorem 1.8) are proved analytically in Sections 2–6
and cross-checked in Python.
18


7.2

Open Problems

Our results immediately raise three natural open questions at the frontier of geometric tomography:
Open Problem 7.1 (Non-Integer and Irrational Cross-Ratios). Does every four-direction set
V (κ) with
√ non-integer rational cross-ratio (such as κ = 3/2) or irrational cross-ratio (such
as κ = 2) admit a planar convex body K ⊂ R2 that is not V (κ)-additive (or not uniquely
determined among measurable sets by its X-rays in V (κ))?
Open Problem 7.2 (Five or More Directions in R2 ). For every integer k ≥ 5, does there exist
a k-direction set U ⊂ S 1 (or does every finite set U ⊂ S 1 of k directions have this property?)
and a planar convex body K ⊂ R2 admitting a convexly separated U -switching component (and
hence failing both U -additivity and measurable-set uniqueness)?
Open Problem 7.3 (Sharp Algebraic Degree and Sharp Switching Cardinality for U2 ). For
Daurat–Gardner’s four-direction set U2 = {(1, 0), (0, 1), (2, 1), (−1, 2)}:
(a) Every degree-2 convex body (ellipse) is U2 -additive (Proposition 2.3), whereas the degree-8
body K8 is not (Theorem 1.1). Is every degree-4 or degree-6 strictly convex algebraic body
U2 -additive, or does non-additivity already occur at degree 4?
(b) By Theorem 1.8, any simple U2 -switching component has cardinality ≥ 10 (≥ 12 if centrally
symmetric), and Theorem 1.1 achieves cardinality 16 with convex separation. Is 16 the
exact minimum support size of a convexly separated U2 -switching component?

References
[1] American Institute of Mathematics, AIM Problem Lists: Fourier Analytic Methods in
Convex Geometry, Problem 1.46 (A. Daurat and R. J. Gardner), 2007, https://aimpl.
org/fourierconvex/1/.
[2] J. H. Conway and A. J. Jones, Trigonometric Diophantine equations (On vanishing sums
of roots of unity), Acta Arithmetica 30 (1976), 229–240.
[3] P. C. Fishburn, J. C. Lagarias, J. A. Reeds, and L. A. Shepp, Sets uniquely determined by
projections on axes I. Continuous case, SIAM Journal on Applied Mathematics 50 (1990),
288–306.
[4] P. C. Fishburn, J. C. Lagarias, J. A. Reeds, and L. A. Shepp, Sets uniquely determined by
projections on axes II. Discrete case, Discrete Mathematics 91 (1991), 149–159.
[5] R. J. Gardner, Geometric Tomography, 2nd ed., Encyclopedia of Mathematics and its
Applications, vol. 58, Cambridge University Press, Cambridge, 2006.
[6] R. J. Gardner and P. Gritzmann, Discrete tomography: determination of finite sets by
X-rays, Transactions of the American Mathematical Society 349 (1997), 2271–2295.
[7] R. J. Gardner and P. McMullen, On Hammer’s X-ray problem, Journal of the London
Mathematical Society (2) 21 (1980), 171–175.
[8] L. Hajdu and R. Tijdeman, Algebraic aspects of discrete tomography, Journal für die reine
und angewandte Mathematik 534 (2001), 119–128.
[9] P. C. Hammer, Problem 2, in: V. Klee (ed.), Convexity, Proceedings of Symposia in Pure
Mathematics, vol. 7, American Mathematical Society, Providence, RI, 1963, pp. 498–499.
19


[10] J. H. B. Kemperman, Sets of uniqueness and systems of inequalities having a unique solution,
in: Spatial Statistics and Imaging, IMS Lecture Notes–Monograph Series, vol. 20, Institute
of Mathematical Statistics, Hayward, CA, 1991, pp. 145–164.
[11] A. Kuba and A. Volčič, Characterisation of measurable plane sets which are reconstructable
from their two projections, Inverse Problems 4 (1988), 513–527.

20
