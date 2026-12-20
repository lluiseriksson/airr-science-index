# Primitive 4-full sums in four cyclotomic rings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/](https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/ARR-2026-0K1FZDSZ0V9R8ABK-v1.pdf](https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/ARR-2026-0K1FZDSZ0V9R8ABK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0K1FZDSZ0V9R8ABK` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** 4-full numbers, Beal conjecture, cyclotomic fields, Eisenstein integers, height bounds, dyadic ramification, abc-type sums, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.26/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260k1fzdsz0v9r8abk.v1](https://n2t.net/ark:/77985/a1arr20260k1fzdsz0v9r8abk.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive 4-full sums in four cyclotomic rings. AIRR.SCIENCE, ARR-2026-0K1FZDSZ0V9R8ABK (v1). https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/

```bibtex
@article{arr_2026_0k1fzdsz0v9r8abk,
  author  = {Lluis Eriksson},
  title   = {{Primitive 4-full sums in four cyclotomic rings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0K1FZDSZ0V9R8ABK (v1)},
  url     = {https://airr.science/papers/ARR-2026-0K1FZDSZ0V9R8ABK/},
}
```

## Abstract

We study pairwise coprime nonzero terms of sum zero in Z[zeta_m] for m = 3, 5, 8, 12, requiring each positive prime ideal order to be at least four. Assuming the absolute spectral height inequality of OpenAI (Family 385, December 2026), we obtain strict logarithmic height bounds 32.38, 46.09, 48.46 and 46.71, respectively. The first improves the previous Eisenstein bound 37.54. We vary the number of layers on the degree-twelve cover and retain a common kernel at three successive dyadic frequencies. A direct estimate below normalized order two handles the totally ramified dyadic quartic. Independently of the spectral assumption we classify the sums through multiplicative height 2^20 in the Eisenstein ring and 2^12 in the quartics; there are respectively 1, 7, 7 and 5 classes. Under the same assumption the lists are complete at all heights for sums with two unit terms (unconditionally in the Eisenstein ring), and an unconditional search excludes collinear Eisenstein sums through 2^47. The height bounds and the quartic two-unit completeness are conditional on the cited OpenAI preprints, which have not been refereed; the finite classifications are unconditional. A companion Lean 4.36.0 library (93 theorems, standard axioms only, no sorry) checks the rational reductions, fee and loss inequalities, budget arithmetic and class witnesses, and an exact integer and rational Python verifier reproduces every constant, search and sieve.

## Full Text

AIRR.SCIENCE · ARR-2026-0K1FZDSZ0V9R8ABK v1 [Number Theory] 16 Dec 2026

Primitive 4-full sums in four cyclotomic rings
Lluis Eriksson
16 December 2026
Abstract
We study pairwise coprime nonzero terms of sum zero in Z[ζm ] for m = 3, 5, 8, 12, requiring each positive prime ideal order to be at least four. Assuming the absolute spectral height
inequality of OpenAI, we obtain strict logarithmic height bounds 32.38, 46.09, 48.46, 46.71,
respectively. The first improves the previous Eisenstein bound 37.54. We vary the number
of layers on the degree-twelve cover and retain a common kernel at three successive dyadic
frequencies. A direct estimate below normalized order two handles the totally ramified
dyadic quartic. Independently of the spectral assumption we classify the sums through
multiplicative height 220 in the Eisenstein ring and 212 in the quartics. There are respectively 1, 7, 7, 5 classes. Under the same assumption the lists are complete at all heights for
sums with two unit terms.

1

Results and comparison with earlier work

Write Km = Q(ζm ), where ζm = exp(2πi/m), and put K = Km , D = [K : Q]. A sum
A + B = C is represented by T = (A, B, −C). We require each term to be nonzero and integral,
the three principal ideals to be pairwise comaximal, and
ordp (Tj ) ∈ {0} ∪ Z≥4

for every prime ideal p and every j.

We call these primitive 4-full sums. We allow all units. Equivalence means a permutation and
one common unit. Conjugation is retained unless it follows from these operations.
For one embedding σi from each complex pair put Mi = maxj |σi Tj |, using ordinary
complex modulus. Set
2 X
H=
log Mi ,
M = exp H.
(1)
D i
This is the absolute projective height in logarithmic and multiplicative form. All logarithms
are natural. Terminating decimals in bounds denote rationals.
Theorem 1.1 (Height). Assume the absolute spectral height inequality thm:E of [2], using
its unrestricted-weight consequence thm:W-stability. Then H < hm and M < 2bm with the
entries of Table 1.
Theorem 1.2 (Finite classification). Unconditionally, the Eisenstein list for M ≤ 220 consists
of (1, ω, ω 2 ), where ω = ζ3 . For each quartic the complete list for M ≤ 212 is given in Table 2.
Theorem 1.3 (Two units). For sums with at least two unit terms the same lists are complete
without a height restriction, unconditionally for m = 3 and under the hypothesis of Theorem 1.1
for the quartics.
A further exact computation excludes collinear Eisenstein sums through 247 , hence at every
height under the same hypothesis (Proposition 8.1).
The interval above the computation and below the conditional caps remains unclassified
for general triples. A feature of the quartic lists is that they see ramification even on rational
lines. For instance 1 + 1 = 2 qualifies in K8 , while 1 + 8 = 9 qualifies in K12 .
1


Table 1: Strict conditional bounds and inclusive finite searches. The last column counts classes
with at least two unit terms.
m |disc K|
hm bm search limit classes two units
3
5
8
12

3
125
256
144

32.38
46.09
48.46
46.71

220
212
212
212

47
67
70
68

1
7
7
5

1
4
4
4

Point of departure. Theorem 1.3 (thm:eisenstein) of [1] already gives H < 37.54 and
M < 255 in K3 . In particular lem:Xthree there includes Eisenstein inputs, with loss 7/18.
The other eight imaginary quadratic class-number-one rings were treated in [3]. Together
these give the nine conditional height bounds with the sharpened ninth entry above. We use
the cover and metric of [1], the dyadic substitutions of [3] and the simultaneous choice and
stability argument of [4]. The changes here are a profile of orders 1, 2, 1, a local test that uses
the first singleton before the two layers, and a separate analysis of the ramification-index-four
places. The new profile reduces the worst Eisenstein losses at two and three to 7/92 and 7/23.
We give the comparison in detail because the profile also changes the global constant and the
main slope.

2

Normalization and the choice of a term

