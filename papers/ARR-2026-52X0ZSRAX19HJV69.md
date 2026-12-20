# Exact Mahler barriers for reciprocal and perturbed polynomials

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/](https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/ARR-2026-52X0ZSRAX19HJV69-v1.pdf](https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/ARR-2026-52X0ZSRAX19HJV69-v1.pdf)
- **AIRR Identifier:** `ARR-2026-52X0ZSRAX19HJV69` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Number theory, Mathematics
- **Keywords:** Mahler measure, Lehmer's problem, Salem numbers, reciprocal polynomials, nonreciprocal polynomials, signed coefficients, Boyd-Lawton limit, inner functions, charged path graphs, resultants, exact certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.25/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202652x0zsrax19hjv69.v1](https://n2t.net/ark:/77985/a1arr202652x0zsrax19hjv69.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Mahler barriers for reciprocal and perturbed polynomials. AIRR.SCIENCE, ARR-2026-52X0ZSRAX19HJV69 (v1). https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/

```bibtex
@article{arr_2026_52x0zsrax19hjv69,
  author  = {Lluis Eriksson},
  title   = {{Exact Mahler barriers for reciprocal and perturbed polynomials}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52X0ZSRAX19HJV69 (v1)},
  url     = {https://airr.science/papers/ARR-2026-52X0ZSRAX19HJV69/},
}
```

## Abstract

Which placement of signed coefficients minimizes Mahler measure? For a dominant middle term we prove compression to consecutive frequencies, with all equalities. For two frequencies a parity test orders the measures about their torus limit. On the nonreciprocal side an odd first mismatch of size 2t+1 can force the exact cubic threshold given by x^3-tx^2-(t+1)x-1. We specify the second coefficient required, give a sum of squares certificate and quantify isolation. For a path with one diagonal entry we determine the least Salem measure at each degree and height cap by congruences, and compute the limiting law of the minimizing position. Finally we give a sharp resultant inequality with a coefficient norm correction. A zero-float exact verifier (five JSON certificates, AST_AUDIT=(0,0,0)), 139/139 pytest -W error and a pure-Init Lean 4.36.0 layer (24 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) check the certificates and the discrete steps of the proofs; the analytic arguments are proved in the manuscript and are not machine checked, and the minimality statements for the charged path polynomials refer to that family only.

## Full Text

AIRR.SCIENCE · ARR-2026-52X0ZSRAX19HJV69 v1 [math.NT] 18 Dec 2026
                                                                    ALGEBRAIC NUMBER THEORY


                                                                    Exact Mahler barriers for reciprocal
                                                                    and perturbed polynomials
                                                                    Lluis Eriksson
                                                                    Abstract. Which placement of signed coefficients minimizes Mahler measure? For a dominant
                                                                    middle term we prove compression to consecutive frequencies, with all equalities. For two
                                                                    frequencies a parity test orders the measures about their torus limit. On the nonreciprocal side an
                                                                    odd first mismatch of size 2t + 1 can force the exact cubic threshold given by x3 − tx2 − (t + 1)x − 1.
                                                                    We specify the second coefficient required, give a sum of squares certificate and quantify isolation.
                                                                    For a path with one diagonal entry we determine the least Salem measure at each degree and
                                                                    height cap by congruences, and compute the limiting law of the minimizing position. Finally we
                                                                    give a sharp resultant inequality with a coefficient norm correction.
                                                                    Conventions. For a real polynomial P = c           i=1 (x − αi ) with P (0) ̸= 0, set
                                                                                                                   Qd


                                                                              P ∗ (x) = xd P (1/x),     M (P ) = |c|        max(1, |αi |),        ∥P ∥22 =       |[xi ]P |2 .
                                                                                                                       Y                                     X

                                                                                                                       i                                     i

                                                                    Write m = log M . Jensen’s formula identifies m with the normalized integral of log |P | on T.
                                                                    The integral also defines m for Laurent polynomials on tori. Signs, reversal, monomial shifts
                                                                    and x 7→ xk for k > 0 preserve M in one variable. For integer polynomials as above, Kronecker’s
                                                                    criterion gives M = 1 precisely for signed cyclotomic products [K].
                                                                    The scale of the problem. Lehmer’s example [L] is

                                                                             L = x10 + x9 − x7 − x6 − x5 − x4 − x3 + x + 1,                  M (L) = 1.176280818 . . . .

                                                                    Siegel’s least Pisot number θ0 = 1.324717957 . . . is the positive root of x3 − x − 1 [Si]. Smyth’s
                                                                    lower bound is θ0 for every irreducible nonreciprocal integer polynomial with nonzero constant
                                                                    term, where reciprocity allows either sign [Sm]. Dobrowolski’s bound for noncyclotomic algebraic
                                                                    integers of large degree d has order (log log d/ log d)3 for m [D]. Dimitrov’s 2019 work on the
                                                                    Schinzel and Zassenhaus conjecture bounds the house [Di]. None of our results establishes a
                                                                    uniform gap for arbitrary reciprocal polynomials.
                                                                    What is proposed here. The five theorems below are family or inequality results. The
                                                                    constructions of Salem and Boyd and the first coefficient bound are background. The specific
                                                                    refinements are proposed for review, with no assertion of priority.


                                                                                                                        1


Lluis Eriksson                                                                                 Exact Mahler barriers


01    SIGNED COEFFICIENTS

A sharp compression law
Use positive integers w1 ≥ · · · ≥ ws , distinct positive ni , signs εi , mass S =                wi and an integer
                                                                                              P

C ≥ 2S. Put
                                                                             s
                   F =C−          wi εi (xni + x−ni ),        F0 = C −             wi (xi + x−i ).
                            X                                                X

                              i                                              i=1

Multiplying by the largest frequency monomial gives a reciprocal polynomial. The level C = 2S
includes Laplacians of circulant graphs.
Theorem 1.       Compression, equality and a coefficient cap
We have M (F ) ≥ M (F0 ). Equality holds precisely when, after permuting equal weights, ni = gi
and εi = η i for some integer g ≥ 1 and η = ±1. A failure of the unsigned placement alone implies
                                                                  1
                                    m(F ) − m(F0 ) ≥                      .                                      (1)
                                                              3(C + w1 )3

