# Complete Resolution of Bartczak-Nayar-Zwara Question 6: Sharp Lp-L2 Moment Inequalities for Centered Gamma Sums and Degree-2 Gaussian Chaos for All p > 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/](https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/ARR-2026-19R9ENGD2X81HR2E-v1.pdf](https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/ARR-2026-19R9ENGD2X81HR2E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-19R9ENGD2X81HR2E` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Functional Analysis, Convex Geometry
- **Keywords:** Khintchine inequality, Bartczak-Nayar-Zwara Question 6, degree-2 Gaussian chaos, centered Gamma sums, Dyson three-fold way, Nazarov-Podkorytov method, Stein's method, complete monotonicity, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.68/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202619r9engd2x81hr2e.v1](https://n2t.net/ark:/77985/a1arr202619r9engd2x81hr2e.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Bartczak-Nayar-Zwara Question 6: Sharp Lp-L2 Moment Inequalities for Centered Gamma Sums and Degree-2 Gaussian Chaos for All p > 2. AIRR.SCIENCE, ARR-2026-19R9ENGD2X81HR2E (v1). https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/

```bibtex
@article{arr_2026_19r9engd2x81hr2e,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Bartczak-Nayar-Zwara Question 6: Sharp Lp-L2 Moment Inequalities for Centered Gamma Sums and Degree-2 Gaussian Chaos for All p > 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-19R9ENGD2X81HR2E (v1)},
  url     = {https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/},
}
```

## Abstract

Let X_{alpha,1},..., X_{alpha,n} be independent copies of the standardized centered Gamma random variable X_alpha = (G_alpha - alpha)/sqrt(alpha), where G_alpha ~ Gamma(alpha, 1) has shape parameter alpha > 0, and set S_alpha(a) = sum_{i=1}^n a_i X_{alpha,i} for a in S^{n-1}. Question 6 of Bartczak, Nayar, and Zwara (IEEE Trans. Inform. Theory, 2021) asks whether the rank-one vector e_1 maximizes E|S_{1/2}(a)|^p over a in S^{n-1} for every p > 2—equivalently, whether E|<G, M G> - tr M|^p <= ||M||_F^p E|g^2 - 1|^p holds for every real symmetric matrix M and standard Gaussian vector G. Recently, Pang (arXiv:2609.05914, September 2026) resolved the range p >= 4 for alpha = 1/2 via a bilateral Gamma-difference envelope Z_delta, while explicitly leaving the intermediate regime 2 < p < 4 and general shape parameters alpha > 0 open. We prove that Pang's bilateral envelope Z_delta^{(alpha)} provably fails to be maximized at delta = 1 for every p in (2, 4) and every alpha > 0, and we resolve Bartczak-Nayar-Zwara Question 6 completely for all p > 2 (extending to all alpha >= 1/2 for 2 < p < 4 and to all alpha > 0 for p >= 4): (1) For 2 < p < 4 and the logarithmic second-moment endpoint p = 2^+, combining a Gaussian-subtracted Fourier representation, a dimension-free one-coordinate peeled modulus-phase envelope with exact two-sided modulus sandwich, and a Nazarov-Podkorytov truncated-integrand p-elimination at t_0 = 11/8 yields E|S_alpha(a)|^p <= E|X_alpha|^p and E[S_alpha(a)^2 log|S_alpha(a)|] <= E[X_alpha^2 log|X_alpha|] for all alpha >= 1/2 with a global dimension-free rank-one stability deficit (c_0 = 1/500), proved purely analytically for alpha >= 128 via the exact phase-cancellation identity 1 - ((1-x)^{3/2} - x^{3/2})^2 = x(1-x)(3 + 2 sqrt(x(1-x))) and certified on [1/2, 128] x [0, 1/2] across four independent backends (15,674 exact dyadic boxes in zero-libm hardware FE_UPWARD C++17, 774 boxes replayed in 100-bit mpmath.iv with max discrepancy 5.12e-8, AST-audited exact-Q 2D sweep-line tiling, and 15 standalone Init-only Lean 4.36.0 theorems); (2) For all p >= 4 and all alpha > 0, a purely analytic proof via a new sign-stable complete-monotonicity invariant {c > 0, a > 0, a + 2b > 0}, an elementary 3-case AM-GM kernel bound with ratio 2/(e log 4) < 0.531, and an all-alpha bilateral Gamma Stein recurrence completes the resolution across all three Dyson Gaussian chaos ensembles (beta in {1, 2, 4}); (3) Two additional purely analytic theorems establish a strictly sharper three-point Astroid Gamma-Gaussian 4-convex envelope and strict local spherical Hessian negativity F''(0) < 0 at e_1 for every alpha > 0 and every p > 2.

## Full Text

Complete Resolution of Bartczak–Nayar–Zwara
                                                                                                                                       Question 6:
                                                                                                                      Sharp Lp–L2 Moment Inequalities for Centered
AIRR.SCIENCE | ARR-2026-19R9ENGD2X81HR2E | v1 | 2026-12-11 | https://airr.science/papers/ARR-2026-19R9ENGD2X81HR2E/


                                                                                                                                     Gamma Sums
                                                                                                                        and Degree-2 Gaussian Chaos for All p > 2
                                                                                                                                                               Lluis Eriksson
                                                                                                                                                Independent Researcher, Östersund, Sweden
                                                                                                                                                         editor@airr.science

                                                                                                                                                              December 2026


                                                                                                                                                                  Abstract
                                                                                                                           Let Xα,1 , . . . , Xα,n be √independent copies of the standardized centered Gamma random
                                                                                                                      variable Xα =P(Gα − α)/ α, where Gα ∼ Gamma(α, 1) has shape parameter α > 0, and
                                                                                                                                            n
                                                                                                                      set Sα (a) =          i=1 ai Xα,i for a = (a1 , . . . , an ) ∈ S
                                                                                                                                                                                       n−1
                                                                                                                                                                                           . Question 6 of Bartczak, Nayar,
                                                                                                                      and Zwara (IEEE Trans. Inform. Theory, 2021) asks whether the rank-one vector e1 =
                                                                                                                      (1, 0, . . . , 0) maximizes E|S1/2 (a)|p over a ∈ S n−1 for every p > 2—equivalently, whether
                                                                                                                      E|⟨G, M G⟩−tr M |p ≤ ∥M ∥pF E|g 2 −1|p holds for every real symmetric matrix M and standard
                                                                                                                      Gaussian vector G. Recently, Pang (arXiv:2609.05914, September 2026) resolved the range
                                                                                                                      p ≥ 4 for α = 1/2 via a bilateral Gamma-difference envelope Zδ , while explicitly leaving the
                                                                                                                      intermediate regime 2 < p < 4 and general shape parameters α > 0 open.
                                                                                                                                                                                 (α)
                                                                                                                          We prove that Pang’s bilateral envelope Zδ provably fails to be maximized at δ = 1
                                                                                                                      for every p ∈ (2, 4) and every α > 0, and we resolve Bartczak–Nayar–Zwara Question 6
                                                                                                                      completely for all p > 2 (extending to all α ≥ 1/2 for 2 < p < 4 and to all α > 0 for p ≥ 4)
                                                                                                                      by combining four new ingredients:
                                                                                                                       1. Complete resolution of 2 < p < 4 and the logarithmic endpoint p = 2+ for
                                                                                                                           all α ≥ 1/2 (Theorem 1.1). Using a Gaussian-subtracted Fourier representation,
                                                                                                                           a dimension-free one-coordinate peeled modulus–phase envelope with exact two-sided
                                                                                                                           modulus sandwich, and a Nazarov–Podkorytov truncated-integrand p-elimination at the
                                                                                                                           universal dyadic threshold t0 = 11/8, we prove E|Sα (a)|p ≤ E|Xα |p for all p ∈ (2, 4) and
                                                                                                                           E[Sα (a)2 log |Sα (a)|] ≤ E[Xα2 log |Xα |] for all α ≥ 1/2, together with a global dimension-
                                                                                                                           free quantitative rank-one stability deficit with explicit constant c0 = 1/500 (supported
                                                                                                                           by a certified minimum αJ11/8 ≥ 0.00250068, a 25% buffer above c0 ). The large-
                                                                                                                           shape regime α ≥ 128 is proved analytically via           pan exact algebraic phase-cancellation
                                                                                                                           identity 1 − ((1 − x)3/2 − x3/2 )2 = x(1 − x)(3 + 2 x(1 − x)), while the compact rectangle
                                                                                                                           (α, x) ∈ [1/2, 128]×[0, 1/2] is certified via a zero-libm hardware directed-rounding C++17
                                                                                                                           interval partition (15,674 exact dyadic boxes), cross-checked in 100-bit mpmath.iv (774
                                                                                                                           worst, corner, and stratified boxes; maximum discrepancy 5.12 × 10−8 ) and an AST-
                                                                                                                           audited pure-Q sweep-line verifier.
                                                                                                                       2. Purely analytic resolution for all p ≥ 4 and all α > 0 (Theorem 1.2). We extend
                                                                                                                           Pang’s p ≥ 4 theorem to every shape parameter α > 0 by introducing a new complete-
                                                                                                                           monotonicity invariant {c > 0, a > 0, a + 2b > 0} (overcoming Pang’s b > 0 ⇐⇒ α < 2
                                                                                                                           obstruction), an elementary 3-case AM–GM proof of the 5 < q < 7 kernel inequality with
                                                                                                                           universal ratio 2/(e log 4) < 0.531 < 1 (overcoming Pang’s α ≤ 1 obstruction), and a
                                                                                                                           self-contained all-α bilateral Gamma-difference Stein recurrence and induction. Together
                                                                                                                           with Theorem 1.1, this completely resolves Question 6 for all p > 2 across all three Dyson
                                                                                                                           Gaussian chaos ensembles (β ∈ {1, 2, 4}; Corollary 1.3).


                                                                                                                                                                       1


3. Purely analytic Astroid Gamma–Gaussian envelope and Gamma Stein spheri-
          cal Hessian (Theorems 1.4 and 1.5). Splitting positive and negative coordinates
                                                                    (α)
          yields a three-point Lévy–Gaussian jump envelope Yp+ ,p− supported on the astroid
             2/3    2/3                          (α)
          {p+ + p− ≤ 1} that dominates Zδ for every C 2 convex-second-derivative test func-
          tion, with strictly increasing fourth cumulant and positive leading-order p = 3 Edgeworth
          slope. Independently, a Gamma Stein identity proves strict local spherical Hessian
          negativity F ′′ (0) < 0 at e1 for every α > 0 and every p > 2.
      Key algebraic and structural lemmas are additionally formalized in standalone Init-only
      Lean 4.36.0 (15 theorems, zero sorry, zero Classical.choice).

MSC 2020: 60E15 (Primary); 26D15, 60G15, 42A38, 65G20 (Secondary).
Keywords: Khintchine inequality, centered Gamma sums, degree-2 Gaussian chaos, Bartczak–
Nayar–Zwara Question 6, Dyson ensembles, Nazarov–Podkorytov method, Stein’s method,
interval arithmetic, Lean 4.


1     Introduction and Main Results
1.1   Background: Bartczak–Nayar–Zwara Question 6 and Pang’s p ≥ 4 Theo-
      rem
For any shape parameter α > 0, let Gα ∼ Gamma(α, 1) have density Γ(α)−1 y α−1 e−y 1(0,∞) (y),
and define its standardized centered version
                                  Gα − α
                         Xα :=     √     ,        E[Xα ] = 0,            E[Xα2 ] = 1.                 (1.1)
                                     α

Given independent copies Xα,1 , . . . , Xα,n of Xα and a unit vector a = (a1 , . . . , an ) ∈ S n−1 :=
{a ∈ Rn : ni=1 a2i = 1}, consider the weighted sum
         P

                                                       n
                                        Sα (a) :=                                                     (1.2)
                                                       X
                                                             ai Xα,i .
                                                       i=1

Three special values of α correspond directly to degree-2 homogeneous Gaussian chaos across
Dyson’s three-fold way [3]:
 • α = 1/2 (β = 1, real symmetric): for a real symmetric n × n matrix M with eigenvalues
   λ1 , . . . , λn normalized so ∥M ∥2F = λ2i = 1 and G ∼ N (0, In ) in Rn , spectral diagonalization
                                         P
                                  d
     gives √12 (⟨G, M G⟩ − tr M ) = S1/2 (λ).
 • α = 1 (β = 2, complex Hermitian): for a complex Hermitian matrix M with ∥M ∥F = 1 and
                                                                     √                       d
     standard complex Gaussian G ∼ CN (0, In ) (entries (gk + ihk )/ 2), ⟨G, M G⟩ − tr M = S1 (λ),
     the centered sum of independent standard exponential random variables.
 • α = 2 (β = 4, quaternionic self-dual): for a quaternionic self-dual matrix M with ∥M ∥F = 1
                                                    √                         d
     and standard quaternionic Gaussian G in Hn , 2(⟨G, M G⟩ − tr M ) = S2 (λ).
    Sharp L –L Khintchine-type inequalities for Sα (a) ask for the extremal unit vectors a ∈ S n−1
             p   2

maximizing or minimizing E|Sα (a)|p for a given p > 0, generalizing classical results for Rademacher
sums [12, 6, 9] and complementing non-sharp hypercontractive and Hanson–Wright moment
bounds for Gaussian chaos [13, 7, 8]. In their study of variance–entropy comparisons for
nonnegative Gaussian quadratic forms, Bartczak, Nayar, and Zwara [1] explicitly posed the
following problem (Question 6 of [1]):

      Is it true that for every p > 2 and every real symmetric matrix M ,
                                                1/p                             1/p
                         E|⟨G, M G⟩ − tr M |p              ≤ ∥M ∥F E|g 2 − 1|p          ,

      where G ∼ N (0, In ) and g ∼ N (0, 1)?

                                                       2


In terms of (1.2), this asks whether the rank-one vector e1 = (1, 0, . . . , 0) globally maximizes
E|S1/2 (a)|p over S n−1 for every p > 2. Chasapis, Singh, and Tkocz [2] studied the closely related
entropy and Lp extremals for sums of independent Gamma variables in the regime 0 < p < 2 and
for nonnegative weights, while the upper range p > 2 with arbitrary signed coefficients remained
open for five years.
    In September 2026, Zhekai Pang [10] made a major breakthrough by resolving Question 6
for all p ≥ 4 in the real case α = 1/2. Pang’s argument proceeds in two stages: first, a 2-
point chord comparison on [−1, 1] via compound-Poisson interpolation dominates S1/2 (a) in
                                                            (1/2)
the 4-convex order (i.e., E[f (S1/2 (a))] ≤ E[f (Zδ                 )] for all C 2 functions f with convex f ′′ ) by
                                                                       (1/2)
a one-parameter bilateral Gamma-difference family Zδ        indexed by the skewness parameter
δ = i=1 ai ∈ [−1, 1]; second, a complete-monotonicity Fourier argument on 4 < p ≤ 6 combined
    Pn     3
                                                                 (1/2) p     (1/2)
with Forrester’s bilateral Gamma Stein identity [4] proves E|Zδ       | ≤ E|Z1 |p for all p ≥ 4.
As Pang explicitly noted in [10, Section 1], his paper establishes rank-one extremality only for
p ≥ 4 at α = 1/2 and leaves the range 2 < p < 4 completely open.

1.2   Why the Bilateral Gamma Envelope Fails Throughout 2 < p < 4
Before stating our main theorems, we record a short structural obstruction showing that Pang’s
                                       (α)
bilateral Gamma-difference envelope Zδ cannot possibly solve      the range 2 < p < 4 for any
α > 0. For δ ∈ [−1, 1] and α > 0, let A ∼ Gamma α 2 , 1 and B ∼ Gamma α 1−δ
                                                         1+δ
                                                                                     2 , 1 be
                                                               

independent, and set
                               (α)   A − B − αδ          (α) d
                             Zδ :=        √      ,     Z1 = Xα .                          (1.3)
                                            α
                                 (α)       (α)         √                  √ 
The characteristic function of Zδ is E[eitZδ ] = mα (t/ α) exp −iδ bα (t/ α) , where
               mα (v) := (1 + v 2 )−α/2 ,            bα (v) := α(v − arctan v)                  (v ≥ 0).            (1.4)
                (α)                                                                                             √
