# Primitive 4-full sums in real quadratic fields

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/](https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/ARR-2026-39MY3SYPSX82N91M-v1.pdf](https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/ARR-2026-39MY3SYPSX82N91M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-39MY3SYPSX82N91M` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** 4-full numbers, Beal conjecture, real quadratic fields, fundamental units, height bounds, wild ramification, abc-type sums, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.16/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202639my3sypsx82n91m.v1](https://n2t.net/ark:/77985/a1arr202639my3sypsx82n91m.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive 4-full sums in real quadratic fields. AIRR.SCIENCE, ARR-2026-39MY3SYPSX82N91M (v1). https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/

```bibtex
@article{arr_2026_39my3sypsx82n91m,
  author  = {Lluis Eriksson},
  title   = {{Primitive 4-full sums in real quadratic fields}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-39MY3SYPSX82N91M (v1)},
  url     = {https://airr.science/papers/ARR-2026-39MY3SYPSX82N91M/},
}
```

## Abstract

Assuming the absolute spectral height inequality of OpenAI (Family 385, December 2026), we bound the absolute logarithmic height of primitive sums of three 4-full integers in every real quadratic field, with no class number assumption. The bounds for discriminants 5 and 8 are 43.66 and 46.20; Table 1 also gives 50.43, 53.63 and 56.43 for discriminants 12, 13 and 17. The key issue is to select one term for the finite-place comparison when different terms dominate the two real embeddings. The optimal guaranteed fraction of the product of the two maxima is (3 - sqrt 5)/2. We also handle a possible rational mark on the degree-twelve cover by bounding the height through the inverse map. An unconditional search up to multiplicative height 2^20 finds eleven classes in five fields. Under the same spectral hypothesis we classify all sums with at least two units in those fields. The height bounds and the two-unit classification are conditional on the cited OpenAI preprints, which have not been refereed; the finite classification is unconditional. A companion Lean 4.36.0 library (79 theorems, standard axioms only, no sorry) checks the rational reductions, selection and loss inequalities, budget arithmetic and the Table 2 witnesses, and an exact rational Python verifier reproduces every constant and table.

## Full Text

AIRR.SCIENCE · ARR-2026-39MY3SYPSX82N91M v1 [Number Theory] 16 Dec 2026

Primitive 4-full sums in real quadratic fields
Lluis Eriksson
16 December 2026
Abstract
Assuming the absolute spectral height inequality of OpenAI, we bound the absolute
logarithmic height of primitive 4-full sums in every real quadratic field. The bounds for
discriminants 5 and 8 are 43.66 and 46.20. The key issue is to select one term for the
finite-place comparison when different terms dominate the two real embeddings.
The
√
optimal guaranteed fraction of the product of the two maxima is (3 − 5)/2. We also
handle a possible rational mark on the degree-twelve cover by bounding the height through
the inverse map. An unconditional search up to multiplicative height 220 finds eleven
classes in five fields. Under the same spectral hypothesis we classify all sums with at least
two units in those fields.

1

Results

Let K be a real quadratic field of discriminant D. We write A + B = C as a signed triple
T = (A, B, −C) with sum zero. Its entries are nonzero algebraic integers and any two generate
OK . A term is 4-full if every positive prime ideal order is at least four. Units are allowed.
Write σ1 , σ2 for the embeddings and set
Mi = max |σi Tj |,
j

M=

p

M1 M 2 ,

H = log M.

(1)

All logarithms are natural. Classes are taken up to permutation of the signed triple and
multiplication by one common unit. Conjugation is retained unless these operations already
identify the triples.
The analytic hypothesis throughout the conditional statements is Theorem 2.1 (thm:E)
of [2], with its stated normalizations. We use its unrestricted-weight consequence, Theorem
3.3 (thm:W-stability) of the same paper. The template is the cover X used by OpenAI for
Eisenstein integers [1, Theorem 1.3 and Sections 3–5]. The imaginary quadratic extension [3]
supplies dyadic and odd-prime estimates. We specify their local hypotheses below. We make
no claim here about the proof of the analytic input.
Theorem 1.1 (Conditional height bound). Assume thm:E. Every primitive sum of 4-full
elements in K satisfies H < h(D), where h(D) is given in (17). In particular H < hD and
M < 2bD in Table 1.
Theorem 1.2 (Finite classification). Unconditionally, the complete list for M ≤ 220 in the
five fields is Table 2. In particular the only classes at D = 5, 8, respectively, are represented by
√
√
√
1 + θ = θ2 (D = 5),
(3 + 2 2) − (3 − 2 2) = 4 2 (D = 8).
Theorem 1.3 (Two
√ units).√Assume thm:E. With at least two unit terms, the two displayed
classes and (2 + 3) + (2 − 3) = 4 at D = 12 exhaust the five fields at all heights.
The interval between the finite search and the conditional bounds remains open here for
general triples. The height theorem requires no class number hypothesis. Principality enters
the search.
1


Table 1: Bounds and arithmetic data. The ring is Z[θ]. I, R and S mean inert, ramified and
split.
D

θ
√
(1 +√ 5)/2
√2
√3
(1 + √13)/2
(1 + 17)/2

5
8
12
13
17

2

ε

⌈ε⌉

2

3

5

hD

bD

θ
1+θ
2+θ
1+θ
3 + 2θ

2
3
4
4
9

I
R
R
I
S

I
I
R
S
I

R
I
I
I
I

43.66
46.20
50.43
53.63
56.43

63
67
73
78
82

Two real places and one choice of term

For v | p in a finite Galois extension E/Q containing K write nv = [Ev : Qp ]/[E : Q] and
v = − log | · |v / log p, with v(p) = 1. Over a prime p of K, the total weight is ep fp /2 and
v(X) = ordp (X)/ep on K. Hence for 0 ̸= X ∈ K
XX
p

nv v(X) log p = 12 log |NK/Q X| = 21

2
X

log |σi X|.

(2)

i=1

v|p

This follows by factoring (X) and taking ideal norms. The finite projective sup norms of T
are one by primitivity. Each embedding of K occurs equally often at infinity, giving exactly
(1) for the absolute projective height.

2.1

The fundamental domain

Take a fundamental unit with σ1 ε = ε > 1. Then |σ2 ε| = 1/ε. A common factor εk adds
k log ε and −k log ε to the two log maxima. Consequently M is invariant and the log ratio
changes by 2k log ε. There is exactly one exponent giving
√
ε−1 ≤ M1 /M2 < ε,
max(M1 , M2 ) ≤ ε M.
(3)
The remaining sign can be fixed lexicographically. If equivalence is restricted to fourth powers
of units, the step is 8 log ε, so use [ε−4 , ε4 ) and max(M1 , M2 ) ≤ ε2 M , retaining both signs. An
interval [ε−2 , ε2 ] has insufficient logarithmic width for this latter action. These factors affect
the size of representatives only. The projective comparison has no regulator term.

2.2

A sharp simultaneous choice

For each term let
Pj =

|NK/Q Tj |
.
M1 M 2

At either embedding the three normalized magnitudes are a permutation of 1, x, 1 − x with
0 < x < 1, since the signs separate one term from the other two.
√
Lemma 2.1. One has maxj Pj ≥ r∗ = (3 − 5)/2, sharply for real shapes. If a distinguished
term has product t ≤ 1/50, one of the other products is at least 49/100.
Proof. A common largest term gives product one. Otherwise, after relabeling, the rows are
(1, y, 1 − y) and (x, 1, 1 − x). If x, y < r∗ then the last product exceeds (1 − r∗ )2 = r∗ . Equality
occurs for x = y = r∗ . In fact 1 + θ = θ2 at D = 5 realizes equality, since all three absolute
norms are one and M1 M2 = θ2 .

2


If the distinguished term leads at neither place and the leaders differ, x, y < 49/100 would
force t > (51/100)2 . If it leads at one place, the larger of the other two magnitudes there is
at least 1/2. At the second place both other magnitudes are at least 1 − t. This gives the
asserted 49/100.
Independent scaling of the three entries would destroy the equation. The lemma permits
the same measured term at every place.

3

The cover and the spectral comparison

For a chosen term, change signs to write A = B + C with A measured.
√ Use ai , bi , ci for the
three magnitudes divided by Mi at place i. Enlarge E to contain i = −1, a primitive cube
root ζ, and all roots in the following formulas. The twelve marks and six rational flags are
t4 = −B/C,

U3 = i

1+t
,
1−t

PU = [L(U )],

L(U ) = (1 − U, ζ − ζ 2 U ),

Pω (ω 6 = 1).

(4)
The marks are distinct and avoid all flags. Indeed t avoids 0, ∞, ±1, ±i since ABC =
̸ 0. Put
ρ = ζ − ζ 2 , so ρ2 = −3.
For rows use the height h of [2, Section 2] with finite sup norms and archimedean norm
∥xL∞ ∥2 , where
!
2
1 1/2
T
L∞ L∞ = √
,
det L∞ = 1.
3 1/2 1
√
Under this metric (1, ζ) and (1, ζ 2 ) are orthogonal with squared norm 3. Direct substitution
gives the flags.
j ω 3 primitive rows
Sj = h(Pω )
0 1 (0, 1), (1, −1), (1, 0)
(log 2)/2 − (log 3)/4
1 −1 (2, −1), (1, 1), (1, −2) (log 2)/2 + (log 3)/4
Both Sj are positive. Call the two types short and long.
Define e(U ) = min(1/2, v(1−U )) for integral U at three, and zero otherwise. The minimum
entry valuation of L(U ) is min(0, v(U )) + e(U ), using ζ − ζ 2 U = ρ + ζ 2 (1 − U ). Taking the
determinant against the flag and removing both minima gives the contact
v(U − ω) − min(0, v(U )) + v(ρ) − e(U ) − e(ω).

(5)

For positive contact the mark is [α+sβ], where α represents the flag and α, β form a unimodular
integral basis. Then v(s) is the contact.

3.1

Mean height

Use a bar for the average over the twelve marks. Define

b2 = min{v(1 + t), v(1 − t)} − min(0, v(t)),

δv =




b2 /3

e(U )



0

p = 2,
p = 3,
p > 3.

Let Z(q, x) be the unique positive solution of Z 3 = 3x1/3 Z + q for q > 0, x ≥ 0. It increases
with both parameters, by the sign of the cubic on the positive axis. At a single embedding put
√
√
q = 2( b + c),

x± = b + c ±

q

(b + c)2 − a2 ,

3

R(a, b, c) = 41 log Z(q, x+ )Z(q, x− ) . (6)


Lemma 3.1. Writing Ri = R(ai , bi , ci ), one has
h(PU ) =

X X
H
log 3 R1 + R2
+
+
−
nv δv log p.
12
4
2
p=2,3 v|p

Each Ri < .368.
Proof. Represent a mark by µL(U ) with µ3 = 1−t. The two cubic numerators are 1−t, i(1+t),
so the minimum entry valuation is min(0, v(t))/3 + δv . Primitivity identifies the first term with
1
−v(C)/12. Thus the finite sum includes 24
log |NK/Q C| by (2). At infinity the squared norm
√
2/3
2/3
equals 3(|1+t| +|1−t| ). Combining the contribution of C separately at each embedding
with this norm leaves, after subtracting (log Mi )/12 + (log 3)/4, the quantity 21 log Y with
Y = c1/6 (|1 + t|2/3 + |1 − t|2/3 ),

Y 3 = q + 3(c|1 − t2 |2 )1/3 Y.

The two values c|1 ± t2 |2 sum to 2(b + c) and have product a2 . Each occurs six times. Averaging
proves the formula without a transitivity
√ assumption on the fibre.
√
For a = 1, one has x± = 1 and q ≤ 2 2. At z = 2.087 one has z 3 −3z > 2 2 and z 2 < 4.357.
Otherwise take b = 1, c = 1 − a = r2 , interchanging the last two entries if necessary. Now
q = 2(1 + r) and x± = (1 ± r)2 . For i = 0, . . . , 31 put u = (33 + i)/32, v = (32 − i)/32. On
i/32 ≤ r ≤ (i + 1)/32 use the upper pairs (2u, u2 ), (2u, v 2 ). For each pair (q, x) take the least
integer k in [1, 30000] such that z = k/10000 satisfies
z 3 > q,

(z 3 − q)3 > 27z 3 x.

The products of the two integers in each cell are below 435700000. These 32 integer checks are
given in RealFull/Arch.lean and recomputed by bisection in the verifier. Thus the product
in (6) is below 4.357, whose logarithm is below 1.472 by Section 7.

3.2

Rational marks and stability

In the imaginary quadratic argument the marks are nonrational. Here inversion of a rational line
would give U ∈ Q(ζ) and |U | = 1, since conjugation takes PU to P1/Ū . Then t = (U 3 −i)/(U 3 +i)
√
is purely imaginary and t4 ∈ K ∩ Q( 3), using the real subfield of Q(ζ, i). If D ̸= 12 this
forces t4 ∈ Q. Negating i over Q(ζ) sends t to 1/t, so positivity gives t4 = 1, impossible. At
D = 12 this argument loses its last step. We give a uniform substitute.
R
Use the constant mark P = PU with order profile 21[1,4) , total mass R = 2 14 dz/z 2 = 3/2,
and flag weights wv log p, where wv ≥ 0 has finite support. The choices may depend on the
mark. Divide finite valuations and pivots by log p throughout. Let Dv be the integrated pivot
sum before scalar contact subtraction, in these units, as in [2, Section 2.2]. We use gains
satisfying
gv ≤ (Dv − wv Sj )/R,
gv ≤ wv (log 4)/R.
(7)
Only finitely many gains are nonzero. The second restriction holds for our particular lower
bounds.
Proposition 3.2. If H ≥ 30, then for every mark
XX
p

nv gv log p < h(P ) − .31891.

v|p

P

Proof. Put W = nv wv log p. In the stable case, where every line has mass at most (R+W )/2,
apply thm:E. For a nonrational mark thm:W-stability gives the same estimate at arbitrary
weights since the flag charge is max(Sj , − log 4) = Sj . With a rational mark and an overweight
4


flag the second assertion of that theorem also suffices. Indeed, writing W1 for the flag’s mass
and W2 for the remaining flag mass, we have W1 − W2 > R. Its determinant contact integral
is at most R(h(P ) + Sj ) by the product formula and the determinant bound at infinity. The
excess term in the theorem is nonpositive, and the total flag charge is at least W1 Sj . The flag
is distinct from the mark by (4).
In all these cases the resulting upper bound is h(P ) + Φ. For clarity, with F (x) = x log x
and Γ = γ + log(2π), the same-interval form, reflection form with upper sign, and scalar
contact are respectively
CP = 2[−F (1/4) − F (3/4) − 3Γ/4],
D+ = F (2) − 2F (5/4) + F (1/2),
C0 = 4

X

(1/p − 1/4) log p.

p=2,3

Indeed in reciprocal frequency the interval is [1/4, 1] and the reflection integral has kernel
1/(x + y). Only frequencies u, pu with p = 2, 3 overlap. Reinstating half the scalar contact
and dividing by R gives
CP + D + + C 0
69 log 2 − 7 log 3 − 15 log 5 − 9Γ
=
< −.31891.
(8)
2R
18
The numerical bound is verified in Section 7.
The remaining possibility is an overweight rational mark. Since it is distinct from all flags,
this means R > W . The second inequality in (7) bounds the gain sum by log 4. Write h0 (x)
for the ordinary absolute log sup height of [1 : x]. The metric calculation and e(U ) ≤ 1/2 at
three give h0 (U ) ≤ h(P ) + (log 3)/4. The inverse map and A = B + C give
Φ=

h0 (t) ≤ 3h0 (U ) + log 2,

H ≤ 4h0 (t) + log 2.

Indeed the linear fractional map costs at most log 2 at infinity and has integral coefficients
at every finite place. Adjoining A to the pair B, C also costs at most log 2. Consequently
H ≤ 12h(P ) + 3 log 3 + 5 log 2. At H ≥ 30 this implies h(P ) − .31891 > log 4, as required.

4

Local estimates on the cover

We detail the reduction to first-order coefficients to delimit the dependence on the spectral
input. The tests below are the isolated and paired tests of [1, Sections 4 and 5] on X.

4.1

Two layers

Use A = W (OC♭p ), evaluation ϑ, Frobenius φ, and ξ = p − ⟨p⟩ generating the kernel of
evaluation as in [2, Section 2.2]. A bracket is a Teichmüller lift of compatible p-power roots,
k
so ϑφk ⟨x⟩ = xp . Brackets divide according to valuation by coordinatewise division. In
A[1/p]/(ξ 2 ) write the algebraic lift of s as ⟨s⟩ + ξ∂s, where the coefficient is read by evaluation
in Cp . Use inverse brackets if needed. For compatible brackets products obey the product rule.
A change of roots alters ∂log x = (∂x)/x by an integral element because the ratio of brackets
belongs to 1 + ξA. For integral arguments satisfying a polynomial relation over Zp , its formal
differential evaluated with ∂ is integral. Indeed the polynomial on brackets belongs to ξA, and
the algebraic lifts satisfy the relation modulo ξ 2 . In particular we may differentiate quotients
with unit denominator modulo integral error.
This gives integrality of ∂ on unramified integers by simple-root lifting. In a tame field of
index e0 one has
v(∂log x) ≥ −1,

v(∂x) ≥ max(−1 + 1/e0 , v(x) − 1)
5

(x integral),

(9)


where the first assertion holds for any nonzero x. Apply the polynomial rule to an Eisenstein
uniformizer over the unramified subfield. Its polynomial derivative has valuation 1 − 1/e0 .
Expand integers in the power basis and factor out uniformizer powers for the logarithmic
assertion.
Write z = pk u ∈ [1, 4), 1 ≤ u < p. At fixed u the common column has flag coordinates in
T A, T −1 A for a bracket of valuation uwv /2. First use rational shifts, then continuity as in
[2]. At slot k apply φk to the column and pair with the primitive lifted row. Read evaluation,
then the coefficient of ξ on the kernel. A pivot is the minimum valuation of a nonzero output,
imposing every earlier kernel condition. Sum both pivots with factor p−k and integrate over u
against du/u2 to obtain Dv .
For an integral chart s, suppose v(s) ≥ c0 ≥ 0, v(∂s) ≥ d0 , d0 ≤ c0 . Dropping the
conditions from other slots gives the admissible gain
Ij (c0 , d0 , w) =

2
3

Z 4

dz
min(wz, d0 , 2c0 − wz) 2 − wSj .
z
1


(10)

Indeed after removing the common factor φk (T −1 ) the row on two integral coordinates is
(⟨r⟩, se), with x = v(r) = wz. If x ≤ v(s), the first pivot is x. On its kernel y1 = −⟨s/r⟩y2 + ξy
and the next output is rϑ(y) + ∂s ϑ(y2 ). Otherwise use y2 = −⟨r/s⟩y1 + ξy. The pivots are
then at least v(s) and min(v(s), v(∂s) + x − v(s)). Restoring the common factor subtracts x
in both cases. The minimum is bounded by wz, giving the second part of (7) as well.
Lemma 4.1 (Zero weight). For integral s with v(∂s) ≥ −ℓ, ℓ ≥ 0, one may use gv = −Op (ℓ)
at zero weight, where
Op (ℓ) =

ℓ 2
− (1/p − 1/4)+ min{2, (p + 1)ℓ},
2 3

x+ = max(x, 0).

In particular O2 (ℓ) = (ℓ/2 − 1/3)+ , O3 (1/2) = 5/36 and O3 (1) = 7/18.
Proof. Here is the paired calculation for completeness. Write Ds = ∂s, δ = v(Ds ), and a star
for evaluation. At u, pu read the lower slot first. Its two pivots sum to at least min(0, δ). On
the common kernel
y1 = −⟨s⟩y2 + ξy,
y∗ = −Ds y2,∗ .
Put Y = φy, V = φy2 , a = ⟨s⟩ − ⟨s⟩p , b = φξ = b0 + ξ, b0 = ⟨p⟩ − ⟨p⟩p . The upper output
is bY + (a + ξDs )V . For integral X, v((φX)∗ ) ≥ min(1, pv(X∗ )) by subtracting ⟨X∗ ⟩ before
applying Frobenius.
For δ ≥ −1/p, the first upper pivot is at least p(−δ)+ , since b∗ has valuation one and V∗
has valuation at least p(−δ)+ . On its kernel bY + aV divides by ξ integrally and Ds V∗ is
integral. Thus the weighted pair contributes at least zero.
Otherwise write l = −δ > 1/p. Then y2 = −⟨1/Ds ⟩y + ξz0 , so V = −hY + bZ with
h = ⟨1/Ds ⟩p , Z = φz0 . The first upper pivot is at least one, and on the kernel b∗ (Y∗ + a∗ Z∗ ) =
a∗ h∗ Y∗ . The part b0 (Y + aZ) − ahY has zero evaluation and is divisible by ⟨p⟩, hence by ξ⟨p⟩.
The remaining coefficient Y∗ + a∗ Z∗ + Ds V∗ has valuation at least min(pl − 1, 1 − l). The
weighted pair contributes at least
−l +

1 + min(pl − 1, 1 − l)
= min(0, (2 − (p + 1)l)/p).
p

Use −ℓ on unpaired slots. The upper slots have dz/z 2 -measure (1/p − 1/4)+ . Integration and
division by R give the formula.

6


4.2

The loss to be bounded

All terminating decimals in estimates are rational. Put
∆ = G − 1/12 = 7187/300000,

G = .10729,

T0 = .1162675.

The following strict lower bounds for (10) are checked in Section 7. Blanks are unused.
c0

d0

w0

w1

I0 >

I1 >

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
.50
.370
2
1

(11)

The minimum in (10) is superadditive in the three parameters. Increasing both c0 , d0 by h ≥ 0
on a quarter of each flag type therefore adds at least hT0 to the mean by adding h times the
weights of row two. In particular T0 > G.
Define λv = Gv(A) − gv + δv . For H ≥ 30, (2), Lemma 3.1 and Proposition 3.2 give
∆H <

XX
R1 + R2 G
log 3
nv λv log p.
− log(a1 a2 ) +
− .31891 +
2
2
4
p v|p

(12)

Indeed the target sum on A is G(H + 12 log(a1 a2 )). In particular the coefficient of H on moving
all terms to the right is −∆ < 0. At almost all places the mark is unramified in an integral
chart, so weight and gain zero suffice.

5

Odd primes

At most one term is divisible at a given place. Let m denote its normalized valuation, when it
exists. Thus m ≥ 4 for an unramified base and m ≥ 2 otherwise. Write U0 for U or its inverse
chosen integral. Away from three the matrix of L has unramified entries and unit determinant,
so a nonpositive lower bound on v(∂U0 ) passes to a chart by division by a unit coordinate.
Lemma 5.1. For p > 3 one may take loss at most zero if p ∤ D and at most 1/4 if p | D.
Proof. Both extractions are tame. With three units each extraction is unramified over the
base since 1 − t4 is a unit. Thus ℓ = 0 or 1/2 works by (9). With B or C divisible, take V = t
or 1/t with v(V ) = m/4. Now U 3 = ±i(1 + V )/(1 − V ) is a unit. We may take ℓ = (1 − m/4)+
by (9). Apply Lemma 4.1.
With A divisible, 1 − t4 = A/C places one root at depth m from each of 1, −1, −i, i. Over
the first two, v(U0 ) = m/3 and ℓ = (1 − m/3)+ works. Over the other two, the fractional
linear map has unit derivative and sends −i, i to 1, −1. Each cube root has contact m with a
corresponding flag by (5). Use c0 = m, d0 = m − 1 by (9). For m ≥ 4, the mean gain is at
least (1.157454 + .559256)/4 + (m − 4)T0 > mG. For m ≥ 2 use the last row of (11) on the
short quarter at two and zero weight on the long quarter, then increment. The first half costs
at most 1/6 per mark. The loss is at most
2G + 1/12 − .370/4 + (m − 2)(G − T0 ) < 1/4.
This covers in particular the tame prime 5 = (2θ − 1)2 at D = 5, including half-integral
valuations.
Lemma 5.2. At p = 3 the loss is at most 5/36 if 3 ∤ D and 7/18 otherwise.
7


Proof. If U0 does not reduce to one, divide the second coordinate of L(U ) by the first, first
clearing U if necessary. The coefficient of ∂U0 is ±ρ/(1 − U0 )2 . The derivatives of ζ, ζ 2 have
valuation at least −1/2. Consequently
v(∂s) ≥ min{−1/2, 1/2 + v(∂U0 )}.
With all terms units, t4 reduces to neither zero nor one, the fourth roots are unramified over
the base, and U 3 cannot reduce to one since that requires t ≡ −i. This works in F9 without
imposing B ≡ C. The derivative of U 3 has valuation at least zero for the unramified base
and −1/2 for the ramified base. With B or C divisible, the preceding V has valuation m/4
and v(∂V ) ≥ m/4 − 1. Here U 3 reduces to ±i, and its derivative satisfies the same bounds.
Dividing by 3U 2 and using the chart gives ℓ = 1/2 or 1, respectively.
Now suppose A is divisible. On the half over t ≡ ±1, U03 is tame of valuation m. Divide its
logarithmic coefficient by three to obtain v(∂U0 ) ≥ m/3 − 2. The same choices of ℓ suffice. On
the two other quarters put η = (−1)j , with j = 0, 1 over −i, i respectively. Write (ηU )3 = 1+q0 ,
v(q0 ) = m. Over the tame field containing the fourth roots and ρ, set x = (ηU − 1)/ρ. Then
x3 − ρx2 − x = q0 /ρ3 .
The reduction has derivative −1. The root reducing to zero has valuation m − 3/2. Multiplying
the corresponding U by the cube roots of unity gives all three roots. They are unramified over
this tame field and each lies at depth m − 1 from a vertex. Thus (5) and (9) allow
c0 = m − 3/2 + j,

d0 = c0 − 1,

e(U ) = (1 − j)/2.

For 3 ∤ D start at m = 3 in rows three and four of (11). For 3 | D start at m = 2 with zero
weight in (10). In the latter case the two quarters contribute (−1/4 + 1/2)/4 = 1/16 including
the correction. The respective losses are bounded by
3G + 5/72 − 1/8 − (.226 + .2855)/4 + (m − 3)(G − T0 ) < 5/36,
2G + 7/36 − 1/16 + (m − 2)(G − T0 ) < 7/18.

6

The dyadic place

For 2 | D let j = ord2 D − 2 ∈ {0, 1} and put J = 1 + j/2, L∗ = J + 1/2. For 2 ∤ D put
J = 0, L∗ = 1. The dyadic estimates in [3, Section 5] depend only on these derivative bounds
over the base and its unramified extensions,
v(∂u) ≥ −J (u integral),
v(∂log x) ≥ −L∗ (x ̸= 0).
(13)
√
√
Indeed, for K = Q( d) with squarefree d ≡ 3 mod 4 use π = 1 + d, with Eisenstein
√
polynomial X 2 − 2X + 1 − d and derivative valuation one. For √
even d use π = d with
polynomial X 2 − d and derivative valuation 3/2. This includes 2 = ( 2)2 . The polynomial rule
in the integral power basis gives the first assertion. Factoring out powers of π gives the second.
For integral m = v(x) in the ramified case one may use −J for the logarithmic bound by
writing x = 2m u with u a unit and using ∂2 = 1 for the fixed bracket. Separately, v(∂i) ≥ −1
by the polynomial rule.
Proposition 6.1. If 2 ∤ D the loss is at most 1/6. Otherwise there is exactly one even term
Te , of ideal order n ≥ 4. The following upper bounds hold.
n ̸= 5
23/48 + j/4
n = 5, A a unit at two
29/48 + j/4
n = 5, A divisible at two (5/2)G + 1/12 + j/4
8


Proof. At a ramified dyadic prime the residue field is F2 , forcing exactly one zero residue. We
separate cases by the measured term.
Unit at two. Put m = v(BC) and take V = t or 1/t of valuation m/4. Both 1 ± V are units.
In particular for the all-unit case at inert two, t4 ̸≡ 1 since A/C is a unit. Thus b2 = 0 even on
this F4 branch. If v(∂log(V 4 )) ≥ −L′ , compatibility of brackets gives v(∂V ) ≥ m/4 − 2 − L′ .
Differentiating ±i(1 + V )/(1 − V ) recovers a factor two on ∂V . Since U 3 is a unit one can take
ℓ = max(1, 1 + L′ − m/4),

λv ≤ O2 (ℓ).

For the unramified base use L′ = 0 at zero and L′ = 1 at m ≥ 4. For the ramified base
m = n/2. Use L′ = J for even n, L′ = L∗ for odd n. On each parity the bound decreases
weakly with n. At 4, 5, 7 it gives respectively 5/12 + j/4, 29/48 + j/4, 23/48 + j/4.
Measured valuation at least three. Write m = v(A) ≥ 3. A root t0 = 1 + 2z can be
taken in an unramified extension of the base since
z + 3z 2 + 4z 3 + 2z 4 = −A/(8C)
has simple reduction. At m = 3 the residue of z differs from zero and one. For m > 3 lift zero.
In either case v(z) = m − 3 and 1 + z is a unit. For t = ±t0 the two valuations of 1 ± t are
1, m − 2. Thus b2 = 1 and U 3 is i times a base element after unramified extension. By (13)
use ℓ = L∗ for U0 .
For t = ηit0 , η = ±1, one has b2 = 1/2 and
U 3 + η = −2z

i(1 + z) − ηz
.
1 + 2z(1 + z)

(14)

Both parts of the fraction are units, with logarithmic coefficient of valuation at least −L∗ by
the polynomial rule. The same is true of the logarithmic coefficient of −2z. So U 3 + η has
valuation m − 2 and logarithmic coefficient of valuation at least −L∗ . Take the unique ω 3 = −η
reducing to U . The other two factors are units whose coefficients have valuation at least −L∗ ,
since cubing at U has unit derivative and the cube roots of unity are unramified. The chart
coordinate is U −ω times a unit constant divided by a unit linear expression in U , all coefficients
unramified. Factoring before applying the product rule gives c0 = m − 2, d0 = m − 2 − L∗ .
At m = 3 the isolated test at weight zero gives (1 − L∗ )/2. Incrementing on the two quarters
therefore yields
gv + δv ≥ 12 1/3 − O2 (L∗ ) + 1/6 + (1 − L∗ )/2 + (m − 3)T0 = 2/3 − L∗ /2 + (m − 3)T0 .


Thus the loss is at most 3G − 2/3 + L∗ /2, within the stated bounds.
Measured orders four and five in the ramified case. Here m = v(A) ∈ {2, 5/2}. Use
the quadratic substitution
t2 = 1 + 2z,

z 2 + z = −A/(4C),

W =

2
,
t−1

W 2 = D0 (1 + W ),

D0 = 2/z. (15)

The two roots z are unramified over the base by the unit derivative. Each accounts for half
the marks. Their valuations are 0, 0 at two and 0, 1/2 at 5/2, by their sum and product. Put
s = v(z). Since v(D0 ) = 1 − s > 0, the quadratic first forces positive valuation of W and then
gives
v(W ) = (1 − s)/2, v(2W − D0 ) = 1 − s, b2 = v(1 − t) = (1 + s)/2.
9


Here v(1 + t) = v(1 − t) < 1 and U 3 = −i(1 + W ). With Ls = J + s, (13) and the
integral-valuation improvement give v(∂D0 ) ≥ 1 − s − Ls . The polynomial rule makes
(2W − D0 )∂W − (1 + W )∂D0 integral. Since Ls ≥ 1, one obtains v(∂W ) ≥ −Ls and can use
ℓ = Ls for U . The two loss bounds are therefore
2G + O2 (J) − 1/6 ≤ 23/48 + j/4,
1
(5/2)G + 2 (O2 (J) + O2 (L∗ )) − 5/24 = (5/2)G + 1/12 + j/4.
The 5/24 is the mean of b2 /3 on the two halves.

7

Global bound and numerical certificates

Let d>3 =

Q

p|D, p>3 p and put

(

L3 =

5/36 3 ∤ D,
7/18 3 | D.

To combine the choice of term with the cost at two, set L2 = .963G/2 + (log 2)/6 for 2 ∤ D.
For 2 | D use j = ord2 D − 2 and set


L2 = max .963G/2 + (23/48 + j/4) log 2,
.714G/2 + (29/48 + j/4) log 2,

(16)

(G/2) log 50 + ((5/2)G + 1/12 + j/4) log 2 .
The claimed general bound is
.368 − .31891 + (1/4 + L3 ) log 3 + L2 + (log d>3 )/4
h(D) = max 30,
.
∆


(17)

Proof of Theorem 1.1. We may assume H ≥ 30. For 2 ∤ D, or 2 | D and n ̸= 5, measure a
term of maximal absolute norm. By Lemma 2.1, a1 a2 ≥ r∗ > .3819, hence − log(a1 a2 ) < .963.
At n = 5, let t = |NK/Q Te |/M 2 . If t ≤ 1/50 measure the larger of the two remaining terms
by absolute norm. Then − log(a1 a2 ) ≤ log(100/49) < .714. Otherwise measure Te , paying at
most (G/2) log 50 for its size. Proposition 6.1 gives (16). This switch compares a product of
two normalized magnitudes, since a small magnitude at just one place need not identify a
suitable term at the other.
The weights above each rational prime sum to one. In particular a split prime incurs no
extra factor and each ramified prime p > 3 costs at most (log p)/4. Substituting Lemmas 3.1,
5.1 and 5.2 into (12) proves (17). We give the strict numerical checks next.
Logarithms and the spectral constant. Remove powers of two to reduce to 1 ≤ x ≤ 2.
Putting y = (x − 1)/(x + 1), integration of the geometric series gives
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

For 2, 3, 5, 13, 17 the floors of 108 log x are
69314718,

109861228,

160943791,

256494935,

283321334.

Those for 4.357, 10000/3819, 100/49 are 147178374, 96259648, 71334988. In each case add one
P
for the ceiling. For γ use the lower bound 100
k=1 1/k−log 100−1/200. Indeed Hn −log n−1/(2n),
with Hn the harmonic number, increases to γ by the trapezoid inequality for 1/x. For π use
10


Machin’s identity 16 arctan(1/5) − 4 arctan(1/239) with eight and five terms respectively of
the alternating series. This gives π > 3.1415926 and (8) by the log enclosure. The Lean
calculation rounds harmonic and arctangent terms down at scale 1012 , allowing one unit for
each subtracted term. For the log series it rounds down at 1013 , allowing thirteen units plus
the geometric tail for the upper bound.
Gains and final substitution. For a positive weight in (11), put l = d0 /w, h = min(4, (2c0 −
d0 )/w). One has 1 ≤ l ≤ h ≤ 4. Integrating the three pieces of (10) gives
3
2 Ij = w(log(lh/4) − Sj ) + w + (2c0 − d0 )/h − c0 /2.

Use the lower log endpoint and an upper bound for Sj . Independently the verifier cuts at every
intersection, using α log(v/u) + β(1/u − 1/v) on [u, v] when the active numerator is αz + β.
It chooses the log endpoint according to the sign of α. Replacing positive logarithms in (17)
by upper endpoints, with log 50 = log 2 + 2 log 5, gives a quantity below hD in each row. The
second branch dominates the rounded maximum in (16). Finally hD < bD (69314718/108 ).

8

Enumeration modulo units

Write θ2 = t0 θ − k0 . For the five rows in order the pairs (t0 , k0 ) are (1, −1), (0, −2), (0, −3),
(1, −3) and (1, −4). The signed norm N satisfies
4N (a + bθ) = (2a + t0 b)2 − Db2 ,

D = t20 − 4k0 .

Factoring the basis polynomial modulo 2, 3, 5 gives Table 1. For example the roots at 3 for
D
√ = 13 are 0, 1, while at D = 5, 8 there is no root. The real quadratic Minkowski bound
D/2 is below two through D = 13. For D = 17 both primes of norm two are principal by
N (1 + θ) = −2 and conjugation. This proves principality for each of the five rings.
The units in Table 1 have norm −1 except at D = 12, where the norm is one. They are
fundamental. Indeed, if 1 < σ1 u√< ε for a unit u = a + bθ, then |σ2 u| < 1. With E0 = ⌈ε⌉
this gives |2a + t0 b| < E0 + 1, |b| D < E0 + 1, hence |a|, |b| ≤ E0 . √
Testing norm ±1 in these
boxes gives no such u. All comparisons use the sign of 2a + t0 b + b D, obtained by squaring
only when the two summands have opposite signs. Reduction by powers of ε now gives the
full unit group.
Table 2: Complete classes for M ≤ 220 . Each pair (a, b) means a + bθ. The right column
records the three absolute norms in the same order.
D
T1
T2
T3 absolute norms
5
8
12
13
17

(−1, 1)
(−3, 2)
(−8, 0)
(−2, −1)
(−17, 2)
(−2, 5)
(−151, 59)
(−41, 16)
(−25, −16)
(−5, 2)
(−3, −2)

(0, −1)
(0, −4)
(−1, 0)
(−2, 1)
(−15, −2)
(−1, 0)
(−92, −59)
(−11, −1)
(−12, 1)
(−4, 3)
(−1, −3)

11

(1, 0)
(3, 2)
(9, 0)
(4, 0)
(32, 0)
(3, −5)
(243, 0)
(52, −15)
(37, 15)
(9, −5)
(4, 5)

1, 1, 1
1, 32, 1
64, 1, 81
1, 1, 16
243, 243, 1024
81, 1, 81
32, 32, 59049
1, 128, 1024
1, 128, 1024
1, 32, 64
1, 32, 64


Proof of Theorem 1.2. Set B0 = 220 and N0 = B02 . Every term has absolute norm at most N0 .
In these principal rings the full list of 4-full generators up to units comes from
7
Y
j

xj ,

7
Y

xj ̸= 0,

j=4

|N (xj )|j ≤ N0 .

(18)

j=4

Indeed, write each positive prime order 4k + s, 0 ≤ s < 4, as 4(k − 1) + (4 + s). Conversely all
positive orders in these products are at least four.
Reduce individual generators by (3) for a singleton, taking positive first embedding. At
absolute norm at most n these satisfy
q

p

|2a + t0 b| ≤ 2 E0 n,

|b| ≤ 2 E0 n/D.

1/j

Test this box for n = ⌊N0 ⌋ for each j, including the exact norm and domain restrictions.
Multiply in decreasing order 7, 6, 5, 4, reducing and removing duplicates after each step.
Discarding products above the cutoff is safe because the absolute norms are positive integers.
Choose a term x of largest absolute norm and use a common unit to put x in its reduced
form. By Lemma 2.1,
√
|N (x)| ≥ M 2 /3, Mi ≤ M 2 /|σ3−i x| ≤ 3ε M.
p

The second inequality uses |σ3−i x| ≥ √
|N (x)|/ε. Thus all three terms are in the box of both
real absolute values at most L = 1 + ⌊ 3E0 N0 ⌋. For each generator list the powers of ε in
both directions until the increasing magnitude exceeds L. The decreasing one stays within the
box. Include both signs. The respective numbers of generators and signed elements are
D

5

8

12

13

17

generators
1261 2579 3970 3087 6945
signed elements 28730 34482 36952 32034 45826
As a check independent of the unit reduction, count all 4-full ideals by norm. For each
P
prime ideal of norm q ≤ 1024 use the factor 1 + j≥4 q −js in the Dirichlet series, truncating
the product at norm N0 . Reduction of the basis polynomial determines the factors, with two
distinct factors at a split prime. The coefficient at every norm agrees with the generator count.
For distinct generators of equal absolute norm n the code also checks that the two coordinates
of xȳ are not both divisible by n, which rules out any duplicate ideal.
At least one other term is negative at the first embedding. Loop over every reduced x and
positive first-embedding y in the box and test z = y − x for membership, forming (x, −y, z).
Pairs sharing a prime above two are skipped. At D = 17 the two roots 0, 1 are tested separately.
The lookup key is a + Sb, with stride S equal to one plus three times the largest absolute first
coordinate in the signed list. A sum of three keys vanishes exactly when both coordinate sums
vanish.
For x = a + bθ, z = c + eθ, impose


gcd N (x), N (z), ae − bc, a(c + t0 e) + k0 be = 1.

(19)

The index of the lattice generated by x, θx, z, θz is the gcd of its two-row minors by Smith
normal form. The other minors are integral combinations of those shown. Thus the test is
exactly (x, z) = OK , equivalent here to pairwise coprimality. Using only the two norms could
lose solutions at split primes.
Finally test M1 M2 ≤ N0 in the ordered quadratic field. Balance the triple by (3), sort the
coordinate pairs and keep the lexicographically larger sorted list under the two global signs.
The distinct outputs are Table 2. For each entry the accompanying Lean proofs give a unit
times a power of exponent at least four, and for each row a Bézout identity for the first two
entries.
12


8.1

Two unit terms at larger heights

Proof of Theorem 1.3. Divide by one unit and interchange the two if needed. The triple has
the form (1, sεk , −1 − sεk ), s = ±1, k ≥ 0, excluding a zero last term. Then M 2 ≥ εk . By
Theorem 1.1 it suffices to test εk < 22bD , also imposing M 2 < 22bD exactly. If the third term is
4-full then its absolute norm n is 4-full over Z by the ideal norm formula. Sieve by increasing
primes. Reject if a positive order is below four, otherwise remove the entire prime power.
When the next prime p satisfies p8 > nrem > 1, a 4-full residual would have to be a single prime
power. Reject unless it is an exact e-th power for some 4 ≤ e ≤ ⌊log2 nrem ⌋. This last test is
necessary only. The sieve through 2000000 suffices for all cases. The counts and remaining
tuples are
D k strictly below (k, s, n)
5
8
12
13
17

182
106
77
91
55

(1, +, 1), (1, −, 1), (2, −, 1), (6, −, 16)
(4, −, 32)
(2, +, 16)
(6, −, 1296)
(2, −, 64)

For the last candidates at 5, 13, 17 the identity ε2l − 1 = εl (εl − ε−l ), with l = 3, 3, 1, gives
third terms associated to 4, 36, 8, respectively. Each fails at an unramified dyadic prime.
Equivalently, test the reduced third terms in (18) at norm cutoff 1296. The others give exactly
the three stated classes. The computation through the displayed cutoffs is unconditional.
Verification boundary. The Python verifier uses integer and rational operations, including
the order comparisons in the real fields. A separate small search checks prime ideal fourth
powers by their lattice generators at M ≤ 32. The Lean 4.36.0 development certifies polynomial
identities, the selection inequalities, finite unit and residue tests, the rational endpoints and
local loss comparisons, the final numerical implications, and the eleven example witnesses. In
the final implication the rational test value can be the proposed cap itself if H reaches it. No
rationality of H is assumed. The spectral input, local field and real analysis arguments, and
exhaustiveness of the search are outside the formalization.

References
[1] OpenAI. Beal’s conjecture and primes of order three. Family 385, 14 December 2026.
Theorem 1.3 (thm:eisenstein) and Sections 3–5. Preprint.
[2] OpenAI. Absolute spectral height inequalities on the projective line. Family 385, 14 December
2026. Theorems 2.1 (thm:E) and 3.3 (thm:W-stability). Preprint.
[3] L. Eriksson. Primitive 4-full sums in eight imaginary quadratic rings. 15 December 2026.
ARR-2026-1MXBJJXZ5A8V0RPQ.

13