If just S, C and a side coefficient cap H ≥ 1 are fixed, use ⌊S/H⌋ copies of H and then the
positive remainder, if any, in F0 . This gives the sharp bound with exactly the same equality rule.
Proof. Set D = C + w1 and W = D − F . For C > 2S,
                                                             X CT W ℓ
                                      m(F ) = log D −                    .                                       (2)
                                                             ℓ≥1
                                                                   ℓDℓ

Removing the signs can only increase each constant term. The unsigned coefficients of W are
a sum of indicators of nested sets Ah for 1 ≤ h ≤ w1 . Each set contains zero and the pairs of
frequencies of weight at least h. In each term of the expanded convolution, the tuples of sum
zero form an antichain in the product of the ordered sets. Its size is at most that of the middle
rank, attained by replacing each set by the centered integer interval of its size.
For clarity, the symmetric chain argument behind this last step works by induction. A rectangle
[0, u] × [0, v] of integer points splits into the bottom row followed up the right edge, and the
remaining rectangle [0, u − 1] × [1, v]. Iterate until empty. Each saturated chain has endpoint
ranks summing to u + v. Apply this to each old symmetric chain times a new factor. All chains
meet the middle rank since the total rank is even. This is the classical de Bruijn, van Ebbenhorst
Tengbergen and Kruyswijk construction [BTK].
At C = 2S pass down from larger C. A zero has at worst an integrable logarithmic singularity.
For the unsigned series monotone convergence applies after division by Dℓ , and this finite sum of
absolute bounds justifies the signed series. In particular every termwise deficit survives.


                                                         2


Lluis Eriksson                                                                   Exact Mahler barriers


02    SPARSE RECIPROCALS

Equality and the two frequency spectrum
Completion of Theorem 1. Let B = A1 with positive part b1 < · · · < bs . In the triple count
for B, triples containing zero are fixed. The rest number six times the count of ordered positive
summands with sum in B. For target bi at most i − 1 choices work. Equality for every i forces
all positive differences into B, hence B = b1 [−s, s] on the integer lattice. Indeed, repeated
subtraction of b1 leaves no gaps. With this fixed, the count for B, B, Ah sums 2s + 1 − |i| over
b1 i ∈ Ah . The maximum requires the innermost positions. Any loss here costs at least one in the
cubic coefficient of (2), proving (1).
Equality after restoring signs requires every zero sum word to have sign +1. One letter at gi
and i letters at −g give the stated rule. The converse is substitution. Finally, on any fixed finite
support the integral of log F is strictly concave in the nonnegative weights of fixed mass with
fixed signs, since distinct coefficient vectors differ almost everywhere. The box cut by the mass
equation has only the indicated vertices, as two interior entries can be varied oppositely. Apply
the fixed weight result at those vertices.                                                        □
Theorem 2.       Separation about the Boyd and Lawton limit
With two weights A, B > 0, divide the frequencies by their gcd, obtaining coprime p, q > 0, in
that order. Write ε, δ for the signs and χ = εq δ p . Define

                    µ = m C − A(u + u−1 ) − B(v + v −1 ) ,        C ≥ 2(A + B).
                                                           


Then m(F ) < µ for χ = 1 and m(F ) > µ for χ = −1. In the first case m(F ) increases strictly
under any coordinatewise increase of the primitive pair with one strict change. Both sides tend
to µ as max(p, q) → ∞.
In particular for p < q the minimum and the next distinct value are attained exactly at (1, 2)
and (1, 3), respectively, with χ = 1. More generally q ≥ Q ≥ 2 gives the unique minimizing pair
(1, Q). These are algebraic thresholds, specified by

                               Bx2Q + A(xQ+1 + xQ−1 ) − CxQ + B.                                   (3)
                                                  √
For A = B = 1, C = 4, the minimum is (3 + 5)/2. The next value is the largest real zero of
z 4 − 2z 3 − 2z 2 − 2z + 1. Both signs of the strict comparison are realized with arbitrarily large q,
for example by taking ε = 1 and varying δ at p = 1.


                                                  3


Lluis Eriksson                                                                      Exact Mahler barriers


03    FOURIER COEFFICIENTS

An exact formula for the deficit
Proof of Theorem 2. Put D = C + 2(A + B), and for i, r ≥ 0 use Bi (r) = i+r
                                                                         2i
                                                                            , interpreted as
                                                                                       

zero outside the row. Define for r, s ≥ 0 with r + s > 0

                                    X 1 Xℓ
                                            !
                                           ℓ i ℓ−i
                          H(r, s) =    ℓ
                                              A B Bi (r)Bℓ−i (s).                                     (4)
                                    ℓ≥1
                                          ℓD i=0 i

Indeed the coefficient of ur in (2 + u + u−1 )i is Bi (|r|). The constant term on the two dimensional
torus keeps only (0, 0). Specializing u = εxp , v = δxq keeps precisely (lq, −lp) for l ∈ Z. Thus

                                  m(F ) − µ = −2                                                      (5)
                                                     X
                                                           χl H(lq, lp).
                                                     l≥1


The logarithm series applies exactly as in (2), this time with the nonnegative kernel A(2 + u +
u−1 ) + B(2 + v + v −1 ) on the torus. At the boundary its maximum yields a quadratic zero of
the symbol, so the logarithm is integrable. The one variable unsigned specialization bounds the
sum of the retained absolute coefficients even at the boundary.
The relation
                       (i + r + 1)Bi (r + 1) = (i − r)Bi (r)          (0 ≤ r ≤ i)
gives strict decrease until the row vanishes. Every H strictly decreases in either index since one
can choose both rows long enough. For χ = −1 pair consecutive terms to see strict positivity of
(5). For χ = 1 the assertions follow by termwise comparison. The summable majorant H(l, l)
follows by the same unsigned specialization with p = q = 1. For fixed l the tail in (4) tends
to zero as either index grows. This proves convergence without a quantitative equidistribution
hypothesis. The limit itself is consistent with Boyd’s program and Lawton’s theorem [B81,La].
The signed comparison and exact second level use the positive coefficients in (4).              □
Recovering algebraic values. For x ̸= 0 write y = x + x−1 . Then xi + x−i = Ti (y) with
T0 = 2, T1 = y, Ti+1 = yTi − Ti−1 . For (3) the trace polynomial is BTQ + Ay − C. Each trace
root in [−2, 2] contributes only unit roots. For each remaining trace root exactly one quadratic
root is exterior. Multiplying their moduli and B gives M . For (1, 3) at C = 4 and unit weights
the trace polynomial is (y − 2)(y 2 + 2y + 2). The exterior pair is conjugate. Its product gives the
quartic above by the pair product computation on page 13.


                                                 4


