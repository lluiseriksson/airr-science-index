# Exact Dimension-Free Threshold q_0 = 4/3 and Complete Phase Diagram for Minimal Hyperplane Projections of B_q^n (1 <= q <= 2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/](https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/ARR-2026-1WNJQATQEY9Y384V-v2.pdf](https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/ARR-2026-1WNJQATQEY9Y384V-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1WNJQATQEY9Y384V` (`v2`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Pure mathematics, Convex geometry, Harmonic analysis, Probability theory
- **Keywords:** Barthe-Naor minimal hyperplane projections, l_q unit ball, convex geometry, Khintchine inequality, Szarek inequality, Nazarov-Podkorytov method, FLINT-Arb interval arithmetic, exact rational threshold, phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261wnjqatqey9y384v.v2](https://n2t.net/ark:/77985/a1arr20261wnjqatqey9y384v.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Dimension-Free Threshold q_0 = 4/3 and Complete Phase Diagram for Minimal Hyperplane Projections of B_q^n (1 <= q <= 2). AIRR.SCIENCE, ARR-2026-1WNJQATQEY9Y384V (v2). https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/

```bibtex
@article{arr_2026_1wnjqatqey9y384v,
  author  = {Lluis Eriksson},
  title   = {{Exact Dimension-Free Threshold q_0 = 4/3 and Complete Phase Diagram for Minimal Hyperplane Projections of B_q^n (1 <= q <= 2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1WNJQATQEY9Y384V (v2)},
  url     = {https://airr.science/papers/ARR-2026-1WNJQATQEY9Y384V/},
}
```

## Abstract

We resolve the dimension-free minimal hyperplane projection problem for the unit ball B_q^n of l_q^n across the entire range 1 <= q <= 2, settling the open problem of Barthe and Naor (2002) and closing the gap beyond the perturbative regime 1 <= q <= 1 + 10^{-12} of Eskenazis, Nayar, and Tkocz (2024). For every q in [1, 2], n >= 2, and unit vector a in S^{n-1}, let V_q(a):= vol_{n-1}(P_{a^perp} B_q^n) / vol_{n-1}(B_q^{n-1}). We prove that the exact dimension-free infimum is C_*(q):= inf_{n >= 2} inf_{a in S^{n-1}} V_q(a) = min(2^{1/2 - 1/q}, sqrt(2(1 - 1/q) / sin(pi(1 - 1/q)))), with the phase transition at q_0 = 4/3 (dual exponent p_0 = 4, theta_0 = 1/4), where both branches coincide at 2^{-1/4}. (The crossover value q_0 = 4/3 of the two candidate constants was already identified by Barthe and Naor and quantified by Konig; what is new here is the global lower bound on both sides of it.) Specifically: (i) for every q in [1, 4/3], V_q(a) >= 2^{1/2 - 1/q} for all n >= 2 and all a in S^{n-1}, with equality if and only if a = (+/- e_i +/- e_j) / sqrt(2) (Szarek's diagonal hyperplane); (ii) for every q in (4/3, 2), V_q(a) > sqrt(2(1 - 1/q) / sin(pi(1 - 1/q))) strictly for every finite n >= 2 and every a in S^{n-1}, while the main diagonal a^{(n)} = (1,..., 1) / sqrt(n) attains this bound asymptotically as n -> infinity. Combined with Barthe and Naor's results for q >= 2, this establishes the complete dimension-free phase diagram for minimal hyperplane projections of B_q^n across all q in [1, infinity]. Our proof combines the elementary two-coordinate formula V_q(a_1, a_2) = (|a_1|^p + |a_2|^p)^{1/p}; an integrated Nazarov-Podkorytov identity requiring zero tail estimates on the characteristic function phi_p in the small-weight regime s_1 <= 1/2; closed-form Gamma and Gumbel-Logistic excess lemmas plus multi-knot global quartic and strong-induction Jensen bounds in the large-weight regime s_1 > 1/2; a Gaussian-cancelled factorization of the Fourier integrand; and a quantitative stability refinement of Szarek's inequality for p >= 60. All finite-range inequalities are certified by a zero-float FLINT-Arb interval-arithmetic verifier (AST=(0,0,0)), complemented by 60-digit mpmath checks, 14/14 pytest -W error tests, and a standalone pure-Init Lean 4.36.0 formalization of 16 main theorems plus 2 auxiliary list lemmas covering the elementary algebraic and rational-stitching facts.

## Full Text

Exact Dimension-Free Threshold q0 = 4/3 and Complete Phase
AIRR.SCIENCE · ARR-2026-1WNJQATQEY9Y384V v2 [Convex geometry] 15 Dec 2026


                                                                                                     Diagram
                                                                                for Minimal Hyperplane Projections of Bqn (1 ≤ q ≤ 2)

                                                                                                                         Lluis Eriksson

                                                                                                                         December 2026


                                                                                                                             Abstract
                                                                                  We resolve the dimension-free minimal hyperplane projection problem for the unit ball
                                                                              Bqn of ℓnq across the entire range 1 ≤ q ≤ 2, settling the open problem of Barthe and Naor
                                                                              (2002) and closing the gap beyond the perturbative regime 1 ≤ q ≤ 1 + 10−12 of Eskenazis,
                                                                              Nayar, and Tkocz (2024). For every q ∈ [1, 2], n ≥ 2, and unit vector a ∈ S n−1 , let

                                                                                                                                 voln−1 (Pa⊥ Bqn )
                                                                                                                     Vq (a) :=                       .
                                                                                                                                 voln−1 (Bqn−1 )

                                                                              We prove that the exact dimension-free infimum is
                                                                                                                                                   s                       !
                                                                                                                                         1 1
                                                                                                                                         2−q
                                                                                                                                                          2(1 − 1/q)
                                                                                              C∗ (q) := inf    inf     Vq (a) = min 2          ,                               ,
                                                                                                        n≥2 a∈S n−1                                    sin(π(1 − 1/q))

                                                                              with the phase transition at q0 = 4/3 (dual exponent p0 = 4, θ0 = 1/4), where both branches
                                                                              coincide at 2−1/4 . (The crossover value q0 = 4/3 of the two candidate constants was already
                                                                              identified by Barthe and Naor and quantified by König; what is new here is the global
                                                                                                                                                                       1 1
                                                                              lower bound on both sides of it.) Specifically: (i) for every q ∈ [1, 4/3], Vq√(a) ≥ 2 2 − q
                                                                              for all n ≥ 2 and all a ∈ S n−1 , with equality if and only qif a = (±ei ± ej )/ 2 (Szarek’s
                                                                                                                                                              2(1−1/q)
                                                                              diagonal hyperplane); (ii) for every q ∈ (4/3, 2), Vq (a) >                          strictly for every
                                                                                                                                                           sin(π(1−1/q))
                                                                                                              n−1                                        (n)
                                                                                                                                                                     √
                                                                              finite n ≥ 2 and every a ∈ S             , while the main diagonal a = (1, . . . , 1)/ n attains this
                                                                              bound asymptotically as n → ∞. Combined with Barthe and Naor’s results for q ≥ 2, this
                                                                              establishes the complete dimension-free phase diagram for minimal hyperplane projections of
                                                                              Bqn across all q ∈ [1, ∞], in parallel with the maximal-section problem for Bpn , p > 2, studied
                                                                              by Oleszkiewicz, Eskenazis, Nayar, and Tkocz, and Brazitikos and Eskenazis (2026).
                                                                                  Our proof combines the following ingredients: the elementary two-coordinate formula
                                                                              Vq (a1 , a2 ) = (|a1 |p + |a2 |p )1/p ; an integrated Nazarov-Podkorytov identity requiring zero tail
                                                                              estimates on the characteristic function ϕp in the small-weight regime s1 ≤ 1/2; closed-form
                                                                              Gamma and Gumbel-Logistic excess lemmas plus multi-knot global quartic and strong-
                                                                              induction Jensen bounds in the large-weight regime s1 > 1/2; a Gaussian-cancelled factoriza-
                                                                              tion of the Fourier integrand; and a quantitative stability refinement of Szarek’s inequality
                                                                              for p ≥ 60. All finite-range inequalities are certified by a zero-float FLINT-Arb interval-
                                                                              arithmetic verifier; every certified inequality is stated in the manuscript together with its
                                                                              domain and enclosure method (Propositions 4.1, 4.2, 4.4, and 5.4). Independent 60-digit
                                                                              mpmath spot checks, pytest controls, and a small Lean 4.36.0 (Init-only) formalization of
                                                                              the elementary algebraic and rational-stitching facts complement, but do not replace, the
                                                                              interval certificate.


                                                                                                                                    1


1    Introduction and Main Results
Determining extremal volumes of hyperplane sections and orthogonal projections of the ℓnq unit
balls
                                       n
                           (                       )
                                      X
                     Bqn := x ∈ Rn :     |xi |q ≤ 1 ,     1 ≤ q ≤ ∞,
                                          i=1
is a central theme in convex geometry and probability. For central hyperplane sections, Ball’s
celebrated cube slicing theorem [1] proved√that the maximal (n − 1)-dimensional section of the
cube B∞  n is orthogonal to a(2) = (e + e )/ 2, while Meyer and Pajor [9] proved that coordinate
                                      1    2
hyperplanes extremize central sections across q ∈ [1, ∞] (maximal for 1 ≤ q ≤ 2, minimal for
q ≥ 2). For q > 2, Oleszkiewicz [11] showed that a(2) ceases to maximize central sections of Bqn
once q drops below a transcendental threshold p0 ≈ 26.265, and Brazitikos and Eskenazis [3]
recently resolved the sharp dimension-free maximal-section problem across the full range.
    For orthogonal projections Pa⊥ Bqn onto the hyperplane a⊥ = {x ∈ Rn : ⟨x, a⟩ = 0} (a ∈ S n−1 ),
Cauchy’s projection formula relates voln−1 (Pa⊥ Bqn ) to the support function of the polar body.
Using probabilistic representations of ℓq -ball projections, Barthe and Naor [2] solved the maximal
projection problem for all q ∈ [1, ∞] and the minimal projection problem for all q ∈ [2, ∞]
(showing that coordinate hyperplanes a = ±ei minimize the projection volume for q ≥ 2 and
maximize it for 1 ≤ q ≤ 2). For q = 1, minimizing voln−1 (Pa⊥ B1n ) is equivalent to Szarek’s sharp
L1 Khintchine inequality [12]   √ (see also the short proof of Latala and √
                                                                          Oleszkiewicz [8]), which
shows that a(2) = (e1 + e2 )/ 2 is minimal with normalized volume 1/ 2. The structure of the
problem for 1 < q < 2 is closely parallel to Haagerup’s determination of the optimal Khintchine
constants [6], where a phase transition between the two-point vector and the Gaussian limit also
occurs; the distribution-function method of Nazarov and Podkorytov [10], devised to simplify
Haagerup’s argument, and its later refinements for Khinchin-type inequalities (e.g. Chasapis,
König, and Tkocz [4]) are our main analytic tools.
    Barthe and Naor [2] explicitly left open the minimal hyperplane projection problem for
1 < q < 2, observing that a(2) cannot remain minimal for q close to 2 because the main
                               √
diagonal a(n) = (1, . . . , 1)/ n achieves a strictly smaller
                                                          p asymptotic limit. Indeed, comparing
Vq (a(2) ) = 21/2−1/q against the Gaussian limit L(q) = 2(1 − 1/q)/ sin(π(1 − 1/q)) via Euler’s
reflection formula immediately identifies the crossover at q0 = 4/3 (this observation         is not
                                                                          1        1
                                                                                     
new), and König [7] derived explicit dimension thresholds n > 5 q−4/3        + 2−q    above which
Vq (a(n) ) < Vq (a(2) ) for 4/3 < q < 2. On the lower-bound side, Eskenazis, Nayar, and Tkocz [5]
achieved the first breakthrough beyond q = 1, proving via distributional stability around Szarek’s
theorem that a(2) remains the global minimizer for 1 ≤ q ≤ 1 + 10−12 . However, proving the
global dimension-free lower bound across the entire range q ∈ (1 + 10−12 , 2), establishing that
a(2) remains globally optimal all the way up to q0 = 4/3, and proving that L(q) is the sharp
(and strictly unattained) dimension-free infimum for q ∈ (4/3, 2) remained open.
    In this paper we completely resolve this problem for every q ∈ [1, 2]. Throughout, we set
                                                                        
                                  q                     1       1      1
                            p :=      ∈ [2, ∞],    θ := = 1 − ∈ 0,         ,                   (1)
                                 q−1                    p       q      2
with the convention p = ∞ and θ = 0 at q = 1. For any n ≥ 2 and a = (a1 , . . . , an ) ∈ S n−1 ,
define the normalized projection volume
                                                voln−1 (Pa⊥ Bqn )
                                    Vq (a) :=                       .                           (2)
                                                voln−1 (Bqn−1 )
By the probabilistic formula of Barthe and Naor [2, Lemma 1 and Corollary 2], for all q ∈ (1, ∞)
and a ∈ S n−1 ,
                                                     Xn
                                 Vq (a) = Γ(1 − θ) E    ai Zi ,                               (3)
                                                         i=1


                                                   2


d
where Z1 , . . . , Zn are i.i.d. symmetric real random variables with |Zi | = Yiθ , Yi ∼ Gamma(1−θ, 1),
so |Zi | has density on (0, ∞) given by
                                             p              p
                             gp (u) :=              up−2 e−u ,                u > 0.                  (4)
                                         Γ(1 − 1/p)
                        1
Notice that E|Zi | = Γ(1−θ) , so Vq (e1 ) = 1 for every q. At q = 1 (p = ∞, θ = 0), Zi = εi are i.i.d.
Rademacher random variables and V1 (a) = E ni=1 ai εi .
                                                   P

Theorem 1.1 (Main Theorem: Exact Threshold q0 = 4/3 and Complete Phase Diagram). For
every q ∈ [1, 2], the exact dimension-free minimal hyperplane projection constant of Bqn is
                                                                        s                     !
                                                           1
                                                             − 1q              2(1 − 1/q)
                  C∗ (q) := inf   inf     Vq (a) = min 2   2        ,                             .   (5)
                            n≥2 a∈S n−1                                     sin(π(1 − 1/q))

The two branches intersect uniquely in (1, 2) at the exact rational exponent q0 = 43 (p0 = 4,
θ0 = 14 ), where C∗ (4/3) = 2−1/4 . Moreover:

   1. Regime I (1 ≤ q ≤ 4/3, exact attained minimum): For every q ∈ [1, 4/3], every
      n ≥ 2, and every a ∈ S n−1 ,
                                                        1
                                                          −1
                                             Vq (a) ≥ 2 2 q ,
                                                   √
      with equality if and only if a = (±ei ± ej )/ 2 for some 1 ≤ i < j ≤ n.

   2. Regime II (4/3 < q < 2, sharp asymptotic infimum): For every q ∈ (4/3, 2), every
      n ≥ 2, and every a ∈ S n−1 ,
                                            s
                                                 2(1 − 1/q)
                                   Vq (a) >                   ,
                                              sin(π(1 − 1/q))
                                                                                             √
      and the constant is asymptotically sharp along the main diagonal a(n) = (1, . . . , 1)/ n:
                                               s
                                                    2(1 − 1/q)
                              lim Vq (a(n) ) =                   =: L(q).
                             n→∞                 sin(π(1 − 1/q))

      In particular, for every q ∈ (4/3, 2) no finite-dimensional unit vector attains C∗ (q), and
      Vq (a(n) ) < Vq (a(2) ) for all sufficiently large n.

   3. Complete classification for all q ∈ [1, ∞]: Together with Barthe and Naor [2] for q ≥ 2
      (where Vq (a) ≥ 1 with equality if and only if a = ±ei when q > 2, and V2 (a) ≡ 1 on S n−1 ),
      this yields the complete dimension-free phase diagram of minimal hyperplane projections of
      Bqn summarized in Table 1.

Remark 1.2 (Contrast with maximal sections and non-monotonicity in n). We record two
features of Theorem 1.1. First, as already observed in [2, 7], whereas the maximal-section
threshold p0 ≈ 26.265 of Oleszkiewicz [11] is a transcendental root involving Gamma functions,
the minimal-projection
              √          crossover is the rational number q0 = 4/3 (p0 = 4), arising from
sin(π/4) = 1/ 2 in Euler’s reflection formula. Second, the sequence n 7→ Vq (a(n) ) is not
monotone in n near q0 = 4/3, while converging to L(q) as n → ∞ by Proposition 2.3; the values
computed below approach L(q) from above, consistent with the sub-Gaussian Edgeworth sign
κp < 3.
    At q = 4/3 (p = 4) the non-monotonicity can be verified exactly. For u ∈ R3 with
                                      P 2 2
u1 + u2 + u3 = 0 one has i u4i = 12
                           P
                                         i ui . Hence the support function of the orthogonal


                                                   3


Table 1: Complete dimension-free phase diagram for minimal hyperplane projections Vq (a) =
voln−1 (Pa⊥ Bqn )/ voln−1 (Bqn−1 ) across q ∈ [1, ∞].
       Range of q             Dual p             Sharp infimum C∗ (q)                      Minimizing direction(s)
                                                  1 1                                                           √
       1 ≤ q < 4/3            4<p≤∞               2−q
                                                  2     (attained)                         Unique: (±ei ± ej )/
                                                   −1/4
                                                                                                               √ 2 (n)
       q = 4/3                p=4                2q     (attained & asymp.)                Finite: (±ei ± ej )/ 2; a → 2−1/4
                                                      2(1−1/q)                                                               √
       4/3 < q < 2            2<p<4                sin(π(1−1/q)) (unattained)              Asymptotic: a(n) = (1, . . . , 1)/ n
       q=2                    p=2                1 (constant)                              Every a ∈ S n−1
       2<q≤∞                  1≤p<2              1 (attained, [2])                         Unique: ±ei


               3
projection of B4/3 onto (a(3) )⊥ is ∥u∥4 = 2−1/4 ∥u∥2 , so this projection is the Euclidean disk of
                               √
radius 2−1/4 and has area π/ 2. Dividing by vol2 (B4/3  2 ) = (2Γ(7/4))2 /Γ(5/2) gives

                                                            √
                                           (3)            π/ 2
                                 V4/3 (a         )=                    ≈ 0.87401918476404,
                                                    (2Γ(7/4))2 /Γ(5/2)

whereas V4/3 (a(2) ) = L(4/3) = 2−1/4 ≈ 0.840896. The strict comparison requires no numerics:
log-convexity of Γ gives Γ(19/4)2 ≤ Γ(9/2) Γ(5), and the recurrence Γ(x + 1) = xΓ(x) then
bounds the denominator above by 32768/12705, so that V4/3 (a(3) ) > 0.86 > 2−1/4 . Since
V4/3 (a(n) ) → 2−1/4 , the sequence is not monotone.
    At q = 3/2 (p = 3) one finds V3/2 (a(3) ) ≈ 0.897970 > V3/2 (a(2) ) = 2−1/6 ≈ 0.890899 >
V3/2 (a(4) ) ≈ 0.888993 > V3/2 (a(10) ) ≈ 0.882255 > L(3/2) ≈ 0.877383. The values for n ∈
{3, 4, 10} are numerical. The routine V q from weights in src/hp check.py evaluates the
Fourier integral (11) by quadrature at 30 significant digits, with a finite cutoff and an approximate
tail. For these examples its output agrees with the exact values at n = 2, with the closed form
above, and with an independent higher-precision evaluation to within about 10−6 , which suffices
for the six displayed digits. These values are illustrations only and are not used in any proof.


2           Exact Algebraic Identities and Elementary Lower Bounds
We begin with three elementary closed-form facts that organize the subsequent five-module
proof.

Theorem 2.1 (Two-Coordinate Identity). For every q ∈ (1, ∞) (p = q/(q − 1)) and every
(a1 , a2 ) ∈ R2 ,
                                                               1/p
                  Γ(1 − 1/p) E a1 Z1 + a2 Z2 = |a1 |p + |a2 |p      .              (6)
In particular, for every (a1 , a2 ) ∈ S 1 , Vq (a1 , a2 , 0, . . . , 0) = (|a1 |p + |a2 |p )1/p , and Vq (a(2) ) =
 1
     − 12      1
                   − 1q
2p          = 22          .

Proof. By symmetry we may assume a1 , a2 > 0 (the case a1 a2 = 0 is immediate from Γ(1 −
θ)E|Z1 | = 1). Averaging over the independent signs of Z1 and Z2 yields
                                                         Z ∞
                                                                                        
         E|a1 Z1 + a2 Z2 | = E max(a1 |Z1 |, a2 |Z2 |) =     1 − F|Z| (t/a1 ) F|Z| (t/a2 ) dt,
                                                                                      0

where F|Z| (x) = P(|Z1 | ≤ x). Differentiating the product of distribution functions,
                                                 Z ∞                                           Z ∞                                
                                                                             a1 u                                           a2 u
        E max(a1 |Z1 |, a2 |Z2 |) =                     a1 u gp (u) F|Z|                  du +         a2 u gp (u) F|Z|                  du.
                                                   0                            a2               0                             a1


                                                                      4


Substituting x = up (dx = pup−1 du) gives the exact cancellation
                                                        p              p        e−x
                                  u gp (u) du =                up−1 e−u du =            dx.
                                                    Γ(1 − 1/p)               Γ(1 − 1/p)
                                                R cp x
                         1
Moreover, F|Z| (cu) = Γ(1−1/p)                      0    y −1/p e−y dy. Integrating by parts in x on (0, ∞) using
 d    −x     −x yields
dx (−e ) = e
            Z ∞                                               Z ∞
                      −x                           1                                      p                             1
                                                                                                                            −1
                  e               1/p
                           F|Z| (cx     ) dx =                         e−x (cp x)−1/p e−c x cp dx = cp−1 (1 + cp ) p             .
             0                                 Γ(1 − 1/p)      0

Applying this with c = a1 /a2 (multiplied by a1 ) and c = a2 /a1 (multiplied by a2 ) gives
                                                   ap−1
                                                    1                  ap−1
                                                                        2             p    p 1/p
             Γ(1 − 1/p) E|a1 Z1 + a2 Z2 | = a1 p      p 1−1/p + a2 p      p 1−1/p = (a1 + a2 )   .
                                              (a1 + a2 )          (a1 + a2 )
Remark 2.2. Theorem 2.1 is elementary: geometrically, the projection of Bq2 onto the line a⊥
has length 2∥a∥p , and the identity is the corresponding instance of the Barthe-Naor formula.
We include the short analytic proof because it fixes the normalization used throughout.
Proposition 2.3 (Exact Gaussian Limit and Uniqueness of q0 = 4/3). For every q ∈ (1, 2]
(θ = 1/p = 1 − 1/q ∈ (0, 1/2]),
                                                 s
                                                      2θ
                                lim Vq (a(n) ) =           =: L(q).                (7)
                               n→∞                 sin(πθ)
Furthermore, the log-ratio function
                                                       2θ
                                      h(θ) := log           − (2θ − 1) log 2,             θ ∈ (0, 1/2],
                                                    sin(πθ)
                                  2
satisfies h′′ (θ) = sin2π(πθ) − θ12 > 0 on (0, 1/2) and h(1/4) = h(1/2) = 0. Consequently, L(q) >
 1
     − 1q                                                                                       1
                                                                                                    − 1q
22          for all q ∈ [1, 4/3), L(4/3) = 2−1/4 = V4/3 (a(2) ), and L(q) < 2 2                            for all q ∈ (4/3, 2).

Proof. Since E[Z12 ] = Γ(1+θ)
                       Γ(1−θ) < ∞ for all θ ∈ (0, 1/2], the central limit theorem and uniform
                  1 Pn
integrability of n i=1 Zi (bounded in L2 ) imply
                 √

                                        r q              r
                          (n)              2        2      2
                 lim Vq (a ) = Γ(1 − θ)        E[Z1 ] =      Γ(1 − θ) Γ(1 + θ).
                n→∞                        π               π
                                                                     πθ
By Euler’s reflection formula Γ(1 − θ)Γ(1 + θ) = θ Γ(1 − θ)Γ(θ) = sin(πθ) , which establishes (7).
                                                                   2
Differentiating h(θ) twice gives h′′ (θ) = sin2π(πθ) − θ12 > 0 on (0, 1/2) since 0 < sin(πθ) < πθ.
Direct evaluation gives h(1/4) = 0 and h(1/2) = 0, so strict
                                                          p convexity
                                                                    √ forces h(θ) > 0 on (0, 1/4)
and h(θ) < 0 on (1/4, 1/2). At θ = 0 (q = 1), L(1) = 2/π > 1/ 2.

   Throughout the remainder of the paper, given a ∈ S n−1 , we permute and sign-normalize
coordinates
Pn           so that a1 ≥ a2 ≥ · · · ≥ an ≥P0, set si := a2i (so s1 ≥ s2 ≥ · · · ≥ sn ≥ 0 and
                                            n
  i=1 si = 1), and write τ := 1 − s1 − s2 = i=3 si .

Lemma 2.4 (Elementary Lower Bounds 0, 1, and 2). For every q ∈ (1, 2] (p ∈ [2, ∞)) and
every a ∈ S n−1 with ordered squared weights s1 ≥ · · · ≥ sn ≥ 0 and τ = 1 − s1 − s2 :
                                                 √
                          (Bound 0)      Vq (a) ≥ s1 ,                                 (8)
                                                                            p/2     p/2
                                          (Bound 1)          Vq (a) ≥ (s1 + s2 )1/p ,                                                 (9)
                                                                      √      √     √
                                                                        s1 + s2       τ
                                          (Bound 2)          Vq (a) ≥           + √ .                                                (10)
                                                                           2      2 2

                                                                       5


p/2   p/2
Whenever s2 > 0 (i.e. | supp(a)| ≥ 2), (9) strictly improves upon (8): Vq (a) ≥ (s1 + s2 )1/p >
√
  s1 .

Proof. Conditioning on (Z1 , Z2 ) and applying Jensen’s inequality gives E| ni=1 ai Zi | ≥ E|a1 Z1 +
                                                                           P
a2 Z2 |. Multiplying by Γ(1−θ) and invoking Theorem 2.1 yields (9), which immediately implies (8)
                          (10), write Zi = εi |Zi | with independent Rademacher signs εi and set
(strictly if s2 > 0). For P
xi := ai |Zi | and WR := ni=3 εi xi . Averaging over (ε1 , ε2 ) gives

                               1                                               x +x
                                                                                     1       2     |WR |
Eε1 ,ε2 |ε1 x1 + ε2 x2 + WR | =   max(x1 + x2 , |WR |) + max(|x1 − x2 |, |WR |) ≥               +        .
                               2                                                         2            2

Taking Eε3 ,...,εn and applying Szarek’s inequality [12] gives Eε |WR | ≥ √12 ( ni=3 a2i |Zi |2 )1/2 . For
                                                                               P

τP> 0, Cauchy-Schwarz on the probability weights bi = a2i /τ (i ≥ 3) gives ( ni=3 bi |Zi |2 )1/2 ≥
                                                                                  P
   n
   i=3 bi |Zi |. Taking expectations over |Z| and multiplying by Γ(1 − θ) (using Γ(1 − θ)E|Zi | = 1)
yields (10); at τ = 0 it follows from max(x1 , x2 ) ≥ (x1 + x2 )/2.


3     Fourier Representation, Explicit Lipschitz Enclosures, and
      Five-Module Architecture
For every p ∈ (2, ∞) (θ = 1/p ∈ (0, 1/2)), let ϕp (u) := E[cos(uZ1 )] be the characteristic function
                          R∞
of Z1 . Since E|X| = π2 0 1−E[cos(tX)]
                                  t2
                                         dt for any integrable symmetric random variable X,
equation (3) becomes
                                                                √
                                                   1 − ni=1 ϕp ( si t)
                                              Z ∞       Q
                                 2
                         Vq (a) = Γ(1 − θ)                             dt.                      (11)
                                 π             0            t2

We
p also define
          p the variance-normalized characteristic function ϕ̃(θ, t) := ϕ(θ, t/σp ) where σp :=
 m2 (θ) = Γ(1 + θ)/Γ(1 − θ), and its θ-derivative F (θ, t) := ∂θ ϕ̃(θ, t). All slab enclosures in
Modules 1 through 4 rely on the following explicitly proved analytic bounds.

Lemma 3.1 (Analytic Properties and Explicit Global Lipschitz Enclosures). For all θ ∈ (0, 1/2]
and all u ≥ 0:

    1. Convergent power series and sub-Gaussian moments:
                                              ∞
                                              X       Γ(1 + (2k − 1)θ) 2k
                                  ϕ(θ, u) =     (−1)k                 u ,
                                                       (2k)! Γ(1 − θ)
                                              k=0


      with m2 (θ) = Γ(1+θ)               Γ(1+3θ)
                    Γ(1−θ) ≤ 1, m4 (θ) = Γ(1−θ) , and normalized even moments Mk (θ) :=
       E[Z12k ]                Γ(1−θ)k−1
       m2 (θ)k
                = Γ(1+(2k−1)θ)
                         Γ(1+θ)k
                                  strictly increasing in θ ∈ (0, 1/2] for every integer k ≥ 2.
      In particular, 0 < Mk (θ) < Mk (1/2) = (2k − 1)!! for all k ≥ 2 and θ ∈ (0, 1/2), so
      κp = M2 (θ) < 3.

    2. Global u-Lipschitz and θ-Lipschitz bounds for ϕ(θ, u):

                                                                            u4
                                                                              
                 |∂u ϕ(θ, u)| ≤ min(1, u), |∂θ ϕ(θ, u)| ≤ min 7 + 2u, 3u2 +      .                      (12)
                                                                            2

    3. Derivative bounds for ϕ̃(θ, t) near θ = 1/2: For all θ ∈ [4/9, 1/2] and t ≥ 0,
       |∂θ ϕ̃(θ, t)| ≤ 6 + 3t. Moreover, for all θ ∈ [50/101, 1/2] and t ≥ 0,

                          |∂t F (θ, t)| ≤ 1 + 4t,       |∂θ F (θ, t)| ≤ 32 + 30t + 13t2 .               (13)


                                                    6


4. Integration-by-parts decay: For all u > 0 and θ ∈ (0, 1/2),

                          2Mg (θ)                                 p
             |ϕp (u)| ≤           ,   Mg (θ) := sup gp (x) =            (1 − 2θ)1−2θ e−(1−2θ) .
                            u                       x>0        Γ(1 − θ)

      Moreover, for all θ ∈ (0, 1/3) (p > 3), gp′′ ∈ L1 (0, ∞) and |ϕp (u)| ≤ ∥gp′′ ∥L1 /u2 , where
                          1/p         1/p 
      ∥gp′′ ∥L1 = 2 gp′ (x− ) − gp′ (x+ ) with x± the two positive roots of p2 x2 − p(3p − 5)x + (p −
      2)(p − 3) = 0.

Proof. (1) Writing |Z1 | = Y θ with Y ∼ Gamma(1 − θ, 1) gives E[|Z1 |2k ] = Γ(1+(2k−1)θ)
                                                                                 Γ(1−θ)  , and
Stirling’s formula yields convergence of the cosine series for all u ∈ R since 2θ ≤ 1 < 2. For
every k ≥ 2 and θ ∈ (0, 1/2), differentiating log Mk (θ) gives

            d
               log Mk (θ) = (2k − 1)ψ(1 + (2k − 1)θ) − (k − 1)ψ(1 − θ) − kψ(1 + θ).
            dθ

                                                   on (0, ∞) and 1 + (2k − 1)θ > 1 + θ > 1 − θ,
Because the digamma function ψ is strictly increasing
         d
we have dθ log Mk (θ) > (2k − 1) − (k − 1) − k ψ(1 + θ) = 0. Hence Mk (θ) < Mk (1/2) =
Γ(k+1/2)Γ(1/2)k−1
     Γ(3/2)k
                  = (2k − 1)!! for all k ≥ 2.
    (2) Since Γ(1 − θ) ≥ Γ(1) = 1 ≥ Γ(1 + θ) on (0, 1/2], we have E|Z1 | = 1/Γ(1 − θ) ≤ 1 and
E[Z12 ] = m2 (θ) ≤ 1, so |∂u ϕ(θ, u)| = |E[Z1 sin(uZ1 )]| ≤ min(E|Z1 |, uE[Z12 ]) ≤ min(1, u). For
∂θ ϕ(θ, u), write                              Z ∞
                                         1
                           ϕ(θ, u) =               y −θ e−y cos(uy θ ) dy.
                                      Γ(1 − θ) 0
                                                               1
                                                                    R ∞ −θ −y 
Differentiating in θ, subtracting 1 from cos(uy θ ) via ∂θ Γ(1−θ)     0 y e     dy = 0, and using
the exact cancellation y −θ · y θ = 1 in ∂θ cos(uy θ ) = −u(log y)y θ sin(uy θ ) yields ∂θ ϕ(θ, u) =
T1 (u) + T2 (u) with
                                   Z ∞
                             1
                                       y −θ e−y ψ(1 − θ) − log y cos(uy θ ) − 1 dy,
                                                                               
                T1 (u) :=
                          Γ(1 − θ) 0
                                    Z ∞
                               u
                T2 (u) := −              (log y) e−y sin(uy θ ) dy.
                            Γ(1 − θ) 0

Crucially, T2 (u) carries the exponential weight e−y (with no y −θ factor). To obtain the linear
bound: using | cos −1| ≤ 2 and Cauchy-Schwarz for Y ∼ Gamma(1 − θ, 1) (whose log-variance is
the trigamma function ψ1 (1 − θ), strictly decreasing on (0, 1]),
                                                                       r
                                         p              p                π2     √
     |T1 (u)| ≤ 2 E log Y − ψ(1 − θ) ≤ 2 ψ1 (1 − θ) ≤ 2 ψ1 (1/2) = 2         = π 2 < 4.45.
                                                                          2
For T2 (u), using | sin | ≤ 1, Γ(1 − θ) ≥ 1, and log y ≤ y − 1 for y ≥ 1,
                          Z 1                Z ∞             
            |T2 (u)| ≤ u       (− log y) dy +     (y − 1)e dy = (1 + e−1 ) u < 1.37 u.
                                                          −y
                            0                   1

Thus |∂θ ϕ(θ, u)| ≤ 4.45 + 1.37u < 7 + 2u for all u ≥ 0 and θ ∈ (0, 1/2]. To obtain the small-u
bound: since |ψ(1 − θ)| ≤ |ψ(1/2)| = γ + 2 log 2 < 1.97, | cos(x) − 1| ≤ x2 /2, y θ | log y| ≤ − log y
on (0, 1], and y θ log y ≤ y on [1, ∞),
                                                     Z ∞
                                                                   1.97 + 1 + 2e−1 2
                                  Z 1
            u2
                                                             
                                                           −y
 |T1 (u)| ≤      1.97 Γ(1 + θ) +      (− log y) dy +     ye dy ≤                        u < 1.86 u2 .
             2                      0                 1                    2


                                                    7


R∞
For T2 (u), expand sin(uy θ ) = uy θ + r(uy θ ) with |r(x)| ≤ x3 /6. Since R 0 (log y)y θ e−y dy =
                                                                                            ∞
Γ′ (1 + θ) = Γ(1 + θ)ψ(1 + θ) satisfies |Γ′ (1 + θ)| ≤ γ < 0.58 on [0, 1/2], and 0 | log y|y 3θ e−y dy ≤
R1                     R ∞ 2 −y
  0 (− log y) dy + 1 y e          dy = 1 + 5e−1 < 2.84, using Γ(1 − θ) ≥ 1 we get
                                                                 u3 ∞
                                                                   Z                         
                                      u
                       |T2 (u)| ≤               u |Γ′ (1 + θ)| +         | log y| y 3θ e−y dy
                                   Γ(1 − θ)                      6 0
                                              2.84 4
                                ≤ 0.58 u2 +         u < 0.58 u2 + 0.474 u4 .
                                                 6
(The remainder term is quartic in u: one factor u comes from the prefactor of T2 and three
                                                                      √
from |r(uy θ )| ≤ u3 y 3θ /6; for y ≥ 1 we used | log y| ≤ y and 3θ ≤ 3/2.) Summing gives
|∂θ ϕ(θ, u)| ≤ 2.44 u2 + 0.474 u4 < 3u2 + u4 /2 for every u ≥ 0. The verifier uses exactly
min(7 + 2ub , 3u2b + u4b /2) at the right endpoint ub of each u-cell (both branches are increasing in
u).
     (3) Write α(θ) := 1/σp = Γ(1 − θ)/Γ(1 + θ), c(θ) := α′ (θ)/α(θ) = − 12 (ψ(1 − θ) + ψ(1 + θ)),
                                    p
                                                                                                        √
L(y) := ψ(1 − θ) − log y, and K(y) := log y + c(θ). On θ ∈ [4/9, 1/2], we have α(θ) ≤ 2 < 1.42,
|c(θ)| < 0.99 (indeed c′ (θ) = 12 (ψ1 (1 − θ) − ψ1 (1 + θ)) > 0 because ψ1 is decreasing, and
c(0) = γ > 0, so 0 < c(θ) ≤ c( 12 ) = γ + 2 log 2 − 1 < 0.97), and Γ(1 − θ) ≥ Γ(5/9) > 1.58.
                                                                                             R∞
By the chain rule, ∂θ ϕ̃(θ, t) = (∂θ ϕ)(θ, αt) + c(θ) αt (∂u ϕ)(θ, αt). Using 0 | log y|e−y dy ≤
                                                                                                     √
1 + e−1 < 1.37 and |∂u ϕ(θ, u)| ≤ E|Z1 | = 1/Γ(1 − θ), we obtain |T2 (αt)| ≤ 1.37                      2 t < 1.23 t
                                      1.42
                                                                                               √1.58
and |c(θ)αt ∂u ϕ(αt)| ≤ 0.99 · 1.58 t < 0.89 t. Combining with |T1 (αt)| ≤ π 2 < 4.45 yields
|∂θ ϕ̃(θ, t)| ≤ 4.45 + 2.12 t < 6 + 3t on [4/9, 1/2].
      On [50/101, 1/2], set X := α(θ)Y θ , so F (θ, t) = E[L(Y ) cos(tX)] − t E[XK(Y ) sin(tX)].
Differentiating in t, the sum L(Y ) + K(Y ) equals 12 (ψ(1 − θ) − ψ(1 + θ)), independent of Y ,
giving
                                 ψ(1 − θ) − ψ(1 + θ)
                                                          E[X sin(tX)] − t E X 2 K(Y ) cos(tX) .
                                                                                                    
                ∂t F (θ, t) = −
                                           2
                               θ) = (Γ(1 − θ)Γ(1 + θ))−1/2 = sin(πθ)/(πθ) is decreasing in θ, on
                                                                      p
Since E[X] = α/Γ(1 − p
  50 1
[ 101 , 2 ] we have E[X] ≤ sin(50π/101)/(50π/101) < 0.8019 < 0.81, |ψ(1 − θ) − ψ(1 + θ)|/2 ≤ 1,
                              α2
                                   R ∞ θ −y                                     −1 + 1) < 3.1 (here         α2
and E[X 2 |K(Y )|] = Γ(1−θ)         0 y e | log y + c| dy ≤ 1.13 (1 + 2e                                  Γ(1−θ) =
    1                1                                                 151 3
 Γ(1+θ) ≤ Γ(1+50/101) < 1.13, since Γ is increasing on [ 101 , 2 ], and |c(θ)| < 1), we obtain
|∂t F (θ, t)| ≤ 0.81 + 3.1t < 1 + 4t. Similarly, differentiating F (θ, t) in θ yields
                                                                Z ∞
                                                          α
                                2
      |∂θ F (θ, t)| ≤ E[L(Y ) ] + ψ1 (1 − θ) + t                    e−y 2L(y)K(y) + K(y)2 + c′ (θ) dy
                                                       Γ(1 − θ) 0
                                      Z ∞
                                α2
                       + t2                 y θ e−y K(y)2 dy.
                             Γ(1 − θ) 0
Using E[L(Y )2 ] = ψ1 (1 − θ) ≤ π 2 /2 < 4.94, c′ (θ) = 12 (ψ1 (1 − θ) − ψ1 (1 + θ)) ≤ 2, the identity
R ∞ −y       2         2    2
                                            R ∞ 1/2 −y
 0 e (log y) dy = γ + π /6 < 2.0, and 0 y             e (| log y| + 1)2 dy < 6, the three coefficients
are bounded by 9.88 < 32, 15 < 30, and 7 < 13, proving (13).
   (4) Since gp is unimodal on (0, ∞) with gp (0+ ) = gp (∞) = 0 and unique maximum at
                                                                                                2Mg (θ)
u0 = (1 − 2θ)θ , integrating cos(ux)gp (x) by parts once yields |ϕp (u)| ≤ u1 ∥gp′ ∥L1 =          u     .
                                                                                               1/p      1/p
For p > 3, gp′ (0+ ) = gp′ (∞) = 0, and gp′′ (u) has exactly two positive zeros x− < x+ (the
roots of p2 x2 − p(3p − 5)x + (p − 2)(p − 3) = 0), so a second integration by parts gives
                                   1/p        1/p
                             2(gp′ (x− )−gp′ (x+ ))
|ϕp (u)| ≤ u12 ∥gp′′ ∥L1 =             u2
                                                    .

Exact Five-Module Partition of θ ∈ (0, 1/2)
By Bound 0 (8) and Bound 1 (9), any unit vector a ∈ S n−1 with s1 ≥ C∗ (q)2 immediately satisfies
        √
Vq (a) ≥ s1 ≥ C∗ (q) (strictly whenever s2 > 0). Every remaining vector with s1 < C∗ (q)2 falls
into one of two weight regimes:

                                                        8


 Case 1 (Small maximum weight): s1 ≤ 1/2.

     Case 2 (Large maximum weight): 1/2 < s1 < C∗ (q)2 .

We partition the open dual-exponent interval θ = 1/p ∈ (0, 1/2) into five exact rational regimes
with zero gaps (formally verified in Lean 4.36.0 as Theorem five modules cover open half):
                             50 1
    1. Module 1 (θ ∈ [ 101      , 2 ), p ∈ (2, 2.02]): Near-2 uniform Nazarov-Podkorytov kernel
       J˜p (y) > 0, resolving both Case 1 and Case 2 simultaneously.

    2. Module 2 (θ ∈ [ 49 , 101
                            50
                                ], p ∈ [2.02, 2.25]): Direct Nazarov-Podkorytov kernel J˜p (y) > 0,
       resolving both Case 1 and Case 2 simultaneously.
                           1 4
    3. Module 3 (θ ∈ [ 60    , 9 ], p ∈ [2.25, 60], Case 1 s1 ≤ 1/2): Integrated Nazarov-Podkorytov
                                                1 1
       identity for Ip (y) (sub-bands 3A [ 60    , 8 ], 3B [ 18 , 14 ], 3C [ 14 , 94 ]).
                             1 4
    4. Module 4 (θ ∈ [ 60      , 9 ], p ∈ [2.25, 60], Case 2 s1 ∈ (1/2, C∗2 )): Six exact rational sub-
       bands 4A [ 13 , 9 ], 4B1 [ 16 , 13
                  4 4                  4           1 1
                                          ], 4B2 [ 16               1 1
                                                      , 6 ], 4B3a [ 20                1 1
                                                                       , 16 ], 4B3b [ 40              1 1
                                                                                         , 20 ], 4C [ 60 , 40 ], combining
       Gaussian-cancelled R-factorization for Gp (s1 , s), Closed-Form Gamma Excess, Multi-Knot
       Global Quartic Excess, Strong-Induction Jensen Excess, and Bound 0/1/2.
                           1
    5. Module 5 (θ ∈ (0, 60  ], p ∈ [60, ∞)): Pure large-p analytic tail resolving both Case 1
       and Case 2 via the Gumbel-Logistic Excess Lemma, Bound 0/1/2, the Variance-Distance
       Lemma, Quantitative Szarek Stability, and G∞ (s1 , s).


4     Modules 1, 2, and 3: Nazarov-Podkorytov Kernels and Case 1
By Hölder’s inequality (weighted AM-GM with weights s1 , . . . , sn summing to 1), for every t > 0,
                           n                       n                         n
                           Y         √        Y      √         X         √
                                 ϕp ( si t) ≤   |ϕp ( si t)| ≤   si |ϕp ( si t)|1/si .
                           i=1                     i=1                       i=1
                                                         √
Substituting into (11) and rescaling u =                     si t gives the fundamental decoupling lower bound
                          n                                                         Z ∞
                          X                                      2         √                     1 − |ϕp (u)|1/s
               Vq (a) ≥         si Fp (si ),        Fp (s) :=      Γ(1 − θ) s                                    du.   (14)
                                                                 π                       0             u2
                          i=1


4.1     Modules 1 and 2 (p ∈ (2, 2.25], θ ∈ [4/9, 1/2)): All s ∈ (0, 1]
                     Γ(1+θ)
Set cp := m2 (θ)/2 = 2Γ(1−θ) . Recall from Proposition 2.3 that
                                                                 Z ∞                         2
                                        2        √                       1 − e−(cp /s)u
                                  L(q) = Γ(1 − θ) s                                     du
                                        π                           0         u2
                                                                                R1
for every s > 0. Writing s = 1/α with α ≥ 1 and using the identity Aα = α(α − 1) 0 y α−2 (A −
y)+ dy for A ∈ [0, 1] and α > 1 (and direct integration at α = 1), we obtain the Nazarov-
Podkorytov representation [10]
                                                                                   Z 1
                                        2        √
                       Fp (1/α) − L(q) = Γ(1 − θ) α (α − 1)                              y α−2 Jp (y) dy,              (15)
                                        π                                           0

where
                                           Z ∞ e−cp u2 − y  − |ϕ (u)| − y 
                                                            +    p           +
                              Jp (y) :=                                                            du.
                                               0                        u2

                                                                9


2        2
Rescaling t = 2cp u = σp u so that e−cp u = e−t /2 and ϕ̃(θ, t) = ϕ(θ, t/σp ), positivity of Jp (y)
               p

is equivalent to positivity of
                                    Z ∞ e−t2 /2 − y  − |ϕ̃(θ, t)| − y 
                                                     +                   +
                         J˜p (y) :=                      2
                                                                           dt.
                                     0                 t
                                                                                                               p p
To control the large-t tail uniformly as p → 2+ , let g̃p (v) := σp gp (σp v) = Ap v p−2 e−σp v
                                                           p−1
R ∞ the density of |Z1 |/σp on (0, ∞), where Ap := pσp /Γ(1 − 1/p). Integrating ϕ̃p (t) =
be
 0 g̃p (v) cos(tv) dv by parts once gives

                         Ap (p − 2) ∞ p−3 −σpp vp              1 ∞
                                   Z                            Z
             ϕ̃p (t) = −               v e        sin(tv) dv +     Hp (v) sin(tv) dv,
                              t     0                          t 0
                                   p p
where Hp (v) := Kp v 2p−3 e−σp v and  Kp := pσpp Ap . Since HRp (0) = 0, a second integration by
                                     ∞                          ∞
parts on the second term yields 1t 0 Hp (v) sin(tv) dv = t12 0 Hp′ (v) cos(tv) dv. At p = 2, the
                                   R
                                                 2          ∞
first term vanishes identically and ϕ̃2 (t) = e−t /2 = t12 0 H2′ (v) cos(tv) dv. Subtracting p = 2
                                                          R

from p ∈ (2, 2.25]:
     For the first term at any t ≥ 1, splitting at v = 1/t: on [0, 1/t], | sin(tv)| ≤ tv
            R 1/t       p p              R 1/t           2−p
      gives 0 v p−3 e−σp v sin(tv) dv ≤ t 0 v p−2 dv = tp−1 ≤ p−1
                                                               1
                                                                  ; on [1/t, ∞), f (v) :=
                p p
      v p−3 e−σp v is positive and strictly decreasing (as p < 3), so integration by parts gives
       R∞                       cos(1)           1 ∞
                                                   R           ′         2              2−p ≤ 2.
         1/t f (v) sin(tv) dv =      t f (1/t) + t 1/t cos(tv)f (v) dv ≤ t f (1/t) ≤ 2t
                                                                     R∞
     For the second term,R ∞ the mean-value    theorem in p gives 0 (Hp′ (v) − H2′ (v)) cos(tv) dv ≤
      (p − 2) supp̃∈[2,p] 0 |∂p Hp̃′ (v)| dv.
Consequently, for every p ∈ (2, pmax ] (pmax ≤ 2.25) and every t ≥ 1,
                                                                        
                                             −t2 /2              C1 C2
                                 ϕ̃p (t) − e         ≤ (p − 2)      + 2 ,                           (16)
                                                                  t    t
                                             1
                                                
where C1 := supp∈[pmin ,pmax ] Ap 2 + p−1          (the first term only involves the actual exponent p,
so the supremum
              R ∞ is taken over the range [pmin , pmax ] of the module in question)  R∞      and C2 :=
supp∈[2,pmax ] 0 |∂p Hp′ (v)| dv. On [7, ∞), σpp ≥ 0.45 implies σpp v p ≥ 22.05, so 7 |∂p Hp′ (v)| dv <
10−5 < 10−3 (bounded explicitly in certify ibp C1 C2).
                                                                            50 1                    50 1
Proposition 4.1 (Module 1: Near-2 Uniform Positivity on θ ∈ [ 101             , 2 )). For all θ ∈ [ 101 , 2)
(p ∈ (2, 2.02]), let F (θ, t) := ∂θ ϕ̃(θ, t). The zero-float verifier (run module 1) certifies:
   1. C1 ≤ 2.4530 and C2 ≤ 3.9954 in (16) on p ∈ [2, 2.02];
                                         50 1                                                   50 1
   2. F (ϑ, t)/t4 > 0 for all (ϑ, t) ∈ [ 101 , 2 ] × [0, 1] and F (ϑ, t) > 0 for all (ϑ, t) ∈ [ 101 , 2 ] × [1, 5];
                                                               C1   C2                                     −25/2 ,
   3. Setting Ball := max sup[ 50 , 1 ]×[0,5] F (ϑ, t), 101                            1     50
                                                                        
                                     101 2                 25 ( 5 + 25 ) and ycut := ( 2 − 101 )Ball +e

                                      inf               ϕ̃(θ, t) ≥ 0.021614 > 0.013012 ≥ ycut ;
                                    50 1
                            (θ,t)∈[ 101 , 2 ]×[0,2.6]


   4. The rescaled integral margin satisfies
                        Z 1                      Z 2.6
                            F (ϑ, t)                   F (ϑ, t)
                    min          2
                                       dt + min                 dt
                     ϑ    0    t              ϑ    1      t2
                                 Z 5                                  
                                       F (ϑ, t)      101 C1        C2
                         − max                  dt −             +       ≥ 0.061541 > 0,
                             ϑ     2.6    t2          25 50        375
                                  50 1
      with minϑ , maxϑ over ϑ ∈ [ 101 , 2 ].

                                                              10


Discretization. All enclosures use uniform grids. On t ∈ [0, 1]: 4 ϑ-cells × 10 t-cells, with
F/t4 enclosed on each cell by its value at the cell midpoint (exact 56-term series in t2 with
explicit factorial remainder) plus a radius Lϑ dϑ + Lt dt , where dϑ , dt are the cell half-widths
and Lϑ , Lt are bounds on |∂ϑ (F/t4 )|, |∂t (F/t4 )| obtained by summing the absolute values of
the termwise derivatives of the series (22 terms plus a factorial tail bound). On t ∈ [1, 2.6]
(32 cells) and t ∈ [2.6, 5] (64 cells), with 16 ϑ-cells, F is enclosed by its midpoint value plus
(1 + 4tb ) dt + (32 + 30tb + 13t2b ) dϑ from (13). On each ϑ-cell, the three integrals in item
                                                      t3 −t3 P
(4) are bounded by (cell lower bound of F/t4 ) b 3 a , (cell lower bound of F ) ( t1a − t1b ), and
                     P

   (cell upper bound of F ) ( t1a − t1b ), and the minimum (resp. maximum) is then taken over ϑ-
P
                                            2
cells. Item (3) uses ϕ̃(θ, t) ≥ e−tb /2 − ( 12 − 101
                                                  50
                                                     ) supcell F on each cell, valid because F > 0 there.
                 ˜
Consequently, Jp (y) > 0 strictly for every θ ∈ [ 101 50 1
                                                         , 2 ) and every y ∈ [0, 1) (with uniform rescaled
margin J˜p (y)/( 2 − θ) ≥ 0.061541 on y ∈ [0, ycut ) and strict pointwise integrand dominance on
                  1

y ∈ [ycut , 1)).
                   50 1
Proof. Fix θ ∈ [ 101   , 2 ) and write δ := 12 − θ > 0. By the fundamental theorem of calculus,
     2                1/2                                                                          −t2 /2 | ≤
e−t /2 − ϕ̃(θ, t) = θ F (ϑ, t) dϑ. Since p − 2 = 2p( 12 − θ) ≤ 101
                    R
                                                                     25 δ, (16) gives |ϕ̃(θ, t) − e
 101 C1      C2
 25 δ( t + t2 ) for all t ≥ 1.
                                                                                  2
      Case A (y ∈ [ycut , 1)): On t ∈ (0, 2.6], item (2) gives ϕ̃(θ, t) < e−t /2 strictly and item (3)
                                                   2                                                      2
gives ϕ̃(θ, t) > 0, so |ϕ̃(θ, t)| = ϕ̃(θ, t) < e−t /2 . On t ∈ [2.6, 5], item (2) gives ϕ̃(θ, t) < e−t /2 ,
                         2                     2
while −ϕ̃(θ, t) = (e−t /2 − ϕ̃(θ, t)) − e−t /2 < δBall < ycut ≤ y. On t ≥ 5, |ϕ̃(θ, t)| ≤ e−25/2 +
 101    C1   C2                            −t2 /2 − y) − (|ϕ̃(θ, t)| − y) ≥ 0 for every t > 0, and it
 25 δ( 5 + 25 ) ≤ ycut ≤ y. Hence (e                  +                     +
                                                                                2
is strictly positive on the nonempty open interval {t ∈ (0, 2.6) : e−t /2 > y}. Thus J˜p (y) > 0
strictly (without requiring any uniform margin as y → 1).
                                                                          2
      Case B (y ∈ [0, ycut )): On t ∈ (0, 2.6], item (3) ensures e−t /2 > ϕ̃(θ, t) > ycut > y, so the
                                        2                                     2
positive parts drop identically: (e−t /2 − y)+ − (|ϕ̃(θ, t)| − y)+ = e−t /2 − ϕ̃(θ, t) ≥ δ minϑ F (ϑ, t).
                                        2                               2
On t ∈ [2.6, 5], since ϕ̃(θ, t) ≤ e−t /2 , if ϕ̃(θ, t) ≥ 0 then (e−t /2 − y)+ − (|ϕ̃(θ, t)| − y)+ ≥ 0,
                                    2                                                                 2
whereas if ϕ̃(θ, t) < 0 then (e−t /2 − y)+ − (|ϕ̃(θ, t)| − y)+ ≥ −|ϕ̃(θ, t)| = ϕ̃(θ, t) ≥ −(e−t /2 −
ϕ̃(θ, t)) ≥ −δ maxϑ F (ϑ, t). On t ∈ [5, ∞), the 1-Lipschitz property of x 7→ (x − y)+ gives
      2                                      2                       C1      C2
(e−t /2 − y)+ − (|ϕ̃(θ, t)| − y)+ ≥ −|e−t /2 − ϕ̃(θ, t)| ≥ − 101
                                                              25 δ( t + t2 ). Integrating against dt/t
                                                                                                            2
                                  50 1
over (0, ∞): since F > 0 on [ 101 , 2 ] × (0, 5], Tonelli’s theorem gives
                   2
                e−t /2 − ϕ̃(θ, t)
        Z 2.6                               Z 1/2 Z 2.6                            Z 1          Z 2.6 
                                                          F (ϑ, t)                    F             F
                                  dt =                             dt dϑ ≥ δ   min        + min         ,
         0             t2                       θ   0        t2                 ϑ   0  t2    ϑ   1   t2


and similarly the [2.6, 5] contribution is at least
                            Z 1/2 Z 5                                     Z 5
                                                    −2
                        −                  F (ϑ, t) t    dt dϑ ≥ −δ max          F (ϑ, t) t−2 dt
                             θ       2.6                              ϑ    2.6
                         2
(the integrand is ≥ −(e−t /2 − ϕ̃) in both sign cases). Dividing by δ yields J˜p (y)/δ ≥ 0.061541 > 0
by item (4).

Proposition 4.2 (Module 2: Direct Positivity on θ ∈ [ 49 , 101    50
                                                                     ]). Across 225 adaptive θ-slabs
           4 50
covering [ 9 , 101 ] (p ∈ [2.02, 2.25]), run module 2 certifies on every slab (using T = 7, C1 , C2
from (16) on [2.02, 2.25], and |∂θ ϕ̃| ≤ 6 + 3t from Lemma 3.1(3)):
                                                                                 2
   1. 3−M
        24
          2 (θ)
                − 15−M 3 (θ)
                     720     (0.70)2 > 4 × 10−5 , which implies e−t /2 − ϕ̃(θ, t) > 0 on (0, 0.70];
                                 2
   2. 0 < ϕ̃(θ, t) < e−t /2 on [0.70, 1.80], and mint∈[0.70,1.50] ϕ̃(θ, t) > ytop , where ytop :=
      max supt∈[1.80,7] |ϕ̃(θ, t)|, e−49/2 + (p − 2)( C71 + C492 ) ≥ supt≥1.80 |ϕ̃(θ, t)|;
                                                                  


   3. For every y ∈ [0, ytop ], J˜p (y) ≥ 7.2754 × 10−5 > 0.

                                                             11


Discretization. The θ-range starts from 24 uniform slabs and is bisected adaptively. The t-
range [0.70, 7] is split into 192 cells (width 0.025 on [0.70, 4], width 0.05 on [4, 7]). On a slab
with midpoint θm and half-width dθ and a cell with midpoint          tm and width h, ϕ̃ is enclosed by
                                                                                          2
ϕ̃(θm , tm ) ± (|∂t ϕ̃(θm , tm )| + h/2) h/2 + (6 + 3tb ) dθ (using |∂t2 ϕ̃| ≤ 1), and e−t /2 − ϕ̃ by the
                                                            

analogous expansion with second-derivative bound 2. For item (3), [0, ytop ] is split into Ny = 40
                                                              2        2
uniform y-cells [ya , yb ]. On each t-cell, with g lo := e−tb /2 ≤ e−t /2 and f hi ≥ |ϕ̃| the enclosure
bounds, monotonicity of x 7→ (x − y)+ gives the integrand lower bound (g lo − y)+ − (f hi − y)+ ,
and for fixed A, B the map y 7→ (A − y)+ − (B − y)+ is monotone on R (non-increasing if
A ≥ B, non-decreasing if A < B), so its minimum over [ya , yb ] is attained at ya or yb ; the
                                                                                2
verifier takes the smaller endpoint value. When both ϕ̃ > yb and e−t /2 > yb on the cell, the
                        2
integrand equals Re−t /2 − ϕ̃ and its certified lower bound is used instead. The cell contributions
                     tb −2
are weighted by ta t dt = t1a − t1b ; on (0, 0.70] the integrand is nonnegative by item (1) and
ϕ̃ ≥ 1 − t2 /2 > 0, and on [7, ∞) the tail bound below is subtracted. Consequently, J˜p (y) > 0
strictly for all θ ∈ [ 94 , 101
                            50
                                ] and all y ∈ [0, 1).

Proof. For (1), by Lemma 3.1(1), ck (θ) := (2k−1)!!−M
                                                   (2k)!
                                                         k (θ)
                                                               satisfies 0 < ck (θ) < 2k1k! for all k ≥ 2.
Since the k = 4 term c4 (θ)t8 is positive, on t ∈ (0, 0.70] we have
                 2                                ∞
          e−t /2 − ϕ̃(θ, t)                    2
                                                   X t2k−4
                            ≥ c2 (θ) − c3 (θ)t   −
                 t4                                   2k k!
                                                 k=5
                                3 − M2 (θ) 15 − M3 (θ)                (0.49)3
                            ≥             −            (0.70)2 −                   > 0,
                                    24         720               3840(1 − 0.49/12)
             3
         (0.49)
as 3840(1−0.49/12) < 3.20 × 10−5 < 4 × 10−5 . For y ∈ [ytop , 1), items (1) and (2) give 0 <
                2
ϕ̃(θ, t) < e−t /2 on (0, 1.80] and |ϕ̃(θ, t)| ≤ ytop ≤ y on [1.80, ∞), so the integrand of J˜p (y) is
                                                                          2
nonnegative everywhere and strictly positive on {t ∈ (0, 1.80) : e−t /2 > y} =
                                                                             ̸ ∅. For y ∈ [0, ytop ],
                                                                                  R∞
item (3) certifies J˜p (y) ≥ 7.2754 × 10 −5 > 0 directly using the tail bound 7 |ϕ̃(θ,t)|
                                                                                        t2
                                                                                              dt ≤
e−49/2           C1      C2
                            
   7   + (p − 2) 98 + 1029 .

   By (14) and (15), Propositions 4.1 and 4.2 prove Vq (a) > L(q) strictly for every n ≥ 2 and
every a ∈ S n−1 across p ∈ (2, 2.25] (both Case 1 and Case 2).

4.2    Module 3 (p ∈ [2.25, 60], θ ∈ [1/60, 4/9], Case 1 s1 ≤ 1/2)
When p > 2.25, Fp (1) eventually drops below C∗ (q) (e.g. at p = 4), so Jp (y) cannot remain
positive for α ∈ (1, 2). In Case 1 (s1 ≤ 1/2), every weight satisfies αi := 1/si ≥ 2. We therefore
                                                                    2
compare |ϕp (u)|2 = ϕp (u)2 against a matching Gaussian e−2c∗ (p)u whose exponent is chosen so
that                                                   (
                    2          p                        m2 (θ)/2,           p ∈ [2.25, 4],
           C∗ (q) = Γ(1 − θ) π c∗ (p),        c∗ (p) := π 2θ            2
                    π                                    8 2 /Γ(1 − θ) , p ∈ [4, 60].
          R∞       −c∗ u2 /s                                           √
Note that 0 1−e u2           du = πc∗ /s, so multiplying by π2 Γ(1 − θ) s equals C∗ (q) identically;
                                 p

and for p ≥ 4, c∗ (p) ≤ m2 (θ)/2 because Vq (a(2) ) ≤ L(q).

Lemma 4.3 (Integrated Nazarov-Podkorytov Identity with Zero Tail Requirement). For every
p ∈ [2.25, 60] and every α = 1/s > 2,
                                                                  Z 1
                                           2         √
                     Fp (1/α) − C∗ (q) =     Γ(1 − θ) α (α − 2)         y α−3 Ip (y) dy,             (17)
                                           π                       0


                                                   12


where for y ∈ [0, 1],
                                  Z ∞ e−2c∗ (p)u2 − y 2  − ϕ (u)2 − y 2 
                                                         +   p             +
                      Ip (y) :=                                                du
                                   0                    2u2
                                             Z ∞                                  2
                                                                                                           (18)
                                         1    min(ϕp (u)2 , y 2 ) − min(e−2c∗ (p)u , y 2 )
                              = Ip (0) +                                                   du,
                                         2 0                       u2
                 R ∞ e−2c∗ (p)u2 −ϕp (u)2
with Ip (0) = 12 0                                 π
                                                            Vq (a(2) ) − C∗ (q) ≥ 0. Moreover, for every
                                                                               
                              u2
                                          du = 2√2 Γ(1−θ)
cutoff T > 0,
                                                                           2                        2
                               1 T min(ϕp (u)2 , y 2 ) − min(e−2c∗ (p)u , y 2 )          e−2c∗ (p)T
                                 Z
           Ip (y) ≥ Ip (0) +                                                     du −                 .    (19)
                               2 0                      u2                                   2T
                                                                        R1                              2
Proof. For every A ∈ [0, 1] and α > 2, direct integration gives 0 y α−3 (A−y 2 )+ dy = α(α−2)             Aα/2 .
                                       2
Applying this to A = e−2c∗ (p)u and A = ϕp (u)2 gives
                                                             2
                                                   e−2c∗ (p)u − y 2 + − ϕp (u)2 − y 2 +
                                         Z 1                                        
        −αc∗ (p)u2           α                 α−3
      e            − |ϕp (u)| = α(α − 2)     y                                          dy.
                                          0                          2
                                  2
Near u = 0, both (e−2c∗ u − y 2 )+ and (ϕp (u)2 − y 2 )+ differ by O(u2 ), so the quotient by u2 is
O(1) on (0, 1] (integrable) and O(u−2 ) on [1, ∞) (integrable); Fubini’s theorem therefore applies
                                           √
absolutely and multiplying by π2 Γ(1−θ)/ α yields (17). Using (A−y 2 )+ = A−min(A, y 2 ) yields
the second equality in (18) and the exact anchor Ip (0) ≥ 0 (since Fp (1/2) = Vq (a(2) ) because
                                                                                   R ∞ −2c∗ u2
|ϕp |2 = ϕ2p ). Finally, dropping min(ϕp (u)2 , y 2 ) ≥ 0 on [T, ∞) and bounding 12 T e u2 du ≤
          2
e−2c∗ T
  2T          yields (19).

    Define the distribution difference directly (avoiding ∞ − ∞) by
                           Z ∞
                                                                  du
                 ∆p (y) :=       1{e−c∗ (p)u2 >y} − 1{|ϕp (u)|>y} 2 , y ∈ (0, 1),
                             0                                     u
so that Ip (1) = 0 and Ip′ (y) = −y ∆p (y). Note also that for any fixed A, B ≥ 0, z 7→ min(A, z) −
min(B, z) attains its minimum over [ya2 , yb2 ] at an endpoint {ya2 , yb2 } (formally verified in Lean as
min diff ge endpoint min).
                                                                           1 4
Proposition 4.4 (Module 3: Complete Case-1 Certification on θ ∈ [ 60        , 9 ]). Across 282 adaptive
slabs covering [ 60 , 9 ] (66 in 3A [ 60 , 8 ] with T = 14, ytop = 0.95; 44 in 3B [ 18 , 14 ] with T = 14,
                  1 4                  1 1

ytop = 0.90; 172 in 3C [ 14 , 49 ] with T = 10, ytop = 0.90), mod3 worker certifies on every slab,
for every θ in the slab:
   1. Top range y ∈ [yhi , 1): ∆p (y) > 0 strictly for all y ∈ [yhi , 1), hence Ip (y) > 0 strictly on
      [yhi , 1). Specifically:
                                                      q
                                                        m22    m4 (1−ytop ) 
          In 3A (yhi := ytop ), setting cu1 := 2 2 +
                                                1 m2                                       P 1     1
                                                          4 −        6        and µ sec :=    ua − ub :
                                                                                                    √      √
                                                                                                    cu − c∗
                 [ua , ub ] ⊂ [ 32 , T ] a u-cell with supcell |ϕp | > ytop + T −1 , we certify (a) √ 1     −
                                                                                                        1−ytop
                µsec > 0; (b) 6m2 /m4 > 9/4; (c) ϕp (u) > −ytop for all u ∈ [0, 23 ].
               In 3B and 3C, let secall be the smallest value produced by the following fixed-point
                iteration, started at max supu∈[3/2,T ] |ϕp (u)|, 2Mg (θ)/T : if some u-cell [ua , ub ] ⊂
                                       2
                [0.44, 32 ] with e−c∗ ua ≤ secall has supcell |ϕp | > secall , replace secall by the largest such
                supremum and repeat. Set yhi := min(ytop , secall + 0.01). We certify (a) ytop − secall ≥
                                             3m2 −m     m3                          2
                 2.2258 × 10−4 > 0; (b)        2
                                                24
                                                    4
                                                       − 482 (0.45)2 > 0; (c) e−c∗ u > ϕp (u) on every u-cell
                                           2
                 of [0.44, 23 ] with e−c∗ ua > secall ; (d) |ϕp (u)| ≤ secall on every u-cell of [0.44, 23 ] with
                       2
                 e−c∗ ua ≤ secall , and supu≥3/2 |ϕp (u)| ≤ secall ; (e) ϕp (u) > −secall for all u ∈ [0, 32 ].

                                                         13


2. Middle range y ∈ [0.10, yhi ]: Ip (y) ≥ 1.0078 × 10−5 > 0. Moreover, with the mid
      band [A, B] := [ 25 , min( 35 , yhi )] (certified to be nonempty whenever it is used), we have
      mmid := inf y∈[A,B] Ip (y) ≥ 2.8215 × 10−3 .

   3. Small-y range y ∈ (0, 0.10]: Letting u1 (0.1) > 1 be a certified lower bound on the first
      point where ϕp (u) ≤ 0.10, either (branch 1) Ip (0) > 200 u11 (0.1) , or (branch 2)

                                                         B       1
                                         100 mmid log      >            .                              (20)
                                                         A   4 u1 (0.1)
      Branch 2 uses only Ip (0) ≥ 0, which holds on every slab (3A, 3B, and 3C) by Lemma 4.3
      and Proposition 2.3; the verifier applies it on any slab where branch 1 is not available. In
      the certified run, branch 1 is used on 143 slabs of 3C, and branch 2 on all 66 slabs of 3A,
      all 44 slabs of 3B, and the remaining 29 slabs of 3C (those adjacent to θ = 1/4, where
      Ip (0) → 0+ ), with min 100 mmid log B        1
                                            A − 4u1 (0.1) ≥ 0.3404, 0.0458, 0.0090 in 3A, 3B, 3C
      respectively.
                                                                                   1 4
Consequently, Fp (s) > C∗ (q) strictly for every s ∈ (0, 1/2) and every θ ∈ [ 60    , 9 ], while Fp (1/2) =
      (2)
Vq (a ) ≥ C∗ (q).
    Discretization. The u-range [0.02, T ] is split into cells of width 0.004 on [0.02, 0.60], 0.01
on [0.60, 2], 0.02 on [2, 4], and 0.05 on [4, T ]. On a slab with midpoint θm , half-width dθ ,
and a cell [ua , ub ] with midpoint um , ϕp is enclosed by ϕ(θm , um ) ± min(1, ub ) ub −u  2
                                                                                               a
                                                                                                 + min(7 +
            u 4
2ub , 3u2b + 2b ) dθ (Lemma 3.1(2)), with ϕ(θm , um ) evaluated from the power series with an explicit
                    
                                                                                       2
remainder; the checks (c) of 3B/3C use a second-order expansion with |(e−c∗ u − ϕp )′′ | ≤ 2. The
middle range is split into 85 uniform y-cells; on each y-cell and each u-cell the integrand of (18) is
                                           lo 2
bounded below using (inf cell ϕ2p , e−2c∗ ua ) and the endpoint-minimum property of z 7→ min(A, z) −
min(B, z) on [ya2 , yb2 ]; the cell (0, 0.02] contributes nonnegatively (there ϕp ≥ 1−u2 /2 > 0.95 > y),
and [T, ∞) is handled by (19). The quantity mmid is the minimum of these lower bounds over
all y-cells meeting [A, B].
Proof. Top range, 3A. By (b), ϕ′p (u) = −E[|Z| sin(u|Z|)] ≤ −m2 u + m64 u3 < 0 for 0 < u2 <
6m2 /m4 , so ϕp is strictly decreasing on (0, 32 ]. Fix y ∈ [ytop , 1) and let u1 (y) := inf{u >
0 : ϕp (u) ≤ y}, which is finite since ϕp (u) → 0. For 0 < u < u1 (y) we have y < ϕp (u) ≤
1 − m22 u2 + m 4 4            2             m4 2      m2
             24 u , i.e. v = u satisfies 24 v − 2 v + (1 − y) > 0, so v stays below the smaller
root of this quadratic (it starts at 0 and cannot jump over the interval between the roots);
hence u1 (y)2 ≤ cu1−y       1−y
                    (y) ≤ cu (ytop ) , because cu1 (·) is increasing. By (a), cu1 (ytop ) > c∗ , and on 3A
                    1         1
c∗ = π8 22θ Γ(1 − θ)−2 ≥ π8 21/30 Γ( 78 )−2 > 0.338 > 13 (using θ ≥ 601
                                                                        and Γ(1 − θ) ≤ Γ( 78 ) for θ ≤ 18 ),
          2                      9                   3
so u1 (y) < 3(1 − ytop ) < 4 and u1 (y) ∈ (0, 2 ) with ϕp (u1 (y)) = y. By monotonicity and (c),
{|ϕp | > y} ∩ (0, 32 ) = (0, u1 (y)): there is no re-crossing on (u1 (y), 32 ) and no crossing from below.
            2
Also e−c∗ uG = y gives uG (y)2 = − log   c∗
                                            y
                                              ≥ 1−y
                                                 c∗ . Hence
                                                                   √       √
                                                                     cu1 − c∗
                                          Z
                          1      1                            du
            ∆p (y) =          −       −                        2
                                                                 ≥ p           − µsec > 0,
                        u1 (y) uG (y)       [3/2,∞)∩{|ϕp |>y} u       1 − ytop

where µsec dominates
             R ∞ −2 the last      integral because |ϕp | ≤ ytop ≤ y on every cell of [ 32 , T ] not counted
in µsec and T u du = T −1 .
                                                                                      2
     Top range, 3B and 3C. Fix y ∈ (secall , 1) and put uG := uG (y), so e−c∗ u > y exactly on
(0, uG ). We claim |ϕp (u)| ≤ y, with strict inequality at u = uG , for every u ≥ uG . For u ≥ 23
this is (d). For u ∈ [uG , 32 ): the lower side ϕp (u) > −secall > −y is (e); for the upper side, if
u ≤ 0.45 then, since c∗ ≤ m2 /2,

               2          2           m2 2 m22 4 m32 6     m2 2 m4 4
         e−c∗ u ≥ e−m2 u /2 ≥ 1 −       u +   u −    u >1−   u +    u ≥ ϕp (u)
                                      2     8     48       2     24

                                                    14


2                                                       2
by (b), so ϕp (u) < e−c∗ u ≤ y; if u ≥ 0.44 and u lies in a cell with e−c∗ ua > secall , then (c) gives
                2
ϕp (u) < e−c∗ u ≤ y; otherwise (d) gives ϕp (u) ≤ secall < y. Hence {|ϕp | > y} ⊂ (0, uG ), and by
                               2
continuity |ϕp | < y < e−c∗ u on a left neighborhoodRof uG , a set of positive measure on which the
                                                           u
integrand of ∆p (y) equals u−2 . Therefore ∆p (y) = 0 G 1{|ϕp |≤y} u−2 du > 0. By (a), yhi > secall ,
so this covers [yhi , 1). (No uniform lower bound on ∆p (y) as y → 1 is needed.)
    In both cases Ip (1) = 0 and Ip′ = −y∆p < 0 on [yhi , 1) give Ip > 0 there.
    Small-y weighting for all α > 2: For any y ∈ (0, 0.10] and every u ∈ (0, u1 (0.1)], |ϕp (u)| ≥
                                                      2
0.10 ≥ y, so min(ϕp (u)2 , y 2 ) = y 2 ≥ min(e−2c∗ u , y 2 ). Dropping this nonnegative contribution
                                                         2
on (0, u1 (0.1)] and using min(ϕ2p , y 2 ) − min(e−2c∗ u , y 2 ) ≥ −y 2 on (u1 (0.1), ∞) in (18) yields
                                            y2 ∞                            y2
                                               Z
                                                        du
                          Ip (y) ≥ Ip (0) −                 =   Ip (0) −            .
                                             2 u1 (0.1) u2               2 u1 (0.1)
If Ip (0) > 200 u11 (0.1) , then Ip (y) > 0 pointwise on (0, 0.10]. Otherwise, for every α > 2,
                      Z 0.1                                 Z 0.1
                                                      1                          (0.1)α
                              y α−3 Ip (y) dy ≥ −                 y α−1 dy = −             ,
                        0                         2 u1 (0.1) 0                 2α u1 (0.1)
(using only Ip (0) ≥ 0), while on [A, B] ⊂ [0.4, 0.6], since 10y ≥ 4 > 1, the map α 7→ α(10y)α−2
has derivative (10y)α−2 (1 + α log(10y)) > 0, so it is strictly increasing on (2, ∞) with limit 2 at
α = 2, whence
             Z B                                       Z B
                    α−3                  (0.1)α                        dy
                  y     Ip (y) dy ≥ mmid        100 α      (10y)α−2
               A                           α            A              y
                                                       B
                                         (0.1)α                  2(0.1)α
                                                    Z
                                                         dy                             B
                                  > mmid        200           =           100 mmid log .
                                           α          A   y          α                  A
                                                  R 0.1 α−3               R B α−3
Combining the two displays with (20) gives 0 y               Ip (y) dy + A y      Ip (y) dy > 0 for all
α > 2. Since Ip (y) > 0 everywhere on [0.1, 1), Lemma 4.3 gives Fp (1/α) > C∗ (q) strictly for all
α > 2.


5     Module 4: Large-Weight Case 2 (s1 ∈ (1/2, C∗2 ), p ∈ [2.25, 60])
In Case 2 we have 1/2 < s1 < C∗ (q)2 and n ≥ 3 (so τ = 1 − s1 − s2 > 0). We combine four
                                                                        1 4
complementary lower bounds across six exact rational sub-bands of θ ∈ [ 60 , 9 ].

5.1    Exact Closed-Form Gamma Excess and Multi-Knot Global Quartic Lem-
       mas
Write X := a1 Z1 + a2 Z2 and W := ni=3 ai Zi , which are independent and symmetric. Condi-
                                      P
tioning on (Z1 , Z2 ) and averaging over signs gives
                                p/2      p/2     Γ(1 − θ) 
                                      + s2 )1/p =
                                                                               
                     Vq (a) − (s1                          E Φ(|W |) + Φ̃(|W |) ,                 (21)
                                                     2
where for w ≥ 0, D := |a1 |Z1 | − a2 |Z2 ||, and S := a1 |Z1 | + a2 |Z2 |,
                                                                        
                     Φ(w) := E (w − D)+ ,             Φ̃(w) := E (w − S)+ .
Lemma 5.1 (Closed-Form Density Constants and Global Quartic Excess). For every p > 5/2
and a1 , a2 > 0, the density fD of D = |a1 |Z1 | − a2 |Z2 || on [0, ∞) satisfies:
                                         2p Γ(2 − 3/p) (a1 a2 )p−2
                               fD (0) =                                     =: c0 ,               (22)
                                          Γ(1 − 1/p)2 (ap1 + ap2 )2−3/p
                               ′′             2
                         sup |fD  (u)| ≤            ∥g ′ ∥2 2 =: c2 =: 2ĉ2 ,                     (23)
                         u≥0             (a1 a2 )3/2 p L


                                                    15


where
                                         p(2p2 − 5p + 1) 5/p−2
                           ∥gp′ ∥2L2 =                  2      Γ(2 − 5/p).                           (24)
                                          4 Γ(1 − 1/p)2
Consequently:
  1. (Local Quartic Bound) For all w ≥ 0, Φ(w) ≥ c20 w2 − 24         c2 4            ĉ2 4
                                                                        w = c20 w2 − 12 w and
       ′            c2 3         ĉ2 3               ′  2           3/2
     Φ (w) ≥ c0 w − 6 w = c0 w − 3 w , where ĉ2 = ∥gp ∥L2 /(a1 a2 ) .
  2. (Global Quartic Bound) For any knots 0 < w1 < w2 < · · · < wM , any lower bounds
     Pk ≤ Φ(wk ) + Φ̃(wk ) and Sk ≤ Φ′ (wk ) + Φ̃′ (wk ), and any α ∈ (0, c0 /2], setting
                                                                                              !
                      ĉ2   c0 /2 − α                            2       3                4
                                                                                            
       β := max 0,        −           , max          sup       αu − Sk u + (wk Sk − Pk )u
                      12        w12    1≤k≤M u∈[1/wk+1 ,1/wk ]


     (with wM +1 := ∞) ensures Φ(w) + Φ̃(w) ≥ αw2 − βw4 for all w ≥ 0.
  3. (Moment Plug-In) Since κp < 3, E[W 2 ] = τ m2 (θ) and E[W 4 ] ≤ 3τ 2 m2 (θ)2 , hence
                                p/2      p/2        Γ(1 − θ)
                                      + s2 )1/p +            αm2 (θ) τ − 3βm2 (θ)2 τ 2 .
                                                                                      
                     Vq (a) ≥ (s1                                                                    (25)
                                                       2
Proof. Extend gp by 0 to (−∞, 0] and call the extension G. For p > 2, G is continuous on
R (gp (0+ ) = 0), smooth on R \ {0}, and absolutely continuous with G′ = gp′ 1(0,∞) , where
             p                             p
gp′ (u) = Γ(1−1/p) up−3 (p − 2) − pup e−u . Note that gp is not C 1 (let alone C 2 ) at 0 when p < 3,
                                       

since gp′ ∼ up−3 ; however, |gp′ |2 ∼ u2p−6 is integrable at 0 exactly when p > 5/2, so G′ ∈ L2 (R)
for p > 5/2. The density of a1 |Z1 | − a2 |Z2 | on R is the correlation
                         1
                            Z      x + u  x            1
                                                               Z     x  x − u
               h(u) :=           G          G       dx =          G      G           dx.
                       a1 a2 R        a1        a2        a1 a2 R    a1       a2
Since G is absolutely continuous with G′ ∈ L2 , the difference quotients η1 (G(· + η) − G) =
R1 ′                              ′     2
 0 G (· + rη) dr converge to G in L (R) as η → 0 (Minkowski’s integral inequality and continuity
of translations in L2 ); as G(·/a2 ) ∈ L2 , we may differentiate under the integral sign once in each
representation:
                         1
                              Z     x + u  x           1
                                                               Z      x  x − u
              h′ (u) = 2         G′          G      dx = 2        G′      G           dx,
                       a1 a2 R          a1      a2        a1 a2 R     a1       a2
                           1
                                Z       x  x − u
               ′′
             h (u) = − 2 2          G′      G′        dx,
                          a1 a2 R       a1       a2
the second derivative being obtained by applying the same difference-quotient argument to the
factor G( x−u                          ′
           a2 ) in the second form of h (this is the single integration by parts, with no boundary
term because G(0) = 0). Each expression is continuous in u by continuity of translations in L2 ,
                                                                                           ∥gp′ ∥2
so h ∈ C 2 (R), and by Cauchy-Schwarz |h′′ (u)| ≤ a21a2 ∥G′ (·/a1 )∥2 ∥G′ (·/a2 )∥2 = (a a )L3/22
                                                                                                  . The
                                                         1 2                              1 2
density of D = |a1 |Z1 | − a2 |Z2 || on [0, ∞) is fD (u) = h(u) + h(−u), which extends to an even
C 2 function on R; hence fD  ′ (0) = 0 (even when a ̸= a ) and |f ′′ | ≤ 2∥g ′ ∥2 /(a a )3/2 = c ,
                                                        1      2         D       p L2    1 2           2
proving (23). Setting u = 0 and substituting t = (a−p    1   + a −p p
                                                                 2 )x  yields
                                        ∞
                     2p2                                              2p Γ(2 − 3/p) (a1 a2 )p−2
                                      Z
                                             2p−4 −(a−p    −p p
                                                     1 +a2 )x dx =
   fD (0) =                                x     e                                                   ,
             Γ(1 − 1/p)2 (a1 a2 )p−1 0                                 Γ(1 − 1/p)2 (ap1 + ap2 )2−3/p
                                        p   2                              p
proving (22). Expanding gp′ (u)2 = Γ(1−1/p) 2u
                                              2p−6 ((p − 2) − pup )2 e−2u and substituting t = 2up

gives
                p 25/p−2 Γ(2 − 5/p)                                    p2
                                                                                    
        ′ 2                                 2                  5              5         5
      ∥gp ∥L2 =                      (p − 2) − p(p − 2) 2 −         +      2−      3−        ,
                    Γ(1 − 1/p)2                                p       4      p         p

                                                    16


and the bracket simplifies identically to 14 (2p2 − 5p + 1) (formally proved in Lean as l2 norm
polynomial identity), proving (24).
    Since Φ(0) = Φ′ (0) = 0, Φ′′ (u) = fD (u), and fD  ′ (0) = 0, Taylor’s theorem gives f (u) ≥
                                                                                              D
     c2 2              2
c0 − 2 u = c0 − ĉ2 u for all u ≥ 0; integrating once and twice yields (1). (In all certificates
below the constant enters through an upper bound ĉhi        2 ≥ ĉ2 .) For (2), on [0, w1 ] we have
c0 2    ĉ2 4       2 − βw 4 since w ≤ w ; on [w , w
 2 w  − 12 w  ≥  αw                     1        k   k+1 ],  convexity of Φ + Φ̃ gives Φ(w) + Φ̃(w) ≥
Pk +Sk (w−wk ), so setting u = 1/w ∈ [1/wk+1 , 1/wk ] gives αw −βw4 ≤ Pk +Sk (w−wk ) whenever
                                                                  2

β ≥ αu2 −Sk u3 +(wk Sk −Pk )u4 (whose global maximum over [ulo , uhi ] is attained at {ulo , uhi , r− },
where r− is the unique positive local-maximum root   of q ′ (u) = u(2α−3S                      2
                                                                            k u+4(wk Sk −Pk )u ) = 0).
                                                   n
Finally, for (3), E[W 2 ] = τ m2 and E[W 4 ] = ( i=3 s2i )m4 + 6 3≤i<j≤n si sj m22 ≤ 3τ 2 m22 since
                                                 P                  P

m4 < 3m22 ; taking expectations in (21) yields (25).

5.2     Strong-Induction Jensen Excess and Rigorous Incomplete-Gamma Dis-
        cretization
Lemma 5.2 (Strong-Induction Jensen Excess). Fix q ∈ [1, 4/3] (p ≥ 4) and suppose Vq (b) ≥
C∗ (q) holds for all unit vectors b with support size strictly less than n. Then for every a ∈ S n−1
with | supp(a)| = n ≥ 3 and τ = 1 − s1 − s2 > 0,
                                                                                       √
              p/2    p/2 1/p   Γ(1 − θ)                                              τ C∗ (q)
 Vq (a) ≥ (s1 + s2 ) +                    Φ wind (τ ) + Φ̃ wind (τ ) ,    wind (τ ) :=            . (26)
                                  2                                                    Γ(1 − θ)
                      √ P
Proof. Write W = τ ni=3 ãi Zi , where ã ∈ S n−3 has support size n − 2 < n. By the induction
                                 √            √
hypothesis, Γ(1 − θ) E|W | = τ Vq (ã) ≥ τ C∗ (q), so E|W | ≥ wind (τ ). Because Φ and Φ̃ are
convex and nondecreasing on [0, ∞), Jensen’s inequality gives E[Φ(|W |)+ Φ̃(|W |)] ≥ Φ(wind (τ ))+
Φ̃(wind (τ )); substituting into (21) yields (26).

Lemma 5.3 (Rigorous Incomplete-Gamma Discretization and Scale-Invariant ρ-Reduction).
Fix a slab [θlo , θhi ] ⊂ (0, 1/2) and a grid 0 = y0 < y1 < · · · < yN1 = 1 < yN1 +1 < · · · < yN = 16
(N1 = 32, N = 64, quartic yk = (k/N1 )4 on [0, 1] and quadratic yN1 +k = 1 + 15(k/N1 )2 on
[1, 16]). Let Γhi := Γ(1 − θhi ) = maxθ∈[θlo ,θhi ] Γ(1 − θ), and for each cell [yk , yk+1 ] define
          
           γ(1 − θlo , yk+1 ) − γ(1 − θlo , yk ) , yk+1 ≤ 1,
                                                                            ( θ        θlo
    lo
          
                              Γhi                                lo hi
                                                                              [ykhi , yk+1  ], yk+1 ≤ 1,
  pk :=                                                        [zk , zk ] :=
            γ(1 − θhi , yk+1 ) − γ(1 − θhi , yk )                             [ykθlo , yk+1
                                                                                        θhi
                                                                                            ], yk ≥ 1.
                                                  , yk ≥ 1,
          
          
          
                              Γhi
Then for every θ ∈ [θlo , θhi ] and every (a1 , a2 ) ∈ [a1,lo , a1,hi ] × [a2,lo , a2,hi ]:
   1. P(Y ∈ [yk , yk+1 ]) ≥ plo          θ     lo hi
                             k and Y ∈ [zk , zk ] whenever Y ∈ [yk , yk+1 ].
                hi := max |a          hi         lo           lo         hi       hi           hi         hi
                                                                            
   2. Setting Dij               1,hi zi − a2,lo zj |, |a1,lo zi − a2,hi zj | and Sij := a1,hi zi + a2,hi zj ,
      for every w > 0,
                                                         N
                                                         X −1
                                                                 plo lo      hi            hi
                                                                                                
                        Φa1 ,a2 (w) + Φ̃a1 ,a2 (w) ≥              i pj (w − Dij )+ + (w − Sij )+ ,
                                                         i,j=0
                                                         N
                                                         X −1
                        Φ′a1 ,a2 (w) + Φ̃′a1 ,a2 (w) ≥           plo lo
                                                                                         
                                                                  i pj 1Dhi <w + 1S hi <w .
                                                                          ij           ij
                                                         i,j=0


   3. (Scale-Invariant ρ-Reduction) Write ρ := a2 /a1 ∈ [ρlo , ρhi ] ⊆ (0, 1] and fix dimension-
      less knots uk > 0. Setting wk := a1,hi uk yields the exact lower bounds
                                                                                        
                         Φa1 ,a2 (wk ) + Φ̃a1 ,a2 (wk ) ≥ a1,hi Φ1,ρ (uk ) + Φ̃1,ρ (uk ) ,
                              Φ′a1 ,a2 (wk ) + Φ̃′a1 ,a2 (wk ) ≥ Φ′1,ρ (uk ) + Φ̃′1,ρ (uk ).

                                                           17


Proof. (1) Because Γ(x) isRstrictly decreasing on (0, 1], Γ(1−θ) ≤ Γ(1−θhi ) = Γhi on [θlo , θhi ]. For
                              y
t ∈ (0, 1], t−θ ≥ t−θlo , so ykk+1 t−θ e−t dt ≥ γ(1 − θlo , yk+1 ) − γ(1 − θlo , yk ), and y θ ∈ [ykθhi , yk+1      θlo
                                                                                                                        ]
                 θ
because θ 7→ y decreases for y ≤ 1. For t ≥ 1, t ≥ t           −θ     −θ  hi                θ
                                                                             and θ 7→ y increases, yielding the
second branch. Dividing by Γhi gives P(Y ∈ [yk , yk+1 ]) ≥ plo              k in both regimes.
    (2) On cell (i, j), a1 |Z1 | ∈ [a1,lo zilo , a1,hi zihi ] and a2 |Z2 | ∈ [a2,lo zjlo , a2,hi zjhi ], so D ≤ Dij
                                                                                                                 hi and

S ≤ Sij hi pointwise; discarding Y > 16 or Y > 16 drops only nonnegative terms.
                                    1                 2
    (3) Since a1 ≤ a1,hi , we have D = a1 |Z1 − ρZ2 | ≤ a1,hi |Z1 − ρZ2 | and S = a1 (Z1 + ρZ2 ) ≤
a1,hi (Z1 + ρZ2 ) pointwise. Hence (a1,hi uk − D)+ ≥ a1,hi (uk − |Z1 − ρZ2 |)+ and 1D≤a1,hi uk ≥
1|Z1 −ρZ2 |≤uk pointwise (and identically for S); taking expectations proves (3).

5.3     Two-Parameter Reduction Gp (s1 , s), R-Factorization, and Six Sub-Bands

                Q tail of√Case 2 (where s2 ≤ scut or τ ≥ τcut ),Papplying Hölder’s inequality to
For the remaining
the tail factors ni=2 |ϕp ( si t)| (which all satisfy si ≤ s2 and ni=2 si = 1 − s1 ) gives
                                                                   √Z ∞         √
                                                       2  1 − |ϕp ( s1 t)| |ϕp ( s t)|(1−s1 )/s
 Vq (a) ≥ inf Gp (s1 , s),               Gp (s1 , s) := Γ(1 − θ)                                 dt.
           s∈(0,s2 ]                                  0π                   t2
                                                                                                (27)
                                                                                 c      u2
Let cmain := m2 (θ)/2 and define the Gaussian-cancelled ratio R(u) := |ϕp (u)| e   main    . Because
s1 + s · 1−s
          s
             1
               =  1  identically,
                             √            √                          2  √        √
                        |ϕp ( s1 t)| |ϕp ( s t)|(1−s1 )/s = e−cmain t R( s1 t) R( s t)(1−s1 )/s .                   (28)

5.4     Precise statement of the Module 4 certificate
Fix a θ-slab [θlo , θhi ] and write plo := 1/θhi , phi := 1/θlo . Quantities carrying a superscript
lo or hi are certified lower or upper bounds valid for every θ in the slab, computed in ball
arithmetic: Γlo ≤ Γ(1 − θ), mlo                     hi    lo             hi                 lo
                                  2 ≤ m2 (θ) ≤ m2 , C∗ ≤ C∗ (q) ≤ C∗ , cmain := (m2 /2) , and
         θ
Rref := 2 hi −1/2 ≥2  θ−1/2                              1−τ              1−τ
                            . In Case 2 we write s1 = 2 (1 + r), s2 = 2 (1 − r) with r ∈ [0, 1),
                  p/2       p/2
and V2 := (s1 + s2 )1/p . As in the proof of Theorem 1.1, only vectors with V2 < C∗ need to
be treated (if V2 ≥ C∗ then Vq (a) > V2 ≥ C∗ by (21)).
   We use five certified inequalities, (C1) to (C5); each is checked by the indicated function on
every slab of the bands where it is used, and its margin is the stated quantity, whose minimum
over the run is reported in Table 2.
(C1) Closed-form excess on τ ∈ (0, τc ] (certify closed form excess). Let rmax be a
                                               plo /2 +(1−r     p /2
certified number with (1 − τc )phi /2 (1+rmax )            max ) lo
                                                                     > 1, and put πlo := 1−τ
                                                                                               p
                                                                                             c       2 ,
                                                                                                1 − rmax
                                                      2                                   2

                                     2p Γ(2 − 3θ)                                     ∥gp′ ∥2L2
                             clo
                              0 :=                (2πlo )p−2 23θ−3/2 ,       ĉhi
                                                                               2 :=               ,
                                      Γ(1 − θ)2                                          3/2
                                                                                       πlo

both enclosed over the whole slab (with (24) for ∥gp′ ∥22 ). The certified inequality is

                             Γ(1 − θ)  clo
                                         0 m2   ĉhi τc m22    2θ−1/2
         margincf :=                           − 2            − √         >0          for all θ in the slab.
                             | 2           2{z        4     } |2 1{z− τc}
                                            gain                     loss

Why it suffices. Let τ ∈ (0, τc ] and suppose that V2 < C∗ ≤ 2θ−1/2 . The latter reads (1 −
               p/2 +(1−r)p/2
τ )p/2 (1+r)  2                < 1; the left side is increasing in r, decreasing in τ , and (for fixed r)
     (1+r)k +(1−r)k
k 7→                is nondecreasing for k ≥ 1 (it is log-convex in k and equals 1 at k = 0, 1);
            2                   √
hence r < rmax and a1 a2 = 1−τ2   1 − r2 ≥ πlo . Using ap1 +ap2 = V2p < 21−p/2 in (22) gives c0 ≥ clo
                                                                                                   0,
                       hi
and (23) gives ĉ2 ≤ ĉ2 . Lemma 5.1(1),(3) with Φ + Φ̃ ≥ Φ and τ ≤ τc give excess ≥ τ ·gain. Since

                                                           18


√                                             √
(1+r)p/2 +(1−r)p/2 ≥ 2, V2 ≥ 2θ−1/2 1 − τ , so the deficit is C∗ −V2 ≤ 2θ−1/2 (1− 1 − τ ) ≤ τ ·loss.
Hence Vq (a) − C∗ ≥ τ margincf > 0. The margin is a coefficient per unit of τ (this is why it does
not degenerate as a → a(2) ).
Box cover in (τ, s1 ). (C2) and (C3) are checked on a cover of {(τ, s1 ) : τ ∈ [τlo , τhi ], s1 ∈
[ 12 , s1,max ]}, s1,max := min((C∗hi )2 , 1 − scut ), by boxes [τa , τb ] × [s1a , s1b ] (initial uniform 6 × 6,
resp. 6 × 4, grid; a failing box is bisected along its longer side down to width 1/2000). On a box,
s2 ∈ [s2a , s2b ] := [max(scut , 1 − s1b − τb ), 1 − s1a − τa ], boxes with s2b ≤ scut are discarded (they
                                                √       √
contain no point with s2 > scut ), ai ∈ [ sia , sib ], and, since V2 /2θ−1/2 = Mp/2 (2s1 , 2s2 )1/2 is
increasing in p and s1 and decreasing in τ ,
                     (2s )plo /2 + (2 max(0, 1 − s − τ ))plo /2 θhi    V2
                         1a                        1a  b
           ϱlo :=                                                     ≤ θ−1/2              on the box.
                                          2                            2
A box is accepted either by V2-dominance, ϱlo > ϱtarg , where ϱtarg := min(1, (L(q) 21/2−θ )hi ) ≥
C∗ /2θ−1/2 (so V2 > C∗ there and nothing more is needed), or by the excess inequality of
(C2)/(C3). Dividing by Rref ≥ 2θ−1/2 is legitimate because the excess lower bound is positive
whenever it is used (ϱlo ≤ ϱtarg forces it).
(C2) Multi-knot global quartic excess (certify global quartic slab; 4B1 with [τlo , τhi ] =
   2    17            33
[ 100 , 100 ], scut = 100 ). On each box set

                  2p Γ(2 − 3θ)              (a1,lo a2,lo )p−2                              ∥gp′ ∥2L2
            clo
             0 :=           2                      p/2        p/2 2−3θ
                                                                          ,   ĉhi
                                                                                2 :=                       ,
                      Γ(1 − θ)     min (C∗hi )p , s1b + s2b                            (a1,lo a2,lo )3/2

which bound c0 from below and ĉ2 from above at every point of the box with V2 < C∗ (by (22),
(23) and ap1 +ap2 = V2p ). With the knots wk := a1,hi uk , uk ∈ {0.22, 0.42, 0.68, 1.02, 1.45, 2.00, 2.75},
put
                                clo    ĉhi                                                     ĉhi     
Pk := max a1,hi min P 1,ρ (uk ), 0 wk2 − 2 wk4 ,                Sk := max min S 1,ρ (uk ), clo
                                                                                            0 kw −   2
                                                                                                        w 3
                                                                                                              ,
                ρ-bins            2     12                                 ρ-bins                   3 k
where P 1,ρ , S 1,ρ are the double sums of Lemma 5.3(2) for (a1 , a2 ) = (1, [ρa , ρb ]), tabulated
                                                     p
once per slab on Nρ = 32 uniform bins of [ scut /s1,max , 1], and the minimum is over the bins
meeting [a2,lo /a1,hi , a2,hi /a1,lo ] (Lemma 5.3(3)). For α = f clo0 /2 with f ∈ {0.70, 0.55, 0.82, 0.42}
(tried in this order), β is computed as in Lemma 5.1(2) with ĉhi            2 , the supremum on each
[1/w
q k+1    , 1/w k ] being evaluated      exactly at the endpoints and at the critical point r∗ = 4α/(3Sk +
  9Sk2 − 32(wk Sk − Pk )α) when it lies in the interval (if the discriminant is negative, q is
increasing). The certified inequality on an excess-accepted box is

                                       Γlo
                margingq := ϱlo +              min α mlo            hi 2 2
                                                                           
                                                         2 τ − 3β (m2 ) τ    − ϱtarg > 0
                                      2Rref τ ∈{τa ,τb }

(the bracket is concave in τ , so its minimum over [τa , τb ] is at an endpoint). By (25), this gives
Vq (a)/2θ−1/2 > ϱtarg ≥ C∗ /2θ−1/2 . On V2-dominance boxes the margin is ϱlo − ϱtarg . These
margins are dimensionless ratio margins (normalized by 2θ−1/2 ), not differences Vq − C∗ .
(C3) Strong-induction Jensen excess. This is checked by certify strong induction slab
                                 20            30                                          √
(4B2, with [τlo , τhi ] = [τsm , 100 ], scut = 100 , p ≥ 6, so that ϱtarg = 1). With wlo := τa C∗lo /Γ(1 −
θhi ) ≤ wind (τ ) and P (wlo ) the double sum of Lemma 5.3(2) on the box [a1,lo , a1,hi ] × [a2,lo , a2,hi ],
the certified inequality is

                                                       Γlo
                                 marginsi := ϱlo +          P (wlo ) − 1 > 0,
                                                      2Rref

which by Lemma 5.2 and monotonicity of Φ + Φ̃ gives Vq (a) > 2θ−1/2 = C∗ .

                                                         19


(C4) Bound 2 on τ ∈ [τc , τb ] (certify bound 012 slab; 4B3a, 4B3b, 4C, where C∗ = 2θ−1/2 ).
[τc , τb ] is split into Nt uniform cells (Nt = 80, 80, 100). On a cell [τa′ , τb′ ], s1 < C∗2 forces
r < r0 := min(1, 22θhi /(1 − τb′ ) − 1), and V2 < C∗ forces r < r1 with r1 obtained by bisection as
in (C1) with τb′ in place of τc ; with reff := min(r0 , r1 ) the certified inequality is
                                          √            √            p
                                            1 + reff + 1 − reff        τa′
                                 q
                                    1−τb′
                   marginb012 :=     2                           +   √     − 2θhi −1/2 > 0,
                                                     2              2 2
                                   √           √
which gives (10) > C∗ because 1 + r + 1 − r is decreasing in r. This is an absolute margin.
(C5) Two-parameter bound Gp (s1 , s) > C∗ (certify Gp on slab; parameters T , τcut , smax
per band below). The claim is Gp (s1 , s) > C∗ for all s1 ∈ [ 12 , (C∗hi )2 ] and s ∈ (0, min(1 − s1 −
τcut , smax )]; by (27) this yields Vq (a) > C∗ whenever s2 ≤ min(1 − s1 − τcut , smax ), i.e. whenever
τ ≥ τcut and s2 ≤ smax . The ingredients are:

     Tables. With u-cells of width 1/50 on [0, T + 1], ϕi ≥ supcell |ϕp | (midpoint value, first
      derivative, |ϕ′′p | ≤ m2 , and the θ-Lipschitz bound of Lemma 3.1(2)), with each ϕi capped
      above at 1 (valid since |ϕp | ≤ 1), so that ϕi ∈ [0, 1] and x 7→ xα is nonincreasing in α
      on the values used below, and for cells in [0, 4] an enclosure Ri of R(u) = |r(u)|, where
                                                         2
      the smooth signed function r(u) := ϕp (u)ecmain u is first enclosed by its midpoint Taylor
                                                                                      2
      expansion with |r′′ | ≤ (m2 + 4cmain u min(1, u) + 2cmain + 4c2main u2 )ecmain u , after which Ri
      is the upper end of the absolute value of this signed enclosure, capped at 1 on cells inside
      (0, 32 ] (by the next item); the R-factorized bound below is only used when the relevant
      u-ranges lie in [0, 4]. Msec := min(1, max(maxua ≥3/2 ϕi , 2Mg /T )) ≥ supu≥3/2 |ϕp |.
                                                       2                     3m2 −m        m3
     R ≤ 1 on (0, 23 ], i.e. |ϕp (u)| ≤ e−cmain u : on (0, 0.45] by     2
                                                                         24
                                                                             4
                                                                                 − 482 (0.45)2 > 0 (as in
                                                     2
      Proposition 4.4) together with ϕp ≥ 1 − u /2 > 0; on [0.44, 1.50], on 106 cells of width h =
       1                                −cmain u2m −ϕ (u ) > (|(e−cmain u2 −ϕ )′ (u )|+h) h +L (u )d
      100 with midpoints um , both e                 p m                       p    m        2    θ b θ
      and ϕp (um ) > (|ϕ′p (um )| + h) h2 + Lθ (ub )dθ , where Lθ (u) := min(7 + 2u, 3u2 + u4 /2).
                            R 1/2           2
     Integral on [0, 21 ]: 0 (1 − e−cmain t )t−2 dt in closed form (valid since both arguments
      √      √
        s1 t, st ≤ 12 and R ≤ 1 there).

     Integral on [ 12 , T ]: cells of width 0.05 on [ 12 , 5] and 0.1 on [5, T ]. On a box [s1a , s1b ] × [sa , sb ]
      and a cell [ta , tb ], with αlo := max(1 + τcut /sb , (1 − s1b )/sb ) ≤ (1 − s1 )/s and αhi :=
      (1 − s1a )/sa , the integrand lower bound is the larger of the direct bound (1 − Π1 Π2 ) and
                                                   2
      the R-factorized bound 1 − e−cmain t R1 R2 , integrated exactly against t−2 dt (the Gaussian
      part via the closed form below). Here Π1 := max ϕi and R1 := max Ri over the cells
                 √           √                                  1
      meeting [ s1a ta , s1b tb ]; on boxes with sa ≥ 25          , Π2 := (max ϕi )αlo and R2 := (max Ri )αlo
                                                                                              √      √
      or (max Ri )αhi according as max Ri ≤ 1 or > 1, over cells meeting [ sa ta , sb tb ]; on
                                                                                           2    √
      the small-s strip sb ≤ 25      1
                                         (and its sub-boxes), Π2 := e−cmain (1−s1b )ta if sb tb ≤ 23 and
                                       2                                           √
      Π2 := max(e−cmain (1−s1b )ta , Msec   αlo ) otherwise, while R := 1 if
                                                                        2            sb tb ≤ 32 (otherwise only
      the direct bound is used). The closed form is
                                     2          2       2
                                e−ct        e−cta   e−ctb √
                        Z tb
                                                                   √             √      
                                  2
                                       dt =       −       − πc erf( c tb ) − erf( c ta ) .
                           ta    t           ta      tb
                      R∞             √           √
     Tail [T, ∞):     T   (1 − |ϕp ( s1 t)||ϕp ( st)|(1−s1 )/s )t−2 dt ≥ max(0, T −1 − Etail ), where
                                                    2M
                                                         g     ∥gp′′ ∥L1 
                                          E1 := min √        ,
                                                    2 s1a T 2 3s1a T 3


                                                           20


R∞       √
      (the second entry only when θhi < 5/16) bounding T |ϕp ( s1 t)|t−2 dt via Lemma 3.1(4):
                            
                                   −c    (1−s1b )T 2 , M αlo · E ,
                                                             
                            max e main
                                                        sec     1      small-s strip,
                   Etail :=                    (2Mg )  2            
                                    α
                            min M2 lo E1 , √
                                                            M αlo −1 , sa ≥ 25
                                                                              1
                                                                                ,
                                            3 s1a sa T 3 2

      with
                                                         2M  2M 
                                                                 g        g
             M2 := min max            max
                                       √          ϕi , min 1,      , √      ≥ sup
                                                                               √
                                                                                     |ϕp (u)|.
                                ua ≥⌊50 sa T ⌋/50             T +1     sa T  u≥ sa T
                                    ub ≤T +1

      Both entries of the outer minimum bound the supremum: in the first, the table cells cover
          √                     √
      [⌊50 sa T ⌋/50, T + 1] ⊇ [ sa T, T + 1] (nonempty since sa ≤ 1), and the tail term covers
      u > T + 1 via |ϕp (u)| ≤ min(1, 2Mg /u) ≤ min(1, 2Mg /(T + 1)) (Lemma 3.1(4)); the second
                                  √
      is Lemma 3.1(4) on all of [ sa T, ∞). In particular M2 ≤ 1. In the small-s case the first
                                √
      factor bounds supt≥T |ϕp ( st)|(1−s1 )/s directly (it is not raised to a further power); in the
      second case the second entry uses one integration by parts on both factors and αlo ≥ 1.

The certified inequality on each box is

                                2 lo  1/2 X
                                      Z                             
                 margingp :=      Γ       +  + max(0, T −1 − Etail ) − C∗hi > 0,
                                π      0        cells

                                                                                          1
an absolute margin. Boxes start from 6 strips in s1 , each split into the strip s ∈ [0, 25  ] and 6
                    1
uniform strips of [ 25 , stop ], and are bisected along the longer side down to width 1/2000.
                                                                             1 4
Proposition 5.4 (Module 4 slab certification). run module 4 covers [ 60        , 9 ] by 345 adaptive
θ-slabs (initial uniform subdivisions 64, 120, 40, 12, 16, 10 of the six bands, bisected on failure)
and certifies on every slab the following combinations, with the minimum margins of Table 2:

     4A [ 13
           4 4
              , 9 ], p ∈ [2.25, 3.25]: (C5) with T = 10, τcut = 0, smax = ∞.

     4B1 [ 16 , 13
                 4                                    2
                    ], p ∈ [3.25, 6]: (C1) with τc = 100 ; (C5) with T = 12, τcut = 0, smax = scut =
       33                     2   17        33
      100 ; (C2) on τ ∈ [ 100 , 100 ], s2 > 100 .

     4B2 [ 16
            1 1                                                2
               , 6 ], p ∈ [6, 16]: (C1) with τc = τsm := min( 100        2 ); (C5) with T = 12, τ
                                                                  , 2.5 θhi                      cut = 0,
                         30                      20        30
      smax = scut = 100 ; (C3) on τ ∈ [τsm , 100 ], s2 > 100 .

     4B3a [ 201 1              1 1
                 , 16 ], 4B3b [ 40                          2 ; (C4) on [τ , τ ] with τ = 34 , resp. 36 ;
                                   , 20 ]: (C1) with τc = 3θhi            c b          b  100         100
      (C5) with T = 12, τcut = τb , smax = ∞. (The verifier would fall back to τc = 2.5θhi       2 , resp.
          2 , if (C1) failed at 3θ 2 ; this was not needed on any slab.)
      2.2θhi                          hi

     4C [ 60
           1 1                                       2 ; (C4) on [τ , 38 ]; and, analytically, Lemma 6.1
              , 40 ], p ∈ [40, 60]: (C1) with τc = 3θhi            c 100
                                       38                              12
      with Lemma 6.4(3) on τ > 100 (where s2 = 1 − s1 − τ < 100            ).
                                             1 4
Consequently Vq (a) > C∗ (q) for every θ ∈ [ 60 , 9 ] and every a in Case 2 (in 4B2 under the
strong-induction hypothesis of Lemma 5.2).

Proof. Let a be in Case 2 with V2 < C∗ , so τ > 0. In 4A, s2 ≤ 1 − s1 , so (C5) applies. In
              2                                33                                      33
4B1, if τ ≤ 100  use (C1); otherwise if s2 ≤ 100   use (C5); otherwise s2 > 100             and s1 > 12 force
τ < 12 − 100
         33     17
             = 100 (Lean: horizontal cut dichotomy), so (τ, s1 ) lies in a box of the (C2) cover.
                             30   20
4B2 is identical with (C3), 100 , 100 . In 4B3a/b, τ ∈ (0, τc ], [τc , τb ], or (τb , 1) is handled by (C1),
                                                                             38
(C4), (C5) respectively (τ > τb gives s2 < 1 − s1 − τb ). In 4C, τ > 100         is covered by Lemma 6.4.
In each case the cited inequality was shown above to imply Vq (a) > C∗ .


                                                        21


Table 2: Minimum certified margins in Module 4 by band and component. “cf” is a per-unit-τ
coefficient, “gq”/“si” are dimensionless ratio margins (subscript V2: V2-dominance boxes; exc:
excess boxes), “b012”/“gp” are absolute margins.
    Band Slabs (C1) cf           (C2) gq: V2 / exc             (C3) si: V2 / exc             (C4) b012      (C5) gp
    4A      138   ·              ·                             ·                             ·              1.473 × 10−6
    4B1     120   4.659 × 10−2   1.343 × 10−4 / 2.894 × 10−8   ·                             ·              1.081 × 10−6
    4B2      49   3.226 × 10−2   ·                             1.852 × 10−4 / 4.331 × 10−7   ·              5.618 × 10−6
    4B3a     12   1.899 × 10−2   ·                             ·                             9.213 × 10−4   9.456 × 10−3
    4B3b     16   3.996 × 10−2   ·                             ·                             7.197 × 10−4   3.486 × 10−3
    4C       10   6.415 × 10−1   ·                             ·                             3.866 × 10−4   ·


6       Module 5: Analytic Large-p Tail (p ≥ 60, θ ∈ (0, 1/60])
As p → ∞, |Zi | concentrates around 1 with variance O(1/p2 ), while 21/p−1/2 = √12 (1 + logp 2 +
O(p−2 )). We resolve the entire semi-infinite range p ∈ [60, ∞) via four explicit lemmas.

Lemma 6.1 (Dimension-Free Variance-Distance Bound). For every p ∈ (2, ∞) (θ = 1/p) and
every a ∈ S n−1 ,                            s
                                                  πθ
                           Vq (a) − V1 (a) ≤           − 1.                        (29)
                                               sin(πθ)

Proof. Coupling Zi = εi |Zi | with the same Rademacher sign εi and applying triangle inequality
and Cauchy-Schwarz gives
                                           n
                                           X                            
                  Vq (a) − V1 (a) ≤ E            ai εi Γ(1 − θ)|Zi | − 1
                                           i=1
                                          n
                                                                              !1/2       s
                                          X                                                     πθ
                                                a2i E (Γ(1 − θ)|Zi | − 1)2
                                                                            
                                     ≤                                               =               − 1,
                                                                                             sin(πθ)
                                          i=1
        P 2                                                                        πθ
since    ai = 1, Γ(1 − θ)E|Zi | = 1, and Γ(1 − θ)2 E[Zi2 ] = Γ(1 − θ)Γ(1 + θ) = sin(πθ) .

Lemma 6.2 (Gumbel-Logistic Excess Lemma for τ ∈ (0, 4/p2 ]). For every p ≥ 60 and every
                                 p/2    p/2
a ∈ S n−1 with s1 < 22/p−1 , (s1 + s2 )1/p < 21/p−1/2 , and τ = 1 − s1 − s2 ∈ (0, 4/p2 ], we have
Vq (a) > 21/p−1/2 .
                                                                      1
Proof. Substitute |Zi | = eζi /p in (4); the density of ζi on R is Γ(1−1/p) exp (1 − 1/p)ζ − eζ . On
                                                                                               
                                                                               1/2
[−2, 2], e−ζ/p ≥ e−2/p ≥ e−1/30 , so the density dominates hfac := e−1/30 /Γ(59/60) times the
standard Gumbel density exp(ζ −eζ ). Writing s1 = 1−τ                1−τ
                                                   2 (1+r) and s2 = 2 (1−r), the hypothesis
 p/2       p/2
(s1 +s2 )1/p < 21/p−1/2 forces (1+r)p/2 +(1−r)p/2 < 2(1−τ )−p/2 ; using (1+r)q
                                                                             p/2 +(1−r)p/2 ≥

2 + p(p−2)
       4   r2 and (1 − τ )−p/2 ≤ 1 + 4/p for τ ≤ 4/p2 , p ≥ 60 yields r ≤ rmax :=                            32
                                                                                                         p2 (p−2)
                                                                                                                  . Hence
δ := p2 log 1−r
            1+r
                  < 0.75 and a1 e2/p < 0.75 for all p ≥ 60. On |ζ1 |, |ζ2 | ≤ 2, the mean-value theorem
gives D = |a1 eζ1 /p − a2 eζ2 /p | ≤ 0.75 |ζ1 − ζ2 + δ|/p. Certifying the truncated Gumbel-difference
                         R min(2,2+v)
density ftrunc (v) := max(−2,−2+v) exp(ζ − eζ ) exp(ζ − v − eζ−v ) dζ ≥ 0.088616 > 0.085 on
|v| ≤ 1.75 yields P(D ≤ u) ≥ cg pu for all u ∈ [0, 3/(4p)] with cg := 2hfac · 0.088616/0.75 > 0.214.
    Integrating Φ′ (u) = P(D ≤ u) gives Φ(w) ≥ 21 cg pw2 for w ∈ [0, 4p      3                  3
                                                                                ], and for w > 4p (where
Φ′ (u) ≥ 34 cg ),                                                            
                                        3      3           3      3            3
                         Φ(w) ≥ Φ           + cg w −           ≥ cg w −             .
                                       4p      4          4p      4           8p


                                                           22


c p
(The last bound in fact holds for every w ≥ 0: 12 cg pw2 − 43 cg (w − 8p
                                                                       3              3 2
                                                                         ) = g2 (w − 4p ) ≥ 0.) By
                                                           √                     1
Szarek’s inequality and Cauchy-Schwarz, w0 := E|W | ≥ wc τ with wc := √2Γ(59/60) . Meanwhile,
the two-coordinate deficit satisfies

                      p/2       p/2                      √          21/60−1/2
        21/p−1/2 − (s1      + s2 )1/p ≤ 21/p−1/2 1 −
                                                                
                                                             1−τ ≤ p           τ =: Lloss τ,
                                                                  2 1 − 4/3600
            √
since 1 −   1 − τ = 1+√τ1−τ ≤ 2√τ1−τ . By (21), Jensen’s inequality, and Γ(1 − 1/p) ≥ 1, the
                                      √                                         √
excess is at least 12 Φ(w0 ) ≥ 12 Φ(wc τ ), since Φ is nondecreasing and w0 ≥ wc τ . We split
                √
according to wc τ (not w0 ):
          √                    √
                                      c w2         c w2
    If wc τ ≤ 4p
                3
                  , then Φ(w2τc τ ) ≥ g4 c p ≥ 60 · g4 c > 2Lloss (certified in run module 5).
            √                   √
    If wc τ > 4p 3
                    , set t := p τ ; then t > tsw := 4w3 c and t ≤ 2 because τ ≤ 4/p2 , so t ∈ (tsw , 2].
                 √             √
     Then Φ(w2τc τ ) ≥ 83 cg wc τ −3/(8p) = 38 cg p wc t−3/8         d wc t−3/8
                                                                                   3/4−wc t
                                  τ                     t2
                                                             . Since dt    t2
                                                                                     =   t3
                                                                                              ≤ 0 for t ≥
                                                                   3        wc tsw −3/8 2wc −3/8 
     tsw , the minimum over [tsw , 2] occurs at t = 2, and 60 · 8 cg min         t2sw
                                                                                       ,    4      > 2Lloss
     (certified in run module 5).
                                     √
In both regimes 21 Φ(w0 ) ≥ 12 Φ(wc τ ) > Lloss τ , proving Vq (a) > 21/p−1/2 strictly.

Lemma 6.3 (Bound 0/1/2 on τ ∈ [4/p2 , 42/100]). For every   √
                                                                 p√≥ 60 and
                                                                        √
                                                                            every a ∈ S n−1 with
       2/p−1             2                                    s1 + s2     τ
s1 < 2       and τ ∈ [4/p , 42/100], Bound 2 (10) satisfies      2    + 2√2 > 21/p−1/2 .

Proof. For s1 = 1−τ    (1 + r) < 22/p−1 , we have r ≤ r0 (p, τ ) := min 1, 22/p /(1 − τ ) − 1 , and
                                                                                                
√      √             2
  s1 + s2 is minimized at r = r0 (p, τ ). Since both 21/p−1/2 and r0 (p, τ ) are strictly decreasing in
p, certifying the inequality at p = 60 over 400 FLINT-Arb intervals covering τ ∈ [4/3600, 42/100]
proves it simultaneously for all p ≥ 60. On τ √  ∈ [4/p2 , 4/3600]
                                                            √      (when p > 60), write τ = t2 /p2
with t ∈ [2, p/30]. Using 22/p − 1 ≤ 1.42/p and 1 + r + 1 − r ≥ 2 − r2 for r ∈ [0, 1], we obtain
r0 ≤ 1.43/p + 1.01τ and
                                  √                                                            2
         √             r2
                                                                          
                                   τ          t/2 − 0.71           1            1.43
          1−τ        1− 0       +    − 21/p ≥            − 0.51τ −                   + 1.01τ        >0
                        2         2               p                2             p

for all p ≥ 60 and t ∈ [2, p/30].

Lemma 6.4 (Quantitative Szarek Stability and G∞ on τ > 42/100). Define the Rademacher
decoupling functions
                                          Z π/2
                                    2√          1 − (cos u)1/s
                       F∞ (s) :=        s                       du,
                                    π      0        sin2 u
                                                     √             √
                                    2 ∞ 1 − | cos( s1 t)| | cos( s t)|(1−s1 )/s
                                      Z
                     G∞ (s1 , s) :=                                             dt.
                                    π 0                      t2

Then:

   1. For every s ∈ (0, 1/2), F∞ (s) − √12 ≥ clin    1
                                                             
                                                     2 −s        with certified slope clin ≥ 0.14828 > 0.145.

   2. For every ordered probability vector s1 ≥ s2 ≥ · · · ≥ sn ≥ 0 with s1 ≤ 1/2 and s1 + s2 ≤
      58/100 (τ ≥ 42/100),
                                        n
                                       X         s1 + s2     29
                                           s2i ≤         ≤       ,
                                                    2        100
                                       i=1

      and consequently V1 (a) ≥ ni=1 si F∞ (si ) ≥ √12 + clin 12 − 100
                                                                   29
                                                                         ≥ √12 + 0.031138.
                               P                                       


                                                    23


3. For all s1 ∈ [1/2, 22/40−1 ] and all s ∈ (0, 12/100], G∞ (s1 , s) ≥ 0.75502.
                                  q
                                      π/60
By Lemma 6.1, for all p ≥ 60 ( sin(π/60)     − 1 + (21/60−1/2 − 2−1/2 ) ≤ 0.029596 < 0.031138) and
                                                                          q
                                                                              π/40
for all p ≥ 40 when s1 ∈ (1/2, 22/p−1 ) and s2 ≤ 12/100 (21/40−1/2 + sin(π/40)     − 1 ≤ 0.75155 <
0.75502), we obtain Vq (a) > 21/p−1/2 .
                           R π/2        u)α
Proof. (1) Write I(α) = 0 1−(cos   sin2 u
                                            du; for α ≥ 2, both integrands of I(α) and I ′ (α) are
strictly decreasing in u ∈ (0, π/2). On s ∈ (0, 0.01], we use two elementary inequalities valid on
                      2                                                4     6               u2
(0, π/2]: cos u ≤ e−u /2 and sin12 u ≥ u12 + 13 (since sin2 u ≤ u2 − u3 + 2u          2
                                                                           45 , so sin u(1 + 3 ) ≤
     u 6
u2 − 135 (9 − 2u2 ) < u2 as 2u2 ≤ π 2 /2 < 9). Thus
                     Z π/2
                2√
                                                  
                               −u2 /(2s)
                                          1     1
       F∞ (s) ≥    s       1−e                 +     du
                π     0                     u2 3
                           √        √         r  r                         √
                                                                      1 √
                  r                                                   
                2     π 2 s         2 s π         πs      2     4               2
              ≥         −       +             −         =   −     2
                                                                    −     s − √ s,
                π     2     π        3π     2      2      π     π     3      3 π
                R π/2 1−e−u2 /(2s)                     ∞          π/2    2
                                   du ≥ √1s π2 − π/2 du     and 0 e−u /(2s) du ≤ πs
                                           p       R                   R                     p
where we used    0         u2                            u2                            2 . At s ≤ 0.01
this yields (F∞ (s) − 2−1/2 )/(1/2 − s) ≥ 0.1618 > 0.150. FLINT-Arb enclosures certify F∞      ′ (s) <

−0.150 on [0.35, 0.50] and (F∞ (s)P    −2  −1/2 )/(1/2 − s) ≥ 0.14828 on
                                                                       P [0.01, 0.35].
    (2) Since si ≤ s2 for i ≥ 3 and ni=3 si = 1 − s1 − s2 , we have ni=1 s2i ≤ s21 + s2 (1 − s1 ). The
identity 2(s21 + s2 (1 − s1 )) − (s1 + s2 ) = −(1 − 2s1 )(s1 − s2 ) ≤ P
                                                                      0 (formally proved for arbitrary
finite lists in Lean as orderedPsum sq le 29 over 100) yields ni=1 s2i ≤ (s1 + s2 )/2 ≤ 29/100,
so V1 (a) − 2−1/2 ≥ clin (1/2 − s2i ) ≥ 0.14828 · 0.21 ≥ 0.031138.
                    √                  √                     √            √                  2
    (3) On [0, 2], s1 t < π/2 and s t < π/2 give | cos( s1 t)| | cos( s t)|(1−s1 )/s ≤ e−t /2 , yield-
    R2      −t2 /2                √          −2                               √
ing 0 1−et2        dt = π/2 erf( 2)− 1−e2 . For the tail [30, ∞), let ω := s1 ∈ [2−1/2 , 21/40−1/2 ].
                       p
                                                                                            kπ (k+1)π
Then t7 := 7π  ω ≥ 30.57 > 30, so [t7 , ∞) ⊂ [30, ∞). On each half-period [tk , tk+1 ] = [ ω ,     ω  ]
(k ≥ 7), symmetry of 1 − | cos(ωt)| about the midpoint tk+1/2 = (k + 12 )π/ω and strict convexity
of t 7→ t−2 give (tk +u/ω)
                       1
                          2 + (t
                                     1
                                 k+1 −u/ω)
                                          2 ≥ t2
                                                  2
                                                      , whence
                                                k+1/2

                Z tk+1                                                     Z tk+3/2
                         1 − | cos(ωt)|       π/ω             2            2            dt
                                  2
                                        dt ≥ 2             1−         ≥ 1−               2
                                                                                           .
                 tk             t            tk+1/2           π            π    tk+1/2 t

                              R∞                                                      √
Summing over k ≥ 7 yields 30 1−| cos(ωt)|
                                      t2
                                             dt ≥ 1−2/π      1−2/π
                                                     t7.5 ≥ 7.5π 2 >
                                                                √
                                                                     1−2/π
                                                                       35  (since 7.5π 2 < 33.4 <
35). Combining [0, 2], interval quadrature on [2, 30] (12 strips in s1 and (0, 0.01] ∪ 48 strips on
[0.01, 0.12]), and the tail bound certifies G∞ (s1 , s) ≥ 0.75502.


7    Completion of the Proof of Theorem 1.1
                                                                        √
Proof of Theorem 1.1. At q =√ 1, Szarek’s theorem [12] gives V1 (a) ≥ 1/ 2 with equality if
and only if a = (±ei ± ej )/ 2; at q = 2, rotational invariance gives V2 (a) ≡ 1. Fix any
                                                                                    1
                                                                                        −1
q ∈ (1, 2) (θ = 1/p ∈ (0, 1/2)). By Proposition 2.3, C∗ (q) in (5) equals 2 2 q for q ∈ (1, 4/3] and
          1
            −1
L(q) < 2 2 q for q ∈ (4/3, 2).
    We prove by strong induction on the support size n = | supp(a)| that for every a ∈ S n−1 ,
Vq (a) ≥ C∗ (q), with strict
                      √      inequality whenever either q ∈ (4/3, 2), or q ∈ (1, 4/3] and a is not of
the form (±ei ± ej )/ 2.

     For n = 1, Vq (e1 ) = 1 > C∗ (q) strictly.


                                                      24


 For n = 2, Theorem 2.1 gives Vq (a1 , a2 ) = (|a1 |p + |a2 |p )1/p ≥ 21/p−1/2 ≥ C∗ (q) by strict
      convexity of t 7→ tp/2 (p > 2). If q ∈ (4/3, 2), then 21/p−1/2√     > L(q) = C∗ (q) strictly; if
      q ∈ (1, 4/3], equality holds if and only if |a1 | = |a2 | = 1/ 2.

     For n ≥ 3 (τ = 1 − s1 − s2 > 0 and s2 > 0), if s1 ≥ C∗ (q)2 then Bound 1 (9) gives
                 p/2   p/2        √                                          p/2   p/2
      Vq (a) ≥ (s1 +s2 )1/p > s1 ≥ C∗ (q) strictly. Likewise, whenever (s1 +s2 )1/p ≥ C∗ (q),
                                                       p/2  p/2
      identity (21) gives strict inequality Vq (a) > (s1 + s2 )1/p ≥ C∗ (q) because τ > 0 implies
      P(|W | > 0) > 0 and fD (0) > 0 implies Φ(w) > 0 for all w > 0. Otherwise s1 < C∗ (q)2 and
        p/2    p/2
      (s1 + s2 )1/p < C∗ (q), and θ ∈ (0, 1/2) lies in at least one of the five certified regimes:

         1. If θ ∈ [ 49 , 21 ), Propositions 4.1 and 4.2 certify J˜p (y) > 0 on [0, 1), so (14) and (15) give
            Vq (a) > L(q) = C∗ (q) strictly.
                     1 4
         2. If θ ∈ [ 60 , 9 ] and s1 ≤ 1/2 (Case 1), at least one coordinateP
                                                                            has si < 1/2 (as n ≥ 3), so
            Proposition 4.4 gives Fp (si ) > C∗ (q) strictly and Vq (a) ≥ si Fp (si ) > C∗ (q) strictly.
                     1 4
         3. If θ ∈ [ 60 , 9 ] and s1 ∈ (1/2, C∗ (q)2 ) (Case 2), Proposition 5.4 gives Vq (a) > C∗ (q)
            strictly in every sub-band (using the strong-induction hypothesis on n − 2 < n in
            sub-band 4B2 via Lemma 5.2, and non-inductive bounds in all other sub-bands).
                       1
         4. If θ ∈ (0, 60 ] (p ≥ 60), Module 5 (Lemmas 6.1, 6.2, 6.3, and 6.4) certifies Vq (a) >
            2 1/p−1/2 = C∗ (q) strictly for both Case 1 and Case 2.

Finally, for q ∈ (4/3, 2), Proposition 2.3 shows limn→∞ Vq (a(n) ) = L(q) = C∗ (q) < Vq (a(2) ),
completing the proof of Theorem 1.1.


8     Independent Multi-Layer Verification and Reproducibility
To ensure complete transparency and reproducibility of all computer-assisted interval enclosures
and algebraic foundations, the verification artifact is publicly available under the MIT Li-
cense at https://github.com/lluiseriksson/barthe-naor-minimal-projections, verified
continuously by GitHub Actions across five layers:

    1. Zero-Float FLINT-Arb Verifier (verify/): The script verify zero float.py is
       audited by Python’s AST parser to have (0, 0, 0) floating-point literals, float() calls,
       and floating-point imports (math, numpy, scipy, mpmath). Every real quantity uses exact
       rationals and directed-rounding ball arithmetic in python-flint (flint.arb, 30 to 35
       significant digits). Every certified inequality is stated in Propositions 4.1, 4.2, 4.4, and 5.4
       (and Lemmas 6.2 to 6.4 for Module 5) together with its domain and enclosure method, so
       that the implication from certificates to Theorem 1.1 can be checked from the manuscript
       alone. The verifier writes all minimum margins, per Module 4 component and per Module
       3 small-y branch, to verify/certificate.json. Table 3 summarizes the certified bounds,
       and Appendix A gives the code map.

    2. High-Precision Independent Check (verify/hp check.py): Independent 60-digit
       mpmath spot check (it does not certify anything by itself) (HP ALL PASS) confirming
       Theorem 2.1 to < 10−61 , Proposition 2.3 at q0 = 4/3 to < 10−48 , equations (22) and (24)
       to < 10−59 , kernel positivity, phase separation at q ∈ {5/4, 4/3, 3/2}, and benchmark
       values (Table 4).

    3. Adversarial Test Suite (tests/test barthe naor.py): Runs under pytest -W error,
       including negative controls verifying that a(4) and a(10) strictly beat a(2) at q = 3/2, that
       Vq (a(3) ) > Vq (a(2) ) at q ∈ {4/3, 3/2}, that theP
                                                          naive Case 1 bound Fp (1) falls below C∗ (p)
       at p = 4, that the quadratic weight bound            s2i ≤ 29/100 is sharp and violated once
       s1 + s2 > 58/100, that the corrected bounds of Lemma 3.1(2),(3) hold numerically while

                                                     25


the superseded claim E[X] < 0.80 fails at θ = 50/101, that evaluating the quartic of
        Lemma 5.1(2) at 2α/(3Sk ) instead of r∗ can miss its maximum, and that all margins
        recorded in certificate.json are positive.

     4. Lean 4.36.0 Formalization (lean/): Self-contained Init-only file BartheNaorMinimal
        Projections.lean (zero Mathlib, built with -DwarningAsError=true, free of sorry,
        admit, and native decide, axioms in {propext, Quot.sound}) formally checking (in 16
        main theorems plus 2 auxiliary list lemmas) elementary discrete, algebraic, and rational-
        stitching facts: Hölder duality at q0 = 4/3, strict ordering of all 10 interior rational stitch
        points in (0, 1/2), the cleared-denominator polynomial identity for ∥gp′ ∥2L2 and itsPpositivity
        for p ≥ 3, the fD (0) exponent identity, the universal ordered-weight inequality ni=1 s2i ≤
         29
        100 for arbitrary finite lists, the endpoint-minimum theorem for min(A, z) − min(B, z),
        zero-gap coverage of (0, 1/2) by all five modules and sub-bands, the weight-space and
        horizontal-cut dichotomies, the cleared-denominator constants of Lemma 3.1(2),(3), the
        tangent identity of Lemma 6.2, and the critical-point identity for r∗ in (C2). These are
        simple facts; the Lean layer does not touch any real-analytic step, which are all certified
        by Layer 1.

     5. Automated Manuscript Build: Reproducible LATEX compilation with zero warnings
        and zero overfull or underfull boxes.


     Table 3: Summary of zero-float FLINT-Arb certified modules covering θ = 1/p ∈ (0, 1/2).
 Mod.       Exact θ-interval (p-range)              Certified domain & method                                Certified lower margin
 1            50 1
            [ 101  , 2 ) (p ∈ (2, 2.02])            J˜p /( 21 − θ) on [0, ycut ); pointwise on [ycut , 1)    ≥ 6.154 × 10−2 (rescaled)
 2            4 50
            [ 9 , 101 ] (p ∈ [2.02, 2.25])          J˜p on [0, ytop ] (225 slabs); pointwise on [ytop , 1)   ≥ 7.275 × 10−5
              1 4
 3          [ 60 , 9 ] (p ∈ [2.25, 60], s1 ≤ 12 )   Ip on [0.1, yhi ] (282 slabs) + edge proofs              ≥ 1.007 × 10−5
              1 4
 4          [ 60 , 9 ] (p ∈ [2.25, 60], s1 > 12 )   (C1) to (C5) on six sub-bands (345 slabs)                see Table 2
                  1
 5          (0, 60   ] (p ∈ [60, ∞))                Gumbel, B0/1/2, Szarek, G∞                               gap = 0.0311 > 0.0296


                                                                 1
                                                                                       q
                                                                     − 1q                     2(1−1/q)
Table 4: Benchmark values of Vq (a(2) ) = 2 2                               , L(q) =       sin(π(1−1/q)) , and C∗ (q) verified to 60
decimal digits.
        q            p        Vq (a(2) )              L(q)                      C∗ (q)              Regime
        1            ∞        0.7071067812            0.7978845608              0.7071067812        Regime I (Szarek)
        10/9         10       0.7578582833            0.8044958642              0.7578582833        Regime I (Szarek)
        6/5          6        0.7937005260            0.8164965809              0.7937005260        Regime I (Szarek)
        5/4          5        0.8122523964            0.8249367531              0.8122523964        Regime I (Szarek)
        4/3          4        0.8408964153            0.8408964153              0.8408964153        Critical (q0 = 4/3)
        7/5          7/2      0.8619728212            0.8549178767              0.8549178767        Regime II (Gaussian)
        3/2          3        0.8908987181            0.8773826753              0.8773826753        Regime II (Gaussian)
        5/3          5/2      0.9330329915            0.9171530839              0.9171530839        Regime II (Gaussian)
        2            2        1.0000000000            1.0000000000              1.0000000000        Euclidean (constant)


A       Code-to-Theorem Verification Map
Table 5 maps each certified inequality and structural lemma in the manuscript to the exact
implementing function in the public repository.


                                                                        26


Table 5: Mapping between manuscript results and verification code in verify zero float.py
and the Lean module.
Manuscript result               Implementing function / theorem             Certified property
Lemma 3.1(4) (Mg , ∥gp′′ ∥1 )   two Mg upper, gpp L1 upper                  1-IBP and 2-IBP decay constants
Eq. (16) (C1 , C2 )             certify ibp C1 C2                           Near-2 IBP tail constants on [2, 2.25]
Proposition 4.1 (Module 1)      run module 1                                F/t4 > 0, ycut , rescaled margin
Proposition 4.2 (Module 2)      run module 2                                225 slabs, Taylor + J˜p ≥ 7.275 × 10−5
Proposition 4.4 (Module 3)       mod3 worker, run module 3                  282 slabs, Ip , top range (a)-(e), eq. (20)
(C1), (C2)                      certify closed form excess,                 Closed-form (0, τc ] and 7-knot
                                certify global quartic slab                 ρ-table quartic excess (4B1)
(C3), Lemma 5.3                 precompute v quad, eval Phi and slope lo,   Incomplete-Gamma y = 1 split, integer
                                certify strong induction slab               kernel, strong-induction Jensen (4B2)
(C4)                            certify bound 012 slab                      Bound 2 on [τc , τb ]
                                                                                        2
(C5), eq. (27), (28)            certify Gp on slab                          |ϕp | ≤ e−cu , Gaussian integral, Etail
Proposition 5.4                  mod4 worker, run module 4                  345 slabs, per-component margins
Lemmas 6.1 to 6.4               run module 5                                Gumbel, B0/1/2, clin , G∞ (p ≥ 60, 40)
Algebraic & stitching lemmas    BartheNaorMinimalProjections.lean           16 + 2 auxiliary Lean Init-only theorems


References
 [1] K. Ball, Cube slicing in Rn , Proc. Amer. Math. Soc. 97 (1986), 465 to 473.

 [2] F. Barthe and A. Naor, Hyperplane projections of the unit ball of ℓnp , Discrete Comput.
     Geom. 27 (2002), 215 to 226.

 [3] S. Brazitikos and A. Eskenazis, The dimension-free threshold for maximal sections of ℓp ,
     preprint arXiv:2611.07619 (2026).

 [4] G. Chasapis, H. König, and T. Tkocz, From Ball’s cube slicing inequality to Khinchin-type
     inequalities for negative moments, J. Funct. Anal. (2021) (arXiv:2011.12251).

 [5] A. Eskenazis, P. Nayar, and T. Tkocz, Resilience of cube slicing in ℓp , Duke Math. J. 173
     (2024), no. 17, 3377 to 3412 (arXiv:2211.01986).

 [6] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981),
     no. 3, 231 to 283.

 [7] H. König, On hyperplane sections and projections in ℓnp , Banach J. Math. Anal. 18 (2024),
     Article 64 (arXiv:2403.14456).

 [8] R. Latala and K. Oleszkiewicz, On the best constant in the Khinchin-Kahane inequality,
     Studia Math. 109 (1994), no. 1, 101 to 104.

 [9] M. Meyer and A. Pajor, Sections of the unit ball of ℓnp , J. Funct. Anal. 80 (1988), 109 to
     123.

[10] F. Nazarov and A. Podkorytov, Ball, Haagerup, and distribution functions, in Complex
     Analysis, Operators, and Related Topics, Oper. Theory Adv. Appl. 113, Birkhäuser (2000),
     247 to 267.

[11] K. Oleszkiewicz, On p-pseudostable random variables, Rosenthal spaces and ℓnp ball slicing,
     in Geometric Aspects of Functional Analysis, Lecture Notes in Math. 1807, Springer (2003),
     188 to 210.

[12] S. J. Szarek, On the best constants in the Khinchin inequality, Studia Math. 58 (1976), 197
     to 208.


                                                        27
