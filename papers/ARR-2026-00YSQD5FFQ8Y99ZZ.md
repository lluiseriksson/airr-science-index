# Exact Flat-Moduli Geometry, Background-Field Wilson Hessian, and Finite-Volume Spectral Foundations for Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/](https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/ARR-2026-00YSQD5FFQ8Y99ZZ-v2.pdf](https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/ARR-2026-00YSQD5FFQ8Y99ZZ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-00YSQD5FFQ8Y99ZZ` (`v2`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, lattice Yang-Mills theory, flat connections, Wilson Hessian, Morse-Bott theory, Kogut-Susskind Hamiltonian, Osterwalder-Seiler transfer matrix, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.49/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202600ysqd5ffq8y99zz.v2](https://n2t.net/ark:/77985/a1arr202600ysqd5ffq8y99zz.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Flat-Moduli Geometry, Background-Field Wilson Hessian, and Finite-Volume Spectral Foundations for Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-00YSQD5FFQ8Y99ZZ (v2). https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/

```bibtex
@article{arr_2026_00ysqd5ffq8y99zz,
  author  = {Lluis Eriksson},
  title   = {{Exact Flat-Moduli Geometry, Background-Field Wilson Hessian, and Finite-Volume Spectral Foundations for Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-00YSQD5FFQ8Y99ZZ (v2)},
  url     = {https://airr.science/papers/ARR-2026-00YSQD5FFQ8Y99ZZ/},
}
```

## Abstract

We rigorously repair every mathematical, geometric, and spectral defect documented in the Version 1 erratum of ARR-2026-00YSQD5FFQ8Y99ZZ (ai.viXra:2602.0035) for lattice SU(N) Yang-Mills theory on a finite periodic d-torus Lambda_L = (Z/LZ)^d, establishing an exact stratified flat-moduli and background-field foundation while keeping all infinite-volume and continuum claims strictly conditional. First, distinguishing total loop holonomies g_mu = exp(i*Theta_mu) from per-link flat representatives U_mu(x) = exp(i*Theta_mu/L), we prove (Theorem 2.2) the exact induced metric scaling g_M(dTheta, dTheta) = L^{d-2} sum_mu ||dTheta_mu||_t^2 (correcting Version 1's L^d), prove that M_flat(Lambda_L, SU(N)) ~= T^d/S_N is connected and purely toral for all N >= 2 and d >= 1 -- specializing for SU(2) to (S^1)^d/Z_2 under simultaneous Weyl inversion Theta -> -Theta with exactly 2^d central orbifold singularities Theta in {0, pi}^d (correcting Version 1's reflection theta_mu -> pi - theta_mu) -- and prove the exact centralizer non-Cartan zero-mode count d(dim z_Theta - r). Second, expanding the Wilson potential around any flat background Theta, we prove (Theorem 3.1) the exact Hermitian rank-1-perturbed Fourier-root Hessian H_{mu,nu}(k,alpha;Theta) = lambda_alpha(k;Theta) delta_{mu,nu} - z_mu conj(z_nu) with exact longitudinal null vector v_long = z(k,alpha;Theta) and covariant eigenvalue lambda_alpha(k;Theta) = sum_mu 4 sin^2((k_mu + alpha(Theta_mu)/L)/2) (refuting Version 1's additive sine split via the exact cross-term identity), show that covariantly constant root modes sit at the shifted momentum k_mu*(alpha,Theta) = -alpha(Theta_mu)/L (mod 2pi) (nonzero at nontrivial central holonomies, refuting Version 1's k != 0 cutoff and proving it breaks Z_2 center symmetry), derive the exact kernel dimension dim ker H(Theta) = L^d dim G + (d-1) dim z_Theta, classify singular flat tangent cones versus strictly positive quartic commutator directions (eps^4 L^d / (2 g^2)) sum_{mu<nu} ||[X_mu, X_nu]||_HS^2, and derive the un-double-counted Faddeev-Popov one-loop effective potential V_{1-loop}(Theta) = ((d-2)/2) sum_{(k,alpha) in S_perp(Theta)} ln lambda_alpha(k;Theta) (identically zero in d = 2, Z(SU(N))^d center-symmetric, and exhibiting Luscher-van Baal logarithmic toron attraction for d >= 3). Third, bypassing quotient singularities via the exact pullback isometry L^2(B_L, nu) ~= L^2(A_L, d mu_Haar)^{G_L}, we prove (Theorem 4.1) unconditional fixed-volume mass-gap positivity for both the Kogut-Susskind Hamiltonian and the Osterwalder-Seiler Wilson transfer matrix, identify the exact normalized pushforward density d nu = Vol(A_L)^{-1} w d Vol_{B_L} and orbit-volume geometric drift -<nabla ln w, nabla.> on the principal stratum B_L^{reg} (d_s >= 2), and formulate a non-circular conditional dyadic RG bridge on admissible volumes L in 2^{n_max} N_{>=1} with reduced prefactor c_0' in (0, c_0]. Sixteen finite algebraic and combinatorial theorem cores are formally checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/MorseBottLatticeGauge.lean, 0 sorry, 0 warnings), corroborated by an AST-audited zero-float 40-digit mpmath/SymPy suite (artifacts/verify_zero_float.py) verifying the exact 72x72 SU(2) Wilson Hessian spectrum and complex Fourier-root block H = lambda I - z z^dag on 2^3 to < 10^{-37}, one-loop center symmetry, and the exact SU(2) character-expansion transfer-matrix gap Delta(beta) = -ln(I_2(beta)/I_1(beta)).

## Full Text

AIRR.SCIENCE · ARR-2026-00YSQD5FFQ8Y99ZZ v2 [Quantum Physics] 12 Dec 2026


        Exact Flat-Moduli Geometry, Background-Field
         Wilson Hessian, and Finite-Volume Spectral
          Foundations for Lattice Yang–Mills Theory
                                                   Lluis Eriksson
                                   Independent Researcher, Östersund, Sweden
                                            editor@airr.science

                                                12 December 2026
              (Version 2 ; supersedes ARR-2026-00YSQD5FFQ8Y99ZZ v1 / ai.viXra:2602.0035)


                                                      Abstract
             We rigorously repair every mathematical, geometric, and spectral defect documented in
        the Version 1 erratum of ARR-2026-00YSQD5FFQ8Y99ZZ (ai.viXra:2602.0035) for lattice
        SU (N ) Yang–Mills theory on a finite periodic d-torus ΛL = (Z/LZ)d , establishing an exact
        stratified flat-moduli and background-field foundation while keeping all infinite-volume and
        continuum claims strictly conditional. First, distinguishing total loop holonomies gµ = exp(iΘµ )
        from per-link flat representatives Uµ (x) = exp(iΘµ /L), we prove (Theorem 2.2) the exact in-
                                                      Pd
        duced metric scaling gM (δΘ, δΘ) = Ld−2 µ=1 ∥δΘµ ∥2t (correcting Version 1’s Ld ), prove that
        Mflat (ΛL , SU (N )) ∼= T d /SN is connected and purely toral for all N ≥ 2 and d ≥ 1—specializing
        for SU (2) to (S ) /Z2 under simultaneous Weyl inversion Θ 7→ −Θ with exactly 2d central
                          1 d

        orbifold singularities Θ ∈ {0, π}d (correcting Version 1’s reflection θµ 7→ π − θµ )—and prove
        the exact centralizer non-Cartan zero-mode count d(dim zΘ − r). Second, expanding the Wil-
        son potential around any flat background Θ, we prove (Theorem 3.1) the exact Hermitian
        rank-1-perturbed Fourier–root Hessian Hµν (k, α; Θ) = λα (k; Θ)δµν − zµ (k, α; Θ)zν (k, α; Θ)
        with exact longitudinal null vector vlong = z(k, α; Θ) and covariant eigenvalue λα (k; Θ) =
        Pd           2
            µ=1 4 sin ((kµ + α(Θµ )/L)/2) (refuting Version 1’s additive sine split via the exact cross-
        term identity), show that covariantly constant root modes sit at the shifted momentum
        kµ∗ (α, Θ) ≡ −α(Θµ )/L (mod 2π) (nonzero at nontrivial central holonomies, refuting Version 1’s
        k ̸= 0 cutoff and proving it breaks Z2 center symmetry), derive the exact kernel dimension
        dim ker H(Θ) = Ld dim G+(d−1) dim zΘ , classify singular flat tangent cones versus strictly pos-
                                                4 d P
        itive quartic commutator directions ϵ2gL2                      2
                                                       µ<ν ∥[Xµ , Xν ]∥HS , and derive the un-double-counted
        Faddeev–Popov one-loop effective potential V1-loop (Θ) = d−2
                                                                             P
                                                                         2     (k,α)∈S⊥ (Θ) ln λα (k; Θ) (identi-
        cally zero in d = 2, Z(SU (N ))d center-symmetric, and exhibiting Lüscher–van Baal logarithmic
        toron attraction for d ≥ 3). Third, bypassing quotient singularities via the exact pullback
        isometry L2 (BL , ν) ∼= L2 (AL , dµHaar )GL , we prove (Theorem 4.1) unconditional fixed-volume
        mass-gap positivity for both the Kogut–Susskind Hamiltonian and the Osterwalder–Seiler Wilson
        transfer matrix, identify the exact normalized pushforward density dν = Vol(AL )−1 w d VolBL
                                                                                          reg
        and orbit-volume geometric drift −⟨∇ ln w, ∇·⟩ on the principal stratum BL            , and formulate a
                                                                                       nmax
        non-circular conditional dyadic RG bridge on admissible volumes L ∈ 2                N≥1 with reduced
        prefactor c′0 ∈ (0, c0 ]. Sixteen finite algebraic and combinatorial theorem cores are formally
        checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/MorseBottLatticeGauge.lean, 0
        sorry, 0 warnings), corroborated by an AST-audited zero-float 40-digit mpmath/SymPy suite
        (artifacts/verify_zero_float.py) verifying the exact 72 × 72 SU (2) Wilson Hessian spec-
        trum and complex Fourier–root block H = λI −zz † on 23 to < 10−37 , one-loop center symmetry,
        and the exact SU (2) character-expansion transfer-matrix gap ∆(β) = − ln(I2 (β)/I1 (β)).


                                                           1


