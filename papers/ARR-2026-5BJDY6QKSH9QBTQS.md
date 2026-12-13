# Unconditional Modular Twirled-Petz Recovery, Split-Compatibility Dichotomy, and Factor-Choice Stability on Type III Split Inclusions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/](https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/ARR-2026-5BJDY6QKSH9QBTQS-v2.pdf](https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/ARR-2026-5BJDY6QKSH9QBTQS-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5BJDY6QKSH9QBTQS` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, algebraic quantum field theory, split inclusions, Type III von Neumann algebras, modular Petz recovery, Araki relative entropy, conditional mutual information, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.47/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265bjdy6qksh9qbtqs.v2](https://n2t.net/ark:/77985/a1arr20265bjdy6qksh9qbtqs.v2)

## How to Cite

> Lluis Eriksson (2026). Unconditional Modular Twirled-Petz Recovery, Split-Compatibility Dichotomy, and Factor-Choice Stability on Type III Split Inclusions. AIRR.SCIENCE, ARR-2026-5BJDY6QKSH9QBTQS (v2). https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/

```bibtex
@article{arr_2026_5bjdy6qksh9qbtqs,
  author  = {Lluis Eriksson},
  title   = {{Unconditional Modular Twirled-Petz Recovery, Split-Compatibility Dichotomy, and Factor-Choice Stability on Type III Split Inclusions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5BJDY6QKSH9QBTQS (v2)},
  url     = {https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQS/},
}
```

## Abstract

We resolve both open problems and remove the conditional recoverability assumption of Version 1 (ai.viXra:2601.0034) for the split-regularized conditional mutual information (CMI) and modular Petz recovery of normal faithful states on split inclusions of general (including Type III_1) von Neumann algebras. First, we establish a sharp split-compatibility dichotomy (Theorem 2.1): whenever the AB and ABC split isomorphisms are compatible (Phi_AB = Phi_ABC|_{A_AB}), as occurs canonically for any single Type I interpolating factor A_A subset N subset A_BC', the split CMI I^sp_omega(A:C|B) = S_{A_ABC}(omega_ABC || sigma^sp_ABC) - S_{A_AB}(omega_AB || sigma^sp_AB) is a single Araki relative-entropy data-processing difference and is unconditionally nonnegative. Conversely, when Phi_AB breaks compatibility, we prove an exact mismatch decomposition I^mis = I^sp - Delta_mis and establish the sharp finite-dimensional negativity bound -2 ln min(d_A,d_B) <= -Delta_mis <= 2 ln min(d_A,d_B) under Phi_AB-induced marginals (and unboundedness below under fixed original marginals). Second, we prove unconditionally Version 1's conditional recoverability assumption (Theorem 3.1): in Haagerup standard form, the Accardi-Cecchini sigma^sp-Petz dual and its modularly rotated family R^{[t]}_{iota,sigma^sp} = sigma^{sigma^sp_AB}_{t/2} o P_{iota,sigma^sp} o sigma^{sigma^sp_ABC}_{-t/2} factorize identically as id_{A_A} otimes R^{[t]}_{B->BC} with complete cancellation of omega_A, correcting a factor-of-2 modular-time typo (t vs. t/2) in Version 1. Combining this factorization with the general von Neumann algebra universal recovery theorem (JRSWW / Faulkner-Hollands) yields -ln F_B(omega_ABC, omega_tilde_ABC) <= -int beta_0(t) ln F_B(omega_ABC, omega_tilde^{[t]}_ABC) dt <= I^sp_omega(A:C|B) with beta_0(t) = (pi/4) sech^2(pi*t/2), and hence the sharpened unconditional purified-distance bound P(omega_ABC, omega_tilde_ABC) <= sqrt(1 - exp(-I^sp_omega(A:C|B))) <= sqrt(I^sp_omega(A:C|B)). Third, we settle the interpolating-factor stability problem (Lemma 4.1, Theorem 4.2): on A_A vee A_BC, the canonical split CMI and twirled recovery channel are strictly independent of the choice of interpolating Type I factor N; when A is thickened to N itself, we prove an exact Donald-Petz conditional-expectation CMI-drop identity I(N:C|B) - I(M:C|B) = D_BC - D_B >= 0 valid for arbitrary Type III_1 algebras A_B subset A_BC, deduce universal thickening monotonicity 0 <= I^sp(A_A:A_C|A_B) <= inf_{I(N:BC)<inf} I(N:A_C|A_B) for every hyperfinite A_A subset N via an explicit operator Cauchy-Schwarz entropy bound S_N(omega_N || omega_N o E_M) <= ln R + 2 max_r ln n_r, and prove asymptotically sharp Thompson-metric stability |I^{sigma_1} - I^{sigma_2}| <= 2*eta under e^{-eta} sigma_1 <= sigma_2 <= e^{eta} sigma_1. Fifteen finite algebraic and order-theoretic theorem cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/SplitModularRecovery.lean, 0 sorry, 0 warnings), corroborated by an AST-audited zero-float SymPy and 40-digit mpmath suite (artifacts/verify_zero_float.py) using exact closed-form spectral integration Omega/sinh(Omega) and a massive 1D Dirac/SSH free-fermion collar benchmark.

## Full Text

