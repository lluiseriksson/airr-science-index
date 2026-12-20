# Primitive k-full sums in imaginary quadratic rings with Klein four class group

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/](https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/ARR-2026-13H4MYR4D99VVAB8-v1.pdf](https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/ARR-2026-13H4MYR4D99VVAB8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-13H4MYR4D99VVAB8` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** k-full numbers, Beal conjecture, imaginary quadratic fields, Klein four group, noncyclic class group, genus theory, non-unique factorization, ideal class group, Minkowski bound, height bounds, spectral height inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.38/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202613h4myr4d99vvab8.v1](https://n2t.net/ark:/77985/a1arr202613h4myr4d99vvab8.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive k-full sums in imaginary quadratic rings with Klein four class group. AIRR.SCIENCE, ARR-2026-13H4MYR4D99VVAB8 (v1). https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/

```bibtex
@article{arr_2026_13h4myr4d99vvab8,
  author  = {Lluis Eriksson},
  title   = {{Primitive k-full sums in imaginary quadratic rings with Klein four class group}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-13H4MYR4D99VVAB8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-13H4MYR4D99VVAB8/},
}
```

## Abstract

Let three nonzero algebraic integers sum to zero, with pairwise comaximal principal ideals and every positive prime ideal order at least k. In the imaginary quadratic rings of discriminant -84, -120, -132, -168 and -195, the first five with noncyclic class group of order four, we exclude such triples for k >= 5 unconditionally through maximum modulus 2^36, 2^38, 2^39, 2^40 and 2^43 respectively, and triples containing a unit through 2^41, 2^43, 2^44, 2^46 and 2^51. The class group is the Klein four group, so a four-state enumeration keeps both genus characters during multiplication, two independent parity conditions on coordinate totals decide which ideals have generators, and a second enumeration counts ideals by rational norms. At order two, ramification makes the primitive triple (1, 1, -2) possible for D = -84, -120, -132 and -168; up to permutation and sign it is the only two-unit case there, and two unit entries are excluded unconditionally from order three in those fields and from order two at D = -195. Assuming hypothesis (S), derived line by line in Appendix A from the unrefereed external preprint [E], there are no such triples at any height for k >= 6, and at k = 5 every triple containing a unit is excluded; the case of three nonunits at order five remains open in explicit finite height intervals. An exact 128-bit C++20 search (4,199,441 ideals, 1,079,113 principal generators, 957,924,928 probes, 43,808 exact sums, none comaximal; unit windows with 14,912,682 signed generators and no sums), 80/80 pytest -W error, an independent SymPy/mpmath check, and a pure-Init Lean 4.36.0 development (181 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) verify the class group computation, exponent two and noncyclicity, both genus characters, the correction rule, a comaximality criterion, rational bounds and calibration inequalities. The top-level Lean theorems take the analytic comparisons and the finite searches as explicit premises.

## Full Text

AIRR.SCIENCE · ARR-2026-13H4MYR4D99VVAB8 v1 [Number Theory] 17 Dec 2026


                                                                                            Primitive k-full sums in imaginary quadratic
                                                                                                 rings with Klein four class group
                                                                                                                           Lluis Eriksson


                                                                                                                              Abstract
                                                                                      We study primitive zero sums of three nonzero algebraic integers in the first five imaginary
                                                                                  quadratic fields with noncyclic class group of order four. A four-state enumeration excludes
                                                                                  all triples of order at least five through maximum moduli 236 , 238 , 239 , 240 , 243 , respectively.
                                                                                  A second enumeration counts ideals by rational norms. Two independent parity conditions
                                                                                  control which ideals have generators. We prove the class group computation, the correction
                                                                                  rule and the comaximality test in Lean.
                                                                                      Assuming a spectral inequality from the unrefereed preprint [E], we exclude all orders at
                                                                                  least six at every height. Larger searches and a second comparison exclude a unit entry at
                                                                                  order five under the same assumption. The case of three nonunits at five remains open. At
                                                                                  order two ramification makes the primitive triple (1, 1, −2) possible in four of the fields.


                                                                          1       Results and conventions
                                                                                                                                                              √
                                                                          Write D = −d, where d runs through 84, 120, 132, 168, 195 in this order. Put K = Q( −d),
                                                                          O = OK , and
                                                                                                                              √
                                                                                   t = d mod 2,   c = (d + t)/4,     θ = (t + −d)/2,         (a, b) = a + bθ.

                                                                          Thus θ2 = tθ − c. Unless otherwise specified, k is an integer at least five. A triple consists of
                                                                          nonzero elements X, Y, Z of O with X + Y + Z = 0. It is primitive if (X) + (Y ) = O. The
                                                                          sum relation then gives all three pairwise conditions. An element is k-full if its ideal has no
                                                                          prime ideal order in {1, . . . , k − 1}. A triple must satisfy this condition entry by entry. We
                                                                          allow permutation and a common change of sign, retaining conjugation as a separate symmetry.
                                                                          Define
                                                                                                       M = max(|X|, |Y |, |Z|),      H = log M.
                                                                          Both complex embeddings give the same absolute values. Primitivity makes every finite
                                                                          projective maximum one. Thus H is the absolute logarithmic projective height. We use natural
                                                                          logarithms.

                                                                          Conditional input (S). We assume the absolute spectral height inequality [E] and use its
                                                                          unrestricted-weight consequence [W-stability], Theorems 2.1 and 3.3 of [E]. Only the following
                                                                          specialization is used. Let E/Q be finite Galois, P = [x] ∈ P1 (E) a point, and at finitely many
                                                                          finite places v | p of E let αv be a rational flag line of height Sv carrying weight wv log p ≥ 0.
                                                                                     P
                                                                          Put W = v nv wv log p. The mark P has mass R, shared equally by its conjugates, and the
                                                                          line αv has mass nv wv log p. Then
                                                                                                                             
                                                                                                                             Rh(P ) + P nv wv max(Sv , − 1 B∗ ) log p,            (a)
                                                                              X                                                         v                          2
                                                                                  nv Dv log p − 21 C 0 ≤ 21 (CP + D+ ) +                                                                  (1)
                                                                                                                             R∆ (P ) − 1 ηB ,                                     (b)
                                                                              v                                                 α       2   ∗

                                                                          where (a) applies when no line has mass greater than (R + W )/2 or when P is not rational,
                                                                          and (b) applies when a rational line α ̸= P has mass (R + W + η)/2 with η > 0. Every

                                                                                                                                   1


term is an explicit real number. The profile constants R, B∗ , the quadratic forms CP , D+ with
the upper reflection sign, the scalar contact C 0 , the heights h, Sv , the determinant contact
∆α (P ) ≤ h(P ) + h(α) and the pivot integrals Dv , defined at rational shifts and extended by
continuity, are written out in (7), (8) and (9) of Section 4. That section also gives the dictionary
to the notation of [E], and Appendix A quotes the exact statements of Theorems 2.1 and
3.3 of [E] and of its pivot lemma and derives (S) from them line by line. The finite search is
independent of this hypothesis. We use the twelve-mark construction of [B], the profile and pivot
estimates of [R, K, Q] and their real quadratic implementation in [J]. We give the arguments
here. The local estimates draw on [H] for ramification and [C] for the comparison with a unit.
The new enumeration has two independent corrections, including simultaneous cancellation,
and the proof treats a noncyclic quotient for the first time in this series.

Theorem 1.1. The following exponents give inclusive search limits. The last column is the
exact comparison for the logarithmic height of a five-full triple with a unit in the range of Section
9.
                           d sd ud                                       Ud
                          84     36   41   29144030873577/1072720784000
                         120     38   43   31070075657577/1072720784000
                         132     39   44   31584750575577/1072720784000
                         168     40   46   32887025699577/1072720784000
                         195     43   51     4571506530273/134090098000
For k ≥ 5 there are no primitive k-full triples with M ≤ 2sd . If one entry is a unit the same
holds through 2ud . At any height two unit entries are impossible for k ≥ 3, and already for k ≥ 2
at d = 195. At the other four discriminants (1, 1, −2) is primitive and two-full.
    Under (S) there are no primitive k-full triples at any height for k ≥ 6. At k = 5, under (S),
every such triple must satisfy

                        2sd < M < exp Hd (5),              min(|X|, |Y |, |Z|) > 1.               (2)

Theorem 1.2. Assume (S). Then H < Hd (k), the strictly decreasing comparison of (14). Each
pair h, b gives H < h, M < 2b . The final columns give k ≤ N and H < C/(k − 1) independently
of enumeration.

                         5                 6                7              8           N   C
               d             h   b             h   b            h   b          h   b
             84 51.85990 75 24.09692 35 23.16478 34 22.59915 33 61 1269
             120 54.54856 79 25.44224 37 24.45806 36 23.86084 35 64 1406
             132 55.26702 80 25.68622 38 24.69260 36 24.08966 35 64 1420
             168 57.08492 83 26.62536 39 25.59541 37 24.97043 37 67 1541
             195 59.51462 86 28.84180 42 27.72611 41 27.04910 40 46 1143

Deduction of Theorem 1.1. The integer searches of Section 10 apply at order five. Increasing
the order only reduces the set of candidates. For the two-unit statement, Section 2 gives the
units and the orders of two. Under (S), the order-six column of Theorem 1.2 puts all orders
from six inside the general searches. At five Section 9 puts triples with a unit inside the larger
searches. The general upper bound at five then gives (2). In particular six is the first order
covered by these comparisons and general windows. We make no assertion of optimality for
other approaches.


                                                       2


2    Class groups and primitivity
The discriminant criterion for a quadratic field gives the indicated integral basis. Write N for
the absolute norm of an ideal or element. The identity

                                         4N(a, b) = (2a + tb)2 + db2

shows that the only units are 1, −1. Put L(a, u) = (a, u + θ) in ideal notation for a > 0
dividing N(u, 1). Its underlying lattice has columns (a, 0), (u, 1), since that divisibility makes
the lattice stable under θ. Write Pi = L(pi , ui ). The last column in the next table is u with
P1 P2 = L(p1 p2 , u).
                                      d p1 u1 p2 u2 u
                                           84   2     1     3     0    3
                                          120   2     0     3     0    0
                                          132   2     1     3     0    3
                                          168   2     0     3     0    0
                                          195   3     1     5     2    7
Proposition 2.1. The first five negative fundamental discriminants in increasing absolute value
whose class group is a Klein four group are the five values D above. In each field the map

                                    (i, j) 7−→ [P1i P2j ]       (i, j ∈ F2 )

is an isomorphism of additive F22 onto the ideal class group. In particular 2g = 0 for every class
and no element generates the group.
Proof. Reduction by a + bθ 7→ a − ui b mod pi exhibits the prime Pi of norm pi . The root is
double. Each of the four products of its two generators belongs to (pi ). Conversely Pi = P i and
the gcd of p2i and N(ui , 1) is pi , giving

                          P12 = (p1 ),       P22 = (p2 ),        (P1 P2 )2 = (p1 p2 ).

The product lattice follows by the Chinese remainder theorem. There is no element of norm
p1 , p2 or p1 p2 . All three numbers are nonsquares below d/4. Hence these three ideals are
nonprincipal. Their classes together with the identity are pairwise distinct, since identifying
any two would trivialize a nonidentity product in the displayed parametrization.
√ For the upper bound embed a nonzero integral ideal√I as a plane lattice of covolume
  d NI/2. The disc of squared radius slightly greater than 2 d NI/π has area greater than four
         √ covolume. By Minkowski’s theorem and discreteness there is a nonzero α ∈ √
times that                                                                              I with
Nα ≤ 2 d NI/π. Thus (α)I −1 represents the inverse class at norm at most md = ⌊2 d/π⌋.
Inversion permutes the classes. Remove rational content. In Hermite form the columns of an
ideal are (A, 0), (s, B) with A, B > 0. Stability under θ gives B | A, s. Division by B leaves
L(a, u) with a = A/B, u = s/B and a | N(u, 1). Its norm is a.
     Here are all pairs (a, u) with a ≤ md , 0 ≤ u < a, apart from the identity and the two
selected primes.
                      d     md (a, u)                       adjusted offsets in order
                    84        5   (5, 2), (5, 3)            −3, 3
                    120       6   (5, 0), (6, 0)            0, ∗
                    132       7   (6, 3), (7, 3), (7, 4)    ∗, 3, −3
                    168       8   (6, 0), (7, 0)            ∗, 0
                    195       8   (7, 0), (7, 6)            7, −8
Every pair here represents P1 P2 . A star means literal equality of ideals. Otherwise replace u by
the displayed v ≡ u mod a. Then N(v, 1) = ap1 p2 . In general if N(v, 1) = ah, multiplication of

                                                       3


L(a, v) by v + θ gives (a)L(h, −t − v), by its two generators. At h = p1 p2 the resulting offset
agrees modulo h with the last column of the first table.
    The kernel proof obtains the needed Minkowski range directly over integers. Choose the
smallest positive a among such lattices in the given class, and translate u until |2u + t| ≤ a.
The preceding swap gives a ≤ N(u, 1)/a, whence 3a2 ≤ d. Since d < 3(md + 1)2 , the same finite
table applies. The floors follow from 3.1415926 < π < 22/7. Equivalence in this proof means
equality after multiplication on the two sides by nonzero principal ideals. Clearing denominators
identifies this quotient of integral ideals with the usual class group.
    For the ordering, enumerate all negative fundamental discriminants through absolute value
195. Take squarefree m > 0 and use d = m when m ≡ 3 mod 4, d = 4m otherwise. By the
classical correspondence with primitive positive definite forms [F], use
             4ac − b2 = d,      −a < b ≤ a ≤ c,      a = c =⇒ b ≥ 0,         gcd(a, b, c) = 1.
The bound 3a2 ≤ d makes the scan finite. Inversion negates b, so a reduced form is fixed exactly
at b = 0, b = a or a = c, using the boundary identifications by translation and swap. Of the 61
discriminants, twelve have four forms. The seven with a nontrivial inverse pair have absolute
values 39, 55, 56, 68, 136, 155, 184. The remaining five are our list. The complete census is in
verify/forms.txt.

2.1    Two characters and the splitting obstruction
Let c(I) be the inverse image of the class of I under Proposition 2.1. The two coordinate maps
are independent genus characters in additive notation, since the quotient by squares is the
whole group. For every nonzero ideal,
                                    I principal     ⇐⇒        c(I) = 00.
For a factorization p pnp this says p np ci (p) ≡ 0 mod 2 for each i = 1, 2. In particular a
                       Q                    P

single odd exponent in a nonzero class with no other odd nonzero class cannot occur. Odd
exponents in classes 10, 01, 11 together do cancel. Thus no test of the individual exponents for
evenness would suffice. At a split prime both conjugates have the same class. A primitive sum
cannot use the same prime ideal in two entries, by the Bézout identity, even when the class is
nonprincipal. Different primes over one rational prime can occur in different entries. The two
parity conditions must be met separately in each entry.
    For an independent numerical evaluation put ℓ = max{p : p | d} over primes, and on norms
prime to 3ℓ take the Legendre symbols at 3, ℓ, writing a nonsquare as one. For each of these
primes the norm of an element coprime to it is a square modulo it, by the norm identity. Thus
these symbols descend to ideal classes. Indeed if two representatives are prime to the ramified
prime, the connecting scalar is a local unit. A local unit is a quotient of two integral elements
outside that prime, so its norm contributes a square. One coprime norm ni per basis class gives
the following change of basis.
                                        d    n1 n2 χ(P1 ) χ(P2 )
                                      84 107 31          10        01
                                     120 17 13           11        01
                                     132 161 47          11        10
                                     168 23 17           10        11
                                     195 23 59           10        11
Specifically take N(pi + (ui + θ)yi )/pi , obtained by dividing the element ideal by Pi . In table
order use (y1 , y2 ) = (3, 2), (1, 1), (3, 2), (1, 1), (1, 2). Products give representatives for all classes,
and each row has independent columns. This explains the second way of assigning classes used
in the high precision check.

                                                     4


2.2   A local calculation at two and three
Take d = 84, so θ2 = −21. The two primes are P1 = (2, 1 + θ), P2 = (3, θ). Their squares
contain respectively gcd(4, 22) = 2 and gcd(9, 21) = 3. A term a + bθ at positive order in a
five-full triple must pass the corresponding test

                                       positive order       at least five
                                  P1      2|a+b            4 | b, 8 | a + b
                                  P2       3|a              9 | b, 27 | a

Indeed Pi5 = p2i Pi . For instance 4(1 + θ) has order five at P1 and order zero at P2 . Its norm
352 = 25 · 11 also shows why the other primes must still be checked. For 9θ the order at P2 is
five and the norm is 35 · 7. In the local estimates below both fifth orders give depth 5/2 because
ν(p) = 1. These same congruences let us reject pairs of terms before searching for their sum.
    Two units must have equal signs, since zero entries are excluded. The third entry is
therefore ±2. At even d, (2) = P12 gives precisely the primitive exception (1, 1, −2) at two up to
permutation and sign. At 195 the polynomial X 2 − X + 49 is irreducible modulo two. Hence
(2) is prime of order one in the factorization of the third entry.

2.3   A minor criterion
The generators p1 , u1 + θ of P1 have no common nonunit divisor. A common divisor would
generate a proper ideal containing the maximal ideal P1 , hence P1 itself. Nevertheless these
two elements fail the ideal test. Conversely a shared rational norm factor alone need not violate
primitivity, since opposite split primes can divide different entries.
    For x = (a, b), y = (u, v) put L = av − bu, E = a(u + tv) + cbv. The columns generating
(x) + (y) over Z are                                       !
                                      a −cb u −cv
                                                              .
                                      b a + tb v u + tv
Their minors are the norms and L, E, tL − E, cL, so the index is gcd(Nx, Ny, L, E) by integer
elimination. For the index-one criterion directly, each minor belongs as an integer to the sum
ideal by taking the corresponding linear combination of columns. Conversely any representation
of one in the ideal gives one of θ there. Expanding their determinant expresses one as an integer
combination of the minors. This proves both directions. In particular the primality tests never
require division by a generator of an individual nonprincipal ideal.

2.4   Height normalization
Change signs and order to write A = B + C with |A| = M . Keep the triple integral and
primitive throughout. Choose a finite Galois field E/Q containing K, all the marks below and
the auxiliary roots. At v | p, let nv = [Ev : Qp ]/[E : Q] and ν(p) = 1. Over p of index e and
residue degree f the weights sum to ef /2 and ν(A) = ordp A/e. Thus
                     X                           X
                            nv ν(A) log p = 21       ordp A log Np = 12 log NA = H.            (3)
                    p,v|p                        p

In particular the two primes in a split pair are counted at their full local values. There is no
class correction to this identity. A general projective point over K need not admit comaximal
integral coordinates. When a point is rational over Q, however, its primitive integer row is
already comaximal over O, by the integer Bézout identity. Any proportional integral row is an
integral multiple by that same identity, and any comaximal one differs by a unit. The other
marks below can be normalized locally, since the finite minima in the height retain their entire
fractional ideal.

                                                       5


3      The two fibres
Let ω = exp(2πi/3), ρ = ω − ω 2 , ρ2 = −3, and set

                             L(U ) = (1 − U, ω − ω 2 U ),          PU = [L(U )].

Use every solution in the applicable row, with the same measured term at all places. The
variable T0 below is a fourth root.

                              k    equations                                        n
                        X  5 T04 = −B/C,                U 3 = i(1 + T0 )/(1 − T0 ) 12
                        Y ≥ 6 U 6 = −B/C                                            6

The maps have distinct marks since ABC ̸= 0. For the same reason none is a flag Pτ , τ 6 = 1.
At a prime of BC away from 6D the sixth root has absolute valuation at least one from order
six. At five the depth could be 5/6. Section 9 will use Y also at five, accounting for this loss
explicitly.
    Measure a projective line by finite sup norms and the Euclidean norm after a determinant-
one real change of coordinates at infinity. The Gram matrix on rows and the primitive flag
representatives up to sign are

                              !         j      τ3    rows                       Sj = h(Pτ )
             2    1 1/2
             √          ,               0 1 (0, 1), (1, −1), (1, 0)           1         1
               3 1/2 1                                                        2 log 2 − 4 log 3
                                                                              1         1
                                        1 −1 (2, −1), (1, 1), (1, −2)         2 log 2 + 4 log 3

Here h sums logarithms of these norms with the local degree √  weights. The two constant rows
spanning L(U ) are orthogonal with common squared length 3. For integral U at three put
e(U ) = min(1/2, ν(1 − U )), and set it to zero otherwise. Subtracting ω 2 times coordinate one
from coordinate two gives the row minimum min(0, ν(U )) + e(U ). The determinant contact
after removing both minima is

                            ν(U − τ ) − min(0, ν(U )) + ν(ρ) − e(U ) − e(τ ).                           (4)

At positive contact this equals ν(s0 ) in the chart [α + s0 β] of the primitive flag with an integral
unimodular complement.

Lemma 3.1 (Fibre means). Write an overbar for the average over the entire fibre. Let δv = e(U )
except at two on X, where

                    b2 = min(ν(1 + T0 ), ν(1 − T0 )) − min(0, ν(T0 )),          δv = b2 /3.

Then
                                       X
    h(PU ) ≤ H/n + 14 log 3 + Fn −             nv δv log p,     F12 = .40076626,     F6 = .34657360.    (5)
                                       p,v|p

Proof. Put b = |B|/M, c1 = |C|/M . On Y the finite minimum is −ν(C)/6 + e(U ). After
combining the C term by the product formula, the infinite contribution beyond H/6 + (log 3)/4
                  1/3
is 12 log(b1/3 + c1 ) ≤ 21 log 2. On X multiply the row by µ with µ3 = 1 − T0 . The two cubic
numerators have minimum valuation −ν(C)/4 + b2 at two and −ν(C)/4 elsewhere, since at
most one term is divisible. The new row has minimum −ν(C)/12 + δv . By orthogonality the
residual term at infinity is 21 log V , where
              1/6
                                                                                           √   √
        V = c1 (|1 + T0 |2/3 + |1 − T0 |2/3 ),           V 3 = 3(c1 |1 − T02 |2 )1/3 V + 2( b + c1 ).

                                                         6


The two arguments x = c1 |1 ± T02 |2 have sum 2(b + c1 ) ≤ 4 and product one. Each occurs six
times at each embedding, regardless of Galois orbits. Bound the last summand of the cubic by
four, increasing the positive root. For the resulting root Z 3 = 3x1/3 Z + 4, the derivative of log Z
with respect to log x equals (Z 3 − 4)/(3(2Z 3 + 4)), increasing
                                                              √ in Z, hence in x. √  Thus the mean
is largest for the most separated logarithms, at x = 2 ± 3. Since 1.73205 < 3 < 1.732051,
the cube roots are below 1.55114, .64470, respectively. Substitution gives Z < 2.50061, 1.98681,
respectively. One quarter of the log of their product is below F12 .


4      The spectral inequality used here
Keep the mark fixed on the profile
                                                                  dz  23                              dz
                                                          Z                                Z
       a(z) = 1[1,9/2) (z) + 1[4/3,4) (z),          R=        a(z) 2 = ,           B∗ =        a(z)      = log(27/2).
                                                                  z   18                              z
At a finite place choose a rational flag of height Sv and weight wv log p, with wv ≥ 0 of finite
support. Use valuation units with ν(p) = 1, so the integral of the pivots is Dv log p before the
scalar subtraction. The definition of Dv is given in Section 5. The local gains used below have
finite support and satisfy
                                       Rgv ≤ Dv − wv Sv ,               Rgv ≤ wv B∗ /2.                                      (6)
All flag heights used with positive weight are positive.

The terms of (S). We now define every symbol in (1). The mark P = [x] is the same at
every frequency of the profile. Let L∞ ∈ SL2 (R) be the real change of coordinates of Section 3,
with the displayed Gram matrix. For a nonzero row x over E and a primitive integral row α put
                                       1       X                      X
                       h(x) =                       log ∥τ (x)L∞ ∥2 −       nv min ν(xi ) log p,
                                    [E : Q] τ :E,→C                   p,v|p
                                                                                i
                                    X                                                                                       (7)
                   ∆α (P ) =                nv ν(det(α, x)) − min ν(xi ) log p,
                                                                    i
                                    p,v|p

with Sv = h(αv ). Both are independent of the representative x by the product formula, and
∆α (P ) ≤ h(P ) + h(α) by the product formula and the determinant bound | det(α, τ x)| ≤
∥αL∞ ∥2 ∥τ (x)L∞ ∥2 . The finite terms are
                  Z pX
                                                         du                              XZ ∞                dz
                              −i
                                      X                                     X
          Dv =            p                      mi,j (u) 2 ,       C = 0
                                                                                 log p           a(z)a(z/pi ) 2 ,            (8)
                  1 i≥0                                  u                   p           i≥1 0
                                                                                                             z
                                   0≤j<a(pi u)

where mi,j (u) is the pivot of layer j at slot i over the base frequency u, defined in Section 5.
Pivots are first defined when the shift uwv /2 is rational, and are extended to real shifts by
the continuity statement of the pivot lemma of [E], Lemma 2.2, quoted in Appendix A. In
reciprocal frequency s = 1/z the profile is the sum of order wI on three intervals I = [lI , hI ]
listed below. With F (x) = x log x, F (0) = 0, Euler’s constant γ and Γ = γ + log(2π), the
archimedean forms are
         1X 2                                                  1 unordered                                      ds ds′
                                                                    X                                    Z Z
    CP =     wI F (hI ) − F (lI ) − F (hI − lI ) − (hI − lI )Γ −            wI wJ                                     ′
                                                                                                                         ,
         2 I                                                     2 I̸=J                                   I   J |s − s |
                                                                                                                             (9)
                       a(1/s)a(1/s′ )
             Z ∞Z ∞
      1
 D+ =                                 ds ds′ .
      4       0    0       s + s′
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
          Theorem 2.1, stable data                           (1)(a)
          Theorem 3.3, first assertion                       (1)(a), P nonrational
          Theorem 3.3, second assertion                      (1)(b)
In [E] the letter η denotes the reflection sign, which we have fixed to +1. Here η is twice the
excess of the overweight line over half of the total mass R + W . Appendix A quotes Theorems 2.1
and 3.3 of [E] verbatim, together with the data they use, and checks each line of this dictionary.
Proposition 4.1. Under (S), for every mark of either fibre,
                                 X
                                         nv gv log p < h(PU ) − .33454
                                 p,v|p

when H ≥ 30 on X or H ≥ 13 on Y .
Proof. Apply (1) to P = PU with the flags and weights of the local analysis, and write
G = nv Dv log p − C 0 /2. We first show in all cases except an overweight rational mark that
    P
                                                        X
                              G ≤ Rh(P ) + A/2 +            nv wv Sv log p.                      (10)
In case (a) this is (1), since max(Sv , −B∗ /2) = Sv for the positive flag heights in use. In case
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
has a primitive integer row. For a comaximal integral pair over K, the Bézout reduction of
Section 2 gives a common unit times that row, with identical height. Indeed an integer Bézout
relation remains valid over O. The mark has mass R because it is distinct from every weighted
flag. Overweight means 2R > R + W , hence W < R, so the gain sum is at most B∗ /2 < 1.302.
Let h0 be ordinary logarithmic sup height. Orthogonality at infinity and e(U ) ≤ 1/2 at three
imply h0 (U ) ≤ h(P ) + (log 3)/4. On Y we have H ≤ 6h0 (U ) + log 2 by adjoining the sum. On
X use T0 = (U 3 − i)/(U 3 + i) to get H ≤ 12h0 (U ) + 5 log 2. Explicitly, the linear fractional map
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

                                                      9


rational shifts (Lemma 2.2 of [E], quoted in Appendix A). Hence rational shifts suffice. At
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
       0         none                 rY1,∗ + s0 Y2,∗         min(x, c′ ) − x/2
       1, x ≤ c′ Y1 = −⟨s0 /r⟩Y2 + ξy ∂s0 Y2,∗ + ry∗          min(x, d′ ) − x/2
       1, x > c Y2 = −⟨r/s0 ⟩Y1 + ξy −∂s0 (r/s0 )Y1,∗ + s0 y∗ min(c′ , d′ + x − c′ ) − x/2
               ′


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
Proposition 7.1. At p > 3 we can take λv ≤ 0 except at p | D (here p = 5, 7, 11, 13), where
9/46 suffices on either fibre.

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
Proposition 7.2. At three take λv ≤ L3 = 7/23.

Proof. All five bases have tame index two at three. When U0 does not reduce to one, divide
the second coordinate by the first and subtract one. This chart is close since both cubic roots
of unity reduce to one. The derivative in U0 is ±ρ/(1 − U0 )2 , and the two roots of unity
have coefficient valuations at least −1/2. Thus the chart coefficient has valuation at least
min(−1/2, 1/2 + ν(∂U0 )). Proposition 5.3 requires only ν(∂U0 ) ≥ −3/2.
     For three local units on X, the cubic right side cannot reduce to one since that would require
T0 ≡ −i. The fourth root is unramified over the base. On Y the exclusion follows from A/C
being a unit. Differentiating a cubic or sixth power at a unit loses at most one beyond the
base loss. If B or C is divisible on X, the cubic right side reduces to ±i. With V as above use
ν(∂V ) ≥ m/4 − 1, where m ≥ 5/2. On Y , logarithmic differentiation gives ν(∂U0 ) ≥ m/6 − 2,
where m ≥ 3. All these bounds suffice.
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
Choose the flag parameter τ with τ 3 = η = (−1)j by the same rotation, so that ν(U − τ ) = m − 1
for each of the three rotated roots. The ingredients of (4) are

           ν(U − τ ) = m − 1,       min(0, ν(U )) = 0,   ν(ρ) = 12 ,    e(U ) = e(τ ) = 1−j
                                                                                         2 ,

since 1 − U has valuation at least 1/2 when η = 1 and is a unit when η = −1. Hence the contact
is c0 = m − 1 + 1/2 − (1 − j) = m − 3/2 + j. The chart is in the same tame field since the
coordinate changes use the roots of unity and division by nonzero coordinates. Thus (11) gives
ν(∂ log s0 ) ≥ −1 and d0 = c0 − 1. In summary

                    c0 = m − 3/2 + j,        d0 = c0 − 1,         e(U ) = (1 − j)/2.

Start at m = 5/2 with (1, 0) at weight zero and (2, 1) at weight .750 for type one. Increment by
Lemma 6.1. The upper bounds on X, Y , respectively, are

                5T /2 + 7/46 − 1/8 − .12001123/4,           5T − 1/4 − .12001123/2.

Here the type-zero quarter of X contributes correction 1/8 and the two quarters over T0 ≡ ±1
together cost at most 7/46. On Y the type-zero half contributes 1/4. Both bounds are below
7/23.

7.3    The dyadic prime
For integral x and nonzero y in the base or an unramified extension use ν(∂x) ≥ −J, ν(∂ log y) ≥
−L, where
                                   2 ∤ d d = 84, 132 d = 120, 168
                                J       0            1               3/2
                                L       1          3/2                 2
                                       √
For d = 120, 168, the uniformizer π = −m0 , m0 = d/4, has Eisenstein polynomial X 2 + m0 .
                          √
For d = 84, 132 take π = −m0 − 1 and X 2 + 2X + 1 + m0 , again Eisenstein. The respective
derivative valuations are 3/2 and one, giving the integral losses by the polynomial rule and the
power basis over the unramified part. Removing a power of π gives L = J + 1/2. For integral
valuation one can instead remove a power of two and use max(1, J). Independently ν(∂i) ≥ −1.

Logarithmic factoring in Ainf . The dyadic depths below are read off by factoring brackets
out of algebraic lifts. For nonzero z in the base or an unramified extension, the lift satisfies

                          zb ≡ ⟨z⟩ + ξ∂z = ⟨z⟩ 1 + ξ⟨z⟩−1 ∂z        (mod ξ 2 ),
                                                               


so after factoring out the bracket ⟨z⟩ the coefficient of ξ evaluates to ∂ log z, of valuation at least
−L. For a product s of such factors and of integral units, the product rule gives ∂ log s as the

                                                  15


sum of the logarithmic derivatives of the factors up to integral terms. Hence ν(∂ log s) ≥ −L
whenever each factor satisfies this bound, and a chart s0 of exact valuation c0 obtained in this
way has ν(∂s0 ) = c0 + ν(∂ log s0 ) ≥ c0 − L. This is the meaning of factoring logarithmically
below. It gives d0 = c0 − L.

Proposition 7.3. The bounds on λv at two are

                              L2      2 ∤ d d = 84, 132 d = 120, 168
                              X       7/92         77/184       113/184
                              Y       .241          45/92            6T

Proof. The fibre X when A is a unit. With the integral choice V of T0 , 1/T0 , both 1 ± V
are units, even if m = 0 since T04 does not then reduce to one. Thus b2 = 0. Here V 4 = y
with y ∈ {−B/C, −C/B} integral of valuation m. For logarithmic loss L′ on y we have
ν(∂y) = m + ν(∂ log y) ≥ m − L′ . Choose the bracket of y as the fourth power of the bracket of
V . Then ∂y = 4V 3 ∂V exactly with these choices. With ν(4) = 2 and ν(V 3 ) = 3m/4 this gives

                         ν(∂V ) ≥ m − L′ − 2 − 3m/4 = m/4 − 2 − L′ .

Next U 3 = ±i (1 + V )/(1 − V ), and the quotient rule gives

                                                  1+V      2 ∂V
                                ∂(U 3 ) = ±∂i         ±i           ,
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
m ≥ 5 and L = 1. Thus the arguments are bounded by 1, 15/8, 19/8 in column order, giving
the first row.
    The fibre X when ν(A) = 5/2. This requires a ramified base. Set

   T02 = 1 + 2z,    z 2 + z = −A/(4C),         W = 2/(T0 − 1),        W 2 = D′ (1 + W ),      D′ = 2/z.

The two z’s lie in unramified extensions by simple reduction. Their depths s′ are zero and 1/2.
The last quadratic forces

               ν(W ) = (1 − s′ )/2,          ν(2W − D′ ) = 1 − s′ ,       b2 = (1 + s′ )/2.

Since ν(∂D′ ) ≥ 1 − s′ − L, the polynomial rule gives

                    (2W − D′ )∂W − (1 + W )∂D′ ∈ OC2 ,                ν(∂W ) ≥ −L.

Here 1 − s′ − L < 0, so the integral error survives division by 2W − D′ within the stated bound.
Now U 3 = −i(1 + W ) and simple cubing of units preserves this coefficient bound. Every mark
has b2 /3 ≥ 1/6. The loss is at most 5T /2 + D0 (L) − 1/6 < D1 (1 + L − 5/8).
   The fibre X when m = ν(A) ≥ 3. Construct a fourth root t0 = 1 + 2z by lifting

                                z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).

                                                    16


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
with arguments 1, 2, 5/2, since D0 (2) = 45/92 and D0 (5/2) = 63/92 < 6T , again excluding
three units over F2 .
    For m = ν(A) > 0 we have m ≥ 3. Write U 3 = η(1 + 2z) with z + z 2 = −A/(4C), lifting
the root reducing to zero of depth m − 2. For each of the two signs choose the unique τ 3 = η
with τ ≡ U in the residue field. In the factorization of U 3 − η = 2ηz, the two factors away
from U − τ are units. They have logarithmic loss at most L by the polynomial rule for the
simple cube, since 1 + 2z is a unit in an unramified extension of the base. Dividing by these
factors and passing to the flag chart gives two halves with c0 = m − 1, d0 = m − 1 − L. In an
unramified base m ≥ k. Calibration at order k − 1 gives

                   2mGk − 2((m − 1)T − dk−1 ) ≤ 2(T + dk−1 − dk ) < .241.

For d = 120, 168 start at m = 3. With L = 2 the depth pair (2, 0) at zero weight costs zero on
both halves. The increment gives mean gain at least 2(m − 3)T , so the loss is at most 6T . For
d = 84, 132 at m = 3, z has valuation one, so z = 2u with u a unit of an unramified extension of
the base. Its logarithmic loss is at most one. Unit factors arising from the simple cube and the
chart also have loss at most one, since 1 + 2z and the flag parameters are units in that extension
after unramified enlargement. Thus we can use (2, 1). For m ≥ 7/2 begin with (5/2, 1) at 7/2
and increment. These exhaust the half-integral grid. The bounds

                     6T − (.442 + .12001123)/2,        7T − (.455 + .190)/2

are both below 45/92.

                                                17


8    Strict comparisons and their arithmetic
Proof of Theorem 1.2. Put Up = (1 + ⌊P log p⌋)/P with P = 108 , and put PD = {p > 3 :
p prime, p | D}. Define
                                                                                   X
                                                                  9
                   BD (k) = Fn − .33454 + L2 U2 + (1/4 + L3 )U3 + 46                      Up ,
                                                                                   p∈PD
                                                                                                 (14)
                                BD (k)
                    Hd (k) =              .
                             r(Gk − 1/12)
In field order these prime sets are {7}, {5}, {11}, {7} and {5, 13}. Average Proposition 4.1 over
the marks, use Lemma 3.1 and move the mean corrections to the left. At each place the resulting
mean gain is rGk ν(A) − λv . All choices are trivial at good places away from ABC. Propositions
7.1, 7.2 and 7.3 and (3) give
                                     rGk H < H/n + BD (k).
In particular a split prime is charged only once, since its two weights are halves. The identity
1/n = r/12 gives the result above the thresholds.
    The denominator is positive from five. For k ≥ 6 the base budget is constant and positive,
and the positive debts decrease weakly. Thus Gk increases strictly, and Hd (k) decreases strictly.
Its limit at Gk = T exceeds thirteen in each row, and Hd (5) exceeds both thirty and Hd (6).
This covers the small heights.
    Here are details for checking the numerical comparisons. Reduce logarithms by powers of
two to 1 ≤ x ≤ 2. Integration of the geometric series at y = (x − 1)/(x + 1) gives
                                               12
                                               X  y 2j+1             2y 27
                               0 ≤ log x − 2                  ≤                .
                                               j=0
                                                     2j + 1       27(1 − y 2 )

For 2, 3, 5, 7, 11, 13, 17, 19 the floors at scale P are
                          69314718, 109861228, 160943791, 194591014,
                          239789527, 256494935, 283321334, 294443897.

For 4/3, 9/8, 3/2 they are 28768207, 11778303, 40546510. Use lower endpoints for positive log
coefficients and upper endpoints √ for negative coefficients when lower bounding a gain. The
Lean calculation first brackets 3 at six decimals, then brackets the cube roots of the two
rational upper arguments and the positive cubic roots for those rounded inputs at five decimals.
The program bisects and checks the adjacent integers at each cubic step. For logarithms
it rounds each series term down at scale 1013 , allowing thirteen units plus one for the tail.
Every upper logarithm on this grid is the certified floor plus one. For F12 , take the floor of
P log(2.50061 · 1.98681), divide by four with integer truncation, add one and divide by P . For
F6 use the same rule with log 2 and divisor two. For B∗ /2 divide the floor for 27/2 by 200000
with truncation, add one and divide by 1000. The independent integration in Python cuts the
intervals of Lemma 5.1 at every intersection and uses a log(v/u) + b(1/u − 1/v) for an active
numerator az + b on [u, v].
    For the spectral constant use γ > 100  j=1 1/j − log 100 − 1/200. Indeed the corresponding
                                         P

sequence of lower bounds increases to γ by the strict trapezoid inequality for 1/x. Machin’s
identity follows from the addition law for tangents with angles in the first quadrant. Using eight
and five terms respectively of the alternating series for 16 arctan(1/5) − 4 arctan(1/239) gives
π > 3.1415926. The upper bound 22/7 follows by using nine and four terms. Consequently
Γ > 2.41508, which in Section 4 yields the asserted strict fee estimate.
    Substitution into (14) now gives the grid certificates

                  h − 10−5 ≤ Hd (k) < h < b · .69314718,               (b − 1)U2 ≤ Hd (k)        (15)

                                                     18


for all 20 entries. The exact rational values are in verify/results.txt. Set Q∗ = 460000,
a = 300000P Q∗ BD (k), d′ = rQ∗ (9605000k − 3P dk ). Then 105 Hd (k) = ak/d′ . The program
constructs 105 h = ⌊ak/d′ ⌋ + 1 and b = ⌊Hd (k)/U2 ⌋ + 1, and checks (15). These rounding
statements concern the rational comparison. The general window uses sd = b + 1 at six, an
additional factor two in modulus beyond the rounded comparison. The dyadic charges .241 and
.336 use the same operation at scale 1000 on 2(T + d5 − d6 ) and 8T − (.82082528 + .35414709)/2,
respectively.
    Finally the least prime ideal norm q is two when d is even and three at 195. A k-full nonunit
has absolute norm at least q k , so 2H ≥ k log q. Put lq = ⌊P log q⌋/P . We obtain
                2Hd (N + 1) < (N + 1)lq ,          (j − 1)Hd (j) < C      (5 ≤ j ≤ N ).
These are integer cross-products using the preceding formula. Monotonicity excludes every
order beyond N , proving the reciprocal assertion independently of enumeration. The integer N
comes from seven bisections between 8 and 128. In fact N passes the test N lq ≤ 2Hd (N ), and
C = 1 + ⌊(N − 1)Hd (N )⌋ suffices for the entire finite list.


9    A second comparison at five
The loss that precludes a direct use of the sixth root at five can be charged selectively. Put
                                               X
                            E5 (W ) = 21               5 log Np ≤ log |W |.
                                           ordp W =5

Thus E5 detects prime ideals of exactly the critical order, even when two such primes are paired
by the class condition.
Proposition 9.1. Assume (S) and k = 5. For H ≥ 13 put r = 2 and use Y . Then
                                                 1/3
             2(G5 − 1/12)H < 12 log(b1/3 + c1 ) − .33454 + L′2 U2 + (1/4 + L3 )U3
                                       X
                                  9                 3
                                + 46          Up + 230 (E5 (B) + E5 (C)),
                                       p∈PD

where b = |B|/M, c1 = |C|/M . Use L′2 = 5T + 9/46 at 120, 168, 5T at 84, 132, and .336 at 195.
Proof. We record the changes to Section 7. For p > 3, when B or C has order five the new
coefficient loss (1 − m/6)+ is 1/6 for e = 1 or 7/12 for e = 2. The excess over the allowances
zero and 1/2 is m/30. Its cost is m/(60R) = 3m/230 by Proposition 5.3. For A divisible at
a ramified prime, start the two halves at two and increment to m ≥ 5/2. The loss is at most
4T − (.442 + .12001123)/2 < 9/46. The unramified case uses the order-five calibration directly.
     At three with order five on B or C, the bound ν(∂U0 ) ≥ m/6 − 2 gives chart loss at most
13/12 by the chart derivative. This exceeds one by m/30, since m = 5/2. Each double slot costs
at most the extra m/30 in its lower bound, as seen in the ternary word table with the actual
loss ℓ. More explicitly the 12 upper sum decreases by at most the increment, the 21 weighted
total has slopes zero and minus one, and the isolated double slot has slope minus one. Their
double-slot mass is 1/12 + 1/12 + 1/3 = 1/2. This gives the same extra charge. The argument
when A is divisible at three already starts at m = 5/2.
     At two with A a unit, use D0 at 7/6, 25/12, 31/12 for L = 1, 3/2, 2, respectively, including
the case of three units when possible. The resulting costs are 15/92, 48/92, 66/92. With A
divisible the simple lifting of z still applies, since m > 2. At e = 1, m ≥ 5, start at four with
(3, 2) and increment. This costs at most 8T − (.82082528 + .35414709)/2 < .336. At e = 2
start at 5/2 with (3/2, 3/2 − L) and zero weights. The cost is at most 5T + (L − 3/2)/(2R), as
claimed. We need no extra charge at two. Summing the nonnegative charges over all places
above primes of exact fifth order gives the displayed E5 term by the local weights of (3). Use
the exact archimedean mean for Y .

                                                   19


Now suppose a unit occurs. If M ≤ 2ud the unit search applies. Otherwise H > 13 since
ud ≥ 27. One of B, C is a unit, so E5 (B) + E5 (C) ≤ H and the smaller normalized cube root
is M −1/3 < 1/512. Bound the infinite term by F ′ = (1 + ⌊P log(513/512)/2⌋)/P = .00097562.
Write B ′ for the resulting constant budget before the E5 term. Then
                                                B′
                            H < Ud =                        < ud l2 .
                                       2(G5 − 1/12) − 3/230
Every denominator is positive. The fractions of Theorem 1.1 follow by substitution. We set
ud = 1 + (⌊Ud /U2 ⌋ + 1), checking the strict upper comparison with (ud − 1)l2 as at (15). This
contradiction proves the unit exclusion. For three nonunits the corresponding estimate only
gives E5 (B) + E5 (C) ≤ 2H, and the smaller cube root need not be small. The parity condition
permits, for instance, P15 P25 F 5 for a prime of class 11. At d = 84 one may take F = L(5, 2).
The general gap at five remains open.


10     Exact enumeration
                                                     1/5
For each w = sd , ud let B0 = 22w and L0 = ⌊B0 ⌋. Every prime ideal in a five-full ideal of
norm at most B0 has norm at most L0 . The general search uses all principal ideals in this
range. The unit search fixes one entry to be one. We describe both coverage and the checks on
the calculation.

10.1    Representatives for the prime ideals
For v = (i, j) set Rv = P1i P2j and mv = pi1 pj2 . A prime ideal F of norm p has exactly one state v
with F Rv principal. To obtain it, sieve the rational primes through L0 . For each v enumerate
elements g = a + bθ up to sign with

                     db2 ≤ 4mv L0 ,
                                                p
            b ≥ 0,                     |a| ≤ ⌈2 mv L0 ⌉,      Ng = mv p,            g ∈ Rv .

When b = 0 take a > 0. The norm identity proves the coordinate bounds. Membership amounts
to a − ui b ≡ 0 mod pi for each selected prime. Then (g)Rv−1 is integral of prime norm, hence a
prime ideal F . Conversely F Rv yields precisely one such g because the units are signs. This
includes F = Pi .
    For each rational prime the expected count of degree-one ideals is 1 + (D/p) with the
Kronecker convention. Check the count and equality of classes in the split case. Include
one more record with state zero and generator p at norm p2 ≤ L0 for each inert prime. At
two we have ramification or inertia as above. These are all prime ideals by quadratic prime
decomposition.

10.2    The four states
Sort the records by norm. Each node represents I by (NI, v, x) with (x) = IRv . The root is
(1, 00, 1). Appending the record (q ′ , u, g) gives the rule
                                                                            !
                                            ′                  xg
                          (NI, v, x) 7−→   q NI, v + u, Q                       .
                                                           i:vi =ui =1 pi

In fact Rv Ru is the displayed denominator ideal times Rv+u . Each division is exact in both
coordinates, including the step 11 + 11 = 00. For example at d = 84, appending P1 to P1 P2
sends x = 6 to 6 · 2/2 = 6, now correcting only by P2 . The norm invariant Nx = mv NI is
checked at every emitted node, and the division test is made at every step.
    For each available record multiply repeatedly while the new norm fits. Recurse on strictly
later records for each exponent at least five, retaining nonprincipal nodes for extension. By

                                                20


unique ideal factorization this visits every allowed ideal once. At state zero store the unique
generator positive in lexicographic order on integer pairs. Thus both signs are recovered and
the height cutoff is inclusive.

10.3    Independent counts and small windows
The integer check groups by rational prime. A reduced form of the class of an ideal J represents
the quotients Nx/NJ for x ∈ J. Consequently a represented prime labels the inverse class,
equal here to the class itself. All ideals of a fixed norm have the same state since conjugation
preserves the state. For split p and total exponent e ≥ 5, the number of ordered distributions is
                                         2 + max(0, e − 9).
The two extremes use one prime. All the interior distributions have both parts at least five.
Each contributes e c(F ). A ramified prime has just one distribution, and an inert prime uses
norm p2 with state zero. Multiply these local series with the empty choice included, cutting by
the norm. This produces the full histogram of principal norms and the four class counts.
    Check the generator file against this histogram, including sign, uniqueness and multiplicity.
For a split prime the smaller order is its exponent in the coordinate gcd. The norm fixes the
sum of the two orders. Thus the content check that every positive such exponent is at least five,
together with the histogram, certifies both orders. At inert and ramified primes the norm alone
determines the order. Together these checks also give an independent completeness argument
for the principal list. The reported checksum is the sum of its norms modulo 264 . The separate
symbolic checker uses the two Legendre symbols to assign prime classes and counts by individual
prime ideals.
    At w = 9, 12 a direct rational sieve retains every possible five-full norm, solves the norm equa-
tion and recovers all orders from norm and content. The counts in field order are (16, 14, 15, 14, 12)
and (49, 37, 34, 32, 30). The generator sets coincide exactly. Direct signed sums reproduce the
primitive outcomes. A separate count based on the norm of the sum checks the numbers of
probes and hits.

10.4    Joining the lists
Record the residue at the prime above two and a bit for divisibility at the prime above three.
At even d the first residue is in F2 . At 195 use the two coordinates modulo two in F4 . The sum
of three such residues must vanish, and at most one is zero. At three at most one bit is set. If
none is set, all three residues modulo the ternary prime must coincide since the residue field is
F3 . These necessary conditions hold after any permutation.
     Take each unordered triple of compatible buckets. Choose the target bucket by maximizing
its size times the product of the norms of the fifth powers forced there, breaking ties by bucket
index. Fix the sign of the first input, allow both signs of the second and store both signs of the
target. For every forced prime power in the target the inputs must be negatives modulo that
power. At a ramified prime with θ 7→ r mod p use the pair
                                    (a + rb mod p3 , b mod p2 )
because P 5 = p2 P . For inert two use both coordinates modulo 32. Grouping by these keys,
with the additional equality test at three when applicable, leaves only compatible input pairs.
    An additive hash h(a, b) = 2654435761a + 3039394381b mod 232 selects lists by low bits and
tests for a possible negative target by high bits. A bit hit triggers a full scan of the linked
bucket with equality tested on both integer coordinates. The unsigned wrap is part of the hash
definition. Collisions can only increase the work. For every exact sum apply the minor criterion
to the first two inputs. The unit runs instead test membership of −1 − x for both signs of every
generator by binary search. An independent set lookup checks the unit exclusions again.

                                                 21


10.5    Sizes and safety
The columns below give d, w, prime records, all ideals, principal ideals, probes, exact sums and
primitive sums. The upper block is general and the lower block requires a unit. The blocks
overlap. Probe and hit counts include repeated representations.

                 d w primes         ideals principal       probes     hits primitive
               84 36      2425     527442     133636 20303707 6621                  0
              120 38      4012     602109     153691 27156167 4771                  0
              132 39      5146     720804     184282 36402059 5067                  0
              168 40      6544     731694     187885 37648394 6751                  0
              195 43     13906    1617392     419619 836414601 20598                0
               84 41   8417 2368786           598279     1196558        0           0
              120 43 13910 2650768            672376     1344752        0           0
              132 44 17892 3152075            800645     1601290        0           0
              168 46 29816 4225269           1075697     2151394        0           0
              195 51 105879 16844178         4309344     8618688        0           0

The general runs make 957924928 probes. All 43808 exact sums fail primitivity. The unit runs
make 14912682 probes without an exact sum.
    In the supplied runs w ≤ 51, L0 < 221 and mv ≤ 15. The loop tests room by division
before multiplying norms. The largest intermediate element before cancellation has modulus at
most 15 · 251 , so each coordinate is below 257 in absolute value. The multiplication operands   √
have modulus product √ bounded by this same quantity. For every element x, |b| ≤ 2|x|/ d
and |a| ≤ (1 + 1/ d)|x|. These bounds keep even the separate coordinate products with
their coefficients inside signed 128 bits. The norm, minors and powers also fit there. Stored
coordinates, their sums and the linear forms in the congruence tests fit signed 64 bits. The sieve
products 4mv L0 fit signed 32 bits. All counters fit unsigned 64 bits, even bounding probes by
twice the square of the full signed list size per bucket triple. The code checks list sizes and uses
unsigned arithmetic for hashes and the checksum. Compilation enables signed overflow traps.


11     Verification boundary
The Lean 4.36.0 development uses Init. In the coordinate ring it constructs the class quotient
of nonzero ideals, proves its isomorphism and noncyclicity, and proves both parity conditions,
the exact division rule, disjointness of prime supports and the minor criterion. It verifies both
characters on arbitrary values of each representative norm form coprime to 3ℓ. It checks the
reduced form census, the two-unit exception and exclusions, and the rational comparisons. The
identification of the integer basis, the classical correspondence for ordering the fields and unique
ideal factorization are used in the paper. The class quotient proof itself is elementary and
independent of these external results.
    The kernel does not execute the C++ searches or prove the real and local analysis. The
Lean implications take explicit search and comparison statements as inputs. The companion
concordance specifies each interface. The computational results are unconditional in the sense
of independence from (S). They depend on the enumeration proof and execution of the supplied
code. Only the all-height conclusions and the upper limits in (2) use the unrefereed spectral
input. Neither the digest check nor the numerical verification establishes that input.


                                                22


A      Theorems 2.1 and 3.3 and Lemma 2.2 of [E]
The reference [E] is an unrefereed external preprint. We assume the indicated consequences and
give no proof of the spectral estimates themselves. We use the edition of 14 December 2026,
whose LaTeX source has SHA-256 digest

             4d673ba425def965b955bb45a11b4313a7dc436b6a56e2169c65fb58eb5eb98e.

This is the first entry in verify/foundations.sha256. The statements in §A.2 are quoted
verbatim, with references resolved to their original numbers and equation tags prefixed by E.
The surrounding definitions are condensed from Section 2.1 of [E]. Inside §A.1 and §A.2 the
symbols θ, s, η, ε, M, A, B, H, T have the meanings of [E]. In §A.3 the reflection sign of [E] is
always written with its arguments as η(u, u′ ), while η alone is the excess of (1). Equation tags
E2.1, . . . refer to the numbering of [E].

A.1     Data of Section 2.1 of [E]
Let E/Q be finite Galois of degree e. For finite places v | p put nv = [Ev : Qp ]/e, νv = − log | · |v ,
νv (p) = log p. Fix L ∈ SL2 (R). For a nonzero row x ∈ E 2
                                       1 X                       X
                    h(x) = h([x]) =              log ∥τ (x)L∥2 −   nv min νv (xi ).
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
                                            X            X
                               Dv0 =                         ms,j (u) dR(u),
                                        [1,p) s    0≤j<as
                                                XZ ∞
                            Cp0 (a) = (log p)            a(z)a(z/pk ) dR(z),                     (E2.2)
                                            k≥1 0

                               Gv = Dv0 − 12 Cp0 (a).

                                                    23


Partition the marked frequencies into intervals I of constant order aI and mark PI , and put
TI = sup I/ inf I, Γ0 = γ + log(2π), H(T ) = (T log T − (T − 1) log(T − 1))/(T − 1). Let ϵIJ = 1
if PI = PJ and −1 otherwise. The reflection sign η(u, u′ ) is −1 if P (u′ ) = cP (u) for every
complex conjugation c on E, and +1 otherwise. Then
                                                                                            dB dB ′
                               X                                    X                   Z
                 CP (a) = 12        a2I R(I) H(TI ) − Γ0 − 12
                                                        
                                                                            ϵIJ aI aJ             ′
                                                                                                     ,        (E2.3)
                                I                                                       I×J |u − u |
                                                                    {I,J}
                                                a(u)a(u′ )
                               ZZ
                 DP (a) = 14        η(u, u′ )              dB dB ′ .                                          (E2.4)
                                                 u + u′
In reciprocal frequency s = 1/u an interval I becomes [l, h] and R(I)H(TI ) = F (h) − F (l) −
F (h − l) with F (t) = t log t.

A.2    The two theorems and the pivot lemma
      Theorem 2.1 of [E] (Absolute spectral height inequality). For any finite Galois
      E/Q, any L ∈ SL2 (R) and stable data of flags, weights, orders and marks as above,
                 X                               Z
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
                      Z                                  X
                 G≤       a hL (P ) dR + 12 AP (a) +           nv wv max{hL (αv ), −B/2}.                (E3.8)
                                                          v

      More generally, suppose a line α of mass (M + ε)/2, with ε > 0, is distinct from all
      marks. Then α is rational and, even allowing rational marks,
                                         Z
                                    G≤       a ∆α (P ) dR + 12 AP (a) − 12 εB.                           (E3.9)


                                                          24


A.3    Line-by-line derivation of (S)
Take L = L∞ , the profile a of Section 4 and a constant mark P = [x].
  1. Units. Here ν = νv / log p. The weight of [E] is wv log p, the shift u(wv log p)/2 is log p
     times our shift uwv /2, and every pivot of [E] is log p times ours. Hence Dv0 = Dv log p, the
     scalar Cp0 (a) is the summand of C 0 at p, and v|p nv = 1 gives G = v nv Dv log p − 12 C 0 ,
                                                     P                      P

     the left side of (1). Shifts in (log p)Q are our rational shifts.
  2. Heights.
           R
              With νv = ν log p the height of [E] at L∞ is h of (7), so h(αv ) = Sv . For a constant
     mark a h(P ) dR = R(a)h(P ) = Rh(P ) with R = 23/18, and B(a) = B∗ = log(27/2).
  3. Masses. The flag line [αv ] has mass nv wv log p, the marks have total mass R, and
     M = R + W . Stability is the condition that no line has mass greater than (R + W )/2.
  4. Archimedean forms. The mark is constant, so ϵIJ = 1 and CP (a) is CP of (9) by the
     reciprocal-frequency identity above. Replacing η(u, u′ ) by its upper value +1, as permitted
     after Theorem 2.1, turns DP (a) into D+ ≥ DP (a) after the substitution s = 1/u. Hence
     AP (a) ≤ A = CP + D+ .
  5. Case (a) of (1), stable data. Theorem 2.1 and h(αv ) = Sv ≤ max(Sv , − 21 B∗ ) give (1)(a).
  6. Case (a) of (1), P nonrational. This is (E3.8) with B = B∗ , the weight wv log p and
     AP (a) ≤ A.
  7. Case (b) of (1). A rational line α ̸= P of mass (R + W + η)/2 is a line of mass (M + ε)/2
     with ε = η, distinct from the mark. Then (E3.9) reads G ≤ R∆α (P ) + 12 AP (a) − 12 ηB∗ ,
     which gives (1)(b). The local term of ∆α (P ) is νv (det(α, x)) − mini νv (xi ), that is log p
     times the summand of (7), and (E3.5) is the bound ∆α (P ) ≤ h(P ) + h(α).
  8. Real shifts. By Lemma 2.2 the pivots at real shifts are the continuous extensions from
     (log p)Q. The lower bounds of Section 5 are continuous piecewise affine in the shift and
     hold at the dense set of rational shifts, so they hold at all real shifts.


References
[E] OpenAI. Absolute spectral height inequalities on the projective line. Preprint, 14 December
    2026, Theorems 2.1 and 3.3 and Lemma 2.2. Manuscript.
[B] OpenAI. Beal’s conjecture and primes of order three. Preprint, 14 December 2026, Sections
    3 to 6. Manuscript.
[R] L. Eriksson. Primitive 4-full sums in real quadratic fields. Manuscript, 16 December 2026.
[K] L. Eriksson. Primitive k-full sums in three Euclidean rings. Manuscript, 16 December 2026.
[Q] L. Eriksson. Primitive k-full sums in ten rings of integers. Manuscript, 16 December 2026.
[J] L. Eriksson. Primitive k-full sums in five real quadratic PIDs beyond norm-Euclidean
    division. Companion manuscript.
[H] L. Eriksson. Primitive k-full sums in imaginary quadratic rings of class number two.
    Companion manuscript.
[C] L. Eriksson. Primitive k-full sums in imaginary quadratic rings of class number three.
    Companion manuscript.
[F] D. A. Cox. Primes of the Form x2 + ny 2 . Second edition, Wiley, 2013, Sections 2 and 7.
    See also MIT 18.785, Fall 2021, Problem Set 9 for the ambiguous form criterion.


                                                25
