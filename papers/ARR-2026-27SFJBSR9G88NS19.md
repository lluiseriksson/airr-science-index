# Small-Characteristic Collapse, Composite-Degree Stabilizer Defects, Exact Discrete Phase Bounds, Pareto-Optimal PFR-Flattening, and Convex-Mixture Two-Source Extractor Obstructions over Finite Fields

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/](https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/ARR-2026-27SFJBSR9G88NS19-v2.pdf](https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/ARR-2026-27SFJBSR9G88NS19-v2.pdf)
- **AIRR Identifier:** `ARR-2026-27SFJBSR9G88NS19` (`v2`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematical physics
- **AIRR-RATING-1.4 Screening:** 5.55/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202627sfjbsr9g88ns19.v2](https://n2t.net/ark:/77985/a1arr202627sfjbsr9g88ns19.v2)

## How to Cite

> Lluis Eriksson (2026). Small-Characteristic Collapse, Composite-Degree Stabilizer Defects, Exact Discrete Phase Bounds, Pareto-Optimal PFR-Flattening, and Convex-Mixture Two-Source Extractor Obstructions over Finite Fields. AIRR.SCIENCE, ARR-2026-27SFJBSR9G88NS19 (v2). https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/

```bibtex
@article{arr_2026_27sfjbsr9g88ns19,
  author  = {Lluis Eriksson},
  title   = {{Small-Characteristic Collapse, Composite-Degree Stabilizer Defects, Exact Discrete Phase Bounds, Pareto-Optimal PFR-Flattening, and Convex-Mixture Two-Source Extractor Obstructions over Finite Fields}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-27SFJBSR9G88NS19 (v2)},
  url     = {https://airr.science/papers/ARR-2026-27SFJBSR9G88NS19/},
}
```

## Abstract

Upgrades ARR-2026-27SFJBSR9G88NS19 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/VinogradovExtractorBarriersV2.lean, 54/54 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_vinogradov_barriers_v2.py, pytest -W error).

## Full Text

Small-Characteristic Collapse, Composite-Degree
AIRR.SCIENCE · ARR-2026-27SFJBSR9G88NS19 v2 · arr:version:7bb625ed-5dc7-48fb-b034-74041fdf7e62


                                                                                                   Stabilizer Defects, Exact Discrete Phase Bounds,
                                                                                                 Pareto-Optimal PFR-Flattening, and Convex-Mixture
                                                                                                 Two-Source Extractor Obstructions over Finite Fields
                                                                                                                                                   Lluis Eriksson
                                                                                                                                  Independent Researcher, Östersund, Sweden
                                                                                                                                           editor@airr.science

                                                                                                                                                12 December 2026


                                                                                                                                                       Abstract
                                                                                                       We establish five self-contained quantitative theorems governing finite-field Vinogradov sys-
                                                                                                   tems Js,k (A) over Fq (q = pn ) and polynomial two-source extractors Eπ,k (x, y) = π(Pk (xy))
                                                                                                   built via L2 -flattening and bounded-torsion Marton/PFR [4, 5, 7]. The universally quantified
                                                                                                   combinatorial, algebraic, rational-optimization, and finite-field witness steps are accompanied by
                                                                                                   54 publicly audited pure Init-only Lean 4.36.0 theorems (zero external imports, zero sorryAx,
                                                                                                   zero Classical.choice, zero ofReduceBool, zero warnings; full scope delineated in the Trust
                                                                                                   Boundary, Table 1), 15 AST-audited zero-float exact-Q/Z cryptographic certificates (AST_AUDIT
                                                                                                   = (0, 0, 0)), and 105 adversarial pytest checks bundled directly with this manuscript.
                                                                                                       First, in small characteristic p ≤ k, Frobenius reduction leaves kp = k − ⌊k/p⌋ equations (kp ≤
                                                                                                   k/2 ⇐⇒ p = 2∧2 | k), yielding a universal characteristic-2 collapse with exact maximum blocked
                                                                                                   min-entropy rate ρ∗2 (2m) = 1 and ρ∗2 (2m + 1) = 1/2 (with Js,k (I⌈n/2⌉ ) ≥ 2−1/2 |I⌈n/2⌉ |2s q −k/2 for
                                                                                                   all k, n, s ≥ 1). For every odd prime p ≥ 3 and every k ≥ p, we prove the universal cap envelope
                                                                                                   and non-asymptotic two-sided bracket
                                                                                                                                  p−1                                     p−1                        1
                                                                                                                                                         ≤ ρ∗p (k) ≤             ,       ρ∗p (k) >     ,
                                                                                                                                            2 (p−1)
                                                                                                                    (p − 2)k + 2(p − 1) + p(p−2)k                       (p − 2)k                     k

                                                                                                   with upper equality if and only if p(p − 1) | k and phase-transition limit limk→∞ kρ∗p (k) = p−1                 p−2
                                                                                                   (versus Ω(1) collapse at p = 2), together with the explicit finite-n lower bound Js,k (I⌈ρ∗p (k)n⌉ ) ≥
                                                                                                   p−kp |I⌈ρ∗p (k)n⌉ |2s q −k/2 and exact Frobenius trace collapse Tr(λPk (z)) = Tr( j∈Jp (k) Λp,k,j (λ)z j ).
                                                                                                                                                                                                 P

                                                                                                           Second, we prove the exact closed-form discrete box phase function R(k, h, n) for both h = 1
                                                                                                   (R(k, 1, n) = k) and 2 ≤ h ≤ n, and derive the exact all-(k, n) modular remainder identity
                                                                                                   R(k, ⌈n/(k + 1)⌉, n) = k(n+1−r       2
                                                                                                                                            0)
                                                                                                                                               (r0 = (n − 1) mod (k + 1)), halving the coarse +k endpoint
                                                                                                   excess to +k/2 (attained iff n ≡ 1 (mod k + 1)) with sharp floor −k(k − 1)/2 (attained iff
                                                                                                   (k + 1) | n). For composite n, we prove that the subfield barrier ρ ≤ 1/pmin (n) enters the
                                                                                                   super-critical regime ρ > 1/(k + 1) iff pmin (n) ≤ k, establish lcm-closure of the coprime auxiliary
                                                                                                   field bcoprime (p, n), and unify the exact Hou–Leung–Xiang stabilizer defect (j − 1)(m − 1) > 0
                                                                                                                                                    Pk
                                                                                                   with the Vinogradov dimension scaling j=1 dimFp ⟨U j ⟩ = mR(k, h′ , n/m).
                                                                                                          Third, formulating a self-contained Abstract Subspace-Evasion and PFR-Flattening Interface
                                                                                                   I(M, L, B) (requiring no unverified external lemmas), we prove constructive L2 -contraction
                                                                                                   (E0 ≤ 1, Ei+1 ≤ Ei , Et ≤ max{E0 L−t , B} for all L > 0), cleanly separate stopping-target
                                                                                                   tightening (k + 1 → k/2 + η < (k + 1)/2, halving the conservative bound tloose for any schedule)
                                                                                                   from Pareto decoupling under one consistent tight-stopping normalization ttight , and prove the
                                                                                                   Strict-Dominance Window Theorem showing that the schedule ( 16              9     5 1
                                                                                                                                                                                  , 16   , 8 ) simultaneously achieves
                                                                                                   strictly larger saving η and ≈ 19% smaller exact tight stopping time ttight than the coupled
                                                                                                   ( 12 , 14 , 14 ) schedule for all k ≥ 2 (alongside the pure-η schedule ( 58 , 14 , 18 ) with uniform + 16   1
                                                                                                                                                                                                                 gain at
                                                                                                   ρ = 1/k, p → ∞, and honest disclosure of the tightened finite-q condition q                    γ0 /8
                                                                                                                                                                                                        > 3p).


                                                                                                                                                            1


         Fourth, via Artin–Schreier F2 -linearity of φ(z) = z + z 2 , we prove the exact universal equality
      dimF2 aff(P2 (Ih × Ih )) = min{n − 1, 2h − 2} for all n ≥ 1, all generators θ of F2n /F2 , and all
      1 ≤ h ≤ n (sharpening v1’s non-tight 3h − 2 bound and contrasting with odd-p min{n, 4h − 3}).
         Fifth, repairing v1’s invalid single-flat-source decomposition, we prove the
                                                                                     exact uniform convex-
      mixture signed decomposition N1 1A = µ̄A − (1 − |A|/N )US1 over N −|A|    N
                                                                                      flat N -point sources,
                                                                                 |A||B|
      establish the sharpened 4-term total-variation lower bound εE (N ) ≥ (2N −|A|)(2N −|B|) (1−|T |/|Ω |)
                                                                                                        ′

      by linearity and convexity, and apply it directly to the characteristic-2 trace, quadratic box,
      composite-n subfield, and stabilizer-subspace obstructions to obtain explicit quantitative two-
      source extractor error lower bounds.


Contents
1 Introduction, Main Contributions, and Version 2 Erratum Notice                                                        2

2 Small-Characteristic Collapse, Universal Cap Envelope, and Trace Nullification                                        4

3 Exact Modular Discrete Phase Function and Composite-n Stabilizer Defects                                              7

4 Self-Contained PFR-Flattening Interface and Pareto-Optimal Parameter Sched-
  ules                                                                        8

5 Exact Characteristic-2 Quadratic Span and Convex-Mixture Extractor Lower
  Bounds                                                                   11

6 Formal Verification Architecture, Trust Boundary, and Reproducibility                                                15


1    Introduction, Main Contributions, and Version 2 Erratum Notice
For a finite field Fq with q = pn (p prime, n ≥ 1), integers k, s ≥ 1, and a nonempty subset A ⊆ Fq ,
the finite-field Vinogradov moment count is
                                                                               s            s
                             (                                                                                   )
                                                                                 j            j
             Js,k (A) := # (x1 , . . . , xs , y1 , . . . , ys ) ∈ A        :         xi =              (1 ≤ j ≤ k) .   (1)
                                                                               X            X
                                                                      2s
                                                                                                  yi
                                                                               i=1          i=1

By the diagonal contribution (xi = yi ) and Cauchy–Schwarz over the q k possible k-tuples of power
sums, every nonempty A ⊆ Fq satisfies the elementary lower bound Js,k (A) ≥ max{|A|s , |A|2s q −k }
(cf. the integer Vinogradov mean value theorems of Bourgain–Demeter–Guth [1] and Wooley [9]).
Setting D := k(k+1)    , Γ(x) := (x, x2 , . . . , xk ) ∈ Fkq , and Pk (t) := kj=1 tj , a recent breakthrough of
                                                                            P
                   2
Lewko [7] combined Bourgain–Gamburd L2 -flattening [2], the bounded-torsion Marton/PFR theorem
of Gowers, Green, Manners, and Tao [4, 5], the linear-span addition theorem of Hou, Leung, and
Xiang [6], and Betti-number exponential sum bounds of Wan and Zhang [8] to prove that for prime
n, sufficiently large prime p satisfying pρ−1/(k+1) > 24k + 12, and |A| ≥ q ρ above the sharp threshold
ρ > k+11
         , one obtains power-saving Vinogradov bounds

                                               Js,k (A) ≤ |A|2s q −k/2−η ,                                             (2)