1    Introduction and Revision Ledger
The low-energy spectral structure of lattice Yang–Mills theory on a finite periodic d-torus
ΛL = (Z/LZ)d [12, 5, 7] is governed at weak coupling by the stratified space of flat connec-
tions Mflat (ΛL , G) = Hom(Zd , G)/G [6, 9, 10]. Because generic flat connections have minimal
centralizer (the maximal torus T ) whereas central holonomies have enhanced centralizer equal to
the full group G, the configuration orbit space BL = AL /GL and its flat locus Mflat are stratified
orbifolds rather than smooth manifolds.
    Version 1 of this record (ARR-2026-00YSQD5FFQ8Y99ZZ v1 / ai.viXra:2602.0035) attempted
a Morse–Bott spectral reduction on BL but suffered from eight concrete mathematical and structural
defects cataloged in its own erratum: (1) conflating total loop holonomy Θµ with the per-link angle
Θµ /L, losing factors of L in both the covariant symbol and the moduli metric; (2) misidentifying
the SU (2) Weyl quotient as [0, π]d /Z2 under θµ 7→ π − θµ ; (3) claiming an invalid additive split
4 sin2 ((k + ϕ)/2) = 4 sin2 (k/2) + 4 sin2 (ϕ/2); (4) miscounting non-Cartan centralizer zero modes as
d(Nc2 − 1 − r) and assuming all covariantly constant modes sit at k = 0; (5) treating singular central
points as having an ordinary normal bundle; (6) double-counting the Faddeev–Popov determinant
and using a k ̸= 0 cutoff that misses shifted zero modes; (7) conflating the physical pushforward
measure dν = π∗ dµHaar with Riemannian volume d VolBL on the singular quotient; and (8) creating
a circular dependency loop with ai.viXra:2602.0033 while dropping the dyadic admissibility
quantifier L ∈ 2nmax N and the reduced prefactor c′0 in its conditional RG inequality.
    This Version 2 completely rebuilds the mathematical foundations from first principles, closing
every defect cleanly and transparently (Table 1). We emphasize upfront that no unconditional
infinite-volume or continuum 4D Yang–Mills mass gap is claimed: Theorems 2.2, 3.1, and
4.1(a)–(b) are unconditional exact theorems on finite periodic lattices ΛL , whereas Theorem 4.1(c)
is an explicitly conditional, non-circular dyadic RG scaling bridge whose terminal-scale and blocking
hypotheses remain open.


2    Exact Flat-Moduli Geometry and Centralizer Stratification
Let G = SU (N ) (N ≥ 2) with compact Lie algebra g = su(N ) of dimension D = N 2 − 1 and
rank r = N − 1, equipped with the Ad-invariant inner product ⟨X, Y ⟩g := 2 Tr(X † Y ) (so that for
G = SU (2) the generators Ta = 12 σa satisfy ⟨Ta , Tb ⟩g = δab ). Fix a maximal torus T ⊂ G with Lie
algebra t ⊂ g and root decomposition gC = tC ⊕ α∈Φ gα , where roots α ∈ Φ ⊂ t∗ are normalized
                                                   L

so that Ad(exp(iH))Eα = eiα(H) Eα for H ∈ t. We fix the following uniform convention throughout
the paper.

Definition 2.1 (Uniform Holonomy and Root Convention). Throughout this paper, we parameter-
ize the maximal torus of G = SU (2) by exp(iΘσ3 ) = exp(i(2Θ)T3 ) with Θ ∈ R/2πZ, so that the
single positive root α+ ∈ Φ+ acts on H = Θσ3 by α+ (H) = 2Θ and the center Z(SU (2)) = {±1}
corresponds to Θ ∈ {0, π} (mod 2π) (where α+ (Θ) = 2Θ ∈ 2πZ). For general G = SU (N ),
we identify t = {H = diag(h1 , . . . , hN ) ∈ RN : N
                                                   j=1 hj = 0} via g = exp(iH) ∈ T , with in-
                                                  P
                    ′              ′
ner product ⟨H, H ⟩t := 2 Tr(HH ) and roots αab (H) = ha − hb (1 ≤ a ̸= b ≤ N ). In SU (2),
H = diag(Θ, −Θ) = Θσ3 satisfies α12 (H) = 2Θ and ⟨H, H⟩t = 4Θ2 ; whenever G = SU (2), we
write Θµ ∈ R/2πZ for the scalar holonomy angle and Θµ σ3 ∈ t for the corresponding Cartan
matrix.

    Let ΛL = (Z/LZ)d (L ≥ 2, d ≥ 2) be the d-dimensional periodic cubic lattice with vertex set
VL (|VL | = Ld ), oriented link set EL (|EL | = dLd ), and unoriented plaquette set PL (|PL | = d2 Ld ).
The configuration space is the compact connected smooth manifold AL := GEL , endowed with
the bi-invariant product Riemannian metric ∥δA∥2AL := x∈VL dµ=1 ⟨δAµ (x), δAµ (x)⟩g (where
                                                              P       P

Uµ (x) 7→ Uµ (x) exp(i δAµ (x))) and normalized product Haar measure dµHaar . The gauge group
GL := GVL acts smoothly by isometries via (h · U )µ (x) := h(x)Uµ (x)h(x + µ̂)−1 , and the magnetic

                                                   2


Topic               Version 1 Defect (2602.0035 Er-           Version 2 Exact Resolution
                    ratum)

Holonomy vs. link   One symbol θ for both; metric printed          P Θµ (loop) and Θµ /L (link); exact metric
                                                            Distinct
angle               Ld .                                    Ld−2 µ ∥δΘµ ∥2 (Theorem 2.2(a)).
SU (2) / SU (N )    Misidentified θµ 7→ π − θµ ; imprecise  Exact connected purely toral Mflat (ΛL , SU (N )) ∼   =
flat moduli         SU (N ) flat-moduli statement.          T d /SN for all N ≥ 2, d ≥ 1; for SU (2), (S 1 )d /Z2
                                                            under simultaneous inversion Θ 7→ −Θ (2d central
                                                            orbifold points) (Theorem 2.2(b)).
Covariant Hessian   False additive split 4 sin2 (k/2) + Exact Hermitian rank-1 block Hµν          P = λα2 δµν −
                    4 sin2 (ϕ/2) and missing 1/L shift.     zµ zν , null vector vlong = z, λα =      µ
                                                                                                       4 sin ((kµ +
                                                            α(Θµ )/L)/2) + exact cross-term identity (Theo-
                                                            rem 3.1(a)).
