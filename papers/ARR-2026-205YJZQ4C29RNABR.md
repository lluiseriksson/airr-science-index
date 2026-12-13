# All-Dimension F_5 Subspace-Hitting Exactness, Pure-Cubic psi_theta(k) Stability, and Universal Thresholds 21/(40 q^2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/](https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/ARR-2026-205YJZQ4C29RNABR-v1.pdf](https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/ARR-2026-205YJZQ4C29RNABR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-205YJZQ4C29RNABR` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, F5 exactness, pure-cubic psi_theta stability, collinear S3-triad stability, unique r-star center, two-dimensional fiber-profile duality, AG(3, 4) hyperplane spectrum, Bernstein-Secant dual certificates, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.33/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026205yjzq4c29rnabr.v1](https://n2t.net/ark:/77985/a1arr2026205yjzq4c29rnabr.v1)

## How to Cite

> Lluis Eriksson (2026). All-Dimension F_5 Subspace-Hitting Exactness, Pure-Cubic psi_theta(k) Stability, and Universal Thresholds 21/(40 q^2). AIRR.SCIENCE, ARR-2026-205YJZQ4C29RNABR (v1). https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/

```bibtex
@article{arr_2026_205yjzq4c29rnabr,
  author  = {Lluis Eriksson},
  title   = {{All-Dimension F_5 Subspace-Hitting Exactness, Pure-Cubic psi_theta(k) Stability, and Universal Thresholds 21/(40 q^2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-205YJZQ4C29RNABR (v1)},
  url     = {https://airr.science/papers/ARR-2026-205YJZQ4C29RNABR/},
}
```

## Abstract

For a prime power q >= 3 and dimension d >= 2, let lambda*_q(d, 1) denote the asymptotic maximum probability that a uniformly random affine d-flat meets a subset A <= F_q^n in exactly one point, with subspace benchmark c_q(d, 0) = prod_{j=1}^d (1 - q^{-j}). Prior extremal work resolved exactness lambda*_q(d, 1) = c_q(d, 0) for all q >= 7, d >= 2 and for (q, d) = (5, 2) (96/125), leaving open (3,2), (3,d>=3), (4,2), (4,d>=3), and (5,d>=3). Here we completely resolve exactness over F_5 across every affine dimension: lambda*_5(d, 1) = c_5(d, 0) for all d >= 2 (non-full-line sets <= 7618/10000 < 11904/15625 = c_5(3,0) at d=3 and <= 76029/100000 < 7603/10000 < c_5(inf,0) for all d >= 4), so exactness lambda*_q(d, 1) = c_q(d, 0) now holds for all q >= 5, d >= 2. Simultaneously we push every remaining open regime in F_3 and F_4 past the 1/(2 q^2) barrier: lambda*_3(2,1) <= 287/480 (92.8% closed), sup_{d>=3} lambda*_3(d,1) <= 73/120 (60.8% closed), lambda*_4(2,1) <= 1831/2560 (74.2% closed), and sup_{d>=3} lambda*_4(d,1) <= 569/800 (67.0% closed), yielding universal thresholds lambda*_q(d,1) <= (q-1)/q - 21/(40 q^2) (all q >= 3, d >= 2), 89/(160 q^2) (q >= 4, d >= 2), and 31/(50 q^2) (q >= 4, d >= 3). The proof combines an unconditionally sound Pure-Cubic psi_theta(k) Bernstein envelope (61 intervals across 8 exact- and higher-dimension branches) with Cauchy-Schwarz/t-cut JBS bounds, Cantelli variance drops, and Z-rescaled Subcase 2b closure; an 8-corner collinear S_3-triad stability theorem on F_5^n (eta_0 = 3347/10000); and exact AG(3,4)/AG(4,4)/AG(5,4) and all-dimension AG(r,5) (k=9,10) bounds via a Simplex-Vertex 1-Hit Bound and Unique r-Star Center criterion, with all certificates printed in Appendix A and verified by dual AST-audited zero-float Python suites and Init-only Lean 4.31.0.

## Full Text

AIRR.SCIENCE · ARR-2026-205YJZQ4C29RNABR v1 [Combinatorics] 8 Dec 2026


                                                                              All-Dimension F5 Subspace-Hitting Exactness,
                                                                                                                                21
                                                                         Pure-Cubic ψθ (k) Stability, and Universal Thresholds 40q 2


                                                                                                                              Lluis Eriksson
                                                                                                          Independent Researcher, Östersund, Sweden
                                                                                                editor@airr.science — Record ARR-2026-205YJZQ4C29RNABR

                                                                                                                           December 8, 2026


                                                                                                                         Abstract
                                                                                   For a prime power q ≥ 3 and dimension d ≥ 2, let
                                                                                                                                                                        d
                                                                                                                                                                        Y
                                                                                         λ∗q (d, 1) := lim sup maxn PF ∈Aff d (Fnq ) |F ∩ A| = 1                              (1 − q −j ).
                                                                                                                                                
                                                                                                                                                     and cq (d, 0) :=
                                                                                                        n→∞ A⊆Fq
                                                                                                                                                                        j=1

                                                                               Prior extremal work [4, 5, 6, 7, 8] established exactness λ∗q (d, 1) = cq (d, 0) for all q ≥ 7, d ≥ 2 and
                                                                                                      96
                                                                               for (q, d) = (5, 2) ( 125 ), leaving open (3, 2), (3, d ≥ 3), (4, 2), (4, d ≥ 3), and (5, d ≥ 3). In this
                                                                               paper we completely resolve exactness over F5 across every affine dimension:
                                                                                                                 λ∗5 (d, 1) = c5 (d, 0)       for every d ≥ 2,
                                                                               so exactness λ∗q (d, 1) = cq (d, 0) now holds unconditionally for all q ≥ 5, d ≥ 2. We simultaneously
                                                                               push every remaining open regime in F3 and F4 past the universal 2q12 barrier: λ∗3 (2, 1) ≤ 287       480 (92.8%
                                                                                                99                    ∗             73    21              ∗           1831
                                                                               gap closure, 160q   2 drop),   sup    λ
                                                                                                                  d≥3 3 (d, 1) ≤        (
                                                                                                                                   120 40q 2   drop),   λ 4 (2, 1) ≤  2560 (74.2%  gap  closure,
                                                                                 89                          ∗         569    31                                           ∗        q−1      21
                                                                                160q 2 drop), and supd≥3 λ4 (d, 1) ≤ 800 ( 50q 2 drop). As universal corollaries, λq (d, 1) ≤ q − 40q 2
                                                                               for all q ≥ 3, d ≥ 2 (surpassing 2q12 universally), improving to 160q         89                          31
                                                                                                                                                                2 for q ≥ 4, d ≥ 2 and 50q 2 for

                                                                               q ≥ 4, d ≥ 3.
                                                                                    Our proofs combine three structural advances: (i) an unconditionally sound Pure-Cubic ψθ (k)
                                                                               dual envelope over all fiber weights k ≥ 0, coupled with a formally verified Cauchy–Schwarz
                                                                               and t-cut second-moment hyperplane bound pJBS           1   (q, k, d0 ), Cantelli variance tail dropcant (q, k),
                                                                               exact line-multiplicity cap Lmax (q, k), and zero-gap Z-rescaled Subcase 2b closure across all 8
                                                                               exact-dimension vs. higher-dimension branches (61 Bernstein-Secant intervals total); (ii) an 8-corner
                                                                                                                                 3347
                                                                               collinear S3 -triad stability theorem (η0 = 10000       on Fn5 , η̃0 = 58 η0 < 92 ) and sub-rank union-bound
                                                                                                          q c −1
                                                                               control (P[F ∩ V = ∅] ≤ qd+1 ) for Quotient-Projection L1 Stability; and (iii) complete orbit-reduced
                                                                               hyperplane spectra in AG(3, 4) (k = 4 . . . 14) and all-dimension k = 9, 10 bounds in AG(r, 5)
                                                                               (r = 2 . . . ∞) via an elementary Simplex-Vertex 1-Hit Bound and Unique r-Star Center criterion.
                                                                               All rational certificates, stability branches, high-dimension analytic cuts, 54 zero-slack partition
                                                                               duals, 23 2D fiber duals, and 61 cubic Bernstein intervals are independently verified by dual
                                                                               AST-audited zero-float Python suites and a zero-dependency Lean 4.31.0 formalization.


                                                                         1    Introduction and Main Results
                                                                         Understanding the maximum density of affine d-flats F ∈ Aff d (Fnq ) intersecting a subset A ⊆ Fnq in
                                                                         exactly one point lies at the intersection of additive combinatorics, extremal incidence geometry, and
                                                                         high-dimensional coding theory [1, 2, 3, 9, 10, 11]. For nonempty A ⊆ Fnq , write λ∗q (n, d, 1, A) :=
                                                                         PF ∈Aff d (Fnq ) (|F ∩ A| = 1) for its finite-n d-flat 1-hitting density. For any codimension-d affine subspace
                                                                         V = x0 + W ⊆ Fnq , a uniform d-flat F = y0 + U hits V in one point precisely when U ∩ W = {0},
                                                                         giving the exact finite-n subspace density
                                                                                                        d−1                      d
                                                                                                                              Y 1 − q −i                                d
                                                                                                        Y     q n − q n−d+j                               Y
                                                                                         p1 (n, d) :=                       =              ≥ cq (d, 0) :=   (1 − q −j ),
                                                                                                                 qn − qj       1 − q i−1−n
                                                                                                        j=0                     i=1                                 j=1


                                                                                                                                          1


whereas the elementary density bound gives λ∗q (d, 1) ≤ q−1           q   (trivial if |A| is near 1q q n ). Recent
work via Quotient-Projection L1 Stability, 2D fiber-profile duality, and polynomial Bernstein–Secant
certificates [4, 5, 6, 7, 8] resolved exactness λ∗q (d, 1) = cq (d, 0) for all q ≥ 7, d ≥ 2 and for (q, d) = (5, 2)
  96
( 125 ), while narrowing the universal lower bound on the normalized drop q 2 ( q−1                 ∗           11
                                                                                             q − λq (d, 1)) to 36 .
Five open regimes persisted: (3, 2), (3, d ≥ 3), (4, 2), (4, d ≥ 3), and (5, d ≥ 3), where F5 stalled at
 267                            11904
 350 ≈ 0.76286 > c5 (3, 0) = 15625 = 0.761856.
     In this work we complete the resolution of F5 in every dimension d ≥ 2 and shatter the 2q12 universal
barrier across every prime power q ≥ 3 and dimension d ≥ 2.