The standard cyclotomic basis and splitting theorems [6, Chapter 2] give OK = Z[ζm ] and the
discriminants in Table 1. For m = pa r, p ∤ r, the local indices are e = φ(pa ), f = ordr (p) with
f = 1 at r = 1. In particular the pairs (e, f ) are
m
2
3

3

5

8

12

(1, 2) (1, 4) (4, 1) (2, 2)
(2, 1) (1, 4) (1, 2) (2, 2)

and 5 has (4, 1) in K5 . The quartic field data can also be checked in [5]. A split rational prime
will always be counted with local weights.
Choose a finite Galois field E/Q containing all the elements used in the global construction.
At v | p put nv = [Ev : Qp ]/[E : Q] and v = − log | · |v / log p, so v(p) = 1. Over p in K the
weights sum to ep fp /D and v(X) = ordp (X)/ep for X ∈ K × . Factoring (X) gives
X
p,v|p

nv v(X) log p =

log |NK/Q X|
2 X
log |σi X|.
=
D
D i

(2)

The finite projective maxima of T are one. Thus (1) is invariant under common units. In
degree four H = 12 log(M1 M2 ) and |NX| = |σ1 X|2 |σ2 X|2 . For uniform formulas repeat the
unique place of K3 twice.
Lemma 2.1. Select a term of maximal absolute norm and write the equation as A = B + C
with this term measured, changing signs
as necessary. For ai = |σi A|/Mi , one has a1 a2 = 1 if
√
m = 3, and otherwise a1 a2 ≥ (3 − 5)/2 > .3819.
Proof. Maximizing norm maximizes the product of the normalized magnitudes. If the leaders
at the two places are distinct, the rows of magnitudes can be written
(1, y, u), (x, 1, v), with
√
u ≥ 1 − y, v ≥ 1 − x by the triangle inequality. If x, y < r = (3 − 5)/2, then uv > (1 − r)2 = r.
A common leader gives product
one. Equality at r occurs already in the real subfield of K5
√
2
for 1 + ϕ = ϕ , ϕ = (1 + 5)/2.
2


3

The spectral inequality on the fibre

Write a, b, c for the normalized magnitudes at a single embedding. Take i2 = −1, ρ = ω − ω 2 ,
so ρ2 = −3. The twelve marks of the cover X in [1, Section 3] are
t4 = −B/C,

U3 = i

1+t
,
1−t

L(U ) = (1 − U, ω − ω 2 U ).

PU = [L(U )],

(3)

All are distinct. They avoid the flags Pτ , τ 6 = 1, since t avoids 0, ∞, ±1, ±i. For the height h
of [2, Section 2] take finite sup norms and the archimedean row norm ∥xL∞ ∥2 given by
!

2
L∞ LT
∞ = √

1 1/2
,
1/2
1
3

det L∞ = 1.

Then (1, ω) and (1, ω 2 ) are orthogonal with squared norm
flags and their positive heights Sj .
j

τ3

primitive rows

√

3. Substitution gives the rational

Sj

0 1
(0, 1), (1, −1), (1, 0) (log 2)/2 − (log 3)/4
1 −1 (2, −1), (1, 1), (1, −2) (log 2)/2 + (log 3)/4
Put e(U ) = min(1/2, v(1 − U )) for integral U at three, and zero otherwise. The minimum
entry valuation of L(U ) is min(0, v(U )) + e(U ), by subtracting ω 2 times its first entry from its
second. The determinant against a flag, after removal of both minima, has valuation
v(U − τ ) − min(0, v(U )) + v(ρ) − e(U ) − e(τ ).

(4)

For positive contact this equals v(s) for PU = [α + sβ], with α the primitive flag and α, β an
integral unimodular basis.

3.1

Mean height

Let a bar denote the arithmetic mean over all twelve marks. Set

b2 = min{v(1 + t), v(1 − t)} − min(0, v(t)),

δv =



b2 /3


e(U )



0

p = 2,
p = 3,
p > 3.

Write Zq (y) for the unique positive root of Z 3 = 3yZ + q for q > 0, y ≥ 0, and define
x± = b + c ±

q

(b + c)2 − a2 ,

√
√
q = 2( b + c),

R(a, b, c) = 14

X

1/3

log Zq (x± ).

±

Lemma 3.1. With Ri = R(ai , bi , ci ) one has
h(PU ) =

X
H
log 3 R1 + R2
+
+
−
nv δv log p,
12
4
2
p,v|p

Ri < .4008.

Proof. Use µL(U ) with µ3 = 1 − t. The cubic numerators 1 − t, i(1 + t) give minimum entry
valuation
min(0, v(t))/3 + δv = −v(C)/12 + δv by primitivity. At infinity the squared norm
√
is 3(|1 + t|2/3 + |1 − t|2/3 ). By (2) combine the term for C separately at each embedding.
Removing (log Mi )/12 + (log 3)/4 leaves 21 log Y , with
Y = c1/6 (|1 + t|2/3 + |1 − t|2/3 ),
3

Y 3 = q + 3(c|1 − t2 |2 )1/3 Y.


The two arguments c|1 ± t2 |2 have sum 2(b + c) and product a2 . Each occurs six times,
independently of the Galois orbits on the fibre.
For the estimate we recall the monotonicity argument of [1, Section 3]. The inverse
2
(Z − q/Z)/3 on Z ≥ q 1/3 is increasing and convex, so F (x) = log Zq (x1/3 ) is increasing and
concave. Increasing a at fixed b + c, q brings the two arguments closer at fixed sum. Increasing
b + c at fixed a, q spreads their logarithms at fixed sum of logarithms. This too increases the
sum of values, since xF ′ (x) = (Z 3 − q)/(3(2Z 3 + q)) is increasing. The root increases √
with q.
Thus first increase b, c to one and then a to one. At (1,
1,
1),
the
two
cube
roots
of
2
±
3 are
√
below 1.55114, .64470, respectively, using 1.73205 < 3 < 1.732051. Substitution bounds the
two Z’s by 2.50061, 1.98681, giving the claim by Section 7.

3.2

Changing the profile

At every frequency with positive order use the same mark P = PU . Our profile, its mass and
logarithmic integral are
Z

a(z) = 1[1,9/2) (z)+1[4/3,4) (z),

R=

23
dz
a(z) 2 = ,
z
18

Z

B∗ =

a(z)

dz
= log(27/2). (5)
z

