# Primitive k-full sums in five real quadratic PIDs beyond norm-Euclidean division

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/](https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/ARR-2026-1RH08ZP24J8W7BVE-v1.pdf](https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/ARR-2026-1RH08ZP24J8W7BVE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1RH08ZP24J8W7BVE` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Mathematics, Formal verification
- **Keywords:** k-full numbers, Beal conjecture, real quadratic fields, principal ideal domains, Euclidean minimum, Minkowski bound, fundamental units, unit equations, height bounds, spectral height inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.55/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261rh08zp24j8w7bve.v1](https://n2t.net/ark:/77985/a1arr20261rh08zp24j8w7bve.v1)

## How to Cite

> Lluis Eriksson (2026). Primitive k-full sums in five real quadratic PIDs beyond norm-Euclidean division. AIRR.SCIENCE, ARR-2026-1RH08ZP24J8W7BVE (v1). https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/

```bibtex
@article{arr_2026_1rh08zp24j8w7bve,
  author  = {Lluis Eriksson},
  title   = {{Primitive k-full sums in five real quadratic PIDs beyond norm-Euclidean division}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1RH08ZP24J8W7BVE (v1)},
  url     = {https://airr.science/papers/ARR-2026-1RH08ZP24J8W7BVE/},
}
```

## Abstract

We classify primitive signed sums of three nonzero algebraic integers of sum zero in the five real quadratic principal ideal domains of fundamental discriminants 53, 56, 61, 69 and 77 (squarefree radicands 53, 14, 61, 69 and 77), none of which is norm-Euclidean, through multiplicative height 2^41, where every positive prime ideal order must be at least k. Modulo permutations and one common unit, exactly two classes occur at order five: one with two unit entries in Q(sqrt(14)) (D = 56) and one with no unit entry in Q(sqrt(69)). Neither survives at order six, no class occurs for D = 53, 61 or 77, and all-unit triples are excluded unconditionally at every height. Assuming hypothesis (S), derived line by line in Appendix A from the unrefereed external preprint [E], no class exists at any height for k >= 6, and the two-unit classification at order five holds at every height. At order five with at most one unit, five explicit height intervals 2^41 < M < exp(H_D(5)) remain open. Minkowski's bound supplies principality, Bezout reduction and unit balancing replace norm-Euclidean division, and a finite calculation with the action of the fundamental unit proves the exact Euclidean minima 9/7, 5/4, 1611/1525, 25/23 and 19/11, each greater than one. An exact signed 128-bit C++20 join over 31,927,705,083 pairs (with Python checks of all 3,489,733 anchors, 59/59 pytest -W error, and an independent SymPy/mpmath check) and a pure-Init Lean 4.36.0 development (106 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) verify the Euclidean minima, the small prime ideal calculations, rational bounds, calibration inequalities, unit calculations and explicit witnesses. The top-level Lean theorem classified takes the spectral implication and exhaustive enumeration as explicit premises.

## Full Text

AIRR.SCIENCE · ARR-2026-1RH08ZP24J8W7BVE v1 [Number Theory] 17 Dec 2026


                                                                                      Primitive k-full sums in five real quadratic PIDs
                                                                                              beyond norm-Euclidean division
                                                                                                                    Lluis Eriksson


                                                                                                                        Abstract
                                                                                   For fundamental discriminants 53, 56, 61, 69, 77, consider triples of pairwise coprime
                                                                               nonzero algebraic integers with sum zero. Require every positive prime ideal order to be at
                                                                               least k. Through absolute multiplicative height 241 we find two classes
                                                                                                                                                    √ at order five, modulo
                                                                               permutations and √  common   units. One   has two unit entries in Q(  14). The other has no
                                                                               unit entry in Q( 69). Neither survives at order six.
                                                                                   Assuming a spectral height inequality from the unrefereed external preprint [E], we
                                                                               exclude every order at least six at all heights and complete the two-unit classification from
                                                                               five. We give the remaining open intervals at order five. Minkowski’s bound supplies
                                                                               principality. A separate finite calculation with the action of the unit proves all five exact
                                                                               Euclidean minima, each greater than one. Lean 4.36.0 verifies these minima, the small prime
                                                                               ideal calculations, rational comparisons and explicit witnesses. Its classification theorem
                                                                               takes the spectral implication and exhaustive enumeration as premises.


                                                                          1    Introduction and classification
                                                                          The sixteen norm-Euclidean real quadratic fields [L, Section 4] form the setting of [F, G, J].
                                                                          We take the first five principal rings beyond that list, in order of fundamental discriminant. Up
                                                                          to 77 the only further positive fundamental discriminants of quadratic fields are 40, 60, 65, as
                                                                          one sees by testing squarefree radicands. Each has a prime of norm two, but neither sign of two
                                                                          is a norm of an integer,√ since the norm reduces to a square modulo five. At discriminant 56,
                                                                          Harper proved that Z[ 14] is Euclidean [H]. Its absolute norm still fails as a division function.
                                                                          We separate two issues that norm division can obscure. A generator of a two-generated ideal
                                                                          gives exact coprime coordinates. A unit then balances the embeddings without changing any
                                                                          ideal order. Both operations preserve the height √ used below.
                                                                              Let D run over 53, 56, 61, 69, 77, put K = Q( D), t = D mod 2, c = ⌊D/4⌋, and write
                                                                                                 √
                                                                                       θ = (t + D)/2,          OD = Z[θ],      θ2 = tθ + c,      (a, b) = a + bθ.

                                                                          A triple T = (X1 , X2 , X3 ) has nonzero entries in OD , sum zero and (Xi ) + (Xj ) = OD for
                                                                          i≠ j. It is k-full if every positive ordp Xi is at least k. We work modulo permutations and
                                                                          multiplication by one common unit. We do not quotient by conjugation. For the two embeddings,
                                                                          the first with positive square root, define
                                                                                                                                p
                                                                                               Mi = max |σi Xj |,       M=       M 1 M2 ,     H = log M.                       (1)
                                                                                                        j

                                                                          All logarithms are natural. Primitivity makes every finite maximum one. The change in the two
                                                                          logarithms under a common unit cancels, so H is the absolute projective height in logarithmic
                                                                          form.


                                                                                                                            1


Conditional input (S). We assume the absolute spectral height inequality [E] and use its
unrestricted-weight consequence [W-stability], Theorems 2.1 and 3.3 of [E]. Only the following
specialization is used. Let E/Q be finite Galois, P = [x] ∈ P1 (E) a point, and at finitely many
finite places v | p of E let αv be a rational flag line of height Sv carrying weight wv log p ≥ 0.
           P
Put W = v nv wv log p. The mark P has mass R, shared equally by its conjugates, and the
line αv has mass nv wv log p. Then
                                                  
                                                  Rh(P ) + P nv wv max(Sv , − 1 B∗ ) log p,    (a)
   X                                                         v                           2
        nv Dv log p − 21 C 0 ≤ 21 (CP + D+ ) +                                                        (2)
                                                  R∆ (P ) − 1 ηB ,                             (b)
    v                                                α       2   ∗


where (a) applies when no line has mass greater than (R + W )/2 or when P is not rational,
and (b) applies when a rational line α ̸= P has mass (R + W + η)/2 with η > 0. Every
term is an explicit real number. The profile constants R, B∗ , the quadratic forms CP , D+ with
the upper reflection sign, the scalar contact C 0 , the heights h, Sv , the determinant contact
∆α (P ) ≤ h(P ) + h(α) and the pivot integrals Dv , defined at rational shifts and extended by
continuity, are written out in (7), (8) and (9) of Section 4. That section also gives the dictionary
to the notation of [E], and Appendix A quotes the exact statements of Theorems 2.1 and 3.3 of
[E] and of its pivot lemma and derives (S) from them line by line. Neither the finite enumeration
nor the all-unit result depends on this hypothesis. We use the twelve-mark construction of [B]
and the normalization and profile conventions of [R, K, Q, F]. The two real means and the
pivot estimates follow [F]. We adapt the local estimates and enumeration of [G, J], including
the larger dyadic different at 56 and both odd ramified primes at 77. All arguments needed
here are given below.

Theorem 1.1. For k ≥ 5 and M ≤ 241 , retain exactly the following rows with m ≥ k. Here
m is the smallest positive prime ideal order among the terms. The coordinates for M 2 are
evaluated at the first embedding.

                       D             X1               X2               X3       M2 m
                       56 (−15, 4)    (−1, 0) (16, −4)      (32, 0)                  5
                       69 (−23, 14) (−9, −14)   (32, 0) (3413, 448)                  5

There are no all-unit triples at any height. Under (S) there are no triples at all for k ≥ 6. For
k = 5 under (S), the first row is the only class with at least two unit entries at any height.

    The positive orders are (5) and (5, 5, 5). In the second row, opposite prime ideals above five
occur in different entries. The third entry is a fifth power of the inert prime two. Both classes
are fixed by conjugation.

Theorem 1.2. Assume (S). For every k ≥ 5 one has H < HD (k), with HD strictly decreasing
as given in (14). The pairs h, b below give H < h, M < 2b . For a triple containing a nonunit
one also has k ≤ N and H < C/(k − 1).

                         5                6                    7            8         nonunit
               D             h   b            h   b                h    b       h   b N    C
               53 50.45851 73 24.85793 36 23.91496 35 23.34276 34 31 663
               56 49.56730 72 23.35914 34 22.47415 33 21.93713 32 59 1193
               61 51.51823 75 25.35225 37 24.39016 36 23.80636 35 40 875
               69 52.44717 76 25.78556 38 24.80672 36 24.21274 35 41 912
               77 53.27410 77 26.17129 38 25.17752 37 24.57450 36 33 743


                                                           2


Exhaustion and its meaning. Define k0 (D) as the least order at least five for which
HD (k) ≤ 41 log 2. Theorem 1.2 and the lower rounding checks in Section 8 give the following
exact comparison for this search. The open column gives the interval for M still to be considered
under (S), with at most one unit.

                     D    k0 order           open interval        outer power of two
                     53    6        5       (241 , exp H53 (5))             273
                     56    6        5       (241 , exp H56 (5))             272
                     61    6        5       (241 , exp H61 (5))             275
                     69    6        5       (241 , exp H69 (5))             276
                     77    6        5       (241 , exp H77 (5))             277

This threshold depends on the comparison and the inclusive search limit. It says nothing about
the existence of solutions in the open intervals. Without (S) we claim no such upper cutoff.
Sharp rounding here refers to the specified rational comparison on the 10−5 and integer binary
grids. We do not assert optimality among spectral profiles.


2     Arithmetic of the two places
Trace and norm integrality in the quadratic field give the indicated basis. Indeed, writing
          √
x = (u + v m)/2 for squarefree radicand m, the trace gives u ∈ Z, and mv 2 ∈ Z forces v ∈ Z.
The congruence u2 ≡ mv 2 (mod 4) gives precisely the claimed parities. In our coordinates

                          x̄ = (a + tb, −b),          4Nx = (2a + tb)2 − Db2 .

We use the usual ideal factorization in the ring of integers. Reduction of Z 2 − tZ − c gives two
primes of norm p at distinct roots, one of norm p2 if irreducible, and a square of a prime of
norm p at a double root. This follows by taking the quotient modulo p, or by multiplying the
ideals (p, θ − r). The letters S, I and R indicate these three cases in that order.

                           D    t       c    2   3    7       11 23     ε         Nε
                           53   1       13 I I S              S   I    (3, 1) −1
                           56   0       14 R I R              S   I   (15, 4) 1
                           61   1       15 I S I              I   I   (17, 5) −1
                           69   1       17 I R I              S   R   (11, 3) 1
                           77   1       19 I I R              R   S    (4, 1)  1

2.1   Small prime ideals and primitive coordinates
                                                                              √
For a nonzero integral ideal I, the determinant of its two real embeddings is D NI in absolute
       by the basis determinant and the index. The diamond |x| + |y| ≤ t0 has area 2t20 . For
value, √
 2
t0 > 2 D NI, its half-scale copy has area larger than the determinant. Translating its pieces
into a fundamental parallelogram gives two distinct points congruent modulo the lattice. Their
difference lies in the diamond. By discreteness we can pass to equality in the bound on t20 . The
corresponding 0 ̸= z ∈ I satisfies
                                                    √
                                     |Nz| ≤ t20 /4 = D NI/2.
                                                                                  √
Thus (z)I −1 represents the inverse class by an integral ideal of norm at most D/2 < 22/5,
since 25D < 1936. Every prime divisor of this ideal has norm two, three or four, hence lies
above two or three. This includes the possibility of an inert prime of norm four and products of
two ideals of norm two.

                                                          3


For an inert entry the prime is generated by the rational prime itself. Here is the full list of
other entries, with the root r in the residue field and the signed generator norm.

                                     D     p r          π Nπ
                                     56    2   0   (4, 1)  2
                                     61    3   0   (3, 1) −3
                                     61    3   1 (4, −1) −3
                                     69    3   2   (4, 1)  3

Each generator lies in (p, θ − r) by substitution. The indices are equal by the norm column.
This proves h(D) = 1 and unique factorization. The Lean proof also checks the ideal equalities
without an index theorem. For each p the product of the two proposed generators, repeating
a lone generator, belongs to (p). Any prime over p contains at least one of them. For either
candidate g, check p ∈ (g) and, for all p2 coordinate residues x, either x ∈ (g) or xy − 1 ∈ (g)
for some coordinate residue y. A proper ideal containing g therefore equals (g). All tests exhibit
exact quotients.
     For a point [x : y] over K, clear denominators and choose g with (x, y) = (g) in ideal
notation. Write x = ga, y = gb and g = rx + sy. Cancellation gives ra + sb = 1. The pair
(a, b) is unique up to a common unit, since the fractional ideal it generates is the unit ideal.
The same applies to (a, b, −a − b), where any two entries generate the same ideal. The finite
maxima are one. At infinity common unit scaling changes the ratio of the two maxima but
preserves their product. This is the reduction used in Sections 4 and 10. It requires no sequence
of quotients with decreasing norm.
     The unit ε in the table has first embedding between two and forty. For a smaller unit with
                     √ than one, the second has magnitude below one. Thus u = 2a + tb and b
first embedding greater
are positive, with b D < 41, whence b ≤ 6. For each such b test whether Db2 ± 4 is a square
with root congruent
               √      to tb modulo two. The kernel checks the two adjacent squares and finds no
eligible (u + b D)/2 < ε. All signs in the ordered field are decided by squaring only terms of
opposite signs. Division by powers of ε now gives every unit as ±εj . We also write ε for its
positive real value.

2.2   Sharp norm covers
We give a finite proof of the five minima tabulated in [L, Section 12]. It also explains why using
a translation as a division step can increase the norm. Put

                                 µD = max        min |N(x − z)|.
                                          x∈K/OD z∈OD

For fixed rational coordinates the inner minimum exists by clearing denominators. The following
certificates prove attainment of the outer maximum. In the table H0 is a common denominator
for the displayed points, K0 = H02 µD , and the column P gives their numerators. The signs in
P are taken modulo H0 .

Proposition 2.1. The Euclidean minima and attaining points P/H0 are as follows.

          D           µD    H0       K0 P                             n      L   U    V
          53       9/7   7    63 ±(1, 4), ±(2, 4)       4096 1202 98 24
          56       5/4   2     5 (1, 1)                  128 132 4 2
          61 1611/1525 305 98271 ±(67, 171), ±(66, 173) 4096 762 22 6
          69     25/23 23    575 ±(4, 15)                128 340 12 2
          77     19/11 11    209 ±(3, 5)                  64 156 4 2


                                                 4


Proof. First suppose x = (a, b) has numerator in the indicated residue set and |Nx| < K0 . Choose
such an x minimizing |b|. Both ε and ε̄ preserve this set modulo H0 by direct multiplication.
Write b+ , b− for the corresponding second coordinates of the products with x. For ε = (A, B),
                       b+ + b− = (2A + tB)b,           b+ b− = (Nε)b2 − B 2 Nx.
The smaller magnitude is at least |b| and the larger at least 3|b| by the trace. Hence 2b2 ≤
B 2 K0 ≤ 32H02 . The identity for 4Nx gives (2a + tb)2 ≤ 4K0 + 16DH02 ≤ (36H0 )2 . In particular
|a| < 24H0 , |b| ≤ 4H0 . Taking the residues p ∈ P in the standard half-open square, one only
needs to test p − H0 (i, j) for |i| ≤ 24, |j| ≤ 4. Every absolute norm is at least K0 , a contradiction.
     For the converse, begin with the half-open unit square. At a square with lower corner
(a, b)/m and side 1/m test a translation (i, j). Write
             v = b − mj,    u = 2(a − mi) + tv,        I = [u, u + 2 + t],   J = [v, v + 1].
For an interval I let I− and I+ be its least and greatest absolute values. The test
                             H02 max(I+
                                      2     2
                                        − DJ−     2
                                              , DJ+    2
                                                    − I− ) < 4K0 m2
suffices by the norm identity. Bisect both sides on failure until m = n. The columns L, U, V
count accepted squares, remaining squares and rectangles obtained by merging consecutive
remaining squares in each horizontal row. The explicit trees and the following rectangle data
are in Trees.lean.
    For reproducibility, take successive j = −h, 1 + h from h = 0, skipping |j| > 64 at 53 and
61 and |j| > 10 otherwise. Stop at the first unskipped |j| > ⌊m/3⌋ + 2. For signs s = −1, 1 in
order, try                      j           √      k
                       i = k ′ − (tj + s⌊|j| D⌋)/2 ,      k ′ = −4, . . . , 5.
Use the first success. The search order only constructs the certificate.
    Let F be the matrix of multiplication by ε, with rows (A, cB), (B, A+tB). Write a remaining
rectangle as [l, r) × [y, y + 1) divided by n, with unscaled corners lS = (l, y), rS = (r, y + 1).
Attach the point pS ∈ P nearest its midpoint in the distance |∆x| + 4|∆y| after dividing by the
respective denominators. Each point has an explicit translation attaining the claimed norm at
the point, checked by direct substitution. A transition from S to T by F modulo the lattice
with translation z must satisfy componentwise
                                    F lS − rT < nz < F rS − lT .
Indeed the matrix has positive entries. Test the first integer strictly above each lower bound
divided by n. For each possible edge, check that the target rank is smaller, or that the ranks
are equal, the translation is unique and F pS − H0 z = pT . Ranks can be generated by starting
at zero and raising source ranks to at least target ranks plus one for an inexact edge, plus zero
for an exact edge. Iterate over all edges V times. The final checks, including uniqueness on
equal ranks, are independent of this construction.
    If no translation attains the claimed upper bound for a point, this remains true after applying
F and reducing modulo one, because F is a unit. Such points must belong to the remaining
rectangles. Fix a denominator w > 0, take a point of least possible rank among such points
and iterate. The rank stays constant. For a current point x/w in rectangle S, the integer
displacement H0 x − wpS then transforms exactly by F . It is bounded and nonzero. Its second
coordinates satisfy
                                  dj+2 = (2A + tB)dj+1 − (Nε)dj .
Choose the initial point also minimizing |d0 | at this rank. Then |d1 | ≥ |d0 |, and both cannot
vanish since B > 0. The trace is at least three, so the magnitudes now increase strictly and
without bound. This contradiction proves the upper bound. The kernel proves both directions
in integer coordinates.

                                                   5


All five minima exceed one. The bound for a translated quotient is therefore |N(x − zy)| ≤
µD |Ny| for a suitable z. It gives no universal descent. In contrast, the ideal and unit operations
above introduce no factor µD at all.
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


3    Two auxiliary maps and the real means
Let ω = exp(2πi/3), ρ = ω − ω 2 , ρ2 = −3, and set

                           L(U ) = (1 − U, ω − ω 2 U ),         PU = [L(U )].

Use every solution in the applicable row, with the same measured term at all places. The
variable T0 below is a fourth root.
                           k    equations                                        n
                     X  5 T04 = −B/C,                 U 3 = i(1 + T0 )/(1 − T0 ) 12
                     Y ≥ 6 U 6 = −B/C                                             6

The maps have distinct marks since ABC ̸= 0. For the same reason none is a flag Pτ , τ 6 = 1.
At a prime of BC away from 6D the sixth root has absolute valuation at least one from order
six. This is the reason for the change of degree.
    Measure a projective line by finite sup norms and the Euclidean norm after a determinant-
one real change of coordinates at infinity. The Gram matrix on rows and the primitive flag
representatives up to sign are
                            !        j   τ3      rows                        Sj = h(Pτ )
            2    1 1/2
            √          ,             0 1 (0, 1), (1, −1), (1, 0)           1         1
              3 1/2 1                                                      2 log 2 − 4 log 3
                                                                           1         1
                                     1 −1 (2, −1), (1, 1), (1, −2)         2 log 2 + 4 log 3

Here h sums logarithms of these norms with the local degree √  weights. The two constant rows
spanning L(U ) are orthogonal with common squared length 3. For integral U at three put
e(U ) = min(1/2, ν(1 − U )), and set it to zero otherwise. Subtracting ω 2 times coordinate one
from coordinate two gives the row minimum min(0, ν(U )) + e(U ). The determinant contact
after removing both minima is

                         ν(U − τ ) − min(0, ν(U )) + ν(ρ) − e(U ) − e(τ ).                        (4)

At positive contact this equals ν(s0 ) in the chart [α + s0 β] of the primitive flag with an integral
unimodular complement.

                                                      6


Lemma 3.1 (Real means). Write an overbar for the average over the entire fibre. Let δv = e(U )
except at two on X, where
                    b2 = min(ν(1 + T0 ), ν(1 − T0 )) − min(0, ν(T0 )),                   δv = b2 /3.
Then
                                                  X
            h(PU ) ≤ H/n + 14 log 3 + Fn −                nv δv log p,       F12 = .368,      F6 = .2728.          (5)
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
                                             √     √                           q
         1
                                  
         4 log Z(q, x+ )Z(q, x − )  , q =  2(  b +   c),      x ± = b +  c ±      (b + c)2 − a2 .
                                               √                                     √
If a = 1, both arguments equal one, q ≤ 2 2, and 2.0873 − 3(2.087) > 2 2. Otherwise set
b = 1, c = r2 by symmetry. Then q = 2(1 + r), x± = (1 ± r)2 . For i/32 ≤ r ≤ (i + 1)/32,
0 ≤ i < 32, put u = 33 + i. For each v = u, 32 − i take the least positive integer z ≤ 30000
satisfying
                  32z 3 > 2u · 1012 ,     (32z 3 − 2u · 1012 )3 > 27 · 32v 2 z 3 1024 .
Then z/104 is an upper bound for the corresponding root. The products of the two integers
are all below 435700000 by these 32 bisections. The list is checked in Endpoints.lean. Since
2.0872 < 4.357 and log 4.357 < 1.472, the claim follows in both cases.


4      The spectral inequality used here
Keep the mark fixed on the profile
                                                              dz  23                             dz
                                                    Z                                Z
       a(z) = 1[1,9/2) (z) + 1[4/3,4) (z),    R=          a(z) 2 = ,          B∗ =        a(z)      = log(27/2).
                                                              z   18                             z
At a finite place choose a rational flag of height Sv and weight wv log p, with wv ≥ 0 of finite
support. Use valuation units with ν(p) = 1, so the integral of the pivots is Dv log p before the
scalar subtraction. The definition of Dv is given in Section 5. The local gains used below have
finite support and satisfy
                                 Rgv ≤ Dv − wv Sv ,                Rgv ≤ wv B∗ /2.                                 (6)
All flag heights used with positive weight are positive.

                                                            7


The terms of (S). We now define every symbol in (2). The mark P = [x] is the same at
every frequency of the profile. Let L∞ ∈ SL2 (R) be the real change of coordinates of Section 3,
with the displayed Gram matrix. For a nonzero row x over E and a primitive integral row α put
                                   1       X                      X
                      h(x) =                    log ∥τ (x)L∞ ∥2 −       nv min ν(xi ) log p,
                                [E : Q] τ :E,→C                   p,v|p
                                                                            i
                                X                                                                                     (7)
                  ∆α (P ) =             nv ν(det(α, x)) − min ν(xi ) log p,
                                                                   i
                                p,v|p

with Sv = h(αv ). Both are independent of the representative x by the product formula, and
∆α (P ) ≤ h(P ) + h(α) by the product formula and the determinant bound | det(α, τ x)| ≤
∥αL∞ ∥2 ∥τ (x)L∞ ∥2 . The finite terms are
                 Z pX
                                                        du                            XZ ∞                dz
                         p−i
                                  X                                       X
        Dv =                                 mi,j (u)      ,       C0 =       log p           a(z)a(z/pi ) 2 ,         (8)
                 1 i≥0                                  u2                p           i≥1 0
                                                                                                          z
                               0≤j<a(pi u)

where mi,j (u) is the pivot of layer j at slot i over the base frequency u, defined in Section 5.
Pivots are first defined when the shift uwv /2 is rational, and are extended to real shifts by
the continuity statement of the pivot lemma of [E], Lemma 2.2, quoted in Appendix A. In
reciprocal frequency s = 1/z the profile is the sum of order wI on three intervals I = [lI , hI ]
listed below. With F (x) = x log x, F (0) = 0, Euler’s constant γ and Γ = γ + log(2π), the
archimedean forms are
      1X 2                                                  1 unordered                                   ds ds′
                                                                 X                                 Z Z
 CP =     wI F (hI ) − F (lI ) − F (hI − lI ) − (hI − lI )Γ −            wI wJ                                  ′
                                                                                                                   ,
      2 I                                                     2 I̸=J                                I   J |s − s |
                                                                                                                       (9)
                      a(1/s)a(1/s′ )
            Z ∞Z ∞
        1
 D+ =                                      ds ds′ .
        4    0    0        s + s′
The pair term in CP carries sign +1 because the mark is constant. In D+ the reflection sign
of [E] is replaced by its upper value +1 throughout, which [E] permits since a ≥ 0. Finally
A = CP + D + .

Dictionary to [E]. [E] measures valuations by νv (p) = log p, so Rits valuations, weights and
pivot sums are ours multiplied by log p. With a constant mark a h(P ) dR = Rh(P ), and
P                  P      0           0
  v|p nv = 1 turns  v nv Cp (a) into C .

            notation of [E]                                            notation here
            νv , wv , Dv0                                              ν log p, wv log p, Dv log p
            θ, slot s                                                  ϑ, slot i
            hL (αv ), L                                                Sv , L∞
            R(a), B(a), Γ0                                             R = 23/18, B∗ = log(27/2), Γ
                                   0   1 0                                                1 0
                            v nv (Dv − 2 Cp (a))                          v nv Dv log p − 2 C
            P             P                                            P
               v n v Gv =
            CP (a) with ϵIJ = 1, DP (a) with sign + 1                  CP , D+
            AP (a) = CP (a) + DP (a)                                   A = CP + D +
            excess ε of Theorem 3.3                                    η
            ∆α (P ), Cp0 (a)                                           ∆α (P ), summand of C 0
            Theorem 2.1, stable data                                   (2)(a)
            Theorem 3.3, first assertion                               (2)(a), P nonrational
            Theorem 3.3, second assertion                              (2)(b)
In [E] the letter η denotes the reflection sign, which we have fixed to +1. Here η is twice the
excess of the overweight line over half of the total mass R + W . Appendix A quotes Theorems 2.1
and 3.3 of [E] verbatim, together with the data they use, and checks each line of this dictionary.

                                                               8


Proposition 4.1. Under (S), for every mark of the applicable fibre,
                                       X
                                              nv gv log p < h(PU ) − .33454
                                      p,v|p

when H ≥ 30 on X or H ≥ 13 on Y .
Proof. Apply (2) to P = PU with the flags and weights of the local analysis, and write
G = nv Dv log p − C 0 /2. We first show in all cases except an overweight rational mark that
    P

                                                             X
                                   G ≤ Rh(P ) + A/2 +            nv wv Sv log p.                     (10)

In case (a) this is (2), since max(Sv , −B∗ /2) = Sv for the positive flag heights in use. In case
                      ̸ P has mass (R + W + η)/2. No flag line is a mark, by Section 3, so this
(b) a rational line α =
mass Wα comes from flags alone and Wα = R + (W − Wα ) + η > R. Thus
                                                                                     X
  G ≤ R∆α (P ) + A/2 − ηB∗ /2 ≤ Rh(P ) + Rh(α) + A/2 ≤ Rh(P ) + A/2 +                    nv wv Sv log p,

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

Section 8 verifies Φ < −.33454. Combining (6) and (10) explicitly,
           X                   X
                                   nv (Dv − wv Sv ) log p ≤ Rh(P ) + 21 (A + C 0 ) = R h(P ) + Φ .
                                                                                                
       R       nv gv log p ≤

The margin here is deliberately thin. Numerically Φ = −.3345475 . . ., so the fee estimate
Φ < −.33454 holds with a margin of only about 7.5 · 10−6 . It is therefore certified in exact
rational arithmetic with directed rounding of every logarithm and of Γ (Section 8), never by
floating point evaluation.
    There remains an overweight rational mark. Here rational means defined over Q, so its line
has a primitive integer row. Even if computed using a pair over K, the Bézout reduction of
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

                                                         9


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

                     ν(∂ log x) ≥ −1,       ν(∂s) ≥ max(−1 + 1/e0 , ν(s) − 1)                    (11)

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


                                                 10


variables, and the last column restores the shift −x/2 of that layer.

       layer      kernel substitution     reading                     pivot ≥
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


                                                   11


Proposition 5.3. If ℓ ≤ L, we may take the negative of the following costs as gains. A close
chart has ν(s0 ) ≥ 1/2.

                                p    L    chart cost
                            2       ≥1    close     D1 (L) = (L/2 − 29/72)/R
                            2       ≥1    any       D0 (L) = (L/2 − 3/8)/R
                            2       2/3   any       0
                            3        1    close     7/23
                            3       1/2   close     5/46
                            >3      ≥0    any       L/(2R)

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

  word       u        mass i = 1, weight 1/2 i = 2, weight 1/4                 weighted total ≥
   121 [1, 9/8) 1/9              min( 21 , 1 − ℓ)       min(1, 2ℓ)       1      1             1
                                                                         2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ)
   12 [9/8, 4/3) 5/36            min( 21 , 1 − ℓ)                                1       1
                                                                                 2 min( 2 , 1 − ℓ)
   22  [4/3, 2) 1/4             see Lemma 5.2                                 min(0, (2 − 3ℓ)/2)

The lowest slot contributes zero to the first two words and is included in the total min(0, (2−3ℓ)/2)
for 22. The slot i = 1 entries are the upper sums for the word 12 on slots 0, 1. The entry at
i = 2 for 121 is the upper pivot of the word 21 on slots 1, 2. Here imposing the first kernel only
restricts the inputs to the last two slots. For L ≥ 1 and ℓ ≤ L the rows give at least
                1      1            1             1−L  1             1      1           1−L
                2 min( 2 , 1 − ℓ) + 4 min(1, 2ℓ) ≥ 2 + 4 ,           2 min( 2 , 1 − ℓ) ≥ 2 ,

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
           12      [1, 4/3) 1/4               0            min( 21 , 1 − ℓ)    1      1
                                                                               3 min( 2 , 1 − ℓ)
                                                                                   1
           21     [4/3, 3/2) 1/12           0, −ℓ           min(1, 3ℓ)        −ℓ + 3 min(1, 3ℓ)
           2       [3/2, 3) 1/3             0, −ℓ                                     −ℓ

For the ternary word 21, if 3ℓ ≤ 1 the upper pivot min(1, 3ℓ)/3 = ℓ exactly restores the lower
loss and the total is zero. If 3ℓ > 1 the total is 1/3 − ℓ. Hence the word 21 gives min(0, 1 − 3ℓ)/3,


                                                      12


and with its mass 1/12 the contribution min(0, 1 − 3ℓ)/36 ≥ min(0, 1 − 3L)/36. Adding the
other two words gives
                                                        
                                                        0 − 1 − 1 = − 7 ,          L = 1,
          1       1             1                  L        18   3      18
          12 min( 2 , 1 − L) + 36 min(0, 1 − 3L) − 3 =  1    1    1      5
                                                        24 − 72 −  6 = − 36 ,       L = 1/2.

For larger primes the words are 1, 2, 1 on [1, 4/3), [4/3, 4), [4, 9/2), and only the double interval,
of mass 1/2, costs at most L. Divide by R = 23/18 in each case. This gives 7/23, 5/46, D1 (L),
D0 (L) and L/(2R).


6    Calibration across orders
When 4/3 ≤ d0 /w ≤ (2c0 − d0 )/w ≤ 4, the outer intervals in Lemma 5.1 contribute w log(4/3)/2
and c0 /36 − w log(9/8)/2. Integrating the three middle pieces gives

                                                                       d20 (2c0 − d0 )2
               RIj = w( 21 log X0 − Sj ) + 2w − 17c0 /36,       X0 =                    .        (12)
                                                                             24w4
The derivative of the right side in w is 12 log X0 − Sj . The rational tests use P = 108 . For sixth
column g, the last column certifies the strict interval

                                 m∗ < 1016 (Ij − g/P ) < m∗ + 1.

                  c0    d0 j 1000w ⌊P log X0 ⌋              P Ij >                 m∗
                   1   1 0         436    14239831      31262342      39504977
                   1   1 1         331   124449378      14878602      29518394
                   3   2 0        1233    14302835      82082528     108988088
                   3   2 1        1000    98082925      35414709     123069362
                   5   4 0        2135    14418724     149420226     171819698
                   5   4 1        1622   124341400      69156625     128599184
                   6   5 0        2578    14458667     181849129     274215337
                   6   5 1        1959   124290573      84921635     184341043
                   7   6 0        3020    14332086     213938527     243958935
                   7   6 1        2294   124316011     100428661     170595545
                   8   7 0        3460    14314126     245818291     969583446
                   8   7 1        2628   124332321     115776409     299026930
                 7/2 5/2 0        1462    14346098      99465213     109475048
                 9/2 7/2 1        1453   124244675      61121364     146215639
                   2   1 0         750    16989903      44200000 4300653845292
                   2   1 1         750    16989903      12001123     115362796
                 5/2     1 0      1000                  45500000 8487828315462
                 5/2     1 1       500                  19000000 5538694537921
For the last two rows the double interval uses respectively 1 and min(z/2, 1). The values of
RIj are
              1            1          1                   3            1
              2 log(4/3) + 2 + 5/72 − 2 log(9/8) − S0 ,   4 log(3/2) + 4 − S1 /2.

Verification of all these strict inequalities is described in Section 8. For the last column the
rational verifier uses 25 terms of the same logarithmic series, bounding the tail starting at power
51 and integrating each affine piece separately.


                                                 13


Set T = .11535 in the estimates below, and define
                            
                            
                            
                            3030790   k = 5,
                            
                            2517312   k = 6,
                            
                dk = P −1                             Gk = T − dk /k,   r = 12/n.            (13)
                            
                            
                            2153207   k = 7,
                            
                             1881325   k ≥ 8,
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
Proposition 7.1. At p > 3 we can take λv ≤ 0 except at p | D (thus p = 7, 11, 23, 53, 61),
where 9/46 suffices on either fibre.

Proof. All extractions are tame here. With three local units the extractions are unramified over
the base, since on X also 1 − T04 = A/C is a unit. Equation (11) and Proposition 5.3 charge
zero or 1/(4R) = 9/46. If B or C is divisible on X, take V = T0 or 1/T0 of depth m/4. Then
U 3 = ±i(1 + V )/(1 − V ) is a unit, and the loss on the coefficient is at most (1 − m/4)+ . On Y
use (1 − m/6)+ . These give the same allowances.
    Suppose A is divisible. On X the four roots are at depth m from 1, −1, −i, i, respectively.
Over the first two, U0 has depth m/3, costing at most (1 − m/3)+ /(2R) before averaging. Over
the last two the cubic right sides are at depth m from 1, −1, respectively, so one quarter of

                                                 14


each flag type has depths (m, m − 1). On Y all roots have depth m from the respective flags.
Lemma 6.1 pays the target when e = 1. When e = 2 on X, start at m = 2 with the (2, 1) tests
and increment to m ≥ 5/2. The loss is at most
                         2T − (.442 + .12001123)/4 + 1/(24R) < 9/46.
On Y start at three to get 6T − (.82082528 + .35414709)/2 < 9/46.

7.2   The ternary prime
Proposition 7.2. At three take λv ≤ L3 with L3 = 7/23 for D = 69 and 5/46 otherwise.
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
           ν(U − τ ) = m − 1,    min(0, ν(U )) = 0,   ν(ρ) = 12 ,     e(U ) = e(τ ) = 1−j
                                                                                       2 ,

since 1 − U has valuation at least 1/2 when η = 1 and is a unit when η = −1. Hence the contact
is c0 = m − 1 + 1/2 − (1 − j) = m − 3/2 + j. The chart is U − τ = ηω i ρx up to unit factors
from the tame field, so (11) gives ν(∂ log s0 ) ≥ −1 and d0 = c0 − 1. In summary
                   c0 = m − 3/2 + j,       d0 = c0 − 1,         e(U ) = (1 − j)/2.
At index two start at m = 5/2 with (1, 0) at weight zero and (2, 1) at weight .750 for type
one. At index one start at five with the tests at 7/2, 9/2. Increment by Lemma 6.1. For
J = (.99465213 + .61121364)/4 the resulting upper bounds are
                                       X                                 Y
              e = 2 5T /2 + 7/46 − 1/8 − .12001123/4 5T − 1/4 − .12001123/2
              e=1         5T + 5/92 − 1/8 − J           10T − 1/4 − 2J.

                                                15


Here 1/8 and 1/4 come from the mean correction. For example the type-zero quarter of X has
e(U ) = 1/2, and its two other quarters over T0 ≡ ±1 can each cost the full chart allowance.
The latter charges together give 7/46 or 5/92 in the first column. All four entries are below
their respective allowances.

7.3    The dyadic prime
For integral x and nonzero y in the base or an unramified extension use ν(∂x) ≥ −J, ν(∂ log y) ≥
−L, where
                                            2 ∤ D D = 56
                                         J        0      3/2
                                         L        1        2
                           √
At 56 the uniformizer π = 14 satisfies the Eisenstein equation X 2 − 14 = 0. Its derivative 2π
has valuation 3/2. The polynomial rule gives ν(∂π) ≥ −3/2. Writing every integral element as
a + bπ over the unramified part gives the same bound, since the additive bracket error is integral.
Removing a power of π gives logarithmic loss at most 3/2 + 1/2 = 2. This extra half in the
different, compared with discriminants of dyadic order two, affects both fibres. Independently
ν(∂i) ≥ −1.

Logarithmic factoring in Ainf . The dyadic depths below are read off by factoring brackets
out of algebraic lifts. For nonzero z in the base or an unramified extension, the lift satisfies

                          zb ≡ ⟨z⟩ + ξ∂z = ⟨z⟩ 1 + ξ⟨z⟩−1 ∂z        (mod ξ 2 ),
                                                                


so after factoring out the bracket ⟨z⟩ the coefficient of ξ evaluates to ∂ log z, of valuation at least
−L. For a product s of such factors and of integral units, the product rule gives ∂ log s as the
sum of the logarithmic derivatives of the factors up to integral terms. Hence ν(∂ log s) ≥ −L
whenever each factor satisfies this bound, and a chart s0 of exact valuation c0 obtained in this
way has ν(∂s0 ) = c0 + ν(∂ log s0 ) ≥ c0 − L. This is the meaning of factoring logarithmically
below. It gives d0 = c0 − L.

Proposition 7.3. The bounds on λv at two are

                                        L2 2 ∤ D       D = 56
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

                                                  16


by valuation at least 1/2. Indeed (1 + V )/(1 − V ) = 1 + 2V /(1 − V ) with ν(2V /(1 − V )) ≥ 1, and
±i = 1−(1∓i) with ν(1∓i) = 1/2. In U 3 −1 = (U −1)(U −ω)(U −ω 2 ) the differences of distinct
cube roots of unity are units at two, so exactly one factor U − τ has valuation at least 1/2. Thus
simple cubing places U in a close chart at a cube root of unity, with ℓ ≤ max(1, 1 + L′ − m/4).
Use D1 (max(1, 1 + L′ − m/4)). Take L′ = J at zero and L′ = L otherwise. Three local units
are impossible over F2 , so in the ramified case m ≥ 5/2. For odd D, either m = 0 and J = 0 or
m ≥ 5 and L = 1. Thus the arguments are bounded by 1, 19/8 in column order, giving the first
row.
    The fibre X when ν(A) = 5/2. This requires a ramified base. Set

   T02 = 1 + 2z,     z 2 + z = −A/(4C),      W = 2/(T0 − 1),       W 2 = D′ (1 + W ),      D′ = 2/z.

The two z’s lie in unramified extensions by simple reduction. Their depths s′ are zero and 1/2.
The last quadratic forces

               ν(W ) = (1 − s′ )/2,       ν(2W − D′ ) = 1 − s′ ,       b2 = (1 + s′ )/2.

Since ν(∂D′ ) ≥ 1 − s′ − L, the polynomial rule gives

                     (2W − D′ )∂W − (1 + W )∂D′ ∈ OC2 ,            ν(∂W ) ≥ −L.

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

                                                  17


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

At D = 56, take m = 3 as the starting point. The depth pair is (2, 0) with L = 2, so the
isolated slot estimate with zero weight costs zero on both halves. Lemma 6.1 gives gain at least
2(m − 3)T in the mean. Since Gk < T , the loss is at most 6T throughout. In particular we
need no improvement in the logarithmic derivative at integral depths.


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
In discriminant order PD is {53}, {7}, {61}, {23}, {7, 11}. At 56 both a wild dyadic and a tame
odd charge occur. At 69 the larger ternary charge accompanies the tame charge at 23. At 77
we round the two odd logarithms separately before addition. Average Proposition 4.1 over the
marks, use Lemma 3.1 and move the mean corrections to the left. At each place the resulting
mean gain is rGk ν(A) − λv . All choices are trivial at good places away from ABC. Propositions
7.1, 7.2 and 7.3 and (3) give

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

For 2, 3, 4, 5, 7, 11, 17, 19, 23, 53, 61 the floors at scale P are
             69314718, 109861228, 138629436, 160943791, 194591014, 239789527,
                   283321334, 294443897, 313549421, 397029191, 411087386.

                                                      18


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

                h − 10−5 ≤ HD (k) < h < b · .69314718,         (b − 1)U2 ≤ HD (k)              (15)

for all 20 entries. The exact rational values are in verify/results.txt. To recover the integer
calculation, set Q = 460000, a = 300000P QBD (k)+r·48122·25000000Q and d = rQ(9605000k−
3P dk ). Then 105 HD (k) = (ak + 48122d)/d. The program constructs 105 h = ⌊105 HD (k)⌋ + 1
and b = ⌊HD (k)/U2 ⌋ + 1, then checks (15). In particular the inequalities at five and six show
that the first covered order is exactly six in each field.
    Finally let q be the least prime ideal norm. Its values in discriminant order are 4, 2, 3, 3, 4.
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

omitting a zero term. Since M 2 ≥ εj , the strict
                                                √  bound at five implies εj < 22b . Define j∗
by εj∗ −1 < 22b ≤ εj∗ . To compute it, enclose D between consecutive multiples of 10−12
by squaring. At both resulting endpoints for ε the series of Section 8 gives the same floor
f = ⌊P log ε⌋. Form
                                         2b⌊P log 2⌋
                                                    
                                 j∗ =                  + 1.
                                            f +1


                                                 19


We check 2b(⌊P log 2⌋ + 1) < j∗ f and independently test both power inequalities in the ordered
quadratic field.
                     D j∗ (j, η, |N(1 + ηεj )|) surviving the norm test
                      53   52   ∅
                      56   30   (1, +, 32)
                      61   29   ∅
                      69   33   (3, +, 15552)
                      77   49   ∅
    Here is the finite test and the reason it is exhaustive. By the ideal norm formula, every
prime exponent in the positive integer norm must be at least five when positive. Remove trial
prime powers in increasing order and reject a positive order below five. When the remaining
integer n > 1 satisfies n < p10 at the next prime p, two prime factors with orders at least five are
impossible. A surviving integer must be an exact power with exponent from five to nine. Test
by integer bisection. The Python version tries even the larger exponents up to ⌊log2 n⌋, which
is harmless for a necessary test. All tests finish within 5000 trials. For a second computation
use u = Nε, a = Tr ε,

         L0 = 2,    L1 = a,     Lj+2 = aLj+1 − uLj ,         |N(1 + ηεj )| = |1 + uj + ηLj |.

The kernel proves by induction that the sieve using this recurrence agrees with direct signed
norms of coordinate powers for every cutoff. It tests successive integers starting at two. After all
smaller prime factors are removed the first divisor encountered is prime. It rejects a remaining
nonpower only on exhibiting consecutive bounding powers for every exponent from five to nine.
A failure to find bounds would retain the candidate. The stripping limit of 160 divisions exceeds
every possible order because (1 + εj )(1 + ε−j ) < 2154 + 3. The starting upper bound 232 for
bisection has fifth power above this range. The residual test is conservative. Exhaustion of its
trial budget retains a candidate, so the computation needs no prime distribution√      estimate.
    At 56, 1 + ε = (16, 4) has norm 32. The only prime in its ideal is (4 + 14), of norm two,
with order five. Multiplying (16) by −ε−1 gives the first row of Theorem 1.1. At 69,

                           1 + ε3 = (6840, 1872),      15552 = 26 · 35 .

Here two is inert. Its ideal order is three, which excludes this candidate even at five. This is
why integer norm fullness alone would give the wrong answer. The tests settle all cases with
j < j∗ unconditionally, hence in particular M < 2b . Under (S) they settle every height and all
k ≥ 5.


10     The unconditional search
                                                                                     1/5
We prove the finite part of Theorem 1.1. Set B0 = 241 , N0 = B02 , Q0 = ⌊N0 ⌋ = 86475. A
term in the window has 1 ≤ |Nx| ≤ N0 . Each prime ideal in it must have norm at most Q0 .

10.1    Prime ideals and representatives
A generator can be made positive at the first embedding and reduced to
                                                  σ1 x
                                         ε−1 ≤          <ε
                                                 |σ2 x|

by exactly one unit, since multiplication by ε multiplies this ratio by ε2 . At norm n both
                       √       √
magnitudes are at most εn < 7 n. The inverse change of coordinates expresses a as a convex


                                                 20


√
combination of the two embeddings and b as their difference divided by              D. For n ≤ Q0 the
search box is therefore
                                                                    p
                         |a| ≤ r0 ,    |b| ≤ ⌊r0 /3⌋,          r0 = ⌈ 49Q0 ⌉,
       √
using D > 6. Enumerate this box for absolute norms equal to rational primes. Retain just
the positive reduced hits. Each gives a degree-one prime. For p2 ≤ Q0 include p itself exactly
when no degree-one hit occurs at p.
    Order the resulting generators by norm and then coordinates. Starting with one, choose
successive distinct generators in increasing index order and all exponents at least five, stopping
a product when its norm exceeds N0 . Reduce after each multiplication. To test a boundary,
multiply the larger magnitude by ε−1 , leaving the smaller unchanged. On the lower side the
second magnitude is larger, and on the upper side the first is larger. The equal-magnitude
case is already reduced. When the j-th multiplication would exceed the limit with j ≤ 5, all
subsequent prime norms are at least as large, so the entire remaining loop at that node may
stop. All desired ideals occur exactly once by prime factorization. For the join replace each
generator by its unique associate with

                                        B0 ≤ σ1 x < εB0 .                                        (17)
                                                          √
The reduced generator starts with first magnitude below εB0 < εB0 , so only upward unit
steps are needed. Call the result the anchor of the ideal. Its second magnitude is at most
B0 . The exact Python check reads the entire anchor stream, tests (17) and distinctness, and
compares the multiplicity of every norm with the truncated product having one factor

                                                       q −js
                                                 X
                                           1+
                                                 j≥5

per prime ideal of norm q. In this product the primes are generated independently by the
splitting symbols. The norm sum modulo 264 in the transcript is an additional checksum.
    We also check every anchor’s prime ideal orders independently of its generation. For x = (a, b)
put g = gcd(a, b) > 0. A norm occurring in the product already forces every positive ramified
or inert order to be at least five, since at these primes the norm exponent determines the order.
At a split prime the orders i, j satisfy

                            i + j = ordp |Nx|,         min(i, j) = ordp g.

Indeed pr divides both coordinates exactly when the two prime ideals occur to order at least
r. Remove from g all factors above primes dividing D and test the remaining integer for
5-fullness by trial division. For a successful test its prime divisors must be at most g 1/5 , and
g 2 ≤ |Nx| ≤ N0 . This check is necessary also at inert primes and suffices together with the
norm test at every split prime. A zero minimum leaves only the norm exponent, which is zero
or at least five. Thus every anchor is admissible. Distinctness and the exact multiplicities then
certify completeness of the anchor lists.

10.2    The pair search
Process prime ideals through norm nineteen in increasing order, breaking ties by the generator
coordinates. A branch with (π) handles triples where one term is divisible by that prime ideal
and earlier primes are absent. The divisible term is unique by primitivity. It supplies the target,
which must be divisible by π 5 . Remove the divisible ideals before continuing. When D = 56,
the first branch, of norm two, suffices since three nonzero residues cannot sum to zero in F2 .
Elsewhere two is inert, so a final branch allows none of these primes on any term, with π = 1. In
particular we never require a term to be zero in F4 . The support test uses only ideal divisibility.
It is independent of the existence of norm division.

                                                 21


Lemma 10.1. For a nontrivial product (π), take a positive anchor x from one of the two terms
prime to (π) and a signed associate y from the other. It suffices to search

    |σ1 y| < εB0 ,   |σ2 y| ≤ B0 ,   x + y ∈ (π 5 ),        |σ1 (x + y)| ≤ 2εB0 ,   |σ2 (x + y)| ≤ B0 .

The target x + y ranges over signed associates of divisible ideals. For π = 1 omit the congruence,
allow all remaining targets and require σ1 y < 0.

Proof. Primitivity leaves two local units. Choose the larger of their first magnitudes and
multiply the triple by the common unit making that term the anchor. Now M1 ≥ B0 , hence
M2 ≤ B0 . This proves all the bounds by the triangle inequality and fullness. For π = 1 choose
the first-place leader among all three. The other two entries have negative first embedding. No
assumption about which term leads at the second place is needed.

    From each anchor list decreasing first magnitudes by powers of ε−1 until the increasing
second magnitude exceeds B0 . For a target, one upward step is needed exactly when σ1 x ≤ 2B0 .
Then σ1 (εx) ≤ 2εB0 , while two steps always exceed this bound since ε > 2. Restore both signs
as specified in Lemma 10.1. In particular the lower end of this exponent interval is determined by
the other embedding. An individual norm cutoff without the second test would leave infinitely
many associates.

10.3    Residues, exact lookup and primitivity
For the congruence use a reduced generator w of (π 5 ). Let n = |Nw|, d the positive gcd of its
coordinates, and m = n/d. If z ∈ (w), both coordinates of z w̄ are divisible by n, and the second
coordinate of z is divisible by d. Select the second coordinate of z w̄ if the second coefficient
of w̄/d is prime to m, and the first otherwise. Divide the selected coordinate by d and reduce
modulo m, keeping also the second coordinate of z modulo d. Match the resulting pairs for
x and −y. These necessary conditions suffice for discarding pairs, since every retained sum is
tested exactly.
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

                             gcd(Nx, Ny, av − bu, a(u + tv) − cbv) = 1.                                   (18)

The columns x, θx, y, θy generate the lattice (x) + (y). Its index is the gcd of the six maximal
minors by integer diagonalization. If the last two expressions in (18) are J, K ′ , the other mixed
minors are tJ − K ′ , −cJ. This proves the test and, by the sum equation, pairwise coprimality.
It correctly handles primes that split between different terms.


                                                       22


Signed coordinates use 64 bits and products use signed 128-bit intermediates. Immediately
before reduction, both magnitudes are at most εB0 by the two centered bounds and the product
norm limit. The smaller magnitude is at most B0 . Multiplying the larger by ε−1 in a comparison
multiplies the other by at most ε, so the bound 40B0 persists. During reduction the increasing
magnitude stops below 7B0 . For the initial box scan the trial coordinates are below 215 and
the absolute norm is tested before reducing. For divisibility by π the code reduces the two
coordinates modulo q ≤ 19 before multiplying by π̄. The positive target step has magnitudes at
most 2εB0 . On a downward walk the first rejected step has second magnitude at most εB0 .
Even differences in the sign tests thus have magnitudes below 10000B0 . The inverse coordinate
change bounds the absolute coordinates by 255 , so (2a + tb)2 , Db2 , the residue expressions and
the minors fit in signed 128 bits. The generator of the fifth power in a branch has norm at most
195 , also the maximum number of buckets. Starting above 1/(40B0 ), the second magnitude
grows by a factor above two at each downward step. Fewer than 96 such values per anchor are
retained. Even allowing both signs and the extra positive step for five million anchors, the target
indices fit in 32 unsigned bits and the pair counts in 64. The ideal norm multiplication is guarded
by division before multiplication. Only the unsigned key, page and checksum calculations use
modular wraparound. The final height comparison uses arbitrary precision.

10.4    Output and certificates
Every primitive hit is retested in Python by (18), by division by prime generators and by the
exact inequality M1 M2 ≤ N0 . For this last test multiply the larger absolute values at the two
embeddings inside the ordered field, as in (1). For a canonical representative multiply the triple
by the unique power of ε making
                                       ε−1 ≤ M1 /M2 < ε.
The ratio changes by ε2 per step. Sort the three coordinate pairs and keep the lexicographically
larger sorted list under overall reversal. This gives a unique representative, including at
endpoints. The join counts are as follows. Hits are exact coordinate equalities before the gcd
test. The next column counts primitive occurrences before quotienting.

               D   primes      ideals          pairs       hits primitive classes
              53     8379 293386 2219898123    18398                     0        0
              56     8377 994111 14384662795 881501                      1        1
              61     8431 1228787 8886200550 1521404                     0        0
              69     8420 740403 3985376293 372566                       2        1
              77     8393 233046 2451567322    13425                     0        0

An independent small join through M = 210 uses products 9j=5 xjj of arbitrary reduced elements.
                                                           Q

For a prime order 5a + b, 0 ≤ b < 5, use 5(a
                                           p− 1) + (5 + b). A singleton reduced by the canonical
ratio has both magnitudes bounded by ε|Nx|. The same reduction on a triple puts both
maxima below 7 · 210 . Thus the small join enumerates all signed associates in this box and adds
all pairs directly. It gives the same two representatives. The full search checks 31 927 705 083
pairs from 3 489 733 anchors. Of 2 807 294 equalities, three pass the primitivity test. They give
two classes after normalization and the exact height comparison.
    Here are the factorizations up to separate unit factors, solely to read off orders. At 56
the two units and the ramified fifth power were checked in Section 9. At 69 set u = (3, 1),
v = ū = (4, −1), both of norm −5. These give distinct primes, since θ reduces to different roots
modulo them. Direct multiplication gives

                    X1 = (349, −75)u5 ,      X2 = (274, 75)v 5 ,     X3 = 25 .


                                                23


The first two multipliers have norm one. The supports are disjoint, and the explicit identity

                                (−46, 37)X1 + (−147, 47)X2 = 1

gives a second check. Conjugation exchanges the first two entries at 69. At 56, multiplying
the conjugated triple by ε̄ = (15, −4) exchanges its first two entries and fixes the third. The
identities, squared heights and Bézout witnesses are checked in RealKFull.lean. This proves
the finite assertion of Theorem 1.1. Filtering the rows by their smallest orders and applying
Theorem 1.2 gives the assertion from order six under (S). Section 9 completes the two-unit case
at five.


11     Verification boundary
The proof has a single conditional input (S). The number field arguments, real and local
analysis and proofs of enumeration coverage are mathematical arguments in the text. The exact
computation implements the finite part. In particular the large pair scans run in C++, with
independent Python checks on all norm multiplicities, the returned triples and small joins. The
pure Init Lean development proves the sharp rational norm covers and lower witnesses. It proves
that every prime ideal above two and three is principal, using predicates on integer pairs with
explicit ideal laws. Its class-number implication takes the existence of a small representative
in each class and the class of nonzero principal ideals as premises. Minkowski’s argument and
ideal factorization enter through the former premise. The kernel also checks rational arithmetic
for the analytic estimates, calibration inequalities, cap and order implications, unit boxes, the
finite exponent sieve and explicit representatives. The audit covers 106 theorems.
    The top-level result classified is a formal bookkeeping implication over two explicit
premises. Fix a canonical coordinate triple t, its proposed positive orders, a field row and
k ≥ 6. The predicate inside tests M 2 ≤ 282 by an ordered quadratic sign calculation. The
premise spectral takes the certified inequality against the lower grid for 41 log 2 to inside.
The premise search takes inside and order-five fullness to membership of the triple and order
list in the catalog. Lean uses coverage and lowerOrder, then filters by k. The corollary
classifiedRange derives a contradiction for every k ≥ 6 with these premises and the asserted
fullness. The kernel proves neither premise. Identifying the data with canonical algebraic triples
and justifying the enumeration and sieve algorithms use the proofs in the text. The statement
concordance records the details.
    The reporting commands in Report.lean expose the derived integers separately from the
kernel proofs. A standalone SymPy and mpmath script in checks shares no code with the
verifier. It compares the fee and eighteen gains against their closed forms, checks all local
budgets, recomputes the directed endpoints and the 20 cap fractions, and checks the units and
catalog. It also checks the small prime ideals by determinants and the lower witnesses by an
independent unit-balanced enumeration.


A     Theorems 2.1 and 3.3 and Lemma 2.2 of [E]
The reference [E] is an unrefereed external preprint. We assume the indicated consequences and
give no proof of the spectral estimates themselves. We use the edition of 14 December 2026,
whose LaTeX source has SHA-256 digest

            4d673ba425def965b955bb45a11b4313a7dc436b6a56e2169c65fb58eb5eb98e.

This is the first entry in verify/foundations.sha256. The statements in §A.2 are quoted
verbatim, with references resolved to their original numbers and equation tags prefixed by E.
The surrounding definitions are condensed from Section 2.1 of [E]. Inside §A.1 and §A.2 the

                                               24


symbols θ, s, η, ε, M, A, B, H, T have the meanings of [E]. In §A.3 the reflection sign of [E] is
always written with its arguments as η(u, u′ ), while η alone is the excess of (2). Equation tags
E2.1, . . . refer to the numbering of [E].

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

                                                         25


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


                                                       26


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


                                             27


References
[E] OpenAI. Absolute spectral height inequalities on the projective line. Preprint, 14 December
    2026, Theorems 2.1 and 3.3 and Lemma 2.2. Manuscript.

[B] OpenAI. Beal’s conjecture and primes of order three. Preprint, 14 December 2026, Sections
    3 to 6. Manuscript.

[R] L. Eriksson. Primitive 4-full sums in real quadratic fields. Manuscript, 16 December 2026.

[K] L. Eriksson. Primitive k-full sums in three Euclidean rings. Manuscript, 16 December 2026.

[Q] L. Eriksson. Primitive k-full sums in ten rings of integers. Manuscript, 16 December 2026.

[F] L. Eriksson. Primitive k-full sums in five real quadratic Euclidean rings. Manuscript, 16
    December 2026, ARR-2026-1WV0KZE3TQ8E2907.

[G] L. Eriksson. Primitive k-full sums in five further real quadratic Euclidean rings. Manuscript,
    17 December 2026.

[J] L. Eriksson. Primitive k-full sums in the last six norm-Euclidean real quadratic rings.
    Manuscript, 17 December 2026.
                 √
[H] M. Harper. Z[ 14] is Euclidean. Canadian Journal of Mathematics 56 (2004), 55 to 70.

[L] F. Lemmermeyer. The Euclidean algorithm in algebraic number fields. Survey, Sections 4
    and 12, real quadratic fields and tables.


                                               28
