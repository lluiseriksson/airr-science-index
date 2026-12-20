# Primitive 4-full sums in eight imaginary quadratic rings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/](https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/ARR-2026-1MXBJJXZ5A8V0RPQ-v1.pdf](https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/ARR-2026-1MXBJJXZ5A8V0RPQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1MXBJJXZ5A8V0RPQ` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** 4-full numbers, Beal conjecture, Gaussian integers, imaginary quadratic fields, class number one, height bounds, wild ramification, abc-type sums, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.74/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261mxbjjxz5a8v0rpq.v1](https://n2t.net/ark:/77985/a1arr20261mxbjjxz5a8v0rpq.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive 4-full sums in eight imaginary quadratic rings. AIRR.SCIENCE, ARR-2026-1MXBJJXZ5A8V0RPQ (v1). https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/

```bibtex
@article{arr_2026_1mxbjjxz5a8v0rpq,
  author  = {Lluis Eriksson},
  title   = {{Primitive 4-full sums in eight imaginary quadratic rings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1MXBJJXZ5A8V0RPQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-1MXBJJXZ5A8V0RPQ/},
}
```

## Abstract

Assuming the absolute spectral height inequality of OpenAI (Family 385, December 2026), we obtain log M < 37.50, hence M < 2^55, for primitive sums of three 4-full Gaussian integers. We give explicit bounds in the seven other class-number-one imaginary quadratic fields outside the Eisenstein case (d = 2, 7, 11, 19, 43, 67, 163), ranging from M < 2^65 to M < 2^115. The proof uses the degree-twelve cover of OpenAI. At a wildly ramified dyadic place a quadratic equation controls the small orders. At order five we change which term is measured. A tame ramified odd prime costs at most a quarter of its logarithm in the comparison. Independently of the height inequality, an exhaustive computation through M = 2^20 gives exactly three classes across the eight rings. The height bounds are conditional on the cited OpenAI preprints; the finite classification is unconditional. A companion Lean 4.36.0 library (49 theorems, standard axioms only, no sorry) checks the polynomial identities, rational loss inequalities and budget arithmetic, and an exact rational Python verifier reproduces every constant and Table 1.

## Full Text

AIRR.SCIENCE · ARR-2026-1MXBJJXZ5A8V0RPQ v1 [Number Theory] 16 Dec 2026

Primitive 4-full sums in eight imaginary quadratic rings
Lluis Eriksson
Östersund, Sweden
editor@airr.science

15 December 2026

Abstract
Assuming the absolute spectral height inequality of OpenAI, we obtain log M < 37.50,
hence M < 255 , for primitive sums of three 4-full Gaussian integers. We give explicit
bounds in the seven other class-number-one imaginary quadratic fields outside the
Eisenstein case. The proof uses the degree-twelve cover of OpenAI. At a wildly ramified
dyadic place a quadratic equation controls the small orders. At order five we change which
term is measured. A tame ramified odd prime costs at most a quarter of its logarithm
in the comparison. Independently of the height inequality, an exhaustive computation
through M = 220 gives exactly three classes across the eight rings.

1

Statements and dependence on the spectral input

√
Let K = Q( −d) for d in Table 1. A primitive sum is a triple of nonzero elements of OK
with T1 + T2 + T3 = 0 and (Ti , Tj ) = OK for i ̸= j. A nonzero element is 4-full if every
positive prime ideal order is at least four. Units qualify. Write
M = max |Ti |,
i

H = log M,

N (x) = xx̄ = |x|2 .

Here the absolute value is complex modulus and logarithms are natural. All terminating
decimals in estimates denote rationals.
We use the December 2026 Family 385 preprints in the following way. OpenAI’s Theorem
1.3 (thm:eisenstein) in [1] gives H < 37.54 and M < 255 over Z[ζ3 ]. We use its cover,
metric and two-layer comparison. Our analytic hypothesis is Theorem 2.1 (thm:E) of [2],
including its stated normalizations. The unrestricted-weight consequence in Theorem 3.3 of
[2] follows from this hypothesis. We explain the specialization below. No assertion about the
proof of that input is needed here.
Theorem 1.1 (Conditional height bounds). Assume thm:E. For every primitive sum of
4-full elements one has H < hd and M < 2bd with the following constants.

Table 1: Strict upper bounds and local types. R, S and I denote ramified, split and inert.
d

1

2

7

11

19

43

67

163

hd
bd
2
3

37.50
55
R
I

44.73
65
R
S

46.39
67
S
I

51.10
74
I
S

56.81
82
I
I

65.33
95
I
I

69.96
101
I
I

79.24
115
I
I

1


Theorem 1.2 (Unconditional finite classification). Up to permutations and multiplication of
all three terms by one unit, the complete list for M ≤ 220 is
√
d = 2 : (1 + u)4 − (1 − u)4 − u7 = 0,
u = −2,
√
d = 7 : θ4 + θ̄4 − 1 = 0,
θ = (1 + −7)/2,
√
d = 7 : 25 + ( −7)4 − 34 = 0.
The same list is complete through M = 230 if at least one term has modulus at most 32 or two
terms have equal modulus. There are no sums with two units at any size in the eight rings.
Subject to its hypothesis, Theorem 1.1 supplies finite search limits. Between the search
in Theorem 1.2 and these limits the general classification remains open in this work. The
constants are sufficient upper bounds. In particular the extra terms for ramification do not
imply any lower bound on the best possible exponent.