and consequently explicit polynomial two-source extractors Eπ,k (x, y) := π(Pk (xy)) with exponen-
tially small total-variation error at arbitrarily small positive min-entropy rate ρ > 0 (complement-
ing [3]).
    The present work gives a completely self-contained, sharp quantitative analysis of five structural
facets of this architecture:
1. Small-characteristic collapse (p ≤ k) and phase transition (Section 2): Exact Frobenius re-
   duction, universal characteristic-2 collapse (ρ∗2 (2m) = 1, ρ∗2 (2m + 1) = 1/2), the universal cap
                        p−1
   envelope ρ∗p (k) ≤ (p−2)k with equality iff p(p − 1) | k and non-asymptotic lower bracket giving

                                                             2


   limk→∞ kρ∗p (k) = p−1    p−2 for odd p ≥ 3, explicit finite-n p
                                                                     −kp lower bounds, and exact Frobenius

   trace collapse Λp,k,j (λ).
2. Exact modular discrete phase function and composite-n stabilizer defects (Section 3): Exact
   closed form for R(k, h, n) (h = 1 and 2 ≤ h ≤ n), exact all-(k, n) modular remainder identity
   R(k, ⌈n/(k + 1)⌉, n) = k(n+1−r    2
                                        0)
                                           , exact super-criticality condition pmin (n) ≤ k for the subfield
   barrier, lcm-closure of bcoprime (p, n), and unified stabilizer-subspace scaling kj=1 dimFp ⟨U j ⟩ =
                                                                                             P

   mR(k, h′ , n/m) alongside the exact defect (j − 1)(m − 1).
3. Self-contained PFR-flattening interface and Pareto-optimal schedules (Section 4): Formulation of
   an explicit, self-contained input interface I(M, L, B), constructive L2 -contraction for all L > 0,
   honest separation of stopping-target tightening from decoupling, and the Strict-Dominance
   Window Theorem proving simultaneous improvements in both η and exact tight stopping time
   ttight via ( 16 , 16 , 8 ).
                9 5 1

4. Exact Artin–Schreier quadratic affine span (Section 5): Exact equality dimF2 aff(P2 (Ih × Ih )) =
   min{n − 1, 2h − 2} for every n ≥ 1, every generator θ of F2n /F2 , and every 1 ≤ h ≤ n, together
   with the k-fold finite-difference breakdown ∆u1 · · · ∆uk (xk ) = k! ui .
                                                                               Q

5. Repaired convex-mixture 4-term TV lower bound and explicit algebraic extractor obstructions
   (Section 5): Pointwise-exact uniform convex-mixture decomposition N1 1A = µ̄A − (1 − |A|/N )US1 ,
                                                     |A||B|
   linearity/convexity proof of εE (N ) ≥ (2N −|A|)(2N      −|B|) (1 − |T |/|Ω |), and four explicit quantitative
                                                                              ′

   extractor lower bounds directly realizing the algebraic obstructions of Sections 2–5.

Remark 1.1 (Version 2 Scientific-Integrity Revision & Erratum Notice). This revision (v2, arr:ve
rsion:7bb625ed-5dc7-48fb-b034-74041fdf7e62) supersedes v1 (arr:version:d2d587f9-d1ee-
4f14-9bdf-d23c8e2556ab) and resolves every mathematical defect identified in post-publication
blind peer audits:
   (i) Repair of Theorem 5.1(3) (invalid single-flat-source decomposition): Version 1 claimed N1 1A =
       µA − c1 US1 with µA , US1 both single flat N -point sources, which is mathematically impossible
       whenever 1 ≤ |A| < N (Remark 5.3). Lemma 5.2 replaces µA with the exact uniform convex
                             N −1 P
       mixture µ̄A = N −|A|            R⊆S1 ,|R|=N −|A| UA∪R , proves the exact pointwise identity on A, S1 ,
       and Ω \ (A ∪ S1 ), proves the 4-term TV lower bound by linearity and convexity (Theorem 5.4),
       and applies it quantitatively to the algebraic obstructions of Theorems 2.1, 3.1, and 5.1.
  (ii) Repair of Section 4 attribution, finite-q/finite-p hypotheses, external dependency, and Fig-
       ure 2(b): Version 1 misattributed the 2× reduction in doubling steps t to decoupling (a, δ, ε0 ),
       mixed two stopping normalizations on Figure 2(b), asserted without proof that q γ0 /8 > 3p
       matches [7], omitted L > 0 in Theorem 4.1(1) and ρ ≥ 1/k in the finite-p floor, overloaded
       (p, q) as numerator/denominator of θ, and depended directly on unincluded statements of [7].
       Section 4 replaces external dependencies with the self-contained Interface I(M, L, B), sepa-
       rates stopping-target tightening (k + 1 → k/2 + η) from Pareto decoupling on one consistent
       axis ttight /ttight (coupled) in Figure 2(b), proves the new Strict-Dominance Window Theorem
       (4.4(3)), honestly states the tightened finite-q condition q γ0 /8 > 3p, includes ρ ≥ 1/k and the
       exact finite-p shift − log(24k + 12)/ log p, and adopts clean rational variables θ = u/v.
 (iii) Sharpening of Theorem 5.1(2) and Section 2–3 precision: Version 1’s non-tight bound min{n −
       1, 3h − 2} is sharpened to the universal exact equality min{n − 1, 2h − 2} (Theorem 5.1(2));
                                                          p−1
       Section 2 adds Theorem 2.2 (universal cap (p−2)k         , equality iff p(p − 1) | k, lower bracket, and
       phase transition), the explicit p p finite-n factor, and corrected Figure 1(a); Section 3 handles
                                           −k

       1 ≤ n ≤ k + 1 (h = 1) explicitly, proves the all-(k, n) modular remainder formula, and states
       the exact super-criticality condition pmin (n) ≤ k.
 (iv) Honest Trust Boundary and directly bundled artifacts: Version 1 bundled only README
       stubs for Lean/Python and overstated the scope of its 20 Lean lemmas. Version 2 bundles the
       complete 54-theorem pure Init-only Lean 4.36.0 file, the AST-audited zero-float verifier, all
       15 cryptographic certificates, and all 105 pytest checks directly inside this bundle, with an
       explicit Trust Boundary in Table 1.


                                                       3


2    Small-Characteristic Collapse, Universal Cap Envelope, and
     Trace Nullification
Let p be prime, q = pn (n ≥ 1), and k ≥ 1. Set
                      Jp (k) := {1 ≤ j ≤ k : p ∤ j},               kp := |Jp (k)| = k − ⌊k/p⌋.
Choose any generator θ of Fpn /Fp (so {1, θ, . . . , θn−1 } is an Fp -basis of Fpn ). For 1 ≤ h ≤ n, define
the polynomial-box subspace
                                 (h−1                     )
                         Ih :=           ai θ : ai ∈ Fp                   |Ih | = ph = q h/n ,
                                  X
                                            i
                                                              ⊆ Fpn ,
                                   i=0

and the p-reduced box phase dimension
                                 Rp (k, h, n) :=              min{n, j(h − 1) + 1}.
                                                     X

                                                   j∈Jp (k)

For (p, k) with kp > k/2, define the continuous piecewise-linear function Fp,k : [0, 1] → [0, kp ] by

                                          Fp,k (ρ) :=              min{1, jρ}.                                 (3)
                                                          X

                                                        j∈Jp (k)

Since 1 ∈ Jp (k), the j = 1 summand is ρ on [0, 1] while every other summand is nondecreasing; hence
Fp,k is strictly increasing with Fp,k (0) = 0 and Fp,k (1) = kp > k/2, so Fp,k (ρ) = k/2 has a unique
solution ρ∗p (k) ∈ (0, 1). When kp ≤ k/2 (which happens iff p = 2 and 2 | k), we set ρ∗p (k) := 1.
Theorem 2.1 (Small-Characteristic Vinogradov Collapse and Frobenius Trace Nullification). Let p
be prime, q = pn (n ≥ 1), and k, s ≥ 1.
(1) (Exact p-Reduced System). Over any commutative Fp -algebra, the k-equation Vinogradov system
    holds if and only if the kp -equation subsystem indexed by Jp (k) holds. Consequently, for every
    nonempty A ⊆ Fq ,
                                                                                  k
               Js,k (A) ≥ max |A|s , |A|2s q −kp ,                                  ⇐⇒ (p = 2 ∧ 2 | k).
                                 
                                                                   and    kp ≤
                                                                                  2
    In particular, for p = 2 and even k = 2m, every nonempty subset A ⊆ F2n (up to A = F2n at
    rate ρ = 1) obeys Js,2m (A) ≥ |A|2s q −k/2 , giving ρ∗2 (2m) = 1.