Theorem 1.1 (Main Bounds and All-Dimension F5 Exactness). Let q ≥ 3 be a prime power and
d ≥ 2 an integer. Then:
                                                            3347
 (1) Complete F5 Exactness (∀d ≥ 2): For η0 = 10000              and any sequence of subsets An ⊆ Fn5
     satisfying the non-full-line density condition µline (An ) < (1 − η0 )αn2 , we have
                                                                  7618    11904
                                   lim sup λ∗5 (n, 3, 1, An ) ≤         <       = c5 (3, 0),
                                    n→∞                           10000   15625
     and uniformly across all d ≥ 4,
                                                        76029    7603
                         lim sup λ∗5 (n, d, 1, An ) ≤          <       < c5 (∞, 0) ≤ c5 (d, 0).
                             n→∞                        100000   10000

     Combining with Theorem 2.2 (where µline (A) ≥ (1 − η0 )α2 forces λ∗5 (n, d, 1, A) ≤ p1 (n, d) with
     zero 5−n error) and known exactness at (5, 2) [6], it follows unconditionally that

                                               λ∗5 (d, 1) = c5 (d, 0)     ∀ d ≥ 2.

      In particular, at d = 3, λ∗5 (3, 1) = 11904                                        4   11904     596
                                            15625 , corresponding to normalized drop 25( 5 − 15625 ) = 625 =
      0.95360.

 (2) Sharpened F3 and F4 Regimes:
                          287   2   11                             99
              λ∗3 (2, 1) ≤    = −      ,              q 2 · drop =                                     16
                                                                       = 0.61875 (92.8% to c3 (2, 0) = 27 ),
                          480   3 160                              160
                          73    2    7                             21
         sup λ∗3 (d, 1) ≤     = −      ,              q 2 · drop =    = 0.52500 (60.8% to c3 (3, 0) = 416
                                                                                                      729 ),
         d≥3              120   3 120                              40
                          1831    3   89                           89
             λ∗4 (2, 1) ≤      = −       ,            q 2 · drop =                                     45
                                                                       = 0.55625 (74.2% to c4 (2, 0) = 64 ),
                          2560    4 2560                           160
                          569   3   31                             31
         sup λ∗4 (d, 1) ≤     = −      ,              q 2 · drop =    = 0.62000 (67.0% to c4 (3, 0) = 2835
                                                                                                      4096 ).
         d≥3              800   4 800                              50

Corollary 1.2 (Universal Normalized Drop Thresholds). For every prime power q ≥ 3 and every
affine dimension d ≥ 2:
                    q−1    21
 (a) λ∗q (d, 1) ≤       −       for all q ≥ 3, d ≥ 2 (strictly surpassing 2q12 universally);
                     q    40q 2
                    q−1    89
 (b) λ∗q (d, 1) ≤       −        for all q ≥ 4, d ≥ 2;
                     q    160q 2
                    q−1    31
 (c) λ∗q (d, 1) ≤       −       for all q ≥ 4, d ≥ 3;
                     q    50q 2
 (d) λ∗q (d, 1) = cq (d, 0) for all q ≥ 5, d ≥ 2.


                                                             2


Table 1: Progress across the five remaining open regimes from prior bounds [7, 8] to this work (cq (d0 , 0)
closure).

        Regime                 Prior [7] Prior [8] This work λ∗                                                                                                     Exact Drop                                                         q 2 · Drop                                           Target / Status
                                     13                         89                       287                                                             11                                                                           99                                                  16
        (3, 2)                       21                         144                      480                                                             160
                                                                                                                                                              = 0.06875                                                              160
                                                                                                                                                                                                                                         = 0.61875                                        27
                                                                                                                                                                                                                                                                                              (92.8%)
                                    229                         179                       73                                                              7                                                                           21                                                  416
        (3, d ≥ 3)                  360                         288                      120                                                             120
                                                                                                                                                              ≈ 0.05833                                                               40
                                                                                                                                                                                                                                         = 0.52500                                        729
                                                                                                                                                                                                                                                                                               (60.8%)
                                    563                         421                     1831                                                             89                                                                           89                                                  45
        (4, 2)                      768                         576                     2560                                                            2560
                                                                                                                                                              ≈ 0.03477                                                              160
                                                                                                                                                                                                                                         = 0.55625                                        64
                                                                                                                                                                                                                                                                                              (74.2%)
                                    303                         325                      569                                                             31                                                                           31                                                 2835
        (4, d ≥ 3)                  416                         448                      800                                                             800
                                                                                                                                                              = 0.03875                                                               50
                                                                                                                                                                                                                                         = 0.62000                                       4096
                                                                                                                                                                                                                                                                                                (67.0%)
                                    769                         267                                                                                           596                                                                                                                                    76029
        (5, d ≥ 3)                  1000                        350
                                                                                      c5 (d, 0)                                                      Exact ( 625q 2 at d = 3)                                                       0.95360 (d = 3)                                    EXACT (≤ 100000     )


                       (a) Gap Closure & Exact 5 Resolution                                                                            (b) Normalized Drops & Universal Floors                                                                                                 (c) Exact AG(3; 4) Cliff Closing (4; 2)
                                                                                                                                                5non-line cut: 0:99275                           C57 Univ. d ¸ 2: 11=36 ¼ 0:306
                                                                 100% (EXACT)                                            1.75                   Univ. q ¸ 3; d ¸ 2: 21=40 = 0:525                 d = 2 (Cycle 58)
    (5; d ¸ 3)                                                  97.4%                                                                           Univ. q ¸ 4; d ¸ 2: 89=160 ¼ 0:556                d ¸ 3 (Cycle 58 / Exact)                                    0.6
                                                       81.3%
                                                                                        Normalized Drop q 2 ( q ¡q 1 ¡ ¸q¤ (d; 1))

                                                                                                                                                Univ. q ¸ 4; d ¸ 3: 31=50 = 0:620
                                                                                                                         1.50


                                                                                                                                                                                                                                        Shortfall Lower Bound 34 ¡ p1
                                               67.0%
                                 42.4%                                                                                                                                                                                                                        0.5


                                                                                                                                                                            0.954 (exact)
    (4; d ¸ 3)
                               37.4%                                                                                     1.25


                                                                                                                                                                                                                            0.986
                                                                                                                                                                                                              0.983
                                                                                                                                                                                                 0.977
                                                  74.2%                Cycle 56                                                                                                                                                                               0.4
                                                                                                                         1.00


                                                                                                                                                                                                                         0.889
                                                                                                                                                                                                          0.875
                                                                       Cycle 57


                                                                                                                                                                                             0.857
        (4; 2)                  40.7%

                                                                                                                                                                    0.800
                              36.1%                                    Cycle 58
                                                                                                                         0.75
                                                                                                                                                       0.620
                                                                                                                                        0.619


                                            60.8%                                                                                                                                                                                                             0.3
                                                                                                                                                     0.556
                                                                                                                                     0.525


    (3; d ¸ 3)                      47.0%
                            31.8%                                                                                        0.50
                                                                                                                                                                                                                                                                                                   Cycle 57 (2D Fiber Dual K = 9: : 14)
                                                           92.8%                                                                                                                                                                                              0.2                                  Cycle 58 Exact AG(3; 4) Free
        (3; 2)                                 65.6%                                                                     0.25                                                                                                                                                                      Cycle 58 Exact AG(3; 4) Has-Line
                                              64.3%                                                                                                                                                                                                                                                Exact Spectrum Gain (k = 9: : 14)
                                                                                                                         0.00                                                                                                                                 0.1
                 0     20     40         60         80         100    120       140                                                     3                 4                 5                    7            8              9                                          4   5      6    7     8    9    10 11 12 13 14
                            Gap Closed Toward cq (d0 ; 0) (%)                                                                                                          Field Size q                                                                                                 Projection Weight k in AG(3; 4)


Figure 1: Main Resolution. (a) Asymptotic gap closure across the five open regimes, reaching
                                      7618                 76029    7603
100% exactness for F5 (d ≥ 3) via 10000    < c5 (3, 0) and 100000 < 10000  < c5 (∞, 0), and 92.8% for (3, 2).
                       2 q−1        ∗                                     21 89 31
(b) Normalized drops q ( q − λq (d, 1)) and our universal floors ( 40 , 160 , 50 ). (c) Exact AG(3, 4)
                                                                                                     1831
hyperplane spectra (k = 4 . . . 14) dominating the prior 2D fiber duals [8] and driving (4, 2) to 2560    .


2            Quotient-Projection L1 Stability and the 8-Corner S3 -Triad Theo-
             rem
2.1                  Full-Line Density, F∗q -Averaged Overlap, Coset Energy, and Bilinear Basin
For nonempty A ⊆ Fnq of density α := |A|/q n , define the full-line density

                                                                                                                                                     {L ∈ Aff 1 (Fnq ) : L ⊆ A}
                                                                                  µline (A) :=
                                                                                                                                                           |Aff 1 (Fnq )|

and the bad ordered-pair set B := {(x, y) ∈ A2 : x ̸= y, L(x, y) ̸⊆ A}, where L(x, y) is the unique
affine line through x and y. Each full line L ⊆ A contains q(q − 1) ordered distinct pairs in A2 \ B,
and there are q n−1 (q n − 1)/(q − 1) affine lines in Fnq . Whenever µline (A) ≥ (1 − η0 )α2 , since |A| ≤ q n ,
we have

|A2 \ B| = |A| + µline (A) q n (q n − 1) = µline (A) q 2n + |A| − µline (A) q n ≥ µline (A) q 2n ≥ (1 − η0 )|A|2 ,
                                                                               

whence |B| ≤ η0 |A|2 .
   For v ∈ Fnq , define G(v) := {x ∈ A : x + v ∈ A}, ptr (v) := |G(v)|/|A|, and the F∗q -averaged
translation overlap
                                                1 X
                                   p̄tr (v) :=       ptr (tv).
                                               q−1 ∗                                                                                                                                        t∈Fq

Notice that p̄tr (λv) = p̄tr (v) holds identically for every λ ∈ F∗q , which enforces Fq -scalar invariance
automatically (in particular resolving F4 closure under ω ∈ F∗4 ). To bound p̄tr (v)(1 − p̄tr (v)) self-
containedly, partition Fnq into affine lines (columns) Cc̄ parallel to Fq v with occupancies ac̄ :=

                                                                                                                                                                       3


                                                           P                                       P
|A ∩ Cc̄ | ∈ {0, . . . , q}. Then G(v) := |A|p̄tr (v) = c̄ ḡ(ac̄ ) and H(v) := |A|(1 − p̄tr (v)) = c̄ h̄(ac̄ )
with ḡ(a) := a(a−1)                  a(q−a)
                 q−1 and h̄(a) := q−1 . Because every unordered pair of distinct columns lies in a
unique affine 2-plane Π ∥ Fq v, the unordered bad-pair count splits identically as
                                                
                                   |B| X ac̄                   X
                                        =            1ac̄ <q +      Bcross (Π),
                                    2       c̄
                                                2
                                                               Π∥Fq v

                         S 2 −S
where Bcross (Π) = 1 2 2 − 2q F (Π) counts non-vertical bad pairs in Π (S1 =
                                                                                             P            P 2
                                                                                                ai , S2 =     ai ,
                                                                    a
F (Π) full non-vertical       lines in A ∩ Π). Comparing 2 1a<q ≥ ᾱq ḡ(a)h̄(a) on each column and
Bcross (Π) ≥ ᾱq i̸=j ḡ(ai )h̄(aj ) across all sorted column profiles of F2q (for q = 3, ᾱ3 = 12 holds directly
                   P

by elementary pair counting on F23 ; for q = 4, checking all 84 = 70 profiles gives sharp ᾱ4 = 16             9
                                                                             

attained at (2, 2, 2, 4); for q = 5, checking all 10                                               4
                                                             
                                                            5 = 252 profiles gives sharp ᾱ5 = 5 attained at
                                 |B|
(1, 1, 1, 1, 5) [4, 5]) yields 2 ≥ ᾱq G(v)H(v). Setting C̄q := 2ᾱ1 q ∈ {1, 89 , 85 } for q = 3, 4, 5, every
v ∈ Fnq \ {0} obeys
                                                             |B|
                                    p̄tr (v) 1 − p̄tr (v) ≤           ≤ C̄q η0 =: η̃0 .
                                                            2ᾱq |A|2
                                                         √