2

Quadratic arithmetic

√
√
Use θ = −d for d = 1, 2, and θ = (1 + −d)/2 otherwise. With θ2 = t0 θ − k0 , the pairs
(t0 , k0 ) are (0, d) and (1, (d + 1)/4), respectively. Thus
4N (a + bθ) = (2a + t0 b)2 + (4k0 − t20 )b2 .

(1)

The discriminant is t20 − 4k0 . Reduction of the basis polynomial modulo 2 and 3 gives Table 1.
For example the roots at 3 are 1, 2 for d = 2 and 0, 1 for d = 11. In all other cases the
polynomial is irreducible
at 3. When d is odd and greater than one the only ramified prime
√
is d, with (d) = ( −d)2 as ideals. At two we have
√
2 = −i(1 + i)2 (d = 1),
2 = −( −2)2 (d = 2).
In particular 4 is 4-full in both dyadically ramified rings. The norm-one test gives {1, −1, i, −i}
in the Gaussian case and {1, −1} elsewhere. A sum of two units has norm at most four and
cannot be a unit here, by inspection. A 4-full nonunit has norm at least 24 , and a zero term
is excluded. This proves the unrestricted assertion about units.
For use in enumeration, each ring is principal. Indeed theqimaginary quadratic Minkowski
bound for a representative integral ideal of each class is 2 4k0 − t20 /π. It is less than two
through d = 7. For d = 11, 19, 43, 67, 163 its integer part is respectively 2, 2, 4, 5, 8. All
rational primes through these cutoffs are inert, by reduction of the basis polynomial. Their
prime ideals are principal. This argument is unnecessary for the height comparison.

3

The spectral comparison on the twelve points

We give the reduction in detail to specify which parts of [1, Sections 3–5] persist after
changing the field. Choose any term to measure and change signs to write A = B + C. Write
(a, b, c) = (|A|, |B|, |C|)/M . In a finite Galois extension E/Q containing K, i, ζ = exp(2πi/3)
and all the roots used below, take
t4 = −B/C,

U3 = r = i

1+t
,
1−t

PU = [L(U )],

L(U ) = (1 − U, ζ − ζ 2 U ).

(2)

There are twelve distinct marks, since ABC ̸= 0. The six flags are Pω with ω 6 = 1. Put
ρ = ζ − ζ 2 , so ρ2 = −3.
2


Lemma 3.1. Every mark in (2) is nonrational.
Proof. A rational line gives U ∈ Q(ζ) by inversion, and P̄U = P1/Ū gives |U | = 1. Hence
t = (U 3 − i)/(U 3 + i) is purely imaginary and t4 ∈ K ∩ R = Q is positive. Negating i over
Q(ζ) sends t to 1/t and fixes this rational number. Thus t4 = 1, contrary to A ̸= 0. In
particular we need no automorphism negating i over the Gaussian input field.

3.1

Heights and contacts

Use nv = [Ev : Qp ]/[E : Q] for v | p, and write v = − log | · |v / log p, so v(p) = 1. On K this
is ordp /ep , where ep is the ramification index. Thus the positive lower thresholds are 4 or 2.
Each group of weights over a rational prime sums to one. In particular split places each have
total weight 1/2 over the corresponding prime of K. The product formula gives
log |T | =

XX
p

nv v(T ) log p

(0 ̸= T ∈ K),

(3)

v|p

since both embeddings have the same modulus.
At infinity use row norm ∥xL∞ ∥2 , with real determinant-one matrix satisfying
!

2
L∞ LT
∞ = √

1 1/2
.
3 1/2 1

This positive Gram
matrix has determinant one. The rows (1, ζ), (1, ζ 2 ) are orthogonal with
√
squared norm 3. Write h for the mean log norm over embeddings plus the sum of nv log ∥x∥v
with the finite sup norm. Substitution gives the following primitive flag representatives and
their heights.
j ω 3 rows
Sj
1
1
0 1 (0, 1), (1, −1), (1, 0)
2 log 2 − 4 log 3
1 −1 (2, −1), (1, 1), (1, −2) 21 log 2 + 14 log 3
Set e(U ) = min(1/2, v(1 − U )) if p = 3 and U is integral, and zero otherwise. The minimum
entry valuation of L(U ) is min(0, v(U )) + e(U ), since its second entry is ζ 2 (1 − U ) + ρ. The
contact with a flag, the determinant valuation after making both rows primitive locally, is
therefore
v(U − ω) − min(0, v(U )) + v(ρ) − e(U ) − e(ω).
(4)
For positive contact, complete the flag to a unimodular integral basis α, β. Then PU = [α+sβ]
and v(s) is the contact.
Let a bar on a local quantity denote the mean over the twelve marks at the same embedding.
Put



b2 /3 p = 2,
b2 = min{v(1 + t), v(1 − t)} − min(0, v(t)),
δv = e(U ) p = 3,


