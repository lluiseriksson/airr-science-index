# Primitive k-full sums in three Euclidean rings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/](https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/ARR-2026-7JSPGR3SHP8WJT6B-v1.pdf](https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/ARR-2026-7JSPGR3SHP8WJT6B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7JSPGR3SHP8WJT6B` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** k-full numbers, Beal conjecture, Gaussian integers, Eisenstein integers, height bounds, spectral height inequality, abc-type sums, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267jspgr3shp8wjt6b.v1](https://n2t.net/ark:/77985/a1arr20267jspgr3shp8wjt6b.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive k-full sums in three Euclidean rings. AIRR.SCIENCE, ARR-2026-7JSPGR3SHP8WJT6B (v1). https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/

```bibtex
@article{arr_2026_7jspgr3shp8wjt6b,
  author  = {Lluis Eriksson},
  title   = {{Primitive k-full sums in three Euclidean rings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7JSPGR3SHP8WJT6B (v1)},
  url     = {https://airr.science/papers/ARR-2026-7JSPGR3SHP8WJT6B/},
}
```

## Abstract

Let x+y+z=0 have nonzero pairwise comaximal terms in the integers, the Gaussian integers or the Eisenstein integers, and suppose each positive prime ideal order is at least k >= 5. Assuming the absolute spectral height inequality of OpenAI (Family 385, December 2026), we prove that the only solution up to symmetry is (1, omega, omega^2) in the Eisenstein ring. For k = 5 the strict bounds on the largest modulus are 2^27, 2^42 and 2^41, respectively. Independent of that assumption, exact searches give the asserted classification through 2^80, 2^42 and 2^41, inclusively. We use a single cover of degree twelve, track the two flag costs as the minimum order increases, and prove strict decrease of the resulting logarithmic bounds. We give the local estimates, the finite reduction and the scope of the accompanying kernel certificates. The classification at all heights is conditional on the cited OpenAI preprint, which has not been refereed; the finite classifications, the two-unit classification and the collinear exclusion through 2^60 are unconditional. A companion Lean 4.36.0 library (81 theorems, standard axioms only, no sorry) checks the flag and chart algebra, the fee bound, pivot and local loss inequalities, budgets, caps and finite tables, and an exact integer and rational Python and C++ verifier reproduces every constant and all five searches (about 7.1 billion pair comparisons per implementation).

## Full Text

AIRR.SCIENCE · ARR-2026-7JSPGR3SHP8WJT6B v1 [Number Theory] 16 Dec 2026


                                                                                        Primitive k-full sums in three Euclidean rings
                                                                                           Spectral height bounds and exact classifications for k ≥ 5

                                                                                                                         Lluis Eriksson

                                                                                                                     16 December 2026


                                                                                                                           Abstract
                                                                                    Let x + y + z = 0 have nonzero pairwise comaximal terms in the integers, the Gaussian
                                                                               integers or the Eisenstein integers. Suppose each positive prime ideal order is at least five.
                                                                               Assuming the absolute spectral height inequality, we prove that the only solution up to
                                                                               symmetry is (1, ω, ω 2 ) in the Eisenstein ring. The strict bounds on the largest modulus are
                                                                               227 , 242 , 241 , respectively. Independent of that assumption, exact searches give the asserted
                                                                               classification through 280 , 242 , 241 , inclusively. We use a single cover of degree twelve, track
                                                                               the two flag costs as the minimum order increases, and prove strict decrease of the resulting
                                                                               logarithmic bounds. We give the local estimates, the finite reduction and the scope of the
                                                                               accompanying kernel certificates.


                                                                          1    Statements and hypotheses
                                                                          Let O = Z, Z[i], Z[ω], with i2 = −1 and ω = exp(2πi/3). Write K = Frac O. We take signed
                                                                          triples T = (x, y, z) ∈ (O \ {0})3 with x + y + z = 0, and identify permutations and simultaneous
                                                                          multiplication by a unit. Conjugation is retained unless it follows from these operations.
                                                                          Primitivity means pairwise comaximality. For integral k ≥ 5 we impose

                                                                                                    ordp (xyz) ∈ {0} ∪ Z≥k         for every prime ideal p.

                                                                          Primitivity makes this a termwise condition. Write M = max(|x|, |y|, |z|), with ordinary complex
                                                                          modulus, and H = log M . Logarithms are natural. Decimals denote rationals.

                                                                          Spectral hypothesis. We assume the absolute spectral height inequality [E, Theorem 2.1]
                                                                          with its unrestricted-weight consequence [E, Theorem 3.3]. We refer to this input as (S). The
                                                                          reduction of [B] supplies the cover, the metric and the local coefficient method. We reproduce
                                                                          the relevant argument with the profile of [C]. We use no classification or height bound from
                                                                          those papers as an extra assumption.

                                                                          Theorem 1.1 (Conditional classification). Assume (S). For every k ≥ 5 there are no primitive
                                                                          k-full sums in Z or Z[i]. In Z[ω] there is exactly one class, represented by (1, ω, ω 2 ).

                                                                          Theorem 1.2 (Conditional height). Assume (S). For each ring the strict comparison bound
                                                                          H < HO (k) of (13) decreases strictly with k. For k = 5, 6, 7 we have H < h and M < 2b with
                                                                          the following entries. The last column gives a second bound H < C/(k − 1) for all k ≥ 5.

                                                                                                             5                 6                 7
                                                                                                O                h   b             h   b             h   b     C
                                                                                               Z   18.49853 27 17.25777 25 16.59019 24 330
                                                                                              Z[i] 28.90997 42 24.53360 36 23.58457 35 1594
                                                                                              Z[ω] 28.04765 41 26.16640 38 25.15420 37 955

                                                                                                                               1


Theorem 1.3 (Unconditional classification in finite ranges). For k ≥ 5 the conclusion of
Theorem 1.1 holds without (S) through the following inclusive limits.

                       O     M ≤ distinct 5-full ideals primitive classes
                       Z       280                      912252                    0
                      Z[i]     242                      927114                    0
                      Z[ω]     241                      408570                    1