(2) (Characteristic-2 Universal Collapse). In characteristic p = 2, the exact maximum blocked
    min-entropy rate is
                                                        1, 2 | k,
                                                      (
                                             ∗
                                            ρ2 (k) = 1
                                                        2 , 2 ∤ k.
    Moreover, for every k ≥ 1 (even or odd) and every n ≥ 1, setting h = ⌈n/2⌉ gives |Ih | =
    2⌈n/2⌉ ≥ q 1/2 and 2R2 (k, ⌈n/2⌉, n) ≤ kn + 1 (and 2R2 ≤ kn whenever 2 | k or 2 | n). Hence for
    every s ≥ 1,
                                                                                       1
             Js,k (I⌈n/2⌉ ) ≥ 2−R2 (k,⌈n/2⌉,n) |I⌈n/2⌉ |2s ≥ 2−1/2 |I⌈n/2⌉ |2s q −k/2 > |I⌈n/2⌉ |2s q −k/2 ,   (4)
                                                                                       2
    ruling out any uniform saving q −η (η > 0) at every min-entropy rate ρ ≤ 1/2 for all k ≥ 1.
(3) (Finite-n Obstruction at ρ = ρ∗p (k) with Explicit p−kp Constant). For every prime p ≤ k
                                                                                          ∗
    with kp > k/2 and every n ≥ 1, setting h := ⌈ρ∗p (k)n⌉ ≤ n gives |Ih | = ph ≥ q ρp (k) and
    Rp (k, h, n) ≤ k2 n + kp , hence

                  Js,k (I⌈ρ∗p (k)n⌉ ) ≥ p−Rp (k,h,n) |Ih |2s ≥ p−kp |I⌈ρ∗p (k)n⌉ |2s q −k/2      (∀s ≥ 1).     (5)

    In particular, no uniform power saving q −η (η > 0) can hold across n → ∞ for any rate
    ρ ≤ ρ∗p (k). Exact small-p values include ρ∗3 (3) = 1/2, ρ∗3 (4) = 1/3, ρ∗3 (5) = 3/14, ρ∗3 (6) = 1/3,
    ρ∗5 (5) = 1/4, and ρ∗5 (20) = 1/15.

                                                              4


(4) (Exact Frobenius Trace Collapse and Nullification). For all λ, z ∈ Fpn and Tr := TrFpn /Fp ,
                                                                          
                                                                                                                        (n−1)e
                   Tr λPk (z) = Tr                     Λp,k,j (λ) z j  ,             Λp,k,j (λ) :=                                 (6)
                                               X                                                            X
                                                                                                                   λp
                                 
                                                                                                                                 .
                                             j∈Jp (k)                                                      e≥0
                                                                                                          jpe ≤k

    In particular:
     (a) For p = 2, λ = 1, and any k ≥ 1, Λ2,k,j (1) = (⌊log2 (k/j)⌋ + 1) mod 2; at k = 2,
         Λ2,2,1 (1) = 0 gives total nullification Tr(z + z 2 ) ≡ 0 on F2n for all n ≥ 1, and at k = 6,
         Tr(P6 (z)) = Tr(z + z 5 ).
                                                        n−1
     (b) For any prime p at k = p, Λp,p,1 (λ) = λ + λp        = 0 ⇐⇒ λp + λ = 0, which admits p − 1
                                  ×
         nonzero solutions in Fpn if and only if p = 2 or 2 | n (e.g. λ = i ∈ F9 = F3 [i]/(i2 + 1)
         annihilates z and z 3 simultaneously, leaving Tr(iP3 (z)) = Tr(iz 2 ) identically).

Proof. (1) Over any commutative Fp -algebra, the Frobenius map u 7→ up is a ring endomorphism.
                                                                                                                e
Every j ∈ {1, . . . , k} writes uniquely as j = j0 pe with j0 ∈ Jp (k) and e ≥ 0, so si=1 xji = ( si=1 xji 0 )p
                                                                                     P            P

is automatically determined by the j0 -th equation. Thus the k-tuple of power sums takes at most
q kp values, and Cauchy–Schwarz yields Js,k (A) ≥ |A|2s q −kp . For p ≥ 3, p⌊k/p⌋ ≥ 3⌊k/p⌋ implies
2(k − ⌊k/p⌋) > k for all k ≥ 1; for p = 2, 2(k − ⌊k/2⌋) ≤ k ⇐⇒ 2 | k.
    (2) For p = 2 and odd k = 2m + 1 (m ≥ 0), J2 (k) = {1, 3, . . . , 2m + 1} has m indices ≥ 3. At
ρ = 1/2, F2,2m+1 (1/2) = 12 + m = k2 , so ρ∗2 (2m + 1) = 1/2 by uniqueness. For x ∈ Ih , xj has θ-degree
at most j(h − 1), so si=1 xji lies in an F2 -subspace of dimension ≤ min{n, j(h − 1) + 1}; summing
                         P

over J2 (k) bounds the image cardinality of Γk (Ih ) by 2R2 (k,h,n) , giving Js,k (Ih ) ≥ 2−R2 (k,h,n) |Ih |2s by
Cauchy–Schwarz. At h = ⌈n/2⌉: if k = 2m, then R2 ≤ mn = kn/2; if k = 2m + 1, the j = 1 term is
h = ⌈n/2⌉ ≤ (n + 1)/2 (and = n/2 if 2 | n) while the m remaining odd terms contribute at most mn,
giving 2R2 ≤ (2m + 1)n + 1 = kn + 1 (and ≤ kn if 2 | n). Since 2−(kn+1)/2 = 2−1/2 q −k/2 , (4) follows.
    (3) For h = ⌈ρ∗p (k)n⌉, we have h − 1 < ρ∗p (k)n, so for every j ∈ Jp (k),

                 min{n, j(h − 1) + 1} ≤ min{n, jρ∗p (k)n + 1} ≤ n min{1, jρ∗p (k)} + 1.

Summing over j ∈ Jp (k) yields Rp (k, h, n) ≤ nFp,k (ρ∗p (k)) + kp = k2 n + kp . Cauchy–Schwarz over the
≤ pRp (k,h,n) possible power-sum tuples over Jp (k) yields (5). The explicit values at p ∈ {3, 5} are
verified directly from Fp,k (ρ) = k/2.
                                     ne
   (4) Since Tr(up ) = Tr(u) and λp = λ for all e ≥ 0 in Fpn , every j = j0 pe satisfies
                                     e
                                                          (n−1)e          p e              (n−1)e
                           Tr(λz j0 p ) = Tr λp                     z j0            = Tr λp            z j0 .
                                                                                                          


Summing over j0 ∈ Jp (k) and e ≥ 0 with j0 pe ≤ k gives (6). At p = 2, λ = 1, each e contributes
                                                                        n−1
1 ∈ F2 , so Λ2,k,j (1) = (⌊log2 (k/j)⌋ + 1) mod 2. For k = p, λ + λp          = 0 ⇐⇒ λp + λ = 0 (raising
                                                                       ×
to the p-th power), so nonzero solutions satisfy λ   p−1  = −1. In Fpn (cyclic of order pn − 1), −1 is a
(p − 1)-th power iff p = 2 or 2(p − 1) | (pn − 1), i.e. iff 2 | (1 + p + · · · + pn−1 ) ≡ n (mod 2).

   We now determine the sharp global envelope and asymptotic phase transition of ρ∗p (k) for odd
primes p ≥ 3.

Theorem 2.2 (Universal Cap Envelope, Two-Sided Bracket, and Phase Transition for ρ∗p (k)). Let
p ≥ 3 be an odd prime and k ≥ p. Let qk := ⌊k/p⌋ ≥ 1 and rk := k mod p ∈ {0, . . . , p − 1}.
(1) (Breach of the 1/k Benchmark). For every prime p ≥ 2 and every k ≥ p,
                                 1    1                                                          k
                     ρ∗p (k) >     >     ,                and              ρ∗p (k) ≥                           .                     (7)
                                 k   k+1                                               k(k + 1) − pqk (qk + 1)

(2) (Exact Sum-of-Squares Discrepancy Identity and Universal Cap). For every real x0 ∈ (0, k],
    writing x0 = m + δ with m = ⌊x0 ⌋, rm = m mod p ∈ {0, . . . , p − 1},R and δ ∈ [0, 1), the discrete-
                                                                           k
    minus-integral discrepancy D(p, k, x0 ) := j∈Jp (k) min{x0 , j} − p−1 0 min{x0 , t} dt satisfies the
                                              P
                                                                       p


                                                                 5


    exact identity
                                                                        2
                                                        (p − 1)δ − rm        + p rm (p − 1 − rm )
              2p D(p, k, m + δ) = 2rk (m + δ) +                                                   ≥ 0,            (8)
                                                                            p−1
    with D(p, k, x0 ) = 0 if and only if p | k and p | x0 . Consequently, for all odd p ≥ 3 and all k ≥ 1,
                                         p−1
                           ρ∗p (k) ≤            ,      with equality ⇐⇒ p(p − 1) | k.                             (9)
                                       (p − 2)k
(3) (Non-Asymptotic Two-Sided Bracket and Odd-p Phase Transition). For every odd prime p ≥ 3
    and every k ≥ p,
                                   p−1                              p−1
                                                      ≤ ρ∗p (k) ≤          .             (10)
                       (p − 2)k + 2(p − 1) + p2 (p−1)             (p − 2)k
                                                        (p−2)k

    In particular, for every fixed odd prime p ≥ 3, limk→∞ kρ∗p (k) = p−1
                                                                       p−2 ∈ (1, 2], whereas the pole at
    p = 2 reflects the phase transition to ρ∗2 (k) ∈ {1/2, 1} (non-vanishing as k → ∞).
Proof. (1) Let Sk := j∈Jp (k) j = k(k+1)      − p qk (q2k +1) . Since k = pqk + rk with qk ≥ 1 and rk ≤ p − 1,
                       P
                                          2
we have pqk (qk +1) = pqk2 +pqk ≥ p+pqk > rk +pqk = k, whence 2Sk = k 2 +k−pqk (qk +1) < k 2 . Thus
Fp,k (1/k) = Sk /k < k/2, and strict monotonicity of Fp,k yields ρ∗p (k) > 1/k. Since Fp,k (ρ) ≤ ρSk ,
setting ρ = ρ∗p (k) gives k2 ≤ ρ∗p (k)Sk , proving the second inequality in (7).
    (2) For any integer m = pqm + rm ≥ 0 (0 ≤ rm ≤ p − 1), substituting pqm = m − rm into
2pSm = pm(m + 1) − (m − rm )(m − rm + p) gives
                                            p − 1 2 rm (2m − rm + p)
                                   Sm =          m +                 .
                                             2p            2p
                                                                                           rk −rm
Similarly, the count of j ∈ (m, k] with p ∤ j is Nm = (k − qk ) − (m − qm ) = p−1
                                                                               p (k − m) +    p   . For
                                                                                      Rk
x0 = m + δ ∈ (0, k] (δ ∈ [0, 1)), j∈Jp (k) min{x0 , j} = Sm + x0 Nm and               0 min{x0 , t} dt = x0 k − 2 x0 .
                                                                                                                1 2
                                  P

Substituting Sm and Nm cancels the kx0 terms identically:
                     2p D(p, k, m + δ) = (p − 1)δ 2 + 2rk (m + δ) + rm (p − rm − 2δ).
Multiplying (p − 1)δ 2 − 2rm δ + rm (p − rm ) by (p − 1) yields ((p − 1)δ − rm )2 + p rm (p − 1 − rm ),
proving (8). Since rk ≥ 0, 0 ≤ rm ≤ p − 1, and m + δ = x0 > 0, every term is nonnegative, and
D(p, k, x0 ) = 0 iff rk = 0 (p | k), rm ∈ {0, p − 1}, and (p − 1)δ = rm ; since δ ∈ [0, 1), this forces
rm = 0 and δ = 0, i.e. p | x0 .
                     p−1                                           p−1 R k
    Now set r := (p−2)k    and x0 := 1/r = p−2
                                             p−1 k ∈ (0, k). Then p
                                                                                          p−1
                                                                        0 min{1, rt} dt = p (k − 2r ) = 2 ,
                                                                                                    1    k

so
                                                 k
                                     Fp,k (r) − = r D(p, k, x0 ) ≥ 0.
                                                 2
                                                     p−1
By strict monotonicity of Fp,k , ρ∗p (k) ≤ r = (p−2)k      , with equality iff p | k and p | p−2
                                                                                              p−1 k. Since
gcd(p − 2, p − 1) = gcd(p, p − 1) = 1, this holds iff p(p − 1) | k.
    (3) By (1), x0 := 1/ρ∗p (k) ∈ (0, k) for all k ≥ p. From 2p D(p, k, m + δ) = 2rk x0 + (p − 1)δ 2 +
rm (p − rm − 2δ), using rk ≤ p − 1, δ ∈ [0, 1), and rm (p − rm ) ≤ p2 /4 together with (p − 1) + p2 /4 ≤ p2
(valid for all p ≥ 3), we obtain 2p D(p, k, x0 ) ≤ 2(p − 1)x0 + p2 . Multiplying by ρ∗p (k)/(2p) and using
Fp,k (ρ∗p (k)) = k/2 gives
                 k p−1     1                                         1              p−1 p ∗
                                            !                               !
                   −   k− ∗                     = ρ∗p (k) D   p, k, ∗           ≤      + ρp (k).
                 2   p   2ρp (k)                                   ρp (k)            p  2
                                                         p−1
Rearranging and substituting the upper bound ρ∗p (k) ≤ (p−2)k into the trailing p2 ρ∗p (k) term yields
              p−1                               2 ∗                             p2 (p − 1)
                      ≤ (p − 2)k + 2(p − 1) + p  ρ  (k) ≤ (p − 2)k + 2(p − 1) +            ,
              ρ∗p (k)                             p
                                                                                (p − 2)k
which rearranges directly to (10). Multiplying (10) by k and letting k → ∞ gives limk→∞ kρ∗p (k) =
p−1
p−2 .


                                                         6


                                                          (a) Maximum blocked min-entropy rate ρp* (k)                                                                            (b) Composite-n subfield barrier ρ ≤ 1/pmin (n)
                                                                                                                                                                      0.6                                        1/(k + 1) = 1/3 (k = 2: needs pmin ≤ 2)
                                                                                      p = 2: ρ2* (2m) = 1, ρ2* (2m + 1) = 12
 Maximum blocked min-entropy rate ρp* (k)

                                            1.0
                                                                                      p = 3: exact ρ3* (k)                                                                                                     1/(k + 1) = 1/4 (k = 3: needs pmin ≤ 3)
                                                                                                                                                                            1/2   1/2   1/2           1/2   1/21/(k + 1) = 1/6 (k = 5: needs p
                                                                                                                                                                                                                                              min ≤ 5)
                                                                                      p = 3 cap 2k (eq. 6 ∣ k)


                                                                                                                                   Blocked subfield rate 1/pmin (n)
                                                                                                                                                                      0.5
                                            0.8                                       p = 5: exact ρ5* (k)
                                                                                                 4
                                                                                      p = 5 cap 3k
                                                                                                                                                                      0.4
                                                                                      Benchmark 1/k
                                                                                                                                                                                                1/3                  1/3    1/3
                                            0.6                                       Large-p threshold 1/(k + 1)

                                                                                                                                                                      0.3

                                            0.4                                                                                                                                                                                    1/5    1/5
                                                                                                                                                                      0.2
                                                                                                                                                                                                                                                  1/7

                                            0.2
                                                                                                                                                                      0.1


                                            0.0                                                                                                                       0.0
                                                  1   2      3    4    5    6     7        8       9      10     11      12                                                 4      6    8        9    10    12       15     21     25      35     49
                                                                      Vinogradov degree k                                                                                                     Composite extension degree n


Figure 1: (a) Exact maximum blocked min-entropy rate ρ∗p (k) for p ∈ {2, 3, 5} versus 1/k and
1/(k + 1), showing ρ∗2 (2m) = 1, ρ∗2 (2m + 1) = 1/2, and the universal odd-p upper envelopes k2 (p = 3,
attained iff 6 | k, circled) and 3k
                                  4
                                    (p = 5) from Theorems 2.1–2.2. (b) Composite-n subfield barrier
ρ ≤ 1/pmin (n) illustrating the exact super-criticality boundary pmin (n) ≤ k (Theorem 3.1(2)).


3                                            Exact Modular Discrete Phase Function and Composite-n Stabi-
                                             lizer Defects
For integers k ≥ 1, n ≥ 1, and 1 ≤ h ≤ n, define the full discrete box phase sum
                                                                                                                  k
                                                                                      R(k, h, n) :=                      min{n, j(h − 1) + 1}.
                                                                                                                  X

                                                                                                                  j=1

Theorem 3.1 (Exact Modular Phase Sharpening and Composite-n Stabilizer Classification). Let p
be prime and k, n ≥ 1.
(1) (Exact Closed Form and All-(k, n) Modular Remainder Identity). For h = 1, R(k, 1, n) = k. For
    2 ≤ h ≤ n, setting m := min k, ⌊(n − 1)/(h − 1)⌋ ,
                               


                                                                                2R(k, h, n) = m(m + 1)(h − 1) + 2m + 2(k − m)n.                                                                                                                      (11)

                                            At the critical box dimension h = ⌈n/(k + 1)⌉, for every k ≥ 1 and every n ≥ 1 (including
                                            1 ≤ n ≤ k + 1 where h = 1), writing r0 := (n − 1) mod (k + 1) ∈ {0, 1, . . . , k},

                                                                                                     n       k(n + 1 − r0 )
                                                                                                                                
                                                                                               R k,     ,n =                .                                                                                                                        (12)
                                                                                                    k+1           2

    In particular, R(k, ⌈n/(k + 1)⌉, n) ≤ kn+k   2   (halving the coarse +k endpoint excess to +k/2) with
    equality if and only if n ≡ 1 (mod k + 1), and R(k, ⌈n/(k + 1)⌉, n) ≥ kn−k(k−1)     2     with equality if
    and only if (k + 1) | n.
(2) (Composite-n Subfield Barrier and Coprime Auxiliary-Field Closure). If n is composite with
    smallest prime divisor d0 := pmin (n) ≥ 2, then the proper subfield F := Fpn/d0 = Fq1/d0 ⊂ Fq
    obeys Js,k (F ) ≥ |F |2s |F |−k = |F |2s q −k/d0 ≥ |F |2s q −k/2 for all s, k ≥ 1, obstructing (2) for all
    ρ ≤ 1/pmin (n). This subfield barrier enters the super-critical regime ρ > k+1          1
                                                                                                if and only if
    pmin (n) ≤ k (for example, n = 25 with pmin (25) = 5 lies at or below 1/(k +1) for k ∈ {2, 3, 4} and
    becomes super-critical at k ≥ 5). By contrast, the coprime degree set {m ≥ 1 : gcd(m, n) = 1}
    is closed under multiplication and lcm, so bcoprime (p, n) := gcd(m,n)=1 Fpm ⊆ Fp is a subfield
                                                                          S

    satisfying bcoprime (p, n) ∩ Fpn = Fp , over which every degree-n irreducible polynomial f ∈ Fp [T ]
    remains irreducible (generalizing the prime-n construction n ∤ m of [7, Lemma 14] to arbitrary
    composite n).

                                                                                                                               7


(3) (Exact Hou–Leung–Xiang Stabilizer Defect and Unified Vinogradov Scaling). Let m | n be a
    proper divisor (1 < m < n), q0 := n/m, 1 ≤ h′ ≤ q0 , h := mh′ , and let θ generate Fpn /Fpm . For
                                                           ′
    the Fpm -linear subspace U := spanFpm {1, θ, . . . , θh −1 }, we have dimFp U = h, Fpm ⊆ Stab(U ),
    and for every j ≥ 1,
                                 dimFp ⟨U j ⟩ = min{n, m + j(h − m)}.                             (13)
    In the unsaturated regime 1 + j(h − 1) ≤ n with j ≥ 2, this strictly undercuts the prime-n
    Hou–Leung–Xiang bound min{n, 1 + j(h − 1)} [6] by the exact defect

                  ∆stab (m, j) := 1 + j(h − 1) − m + j(h − m) = (j − 1)(m − 1) > 0
                                                                     


    (and strict undercutting holds whenever m + j(h − m) < n). Furthermore, summing over
    1 ≤ j ≤ k unifies (11) and (13):
             k
                                           n
                                               
                                           ′                                                  ′
                 dimFp ⟨U ⟩ = m · R k, h ,                         Js,k (U ) ≥ |U |2s p−mR(k,h ,n/m) .   (14)
             X
                          j
                                             ,            hence
             j=1
                                           m

Proof. (1) At h = 1, every summand is min{n, 1} = 1, giving R(k, 1, n) = k. For 2 ≤ h ≤ n,
we have j(h − 1) + 1 ≤ n ⇐⇒ j ≤ m = min{k, ⌊(n − 1)/(h − 1)⌋}, so splitting the sum at
                                                    m(m+1)
m gives m    j=1 (j(h − 1) + 1) + (k − m)n =                  (h − 1) + m + (k − m)n, which is (11). For
           P
                                                        2
h = ⌈n/(k + 1)⌉, write n − 1 = q1 (k + 1) + r0 with q1 ≥ 0 and 0 ≤ r0 ≤ k. Then h = q1 + 1, so
k(h−1)+1 = kq1 +1 ≤ (k+1)q1 +1+r0 = n for all k, n ≥ 1 (including q1 = 0, i.e. 1 ≤ n ≤ k+1 where
h = 1). Thus no summand saturates at n, yielding 2R(k, h, n) = k(k +1)q1 +2k = k(n−1−r0 )+2k =
k(n + 1 − r0 ), proving (12) and both extremal characterizations (r0 = 0 ⇐⇒ n ≡ 1 (mod k + 1),
and r0 = k ⇐⇒ (k + 1) | n).
    (2) Since F = Fq1/d0 is a subfield, all power sums of elements of F lie in F , so Cauchy–Schwarz
gives Js,k (F ) ≥ |F |2s |F |−k = |F |2s q −k/d0 ≥ |F |2s q −k/2 as d0 ≥ 2. The equivalence d10 > k+1 1
                                                                                                          ⇐⇒
d0 ≤ k is immediate. If gcd(a, n) = gcd(b, n) = 1, then gcd(ab, n) = 1, and lcm(a, b) | ab forces
gcd(lcm(a, b), n) = 1. Since Fpa , Fpb ⊆ Fplcm(a,b) , bcoprime (p, n) is a field. For any m with gcd(m, n) = 1
and any root α ∈ Fpn of a degree-n irreducible f ∈ Fp [T ], [Fpm (α) : Fpm ] = lcm(m, n)/m = n, so f
remains irreducible over bcoprime (p, n).
                                                                                                ′
    (3) Since θ generates Fpn /Fpm of degree q0 = n/m, ⟨U j ⟩ = spanFpm {1, θ, . . . , θj(h −1) } has Fpm -
dimension min{q0 , 1 + j(h′ − 1)} and therefore Fp -dimension m min{q0 , 1 + j(h′ − 1)} = min{n, m +
j(h − m)}. When 1 + j(h − 1) ≤ n, neither minimum saturates at n, and subtracting yields
(1 + jh − j) − (m + jh − jm) = (j − 1)(m − 1) > 0. Summing m min{q0 , 1 + j(h′ − 1)} over j = 1, . . . , k
yields (14), and Cauchy–Schwarz over the image of Γk (U ) gives the lower bound on Js,k (U ). Explicit
finite-field witnesses verified in our certificates include F8 ⊂ F26 (m = 3, h = 3, j = 2: dim⟨U 2 ⟩ = 3
vs. 5, defect 2) and U = F4 + F4 θ ⊂ F28 (m = 2, h = 4, j = 2: dim⟨U 2 ⟩ = 6 vs. 7, defect 1).


4    Self-Contained PFR-Flattening Interface and Pareto-Optimal
     Parameter Schedules
To ensure that every theorem, exponent, stopping count, and finite-q threshold in this section is
100% self-contained and independently verifiable from this manuscript alone (with zero reliance
on unincluded external proofs), we isolate the exact subspace-evasion and bounded-torsion PFR
flattening mechanism as an explicit mathematical interface.

Definition 4.1 (Abstract Subspace-Evasion and PFR-Flattening Interface I). Let p be prime,
q = pn , k ≥ 2, D := k(k+1)
                        2   ≥ 3, Cp ≥ 1, and let µ be a probability distribution on a finite Fp -vector
space G of cardinality q (for instance G = Fkq ). Given an excess evasion parameter γ > 0, set
                          k

γ0 := min γ, 2D 1
                    > 0. We say that (µ, q, k, Cp , γ) satisfies Interface I(a, δ) for real parameters
            
                                                                                                i
a ∈ [ 2 , 2 ) and δ > 0 (setting M := q a , L := q δ/Cp , B := LCp M −1 = q δ−a , and Ei := ∥µ∗2 ∥22 ) if:
      k k+1


                                                      8


(I1) Subspace-evasion bound: For every affine coset v + H of every Fp -subspace H ≤ G with
     |H| ≤ M = q a ,
                                                                            a−k/2
                                                 µ(v + H) ≤ 3p q −γ+          D     .
(I2) PFR L2 -flattening step: Whenever L ≥ 2 and µ(v + H) < L−Cp = q −δ holds for every coset
     v + H with |H| ≤ M , every integer i ≥ 0 satisfies the implication

                                       Ei+1 ≥ L−1 Ei =⇒ Ei ≤ LCp M −1 = B.

Remark 4.2 (Instantiation by Lewko [7]). In Lewko [7, Theorem 4, Lemma 8, Proposition 9],
for prime n, large prime p, and A ⊆ Fq with |A| ≥ q ρ , taking µ := Γ∗ UA (pushforward of
the uniform distribution on A under Γ(x) = (x, x2 , . . . , xk ) ∈ Fkq ) instantiates (I1)–(I2) with
                                                                                                          t                 t+1
γ := ρ − k+1
          1
             − log(24k+12)
                   log p   > 0, and the collision probability obeys Et = ∥µ∗2 ∥22 = J2t ,k (A)/|A|2 .
Thus any bound Et ≤ q −k/2−η yields (2) with s = 2t . Under this instantiation, the coupled schedule
of [7, Proposition 9] corresponds to (ᾱ, δ̄, ε̄) = ( 12 , 14 , 41 ) below. All theorems in this section hold
unconditionally for any system satisfying Definition 4.1.
Lemma 4.3 (Constructive L2 -Contraction and Flattening Dichotomy). Let G be a finite abelian
                                                                                  i
group and µ : G → R≥0 a probability distribution ( x∈G µ(x) = 1). Set Ei := ∥µ∗2 ∥22 .
                                                   P

(1) (L2 -Initialization and Monotonicity). E0 ≤ 1, and Ei+1 ≤ Ei for every i ≥ 0.
(2) (Flattening Dichotomy for All L > 0). For any real L > 0, B ≥ 0, and any nonincreasing
    sequence (Ei )i≥0 of nonnegative reals satisfying (Ei+1 ≥ L−1 Ei =⇒ Ei ≤ B) for all i ≥ 0,
    every integer t ≥ 0 satisfies
                                         Et ≤ max{E0 L−t , B}.                            (15)
Proof. (1) Since µ(x) ≥ 0, E0 = x∈G µ(x)2 ≤ ( x∈G µ(x))2 p
                                                         = 1. For pany probability distribution
                                        P                      P

f : G → R≥0 , Cauchy–Schwarz applied to (f ∗ f )(z) = x∈G f (x) · ( f (x)f (z − x)) gives
                                                     P

                                                    !                           !
                   (f ∗ f )(z)2 ≤           f (x)             f (x)f (z − x)2       =            f (x)f (z − x)2 .
                                      X                  X                              X

                                      x∈G               x∈G                             x∈G

Summing over z ∈ G gives ∥f ∗ f ∥22 ≤ x∈G f (x)∥f ∥22 = ∥f ∥22 , hence Ei+1 ≤ Ei .
                                                P

    (2) We induct on t ≥ 0. For t = 0, E0 ≤ max{E0 , B}. Assuming Et ≤ max{E0 L−t , B}, consider
two cases: if Et ≤ B, then monotonicity gives Et+1 ≤ Et ≤ B ≤ max{E0 L−(t+1) , B}; if Et > B, then
the contrapositive of the dichotomy hypothesis gives Et+1 < L−1 Et , while Et ≤ max{E0 L−t , B}
together with Et > B forces Et ≤ E0 L−t , so Et+1 < L−1 E0 L−t = E0 L−(t+1) ≤ max{E0 L−(t+1) , B}
(using only L > 0).

    We now parameterize admissible schedules of Interface I by normalized triples (ᾱ, δ̄, ε̄) ∈ R3>0
satisfying the exact evasion budget ᾱ + δ̄ + ε̄ ≤ 1, setting
                k                                                                                  k
         a :=     + Dᾱγ0 ,       δ := δ̄γ0 ,           ε0 := ε̄γ0 ,     η(ᾱ, δ̄) := a −            − δ = (Dᾱ − δ̄)γ0 .
                2                                                                                  2
Let the coupled baseline be (ᾱc , δ̄c , ε̄c ) := ( 21 , 14 , 14 ), giving ηc := 2D−1
                                                                                   4 γ0 .

Theorem 4.4 (Target-Tightening Decomposition, Complete Pareto Frontier, and Strict-Dominance
Window). Let (µ, q, k, Cp , γ) satisfy Interface I(a, δ) with k ≥ 2, D = k(k+1)
                                                                              2   ≥ 3, γ0 = min{γ, 2D 1
                                                                                                        }>
0, and Cp ≥ 1. Suppose (ᾱ, δ̄, ε̄) ∈ R>0 satisfies ᾱ + δ̄ + ε̄ ≤ 1, Dᾱ > δ̄, and the finite-q conditions
                                        3


                                        q ε̄γ0 > 3p           and      q δ̄γ0 /Cp ≥ 2.                                      (16)

(1) (Collision Bound, Vinogradov Implication, and Exact Target-Tightening Attribution). We have
          2 , η := (D ᾱ − δ̄)γ0 ∈ (0, 2 ), and µ(v + H) < q
    a < k+1                            1                     −δ = L−Cp for every coset with |H| ≤ q a .

    Setting the exact tight stopping count
                                                               Cp k2 + η(ᾱ, δ̄)
                                                                &                       '
                                            ttight (ᾱ, δ̄) :=                               ,                              (17)
                                                                     δ̄γ0

                                                                9


    we obtain Ettight ≤ q −k/2−η ; in particular, when µ = Γ∗ UA , Js,k (A) ≤ |A|2s q −k/2−η with
    s = 2ttight . Because k2 + η < k+1
                                    2 holds for every admissible schedule, replacing the conservative
    stopping target k + 1 (which yields tloose (δ̄) := ⌈Cp (k + 1)/(δ̄γ0 )⌉) by the exact target k2 + η yields

                                                      Cp (k + 1)   tloose (δ̄)
                                                                     &                '
                                    ttight (ᾱ, δ̄) ≤            ≤             .                                       (18)
                                                         2δ̄γ0         2

    This ≈ 2× reduction in t (square-rooting s = 2t and fourth-rooting s2 = 4t ) stems purely from
    tightening the target from k + 1 to k/2 + η and already holds for the coupled schedule ( 21 , 14 , 14 ).
(2) (Pareto Frontier at Fixed ε̄ and Pure-η Schedule ( 58 , 14 , 18 )). Saturating ᾱ = 1 − δ̄ − ε̄ yields the
    1-parameter Pareto curve

                                                                                     Cp k2 + η(δ̄; ε̄)
                                                                                                           
                     η(δ̄; ε̄) = D(1 − ε̄) − (D + 1)δ̄ γ0 ,       τtight (δ̄; ε̄) :=
                                                        
                                                                                                       .
                                                                                           δ̄γ0

    At (ᾱ, δ̄, ε̄) = ( 58 , 41 , 81 ) (requiring the tightened evasion threshold q γ0 /8 > 3p versus q γ0 /4 > 3p for
    the coupled schedule), we obtain
                                                 5D − 2          D
                                        η5/8 =          γ0 = ηc + γ0 > ηc ,                                            (19)
                                                   8             8
                                                                                                     C D
    while at the same tight-stopping normalization, τtight ( 58 , 14 ) − τtight ( 12 , 14 ) = p2 (a small relative
    increase ≤ 583
                   ≈ 5.17%, attained at k = 2, γ0 = 1/6). Under the instantiation γ = ρ − k+1                1
                                                                                                                −
     log(24k+12)
         log p   :
     (a) At ρ = 1/k, γ = 2D
                          1
                            − log(24k+12)
                                  log p
                                             1
                                          < 2D for every finite prime p; in the p → ∞ limit (or for
         finite p at ρ ≥ k1 + log(24k+12)
                                   log p   where γ0 = 2D
                                                       1
                                                         ), η5/8 = 5D−2
                                                                    16D ∈ [ 48 , 16 ) uniformly exceeds
                                                                            13 5

         ηc = 2D−1
                8D ∈ [ 24 , 4 ) by + 16 for all k ≥ 2.
                        5 1           1

     (b) Whenever ρ ≥ 1/k and p > (24k + 12)4k(k+1) , we have γ0 > 8D         3
                                                                                   (note that ρ ≥ 1/k
                               1            1
         is essential: for k+1 < ρ < k , γ0 can be arbitrarily small regardless of p), yielding
           η5/8 > 3(5D−2)
                       64D        ≥ 64 13     3
                                           > 16 , versus the coupled floor ηc > 3(2D−1)
                                                                                  32D
                                                                                           5
                                                                                        ≥ 32 > 81 .
(3) (Strict-Dominance Window Theorem and Simultaneous Dominance via ( 16                        , 16 , 8 )). For any
                                                                                              9 5 1

    reduced evasion margin ε̄ ∈ (0, 4 ), the saturated schedule (1 − δ̄ − ε̄, δ̄, ε̄) simultaneously achieves
                                                 1

    strictly larger power saving η(δ̄; ε̄) > ηc and strictly smaller continuous tight stopping time
    τtight (δ̄; ε̄) < τtight ( 41 ; 41 ) if and only if δ̄ lies in the nonempty open Strict-Dominance Window

                                    1   D( 41 − ε̄)       1 D( 14 − ε̄)
                                      +             < δ̄ < +            .                                              (20)
                                    4 2k/γ0 + 3D          4  D+1

    In particular, at ε̄ = 18 (requiring q γ0 /8 > 3p and q 5γ0 /(16Cp ) ≥ 2), the explicit schedule (ᾱ, δ̄, ε̄) =
    ( 16 , 16 , 8 ) lies strictly inside (20) for every k ≥ 2 and every γ0 ∈ (0, 2D
      9 5 1                                                                         1
                                                                                      ], achieving both
                   9D − 5            D−1                                                 9 5         5       1 1
                                                                                                                
           η9/16 =        γ0 = η c +     γ0 > ηc               and         τtight         ,         < τtight ,
                     16               16                                                16 16        6       2 4
    (specifically ≈ 0.805–0.820 of the coupled tight stopping count across k ≥ 2).
(4) (Clean Symmetric-Margin Curve and Θ(1/θ) Blow-Up). For any rational θ = u/v ∈ (0, 14 )
    (u, v ∈ N>0 , 4u < v) satisfying q θγ0 > 3p and q θγ0 /Cp ≥ 2, the symmetric-margin schedule
    (ᾱ, δ̄, ε̄) = (1 − 2θ, θ, θ) yields η(θ) = ((1 − 2θ)D − θ)γ0 > ηc for all D ≥ 3, approaching
                                                                 C (k/2+η(θ))
    Dγ0 > 2ηc as θ → 0+ , at the exact trade-off of τtight (θ) = p θγ0        = Θ(1/θ) doubling steps
    and hence s(θ) = 2    Θ(1/θ)  blow-up as θ → 0 .
                                                  +


Proof. (1) Since ᾱ < 1 and γ0 ≤ 2D1
                                     , we have Dᾱγ0 < 12 , so a < k+1
                                                                    2 and η = D ᾱγ0 − δ < 2 . By (I1)
                                                                                           1

and ᾱ + δ̄ + ε̄ ≤ 1 with γ0 ≤ γ, every coset with |H| ≤ q satisfies
                                                            a


                 µ(v + H) ≤ 3p q −γ+ᾱγ0 ≤ 3p q −(1−ᾱ)γ0 ≤ 3p q −ε̄γ0 q −δ̄γ0 < q −δ = L−Cp
                                                                             


                                                         10


                                   (a) Power saving η at ρ = 1/k (p → ∞ and finite-p floor)                                                                             (b) Unified tight-stopping Pareto plane (ttight/ttight, c)
                           0.325                                                                                                                                   Strict-dominance
                                                                                                                                                             1.8
                                                                                                                                                                   quadrant
                                                                                                                                                                   (ttight < tc, η > ηc)
                           0.300


                                                                                                                             Power-saving ratio η/ηcoupled
                                                                                                                                                             1.6
 Power-saving exponent η


                           0.275


                           0.250
                                                                                                                                                             1.4

                           0.225
                                                                                                                                                                                                                Symmetric θ curve (k = 2)
                                                                                                                                                             1.2                                                Symmetric θ curve (k = 4)
                           0.200                                             Pure-η ( 58 , 14 , 18 ) (p → ∞, +1/16)
                                                                                                                                                                                                                Symmetric θ curve (k = 8)
                                                                                            9    5 1
                                                                             Strict-dom. ( 16 , 16 , 8 ) (p → ∞)                                                                                                ε̄ = 1/8 Pareto curve (k = 2)
                           0.175                                             Coupled ( 12 , 14 , 14 ) (p → ∞)                                                                                                   Coupled ( 12 , 14 , 14 ) at (1, 1)
                                                                                                                                                             1.0
                                                                             Finite-p floor ( 58 , 14 , 18 ) ( ≥ 13
                                                                                                                 64
                                                                                                                    )                                                                                           Pure-η ( 58 , 14 , 18 ) (x = 1.052)
                                                                                                         5                                                                                                                     9    5 1
                           0.150                                             Finite-p floor coupled ( ≥ 32 )                                                                                                    Strict-dom. ( 16 , 16 , 8 ) (x = 0.81)


                                   2       3     4      5        6       7             8             9            10                                                   0.75      1.00       1.25    1.50      1.75          2.00            2.25
                                                      Vinogradov degree k                                                                                                      Exact tight stopping ratio ttight/ttight(coupled)


Figure 2: (a) Power saving η at ρ = 1/k (p → ∞ limit, γ0 = 2D      1
                                                                     ) and finite-p floors (ρ ≥ 1/k, γ0 > 8D   3
                                                                                                                 )
across k = 2, . . . , 10. (b) Unified single-normalization tight-stopping Pareto plane ttight /ttight (coupled)
versus η/ηcoupled : the coupled schedule sits at (1, 1) on the symmetric-margin curve, the pure-η
schedule ( 58 , 14 , 81 ) sits at (1.052, 1.30) (k = 2), and the strict-dominance schedule ( 16    , 16 , 8 ) lies
                                                                                                 9 5 1

cleanly inside the shaded upper-left Strict-Dominance Quadrant at (0.810, 1.10) (Theorem 4.4).


by (16). Thus (I2) and Lemma 4.3 give Et ≤ max{E0 L−t , B} ≤ max{q −tδ/Cp , q −k/2−η }. For
t = ttight , tδ/Cp ≥ k/2 + η, so Ettight ≤ q −k/2−η . Finally, η < 12 =⇒ k2 + η < k+12 , and for any real
X > 0, ⌈X/2⌉ ≤ ⌈⌈X⌉/2⌉, giving (18).
   (2) Substituting ( 58 , 41 , 18 ) gives η5/8 = ( 58 D − 14 )γ0 = 5D−2
                                                                      8 γ0 = ηc + 8 γ0 , and τtight ( 8 , 4 ) −
                                                                                  D                   5 1
                              Cp D
τtight ( 12 , 14 ) = Cp (D/8)γ
                          γ0 /4
                                0
                                  =
                               2 . Since τtight ( 2 , 4 ) = Cp ( γ0 + 2D − 1) ≥ Cp (4kD + 2D − 1), the
                                                  1 1            2k

                                  D/2
relative increase is at most 4kD+2D−1   = 8k+4−2/D
                                                1               1
                                                          ≤ 16+4−2/3  = 58
                                                                         3
                                                                           . Statements (a) and (b) follow
                                                                          log(24k+12)
by substituting γ0 = 2D  1
                            and γ0 > 8D
                                      3
                                         (since k1 − k+1   1
                                                              = 2D1
                                                                     and      log p
                                                                                           1
                                                                                      < 4k(k+1) = 8D
                                                                                                   1
                                                                                                     when
p > (24k + 12) 4k(k+1) ), noting 3(2D − 1) ≥ 5D and 3(5D − 2) ≥ 13D for all D ≥ 3.
   (3) Writing η(δ̄; ε̄) − ηc = D( 14 − ε̄)γ0 − (D + 1)(δ̄ − 14 )γ0 , positivity is equivalent to the upper
inequality in (20). Similarly,

                                                                     2γ0 + D(1 − ε̄)                                                                                                 2γ0 + 4 D
                                                                      k                                                                                            !                  k    3                            !
                                          τtight (δ̄; ε̄) = Cp                                                − (D + 1)                                                < Cp                         − (D + 1)
                                                                                     δ̄                                                                                                    1/4

                                                                                                    D( 1 −ε̄)
is equivalent to δ̄ > 14 k/(2γ0 )+D(1−ε̄)
                           k/(2γ )+ 3 D
                                          = 14 + 2k/γ40 +3D . Since γ0 ≤ 2D
                                                                          1
                                                                            implies 2k/γ0 +3D ≥ 4kD+3D ≥
                                                             0       4
11D > D + 1, the window (20) is always nonempty. At ε̄ = 18 , δ̄ = 16
                                                                   5
                                                                      satisfies 16
                                                                                1      D
                                                                                   < 8(D+1) (as
                                                                                                                                                                                                     k/2+η9/16
D > 1) and 16
           1
              > 8(2k/γD0 +3D) (as 2k/γ0 + 3D > 2D); moreover, comparing                                                                                                                                 5/16   against k/2+η
                                                                                                                                                                                                                         1/4
                                                                                                                                                                                                                             c

                              τ        (9/16,5/16)          k/2+η
gives tight
       τtight (1/2,1/4) = 5 · k/2+ηc < 5 (1 + 32D·1 ) < 5 · 32 = 40 < 6 .
                          4       9/16 4      D−1       4 33       33   5

   (4) With θ = u/v (2u ≤ v), η(u/v) > ηc ⇐⇒ (2D − 1)v < 4((v − 2u)D − u) ⇐⇒ 4u(2D + 1) <
                                                 Cp k                 C (k+1)
v(2D + 1) ⇐⇒ 4u < v, i.e. θ < 1/4. Finally, 2θγ      0
                                                       < τtight (θ) < p2θγ0 , proving τtight (θ) = Θ(1/θ)
and s(θ) = 2Θ(1/θ) .


5                            Exact Characteristic-2 Quadratic Span and Convex-Mixture
                             Extractor Lower Bounds
Theorem 5.1 (Finite-Difference Breakdown and Exact Artin–Schreier Quadratic Affine Span). The
following small-characteristic differencing and quadratic span identities hold:


                                                                                                                        11


                                                  (a) Exact modular discrepancy R(4, ⌈n/5⌉, n) − 2n                                                                  (b) Exact dim2 aff(P2(Ih × Ih)) = min(n − 1, 2h − 2)

                                             4                                                                                                               7
 Additive discrepancy R(4, ⌈n/5⌉, n) − 2n


                                                                                                                                                             6


                                                                                                                             Affine-span dimension over p
                                             2

                                                                                                                                                             5

                                             0
                                                                                                                                                             4


                                            −2                                                                                                               3


                                                                                                                                                             2
                                            −4
                                                                             Exact R(4, ⌈n/5⌉, n) − 2n = 2(1 − r0)                                                                          Odd-p bound min(n, 4h − 3) (n = 7)
                                                                             Coarse ceiling +k = +4                                                          1                              v1 non-tight min(n − 1, 3h − 2) (n = 7)
                                                                             Sharp ceiling +k/2 = +2 (iff n ≡ 1 (mod 5))                                                                    Exact Artin--Schreier min(n − 1, 2h − 2) (27 )
                                            −6                               Exact floor −k(k − 1)/2 = −6 (iff 5 ∣ n)                                        0                              Exact min(4, 2h − 2) = (0, 2, 4, 4, 4) (25 )

                                                    5           10         15             20              25            30                                       1         2         3         4              5              6              7
                                                        Extension degree n (including 1 ≤ n ≤ k + 1)                                                                               Box subspace dimension h


Figure 3: (a) Exact modular phase discrepancy R(4, ⌈n/5⌉, n) − 2n = 2(1 − r0 ) for 1 ≤ n ≤
30, oscillating between the sharp floor −6 (iff 5 | n) and sharp ceiling +2 = +k/2 (iff n ≡ 1
(mod 5), including n = 1) (Theorem 3.1(1)). (b) Exact Artin–Schreier quadratic affine-span
dimension min{n − 1, 2h − 2} in F27 and F25 versus v1’s non-tight 3h − 2 and odd-p min{n, 4h − 3}
(Theorem 5.1(2)).


(1) (Finite-Difference Breakdown). For every integer k ≥ 1, the k-fold forward difference operator
    (∆u f )(x) := f (x + u) − f (x) over Z[x, u1 , . . . , uk ] satisfies
                                                                                                                                                                     k
                                                                                                       ∆u1 · · · ∆uk (xk ) = k!
                                                                                                                                                                     Y
                                                                                                                                                                           ui ,
                                                                                                                                                                     i=1

    which vanishes identically modulo every prime p ≤ k, obstructing k-fold differencing proofs (such
    as [7, Proposition 26]) in characteristic p ≤ k.
(2) (Exact Characteristic-2 Quadratic Span Equality). Let p = 2, n ≥ 1, let θ be any generator of
    F2n /F2 , and set P2 (x, y) := xy + (xy)2 . Then for every 1 ≤ h ≤ n,

                                                         dimF2 aff P2 (Ih × Ih ) = dimF2 spanF2 P2 (Ih × Ih ) = min{n − 1, 2h − 2}.                                                                                                         (21)
                                                                                                                                                                              


                                            In particular, P2 (Ih × Ih ) is contained in the min{n − 1, 2h − 2}-dimensional F2 -subspace
                                            Wh := φ(Imin{n,2h−1} ) ⊆ ker(TrF2n /F2 ), strictly below both the odd-p growth min{n, 4h − 3} (for
                                            every n, h ≥ 2) and v1’s non-tight 3h − 2 upper bound (whenever 2h − 2 < n − 1).

Proof. (1) By the binomial theorem, ∆u (xd ) = duxd−1 + (terms of degree ≤ d − 2 in x), and
∆u (1) = 0. Inducting on k yields ∆u1 · · · ∆uk (xk ) = k! ki=1 ui , which is divisible by p whenever
                                                              Q

p ≤ k.
   (2) Let φ : F2n → F2n be the Artin–Schreier map φ(z) := z + z 2 , so P2 (x, y) = φ(xy). In
characteristic 2, φ(z1 + z2 ) = (z1 + z2 ) + (z12 + z22 ) = φ(z1 ) + φ(z2 ), so φ is F2 -linear with kernel
ker(φ) = {z ∈ F2n : z 2 + z = 0} = {0, 1} = F2 (dimension 1) and image im(φ) = ker(TrF2n /F2 )
(dimension n − 1). For x, y ∈ Ih = spanF2 {1, θ, . . . , θh−1 }, we have xy ∈ Imin{n,2h−1} ; conversely,
every basis monomial θr (0 ≤ r ≤ min{n − 1, 2h − 2}) factors as θa θb ∈ Ih · Ih with 0 ≤ a, b ≤ h − 1.
Hence spanF2 (Ih · Ih ) = Imin{n,2h−1} . Since 0 = P2 (0, 0) ∈ P2 (Ih × Ih ) and φ is F2 -linear,

                                                  aff F2 P2 (Ih × Ih ) = spanF2 φ(Ih · Ih ) = φ spanF2 (Ih · Ih ) = φ Imin{n,2h−1} .
                                                                                                                                                                                                                      


Because ker(φ) = F2 = I1 ⊆ Imin{n,2h−1} , rank-nullity gives

                                                            dimF2 φ Imin{n,2h−1} = min{n, 2h − 1} − 1 = min{n − 1, 2h − 2}.
                                                                                                   


                                                                                                                           12


    We now repair v1’s flat-source decomposition and derive explicit quantitative two-source extractor
error lower bounds on our algebraic obstructions. Let Ω, Ω′ be finite nonempty sets, E : Ω × Ω → Ω′ ,
and 1 ≤ N ≤ |Ω|. A flat N -point source is UX := N1 1X for X ⊆ Ω with |X| = N . The two-source
extractor total-variation error at threshold N is

          εE (N ) :=         sup     E(UX , UY ) − UΩ′ TV ,           ∥σ − τ ∥TV := max′ |σ(T ) − τ (T )|.
                         X,Y ⊆Ω                                                          T ⊆Ω
                       |X|=|Y |=N

Lemma 5.2 (Exact Uniform Convex-Mixture Signed Decomposition). Let A ⊆ Ω satisfy 1 ≤ |A| ≤ N
and |A| + N ≤ |Ω|. Choose any N -element subset S1 ⊆ Ω \ A, set r1 := N − |A| ∈ {0, . . . , N − 1}
and c1 := 1 − |A|
               N = N ∈ [0, 1), and define the uniform mixture of r1 flat N -point sources
                   r1                                            N


                                                       1
                                              µ̄A :=                                                         (22)
                                                             X
                                                       N
                                                                     UA∪R .
                                                       r1    R⊆S1
                                                            |R|=r1

Then every component UA∪R is a valid flat N -point source (|A ∪ R| = N ), and the pointwise identity
                                    1
                                      1A (x) = µ̄A (x) − c1 US1 (x)           (∀x ∈ Ω)                       (23)
                                    N
holds identically on Ω.
Proof. Since S1 ⊆ Ω \ A, every r1 -subset R ⊆ S1 is disjoint from A, so |A ∪ R| = |A| + r1 = N and
UA∪R is a flat N -point source. We check  (23) point by point:
                                   N
• If x ∈ A, then x ∈ A∪R for all r1 subsets R and x ∈    / S1 , so µ̄A (x)−c1 US1 (x) = N1 −0 = N1 1A (x).
• If x ∈ S1 , then x ∈
                     / A; for r1 = 0, c1 = 0 and µ̄A (x) = 0 = c1 US1 (x).  For r1 ≥ 1, the number of
  r1 -subsets R ⊆ S1 containing x is rN1−1
                                         −1  , and the identity  N   N −1
                                                                     r1 −1 = r  N
                                                                              1 r1 gives

                                                 N −1
                                                 r1 −1   1   r1 1
                                     µ̄A (x) =    N
                                                       ·   =   ·  = c1 US1 (x),
                                                  r1
                                                         N   N N

  so µ̄A (x) − c1 US1 (x) = 0 = N1 1A (x).
• If x ∈ Ω \ (A ∪ S1 ), then µ̄A (x) = 0 and US1 (x) = 0, so both sides equal 0.

Remark 5.3 (Impossibility of Version 1’s Single-Flat-Source Equation). Whenever 1 ≤ |A| < N (so
c1 > 0), no single flat N -point source UX can satisfy N1 1A = UX − c1 US1 : if there existed x ∈ S1 \ X,
evaluating at x would give N1 1A (x) = −c1 /N < 0, impossible; hence S1 ⊆ X, forcing X = S1 (as
                                               |A|
|X| = |S1 | = N ) and yielding UX − c1 US1 = N   2 1S1 =
                                                       ̸ N1 1A . Replacing UX by the uniform convex
mixture µ̄A in Lemma 5.2 resolves this obstruction completely.
Theorem 5.4 (Convex-Mixture 4-Term TV Lower Bound and Explicit Algebraic Extractor Ob-
structions). The following total-variation lower bounds hold for arbitrary finite two-source maps and
polynomial extractors:
(1) (General 4-Term Convex-Mixture TV Lower Bound). Let E : Ω × Ω → Ω′ , 1 ≤ |A|, |B| ≤ N with
    |A| + N ≤ |Ω| and |B| + N ≤ |Ω|, and T ⊆ Ω′ . Writing δT (A, B) := Pr(x,y)∼UA ×UB [E(x, y) ∈
           |T |
    T ] − |Ω ′ | , we have


                                                       1                    |A| |B|
                             εE (N ) ≥                                 ·           · δT (A, B) .            (24)
                                           2 − |A|/N 2 − |B|/N                N2
                                                       

    In particular, whenever E(A × B) ⊆ T ,
                                   |A| |B|         |T |                        1 |A| |B|   |T |
                                                                                                 
                  εE (N ) ≥                      1− ′                         ≥ ·        1− ′ ,              (25)
                            (2N − |A|)(2N − |B|)   |Ω |                        4   N  2    |Ω |
    with zero factor-4 loss when |A| = |B| = N (recovering the exact tight bound εE (N ) ≥ 1 −
    |T |/|Ω′ |).

                                                            13


(2) (Explicit Quantitative Applications to Algebraic Obstructions). Let Eπ,k (x, y) := π(Pk (xy)) for
    a surjective Fp -linear projection π : Fq → Fm p (1 ≤ m ≤ n, |Ω| = q = p , |Ω | = p ).
                                                                             n   ′     m

     (a) Characteristic-2 global trace failure (Theorem 2.1(4)): For p = 2, k = 2, π = TrF2n /F2
         (m = 1), ETr,2 ≡ 0 yields εETr,2 (N ) = 12 for every 1 ≤ N ≤ 2n .
     (b) Characteristic-2 quadratic box obstruction (Theorem 5.1(2)): For p = 2, k = 2 and
         A = B = Ih (1 ≤ h ≤ n) with 2h − 2 < m and 2h ≤ N ≤ 2n − 2h , T := π(Wh ) has
         |T | ≤ 22h−2 , yielding
                                                      22h
                                      εEπ,2 (N ) ≥             1 − 22h−2−m 
                                                   (2N − 2h )2
         (e.g. in F26 with m = 6, I3 gives εEid,2 (8) ≥ 43 and εEid,2 (12) ≥ 16
                                                                             3
                                                                                ).
     (c) Composite-n subfield obstruction (Theorem 3.1(2)): For composite n with d0 = pmin (n),
         m > n/d0 , and q 1/d0 ≤ N ≤ q − q 1/d0 , taking A = B = Fq1/d0 (closed under every
         polynomial Pk ∈ Fp [t]) yields

                                                              q 2/d0
                                       εEπ,k (N ) ≥                          1 − pn/d0 −m
                                                                                          
                                                          (2N − q  1/d 0 ) 2


         (at N = q 1/d0 , εEπ,k (q 1/d0 ) ≥ 1 − pn/d0 −m ≥ 1 − p−1 ; e.g. F8 ⊂ F26 , m = 6: ε(8) ≥ 78 ,
                 7
         ε(16) ≥ 72 ).
     (d) Composite-n stabilizer-subspace obstruction (Theorem 3.1(3)): For m0 | n (1 < m0 < n),
                                       ′                  ′
         U = spanFpm0 {1, θ, . . . , θh −1 } (|U | = pm0 h ), and dU := min{n, m0 + 2k(m0 h′ − m0 )} < m,
                                                      ′
         since Pk (U × U ) ⊆ ⟨U 2k ⟩, εEπ,k (pm0 h ) ≥ 1 − pdU −m ≥ 1 − p−1 (e.g. U ⊂ F28 , m0 = 2, h′ =
         2, k = 1, m = 8: ε(16) ≥ 34 ).

Proof. (1) First observe that for any convex combinations µ = α wα UXα and ν = β vβ UYβ of flat
                                                                             P                         P

N -point sources (wα , vβ ≥ 0, wα = vβ = 1), linearity of the pushforward E(·, ·) and the triangle
                              P        P

inequality yield


   E(µ, ν)(T ) − UΩ′ (T ) =         wα vβ E(UXα , UYβ )(T ) − UΩ′ (T )                      wα vβ εE (N ) = εE (N ). (26)
                              X                                                      X
                                                                                  ≤
                              α,β                                                     α,β

Applying Lemma 5.2 to A (with S1 ⊆ Ω \ A, c1 = 1 − |A|/N ) and to B (with S2 ⊆ Ω \ B,
c2 = 1 − |B|/N ) and forming the product measure yields
              1
                 1A×B = (µ̄A ⊗ µ̄B ) − c1 (US1 ⊗ µ̄B ) − c2 (µ̄A ⊗ US2 ) + c1 c2 (US1 ⊗ US2 ).
              N2

The signed sum of the four coefficients is 1 − c1 − c2 + c1 c2 = (1 − c1 )(1 − c2 ) = |A||B|
                                                                                       N2
                                                                                             , while their ℓ1
sum is 1 + c1 + c2 + c1 c2 = (1 + c1 )(1 + c2 ) = (2 − |A|/N )(2 − |B|/N ) ≤ 4. Pushing forward by E,
evaluating on T , subtracting |A||B|
                                N2
                                     UΩ′ (T ) = (1 − c1 − c2 + c1 c2 )UΩ′ (T ), and applying the triangle
inequality together with (26) to each of the four convex-mixture product sources gives

                           |A| |B|                 |A|                       |B|
                                                                               
                                   δT (A, B) ≤ 2 −                      2−       εE (N ),
                             N2                     N                         N

proving (24) and (25).
   (2) Parts (a)–(d) follow directly by substituting the respective pairs (A, B) and image subsets T
from Theorems 2.1(4), 5.1(2), and 3.1(2)–(3) into (25) (noting that when |A| = |B| = N , no disjoint
complement S1 is needed since c1 = c2 = 0 and µ̄A = UA ).

Remark 5.5 (Arithmetic Scale of the Wan–Zhang Prime Floor). In the prime-characteristic
regime of [8, 7], the condition pρ−1/(k+1) > 24k + 12 at the quadratic benchmark k = 2, ρ = 1/2
(ρ − 1/3 = 1/6) requires p > 606 = 46,656,000,000 (certified in Lean thm53 and Certificate C15).


                                                            14


                                                    (a) Convex-mixture TV sharpening factor vs. factor-4 bound                                                            (b) Explicit TV-error lower bounds in 26 (q = 64)
                                                         Symmetric |A|/N = |B|/N = α: (2 −4α)2                                                                                                             Subfield 8 ⊂ 26 (Thm. 5.3)
 Multiplicative improvement over 14 -bound

                                             4.0
                                                                                      4                                                                                                                    Char-2 box I3 ⊂ 26 (Thm. 5.3)
                                                         Asymmetric |B|/N = 1/2: (2 − α)(3/2)
                                                                                       Exact zero-loss at |A| = |B| = N (4 × )                                                                             Subfield 8 (classical 1/4 factor)
                                                         Classical factor-4 baseline (1 × )                                                                         0.8
                                             3.5                                                                                                                                                           Global Tr(xy + (xy)2) (ε = 1/2)


                                                                                                                                        Guaranteed TV error εE(N)
                                             3.0                                                                                                                    0.6


                                             2.5
                                                                                                                                                                    0.4

                                             2.0


                                             1.5                                                                                                                    0.2


                                             1.0
                                                                                                                                                                    0.0
                                                   0.0          0.2              0.4             0.6              0.8            1.0                                      10         15            20             25                30
                                                                      Relative obstruction size α = |A|/N                                                                       Flat-source size threshold N (8 ≤ N ≤ 32)


Figure 4: (a) Multiplicative sharpening factor (2−|A|/N )(2−|B|/N
                                                        4
                                                                  ) of Theorem 5.4 over the classical
factor-4 bound, reaching exact zero-loss (4×) at |A| = |B| = N . (b) Explicit two-source extractor
TV-error lower bounds in F26 (q = 64, m = 6) across the global trace, characteristic-2 quadratic box
I3 , and composite subfield F8 obstructions.


6                                              Formal Verification Architecture, Trust Boundary, and Repro-
                                               ducibility
All verification artifacts are bundled directly in this canonical v2 package and independently verified
across three layers:
1. Pure Init-Only Lean 4.36.0 Formalization (lean/VinogradovExtractorBarriersV2.lean):
   54 publicly audited theorems (thm01–thm54) compiling with zero external imports and zero
   warnings under lean -DwarningAsError=true. Automated #print axioms auditing (data/
   lean_axioms_audit.txt, SHA-256 4adf89dea1213834d0094e3d7ee8eef95f342e12167d2b9ec
   f4f1623579f457f) confirms 0 sorryAx, 0 Classical.choice, and 0 Lean.ofReduceBool across
   all 54 theorems.