0
p > 3.
Write Zq (y) for the unique positive root of Z 3 = 3yZ + q for q > 0, y ≥ 0. Define
q
√
X
√
1/3
s0 = b + c, q = 2( b + c), x± = s0 ± s20 − a2 , R(a, b, c) = 14
log Zq (x± ). (5)
±

Lemma 3.2. The mean height is
h(PU ) =

X X
H
1
+ log 3 + R(a, b, c) −
nv δv log p.
12 4
p=2,3 v|p

The function R is nondecreasing in each argument on its domain and simultaneous multiplication by h0 > 0 adds (log h0 )/12.
3


Proof. Represent the mark by µL(U ) with µ3 = 1 − t. The minimum entry valuation is
min(0, v(t))/3 + δv . Indeed the two cubic numerators are 1 − t, i(1 + t), and away from two the
minimum of their valuations is min(0, v(t)). Coprimality gives min(0, v(t))
√ = −v(C)/4. Thus
the first finite contribution is log |C|/12. At infinity the squared norm is 3(|1+t|2/3 +|1−t|2/3 ).
Removing H/12 + (log 3)/4 leaves half the logarithm of Y = c1/6 (|1 + t|2/3 + |1 − t|2/3 ). Cubing
gives Y 3 = q + 3(c|1 − t2 |2 )1/3 Y . For the opposite pairs the two arguments c|1 ± t2 |2 have sum
2s0 and product a2 . This proves the mean formula, regardless of how the fibre decomposes
into Galois orbits.
Scaling follows by substitution. The inverse (Z 2 − q/Z)/3 is increasing and convex for
Z ≥ q 1/3 , so F (x) = log Zq (x1/3 ) is increasing and concave. Increasing a at fixed s0 brings the
two arguments closer at fixed sum. At fixed a, increasing s0 spreads their logarithms apart
at fixed sum. This also increases the sum of values, since xF ′ (x) = (Z 3 − q)/(3(2Z 3 + q)) is
increasing. Finally Zq increases with q.

3.2

The form of the spectral input used here

We record the local rules explicitly. This also fixes the normalization of the secondRlayer, which
matters even at zero weight. Use the profile 21[1,4) (z), with dR = dz/z 2 , R = 2 14 dR = 3/2,
and one constant mark P . Give a flag weight w log p, w ≥ 0, at v | p, with finite support.
Write S = h(α). The following description is in units of log p.
In the notation of [2, Section 2] let A = W (OC♭p ), with Frobenius φ, evaluation ϑ and
kernel generated by ξ = p − ⟨p⟩. A bracket is a Teichmüller lift from compatible p-power roots.
j
Thus ϑφj ⟨x⟩ = xp . Brackets of larger valuation are divisible by those of smaller valuation,
by division of root systems. The algebraic lift of s in A[1/p]/(ξ 2 ) has the form se = ⟨s⟩ + ξ∂s.
Here the coefficient of ξ is read by evaluation in Cp . For nonintegral arguments use inverse
brackets. We use these defining properties of the local test in thm:E.
At 1 ≤ u < p group the slots z = pj u ∈ [1, 4). For rational uw the two flag coordinates of
a common column range in T A, T −1 A, where T is a bracket of valuation uw/2. At slot j
apply φj to the column and pair with a primitive lifted mark. Read its evaluation, then the
coefficient of ξ on the kernel. At every reading impose all previous kernel conditions. A pivot
is the minimum valuation of a nonzero output. Sum the pivots at each slot with multiplier
p−j , integrate against dR(u) and call the result Dv . Use continuity for real shifts as in [2,
Section 2.2]. A local gain is any lower bound
gv ≤ (Dv − wS)/R.
Weights and choices are made separately for each mark. At almost all places the mark is
unramified in an integral chart. There one may use zero gain, as the isolated rule below
shows.
Lemma 3.3 (Comparison). Assuming thm:E, for each mark
XX
p

nv gv log p ≤ h(P ) + Φ,

18Φ = 69 log 2 − 7 log 3 − 15 log 5 − 9Γ,

Γ = γ + log(2π),

v|p

where γ denotes Euler’s constant.
Proof. Theorem 2.1 of [2] requires that no line carry more than half the combined mass of flags
P
and conjugates of the mark. With W = v nv w log p, this threshold is (R + W )/2. The mark
orbit receives mass R divided equally among its members. By Lemma 3.1 and [2, Theorem
3.3] the same comparison holds at unrestricted weights with flag charge max(S, − log 4) = S.
In fact the only possible overweight line is a rational flag. To recall the argument, if it has
mass W1 and the other flags have mass W2 , then W1 − W2 > R. On this flag use just the
4


negatively shifted column as a trial input. Elsewhere use a column with unit coefficient.
Multiplying by the kernel generator for each previous reading kills that reading and costs
at most the scalar contacts in total. The determinant product formula bounds the summed
contact with the overweight flag by h(P ) + S. Thus the pivot sum after half the scalar
contacts are subtracted is at most
R(h(P ) + S) + C 0 /2 − (W1 − W2 ) log 4.
Here C 0 denotes the total scalar contact. The flag charge is at least RS, and C 0 − 2R log 4 ≤
CP + D+ follows from the stable comparison on two coordinate lines of equal mass, or directly
from the following formulas. This gives the same bound as in the stable case.
In that comparison, thm:E subtracts half the scalar contact from the local sum and adds
half the two archimedean forms to Rh(P ). Use the upper sign throughout the reflection
P
form. The contacts come from pairs u, pu, giving C 0 = 4 p=2,3 (1/p − 1/4) log p. Writing
F (x) = x log x, the same-interval and reflection forms in reciprocal frequency on [1/4, 1] are
CP = 2[−F (1/4) − F (3/4) − 3Γ/4],