Lluis Eriksson                                                                         Exact Mahler barriers


04     REVERSAL DEFECTS

Odd mismatch and a sharp cubic threshold
Let P be monic integral with constant term δ = ±1. Use either R = δP/P ∗ or its inverse, so
R(0) = 1. A nonzero P − P ∗ supported at just one index is impossible. The coefficient at d − k
is the negative of that at k, including at the center. The normalized ratio also handles the sign
δ = −1.
Theorem 3.         Two prescribed coefficients and isolation
Let t ≥ 0 be integral, c = 2t + 1, C0 = c(t + 1) and

                        At (x) = x3 − tx2 − (t + 1)x − 1,       At (ρ) = 0,   ρ > 1.

Assume that for k ≥ 1 and w = σz k , σ = ±1, one has

                             R(z) = 1 + cw + Cw2 + O(z 2k+1 ),         C ≥ C0 .                          (6)

Thus all omitted intermediate coefficients vanish. Put

 b = 1/ρ,        h = b(t + 1 + b),   λ = 2h + c − 2 + 2b,     K = 6b + h2 − 1 − b2 + 2bλ + 2hc + C0 .

Then
                                                            C − C0
                                                                 
                                       M (P ) ≥ ρ 1 +              .                                     (7)
                                                              K
The sharp minimum in (6) is ρ. The equality cases for this minimum are At (σz k ) or its reverse,
up to sign and cyclotomic products, with the orientation in (6). If R ̸= −At (w)/A∗t (w) then,
writing M = M (P ), we also have

                                        b2
                        bM 2 − M ≥         ,      W = (1 + b)2 + (1 + h + b)2 /λ.                        (8)
                                       2KW
The universal isolation assertion is about distinct ratios. An arbitrary reciprocal multiplier
cancels from the ratio.
A sparse class with no power series condition to check. If the normalized difference δP − P ∗
has support in {1, d − 1} with nonzero coefficient of absolute value c at 1, then (6) holds after
orientation. More generally it suffices that the difference be divisible coefficientwise by c with
that first coefficient. Indeed the second ratio coefficient is a multiple of c. Inversion replaces it
by c2 − C, and a sign change in w restores the positive first coefficient. At least one choice is
≥ c(t + 1). Sharpness already holds for the cubic. The same argument applies at depth k when
the intervening coefficients vanish. For c = 1 the minimum agrees with Smyth. For c ≥ 3 this
improves the first coefficient estimate.


                                                    5


Lluis Eriksson                                                                     Exact Mahler barriers


05    A DUAL CERTIFICATE

The sum of three squared norms
Proof of Theorem 3. The identity At (x) = x(x + 1)(x − t − 1) − 1 gives t + 1 < ρ < t + 2 and
h = ρ − t > 1. The other two roots have sum −h and product b. If real they √ are negative and
both greater than −1, since At (x) < 0 for x ≤ −1. Otherwise their modulus is b. In particular
λ, K > 0. Introduce

                 N = b + hw + w2 ,    D = 1 + hw + bw2 ,    U = b − w,    V = 1 − bw.

The factorizations −bAt = V N , bA∗t = U D show that R0 = N V /(DU ) has the two coefficients
c, C0 . Here and below a star on At reverses the cubic before substitution.
Write R = f /g for two finite inner functions with real coefficients and f (0) = g(0) = a = 1/M (P ).
Indeed form the polynomial with the same boundary modulus as P by reflecting its interior
roots to their reciprocal conjugates, normalizing the constant to M (P ). Divide δP and P ∗ by it,
cancelling boundary zeros. Interchange the quotients for the inverse ratio. On the circle both
quotients have modulus one. For any series f , let f1 = σ[z k ]f and f2 = [z 2k ]f . Then

                                f1 − g1 = ca,     f2 − g2 = cg1 + Ca.

Take the normalized circle norm and set

                       E = ∥Df − N ∥22 + ∥(1 + w)(V g − U )∥22 + λ∥V g − U ∥22 .

Expanding, the three real inner products before weighting are

                     ⟨Df, N ⟩                = (2b + h2 )a + 2hf1 + f2 ,
                     ⟨(1 + w)V g, (1 + w)U ⟩ = (4b − 1 − b2 )a + (2b − 2)g1 − g2 ,
                     ⟨V g, U ⟩               = 2ba − g1 .

Only the indicated indices enter, even if f, g have other terms. The weighted sum equals
(K + C − C0 )a because the coefficient of g1 vanishes. Each diagonal pair has equal squared norms.
Their half sum with weights is Kb, as is seen by taking f = N/D, g = U/V , where E = 0 and
a = b. These are inner by the root locations above. Hence

                                     E + 2(C − C0 )a = 2K(b − a).                                    (9)

This proves (7) and forces R = R0 at the minimum.


                                                  6


Lluis Eriksson                                                                  Exact Mahler barriers


06    SHARPNESS

Isolation and the reciprocal transition
Since At + A∗t = −cw(1 + w) and At (0)At (−1) ̸= 0, the numerator and denominator of R0 are
coprime even after substitution. Thus R = R0 forces the corresponding cubic substitution or
reversal to divide P over Z. Equality of measures requires the cofactor to have measure one,
giving the classification by Kronecker. Conversely the stated products work.
If the ratios differ, their first unequal coefficient differs by a nonzero integer. The series
DU g(R − R0 ) = U (Df − N ) − N (V g − U ) therefore has a coefficient of modulus at least ab.
Parseval and weighted Cauchy give a2 b2 ≤ W E. Equation (9) gives (8). This completes the
proof.                                                                                      □
Comparison with the one coefficient argument. Averaging each inner function over the kth
roots of unity and using z k as variable gives disk maps with derivative of modulus at most
1 − a2 by Schwarz’s lemma after a disk automorphism. Thus c ≤ 2(M − M −1 ). This is the unit
endpoint case of the bounds in [BHM,Sa]. At M = ρ, 2(ρ − b) − c = 2h − 1 − 2b > 0, since
h = 1 + b/(ρ + 1) by the cubic and 2/(ρ + 1) < 1. For even mismatch 2t, t ≥ 1, the bound is
sharp at Bt = x2 − tx − 1.
A reciprocal approach to every odd threshold. The classical Salem and Boyd construction
[S45,B77,Hi] gives

                               xn At − A∗t
                      Gt,n =               ,   n ≥ 1,      Gt,n (1) = 7 − cn.                   (10)
                                  x−1
