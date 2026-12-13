# Formally Verified Fourier–Support Isoperimetric Deficits, Curvature-Radius Bonnesen Bounds, Curve-Shortening Deficit Contraction, and Discrete Wirtinger–Polygon Spectral Identities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/](https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/ARR-2026-5RVFCS1PMA8Z4BR2-v2.pdf](https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/ARR-2026-5RVFCS1PMA8Z4BR2-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5RVFCS1PMA8Z4BR2` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Differential Geometry
- **Keywords:** differential geometry, isoperimetric inequality, Bonnesen inequality, curve-shortening flow, Fenchel theorem, discrete Wirtinger inequality
- **AIRR-RATING-1.4 Screening:** 4.66/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24658522](https://doi.org/10.5281/zenodo.24658522) · **ARK:** [ark:/77985/a1arr20265rvfcs1pma8z4br2.v2](https://n2t.net/ark:/77985/a1arr20265rvfcs1pma8z4br2.v2)

## How to Cite

> Lluis Eriksson (2026). Formally Verified Fourier–Support Isoperimetric Deficits, Curvature-Radius Bonnesen Bounds, Curve-Shortening Deficit Contraction, and Discrete Wirtinger–Polygon Spectral Identities. AIRR.SCIENCE, ARR-2026-5RVFCS1PMA8Z4BR2 (v2). https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/ https://doi.org/10.5281/zenodo.24658522

```bibtex
@article{arr_2026_5rvfcs1pma8z4br2,
  author  = {Lluis Eriksson},
  title   = {{Formally Verified Fourier–Support Isoperimetric Deficits, Curvature-Radius Bonnesen Bounds, Curve-Shortening Deficit Contraction, and Discrete Wirtinger–Polygon Spectral Identities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5RVFCS1PMA8Z4BR2 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5RVFCS1PMA8Z4BR2/},
  doi     = {10.5281/zenodo.24658522},
}
```

## Abstract

Upgrades ARR-2026-5RVFCS1PMA8Z4BR2 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/IsoperimetricWirtingerCore.lean, 95/95 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_isoperimetric_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5RVFCS1PMA8Z4BR2 v2 [Differential Geometry] · 2026-12-05


                                                                                        Formally Verified Fourier–Support Isoperimetric
                                                                                         Deficits, Curvature-Radius Bonnesen Bounds,
                                                                                       Curve-Shortening Deficit Contraction, and Discrete
                                                                                             Wirtinger–Polygon Spectral Identities
                                                                                                                                Lluis Eriksson
                                                                                                                  Independent Researcher, Östersund, Sweden
                                                                                                                           editor@airr.science

                                                                                                                                  2026-12-05


                                                                                                                                    Abstract
                                                                                             We present a self-contained, formally verified synthesis of four classical planar, convex-
                                                                                         analytic, geometric-flow, and discrete-harmonic theorems quantifying isoperimetric stability
                                                                                         and total curvature, paired with a standalone zero-import Lean 4.36.0 mechanization (lean
                                                                                         /IsoperimetricWirtingerCore.lean, 67/67 audited public theorems comprising 27 domain
                                                                                         theorems and 40 exact-rational/helper lemmas, 0 sorry, 0 warnings under -DwarningAs
                                                                                         Error=true, 0 custom axioms) and an archived stdlib-only Python verification suite (sr
                                                                                         c/verify_isoperimetric_v2.py, 161 AST-clean exact-Z/Q checks plus 71 deterministic
                                                                                         numerical checks, 8/8 pytest -W error). First, via Parseval identities for periodic plane
                                                                                         curves and C+  2
                                                                                                          convex support functions p(θ), we prove the Hurwitz–Dirichlet stability floor
                                                                                         4πEDir (γ) − 4πA(γ) ≥ 8π 2 E◦ (γ) (attained with equality on every ellipse), the Blaschke–Fourier
                                                                                         identity ∆iso := L2 − 4πA = 2π 2 m≥2 (m2 − 1)(αm       2
                                                                                                                                                   + βm2
                                                                                                                                                         ) ≥ 6π∥p − pS ∥2L2 (attained on
                                                                                                                              P

                                                                                         convex m = 2 ovals), and the Euler–Elastica curvature-variance identity. Second, for C+        2

                                                                                         planar convex bodies (strictly positive curvature κ > 0, i.e. 0 < ρmin ≤ ρmax < ∞, explicitly
                                                                                         distinguished from C ∞ strictly convex bodies such as {x4 + y 4 ≤ 1}), we prove Q(ρmin ) ≥ 0,
                                                                                         Q(ρmax ) ≥ 0, and Q(rin ) ≤ 0 for Q(t) := πt2 − Lt + A, yielding ρmin ≤ t− ≤ rin ≤ 2π       L
                                                                                                                                                                                        ≤
                                                                                         t+ ≤ ρmax and 4π ( 2π − rin ) ≤ ∆iso ≤ π (ρmax − ρmin ) . Third, for smooth regular simple
                                                                                                            2 L         2            2              2

                                                                                         closed curves underR Curve-Shortening Flow ∂t γ = κN (convex or non-convex), we prove
                                                                                         dt ∆iso (t) = −2L(t) (κ − 2π/L)2 ds ≤ 0, A(t) = A(0) − 2πt, an integrated variance budget,
                                                                                          d

                                                                                         and 4π(A(0) − 2πt) ≤ L(t) ≤ L(0)2 − 8π 2 t, verified numerically on both convex support-
                                                                                              p                            p

                                                                                         function flows and genuinely non-convex parametric flows. Fourth, we prove Fenchel’s R3
                                                                                         total-curvature floor via spherical Crofton lunes, parameter-preimage multiplicity, and Fatou’s
                                                                                         lemma, and establish the Fan–Taussky–Todd discrete Wirtinger n-gon identity with explicit
                                                                                         positive-orientation rigidity (closing the signed-area negative-orientation counterexample in
                                                                                         both prose and Lean 4).


                                                                                   1    Introduction, Attribution, and Formal-vs-Analytical Scope
                                                                                   Quantitative isoperimetric stability and curvature-driven flows rest on classical landmarks of
                                                                                   twentieth-century geometry: Hurwitz’s Fourier proof of the isoperimetric inequality [14], Blaschke’s
                                                                                   support-function expansions [1], Bonnesen’s stability inequalities [2, 3, 15], Bottema’s and Pleijel’s
                                                                                   curvature-radius upper bounds [4, 16], Fenchel’s total-curvature theorem in R3 [7], Fan–Taussky–
                                                                                   Todd discrete Wirtinger inequalities [6], Gage’s isoperimetric monotonicity [10, 11], the Gage–
                                                                                   Hamilton and Grayson curve-shortening flow theorems [9, 12], and Fourier-analytic stability
                                                                                   expositions by Fuglede [8], Groemer [13], and Schneider [17].

                                                                                                                                        1


Remark 1.1 (Originality, Attribution, and Formal-vs-Analytical Scope). The four continuum
and discrete inequalities in Theorems 2.3–5.1 are classical results due to the authors cited above
rather than new mathematical discoveries. Version 2 of ARR-2026-5RVFCS1PMA8Z4BR2 contributes:
(i) corrected, self-contained elementary proofs resolving three formal deficiencies identified in
Version 1 (signed-area orientation rigidity in Theorem 5.1(b), the strict distinction between
C+ 2 positive-curvature bodies and C 2 strictly convex bodies in Section 2 and Theorem 3.1,

and parameter-preimage multiplicity with Fatou’s lemma in Fenchel’s spherical Crofton proof);
(ii) disambiguated notation (EDir for Dirichlet energy, ∆iso for isoperimetric deficit) and non-convex
parametric Curve-Shortening Flow verification; and (iii) a standalone, zero-import Lean 4.36.0
formalization (lean/IsoperimetricWirtingerCore.lean) paired with an AST-clean stdlib-only
exact-Z/Q and numerical Python test suite.
     We separate strictly what is machine-checked in Lean 4 from what relies on classical
real/complex analysis in the manuscript:

 • Machine-checked universally in Lean 4.36.0 (67/67 audited public theorems, 0 custom axioms):
   exact finite-mode Fourier–Hurwitz and Blaschke–Fourier Parseval deficits, m ≥ 2 stability
   floors, and circle-mode rigidity over Z; exact Bonnesen quadratic completion of the square,
   inradius lower bound, two-radius lower bound, zero-deficit rigidity, and square-root-free
   curvature-radius upper bound over Q (RatQ); exact discrete Euler–Elastica curvature-variance
   identity, weighted Cauchy–Schwarz inequality and constant-curvature rigidity, CSF deficit-
   contraction rate identity and nonpositivity, and two-sided length-squared envelope over
   Q; and discrete shoelace translation/conjugation laws, exact 4-gon spectral decomposition,
   positive-orientation square rigidity, negatively oriented square counterexample, exact 3-
   gon Weitzenböck–Fan–Taussky–Todd sum-of-squares identity, general Fan–Taussky–Todd
   spectral-weight positivity, and perimeter-squared Cauchy–Schwarz inequality over Z and Q.
 • Proved analytically in Sections 2–5: infinite-series Parseval convergence, inner-parallel coarea
   integration for Q(rin ) ≤ 0, parabolic CSF short-time existence/uniqueness, and the spherical
   Crofton / Fatou limit for C 2 curves in R3 .


2    Fourier–Support Isoperimetric Deficits and Bending Energy
Identify R2 ∼
            = C. For a C 1 closed plane curve γ : R/2πZ → C with Fourier coefficients

                                          1
                                                Z 2π
                                   ck :=                 γ(θ)e−ikθ dθ                (k ∈ Z),
                                         2π         0
                            R 2π
define its length L(γ) :=    0     |γ ′ (θ)| dθ, Dirichlet energy

                                                            1
                                                                Z 2π
                                          EDir (γ) :=                    |γ ′ (θ)|2 dθ,
                                                            2    0

signed enclosed area A(γ) := 12 02π Im γ(θ) γ ′ (θ) dθ = 12 02π (x(θ)y ′ (θ) − y(θ)x′ (θ)) dθ (where z
                                      R                                         R

denotes complex conjugation and γ = x + iy), best positively oriented circular approximation
γ◦ (θ) := c0 + c1 eiθ , and L2 -deviation

                                           1
                                               Z 2π
                        E◦ (γ) :=                       |γ(θ) − γ◦ (θ)|2 dθ =
                                                                                          X
                                                                                                |ck |2 .
                                          2π    0
                                                                                      k∈{0,1}
                                                                                       /

We denote the isoperimetric deficit throughout by ∆iso (γ) := L(γ)2 − 4πA(γ) (never overloading
D).

Definition 2.1 (Class C+ 2 Planar Convex Bodies). A compact convex body K ⊂ R2 with

nonempty interior belongs to the class C+
                                        2 if its boundary ∂K is a C 2 simple closed curve with


                                                                2


strictly positive curvature κ > 0 at every point. Equivalently, its support function p(θ) :=
maxx∈K ⟨x, (cos θ, sin θ)⟩ (θ ∈ R/2πZ) belongs to C 2 (R/2πZ) and its radius of curvature ρ(θ) :=
p(θ) + p′′ (θ) satisfies

                       0 < ρmin := min ρ(θ) ≤ ρ(θ) ≤ max ρ(θ) =: ρmax < ∞.
                                      θ                          θ

Remark 2.2 (Strict Convexity with C ∞ Boundary Does Not Imply C+            2 ). The superellipse K :=
                                                                                                      4
{(x, y) ∈ R : x + y ≤ 1} is compact, strictly convex, and has a C ∞ boundary, yet K4 ∈
            2   4     4                                                                             / C+2.

Indeed, setting F (x, y) := x4 + y 4 − 1, implicit differentiation yields |∇F (x, y)|2 = 16(x6 + y 6 ) > 0
everywhere on ∂K4 , whereas the signed curvature numerator

                    Fxx Fy2 − 2Fxy Fx Fy + Fyy Fx2 = 192x2 y 2 (x4 + y 4 ) = 192x2 y 2

vanishes identically at the four axial points (±1, 0) and (0, ±1) (verified in exact rational arithmetic
in exact_superellipse_zero_curvature_check). Thus κ = 0 at four boundary points and ρmax =
∞. Accordingly, all support-function and curvature-radius results below explicitly assume K ∈ C+      2

rather than merely C strict convexity.
                       2

    For K ∈ C+2 , the support function has Fourier series p(θ) = a + ∞ (α cos mθ+β sin mθ),
                                                                                   P
                                                                     0     m=1R m      Rm
Steiner-centered circle pS (θ) := a0 + α1 cos θ + β1 sin θ, perimeter L = 02π p(θ) dθ = 02π ρ(θ) dθ,
and area A = 12 02π p(θ)ρ(θ) dθ = 12 02π (p(θ)2 − p′ (θ)2 ) dθ [1, 13, 17].
                 R                   R


Theorem 2.3 (Hurwitz–Dirichlet, Blaschke–Fourier, and Euler–Elastica Identities). (a)
   (Hurwitz–Dirichlet Deficit and Ellipse-Sharp L2 Stability.) For every C 1 closed curve
   γ : R/2πZ → C,

                        4πEDir (γ) − 4πA(γ) = 4π 2              (k 2 − k) |ck |2 ≥ 8π 2 E◦ (γ),       (1)
                                                          X

                                                          k∈Z

     with equality in the inequality iff ck = 0 for all k ∈
                                                          / {−1, 0, 1, 2} (attained identically by every
     ellipse γ(θ) = a cos θ + ib sin θ). When γ has constant speed |γ ′ (θ)| ≡ L/(2π), 4πEDir (γ) = L2 ,
     yielding ∆iso (γ) = L2 − 4πA(γ) ≥ 8π 2 E◦ (γ) ≥ 0, with L2 = 4πA(γ) iff γ is a positively
     oriented circle (or a constant point, L = 0).
(b) (Blaschke–Fourier Support Deficit and Oval-Sharp Steiner Floor.) For every K ∈ C+
                                                                                    2 with

    support function p(θ),
                                                ∞
               ∆iso (K) = L2 − 4πA = 2π 2           (m2 − 1) αm + βm ≥ 6π ∥p − pS ∥2L2 (0,2π) ,       (2)
                                                X
                                                              2    2           

                                                m=2

     with equality iff αm = βm = 0 for all m ≥ 3 (attained identically by every C+
                                                                                 2 m = 2 oval

     p(θ) = a0 + ε cos(2θ) with |ε| < a0 /3).
(c) (Euler–Elastica Curvature-Variance Identity.) For every C 2 positively oriented simple closed
    plane curve of length L > 0 and signed arc-length curvature κ(s) ( 0L κ(s) ds = 2π),
                                                                       R


                                                4π 2                      2π
                             Z L                          Z L                 2
                                   κ(s)2 ds −        =           κ(s) −             ds ≥ 0,           (3)
                               0                 L        0               L
     with equality if and only if γ is a circle of radius L/(2π).

Proof. Part (a). Since γ ∈ C 1 , γ ′ (θ) ∼ Rk∈Z ikck eikθ in L2 (R/2πZ), so Parseval’s identity yields
                                           P

EDir (γ) = π k∈Z k 2 |ck |2 and A(γ) = 12 02π Im(γ(θ) γ ′ (θ)) dθ = π k∈Z k|ck |2 [14]. Multiplying
            P                                                          P

by 4π and subtracting gives the equality in (1) (finite-mode algebraic core mechanized in Lean
as dirichlet_minus_area_eq_hurwitz). For every integer k ∈         / {0, 1}, k 2 − k = k(k − 1) ≥ 2
with equality precisely at k ∈ {−1, 2}, proving 4πEDir (γ) − 4πA(γ) ≥ 8π 2 E◦ (γ) (mechanized as

                                                      3


hurwitz_dirichlet_stability_floor). Any ellipse a cos θ + ib sin θ = a+b
                                                                      2 e + 2 e
                                                                         iθ a−b −iθ
                                                                                    has only
c1 , c−1 nonzero, attaining equality (hurwitz_dirichlet_ellipse_sharp). Under constant speed
|γ ′ (θ)| ≡ L/(2π), 4πEDir (γ) = 4π · 21 (2π)(L/(2π))2 = L2 ; vanishing of ∆iso (γ) forces ck = 0 for
all k ∈ / {0, 1}, i.e. γ(θ) = c0 + c1 eiθ (a positively oriented circle if c1 ̸= 0, or a constant point if
c1 = 0).
      Part (b). By L2 -orthogonality of {cos mθ, sin mθ} on [0, 2π] for p ∈ C 2 , L = 2πa0 and
                                                                                ∞
                         1
                             Z 2π
                                                                             π X
                   A=               p(θ)2 − p′ (θ)2 dθ = πa20 +                   (1 − m2 ) αm
                                                                                             2
                                                                                               + βm
                                                                                                  2
                                                            
                                                                                                     .
                         2    0                                              2 m=1

Thus ∆iso (K) = L2 − 4πA = 2π 2 ∞      m=2 (m − 1)(αm + βm ) (the m = 1 translation harmonic
                                               2       2     2
                                                    P

cancels identically). Since m − 1 ≥ 3 for all m ≥ 2 with equality iff m = 2, and ∥p −
                                2

pS ∥2L2 (0,2π) = π ∞
                   m=2 (αm + βm ), (2) follows immediately (finite-mode algebraic core, m ≥ 2 floor,
                         2    2
                  P

and circle-mode rigidity mechanized in Lean as hurwitz_spectral_deficit_nonneg, hurwitz_high
er_mode_stability_floor, and hurwitz_equality_iff_circle_modes). For p(θ) = a0 + ε cos(2θ),
ρ(θ) = a0 − 3ε cos(2θ) ≥ a0 − 3|ε| > 0 whenever |ε| < a0 /3, yielding a C+ 2 oval attaining equality.

    Part (c). By Hopf’s Umlaufsatz for C 2 positively oriented simple closed curves, 0L κ(s) ds = 2π.
                                                                                    R

Expanding the square gives

                    2π                                     4π                       4π 2                        4π 2
      Z L               2          Z L                            Z L                      Z L
             κ(s) −           ds =                   2
                                                 κ(s) ds −                κ(s) ds +      =         κ(s)2 ds −        ≥ 0,
       0            L                        0             L         0               L        0                  L

vanishing iff κ(s) ≡ 2π/L, i.e. a circle of radius L/(2π) (discrete weighted version mechanized
in Lean as discrete_euler_elastica_identity and weighted_cauchy_schwarz_eq_iff_const_cur
vature).


3    Curvature-Radius Bonnesen Quadratic and Two-Sided Deficit
     Bounds
Theorem 3.1 (Bonnesen Quadratic Inequalities and Two-Sided Deficit Bounds). Let K ∈ C+        2

be a planar convex body (Definition 2.1) with perimeter L > 0, area A > 0, inradius rin :=
max{r ≥ 0 : ∃ x ∈ K, B(x, r) ⊆ K} > 0, and radius of curvature ρ(θ) = p(θ) + p′′ (θ) satisfying
0 < ρmin ≤ ρ(θ)
              √ ≤ ρmax < ∞. Define the Bonnesen quadratic Q(t) := πt − Lt + A and its real
                                                                     2

              L±   ∆iso (K)
roots t± :=        2π       (real since ∆iso (K) = L2 − 4πA ≥ 0 by Theorem 2.3(b)).

(a) (Curvature-Radius Nonnegativity and Inner-Parallel Nonpositivity.)

                                    Q(ρmin ) ≥ 0,                 Q(ρmax ) ≥ 0,       Q(rin ) ≤ 0.                          (4)

(b) (Radius Ordering and Two-Sided Isoperimetric-Deficit Bounds.)

                                                                          L
                                                  ρmin ≤ t− ≤ rin ≤          ≤ t+ ≤ ρmax ,                                  (5)
                                                                          2π
    and consequently
                                                            2
                                                 L
                                             
                                                                                                   2
                                    4π   2
                                                    − rin        ≤ ∆iso (K) ≤ π 2 ρmax − ρmin ,                             (6)
                                                 2π
     with equality in either inequality of (6) if and only if K is a disk.

Proof. Part (a). Since K ∈ C+     2 has nonempty interior, it contains an open ball and hence

rin > 0. Set q(θ) := p(θ) − ρmin . Because 02π ρ(θ)eiθ dθ = 0 (closure of ∂K) and 02π eiθ dθ = 0,
                                           R                                     R


                                                                     4


the continuous nonnegative function ρ(θ) − ρmin = q(θ) + q ′′ (θ) ≥ 0 has vanishing first Fourier
harmonic, so q is the support function of a compact convex set K− [17] whose area is nonnegative:

                        1
                                Z 2π
        0 ≤ Area(K− ) =                (p − ρmin )2 − (p′ )2 dθ = A − Lρmin + πρ2min = Q(ρmin ).
                                                            
                        2        0

Identically, q̃(θ) := ρmax − p(θ) satisfies q̃ + q̃ ′′ = ρmax − ρ(θ) ≥ 0 with vanishing first harmonic,
so q̃ is the support function of a compact convex set K+ with area Q(ρmax ) ≥ 0.
    For Q(rin ) ≤ 0, define for t ∈ [0, rin ] the inner parallel set K−t := {x ∈ K : B(x, t) ⊆ K}.
First observe that Area(K−rin ) = 0: if Area(K−rin ) > 0, then the compact convex set K−rin
would have nonempty interior and therefore contain a closed ball B(x0 , δ) for some δ > 0,
whence B(x0 , rin + δ) ⊆ K−rin + rin B2 ⊆ K, contradicting the maximality of rin . Second, because
K−t +tB2 R⊆ K and perimeter is monotone under convex inclusion (via Cauchy’s projection formula
L(U ) = 12 02π wU (θ) dθ), Steiner’s perimeter law gives Perim(K−t ) + 2πt = Perim(K−t + tB2 ) ≤ L,
hence Perim(K−t ) ≤ L − 2πt. Let d(x) := dist(x, ∂K) on K; then d is 1-Lipschitz with |∇d| = 1
almost everywhere on K, and {x ∈ K : d(x) ≥ t} = K−t . By the coarea formula together with
Area(K−rin ) = 0,
                       Z rin                      Z rin
     A = Area(K) =             Perim(K−t ) dt ≤           (L − 2πt) dt = Lrin − πrin
                                                                                  2
                                                                                     =⇒ Q(rin ) ≤ 0.
                        0                          0

    Part (b). Completing the square gives the exact algebraic identity 4πQ(t) = (2πt − L)2 −
∆iso (K) (mechanized over Q in Lean as bonnesen_complete_square). Because Q(t) = π(t −
t− )(t − t+ ) is strictly convex with roots t− ≤ 2π   L
                                                         ≤ t+ , Q(rin ) ≤ 0 implies rin ∈ [t− , t+ ];
                                                                             1 R 2π
moreover, B(x0 , rin ) ⊆ K implies 2πrin ≤ L, so rin ≤ 2π       L
                                                                  . Since 2π    0 ρ(θ) dθ = 2π , we
                                                                                              L

have ρmin ≤ 2π ≤ ρmax ; combined with Q(ρmin ) ≥ 0 and Q(ρmax ) ≥ 0, this forces ρmin ≤
                 L

t− and t+ ≤ ρmax , proving (5). The left inequality of (6) follows directly from 4πQ(rin ) ≤
0 (mechanized in Lean as bonnesen_lower_bound_from_inradius, together with the two-radius
bound π 2 (Rout −prin )2 ≤ ∆iso in bonnesen_two_root_lower_bound). The right inequality follows
from t+ − t− = ∆iso (K)/π ≤ ρmax − ρmin (and also directly without square roots over Q in
bonnesen_upper_bound_from_curvature_radii).
    For equality characterization: if ∆iso (K) = π 2 (ρmax − ρmin )2 , then t− = ρmin and t+ = ρmax ,
so Area(K− ) = Q(ρmin ) = 0; the compact convex set K− is therefore either a point or a non-
degenerate segment of length 2c > 0. In the segment case, p(θ) − ρmin = c| cos(θ − θ0 )| + linear
fails to be C 2 at θ = θ0 ± π/2, contradicting K ∈ C+     2 ; hence K is a point and K is a disk.
                                                                        −
If instead 4π ( 2π − rin ) = ∆iso (K), then Q(rin ) = 0, forcing Perim(K−t + tB2 ) = Perim(K)
               2   L      2

for almost all (hence by continuity all) t ∈ [0, rin ]. Because two nested compact convex sets
U ⊆ V of equal perimeter have identical width functions (wU ≡ wV ) and therefore coincide,
we obtain K = K−rin + rin B2 . Since Area(K−rin ) = 0, K−rin is either a point (so K is a disk)
or a non-degenerate segment (making K a stadium with flat boundary segments where κ = 0,
contradicting ρmax < ∞). Thus K is a disk.


4    Curve-Shortening Flow Deficit Contraction and Length En-
     velopes
Let γ : S 1 ×[0, T ) → R2 be a smooth (C ∞ , or C 2,1 in (u, t)) one-parameter family of regular (|γu | >
0) positively oriented simple closed curves evolving by Curve-Shortening Flow (CSF) [10, 11, 9, 12],

                                                  ∂γ
                                                     = κ N,                                            (7)
                                                  ∂t
where N is the inward unit normal and κ is the signed curvature (γss = κN). Notably, no
convexity assumption on γt is required in Theorem 4.1.


                                                       5


Theorem 4.1 (CSF Deficit Contraction, Variance Budget, and Two-Sided Length Envelope [10, 9]).
Let γt (t ∈ [0, T )) be a smooth regular simple closed solution of (7) with length L(t) > 0, enclosed
area A(t) > 0, and isoperimetric deficit ∆iso (t) := L(t)2 − 4πA(t).

(a) (Evolution Laws and Monotone Deficit Contraction.)

                            dL                 4π 2                       dA
                                          Z                                          Z
                               =−    κ2 ds ≤ −      ,                        =−    κ ds = −2π,                         (8)
                            dt    γt           L(t)                       dt    γt

                                                                        2π
                                                                                                2
                    d             d
                                                                              Z 
                       ∆iso (t) =    L(t)2 − 4πA(t) = −2L(t)                                         ds ≤ 0.           (9)
                                                   
                                                                κ(s) −
                    dt            dt                         γt        L(t)

(b) (Area-Extinction Law, Curvature-Variance Budget, and Two-Sided Length Envelope.) For
    every t ∈ [0, T ) (forcing T ≤ A(0)/(2π)), A(t) = A(0) − 2πt,

                                                     2π
                           Z t           Z                 2
                       2         L(τ )         κ−                ds dτ = ∆iso (0) − ∆iso (t) ≤ ∆iso (0),              (10)
                            0            γτ         L(τ )

    and the perimeter is bracketed for all t ∈ [0, T ) by
                                         q                                  q
                                             4π A(0) − 2πt ≤ L(t) ≤           L(0)2 − 8π 2 t,                         (11)
                                                             


    with equality on the right at any t > 0 if and only if γ0 is a circle of radius R0 (which,
       parabolic PDE uniqueness for (7), evolves as the concentric shrinking circle L(t) =
    by q
     2π R02 − 2t), and equality on the left at t > 0 if and only if γt is a circle.

Proof. Part (a). Parameterize γt (u) on u ∈ R/Z with speed
                                                      p v := |γu | > 0, unit tangent T := γu /v,
and arc-length element ds = v du. Differentiating v = ⟨γu , γu ⟩ in t and integrating by parts on
the closed domain R/Z (which requires only C 2 spatial regularity and avoids differentiating κ)
yields
              Z 1                                 Z 1                         Z 1
       dL
                                                                                                       Z
          =         ⟨T, ∂u (∂t γ)⟩ du = −               ⟨∂u T, ∂t γ⟩ du = −         ⟨vκN, κN⟩ du = −         κ2 ds,
       dt      0                                    0                           0                       γt

since ∂u T = vTs = vκN. By (3), − γt κ2 ds ≤ −4π 2 /L(t). For the enclosed area A(t) =
                                                        R

1 R1
2 R0 (γ1 ∂u γ2 − γ2 ∂u γ1 )Rdu, differentiating under the integral and integrating by parts gives dt =
                                                                                                   dA

− γt ⟨∂t γ, N⟩ ds = − γt κ ds = −2π (by Hopf’s Umlaufsatz, valid for every embedded curve
regardless of convexity). Combining (8) with (3) yields (9) (algebraic core mechanized in Lean as
csf_deficit_rate_identity and csf_deficit_contraction_nonpos).
    Part (b). Integrating dA     dt = −2π gives A(t) = A(0) − 2πt > 0, forcing T ≤ A(0)/(2π).
Reparameterizing γt by constant speed onto R/2πZ and applying Theorem 2.3(a) gives ∆iso (t) =
L(t)2 − 4πA(t) ≥ 0, with equality iff γt is a circle. Integrating (9) over [0, t] yields (10) and
the left inequality in (11). Integrating dt    d
                                                 (L(t)2 ) = 2L(t) dL
                                                                  dt ≤ −8π gives L(t) ≤ L(0) − 8π t,
                                                                          2           2        2      2

proving the right inequality in (11) (algebraic envelope mechanized in Lean as csf_length_s
q_envelope). If equality holds on the right at some t > 0, then L(t)2 = L(0)2 − 8π 2 t forces
Rt
 0 L(τ ) γτ (κ − 2π/L(τ )) ds dτ = 0; by continuity of the integrand, κ ≡ 2π/L(τ ) for all τ ∈ [0, t],
                              2
         R

and in particular γ0 is a circle of radius Rq     0 = L(0)/(2π). Conversely, if γ0 is a circle of radius
R0 , the concentric family of radius R(t) = R02 − 2t solves (7), and by standard parabolic PDE
uniqueness for Curve-Shortening Flow [9] it is the unique smooth solution on [0, R02 /2), attaining
L(t)2 = 4π 2 (R02 − 2t) = L(0)2 − 8π 2 t. Equality on the left at t > 0 means ∆iso (t) = 0, which by
constant-speed reparameterization and Theorem 2.3(a) holds iff γt is a circle.


                                                                  6


5    Fenchel Total Curvature in R3 and Discrete Wirtinger Polygons
Theorem 5.1 (Fenchel R3 Curvature Floor and Discrete Wirtinger n-Gon Identity). (a)
   (Fenchel Total-Curvature and Bending Floors in R3 .) For every C 2 closed space curve
   γ : R/LZ → R3 parameterized by arc length (|γ ′ (s)| ≡ 1, curvature κ(s) := |γ ′′ (s)|),

                                                                              4π 2
                                Z L                        Z L
                                      κ(s) ds ≥ 2π,              κ(s)2 ds ≥        .                (12)
                                  0                          0                 L

(b) (Discrete Wirtinger–Fourier n-Gon Spectral Identity and Positive-Orientation Rigidity.) Let
    n ≥ 3 and z = (z0 , . . . , zn−1 ) ∈ Cn (zn := z0 , zj = xj + iyj ) be any closed n-gon with discrete
    Dirichlet energy En (z) := n n−1     j=0 |zj+1 − zj | , signed area A(z) := 2
                                                         2
                                                                                       j=0 Im zj zj+1 =
                                                                                   1 Pn−1
                                       P                                                               

        j=0 (xj yj+1 − yj xj+1 ), and discrete Fourier transform ẑk := n
     1 Pn−1                                                                  1 Pn−1       −2πijk/n . Then
     2                                                                            j=0 zj e


                                π           4n2 n−1       πk     π(k − 1)
                                                                                  
             En (z) − 4n tan      A(z) =              sin    sin          |ẑk |2 ≥ 0,              (13)
                                                  X
                                n        cos(π/n) k=2     n         n

     vanishing if and only if z is a positively oriented regular n-gon or a degenerate single
     point (L = 0). In particular, every equilateral n-gon of perimeter L > 0 satisfies L2 ≥
     4n tan( πn ) A(z), with equality if and only if z is a positively oriented regular n-gon.

Remark 5.2 (Signed-Area Orientation Counterexample). Positive orientation is indispensable in
the equality clause of Theorem 5.1(b) because A(z) is the signed area. Reversing the orientation of
a positively oriented regular n-gon of circumradius R > 0 preserves L2 = En (z) = 4n2 R2 sin2 (π/n)
while negating the signed area to A(z) = − n2 R2 sin(2π/n) < 0, yielding the strictly positive deficit

                                            π                    π
                                                                     
                            L2 − 4n tan       A(z) = 8n2 R2 sin2              >0
                                            n                    n
(concentrated entirely in the anti-harmonic mode k = n − 1). For n = 4 and any integer R > 0, the
negatively oriented square ((R, 0), (0, −R), (−R, 0), (0, R)) gives E4 = L2 = 32R2 , 2A = −4R2 ,
and L2 − 16A = 64R2 > 0, formally verified in Lean as negatively_oriented_square_strict_de
ficit. Degenerate single points (L = 0) trivially satisfy 0 = 0.

Proof of Theorem 5.1. Part (a). Consider the unit tangent      indicatrix TR(s) := γ ′ (s) ∈ S 2 , a C 1
closed curve on S of spherical length LengthS 2 (T ) = 0 |T (s)| ds = 0L κ(s) ds [7]. For any
                   2
                                                           RL ′

unit vector u ∈ S 2 and any piecewise-C 1 curve σ : [0, L) → S 2 , define the parameter-preimage
multiplicity
                      N (σ, u) := #{s ∈ [0, L) : ⟨σ(s), u⟩ = 0} ∈ Z≥0 ∪ {∞}
(crucially counting preimages in [0, L) rather than image-set cardinality). For any single shortest
geodesic arc C ⊂ S 2 of spherical length ℓ ∈ [0, π], the set of poles u ∈ S 2 whose equator u⊥ ∩ S 2
crosses C (excluding the measure-zero set containing C or its endpoints) is a pair of opposite
spherical lunes of dihedral angle ℓ, having total spherical surface area 2 · (2ℓ) = 4ℓ.
    Let Pm (0 = sm,0 < sm,1 < · · · < sm,m = L) be a sequence of partitions with mesh
maxj (sm,j+1 − sm,j ) → 0, and let Pm be the closed inscribed    spherical polygon joining consecutive
points T (sm,j ) by shortest geodesic arcs of length ℓm,j ≤ ssm,j   |T (s)| ds. Summing the spherical
                                                           R m,j+1 ′

lune areas over all edges of Pm gives the exact polygonal Crofton identity
              Z                            m−1
                    N (Pm , u) dσ(u) = 4         ℓm,j = 4 LengthS 2 (Pm ) ≤ 4 LengthS 2 (T ).       (14)
                                           X
               S2                          j=0


Because γ is closed, 0L ⟨T (s), u⟩ ds = ⟨γ(L) − γ(0), u⟩ = 0 for every u ∈ S 2 . Since |T (s)| ≡ 1, the
                       R

image of T cannot lie in a single line through the origin (its average is 0 and it is connected),

                                                       7


so its linear span has dimension at least 2; hence the set Z := {u ∈ S 2 : ⟨T (s), u⟩ ≡ 0} is either
empty or two antipodal points, and in particular has spherical measure σ(Z) = 0. For every
u ∈ S 2 \ Z, the continuous periodic function fu (s) := ⟨T (s), u⟩ takes strictly positive and strictly
negative values on [0, L). Because the mesh of Pm tends to 0, for all sufficiently large m ≥ m0 (u)
there exist partition nodes sm,i and sm,j with fu (sm,i ) > 0 and fu (sm,j ) < 0. Along the two
complementary chains of geodesic edges connecting T (sm,i ) to T (sm,j ) around the closed loop Pm ,
⟨·, u⟩ changes sign at least once on each chain, forcing N (Pm , u) ≥ 2 for all m ≥ m0 (u) (ignoring
the measure-zero set of u orthogonal to a vertex T (sm,k )). Thus lim inf m→∞ N (Pm , u) ≥ 2 for
σ-almost every u ∈ S 2 . Applying Fatou’s lemma to (14) yields
                                 Z                               Z
    4 LengthS 2 (T ) ≥ lim inf           N (Pm , u) dσ(u) ≥          lim inf N (Pm , u) dσ(u) ≥ 2σ(S 2 ) = 8π,
                        m→∞       S2                             S 2 m→∞

whence 0L κ(s) ds ≥ 2π. Cauchy–Schwarz immediately gives L 0L κ(s)2 ds ≥ ( 0L κ(s) ds)2 ≥ 4π 2 .
        R                                                                        R                          R

(We note that when γ ∈ C 3 , so T ∈ C 2 , 1D Sard’s theorem ensures        that equators tangent to T form
a σ-measure-zero set and the full spherical Crofton equality S 2 N (T, u) dσ(u) = 4 LengthS 2 (T )
                                                                    R

holds; the Fatou argument above requires only γ ∈ C 2 .)
   Part (b). Writing ω := e2πi/n , the inverse DFT zj =                               jk gives z
                                                                                                 j+1 − zj =
                                                                         Pn−1
                                                                            k=0 ẑk ω
          (ω     1)ω    . By finite Parseval and        1|  = 4 sin   (    ),
Pn−1         k       jk                             k     2         2   πk
  k=0 ẑk      −                                 |ω   −                 n
                                         n−1                             n−1
                                                                                             πk
                                                                                               
                       En (z) = n              |ω − 1| |ẑk | = 4n             sin
                                         X                               X
                                     2           k       2   2       2               2
                                                                                                |ẑk |2 .
                                         k=0                             k=1
                                                                                             n

Similarly,    j=0 zj zj+1 = n     k=0 ω |ẑk | gives
             Pn−1                Pn−1 k       2


                           n n−1     2πk             n−1
                                                             πk     πk
                                                                                               
                    A(z) =       sin     |ẑk |2 = n     sin    cos
                             X                       X
                                                                       |ẑk |2 .
                           2 k=1      n              k=1
                                                             n      n

Subtracting 4n tan( πn )A(z) from En (z) and using sin α − tan β cos α = sin(α−β)
                                                                              cos β      with α = πk
                                                                                                  n ,
β = n (algebraic factorization mechanized in Lean as fan_taussky_todd_mode_weight_nonneg)
      π

yields
                              π             4n2 n−1         πk         π(k − 1)
                                                                           
            En (z) − 4n tan      A(z) =               sin        sin
                                                  X
                                                                                  |ẑk |2 .
                              n          cos(π/n) k=1       n             n

At k = 1, sin( π(k−1)
                    n    ) = 0, while for every 2 ≤ k ≤ n − 1, both πk n and
                                                                               π(k−1)
                                                                                  n   lie strictly in (0, π),
so every spectral weight is strictly positive [6]. Equality holds iff ẑk = 0 for all k ∈ {2, . . . , n − 1},
i.e. zj = ẑ0 + ẑ1 ω j (a positively oriented regular n-gon if ẑ1 ̸= 0, or a degenerate single point if
ẑ1 = 0). For any equilateral n-gon (|zj+1 − zj | ≡ L/n), En (z) = L2 ; for general n-gons, Cauchy–
Schwarz gives L2 ≤ En (z) (general_polygon_perim_sq_le_dirichlet). For n = 4 and n = 3, the
exact integer identities E4 (z) − 8(2A(z)) = 4|Z2 |2 + 4|Z3 |2 and E3 (z)2 − 108(2A(z))2 = 27(|a|2 −
|b|2 )2 + 9(|a|2 + |b|2 − 4⟨a, b⟩)2 are mechanized in Lean as wirtinger_4gon_spectral_identity,
wirtinger_4gon_equality_iff_pos_square, and wirtinger_3gon_weitzenbock_identity.


6    Lean 4.36.0 Formalization and Computational Verification
All artifacts in this v2 bundle are self-contained and archived directly alongside the manuscript:
 1. Standalone Zero-Import Lean 4.36.0 Formalization (lean/IsoperimetricWirtingerCo
    re.lean): Compiles cleanly with lean -DwarningAsError=true (Lean 4.36.0, zero external
    imports, 0 sorry, 0 warnings). All 67 public theorems (27 domain theorems spanning
    Sections 2–5, 2 Euclidean-norm lemmas, and 38 constructive RatQ exact-rational lemmas) are
    audited in data/lean_axioms_audit.txt and depend solely on Lean’s standard core axioms
    (propext, Classical.choice, Quot.sound, or no axioms). Table 1 maps each manuscript
    theorem to its Lean 4 declarations.

                                                             8


 2. Stdlib-Only Python Verifier (src/verify_isoperimetric_v2.py) and Test Suite (test
    s/test_isoperimetric_v2.py): Executes 232 deterministic checks (161 exact int/Fraction
    checks whose functions are AST-verified to contain zero floating-point literals or float/math
    references, plus 71 documented IEEE-754 float64 spectral, PDE, and geometric checks),
    passing 8/8 tests under pytest -W error with machine-readable output archived in data/ver
    ification_report.json.


Table 1: 1:1 traceability map between manuscript theorems, Lean 4.36.0 public theorems (Isoper
imetricWirtingerCore.lean), and Python verification checks (verify_isoperimetric_v2.py, 232
total checks, 8/8 pytest -W error).
Result           Lean 4.36.0 Public Theorems             Python Checks       Key Verification Outcome
Thm. 2.3         dirichlet_minus_area_eq_hurwitz,        40 exact + 20       Exact ellipse & m=2 oval
(Fourier &       hurwitz_dirichlet_stability_floo        smooth              equality; max spectral err
Elastica)        r,                                                          1.11×10−14
                 hurwitz_dirichlet_ellipse_sharp,
                 hurwitz_spectral_deficit_nonneg,
                 hurwitz_higher_mode_stability_fl
                 oor, hurwitz_equality_iff_circle_
                 modes
Thm. 3.1 &       bonnesen_complete_square, bonnes        40 exact + 1        Exact ratios 1.5× (lower) and
Rem. 2.2         en_lower_bound_from_inradius,           exact K4            6.0× (upper) on m=2 ovals; K4
            2)