The argument z distinguishes the profile from a normalized magnitude. We chose the lower
double endpoint 4/3 so that multiplication by three takes it to the upper endpoint four.
Thus at three the double interval never meets a translate of itself, while the initial singleton
constrains a double slot. At two the tail above four creates an additional singleton on a short
interval of base frequencies. At each finite place choose a rational flag with weight wv log p,
where wv ≥ 0, finitely supported. Choices can depend on P . Denote its height by Sv . Let Dv
be the integrated pivot sum of [2, Section 2] before scalar subtraction, divided by log p. Use
gains with finite support satisfying
Rgv ≤ Dv − wv Sv ,

Rgv ≤ wv B∗ /2.

(6)

Proposition 3.2. Assume the spectral input of Theorem 1.1. If H ≥ 30, then for each mark
P
p,v|p nv gv log p < h(P ) − .33454.
Proof. First suppose the data are stable, meaning no line carries more than half of R + W , with
P
W = nv wv log p. Flag masses are nv wv log p and R is distributed equally over the conjugates
of P . Apply thm:E. For a nonrational mark, thm:W-stability gives the same bound at
arbitrary weights, since max(Sv , −B∗ /2) = Sv . For a rational mark and an overweight flag,
use the second assertion of thm:W-stability. The flag differs from the mark. Its determinant
contact integral is at most R(h(P ) + Sv ) by the product formula and the determinant bound
at infinity. Its mass exceeds R, so its charge covers RSv . The excess term has nonpositive
sign. This is the rational-mark argument of [4].
In these cases the resulting upper bound is h(P ) + Φ, where 2RΦ = CP + D+ + C 0 . We
detail the evaluation. Write F (x) = x log x, F (0) = 0, Γ = γ + log(2π). In reciprocal frequency
the intervals (l, h, w), with w now denoting the order, are
(2/9, 1/4, 1),

(1/4, 3/4, 2),

(3/4, 1, 1).

The same-interval terms in CP are 12 w2 [F (h) − F (l) − F (h − l) − (h − l)Γ]. For each pair
h ≤ s with second interval (s, t, v) add − 12 wv[F (t − l) − F (s − l) − F (t − h) + F (s − h)].
Reflection with the upper sign gives for every ordered pair, including repetitions, 14 wv[F (h +
t) − F (h + s) − F (l + t) + F (l + s)]. These are the two kernels of [2, Section 2] integrated using
P
F ′′ (x) = 1/x. The scalar overlap at q = pk > 1 contributes log p times wv |[l, h] ∩ [s/q, t/q]|.

4


Only q = 2, 4, 3 contribute, with coefficients 29/36, 1/36, 2/9. Reinstating half the scalar
contact gives
368Φ = 100 log 2 + 626 log 3 − 160 log 5 − 88 log 11 + 34 log 17 − 38 log 19 − 164Γ.

(7)

Section 7 verifies Φ < −.33454.
It remains to consider an overweight rational mark. Here W < R. By (6) the gain sum
is at most B∗ /2 < log 4. With h0 (x) the usual absolute log sup height of [1 : x], the metric
identity and the possible extra minimum 1/2 at three give h0 (U ) ≤ h(P ) + (log 3)/4. Inverting
(3) gives
t = (U 3 − i)/(U 3 + i),

h0 (t) ≤ 3h0 (U ) + log 2,

H ≤ 4h0 (t) + log 2.

The two costs come from the triangle inequality at infinity, first for the fractional linear map,
then for adjoining B + C. At H ≥ 30 this implies h(P ) − .33454 > log 4.

4

A singleton followed by two layers

We give the local calculation in units of log p. The construction and the two-double-layer
estimate are from [1, Section 4]. We include the common-kernel details to specify how we
combine the three frequencies.

4.1

Local coefficients and isolated tests

Let A = W (OC♭p ) be the Witt ring with Frobenius φ, evaluation ϑ, and kernel generated
by ξ = p − ⟨p⟩. A bracket denotes a Teichmüller lift of compatible p-power roots. Thus
k
ϑφk ⟨x⟩ = xp , and brackets divide according to valuation by coordinatewise division. In
A[1/p]/(ξ 2 ) write the algebraic lift of s as ⟨s⟩ + ξ∂s, where the coefficient is read by evaluation
in Cp . Use inverse brackets if needed. For compatible brackets products obey the product
rule. Changing roots alters ∂log x = (∂x)/x by an integral element, since the bracket ratio
belongs to 1 + ξA. For integral arguments satisfying a polynomial relation over Zp , its formal
differential evaluated with ∂ is integral. Indeed the polynomial on brackets belongs to ξA,
whereas the algebraic lifts satisfy the relation modulo ξ 2 . This allows the quotient rule modulo
integral error for unit denominators.
Unramified integers have integral coefficient by simple-root lifting. In a tame field of index
e0 ,
v(∂log x) ≥ −1

(x ̸= 0),

v(∂x) ≥ max(−1 + 1/e0 , v(x) − 1)

(x integral).

(8)

Indeed the derivative of an Eisenstein polynomial at a uniformizer has valuation 1 − 1/e0 . Use
the integral power basis over the unramified subfield, then factor off uniformizer powers for
the logarithmic assertion. With the fixed bracket ∂p = 1.
Write z = pk u, 1 ≤ u < p. For each u use one common column with flag coordinates in
T A, T −1 A for a bracket of valuation uwv /2. Start with rational shifts and use continuity of
the pivots as in [2, Section 2]. At slot k apply φk to the column and pair with the primitive
lifted row. Read evaluation, then at order two the coefficient of ξ on the kernel. A pivot is the
minimum valuation of a nonzero output, imposing every earlier kernel condition. Sum the
pivots with factor p−k and integrate against du/u2 to obtain Dv .
For an integral chart s with v(s) ≥ c0 ≥ 0, v(∂s) ≥ d0 , d0 ≤ c0 , dropping conditions from
other slots gives the admissible gain
1
Ij (c0 , d0 , w) =
R

Z 9/2
1

5

!

dz
Ia(z) (wz) 2 − wSj ,
z

(9)


where in the integrand the two functions are
I1 (x) = min(x/2, c0 − x/2),

I2 (x) = min(x, d0 , 2c0 − x).

Indeed after removing φk (T −1 ) the row on two integral coordinates is (⟨r⟩, se), with x = v(r) =
wz, and we enlarge the inputs to arbitrary integral coordinates. If x ≤ v(s), the lower kernel has
y1 = −⟨s/r⟩y2 +ξy, so the second reading is rϑ(y)+∂s ϑ(y2 ). Otherwise use y2 = −⟨r/s⟩y1 +ξy.
The first pivot then equals v(s) and the next is at least min(v(s), v(∂s) + x − v(s)). Restoring
the common factor subtracts x/2 per layer. Both tests respect the second bound in (6).