Zero-mode count                                        ̸ 0 Exact count d(dim zΘ − r) at shifted kµ∗ ≡ −α(Θµ )/L
                    Printed d(Nc2 − 1 − r) at k = 0; k =
& labels            cutoff missed central modes.            (mod 2π); exact dim ker H = Ld dim G + (d −
                                                            1) dim zΘ (Theorem 3.1(b)).
                                                                                    4 d P
Singular strata     Treated as smooth normal bundle.        Exact quartic form ϵ2gL2      µ<ν
                                                                                              ∥[Xµ , Xν ]∥2HS : com-
                                                            muting flat tangent cone vs. quartic confinement
                                                            (Theorem 3.1(c)).
Faddeev–Popov &     Double-counted ghost det; k ̸= 0 cut- Exact net exponent (d − 2)/2 on S⊥ (Θ) = {λα > 0};
cutoff              off broke Z2 center symmetry.           V1-loop ≡ 0 in d = 2; exact Z2 center symmetry &
                                                            toron attraction (Theorem 3.1(d)).
Measure & fixed-    Singular L2 (B, d VolB ) without drift; Pullback isometry L2 (BL , ν) ∼   = L2 (AL , µHaar )GL ,
vol gap             circular (H1)/(H-FACT).                 unconditional fixed-L gap,           exact dν         =
                                                            Vol(AL )−1 w d VolBL & drift −⟨∇ ln w, ∇·⟩, non-
                                                            circular dyadic RG bridge with c′0 (Theorem 4.1).
Verification        Unbundled external script; tested 16 Lean 4.36.0 theorems (zero Mathlib, 0 sorry)
                    only at Θ = 0.                          + 40-digit zero-float suite testing Θ = 0, Θ =
                                                            (π, π, π), and generic Θ = (π/2, π/3, π/5) to < 10−39 .

Table 1: Exact defect-by-defect resolution ledger comparing Version 1 and Version 2 of
ARR-2026-00YSQD5FFQ8Y99ZZ.

Wilson potential (in the Version 1 normalization matching g12 (N −Re Tr Uµν ); note that the standard
                                 β                                  2
                                    p (N − Re Tr Up ) with β = 2N/g carries the conventional
                                        P
Euclidean Wilson action SW = N
          2
factor 2/g , which rescales Vpot and the dispersion speed of light by 2 without changing any
dimensionless Hessian spectrum or qualitative gap statement) is
               1 X       X                     
Vpot (U ) :=                   N −Re Tr Uµν (x)   ,               Uµν (x) := Uµ (x)Uν (x+ µ̂)Uµ (x+ ν̂)† Uν (x)† .
               g 2 x∈V 1≤µ<ν≤d
                     L
                                                                                          (1)
The flat locus is Aflat
                      L := {U ∈ A L : U µν (x) = 1 ∀(x, µ, ν)}, and the flat moduli space  is
                   flat  ∼      d
Mflat (ΛL , G) := AL /GL = Hom(Z , G)/G.

Theorem 2.2 (Flat-Moduli Geometry, Ld−2 Metric Scaling, and Centralizer Stratification). Let
G = SU (N ) (N ≥ 2) on ΛL = (Z/LZ)d (L ≥ 2, d ≥ 2).

 (a) (Total holonomy vs. per-link representative and exact Ld−2 metric.) Every commuting toral
     d-tuple of total loop holonomies gµ = exp(iΘµ ) ∈ T (Θ = (Θ1 , . . . , Θd ) ∈ td ) is realized by
     the translation-invariant flat lattice connection
                                                     Θµ
                                                         
                           Uµ(0) (x; Θ) := exp i                    (x ∈ VL , µ = 1, . . . , d),                 (2)
                                                     L
                                                                        (0)
     whose ordered product around the µ-cycle is L−1
                                                              Q
                                                         t=0 Uµ (tµ̂; Θ) = exp(iΘµ ) = gµ . For any
     infinitesimal variation δΘ ∈ td , the per-link tangent vector is δAµ (x) = δΘµ /L (automatically


                                                        3


     horizontal with respect to the exact adjoint D∗ (Θ) in (8), i.e., (D∗ (Θ)δA)(x) = 0), so the
     induced Riemannian metric in total-holonomy coordinates is
                                                     d                                         d
                                                         δΘµ δΘµ
                                                   X X                                         X
                            gM (δΘ, δΘ) =                                ,             = Ld−2          ∥δΘµ ∥2t ,              (3)
                                                   x∈VL µ=1
                                                                     L        L   t             µ=1

     scaling as L0 = 1 in d = 2, L1 in d = 3, and L2 in d = 4, with volume scaling Vol(Mflat ) ∝
         d(d−2)
                r
     L      2       .
 (b) (Exact purely toral SU (N ) flat moduli and SU (2) simultaneous Weyl orbifold.) For every
     G = SU (N ) (N ≥ 2) and every d ≥ 1, every pairwise commuting d-tuple (g1 , . . . , gd ) ∈
     SU (N )d is simultaneously conjugate in SU (N ) into the maximal torus T , so the flat moduli
     space is connected and purely toral:

                                     Mflat (ΛL , SU (N )) ∼
                                                          = T d /SN                   (N ≥ 2, d ≥ 1),                          (4)

     where the Weyl group SN = NSU (N ) (T )/T acts diagonally on all d factors. In particular, for
     G = SU (2) (T ∼= S 1 , S2 = Z2 ),

                                               Mflat (ΛL , SU (2)) ∼
                                                                   = (S 1 )d /Z2 ,                                             (5)

     where Z2 acts by simultaneous inversion (Θ1 , . . . , Θd ) 7→ (−Θ1 , . . . , −Θd ) (mod 2π) (not by
     Θµ 7→ π − Θµ ), with exactly 2d orbifold fixed points at the central holonomies Θ ∈ {0, π}d .
     (Non-toral flat connected components of Borel–Friedman–Morgan type [2] arise only for
     non-simply-connected quotients P SU (N ) = SU (N )/ZN with twisted ’t Hooft magnetic flux
     or for other compact Lie groups such as Spin(n) with n ≥ 7, not for periodic SU (N ).)
 (c) (Exact centralizer stratification and tangent-space partition.) At any flat toral background
     Θ ∈ td , the common stabilizer Lie algebra is
                                                                                                               M
                    zΘ :=    X ∈ g : Ad(gµ )X = X ∀µ = 1, . . . , d ,                     (zΘ )C = tC ⊕                 gα ,   (6)
                                                                                                               α∈ΦΘ

     where ΦΘ := {α ∈ Φ : α(Θµ ) ∈ 2πZ ∀µ}. Consequently, the space of covariantly constant
     non-Cartan perturbations dµ=1 (zΘ ∩ t⊥ ) has exact real dimension d(dim zΘ − r) (e.g., 2d
                                L

     for SU (3) with centralizer S(U (2) × U (1)) where dim zΘ = 4, r = 2, strictly smaller than
     Version 1’s 6d). The gauge-orbit tangent space TU (0) (GL · U (0) ) has dimension Ld D − dim zΘ ,
     and the total configuration tangent space splits orthogonally as

                        dLd D = Ld D − dim zΘ + d dim zΘ + (d − 1) Ld D − dim zΘ .
                                                                                                                   
                                                                                                                               (7)
                                      |       {z        }        |       {z   }       |           {z                }
                                          dim T gauge           dim T flat-ker                dim T trans

     Only on the smooth generic stratum (ΦΘ = ∅, dim zΘ = r) does T flat-ker coincide with
     the tangent space to a smooth moduli submanifold with normal bundle T trans ; at enhanced-
     centralizer strata (dim zΘ > r), Mflat is singular and has no ordinary normal bundle.
                                                        (0)
Proof. Part (a). Because the matrices Uµ (x; Θ) = exp(iΘµ /L) ∈ T are site-independent and
                                               (0)