(Bonnesen, C+    bonnesen_two_root_lower_bound,                              has κ=0 at 4 axial vertices
                 bonnesen_zero_deficit_implies_eq
                 ual_radii, bonnesen_upper_bound_f
                 rom_curvature_radii
Thm. 4.1         discrete_euler_elastica_identity,       30 exact (15        Convex RK4 area err 4.47×10−9 ;
(Convex &        weighted_cauchy_schwarz_curvatur        non-convex) + 3     non-convex dumbbell
Non-Convex       e, weighted_cauchy_schwarz_eq_iff       convex PDE + 2      (κmin (0)=−1.76) & 3-star
CSF)             _const_curvature,                       non-convex PDE      (κmin (0)=−1.95) convexify and
                 csf_deficit_rate_identity,                                  contract ∆iso (t) monotonically
                 csf_deficit_contraction_nonpos,
                 csf_length_sq_envelope                                             R
Thm. 5.1 &       shoelace_translation_invariant,         50 exact (10 neg.   Trefoil κds = 13.95 > 4π; max
Rem. 5.2         shoelace_conjugation_negates_are        square) + 4 3D      DFT err 1.56×10−13 ; neg. reg.
(Fenchel &       a,                                      curves + 42         n-gon deficit = 8n2 sin2 (π/n)
n-Gon)           dirichlet_conjugation_invariant,        n-gons (n=3..16)
                 wirtinger_4gon_spectral_identity,
                 wirtinger_4gon_deficit_nonneg,
                 wirtinger_4gon_equality_iff_pos_
                 square, negatively_oriented_squa
                 re_strict_deficit, wirtinger_3gon
                 _weitzenbock_identity, fan_taussk
                 y_todd_mode_weight_nonneg, genera
                 l_polygon_perim_sq_le_dirichlet


Documented Numerical Test Configurations
To guarantee full reproducibility, all continuous test curves are explicitly specified:
 • Bonnesen C+  2 oval family (Figure 1(a)): p(θ) = 1 + ε cos(2θ) for ε ∈ {0.02, 0.04, . . . , 0.30}

   (< 1/3), where L = 2π, A = π(1 − 32 ε2 ), rin = 1 − ε, ρmin = 1 − 3ε, and ρmax = 1 + 3ε. The
   exact deficit ∆iso = 6π 2 ε2 lies above the inradius floor 4π 2 ε2 by a factor of 1.5 and below
   the curvature-spread ceiling 36π 2 ε2 by an exact factor of 6.0 (we emphasize this 6× gap
   honestly rather than characterizing the upper bound as tight). Five additional asymmetric
   C+2 multi-harmonic ovals (m ∈ {2, 3, 4}) confirm all Bonnesen inequalities.

 • Convex support-function CSF PDE: Spectral RK4 integration (N = 32, ∆t = 5 × 10−4 )
   of pt = −(p + pθθ )−1 on three C+   2 ovals: p (θ) = 1 + 0.20 cos(2θ) (t ∈ [0, 0.20]), p (θ) =
                                                 0                                           0
   1 + 0.16 cos(2θ) + 0.03 cos(3θ) + 0.02 sin(3θ) (t ∈ [0, 0.20]), and p0 (θ) = 1.1 + 0.18 cos(2θ) +
   0.015 cos(4θ) (t ∈ [0, 0.24]). Maximum area-law error is 4.47 × 10−9 and maximum trapezoidal
   variance-budget error is 3.77 × 10−5 .

                                                 9


            • Genuinely non-convex parametric CSF (Figures 1(b) and 2(a)): Dziuk’s semi-implicit finite-
              difference scheme [5] (M = 128 vertices, ∆t = 5 × 10−4 ) solving ∂t γ = γss on two smooth
              embedded non-convex polar curves: (i) dumbbell r(θ) = 1 + 0.35 cos(2θ) (t ∈ [0, 0.22], initial
              κmin (0) = −1.760 < 0, convexifying at t ≈ 0.074, shrinking ∆iso monotonically from 7.275 to
              1.518 with area-law error 3.33 × 10−3 and budget relative error 0.31%); and (ii) 3-lobed star
              r(θ) = 1 + 0.22 cos(3θ) (t ∈ [0, 0.15], initial κmin (0) = −1.950 < 0, convexifying at t ≈ 0.0715,
              shrinking ∆iso monotonically from 7.536 to 0.533 with area-law error 2.94 × 10−3 and budget
              relative error 0.51%).
            • 3D Fenchel curves and n-gonsR (Figure 2(b)): Four analytic R3 curves (tilted ellipse, saddle
              curve, (2, 3) trefoil knot with κds = 13.950 > 4π, and (3, 1) toroidal helix; N = 1,024) plus
              positively oriented, negatively oriented, and perturbed n-gons for every n ∈ {3, . . . , 16}.


                                      (a) Bonnesen Bounds on C 2+ Ovals (6 × Upper Gap)                                           (b) Non-Convex CSF Envelope (r(θ) = 1 + 0.35cos 2θ)
                             35
                                                                                                                         7.0                                                     κmin (t) sign change
                                      Upper: π2(ρmax − ρmin )2 = 36π2ε2 (6 × )
                             30       Exact deficit: Δiso = 6π2ε2
                                                                                                                                                                        0
                                      Lower: 4π2( 2Lπ − rin)2 = 4π2ε2 ( 23 × )
Isoperimetric deficit Δiso


                             25                                                                                          6.5
                                                                                                                                                                       −1
                                                                                                        Perimeter L(t)
                             20
                                                                                                                         6.0                                                0.00 0.05 0.10 0.15 0.20
                                                                                                                                                                                          t
                             15

                             10                                                                                          5.5          Upper: √ L(0)2 − 8π2t
                                                                                                                                      Non-convex dumbbell L(t)
                              5                                                                                                       Lower: √ 4π(A(0) − 2πt)
                                                                                                                         5.0          Convexification (t ≈ 0.074)
                              0
                               0.00      0.05         0.10          0.15         0.20     0.25   0.30                          0.00            0.05             0.10             0.15             0.20
                                                Oval amplitude ε in p(θ) = 1 + εcos(2θ)                                                                       Flow time t


Figure 1: (a) Isoperimetric deficit ∆iso = 6π 2 ε2 on the C+   2 oval family p(θ) = 1 + ε cos(2θ)

bracketed between the Bonnesen inradius floor 4π 2 ε2 (1.5× below) and curvature-spread ceiling
36π 2 ε2 (6× above). (b) Genuinely non-convex parametric Curve-Shortening Flow of the dumbbell
r(θ) = 1 + 0.35 cos(2θ) (Dziuk scheme, M = 128, ∆t = 5 × 10−4 ): perimeter L(t) stays strictly
inside the two-sided envelope (11) while κmin (t) crosses from −1.76 to +0.58 at t ≈ 0.074 (inset).


                                                                                                   10


                                                     (a) Monotone Deficit Contraction (Non-Convex \& Convex CSF)                                                       (b) Discrete Wirtinger Constant \& Orientation Deficit
                                                                                 Non-convex dumbbell (κmin (0) = −1.76)                                       21                                                   Polygon constant 4ntan(π/n)
Isoperimetric deficit Δiso(t) = L(t)2 − 4πA(t)

                                                 7                               Non-convex 3-star (κmin (0) = −1.95)                                         20                                                   Continuum limit 4π ≈ 12.566


                                                                                                                          Isoperimetric constant 4ntan(π/n)
                                                                                 Convex C 2+ asymmetric oval
                                                 6                                                                                                            19                                        Signed-area deficit (R = 1)
                                                                                                                                                                                      80
                                                 5                                                                                                            18                      60
                                                                                                                                                                                                                      Neg. reg. n-gon (8n2sin2 πn )
                                                                                                                                                              17                      40                              Pos. reg. n-gon (0)
                                                 4
                                                                                                                                                                                      20
                                                                                                                                                              16
                                                 3                                                                                                                                     0
                                                                                                                                                              15                                4       6      8         10    12      14        16
                                                 2                                                                                                                                                                   n

                                                                                                                                                              14
                                                 1
                                                                                                                                                              13
                                                 0
                                                      0.00        0.05        0.10           0.15           0.20                                                   3         5        7             9          11             13            15
                                                                             Flow time t                                                                                                   Number of vertices n


Figure 2: (a) Strict monotonic contraction of ∆iso (t) = L(t)2 − 4πA(t) under Curve-Shortening
Flow (9) for both genuinely non-convex curves (dumbbell and 3-lobed star; vertical dotted lines
mark convexification) and a convex C+   2 asymmetric oval. (b) Discrete Wirtinger n-gon constant

4n tan(π/n) converging monotonically to 4π, with inset illustrating Remark 5.2: unit-circumradius
positively oriented regular n-gons have zero deficit, whereas negatively oriented regular n-gons
have strict deficit 8n2 sin2 (π/n) > 0.


7                                                    Scope and Limitations
Three structural boundaries merit explicit record:

                           1. Class C+2 vs. general compact convex bodies in Theorem 3.1. The curvature-radius inequalities

                              Q(ρmin ) ≥ 0 and Q(ρmax ) ≥ 0 require K ∈ C+   2 (0 < ρ
                                                                                      min ≤ ρmax < ∞); C
                                                                                                         ∞ strictly convex

                              bodies with isolated zero-curvature points such as {x4 +y 4 ≤ 1} (Remark 2.2) have ρmax = ∞.
                              By contrast, Q(rin ) ≤ 0 holds for every compact convex body with nonempty interior and
                              attains equality on disks and C 1 stadia K−rin + rin B2 (whose flat segments are excluded by
                              ρmax < ∞). Moreover, as Figure 1(a) shows, the curvature-spread upper bound exceeds ∆iso
                              by a factor of 6 already on m = 2 ovals.
                           2. Short-time differential identities vs. global CSF regularity. Theorem 4.1 analyzes smooth regu-
                              lar solutions on [0, T ) prior to extinction; global existence up to T = A(0)/(2π) and asymptotic
                              convergence to a round point are deep parabolic PDE theorems of Gage–Hamilton [9] (convex
                              curves) and Grayson [12] (arbitrary embedded plane curves).
                           3. Non-equilateral n-gons and orientation. Theorem 5.1(b) bounds En (z) ≥ L2 , which equals
                              L2 specifically for equilateral n-gons; establishing L2 ≥ 4n tan( πn )|A(z)| for non-equilateral
                              polygons requires a separate perimeter-preserving symmetrization step. For signed area A(z),
                              equality in (13) holds exclusively for positively oriented regular n-gons (or degenerate single
                              points), never for negatively oriented polygons (Remark 5.2).


References
                 [1] Wilhelm Blaschke. Kreis und Kugel. Veit & Comp., Leipzig, 1916.

                 [2] Tommy Bonnesen. Sur une amélioration de l’inégalité isopérimétrique du cercle et la
                     démonstration d’une inégalité de Minkowski. C. R. Acad. Sci. Paris, 172:1087–1089, 1921.

                 [3] Tommy Bonnesen. Les problèmes des isopérimètres et des isépiphanes. Gauthier-Villars,
                     Paris, 1929.


                                                                                                                          11


 [4] Oene Bottema. Eine obere grenze für das isoperimetrische defizit ebener kurven. Proc. Kon.
     Ned. Akad. Wetensch., 36:442–446, 1933.

 [5] Gerhard Dziuk. An algorithm for evolutionary surfaces. Numer. Math., 58(1):603–611, 1991.

 [6] Ky Fan, Olga Taussky, and John Todd. Discrete analogs of inequalities of Wirtinger. Monatsh.
     Math., 59:73–90, 1955.

 [7] Werner Fenchel. Über krümmung und windung geschlossener raumkurven. Math. Ann.,
     101:238–252, 1929.

 [8] Bent Fuglede. Stability in the isoperimetric problem for convex or nearly spherical domains
     in Rn . Trans. Amer. Math. Soc., 314(2):619–638, 1989.

 [9] Michael Gage and Richard S. Hamilton. The heat equation shrinking convex plane curves. J.
     Differential Geom., 23(1):69–96, 1986.

[10] Michael E. Gage. An isoperimetric inequality with applications to curve shortening. Duke
     Math. J., 50(4):1225–1229, 1983.

[11] Michael E. Gage. Curve shortening makes convex curves circular. Invent. Math., 76(2):357–
     364, 1984.

[12] Matthew A. Grayson. The heat equation shrinks embedded plane curves to round points. J.
     Differential Geom., 26(2):285–314, 1987.

[13] Helmut Groemer. Geometric Applications of Fourier Series and Spherical Harmonics.
     Cambridge University Press, 1996.

[14] Adolf Hurwitz. Sur quelques applications géométriques des séries de Fourier. Ann. Sci. École
     Norm. Sup. (3), 19:357–408, 1902.

[15] Robert Osserman. The isoperimetric inequality. Bull. Amer. Math. Soc., 84(6):1182–1238,
     1978.

[16] Åke Pleijel. Zwei kurze beweise der isoperimetrischen ungleichung. Arch. Math., 6:317–320,
     1955.

[17] Rolf Schneider. Convex Bodies: The Brunn–Minkowski Theory. Cambridge University Press,
     2nd edition, 2014.


                                               12