4.2

Zero weight and consecutive slots

A word such as 121 specifies slot orders in increasing frequency. Write s in any integral
unimodular chart, Ds = ∂s, l = max(0, −v(Ds )). Use a star for evaluation. All the following
pivots are at zero weight, so changing the integral basis does not affect the lattice.
Lemma 4.1. For the word 12 the sum of the two upper pivots, before the factor 1/p, is at least
min{1, v(s − sp ), 1 − l}.
For 21 the upper pivot is at least min(1, pl). In particular, at p = 2, if v(s) ≥ 1/2 and
0 ≤ l ≤ L, L ≥ 1, the word 121 contributes at least (1 − L)/2 + 1/4 against du/u2 .
Proof. For 12 the lower pivot is zero. Its kernel imposes y1 = −⟨s⟩y2 + ξy. Set
Y = φy,

V = φy2 ,

as = ⟨s⟩ − ⟨s⟩p ,

b = φξ = b0 + ξ,

b0 = ⟨p⟩ − ⟨p⟩p .

The upper output is bY + (as + ξDs )V . Write α = v(s − sp ). The first pivot is at least
min(1, α) since v(b∗ ) = 1. On its kernel v(V∗ ) ≥ (1 − α)+ , where x+ = max(x, 0). The term
bY + as V divides by ξ integrally. Thus the second pivot is at least min(0, (1 − α)+ − l), giving
the asserted minimum. When s = sp the same argument uses Y∗ = 0.
For 21 the second lower equation is y∗ = −Ds y2,∗ . In particular v(y2,∗ ) ≥ l. For integral X
one has v((φX)∗ ) ≥ min(1, pv(X∗ )) by subtracting ⟨X∗ ⟩ before applying Frobenius. This gives
the required lower bound on the first reading b∗ Y∗ + as,∗ V∗ . For 121 apply this last argument
to the middle and upper slots, retaining the earlier constraints. Indeed after a Frobenius shift
their columns form a subset of the same integral lattice. The middle pivots and last pivot
together contribute at least
1
1
2 min(1/2, 1 − l) + 4 min(1, 2l)

≥ (1 − L)/2 + 1/4.

For l ≤ 1/2 the first term already gives 1/4. This use of the actual l avoids assuming a positive
final pivot when only an upper bound on l is known.
Lemma 4.2. At p = 2 the word 22 contributes at least min(0, (2 − 3l)/2) against du/u2 .
Proof. The lower pivots sum to at least −l. For l ≤ 1/2 the first upper pivot is at least 2l and
Ds V∗ is integral on the kernel. This suffices. Otherwise use the second lower equation to write
y2 = −⟨1/Ds ⟩y + ξz0 , giving V = −hY + bZ, h = ⟨1/Ds ⟩2 , Z = φz0 . The first upper pivot is
at least one. On its kernel
b∗ (Y∗ + as,∗ Z∗ ) = as,∗ h∗ Y∗ .
The part b0 (Y + as Z) − as hY has zero evaluation and is divisible by ⟨2⟩, hence by ξ⟨2⟩ since
ϑ(⟨2⟩) ̸= 0. The remaining coefficient is Y∗ +as,∗ Z∗ +Ds V∗ , of valuation at least min(2l−1, 1−l).
Adding the weighted pivots proves the result.

6


Proposition 4.3. Suppose v(∂s) ≥ −L. The following costs are admissible, meaning one can
take the negative cost as gv .
p

L

2
L≥1
2
L≥1
2
2/3
3
1
3
1/2
p>3 L≥0

condition

cost

v(s) ≥ 1/2
any
any
v(s) ≥ 1/2
v(s) ≥ 1/2
any

D(L) = (L/2 − 29/72)/R
D′ (L) = (L/2 − 3/8)/R
0
7/23
5/46
L/(2R)

Proof. The base intervals, with endpoints immaterial, are
2 [1, 9/8) : 121 [9/8, 4/3) : 12 [4/3, 2) : 22
3 [1, 4/3) : 12 [4/3, 3/2) : 21 [3/2, 3) : 2
At two the base masses are 1/9, 5/36, 1/4. Lemmas 4.1 and 4.2 give (1−L)/8+1/36+(2−3L)/8
before division by R. Without contact, discard the 1/36 by using only nonnegativity of the
final singleton. At L = 2/3 each word gives at least zero. At three the masses are 1/4, 1/12, 1/3,
giving at least
min(1/2, 1 − L)/12 + min(0, 1 − 3L)/36 − L/3
before division. Here the middle term includes the lower two pivots of 21. For p > 3 the double
interval has mass 1/2. All stated gains are nonpositive as required by (6).

4.3

The slope and the comparison

Put G = .10582, T0 = .11535, ∆ = G − 1/12 = 3373/150000. Write Ij for the gain in (9). We
use the following strict lower bounds, proved in Section 7.
c0

d0

w0

w1

I0 >

I1 >

4
3 1.688 1.283 1.163844 .529305
1
1
.436 .331 .312623 .148786
5/2 3/2
1
.639176
7/2 5/2
9/8
.444982

(10)

Each isolated minimum is superadditive in contact, derivative bound and weight, being a
minimum of linear functions. Hence an increase of h ≥ 0 in both bounds on one quarter of
each flag type adds at least hT0 to the mean gain. Add h times the weights in the second row
to the respective weights. This procedure starts from isolated tests, including the isolated test
at weight zero. We never add such an increment to a paired test.
Define λv = Gv(A) − gv + δv . For H ≥ 30, averaging Proposition 3.2 and using Lemma 3.1
and (2) gives
∆H <

X
R1 + R2 G
log 3
− log(a1 a2 ) +
− .33454 +
nv λv log p.
2
2
4
p,v|p

(11)

Indeed the target sum on A is G(H + 12 log(a1 a2 )). At almost all places the mark is unramified
in an integral chart and weight and gain zero suffice. In what follows a positive normalized
valuation is denoted by b locally. At most one term has positive valuation.

7


5

Odd places