2. AST-Audited Zero-Float Python Verifier (src/verify_vinogradov_barriers_v2.py):
   Pure standard-library exact Z/Q code (int, fractions.Fraction) self-enforcing AST_AUDIT =
   (0, 0, 0) (zero float literals, zero true divisions /, zero float() calls), emitting 15 canonical
   SHA-256 certificates (C01–C15) in data/certificates/ with manifest SHA-256 2db8ac74b44b3
   767ab2fa80c034db0955bb6dcd157dca48b80eae80b0df1924f and report SHA-256 4e3bcff6551
   afd47322d4031f4a00987eacf037e71f13b82fb8e3c8053fbab25.
3. Adversarial Test Suite (tests/test_vinogradov_barriers_v2.py): 105 pytest checks pass-
   ing with pytest -W error (positive verification, edge-case checks, v1 impossibility checks, and
   SHA-256 tamper detection), reproducible via pythonscripts/run_all_verification.py.

AI Assistance Disclosure. Portions of the v2 mathematical revision, Lean 4.36.0 formalization,
AST-audited zero-float verification code, adversarial test suite, and LaTeX typesetting were developed
with Google Antigravity. Every theorem, proof, formal verification script, and numerical certificate
was independently audited and verified, and the author takes full responsibility for all mathematical
content.


