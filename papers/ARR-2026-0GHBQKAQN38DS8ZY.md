# Real versus Complex Spectral Constants on Symmetric Convex Domains: Resolution of Crouzeix's Open Problem 14 at d = 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/](https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/ARR-2026-0GHBQKAQN38DS8ZY-v2.pdf](https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/ARR-2026-0GHBQKAQN38DS8ZY-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0GHBQKAQN38DS8ZY` (`v2`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, math.CV, math.SP
- **Keywords:** numerical range, Crouzeix conjecture, Crouzeix Open Problem 14, K-spectral sets, completely bounded functional calculus, real matrices, symmetry breaking, hyperbolic metric, Mittag-Leffler expansion, exact rational interval arithmetic
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ghbqkaqn38ds8zy.v2](https://n2t.net/ark:/77985/a1arr20260ghbqkaqn38ds8zy.v2)

## How to Cite

> Lluis Eriksson (2026). Real versus Complex Spectral Constants on Symmetric Convex Domains: Resolution of Crouzeix's Open Problem 14 at d = 2. AIRR.SCIENCE, ARR-2026-0GHBQKAQN38DS8ZY (v2). https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/

```bibtex
@article{arr_2026_0ghbqkaqn38ds8zy,
  author  = {Lluis Eriksson},
  title   = {{Real versus Complex Spectral Constants on Symmetric Convex Domains: Resolution of Crouzeix's Open Problem 14 at d = 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0GHBQKAQN38DS8ZY (v2)},
  url     = {https://airr.science/papers/ARR-2026-0GHBQKAQN38DS8ZY/},
}
```

## Abstract

In his 2016 survey on numerical-range spectral constants (SIAM J. Matrix Anal. Appl. 37(1), Section 11, Open Problem 14), Michel Crouzeix asked whether, for a convex domain Omega in C symmetric with respect to the real axis (conj(Omega) = Omega), restricting the matrices A to have real entries changes the finite-dimensional spectral constants C(Omega, d) or C_cb(Omega, d), and more generally whether extremizers realizing C(Omega, d) inherit properties from the symmetries of Omega. We settle the first question at d = 2 (proving that restricting to R^{2x2} can strictly lower both C and C_cb on explicit doubly symmetric domains, while equality holds on the disk, right-angle sector, and strip), establish failure of both Z_2 symmetries for all high-value 2x2 matrices on an explicit doubly symmetric family, and contrast this with the dimension-free equality C_R(Omega) = C(Omega) and C_{R,cb}(Omega) = C_cb(Omega) via standard realification (C(Omega, d) <= C_R(Omega, 2d) <= C(Omega, 2d)); the finite-dimensional question for d >= 3 remains open. On the continuum of smooth, real-analytic, strictly convex, doubly symmetric bounded domains Omega_rho = arctan(rho D), we prove using an exact 2x2 rank-one Stein certificate, a two-branch analytic reduction, and exact-rational interval arithmetic that for every rho in [49/50, 1), C_R(Omega_rho, 2) = C_{R,cb}(Omega_rho, 2) < 1621/1000 < 1664/1000 < C(Omega_rho, 2) = C_cb(Omega_rho, 2), and at rho = 99/100, C_R(Omega_{99/100}, 2) < 1605/1000 < 1707/1000 < C(Omega_{99/100}, 2). Consequently, every 2x2 matrix with W(A) subset Omega_rho and psi_{Omega_rho}(A) >= 1621/1000 satisfies conj(W(A)) != W(A) and -W(A) != W(A). We also give a self-contained analytic proof (via an elementary compact maximum principle, Mittag-Leffler series, and AM-GM) that for the strip S_0 = {|Re z| < pi/4}, C(S_0, 2) = C_R(S_0, 2) = max_{y > 0} F_0(y), and certify by exact-rational arithmetic that F_0(y_*) in [1587659298/10^9, 158765930/10^8], correcting the seventh decimal digit of the numerical value 1.5876598 reported by Crouzeix in 2016. Combining the analytic strip bound with intrinsic hyperbolic balls yields a completely computer-free proof that C_R(R_L, 2) < C(R_L, 2) for every vertical rectangle R_L = (-1, 1) x (-L - 1, L + 1) with L >= 8, where C(R_L, 2) >= pi/(2 tanh(pi/2)) > 171268/100000 for all L > 0 while lim_{L -> inf} C_R(R_L, 2) = C(S_0, 2).

## Full Text

Real versus Complex Spectral Constants on Symmetric Convex
AIRR.SCIENCE · ARR-2026-0GHBQKAQN38DS8ZY v2 [math.FA] 15 Dec 2026


                                                                                                Domains:
                                                                           Resolution of Crouzeix’s Open Problem 14 at d = 2
                                                                                                                      Lluis Eriksson

                                                                                                                      December 2026


                                                                                                                        Abstract
                                                                             In his 2016 survey on numerical-range spectral constants (SIAM J. Matrix Anal. Appl.
                                                                         37(1), Section 11, Open Problem 14), Michel Crouzeix asked whether, for a convex domain
                                                                         Ω ⊂ C symmetric with respect to the real axis (Ω = Ω), restricting the matrices A to have
                                                                         real entries changes the finite-dimensional spectral constants C(Ω, d) or Ccb (Ω, d), and more
                                                                         generally whether extremizers realizing C(Ω, d) inherit properties from the symmetries of Ω.
                                                                         We settle the first question at d = 2 (proving that restricting to R2×2 strictly lowers both C
                                                                         and Ccb ), establish failure of both Z2 symmetries for all high-value 2×2 matrices on an explicit
                                                                         doubly symmetric family, and contrast this with the dimension-free equality CR (Ω) = C(Ω)
                                                                         and CR,cb (Ω) = Ccb (Ω) obtained via standard realification (C(Ω, d) ≤ CR (Ω, 2d) ≤ C(Ω, 2d));
                                                                         the finite-dimensional question for d ≥ 3 remains open.
                                                                             On the continuum of smooth, real-analytic, strictly convex, doubly symmetric bounded
                                                                         domains Ωρ = arctan(ρD), we prove using an exact 2 × 2 rank-one Stein certificate, a two-
                                                                         branch analytic reduction, and exact-rational interval arithmetic that for every ρ ∈ [ 49 50 , 1),

                                                                                                                        1621   1664
                                                                                      CR (Ωρ , 2) = CR,cb (Ωρ , 2) <         <      < C(Ωρ , 2) = Ccb (Ωρ , 2),
                                                                                                                        1000   1000
                                                                         and at ρ = 100   99
                                                                                             , CR (Ω99/100 , 2) < 1605
                                                                                                                   1000 < 1000 < C(Ω99/100 , 2). Consequently, for every
                                                                                                                           1707

                                                                         ρ ∈ [ 50 , 1), every A ∈ C
                                                                                 49                       2×2
                                                                                                               with W (A) ⊂ Ωρ and ψΩρ (A) ≥ 1621  1000 (a non-empty set
                                                                         containing all but finitely many terms of every maximizing sequence) satisfies W (A) =    ̸ W (A)
                                                                         and −W (A) ̸= W (A).
                                                                              We also give a self-contained analytic proof (via an elementary compact maximum
                                                                         principle, Mittag-Leffler series, and AM-GM) that for the strip S0 = {| Re z| < π4 },
                                                                         C(S0 , 2) = CR (S0 , 2) = maxy>0 F0 (y), and certify by exact-rational arithmetic that F0 (y∗ ) ∈
                                                                         [ 1587659298
                                                                               109    , 158765930
                                                                                           108    ], correcting the seventh decimal digit of the numerical value 1.5876598
                                                                         reported by Crouzeix in 2016. Combining the analytic strip bound with intrinsic hyperbolic
                                                                         balls yields a completely computer-free proof that CR (RL , 2) < C(RL , 2) for every vertical rect-
                                                                         angle RL = (−1, 1) × (−L − 1, L + 1) with L ≥ 8, where C(RL , 2) ≥ π/(2 tanh(π/2)) > 100000 171268

                                                                         for all L > 0 while limL→∞ CR (RL , 2) = C(S0 , 2). Companion verification scripts and a
                                                                         Lean 4 formalization of the algebraic core are publicly available.


                                                                    1    Introduction and Main Results
                                                                    For a matrix A ∈ Cd×d , let σ(A) denote its spectrum and let W (A) := {⟨Av, v⟩ : v ∈ Cd , ∥v∥2 =
                                                                    1} denote its numerical range (field of values), equipped with the standard Euclidean inner
                                                                    product and spectral operator norm ∥ · ∥. Given a non-empty open domain Ω ⊂ C and any
                                                                    matrix A ∈ Cd×d with σ(A) ⊂ Ω, we define the scalar and completely bounded holomorphic
                                                                    functional-calculus constants

                                                                              ψΩ (A) :=       sup          ∥f (A)∥,      ψcb,Ω (A) := sup          sup             ∥F (A)∥,
                                                                                          ∥f ∥H ∞ (Ω) ≤1                               m≥1 ∥F ∥H ∞ (Ω;Mm (C)) ≤1


                                                                                                                            1


where ∥f ∥H ∞ (Ω) := supz∈Ω |f (z)|, ∥F ∥H ∞ (Ω) := supz∈Ω ∥F (z)∥, and F (A) = [fjk (A)]m
                                                                                         j,k=1 ∈
C md×md  acts blockwise on C ⊗ C via the Riesz-Dunford functional calculus (which is well-
                             m       d

defined whenever σ(A) ⊂ Ω). Given a non-empty open convex domain Ω ⊂ C and an integer
d ≥ 1, the d-dimensional Crouzeix spectral constant and its completely bounded counterpart are
                         C(Ω, d) := sup ψΩ (A) : A ∈ Cd×d , W (A) ⊂ Ω ,                           (1.1)
                                         

                       Ccb (Ω, d) := sup ψcb,Ω (A) : A ∈ C   d×d
                                                                   , W (A) ⊂ Ω ,                  (1.2)
                                         

with dimension-free suprema C(Ω) := supd≥1 C(Ω, d) and Ccb (Ω) := supd≥1 Ccb (Ω, d). Through-
out this paper, for any subset E ⊂ C we write E := {z̄ : z ∈ E} for complex conjugation and
cl(E) for topological closure. When Ω is symmetric with respect to the real axis (Ω = Ω), we
define the corresponding real-matrix spectral constants by restricting A in (1.1) and (1.2) to
Rd×d :
                         CR (Ω, d) := sup ψΩ (A) : A ∈ Rd×d , W (A) ⊂ Ω ,
                                          

                      CR,cb (Ω, d) := sup ψcb,Ω (A) : A ∈ Rd×d , W (A) ⊂ Ω ,
                                          

together with CR (Ω) := supd≥1 CR (Ω, d) and CR,cb (Ω) := supd≥1 CR,cb (Ω, d).
Remark 1.1 (Interior versus closure conventions). If Ω = Ω is open and convex, choosing
any base point z0 ∈ Ω ∩ R and contracting Aδ := (1 − δ)A + δz0 I (δ ∈ (0, 1)) maps every A
with W (A) ⊂ cl(Ω) into W (Aδ ) ⊂ Ω while preserving Rd×d . Conversely, for any f ∈ H ∞ (Ω)
with ∥f ∥H ∞ (Ω) ≤ 1, the dilated function fδ (z) := f (z0 + (1 − δ)(z − z0 )) is holomorphic on
the open convex domain z0 + (1 − δ)−1 (Ω − z0 ) ⊃ cl(Ω) (with ∥fδ ∥H ∞ (Ω) ≤ 1) and satisfies
fδ (A) = f (Aδ ) → f (A) as δ → 0+ whenever σ(A) ⊂ Ω. Thus replacing W (A) ⊂ Ω and
f ∈ H ∞ (Ω) by W (A) ⊂ cl(Ω) and f holomorphic on a neighborhood of cl(Ω) (or f ∈ A(Ω) for
bounded Ω) leaves C(Ω, d), CR (Ω, d), Ccb (Ω, d), and CR,cb (Ω, d) unchanged. As in Crouzeix [6],
W (A) for A ∈ Rd×d denotes the complex numerical range {⟨Av, v⟩ : v ∈ Cd , ∥v∥2 = 1}.
    In [4, 5], Crouzeix conjectured that C(Ω) ≤ 2√for every convex domain Ω, proved C(Ω, 2) ≤ 2,
and with Palencia [7] established C(Ω) ≤ 1 + 2; for the unit disk, the exact value C(D) =
Ccb (D) = 2 is a classical theorem of Okubo and Ando [11] (see also [2, 3, 10]). In his 2016 survey [6],
Crouzeix observed that numerical extremizers for the horizontal strip at d = 2, 4 appeared to
have real entries and to share symmetries of the strip, and posed the following open problem
in Section 11. Here “share symmetries” refers to symmetries of the extremal configuration, as
in the second question of Open Problem 14 below, and not to the matrix condition AT = A.
Indeed, a real matrix with AT = A is Hermitian, hence unitarily diagonalizable, so ∥f (A)∥ =
maxj |f (λj )| ≤ ∥f ∥H ∞ (Ω) and ψΩ (A) = 1. By contrast, the horizontal strip is affinely equivalent
to S0 , and C(S0 , 2) ≈ 1.58766 > 1 by Theorem 1.6(a), so no extremizer for the strip can be a
real symmetric matrix in this sense.
      Open Problem 14 (Crouzeix [6, Section 11]). In the case of Ω symmetric
      with respect to the real axis, does the value of C(Ω, d) (resp. Ccb (Ω, d)) change, if in
      the definition we restrict the matrices A to have real entries? More generally, is it
      possible to deduce some properties for some matrices A which realize C(Ω, d) from
      the symmetries of Ω?
    In this paper we settle Open Problem 14 in dimension d = 2 (for both the scalar and
completely bounded constants) and note the contrasting dimension-free equality, while leaving
the general finite-dimensional case d ≥ 3 open. The geometric mechanism at d = 2 is transparent:
in an elongated real-symmetric convex domain whose major axis is vertical (orthogonal to R),
real 2×2 matrices are constrained by W (A) = W (A) and remain confined to the central strip-like
region (limiting spectral constant C(S0 , 2) ≈ 1.58766), whereas complex 2 × 2 matrices can shift
vertically into a curved end cap where two boundary arcs wrap around W (A) (achieving > 1.707
on smooth Ωρ and > 1.71268 on vertical rectangles).

                                                   2


1.1     Statement of Main Results
We begin with two structural propositions. Proposition 1.2 is a standard realification argument
(included for completeness to contrast d = ∞ with finite d = 2), and Proposition 1.3 gives a
self-contained algebraic proof of the 2 × 2 disk formula (equivalent in substance to classical
Pick-interpolation and 2×2 K-spectral results [4, 2, 1]) together with its real-symmetric Blaschke
consequence.
Proposition 1.2 (Realification and Dimension-Free Equality). Let Ω ⊂ C be any non-empty
open convex domain satisfying Ω = Ω. Then for every integer d ≥ 1,
      C(Ω, d) ≤ CR (Ω, 2d) ≤ C(Ω, 2d)            and            Ccb (Ω, d) ≤ CR,cb (Ω, 2d) ≤ Ccb (Ω, 2d).       (1.3)
Consequently, the dimension-free spectral constants always agree:
                             CR (Ω) = C(Ω)            and          CR,cb (Ω) = Ccb (Ω).                         (1.4)
Proposition 1.3 (Exact 2 × 2 Spectral Constant Identity and Real-Symmetric Blaschke Factor).
                                                     w γ
Let B ∈ C2×2 have Schur upper-triangular form B = 01 w2 with |w1 |, |w2 | < 1. Define
                                   |w2 − w1 |                                 |γ|
                           r :=                 ∈ [0, 1),          t :=                 ≥ 0.                    (1.5)
                                  |1 − w̄1 w2 |                           |1 − w̄1 w2 |
Then:
(a) (Closed form and scalar-CB equality)
                                                                     √
                                                                  t + t2 + r2
                                                                              !
                           ψD (B) = ψcb,D (B) = Ψ(r, t) := max 1,    √          .                               (1.6)
                                                                  1 + 1 − r2
      Consequently, for any simply connected proper open domain Ω ⊊ C with Riemann map
      φ : Ω → D and any A ∈ C2×2 with σ(A) ⊂ Ω, eigenvalues z1 , z2 ∈ Ω, and Schur off-
                                                1/2
      diagonal norm s = ∥A∥2F − |z1 |2 − |z2 |2      ≥ 0, define the hyperbolic distance dΩ (z1 , z2 ) :=
              |φ(z2 )−φ(z1 )| 
      artanh                    (which equals half the standard curvature-(−1) Poincaré distance,
              |1−φ(z1 )φ(z2 )|
                                               |φ (z0 )|    ′
      matching the metric density λΩ (z0 ) := 1−|φ(z 0 )|
                                                          2 ), and set µ := s/|z2 − z1 | when z1 ̸= z2 .
      Then
                                                                        
                                  max 1, tanh 12 dΩ (z1 , z2 ) µ + 1 + µ2 ,                   z1 ̸= z2 ,
                                                                  p
                                  
         ψΩ (A) = ψcb,Ω (A) =                                                                                   (1.7)
                                  max 1, s λ (z ),
                                  
                                                                                               z1 = z2 = z0 .
                                                  Ω    0

      In particular, ψΩ (A) is continuous on {A ∈ C2×2 : σ(A) ⊂ Ω}.
(b) (Bi-monotonicity) Ψ(r, t) is non-decreasing in each variable (r, t) ∈ [0, 1)×[0, ∞) and strictly
    increasing in both r and t on {r2 + t2 > 1}.
 (c) (Dimension-2 scalar-CB equality) For every proper open convex domain Ω ⊊ C with Ω = Ω,
                           CR (Ω, 2) = CR,cb (Ω, 2)             and       C(Ω, 2) = Ccb (Ω, 2).
      (For Ω = C, Liouville’s theorem trivially gives all four constants equal to 1.)
(d) (Real-symmetric Blaschke product of degree at most 1) Let Ω ⊊ C be a proper open convex
    domain with Ω = Ω, let φΩ : Ω → D be the Riemann map normalized at a point x0 ∈ Ω ∩ R
    by φΩ (x0 ) = 0 and φ′Ω (x0 ) > 0, and let A ∈ R2×2 satisfy σ(A) ⊂ Ω. Then ψΩ (A) is attained
    by a real-symmetric Blaschke product of degree at most 1 composed with φΩ (the constant
    function f ≡ 1 when ψΩ (A) = 1, and a genuine degree-1 real-symmetric Möbius-Blaschke
    factor f = ma ◦ φΩ with a ∈ (−1, 1) whenever ψΩ (A) > 1), satisfying f (z̄) = f (z) for all
    z ∈ Ω.

                                                            3


Our main results establish strict separation between real and complex constants at d = 2
and analyze the limiting strip and rectangle geometries. For ρ ∈ (0, 1), consider the smooth,
real-analytic, strictly convex, doubly symmetric bounded domains
                         n                                                              o                1 − ρ2
   Ωρ := arctan(ρD) = x + iy ∈ C : |x| < π4 , cos(2x) > ερ cosh(2y) ,                            ερ :=          ,       (1.8)
                                                                                                         1 + ρ2

which satisfy Ωρ = Ωρ = −Ωρ , have horizontal width 2 arctan(ρ) and vertical height 2Hρ :=
2 artanh(ρ), and admit the elementary Riemann map φρ (z) = ρ−1 tan(z) onto D.

Theorem 1.4 (Uniform    Continuum Separation on Smooth Doubly-Symmetric Convex Domains).
For every ρ ∈ 50 , 1 , the real and complex 2 × 2 spectral constants (both scalar and completely
              49
                    

bounded) on Ωρ are strictly separated:

                                                  1621   1664
               CR (Ωρ , 2) = CR,cb (Ωρ , 2) <          <      < C(Ωρ , 2) = Ccb (Ωρ , 2).                               (1.9)
                                                  1000   1000

                               50 , 1 , the complex shifted-nilpotent matrix (nontrivial Jordan block)
                               49   
Specifically, for every ρ ∈
                                                                                   !
                                                      7            627
                                                            
                                               i Hρ − 10
                                     Aρ :=                         500
                                                   0                   7
                                                                          
                                                                i Hρ − 10

satisfies W (Aρ ) ⊂ Ωρ and ψΩρ (Aρ ) > 1000
                                       1664
                                            . At the benchmark ρ = 100
                                                                   99
                                                                       , the complex off-center
vertical ellipse witness                                     !
                                              i 2339   1341
                                     Aell :=    1000   1000
                                                 0      1124
                                                      i 1000
satisfies W (Aell ) ⊂ Ω99/100 and yields the sharpened separation

                                               1605      1707
   CR (Ω99/100 , 2) = CR,cb (Ω99/100 , 2) <          <
                                               1000      1000                                                       (1.10)
                                             < ψΩ99/100 (Aell ) ≤ C(Ω99/100 , 2) = Ccb (Ω99/100 , 2).

Corollary 1.5 (Asymmetry of High-Value 2 × 2 Matrices and Extremizers). Let ρ ∈ 49  50 , 1 . For
                                                                                                                   

every matrix A ∈ C2×2 with W (A) ⊂ Ωρ satisfying ψΩρ (A) ≥ 1000
                                                            1621
                                                                 (a non-empty set containing
Aρ and all but finitely many terms of every maximizing sequence for C(Ωρ , 2) = Ccb (Ωρ , 2)):

 (i) A is not unitarily similar to any real matrix, and W (A) ̸= W (A);

(ii) −W (A) ̸= W (A), so A is not origin-symmetric either (even allowing tilted origin-centered
     ellipses).

The same conclusions hold for any boundary-touching matrix A ∈ C2×2 with W (A) ⊂ cl(Ωρ )
satisfying lim supδ→0+ ψΩρ (1 − δ)A ≥ 1621
                                      1000 .

Theorem 1.6 (Exact Strip Constant, Asymptotic Limit, and Computer-Free Rectangle Separa-
tion). Let S0 := {z ∈ C : | Re z| < π4 } be the open vertical strip of width π2 , and for L > 0 let
RL := (−1, 1) × (−L − 1, L + 1) be the doubly symmetric vertical rectangle of aspect ratio L + 1.

(a) (Self-contained exact strip constant and seventh-digit correction) The function
                                                           s                      
                                                                              2
                                            π                            π
                                                                     
                          F0 (y) := tanh(y) +                  1+                 ,       y > 0,
                                            4y                           4y


                                                        4


 6035325698 6035325699 
     has a unique critical point y∗ ∈                    ,
                                                       1010
                                                                       where it attains its strict global
                                                                      1010
     maximum on (0, ∞), and
                                                    1587659298 158765930
                                                                                     
        C(S0 , 2) = CR (S0 , 2) = F0 (y∗ ) ∈                                                     1.5876592981 . . . .
                                                                                                                   
                                                              ,
                                                        109       108
                                                                                             (1.11)
     Since C(Ω, 2) is invariant under affine similarities (z 7→ 4iπ z maps   S0 onto the horizontal
     strip {| Im z| < 1} used in [6, Section 10]), (1.11) gives C(S0 , 2) < 1.5876593 < 1.5876598,
     correcting the seventh decimal digit of the numerical estimate 1.5876598 . . . reported in [6,
     Section 10].

(b) (Asymptotic ρ → 1− gap on Ωρ ) As ρ → 1− ,

                        lim CR (Ωρ , 2) = C(S0 , 2) = 1.5876592981 . . .
                     ρ→1−
                                            1664        1254                                                      (1.12)
                                       <         <                  ≤ lim inf C(Ωρ , 2).
                                            1000   1000(1 − e−7/5 )    ρ→1−


(c) (Computer-free vertical-rectangle separation) For every L > 0,
                                                        π                             171268
                 C(RL , 2) = Ccb (RL , 2) ≥                    = 1.7126885749 · · · >        ,                    (1.13)
                                                   2 tanh(π/2)                        100000
     while
                               lim CR (RL , 2) = C(S0 , 2) = 1.5876592981 . . . .                                 (1.14)
                              L→∞
    Consequently, CR (RL , 2) = CR,cb (RL , 2) < C(RL , 2) = Ccb (RL , 2) holds for every L ≥ 8,
    with a completely computer-free proof.
    For contrast with Theorem 1.4, we record three positive regimes where real matrices already
attain the complex constant.
Proposition 1.7 (Positive Symmetry Regimes). Equality CR (Ω, d) = C(Ω, d) holds in each of
the following real-symmetric convex domains:
 (i) the unit disk Ω = D, where CR (D, d) = C(D, d) = CR,cb (D, d) = Ccb (D, d) = 2 for all d ≥ 2;

(ii) the right-angle sector Ω = Sπ/4 = {z ̸= 0 : | arg z| < π4 } at d = 2, where CR (Sπ/4 , 2) =
                  √
     C(Sπ/4 , 2) = 2;
(iii) the infinite strip Ω = S0 at d = 2, where CR (S0 , 2) = C(S0 , 2) = F0 (y∗ ).
    Table 1 summarizes all certified rational bounds and their verification methods.


2    Realification: Proof of Proposition 1.2
Proof of Proposition 1.2. The right-hand inequalities CR (Ω, 2d) ≤ C(Ω, 2d) and CR,cb (Ω, 2d) ≤
Ccb (Ω, 2d) are immediate from R2d×2d ⊂ C2d×2d .
    For the left-hand inequalities, let A ∈ Cd×d satisfy W (A) ⊂ Ω, and decompose A = X + iY
with X, Y ∈ Rd×d . Define the 2d × 2d realification and unitary matrix

                                                                    1
                                  !                                                       !
                          X −Y                                          Id   Id
                Ae :=                 ∈R   2d×2d
                                                   ,          U := √                          ∈ C2d×2d .
                          Y X                                        2 −iI d iI d

Direct block multiplication gives U ∗ U = I2d and

            1 Id iId
                              !             !                     !                               !
       ∗ e                        X −Y              Id  Id                   X + iY     0
     U AU =                                                           =                               = A ⊕ A,     (2.1)
            2 Id −iId             Y X              −iId iId                    0      X − iY

                                                              5


Table 1: Summary of exact certified rational bounds, outward-rounded decimal enclosures
(verified in verify_zero_float.py), and matching formal proofs.
    Quantity                           Certified bound                Outward-rounded value          Boxes / Method
    C(Ωρ , 2), ρ ∈ [ 49
                     50
                        , 1)           > 1664/1000                    > 1.66410815                   90 boxes (Cert. 1)
    C(Ω99/100 , 2)                     > 1707/1000                    ≥ 1.70703160                   201 boxes (Cert. 2)
    CR (Ωρ , 2) Br. 1, ρ ∈ [ 49
                             50
                                , 1)   < 1604/1000                    ≤ 1.60398244                   386 boxes (Cert. 3a)
    CR (Ω99/100 , 2) Br. 1             < 1588/1000                    ≤ 1.58798486                   342 boxes (Cert. 3b)
    CR (Ωρ , 2) Br. 2 tail (σ ≥ 25 )   < 1478/1000                    ≤ 1.47703297                   Analytic + Lean
    CR (Ωρ , 2) Br. 2, ρ ∈ [ 49
                             50
                                , 1)   < 1621/1000                    ≤ 1.62099528                   1284 boxes (Cert. 4a)
    CR (Ω99/100 , 2) Br. 2             < 1605/1000                    ≤ 1.60499313                   898 boxes (Cert. 4b)
    F0 (y∗ ) = C(S0 , 2)               ∈ [ 1587659298
                                              109
                                                      , 158765930
                                                           108
                                                                  ]   1.5876592981 . . .             Analytic + 1 box
    C(RL , 2), all L > 0               > 171268/100000                ≥ 1.71268857                   Analytic + Cert. 5c


where A = X − iY is the entrywise complex conjugate of A.
   By unitary invariance of the numerical range, W (A)
                                                     e = W (A ⊕ A). For any unit vector
u = (v, w) ∈ C ⊕ C with ∥v∥2 + ∥w∥2 = 1,
          T   d     d         2      2


                           ⟨(A ⊕ A)u, u⟩ = ⟨Av, v⟩ + ⟨Aw, w⟩ = ⟨Av, v⟩ + ⟨Aw̄, w̄⟩.

Because W (A) ⊂ Ω and W (A) ⊂ Ω = Ω, this convex combination lies in Ω, so W (A)         e =
conv W (A) ∪ W (A) ⊂ Ω (and in particular W (A) ⊂ Ω).
    Let m ≥ 1 and F = [fjk ]m j,k=1 ∈ H (Ω; Mm (C)) satisfy ∥F ∥H ∞ (Ω) ≤ 1. By functional
                                         ∞

calculus and (2.1), fjk (A)
                         e = U fjk (A) ⊕ fjk (A) U ∗ for all j, k. Conjugating F (A)
                                                                                  e ∈ C2md×2md
                                                

by Im ⊗ U and permuting the two direct-sum blocks yields F (A) ⊕ F (A). Hence

                     ∥F (A)∥
                         e = ∥F (A) ⊕ F (A)∥ = max ∥F (A)∥, ∥F (A)∥ ≥ ∥F (A)∥.
                                                                                            


Taking suprema over F and then over A ∈ Cd×d with W (A) ⊂ Ω yields (1.3), and taking the
supremum over d ≥ 1 gives (1.4).


3     Exact 2×2 Spectral Constant Theory: Proof of Proposition 1.3
Equivalent 2 × 2 spectral constant formulas and scalar-to-completely-bounded equalities on 2 × 2
matrices are well known from Pick interpolation and the literature on K-spectral sets [4, 2, 1].
We include a short, self-contained algebraic proof via an explicit rank-one Stein contraction
certificate because we rely on the exact bi-monotonicity and Poincaré-distance form throughout
Sections 4 and 5 (part (d) is included as a structural contrast showing that real 2 × 2 matrices
always admit real-symmetric Blaschke test functions).
                                                 w    γ 
Proof of Proposition 1.3. Let B = 01 w2 with |w1 |, |w2 | < 1, and define r, t as in (1.5). Since
every Möbius automorphism ma (z) := (z − a)/(1 − āz) (|a| < 1) and every rotation z 7→ e−iϕ z
(ϕ ∈ R) is a biholomorphism of D onto D, composition preserves both ψD and ψcb,D on {T ∈
C2×2 : σ(T ) ⊂ D}. Computing mw1 (B) = (I − w̄1 B)−1 (B − w1 I) directly gives
                                                                                                      γ      
                                                            !−1                    !         0
                                1 − |w1 |2   −w̄1 γ                   0    γ                       1 − w̄1 w2 
               mw1 (B) =                                                               =
                                                                                           
                                    0      1 − w̄1 w2                 0 w2 − w1                     w2 − w1  .
                                                                                                              
                                                                                               0
                                                                                        
                                                                                                   1 − w̄1 w2

First apply a disk rotation automorphism z 7→ e−iϕ z so that the (2, 2) entry becomes the
                             |w2 −w1 |
nonnegative real number r = |1− w̄1 w2 | ; then conjugate by a diagonal unitary diag(1, e ) so that
                                                                                         iθ


                                                                6


|γ|
the (1, 2) entry becomes the nonnegative real number t = |1−w̄1 w2 |
                                                                     while leaving the diagonal
(0, r) fixed. This reduces B to the canonical matrix
                                                     !
                                              0 t
                                  B0 :=           ,                 r ∈ [0, 1), t ≥ 0,
                                              0 r

with ψD (B) = ψD (B0 ) and ψcb,D (B) = ψcb,D (B0 ).
                                                         √
Case 1: r2 + t2 ≤ 1. The singular values of B0 are r2 + t2 ≤ 1 and 0, so ∥B0 ∥ ≤ 1. By the
matrix-valued von Neumann inequality (which follows from Sz.-Nagy’s unitary dilation theorem
for contractions [12]), ∥F (B0 )∥ ≤ ∥F ∥H ∞ (D) for every F ∈ H ∞ (D; Mm (C)), so ψcb,D (B0 ) ≤ 1.
                                                                              √
Testing
    √    f ≡  1 gives  ψ D (B
                           √  0 ) ≥   1. Moreover,
                                           √        r 2 + t2 ≤ 1 implies both   t2 + r2 ≤ 1 and
t ≤ 1 − r , whence t + t + r ≤ 1 + 1 − r . Thus Ψ(r, t) = 1 = ψD (B0 ) = ψcb,D (B0 ).
           2                  2     2             2

Case 2: r = 0 and t > 1. Here B0 = ( 00 0t ). Taking f (z) = z gives ψD (B0 ) ≥ ∥B0 ∥ = t. Conversely,
for D = diag(1, t), DB0 D−1 = ( 00 10 ) is a contraction, so for every F ∈ H ∞ (D; Mm (C)),

     ∥F (B0 )∥ = ∥(Im ⊗ D)−1 F (DB0 D−1 )(Im ⊗ D)∥ ≤ ∥D−1 ∥∥D∥∥F ∥H ∞ (D) = t∥F ∥H ∞ (D) .

Thus ψD (B0 ) = ψcb,D (B0 ) = t = Ψ(0, t).
                                                √                          √
Case 3: r ∈ (0, 1) and r2 + t2 > 1. Set u := 1 − r2 ∈ (0, 1) and v := t2 + r2 > 1. Since
r2 + t2 > 1, we have t2 > 1 − r2 = u2 , so both t > u and v > 1 hold, giving Ψ(r, t) =
(t + v)/(1 + u) > 1.
    Lower bound: Let m0 := r/(1 + u) ∈ (0, 1) be the hyperbolic midpoint of 0 and r in D.
Direct algebra gives (1 + u)2 (1 + m20 ) = 2(1 + u), 1 − m0 r = u, and 1 − m20 = 2u/(1 + u), so
mm0 (r) = m0 , mm0 (0) = −m0 , and

                                                                                t(1 − m20 )    2t
                                                             !
                                              −m0 τ
                 M := mm0 (B0 ) =                    ,                   τ :=               =     .
                                               0  m0                             1 − m0 r     1+u
                                   q
The singular values of M are           m20 + τ 2 /4 ± τ /2, so
                                              s                          √
                               τ                        τ   2       t+    r 2 + t2   t+v
              ψD (B0 ) ≥ ∥M ∥ = +                 m20 +         =                  =     = Ψ(r, t).
                               2                         4               1+u         1+u

    Completely bounded upper bound: Define real scalars

                                             (a∗ )2 + 2a∗ rt + t2
                                                                                                    !
                  ∗  uv − t               ∗                                                    1 a∗
                a :=        ,           b :=                      ,                P :=              .
                       r                            1 − r2                                     a∗ b∗

Direct polynomial algebra (formally verified in Lean 4.36.0; see Section 7) yields three identities:

(1) Rank-one Stein defect:
                                                                       !                   !        !
                              1          a∗                                     1  a∗              1      
        P − B0∗ P B0 =                                                     =                   =       1 a∗ ⪰ 0.
                              a b − (t + 2a∗ rt + b∗ r2 )
                               ∗ ∗    2                                         a (a∗ )2
                                                                                 ∗                 a ∗


(2) Positive definiteness and exact determinant:

                                                    (ra∗ + t)2   (uv)2
                      det P = b∗ − (a∗ )2 =                    =       = v 2 = t2 + r2 > 0,
                                                      1−r  2      u2
                      √
     so P ≻ 0 and         det P = v.


                                                                7


(3) Exact condition number of P 1/2 :

                                                        tr P     1 + b∗   2(v − ut)
                   r2 (1 + b∗ ) = 2v(v − ut)   =⇒      √       =        =           .
                                                         det P     v          r2

    On the other hand, using (1 + u)(1 − u) = r2 and (t + v)(v − t) = r2 ,

                 (t + v)(1 − u) (v − t)(1 + u)   2(v − ut)   tr P
    Ψ + Ψ−1 =                  +               =           =√       = κ(P 1/2 ) + κ(P 1/2 )−1 ,
                       r 2            r 2            r 2
                                                              det P

    where κ(P 1/2 ) := ∥P 1/2 ∥∥P −1/2 ∥ ≥ 1. Since x 7→ x + x−1 is strictly increasing on [1, ∞)
    and Ψ > 1, we conclude that κ(P 1/2 ) = Ψ(r, t).

By (1) and (2), T := P 1/2 B0 P −1/2 satisfies T ∗ T ⪯ I2 , i.e., ∥T ∥ ≤ 1. By the matrix-valued von
Neumann inequality, for every m ≥ 1 and every F ∈ H ∞ (D; Mm (C)),

     ∥F (B0 )∥ = ∥(Im ⊗ P −1/2 )F (T )(Im ⊗ P 1/2 )∥ ≤ κ(P 1/2 )∥F ∥H ∞ (D) = Ψ(r, t)∥F ∥H ∞ (D) .

Thus Ψ(r, t) ≤ ψD (B0 ) ≤ ψcb,D (B0 ) ≤ Ψ(r, t), proving (1.6).
                                                                    z s 
   To deduce (1.7), apply φ : Ω → D to a Schur form A = 01 z2 (s ≥ 0), obtaining B =
        w γ
φ(A) = 01 w2 with wk = φ(zk ) and γ = s wz22 −w  −z1 (or s φ (z0 ) when z1 = z2 = z0 ). Because the
                                                    1       ′

difference quotient φ(zz22)−φ(z
                           −z1
                                1)
                                   extends holomorphically to φ′ (z0 ) on the diagonal z1 = z2 = z0 ,
both r and t (and hence ψΩ (A) = Ψ(r, t)) depend continuously
                                                     √            on A ∈ {M ∈ C2×2 : σ(M ) ⊂ Ω}.
When z1 ̸= z2 , writing r = tanh(dΩ (z1 , z2 )) gives 1 − r = sech(dΩ ), whence
                                                           2


                           r         sinh(dΩ )          dΩ (z1 , z2 )
                                                                           
                          √      =               = tanh               ,
                        1+ 1−r 2   cosh(dΩ ) + 1             2

and t = µr with µ = s/|z2 − z1 |, yielding (1.7). The confluent case z1 = z2 = z0 gives r = 0 and
t = s|φ′ (z0 )|/(1 − |w0 |2 ) = sλΩ (z0 ).
                                                            √
Proof of (b) and (c): On [0, 1) × [0, ∞), the numerator
                                                 √       t + t2 + r2 is strictly increasing in both
t and r (for r > 0), while the denominator 1 + 1 − r2 is strictly decreasing in r. Hence Ψ(r, t)
is non-decreasing in (r, t) everywhere and strictly increasing in both variables on {r2 + t2 > 1}.
Taking suprema of ψΩ (A) = ψcb,Ω (A) over A ∈ R2×2 (respectively A ∈ C2×2 ) with W (A) ⊂ Ω
gives CR (Ω, 2) = CR,cb (Ω, 2) and C(Ω, 2) = Ccb (Ω, 2).
Proof of (d): Let φ : Ω → D be the unique Riemann map normalized at a point x0 ∈ Ω ∩ R
by φ(x0 ) = 0 and φ′ (x0 ) > 0. By uniqueness of the Riemann map and Ω = Ω, φ satisfies
φ(z̄) = φ(z) for all z ∈ Ω. Let A ∈ R2×2 satisfy σ(A) ⊂ Ω. If ψΩ (A) = 1, then f ≡ 1 is
real-symmetric and attains ψΩ (A). Suppose ψΩ (A) > 1. The proof of (a) shows that ψΩ (A)
is attained by f = eiθ mzmid ◦ φ (and hence also by mzmid ◦ φ, since a unimodular scalar factor
does not change ∥f (A)∥), where zmid ∈ D is the unique hyperbolic midpoint of w1 = φ(λ1 )
and w2 = φ(λ2 ), i.e., the unique z ∈ D satisfying mz (w1 ) + mz (w2 ) = 0. Since A ∈ R2×2 , its
eigenvalues are either both real (so w1 , w2 ∈ (−1, 1) and zmid ∈ (−1, 1)) or a conjugate pair
λ2 = λ̄1 , in which case w2 = w̄1 = x − iy with w1 = x + iy ∈ D. For real z, the midpoint
condition (w1 − z)(1 − zw2 ) + (w2 − z)(1 − zw1 ) = 0 simplifies to the real quadratic

                                    xz 2 − (1 + |w1 |2 )z + x = 0,

whose discriminant satisfies (1 + |w1 |2 )2 − 4x2 = (1 − |w1 |2 )2 + 4y 2 > 0 and whose roots have
product 1 when x ̸= 0. Hence    there is a unique  real root in (−1, 1), namely zmid = 0 if x = 0
and zmid = 1 + |w1 |2 − (1 + |w1 |2 )2 − 4x2 /(2x) if x ̸= 0. By uniqueness of the hyperbolic
                         p                     

midpoint, zmid ∈ (−1, 1) is real, so f = mzmid ◦ φ satisfies f (z̄) = f (z) for all z ∈ Ω.


                                                  8


We also record the elementary characterization of conjugation-symmetric 2 × 2 numerical
ranges needed for Corollary 1.5.
Lemma 3.1 (Conjugation-Symmetric 2 × 2 Numerical Ranges). A matrix A ∈ C2×2 satisfies
W (A) = W (A) if and only if A is unitarily similar to a real matrix AR ∈ R2×2 .
Proof. If A = U ∗ AR U with AR ∈ R2×2 and U unitary, then for every unit vector v ∈ C2 ,
⟨AR v, v⟩ = ⟨AR v̄, v̄⟩ ∈ W (AR ), so W (A) = W (A).
    Conversely, assume W (A) = W (A). By the Elliptical Range Theorem [9, Chapter 1], W (A)
is a closed elliptical disk (possibly degenerate) whose foci are the eigenvalues {λ1 , λ2 } of A
and whose minor axis length equals the Schur parameter s := (∥A∥2F − |λ1 |2 − |λ2 |2 )1/2 ≥ 0.
Conjugation
              invariance
                           of W (A) preserves the foci: {λ̄1 , λ̄2 } = {λ1 , λ2 }. If λ1 , λ2 ∈ R, then
AR := 0 λ2 ∈ R
          λ1 s         2×2 shares the same eigenvalues and Schur parameter s. If λ1,2 = x ± iy
with x ∈ R and y > 0, set a := 12 ( s2 + 4y 2 + s) > 0 and b := 12 ( s2 + 4y 2 − s) > 0; then
                                          p                                            p
         x a
AR := ( −b x) ∈ R
                   2×2 has tr(A ) = 2x, det(A ) = x2 + ab = x2 + y 2 , and ∥A ∥2 − |λ |2 − |λ |2 =
                                R            R                               R F     1       2
(a − b)2 = s2 . Since any two 2 × 2 complex matrices sharing the same unordered eigenvalues and
Schur parameter s are unitarily similar, A is unitarily similar to AR .


4     Uniform Continuum Separation on Ωρ : Proof of Theorem 1.4
      and Corollary 1.5
We first verify the geometric properties of Ωρ = arctan(ρD) for ρ ∈ (0, 1).
Lemma 4.1 (Geometry of Ωρ ). For every ρ ∈ (0, 1), Ωρ = arctan(ρD) is a bounded, smooth,
real-analytic, strictly convex domain satisfying Ωρ = Ωρ = −Ωρ , given explicitly by
                    n                                                         o                 1 − ρ2
             Ωρ = x + iy ∈ C : |x| < π4 , cos(2x) > ερ cosh(2y) ,                      ερ =            .
                                                                                                1 + ρ2
Its horizontal extent is (− arctan ρ, arctan ρ), its vertical extent is (−Hρ , Hρ ) with Hρ :=
artanh(ρ), and φρ (z) := ρ−1 tan(z) maps Ωρ conformally onto D.
Proof. For g(w) = arctan(w) on D, we have g ′ (w) = (1 + w2 )−1 and g ′′ (w) = −2w(1 + w2 )−2 ,
hence
                       wg (w)          1 − w2       1 − |w|4
                       ′′                    !
               1 + Re             = Re           =            >0     ∀w ∈ D.
                        g ′ (w)        1 + w2      |1 + w2 |2
By Study’s convexity criterion [8, Theorem 2.11], g is univalent on D and maps every disk ρD
(ρ ∈ (0, 1)) onto a bounded, real-analytic, strictly convex domain. Since g(−w) = −g(w) and
g(w̄) = g(w), Ωρ is doubly symmetric. For z = x + iy with |x| < π4 ,

                                              sin2 x + sinh2 y   cosh(2y) − cos(2x)
                     | tan(x + iy)|2 =                         =                    ,
                                              cos x + sinh y
                                                 2         2     cosh(2y) + cos(2x)
                                          2
                              1−ρ
so | tan(z)| < ρ ⇐⇒ cos(2x) > 1+ρ 2 cosh(2y) = ερ cosh(2y). Setting y = 0 gives cos(2x) > ερ =
                                                                                                2
cos(2 arctan ρ), i.e., |x| < arctan ρ; setting x = 0 gives cosh(2y) < ε−1  1+ρ
                                                                       ρ = 1−ρ2 = cosh(2 artanh ρ),
i.e., |y| < Hρ .

4.1    Step 4.1: Uniform Complex Disk Lower Bound for All ρ ∈ [ 49
                                                                50
                                                                   , 1)
Fix ρ0 := 49
          50 , η := 10 , and disk radius R0 := 1000 . For any ρ ∈ [ρ0 , 1), set
                    7                          627


                                        1−ρ                                   1 − ρ0              1
                                             2                                      2
                         −4Hρ
               αρ := e          =                  ∈ (0, α0 ] ,   α0 :=                     =        .
                                        1+ρ                                   1 + ρ0            9801

                                                           9


Because ερ = sech(2Hρ ) = 2e−2Hρ /(1 + αρ ), substituting y = Hρ − δ (δ ∈ R) gives

                                          2e−2Hρ e2Hρ −2δ + e−2Hρ +2δ   e−2δ + αρ e2δ
               ερ cosh 2(Hρ − δ) =                                    =                                  (4.1)
                                      
                                                 ·                                    .
                                          1 + αρ           2               1 + αρ

For every δ > 0, e2δ > e−2δ , so the right-hand side of (4.1) is strictly increasing in αρ ≥ 0:

                       e−2δ + αρ e2δ   e−2δ + α0 e2δ
                                     ≤                         ∀δ ≥ 0, ∀ρ ∈ [ρ0 , 1).                    (4.2)
                          1 + αρ          1 + α0

Consider the shifted-nilpotent witness
                                                                      !
                                              i(Hρ − η)    2R0
                                      Aρ :=                       ,
                                                  0     i(Hρ − η)

whose numerical range is the closed disk cl D(i(Hρ − η), R0 ) with boundary x(θ) = R0 sin θ,
                                                                        

y(θ) = Hρ − δ(θ) where δ(θ) := η + R0 cos θ (θ ∈ [−π, π]). We have 2R0 = 1254       1000 < 2 (so
                                                                                           π

|x(θ)| ≤ R0 < π4 ) and 0 < η − R0 = 1000
                                     73
                                         ≤ δ(θ) ≤ η + R0 = 13271000 < Hρ0 ≈ 2.29756. By evenness
in θ and (4.2), W (Aρ ) ⊂ Ωρ holds uniformly for all ρ ∈ [ρ0 , 1) provided

                                               e−2δ(θ) + α0 e2δ(θ)
                   g(θ) := cos(2R0 sin θ) −                        >0         ∀θ ∈ [0, π].
                                                    1 + α0
Certificate 1 in verify/verify_zero_float.py verifies g(θ) > 0 on [0, π] in 90 exact rational
interval boxes.
    Computing ψΩρ (Aρ ) via Proposition 1.3(a) at the confluent point z0 = iy0 with y0 = Hρ − η,
since φρ (iy0 ) = iρ−1 tanh(y0 ) and φ′ρ (iy0 ) = ρ−1 sech2 (y0 ), we obtain

                     2R0 |φ′ρ (iy0 )|          2R0 ρ               4R0 ρ         1
       ψΩρ (Aρ ) =                    = 2                        =        ·                .
                     1 − |φρ (iy0 )|2  ρ cosh (y0 ) − sinh (y0 )
                                             2            2        1 + ρ 1 − ερ cosh(2y0 )
                                                                        2


Substituting (4.1) at δ = η gives the exact identity

                                          4R0 ρ          1 + αρ
                            ψΩρ (Aρ ) =          ·                      .
                                          1 + ρ (1 − e ) − αρ (e2η − 1)
                                               2      −2η


At ρ0 = 4950 , (1 − e
                      −2η ) − α (e2η − 1) > 0 (verified in Certificate 1). Hence for all ρ ∈ [ρ , 1),
                                0                                                                 0
                               1+αρ
αρ ∈ (0, α0 ] implies (1−e−2η )−αρ (e2η −1) > 1−e−2η , while ρ 7→ 1+ρ2 is strictly increasing on (0, 1].
                                                1                  2ρ

Therefore, for every ρ ∈ [ 49
                           50 , 1),

                                                              4R0 ρ0     1       1664
                  C(Ωρ , 2) = Ccb (Ωρ , 2) ≥ ψΩρ (Aρ ) >             ·         >      ,                  (4.3)
                                                              1 + ρ20 1 − e−2η   1000

as verified to 64-bit outward rational rounding in Certificate 1 (exact value 1.66410815 . . . ).

                                                          99
4.2    Step 4.2: Benchmark Complex Ellipse Witness at ρ = 100
At ρ = 100
       99
           (ε99/100 = 19801
                       199
                            ), consider the complex vertical ellipse witness

                                                     2339            1124              1341
                                      !
                           iy1 soff
                 Aell =             ,         y1 =        ,   y2 =        ,   soff =        .
                            0 iy2                    1000            1000              1000

Its numerical range W (Aell ) is the closed vertical ellipse centered at iyc (yc = y1 +y
                                                                                      2
                                                                                         2
                                                                                           = 17315
                                                                                             10000 ) with
                                                                                q
horizontal semi-axis ax = soff
                           2 = 10000 < 4 and vertical semi-axis ay = 2
                               6705    π                             1
                                                                                    (y1 − y2 )2 + s2off , whose

                                                     10


boundary is parametrized by x(θ) = ax sin θ, y(θ) = yc + ay cos θ (θ ∈ [−π, π]). Write gell (θ) :=
cos(2ax sin θ) − ε99/100 cosh(2(yc + ay cos θ)). Certificate 2 verifies gell (θ) > 0 on [0, π] in 201 exact
rational interval boxes, confirming W (Aell ) ⊂ Ω99/100 ; positivity is all that this containment
requires. The smallest lower endpoint accepted in this cover is 41875944366917/264 ≈ 2.27 · 10−6 ,
so the 201-box cover by itself certifies only a uniform margin above 2.27 · 10−6 . A second cover in
Certificate 2 accepts a box only when its rigorous lower endpoint exceeds 83/50000. It consists of
2755 boxes and certifies the strict interior margin gell (θ) > 83/50000 = 0.00166 for every θ ∈ [0, π].
(The sampled minimum ≈ 0.0016676 over the 2001 grid points in hp_check.py is consistent
with this margin but is not a bound.) Setting vk := ρ−1 tanh(yk ) ∈ (0, 1), we have wk = ivk ,
r = (v1 − v2 )/(1 − v1 v2 ), and t = y1s−y
                                        off
                                            2
                                              r. Certificate 2 encloses Ψ(r, t) ∈ [1.70703160, 1.70703161],
establishing ψΩ99/100 (Aell ) > 1000 .
                                 1707


4.3     Step 4.3: Uniform Real Upper Bound, Branch 1 (Real Eigenvalues)
Let A ∈ R2×2 satisfy W (A) ⊂ Ωρ (ρ ∈ (0, 1)). Its eigenvalues are either both real (Branch 1) or a
complex conjugate pair (Branch 2). In either case, Lemma 4.1 gives W (A) ⊂ {| Re z| < arctan ρ},
so − arctan(ρ) I2 ≺ Re A ≺ arctan(ρ) I2 .
   In Branch 1, let the real eigenvalues of A be λ1 ≤ λ2 in (− arctan ρ, arctan ρ). By the
symmetry A 7→ −A of Ωρ , assume λ1 + λ2 ≥ 0, and write λk = arctan        ρ − uk (k = 1, 2), so
0 < u2 ≤ u1 and u1 + u2 ≤ 2 arctan ρ. In Schur form A = 0 λ2 (soff ≥ 0), the inequality
                                                                λ1 soff

Re A ≺ (arctan ρ) I2 is equivalent to
                                                 !
                               u1     −soff /2                           √
                                                     ≻0    ⇐⇒    soff < 2 u1 u2 .
                             −soff /2   u2

Set s := u1 +u
            2
              2
                ∈ (0, arctan ρ] ⊂ (0, π4 ) and α := uu11 −u
                                                         +u2 ∈ [0, 1), so u1 = s(1 + α), u2 = s(1 − α),
                                                           2
                                √
λ2 − λ1 = 2αs, and soff < 2s 1 − α2 .
   Using cos λk = cos u√k +ρ sin
                              2
                                 uk
                                    and sin λk = ρ cos√uk −sin
                                                            2
                                                               uk
                                                                  , we compute
                            1+ρ                            1+ρ

                                          tan λ2 − tan λ1      sin(2αs)
                              w2 − w1 =                   =                 ,
                                                 ρ          ρ cos λ1 cos λ2
and for the denominator 1 − w1 w2 ,
    ρ2 cos λ1 cos λ2 (1 − w1 w2 ) = ρ2 cos λ1 cos λ2 − sin λ1 sin λ2
                                       1 h 2
                                  =             cos    cos    +    sin(u  +    ) +  2
                                                                                      sin    sin
                                                                                                    
                                            ρ       u1     u2    ρ      1   u2     ρ      u1     u2
                                    1 + ρ2
                                                                                                        i
                                              − ρ2 cos u1 cos u2 − ρ sin(u1 + u2 ) + sin u1 sin u2
                                  = ρ sin(2s) − (1 − ρ2 ) sin s(1 + α) sin s(1 − α) .
                                                                                      

Dividing numerator and denominator by 2ρs (with sinc(x) := sinx x , sinc(0) = 1) cancels
cos λ1 cos λ2 > 0 identically and yields, for α ∈ (0, 1),
                                                          √
                           α sinc(2αs)           soff       1 − α2 sinc(2αs)
                      r=               ,     t=       r<                     ,     (4.4)
                            D(s, α; ρ)           2αs          D(s, α; ρ)
where
                                                                                            1 − ρ2
      D(s, α; ρ) := sinc(2s) − cρ s(1 − α2 ) sinc s(1 + α) sinc s(1 − α) ,          cρ :=                (4.5)
                                                                           
                                                                                                   .
                                                                                              2ρ
In the confluent case α = 0 (λ1 = λ2 = arctan ρ − s), Proposition 1.3(a) gives directly r = 0 and
                   ρ−1 sec2 λ1         soff ρ                  2ρs                  1
      t = soff                 = 2                <                            =            ,
                 1 − ρ tan λ1
                      −2     2  ρ cos λ1 − sin λ1
                                     2        2     ρ sin(2s) − (1 − ρ ) sin s
                                                                      2     2    D(s, 0; ρ)

                                                      11


which
√      agrees identically with (4.4) at α = 0. Setting q := sinc(2αs)/D(s, α; ρ) and tmax :=
  1 − α2 q, we have r2 + t2max = q 2 , so Proposition 1.3(b) gives
                                                                √
                                                          q 1 + 1 − α2
                                                                       !
                       ψΩρ (A) ≤ Ψ(r, tmax ) = max 1,                     .             (4.6)
                                                          1 + 1 − α2 q 2
                                                              p

                   2
Because cρ = 1−ρ  2ρ is strictly decreasing in ρ ∈ (0, 1) and s(1−α ) sinc(s(1+α)) sinc(s(1−α)) ≥ 0
                                                                      2

on [0, 4 ] × [0, 1], we have D(s, α; ρ) ≥ D(s, α; ρ0 ) for every ρ ∈ [ρ0 , 1) whenever D(s, α; ρ0 ) > 0,
       π
                                                                                      √
whence q(s, α; ρ) ≤ q(s, α; ρ0 ) and r(s, α; ρ) ≤ α q(s, α; ρ0 ). To avoid evaluating 1 − r2 outside
its real domain on the non-physical sliver s ∈ (arctan ρ0 , π4 ] near α = 1 (where α q(s, α; ρ0 ) can
reach or exceed 1), we define the extended majorant
                                                                 √
                                                           ) 1 +   1 − α2
                                                                          
                                                q(s, α; ρ0
                           Ψ1 (s, α; ρ0 ) :=
                           b                    q                             .
                                             1 + max 0, 1 − α2 q(s, α; ρ0 )2

For every physical point (s, α) ∈ (0, arctan p ρ] × [0, 1) with ρ ∈p   [ρ0 , 1), we have 0 ≤ r(s, α; ρ) < 1
and r(s, α; ρ) ≤ α q(s, α; ρ0 ), so 1 + 1 − r(s, α; ρ)2 ≥ 1 + max(0, 1 − α2 q(s, α; ρ0 )2 ) holds
rigorously without exception (even when α q(s, α; ρ0 ) ≥ 1, where the denominator bound simply
reduces to 1). Therefore ψΩρ (A) ≤ max 1, Ψ         b 1 (s, α; ρ0 ) uniformly for all ρ ∈ [ρ0 , 1) and all
physical (s, α), so certifying Ψ
                               b 1 (·, ·; ρ0 ) < M on the ρ-independent box [0, π ] × [0, 1] establishes
                                                                                     4
ψΩρ (A) < M uniformly for all ρ ∈ [ρ0 , 1).
    Certificates 3a and 3b in verify/verify_zero_float.py cover [0, π4 ] × [0, 1] by finitely
many accepted boxes whose upper bounds are each strictly below the target threshold (so the
supremum over the compact box satisfies sup ≤ maxbox hi(box) < M , giving strict inequalities):

  • For ρ0 = 49
              50 (cρ0 = 4900 ): Ψ1 < 1000 (386 boxes, outward-rounded accepted box max
                           99     b        1604

    ≤ 1.60398244), valid for all ρ ∈ [ 49
                                       50 , 1).

  • For ρ1 = 100
              99
                 (cρ1 = 19800
                           199
                               ): Ψb 1 < 1588 (342 boxes, outward-rounded accepted box max
                                           1000
    ≤ 1.58798486), valid for all ρ ∈ [ 100
                                       99
                                           , 1).

4.4    Step 4.4: Uniform Real Upper Bound, Branch 2 (Conjugate Eigenvalues)
In Branch 2, let A ∈ R2×2 with W (A) ⊂ Ωρ have complex conjugate eigenvalues λ1,2 = x ± iy
(y > 0). By A 7→ −A symmetry, assume x ≥ 0, and write x = arctan ρ−u with u ∈ (0, arctan ρ] ⊂
(0, π4 ) and y = σu with σ > 0. From Re A ≺ (arctan ρ) I2 , the Schur parameter satisfies soff < 2u.
Subcase 2A: Tail σ ≥ 52 (analytic, all ρ ∈ (0, 1)). Since |λ2 − λ1 | = 2y = 2σu and r < 1, we have
                                                                          √
t = s2y
     off      2u
         r < 2σu = σ1 ≤ 25 . By Proposition 1.3(b), since r < 1 and 1 + 1 − r2 > 1,
                                                                     √
                                                  2    4         2 + 29                  1478
                                                        r
                                      p
 ψΩρ (A) = Ψ(r, t) ≤ max 1, t +           t2 + 1 < +       +1=            < 1.47703297 <      ,
                                                  5    25           5                    1000
                                                                                           (4.7)
where the final step is the exact integer inequality (5 · 1478 − 2000)2 = 29052100 > 29000000 =
29 · 10002 (verified in Lean 4.36.0 as branch2_tail_bound).
Subcase 2B: Compact wedge (u, σ) ∈ (0, arctan ρ] × (0, 52 ]. Here w1 = ρ−1 tan(x + iy) and
w2 = w̄1 , so |w2 − w1 | = 2| Im w1 | and 1 − w̄1 w2 = 1 − w̄12 . Using the exact polynomial identity
|1 − w2 |2 = (1 − |w|2 )2 + 4(Im w)2 (verified in Lean 4.36.0 as complex_modulus_identity), set
     1−|w1 |2
p := 2| Im w1 | > 0. Then |1 − w̄1 | = 2| Im w1 | 1 + p , giving
                                                 p
                                 2                     2


                 1               p                  p              soff   1     1
            r=p       ,              1 − r2 = p          ,    t=        r< r= p       .
               1 + p2                             1 + p2           2y     σ  σ 1 + p2


                                                     12


Substituting t < r/σ into Proposition 1.3(b) and introducing the singularity-free rescaled
                       1−|w1 |2
parameter p̃ := σp = σ 2| Im w1 | > 0 gives
                                                               √
                                                            1 + 1 + σ2
                                                                          !
                                         r
                                             
                          ψΩρ (A) ≤ Ψ r,          = max 1,                  .                            (4.8)
                                                           p̃ + p̃2 + σ 2
                                                               p
                                         σ

                                                                     sinh(2y)
We now express p̃ in terms of (u, σ; ρ). Since Im tan(x + iy) = cos(2x)+cosh(2y) and 1 − | tan(x +
            2 cos(2x)
iy)|2 = cos(2x)+cosh(2y) , we have

                                 ρ2 (cos(2x) + cosh(2y)) − (cosh(2y) − cos(2x))
                    1 − |w1 |2 =
                                              ρ2 (cos(2x) + cosh(2y))
                                 (1 + ρ2 ) cos(2x) − (1 − ρ2 ) cosh(2y)
                               =                                        ,
                                        ρ2 (cos(2x) + cosh(2y))
                        2 sinh(2y)
while 2| Im w1 | = ρ(cos(2x)+cosh(2y)) . Canceling the common denominator and substituting
x = arctan ρ − u via (1 + ρ ) cos(2x) = (1 − ρ2 ) cos(2u) + 2ρ sin(2u) (verified in Lean 4.36.0 as
                             2

domain_angle_shift_identity) gives

        (1 + ρ2 ) cos(2x) − (1 − ρ2 ) cosh(2y) = 2ρ sin(2u) − (1 − ρ2 ) cosh(2y) − cos(2u)
                                                                                                    

                                                  = 2ρ sin(2u) − 2(1 − ρ2 ) sinh2 y + sin2 u .
                                                                                                


Dividing numerator and denominator by 4ρuσ (using y = σu, sinc(x) = sinx x , and sinhc(x) =
   x ) gives the singularity-free expression
sinh x


                           sinc(2u) − cρ u σ 2 sinhc(σu)2 + sinc(u)2                 1 − ρ2
                                                                       
             p̃(u, σ; ρ) =                                           ,        cρ =          ,            (4.9)
                                          sinhc(2σu)                                   2ρ

and                                                   √
                                                   1 + 1 + σ2
                                                                          !
                        ψΩρ (A) ≤ max 1,                                    .                           (4.10)
                                         p̃(u, σ; ρ) + p̃(u, σ; ρ)2 + σ 2
                                                      p

Because cρ decreases with ρ, p̃(u, σ; ρ) ≥ p̃(u, σ; ρ0 ) for every ρ ∈ [ρ0 , 1), so the right-hand side of
(4.10) decreases with ρ. Evaluating on the ρ-independent compact rectangle (u, σ) ∈ [0, π4 ] × [0, 52 ]
at ρ0 gives a valid upper bound uniformly for all ρ ∈ [ρ0 , 1).
    Certificates 4a and 4b in verify/verify_zero_float.py cover [0, π4 ] × [0, 52 ] by finitely
many accepted boxes (again yielding strict suprema sup ≤ maxbox hi(box) < M ):

  • For ρ0 = 49
             50 : p̃ > 0.047901 > 0 everywhere and Ψ < 1000 (1284 boxes, outward-rounded
                                                             1621

    accepted box max ≤ 1.62099528), valid for all ρ ∈ [ 50 , 1).
                                                        49


  • For ρ1 = 100
              99
                 : p̃ > 0.073356 > 0 everywhere and Ψ < 1000  1605
                                                                   (898 boxes, outward-rounded
    accepted box max ≤ 1.60499313), valid for all ρ ∈ [ 100 , 1).
                                                        99


Combining Branches 1 and 2 with Steps 4.1 and 4.2 (and Proposition 1.3(c)) completes the
proof of Theorem 1.4, since 1478 < 1604 < 1621 < 1664 and 1478 < 1588 < 1605 < 1707.

4.5    Step 4.5: Proof of Corollary 1.5
Proof of Corollary 1.5. Let ρ ∈ [ 49
                                  50 , 1) and let A ∈ C
                                                        2×2 satisfy W (A) ⊂ Ω and ψ (A) ≥ 1621 .
                                                                             ρ     Ωρ     1000
(This set is non-empty since ψΩρ (Aρ ) > 1000 by Theorem 1.4.)
                                            1664

   For (i), if A were unitarily similar to a real matrix or satisfied W (A) = W (A), then by
Lemma 3.1, ψΩρ (A) ≤ CR (Ωρ , 2) < 1621
                                      1000 , a contradiction.


                                                    13


For (ii), suppose −W (A) = W (A). Since the foci of W (A) are symmetric about the origin,
the eigenvalues of A satisfy λ2 = −λ1 . Because φΩρ (z) = ρ−1 tan(z) = ρ−1 φS0 (z) is odd, the
mapped eigenvalues satisfy w2 = −w1 in both Ωρ and S0 ⊃ Ωρ . Whenever w2 = −w1 in D, we
have |w2 − w1 | = 2|w1 | and 1 − w̄1 w2 = 1 + |w1 |2 , so

                       2|w1 |           p              1 − |w1 |2         r
                r=              ,           1 − r2 =              ,      √       = |w1 |.
                     1 + |w1 |2                        1 + |w1 |2     1 + 1 − r2

Writing µ = soff /(2|λ1 |) (when λ1 =  ̸ 0) or taking the confluent limit λ1 = 0 (where soff |φ′Ωρ (0)| =
ρ−1 soff = ρ−1 soff |φ′S0 (0)|), Proposition 1.3(a) gives

                                      | tan λ1 |             1
                                                   q                 
                     ψΩρ (A) = max 1,            µ + 1 + µ2 ≤ ψS0 (A).
                                                           
                                          ρ                  ρ

Using Theorem 1.6(a) (proved completely independently in Section 5, giving C(S0 , 2) < 158765930
                                                                                          108
                                                                                                 ),
we obtain for every ρ ∈ [ 50 , 1),
                          49


                                        1             50 158765930   1621
                          ψΩρ (A) ≤       C(S0 , 2) <    ·         <      ,
                                        ρ             49    108      1000

a contradiction. (The integer inequality 50 · 158765930 < 49 · 1621 · 105 is verified in Lean 4.36.0;
see Section 7.) Finally, suppose W (A) ⊂ cl(Ωρ ) satisfies lim supδ→0+ ψΩρ ((1 − δ)A) ≥ 1621    1000 .
Because A 7→ (1 − δ)A preserves both W (A) = W (A) and −W (A) = W (A) while mapping
W ((1 − δ)A) into Ωρ , either symmetry would force

                                                                              1621
                   ψΩρ (1 − δ)A ≤ max CR (Ωρ , 2), ρ−1 C(S0 , 2) <
                                                                         
                                                                                   − ϵ0
                                                                              1000
for a fixed ϵ0 > 0 independent of δ, contradicting the lim sup hypothesis.


5     Exact Strip Constant, Asymptotic Limit, and Computer-Free
      Rectangle Separation: Proof of Theorem 1.6
5.1    Part (a): Self-Contained Proof of C(S0 , 2) = CR (S0 , 2) = F0 (y∗ )
Consider the vertical strip S0 = {z ∈ C : | Re z| < π4 } with Riemann map φS0 (z) = tan(z) onto
D.
Step 1: Elementary compact maximum-principle reduction to zero trace. The reduction of
C(S0 , d) to boundary real-part eigenvalues follows the strategy of Crouzeix [6, Section 10]; our
new contributions in Part (a) are the self-contained d = 2 justification below, the analytic proof
of global b = 0 optimality in Step 2, and the 10-digit rational enclosure in Step 3.
     Let A ∈ C2×2 satisfy W (A) ⊂ S0 and let f ∈ H ∞ (S0 ) satisfy ∥f ∥H ∞ (S0 ) ≤ 1 and ∥f (A)∥ > 1
(if ∥f (A)∥ ≤ 1, the bound ∥f (A)∥ ≤ F0 (y∗ ) is trivial). Writing A = C + iB with C = C ∗
and B = B ∗ , after unitary similarity we have C = diag(c1 , c2 ) with c1 , c2 ∈ (− π4 , π4 ). Set
ε := 12 min π4 − |c1 |, π4 − |c2 | > 0. For k = 1, consider the perturbation M1 (z) := A + zE11 on
the closed vertical strip                n                           o
                                  Σ1,ε := z ∈ C : c1 + Re z ≤ π4 − ε

(which contains z = 0). For every z in the slightly wider open strip {z ∈ C : |c1 + Re z| < π4 − 2ε }
containing Σ1,ε , Re M1 (z) = diag(c1 + Re z, c2 ) has both eigenvalues in (− π4 + 2ε , π4 − 2ε ), so
W (M1 (z)) ⊂ S0 and hence z 7→ f (M1 (z)) is holomorphic on an open neighborhood of Σ1,ε by
the Riesz-Dunford functional calculus. Because the minor axis length soff (z) of the elliptical
disk W (M1 (z)) ⊂ S0 cannot exceed the horizontal width π2 of S0 , we have soff (z) ≤ π2 for all

                                                        14


z ∈ Σ1,ε . Moreover, as | Im z| → ∞ inside Σ1,ε , tr M1 (z) = tr A + z grows linearly while the (2, 2)
entry remains fixed, so the eigenvalue separation |z2 (z) − z1 (z)| grows linearly with | Im z| (by
Gershgorin’s disk theorem, one eigenvalue stays near c2 + ib22 and the other near c1 + ib11 + z).
Hence µ(z) = soff (z)/|z2 (z) − z1 (z)| → 0 uniformly as | Im z| → ∞ in Σ1,ε , and Proposition 1.3(a)
gives
                      lim sup       ∥f (M1 (z))∥ ≤    lim sup     ψS0 M1 (z) ≤ 1.
                                                                              
                    | Im z|→∞, z∈Σ1,ε                            | Im z|→∞, z∈Σ1,ε

Choose R > 0 large enough that ∥f (M1 (z))∥ < ∥f (A)∥ whenever z ∈ Σ1,ε and | Im z| = R.
Because z 7→ ∥f (M1 (z))∥ = sup∥u∥=∥v∥=1 |⟨f (M1 (z))u, v⟩| is continuous and subharmonic on
Σ1,ε , the maximum principle on the compact rectangle Σ1,ε ∩ {| Im z| ≤ R} produces a point
z1∗ ∈ ∂Σ1,ε (hence c1 + Re z1∗ = ±( π4 − ε)) such that A(1) := M1 (z1∗ ) satisfies W (A(1) ) ⊂ S0 and
∥f (A(1) )∥ ≥ ∥f (A)∥ > 1.
    Applying the identical argument to M2 (z) := A(1) + zE22 on Σ2,ε := {z ∈ C : |c2 + Re            z| ≤
π
          produces  (2) = C (2) + iB (2) with W (A(2) ) ⊂ S , C (2) = diag ±( π − ε), ±( π − ε) , and
                                                                                                   
4  −  ε}           A                                        0                   4          4
∥f (A(2) )∥ ≥ ∥f (A)∥ > 1. If the two diagonal entries of C (2) had the same sign, then C (2) would
be a real scalar multiple of I2 , making A(2) normal and forcing ∥f (A(2) )∥ ≤ ∥f ∥H ∞ (S0 ) ≤ 1, a
contradiction. Thus the two entries have opposite signs, so tr C (2) = 0. Translating vertically by
        (2)
−i tr B2 I2 (vertical translations induce Möbius automorphisms tan(z + ic) = 1−i        tanh c tan z of D
                                                                                     tan z+i tanh c

and preserve ψS0 ) yields an interior matrix Ae ∈ C     2×2 with W (A)e ⊂ S0 , tr Ae = 0, Re A  e having
eigenvalues ±( 4 − ε), and ∥f (A)∥ ≤ ∥f (A )∥ ≤ ψS0 (A).
                 π                            (2)           e
    Writing the eigenvalues of Ae as z1 = − 2b +iy, z2 = 2b −iy with b ∈ [0, π2 −2ε] ⊂ [0, c0 ) (c0 := π2 )
and y ≥ 0 (by conjugation and sign symmetry), the Hermitian-part eigenvalues ±( π4 − ε) give the
                                                         q
                                                                                                    sin(z2 −z1 )
Schur parameter soff =         (c0 − 2ε)2 − b2 <             c20 − b2 . Using tan(z2 )−tan(z1 ) = cos(z              and
                           p
                                                                                                        1 ) cos(z2 )
                            cos(z̄1 +z2 )
1 − tan(z1 ) tan(z2 ) = cos(z̄ 1 ) cos(z2 )
                                            with z2 − z1 = b − 2iy and z̄1 + z2 = −2iy, the denominators
| cos z1 cos z2 | cancel identically and give
                                              q
                    | sin(b − 2iy)|               sinh2 (2y) + sin2 b              p                      cos b
                 r=                 =                                       ,            1 − r2 =                ,
                        cosh(2y)                     cosh(2y)                                           cosh(2y)
                                                                  q
                                           soff        c20 − b2
                                      µ= p 2       <            =: µmax .
                                          b + 4y 2    b2 + 4y 2
                                                     p


                       c2 +4y 2
Noting 1 + µ2max = b20 +4y2 , Proposition 1.3(a)-(b) gives ∥f (A)∥ ≤ ψS0 (A)
                                                                          e ≤ ΨS (b, y), where
                                                                                0

                                  q                              q                 q
                                      sinh2 (2y) + sin2 b             c20 − b2 +       c20 + 4y 2                     π
               ΨS0 (b, y) :=                                 ·                                      ,        c0 =       ,            (5.1)
                                  cosh(2y) + cos b                          b2 + 4y 2                                 2
                                                                           p


extended continuously to the confluent point (0, 0) by ΨS0 (0, 0) := π2 . Atb = 0, the eigenvalues
                                                                                          
                                                                                                              0   β+π/4
are ±iy, realized (up to ε → 0+ contraction) by the real matrix AR =                                        π/4−β   0
                                                                                                                                   ∈ R2×2
with β =       y 2 + (π/4)2 (whose real part has eigenvalues ± π4 ), and (5.1) reduces to
           p

                                              s                                                    s                      
                 sinh(2y)                           2                                                                     2
                              π                      π                          π                                    π
                                                                                                                 
ΨS0 (0, y) =                  +                             + 4y 2  = tanh(y) +                          1+                  = F0 (y).
             2y(cosh(2y) + 1) 2                      2                          4y                                   4y


Step 2: Analytic proof of global optimality of b = 0. We prove that ∂b ∂
                                                                         ln ΨS0 (b, y) < 0 for every
b ∈ (0, c0 ) and every y > 0, whence ΨS0 (b, y) ≤ ΨS0 (0, y) = F0 (y) globally (and by continuity
also at y = 0, where ΨS0 (0, 0+ ) = π2 < F0 (y∗ )). Setting τ := 2y > 0, direct differentiation of


                                                                 15


ln ΨS0 (b, y) gives

                   ∂                           sin b cos b     sin b                                        b
                                                                                            
                      ln ΨS0 (b, y) =                        +                                    −
                   ∂b                       sinh τ + sin b cosh τ + cos b
                                                 2         2                                          b2 + τ 2
                                                             b
                                        −q               q                   q               .
                                              c20 − b2        c20 − b2 +         c20 + τ 2

Using sinh2 τ + sin2 b = cosh2 τ − cos2 b = (cosh τ + cos b)(cosh τ − cos b), the first parenthetical
term simplifies identically:

          sin b cos b          sin b         sin b cos b + (cosh τ − cos b)     sin b cosh τ
                                                                                                  
                        +                  =                                =                  .
       sinh τ + sin b
            2         2   cosh τ +   cos b           sinh τ + sin b
                                                         2        2           sinh2 τ + sin2 b
Thus it suffices to prove, for all b ∈ (0, c0 ) and all τ > 0,

                    sin b cosh τ      b                 b
    L(b, τ ) :=                   − 2     <q                             =: R(b, τ ).                                      (5.2)
                  sinh τ + sin b b + τ
                      2         2       2
                                                    q         q
                                             c2 − b2 c2 − b2 + c2 + τ 2
                                                          0              0                    0

                                                    2                                                           2
                      10 . At τ0 = 10 , cosh τ0 = cosh τ0 − sech τ0 > 13.47 > 4 + τ0 = c0 + τ0
                                     33 sinh τ0                                 π
    Subcase A: τ ≥ 33                                                                   2      2    2

(checked explicitly by exact rational arithmetic in Certificate 5a, and verifiable by hand from
e3.3 > 27.1, which yields cosh τ0 − sech τ0 > 27.1+1/27.1
                                                   2
                                                             2
                                                          − 27.1 > 13.476). Moreover, for all τ ≥ 33
                                                                                                  10 ,
                   τ3
since sinh τ > τ + 6 > 2τ (as τ > 6), we have
                                  2


                       d
                         cosh τ − sech τ − τ 2 = sinh τ (1 + sech2 τ ) − 2τ > 0,
                                              
                      dτ
       2
so sinh
   cosh τ > c0 + τ > b + τ for every τ ≥ 10 . Since sin b < b and sinh τ + sin b > sinh τ , we
        τ    2     2       2    2                33                              2       2          2

obtain L(b, τ ) < sinh2 τ − b2 +τ 2 < 0 < R(b, τ ).
                  b cosh τ      b

    Subcase B: τ ∈ (0, 3310 ]. Notice that for z = b + iτ , sinh2 τ +sin2 b = Re sin z and b2 +τ 2 = Re z .
                                                              sin b cosh τ         1          b         1
                                                                                                         

Evaluating the classical Mittag-Leffler partial-fraction expansion
                                             ∞
                                      1   1              2z
                                         − =   (−1)n−1 2 2
                                             X
                                    sin z z n=1       n π − z2

at z = b + iτ and taking real parts yields
                         ∞
                                                                                  2b n2 π 2 − b2 − τ 2
                                                                                                                
            L(b, τ ) =       (−1)     un (b, τ ),        un (b, τ ) :=
                         X
                                n−1
                                                                                                       2               .
                         n=1                                                 n2 π 2 − b2 + τ 2              + 4b2 τ 2
                                                                                                                               2
For every n ≥ 2 and (b, τ ) ∈ (0, c0 ) × (0, 33
                                             10 ], set X := n π − b + τ . Since n ≥ 2 and b < 4 ,
                                                              2 2     2      2               2   π
                                                                           2
we have X > 4 π + τ 2 > 37 + τ 2 > 2τ 2 , so un (b, τ ) = 2b X 2 +4b2 τ 2 > 0. Differentiating with
              15 2                                                  X−2τ

respect to X gives
                                  X − 2τ 2           −X(X − 4τ 2 ) + 4b2 τ 2
                                              !
                           d
                                                  =                            .
                          dX X 2 + 4b2 τ 2               (X 2 + 4b2 τ 2 )2
Since X > 154 π +τ , and the quadratic q(w) := ( 4 π +w)( 4 π −3w)−π w is strictly decreasing
               2    2                            15 2     15 2         2

for w = τ 2 ≥ 0 (its derivative is −2 · 15
                                        4 π − 6w − π < 0), we obtain at w = τ ≤ τ0 = 100 :
                                           2        2                        2    2   1089


    X(X − 4τ 2 ) − 4b2 τ 2 > q(τ02 ) > (37 + 10.89)(37 − 32.67) − 9.87 · 10.89 > 207 − 108 > 0

(also checked in Certificate 5a). Hence u2 (b, τ ) > u3 (b, τ ) > · · · > 0, so by the alternating series
criterion ∞ n=2 (−1)
                    n−1 u (b, τ ) < 0, which proves L(b, τ ) < u (b, τ ).
          P
                          n                                         1


                                                         16


Finally, we verify u1 (b, τ ) ≤ R(b, τ ) using π 2 = 4c20 . If 4c20 − b2 − τ 2 ≤ 0, then u1 (b, τ ) ≤ 0 <
R(b, τ ) trivially. Otherwise, set K := 4c20 − b2 > τ 2 > 0. By AM-GM,
                                q
                                                                           (c20 − b2 ) + (c20 + τ 2 )
                (c20 − b2 ) +       (c20 − b2 )(c20 + τ 2 ) ≤ (c20 − b2 ) +
                                                                                       2
                                                               4c20 − 3b2 + τ 2    K − 2b2 + τ 2
                                                             =                  =                   .
                                                                      2                   2
Consequently, R(b, τ ) ≥ K−2b2b2 +τ 2 . By the exact polynomial identity (verified in Lean 4.36.0 as
strip_amgm_comparison)

         (K + τ 2 )2 + 4b2 τ 2 − (K − τ 2 )(K − 2b2 + τ 2 ) = 2 b2 K + Kτ 2 + τ 4 + b2 τ 2 > 0,
                                                                                                       


                       2b(K−τ )     2
we have u1 (b, τ ) = (K+τ 2 )2 +4b2 τ 2 < K−2b2 +τ 2 ≤ R(b, τ ). This establishes (5.2) for all b ∈ (0, c0 )
                                             2b

and y > 0, proving C(S0 , 2) = CR (S0 , 2) = supy>0 F0 (y) completely from first principles.
Step 3: Uniqueness and 10-digit enclosure of the maximizer y∗ . Set c := π4 and u := c/y.
                                               √
Differentiating ln F0 (y) = ln tanh(y) + ln(u + 1 + u2 ) gives
                                                                                    s                      
      F0′ (y)       2                          1
                                                                                          2
                            c                                                             y
              =         − p 2     =                         1+                                 − sinhc(2y) .
      F0 (y)    sinh(2y) y y + c    y sinhc(2y) 1 + (y/c)2
                                               p
                                2                                                          c

Hence sign(F0′ (y)) = − sign(Q(y)), where
                                                                                    ∞
                                                                          4 16 2 X
                                                       2
                                                         y
                                                                               
                   Q(y) := sinhc(2y)2 − 1 −                       =        − 2 y +     ak y 2k .
                                                         c                3 π      k=2

                                 (2y)       2j
Because sinhc(2y) = ∞       j=0 (2j+1)! has strictly positive Maclaurin coefficients, every ak (k ≥ 2) is
                       P

strictly positive, whereas 43 − π162 < 0 (since π 2 < 12). Therefore Q(y)/y 2 is strictly increasing
on (0, ∞) from 43 − π162 < 0 to +∞, so Q has a unique positive root y∗ > 0, and F0 is strictly
increasing on (0, y∗ ] and strictly decreasing on [y∗ , ∞).
    Certificate 5b in verify/verify_zero_float.py verifies Q(yL ) < 0 at yL = 6035325698      1010
                                                                                                     and
Q(yR ) > 0 at yR = 6035325699
                            1010
                                    , proving y ∗ ∈ (y  ,
                                                       L Ry ). Evaluating F 0 at y R and  over the single
interval [yL , yR ] certifies
                                                        1587659298 158765930
                                                                                              
                   C(S0 , 2) = CR (S0 , 2) = F0 (y∗ ) ∈           ,          ,
                                                            109       108
completing the proof of Part (a).

5.2     Part (b): Asymptotic Limit on Ωρ as ρ → 1−
Proof of Theorem 1.6(b). As ρ → 1− , Ωρ ↑ S0 . For any fixed A ∈ R2×2 with W (A) ⊂ S0 ,
W (A) ⊂ Ωρ for all ρ sufficiently close to 1, and domain inclusion Ωρ ⊂ S0 gives ψΩρ (A) ≥ ψS0 (A);
hence lim inf ρ→1− CR (Ωρ , 2) ≥ CR (S0 , 2) = C(S0 , 2).
   For the reverse inequality lim supρ→1− CR (Ωρ , 2) ≤ C(S0 , 2), consider any A ∈ R2×2 with
W (A) ⊂ Ωρ (ρ ∈ [ 49
                   50 , 1)):

(1) Branch 1 (real eigenvalues): We split α ∈ [0, 1) at α1 := 19
                                                              20 . If α ∈ [ 20 , 1), then since r < 1,
                                                                            19
                            √                    √                             q           √
                                        2
      we have t = 2αs
                   soff
                        r < 1−α
                             α    ≤ 1939 < 13 , so Ψ(r, t) < 13 + 1 + 19 = 1+3 10 < 1.388 < C(S0 , 2)
      uniformly for all ρ ∈ (0, 1). On the compact box B1 := [0, π4 ] × [0, 19
                                                                             20 ], at c1 = 0 we have
                                                   sin(2αs)
      D(s, α; 1) = sinc(2s) ≥ π and r(s, α; 1) = sin(2s) ≤ sin( 40 ) < 0.997 < 1. Because cρ → 0+
                               2                                  19π

      as ρ → 1− , D(s, α; ρ) is bounded uniformly below on B1 and r(s, α; ρ) ≤ 0.999 on B1 for

                                                             17


all ρ close to 1; hence Ψ r(s,α; ρ), tmax (s, α; ρ) converges uniformly on B1 to its c = 0
                                                                  

      limit Ψ r(s, α; 1), tmax (s, α; 1) . Moreover, every interior point (s, α) ∈ (0, π4 ) × [0, 1920 ] at
      c = 0 corresponds to a real matrix in S0 : setting u1 = s(1 + α), u2 = s(1 − α), and λk =
       4 − uk ∈ (− 4 , 4 ), the condition u1 + u2 = 2s < 2 is equivalent to ( 2 − u1 )( 2 − u2 )> u1 u2    ,
      π               π π                                       π                   π       π
                                                                            √                              
      i.e., ( 4 + λ1 )( 4 + λ2 ) > ( 4 − λ1 )( 4 − λ2 ), so for any soff < 2 u1 u2 the real matrix 0 λ2
              π         π            π         π                                                   λ1 soff

      satisfies − π4 I2 ≺ Re A ≺ π4 I2 , i.e., W (A) ⊂ S0 . By continuity on B1 , the c = 0 limit is
      bounded by CR (S0 , 2) = C(S0 , 2).
(2) Branch 2 (conjugate eigenvalues): For σ ≥ 25 , (4.7) gives ψΩρ (A) < 1478  1000 < C(S0 , 2) for
    all ρ ∈ (0, 1). On the compact box B2 := [0, 4 ] × [0, 2 ], Certificate 4a already certifies
                                                      π         5

                           50 ) > 0.0479 > 0 uniformly on B2 , so (4.10) converges uniformly on
    p̃(u, σ; ρ) ≥ p̃(u, σ; 49
    B2 as cρ → 0+ to its c = 0 limit. Every interior point (u, σ) ∈ (0, π4 ) × (0, 52 ] at c = 0
    corresponds to a real matrix in S0 : setting x = π4 − u ∈ (0, π4 ) and y = σu > 0, we have
     4 + x > 4 − x = u, so for any soff < 2u the real matrix of Lemma 3.1 with eigenvalues
    π           π

    x ± iy and Schur parameter soff satisfies | Re A| ≺ π4 I2 , i.e., W (A) ⊂ S0 . By continuity on
    B2 , the c = 0 limit is bounded by CR (S0 , 2) = C(S0 , 2).
Hence lim supρ→1− CR (Ωρ , 2) ≤ C(S0 , 2), proving limρ→1− CR (Ωρ , 2) = C(S0 , 2).
    On the complex side, letting ρ → 1− (αρ → 0+ ) in the exact formula of Step 4.1 for Aρ
(η = 10
     7
        , R0 = 1000
               627
                    ) gives
                                              2R0          1254                                1664
  lim inf C(Ωρ , 2) ≥ lim ψΩρ (Aρ ) =               =                   = 1.6644477656 · · · >      ,
  ρ→1−                  ρ→1−                 1−e−2η   1000(1 − e −7/5 )                        1000
establishing (1.12).

5.3     Part (c): Computer-Free Vertical-Rectangle Separation
Proof of Theorem 1.6(c). Step 1: Elementary lower bound (1.13) for all L > 0. Fix L > 0 and
note that RL = (−1, 1) × (−L − 1, L + 1) lies inside the half-strip HL := (−1, 1) × (−∞, L + 1).
Define hL (z) := − sin π2 (z − i(L + 1)) and

                          hL (z) − i sinh(π/2)   sin π2 (z − i(L + 1)) + i sinh(π/2)
                                                                                 
                fL (z) :=                      =                                     .
                          hL (z) + i sinh(π/2)   sin π2 (z − i(L + 1)) − i sinh(π/2)
                                                                      

                                                                                                         πδ
For any z = x + iy ∈ HL , writing δy := L + 1 − y > 0 gives Im hL (z) = cos( πx
                                                                              2 ) sinh( 2 ) > 0.
                                                                                         y


Because hL (HL ) lies in the open upper half-plane and sinh(π/2) > 0, we have |fL (z)| < 1 on
RL ⊂ HL , so ∥fL ∥H ∞ (RL ) ≤ 1.
   At z0 = iL (x = 0, δy = 1), hL (iL) = i sinh(π/2) and h′L (iL) = − π2 cosh(π/2), whence
                                   h′ (iL)
fL (iL) = 0 and fL′ (iL) = 2i sinh(π/2)
                                L
                                        = 4 tanh(π/2)
                                               iπ
                                                      . For every δ ∈ (0, 1), the shifted-nilpotent
                              
matrix AL,δ := iL        2(1−δ)
                                  has W (AL,δ ) = cl D(iL, 1 − δ) ⊂ RL and ∥fL (AL,δ )∥ = (1 −
                                                                            
                       0   iL
δ) 2 tanh(π/2) . Letting δ → 0 and applying Proposition 1.3(c) proves (1.13).
        π                       +


Step 2: Quantitative real upper bound and exact limit (1.14) via intrinsic hyperbolic balls. By
scale invariance of CR (·, 2), replace RL by the rescaled rectangle

                  e L := π RL =         π π                                             π
                                                
                  R                    − ,           × (−YL , YL ) ⊂ S0 ,       YL :=     (L + 1).
                          4             4 4                                             4
For any fixed A ∈ R2×2 with W (A) ⊂ S0 , we have W (A) ⊂ R
                                                         e L for large L and ψ (A) ≥ ψS (A)
                                                                              R        0
                                                                              e                      L
by Re L ⊂ S0 , giving lim inf L→∞ CR (R e L , 2) ≥ CR (S0 , 2) = C(S0 , 2).
    For the reverse bound, assume YL > 25 (which holds for every L ≥ 3) and let A ∈ R2×2
satisfy W (A) ⊂ R  e L ⊂ S0 . Then soff ≤ π . If A has conjugate eigenvalues x ± iy with y ≥ 5 , then
                                            2                                                 2
µ = soff /(2y) ≤ 10π
                     , so (1.7) gives ψRe (A) ≤ 10 π
                                                     + 1 + (π/10)2 < 1364                 2).
                                                        p
                                                                            1000 < C(S0 ,
                                             L


                                                           18


Suppose now that both eigenvalues z1 , z2 of A lie in the central band K0 := {z ∈ S0 : | Im z| ≤
2 }. Using the conformal map φS0 (z) = tan(z) from S0 onto D, the hyperbolic metric density of
5

S0 in the convention of Proposition 1.3(a) is

                                        | sec2 (x + iy)|       1
               λS0 (x + iy) =                             =         ≥1              ∀x + iy ∈ S0 .
                                      1 − | tan(x + iy)|2   cos(2x)
Consequently,    every  piecewise-linear path γ in S0 from z0 ∈ K0 to w ∈ S0 has hyperbolic length
       (ζ)                  ≥ | Im w − Im z0 |, so dS0 (z0 , w) ≥ | Im w − Im z0 |. Thus every point
R                   R
   λ
  γ S0      |dζ| ≥   γ |dζ|
w in the open intrinsic hyperbolic ball BL (z0 ) of radius YL − 52 centered at z0 in S0 satisfies
| Im w| ≤ | Im z0 | + dS0 (z0 , w) < YL , so BL (z0 ) ⊂ R
                                                        eL.
    Set TL := tanh(YL − 2 ) ∈ (0, 1). A conformal map φz0 : S0 → D with φz0 (z0 ) = 0 maps
                                5

BL (z0 ) onto the Euclidean disk TL D, so TL−1 φz0 maps BL (z0 ) conformally onto D, giving
λBL (z0 ) (z0 ) = TL−1 λS0 (z0 ). By domain monotonicity of the Poincaré metric (Schwarz-Pick
lemma) applied to BL (z0 ) ⊂ R     e L ⊂ S0 ,

                          λS0 (z0 ) ≤ λRe (z0 ) ≤ TL−1 λS0 (z0 )             ∀z0 ∈ K0 .
                                              L


For any z1 , z2 ∈ K0 and any piecewise-linear path γ(t) = x(t) + iy(t) in S0 from z1 to z2 , its
vertical clipping γ̃(t) := x(t) + i max(− 25 , min( 52 , y(t))) is a piecewise-linear path in K0 ⊂ R
                                                                                                   eL
joining z1 to z2 with Re γ̃(t) = Re γ(t) (hence λS0 (γ̃(t)) = λS0 (γ(t))) and |γ̃ (t)| ≤ |γ (t)| on
                                                                                       ′       ′

every segment. Therefore
                                Z                           Z                           Z
             dRe (z1 , z2 ) ≤         λRe (ζ) |dζ| ≤ TL−1         λS0 (ζ) |dζ| ≤ TL−1       λS0 (ζ) |dζ|.
                L                γ̃     L                    γ̃                         γ

Taking the infimum over all piecewise-linear paths γ in S0 from z1 to z2 yields dRe (z1 , z2 ) ≤
                                                                                                                L
TL−1 dS0 (z1 , z2 ). By concavity of tanh on [0, ∞) with tanh(0) = 0, tanh(TL−1 u) ≤ TL−1 tanh(u) for
all u ≥ 0, so Proposition 1.3(a) gives ψRe (A) ≤ TL−1 ψS0 (A) ≤ TL−1 C(S0 , 2) in both the distinct
                                              L
and confluent eigenvalue cases. Combining with the tail y ≥ 52 yields the explicit quantitative
bound
                                                   s                                   
                        e L , 2) ≤ max π +               π2    C(S0 , 2)                               5
      CR (RL , 2) = CR (R                              1+    ,                                      ∀YL > .         (5.3)
                                       10                 100 tanh YL − 52                               2
                                                                           


Letting L → ∞ gives TL → 1 and lim supL→∞ CR (RL , 2) ≤ C(S0 , 2), proving (1.14).
Step 3: Computer-free numerical separation for every L ≥ 8. Using e < 2.72 (so e3 < 20.13,
                                                                          π
e0.15 < 1.17, eπ < e3.15 < 23.6 < 25) and π > 3.14, we have tanh(π/2) = eeπ −1
                                                                            +1 < 13 , whence
                                                                                 12


                                     π        3.14 13    40.82
                                            >     ·    =       > 1.7008.
                                2 tanh(π/2)     2   12    24
                                                                        P∞      u2k
On the other hand, using the Maclaurin series sinhc(u) =                  k=0 (2k+1)! with elementary geometric
remainder:
                                                                                    2           4           6
 • At y = 0.58 (u = 1.16): the first four terms sum to 1 + 1.16  6 + 120 + 5040 < 1.23985,
                                                                        1.16   1.16
                                              8
   and the remainder is bounded by 9! (1−1.16
                                          1.16
                                               2 /110) < 0.00002, so sinhc(1.16) < 1.2399 and

   sinhc(1.16) < 1.5374 < 1.545 < 1 + (0.58/0.7855)2 < 1 + (4 · 0.58/π)2 (using π < 3.142),
              2

   proving Q(0.58) < 0.

 • At y = 0.63 (u = 1.26): truncating the positive series at four terms gives sinhc(1.26) >
           2    1.264  1.266
   1 + 1.26
         6 + 120 + 5040 > 1.2863, so sinhc(1.26) > 1.6545 > 1.644 > 1 + (0.63/0.7853) >
                                                  2                                     2

   1 + (4 · 0.63/π) (using π > 3.1412), proving Q(0.63) > 0.
                     2


                                                        19


2       3           4
Hence y∗ ∈ (0.58, 0.63). From e0.26 < 1 + 0.26 + 0.26
                                                   2 + 6 + 24(1−0.26/5) < 1.297 and e < 2.72,
                                                      0.26     0.26
                                                                                 1.26
we obtain e1.26 = e · e0.26 < 2.72 · 1.297 = 3.52784 < 3.53, so tanh(0.63) = ee1.26 −1   4.53 < 0.559.
                                                                                       < 2.53
                                                  √                                 +1
Combining with 4·0.58 < 0.58 < 1.3544 and 1 + 1.3544 < 1.6836, monotonicity of tanh(y)
                    π       0.7855                            2
        √
and u + 1 + u2 yields

               C(S0 , 2) = F0 (y∗ ) < 0.559 · (1.3544 + 1.6836) = 1.698242 < 1.6983.

Finally, for every L ≥ 8, we have YL = π4 (L + 1) ≥ 9π
                                                     4 > 7, so YL − 2 > 2 . Since e > 2.7 gives
                                                                    5   9

e > (2.7) = (19.683) > (19.6) = 7529.536 > 3999, we have TL > tanh( 92 ) = 1 − e92+1 > 2000
 9         9           3        3                                                          1999
                                                                                                .
Substituting into (5.3) (and noting 10 + 1 + (π/10) < 1.365 < 1.6992) yields
                                    π
                                         p
                                                      2


                            2000                                   π
            CR (RL , 2) <        · 1.6983 < 1.6992 < 1.7008 <             ≤ C(RL , 2)
                            1999                              2 tanh(π/2)

for every L ≥ 8, completely without computer assistance.


6    Positive Symmetry Regimes, Empirical Transition, and Open
     Questions
Proof of Proposition 1.7. (i) For the unit disk Ω = D, Okubo and Ando [11] proved C(D) =
Ccb (D) = 2. For every d ≥ 2, the real nilpotent matrix Ad := ( 00 20 ) ⊕ 0d−2 ∈ Rd×d has
W (Ad ) = cl(D) and ∥f (Ad )∥ = 2 for f (z) = z. Invoking Remark 1.1 gives 2 ≤ CR (D, d) ≤
CR,cb (D, d) ≤ Ccb (D, d) ≤ 2.
    (ii) For the right-angle sector Sπ/4 = {z ̸= 0 : | arg z| < π4 } with Riemann map φ(z) = (z 2 −
                                                                √
1)/(z 2 + 1), Crouzeix [4, Theorem 4.2] proved C(Sπ/4 , 2) = 2 (see also [6, Section 4]). The real
                                  √                                    √ 
shifted-nilpotent matrix A = 10 12 ∈ R2×2 has W (A) = cl D(1, 1/ 2) ⊂ cl(Sπ/4 ) and satisfies
                                          √                    √                                     √
φ(1) = 0, φ′ (1) = 1, hence ∥φ(A)∥ = 2. By Remark 1.1, 2 ≤ CR (Sπ/4 , 2) ≤ C(Sπ/4 , 2) = 2.
    (iii) For the infinite strip S0 , Theorem
                                              1.6(a)shows that C(S0 , 2) = F0 (y∗ ) is attained in the
                                          0   β∗ +π/4
closure by the real matrix AR = π/4−β∗ 0               ∈ R2×2 with β∗ = y∗2 + (π/4)2 .
                                                                          p


Remark 6.1 (Empirical transition among vertical ellipses in Ωρ ). To illustrate geometrically
how asymmetry emerges as Ωρ elongates, Table 2 compares numerical optima over two restricted
subfamilies inside Ωρ : centered vertical ellipses (y2 = −y1 , which are unitarily similar to real
matrices by Lemma 3.1) and general vertical complex ellipses (y1 , y2 ∈ (−Hρ , Hρ )). These
numbers are strictly empirical observations on vertical ellipses (not full global optimizations of
CR versus C), and none of our theorems rely on them. Within this vertical-ellipse family, the
optimal complex ellipse coincides with the centered real ellipse (y2 = −y1 ) up to ρ = 0.81 and
detaches asymmetrically toward a cap between ρ = 0.81 and ρ = 0.82.

Remark 6.2 (Open questions). Theorem 1.4 and Proposition 1.2 leave two natural questions
open:

(1) For every finite dimension d ≥ 3, does there exist a real-symmetric convex domain Ω = Ω
    such that CR (Ω, d) < C(Ω, d) (or CR,cb (Ω, d) < Ccb (Ω, d))? Proposition 1.2 relates d to 2d
    rather than d to d, and at odd d ≥ 3 every real matrix has at least one real eigenvalue,
    suggesting that vertically elongated domains such as Ωρ may separate real and complex
    constants at higher finite dimensions as well.

(2) On the family Ωρ (ρ ∈ (0, 1)), what is the exact set of parameters ρ for which CR (Ωρ , 2) <
    C(Ωρ , 2) holds, and in particular is this set an open interval (ρc , 1) with a single transition
    threshold ρc ?

                                                  20


Table 2: Empirical numerical comparison of centered (y2 = −y1 , real-similar) versus off-center
vertical complex ellipses in Ωρ (restricted to vertical ellipses; numerical observation only).
           ρ    Centered vertical   General vertical        Gap    Optimal y1   Optimal y2
         0.75           1.839730           1.839730     0.000000        0.730      −0.730
         0.80           1.789331           1.789331     0.000000        0.867      −0.867
         0.81           1.777747           1.777747     0.000000        0.898      −0.898
         0.82           1.765594           1.766947    +0.001353        0.905      −0.672
         0.83           1.753382           1.758737    +0.005355        0.928      −0.576
         0.85           1.729931           1.745318    +0.015387        0.987      −0.439
         0.90           1.676459           1.723024    +0.046565        1.182      −0.119
         0.95           1.629372           1.711897    +0.082525        1.527      +0.299
         0.98           1.603755           1.709097    +0.105342        1.990      +0.779
         0.99           1.595613           1.708714    +0.113100        2.338      +1.130


7     Exact Rational Interval Arithmetic and Formal Verification
      Audit
To make every computer-assisted inequality in Theorem 1.4 and the 10-digit enclosure in
Theorem 1.6(a) independently auditable and immune to floating-point error, our companion MIT
repository (https://github.com/lluiseriksson/crouzeix-real-vs-complex) provides five
verification layers.

7.1   Zero-Float Exact Rational Interval Arithmetic
The script verify/verify_zero_float.py uses exclusively Python arbitrary-precision integers
(int), exact rationals (fractions.Fraction), and integer square root math.isqrt. A built-in
abstract-syntax-tree audit (audit_ast_zero_float) verifies (0, 0, 0) violations (zero float or
complex literals, zero float()/complex() calls, zero float-producing imports). Every rational
interval [a, b] is outwardly rounded to dyadic denominator 264 (or 2110 for the 10-digit strip
enclosure and 2120 for π).
    Every transcendental kernel enforces an explicit assertion |y| < 1 on the reduced argument
with a rigorous remainder bound:

 • π via Machin’s identity π = 16 arctan( 15 ) − 4 arctan( 239
                                                            1
                                                               ) using alternating Maclaurin series
   bounded by the first omitted term.
   √                                            √
 • q (q ≥ 0) via exact integer isqrt: k = ⌊ q 2p ⌋ satisfies (k/2p )2 ≤ q ≤ ((k + 1)/2p )2 .

 • exp(q) via halving q = 2k y until |y| ≤ 12 < 1, 18-term Maclaurin sum with geometric tail
   |y|18 /(18! (1 − |y|/19)), and k interval squarings.

 • sin(q), cos(q) via halving q = 2k y until |y| ≤ 12 < 1, 12-term alternating Maclaurin series,
   and k double-angle steps sin(2θ) = 2 sin θ cos θ, cos(2θ) = 2 cos2 θ − 1.

 • sinc(x) on [0, π] (strictly decreasing) via 16-term alternating series on [0, 1) and sin(x)/x
   on [1, π]; sinhc(x) on [0, ∞) (strictly increasing) via 16-term positive series with geometric
   tail on [0, 1) and sinh(x)/x on [1, ∞).

 • artanh(q) = 12 ln 1+q1−q via binary scaling to v ∈ [1, 2) and y = v+1 ∈ [0, 3 ), using ln(2) =
                                                                      v−1       1

   2 artanh( 13 ) (42 terms with geometric tail) and ln(v) = 2 artanh(y) (42 terms with geometric
   tail).


                                                 21


Box-level enclosure strategy in Certificates 3 and 4. Adaptive branch-and-bound
subdivides a box only until its rigorous upper bound drops strictly below the target threshold
M (which is why the reported outward-rounded maximum accepted box upper bound lies just
below M , e.g. ≤ 1.62099528 < 1.621, even though the true global maximum on the relaxed box
is near 1.62024, leaving a slack of approximately 7.6 × 10−4 below 1.621, while Certificate 1 has
minimum boundary margin approximately 1.6 × 10−3 ).

 • Branch 1 (Certificates 3a and 3b): On a box [slo , shi ] × [αlo , αhi ] ⊂ [0, π4 ] × [0, 1], monotonic
   interval enclosures of sinc(2s), sinc(2αs), sinc(s(1 + α)), and sinc(s(1 − α)) enclose D
   in (4.5) (subdividing if Dlo ≤ 0). Then q = sinc(2αs)/D has upper bound                q       qhi and
   r = αq ≤ αhi qhi =: rhi . The numerator of (4.6) is bounded above by qhi 1 + 1 − αlo            2 ; the
                                                                                                    
                                               q
      denominator is bounded below by 1 + 1 − rhi    2 when r < 1, and by 1 when r ≥ 1 (valid
                                                             hi                   hi
      because every physical matrix satisfies r ∈ [0, 1)).

 • Branch 2 (Certificates 4a and 4b): On a box [ulo , uhi ] × [σlo , σhi ] ⊂ [0, π4 ] × [0, 25 ], monotonic
   enclosures of sinc(2u), sinc(u), sinhc(σu), and sinhc(2σu) enclose the numerator and de-
   nominator of p̃ in (4.9) (subdividing
                                 q        if p̃lo ≤ 0).
                                                     q Because(4.10) is strictly decreasing in p̃,
   the box upper bound is 1 + 1 + σhi / p̃lo + p̃2lo + σlo
                                         2                     2 .
                                           


7.2    High-Precision Cross-Check, Adversarial Tests, and Lean 4.36.0 Algebraic
       Core
(1) verify/hp_check.py independently cross-checks all identities of Proposition 1.3, the strip
    values y∗ and C(S0 , 2), the rectangle constant π/(2 tanh(π/2)), and both Ωρ witnesses to
    50+ decimal digits using mpmath (dps = 65), printing HP_ALL_PASS.
(2) lean/CrouzeixRealVsComplex.lean is a standalone pure Init-only Lean 4.36.0
    formalization compiled with -DwarningAsError=true and zero external dependencies. It
    contains zero sorry, admit, native_decide, or Classical.choice, and every theorem is
    audited by #print axioms to depend on at most {propext}. To be explicit about scope,
    this file formalizes the algebraic core of the paper and does not formalize analytic
    ingredients (such as von Neumann’s inequality, conformal mappings, Mittag-Leffler
    convergence, or the interval-arithmetic certificates). Specifically, it formally proves:
      • universal block realification over an arbitrary non-commutative associative ring (covering Md (R)
        for all d ≥ 1): realification_unitary and realification_block_diagonalization;
      • a constructively verified multivariate polynomial reflection engine over arbitrary commutative
        rings (relying only on propext, with zero Classical.choice and zero Quot.sound), proving
        schur_contraction_rank_one, det_P_perfect_square, det_P_equals_v_sq,
        trace_P_factorization, psi_reciprocal_sum, hyperbolic_midpoint_mobius,
        lower_bound_operator_norm, real_blaschke_midpoint, complex_modulus_identity,
        domain_angle_shift_identity, and strip_amgm_comparison;
      • all exact integer separation inequalities: branch2_tail_bound, uniform_separation_49_50,
        benchmark_separation_99_100, origin_symmetric_separation, and
        strip_vs_rectangle_separation.

(3) tests/test_verify.py runs under pytest -W error with positive checks, adversarial
    negative controls (rejecting out-of-domain witnesses, testing AST float detection, checking
    transcendental |y| < 1 guards, and confirming equality on D and Sπ/4 ), and an auto-
    mated constant-synchronization check matching every numerical constant and box count in
    paper/main.tex against verify/verify_zero_float.py.


                                                   22


References
[1] C. Badea, B. Beckermann, and M. Crouzeix, Intersections of several disks of the Riemann
    sphere as K-spectral sets, Commun. Pure Appl. Anal. 8 (2009), no. 1, 37-54.

[2] C. Badea, M. Crouzeix, and B. Delyon, Convex domains and K-spectral sets, Math. Z. 252
    (2006), no. 2, 345-365.

[3] K. Bickel, P. Gorkin, A. Greenbaum, T. Ransford, F. L. Schwenninger, and E. Wegert,
    Crouzeix’s conjecture and related problems, Comput. Methods Funct. Theory 20 (2020),
    701-728.

[4] M. Crouzeix, Bounds for analytic functions of matrices, Integral Equations Operator Theory
    48 (2004), 461-477.

[5] M. Crouzeix, Numerical range and functional calculus in Hilbert space, J. Funct. Anal. 244
    (2007), 668-690.

[6] M. Crouzeix, Some constants related to numerical ranges, SIAM J. Matrix Anal. Appl. 37
    (2016), no. 1, 420-442.
                                                              √
[7] M. Crouzeix and C. Palencia, The numerical range is a (1 + 2)-spectral set, SIAM J. Matrix
    Anal. Appl. 38 (2017), no. 2, 649-655.

[8] P. L. Duren, Univalent Functions, Grundlehren der mathematischen Wissenschaften, vol. 259,
    Springer, 1983.

[9] R. A. Horn and C. R. Johnson, Topics in Matrix Analysis, Cambridge University Press, 1991.

[10] B. Malman, J. Mashreghi, R. O’Loughlin, and T. Ransford, Double-layer potentials, config-
    uration constants and applications to numerical ranges, arXiv:2407.19049 (2024).

[11] K. Okubo and T. Ando, Constants related to operators of class Cρ , Manuscripta Math. 16
    (1975), 385-394.

[12] V. Paulsen, Completely Bounded Maps and Operator Algebras, Cambridge Studies in
    Advanced Mathematics, vol. 78, Cambridge University Press, 2002.


                                             23