Away from three the matrix of L has unramified entries and unit determinant. Any nonpositive
lower bound for v(∂U0 ), with U0 the integral choice of U, 1/U , passes to a chart by division by
a unit coordinate.
Lemma 5.1. For p > 3 we may take λv ≤ 0 except above five in K5 , where λv ≤ 27/92.
Proof. Both extractions are tame. With three units the extractions are unramified over the
base, since 1 − t4 is a unit. Thus (8) allows L = 0 or 3/4, respectively. With B or C divisible
take V = t or 1/t with v(V ) = b/4. Then U 3 = ±i(1 + V )/(1 − V ) is a unit and L = (1 − b/4)+
suffices. Here b ≥ 4 or b ≥ 1, respectively. Apply Proposition 4.3.
If A is divisible, the identity 1 − t4 = A/C puts one root at depth b from each of
1, −1, −i, i. On the first half v(U0 ) = b/3, so use L = (1 − b/3)+ . On the other two quarters
the fractional linear map has unit derivative and sends −i, i to 1, −1. Each cube root has
contact b with a flag. Take c0 = b, d0 = b − 1 by (8). For b ≥ 4 the mean gain is at
least (1.163844 + .529305)/4 + (b − 4)T0 > bG. In the ramified case start at b = 1 on
both quarters with the isolated test at zero weight. For every b ≥ 1 the loss is at most
G + 1/(6R) + (b − 1)(G − T0 ) < 27/92.

5.1

The tame base and the wild cubic

In K3 take π = ω − 1, so π 2 + 3π + 3 = 0 and 3 = −ω 2 (1 − ω)2 . The derivative 2π + 3 = ρ has
valuation 1/2. Thus the base ramification is tame at three. The cube root on the cover can
introduce wild ramification.
Lemma 5.2. A unit of Z3 [ω] is a cube precisely when it is congruent to 1 or −1 modulo π 4 .
Suppose A, B, C are units here. If B/C ̸≡ 1 mod π 2 , then the cubic extraction in (3) is totally
wildly ramified over the unramified extension containing t, i. If B/C ≡ 1 mod π 2 , the loss is at
most 5/46.
Proof. The six units ±1, ±ω, ±ω 2 represent all six invertible classes modulo π 2 , by their
pairwise differences. The remaining factor 1 + 3y has cube 1 + 9(y + 3y 2 + 3y 3 ), and the
parenthesis maps onto the local integers by simple-root lifting. This proves the criterion.
Since the residue field is F3 , B/C ≡ 1 mod π. Lift the residue of t to the root t∗ of t4∗ = −1
in an absolutely unramified field. Then v(t − t∗ ) = v(B/C − 1) with infinity allowed. The
same depth holds for r(t) − r(t∗ ), where r(t) = i(1 + t)/(1 − t). Both values are units. In
the first case this depth is 1/2. In any unramified extension of the local base every unit is
congruent modulo π to a Teichmüller unit in the absolutely unramified part. Cubing makes
the congruence valid modulo π 2 . An absolutely unramified integer of the same residue as r(t∗ )
differs from it by valuation at least one. Thus r(t) cannot acquire a cube root by unramified
extension. The irreducible cubic has ramification index three.
In the second case t = t∗ + 3y with y integral in a tame extension of index two. By the
polynomial rule and (8), ∂t and ∂r(t) are integral. The chart calculation below gives the
stated cost.
Proposition 5.3. At p = 3 the loss is at most 7/23 for m = 3, 12, and at most 5/46 for
m = 5, 8.
Proof. If U0 does not reduce to one, take the ratio of the second coordinate of L(U ) to the first,
minus one. This is a unimodular chart s with v(s) ≥ 1/2, since both ω, ω 2 are one modulo π.
Its derivative with respect to U0 is ±ρ/(1 − U0 )2 , so
v(∂s) ≥ min{−1/2, 1/2 + v(∂U0 )}.
8

(12)


The first term comes from the two coefficients in L. Thus v(∂U0 ) ≥ −3/2, −1 respectively
suffices by Proposition 4.3. In particular this proves the last assertion of Lemma 5.2, since
division by 3U 2 costs one unit of valuation.
With all terms units t4 reduces to neither zero nor one. The fourth roots are unramified
over the base, and U 3 cannot reduce to one since that would require t ≡ −i. Then v(∂(U 3 )) ≥
−1/2, 0, respectively. This includes the larger residue fields. With B or C divisible, use V of
valuation b/4 as in Lemma 5.1. Here U 3 reduces to ±i and v(∂V ) ≥ b/4 − 1. Since b ≥ 2, 4,
respectively, the same bounds apply. In both cases divide by 3U 2 .
Now let v(A) = b > 0. On the half over t ≡ ±1, U03 lies in a tame field with valuation
b. Dividing its logarithmic coefficient by three yields v(∂U0 ) ≥ b/3 − 2. This suffices in (12).
On the quarters over −i, i put j = 0, 1, respectively, and η = (−1)j . There (ηU )3 = 1 + q0 ,
v(q0 ) = b. Over the tame field containing the fourth roots and ρ, put x = (ηU − 1)/ρ. Then
x3 − ρx2 − x = q0 /ρ3 .
The right side has positive valuation. The reduction has derivative −1, and the root lifting
zero has valuation b − 3/2. Multiplying U by cube roots of unity gives all three choices in the
same tame field, each at depth b − 1 from a vertex. Thus (4) and (8) give
c0 = b − 3/2 + j,

d0 = c0 − 1,

e(U ) = (1 − j)/2.

In the ramified case start these quarters at b = 2 using isolated weight zero, with gains
−1/(4R), 0. In the unramified case start at four using the last two rows of (10). The respective
losses are at most
2G + 7/46 − (1/2 − 1/(4R))/4 + (b − 2)(G − T0 ) < 7/23,
4G + 5/92 − (1/2 + .639176 + .444982)/4 + (b − 4)(G − T0 ) < 5/46.

6

Dyadic estimates

We first record bounds over the local base and its unramified extensions. For integral u and
nonzero x we use

v(∂u) ≥ −J,

v(∂log x) ≥ −L,

m 3, 5

12

J
L

1
2
3/2 9/4

0
1

8
(13)

For K12 use i − 1, with polynomial X 2 + 2X + 2, over the unramified part. For K8 use ζ8 − 1,
with Eisenstein polynomial (1 + X)4 + 1. The derivatives have valuations one and two. The
integral power basis gives J, and factoring off uniformizer powers gives L. In the ramified
bases, when v(x) ∈ Z one can use J in place of L by writing x = 2k u for a unit u. Separately
v(∂i) ≥ −1 from i2 = −1.
Proposition 6.1. At two one can take

λv ≤



7/92


43/92



307/368

m = 3, 5,
m = 12,
m = 8.

Proof. We separate cases according to the valuation of the measured term.
9


