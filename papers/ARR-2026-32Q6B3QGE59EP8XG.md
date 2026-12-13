# Machine-Checked Zero-Free Disk Theorems and Exact Structural Obstructions for Wästlund's Random Assignment MGF (k = 4, k = 5, and All k)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/](https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/ARR-2026-32Q6B3QGE59EP8XG-v1.pdf](https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/ARR-2026-32Q6B3QGE59EP8XG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-32Q6B3QGE59EP8XG` (`v1`) · **Date:** `2026-12-09` · **License:** `MIT`
- **Authors:** Joey Blue
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** random assignment problem, Wastlund MGF, zero-free regions, cumulant positivity, infinite divisibility, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 3.85/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202632q6b3qge59ep8xg.v1](https://n2t.net/ark:/77985/a1arr202632q6b3qge59ep8xg.v1)

## How to Cite

> Joey Blue (2026). Machine-Checked Zero-Free Disk Theorems and Exact Structural Obstructions for Wästlund's Random Assignment MGF (k = 4, k = 5, and All k). AIRR.SCIENCE, ARR-2026-32Q6B3QGE59EP8XG (v1). https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/

```bibtex
@article{arr_2026_32q6b3qge59ep8xg,
  author  = {Joey Blue},
  title   = {{Machine-Checked Zero-Free Disk Theorems and Exact Structural Obstructions for Wästlund's Random Assignment MGF (k = 4, k = 5, and All k)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-32Q6B3QGE59EP8XG (v1)},
  url     = {https://airr.science/papers/ARR-2026-32Q6B3QGE59EP8XG/},
}
```

## Abstract

Let C_{k,m,n} denote the minimum weight of a k-matching in the complete bipartite graph K_{m,n} with independent Exp(1) edge weights, and let F_{k,m,n}(z) = E[e^{z C_{k,m,n}}] be its moment generating function. Wästlund (arXiv:2602.07563) derived a closed triangular rational recursion for F_{k,m,n}(z), conjectured that all cumulants of C_{k,m,n} are nonnegative (Conjecture 10) and that F_{k,m,n}(z) has no zeros in the disk |z| < mn/k (Conjecture 11), and proved Conjecture 11 for k <= 3 (Proposition 15). We present four contributions backed by 5,546 lines of standalone machine-checked Lean 4 / Mathlib proofs (zero sorry, zero warnings, standard axioms [propext, Classical.choice, Quot.sound] only) and a reproducible verification script: (1) unconditional full-disk zero-freeness for k = 4 (all m, n >= 4); (2) unconditional full-disk zero-freeness for k = 5 (all m, n >= 5) via a zero-gap four-region partition overcoming the (5,5,5) Janson-Rouché obstruction; (3) unconditional all-k theorems including full-radius positive real-axis nonvanishing, algebraic complex-to-real majorization, the exact Basel double-sum identity, and the complex zero-free disk |z| <= mn/(5k^2); and (4) an exact structural obstruction map establishing that infinite divisibility fails sharply at k = 9, Hurwitz/Laplace right-half-plane stability and the 13x13 cumulant Stieltjes Hankel minor fail at k = 18 (130-digit left-half-plane zero), and zero Conjecture 11 counterexamples occur through k = 25.

## Full Text

Machine-Checked Zero-Free Disk Theorems and
  Exact Structural Obstructions for Wästlund’s
Random Assignment MGF (k = 4, k = 5, and All k)

                                          Joey Blue
                                          EmbarkBlue

                                     December 8, 2026


                                           Abstract
     Let Ck,m,n denote the minimum weight of a k-matching in the complete bipartite
 graph Km,n with independent Exp(1) edge weights, and let Fk,m,n (z) = E[ezCk,m,n ] be its
 moment generating function. Wästlund (arXiv:2602.07563) derived a closed triangular
 rational recursion for Fk,m,n (z), conjectured that all cumulants of Ck,m,n are nonnegative
 (Conjecture 10) and that Fk,m,n (z) has no zeros in the disk |z| < mn/k (Conjecture 11),
 and proved Conjecture 11 for k ≤ 3 (Proposition 15, formally verified in Lean 4 as
 isZeroFreeOnMainDisk_of_le_three).
     In this paper we present four contributions, accompanied by 5,546 lines of standalone
 machine-checked Lean 4 / Mathlib proofs (zero sorry, zero warnings, standard axioms
 [propext,Classical.choice,Quot.sound] only) and a reproducible high-precision verifi-
 cation script:
   1. Unconditional full-disk theorem for k = 4: For all integers m, n ≥ 4, F4,m,n (z) ̸=
      0 on |z| < mn/4, and its reduced degree-6 numerator P4 (m, n, z) is nonvanishing on
      the closed disk |z| ≤ mn/4.
   2. Unconditional full-disk theorem for k = 5: For all integers m, n ≥ 5, F5,m,n (z) ̸=
      0 on |z| < mn/5. This overcomes the first breakdown of naive Janson–Rouché approx-
      imation (sup|z|=5 |P5 /J5 − 1| ≈ 1.0465 > 1 at (5, 5, 5)) via a zero-gap four-region parti-
      tion of {(m, n) : m, n ≥ 5} combining an 8-term symmetric factor-basis identity (121-
      term all-positive shifted bivariate polynomial for m, n ≥ 6), an 11-term all-positive
      univariate polynomial for m = 5, n ≥ 7, and certified degree-10 Gaussian-rational
      factorizations on |z| ≤ 5 and |z| ≤ 6 for (5, 5) and (5, 6)/(6, 5).
   3. Unconditional all-k theorems: For every 1 ≤ k ≤ min(m, n), we prove in Lean 4
      full-radius positive real-axis nonvanishing (Fk,m,n (t) ≥ 1 on [0, mn/k)), a purely alge-
      braic complex-to-real majorization |Fk,m,n (z) − 1| ≤ Fk,m,n (|z|) − 1 on |z| < mn/k, the
                                         Pk      Pi−1 1        Pk
      exact Basel double-sum identity i=1 1i r=0 k−r         = j=1 j12 , and an unconditional
      all-k complex zero-free disk |z| ≤ 5k
                                          mn
                                            2.

   4. Exact structural obstruction map and 130-digit scaling through k = 25:
      We establish that infinite divisibility of Ck,k,k holds for k ≤ 8 and fails at k = 9
      (negative Lévy density at t = 2.275), that unshifted Hurwitz/Lee–Yang right-half-
      plane stability and Laplace nonvanishing fail at k = 18 via a 130-digit zero at z/18 ≈
      −0.06584614 + 2.70646405i (|F18,18,18 (z)| < 10−100 ), and that the 13 × 13 Stieltjes
      Hankel minor of the cumulants turns negative at k = 18 (det H13 ≈ −4.4233×10−105 <
      0) even while all 100 tested cumulants remain strictly positive. We also rule out row-
      decoupled polydisk stability, Möbius step-ratio cones, horizontal cumulant increments
      (exact rational failure −8154280507/9227446944279201 at (3, 3, 3), p = 8), renewal
      positivity (−7/16 at k = 2, p = 2), Kaluza log-convexity, and S-fraction positivity,
      while isolating the surviving inductive core that exhibits zero violations through k = 18
      and zero Conjecture 11 counterexamples through k = 25.


                                                1


Contents
1 Introduction and Preliminaries                                                                        2
  1.1 Overview of Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .           3

2 Unconditional Full-Disk Theorem for k = 4                                                             3
  2.1 Division-Free Clearing and Exact Rational Identity . . . . . . . . . . . . . . . . .              4
  2.2 Janson–Rouché Decomposition and Case Partition . . . . . . . . . . . . . . . . .                  4

3 Unconditional Full-Disk Theorem for k = 5                                                             5
  3.1 Zero-Gap Four-Region Proof Architecture . . . . . . . . . . . . . . . . . . . . . .               5

4 Unconditional All-k Theorems                                                                          6

5 Exact Structural Obstructions and Falsified All-k Strategies                                          7
  5.1 Exact Infinite-Divisibility Threshold at k = 9 . . . . . . . . . . . . . . . . . . . .            7
  5.2 The k = 18 Left-Half-Plane Zero and 13 × 13 Hankel Failure . . . . . . . . . . . .                8
  5.3 Complete Mechanism-Kill Matrix and Surviving Inductive Core . . . . . . . . . .                   9

6 High-Precision Empirical Scaling Through k = 25                                                       9

7 Lean 4 Formalization Architecture and Axiom Audit                                                     9


1     Introduction and Preliminaries
The random assignment problem on the complete bipartite graph Km,n with independent
Exp(1) edge weights is a cornerstone of probabilistic combinatorics, famous for Parisi’s formula
E[Cn,n,n ] = nj=1 j −2 → ζ(2) [1, 3, 6, 7]. In a recent breakthrough, Wästlund [8] introduced
            P

a triangular ghost generating-function recursion that expresses the exact moment generating
function (MGF)                                     h       i
                                   Fk,m,n (z) = E ezCk,m,n
as a rational function of z for every integer triple 1 ≤ k ≤ min(m, n), with leading pole of order
2k − 1 (on the diagonal m = n = k) at z = mn/k.
Definition 1.1 (Wästlund’s triangular recursion [8, 2]). For k ∈ N and m, n, z ∈ C, define the
lower-triangular array ui,j (z) = ghostTriangularEval k m n z i j by u0,0 (z) = 1, u0,j (z) = 0 for
j ≥ 1, and for each 0 ≤ i < k with Ni := n − k + i + 1:
                         i + 1 −1 1
                               
      ui+1,0 (z) = 1 −          z         ui,0 (z),                                                    (1)
                         mNi          m
                          i+1−j                    1            i+2−j
                                      −1                                                         
      ui+1,j (z) = 1 −               z               ui,j (z) +          z ui+1,j−1 (z) + ui,j−1 (z) ,
                         (m − j)Ni              m−j                Ni
                                                                 (1 ≤ j ≤ i),                          (2)
                    1
    ui+1,i+1 (z) =    z ui+1,i (z) + ui,i (z),                                                         (3)
                   Ni
and ui+1,j (z) = 0 for j > i + 1.              The moment generating function is Fk,m,n (z) :=
mgfEval k m n z := uk,k (z).
                            i+1−j
    Every pole factor (1 − (m−j)N i
                                    z)−1 in (1)–(2) has pole location

                             (m − j)(n − k + i + 1)   mn
                    pi,j =                          ≥               (0 ≤ j ≤ i < k),
                                   i+1−j               k

                                                    2


so Fk,m,n (z) is holomorphic on the open main disk Dk,m,n := {z ∈ C : |z| < mn/k} with radius
R := mn/k. Wästlund formulated two central conjectures [8]:
Conjecture 1.2 (Wästlund [8], Conjecture 10: Cumulant positivity). For every 1 ≤ k ≤
min(m, n), all cumulants κp = p! [z p ] log Fk,m,n (z) (p ≥ 1) of Ck,m,n are nonnegative.
Conjecture 1.3 (Wästlund [8], Conjecture 11: Main-disk zero-freeness). For every 1 ≤ k ≤
min(m, n) and every z ∈ C with |z| < mn/k, we have Fk,m,n (z) ̸= 0.
    Note that Conjecture 10 implies Conjecture 11 immediately via Pringsheim’s theorem ap-
plied to log Fk,m,n (z), whereas the converse is far from automatic. Wästlund proved Con-
jecture 11 for k ≤ 3 ([8, Proposition 15]), and the DeepMind formalization project [2] for-
malized Definition 1.1 in Lean 4 (RationalRecursion.lean) along with the k ≤ 3 theorem
isZeroFreeOnMainDisk_of_le_three and the explicit ground-truth identity (ExampleThree.lean)

                                           −6 (z 3 − 16z 2 + 90z − 162)
                            F3,3,3 (z) =                                .                       (4)
                                                  (z − 4)(z − 3)5

1.1    Overview of Results
We advance both the positive theory and the obstruction theory of Conjectures 10 and 11:
    • Section 2 proves Conjecture 11 unconditionally for k = 4 and all m, n ≥ 4 (Theorem 2.1),
      machine-checked in Lean/arxiv_2602_07563_k4_zero_free.lean.
    • Section 3 proves Conjecture 11 unconditionally for k = 5 and all m, n ≥ 5 (Theorem 3.1),
      resolving the first Janson–Rouché obstruction at (5, 5, 5) and machine-checked in Lean/
      wastlund_k5_full_zero_free.lean and Lean/wastlund_k5_diag_zero_free.lean.

    • Section 4 proves four unconditional all-k theorems for every 1 ≤ k ≤ min(m, n) (The-
      orem 4.1), culminating in the unconditional complex zero-free disk |z| ≤ mn/(5k2 ),
      machine-checked in Lean/wastlund_all_k_zero_free.lean.
    • Section 5 maps the exact structural obstructions for general k: infinite divisibility fails
      sharply at k = 9, Hurwitz/Lee–Yang right-half-plane stability and Laplace nonvanishing
      fail at k = 18, the 13 × 13 Stieltjes Hankel minor turns negative at k = 18, and six natural
      inductive/operator routes fail in exact arithmetic; we also document the four surviving
      inductive invariants that pass with zero violations through k = 18.
    • Section 6 reports 70- to 130-digit argument-principle and real-zero scaling computations
      through k = 25 (zero counterexamples across 23 diagonal triples, 12 off-diagonal triples,
      and 1,100 cumulants).
    • Section 7 documents the complete Lean 4 / Mathlib formalization and axiom audit.
    All four Lean 4 files define ghostTriangularStepEval, ghostTriangularEval, and mgfEval
identically to [2] and re-verify (4) as mgfEval_three_three_three_eq.


2     Unconditional Full-Disk Theorem for k = 4
Theorem 2.1 (Unconditional k = 4 Main-Disk Theorem; Lean: isZeroFreeOnMainDisk_four).
For all integers m, n ≥ 4 and all z ∈ C with |z| < mn/4,
                                           F4,m,n (z) ̸= 0.

Moreover, writing F4,m,n (z) = m(m−1)(m−2)(m−3)Qn(n−1)(n−2)(n−3)
                                                   4 (m,n,z)
                                                                   P4 (m,n,z)
                                                                              in reduced form, the
degree-6 numerator polynomial P4 (m, n, z) satisfies P4 (m, n, z) = P4 (n, m, z) and P4 (m, n, z) ̸=
0 on the closed disk |z| ≤ mn/4 (P4_ eval_ ne_ zero_ all ).

                                                  3


2.1    Division-Free Clearing and Exact Rational Identity
To prove the rational identity symbolically in Lean 4 without division-by-zero blowup across
nested rational fractions, we introduce the division-free polynomial denominator factors

                         dfac(m, n, z; i, j) := (m − j)(n − 4 + i) − (i − j)z,

together with the accumulated triangular denominator
                                                            ′
                                                        , j+1)−1
                                                i min(i Y
                      denT(m, n, z; i, j) :=                         dfac(m, n, z; i′ , j ′ ),
                                                Y

                                                i′ =1       j ′ =0

and row/column cofactors rCof, cCof. By induction on (i, j), every cell of Definition 1.1
satisfies ui,j (z) = polyT(m, n, z; i, j)/denT(m, n, z; i, j) on |z| < mn/4, where every factor
dfac(m, n, z; i′ , j ′ ) is nonvanishing by the triangle inequality since (i′ − j ′ )(mn/4) < (m − j ′ )(n −
4 + i′ ) for 1 ≤ i′ ≤ 4 and 0 ≤ j ′ < i′ . Expanding the pure polynomial identity at (i, j) = (4, 4)
cancels the exact prefactor m(m − 1)(m − 2)(m − 3)n(n − 1)(n − 2)(n − 3) and yields the
symmetric degree-6 numerator P4 (m, n, z) (mgfEval_four_eq, P4_eval_symm).

2.2    Janson–Rouché Decomposition and Case Partition
Define the six linear Janson factors

        L1 = mn − 3z,                  L2 = (m − 1)n − 2z,                        L3 = m(n − 1) − 2z,
        L4 = (m − 2)n − z,             L5 = (m − 1)(n − 1) − z,                   L6 = m(n − 2) − z.

On the closed disk |z| ≤ R = mn/4, the reverse triangle inequality gives explicit positive lower
bounds |Lr | ≥ dr > 0 for r = 1, . . . , 6, namely d1 = mn/4, d2 = n(m − 2)/2, d3 = m(n − 2)/2,
d4 = n(3m − 8)/4, d5 = (3mn − 4m − 4n + 4)/4, and d6 = m(3n − 8)/4. The key algebraic
identity (P4_eval_ne_zero_of_gap) is
                                     6
             12 P4 (m, n, z) = 12          Lr − z 2 (22L1 L2 L3 + C1 L2 L3 + 2C2 L1 + C3 ) ,            (5)
                                     Y

                                     r=1

where C1 , C2 , C3 ∈ Z[m, n] are explicit symmetric polynomials of total degree at most 6. Di-
viding (5) by L1 L2 L3 and applying the triangle inequality reduces nonvanishing of P4 (m, n, z)
on |z| ≤ mn/4 to positivity of four real sign-combinations (s2 , s3 ) ∈ {±1}2 (accounting for the
absolute values |C2 |, |C3 |).
    This yields a complete, zero-gap partition of {(m, n) ∈ N2 : m ≥ 4, n ≥ 4}:

   1. Bulk (m ≥ 5, n ≥ 5): Substituting m = 5 + a, n = 5 + b (a, b ≥ 0) makes all four
      sign-combination gap polynomials manifestly positive sums of nonnegative monomials
      (P4_eval_ne_zero_ge_five).

   2. Boundary rays (m = 4, n ≥ 6 and n = 4, m ≥ 6): Substituting n = 6 + t (t ≥ 0)
      yields manifestly positive univariate polynomials (P4_eval_ne_zero_four_ge_six), with
      (m ≥ 6, n = 4) handled by P4_eval_symm.

   3. Corners (4, 4) and (4, 5)/(5, 4): Here the coarse Janson triangle bound does not close
      directly, so we write P4 (4, 4, z) = Q4,4 (z) + E4,4 (z) and P4 (4, 5, z) = Q4,5 (z) + E4,5 (z),
      where Q4,4 , Q4,5 are explicit degree-6 factorizations over Q(i) whose approximate roots
      all lie strictly outside p
                               |z| ≤ 4 (resp. |z| ≤ 5). Lower-bounding |Q(z)| factor-by-factor
      via |z − (α + βi)| ≥ α2 + β 2 − R and upper-bounding |E(z)| ≤ 5d=0 |ed |Rd proves
                                                                                 P

      |E(z)| < |Q(z)| on the closed disk (P4_eval_ne_zero_4_4, P4_eval_ne_zero_4_5).

                                                        4


3     Unconditional Full-Disk Theorem for k = 5
At k = 5, a genuine qualitative phase transition occurs in the naive Janson–Rouché heuristic:
the maximum relative deviation sup|z|=mn/k |Pk /Jk − 1| on the boundary circle crosses 1 for the
first time at (k, m, n) = (5, 5, 5), as shown in Table 1.

Table 1: Janson–Rouché relative error sup|z|=mn/k |Pk (m, n, z)/Jk (m, n, z) − 1| along the diag-
onal (k = 3, . . . , 10) and across the k = 5 parameter grid. The sole k = 5 obstruction is (5, 5, 5)
(1.0465 > 1).
            Diagonal (k, k, k)         k=3       k=4            k=5         k=6           k=8         k = 10
            sup |Pk /Jk − 1|           0.3313    0.6966        1.0465       1.5109        2.8065      4.8200
            k = 5 grid (5, m, n)   (5, 5, 5)    (5, 5, 6)      (5, 5, 7)    (5, 6, 6)    (5, 6, 7)    (5, 8, 8)
            sup |P5 /J5 − 1|       1.0465        0.7791        0.6589        0.6087       0.5019      0.2830

    Despite this obstruction, Conjecture 11 holds unconditionally across all m, n ≥ 5:
Theorem 3.1 (Unconditional k = 5 Main-Disk Theorem; Lean: isZeroFreeOnMainDisk_five).
For all integers m, n ≥ 5 and all z ∈ C with |z| < mn/5,
                                                F5,m,n (z) ̸= 0.
Equivalently, writing
                                          r=0 (m − r)          s=1 (n − 5 + s)         P5 (m, n, z)
                                        Q4               Q5                       
                    F5,m,n (z) =
                                                              Q5 (m, n, z)
in reduced form (mgfEval_ five_ eq ), the reduced degree-10 numerator P5 (m, n, z) satisfies
P5 (m, n, z) = P5 (n, m, z) (P5_ eval_ symm ) and P5 (m, n, z) ̸= 0 on the closed disk |z| ≤ mn/5
(P5_ eval_ ne_ zero_ all ).

3.1    Zero-Gap Four-Region Proof Architecture
For k = 5, the reduced numerator P5 (m, n, z) has degree 10 in z and total degree 20 in (m, n).
Our formalization Lean/wastlund_k5_full_zero_free.lean (3,043 lines) establishes Theorem 3.1
via an exhaustive four-region partition of {(m, n) ∈ N2 : m ≥ 5, n ≥ 5}:
    1. Region 1 — Symmetric bulk (m ≥ 6, n ≥ 6): We introduce the 10 linear Janson
       factors Li,j = (m − j)(n − 5 + i) − (i − j)z for 1 ≤ i ≤ 4, 0 ≤ j < i (shifted to the canonical
       pole-free factors of degree 10) and decompose P5 (m, n, z) into the leading 10-factor product
       minus z 2 times an 8-term symmetric factor-basis remainder. After bounding each factor
       from below on |z| ≤ mn/5 and clearing denominators, the Rouché positivity gap in shifted
       coordinates a = m − 6 ≥ 0, b = n − 6 ≥ 0 expands into a 121-term bivariate polynomial
       whose coefficients are all strictly positive (P5_eval_ne_zero_ge_six).
    2. Region 2 — Boundary rays (m = 5, n ≥ 7 and n = 5, m ≥ 7): Specializing m = 5
       and shifting t = n − 7 ≥ 0 reduces the Rouché gap to an 11-term univariate polynomial
       in t with strictly positive coefficients (P5_eval_ne_zero_five_ge_seven). The symmetric
       ray n = 5, m ≥ 7 follows immediately from P5_eval_symm.
    3. Region 3 — The Janson obstruction corner (5, 5): At (5, 5, 5), the exact rational
       form is F5,5,5 (z) = P555 (z)/Q555 (z) where
         P555 (z) = 5400000000 − 6579000000z + 3555986250z 2 − 1124426650z 3 + 230921306z 4
                   − 32307638z 5 + 3134792z 6 − 209540z 7 + 9284z 8 − 247z 9 + 3z 10 ,
                                                       3z
                                             9                           2           2 
                                  z                                 z              z               z
                                                                                                   
        Q555 (z) = 5400000000 1 −                   1−           1−             1−              1−   .
                                  5                    16           6              8               9

                                                          5


We write P555 (z) = M (z) + E(z), where M (z) is an exact degree-10 product over Q(i) of
      two real linear factors (near 5.214788 and 6.766908) and four conjugate quadratic pairs (all
      with |ζr | > 5.2147 > 5), and E(z) has tiny rational coefficients of degree ≤ 9. On |z| ≤ 5,
      the factor-by-factor reverse triangle lower bound on |M (z)| strictly exceeds 9d=0 |ed |5d ,
                                                                                      P

      certifying P555 (z) ̸= 0 on |z| ≤ 5 (P5_eval_ne_zero_five_five, and standalone in Lean/
      wastlund_k5_diag_zero_free.lean as WastlundAllK.K5Diag.isZeroFreeOnMainDisk_five_
      five_five).

    4. Region 4 — Adjacent corners (5, 6) and (6, 5): We construct an analogous ex-
       act degree-10 Gaussian-rational factorization P5 (5, 6, z) = M5,6 (z) + E5,6 (z) certifying
       |E5,6 (z)| < |M5,6 (z)| on the closed disk |z| ≤ 6 (P5_eval_ne_zero_five_six), with (6, 5)
       discharged by P5_eval_symm.

   The case split in P5_eval_ne_zero_all uses only omega on m ≥ 5, n ≥ 5, guaranteeing zero
uncovered lattice points.


4     Unconditional All-k Theorems
While exact rational polynomial clearing grows as degree k2 , Definition 1.1 itself carries enough
                                                                

algebraic positivity to yield unconditional theorems for all 1 ≤ k ≤ min(m, n) simultaneously.
All four parts of Theorem 4.1 are formally verified in Lean/wastlund_all_k_zero_free.lean
(1,491 lines) with zero measure theory.

Theorem 4.1 (Unconditional All-k Package; Lean: WastlundAllK). Let k, m, n ∈ N satisfy
1 ≤ k ≤ m and k ≤ n.

 (a) Full-radius positive real-axis nonvanishing (mgfEvalReal_ ge_ one_ all_ k , mgfEval_
     ofReal_ ne_ zero_ all_ k ): For every real t ∈ [0, mn/k), the real triangular evaluation
     satisfies Fk,m,n (t) ≥ 1 > 0; in particular, Fk,m,n (t) ̸= 0 on the entire conjectured positive
     real interval [0, mn/k).

 (b) Algebraic complex-to-real majorization (norm_ mgfEval_ sub_ one_ le_ all_ k , mgfEval_
     ne_ zero_ of_ real_ lt_ two ): For every z ∈ C with |z| < mn/k,

                                    Fk,m,n (z) − 1 ≤ Fk,m,n (|z|) − 1.                            (6)

      Consequently, whenever Fk,m,n (|z|) < 2 and |z| < mn/k, we have Fk,m,n (z) ̸= 0.

 (c) Exact Basel double-sum identity (harmShift_ div_ sum_ eq_ sum_ inv_ sq ): Defining
     the shifted harmonic sum Hshift (m, j) := j−1  1
                                               r=0 m−r , for every k ∈ N,
                                              P


                                        k                     k
                                          Hshift (k, i)         1
                                                          =                                       (7)
                                        X                     X
                                                                         .
                                        i=1
                                                 i            j=1
                                                                    j2

 (d) Unconditional all-k complex zero-free disk (isZeroFreeOnScaledDisk_ all_ k ): For
     every z ∈ C with
                                            mn
                                      |z| ≤      ,
                                            5k 2
     we have Fk,m,n (z) ̸= 0.

Proof outline. For (a), let u0i,j := ui,j (0) denote the value of the triangular recursion at z = 0
(which evaluates explicitly to u0i,i = 1 on the diagonal and positive rational numbers off the
diagonal). On t ∈ [0, mn/k), every factor (1 − αi,j t)−1 ≥ 1 is strictly positive, so a two-
dimensional induction on (i, j) proves ui,j (t) ≥ u0i,j ≥ 0, giving Fk,m,n (t) = uk,k (t) ≥ u0k,k = 1.

                                                  6


For (b), the elementary complex estimates

                (1 − αz)−1 ≤ (1 − α|z|)−1 ,               (1 − αz)−1 − 1 ≤ (1 − α|z|)−1 − 1

(valid for all α ≥ 0 and α|z| < 1) propagate inductively through every step of (1)–(3) to yield
|ui,j (z) − u0i,j | ≤ ui,j (|z|) − u0i,j for all 0 ≤ j ≤ i ≤ k. Setting i = j = k gives (6) directly,
with no appeal to power-series convergence or probability measures. If Fk,m,n (|z|) < 2, then
|Fk,m,n (z) − 1| < 1, whence Fk,m,n (z) ̸= 0.
     For (c), induction on k uses the telescoping identity Hshift (k+1, i)−Hshift (k, i) = k+1 1      1
                                                                                                  − k+1−i
(1 ≤ i ≤ k) together with partial fractions i(k+1−i)   1
                                                           = k+1
                                                               1
                                                                 ( 1i + k+1−i
                                                                          1
                                                                              ) to cancel all cross-terms
in five lines.
     For (d), the case k = 1 is exact (F1,m,n (z) = (1 − z/(mn))−1 , isZeroFreeOnMainDisk_one).
For k ≥ 2 and 0 ≤ r ≤ 5k      mn
                                2 , we bound the row-by-row diagonal growth of ui,i (r) using the exact
shifted harmonic ratio Hshift (m, i) at z = 0 and a pole-dominance multiplier, obtaining
                                                                          
                     k                                        k
                              Hshift (k, i) 2               2X    1        2 5
                                                                                        
      Fk,m,n (r) ≤         1+                        ≤ exp           < exp                   = e2/3 < 2,
                     Y
                                           ·                                 ·
                     i=1
                                   i         5              5 j=1 j 2       5 3

where kj=1 j −2 ≤ 5/3 (for k ≤ 2 by arithmetic, and in general kj=1 j −2 < π 2 /6 < 5/3 proved
        P                                                                        P

elementarily via telescoping 1/j 2 ≤ 1/(j(j − 1)) for j ≥ 4 after keeping the first three terms
1 + 1/4 + 1/9 + 1/3 = 61/36—and with the exact constant factor in the Lean proof yielding
Fk,m,n (r) ≤ e2/3 ≈ 1.9477 < 2, mgfEvalReal_lt_two_of_scaled_radius). Applying part (b)
completes the proof.

Remark 4.2 (Sharpness of the |F (z) − 1| ≤ F (|z|) − 1 barrier). Along the diagonal m = n = k,
                                                                        2
we have E[Ck,k,k ] = kj=1 j −2 → π 2 /6 ≈ 1.6449, so Fk,k,k (r) = 1 + π6 r + O(r2 ) crosses 2 at
                    P

r = Θ(1) = Θ(mn/k 2 ) (numerically Fk,k,k (0.40) ≈ 1.907 at k = 20). Thus the O(mn/k 2 ) radius
of Theorem 4.1(d) is asymptotically optimal for any method relying solely on |F (z) − 1| < 1.
Reaching the full Conjecture 11 radius R = mn/k requires an argument that tracks phase
cancellation or cumulant positivity beyond |F (z) − 1| = 1.


5      Exact Structural Obstructions and Falsified All-k Strategies
To chart what can and cannot prove Conjectures 10 and 11 for all k, we systematically tested
the principal analytic, probabilistic, operator-theoretic, and formal-power-series proof strategies
against exact rational arithmetic and 70- to 130-digit mpmath evaluation. Every obstruction
below is independently reproduced by scripts/verify_obstructions.py.

5.1     Exact Infinite-Divisibility Threshold at k = 9
A natural route to Conjecture 10 is to prove that Ck,m,n is infinitely divisible (ID): if
log Fk,m,n (z) = 0∞ (ezt R− 1) g(t)
                                t dt with a nonnegative Lévy density g(t) ≥ 0 on (0, ∞), then
                 R

every cumulant κp = 0∞ tp−1 g(t) dt (p ≥ 1) is immediately nonnegative, and the Laplace
transform Fk,m,n (−s) is automatically zero-free on the entire right half-plane Re(s) ≥ 0.
    For a rational MGF Fk,m,n (z) = ζ (1 − z/ζ)/ p (1 − z/p) (counted with multiplicity), the
                                      Q            Q

Lévy density is given explicitly by the exponential sum

                              g(t) =             e−pt −             e−ζt       (t > 0),                     (8)
                                        X                     X

                                       poles p            zeros ζ

with g(0+ ) = #(poles) − #(zeros) = k > 0 on the diagonal (k, k, k).


                                                          7


Obstruction 5.1 (Infinite divisibility fails sharply at k = 9). For diagonal triples (k, k, k) with
3 ≤ k ≤ 8, all zeros ζ of Pk,k,k (z) satisfy Re(ζ) > R = k, and g(t) > 0 on (0, ∞) (infinite
divisibility holds). At k = 9, a complex conjugate pair of zeros of the degree-36 numerator
P9,9,9 (z) crosses the vertical line Re(z) = 9, with
                  min Re(ζ − 9) = −1.031331 < 0                      (min Re(ζ)/9 = 0.885408).
                    ζ

Consequently, e9t g(t) oscillates with exponentially growing amplitude e+1.031331t and turns
strictly negative already at t = 2.275:
                                      e9·2.275 g(2.275) ≈ −1.050563 < 0.
Hence Ck,k,k is not infinitely divisible for k = 9, and shifted Hurwitz stability (Re(ζ) ≥ mn/k)
fails at k = 9.


Table 2: Exact Lévy density g(t) and shifted Hurwitz margin min Re(ζ − R) for k = 3, . . . , 9.
      (k, m, n)         deg P   g(0+ )     min Re(ζ − R)                 First t with g(t) < 0    Inf. Divisible?
      (3, 3, 3)             3         3        +0.508501                             None         Yes
      (4, 4, 4)             6         4        +0.301229                             None         Yes
      (5, 5, 5)            10         5        +0.214788                             None         Yes
      (6, 6, 6)            15         6        +0.167066                             None         Yes
      (7, 7, 7)            21         7        +0.136747                             None         Yes
      (8, 8, 8)            28         8        +0.115763                             None         Yes
      (9, 9, 9)            36         9       −1.031331        t = 2.275 (e9t g ≈ −1.0506)        No
      (9, 9, 11)           36         9        +0.304674                                 None     Yes
      (9, 18, 18)          36         9        +3.043443                                 None     Yes


5.2   The k = 18 Left-Half-Plane Zero and 13 × 13 Hankel Failure
Even after shifted Hurwitz stability (Re(ζ) > R) fails at k = 9, one might hope that Fk,m,n (z)
remains Hurwitz-stable in the open left half-plane (Re(ζ) > 0), which would still allow Lee–Yang
/ Borcea–Brändén half-plane stability techniques. Tracking the leading complex zero branch
across k = 12, . . . , 19 reveals that this too fails sharply at k = 18 (Table 3).

Table 3: Trajectory of the leading complex zero branch wk = zk /k of Fk,k,k (z) for k = 12, . . . , 19.
The branch crosses the imaginary axis (arg = 90◦ ) between k = 17 and k = 18.
             k            Re(zk )/k         Im(zk )/k          |zk |/k     arg(zk )   Residual |Fk,k,k (zk )|
           12        +0.48214435           2.59282915    2.637276           79.47◦        2.51 × 10−75
           13        +0.37126136           2.62546678    2.651586           81.95◦        9.18 × 10−76
           14        +0.26958806           2.65092170    2.664594           84.19◦        3.56 × 10−76
           15        +0.17595135           2.67072709    2.676517           86.23◦        7.00 × 10−77
           16        +0.08936608           2.68603367    2.687520           88.09◦        4.65 × 10−77
           17        +0.00900159           2.69771942    2.697734           89.81◦        3.47 × 10−78
           18       −0.06584614           2.70646405    2.707265           91.39◦        2.86 × 10−138
           19        −0.13577708           2.71280052    2.716196           92.87◦        2.13 × 10−79


Obstruction 5.2 (k = 18 left-half-plane zero and Stieltjes Hankel failure). At (k, m, n) =
(18, 18, 18), F18,18,18 (z) vanishes in the open left half-plane at the conjugate pair
                  z18 ≈ −1.1852306058 ± 48.7163529519 i,
                  z18                                                            |z18 |
                      ≈ −0.0658461448 ± 2.7064640529 i,                                 ≈ 2.707265,
                  18                                                              18

                                                           8


certified to residual |F18,18,18 (z18 )| < 10−100 (2.86 × 10−138 at 130-digit working precision).
Consequently:
    (i) Unshifted Hurwitz / right-half-plane stability of Fk,m,n (z) fails at k = 18.
 (ii) The Laplace transform E[e−sC18,18,18 ] = F18,18,18 (−s) vanishes in the open right half-
      plane at Re(s) = +1.1852306058 > 0, providing a direct analytic refutation of infinite
      divisibility (since every infinitely divisible nonnegative random variable has a zero-free
      Laplace transform on Re(s) ≥ 0).
                                                                                                      (1)
 (iii) Defining the cumulant Stieltjes Hankel matrices       Hr = (κi+j+1 )0≤i,j<r and Hr =
       (κi+j+2 )0≤i,j<r (where κm+1 = m! [z m ](F ′ /F ) = 0∞ tm g(t) dt), both 13 × 13 minors turn
                                                          R

       strictly negative at k = 18:
                                                                  (1)
              det H13 ≈ −4.4233 × 10−105 < 0,               det H13 ≈ −2.2272 × 10−112 < 0.

 (iv) Notwithstanding (i)–(iii), all 100 tested cumulants of F18,18,18 remain strictly positive
      (L99 · 18100 ≈ 34.436742 → 35, matching the leading pole multiplicity 2 · 18 − 1 = 35).

5.3     Complete Mechanism-Kill Matrix and Surviving Inductive Core
Beyond infinite divisibility and Hurwitz stability, we tested seven additional candidate mech-
anisms for an inductive proof of Conjectures 10 and 11. Table 4 summarizes the complete
falsification landscape.
    The survival of the bottom five rows in Table 4 sharply narrows any future all-k proof of
Conjectures 10 and 11: it cannot pass through infinite divisibility, Hurwitz stability, Hankel
PSD, Kaluza log-convexity, renewal theory, or horizontal cumulant monotonicity; instead, the
recursion naturally preserves diagonal and vertical cumulant monotonicity together with mono-
tone likelihood ratio (MLR) dominance and a quantitative coupling bound c/(2a) < 1 inside
each additive step f + g.


6      High-Precision Empirical Scaling Through k = 25
To test whether any counterexample to Conjecture 11 emerges past the k = 9 and k = 18
obstructions, we computed adaptive argument-principle winding numbers of Fk,m,n (z) around
|z| = (1 − 10−4 )R (keeping the maximal step phase increment max |∆θ| < 0.35 rad) at 70-digit
precision (k ≤ 17) and 130-digit precision (18 ≤ k ≤ 25), together with the exact first real zero
z1 > R.
    Across all 23 diagonal triples (k, k, k) (k = 3, . . . , 25), 12 off-diagonal triples up to (20, 20, 25),
and 1,100 Conjecture 10 cumulants (p ≤ 100 across 11 triples), we observed zero counterex-
amples. Table 5 shows the diagonal scaling behavior: the closest zero to the origin is always
the first positive real zero z1 , trapped tightly between the leading pole p0 = k and the second
pole p1 = k + k−2 k
                     , with the rescaled gap ck := k 2 (z1 /k − 1) decreasing monotonically from
1.5255 at k = 3 to 0.8031 at k = 25.


7      Lean 4 Formalization Architecture and Axiom Audit
All positive theorems (Theorems 2.1, 3.1, and 4.1) are formalized as four self-contained
Lean 4 files in the accompanying Lean/ directory, verified against Lean leanprover/lean4:
v4.34.1 and Mathlib commit d13f23b723b8a846827a245b89c10fc7d3f11612. Every file sets
set_optionautoImplicitfalse, imports Mathlib, compiles with exit code 0 and 0 warnings,
contains 0 occurrences of sorry, admit, axiom, native_decide, or unsafe metaprogramming, and
audits its main theorems via #print axioms. Every certified theorem depends solely on Lean’s
three standard axioms [propext,Classical.choice,Quot.sound].

                                                     9


Code Availability. All Lean 4 proofs, verification scripts, and SHA-256 checksums are pub-
licly archived at https://github.com/EmbarkBlue/math (directory wastlund-2026/).

Reproducibility. The standalone script scripts/verify_obstructions.py (Python 3.10+
and mpmath) reproduces in a few seconds: (1) the exact rational ground-truth check
F3,3,3 (1) = 87/16, (2) the exact rational mechanism kills (−8154280507/9227446944279201,
−7/16, and −3/2), (3) the k = 8 vs. k = 9 Lévy density threshold (min Re(ζ − 9) ≈ −1.031331,
e9·2.275 g(2.275) ≈ −1.050563), (4) the 130-digit k = 18 left-half-plane zero, 100/100 pos-
itive cumulants, and negative 13 × 13 cumulant Stieltjes Hankel determinants (det H13 ≈
                          (1)
−4.4233 × 10−105 , det H13 ≈ −2.2272 × 10−112 ), (5) the (5, 5, 5) degree-10 minimum root
modulus 5.21478806 > 5, and (6) the first real-zero scaling checks for k = 3, 4, 5, 10.


References
[1] D. J. Aldous, The ζ(2) limit in the random assignment problem, Random Structures &
    Algorithms 18 (2001), no. 4, 381–418.

[2] Google DeepMind, Formal Papers 2026: Lean 4 formalization of arXiv:2602.07563
    (RationalRecursion.lean and ExampleThree.lean), 2026,     https://github.com/
    google-deepmind/formal-papers-2026.

[3] S. Linusson and J. Wästlund, A proof of Parisi’s conjecture on the random assignment
    problem, Probability Theory and Related Fields 128 (2004), 419–440.

[4] The mathlib Community, The Lean Mathematical Library, Proceedings of the 9th ACM
    SIGPLAN International Conference on Certified Programs and Proofs (CPP 2020), 367–
    381.

[5] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, Auto-
    mated Deduction – CADE 28, Lecture Notes in Computer Science 12699 (2021), 625–635.

[6] C. Nair, B. Prabhakar, and M. Sharma, Proofs of the Parisi and Coppersmith–Sorkin random
    assignment conjectures, Random Structures & Algorithms 27 (2005), no. 4, 413–444.

[7] J. Wästlund, An easy proof of the ζ(2) limit in the random assignment problem, Electronic
    Communications in Probability 14 (2009), 261–269.

[8] J. Wästlund, Moment generating functions in combinatorial optimization: Bipartite match-
    ing, preprint arXiv:2602.07563 (2026).


                                             10


Table 4: GO / KILL verdict matrix for candidate all-k proof strategies for Wästlund’s Conjec-
tures 10 and 11.
     Candidate Property /            Status   Exact Evidence / First Failure Witness
     Mechanism

     Shifted Hurwitz (Re ζ ≥ R)      KILL     Fails at (9, 9, 9): min Re(ζ)/9 = 0.885408 < 1.
     Infinite divisibility           KILL     Exact diagonal threshold k ≤ 8; at (9, 9, 9),
     (g(t) ≥ 0)                               e9t g(2.275) ≈ −1.0506 < 0.
     Unshifted Hurwitz               KILL     Fails at (18, 18, 18): z/18 ≈ −0.065846 + 2.706464i,
     (Re ζ > 0)                               |F | < 10−100 .
     Stieltjes Hankel PSD of κp      KILL     Fails at (18, 18, 18): det H13 ≈ −4.4233 × 10−105 < 0.
     Row-decoupled polydisk          KILL     Fails at (5, 5, 5), ρ = 0.90; shrinks monotonically to
     stability                                ρ = 0.60 at k = 12.
     Möbius ratios Di , Ri,j &       KILL     |Di | > 1 at k = 3; arg(Diag), arg(V ) wrap 180◦ ; horiz.
     cones                                    cone > 90◦ at k = 8.
     Janson ratio Re(F/J) > 0        KILL     min Re(F/J) < 0 at k = 8, ρ = 0.95 and k = 35, ρ = 0.50.
     Horizontal cumulant             KILL     Exact Q failure at (3, 3, 3), cell (3, 3), p = 8:
     increment                                [z 7 ] dz
                                                      d                         8154280507
                                                        log(u3,3 /u3,2 ) = − 9227446944279201 ≈ −8.837 × 10−7 .
     Renewal positivity              KILL     Exact Q failure at (2, 2, 2), p = 2:
     (1 − 1/F )                               [z 2 ](1 − 1/F2,2,2 ) = −7/16 < 0.
     Kaluza log-convexity of         KILL     All ui,j and Qi are strictly log-concave (opposite of
     ui,j , Qi                                Kaluza).
     S-fraction Hankel positivity    KILL     Fails at 2 × 2 for Qk /z (k = 2), h2 /z (k = 3), and h1
                                              (k = 4).
     Step factor h1 positivity       KILL     Holds k = 2..5; fails at k = 6, cell (6, 5):
                                              h1 [15] ≈ −5.67 × 10−18 .
     Qualitative log(f + g)          KILL     Toy f = 1, g = 3z/(1 − z) gives
     lemma                                    [z 2 ] log(f + g) = −3/2 < 0; quantitative coupling c ≤ 2a
                                              is mandatory.

     Intermediate triangle            GO      0 zeros across all cells 0 ≤ j ≤ i ≤ k, k = 3..15, ρ ≤ 0.999.
     ui,j ̸= 0
     Intermediate cumulants           GO      0 negative entries across all cells ui,j , k = 2..18, p ≤ 80.
     Li,j [p] ≥ 0
     Diagonal & vertical              GO      Li,j ≥ Li−1,j−1 (telescopes log F ) and Li,j ≥ Li−1,j : 0
     increments                               violations, k = 2..18, p ≤ 80.
     Pre-pole sums                    GO      log Ai,j and log(Ai,j + Bi,j ) have 0 negative cumulants
     Ai,j , Ai,j + Bi,j                       (k = 3..10).
     Step factor h2 , diag. factor    GO      h2 , log(1 + c2 h2 ), Qi , log(1 + Qi ) ≥ 0, r1 = ui,j /ui,j−1 and
     Qi , MLR                                 r2 = B/A monotone, L(ui,j−1 ) ≥ L(A): 0 violations
                                              through k = 18, p ≤ 60; quantitative coupling
                                              c/(2a) ∈ [0.5625, 0.6233] for k = 2..4.


                                                      11


Table 5: High-precision diagonal winding numbers (wind = 0 on |z| = (1 − 10−4 )k in every row)
and first real-zero scaling for k = 3, . . . , 25. Here p0 = k and p1 = k + k/(k − 2) are the two
smallest poles.
             k   Working dps   Winding        First real zero z1   Ratio z1 /k   k 2 (z1 /k − 1)
             3            70            0           3.50850148     1.16950049           1.5255
             4            70            0           4.30122871     1.07530718           1.2049
             5            70            0           5.21478806     1.04295761           1.0739
             6            70            0           6.16706559     1.02784427           1.0024
             7            70            0           7.13674729     1.01953533           0.9572
             8            70            0           8.11576339     1.01447042           0.9261
             9            70            0           9.10037198     1.01115244           0.9033
            10            70            0          10.08859769     1.00885977           0.8860
            12            70            0          12.07176714     1.00598060           0.8612
            15            70            0          15.05585683     1.00372379           0.8379
            18           130            0          18.04572273     1.00254015           0.8230
            20           130            0          20.04078963     1.00203948           0.8158
            22           130            0          22.03681755     1.00167352           0.8100
            24           130            0          24.03355054     1.00139794           0.8052
            25           130            0          25.03212525     1.00128501           0.8031


Table 6: Complete Lean 4 formalization inventory, byte-exact SHA-256 prefixes (full digests in
SHA256SUMS.txt), and kernel axiom audit.
  File (Lean/...)               Lines         Bytes    SHA-256        Certified Main Theorems
                                                       (12)           (Standard Axioms Only)

  arxiv_2602_07563_k4_           620         59,013    345c86465b81 mgfEval_three_three_three_
  zero_free.lean                                                    eq, mgfEval_four_eq,
                                                                    P4_eval_symm,
                                                                    P4_eval_ne_zero_all,
                                                                    isZeroFreeOnMainDisk_four
  wastlund_all_k_zero_          1,491        87,573    766c6fff528e mgfEval_three_three_three_
  free.lean                                                         eq,
                                                                    isZeroFreeOnMainDisk_one,
                                                                    mgfEval_ofReal_ne_zero_all_
                                                                    k, norm_mgfEval_sub_one_le_
                                                                    all_k, harmShift_div_sum_eq_
                                                                    sum_inv_sq,
                                                                    isZeroFreeOnScaledDisk_all_
                                                                    k
  wastlund_k5_diag_zero_         392         33,845    e9d0129ad04f mgfEval_five_five_five_eq,
  free.lean                                                         P555_ne_zero_closed_disk,
                                                                    isZeroFreeOnMainDisk_five_
                                                                    five_five
  wastlund_k5_full_zero_        3,043       514,129    60d26e2b1f48 mgfEval_three_three_three_
  free.lean                                                         eq, mgfEval_five_eq,
                                                                    P5_eval_symm,
                                                                    P5_eval_ne_zero_all,
                                                                    isZeroFreeOnMainDisk_five
  Total                        5,546        694,560    —              0 warnings, 0 sorry,
                                                                      [propext,Classical.choice,
                                                                      Quot.sound]


                                                      12