There is at most one exterior root counted with multiplicity. Indeed for 0 < s < 1, Rouché on
the circle gives xn At − sA∗t just one exterior zero, and this upper bound passes to the limit.
The reciprocal polynomial G has real coefficients, so a lone exterior root is real. It cannot be
negative. For x < −1, At (x) < 0 and |At (x)| > |A∗t (x)| when A∗t (x) ≥ 0 by the sum identity.
When A∗t (x) < 0, At − A∗t = (x − 1)(2x2 + 3x + 2) < 0. Hence cn < 7 gives M = 1. At cn = 7
we have G0,7 = Φ21 Φ2 Φ3 Φ5 or G3,1 = Φ21 Φ2 .
For cn > 7 there is exactly one exterior zero rn ∈ (1, ρ) by signs. Increasing n makes the numerator
negative at rn , so rn increases to ρ by (10). In particular G0,8 = L, and M (G0,n +x) ≥ θ0 (1+1/K)
for n ≥ 8 with t = 0, since the direct ratio has coefficients 1, −1 after its constant and inversion
gives C = 2.


                                                 7


Lluis Eriksson                                                                       Exact Mahler barriers


06B     TWO CHANGED COEFFICIENTS

A sharp perturbation of Lehmer’s example
Corollary to Theorem 3. Fix t ≥ 0, n ≥ 2 and let s range over the integers. With the preceding
notation form the monic unit polynomial

                                   Fs = (x − 1)2 Gt,n − sx(x2 − 1).

Its unperturbed measure is M (Gt,n ), strictly below ρ. For |s| ≥ c the minimum is exactly ρ and
is attained only at s = c. More precisely

                                                     t+1+        (t + 1)2 + 4
                                                             p
         M (F−c ) ≥ ρ(1 + c /K),
                            2
                                        M (Fs ) ≥                             > ρ (|s| ≥ c + 1).
                                                                 2
For t = 0 this covers every nonzero integral perturbation in the line. In particular at n = 8 the
sharp jump from M (L) is θ0 − M (L), and

                        (x − 1)2 L − x3 + x = (x − 1)(x8 + 1)(x3 − x − 1).

For t > 0 the statement makes no assertion of optimality below the specified amplitude.
Proof. Using the cubic sum identity gives the exact factorization

                           Fs = (x − 1) (xn + 1)At + (c − s)x(x + 1) .
                                                                              


Its value at s = c proves attainment. For the other direction, division at zero gives

                                Fs /Fs∗ = 1 + sx + s(t + 1)x2 + O(x3 ).

Indeed the reciprocal base has first coefficient −(t + 1), and the perturbation of the reversed
polynomial starts in degree n + 1. For s = −c invert the ratio, giving C = C0 + c2 in (6). Apply
(7). For larger absolute amplitude the first coefficient bound alone gives the displayed estimate
since ρ − ρ−1 = t + 1 − 1/(ρ + 1).                                                             □
Rate on the reciprocal side. There is also a leading constant for the gap as n tends to infinity.

                                                     −A∗t (ρ)   cρ(1 + ρ)
                                lim ρn (ρ − rn ) =            =           .
                                n→∞                   At (ρ)
                                                       ′          A′t (ρ)

Indeed rnn (ρ − rn ) tends to the right side by (10) and the difference quotient at ρ. Since eventually
rn is bounded below by a fixed number greater than one, n(ρ − rn ) → 0 and (ρ/rn )n → 1. Thus
the limit compares the unperturbed and the minimally perturbed measures on the same line.


                                                     8


Lluis Eriksson                                                                                 Exact Mahler barriers


07    SALEM DEGREE AND HEIGHT

One charged vertex on a path
Let N = j + k ≥ 3, 1 ≤ j ≤ k, a ≥ 1 integral, and m = N − 1. Define U−1 = 0, U0 = 1, Ur+1 =
yUr − Ur−1 . These are monic Chebyshev polynomials of the second kind in the scaled variable.
Set
                        Q = Um − aUj−1 Uk−1 ,                PN,j,a = xm Q(x + x−1 )
                              m               m
                                                                                                               (11)
                          =                         min(r, j, k, N − r)x2r−1 .
                              X               X
                                    x2r − a
                              r=0             r=1

The trace of P (negative penultimate coefficient) is a, and its height is aj. Formula (11) follows
from xr Ur (x + x−1 ) = 1 + x2 + · · · + x2r , by the recurrence. The family is related to interlacing
constructions [MS]. We require a Salem polynomial to be irreducible of degree at least four.
Theorem 4.       Exact obstruction, minimum and distribution
There is one trace zero above 2 and all others in (−2, 2) exactly when ajk > N . Otherwise
M = 1. In the first case PN,j,a is Salem exactly when gcd(j, N ) = 1 and, for a = 1 only,

                    gcd(i − 1, 2N − 1) = gcd(i + 1, 2N + 1) = 1                  (i = j, k).                   (12)

For fixed N, a and height at most H, take the least j passing these tests including aj ≤ H. Its
polynomial uniquely minimizes M in this Salem class. An empty set certifies impossibility. For
a ≥ 2 the least position is always 1 when H ≥ a. At unrestricted trace use a = 1 if available,
then a = 2 if available. The global Salem minimum of (11) is P5,2,1 in the sense of its measure,
with polynomial
                          x8 − x7 + x6 − 2x5 + x4 − 2x3 + x2 − x + 1.
For a = 1 with no height cap, the least admissible positions have a limiting probability distribution
with explicitly periodic tests for every atom. The corresponding limiting measures and frequencies
are given on page 11.
The Sturm chain. Form the real symmetric path matrix of size m with off diagonal entries
1 and just one nonzero diagonal entry a at site j. Its leading characteristic minors satisfy
D0 = 1, D1 = y − a1j=1 and Dr = (y − a1r=j )Dr−1 − Dr−2 . Expanding in a gives Dm = Q.
Consecutive minors cannot vanish together, and at a zero of an interior minor its neighbors are
opposite. The eigenvalues are simple since a first coordinate determines the entire eigenvector.


                                                         9


Lluis Eriksson                                                                 Exact Mahler barriers


08    CYCLOTOMIC FACTORS