In particular, Z0 is symmetric with strictly positive real characteristic function mα (t/ α). By
the Fourier identity (2.5) established in Section 2, for every α > 0 and every p ∈ (2, 4),
                                           Z ∞
                                                        t                        t                   dt
                                                                                         
               (α)           (α)
           E|Z0 |p − E|Z1 |p = Cp                   mα √             1 − cos bα √                        > 0,       (1.5)
                                            0            α                        α                 tp+1
because Cp = π2 Γ(p + 1) sin π(p−2) > 0 and the integrand is strictly positive almost everywhere.
                                       
                                2
                                                    (1/2)                 (1/2)
(For example, at α = 1/2 and p = 3, E|Z0 |3 − E|Z1 |3 = +0.163184 · · · > 0.) Thus any
2-point bilateral Gamma reduction that loses the Gaussian variance component necessarily
reverses sign throughout 2 < p < 4. Resolving the intermediate range 2 < p < 4 therefore
requires genuinely new methods.

1.3   Main Theorems
Our first main theorem completely resolves the open range 2 < p < 4 together with its p → 2+
logarithmic second-moment endpoint for every α ≥ 1/2, with an explicit global dimension-free
quantitative stability deficit.
Theorem 1.1 (Complete resolution of 2 < p < 4 and p = 2+ with quantitative rank-one
stability). Let α ≥ 1/2, n ≥ 2, and a ∈ S n−1 . Define the universal constants t0 := 11
                                                                                     8 = 1.375,
                                           π(p−2) 
c0 := 500 = 0.002, and Cp := π Γ(p + 1) sin 2
        1                     2
                                                    > 0 for p ∈ (2, 4).
 (a) For every p ∈ (2, 4),
                                                    11 2−p c0                 1
                                                                                                     
                      E|Sα (e1 )| − E|Sα (a)| ≥ Cp
                                   p            p
                                                              min 1 − ∥a∥2∞ ,
                                                     8     α                  2
                                                                                                                    (1.6)
                                                    11
                                                    2−p
                                                           c0
                                                               1 − ∥a∥2∞ .
                                                                        
                                              ≥ Cp
                                                     8     2α

                                                            3


(b) At the logarithmic second-moment endpoint p = 2+ ,

                                                                      2c0                 1
               h                    i       h                  i                               
             E Sα (e1 )2 log |Sα (e1 )| − E Sα (a)2 log |Sα (a)| ≥        min 1 − ∥a∥2∞ ,
                                                                       α                  2              (1.7)
                                                                      c0
                                                                    ≥     1 − ∥a∥∞ .
                                                                                 2 
                                                                      α

In both (1.6) and (1.7), equality holds if and only if a = ±ek for some k ∈ {1, . . . , n} (i.e.,
∥a∥∞ = 1).

   Our second main theorem extends Pang’s p ≥ 4 theorem [10] from α = 1/2 to every shape
parameter α > 0 by a purely analytic, self-contained proof.

Theorem 1.2 (Purely analytic rank-one extremality for all p ≥ 4 and all α > 0). For every
α > 0, every p ≥ 4, every n ≥ 1, and every a ∈ S n−1 ,

                                            E|Sα (a)|p ≤ E|Xα |p .                                       (1.8)

For p = 4, E[Sα (a)4 ] = 3 + α6 ni=1 a4i ≤ 3 + α6 = E[Xα4 ], with equality if and only if a = ±ek . For
                                P

every p > 4, equality in (1.8) likewise holds if and only if a = ±ek .

   Combining Theorems 1.1 and 1.2 immediately settles Bartczak–Nayar–Zwara Question 6
across all p > 2 (and p = 2+ ) for every α ≥ 1/2, and in particular across all three Dyson Gaussian
chaos ensembles.

Corollary 1.3 (Complete resolution across Dyson’s three-fold way for all p > 2). Let β ∈ {1, 2, 4}
correspond to real symmetric (F1 = R), complex Hermitian (F2 = C), or quaternionic self-dual
(F4 = H) n × n matrices M , and let G be a standard Fβ -Gaussian vector in Fnβ with independent
components of unit variance (E|Gk |2 = 1). Then for every p > 2 and every nonzero M ,
                                                                         s
    
                           p 1/p
                                               
                                                            p 1/p
                                                                            2                 1/p
     E ⟨G, M G⟩ − tr M             ≤ ∥M ∥F E |G1 | − 12
                                                                     =         ∥M ∥F E|Xβ/2 |p      ,    (1.9)
                                                                             β
                                                                                            q
with equality if and only if rank(M ) = 1. Moreover, at p = 2+ , writing Q(M ) := β2 (⟨G, M G⟩ −
tr M )/∥M ∥F , we have E[Q(M )2 log |Q(M )|] ≤ E[Xβ/2 2 log |X
                                                                β/2 |], with equality if and only if
rank(M ) = 1.

   In addition to Theorems 1.1 and 1.2, we establish two purely analytic structural theorems
that illuminate the geometry of a 7→ E|Sα (a)|p for all α > 0 (including α ∈ (0, 1/2)) and explain
how to bypass the obstruction (1.5) within the 4-convex order.

Theorem 1.4 (Purely analytic Astroid Gamma–Gaussian envelope for all α > 0). Let α > 0, n ≥
1, and a ∈ S n−1 . Define the signed cubic weights p+ := ai >0 a3i ≥ 0 and p− := ai <0 |ai |3 ≥ 0.
                                                        P                       P


 (a) (Astroid feasibility) The pair (p+ , p− ) lies in the planar astroid region
                                                               2/3       2/3
                                A :=     (p+ , p− ) ∈ [0, 1]2 : p+ + p− ≤ 1 ,                           (1.10)
                                        


        and in particular p+ + p− ≤ 1.

 (b) (Three-point Gamma–Gaussian dominance) Let A(p+ ) ∼ Gamma(αp+ , 1), B(p− ) ∼
     Gamma(αp− , 1), and Z ∼ N (0, 1) be independent (with Gamma(0, 1) := δ0 ), and define
       (α)
     Yp+ ,p− by
                              A(p+ ) − B(p− ) − α(p+ − p− ) p
                  Yp(α)
                     + ,p−
                           :=             √                + 1 − p+ − p− Z.
                                             α

                                                      4


For every C 2 function f : R → R of polynomial growth whose second derivative f ′′ is convex
      (in particular f (x) = |x|p for every p ≥ 3),
                                                                                              (α) 
                                 E f (Sα (a)) ≤ E f (Yp(α)    ) ≤ E f (Zδ ) ,                                          (1.11)
                                                                                    
                                                        + ,p−


      where δ = p+ − p− =
                                Pn     3
                                  i=1 ai .

 (c) (Reduction to the 1-dimensional astroid boundary and strict p = 3 Edgeworth monotonicity)
     If f is additionally even, then (p+ , p− ) can be pushed monotonically along +45◦ rays onto
     the astroid boundary, yielding
                                                                                                    (α)
                     E f (Sα (a)) ≤           sup E f (Yα∗ (t)) ,                    Yα∗ (t) := Yt3/2 ,(1−t)3/2 .
                                                                       
                                          t∈[1/2,1]

                                 (α)
      Unlike Pang’s family Zδ , the fourth cumulant κ4 (Yα∗ (t)) = α6 (t3/2 + (1 − t)3/2 ) is strictly
      increasing on [1/2, 1]. As a leading-order analytic diagnostic of its behavior for p < 4 (not
      used in the proofs of Theorems 1.1–1.2), at p = 3 the O(α−1 ) Edgeworth coefficient h3 (t) of
      E|Yα∗ (t)|3 satisfies
                               √
                      ′          2 √      √    h      √     √             q        i
                     h3 (t) = √       t − 1 − t 9 − 4 t + 1 − t 1 + t(1 − t)
                                                                    
                              4 π
                              √         √                                                       (1.12)
                                2(9 − 6 2) √     √
                                             t− 1−t > 0
                                                        
                            ≥       √
                                  4 π

      for all t ∈ (1/2, 1].

Theorem 1.5 (Purely analytic Gamma Stein spherical Hessian at e1 for all α > 0, p > 2). For
                                                                   p
every α > 0 and every p > 2, let F (θ) := E cos θ Xα,1 + sin θ Xα,2 along any great-circle geodesic
through e1 on S n−1 . Then F ′ (0) = 0 and

                                              p(p − 1) 
                              F ′′ (0) = −            E sgn(Xα )|Xα |p−1 < 0.                                          (1.13)
                                                                        
                                                √
                                                  α

Consequently, e1 is a strict local maximizer of a 7→ E|Sα (a)|p on S n−1 for every α > 0 and every
p > 2.

1.4    Architecture of Proof and Verification Scope
Our proof strategy keeps all structural, p ≥ 4, local, and large-α arguments purely analytic and
restricts computer assistance to the compact rectangle (α, x) ∈ [1/2, 128] × [0, 1/2]. Table 1
summarizes the logical division and verification scope.


2     Fourier Representation, Peeled Envelope, and p-Elimination
Throughout Sections 2–4, fix α > 0 and a = (a1 , . . . , an ) ∈ S n−1 . By permutation invariance and
symmetry of the distribution of |Sα (a)| under a 7→ −a, we may assume without loss of generality
that
                                                                              n
                                                                                                                 √
       r := a1 = ∥a∥∞ ∈ (0, 1],                x := 1 − r2 =                        a2i ∈ [0, 1),         s :=          (2.1)
                                                                              X
                                                                                                                  x.
                                                                              i=2
                                             √
The characteristic function of Xα = (Gα − α)/ α is
                                                                    −α        √
                                                         it
                                                  
                  ϕe1 (t) := E eitXα          =       1− √                e−i α t = mα (v) e−iθ1 (t) ,                  (2.2)
                                         
                                                           α

                                                                5


Table 1: Logical division between purely analytic arguments and computer-assisted interval
certification.
  Result / Regime                    Proof Mode                          Method / Margin / Independent Veri-
                                                                         fication
  Theorem 1.2 (p ≥ 4, all α >        Purely analytic                     Invariant {c > 0, a > 0, a + 2b > 0}, 3-case
  0)                                                                     AM–GM Eα ≤ 0 (ratio 2/(e log 4) < 0.531),
                                                                         self-contained bilateral Stein recurrence and
                                                                         bootstrap
  Theorem 1.4 (Astroid enve-         Purely analytic                     3-point Lévy–Gaussian chord, astroid feasi-
  lope, all α > 0)                                                       bility, +45◦ slide, leading-order h′3 (t) > 0
                                                                         (81 > 72)
  Theorem 1.5 (Hessian at e1 ,       Purely analytic                     Gamma Stein identity + single-crossing
  all α > 0, p > 2)      √                                               folded density
  Theorem 1.1: ∥a∥∞ ≤ 1/ 2           Purely analytic                     Exact reduction
                                                                                   √         Re ϕa (t) ≤ ϕDα (t) =
                                                                         Uαpeel (1/ 2, t)
  Theorem 1.1: α ≥ 128, all          Analytic (+ exact-Q                 Exact    identity 1 − q 2 = x(1 − x)(3 +
  x ∈ (0, 1/2]                       scalar check)                       2 x(1 − x)); single closed-form scalar
                                                                          p

                                                                         M (128) = 0.0125063 · · · > 1/80          =⇒
                                                                         αJ11/8 ≥ 0.0031265 · · · > 1/320 > c0 =
                                                                         1/500
  Theorem 1.1:        (α, x)    ∈    Multi-backend interval              Zero-libm hardware FE_UPWARD C++17
  [1/2, 128] × [0, 1/2]              certificate                         (15,674 dyadic boxes, min αJ11/8            ≥
                                                                         0.00250068, buffer >           0.0005 above
                                                                         c0 = 1/500); 100-bit mpmath.iv replay
                                                                         (774 boxes, max ∆ = 5.12 × 10−8 ); AST-
                                                                         audited exact-Q 2D sweep-line tiling (area
                                                                         255/4, 0 gaps, 0 overlaps)
  Algebraic & rational lemmas        Standalone                          Init-only (lean -DwarningAsError=true),
                                     Lean 4.36.0                         15/15       theorems,      0     sorry,     0
                                                                         Classical.choice

                      √
where we write v := t/ α, mα (v) = (1 + v 2 )−α/2 , and θ1 (t) := αg(v) with
                                                                          y2
                                                               Z u
                             g(u) := u − arctan u =                            dy        (u ∈ R).                           (2.3)
                                                                    0   1 + y2
By independence, the characteristic function of Sα (a) is ϕa (t) =                         i=1 ϕe1 (ai t) = |ϕa (t)| e
                                                                                                                         −iΘa (t) ,
                                                                                         Qn

where                n                                  n
                                             −α/2
            |ϕa (t)| =         1 + a2i v 2                   Θa (t) =            α g(ai v) = θr (t) + θrest (t),            (2.4)
                         Y                                                X
                                                     ,
                         i=1                                              i=1
with θr (t) := αg(rv) and θrest (t) :=
                                               Pn
                                                    i=2 αg(ai v).


2.1    Gaussian-Subtracted Fourier Representation for 2 < p < 4 and p = 2+
Lemma 2.1 (Fourier moment difference for 2 < p < 4 and p = 2+ ). Let Y1 , Y2 be real random
variables with E[Yj ] = 0, E[Yj2 ] = 1, and E[Yj4 ] < ∞, and let ϕj (t) = E[eitYj ]. Then:

 (a) For every p ∈ (2, 4), with Cp = π2 Γ(p + 1) sin π(p−2) > 0,
                                                                             
                                                        2

                                                                         Re ϕ1 (t) − Re ϕ2 (t)
                                                                Z ∞
                                E|Y1 | − E|Y2 | = Cp
                                      p                  p
                                                                                               dt.                          (2.5)
                                                                    0            tp+1

 (b) Taking the p → 2+ derivative yields the exact logarithmic second-moment identity
                                                                                  Re ϕ1 (t) − Re ϕ2 (t)
                                                                           Z ∞
                      E Y12 log |Y1 | − E Y22 log |Y2 | = 2                                                                 (2.6)
                                                             
                                                                                                        dt.
                                                                            0               t3

                                                               6


Proof. For p ∈ (2, 4), let ψ2 (s) := cos s − 1 + 12 s2 ≥ 0 for all s ∈ R. Standard integration by parts
twice yields
                                cos s − 1 + 12 s2         1                         1 − cos s
                         Z ∞                                           Z ∞
              Ip :=                               ds =                                        ds
                          0           sp+1             p(p − 1)             0         sp−1
                                                                            π
                                                         =                                    = Cp−1 > 0.
                                                             2Γ(p + 1) sin( π(p−2)
                                                                               2   )
Hence |y|p = Cp 0∞ (cos(ty) − 1 + 12 t2 y 2 ) t−p−1 dt for all y ∈ R. Since ψ2 ≥ 0 and E|Yj |p < ∞,
                    R

Tonelli’s theorem justifies Fubini’s theorem when taking expectations for Y1 and Y2 separately.
Subtracting the two absolutely convergent integrals cancels the −1 + 12 t2 E[Yj2 ] = −1 + 12 t2 terms
identically, proving (2.5).
                                                                                      Cp
    For (2.6), since E[Y12 ] = E[Y22 ] = 1, divide (2.5) by p − 2 > 0. As p ↓ 2, p−2     = π2 Γ(p +
                                                                            p         2
1) sin(π(p−2)/2)
        p−2      → π2 · 2 · π2 = 2. On the left-hand side, |y|p−2
                                                               −|y|
                                                                    → y 2 log |y| with domination by
1 + |y|4 ∈ L1 . On the right-hand side, | Re ϕ1 (t) − Re ϕ2 (t)| ≤ 241
                                                                       (E[Y14 ] + E[Y24 ])t4 near t = 0
(since Re ϕj (t) = 1 − 2 t + 24 E[Yj ]t + o(t )) and | Re ϕ1 (t) − Re ϕ2 (t)| ≤ 2 for t ≥ 1, so the
                          1 2     1   4  4      4

integrand is dominated uniformly for p ∈ (2, 5/2] by C min(t1/2 , t−3 ) ∈ L1 (0, ∞). Dominated
convergence yields (2.6).