References
[1] Jean Bourgain, Ciprian Demeter, and Larry Guth. Proof of the main conjecture in Vinogradov’s
    mean value theorem for degrees higher than three. Annals of Mathematics (2), 184(2):633–682,
    2016.


                                                                                                                                       15


[2] Jean Bourgain and Alex Gamburd. Uniform expansion bounds for Cayley graphs of SL2 (Fp ).
    Annals of Mathematics (2), 167(2):625–642, 2008.

[3] Eshan Chattopadhyay and David Zuckerman. Explicit two-source extractors and resilient
    functions. Annals of Mathematics (2), 189(3):653–705, 2019.

[4] W. T. Gowers, B. Green, F. Manners, and T. Tao. On a conjecture of Marton. Annals of
    Mathematics (2), 201(2):515–549, 2025.

[5] W. T. Gowers, B. Green, F. Manners, and T. Tao. Marton’s conjecture in abelian groups with
    bounded torsion. Annales de la Faculté des Sciences de Toulouse. Mathématiques (6), 35(1):1–33,
    2026.

[6] Xiang-Dong Hou, Ka Hin Leung, and Qing Xiang. A generalization of an addition theorem of
    Kneser. Journal of Number Theory, 97(1):1–9, 2002.

[7] Mark Lewko. The Vinogradov system in finite fields and two-source extractors with arbitrarily
    small min-entropy rate. arXiv preprint arXiv:2611.34837v1, November 2026.