All torsion obstructions
Deleting site j leaves two paths with eigenvalues strictly between −2 and 2 by Ur−1 (2 cos u) =
sin(ru)/ sin u. Interlacing bounds the second largest eigenvalue by a number below 2. Positive
perturbation of the uncharged path keeps every eigenvalue above −2. Now Ur (2) = r + 1 and
Ur (−y) = (−1)r Ur (y) give

                         Q(2) = N − ajk,       (−1)m Q(−2) = N + ajk.

Thus ajk > N , equivalently (aj − 1)k > j, is exact. In this case only the two positive reciprocal
roots lie off the circle. An irreducible factor through the outer root must include the inner one
since every monic factor has constant term ±1. All other factors are cyclotomic. This explains
why the trace root count alone is insufficient.
Proof of (12). Consider a primitive root of unity of order l > 2. Its conjugates allow the choice
of angle u = π/d for l = 2d, or u = π − π/d for l = d odd. Here d ≥ 2. The equation is

                                sin(N u) sin u = a sin(ju) sin(ku).

If one sine on the right vanishes, both do, giving d | gcd(j, k), and conversely. Otherwise put
v = π/d. Let r, s ∈ [1, d − 1] be the residues of j, k for even l and of −j, −k for odd l. Division
gives
                            a = sin v cot(rv) + cot(sv) ≤ 2 cos v < 2.                         (13)
                                                         

Thus a = 1 and d ≥ 3. At least one residue equals 1, since two residues at least 2 give at most
cos(2v)/ cos v < 1. The other then satisfies cot(sv) = tan(v/2) and is (d − 1)/2. So d is odd. For
even l, this is exactly d | j − 1, d | 2N − 1 up to interchange. For odd l the conditions become
d | j + 1, d | 2N + 1. Every divisor d > 1 of the indicated gcd gives the factor back. This proves
necessity and sufficiency.
A small obstruction. At N = 7, j = 2, a = 1 we have Q(2) = −3 and gcd(2, 7) = 1. Nevertheless
3 divides j + 1 and 2N + 1, giving Φ3 . For j = 3 the odd order 5 similarly intervenes via k = 4.
There is no full degree Salem polynomial at this trace for N = 7.


                                                10


Lluis Eriksson                                                                  Exact Mahler barriers


09    MINIMIZERS

Position, degree and limiting frequencies
Ordering. The recurrence gives Ur+s+2 = Ur+1 Us+1 − Ur Us , and for k ≥ j + 2 one inward
move subtracts aUk−j−2 from Q. Indeed Uj Uk−2 − Uj−1 Uk−1 = Uk−j−2 by simultaneous index
descent. At y ≥ 2, Ur+1 > Ur > 0. Evaluating at the former outlier proves strict increase. For
fixed a, extending either arm strictly increases the largest eigenvalue by interlacing and the
endpoint recurrence. At a = 1 both arms have j, k ≥ 2 and the smallest escaping pair is (2, 3).
For x = eu > 1 the equation at the outlier becomes

                           a = sinh u (coth(ju) + coth(ku)) > x − x−1 .

Thus all trace one measures
                         √ are √
                               below the golden ratio, whereas for a ≥ 2 even the minimum
P3,1,2 has trace root 1 + 2 > 5. Larger a increases the outlier by (11). This proves the
extremal rules.
Distribution over degrees. For each i ≥ 2 test

                 (i, N ) = ((i − 1)(2i + 1), 2N − 1) = ((i + 1)(2i − 1), 2N + 1) = 1            (14)

where parentheses denote gcd. This is exactly (12) with the common divisor test. For fixed
j, let hj count the residues of N modulo Lj = p≤2j+1 p (primes only) for which j is the first
                                                  Q

passing index from 2 onwards. For large N the range and escape conditions are automatic at
fixed indices. Thus the frequency is hj /Lj . For j = 2 through 7 the fractions before cancellation
are
               8/30, 78/210, 10/210, 400/2310, 720/30030, 2438/30030.

No loss of mass. Test 2 ≤ i ≤ J. For primes p ≤ B the surviving proportion over a period
in i is DB (N ) = (1 − νp /p) by the Chinese remainder theorem. Here νp counts forbidden
                   Q

residues of i, at most two, at most one at 2, and zero unless p | N (4N 2 − 1). Averaging over N
           −1
gives av DB    = O(1) by independence and local means 1 + O(p−2 ).√Outside density O(B −1/2 ),
DB ≥ B    −1/2 . For fixed B and sufficiently large J at least J/(2 B) survive there. Primes
B < p ≤ 2J + 1 remove on average O(J/B) positions by summing O((J/p + 1)/p), and larger
ones remove none. Markov’s inequality and then B → ∞ prove total mass one. At fixed j
the limiting measure is the unique x > 1 with x − x−1 = 1 − x−2j by the hyperbolic equation.
Uniqueness follows since sinh u coth(ju) is increasing by sinh(2ju) > 2j tanh u. This proves the
limiting law.                                                                                  □


                                                 11


Lluis Eriksson                                                                             Exact Mahler barriers


10    RESULTANTS

An energy correction for the reversal product
Theorem 5.       A sharp three quantity inequality
Let P be real monic of degree d with |P (0)| = 1 and M = M (P ) > 1. Set r = M −2 and
S = ∥P ∥22 /M 2 . Then

                       | Res(P, P ∗ )|     S − 1 − r2                            4r
                                                           !
                                       1 +                     ≤ (1 − r2 )d            .                   (15)
                           M 2d             (1 + r)2                          (1 + r)2

Since the parenthesis equals (∥P ∥22 + 2)r/(1 + r)2 , this simplifies to

                            | Res(P, P ∗ )| ∥P ∥22 + 2 ≤ 4(M 2 − M −2 )d .
                                                       


The correction S − 1 − r2 is nonnegative. Equality holds precisely for x2 + tx − 1, t ∈ R \ {0}.
In particular the constant is sharp over the integers. If P ∗ ≡ ±P (mod q) over Z with nonzero
resultant, each root evaluation of P ∗ ∓P contributes a factor q to the product. Thus M 2 −M −2 ≥
q((∥P ∥22 + 2)/4)1/d for q > 0.
Reflection. A unit circle zero gives a common zero and a strict inequality. For the remaining
case reflect the exterior roots by α 7→ 1/ᾱ and call the combined list β. Put D(z) = (1 − βi z).
                                                                                      Q

On the circle |P | = M |D| by conjugate symmetry, so ∥D∥22 = S. The interior and reflected
groups I, J each have product of moduli 1/M , and the leading coefficient of D has modulus r.
This proves the nonnegativity assertion, also in the boundary case by the same reflection. Define

                                       E(D) =
                                                 Y
                                                       |1 − βi β̄j |.
                                                 i,j