The measured term is a unit. Here write b = v(BC) ≥ 0, and V = t or 1/t with
v(V ) = b/4. Both 1 ± V are units. Indeed at b = 0 one has t4 ̸≡ 1, since A/C is a unit. In the
inert Eisenstein case the three residues of the signed terms are then the three distinct nonzero
elements of F4 . The same unit test works over F16 and over the ramified base of K12 with
residue field F4 . In K8 the residue field is F2 , so b = 0 cannot occur.
We have b2 = 0. If v(∂log(V 4 )) ≥ −L′ , compatibility gives v(∂V ) ≥ b/4 − 2 − L′ . In
U 3 = ±i(1 + V )/(1 − V ) the derivative of the quotient recovers a factor two. Moreover this
unit differs from one by valuation at least 1/2, using v(1 ± i) = 1/2. Thus some cube root of
unity is at depth at least 1/2 from U , since their residues are distinct. Its flag gives v(s) ≥ 1/2,
and cubing has unit derivative. The cost is therefore D(max(1, 1 + L′ − b/4)). The worst cases
are
m
(b, L′ )
upper bound for the argument
cost
3, 5
(0, 0) or (b ≥ 4, 1)
12
(0, 1) or (b ≥ 2, 3/2)
8 (1, 2) or (b ≥ 5/4, 9/4)

1
2
47/16

7/92
43/92
307/368

The integral valuation improvement at b = 1 matters in the last row.
Measured valuation below two. Only K8 occurs. Write b = v(A) ∈ {1, 5/4, 3/2, 7/4}.
All distances from t to fourth roots of unity have valuation b/4. Indeed their product has
valuation b and their pairwise separations have valuation at least 1/2. The smallest depth
must be less than 1/2, forcing equality of the four depths. Put
W = 2/(t − 1),

U 3 = −i(1 + W ),

b2 = b/4.

Use L′ = 2 at b = 1 and 9/4 otherwise. Differentiating t4 = 1 − A/C by the polynomial
rule gives v(∂t) ≥ min(0, b − L′ ) − 2. Factor W before taking logarithmic coefficients. Since
v(∂(t − 1)) ≥ min(0, v(∂t)), this gives
v(∂W ) ≥ 1 − b/2 + min(0, b − L′ ) − 2 ≥ −21/8.
Here the coefficient of ∂log 2 also satisfies the displayed bound after multiplication by W . Thus
U is a unit with the same lower bound, and λv ≤ bG + D′ (21/8) − b/12 < 307/368.
Measured valuation from two up to three. Only the two ramified bases occur. Following
[3], put
t2 = 1 + 2z,

z 2 + z = −A/(4C),

W = 2/(t − 1),

W 2 = D0 (1 + W ),

D0 = 2/z.

Both z’s lie in an unramified extension by simple reduction. Their sum and product give
0 ≤ s0 = v(z) ≤ b − 2 < 1. Since D0 has positive valuation, the quadratic first forces v(W ) > 0,
then
v(W ) = (1 − s0 )/2, v(2W − D0 ) = 1 − s0 , b2 = v(1 − t) = (1 + s0 )/2.
By (13), v(∂D0 ) ≥ 1 − s0 − L. The polynomial rule makes (2W − D0 )∂W − (1 + W )∂D0
integral, giving v(∂W ) ≥ −L. Again U 3 = −i(1 + W ) is a unit. Thus λv ≤ 3G + D′ (L) − 1/6,
within the stated bounds.
Measured valuation at least three. As in [1, Section 6] take t0 = 1 + 2z satisfying
z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).
The reduction has derivative one. At b = 3 its roots avoid zero and one. For b > 3 lift zero.
Thus in an unramified extension v(z) = b − 3 and 1 + z is a unit. For t = ±t0 the valuations
10


of 1 ± t are 1, b − 2, so b2 = 1. Here U0 has valuation (b − 3)/3 and logarithmic coefficient of
valuation at least −L, by factoring U 3 into i and a base element after unramified extension.
For unramified bases b ≥ 4, so v(∂U0 ) ≥ −2/3 and the cost is zero. Otherwise use D′ (L).
For t = ηit0 , η = ±1, we have b2 = 1/2 and
U 3 + η = −2z

i(1 + z) − ηz
.
1 + 2z(1 + z)

Both parts of the fraction are units, with logarithmic coefficient of valuation at least −L by
(13) and the polynomial rule. The same holds for −2z. Hence U 3 + η has valuation b − 2 and
logarithmic coefficient of valuation at least −L. Choose the unique τ 3 = −η reducing to U .
The other two factors are units with coefficients of valuation at least −L, since cubing at U
has unit derivative. The flag parameter is U − τ times a unit constant divided by a unit linear
expression in U , with unramified coefficients. The product rule after factorization therefore
gives c0 = b − 2, d0 = b − 2 − L.
Start at b = 3 on these two quarters with isolated weight zero and increment. The mean
correction over all marks is 1/4. For m = 3, 5 this gives λv ≤ bG − 1/4 − (b − 3)T0 < 7/92
since b ≥ 4. For m = 8, 12 the bound is
3G − 1/4 + D′ (L)/2 + (L − 1)/(4R) + (b − 3)(G − T0 ),
again within the stated limits.

7

The four budgets

Proof of Theorem 1.1. Write Lp for the corresponding entry in the loss table below and sm = 0
at m = 3, sm = .963/2 otherwise. By Lemma 2.1, − 12 log(a1 a2 ) ≤ sm . Since the weights over
each rational prime sum to one, Lemma 5.1 and Propositions 5.3 and 6.1 give for H ≥ 30
∆H < .4008 − .33454 + Gsm + L2 log 2 + (1/4 + L3 ) log 3 + L5 log 5 ≤ Bm .

(14)

The last column uses the upper endpoints specified below.
m

L2

L3

L5

Bm

3
7/92
7/23
0
418607357/575000000
5
7/92
5/46 27/92
953445941/920000000
0
8018942941/7360000000
8 307/368 5/46
12 43/92 7/23
0
1207726129/1150000000
In each case Bm < ∆hm and 30 < hm < bm log 2 by integer multiplication. Thus all four
comparisons have strictly negative coefficient −3373/150000 on moving the height to the right.
In particular ramification changes the additive budget without changing that coefficient.
Rational enclosures. Reduce a positive log argument by powers of two to 1 ≤ x ≤ 2.
Integration of the geometric series with y = (x − 1)/(x + 1) gives
0 ≤ log x − 2

12
X
y 2k+1
k=0

2k + 1

≤

2y 27
.
27(1 − y 2 )