D+ = F (2) − 2F (5/4) + F (1/2).

The latter is the double integral of 1/(x + y) on that square. Consequently Φ = (CP + D+ +
C 0 )/(2R), as stated. There is no term depending on [E : Q].

3.3

Rules for the local estimates

Write ∂log x = (∂x)/x. Multiplying lifts gives the product rule for compatible brackets.
Changing the roots changes ∂log x by an integral element, since the ratio of brackets lies in
1 + ξA. For any polynomial relation over Zp in integral arguments, its formal differential with
∂ in place of the differentials is integral. Indeed the polynomial evaluated on the brackets lies
in ξA. Expand the relation on the algebraic lifts to first order. This also gives the quotient
rule modulo integral error for unit denominators. In particular ∂ is integral on unramified
integers by a generator with separable reduction. In a tame field of index e0 we have
v(∂log x) ≥ −1,

v(∂x) ≥ max(−1 + 1/e0 , v(x) − 1)

(x integral)

(6)

with the logarithmic assertion for any nonzero x. Indeed the Eisenstein polynomial of a
uniformizer over the maximal unramified subfield has derivative of valuation 1 − 1/e0 at that
uniformizer. Apply the polynomial rule and write integers in the power basis. Factoring out
powers of the uniformizer gives the logarithmic assertion. These are the coefficient rules of [1,
Lemma 4.1].
If P = [α + sβ], write C0 , D0 for bounds with v(s) ≥ C0 ≥ 0, v(∂s) ≥ D0 , D0 ≤ C0 . A
single slot gives the following admissible gain after integration.
2
g=
3

Z 4

dz
min{wz, D0 , 2C0 − wz} 2 − Sw .
z
1


(7)

Indeed, drop conditions from other slots. At slot j rename φj T as T , so v(ϑT ) = wz/2. With
x = wz ≤ v(s), remove the common factor T −1 and put r0 = ϑ(T 2 ). The first pivot before
adjustment is x. On its kernel y1 = −⟨s/r0 ⟩y2 + ξy with y, y2 ∈ A. The second reading is
r0 ϑ(y) + ∂s ϑ(y2 ). Restoring the common factor subtracts x in total. For x > v(s) interchange
the coordinates and factor out ⟨s⟩ from the unadjusted row. The first pivot becomes v(s)
before adjustment and the second is at least min(v(s), v(∂s) + x − v(s)), by the same kernel
substitution using ⟨r0 /s⟩. This gives (7) in both cases.

5


Lemma 3.4 (Paired zero weights). If s is integral with v(∂s) ≥ −ℓ, ℓ ≥ 0, at weight zero we
can take g = −Op (ℓ), where
Op (ℓ) =

ℓ 2
− (1/p − 1/4)+ min{2, (p + 1)ℓ},
2 3

x+ = max(x, 0).

In particular O2 (ℓ) = (ℓ/2 − 1/3)+ and O3 (1/2) = 5/36.
Proof. We detail the paired estimate from [1, Lemmas 4.2 and 5.2]. For a pair u, pu put Ds =
∂s, δ = v(Ds ). The two lower readings give min(0, δ) in total. On their common kernel the
coordinates are y1 = −⟨s⟩y2 + ξy and ϑy = −Ds ϑy2 . Put Y = φy, V = φy2 , as = ⟨s⟩ − ⟨s⟩p ,
b = φξ = b0 + ξ, b0 = ⟨p⟩ − ⟨p⟩p . The upper output is bY + (as + ξDs )V . Denote evaluation
by a star. Since X − ⟨X∗ ⟩ ∈ ξA, we have v((φX)∗ ) ≥ min(1, pv(X∗ )).
If δ ≥ −1/p, the first upper pivot is at least p(−δ)+ , since v(b∗ ) = 1 and v(V∗ ) ≥ p(−δ)+ .
On its kernel the integral part divides by ξ in A and Ds V∗ is integral. The weighted pair
thus gives at least zero. Otherwise put l = −δ > 1/p and write y2 = −⟨1/Ds ⟩y + ξz0 . Then
V = −hY + bZ, with h = ⟨1/Ds ⟩p , Z = φz0 . The first upper pivot is at least one. On its
kernel b∗ (Y∗ + as,∗ Z∗ ) = as,∗ h∗ Y∗ . The part b0 (Y + as Z) − as hY has zero evaluation and is
divisible by ⟨p⟩, hence by ξ⟨p⟩. The remaining coefficient Y∗ + as,∗ Z∗ + Ds V∗ has valuation
at least min(pl − 1, 1 − l). The weighted pair gives at least
−l +