commute with one another, every plaquette Uµν (x) = 1 is flat, and the holonomy around any
µ-cycle is (exp(iΘµ /L))L = exp(iΘµ ). The exact Hilbert-space adjoint of D(Θ) : gVL → gEL in (9)
with respect to ⟨·, ·⟩AL is
                                                     d                                             
                                 ∗
                                                     X
                                                              Aµ (x − µ̂) − Ad Uµ(0) Aµ (x) ,
                                                                                         
                                D (Θ)A (x) =                                                                                   (8)
                                                     µ=1


                                                                 4


                                   (0)†                                 (0)
        x,µ ⟨Aµ (x), ϕ(x+ µ̂)−Ad(Uµ )ϕ(x)⟩g =     x,µ ⟨Aµ (x− µ̂)−Ad(Uµ )Aµ (x), ϕ(x)⟩g . Because
        P                                        P
since
                                                            (0)
δAµ (x) = δΘµ /L is site-independent and lies in t, Ad(Uµ )δΘµ = δΘµ , so (D∗ (Θ)δA)(x) = 0
identically and δA is orthogonal to T gauge . Summing ∥δΘµ /L∥2t over all |VL | = Ld sites yields (3).
     Part (b). Every flat connection on ΛL is determined up to gauge equivalence by its commuting
cycle holonomies (g1 , . . . , gd ) ∈ SU (N )d . As pairwise commuting unitary (hence normal) matrices
on CN , g1 , . . . , gd are simultaneously diagonalizable by a unitary matrix V ∈ U (N ). Choosing any
N -th root ζ ∈ U (1) of det V and setting W := ζ −1 V ∈ SU (N ) conjugates all gµ simultaneously into
the diagonal maximal torus T ⊂ SU (N ). Two d-tuples in T d are simultaneously conjugate in SU (N )
if and only if they lie in the same orbit of NSU (N ) (T )/T =   ∼ SN acting diagonally, establishing (4).
For SU (2), the non-identity Weyl element w = iσ2 satisfies w exp(iΘµ σ3 )w−1 = exp(−iΘµ σ3 )
simultaneously for all µ = 1, . . . , d. A point Θ ∈ (R/2πZ)d is fixed by Θ 7→ −Θ (mod 2π)
iff 2Θµ ≡ 0 (mod 2π) for every µ, i.e., Θµ ∈ {0, π}, yielding exactly 2d fixed points (whereas
Version 1’s Θµ 7→ π − Θµ fixes {π/2, 3π/2}d , which are not central).
     Part (c). Since Ad(gµ ) acts trivially on tC and by multiplication by eiα(Θµ ) on gα , Ad(gµ )Eα =
Eα for all µ iff α(Θµ ) ∈ 2πZ for all µ, proving (6). The stabilizer of U (0) (Θ) in GL = GVL consists
                                                               (0)†    (0)
of gauge transformations h(x) satisfying h(x + µ̂) = Uµ h(x)Uµ for all x, µ; iterating L times
                                                                 (0)
along each cycle forces h(x) to commute with gµ = (Uµ )L for all µ, so h(0) ∈ ZG (g1 , . . . , gd )
determines h(x) uniquely. Thus the Lie algebra of the gauge stabilizer has dimension dim zΘ ,
giving dim T gauge = dim GL − dim zΘ = Ld D − dim zΘ , and (7) is an exact arithmetic identity.


3       Exact Background-Field Wilson Hessian and One-Loop Deter-
        minant
                                                                                     (0)
We now expand the Wilson potential (1) around any flat toral background Uµ (x; Θ) = exp(iΘµ /L)
                         (0)
by writing Uµ (x) = Uµ (x; Θ) exp(iAµ (x)) with Aµ (x) ∈ g (Hermitian generators Aµ = a Aµ,a Ta ,
                                                                                         P

Tr(Ta Tb ) = 12 δab ). Define the background covariant forward difference operator on g-valued fields
by
                                Dµ (Θ)ϕ (x) := ϕ(x + µ̂) − Ad Uµ(0)† ϕ(x).
                                                                   
                                                                                                  (9)
                                               (0)   (0)                                       (0)   (0)
On each plaquette (x, µ, ν), because [Uµ , Uν ] = 0, conjugating Uµν (x) by (Uµ Uν )† yields

(Uµ(0) Uν(0) )† Uµν (x)(Uµ(0) Uν(0) ) = exp iFµν (x)+O(A2 ) ,
                                                                                                         
                                                             Fµν (x) = Dµ (Θ)Aν (x)− Dν (Θ)Aµ (x).
                                                                                                    (10)
Consequently, using N − Re Tr eiF = 12 Tr(F 2 ) + O(F 4 ) = 14 ∥F ∥2g + O(F 4 ), the quadratic expansion
of Vpot around U (0) (Θ) is
                              1 X     X                            1
    Vpot U (0) eiA                         ∥Fµν (x)∥2g + O(A3 ) =      ⟨A, H(Θ)A⟩AL + O(A3 ),
                     
                         =     2
                                                                                                           (11)
                             4g x∈V 1≤µ<ν≤d                       4g 2
                                    L


where H(Θ) is the dimensionless positive-semidefinite Wilson Hessian operator (so that 2g 2 Vpot (U (0) eiA ) =
1                     3
2 ⟨A, H(Θ)A⟩AL + O(A )).

Theorem 3.1 (Exact Wilson Hessian, Covariant Zero-Mode Labels, Quartic Cone, and Un-Dou-
ble-Counted One-Loop Determinant). Let G = SU (N ) (N ≥ 2) on ΛL = (Z/LZ)d (L ≥ 2, d ≥ 2)
and let Θ ∈ td be any flat toral background.
 (a) (Exact Fourier–root Hessian and refutation of Version 1’s additive sine split.) In the discrete
     Fourier basis k ∈ Λb := ( 2π Z/2πZ)d and Cartan–Weyl root basis α ∈ {0} ∪ Φ (where α = 0
                         L     L
     has multiplicity r = rank(G)), the dimensionless Hessian H(Θ) is block-diagonal with d × d
     Hermitian blocks

                                Hµν (k, α; Θ) = λα (k; Θ) δµν − zµ (k, α; Θ) zν (k, α; Θ),                 (12)

                                                           5


                                                                                                                 kµ +α(Θµ )/L 
    where zµ (k, α; Θ) := eikµ − e−iα(Θµ )/L satisfies |zµ (k, α; Θ)|2 = 4 sin2                                       2         and the
    exact covariant Laplacian eigenvalue is
                                                   d                            d
                                                                                                   kµ + α(Θµ )/L
                                                   X                            X                                   
                           λα (k; Θ) :=                  |zµ (k, α; Θ)|2 =            4 sin2                     .                  (13)
                                                   µ=1                          µ=1
                                                                                                         2

    For every mode (k, α) with λα (k; Θ) > 0, H(k, α; Θ) has exactly 1 longitudinal gauge zero
    mode vlong = z(k, α; Θ) (corresponding to infinitesimal gauge variations Dµ (Θ)ϕ) and (d − 1)
    transverse eigenvectors satisfying ⟨z(k, α; Θ), v⟩ := dν=1 zν (k, α; Θ) vν = 0, all with exact
                                                          P

    eigenvalue λα (k; Θ). Setting ϕµ := α(Θµ )/L, the exact trigonometric expansion

                     k µ + ϕµ                          kµ          ϕµ                            kµ      ϕµ
                                                                                                                       
             2                                 2
     4 sin                           = 4 sin              + 4 sin2    + 2 sin kµ sin ϕµ − 8 sin2    sin2                            (14)
                         2                              2           2                             2       2

    exhibits the exact cross-term obstruction refuting Version 1’s additive split (e.g., on the
    smooth SU (2) stratum at L = 6, Θµ = π2 σ3 , α+ (Θµ ) = π, kµ = π/3, (13) gives 2 whereas the
                           √
    additive sum gives 3 − 3 ≈ 1.26795).
(b) (Exact gauge-covariant zero-mode labels and Hessian kernel dimension.) A mode (k, α)
    satisfies λα (k; Θ) = 0 if and only if α ∈ {0} ∪ ΦΘ and

                                                                 α(Θµ )
                                kµ ≡ kµ∗ (α, Θ) := −                        (mod 2π)                (µ = 1, . . . , d).             (15)
                                                                   L
    In particular, at nontrivial central holonomies such as SU (2) with gµ = −1 (Θµ = πσ3 ,
    α± (Θµ ) = ±2π), the covariantly constant root zero modes sit at the nonzero momentum
    kµ∗ = ∓2π/L ̸≡ 0 (mod 2π) (while λα± (0; Θ) = 4d sin2 (π/L) > 0), refuting Version 1’s k ̸= 0
    cutoff. Summing all longitudinal and covariantly constant zero modes gives the exact kernel
    dimension

                       dim ker H(Θ) = Ld D − dim zΘ + d dim zΘ = Ld D + (d − 1) dim zΘ .
                                                                        
                                                                                                                                    (16)

