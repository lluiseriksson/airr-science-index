# Which Markov chains preserve the strongly Rayleigh property?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/](https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/ARR-2026-4MDYV64JZ491MBR0-v1.pdf](https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/ARR-2026-4MDYV64JZ491MBR0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4MDYV64JZ491MBR0` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave75
- **AIRR-RATING-1.4 Screening:** 7.74/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264mdyv64jz491mbr0.v1](https://n2t.net/ark:/77985/a1arr20264mdyv64jz491mbr0.v1)

## How to Cite

> Lluis Eriksson (2026). Which Markov chains preserve the strongly Rayleigh property?. AIRR.SCIENCE, ARR-2026-4MDYV64JZ491MBR0 (v1). https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/

```bibtex
@article{arr_2026_4mdyv64jz491mbr0,
  author  = {Lluis Eriksson},
  title   = {{Which Markov chains preserve the strongly Rayleigh property?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4MDYV64JZ491MBR0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4MDYV64JZ491MBR0/},
}
```

## Abstract

We characterize the continuous time Markov chains on a Boolean cube that preserve all strongly Rayleigh laws. It suffices to test two families at arbitrarily small times. One is a finite list of product laws. The other consists of determinantal laws with rational kernels of rank two. The resulting condition on the rates uses three real parameters per site. For three sites it reduces to a list of inequalities in one variable. We find the exact strength of a directed jump that can be sustained by a system of interacting flips. On a countably infinite set with a cylinder core, only symmetric exclusion and independent flips survive.

## Full Text

AIRR.SCIENCE · ARR-2026-4MDYV64JZ491MBR0 v1 [Mathematics] 19 Dec 2026

Which Markov chains preserve the
strongly Rayleigh property?
Lluis Eriksson
Abstract
We characterize the continuous time Markov chains on a Boolean cube that
preserve all strongly Rayleigh laws. It suffices to test two families at arbitrarily small
times. One is a finite list of product laws. The other consists of determinantal laws
with rational kernels of rank two. The resulting condition on the rates uses three
real parameters per site. For three sites it reduces to a list of inequalities in one
variable. We find the exact strength of a directed jump that can be sustained by a
system of interacting flips. On a countably infinite set with a cylinder core, only
symmetric exclusion and independent flips survive.

1

The choice of initial laws

A real polynomial is stable if it has no zero when every variable has positive imaginary
part. A law µ on subsets of [n] is strongly Rayleigh if
fµ (z) =

X

µ(S)z S ,

zS =

Y

zi ,

i∈S

S⊆[n]

is stable. This condition implies negative association, even after conditioning and changes
of external field [2, Theorem 4.9]. Symmetric exclusion preserves it [2, Theorem 5.2]. A
directed jump can destroy it on two sites [2, Remark 5.3].
Brändén asked for a characterization of Markov processes preserving stability at the
2011 AIM workshop [1]. The same entry poses an operator question on three multiaffine
variables. Wei [4, Theorem 1.1] has classified flows preserving all real stable polynomials
in bounded coordinate degrees. We study preservation for probability laws in the sense of
[3, Definition 3.9], here on binary sites. Every input coefficient must be nonnegative. This
change allows genuine interactions that fail the operator test.
For instance, let each empty site fill at a rate equal to the number of other empty sites.
Let each occupied site empty at a rate equal to the number of other occupied sites. Add a
jump from site 1 to site 2 at rate r when the first is occupied and the second empty. The
maximal permissible rate is
√
6 + 4 2 (n = 2),

4 (n = 3),

0 (n ≥ 4).

Even at r = 0 the flow fails to preserve all real stable polynomials for every n ≥ 2. The
loss of admissible jumps as sites are added is a property of the probability problem itself.

1


2

A test on the rates

Use the forward generator A, so that a jump S → T of rate a contributes a(z T − z S ) to
Az S . No reversibility or irreducibility is assumed. The following description is for n ≥ 2.
Every chain works on one site.
Allowed moves. An occupied site i may move its particle to an empty j at a constant
rate aij . At i, given k occupied sites among the other n − 1, the rates of filling and
emptying must respectively be
bi (k) = βi − Bi k,

di (k) = δi + Di k,

Bi , Di ≥ 0.

(1)

All rates must be nonnegative on their domains. There are no other moves. Put
gi (s) = (1 + s)(Di + Bi s),
Pij (s, t) = tgi (s) + sgj (t) + (t − s)(aij t − aji s).

(2)

Thus Pji (t, s) = Pij (s, t). Write [v, w] for the determinant of two real columns of height
two.
Theorem 1. A chain preserves all strongly Rayleigh laws at all nonnegative times if and
only if it has the allowed moves and satisfies
[vi , vj ]2 Pij (ui , uj ) ≥ 0 whenever

X
i<j

M=

X

ui vi viT ⪰ 0

(3)

i

for arbitrary real ui and vi ∈ R2 . Equivalently, it suffices to check stability at positive
times tending to zero for each product law and each law proportional to
(

det M +

X

zi vi viT

)

,

M as in (3),

(4)

i

omitting zero polynomials. The time sequence may depend on the input. Product laws
include deterministic coordinates.
Positive semidefiniteness here requires just the two diagonal entries and the determinant
to be nonnegative. Thus (3) is a real algebraic decision criterion with 3n scalar variables.
It contains no transition probabilities at positive times. The constant parts of the flip
rates drop out entirely.
Plan of proof. Product inputs detect all terms involving more than two sites. A double
zero tests the remaining interaction. At a singularity of any order, a directional derivative
yields a quadratic form. A decomposition of this form explains the size two in (4). A strict
perturbation of the evolution handles simultaneous and higher order collisions.

2


3

What product laws force

For multiaffine f , the Rayleigh criterion [2, Theorem 4.1] is
∆ij f = fi fj − f fij ≥ 0 (i ̸= j)
at all real points, with subscripts denoting derivatives. It characterizes stability for nonzero
f . Suppose Ft is a differentiable family of stochastic maps acting linearly on generating
polynomials with F0 = I, F0′ = A, passing the input tests in Theorem 1. We use only this
first derivative in the necessity proof.
Lemma 2. A is a sum of operators supported on at most two sites, meaning that each
summand acts as the identity on the remaining tensor factors.
Proof. Apply the product test to f =
time derivative of ∆ij (Ft f ) gives

i (zi + ui ) with ui > 0. At zi = −ui , zj = −uj , the

Q

−(Af )(z)

Y

(zk + uk ) ≥ 0.

k̸=i,j

Varying any one of the remaining real coordinates through its root forces Af on this slice
to vanish there, by continuity from generic values of the other coordinates. Thus Af
vanishes whenever three specified factors vanish. This identity continues polynomially in
u.
For clarity, at each of those three sites contract the input with u+z and the output with
evaluation at −u. On an endomorphism T of span(1, z) this functional is (1, −u)T (u, 1)T .
Its three coefficients in u span the annihilator of the identity matrix, as direct multiplication
shows. At every other site the inputs span the whole space and the outputs are unrestricted.
In a tensor basis of endomorphisms starting with the identity at each site, all coefficients
nontrivial at the three specified sites therefore vanish. This works for every triple.
In the monomial basis an identity factor forces the corresponding bit to stay fixed and
contributes a diagonal entry of one. A jump changing two sites thus has rate independent
of the others. For a flip at one site, each summand depends on at most one other bit,
so the rate is affine in the other bits. Jumps changing three or more bits are impossible.
Simultaneous births are excluded by starting with the two sites empty and taking their
marginal. The derivative of the bivariate Rayleigh difference is minus the rate of that joint
birth. Simultaneous deaths are excluded by starting with both occupied. Here product
inputs include point masses and a marginal sets variables to one, which preserves stability
by real specialization.
Consequently only exchanges and flips remain. For now denote by Bij the decrease in
the birth rate at i when j becomes occupied, and by Dij the increase in the death rate.
Neither their signs nor equality across j have been assumed.

3


4

Quadratic inputs and the flip rates

Temporarily use Bij , Dij in the i term of (2) and Bji , Dji in the j term. At z = −u one
has
X
(Af )(−u) = −
Pij (ui , uj )fij (−u) if f (−u) = 0, ∇f (−u) = 0.
(5)
i<j

Indeed, expand in products of zi + ui . A term of degree above two leaves some vanishing
factor by Lemma 2. For the pair i, j write s = ui , t = uj . The input has coefficients
(st, t, s, 1) in order 1, zi , zj , zi zj . The change −Bij in the birth rate contributes −Bij s(st+t),
and the change Dij contributes Dij (−t − st). The two moves of particles give (s − t)(aij t −
aji s). The other flip terms follow by exchanging the sites. This proves (5).
The polynomial in (4) is
[vi , vj ]2 (zi + ui )(zj + uj ).

X
i<j

It has nonnegative coefficients by positivity of M and its adjugate. Unless it vanishes
identically, the columns span the plane and the imaginary part of the matrix is positive
definite at every input in the upper half planes. Hence the polynomial is stable. At −u it
has a double zero. Along z = −u + s1 the polynomial ht (s) = (Ft f )(z) is real rooted on
the test sequence. The elementary inequality
h′t (0)2 − ht (0)h′′t (0) ≥ 0

(6)

follows by logarithmic differentiation, including at a root by continuity. Since h′′0 (0) > 0,
taking the time derivative yields (Af )(−u) ≤ 0. This gives (3) with the temporary
coefficients, since fij = [vi , vj ]2 .
Scale u by λ > 0 and let λ decrease to zero after dividing by λ. The linear contribution
for i, j is Dij uj + Dji ui . Taking just vi , vj equal to the coordinate columns with ui =
0, uj = 1 gives Dij ≥ 0. Next take vi the first column and both vj , vk the second, with
ui = 0, uj = 1 − t, uk = t. Positivity for every real t gives Dij = Dik . In both tests all
unlisted columns vanish.
At the other end, dividing by λ3 and sending λ to infinity gives the pair terms
Bij u2i uj + Bji u2j ui . Taking (ui , uj ) = (1, t) for small t > 0 gives Bij ≥ 0. With the same
three columns as above, use (1, t, −t). The linear part in t is (Bij − Bik )t and the constant
is zero. Both signs of t are allowed, proving equality. This proves necessity.

4


5

Why two dimensional columns suffice

Let H be real symmetric, entrywise nonnegative, with zero diagonal and at most one
positive eigenvalue. Call u admissible if
uT Hu ≥ 0.

Hu ≥ 0,

(7)

The first inequality is coordinatewise. We will need
C(H, u) =

X

Hij Pij (ui , uj ) ≥ 0.

(8)

i<j

Lemma 3. For each such H, u, the matrix H is a sum of matrices ([vi , vj ]2 )ij with
P
T
i ui vi vi ⪰ 0 in every summand. Thus (3) implies (8).
Proof. Assume H ̸= 0. By spectral decomposition write Hij = ⟨hi , hj ⟩ for the Lorentz
form ⟨(t, x), (s, y)⟩ = ts − x · y. The time components may be taken nonnegative since a
top eigenvector can be chosen nonnegative by maximizing the Rayleigh quotient. Each hi
P
is null. The vector w = ui hi lies in the closed future cone t ≥ |x|. Indeed its square is
P
nonnegative, and its pairing with the future timelike vector hi is nonnegative by (7).
The latter vector has strictly positive square since H ̸= 0.
Append zero spatial coordinates if needed and choose the last axis so that no nonzero
hi points along its negative pole. Parametrize
hi = ri (1 + |yi |2 , 2yi , 1 − |yi |2 ),

Hij = 2ri rj |yi − yj |2 .

Here ri ≥ 0 is half the sum of the time and last coordinates. Take yi = 0 at zero vectors.
Write
X
X
X
R=
ui ri ,
b=
ui ri yi ,
C=
ui ri yi yiT .
The cone condition gives R, tr C ≥ 0 and R tr C ≥ |b|2 .
If R > 0, choose an orthonormal basis along which RC − bbT has nonnegative diagonal.
Any symmetric matrix of nonnegative trace admits one. Choose a unit direction attaining
the mean eigenvalue by continuity and repeat on its orthogonal complement. If R = 0,
then b = 0 and we do this for C instead. For each basis direction e take
√
vi = 21/4 ri (1, e · yi )T .
√
The matrix in (3) is 2 times the matrix with diagonal R, eT Ce and off diagonal e · b. It
is positive semidefinite by construction. Summing the squared determinants over e gives
Hij .

5


6

Zeros of higher multiplicity

Suppose now that the rates satisfy the criterion. At a real zero x of multiplicity m let L
be the leading part of f (x + z), of degree m. In what follows f is stable with nonnegative
coefficients unless specified otherwise.
Lemma 4. Let x = −u and m ≥ 2. Choose σ ∈ {1, −1} so that σL has nonnegative
coefficients. For every d > 0 coordinatewise,
σ[sm−2 ](Af )(x + sd) ≤ 0.

(9)

All coefficients of smaller degree in s vanish.
Proof. For a homogeneous real stable polynomial all nonzero coefficients have the same
sign. Indeed it has constant sign on the positive orthant by evaluating at imaginary
multiples. Each nonzero partial derivative has the sign of the preceding polynomial there
by stability of derivatives and the leading coefficient in the differentiated variable. Iteration
proves the assertion.
Homogenize f to its degree in a new variable z0 . This preserves stability by [2, Theorem
4.5]. The leading part at (1, x) is
L(z + uz0 ),
as follows by expanding f ((x + z)/(1 + z0 )) and multiplying by the homogenizing factor. It
is stable by real translation, positive dilation and the limit theorem for stable polynomials.
Thus one sign σ works for this whole form, including its restriction L.
Differentiate m − 2 times in direction (0, d) and divide by (m − 2)!. The result after
sign normalization is
1
(z + uz0 )T H(z + uz0 ),
2

Hij = σLij (d).

It is nonzero, stable and has nonnegative coefficients. Directional differentiation follows
by substituting z + td, differentiating in t and specializing to zero. Multiaffinity in the
original variables gives zero diagonal. Reading the coefficients gives (7). The restriction
z0 = 0 has at most one positive eigenvalue in its matrix, since the discriminant along z + t1
makes the form nonpositive on {z : z T H1 = 0}.
At any evaluation point, expanding f about that point expresses Af in terms of values
and derivatives through order two with polynomial coefficients, by locality. The mixed
coefficients are those of (5). The second derivatives start in degree at least m − 2, and
the other terms start later. Thus the left side of (9) is −C(H, u). Lemma 3 finishes the
proof.

6


7

The real projective boundary

A coordinate at infinity is read in the chart y = −1/z by replacing f with yf (−1/y) in that
coordinate. All polynomials are sections of degree one in each variable, even when some
coefficients vanish. These changes and their inverses preserve real stability. Multiplicity
and singularity are taken in these charts.
Lemma 5. A nonzero real stable multiaffine polynomial on the boundary of the stable set
has a real projective point of multiplicity at least two.
Proof. Each ∆ij is independent of its two indices and of degree at most two in every other
variable. Homogenize it to degree two separately in those variables. It is nonnegative on
the product of unit circles of homogeneous coordinates by continuity. If all the inequalities
were strict there, compactness and the Rayleigh criterion would give an interior point.
Thus some bivariate slice has determinant zero in suitable charts. Changing charts in the
two free variables preserves vanishing of the determinant.
If the slice is nonzero it factors into two real homogeneous linear forms, one in each
variable. Take their projective roots, moving each to zero by oriented real changes of
coordinates. In affine coordinates the slice is czi zj , c ̸= 0. At the origin of this slice the
derivative of ∆ij in any remaining coordinate k is −cfk . It vanishes by minimality, as
required.
If the slice is zero identically, f, fi , fj vanish throughout it. On it fk fl ≥ 0 for distinct
remaining indices, by ∆kl . If some fk on this slice is nonzero, fix one free coordinate to
make this derivative nonzero as a homogeneous form in the other. At its simple projective
root it changes sign in a local chart. Every other fl must vanish there. If all derivatives
vanish throughout, any point works.
Extension of Lemma 4. At a projective point with infinite coordinates I, use the chart
just specified for f and Af . The sign in (9) always means the sign making the leading part
positive on strictly positive directions. The signed inequality is preserved by multiplication
by a nonvanishing real factor or a chart change with positive diagonal differential. Indeed
the two leading orders are m and at least m − 2, so both coefficients acquire the same
factor and the direction is transformed by the differential.
Replace f in the original coordinates by applying in each i ∈ I the substitution
(1 + εzi )f (zi /(1 + εzi )), ε > 0, leaving the other variables fixed. This preserves stability
and coefficient nonnegativity. In our chart this is exactly translation yi → yi − ε. The
point of multiplicity m now has finite original coordinates. Apply Lemma 4 to this new
input and its image under A, then let ε decrease to zero. The chart coefficients converge,
and the translated leading form is fixed.

7


8

From the boundary to all times

We require strict inequality at a potential first contact. On the factor 1, zi let Ji take
a + bzi to b − azi . Set
X
K=−
Ji Jj .
i<j

The operator Ji commutes with the chart at infinity since that chart acts by −Ji . At a
finite root −ui , applying Ji to zi + ui gives value 1 + u2i . Therefore, in any of our charts at
any multiple real point of any real stable f ,
σ[sm−2 ](Kf )(x + sd) = −

X

(1 + x2i )(1 + x2j )σLij (d) < 0.

i<j

Here x is the chart coordinate of the point. The strict sign follows from the common sign
of the nonzero leading coefficients and m ≥ 2.
A flow into the interior. The maps etK preserve real stability for t ≥ 0. Indeed Ji is
the sum of ∂i and its conjugate by the chart at infinity. Each negative product of two such
terms at distinct sites generates, up to conjugacy, I − t∂i ∂j . This preserves stability. At
complex arguments in the upper half planes the ratios fi /f and fij /fi both have strictly
negative imaginary part when fij is nonzero as a polynomial. This follows by viewing each
denominator as an affine function with root outside the upper half plane, using derivative
stability. Their product cannot be positive real. If fij is identically zero the assertion is
immediate. The finite dimensional product formula and closure under nonzero limits prove
the claim.
In fact etK f is interior for t > 0. Otherwise take a point from Lemma 5. Along
a positive direction in its chart, differentiate the evolving univariate restriction m − 2
times in space and call it ht . At contact ht (0) = h′t (0) = 0 and σh′′t (0) > 0. By Rolle’s
theorem these derivatives are real rooted along the approach. The left time derivative of
the expression in (6) must be nonpositive, whence σ ḣt (0) ≥ 0. This contradicts strictness.
Completion of Theorem 1. Approximate any input by stable laws with strictly positive
coefficients using independent small symmetric bit flips. Each acts by an oriented fractional
linear substitution with its denominator factor. Then apply eηK for small η > 0 to obtain
interior inputs still strictly positive. For any such input, etA keeps every coefficient strictly
positive on any fixed compact time interval, since the probability of no jump from each
configuration stays positive. Hence so does et(A+εK) for sufficiently small ε > 0. A first
boundary contact is impossible by the same left derivative argument, now using Lemma 4,
its chart extension and strictness of K. Pass first to ε = 0, then to the original input by
closure. This proves sufficiency.

8


9

The complete test on three sites

On the cube in the AIM question one variable suffices. Write
cj = Bj + Dj ,

√

ρij = aij + aji ,

Lij (t) = 2 (Dj + aji t)(Bj + aij /t).

Theorem 6. For n = 2, 3 with the allowed moves, preservation is equivalent to the
inequalities below for distinct indices and all t > 0.
gi (t)/t + cj − ρij + Lij (t) ≥ 0,
|cj − ρij − ck + ρik | ≤ Lij (t) + Lik (t).

(10)
(11)

The second test is vacuous for n = 2. Both are necessary in all dimensions.
Proof. A pair of coordinate columns with shifts t, x > 0 requires Pij (t, x) ≥ 0. Next take
√
√
vi = (1, 0)T , vj = (0, y)T , vk = (0, x)T with shifts t, x, −y where t, x, y > 0. This gives
yPij (t, x) + xPik (t, −y) ≥ 0.

(12)

All unused columns may be set to zero. The identity
Pij (t, x)
gi (t)
Dj + aji t
=
+ cj − ρij +
+ (Bj + aij /t)x
tx
t
x
gives (10) by taking the infimum in x. Dividing (12) by txy cancels gi (t)/t. The constants
become cj − ρij − ck + ρik and the terms in x and y give the two independent infima.
Switching j, k gives the absolute value. Zero coefficients cause no difficulty since only
infima are used.
Conversely, test (8) under (7). By replacing u by u + ε1 and taking limits we may
assume no zero entries. If all are positive, the pair tests suffice. With at most one positive
entry, Hu ≥ 0 forces H = 0 by looking first at the positive row if present. In the remaining
case let u = (s, t, −y) with s, t, y > 0. Then
H12 ≥ (y/t)H13 + (y/s)H23 .
Multiply (12) centred at 1 by H13 /t and the version centred at 2 by H23 /s. Together they
use at most H12 as the coefficient on the positive pair. The remaining term is nonnegative
by the pair test. This proves (8), which suffices by Sections 6 to 8.

9


10

How many sites detect a directed jump?

Consider the example of Section 1. Thus Bi = Di = 1 and the only nonzero exchange rate
allowed is a12 = r ≥ 0. Here gi (s) = (1 + s)2 .
Theorem 7. Preservation holds exactly up to the following inclusive thresholds. The last
column gives a polynomial detecting any excess, for a suitable positive parameter where
indicated.
Sites
2
3
4 or more

Maximal r
√
6+4 2
4
0

Input up to normalization
√
√
(z1 + 1 + 2)(z2 + 2 − 1)
(z1 + t)(z2 + z3 )
(z1 + z3 )(z2 + z4 )

Proof. For two sites divide P12 (s, t) by st with s, t > 0. The negative contribution is
possible only for s > t. Fix s/t = z 2 > 1. The sum s + t + 1/s + 1/t is minimized at
st = 1. Thus
√
4 + 2(z + 1/z)
2z(z + 1)
r ≤ inf
2,
=
inf
=
6
+
4
z>1
z>1
1 − 1/z 2
z−1
√
√
since the numerator less (6 + 4 2)(z − 1) in the last quotient is 2(z − 1 − 2)2 . Equality
√
uses z = 1 + 2.
For three sites, (11) holds at r ≤ 4 since each Lij ≥ 2 and the left side is at most r.
The pair tests already hold. At the point with shifts (t, 1, −1) the expression in (12) is
P12 (t, 1) + P13 (t, −1) = (4 − r)t + r.
This is negative for large t if r > 4.
For four or more sites take shifts (2, 1, −2, −1) and zero elsewhere. Use the first
coordinate column at 1, 3 and the second at 2, 4. The matrix M is zero. In the four terms
of (3) every flip contribution cancels, leaving −r. For sufficiency at zero, put w = Hu in
P
(8). The sum is i (1 + ui )2 wi ≥ 0.
At r = 0, the signed stable input (z1 − 2)(z2 − 2) gives P12 (−2, −2) = −4. Equation
(6) then excludes stability for all sufficiently small positive times.

10


11

Two explicit classes in every dimension

We first turn off all exchanges. The exact test can then be expressed as an intersection of
closed intervals.
Theorem 8. With the allowed moves and no exchanges, every such chain on two sites
works. On n ≥ 3 sites preservation holds exactly when the intervals
√

Ii = [( Bi −

√

√

Di )2 , ( Bi +

√

Di )2 ]

have a common point.
Proof. The pair tests
are automatic. Fix j, k and use a third centre i. Inequality (11)
√
√
gives |cj − ck | ≤ 2 Bj Dj + 2 Bk Dk . Thus the intervals meet pairwise and therefore have
a common point λ. Conversely membership of λ in Ii gives gi (s) ≥ λs on the whole real
line by completing the square, also if either slope is zero. Hence
C(H, u) =

X

gi (ui )(Hu)i ≥ λuT Hu ≥ 0.

i

Theorem 9. Let Bi = 0, Di = d ≥ 0 everywhere. Orient every unordered pair arbitrarily
and allow a jump of rate r ≥ 0 in the chosen direction only. For every n ≥ 2 preservation
is equivalent to r ≤ 2d.
Proof. For i → j the cost is
d(ui + uj ) + (2d − r)ui uj + ru2j .
Summing with weights Hij gives
d1T Hu + 12 (2d − r)uT Hu + r

X

Hij u2j ,

i→j

which is nonnegative in the stated range. If r > 2d, put ui = ms, uj = m for one oriented
pair. Its cost is
m{d(s + 1) − m((r − 2d)s − r)}.
Choose s > r/(r − 2d) and then m large. This violates the pair test.
Completeness of the orientation matters. With d = 1 and only a12 = 1, every pair
passes. Yet (z1 + 8)(4z2 + z3 ) at shifts (8, 2, −8) gives 4P12 (8, 2) + P13 (8, −8) = −8. Thus
even a rate below the complete graph threshold can fail when other jumps are removed.

11


12

An idle site and infinitely many sites

If every slope is zero, the pair test forces symmetry. For a = aij > 0, f = aji , the choice
(s, t) = (2a, a + f ) gives
(t − s)(at − f s) = −a(a − f )2 .
Conversely, symmetric exchange with independent flips works by (8), since each cost is a
nonnegative multiple of a square.
Corollary 10. A finite generator preserves the strongly Rayleigh property after adjoining
one idle site exactly when it is symmetric exclusion plus independent flips.
Proof. The idle bit cannot affect any flip, so the common slope in each row is zero. The
preceding calculation applies. For the converse extend the rates by zero.
The same conclusion holds on an infinite set without adjoining a site. Let E be countably
infinite, X = {0, 1}E with the product topology, and call a law strongly Rayleigh when all
finite marginals are. Write η i for flipping a bit and η ij for swapping two bits.
Theorem 11. Let a conservative Feller semigroup on C(X ) have generator G with the
cylinder functions as a core. It preserves all strongly Rayleigh laws if and only if, on
cylinder functions h,
Gh(η) =

X(

(1 − ηi )pi + ηi qi

)(

)

h(η i ) − h(η)

i

+

X

(

)

aij h(η ij ) − h(η) ,

(13)

{i,j}

where the constants are nonnegative, aij = aji and

j̸=i aij < ∞ at every site.

P

Proof of necessity. Fix a finite set S of size at least two and an exterior configuration.
Start the process with a law on S and that exterior fixed, then observe only S. This gives
differentiable stochastic maps at time zero since cylinder functions are in the generator
domain. Their derivative is a finite Markov generator, by entrywise positivity off the
diagonal and conservation of mass. Every strongly Rayleigh input extends to one on E
by the deterministic exterior. The necessity proof of Theorem 1 therefore applies, even
though the observed maps may lack the semigroup property.
Enlarge S to T , retaining the same configuration off T and initializing T \ S in its
prescribed state. The smaller generator is obtained by projecting the larger one at time
zero. Jumps across the boundary of S add only constant flip rates, and the added occupied
sites shift only the intercepts in (1). Hence the slopes on S agree exactly with those on T .

12


For hi (η) = ηi , every flip rate at i is at most ∥Ghi ∥∞ , since all changes of the bit
have the same sign at a given state. The variation of each affine rate is thus bounded by
this constant even on T . Letting |T | tend to infinity forces both slopes to vanish. The
finite exchange rates are now symmetric. They do not change under enlargement and
are independent of any finite changes of the exterior by taking a common enlargement.
Continuity in the exterior follows from G applied to cylinder indicators. Density of finite
changes gives constant aij .
At the empty configuration the compressed birth rate at i is pi = Ghi (0), and at the
full configuration the death rate is qi = −Ghi (1). Start instead with only i occupied. In a
finite compression with empty exterior the sum of rates from i to the other sites inside is
at most ∥Ghi ∥∞ . This proves summability. For any exterior with finitely many occupied
P
sites, enlarging to include them shows that the compressed birth rate is pi + j ∈S
/ aij ηj .
By continuity this holds for every exterior. Starting from a full exterior gives the death
P
rate qi + j ∈S
/ aij (1 − ηj ) in the same way. This proves (13).
Proof of sufficiency. Truncate to increasing finite sets exhausting E, deleting moves
involving their complement. The bounded generators GN converge on each cylinder
function to G in uniform norm by summability. Their semigroups PtN preserve the
property on every finite marginal by including all active sites and adjoining the required
idle sites.
Here is the approximation argument for the given core. For a cylinder function h the
path v(s) = Ps h for the given semigroup is continuously differentiable in uniform norm
with v ′ = Gv. On [0, t] approximate it by polygonal interpolation on a uniform mesh
of width δ = t/m, replacing the vertex values by cylinder functions within δ 2 in graph
norm ∥f ∥ + ∥Gf ∥. For t > 0 the interpolants w converge uniformly to v, and w′ and Gw
converge uniformly to v ′ off the knots by uniform continuity and the error bound on the
N
vertices. At fixed mesh GN w → Gw uniformly. Integrating the derivative of Pt−s
w(s)
′
piecewise and using contraction bounds the endpoint error by t sup ∥w − GN w∥ away from
knots. Taking N to infinity and then shrinking the mesh proves PtN h → Pt h. Closure of
stability on each finite marginal finishes the proof.
Scope. The assertion classifies a given Feller evolution with the stated core. It does
not assert existence or uniqueness for every unbounded array of rates. The absence of a
uniform bound across sites causes no problem in the approximation because only finitely
many rows enter each cylinder function.

13


13

A finite time witness

In each dimension of Theorem 7 failure above threshold can be seen as positive covariance
between the first two bits. No change of external field is needed. Keep the two and three
site inputs in the theorem and replace the four site input by (z1 + 2z3 )(z2 + z4 ), with extra
sites initially vacant. The shifts are now (2, 1, −1, −1) with all extra shifts −1. Again
Hu = 0 so the flip contributions cancel and the cost is −r.
For such an input f of mass Z = f (1) let C(h) be the covariance at time h. Set
all variables after the second to one in the evolving polynomial. The initial bivariate
polynomial is (z1 + s)(z2 + t) for the first two shifts s, t. Consequently C(0) = 0 and
C ′ (0) =

(Af )(−s, −t, 1, . . . , 1)
−C(H, u)
=
=: γ,
2
Z
Z2

Hij = fij (−u).

Indeed the covariance is −∆12 /Z 2 , and differentiating the Rayleigh difference at the double
zero leaves only the derivative of the polynomial times −1. For the three site input take
s sufficiently large. In all three cases γ > 0 when the rate exceeds the corresponding
threshold.
Proposition 12. With R = n(n − 1) + r, each such example satisfies
(

)

C γ/(8R2 ) ≥ γ 2 /(16R2 ).
At n = 4 and r = 1 this gives
C(1/48672) ≥ 1/3504384.

Proof. The total exit rate is bounded by R. For an indicator, the backward generator gives
a function bounded in absolute value by R, and a second application gives a bound 2R2 .
The same bounds hold for the respective time derivatives of its expectation. Applying the
product rule to C gives |C ′′ | ≤ 8R2 . Hence C(h) ≥ γh − 4R2 h2 . The numerical case uses
Z = 6, γ = 1/36 and R = 13.
All inputs here are products of nonnegative affine forms on disjoint sets of variables,
allowing zero constant terms. Their stability can be checked without any matrix criterion.
This also distinguishes the obstruction from one requiring a highly correlated initial law
on many sites.

14


14

Testing only determinantal input laws

A useful consequence of the proof concerns the size and arithmetic of a witness. A
determinantal law with kernel K on [n] has inclusion probabilities Pr(S ⊆ X) = det K[S, S].
Its generating polynomial is
det(I + K(Z − I)),

Z = diag(z1 , . . . , zn ),

by expansion in the variables zi − 1. Positive contraction kernels induce strongly Rayleigh
laws [2, Proposition 3.5].
Corollary 13. A finite Markov chain as in Theorem 1 can be tested using only rational
real symmetric determinantal kernels in two classes.
1. Diagonal kernels with entries in {0, 1} except at most three entries in {1/2, 1/3, 1/4}.
2. Positive semidefinite kernels of rank two with both nonzero eigenvalues strictly below
one.
If the chain fails to preserve the property, a single law in these classes loses stability at
every sufficiently small positive time.
Proof. Suppose each listed law remains strongly Rayleigh along some sequence of positive
times tending to zero. The first class includes point masses. For Lemma 2, fix the three
contracted sites, putting ui ∈ {1, 2, 3} there. Use any deterministic configuration outside.
Its monomial multiplies the product of the three linear factors. In the Rayleigh derivative
for the first two sites this monomial is nonzero for generic exterior arguments. Varying
the third through its root gives the same vanishing as before, then continuity removes
genericity. The contraction has degree at most two in each of the three ui , so interpolation
gives the identity for every choice. The exterior monomials form a basis. This proves
locality using only the first class.
For (4), write V for the matrix of columns and W = M + V V T . For spanning columns
and M positive definite, normalization by det W yields the determinantal law with
K = V T W −1 V,
by the identity det(I + AB) = det(I + BA). The two nonzero eigenvalues are those of
W −1/2 V V T W −1/2 and are strictly below one. Rational data give rational K. Thus we
have the cost test with the temporary coefficients of Section 4 for rational data with
M positive definite. The general inequality follows by continuity. Indeed, for spanning
columns, first add ε1 to u to make M positive definite, then approximate by rational data.
For other columns the entire sum vanishes. The slope arguments and sufficiency proof
apply unchanged. Taking the contrapositive gives the last assertion.

15


15

Relation to the operator problem

For a Markov generator the distinction between the two input classes can also be seen
directly. With arbitrary real stable inputs we can repeat the product test of Section 3
with all signs of the shifts. For the allowed moves this requires Pij (s, t) ≥ 0 everywhere.
Setting s = 0 gives tDi + aij t2 ≥ 0 on R, hence Di = 0. The cubic part must vanish
by changing the sign of a simultaneous large dilation, so every Bi = 0. Only symmetric
exchange and independent flips remain. These moves do preserve all real stable inputs
by partial symmetrization [2, Theorem 4.20], fractional linear changes and the product
formula. Thus a single idle bit recovers the full operator test among Markov flows.
The distinction already appears for a single site of unbounded capacity. The discussion
opening Section 4 of [3] points out the obstacle from restricting coefficients, and its
Theorem 1.1 classifies birth and death chains with infinitely many nonzero rates. In the
present setting each site has capacity one, and jumps can link different sites.
Wei’s classification [4] works in much greater generality on the full polynomial space.
The second order restriction here has a related origin. The contribution for nonnegative
inputs is to determine what replaces global nonnegativity of the pair expressions. The
shifts in (3) can have mixed signs, but the columns must balance them in a positive
semidefinite matrix. In Theorem 7 at r = 5 every positive pair test passes but the three
site obstruction is present. At r = 1 the four site obstruction is invisible even to all three
site tests.
Verification. All proofs above are independent of computation. The accompanying
exact checks build forward generators from the jumps and compare evaluations with (2).
They include the obstructions in Sections 10, 11 and 13. The Lean module proves integer
identities and implications used in the rate calculations, including the tournament bound
for arbitrary finite lists under the two aggregate sign conditions. The stability arguments,
reduction to two dimensions, real inequalities as a whole and infinite volume theorem are
mathematical proofs in this article.

References
[1] P. Brändén, Problem 9.5, in Stability and hyperbolicity, American Institute of
Mathematics, problem list, Section 9, from the 2011 workshop.
[2] J. Borcea, P. Brändén and T. M. Liggett, Negative dependence and the geometry of
polynomials, Journal of the American Mathematical Society 22 (2009), 521 to 567.
Numbering follows arXiv 0707.2340v2.
[3] T. M. Liggett and A. Vandenberg Rodes, Stability on {0, 1, 2, . . .}S , birth and death
chains and particle systems, arXiv 1009.4899v2 (2011).
[4] D. Wei, Generators of stability preserving semigroups, spectral gaps, and classical
ground state computation, arXiv 2609.26802v2 (2026).

16