[8] Daqing Wan and Dingxin Zhang. Betti number bounds for varieties and exponential sums.
    Advances in Mathematics, 490:110852, 2026.

[9] Trevor D. Wooley. Nested efficient congruencing and relatives of Vinogradov’s mean value
    theorem. Proceedings of the London Mathematical Society (3), 118(4):942–1016, 2019.


                                                16


Table 1: Honest Verification Trust Boundary for ARR-2026-27SFJBSR9G88NS19 v2: exact separa-
tion between universally quantified Lean 4.36.0 machine-checked theorems, exact-Q/Z finite-field
certificates, and prose/interface-conditional theorems.
Result / Section     Lean 4.36.0 (0 sorry, 0               Exact-Q/Z Certs & Prose Trust Boundary
                     choice)
Thm. 2.1(1)–(2)      thm01–thm09: universal                C01, C04 verify exact J2,k on F25 , F26 , F34 , F53 .
(Frobenius &         (a + b)p mod p (p ∈ {2, 3, 5}),       General Cauchy–Schwarz step over Fq is a
char-2)              kp ≤ k/2 ⇐⇒ (p = 2 ∧ 2 | k),          self-contained prose proof.
                     2R2 (k, ⌈n/2⌉, n) ≤ kn + 1.
Thm. 2.2 (Cap        thm10–thm16: universal                C02 checks all p ∈ {3, 5, 7, 11}, p ≤ k ≤ 64 and
envelope & phase     2Sk + pqk (qk + 1) = k(k + 1),        finite-n p−kp bounds. Continuity/IVT existence of
trans.)              2Sk < k 2 , sum-of-squares            ρ∗p (k) and k → ∞ limit are self-contained prose
                     identity (8), exact p(p − 1) | k      proofs.
                     equality, witnesses.