(c) (Exact quartic tangent-cone classification at singular centralizer strata.) Let X = (X1 , . . . , Xd ) ∈
    zdΘ parameterize a covariantly constant perturbation in ker H(Θ) via Aµ (x) := P (x +
                                                  (0)
    µ̂)−1 Xµ P (x + µ̂), where P (x) := dρ=1 (Uρ )xρ ∈ T is defined on the universal-cover lift
                                         Q

    x ∈ Zd (multi-valued on ΛL when gρ ̸= 1, while Aµ (x) itself is strictly ΛL -periodic be-
    cause Ad(gρ )Xµ = Xµ , and satisfies Dν (Θ)Aµ = 0 on every link). Expanding the Wilson
    potential (1) to fourth order in ϵ yields

                                                                ϵ4 Ld X
                                    Vpot U (0) eiϵA                           ∥[Xµ , Xν ]∥2HS + O(ϵ6 ),
                                                        
                                                            =                                                                       (17)
                                                                 2g 2 1≤µ<ν≤d

    where ∥Y ∥2HS = Tr(Y † Y ). Thus commuting tuples ([Xµ , Xν ] = 0 ∀µ, ν, including all single-
    direction non-Cartan perturbations Xµ = cµ E) lie in the singular flat tangent cone with
    Vpot ≡ 0, whereas non-commuting tuples experience strictly positive quartic confinement
    scaling as ϵ4 .
(d) (Exact un-double-counted Faddeev–Popov determinant and Z(SU (N ))d -center-symmetric
    one-loop potential.) Let S⊥ (Θ) := {(k, α) ∈ Λ   b × ({0} ∪ Φ) : λ (k; Θ) > 0} be the
                                                      L                   α
    exact gauge-covariant transverse mode set. In background-field Feynman gauge (adding
      1 P      ∗         2
     4g 2 x ∥(D (Θ)A)(x)∥g using the exact adjoint (8) to (11)), the gauge-fixed quadratic oper-
    ator is λα (k; Θ) 1d (contributing det′ (−∆Θ )−d/2 ), while the Faddeev–Popov ghost Jacobian


                                                                     6


      contributes det′ (−∆Θ )+1 (one power, not two). Their exact ratio is det′ (−∆Θ )−(d−2)/2 ,
      giving the un-double-counted one-loop effective potential
                           d−2     X                     d−2                         X
          V1-loop (Θ) =                   ln λα (k; Θ) =                                        ln λα (k; Θ) + const,     (18)
                            2 (k,α)∈S (Θ)                 2
                                            ⊥                                   α∈Φ, k∈ΛbL
                                                                                λα (k;Θ)>0

      which: (i) vanishes identically in d = 2 (zero propagating transverse polarizations); (ii) is
      strictly invariant under the Z(SU (N ))d center shifts Θµ 7→ Θµ + cµ where cµ ∈ t satisfies
      exp(icµ ) ∈ Z(SU (N )) (equivalently α(cµ ) ∈ 2πZ for all α ∈ Φ; for SU (2), Θµ 7→ Θµ + πσ3
      and Θµ 7→ πσ3 − Θµ ), whereas omitting only k = 0 breaks Z2 center symmetry; and (iii) for
      d ≥ 3 and G = SU (2) exhibits Lüscher–van Baal logarithmic attraction (d−2) ln∥Θ−Θc ∥2 →
      −∞ as Θ approaches any of the 2d central orbifold points Θc ∈ {0, π}d [11, 6, 3].
                                                                                                     (0)†
Proof. Part (a). On a Fourier–root mode Aµ (x) = eik·x Âµ Eα , Ad(Uµ )Eα = e−iα(Θµ )/L Eα ,
so (Dµ (Θ)Aν )(x) = zµ (k, α; Θ)eik·x Âν Eα with zµ = eikµ − e−iα(Θµ )/L . Computing |zµ |2 =
|ei(kµ +α(Θµ )/L) − 1|2 = 4 sin2 ((kµ + α(Θµ )/L)/2) and expanding the Hermitian quadratic form

      X                               d
                                     X              d
                                                    X                d
                                                                      X              2       d
                                                                                             X
             |zµ Âν − zν Âµ |2 =         |zρ |2         |Âµ |2 −
                                                                                                                      
                                                                            zµ Âµ       =           Âµ λα δµν − zµ zν Âν
   1≤µ<ν≤d                           ρ=1            µ=1               µ=1                    µ,ν=1


gives (12)–(13). For vlong = z, (Hz)µ = ( ρ |zρ |2 )zµ − zµ ( ν zν zν ) = 0 identically; for any
                                                          P                      P

transverse vector v satisfying ⟨z, v⟩ = ν zν vν = 0, (Hv)µ = λα (k; Θ)vµ . Expanding sin( k+ϕ
                                         P
                                                                                                2 )=
    k     ϕ       k     ϕ                         2         2
sin 2 cos 2 + cos 2 sin 2 and squaring using cos = 1 − sin gives (14).
                                  k +α(Θ )/L
    Part (b). λα (k; Θ) = 0 iff µ 2 µ        ∈ πZ for all µ, i.e., kµ ≡ −α(Θµ )/L (mod 2π). Since
      2π
kµ ∈ L Z/2πZ, such a kµ exists iff Lkµ ≡ −α(Θµ ) ≡ 0 (mod 2π), i.e., α ∈ {0} ∪ ΦΘ , and is then
uniquely given by (15). There are dim zΘ such zero-eigenvalue pairs (k ∗ (α, Θ), α), each contributing
d zero modes of H, while each of the remaining Ld D − dim zΘ pairs (k, α) ∈ S⊥ (Θ) contributes 1
longitudinal zero mode, yielding (16).
                                             (0)                              (0)
    Part (c). Because P (x + µ̂) = P (x)Uµ and P (x) commutes with Uµ , the perturbed link
                              (0)             (0)
variables satisfy Uµ (x) = Uµ eiϵAµ (x) = Uµ P (x + µ̂)−1 eiϵXµ P (x + µ̂) = P (x)−1 eiϵXµ P (x + µ̂).
Around any plaquette (x, µ, ν), all intermediate factors P (·) telescope identically:
                                                                      
                Uµν (x) = P (x)−1 eiϵXµ eiϵXν e−iϵXµ e−iϵXν P (x) = P (x)−1 eiB(ϵ) P (x),

                                                                                     3
where by Baker–Campbell–Hausdorff iB(ϵ) = −ϵ2 [Xµ , Xν ] − iϵ2 [Xµ + Xν , [Xµ , Xν ]] + O(ϵ4 ), so
B(ϵ) = ϵ2 B2 + ϵ3 B3 + O(ϵ4 ) is Hermitian (since Uµν (x) ∈ SU (N )), with Hermitian coefficients
B2 = i[Xµ , Xν ] and B3 = 2i [Xµ +Xν , B2 ]. Because B(ϵ) is Hermitian, all odd powers in Tr(1−eiB(ϵ) )
are purely imaginary, so

                                     1                     ϵ4
                                       Tr B(ϵ)2 + O(ϵ8 ) =    Tr(B22 ) + ϵ5 Tr(B2 B3 ) + O(ϵ6 ).
                                              
          Re Tr 1 − Uµν (x) =
                                     2                     2

By cyclicity of the trace, Tr(B2 B3 ) = 2i Tr(B2 [Xµ + Xν , B2 ]) = 0 identically, while B2† = B2 implies
Tr(B22 ) = Tr([Xµ , Xν ]† [Xµ , Xν ]) = ∥[Xµ , Xν ]∥2HS . Summing over all Ld sites yields (17).
    Part (d). On a Fourier–root mode Aµ (x) = eik·x Âµ Eα , the exact adjoint (8) has symbol
(D∗ (Θ)A)(x) = eik·x ( dµ=1 zµ (k, α; Θ) Âµ )Eα , because e−ikµ − e+iα(Θµ )/L = zµ (k, α; Θ). Adding
                        P

