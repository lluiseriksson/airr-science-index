# Sharp Quartic and Cubic Sobolev Inequalities, Uniform Quantitative Stability, and the (n, q) Spectral-Gap Phase Diagram on Finite Cycles

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/](https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/ARR-2026-4FAJZ921EK97MRQT-v1.pdf](https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/ARR-2026-4FAJZ921EK97MRQT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FAJZ921EK97MRQT` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis
- **Keywords:** q-Sobolev inequality, quartic Sobolev inequality, cubic Sobolev inequality, discrete Onofri inequality, finite cycles, quantitative stability, Chebyshev polynomials, sum of squares, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.04/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fajz921ek97mrqt.v1](https://n2t.net/ark:/77985/a1arr20264fajz921ek97mrqt.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Quartic and Cubic Sobolev Inequalities, Uniform Quantitative Stability, and the (n, q) Spectral-Gap Phase Diagram on Finite Cycles. AIRR.SCIENCE, ARR-2026-4FAJZ921EK97MRQT (v1). https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/

```bibtex
@article{arr_2026_4fajz921ek97mrqt,
  author  = {Lluis Eriksson},
  title   = {{Sharp Quartic and Cubic Sobolev Inequalities, Uniform Quantitative Stability, and the (n, q) Spectral-Gap Phase Diagram on Finite Cycles}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FAJZ921EK97MRQT (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/},
}
```

## Abstract

We determine the sharp quartic (q = 4) q-Sobolev constant together with uniform n-independent quantitative stability on all finite cycles C_n = Z/nZ with n >= 5, give an independent dimension-free rational sum-of-squares (SOS) and constructive Lean 4.36.0 proof of the sharp cubic (q = 3) Sobolev inequality for all n >= 4, and chart the exact (n, q) spectral-gap phase diagram across q in (0, infinity], including the q -> infinity Discrete Onofri limit. Building on Frank and Ivanisvili (arXiv:2605.29035, 2026), who resolved the sharp logarithmic Sobolev inequality (q = 2) on C_n (n >= 4) via an optimal cubic Sobolev inequality, we introduce an exact closed-form Chebyshev spectral sum identity S(n):= sum_{k=2}^{n-2} (w_k^(n) - 3)^{-1} = 1 - 1/(4 cos^2(pi/n)) < 3/4 for all n >= 5, controlling the L-infinity norm of all higher Fourier modes simultaneously without case-splitting on n. We prove: (1) For every n >= 5 and real f = a_0 + g_1 + g_2 on C_n, (||f||_2^2 + (2/lambda_n) E_n(f,f))^2 - ||f||_4^4 >= (1/50) a_0^2 Y^2 + (1/200)(||g_1||_2^4 + Y^4), establishing gamma_4(C_n) = lambda_n for all n >= 5 with equality iff f is constant; (2) gamma_3(C_n) = lambda_n for all n >= 4 via an explicit positive-monomial polynomial identity on C_4 and a two-quadratic rational SOS decomposition for all n >= 5; (3) Exact fourth-order local bifurcation thresholds Q_max(4, q) = (q - 1)(q - 3)/6 and Q_max(n, q) = -(q - 1)[(rho_n - 2)q + rho_n]/(8(rho_n - 1)) (n >= 5), proving the universal failure wall q_-(n) = 1 for all n >= 3, complete exact C_3 constants gamma_1(C_3) = 3/2, gamma_2(C_3) = 1/ln 2, gamma_3(C_3) ~ 1.423661051 (unique positive root of 4 g^3 - 6 g - 3 = 0), gamma_4(C_3) = sqrt(2), and Discrete Onofri constant gamma_inf(C_3) = 2 ln 2, together with the exact C_4 phase transition at q_+(4) = 3 where K_4 = 1/gamma_4(C_4) ~ 1.0044167688 is the unique root in (1, 2) of 432 K^5 - 504 K^3 - 56 K^2 + 131 K - 6 = 0 (certified by rational witness and global SOS upper bound at K_+ = 50221/50000) and gamma_inf(C_4) < 10000/10410 < 1. All computational inequalities are independently verified by a pure-stdlib zero-float exact-Q verifier (12/12 certificates including 4 adversarial red controls, AST=(0,0,0,0,0), 62/62 pytest -W error checks) and constructively formalized in pure Init-only Lean 4.36.0 (81/81 theorems, -DwarningAsError=true, 0 sorry, 0 Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-4FAJZ921EK97MRQT Functional Analysis [v1] 13 Dec 2026


                                                                                       Sharp Quartic and Cubic Sobolev Inequalities,
                                                                                        Uniform Quantitative Stability, and the (n, q)
                                                                                       Spectral-Gap Phase Diagram on Finite Cycles
                                                                                                                                Lluis Eriksson∗

                                                                                                                               December 2026


                                                                                                                                   Abstract
                                                                                          We determine the sharp quartic (q = 4) q-Sobolev constant together with uniform
                                                                                      n-independent quantitative stability on all finite cycles Cn = Z/nZ with n ≥ 5, give an
                                                                                      independent dimension-free rational sum-of-squares (SOS) and constructive Lean 4 proof
                                                                                      of the sharp cubic (q = 3) Sobolev inequality for all n ≥ 4, and chart the exact (n, q)
                                                                                      spectral-gap phase diagram across q ∈ (0, ∞], including the q → ∞ Discrete Onofri limit.
                                                                                      Building on the recent breakthrough of Frank and Ivanisvili (arXiv:2605.29035, 2026), who
                                                                                      resolved the sharp logarithmic Sobolev inequality (q = 2) on Cn (n ≥ 4) via an optimal cubic
                                                                                      Sobolev inequality, our approach introduces an exact closed-form Chebyshev spectral sum
                                                                                      identity
                                                                                                                n−2
                                                                                                                X       1                 1        3
                                                                                                       S(n) :=               =1−                 <       (n ≥ 5),
                                                                                                                      (n)
                                                                                                                    w −3            4 cos2 (π/n)   4
                                                                                                                   k=2   k
                                                                                              (n)          (n)  (n)
                                                                                      where wk = 1 + 2λk /λ1 are the normalized spectral weights of the discrete Laplacian
                                                                                      on Cn . This identity controls the L∞ norm of all higher Fourier modes simultaneously for
                                                                                      every n ≥ 5 without case-splitting on n, reducing both the quartic (q = 4) and cubic (q = 3)
                                                                                      Sobolev inequalities to dimension-free rational SOS problems in three nonnegative spectral
                                                                                      amplitudes. We establish four main results:
                                                                                        1. Exact Chebyshev spectral sum (n ≥ 5): S(n) = 1 − 4 cos21(π/n) = 34 − 14 tan2 (π/n) <
                                                                                           4.
                                                                                           3

                                                                                        2. Sharp quartic Sobolev and uniform stability (q = 4, n ≥ 5): For every n ≥ 5 and
                                                                                           every real f = a0 + g1 + g2 : Cn → R,
                                                                                                                              2
                                                                                                                  2                        1 2 2     1
                                                                                                       
                                                                                                         ∥f ∥2 +
                                                                                                             2
                                                                                                                    En (f, f ) − ∥f ∥44 ≥    a0 Y +     ∥g1 ∥42 + Y 4 ,
                                                                                                                                                                     
                                                                                                                 λn                       50        200
                                                                                           yielding γ4 (Cn ) = λn for all n ≥ 5, with equality if and only if f is constant.
                                                                                        3. Unified constructive cubic Sobolev (q = 3, n ≥ 4): γ3 (Cn ) = λn for all n ≥ 4,
                                                                                           proved for n ≥ 5 via a two-quadratic rational SOS decomposition and for n = 4 via an
                                                                                           explicit polynomial identity with positive monomials.
                                                                                        4. Exact bifurcation walls and small-cycle constants: For every n ≥ 3 and q ∈
                                                                                           (0, 1), γq (Cn ) < λn strictly. On C3 , sharpness holds solely at q = 1 (q+ (3) = 1),
                                                                                           with exact global constants γ1 (C3 ) = 3/2, γ2 (C3 ) √ = 1/ ln 2, γ3 (C3 ) ≈ 1.423661051
                                                                                           (unique positive root of 4γ 3 − 6γ − 3 = 0), γ4 (C3 ) = 2, and Discrete Onofri constant
                                                                                           γ∞ (C3 ) = 2 ln 2. On C4 , sharpness holds on [1, 2] ∪ {3} and fails strictly for every
                                                                                           q > 3 (q+ (4) = 3), where K4 = 1/γ4 (C4 ) ≈ 1.0044167688 is the unique root in (1, 2) of
                                                                                           432K 5 − 504K 3 − 56K 2 + 131K − 6 = 0 and γ∞ (C4 ) < 10000/10410 < 1.
                                                                                   ∗
                                                                                     Independent researcher; correspondence: editor@airr.science. Prepared with AI-assisted mathematical
                                                                                exploration, exact symbolic certificate generation, and Lean 4 formalization via Google Antigravity; all analytical
                                                                                proofs, exact rational certificates, and machine-checked Lean theorems have been audited independently by the
                                                                                author, who bears full responsibility for all claims.


                                                                                                                                        1


Every polynomial SOS certificate, algebraic inequality, and witness bound is independently
      verified by a pure-stdlib zero-float exact rational verifier (12/12 certificates including 4
      adversarial red controls; 62/62 pytest -W error checks) and constructively formalized
      in pure-Init Lean 4.36.0 (81/81 theorems, -DwarningAsError=true, zero sorry, zero
      Classical.choice).


Contents
1 Introduction and Main Results                                                                       2
  1.1 Discrete q-Sobolev inequalities and the Discrete Onofri limit . . . . . . . . . . . .           2
  1.2 Background and motivation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .           3
  1.3 Main theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         4

2 Exact Chebyshev Spectral Sum Identity                                                               6

3 Sharp Quartic Sobolev Inequality and Uniform Stability                                               7
  3.1 Exact Fourier-weighted moment bounds . . . . . . . . . . . . . . . . . . . . . . .               8
  3.2 Quadratic completion and universal rational SOS certification . . . . . . . . . . .              9

4 Constructive Sharp Cubic Sobolev Inequality for All n ≥ 4                                  10
  4.1 The case n = 4: an explicit algebraic identity . . . . . . . . . . . . . . . . . . . . 11
  4.2 The case n ≥ 5: two-quadratic rational SOS reduction . . . . . . . . . . . . . . . 11

5 Local Bifurcation Theory and Exact Small-Cycle Constants                                            12
  5.1 Universal lower wall and fourth-order local bifurcation (Parts (a)–(b)) . . . . . .             12
  5.2 Complete sharp table on C3 (Part (c)) . . . . . . . . . . . . . . . . . . . . . . . .           13
  5.3 Exact quartic and Discrete Onofri failure on C4 (Part (d)) . . . . . . . . . . . . .            15

6 Three-Layer Verification Architecture and Cryptographic Audit Ledger                                16
  6.1 Explicit scope of each verification layer . . . . . . . . . . . . . . . . . . . . . . . .       17
  6.2 Layer 1: Zero-float exact-Q verifier and adversarial pytest suite . . . . . . . . . .           17
  6.3 Layer 2: Constructive pure-Init Lean 4.36.0 formalization . . . . . . . . . . . . .             17
  6.4 Cryptographic artifact ledger (SHA-256) . . . . . . . . . . . . . . . . . . . . . . .           18


1     Introduction and Main Results
1.1   Discrete q-Sobolev inequalities and the Discrete Onofri limit
Let Cn = Z/nZ (n ≥ 3) be the finite cycle of length n equipped with the uniform probability
measure µn ({j}) = 1/n, expectation E[f ] = n1 j=0 f (j), and Lq -norms ∥f ∥q = (E[|f |q ])1/q for
                                              Pn−1

q ∈ (0, ∞). Let Ln denote the normalized discrete Laplacian
                                                     1
                            (Ln f )(j) = f (j) −       f (j + 1) + f (j − 1) ,
                                                                            
                                                     2
with associated Dirichlet form
                                                              1 n−1                  2
                        En (f, f ) = ⟨f, Ln f ⟩µn =                 f (j + 1) − f (j) .
                                                                X
                                                             2n j=0

Using the unitary discrete Fourier transform fˆ(k) = n1 j=0
                                                        n−1
                                                            f (j)e−2πijk/n (k ∈ {0, 1, . . . , n − 1}),
                                                                       P

Parseval’s identity reads ∥f ∥2 = n−1 |fˆ(k)|2 and En (f, f ) = n−1 λ |fˆ(k)|2 , where the
                                     P                             P       (n)
                                 2         k=0                                        k=0    k
eigenvalues of Ln are
                                     2πk                         πk
                                                                
                   (n)
                  λk = 1 − cos                 = 2 sin   2
                                                                    ,      k = 0, 1, . . . , n − 1.
                                      n                          n

                                                             2


(n)
The spectral gap (Poincaré constant) of Cn is λn := λ1            = 2 sin2 (π/n).
Definition 1 (Sharp q-Sobolev and Discrete Onofri constants). For n ≥ 3 and q ∈ (0, ∞) \ {2},
the sharp q-Sobolev constant γq (Cn ) is the largest constant γ ≥ 0 such that
                        ∥f ∥2q − ∥f ∥22   1
                                        ≤ En (f, f )        for all f : Cn → R.                       (1)
                            q−2          γ
At q = 2, taking the limit q → 2 gives the sharp logarithmic Sobolev constant γ2 (Cn ) in

                      1                1                                1
                                          "               !#
                                                  f2
                        Entµn (f 2 ) := E f 2 ln                ≤            En (f, f ).              (2)
                      2                2         ∥f ∥22             γ2 (Cn )

At q = ∞, substituting f = 1 + q −1 g into (1), multiplying by q 2 , and letting q → ∞ produces
the sharp Discrete Onofri constant γ∞ (Cn ) in
                                             1
                  2 ln E[eg ] − E[g] ≤             En (g, g)        for all g : Cn → R.               (3)
                                    
                                          γ∞ (Cn )
    Linearizing (1) around constants via f = 1 + εh with E[h] = 0 gives
           ∥1 + εh∥2q − ∥1 + εh∥22 = (q − 2)ε2 E[h2 ] + O(ε3 ),          En (f, f ) = ε2 En (h, h),

and the same linearization g = εh in (3) yields 2(ln E[eεh ] − E[εh]) = ε2 E[h2 ] + O(ε3 ). Hence,
universally for every n ≥ 3 and every q ∈ (0, ∞],
                                              γq (Cn ) ≤ λn .                                         (4)
We say that the q-Sobolev inequality on Cn is spectrally sharp when equality holds in (4), i.e.,
γq (Cn ) = λn . At q = 1, ∥f ∥22 − ∥f ∥21 = Var(|f |) ≤ Var(f ) ≤ λ−1
                                                                   n En (f, f ), so γ1 (Cn ) = λn holds
for all n ≥ 3.

1.2    Background and motivation
On the continuum circle S 1 = R/(2πZ), sharp q-Sobolev and logarithmic Sobolev inequalities
go back to Gross [6], Onofri [8], and Beckner [2] (see also [1]), with spectral sharpness holding
across q ∈ [1, ∞] including the exponential Onofri limit. In the discrete setting of finite cycles
Cn , Diaconis and Saloff-Coste [4] computed γ2 (C3 ) = 1/ ln 2 < 3/2 = λ3 and γ2 (C4 ) = 1 = λ4
        ∼ Z2 ), while Latała and Oleszkiewicz [7] proved γq (Zd ) = 1 for all q ∈ [1, 2] and all d ≥ 1
(via C4 =   2                                                  2
via two-point Minkowski tensorization (see also Bobkov and Tetali [3]). For n ≥ 5, however, the
sharp logarithmic Sobolev constant γ2 (Cn ) remained open for decades until the breakthrough of
Frank and Ivanisvili [5], who proved that γ2 (Cn ) = λn for all n ≥ 4 by deducing the logarithmic
Sobolev inequality from an optimal cubic Sobolev inequality.
    Two fundamental questions arise immediately beyond [5]:
 1. Does spectral sharpness γq (Cn ) = λn persist past q = 3 into the quartic regime q = 4 (where
    C4 breaks down!) and all the way to the q → ∞ Discrete Onofri limit, and does the quartic
    inequality enjoy uniform n-independent quantitative stability?
 2. What is the exact phase boundary in the (n, q)-plane separating γq (Cn ) = λn from strict
    failure γq (Cn ) < λn , and what are the exact sharp constants on the exceptional small cycles
    C3 and C4 ?
   The present work resolves the quartic problem completely for all n ≥ 5 with uniform
quantitative stability, provides an independent and completely constructive rational SOS and
Lean 4 proof of the cubic inequality for all n ≥ 4, determines the exact small-cycle constants
on C3 and C4 across q ∈ {1, 2, 3, 4, ∞}, and establishes the exact fourth-order local bifurcation
boundary across every (n, q).

                                                    3


1.3   Main theorems
Define the normalized spectral weights of Cn by
                               (n)
                     (n)     2λk        2 sin2 (πk/n)
                    wk := 1 + (n) = 1 +               ,                          k = 0, 1, . . . , n − 1.             (5)
                             λ1           sin2 (π/n)

              (n)            (n)         (n)
Notice that w0      = 1, w1        = wn−1 = 3, and for every n ≥ 5 and 2 ≤ k ≤ n − 2,
                        (n)     (n) 
                     2 λk − λ1                                                    π                  √
                                                                                  
             (n)                                          (n)
            wk − 3 =        (n)
                                                   ≥     w2 − 3 = 8 cos2               −2 ≥ 1+           5 > 0.
                          λ1                                                      n

Our analytic engine begins with an exact closed-form summation formula for these inverse
spectral gaps.

Theorem 1 (Exact Chebyshev Spectral Sum Identity). For every integer n ≥ 5,
                                   n−2
                                               1                    1       3 1     π
                                                                                                  
                    S(n) :=                            =1−                 = − tan2                                   (6)
                                   X
                                                                                      .
                                          (n)
                                   k=2 wk − 3
                                                              4 cos2 (π/n)  4 4     n
                                                                                      √
In particular, S(n) is strictly increasing in n ≥ 5, with S(5) =                          5−1
                                                                                          2   ≈ 0.618034, S(6) = 23 , and
limn→∞ S(n) = 43 .

   For any real function f : Cn → R (n ≥ 5), write its orthogonal Fourier decomposition as

                                                       f = a0 + g1 + g2 ,                                             (7)

where a0 = fˆ(0) = E[f ], g1 (j) = fˆ(1)e2πij/n + fˆ(n − 1)e−2πij/n is the first-harmonic projection,
and g2 (j) = n−2    ˆ
               k=2 f (k)e
             P            2πijk/n is the higher-harmonic remainder. Set the three nonnegative

spectral amplitudes

                                                                           n−2
                                                                                                    !1/2
                                                                                 wk − 3 |fˆ(k)|2
                                                                                  (n)
               X := ∥g1 ∥2 ,             Z := ∥g2 ∥2 ,          Y :=                                                  (8)
                                                                           X           
                                                                                                            .
                                                                           k=2

Theorem 2 (Sharp Quartic Sobolev Inequality and Uniform Quantitative Stability for All
n ≥ 5). For every integer n ≥ 5 and every real function f = a0 + g1 + g2 : Cn → R,

                                    2            2
                                                            1 2 2      1
                                                  
                        ∥f ∥22 +      En (f, f ) − ∥f ∥44 ≥    a0 Y +     X4 + Y 4 .                                  (9)
                                                                                  
                                   λn                       50        200

Consequently, γ4 (Cn ) = λn for every n ≥ 5, and equality in the sharp quartic Sobolev inequality
∥f ∥24 − ∥f ∥22 ≤ λ2n En (f, f ) holds if and only if f is constant.

    The stability bound (9) is completely independent of n: both the a20 Y 2 high-frequency penalty
and the quartic X 4 + Y 4 dissipation survive uniformly as n → ∞ (where f = 1 + ε cos θ has
deficit O(ε4 ) = O(X 4 ), confirming that the exponent X 4 is sharp). By contrast, for n = 4 the
quartic inequality fails strictly (Theorem 4), so n = 5 is the exact threshold for sharp quartic
Sobolev on cycles.

Theorem 3 (Constructive Sharp Cubic Sobolev Inequality for All n ≥ 4). For every integer
n ≥ 4, the sharp cubic Sobolev constant equals the spectral gap:
                                                                            1
             γ3 (Cn ) = λn ,             i.e.,         ∥f ∥23 − ∥f ∥22 ≤      En (f, f )      ∀ f : Cn → R.          (10)
                                                                           λn

                                                               4


While an optimal cubic Sobolev inequality on Cn (n ≥ 4) was introduced by Frank and
Ivanisvili [5] to establish γ2 (Cn ) = λn , our proof of Theorem 3 provides an independent, unified,
dimension-free rational SOS and pure-Init Lean 4.36.0 constructive derivation for all n ≥ 5 via
Theorem 1, paired with an explicit algebraic identity on C4 (Proposition 1).
Theorem 4 (Complete (n, q) Local Bifurcation Diagram and Exact Small-Cycle Constants).
Let q ∈ (0, ∞] and n ≥ 3.
(a) Universal lower failure wall q− (n) = 1: For every n ≥ 3 and every q ∈ (0, 1),
    γq (Cn ) < λn strictly.
(b) Exact fourth-order local stability functional: Along the optimal second-harmonic
                                                                                   √
    perturbation f = 1 + εg1 + αε2 (g12 − 1) of the unit-L2 first harmonic g1 (j) = 2 cos(2πj/n),

                           ∥f ∥2q − ∥f ∥22    1
                                           −    En (f, f ) = Q(n, q; α) ε4 + O(ε5 ),
                               q−2           λn
    whose maximum over α ∈ R is
                                           1
                                         
                                          6 (q − 1)(q − 3),                n = 4,
                                         
                                         
                                         
                           Qmax (n, q) =                                                         (11)
                                             (q − 1) (ρn − 2)q + ρn
                                                                   
                                                                            n ≥ 5,
                                         
                                         −                           ,
                                         
                                                        8(ρn − 1)
                                         

                     (n)   (n)
    where ρn := λ2 /λ1 = 4 cos2 (π/n) ∈ (2, 4) for n ≥ 5. In particular, for n ≥ 5,
    Qmax (n, q) < 0 for all finite q > 1 and the rescaled Discrete Onofri fourth-order coefficient
                                   ρn −2
    limq→∞ q −2 Qmax (n, q) = − 8(ρ n −1)
                                          is also strictly negative; whereas for n = 4, Qmax (4, q) >
    0 for all q ∈ (0, 1) ∪ (3, ∞) and the Onofri coefficient limq→∞ q −2 Qmax (4, q) = + 61 > 0.
(c) Complete sharp table on C3 (q+ (3) = 1): γq (C3 ) < λ3 = 32 for every q ∈ (0, ∞] \ {1},
    with exact global values
                         3                                               1
               γ1 (C3 ) = ,                                  γ2 (C3 ) =      ≈ 1.442695041,
                         2
                         √                                             ln 2
               γ4 (C3 ) = 2 ≈ 1.414213562,                  γ∞ (C3 ) = 2 ln 2 ≈ 1.386294361,

    and γ3 (C3 ) ≈ 1.423661051, the unique positive root of 4γ 3 − 6γ − 3 = 0.
(d) Exact phase transition on C4 (q+ (4) = 3): γq (C4 ) = λ4 = 1 for q ∈ [1, 2] ∪ {3}, and
    γq (C4 ) < 1 strictly for all q ∈ (0, 1) ∪ (3, ∞]. At q = 4, the inverse constant K4 := 1/γ4 (C4 )
    is the unique root in (1, 2) of the irreducible quintic

                                 432K 5 − 504K 3 − 56K 2 + 131K − 6 = 0,                         (12)

    yielding K4 ∈ [1.0044167688, 1.0044167689] and γ4 (C4 ) ∈ [0.9956026532, 0.9956026533],
    independently certified globally by an exact rational witness (lower bound on K4 ) and a
    rational SOS upper bound at K+ = 50221/50000 = 1.00442. In the Discrete Onofri limit,
    C4 fails strictly: γ∞ (C4 ) < 10410
                                  10000
                                        < 0.9607 < 1 (numerically γ∞ (C4 ) ≈ 0.960560514).
    Figure 1 summarizes the complete (n, q) landscape. Combining Theorems 2–4 with adversarial
numerical optimization across n ∈ {5, 6, . . . , 30} and q ∈ {1.5, 2.5, 5, 6, 8, 12, ∞} (every run
yielding γq (Cn )/λn = 1.000000), we formulate the following sharp conjecture.
Conjecture 1 (Sharp q-Sobolev and Discrete Onofri Threshold on Cycles). For an integer
n ≥ 3, the sharp q-Sobolev inequality γq (Cn ) = λn holds for all q ∈ [1, ∞] (including the sharp
Discrete Onofri inequality 2(ln E[eg ] − E[g]) ≤ λ−1
                                                   n En (g, g)) if and only if n ≥ 5. Moreover, on
C4 , γq (C4 ) = 1 holds for all intermediate exponents q ∈ (2, 3) as well.

                                                    5


Figure 1: The complete (n, q) spectral-gap phase diagram for sharp q-Sobolev inequalities on
finite cycles Cn (n ≥ 3, q ∈ (0, ∞]). Below q = 1, spectral sharpness fails universally for all
n ≥ 3. On C3 , sharpness holds solely at q = 1; on C4 , sharpness holds on [1, 2] ∪ {3} and fails
strictly for every q > 3. For all n ≥ 5, sharp q = 3 (Theorem 3) and sharp q = 4 with uniform
quantitative stability (Theorem 2) hold, and fourth-order local stability Qmax (n, q) < 0 persists
for every q ∈ (1, ∞] including the Discrete Onofri limit.


Organization. Section 2 proves Theorem 1 and derives the three universal rational constants
valid for all n ≥ 5. Section 3 proves Theorem 2 (sharp quartic Sobolev and uniform quantitative
stability). Section 4 proves Theorem 3 (sharp cubic Sobolev for n = 4 and n ≥ 5). Section 5
proves Theorem 4 (local bifurcation theory, exact C3 constants, and exact C4 phase transition).
Section 6 documents the three-layer verification architecture (analytic proofs, exact-Q AST-
audited Python verifier, and pure-Init Lean 4.36.0 formalization) together with cryptographic
SHA-256 hashes.


2    Exact Chebyshev Spectral Sum Identity
Proof of Theorem 1. Let Tn (x) = cos(n arccos x) be the n-th Chebyshev polynomial of the first
kind, and set ck := cos(2πk/n) for k = 0, 1, . . . , n − 1. Since Tn (ck ) = cos(2πk) = 1 and the
leading coefficient of Tn (x) is 2n−1 , the polynomial Tn (x) − 1 has c0 = 1 as a simple root (since
Tn′ (1) = n2 =
             ̸ 0) and each ck with 1 ≤ k ≤ ⌊(n − 1)/2⌋ as a double root (with cn/2 = −1 a
simple root when n is even, since Tn′ (−1) = (−1)n−1 n2 ̸= 0). Counting multiplicity gives the
exact factorization
                                                      n−1
                                  Tn (x) − 1 = 2n−1         (x − ck ),                         (13)
                                                      Y

                                                      k=0

where each interior ck (k ̸= 0, n/2) appears twice in the product (via k and n − k). Write
Tn (x) − 1 = (x − c1 )2 Q(x), where
                                                       n−2
                                 Q(x) = 2n−1 (x − 1)         (x − ck ).
                                                       Y

                                                       k=2


                                                 6


Since n ≥ 5, c1 = cos(2π/n) ∈
                            / {1, c2 , . . . , cn−2 }, so Q(c1 ) ̸= 0. Taking the logarithmic derivative
of Q at x = c1 yields
                                                          n−2
                                Q′ (c1 )           1               1
                                            =           +                                           (14)
                                                          X
                                                                       .
                                Q(c1 )          c1 − 1 k=2 c1 − ck

On the other hand, expanding Tn (x) − 1 = (x − c1 )2 Q(c1 ) + Q′ (c1 )(x − c1 ) + O((x − c1 )2 ) gives
                                                                                                         

Tn′′ (c1 ) = 2Q(c1 ) and Tn′′′ (c1 ) = 6Q′ (c1 ), so

                                             Q′ (c1 )  T ′′′ (c1 )
                                                      = n′′        .
                                             Q(c1 )    3Tn (c1 )

Differentiating the Chebyshev differential equation (1 − x2 )Tn′′ (x) − xTn′ (x) + n2 Tn (x) = 0 once
yields
                        (1 − x2 )Tn′′′ (x) − 3xTn′′ (x) + (n2 − 1)Tn′ (x) = 0.
Evaluating at the double root x = c1 where Tn′ (c1 ) = 0 and Tn′′ (c1 ) = 2Q(c1 ) ̸= 0 gives

                                        Q′ (c1 )  T ′′′ (c1 )     c1
                                                 = n′′        =         .
                                        Q(c1 )    3Tn (c1 )     1 − c21

Substituting this into (14) produces the exact spectral identity
                                  n−2
                                        1       c1     1      2c1 + 1
                                            =        +      =
                                  X
                                                                       .
                                     c − ck
                                  k=2 1
                                              1 − c1 1 − c1
                                                   2           1 − c21

                   (n)                           (n)              (n)       (n)   (n)
Finally, since λk          = 1 − ck , we have wk       − 3 = 2(λk       − λ1 )/λ1       = 2(c1 − ck )/(1 − c1 ).
Therefore,
             n−2
                       1          1 − c1 n−2 1       2c1 + 1           1                1
    S(n) =                    =                   =            =1−            =1−
             X                           X
                                                                                              .
                  (n)
             k=2 wk − 3
                                    2 k=2 c1 − ck   2(1 + c1 )     2(1 + c1 )     4 cos (π/n)
                                                                                       2


Writing cos2 (π/n)
             1
                   = 1 + tan2 (π/n) gives S(n) = 34 − 14 tan2 (π/n). Since cos(π/n) is strictly
                                                                                         √
increasing on n ≥ 5, S(n) increases strictly from S(5) = 1 − (3+√1 5)/2 =                    5−1
                                                                                             2   through S(6) =
1 − 13 = 23 toward 43 .

Corollary 1 (Universal Rational Spectral Bounds for All n ≥ 5). For every integer n ≥ 5:
     √
 (i) 2 < s2 := 99
                70 (since 2 · 70 = 9800 < 9801 = 99 );
                                2                    2

       (n)   −1/2        √
(ii) w2 − 3        ≤ (1 + 5)−1/2 < α0 := 250
                                           139
                                               , hence Y ≥ 250
                                                           139 Z;
                   √
                   2 < β0 := 15 (since 3 · 15 = 675 < 676 = 4 · 13 ).
                    3        13              2                    2
        p
(iii)    S(n) <
                                                                                  (n)
Proof. Inequalities (i) and
                         √ (iii) are immediate integer checks. For √
                                                                   (ii), w2 −3 = 8 cos2 (π/n)−2 ≥
8 cos (π/5) − 2 = 1 + 5 for all n ≥ 5. The inequality (1 + 5)−1/2 < 250
      2                                                                       139
                                                                                  is equivalent to
                  √                                            √
250 < 139 (1 + 5), i.e., 62500 − 19321 = 43179 < 19321 5, which holds because 431792 =
    2      2
                                                    (n)          (n)
1864426041 < 1866505205 = 5 · 193212 . Since wk − 3 ≥ w2 − 3 for all 2 ≤ k ≤ n − 2, we
obtain Y 2 = n−2
                       (n)      ˆ 2        (n)
               k=2 (wk − 3)|f (k)| ≥ (w2 − 3)Z ≥ (250/139) Z .
             P                                       2               2 2


3       Sharp Quartic Sobolev Inequality and Uniform Stability
We now prove Theorem 2. Fix n ≥ 5 and f = a0 + g1 + g2 : Cn → R as in (7)–(8), and set
h := g1 + g2 so that E[h] = 0 and ∥h∥22 = X 2 + Z 2 .

                                                        7


3.1     Exact Fourier-weighted moment bounds
Lemma 1 (Universal Fourier-Weighted Estimates for n ≥ 5). For every integer n ≥ 5 and every
real f = a0 + g1 + g2 : Cn → R, the following hold:
              √
 (i) ∥g1 ∥∞ ≤ 2 X and E[g14 ] = 23 X 4 ;
                                 √
                                   3
                 p
(ii) ∥g2 ∥∞ ≤        S(n) Y <     2 Y;
                  √             √
(iii) |E[h3 ]| ≤ 3 2 2 X 2 Z + 3 2 XZ 2 + S(n) Y Z 2 ;
                                         p

                           √                    √ p
(iv) E[h4 ] ≤ 32 X 4 + 2 2 X 3 Z + 12X 2 Z 2 + 4 2 S(n) XY Z 2 + S(n)Y 2 Z 2 .

Proof. Since g1 is real and supported on Fourier modes {1, n − 1}, there exists ϕ ∈ R such that
                                             √                2πj
                                                                       
                                  g1 (j) =       2 X cos          +ϕ ,            j ∈ Cn .
                                                               n
                  √
Hence ∥g1 ∥∞ ≤ 2 X. Moreover, cos4 θ = 38 + 12 cos(2θ)+ 18 cos(4θ). Because n ≥ 5, neither 2 nor
4 is a multiple of n, so E[cos(4πj/n+2ϕ)] = E[cos(8πj/n+4ϕ)] = 0, giving E[g14 ] = 4X 4 · 38 = 32 X 4 .
This proves (i).
     For (ii), Cauchy–Schwarz on the Fourier inversion formula for g2 together with Theorem 1
gives

                     n−2                 n−2
                                                           !1/2        n−2
                                                                                               !1/2
                                                      1
                           |fˆ(k)| ≤                                         wk − 3 |fˆ(k)|2
                                                                                                          q
                                                                              (n)
                                                                                                      =
                     X                   X                             X           
        ∥g2 ∥∞ ≤                              (n)
                                                                                                              S(n) Y.
                     k=2                 k=2 wk − 3                    k=2

    For (iii), expand E[(g1 + g2 )3 ] = E[g13 ] + 3E[g12 g2 ] + 3E[g1 g22 ] + E[g23 ]. Since g13 is supported
on modes {±1, ±3} and n ≥ 5 implies 1, 3 ̸≡ 0 (mod n), we have E[g13 ] = 0. Next, g1 (j)2 =
X 2 + X 2 cos(4πj/n + 2ϕ); since E[g2 ] = 0, Cauchy–Schwarz yields

                                                4πj
                                                                          
                  3|E[g12 g2 ]| = 3X 2 E cos        + 2ϕ g2 (j)
                                                 n
                                                                             √
                                              4πj                    3 2    3 2 2
                                                      
                                ≤ 3X 2   cos      + 2ϕ     ∥g2 ∥2 = √ X Z =    X Z,
                                               n         2            2      2
                                                                                                         √
because 4 ̸≡ 0 (mod n) (so 8π/n ∈    / 2πZ,
                                        √   including at n =  8) implies   ∥ cos(4πj/n    + 2ϕ)∥ 2  = 1/   2.
Finally, 3|E[g1 g22 ]| ≤ 3∥g1 ∥∞ Z 2 ≤ 3 2 XZ 2 and |E[g23 ]| ≤ ∥g2 ∥∞ Z 2 ≤ S(n) Y Z 2 ; combining
                                                                                p

these three bounds yields (iii).
    For (iv), expand E[(g1 + g2 )4 ] = E[g14 ] + 4E[g13 g2 ] + 6E[g12 g22 ] + 4E[g1 g23 ] + E[g24 ]. Using
cos θ = 43 cos θ + 14 cos(3θ) and the orthogonality g2 ⊥ cos(2πj/n + ϕ),
   3


                           √        1      6πj                                     √              6πj
                                                                                                           
      4|E[g13 g2 ]| = 4 · 2    2 X · E cos
                                  3
                                               + 3ϕ g2 (j)                       ≤ 2 2X   3
                                                                                              cos     + 3ϕ              Z.
                                    4       n                                                      n                2

Here we pay careful attention to the √    mode-3 resonance at n = 6: for n ≥ 5 with n ̸= 6, 6 ̸≡ 0
(mod n) so ∥ cos(6πj/n + 3ϕ)∥2 = 1/ 2 (yielding 2X 3 Z), whereas at n = 6 the mode 3 ≡ −3
(mod 6) is self-conjugate and cos(πj   √ + 3ϕ) = (−1)j cos(3ϕ) has L2 -norm | cos(3ϕ)| ≤ 1. Thus
the universal bound 4|E[g1 g2 ]| ≤ 2 2 X Z holds for every n ≥ 5. The remaining
                             3              3
                                                                           √ p       three terms
obey 6E[g1 g2 ] ≤ 6∥g1 ∥∞ Z ≤ 12X Z , 4|E[g1 g2 ]| ≤ 4∥g1 ∥∞ ∥g2 ∥∞ Z ≤ 4 2 S(n) XY Z 2 , and
            2  2          2  2        2  2        3                   2

E[g24 ] ≤ ∥g2 ∥2∞ Z 2 ≤ S(n)Y 2 Z 2 .


                                                               8


3.2   Quadratic completion and universal rational SOS certification
By Parseval’s identity and (5),
                                             n−1
                              2
                                                 wk |fˆ(k)|2 = a20 + 3X 2 + 3Z 2 + Y 2 .
                                             X (n)
                  ∥f ∥22 +      En (f, f ) =
                             λn              k=0

Subtracting ∥f ∥44 = E[(a0 + h)4 ] = a40 + 6a20 (X 2 + Z 2 ) + 4a0 E[h3 ] + E[h4 ] cancels the a40 term
identically and produces an exact quadratic form in a0 :

                                         2            2
                                                     
               ∆4 (f ) := ∥f ∥22 +         En (f, f ) − ∥f ∥44 = Aa20 − 2Btrue a0 + Ctrue ,                (15)
                                        λn

where A = 2Y 2 , Btrue = 2E[h3 ], and Ctrue = (3X 2 + 3Z 2 + Y 2 )2 − E[h4 ].
                 √      (n)
   Now replace 2, (w2 − 3)−1/2 , and S(n) by their universal rational upper bounds s2 = 99     70 ,
                                         p

α0 = 139
     250 , and β 0 = 13
                     15 from Corollary 1 (and  S(n) <  3
                                                       4 ), and set the nonnegative slack variable

                                            250                        250
                             W := Y −           Z ≥ 0,        so Y =       Z + W.
                                            139                        139
Define the homogeneous rational polynomials in (X, Z, W ) ∈ R3≥0 :

                                3
             Bhalf (X, Z, W ) := s2 X 2 Z + 3s2 XZ 2 + β0 Y Z 2 ,    Bub := 2Bhalf ,
                                2
                                3                                             3
              E4 (X, Z, W ) := X 4 + 2s2 X 3 Z + 12X 2 Z 2 + 4s2 β0 XY Z 2 + Y 2 Z 2 ,
                                2                                             4
              Clb (X, Z, W ) := (3X 2 + 3Z 2 + Y 2 )2 − E4 (X, Z, W ).

By Lemma 1 and Corollary 1, |Btrue | ≤ Bub and Ctrue ≥ Clb , whence

                                      ∆4 (f ) ≥ Aa20 − 2Bub |a0 | + Clb .

Lemma 2 (Quadratic Stability Averaging). Let a0 ∈ R, A, C ≥ 0, B ∈ R, and θ ∈ [0, 1]. If
B 2 ≤ θAC, then
                                            1−θ
                       Aa20 − 2Ba0 + C ≥          Aa20 + C .
                                                          
                                              2
Proof. If A = 0, then B = 0 and the bound reduces to C ≥ 1−θ2 C. If A > 0, completing the square
yields A(Aa0 −2Ba0 +C) = (Aa0 −B) +(AC−B ) ≥ (1−θ)AC, hence Aa20 −2Ba0 +C ≥ (1−θ)C.
            2                        2         2

Symmetrically, if C = 0, then B = 0 and Aa20 ≥ (1 − θ)Aa20 ; if C > 0, applying the same identity
to the reversed quadratic C · 12 − 2(Ba0 ) · 1 + (Aa20 ) yields Aa20 − 2Ba0 + C ≥ (1 − θ)Aa20 .
Averaging the two bounds completes the proof.

Proof of Theorem 2. Set θ =            49
                                       50   and form the two homogeneous rational polynomials in
(X, Z, W ) ∈ R3≥0 :

                             49
           P4 (X, Z, W ) :=     A(X, Z, W )Clb (X, Z, W ) − Bub (X, Z, W )2                  (deg = 6),    (16)
                             50
                                             1
         Cstab (X, Z, W ) := Clb (X, Z, W ) − X 4 + Y 4       (deg = 4).                                   (17)
                                                         
                                             2
Expanding P4 and Cstab in powers of W ≥ 0,
                             6                                                 4
          P4 (X, Z, W ) =          W j p4,j (X, Z),       Cstab (X, Z, W ) =         W j cstab,j (X, Z),
                             X                                                 X

                             j=0                                               j=0


                                                          9


Figure 2: The spectral mechanism driving sharp quartic Sobolev for n ≥ 5 versus failure
on C4 . (a) Exact Chebyshev spectral sum S(n) = 1 − 4 cos21(π/n) (Theorem 1) increasing
                               √
monotonically from S(5) = 5−1  2  toward its sharp asymptotic cap 3/4. (b) Quartic discriminant
ratio sup B /(AC) across n: the mode-2 resonance on C4 forces B 2 /(AC) = 9/7 > 1, whereas for
            2

all n ≥ 5 the exact-n spectral bound drops strictly below 1 (with the self-conjugate mode-3 bump
at n = 6) and lies uniformly below the certified universal rational SOS cap θ = 49/50 = 0.98.


each coefficient p4,j (X, Z) (homogeneous of degree 6 − j) and cstab,j (X, Z) (homogeneous of
degree 4 − j) is nonnegative on R2≥0 if and only if its dehomogenization at X = 1, z = Z/X ≥ 0
is nonnegative on z ≥ 0 (the boundary X = 0 follows by continuity/leading coefficient). In
certificates/sos_witnesses.json, every single layer p4,j (1, z) (j = 0, . . . , 6; 14 rational
weighted squares in total) and cstab,j (1, z) (j = 0, . . . , 4; 6 rational weighted squares in total)
admits an exact rational Positivstellensatz representation

            f (z) =       wi qi (z)2 + z       w̃l q̃l (z)2 +                (wi , w̃l > 0, cm ≥ 0),
                      X                    X                    X
                                                                    cm z m
                      i                    l                    m

verified bit-exactly in Q[z] by verify_zero_float.py (certificates C02 and C03) and construc-
tively formalized over Z[z] in pure-Init Lean 4.36.0 (p4_layer0_nonneg–p4_layer6_nonneg
and cstab_layer0_nonneg–cstab_layer4_nonneg).
    Hence P4 (X, Z, W ) ≥ 0 and Clb (X, Z, W ) ≥ 12 (X 4 + Y 4 ) ≥ 0 for all X, Z, W ≥ 0. Applying
Lemma 2 (formalized as quadratic_stability_avg in Lean) with θ = 50          49
                                                                                gives

            1 − 49/50              1              1 1 4        1 2 2      1
∆4 (f ) ≥             Aa20 +Clb ≥     2a20 Y 2 +    · X +Y 4 =    a0 Y +     X 4 +Y 4 .
                                                                                  
                2                 100            100 2         50        200
This proves (9). Finally, ∆4 (f ) = 0 forces X = Y = 0, hence Z = 0 (since Y ≥ 250
                                                                               139 Z), so
g1 = g2 = 0 and f = a0 is constant.

   Figure 2 illustrates why the universal threshold θ = 49/50 works uniformly for all n ≥ 5 while
breaking sharply at n = 4: the universal rational polynomial sup Bub
                                                                   2 /(AC ) ≈ 0.9746 < 0.98 =
                                                                          lb
49/50, whereas on C4 the exact mode-2 resonance yields sup B 2 /(AC) = 9/7 ≈ 1.2857 > 1.


4    Constructive Sharp Cubic Sobolev Inequality for All n ≥ 4
We prove Theorem 3 separately for n = 4 (an explicit elementary algebraic identity) and for
all n ≥ 5 (via the universal spectral framework of Sections 2–3). In both cases, replacing f by


                                                          10


|f | leaves ∥f ∥2 and ∥f ∥3 unchanged while not increasing En (f, f ) (since |f (j + 1)| − |f (j)| ≤
|f (j + 1) − f (j)|), so it suffices to prove
                                   1            3
                                                 
                                                         2
                      ∥f ∥22 +       En (f, f ) − E[f 3 ] ≥ 0                for all f : Cn → R≥0 .              (18)
                                  λn

4.1     The case n = 4: an explicit algebraic identity
Proposition 1 (Sharp Cubic Sobolev on C4 ). For every f : C4 → R≥0 , ∥f ∥23 − ∥f ∥22 ≤ E4 (f, f ),
with equality if and only if f is constant.
Proof. Write f = (a + u, b + v, a − u, b − v) ∈ R4≥0 , where a = f (0)+f
                                                                      2
                                                                         (2)
                                                                             ≥ 0, b = f (1)+f
                                                                                           2
                                                                                              (3)
                                                                                                  ≥ 0,
u = f (0)−f
         2
            (2)
                , and v = f (1)−f
                               2
                                  (3)
                                      . By cyclic shift invariance of C4 , we may assume without loss
of generality that a ≥ b ≥ 0, and write a = b + d with d ≥ 0, U := u2 ≥ 0, and V := v 2 ≥ 0.
Direct computation on C4 (where λ4 = 1) gives
                                1                                                    1
                        ∥f ∥22 = (a2 + b2 + U + V ),                 E4 (f, f ) =      (a − b)2 + U + V ,
                                                                                                       
                                2                                                    2
                                                                                    1 3
         ∥f ∥22 + E4 (f, f ) = a2 − ab + b2 + U + V,                   E[f 3 ] =      a + 3aU + b3 + 3bV .
                                                                                                        
                                                                                    2
Multiplying (18) by 4 and expanding with a = b + d yields the exact polynomial identity
                          3                 2
  4 ∥f ∥22 + E4 (f, f )        − 4 E[f 3 ]
      = (U − bd)2 3b2 + 4U + 2bd + 12U 2 V + 3U 2 d2 + 12U V 2 + 6U V b2 + 6U V bd + 24U V d2
                                              

        + 6U d4 + 4V 3 + 3V 2 b2 + 12V 2 bd + 12V 2 d2 + V 6b3 d + 18b2 d2 + 18bd3 + 12d4
                                                                                                            

        + 4b3 d3 + 9b2 d4 + 6bd5 + 3d6 ≥ 0.                                                                      (19)
Every term on the right-hand side of (19) is nonnegative for b, d, U, V ≥ 0 (formalized con-
structively as theorem_C4_cubic_exact_identity and theorem_C4_cubic_exact_nonneg in
Lean 4.36.0). If equality holds, then 3d6 = 0 =⇒ d = 0, 4V 3 = 0 =⇒ V = 0, and
U 2 (4U + 3b2 ) = 0 =⇒ U = 0, so f is constant.

4.2     The case n ≥ 5: two-quadratic rational SOS reduction
For n ≥ 5 and f = a0 + g1 + g2 ≥ 0, we have a0 = E[f ] ≥ 0, V2 := ∥g1 + g2 ∥22 = X 2 + Z 2 , and
                                   n−1
                                   X w +1         (n)
               1                                                                                            1
   ∥f ∥22 +      En (f, f ) = a0 +
                               2       k
                                           |fˆ(k)|2 = a20 + Eq3 ,                       Eq3 := 2X 2 + 2Z 2 + Y 2 .
              λn                   k=1
                                         2                                                                  2

Expanding both sides of (18) with M3 := E[(g1 + g2 )3 ] (so |M3 | ≤ Bhalf by Lemma 1(iii) and
Corollary 1), the a60 terms cancel:
         (a20 + Eq3 )3 − (a30 + 3V2 a0 + M3 )2 = (3Eq3 − 6V2 )a40 − 2M3 a30 + (3Eq3
                                                                                 2
                                                                                    − 9V22 )a20
                                                              − 6V2 M3 a0 + (Eq3
                                                                              3
                                                                                 − M32 )
                                                        ≥ p4 a40 − 2Bhalf a30 + p2 a20 − 6V2 Bhalf a0 + p0 ,
where
      3                                                       √                 √
 p4 := Y 2 ,          p2 := 3Eq3
                              2
                                 − 9V22 = 3(Eq3 −                 3V2 )(Eq3 +       3V2 ) ≥ 0,   p0 := Eq3
                                                                                                        3     2
                                                                                                           − Bhalf .
      2
Splitting the quadratic coefficient p2 = cmid + (p2 − cmid ) with cmid := 11
                                                                          20 p2 , we decompose the
quartic polynomial in a0 into two coupled quadratics:
                p4 a40 − 2Bhalf a30 + p2 a20 − 6V2 Bhalf a0 + p0
                                                                                                                 (20)
                   = a20 p4 a20 − 2Bhalf a0 + cmid + (p2 − cmid )a20 − 6V2 Bhalf a0 + p0 .
                                                                                                     


                                                              11


By elementary quadratic completion (formalized in Lean 4.36.0 as theorem_Q3_two_quadratic_
master), both parenthesized quadratics are nonnegative for all a0 ∈ R provided that the
following three homogeneous rational polynomials in (X, Z, W ) ∈ R3≥0 (with Y = 250
                                                                                 139 Z + W )
are nonnegative on R3≥0 :

                                          11
                               Q3,disc1 :=            2
                                             p4 p2 − Bhalf    (deg = 6),                                    (21)
                                          20
                                Q3,p0 := p0 = Eq3 3     2
                                                    − Bhalf     (deg = 6),                                  (22)
                                          9
                               Q3,disc2 := p2 p0 − 9V22 Bhalf
                                                           2
                                                                  (deg = 10).                               (23)
                                          20
Proof of Theorem 3. For n = 4, Proposition 1 proves γ3 (C4 ) = 1 = λ4 . For n ≥ 5, expanding
each of Q3,disc1 (7 W -layers, 8 squares), Q3,p0 (7 W -layers, 12 squares), and Q3,disc2 (11 W -layers,
84 squares) in powers of W ≥ 0 yields 25 univariate polynomials in z = Z/X ≥ 0. Every single one
of these 25 layers admits an exact rational SOS representation in sos_witnesses.json, verified
bit-exactly in Q[z] by verify_zero_float.py (certificate C04) and constructively formalized
over Z[z] in pure-Init Lean 4.36.0 (all 7 layers of q3_disc1, all 7 layers of q3_p0, and all
11 layers of q3_disc2). Applying theorem_Q3_two_quadratic_master to (20) completes the
proof of (18) and hence γ3 (Cn ) = λn for all n ≥ 5.


5     Local Bifurcation Theory and Exact Small-Cycle Constants
We now prove all four parts of Theorem 4.

5.1    Universal lower wall and fourth-order local bifurcation (Parts (a)–(b))
Proof of Theorem 4(a)–(b). First, on C3 , let g = (2, −1, −1) so E[g] = 0, E[g 2 ] = 2, E[g 3 ] = 2,
and E3 (g, g) = 3 = λ3 E[g 2 ]. For f = 1 + εg, a Taylor expansion in ε gives

            ∥f ∥2q − ∥f ∥22  1             q−1                       2(q − 1) 3
                            − E3 (f, f ) =     E[g 3 ] ε3 + O(ε4 ) =         ε + O(ε4 ).
                q−2          λ3             3                            3
Choosing the sign of ε equal to the sign of (q − 1) makes the cubic term strictly positive for
every q ∈ (0, ∞) \ {1}; similarly, in the Onofri inequality (3) with gε = εg, 2(ln E[eεg ] − E[εg]) −
λ−1
 3 E3 (εg, εg) = 3 E[g ]ε + O(ε ) = 3 ε + O(ε ) > 0 for small ε > 0. Thus γq (C3 ) < λ3 for all
                    1     3 3     4     2 3       4

q ∈ (0, ∞] \ {1}.                   √
    Now let n ≥ 4. Take g1 (j) = 2 cos(2πj/n), which satisfies E[g1 ] = 0, E[g12 ] = 1, E[g13 ] = 0,
                      (n)
and En (g1 , g1 ) = λ1 . Set h2 := g12 − 1 = cos(4πj/n), which lies purely in the second-harmonic
                                       (n)       (n)               (n)  (n)
eigenspace of Ln with eigenvalue λ2 = ρn λ1 , where ρn = λ2 /λ1 = 4 cos2 (π/n) (ρ4 = 2,
and ρn ∈ (2, 4) for n ≥ 5). Note the key distinction between n = 4 and n ≥ 5:

                        1, n = 4 (since h2 (j) = (−1)j ),                                      2, n = 4,
                    (                                                                      (
        E[h22 ] =                                                E[g14 ] = 1 + E[h22 ] =
                        2 , n ≥ 5,                                                             2 , n ≥ 5.
                        1                                                                      3


For f = 1 + εg1 + ε2 w with E[w] = 0 and w ⊥ g1 , writing w = αh2 + w⊥ with w⊥ ⊥ {1, g1 , h2 }
leaves the cross term E[g12 w] = αE[h22 ] independent of w⊥ while adding En (w⊥ , w⊥ )−λn ∥w⊥ ∥22 ≥ 0
(strictly positive unless w⊥ = 0) to the energy penalty, so the optimal fourth-order perturbation
satisfies w⊥ =    0, i.e., f = 1 + εg1+ αε2 h2 (α ∈ R). For any q ∈ (0, ∞) \ {2}, expanding
E[f q ] = 1 + 2 ε2 (1 + α2 ε2 E[h22 ]) + 3q · 3αε4 E[g12 h2 ] + 4q ε4 E[g14 ] + O(ε5 ) and raising to the power
              q 

2/q yields, since E[g12 h2 ] = E[h22 ] and En (f, f )/λn = ε2 + ρn α2 E[h22 ]ε4 ,

                             ∥f ∥2q − ∥f ∥22    1
                                             −    En (f, f ) = Q(n, q; α) ε4 + O(ε5 ),
                                 q−2           λn

                                                        12


where
                                                               q − 1h                          i
       Q(n, q; α) = −(ρn − 1)E[h22 ] α2 + (q − 1)E[h22 ] α +          (q − 3)E[g14 ] − 3(q − 1) .     (24)
                                                                 12
For q = 2, the exact same formula (24) holds by continuity (and directly from 12 Ent(f 2 )). For
q = ∞, substituting g = εg1 + α̃ε2 h2 directly into (3) yields
                           1                                                 E[g14 ] − 3 4
                                          "                                               #
      2 ln E[e ] − E[g] −
              g
                             En (g, g) = −(ρn − 1)E[h22 ] α̃2 + E[h22 ] α̃ +             ε + O(ε5 ).
                       
                          λn                                                     12

Maximizing the concave quadratic (24) over α ∈ R occurs at α∗ = 2(ρq−1
                                                                    n −1)
                                                                          and gives

                                    (q − 1)2 E[h22 ] q − 1 
                    Qmax (n, q) =                   +       (q − 3)E[g14 ] − 3(q − 1) .
                                                                                     
                                      4(ρn − 1)        12
 • For n = 4 (ρ4 = 2, E[h22 ] = 1, E[g14 ] = 2):
                                   (q − 1)2 (q − 1)(q + 3)         1
                       Qmax (4, q) =         −                  = (q − 1)(q − 3),
                                       4               12          6
    which is strictly positive if and only if q ∈ (0, 1) ∪ (3, ∞). In the Onofri limit on C4 ,
    maximizing −α̃2 + α̃ − 121
                               at α̃∗ = 12 yields + 16 ε4 > 0, proving γ∞ (C4 ) < 1 immediately.
 • For n ≥ 5 (ρn = 4 cos2 (π/n) ∈ (2, 4), E[h22 ] = 12 , E[g14 ] = 23 ):
                                 (q − 1)2   (q − 1)(q + 1)    (q − 1) (ρn − 2)q + ρn
                                                                                                 
                  Qmax (n, q) =           −                =−                        .
                                8(ρn − 1)         8                  8(ρn − 1)
    Since ρn > 2, (ρn − 2)q + ρn > 0 for all q > 0, so Qmax (n, q) > 0 for q ∈ (0, 1) (proving
    γq (Cn ) < λn for all q ∈ (0, 1)) and Qmax (n, q) < 0 for all q > 1. In the Onofri limit on Cn
                    ρn −1 2                    ρn −2
    (n ≥ 5), maxα̃ − 2 α̃ + 12 α̃ − 18 = − 8(ρ   n −1)
                                                       < 0.
All sign claims on Qmax (4, q) and Qmax (n, q) are verified in certificate C08 and formalized in
Lean 4.36.0 (theorem_bifurcation_C4_* and theorem_bifurcation_Cn_*).

5.2     Complete sharp table on C3 (Part (c))
Lemma 3 (Two-Equal-Coordinate Reduction on C3 ). For every q ∈ {3, 4, ∞}, the global
infimum defining γq (C3 ) is attained on functions having at least two equal coordinates, i.e., up to
permutation and scaling, f = (1 + 2t, 1 − t, 1 − t) with t ∈ [−1/2, 1] (for q ∈ {3, 4}) or g = (s, 0, 0)
(for q = ∞).
Proof. For q ∈ {3, 4}, consider maximizing E[f q ] = 13 3i=1 fiq over f ∈ R3≥0 at fixed E[f ] = µ and
                                                           P

E[f 2 ] = m2 (which fixes E3 (f, f ) = 32 (m2 − µ2 )). At any interior critical point (f1 , f2 , f3 > 0),
the Lagrange multiplier equation qfiq−1 = α + βfi has a strictly convex left-hand side on
fi > 0 (since q ≥ 3), so it admits at most two positive roots; by the pigeonhole principle, at
least two of (f1 , f2 , f3 ) must coincide. To rule out a boundary maximizer with three distinct
coordinates, suppose f = (x, y, 0) with x > y > 0. Perturbing smoothly into the interior via
f (ε) = (x + f˙1 ε + O(ε2 ), y + f˙2 ε + O(ε2 ), ε) at fixed fi and fi2 forces f˙1 + f˙2 = −1 and
                                                            P        P

xf˙1 + y f˙2 = 0, hence f˙1 = x−y
                                y
                                    and f˙2 = − x−y
                                                  x
                                                    . Therefore,

                                                                     qxy xq−2 − y q−2
                                                                                              
           d
                   f1 (ε)q + f2 (ε)q + εq = q xq−1 f˙1 + y q−1 f˙2 =                  > 0,
                                                                 
           dε ε=0+                                                        x−y
so (x, y, 0) with x > y > 0 can never maximize fiq . Any remaining boundary point has x = y
                                                     P

or y = 0, which already has two equal coordinates. For q = ∞, maximizing E[eg ] = 13 3i=1 egi
                                                                                            P

subject to gi = 0 and gi = R2 (compact with no boundary) yields egi = α + βgi , whose
             P             P 2

strictly convex left-hand side admits at most two real roots, again forcing at least two coordinates
to coincide.

                                                    13


Proof of Theorem 4(c). The values γ1 (C3 ) = 32 and γ2 (C3 ) = ln12 are classical [4]. By Lemma 3,
it suffices to evaluate on two-equal-coordinate vectors for q ∈ {3, 4, ∞}.
                            √
Quartic constant γ4 (C3 ) = 2. Set f = (1 + 2t, 1 − t, 1 − t) (t ∈ R) and write K := λ3 /γ =
2γ > 0. Then ∥f ∥2 = 1 + 2t , γ E3 (f, f ) = 3/2 (3t ) = 4Kt , and ∥f ∥4 = 1 + 12t + 8t + 6t .
 3               2         2 2               2K     2       2          4          2    3    4

Therefore,

                            2            2
                                                    h                                   i
                 ∥f ∥22 +     E3 (f, f ) − ∥f ∥44 = t2 (16K 2 + 16K − 2)t2 − 8t + (8K − 8) .
                            γ

For K ≥ 1, the leading coefficient 16K 2 + 16K − 2 > 0, so the bracketed quadratic in t is
nonnegative for all t ∈ R if and only if its discriminant is nonpositive:

                 ∆t (K) = 64 − 4(16K 2 + 16K − 2)(8K − 8) = −64K(8K 2 − 9) ≤ 0,

an exact identity formalized as theorem_C3_quartic_exact_disc    √       in Lean 4.36.0. Hence the
minimal valid K > 0 is K = 2√3
                               2
                                 , which gives γ 4 (C 3 ) =  3
                                                            2K =   2, attained at t = 16K 2 +16K−2
                                                                                             4
                                                                                                   =
   4 √
16+12 2
        = 4+31√2 (strictly inside (−1/2, 1), so f > 0).

Cubic constant γ3 (C3 ). For f = (1 + 2t, 1 − t, 1 − t) ≥ 0 (t ∈ [−1/2, 1]) with γ > 0, we
have ∥f ∥22 = 1 + 2t2 , E3 (f, f ) = 3t2 , and E[f 3 ] = 1 + 6t2 + 2t3 . Write σ := 2 + 3/γ so that
∥f ∥22 + γ −1 E3 (f, f ) = 1 + σt2 . The inequality (1 + σt2 )3 ≥ (1 + 6t2 + 2t3 )2 rearranges after
factoring out t2 ≥ 0 to

                     Pσ (t) := σ 3 t4 − 4t4 + 3σ 2 t2 − 24t3 + 3σ − 12 − 4t − 36t2 ≥ 0,

i.e., (σ 3 − 4)t4 − 24t3 + (3σ 2 − 36)t2 − 4t + (3σ − 12) ≥ 0. At the double root t∗ ∈ (0, 1)
where Pσ (t∗ ) = Pσ′ (t∗ ) = 0, eliminating t∗ via the resultant Rest (Pσ , Pσ′ ) = 0 and substituting
σ = 2 + 3/γ yields the exact cubic minimal polynomial

                                              4γ 3 − 6γ − 3 = 0,

which has a unique positive root γ3 (C3 ) ∈ [1.42366105, 1.42366106] (formally bracketed in
theorem_C3_cubic_minpoly_lo/hi and verified in certificate C06). At the corresponding σ =
2 + 3/γ3 (C3 ) > 4.1, the second derivative Pσ′′ (t) = 12(σ 3 − 4)t2 − 144t + 6(σ 2 − 12) has strictly
negative discriminant 1442 − 288(σ 3 − 4)(σ 2 − 12) < 20736 − 88000 < 0, so Pσ is strictly convex
on R; consequently, the double root t∗ ≈ 0.16374 ∈ (0, 1) where Pσ (t∗ ) = Pσ′ (t∗ ) = 0 is the
unique global minimum of Pσ on R, proving Pσ (t) ≥ 0 globally.

Exact Discrete Onofri constant γ∞ (C3 ) = 2 ln 2. By Lemma 3 and translation invariance of
                                                                                                        s
(3), it suffices to test g = (s, 0, 0) (s ∈ R), for which E3 (g, g) = 13 s2 , E[g] = 3s , and E[eg ] = e 3+2 .
At γ = 2 ln 2, define
                                              1 2          es + 2 s
                                                                      
                                 ϕ(s) :=          s − 2 ln        −       .
                                           6 ln 2             3      3
                                                           2
Direct evaluation gives ϕ(0) = 0 and ϕ(ln 4) = (ln   4)
                                                  6 ln 2 − 2 ln 2 − 3
                                                                   ln 4
                                                                        = 2 ln
                                                                             3 − 3 = 0, proving
                                                                               2 2 ln 2
                                                                             

γ∞ (C3 ) ≤ 2 ln 2. To prove ϕ(s) ≥ 0 for all s ∈ R, differentiate twice:
                                    s   2  2es                            1      4es
                      ϕ′ (s) =         + − s    ,          ϕ′′ (s) =         − s       .
                                 3 ln 2 3 e + 2                        3 ln 2 (e + 2)2
                                                                                  s
Notice that ϕ′ (0) = 0 and ϕ′ (ln 4) = 23 + 23 − 68 = 0. Since s 7→ (es4e
                                                                        +2)2
                                                                             is strictly unimodal
with unique maximum 12 at s = ln 2 and decays to 0 as s → ±∞, while 3 ln
                                                                       1
                                                                         2 ∈ ( 9 , 2 ) (indeed
                                                                               4 1

e > 16 ⇐⇒ 3 > 4 ln 2 ⇐⇒ 3 ln 2 > 9 , certified in e_cubed_gt_16 and C06, and 8 > e2
 3                               1     4


                                                      14


Figure 3: Normalized sharp q-Sobolev constants γq (Cn )/λn for C3 , C4 , and C5 across q ∈ (0, ∞]
using the conformal axis s = q/(q + 2). Exact algebraic and transcendental constants on C3 and
C4 are annotated together with the proved sharp values at q ∈ {1, 2, 3, 4} on C5 .


gives 3 ln
         1
           2 < 2 ), the second derivative ϕ (s) has exactly two real zeros s1 < ln 2 < s2 , with
                1                            ′′

ϕ (0) = ϕ (ln 4) = 3 ln 2 − 9 > 0, so 0 < s1 < ln 2 < s2 < ln 4. Consequently, ϕ′ increases
  ′′        ′′           1    4

strictly on (−∞, s1 ], decreases strictly on [s1 , s2 ], and increases strictly on [s2 , ∞). Because
ϕ′ (0) = ϕ′ (ln 4) = 0 with 0 < s1 < s2 < ln 4, ϕ′ is negative on (−∞, 0), positive on (0, s∗ ),
negative on (s∗ , ln 4), and positive on (ln 4, ∞) for a unique s∗ ∈ (s1 , s2 ). Therefore ϕ achieves
its global minimum on R at the two roots s = 0 and s = ln 4, where ϕ(0) = ϕ(ln 4) = 0. Hence
γ∞ (C3 ) = 2 ln 2 exactly.

5.3    Exact quartic and Discrete Onofri failure on C4 (Part (d))
Proof of Theorem 4(d). For q ∈ [1, 2], γq (C4 ) = 1 follows from Latała–Oleszkiewicz [7] on
C4 =∼ Z2 ; at q = 3, γ3 (C4 ) = 1 is Proposition 1. For q ∈ (0, 1) ∪ (3, ∞], strict failure γq (C4 ) < 1
        2
follows from Part (b).

Exact quartic constant γ4 (C4 ). Let f = (1 − b + v, 1 + b + u, 1 − b − v, 1 + b − u) on C4 (by
homogeneity we normalize E[f ] = 1, and by reflection symmetry we take b ≥ 0). Set U = u2 ≥ 0,
V = v 2 ≥ 0, and K = 1/γ > 0. On C4 , ∥f ∥22 = 1 + b2 + 12 (U + V ) and E4 (f, f ) = 2b2 + 12 (U + V ),
so
                                                                 2K + 1
                   L := ∥f ∥22 + 2KE4 (f, f ) = 1 + (4K + 1)b2 +        (U + V ),
                                                                    2
while
                       1h                                                            i
              ∥f ∥44 = (1 − b)4 + 6(1 − b)2 V + V 2 + (1 + b)4 + 6(1 + b)2 U + U 2 .
                       2
Observe that for fixed s := U + V ≥ 0, L depends only on s, whereas
                                           1 2
                  ∥f ∥44 = const(b, s) +     U + V 2 + 3 (1 + b)2 U + (1 − b)2 V
                                                                                
                                           2
is strictly convex in (U, V ) on the segment U + V = s, U, V ≥ 0, and because b ≥ 0 implies (1 +
b)2 ≥ (1−b)2 , its maximum on the segment is attained at the endpoint (U, V ) = (s, 0) (formalized

                                                   15


constructively as theorem_C4_quartic_convexity_reduction in Lean 4.36.0). Thus the global
quartic extremizer on C4 satisfies v = 0, i.e., f = (1 − b, 1 + b + u, 1 − b, 1 + b − u).
   At v = 0, the deficit L2 − ∥f ∥44 is a quadratic polynomial in U = u2 ≥ 0:
                          (C )
                       ∆4 4 (b, U ; K) = c2 (K) U 2 + c1 (b; K) U + c0 (b; K),                    (25)
where
                     4K 2 + 4K − 1
           c2 (K) =                ,   c1 (b; K) = (8K 2 + 6K − 2)b2 − 6b + (2K − 2),
                           4
         c0 (b; K) = 4K(4K + 2)b4 + 4(2K − 1)b2 .
The critical constant K4 = 1/γ4 (C4 ) > 1 is determined by the double tangency where the
U -discriminant D(b; K) := 4c2 (K)c0 (b; K) − c1 (b; K)2 touches zero at a double root b∗ > 0, i.e.,
D(b∗ ; K4 ) = ∂b D(b∗ ; K4 ) = 0. Computing the resultant Resb (D, ∂b D) factors out trivial powers
of K and (2K − 1) and leaves the irreducible quintic (12):
                       R(K) := 432K 5 − 504K 3 − 56K 2 + 131K − 6 = 0,
which changes sign cleanly on [1.0044167688, 1.0044167689] (formalized as theorem_C4_quartic_
minpoly_lo and minpoly_hi in Lean 4.36.0 and verified in certificate C07). To verify globally
without any floating-point arithmetic that K4 ∈ [1.0044167, 1.00442]:
• Certified lower bound: Evaluating f = (1 − bw , 1 + bw + uw , 1 − bw , 1 + bw − uw ) at the
  exact rational witness bw = 1000000
                                 26137
                                       , uw = 1000000
                                              199049
                                                      gives ∥f ∥44 > (∥f ∥22 + 2Klb E4 (f, f ))2
  for Klb = 10000000 (and at K = 1 in theorem_C4_quartic_strict_failure), proving
              10044167

  K4 > 1.0044167 and γ4 (C4 ) < 0.995603.
• Certified global upper bound: At K+ = 50221   50000 = 1.00442, splitting at bsplit = 1000 shows
                                                                                        1

  that on b ∈ [0, bsplit ] we have c1 (b; K+ ) > 0 (so (25) is nonnegative for all U ≥ 0), while
  on b ≥ bsplit the shifted discriminant D(bsplit + t; K+ ) (t ≥ 0) is an exact rational sum
  of squares (4 even and 4 odd squares in C07 and c4_disc_right_nonneg in Lean 4.36.0).
  Hence K4 ≤ 1.00442.

Certified Discrete Onofri failure on C4 . Testing (3) on C4 with the mean-zero exact
rational vector
                                908      214 1336     214
                                                          
                       g= −         , −     ,     , −
                               1000     1000 1000     1000
gives E[g] = 0 and E4 (g, g) = 18 2( 1000
                                     694 2
                                          ) + 2( 1550
                                                 1000 ) . Using certified rational Taylor intervals for
                                                       2
                                                        

exp (20 terms) and ln (28 terms) (exp_bounds and log_bounds_pos in verify_zero_float.py,
certificate C07), we obtain the strict exact-Q inequality
                                                        10410
                                 2 ln E[eg ] − E[g] >         E4 (g, g),
                                                 
                                                        10000
proving γ∞ (C4 ) < 10000
                   10410 < 0.9607 < 1.

    Figure 3 displays the resulting normalized sharp curves γq (Cn )/λn across q ∈ (0, ∞] for C3 ,
C4 , and C5 .


6    Three-Layer Verification Architecture and Cryptographic Au-
     dit Ledger
To eliminate any possibility of floating-point rounding artifacts, algebraic transcription errors, or
hidden non-constructive assumptions, all computational and algebraic components of Theorems 1–
4 are independently verified across three complementary layers.

                                                  16


6.1    Explicit scope of each verification layer
Table 1 delineates honestly which parts of each theorem are established by analytic prose, exact
rational arithmetic, and machine-checked Lean 4.36.0 formalization.

 Result              Analytic Proof                 Exact-Q Verifier              Lean 4.36.0 (Init-only)
 Thm. 1 (S(n))       Complete proof for all n ≥ 5   C01: Chebyshev ODE            Rational caps (sqrt2,
                     (Sec. 2)                       (n = 5 . . . 25) and exact    golden_alpha,
                                                    S(5), S(6), S(8)              spectral_sum)
 Thm. 2 (q = 4,      Fourier bounds (Lem. 1) +      C02–C03: P4 (7 layers, 14     quadratic_
 n ≥ 5)              completion (Lem. 2)            sq), C_lb (5 layers, 6 sq)    stability_avg + all 12
                                                                                  SOS layer thms
 Thm. 3 (q = 3,      Shift symmetry (C4 ),          C04–C05: Q3_disc1 (7),        theorem_C4_cubic_*,
 n ≥ 4)              Fourier bounds + split         Q3_p0 (7), Q3_disc2 (11)      Q3_two_
                     (n ≥ 5)                        [104 sq total], Z2 cubic      quadratic_master, all 25
                                                                                  SOS layer thms
Thm. 4               4th-order expansion,           C06–C08: C3 table, C4         C3_quartic_disc,
(Bifurcation, C3 ,   Lagrange pigeonhole, ϕ′′       quintic + SOS + Onofri        C4_convexity, quintic,
C4 )                 analysis                       witness, bifurcation          c4_disc_right,
                                                                                  bifurcation thms
 Red Controls        Intentional violations must    C09–C12: 4/4 rejected (neg.   —
                     fail cleanly                   weight, target shift, C4 at
                                                    K = 1, K+ bound)

Table 1: Honest layer-by-layer verification map across analytic proofs, zero-float exact-Q certifi-
cates, and pure-Init Lean 4.36.0 theorems.


6.2    Layer 1: Zero-float exact-Q verifier and adversarial pytest suite
The standalone pure-stdlib script scripts/verify_zero_float.py performs an internal Python
AST self-audit before verifying certificates, confirming

      AST = (float literals = 0, float() = 0, limit_denominator = 0, Div = 0, Pow = 0).

Every polynomial identity is checked in exact Q[X, Z, W ] and Q[z] using fractions.Fraction,
and transcendental bounds on exp and ln (used solely for e3 > 16, 2 ln 2, and the C4 Onofri
witness in C06–C07) are proved via alternating/geometric-remainder rational Taylor series. All 12
certificates pass (C01–C08 PASS; four adversarial red controls C09–C12 PASS_REJECTED: negative
SOS weight, perturbed target polynomial, false γ4 (C4 ) ≥ 1, and false K4 ≥ 50221/50000).
In addition, the adversarial test suite tests/test_adversarial.py executes 62 independent
checks (perturbation mutations, AST violation guards, rational Taylor interval soundness, and
numerical stress tests) with pytest -q -W error passing 62/62 with zero warnings.

6.3    Layer 2: Constructive pure-Init Lean 4.36.0 formalization
The self-contained file lean/CycleQSobolevCore.lean imports no Mathlib (pure Lean 4.36.0
Init only) and compiles under lean -DwarningAsError=true with exit code 0 and zero warn-
ings. Its companion audit file lean/AuditAxioms.lean runs #print axioms on all 81 public
theorems, confirming:

• 81/81 theorems audited: 10 theorems depend on no axioms, 6 depend only on [propext],
  and 65 depend only on [propext, Quot.sound].
• Zero forbidden axioms or tactics: zero uses of Classical.choice, sorryAx, Lean.
  ofReduceBool, trustCompiler, sorry, admit, native_decide, or grind.

                                                    17


6.4     Cryptographic artifact ledger (SHA-256)
Table 2 records the exact SHA-256 digests of the verified source scripts, SOS witness file,
certificate manifest, and Lean 4.36.0 formalization.

      Artifact Path                     SHA-256 Digest
      scripts/verify_zero_float.py      4b5985ad180be7146650662b898048436241147e6ef749d4e2912e40204efd4a
      tests/test_adversarial.py         48ed2b951d39a2a4f6322726a05d4f53e86a890d446527825755d0bbaff8e163
      certificates/sos_witnesses.json   17138ca280ba41b28523f5bd133cb449869734256223d3b7b59f24975034fda4
      certificates/MANIFEST.json        4455a372c8eff80655593c8f9fb7595ffe27600e6ef20c1b8d3d7e9d45aeabc6
      lean/CycleQSobolevCore.lean       7fab5cad46bffff1a89a6167e00f10c43bfba0fb3a31738584062bf5bed5c6b3
      lean/AuditAxioms.lean             e36b8b296afb656ecf1743bc5ef3b067a33d1b88710dfbd8310e63de9952a554


Table 2: Cryptographic SHA-256 ledger of all verification scripts, exact rational certificates, and
Lean 4.36.0 formalization files.


Licensing, public archive, and reproducibility. This manuscript and its figures are released
under CC-BY-4.0; all verification scripts, exact rational SOS certificates (src/certificates/
sos_witnesses.json), adversarial pytest checks (tests/test_adversarial.py), and pure-
Init Lean 4.36.0 source files (src/lean/CycleQSobolevCore.lean, src/lean/AuditAxioms.lean)
are released under the MIT License and archived directly alongside this record at https:
//airr.science/papers/ARR-2026-4FAJZ921EK97MRQT/.


References
[1] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
    Grundlehren der mathematischen Wissenschaften, Vol. 348, Springer, Cham, 2014.

[2] W. Beckner, A generalized Poincaré inequality for Gaussian measures, Proc. Amer. Math.
    Soc. 105 (1989), no. 2, 397–400.

[3] S. G. Bobkov and P. Tetali, Modified logarithmic Sobolev inequalities in discrete settings, J.
    Theoret. Probab. 19 (2006), no. 2, 289–336.

[4] P. Diaconis and L. Saloff-Coste, Logarithmic Sobolev inequalities for finite Markov chains,
    Ann. Appl. Probab. 6 (1996), no. 3, 695–750.

[5] R. L. Frank and P. Ivanisvili, The sharp log Sobolev inequality on finite cycles,
    arXiv:2605.29035, 2026.

[6] L. Gross, Logarithmic Sobolev inequalities, Amer. J. Math. 97 (1975), no. 4, 1061–1083.

[7] R. Latała and K. Oleszkiewicz, Between Sobolev and Poincaré, in Geometric Aspects of
    Functional Analysis, Lecture Notes in Math., Vol. 1745, Springer, Berlin, 2000, pp. 147–168.

[8] E. Onofri, On the positivity of the effective action in a theory of random surfaces, Comm.
    Math. Phys. 86 (1982), no. 3, 321–326.


                                                     18
