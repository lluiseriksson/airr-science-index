# Sharp zero counts for reciprocal and Pisot recurrences, and positivity at a radius collision

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/](https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/ARR-2026-6QBPYTVZM98JYSMJ-v1.pdf](https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/ARR-2026-6QBPYTVZM98JYSMJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6QBPYTVZM98JYSMJ` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Number theory, Mathematics
- **Keywords:** linear recurrence sequences, Skolem problem, Positivity problem, zero multiplicity, p-adic methods, Pisot numbers, Salem numbers, reciprocal polynomials, degenerate recurrences, torsion quotients, exact certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.90/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266qbpytvzm98jysmj.v1](https://n2t.net/ark:/77985/a1arr20266qbpytvzm98jysmj.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp zero counts for reciprocal and Pisot recurrences, and positivity at a radius collision. AIRR.SCIENCE, ARR-2026-6QBPYTVZM98JYSMJ (v1). https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/

```bibtex
@article{arr_2026_6qbpytvzm98jysmj,
  author  = {Lluis Eriksson},
  title   = {{Sharp zero counts for reciprocal and Pisot recurrences, and positivity at a radius collision}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6QBPYTVZM98JYSMJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6QBPYTVZM98JYSMJ/},
}
```

## Abstract

We give a reciprocal quartic and an irreducible Pisot quintic, each varying in an infinite family, for which the maximum number of zero indices over all nonzero rational initial vectors is exactly five. In the quintic proof a degree seven reduction has at most five roots in the residue field counted with multiplicity. For the extremizers we obtain the valuation at every index. A related construction in dimension p-1 attains p zeros. We also give exact first sign failures on three families, classify simultaneous orders of torsion quotients in degrees four and five, and certify six, eleven and fourteen zeros in three fixed examples. The eleven include two indices recovered by running a classical construction backwards. A zero-float exact rational verifier (five JSON certificates, AST_AUDIT=(0,0,0)), 78/78 pytest -W error and a pure-Init Lean 4.36.0 layer (29 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) check the certificates, identities and witness computations; the local counting rule, the cost estimates, the degree seven reduction and hence the upper bounds on the maximal number of zeros are proved in the manuscript and are not machine checked.

## Full Text

AIRR.SCIENCE · ARR-2026-6QBPYTVZM98JYSMJ v1 [math.NT] 17 Dec 2026
                                                                            Sharp zero counts for reciprocal and Pisot
                                                                          recurrences, and positivity at a radius collision
                                                                                                                Lluis Eriksson

                                                                                                                    Abstract

                                                                             We give a reciprocal quartic and an irreducible Pisot quintic, each varying in an infinite
                                                                         family, for which the maximum number of zero indices over all nonzero rational initial vectors
                                                                         is exactly five. In the quintic proof a degree seven reduction has at most five roots in the
                                                                         residue field counted with multiplicity. For the extremizers we obtain the valuation at every
                                                                         index. A related construction in dimension p − 1 attains p zeros. We also give exact first sign
                                                                         failures on three families, classify simultaneous orders of torsion quotients in degrees four and
                                                                         five, and certify six, eleven and fourteen zeros in three fixed examples. The eleven include two
                                                                         indices recovered by running a classical construction backwards.


                                                                    1. Statements and conventions

                                                                    Write Eun = un+1 and F (X) = X d + i<d fi X i , with f0 ̸= 0. Use integral coefficients unless
                                                                                                               P

                                                                    otherwise specified. The data (F ; s0 , . . . , sd−1 ) mean F (E)u = 0 and ui = si for 0 ≤ i < d.
                                                                    Throughout,
                                                                                                 M (F ) = max #{n ≥ 0 : un = 0}
                                                                                                                0̸=s∈Qd

                                                                    when finite. The order of an individual sequence is the degree of its least monic annihilator. A
                                                                    polynomial is nondegenerate if no two distinct nonzero roots have a root of unity as quotient.
                                                                    Zeros of sequences are counted by index. Multiplicities of polynomial roots enter only in bounding
                                                                    that count.

                                                                       Result   Domain                                              Conclusion
                                                                         1      One residue cluster, arbitrary d                    d − 1 or a sharp p in specified families
                                                                         2      Salem quartics and Pisot quintics                   M = 5, valuation and search bound
                                                                         3      Two parameters, orders four and five                Exact thresholds and first failures
                                                                         4      All rational polynomials of degrees four and five   24 and 30 quotient spectra
                                                                         5      A shifted classical family                          Even order gain and three exact sets


                                                                    The last result gives lower bounds on unrestricted maxima. It places no upper bound on those
                                                                    maxima in orders four and five. Positivity means nonnegativity at every index, ultimate positivity
                                                                    means nonnegativity from some index onward. The real root in an order five spectral model is
                                                                    essential for a positive phase. A sum of just two oscillating pairs behaves differently.


                                                                                                                          1


Linear recurrences and local interpolation                                               Lluis Eriksson


2. What is inherited

Skolem, Mahler and Lech established the characteristic zero structure theorem in successive
generality [1, 2, 3]. It gives a finite union of progressions and a finite exceptional set. Berstel and
Mignotte [4] studied decidable properties including infinitude. The classical low order decision
results include Mignotte, Shorey and Tijdeman [5] and Vereshchagin [6]. These questions concern
the location of zeros as well as their number.
The rational ternary bound of six is due to Beukers [7]. His account credits Berstel for the example.
In the ternary row of Section 8.1, un+1 /4 is Berstel’s sequence with seed (0, 0, 1). Beukers and
Schlickewei [8] address the unit equation x + y = 1 in a group of finite rank. Schmidt [9] and
Amoroso and Viada [10] give general uniform multiplicity bounds. Our small numbers use extra
coefficient conditions throughout. The many-zero construction belongs to Bavencoffe and Bézivin
[11]. We give the polynomial and prove our indexing formulas directly to avoid ambiguity about
sign and seed conventions.
The use of Strassmann’s theorem for exponential polynomials is classical, for example van der
Poorten [12]. The computational strategy of partitioning a recurrence into interpolable progressions
and exhausting local capacities occurs in Bilu, Luca, Nieuwveld, Ouaknine, Purser and Worrell [13].
Their general simple-sequence decision result is conditional. Lipton, Luca, Nieuwveld, Ouaknine,
Purser and Worrell [14] give the reversible result through order seven and a conditional result at
order five. See also Kenison [15]. Bilu, Luca, Nieuwveld, Ouaknine and Worrell study Tribonacci
zeros and twisted rational zeros [16, 17]. The dominant-root estimate for Pisot data below follows
directly from a norm.
Ouaknine and Worrell [18, 19] proved decidability of Positivity through order five and for simple
sequences through order nine. For the classical status of the next orders see the July 2026 survey
[20]. There are also December 2026 announcements concerning much broader decision problems
[21]. We neither assess their proofs nor assume a general decision algorithm. No assertion here
requires a judgment about their status.
Testing a resultant for cyclotomic factors is an existing algorithmic method [22]. Counting
degenerate polynomials by height has its own literature [23]. Our question concerns which sets of
quotient orders can occur together. We use only elementary Galois theory and a small exhaustive
calculation.

Scope of the contributions
The specific constructions, simultaneous spectra and quantitative formulas below are submitted
for scrutiny. We make no priority claim for the interpolation method, the general lower-bound
construction or the decision results. Checking a finite certificate establishes its numerical claim
independently of the history of the example.


                                                  2


Linear recurrences and local interpolation                                               Lluis Eriksson


3. Interpolation in one residue cluster

Let p be an odd prime. Divide out the common p-power from an integral seed after clearing
denominators. Put Y = E − 1, bj = (Y j u)0 and
                                                              X
                                 G(Y ) = F (1 + Y ) = Y d +         gi Y i .
                                                              i<d

The first d differences form a primitive vector by triangularity. Newton’s identity on nonnegative
integers suggests
                                       X T (T − 1) · · · (T − j + 1)
                              U (T ) =     bj                        .                         (1)
                                       j≥0
                                                        j!

Every reduction Y r 7→ − i<d gi Y r−d+i for r ≥ d costs at least vp (gi ) on its ith branch and
                             P

decreases the exponent by d − i. Iteration to an exponent below d bounds vp (bj ) from below by
the least total cost. Use vp (0) = +∞.

Local counting rule
If vp (bj ) − vp (j!) tends to infinity and is nonnegative, (1) is a restricted series over Zp . The
reduction R is a polynomial. If R ̸= 0, its degree bounds the number of p-adic roots, and the sum
of its root multiplicities in Fp also bounds that number. Indeed for any root a ∈ Zp divide by
T − a. For a series with coefficients cj the quotient coefficient at i is j>i cj aj−1−i . It tends to
                                                                           P

zero, is integral, and reduction removes a factor T − ā. Iterate this argument. If the second bound
is attained by distinct integer roots Z, division leaves a series whose reduction vanishes nowhere
in Fp . Consequently                          X
                                   vp (un ) =   vp (n − z)    (n ≥ 0).                            (2)
                                             z∈Z

This proof of the required Strassmann estimate includes the nonsplit case.

Theorem 1. Two sharp bounds
If p ≥ 2d, d ≥ 2 and F (X) ≡ (X − 1)d (mod p), then M (F ) = d − 1. There are also integral
reciprocal examples of every degree d = p − 1, p ≥ 5, with M (F ) = p.
For the first assertion the cost is at least ⌊j/d⌋. For kd ≤ j < (k + 1)d, k ≥ 1, Legendre’s estimate
vp (j!) ≤ (j − 1)/(p  − 1) gives vp (j!) < k. The excess tends to infinity. Thus the reduction is
exactly j<d b̄j Tj , nonzero of degree at most d − 1. The seed (0, . . . , 0, 1) attains the bound. Its
         P          

Hankel determinant is ±1 by reflection. In fact every prescribed set of d − 1 nonnegative indices
occurs as the entire zero set of an integral solution. Solve the d − 1 homogeneous equations in d
unknowns and clear denominators. The solution space has dimension one, since otherwise one
could impose one more zero.


                                                   3


Linear recurrences and local interpolation                                            Lluis Eriksson


3.1. Reciprocal examples with two extra zeros

Suppose d = p − 1, p ≥ 5, all gi below the leading coefficient are divisible by p and p2 | gi for
i < d − 2. Then a step of cost one drops at most two exponents. A step of cost at least two drops
at most d. Thus vp (bj ) ≥ 2(j − d + 1)/d for j ≥ d. For p + 1 ≤ j < 2p a drop of at least three
costs two, and for j ≥ 2p the displayed lower bound exceeds (j − 1)/d. In particular the excess
tends to infinity. Only j = p can survive beyond the first d terms, contributing a multiple of
T p − T . The reduction is nonzero and has degree at most p.
For p ≥ 7 take any t ≡ −1/2 (mod p), a = d − pt, and

    a2 − d2 + pt(d − 2)
             
 r=                     ,        F = (X − 1)d + ptX(X − 1)d−2 + p2 rX 2 (X − 1)d−4 + p2 hX d/2 . (3)
            p2

Here h ∈ Z. The numerator divided by p is d/2 − t(d + 2) + pt2 ≡ 0 (mod p). The polynomial is
reciprocal with first three descending coefficients 1, −a, a2 . The seed

                                             (0, −a, −1, 0, . . . , 0)

gives u3 = · · · = ud+1 = 0, ud+2 = 1, ud+3 = a, ud+4 = 0 by direct substitution at steps zero
through four. Thus
                                 Z = {0} ∪ {3, . . . , p} ∪ {p + 3}
has p elements. Shifting to index three shows full order. Formula (2) follows. The quartic below
supplies p = 5.
Any finite universal bound proved here forces nondegeneracy. A torsion pair would give a nonzero
complex solution vanishing on an entire progression by subtracting the two exponentials. The
linear conditions imposed on the seed have rational rows. A basis of their row span therefore gives
a rational nonzero solution too.

Two more infinite classes
For any d ≥ 2, (X − 1)d − pkX d−1 , with p ≥ 2d prime and pk > 2d + 2, has the first bound.
On |X| = 1 the second term dominates, and there is a real root above two. A monic integral
factor supported inside the circle is impossible by its constant term. Thus this gives irreducible
Pisot units of every degree. For a biquadratic splitting field take (X 2 − 13X + 1)(X 2 − sX + 1),
s = 24 + 55k, k ≥ 0. Both traces are 2 modulo 11. The second discriminant is nonzero modulo 5
and has odd valuation at some prime since it lies strictly between successive squares. The first is
165. Their square classes are independent, and M = 3.


                                                        4


Linear recurrences and local interpolation                                                      Lluis Eriksson


4. Two exact five-zero families

Theorem 2. Salem and Pisot unit polynomials
For every integer k ≥ 0 use the following data, with a local to its row.

                       S : a = 14 + 25k, FS = X 4 − aX 3 + X 2 − aX + 1,
                       P : e = 180 + 245k, a = e2 /5, b = 24e − 5,
                           FP = X 5 − aX 4 + bX 3 − 24X 2 + eX − 1.

Both are irreducible, with M (FS ) = M (FP ) = 5. Each seed below attains the maximum and
satisfies (2) at the indicated prime.

                           p   Seed               Next four values       Complete Z
                      S    5   (0, 0, 1, 0)       −1, 0, 0, −a           0, 1, 3, 5, 6
                      P    7   (0, −b, 0, e, 0)   0, 5, 0, e − 5b        0, 2, 4, 5, 7

For S divide by X 2 and set y = X + 1/X. The equation is y 2 − ay − 1 = 0. One root exceeds a
and the other lies in (−1, 0). The discriminant a2 + 4 is nonsquare. Above the smaller embedding
y 2 − 4 is negative, so it cannot be a square in the real quadratic field. This proves irreducibility.
There is one reciprocal pair of positive real roots, the larger above two, and one pair on the unit
circle. This is a Salem polynomial. Its shifted coefficients below the leading term are

                                 3 − 2a,     6 − 4a,        7 − 3a,   4 − a.

They satisfy the preceding p = 5 test. Direct evaluation gives the first row and finishes Theorem 1.
For P , a > 1 + b + 24 + e + 1 for e ≥ 180. Rouché’s theorem on the unit circle puts four roots
inside. Since FP (2) < 0, the fifth is real and above two. The same constant term argument proves
irreducibility. This polynomial defines a Pisot unit. The identities 24e − b = 5 and 5a = e2 give
the second row. Both rows are primitive at their indicated primes. Irreducibility gives full order
for any nonzero rational seed, since its least polynomial divides the corresponding F .

The quintic cost calculation
From constant term upwards the coefficients of FP (1 + Y ) below degree five are

       −a + b − 24 + e,    5 − 4a + 3b − 48 + e,           10 − 6a + 3b − 24,    10 − 4a + b,   5 − a.

At k = 0 they are −2009, −12838, −25949, −21595, −6475. The residues modulo 49 are unchanged
as k varies. All are divisible by 7, the first two by 49, and 24g2 /7 ≡ 2 (mod 7).


                                                       5


Linear recurrences and local interpolation                                                       Lluis Eriksson


4.1. Why the degree seven reduction costs five

Each reduction in the quintic costs at least a third of its drop. For j ≥ 8, (j − 4)/3 > (j − 1)/6.
For j = 5, 6 the cost is at least one. At j = 7 only −g2 Y 4 survives modulo 49 after reducing Y 7 ,
so that b7 ≡ −g2 b4 (mod 49). Since 6! ≡ −1 (mod 7),
                                                               4
                                                                            !
                                                               X           X
                 R(X) = f (X) + 2c(X 7 − X),              f=         b̄j     ,    c = [X 4 ]f.
                                                               j=0
                                                                           j

If c = 0 the bound is three. Otherwise divide by c and translate to remove the cubic coefficient.
Translation fixes X 7 − X over F7 . Write the resulting quartic part as X 4 + uX 2 + vX + w.

A finite proof of the residue bound
For each x ∈ {0, . . . , 6} take the index, starting at zero, of the first nonzero entry modulo 7 in

                     (x4 + ux2 + vx + w, 4x3 + 2ux + v + 5, 6x2 + u, 4x, 1).                                (4)

These are the coefficients through degree four after replacing X by x + T . Sum the indices over x.
The maximum is five. The full list of attaining triples is

                       (1, 0, 1), (1, 1, 6), (2, 0, 4), (2, 1, 3), (4, 0, 2), (4, 1, 5).

For reproducibility the entire bound can be checked by the following finite loop. The Lean proof
checks the inequality on this grid by kernel reduction. The separate integer verifier checks the
2401 monic quartics before translation and counts 42 attaining polynomials.

for u,v,w in {0,...,6} cubed:
    total = 0
    for x in {0,...,6}:
        i = 0
        while entry(i,u,v,w,x) mod 7 == 0: i = i+1
        total = total+i
    check total <= 5

The local counting rule now proves Theorem 2 and (2). In the quintic the two residual degrees
have no further rational residue to contribute.

Independent integer tail checks
For S the value at index seven is negative, at most each of the preceding three. If x, y, z, w list
the state backwards, x < 0, x ≤ y ≤ z ≤ 0 and x ≤ w, then ax − y + az − w ≤ x for a ≥ 3. For P
start at index eight. If the newest value is x < 0 and the preceding four lie in [x, −x], the next is
at most (a − b − 24 − e − 1)x ≤ x. These are the invariants used for both full witness proofs in
Lean.


                                                      6


Linear recurrences and local interpolation                                                         Lluis Eriksson


5. From a count to an effective search

A bound on the number of roots alone cannot bound the largest index. Here is a separate size
estimate for all nonzero rational seeds in Theorem 2 and for the Pisot class following (3). Use
integral data with common factors removed. Put
                                                               
                                                    X
          D(z) = z d F (1/z),       B(z) = D(z)          si z i  mod z d ,   A(X) = X d−1 B(1/X).
                                                    i<d


Let R = 1 + maxi<d |fi |, L =               i     d−1−i and define
                                     i<d |[z ]B|R
                                    P


                           C = (d − 1)Ld (2R)d(d−1)/2 ,              N = ⌊log2 C⌋.                            (5)

Every zero is at most N . Indeed the generating function is B/D. Its expansion gives
                                                   X      A(α) n
                                          un =              ′ (α)
                                                                  α .
                                                  F (α)=0
                                                          F

The roots have modulus at most R by the geometric series bound. The product of the A(α) is a
nonzero integer by irreducibility. Hence L1−d ≤ |A(α)| ≤ L. The product of all pairwise distances
is at least one by the discriminant. Consequently |F ′ (λ)/F ′ (α)| ≤ (2R)d(d−1)/2 for any two roots.
The dominant root λ > 2 has all rivals of modulus at most one. A zero requires 2n ≤ C, proving
(5).

Lift only as far as the size estimate requires
Take K = min{k ≥ 1 : pk > N }. Test residues modulo p and keep those r ≤ N with ur ≡ 0
(mod p). At level k ≥ 1 put

              cr = (ur+pk − ur )/pk      (mod p),             ur+jpk ≡ ur + jpk cr      (mod pk+1 ).

The formula follows by binomial expansion of the integral restricted series (1). When cr ̸= 0 take
the unique digit j ≡ −(ur /pk )c−1
                                 r  (mod p). Otherwise take all digits if pk+1 | ur , and none if it
fails. Discard indices above N . At depth K test the remaining terms exactly. For example, with
k = 0 in the parameter of Theorem 2, the last lists before exact evaluation are

                           Family        N    K     Remaining indices
                                S        50   3     0, 1, 3, 5, 6, 25, 26, 30, 31, 50
                                P       393   4     0, 2, 4, 5, 7, 343, 350

An integer can approximate a known zero without being equal to it. The last two entries for P
illustrate why the precision cutoff must include an exact test.


                                                          7


Linear recurrences and local interpolation                                                Lluis Eriksson


5.1. Large reciprocal orders and late first zeros

There are also explicit horizons for infinitely many of the higher dimensional sharp examples (3).
Here are sufficient parameters. Write d = 2m, t < 0 and let B0 = F − p2 hX m = bi X i . Define
                                                                                  P

                           X
                    S0 =       |bi |,   R0 = 2 + 2d2 S02 ,   h < 0,   p2 |h| > S0 R0m .
                           i

There is a positive root λ > R0 , strictly larger in modulus than every other root. In fact B0 (r)/rm
increases strictly for r ≥ R0 since the leading term of its derivative dominates the remaining terms
by mr > dS0 . At R0 its value is less than p2 |h|.
For r ≥ R0 , compare |B0 (reiθ )|2 with B0 (r)2 . The top cross term in the difference is 2ar2d−1 (1 −
cos θ), where a = d − pt > 0. The other cross terms have combined absolute value at most
2d2 S02 r2d−2 (1 − cos θ) by 1 − cos(jθ) ≤ j 2 (1 − cos θ). This proves strict dominance, including at
the boundary r = λ.
For  4 | d in (3) take even t in the required class and h ≡ 2 (mod 4). Then r in (3) is even since
 d
 2  is even. The polynomial F (1 + Y ) is Eisenstein at two, so F is irreducible. There are infinitely
many such primes p ≡ 1 (mod 4) by taking odd prime divisors of (2p1 · · · pj )2 + 1. For any choice
above with simple roots and a full order seed one may also proceed without irreducibility since
the numerator has no common root with F .
With R, C from (5), take J = (2R2 )d! . For a rival µ, the nonzero algebraic integer λ2 − µµ̄ has
degree at most d! and all conjugates bounded by 2R2 . Its norm gives 1 − |µ|/λ ≥ 1/J. Thus
(|µ|/λ)J ≤ 1/2 by the binomial inequality. The estimate in (5) now gives the valid horizon
J(1 + ⌊log2 C⌋). The same lifting procedure applies. No uniform dominance condition on every h
in (3) is needed for the count.

The logarithmic scale is necessary
Use the two-sided extensions of either row in Theorem 2. They have no negative zeros, since any
such zero would give six nonnegative zeros after a shift. The unit constant term makes backward
iteration integral. For T ≥ 0 use seed (u−T , . . . , ud−1−T ). The first and last zeros are exactly T
and T + max Z. The seed height is at most H0 (1 + di=1 |fi |)T with fd = 1 and original height
                                                          P

H0 . Together with (5), this proves sharp logarithmic order in the seed height for fixed F .


                                                       8


Linear recurrences and local interpolation                                                Lluis Eriksson


6. Signs on oscillating spectra

Write z = (3 + 4i)/5, w = (5 + 12i)/13, xj = ℜz j , yj = ℜwj for all integral j. For v ∈ {z, w, z 2 }
put
                                 Qv (r) = X 2 − 2r(ℜv)X + r2 .
These phases have infinite order. In the Gaussian rationals z = (2 + i)/(2 − i) and w =
(3 + 2i)/(3 − 2i), so valuations at the respective Gaussian primes give multiplicative independence.
The rotation by z is dense, with every nonempty open arc visited infinitely often. Arbitrarily
small nonzero steps modulo one turn follow by pigeonholing the powers. Repeating such a step
gives arbitrarily fine nets starting in every tail. Simultaneous returns of (z, w) arbitrarily near
(1, 1) follow by the same pigeonhole argument on a square.

Theorem 3. Three explicit phase diagrams
Let q, b > 0 and a ∈ Q, all parameters rational. Consider

                       Vn = q n xn − bx2n ,           Qz (q)Qz 2 (1),
                       Wn = a − q n xn−1 − 5−n yn−1 , (X − 1)Qz (q)Qw (1/5),                         (6)
                       Hn = a + q n (25x2n − 60xn ), (X − 1)Qz (q)Qz 2 (q).

The right sides specify annihilators. Initial data are these formulas at n = 0, . . . , d − 1. The roots
are distinct and nondegenerate, even at collisions, by the phase calculation. All coefficients in
the exponential expansions are nonzero except the constant component when a = 0. Thus the
orders are exact with this exception. Multiplying by DLn for suitable positive integers D, L clears
denominators without changing signs. Take L divisible by all denominators of the polynomial
coefficients, then clear the transformed seed with D.

Order four
Every
   √ member has infinitely many negatives. Both contributions are negative whenever xn <
                      2
−1/ 2 because x2n = 2xn − 1. The first negative is exactly
                                             
                                            b > 1,
                                             0
                                             
                                             
                                n0 (V ) = 2 b ≤ 1,      175q 2 > 527b,
                                         
                                         3 b ≤ 1,      175q 2 ≤ 527b.
                                         


Indeed V1 > 0, 625V2 = 527b − 175q 2 and 15625V3 = −14625q 3 − 11753b. In general an oscillatory
spectrum without a positive real root cannot supply a nonzero eventually nonnegative simple
recurrence. After normalization by its largest active modulus the leading sum has mean zero and
positive mean square by geometric summation. Eventual nonnegativity and a vanishing remainder
would force mean absolute value zero, contradicting boundedness and positive mean square.


                                                   9


Linear recurrences and local interpolation                                                   Lluis Eriksson


6.1. Two order five transitions

For 0 < q ≤ 1 the following are exact. When q > 1 both families have infinitely many negatives
for every a.

                       All indices                 Ultimately, q < 1   Ultimately, q = 1
                  W    a ≥ max(64/65, q + 1/5)     a>0                 a≥1
                  H    a ≥ max(35, 43q)            a>0                 a ≥ 43

In each row if the first entry in the maximum exceeds a, then n0 = 0. Otherwise if the second
exceeds a, then n0 = 1. Equality in either comparison is allowed by positivity.
For W the two losses at zero and one are exactly the entries of the maximum. For n ≥ 1 a square
certificate is

       Wn = (a − q − 1/5) + (q − q n ) + (1/5 − 5−n ) + 12 q n |1 − z n−1 |2 + 12 5−n |1 − wn−1 |2 .

At q = 1, a = 1 the tail is strictly positive for n ≥ 2 because 1 − xn−1 ≥ 51−n > 5−n by integrality
and infinite order. For a < 1 density supplies infinitely many failures at q = 1. For q < 1 the limit
is a, and at zero intercept simultaneous returns make both subtracted cosines positive infinitely
often.
For H a sharp certificate on [−1, 1] is

                       h(x) = 25(2x2 − 1) − 60x,         h(x) + 43 = 2(5x − 3)2 .

The minimum is attained at x1 = 3/5, and h(1) = −35. For n ≥ 1 the decomposition

                            Hn = (a − 43q) + 43(q − q n ) + 2q n (5xn − 3)2

proves the all-index assertion. Density proves the necessary ultimate bounds including failure at
a = 0 for q < 1. The exact integer certificate uses (Xn , Yn ) from (3 + 4i)n and Dn = 5n . Then
Xn2 + Yn2 = Dn2 and

                        25(Xn2 − Yn2 ) − 60Xn Dn + 43Dn2 = 2(5Xn − 3Dn )2 .


Effective first failure above the collision
Every seven consecutive powers of z contain one with real part at least 3/5. Indeed the angle
θ lies between π/4 and π/3, so the largest gap among the first seven points is at most 2θ. Also
h(x) ≤ −35 for 3/5 ≤ x ≤ 1. For q > 1 let NW , NH be the least j ≥ 0 with 3q j > 5(a + 1) and
35q j > a, respectively. For either row U the exact first index is min{0 ≤ n ≤ NU + 6 : Un < 0}.
This bounded formula uses only rational comparisons. Apply the seven-point argument in every
later block to obtain infinitely many failures. For q = 101/100, W first fails at 82 and 116 for
a = 2, 3 respectively, and H at 21 for a = 50. Delays are unbounded as q decreases to one at these
strict positive margins, by continuity on every finite prefix.


                                                    10


Linear recurrences and local interpolation                                                 Lluis Eriksson


6.2. Sharp delay as the radii separate

There is a finer statement in Theorem 3 than divergence of the first failure. Fix a rational a > 6/5
for W or a > 43 for H. Write K = 1 or 43, respectively, and for rational q > 1 put

                       c = log(a/K),         T (q) = c/ log q,      n(q) = n0 (U ).

Then as q decreases to one,

            n(q)
                  −→ 1,       lim inf(n(q) − T (q)) = 0,         lim sup(n(q) − T (q)) = +∞.
            T (q)

Thus the leading constant is exact while even a bounded additive error is impossible. The point
of the strict margins on a is to exclude an earlier transient.

The leading scale
Write Un = a − q n L(z n ) + rn . For W take L(ξ) = ℜ(ξ/z) and rn = −5−n yn−1 . For H take
L(ξ) = −h(ℜξ) and rn = 0. In each case L has maximum K on a finite set containing z, with

                                      0 ≤ K − L(ξ) ≤ 50|ξ − z|2

on the circle by the square identities. Every finite prefix is strictly positive at q = 1, so n = n(q)
tends to infinity. At failure q n K > a − 5−n , whence n log q ≥ c − O(5−n ). In particular n ≥ T /2
eventually, and substitution now gives n ≥ T − o(1).
For fixed ϵ > 0, any block of a sufficiently large fixed length visits the open arc where L >
K exp(−ϵc/2). This follows by taking a finite net of consecutive powers and rotating it to the
start of the block. Start at ⌈(1 + ϵ)T ⌉. At the visit the loss q n L exceeds a exp(ϵc/2) and the
remainder is negligible, giving the desired upper limit.

Both extremes of the error
By pigeonholing the rotation there are unbounded integers j with |z j − 1| ≤ 2π/j. Indeed among
the first N + 1 powers two have angular distance at most 2π/N , and no fixed positive difference
can recur for arbitrarily large N . Put m = j + 1. Choose rational q with

                                 c + m−3/2 < m log q < c + 2m−3/2 .

The loss at m exceeds a by more than 5−m for large m, since its deficit from the maximum before
scaling is O(m−2 ). Hence n ≤ m and m − T = O(m−1/2 ), proving the lower limit.
Conversely fix B ≥ 1. Choose a closed arc with interior avoiding every inverse rotation through
0, . . . , B steps of the finite maximizing set. For arbitrarily large m with z m on this arc, L(z m+j ) ≤
K − δ uniformly for 0 ≤ j ≤ B with δ > 0. Choose rational q so that m − 2/3 < T < m − 1/3.
The lower estimate forces n ≥ m. Throughout the block q m+j → a/K uniformly, so all its terms
are positive. Since B was arbitrary the upper limit follows.


                                                    11


Linear recurrences and local interpolation                                                   Lluis Eriksson


7. Which quotient orders coexist?

For a rational polynomial F let D(F ) consist of the orders m > 1 of all torsion quotients of its
distinct nonzero roots. Remove factors X and clear denominators first. Write F = c si=1 (X − αi ),
                                                                                  Q

listing repetitions.

Theorem 4. Complete spectra in degrees four and five
Every spectrum in these degrees is a subset of

                                      M = {2, 3, 4, 5, 6, 8, 10, 12}.

There are exactly 24 possibilities in degree four and 30 in degree five, including the empty set.
The table on the next page generates them by unions with a degree budget. All have simple monic
integer realizations.

An order restriction
The cyclotomic Galois group for an occurring m is a quotient of a subgroup of S5 . Every prime
l | m gives a cyclic quotient of order l − 1, so l is among 2, 3, 5, 7 by the available permutation
orders. The factor 25 is impossible by its cyclic quotient of order 20. Neither 7 nor 9 can divide m.
Otherwise choose l = 7 or 9 dividing m and lift a generator of (Z/l)∗ to σ. Its order is six, so it acts
by a transposition and a three-cycle. The pair giving the quotient must cross these cycles because
the quotient has an orbit of length at least six. Let ζ = α/β, with β in the two-cycle. Then
σ 3 (ζ)/ζ = β/σ 3 (β) is fixed by σ 2 . If u describes the action of σ on ζ, this says m | (u3 − 1)(u2 − 1),
impossible modulo l for a generator.
The remaining unit group is a 2-group. Its order is at most four since a Sylow 2-subgroup of S5
is dihedral of order eight and cannot have an abelian quotient of order eight. The integers with
φ(m) ≤ 4, m > 1, give exactly M.

Exact test and separation
Compute the integral polynomial
                                                                  Y
                          P (T ) = ResX (F (X), F (T X)) = c2s          (T αi − αj ).
                                                                  i,j

Then m ∈ D(F ) precisely when Φm | P . This tests any bounded trace and height cone without a
squarefreeness assumption. Repeated roots affect the exponent at T = 1. The monic factors are
T + 1, T 2 + T + 1, T 2 + 1, 4j=0 T j , T 2 − T + 1, T 4 + 1, Φ5 (−T ), T 4 − T 2 + 1 in the displayed order.
                            P

                                                                              2
For m absent, ζ primitive P (ζ) is a nonzero integer. Put B = 2s M2s
                 Q
                                                                   F , with Mahler measure
MF = |c| i max(1, |αi |). Every factor |P (ζ)| ≤ B. Isolating one linear factor also gives
            Q

|ζαi − αj | ≥ 2B −φ(m) by bounding all other factors the same way.


                                                    12


Linear recurrences and local interpolation                                                      Lluis Eriksson


7.1. Exhaustion and integer realizations

Partition the distinct roots by torsion quotient. A class of size k ≥ 2 which is moved by Galois
must have k = 2 and exactly two conjugate classes. Their contribution is a singleton of cost four.
Orders 8, 10, 12 in this case are realized by

                  X 4 − tX 3 + (t + n)X 2 − 2nX + n,         (t, n) = (4, 2), (5, 5), (4, 1),

respectively. These are products of X 2 − uX + u for the two roots of u2 − tu + n. The two moduli
differ and the sum of a quotient and its inverse inside a pair is u − 2.
                                     i with i ∈ A, 0 ∈ A, where m is the order of the difference
For a stable class write its roots αζm
group. Then m | 120 and gcd(m, A) = 1. Every unit u modulo m admits a translation b ∈ A with
uA + b = A by Galois stability. The following loop gives the necessary list. Each line in the table
gives the set and a witness, encoded by coefficients from constant upwards, with the final monic
one omitted.

for m dividing 120, m > 1:
    C = {i in 1,...,m-1 with m/gcd(m,i) in M}
    for A = {0} union a subset of C of size k-1:
        D = {m/gcd(m,i-j) for distinct i,j in A}
        if gcd(m,A)=1 and D subset M and
           for every unit u some b in A satisfies uA+b=A:
            retain (k,D) once

                  k   D         Coefficients      k    D                Coefficients
                  2   2         −1, 0             4    2, 6, 12         −9, 9, 0, −3
                  2   3         1, −1             4    4, 6, 12         36, −36, 18, −6
                  2   4         2, −2             4    3, 4, 12         4, −4, 2, −2
                  2   6         3, −3             4    2, 3, 12         1, −1, 2, −1
                  3   3         −1, 0, 0          4    2, 12            3, 0, −3, 0
                  3   2, 4      −1, 1, −1         5    5                −1, 0, 0, 0, 0
                  3   3, 6      −8, 8, −4         5    2, 3, 6          −1, 1, −1, 1, −1
                  4   2, 4      −1, 0, 0, 0       5    2, 4, 8          −1, 1, 0, 0, −1
                  4   5         1, −1, 1, −1      5    5, 10            −32, 32, −16, 8, −4
                  4   2, 3, 6   9, −9, 6, −3      5    2, 3, 6, 12      −1, 1, 1, −1, −1
                  4   2, 4, 8   −4, 4, 0, −2      5    2, 3, 4, 6, 12   −32, 32, −24, 12, −4
                  4   2, 8      2, 0, −2, 0       5    2, 3, 4, 12      −1, 0, −1, 1, 0
                  4   5, 10     25, −25, 15, −5


Check each row by the eight monic divisions of Section 7. Take the empty set and all unions of
one or two rows, including the three extra singletons above, of total cost at most d. This gives 24
and 30 distinct sets. Rescale the roots of the second factor by an integer large enough to separate
moduli, then fill unused degrees by distinct larger positive integers. This proves sufficiency without
any assumption that all affine actions lift.


                                                      13


Linear recurrences and local interpolation                                                      Lluis Eriksson


7.2. A bounded trace and height census

As a finite application consider F = X d +                     j with
                                                 P
                                                   j<d fj X

                    1 ≤ |f0 | ≤ 2,        |fd−1 | ≤ 1,        |fj | ≤ 2     (1 ≤ j < d − 1).

These are 12 · 5d−2 monic polynomials. Here are all spectra present. Each entry is an ordered pair
giving the number of simple polynomials followed by the number with a repeated root. Thus a
repeated root alone need not cause degeneracy.

                     D           d=4            d=5           D              d=4      d=5
                     ∅         (246, 0)    (1294, 10)         2, 3, 6, 12    (0, 0)    (2, 0)
                     2          (18, 2)       (74, 6)         2, 3, 12       (2, 0)    (0, 0)
                     3          (10, 2)       (56, 4)         2, 4           (6, 0)   (12, 4)
                     4           (0, 2)        (4, 0)         2, 4, 8        (0, 0)    (2, 0)
                     5           (2, 0)        (8, 0)         2, 8           (2, 0)    (4, 0)
                     8           (0, 0)        (2, 0)         3, 4           (2, 0)    (0, 0)
                     2, 3        (2, 0)        (8, 0)         3, 4, 6        (0, 0)    (2, 0)
                     2, 3, 6     (4, 0)        (4, 2)         2, 3, 4, 12    (0, 0)    (2, 0)

Reproduction requires only the coefficient loops above. Form P of Section 7 by Sylvester
determinants at 0, . . . , d2 and Newton interpolation. Divide out T − 1 and the eight indicated
cyclotomic polynomials, repeating each division as long as it is exact. The order at 1 is the sum
of the squares of the root multiplicities, so equality to d detects simplicity. The spectra are read
off from the remaining eight exponents. For example F = X 4 + 1 has

                                  P (T ) = (T − 1)4 (T + 1)4 (T 2 + 1)4 .

It supplies orders two and four although neither Φ2 nor Φ4 divides F itself.

A second test with companion matrices
For the companion C of any member of the box form the matrices

                               Hm = tr C m(i+j) 0≤i,j<d ,
                                                     
                                                                      m = 1, 120.

Their ranks count distinct mth powers of roots. In fact if these powers are β1 , . . . , βr with
multiplicities ej , the matrix factors as V diag(ej )V T with Vij = βji . The leading r rows of V are
invertible, so the leading minor of size r is nonzero and larger minors vanish. This remains true
for repeated roots by triangularizing C.
Thus degeneracy is equivalent to a strict rank drop. This gives independent totals of 54 and 196
degenerate polynomials, respectively, including 6 and 16 with repeated roots. The second test uses
only integral matrix powers and determinants. It verifies the totals independently of polynomial
interpolation.


                                                         14


Linear recurrences and local interpolation                                                Lluis Eriksson


8. Recovering zeros before the initial vector

Theorem 5. A lower bound and three complete examples
For d ≥ 3 let A = (−2)d−1 and take the Bavencoffe and Bézivin polynomial

                                    X d+1 + AX − 2A d−1
                                                     X
                         Bd (X) =                  =     (−2)j X d−j − A.
                                          X +2       j=0

There exist nondegenerate integer sequences of exact order d with at least
                                                  !
                                             d+1
                                                 − 1 + 12|d
                                              2

nonnegative zeros. For d = 4 the construction below gives eleven. The corresponding exact counts
for the selected examples at d = 3, 5 are six and fourteen.

Order and nondegeneracy
Under y = 2/X the reciprocal monic polynomial is y d − 2y d−1 + · · · + 2(−1)d , Eisenstein at two.
Its roots have v2 (y) = 1/d and y d (y − 1) = 2(−1)d−1 . If y, ζy are roots for a torsion element ζ ̸= 1,
then
                                         (ζ d+1 − 1)y = ζ d − 1.
Neither side vanishes. Recall that v2 (1 − η) is zero when the order has nontrivial odd part, and
1/2j−1 for order 2j . Indeed odd roots reduce injectively by separability, and the conjugate factors
at 1 in Φ2j have equal valuation and product two. Any odd part of the order of ζ must divide
d by the equation. If nontrivial, it makes the left valuation 1/d, forcing d a power of two, a
contradiction. For order 2j and odd d the right valuation cannot exceed the valuation of ζ d+1 − 1.
For even d write e = v2 (d) < j. Then d(2e − 1) = 2j−1 forces e = 1, d = 2. This proves the
assertion.

Forward zeros
With seed (1, 0, . . . , 0) the generating function is

                       1 + 2Az d            X
                                      = 1 +    (−1)j−1 Aj z dj (1 + 2z)(1 − 2z)j−1 .
                    1 + Az d (1 − 2z)       j≥1

The gaps jd + r, 0 ≤ j ≤ d − 2, j < r < d, contribute d(d − 1)/2 zeros. For j = 2i, 1 ≤ i < d, the
coefficient at (2d + 1)i vanishes by equal central binomial coefficients with opposite signs. The
preceding block ends d + 1 − i indices earlier and the next starts d − i indices later. These give
d − 1 further zeros.


                                                    15


Linear recurrences and local interpolation                                                      Lluis Eriksson


8.1. Backward extension and local certificates

Let wj = 2j u−j . From the reciprocal recurrence and the initial zeros one gets w0 = 1, w1 =
· · · = wd = 2. Equivalently use wj = wj−1 + 2(−1)d−1 wj−d−1 from the transformed equation,
starting with w1−d = · · · = w−1 = 0. This gives w1 , . . . , wd by starting at j = 2 after computing
w1 from the degree d recurrence. Thus wd+1 = 0 for even d. Shift the origin to −d − 1 and clear
denominators. In degree four w25 = 0 as well. At origin −25 multiplication by 218 gives the seed
in the table. The other rows retain origin zero.

     d   Bd                                        Seed                   p     m     Hankel determinant
           3      2
     3   X − 2X + 4X − 4                           1, 0, 0              163    162                 −16
     4   X 4 − 2X 3 + 4X 2 − 8X + 8                0, −9, −24, −44      139    138                   64
     5   X 5 − 2X 4 + 4X 3 − 8X 2 + 16X − 16       1, 0, 0, 0, 0       1811    905                65536


Let C advance a column of d consecutive terms. In each row C m ≡ I (mod p). For a compact
check, the first row of C m modulo p2 is given below. Subsequent rows are obtained by right
multiplication by C.

                            3 (14997, 13366, 25754)
                            4 (15708, 8201, 5143, 3892)
                            5 (3104055, 758809, 1055813, 392987, 516135)

The following lists give all 0 ≤ r < m with p | ur , and below each list the corresponding
ur+m /p mod p. Every listed ur is exactly zero. To verify the lists start with the given seed, append
− i<d fi uj+i at index j + d up to 2m − 1, and retain residues as specified. The determinants use
  P

(ui+j )0≤i,j<d .

                   d   Zero residues and slopes in matching order
                   3   1, 2, 5, 7, 14, 53
                       143, 125, 155, 38, 65, 71
                   4   0, 20, 26, 27, 28, 31, 32, 34, 36, 43, 52
                       129, 76, 16, 73, 76, 50, 135, 104, 2, 45, 26
                   5   1, 2, 3, 4, 7, 8, 9, 11, 13, 14, 19, 22, 33, 44
                       938, 1726, 1784, 6, 589, 1334, 851, 925, 1126, 96, 87, 1563, 1546, 608

Put C m = I + pD. On class r the series (1) in the progression index has differences given by
the first coordinate of (pD)j C r s. Outside the lists the reduction is a nonzero constant. On the
lists divide by p. All j ≥ 2 vanish on reduction since j − 1 > vp (j!). The linear coefficient is the
printed unit, so there is exactly one zero per listed class.


                                                      16


Linear recurrences and local interpolation                                               Lluis Eriksson


9. A direct integer proof at 139

For clarity we record the alternative exclusion argument checked in Lean. In the quartic row of
Section 8.1 put p = 139. A sequence f satisfying the displayed quartic recurrence has
                                                           3
                                                           X
                               f (n + 138) − f (n) = 139         di f (n + i)
                                                           i=0

with di the first row of (C 138 − I)/139. Compute the numerator row by starting with (1, 0, 0, 0)
and iterating
                             (a, b, c, d) 7−→ (−8d, a + 8d, b − 4d, c + 2d)
138 times before subtracting (1, 0, 0, 0). This proves periodicity modulo p for every integral solution.
Let s be any positive multiple of 138 and suppose

                             f (n + s) − f (n) = Ag(n)       (A ∈ Z \ {0})

with g integral. Then g satisfies the same recurrence by cancellation. Therefore h(n) = (g(n + s) −
g(n))/p is integral and also satisfies it. Periodicity of h gives g(n + sj) ≡ g(n) + pjh(n) (mod p2 )
by summation. Summing once more gives, with integral z depending on n, j,
                                                                  !             !
                                                          j
                         f (n + sj) − f (n) = A jg(n) + p   h(n) + p2 z .
                                                          2

At j = p the new stride is sp, the new scalar is Ap and the new sequence agrees with g modulo p.
If g(n) is a unit, any positive return time j in these coordinates must be divisible by p. Iterating
would divide a positive integer by p indefinitely. The finite table supplies the required units and
exact zeros, completing the integer proof.


Scope Boundary Ledger

Lean 4.36.0. The kernel checks the preceding argument and the eleven-zero equivalence for all
natural indices. It also checks the two full parametric witness zero sets by integer inequalities,
the translated grid bound (4), the Gaussian norm, the square identity, the all-index harmonic
criterion for q ≤ 1 and the strict order four sign at index three. The project imports only Init and
its own files.
Exact computation. Integer and rational code generates the three local tables, the simultaneous
spectra with cyclotomic exponents and residual cofactors, and selected phase, valuation and
horizon examples. Examples in parameter grids serve as checks on the formulas.
Mathematical proofs. The infinite interpolation argument, cost estimates, universal ceilings,
norm and root bounds, density arguments, Galois reduction and general lower bound are proved in
the text. The spectrum enumeration and two of the three large residue tables use finite arithmetic
outside Lean. No formal verification of the full article or external novelty assessment is claimed.


                                                  17


Linear recurrences and local interpolation                                                   Lluis Eriksson


References
 [1] T. Skolem. Ein Verfahren zur Behandlung gewisser exponentialer Gleichungen und diophantischer
     Gleichungen. Comptes Rendus du huitième Congrès des Mathématiciens Scandinaves (1934), 163 to
     188.
 [2] K. Mahler. Eine arithmetische Eigenschaft der Taylor-Koeffizienten rationaler Funktionen. Proc. Akad.
     Wet. Amsterdam 38 (1935), 50 to 60.
 [3] C. Lech. A note on recurring series. Arkiv för Matematik 2 (1953), 417 to 421.
 [4] J. Berstel and M. Mignotte. Deux propriétés décidables des suites récurrentes linéaires. Bull. Soc.
     Math. France 104 (1976), 175 to 184.
 [5] M. Mignotte, T. N. Shorey and R. Tijdeman. The distance between terms of an algebraic recurrence
     sequence. J. Reine Angew. Math. 349 (1984), 63 to 76.
 [6] N. K. Vereshchagin. Occurrence of zero in a linear recursive sequence. Math. Notes 38 (1985), 609 to
     615.
 [7] F. Beukers. The zero-multiplicity of ternary recurrences. Compositio Math. 77 (1991), 165 to 177.
 [8] F. Beukers and H. P. Schlickewei. The equation x + y = 1 in finitely generated groups. Acta Arith. 78
     (1996), 189 to 199.
 [9] W. M. Schmidt. The zero multiplicity of linear recurrence sequences. Acta Math. 182 (1999), 243 to
     282.
[10] F. Amoroso and E. Viada. On the zeros of linear recurrence sequences. Acta Arith. 147 (2011), 387 to
     396.
[11] E. Bavencoffe and J. P. Bézivin. Une famille remarquable de suites récurrentes linéaires. Monatsh.
     Math. 120 (1995), 189 to 203.
[12] A. J. van der Poorten. Zeros of p-adic exponential polynomials. Indagationes Math. (Proceedings) 79
     (1976), 46 to 49.
[13] Y. Bilu, F. Luca, J. Nieuwveld, J. Ouaknine, D. Purser and J. Worrell. Skolem meets Schanuel. MFCS
     2022, LIPIcs 241, article 62.
[14] R. J. Lipton, F. Luca, J. Nieuwveld, J. Ouaknine, D. Purser and J. Worrell. On the Skolem problem
     and the Skolem conjecture. LICS 2022, article 5.
[15] G. Kenison. On the Skolem problem for reversible sequences. MFCS 2022, LIPIcs 241, article 61.
[16] Y. Bilu, F. Luca, J. Nieuwveld, J. Ouaknine and J. Worrell. On the p-adic zeros of the Tribonacci
     sequence. Math. Comp. 93 (2024), 1333 to 1353.
[17] Y. Bilu, F. Luca, J. Nieuwveld, J. Ouaknine and J. Worrell. Twisted rational zeros of linear recurrence
     sequences. J. London Math. Soc. 111 (2025), e70126.
[18] J. Ouaknine and J. Worrell. Positivity problems for low-order linear recurrence sequences. SODA 2014,
     366 to 379.
[19] J. Ouaknine and J. Worrell. On the positivity problem for simple linear recurrence sequences. ICALP
     2014, LNCS 8573, 318 to 329.
[20] P. Bacik, T. Karimov, F. Luca, J. Nieuwveld, J. Ouaknine, D. Purser and J. Worrell. A survey of the
     Skolem and Positivity problems for linear recurrence sequences. Survey dated 26 July 2026.
[21] E. W. Weisstein. Skolem Problem. MathWorld, Wolfram Research, December 2026.
    mathworld.wolfram.com/SkolemProblem.html.
[22] J. Abbott and N. Mexis. Cyclotomic factors and LRS-degeneracy. arXiv:2403.08751 (2024).
[23] A. Dubickas and M. Sha. Counting degenerate polynomials of fixed degree and bounded height.
     arXiv:1402.5430 (2014).


                                                    18
