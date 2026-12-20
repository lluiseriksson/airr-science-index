# Primitive k-full sums in imaginary quadratic rings of class number three

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/](https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/ARR-2026-7F6NM66DMQ8FQAW2-v1.pdf](https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/ARR-2026-7F6NM66DMQ8FQAW2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7F6NM66DMQ8FQAW2` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** k-full numbers, Beal conjecture, imaginary quadratic fields, class number three, cubic class group, non-unique factorization, ideal class group, group rings, Minkowski bound, height bounds, spectral height inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.82/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267f6nm66dmq8fqaw2.v1](https://n2t.net/ark:/77985/a1arr20267f6nm66dmq8fqaw2.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive k-full sums in imaginary quadratic rings of class number three. AIRR.SCIENCE, ARR-2026-7F6NM66DMQ8FQAW2 (v1). https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/

```bibtex
@article{arr_2026_7f6nm66dmq8fqaw2,
  author  = {Lluis Eriksson},
  title   = {{Primitive k-full sums in imaginary quadratic rings of class number three}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7F6NM66DMQ8FQAW2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7F6NM66DMQ8FQAW2/},
}
```

## Abstract

Let three nonzero algebraic integers sum to zero, with pairwise comaximal principal ideals and every positive prime ideal order at least k. In the imaginary quadratic rings of discriminant -23, -31, -59, -83 and -107, the first five of class number three, we exclude such triples for k >= 5 unconditionally through maximum modulus 2^31, 2^33, 2^36, 2^38 and 2^39 respectively, and triples containing a unit through 2^34, 2^36, 2^41, 2^43 and 2^45. Triples with two unit entries are excluded unconditionally at every height for every k >= 2. The class group is cyclic of order three, so squaring is surjective and quadratic characters give no obstruction; the search keeps all three ideal classes during multiplication, divides by a certified generator of Q^3 when the class index crosses three, and a second count by rational prime extracts the principal coefficient in the group ring Z[z]/(z^3 - 1). Assuming hypothesis (S), derived line by line in Appendix A from the unrefereed external preprint [E], there are no such triples at any height for k >= 6, and at k = 5 every triple containing a unit is excluded; explicit finite height intervals remain open at order five. An exact 128-bit C++20 search (727,172 canonical generators, 5,626,876,793 probes, 136,552 exact sums, none comaximal; unit windows with 3,058,597 generators and no exact sums), 44/44 pytest -W error, an independent SymPy/mpmath check, and a pure-Init Lean 4.36.0 development (150 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) verify the class quotient Cl isomorphic to Z/3Z, the reduction of arbitrary nonzero ideals, the cubic principality criterion, a comaximality criterion, rational bounds and calibration inequalities. The top-level Lean theorems take the analytic comparisons and the finite searches as explicit premises.

## Full Text

AIRR.SCIENCE · ARR-2026-7F6NM66DMQ8FQAW2 v1 [Number Theory] 17 Dec 2026


                                                                                            Primitive k-full sums in imaginary quadratic
                                                                                                     rings of class number three
                                                                                                                         Lluis Eriksson


                                                                                                                            Abstract
                                                                                       We study primitive zero sums of three nonzero algebraic integers when every positive
                                                                                  prime ideal order is at least k. The fields have discriminants −23, −31, −59, −83, −107.
                                                                                  For k ≥ 5 an exhaustive search excludes all triples through respective maximum moduli
                                                                                  231 , 233 , 236 , 238 , 239 . The search retains all three ideal classes during multiplication. A
                                                                                  second count groups the two primes over each split rational prime and extracts the principal
                                                                                  coefficient in the group ring.
                                                                                      Assuming a spectral height inequality from the unrefereed preprint [E], we exclude
                                                                                  every k ≥ 6 at all heights. At five a second comparison and larger searches exclude
                                                                                  triples containing a unit. We give explicit bounds on the remaining finite intervals. The
                                                                                  accompanying Lean proofs include a reduction of arbitrary nonzero ideals, the cubic class
                                                                                  obstruction and an exact test for comaximality. The height arguments and the large searches
                                                                                  have separate verification requirements.


                                                                          1       Results and conventions
                                                                          Put D = −d, where d runs through 23, 31, 59, 83, 107, in this order. These give the first five
                                                                          imaginary quadratic fields of class√number three by absolute discriminant. Section 2 includes
                                                                          the ordering check. Write K = Q( −d), O = OK , and
                                                                                                                            √
                                                                                           t = 1, c = (d + 1)/4, θ = (1 + −d)/2, (a, b) = a + bθ.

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
                                                                                                                            Rh(P ) + P nv wv max(Sv , − 1 B∗ ) log p,         (a)
                                                                              X                                                        v                        2
                                                                                  nv Dv log p − 21 C 0 ≤ 21 (CP + D+ ) +                                                              (1)
                                                                                                                            R∆ (P ) − 1 ηB ,                                  (b)
                                                                              v                                                α       2   ∗


                                                                                                                                 1


where (a) applies when no line has mass greater than (R + W )/2 or when P is not rational,
and (b) applies when a rational line α ̸= P has mass (R + W + η)/2 with η > 0. Every
term is an explicit real number. The profile constants R, B∗ , the quadratic forms CP , D+ with
the upper reflection sign, the scalar contact C 0 , the heights h, Sv , the determinant contact
∆α (P ) ≤ h(P ) + h(α) and the pivot integrals Dv , defined at rational shifts and extended by
continuity, are written out in (10), (11) and (12) of Section 4. That section also gives the
dictionary to the notation of [E], and Appendix A quotes the exact statements of Theorems
2.1 and 3.3 of [E] and of its pivot lemma and derives (S) from them line by line. The finite
search is independent of this hypothesis. We use the twelve-mark construction of [B], the profile
and pivot estimates of [R, K, Q] and their real quadratic implementation in [J]. We give the
arguments here, adapting the local comparisons of [H] to odd prime discriminants and replacing
the two-class enumeration by an oriented cubic calculation.
Theorem 1.1. The following exponents give inclusive search limits. The last column is the
exact comparison for the logarithmic height of a five-full triple with a unit in the range of Section
9.
                            d sd ud                                     Ud
                              23       31   34   3128690419023/134090098000
                              31       33   36   3330173187273/134090098000
                              59       36   41   3764569599273/134090098000
                              83       38   43   3994949232273/134090098000
                             107       39   45   4166391287523/134090098000
For k ≥ 5 there are no primitive k-full triples with M ≤ 2sd . If one entry is a unit the same
holds through 2ud . At any height two or more unit entries are impossible, even for k ≥ 2.
    Under (S) there are no primitive k-full triples at any height for k ≥ 6. At k = 5, under (S),
every such triple must satisfy

                        2sd < M < exp Hd (5),                min(|X|, |Y |, |Z|) > 1.             (2)

Theorem 1.2. Assume (S). Then H < Hd (k), the strictly decreasing comparison of (17). Each
pair h, b gives H < h, M < 2b . The final columns give k ≤ N and H < C/(k − 1) independently
of enumeration.

                         5                   6                7              8           N   C
               d             h     b             h   b            h   b          h   b
             23 43.40188 63 21.32579 31 20.50085 30 20.00026 29 54 993
             31 45.65195 66 22.37537 33 21.50982 32 20.98460 31 56 1081
             59 50.50310 73 24.63825 36 23.68517 35 23.10683 34 39 827
             83 53.07588 77 25.83836 38 24.83886 36 24.23235 35 41 912
             107 54.99047 80 26.73145 39 25.69739 38 25.06992 37 42 966

Deduction of Theorem 1.1. The integer search in Section 10 gives the two finite exclusions. Two
units have either zero sum or sum ±2. The latter has order one at each prime above two because
the discriminant is odd. Theorem 1.2 puts order six inside the searched range. Every higher
order is also six-full. Section 9 proves the last assertion. In each row the least k ≥ 5 for which
Hd (k) ≤ sd log 2 is six, by the two-sided rounding checks below. Emptiness of (2) is open even
with the stated input.


2    Class groups and primitivity
                                                     √
The integer ring is Z[θ]. Indeed an integral (u + v −d)/2 with u, v ∈ Q has integral trace u
and integral dv 2 , hence integral v by squarefreeness. The norm then forces matching parities,

                                                         2


and the converse follows from the monic polynomial for θ. We have

                     N(a, b) = a2 + ab + cb2 ,              4N(a, b) = (2a + b)2 + db2 .              (3)

Thus the units are exactly ±1, and neither two nor three is represented. We use unique prime
ideal factorization in the ring of integers and multiplicativity of index. Reduction modulo p
identifies O/(p) with Fp [T ]/(T 2 − T + c). Each root r gives the prime Pp,r = (p, θ − r) of norm
p. Distinct roots give conjugates, a repeated root gives a ramified prime and in the irreducible
case (p) is prime of norm p2 .

Proposition 2.1. Put Q = Pq,0 as in the table. Then QQ̄ = (q), Q2 = (q 2 , θ + u), Q3 = (θ + u)
and neither Q nor Q2 is principal. The classes are 0, 1, 2, represented by O, Q, Q̄, with addition
modulo three. In the last two columns each pair (p, r) denotes Pp,r . All roots at 2, 3, 5 are
included.
                  d c q u reduced forms               1              2
                  23 6 2 −2 (1, 1, 6), (2, ±1, 3)                   (2, 0), (3, 1)   (2, 1), (3, 0)
                  31 8 2   0 (1, 1, 8), (2, ±1, 4)                  (2, 0), (5, 4)   (2, 1), (5, 2)
                  59 15 3  3 (1, 1, 15), (3, ±1, 5)                 (3, 0), (5, 1)   (3, 1), (5, 0)
                  83 21 3 −3 (1, 1, 21), (3, ±1, 7)                 (3, 0)           (3, 1)
                 107 27 3  0 (1, 1, 27), (3, ±1, 9)                 (3, 0)           (3, 1)
Proof. The roots zero and one are distinct at q, so the first identity follows. The element
γ = θ + u has norm q 3 and belongs to Q alone among primes above q, since q | u. This proves
the cube formula. The sum of (q 2 ) and (γ) is Q2 by taking minimum orders. Equivalently,
evaluation at −u modulo q 2 is surjective, has this kernel, and respects multiplication since
u2 + u + c = q 3 . A generator of Q would have norm q. Thus its class has exact order three. For
a direct check of the cube formula, the four products

                                         q3,   q 2 θ,       qθ2 ,     θ3

all are multiples of γ in the ring. Integer coefficients recovering γ from them in the five rows are

                (−1, −1, 0, −1), (1, 2, 0, 1), (−1, 2, −1, 1), (3, 2, 1, 1), (1, 3, 0, 1).

These two inclusions are checked directly in Lean.                           √
     Here is the Minkowski argument. An integral ideal I has covolume NI d/2 in the complex
plane. A disc of area greater than four times this covolume contains a nonzero lattice point,
since the half-radius disc has two points congruent modulo the lattice by    √ integration over−1a
fundamental cell. By discreteness
                             √      we can take 0 ̸= x ∈ I with Nx ≤ (2/π) d NI. Then (x)I
is integral of norm at most 2 d/π < 6.6, using π > 3.1415926 below. Consequently the classes
are generated by the listed primes and inert principal primes.
    To check orientations, write L(a, v) = (a, θ + v). Translation v 7→ v + aj preserves the ideal.
If N(θ + v) = af , then
                                (θ + v)L(a, v) = (a)L(f, −1 − v).                              (4)
Indeed both sides are generated by af and aθ + v. Apply this to v = −r, translating first by five
when r = 4. For p ̸= q in the table one gets f = q, with the new second parameter congruent to
zero or minus one modulo q. These give Q, Q̄ respectively. This proves the class table.
    For clarity we give a second proof of exhaustiveness, used in the kernel. Use equivalence of
nonzero integral ideals by multiplication on either side by nonzero principal ideals. This is the
fractional class relation after clearing denominators. For example xI = yO with xy ̸= 0 forces
y = xg for some g ∈ I, hence I = gO by cancellation. Choose the least positive rational integer
A in I and the least positive second coordinate B of an element s + Bθ ∈ I. Both exist by taking
a norm and multiplying by θ. Euclidean division in each coordinate gives a lattice basis A, s+Bθ.

                                                        3


Applying multiplication by θ shows B | A, s. Thus I = BL(a, v), with a = A/B, v = s/B and
a | N(θ + v), the last by multiplication with the conjugate. Among all such representatives
choose the least a and translate to −a < 2v + 1 ≤ a. By (4), f = N(θ + v)/a ≥ a, whence
                                      3a2 ≤ 4af − (2v + 1)2 = d.
We have a ≤ 5. Testing −3 ≤ v ≤ 2 in this range gives exactly the listed forms (a, 2v + 1, f ).
The resulting ideals are the unit ideal and the two distinct classes already proved. This proof
works for arbitrary nonzero ideals without an assumption about small representatives.
    For the ordering check use the classical correspondence between ideal classes and primitive
positive reduced forms. For squarefree 1 ≤ m ≤p    107, take d = m if m ≡ 3 mod 4 and d = 4m
otherwise. Discard d > 107. For 1 ≤ a ≤ ⌊ d/3⌋ and −a < b ≤ a, retain the integer
f = (d + b2 )/(4a) when a ≤ f , gcd(a, b, f ) = 1 and b ≥ 0 in case a = f . Exactly the five
displayed d’s give count three. This finite calculation is also checked in Lean.

2.1   The cubic obstruction
For any nonzero prime ideal P , write c(P ) ∈ Z/3Z for its class. Since P P̄ = (NP ), conjugation
negates the class. In particular a ramified prime is principal. For distinct primes Pi and orders
ei ≥ k,              Y e                          X
                        Pi i is principal ⇐⇒          ei c(Pi ) = 0 (mod 3).                   (5)
                      i                                    i
This follows by multiplication of classes and in fact holds at every nonnegative order. The
proof in Lean derives the principal kernel by cancelling a nonzero scalar in a lattice equality.
All classes are squares, so the genus quotient is trivial and a quadratic character supplies no
test here. For instance Q5 Q̄5 = (q 5 ), whereas Q10 has class one, although the two ideals have
identical norm and are both five-full. The distinction is essential in a search by norm.

2.2   A minor criterion
The elements q, θ generating Q have no common nonunit divisor. A common divisor would
generate a proper ideal containing the maximal ideal Q, hence Q itself. Nevertheless these two
elements fail the ideal test. Conversely a shared rational norm factor alone need not violate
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

2.3   Height normalization
Change signs and order to write A = B + C with |A| = M . Keep the triple integral and
primitive throughout. Choose a finite Galois field E/Q containing K, all the marks below and
the auxiliary roots. At v | p, let nv = [Ev : Qp ]/[E : Q] and ν(p) = 1. Over p of index e and
residue degree f the weights sum to ef /2 and ν(A) = ordp A/e. Thus
                    X                            X
                            nv ν(A) log p = 21       ordp A log Np = 12 log NA = H.           (6)
                    p,v|p                        p


                                                       4


In particular opposite classes at a split prime are counted at their full local values. There is no
class correction to this identity. A general projective point over K need not admit comaximal
integral coordinates. When a point is rational over Q, however, its primitive integer row is
already comaximal over O, by the integer Bézout identity. Any proportional integral row is an
integral multiple by that same identity, and any comaximal one differs by a unit. The other
marks below can be normalized locally, since the finite minima in the height retain their entire
fractional ideal.


3      The two fibres
Let ω = exp(2πi/3), ρ = ω − ω 2 , ρ2 = −3, and set

                           L(U ) = (1 − U, ω − ω 2 U ),         PU = [L(U )].

Use every solution in the applicable row, with the same measured term at all places. The
variable T0 below is a fourth root.

                           k    equations                                        n
                     X  5 T04 = −B/C,                 U 3 = i(1 + T0 )/(1 − T0 ) 12
                     Y ≥ 6 U 6 = −B/C                                             6

The maps have distinct marks since ABC ̸= 0. For the same reason none is a flag Pτ , τ 6 = 1.
At a prime of BC away from 6D the sixth root has absolute valuation at least one from order
six. At five the depth could be 5/6. Section 9 will use Y also at five, accounting for this loss
explicitly.
    Measure a projective line by finite sup norms and the Euclidean norm after a determinant-
one real change of coordinates at infinity. The Gram matrix on rows and the primitive flag
representatives up to sign are

                            !         j      τ3    rows                      Sj = h(Pτ )
            2    1 1/2
            √          ,              0 1 (0, 1), (1, −1), (1, 0)          1         1
              3 1/2 1                                                      2 log 2 − 4 log 3
                                                                           1         1
                                      1 −1 (2, −1), (1, 1), (1, −2)        2 log 2 + 4 log 3

Here h sums logarithms of these norms with the local degree √  weights. The two constant rows
spanning L(U ) are orthogonal with common squared length 3. For integral U at three put
e(U ) = min(1/2, ν(1 − U )), and set it to zero otherwise. Subtracting ω 2 times coordinate one
from coordinate two gives the row minimum min(0, ν(U )) + e(U ). The determinant contact
after removing both minima is

                         ν(U − τ ) − min(0, ν(U )) + ν(ρ) − e(U ) − e(τ ).                          (7)

At positive contact this equals ν(s0 ) in the chart [α + s0 β] of the primitive flag with an integral
unimodular complement.

Lemma 3.1 (Fibre means). Write an overbar for the average over the entire fibre. Let δv = e(U )
except at two on X, where

                 b2 = min(ν(1 + T0 ), ν(1 − T0 )) − min(0, ν(T0 )),          δv = b2 /3.

Then
                                     X
    h(PU ) ≤ H/n + 14 log 3 + Fn −           nv δv log p,    F12 = .40076626,     F6 = .34657360.   (8)
                                     p,v|p


                                                       5


Proof. Put b = |B|/M, c1 = |C|/M . On Y the finite minimum is −ν(C)/6 + e(U ). After
combining the C term by the product formula, the infinite contribution beyond H/6 + (log 3)/4
                  1/3
is 12 log(b1/3 + c1 ) ≤ 21 log 2. On X multiply the row by µ with µ3 = 1 − T0 . The two cubic
numerators have minimum valuation −ν(C)/4 + b2 at two and −ν(C)/4 elsewhere, since at
most one term is divisible. The new row has minimum −ν(C)/12 + δv . By orthogonality the
residual term at infinity is 21 log V , where
               1/6
                                                                                                √   √
       V = c1 (|1 + T0 |2/3 + |1 − T0 |2/3 ),                 V 3 = 3(c1 |1 − T02 |2 )1/3 V + 2( b + c1 ).

The two arguments x = c1 |1 ± T02 |2 have sum 2(b + c1 ) ≤ 4 and product one. Each occurs six
times at each embedding, regardless of Galois orbits. Bound the last summand of the cubic by
four, increasing the positive root. For the resulting root Z 3 = 3x1/3 Z + 4, the derivative of log Z
with respect to log x equals (Z 3 − 4)/(3(2Z 3 + 4)), increasing
                                                              √ in Z, hence in x. √  Thus the mean
is largest for the most separated logarithms, at x = 2 ± 3. Since 1.73205 < 3 < 1.732051,
the cube roots are below 1.55114, .64470, respectively. Substitution gives Z < 2.50061, 1.98681,
respectively. One quarter of the log of their product is below F12 .


4    The spectral inequality used here
Keep the mark fixed on the profile
                                                                dz  23                              dz
                                                        Z                                Z
     a(z) = 1[1,9/2) (z) + 1[4/3,4) (z),          R=        a(z) 2 = ,           B∗ =        a(z)      = log(27/2).
                                                                z   18                              z
At a finite place choose a rational flag of height Sv and weight wv log p, with wv ≥ 0 of finite
support. Use valuation units with ν(p) = 1, so the integral of the pivots is Dv log p before the
scalar subtraction. The definition of Dv is given in Section 5. The local gains used below have
finite support and satisfy

                                     Rgv ≤ Dv − wv Sv ,               Rgv ≤ wv B∗ /2.                                  (9)

All flag heights used with positive weight are positive.

The terms of (S). We now define every symbol in (1). The mark P = [x] is the same at
every frequency of the profile. Let L∞ ∈ SL2 (R) be the real change of coordinates of Section 3,
with the displayed Gram matrix. For a nonzero row x over E and a primitive integral row α put
                                     1       X                      X
                     h(x) =                       log ∥τ (x)L∞ ∥2 −       nv min ν(xi ) log p,
                                  [E : Q] τ :E,→C                   p,v|p
                                                                              i
                                  X                                                                                  (10)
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
                                                                               log p           a(z)a(z/pi ) 2 ,       (11)
                1 i≥0                                  u                   p           i≥1 0
                                                                                                           z
                                 0≤j<a(pi u)

where mi,j (u) is the pivot of layer j at slot i over the base frequency u, defined in Section 5.
Pivots are first defined when the shift uwv /2 is rational, and are extended to real shifts by
the continuity statement of the pivot lemma of [E], Lemma 2.2, quoted in Appendix A. In
reciprocal frequency s = 1/z the profile is the sum of order wI on three intervals I = [lI , hI ]

                                                              6


listed below. With F (x) = x log x, F (0) = 0, Euler’s constant γ and Γ = γ + log(2π), the
archimedean forms are

        1X 2                                                  1 unordered                 ds ds′
                                                                   X               Z Z
   CP =     wI F (hI ) − F (lI ) − F (hI − lI ) − (hI − lI )Γ −            wI wJ                ′
                                                                                                   ,
        2 I                                                     2 I̸=J              I   J |s − s |

                       a(1/s)a(1/s′ )
              Z ∞Z ∞
          1
   D+ =                               ds ds′ .
          4   0   0        s + s′
                                                                                                  (12)

The pair term in CP carries sign +1 because the mark is constant. In D+ the reflection sign
of [E] is replaced by its upper value +1 throughout, which [E] permits since a ≥ 0. Finally
A = CP + D + .

Dictionary to [E]. [E] measures valuations by νv (p) = log p, so Rits valuations, weights and
pivot sums are ours multiplied by log p. With a constant mark a h(P ) dR = Rh(P ), and
P                  P      0           0
  v|p nv = 1 turns  v nv Cp (a) into C .

          notation of [E]                                      notation here
          νv , wv , Dv0                             ν log p, wv log p, Dv log p
          θ, slot s                                 ϑ, slot i
          hL (αv ), L                               Sv , L∞
          R(a), B(a), Γ0                            R = 23/18, B∗ = log(27/2), Γ
                                 0   1 0                               1 0
                          v nv (Dv − 2 Cp (a))         v nv Dv log p − 2 C
          P             P                           P
            v n v Gv =
          CP (a) with ϵIJ = 1, DP (a) with sign + 1 CP , D+
          AP (a) = CP (a) + DP (a)                  A = CP + D +
          excess ε of Theorem 3.3                   η
          ∆α (P ), Cp0 (a)                          ∆α (P ), summand of C 0
          Theorem 2.1, stable data                  (1)(a)
          Theorem 3.3, first assertion              (1)(a), P nonrational
          Theorem 3.3, second assertion             (1)(b)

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
                                G ≤ Rh(P ) + A/2 +            nv wv Sv log p.                     (13)

In case (a) this is (1), since max(Sv , −B∗ /2) = Sv for the positive flag heights in use. In case
                      ̸ P has mass (R + W + η)/2. No flag line is a mark, by Section 3, so this
(b) a rational line α =
mass Wα comes from flags alone and Wα = R + (W − Wα ) + η > R. Thus
                                                                                X
  G ≤ R∆α (P ) + A/2 − ηB∗ /2 ≤ Rh(P ) + Rh(α) + A/2 ≤ Rh(P ) + A/2 +               nv wv Sv log p,


                                                      7


because the flags on α contribute Wα h(α) ≥ Rh(α) and all other flag heights are positive. This
proves (13) in this case as well.
    Here is the complete evaluation of the upper forms in (13). In reciprocal frequency use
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

Section 8 verifies Φ < −.33454. Combining (9) and (13) explicitly,
           X                   X
                                   nv (Dv − wv Sv ) log p ≤ Rh(P ) + 21 (A + C 0 ) = R h(P ) + Φ .
                                                                                                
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

                                                      8


the bracket ratio is a unit evaluating to one. In particular ∂p = 1 for the chosen bracket. For a
polynomial over Zp vanishing on integral arguments, the sum of its formal derivatives times
their coefficients ∂s is integral. Indeed the value on brackets lies in ξAinf , and the value on lifts
vanishes modulo ξ 2 . In applying a quotient rule with a unit denominator an integral error is
therefore harmless.
    An unramified integer has integral coefficient by its simple residue equation. For a tame
extension of absolute index e0 we have

                      ν(∂ log x) ≥ −1,        ν(∂s) ≥ max(−1 + 1/e0 , ν(s) − 1)                  (14)

for nonzero x and integral s. The derivative of the Eisenstein polynomial of a uniformizer has
valuation 1 − 1/e0 . Apply the polynomial rule and expand integers in the uniformizer basis
over the unramified part. Factoring off a power of the uniformizer then gives the logarithmic
assertion.
    Write z = pi u, 1 ≤ u < p. At fixed u use one common column whose two entries in the flag
basis belong to T Ainf , T −1 Ainf , with T a bracket of valuation uwv /2. Such brackets exist when
uwv /2 is rational. All lower bounds proved below are continuous piecewise affine functions
of the shift, and the pivots at real shifts are defined in [E] as the continuous extension from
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
first inequality of (9). Since Ia(z) (wz) ≤ a(z)wz/2, the integral is at most wB∗ /2, and Sj > 0
gives the second inequality.

                                                       9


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
                           2     ≥1     close   D1 (L) = (L/2 − 29/72)/R
                           2     ≥1     any     D0 (L) = (L/2 − 3/8)/R
                           2     2/3    any     0
                           3      1     close   7/23
                           3     1/2    close   5/46
                           >3    ≥0     any     L/(2R)

Proof. At weight zero (9) permits any gv with Rgv ≤ min(Dv , 0). We bound Dv from below
word by word. A base frequency u ∈ [1, p) has slots z = pi u of order a(z), and       the word lists
these orders for i = 0, 1, 2, . . . while they are positive. The mass of a word is du/u2 over its
                                                                                   R

base interval, and slot i has weight p−i . The first pivot of the lowest slot is zero, since the row
is primitive and the lattice is A2inf . The second pivot of an order-two lowest slot is at least

                                                    10


min(0, ν(D0 )) ≥ −ℓ, by the reading y∗ + D0 y2,∗ found in the proof of Lemma 5.2. Upper slots
are bounded by Lemma 5.2, after discarding lower kernels where indicated, which only enlarges
the inputs. In a close chart ν(s0 − sp0 ) ≥ ν(s0 ) ≥ 1/2. The slot-by-slot table at two, for a close
chart, is

    word      u        mass i = 1, weight 1/2 i = 2, weight 1/4                 weighted total ≥
    121 [1, 9/8) 1/9              min( 21 , 1 − ℓ)    min(1, 2ℓ)        1      1             1
                                                                        2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ)
    12 [9/8, 4/3) 5/36            min( 21 , 1 − ℓ)                              1       1
                                                                                2 min( 2 , 1 − ℓ)
    22  [4/3, 2) 1/4             see Lemma 5.2                                  min(0, (2 − 3ℓ)/2)

The lowest slot contributes zero to the first two words and is included in the total min(0, (2−3ℓ)/2)
for 22. The slot i = 1 entries are the upper sums for the word 12 on slots 0, 1. The entry at
i = 2 for 121 is the upper pivot of the word 21 on slots 1, 2. Here imposing the first kernel only
restricts the inputs to the last two slots. For L ≥ 1 and ℓ ≤ L the rows give at least
                 1      1            1             1−L  1          1      1           1−L
                 2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ) ≥ 2 + 4 ,        2 min( 2 , 1 − ℓ) ≥ 2 ,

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

           word        u         mass i = 0, weight 1 i = 1, weight 1/3 weighted total ≥
            12      [1, 4/3) 1/4               0          min( 21 , 1 − ℓ)      1      1
                                                                                3 min( 2 , 1 − ℓ)
            21     [4/3, 3/2) 1/12           0, −ℓ         min(1, 3ℓ)          −ℓ + 31 min(1, 3ℓ)
            2       [3/2, 3) 1/3             0, −ℓ                                      −ℓ

For the ternary word 21, if 3ℓ ≤ 1 the upper pivot min(1, 3ℓ)/3 = ℓ exactly restores the lower
loss and the total is zero. If 3ℓ > 1 the total is 1/3 − ℓ. Hence the word 21 gives min(0, 1 − 3ℓ)/3,
and with its mass 1/12 the contribution min(0, 1 − 3ℓ)/36 ≥ min(0, 1 − 3L)/36. Adding the
other two words gives
                                                            
                                                            0 − 1 − 1 = − 7 ,            L = 1,
           1       1             1                  L        18   3     18
           12 min( 2 , 1 − L) + 36 min(0, 1 − 3L) − 3 =  1    1    1     5
                                                         24 − 72 − 6 = − 36 ,             L = 1/2.

For larger primes the words are 1, 2, 1 on [1, 4/3), [4/3, 4), [4, 9/2), and only the double interval,
of mass 1/2, costs at most L. Divide by R = 23/18 in each case. This gives 7/23, 5/46, D1 (L),
D0 (L) and L/(2R).


6     Calibration across orders
When 4/3 ≤ d0 /w ≤ (2c0 − d0 )/w ≤ 4, the outer intervals in Lemma 5.1 contribute w log(4/3)/2
and c0 /36 − w log(9/8)/2. Integrating the three middle pieces gives

                                                                             d20 (2c0 − d0 )2
                  RIj = w( 21 log X0 − Sj ) + 2w − 17c0 /36,        X0 =                      .       (15)
                                                                                   24w4

                                                     11


The derivative of the right side in w is 12 log X0 − Sj . The rational tests use P = 108 . For sixth
column g, the last column certifies the strict interval

                                 m∗ < 1016 (Ij − g/P ) < m∗ + 1.

                  c0    d0 j 1000w ⌊P log X0 ⌋              P Ij >              m∗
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
                5/2      1 0     1000                    45500000 8487828315462
                5/2      1 1      500                    19000000 5538694537921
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
                dk = P −1                             Gk = T − dk /k,    r = 12/n.             (16)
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

                                                 12


namely all rows except (2, 1, 0), (5/2, 1, 0) and (5/2, 1, 1), hold with margins between 0.29 and
9.70 units of 10−8 . The extremes in those units are approximately 0.2951839440 at (1, 1, 1) and
9.6958344678 at (8, 7, 0). The other three rows use .442, .455, .19, respectively. Their margins
in ordinary units are approximately 0.000430065385, 0.000848782832, 0.000553869454. The
fee estimate Φ < −.33454 has margin about 7.48554 · 10−6 . The dyadic bound in Proposition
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
Proposition 7.1. At p > 3 we can take λv ≤ 0 except at p | D (here p = d), where 9/46 suffices
on either fibre.

Proof. All extractions are tame here. With three local units the extractions are unramified over
the base, since on X also 1 − T04 = A/C is a unit. Equation (14) and Proposition 5.3 charge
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
Proposition 7.2. At three take λv ≤ L3 = 5/46.

Proof. The base is unramified at three. When U0 does not reduce to one, divide the second
coordinate by the first and subtract one. This chart is close since both cubic roots of unity reduce
to one. The derivative in U0 is ±ρ/(1−U0 )2 , and the two roots of unity have coefficient valuations
at least −1/2. Thus the chart coefficient has valuation at least min(−1/2, 1/2 + ν(∂U0 )).
Proposition 5.3 requires only ν(∂U0 ) ≥ −1.
    For three local units on X, the cubic right side cannot reduce to one since that would require
T0 ≡ −i. The fourth root is unramified over the base. On Y the exclusion follows from A/C
being a unit. Differentiating a cubic or sixth power at a unit loses at most one beyond the
base loss. If B or C is divisible on X, the cubic right side reduces to ±i. With V as above use

                                                 13


ν(∂V ) ≥ m/4 − 1, where m ≥ 5. On Y , logarithmic differentiation gives ν(∂U0 ) ≥ m/6 − 2,
where m ≥ 6. All these bounds suffice.
     Let A be divisible. On the half of X over T0 ≡ ±1, the cube of U0 has depth m in a tame
field. Thus ν(∂U0 ) ≥ m/3 − 2, again sufficient. On the two remaining quarters and both halves
of Y we have (ηU )3 = 1 + q1 , η = (−1)j , ν(q1 ) = m, with right side in a tame field. On Y this
follows by lifting the two simple square roots of 1 − A/C. The substitution x = (ηU − 1)/ρ gives

                                       x3 − ρx2 − x = q1 /ρ3 .

Indeed (1 + ρx)3 = 1 + 3ρx + 3ρ2 x2 + ρ3 x3 , and 3 = −ρ2 turns this into 1 + ρ3 (x3 − ρx2 − x).
Modulo ρ the left side is x(x−1)(x+1), with three simple roots in F3 , and ν(q1 /ρ3 ) = m−3/2 > 0
since ν(ρ) = 1/2 and m ≥ 5. Lift the simple root reducing to zero by Hensel’s lemma. As the
derivative there is −1, a unit, the lifted root has depth exactly ν(x) = ν(q1 /ρ3 ) = m − 3/2, and
it lies in the tame field generated by ρ and q1 . The roots reducing to ±1 correspond to the
rotations ω ±1 ηU of the same cube root, so rotating by the cube roots of unity accounts for the
other roots in the same tame extension. Now ηU − 1 = ρx has valuation 1/2 + (m − 3/2) = m − 1.
Choose the flag parameter τ with τ 3 = η = (−1)j obtained by the same rotation, so that
ν(U − τ ) = m − 1 for each of the three rotated roots. The ingredients of (7) are

           ν(U − τ ) = m − 1,      min(0, ν(U )) = 0,    ν(ρ) = 12 ,   e(U ) = e(τ ) = 1−j
                                                                                        2 ,

since 1 − U has valuation at least 1/2 when η = 1 and is a unit when η = −1. Hence the
contact is c0 = m − 1 + 1/2 − (1 − j) = m − 3/2 + j. The chart belongs to the same tame field
after including the roots of unity. In forming it, the determinant and the two normalizations
contribute 1/2 − e(U ) − e(τ ) to the valuation of U − τ . Applying (14) to the resulting chart
gives ν(∂ log s0 ) ≥ −1 and d0 = c0 − 1. In summary

                    c0 = m − 3/2 + j,        d0 = c0 − 1,        e(U ) = (1 − j)/2.

Start at five with the tests at 7/2, 9/2. Increment by Lemma 6.1. For J3 = (.99465213 +
.61121364)/4 the resulting upper bounds on X, Y , respectively, are

                           5T + 5/92 − 1/8 − J3 ,       10T − 1/4 − 2J3 .

Here 1/8 and 1/4 come from the mean correction. The type-zero quarter of X has e(U ) = 1/2,
and the two quarters over T0 ≡ ±1 together cost at most 5/92. Both bounds are below 5/46.

7.3    The dyadic prime
For integral x and nonzero y in the base or an unramified extension use ν(∂x) ≥ −J, ν(∂ log y) ≥
−L, where J = 0, L = 1. Indeed the base is unramified and we can remove an integral power of
two before differentiating. Independently ν(∂i) ≥ −1.

Logarithmic factoring in Ainf . The dyadic depths below are read off by factoring brackets
out of algebraic lifts. For nonzero z in the base or an unramified extension, the lift satisfies

                          zb ≡ ⟨z⟩ + ξ∂z = ⟨z⟩ 1 + ξ⟨z⟩−1 ∂z       (mod ξ 2 ),
                                                               


so after factoring out the bracket ⟨z⟩ the coefficient of ξ evaluates to ∂ log z, of valuation at least
−L. For a product s of such factors and of integral units, the product rule gives ∂ log s as the
sum of the logarithmic derivatives of the factors up to integral terms. Hence ν(∂ log s) ≥ −L
whenever each factor satisfies this bound, and a chart s0 of exact valuation c0 obtained in this
way has ν(∂s0 ) = c0 + ν(∂ log s0 ) ≥ c0 − L. This is the meaning of factoring logarithmically
below. It gives d0 = c0 − L.

                                                  14


Proposition 7.3. The bounds on λv at two are L2 = 7/92 on X and L2 = .241 on Y .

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
Use D1 (max(1, 1 + L′ − m/4)). Take L′ = J at zero and L′ = L otherwise. Either m = 0 or
m ≥ 5, so the argument is at most one, giving the desired 7/92.
    The fibre X when m = ν(A) ≥ 5. Construct a fourth root t0 = 1 + 2z by lifting

                                 z + 3z 2 + 4z 3 + 2z 4 = −A/(8C).

The derivative reduces to one. Lift zero to obtain ν(z) = m − 3 with 1 + z a unit. Over T0 = ±t0 ,
b2 = 1, ν(U0 ) = (m − 3)/3. Factoring the cubic right side gives ν(∂ log U0 ) ≥ −L. This half
costs zero since m ≥ 5 gives loss at most 2/3.
    For T0 = ηit0 , η = ±1, we have b2 = 1/2 and

                                                   i(1 + z) − ηz
                                   U 3 + η = −2z                 .
                                                   1 + 2z(1 + z)

Both entries of the fraction are units, with coefficient loss at most L. The factor −2z has
logarithmic loss at most L. Choose τ 3 = −η reducing to U . The two other factors of
U 3 + η = (U − τ )(U − ωτ )(U − ω 2 τ ) are units with loss at most L by simple cubing, since
1 − ω is a unit at two. Hence ν(U − τ ) = ν(2z) = 1 + (m − 3) = m − 2. The flag chart is
U − τ times an unramified unit divided by a unit linear expression in U . At two ν(ρ) = 0 and
e = 0 in (7), so c0 = m − 2. Factoring out ⟨2z⟩ as above, every factor has logarithmic loss at
most L, so d0 = m − 2 − L. The average correction is 1/4. Start at five with (3, 2), giving
5T − 1/4 − (.82082528 + .35414709)/4 < 7/92. Lemma 6.1 pays for the increments.
    The fibre Y . There is no dyadic correction. When A is a unit and m = 0, all three terms
are units and y = −B/C is a unit of the base with ν(∂y) ≥ −J. Differentiating the sixth power
equation U 6 = y gives

                 6U 5 ∂U = ∂y,       ν(∂U ) ≥ ν(∂y) − ν(6) − 5ν(U ) ≥ −J − 1,

up to an integral error, since U is a unit and ν(6) = 1. So loss 1 + J suffices. For m > 0,
use compatible power brackets again and write U06 = y with ν(y) = m and ν(∂y) ≥ m − L.
Then ν(∂U0 ) ≥ m − L − 1 − 5m/6 = m/6 − 1 − L, a coefficient loss at most 1 + L − m/6. Use
D0 (1) = 9/92 < .241, since m ≥ 6 in the positive case.

                                                 15


For m = ν(A) > 0 we have m ≥ k. Write U 3 = η(1 + 2z) with z + z 2 = −A/(4C), lifting
the root reducing to zero of depth m − 2. For each of the two signs choose the unique τ 3 = η
with τ ≡ U in the residue field. In the factorization of U 3 − η = 2ηz, the two factors away
from U − τ are units. They have logarithmic loss at most L by the polynomial rule for the
simple cube, since 1 + 2z is a unit in an unramified extension of the base. Dividing by these
factors and passing to the flag chart gives two halves with c0 = m − 1, d0 = m − 1 − L. In an
unramified base m ≥ k. Calibration at order k − 1 gives

                     2mGk − 2((m − 1)T − dk−1 ) ≤ 2(T + dk−1 − dk ) < .241.

The successive differences of the debts are largest at the first step, giving the strict bound
uniformly.


8    Strict comparisons and their arithmetic
Proof of Theorem 1.2. Put Up = (1 + ⌊P log p⌋)/P with P = 108 , and put PD = {p > 3 :
p prime, p | D}. Define
                                                                                   X
                                                                  9
                   BD (k) = Fn − .33454 + L2 U2 + (1/4 + L3 )U3 + 46                      Up ,
                                                                                   p∈PD
                                                                                                 (17)
                                BD (k)
                    Hd (k) =              .
                             r(Gk − 1/12)

Here PD = {d} in every row. Average Proposition 4.1 over the marks, use Lemma 3.1 and move
the mean corrections to the left. At each place the resulting mean gain is rGk ν(A) − λv . All
choices are trivial at good places away from ABC. Propositions 7.1, 7.2 and 7.3 and (6) give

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

At the five absolute discriminants the floors in order are

                   313549421, 343398720, 407753744, 441884060, 467282883.

For 4/3, 9/8, 3/2 they are 28768207, 11778303, 40546510. Use lower endpoints for positive log
coefficients and upper endpoints√ for negative coefficients when lower bounding a gain. The
Lean calculation first brackets 3 at six decimals, then brackets the cube roots of the two

                                                     16


rational upper arguments and the positive cubic roots for those rounded inputs at five decimals.
The program bisects and checks the adjacent integers at each cubic step. For logarithms
it rounds each series term down at scale 1013 , allowing thirteen units plus one for the tail.
Every upper logarithm on this grid is the certified floor plus one. For F12 , take the floor of
P log(2.50061 · 1.98681), divide by four with integer truncation, add one and divide by P . For
F6 use the same rule with log 2 and divisor two. For B∗ /2 divide the floor for 27/2 by 200000
with truncation, add one and divide by 1000. The independent integration in Python cuts the
intervals of Lemma 5.1 at every intersection and uses a log(v/u) + b(1/u − 1/v) for an active
numerator az + b on [u, v].
    For the spectral constant use γ > 100 j=1 1/j − log 100 − 1/200. Indeed the corresponding
                                        P

sequence of lower bounds increases to γ by the strict trapezoid inequality for 1/x. Machin’s
identity follows from the addition law for tangents with angles in the first quadrant. Using
eight and five terms respectively of the alternating series for 16 arctan(1/5) − 4 arctan(1/239)
gives π > 3.1415926. Consequently Γ > 2.41508, which in Section 4 yields the asserted strict
fee estimate.
    Substitution into (17) now gives the grid certificates

                 h − 10−5 ≤ Hd (k) < h < b · .69314718,             (b − 1)U2 ≤ Hd (k)         (18)

for all 20 entries. The exact rational values are in verify/results.txt. Set Q∗ = 460000,
a = 300000P Q∗ BD (k), d′ = rQ∗ (9605000k − 3P dk ). Then 105 Hd (k) = ak/d′ . The program
constructs 105 h = ⌊ak/d′ ⌋ + 1 and b = ⌊Hd (k)/U2 ⌋ + 1, and checks (18). These rounding
statements concern the rational comparison. In particular sd is calculated from this rule at six.
The dyadic charges .241 and .336 use the same operation at scale 1000 on 2(T + d5 − d6 ) and
8T − (.82082528 + .35414709)/2, respectively.
    Finally the least prime ideal norm q is two at 23, 31 and three at 59, 83, 107. A k-full nonunit
has absolute norm at least q k , so 2H ≥ k log q. Put lq = ⌊P log q⌋/P . We obtain

                2Hd (N + 1) < (N + 1)lq ,          (j − 1)Hd (j) < C       (5 ≤ j ≤ N ).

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

where b = |B|/M, c1 = |C|/M . Use L′2 = .336.


                                                   17


Proof. We record the changes to Section 7. For p > 3, when B or C has order five the new
coefficient loss (1 − m/6)+ is 1/6 for e = 1 or 7/12 for e = 2. The excess over the allowances
zero and 1/2 is m/30. Its cost is m/(60R) = 3m/230 by Proposition 5.3. For A divisible at
a ramified prime, start the two halves at two and increment to m ≥ 5/2. The loss is at most
4T − (.442 + .12001123)/2 < 9/46. The unramified case uses the order-five calibration directly.
    At three with order five on B or C, the bound ν(∂U0 ) ≥ m/6 − 2 gives chart loss at most
2/3 in our unramified fields. The excess over 1/2 is m/30. Each double slot costs at most the
extra m/30 in its lower bound, as seen in the ternary word table with the actual loss ℓ. More
explicitly the 12 upper sum decreases by at most the increment, the 21 weighted total has slopes
zero and minus one, and the isolated double slot has slope minus one. Their double-slot mass is
1/12 + 1/12 + 1/3 = 1/2. This gives the same extra charge. The argument when A is divisible
at three already starts at m = 5.
    At two with A a unit, use D0 (7/6) = 15/92 when a term is divisible and D0 (1) otherwise.
With A divisible the simple lifting of z still applies. Start at four with (3, 2) and increment to
m ≥ 5. This costs at most 8T − (.82082528 + .35414709)/2 < .336. We need no extra charge at
two. Summing the nonnegative charges over all places above primes of exact fifth order gives
the displayed E5 term by the local weights of (6). Use the exact archimedean mean for Y .

    Now suppose a unit occurs. If M ≤ 2ud the unit search applies. Otherwise H > 13 since
ud ≥ 27. One of B, C is a unit, so E5 (B) + E5 (C) ≤ H and the smaller normalized cube root
is M −1/3 < 1/512. Bound the infinite term by F ′ = (1 + ⌊P log(513/512)/2⌋)/P = .00097562.
Write B ′ for the resulting constant budget before the E5 term. Then
                                               B′
                           H < Ud =                        < ud l2 .
                                      2(G5 − 1/12) − 3/230
Every denominator is positive. The fractions of Theorem 1.1 follow by substitution. We set
ud = ⌊Ud /U2 ⌋ + 1, checking the strict upper comparison with l2 as at (18). This contradiction
proves the unit exclusion. The example Q5 Q̄5 already shows why the class congruence alone
cannot remove the fifth-order charge for general entries.


10     Exact enumeration
                                                                              1/5
For either inclusive search exponent w = sd , ud put B0 = 22w and L = ⌊B0 ⌋. Every prime
ideal dividing a term has norm at most L. The unit ideal is included with generator one. The
general search uses sd equal to the binary endpoint for order six. The limits themselves are
integers. No truncation of real coordinates occurs.

10.1    Prime ideals in all three classes
Use the orientation of Proposition 2.1 and write j(i) ∈ {0, 1, 2} for the least residue of −i
modulo three. For a prime ideal P of class i store its norm and a generator g of P Qj(i) . For
degree one, sieve all rational primes p ≤ L. For each i = 0, 1, 2, put j = j(i) and enumerate

                       g = a + bθ,      Ng = pq j ,    a − ub ≡ 0 mod q j

using b > 0 or b = 0, a > 0. The congruence is void for j = 0, tests membership in Q for j = 1
and uses the proved square basis for j = 2. Thus (g)Q−j is integral of prime norm and has class
i. Conversely each required prime gives one record up to sign, since (g) = P Qj has exactly two
generators. This bijection includes p = q. For instance Q gives γ with class one and Q̄ gives q
with class two.                      p
    Scan db2 ≤ 4q j L and |a| ≤ ⌈2 q j L⌉. Indeed completing the square in b gives a2 ≤
(1 + 1/d)Ng. Check the number of records against the splitting symbol, the opposite classes

                                                18


of split pairs and the zero class at ramification. For inert p with p2 ≤ L append a record of
generator p, norm p2 and class zero.

10.2    Multiplication and independent counts
Order the prime ideals by norm, breaking ties in a fixed order. The node for I stores (n, x, i)
with n = NI, i = c(I), (x) = IQj(i) . Begin at (1, 1, 0). For every later prime record (v, g, h)
with nv 5 ≤ B0 , multiply repeatedly by that prime. The one-step update is

                                                                             j(i) + j(h)
                                                                                       
                                         ϵ
                 (n, x, i) 7−→ (nv, xg/γ , (i + h) mod 3),                ϵ=             .
                                                                                  3

This follows from Q3 = (γ). Division is exact, with

                                a + bθ   a(u + 1) + cb + (bu − a)θ
                                       =                           .
                                  γ                 q3
The program checks both remainders and multiplies back. Recurse after every exponent at
least five within the budget, advancing past the chosen prime. No nonzero class is pruned.
Factorization gives a unique path to each admissible ideal. Emit only nodes with i = 0, taking
the sign with (a, b) > (0, 0) lexicographically. Adjoining negatives now gives exactly all allowed
entries.
    An independent count groups primes over each rational prime. In Z[z]/(z 3 −1) the coefficient
at norm exponent e ≥ 5 for split p is
                                             X
                                                            z (2j−e)i ,
                                      j∈{0,e}∪{5,...,e−5}

where i is the class on one side. The middle range is empty for e < 10, and the value is
independent of orientation. The verifier detects i = 0 by representation of p by (3). In the
other case either sign works. At ramified primes use one choice, and at inert primes use powers
(p2 )e , e ≥ 5, with trivial class. In each case exponent zero is also allowed. Expansion to B0
requires only pairs (A, B) representing A + B(z + z 2 ), with product

                         (A, B)(C, D) = (AC + 2BD, AD + BC + BD).

The constant coefficient gives the principal multiplicity at each norm.
    To check the compiled list, require the prescribed sign, distinct coordinate pairs and these
exact norm multiplicities. At split p the smaller prime ideal order equals the exponent in
gcd(a, b), since (p) is the product of the two primes. Thus also test that outside d every positive
content exponent is at least five. This test and the norm multiplicities warrant a qualification.
If the smaller order is positive and at least five, the larger one is large enough too. If it vanishes,
the entire exponent is on one side. At ramified primes and inert primes the norm alone gives
the order. Consequently each checked element really is full, and distinctness up to sign and the
independent counts prove completeness. For an explicit false positive from norm alone take qγ 2 .
Its norm is q 8 and its split orders are one and seven.

10.3    Joining three lists
Use the degree-one primes at two and three as mask positions. For Pp,r , the bit of x = (a, b) is
set exactly when a + br ≡ 0 mod p. In a primitive sum the three masks are pairwise disjoint.
Every bit over two is set somewhere because three nonzero residues in F2 cannot sum to zero. For
d > 31 two is inert, so there is no such bit. Enumerate sorted triples of nonempty buckets with
repetitions satisfying these restrictions. For each triple, take as target the mask h maximizing


                                                   19


bucket size times P ∈h (NP )5 , breaking ties by mask. This choice only affects time. Call the
                   Q

other masks i, j in increasing order of the same score and tie rule.
    Every target z lies in P 5 for each set bit in h. For a split prime, lift r to r′ modulo p5 by
trying all lifts. The derivative is a unit. The key is a + r′ b mod p5 . Its kernel is P 5 , since the
quotient has size p5 , and products of five elements of P vanish there. Concatenate residue keys
by mixed radix. The empty key is zero. Thus x + y + z = 0 requires matching keys of x, −y.
Use the canonical sign on x and both signs on y, z. This suffices by simultaneous negation, even
for equal buckets.
    For the remaining lookup use the additive hash

                       f (a, b) = 9e3779b116 a + b5297a4d16 b (mod 232 ).

Group by low bits, choosing the target group with index −f (x) − f (y) reduced to these bits.
Within that group index −f (z) by a prefix of its high bits. A bit vector checks the prefix, and
a linked list holds every target in each block of 32 prefixes. A zero sum necessarily selects its
own group, bit and block. Check both coordinate equations on every candidate in the block.
Collisions can only increase the work. Apply the minor test to x, y on every hit. No conjugation
quotient or floating point comparison enters this search.
    The separate unit search fixes the first entry as one by permutation and a common sign
change. For each canonical generator x, try both y = x, −x, and look for the canonical sign of
−1 − y in the sorted list by binary search. The zero vector is absent. This is exhaustive for the
larger unit windows.

10.4    Sizes and safety
The columns count prime ideals, all full ideals, principal ideals, ideals of class one, probes, exact
sums and primitive occurrences, respectively, after the field and window columns. Class two
has the same size as class one by conjugation. The first block gives the general joins and the
second the unit searches. These are counts before identifying symmetries.

               d w primes           all   class 0     class 1     probes sums prim.
             23 31       709   286326      95678       95324     594865    83          0
             31 33      1169   358908     120044      119432   18028755 5367           0
             59 36      2424   467764     157472      155146 1596953693 47511          0
             83 38      3982   529983     179065      175459 2060570016 42628          0
            107 39      5139   515437     174913      170262 1950729464 40963          0
             23 34      1470 710669 237311 236679                 474622        0      0
             31 36      2414 888187 296871 295658                 593742        0      0
             59 41      8398 2111266 708472 701397               1416944        0      0
             83 43     13848 2353530 792654 780438               1585308        0      0
            107 45     23026 3032315 1023289 1004513             2046578        0      0

    Here B0 ≤ 290 , L ≤ 218 . Before removing γ the norm is at most q 4 B0 by the budget check
before each multiplication. Thus all element coordinates have magnitude below 250 by (3). The
64-bit signed sums, negations and evaluations at roots below 243 are safe. Products, norms,
divisions and minors use signed 128-bit arithmetic, with intermediate magnitudes below 2110 .
In the prime scan 4q j L ≤ 36 · 218 , and even the first failing squared index fits in signed 32
bits. Modular powers use widened products. Mixed-radix keys are below 610 , since at most two
primes occur over each rational prime. The table size is capped by 227 and group indices fit in
32 bits. Even 163 mask triples, each with twice the square of the largest list size as a probe
bound, fit in 64 bits. The 32-bit hash and the 64-bit sum of principal norms deliberately use
unsigned wraparound. The latter is a diagnostic only. This completes the finite assertions.

                                                 20


11     Verification boundary
The proof has three distinct dependencies. The elementary number field arguments, uses of ideal
theory, local coefficient estimates and integrations are mathematical arguments in this paper.
The analytic input (S) is conditional. The finite negative result depends on the exhaustive
programs and their coverage proof in Section 10.
    The Lean 4.36.0 kernel checks arithmetic of the integral basis, a reduction of all nonzero
integral ideal predicates, the three class representatives, an explicit isomorphism of their quotient
with Z/3Z, surjectivity of squaring, conjugation, and (5) for arbitrary lists of prime ideals. It
checks the small root classes, both products in Proposition 2.1, the square membership test,
the equivalence of the minor test and a Bézout relation, and the two-unit exclusion. It checks
the finite ordering calculation, the numerical inequality in the Minkowski argument, integer
series bounds, numerical pivot inequalities, strict decrease including the unbounded tail, the
comparison grids and the final implications about triples.
    The kernel does not construct the ambient fields, prove general ideal factorization, the
disc theorem, the form correspondence or the spectral input, identify series with real logs,
or execute the large joins. The classification implications take the analytic height bounds
and the finite exclusions as explicit premises. The integer verifier recomputes the constants,
counts and search. A separate SymPy and mpmath calculation checks the formulas, directed
endpoints, oriented classes and counts with exact arithmetic and 80 decimal digits of working
precision. Only the rational checks are used for directed comparisons. The accompanying
STATEMENT_CONCORDANCE.md locates each claim and lists the assumptions for its verification.


A     Theorems 2.1 and 3.3 and Lemma 2.2 of [E]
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

A.1    Data of Section 2.1 of [E]
Let E/Q be finite Galois of degree e. For finite places v | p put nv = [Ev : Qp ]/e, νv = − log | · |v ,
νv (p) = log p. Fix L ∈ SL2 (R). For a nonzero row x ∈ E 2
                                      1 X                       X
                    h(x) = h([x]) =             log ∥τ (x)L∥2 −   nv min νv (xi ).
                                      e τ :E,→C                 v
                                                                      i


At each v a flag basis αv , βv is the pair of rows of a matrix in GL2 (Z). The first row spans the
target line, which receives a real weight wv ≥ 0, nonzero at finitely many v. The order profile a
is a nonnegative integer-valued step function of compact support in (0, ∞), and where a(u)R > 0 a
mark P (u) ∈ RP1 (E) is prescribed by steps. With dB(u) = du/u, dR(u) = du/u2 , B(f ) = f dB
and R(f ) = f dR, the line [αv ] receives mass nv wv , and a(u) dR(u) is distributed equally
among the Galois conjugates of P (u).


                                                  21


The data are stable   if the accumulated mass on every line in P1 (E) is at most
       1 P
                          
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
                                                     X          X
                                   Dv0 =                               ms,j (u) dR(u),
                                            [1,p) s      0≤j<as
                                                      XZ ∞
                              Cp0 (a) = (log p)                    a(z)a(z/pk ) dR(z),                      (E2.2)
                                                k≥1 0

                                   Gv = Dv0 − 12 Cp0 (a).

Partition the marked frequencies into intervals I of constant order aI and mark PI , and put
TI = sup I/ inf I, Γ0 = γ + log(2π), H(T ) = (T log T − (T − 1) log(T − 1))/(T − 1). Let ϵIJ = 1
if PI = PJ and −1 otherwise. The reflection sign η(u, u′ ) is −1 if P (u′ ) = cP (u) for every
complex conjugation c on E, and +1 otherwise. Then
                                                                                               dB dB ′
                              X                                        X                   Z
                CP (a) = 12        a2I R(I) H(TI ) − Γ0 − 12
                                                               
                                                                               ϵIJ aI aJ             ′
                                                                                                        ,   (E2.3)
                              I                                                            I×J |u − u |
                                                                       {I,J}
                                                a(u)a(u′ )
                              ZZ
               DP (a) = 14         η(u, u′ )               dB dB ′ .                                        (E2.4)
                                                 u + u′
In reciprocal frequency s = 1/u an interval I becomes [l, h] and R(I)H(TI ) = F (h) − F (l) −
F (h − l) with F (t) = t log t.

A.2     The two theorems and the pivot lemma
       Theorem 2.1 of [E] (Absolute spectral height inequality). For any finite Galois
       E/Q, any L ∈ SL2 (R) and stable data of flags, weights, orders and marks as above,
              X                                  Z
                                                     a(u)h(P (u)) dR(u) + 21 CP (a) + DP (a) .
                                                                                                       
                   nv Gv − wv h(αv ) ≤
               v


Immediately after the theorem [E] adds One may always use +1 throughout Equation (2.4),
since a ≥ 0.
       Lemma 2.2 of [E] (Pivots). In Equation (2.2) every pivot exists and has a
       continuous extension to real shifts. The sum of the pivots weighted by p−s at u is
       independent of their admissible order. The gains are well defined and vanish outside
       finitely many places.

                                                           22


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
                 G≤       a hL (P ) dR + 12 AP (a) +        nv wv max{hL (αv ), −B/2}.     (E3.8)
                                                       v

      More generally, suppose a line α of mass (M + ε)/2, with ε > 0, is distinct from all
      marks. Then α is rational and, even allowing rational marks,
                                       Z
                                  G≤       a ∆α (P ) dR + 12 AP (a) − 12 εB.               (E3.9)


A.3    Line-by-line derivation of (S)
Take L = L∞ , the profile a of Section 4 and a constant mark P = [x].

  1. Units. Here ν = νv / log p. The weight of [E] is wv log p, the shift u(wv log p)/2 is log p
     times our shift uwv /2, and every pivot of [E] is log p times ours. Hence Dv0 = Dv log p, the
     scalar Cp0 (a) is the summand of C 0 at p, and v|p nv = 1 gives G = v nv Dv log p − 12 C 0 ,
                                                     P                      P

     the left side of (1). Shifts in (log p)Q are our rational shifts.

  2. Heights. With νRv = ν log p the height of [E] at L∞ is h of (10), so h(αv ) = Sv . For a
     constant mark a h(P ) dR = R(a)h(P ) = Rh(P ) with R = 23/18, and B(a) = B∗ =
     log(27/2).

  3. Masses. The flag line [αv ] has mass nv wv log p, the marks have total mass R, and
     M = R + W . Stability is the condition that no line has mass greater than (R + W )/2.

  4. Archimedean forms. The mark is constant, so ϵIJ = 1 and CP (a) is CP of (12) by the
     reciprocal-frequency identity above. Replacing η(u, u′ ) by its upper value +1, as permitted
     after Theorem 2.1, turns DP (a) into D+ ≥ DP (a) after the substitution s = 1/u. Hence
     AP (a) ≤ A = CP + D+ .


                                                       23


5. Case (a) of (1), stable data. Theorem 2.1 and h(αv ) = Sv ≤ max(Sv , − 12 B∗ ) give (1)(a).

  6. Case (a) of (1), P nonrational. This is (E3.8) with B = B∗ , the weight wv log p and
     AP (a) ≤ A.

  7. Case (b) of (1). A rational line α ̸= P of mass (R + W + η)/2 is a line of mass (M + ε)/2
     with ε = η, distinct from the mark. Then (E3.9) reads G ≤ R∆α (P ) + 12 AP (a) − 12 ηB∗ ,
     which gives (1)(b). The local term of ∆α (P ) is νv (det(α, x)) − mini νv (xi ), that is log p
     times the summand of (10), and (E3.5) is the bound ∆α (P ) ≤ h(P ) + h(α).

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


                                               24