Whenever η̃0 < 29 , set ∆ := 1−4η̃0 > 0 and r± := 1±2 ∆ , so every v ∈ Fnq satisfies p̄tr (v) ∈ [0, r− ]∪[r+ , 1]
                √         √
and 2r+ −1 = ∆ > 1−2 ∆ = r− . Since ptr (u+w) ≥ |G(−u)∩G(w)|/|A| ≥ ptr (u)+ptr (w)−1, averaging
over F∗q gives p̄tr (u+w) ≥ p̄tr (u)+ p̄tr (w)−1 ≥ 2r+ −1 > r− for all u, w ∈ W := {v ∈ Fnq : p̄tr (v) ≥ r+ };
together with p̄tr (λv) = p̄tr (v), W is an exact Fq -linear subspace of codimension c := n − dim(W ).
Lemma 2.1 (Coset Energy and 3-Bucket Balance). Assume η̃0 := C̄q η0 < 29 for q ∈ {3, 4, 5}, and
enumerate the nonempty cosets of W in decreasing         density order as ρ1 ≥ ρ2 ≥ · · · ≥ ρm > 0 where
ρi := |A ∩ Ci |/|W | ∈ (0, 1], M := |A|/|W | = m
                                              P
                                                i=1 i V := C1 , and off-coset fraction s := 1 − ρ1 /M .
                                                     ρ  ,
Then:
                                              (1−η0 )2 −r−
 (i) ρ1 ≥ r+ , and m        2      2
                   P
                      i=1 ρi ≥ σM with σ :=      1−r−       (whence M ≤ 1/σ < Mmax ).

(ii) For q = 3, every i ≥ 2 satisfies ρi ≤ (r− M )/ρ1 (equivalently ρ1 ρi ≤ r− M ).
                                                                                 2q
(iii) The 3-bucket balance quadratic qα s2 − 2s + η0 ≥ 0 holds with qα := q−1        ∈ {3, 83 , 52 }.
                          P             P                  1 Pm                 2
                                                                                          Pm ρ i
 Proof. For (i), since v∈W p̄tr (v) =      v∈W ptr (v) = |A|       i=1 |A ∩ Ci | = |W |        i=1 M ρi ≤ |W |ρ1
 while the left-hand side is ≥ |W |r+ , we obtain ρ1 ≥ r+ . Next, for each (a, b) ∈ A2 \ B, define
 z := λ1 a + λ2 b ∈ A with (λ1 , λ2 ) = (2−1 , 2−1 ) (q = 3), (ω, ω 2 ) (q = 4), or (−1, 2) (q = 5). Let
 m(z) := #{(a, b) ∈ A2 \ B : λ1 a + λ2 b = z}. Because λ1 a1 + λ2 b1 = λ1 a2 + λ2 b2 rearranges to
 a1 − a2 = t0 (b2 − b1 ) with t0 = λ−1
                                     1 λ2 ∈ {1, ω, 3} (note ptr (−v) = ptr (v) and ptr (3v) = ptr (2v) in
 F5 ), setting v := b2 − b1 uniquely determines (a1 , a2 , b1 , b2 ) from (v, b1 , a2 ) ∈ Fnq × G(v) × G(t0 v).
 Cauchy–Schwarz over |A| targets gives
                         1 X      2 X                 X                               X
      (1 − η0 )2 |A|3 ≤        m(z) ≤        m(z)2 ≤        |G(v)| |G(t0 v)| = |A|2           ptr (v) ptr (t0 v).
                        |A|                               n                                n
                            z∈A             z∈A             v∈Fq                        v∈Fq

On each F∗q -orbit, elementary inequalities   (x2 = x2 for q = 3; xy + yz + zx ≤ 31 (x + y + z)2 for q = 4;
4xy ≤ (x + y)2 for q = 5) give v∈Fnq p̄tr (v)2 ≥ (1 − η0 )2 |A|. Splitting v ∈ W (where p̄tr (v)2 ≤ p̄tr (v))
                                  P

       / W (where p̄tr (v)2 ≤ r− p̄tr (v)) alongside v∈Fnq p̄tr (v) = |A| yields (1 − η0 )2 ≤ M12 m       2
                                                     P                                            P
and v ∈                                                                                              i=1 ρi +
r− 1 − M12 m         2                           m    2       2                          2      m
             P                                P                                              P
                i=1 ρi , which rearranges to     i=1 ρi ≥ σM . Since ρi ∈ (0, 1], σM ≤          i=1 ρi = M ,
giving M ≤ 1/σ < Mmax .
    Part (ii) sums ptr (xi − x1 + w) ≤ r− over w ∈ W for Ci =       ̸ C1 . For (iii), partition A2 \ B into
        2             2  2      2     2  2
(A ∩ V ) (≤ (1 − s) |A| ), U (≤ s |A| , U := A \ V ), and cross pairs between A ∩ V and U . Every full
line L ⊆ A contributing cross pairs projects to a line in Fnq /W through π(V ) meeting q − 1 exterior
cosets of U -sizes u1 ≤ · · · ≤ uq−1 summing to UL ; picking points in the smallest two cosets bounds full
                                                             U2
lines over that projected line by u1 u2 ≤ ( u1 +u2 2                             2    2
                                               2 ) ≤ (q−1)2 , contributing ≤ q−1 UL ordered cross pairs.
                                                        L

                                                           q+1 2
Summing L UL = s|A| gives (1 − η0 )|A|2 ≤ (1 − s)2 + q−1        s |A|2 , i.e., qα s2 − 2s + η0 ≥ 0.
           P                                                      


                                                        4


Theorem 2.2 (Quotient-Projection L1 Stability across Fn3 , Fn4 , Fn5 , Zero q −n Error). Fix q ∈ {3, 4, 5}
                                                                                       5601 6885 7603
and n ≥ d ≥ d0 (d0 = 2 or d0 = 3). Let clb = cq (d0Q   , 0) if d0 = 2, and let clb ∈ { 10000 , 10000 , 10000 } <
                                                          ∞         −j             1
cq (∞, 0) (certified in Lean 4 via N = 12 Euler tails j=13 (1 − q ) ≥ 1 − (q−1)q12 ) if d0 = 3. Suppose
A ⊆ Fnq is nonempty with λ∗q (n, d, 1, A) ≥ p1 (n, d) > clb and µline (A) ≥ (1 − η0 )α2 , where:

   q = 3 (d = 2 or d ≥ 3): η0 = 1079             2                   21 7                  3 7
                                 5000 (η̃0 = η0 < 9 ), (a0 , aq ) = ( 40 , 8 ) (d = 2) or ( 5 , 8 ) (d ≥ 3);
   q = 4 (d = 2 or d ≥ 3): η0 = 10000
                                  2499
                                       (η̃0 = 89 η0 < 29 ), (a0 , aq ) = ( 52 , 17
                                                                                20 );
   q = 5 (d ≥ 3): η0 = 10000
                        3347
                              (η̃0 = 58 η0 < 29 ), (a0 , aq ) = ( 20
                                                                  17 31
                                                                     , 40 ).

Then W is an exact codimension-d subspace, its dominant coset V lies in the Quotient-Projection L1
basin, and A = V (hence λ∗q (n, d, 1, A) = p1 (n, d)).

Proof. We audit every possible codimension c := n−dim(W ) of the Fq -subspace W (Table 2, formalized
in Lean 4 Stability.lean):

 (i) Case c = 0 (W = Fnq ): |A| ≥ r+ q n (if M = 1, A = Fnq gives 0 < clb ). On a uniform d-flat
     F , |F ∩ A| has mean ρ1 q d ≥ r+ q d0 > 1 and variance ≤ ρ1 (1 − ρ1 )q d ≤ q d , so Chebyshev gives
                             d0
     P(|F ∩ A| = 1) ≤ (qd0 qr −1)2 < clb for every d ≥ d0 .
                              +


