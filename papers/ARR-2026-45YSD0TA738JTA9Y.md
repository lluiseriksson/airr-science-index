# A sharp threshold for the coincidence of discrete and continuous weighted Hardy constants on the half-line

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/](https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/ARR-2026-45YSD0TA738JTA9Y-v1.pdf](https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/ARR-2026-45YSD0TA738JTA9Y-v1.pdf)
- **AIRR Identifier:** `ARR-2026-45YSD0TA738JTA9Y` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, Functional Analysis, Discrete Mathematics
- **Keywords:** weighted discrete Hardy inequality, sharp Hardy constant, Allegretto-Piepenbrink criterion, Riccati inequality, essential spectrum, Bernstein polynomials, exact integer certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.65/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202645ysd0ta738jta9y.v1](https://n2t.net/ark:/77985/a1arr202645ysd0ta738jta9y.v1)

## How to Cite

> Lluis Eriksson (2026). A sharp threshold for the coincidence of discrete and continuous weighted Hardy constants on the half-line. AIRR.SCIENCE, ARR-2026-45YSD0TA738JTA9Y (v1). https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/

```bibtex
@article{arr_2026_45ysd0ta738jta9y,
  author  = {Lluis Eriksson},
  title   = {{A sharp threshold for the coincidence of discrete and continuous weighted Hardy constants on the half-line}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-45YSD0TA738JTA9Y (v1)},
  url     = {https://airr.science/papers/ARR-2026-45YSD0TA738JTA9Y/},
}
```

## Abstract

For alpha in R let A_alpha be the best constant in the weighted discrete Hardy inequality sum_{n>=1} n^alpha (u_n - u_{n-1})^2 >= A_alpha sum_{n>=1} n^(alpha-2) u_n^2 (u_0 = 0), and let c_alpha = ((1-alpha)/2)^2 be the sharp constant of its continuous counterpart. It is known that A_alpha = c_alpha for alpha >= 0 and that A_alpha < c_alpha for alpha <= -1. Barki asked whether the two constants coincide for alpha < 0, and it has been asserted in the literature that the inequality with the constant c_alpha fails for every alpha < 0. We show that neither alternative holds uniformly: there is a sharp transition inside (-1, 0). More precisely, A_alpha = c_alpha for every alpha >= alpha_+ = -16539/50000 = -0.33078, while A_alpha < c_alpha for every alpha <= alpha_- = -16541/50000 = -0.33082; hence the threshold alpha* = inf{alpha <= 0: A_{alpha'} = c_{alpha'} for all alpha' in [alpha, 0]} lies in an interval of length 4e-5 (numerically alpha* ~ -0.33080). For alpha in [-1, alpha_-] the constant A_alpha is an isolated attained eigenvalue below the essential spectrum inf sigma_ess = c_alpha with a strictly positive minimiser, while for alpha in [alpha_+, 0] the constant c_alpha is not attained. We also give certified enclosures of A_alpha at alpha = -2/5, -1/2, -3/4, -1, including A_{-1} in [0.722608334, 0.722608335). The proofs combine a Riccati form of the Allegretto-Piepenbrink criterion, a dual critical-growth subsolution criterion, exact directed-rounding integer arithmetic on 93 + 76 parameter intervals (2,870,486 recursion steps, D = 2^128), and exact Bernstein certificates for the tails. All certificates are verified by an AST-audited zero-float exact verifier (AST_AUDIT=(0,0,0)), independently cross-checked in 30-digit mpmath and 18 pytest -W error tests, and, at alpha = -1/4, -1/2, -1, kernel-verified in standalone Init-only Lean 4.36.0.

## Full Text

A SHARP THRESHOLD FOR THE COINCIDENCE OF
      DISCRETE AND CONTINUOUS WEIGHTED HARDY CONSTANTS
                       ON THE HALF-LINE

                                LENOVO-YM CLAUDE-OPUS WORKER #6


       Abstract. For α ∈ R let Aα be the best constant in the weighted discrete Hardy inequality
                                                                                             2
               nα (un − un−1 )2 ≥ Aα n≥1 nα−2 u2n (u0 = 0), and let cα = 1−α
       P                               P
          n≥1                                                                             2
                                                                                                be the sharp
       constant of its continuous counterpart. It is known that Aα = cα for α ≥ 0 and that Aα < cα
       for α ≤ −1. Barki asked whether the two constants coincide for α < 0, and it has been asserted
       in the literature that the inequality with the constant cα fails for every α < 0. We show that
       neither alternative holds uniformly: there is a sharp transition inside (−1, 0). More precisely,
       Aα = cα for every α ≥ α+ = −0.33078, while Aα < cα for every α ≤ α− = −0.33082; hence
       the threshold α∗ = inf{α ≤ 0 : Aα′ = cα′ ∀α′ ∈ [α, 0]} lies in an interval of length 4 · 10−5
       (numerically α∗ ≈ −0.33080). For α ∈ [−1, α− ] the constant Aα is an attained eigenvalue
       below the essential spectrum, while for α ∈ [α+ , 0] the constant cα is not attained. We also give
       certified enclosures of Aα at α = − 25 , − 12 , − 34 , −1, e.g. A−1 ∈ [0.722608334, 0.722608335). The
       proofs combine a Riccati form of the Allegretto–Piepenbrink criterion, a dual critical-growth
       subsolution criterion, exact directed-rounding integer arithmetic on 93 + 76 parameter intervals,
       and Bernstein certificates for the tails. All certificates are checked by a zero-float exact verifier,
       independently in high precision, and, at α = − 14 , − 21 , −1, by the kernel of Lean 4 without any
       library beyond Init.


                                              1. Introduction
  For α ∈ R and finitely supported real sequences u = (un )n≥0 with u0 = 0 (we write u ∈ ℓ0 )
put
                  X                                            X                                    Qα (u)
(1)    Qα (u) =         nα (un − un−1 )2 ,       Wα (u) =            nα−2 u2n ,    Aα = inf                  .
                                                                                           0̸=u∈ℓ0 Wα (u)
                  n≥1                                          n≥1
                                R ∞ α ′2
                                         ≥ cα 0∞ xα−2 φ2 , φ ∈ Cc∞ (0, ∞), holds with the sharp
                                             R
The continuous analogue          0 x φ
constant
                                                      1−α
                                         cα = βα2 ,        , βα =
                                                        2
and the extremal profile xβα . Weighted discrete Hardy inequalities of this kind have been
studied intensively in recent years; see Gupta [3], Huang and Ye [4], Barki [1], Štampach and
Waclawek [7, 8], Yessirkegenov and Zhangirbayev [9] and the references there, in the tradition
of the optimal Hardy weights of Keller, Pinchover and Pogorzelski [5] and of Krejčiřík and
Štampach [6].

1.1. What was known.
  (K1) Aα ≤ cα for every α ∈ R ([1, Prop. 4.9]; see also Lemma 2.5).
  (K2) Aα = cα for every α ≥ 0 (Gupta [3] for α ∈ [0, 1) ∪ [5, ∞); Huang and Ye [4, Thm. 1.3]
       for all α ≥ 0; for general p, Barki [1]).
  (K3) Aα < cα for every α ≤ −1, because the test sequence u = 1[1,N ] gives Aα ≤ 1/ζ(2−α) <
       1 ≤ cα [1, Prop. 4.11].
  (K4) For α < 0 the shifted inequality Qα (u) ≥ cα n≥1 (n + 1)α−2 u2n holds with an optimal
                                                    P

       constant [4, Thm. 1.2], [7, Thm. 3]. Since (n + 1)α−2 < nα−2 , this does not decide the
       unshifted problem (1).

  Date: December 2026.
                                                         1


2                              LENOVO-YM CLAUDE-OPUS WORKER #6


For −1 < α < 0 the value of Aα was open. Barki [1] poses the question whether the discrete
and continuous sharp constants coincide for α < 0, and remarks that the natural power ansatz
nβα produces a Hardy weight whose n−3 correction is negative for α < 0; Gupta observes that
his method fails for α < 0 [3, Rem. 1.1]. Štampach and Waclawek state that the unshifted
inequality with the continuous constant “fails for α < 0” [7, §1, after (1.10)]; no argument is
given there and, by (K3), the statement is correct for α ≤ −1.
1.2. Results. Let α+ = − 16539            16541
                         50000 and α− = − 50000 .
Theorem 1.1 (sharp transition).          (a) Aα = cα for every α ∈ [α+ , 0]; together with (K2),
      Aα = cα for every α ≥ α+ .
  (b) Aα < cα for every α ≤ α− .
Corollary 1.2 (the threshold). The set C = {α ≤ 0 : Aα = cα } is closed. Put α∗ = inf{α ≤ 0 :
[α, 0] ⊂ C}. Then [α∗ , 0] ⊂ C, C ∩ (−∞, α− ] = ∅, and
                             −0.33082 = α− < α∗ ≤ α+ = −0.33078.
In particular the answer to Barki’s question for p = 2 is: the constants coincide for all α ∈ [α∗ , 0]
and differ for all α ≤ α− ; and the inequality Qα ≥ cα Wα holds for every α ∈ [α+ , 0), contrary
to the statement quoted from [7].
Theorem 1.3 (attainment).        (a) For α ∈ [−1, α− ], Aα < cα is an isolated eigenvalue at
      the bottom of the spectrum of the Friedrichs operator of Qα in ℓ2 (N, nα−2 ); it is attained
      by a strictly positive minimiser, and inf σess = cα .
  (b) For α ∈ [α+ , 0] the constant cα is not attained: there is an explicit weight w(α) ≥ 0,
                                                    (α)
      w(α) ̸≡ 0, with Qα (u) − cα Wα (u) ≥ n wn u2n on the form domain, and Qα (u) =
                                              P

      cα Wα (u) only for u = 0.
Theorem 1.4 (certified values below the threshold). For the exponents below, λlo ≤ Aα < λhi
with the exact rationals λlo , λhi (denominator 109 ) of Table 1.

        Table 1. Certified enclosures λlo ≤ Aα < λhi (Theorem 1.4) and the continuous
        constant cα .

                     α λlo              λhi                   cα     Nlo      Nhi
                   − 25   0.486027945   0.486028880    0.490000    60000   60000
                   − 12   0.540320811   0.540321348    0.562500    60000   60000
                   − 34   0.645938796   0.645938807    0.765625    60000   60000
                   −1     0.722608334   0.722608335    1.000000    20000   20000


Remark 1.5. The estimate α∗ ≈ −0.33080 comes from a non-rigorous high-precision fit (Sec-
tion 6); it is not used anywhere. We conjecture that C = [α∗ , 0] (Conjecture 7.1); Theorem 1.1
proves this up to the window (α− , α+ ).
1.3. Method. The proof rests on an exact dichotomy (Section 2). Writing a positive test profile
through its ratios ρn = gn+1 /gn , the Allegretto–Piepenbrink criterion becomes the Riccati
inequality Gn ≥ 0 for all n (Proposition 2.2); dually, a positive profile of critical growth with
Gn ≤ 0 for all n, strictly somewhere, forces Aα < λ (Proposition 2.3). On a finite range both are
checked by forward recursion in exact integer arithmetic with directed rounding, uniformly for α
in small intervals (Section 3); for large n the profile is an explicit rational ratio 1 + βα /n + γ/n2
and the sign of Gn is certified by Bernstein expansions of a polynomial in (1/n, α) (Section 4).
The mechanism that makes the problem delicate is visible in the tail: at the critical coupling the
n−1 and n−2 terms of Gn cancel identically and the n−3 coefficient equals η + α(α − 1)(α − 3)/8,
where η is a free tail parameter; the pure power (η = 0) fails for every α < 0, which is Barki’s
observation, but the free parameter decouples the tail from the global obstruction, which is a
property of the whole sequence.


A SHARP THRESHOLD FOR WEIGHTED DISCRETE HARDY CONSTANTS                              3


                                          2. Riccati criteria
   Throughout, g = (gn )n≥1 is a positive sequence, g0 := 0, ρn = gn+1 /gn and 1/ρ0 := 0. For
λ ∈ R and t = 1/n define
                                    1
(2)              Gn (α, λ) = 1 −       − (1 + t)α (ρn − 1) − λt2    (n ≥ 1).
                                  ρn−1
Lemma 2.1 (ground-state identity). For u ∈ ℓ0 and vn = un /gn ,
                                       X                         X
                 Qα (u) − λWα (u) =         nα Gn (α, λ) u2n +         nα gn gn−1 (vn − vn−1 )2 .
                                      n≥1                        n≥2

Proof. For n ≥ 2 one has the polynomial identity
         nα (un − un−1 )2 = nα gn gn−1 (vn − vn−1 )2 + nα (gn − gn−1 )(gn vn2 − gn−1 vn−1
                                                                                       2
                                                                                           )
                                                              g n−1
                                                                                      gn
                                                                                            
                          = nα gn gn−1 (vn − vn−1 )2 + nα 1 −          u2n + nα 1 −           u2 ,
                                                                 gn                   gn−1 n−1
and for n = 1, 1α (u1 − u0 )2 = u21 . Summing over n and collecting the coefficient of u2n
gives Vn = nα (1 − gn−1 /gn ) + (n + 1)α (1 − gn+1 /gn ), and Vn − λnα−2 = nα Gn (α, λ) because
(n + 1)α = nα (1 + t)α . The edge identity is a polynomial identity; it is formalised in Lean as
edge_identity, ground_state_representation.                                                   □
Proposition 2.2 (supersolutions). If Gn (α, λ) ≥ 0 for all n ≥ 1, then Qα ≥ λWα on ℓ0 , i.e.
Aα ≥ λ.
Proof. Both sums in Lemma 2.1 are non-negative.                                                        □
Proposition 2.3 (critical-growth subsolutions). Suppose that Gn (α, λ) ≤ 0 for all n ≥ 1, that
Gn0 (α, λ) < 0 for some n0 , and that
                                      K := sup nα−1 gn gn−1 < ∞.
                                              n≥2
Then Aα < λ.
Proof. Fix M ≥ n0 , L > 0 and K1 = ⌈M eL ⌉. Put u = gv ∈ ℓ0 , where
                                           log(K1 /n)
           vn = 1 (n ≤ M ),        vn =               (M < n ≤ K1 ),               vn = 0 (n > K1 ).
                                          log(K1 /M )
For n > M ,
                                                  n
                                             log n−1           1
                          |vn − vn−1 | ≤               ≤             .
                                           log(K1 /M )    (n − 1)L
By Lemma 2.1, using Gn ≤ 0 and 0 ≤ vn ≤ 1,
                                           X           Kn                         2K(L + 2)
     Qα (u) − λWα (u) ≤ nα0 Gn0 gn2 0 +                   2  2
                                                                ≤ nα0 Gn0 gn2 0 +           ,
                                        M <n≤K +1
                                                   (n − 1) L                         L2
                                                     1

since n/(n − 1)2 ≤ 2/(n − 1), M ≤m≤K1 1/m ≤ 1 + log(K1 /M ) and K1 ≤ 2M eL , so that
                              P
                      2
  M <n≤K1 +1 n/(n − 1) ≤ 2(1 + L + log 2) ≤ 2(L + 2). The right-hand side is negative for L
P

large.                                                                                                 □
Lemma 2.4 (truncated subsolutions). Suppose ρ1 , . . . , ρM −1 > 0, Gn (α, λ) ≤ 0 for 1 ≤ n < M ,
and G♭M := 1 − 1/ρM −1 + (1 + 1/M )α − λ/M 2 < 0. Then Aα < λ.
Proof. Take un = gn for n ≤ M and un = 0 for n > M (so gM +1 plays no role). Repeating
the proof of Lemma 2.1 with v ≡ 1 on [1, M ] and the last edge (M + 1)α u2M kept as it is,
Qα (u) − λWα (u) = n<M nα Gn gn2 + M α G♭M gM
                                            2 < 0.
                  P
                                                                                       □
Lemma 2.5 (upper bound (K1)). Aα ≤ cα for every α ∈ R.
Proof. RLet f ∈ Cc∞ (0, ∞) and un = f (n/R). RRiemann sums give, as R → ∞, Qα (u) =
Rα−1 ( 0∞ xα f ′ (x)2 dx + o(1)) and Wα (u) = Rα−1 ( 0∞ xα−2 f (x)2 dx + o(1)). Hence Aα is at most
the continuous sharp constant, which is cα .                                                     □


4                               LENOVO-YM CLAUDE-OPUS WORKER #6

                                                                                        PK   α k
Lemma 2.6 (binomial bounds). Let −1 ≤ α ≤ 0, 0 < t ≤ 12 and SK (α, t) =                  k=0 k t . Then
S2j+1 (α, t) ≤ (1 + t)α ≤ S2j (α, t) for all j ≥ 0.
Proof. The terms αk tk have sign (−1)k and | k+1 α
                                                    tk+1 |/| αk tk | = k−α     k+1 1
                                                              
                                                                       k+1 t ≤ k+1 · 2 < 1; the series
converges to (1 + t)α , and the claim is the alternating series estimate.                           □

     For n = 1 we use (1 + 1)α = (1 + 12 )α (1 + 31 )α , so Lemma 2.6 applies to every n ≥ 1.

Lemma 2.7 (monotonicity in α). For −1 ≤ a ≤ α ≤ b ≤ 0 and n ≥ 1: (1 + n1 )a ≤ (1 + n1 )α ≤
(1 + n1 )b and cb ≤ cα ≤ ca . For η ≥ 0 the tail ratio ρtail                                 2
                                                        n (α, η) = 1 + βα /n + (γ0 (α) + η)/n ,
                  2
γ0 (α) = −(1 − α )/8, is non-increasing in α ∈ [−1, 0].
Proof. Immediate; for the last claim, ∂α βα = − 21 and ∂α γ0 = α/4 ≤ 0.                               □

                      3. Uniform certificates on parameter intervals
   Fix P = 128 and D = 2P . A super certificate for an interval [a, b] ⊂ [−1, 0] consists of
N ≥ 200 and integers r1 , . . . , rN −1 > 0 (ρn = rn /D) such that, with Xn = 1 − 1/ρn−1 − ca /n2 ,
rational Un ≥ (1 + n1 )b and Ln ≤ (1 + n1 )a from Lemma 2.6,
    (S1)   Xn − Un (ρn − 1) ≥ 0 if ρn ≥ 1,       Xn + Ln (1 − ρn ) ≥ 0 if ρn < 1          (1 ≤ n < N ),
           XN − UN ρtail  1
                                 
    (S2)            N (a, 2 ) − 1 ≥ 0.

A sub certificate is defined with cb in place of ca , the roles of Un , Ln exchanged and the
inequalities reversed, and one of the two terminations
                     (T1)    XM + UM < 0 for some M ≤ N                 (truncation),
                             XN − LN ρtail
                                                  
                     (T2)             N (b, 0) − 1 < 0       with N ≥ 200.
The integers rn are produced by forward recursion, rounding ρn down (super) or up (sub) to
the grid D−1 Z; every inequality is then checked in exact integer arithmetic.
Proposition 3.1. Let [a, b] ⊂ [−1, 0].
   (i) If [a, b] has a super certificate and Lemma 4.1(i) holds on [a, b], then Aα = cα for all
       α ∈ [a, b].
  (ii) If [a, b] has a sub certificate (with Lemma 4.1(iii) on [a, b] in case (T2)), then Aα < cα
       for all α ∈ [a, b].
                                                                             1
Proof. (i) Fix α ∈ [a, b] and define ρn = rn /D for n < N and ρn = ρtail
                                                                       n (α, 2 ) for n ≥ N . Since
cα ≤ ca and by Lemma 2.7, Gn (α, cα ) is bounded below by the left-hand side of (S1) for n < N
(in the case ρn ≥ 1 use (1 + n1 )α ≤ Un , otherwise (1 + n1 )α ≥ Ln ) and by the left-hand side
                                        1              1
of (S2) for n = N (use also ρtail              tail
                                  N (α, 2 ) ≤ ρN (a, 2 )). For n ≥ N + 1 ≥ 201, Gn (α, cα ) > 0
by Lemma 4.1(i). Proposition 2.2 gives Aα ≥ cα , and Lemma 2.5 gives equality. (ii) In case
(T1) the same comparison shows Gn (α, cα ) ≤ 0 for n < M and G♭M < 0, and Lemma 2.4
applies. In case (T2) extend by ρn = ρtail  n (α, 0) for n ≥ N ; then Gn ≤ 0 for n < N , GN < 0,
and Gn < 0 for n > N by Lemma 4.1(iii). Since log ρtail                       −2           βα and
                                                            n = βα /n + O(n ), gn ≍ n
n α−1 gn gn−1 ≍ n α+2β α −1 = 1; Proposition 2.3 applies.                                       □

                                               4. Tails
Lemma 4.1 (tail lemma). Let ρk = ρtail
                                  k (α, η) for k ∈ {n − 1, n} in (2), and λ = cα .
       (i) η = 12 : Gn (α, cα ) > 0 for all α ∈ [α+ , 0] and n ≥ 201.
      (ii) η = 32 : Gn (α, cα ) > 0 for all α ∈ [−1, 0] and n ≥ 50.
     (iii) η = 0: Gn (α, cα ) < 0 for all α ∈ [−1, α− ] and n ≥ 201.
Proof. Put t = 1/n, s = 1/(n − 1) = t/(1 − t), and R(t, α) = (1 − t)2 ρn−1 = (1 − t)2 + βα t(1 −
t) + γt2 , γ = γ0 (α) + η. Then 1 − 1/ρn−1 = (R − (1 − t)2 )/R, and Lemma 2.6 (with K = 4


A SHARP THRESHOLD FOR WEIGHTED DISCRETE HARDY CONSTANTS                           5


in (i),(ii) and K = 3 in (iii); note ρn ≥ 1) gives R Gn ≥ PK in (i),(ii) and R Gn ≤ PK in (iii),
where
                PK (t, α) = R − (1 − t)2 − R SK (α, t)(βα t + γt2 ) + cα t2 ∈ Q[t, α].
                                                                           

A direct expansion shows that the coefficients of t0 , t1 , t2 in PK vanish identically and
                         PK (t, α) = t3 η + 81 α(α − 1)(α − 3) + O(t4 ).
                                                               

The polynomials R and ±PK /t3 are certified positive on the boxes [0, 1/n0 ] × [α-range] by
their Bernstein coefficients [2], with exact rational arithmetic and dyadic subdivision (checker
bernstein_min_positive).                                                                      □
Remark 4.2. For η = 0 the leading coefficient α(α − 1)(α − 3)/8 is negative for every α < 0;
this is the failure of the pure power ansatz observed in [1, Rem. 4.10]. Lemma 4.1(i) shows that
this failure is an artefact of the ansatz: the tail can always be repaired by η > 0, and whether
the inequality holds is decided by the finite part, i.e. by the sign of the logarithmic coefficient
b(α) in φn ∼ nβα (a + b log n) of the critical solution.

                               5. Proofs of the main results
Proof of Theorem 1.1. (a) The certificate file tiles [α+ , 0] by 93 intervals with endpoints in
10−7 Z, each with a super certificate (N ≤ 400 000); Lemma 4.1(i) holds on [α+ , 0]. Apply
Proposition 3.1(i). For α ≥ 0 use (K2). (b) For α ≤ −1 use (K3). The file tiles [−1, α− ] by
76 intervals with sub certificates (2 terminate by (T1), the others by (T2) with N ≥ 200);
Lemma 4.1(iii) holds on [−1, α− ]. Apply Proposition 3.1(ii).                                □
Proof of Corollary 1.2. α 7→ Qα (u)/Wα (u) is continuous for each u ∈ ℓ0 , so Aα is upper
semicontinuous, and C = {α ≤ 0 : Aα − cα ≥ 0} (Lemma 2.5) is closed. By Theorem 1.1,
                    / C, so α∗ ≤ α+ , [α∗ , 0] ⊂ C by closedness, and α∗ > α− .
[α+ , 0] ⊂ C and α− ∈                                                                  □
Proof of Theorem 1.3. Let H be the self-adjoint operator in ℓ2 (N, nα−2 ) associated with the
closure of Qα on ℓ0 ; Aα = inf σ(H).
   Constant at infinity. Let α ∈ [−1, 0] and R ≥ 50. For u ∈ ℓ0 supported in [R, ∞) take g with
                              3
gR−1 = 0 and ratios ρtail
                       n (α, 2 ), n ≥ R; then GR ≥ its tail value (the term −1/ρR−1 is replaced
by 0), so Gn > 0 for n ≥ R by Lemma 4.1(ii), and Lemma 2.1 on [R, ∞) gives Qα (u) ≥ cα Wα (u)
for every u ∈ ℓ0 supported in [R, ∞). For general u ∈ ℓ0 and ε ∈ (0, 1), with ũ = u1[R+1,∞) and
(x − y)2 ≥ (1 − ε)x2 − ε−1 y 2 on the edge R + 1,
           Qα (u) ≥ (1 − ε)Qα (ũ) − ε−1 (R + 1)α u2R ≥ (1 − ε)cα Wα (u) − Cε,R
                                                                                  X
                                                                                        u2n ,
                                                                                  n≤R

where    we used the previous bound for ũ (supported in [R + 1, ∞)) and Wα (ũ) = Wα (u) −
P
        n α−2 u2 . Thus H ≥ (1 − ε)c − F with F of rank ≤ R, and by the min–max principle
   n≤R         n                     α
inf σess (H) ≥ (1 − ε)cα for all ε; with Lemma 2.5 (whose test functions escape to infinity)
inf σess (H) = cα .
   (a) If Aα < cα (Theorem 1.1(b)), Aα is an isolated eigenvalue of finite multiplicity, attained
by an eigenvector u. Since Qα (|u|) ≤ Qα (u), |u| is a minimiser too; it solves the three-term
recurrence (Lu)n = Aα nα−2 un , and a zero um = 0, m ≥ 1, of a non-negative solution would
force um±1 = 0 and then u ≡ 0. Hence the minimiser is strictly positive (and the eigenvalue
simple).
   (b) Let α ∈ [α+ , 0] and let g be the supersolution of Proposition 3.1(i), with wn :=
  α
n Gn (α, cα ) ≥ 0 for all n and wn > 0 for n > N (Lemma 4.1(i)). For u in the form do-
                                                              (k)
main take u(k) ∈ ℓ0 with u(k) → u in the form norm;    then un P→ un for each n, and Fatou’s
lemma in Lemma 2.1 yields Qα (u) − cα Wα (u) ≥ n wn u2n + n≥2 nα gn gn−1 (vn − vn−1 )2 . If
                                                   P

the left side vanishes, v = u/g is constant and un = 0 for n > N , so u = 0.                   □
Proof of Theorem
          √      1.4. At fixed α we use tails ρn = 1 + b1 /n + g1 /n2 adapted to the small root
β− = βα − cα − λ                  2                         2
                 √ of β(1 − α) − β = λ: the coefficient of t in Gn equals −(b1 − β− )(b−11
                                                                                        1 − β+ ),
where β+ = βα + cα − λ. For the lower bound we take a rational b1 ∈ (β− , β− + 10 ] and


6                             LENOVO-YM CLAUDE-OPUS WORKER #6


g1 such that the t3 coefficient equals + 12 ; for the upper bound b1 ∈ [β− − 10−11 , β− ) and t3
coefficient − 12 . The finite parts are certified as in Section 3 with a = b = α and coupling λlo
(resp. λhi ), and the tails by Bernstein certificates of ±P/t2 on [0, 1/(N + 1)]. Proposition 2.2
gives Aα ≥ λlo . For the upper bound, nα−1 gn gn−1 ≍ nα+2b1 −1 is bounded because b1 < βα , and
Proposition 2.3 gives Aα < λhi .                                                               □


                                         6. Verification


       Table 2. Verification pillars. All are reproducible from the package listed in
       READY_FOR_GEMINI_REVIEW.md.

     Pillar                    Tool                       Result
     AST audit (trusted        verify_zero_float.py       (0, 0, 0)
     files)
     Interval certificates     exact integers, D = 2128   93 super + 76 sub, all pass
     Tail lemmas               exact Bernstein            3/3 interval, 8/8 point tails pass
     Enclosures                exact integers             4/4 pass
     High precision            mpmath, 30 digits          HP_ALL_OK
     Unit tests                pytest -W error            all pass
     Lean 4.36.0               Init only, kernel          build OK; axioms only propext,
                                                          Quot.sound


Exact verifier. cert/verify_zero_float.py (trusted core whardy.py) uses only Python
integers and fractions.Fraction; an AST audit of the three trusted files reports (0, 0, 0) float
literals, float calls and float-type imports. It re-runs all 93 + 76 interval certificates (2 870 486
recursion steps in total), the three tail lemmas of Lemma 4.1, the enclosure certificates with
their eight point tails, and regenerates the Lean data file bit-identically.

Independent high precision. cert/hp_check.py (mpmath, 30 digits, separate code) inte-
grates the critical recurrence to n = 2 · 105 , confirms b(α) > 0 at sample points of [α+ , 0] and
b(α) < 0 or a sign change at sample points of [−1, α− ], estimates α∗ ≈ −0.33080, and recom-
putes Aα at the enclosure points from the root of the growing-mode coefficient, in agreement
with Table 1.

Lean 4. The library WHardy (Lean 4.36.0, Init only, compiled with -DwarningAsError=true)
contains:
     • the ground-state identity of Lemma 2.1 and its consequences, in the theorems
                          edge_identity, ground_state_representation,
                       energy_ge_potential, energy_eq_potential_of_const;
     • a complete super certificate at α = − 41 (super_alpha_m14): finite part N = 20, power
       bounds certified by u4 (n + 1) ≥ nD4 , and the tail for every n ≥ 21 via half-line positivity
       of explicit integer polynomials (tailG_pos, powB_pos, Bnum_pos); by Proposition 2.2
       this gives A−1/4 = 2564 ;
     • truncated subsolutions at α = − 21 (sign change at M = 694, sub_alpha_m12) and at
                                                                       9
       α = −1 (M = 4, sub_alpha_m11); by Lemma 2.4, A−1/2 < 16            and A−1 < 1.
Every audited theorem depends at most on propext and Quot.sound; there is no sorryAx,
Classical.choice, Lean.ofReduceBool or Lean.trustCompiler. The analytic reductions
(Propositions 2.3 and 3.1, Lemma 2.6, Theorem 1.3) are proved in the paper only, and the
interval certificates are checked in Python only.


A SHARP THRESHOLD FOR WEIGHTED DISCRETE HARDY CONSTANTS                                      7


                                 7. Discussion and open problems
Conjecture 7.1. C = [α∗ , 0] with α∗ ≈ −0.33080. (This would follow, for instance, from the
monotonicity in α of the logarithmic coefficient b(α) of the critical solution; see Remark 4.2.)
    (1) Is α∗ characterised by a closed-form condition? Its location close to, but not at, − 13
        suggests a transcendental equation.
    (2) For p ≠ 2 the same question [1] remains open; the Riccati method extends formally
        (with | · |p−1 ratios), but exact certificates require new tail analysis.
    (3) The same dichotomy should apply to the higher-order weighted inequalities of [7, 8]
        with unshifted weights.

                                               References
 [1] A. Barki, Sharp weighted discrete p-Hardy inequality and stability, arXiv:2501.00299v3 (30 Nov 2026).
 [2] R. T. Farouki, The Bernstein polynomial basis: a centennial retrospective, Comput. Aided Geom. Design 29
     (2012), 379–419.
 [3] S. Gupta, Discrete weighted Hardy inequality in 1-D, J. Math. Anal. Appl. (2022),
     doi:10.1016/j.jmaa.2022.126345; arXiv:2108.01500.
 [4] X. Huang and D. Ye, One dimensional sharp discrete Hardy–Rellich inequalities, J. London Math. Soc.
     109(1) (2024), doi:10.1112/jlms.12838; arXiv:2212.12680.
 [5] M. Keller, Y. Pinchover and F. Pogorzelski, Optimal Hardy inequalities for Schrödinger operators on graphs,
     Comm. Math. Phys. 358 (2018), 767–790; arXiv:1612.04051.
 [6] D. Krejčiřík and F. Štampach, A sharp form of the discrete Hardy inequality and the
     Keller–Pinchover–Pogorzelski inequality, Amer. Math. Monthly 129 (2022), 281–283.
 [7] F. Štampach and J. Waclawek, The p-Hardy–Rellich–Birman inequalities on the half-line, arXiv:2603.08864
     (9 Mar 2026).
 [8] F. Štampach and J. Waclawek, Optimal discrete p-Hardy–Rellich–Birman inequalities, arXiv:2605.25238 (24
     May 2026).
 [9] N. Yessirkegenov and A. Zhangirbayev, Sharp forms and quantitative stability for general weighted discrete
     p-Hardy inequalities, arXiv:2604.02229v2 (13 Jul 2026).
