# Matsaev's Conjecture for Contractions on L^p Fails for p = 3 and for Every p in [11/5, 41/10]

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/](https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/ARR-2026-5R5XNMB5GD9Z6RY2-v1.pdf](https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/ARR-2026-5R5XNMB5GD9Z6RY2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5R5XNMB5GD9Z6RY2` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Operator theory, Harmonic analysis, Matrix analysis
- **Keywords:** Matsaev conjecture, Peller problem, L^p contractions, von Neumann inequality, shift operator, Bellman function, Riesz-Thorin interpolation, exact rational certificates, Arb ball arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265r5xnmb5gd9z6ry2.v1](https://n2t.net/ark:/77985/a1arr20265r5xnmb5gd9z6ry2.v1)

## How to Cite

> Lluis Eriksson (2026). Matsaev's Conjecture for Contractions on L^p Fails for p = 3 and for Every p in [11/5, 41/10]. AIRR.SCIENCE, ARR-2026-5R5XNMB5GD9Z6RY2 (v1). https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/

```bibtex
@article{arr_2026_5r5xnmb5gd9z6ry2,
  author  = {Lluis Eriksson},
  title   = {{Matsaev's Conjecture for Contractions on L^p Fails for p = 3 and for Every p in [11/5, 41/10]}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5R5XNMB5GD9Z6RY2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5R5XNMB5GD9Z6RY2/},
}
```

## Abstract

Matsaev's conjecture asserts that for 1 < p < infinity, every contraction T on an L^p space and every polynomial P satisfy ||P(T)|| <= ||P(S)||, where S is the right shift on l^p(Z_+). For p = 2 this is von Neumann's inequality, and the only previously known counterexample is Drury's for p = 4. We prove that the conjecture fails for p = 3, with an explicit real 2x2 contraction T of l^3_2 and P(z) = 1 - (5/2) z - (5/2) z^2: one has ||P(T)||_3^3 > 113.8 while ||P(S)||_3^3 <= 112. Every step of this proof is verified in exact rational arithmetic. We then prove that the conjecture fails for every exponent p in [11/5, 41/10] and, by duality, for every p in [41/31, 11/6], using nine explicit rational pairs that include and independently re-prove p = 4. The upper bounds for the shift come from a certificate principle: a two step Bellman potential Phi with |a_0 x + a_1 y + a_2 z|^p <= K |x|^p + Phi(x, y) - Phi(y, z) on R^3 telescopes to ||P(S)||_p^p <= K. Continuity in p is handled by the Riesz-Thorin log convexity of p -> ||P(S)||_p and by 96-bit Arb ball arithmetic. Nonrigorous numerics suggest that the conjecture fails for every p != 2.

## Full Text

AIRR.SCIENCE · ARR-2026-5R5XNMB5GD9Z6RY2 v1 [Operator theory] 13 Dec 2026


                                                                                  MATSAEV’S CONJECTURE FOR CONTRACTIONS ON Lp FAILS FOR
                                                                                             p = 3 AND FOR EVERY p IN [11/5, 41/10]

                                                                                                                            LLUIS ERIKSSON


                                                                                    Abstract. Matsaev’s conjecture asserts that for 1 < p < ∞, every contraction T on an Lp
                                                                                    space and every polynomial P satisfy ∥P (T )∥ ≤ ∥P (S)∥, where S is the right shift on ℓp (Z+ ).
                                                                                    For p = 2 this is von Neumann’s inequality, and the only counterexample known to us is Drury’s
                                                                                    for p = 4. We prove that the conjecture fails for p = 3, with an explicit real 2 × 2 contraction
                                                                                    T of ℓ32 and P (z) = 1 − 52 z − 25 z 2 : one has ∥P (T )∥33 > 113.8 while ∥P (S)∥33 ≤ 112. Every step
                                                                                    of this proof is verified in exact rational arithmetic. We then prove that the conjecture fails
                                                                                    for every exponent p ∈ [11/5, 41/10] and, by duality, for every p ∈ [41/31, 11/6]. The upper
                                                                                    bounds for the shift come from a certificate principle: a two step Bellman potential Φ with
                                                                                    |a0 x + a1 y + a2 z|p ≤ K|x|p + Φ(x, y) − Φ(y, z) on R3 telescopes to ∥P (S)∥pp ≤ K. Continuity in p
                                                                                    is handled by the Riesz-Thorin log convexity of p 7→ ∥P (S)∥p and by ball arithmetic. Nonrigorous
                                                                                    numerics suggest that the conjecture fails for every p ̸= 2.


                                                                                                                          1. Introduction
                                                                              Let 1 ≤ p ≤ ∞ and let S denote the right shift on ℓp (Z+ ). For a polynomial P (z) = k ak z k ,
                                                                                                                                                                  P
                                                                            the operator P (S) is convolution by the coefficient sequence a = (ak ). Matsaev’s conjecture,
                                                                            popularised by Peller [7], asks whether
                                                                            (1)                                    ∥P (T )∥Lp →Lp ≤ ∥P (S)∥ℓp →ℓp
                                                                            for every contraction T of every space Lp (Ω, µ) and every polynomial P . For p = 2, (1) is von
                                                                            Neumann’s inequality, since ∥P (S)∥ℓ2 = sup|z|≤1 |P (z)| [8]. For positive contractions, (1) holds
                                                                            for all p, because positive contractions of Lp admit isometric dilations by the Akcoglu-Sucheston
                                                                            theorem [1]. In 2011 Drury [4] gave a counterexample for p = 4. For p ∈ {1, ∞} the inequality is
                                                                            trivial, and we are not aware of a published counterexample for any exponent other than p = 4.
                                                                            The noncommutative variant was studied by Arhancet [2] and the multivariate variant by Ray
                                                                            [3].
                                                                               Our main results are as follows.
                                                                            Theorem 1. Let
                                                                                                           49431   860779 
                                                                                                 T =        200000
                                                                                                             974127
                                                                                                                    1000000
                                                                                                                     14251   ,   P (z) = 1 − 25 z − 52 z 2 .
                                                                                                          − 1000000 125000
                                                                                                          3
                                                                            Then T is a contraction of ℓ2 (real or complex), and
                                                                                              ∥P (T )∥3ℓ3 →ℓ3 ≥ 113.819 > 112 ≥ ∥P (S)∥3ℓ3 (Z+ )→ℓ3 (Z+ ) .
                                                                                                        2    2

                                                                            In particular Matsaev’s conjecture fails for p = 3, and, taking transposes, for p = 3/2.
                                                                            Theorem 2. For every p ∈ [11/5, 41/10] there are a real 2 × 2 contraction Tp of ℓp2 and a
                                                                            quadratic polynomial Pp with ∥Pp (Tp )∥ℓp2 > ∥Pp (S)∥ℓp (Z+ ) . The pairs (Tp , Pp ) can be chosen
                                                                            piecewise constant in p, from the nine explicit rational pairs of Table 1. Consequently Matsaev’s
                                                                            conjecture fails for every p ∈ [41/31, 11/6] ∪ [11/5, 41/10].

                                                                              Date: December 2026.
                                                                                                                                     1


2                                         LLUIS ERIKSSON

   The exponent p = 4 lies in the interval [19/5, 41/10] of Table 1, so Theorem 2 also gives an
independent certified proof of Drury’s result [4].
   The difficulty in disproving (1) lies in the right hand side: for p ̸= 2 there is no formula for
the norm of a convolution operator on ℓp , and lower bounds (test vectors, cyclic truncations)
are easy while upper bounds are not. Our main tool is a certificate principle (Proposition 7)
which turns an upper bound for ∥P (S)∥p into a pointwise inequality in three real variables. For
quadratic P we find the potential by linear programming and verify the pointwise inequality
rigorously by branch and bound, in exact rational arithmetic for p = 3 and in ball arithmetic for
the remaining exponents.
Remark 3. Numerically the best ratio ∥P (T )∥p /∥P (S)∥p over real 2 × 2 contractions and
quadratic P is about 1.025 at p = 3, about 1.010 at√p = 6, about 1.0035 at p = 10, and near p = 2
the values are consistent with a growth like 1 + c p − 2, c ≈ 0.033 (Section 5). We conjecture
that (1) fails for every p ∈ (1, ∞) \ {2}.

                                          2. Reductions
   Throughout, ℓp2 denotes R2 or C2 with the norm ∥v∥p = (|v1 |p + |v2 |p )1/p ; it is the space Lp of
the two point space with counting measure, so a contraction of ℓp2 is a legitimate test operator
for (1).
Lemma 4 (real and complex norms). Let R be a real linear operator between real Lp spaces,
1 ≤ p < ∞, and let RC be its complexification. Then ∥RC ∥ = ∥R∥.
                                   R 2π                             R 2π
Proof. For α ∈ C one has |α|p = γp 0 |Re(eiθ α)|p dθ with γp−1 = 0 |cos θ|p dθ. Applying this
pointwise to RC (f + ig) = Rf + iRg and using Re(eiθ (Rf + iRg)) = R(cos θf − sin θg) gives
                    R 2π
∥RC (f + ig)∥pp = γp 0 ∥R(cos θf − sin θg)∥pp dθ ≤ ∥R∥p ∥f + ig∥pp . This is the Marcinkiewicz-
Zygmund argument [6].                                                                        □
  By Lemma 4 all norms below may be computed over R: the matrices T , P (T ) and the
convolution operators have real entries.
Lemma 5 (shift and convolution). Let a = (a0 , a1 , a2 ) and let Ca be convolution by a on ℓp (Z),
1 < p < ∞. Then ∥P (S)∥ℓp (Z+ ) ≤ ∥Ca ∥ℓp (Z) and ∥Ca ∥ℓp (Z) = ∥Ca ∥ℓp′ (Z) , where 1/p + 1/p′ = 1.
Proof. Extending sequences on Z+ by zero is an isometry J with Ca J = JP (S), which gives
                                                                ′
the first claim. The adjoint of Ca on ℓp (Z) is Ca∗ acting on ℓp (Z), where a∗k = a−k . With
the reflection (Rf )n = f−n , an isometry of every ℓq (Z), one checks RCa R = Ca∗ . Hence
∥Ca ∥p = ∥Ca∗ ∥p′ = ∥Ca ∥p′ .                                                             □
Lemma 6 (log convexity). For a fixed finitely supported a, the function 1/p 7→ log∥Ca ∥ℓp (Z;C) is
convex on [0, 1]. In particular ∥Ca ∥p ≤ max(∥Ca ∥p0 , ∥Ca ∥p1 ) for p between p0 and p1 .
Proof. This is the Riesz-Thorin theorem applied to the single operator Ca .                         □
Proposition 7 (certificate principle). Let 1 ≤ p < ∞, a ∈ R3 , K ≥ 0, and let Φ : R2 → R
satisfy Φ(0, 0) = 0 and
(2)     G(x, y, z) := |a0 x + a1 y + a2 z|p − K|x|p − Φ(x, y) + Φ(y, z) ≤ 0     (x, y, z ∈ R).
Then ∥Ca ∥ℓp (Z) ≤ K 1/p for real and for complex scalars, hence ∥P (S)∥ℓp (Z+ ) ≤ K 1/p .
Proof. Let f be a real sequence supported in {1, . . . , N }. We sum (2) at the points (x, y, z) =
(fn , fn−1 , fn−2 ) over n = 1, . . . , N + 2. The potential terms then telescope to
                       Φ(fN +2 , fN +1 ) − Φ(f0 , f−1 ) = Φ(0, 0) − Φ(0, 0) = 0,
          p        p
so ∥Ca f ∥p ≤ K∥f ∥p . Finitely supported sequences are dense, and Lemmas 4 and 5 conclude.         □


MATSAEV’S CONJECTURE FAILS ON A CONTINUUM OF EXPONENTS                                     3

   The telescoping identity and the summation step are formalised in Lean (Section 6).
   We use potentials of the form
                                                              y
(3)              Φ(x, y) = (|x| + |y|)p φ(s),  s = sgn(x)           ∈ [−1, 1],
                                                          |x| + |y|
with s = 1 when x = 0, where φ is continuous and piecewise linear on the uniform grid
sk = −1 + 2k/m, with rational values and φ(−1) = φ(1). Then Φ is even, continuous, positively
homogeneous of degree p, and Φ(0, 0) = 0. Since G is even and positively homogeneous of degree
p, (2) holds on R3 as soon as it holds on the three faces {x = 1}, {y = 1}, {z = 1} of the cube
[−1, 1]3 .

                                         3. The exponent p = 3
Proof of Theorem 1. Contraction. For v = (1, s) and v = (s, 1) with s ∈ [−1, 1] we must show
|t11 v1 + t12 v2 |3 + |t21 v1 + t22 v2 |3 ≤ |v1 |3 + |v2 |3 . Splitting [−1, 1] at the zeros of the three linear
forms involved, each side is a cubic polynomial in s on every piece, and the difference is shown
to be nonpositive by exact Bernstein expansion with bisection (21 pieces in total). By Lemma 4
the complex norm is also at most 1.
   Lower bound. With v = ( 184101           338271
                                   250000 , 500000 ) an exact computation gives

    ∥P (T )v∥33   5977658750197994831031431310243468056800776740037619
           3    =                                                      = 113.8192 . . .
      ∥v∥3         52518856806479952000000000000000000000000000000000
   Upper bound. We take K = 112 and a potential (3) with m = 100 whose node values are
rationals with denominator 106 (file certs/p3_certificate.json). Inequality (2) is verified
on the cube faces by branch and bound in exact rational arithmetic. On a box on which each
coordinate has constant sign, the linear form a · v attains its extreme values at vertices, |x|3 is
bounded below by its value at the vertex closest to the origin, s is monotone in each variable
so its range is spanned by its vertex values, and the range of φ on an interval is spanned by its
endpoint values and the grid values inside. These enclosures give an upper bound for G on the
box. Starting from the twelve boxes obtained by fixing one coordinate to 1 and the signs of the
two others, and bisecting the longest edge, all 354 242 final boxes satisfy the bound ≤ 0, with
maximal depth 22. Proposition 7 gives ∥P (S)∥33 ≤ 112.
                                                     3/2
   Duality. The transpose T t is a contraction of ℓ2 and ∥P (T t )∥3/2 = ∥P (T )t ∥3/2 = ∥P (T )∥3 ,
while Lemma 5 gives ∥P (S)∥ℓ3/2 (Z+ ) ≤ ∥Ca ∥ℓ3/2 (Z) = ∥Ca ∥ℓ3 (Z) ≤ 1121/3 .                   □

   The numerical value of the shift norm is ∥P (S)∥3 ≈ 4.795 (a cyclic power method gives
4.7940 from below; the linear programme gives 4.7958), while ∥P (T )∥3 ≥ 4.84624 and 1121/3 =
4.82028 . . . The certified violation ratio is therefore at least 1.0053.

                                   4. A continuum of exponents
    For an interval I = [pl , ph ] a certificate consists of rationals a = (1, a1 , a2 ), a rational 2 × 2
matrix T , a rational vector v, a rational B, rationals Kl ≤ B pl and Kh ≤ B ph , and two potentials
φl , φh such that
     (1) ∥T ∥ℓp2 ≤ 1 for every p ∈ I;
     (2) ∥P (T )v∥p > B∥v∥p for every p ∈ I;
     (3) (2) holds with (pl , Kl , φl ) and with (ph , Kh , φh ).
                                                                        1/p    1/ph
By Proposition 7 and Lemma 6, (3) gives ∥P (S)∥p ≤ max(Kl l , Kh                      ) ≤ B for all p ∈ I, and
with (1) and (2) we get a counterexample to (1) at every p ∈ I.


4                                              LLUIS ERIKSSON

   Conditions (1) and (2) are verified by branch and bound in the pair (s, p), respectively in
p, using that t 7→ tp is monotone in t ≥ 0 and that p 7→ tp is monotone for fixed t ≥ 0, so
enclosures are obtained from the corners of each box; all evaluations of tp with rational t and p
are done in Arb ball arithmetic [5] at 96 bits. Condition (3) is verified exactly as in the case
p = 3, with Arb enclosures of tp . The data are listed in Table 1; the potentials are in the files
certs/interval_*.json.

        I = [pl , ph ]    a1      a2       B        Kl          Kh                 boxes
          [ 11    23
             5 , 10 ]    −2.21   −2.51   4.3389   25.2484     29.2397      96418 / 182452 / 851456
            23 49
          [ 10 , 20 ]    −2.29   −2.96   4.8467    37.716      47.7906     84604 / 150147 / 921429
            49 13
          [ 20 , 5]      −2.39   −3.35   5.3305   60.3366     77.5526      94252 / 118334 / 409082
            13 14
          [5, 5]         −2.5    −3.96   6.0331 107.0053      153.2898     68278 / 101744 / 629037
           [ 14
              5 , 3]     −2.63   −4.83   7.0148   233.799     345.1802     70873 / 130512 / 478376
           [3, 13 4 ]    −2.92   −5.36   7.7901 472.7473      789.7958     11265 / 149612 / 648405
           [ 13
              4 2]
                ,  7
                         −3.12   −5.89   8.5166 1055.2741    1802.7349     10534 / 196720 / 508349
             7 19
           [2, 5 ]       −3.33   −6.58   9.4101 2556.1117    5007.9283     11069 / 460575 / 846687
          [ 19    41
             5 , 10 ]    −3.31   −7.18   10.0482 6425.9216   12839.9079   12427 / 1331398 / 2704210
         Table 1. Certified intervals for Theorem 2. For each interval I the polynomial
         is P (z) = 1 + a1 z + a2 z 2 ; B separates the certified lower bound for ∥P (T )∥p from
         the certified upper bound for ∥P (S)∥p on all of I. The last columns give the
         number of boxes in the three branch and bound verifications.


Proof of Theorem 2. The nine intervals of Table 1 cover [11/5, 41/10] and each carries a verified
certificate. The dual range follows from Lemma 5 as in the proof of Theorem 1.                 □
    Explicitly, for every interval I = [pl , ph ] of Table 1 the verified chain of inequalities is
                                  1/p    1/p            ∥P (T )v∥p
              ∥P (S)∥p ≤ max Kl l , Kh h ≤ B <                      ≤ ∥P (T )∥p      (p ∈ I),
                                                            ∥v∥p
with Kl ≤ B pl and Kh ≤ B ph checked in ball arithmetic, the strict inequality checked on all of I,
and ∥T ∥p ≤ 1 on all of I. The matrices T and the vectors v are listed exactly in Table 2 of the
appendix.
Remark 8. The same pipeline produced numerical counterexamples up to p = 10 (Section 5),
but above p = 41/10 the rigorous certificates were not completed within our computational
budget: either the linear programme for φ on a uniform grid with m = 100 did not reach a
positive slack, or the branch and bound did not finish. We claim nothing beyond [11/5, 41/10]
and p = 3, apart from the dual exponents.

                                         5. Numerical landscape
   We estimated ∥P (S)∥p from above by the linear programme behind (2) (on a sample of 1.6 · 105
points, which is not rigorous but agrees with cyclic lower bounds to three or four digits) and
maximised ∥P (T )∥p /∥P (S)∥p over real 2 × 2 contractions T and P (z) = 1 + bz + cz 2 . Typical
values are
                   p      2.1     2.25    2.5       3       4        6        10
                 ratio 1.0106 1.0183 1.0233 1.0246 1.0204 1.0101 1.0035
                                                        √
The values near p = 2 are consistent with a growth 1 + c p − 2, which suggests that the violation
is produced by a singular perturbation of an ℓ2 extremal configuration. In all optimised examples
T is close to a scaled rotation and the polynomial has two real zeros of opposite signs. We were


MATSAEV’S CONJECTURE FAILS ON A CONTINUUM OF EXPONENTS                            5

unable to find violations with P of degree one, as expected from ∥P (S)∥p = |a0 | + |a1 | for linear
P.
Conjecture 9. Matsaev’s conjecture fails for every p ∈ (1, ∞)\{2}; already real 2×2 contractions
and quadratic polynomials suffice.

                                             6. Verification
   The accompanying repository contains five independent layers. (a) verify/verify_zero_
float.py proves Theorem 1 in exact rational arithmetic; an AST audit certifies that the file
contains no floating point literal, no true division operator and no power operator. verify/
verify_intervals_arb.py replays every certificate of Table 1 with exact rationals and Arb
balls. (b) verify/hp_check.py recomputes all norms at fifty digits with mpmath, brackets each
shift norm between a cyclic lower bound and the certified upper bound, and samples the pointwise
inequalities. (c) A pytest suite run with warnings as errors, including adversarial negative
controls: a constant K below the true value is refuted by an explicit sequence, a dilated T fails
the contraction test, a tampered potential violates (2), and the classical cases (p = 2, nonnegative
coefficients) show no violation. (d) A Lean 4 file using only the core library proves the telescoping
lemma, the summation step of Proposition 7 for integer data, and the exact integer inequality
behind the lower bound of Theorem 1; it uses no sorry and depends only on the axioms propext
and Quot.sound. (e) This paper. The analytic inputs (Lemmas 4, 5, 6) are classical and are not
formalised.

                 Appendix A. Exact data of the interval certificates


                             I                   T                   v
                                                                       
                                        0.243549 −0.952676       0.630634
                         [ 11   23
                            5 , 10 ]    0.891867 0.316057        0.776081
                                                                       
                                         0.363365 0.846218       0.783583
                         [ 23   49
                           10 , 20 ]    −0.940881 0.252539       0.621287
                                                                        
                                        0.398501 −0.803156      −0.788158
                         [ 49   13
                           20 , 5 ]     0.934279 0.248842        0.615473
                                                                       
                                         0.446012 0.748655       0.794573
                         [ 13   14
                            5 , 5 ]     −0.923626 0.249936       0.607169
                                                                        
                                        0.494279 −0.690739      −0.799571
                          [ 14
                             5 , 3]      0.91407   0.249849      0.600571
                                                                       
                                        0.279223 −0.881249       0.544472
                          [3, 13
                              4 ]       0.542915 0.622183        0.838779
                                                                        
                                         0.259625 0.881784      −0.545842
                         [ 13   7
                            4 , 2]      −0.490735 0.652132       0.837888
                                                                       
                                        0.254728 −0.869614       0.531443
                         [ 72 , 19
                                 5 ]    0.408477    0.71076      0.847094
                                                                       
                                         0.707494 0.399778       0.83208
                         [ 19   41
                            5 , 10 ]    −0.882565 0.226825       0.554656
       Table 2. The rational matrices T and test vectors v of Table 1; all entries are
       exact terminating decimals.


6                                                  LLUIS ERIKSSON

                                                    References
    [1] M. A. Akcoglu and L. Sucheston, Dilations of positive contractions on Lp spaces, Canad. Math. Bull. 20
        (1977), 285-292.
    [2] C. Arhancet, On Matsaev’s conjecture for contractions on noncommutative Lp -spaces, J. Operator Theory 69
        (2013), 387-421.
    [3] S. K. Ray, On multivariate Matsaev’s conjecture, preprint, arXiv:1703.00733.
    [4] S. W. Drury, A counterexample to a conjecture of Matsaev, Linear Algebra Appl. 435 (2011), 323-329,
        doi:10.1016/j.laa.2011.01.022.
    [5] F. Johansson, Arb: efficient arbitrary precision midpoint radius interval arithmetic, IEEE Trans. Comput. 66
        (2017), 1281-1292.
    [6] J. Marcinkiewicz and A. Zygmund, Quelques inégalités pour les opérations linéaires, Fund. Math. 32 (1939),
        115-121.
    [7] V. V. Peller, Estimates of functions of power bounded operators on Hilbert spaces, J. Operator Theory 7
        (1982), 341-372.
    [8] J. von Neumann, Eine Spektraltheorie für allgemeine Operatoren eines unitären Raumes, Math. Nachr. 4
        (1951), 258-281.
