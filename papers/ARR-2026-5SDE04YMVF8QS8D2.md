# A sharp multidegree criterion for the reflection inequality on the tridisk

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/](https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/ARR-2026-5SDE04YMVF8QS8D2-v1.pdf](https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/ARR-2026-5SDE04YMVF8QS8D2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5SDE04YMVF8QS8D2` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave163v2
- **AIRR-RATING-1.4 Screening:** 7.85/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265sde04ymvf8qs8d2.v1](https://n2t.net/ark:/77985/a1arr20265sde04ymvf8qs8d2.v1)

## How to Cite

> Lluis Eriksson (2026). A sharp multidegree criterion for the reflection inequality on the tridisk. AIRR.SCIENCE, ARR-2026-5SDE04YMVF8QS8D2 (v1). https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/

```bibtex
@article{arr_2026_5sde04ymvf8qs8d2,
  author  = {Lluis Eriksson},
  title   = {{A sharp multidegree criterion for the reflection inequality on the tridisk}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5SDE04YMVF8QS8D2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5SDE04YMVF8QS8D2/},
}
```

## Abstract

6pt sea 8pt For which multidegrees does scalar stability force the reflection inequality for commuting contractions? Up to permutation, the least multidegree admitting a counterexample is (2,2,1). Two integer matrices specify such a polynomial. Its reflection increases a squared norm by exactly 262964 in dimension eighteen. Multiplication of the reflected quotient by z or by w restores contractivity. At the same multidegree the least power of z needed for contractivity can be any positive integer. We give explicit integer examples for powers one and two. Even when all three variables are available, the minimum total degree of a restoring monomial is unbounded.

## Full Text

AIRR.SCIENCE · ARR-2026-5SDE04YMVF8QS8D2 v1 [Mathematics] 18 Dec 2026

FUNCTION THEORY

/

OPERATOR INEQUALITIES

A sharp multidegree criterion for the
reflection inequality on the tridisk
Lluis Eriksson
For which multidegrees does scalar stability force the reflection inequality for commuting
contractions? Up to permutation, the least multidegree admitting a counterexample is
(2, 2, 1). Two integer matrices specify such a polynomial. Its reflection increases a squared
norm by exactly 262964 in dimension eighteen. Multiplication of the reflected quotient by
z or by w restores contractivity. At the same multidegree the least power of z needed for
contractivity can be any positive integer. We give explicit integer examples for powers
one and two. Even when all three variables are available, the minimum total degree of a
restoring monomial is unbounded.

1 The degree boundary
Write Z = (z, w, u) and call p stable if it has no zero on the closed unit tridisk. For the
multidegree d of p, let p♯ (Z) = Z d p(1/Z), interpreted polynomially. Knese’s AIM Problem
9.4 [1] asks when
p(T )p(T )∗ ⪰ p♯ (T )p♯ (T )∗
(1)
for every commuting triple T of strict contractions on a finite dimensional complex Hilbert
space. Equivalently f = p♯ /p is contractive there, by congruence with p(T )−1 . Invertibility
follows by simultaneous triangularization.
Theorem 1. Arrange the entries of d as d1 ≥ d2 ≥ d3 . Then (1) holds for all stable
polynomials of multidegree d if and only if d3 = 0 or d2 ≤ 1. In every other multidegree
there are stable counterexamples with integer coefficients. Both assertions are invariant
under permutation of the variables.
Write v(z) = (1, z, z 2 )t and define A = v(z)t A0 v(w) and B = v(z)t B0 v(w), where
(

)

15 2 3
(
)
(
A0 = ( 2 4 2 )
),
3 2 −1

(

)

−1 2 −5
(
)
(
B0 = ( 2 4 2 )
).
−5 2 −1

Our counterexample is p = 20A + 19uB. Sections 2 to 4 prove failure directly. Section 5
gives a finite test for individual polynomials. Sections 6 and 7 complete the classification
using the positive results of Andô and Knese. Sections 8 to 11 determine how large a power
can be required. Section 12 compares the example with the degree (3, 3, 3) construction of
[6, 7]. Section 13 gives an integer example with least power two.


Lluis Eriksson

The reflection inequality on the tridisk

2 From the Motzkin polynomial to a stable denominator
Use z = (1 + ix)/(1 − ix), w = (1 + iy)/(1 − iy) and D = (1 − ix)2 (1 − iy)2 . Write s = x + y
and t = xy. The key identity is a product of two different polynomials. Set
P = 1 − 2t + is(t − 1),

Q = (1 + t)2 − s2 + is(t − 1).

Then
ℜ(P Q) = (1 − 2t)(1 + t)2 + s2 t2
= 1 + x4 y 2 + x2 y 4 − 3x2 y 2 = M (x, y).
This is Motzkin’s polynomial [13]. It is nonnegative by the arithmetic and geometric mean
inequality. Its only zeros have x2 = y 2 = 1. To find the product, first factor M at s = 0.
Subtracting s2 in Q leaves s2 (t2 + 1 − 2t) to be supplied by a common imaginary part.
The transform. Expanding the coefficient matrices gives
DA = 16(P + Q),

DB = 16(P − Q) = 16β,

β = (x − y)2 − x2 y 2 .

Thus for real ρ the trigonometric polynomial Wρ = |A|2 − ρ2 |B|2 satisfies
|D|2 Wρ = 256{4M + (1 − ρ2 )β 2 }.

(2)

For 0 ≤ ρ < 1 this is strictly positive in the chart, since β equals −1 or 3 at the four zeros.
At z = −1 divide by (1 + x2 )2 and let |x| tend to infinity. The expression in braces after
division tends to
4y 2 + (1 − ρ2 )(1 − y 2 )2 .
It is positive and its leading coefficient of degree four is positive. Division by (1 + y 2 )2
therefore also handles the corner. Symmetry covers w = −1.
The interior. In particular A never vanishes on T2 . The slice A(z, 1) = 4(z 2 + 2z + 5)
has both roots outside the closed disk. As w moves around T, the argument principle
keeps the number of roots in D equal to zero. This proves nonvanishing for |z| ≤ 1, |w| = 1.
Now vary z over the closed disk and count the roots in w, starting at z = 1. Symmetry
gives the same conclusion. By the maximum principle |ρB/A| < 1 throughout the closed
bidisk. Hence A + ρuB is stable, including at ρ = 19/20.

2


Lluis Eriksson

The reflection inequality on the tridisk

3 Three concrete matrices
Give the eighteen monomials z i wj uk in the degree box (2, 2, 1) the order (k, i, j), increasing
lexicographically from zero. Let Sz , Sw , Su multiply by a variable and discard terms outside
the box. They commute, and their respective third, third and second powers vanish.
The inner product. Use the Gram matrix
G = 600000I + diag(5 − i − j − k) + (H ⊕ 09 ).

(3)

The (ij, i′ j ′ ) entry of H is the entry with indices |i − i′ |, |j − j ′ | of
(

)

450 −60
90
(
)
(−60 −90 −180) .
(
)
90 −180 370
Here and below matrix indices for coefficients start at zero. To see H ⪰ 0, define a real
functional L on bidegrees up to (4, 4) by setting moments with any odd exponent to zero
and
(
)
2
4
20
(
)2
(
)
2L(x2i y 2j )
=(
4 2 1)
(
).
i,j=0
20 1 20
For a real polynomial γ1 + γ2 x2 + γ3 y 2 + γ4 x2 y 2 + x(γ5 + γ6 y 2 ) + y(γ7 + γ8 x2 ) + γ9 xy
denoted by Ψ, expanding gives
8L(Ψ2 ) = 8(γ1 + 2γ2 + 2γ3 + γ4 )2 + 3(4γ2 − 2γ3 − γ4 )2
+ 9(2γ3 − γ4 )2 + 60γ42 + 4(2γ5 + γ6 )2 + 4(2γ7 + γ8 )2 + 8γ92 .
Apply this to real and imaginary parts, extending L complex linearly. For h = v(z)t Λv(w)
the quadratic form on the nine entries of Λ given by 10L(|Dh|2 ) is precisely H. Indeed
′
′
|D|2 z i wj z̄ i w̄j is polynomial in the chart and its moment depends only on the two absolute
differences. Evaluation at the nine differences gives the displayed array.
The obstruction. We have 2L(M ) = −2 and 2L(β 2 ) = 68. Thus the moment of
1600M + 39β 2 is −274. By (2), the contribution of H to the squared norm of p less that
of p♯ is 10 · 256(−274) = −701440, since H is invariant under reversal. The large identity
term cancels, leaving room to enforce strict contraction.

3


Lluis Eriksson

The reflection inequality on the tridisk

4 Checking the violation
For each of the shifts S we prove
G − S ∗ GS ⪰

1
I,
5

(4)

where the star in this formula is ordinary conjugate transpose in coefficient coordinates.
Thus the operators are strict contractions in the metric G. For Su the diagonal loss is at
least one, and the extra term contributes H ⊕ 0. For Sz the upper plane k = 1 also has
diagonal loss at least one. On k = 0 separate i < 2 from i = 2 and write
(

H00 H01
H=
t
H01
H11

)

in sizes six and three. Translation invariance cancels H00 in the loss. Discarding the
nonnegative last three height terms, the loss dominates
(

)

I6
H01
.
t
H01 600000I3 + H11

After subtracting I/5 the Schur complement of the first block, multiplied by twenty, is
t
20(600000I3 + H11 ) − 4I3 − 25H01
H01

(

)

6471496 1798800 −3215700
(
)
(
= ( 1798800 9691496 1798800 )
).
−3215700 1798800 6471496
The diagonal exceeds the sum of absolute values of the other entries in its row by 1456996,
6093896, 1456996, respectively. This proves (4). Transposing both coefficient planes
exchanges z and w and preserves G.
A single vector. With e the constant monomial, direct evaluation gives the following
squared norms. The vectors are the coefficients of p and their reversal.
Contribution
Euclidean before scaling
Height
Moment
Full metric

p(S)e

p♯ (S)e

140724
571048
30720000

140724
132572
31421440

84465691048

84465954012

Consequently f (S) expands p(S)e. This violates (1), since an operator and its adjoint have
equal norm. Conjugation of the three shifts by G1/2 gives ordinary matrices on Euclidean
space.

4


Lluis Eriksson

The reflection inequality on the tridisk

5 A finite test using the degree box
We give the separation argument behind the choice of metric. It also supplies necessity
in the multiplier calculation below. The sum of squares criterion is classical [3, 9]. We
give a proof that keeps track of the dimension of a rejecting tuple, in the spirit of Knese’s
nilpotent tests [12].
Proposition 2. Fix d bounding the multidegree of p and reflect at d, even if it exceeds the
actual degree. For stable p, condition (1) holds if and only if
|p(Z)|2 − |p♯ (Z)|2 =

3
X

(1 − |Zj |2 )∥Fj (Z)∥2

(5)

j=1

as polynomials in Z, Z̄, with vector polynomials Fj of degree at most d − ej componentwise.
Q
Omit a term if dj = 0. Failure is witnessed on the j (dj + 1) monomials of the box by the
truncated shifts with a positive definite Gram matrix.
α

Proof. Replace Z Z β by (T α )∗ T β in (5). Each square contributes h(T )∗ (I −Tj∗ Tj )h(T ) ⪰ 0.
Hence p♯ (T )p(T )−1 is contractive, giving (1).
Identify Hermitian forms in the monomials with their coefficient matrices. The right
sides of (5) form a closed convex cone. Indeed integrating over |Zj | = 1/2 against product
Haar probability bounds the trace of each positive Gram matrix of squares by a fixed
multiple of this integral. This follows by orthogonality and the positive lower bound on
4−|α| in the box. Bounded traces give convergent subsequences.
If the left side lies outside the cone, strict separation gives a Hermitian form K on
coefficient vectors. Write K[h] for its value on h. The separating functional acts on |h|2
by K[h], with
K[p] < K[p♯ ],

K[h] ≥ K[Zj h] (deg h ≤ d − ej ).

Such a representation follows by polarization. Add to K a small positive multiple of
P
diag(|d| − |α|), with |d| = dj , preserving the first inequality and making each shift loss
positive definite off its last face, on the subspace supported in αj < dj .

5


Lluis Eriksson

The reflection inequality on the tridisk

Finally add λI. Reflection preserves Euclidean coefficient norm. Each shift loss gains
exactly λI on its last face and zero elsewhere. By the Schur complement, for sufficiently
large λ all three losses and the metric itself are positive definite. Acting on the constant
monomial now witnesses failure, as in Section 4.

6 A test on the two dimensional torus
Call a quotient admissible when it is contractive on all commuting strict matrix triples.
P
For a Laurent polynomial W on T2 write W ∈ Σl,m if W = |Ej |2 there with Ej analytic
polynomials of bidegree at most (l, m). Each such cone is closed by integrating at radius
one to bound Gram traces.
Lemma 3. Let p = a(z, w) + ub(z, w) be stable. Reflect at (l, m, 1) bounding its degree.
Then p♯ /p is admissible exactly when |a|2 − |b|2 ∈ Σl,m .
Proof. Necessity follows from Proposition 2 by setting |z| = |w| = 1 and u = 0. For
sufficiency we spell out Knese’s construction [10, Section 4]. Write c# for reflection at
(l, m), acting entrywise on vectors. Then p♯ = b# + ua# . With E the column of the
squares’ factors, we have
(E # )t E = aa# − bb#
by equality on the torus. The matrix
(

b#

V =

1(
(
a E

)

(E # )t
)
E(E # )t − a(a# + b)I )
a + b#

is holomorphic near the closed bidisk. Indeed a is zero free there and |b# /a| < 1 by the
maximum principle. Direct substitution yields
( )

(

)

a
b#
V
=
,
0
E

( )

(

)

b
a#
V
=
.
E
0

On the torus these two actions preserve the Gram matrix since ∥E∥2 = |a|2 − |b|2 > 0.
On their input orthogonal complement the lower block acts by −(a# + b)/(a + b# ), of
modulus one, with zero top component. The output complement is the same. Hence V is
unitary there.

6


Lluis Eriksson

The reflection inequality on the tridisk

Andô’s commuting unitary dilation theorem [2] makes V (Tz , Tw ) contractive by compression,
using polynomial approximation entrywise. Apply it to the column (p(T )h, Tu E(Tz , Tw )h)t .
Commutativity and the two identities above give the output (p♯ (T )h, E(Tz , Tw )h)t .
Comparing norms and using contractivity of Tu proves the assertion.

7 Which degrees force the inequality?
Proof of Theorem 1. Permuting variables simply permutes the tuple in (1), so take the
degrees in decreasing order. For d3 = 0 apply Andô directly to the scalar quotient, which
has modulus one on the torus. If d2 = d3 = 1, the torus difference of Lemma 3 has the
form h0 (z) + wh1 (z) + w̄h1 (z). Positivity gives h0 > 2|h1 |. Thus
(

)

h0 /2 h1
h1 h0 /2

has a matrix Fejér Riesz factorization Θ∗ Θ with Θ of degree at most d1 [5]. Applying Θ
to (1, w)t supplies the required squares. This is the stable case of [10, Theorem 2.5].
For d ≥ (2, 2, 1) coordinatewise, multiply the example by
3
Y

0

(1 + τ Zj )dj −dj ,

d0 = (2, 2, 1),

0 < τ < 1.

j=1

The quotient acquires one factor (Zj + τ )/(1 + τ Zj ) per increment. At the fixed shifts these
converge to the identity as τ tends to one. Strict failure persists for rational τ sufficiently
close to one. Clearing denominators finishes the proof.
One power suffices for the displayed example. Write Cl,m for the cone of sums
of real polynomial squares with factors of bidegree at most (l, m). Membership of W in
Σl,m is equivalent under our chart to membership in Cl,m of the polynomial obtained by
multiplying the symbol by (1 + x2 )l (1 + y 2 )m . Indeed clearing denominators maps the
analytic polynomial space bijectively to complex polynomials in that box, by injectivity
and dimension. Split real and imaginary parts. On real Laurent symbols of frequencies
bounded by (l, m) the map is injective and both spaces have dimension (2l + 1)(2m + 1).
Thus Cl,m is closed since Σl,m is closed. For zf , reflection at (3, 2, 1) introduces 1 + x2 .
The identity
(1 + x2 )M = (1 − x2 y 2 )2 + x2 (1 − y 2 )2 + x2 (x2 − 1)2 y 2
and (2) give membership, since (1 + x2 )β 2 is also a sum of squares. Lemma 3 applies.
Symmetry gives wf as well.

7


Lluis Eriksson

The reflection inequality on the tridisk

8 Prescribing the least power
The multiplier in Section 7 might suggest a degree bound for all stable polynomials
of degree (2, 2, 1). The following theorem rules this out. It also distinguishes a fixed
coordinate from a free choice of monomial.
Theorem 4. For every positive integer N there exists a stable polynomial of degree (2, 2, 1)
whose quotient g has these properties.
1. The least r ≥ 0 such that z r g is admissible is exactly N . The same holds for w.
2. The minimum total degree of a monomial µ = z i wj uk such that µg is admissible is
greater than N/24000000 and at most N .
Both assertions hold on a nonempty open set of real coefficients and admit integer examples.
The second assertion also holds for the family below at ρ = 19/20.
For general N we obtain integer coefficients by approximation in Section 11. Sections 4
and 7 verify the integer example of Section 1 for N = 1. Proposition 6 gives an explicit
integer example for N = 2.
Changing scale. For 0 < δ ≤ 1 let σ = (1 − δ)/(1 + δ) and ϕ(Z) = (Z − σ)/(1 − σZ)
in one variable. Write pρ = A + ρuB. Compose pρ with ϕ in all three variables, clearing
denominators by
(1 − σz)2 (1 − σw)2 (1 − σu).
Call the resulting polynomial pρ,δ . For 0 ≤ ρ < 1 it is stable. Reflection at (2, 2, 1)
commutes with this substitution after clearing, since it exchanges Z − σ and 1 − σZ. Thus
the quotient with that reflection is gρ,δ = fρ ◦ (ϕ, ϕ, ϕ), where fρ = p♯ρ /pρ at the same box.
For 0 < ρ < 1 the degree is exact. Indeed if σ > 0, loss of degree in any coordinate requires
pρ to vanish identically on the slice of that coordinate at −1/σ. For z, w the slice with the
other variable set to 1 and u = 0 excludes this. For u, A, B are linearly independent. At
σ = 0 use ρ > 0.
Tracking the permitted squares. On the two dimensional torus the new symbol is
(1 − σ 2 )|1 − σz|4 |1 − σw|4 Wρ (ϕ(z), ϕ(w)).
Indeed its two coefficients before the common factor are A − σρB and ρB − σA, evaluated
at the transformed points. Set z = (1 + iδx)/(1 − iδx) and likewise for w, y. Then
ϕ(z) = (1 + ix)/(1 − ix).

8


Lluis Eriksson

The reflection inequality on the tridisk

Since 1 − σz = (1 − σ)(1 − ix)/(1 − iδx), Lemma 3 and (2) show that z r gρ,δ is admissible
exactly when
(1 + δ 2 x2 )r {4M + (1 − ρ2 )β 2 }
(6)
lies in Cr+2,2 . We first solve this polynomial test at ρ = 1. No stability at that endpoint is
required.

9 A sharp bound for weighted Motzkin polynomials
Lemma 5. Let Ω(x) = rj=1 (1 + δj2 x2 ), where δj > 0. If ΩM is a sum of real squares with
factors in the box (r + 2, 2), then
Q

r
X

arctan δj ≥ π/4.

j=1

At equality such a representation always exists.
Proof. Suppose first that equality holds. Put C =
Thus |C|2 = Ω and ℑ(C 2 ) = Ω sin θ. We obtain

Q

j (1+iδj x) and θ(x) = 2

P

j arctan(δj x).

ΩM = |C − ixCy 2 |2 + y 2 R(x),
R(x) = Ω(x)(x4 − 3x2 ) + 2xℑ(C 2 ).
The even polynomial R is nonnegative. For x > 0 this amounts to
sin θ(x) ≥ (3x − x3 )/2.
For 0 ≤ x ≤ 2 the right side is sin(3 arcsin(x/2)). The angle θ is increasing and concave
there, while 3 arcsin(x/2) is increasing and convex. Both start at zero and pass through
π/2 at one. Thus θ lies above the other angle up to one and below it thereafter, by
comparing their chords with the line πx/2. Sine is increasing on the first range of angles
and decreasing from π/2 to 3π/2 on the second. Beyond two the right side is at most −1.
Factoring real roots with even multiplicity and pairing conjugate roots writes R as a
squared modulus of degree at most r + 2. Splitting into real and imaginary parts gives the
desired squares.

9


Lluis Eriksson

The reflection inequality on the tridisk

For necessity suppose ΩM = ∥U0 + yU1 + y 2 U2 ∥2 with real polynomial vectors U0 , U1 , U2
in x. Comparing the constant and fourth coefficients in y gives
∥U0 ∥2 = Ω,

∥U2 ∥2 = x2 Ω.

Consequently deg U0 ≤ r, U2 = xU3 and deg U3 ≤ r. Define F = −U0t U3 /Ω. Cauchy
Schwarz gives |F | ≤ 1. The second coefficient yields
Ω(x)(x4 − 3x2 ) = ∥U1 ∥2 − 2xΩ(x)F (x).
Hence F (1) = 1 and F (−1) = −1. Replacing F by its odd part preserves these two values
and the bound.
For r = 0 the two values are impossible. Otherwise suppose θ(1) < π/2 and take
sin θ(1) < λ < 1. On the positive axis θ is strictly increasing from zero to the limit rπ. At
the r points where it equals (2j + 1)π/2 for 0 ≤ j < r the difference
sin θ(x) − λF (x)
alternates strictly in sign, starting positive. It is negative at one, before the first of those
points. Thus there are at least r positive zeros. Oddness gives at least 2r + 1 zeros
in all. Yet multiplying by Ω gives a nonzero polynomial of degree at most 2r, since
Ω sin θ = ℑ(C 2 ) and ΩF is the odd part of −U0t U3 . This is a contradiction.
Back to strict stability. Take δ = δN = tan(π/(4N )). At r = N the equality case of
Lemma 5 applies. The term with β 2 in (6) adds squares within the same box by binomial
expansion for every 0 ≤ ρ < 1. At r = N − 1 the sum of angles is strictly below π/4,
so (6) lies outside CN +1,2 at ρ = 1. The coefficients of (6) are continuous in ρ and CN +1,2
is closed by Section 7. Hence (6) stays outside CN +1,2 for all ρ sufficiently close to one.
Smaller exponents cannot work, since multiplying an admissible quotient by z preserves
admissibility. Symmetry gives the other coordinate. This proves the first assertion of
Theorem 4.

10


Lluis Eriksson

The reflection inequality on the tridisk

10 Allowing all three coordinates
We give a quantitative obstruction that applies even to powers of the linear coordinate.
Return to the fixed triple S in Section 3 with norm given by (3). The entries of Section 4
show
∥f19/20 (S)∥ > 1 + 10−6 ,
∥f1 (S)∥ > 1 + 10−6 .
For the second assertion, p1 (S) is invertible by its nonzero constant term. For clarity, at
ρ = 1 replace 19 by 20 on the high plane of the integer example. The numerator and
denominator of the squared vector ratio become
∥(20p♯1 )(S)e∥2
86434958400
.
=
2
∥(20p1 )(S)e∥
86431297600
By continuity the same strict norm bound holds throughout some interval just below one.
Intersect this interval with the one from Section 9 for each N .
Moving the test matrices. Use Tj = (Sj + σI)(I + σSj )−1 with σ = (1 − δN )/(1 + δN ).
These commute and are strict contractions, since
(I + σSj )∗ (I + σSj ) − (Sj + σI)∗ (Sj + σI) = (1 − σ 2 )(I − Sj∗ Sj )
with adjoints now taken in the given Hilbert space. As Sj3 = 0, the inverse has norm at
most three. Hence
∥I − Tj ∥ ≤ 6(1 − σ) ≤ 12δN ≤ 12/N,
the last step by convexity of tangent on [0, π/4]. For any monomial µ of total degree k,
telescoping gives ∥I − µ(T )∥ ≤ 12k/N . Since gρ,δN (T ) = fρ (S), we get
∥µ(T )gρ,δN (T )∥ ≥ (1 − 12k/N )∥fρ (S)∥.
For k ≤ N/24000000 we have 12k/N ≤ 5 · 10−7 and the right side exceeds one, since
(1 − 5 · 10−7 )(1 + 10−6 ) > 1. Together with the upper bound N this proves the bounds in
Theorem 4.
The constant 24000000 comes from two estimates. The factor 12 combines ∥I − Sj ∥ ≤ 2,
the inverse bound 3 and 1 − σ ≤ 2δN . We allow a loss of only half the norm margin 10−6 ,
giving the factor 2 · 106 . Already the squared ratio in Section 4 exceeds 1 + 3 · 10−6 . The
estimate gives linear growth without optimizing the constant.

11


Lluis Eriksson

The reflection inequality on the tridisk

11 Why integer examples persist
We prove the openness claim of Theorem 4. Start with the near endpoint choice from
Section 10. Although δN can be irrational, an interior argument will allow perturbations
of the polynomial itself.
A strictly positive Gram matrix.
Put v0 = (1, y 2 , xy, x2 , x2 y 2 )t and v1 =
(y, x, xy 2 , x2 y)t . Then
10|P + Q|2 = v0t Γ0 v0 + v1t Γ1 v1 ,
where
(

)

40 −6 −6 −6 −16
(
)
( −6 10 −6 0
0 )
(
)
)
Γ0 = (
( −6 −6 16 −6
),
4
(
)
( −6
)
0
−6
10
0
(
)
−16 0
4
0
10

(

)

12
6 −14 −11
(
)
( 6
12 −11 −14)
).
(
Γ1 = (
16 )
(−14 −11 20
)
−11 −14 16
20

This identity follows by multiplying out, using |P + Q|2 = 4M + β 2 . The leading principal
minors are respectively
(40, 364, 3592, 11440, 5600),

(12, 108, 204, 345).

Both blocks are positive definite. For 0 < ρ < 1 the expression (6) with r = N is the sum
of
2 2 N
4ρ2 ΩM and (1 − ρ2 )Ω|P + Q|2 ,
Ω = (1 + δN
x) .
The first has the squares of Lemma 5. The second has a positive definite Gram matrix on
the full box. Indeed it is a positive combination of the two blocks together, shifted by xj
on the factor side for every 0 ≤ j ≤ N . Their monomials cover the box. A nonzero vector
restricts nontrivially to at least one of these subspaces.
Openness. The map from symmetric matrices to polynomials obtained by taking the
Gram form is onto the doubled box, since every monomial there splits into two from the
original box. A linear right inverse therefore lifts small changes while preserving positive
definiteness. The chart at the chosen fixed δN depends continuously on the coefficients. So
admissibility at N persists by Lemma 3, separately for z and w by the symmetry of the
starting polynomial. Stability and exact degree are open here as well. Each required failure
has a fixed strict witness and there are only finitely many failures to retain. Rational
approximation and clearing denominators finish the proof.

12


Lluis Eriksson

The reflection inequality on the tridisk

12 Relation to earlier work
A stable p is an Agler denominator if p♯ /p belongs to the Schur Agler class. This is
equivalent to our matrix test by Proposition 2. Indeed (5) works on arbitrary Hilbert
spaces and 1/p has a convergent power series on a larger polydisk. The polynomial criterion
is due to Cole and Wermer [3] and Knese [9].
The example in the MTNS proceedings. Knese [11, p. 23, reference 28] credits
Grinshpan, Kaliuzhnyi Verbovetskyi and Woerdeman with an example of a rational inner
function whose Agler norm exceeds one and drops to one after multiplication by a monomial.
The denominator can be read off directly from [7, p. 1835, Example 2.1 and proof of
Theorem 2.3]. Write
h = 15 (z 2 + w2 + u2 − 2zw − 2wu − 2uz),

q = 1 + rzwu h♯ ,

where h♯ reflects the Kaijser Varopoulos polynomial h at (2, 2, 2). This is the same q as in
[6, Example 5.1]. Each exponent α of h contributes (3, 3, 3) − α to q. Thus the nonconstant
terms of q have exponents
(1, 3, 3), (3, 1, 3), (3, 3, 1), (2, 2, 3), (3, 2, 2), (2, 3, 2).
They are distinct and have coefficients r/5 for the first three and −2r/5 for the others.
Taking the maximum in each coordinate gives deg q = (3, 3, 3) for r ̸= 0.
For 5/6 < r < 1, q is stable and q ♯ /q fails the test [6, Example 5.1]. Indeed q ♯ =
(zwu)3 + rh. On the authors’ tuple with Tz Tw Tu = 0 we have q(T ) = I and ∥q ♯ (T )∥ =
6r/5 > 1. Scaling the tuple slightly towards zero makes the contractions strict and
preserves failure. In [7, proof of Theorem 2.3] the authors restrict r further to obtain
a contractive determinantal representation of this same q. By [6, Theorem 5.2] some
monomial then restores admissibility. Theorem 2.3 states that a single variable can lower
the Agler norm. Its proof gives no least exponent for q ♯ /q.
The case of a linear coordinate. The MTNS example has no linear coordinate. The
statement about (n, m, 1) following Problem 2.2 in [7] cites Knese’s positive result on
eventual admissibility [10, Theorem 2.6]. For stability on the closed polydisk this existence
result now holds in all degrees [8, Corollary 3.2]. Knese [10, Section 5] asked for failure
before multiplication in degree (n, m, 1). Sections 2 to 4 and 7 give such a failure at (2, 2, 1)
with either z or w sufficient. Theorem 1 gives minimality in the coordinatewise order after
sorting. Theorem 4 quantifies the possible cost of restoration at that same degree.
Degree bounds for squares. The scalar obstruction to uniform bivariate factor
degrees is discussed in [4, Section 1]. Section 2.2, Proposition 2.1 there gives a matrix
counterexample to a proposed degree bound. Theorem 4 treats strictly positive scalar
symbols from stable denominators of fixed degree.

13


Lluis Eriksson

The reflection inequality on the tridisk

13 An explicit example with least power two
The proof in Section 11 gives integer examples by approximation. For N = 2 we can avoid
approximating δ2 = tan(π/8) by taking δ = 1/2, σ = 1/3 and ρ = 199/200 and checking
both powers directly.
Proposition 6. Let p = v(z)t A2 v(w) + u v(z)t B2 v(w) with
(

)

(

2974 −2348 1073
(
)
A2 = (
−2348
1898 −548)
(
),
1073 −548 −26

)

−1522 1844 −1419
)
(
)
B2 = (
( 1844 −1694 1244 ) .
−1419 1244 −522

Then p is stable of degree (2, 2, 1) and z r p♯ /p is admissible exactly when r ≥ 2. The same
holds with w in place of z.
Proof. Write Ã, B̃ for (3 − z)2 (3 − w)2 times A, B evaluated at (ϕ(z), ϕ(w)), where ϕ(Z) =
(3Z − 1)/(3 − Z). Expanding (3 − u)(200Ã) + (3u − 1)(199B̃) shows
256 v(z)t A2 v(w) = 600Ã − 199B̃,

256 v(z)t B2 v(w) = 597B̃ − 200Ã.

Thus p is a positive multiple of pρ,δ . It is stable of exact degree (2, 2, 1) by Section 8 and
symmetric in z, w. Here 1 − ρ2 = 399/40000. Multiplying (6) by 40000 · 4r , the quotient
z r p♯ /p is admissible exactly when
Ξr = (4 + x2 )r (160000M + 399β 2 ) ∈ Cr+2,2 .
As a direct check, in the chart z = (1 + iX)/(1 − iX), w = (1 + iY )/(1 − iY ) the two
coefficient matrices give
(

)

|D|2 |v(z)t A2 v(w)|2 − |v(z)t B2 v(w)|2 = 8 Ξ0 (2X, 2Y ),
with D = (1 − iX)2 (1 − iY )2 , in agreement with x = 2X.
The first power fails. Define a linear functional ℓ on real polynomials of bidegree at
most (6, 4) by the following values on xi y j .
1
1
x
x2
x3
x4
x5
x6

y

y2

y3

y4

86 0 109 0 589
0 20
0 20
0
100 0 88 0
84
0 20
0 20
0
189 0 72 0 109
0 21
0 20
0
2495 0 60 0 1019

14


Lluis Eriksson

The reflection inequality on the tridisk

For q in the box (3, 2) the value ℓ(q 2 ) is the quadratic form of the matrix with entries
′
′
ℓ(xi+i y j+j ) in the coefficients of q. Moments with i + j odd vanish, so this matrix splits
into two blocks of size six. Order the monomials by i and then by j. The block with i + j
even has monomials 1, y 2 , xy, x2 , x2 y 2 , x3 y and the other has y, x, xy 2 , x2 y, x3 , x3 y 2 . Their
leading principal minors are
(86, 38773, 3229224, 223545144, 400640968, 370548968),
(109, 10500, 68304, 52224, 39376832, 6805350036).
Hence ℓ is nonnegative on C3,2 . Yet summing the coefficients of Ξ1 against the table
gives ℓ(Ξ1 ) = −2527700. So Ξ1 ∈
/ C3,2 and zp♯ /p is not admissible. Neither is p♯ /p, since
multiplying an admissible quotient by z preserves admissibility.
The second power works. Put ξ = x2 . The elementary identity
8(4 + ξ)2 = 3(4 + ξ)(9 + ξ) + 5(4 + ξ)(1 + ξ)
reduces the Motzkin term to two products. For the first, the angles arctan(1/2) and
arctan(1/3) sum to π/4. Thus Lemma 5 gives (4 + ξ)(9 + ξ)M ∈ C4,2 . Explicitly, with
J = (2 + ix)(3 + ix), its decomposition is
(4 + ξ)(9 + ξ)M = |J − ixJy 2 |2 + x2 y 2 (ξ − 1)2 (ξ + 12).
The final term is a sum of two real squares and all factors lie in the stated box. For the
other product, multiply the squares of Section 7 for (1 + ξ)M by 4 + ξ. Finally (4 + ξ)2 β 2
is itself a square in the same box. This proves Ξ2 ∈ C4,2 . Multiplication by z gives all
higher powers, and symmetry gives the assertion for w.
Verification and scope. The exact computations reconstruct the moments, shifts,
losses and energies in Sections 2 to 4 and the Gram blocks of Section 11. For Proposition
6 they check both coefficient matrices, the symbol, the twelve minors, the separating value
and the displayed identities. The certificate also provides an independent positive definite
Gram representation for Ξ2 .
The Lean proofs cover the algebra of the example in Section 1 over an ordered field,
including the real chart identities, strict decrease under the three shifts and the comparison
of the two energies. The passage to complex vectors uses separate real and imaginary
parts. The analytic arguments, the identification with polynomial evaluation, the cone
arguments, the general theorems and Proposition 6 are proved on paper.

15


Lluis Eriksson

The reflection inequality on the tridisk

References and source notes
[1] American Institute of Mathematics. Stability, hyperbolicity, and zero localization of
functions. Workshop of December 2011. Problem 9.4, G. Knese. We take the strict
contraction convention of the question.
[2] T. Andô. On a pair of commutative contractions. Acta Scientiarum Mathematicarum
(Szeged) 24 (1963), 88 to 90.
[3] B. J. Cole and J. Wermer. Andô’s theorem and sums of squares. Indiana University
Mathematics Journal 48 (1999), 767 to 791.
[4] M. Dritschel, I. Klep, S. McCullough and J. Volčič. Addendum to “Factoring
nonnegative operator valued trigonometric polynomials in two variables”. arXiv
2608.23073v1 (24 August 2026).
[5] M. A. Dritschel and J. Rovnyak. The operator Fejér Riesz theorem. arXiv 0903.3639
(2009), Theorem 2.1. We use only the case of one variable.
[6] A. Grinshpan, D. S. Kaliuzhnyi Verbovetskyi and H. J. Woerdeman. Norm constrained
determinantal representations of multivariable polynomials. Complex Analysis and
Operator Theory 7 (2013), 635 to 654. arXiv 1208.2288.
[7] A. Grinshpan, D. S. Kaliuzhnyi Verbovetskyi and H. J. Woerdeman. The Schwarz
lemma and the Schur Agler class. Proceedings of the 21st International Symposium on
Mathematical Theory of Networks and Systems, Groningen, 7 to 11 July 2014, pages
1834 to 1836. Consulted in the copy of proceedings file 0161 archived on 21 April
2018.
[8] A. Grinshpan, D. S. Kaliuzhnyi Verbovetskyi, V. Vinnikov and H. J. Woerdeman.
Contractive determinantal representations of stable polynomials on a matrix polyball.
Mathematische Zeitschrift 283 (2016), 25 to 37. arXiv 1503.06161.
[9] G. Knese. Rational inner functions in the Schur Agler class of the polydisk. Publicacions
Matemàtiques 55 (2011), 343 to 357. arXiv 1005.5409.
[10] G. Knese. Schur Agler class rational inner functions on the tridisk. Proceedings of the
American Mathematical Society 139 (2011), 4063 to 4072. We refer to the numbering
in arXiv 1010.0715.
[11] G. Knese. Rational inner functions on the polydisk, a survey. arXiv 2409.14604,
version 3 (2025), discussion following Theorem 13 and reference 28 therein.
[12] G. Knese. Testing von Neumann inequalities with nilpotent matrices. arXiv 2501.15671,
version 3 (2025).
[13] T. S. Motzkin. The arithmetic geometric inequality. In Inequalities, edited by O.
Shisha, Academic Press (1967), 205 to 224.

16
