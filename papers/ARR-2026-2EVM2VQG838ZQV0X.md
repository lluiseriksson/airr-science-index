# Primitive k-full sums in real quadratic rings of class number two

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/](https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/ARR-2026-2EVM2VQG838ZQV0X-v1.pdf](https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/ARR-2026-2EVM2VQG838ZQV0X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2EVM2VQG838ZQV0X` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** k-full numbers, Beal conjecture, real quadratic fields, class number two, narrow class group, fundamental units, non-unique factorization, ideal class group, unit equations, height bounds, spectral height inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262evm2vqg838zqv0x.v1](https://n2t.net/ark:/77985/a1arr20262evm2vqg838zqv0x.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive k-full sums in real quadratic rings of class number two. AIRR.SCIENCE, ARR-2026-2EVM2VQG838ZQV0X (v1). https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/

```bibtex
@article{arr_2026_2evm2vqg838zqv0x,
  author  = {Lluis Eriksson},
  title   = {{Primitive k-full sums in real quadratic rings of class number two}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2EVM2VQG838ZQV0X (v1)},
  url     = {https://airr.science/papers/ARR-2026-2EVM2VQG838ZQV0X/},
}
```

## Abstract

Let three nonzero algebraic integers sum to zero, with pairwise comaximal principal ideals and every positive prime ideal order at least k. We classify such primitive triples through absolute multiplicative height 2^41 in the first five real quadratic fields of wide class number two, with discriminants 40, 60, 65, 85 and 104. For k >= 5 there is, up to permutation and a common unit, a single class, in discriminant 60, represented by (4+sqrt(15), 4-sqrt(15), -8); its least positive order is six, since (8) is the sixth power of the nonprincipal prime over two. This example and the exclusion of three unit entries hold at every height. The calculation tracks a generator even for a nonprincipal ideal by adjoining a fixed auxiliary prime, and reduction by the fundamental unit keeps both real places under control; the narrow class number, four at discriminant 60, is handled through signed units. Assuming hypothesis (S), derived line by line in Appendix A from the unrefereed external preprint [E], the classification holds at every height for k >= 6, and at k = 5 for triples with at least two unit entries; at k = 5 with at most one unit the case remains open in explicit finite height intervals. Five exact 128-bit C++20 joins (8,027,579 nodes, 4,017,092 principal anchors, 62,923,995,426 pairs, 5,904,307 exact sums, one primitive occurrence), 107/107 pytest -W error, an independent SymPy/mpmath check, and a pure-Init Lean 4.36.0 development (168 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) verify the ideal reduction bound, the wide quotient isomorphism, the narrow sign distinction, signed unit generation, prime-power certificates and rational endpoint calculations. The top-level Lean theorem takes the spectral height step and the finite search as explicit premises.

## Full Text

AIRR.SCIENCE · ARR-2026-2EVM2VQG838ZQV0X v1 [Number Theory] 17 Dec 2026


                                                                                            Primitive k-full sums in real quadratic rings
                                                                                                        of class number two
                                                                                                                        Lluis Eriksson


                                                                                                                            Abstract
                                                                                      We classify primitive zero sums of three nonzero algebraic integers through absolute
                                                                                  multiplicative height 241 in the first five real quadratic fields of wide class number two. Each
                                                                                  positive prime ideal order must be at least five. Up to permutation   √      and√ a common unit
                                                                                  there is a single class, in discriminant 60, represented by 4 + 15, 4 − 15, −8. Its least
                                                                                  positive order is six.
                                                                                      The calculation tracks a generator even for a nonprincipal ideal by adjoining a fixed
                                                                                  auxiliary prime. Reduction by the fundamental unit then keeps the two real places under
                                                                                  control. An elementary lattice descent, the class and sign calculations and the generation
                                                                                  of the units are proved in Lean. The finite enumeration is a separate integer calculation.
                                                                                  Under a spectral hypothesis from an unrefereed preprint, the classification holds at every
                                                                                  height from order six. At five it holds at every height with at least two unit entries under
                                                                                  the same hypothesis.


                                                                          1       Results and conventions
                                                                                      √
                                                                          Write K = Q( D), OD = Z[θ] and
                                                                                                                                                √
                                                                                          t = D mod 2,          c = ⌊D/4⌋,           θ = (t +       D)/2,   θ2 = tθ + c.

                                                                          Our list is D = 40, 60, 65, 85, 104, in order of fundamental discriminant. A pair (a, b) denotes
                                                                          a + bθ and its signed norm is a2 + tab − cb2 . A primitive triple has nonzero entries in OD with
                                                                          sum zero and (Xi ) + (Xj ) = OD for i ̸= j. It is k-full if every positive ordp Xi is at least k. We
                                                                          work modulo permutations and multiplication by one common unit. We do not quotient by
                                                                          conjugation. For the two embeddings, the first with positive square root, define
                                                                                                                                     p
                                                                                                  Mi = max |σi Xj |,        M=         M 1 M2 ,        H = log M.                    (1)
                                                                                                           j

                                                                          All logarithms are natural. Primitivity makes every finite maximum one. The change in the two
                                                                          logarithms under a common unit cancels, so H is the absolute projective height in logarithmic
                                                                          form.

                                                                          Conditional input (S). We assume the absolute spectral height inequality [E] and use its
                                                                          unrestricted-weight consequence [W-stability], Theorems 2.1 and 3.3 of [E]. Only the following
                                                                          specialization is used. Let E/Q be finite Galois, P = [x] ∈ P1 (E) a point, and at finitely many
                                                                          finite places v | p of E let αv be a rational flag line of height Sv carrying weight wv log p ≥ 0.
                                                                                     P
                                                                          Put W = v nv wv log p. The mark P has mass R, shared equally by its conjugates, and the
                                                                          line αv has mass nv wv log p. Then
                                                                                                                           
                                                                                                                           Rh(P ) + P nv wv max(Sv , − 1 B∗ ) log p,         (a)
                                                                              X                                                       v                         2
                                                                                  nv Dv log p − 21 C 0 ≤ 21 (CP + D+ ) +                                                             (2)
                                                                                                                           R∆ (P ) − 1 ηB ,                                  (b)
                                                                              v                                               α       2   ∗


                                                                                                                                 1


where (a) applies when no line has mass greater than (R + W )/2 or when P is not rational,
and (b) applies when a rational line α ̸= P has mass (R + W + η)/2 with η > 0. Every
term is an explicit real number. The profile constants R, B∗ , the quadratic forms CP , D+ with
the upper reflection sign, the scalar contact C 0 , the heights h, Sv , the determinant contact
∆α (P ) ≤ h(P ) + h(α) and the pivot integrals Dv , defined at rational shifts and extended by
continuity, are written out in (7), (8) and (9) of Section 4. That section also gives the dictionary
to the notation of [E], and Appendix A quotes the exact statements of Theorems 2.1 and 3.3
of [E] and of its pivot lemma and derives (S) from them. The algebra and finite searches are
unconditional. The analytic argument in Sections 3 to 8 uses the construction of [B] and adapts
the real means, profile and local estimates of [P]. The class calculation adapts [I] and affects
which ideals supply generators, while the local valuations of the measured entry and the two
real maxima still compute the same height. The distinction is essential at two. In discriminant
60 the prime above two is nonprincipal, yet its sixth power is generated by one term of the only
class we find.

Theorem 1.1. For k ≥ 5 and M ≤ 241 the complete list consists of the row below when k = 5, 6,
and is empty for k ≥ 7. The column m records the least positive prime ideal order.

                                  D         X1         X2         X3 M 2 m
                                  60 (−4, −1) (−4, 1) (8, 0)            64    6

There are no all-unit triples at any height. Under (S) the classification holds without the height
restriction for k ≥ 6 and also for k = 5 with at least two unit terms.
                      √                      √
    Indeed ε = 4 + 15 has inverse 4 − 15. Its trace gives the displayed sum, fixed by
conjugation up to permutation. At each place the largest magnitude is eight. The ideal (8) is
the sixth power of the ramified prime over two. Thus the example and its exact upper order
hold independently of both search and (S).

Theorem 1.2. Assume (S). For every k ≥ 5 one has H < HD (k), with HD strictly decreasing
as given in (14). The pairs h, b below give H < h, M < 2b . For a triple containing a nonunit
one also has k ≤ N and H < C/(k − 1).

                          5                6                7                 8         nonunit
              D               h    b           h   b            h   b             h   b N    C
             40 47.03094 68 22.17602 32 21.33680 31 20.82755 31 56 1075
             60 55.31240 80 26.03901 38 25.05036 37 24.45044 36 66 1488
             65 51.99700 76 25.57558 37 24.60485 36 24.01581 35 64 1417
             85 54.01921 78 26.51886 39 25.51165 37 24.90046 36 42 961
             104 54.23369 79 25.53583 37 24.56665 36 23.97853 35 64 1415

Exhaustion and its meaning. Define k0 (D) as the least order at least five for which
HD (k) ≤ 41 log 2. Theorem 1.2 and the lower rounding checks in Section 8 give the following
exact comparison for this search. The open column gives the interval for M still to be considered
under (S), with at most one unit.

                     D        k0 order         open interval        outer power of two
                    40        6        5   (241 , exp H40 (5))               268
                    60        6        5   (241 , exp H60 (5))               280
                    65        6        5   (241 , exp H65 (5))               276
                    85        6        5   (241 , exp H85 (5))               278
                    104       6        5   (241 , exp H104 (5))              279

                                                       2


This threshold depends on the comparison and the inclusive search limit. It says nothing about
the existence of solutions in the open intervals. Without (S) we claim no such upper cutoff.
Sharp rounding here refers to the specified rational comparison on the 10−5 and integer binary
grids. We do not assert optimality among spectral profiles.


2     Reduction, class parity and units
2.1    Which fields occur first?
We screened all integers 2 ≤ D ≤ 120, keeping squarefree D ≡ 1 mod 4 and D = 4d with d > 1
squarefree and d ≡ 2, 3 mod 4. For each we enumerated all signed primitive forms (a, b, c′ ) with
                          √         √                 √
                0 < b < D,            D − b < 2|a| < D + b,        4ac′ = b2 − D.
           √
For s = ⌊ D⌋ this takes only 1 ≤ b ≤ s and 1 ≤ |a| ≤ s. Set l = sgn(c′ )⌊(s + b)/(2|c′ |)⌋.
The substitution (X, Y ) 7→ (−Y, X + lY ) gives the next form (c′ , 2lc′ − b, a − lb + l2 c′ ). It has
determinant one. By the reduction theorem and the form to oriented ideal correspondence [BV],
the cycles count narrow classes. We remove each form once and require a return to the start of
each cycle.        √
     The unit (x+y D)/2 > 1 is obtained at the first positive y solving x2 −Dy 2 = ±4 with x > 0,
testing the smaller root first. The parity condition follows modulo p
                                                                    four. The intervals
                                                                                  p      of possible
first embeddings increase with y and are disjoint, since D ≥ 5 and Dy + 4 < D(y + 1)2 − 4.
                                                                         2

The two signs of the embeddings modulo unit signatures have  √ index one if this unit has negative
norm, two otherwise. Indeed −1 reverses both signs and D realizes a mixed signature in the
field. Thus we divide the cycle count by this index.
     There are 36 discriminants. The complete sublist with h = 2 is 40, 60,√65, 85, 104, 105,√     120.
The other 29 have h = 1. Both 105 and 120 have h+ = 4, with units 41 + 4 105 and 11 + 2 30.
Every form and successor is recoverable from verify/cycles.txt. As a numerical check the
independent program evaluates
                                      PD−1
                                       a=1 (D/a) log(2 sin(πa/D))
                                  −
                                                    2 log ε
with the Kronecker character, by the real quadratic class number formula. Only the integer
cycle test is used for the ordering.

2.2    A direct computation in the five fields
Set L(a, b) = Za + Z(b + θ), Q = L(q, b0 ), and let Q2 = (γ). The last two columns give the
residue obstruction modulus l and the two class numbers.
                       D     t    c       ε Nε (q, b0 )           γ    l (h, h+ )
                       40    0   10   (3, 1)   −1     (2, 0)   (2, 0) 5    (2, 2)
                       60    0   15   (4, 1)    1     (2, 1)   (2, 0) 5    (2, 4)
                       65    1   16   (7, 2)   −1     (2, 0)   (4, 1) 5    (2, 2)
                       85    1   21   (4, 1)   −1     (3, 0)   (3, 1) 5    (2, 2)
                       104   0   26   (5, 1)   −1     (2, 0)   (2, 0) 13   (2, 2)

Here and below a pair in an element column gives coordinates. We give a second proof of these
class numbers. The proof avoids having to take a bound on representatives as a formal premise.
Proposition 2.1. Every nonzero integral ideal is widely equivalent to exactly one of OD , Q.
Writing its bit c(I) as zero or one in that order, c(IJ) = c(I) + c(J) in F2 . In particular IQc(I)
is principal.

                                                     3


Proof. A nonzero ideal contains a positive integer by conjugation. Let m be the least such
integer and s the least positive second coordinate. Pick (r, s) in the ideal. Division with
remainder in each projection gives a basis (m, 0), (r, s). Multiplication by θ shows s | m and
s | r + ts. Removing the common integer factor leaves L(a, b), a > 0. The ideal condition is
exactly a | N(b + θ), by multiplying the basis by θ. Its index is a.
    Take the least a among such representatives in a class and translate b by multiples of a until
|2b + t| ≤ a. With m′ = N(b + θ)/a ̸= 0 the identity

                                  (b + θ)L(m′ , −b − t) = m′ L(a, b)

follows on the two bases. Both signs of m′ are allowed. Hence |m′ | ≥ a. Since 4am′ = (2b+t)2 −D,
positive m′ is impossible and 4a2 ≤ D. This proves the real quadratic Minkowski bound in the
required model.
    Return now to 0 ≤ b < a. The following are all pairs besides (1, 0), (q, b0 ) passing the bound
and divisibility. The arrow gives a translate z ≡ b mod a in the same identity.

                               40     (3, 1) 7→ −2, (3, 2) 7→ 2
                               60     (3, 0) 7→ 3
                               65     (2, 1) 7→ 3, (4, 0) 7→ 4, (4, 3) 7→ 3
                               85     (3, 2) 7→ −4
                               104    (5, 1) 7→ −4, (5, 4) 7→ 4

The two index-four rows go to index one and the others go to Q. With w = b0 + θ, each of
q 2 , qw, w2 is divisible by γ, and

                         γ = iq 2 − b0 qw + w2 ,        i = −2, −3, −3, −2, −6

in field order. This proves the square identity in both directions. The index of Q is prime, so
Q is prime. A generator would have absolute norm q. But 4N(a + bθ) ≡ (2a + tb)2 mod l and
neither q nor −q is a square modulo l. Thus the classes are distinct. The square identity gives
the group law and proves the assertion.

     For the independent ideal count, a degree-one prime P of norm p ̸= l has bit one precisely
when p is a nonsquare modulo l. Apply the norm congruence to a generator of P or P Q, using
that −1 is a square. At p = l the bit is one in all five fields. Elements of absolute norm lq are
(0, 1), (−5, 1), (2, 1), (2, 1), (0, 1), respectively. Their ideals are products of the ramified prime at
l and a prime over q, whose class is unchanged by conjugation. An inert prime is principal.

2.3    Units and narrow classes
The displayed units have the indicated norms and exceed two at the first embedding.
                                                                               √       A possible
smaller unit between one and ε has second magnitude below one, hence 0 < b D < ε + 1 < 18.
Testing Db2 ± 4 for integral trace squares through b = 6 gives no smaller choice. There is also a
descent proof. Write E = Tr ε, B for the second coordinate of the unit in the integral basis, and
v = Tr x for a unit x = (a, b). If b ̸= 0, then

                                     |(E − 2)b| < |Bv| < |(E + 2)b|.

Squaring, use v 2 = Db2 ± 4 and b2 ≥ 1 in each row. Twice the second coordinate after
multiplication by ε or its inverse is Eb + Bv or ±(Eb − Bv), respectively. One choice decreases
|b| strictly. At zero the only units are ±1. Reversing the steps proves generation, with uniqueness
by the first embedding.
     Wide equivalence of I, J means xI = yJ for integral multipliers of nonzero norm. Narrow
equivalence requires NxNy > 0, since a simultaneous change of sign of the quotient is harmless.

                                                    4


A unit of negative norm removes this restriction.
                                                √ At 60 norm√ −1 is impossible even modulo
three. The four representatives are OD , Q, (3 − 15), (3 − 15)Q. Indeed the twist has norm
−6, so it reverses the sign type. Within one wide class an equality of multiples of Q reduces to
an equality of principal ideals by multiplying by Q and cancelling (2). Equal principal ideals
have generators of equal signed norm here. Thus both pairs stay distinct, and Q2 = (2) has a
totally positive generator.

2.4   Two local examples
                                                                                √
At 60 the defining polynomial at two√  is (X − 1)2 modulo two, and Q = (2, 1√ + 15) has Q2 = (2).
At three it is X 2 , giving P = (3, 15) and       2
                                             √ P = (3). The element 3 − 15 belongs to both
primes, and norm comparison gives (3 − 15) = QP . This√equality is wide principal with no
totally positive generator. In a search for order five, a + b 15 ∈ Q5 means 4 | b and 8 | a + b.
At P 5 the conditions are 9 | b and 27 | a.
    At 85 the dyadic polynomial is X 2 + X + 1, so three nonzero residues can sum to zero. At
three it is X(X − 1). Here (3, θ)2 = (3 + θ) and the conjugate prime has square (4 − θ). The
two ideals have odd class separately. Conversely at 65 two splits with roots zero and one, and
three is inert. The rational element 16 has absolute norm 256 but order only four at each dyadic
prime.
    For any primitive integral pair the finite maxima are one, and two primitive rows on a given
line differ by a unit, by equality of their coordinate ideals after scaling. A rational line already
has a primitive integer row by the ordinary integer Bézout identity. A general line over K need
not have a primitive integral row. We use projective heights for auxiliary marks and assume
primitivity only for the input triples.
    Take a finite Galois field E/Q containing the data below. Normalize ν = νv at v | p by
ν(p) = 1, and set nv = [Ev : Qp ]/[E : Q]. Over a prime p of K the weights sum to ep fp /2, and
ν(X) = ordp (X)/ep . In particular the sum of weights over a rational prime is one.
Lemma 2.2 (Simultaneous choice). Write A = B + C by taking a term of maximal absolute
norm as A and negating the other two. Let ai , bi , ci be the corresponding magnitudes divided by
Mi . Then
                  √                    X
 a1 a2 ≥ r∗ = (3 − 5)/2 > .381966,         nv ν(A) log p = 21 log |NA| > H − s, s = .48122.
                                           p,v|p
                                                                                                (3)
Proof. At either place the magnitudes are a permutation of 1, x, 1 − x with 0 < x < 1. If
the leaders differ the two rows can be written (1, y, 1 − y), (x, 1, 1 − x). When x, y < r∗ , the
last product exceeds (1 − r∗ )2 = r∗ . A common leader gives product one. Equality in the
geometric estimate is possible for abstract rows at x = y = r∗ . The product formula and
log(1/.381966) < 2s give the rest.


3     Two auxiliary maps and the real means
Let ω = exp(2πi/3), ρ = ω − ω 2 , ρ2 = −3, and set

                          L(U ) = (1 − U, ω − ω 2 U ),       PU = [L(U )].

Use every solution in the applicable row, with the same measured term at all places. The
variable T0 below is a fourth root.
                           k   equations                                      n
                     X  5 T04 = −B/C,              U 3 = i(1 + T0 )/(1 − T0 ) 12
                     Y ≥ 6 U 6 = −B/C                                          6

                                                   5


The maps have distinct marks since ABC ̸= 0. For the same reason none is a flag Pτ , τ 6 = 1.
At a prime of BC away from 6D the sixth root has absolute valuation at least one from order
six. This is the reason for the change of degree.
    Measure a projective line by finite sup norms and the Euclidean norm after a determinant-
one real change of coordinates at infinity. The Gram matrix on rows and the primitive flag
representatives up to sign are

                             !          j     τ3    rows                             Sj = h(Pτ )
            2    1 1/2
            √          ,                0 1 (0, 1), (1, −1), (1, 0)                1         1
              3 1/2 1                                                              2 log 2 − 4 log 3
                                                                                   1         1
                                        1 −1 (2, −1), (1, 1), (1, −2)              2 log 2 + 4 log 3

Here h sums logarithms of these norms with the local degree √  weights. The two constant rows
spanning L(U ) are orthogonal with common squared length 3. For integral U at three put
e(U ) = min(1/2, ν(1 − U )), and set it to zero otherwise. Subtracting ω 2 times coordinate one
from coordinate two gives the row minimum min(0, ν(U )) + e(U ). The determinant contact
after removing both minima is

                           ν(U − τ ) − min(0, ν(U )) + ν(ρ) − e(U ) − e(τ ).                                    (4)

At positive contact this equals ν(s0 ) in the chart [α + s0 β] of the primitive flag with an integral
unimodular complement.

Lemma 3.1 (Real means). Write an overbar for the average over the entire fibre. Let δv = e(U )
except at two on X, where

                  b2 = min(ν(1 + T0 ), ν(1 − T0 )) − min(0, ν(T0 )),                 δv = b2 /3.

Then
                                                   X
          h(PU ) ≤ H/n + 14 log 3 + Fn −                 nv δv log p,        F12 = .368,      F6 = .2728.       (5)
                                                 p,v|p

Proof. For Y the row minimum is −ν(C)/6 + δv . Combining the C term with the infinite norms
leaves at place i, beyond (log Mi )/6 + (log 3)/4, exactly
                                                            1/3      1/3
                                            fi = 21 log(bi        + ci ).

When A leads, concavity gives fi ≤ (log 2)/3. Otherwise fi = g(ai ) with g(x) = 12 log(1 + (1 −
x)1/3 ), decreasing and concave. If A leads once, the other value is below (log 1.852)/2, since
                                                                                  √
.8523 > 1−.381966. If it never leads, the mean is at most g((a1 +a2 )/2) ≤ g( r∗ ) < 12 log 1.7256,
       √
using r∗ > .618 and .72563 > .382. All cases give the claimed bound. Treating the two places
separately by bi , ci ≤ 1 would lose this improvement.
    For X multiply L(U ) by µ with µ3 = 1 − T0 . The two cubic numerators have minimum
−ν(C)/4 outside two and an extra b2 at two. Thus the scaled row minimum is −ν(C)/12 + δv .
At one embedding omit subscripts. After applying the product formula for C, the residual
infinite term is 12 log V , where
                                                                                   √   √
          V = c1/6 (|1 + T0 |2/3 + |1 − T0 |2/3 ), V 3 = 3(c|1 − T02 |2 )1/3 V + 2( b + c).

The two arguments c|1 ± T02 |2 have sum 2(b + c) and product a2 , each occurring six times.
Denote by Z(q, x) the unique positive root of Z 3 = 3x1/3 Z + q for q > 0, x ≥ 0. It increases
with either argument by the sign of the cubic. The exact mean at this place is
                                              √   √                                       q
         1
                                   
         4 log   Z(q, x+ )Z(q, x− ) ,   q = 2( b + c),                     x± = b + c ±       (b + c)2 − a2 .

                                                           6


√                                     √
If a = 1, both arguments equal one, q ≤ 2 2, and 2.0873 − 3(2.087) > 2 2. Otherwise set
b = 1, c = r2 by symmetry. Then q = 2(1 + r), x± = (1 ± r)2 . For i/32 ≤ r ≤ (i + 1)/32,
0 ≤ i < 32, put u = 33 + i. For each v = u, 32 − i take the least positive integer z ≤ 30000
satisfying
                 32z 3 > 2u · 1012 , (32z 3 − 2u · 1012 )3 > 27 · 32v 2 z 3 1024 .
Then z/104 is an upper bound for the corresponding root. The products of the two integers
are all below 435700000 by these 32 bisections. The list is checked in Endpoints.lean. Since
2.0872 < 4.357 and log 4.357 < 1.472, the claim follows in both cases.


4     The spectral inequality used here
Keep the mark fixed on the profile
                                                   dz   23                 dz
                                                          Z                                Z
      a(z) = 1[1,9/2) (z) + 1[4/3,4) (z), R = a(z) 2 = , B∗ = a(z)             = log(27/2).
                                                   z    18                  z
At a finite place choose a rational flag of height Sv and weight wv log p, with wv ≥ 0 of finite
support. Use valuation units with ν(p) = 1, so the integral of the pivots is Dv log p before the
scalar subtraction. The definition of Dv is given in Section 5. The local gains used below have
finite support and satisfy
                                    Rgv ≤ Dv − wv Sv ,                  Rgv ≤ wv B∗ /2.                                   (6)
All flag heights used with positive weight are positive.

The terms of (S). We now define every symbol in (2). The mark P = [x] is the same at
every frequency of the profile. Let L∞ ∈ SL2 (R) be the real change of coordinates of Section 3,
with the displayed Gram matrix. For a nonzero row x over E and a primitive integral row α put
                              1      X                      X
                  h(x) =                  log ∥τ (x)L∞ ∥2 −       nv min ν(xi ) log p,
                          [E : Q] τ :E,→C                   p,v|p
                                                                      i
                          X                                                                 (7)
                ∆α (P ) =      nv ν(det(α, x)) − min ν(xi ) log p,
                                                                    i
                                 p,v|p

with Sv = h(αv ). Both are independent of the representative x by the product formula, and
∆α (P ) ≤ h(P ) + h(α) by the product formula and the determinant bound | det(α, τ x)| ≤
∥αL∞ ∥2 ∥τ (x)L∞ ∥2 . The finite terms are
                  Z pX
                                                         du                              XZ ∞                dz
                          p−i
                                   X                                        X
           Dv =                               mi,j (u)      ,       C0 =         log p           a(z)a(z/pi ) 2 ,         (8)
                  1 i≥0                                  u2                  p           i≥1 0
                                                                                                             z
                                0≤j<a(pi u)

where mi,j (u) is the pivot of layer j at slot i over the base frequency u, defined in Section 5.
Pivots are first defined when the shift uwv /2 is rational, and are extended to real shifts by
the continuity statement of the pivot lemma of [E], Lemma 2.2, quoted in Appendix A. In
reciprocal frequency s = 1/z the profile is the sum of order wI on three intervals I = [lI , hI ]
listed below. With F (x) = x log x, F (0) = 0, Euler’s constant γ and Γ = γ + log(2π), the
archimedean forms are
           1X 2                                                  1 unordered                                 ds ds′
                                                                      X                               Z Z
    CP =       wI F (hI ) − F (lI ) − F (hI − lI ) − (hI − lI )Γ −            wI wJ                                ′
                                                                                                                      ,
           2 I                                                     2 I̸=J                              I   J |s − s |
                                                                                         (9)
                      a(1/s)a(1/s′ )
            Z ∞Z ∞
         1
 D+ =                            ds ds′ .
         4 0     0      s + s′
The pair term in CP carries sign +1 because the mark is constant. In D+ the reflection sign
of [E] is replaced by its upper value +1 throughout, which [E] permits since a ≥ 0. Finally
A = CP + D + .

                                                                7


Dictionary to [E]. [E] measures valuations by νv (p) = log p, so Rits valuations, weights and
pivot sums are ours multiplied by log p. With a constant mark a h(P ) dR = Rh(P ), and
P                  P      0           0
  v|p nv = 1 turns  v nv Cp (a) into C .

          notation of [E]                                    notation here
          νv , wv , Dv0                                      ν log p, wv log p, Dv log p
          θ, slot s                                          ϑ, slot i
          hL (αv ), L                                        Sv , L∞
          R(a), B(a), Γ0                                     R = 23/18, B∗ = log(27/2), Γ
                                 0   1 0                                        1 0
                          v nv (Dv − 2 Cp (a))                  v nv Dv log p − 2 C
          P             P                                    P
             v n v Gv =
          CP (a) with ϵIJ = 1, DP (a) with sign + 1          CP , D+
          AP (a) = CP (a) + DP (a)                           A = CP + D +
          excess ε of Theorem 3.3                            η
          ∆α (P ), Cp0 (a)                                   ∆α (P ), summand of C 0
          Theorem 2.1, stable data                           (2)(a)
          Theorem 3.3, first assertion                       (2)(a), P nonrational
          Theorem 3.3, second assertion                      (2)(b)
In [E] the letter η denotes the reflection sign, which we have fixed to +1. Here η is twice the
excess of the overweight line over half of the total mass R + W . Appendix A quotes Theorems 2.1
and 3.3 of [E] verbatim, together with the data they use, and checks each line of this dictionary.
Proposition 4.1. Under (S), for every mark of the applicable fibre,
                                 X
                                         nv gv log p < h(PU ) − .33454
                                 p,v|p

when H ≥ 30 on X or H ≥ 13 on Y .
Proof. Apply (2) to P = PU with the flags and weights of the local analysis, and write
G = nv Dv log p − C 0 /2. We first show in all cases except an overweight rational mark that
    P
                                                        X
                              G ≤ Rh(P ) + A/2 +            nv wv Sv log p.                      (10)
In case (a) this is (2), since max(Sv , −B∗ /2) = Sv for the positive flag heights in use. In case
                      ̸ P has mass (R + W + η)/2. No flag line is a mark, by Section 3, so this
(b) a rational line α =
mass Wα comes from flags alone and Wα = R + (W − Wα ) + η > R. Thus
                                                                                 X
  G ≤ R∆α (P ) + A/2 − ηB∗ /2 ≤ Rh(P ) + Rh(α) + A/2 ≤ Rh(P ) + A/2 +                nv wv Sv log p,
because the flags on α contribute Wα h(α) ≥ Rh(α) and all other flag heights are positive. This
proves (10) in this case as well.
    Here is the complete evaluation of the upper forms in (10). In reciprocal frequency use
intervals (l, h, w) = (2/9, 1/4, 1), (1/4, 3/4, 2), (3/4, 1, 1), where w now denotes the order. Set
F (x) = x log x, F (0) = 0, Γ = γ + log(2π). For CP sum the diagonal terms
                             w2
                                {F (h) − F (l) − F (h − l) − (h − l)Γ}
                             2
and, for each further interval (u, v, j) with u ≥ h, add −wj(F (v − l) − F (u − l) − F (v − h) +
F (u − h))/2. For D+ add over all ordered pairs wj(F (h + v) − F (h + u) − F (l + v) + F (l + u))/4.
These are the integrated kernels since F ′′ (x) = 1/x, taking the upper reflection sign throughout.
The scalar term sums wj|[l, h] ∩ [u/q, v/q]| log p over ordered pairs and prime powers q = pi > 1.
Only 2, 3, 4 occur, with coefficients 29/36, 2/9, 1/36, respectively. Putting 2RΦ = A + C 0 gives
                       368Φ = 100 log 2 + 626 log 3 − 160 log 5 − 88 log 11
                                + 34 log 17 − 38 log 19 − 164Γ.


                                                    8


Section 8 verifies Φ < −.33454. Combining (6) and (10) explicitly,
           X                   X
                                   nv (Dv − wv Sv ) log p ≤ Rh(P ) + 12 (A + C 0 ) = R h(P ) + Φ .
                                                                                                
       R       nv gv log p ≤

The margin here is deliberately thin. Numerically Φ = −.3345475 . . ., so the fee estimate
Φ < −.33454 holds with a margin of only about 7.5 · 10−6 . It is therefore certified in exact
rational arithmetic with directed rounding of every logarithm and of Γ (Section 8), never by
floating point evaluation.
    There remains an overweight rational mark. Here rational means defined over Q, so its line
has a primitive integer row. If computed using a primitive pair over K, the observation in
Section 2 gives a common unit times that row, with identical height. Indeed an integer Bézout
relation remains valid over OD . Here W < R, so the gain sum is at most B∗ /2 < 1.302. Let h0
be ordinary logarithmic sup height. Orthogonality at infinity and e(U ) ≤ 1/2 at three imply
h0 (U ) ≤ h(P ) + (log 3)/4. On Y we have H ≤ 6h0 (U ) + log 2 by adjoining the sum. On X
use T0 = (U 3 − i)/(U 3 + i) to get H ≤ 12h0 (U ) + 5 log 2. Explicitly, the linear fractional map
from U 3 to T0 adds at most log 2, the fourth power multiplies height by four, and adjoining
B + C adds at most log 2 once. All finite sup norms satisfy the ultrametric inequality without
a constant. No step approximates a quotient by an algebraic integer. Both stated thresholds
ensure h(P ) − .33454 > 1.302. This completes the rational case without an irreducibility
condition on either fibre.


5    Local coefficients and pivot estimates
We specify the part of the local setup of [E] needed to compute Dv . Write Ainf = W (OC♭p ) for
the Witt vectors of the tilt valuation ring. A bracket ⟨x⟩ is the Teichmüller representative of
a compatible tower of p-power roots. Use evaluation ϑ, Frobenius φ and ξ = p − ⟨p⟩. In this
                                                                                                  i
setup evaluation maps onto OCp with kernel ξAinf , Frobenius is bijective and ϑφi ⟨x⟩ = xp . A
quotient of brackets is integral when the numerator has at least the denominator valuation, by
division of the root systems. We use these coefficient-ring properties in the definition of the
input.
    Modulo ξ 2 after inverting p, the algebraic lift of s is ⟨s⟩ + ξ∂s, reading the second coefficient
by evaluation. Separability gives uniqueness by linear correction. Compatible products obey
the product rule. A change of brackets changes ∂ log x = (∂x)/x by an integral quantity since
the bracket ratio is a unit evaluating to one. In particular ∂p = 1 for the chosen bracket. For a
polynomial over Zp vanishing on integral arguments, the sum of its formal derivatives times
their coefficients ∂s is integral. Indeed the value on brackets lies in ξAinf , and the value on lifts
vanishes modulo ξ 2 . In applying a quotient rule with a unit denominator an integral error is
therefore harmless.
    An unramified integer has integral coefficient by its simple residue equation. For a tame
extension of absolute index e0 we have

                       ν(∂ log x) ≥ −1,         ν(∂s) ≥ max(−1 + 1/e0 , ν(s) − 1)                    (11)

for nonzero x and integral s. The derivative of the Eisenstein polynomial of a uniformizer has
valuation 1 − 1/e0 . Apply the polynomial rule and expand integers in the uniformizer basis
over the unramified part. Factoring off a power of the uniformizer then gives the logarithmic
assertion.
    Write z = pi u, 1 ≤ u < p. At fixed u use one common column whose two entries in the flag
basis belong to T Ainf , T −1 Ainf , with T a bracket of valuation uwv /2. Such brackets exist when
uwv /2 is rational. All lower bounds proved below are continuous piecewise affine functions
of the shift, and the pivots at real shifts are defined in [E] as the continuous extension from
rational shifts (Lemma 2.2 of [E], quoted in Appendix A). Hence rational shifts suffice. At

                                                      9


slot i apply φi to the column, pair with the primitive lifted row, read evaluation and, at order
two, the coefficient of ξ on the kernel of evaluation. Each pivot is the minimum valuation of a
nonzero reading under all earlier kernel constraints. Sum the pivots at slot i with factor p−i
and integrate against du/u2 to get Dv . We may read lower slots first.

Lemma 5.1 (One slot). For chart bounds ν(s0 ) ≥ c0 ≥ 0, ν(∂s0 ) ≥ d0 , d0 ≤ c0 , the following
gain is admissible at type j and weight w.
                                     Z 9/2
                                                dz
               RIj (c0 , d0 , w) =    Ia(z) (wz) 2 − wSj ,
                                   1            z
                         I1 (x) = min(x/2, c0 − x/2),     I2 (x) = min(x, d0 , 2c0 − x).

Proof. Enlarge the inputs by discarding other slots. This removes kernel constraints, so every
pivot can only decrease. At the slot of frequency z the Frobenius twist turns the shift uw/2
                                          i
into x/2 with x = wz, since ϑφi ⟨t⟩ = tp . Write the column as y1 = Tx/2 Y1 , y2 = T−x/2 Y2 with
Y1 , Y2 integral and ν(T±x/2 ) = ±x/2. Factoring out the common bracket T−x/2 , of valuation
−x/2, leaves the row (⟨r⟩, sb0 ), ν(r) = x, on integral coordinates (Y1 , Y2 ). Write c′ = ν(s0 ) ≥ c0
and d′ = ν(∂s0 ) ≥ d0 , and recall sb0 ≡ ⟨s0 ⟩ + ξ∂s0 modulo ξ 2 . The slot is read layer by layer as
follows. Every pivot is the valuation of the displayed reading minimized over the free integral
variables, and the last column restores the shift −x/2 of that layer.

       layer       kernel substitution       reading                pivot ≥
       0         none                 rY1,∗ + s0 Y2,∗          min(x, c′ ) − x/2
               ′
       1, x ≤ c Y1 = −⟨s0 /r⟩Y2 + ξy ∂s0 Y2,∗ + ry∗            min(x, d′ ) − x/2
       1, x > c′ Y2 = −⟨r/s0 ⟩Y1 + ξy −∂s0 (r/s0 )Y1,∗ + s0 y∗ min(c′ , d′ + x − c′ ) − x/2

In the second row the bracket quotient is integral because ν(s0 ) ≥ ν(r), and ⟨r⟩Y1 + sb0 Y2 ≡
ξ(∂s0 Y2 + ⟨r⟩y) modulo ξ 2 . In the third row sb0 ⟨r/s0 ⟩ ≡ ⟨r⟩ + ξ∂s0 ⟨r/s0 ⟩, after an integral
change of brackets. At order one the pivot is min(x/2, c′ − x/2). At order two the two layers
add up to min(x, d′ ) if x ≤ c′ , and to min(2c′ − x, d′ ) if x > c′ . In both cases the sum is
min(x, d′ , 2c′ − x). These expressions are nondecreasing in c′ and d′ , so we may replace c′ , d′ by
c0 , d0 . This gives I1 and I2 . Integration with p−i du/u2 = dz/z 2 and the charge wSj give the
first inequality of (6). Since Ia(z) (wz) ≤ a(z)wz/2, the integral is at most wB∗ /2, and Sj > 0
gives the second inequality.

5.1    Successive slots at zero weight
Use any integral chart s0 , set D0 = ∂s0 , ℓ = max(0, −ν(D0 )), and denote evaluation by a star.
A word records successive orders. At zero weight an integral unimodular change of the two
coordinates leaves the lattice fixed.

Lemma 5.2. For 12 the sum at the upper slot before weighting is at least min(1, ν(s0 −sp0 ), 1−ℓ).
For 21 the upper pivot is at least min(1, pℓ). At two the weighted total of 22 is at least
min(0, (2 − 3ℓ)/2).

Proof. Abbreviate s0 to s. The first kernel imposes y1 = −⟨s⟩y2 + ξy. Put Y = φy, V = φy2 ,
a = ⟨s⟩ − ⟨s⟩p , b = φξ = b0 + ξ, b0 = ⟨p⟩ − ⟨p⟩p . Then ν(b∗ ) = 1 and the upper reading is
bY + (a + ξD0 )V . If α = ν(a∗ ) is finite, its first pivot is at least min(1, α), and the kernel forces
ν(V∗ ) ≥ (1 − α)+ . There bY + aV ∈ ξAinf , giving the next lower bound min(0, (1 − α)+ − ℓ).
For a∗ = 0 use Y∗ = 0. This proves the assertion for 12.
    For 21 the second lower kernel gives y∗ = −D0 y2,∗ and hence ν(y2,∗ ) ≥ ℓ. For integral X
subtract ⟨X∗ ⟩ and use ν(b∗ ) = 1 to see that ν((φX)∗ ) ≥ min(1, pν(X∗ )). Applying this to y2
gives the result.

                                                   10


For 22 at two the lower sum is at least −ℓ. If ℓ ≤ 1/2, the first upper pivot is at least 2ℓ and
D0 V∗ is integral. Otherwise write y2 = −⟨1/D0 ⟩y + ξz, giving V = −hY + bZ, h = ⟨1/D0 ⟩2 ,
Z = φz. Since b = b0 + ξ, the upper reading splits as
                                                                                    
                 bY + (a + ξD0 )V = b0 (Y + aZ) − ahY + ξ Y + aZ + D0 V .

Its evaluation is b∗ (Y∗ + a∗ Z∗ ) − a∗ h∗ Y∗ , with ν(b∗ ) = 1 and ν(h∗ ) = 2ℓ > 1. Hence the first
upper pivot is at least one, and on its kernel

                                      b∗ (Y∗ + a∗ Z∗ ) = a∗ h∗ Y∗ .

Now b0 = ⟨2⟩(1 − ⟨2⟩), and h = ⟨2⟩h′ where the quotient of brackets h′ = h/⟨2⟩ is integral, since
ν(h∗ ) = 2ℓ > 1 = ν(2). Thus b0 (Y + aZ) − ahY = ⟨2⟩E ′ with E ′ = (1 − ⟨2⟩)(Y + aZ) − ah′ Y .
The kernel condition reads 2E∗′ = 0, so E∗′ = 0 and E ′ = ξc with c ∈ Ainf . The upper reading is
therefore ξ(⟨2⟩c+Y +aZ +D0 V ), and its second layer is 2c∗ +(Y∗ +a∗ Z∗ +D0 V∗ ). Here ν(2c∗ ) ≥ 1.
By the kernel condition ν(Y∗ + a∗ Z∗ ) ≥ ν(h∗ ) − ν(b∗ ) = 2ℓ − 1, and D0 V∗ = −D0 h∗ Y∗ + D0 b∗ Z∗
has valuation at least min(ℓ, 1 − ℓ). So the second upper pivot is at least min(2ℓ − 1, 1 − ℓ).
Adding the lower sum −ℓ and half the two upper bounds 1 and min(2ℓ − 1, 1 − ℓ) gives
−ℓ + min(2ℓ, 2 − ℓ)/2 = min(0, (2 − 3ℓ)/2).

Proposition 5.3. If ℓ ≤ L, we may take the negative of the following costs as gains. A close
chart has ν(s0 ) ≥ 1/2.

                           p     L     chart cost
                          2     ≥1     close    D1 (L) = (L/2 − 29/72)/R
                          2     ≥1     any      D0 (L) = (L/2 − 3/8)/R
                          2     2/3    any      0
                          3      1     close    7/23
                          3     1/2    close    5/46
                          >3    ≥0     any      L/(2R)

Proof. At weight zero (6) permits any gv with Rgv ≤ min(Dv , 0). We bound Dv from below
word by word. A base frequency u ∈ [1, p) has slots z = pi u of order a(z), and       the word lists
these orders for i = 0, 1, 2, . . . while they are positive. The mass of a word is du/u2 over its
                                                                                   R

base interval, and slot i has weight p−i . The first pivot of the lowest slot is zero, since the row
is primitive and the lattice is A2inf . The second pivot of an order-two lowest slot is at least
min(0, ν(D0 )) ≥ −ℓ, by the reading y∗ + D0 y2,∗ found in the proof of Lemma 5.2. Upper slots
are bounded by Lemma 5.2, after discarding lower kernels where indicated, which only enlarges
the inputs. In a close chart ν(s0 − sp0 ) ≥ ν(s0 ) ≥ 1/2. The slot-by-slot table at two, for a close
chart, is

  word       u      mass i = 1, weight 1/2 i = 2, weight 1/4                weighted total ≥
   121 [1, 9/8) 1/9          min( 21 , 1 − ℓ)        min(1, 2ℓ)       1      1             1
                                                                      2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ)
   12 [9/8, 4/3) 5/36        min( 21 , 1 − ℓ)                                 1       1
                                                                              2 min( 2 , 1 − ℓ)
   22  [4/3, 2) 1/4         see Lemma 5.2                                  min(0, (2 − 3ℓ)/2)

The lowest slot contributes zero to the first two words and is included in the total min(0, (2−3ℓ)/2)
for 22. The slot i = 1 entries are the upper sums for the word 12 on slots 0, 1. The entry at
i = 2 for 121 is the upper pivot of the word 21 on slots 1, 2. Here imposing the first kernel only
restricts the inputs to the last two slots. For L ≥ 1 and ℓ ≤ L the rows give at least
              1      1            1             1−L  1            1      1           1−L
              2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ) ≥ 2 + 4 ,          2 min( 2 , 1 − ℓ) ≥ 2 ,


                                                   11


and min(0, (2 − 3ℓ)/2) ≥ (2 − 3L)/2. For ℓ ≤ 1/2 the middle slot alone supplies 1/4 in the first.
It is essential to use the actual loss in the last slot. Multiplying by the masses, the weighted
total over the three words is at least
                1 1−L  1         5
                                    · 1−L  1 2−3L
                                                  = 1−L  1   2−3L
                                                                  = − L2 − 29
                                                                                         
                9  2 + 4       + 36    2 + 4 · 2     8 + 36 + 8            72 .

Without closeness only ν(s0 −s20 ) ≥ 0 is known. The slot i = 1 entries become min(0, 1−ℓ) ≥ 1−L
and the slot i = 2 entry is only used as ≥ 0, so the term 1/36 is omitted and the total is
−(L/2 − 3/8). For L = 2/3 each row is at least zero, since 1 − ℓ > 0 and 2 − 3ℓ ≥ 0.
   At three the slot-by-slot table, again for a close chart, is

          word       u         mass i = 0, weight 1 i = 1, weight 1/3 weighted total ≥
           12     [1, 4/3) 1/4             0           min( 21 , 1 − ℓ)      1      1
                                                                             3 min( 2 , 1 − ℓ)
           21    [4/3, 3/2) 1/12         0, −ℓ          min(1, 3ℓ)          −ℓ + 31 min(1, 3ℓ)
           2      [3/2, 3) 1/3           0, −ℓ                                       −ℓ

For the ternary word 21, if 3ℓ ≤ 1 the upper pivot min(1, 3ℓ)/3 = ℓ exactly restores the lower
loss and the total is zero. If 3ℓ > 1 the total is 1/3 − ℓ. Hence the word 21 gives min(0, 1 − 3ℓ)/3,
and with its mass 1/12 the contribution min(0, 1 − 3ℓ)/36 ≥ min(0, 1 − 3L)/36. Adding the
other two words gives
                                                         
                                                         0 − 1 − 1 = − 7 ,            L = 1,
          1       1             1                  L        18   3     18
          12 min( 2 , 1 − L) + 36 min(0, 1 − 3L) − 3 =  1    1    1     5
                                                        24 − 72 − 6 = − 36 ,           L = 1/2.

For larger primes the words are 1, 2, 1 on [1, 4/3), [4/3, 4), [4, 9/2), and only the double interval,
of mass 1/2, costs at most L. Divide by R = 23/18 in each case. This gives 7/23, 5/46, D1 (L),
D0 (L) and L/(2R).


6    Calibration across orders
When 4/3 ≤ d0 /w ≤ (2c0 − d0 )/w ≤ 4, the outer intervals in Lemma 5.1 contribute w log(4/3)/2
and c0 /36 − w log(9/8)/2. Integrating the three middle pieces gives

                                                                          d20 (2c0 − d0 )2
                RIj = w( 21 log X0 − Sj ) + 2w − 17c0 /36,       X0 =                      .      (12)
                                                                                24w4
The derivative of the right side in w is 12 log X0 − Sj . The rational tests use P = 108 . For sixth
column g, the last column certifies the strict interval

                                   m∗ < 1016 (Ij − g/P ) < m∗ + 1.


                                                 12


c0   d0 j 1000w ⌊P log X0 ⌋               P Ij >             m∗
                  1   1 0         436     14239831       31262342      39504977
                  1   1 1         331    124449378       14878602      29518394
                  3   2 0        1233     14302835       82082528     108988088
                  3   2 1        1000     98082925       35414709     123069362
                  5   4 0        2135     14418724      149420226     171819698
                  5   4 1        1622    124341400       69156625     128599184
                  6   5 0        2578     14458667      181849129     274215337
                  6   5 1        1959    124290573       84921635     184341043
                  7   6 0        3020     14332086      213938527     243958935
                  7   6 1        2294    124316011      100428661     170595545
                  8   7 0        3460     14314126      245818291     969583446
                  8   7 1        2628    124332321      115776409     299026930
                7/2 5/2 0        1462     14346098       99465213     109475048
                9/2 7/2 1        1453    124244675       61121364     146215639
                  2   1 0         750     16989903       44200000 4300653845292
                  2   1 1         750     16989903       12001123     115362796
                5/2     1 0      1000                    45500000 8487828315462
                5/2     1 1       500                    19000000 5538694537921
For the last two rows the double interval uses respectively 1 and min(z/2, 1). The values of
RIj are
              1            1          1                   3            1
              2 log(4/3) + 2 + 5/72 − 2 log(9/8) − S0 ,   4 log(3/2) + 4 − S1 /2.
Verification of all these strict inequalities is described in Section 8. For the last column the
rational verifier uses 25 terms of the same logarithmic series, bounding the tail starting at power
51 and integrating each affine piece separately.
    Set T = .11535 in the estimates below, and define
                            
                            
                            
                            3030790    k = 5,
                            
                            2517312    k = 6,
                            
                dk = P −1                             Gk = T − dk /k,   r = 12/n.             (13)
                            
                            
                            2153207    k = 7,
                            
                             1881325    k ≥ 8,
                            
                            

Lemma 6.1. On a quarter of the marks of each type, raising both depth bounds by u ≥ 0
permits an additional mean gain at least uT . At depths (m, m − 1), m ≥ k, two such quarters
give at least mGk . On two halves the conclusions double.
Proof. A minimum of linear functions is superadditive in the depths and the weight together.
Add u times the first two tests, including their weights. Their lower bounds sum to more than
4T . At j = min(k, 8) the pair with depths (j, j − 1) has sum at least 4(jT − dk ). Increasing the
depths gives mT − dk ≥ mGk . For other starting tests a zero weight in this argument means
Lemma 5.1 with gain −(−d0 )+ /(2R), so the addition always uses isolated slots.

Margins. Several constants are tuned close to their limits, which is why every tabulated
gain is checked by rational interval arithmetic. The margins of the eighteen calibration rows,
measured as Ij minus the tabulated lower bound, split into two groups. The fifteen tuned rows,
namely all rows except (2, 1, 0), (5/2, 1, 0) and (5/2, 1, 1), hold with margins between 0.29 and
9.70 units of 10−8 . The extremes in those units are approximately 0.2951839440 at (1, 1, 1) and
9.6958344678 at (8, 7, 0). The other three rows use .442, .455, .19, respectively. Their margins
in ordinary units are approximately 0.000430065385, 0.000848782832, 0.000553869454. The
fee estimate Φ < −.33454 has margin about 7.48554 · 10−6 . The dyadic bound in Proposition

                                                 13


7.3 uses 2(T + d5 − d6 ) = .24096956 < .241. The numerical tests of this section have rational
certificates. The decimals describing their margins are for comparison.


7     The local budget
For a fixed place of the splitting field write

                                     λv = rGk ν(A) − gv + δv .

At most one of A, B, C is divisible, and its valuation m is at least k/e, where e is the absolute
ramification index in K. Put m = 0 when all are units locally. Write U0 for the integral choice
of U, 1/U . Away from three the matrix of L is unramified with unit determinant. Division by a
unit coordinate transports a nonpositive lower bound on ν(∂U0 ) to a chart.

7.1   Primes greater than three
Proposition 7.1. At p > 3 we can take λv ≤ 0 except at p | D (thus p = 5, 13, 17), where 9/46
suffices on either fibre.

Proof. All extractions are tame here. With three local units the extractions are unramified over
the base, since on X also 1 − T04 = A/C is a unit. Equation (11) and Proposition 5.3 charge
zero or 1/(4R) = 9/46. If B or C is divisible on X, take V = T0 or 1/T0 of depth m/4. Then
U 3 = ±i(1 + V )/(1 − V ) is a unit, and the loss on the coefficient is at most (1 − m/4)+ . On Y
use (1 − m/6)+ . These give the same allowances.
    Suppose A is divisible. On X the four roots are at depth m from 1, −1, −i, i, respectively.
Over the first two, U0 has depth m/3, costing at most (1 − m/3)+ /(2R) before averaging. Over
the last two the cubic right sides are at depth m from 1, −1, respectively, so one quarter of
each flag type has depths (m, m − 1). On Y all roots have depth m from the respective flags.
Lemma 6.1 pays the target when e = 1. When e = 2 on X, start at m = 2 with the (2, 1) tests
and increment to m ≥ 5/2. The loss is at most

                         2T − (.442 + .12001123)/4 + 1/(24R) < 9/46.

On Y start at three to get 6T − (.82082528 + .35414709)/2 < 9/46.

7.2   The ternary prime
Proposition 7.2. At three take λv ≤ L3 with L3 = 7/23 for D = 60 and 5/46 otherwise.

Proof. Here the base has tame index two when 3 | D and index one otherwise. When U0 does
not reduce to one, divide the second coordinate by the first and subtract one. This chart is
close since both cubic roots of unity reduce to one. The derivative in U0 is ±ρ/(1 − U0 )2 , and
the two roots of unity have coefficient valuations at least −1/2. Thus the chart coefficient has
valuation at least min(−1/2, 1/2 + ν(∂U0 )). Proposition 5.3 requires only ν(∂U0 ) ≥ −3/2 for
the ramified base or −1 otherwise.
     For three local units on X, the cubic right side cannot reduce to one since that would require
T0 ≡ −i. The fourth root is unramified over the base. On Y the exclusion follows from A/C
being a unit. Differentiating a cubic or sixth power at a unit loses at most one beyond the
base loss. If B or C is divisible on X, the cubic right side reduces to ±i. With V as above use
ν(∂V ) ≥ m/4 − 1, where m ≥ 5/2 or 5, respectively. On Y , logarithmic differentiation gives
ν(∂U0 ) ≥ m/6 − 2, where m ≥ 3 or 6. All these bounds suffice.
     Let A be divisible. On the half of X over T0 ≡ ±1, the cube of U0 has depth m in a tame
field. Thus ν(∂U0 ) ≥ m/3 − 2, again sufficient. On the two remaining quarters and both halves

                                                 14


of Y we have (ηU )3 = 1 + q1 , η = (−1)j , ν(q1 ) = m, with right side in a tame field. On Y this
follows by lifting the two simple square roots of 1 − A/C. The substitution x = (ηU − 1)/ρ gives

                                     x3 − ρx2 − x = q1 /ρ3 .

Indeed (1 + ρx)3 = 1 + 3ρx + 3ρ2 x2 + ρ3 x3 , and 3 = −ρ2 turns this into 1 + ρ3 (x3 − ρx2 − x).
Modulo ρ the left side is x(x−1)(x+1), with three simple roots in F3 , and ν(q1 /ρ3 ) = m−3/2 > 0
since ν(ρ) = 1/2 and m ≥ 5/2. Lift the simple root reducing to zero by Hensel’s lemma. As
the derivative there is −1, a unit, the lifted root has depth exactly ν(x) = ν(q1 /ρ3 ) = m − 3/2,
and it lies in the tame field generated by ρ and q1 . The roots reducing to ±1 correspond to the
rotations ω ±1 ηU of the same cube root, so rotating by the cube roots of unity accounts for the
other roots in the same tame extension. Now ηU − 1 = ρx has valuation 1/2 + (m − 3/2) = m − 1.
Choose the flag parameter τ with τ 3 = η = (−1)j and τ ≡ U , so that ν(U − τ ) = m − 1 for
each of the three rotated roots. The ingredients of (4) are

           ν(U − τ ) = m − 1,    min(0, ν(U )) = 0,       ν(ρ) = 12 ,   e(U ) = e(τ ) = 1−j
                                                                                         2 ,

since 1 − U has valuation at least 1/2 when η = 1 and is a unit when η = −1. Hence the contact
is c0 = m − 1 + 1/2 − (1 − j) = m − 3/2 + j. The chart is U − τ = ηω i ρx up to unit factors
from the tame field, so (11) gives ν(∂ log s0 ) ≥ −1 and d0 = c0 − 1. In summary

                   c0 = m − 3/2 + j,           d0 = c0 − 1,     e(U ) = (1 − j)/2.

At index two start at m = 5/2 with (1, 0) at weight zero and (2, 1) at weight .750 for type
one. At index one start at five with the tests at 7/2, 9/2. Increment by Lemma 6.1. For
J = (.99465213 + .61121364)/4 the resulting upper bounds are

                                       X                                   Y
              e = 2 5T /2 + 7/46 − 1/8 − .12001123/4 5T − 1/4 − .12001123/2
              e=1         5T + 5/92 − 1/8 − J           10T − 1/4 − 2J.

Here 1/8 and 1/4 come from the mean correction. For example the type-zero quarter of X has
e(U ) = 1/2, and its two other quarters over T0 ≡ ±1 can each cost the full chart allowance.
The latter charges together give 7/46 or 5/92 in the first column. All four entries are below
their respective allowances.

7.3   The dyadic prime
For integral x and nonzero y in the base or an unramified extension use ν(∂x) ≥ −J, ν(∂ log y) ≥
−L, where
                                             2∤D 2|D
                                           J        0    3/2
                                           L        1      2
                                 √         √
For 40 and 104 the uniformizers
                              √ 10, 26 have Eisenstein polynomial       X 2 − c, of derivative
valuation 3/2. For 60 take 1 + 15, with Eisenstein polynomial X 2 − 2X − 14 and derivative
valuation one. Thus J = 3/2 is a common upper bound by the polynomial rule. Expanding
an integer in the basis of one and the uniformizer over the unramified part preserves this
bound since the additive bracket error is integral. Removing a power of the uniformizer gives
L ≤ J + 1/2 = 2. We charge this common amount also at 60. Independently ν(∂i) ≥ −1.


                                                   15


Logarithmic factoring in Ainf . The dyadic depths below are read off by factoring brackets
out of algebraic lifts. For nonzero z in the base or an unramified extension, the lift satisfies

                          zb ≡ ⟨z⟩ + ξ∂z = ⟨z⟩ 1 + ξ⟨z⟩−1 ∂z       (mod ξ 2 ),
                                                               


so after factoring out the bracket ⟨z⟩ the coefficient of ξ evaluates to ∂ log z, of valuation at least
−L. For a product s of such factors and of integral units, the product rule gives ∂ log s as the
sum of the logarithmic derivatives of the factors up to integral terms. Hence ν(∂ log s) ≥ −L
whenever each factor satisfies this bound, and a chart s0 of exact valuation c0 obtained in this
way has ν(∂s0 ) = c0 + ν(∂ log s0 ) ≥ c0 − L. This is the meaning of factoring logarithmically
below. It gives d0 = c0 − L.

Proposition 7.3. The bounds on λv at two are

                                        L2 2 ∤ D        2|D
                                        X     7/92 113/184
                                        Y     .241      6T

Proof. The fibre X when A is a unit. With the integral choice V of T0 , 1/T0 , both 1 ± V
are units, even if m = 0 since T04 does not then reduce to one. Thus b2 = 0. Here V 4 = y
with y ∈ {−B/C, −C/B} integral of valuation m. For logarithmic loss L′ on y we have
ν(∂y) = m + ν(∂ log y) ≥ m − L′ . Choose the bracket of y as the fourth power of the bracket of
V . Then ∂y = 4V 3 ∂V exactly with these choices. With ν(4) = 2 and ν(V 3 ) = 3m/4 this gives

                          ν(∂V ) ≥ m − L′ − 2 − 3m/4 = m/4 − 2 − L′ .

Next U 3 = ±i (1 + V )/(1 − V ), and the quotient rule gives

                                                 1+V      2 ∂V
                                 ∂(U 3 ) = ±∂i       ±i           ,
                                                 1−V    (1 − V )2

again up to an integral error. The denominator is a unit, so the derivative of the quotient
recovers the factor two, and ν(∂(U 3 )) ≥ min(−1, m/4 − 1 − L′ ) by ν(∂i) ≥ −1. As U is a unit
and ν(3) = 0, ∂U = ∂(U 3 )/(3U 2 ) obeys the same bound. The cubic right side differs from one
by valuation at least 1/2. Indeed (1 + V )/(1 − V ) = 1 + 2V /(1 − V ) with ν(2V /(1 − V )) ≥ 1, and
±i = 1−(1∓i) with ν(1∓i) = 1/2. In U 3 −1 = (U −1)(U −ω)(U −ω 2 ) the differences of distinct
cube roots of unity are units at two, so exactly one factor U − τ has valuation at least 1/2. Thus
simple cubing places U in a close chart at a cube root of unity, with ℓ ≤ max(1, 1 + L′ − m/4).
Use D1 (max(1, 1 + L′ − m/4)). Take L′ = J at zero and L′ = L otherwise. Three local units
are impossible over F2 , so in the ramified case m ≥ 5/2. For odd D, either m = 0 and J = 0 or
m ≥ 5 and L = 1. Thus the arguments are bounded by 1, 19/8 in column order, giving the first
row.
    The fibre X when ν(A) = 5/2. This requires a ramified base. Set

    T02 = 1 + 2z,   z 2 + z = −A/(4C),      W = 2/(T0 − 1),        W 2 = D′ (1 + W ),      D′ = 2/z.

The two z’s lie in unramified extensions by simple reduction. Their depths s′ are zero and 1/2.
The last quadratic forces

               ν(W ) = (1 − s′ )/2,      ν(2W − D′ ) = 1 − s′ ,        b2 = (1 + s′ )/2.

Since ν(∂D′ ) ≥ 1 − s′ − L, the polynomial rule gives

                    (2W − D′ )∂W − (1 + W )∂D′ ∈ OC2 ,             ν(∂W ) ≥ −L.

                                                  16


Here 1 − s′ − L < 0, so the integral error survives division by 2W − D′ within the stated bound.
Now U 3 = −i(1 + W ) and simple cubing of units preserves this coefficient bound. Every mark
has b2 /3 ≥ 1/6. The loss is at most 5T /2 + D0 (2) − 1/6 < 113/184.
   The fibre X when m = ν(A) ≥ 3. Construct a fourth root t0 = 1 + 2z by lifting

                                 z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).

The derivative reduces to one. At m = 3 the two reduced roots avoid zero and one. For m > 3
lift zero. Thus in an unramified extension ν(z) = m − 3 and 1 + z is a unit. Over T0 = ±t0 ,
b2 = 1, ν(U0 ) = (m − 3)/3. Factoring the cubic right side gives ν(∂ log U0 ) ≥ −L. This half
costs at most D0 (L) per mark in a ramified base, and zero otherwise since m ≥ 5 then gives
loss at most 2/3.
     For T0 = ηit0 , η = ±1, we have b2 = 1/2 and

                                                   i(1 + z) − ηz
                                   U 3 + η = −2z                 .
                                                   1 + 2z(1 + z)
Both entries of the fraction are units, with coefficient loss at most L. The factor −2z has
logarithmic loss at most L. Choose τ 3 = −η reducing to U . The two other factors of
U 3 + η = (U − τ )(U − ωτ )(U − ω 2 τ ) are units with loss at most L by simple cubing, since 1 − ω
is a unit at two. Hence ν(U − τ ) = ν(2z) = 1 + (m − 3) = m − 2. The flag chart is U − τ times
an unramified unit divided by a unit linear expression in U . At two ν(ρ) = 0 and e = 0 in (4),
so c0 = m − 2. Factoring out ⟨2z⟩ as above, every factor has logarithmic loss at most L, so
d0 = m − 2 − L. The average correction is 1/4. For unramified base start at five with (3, 2),
giving 5T − 1/4 − (.82082528 + .35414709)/4 < 7/92. In the other cases start at three with
isolated zero weights on both quarters. The bound is

                             3T − 1/4 + D0 (L)/2 + (L − 1)/(4R).

In each case Lemma 6.1 pays for the increments.
    The fibre Y . There is no dyadic correction. When A is a unit and m = 0, all three terms
are units and y = −B/C is a unit of the base with ν(∂y) ≥ −J. Differentiating the sixth power
equation U 6 = y gives

                 6U 5 ∂U = ∂y,       ν(∂U ) ≥ ν(∂y) − ν(6) − 5ν(U ) ≥ −J − 1,

up to an integral error, since U is a unit and ν(6) = 1. So loss 1 + J suffices. For m > 0, use
compatible power brackets again and write U06 = y with ν(y) = m and ν(∂y) ≥ m − L. Then
ν(∂U0 ) ≥ m − L − 1 − 5m/6 = m/6 − 1 − L, a coefficient loss at most 1 + L − m/6. Use D0
with arguments 1, 5/2, since D0 (5/2) = 63/92 < 6T , again excluding three units over F2 .
    For m = ν(A) > 0 we have m ≥ 3. Write U 3 = η(1 + 2z) with z + z 2 = −A/(4C), lifting
the root reducing to zero of depth m − 2. For each of the two signs choose the unique τ 3 = η
with τ ≡ U in the residue field. In the factorization of U 3 − η = 2ηz, the two factors away
from U − τ are units. They have logarithmic loss at most L by the polynomial rule for the
simple cube, since 1 + 2z is a unit in an unramified extension of the base. Dividing by these
factors and passing to the flag chart gives two halves with c0 = m − 1, d0 = m − 1 − L. In an
unramified base m ≥ k. Calibration at order k − 1 gives

                   2mGk − 2((m − 1)T − dk−1 ) ≤ 2(T + dk−1 − dk ) < .241.

When 2 | D, take m = 3 as the starting point. The depth pair is (2, 0) with L = 2, so the
isolated slot estimate with zero weight costs zero on both halves. Lemma 6.1 gives gain at least
2(m − 3)T in the mean. Since Gk < T , the loss is at most 6T throughout. In particular we
need no improvement in the logarithmic derivative at integral depths.

                                                17


8    Strict comparisons and their arithmetic
Proof of Theorem 1.2. Put Up = (1 + ⌊P log p⌋)/P with P = 108 , and put PD = {p > 3 :
p prime, p | D}. Define
                                                                                    X
                                                                   9
                    BD (k) = Fn − .33454 + L2 U2 + (1/4 + L3 )U3 + 46                      Up ,
                                                                                    p∈PD
                                                                                                  (14)
                             BD (k) + rGk s     BD (k) + rs/12
                    HD (k) =                =s+                .
                             r(Gk − 1/12)       r(Gk − 1/12)

In discriminant order PD is {5}, {5}, {5, 13}, {5, 17}, {13}. At 60 both the ramified dyadic and
the larger ternary charge occur. At 65 and 85 the two odd logs are rounded separately. Average
Proposition 4.1 over the marks, use Lemma 3.1 and move the mean corrections to the left. At
each place the resulting mean gain is rGk ν(A) − λv . All choices are trivial at good places away
from ABC. Propositions 7.1, 7.2 and 7.3 and (3) give

                                     rGk (H − s) < H/n + BD (k).

In particular a split prime is charged only once, since its two weights are halves. The identity
1/n = r/12 gives the result above the thresholds.
    The denominator is positive from five. For k ≥ 6 the base budget is constant and positive,
and the positive debts decrease weakly. Thus Gk increases strictly, and HD (k) decreases strictly.
Its limit at Gk = T exceeds thirteen in each row, and HD (5) exceeds both thirty and HD (6).
This covers the small heights.
    Here are details for checking the numerical comparisons. Reduce logarithms by powers of
two to 1 ≤ x ≤ 2. Integration of the geometric series at y = (x − 1)/(x + 1) gives
                                                12
                                                X  y 2j+1             2y 27
                                0 ≤ log x − 2                  ≤                .
                                                j=0
                                                      2j + 1       27(1 − y 2 )

For 2, 3, 4, 5, 7, 11, 13, 17, 19, 23 the floors at scale P are

             69314718, 109861228, 138629436, 160943791, 194591014, 239789527,
                          256494935, 283321334, 294443897, 313549421.

For 4/3, 9/8, 3/2 they are 28768207, 11778303, 40546510. Use lower endpoints for positive log
coefficients and upper endpoints for negative coefficients when lower bounding a gain. The Lean
calculation rounds each series term down at scale 1013 , allowing thirteen units plus one for the
tail. Every upper logarithm on this grid is the certified floor plus one. The upper values of
s, F12 , F6 , B∗ /2 used here come from the same rule after division by the indicated factors and
rescaling to five, three, four and three decimal places, respectively. The independent integration
in Python cuts the intervals of Lemma 5.1 at every intersection and uses a log(v/u)+b(1/u−1/v)
for an active numerator az + b on [u, v].
    For the spectral constant use γ > 100   j=1 1/j − log 100 − 1/200. Indeed the corresponding
                                          P

sequence of lower bounds increases to γ by the strict trapezoid inequality for 1/x. Machin’s
identity follows from the addition law for tangents with angles in the first quadrant. Using
eight and five terms respectively of the alternating series for 16 arctan(1/5) − 4 arctan(1/239)
gives π > 3.1415926. Consequently Γ > 2.41508, which in Section 4 yields the asserted strict
fee estimate.
    Substitution into (14) now gives the grid certificates

                 h − 10−5 ≤ HD (k) < h < b · .69314718,                 (b − 1)U2 ≤ HD (k)        (15)


                                                      18


for all 20 entries. The exact rational values are in verify/results.txt. To recover the integer
calculation, set Q = 460000, a = 300000P QBD (k)+r·48122·25000000Q and d = rQ(9605000k−
3P dk ). Then 105 HD (k) = (ak + 48122d)/d. The program constructs 105 h = ⌊105 HD (k)⌋ + 1
and b = ⌊HD (k)/U2 ⌋ + 1, then checks (15). In particular the inequalities at five and six show
that the first covered order is exactly six in each field.
    Finally let q be the least prime ideal norm. Its values in discriminant order are 2, 2, 2, 3, 2.
A nonunit has absolute norm at least q k , so 2H ≥ k log q. With l2 = .69314718, l3 = 1.09861228
and l4 = 1.38629436 we obtain

                2HD (N + 1) < (N + 1)lq ,        (j − 1)HD (j) < C    (5 ≤ j ≤ N ).

These are integer cross-products using the preceding formula. Monotonicity excludes every
order beyond N , proving the reciprocal assertion independently of enumeration. The integer N
comes from seven bisections between 8 and 128. In fact N passes the test N lq ≤ 2HD (N ), and
C = 1 + ⌊(N − 1)HD (N )⌋ suffices for the entire finite list.


9    Units and the exponent sieve
Proposition 9.1. No all-unit triple exists in any of the five rings.

Proof. After common unit scaling, the first magnitudes are 1, εi , εj with 0 ≤ i ≤ j. If j > i, then
εj > 2εi , contrary to the triangle inequality. If j = i > 0, the second magnitudes are 1, ε−i , ε−i
with 2ε−i < 1, again impossible. Three signs of magnitude one cannot sum to zero.

    For two unit terms divide by one and interchange them if necessary to get

                         (1, ηεj , −1 − ηεj ),    j ≥ 0,     η ∈ {1, −1},                      (16)

omitting a zero term. Since M 2 ≥ εj , the strict                        j    2b
                                                √ bound at five implies ε < 2 . Define−12j∗
    j
by ε ∗ −1     2b    j
          < 2 ≤ ε ∗ . To compute it, enclose D between consecutive multiples of 10
by squaring. At both resulting endpoints for ε the series of Section 8 gives the same floor
f = ⌊P log ε⌋. Form
                                         2b⌊P log 2⌋
                                                    
                                 j∗ =                  + 1.
                                            f +1
We check 2b(⌊P log 2⌋ + 1) < j∗ f and independently test both power inequalities in the ordered
quadratic field.
                     D j∗ (j, η, |N(1 + ηεj )|) surviving the norm test
                      40    52    ∅
                      60    54    (2, +, 64)
                      65    38    (2, −, 256)
                      85    49    ∅
                      104   48    ∅
    Here is the finite test and the reason it is exhaustive. By the ideal norm formula, every
prime exponent in the positive integer norm must be at least five when positive. Remove trial
prime powers in increasing order and reject a positive order below five. When the remaining
integer n > 1 satisfies n < p10 at the next prime p, two prime factors with orders at least five
are impossible. A surviving integer must be an exact power with exponent from five to nine.
Test by integer bisection. The Python version tries even the larger exponents up to ⌊log2 n⌋,
which is harmless for a necessary test. All tests finish within 12000 integer trials. For a second
computation use u = Nε, a = Tr ε,

         L0 = 2,    L1 = a,      Lj+2 = aLj+1 − uLj ,      |N(1 + ηεj )| = |1 + uj + ηLj |.

                                                 19


The kernel proves by induction that the sieve using this recurrence agrees with direct signed
norms of coordinate powers for every cutoff. It tests successive integers starting at two. After all
smaller prime factors are removed the first divisor encountered is prime. It rejects a remaining
nonpower only on exhibiting consecutive bounding powers for every exponent from five to nine.
A failure to find bounds would retain the candidate. The stripping limit of 160 divisions exceeds
every possible order because (1 + εj )(1 + ε−j ) < 2159 + 3. The starting upper bound 232 for
bisection has fifth power above this range. The residual test is conservative. Exhaustion of its
trial budget retains a candidate, so the computation needs no prime distribution estimate.
    For completeness the largest tested εj∗ −1 in each row is below 2159 , as can be checked by the
same sign test. At 60, 1 + ε2 = 8ε. At 65, 1 − ε2 = −16ε. Only the first is five-full. This proves
the claimed two-unit classification over the indicated finite exponent ranges unconditionally,
and over all exponents under (S) at order five.
    The smaller orders are worth recording. For 0 ≤ j ≤ 24 the complete list with minimum
positive order at least two is as follows. A row qualifies for k precisely when all displayed orders
are at least k.
                                D        j η 1 + ηεj positive orders
                           40, 60, 104   0   +   2                2
                               60        2   +   8ε               6
                               65        2   −   −16ε            4, 4
                               85        1   +   5+θ              2
                               85        1   −   −3 − θ           2
                               85        2   −   −9ε             2, 2
At 85 the plus entry for j = 1 is −ε(4 − θ). These identities and the ideal squares certify
the positive rows. For the exhaustion, factor the absolute norm and the coordinate content
g = gcd(a, b). At a rational prime let e be the order in the norm and f the order in g. At
ramification the order is e, at inertia e/2, and at splitting the orders are f, e − f , omitting zeros.
This follows by extracting the largest rational prime power dividing the element. In general
this is an exact criterion for every j, k in (16). No bound on all possible exponents at orders
two through four is asserted.


10     The unconditional search
                                                                         2/5
We prove the finite part of Theorem 1.1. Set B0 = 241 and L = ⌊B0 ⌋. Every coordinate has
absolute norm at most B02 . Thus every prime ideal in a five-full term has norm at most L. The
binary is compiled with signed overflow traps and assertions enabled.

10.1    Two states and a strip
A node for I stores the norm n, the class bit a, and a generator x of IQa . Choose its sign and
unit so that
                              σ1 x > 0,     1 ≤ σ1 x/|σ2 x| < ε2 .
This choice exists uniquely since multiplying by ε multiplies the ratio by ε2 , even for negative
unit norm. √One tests the lower inequality at x and its failure at x/ε. Ordering uses the sign of
2a + tb + b D for a coordinate pair (a, b), squaring only in the case of opposing signs.
    To obtain prime nodes, sieve rational primes through L. The inert node is (p) of norm p√2 if in

range. For degree one scan integers in the strip of norm magnitude at most qL. If√R = ⌈17 qL⌉,
both magnitudes are at most R. In the strip b ≥ 0, 2a + tb ≥ 0 and b ≤ 2R/ D < R/3, so
−b ≤ a ≤ 2R suffices. If the element lies in Q, remove a factor q from its absolute norm and
assign bit one. Otherwise assign zero. Keep prime residual norms p. This does not discard a
principal prime since such a prime cannot contain Q as a factor. The residual ideal is determined


                                                  20


by the root −a/b mod p if p ∤ b. In the other case the generator is divisible by p, so p = q and
the residual prime is Q̄. We verify the root equation, distinctness and the expected number of
roots using the splitting symbol at every prime.
    From the root node (1, 0, 1), append powers of primes in strictly increasing index order.
Take every exponent from five until the norm bound fails. For each single multiplication by
a prime node with bit b and generator y, the new bit is a + b mod 2. Multiply x by y, divide
by γ if a = b = 1, then reduce into the strip. This maintains the invariant because Q2 = (γ).
Division uses the conjugate over the signed norm with exact remainder checks. In particular
every odd node is extended. Unique factorization of ideals proves exhaustiveness without using
any prime element assumption.
    From each even node retain the unique positive first embedding in [B0 , εB0 ), called the
anchor. It has second magnitude at most B0 . The strip already gives first magnitude below εB0 ,
so only upward steps are needed. A second program uses the genus bit and rational splitting
symbols to expand the Euler factors. It compares all node counts and the entire histogram
of even norms, checking uniqueness and range of every anchor. The histogram ensures that
all positive rational norm orders are at least five. At unramified primes we also require each
positive content order to be at least five. Together these checks suffice by the order formula of
Section 9.

10.2    Branches and the two real places
Process prime ideals through norm nineteen in order of norm and residue root. A branch for
p handles triples with some term in p and none in earlier primes. By primitivity exactly one
term lies in p. Use it up to sign as the target and remove all anchors in p before continuing. A
norm-two prime is compulsory since three nonzero residues cannot sum to zero. Thus only the
first branch is needed except at 85. Include a final unrestricted branch there for triples missing
all small primes.

Lemma 10.1. Take an anchor x from one of the two remaining terms and a signed associate
y from the other. It suffices to search

            |σ1 y| < εB0 ,   |σ2 y| ≤ B0 ,   |σ1 (x + y)| ≤ 2εB0 ,   |σ2 (x + y)| ≤ B0 .

In a prime branch require x + y ∈ p5 . In the unrestricted branch it suffices to take σ1 y < 0.

Proof. Choose the larger first magnitude of the two terms outside p and multiply the triple by
the unit making that term the anchor. Then M1 ≥ B0 , hence M2 ≤ B0 . The bounds follow
from the triangle inequality and fullness. In the unrestricted branch choose the first-place leader
of all three as the anchor. Both others have negative first embedding.

    From each anchor list decreasing first magnitudes by powers of ε−1 until the increasing
second magnitude exceeds B0 . For a target, one upward step is needed exactly when σ1 x ≤ 2B0 .
Then σ1 (εx) ≤ 2εB0 , while two steps always exceed this bound since ε > 2. Restore both signs
as specified in Lemma 10.1. In particular the lower end of this exponent interval is determined by
the other embedding. An individual norm cutoff without the second test would leave infinitely
many associates.

10.3    Residues, exact lookup and primitivity
At a split root r lift r2 − tr − c = 0 one digit at a time to modulus pk by simple reduction. The
key of (a, b) is a + rb mod pk , since the evaluation kernel is pk . Indeed the map is onto and
sends p into the multiples of p, so containment and index give equality. At ramification use
b mod p⌊k/2⌋ together with a + rb mod p⌈k/2⌉ , by p2 = (p). At inertia reduce both coordinates


                                                21


modulo pk . Within each branch pair equal keys for x, −y. All targets are tested with both signs.
The unrestricted branch has one residue bucket.
   To locate targets use the additive key

            K(a, b) = 9e3779b97f4a7c1516 a + d6e8feb86659fd9316 b (mod 264 ).

The code partitions items into residue buckets by exchanging the current item with the first free
position of its own bucket. Each placement extends that bucket’s filled prefix by one and leaves
all other filled prefixes intact. Thus every item is placed once. For fewer than 2000 anchors in a
branch use direct lookup. Otherwise two bit arrays record projections of the target keys. The
first retains the top 29 bits and the second retains the top nine and bits 9 through 28 numbered
from zero at the bottom. A missing bit rejects a pair. With at most 1024 buckets and over
2000 anchors the filtered loops group first by the sum of the top nine bits modulo 512, using all
512 possible first pages and the corresponding second pages. This merely orders the loops. The
bit tests use the full key sum including any carry. Survivors are compared to targets with the
same leading twenty bits, then by full key and finally both coordinates. Hash collisions cannot
create or erase an equality.
     For x = (a, b), y = (u, v) impose the exact test

                           gcd(Nx, Ny, av − bu, a(u + tv) − cbv) = 1.                         (17)

The columns x, θx, y, θy generate the lattice (x) + (y). Its index is the gcd of the six maximal
minors by integer diagonalization. If the last two expressions in (17) are J, K ′ , the other mixed
minors are tJ − K ′ , −cJ. This proves the test and, by the sum equation, pairwise coprimality.
It correctly handles primes that split between different terms.

10.4    Integer limits and results
Put B0 = 2s , s ≤ 42. For any product before cancellation both magnitudes are at most 3ε2 B0 ,
by the two strip bounds and the guarded norm test. The cancellation numerator multiplies this
by at most ten, since both magnitudes of γ̄ are below ten. After division, both magnitudes are
below 8000B0 . During reduction the shrinking side decreases and the increasing side cannot
overshoot the balance point by more than ε. Testing the√lower edge at x/ε when the first
magnitude dominates uses a second magnitude at most 17 3B0 . On the associate walks the
first rejected downward step has second magnitude at most 17B0 . The target upward step has
first magnitude at most 34B0 . In
                                √ all cases even coordinate differences have absolute coordinates
         58
below 2 , from b = (x1 − x2 )/ D and 2a = x1 + x2 − tb. Thus the signed 64-bit coordinates
and signed 128-bit intermediate products, norms and sign tests suffice. In the initial strip scan
the coordinates are below 216 . The largest residue modulus is at most 195 . Starting at second
magnitude at least 1/(17B0 ) and growing by a factor above two gives fewer than 96 downward
values per anchor. With fewer than two million anchors per field in the reported runs even
the signed target indices fit in 32 unsigned bits and the pair counts fit in 64. The key and
norm checksum use unsigned arithmetic modulo 264 . Final heights are tested in Python with
arbitrary precision.
     Here P counts prime ideals, I all nodes, A anchors, J tested pairs, E exact sums and U
primitive occurrences, before permutation and common unit reduction.

                     D     P          I         A              J         E U
                    40   8390   1823853 912661 18147431385 2030020           0
                    60   8394   1481893 741631 11125842351 942782            1
                    65   8435   2517301 1258673 26036710929 2319982          0
                    85   8356   1266294 634128 3409517703 448532             0
                   104   8393    938238 469999 4204493058 162991             0

                                                22


√
The only primitive output has second term u = 28355806081 + 7321437648 15, of norm one.
Direct multiplication gives first term uε2 and third term −8uε. Thus the output lies at height
eight and gives exactly Theorem 1.1. To canonicalize an arbitrary output, bring M1 /M2 into
[1/ε, ε), sort, and take the lexicographically larger of the sorted row and its sorted negative.
This involves no identification by field conjugation.
    For a separate coverage check we enumerated all coefficient pairs with both magnitudes at
most 5B0 and norm magnitude at most B02 , for each of

                            (k, s) = (2, 4), (2, 5), (3, 5), (4, 5), (5, 5), (5, 6).
                                                            √
In the balanced interval each maximum is at most εB0 < 5B0 . Thus this checks every triple
and every individual ideal independently of the strip generation. The program factors norm and
content directly, then tests all ordered pairs and compares both sets exactly. At k = 2, s = 5 it
gives 44, 40, 41, 50, 28 classes in field order. All 30 comparisons agree. This is a separate check
on the algorithm. Exhaustion in the large windows uses the full joins.
    Theorem 1.2 puts orders at least six strictly inside the searched window under (S). Section
9 gives the remaining conditional assertion about two units at five. This completes the proof of
Theorem 1.1.


11     Verification boundary
The Lean library uses only Init and local modules. Its ideals are integer pair predicates closed
under integer linear combinations and ring multiplication, containing some positive rational
integer. Products are the least closed predicates containing the pairwise products. The file
RQ/Reduction.lean proves the representative bound in this model. The two representatives,
equivalence relation by scalar multiples and multiplication table exhibit the class group without
requiring a general ideal factorization library. The narrow computation uses the sign of the norm
of the scalar quotient. The proofs of unit generation and two-unit reduction allow arbitrary
exponents. The library also constructs the quotient of nonzero ideals, lifts multiplication, and
proves mutually inverse maps to the two bits with addition given by exclusive or. For the
positive examples the kernel checks membership in prime ideal powers directly. In particular it
proves primitivity at six and failure at seven for the exception, without a list of orders supplied
as input.
    The real logarithm estimates use rational certificates. The general analytic implications,
form correspondence, unique factorization of ideals, the general norm and content rule and
coverage of the machine enumeration are mathematical arguments outside Lean. The final
Lean implication takes the spectral height step and search implication as explicit inputs. The
independent symbolic checker imports no verifier modules. The repository concordance identifies
the exact endpoints.


A     Theorems 2.1 and 3.3 and Lemma 2.2 of [E]
The reference [E] is an unrefereed external preprint. We assume the indicated consequences and
give no proof of the spectral estimates themselves. We use the edition of 14 December 2026,
whose LaTeX source has SHA-256 digest

            4d673ba425def965b955bb45a11b4313a7dc436b6a56e2169c65fb58eb5eb98e.

This is the first entry in verify/foundations.sha256. The source was checked at commit
d8a83e95f2784780115951f4e26343f0de305676. The statements in §A.2 are quoted verbatim,
with references resolved to their original numbers and equation tags prefixed by E. The
surrounding definitions are condensed from Section 2.1 of [E]. Inside §A.1 and §A.2 the symbols

                                                23


θ, s, η, ε, M, A, B, H, T have the meanings of [E]. In §A.3 the reflection sign of [E] is always
written with its arguments as η(u, u′ ), while η alone is the excess of (2). Equation tags E2.1,
. . . refer to the numbering of [E].

A.1     Data of Section 2.1 of [E]
Let E/Q be finite Galois of degree e. For finite places v | p put nv = [Ev : Qp ]/e, νv = − log | · |v ,
νv (p) = log p. Fix L ∈ SL2 (R). For a nonzero row x ∈ E 2
                                           1 X                       X
                    h(x) = h([x]) =                  log ∥τ (x)L∥2 −   nv min νv (xi ).
                                           e τ :E,→C                 v
                                                                           i

At each v a flag basis αv , βv is the pair of rows of a matrix in GL2 (Z). The first row spans the
target line, which receives a real weight wv ≥ 0, nonzero at finitely many v. The order profile a
is a nonnegative integer-valued step function of compact support in (0, ∞), and where a(u)R > 0 a
mark P (u) ∈ RP1 (E) is prescribed by steps. With dB(u) = du/u, dR(u) = du/u2 , B(f ) = f dB
and R(f ) = f dR, the line [αv ] receives mass nv wv , and a(u) dR(u) is distributed equally
among the Galois conjugates of P (u).
       The data are stable   if the accumulated mass on every line in P1 (E) is at most
       1  P               
       2    v nv wv + R(a) . Equality is allowed, including on a rational line that occurs
       both as a flag and as a mark.
Fix v | p. With A = Ainf , Frobenius φ, evaluation θ, ξ = p − ⟨p⟩, put θs = θφs , ξs = φ−s ξ, so
ker θs = ξs A. For x ∈ (log p)Q let Tx be a bracket of valuation x. Write z = ps u with 1 ≤ u < p.
The slots at u are the s with as = a(ps u) > 0. For shifts ±uwv /2 in (log p)Q the initial lattice
of columns is
                              αv y ∈ Tuwv /2 A,    βv y ∈ T−uwv /2 A.                       (E2.1)
At slot s a row λs for P (ps u), primitive at v, is lifted algebraically to Hs,as = A[1/p]/(ξsas ).
Layers j = 0, . . . , as − 1 are read in increasing order by y 7→ θs (λs y/ξsj ) on the kernel of all
earlier readings.
       The pivot ms,j (u) is the minimum valuation of a nonzero output. Restrict to the
       kernel of this map before proceeding. For each fixed order of readings extend the
       pivots to real shifts by continuity (Lemma 2.2).
Then
                                           Z
                                                      p−s
                                                  X           X
                                   Dv0 =                            ms,j (u) dR(u),
                                            [1,p) s    0≤j<as
                                                    XZ ∞
                              Cp0 (a) = (log p)                 a(z)a(z/pk ) dR(z),                      (E2.2)
                                                k≥1 0

                                   Gv = Dv0 − 12 Cp0 (a).
Partition the marked frequencies into intervals I of constant order aI and mark PI , and put
TI = sup I/ inf I, Γ0 = γ + log(2π), H(T ) = (T log T − (T − 1) log(T − 1))/(T − 1). Let ϵIJ = 1
if PI = PJ and −1 otherwise. The reflection sign η(u, u′ ) is −1 if P (u′ ) = cP (u) for every
complex conjugation c on E, and +1 otherwise. Then
                                                                                            dB dB ′
                              X                                     X                   Z
                CP (a) = 12        a2I R(I) H(TI ) − Γ0 − 12
                                                            
                                                                            ϵIJ aI aJ             ′
                                                                                                     ,   (E2.3)
                              I                                                         I×J |u − u |
                                                                    {I,J}
                                               a(u)a(u′ )
                              ZZ
               DP (a) = 14         η(u, u′ )              dB dB ′ .                                      (E2.4)
                                                u + u′
In reciprocal frequency s = 1/u an interval I becomes [l, h] and R(I)H(TI ) = F (h) − F (l) −
F (h − l) with F (t) = t log t.

                                                         24


A.2    The two theorems and the pivot lemma
      Theorem 2.1 of [E] (Absolute spectral height inequality). For any finite Galois
      E/Q, any L ∈ SL2 (R) and stable data of flags, weights, orders and marks as above,

                 X                            Z
                                                  a(u)h(P (u)) dR(u) + 21 CP (a) + DP (a) .
                                                                                        
                     nv Gv − wv h(αv ) ≤
                 v


Immediately after the theorem [E] adds One may always use +1 throughout Equation (2.4),
since a ≥ 0.

      Lemma 2.2 of [E] (Pivots). In Equation (2.2) every pivot exists and has a
      continuous extension to real shifts. The sum of the pivots weighted by p−s at u is
      independent of their admissible order. The gains are well defined and vanish outside
      finitely many places.
      The same pivot and order assertions hold at a fixed base frequency in any finite rank
      r. In basis coordinates start with shifts d1 , . . . , dr , so the input is diag(Tdi )Ar for
      shifts in the value group. At each of finitely many slots s one may prescribe several
      rows in Hs,br , independent after evaluation, with individual positive integer orders
                    s
      at most bs . Layers of each row must be taken in increasing order.

The proof (paragraph Real shifts) shows that each weighted pivot is nondecreasing in every
shift and 1-Lipschitz in the sup norm of the shifts. For Section 3 of [E] put G = v nv Gv ,
                                                                                      P

AP (a) = CP (a) + DP (a), B = B(a), R = R(a), C 0 = p Cp0 (a) and M = R(a) + v nv wv , the
                                                      P                           P

total mass. For a rational line α, represented by a primitive integral row, and P = [x] ̸= α,
             X                ∥x∥v        X               1X
 ∆α (P ) =       nv log                 =   nv log ∥x∥v +     log | det(α, τ (x))| ≤ hL (α) + hL (P ).
             v            | det(α, x)|v   v               e τ
                                                                                               (E3.5)

      Theorem 3.3 of [E] (Unrestricted weights for nonrational marks). Use the data of
      Section 2.1. If every mark is nonrational, then for every choice of the nonnegative,
      finitely supported weights wv and every L ∈ SL2 (R),
                      Z                                X
                 G≤       a hL (P ) dR + 12 AP (a) +        nv wv max{hL (αv ), −B/2}.        (E3.8)
                                                       v

      More generally, suppose a line α of mass (M + ε)/2, with ε > 0, is distinct from all
      marks. Then α is rational and, even allowing rational marks,
                                       Z
                                  G≤        a ∆α (P ) dR + 12 AP (a) − 12 εB.                 (E3.9)


A.3    Line-by-line derivation of (S)
Take L = L∞ , the profile a of Section 4 and a constant mark P = [x].

  1. Units. Here ν = νv / log p. The weight of [E] is wv log p, the shift u(wv log p)/2 is log p
     times our shift uwv /2, and every pivot of [E] is log p times ours. Hence Dv0 = Dv log p, the
     scalar Cp0 (a) is the summand of C 0 at p, and v|p nv = 1 gives G = v nv Dv log p − 12 C 0 ,
                                                     P                      P

     the left side of (2). Shifts in (log p)Q are our rational shifts.

  2. Heights.
           R
              With νv = ν log p the height of [E] at L∞ is h of (7), so h(αv ) = Sv . For a constant
     mark a h(P ) dR = R(a)h(P ) = Rh(P ) with R = 23/18, and B(a) = B∗ = log(27/2).


                                                       25


3. Masses. The flag line [αv ] has mass nv wv log p, the marks have total mass R, and
   M = R + W . Stability is the condition that no line has mass greater than (R + W )/2.

4. Archimedean forms. The mark is constant, so ϵIJ = 1 and CP (a) is CP of (9) by the
   reciprocal-frequency identity above. Replacing η(u, u′ ) by its upper value +1, as permitted
   after Theorem 2.1, turns DP (a) into D+ ≥ DP (a) after the substitution s = 1/u. Hence
   AP (a) ≤ A = CP + D+ .

5. Case (a) of (2), stable data. Theorem 2.1 and h(αv ) = Sv ≤ max(Sv , − 21 B∗ ) give (2)(a).

6. Case (a) of (2), P nonrational. This is (E3.8) with B = B∗ , the weight wv log p and
   AP (a) ≤ A.

7. Case (b) of (2). A rational line α ̸= P of mass (R + W + η)/2 is a line of mass (M + ε)/2
   with ε = η, distinct from the mark. Then (E3.9) reads G ≤ R∆α (P ) + 12 AP (a) − 12 ηB∗ ,
   which gives (2)(b). The local term of ∆α (P ) is νv (det(α, x)) − mini νv (xi ), that is log p
   times the summand of (7), and (E3.5) is the bound ∆α (P ) ≤ h(P ) + h(α).

8. Real shifts. By Lemma 2.2 the pivots at real shifts are the continuous extensions from
   (log p)Q. The lower bounds of Section 5 are continuous piecewise affine in the shift and
   hold at the dense set of rational shifts, so they hold at all real shifts.


                                             26


References
[E] OpenAI. Absolute spectral height inequalities on the projective line. Preprint, 14 December
    2026, Theorems 2.1 and 3.3 and Lemma 2.2. Manuscript.

[B] OpenAI. Beal’s conjecture and primes of order three. Preprint, 14 December 2026, Sections
    3 to 6. Manuscript.

[BV] J. Buchmann and U. Vollmer. Binary Quadratic Forms. An Algorithmic Approach. Springer,
   2007, Chapters 6 and 9.

[P] L. Eriksson. Primitive k-full sums in five real quadratic PIDs beyond norm-Euclidean
    division. Manuscript, ARR-2026-1RH08ZP24J8W7BVE.

[I] L. Eriksson. Primitive k-full sums in imaginary quadratic rings of class number two.
    Manuscript, ARR-2026-1ZFQER60GQ96RTAW.


                                              27