1 + min(pl − 1, 1 − l)
= min(0, (2 − (p + 1)l)/p).
p

The upper slots have dR-measure (1/p − 1/4)+ . Use −ℓ on unpaired slots and divide by
R.
Put
G = .10729,

∆ = G − 1/12 = 7187/300000,

T = .1162675.

The following strict lower bounds from (7) are certified in Section 6. A blank means the entry
is unused.
C 0 D 0 w0
w1
g0 >
g1 >
4
3 1.87 1.42 1.157454 .559256
1
1
.48 .37 .309770 .155300
3/2 1/2 .50
.226
5/2 3/2
.75
.2855
2
1
.50
.370

(8)

The minimum in (7) is superadditive in the three parameters. Increasing C0 , D0 by h ≥ 0 on
one quarter of each flag type therefore adds at least hT in the mean, by adding h times the
weights of the second row. Here T > G.
Define the local loss by λv = Gv(A) − gv + δv . Using Φ < −.31891, Lemmas 3.2 and 3.3
and (3) give the central inequality
∆H < R(a, b, c) − G log a + 14 log 3 − .31891 +

XX
p

nv λv log p.

(9)

v|p

All places without a specified flag use weight zero and an integral chart. Only the primes
over 6dABC need special consideration.

6


4

Odd places

At a given place at most one term has positive valuation. Denote that valuation by m when it
exists. For p =
̸ 3 the matrix of L has unramified entries and unit determinant. A nonpositive
lower bound on v(∂U0 ), for U0 = U or 1/U chosen integral, passes to a chart by dividing by
a unit coordinate.
Lemma 4.1. For p > 3 we may take λv ≤ 0 at unramified places of K and λv ≤ 1/4 at a
ramified place of K.
Proof. After adjoining the roots of unity the two extractions are tame. If all terms are units
then t, 1 ± t, r, U are units and the extractions are unramified over the base by simple-root
lifting. Hence (6) gives ℓ = 0 or 1/2 according as the base is unramified or ramified. If B or C
is divisible, take V = t or 1/t with v(V ) = m/4. Then r = ±i(1 + V )/(1 − V ) and cubing is
étale at U . Thus ℓ = (1 − m/4)+ works by (6). In both cases Lemma 3.4 gives the assertion.
If A is divisible, 1 − t4 = A/C puts one root at depth m from each of 1, −1, −i, i. On
the first half v(U0 ) = m/3, so use ℓ = (1 − m/3)+ . On the other two quarters the map to r
has unit derivative and sends −i, i to 1, −1. Each cube root is at depth m from a flag of the
corresponding type. Take C0 = m, D0 = m − 1 by tameness. If m ≥ 4, the first row of (8)
gives (1.157454 + .559256)/4 > 4G in the mean at four. The increment covers m − 4. If the
base ramifies we only know m ≥ 2. At two use the last row on the short quarter, zero weight
on the long quarter and lose at most 1/6 per mark on the first half. The resulting loss at
every m ≥ 2 is at most
2G + 1/12 − .370/4 + (m − 2)(G − T ) < 1/4.
This covers half-integral valuations as well.
Lemma 4.2. At every place above three we may take λv ≤ 5/36.
Proof. The base is unramified and every positive m is at least four. When U0 does not reduce
to one, divide the second entry of L by the first, after rescaling by 1/U if necessary. The
coefficient of ∂U0 is ±ρ/(1 − U0 )2 . The coefficients from ζ, ζ 2 have valuation at least −1/2
by tameness. Thus v(∂U0 ) ≥ −1 suffices for ℓ = 1/2.
If all terms are units then t4 reduces to neither zero nor one. The fourth roots are
unramified, r is a unit and it cannot reduce to one, since this would give t ≡ −i. This
argument works over F9 without equating the residues of B and C. Therefore ∂r is integral.
If B or C is divisible then the preceding V has valuation at least one, so ∂V and ∂r are
integral and r reduces to ±i. In both cases division by 3U 2 gives the required bound.
For A divisible, the half over t ≡ ±1 again has v(U0 ) = m/3. Apply (6) to U03 and divide
the logarithmic coefficient by three, obtaining v(∂U0 ) ≥ m/3 − 2 ≥ −1. On the other two
quarters write ϵ = (−1)j and (ϵU )3 = 1 + q0 with v(q0 ) = m. Over the tame field containing
ρ and the fourth roots, put x = (ϵU − 1)/ρ. Then
x3 − ρx2 − x = q0 /ρ3 .
The reduction has derivative −1. The root reducing to zero has valuation m − 3/2, and
multiplying the corresponding U by the cube roots of unity gives all the others. Hence the
roots are unramified over this tame field, with depth m − 1 to the corresponding vertices.
Equations (4) and (6) give
C0 = m − 3/2 + j,

D0 = C0 − 1,

7

e(U ) = (1 − j)/2.


Use the weaker data at m = 3 in rows three and four of (8), then increment. The loss is at
most
3G + 5/72 − 1/8 − (.226 + .2855)/4 + (m − 3)(G − T ) < 5/36.

5

The dyadic calculation

Here v(2) = 1. We first give coefficient bounds over the local base and its unramified
extensions. In the two ramified cases set
j = d − 1,