Here an ideal in the count is principal with a generator in the indicated range. With at least
two unit terms the classification holds unconditionally at every height. On real lines through
zero we exclude all solutions in both quadratic rings unconditionally through 260 .
Deduction of Theorem 1.1. Every such triple is already 5-full. Apply Theorem 1.2 at five, then
Theorem 1.3. The surviving triple has unit terms and hence qualifies at every order.

    All three finite searches therefore cover the full respective conditional windows. This includes
both five and six over the integers. The step excluding heights above the searches still uses (S),
also on rational lines. The word sharp here concerns rounding of an explicit comparison with
specified local tests. For example reducing any displayed h by 10−5 would go below its exact
comparison bound. We make no optimality claim among profiles. In fact Theorem 1.1 leaves
only a height-zero example.

Relation to the sources. The integer bounds of [B, Theorem 1.2 and Corollary 7.3] already
address the stronger problem with order four. Theorem 1.3 there gives an Eisenstein bound at
four. The calculations in [I, C] treat quadratic and cyclotomic fields, respectively. We retain
the order profile and common-kernel calculation of [C] and the dyadic changes of variables of
[I]. The changes that matter here are a calibration at three different orders, the use of the
half-integral valuation grid at two, the real archimedean estimate, and a residue reduction that
makes the quadratic searches reach their conditional bounds.


2    A single comparison on the fibre
Each ring is Euclidean for the absolute norm. In the complex cases round the two lattice
coefficients with errors at most 1/2, giving squared error at most 1/2 or 3/4. Thus every ideal
has a generator. For the quadratic rings reduce X 2 + 1 or X 2 + X + 1 modulo a prime. A double
root occurs at two or three, respectively. Otherwise roots exist precisely for p ≡ 1 modulo four
or three, by cyclicity of the multiplicative group. In the split case the two ideals have norm p,
in the inert case one has norm p2 , and at the double root the unique prime has norm p and
ramification index two.
    Choose a finite Galois field E/Q containing the fibre below and all auxiliary algebraic
numbers. At v | p put nv = [Ev : Qp ]/[E : Q] and v = − log | · |v / log p. Thus v(p) = 1, and on
K, v = ordp /ep . The weights over each prime of K sum to ep fp /[K : Q]. Since all archimedean
moduli coincide, the product formula gives

                           log |X| =           nv v(X) log p      (0 ̸= X ∈ K).                      (1)
                                       X

                                       p,v|p

The finite projective maxima of T are one, so H is the absolute logarithmic projective height.
Choose a term of modulus M and write A = B + C with this term measured, changing signs as
needed. Put (a, b, c) = (|A|, |B|, |C|)/M , so a = 1. Take i2 = −1, ρ = ω − ω 2 , so ρ2 = −3. The
twelve marks of the cover X in [B, Section 3] are
                                    1+t
        t4 = −B/C,         U3 = i       ,         PU = [L(U )],       L(U ) = (1 − U, ω − ω 2 U ).   (2)
                                    1−t

                                                       2


All are distinct. They avoid the flags Pτ , τ 6 = 1, since t avoids 0, ∞, ±1, ±i. Define h as in
[E, Section 2] by summing the weighted logarithms of the finite sup norms and averaging the
logarithm of the archimedean row norm ∥xL∞ ∥2 given by

                                       2
                                                         !
                                               1 1/2
                                   ∞ = √
                               L∞ LT                 ,             det L∞ = 1.
                                            3 1/2 1
                                                                     √
Then (1, ω) and (1, ω 2 ) are orthogonal with squared norm               3. Substitution gives the rational
flags and their positive heights Sj .

                          j    τ3      primitive rows        Sj
                          0 1   (0, 1), (1, −1), (1, 0) (log 2)/2 − (log 3)/4
                          1 −1 (2, −1), (1, 1), (1, −2) (log 2)/2 + (log 3)/4

Put e(U ) = min(1/2, v(1 − U )) for integral U at three, and zero otherwise. The minimum entry
valuation of L(U ) is min(0, v(U )) + e(U ), by subtracting ω 2 times its first entry from its second.
The determinant against a flag, after removal of both minima, has valuation

                              v(U − τ ) − min(0, v(U )) + v(ρ) − e(U ) − e(τ ).                               (3)

For positive contact this equals v(s) for PU = [α + sβ], with α the primitive flag and α, β an
integral unimodular basis.

Lemma 2.1. Every mark of (2) is nonrational.

Proof. Complex conjugation takes PU to P1/U . A rational line would give |U | = 1, hence
|1 + t| = |1 − t|. Then t is purely imaginary, so −B/C = t4 > 0. Nonzero opposite terms have
|B + C| < max(|B|, |C|), impossible by the choice of A.

2.1    Mean height
Let a bar denote the arithmetic mean over all twelve marks. Set
                                                                                
                                                                                b2 /3
                                                                                
                                                                                         p = 2,
              b2 = min{v(1 + t), v(1 − t)} − min(0, v(t)),               δv =     e(U )   p = 3,
                                                                                
                                                                                0
                                                                                
                                                                                          p > 3.

Write Zq (y) for the unique positive root of Z 3 = 3yZ + q for q > 0, y ≥ 0, and define
                     q                             √   √                                              1/3
      x± = b + c ±       (b + c)2 − a2 ,     q = 2( b + c),           R(a, b, c) = 14         log Zq (x± ).
                                                                                          X

                                                                                          ±