AIRR.SCIENCE · ARR-2026-5BJDY6QKSH9QBTQS v2 [Quantum Physics] 11 Dec 2026


        Unconditional Modular Twirled-Petz Recovery,
       Split-Compatibility Dichotomy, and Factor-Choice
              Stability on Type III Split Inclusions
                                                 Lluis Eriksson
                                  Independent Researcher, Östersund, Sweden
                                           editor@airr.science

        11 December 2026           (Version 2 ; supersedes ARR-2026-5BJDY6QKSH9QBTQS v1 /
                                          ai.viXra:2601.0034)


                                                     Abstract
             We resolve both open problems and remove the conditional recoverability assumption
         of Version 1 (ai.viXra:2601.0034) for the split-regularized conditional mutual information
         (CMI) and modular Petz recovery of normal faithful states on split inclusions of general
         (including Type III1 ) von Neumann algebras. First, we establish a sharp split-compatibility
         dichotomy (Theorem 2.1): whenever the AB and ABC split isomorphisms are compati-
         ble (ΦAB = ΦABC |AAB ), as occurs canonically for any single Type I interpolating factor
                                                                             sp                  sp
         AA ⊂ N ⊂ A′BC , the split CMI Iωsp (A : C | B) := SAABC (ωABC ∥σABC     ) − SAAB (ωAB ∥σAB ) is
         a single Araki relative-entropy data-processing difference and is unconditionally nonnegative.
         Conversely, when ΦAB = Φcan |AAB ◦ α breaks compatibility, we prove an exact mismatch
         decomposition Iωmis = Iωsp − ∆mis and establish the sharp finite-dimensional negativity bound
         −2 ln min(dA , dB ) ≤ Iωmis − Iωsp ≤ 2 ln min(dA , dB ) under ΦAB -induced marginals (and un-
         boundedness below under fixed original marginals), completely explaining the negative-CMI
         phenomenon of Version 1. Second, we prove unconditionally Version 1’s conditional re-
         coverability assumption (Theorem 3.1): in standard form, the Accardi–Cecchini σ sp -Petz
                                                      [t]       σ sp            σ sp
         dual and its modularly rotated family Rι,σsp = σt/2
                                                          AB
                                                             ◦ Pι,σsp ◦ σ−t/2
                                                                          ABC
                                                                              factorize identically
                     [t]
         as idAA ⊗RB→BC with complete cancellation of ωA , correcting a factor-of-2 modular-time
         typo (t vs. t/2) in Version 1. Combining this factorization with the general von Neu-
         mann algebra universal recovery theorem (Junge–Renner–Sutter–Wilde–Winter and Faulkner–
                                                                                  [t]
         Hollands) yields − ln FB (ωABC , ω   eABC ) ≤ − R β0 (t) ln FB (ωABC , ω
                                                                                eABC ) dt ≤ Iωsp (A : C | B)
                                                         R

         with β0 (t) = π4 sech2 (πt/2), and hence the sharpened unconditional purified-distance bound
                              p           sp
                   eABC ) ≤ 1 − e−Iω (A:C|B) ≤ Iωsp (A : C | B). Third, we settle the interpolating-
         P (ωABC , ω
                                                     p

         factor stability problem (Theorem 4.2): on the additive algebra AA ∨ ABC , the canonical
         split CMI and twirled recovery channel are strictly independent of the choice of interpolating
         Type I factor N ; when A is thickened to N itself, we prove an exact Donald–Petz conditional-
         expectation CMI-drop identity Iω (N : C | B) − Iω (M : C | B) = DBC − DB ≥ 0 valid for
         arbitrary Type III1 algebras AB ⊂ ABC , deduce universal thickening monotonicity 0 ≤ Iωsp (AA :
         AC | AB ) ≤ Iω (N : AC | AB ) for every hyperfinite AA ⊂ N via an explicit operator Cauchy–
         Schwarz entropy bound SN (ωN ∥ωN ◦ Ek ) ≤ ln R + 2 maxr ln nr , and prove sharp Thompson-
         metric stability |Iω,σ
                             sp
                                 1
                                      sp
                                   − Iω,σ2
                                           | ≤ 2η under e−η σ1 ≤ σ2 ≤ eη σ1 . Fifteen finite algebraic and
         order-theoretic theorem cores are machine-checked in standalone zero-Mathlib Lean 4.36.0
         (artifacts/SplitModularRecovery.lean, zero sorry, zero warnings), corroborated by an
         AST-audited zero-float SymPy and 40-digit mpmath suite (artifacts/verify_zero_float.py)
         including a massive 1D Dirac/SSH free-fermion collar benchmark.


                                                            1


1     Introduction and Summary of Version 2 Upgrades
In finite-dimensional quantum information theory, the Fawzi–Renner inequality [11] and its
universal rotated-Petz strengthening by Junge, Renner, Sutter, Wilde, and Winter (JRSWW) [15]
establish that small conditional mutual information (CMI) I(A : C | B) guarantees approximate
state reconstruction of ρABC from its marginal ρAB by a universal recovery channel acting only on
B → BC. In continuum algebraic quantum field theory (AQFT), however, local observable algebras
A(O) ⊂ B(H) attached to bounded spacetime regions are generically Type III1 factors [13, 21],
where neither tracial density matrices nor finite von Neumann entropies exist.
    Version 1 of this work (ARR-2026-5BJDY6QKSH9QBTQS v1 / ai.viXra:2601.0034) formulated
a minimal dictionary importing the “collar ⇒ Markovness ⇒ recovery” paradigm into AQFT via
three ingredients: the Doplicher–Longo split property [8, 6], Araki relative entropy [3, 4], and the
modular twirled Petz channel [1, 18, 15]. However, Version 1 left three foundational gaps open:

 (1) Conditional recoverability: Version 1 postulated the Fawzi–Renner/JRSWW bound − ln FB (ωABC , ω
                                                                                                   e ABC ) ≤
     IωN (A : C | B) as an unproved assumption (Assumption 4.1), after correcting√an initial
     factor-of-2 convention error between squared Bures fidelity FB and root fidelity FB .
 (2) Negative CMI and split dependence: Version 1 observed empirically that rotating the A|B-
     layer identification independently of the A|BC-layer identification produces negative values
     of IωN (A : C | B), leaving nonnegativity as an uncharacterized “good-split-data” regime and
     leaving stability under changing the interpolating Type I factor N open.
 (3) Modular-time     scaling in the twirled Petz channel: Version 1’s heuristic formula wrote
       β0 (t) σtφB ◦ Rmod       φBC
                       B→BC ◦ σ−t dt with β0 (t) = 4 sech (πt/2), omitting the factor 1/2 in the
                                                    π    2
     R

     modular flow parameter t/2 required by Stein–Hirschman complex interpolation on the strip
     0 ≤ Re z ≤ 1.

    The present Version 2 closes all three gaps completely and rigorously:

    • Theorem 2.1 (Split-Compatibility Dichotomy & Sharp Negativity Bound): We
      prove that nonnegativity is governed precisely by split compatibility ΦAB = ΦABC |AAB , which
      holds automatically for the canonical split isomorphism Φcan : AA ∨ ABC −
                                                                                     ∼
                                                                                     → AA ⊗ ¯ ABC
      induced by any single interpolating Type I factor AA ⊂ N ⊂ A′BC . Under incompatibility
      ΦAB = Φcan |AAB ◦ α, we prove the exact decomposition Iωmis = Iωsp − ∆mis and establish the
      sharp universal bounds |∆mis | ≤ 2 ln min(dA , dB ) (attained identically on maximally entan-
      gled rotations of product states) under ΦAB -induced marginals, while showing unboundedness
      below (−∞) under fixed original marginals.
    • Theorem 3.1 (Unconditional Type III Modular Twirled-Petz Recovery): Using
                                                                                  sp
      Haagerup standard form, we prove that for the compatible product reference σABC = (ωA ⊗
                                                                                       [t]     σ sp
      ωBC )◦Φcan , the Accardi–Cecchini dual Pι,σsp and its modularly rotated family Rι,σsp = σt/2
                                                                                                 AB
                                                                                                    ◦
                σ sp                                 [t]
      Pι,σsp ◦ σ−t/2
                 ABC
                     factorize identically as idAA ⊗RB→BC with exact cancellation of ωA . Invoking
      the general von Neumann algebra universal recovery theorem (JRSWW [15], Faulkner–
      Hollands–Swingle–Wang [10, 9], Gao–Wilde [12]), we prove Version 1’s Assumption 4.1
      unconditionally for arbitrary Type III1 local algebras, establish the p exact t/2 modular-
                                                                                       sp
      time
      q     normalization, and sharpen Theorem 4.3 to P (ωABC , ω e ABC ) ≤ 1 − e−Iω (A:C|B) ≤
         Iωsp (A : C | B).
    • Theorem 4.2 (Strict N -Invariance, Donald–Petz Thickening Monotonicity, and
      Thompson-Metric Stability): We prove that on AA ∨ ABC , Φcan , Iωsp (A : C | B),
      and Rtw
            B→BC are strictly independent of which interpolating Type I factor N witnesses
      the split property. When A is instead thickened to the Type I factor N (bridging to


                                                 2


 Aspect                Version 1 (ai.viXra:2601.0034)           Version 2 (Present Manuscript)

 Recoverability        Assumed (Assumption 4.1); factor-2       Proved unconditionally for general Type III split
 bound                 fixed in v1 rev.                         inclusions (Theorem 3.1(b)).
 Modular      flow     Heuristic σtφB ◦ R ◦ σ−t
                                             φBC
                                                 (off by fac-            ωB
                                                                Exact σt/2           ωBC
                                                                             ◦ P ◦ σ−t/2 with β0 (t) = π4 sech2 (πt/2)
 time                  tor 2).                                  and exact ωA cancellation (Theorem 3.1(a)).
 Nonnegativity of      Uncharacterized “good-split-data”        Exact compatibility dichotomy + sharp bound
 IN                    regime; negative demo.                   −2 ln min(dA , dB ) (Theorem 2.1).
 N -choice stability   Open problem (Section 9).                Strict N -invariance on AA ∨ ABC , Donald–Petz
                                                                thickening monotonicity I sp ≤ I(N : C | B), and
                                                                sharp 2η Thompson bound (Theorem 4.2).
                                         √ −αw/2                                       √             √
 Purified-distance     Conditional P ≤    Ke     .              Unconditional P ≤ 1 − e−I sp ≤ I sp + massive
 bound                                                          1D Dirac/SSH 40-digit benchmark (Section 5).
 Machine verifica-     Heuristic Python script (floating        15 Lean 4.36.0 theorems (zero Mathlib,
 tion                  point).                                  zero sorry) + AST zero-float 40-digit
                                                                mpmath/SymPy.

Table 1: Exact revision ledger comparing Version 1 and Version 2 of ARR-2026-5BJDY6QKSH9QBTQS.

      the companion regularization of ai.viXra:2601.0020), we prove an exact Donald–Petz
      conditional-expectation CMI-drop identity valid for arbitrary Type III1 algebras AB ⊂ ABC ,
      construct an explicit finite-block conditional expectation satisfying SN (ωN ∥ωN ◦ Ek ) ≤
      ln R + 2 maxr ln nr < ∞ via an operator Cauchy–Schwarz inequality, deduce universal
      thickening monotonicity 0 ≤ Iωsp (AA : AC | AB ) ≤ Iω (N : AC | AB ) for every hyperfinite
      AA ⊂ N (even when S(ωN ) = ∞), and prove the asymptotically sharp Thompson-metric
      stability bound |Iω,σ
                        sp − I sp | ≤ 2η.
                           1   ω,σ2

    • Formal and 40-Digit Zero-Float Verification (Section 5): We bundle a standalone
      zero-Mathlib Lean 4.36.0 module formalizing 15 core algebraic/order-theoretic theorems (0
      sorry, 0 warnings) together with an AST-audited zero-float SymPy and 40-digit mpmath
      suite verifying every finite-dimensional identity, counterexample, and a massive 1D Dirac/SSH
      free-fermion collar benchmark across w ∈ {2, 4, 6, 8, 10, 12}.


2     Preliminaries and Split-Compatibility Dichotomy
Let H be a separable Hilbert space, and let AA , AB , AC ⊂ B(H) be mutually commuting von
Neumann algebras (e.g., local algebras attached to spacelike-separated bounded regions A, B, C
in a Haag–Kastler net [13, 5]). Set

                  AAB := AA ∨ AB ,            ABC := AB ∨ AC ,             AABC := AA ∨ ABC ,                      (1)

with the normal unital ∗ -inclusions ι : AAB ,→ AABC and ιB,→BC : AB ,→ ABC . For a normal
state ω ∈ S∗ (AABC ), we write ωX := ω|AX for its restriction to any subalgebra AX ⊂ AABC .

2.1    Standard Form, Araki Relative Entropy, and Bures Fidelity
For any von Neumann algebra M in Haagerup standard form (M, HM , JM , PM ) [14, 5], every
normal state φ ∈ S∗ (M) has a unique vector representative ξφ ∈ PM , which is cyclic and
separating whenever φ is faithful. For normal faithful states ω, φ ∈ S∗ (M), the relative modular
operator ∆ω,φ = Sω,φ
                 ∗ S
                     ω,φ defines the Araki relative entropy [3, 4]

                                 SM (ω∥φ) := −⟨ξω , (ln ∆φ,ω )ξω ⟩ ∈ [0, +∞],                                      (2)

where we follow the standard quantum-information sign convention so that in Type I with density
operators ρ, σ, SM (ρ∥σ) = Tr[ρ(ln ρ − ln σ)] ≥ 0 [16]. For general (not necessarily faithful)

                                                           3


normal states ω, φ ∈ S∗ (M), Araki relative entropy extends canonically via support projections
(SM (ω∥φ) = +∞ whenever supp(ω) ̸≤ supp(φ), and otherwise is evaluated on the reduced
algebra eMe with e = supp(φ)) [16, Ch. 5]. Araki relative entropy satisfies Uhlmann–Araki–Petz
monotonicity SM0 (ω|M0 ∥φ|M0 ) ≤ SM (ω∥φ) for every normal unital subalgebra M0 ⊂ M, scaling
SM (ω∥cφ) = SM (ω∥φ) − ln c (c > 0), and operator antimonotonicity in the second argument: if
φ1 ≤ φ2 as positive normal functionals, then SM (ω∥φ2 ) ≤ SM (ω∥φ1 ) [16].
    We define the root Bures–Uhlmann fidelity f (ω, φ) ∈ [0, 1], the squared Bures–Uhlmann fidelity
FB (ω, φ) ∈ [0, 1], and the purified distance P (ω, φ) ∈ [0, 1] via Uhlmann’s theorem in standard
form [20, 2]:
                                                                                           q
   f (ω, φ) :=     sup       |⟨ξω , uξφ ⟩|,   FB (ω, φ) := f (ω, φ)2 ,       P (ω, φ) :=   1 − FB (ω, φ).   (3)
                 u∈U (M′ )
                                                         q
In Type I factors, f (ρ, σ) = ∥ρ1/2 σ 1/2 ∥1 = Tr ρ1/2 σρ1/2 and FB (ρ, σ) = ∥ρ1/2 σ 1/2 ∥21 . Notice
immediately that
                        −2 ln f (ω, φ) = − ln f (ω, φ)2 = − ln FB (ω, φ),                         (4)
                                                       

which fixes the exact constant 1 (not 1/2) when translating root-fidelity recovery inequalities into
the squared-fidelity convention FB .

2.2   Split Inclusions and the Compatibility Dichotomy
An inclusion AA ⊂ A′BC is split [8] if there exists a Type I factor N such that AA ⊂ N ⊂ A′BC .
Equivalently, there exists a normal ∗ -isomorphism Φcan : AA ∨ ABC −
                                                                        ∼
                                                                        → AA ⊗ ¯ ABC extending
the algebraic product map ax 7→ a ⊗ x (a ∈ AA , x ∈ ABC ), so that normal product states
(ωA ⊗ ωBC ) ◦ Φcan exist on AA ∨ ABC [8, 6].
                                                                                              ∼
    In Version 1, Assumption 3.1 postulated two separate identifications ΦABC : AABC −        →
AA ⊗ ¯ ABC and ΦAB : AAB −   ∼
                             → AA ⊗  ¯ AB without enforcing compatibility between them. The
following theorem characterizes precisely when the resulting split CMI is guaranteed nonnegative
and when it can turn negative.
Theorem 2.1 (Split-Compatibility Dichotomy and Sharp Negativity Obstruction). Let AA , AB , AC ⊂
B(H) be mutually commuting von Neumann algebras with AAB = AA ∨ AB ⊂ AABC = AA ∨ ABC ,
suppose AA ⊂ A′BC is split, and let ω ∈ S∗ (AABC ) be a normal state.
 (a) (Canonical compatible split and unconditional nonnegativity.) The split inclusion induces a
     unique normal ∗ -isomorphism Φcan : AABC −
                                                  ∼
                                                  → AA ⊗¯ ABC satisfying Φcan (ax) = a ⊗ x for all
                                                        ∼
     a ∈ AA , x ∈ ABC . Its restriction Φcan |AAB : AAB −
                                                        → AA ⊗¯ AB is automatically compatible,
                                     sp                             sp
     so the normal product states σABC := (ωA ⊗ ωBC ) ◦ Φcan and σAB    := (ωA ⊗ ωB ) ◦ Φcan |AAB
               sp           sp                                         sp
     satisfy σABC |AAB = σAB . Consequently, whenever SAAB (ωAB ∥σAB ) < ∞, the canonical
     split-regularized CMI
                                                          sp               sp
                         Iωsp (A : C | B) := SAABC ωABC ∥σABC                                               (5)
                                                                                              
                                                              − SAAB ωAB ∥σAB

      is a single relative-entropy data-processing difference under ι : AAB ,→ AABC and satisfies
      Iωsp (A : C | B) ≥ 0 unconditionally.
 (b) (Incompatible-split decomposition and sharp negativity bounds.) Suppose ΦABC = Φcan
     while ΦAB = Φcan |AAB ◦ α for an automorphism α ∈ Aut(AAB ), yielding a mismatched
                                                        sp
                              AB . Whenever SAAB (ωAB ∥σAB ) < ∞ and SAAB (ωAB ∥σAB ) < ∞,
                      mis on A
     reference state σAB                                                         mis

                                           sp
        Iωmis (A : C | B) := SAABC (ωABC ∥σABC ) − SAAB (ωAB ∥σAB
                                                               mis
                                                                   ) = Iωsp (A : C | B) − ∆mis , (6)

      where ∆mis := SAAB (ωAB ∥σAB
                                mis ) − S           sp                            ∼
                                         AAB (ωAB ∥σAB ). In finite dimensions AA = MdA (C),
         ∼
      AB = MdB (C) with m := min(dA , dB ) and α = Ad(U ) (U ∈ U(C A ⊗ C B )):
                                                                     d     d


                                                         4


       (i) Under ΦAB -induced marginals σABmis = (ω Φ ⊗ ω Φ ) ◦ Φ
                                                   A     B
                                                                             Φ    Φ
                                                                  AB (where ωA , ωB are the marginals
                                             sp
           of ωAB ◦ Φ−1
                     AB ), both SAAB (ωAB ∥σAB ) and SAAB (ωAB ∥σAB ) are finite, so every state ω
                                                                      mis

           and unitary U satisfy
                                       −2 ln m ≤ −∆mis ≤ 2 ln m,                                  (7)
                                                                                    sp
           which equals Iωmis (A : C | B) − Iωsp (A : C | B) whenever SAABC (ωABC ∥σABC  ) < ∞.
           Moreover, the lower bound Iω (A : C | B) = −2 ln m is sharply attained for every
                                         mis

           (dA , dB ) by any product state ωABC = |0⟩⟨0|A ⊗ |0⟩⟨0|B ⊗ ωC under any unitary U
                                                              m⟩ = m
           mapping |00⟩ to the maximally entangled state |Φ+         −1/2 Pm−1 |j⟩ ⊗ |j⟩ .
                                                                           j=0    A     B
                                                                                                sp
       (ii) Under fixed original marginals σAB
                                            mis = (ω ⊗ω )◦Φ
                                                    A  B    AB with dA dB ≥ 2 and SAABC (ωABC ∥σABC ) <
            ∞, the quantity Iωmis (A : C | B) is unbounded below (−∞ whenever supp(ωAB ) ̸⊆
            supp(σAB
                   mis )).


Proof. Part (a). Since AA ⊂ N ⊂ A′BC with N ∼       = B(K) a Type I factor, H decomposes
unitarily as K ⊗ K′ with N = B(K) ⊗ 1K′ and N ′ = 1K ⊗ B(K′ ), so AA ⊂ B(K) ⊗ 1 and
ABC ⊂ 1 ⊗ B(K′ ). Hence the linear map ax 7→ a ⊗ x extends uniquely to a normal ∗ -isomorphism
Φcan : AA ∨ ABC −
                 ∼
                 → AA ⊗¯ ABC [8, Prop. 2.1]. For any a ∈ AA and b ∈ AB ⊂ ABC ,
           sp                                                                    sp
          σABC (ab) = (ωA ⊗ ωBC )(Φcan (ab)) = ωA (a) ωBC (b) = ωA (a) ωB (b) = σAB (ab).
                                                                                      sp              sp
By σ-weak density of AA ⊙ AB in AAB = AA ∨ AB and normality of both states, σABC           |AAB = σAB    .
Uhlmann–Araki–Petz monotonicity of Araki relative entropy under ι : AAB ,→ AABC [16] then
                    sp                      sp
gives SAAB (ωAB ∥σAB   ) ≤ SAABC (ωABC ∥σABC   ), so Iωsp (A : C | B) ≥ 0.
                                                                                  sp
    Part (b). Identity (6) is immediate by adding and subtracting SAAB (ωAB ∥σAB     ). For (i), unitary
invariance of Umegaki relative entropy gives S(ωAB ∥σAB    mis ) = S(τ   ∥τ
                                                                      AB A   ⊗ τB ) = Iτ (A : B) where
τAB = U ρAB U † . By the Araki–Lieb triangle inequality |S(A) − S(B)| ≤ S(AB), every bipartite
state on CdA ⊗ CdB satisfies 0 ≤ I(A : B) = S(A) + S(B) − S(AB) ≤ 2 min(S(A), S(B)) ≤ 2 ln m.
                                                         sp
Applying this to both ρAB and τAB gives 0 ≤ S(ωAB ∥σAB      ) ≤ 2 ln m and 0 ≤ S(ωAB ∥σAB mis ) ≤ 2 ln m,

whence |∆mis | ≤ 2 ln m. For sharpness, take ρABC = |0⟩⟨0|A ⊗ |0⟩⟨0|B ⊗ ρC and a Householder
                                                               sp
unitary U mapping |00⟩ 7→ |Φ+   m ⟩: then Iω = 0, S(ωAB ∥σAB ) = 0, and S(τAB ∥τA ⊗ τB ) = 2 ln m,
                                           sp

giving Iω = −2 ln m. For (ii), since dA dB ≥ 2, choose any unit product vector |ϕ⊥ ⟩ ∈ CdA ⊗ CdB
        mis

orthogonal to |00⟩ and let U = U † be the involutive unitary exchanging |00⟩ ↔ |ϕ⊥ ⟩ (fixing their
orthogonal complement); then for ρAB = |00⟩⟨00|, σAB    mis = U † (|00⟩⟨00|)U = |ϕ ⟩⟨ϕ | has support
                                                                                   ⊥    ⊥
orthogonal to ρAB , so S(ρAB ∥σABmis ) = +∞ and I mis = −∞.
                                                   ω

Remark 2.2. Theorem 2.1 completely resolves Version 1’s Remark 3.3: the negative values in
[−0.46, −0.18] observed there arose solely because rotating the A|B-layer identification indepen-
dently of A|BC violated split compatibility ΦAB = ΦABC |AAB , creating a positive mismatch shift
∆mis > Iωsp . Under any compatible split inclusion, nonnegativity holds unconditionally with zero
extra assumptions.


3     Unconditional Type III Modular Twirled-Petz Recovery
We now remove Version 1’s Assumption 4.1 completely by combining exact standard-form fac-
torization of the Accardi–Cecchini Petz dual with the general von Neumann algebra universal
recovery theorem [15, 10, 9, 12].

3.1    Standard-Form Accardi–Cecchini Dual and Exact ωA Cancellation
Let ι : M0 ,→ M be a normal unital inclusion of von Neumann algebras and let σ ∈ S∗ (M) be a
normal faithful state with restriction σ0 := σ|M0 . In Haagerup standard forms (M0 , H0 , J0 , P0 )
and (M, H, J, P), the map Vσ : H0 → H defined on the dense subspace M0 ξσ0 by
                                   Vσ (yξσ0 ) := ι(y)ξσ     (y ∈ M0 )                                 (8)

                                                    5


is an isometry because ∥ι(y)ξσ ∥2 = σ(ι(y ∗ y)) = σ0 (y ∗ y) = ∥yξσ0 ∥2 . The Accardi–Cecchini σ-Petz
dual [1, 18, 16] is the unique normal unital completely positive (UCP) map Pι,σ : M → M0 given
in standard form by
                               Pι,σ (x) := J0 Vσ∗ JxJVσ J0     (x ∈ M).                           (9)
Indeed, for every y ∈ M0 , Vσ (yξσ0 ) = ι(y)ξσ intertwines the left actions of M0 and ι(M0 ) ⊂ M, so
Vσ∗ M′ Vσ ⊂ M′0 . Since JxJ ∈ M′ by Tomita–Takesaki theory, Vσ∗ JxJVσ ∈ M′0 , and conjugating
by J0 maps M′0 into M0 . Moreover, Vσ ξσ0 = ξσ , Jξσ = ξσ , and J0 ξσ0 = ξσ0 , so Pι,σ (1) = 1 and
σ0 ◦ Pι,σ = σ. In finite dimensions (M0 = AAB ,→ M = AABC with ι(y) = y ⊗ 1C ), (9) reduces
                                                     −1/2        1/2     1/2    −1/2
to the classical Petz transpose channel Pι,σ (x) = σAB TrC (σABC x σABC )σAB in the Heisenberg
picture.
     Let σsφ (x) := ∆is
                     φ x∆φ denote the Tomita–Takesaki modular automorphism group of a faithful
                         −is

normal state φ. For each t ∈ R, the modularly rotated Petz dual is the normal UCP map
  [t]
Rι,σ : M → M0 defined by
                                                 σ0
                                       ι,σ := σt/2 ◦ Pι,σ ◦ σ−t/2 ,                             (10)
                                                             σ
                                      R[t]
and the universal twirled modular Petz channel is the Bochner/weak-∗ integral against the universal
JRSWW probability kernel
                                                                                    Z ∞
                                      π          π       πt
                                                                       
                   β0 (t) :=                   =   sech2    ,                                β0 (t) dt = 1,     (11)
                               2(cosh(πt) + 1)   4       2                              −∞

namely                                         Z ∞
                                ι,σ (x)
                               Rtw        :=         β0 (t) Rι,σ (x) dt           (x ∈ M).                      (12)
                                                             [t]
                                               −∞
             [t]
Since t 7→ Rι,σ (x) is σ-strongly∗ continuous and uniformly bounded by ∥x∥, the integral (12)
converges in the σ-weak topology and defines a normal UCP map M → M0 satisfying σ0 ◦Rtw
                                                                                      ι,σ = σ.

Theorem 3.1 (Unconditional Type III Modular Twirled-Petz Recovery). Let AA , AB , AC ⊂ B(H)
be arbitrary mutually commuting von Neumann algebras (including Type III1 factors) with split
inclusion AA ⊂ N ⊂ A′BC and AABC = AA ∨ ABC . Let ω ∈ S∗ (AABC ) be a normal faithful state
                    sp                sp
with SAABC (ωABC ∥σABC  ) < ∞, where σABC = (ωA ⊗ ωBC ) ◦ Φcan .
 (a) (Exact product-reference factorization and ωA cancellation.) Under the canonical split
                                                               [t]
     isomorphism Φcan , the rotated Accardi–Cecchini Petz map Rι,σsp : AABC → AAB factorizes
     identically with complete cancellation of ωA :
                       [t]                           [t]                [t]     ωB                     ωBC
       Φcan |AAB ◦ Rι,σsp ◦ Φ−1
                             can = idAA ⊗RB→BC ,                      RB→BC := σt/2 ◦ PιB,→BC , ωBC ◦ σ−t/2 . (13)

                                                                                                          [t]
                                                          B→BC (x) := R β0 (t) RB→BC (x) dt is a
     Consequently, the universal twirled collar channel Rtw
                                                                                              R

     normal UCP map ABC → AB acting solely on the collar B → BC, completely independent
     of ωA , whose predual yields the normal recovered state

                       e ABC := ωAB ◦ Φ−1
                                       can ◦ idAA ⊗RB→BC ◦ Φcan ∈ S∗ (AABC ),
                                                    tw
                                                                                                                (14)
                                                                              
                       ω
                         [t]                                    [t]
                   e ABC := ωAB ◦ Φ−1
     and similarly ω               can ◦ (idAA ⊗RB→BC ) ◦ Φcan .

 (b) (Unconditional JRSWW / Faulkner–Hollands recovery inequality.) Without any additional
     recoverability assumption, the recovered states satisfy
                                               Z ∞
                                                                                  [t]
         − ln FB ωABC , ω                            β0 (t) ln FB ωABC , ω
                                                                         e ABC dt ≤ Iωsp (A : C | B).           (15)
                                                                                        
                        e ABC           ≤ −
                                                −∞

     In particular, Version 1’s Assumption 4.1 holds unconditionally as a theorem with sharp
     constant 1 in the squared-fidelity convention FB .

                                                           6


  (c) (Unconditional sharpened purified-distance bound and collar-width decay.) For every
      compatible split inclusion,
                                               q
                             e ABC =               1 − FB (ωABC , ω
                                                                  e ABC )
                                      
                    P ωABC , ω
                                               q                                           q
                                                  1 − exp − Iωsp (A : C | B) ≤                 Iωsp (A : C | B),         (16)
                                                                                  
                                          ≤
                            √          √
      with strict inequality 1 − e−I < I whenever Iωsp (A : C | B) > 0. In particular, if
      Iωsp (A : C | B(w)) ≤ Ke−αw (K ≥ 0, α > 0) along a family of collars of width w, then
      unconditionally
                                        q                      √
                                          1 − exp(−Ke−αw ) ≤ K e−αw/2 .                 (17)
                                     
                                e ABC ≤
                       P ωABC , ω

Proof. Part (a). Transport the inclusion ι : AAB ,→ AABC via Φcan to ι̃ = idAA ⊗ιB,→BC : AA ⊗     ¯
           ¯
AB ,→ AA ⊗ ABC , with product states σ̃ = ωA ⊗ ωBC and σ̃0 = ωA ⊗ ωB . The Haagerup standard
forms factorize canonically as (AA ⊗¯ ABC , HA ⊗ HBC , JA ⊗ JBC , PA⊗BC ) with cyclic/separating
                            ¯
vector ξωA ⊗ ξωBC , and (AA ⊗ AB , HA ⊗ HB , JA ⊗ JB , PA⊗B ) with vector ξωA ⊗ ξωB . On elementary
tensors aξωA ⊗ bξωB (a ∈ AA , b ∈ AB ), the canonical isometry satisfies

                Vσ̃ (aξωA ⊗ bξωB ) = aξωA ⊗ ιB,→BC (b)ξωBC = (idHA ⊗VωBC )(aξωA ⊗ bξωB ),

so Vσ̃ = idHA ⊗VωBC . Substituting into (9) for any elementary tensor a ⊗ x ∈ AA ⊙ ABC yields

          Pι̃,σ̃ (a ⊗ x) = (JA2 a JA2 ) ⊗ (JB Vω∗BC JBC x JBC VωBC JB ) = a ⊗ PιB,→BC , ωBC (x),

because JA2 = idHA . Moreover, the modular automorphism groups of product states factorize as
 ωA ⊗ωBC     ωA      ωBC       ωA ⊗ωB    ωA     ωB
σ−t/2    = σ−t/2 ⊗ σ−t/2 and σt/2     = σt/2 ⊗ σt/2 . Composing according to (10) gives

          [t]             ωA   ωA          ωB                     ωBC                                   [t]
        Rι̃,σ̃ (a ⊗ x) = σt/2       (a) ⊗ σt/2                         (x) = a ⊗ RB→BC (x).
                                                                                     
                              σ−t/2            ◦ PιB,→BC , ωBC ◦ σ−t/2

By normality and σ-weak density of AA ⊙ ABC in AA ⊗       ¯ ABC , (13) holds identically. Integrating
against β0 (t) dt gives Φcan |AAB ◦ Rι,σsp ◦ Φcan = idAA ⊗Rtw
                                     tw       −1
                                                            B→BC .
                                                                     sp                    sp
    Part (b). By Theorem 2.1(a), Iωsp (A : C | B) = SAABC (ωABC ∥σABC     ) − SAAB (ωAB ∥σAB  ) is the
exact Araki relative-entropy decrease under the normal unital inclusion ι : AAB ,→ AABC . By
the general von Neumann algebra universal recovery theorem of Faulkner–Hollands [9, Thm. 1]
(extending JRSWW [15, Thm. 2.1] to arbitrary von Neumann algebras via Stein–Hirschman
complex interpolation in Kosaki/Haagerup noncommutative Lp spaces; see also [10, 12]), for
any normal faithful states ω, σ on M with SM (ω∥σ) < ∞ and any normal unital subalgebra
                                                                      [t]
ι : M0 ,→ M, the rotated Accardi–Cecchini recovery states ω0 ◦ Rι,σ satisfy
                                                                  Z ∞
                    SM (ω∥σ) − SM0 (ω0 ∥σ0 ) ≥ −2                       β0 (t) ln f ω, ω0 ◦ Rι,σ
                                                                                             [t]
                                                                                                                         (18)
                                                                                                    
                                                                                                 dt,
                                                                  −∞

                                                                                               sin(πθ)
where the kernel β0 (t) = limθ→0+ P1 (θ, t)/θ arises from the Poisson kernel P1 (θ, t) = 2(cosh(πt)+cos(πθ))
of the unit strip 0 < Re z < 1, and the modular parameter t/2 in (10) matches the analytic
exponent z/2 = 1+it    2 on the boundary Re z = 1 (see Remark 3.2). Using (4), −2 ln f = − ln FB ,
so (18) yields the right-hand inequality in (15). For the left-hand inequality, recall that root Bures
fidelity f (ω, ·) is concave in its second argument [2, 20], whence by Jensen’s inequality applied first
to the concave function ln and then to the concavity of f under the probability measure β0 (t) dt:
                                                    Z                     
                                                                   [t]
− ln FB (ωABC , ω
                e ABC ) = −2 ln f ωABC ,                  β0 (t) ω
                                                                 e ABC dt
                                                      R
                                     Z                                              Z
                                                                 [t]                                               [t]
                           ≤ −2 ln            β0 (t) f (ωABC , ω
                                                               e ABC ) dt       ≤−        β0 (t) ln FB (ωABC , ω
                                                                                                               e ABC ) dt.
                                          R                                           R


                                                              7


    Part (c). Exponentiating − ln FB (ωABC , ω e ABC ) ≤ Iωsp (A : C | B) yields FB (ωABC , ω
                                                                                            e ABC ) ≥
                                               sp
exp(−Iω (A : C | B)), hence 1 − FB ≤ 1 − e
       sp                                   −I ω  ≤ Iω (since e ≥ 1 − x for all x ∈ R,
                                                     sp          −x
                                                                                       √ with strict
inequality for x > 0). Taking square roots establishes (16), and monotonicity of x 7→ 1 − e−x on
[0, ∞) yields the collar-decay corollary.

Remark 3.2 (Correction of Version 1’s Modular-Time Scaling). In finite dimensions, the predual
of (10) on B → BC is
                                     −(1+it)/2         −(1−it)/2
                                                                          
     [t]              (1+it)/2                                                 (1−it)/2      ρBC              ρB
    RB→BC ∗ (Y ) = ρBC                                                                    = σt/2                   (Y ),
             
                                     ρB          Y ρB              ⊗ 1C ρBC                      ◦ PB→BC,∗ ◦ σ−t/2

                               ρB               ρBC
whose Heisenberg adjoint is σt/2  ◦ PB→BC ◦ σ−t/2   . Version 1 wrote σtφB ◦ Rmod ◦ σ−tφBC
                                                                                           alongside
β0 (t) = 4 sech (πt/2), which corresponds to the dilated
         π     2
                                                            kernel 2 β0 (t/2) rather than β0 (t) (vari-
                                                                   1

ance 4/3 instead of the exact JRSWW variance R t2 β0 (t) dt = 1/3). In Section 5 we confirm
                                                     R

quantitatively via exact 40-digit spectral integration on a near-pure 3-qubit witness that using t
instead of t/2 strictly degrades recovery fidelity (− ln FB worsens from 0.54161 to 0.55006).


4     Factor-Choice Invariance, Thickening Monotonicity, and Quan-
      titative Stability
Version 1’s second open problem asked how the split-regularized CMI behaves when the inter-
polating Type I factor N is varied, and how it relates to the complementary Type I thickening
regularization of ai.viXra:2601.0020. Theorem 4.2 answers both questions completely.

Lemma 4.1 (Operator Cauchy–Schwarz Bound for Finite-Dimensional Subalgebras of B(HN )).
Let N = B(HN ) be a Type I factor on a separable Hilbert space HN , let M ⊂ N be any finite-
dimensional unital ∗ -subalgebra, and let ωN ∈ S∗ (N ) be any  normal state (possibly with infinite von
Neumann entropy). Decompose M ∼                    (C)⊗1
                                       LR
                                    = r=1
                                                             
                                              M nr        Kr   with central projections p1 , . . . , pR ∈ M
summing to 1N . Define the normal conditional expectation EM : N → M by
                                                        R
                                          EM (x) :=         (idMnr ⊗ψr )(pr xpr ),                                    (19)
                                                        X

                                                        r=1

where for each r with ωN (pr ) > 0, ψr ∈ S∗ (B(Kr )) is the normalized multiplicity-space marginal
of ωN,r := ωN (pr · pr )/ωN (pr ) (and any normal state on B(Kr ) if ωN (pr ) = 0). Then

                                                        ≤ ln R + 2 max ln nr < ∞.                                     (20)
                                                   
                         SN ωN ∥ωN ◦ EM
                                                                           1≤r≤R


Proof. Let D(x) := R r=1 pr xpr be the pinching conditional expectation onto N0 :=
                                                                                               ¯
                                                                                   r=1 (Mnr (C)⊗
                                                                                   R
                     P                                                                                    L

B(Kr )). Since ωN ◦ EM is D-invariant, Petz’s conditional-expectation chain rule [16, Thm. 5.15]
gives
                                                                                                          (1)
      SN (ωN ∥ωN ◦ EM ) = SN (ωN ∥ωN ◦ D) +                                ωN (pr ) SMnr ⊗B(K
                                                               X                                                  
                                                                                         ¯    r)
                                                                                                 ωN,r ∥ωN,r ⊗ ψr ,
                                                           r: ωN (pr )>0

           (1)
where ωN,r := ωN,r |Mnr . For the pinching term, setting U := R                   2πir/R p ∈ U(N ), we
                                                                                            P
                                                                            r=1 e         r
have D(x) = R j=0 U xU , so for every positive x ∈ N , ωN (x) ≤ R (ωN ◦ D)(x), whence
               1   R−1 j      −j
                 P

SN (ωN ∥ωN ◦ D) ≤ ln R by operator antimonotonicity and scaling of relative entropy.
    For each block r with ωN (pr ) > 0, let τ = ni,j=1 |i⟩⟨j| ⊗ τij be the trace-class density operator
                                               P r

of ωN,r on Cnr ⊗Kr , so ψr has density operator τ2 = ni=1   τii . For any vector |Ψ⟩ = ni=1   |i⟩⊗|vi ⟩ ∈
                                                     P r                                  P r


                                                              8


Cnr ⊗ Kr , writing τ =    α |Φα ⟩⟨Φα | with |Φα ⟩ =                 i |i⟩ ⊗ |ϕα,i ⟩ and applying Cauchy–Schwarz in
                         P                                       P

Cnr gives
                               nr                     2           nr
                ⟨Ψ|τ |Ψ⟩ =
                             X X                                 XX
                                        ⟨vi |ϕα,i ⟩       ≤ nr           |⟨vi |ϕα,i ⟩|2
                             α    i=1                           α i=1
                                 nr                          nr
                         = nr                                      ⟨vi |τ2 |vi ⟩ = nr ⟨Ψ|(1nr ⊗ τ2 )|Ψ⟩.
                                 X                           X
                                       ⟨vi |τii |vi ⟩ ≤ nr
                                 i=1                         i=1

Thus τ ≤ nr (1nr ⊗ τ2 ) = n2r ( 1nnrr ⊗ τ2 ) in exact operator order on Cnr ⊗ Kr . By the Araki–Donald
product-state identity [16, Prop. 5.22] and operator antimonotonicity,
                                         1nr             1nr
                                                                         
            S(τ ∥τ1 ⊗ τ2 ) = S τ             ⊗ τ2 − S τ1                          ≤ ln(n2r ) − 0 = 2 ln nr .
                                         nr              nr
Averaging over the probabilities ωN (pr ) yields (20).

Theorem 4.2 (Factor-Choice Invariance, Donald–Petz Thickening Monotonicity, and Thompson
Stability). Let AA , AB , AC ⊂ B(H) be mutually commuting von Neumann algebras with AAB =
AA ∨ AB ⊂ AABC = AA ∨ ABC and split inclusion AA ⊂ A′BC , and let ω ∈ S∗ (B(H)) be a normal
state.
 (a) (Strict N -invariance on AA ∨ ABC .) If N1 , N2 are any two Type I factors interpolating
     AA ⊂ Nk ⊂ A′BC (k = 1, 2), then their induced canonical split isomorphisms Φcan,1 , Φcan,2 :
     AA ∨ ABC −
                  ∼
                  → AA ⊗ ¯ ABC coincide identically. Consequently, σABC
                                                                      sp
                                                                           (and hence Iωsp (A : C | B)
                               sp
     whenever SAAB (ωAB ∥σAB ) < ∞, as well as the twirled collar channel Rtw    B→BC whenever ω
     is faithful) are strictly independent of the choice of interpolating Type I factor N .
 (b) (Exact Donald–Petz CMI-drop identity and Type I thickening monotonicity.) Let N be
     an interpolating Type I factor with AA ⊂ N ⊂ A′BC and finite mutual information Iω (N :
     BC) := SN ⊗A¯ BC (ωN ∨BC ∥ωN ⊗ ωBC ) < ∞ (where AB ⊂ ABC are completely arbitrary,
     possibly non-hyperfinite Type III1 algebras).
       (i) For any von Neumann subalgebra M ⊂ N admitting a normal conditional expectation
           E : N → M with SN (ωN ∥ωN ◦ E) < ∞, the CMI drop satisfies the exact identity
             Iω (N : AC | AB ) − Iω (M : AC | AB ) = SN ⊗A
                                                        ¯ BC ωN ∨BC ∥ωN ∨BC ◦ (E ⊗ idBC )
                                                                                                                    

                                                                           ¯ B ωN ∨B ∥ωN ∨B ◦ (E ⊗ idB ) ≥ 0,
                                                                                                                
                                                                      − SN ⊗A
                                                                                                           (21)
           with equality if and only if the relative-entropy data-processing gap on the right-hand
           side vanishes.
      (ii) Whenever AA is hyperfinite (as holds for every local algebra in a nuclear AQFT
           net [6, 7]),
                      0 ≤ Iωsp (AA : AC | AB ) ≤                            inf            Iω (N : AC | AB ).           (22)
                                                                 N Type I, AA ⊂N ⊂A′BC
                                                                     Iω (N :BC)<∞

 (c) (Asymptotically sharp Thompson-metric stability.) Let σ1 , σ2 ∈ S∗ (AABC ) be any two
     compatible normal reference states satisfying e−η σ1 ≤ σ2 ≤ eη σ1 (η ≥ 0), with finite relative
     entropies SAABC (ωABC ∥σk ) < ∞. Setting Iωσk := SAABC (ωABC ∥σk ) − SAAB (ωAB ∥σk |AAB ),
     we have
                               Iωσ1 (A : C | B) − Iωσ2 (A : C | B) ≤ 2η,                        (23)
     and the constant 2 is asymptotically sharp: for every η > 0 and sufficiently small ε > 0,
     there exist classical tripartite probability distributions with e−η σ1 ≤ σ2 ≤ eη σ1 such that
     |Iωσ1 − Iωσ2 | = 2η − Oη (ε).

                                                             9


Proof. Part (a). For both k = 1, 2 and all a ∈ AA , x ∈ ABC , Φcan,k (ax) = a ⊗ x. Thus Φcan,1
and Φcan,2 agree on the σ-weakly dense ∗ -subalgebra AA ⊙ ABC ⊂ AA ∨ ABC . By normality,
                                             sp
Φcan,1 = Φcan,2 on all of AA ∨ ABC , hence σABC  , Iωsp , and Rtw
                                                               B→BC are identical.
   Part (b)(i). Write ψN := ωN ◦ E ∈ S∗ (N ), so ψN |M = ωM and ψN ◦ E = ψN (if ω is
not faithful, all relative entropies below are evaluated on the reduced algebras determined by
supp(ψN ) ⊗ supp(ωM2 ), since SN (ωN ∥ψN ) < ∞ and Iω (N : BC) < ∞ ensure supp(ωN ) ≤
supp(ψN ) and supp(ωN ∨M2 ) ≤ supp(ωN ) ⊗ supp(ωM2 )). For M2 ∈ {ABC , AB }, the state
ψN ⊗ ωM2 is invariant under the normal conditional expectation E ⊗ idM2 : N ⊗    ¯ M2 → M ⊗   ¯ M2 .
Applying the Araki–Donald product-state identity [16, Prop. 5.22] on the left and Petz’s conditional-
expectation identity [16, Thm. 5.15] on the right yields

       ¯ 2 (ωN ∨M2 ∥ωN ⊗ ωM2 ) + SN (ωN ∥ψN ) = SN ⊗M
    SN ⊗M                                          ¯ 2 (ωN ∨M2 ∥ψN ⊗ ωM2 )
                                                      = SM ⊗M
                                                           ¯ 2 (ωM ∨M2 ∥ωM ⊗ ωM2 )
                                                          + SN ⊗M
                                                               ¯ 2 ωN ∨M2 ∥ωN ∨M2 ◦ (E ⊗ idM2 ) .
                                                                                                     


Since SN (ωN ∥ψN ) < ∞ and all terms on N ⊗       ¯ AB are bounded above by the corresponding
                     ¯
finite terms on N ⊗ ABC , subtracting the M2 = AB equation from the M2 = ABC equation
cancels SN (ωN ∥ψN ) identically and yields (21). Nonnegativity follows immediately from Uhlmann–
Araki–Petz monotonicity under N ⊗    ¯ AB ,→ N ⊗   ¯ ABC , because (ωN ∨BC ◦ (E ⊗ idBC ))|N ⊗A ¯ B =
ωN ∨B ◦ (E ⊗ idB ).
    Part (b)(ii). Since AA ⊂ N is hyperfinite on a separable Hilbert space, there exists an increasing
sequence of finite-dimensional unital ∗ -subalgebras A1 ⊂ A2 ⊂ · · · ⊂ AA whose union is σ-weakly
dense in AA . For each k ≥ 1, Lemma 4.1 produces an explicit normal conditional expectation
Ek : N → Ak with SN (ωN ∥ωN ◦ Ek ) < ∞. Part (b)(i) therefore implies Iω (Ak : AC | AB ) ≤
Iω (N : AC | AB ) for every k ≥ 1. Moreover, Ak ⊗  ¯ ABC ↑ AA ⊗ ¯ ABC and Ak ⊗  ¯ AB ↑ AA ⊗   ¯ AB in
σ-weak closure, and the product reference states satisfy (ωA ⊗ ωM2 )|Ak ⊗M   ¯ 2 = ωAk ⊗ ωM2 . By
Araki’s martingale convergence theorem for relative entropy [16, Cor. 5.12],

           ¯ BC (ωAk ∨BC ∥ωAk ⊗ ωBC ) ↑ SAA ⊗A
       SAk ⊗A                               ¯ BC (ωA∨BC ∥ωA ⊗ ωBC ) ≤ Iω (N : BC) < ∞,

and analogously on AB . Since both limits are finite, taking k → ∞ gives Iωsp (AA : AC | AB ) =
limk→∞ Iω (Ak : AC | AB ) ≤ Iω (N : AC | AB ). Taking the infimum over all interpolating Type I
factors N proves (22).
    Part (c). From e−η σ1 ≤ σ2 ≤ eη σ1 on AABC (hence also on AAB ), operator antimonotonicity
and scaling of Araki relative entropy give

          SM (ω∥σ1 ) − η = SM (ω∥eη σ1 ) ≤ SM (ω∥σ2 ) ≤ SM (ω∥e−η σ1 ) = SM (ω∥σ1 ) + η

for both M = AABC and M = AAB . Subtracting yields |Iωσ1 −Iωσ2 | ≤ 2η. For asymptotic sharpness
for any η > 0, set p1 := (1 + eη )−1 ∈ (0, 1/2) and pick any ε ∈ (0, min(p1 /2, eη (1 + eη )−2 )). Take
a classical 3-bit state ω supported on (0, 0, 0) and reference probability vectors supported on
{(0, 0, 0), (0, 0, 1), (1, 1, 1)} given by σ1 = (ε, p1 − ε, 1 − p1 ) and σ2 = (e−η ε, eη (p1 − ε), p1 + (eη −
e−η )ε). Since 1 − p1 = eη p1 , the coordinate ratios σ2 /σ1 are e−η , eη , and e−η + (eη − e−η )(1 −
p1 )−1 ε ∈ (e−η , 1] ⊂ [e−η , eη ], so e−η σ1 ≤ σ2 ≤ eη σ1 holds strictly for every η > 0. Meanwhile
                                                                                −η    η
SABC (ω∥σ2 )−SABC (ω∥σ1 ) = +η and SAB (ω∥σ2 )−SAB (ω∥σ1 ) = − ln e ε+ep1(p1 −ε) = −η+Oη (ε),
                                                                                             

yielding Iωσ2 − Iωσ1 = 2η − Oη (ε).

Remark 4.3 (Bridge to ai.viXra:2601.0020 and Conditional Holographic Entanglement Wedge
Reconstruction). Theorem 4.2(b) resolves Version 1’s Remark 3.4 quantitatively: computing
CMI on any interpolating Type I factor N (the thickened Type I route) always upper-bounds the
canonical split CMI Iωsp (AA : AC | AB ) of Theorem 3.1. Combined with Theorem 3.1(c), any collar-
decay estimate Iω (N : AC | AB ) ≤ Ke−αw proved in a Type I split regularization immediately


                                                     10


                                                                    p                 √
implies unconditional purified-distance recovery P (ωABC , ω
                                                           e ABC ) ≤ 1 − e−Ke
                                                                                −αw
                                                                                    ≤ Ke−αw/2
on the underlying Type III1 algebra AA ∨ ABC . Likewise, in a holographic bulk–boundary
correspondence where bulk code subalgebras map into AA ∨ ABC [10], Theorem 3.1 removes
the conditional recoverability assumption of Version 1’s Section 7: small Iωsp (A : C | B) alone
unconditionally guarantees approximate collar reconstruction of boundary states on AABC via the
universal modular channel idAA ⊗Rtw B→BC .


5     Machine-Checked Formalization and 40-Digit Zero-Float Veri-
      fication
To maximize auditability and keep every formal claim transparently separated from analytic steps,
Version 2 bundles two independent verification artifacts in artifacts/.

5.1   Standalone Zero-Mathlib Lean 4.36.0 Core (SplitModularRecovery.lean)
The file artifacts/SplitModularRecovery.lean compiles cleanly under lean -DwarningAsError=true
(Lean 4.36.0, pure Init, zero Mathlib, 0 sorry, 0 warnings, standard axioms [propext, Classical.choice,
Quot.sound] only) and formally proves 15 core theorems matching Sections 2–4:
 1. compatible_split_cmi_nonneg: monotonicity SAB ≤ SABC =⇒ I sp ≥ 0 (Theorem 2.1(a)).
 2. split_mismatch_decomp: exact identity I mis = I sp − ∆mis (Theorem 2.1(b)).
 3. split_mismatch_bounds: sharp two-sided bounds |I mis − I sp | ≤ B (Theorem 2.1(b)(i)).
 4. split_mismatch_sharp_lower: exact attainment I mis = −B on rotated product states.
                                                                        −1
 5. product_reference_omega_A_cancellation: exact cancellation of ωA · ωA  = 1 in the
    product-reference Petz dual (Theorem 3.1(a)).
 6. bures_squared_vs_root_factor: exact factor-2 conversion between −2 ln f and − ln FB and
    refutation of Version 1’s half-form inequality.
 7. discrete_twirling_weights_telescoping: exact telescoping normalization n−1 k=0 (F (k +
                                                                                    P

    1) − F (k)) = F (n) − F (0) for β0 (t)-quadrature weights.
                                                                      √           √
 8. purified_distance_pade_strict_improvement: strict rational core of 1 − e−I < I and
    sub-unitarity (Theorem 3.1(c)).
 9. donald_petz_cmi_drop_identity: exact cancellation of SN (ωN ∥ψN ) yielding I(N : C |
    B) − I(M : C | B) = DBC − DB (Theorem 4.2(b)(i)).
10. thickening_monotonicity: DB ≤ DBC =⇒ I(M : C | B) ≤ I(N : C | B).
11. thickening_equality_iff_zero_gap: exact equality characterization I(N : C | B) = I(M :
    C | B) ⇐⇒ DBC = DB .
12. thompson_cmi_stability: |I σ1 − I σ2 | ≤ 2η (Theorem 4.2(c)).
13. thompson_cmi_sharpness_witness: exact attainment of +2η shift.
14. factor_choice_invariance_on_generators: uniqueness of split evaluation determined by
    generator action ax 7→ a ⊗ x (Theorem 4.2(a)).
15. operator_cauchy_schwarz_block_bound: exact Lagrange-identity proof of (             i=1 vi )
                                                                                    Pn          2   ≤
    n ni=1 vi2 , the finite algebraic core of τ ≤ nr (1nr ⊗ τ2 ) in Lemma 4.1.
     P

Scope note: Lean 4.36.0 machine-checks the exact algebraic, rational, and order-theoretic cores
above over Z and Q; the infinite-dimensional operator-algebraic steps (Tomita–Takesaki standard
form, Araki martingale convergence, and Faulkner–Hollands Kosaki-Lp complex interpolation) are
proved analytically in Sections 2–4 and numerically corroborated below.

                                               11


5.2   40-Digit Zero-Float Symbolic/Numerical Audit and 1D Massive Dirac
      Collar Benchmark
The script artifacts/verify_zero_float.py enforces an AST self-audit confirming zero Python
floating-point literals or float() calls, executing all calculations in exact SymPy rational algebra
and 40-digit mpmath arithmetic. For every finite-dimensional state, the twirled Petz state ρeABC =
            [t]
  R β0 (t) ρ
           eABC dt is evaluated with zero quadrature error to full 40-digit working precision via the
R

exact closed-form spectral Fourier transform
                                                     Ω                  1 νj µb
                         Z ∞                                                     
                               β0 (t) eiΩt dt =                    Ω=    ln                           (24)
                          −∞                      sinh Ω                2 νk µa

in the eigenbases of ρBC = j νj |vj ⟩⟨vj | and ρB = a µa |ua ⟩⟨ua |, cross-checked against graded
                               P                           P

smooth t-domain composite Gauss–Legendre quadrature on [−26, 26] (14 graded panels avoiding
the complex poles at t = ±i, tail β0 (26) < 10−35 , agreeing with (24) to 4.07 × 10−26 ). The scalar
                                    [t]
integral − R β0 (t) ln FB (ρABC , ρeABC ) dt is evaluated by the same smooth t-domain rule, with
           R

panel-refinement convergence (nGL = 14 vs. 20) verified to 1.18 × 10−18 on gen_1. All seven audit
stages pass:
                                                                                              ∞
 (1) Symbolic and 40-digit kernel identities: SymPy verifies dt    [ 2 tanh(πt/2)] =R β0 (t), −∞
                                                                  d 1
                                                                                                 β0 (t) dt =
                                                                                            R

     1, and limθ→0+RP1 (θ, t)/θ = β0 (t); graded t-domain quadrature confirms R β0 (t) dt = 1 (error
     7.57 × 10−31 ), R t2 β0 (t) dt = 13 (error 7.39 × 10−31 ), and the Fourier identity (24) at Ω = 7/5
     (error 1.60 × 10−30 ).
 (2) Exact ωA cancellation and spectral-vs.-quadrature cross-check: On non-commuting 3-qubit
     states at t = 7/10, the Frobenius discrepancy between the global product-reference rotated
                           [t]
     Petz map and idA ⊗RB→BC is 1.46 × 10−40 , and the exact spectral twirled state agrees with
     smooth t-domain quadrature to 4.07 × 10−26 .
 (3) Unconditional JRSWW recovery and Version 1 refutations: Across 12 deterministic non-
     commuting 3-qubit states (10 generic, mixed GHZ, and near-Markov; representative values
     in Table 2), (15) and (16) hold on 12/12 states, whereas Version 1’s original half-form
     − ln FB ≤ 12 I fails on 11/12 states. On the near-pure entangled witness (I = 0.6341602),
     exact 40-digit spectral integration confirms that the exact t/2 modular-time flow achieves
     − ln FB = 0.541607555 ≤ I (refuting 12 I = 0.3170801), while Version 1’s unscaled t-flow
     degrades recovery to − ln FB = 0.550061504.
 (4) Sharp split-mismatch negativity: For dA = dB ∈ {2, 3, 4}, Householder rotations of |00⟩⟨00|
     to |Φ+
          d ⟩⟨Φd | attain I
               +            mis = −2 ln d to < 10−34 .


 (5) Donald–Petz thickening identity: Verified to 2.07 × 10−40 for the non-factor classical subal-
     gebra M = C ⊕ C ⊂ N = M2 (C) (IN = 0.360267 ≥ IM = 0.0747923) and to 6.89 × 10−40
     for the factor inclusion M = M2 (C) ⊗ 12 ⊂ N = M4 (C) (IN = 0.350275 ≥ IA = 0.0772513),
     with SN (ωN ∥ωN ◦ E) respecting (20).
 (6) Thompson-metric sharpness: Using the exact all-η > 0 witness p1 = (1 + eη )−1 of The-
     orem 4.2(c) at η = 3/10 and ε = 10−12 , the classical distributions achieve I σ2 − I σ1 =
     0.59999999999894 against 2η = 0.6 (gap 1.06 × 10−12 ).
 (7) Massive 1D Dirac/SSH free-fermion collar decay: To illustrate the physical collar-width
     decay mechanism of Theorem 3.1(c) on a gapped lattice field theory, we diagonalize to
     40 digits the dimerized 1D staggered fermion (Su–Schrieffer–Heeger) Hamiltonian H =
                             †        †
        j=0 (1 + (−1) δm )(cj cj+1 + cj+1 cj ) (bulk spectral gap approaching 4|δm |) on L = 24 open
     PL−2             j

     sites at half filling for mass parameters δm ∈ { 14 , 12 , 34 }, with |A| = |C| = 4 and collar
     width w ∈ {2, 4, 6, 8, 10, 12}, evaluating exact Peschel entropies [17] from the restricted


                                                    12


                                                                  [t]                  √                   √
                    I sp (A : C | B)     − ln FB (e
                                                  ω)     − β0 ln FB        P (ω, ω
                                                                                 e)        1 − e−I sp
                                                          R
    3-Qubit State                                                                                              I sp
    gen_1               0.1940641        0.1147921        0.1156833       0.3293152     0.4199939       0.4405271
    gen_2               0.3281658        0.1904777        0.1908244       0.4164562     0.5289200       0.5728576
    gen_3               0.3149257        0.1774572        0.1779652       0.4032408     0.5197662       0.5611824
    gen_4               0.2463259        0.1464765        0.1467855       0.3691259     0.4672607       0.4963123
    GHZ_mix             0.5390524        0.3602082        0.3602082       0.5499717     0.6455225       0.7342019
    near_Markov         0.0026861        0.0012758        0.0012852       0.0357074     0.0517926       0.0518274

Table 2: Exact 40-digit spectral verification of Theorem 3.1(b)–(c) on deterministic non-commuting
3-qubit states (dA = dB = dC = 2), rounded to 7 decimal places (ω           e computed with zero
quadrature error via (24); scalar integral converged to < 10 ). In every case − ln FB (ω
                                                                  −18                          e) ≤
              [t]                           √             √
− β0 (t) ln FB dt ≤ I and P (ω, ω
                         sp            e) ≤ 1 − e −I sp
                                                        < I , while Version 1’s half-form − ln FB ≤
   R
                                                              sp
1 sp
2 I  fails on 5   of the 6  displayed rows (and 11/12   overall).

          δm   Gap ∆       w=2             w=4           w=6          w=8         w = 10         w = 12
                                    −2           −2            −3           −3           −4
                        I=9.94×10        2.41×10       7.06×10      2.18×10      6.94×10       2.25×10−4
          1/4 1.08534
                         P ≤ 0.30764       0.15437       0.08389      0.04667      0.02633       0.01500
                        I=2.37×10−2 1.85×10−3 1.77×10−4 1.72×10−5                1.72×10−6     1.74×10−7
          1/2 2.04011
                         P ≤ 0.15316  0.04303   0.01329   0.00415                  0.00131       0.00042
                        I=3.73×10−3 5.45×10−5 9.77×10−7 1.76×10−8 3.23×10−10 6.03×10−12
          3/4 3.01649
                         P ≤ 0.06100  0.00738   0.00099   0.00013 1.80×10−5 2.46×10−6

Table 3: 40-digit exact √ Peschel CMI I = Iω (A : C | B(w)) and unconditional purified-distance
                                             sp

recovery bound P ≤ 1 − e−I (Theorem 3.1(c)) for the massive 1D Dirac/SSH chain (L = 24,
|A| = |C| = 4, half filling). At w = 10 → 12, the decay ratios I(12)/I(10) = 0.3243, 0.1013, 0.01867
track the theoretical dimer rate ((1 − δm )/(1 + δm ))2 = 0.36, 0.1111, 0.02041.

       two-point correlation matrix CR = P− |R . Table 3 shows clean exponential CMI decay over
                                                                                         m 2
       up to nine orders of magnitude—matching the theoretical dimer decay factor 1−δ
                                                                                           
                                                                                      1+δm   ∈
       {0.36, 0.1111, 0.02041} per ∆w = p 2—and the resulting unconditional purified-distance
       recovery bounds P (ωABC , ω
                                 e ABC ) ≤ 1 − e−I(w) .


6     Discussion and Open Directions
By separating split compatibility from factor choice, we have replaced Version 1’s conditional
AQFT dictionary with an unconditional, factor-independent recovery theorem for general Type III
split inclusions: compatible splits guarantee Iωsp (A : C | B) ≥ 0, exact cancellation of ωA in the
modularly twirled Accardi–Cecchini Petz map yields a purely local collar channel idAA ⊗Rtw   B→BC
satisfying − ln FB (ωABC , ω
                           e ABC ) ≤ Iωsp (A : C | B) unconditionally, and any Type I interpolating
thickening N ⊃ AA upper-bounds Iωsp monotonically via the exact Donald–Petz CMI-drop identity.
    Two natural directions remain open for future work:
 (1) Non-additive topological inclusions: When Haag duality fails so that A(A ∪ B ∪ C) strictly
     contains A(A) ∨ A(B ∪ C) (e.g., punctured regions carrying superselection charges or gauge
     Wilson loops), the canonical split isomorphism acts on A(A) ∨ A(B ∪ C) rather than on
     the full algebra A(A ∪ B ∪ C), introducing a finite Jones-index / topological-entanglement
     obstruction whose interplay with modular twirled recovery merits systematic study.
 (2) Quantitative continuum clustering bounds for Iωsp (A : C | B(w)): Proving explicit nuclearity-
     based exponential decay Iωsp (A : C | B(w)) ≤ Ke−αw directly in interacting massive (d + 1)-

                                                         13


      dimensional AQFT models (extending the free-fermion benchmark of Table 3 and the lattice
      results of ai.viXra:2512.0060, 2512.0101, 2601.0007, and 2601.0020) would complete
      the continuum end-to-end pipeline from mass gap to entanglement-wedge reconstruction.


References
 [1] L. Accardi and C. Cecchini, Conditional expectations in von Neumann algebras and a theorem of
     Takesaki, J. Funct. Anal. 45 (1982), 245–273.

 [2] P. M. Alberti, A note on the transition probability over C ∗ -algebras, Lett. Math. Phys. 7 (1983), 25–32.

 [3] H. Araki, Relative entropy of states of von Neumann algebras, Publ. RIMS Kyoto Univ. 11 (1976),
     809–833.

 [4] H. Araki, Relative entropy for states of von Neumann algebras II, Publ. RIMS Kyoto Univ. 13 (1977),
     173–192.

 [5] O. Bratteli and D. W. Robinson, Operator Algebras and Quantum Statistical Mechanics 1, 2nd ed.,
     Springer, Berlin (1987).

 [6] D. Buchholz and E. H. Wichmann, Causal independence and the energy-level density of states in local
     quantum field theory, Commun. Math. Phys. 106 (1986), 321–344.

 [7] A. Connes, Classification of injective factors, Ann. of Math. 104 (1976), 73–115.

 [8] S. Doplicher and R. Longo, Standard and split inclusions of von Neumann algebras, Invent. Math. 75
     (1984), 493–536.

 [9] T. Faulkner and S. Hollands, Approximate recoverability and relative entropy in quantum field theory,
     Lett. Math. Phys. 112 (2022), 26.

[10] T. Faulkner, S. Hollands, B. Swingle, and Y. Wang, Approximate recovery and relative entropy I:
     General von Neumann subalgebras, Commun. Math. Phys. 389 (2022), 349–397.

[11] O. Fawzi and R. Renner, Quantum conditional mutual information and approximate Markov chains,
     Commun. Math. Phys. 340 (2015), 575–611.

[12] L. Gao and M. M. Wilde, Recoverability for optimized quantum f -divergences, J. Phys. A: Math.
     Theor. 54 (2021), 385302.

[13] R. Haag, Local Quantum Physics: Fields, Particles, Algebras, 2nd ed., Springer, Berlin (1996).

[14] U. Haagerup, The standard form of von Neumann algebras, Math. Scand. 37 (1975), 271–283.

[15] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter, Universal recovery maps and approximate
     sufficiency of quantum relative entropy, Ann. Henri Poincaré 19 (2018), 2955–2978.

[16] M. Ohya and D. Petz, Quantum Entropy and Its Use, Springer, Berlin (1993).

[17] I. Peschel, Calculation of reduced density matrices from correlation functions, J. Phys. A: Math. Gen.
     36 (2003), L205–L208.

[18] D. Petz, Sufficiency of channels over von Neumann algebras, Quart. J. Math. Oxford 39 (1988),
     97–108.

[19] D. Sutter, M. Tomamichel, and A. W. Harrow, Strengthened monotonicity of relative entropy via
     pinched Petz recovery map, IEEE Trans. Inf. Theory 62 (2016), 2907–2913.

[20] A. Uhlmann, The “transition probability” in the state space of a ∗ -algebra, Rep. Math. Phys. 9 (1976),
     273–279.

[21] J. Yngvason, The role of type III factors in quantum field theory, Rep. Math. Phys. 55 (2005), 135–147.


                                                     14


[22] L. Eriksson, Modular Recovery from Split Inclusions: A B-minimal Bridge from QFT Collar Geome-
     try to Approximate State Reconstruction, ARR-2026-5BJDY6QKSH9QBTQS v1 / ai.viXra:2601.0034
     (2026).

[23] L. Eriksson, Companion clustering–recovery series: ai.viXra:2512.0060, 2512.0101, 2601.0007,
     2601.0020, 2601.0031 (2025–2026).


                                                15