the Feynman gauge-fixing term 4g12 x ∥(D∗ (Θ)A)(x)∥2g therefore adds +zµ zν and cancels −zµ zν
                                         P

in (12) identically, leaving λα (k; Θ)1d on every (k, α) ∈ S⊥ (Θ). Integrating out the d real bosonic
components per (k, α) yields S⊥ λα (k; Θ)−d/2 , while the Faddeev–Popov Jacobian det′ (−∆Θ ) =
                                 Q

det′ (D∗ (Θ)D(Θ)) = S⊥ λα (k; Θ)+1 contributes +1 power (not +2), giving net exponent −(d−2)/2
                       Q


                                                              7


and (18). Under a center shift Θµ 7→ Θµ + cµ with α(cµ ) ∈ 2πZ, the per-link shift changes
by α(cµ )/L ∈ 2π L Z, which merely permutes ΛL and leaves the full sum over S⊥ (Θ) strictly
                                                 b
invariant. For SU (2) and Θ → Θc ∈ {0, π}d , the two modes α± at k = k ∗ (α± , Θc ) have
                          Θ −Θ
λα± (k ∗ ; Θ) = µ 4 sin2 ( µ L c,µ ) ∼ L42 ∥Θ − Θc ∥2 , contributing 2 · d−2   4            2 = (d −
                                                                                             
                                                                          2 ln L2 ∥Θ − Θc ∥
               P

2) ln∥Θ − Θc ∥2 + (d − 2) ln(4/L2 ) → −∞ for d ≥ 3.


4    Unconditional Fixed-Volume Mass Gap and Non-Circular Con-
     ditional RG Bridge
We now repair Section 5 and Section 6 of Version 1 completely: first proving unconditional fixed-
volume positivity without touching the singular quotient BL , then deriving the exact geometric
drift separating the physical measure dν = π∗ dµHaar from Riemannian volume d VolBL on BLreg ,
and finally stating the exact, non-circular conditional dyadic RG bridge.

Theorem 4.1 (Unconditional Fixed-Volume Gap, Orbit-Volume Drift, and Non-Circular Condi-
tional RG Bridge). Let G = SU (N ) (N ≥ 2) on a finite periodic spatial lattice ΛL = (Z/LZ)ds
(L ≥ 1, ds ≥ 1) with configuration manifold AL = GEL , normalized Haar measure dµHaar , gauge
group GL = GVL , orbit space BL = AL /GL , and pushforward measure ν := π∗ µHaar .
                                                                                                    ∼
 (a) (Pullback isometry and unconditional fixed-volume mass gap.) Pullback π ∗ : L2 (BL , ν) − →
       2             G                                                             2
     L (AL , dµHaar ) is a unitary isomorphism onto the GL -invariant subspace of L (AL , dµHaar ).
                      L

     Consequently, for every finite L ≥ 1 and every coupling g > 0 (resp. β > 0):
                                                        2
       (i) The Kogut–Susskind Hamiltonian HKS := g2 ℓ∈EL (−∆ℓ ) + Vpot (U ) is essentially self-
                                                            P

           adjoint on C ∞ (AL )GL with compact resolvent, positivity-improving semigroup e−tHKS
           (t > 0), unique strictly positive smooth ground state ψ0 ∈ C ∞ (AL )GL , and strictly
           positive mass gap ∆KS
                               L (g) := E1 − E0 > 0.
      (ii) The Osterwalder–Seiler Wilson transfer operator TL,β on L2 (AL , dµHaar )GL [7] is a
           self-adjoint, strictly positive-entry Hilbert–Schmidt integral operator with unique strictly
           positive ground state ΩL,β (eigenvalue λ0 > 0) and strictly positive mass gap mL (β) :=
           − ln(λ1 /λ0 ) > 0.

 (b) (Exact Doob ground-state measure and orbit-volume drift on BLreg .) Under the unitary ground-
     state transform Uψ0 f := f /ψ0 , HKS − E0 on L2 (AL , dµHaar )GL is unitarily equivalent to the
                                                2
     symmetric diffusion generator −Lµ0 = g2 (−∆AL − 2⟨∇ ln ψ0 , ∇·⟩) on L2 (AL , dµ0 )GL with
     exact physical ground-state probability measure dµ0 := ψ02 dµHaar (and identical spectral gap
                                  reg
     ∆KS
       L (g)). For ds ≥ 2, let AL := {U ∈ AL : StabGL (U ) = ∆(Z(G))} be the principal orbit-
     type stratum (where ∆(Z(G)) ⊂ GVL is the diagonally embedded center) and BLreg := Areg  L /GL .
     (When ds = 1, every connection is gauge-equivalent to a single cycle holonomy g1 ∈ G,
     so the principal stabilizer is conjugate to the maximal torus T rather than ∆(Z(G)), with
     Weyl-denominator density w ∝ α∈Φ+ sin2 (α(Θ)/2) on the interior of T /SN .) On BLreg (ds ≥
                                      Q

     2), since dµHaar = Vol(AL )−1 d VolAL , the pushforward Haar probability measure satisfies
     dν(x) = Vol(AL )−1 w(x) d VolBL (x) where w(π(U )) := Vol(GL · U ) > 0 is the unnormalized
     gauge-orbit volume density; hence the horizontal Laplacian ∆AL restricted to GL -invariant
     functions pushes forward to

                          −∆BL ,ν = −∆BL − ⟨∇ ln w, ∇·⟩            on Cc∞ (BLreg ),               (19)

     differing from the Riemannian Laplace–Beltrami operator −∆BL by the exact orbit-volume
     drift −⟨∇ ln w, ∇·⟩ (which vanishes only where w is constant).


                                                  8


  (c) (Non-circular conditional dyadic RG bridge.) Fix d = 4, G = SU (Nc ), β = 2Nc /g 2 , and
                                                                      24π 2
      one-loop beta-function coefficient b0 = 11N     c
                                                  48π 2
                                                        , C := 2b10 = 11N c
                                                                            . Suppose that for coupling
      g ∈ (0, g0 ] there exists an integer blocking depth nmax (g) ∈ N and constants c0 , Bbal , Krg > 0
      (independent of g and L) such that on every admissible dyadic lattice extent L ∈ 2nmax (g) N≥1
      (N≥1 := {1, 2, . . . }):
                                                                            2
       (H1) (UV running scale, Balaban [1, 4]): 2nmax (g) ≤ Bbal eC/g ;
                                                                                                 (n   )
       (H2) (Explicit terminal-scale transfer gap): the blocked physical transfer operator TL/2max
                                                                                                nmax on

              L2 (AL/2nmax , dµHaar )GL/2nmax has spectral gap mterm ≥ c0 > 0;
       (H3) (Explicit RG gap comparison): the bare physical transfer gap mL (β) on L2 (AL , dµHaar )GL
                                −1 2−nmax (g) m
            satisfies mL (β) ≥ Krg             term .

       Then for every g ∈ (0, g0 ] and every admissible dyadic volume L ∈ 2nmax (g) N≥1 ,
                                                 2                c0
                              mL (β) ≥ c′0 e−C/g ,      c′0 :=          > 0,                              (20)
                                                               Bbal Krg
       with c′0 strictly smaller than c0 whenever Bbal Krg > 1 (correcting Version 1’s unprimed
       Eq. (18)). Hypotheses (H1)–(H3) remain unproved open problems; in particular, flat-stratum
       Morse–Bott estimates alone cannot discharge (H2) uniformly in L without non-perturbative
       control of the 2d central orbifold singularities of Theorem 2.2(b).
Proof. Part (a). Since π : AL → BL is continuous and ν = π∗ µHaar , BL |f |2 dν = AL |f ◦π|2 dµHaar ;
                                                                            R            R

conversely every GL -invariant F ∈ L2 (AL )GL descends to BL , so π ∗ is unitary. On the compact
connected smooth Riemannian manifold AL = GEL with smooth potential Vpot ∈ C ∞ (AL ), the
                                    2