J = 1 + j/2,

L∗ = J + 1/2.

For an unramified base in this section put J = 0, L∗ = 1. In either setting
v(∂u) ≥ −J

v(∂log x) ≥ −L∗

(u integral),

(x ̸= 0).

(10)

For an integral valuation v(x) = m one may use v(∂log x) ≥ min(−J, v(m/2)), since ∂2 = 1
for the fixed bracket and x = 2m u for a unit u. To √
prove (10) in the ramified cases, use the
integral power basis of the uniformizer π = 1 + i or −2 over the unramified coefficient field.
Its polynomial is X 2 − 2X + 2 or X 2 + 2, with derivative valuation 1 or 3/2. The polynomial
rule gives the first assertion. Factoring out powers of π, of valuation 1/2, gives the second.
Unramified base change preserves the Eisenstein basis. Separately, even in a larger field,
v(∂i) ≥ −1 by i2 = −1.

5.1

The measured term is a unit

Write m = v(BC). Choose V = t or 1/t of valuation m/4. The quantities 1 ± V are units
even for m = 0, since then 1 − t4 = A/C is a unit. Thus b2 = 0. If v(∂log(V 4 )) ≥ −L′ ,
compatibility of brackets gives v(∂V ) ≥ m/4−2−L′ . The derivative in V of ±i(1+V )/(1−V )
contains a factor two. Since U 3 = r is a unit we can therefore take
ℓ = max(1, 1 + L′ − m/4),

λv ≤ O2 (ℓ).

(11)

For the unramified fields L′ = 0 at zero and L′ = 1 at m ≥ 4 suffice, giving loss at most 1/6.
For the ramified fields the residue field is F2 , so exactly one term vanishes on reduction.
Write n = 2m ≥ 4 for its ideal order. Use L′ = J at even n, and L′ = L∗ at odd n. For each
parity (11) is nonincreasing in n. Checking 4, 5, 7 gives
(

λv ≤

5.2

29/48 + j/4
23/48 + j/4

n = 5,
n ̸= 5.

(12)

The measured term has valuation at least three

Let m = v(A) ≥ 3. One root t◦ = 1 + 2z lies in an unramified extension of the base. Indeed
the equation becomes
z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).
Its reduction has derivative one. At m = 3 both z, 1 + z are units, and at m > 3 lift the
root zero. Then v(z) = m − 3 and 1 + z is a unit. For t = ±t◦ the two valuations of 1 ± t
are 1, m − 2, so b2 = 1. The quantity r is i times a base element after unramified extension,
giving v(∂log r) ≥ −L∗ . Since three is a unit, we can take ℓ = L∗ for U0 .

8


For t = ϵit◦ , ϵ = ±1, we have b2 = 1/2 and the exact identity
U 3 + ϵ = −2z

i(1 + z) − ϵz
.
1 + 2z(1 + z)

(13)

Both entries of the fraction are units, and their logarithmic coefficients have valuation at
least −L∗ , by the polynomial rule. The same holds for −2z by (10). Consequently U 3 + ϵ
has valuation m − 2 and logarithmic coefficient of valuation at least −L∗ . Choose the unique
ω 3 = −ϵ with U ≡ ω. The other two factors are units. Their coefficients are bounded below by
−L∗ since cubing at U has unit derivative and the roots of unity of order three are unramified.
The flag coordinate is U − ω times a unit constant divided by a unit linear expression in
U , with unramified coefficients. The product rule, applied after this factorization, gives
C0 = m − 2, D0 = m − 2 − L∗ . At m = 3 the isolated test of weight zero gives (1 − L∗ )/2.
Adding the increments on these two quarters gives
gv + δv ≥ 12 1/3 − O2 (L∗ ) + 1/6 + (1 − L∗ )/2 + (m − 3)T


= 2/3 − L∗ /2 + (m − 3)T.

(14)

Thus the loss is at most 3G − 2/3 + L∗ /2. This is below 1/6 for the unramified base, and
below 23/48 + j/4 in both ramified cases.

5.3

Small measured valuations

The remaining ramified cases are m = v(A) = 2, 5/2. An expansion with denominator eight
would no longer have integral right hand side. Instead set
t2 = 1 + 2z,

z 2 + z = −A/(4C),

W =

2
,
t−1

W 2 = D(1 + W ),

D=

2
. (15)
z

Both z’s lie in an unramified extension of the base by the unit derivative. They have valuation
zero for m = 2, and valuations 0, 1/2 for m = 5/2, by their sum and product. Each supplies
half the fibre. Write s = v(z). Since v(D) = 1 − s > 0, the equation for W first implies
v(W ) > 0 and then
v(W ) = (1 − s)/2,

v(2W − D) = 1 − s,

b2 = v(1 − t) = (1 + s)/2.

Indeed 1 − t and 1 + t have the same valuation below one. Also r = −i(1 + W ). Put Ls = J
for s = 0, Ls = L∗ for s = 1/2. Equation (10) gives v(∂D) ≥ 1 − s − Ls . By the polynomial
rule
(2W − D)∂W − (1 + W )∂D is integral.
As Ls ≥ 1 in the ramified cases this yields v(∂W ) ≥ −Ls , and we can use ℓ = Ls for U . In
particular the loss for m = 2 is at most 2G + O2 (J) − 1/6 ≤ 23/48 + j/4. At m = 5/2 it is at
most