(ii) Case 1 ≤ c < d (Sub-rank degeneracy): Let π : Fnq ↠ Fcq be projection modulo W . A uniform
     d-flat F = y0 + U misses V = x0 + W iff π(x0 ) − π(y0 ) ∈   / π(U ), which requires π(U ) ⊊ Fcq , i.e.,
                                                      c −1
     π(U ) ⊆ H for some linear hyperplane H ≤ Fcq ( qq−1                       / π(x0 ) + H ( q−1
                                                           choices) and π(y0 ) ∈               q fraction).
                               −1  c
     Union-bounding over all qq−1 hyperplanes yields, with zero q −n error for every n ≥ d > c ≥ 1,

                                              d−1
                                                                                        ( q−1
                          q c − 1 q − 1 Y q n−1 − q j   qc − 1                             q3
                                                                                                 ,   d = d0 = 2,
           P[F ∩ V = ∅] ≤        ·                    ≤        ≤ mc<d :=
                          q−1       q       qn − qj      q d+1                            1
                                                                                          q2
                                                                                             ,       d ≥ 3.
                                              j=0

     When F ∩ V ̸= ∅, since dim(U ∩ W ) ≥ d − c ≥ 1, choosing a uniform affine line L ⊆ F ∩ V
     yields a uniform affine line in V . Whenever |F ∩ A| = 1, we have |L ∩ A| ≤ |F ∩ A| = 1, so
     |L ∩ (V \ A)| ≥ q − 1; averaging over L gives P(|F ∩ A| = 1 | F ∩ V ̸= ∅) ≤ q(1−ρq−1
                                                                                          1)    q
                                                                                             ≤ q−1 r− .
                                     ∗                                  q
     Combining both events yields λq (n, d, 1, A) ≤ mc<d + (1 − mc<d ) q−1 r− < clb .
                                                                                                       M
(iii) Case c ≥ d + 2: A uniform d-flat F ∈ Aff d (Fnq ) meets A with expectation E[|F ∩ A|] = q d α = qc−d .
                                                                                                   1
      Since c ≥ d + 2 and M ≤ 1/σ, Markov’s inequality yields P(|F ∩ A| = 1) ≤ E[|F ∩ A|] ≤ q2 σ < clb .

(iv) Case c = d: By Lemma 2.1(iii), qα s2 − 2s + η0 ≥ 0, so choosing rational roots slo < shi inside
     the negative region (qα s2 − 2s + η0 < 0) forces either s ≤ slo or s ≥ shi . On the upper branch
                               ρ1                                  r+
     s ≥ shi , we have M = 1−s    ∈ [µmin , Mmax ] with µmin := 1−s  hi
                                                                        < Mmax . For q ∈ {4, 5}, partitioning
     [µmin , Mmax ] into 40 subintervals [uA , uB ] and combining Cantelli’s transverse bound ΥmaxΥ     max
                                                                                                       +(uA −1)2
     (Υmax := maxM ∈[uA ,uB ] (M − σM 2 )) with the non-transverse bound min(1, r− uB ) via Ptr ∈ [clb , 1]
     keeps   every interval strictly below clb . For q = 3, using Lemma 2.1(ii) and Schur-convexity of
            ρ2i (stepped sum sq), adaptive dyadic box exhaustion empties [µmin , Mmax ] × [r+ , 1] against
     P
     Pi≥2
        ρ2i ≥ σMA2 . On the remaining lower branch s ≤ slo , set u := 1 − ρ1 ≤ 1 − r+ =: umax and
                           s       slo
     v := M − ρ1 = ρ1 1−s      ≤ 1−s  lo
                                         =: vmax , and let Ptr := p1 (n, d) ∈ [clb , 1] denote the probability
     that a uniform d-flat F is transverse to W (with benchmark phi       tr := cq (d0 , 0)). Conditioned on F
     being transverse to W , F meets the dominant coset V in a single uniform point; define the miss
     indicator U := 1F ∩V ∈A/ ∈ {0, 1} (so Etrans [U ] = u) and the exterior count Z := |F ∩ (A \ V )| ∈ Z≥0
     (so Etrans [Z] = v, and since distinct exterior cosets hit F independently with probability 1/q d ,
     Etrans [Z(Z − 1)] ≤ v 2 ). Then |F ∩ A| = 1 occurs iff (U, Z) ∈ {(0, 0), (1, 1)}. Applying the Lean-
     verified pointwise inequality 1(U,Z)∈{(0,0),(1,1)} ≤ (1 − a0 U − aq Z)2 + (2(a0 + aq ) − (a0 + aq )2 )U Z
     (basin indicator quadratic ineq int) with A0 := 2a0 − a20 , Aq := 2aq − a2q , and U 2 = U gives

                        Ptrans (|F ∩ A| = 1) − 1 ≤ −A0 u − Aq v + (A0 + 2Aq )uv + a2q v 2 .

                                                         5


      On non-transverse d-flats F (probability 1 − Ptr ), if F ∩ V =
                                                                   ̸ ∅ then F ∩ V contains an affine line
                                                                                 u
      in V so |F ∩ A| = 1 implies |L ∩ (V \ A)| ≥ q − 1 (contributing at most q−1   after averaging over
      L ⊆ F ∩ V ), whereas if F ∩ V = ∅ then Markov’s inequality on F ∩ (A \ V ) contributes at most v;
                                u
      thus Pnt (|F ∩ A| = 1) ≤ q−1 + v. Combining both regimes yields

                                                                               1 − Ptr
           λ∗q (n, d, 1, A) − Ptr ≤ Ptr −A0 u − Aq v + (A0 + 2Aq )uv + a2q v 2 +        u + (1 − Ptr )v.
                                                                                 q−1

      This upper bound vanishes at (u, v) = (0, 0) and is affine in Ptr ∈ [clb , 1], linear in u, and convex in
      v. Checking strict negativity at the three nonzero corners (umax , 0), (0, vmax ), (umax , vmax ) across
      Ptr ∈ {clb , phi              ∗
                    tr , 1} forces λq (n, d, 1, A) < p1 (n, d) whenever (u, v) ̸= (0, 0). Hence A = V .

                                           −1    d           −1  d0
(v) Case c = d + 1: Let ppair (d) := q(qqd+1 −1)
                                                 ∈ [ q(qqd0 +1    , 1 ) be the probability that two fixed
                                                               −1) q 2
      distinct cosets in Fd+1  q  are hit when projecting modulo P a random d-flat. On transverse
                                                                                          P         d-flats,
      pairing consecutive ordered cosets via 1X=1 ≤ X − 2 r≥1 X2r−1 X2r and 2 r≥1 ρ2r−1 ρ2r ≥
      P       2
                     Pm 2          2       2                                                  2
         i≥2 ρi =       i=1 ρi − ρ1 ≥ σM − 1 yields Ptr (|F ∩ A| = 1) ≤ M/q − ppair (σM − 1), while
      non-transverse flats satisfy Pnt (|F ∩ A| = 1) ≤ r− M/q; the overall hitting density is their convex
      combination Ptr Ptr + (1 − Ptr )Pnt ≤ max(Ptr , Pnt ), so bounding both branches strictly below clb
      closes c = d + 1. For q = 3, adaptive Stepped-SoS empties [M1 , Mmax ] × [r+ , 1] down to M1 = 95 ,
      where 13 ≥ 2 · 91 σM1 proves monotonicity and closes M ≤ M1 . For q = 4, 14 ≥ 2 · 16        1
                                                                                                    σMmax
                                                    5                   21
      closes M ≤ Mmax directly using ppair ≥ 84 (at d0 = 2, and 340 at d0 = 3). For q = 5 (d ≥ 3),
                31 1
      ppair ∈ [ 780 , 25 ] closes M ≤ M0 := 3810 directly, while [M0 , Mmax ] is exhausted by the 8-Corner
      Collinear S3 -Triad Lemma 2.3 below.

                                                             3347
2.2     The 8-Corner Collinear S3 -Triad Lemma for Fn5 (η0 = 10000 )
                         3347
At q = 5, d ≥ 3 (η0 = 10000    , η̃0 = 16735   2
                                       80000 < 9 ), let r1 ≥ r2 ≥ r3 ≥ r4 ≥ . . . be the ordered coset
densities in Fd+1
               5    and M ∈ [ 38                    9707
                              10 , Mmax ] (Mmax = 2000 ). Set s123 :=
                                                                    Pr1 r2 + r1 r3 + r2 r3 , p123 := r1 r2 r3 ,
Xi := 1F ∩Ai ̸=∅ , and X = S3 + T (S3 = X1 + X2 + X3 , T = i≥4 Xi ). P          Summing the pointwise
bounds S3 − 2(X1 X2 + X1 X3 + X2 X3 ) + 3X1 X2 X3 ≥ 1S3 =1 and T − 2 r≥2 X2r X2r+1 ≥ 1T =1
(s3 triad indicator ineq int) captures pairwise-independent expectations across c = d + 1.

Lemma 2.3 (Collinear S3 -Triad Bound and 8-Corner Convexity). If {C1 , C2 , C3 } are collinear along
direction e ∈ Fd+1
               5   \ {0}, then averaging p̄tr (e + w) ≤ r− forces s123 ≤ 2r− M . Conversely:

 (a) For indicators X1 , X2 , X3 ∈ {0, 1} on a collinear triple with E[Xi Xj ] = ppair ri rj and E[X1 X2 X3 ] =
     ppair E[X1′ X2′ X3′ ] along that line, the bound E[X1′ X2′ X3′ ] ≤ min(r1 r2 , r1 r3 , r2 r3 , 1−r1 −r2 −r3 +s123 )
     (Lemma s3 triad collinear pairwise ineq int) yields

                                     2s123 − 3E[X1′ X2′ X3′ ] ≥ max LA (r), LB (r) ,
                                                                                       


     where LA (r) := 2r1 r2 + 2r1 r3 − r2 r3 and LB (r) := 3(r1 + r2 + r3 − 1) − s123 .

                           , r1B ]×[r2A , r2B ]×[r3A , r3B ] and any c3 ∈ {1, 2}, both 2i=1 ri2 +c3 r32 −LA (r)
                                                                                      P
 (b) On any
         P2box 2B = [r1A
     and i=1 ri + c3 r32 − LB (r) are strictly convex quadratics in each coordinate individually and
     multilinear in the cross-terms, hence attain their exact global maximum over B at one of the 8
     corners {r1A , r1B } × {r2A , r2B } × {r3A , r3B } (quad 1d convex max int).
                                                                                                 1       5 d−1
                                                                                                             −1
       When {C1 , C2 , C3 } are non-collinear, E[X1 X2 X3 ] ≤ pnc                       nc
                                                                         3 p123 with p3 = 125 ≥ 5(5d+1 −1) for
                                                      2                  2      2    2     2     2
                          P                   P
all d ≥ 3, while 2 r≥2 r2r r2r+1 ≥               i≥5 ri ≥ max(0, σMA − r1 − r2 − r3 − r4,ub ) with r4,ub :=
                                                                    31 1
min(r3B , max(0, MB − r1A − r2A − r3A )). Across ppair ∈ [ 780         , 25 ] (checked by affinity at both endpoints
  775           780                                     8
19500    and   19500 ), Lean   4’s conservative S =  10   fixed-point integer   box prover f5TriadBox (717 leaves
                                                                                                 7603
in 36 dyadic steps, verified with exact rational boxes in Python) certifies p1 (A) < 10000            everywhere on
[ 38 , 9707
  10 2000   ] × [r+ , 1] × [0, 1]2.


                                                           6


Table 2: Exact rational parameters of all 5 Quotient-Projection L1 stability branches (Lean 4
Stability.lean).
                                                 √
               Branch      η0     C̄q   disc ≤       1 − 4η̃0    clb    Mmax    mc<d       (a0 , aq )       ppair range
                           1079             46233                 16    22839     2
               Fn
                3,d = 2    5000
                                  1         125000                27    10000    27
                                                                                           ( 21 , 7)
                                                                                             40 8
                                                                                                                4 1
                                                                                                              [ 39 , 9)
                           1079             46233                5601   22839     1
               Fn
                3,d ≥ 3    5000
                                  1         125000              10000   10000     9
                                                                                             ( 35 , 78 )        13 1
                                                                                                             [ 120 , 9)
                           2499    8        166933                45     581      3
               Fn
                4,d = 2   10000    9        500000                64     200     64
                                                                                            ( 25 , 17
                                                                                                   20
                                                                                                        )       5
                                                                                                             [ 84   1
                                                                                                                  , 16 )
                           2499    8        166933               6885    581      1
               Fn
                4,d ≥ 3   10000    9        500000              10000    200     16
                                                                                            ( 25 , 17
                                                                                                   20
                                                                                                        )      21
                                                                                                             [ 340    1
                                                                                                                   , 16 )
                           3347    5        202021               7603   9707      1          17 31              31   1
               Fn
                5,d ≥ 3   10000    8        500000              10000   2000     25
                                                                                           ( 20 , 40 )       [ 780 , 25 ]


3      Finite-Field Spectra, Unique r-Star Centers, and High-Dim F5
       Cuts
3.1     Exact AG(3, 4) Spectra (k = 4 . . . 14), 23 2D Duals, and 54 Partition Duals
For a k-subset S ⊆ AG(d+1, q) with 1-hit hyperplane probability p1 (S) := PH∈Aff d (AG(d+1,q)) (|H ∩S| =
1), we define the excess drop drop(S) := q−1    q − p1 (S). Calling S line-free if it contains no full q-point
affine line and has-line otherwise, let dropfree (q, k, d0 ) and drophas (q, k, d0 ) denote certified lower
bounds on drop(S) over all line-free and has-line k-sets respectively (holding across d = d0 when exact,
or uniformly across all d ≥ d0 when dimension-free).
    Using AGL(3, 4) transitivity, to compute the exact 4-line-free maxima N1free (k) in AG(3, 4) (84
affine planes) we enumerate all coplanar 4-line-free sets in AG(2, 4) (k ≤ 9, lifting each plane 1-
hit count via 4N1plane ; this branch attains N1free (4) = N1free (5) = 44 and the hyperoval maximum
N1free (6) = 48), and partition all non-coplanar 4-line-free k-subsets (k ≥ 4) according to whether
they avoid collinear triples (Case 1, 3-free, where any non-coplanar 4-frame maps to {0, e1 , e2 , e3 }) or
contain a collinear triple (Case 2, 3-collinear, banning the fourth point of every collinear triple). In
Case 2, in coordinates (z, y, x) ∈ F34 , fixing {0, (0, 0, 1), (0, 0, ω)} along the x-axis and two non-coplanar
frame points {(0, 1, 0), (1, 0, 0)} stabilizes under the 12-element semilinear subgroup Gc2 ≤ AΓL(3, 4)
generated by: (i) the 3 scalings a ∈ F∗4 paired with the shear x′ = a xf + t2 (1 + y f + z f ) where
t2 := (ω + 1) + a frobf (ω + 1) (preserving (0, 0, ω + 1) hence permuting {0, (0, 0, 1), (0, 0, ω)}, while
fixing (0, 1, 0) and (1, 0, 0)), (ii) the Frobenius automorphism f ∈ {0, 1} acting simultaneously on
all three coordinates (z, y, x) 7→ (z 2 , y 2 , x2 ), and (iii) swapping y ↔ z (3 × 2 × 2 = 12 genuine
elements of AΓL(3, 4)). Separately fixing a full 4-line gives the has-line search N1has (k). Exhaustive
branch-and-bound over all 84 affine planes of AG(3, 4) yields the exact hyperplane 1-hitting maxima

                           N1free (4..14) = {44, 44, 48, 38, 35, 29, 25, 21, 18, 16, 15},
                            N1has (5..14) = {52, 44, 40, 36, 28, 24, 19, 16, 14, 12},

with N1free (2) = 32, N1free (3) = 48, and N1has (4) = 64. Across k = 9 . . . 14, these exact values beat
previous 2D fiber duals ({32, 29, 23, 21, 19, 17}). In AG(4, 4) (340 hyperplanes), exact orbit enumeration
yields N1free (5..9) = {135, 135, 123, 120, 109} and has(7) ≤ 135, while AG(4, 3) yields has(5) = 48.
    For intermediate k, we supplement exact spectra with:

     23 2D Fiber-Profile Duals (Dimension-Free for d ≥ 3): Collapsing AG(d + 1, q) along a
                                                                       F2q P
      uniform (d − 1)-subspace projects SP
                                         to a multiplicity vector x ∈ Z≥0  ( p xp = K) with c1 (x) 1-hit
      lines and fiber pair-sum f2 (x) := p∈F2q xp (xp − 1). Any leaf bound c1 (x)md − f2 (x)mn ≤ Mc
                                                                                       ¯
      over all x with maxp xp ≤ xmax implies p1 (S) ≤ Mc /mdq(q+1)
                                                                +(mn /md )f2
                                                                             . For exact d = d0 = 2 (6 duals
      in (4, 2), K = 9..14), fibers are affine lines, so xmax = q (3 for K = 9 line-free) and f¯2 = K(K−1)
                                                                                                      2     .               q +q+1
      For all higher dimensions d ≥ 3 (4 duals in (3, d ≥ 3) for K = 10..13, 9 in (4, d ≥ 3) for K = 8..16,
      and 4 in (5, d ≥ 3) for K = 10..13, giving 116   71 158 151
                                                 225 , 150 , 375 , 375 ), fibers are (d − 1)-flats, so we impose
      no line-capacity cap—setting xmax = K (or 25 = q 2 ≥ K for q = 5, K ≤ 13)—and use the
                                                                    d−1 −1
      dimension-free upper bound f¯2 = K(K−1)
                                            q2
                                                 > K(K − 1) qqd+1 −1        . Hence all 17 higher-dimension 2D

                                                                 7


      duals hold unconditionally for every d ≥ 3 (including d ≥ 4) and every affine span dimension
      r ≥ 2. Both Python suites exhaustively verify every leaf inequality and strict rejection of falsified
      controls.
   54 Pure (ν = 0) Partition Duals (Dimension-Free for d ≥ 3): Splitting across the q
    parallel translates of a uniform hyperplane direction with a1 + · · · + aq = k (ai ≤ mp ) and
    c1 (a) − µ ai (ai − 1) ≤ R yields p1 (S) ≤ R+µq̄
                P                                            2
                                                           q   . For exact d = d0 = 2 (13 duals in (4, 2)
    line-free k = 10..22 with the conservative cap mp = 12, which safely contains Jamison’s tighter
    ≤ 9 line-free plane cap in AG(2, 4), and 11 in (4, 2) has-line k = 10..20 with mp = 16), q̄2 =
    k(k−1)(q 2 −1)
         q 3 −1
                   . For all d ≥ 3 (6 duals in (3, d ≥ 3) k = 10..15, 14 in (4, d ≥ 3) k = 9..22, and 10
    in (5, d ≥ 3) k = 11..20), we enforce the unrestricted cap mp = k and the dimension-free upper
                                        q d −1
    bound q̄2 = k(k−1) q    > k(k − 1) qd+1  −1
                                                , so all 30 higher-dimension partition duals likewise hold
    unconditionally for every d ≥ 3 and every span dimension r ≥ 2. All 54 are kernel-verified in
    Lean 4 (thm all 54 partition duals exact).

3.2     Unique r-Star Center and All-Dimension k = 9, 10 Bounds in AG(r, 5)
To lift low-weight hyperplane drops from AG(d0 + 1, q) unconditionally to every dimension d ≥ d0 , we
must bound p1 (S) for k-subsets S ⊂ Fnq whose affine span dimension r := dim(aff(S)) takes any value
r ≥ 2. Call a Svertex u ∈ S an r-star center if there exist r spanning directions e1 , . . . , er at u such
that S ⊆ u + rj=1 Fq ej .

Lemma 3.1 (Simplex-Vertex 1-Hit Bound and Unique r-Star Center Criterion). Let S ⊆ AG(r, q) be
a line-free k-subset affinely spanning AG(r, q).

 (a) For every vertex v ∈ S, extending {v} to an affine r-simplex {v, v + b1 , . . . , v + br } ⊆ S allows at
     most (q − 1)r−1 hyperplanes through v to avoid b1 , . . . , br (simplex vertex hit bound), hence
     N1 (S) ≤ k(q −1)r−1 . Moreover, if v is not an r-star center, some y ∈ S has Hamming weight w ≥
     2 in this simplex’s coordinates, reducing its private 1-hit degree to deg1 (v) ≤ max2≤w≤r survq (r, w),
     where survq (r, w) := maxy∈Frq , wt(y)=w {a ∈ {1}×(F∗q )r−1 : a·y ̸= 0} counts the surviving simplex-
     avoiding hyperplanes through v that also miss y.

 (b) Whenever k − (r − 1) ≥ q, S can contain at most one r-star center. Consequently, for (r, q, k) ∈
     {(5, 4, 8), (6, 4, 9), (4, 5, 8), (5, 5, 9)} (all satisfying k − (r − 1) = q),

                                N1 (S) ≤ (q − 1)r−1 + (k − 1) max survq (r, w).
                                                                2≤w≤r


                     ̸ u2 ∈ S were both r-star centers. Translating u1 to 0, we have S ⊆ rj=1 Fq ej and
                                                                                              S
Proof. Suppose u1 =
u2 = ce1 (c ∈ F∗q ) for some e1 . Because S affinely spans AG(r, q), each axis F∗q ej (j ≥ 2) contains at
least one point of S. For every p ∈ S ∩ F∗q ej (j ≥ 2), the affine line L(u2 , p) meets Fq ej only at p and
meets no other axis Fq em S(m = ̸ 1, j). If any axis F∗q ej (j ≥ 2) held two distinct points of S, or if r − 1
                             r
distinct points lay across j=2 F∗q ej , they would already require r (or r − 1) distinct lines through u2
besides Fq e1 —forcing u2 to require ≥ r lines outside Fq e1 plus Fq e1 to contain 0, contradicting the
r-star covering property at u2 . Hence each axis F∗q ej (j ≥ 2) holds exactly one point of S, placing
all k − (r − 1) ≥ q remaining points on the single line Fq e1 , which therefore contains a full q-line in
S—contradiction.

    Applying Lemma 3.1 alongside exact AGL(r, q) searches proves all-dimension k = 9 and k = 10
line-free dominance in F5 (thm c58 analytic cuts in Lean 4 and both Python suites):

   Complete k = 9 AG(r, 5) Dominance (p1 ≤ 400             20                         56
                                                      780 = 39 =⇒ dropfree (5, 9) ≥ 195 ): r = 2:
    exact N1 ≤ 16 (25 · 16 = 400 ≤ 400); r = 3: exact N1 ≤ 74 (5 · 74 = 370 ≤ 400); r = 4:
    exact Case 2 check gives N1 ≤ 320 ≤ 400; r = 5: Lemma 3.1(b) (surv5 (5, w) ≤ 208) gives
                                                                             9·4r−1
    N1 ≤ 256 + 8 · 208 = 1920 ( 1920   20                                               20
                                3905 ≤ 39 ); and r ≥ 6: Lemma 3.1(a) gives 5(5r −1)/4 ≤ 39 (verified
      at r = 6, 7, 8, decreasing thereafter since 45 < 1). (Likewise has-line k = 9 in AG(5, 5) has a

                                                      8


      unique orbit yielding 1536/3905 ≤ 20/39; and for F4 , exact orbit exhaustion in AG(5, 4) verifies
                                      378
      line-free k = 9 (N1 ≤ 378, 1364     ≤ 116                                    432     144 369     112
                                              340 ) as well as has-line k = 8, 9 ( 1364 ≤ 340 , 1364 ≤ 340 ) and
                                  1377    112                                  522     140
      AG(6, 4) has-line k = 9 ( 5460 ≤ 340 ), while Lemma 3.1(b) secures 1364 ≤ 340 at (r, k) = (5, 8) and
      1755     116                                                                                      115
      5460 ≤ 340 at (r, k) = (6, 9), with Lemma 3.1(a) closing r ≥ 7, locking dropfree (4, 8) = 340 and
                        139
      dropfree (4, 9) = 340 for all d ≥ 3.)
     Complete k = 10 AG(r, 5) Dominance (p1 ≤ 370                 37                           127
                                                            780 = 78 =⇒ dropfree (5, 10) ≥ 390 ): r = 2:
                         13       37                                                                73   37
      exact N1 ≤ 13 ( 30 ≤ 78 ); r = 3: exact ray-orbit AGL(3, 5) search gives N1 ≤ 73 ( 155           ≤ 78 ,
      lifting to 365 ≤ 370); r = 4: if all k = 10 vertices span a 4-simplex with ≤ 2 off-axis rays or
      one of the 5 exceptional 3-non-axis S4 -orbits, exact exhaustion gives N1 ≤ 304 (moff ≤ 2) and
      N1 ≤ 274 (5 bad 3-orbits); otherwise every vertex sees non-axis weights killing hyperplanes down
      to deg1 (v) ≤ 37, yielding N1 ≤ 10 · 37 = 370 ( 370        37
                                                          780 = 78 ); r = 5: every 2-non-axis orbit kills
      hyperplanes down to deg1 (v) ≤ 176 while Case II (moff = 0 gives ≤ 1296, 1-non-axis ray gives
      ≤ 1344) stays below 1760, yielding N1 ≤ 10·176 = 1760 ( 1760      37
                                                                 3905 ≤ 78 ); r = 6: weight w ≥ 2 preserves
      ≤ 832 of 1024 private hyperplanes (surv5 (6, w) ≤ 832) and moff = 0 gives N1 ≤ 5888 ≤ 8512,
                                         8512                                        10·46
      so N1 ≤ 1024 + 9 · 832 = 8512 ( 19530    ≤ 37                                          37
                                                 78 ); r = 7: Lemma 3.1(a) gives 97655 ≤ 78 ; and r ≥ 8:
        10·4r−1    2·4 r    2·4 8    37                                    r
      5(5r −1)/4 = 5r −1 ≤ 58 −1 ≤ 78 decreasing exponentially with (4/5) .


4      Pure-Cubic ψθ (k), Cantelli Tails, and Z-Rescaled Subcase 2b
Fix a non-η0 -full-line set A ⊆ Fnq (µline (A) < (1 − η0 )α2 ) with density α, and sample a uniform
(d + 1)-flat W ∈ Aff d+1 (Fnq ). Setting KW := |W ∩ A|, we have λ := E[KW ] = q d+1 α, and when W
intersects A uniformly in random affine hyperplanes H ⊂ W ∼     = AG(d + 1, q) (lifting sub-dimension
spectra to d ≥ d0 ), the exact mean of KH := |H ∩ A| on a d-flat is E[KH ] = λ/q. Projecting a uniform
pair of distinct points in W ∩ A gives second and third factorial moment bounds

      m2,lo λ2 + Oq,d (q −n ) ≤ E[KW (KW − 1)] ≤ m2,hi λ2 ,       E[KW (KW − 1)(KW − 2)] ≤ m3,hi λ3 ,

with m2,lo = 1 − q −d0 −1 , and splitting exact-dimension d = d0 (m2,hi = m2,lo , m3,hi = (1 − q −d0 −1 )(1 −
q −d0 )) from all higher dimensions d ≥ d0 + 1 (m2,hi = m3,hi = 1, using 1 − q −d−1 < 1, (1 − q −d−1 )(1 −
q −d ) < 1, and |A|−2                   q+t    2
                 q n −q ≤ α since α ≤ q d+1 < q on every Bernstein interval). Since d = d0 and d ≥ d0 + 1
differ in (m2,hi , m3,hi ) (and in pJBS
                                    1 ), we separate exact d = d0 and general d ≥ d0 + 1, giving 8 total
regime branches across (q, d). Every k ≥ 10 bound used in the d ≥ 4 branches comes exclusively
from the dimension-free 2D fiber duals, dimension-free partition duals, pJBS     1 (q, k, 4, exact = false),
dropcant (q, k), and (for (5, d ≥ 4), k = 10 line-free) the all-r proof of Section 3.

4.1     Sound Second-Moment JBS, Cantelli Drop dropcant , and ψθ (k)
For a k-set S ⊂ AG(d + 1, q) (k ≥ 2), random hyperplane occupancy H has µ1 = kq and µ2 =
                          d
                         −1)
