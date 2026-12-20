# Algebraic boundaries for nonnegative spectra

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/](https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/ARR-2026-0WWF1DB5KD98CRHC-v1.pdf](https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/ARR-2026-0WWF1DB5KD98CRHC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0WWF1DB5KD98CRHC` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.RA, Combinatorics, Linear algebra, Combinatorics, Mathematics
- **Keywords:** nonnegative inverse eigenvalue problem, NIEP, symmetric NIEP, doubly stochastic matrices, bistochastic realizability, trace-zero spectra, Johnson-Laffey-Loewy, Gram matrices, rational realization, semialgebraic boundaries, exact certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.35/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260wwf1db5kd98crhc.v1](https://n2t.net/ark:/77985/a1arr20260wwf1db5kd98crhc.v1)

## How to Cite

> Lluis Eriksson (2026). Algebraic boundaries for nonnegative spectra. AIRR.SCIENCE, ARR-2026-0WWF1DB5KD98CRHC (v1). https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/

```bibtex
@article{arr_2026_0wwf1db5kd98crhc,
  author  = {Lluis Eriksson},
  title   = {{Algebraic boundaries for nonnegative spectra}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0WWF1DB5KD98CRHC (v1)},
  url     = {https://airr.science/papers/ARR-2026-0WWF1DB5KD98CRHC/},
}
```

## Abstract

For a real list with two exceptional eigenvalues and three copies of -2, we give a quartic test for general nonnegative realization on a two-dimensional region meeting the trace-zero line. On the ray (3+t, 3, -2, -2, -2) the threshold is the isolated root of a degree sixteen polynomial, with 0.51931098204 < t* < 0.51931098205, while the symmetric threshold is 1 and the symmetric doubly stochastic threshold after normalization is 5/3. The lower bound uses a weighted combination of the last two coefficients, maximizing over the possible locations of a triangle. In even order 2h a different argument gives a rank-three obstruction, sharp on the stated interval, along the curve r(h+s-r) = 2(h-1)s. A sign cut and a covariance estimate force a unique symmetric matrix up to permutation at equality. This yields rational spectra admitting real symmetric and rational nonsymmetric realizations but no rational symmetric realization. We also give odd-order constructions and compare both versions of bistochastic realizability with ordinary symmetry in every order at least five. An exact zero-float SymPy verifier (23 certificate records, AST_AUDIT=(0,0,0)), 75/75 pytest -W error and a pure-Init Lean 4.36.0 layer (28 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) check the finite certificates, characteristic polynomials, witnesses and ring identities; the analytic necessity arguments are given in the manuscript.

## Full Text

AIRR.SCIENCE · ARR-2026-0WWF1DB5KD98CRHC v1 [math.RA] 17 Dec 2026
                                                                    MATRIX ANALYSIS            /    INVERSE EIGENVALUE PROBLEMS


                                                                    Algebraic boundaries for nonnegative spectra
                                                                       Positive trace in order five, even orders and rational obstructions

                                                                    Lluis Eriksson


                                                                    Abstract. For a real list with two exceptional eigenvalues and three copies of −2, we give a quartic
                                                                    test for general nonnegative realization on a two-dimensional region meeting the trace-zero line. On
                                                                    the ray (3 + t, 3, −2, −2, −2) the threshold is the isolated root of a degree sixteen polynomial. The
                                                                    lower bound uses a weighted combination of the last two coefficients, maximizing over the possible
                                                                    locations of a triangle. In even order 2h a different argument gives a sharp rank-three obstruction.
                                                                    A sign cut and a covariance estimate force a unique symmetric matrix up to permutation at equality.
                                                                    This yields rational spectra admitting real symmetric and rational nonsymmetric realizations
                                                                    but no rational symmetric realization. We also give odd-order constructions and compare both
                                                                    versions of bistochastic realizability with ordinary symmetry.

                                                                    Conventions All lists are multisets of real numbers, with repetitions denoted by superscripts
                                                                    in parentheses. Write p > 0 for the Perron root. Membership in N means realization by an
                                                                    entrywise nonnegative real square matrix, and S adds symmetry. Write D for lists realized after
                                                                    division by p by a doubly stochastic matrix, and B for the symmetric doubly stochastic case. Thus
                                                                    B ⊆ S ∩ D. We give the normalization explicitly because the abbreviation DSNIEP is ambiguous.
                                                                    The boundary in one class need not transfer to another.

                                                                    Guide to the results Each threshold below is relative to the indicated domain. A superscript
                                                                    on a class will not be needed since the list specifies the order.

                                                                          Result     Domain                         Main conclusion
                                                                             1       Order five, two parameters     Exact N test and positive-trace ray
                                                                             2       Odd orders 2h + 1              Explicit N strip, sharp S and B cuts
                                                                             3       Even orders 2h                 Exact S curve inside N near two blocks
                                                                             4       Even-order boundary            Rigidity and rational square class
                                                                             5       Every order at least five      Exact D and B cost on a repeated-root family

                                                                    These are slice results. No general classification of positive-trace order five or of order six is
                                                                    assumed. The local interval in Theorem 3 is deliberately explicit. Its endpoint is only a sufficient
                                                                    range for the estimates in the proof.

                                                                    A concrete comparison          Along the ray with two positive roots 3 + t and 3 the three successive
                                                                    lower thresholds are

                                                                                      0.51931098204 < t∗ < 0.51931098205,          tS = 1,      tB = 5/3.

                                                                    At the first transition the dual quadratic has a unique maximizer. At the second every symmetric
                                                                    realization is reducible, while an irreducible general realization exists by (2) with the fixed positive-
                                                                    trace parameters of page 4. At the third the diagonal condition for the shifted rank-two matrix
                                                                    first allows normalization.


                                                                                                                       1


Algebraic boundaries for nonnegative spectra                                             Lluis Eriksson


1. Prior results and the question of attribution
The one-positive-eigenvalue theorem goes back to Suleimanova [1]. Salzmann [2] and Fiedler
[3] gave foundational constructions. In particular a real list with one positive member and
nonnegative trace admits a symmetric realization. For sj = i λji , the Johnson and Loewy and
                                                           P

London inequalities [4,5] are
                                sm
                                 k ≤n
                                      m−1
                                          skm      (k, m ≥ 1).
Indeed, for C = Ak ≥ 0, convexity bounds (tr C)m by nm−1 Ciim , and the constant walks give
                                                                 P

Ciim ≤ (C m )ii . This proves all of them whenever a witness is given.

Trace zero For conjugation-invariant lists of sum zero, Reams [6] treats order four and Meehan
[7] treats order four more generally. The trace-zero tests in order four are s2 , s3 ≥ 0 and 4s4 ≥ s22 .
In order five the Laffey and Meehan theorem [8,9] requires those inequalities and
                                                       q
                                 12s5 − 5s2 s3 + 5s3 4s4 − s22 ≥ 0.

The radical has a plus sign. For ordered real lists of order five with sum zero and λ1 ≥ −λ5 ,
Spector [10] characterizes S by λ2 + λ5 ≤ 0 and s3 ≥ 0 (including the paired case at zero). The
sign argument below belongs to the tradition of McDonald and Neumann [11] and Loewy and
McDonald [12].

Separation
      √           Johnson, Laffey and Loewy [13] proved inequivalence. Their explicit argument
uses 3 51 + ϵ, 1, 1, 1, −3, −3 and appended zeros. Egleston, Lenker and Narayan [14] discuss the
    q √ in every order at least five. On (3 + v, 3 − v, −2, −2, −2) the classical thresholds
separation
are 16 6 − 39 and 1. Cronin and Laffey [15] also obtain 1 for diagonalizable realization. On
(3 + t, 3, −2, −2, −2), the symmetric threshold 1 was credited to Hartwig and Loewy, and Meehan’s
upper construction and a weaker lower bound are recorded in [15,16]. We use that sparse pattern.
The essential question here is necessity. Positive-trace restrictions are also discussed in [17,18].
The separation for (6, 3, 3, −5, −5) appears in [17,26].

Related approaches For construction techniques and surveys see [16,19,20,21,22]. The
bistochastic problems go back to Perfect and Mirsky [23]. Mourad [24] and Cao [25] concern the
distinction between D and B. Cao also uses reversal blocks. Theorem 5 compares both classes with
S in a setting where they agree with each other. We claim no priority for any of the qualitative
distinctions above.


                                                   2


Algebraic boundaries for nonnegative spectra                                              Lluis Eriksson


2. A two-parameter criterion in order five
Consider

    Λ = (p, q, −2, −2, −2),     p + q = 6 + t,   pq = 9 + 3t − l,      t, l ≥ 0,   q ≥ −2,   p ≥ q.
                                p
Equivalently p, q = 3 + t/2 ±     t2 /4 + l. Define

                m = (15 + 3t + l)/2,                      B = 10 + 9t + 3t2 + (6 + t)l,
                 E = 60 + 28t − 12l,                      D = 72 + 24t − 8l.

The monic polynomial has coefficients 1, −t, −2m, 2tm − B, E, D. Set F (x, e) = m2 − e2 + t(B − tx)
and
                        G(x, e) = x(B − tx + t(m + e)) − t(m2 − e2 ).

Theorem 1. If t ≥ 13/25 or l ≥ 1/4, then Λ ∈ N . In the remaining rectangle, at t = 0 the test
is E ≤ m2 . For t > 0 let 0 < x < m, 0 < e < 1/10 solve

                       G(x, e) = D,       2e(B − 2tx + t(m + e) − t3 ) = t3 x.                        (1)

There is a unique such pair. Then Λ ∈ N exactly when E ≤ F (x, e). Also Λ ∈ S exactly when
p ≥ 4, and Λ ∈ B exactly when p ≥ 8 − 2t. On l = 0 the general threshold is the root specified on
page 8. On this ray the S and B thresholds are 1 and 5/3.

   To use a univariate quartic substitute x = 2e(B + t(m + e) − t3 )/(t3 + 4te) into G = D and
clear the square of the denominator. The two other tests follow from the odd-order argument on
page 9 after scaling by two.

Existence and uniqueness For 0 ≤ e ≤ 1/10, G(0, e) < D and G(m, e) ≥ m(B − tm) ≥ D + 3
by expansion. On [0, m] its x derivative exceeds or equals B − tm ≥ 10, and is below 23. Thus the
solution x(e) decreases and m − x(e) ≥ 3/23. In the second equation of (1) the left side increases
from zero to at least 2(10 − t3 )/10, whereas the right side is at most (13/25)3 (8.41). In particular
x + e < m. Define
                                                    t2
                                      β=                        .
                                          B − 2tx + t(m + e)
Then 0 < β ≤ 0.047t since B − tm ≥ 10 + 1.5t + 1.5t2 . All finite decimals in the estimates are
exact rationals.


                                                      3


Algebraic boundaries for nonnegative spectra                                           Lluis Eriksson


3. The primal matrix and a dual inequality
For any trial x, e, put z = m + e, y = m − e − x, w = B − tx, v = F − E, f = G − D + tv. The
matrix                                                  
                                           t 1 0 0 0
                                         x 0 1 0 0
                                                        
                                     A =  0 y 0 1 0                                     (2)
                                                        
                                                        
                                          0 0 0 0 1
                                           f v w z 0
has the required polynomial. Indeed the leading minors of XI − A of sizes one through three
are X − t, X(X − t) − x and H = X(X(X − t) − x) − y(X − t). The determinant is (X 2 −
z)H − w(X(X − t) − x) − v(X − t) − f . At (1) all entries are nonnegative if F ≥ E. For l ≥ 1/4
use x = m, e = 0. For t ≥ 13/25 use x = 757/100, e = 9/200. In the first case y = 0 and the
four last-row quantities f, v, w, z are polynomials with nonnegative coefficients in t, l − 1/4, with
constants 283/16, 73/64, 23/2, 61/8. In the second the same holds in t − 13/25, l, with constants
printed on page 17 and y ≥ 133/200. These checks follow by substitution into (2). At t = 0 one
may take x = m, e = 0 since mB ≥ D. Necessity there follows from [8], or from the matching
bound below.

Lemma 1. In the rectangle 0 < t ≤ 13/25, 0 ≤ l ≤ 1/4, realization implies, for every 0 < β ≤
0.047t,
                          E + βD ≤ max {F (x, e) + βG(x, e)}.                             (3)
                                           x,e∈R

   At the choice following (1), the two derivatives vanish there. Writing b = βt and c = 1 − b, the
loss at displacement (i, j) is

                           bi2 − bij + cj 2 = 14 {b(2i − j)2 + (4 − 5b)j 2 }.                     (4)

This proves necessity once the lemma is proved. In particular the certificate is positive definite
with rational data for rational t, l, β. The proof will allow arbitrary loops and directed cycles.

Matching bound Give each unordered edge on five vertices a nonnegative weight with total
2M . Write ∆ for the sum of products over unordered disjoint edge pairs. Then ∆ ≤ M 2 . Indeed,
in the graph joining disjoint edges, two nonadjacent positive weights can be merged at whichever
has the larger weighted neighborhood. The objective cannot decrease. The surviving clique has
size at most two. If an independent set has mass z > M , keep its mass fixed and merge only
outside it until the outside is a clique. For two remaining adjacent vertices their neighbors in the
set are disjoint. With√weights a ≥ b the bound is az + ab ≤ (a + b)z. Thus every independent
mass is at most M + M 2 − ∆.


                                                   4


Algebraic boundaries for nonnegative spectra                                                                   Lluis Eriksson


4. Reduction of the cycle expansion
Let ai be the diagonal entries, wij = Aij Aji , and Tij the sum of the two directed triangle products
on the complement of ij. Use Qi for the sum of directed four-cycle products off i. For an edge j
write uj for its endpoint diagonal sum and vj for their product. A bar on an edge means its three
remaining vertices, and ed denotes the elementary symmetric function of the indicated diagonal
entries. The cycle expansion gives
       X                                  X                                           X
           wj = 2m + e2 (a),        T =       Tj = B − 2tm − e3 (a) +                     (t − uj )wj ,
                                                                                      j
                           X                               X               X
            E = e4 (a) −       wj e2 (j̄) + ∆(w) +               uj Tj −       Qi ,
                           j                                j              i
                           X                      X                                   X                    X
           D ≤ −e5 (a) +           wj e3 (j̄) −         (t − uj − uk )wj wk +             (wj − vj )Tj +       ai Qi .
                               j                  j⊥k                                 j                    i

Here j ⊥ k denotes an unordered disjoint pair. The omitted five-cycle terms are nonpositive. At
zero trace this immediately gives E ≤ m2 .
   Choose an edge maximizing uj + β(wj − vj ) and label it 12. Put a = a1 , b′ = a2 , u = a + b′ ,
r = t − u, g = e2 (12), h = e3 (12), δ = ur + g. Replace w12 by x = w12 − ab′ to get weights W .
Define                                    X               X
              S = u + βx ≥ 0.4t, L =          uj wj , z =     wj , M = m + δ/2.
                                                   j̸=12                   j⊥12

The score bound follows by averaging all ten edges. We have Wj = 2M and T = B − ux + tδ −
                                                                               P

ug − h − L. Write N for the maximum sum of weights disjoint from any one edge, using W with
negative weights set to zero. Regrouping gives

                    E + βD ≤ c∆(W ) + βuxz + S(B − ux + tδ) + (βN − S)L
                                    + Sh − xg.                                                                            (5)

More explicitly, the residual nontriangle terms in E before bounding are uh − xg − J in addition to
∆(W ) − Qi , where J = j̸=12 wj (e2 (j̄) − ab′ 1j⊥12 ) ≥ 0. In D the corresponding terms outside
          P                 P

the matching sum with W are xh and a remainder at most tJ. For an outside edge the ab′ term
cancels, leaving zero, and for a crossing edge use e3 ≤ te2 . Expand the matching sum as −t∆(W )
plus incident contributions bounded by uxz + N L. The four-cycle terms can be dropped, as can
−S(ug + h). This proves (5).


                                                             5


Algebraic boundaries for nonnegative spectra                                              Lluis Eriksson


5. Estimating the error for a nonnegative selected weight
                              p
First let x ≥ 0. Write d = M 2 − ∆(W ). Neighborhoods, a singleton, and the edges outside
12 are independent in the disjointness graph. Hence x, z, N ≤ M + d. Compare (5) with
F (x, d) + βG(x, d), using u ≤ t in uxz. The excess is at most

                     R = r[−B + (2t − r + βx)x] + δ[m + δ/4 + βtx/2 + tS]
                           + Sh + (βN − S)L.                                                         (6)

We record the numerical envelopes to make the slack auditable. Throughout,

         7.5 ≤ m ≤ 8.41,     0 ≤ δ ≤ tr − 2r2 /3,       h ≤ t2 r/27,   2M ≤ 17.1,   S ≤ 1.81t.

The first three terms of (6) are bounded by

                       r[−B + 3tm + βm2 + 3t3 − 5mr/3 + 1.89(δ/2 + d)].

Indeed the increasing quadratic in x on [0, 2M ] has derivative at most 2t + 2β(17.1) < 1.89.
Apply it at m and use x − m ≤ δ/2 + d. The terms multiplying δ beyond m are bounded by
(1/4 + 0.402 + 1.81)t2 . Since −B + 3tm + βm2 + 3t3 is at most

                         −10 + 13.5t + 1.5t2 + 0.047t(8.41)2 + 3t3 < −0.4,

the first three terms together are at most r[−0.4 − 12r + 1.89d].

Bounding large neighborhoods Put j = (d − 0.12)+ , where w+ = max(w, 0). Completing a
square gives 0.047(8.6 + d) ≤ 0.49 + 0.007j 2 . Since S ≥ max(0.4t, t − r) and L ≤ 17.1t,

                                    (βN − S)L ≤ 6r2 + 0.033j 2 .

Indeed the positive part of 0.49t − S is at most 0.09t and requires r > 0.51t. Now 1.89rj ≤
2r2 + 0.45j 2 . It follows that R ≤ 0.483j 2 .
   For fixed x, the vertex in the second coordinate of F + βG is d0 = βtx/(2c) ≤ 0.12 and the
loss is c(d − d0 )2 . Since c > 0.98, this absorbs R and proves (3) in this case. The estimate allows
r = 0 and arbitrarily small positive t.


                                                    6


Algebraic boundaries for nonnegative spectra                                            Lluis Eriksson


6. Negative selected weight and the algebraic boundary
Suppose x = −k < 0, so k ≤ ab′ ≤ t2 /4. Set this edge to zero to obtain W + , put M+ = M + k/2 ≤
8.6, and let d2 = M+2 − ∆(W + ). Then

                      ∆(W ) = M 2 − d2 + k(M + k/4 − z),           N ≤ 8.6 + d.

We compare (5) with F (0, d) + βG(0, d). The term βuxz can be dropped and S ≤ u. The excess
is at most

                           − rB + δ(m + δ/4 + t2 ) + th + kg
                                + k[c(M + k/4 − z) + u2 ] + (βN − S)L.

To bound the square bracket, set m0 = min(a, b′ ). The crossing edges have total weight 2M + k − z,
so L ≥ m0 (2M + k − z). As k ≤ m0 u, we obtain

                                 k[c(M + k/4 − z) + u2 ] ≤ 0.52uL.

In fact c > 0.98 and M + k/4 + u2 ≤ 0.52(2M + k) since M ≥ 7.5. Also S ≥ u − 0.004t and
0.047(8.6 + d) ≤ 0.46 + 0.011d2 by completing a square. The last line is therefore at most
(0.48r + 0.011td2 )L ≤ 4.31r + 0.052d2 . The first line is at most −5r, using B ≥ 10, g ≤ r2 /3 and
the bounds on page 6. At x = 0 the loss in d is cd2 . This finishes the proof of the lemma and the
general criterion.                                                                                □

A polynomial equation for the transition               On a boundary with t > 0 put

                   A0 = m2 + tB − E,           K(e) = t3 G((A0 − e2 )/t2 , e) − D .
                                                                                 


This is a quartic with leading coefficient −1. At equality the two equations (1) imply K = K ′ = 0
by differentiation. Consequently disce K = 0. Conversely one must retain the root and domain
checks in (1). They remove extraneous branches of the discriminant. This gives a boundary
description involving polynomial operations and at most quartic root selection on the entire
rectangle.

Rational certificates When the inequality is strict on the excluded side, the dual value in
(3) is continuous in the interior positive multiplier. Rational multipliers sufficiently close to the
optimizing one give rational certificates for rational coefficients. The vertex is a solution of a two
by two linear system. Formula (4) supplies the diagonal factors.


                                                   7


Algebraic boundaries for nonnegative spectra                                             Lluis Eriksson


7. The positive-trace ray
For l = 0 direct expansion gives disce K = −3t4 P (t), where

                    P (t) = 25t16 + 660t15 + 6510t14 + 27816t13 + 33501t12
                             − 96276t11 − 252616t10 + 35136t9 + 823536t8
                             + 2717600t7 + 5803932t6 + 5375328t5 + 1632228t4
                             + 1688520t3 + 1769700t2 − 830000t − 750000.

There is just one zero t∗ in (0, 13/25). Indeed P (t)/t is strictly increasing there. The two negative
derivative terms from degrees eleven and ten are dominated by the degree eight term since
10(96276) + 9(252616) < 7(823536) on using t < 1. The following rational bracket has opposite
signs by Horner evaluation,
                                    51931098204        51931098205
                                          11
                                                < t∗ <             .
                                        10                 1011
For small t > 0 the test fails since F ≤ m2 + tB tends to 225/4 < 60. Near the upper endpoint (2)
is strictly feasible in the four last-row positions with x = 757/100, e = 9/200, so there is feasibility
also just below 13/25. The solution of (1) varies continuously by uniqueness and compactness.
Every zero of F − E must be a zero of P . The bracket and the strict signs certified below thus
give N precisely for t ≥ t∗ . This closes the gap to Meehan’s construction on this ray.

Endpoint checks          At the lower rational endpoint take β = 225623420585/1013 . With b = βt,
c = 1 − b, put
                         V = β(B + tm) − t2 ,      U = E + βD − cm2 − tB.
By (4) the strict test is U b(4 − 5b) > cV 2 . For a hand check let K0 = 1013 , a = K0 t, j = K0 β,
M0 = 15K0 + 3a, B0 = 10K02 + 9aK0 + 3a2 . The two sides after clearing denominators are

                      4(60K0 + 28a)K03 + 4j(72K0 + 24a)K02
                     

                                      − (K02 − ja)M02 − 4aB0 K0 ja(4K02 − 5ja),
                                                                
                                                         2
                     (K02 − ja) j(2B0 + aM0 ) − 2a2 K0 .
                                


The first exceeds the second. At the upper endpoint use (2) with x = 756064411708/1011 and
e = 448186845/1010 . Substitution gives v > 10−11 and f > 7 · 10−11 . Thus both endpoint decisions
have short rational certificates.


                                                   8


Algebraic boundaries for nonnegative spectra                                            Lluis Eriksson


8. Odd order and a common matrix construction
For monic g, k of degrees a, b let C(g, k; U, V ) have ones on the superdiagonal of each of two chains
of lengths a, b, zeros elsewhere except for the last rows of the two chains. These rows are the
concatenated ascending coefficient vectors of

                                   (X a − g, U ),       (V, X b − k),

padded to lengths a, b. Assume deg U < b, deg V < a. Eliminating the chain equations leaves the
two by two polynomial matrix with rows (g, −U ), (−V, k), hence determinant gk−U V . Elimination
uses only unit pivots and the leading sign is positive. This is the block companion method used,
for example, in [16].

Theorem 2. Let h ≥ 2, n = 2h + 1, p ≥ q ≥ −1, p + q = 2h − 1 + t, t ≥ 0. For (p, q, (−1)(2h−1) )
the exact tests are
                             S : p ≥ h,    B : p ≥ 2h − ht.
The list belongs to N throughout 0 ≤ t ≤ 1/4, −h ≤ v = h − p ≤ 1/(16h) subject to the given
ordering. On 0 < v ≤ 1/(16h) in this strip every realization is irreducible. For each such v the
lower trace threshold for N is zero. On p = h, 0 ≤ t < 1, irreducible general realization always
exists. Irreducible symmetric realization there is possible exactly at t = 0.

For symmetry suppose p < h. Then q > h − 1 + t. Reducibility is impossible since each diagonal
block needs a positive root and one block must absorb at least h negative units. Otherwise a q
eigenvector changes sign by Perron orthogonality. On its smaller strict sign support of size at most
h the principal matrix has largest eigenvalue at least q by the Rayleigh quotient. All its eigenvalues
are at least −1, contradicting trace at most t. For sufficiency let Z have the normalized indicator
columns of groups
             p      of sizes h + 1, h. Take ZKZ T − I with K symmetric, diagonal h + 1, h + t,
off-diagonal (p − h)(h − q) if q ≤ h. Its eigenvalues before lifting are p + 1, q + 1. If q > h use
instead K = diag(p + 1, q + 1).
   For B the shifted matrix must equal (p + 1)11T /n + (q + 1)zz T for z ⊥ 1 of norm one. The
smallest zi2 is at most h/(n(h + 1)). Indeed if its square root is d > 0, one sign has at least h + 1
entries, and Cauchy gives 1 ≥ (h + 1)d2 + (h + 1)2 d2 /h. Equality is achieved by normalizing the
vector with h copies of h + 1 and h + 1 copies of −h. The diagonal test gives the stated bound,
and cross entries are (p − q)/n. This proves both tests.


                                                    9


Algebraic boundaries for nonnegative spectra                                           Lluis Eriksson


9. Rational realizations on both parity classes
To finish Theorem 2 take v ≥ 0, Y = X + 1, c = 1/2 and d = c + v(1 − t − v). Use the companion
construction with

         g = Y h−2 (Y 2 − (h + t)Y − c),                   k = Y h−1 (Y 2 − (h + 1)Y + d),
         U = Y h−2 ([c(h + 1) − (h + t)d]Y − cd),          V = Y h−1 .

The determinant is Y 2h−1 (Y − h − 1 + v)(Y − h − t − v). The constant inside the parentheses
for U at X = 0 is c(1 − t) − c2 − (h + t + c)v(1 − t − v) > 0 by the range. For either chain use
[X j ](Y m − mY m−1 ) = −(m − j − 1) m j for j < m. The d term is harmless since d < 1. The
argument excluding reducible matrices used only block traces. Negative trace is impossible. At
v = 0 take instead c = d = (1 − t)/2 for the whole range 0 ≤ t < 1. Then U (0) = c2 > 0. The
two nonzero constant transfer coefficients connect the chains into a directed cycle through every
vertex.

The change at zero trace Suppose p = h and 0 ≤ t < 1. Adding the identity to a symmetric
realization gives a Gram matrix of planar vectors of length at least one with nonnegative pairwise
inner products. After rotation their angles fit in [0, π/2]. Indeed take one direction as reference
and compare the two extremes in its closed semicircle. Normalize lengths to one. This can only
decrease the frame operator in positive semidefinite order. Its larger eigenvalue after normalization
is (2h + 1 + | j exp(2iθj )|)/2, by the two by two formula. The modulus has minimum one. At a
               P

minimizer with an interior angle the sum has positive imaginary part. Differentiating its squared
modulus forces every interior summand to be parallel to the sum and hence equal to its direction.
Thus the endpoints cancel and the modulus counts the interior summands. With endpoints alone,
odd parity gives at least one. Both minima occur.
   Since the original top eigenvalue is h + 1, equality holds. The unit vectors are h copies of
each axis and one extra unit vector w in the quadrant. The frame operator is hI + wwT . Any
restored length excess must be perpendicular to w, by testing on w. An interior w therefore
requires t = 0, and either axial choice is reducible. At zero trace every interior choice gives a
connected realization, even rationally with w = (3/5, 4/5). For p > h within the strip the displayed
two-group construction has strictly positive cross entries since q < h. This finishes Theorem 2. □
Theorem 3. Let h ≥ 3, 0 < s ≤ 1/(10000h) and s ≤ r ≤ (2 − 1/(2h))s. Set P = h + s − r,
Q = h − s. Then

           Γ = (P − 1, Q − 1, r − 1, (−1)(2h−3) ) ∈ N ,    Γ ∈ S ⇐⇒ P r ≤ 2(h − 1)s.              (7)

Every realization is irreducible for r > s. At r = s a reducible symmetric realization exists. All
the power-sum tests hold throughout.

  For the general witness put

        A = (hr − r2 + sr − s2 )/2,     J = (h − r)s(r − s)/2,   L = Y 3 − hY 2 + AY + J.

Use identical chains g = k = Y h−3 L, with V = Y h−3 and

                             U = Y h−3 [(A2 − 2hJ)Y 2 + 2AJY + J 2 ].

Indeed L2 − Y 3 (Y − P )(Y − Q)(Y − r) equals the bracket. Here 0 < A < 1/1000, 0 ≤ J < 1/1000,
so the previous binomial calculation applies. Moreover 4(A2 − 2hJ) = h2 (2s − r)2 − 2hr(r2 − 3rs +
3s2 ) + (r2 − rs + s2 )2 . The first term is at least s2 /4 and the subtracted term is at most 4hs3 .
Thus the realization is rational for rational parameters. If reducible, there are two irreducible
diagonal blocks, both of trace zero and each with one positive root. One block avoids r − 1 and
needs an integer Perron root, impossible for r > s.

                                                 10


Algebraic boundaries for nonnegative spectra                                           Lluis Eriksson


10. A frame for the allowed side of (7)
Set
                             s(h − r)(r − s)               P Qr/(h − 1) + 2W
                       W =                   ,        Z=                     .
                                  h−2                              h
If P r ≤ 2(h − 1)s, the roots u, v of x2 − Zx + W belong to [0, 1). Indeed W ≥ 0, 0 < Z < 5s, and

                 (h − 2)2 (h − 1)2 (Z 2 − 4W ) = [2(h − 1)s − P r]
                                                  · [hr − 2hs + rs − 2r + 2s]
                                                  · [−h2 + hr + 2h + rs − 2r − s2 ].

The last two factors are negative. For the middle one use h(r − 2s) ≤ −s/2, rs ≤ 2s2 , r ≥ s. For
Z use P, Q ≤ h, W ≤ 3s2 and h ≥ 3.
  Take h − 1 copies each of the first two coordinate vectors in R3 and append
                              √          √            √       √
                             ( 1 − u, 0, u),      (0, 1 − v, v).

Subtract the identity from their Gram matrix. All entries are nonnegative, and the three nonzero
Gram eigenvalues come from the frame operator
                                                           p         
                                h−u          0      pu(1 − u)
                              p 0         h − v     v(1 − v)  .
                              
                                         p
                                u(1 − u)   v(1 − v)  u+v

Its trace is 2h, sum of principal minors of order two is h2 + (h − 1)Z − W , and determinant is
(h − 1)(hZ − 2W ). These are the elementary symmetric functions of P, Q, r. When r = s, W = 0
separates the groups. Equality in (7) gives u = v = s by substitution.

The sharp width        Solving the quadratic in r gives the cutoff
                                                 q                       
                          r∗ (h, s) = 21   h+s−       (h + s)2 − 8(h − 1)s    .

The left side P r increases on the interval. At s it is hs, and at (2 − 1/(2h))s it exceeds 2(h − 1)s.
For fixed h, r∗ /s → 2 − 2/h as s ↓ 0. Consequently the width of the proved general-only interval,
divided by s, tends to 3/(2h), or 3/n in order n = 2h. This measures the width inside the theorem’s
domain. We do not infer a global nonnegative endpoint from the companion construction.


                                                  11


Algebraic boundaries for nonnegative spectra                                                 Lluis Eriksson


11. Sign compression for the forbidden side
It remains to show that a symmetric realization with P r ≥ 2(h − 1)s forces equality. We may
assume r > s. Add the identity, obtaining a positive semidefinite matrix B of rank three with
unit diagonal by trace zero. A unit Q eigenvector has both signs. The compression to each strict
sign support has largest eigenvalue at least Q > h − 1 and its trace is the support size. Hence
both sizes are h, with no zeros. Write

                                                              √
                                        !
                                X     C                √
                           B=           ,         v = ( a e, − b f ),   a + b = 1,
                                CT    Y

                                                                 T Cf =
                                                                        √
where e, f are strictly positive unit vectors and a, b > 0. Set e√        ab k > 0 and G = Q + k.
                                                                      √
The compression to (e, 0), (0, f ) has eigenvectors v and w = ( b e, a f ) with eigenvalues Q, G.
In particular k ≤ 2s by trace. Define probabilities and vectors using the coordinate columns Ei ,
             ei Cij fj                                                  X                    X
       pij = √         ,   Ui = Ei /ei − e,    Vj = Ej /fj − f,   U=        pij Ui ,   V =       pij Vj .
                ab k

Write R = ∥U ∥2 , S = ∥V ∥2 and T =           pij Ui VjT .
                                         P


The rank-one remainder    √     On e⊥ ⊕ f ⊥ let H be the p    compression of B. The column from w
                                √
into that space is z = k( b U, a V ), since Xe = Qe + b/a Cf . After removing v, the Schur
complement H − zz T /G has rank one and is positive semidefinite. Write its diagonal block traces
as
                         m = s − bk − bk 2 R/G,      n = s − ak − ak 2 S/G.
                         √
Its off-diagonal block is ab k(T − kU V T /G). For a rank-one matrix the squared Frobenius norm
of that block is mn. Also the sum of order-two principal minors on v ⊥ equals P r. In detail, if the
remainder is llT , that sum is G∥l∥2 + (∥z∥2 ∥l∥2 − (z T l)2 )/G. Thus with Ω = ∥z∥2 ∥l∥2 − (z T l)2 ,

                                  P r = G(m + n) + Ω/G ≤ G(2s − k).

The inequality uses m + n ≤ 2s < G. Our assumption then yields k(Q − 2s) ≤ 2s(1 − s), so
k ≤ 2.1s/h.


                                                       12


Algebraic boundaries for nonnegative spectra                                             Lluis Eriksson


12. Controlling the off-diagonal block
For 0 ≤ y ≤ 1 put
                                 Q−s
                        Ly =              − 1,         My = s − yk − yk 2 Ly /G.
                               1 − s − yk
The first diagonal block of H has trace s − bk. Its ith diagonal entry in ambient coordinates is at
most (s − bk)(1 − e2i ) by positivity. Expanding Xii = 1 gives
                                          X
                  1 = (Q − bk)e2i + 2bk        pij + Hii ,    (Q − s)e2i ≥ 1 − s − bk.
                                          j

Also Q2 e2i ≤ (Xe)2i ≤ Q + bk by Cauchy. Thus 0.6h ≤ ∥Ui ∥2 ≤ Lb ≤ 1.01h and likewise for Vj , La .
In particular m ≥ Mb > s/4 and n ≥ Ma > s/4.
                                                                P 2
A quantitative contraction          Write θ = k/G, ∆ = 1 −       pij , D0 = Lb − R + La − S, and

                                J0 = (1 − θ)2 Lb La − ∥T − θU V T ∥2F .

We claim J0 ≥ 0.08h2 ∆ and D0 ≤ 40J0 /h. Indeed distinct Ui have inner product −1, as do
distinct Vj . Two distinct tensors Ui VjT thus have inner product at most one and squared norms
at least 0.36h2 . By the pairwise variance identity, writing Ai = ∥Ui ∥2 , Bj = ∥Vj ∥2 and using
expectation under p, we obtain

                      Lb La − ∥T ∥2F ≥ 0.6h E[Lb − Ai + La − Bj ] + 0.24h2 ∆.

Here 0.36h2 − 1 ≥ 0.24h2 . Also ∥T − U V T ∥F ≤ 2.1h∆ by averaging Ui (Vj − Vj ′ )T over two
independent draws. Write T − θU V T = (1 − θ)T + θ(T − U V T ). Since θ < 1/1000, the extra
terms upon squaring cost at most 0.005h2 ∆. Finally E[Ai + Bj ] − R − S ≤ 3h∆ by pairwise
variance (the squared distance per side is at most 2.02h + 2). These estimates imply both claims.

The determinant constraint          Define d = 1/4 − ab ≥ 0, j = J0 /h2 , ϵ = d + j, k0 = 2s(1 − s)/Q.
From the off-diagonal block,

                               Ma Mb − ab(kQ/G)2 La Lb + abk 2 J0 ≤ 0.                              (8)

The next step tracks how much k must grow if either distribution or sign masses depart from
equality.


                                                     13


Algebraic boundaries for nonnegative spectra                                         Lluis Eriksson


13. Exact factorization and the remaining minors
Multiply the first two terms of (8) by G(1 − s − ak)(1 − s − bk). Direct expansion gives

                                Q(k0 − k)H0 /4 + dC0 k 2 ,
                          H0 = k(h2 − 2hs − 2h − s2 + 4s) + 2sQ(1 − s),
                          C0 = h3 − 3h2 s − 2h2 + hs2 + 6hs + s3 − 4s2 .

Here 0 < H0 ≤ 5hs, C0 ≥ 0.3h3 and the multiplier exceeds 0.9h. Since 0 ≤ j ≤ 1.03, 0.3d+0.9abj ≥
0.03ϵ (split at ab = 1/8). Consequently

                                        k − k0 ≥ 0.02hk 2 ϵ/s.                                  (9)

On the other hand yLy is convex, and substitution gives

                      G(m + n) − 2(h − 1)s ≤ 2GM1/2 − 2(h − 1)s + k 2 D0
                                                       2 − 2s + k
                                           = Q(k0 − k)            + k 2 D0 .                  (10)
                                                       2 − 2s − k

The extra Gram determinant Here are details bounding Ω so that         √ no alignment of    z, l is
                                                         T          T                    T
assumed. Write l = (l1 , l2 ), L = L1/2 and E0 = T − U V . Then l1 l2 = ab k[(1 − θ)U V + E0 ].
For the minors within the first group the squared sum divided by k 2 is b∥U ∧ l1 ∥2 . Multiply by
n = ∥l2 ∥2 and use the displayed outer product to bound this by babk 2 R∥E0 ∥2F . Here ∥u ∧ v∥2
denotes the two-vector Gram determinant. Adding the corresponding second group estimate gives
at most 25sh∆ after division by k 2 , since m, n > s/4 and k ≤ 2.1s/h.
  The mixed minors contribute, after division by k 2 ,

                        s(bR + aS) − abk(R + S + 2RS) − 2abkU T E0 V.                    (11)
                             √        √
This follows by expanding ∥ b U l2T − a l1 V T ∥2F . The next page bounds (11), including the
cancellation needed at equality.


                                                 14


Algebraic boundaries for nonnegative spectra                                              Lluis Eriksson


14. Equality and the arithmetic obstruction
Since |L′y | ≤ 2hk and |L′′y | ≤ 3hk 2 , Taylor expansion at 1/2, using (a − 1/2)2 = d, gives

                                 bR + aS ≤ L + 6hkd,
                           R + S + 2RS ≥ 2L + 2L2 − 20h2 k 2 d − 3hD0 .

For the second line La + Lb ≥ 2L and La Lb ≥ L2 − 4h2 k 2 d by the derivative bound. Replacing
the caps by R, S costs at most (1 + 2.02h)D0 . Moreover k(1 + L) ≥ 2s by (9) and substitution at
k0 . Thus the balanced part sL − k(L + L2 )/2 is nonpositive. The rest of (11) is at most

                6shkd + k (2L + 2L2 )d + 5h2 k 2 d + 3hD0 /4 + 1.1kh2 ∆ ≤ 150shϵ.
                                                              


Combining both kinds of minors, Ω ≤ 500k 2 shϵ. Equations (9) and (10) now give

                    0 ≤ P r − 2(h − 1)s ≤ k 2 ϵ − 0.02Qh/s + 40h + 500sh/G .
                                                                                 


The bracket is strictly negative. Hence ϵ = 0, k = k0 by (10), and P r = 2(h − 1)s. This proves
Theorem 3.

Theorem 4. On the equality locus of (7) the symmetric realization is unique up to simultaneous
permutation. For rational s, r a rational symmetric realization exists exactly when 1 − s is a
rational square.

Indeed a = b = 1/2, and ∆ = 0 concentrates C at one pair of marked indices. There R = S = L
forces e2i = fj2 = (1 − s)/Q, so the sole cross entry equals s. Within each group the compression
to the perpendicular space has range along the projected marked coordinate, by the rank-one
remainder formula and its nonzero cross block. More explicitly, l1 , l2 are multiples of U, V , and z has
the same two directions. Thus the Gram vectors of all unmarked indices in a group are proportional,
hence identical by unit length and positivity of e, f . To see this directly, each difference of unmarked
coordinate vectors weighted to be orthogonal to e or f lies in the Gram kernel. If the common
inner product with the marked vector is w, the compression to the unmarked average and marked
index in the antisymmetric eigenvector equation gives (Q − √    h + 1)(Q − 1 + s) = (h − 1)w2 . The two
marked coordinates have equal absolute value. Thus w = 1 − s on each side. The construction
on page 11 proves the converse.                                                                        □


                                                    15


Algebraic boundaries for nonnegative spectra                                           Lluis Eriksson


15. The cost of bistochastic realization
Theorem 5. Take a > b > a/3 > 0, c = a + b, p > 0. Use the following base lists, appending
(p, −p) as often as needed to reach order n ≥ 5 of the same parity,

                           (p, p, −a, −b, −c)   or        (p, p, −a, −a, −b, −b).

Then N and S have lower threshold p = c, while D and B have lower threshold p = (3a + b)/2.

Trace forces p ≥ c. For a triple (p, −a, −b) take the symmetric matrix with diagonal (0, 0, p − c)
and upper entries (a, x, x) in row order, where x > 0 and 2x2 = (p − a)(a + b) as follows by taking
the determinant on the two-dimensional quotient. For the pair (p, −c) take diagonal (p − c)/2
and off-diagonal (p + c)/2. Use these blocks and scaled reversals p ( 01 10 ).
   A doubly stochastic matrix splits into irreducible diagonal blocks since any closed set of rows
exhausts the corresponding columns. Each has one simple Perron root. In unnormalized units
a block containing −p has symmetric spectrum about zero by Perron periodicity, so must be a
reversal pair since there are no other positive values and no zeros. After stripping the appended
pairs two blocks remain. Below (3a + b)/2, the odd list forces the −c block alone with p since
c + b > (3a + b)/2. In the even list three negatives cost at least a + 2b > (3a + b)/2 and two copies
of a cost 2a > (3a + b)/2. Thus a mixed triple is unavoidable.
   On 1⊥ the symmetric part of any triple has two real eigenvalues −a′ , −b′ with a′ ≥ a, a′ + b′ =
a + b, by testing the −a eigenvector. The diagonal test of page 9, with h = 1 after scaling by a′ ,
gives 2p ≥ 3a′ + b′ ≥ 3a + b. The same proof works if −b′ is positive. At and above the threshold
use
                        (p + a)11T /3 + (a − b)(1, 1, −2)T (1, 1, −2)/6 − aI
and the pair blocks above. This finishes the proof.                                                □

Size of the gap The ratio is (3a + b)/(2a + 2b), independent of order, with supremum 5/4 as
b/a ↓ 1/3. Every realization is reducible by multiplicity of the Perron root. The reversal argument
uses the same mechanism as [25].

An order-six control outside N           For (p, p, −1, −1, −1, −b), 0 < b < 1, p ≥ (3 + b)/2, all
four classes have cutoff p = 2. The two Perron blocks must allocate two unit costs to one block.
At p ≥ 2 use triples with costs (1, 1) and (1, b) as above. Yet all JLL tests hold even below the
cutoff. Normalize by p. Even k or even m follows from convexity. For odd m ≥ 3 and odd k,
0 ≤ sk ≤ 2 and skm ≥ 2 − 4/(3/2)3 > 4/5, so sm         m
                                                 k ≤2 ≤6
                                                             m−1 s
                                                                   km . This includes the trace-zero
edge p = (3 + b)/2.


                                                     16


Algebraic boundaries for nonnegative spectra                                                 Lluis Eriksson


16. Explicit checks and scope boundary ledger
Here are the small rational examples in the audit. For t = 13/25, l = 0 and for h = 2, t = 1/8, v =
1/32 respectively the matrices are
                                                                                                
      13/25     1                 0       0      0                0   8192   0     0    0
    757/100    0                 1       0      0            13312 1024  969  3125    0 
                                                          1                             
        0    133/200              0       1      0 ,           0      0    0   8192   0 .
                                                                                        
    
                                                        8192                            
       0       0                 0       0      1             0      0    0     0   8192
        1419799     4871        28887     333
        12500000   1000000      2500      40     0               8192 8192 12072 20264   0

Their positive eigenvalues are 88/25, 3 and 63/32, 37/32. In order six use h = 3, s = 1/100000, r =
1/60000 in Theorem 3. The two chain coefficients are a = 3599955000010001               539995500019
                                                               1800000000000000 and b = 180000000000 .
The transfer coefficients are
                               81009899910100020001 8100179995690019 809937000361
                                                                                           
             (u, v, w) =                           ,                ,             .
                                     324 · 1028         162 · 1024     324 · 1020

Then the first matrix below has P r −4s = 89999/9000000000 > 0. The second gives the normalized
odd boundary at t = 1/8, and the third gives Theorem 5 at (a, b, p) = (2, 1, 7/2).
                                     
              0    1   0   0    0 0                                       
            0                                       1   17    14   14   14
                   0   1   0    0 0               17
                                                                                           
                                                        1    14   14   14           0 4 3
            a     b   0   u    v w            1                                  1
                                    ,             14   14     0   16   16 ,   I2 ⊗ 4 0 3 .
                                                                                        
            0     0   0   0    1 0
            
                                                60 
                                                   14
                                                                                    7
            
            0
                                                        14    16    0   16           3 3 1
                   0   0   0    0 1
                                                    14   14    16   16    0
              1    0   0   a    b 0

For a rational obstruction take h = 3, r = 1/30000, s = r(3 − r)/(4 − r). Here 1 − s =
599992 /3599970000 has odd valuation at three. The companion formula on page 10 and the frame
on page 11 specify both matrices exactly.

Scope boundary ledger The pure Init development checks integer matrices in common units,
expanding XI − A by minors. It checks all five matrices above and the upper endpoint on page 8,
including entry signs, and checks symmetry and common sums on the two normalized examples.
Its general integer identities give the square in (4), the odd transfer identity, the even slack
rearrangement, the sign imbalance square and the frame determinant. It checks the cleared lower
endpoint comparison, proves strict loss for every rational trial point there, and checks the order-six
strict violation. For the forced entry it proves that 3599970000x2 = 3599880001y 2 implies 3 | x
and 3 | y by reduction modulo nine, excluding a reduced fraction.
   The Python layer independently uses exact Faddeev and LeVerrier recursion, rational LDLT ,
symbolic expansion and real-root counting. The cycle reduction, quantitative estimates, spectral
arguments, existence, uniqueness and classification implications are analytic proofs. Neither
computational layer proves those implications in full. Theorems 1 and 2 classify B on their slices.
Theorem 5 addresses ordinary D separately. No equivalence of the two bistochastic problems in
general is used.


                                                          17


Algebraic boundaries for nonnegative spectra                                                  Lluis Eriksson


References
[1]    H. R. Suleimanova, Stochastic matrices with real characteristic values, Dokl. Akad. Nauk SSSR 66
       (1949), 343 to 345.
[2]    F. Salzmann, A note on eigenvalues of nonnegative matrices, Linear Algebra Appl. 5 (1972), 329 to
       338.
[3]    M. Fiedler, Eigenvalues of nonnegative symmetric matrices, Linear Algebra Appl. 9 (1974), 119 to
       142.
[4]    R. Loewy and D. London, A note on an inverse problem for nonnegative matrices, Linear Multilinear
       Algebra 6 (1978), 83 to 90.
[5]    C. R. Johnson, Row stochastic matrices similar to doubly stochastic matrices, Linear Multilinear
       Algebra 10 (1981), 113 to 130.
[6]    R. Reams, An inequality for nonnegative matrices and the inverse eigenvalue problem, Linear
       Multilinear Algebra 41 (1996), 367 to 375.
[7]    E. Meehan, Some Results on Matrix Spectra, doctoral thesis, National University of Ireland, Dublin
       (1998).
[8]    T. J. Laffey and E. Meehan, A refinement of an inequality of Johnson, Loewy and London on
       nonnegative matrices and some applications, Electron. J. Linear Algebra 3 (1998), 119 to 128.
[9]    T. J. Laffey and E. Meehan, A characterization of trace zero nonnegative 5 × 5 matrices, Linear
       Algebra Appl. 302/303 (1999), 295 to 302.
[10]   O. Spector, A characterization of trace zero symmetric nonnegative 5 × 5 matrices, Linear Algebra
       Appl. 434 (2011), 1000 to 1017.
[11]   J. J. McDonald and M. Neumann, The Soules approach to the inverse eigenvalue problem for
       nonnegative symmetric matrices of order n ≤ 5, Contemp. Math. 259 (2000), 387 to 407.
[12]   R. Loewy and J. J. McDonald, The symmetric nonnegative inverse eigenvalue problem for 5 × 5
       matrices, Linear Algebra Appl. 393 (2004), 275 to 298.
[13]   C. R. Johnson, T. J. Laffey and R. Loewy, The real and the symmetric nonnegative inverse eigenvalue
       problems are different, Proc. Amer. Math. Soc. 124 (1996), 3647 to 3651.
[14]   P. D. Egleston, T. D. Lenker and S. K. Narayan, The nonnegative inverse eigenvalue problem, Linear
       Algebra Appl. 379 (2004), 475 to 490.
[15]   A. G. Cronin and T. J. Laffey, The diagonalizable nonnegative inverse eigenvalue problem, Spec.
       Matrices 6 (2018), 273 to 281.
[16]   T. J. Laffey and H. Šmigoc, On a classic example in the nonnegative inverse eigenvalue problem,
       Electron. J. Linear Algebra 17 (2008), 333 to 342.
[17]   C. R. Johnson, C. Marijuán and M. Pisonero, Ruling out certain 5-spectra for the symmetric
       nonnegative inverse eigenvalue problem, Linear Algebra Appl. 512 (2017), 129 to 135.
[18]   R. Loewy and O. Spector, A necessary condition for the spectrum of nonnegative symmetric 5 × 5
       matrices, Linear Algebra Appl. 528 (2017), 206 to 272.
[19]   T. J. Laffey and H. Šmigoc, Nonnegative realization of spectra having negative real parts, Linear
       Algebra Appl. 416 (2006), 148 to 159.
[20]   T. J. Laffey and H. Šmigoc, Construction of nonnegative symmetric matrices with given spectrum,
       Linear Algebra Appl. 421 (2007), 97 to 109.
[21]   C. Marijuán, M. Pisonero and R. L. Soto, A map of sufficient conditions for the real nonnegative
       inverse eigenvalue problem, Linear Algebra Appl. 426 (2007), 690 to 705.
[22]   C. R. Johnson, C. Marijuán, P. Paparella and M. Pisonero, The NIEP, Oper. Theory Adv. Appl. 267
       (2018), 199 to 220.
[23]   H. Perfect and L. Mirsky, Spectral properties of doubly-stochastic matrices, Monatsh. Math. 69
       (1965), 35 to 57.
[24]   B. Mourad, On a spectral property of doubly stochastic matrices and its application to their inverse
       eigenvalue problem, Linear Algebra Appl. 436 (2012), 3400 to 3412.
[25]   S. Cao, The real and the symmetric doubly stochastic inverse eigenvalue problems are different for all
       n ≥ 4, preprint, arXiv 2612.07048 (2026).
[26]   C. Marijuán and M. Pisonero, On spectra of weighted graphs of order ≤ 5, Electron. Notes Discrete
       Math. 68 (2018), 95 to 100.


                                                     18