For 2, 3, 5, 11, 17, 19 the floors of 108 log x before reduction are respectively
69314718, 109861228, 160943791, 239789527, 283321334, 294443897.
11


Those for 2.50061 · 1.98681 and 10000/3819 are 160306503, 96259648. Add one for the ceilings.
P
For γ use the lower bound 100
k=1 1/k − log 100 − 1/200. Indeed the corresponding sequence
increases to γ by the trapezoid inequality for 1/x. For π use Machin’s identity 16 arctan(1/5) −
4 arctan(1/239) with eight and five terms respectively of the alternating series. This gives
π > 3.1415926 and Γ > 2.41508, sufficient in (7). The kernel calculation rounds the harmonic
and arctangent terms down at scale 1012 , allowing one unit for each subtracted term. For the
log series it rounds down at 1013 , allowing thirteen units plus the geometric tail.
Integrated gains. For every used weight in (10), 4/3 ≤ d0 /w ≤ (2c0 − d0 )/w ≤ 4. These are
the two breakpoints in the double interval. The singleton at the left contributes w log(4/3)/2,
the one at the right contributes c0 (1/4 − 2/9) − w log(9/8)/2. Thus
RIj = w

1
d2 (2c0 − d0 )2
log 0
− Sj
2
24w4

!

+ 2w −

17c0
.
36

In row order, reading left to right, the floors of 108 times the log in this formula are
14386898, 124124222, 14239831, 124449378, 13840232, 119155028.
Using these lower endpoints and upper bounds for Sj proves (10). The verifier also integrates
the lower envelope directly by partitioning at all intersections of its lines.

8

An exact projective search

We now drop the spectral hypothesis.
p These rings are principal ideal domains. In degree four
2
4
the Minkowski bound (4/π) (4!/4 ) |disc K| is below two for m = 5, 12, and below three for
m = 8, where the unique ideal of norm two is generated by 1 − ζ8 . The quadratic bound is
below two as well.

8.1

Units and the finite box

In K3 the form N (a + bω) = a2 − ab + b2 satisfies 4N = (2a − b)2 + 3b2 , giving precisely the
six units of Lemma 5.2. A nonunit 4-full element has norm at least 34 because two is inert.
Thus two unit terms force a third unit, as the norm of their sum is at most four. Dividing by
the first unit, the second has real part −1/2, giving the asserted single class at every height.
In degree four write z = ζm , t = z + z −1 and use the positive root for the first place.
Write x = (a, b, c, d) for a + bz + cz 2 + dz 3 . If U = a2 + b2 + c2 + d2 , V = ab + bc + cd,
W = ac + bd, Y = ad, direct multiplication gives the following data. The unit u has
ε = |σ1 u| > 1.
m

t2

xx̄

u

ε2

5 1 − t U − W − Y + (V − W − Y )t 1 + t 2 + t
8
2
U + (V − Y )t
1 + t 3 + 2t
3
U +W +Vt
1+z 2+t
12

|µ(K)|
10
8
12

Here µ(K) is generated
by z, −1. In particular the twelfth-root row uses a complex unit. Its
q
√
√
absolute value is 2 + 3. Using only 2 + 3 as a generator would double the logarithmic
step.
Multiplication by u multiplies the ratio of the two moduli by ε2 . Balance a nonzero element
so that
ε−1 ≤ |σ1 x|/|σ2 x| < ε.
(15)
12


There is exactly one such exponent. At absolute norm at most n, the trace of xx̄ for a balanced
√
√
element is at most 2(ε + ε−1 ) n ≤ 6 n. The traces in order are
5U − (a + b + c + d)2 ,

2U + 2((a + c)2 + (b + d)2 ).
√
Consequently each squared coordinate is at most 6 n/λ for λ = 1, 4, 2, respectively. At n = 1
direct enumeration in these boxes gives just the displayed torsion groups in the window. For
reproducibility take each coordinate from −r to r, with r = 2, 1, 1, test Nx = 1 and (15) after
squaring, and retain the lexicographically least multiple by ±z j . There is one representative
in each case. This proves that u and the listed roots generate all units.
All real comparisons
use pairs in Z[t]. If t2 = A + Bt then the sign of a + bt is the sign of
√
2
2a + Bb + b B + 4A, found by comparing squares when the signs differ. To canonicalize a
triple apply (15) to the ratio M1 /M2 , sort the terms and take the least sorted triple over all
common torsion factors. For K3 only the finite action is needed.

8.2

4U,

Completeness of the enumeration

Proof of Theorem 1.2. Let B denote the multiplicative cutoff and put N = B D . Each term
has absolute norm at most N . Every full element is of the form
unit · x44 x55 x66 x77 ,

xi ∈ OK \ {0}.

(16)

Indeed each exponent at least four can be written as a multiple of four plus one of 4, 5, 6, 7.
Factorization proves both directions. Enumerate the bases for xi to norm
⌊N 1/i ⌋ in the
p
preceding boxes modulo units. For K3 the bound on each coordinate is 4n/3. Multiply in
descending order of i, discarding products of norm greater than N and reducing modulo units
after each step. An independent check compares the multiplicities by norm with the truncated
P
product over prime ideals having local factors 1 + j≥4 X j , where X j contributes norm (Np)j .
The splitting data of Section 2 give every factor with Np ≤ N 1/4 .
Fix as anchor x a term of maximal norm, replacing the whole triple by a common unit
multiple so x is its chosen representative. By Lemma 2.1, M1 M2 ≤ 3|σ1 x| |σ2 x|. Since
Mi ≥ |σi x|, the ratio of the maxima in either direction is at most 3ε < 9 in degree four.
Hence Mi2 ≤ 9B 2 . From every balanced representative generate all associates satisfying this
latter box. Indeed both coordinates start within it, and one increases monotonically in either
direction along the unit powers. Include every torsion multiple. For K3 the full disk already
contains them all.
Sort these elements by norm. For each anchor find y, z of norm at most |Nx| with
x + y + z = 0. For a coordinate bound C in the list, evaluation of a vector as digits in base
3C + 1 detects a zero sum exactly. Reduction modulo the base and induction recover each zero
digit. The integer routine uses an index modulo 224 after multiplication by an odd number. It
retains all collisions, tests the full signed sum, and includes y = z. Each packed integer has
magnitude below 1030 , checked before addition in signed 128-bit arithmetic.
To check primitivity it suffices to check x, y. For each rational prime dividing both norms
require gcd(Φm , x, y) = 1 in Fp [X], interpreting the vectors as polynomials. This detects
precisely the absence of a common maximal ideal even at ramified primes, by reduction of
Z[X]/(Φm ). Finally test M12 M22 ≤ B 4 in the ordered quadratic field, or N (x) ≤ B 2 for the
Eisenstein anchor, and canonicalize. These loops give
m full ideals elements in the list classes
3
5
8
12