E[H(H − 1)] = k(k−1)(q
                q(q d+1 −1)
                             when d = d0 exact (and µ2 ≤ k(k−1)
                                                           q2
                                                                for all d ≥ 1).

Lemma 4.1 (Sound JBS, Monotone Cantelli Tail, and ψθ (q, k)).

 (a) Sound Second-Moment JBS (pJBS                                                JBS
                                          1 ): For every k ≥ 2, P(H = 1) ≤ p1 (q, k, d0 ), defined as
                                               t(t+1)−2tµ1 +µ2
     the minimum of 1, µ1 , all integer t-cuts      t(t−1)     (2 ≤ t ≤ k + 4, by jbs second moment t -
     cut int), and (whenever 1+µ2 −µ1 > 0, by Cauchy–Schwarz on H1H≥2 , jbs cauchy schwarz -
     identity int)
                                                            µ1 + µ2 − µ21
                                                                         
                                    P(H = 1) ≤ max 0,                       .
                                                            1 + µ2 − µ1

 (b) Unconditional Cantelli Variance Drop (dropcant ): For every d ≥ 1 and k > q, setting
                                                                     2
     u := k − q ≥ 1, the variance satisfies Var(H) ≤ k(k−1)
                                                       q2
                                                            + kq − kq2 = (q−1)k
                                                                           q2
                                                                                , so Cantelli’s one-sided


                                                        9


      inequality at mean kq = 1 + uq yields

                                                  (q − 1)k
                             P(H = 1) ≤                         ,
                                            (q − 1)k + (k − q)2
                                                                                       
                                             q−1           q−1            (q − 1)k
                         dropcant (q, k) :=        − min          ,                       ,
                                               q             q      (q − 1)k + (k − q)2
                                                             u2
      which is strictly increasing in k > q (since (q−1)(q+u)      has positive u-derivative) and bounds
      min(dropfree (q, k), drophas (q, k)) unconditionally from below for all k > q.

 (c) Pure-Cubic ψθ (q, k) Envelope: Whenever S contains Lfull ≥ 1 full q-lines, 1 ≤ Lfull ≤
     Lmax (q, k) := min ⌊ k(k−1)
                          q(q−1) ⌋, Mseq (q, k), ⌊
                                                   k⌊(k−1)/(q−1)⌋ 
                                                         q       ⌋ (for k ≥ 2q − 1; 1 for q ≤ k ≤ 2q − 2),
                                                           PL−1
     where Mseq (q, k) := max{L ∈ {1, . . . , q + 1} : j=0 max(0, q − j) ≤ k} bounds the maximum
     number of pairwise intersecting lines on k points (and Mseq = ∞ if the sum stays ≤ k at
     L = q + 1). Hence for every θ ≥ 0, setting ψθ (q, k) := 1 − θ(k − q) if 1 − θ(k − q) ≥ 0 and
     Lmax (q, k)(1 − θ(k − q)) otherwise guarantees (psi theta pointwise int):
                                                                        
                                         ψθ (q, k) ≤ Lfull 1 − θ(k − q) .

4.2    Pure-Cubic Bernstein Partition (61 Pieces) and Z-Rescaled Subcase 2b
Across [λmin , q + t] (8 regime branches in Table 3), each interval [λA , λB ] uses a pure cubic P (k) = c0 +
c1 k+(c2+ −c2− )k(k−1)−c3− k(k−1)(k−2) with c2+ , c2− , c3− , γ, θ ≥ 0 obeying θdden λB ≤ 1 ≤ θ(K1 −q)
if θ > 0 (dden = 1 − q −d0 , K1 = K0 + 1):

(1) P (k) ≤ dropfree (q, k, d0 ) for all k ≤ K0 (for (3, 2), all k ≥ 10 subsets in AG(3, 3) contain a line, so
    only k ≤ 9 apply to the free branch), and P (k) − γψθ (q, k) ≤ drophas (q, k, d0 ) for all q ≤ k ≤ K0 ;
(2) Exact cubic tail monotonicity (cubic tail monotone universal int, using c3− ≥ 0) dominates
    dropcant (q, k) for every k ≥ K1 by checking 2c2 −3c3− (2K0 +1) ≤ 0, forward difference ∆P (K1 ) :=
    P (K1 + 1) − P (K1 ) ≤ 0, and P (K1 ) ≤ dropcant (q, K1 ) (and identically for the shifted has-line
    tail c̃2 := c2 − γ(1+θ(q−2))
                        q(q−1)
                                                   γθ
                                 , c̃3− := c3− − q(q−1) ≥ 0 when θ > 0 since 1 − θ(k − q) ≤ 0 for k ≥ K1 );
(3) Integrating against KW : by linearity and the pairwise/triple incidence bounds (with c2+ , c2− , c3− ≥
    0), since µline (A) < (1 − η0 )α2 implies |B| > η0 |A|2 − |A|, collinear pairs (q − 2 points on
    L(x, y) \ {x, y}, dropping by at least 1 on every bad pair in B) plus non-collinear triples bound
    E[KW (KW − 1)(KW − 2)] ≤ (q − 2 − η0 )m2,hi λ2 + m3,hi λ3 + Oq,d (q −n ). When θ > 0, conditioning
                                                           d+1 −q
    each full q-line L ⊆ A first via P[z ∈ W | L ⊆ W ] = q qn −q   ≥ dden q d+1−n yields 1 − θE[KW − q |
    L ⊆ W ] ≤ 1 − θdden λ + O(q −n ); because θdden λB ≤ 1 guarantees 1 − θdden λ ≥ 0 on [λA , λB ],
                                           (1−η0 )m2,hi 2
    we may then apply E[Lfull (W )] ≤        q(q−1) λ to obtain −γE[Lfull (W )(1 − θ(KW − q))] ≥
                                                  γ(1−η )m
      −fac λ2 + fac θ dden λ3 − Oq,d (q −n ) (fac :=    0
                                                     q(q−1)
                                                            2,hi
                                                                 ). Subtracting targ produces a cubic Q(λ) =
                      2      3
      a0 +a1 λ+a2 λ +a3 λ whose degree-3 Bernstein coefficients (b0 , b1 , b2 , b3 ) (bernsteinCubicCoeffs)
      are strictly positive on every one of the 61 intervals (listed explicitly in Appendix A), absorbing
      all Oq,d (q −n ) terms as n → ∞.

   For λ ≤ λmin , λq ≤ q−1
                        q − targ. For λ = q + τ ≥ q + t (Subcase 2b, with τ ≥ t > 0), set

                        sN       min(dropfree (q + u), drophas (q + u))
                 aq :=      min                                         ,
                        sD 1≤u≤q                   u
                                                                                   
                bcut := min dropcant (q, K0 + 1), min min(dropfree (k), drophas (k)) ,
                                                    2q≤k≤K0

and check min(bcut , aq u) ≤ min(dropfree (q + u), drophas (q + u)) for every 1 ≤ u ≤ K0 − q (all k ≥ K0 + 1
hold automatically by monotonicity of dropcant ). Notice also that drop(S) ≥ 0 for every k < q (since
p1 (S) ≤ k/q ≤ (q − 1)/q) and for every line-free k = q set (where p1 (S) < (q − 1)/q), so only a full

                                                     10


                                       q−1
q-line at k = q has negative drop − q(qd+1 −1)
                                               ≥ −exc (exc := q(qdq−1
                                                                  0 +1 −1)
                                                                           ). Setting p := τt ∈ (0, 1] and
                                                                                  2
Z := aq p(KW − q), we have min(bcut , aq max(0, KW − q)) ≥ Z − 4bZcut pointwise over both KW < q
(where Z < 0 makes the right-hand side negative while the left-hand side is 0) and KW ≥ q (by
monotonicity of min(bcut , ·) since aq (KW − q) ≥ Z). Taking expectations uses E[Z] = aq pτ = aq t and

        E[Z 2 ] = a2q p2 E[KW (KW − 1)] − (2q − 1)λ + q 2 ≤ a2q p2 (τ 2 + τ + q) ≤ a2q (t2 + q + t),
                                                         

                          a2q (t2 +q+t)
giving E[drop] ≥ aq t −        4bcut    − exc > targ with zero gap across all τ ≥ t.


Table 3: Summary of all 8 Pure-Cubic ψθ (k) and Subcase 2b certificates (61 pieces total, Lean 4
PartitionAndBernstein.lean).

        Sub-regime   d0   exact d   K0     η0     λmin        t    sN /sD   Pieces    targ        Bound λ∗
                                           1079    89                99                 11           287
        (3, 2)        2     true    60     5000    50
                                                              3     100
                                                                             10        160           480
                                           1079    9          5      97                 7             73
        (3, 3)        3     true    80     5000    5          2     100
                                                                              7        120           120
                                           1079    9          5      97                 7             73
        (3, d ≥ 4)    3     false   80     5000    5          2     100
                                                                              7        120           120
                                           2499    71         11     93                 89           1831
        (4, 2)        2     true    60    10000    25         5     100
                                                                              8        2560          2560
                                           2499    71                91                 31           569
        (4, 3)        3     true    60    10000    25
                                                              2     100
                                                                              7        800           800
                                           2499    71                91                 31           569
        (4, d ≥ 4)    3     false   60    10000    25
                                                              2     100
                                                                              7        800           800
                                           3347    19         3      95                382       7618
        (5, 3)        3     true    120   10000    5          2     100
                                                                              6       10000     10000
                                                                                                      < c5 (3, 0)
                                           3347    19         3      95                3971     76029
        (5, d ≥ 4)    3     false   120   10000    5          2     100
                                                                              9       100000   100000
                                                                                                      < c5 (d, 0)


5    Universal Corollaries and Dual Machine Verification
Combining Theorem 1.1 with strict monotonicity cq (d, 0) < cq (2, 0) (q ≥ 5, d ≥ 2) proves Corollary 1.2:
for q = 5, q 2 ( 45 − c5 (2, 0)) = 45 and q 2 ( 45 − c5 (3, 0)) = 596               2 q−1              q−1  6
                                                                  625 ; for q ≥ 7, q ( q − cq (d, 0)) ≥ q ≥ 7 >
31    89     21
50 > 160 > 40 .
    Every claim is backed by two completely independent, zero-import verification stacks:
 (1) Dual Standalone Zero-Float Stdlib Python Suites (verify zero float.py and verify -
     independent.py): Both scripts reject all floating-point literals and calls via Python’s ast module
     at startup ([ALL PASS] and [ALL PASS-INDEP]), independently reconstructing all 5 stability
     branches, AG(3, 4), AG(4, 4), AG(4, 3), AG(3, 5), AG(4, 5), AG(5, 5), and AG(6..7, 5) spectra
     (k = 9, 10), all 54 ν = 0 partition duals, all 23 2D fiber B&B duals (plus negative falsification
     checks), all 61 Pure-Cubic Bernstein intervals across 8 branches, Z-rescaled Subcase 2b, and all
     8-corner S3 -triad boxes.
 (2) Zero-Dependency Lean 4.31.0 Kernel Formalization (Lean4/): Five Init-only Lean 4
     modules (Basic.lean, Spectra.lean, Stability.lean, PartitionAndBernstein.lean, Main-
     Theorems.lean) and AuditAxioms.lean verify all algebraic stability identities, rational Euler
     tails, all 5 stability branches, multinomial/analytic F4 /F5 cuts (thm c58 analytic cuts), all
     54 partition duals, all 61 Pure-Cubic Bernsteins across 8 branches, Subcase 2b, F5 exactness
     (d = 3 and d ≥ 4), and the universal corollaries. Top-level theorem 3 f5 all d exactness -
     and universal takes the explicit documentation hypothesis CertifiedSpectraAnd2DFiber-
     Tables summarizing the exhaustive finite-field and 2D-fiber certificates independently verified
     in both Python suites. Axiom auditing (AuditAxioms.lean) confirms 0 sorry, 0 warnings, 0
     Classical.choice, and 0 Lean.ofReduceBool:
        Empty axiom set ([]): thm euler lower bounds, theorem 1 quotient l1 stability, and
         theorem 3 f5 all d exactness and universal;
        Only [propext]: theorem 2 spectra and duals c58 and
         s3 triad collinear pairwise ineq int;

                                                         11


          Only [propext, Quot.sound]: jbs second moment t cut int,
           jbs cauchy schwarz identity int, psi theta pointwise int, quad 1d convex max int,
           simplex vertex hit bound, bernstein cubic basis identity int,
           cubic tail monotone universal int, basin indicator quadratic ineq int, and
           s3 triad indicator ineq int.

   The full machine-verified codebase is released under the MIT license at https://github.com/
lluiseriksson/finite-field-affine-stats-f5-exactness-c58 (v1.0.4).


A       Self-Contained Certificate Data (23 2D Duals, 54 Partition Duals,
        Low-Weight Spectra, and 61 Pure-Cubic Bernsteins)
To make this manuscript fully self-contained without requiring external file inspection, Tables 4–6 list
every exact rational certificate underlying Theorems 1.1 and 2.2, matching verify zero float.py,
verify independent.py, and Lean4/ byte-for-byte.

Table 4: All 23 exact 2D fiber-profile duals (c1 (x)md − f2 (x)mn ≤ Mc ; dimension-free for d0 = 3, i.e.
valid for all d ≥ 3).
                           (q, d0 ) K xmax (mn , md , Mc )               pub
                                                                          1         (q, d0 ) K xmax (mn , md , Mc )             pub
                                                                                                                                 1

                           (3, 3)   10       10       (1, 3, −1)        1/4         (4, 3)   10     10     (6, 24, 144)        237/640
                           (3, 3)   11       11       (1, 4, −2)     23/108         (4, 3)   11     11     (8, 24, 104)         53/160
                           (3, 3)   12       12       (1, 4, −6)      13/72         (4, 3)   12     12      (8, 24, 72)         23/80
                           (3, 3)   13       13       (1, 6, −6)     17/108         (4, 3)   13     13      (5, 24, 80)        103/384
                           (4, 2)   9         3     (12, 24, 144)      8/21         (4, 3)   14     14      (4, 24, 72)        47/192
                           (4, 2)   10        4      (6, 24, 144)     29/84         (4, 3)   15     15      (4, 24, 56)        217/960
                           (4, 2)   11        4      (12, 24, 72)     23/84         (4, 3)   16     16      (3, 24, 60)          7/32
                           (4, 2)   12        4       (8, 24, 72)       1/4         (5, 3)   10     25     (7, 24, 346)        116/225
                           (4, 2)   13        4      (12, 24, 24)     19/84         (5, 3)   11     25       (1, 2, 24)         71/150
                           (4, 2)   14        4       (6, 24, 48)    17/84          (5, 3)   12     25       (1, 2, 20)        158/375
                           (4, 3)   8         8     (12, 24, 192)    39/80          (5, 3)   13     25       (1, 3, 30)        151/375
                           (4, 3)   9         9      (6, 24, 180)    69/160


                                                                                        P
Table 5: All 54 pure (ν = 0) partition duals (c1 (a) − µ                                     ai (ai − 1) ≤ R; mp = 12 for (4, 2)f , mp = 16
for (4, 2)h , unconstrained mp = k for all d ≥ 3).
             Reg.      k      µ          R        pub
                                                   1       Reg.      k         µ        R         pub
                                                                                                   1      Reg.      k      µ          R   pub
                                                                                                                                           1

           (3, ≥ 3)   10    1/8    −3               1/4    (4, 2)f   22   1/26 −50/13 2/21               (4, ≥ 3)   15    1/20 −8/5 41/160
           (3, ≥ 3)   11    1/10   −3               2/9    (4, 2)h   10    1/6   −2   11/28              (4, ≥ 3)   16    1/24 −3/2     1/4
           (3, ≥ 3)   12    1/14 −18/7             4/21    (4, 2)h   11    1/8   −2   13/42              (4, ≥ 3)   17    1/14   −4     3/14
           (3, ≥ 3)   13    1/16 −11/4              1/6    (4, 2)h   12   1/10   −2    2/7               (4, ≥ 3)   18    1/16   −4   25/128
           (3, ≥ 3)   14    1/20 −13/5            13/90    (4, 2)h   13   1/14 −11/7 11/42               (4, ≥ 3)   19    1/18   −4     3/16
           (3, ≥ 3)   15    1/24 −5/2              5/36    (4, 2)h   14    1/8  −9/2  19/84              (4, ≥ 3)   20    1/22 −40/11 15/88
            (4, 2)f   10     1/6   −2             11/28    (4, 2)h   15   1/10 −21/5   4/21              (4, ≥ 3)   21    1/24 −15/4    5/32
            (4, 2)f   11     1/8   −2             13/42    (4, 2)h   16   1/12   −4    4/21              (4, ≥ 3)   22    1/26 −50/13 31/208
            (4, 2)f   12    1/10   −2               2/7    (4, 2)h   17   1/14   −4   13/84              (5, ≥ 3)   11    1/6    −1     8/15
            (4, 2)f   13    1/14 −11/7            11/42    (4, 2)h   18   1/16   −4   11/84              (5, ≥ 3)   12    1/8    −1    23/50
            (4, 2)f   14     1/8  −9/2            19/84    (4, 2)h   19   1/18   −4   11/84              (5, ≥ 3)   13    1/10   −1   53/125
            (4, 2)f   15    1/10 −21/5             4/21    (4, 2)h   20   1/22 −40/11 5/42               (5, ≥ 3)   14    1/14 −4/7 71/175
            (4, 2)f   16    1/12   −4              4/21   (4, ≥ 3)    9    1/4  −5/2   1/2               (5, ≥ 3)   15    1/8   −7/2   7/20
            (4, 2)f   17    1/14   −4             13/84   (4, ≥ 3)   10    1/6   −2    7/16              (5, ≥ 3)   16    1/10 −16/5    8/25
            (4, 2)f   18    1/16   −4             11/84   (4, ≥ 3)   11    1/8   −2   23/64              (5, ≥ 3)   17    1/12   −3    23/75
            (4, 2)f   19    1/18   −4             11/84   (4, ≥ 3)   12   1/10   −2   13/40              (5, ≥ 3)   18    1/14   −3   48/175
            (4, 2)f   20    1/22 −40/11            5/42   (4, ≥ 3)   13   1/14 −11/7 17/56               (5, ≥ 3)   19    1/16   −3   51/200
            (4, 2)f   21    1/24 −15/4             2/21   (4, ≥ 3)   14   1/16 −7/4 35/128               (5, ≥ 3)   20    1/18   −3    11/45


Exact Low-Weight Drop Tables (ovf/ovh, Valid for All d ≥ 3):
  (3, d ≥ 3) (k = 0 . . . 9): dropfree = ( 32 , 13 , 6013 13 4        7 3 17 7
                                                           , 60 , 15 , 24                  53
                                                                          , 8 , 40 , 15 , 120 );
                             1     17 13 7        47     53 1
   drophas (3 . . . 9) = (− 120 , 120 , 60 , 24 , 120 , 120  , 2 ).


                                                                                   12


 (4, d ≥ 3) (k = 0 . . . 9): dropfree = ( 43 , 12 , 340
                                                     127 63        79
                                                          , 340 , 340   79
                                                                      , 340    63 103 115 139
                                                                            , 340 , 340 , 340 , 340 );
                            1     47   79     95 111 143
  drophas (4 . . . 9) = (− 340 , 340 , 340 , 340 , 340 , 340 ).
 (5, d ≥ 3) (k = 0 . . . 10): dropfree = ( 54 , 53 , 187 , 83 , 31 , 29 , 29 , 29 , 29 , 56 , 127 );
                                                       390 260 195 130 130 130 130 195 390
                            1     33   29     56   83
  drophas (5 . . . 9) = (− 780 , 260 , 130 , 195 , 260 ).
 (3, 2): dropfree (0 . . . 9) = 23 − N1free /39 with N1free = (0, 13, 18, 21, 16, 15, 12, 9, 6, 3); drophas (3 . . . 12) = 23 − N1has /39
  with N1has = (27, 21, 18, 15, 12, 9, 6, 5, 4, 3). Entries at k ≤ 8 over F5 follow from exact AG(2, 5)–AG(4, 5) maxima
  and simplex-vertex/r-star cuts [7, 8]; k = 9, 10 follow from Section 3.


 Table 6: Exact rational Pure-Cubic ψθ (k) Bernstein certificates, Part I: F3 and (4, 2) (32 pieces).
      Branch         [λA , λB ]                       c0                       c1          c2+           c2−   c3−   γ        θ

      (3, 2)       [89/50, 57/25]             333/500               −1/3      47/493     0      5/477    29/144      6/25
      (3, 2)      [57/25, 139/50]             333/500              −11/31     40/353     0      7/479    101/459   77/250
      (3, 2)      [139/50, 82/25]             331/500             −167/469     9/79      0      1/68     95/433    31/100
      (3, 2)      [82/25, 189/50]             333/500             −171/469    45/434     0      5/472    41/261    51/200
      (3, 2)     [189/50, 781/200]           3333/5000            −140/383    50/481     0      5/471    19/122    32/125
      (3, 2)    [781/200, 881/200]          13681/25000          −2562/8425 4486/49327   0   437/46326 7205/48141 251/1000
      (3, 2)    [881/200, 981/200]           −433/1000              14/95        0     2/437 229/898000   3/449   229/1000
      (3, 2)   [981/200, 1081/200]            −61/125              20/117       0      1/117      0         0         0
      (3, 2)  [1081/200, 1181/200]            −71/200              48/409       0      1/252      0         0         0
      (3, 2)        [1181/200, 6]            −279/1000             41/462       0      1/435      0         0         0
      (3, 3)         [9/5, 23/10]          399997/600000            −1/3      22/211     0      2/151    90/407    57/200
      (3, 3)        [23/10, 14/5]      3280135387/4922600000        −1/3      17/163     0      2/151    103/466   57/200
      (3, 3)        [14/5, 33/10]          399997/600000          −137/383    23/226     0      4/385    41/273    51/200
      (3, 3)        [33/10, 19/5]   3328077603803/5037719400000   −173/482     8/79      0       1/98     13/90    51/200
      (3, 3)        [19/5, 43/10]        8249927/14600000         −123/392    41/475     0      1/126    43/420      6/25
      (3, 3)        [43/10, 24/5]        −2037521/4200000            5/28       0      4/407      0         0         0
      (3, 3)         [24/5, 11/2]        −2037521/4200000            5/28       0      4/407      0         0       3/200
      (3, ≥4)        [9/5, 23/10]          399997/600000            −1/3      22/211     0      2/151    90/407    57/200
      (3, ≥4)       [23/10, 14/5]      3280135387/4922600000        −1/3      17/163     0      2/151    103/466   57/200
      (3, ≥4)       [14/5, 33/10]          399997/600000          −137/383    23/226     0      4/385    41/273    51/200
      (3, ≥4)       [33/10, 19/5]   3328077603803/5037719400000   −173/482     8/79      0      1/98      13/90    51/200
      (3, ≥4)       [19/5, 43/10]        17699801/39800000        −125/484    37/500     0      1/150      7/85    47/200
      (3, ≥4)       [43/10, 24/5]        −2037521/4200000            5/28       0      4/407      0         0         0
      (3, ≥4)        [24/5, 11/2]        −2037521/4200000            5/28       0      4/407      0         0         0
      (4, 2)      [71/25, 167/50]          149999/200000          −46/175      2/53      0      1/500    41/325    17/200
      (4, 2)      [167/50, 96/25]  10245691375459/13721908200000 −133/484     19/429     0      1/469    71/496    21/200
      (4, 2)      [96/25, 217/50]   2384844097421/3278515800000    −11/41     21/482     0      1/474    23/158    21/200
      (4, 2)     [217/50, 459/100]         149999/200000           −26/93      4/87      0      1/439    65/462    11/100
      (4, 2)    [459/100, 509/100]     645190353/1929400000      −1153/7576 257/7960     0     17/9655  545/6588     1/8
      (4, 2)    [509/100, 559/100]     −264152639/527800000        23/174       0      2/455      0         0      19/100
      (4, 2)    [559/100, 609/100]      −47600487/97400000          13/98        0     1/223      0         0        1/40
      (4, 2)      [609/100, 31/5]       −47600487/97400000          13/98        0     1/223      0         0        1/40


References
[1] A. E. Brouwer and A. Schrijver, The blocking number of an affine space, J. Combin. Theory
    Ser. A 24 (1978), 251–253.

[2] J. S. Ellenberg and D. Gijswijt, On large subsets of Fnq with no three-term arithmetic progression,
    Ann. of Math. 185 (2017), 339–343.

[3] P. Erdős and G. Purdy, Some extremal problems in combinatorial geometry, Handbook of
    Combinatorics, Vol. 1, Elsevier, 1995, pp. 809–874.

[4] L. Eriksson, Sub-unit translation spectral gaps via 2D column-profile Cauchy–Schwarz, additive-
    energy and 3-bucket coset stability beyond 1/4, exact determination λ∗q (d, 1) = cq (d, 0) for
    all prime powers q ≥ 7, and universal 1/(9q 2 ) breaking, AIRR Science Preprint Series
    ARR-2026-15RDBS4NMR8XE9M1, 2026.

[5] L. Eriksson, First sub-unit translation spectral constant on a non-prime field (C̄4 = 8/9 on Fn4 ),
    zero-exception C̄5 = 5/8, 1-line matching pair-hit stability to η0 = 249/1000 and 330/1000, and
    universal 7/(40q 2 ) bounds, AIRR Science Preprint Series ARR-2026-5WVW1BC9AM9QRTZS, 2026.

[6] L. Eriksson, Exact determination of λ∗5 (2, 1) = 96/125 and universal cubic factorial-moment
    Bernstein–Secant bounds, AIRR Science Preprint Series ARR-2026-3B4WPVV1XE93A81S and
    ARR-2026-0G0VDWMF4H96S9G5, 2026.

                                                                          13


Table 7: Exact rational Pure-Cubic ψθ (k) Bernstein certificates, Part II: (4, d ≥ 3) and F5 (29 pieces).
       Branch       [λA , λB ]                 c0                     c1         c2+     c2−     c3−         γ        θ

       (4, 3)     [71/25, 167/50]            149999/200000           −113/441    14/395     0    1/500     31/261   17/200
       (4, 3)     [167/50, 96/25]     177273625071/237785800000      −47/175     19/450     0    1/485     14/103   11/100
       (4, 3)     [96/25, 217/50]    3965185942811/5451187800000     −119/444    11/246     0    1/424     33/226     3/25
       (4, 3)    [217/50, 121/25]   13924808412709/59749708200000    −19/195     8/343      0     1/736    91/971     3/25
       (4, 3)    [121/25, 267/50]         −26300341/68200000         283/2687        0   2/2303 1/3000     61/2879  33/200
       (4, 3)    [267/50, 146/25]         −48400431/86200000          19/117         0    3/395     0         0        0
       (4, 3)         [146/25, 6]         −48400431/86200000          19/117         0    3/395     0         0       1/20
       (4, ≥4)    [71/25, 167/50]            149999/200000           −113/441    14/395     0    1/500     31/261   17/200
       (4, ≥4)    [167/50, 96/25]            149999/200000           −119/443     3/71      0    1/484     65/478   11/100
       (4, ≥4)    [96/25, 217/50]    3965185942811/5451187800000     −119/444    11/246     0    1/424     33/226     3/25
       (4, ≥4)   [217/50, 121/25]  44390883633517/195427546600000    −41/429     13/563     0    1/742     64/687     3/25
       (4, ≥4)   [121/25, 267/50]         −26300341/68200000         283/2687        0   2/2303 1/3000     61/2879  33/200
       (4, ≥4)   [267/50, 146/25]         −48400431/86200000          19/117         0    3/395     0         0     17/100
       (4, ≥4)        [146/25, 6]         −48400431/86200000          19/117         0    3/395     0          0       0
       (5, 3)       [19/5, 43/10]            399999/500000          −263/1260   25/1479     0    1/1500     63/859  23/500
       (5, 3)       [43/10, 24/5]            399999/500000           −73/321       1/42     0    1/1401     25/256  17/250
       (5, 3)       [24/5, 53/10]         267998811/594500000        −117/955   27/1495     0    1/1297   226/1463 41/500
       (5, 3)       [53/10, 29/5]        192997529/1235500000        −64/1333   46/4015     0    2/3525   167/1484 11/125
       (5, 3)       [29/5, 63/10]       −509503837/1918500000        282/4997    3/1195     0    1/3249   191/3849 31/250
       (5, 3)       [63/10, 13/2]        −81400449/224500000         389/4906        0   3/4720 1/5000     73/4757  77/500
       (5, ≥4)      [19/5, 43/10]            399999/500000          −247/1184   23/1364     0    1/1500      3/41   23/500
       (5, ≥4)      [43/10, 24/5] 4795435139684339/6019870330500000  −85/372     18/743     0    1/1352   102/1031   7/100
       (5, ≥4)      [24/5, 53/10]         204999097/451500000       −165/1343      1/56     0    1/1337   190/1239    2/25
       (5, ≥4)    [53/10, 113/20]         292498703/648500000        −109/889     3/166     0    1/1296   173/1120 41/500
       (5, ≥4)   [113/20, 143/25]         210998977/511500000        −28/249     7/409      0    1/1353     77/515  41/500
       (5, ≥4)     [143/25, 23/4]        780986599/6700500000       −514/13401 199/18680    0   10/18339 1587/14914 9/100
       (5, ≥4)       [23/4, 29/5]       −369003167/1583500000         68/1391    4/1297     0    1/3120   189/3428 29/250
       (5, ≥4)      [29/5, 63/10]       −297502223/1111500000        129/2264    9/3659     0    1/3267   239/4843 31/250
       (5, ≥4)      [63/10, 13/2]        −90125493/246500000          21/262         0   3/4376 1/5000     77/4957  77/500


 [7] L. Eriksson, Quotient-projection local L1 stability in Fnq , projected JBS cliffs, exact AG(d +
     1, 3) spectra for k = 6, 7, and universal 13/(48q 2 ) bounds, AIRR Science Preprint Series
     ARR-2026-1J5K8WQYFH8B49BC, 2026.

 [8] L. Eriksson, Two-dimensional fiber-profile duality and universal subspace-hitting thresholds
     beyond 11/(36q 2 ), AIRR Science Preprint Series ARR-2026-7DT0J5K0FF983VF5, 2026.

 [9] B. Green, A Szemerédi-type regularity lemma in abelian groups, with applications, Geom. Funct.
     Anal. 15 (2005), 340–376.

[10] R. E. Jamison, Covering finite fields with cosets of subspaces, J. Combin. Theory Ser. A 22
     (1977), 253–266.

[11] T. Sanders, On Roth’s theorem on progressions, Ann. of Math. 174 (2011), 619–636.


                                                                14