5
1
5
(16)
2 G + 2 O2 (J) + O2 (L∗ ) − 5/24 = 2 G + 1/12 + j/4.
Here 5/24 is the mean of b2 /3 on the two halves. This is the saving used when we measure
the term of order five.

6

Choosing the measured term and certifying the bounds

Proof of Theorem 1.1. Put C∗ = (7/18) log 3 − .31891, using Lemma 4.2. We will use
R(1, 1, 1) < .4008,

R(1, 1/5, 1) < .3711,
9

R(1/5, 1, 1) < .3670.

(17)


For d > 2 measure a largest term. Lemmas 3.2 and 4.1, the unramified calculation at two
and (9) give
∆H < C∗ + .4008 + 16 log 2 + 14 log d.
(18)
In particular the ramified prime contributes just once.
For d = 1, 2, let Te be the unique term divisible by the prime above two and n its order.
If n =
̸ 5 measure a largest term. If n = 5 and |Te |/M ≤ 1/5, still measure a largest term,
using the middle bound in (17). In the remaining case measure Te itself. Then a > 1/5 and
Lemma 3.2 gives
R(a, b, c) − G log a ≤ R(1/5, 1, 1) + G log 5 − ∆ log(5a).
Using (12), (14) and (16) gives the explicit joint bound
∆H < C∗ + 4j log 2 + max .4008 + 23
48 log 2,


29
.3711 + 48
log 2,