2403
3346
8530
3783

14418
285110
317480
284100
13

1
7
7
5


The complete output is the unit triangle and Table 2. The exact
final test is essential. For
√
4
example in the first K8 row M = 3424301953 + 2413094652 2, greater than all three term
norms.

Table 2: Quartic classes through 212 . Entries are power-basis vectors of the first two signed
terms. The third is their negative sum. A star denotes at least two unit terms.
m

T1

T2

5

(−81, −81, −81, −81)
(−14, −9, −6, −8)
(−10, −10, 0, −5)
(−9, −8, −14, −6)
(−1, −1, −1, −1)
(−1, −1, −1, −1)
(−1, −1, −1, −1)

(1, 1, 1, 1)
(0, 3, −2, 3)
(5, 5, 0, −3)
(3, 3, 0, −2)
(0, 0, 1, 0)
(0, 1, 0, 1)
(0, 1, 1, 0)

(−173, −81, 0, 81)
(−11, −1, 11, 0)
(−8, 0, −8, 0)
(−4, 0, −4, 0)
(−2, 0, −2, 0)
(−2, 0, 0, 0)
(−2, 0, 0, 0)

(0, 162, 0, −162)
(0, 2, 0, 0)
(4, 0, 4, −7)
(2, −3, 2, 0)
(1, −1, 1, 0)
(1, −1, 0, 1)
(1, 0, 0, 0)

(−9, 0, 0, 0)
(−4, 0, 0, 0)
(−1, 0, 0, 0)
(−1, 0, 0, 0)
(−1, 0, 0, 0)

(1, 0, 0, 0)
(2, −2, 0, 1)
(0, 0, 1, −1)
(0, 0, 1, 0)
(0, 1, 0, −1)

8

12

8.3

M4

∗
∗
∗

814
114
56
114
2+t
2+t
5 + 3t

∗
∗
∗
∗

3424301953 + 2413094652t
310
214
577 + 408t
64
17 + 12t
16

∗
∗
∗
∗

94
44
2+t
1
2+t

∗

Two unit terms at arbitrary height

Proof of Theorem 1.3. The quadratic case was proved above. In degree four divide by a unit
term and interchange the two units if necessary. The result has the form
(1, τ uk , Z),

τ ∈ µ(K),

k ≥ 0,

Z = −1 − τ uk ̸= 0.

Since M1 ≥ εk , M2 ≥ 1, Theorem 1.1 requires (ε2 )k < 24bm . Successive multiplication in Z[t]
gives the strict integer cutoffs below.
Two ordinary integers must be 4-full. One is |NZ|, since each rational prime exponent is
a sum of residue degrees times ideal orders. The other is the gcd of the four coordinates of
Z with all primes dividing m stripped off. Indeed for p ∤ m the order of this gcd at p is the
minimum of the orders at the primes above p, by unramifiedness. The second test is useful
when the norm is itself a fourth power.
We reject an integer with a prime of exponent one, two or three. We first try a supplied
list of 34 primes and then divide out the successive primes through 200000. Once p8 exceeds
the remaining integer, a 4-full remainder greater than one would be a single prime power of
exponent at least four. We therefore reject if no such exponent gives an exact integer root.
This test is only necessary. At exhaustion of the trial list we keep any undecided case. Each
supplied prime is checked recursively by trial division below 1000 and otherwise by a complete
factorization of p − 1 and a witness a satisfying
ap−1 ≡ 1 mod p,

gcd(a(p−1)/q − 1, p) = 1
14

(q | p − 1, q prime).


The order of a modulo any prime divisor of p must then be p − 1, proving primality. The exact
sieve gives
classes
m k below surviving pairs |NZ|
5
8
12

194
111
144

12 1, 15625
4 16, 64, 1024
14 1, 16, 256

4
4
4

For the survivors test the balanced generator of Z against (16) through the largest remaining
norm. For example norm 16 in K12 corresponds to order two at the unique prime of norm four
and fails. Canonicalization gives precisely the starred rows. The finite exponent computations
are unconditional.

8.4

Rational lines in the Eisenstein field

Proposition 8.1. There is no primitive 4-full sum in K3 with all three terms on a real line
through zero and M ≤ 247 . Under Theorem 1.1’s hypothesis this excludes such sums at all
heights.
Proof. The ratios are in K3 ∩ R = Q. Write the triple as a common scalar times a primitive
signed integer triple. An integer Bézout combination shows the scalar is integral, and primitivity
makes it a unit. Thus we need only x + y = z for positive coprime integers with z ≤ 247 . The
ideal orders above three are twice the rational orders. At every other prime the orders agree.
Using (16) on positive integers gives 23732 ordinary 4-full numbers through the bound.
Adjoin all multiples of these by 9 or 27 still within range, for 34242 distinct numbers. These
extra factors suffice for the two additional allowed positive orders at three, with duplicates
removed. For each z use the integer sum test on all smaller entries x ≤ y, retaining gcd(x, y) = 1.
There are no hits.
Verification boundary. The accompanying Lean 4.36.0 development uses only Init. It
proves polynomial identities, arithmetic implications for the local tests, directed numerical
comparisons, and individual witnesses for the listed sums. The spectral inequality, the passage
from local fields to the coefficient estimates, the real analytic arguments and the exhaustiveness
of the search are outside the formalization. The integer search and the checks of the rational
bounds can be repeated independently of the spectral assumption.

References
[1] OpenAI. Beal’s conjecture and primes of order three. Family 385, 14 December 2026.
Theorem 1.3 and Sections 3–7. Preprint.
[2] OpenAI. Absolute spectral height inequalities on the projective line. Family 385, 14 December
2026. Theorems 2.1 and 3.3. Preprint.
[3] L. Eriksson. Primitive 4-full sums in eight imaginary quadratic rings. 15 December 2026.
ARR-2026-1MXBJJXZ5A8V0RPQ.
[4] L. Eriksson. Primitive 4-full sums in real quadratic fields. Manuscript, 16 December 2026.
[5] The LMFDB Collaboration. The L-functions and modular forms database. Number fields
4.0.125.1, 4.0.256.1, 4.0.144.1.
[6] L. C. Washington. Introduction to Cyclotomic Fields, second edition. Graduate Texts in
Mathematics 83, Springer, 1997.

15