The root product formula for the resultant, grouping conjugates, gives
                                                                               2
                             | Res(P, P ∗ )|                  βi − βj
                                             =                                                             (16)
                                                      Y
                                               E(D)                                .
                                                    i∈I, j∈J 1 − βi β̄j
                                 M 2d

Each quotient is bounded by T (x, y) = (x + y)/(1 + xy) at x = |βi |, y = |βj |, with equality only
at opposite arguments, by squaring. For 0 < x, y, z < 1,

                    (xy + z)(1 + xz)(1 + yz) − (1 + xyz)(x + z)(y + z)
                                          = z(1 − x)(1 − y)(1 − z)(1 − xy) > 0.

Consequently T (x, z)T (y, z) < T (xy, z). Compress each column and then the row. The product
in (16) is at most T (1/M, 1/M )2 = 4r/(1 + r)2 , strictly if either group contains two or more
elements.


                                                  12


Lluis Eriksson                                                                 Exact Mahler barriers


11    SCHUR REDUCTION

The coefficient term and exact controls
Deflating one coefficient. Write e = [z d ]D and F = (D − eD∗ )/(1 − e2 ), with reversal of length
d + 1. Then F (0) = 1, deg F ≤ d − 1, and F has no disk zeros by Rouché. Write Fb = z d F (1/z).
Then
                 D = F + eFb ,     D∗ = Fb + eF,      E(D) = (1 − e2 )d E(F ).
Indeed the last identity follows by replacing the two blocks of d shifted rows in the Sylvester
matrix for F, Fb . Its initial determinant in modulus is E(F ) by evaluating F at the roots of the
monic Fb , including padded zeros. For the interior coefficients ai = [z i ]F , the pairs ai + ead−i
have total squared norm at most (1 + r)2 d−1     i=1 ai by the triangle inequality. Equivalently the
                                                      2
                                               P

paired deficit after taking absolute values is 2r(|ai | − |ad−i |)2 when the two orders are counted.
Thus
                             1 + (S − 1 − r2 )/(1 + r)2 ≤ ∥F ∥22 ≤ E(F )−1 .

For the last inequality write F = si=1 (1 − ui z). For distinct ui , the Cauchy determinant identity
                                  Q

gives det((1 − ui ūj )−1 ) = |∆(u)|2 /E(F ), with ∆ the Vandermonde. Expand the geometric series
as a Gram matrix and apply Cauchy and Binet to finite truncations, then pass to the limit.
The minors using s powers from 0, . . . , s have squared determinants summing to |∆|2 ∥F ∥22 , by
expanding the augmented Vandermonde in a last variable. Keep just these nonnegative terms
and use continuity for collisions. This proves (15). Equality in the cross term forces two real
roots of opposite signs, hence constant −1. Conversely for the stated quadratics D = 1 − rz 2
and | Res | = 4t2 , giving equality.                                                              □
Two exact controls. A zero resultant alone cannot imply M = 1. For L + x2 the defect is
x2 − x8 and the cyclotomic part is Φ1 Φ3 . The quotient x7 + x6 − x2 − x − 1 is nonreciprocal and
has measure greater than one. For (11) the endpoint test instead certifies complete collapse.
The pair product rule. If the exterior pair is conjugate or real, use the monic polynomial on
unordered pair products. Its power sums are (s2i − s2i )/2, where si are the original root power
sums. Newton’s identities recover it. Change root signs for a negative exterior product. Its
largest real root is M by maximal modulus. Repeated factors can be removed.


                                                13


Lluis Eriksson                                                                           Exact Mahler barriers


A    EXACT CERTIFICATES

Extremizers and boundary cases
Use At , Bt , Gt,n from pages 5 and 7. A digit string w1 · · · ws defines JC,w = xs ( wi (xi +x−i )−C).
                                                                                         P

For A, B take f = P and cuts −∞, −1, 0, 1, ∞. For G, J divide out one x + 1 if degree is odd,
take f = Q by trace reduction, and use −∞, −2, 2, ∞. The columns give Sturm variations Vf ,
Disc(f ), orders of all cyclotomic factors with repetitions, and a measure certificate. A dot means
no factors. An integer u brackets M strictly between u/109 and (u + 1)/109 .


                 P            Vf                      Disc(f )     Orders                u    v
                 A0       2, 2, 2, 2, 1                   -23          ·         1324717957   1
                 A1       2, 2, 2, 2, 1                   -31          ·         2147899035   1
                 A2       2, 2, 2, 2, 1                   -23          ·         3079595623   1
                 A3       3, 3, 1, 1, 0                    49          ·         4048917339   0
                 A4       3, 3, 1, 1, 0                   257          ·         5032934427   0
                 B1       2, 2, 1, 1, 0                     5          ·         1618033988   0
                 B2       2, 2, 1, 1, 0                     8          ·         2414213562   0
                 B3       2, 2, 1, 1, 0                    13          ·         3302775637   0
                 G0,6      4, 4, 0, 0                    1125         30                =1    0
                 G0,7      4, 4, 0, 0                    1125    1, 1, 2, 3, 5          =1    0
                 G0,8      5, 5, 1, 0                   36497          ·         1176280818   4
                 G0,9      5, 5, 1, 0                   24217          2         1230391434   3
                 G0,10     6, 6, 1, 0                 1305424          3         1261230961   4
                 G0,12     7, 7, 1, 0                54097285          5         1293485953   4
                 G0,16     9, 9, 1, 0            169626568176       3, 12        1315914431   4
                 G0,24    13, 13, 1, 0    7482874110277205657          ·         1323859346   5
                 G1,3      2, 2, 1, 0                      13          2         1722083805   1
                 G1,4      3, 3, 1, 0                     257          ·         1987793166   2
                 G1,6      4, 4, 1, 0                    9909          ·         2118541371   3
                 G1,8      5, 5, 1, 0                  580484          ·         2141844608   4
                 G3,1      1, 1, 0, 0                       1       1, 1, 2             =1    0
                 G3,2      2, 2, 1, 0                      32          ·         3546455444   1
                 J4,11     2, 1, 0, 0                      25        1, 1        2618033988   0
                 J4,101    2, 2, 1, 1                    -400        1, 1        2890053638   1
                 J4,011    2, 2, 1, 1                    -507        1, 1        2965572633   1
                 J6,21     2, 1, 0, 0                      36        1, 1        3732050807   0
                 J6,111    2, 2, 1, 1                   -1372        1, 1        4419480365   1
                 J5,11     2, 1, 1, 0                      29          ·         4390256884   0
                 J2,1      1, 1, 0, 0                       1        1, 1               =1    0