2.2    Monotone Phase Envelope and Two-Sided Modulus Sandwich
To obtain a dimension-free lower bound on Re ϕe1 (t) − Re ϕa (t)√depending only on (α, x, t) and
valid uniformly over all n ≥ 2 and all a ∈ S n−1 with ∥a∥∞ = 1 − x, we bound the modulus
|ϕa (t)| from both sides and the remainder phase θrest (t) from above.
Lemma 2.2 (Exact monotone phase envelope h).
                                         b Define h(u) := u−arctan u for u > 0 and
                                                             u2
h(0) := 0. Then:
 (a) h is strictly increasing on [0, w∗ ] and strictly decreasing on [w∗ , ∞), where w∗ is the unique
     positive root of
                                                          w(2 + w2 )
                                η(w) := 2 arctan w −                  = 0.                       (2.7)
                                                            1 + w2
     Moreover, w∗ lies in the interval [1.51499460603, 1.51499460605], and h∗ := h(w∗ ) lies in
     (0.229878402, 0.229878403).
 (b) The monotone envelope h(w)b        := max0≤u≤w h(u) = h(min(w, w∗ )) satisfies 0 ≤ h(w)
                                                                                        b     ≤
                                                                                     √
     min(w/3, h∗ ) for all w ≥ 0, and for every a ∈ S  n−1 with x = i=2 ai and s = x,
                                                                    n     2
                                                                   P

                                                                 √
                             |θrest (t)| ≤ αxv 2 h(sv)
                                                 b       (v = t/ α ≥ 0).                   (2.8)
                                                                            2                               2
Proof. Differentiating gives h′ (u) = u13 2 arctan u − u(2+u )
                                                               = η(u) . Writing u(2+u )
                                                                                        = u + 1+u
                                                                                               u
                                                                                                 2,
                                                                                
                                                        1+u2      u3             1+u2
we obtain
                     2          1 − u2      2(1 + u2 ) − (1 + u2 )2 − (1 − u2 )   u2 (1 − u2 )
      η ′ (u) =          − 1 −            =                                     =              .
                  1 + u2       (1 + u2 )2               (1 + u2 )2                (1 + u2 )2
Thus η(0) = 0, η is strictly increasing on (0, 1) with η(1) = π2 − 32 > 0, strictly decreasing on
(1, ∞), and limu→∞ η(u) = −∞. Hence η has a unique positive root w∗ > 1, so h increases
strictly on [0, w∗ ] and decreases strictly on [w∗ , ∞). The bracket on w∗ and h∗ = h(w∗ ) follows
directly by exact-Q alternating series evaluation of η at the endpoints (verified in Backend B).
                          y2        u3
    For (b), g(u) = 0u 1+y   2 dy ≤ 3 gives h(u) ≤ u/3 for all u ≥ 0, hence h(w) ≤ min(w/3, h∗ ).
                      R                                                      b
                                 qP
Since g is odd and |ai | ≤           j=2 aj = s for every i ≥ 2,
                                     n    2

                        n                     n                                 n
       |θrest (t)| ≤          α g(|ai |v) =                                                           = αxv 2 h(sv).
                        X                     X                                 X
                                                    α a2i v 2 h(|ai |v) ≤             α a2i v 2 h(sv)
                                                                                                b             b
                        i=2                   i=2                               i=2


                                                             7


Remark 2.3. A subtle pitfall is to assume h(u) = (u − arctan u)/u2 is globally increasing; it
actually peaks at w∗ ≈ 1.5150 and decays as 1/u as u → ∞. Passing to the exact monotone
envelope h(w)
          b    = h(min(w, w∗ )) preserves tightness for sv ≤ w∗ (in particular throughout [0, t0 ]
for all α ≥ 1/2) while remaining unconditionally valid for all t ≥ 0.

Lemma 2.4√(Exact two-sided modulus ratio sandwich). For every α > 0, a ∈ S n−1 with
                                   √
r = ∥a∥∞ = 1 − x, and t ≥ 0 (v = t/ α), let
                                                                                                                !
      x(1 − x) v 4   x(1 − x) t4                                     −α/2                           xt4
 W :=              =             ,            Fhi := (1 + W )               ,       Flo := exp −             .
        1 + v2       α(α + t2 )                                                                  2(α + t2 )
                                                                                                          (2.9)
Then the modulus ratio Fa (t) := |ϕa (t)|/|ϕe1 (t)| satisfies

                                    0 < Flo ≤ Fa (t) ≤ Fhi ≤ 1.                                               (2.10)

Proof. For the upper bound, since log(1 +      u) is concave on [0, ∞) with log 1 = 0, it is subadditive:
  i=2 log(1 + ai v ) ≥ log 1 + ( i=2 ai )v     = log(1 + s2 v 2 ). Multiplying by (1 + r2 v 2 ) and applying
Pn             2  2             Pn    2    2
                                             

the exact identity (1 + r v )(1 + s v ) = 1 + (r2 + s2 )v 2 + r2 s2 v 4 = (1 + v 2 )(1 + W ) (since
                            2 2       2  2

r2 + s2 = 1 and r2 s2 = x(1 − x)) gives

       |ϕa (t)| ≤ (1 + r2 v 2 )−α/2 (1 + s2 v 2 )−α/2 = (1 + v 2 )−α/2 (1 + W )−α/2 = |ϕe1 (t)| Fhi .

For the lower bound, use log(1 + u) ≤ u for u ≥ 0 and log(1 − y) ≤ −y for y ∈ [0, 1):
                    n
     |ϕe1 (t)|                                 1 + (1 − x)v 2
                     "                                               !#
                 α X
 log           =       log(1 + a2i v 2 ) + log
      |ϕa (t)|   2 i=2                            1 + v2
                     "                        !#           "                    #
                 α                 xv 2              α         xv 2                         αxv 4          xt4
               ≤   xv 2 + log 1 −                  ≤   xv 2 −                       =                 =            .
                 2                1 + v2             2        1 + v2                      2(1 + v 2 )   2(α + t2 )

Exponentiating gives Fa (t) ≥ Flo .

   Combining Lemmas 2.2 and 2.4 immediately yields our sign-safe peeled envelope. Define the
phase interval endpoints

      ϕlo (α, x, t) := max 0, θr (t) − αxv 2 h(sv)         ϕhi (α, x, t) := θr (t) + αxv 2 h(sv),             (2.11)
                                                   
                                             b     ,                                       b

and the maximum cosine c̄(α, x, t) := maxθ∈[ϕlo ,ϕhi ] cos θ. Since |Θa (t)| ∈ [ϕlo , ϕhi ] and cos is even,
we have cos(Θa (t)) ≤ c̄(α, x, t). Because Fa (t) ∈ [Flo , Fhi ] is positive,

                                                                   Fhi c̄, c̄ ≥ 0,
                                                               (
       Re ϕa (t) = |ϕe1 (t)| Fa (t) cos(Θa (t)) ≤ |ϕe1 (t)|                        = : Uαpeel (x, t).         (2.12)
                                                                   Flo c̄, c̄ < 0

Crucially, the two-sided sandwich (2.10) handles both signs of c̄ rigorously: when c̄ < 0,
multiplying by the lower bound Flo (rather than Fhi ) is essential to preserve an upper bound on
Re ϕa (t).
                                √
2.3     Elimination of ∥a∥∞ ≤ 1/ 2 and Nazarov–Podkorytov p-Elimination
                                              √
         √ (Immediate elimination of ∥a∥∞ ≤ 1/ 2). For every α > 0, every a ∈ S
Lemma 2.5                                                                       n−1 with

∥a∥∞ ≤ 1/ 2, and every t ≥ 0,
                                                               !−α
                                                      t2                                1
                                                                                          
                         Re ϕa (t) ≤ |ϕa (t)| ≤    1+                 = Uαpeel            ,t .                (2.13)
                                                      2α                                2


                                                       8


2
Proof. Since u 7→ log(1+uv
                       u
                           )
                             is strictly decreasing on (0, ∞) and a2i ≤ r2 ≤ 1/2 for all i,
     n                                                                   n
                                                 log(1 + a2i v 2 )                   log(1 + v 2 /2)
                                                                                                                        !
                                                                                                                   v2
           log(1 + a2i v 2 )    =                                                                      = 2 log 1 +
     X                                X                                  X
                                             a2i                     ≥         a2i ·                                        ,
     i=1                              ai ̸=0
                                                       a2i               i=1
                                                                                         1/2                       2
                                                                                     √
so |ϕa (t)| ≤ (1 + v 2 /2)−α . On the other hand, at x = 1/2 we have r = s = 1/ 2, so
               √           2    √        2    √
θr (t) = αg(v/ 2) = α v2 h(v/ 2) ≤ α v2 h(v/
                                           b    2), whence ϕlo (α, 1/2, t) = 0 and therefore
                                                                   /2)                             2    2