Schrödinger operator HKS = g2 (−∆AL ) + Vpot is essentially self-adjoint on C ∞ (AL ) with compact
resolvent and strictly positive heat kernel pt (U, U ′ ) > 0 for all t > 0 and U, U ′ ∈ AL (connectedness
+ smoothness of Vpot ). Because GL acts by Risometries preserving Vpot , averaging over GL yields
the gauge-invariant heat kernel pGt (U, U ′ ) = GL pt (U, h · U ′ ) dh > 0 on L2 (AL )GL . By the Perron–
Frobenius / Krein–Rutman theorem for positivity-improving compact semigroups [8, Thm. XIII.44],
the bottom eigenvalue E0 is simple with strictly positive smooth eigenfunction ψ0 ∈ C ∞ (AL )GL ,
and compactness of the resolvent ensures E1 > E0 , proving (i). For (ii), Osterwalder–Seiler [7]
prove that the temporal-gauge Wilson transfer matrix TL,β is a strictly positive self-adjoint operator
on L2 (AL )GL (because every irreducible SU (N ) character coefficient of the Wilson Boltzmann
         β
                 U
factor e N Re Tr   is strictly positive for β > 0) with continuous strictly positive integral kernel
                                 ′
Kβ (U, U ) = GL e−Sslab (U,h·U ) dh > 0 on compact AL × AL , hence Hilbert–Schmidt and positivity-
         ′
              R

improving; Krein–Rutman yields a simple strictly positive top eigenfunction ΩL,β with λ0 > λ1 > 0,
so mL (β) = − ln(λ1 /λ0 ) ∈ (0, ∞) is strictly positive and finite.
                                                                                 2
    Part (b). For any f ∈ C ∞ (AL )GL , expanding HKS (ψ0 f ) = E0 ψ0 f + g2 ψ0 (−∆AL f −2⟨∇ ln ψ0 , ∇f ⟩)
gives Uψ0 (HKS − E0 )Uψ−1  0
                              = −Lµ0 on L2 (AL , ψ02 dµHaar )GL . On the principal stratum Areg      L , the
quotient map π : Areg  L   →    B reg
                                  L   is a Riemannian   submersion     with   fiber GL · U of  unnormalized
volume  w(π(U   )) =  Vol(G   · U  ). Since dµ     = Vol(A   ) −1 d Vol    , the Riemannian   coarea formula
                            L                 Haar         L            AL
gives Areg (f ◦ π) dµHaar = Vol(AL )−1 Breg f (x) w(x) d VolBL (x), so for all f1 , f2 ∈ Cc∞ (BLreg ):
      R                                     R
          L                                 L
   Z                                                     Z
       reg
           ⟨∇(f1 ◦ π), ∇(f2 ◦ π)⟩ dµHaar = Vol(AL )−1     reg
                                                                ⟨∇f1 , ∇f2 ⟩ w d VolBL
    AL                                                   BL
                                                         Z
                                                   −1                                        
                                        = Vol(AL )        reg
                                                                f1 − ∆BL f2 − ⟨∇ ln w, ∇f2 ⟩ w d VolBL ,
                                                         BL

establishing (19) (with the constant Vol(AL )−1 dropping out of ∇ ln w).
    Part (c). Combining (H3), (H2), and (H1) directly on any admissible L ∈ 2nmax (g) N gives
                        −1 −nmax (g)            −1           2 −1        c0          2
           mL (β) ≥ Krg    2         mterm ≥ Krg   Bbal eC/g       c0 =          e−C/g ,
                                                                        Bbal Krg

                                                     9


which is (20) with no circular dependence on any companion record.


5     Formal Lean 4.36.0 Core and 40-Digit Zero-Float Verification
5.1   Standalone Zero-Mathlib Lean 4.36.0 Core (MorseBottLatticeGauge.lean)
The artifact artifacts/MorseBottLatticeGauge.lean compiles cleanly under lean -DwarningAsError=true
(Lean 4.36.0, pure Init, zero Mathlib, 0 sorry, 0 warnings, standard axioms [propext, Classical.choice,
Quot.sound] only) and formally machine-checks 16 core theorems matching Sections 2–4:

 1. total_vs_per_link_metric_exponent: exact Ld = Ld−2 L2 scaling (d = 2 ⇒ 1, d = 3 ⇒ L,
    d = 4 ⇒ L2 ).
 2. faddeev_popov_net_exponent: exact net one-loop exponent d − 2 (d = 2 ⇒ 0, d = 3 ⇒ 1,
    d = 4 ⇒ 2).
 3. hessian_kernel_dim_formula & su2_2cube_kernel_dims: (Ld D − z) + dz = Ld D + (d − 1)z,
    evaluating to 30 (central) and 26 (generic) for SU (2) on 23 .
 4. hessian_transverse_dim_identity: exact partition (Ld D − z) + dz + (d − 1)(Ld D − z) =
    dLd D.
 5. su3_enhanced_centralizer_count: d(4 − 2) = 2d < 6d = d(8 − 2) for SU (3) with S(U (2) ×
    U (1)).
 6. weyl_inversion_vs_pi_shift_distinct: refutes Version 1’s θ 7→ π − θ on Z/4Z.
 7. su2_central_orbifold_count: exact inductive proof of 2d central orbifold points on (S 1 )d /Z2 .
 8. GInt.hessian_rank1_longitudinal_null: exact Gaussian-integer proof that H(z)z = 0 for
    Hµν = λδµν − zµ zν in every dimension d.
 9. GInt.hessian_rank1_transverse_eigenvalue: exact proof that ⟨z, v⟩ =
                                                                                    P
                                                                                      ν zν v ν = 0   =⇒
    H(z)v = ( ρ |zρ |2 )v.
             P

10. covariant_zero_mode_nonzero_k_witness: formal proof that for SU (2) central holonomy
    gµ = −1 (L ≥ 2), k = 0 is nonzero while k = (L − 1) 2π
                                                        L ̸= 0 yields zero frequency.
11. sine_additive_split_exact_identity: exact polynomial identity behind (14).
12. quartic_scaling_ratio_16: exact (2ϵ)4 = 16ϵ4 quartic scaling.
13. doob_transform_gap_invariance, orbit_volume_drift_obstruction, and
    conditional_rg_prefactor_reduction: algebraic cores of Theorem 4.1(b)–(c).

Scope note: Lean 4.36.0 machine-checks these finite algebraic, Gaussian-integer, and combinatorial
cores over Z, N, and Z[i]; the manifold-theoretic, Baker–Campbell–Hausdorff, and Krein–Rutman
operator steps are proved analytically in Sections 2–4 and corroborated to 40 digits below.