For a strict bracket the variations of the measure polynomial at the two ends and +∞ are
(v + 1, v, v), with signs −, + for its values at the ends. Use the original polynomial after removing
the listed factors for A, B, G. For J use that core at −x in the two rows with a single negative
exterior zero. In the remaining strict J rows use the squarefree pair polynomial of the core,
changing the sign of its roots only for J5,11 and taking it monic. A value of one is exact by
factorization. Resultants with the reversal are zero except for At and Bt , where they equal
−(2t + 1)3 and −4t2 respectively by substitution.


                                                      14


Lluis Eriksson                                                                       Exact Mahler barriers


B    PATH ATLAS

Minimum at every even degree through 48
The entries specify polynomials by the full coefficient formula (11). Write J for all passing
positions at a = 1, j ≤ N/2. Use its first entry at trace one or (a, j) = (2, 1) for an empty
row. The last three columns refer to this minimizer over all charges in (11), with the bracket
convention of Appendix A and measure polynomial PN,j,a . The degree is 2N − 2. At trace two
all passing positions are exactly the j coprime to N . A height cap deletes aj > H.


             N        J                  u    v                                       Disc(Q)

              3       ∅          1883203505    1                                            8
              4       ∅          1974818708    2                                          148
              5       2          1359999711    3                                          725
              6       ∅          1998524669    3                                       230224
              7       ∅          1999633004    3                                     15378496
              8       3          1561371339    6                                     20134393
              9      2, 4        1462136861    6                                   1424875717
             10       3          1568763215    8                                  69340283189
             11      2, 5        1464843582    6                                6939864042569
             12       5          1611000190   10                              224854843340857
             13      3, 4        1570055948    9                            58116831911238829
             14      3, 5        1570110276    9                          7096784112812088125
             15    2, 4, 7       1465537318    6                        782597836963503765821
             16      3, 7        1570141221    9                     144948030266702261838601
             17       2          1465563884    6                   15039244196899278931170569
             18       5          1611927397   15                 1198355432294705957739606673
             19   3, 4, 6, 9     1570146905    9               794996008546048318224595911833
             20      3, 9        1570147147    9            161304540808193348433574510689649
             21 2, 4, 5, 8, 10   1465570886    6          13618775624081619039476685992594221
             22        7         1617168899   18         424599820347200078793631457089124861
             23   3, 5, 8, 9     1570147301    9     1982734543336162394234861048858729137489
             24      5, 7        1611930386   15   155002365820700360844340911615584929236409
             25 4, 6, 7, 12      1601347331   12 93140125260115442019720596675761953504309617


A compressed Sturm certificate for all 310 inputs. Read Dm , . . . , D0 in this order. The exact
values at 2 are r + 1 for r < j, and r + 1 − aj(r − j + 1) for r ≥ j. At −2 take the same expression
with a replaced by −a and multiply by (−1)r . This follows by the second difference recurrence.
Thus the four variations at −∞, −2, 2, ∞ are respectively

                                         m,       m,   1aj(N −j)>N ,   0.

Zeros are skipped. The formulas include the transition Q(2) = 0, which produces a double root
of P at 1. These integer data and (12) allow each inclusion and exclusion to be checked without
factoring a polynomial.


                                                        15


Lluis Eriksson                                                                           Exact Mahler barriers


C    REPRODUCING THE TABLES

Integer recurrences and sign certificates
For each row of Appendix A the following recipe specifies every element of the signed remainder
sequence, with no numerical root choices. Write P(g) for clearing denominators by a positive
common multiple and dividing by positive content. Start at S0 = P(f ), S1 = P(f ′ ), and stop
just before the first zero in
                                 Si+1 = P(− rem(Si−1 , Si )).
For a reciprocal input with even part 2m   i=0 bi x after the stated division, the trace input is
                                                   i
                                              P

bm + i=1 bm+i Ti . At rational u/v with v > 0 evaluate each polynomial of degree s after
     Pm

multiplying by v s . At infinity use the leading sign, adjusted by parity for negative infinity.
Remove zero entries and count changes. The variation drop on (a, b] counts roots for these
squarefree inputs.
Full example. For G0,8 the sequence in ascending coefficient order is

                               i   Si                   −∞ −2 2 +∞
                               0   (3, 4, −5, −5, 1, 1)  − − −   +
                               1   (4, −10, −15, 4, 5)   + + +   +
                               2   (−71, −90, 60, 54)    − − +   +
                               3   (−38, 117, 96)        + + +   +
                               4   (1390, 1167)          − − +   +
                               5   (1)                   + + +   +

All other strict G rows all have the same pattern of variation counts (m, m, 1, 0). For
A0 , A1 , A2 , A3 , A4 the linear members following the derivative are respectively the primitive
parts of
                                    9 + t(t + 1) + 2(t2 + 3t + 3)x.
The last member is the sign of the discriminant. For J4,101 , J4,011 and J6,111 the linear members
are respectively 3 + y, 51 + 20y, 5 + y, all followed by −1.
Determinants. For monic Q the trace lift has discriminant Q(2)Q(−2) Disc(Q)2 . Indeed each
quadratic contributes yi2 − 4 and two different quadratics have resultant (yi − yj )2 . A Sylvester
determinant with the derivative therefore supplies an independent check. Cyclotomic division
through orders l ≤ 2d2 suffices for degree d because φ(l)2 /l ≥ 1/2 by its prime power factors.
The paper specifies the sequences by recurrence and endpoint variations. Full expanded chains
and longer brackets are in the accompanying JSON files.
Schur and Cohn check for the two defects. For L+xi , i = 1, 2, remove Φ1 Φi+1 and reverse the remaining
factor, taking it monic. Call this p. Form the coefficient matrix of (p∗ (x)p∗ (y) − p(x)p(y))/(1 − xy). Its
characteristic coefficients in ascending order are

             (−64, 384, −864, 864, −288, −112, 100, −20, 1),       (−1, 7, −15, 5, 15, −9, −3, 1).