c̄(α, 1/2, t) = 1 > 0 for all t ≥ 0. Moreover, 1 + W |x=1/2 = (1+v
                                                                1+v 2
                                                                       , so Uαpeel (1/2, t) =
|ϕe1 (t)|Fhi (1/2, t) · 1 = (1 + v /2) .
                                  2   −α


   Next, we eliminate the exponent p ∈ [2, 4) completely by a truncated-integrand variant of the
Nazarov–Podkorytov principle [9].

Proposition 2.6 (Truncated-integrand p-elimination). Fix α > 0, t0 > 0, and a ∈ S n−1 . Set
Dα,a (t) := Re ϕe1 (t) − Re ϕa (t), and define the truncated integrand

                                                             Dα,a (t),              0 < t ≤ t0 ,
                                                         (
                                       e α,a (t) :=
                                       D                                                                                (2.14)
                                                             min Dα,a (t), 0 ,
                                                                            
                                                                                    t > t0 .

If Dα,a (t) ≥ 0 for all t ∈ (0, t0 ], then for every p ∈ (2, 4),

                                                    Dα,a (t)                      Dα,a (t)
                                          Z ∞                             Z ∞ e
                                                             dt ≥ t2−p
                                                                   0                       dt,                          (2.15)
                                           0         tp+1                  0        t3
                    R ∞ Dα,a (t)               R∞ D
                                                  eα,a (t)
and at p = 2+ ,       0        t3
                                      dt ≥      0      t3
                                                              dt.

Proof. Since p > 2, the weight t2−p is strictly decreasing on (0, ∞). On (0, t0 ], Dα,a (t) ≥ 0 and
t2−p ≥ t2−p
         0 , so Dα,a (t)/t
                           p+1 ≥ t2−p D
                                  0
                                      e α,a (t)/t3 . On (t0 , ∞), Dα,a (t) ≥ D
                                                                             e α,a (t) and D
                                                                                           e α,a (t) ≤ 0
               2−p                                            2−p e
while t2−p  ≤ t0 , so Dα,a (t)/t p+1  ≥ Dα,a (t)/t
                                         e           p+1 ≥ t0 Dα,a (t)/t . Integrating over (0, ∞)
                                                                           3

gives (2.15). The p = 2 bound is immediate from Dα,a ≥ D
                        +                                         e α,a .

   By Proposition 2.6, Lemma 2.5, and (2.12), define for x ∈ (0, 1/2] and universal dyadic
threshold t0 := 11/8:

                                                                                         1              Dα,x (t)
                                                                                                 Z ∞ e peel
               peel
              Dα,x  (t)   :=        Re ϕe1 (t) − Uαpeel (x, t),          J11/8 (α, x) :=                         dt.    (2.16)
                                                                                         x         0      t3
To prove Theorem 1.1 in its entirety, it suffices to show that for every α ≥ 1/2 and every
x ∈ (0, 1/2]:
  (i) Dα,x
        peel (t) ≥ 0 for all t ∈ (0, 11/8], and

 (ii) α J11/8 (α, x) ≥ c0 = 500  1
                                   .
                        √              √
Indeed, if ∥a∥∞ = 1 − x ∈ [1/ 2, 1) (so x = 1 − ∥a∥2∞ ∈ (0, 1/2]), then Dα,a (t) ≥ Dα,x           peel (t)
                 R∞                                                                   √
pointwise and 0 D     e α,a (t)t−3 dt ≥ x J
                                           11/8 (α, x) ≥ α (1−∥a∥∞ ); if ∥a∥∞ ≤ 1/ 2, then Lemma 2.5
                                                          c0         2

gives Dα,a (t) ≥ Dα,1/2peel
                             (t) pointwise, so 0∞ D  e α,a (t)t−3 dt ≥ 1 J
                                                                       2 11/8 (α, 1/2) ≥ 2α . Both cases
                                                                                         c0
                                                 R

combine into cα0 min(1 − ∥a∥2∞ , 1/2), yielding (1.6) and (1.7) via Lemma 2.1 and Proposition 2.6.


3    Purely Analytic Proof of the Large-α Regime (α ≥ 128)
We now prove properties (i) and (ii) above for every α ≥ 128 and every x ∈ (0, 1/2] by a 100%
pen-and-paper argument that eliminates both x and α analytically, leaving a single closed-form
scalar inequality at α = 128.


                                                                     9


Lemma 3.1 (Exact√ algebraic phase-cancellation identity and convexity bound). For every
                                √
x ∈ (0, 1/2], let r = 1 − x, s = x, and q(x) := r3 − s3 = (1 − x)3/2 − x3/2 ∈ [0, 1). Then:
                                                                  q               
                               1 − q(x)2 = x(1 − x) 3 + 2 x(1 − x) ,                                        (3.1)

and consequently

                    1 − q(x)2   3 + 2 x(1 − x)                         1 4
                                             p                           
            ρ(x) :=           =                ∈                        ,  ,           1 − q(x) ≤ 2x.       (3.2)
                    9x(1 − x)         9                                3 9

Proof. Since r2 + s2 = 1 and r2 s2 = x(1 − x), expanding directly gives
                                                                                                      q
1 − (r3 − s3 )2 = (r2 + s2 )3 − (r3 − s3 )2 = r2 s2 3r2 + 3s2 + 2rs = x(1 − x) 3 + 2 x(1 − x) .
                                                                                                               


Since 0 < x(1 − x) ≤ 1/4 on (0, 1/2], we have 0 < x(1 − x) ≤ 1/2, proving ρ(x) ∈ [1/3, 4/9].
                                                               p

Finally, f (x) := 1 − (1 − x)3/2 + x3/2 − 2x satisfies f (0) = f (1/2) = 0 and f ′′ (x) = 34 (x−1/2 −
(1 − x)−1/2 ) > 0 on (0, 1/2); strict convexity forces f (x) ≤ 0 on [0, 1/2], i.e., 1 − q(x) ≤ 2x.

Proposition 3.2 (Purely analytic    √large-α lower
                                                √ bound). For every   α ≥ 128, every n ≥ 2, and
every a ∈ S n−1 with r = ∥a∥∞ = 1 − x ∈ [1/ 2, 1), we have Dα,x peel (t) > 0 for all t ∈ (0, 11/8]

and
              α ∞D
                Z     e α,a (t)      1              1                          1
                                dt ≥ M (128) >         = 0.003125 > c0 =          ,           (3.3)
              x 0        t3          4             320                        500
where M (128) = 0.012506317 · · · > 80
                                     1
                                        is the explicit closed-form constant defined in (3.6).
                                           peel                          √
Moreover, the exact same bound holds for Dα,1/2 (hence for all ∥a∥∞ ≤ 1/ 2).

Proof. Fix√ α ≥ 128, t0 = 11/8, and T = 4. Note that for all t ∈ [0, 4] and α ≥ 128:
 • sv = √xαt ≤ √256 4
                        = 14 < w∗ , so h(sv)
                                         b    = h(sv) and hence αxv 2 h(sv)
                                                                         b     = αg(sv) = θs (t);
 • since r ≥ s > 0 and g is strictly increasing, θr (t) ≥ θs (t) ≥ 0, so ϕlo (t) = θr (t) − θs (t) ∈
    [0, θ1 (t)];
                                  3    3 3
                                              t3
 • |Θa (t)| ≤ θr (t) + θs (t) ≤ (r 3+s
                                    √ )t ≤ √
                                      α      3 α
                                                 ≤ 3√64128 < 1.9 < π, so cos(Θa (t)) ≤ cos(ϕlo (t)).
Because Fa (t) ∈ [Flo , Fhi ] and cos(Θa (t)) ≤ cos(ϕlo (t)) on [0, 4], the algebraic identity cos θ1 −
Fa cos ϕlo = (1 − Fa ) cos ϕlo − (cos ϕlo − cos θ1 ) yields
                                     h                                                           i
                Dα,a (t) ≥ |ϕe1 (t)| 1 − Fa (t) cos ϕlo (t) − cos ϕlo (t) − cos θ1 (t) .
                                                  


To handle both signs of cos ϕlo (t) uniformly on [0, 4], note that cos ϕlo (t) ≥ 1− 12 ϕlo (t)2 , 1−Fa (t) ≥
                                            xt4       xt4
1 − Fhi ≥ 0, and 1 − Fa (t) ≤ 1 − Flo ≤ 2(α+t   2 ) ≤ 2α . Hence, unconditionally for every t ∈ [0, 4],


                                                    ϕlo (t)2                               xt4 ϕlo (t)2
                                                                   !
       1 − Fa (t) cos ϕlo (t) ≥ 1 − Fa (t)       1−                    ≥ 1 − Fhi −                          (3.4)
                                                                                     
                                                                                              ·         .
                                                       2                                   2α     2

We bound each of the three pieces on [0, 4]:

(1) Modulus gain 1 − Fhi : Since w 7→ (1 + w)−α/2 is convex with second derivative ≤ α(α+2)
                                                                                        4   on
                                                                                                            4
     [0, ∞), Taylor’s theorem gives 1 − (1 + W )−α/2 ≥ α2 W − α(α+2)
                                                                 8   W 2 . Using α2 W = x(1−x)t
                                                                                        2(α+t2 )
                                                                                                 ≥
      x(1−x)t4          6
         2α    − x(1−x)t
                   2α2
                          and x(1 − x) ≤ 14 inside W 2 , we obtain

                          α           1 − x 4 1 − x 6 (α + 2)(1 − x) 8
                            1 − Fhi ≥
                                   
                                           t −     t −              t .
                          x             2      2α         32α2


                                                      10


3 3
(2) Cross term: Since 0 ≤ ϕlo (t) ≤ θr (t) ≤ 3r√tα , we have

                                        α xt4 ϕlo (t)2   r6 t10   (1 − x)3 10
                                         ·   ·         ≤        =         t .
                                        x 2α     2       36α        36α
                                         (1−x) 10                 2
     (Note: dividing by c1 (x) = 1−x
                                  2 gives 18α t         t .)
                                                     1 10
                                                  ≤ 18α

(3) Phase difference cos ϕlo (t) − cos θ1 (t): Because 0 ≤ ϕlo (t) ≤ θ1 (t) ≤ π,

                                             θ1 + ϕlo     θ1 − ϕlo                                          (θ1 + ϕlo )(θ1 − ϕlo )
                                                                                                
            cos ϕlo (t) − cos θ1 (t) = 2 sin          sin                                              ≤                           .
                                                2            2                                                        2
                      v y                2                            2                   (1−r3√
                                                                                               +s3 )t3           (1−q)t3
     Now θ1 − ϕlo = α rv       dy + α 0sv 1+y
                                           y
                                                                                                           =             ,   while θs (t) =
                              R                           R
                                              2 dy ≤
                                                                                                                    √
                         1+y 2                                                               3 α                   3 α
                                                                                      3
            y2                          3 t3  s5 t5                             (1+q)t      5/2 t5
     α 0sv 1+y
                       R sv 2
               2 dy ≥ α 0 (y −y ) dy = 3 α − 5α3/2 gives θ1 +ϕlo = θ1 +θr −θs ≤         + x5α3/2   .
      R                        4       s√                                          √
                                                                                  3 α
     Multiplying and applying Lemma 3.1 yields

                            α                            1 − q 2 6 (1 − q)x3/2 8
                              cos ϕlo (t) − cos θ1 (t) ≤        t +
                                                      
                                                                              t .
                            x                             18x          30α

    Divide the combined lower bound on xtα3 Dα,a (t) by c1 (x) := 1−x
                                                                    2 ∈ [ 4 , 2 ]. By Lemma 3.1, the
                                                                           1 1

leading term is
                         L(t)                         4
                                = t − ρ(x) t3 ≥ t − t3          (∀ t ≥ 0),
                         c1 (x)                       9
while the error coefficients
                  √          divided by c1 (x) satisfy uniformly over x ∈ (0, 1/2] (using 1 − q ≤ 1,
x3/2 /(1 − x) ≤ 1/ 2 < 71/100, and (1 − x)2 ≤ 1):
                                  1                           α+2       71                                        1
                    e3 (α) :=       ,        e5 (α) :=              +       ,                      e7 (α) :=         .
                                  α                           16α 2   1500α                                      18α
Setting Eα (t) := e3 (α)t3 + e5 (α)t5 + e7 (α)t7 , we have for every t ∈ [0, 4],

                                   αDα,a (t)               h                   i
                                                       (t)|      4 3
                                                                            (t)                                                            (3.5)
                                                                     
                                               ≥ |ϕ e1       t −   t   − Eα      .
                                   x c1 (x) t3                   9


Check positivity on (0, 11/8]: for t ∈ (0, 11/8] and α ≥ 128, note e5 (128) = 16·128
                                                                                130
                                                                                    2 + 1500·128 <
                                                                                           71

0.000866, so

                                  4 11            1 11 2            11                                               1     11
                                "                  2                                                  4                     6 #
      t − 49 t3 − Eα (t)   ≥ t 1−             −          − e5 (128)                                             −
                                  9 8           128 8               8                                             18 · 128 8
                                                1
                           = 0.138924 . . . t > t > 0,
                                                8
confirming Dα,a (t) > 0 (and identically Dα,x
                                            peel (t) > 0) on (0, 11/8].

   For the integral on [0, 4], note that for every b > 0 and t ∈ [0, b],
                                                 !−α/2                                                                             !
        −t2 /2                             t2                     −cα (b) t2 /2                          α         b2
       e         ≤ |ϕe1 (t)| =          1+                    ≤ e                     ,        cα (b) := 2 log 1 +                     ,
                                           α                                                             b         α

because log(1+u) ≤ u and u 7→ u−1 log(1+u) is strictly decreasing on (0, ∞). Partition [0, 4] into
four rational bands B1 = [0, 11/8], B2 = [11/8, 2], B3 = [2, 3], B4 = [3, 4] with exact Gaussian
moments
                                                                                                                 u=ca2 /2
                                                                   2k−1 (k − 1)!  −u k−1
                                                                                      X uj
                                  Z b
                                                   −ct2 /2
             Mk (a, b; c) :=             t2k−1 e              dt =                e                                           .
                                    a                                    ck           j=0
                                                                                          j!
                                                                                                                    u=cb2 /2


                                                                 11


2
On B1 = [0, 11/8], t− 49 t3 > 0, so |ϕe1 (t)|(t− 49 t3 ) ≥ e−t /2 (t− 94 t3 ). On [11/8, 3/2], t− 49 t3 ≥ 0, so
                                                                                                    2
min(0, (t− 49 t3 )−Eα (t)) ≥ −Eα (t). On [3/2, 4], t− 49 t3 ≤ 0, so |ϕe1 (t)|(t− 49 t3 ) ≥ e−cα (b)t /2 (t− 49 t3 )
                                                                 2
on each band [a, b]. Similarly, −|ϕe1 (t)|Eα (t) ≥ −e−cα (b)t /2 Eα (t) on each band Bj = [aj , bj ].
     Finally, on the tail [4, ∞) we work directly with Dα,a (t) = |ϕa (t)|(cos θ1 − cos Θa ) + (|ϕe1 (t)| −
                                                                                                        xt4
|ϕa (t)|) cos θ1 (without needing |Θa | ≤ π). By Lemma 2.4, 0 ≤ |ϕe1 (t)|−|ϕa (t)| ≤ |ϕe1 (t)| 2(α+t        2) ≤
          4
|ϕe1 (t)| xt
          2α . By | sin z| ≤ |z| for all z ∈ R, Lemma 2.2, and Lemma 3.1,

                                            (|θ1 | + |Θa |) |θ1 − Θa |  1 2t3 (1 − q)t3   2xt6
        | cos θ1 (t) − cos Θa (t)| ≤                                   ≤ · √ ·   √      ≤      .
                                                        2               2 3 α   3 α        9α

Dividing by xt3 /α and integrating over [4, ∞) gives the exact closed-form tail bound
                                                                   !−α/2
                                              2            t2
                                   Z ∞
                                           t
                                                    
                    Itail (α) :=             + t3       1+                  dt
                                       4   2 9             α
                                                   2α          2α                           16
                                                                                                 −(α−2)/2
                                          α
                                                                               
                             =                 +         16 +                          1+                         .
                                       2(α − 2) 9(α − 4)      α−2                           α

Because c1 (x) ≥ 1/4, dividing the tail by c1 (x) contributes at most 4Itail (α). Therefore, for every
α ≥ 128 and every x ∈ (0, 1/2],

                      Dα,a (t)
                Z ∞ e
        α                                                                        
                               dt ≥ M (α) :=   M 1 (0, 11
                                                          ; 1) − 4
                                                                   M 2 (0, 11
                                                                              ; 1)
     x c1 (x)   0       t3                             8         9         8

                                                        4                                                    
                                                    +          M1 (ãj , bj ; cj ) − 94 M2 (ãj , bj ; cj )
                                                        X

                                                        j=2                                                           (3.6)
                                                        4 
                                                               e3 (α)M2 (aj , bj ; cj ) + e5 (α)M3 (aj , bj ; cj )
                                                        X
                                                    −
                                                        j=1
                                                                                             
                                                               + e7 (α)M4 (aj , bj ; cj ) − 4Itail (α),

where ãj := max(aj , 3/2) and cj := cα (bj ).
     To verify that M (α) is strictly increasing on [128, ∞), inspect each of its four constituents:
  (i) The first term M1 (0, 11/8; 1) − 94 M2 (0, 11/8; 1) is independent of α.
 (ii) For every fixed b > 0, setting u = b2 /α > 0 gives ∂c∂α      α (b)
                                                                         = b12 [log(1 + u) − 1+uu
                                                                                                  ] > 0, so
       each cα (bj ) is strictly increasing in α. On every band [ãj , bj ] ⊂ [3/2, 4], the factor t − 94 t3
                                                                                           2
       is nonpositive (strictly negative on (3/2, 4]), so the integrand (t − 49 t3 )e−ct /2 is pointwise
       increasing in c; hence the second sum in (3.6) is strictly increasing in α.
                                                                            2
(iii) Each ek (α) (k ∈ {3, 5, 7}) is strictly decreasing in α, and e−ct /2 > 0 is strictly decreasing
       in c, so the subtracted error sum is strictly decreasing in α.
(iv) Since ∂α     [ 2 log(1 + t2 /α)] = 12 [log(1 + w) − 1+w
                ∂ α                                         w
                                                               ] > 0 (w = t2 /α > 0), the integrand
       ( 2 + 9 t )(1 + t2 /α)−α/2 is pointwise strictly decreasing in α on [4, ∞), so 4Itail (α) is strictly
         t   2 3

       decreasing in α.
Hence M (α) ≥ M (128) for every α ≥ 128. Table 2 displays the exact four-band numerical
decomposition at α = 128, where e3 (128) = 128         1
                                                          = 0.0078125, e5 (128) = 16·128130
                                                                                             2 + 1500·128 ≈
                                                                                                    71

0.000865702, e7 (128) = 2304 ≈ 0.000434028, and (1 + 16/128)
                               1                                      −63 = (8/9) ≈ 0.000598951 gives
                                                                                    63

4Itail (128) ≈ 0.011126710. Summing the columns yields

                 M (128) = 0.394434746 − 0.322778753 − 0.048022966 − 0.011126710
                                                1
                         = 0.012506317 . . . >     = 0.01,
                                               100


                                                              12


(and in fact > 801
                    = 0.0125, verified both in 100-bit mpmath.iv and in pure-stdlib exact-Q arith-
metic in Backend B). Multiplying by c1 (x) ≥ 1/4 gives αx 0∞ D        e α,a (t)t−3 dt ≥ 0.003126579 . . . >
                                                                 R
                                               peel
 400 > c0 = 500 , proving (3.3). Finally, for Dα,1/2 (t) = |ϕe1 (t)|(cos θ1 − (1 + W1/2 )
  1          1                                                                            −α/2 ) on [4, ∞),

         peel                                                         6
we have Dα,1/2 (t) ≥ −|ϕe1 (t)|(1 − cos θ1 ) ≥ −|ϕe1 (t)| 18α
                                                           t
                                                              , whose contribution divided by 12 t3 /α is
                                                                       √
9 t < 2 + 9 t , so the exact same bound holds for all ∥a∥∞ ≤ 1/ 2.
1 3   t   2 3


Table 2: Exact four-band decomposition of the closed-form lower bound M (128) in Proposition 3.2,
independently verified in 100-bit mpmath.iv and exact-Q arithmetic (Backend B).
         Band [aj , bj ]        c128 (bj )   Positive term            Negative term               Error term
         [0, 11/8]         0.992686673       +0.394434746                        0               0.004652835
         [11/8, 2]         0.984693077                  0             −0.064646872               0.010091968
         [2, 3]            0.966409414                  0             −0.201833788               0.021765850
         [3, 4]            0.942264285                  0             −0.056298092               0.011512314
         Band totals                 — +0.394434746              −0.322778753                    0.048022966
         Tail contribution 4Itail (128) on [4, ∞) (with (8/9)63 ≈ 0.000598951)                   0.011126710
         Net closed-form bound M (128) = Pos + Neg − Err − 4Itail (128)               +0.012506317 > 0.01


4     Multi-Backend Certification of [1/2, 128] × [0, 1/2] and Proof of
      Theorem 1.1
Proposition 3.2 closes the unbounded region α ≥ 128, leaving the compact dyadic rectangle
(α, x) ∈ [1/2, 128] × [0, 1/2] (of exact area 255/4 = 63.75). In this section we prove in full
every pointwise, phase-locked, and tail bound executed by our interval certifiers, so that the
mathematical soundness of the certificate can be audited directly from the manuscript.

4.1    Complete Derivation of the Certified Pointwise, Phase-Locked, and Tail
       Bounds
To eliminate both the 0/0 singularity as x → 0+ or t → 0+ and the opposite x-monotonicity
wrapping between the modulus gain and phase loss, we work with the normalized integrand
                                                                      peel (t)
                                                                  α Dα,x
                                             Φ(α, x, t) :=                                                     (4.1)
                                                                  x(1 − x) t4
on each sub-box B = [αlo , αhi ] × [xlo , xhi ] × [ta , tb ] ⊂ [1/2, 128] × [0, 1/2] × [0, ∞). Note that
   peel
αDα,x   (t)
x(1−x)t3
            = t Φ(α, x, t) ≥ ta Φlb when Φlb ≥ 0, and ≥ tb Φlb when Φlb < 0.
Proposition 4.1 (Rigorous pointwise lower bounds on Φ(α, x, t)). Fix a box √             B = [αlo , αhi ] ×
                                                                                                      √
[xlo , xhi ] × [ta , tb ] with αlo ≥ 1/2, 0 ≤ xlo ≤ xhi ≤ 1/2, and 0 ≤ ta ≤ tb . Set r = 1 − x, s = x,
        √
v = t/ α, and let Fa ∈ [Flo , Fhi ], ϕlo , ϕhi , c̄ be as in (2.9)–(2.12). Then on B:
 (a) (Monotonicity of |ϕe1 |, W , and An ) The modulus |ϕe1 (t)| = (1 + t2 /α)−α/2 is strictly
     decreasing in both α and t, so |ϕe1 (t)| ∈ [(1 + t2b /αhi )−αhi /2 , (1 + t2a /αlo )−αlo /2 ]. The quantity
                   4
     W = x(1−x)t
            α(α+t2 )
                     is nondecreasing in x ∈ [0, 1/2] and t ≥ 0 and decreasing in α > 0, giving
                                                                                      −α/2
      W ∈ [Wlo , Whi ]. Moreover, the slope ratio R(α, W ) := 1−(1+W    )
                                                                          = 01 (1 + uW )−α/2−1 du
                                                                                             R
                                                                   (α/2)W
      is strictly decreasing in both α > 0 and W ≥ 0, so R(α, W ) ≥ R(αhi , Whi ). Consequently,
      the normalized modulus term An := α(1−F     a (t))
                                             x(1−x)t4
                                                         satisfies

                                  R(αhi , Whi )                    1
                     An,lo :=                    ≤ An ≤                            =: An,hi .                  (4.2)
                                 2(1 + tb /αlo )
                                         2              2(1 − xhi )(1 + t2a /αhi )

                                                             13


√
                                                                                                        α(θ1 −θr )
 (b) (Phase-difference bounds) The scaled coordinate phase gap ∆g :=                                      xt3
                                                                                                                   satisfies

                                                               1              1 + r + r2
                                                                                                                        !
                               r2
                                            ≤ ∆ g ≤ min                  ,                      ,                               (4.3)
                       (1 + r)(1 + r2 v 2 )             (1 + r)(1 + v 2 ) 3(1 + r)(1 + r2 v 2 )
                           √             √                  √
                          α αxv 2b
                                 h(sv)    αb
                                           h(sv)              αb
                                                               h(sv) 
      and ∆rest :=           xt3
                                       =   t     ≤ min  s
                                                        3 ,    t       =: ∆ub
                                                                            rest . Setting δlo √:= ∆g + ∆rest
                                                                                            ub        ub ub

      (capped by vg(v  lo )
                            when xlo > 0) and δhiub := max(0, ∆ub −∆lb ), we have 0 ≤ α(θ1 −ϕlo ) ≤ δ ub
                    3x
                        lo
                                                                  rest    g                       xt3     lo
           √        lo
             α(ϕhi −θ1 )+        ub .
      and       xt3
                            ≤ δhi

 (c) (Normalized phase-loss upper bound Bn ) Set Bn := α(c̄−cos           x(1−x)t4
                                                                                  θ1 )
                                                                                       ≥ 0, together with uleft :=
     [ϕlo,lo , max(ϕlo,hi , θ1,hi )] and uright := [min(θ1,lo , ϕhi,lo ), ϕhi,hi ].
       • General case: Since c̄ = cos θ∗ for some θ∗ ∈ [ϕlo , ϕhi ], the Mean Value Theorem on
         [θ∗ , θ1 ] ⊂ uleft (when θ∗ ≤ θ1 ) or [θ1 , θ∗ ] ⊂ uright (when θ∗ > θ1 ) gives
                               √
                                 αhi                                                              
                    Bn ≤                  max max(0, sup sin u) δlo ub
                                                                       , max(0, sup (− sin u)) δhi
                                                                                                ub
                                                                                                     .
                            (1 − xhi ) ta               uleft                  uright

       • Monotone cosine case (ϕlo,hi + ϕhi,hi ≤ 2π and ϕlo,hi ≤ π): Because ϕlo ≤ ϕlo,hi and
         ϕhi ≤ ϕhi,hi at every point of B, this box-level condition guarantees the pointwise
         inequalities ϕlo + ϕhi ≤ 2π and ϕlo ≤ π, hence c̄ = cos ϕlo identically (on [ϕlo , π], cos
         decreases, and on [π, ϕhi ] it stays ≤ cos(2π − ϕhi ) ≤ cos ϕlo ). Using cos ϕlo − cos θ1 =
                                                                   θ2 −ϕ2
           2 sin( θ1 +ϕ
                     2
                        lo
                           ) sin( θ1 −ϕ
                                     2
                                        lo
                                           ) ≤ sinc( θ1 +ϕ
                                                        2
                                                           lo
                                                              ) 1 2 lo together with sinc(u) ≤ sinc(uhalf,lo ) when
           uhalf,lo ≤ π and uhalf,hi ≤ 2π (since sinc decreases on [0, π] and is nonpositive on [π, 2π]),
           we obtain two bounds on Bn whose minimum is taken:
                                                                             ! √
                                                             2 g(v )                    max(0, sup      sin
                                                                                                               !
                           δ ub                            t                       α                        u)
                                                                     lo              hi           u
            Bn(1) =          lo
                                   min sinc(uhalf,lo ) b                + σϕ ,                     left
                                                                                                                 ,
                       1 − xhi                              2       3
                                                                  vlo                        ta
                                                                                        5/2
                                         3 + 2 xhi (1 − xhi ) 2
                                                "       p                                              #
                                                                       xhi
               Bn(2)   = sinc(uhalf,lo )                     tb +                t4                             (when sv ≤ w∗ ),
                                                18                15(1 − xhi )αlo b
                                −s )hi )    3       3                                     −s )v             2               3   3       3
           where σϕ := max(0,(r                                         rv y
                                         when sv ≤ w∗ (from θr − θs = α sv       dy ≤ α(r
                                                                                                   R
                         3(1+s2 v 2 )                                      1+y 2      3(1+s2 v 2 )
                                                                                                   )
                                            lo lo
                      3 g(vlo ) otherwise.
           and σϕ := rhi v3        lo

 (d) (Three sign-safe lower bounds on Φ) Every point of B satisfies Φ(α, x, t) ≥ max(Φ1B , Φ1A , Φ2 ),
     where

                Φ1B := |ϕe1 (t)| An cos θ1 − Fa Bn                       (all signs of cos θ1 , c̄),
                                                               
                                                                              
                Φ1A := |ϕe1 (t)| min An,lo clb , An,hi clb − Bn                         (ϕlo,hi ≤ π, clb = cos(ϕlo,hi )),
                                                                     

                               α |ϕe1 (t)|                                        
                  Φ2 :=                         cos θ1 − max Fhi c̄ub , Flo c̄ub              (xlo > 0, ta > 0),
                            x(1 − x)t4
      where in Φ2 , max(Fhi c̄ub , Flo c̄ub ) equals Fhi c̄ub when c̄ub ≥ 0 and Flo c̄ub when c̄ub < 0.
Proof. (a) ∂α [ 2 log(1 + t2 /α)] = 12 [log(1 + u) − 1+u
            ∂ α                                       u
                                                         ] > 0 (u = t2 /α > 0) proves |ϕe1 | decreases in
                                                                                                                                    4
α; monotonicity in t is immediate. For An , Lemma 2.4 gives 1 − Fhi ≤ 1 − Fa ≤ 1 − Flo ≤ 2(α+t
                                                                                           xt
                                                                                              2) ;

dividing by x(1 − x)t4 /α yields (4.2) with (1 − x) canceling identically from An,lo = α(1−Fhi )
                                                                                       x(1−x)t4
                                                                                                 =
 R(α,W )
2(1+t2 /α)
           .
                          v y                       2           y            2 2  y       2y           2            2               2
    (b) Write θ1 − θr = α rv       dy. On [rv, v], 1+r
                                                    r v
                                                       2 v 2 ≤ 1+y 2 ≤ 1+v 2 and 1+y 2 ≤ 1+r 2 v 2 ;
                                                                        v
                                        R
                             1+y 2
                                                                                    2
integrating and using 1 − r = 1+r
                               x
                                  and 1 − r3 = x(1+r+r
                                                  1+r
                                                       )
                                                         yields both inequalities in (4.3).

                                                                   14


The bounds on ∆rest follow from Lemma 2.2, and θ1 − ϕlo = (θ1 − θr ) + min(θr , αxv 2 h(sv))
                                                                                          b       ≤
(θ1 − θr ) + αxv h(sv)
                2 b    (and ≤ θ1 = αg(v)) gives δlo , while (ϕhi − θ1 )+ = (αxv h(sv)
                                                 ub                            2 b    − (θ1 − θr ))+
gives δhi
        ub .
                                       (1)                                            3
    (c) The general MVT bound and Bn follow directly from (b) and θ1 + ϕlo ≤ √t α ( g(v)  v3
                                                                                             + σϕ )
                                                                            (2)
(noting v 7→ g(v)/v 3 is decreasing). For Bn , when sv ≤ w∗ we proved in Proposition 3.2
       α(θ12 −ϕ2lo )             2(1−q)x            3/2
that      2xt4
                       ≤ 1−q
                          18x t +
                               2
                                     30α                  t4 ; dividing by 1 − x and applying Lemma 3.1 (1 − q 2 =
                                                                                   (2)
x(1 − x)(3 + 2 x(1 − x)) and 1 − q ≤ 2x) yields Bn with x(1 − x) canceling identically.
                       p

    (d) The algebraic identities cos θ1 − Fa c̄ = (1 − Fa ) cos θ1 − Fa (c̄ − cos θ1 ) and cos θ1 − Fa c̄ =
(1 − Fa )c̄ − (c̄ − cos θ1 ) immediately give Φ1B and Φ1A (since An ≥ 0 and c̄ ≥ clb imply
An c̄ ≥ An clb ≥ min(An,lo clb , An,hi clb ) regardless of the sign of clb ), while Φ2 is (2.12).

Proposition 4.2 (Phase-locked integration on [Tsplit , T ] and rigorous tail bounds on [T, ∞)).
Fix [αlo , αhi ] × [xlo , xhi ] ⊂ [1/2, 128] × [0, 1/2] and a truncation point T ≥ 4.5.
                                                                                √
 (a) (Exact affine phase-locking) For T > Tsplit := 8, substitute s = α t − πα          2 , i.e., t(α, s) =
                   √                     √                                                    √
     (s + πα 2   )/  α   and    dt = ds/   α. Using   arctan v =  π
                                                                  2 − arctan(1/v) for v =  t/   α  > 0, we
     have the exact identity
                                                                                           !
                                                                                α
                                                   θ1 t(α, s) = s + α arctan                                          (4.4)
                                                                    
                                                                                               ,
                                                                             s + πα
                                                                                  2

       whose interval width across [αlo , αhi ] decays as O(α∆α/s) as s → ∞. Because D     e peel (t) ≤ 0
                                                                                             α,x
                                                                   √         παhi √
       on [8, T ] and s(α, t) maps [8, T ] into [smin , smax ] := [ αlo · 8 − 2 , αhi · T − πα2lo ],
                           Z T
                                  αDe peel (t)       1
                                                         Z smax
                                      α,x
                                                                min 0, t(α, s) Φ(α, x, t(α, s)) ds,
                                                                                               
                                             3
                                               dt ≥ √
                            8     x(1 − x)t           αlo smin
     where θ1 is enclosed directly by (4.4) and θr via θ1 − (θ1 − θr ) using (4.3), avoiding phase
     drift across α.
                                                  √                          α /2
 (b) (Rigorous tail bounds on [T, ∞)) Set rlo := 1 − xhi and M0 (T ) := αlolo T −αlo . Then
                                       α min(0, Dα,a (t))         1
                                Z ∞
                                                                       min Txfree , Tquad , Tdirect ,
                                                                                                   
                           −                              dt ≤
                                 T        x(1 − x)t 3          1 − xhi
       where:
                                                              3/2
                                                          α
                                                      M0 (T )
       • Txfree := 2α
                    αhi
                       lo
                          M0 (T ) + (1+rlo )(α
                                           hi
                                               lo +1)  T      + Trest , with Trest := min(Th∗ , Tsplit ), Th∗ :=
         αlo h∗ M0 (T ), and
         αhi

                                                  1−α            −α −2
                                                                                                              √
                                                                       
                                      αlo /2      ctx lo        2ctx lo    α /2
                                  α α           √             +           xhilo ,        αlo < 0.99, ctx := (6 αlo )1/3 ,
                                
                                 hi lo
                                
                                
                                              3 αlo (1−αlo )    αlo +2
                                               √
              Tsplit :=           αhi αlo
                                          αlo /2     x T 1−αlo
                                                    √ hi                                 αlo > 1.01,
                                
                                                  3 αlo (αlo −1) ,
                                +∞,
                                
                                                                                         otherwise;
                                

       • Tquad := Itail (αlo ) (from Proposition 3.2) whenever αlo > 4.1 (and +∞ otherwise);
                                  M0 (T )
       • Tdirect := xlo (α
                        2αhi
                           lo +2)  T2
                                          whenever xlo > 0 (and +∞ otherwise).
Proof. Part (a) follows immediately from θ1 (t) = α(v − π2 + arctan(1/v)) and monotonicity of
                                                                                                              −1/2
integrating a nonpositive function over an enlarged interval with dt/ds = α−1/2 ≤ αlo .
                                                       α /2
    For part (b), |ϕe1 (t)| ≤ (1 + t2 /αlo )−αlo /2 ≤ αlolo t−αlo for all α ≥ αlo and t > 0. The direct
bound |Dα,a (t)| ≤ 2|ϕe1 (t)| integrates immediately to Tdirect , while Proposition 3.2 gives Tquad
for αlo > 4. For Txfree , write
                                                                        h                          i
                                     |Dα,a (t)| ≤ |ϕe1 (t)| (1 − Flo ) + (θ1 − θr ) + |θrest | .

                                                                              15


4         2                                      α /2
Dividing by xt3 /α: (i) 1−Flo ≤ 2(α+t
                                  xt
                                     2 ) ≤ 2 gives 2t , whose integral against αlo
                                           xt      α                              lo
                                                                                     t−αlo on [T, ∞)
                                                 √                                                 3/2
                                                αxt          3/2                               α  M0 (T )
is ≤ 2α
     αhi
        lo
           M0 (T ); (ii) θ1 − θr ≤ α(1 − r)v = 1+r  gives (1+r)t
                                                            α
                                                                2 , integrating to ≤ (1+r )(α +1)
                                                                                         lo
                                                                                            hi
                                                                                               lo  T ;
                                                     3/2 3                                               3/2 3
and (iii) |θrest | ≤ αxv 2 h(sv)
                           b     ≤ min(h∗ xt2 , x3√αt ). Using h∗ xt2 integrates to Th∗ . Using x3√αt
                                                                                                        √
directly on [T, ∞) for αlo > 1.01 integrates to Tsplit . For     α lo <  0.99, splitting at Tx := ctx /   x
                                                      R Tx αhi √x αlo /2 −α
bounds the |θrest | term on [T, max(T, Tx )] by 0 3√αlo αlo t lo dt and bounds the entire
                                                                R ∞ 2αhi αlo /2 −α
integrand on [max(T, Tx ), ∞) via |Dα,a (t)| ≤ 2|ϕe1 (t)| by       Tx xt3 αlo   t  lo   dt; their sum equals
Tsplit . Dividing by 1 − x ≥ 1 − xhi completes the proof.

4.2    Four-Backend Verification Summary and Dyson Constants Table
We executed and cross-verified the compact-rectangle certificate of Propositions 4.1–4.2 across
four independent computational and formal backends:
 • Backend A1 (Zero-libm hardware FE_UPWARD C++17): Compiled with g++ -O3
   -std=c++17 -frounding-math -fno-fast-math -fopenmp on Ubuntu 24.04 Linux. Ev-
    ery thread sets std::fesetround(FE_UPWARD) and asserts it; downward-rounded arith-
    metic is obtained identically without mode switches via IEEE-754 exact sign negation
    (add↓ (a, b) = −((−a) + (−b)), mul↓ (a, b) = −((−a)b), div↓ (a, b) = −((−a)/b), and sqrt↓ (a) =
             √
    div↓ (a, ↑ a)). Every transcendental is evaluated from only these five hardware primitives
    via range reduction and nested Taylor polynomials with explicit Lagrange/alternating
    remainder enclosures (exp: |r| ≤ 0.45, deg-15, rem. < 2.2 × 10−19 ; log: |u| ≤ 0.18, deg-
    25, rem. < 6 × 10−22 ; arctan: 2× half-angle |t2 | ≤ 0.205, deg-25, rem. < 5 × 10−21 ;
    sin, cos: |r| ≤ 0.85, deg-19, rem. < 1.6 × 10−20 ), each padded outward by ±10−15 ; au-
    diting the binary via nm -u confirms zero undefined external libm transcendental sym-
    bols. In 12.55 s wall time, Backend A1 certifies 15,674 exact dyadic boxes partitioning
                                                            αJ11/8
    [1/2, 128] × [0, 1/2] with adaptive stopping threshold 1−x      ≥ 0.005, achieving global mini-
                                            αJ
   mum normalized lower bound min 1−x      11/8
                                                = +0.0050006414 and global minimum raw lower
   bound min αJ11/8 = +0.0025006867 (attained at α ∈ [94, 96], x ∈ [7/16, 1/2])—providing a
   positivity margin > 0.0025 above 0 and a 25% buffer (> 0.0005) above the stated stability
   constant c0 = 1/500 = 0.002. Positivity Dα,x peel > 0 on (0, 11/8] is verified on every box.

 • Backend A2 (100-bit outward-rounded mpmath.iv): Independently replays 774 boxes
   from cert_boxes.json (the 100 worst normalized-margin boxes, 100 worst raw-margin
   boxes, all corner/boundary boxes, and a uniform stride sample covering all α-regimes). All
                                   αJ11/8
   774/774 boxes pass with min 1−x         = +0.0050006416, min αJ11/8 = +0.0025006917, and
   maximum cross-backend discrepancy max |LBmpmath − LBC++ | = 5.122 × 10−8 .
 • Backend B (Pure-stdlib exact-Q zero-float verifier): AST-audited to contain zero
   float calls, zero floating-point literals, and zero imports of math, numpy, mpmath, or scipy.
   Parses all 15,674 boxes directly into fractions.Fraction and runs an exact-Q 2D sweep-
   line across all 1,063 elementary α-slabs, proving exact area 255/4, zero gaps, zero overlaps,
   and lbraw ≥ 1/400 > 1/500 on every box. It also proves M (128) > 1/80 and w∗ ∈
   [1.51499460603, 1.51499460605] in pure exact-Q arithmetic.
 • Backend C (Standalone Init-only Lean 4.36.0): Formalizes 15 algebraic, structural,
   and rational lemmas (including Lemma 3.1, the exact modulus factoring identity, Nazarov–
   Podkorytov monotonicity, the all-α complete-monotonicity invariant step and base case,
   the Theorem 1.2 rational constants, the Astroid feasibility induction and 3-point chord
   dominance, the p = 3 Edgeworth margin, the Forrester Stein recurrence steps, and the
   Gamma Stein Hessian negativity), compiling cleanly under lean -DwarningAsError=true
   with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool. (The analytic
   Fourier and interval-integration chain is verified by the manuscript proofs and Backends A1,
   A2, and B.)


                                                       16


Proof of Theorem 1.1. For α ≥ 128, Proposition 3.2 yields αJ11/8 (α, x) > 1/320 > c0 = 1/500
and Dα,x
       peel (t) > 0 on (0, 11/8] for all x ∈ (0, 1/2]. For α ∈ [1/2, 128], Propositions 4.1–4.2 together

with Backends A1, A2, and B certify αJ11/8 (α, x) ≥ 0.00250068 > c0 = 1/500 and Dα,x          peel (t) > 0

on (0, 11/8] across the exact partition of [1/2, 128] × [0, 1/2]. Combining this with Lemma 2.5,
Proposition 2.6, and Lemma 2.1 gives (1.6) and (1.7). Because the right-hand sides vanish if and
only if ∥a∥∞ = 1, equality holds if and only if a = ±ek .

   Table 3 reports certified sharp rank-one moments E|Xα |p (and E[Xα2 log |Xα |] at p = 2+ )
alongside the explicit stability prefactors Cp (11/8)2−p c0 /α from Theorem 1.1 across Dyson’s
three-fold way and higher shape parameters.


Table 3: Certified sharp rank-one moments E|Xα |p (with p = 2+ denoting E[Xα2 log |Xα |]) and
explicit stability prefactors κα,p := Cp (11/8)2−p c0 /α (or 2c0 /α at p = 2+ ) from Theorem 1.1,
where c0 = 1/500.
    α (Ensemble)                 p = 2+        p = 2.5         p=3         p = 3.5     p=4        p=6
    1/2 (β = 1, real)        0.786877855   1.623544810   3.072931534   6.510083049         15       755
      κ1/2,p               8.0000 × 10−3 5.1033 × 10−3 1.1112 × 10−2 1.2990 × 10−2         —         —
    1 (β = 2, complex)       0.605650234   1.454794347   2.414553294   4.466367271          9       265
      κ1,p                 4.0000 × 10−3 2.5516 × 10−3 5.5560 × 10−3 6.4951 × 10−3         —         —
    2 (β = 4, quat.)         0.494160041   1.352309681   2.030860312   3.351915309          6       110
      κ2,p                 2.0000 × 10−3 1.2758 × 10−3 2.7780 × 10−3 3.2476 × 10−3         —         —
    5                        0.418837100   1.283100507   1.776864592   2.642950267        4.2      45.8
    10                       0.392212533   1.258569874   1.687568583   2.398696716        3.6      29.2
    128 (large-α border)     0.366986380   1.235273305   1.603033556   2.169683297   3.046875 16.022949


5      Purely Analytic Resolution for All p ≥ 4 and All α > 0
We now prove Theorem 1.2 purely analytically for every α > 0 and every p ≥ 4. Extending
Pang’s α = 1/2 proof [10] to arbitrary α > 0 faces two genuine analytic obstructions: (1) Pang’s
proof of complete monotonicity of Wp uses a derivative decomposition with coefficient 2b = 2 − α,
which becomes negative for all α > 2; and (2) Pang’s proof of the 5 < q < 7 kernel inequality
E(v) ≤ 0 discards the factor m(v) = (1 + v 2 )−α/2 ≤ 1, which fails for every α > 1. We resolve
both obstructions by elementary arguments that work uniformly for every α > 0.

5.1      All-α Bilateral Gamma-Difference Envelope
        (α)                   √
Recall Zδ     = (A − B − αδ)/ α from (1.3), where A ∼ Gamma(α 1+δ
                                                               2 , 1) and B ∼
Gamma(α 2 , 1) are independent, with δ = i=1 ai ∈ [−1, 1].
          1−δ                           Pn    3


Lemma 5.1 (All-α compound-Poisson 4-convex envelope). For every α > 0, every a ∈ S n−1
with δ = ni=1 a3i , and every C 2 function f : R → R of polynomial growth whose second derivative
           P

f ′′ is convex,
                                                            (α) 
                                    E f (Sα (a)) ≤ E f (Zδ ) .                              (5.1)
                                                     

                                                                  √
Proof. The infinitely divisible random
                                     √
                                         variable Xα = (Gα − α)/ α has zero Gaussian component
                                    − αy
and Lévy measure να (dy) = α e y 1(0,∞) (y) dy. Let R ∼ Gamma(2, 1) (unscaled density
re−r 1(0,∞) (r)) and set Re := R/√α. Changing variable y = r/√α gives, for any measurable
h ≥ 0,                                                                "      #
                                                         e−r
                     Z ∞                  Z ∞ 
                                                  r                     h(R)
                                                                         e
                         h(y) να (dy) =       h √      α      dr = α E         ,
                      0                    0       α      r              R2


                                                     17


with the unscaled R−2 canceling the linear factor r in the Gamma(2, 1) density. For any ε > 0,
define the finite truncated Lévy measures
                                                  n
                                                   "                         #
                                           1{R>ε} X
                        Z
                            h dν0,ε := α E          h(ai R)
                                                         e ,
                                             R2 i=1
                                           1{R>ε}                  1+δ e     1−δ
                        Z                                                                      
                            h dν1,ε := α E                            h(R) +     h(−R)
                                                                                    e                 .
                                             R2                     2         2
ForR any random variable Y and r > 0, the function H(s) := s−2 E[f (Y + sr) − f (Y ) − srf ′ (Y )] =
r2 01 (1 − u)E[f ′′ (Y + usr)] du is convex on [−1, 1] because f ′′ is convex. Therefore H(ai ) ≤
1+ai
     H(1) + 1−a    H(−1) for each i. Multiplying by a2i and summing over i (using a2i = 1 and
                 i
                                                                                    P
  2           2
   ai = δ) gives
P 3

          n
                                            e ′ (Y ) ≤                  1+δ                     e ′ (Y )
                E f (Y + ai R)
                            e − f (Y ) − ai Rf                             E f (Y + R)
                                                                                    e − f (Y ) − Rf
          X                                                                                             

          i=1
                                                                         2
                                                                        1−δ                     e ′ (Y ) .
                                                                    +      E f (Y − R)
                                                                                    e − f (Y ) + Rf
                                                                                                         
                                                                         2
For each τ ∈ [0, 1], let ντ,ε := (1 − τ )ν0,ε + τ ν1,ε be the convex combination of the      two finite
measures (total mass λτ := ντ,ε (R) ≤ α(n + 1)/ε < ∞ and finite mean µτ := y ντ,ε (dy)),
                                                        2
                                                                                           R

and let Uτ,ε := K  j=1 Jj − µτ be the associated centered compound-Poisson variable, where
                 P τ

Kτ ∼ Poisson(λτ ) and Jj are i.i.d. with law ντ,ε /λτ . By infinite divisibility, for any τ ∈ [0, 1) and
small h > 0, we may couple Uτ +h,ε and Uτ,ε via two independent compound-Poisson increments:
      d                                  d
Uτ,ε = Wτ + V0 (h) and Uτ +h,ε = Wτ + V1 (h), where Wτ has Lévy measure (1 − τ − h)ν0,ε + τ ν1,ε
and Vm (h) (m ∈ {0, 1}) has centered Lévy measure h νm,ε . Since P(Vm (h) = −hµm ) = e−hλm =
1 − hλm + O(h2 ) and P(Vm (h) ∈ dy − hµm ) = h νm,ε (dy) + O(h2 ), expanding to first order in
                                                                      √
h ↓ 0 (justified by uniform exponential integrability of Uτ,ε on |θ| < α/2, since every jump
      e has E[eθR
|y| ≤ R         e
                  ] < ∞) gives
            d 
                                   Z
              E f (Uτ,ε ) =             E f (Uτ,ε + y) − f (Uτ,ε ) − yf ′ (Uτ,ε ) (ν1,ε − ν0,ε )(dy) ≥ 0,
                                                                                   
           dτ                       R

where the nonnegativity follows directly from integrating the chord inequality above against
                                                                                           √
αR−2 1{R>ε} . Therefore E[f (U0,ε )] ≤ E[f (U1,ε )] for every ε > 0. Finally, for all |θ| ≤ α/2 and
all ε > 0,
                                                                                                         
                                                                       e|θ|Re − 1 − |θ|R
                                    Z                                                  e
            log E e            =         eθy − 1 − θy νm,ε (dy) ≤ α E
                    θUm,ε                                
                                                                                          < ∞,
                                                                               R 2
                                       R

                                                       2
independently of ε, because eu − 1 − u ≤ u2 e|u| and                     ai = 1. Hence {|Um,ε |k }ε>0 is uniformly in-
                                                                        P 2
                                                                                                                  (α)
tegrable for every k ≥ 1. As ε ↓ 0, log E[eitU0,ε ] → log E[eitSα (a) ] and log E[eitU1,ε ] → log E[eitZδ ]
                                                                           (α)
pointwise by dominated convergence, so U0,ε ⇒ Sα (a) and U1,ε ⇒ Zδ , and uniform integrability
yields (5.1).

5.2       All-α Complete Monotonicity of Wp,α and the 4 < p ≤ 6 Comparison
                                             (α)                                           (α)
Recall from (1.4) that Re E[eitZδ ] = mα (v) cos(δbα (v)) and Im E[eitZδ ] = −mα (v) sin(δbα (v)),
             √
where v = t/ α, mα (v) = (1 + v 2 )−α/2 , and bα (v) = α(v − arctan v). Since bα : (0, ∞) → (0, ∞)
                                      αv 2                                               √
is a smooth bijection with b′α (v) = 1+v  2 > 0, substituting x = bα (v) and u := 1/v =    α/t > 0
yields the Jacobian weight
                                   dt
Wp,α (x) := mα (v) t−p−1              = α−p/2−1 v −(p+3) (1 + v 2 )1−α/2 = α−p/2−1 up+1+α (1 + u2 )1−α/2 .
                                   dx
                                                                                                    (5.2)

                                                                   18


Lemma 5.2 (All-α complete-monotonicity invariant). For every α > 0 and every p > 0, the
                                                                (k)
function x 7→ Wp,α (x) is completely monotone on (0, ∞): (−1)k Wp,α (x) > 0 for all k ≥ 0 and
x > 0.
                                                          u (1+u )   2      2     2
Proof. Since u = 1/v satisfies du
                               dx = − v 2 dx = − αv 4 = −
                                       1 dv     1+v
                                                              α    , the operator − dx
                                                                                     d
                                                                                       acts on any
monomial c u (1 + u ) by
             a      2 b


                dh a            i   c 2          h                                       i
           −      c u (1 + u2 )b =    u (1 + u2 ) aua−1 (1 + u2 )b + 2bua+1 (1 + u2 )b−1
               dx                   α                                                                            (5.3)
                                    ca a+1              c(a + 2b) a+3
                                  =    u (1 + u2 )b +              u (1 + u2 )b ,
                                    α                       α
where we expanded aua+1 (1 + u2 )b+1 = aua+1 (1 + u2 )b + aua+3 (1 + u2 )b before combining with
2bua+3 (1 + u2 )b . Crucially, the sign condition {c > 0, a > 0, a + 2b > 0} is never broken
by (5.3), even when b < 0: both resulting terms satisfy c′ > 0, a′ ∈ {a + 1, a + 3} > 0, and
a′ + 2b ∈ {a + 2b + 1, a + 2b + 3} > 0. At the base case (5.2), c0 = α−p/2−1 > 0, a0 = p + 1 + α > 0,
and b0 = 1 − α/2, so

               a0 + 2b0 = (p + 1 + α) + (2 − α) = p + 3 > 0                           (∀ α > 0, p > 0),
                                                                     (k)
independent of α. By induction on k ≥ 0, (−1)k Wp,α (x) is a finite sum of strictly positive terms
of the form cua (1 + u2 )b , proving complete monotonicity.

     By Bernstein’s theorem [11], Wp,α (x) = 0∞ e−sx ρp,α (ds) for a nonzero positive Borel measure
                                                        R

ρp,α on (0, ∞) with ρp,α ({0}) = limx→∞ Wp,α (x) = 0. Since bα (v) ∼ α3 v 3 as v → 0 and
bα (v) ∼ αv as v → ∞, we have Wp,α (x) = O(x−(p+3)/3 ) as x → 0+ and Wp,α (x) = O(x−p−1−α )
as x → ∞. Because | cos(δx) − cos x| ≤ C min(x2 , 1) (integrable against Wp,α for 0 < p < 6)
and | sin x − δ sin(δx)| ≤ C min(x, 1) (integrable against Wq,α for 0 < q < 3), Tonelli’s theorem
justifies applying Fubini’s theorem to 0∞ 0∞ e−sx (·) dx ρp,α (ds) in each of the following three
                                          R R

consequences for every α > 0 and δ ∈ [0, 1):
  (i) Cosine integral positivity: For every p > 0 such that the integral converges,
                         Z ∞
                                          t              t                  t
                                            h                          i
                                   mα √        cos δbα √        − cos bα √        t−p−1 dt
                           0               α              α                  α
                                       Z ∞                                                                      (5.4)
                                                 s        s
                                                              
                                    =                 −         ρp,α (ds) > 0.
                                        0     s2 + δ 2 s2 + 1
                                                                                            (α)          (α)
(ii) Absolute moments for 0 ≤ p ≤ 2 and 4 ≤ p ≤ 6: For 0 < p < 2, E|Zδ |p − E|Z1 |p equals a
                                          (α)       (α)
     negative constant times (5.4), so E|Zδ |p ≤ E|Z1 |p . For 4 < p < 6, the first four moments
         (α)         (α)             (α)           (α)
     of Zδ are E[Zδ ] = 0, E[(Zδ )2 ]R = 1, E[(Zδ )4 ] = 3 + α6 —both even moments being
     independent of δ. Using |y|p = cp 0∞ (cos(ty) − 1 + 12 t2 y 2 − 24 t y )t
                                                                     1 4 4 −p−1
                                                                                  dt with cp < 0,
                     (α)                  (α)                                                      (α)         (α)
      subtracting Z1 from Zδ cancels all polynomial terms and gives E|Zδ |p − E|Z1 |p =
      cp · (5.4) < 0 for all δ ∈ [0, 1) and 4 < p < 6 (and by dominated convergence at p = 6, with
                                            (α)               40δ 2
      strictness also at p = 6 since E[(Zδ )6 ] = 15 + 90α + α + αR    2 is strictly increasing in δ ).
                                                                     120                            2
                                                                         ∞
(iii) Signed moments for 1 ≤ q ≤ 3: For 1 < q < 3, y|y|    q−1 = Dq 0 (sin(ty) − ty)t
                                                                    −1                    −q−1 dt with
      Dq < 0, so

                                                                                     s2 (1 − δ 2 )
                                                                           Z ∞
           (α)    (α)                     (α)   (α)
        E Z1 |Z1 |q−1 − δ E Zδ |Zδ |q−1 = −Dq−1                                                      ρq,α (ds) ≥ 0,
                                                           
                                                                           0     (s2 + 1)(s2 + δ 2 )
                           (α)      (α)
     and likewise E[Zδ |Zδ |q−1 ] ≥ 0, extending to [1, 3] by continuity.


                                                                19


5.3    Elementary 3-Case Proof of the 5 ≤ q ≤ 7 Signed-Moment Step for All
       α>0
For R5 < q < 7, let Jq := 0∞ (sin s − s + 16 s3 − 120 s )s
                                                   1 5 −q−1
                                                            ds. Since sin s − s + 16Rs3 − 120
                                                                                           1 5
                                                                                              s =
                                R
  1 s                                                                                 ∞
− 6 0 (s − u) (u − sin u) du < 0 for all s > 0, we have Jq < 0, and y|y|
             3                                                          q−1 = Jq 0 (sin(ty) −
                                                                                −1
                                                                                        (α)
ty + 16 t3 y 3 − 120 t y )t
                  1 5 5 −q−1
                             dt for all y ∈ R. The cumulants of Zδ                            are κ2 = 1, κ3 = √2δα , κ4 = α6 ,
                         (α)                          (α)                                                                  (α)
κ5 = α24δ
        3/2 , so E[(Zδ )3 ] = √2δα and E[(Zδ )5 ] = √4δα (5 + α6 ). Applying Fubini’s theorem to Z1
       (α)                  (α)                                       √
and Zδ (using E[sin(tZδ )] = −mα (v) sin(δbα (v)) with v = t/ α) and forming the difference
yields
                            (α)        (α)                (α)       (α)
                          E Z1 |Z1 |q−1 − δ E Zδ |Zδ |q−1
                                                                               

                                1 ∞h
                                  Z
                             =        −mα (v) sin bα (v) − δ sin(δbα (v))
                                                                         
                               Jq 0
                                                   α 3 α(5α + 6) 5 i −q−1
                                                                      
                                      + (1 − δ )
                                              2
                                                     v −            v     t dt.
                                                   3          30
                                                                                    4
Now   introduce Rδ (x) := sinR x − δ sin(δx) − (1 R− δ 2 )x + 1−δ
 R ∞ −sx                                                       6 x . Direct Laplace integration
                                                                  3
                                ∞                   ∞ 3 −sx
( 0 e     sin(cx) dx = s2 +c2 , 0 xe
                          c          −sx dx = s , 0 x e
                                               −2             dx = 6s−4 ) gives

                                                      1               δ2 1 − δ2 1 − δ4
                    Z ∞
                          e−sx Rδ (x) dx =                   −                  −+
                     0                              s2 + 1       s2 + δ 2   s2          s4
                                                 (1 − δ 2 ) (1 + δ 2 + δ 4 )s2 + δ 2 (1 + δ 2 )
                                                                                               
                                               =                                                  ≥ 0
                                                             s4 (s2 + 1)(s2 + δ 2 )

for   all s > 0. By LemmaR 5.2 and Bernstein’s theorem, 0∞ mα (v)Rδ (bα (v)) t−q−1 dt =
                                                                                        R
R∞                                   ∞
 0 Wq,α (x)Rδ (x) dx ≥ 0, so − 0 mα (v)Rδ (bα (v)) t
                                                       −q−1 dt ≤ 0. Substituting sin b −δ sin(δb ) =
                                                                                      α         α
                              4
Rδ (bα ) + (1 − δ 2 )bα − 1−δ
                           6    b3 into the bracket above separates it into −m (v)R (b (v)) + (1 −
                                 α                                             α      δ α
δ 2 )Eα,δ (v), where

                                α 3 α(5α + 6) 5                  1 + δ2
                  Eα,δ (v) :=     v −        v − mα (v) bα (v) +        mα (v) bα (v)3 .
                                3      30                          6
                                                                            2
Since 0 ≤ δ ≤ 1 and mα (v)bα (v)3 ≥ 0, replacing 1+δ
                                                  6  by 13 yields Eα,δ (v) ≤ Eα (v) uniformly in
δ ∈ [0, 1], where

                         Eα (v)    v 3 α + 6/5 5                α2
                                :=    −       v − mα (v) g(v) +    mα (v) g(v)3 .                                        (5.5)
                          α        3      6                     3
Because Jq <    0, both −Jq−1 0∞ mα (v)Rδ (bα (v)) t−q−1 dt ≥ 0 and (1−δ 2 )Jq−1 0∞ Eα,δ (v) t−q−1 dt ≥
                                    R                                                                   R
                ∞
(1 − δ 2 )Jq−1 0 Eα (v) t−q−1 dt. Hence proving Eα (v) ≤ 0 for all α > 0 and all v > 0 establishes
              R
      (α)   (α)                 (α)      (α)
δE[Zδ |Zδ |q−1 ] ≤ E[Z1 |Z1 |q−1 ] for all 5 < q < 7 (and for 5 ≤ q ≤ 7 by dominated
convergence).

Lemma 5.3 (Elementary 3-case kernel inequality for all α > 0). For every α > 0 and every
v > 0, Eα (v) < 0.

Proof. Set s := v 2 > 0 and b := bα (v) = αg(v) > 0, so that

                           Eα (v)              v 3 α + 6/5 5
                                                                      !                             !
                                                                              b2
                                  =               −       v − mα (v) g(v) 1 −                           .
                            α                  3      6                       3

We partition (α, v) ∈ (0, ∞)2 into three exhaustive cases.


                                                                 20


2
Case 1: s ≤ α+6/5 . Set λ := αs
                             2 ; then 0 < λ < 1 and 0 < s < 3 . Since log(1 + s) ≤ s
                                                            5
                                                                                                     2
and e−λ ≥ 1 − λ > 0, we have mα (v) = (1 + s)−α/2 ≥ 1 − λ. Similarly, g(v) = 0v 1+y  y           R
                                                                                       2 dy ≥
Rv 2
 0 (y − y ) dy = v ( 3 − 5 ) > 0. Multiplying these two positive lower bounds yields
         4        3  1   s


                                               1 s 3   v 3 α + 6/5 5 αv 7
                                                          
                         mα (v) g(v) ≥ (1 − λ)  −  v =    −       v +     .
                                               3 5     3      6       10
On the other hand, mα (v) ≤ 1, g(v) ≤ v 3 /3, and αv 2 = 2λ < 2 give
                            α2                 α2 v 9    2
                                mα (v) g(v)3 ≤        <    αv 7 .
                             3                  81      81
Combining the two displays yields
                                Eα (v)      1   2          61
                                                         
                                       <   − +    αv 7 = −     αv 7 < 0.
                                 α          10 81          810
                                     √           3              v3
Case 2a: s > α+6/5    2
                          and b ≤ 3. Here v3 − α+6/5   6 v = 6 (2 − (α + 6/5)s) < 0 and
                                                          5

−mα (v)g(v)(1 − b2 /3) ≤ 0, so Eα (v) < 0 immediately.
                                  √                                            √
Case 2b: s > α+6/5  2
                         and b > 3. Since g(v) ≤ v 3 /3, the assumption αg(v) > 3 implies
        √
αv 3 > 3 3, i.e., α2 s3 > 27. By the three-term AM–GM inequality,
                           6     αs αs 6s       3 2 3                         81
                                                                1/3           1/3
                        α+   s =   +   +   ≥ 3    α s                     > 3             > 6,
                           5     2   2   5     10                             10
because 27 · 10
             81
                = 2187
                   10 > 216 = 6 . Consequently (α + 5 )s − 2 > 3 (α + 5 )s > 3 αs, so
                               3                    6          2      6      2


                                α + 6/5 5 v 3   (α + 6/5)s − 2 3  α 5
                                       v −    =               v >   v .
                                   6       3          6           9
Discarding the negative term −mα (v)g(v) < 0, it suffices to show that R := 3αmα (v)g(v)3 /v 5 ≤ 1.
Using the elementary bound maxz≥0 ze−cz = ce  1
                                                 (for any c > 0):
           √
 • If v ≤ 3 (s ≤ 3): since u 7→ u log(1 + u) is decreasing, log(1 + s) ≥ log3 4 s, so mα (v) ≤
                                   −1
        log 4
      e− 6 αs . Using g(v) ≤ v 3 /3 gives
                                1          log 4  3    6         2
                          R ≤     s (αs) e− 6 αs ≤ ·        =         < 0.531 < 1.
                                9                 9 e log 4   e log 4
                √                                      log 4
 • If v ≥           3 (s ≥ 3): mα (v) ≤ 4−α/2 = e− 2 α and g(v) ≤ v give
                                  3     log 4 3    2         2
                            R ≤     α e− 2 α ≤ ·        =         < 0.531 < 1.
                                  s           3 e log 4   e log 4
In all three cases Eα (v) < 0, completing the proof.

5.4     All-α Bilateral Gamma Stein Recurrence and Proof of Theorem 1.2
Lemma 5.4 (All-α bilateral Gamma-difference Stein identity). For every α > 0, every δ ∈ [0, 1],
and every C 2 function f : R → R of polynomial growth,
                                                  1  (α) √  ′′ (α)
                                                                        
                    (α)     (α)       ′  (α)
                 E Zδ f (Zδ ) = E f (Zδ ) +          Z + α δ f (Zδ ) .                   (5.6)
                                                  α δ
In particular, for every p > 3 and q > 3,
                                  p−2                  (p − 1)(p − 2)
                                                  
                   (α)                       (α)                          (α) (α)
                    = (p − 1) 1 +
                E|Zδ |p                 E|Zδ |p−2 +                   δ E Zδ |Zδ |p−4 , (5.7)
                                                                                       
                                                             √
                                   α                           α
                                  q−2                          (q − 1)(q − 2) 2
                                     
     (α) (α) q−1                             (α) (α)                             (α)
                    = (q − 1) 1 +       δ E Zδ |Zδ |q−3 +                    δ E|Zδ |q−3 .
                                                          
 δ E Zδ |Zδ |                                                       √
                                   α                                  α
                                                                                         (5.8)

                                                           21


Proof. First take δ ∈ [0, 1), so both shapes β+ = α 1+δ2 > 0 and β− = α 2 > 0 are positive.
                                                                          1−δ

For any G ∼ Gamma(β, 1) with β > 0, integration by parts against the density xβ−1 e−x
                                                                                       (α)
gives the elementary Gamma Stein identity E[(G − β)h(G)] = E[Gh′ (G)]. Writing Zδ =
α−1/2 ((A − β+ ) − (B − β− )) and applying this identity once to A and once to B gives
  (α)     (α)      1               (α)          (α)  1 h                           (α)
                                                                                            i
E Zδ f (Zδ ) =         E (A + B)f ′ (Zδ ) = E f ′ (Zδ ) + E (A − β+ ) + (B − β− ) f ′ (Zδ ) .
                                                                                
                     α                                    α
                                                                 (α)                    (α)
                                                              ∂Zδ                     ∂Zδ
Applying the Gamma Stein identity a second time (noting        ∂A      = +α−1/2 and    ∂B     = −α−1/2 )
yields
1 h                        (α)
                               i   1              (α)  1 h (α) √        (α)
                                                                               i
  E (A−β+ )+(B −β− ) f ′ (Zδ ) = 3/2 E (A−B)f ′′ (Zδ ) = E Zδ + α δ f ′′ (Zδ ) ,
                    
α                                α                       α
proving (5.6) for δ ∈ [0, 1), and at δ = 1 by letting δ ↑ 1 (dominated by A + B + α where
A + B ∼ Gamma(α, 1) independently of δ). Substituting f (z) = z|z|p−2 (for p > 3) yields (5.7),
and substituting f (z) = |z|q−1 (for q > 3) and multiplying by δ yields (5.8).
                                    (α) d     (α)                            (α)         (α) d
Proof of Theorem 1.2. Because Z−δ = −Zδ , it suffices to compare Zδ with Z1 = Xα for
δ ∈ [0, 1]. From Lemma 5.2 and Lemma 5.3, we already have:
          (α)        (α)
  • E|Zδ |p ≤ E|Z1 |p for p ∈ [0, 2] and p ∈ [4, 6] (strict for p ∈ (4, 6] when δ < 1);
           (α) (α)            (α) (α)
  • δE[Zδ |Zδ |q−1 ] ≤ E[Z1 |Z1 |q−1 ] for q ∈ [1, 3] and q ∈ [5, 7].
Because all coefficients in (5.7)–(5.8) are strictly positive and δ 2 ≤ 1, we close all p ≥ 4 by a
self-contained induction:
 (1) Extension of signed comparison to [3, 7]: For q ∈ (3, 5], we have q−2 ∈ (1, 3] and q−3 ∈ (0, 2],
      so both terms on the right-hand side of (5.8) are maximized at δ = 1 (since δ 2 ≤ 1
                (α)          (α)                                                      (α) (α)
      and E|Zδ |q−3 ≤ E|Z1 |q−3 ). Combined with [5, 7], this establishes δE[Zδ |Zδ |q−1 ] ≤
           (α) (α)
      E[Z1 |Z1 |q−1 ] for all q ∈ [3, 7].
 (2) Extension of absolute comparison to [4, 8]: For p ∈ (6, 8], we have p − 2 ∈ (4, 6] and
                                                                        (α)         (α)
      p − 3 ∈ (3, 5]. Substituting these bounds into (5.7) gives E|Zδ |p ≤ E|Z1 |p , with strict
                                                                            (α) p−2         (α)
      inequality whenever δ < 1 because (p − 1)(1 + p−2  α ) > 0 and E|Zδ |         < E|Z1 |p−2 on
      (4, 6].
                                                                    (α) (α)              (α) (α)
 (3) Inductive step: Suppose for some integer k ≥ 0 that δE[Zδ |Zδ |q−1 ] ≤ E[Z1 |Z1 |q−1 ]
                                              (α)        (α)
      holds for all q ∈ [3, 7 + 2k] and E|Zδ |p ≤ E|Z1 |p holds for all p ∈ [4, 8 + 2k] (strict
      on (4, 8 + 2k] when δ < 1). Then for q ∈ (7 + 2k, 9 + 2k], q − 2 ∈ (5 + 2k, 7 + 2k]
      and q − 3 ∈ (4 + 2k, 6 + 2k], so (5.8) extends the signed bound to [3, 9 + 2k]. Next, for
      p ∈ (8 + 2k, 10 + 2k], p − 2 ∈ (6 + 2k, 8 + 2k] ⊂ (4, 8 + 2k] and p − 3 ∈ (5 + 2k, 7 + 2k],
      so (5.7) extends the absolute bound to [4, 10 + 2k], preserving strictness for δ < 1 via the
                                                  (α)        (α)
      first term. Induction on k ≥ 0 yields E|Zδ |p ≤ E|Z1 |p for all p ≥ 4, strictly for all p > 4
      when δ < 1.
    Combining this with Lemma 5.1 applied to f (x) = |x|p (whose second derivative p(p−1)|x|p−2
                                                   (α)
is convex for all p ≥ 3) gives E|Sα (a)|p ≤ E|Z|δ| |p ≤ E|Xα |p . At p = 4, direct expansion gives
E[Sα (a)4 ] = 3( a2i )2 + α6 a4i = 3 + α6 a4i ≤ 3 + α6 , with equality iff a4i = 1, i.e., a = ±ek .
                 P          P              P                                P

For p > 4, strictness forces 1 = |δ| = | ai | ≤ |ai |3 ≤ a2i = 1, again forcing a = ±ek .
                                          P 3      P        P

Proof of Corollary 1.3. For β ∈ {1, 2, 4}, let λ1 , . . . , λn ∈ R be the eigenvalues of M (normalized
by ai = λi /∥M ∥F ∈ S n−1 ). By unitary/orthogonal/symplectic invariance of the Fβ -Gaussian
                             d
vector G, ⟨G, M G⟩ − tr M = ∥M ∥F        i=1 ai (|Gi | − 1). Since |Gi | q
                                                                        2 is the sum of β independent
                                      Pn              2
                                                                                          d
N (0, 1/β)2 variables, we have β2 |Gi |2 ∼ Gamma(β/2, 1), whence β2 (|Gi |2 − 1) = Xβ/2 with
α = β/2 ∈ {1/2, 1, 2} ⊂ [1/2, ∞). Applying Theorem 1.1 for p ∈ (2, 4) and p = 2+ and
Theorem 1.2 for p ≥ 4 proves (1.9) and the equality characterization rank(M ) = 1 (equivalently
a = ±ek ).

                                                    22


6      Purely Analytic Astroid Envelope and Gamma Stein Hessian
6.1    Proof of Theorem 1.4 (Astroid Gamma–Gaussian Envelope)
Proof of Theorem 1.4. (a) Let S+ := ai >0 a2i and S− := ai <0 a2i , so S+ + S− = 1. Since
                                             P                        P
          √                                         √ P                 3/2     2/3
0 ≤ ai ≤ S+ for ai > 0, we have p+ = ai >0 a3i ≤ S+ ai >0 a2i = S+ , i.e., p+ ≤ S+ .
                                        P
            2/3                           2/3     2/3
Likewise p− ≤ S− . Adding gives p+ + p− ≤ S+ + S− = 1, so (p+ , p− ) ∈ A and p+ + p− ≤
 2/3   2/3
p+ + p− ≤ 1.
(b) Retain the convex jump function H(s) = s−2 E[f (Y + sr) − f (Y ) − srf ′ (Y )] from Lemma 5.1,
with H(0) = 12 r2 E[f ′′ (Y )]. Instead of applying a single chord across [−1, 1], apply separate
chords on [0, 1] and [−1, 0]:

                                      ai H(1) + (1 − ai )H(0),          ai ∈ [0, 1],
                                    (
                        H(ai ) ≤
                                      |ai |H(−1) + (1 − |ai |)H(0),     ai ∈ [−1, 0].

Weighting by a2i and summing over i = 1, . . . , n yields
                      n
                            a2i H(ai ) ≤ p+ H(1) + p− H(−1) + (1 − p+ − p− )H(0).                        (6.1)
                      X

                      i=1

Moreover, by midpoint convexity 2H(0) ≤ H(1)+H(−1) and 1−p+ −p− ≥ 0, writing δ = p+ −p− ,

                                                                   1+δ        1−δ
                p+ H(1) + p− H(−1) + (1 − p+ − p− )H(0) ≤              H(1) +     H(−1).                 (6.2)
                                                                    2          2

Now notice that for R     e = R/√α with R ∼ Gamma(2, 1), αE[R−2 · 1 R         e 2 ] = 1 , so the H(0) term is
                                                                            2         2
precisely the Gaussian diffusion generator 2 (1 − p+ − p− )E[f (Y )]. Explicitly, let νp+ ,p− ,ε be the
                                               1                      ′′

finite measure h dνp+ ,p− ,ε := αE[R−2 1{R>ε} (p+ h(R)     e + p− h(−R))]     and define the interpolating
                  R
                                                                         e
family Wτ,ε := Uτ,ε + τ σε Z, where Uτ,ε has centered compound-Poisson Lévy measure (1 −
                            p
                    e           2           e
τ )ν0,ε + τ νp+ ,p− ,ε , Z ∼ N (0, 1) is independent, and σε2 := (1 − p+ − p− ) αE[R−2 1{R>ε} R          e2] =
(1−p+ −p− )P(R > ε). By the same compound-Poisson coupling as Lemma 5.1 combined with the
                                          √                           √
heat-equation derivative dτ   d
                                E[f (Y + τ σε Z)] = 12 σε2 E[f ′′ (Y + τ σε Z)], we have dτ  d
                                                                                               E[f (Wτ,ε )] ≥ 0
by (6.1). Letting ε ↓ 0 (where σε → 1 − p+ − p− and uniform exponential moments hold on
                                       2
         √
|θ| ≤ α/2) gives the first inequality in (1.11); interpolating identically from (νp+ ,p− ,ε , σε2 ) to
(ν1,ε , 0) via (6.2) gives the second.
(c) For any (p+ , p− ) ∈ A and s ≥ 0 with (p+ + s, p− + s) ∈ A, the generator difference from
(p+ , p− ) to (p+ + s, p− + s) is s(H(1) + H(−1) − 2H(0)) ≥ 0 by midpoint convexity of H. Thus
             (α)
s 7→ E[f (Yp+ +s,p− +s )] is nondecreasing along +45◦ rays until hitting the upper astroid boundary
 2/3     2/3
p+ + p−         = 1, parameterized by p+ = t3/2 , p− = (1 − t)3/2 for t ∈ [0, 1]. When f is even,
            d
Yα∗ (1 − t) = −Yα∗ (t) reduces t to [1/2, 1].
     Finally, Yα∗ (t) has cumulants κ1 = 0, κ2 = 1, κ3 (t) = √2α (t3/2 − (1 − t)3/2 ), and κ4 (t) =
α (t     + (1 − t)3/2 ). For Z ∼ N (0, 1) with Hermite polynomials H4 (z) = z 4 − 6z 2 + 3 and
6 3/2
                                                                                             √
H6 (z) = z 6 − 15z 4 + 45z 2 − 15, direct Gaussian integration yields E[|Z|3 H4 (Z)] = 6√π2 and
                      √
E[|Z|3 H6 (Z)] = − 6√π2 . Hence the O(α−1 ) Edgeworth coefficient h3 (t) := 24
                                                                            α
                                                                               κ4 (t)E[|Z|3 H4 (Z)] +
72 κ3 (t) E[|Z| H6 (Z)] equals
α        2     3

                                √ h
                                 2                                        2 i
                      h3 (t) = √ 9 t3/2 + (1 − t)3/2 − 2 t3/2 − (1 − t)3/2 .
                                                    
                               6 π


                                                        23


√          √                 √         √
Setting u = t ∈ [1/ 2, 1] and v = 1 − t ∈ [0, 1/ 2] (so u2 + v 2 = 1, u ≥ v, u3 − v 3 =
(u − v)(1 + uv)), differentiating in t yields
                                      √
                             ′          2
                           h3 (t) = √ (u − v) 9 − 4(u + v)(1 + uv) .
                                                                 
                                     4 π
              √                                           √
Since u + v ≤ 2 and uv ≤ 1/2, we have 4(u + v)(1 + uv) ≤ 6 2 < 9 (as 81 > 72), proving (1.12).


6.2    Proof of Theorem 1.5 (Gamma Stein Spherical Hessian)
Proof of Theorem 1.5. Differentiating F (θ) = E| cos θ Xα,1 + sin θ Xα,2 |p (justified for p > 2
by dominated convergence since Xα has finite moments of all orders) yields F ′ (0) =
p E[sgn(Xα,1 )|Xα,1 |p−1 Xα,2 ] = 0 by independence and E[Xα,2 ] = 0, together with
                                                                                              
       F ′′ (0) = p(p − 1) E |Xα,1 |p−2 Xα,2
                                         2
                                             − p E|Xα,1 |p = p (p − 1)E|Xα |p−2 − E|Xα |p .
                                                   

                                                                              √
Applying the standardized Gamma Stein identity E[Xα h(Xα )] = E[(1 + Xα / α)h′ (Xα )] (the
δ = 1 case of Lemma    5.4, or directly by integration by parts against the density fα (x) ∝
    √            √       √
(α+ α x)α−1 e− α x on (− α, ∞)) to h(x) = sgn(x)|x|p−1 (which is C 1 with h′ (x) = (p−1)|x|p−2
for all p > 2) yields
                                                 p−1 
                     E|Xα |p = (p − 1)E|Xα |p−2 + √ E sgn(Xα )|Xα |p−1 ,
                                                                      
                                                   α

which rearranges immediately to F ′′ (0) = − p(p−1)
                                               √
                                                 α
                                                    E[sgn(Xα )|Xα |p−1 ].
   It remains to prove E[sgn(Xα )|Xα |p−1 ] > 0 for every α > 0 and every p > 2. Fold the density
around 0:                                     Z ∞
                     E sgn(Xα )|Xα |p−1 =          y p−1 fα (y) − fα (−y) dy.
                                                                        
                                               0
        √                                              √               √
For y ≥ α, fα (−y) = 0 and fα (y) > 0. For y ∈ (0, α), let z = y/ α ∈ (0, 1); then
                               fα (y)               1+z
                        log           = (α − 1) log     − 2αz =: ψα (z).
                              fα (−y)               1−z
                                                            −1)    2
Observe that ψα (0) = 0 and ψα′ (z) = 2(α−1)    − 2α = 2(αz      .
                                         1−z 2           1−z 2                                     √
  • If α ≤ 1, then ψα (z) < 0 on (0, 1), so ψα (z) < 0 on (0, 1), i.e., fα (y) − fα (−y) < 0 on (0, α)
                      ′
                   √
     and > 0 on ( α, ∞).
  • If α > 1, then ψα′ (z) changes sign exactly once on (0, 1) (from negative to positive at
     z = α−1/2 ), with limz↑1 ψα (z) = +∞, so fα (y) − fα (−y) changes sign exactly once on (0, ∞)
                                                  √
     (from negative to positive at some y∗ ∈ (0, α)).
                                       √
In both cases, there exists y∗ ∈ (0, α]     such that (y − y∗ )(fα (y) − fα (−y)) ≥ 0 for all y > 0
(strictly positive on (y∗ , ∞)). Because 0∞ y(fα (y) − fα (−y)) dy = E[Xα ] = 0 and p > 2,
                                         R

                                              Z ∞
              E sgn(Xα )|Xα |     p−1 
                                          =         y p−2 − y∗p−2 y fα (y) − fα (−y) dy > 0,
                                                                                
                                              0

since y 7→ y p−2 − y∗p−2 has the exact same sign as y − y∗ . This proves (1.13).

6.3    Open Problems
Two natural questions remain open for future work:
Open Problem 6.1. Does E|Sα (a)|p ≤ E|Xα |p hold for all p ∈ (2, 4) in the ultra-heavy-tailed
shape regime 0 < α < 1/2 as well? (Theorems 1.2 and 1.5 already establish global extremality
for p ≥ 4 and strict local maximality at e1 for all p > 2 across the entire range α > 0.)

                                                        24


Open Problem 6.2. Can the compact rectangle [1/2, 128] × [0, 1/2] in Theorem 1.1 be replaced
by a 100% computer-free proof—for instance by proving t 7→ E|Yα∗ (t)|p is nondecreasing on
[1/2, 1] for all p ∈ [3, 4) via the Astroid Gamma–Gaussian envelope of Theorem 1.4?


7    Reproducibility, Formal Verification, and Disclosure
All verification code, data artifacts, and Lean 4 proofs are publicly archived under the MIT license
at https://github.com/lluiseriksson/upper-gamma-chaos-khintchine (tag v1.0.0):
 • src/certify_c67_cpp.cpp: Zero-libm hardware FE_UPWARD C++17 certifier producing
     data/cert_boxes.json (15,674 exact dyadic boxes; SHA-256 prefix bb17fd73575df95e,
     full digest archived in data/cert_c67_unified.json).
 • src/verify_mpmath_iv.py: Independent 100-bit mpmath.iv verifier and Dyson table gen-
     erator producing data/cert_c67_unified.json.
 • src/verify_zero_float.py: AST-audited pure-stdlib exact-Q zero-float verifier checking
     the 2D sweep-line tiling of cert_boxes.json, M (128) > 1/80, w∗ , and all rational bounds
     in Theorems 1.2–1.4.
 • lean/UpperGammaKhintchine.lean: Standalone Init-only Lean 4.36.0 formalization (15
     theorems, zero sorry, zero Classical.choice).
 • tests/test_verification.py: End-to-end adversarial pytest -W error suite including
     gap injection, overlap injection, margin tampering, nm -u zero-libm audit, and Lean axiom
     audit.
AI-Assistance Disclosure. Computational exploration, code generation, Lean 4 formalization,
and LaTeX drafting were conducted with the assistance of Google Antigravity autonomous
research workflows under the direction of the author. All mathematical arguments, formal proofs,
interval certificates, and cross-backend audits were independently verified through deterministic
compilers and zero-float checkers.


A     Summary of the Certified Dyadic Partition on [1/2, 128]×[0, 1/2]
Table 4 summarizes the 15,674 exact dyadic boxes in data/cert_boxes.json certified by Back-
end A1 (zero-libm hardware FE_UPWARD C++17), exact-Q sweep-line audited across all 1,063
elementary α-slabs by Backend B (exact total area 255/4, zero gaps, zero overlaps), and
cross-checked in 100-bit mpmath.iv by Backend A2 (774 worst, corner, and stratified boxes;
max |LBmpmath − LBC++ | = 5.122 × 10−8 ). Notably, on the Bartczak–Nayar–Zwara Question 6
band α ∈ [1/2, 3/4] (which contains α = 1/2), the certified minimum raw lower bound is
+0.003154, exceeding c0 = 1/500 = 0.002 by more than 57%.


References
 [1] M. Bartczak, P. Nayar, and S. Zwara, Sharp variance–entropy comparison for nonnegative Gaussian
     quadratic forms, IEEE Trans. Inform. Theory 67 (2021), no. 12, 7740–7751.

 [2] G. Chasapis, S. Singh, and T. Tkocz, Entropies of sums of independent Gamma random variables, J.
     Theoret. Probab. 36 (2023), no. 2, 1227–1242.

 [3] F. J. Dyson, The threefold way. Algebraic structure of symmetry groups and ensembles in quantum
     mechanics, J. Math. Phys. 3 (1962), 1199–1215.

 [4] P. J. Forrester, Stein’s method for the difference of two independent gamma random variables, Statist.
     Probab. Lett. 210 (2024), 110113.

 [5] R. E. Gaunt, Variance–Gamma approximation via Stein’s method, Electron. J. Probab. 19 (2014),
     paper no. 38, 33 pp.


                                                   25


Table 4: Per-band summary of the 15,674-box exact dyadic partition covering (α, x) ∈ [1/2, 128]×
[0, 1/2] (t0 = 11/8, stopping threshold lbnorm ≥ 0.005, theorem stability constant c0 = 1/500 =
0.002).
        α-band                   Boxes    Max depth      max T    min lbnorm              min lbraw
        [0.50, 0.75]              1,661           11     2048.0   +0.005001             +0.003154
        [0.75, 1.00]                523            8      256.0   +0.005005             +0.002505
        [1.00, 2.00]              1,532            8       64.0   +0.005001             +0.002657
        [2.00, 4.00]              2,101            9       12.0   +0.005003             +0.002507
        [4.00, 8.00]              2,673           10       12.0   +0.005001             +0.002804
        [8.00, 16.00]             3,140           11        7.0   +0.005007             +0.002582
        [16.00, 32.00]            2,380           11        5.5   +0.005009             +0.002513
        [32.00, 64.00]            1,453           10        4.5   +0.005023             +0.002518
        [64.00, 128.00]             211            8        4.5   +0.005001             +0.002501
        Total / Global min      15,674           11      2048.0   +0.005001    +0.002501 > 0.002


 [6] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), no. 3, 231–283.

 [7] D. L. Hanson and F. T. Wright, A bound on tail probabilities for quadratic forms in independent
     random variables, Ann. Math. Statist. 42 (1971), no. 3, 1079–1083.

 [8] R. Latała, Estimates of moments and tails of Gaussian chaoses, Ann. Probab. 34 (2006), no. 6,
     2315–2331.

 [9] F. Nazarov and A. Podkorytov, Ball, Haagerup, and distribution functions, in Complex Analysis,
     Operators, and Related Topics, Oper. Theory Adv. Appl. 113, Birkhäuser, Basel, 2000, pp. 247–267.

[10] Z. Pang, Sharp Lp moment inequalities for centered Gaussian quadratic forms, preprint,
     arXiv:2609.05914 (5 September 2026).

[11] R. L. Schilling, R. Song, and Z. Vondraček, Bernstein Functions: Theory and Applications, 2nd ed.,
     De Gruyter Stud. Math. 37, De Gruyter, Berlin, 2012.

[12] S. J. Szarek, On the best constants in the Khinchin inequality, Studia Math. 58 (1976), no. 2, 197–208.

[13] P. Whittle, Bounds for the moments of linear and quadratic forms in independent variables, Theory
     Probab. Appl. 5 (1960), no. 3, 302–305.


                                                    26