5.2   40-Digit Zero-Float Verification (verify_zero_float.py)
The script artifacts/verify_zero_float.py enforces an AST self-audit confirming zero Python
floating-point literals or float() calls and executes all matrix, spectral, and Bessel calculations in
40-digit mpmath and exact SymPy arithmetic:

 (1) Exact 72 × 72 SU (2) Wilson Hessian on 23 (L = 2, d = 3): Built analytically from the
     plaquette Jacobians and cross-checked against direct SU (2) matrix-exponential symmetric
     finite differences V (ϵA)+V
                              2ϵ2
                                  (−ϵA)
                                        at ϵ = 10−10 (relative error ≤ 1.69 × 10−20 ). Unlike Version 1
     (which tested only Θ = 0), Table 2 verifies all three regimes: trivial central Θ = (0, 0, 0)
     (dim ker = 30), nontrivial central Θ = (π, π, π) (dim ker = 30, with root zero modes

                                                 10


Flat SU (2) Background on 23 (72 × 72)            dim ker H(Θ)         λ+
                                                                        min       maxi |λnum
                                                                                         i   − λth
                                                                                                i |       Sym. FD rel. err.
Trivial central Θ = (0, 0, 0)                          30          4.0000000         1.10 × 10−39           3.23 × 10−21
Nontrivial central Θ = (π, π, π)                       30          4.0000000         1.44 × 10−39           1.69 × 10−20
Smooth generic Θ = (π/2, π/3, π/5)                     26          3.3819660         9.18 × 10−40           3.63 × 10−21

Table 2: 40-digit verification of the exact 72 × 72 SU (2) Wilson Hessian on 23 (L = 2, d = 3) across
central and generic smooth strata (Theorem 3.1(a)–(b)).

    Dim / Cutoff (L = 4)      Θ = π/8   Θ = π/4   Θ = π/2   Θ = 3π/4   Θ = π (excl. 0-mode)   |V (π/4) − V (3π/4)|

    d = 3, covariant S⊥ (Θ)   −2.01304 −0.74685   0.00000   −0.74685          +1.27844             < 10−35
    d = 3, naive v1 k ̸= 0    +0.71109 +0.60064   0.00000   −1.49243          +0.05049         2.09306 (broken)

    d = 4, covariant S⊥ (Θ)   −4.19022 −1.58968   0.00000   −1.58968          +2.36444             < 10−35
    d = 4, naive v1 k ̸= 0    +1.25804 +1.10530   0.00000   −3.08083          −0.09146         4.18613 (broken)


Table 3: Shifted un-double-counted one-loop potential ∆V (Θ) = V (Θ, 0, . . . , 0) − V (π/2, 0, . . . , 0)
for SU (2) at L = 4 (d = 2 is identically 0). The gauge-covariant cutoff S⊥ (Θ) preserves exact Z2
center symmetry and exhibits toron attraction toward Θ ∈ {0, π}, whereas Version 1’s k ̸= 0 cutoff
breaks Z2 center symmetry.

      at k = (−π, −π, −π) ̸= 0 while λα± (0) = 12), and smooth generic Θ = (π/2, π/3, π/5)
      (dim ker = 26, all 46 nonzero eigenvalues matching (13) to 9.18 × 10−40 ). In addition,
      projecting the 72 × 72 real Hessian onto the complex Fourier–root subspace (k = (π, 0, 0), α+ )
      confirms directly that the 3 × 3 complex block equals λα+ 13 − zz † to < 10−38 , that Hblk z = 0
      to < 10−38 , and that adding +zz † from (8) cancels the rank-1 block identically to λα+ 13 .
 (2) Smooth-stratum additive-split refutation:
                                       √       At SU (2), L = 6, Θ = π/2, α = 2, k = π/3, exact
     λ = 2, false additive RHS = 3 − 3 = 1.267949192, cross term = 0.7320508076 (identity
     residual < 10−38 ).
 (3) Quartic tangent cone on 23 at Θ = 0: Commuting non-Cartan tuple Xµ = σ1 /2 gives
     |2Vpot | = 2.2×10−39 (exact flat direction); non-commuting tuple X0 = σ1 /2, X1 = σ2 /2, X2 =
     0 gives 2Vpot /ϵ4 = 3.99999999993 (exact coefficient L3 ∥[X0 , X1 ]∥2HS = 4) and V (2ϵ)/V (ϵ) =
     15.9999999992 → 16 at ϵ = 10−5 .
 (4) Un-double-counted one-loop potential and Z2 center symmetry: Table 3 confirms V1-loop ≡ 0
     in d = 2, exact Z2 center symmetry V1-loop (π/4) = V1-loop (3π/4) to < 10−35 and logarithmic
     toron attraction toward Θ ∈ {0, π} in d = 3, 4 (L = 4), while proving that Version 1’s naive
     k ̸= 0 cutoff breaks Z2 center symmetry by 2.09306 (d = 3) and 4.18613 (d = 4).
 (5) Exact 40-digit SU (2) Wilson transfer-matrix mass gap: To corroborate Theorem 4.1(a)(ii)
     quantitatively on an exactly solvable single-plaquette / 1D-chain SU (2) Wilson transfer
     matrix (S(U ) = β(1 − 12 Tr U )), exact character expansion gives the spin-j transfer-matrix
     eigenvalue λj (β) = e−β β2 I2j+1 (β) (the overall e−β cancels in ratios) and exact gap ∆(β) =
     − ln(λ1/2 (β)/λ0 (β)) = − ln(I2 (β)/I1 (β)) > 0 for all β > 0 [7]. Table 4 verifies strict positivity
     across β ∈ [0.1, 8] and exact agreement with strong-coupling ln(4/β) and weak-coupling
      3    g2    1           2
     2β = 2 C2 ( 2 ) (β = 4/g ) asymptotics.


6    Discussion and Open Problems
By separating exact finite-volume geometry and spectral theory from unproved infinite-volume RG
hypotheses, Version 2 establishes a clean, error-free Morse–Bott and background-field foundation for
lattice SU (N ) gauge theory on ΛL = (Z/LZ)d . Every defect identified in Version 1’s erratum—total

                                                       11


              β     I2 (β)/I1 (β)   Exact ∆(β) = − ln(I2 /I1 )   Strong ln(4/β)    Weak 3/(2β)
            1/10    0.024989590            3.68929595               3.688879          15.0000
             1/2    0.123717928            2.08975108               2.079442          3.0000
              1     0.240193724            1.42630950               1.386294          1.5000
              2     0.433127427            0.83672331               0.693147          0.7500
              4     0.658047267            0.41847852               0.000000          0.3750
              8     0.819249410            0.19936671              −0.693147          0.1875

Table 4: Exact 40-digit SU (2) single-plaquette / 1D-chain Wilson transfer-matrix mass gap
∆(β) = − ln(I2 (β)/I1 (β)) > 0 illustrating Theorem 4.1(a)(ii) across strong and weak coupling.


vs. per-link angle conventions, Ld−2 metric scaling, simultaneous Weyl inversion and 2d central
orbifold points, exact shifted-momentum Hessian blocks, centralizer counts, quartic tangent
cones, un-double-counted Faddeev–Popov determinants, Z2 -center-symmetric cutoffs, and pullback
measure / orbit-volume drift—is now proved rigorously and verified to 40 digits.
    Three genuine open problems separate this finite-volume stratified framework from a uniform-
in-L (and continuum) 4D Yang–Mills mass gap:

 (1) Non-perturbative control of the 2d central orbifold singularities: Because V1-loop (Θ) attracts
     the moduli wave function logarithmically toward Θc ∈ {0, π}d in d ≥ 3, establishing an
     L-uniform spectral gap requires matching the smooth Morse–Bott transverse bundle onto
     the non-perturbative quartic Lüscher effective Hamiltonian [6, 9] across all 2d central strata
     simultaneously.
 (2) Twisted boundary conditions (P SU (N )) and non-unitary groups: While periodic SU (N )
     flat moduli are purely toral (T d /SN ), extending the stratified analysis to P SU (N ) with
     nontrivial ’t Hooft magnetic flux or to Spin(n) (n ≥ 7) introduces Borel–Friedman–Morgan
     non-toral flat connected components [2] and nontrivial tunneling sectors.
 (3) Discharging hypotheses (H1)–(H3) uniformly in L: Proving a non-perturbative terminal-scale
     transfer-matrix gap (H2) and RG gap comparison (H3) compatible with Balaban’s ultraviolet
     stability (H1) remains the core open problem of constructive 4D Yang–Mills theory.


References
 [1] T. Balaban, Large field renormalization II: Localization, exponentiation, and bounds for the R operation,
     Commun. Math. Phys. 122 (1989), 355–392.

 [2] A. Borel, R. Friedman, and J. W. Morgan, Almost commuting elements in compact Lie groups, Mem.
     Amer. Math. Soc. 157 (2002), no. 747.

 [3] A. Coste, A. Gonzalez-Arroyo, C. P. Korthals Altes, B. Soderberg, and A. Tarancon, Finite size effects
     and twisted boundary conditions, Nucl. Phys. B 287 (1987), 569–588.

 [4] J. Dimock, The renormalization group according to Balaban I: Small fields, Rev. Math. Phys. 25
     (2013), 1330010.

 [5] J. Kogut and L. Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
     (1975), 395–408.

 [6] M. Lüscher, Some analytic results concerning the mass spectrum of Yang–Mills gauge theories on a
     torus, Nucl. Phys. B 219 (1983), 233–261.

 [7] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.


                                                     12


 [8] M. Reed and B. Simon, Methods of Modern Mathematical Physics IV: Analysis of Operators, Academic
     Press, New York (1978).

 [9] P. van Baal and J. Koller, QCD on a torus, and electric flux energies from tunneling, Ann. Phys. 174
     (1987), 299–371.

[10] P. van Baal, More (thoughts on) Gribov copies, Nucl. Phys. B 369 (1992), 259–275.

[11] N. Weiss, Effective potential for the order parameter of gauge theories at finite temperature, Phys. Rev.
     D 24 (1981), 475–480.

[12] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.

[13] L. Eriksson, Morse–Bott Spectral Reduction and the Yang–Mills Mass Gap on the Lattice (including
     July 2026 erratum), ARR-2026-00YSQD5FFQ8Y99ZZ v1 / ai.viXra:2602.0035 (2026).


                                                     13