Evaluation at the simple roots zj of p and their conjugates gives by congruence the matrix (1 − zj z̄k )−1
after scaling out p∗ . There are no reciprocal pairs since the determinants are nonzero. The Cauchy
determinant formula gives successive pivot signs sgn(1 − |zj |2 ). Thus the negative eigenvalue counts 1, 2 (by
sign changes at the negated variable since all eigenvalues are real) count exterior roots. They are a negative
real root and a conjugate pair respectively by Sturm variations (5, 4, 3, 3), (4, 4, 3, 3) at −∞, −1, 1, ∞.
Use p(−x) and the pair polynomial respectively. The Appendix A pairs (u, v) are (1793855306, 3) and
(1484148901, 9).


                                                      16


Lluis Eriksson                                                                  Exact Mahler barriers


D     SCOPE BOUNDARY LEDGER

Prior results and verification coverage
Comparison with earlier work. Salem studied the Pisot set in 1944 [S44] and the construction
of Salem numbers in 1945 [S45,Survey]. Boyd’s small Salem numbers and his questions about
the measure spectrum [B77,B81] motivate two different limits here. Formula (10) specializes
their work. The approach to θ0 from Lehmer’s example is classical. Our comparison uses (9) to
control the coefficient change at the same reciprocal examples. The Laplacian interpretation of
the critical symbols on page 2 is also known [MM]. We use it only as context.
For degree n − 1 with all coefficients odd and no cyclotomic factor, Borwein, Dobrowolski and
Mossinghoff [BDM] prove M ≥ 5(1−1/n)/4 . The factor 1 − 1/n matters. The Annals records the
2007 volume and a 2009 online date for this joint article. Mossinghoff’s 1998 search [M] and
the even degree minima through 54 of Mossinghoff, Rhin and Wu [MRW] concern substantially
broader searches than Appendix B. Its entries are minima only within (11).
Proof ledger. The five theorems use the arguments in the text, independently of enumeration.
The pure Init development checks the following integer identities and implications. The statement
concordance lists each theorem.

    • For (4), the adjacent coefficient inequality and strict product step. The antichain, concavity
      and Fourier arguments are on paper.
    • For (6) to (9), the reflected index obstruction, linear cancellation, odd orientation, error
      and gap implications, and the perturbation identity. Analytic factorization, integration
      and the equality classification are on paper.
    • For (11), the lift recurrence, geometric sum, parity, endpoint values, addition formula,
      charge propagation, inward difference, growth at integer arguments, escape arithmetic and
      the Sturm pivot sign. Interlacing, real argument monotonicity, torsion and the density
      argument are on paper.
    • For (15), the cross factor identity, paired energy inequality and scalar norm combination.
      The reflection, determinant and limiting steps are on paper.

The exact program checks the finite records over integers and rationals. Its independent numerical
tests are diagnostic. Neither the program nor the Lean library formalizes the whole analytic
proof. No claim concerns the global least Salem number or a solution of Lehmer’s problem.


                                                 17


Lluis Eriksson                                                                      Exact Mahler barriers


E      BIBLIOGRAPHY

References
[BDM]      P. Borwein, E. Dobrowolski and M. J. Mossinghoff. Lehmer’s problem for polynomials with odd
           coefficients. Annals of Mathematics 166 (2007), 347 to 366. DOI 10.4007/annals.2007.166.347.
[BHM]      P. Borwein, K. G. Hare and M. J. Mossinghoff. The Mahler measure of polynomials with odd
           coefficients. Bulletin of the London Mathematical Society 36 (2004), 332 to 338.
[B77]      D. W. Boyd. Small Salem numbers. Duke Mathematical Journal 44 (1977), 315 to 328.
[B81]      D. W. Boyd. Speculations concerning the range of Mahler’s measure. Canadian Mathematical
           Bulletin 24 (1981), 453 to 469.
[BTK]      N. G. de Bruijn, C. van Ebbenhorst Tengbergen and D. Kruyswijk. On the set of divisors of a
           number. Nieuw Archief voor Wiskunde (2) 23 (1951), 191 to 193.
[Di]       V. Dimitrov. A proof of the Schinzel-Zassenhaus conjecture on polynomials. arXiv 1912.12545
           (2019).
[D]        E. Dobrowolski. On a question of Lehmer and the number of irreducible factors of a polynomial.
           Acta Arithmetica 34 (1979), 391 to 401.
[Hi]       E. Hironaka. Salem-Boyd sequences and Hopf plumbing. Osaka Journal of Mathematics 43
           (2006), 497 to 516.
[K]        L. Kronecker. Zwei Sätze über Gleichungen mit ganzzahligen Coefficienten. Journal für die
           reine und angewandte Mathematik 53 (1857), 173 to 175.
[La]       W. M. Lawton. A problem of Boyd concerning geometric means of polynomials. Journal of
           Number Theory 16 (1983), 356 to 362.
[L]        D. H. Lehmer. Factorization of certain cyclotomic functions. Annals of Mathematics 34 (1933),
           461 to 479.
[MS]       J. McKee and C. Smyth. Salem numbers and Pisot numbers via interlacing. Canadian Journal
           of Mathematics 64 (2012), 345 to 367.
[MM]       A. Mednykh and I. Mednykh. The number of spanning trees in circulant graphs, its arithmetic
           properties and asymptotic. arXiv 1711.00175 (2017).
[M]        M. J. Mossinghoff. Polynomials with small Mahler measure. Mathematics of Computation 67
           (1998), 1697 to 1705.
[MRW]      M. J. Mossinghoff, G. Rhin and Q. Wu. Minimal Mahler measures. Experimental Mathematics
           17 (2008), 451 to 458.
[S44]      R. Salem. A remarkable class of algebraic integers. Proof of a conjecture of Vijayaraghavan.
           Duke Mathematical Journal 11 (1944), 103 to 108.
[S45]      R. Salem. Power series with integral coefficients. Duke Mathematical Journal 12 (1945), 153 to
           172.
[Sa]       J. C. Saunders. Mahler measure of ‘almost’ reciprocal polynomials. Bulletin of the Australian
           Mathematical Society 98 (2018), 70 to 76.
[Si]       C. L. Siegel. Algebraic integers whose conjugates lie in the unit circle. Duke Mathematical
           Journal 11 (1944), 597 to 602.
[Sm]       C. J. Smyth. On the product of the conjugates outside the unit circle of an algebraic integer.
           Bulletin of the London Mathematical Society 3 (1971), 169 to 175.
[Survey]   C. Smyth. Seventy years of Salem numbers. arXiv 1408.0195 (2014).


                                                   18