Lemma 2.2. At a = 1 put R = R(1, b, c). Then

                     log 3                                                                    O = Z,
                                                                            (
                H                                                               .36786382
       h(PU ) =    +       +R−       nv δv log p,            R < AO =
                               X
                12     4       p,v|p
                                                                                .40076626     otherwise.

Proof. Use µL(U ) with µ3 = 1 − t. The cubic numerators 1 − t, i(1 + t) give minimum entry
valuation
  √       min(0, v(t))/3 + δv = −v(C)/12 + δv by primitivity. At infinity the squared norm
is 3(|1 + t|2/3 + |1 − t|2/3 ). By (1) combine the term for C separately at each embedding.
Removing (log M )/12 + (log 3)/4 leaves 21 log Y , with

                Y = c1/6 (|1 + t|2/3 + |1 − t|2/3 ),         Y 3 = q + 3(c|1 − t2 |2 )1/3 Y.

                                                     3


The two arguments c|1 ± t2 |2 have sum 2(b + c) and product a2 . Each occurs six times,
independently of the Galois orbits on the fibre.                                             √
    Over Z the terms B, C have the same sign, so b + c = 1. Thus x+ = x− = 1 and q ≤ 2 2.
The positive root is below 2.087, since (2.0873 − 3 · 2.087)2 > 8 with positive difference. Thus
R < 21 log 2.087. In general write F (x) = log Zq (x1/3 ). At fixed q, implicit differentiation
gives xF ′ (x) = (Z 3 − q)/(3(2Z 3 + q)), increasing in x. Thus increasing b + c increases the
sum of the two values, since x+ x− = 1 and x+ ≥ 1√increases. The root increases in q, so use
b = c = 1. At (1,√1, 1), the two cube roots of 2 ± 3 are below 1.55114, .64470, respectively,
using 1.73205 < 3 < 1.732051. Substitution bounds the two Z’s by 2.50061, 1.98681, giving
the claim by Section 5.

2.2    The profile and its spectral constant
At every frequency with positive order use the same mark P = PU . Our profile, its mass and
logarithmic integral are
                                                  dz    23                     dz
                                          Z                            Z
  a(z) = 1[1,9/2) (z) + 1[4/3,4) (z), R = a(z) 2 = ,             B∗ = a(z)         = log(27/2). (4)
                                                  z     18                      z
The argument z distinguishes the profile from a normalized magnitude. We chose the lower
double endpoint 4/3 so that multiplication by three takes it to the upper endpoint four. Thus at
three the double interval never meets a translate of itself, while the initial singleton constrains
a double slot. At two the tail above four creates an additional singleton on a short interval of
base frequencies. At each finite place choose a rational flag with weight wv log p, where wv ≥ 0,
finitely supported. Choices can depend on P . Denote its height by Sv . Let Dv be the integrated
pivot sum of [E, Section 2] before scalar subtraction, divided by log p.
     We may use any finitely supported gains satisfying
                                               Rgv ≤ Dv − wv Sv .                                        (5)
                                                            p,v|p nv gv log p < h(P ) + f∗ with f∗ = −.33454.
                                                        P
Proposition 2.3. Assume (S). For each mark
Proof. Use the same nonrational mark on every interval. The order mass R is distributed
equally on its conjugates. The stability condition in [E, Theorem 2.1] asks that no line carry
more than half of the sum of this mass and the flag masses nv wv log p. By Lemma 2.1 we can
apply [E, Theorem 3.3] without checking stability, with the charge max(Sv , −B∗ /2) = Sv , since
both flag heights are positive. More precisely, if C 0 is the sum of the scalar contacts, CP the
direct form and D+ the upper reflection form, the specialized input is
                             nv (Dv − wv Sv ) log p − 12 C 0 ≤ Rh(P ) + 21 (CP + D+ ).
                     X

                     p,v|p

After (5) and division by R, the upper bound is h(P ) + Φ, where 2RΦ = CP + D+ + C 0 . We
detail the evaluation. Write F (x) = x log x, F (0) = 0, Γ = γ + log(2π). In reciprocal frequency
the intervals (l, h, w), with w now denoting the order, are
                              (2/9, 1/4, 1),       (1/4, 3/4, 2),      (3/4, 1, 1).
The same-interval terms in CP are 12 w2 [F (h) − F (l) − F (h − l) − (h − l)Γ]. For each pair h ≤ s
with second interval (s, t, v) add − 21 wv[F (t − l) − F (s − l) − F (t − h) + F (s − h)]. Reflection with
the upper sign gives for every ordered pair, including repetitions, 14 wv[F (h + t) − F (h + s) −
F (l + t) + F (l + s)]. These are the two kernels of [E, Section 2] integrated using F ′′ (x) = 1/x.
The scalar overlap at q = pk > 1 contributes log p times wv |[l, h] ∩ [s/q, t/q]|. Only q = 2, 4, 3
                                                               P

contribute, with coefficients 29/36, 1/36, 2/9. Reinstating half the scalar contact gives
       368Φ = 100 log 2 + 626 log 3 − 160 log 5 − 88 log 11 + 34 log 17 − 38 log 19 − 164Γ.              (6)
Section 5 verifies Φ < −.33454.


                                                        4


3     A singleton followed by two layers
We give the local calculation in units of log p. The construction and the estimate for two
consecutive double slots are from [B, Section 4]. We include the common-kernel details to
specify how we combine the three frequencies.

3.1   Local coefficients and isolated tests
Let A = W (OC♭p ) be the Witt ring with Frobenius φ, evaluation ϑ, and kernel generated by
                                                                                                  k
ξ = p−⟨p⟩. A bracket denotes a Teichmüller lift of compatible p-power roots. Thus ϑφk ⟨x⟩ = xp ,
and brackets divide according to valuation by coordinatewise division. In A[1/p]/(ξ 2 ) write
the algebraic lift of s as ⟨s⟩ + ξ∂s, where the coefficient is read by evaluation in Cp . Here s
is algebraic over Qp , and its lift is the unique lift of the chosen root of its separable minimal
polynomial across the square-zero ideal. Use inverse brackets if needed. For compatible brackets
products obey the product rule. Changing roots alters ∂log x = (∂x)/x by an integral element,
since the bracket ratio belongs to 1 + ξA. For integral arguments satisfying a polynomial
relation over Zp , its formal differential evaluated with ∂ is integral. Indeed the polynomial on
brackets belongs to ξA, whereas the algebraic lifts satisfy the relation modulo ξ 2 . This allows
the quotient rule modulo integral error for unit denominators.
     Unramified integers have integral coefficient by simple-root lifting. In a tame field of index
e0 ,
        v(∂log x) ≥ −1 (x ̸= 0),         v(∂x) ≥ max(−1 + 1/e0 , v(x) − 1) (x integral).         (7)
Indeed the derivative of an Eisenstein polynomial at a uniformizer has valuation 1 − 1/e0 . Use
the integral power basis over the unramified subfield, then factor off uniformizer powers for the
logarithmic assertion. With the fixed bracket ∂p = 1.
     Write z = pj u, 1 ≤ u < p. For each u use one common column with flag coordinates in
T A, T −1 A for a bracket of valuation uwv /2. Start with rational shifts and use continuity of
the pivots as in [E, Section 2]. At slot j apply φj to the column and pair with the primitive
lifted row. Read evaluation, then at order two the coefficient of ξ on the kernel. A pivot is
the minimum valuation of a nonzero output, imposing every earlier kernel condition. Sum the
pivots with factor p−j and integrate against du/u2 to obtain Dv .
     For an integral chart s with v(s) ≥ c0 ≥ 0, v(∂s) ≥ d0 , d0 ≤ c0 , dropping conditions from
other slots gives the admissible gain
                                            1
                                                Z 9/2                       !
                                                                   dz
                         Ij (c0 , d0 , w) =              Ia(z) (wz) 2 − wSj ,                   (8)
                                            R    1                 z
where in the integrand the two functions are
                  I1 (x) = min(x/2, c0 − x/2),           I2 (x) = min(x, d0 , 2c0 − x).
Here w = wv and the subscript of I indexes the flag type. Indeed after removing the common
shifted factor from the second coordinate the row on two integral coordinates is (⟨r⟩, sb), with
x = v(r) = wz, and we enlarge the inputs to arbitrary integral coordinates. If x ≤ v(s), the lower
kernel has y1 = −⟨s/r⟩y2 + ξy, so the second reading is rϑ(y) + ∂s ϑ(y2 ). Otherwise use y2 =
−⟨r/s⟩y1 +ξy. The first pivot then equals v(s) and the next is at least min(v(s), v(∂s)+x−v(s)).
Restoring the common factor subtracts x/2 per layer. These bounds are nondecreasing in the
two valuation bounds, so one may replace the actual values by c0 , d0 .

3.2   Zero weight and consecutive slots
A word such as 121 specifies slot orders in increasing frequency. Write s in any integral
unimodular chart, Ds = ∂s, l = max(0, −v(Ds )). Use a star for evaluation. All the following
pivots are at zero weight, so changing the integral basis does not affect the lattice.

                                                     5


Lemma 3.1. For the word 12 the sum of the two upper pivots, before the factor 1/p, is at least

                                       min{1, v(s − sp ), 1 − l}.

For 21 the upper pivot is at least min(1, pl). In particular, at p = 2, if v(s) ≥ 1/2 and
0 ≤ l ≤ L, L ≥ 1, the word 121 contributes at least (1 − L)/2 + 1/4 against du/u2 .

Proof. For 12 the lower pivot is zero. Its kernel imposes y1 = −⟨s⟩y2 + ξy. Set

          Y = φy,    V = φy2 ,      as = ⟨s⟩ − ⟨s⟩p ,     b = φξ = b0 + ξ,   b0 = ⟨p⟩ − ⟨p⟩p .

The upper output is bY + (as + ξDs )V . Write α = v(s − sp ). The first pivot is at least min(1, α)
since v(b∗ ) = 1. On its kernel v(V∗ ) ≥ (1 − α)+ , where x+ = max(x, 0). The term bY + as V is
divisible by ξ in A. Thus the second pivot is at least min(0, (1 − α)+ − l), giving the asserted
minimum. When s = sp the same argument uses Y∗ = 0.
    For 21 the second lower equation is y∗ = −Ds y2,∗ . In particular v(y2,∗ ) ≥ l. For integral X
one has v((φX)∗ ) ≥ min(1, pv(X∗ )) by subtracting ⟨X∗ ⟩ before applying Frobenius. This gives
the required lower bound on the first reading b∗ Y∗ + as,∗ V∗ . For 121 apply this last argument to
the middle and upper slots, retaining the earlier constraints. Indeed after a Frobenius shift their
columns form a subset of the same integral lattice. The middle pivots and last pivot together
contribute at least

                      2 min(1/2, 1 − l) + 4 min(1, 2l)         ≥ (1 − L)/2 + 1/4.
                      1                   1


For l ≤ 1/2 the first term already gives 1/4. This use of the actual l avoids assuming a positive
final pivot when only an upper bound on l is known.

Lemma 3.2. At p = 2 the word 22 contributes at least min(0, (2 − 3l)/2) against du/u2 .

Proof. The lower pivots sum to at least −l. For l ≤ 1/2 the first upper pivot is at least 2l and
Ds V∗ is integral on the kernel. This suffices. Otherwise use the second lower equation to write
y2 = −⟨1/Ds ⟩y + ξz0 , giving V = −hY + bZ, h = ⟨1/Ds ⟩2 , Z = φz0 . The first upper pivot is
at least one. On its kernel
                                   b∗ (Y∗ + as,∗ Z∗ ) = as,∗ h∗ Y∗ .
The part b0 (Y + as Z) − as hY has zero evaluation and is divisible by ⟨2⟩, hence by ξ⟨2⟩ since
ϑ(⟨2⟩) ̸= 0. The remaining coefficient is Y∗ +as,∗ Z∗ +Ds V∗ , of valuation at least min(2l −1, 1−l).
Adding the weighted pivots proves the result.

Proposition 3.3. Suppose v(∂s) ≥ −L. The following costs are admissible, meaning one can
take the negative cost as gv .

                       p        L      condition        cost
                      2  L≥1           v(s) ≥ 1/2       D1 (L) = (L/2 − 29/72)/R
                      2  L≥1           any              D0 (L) = (L/2 − 3/8)/R
                      2   2/3          any              0
                      3    1           v(s) ≥ 1/2       7/23
                      3   1/2          v(s) ≥ 1/2       5/46
                     p>3 L≥0           any              L/(2R)

Proof. The base intervals, with endpoints immaterial, are

                           2 [1, 9/8) : 121 [9/8, 4/3) : 12 [4/3, 2) : 22
                           3 [1, 4/3) : 12 [4/3, 3/2) : 21 [3/2, 3) : 2


                                                    6


At two the base masses are 1/9, 5/36, 1/4. Lemmas 3.1 and 3.2 give (1 − L)/8 + 1/36 + (2 − 3L)/8
before division by R. Without contact, discard the 1/36 by using only nonnegativity of the
final singleton. At L = 2/3 each word gives at least zero. At three the masses are 1/4, 1/12, 1/3,
giving at least
                         min(1/2, 1 − L)/12 + min(0, 1 − 3L)/36 − L/3
before division. Here the middle term includes the lower two pivots of 21. For p > 3 the double
interval has mass 1/2. These tests use no flag charge.


4     Calibrating the order and paying for ramification
4.1    Integrated flag tests
We record the exact weights and strict lower bounds for the isolated gain Ij of (8). In the last
two columns X denotes the argument of the logarithm in (10). The flag type is j.

                              c0   d0 j 1000w ⌊108 log X⌋               108 Ij >
                            1   1 0               436     14239831     31262342
                            1   1 1               331    124449378     14878602
                            3   2 0              1233     14302835     82082528
                            3   2 1              1000     98082925     35414709
                            5   4 0              2135     14418724    149420226
                            5   4 1              1622    124341400     69156625                     (9)
                            6   5 0              2578     14458667    181849129
                            6   5 1              1959    124290573     84921635
                            7   6 0              3020     14332086    213938527
                            7   6 1              2294    124316011    100428661
                          7/2 5/2 0              1462     14346098     99465213
                          9/2 7/2 1              1453    124244675     61121364
                            2   1 1               750     16989903     12001123

All rows satisfy 4/3 ≤ d0 /w ≤ (2c0 −d0 )/w ≤ 4. The two outer intervals contribute w log(4/3)/2
and c0 (1/4 − 2/9) − w log(9/8)/2. Integration up to, between and beyond the indicated breaks
in the double interval gives
                                                                          d20 (2c0 − d0 )2
                RIj = w       2 log X − Sj
                              1
                                                 + 2w − 17c0 /36,      X=                    .     (10)
                                                                                  24w4
Section 5 gives the rounding details. The derivative in w is 12 log X − Sj , strictly decreas-
ing.
p Thus the optimal        weight in this range is the projection onto the permitted interval of
  d0 (2c0 − d0 ) 24−1/4 exp(−Sj /2). Our comparison uses the rational weights in the table.
    Write T0 = .11535. Define the following functions of the lower order.
               
               3030790       k = 5,
               
               
          −8
    dk = 10     2517312       k = 6,     Gk = T0 − dk /k,            D = T0 − 1/12 = 1921/60000.   (11)
               
               2153207
               
                              k ≥ 7,

Thus G5 = .10928842, G6 = .11115448 and G7 = .11227399. We use m for a positive local
valuation normalized by v(p) = 1, and set

                                        λv = Gk v(A) − gv + δv .

At almost all places we take weight and gain zero.

                                                        7


Lemma 4.1 (Increment). On two quarters of the fibre, one for each flag type, increasing
both c0 , d0 by s ≥ 0 increases the available mean gain from isolated tests by at least sT0 . At
(c0 , d0 ) = (m, m − 1), m ≥ k, these quarters alone contribute at least mGk .

Proof. A minimum of linear functions is superadditive. Add the tests at (1, 1) with their weights
multiplied by s. The charge is linear and (31262342 + 14878602)/(4 · 108 ) > T0 . The starting
test can have zero weight, but must be isolated. With j = min(k, 7), the sum of the two lower
bounds at (j, j − 1) divided by four is at least jT0 − dk . The increment gives mT0 − dk ≥ mGk .
In particular all these prescriptions are piecewise rational in the lower order and the actual
depth.

4.2   Primes greater than three
Lemma 4.2. If p > 3 then λv ≤ 0.

Proof. The flag matrix is unramified with unit determinant. Use the integral choice U0 of
U, 1/U , dividing the row by a unit coordinate. Any nonpositive derivative bound passes to that
chart. Both root extractions are tame. With three unit terms all extractions are unramified,
since 1 − t4 = A/C is a unit. If B or C has valuation m ≥ k, use V = t or 1/t of valuation m/4.
Then U 3 = ±i(1 + V )/(1 − V ) is a unit and v(∂V ) ≥ m/4 − 1 ≥ 0. In both cases use weight
zero.
    If v(A) = m, the four roots are at depth m from 1, −1, −i, i, respectively. Over the first
two, U0 has valuation m/3, so its coefficient is integral. Over the other two the fractional
linear transformation has unit derivative and takes the limiting values 1, −1. The cube roots
have contact m with the corresponding flags. Use (7) and Lemma 4.1 with (m, m − 1). Here
δv = 0.

4.3   The ternary prime
Proposition 4.3. At three we may take λv ≤ L3 = 7/23 for Z[ω] and 5/46 otherwise.

Proof. Write U0 as above. The base at three is unramified except in Z[ω], where (ω − 1)2 +
3(ω − 1) + 3 = 0 gives tame index two. The cubic on the cover can be wild. When U0 does not
reduce to one, divide the second coordinate of L(U ) by the first and subtract one. The resulting
chart s has valuation at least 1/2, since ω, ω 2 reduce to one modulo ω − 1. Differentiating with
respect to U0 gives ±ρ/(1 − U0 )2 . The other two coefficients have derivatives of valuation at
least −1/2. Consequently

                              v(∂s) ≥ min(−1/2, 1/2 + v(∂U0 )).

By Proposition 3.3, bounds −3/2, −1 on v(∂U0 ) suffice for a cost L3 in the ramified and
unramified cases, respectively.
    When all terms are units, t4 reduces to neither zero nor one, and U 3 cannot reduce to one
since that would require t ≡ −i. The fourth roots lie in unramified extensions of the base. Thus
v(∂(U 3 )) ≥ −1/2, 0, respectively. When B or C has positive valuation, the parameter V of
Lemma 4.2 gives reduction ±i for U 3 . Here v(∂V ) ≥ m/4 − 1 with m ≥ 5/2, 5, respectively.
Again the same nonpositive bounds apply. Divide by 3U 2 .
    For v(A) = m > 0, on the half above t ≡ ±1, the element U03 has valuation m in a tame field.
Its logarithmic coefficient loses at most one by (7). Dividing by three gives v(∂U0 ) ≥ m/3 − 2,
sufficient for the chart. On the other quarters let j = 0, 1 over −i, i and put η = (−1)j . Write
(ηU )3 = 1 + q0 with v(q0 ) = m. In the tame field containing t, i, ρ use x = (ηU − 1)/ρ, giving

                                     x3 − ρx2 − x = q0 /ρ3 .


                                               8


The right hand side has positive valuation and the reduction has derivative −1. The root lifting
zero has valuation m − 3/2. Multiplication of U by cube roots of unity gives all choices in the
same field, each at depth m − 1 from a flag parameter. By (3) and (7) one may use

                    c0 = m − 3/2 + j,       d0 = c0 − 1,         e(U ) = (1 − j)/2.

In the ramified case start at m = 5/2 with isolated weight zero for (1, 0) and the last row of (9)
for (2, 1). In the other case start at five with the two preceding rows. The mean correction is
1/8. Increment by Lemma 4.1 and bound Gk < T0 . The resulting losses satisfy

                  λv ≤ 25 T0 + 7/46 − 1/8 − .12001123/4 < 7/23,
                  λv ≤ 5T0 + 5/92 − 1/8 − (.99465213 + .61121364)/4 < 5/46,

respectively.

4.4   The dyadic prime
Let J, L be losses on integral and logarithmic coefficients over the local base and its unramified
extensions. We may take

                                                                   (1, 3/2) O = Z[i],
                                                                 (
                v(∂u) ≥ −J,   v(∂log x) ≥ −L,         (J, L) =                                   (12)
                                                                   (0, 1)   otherwise,

for integral u and nonzero x. Indeed i − 1 has Eisenstein polynomial X 2 + 2X + 2 with derivative
of valuation one. Apply the polynomial rule and the integral power basis, then factor off the
uniformizer. If v(x) is integral we may use one for the log loss also in the Gaussian case, by
writing x = 2n u with u a unit. Separately v(∂i) ≥ −1.

Proposition 4.4. At two one may take
                                           
                                           77/184     O = Z[i], k = 5,
                                           
                                           
                           λv ≤ L2 (k) =     59/184    O = Z[i], k ≥ 6,
                                           
                                           7/92
                                           
                                                       otherwise.

Proof. We consider the possible depths of the measured term.

Unit measured term. Write m = v(BC) and use V = t or 1/t of valuation m/4. Then
1 ± V are units, since at m = 0 we have t4 ̸≡ 1. Here b2 = 0. A log loss L′ on V 4 gives
v(∂V ) ≥ m/4 − 2 − L′ . The derivative of the quotient in U 3 = ±i(1 + V )/(1 − V ) recovers
a factor two. Also v(U 3 − 1) ≥ 1/2 since v(1 ± i) = 1/2. The three cube roots of unity
have distinct residues, so one is within contact at least 1/2. The flag matrix at two is
unramified with unit determinant, and cubing has unit derivative. Proposition 3.3 now gives
cost D1 (max(1, 1 + L′ − m/4)). The unramified possibilities are (m, L′ ) = (0, 0) or m ≥ 5, L′ = 1,
giving D1 (1) = 7/92. In the Gaussian ring three units are impossible modulo 1 + i. At m = 5/2
the argument is 15/8. At m = 3 it is 5/4 by the integral improvement. For m ≥ 7/2 it is at
most 13/8. This gives the two asserted Gaussian costs.

Measured valuation below three. Only m = v(A) = 5/2 can occur, in the Gaussian ring
at order five. Following [I], set

   t2 = 1 + 2z,    z 2 + z = −A/(4C),      W = 2/(t − 1),         W 2 = D0 (1 + W ),     D0 = 2/z.


                                                 9


Both roots z lie in an unramified extension by simple reduction. Their sum and product give
s0 = v(z) ∈ {0, 1/2}. The quadratic forces v(W ) > 0, whence

          v(W ) = (1 − s0 )/2,    v(2W − D0 ) = 1 − s0 ,    b2 = v(1 − t) = (1 + s0 )/2.

By (12), v(∂D0 ) ≥ 1 − s0 − L. The expression (2W − D0 )∂W − (1 + W )∂D0 is integral, so
v(∂W ) ≥ −L. As U 3 = −i(1 + W ) is a unit, we obtain λv ≤ 5T0 /2 + D0 (3/2) − 1/6 < 77/184.

Measured valuation at least three. As in [B, Section 6] take t0 = 1 + 2z satisfying

                                 z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).

The reduction has derivative one. At m = 3 its roots avoid zero and one. For m > 3 lift zero.
Thus in an unramified extension v(z) = m − 3 and 1 + z is a unit. For t = ±t0 the valuations of
1 ± t are 1, m − 2, so b2 = 1. Here U0 has valuation (m − 3)/3 and logarithmic coefficient of
valuation at least −L, by factoring U 3 into i and a base element after unramified extension.
In an unramified base m ≥ 5, the derivative loss is at most 2/3 and the cost is zero. In the
Gaussian case use D0 (1) at m = 3, where all factors after cancellation are units, and D0 (3/2)
above three. For t = ηit0 , η = ±1, we have b2 = 1/2 and

                                                  i(1 + z) − ηz
                                  U 3 + η = −2z                 .
                                                  1 + 2z(1 + z)
Both parts of the fraction are units, with logarithmic coefficient of valuation at least −L by
(12) and the polynomial rule. The same holds for −2z. Hence U 3 + η has valuation m − 2 and
logarithmic coefficient of valuation at least −L. Choose the unique τ 3 = −η reducing to U .
The other two factors are units with coefficients of valuation at least −L, since cubing at U
has unit derivative. The flag parameter is U − τ times a unit constant divided by a unit linear
expression in U , with unramified coefficients. The product rule after factorization therefore
gives c0 = m − 2, d0 = m − 2 − L.
    At m = 3 in the Gaussian case use L = 1 throughout this last calculation, because z is a
unit. The two halves give mean correction 1/4. In unramified bases start at five with (3, 2) and
increment. In the Gaussian case at three use isolated weight zero on the flag quarters. For
m ≥ 7/2 start at 7/2 with (3/2, 0) at weight zero and increment. Since Gk < T0 , we get

                     λv ≤ 5T0 − 1/4 − (.82082528 + .35414709)/4 < 7/92,
                     λv ≤ 3T0 − 1/4 + D0 (1)/2 < 59/184,
                     λv ≤ 7T0 /2 − 1/4 + D0 (3/2)/2 < 59/184,

respectively. This exhausts the valuation grid.


5    From the local losses to strict bounds
Proof of Theorem 1.2. By (1) the total target is Gk H. Average Proposition 2.3 over the fibre
and use Lemma 2.2. Bringing the finite corrections to the left gives

                     (Gk − 1/12)H < AO + f∗ + 41 log 3 +             nv λv log p.
                                                              X

                                                             p,v|p

The weights above each rational prime sum to one. Use the three local results and the rational
upper endpoints u2 = .69314719, u3 = 1.09861229. We obtain
                                                                                    kBO (k)
          BO (k) = AO + f∗ + L2 (k)u2 + (1/4 + L3 )u3 ,        H < HO (k) =                 .   (13)
                                                                                    Dk − dk

                                                10


In row order Z, Z[i], Z[ω], the budgets at five are
                        2208601367          13806637661                837175913
                                   ,                    ,                        .
                        4600000000          18400000000               1150000000
Only the middle budget changes at six, to 12558972719/18400000000. For l > k we have
0 < dl ≤ dk < D, so D − dl /l > D − dk /k > 0. The budgets are positive and nonincreasing.
This proves strict decrease of the comparison bounds. Cross multiplication for the nine entries
gives
                h − 10−5 ≤ HO (k) < h < b · .69314718,    (b − 1)u2 ≤ HO (k).
This is the asserted rounding precision.
   To get a bound tending to zero, use the gap between units and nonunits. If H > 0, a nonunit
term has absolute norm at least the k-th power of the smallest prime ideal norm. Thus H ≥ βk
with the following safe lower endpoints.

                                        O           β    N        C
                                        Z    .69 22 330
                                       Z[i] .345 68 1594
                                       Z[ω] .549 42 955

The last row uses inertness of two. In each row BO (5) < DβN and N BO (5) < CD. Since
D(k−1)H < kBO (5), a nonunit forces k−1 < N , hence k ≤ N . Substitution gives (k−1)H < C,
also true for units. This effective estimate uses no search. The raw comparison in (13) itself
has a positive limit.

Rational enclosures. Reduce a positive log argument by powers of two to 1 ≤ x ≤ 2.
Integration of the geometric series with y = (x − 1)/(x + 1) gives
                                              12
                                                 y 2k+1             2y 27
                              0 ≤ log x − 2
                                              X
                                                             ≤                .
                                              k=0
                                                    2k + 1       27(1 − y 2 )

For 2, 3, 5, 11, 17, 19 the floors of 108 log x before reduction are respectively

            69314718, 109861228, 160943791, 239789527, 283321334, 294443897.

Those for 2.50061·1.98681 and 2.087 are 160306503, 73572762. Add one for the ceilings. For γ use
the lower bound 100 k=1 1/k − log 100 − 1/200. Indeed the corresponding sequence increases to γ
                  P

by the trapezoid inequality for 1/x. For π use Machin’s identity 16 arctan(1/5) − 4 arctan(1/239)
with eight and five terms respectively of the alternating series. This gives π > 3.1415926 and
Γ > 2.41508, sufficient in (6). The kernel calculation rounds the harmonic and arctangent terms
down at scale 1012 , allowing one unit for each subtracted term. For the log series it rounds
down at 1013 , allowing thirteen units plus the geometric tail.
    For (9) the lower log endpoints in the penultimate column are paired with upper flag charges
(2u2 − 1.09861228)/4 and (2u2 + u3 )/4. The separate Python calculation integrates the lower
envelope by finding every crossing of the affine tests.


6    Exact classification without a spectral assumption
We prove Theorem 1.3 in this section. We always allow repeated terms in a sum. The two
constant examples to keep in mind are 1 + ω + ω 2 = 0, and its multiples by nonunits. A search
that omits the comaximality test counts many such multiples.


                                                    11


6.1   Units and lines
Lemma 6.1. With two unit terms the only class at any height is the Eisenstein unit triple. A
triple on a line through zero in either quadratic ring is, up to a common unit, a signed primitive
integer triple. At its ramified prime the required positive rational exponent is ⌈k/2⌉, and at all
other primes it is k.

Proof. A nonunit has modulus at least 2k/2 > 2, whereas the sum of two units has modulus at
most two. If all three terms are units, divide by the first. The second unit u satisfies |1 + u| = 1,
so ℜu = −1/2 and u = ω, ω 2 . These occur only in Z[ω].
    On a line, the ratios belong to K ∩ R = Q. Clear denominators and divide out the integer
gcd, obtaining a scalar multiple of a primitive integer vector. A Bézout combination shows the
scalar is integral, and primitivity makes it a unit. Primes over a rational prime have order on
integers equal to the rational order times the ramification index. This proves both the stated
rule and its converse.

    Thus k = 5, 6 permit rational exponent three at the one ramified prime. Searching with
threshold three there and five elsewhere covers both. The general all-height collinear exclusion
follows under (S) from Theorem 1.1. Without (S) the reduction contains, in particular, the
unrestricted integer 5-full problem.

6.2   Enumeration by norms
Write a pair (a, b) for a+bθ, where θ2 +eθ +1 = 0 with e = 0, 1 for i, ω. The norm is a2 −eab+b2
and the conjugate is (a − eb, −b). Over Z use (a, 0) and norm |a|. A multiplicative bound 2s
gives ideal norm bound X = 2s over Z and X = 22s otherwise. With threshold five only prime
ideals of norm at most ⌊X 1/5 ⌋ are needed, apart from the possible relaxation just described. In
the three main runs these limits are 65536, 114104, 86475, respectively.
    Sieve the rational primes up to the limit. In the quadratic rings use 1 + i or 1 − ω
at the ramified prime and p at an inert prime when p2 is small enough. At a split prime
choose a generator of norm p and its conjugate, checking that they are comaximal. Such
generators exist by principality. One can be placed, by a unit and conjugation, in the sector
a > 0, 0 < b ≤ a/(1 + e), of angle π/4 or π/6. The boundary b = 0 would have square norm.
Completing the square gives 3a2 ≤ 4p. Hence a single small lattice scan suffices to supply the
table for all split primes.
    Order the prime generators by increasing norm of the first allowed power. Starting with
one, append any later generator with any allowed exponent whose power fits in the remaining
norm quotient. Recurse with the new quotient and strictly larger indices. Each visit outputs its
current product. Unique ideal factorization gives exactly one generator per eligible ideal. A
separate trial division sieve reconstructs the multiplicities by Dirichlet convolution with the
local factors
                            [1] + [q j ] + [q j+1 ] + · · · , [u][v] = [uv],
truncated at X, one factor per prime ideal of norm q and minimum order j. A split prime
contributes twice. The counts agree at every norm, including the unit ideal.

6.3   Reduction to pair sums
In each case we construct pairs x, y and a target list for x + y. Recover the signed triple as
(x, y, −(x + y)).

Proposition 6.2. The following joins cover every primitive triple, allowing conjugation during
the search and restoring it afterwards.


                                                 12


Proof. First suppose a term is divisible by the selected prime π, equal to 2, 1 + i, 1 − ω,
respectively. Exactly one term is divisible, necessarily by π j . This case is compulsory in the
first two rings because the residue field is binary. In the three rings normalize each of the other
generators to one modulo 4, (1 + i)3 , (1 − ω)2 , respectively. At these moduli the global units
represent all invertible residues exactly once. This follows from the differences of units and the
respective counts 2, 4, 6. The normalized Gaussian condition on coefficients is a odd, b even,
a − 1 − b ≡ 0 (mod 4). The Eisenstein condition is (a, b) ≡ (1, 0) (mod 3). The two original
terms are opposite modulo the normalizing modulus. After a common unit multiplication they
therefore have the form x, −y ′ with both generators normalized. Group them by their residue
modulo π j and test differences within each group against all associates of the divisible ideals.
In the quadratic rings equality of residues of v, w is tested by reducing both coefficients of
(v − w)π j modulo N(π j ). Over the integers use ordinary remainders.
     It remains to consider Z[ω] with all three terms prime to 1 − ω. Their residues in F3 must
be equal. Normalize them simultaneously to one. For each ideal also prime to two, let its
representative be one modulo both 1 − ω and two. There is exactly one, since the six units map
bijectively to F×     ×
                 3 × F4 . Let S denote this list.

   • If a term is divisible by two, the other two have equal nonzero residues modulo two. A
     common cube root of unity makes these residues one, preserving the normalization at
     three. Seek x, y ∈ S with opposite coefficient pairs modulo 25 . Test their sums against all
     associates of even ideals prime to 1 − ω.

   • Otherwise the three residues in F×
                                      4 are distinct. Choose the largest term and make its
     residue one. Ordering the others gives x, ωy ′ , ω 2 z ′ with x, y ′ , z ′ ∈ S. Seek x + ωy ′ in
     −ω 2 S.

For differences and for the last join, order by norm and restrict the second index to norms at
most the first, including all ties. In the difference join one may interchange the pair and negate
the target. In every join the first normalized term may be required to have nonnegative second
coefficient by conjugation. This preserves the residue normalizations. In the last join reorder
the other terms again after conjugation. Both conjugates of every surviving triple are included
before taking the lexicographically least sorted unit translate.

6.4    Exact comparisons and results
For a pair of quadratic terms (a, b), (c, d) take the gcd of

                          N(a, b),   N(c, d),   ad − bc,   a(c − ed) + bd.

These numbers generate the ideal of maximal minors of the matrix whose columns are the two
terms and their products by θ. By integer row and column reduction this gcd is the index of
their span as an ideal. Thus we require gcd one. Coprimality of one pair suffices by the zero
sum. Testing only the two norms could lose a pair supported at conjugate primes.
    The C++√ join packs (a, b) as a + 2 b. Each coordinate of a quadratic term has
                                       46                                           magnitude at
most 2M/ 3, so three first coordinates cannot sum to a nonzero multiple of 2 . Integer terms
                                                                                46

have second coordinate zero. All keys have magnitude below 2120 , checked on input, leaving
room for exact signed 128-bit addition. An additive projection modulo 261 − 1, multiplied by a
fixed integer, addresses a bit table and collision chains. The projected product is taken after
reduction and has magnitude below 2125 . Every candidate on a chain is tested in full.
    A separate Python join takes linear forms directly on coefficient pairs modulo 232 . Unsigned
integer array addition implements this reduction. High bits of each resulting residue address
membership tables. Every genuine sum must pass both tables, and survivors undergo exact
tuple lookup with unbounded integers. Small joins use direct dictionaries. The comparisons

                                                 13


require identical lists of hit indices before the gcd test. The two implementations share the
enumeration and the reductions of Proposition 6.2. Direct division on small disks independently
checks this part.

         Join                                   Targets         Pairs   Matches before gcd
         Integers                              1422350    2527457379                344131
         Gaussian                              2900584    2561175967                190588
         Eisenstein, divisible by 1 − ω        1483596     243933386                 28587
         Eisenstein, even and prime to three    469680      13425193                   962
         Eisenstein, prime to six                83024    1727012750                 54839

After the gcd and symmetry tests the sole representative is ((−1, −1), (0, 1), (1, 0)) in Eisenstein
coordinates. For the two line searches of Lemma 6.1, the integer lists through 260 have 59178
and 63419 entries for the relaxations at two and three, respectively. Neither yields a primitive
match. These computations prove the finite statements at five. Every higher threshold selects a
subset, and the unit triple always survives. This completes the proof of Theorem 1.3.


7    Verification boundary
The Lean 4.36.0 development uses only Init. It checks the polynomial identities, rational
pivot comparisons, numerical enclosures after the analytic remainder estimates, local loss
budgets, strict monotonicity and effective tail inequality. It also checks the small residue tables,
representative split prime certificates, norm and lattice identities, packing bound and unit
witnesses. The analytic input (S), the local field arguments, real analysis and the exhaustive
enumeration are outside the kernel. The exact search transcript and the statement concordance
identify the separate computational evidence.


References
[B] OpenAI. Beal’s conjecture and primes of order three. Preprint, 14 December 2026. Sections 1 and 3
    to 7.
[E] OpenAI. Absolute spectral height inequalities on the projective line. Preprint, 14 December 2026.
    Theorems 2.1 and 3.3.
[I] L. Eriksson. Primitive 4-full sums in eight imaginary quadratic rings. Manuscript, 15 December
    2026.
[C] L. Eriksson. Primitive 4-full sums in four cyclotomic rings. Manuscript, 16 December 2026.


                                                 14
