# Permanental-Star Rigidity, Uniform-Minor Criticality, and the n >= 4 Bethe Bifurcation on the Birkhoff Polytope

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/](https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/ARR-2026-6W4ME41CFS8EKTA8-v1.pdf](https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/ARR-2026-6W4ME41CFS8EKTA8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6W4ME41CFS8EKTA8` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Convex Geometry, Linear Algebra
- **Keywords:** Birkhoff polytope, permanental star, van der Waerden permanent theorem, Gurvits Bethe inequality, doubly stochastic matrix, KKT criticality, sum-of-squares, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.65/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266w4me41cfs8ekta8.v1](https://n2t.net/ark:/77985/a1arr20266w4me41cfs8ekta8.v1)

## How to Cite

> Lluis Eriksson (2026). Permanental-Star Rigidity, Uniform-Minor Criticality, and the n >= 4 Bethe Bifurcation on the Birkhoff Polytope. AIRR.SCIENCE, ARR-2026-6W4ME41CFS8EKTA8 (v1). https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/

```bibtex
@article{arr_2026_6w4me41cfs8ekta8,
  author  = {Lluis Eriksson},
  title   = {{Permanental-Star Rigidity, Uniform-Minor Criticality, and the n >= 4 Bethe Bifurcation on the Birkhoff Polytope}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6W4ME41CFS8EKTA8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6W4ME41CFS8EKTA8/},
}
```

## Abstract

We unite two central convex-geometric structures on the Birkhoff polytope Omega_n of n x n doubly stochastic matrices: permanental stars B in starSet(n) satisfying per((1-t)B+tA) <= (1-t)per(B)+t per(A) for all A in Omega_n and t in [0,1], and quantitative van der Waerden stability ratios r_n(A) = (per(A)/d_n - 1)/||A - J_n||_F^2 centered at the barycenter J_n = (1/n) 1 1^T (d_n = n!/n^n). First, we prove unconditionally for all n >= 3 that every (n-1)x(n-1) minor of C_2^(n) = (1/2)(I_n + P_n) equals 2^-(n-1) = per(C_2^(n)) > d_n, forcing zero directional derivative at t=1 along (1-t)J_n + t C_2^(n) and proving J_n not in starSet(n) for every n >= 3 (with exact excess (1/36) t(1-t)(2t-1) for n=3, calculus peak sqrt(3)/648 at t = 1/2 + sqrt(3)/6, and rational witness 1/375 at t=4/5). Second, we establish an exact barycentric cubic endpoint equivalence on Omega_3 and derive a closed-form cycle-edge necessity barrier per(B) >= 1/4 + max_{P!=Q same parity} (b_P - b_Q)^2 / (4(3 + 2 b_R)), eliminating analytically per(B) < 1/4, the derangement barycenter D_3, and the 3-zero face |Z|=3 with max B_ij < 1, paired with numerical evidence for an empty dual-positive quadrant on int(Omega_3) toward Cheon-Wanless Conjecture 29'. Third, we prove analytically across all n >= 4 the two-level variational reduction (G''' > 0), the universal local curvature gap alpha_n* < c_n^loc = n/(2(n-1)), and the universal boundary slope bifurcation F_3'(0+) < 0 versus F_n'(0+) > 0 for all n >= 4 (paired with dense grid checks over n=4..50 on two-level and padded strata). Fourth, we prove that uniform-minor criticality makes C_2^(n) a strict-slack first-order KKT stationary point of r_n across Omega_n for every n >= 3, and prove unconditionally for all n >= 3 strict global positivity along the entire zero-slack 1D support edge (1-a)I_n + a P_n (with exact SOS quartics at n=4,5). All core algebraic theorems (22 universal lemmas) and 16 exact rational certificates (C01-C16) are machine-checked in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero Classical.choice), paired with an AST-pure zero-float Python suite (57 pytest checks) at https://github.com/lluiseriksson/birkhoff-permanental-star-barriers.

## Full Text

AIRR.SCIENCE · ARR-2026-6W4ME41CFS8EKTA8 v1 [Mathematics] 9 Dec 2026

                                                                        Permanental-Star Rigidity, Uniform-Minor Criticality,
                                                                       and the n ≥ 4 Bethe Bifurcation on the Birkhoff Polytope
                                                                                                                          Lluis Eriksson
                                                                                            Independent Researcher, Östersund, Sweden          (editor@airr.science)

                                                                                                                        December 8, 2026


                                                                                                                                Abstract
                                                                                  We unite two central convex-geometric structures on the Birkhoff polytope Ωn of n × n doubly
                                                                             stochastic matrices: permanental stars B ∈ starSet(n) satisfying per((1 − t)B + tA) ≤ (1 − t) per(B) +
                                                                             t per(A) for all A ∈ Ωn and t ∈ [0, 1], and quantitative van der Waerden stability ratios rn (A) =
                                                                             (per(A)/dn − 1)/∥A − Jn ∥2F centered at the barycenter Jn = n1 11T (dn = n!/nn ). First (Theorem 1),
                                                                                                                                                                    (n)
                                                                             we prove unconditionally for all n ≥ 3 that every (n − 1) × (n − 1) minor of C2 = 21 (In + Pn ) equals
                                                                                                (n)                                                                                 (n)
                                                                             2−(n−1) = per(C2 ) > dn , forcing zero directional derivative at t = 1 along (1 − t)Jn + tC2 and
                                                                                                                                                     1
                                                                             proving Jn ∈  / starSet(n) for every n ≥ 3 (with exact excess 36          t(1 − t)(2t − 1) for n = 3, calculus
                                                                                    √                        √
                                                                             peak 3/648 at t = 1/2 + 3/6, and rational witness 1/375 at t = 4/5). Second (Theorem 2), we
                                                                             establish an exact barycentric cubic endpoint equivalence on Ω3 and derive a closed-form cycle-edge
                                                                                                                                      (bP −bQ )2
                                                                             necessity barrier per(B) ≥ 41 + maxP ̸=Q same parity 4(3+2b     R)
                                                                                                                                                 , eliminating analytically per(B) < 1/4,
                                                                             the derangement barycenter D3 , and the 3-zero face |Z| = 3 with max Bij < 1, paired with numerical
                                                                             evidence for an empty dual-positive quadrant on int(Ω3 ) toward Cheon–Wanless Conjecture 29′ . Third
                                                                             (Theorem 4), we prove analytically across all n ≥ 4 the two-level variational reduction (G′′′ > 0),
                                                                             the universal local curvature gap αn∗ < cloc           n
                                                                                                                            n = 2(n−1) , and the universal boundary slope bifurcation
                                                                             F3′ (0+ ) < 0 versus Fn′ (0+ ) > 0 for all n ≥ 4 (paired with dense grid checks over n = 4..50 on two-level
                                                                                                                                                                                (n)
                                                                             and padded strata). Fourth (Theorem 5), we prove that uniform-minor criticality makes C2 a strict-
                                                                             slack first-order KKT stationary point of rn across Ωn for every n ≥ 3, and prove unconditionally for
                                                                             all n ≥ 3 strict global positivity along the entire zero-slack 1D support edge (1 − a)In + aPn (with
                                                                             exact SOS quartics at n = 4, 5). All core algebraic theorems (22 universal lemmas) and 16 exact
                                                                             rational certificates are machine-checked in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero
                                                                             sorry, zero Classical.choice), paired with an AST-pure zero-float Python suite (57 checks) at
                                                                             https://github.com/lluiseriksson/birkhoff-permanental-star-barriers.


                                                                       1    Introduction and Problem Architecture
                                                                       A doubly stochastic matrix B ∈ Ωn is called a permanental star (B ∈ starSet(n)) if the permanent is
                                                                       convex along every line segment in Ωn starting at B:
                                                                                                        
                                                                                      per (1 − t)B + tA ≤ (1 − t) per(B) + t per(A)    ∀A ∈ Ωn , ∀t ∈ [0, 1].         (1)
                                                                       Wang (1979) originally conjectured that only permutation matrices belong to starSet(n) for n ≥ 3;
                                                                       Karuppan Chetty and Maria Arulraj (1998) refuted Wang’s conjecture via J2 ⊕ [1] ∈ starSet(3) while
                                                                       conjecturing direct-sum closure and block necessity, and Cheon and Wanless (2005, Conjecture 29′ )
                                                                       conjectured that B ∈ starSet(n) iff B is permutation-equivalent        to a direct sum of an identity block
                                                                                                                         xi 1−xi
                                                                                                                                 
                                                                       and 2 × 2 doubly stochastic blocks S(xi ) = 1−xi xi . Recent Lean 4.35.0 formalizations [1] disproved
                                                                       direct-sum sufficiency at x = 19/20 (excess 1/200000), classified the transposition edge S(x) ⊕ [1] via
                                                                       x ∈ {0, 1} ∪ [1/16, 15/16], and left the necessity direction of Conjecture 29′ completely open.
                                                                           Parallel to star geometry, quantitative stability of van der Waerden’s theorem [2] studies the global
                                                                       infimum c∗n = inf A∈Ωn \{Jn } rn (A) where rn (A) := (per(A)/dn − 1)/∥A − Jn ∥2F and dn = per(Jn ) = n!/nn .
                                                                       Three open problems remained from [2]: (i) explaining and verifying the KKT criticality of the 2-regular
                                                                               (n)
                                                                       cycle C2 = 12 (In + Pn ) (r4 = 1/3, r5 = 241/576); (ii) proving global positivity of the linear-quadratic
                                                                       Bethe bound Ψn (p) ≥ g(n)(1 + αn∗ ∥p − un ∥22 ) for all n ≥ 4 after its failure at n = 3; and (iii) connecting
                                                                       non-local Birkhoff stability to chord convexity from Jn .

                                                                                                                                   1


Methodology and Verification Separation. We enforce strict evidentiary boundaries: universal
algebraic identities and rational certificates in Sections 2–5 are formally proved in standalone Init-
only Lean 4.36.0 (BirkhoffStarBarriers.lean: 22 universal theorems; BirkhoffStarCerts.lean:
16 decide certificates C01–C16) audited with #print axioms (zero sorryAx, zero Choice axioms),
matched by exact fractions.Fraction verification (AST-audited zero floats or division operators, 57
passing pytest checks; full code and certificates archived at https://github.com/lluiseriksson/
birkhoff-permanental-star-barriers). Analytic arguments (Lagrange multipliers, log / exp series)
and numerical searches on int(Ω3 ), ∆n−1 , and Ω4 are explicitly labeled as analytic or numerical rather
than kernel-formalized claims.

                                                                        (n)
2     Universal Barycenter Non-Starness via C2
                                                                         (n)
Let Pn denote the cyclic shift matrix (Pn )i,i+1 mod n = 1, and set C2         = 12 (In + Pn ) ∈ Ωn .

Theorem 1 (Universal Uniform-Minor Criticality and Non-Starness of Jn ). For every n ≥ 3:

    1. Uniform-Minor Lemma: Every (n−1)×(n−1) subpermanent of In +Pn equals 1. Consequently,
            (n)                                     (n)                               (n)
       per(C2 ) = 2−(n−1) and every entry of ∇ per(C2 ) equals 2−(n−1) , i.e., ∇ per(C2 ) = 2−(n−1) 11T .
                                                                           (n)
    2. Chord Derivative Vanishing: Along Mn (t) = (1 − t)Jn + tC2 , writing fn (t) = per(Mn (t)) and
                                   (n)
       ℓn (t) = (1 − t)dn + t per(C2 ),

                                        (n)             (n)                           n!
                       fn′ (1) = n per(C2 ) − ⟨∇ per(C2 ), Jn ⟩ = 0 < 2−(n−1) −          = ℓ′n (1).          (2)
                                                                                      nn
       Hence there exists tc (n) ∈ (0, 1) such that fn (t) > ℓn (t) for all t ∈ (tc (n), 1); thus Jn ∈
                                                                                                     / starSet(n)
       for every n ≥ 3.
                                                                         1
    3. Exact n = 3 Excess: For n = 3 and all t ∈ R, f3 (t)−ℓ3 (t) = 36     t(1−t)(2t−1), so tc (3) = 1/2, the
                       √                                           √
       true peak excess 3/648 ≈ 0.0026726 occurs at t = 1/2 + 3/6, and the rational witness t = 4/5
       gives 1/375. For n = 4, f4 (1/2) − ℓ4 (1/2) < 0 < f4 (2/3) − ℓ4 (2/3) with tc (4) ≈ 0.562.

Proof Sketch. In the bipartite 2n-cycle G(In + Pn ), each left vertex r has out-neighbors {r, r + 1 mod
n}. Deleting row i and column j produces a bipartite graph with two degree-1 endpoints: walking
backward from j − 1 to i + 1 forces σ(r) = r, and walking forward from j to i − 1 forces σ(r) = r + 1,
                                                                  (n)
yielding a unique perfect matching of weight 1. Thus ∇ per(C2 ) is constant 2−(n−1) 11T . By Lemma
                                                                                              (n)
uniform grad diff zero (Lean), any constant gradient has zero inner product against C2 − Jn , so
Euler’s homogeneous relation gives fn′ (1) = 0. Since 6 · 22 = 24 < 27 and (n/(n + 1))n strictly decreases
from (2/3)2 = 4/9 < 1/2 for all n ≥ 2, induction gives n!/nn < 2−(n−1) for all n ≥ 3 (C01–C05).


3     Exact Cubic Star-Cone Criterion and Ω3 Rigidity
On Ω3 , f (t) = per((1 − t)B + tA) = c0 + c1 t + c2 t2 + c3 t3 is cubic in t.

Theorem 2 (Barycentric Secant Equivalence and Cycle-Edge Barrier).
                                                              P
  1. Exact Endpoint Criterion: Let u(B; A) := c2 + c3 = i,j Bij per((A − B)(i|j)) + per(A − B)
     and v(B; A) := c2 + 2c3 = 2 per(A) + per(B) − ⟨∇ per(A), B⟩. Then for all t ∈ [0, 1],
                                                                                              
           (1 − t) per(B) + t per(A) − per((1 − t)B + tA) = t(1 − t) (1 − t)u(B; A) + t v(B; A) , (3)

       formalized over Z as cubic secant barycentric cleared. Hence B ∈ starSet(3) iff u(B; A) ≥ 0
       and v(B; A) ≥ 0 for every A ∈ Ω3 .


                                                        2


(n)
Figure 1: Theorem 1: (a) Normalized barycenter chord excess (per((1 − t)Jn + tC2 ) − ℓn (t))/dn crossing
zero at tc (n) and remaining positive up to t = 1; (b) Crossing thresholds tc (n) and peak amplitudes for
n = 3, . . . , 6 (exact rational certificates C01–C05).


    2. Closed-Form Cycle-Edge Star Barrier: Testing v(B; (1 − a)P + aQ) ≥ 0 across any two
       distinct permutations P ̸= Q of equal parity in S3 (with third permutation R of that coset and
       bP = ⟨B, P ⟩) yields by exact square completion (cycle edge lower bound)

                                    1                   (bP − bQ )2
                         per(B) ≥     +     max                         ∀B ∈ starSet(3).                 (4)
                                    4 P ̸=Q same parity 4(3 + 2bR )
                                          R third perm

      In particular, per(B) ≥ 1/4 is necessary for every B ∈ starSet(3). This eliminates J3 via
              (3)
      v(J3 ; C2 ) = −1/36, D3 via v(D3 ; cyc(5/8)) = −3/32, and all of the 3-zero face |Z| = 3 with
      max Bij < 1 (certificates C06–C08).

Remark 3 (Numerical Search on int(Ω3 ) and Remaining Boundary Strata). Any strictly positive B ∈
int(Ω3 ) with B ∈ starSet(3) must satisfy both positive semidefiniteness λmin (D2 per(B)|T Ω3 ) ≥ 0 (since
u(B; B + εV ) = 12 ε2 D2 per(B)[V, V ] + O(ε3 ) along feasible ±εV ) and the cycle-edge barrier (4). Multi-
start Nelder–Mead optimization on Ω3 finds
                                                                
                   max min λmin D2 per(B)|T Ω3 , cyc min(B) ≈ −3.285 × 10−3 < 0,
                                                   
                  B∈Ω3

providing numerical evidence (not a full analytic proof; strata with |Z| ∈ {1, 2} also remain open) that
no non-block stars lie in int(Ω3 ) (Figure 2(b)). On ∂Ω3 , any matrix with max Bij = 1 is permutation-
equivalent to S(x) ⊕ [1], whose sharp star window is x ∈ {0, 1} ∪ [1/16, 15/16] (Figure 2(a), C09).


4     Exact n ≥ 4 Bethe Bifurcation Architecture
Let Ψn (p) = ni=1 (1 − pi )1−pi on the simplex ∆n−1 , un = (1/n, . . . , 1/n), g(n) = ((n − 1)/n)n−1 , and
               Q
αn∗ = n(n − 1)(g(n − 1)/g(n) − 1). Open Problem 6.2 of [2] asked why Ψ3 (p) ≥ g(3)(1 + α3∗ ∥p − u3 ∥22 )
fails slightly while holding numerically for n ≥ 4.

Theorem 4 (Variational Reduction, Universal Curvature Gap, and All-n ≥ 4 Slope Flip).

                                   Reduction: Minimizing ni=1 G(pi ) (G(x) = (1 − x) ln(1 − x)) at fixed
                                                              P
  1. P
     Two-Level Variational
                          pi = S yields the stationarity condition e−1−λ−2µpi = 1 − pi on positive entries.
                        P 2
         pi = 1 and
     Since x 7→ e     −1−λ−2µx − (1 − x) is strictly convex, it has at most two roots in (0, 1), and positive
     skewness G (x) = (1 − x)−2 > 0 concentrates constrained minimizers onto two positive levels
                    ′′′

     (ta , ub , 0n−a−b ).


                                                         3


Figure 2: Theorem 2: (a) Transposition-edge window x ∈ [1/16, 15/16] against cycleEdge(1/25) showing
the exact +1/200000 violation at x = 19/20 (C09); (b) Scatter of 350 interior Ω3 samples showing the
empty dual-positive quadrant {λmin (D2 per(B)|T Ω3 ) ≥ 0} ∩ {cyc min(B) ≥ 0}.

    2. Universal Local Curvature Gap (αn∗ < cloc         for all n ≥ 4): Using the exact identity g(n −
                             −2
                                n−2            −1
                                                    n
       1)/g(n) = 1 − (n − 1)        1 + (n − 1)     and the alternating binomial upper bound (1 − x)m ≤
                m 2
       1−mx+ 2 x , clearing denominators by 2(n−1)5 gives the exact numerator m3 −2(m−1)m2 +(m−
       1)(m−2)m+(m−1)(m−2) = 2−m for m = n−1. By Lean theorem alpha star lt cloc all ge4,
       2 − m < 0 for every m ≥ 3, proving unconditionally that αn∗ < 2(n−1)
                                                                         n
                                                                             = cloc
                                                                                n for all n ≥ 4 (whereas
       α3∗ = cloc
              3 = 3/4, C11), guaranteeing strict local positivity near un .

    3. Universal Boundary Slope Bifurcation (Fn′ (0+ ) > 0 for ALL n ≥ 4): Along p(t) =
           1−t
       (t, n−1           1−t
               , . . . , n−1 ), setting Fn (t) = Ψn (p(t))/g(n) − 1 − αn∗ n−1
                                                                           n
                                                                              (t − 1/n)2 , we have Fn (0) = Fn (1/n) =
         ′
       Fn (1/n) = 0 and
                                                  g(n − 1) h         g(n)           n − 1i
                                      Fn′ (0+ ) =           2n 1 −               − ln         .                    (5)
                                                    g(n)            g(n − 1)          n−2
       At n = 3, 2/3 < ln 2 forces F3′ (0+ ) < 0 (dip −1.046 × 10−3 near t = 0.084). Conversely,
       Fn′ (0+ ) > 0 holds unconditionally for every n ≥ 4: for n ∈ {4, 5, 6, 7} by exact rational cer-
       tification (13/32 > ln(3/2) at n = 4, C10), and for all n ≥ 8 via the termwise log identity
                 g(n)
                      =− ∞          1             −m − n−m paired with 1 − eu ≥ −u − 1 u2 (|u| ≤       1
                          P                                  
       u := ln g(n−1)       m=1 m(m+1) (n − 1)                                            2         n(n−1) )
                       3
       and ln n−1             1           1
                      P
                n−2 ≤  k=1 k(n−1)k + 4(n−1)3 (n−2) , whose cleared difference numerator in m = n − 8 equals
       2m4 + 44m3 + 327m2 + 862m + 300 > 0 (bethe slope ge8 pos in Lean).
Scope Note. Theorem 4 proves the variational reduction, local stability gap (∀n ≥ 4), and boundary slope
flip (∀n ≥ 4) rigorously; global positivity across intermediate t ∈ (0, 1) and general two-level boundary
strata (ta , ub , 0n−a−b ) is verified numerically on fine grids for n ∈ {4, . . . , 50} (Figure 3(a)), leaving a
closed analytic proof over intermediate (0, 1) and arbitrary padded faces as a clean follow-up.

                                                          (n)
5     Universal KKT Criticality of C2                           and All-n Support-Edge SOS
To address Open Problem 6.1 of [2] (c∗4 = 1/3, c∗5 = 241/576), let Fn,c (A) := per(A)/dn − 1 − c∥A − Jn ∥2F .
Theorem 5 (Universal KKT Criticality and All-n ≥ 3 Support-Edge Positivity).
                                                                                                (n)
    1. Strict-Slack First-Order KKT Stationarity (n ≥ 3): Because ∇ per(C2 ) = 2−(n−1) 11T
                             (n)       (n)
       (Theorem 1), ⟨∇ per(C2 ), A − C2 ⟩ = 0 for every A ∈ Ωn . Hence
                                                                   
                              (n)       (n)
                                                        X
                    ⟨∇Fn,c (C2 ), A − C2 ⟩ = c n −               Aij ≥ 0 ∀A ∈ Ωn ,      (6)
                                                                         (n)
                                                              (i,j)∈supp(C2 )

       proved universally in Lean (kkt support slack nonneg). Equality holds only on the 1D support
                              (n)
       face supp(A) ⊆ supp(C2 ) (2 of the 24 vertices of Ω4 , 2 of 120 of Ω5 ; C14–C15).

                                                          4


Matrix / Witness      Dim. n   Exact rn (A)   Decimal                 Role / Status
            (3)
           C2 = 12 (I3 + P3 )      3          1/4        0.250000   Global min c∗3 = 1/4; KKT zero slack = 2
            (4)
           C2 = 21 (I4 + P4 )      4          1/3        0.333333    KKT + 1D face min; best Ω4 num. 1/3
                                                                               (4)
           A1,1 (single zero)      4         13/27       0.481481      Above C2 , below cloc
                                                                                           4 = 2/3 (C12)
           D4 = 31 (4J4 − I4 )     4          5/9        0.555556   Symmetric derangement barycenter (C12)
           J2 ⊕ J2                 4          5/3        1.666667    Decomposable upper benchmark (C12)
             (5)
           C2 = 21 (I5 + P5 )      5        241/576      0.418403   KKT + 1D face min (118/120 slack, C15)
             (6)
           C2 = 21 (I6 + P6 )      6         41/80       0.512500       Local KKT min beaten by A6 [2]

       Table 1: Exact rational stability constants rn (A) and KKT structure certified in C12–C16.


                                                                       1−t
Figure 3: (a) Open Problem 6.2 bifurcation along the 2-level curve (t, n−1 , . . . ): negative dip at n = 3
versus strict global positivity for n ≥ 4 (C10–C11); (b) Exact SOS quartic F4 ((1 − a)I4 + aP4 ) on the
                           (4)
zero-slack KKT face of C2 (C13).


    2. Universal All-n ≥ 3 Global Positivity on the Zero-Slack Support Face: Parameterizing
       the zero-slack face conv(In , Pn ) by A(a) = (1 − a)In + aPn (a ∈ [0, 1], s = (2a − 1)2 ∈ [0, 1])
                    (n)                                                               n j
                            2
                              (2−(n−1) /dn − 1), expanding per(A(a)) = 2−(n−1) j≥0 2j
                                                                               P       
       at c = rn (C2 ) = n−2                                                             s and ∥A(a) −
                                                 ⌊n/2⌋
       Jn ∥2F = n−2     n
                                     (A(a)) = j=1 cn,j sj ≥ 0 with every cn,j > 0 unconditionally for all
                                              P
                 2 + 2 s yields Fn,c
                                 n −(n−1)
                                  
       n ≥ 3: for j ≥ 2, cn,j = 2j 2        /dn > 0, while for j = 1,

                      n     h                     2−(n−1)   i     n     h          2−(n−1)   i
          cn,1 =              (n − 1)(n − 2) − 2           +2 =            n(n − 3)         +2 >0              (7)
                   2(n − 2)                          dn         2(n − 2)              dn
       by Lean (support edge linear coeff nonneg); for n = 4, 5 (f4/f5 support edge nonneg, C13),

                3F4,1/3 (A(a)) = s(4s + 22) ≥ 0,          1152F5,241/576 (A(a)) = 5s(1875s + 3509) ≥ 0,        (8)
                   (n)
       proving C2 is the unique global minimizer along its zero-slack support face for all n ≥ 3 (while
       global optimality over all Ω4 and Ω5 beyond first-order KKT + 1D support face remains numerically
       supported).


6     Conclusions and Formal Artifact Summary
                         (n)
By showing that C2 = 12 (In + Pn ) possesses identically uniform (n − 1) × (n − 1) minors, we si-
multaneously prove why the Birkhoff barycenter Jn fails permanental-star convexity for every n ≥ 3,
                                                                                          (n)
construct an explicit cycle-edge obstruction on Ω3 toward Conjecture 29′ , and prove why C2 is both
a strict-slack KKT stationary point of quantitative van der Waerden stability and the unique global
minimizer on its zero-slack 1D support face for all n ≥ 3. Combined with our all-n ≥ 4 Bethe local-
gap and boundary-slope proofs, these results resolve key structural barriers connecting [1] and [2].
All 38 Lean 4.36.0 declarations (22 universal, 16 certificates) compile under -DwarningAsError=true

                                                           5


with zero axioms beyond [propext, Quot.sound], alongside 57 passing pytest checks at https:
//github.com/lluiseriksson/birkhoff-permanental-star-barriers.


References
[1] L. Palomar Contributor (truth-mines/permanental-stars), Permanental Stars: Direct-Sum
    Disproof, Transposition-Edge Classification, and Permutation Isolation, Palomar Registry
    PALOMAR-2026-12-08-000032, 2026.

[2] L. Eriksson, Centennial Quantitative Stability of van der Waerden’s Permanent Theorem, Sharp
    Gurvits-Bethe Simplex Inequalities, Multi-Column Gibbs Couplings, and the n = 6 Birkhoff Phase
    Transition, ARR-2026-2P6RNK4XVV815S4M, 2026.

[3] G.-S. Cheon and I. M. Wanless, An update on Minc’s survey of open problems involving
    permanents, Linear Algebra Appl. 403 (2005), 314–342.

[4] L. Gurvits, Van der Waerden/Schrijver-Valiant like conjectures and stable (aka hyperbolic)
    homogeneous polynomials, European J. Combin. 29 (2008), 1835–1842.


                                                  6