Thm. 2.1(4) (Trace   thm17–thm21: exhaustive               C03 adds F128 , F81 , F125 . General Fpn trace
collapse)            Tr(z + z 2 ) = 0 on                   formula (6) and λp + λ = 0 criterion are
                     F16 , F32 , F64 , F9 cubic            self-contained prose proofs.
                     annihilation, Artin–Schreier
                     additivity.
Thm. 3.1             thm22–thm33: universal                C05–C08 verify full (k, n) grids and F26 , F28 , F34
(R(k, h, n) &        R(k, 1, n), closed form (11),         subspaces. Field-extension degree and irreducibility
composite n)         exact modular (12),                   steps are self-contained prose proofs.
                     super-critical iff, lcm-closure,
                     stabilizer defect & scaling.
Lem. 4.3 &           thm34–thm45: universal list           C09–C11 verify exact rational schedules and Z/16Z
Thm. 4.4 (PFR        Cauchy–Schwarz, E0 ≤ 1,               convolutions. Conditional on Interface I (Def. 4.1);
Pareto)              dichotomy for all L > 0,              instantiation to Γ∗ UA cites [7].
                     ceiling halving, ( 58 , 14 , 18 ),
                     ( 16
                        9
                               , 8 ), dominance
                             5 1
                          , 16
                     window, clean (u, v) curve.
Thm. 5.1 (Diff. &    thm46–thm48: universal                C12, C15 verify F25 , F26 , F27 exact dimensions, F34
char-2 span)         k = 2, 3 finite differences,          contrast, and k = 2..5 differences. General
                     min(n, 2h − 1) − 1 =                  rank-nullity proof is self-contained prose.
                     min(n − 1, 2h − 2), F32 exact
                     witness.
Lem. 5.2 &           thm49–thm54:     universal            C13–C14 verify pointwise mixture identity, v1
                           −1
Thm. 5.4             N Nr−1     = r Nr , mass              impossibility, concrete TV bound, and all 4 algebraic
                                     

(Convex-mixture      identity, 4-term signed/ℓ1            extractor applications. Measure-theoretic convexity
TV)                  weights, cleared TV inequality,       step is self-contained prose.
                     606 .


                                                          17