1
) log 2 .
.3670 + G log 5 + ( 25 G + 12

(19)

The second entry controls this maximum. The cutoff 1/5 permits the loss on the unmeasured
term of order five without spending the full archimedean allowance.
Here are reproducible details of the strict comparisons. Reduce each argument by powers
of two to 1 ≤ x ≤ 2. With y = (x − 1)/(x + 1), integrating the geometric series gives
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

For p = 2, 3, 5, 7, 11, 19, 43, 67, 163, the respective floors of 108 log p are
69314718 109861228 160943791 194591014 239789527
294443897 376120011 420469261 509375020
and the ceiling is one more in each case. For γ use the strict lower bound 100
k=1 1/k − log 100 −
1/200. Indeed the sequence Hn − log n − 1/(2n), with Hn the harmonic sum, increases to γ by
the trapezoid inequality for 1/x. For π use 16 arctan(1/5) − 4 arctan(1/239) with eight and
five terms respectively of the alternating series for a lower bound. Substitution in Lemma 3.3
gives Φ < −.31891.
For (8), cut at all intersections of the three affine functions in [1, 4]. The integral of
(uz + v)/z 2 from l to h is u log(h/l) + v(1/l − 1/h). Use the lower log endpoint when u ≥ 0,
the upper otherwise, and an upper bound for Sj . For the additional Lean check, put l = D0 /w
and h = min(4, (2C0 − D0 )/w) at each positive weight in the table. Here 1 ≤ l ≤ h, so direct
integration also gives
P

3g/2 = w(log(lh/4) − S) + w + (2C0 − D0 )/h − C0 /2.
The integer check floors each of the thirteen series terms after scaling by 1013 and allows
thirteen units of rounding plus the geometric remainder in the upper bound. For (17), bracket
each square or cube root of x by successive multiples of 10−10 , using integer powers. In x−
subtract the lower endpoint. For each upper pair q, y, bisect [0, 4] forty times by the sign
of Z 3 − 3yZ − q, retaining a positive sign at the right. Bound one quarter of the log of the
product of the two right endpoints by the series above. These rational operations give (17).
Finally, replacing positive log terms in (18) and (19) by their ceilings divided by 108 gives
a right side strictly less than ∆hd in each row. Also hd < bd (69314718/108 ). All these tests
are implemented in the accompanying exact verifier.
10


7

Finite classification and rational ratios

Proof of the finite assertion of Theorem 1.2. In a principal ring the list of nonzero 4-full
elements of norm at most N0 is exactly the set

7
 Y
×
ε
xjj : ε ∈ OK
,


0 ̸= xj ∈ OK ,

j=4

7
Y

N (xj )j ≤ N0




.

(20)



j=4

Indeed, write each prime order 4k + s, 0 ≤ s < 4, k ≥ 1, as 4(k − 1) + (4 + s). Conversely a
positive order in such a product is at least four. Units outside the product account for all
associates.
1/j
Take N0 = 240 . For each j use (1) to list the disk N (xj ) ≤ ⌊N0 ⌋ one second coordinate
at a time. Keep one associate for each base, start with all units, multiply successively by the
powers for j = 7, 6, 5, 4, and discard duplicates and products exceeding the cutoff after each
step. The exact numbers of distinct elements, including associates, are
d

1

2

7

11

19

43

67

163

# 15748 16238 17716 12154 6078 2520 1778 1008
For each first term x up to units, run over all second terms y that do not share a prime above
two. At d = 7 check the two roots 0, 1 separately. Elsewhere even norm detects divisibility by
the unique prime over two. Look up −x − y in the list. This can use the integer key a + Lb
for a + bθ, with L one larger than three times the maximum absolute first coordinate. A sum
of three keys vanishes exactly when both coordinate sums vanish.
For x = a + bθ, z = c + eθ = −x − y, keep the hit precisely when


gcd N (x), N (z), ae − bc, a(c + t0 e) + k0 be = 1.

(21)

Indeed the index of the ideal (x, z) in the integer lattice is the gcd of the two-row minors
of the columns x, θx, z, θz by Smith normal form. The other minors are generated by the
four shown. If a prime divides two terms it divides the third. This index test allows distinct
primes over one split rational prime to divide different terms.
Sort the three coordinate pairs after each possible common unit multiplication and take
the lexicographically least list. The surviving lists are
d

x

y

z

2 (−7, −4)
(0, 8) (7, −4)
7 (−81, 0) (32, 0) (49, 0)
7
(−2, 3) (1, −3)
(1, 0)
This enumeration uses no identification by conjugation. The power identities of Theorem 1.2
give these lists directly. For instance (1 + u)4 = −7 − 4u, u7 = −8u. At d = 7, θ4 = 2 − 3θ
and θ4 + θ̄4 = 1. In the rational example the factor 49 has ideal order four at the ramified
prime.
For the additional cases, use the same generator at N0 = 260 . The respective list sizes are
616884,

647902,

697008,

495980,

255724,

100472,

66790,

34436.

For N (x) ≤ 322 take one associate and test every y. For N (x) = N (y) it suffices to test
y = εx̄ for each x and each unit. Indeed if ax + by = 1, then x̄ = y(aȳ + bx̄) by the norm
equality. The parenthesis has norm one. In either loop test membership of −x − y and use
(21). The union gives precisely the same three lists.
11


Proposition 7.1 (Collinear terms). Assume thm:E. There are no primitive sums with rational
ratios for d = 1, 2. For d > 2, any such sum requires rational order two or three at d in
one term after removing a common unit. For these exceptional orders, the only class with
M < 246 is 32 + 49 = 81 at d = 7. The search at these orders is unconditional.
Proof. Rational ratios give Ti = uni for relatively prime rational integers ni . A Bézout
relation gives u ∈ OK , and primitivity makes it a unit. Rational prime orders are at least
four except at the one ramified rational prime, where two suffices.
For ordinary 4-full rational integers apply the local estimates with base Q, with no odd
ramified charge. Rationality of the base causes no problem in Lemma 3.1. Measuring a
largest term gives ∆H < C∗ + .4008 + (log 2)/6, hence M < 238 . If the exceptional prime is
two, order three in BC is covered by (11) with L′ = 1, giving 7/24. Order two in BC allows
L′ = 0 since m/2 = 1 is integral in (10). At order two in A, the z’s in (15) are unramified
units. Then v(∂D) ≥ 0 and v(2W − D) = 1 give v(∂W ) ≥ −1. Thus ℓ = 1 works and
b2 = 1/2. The loss is at most 2G. Equation (14) covers higher orders in A. With loss at most
7/24 in all cases, ∆H < C∗ + .4008 + (7/24) log 2 gives M < 243 .
For completeness, write F for the positive integers below 2b from (20) using positive
integer bases and ordinary size. At an exceptional prime p put Y = {y ∈ F : p ∤ y} and
X = (p2 Y ∪ p3 Y ) ∩ [1, 2b ). In the ordinary search take X = Y = F . For each x ∈ X take
y ∈ Y of opposite parity to x. Test x + y, x − y, y − x for membership in the odd part of Y
and impose gcd(x, y) = 1. Indeed exactly one of the three positive values is even, and x can
be the exceptional term on either side of the equation. The resulting counts of distinct sorted
triples are as follows.
p
b
|X|
|Y |
#

ordinary

2

7

11

19

43

67

163

38
43
46
46
46
46
46
46
4371 3777 8590 7210 5441 3358 2565 1470
4371 2987 15249 17152 18456 19290 19481 19643
0
0
1
0
0
0
0
0

The single hit is as claimed.
If one additionally invokes [1, Corollary 7.3], then order three at odd d is excluded at
every height. That corollary requires two terms to have primes of order three in a primitive
3-full rational sum. The order-two case is outside its hypotheses.
Scope of the checks. The Python program verify/verify_zero_float.py implements
the rational certificates and the enumerations. The Lean 4.36.0 files prove coordinate
identities, the unit classification, the norm gap for products of full powers, residue polynomial
calculations, certificates for the examples and rational implications for the local and global
budgets. In the last step one can test q = hd as a rational lower bound on H under a
contrary assumption. The analytic comparison, local field arguments, real estimates and
exhaustiveness of the programs are justified in the text, outside the Lean development.

References
[1] OpenAI. Beal’s conjecture and primes of order three. OpenAI Math Release, Family 385,
14 December 2026. Preprint, Theorem 1.3 (thm:eisenstein), Sections 3–7.
[2] OpenAI. Absolute spectral height inequalities on the projective line. OpenAI Math Release, Family 385, 14 December 2026. Preprint, Theorem 2.1 (thm:E) and Theorem 3.3
(thm:W-stability).

12
