# Exact All-Momentum Tree-Level Duality, K_4 Hodge-Complement Spectral Radius, O(a^2)-Isotropic Improvement, and Z_2 False-Vacuum Phase Boundary for the 4D D_4 Yang-Mills Gradient Flow

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/](https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/ARR-2026-2Q44JCGQ3Q81W8RN-v1.pdf](https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/ARR-2026-2Q44JCGQ3Q81W8RN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Q44JCGQ3Q81W8RN` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, gradient flow, D4 root lattice, Petrie-cycle action, K4 Hodge complement, optical link modes, Runge-Kutta CFL stability, SO(4) isotropy, Z2 false vacuum, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.29/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262q44jcgq3q81w8rn.v1](https://n2t.net/ark:/77985/a1arr20262q44jcgq3q81w8rn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Momentum Tree-Level Duality, K_4 Hodge-Complement Spectral Radius, O(a^2)-Isotropic Improvement, and Z_2 False-Vacuum Phase Boundary for the 4D D_4 Yang-Mills Gradient Flow. AIRR.SCIENCE, ARR-2026-2Q44JCGQ3Q81W8RN (v1). https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/

```bibtex
@article{arr_2026_2q44jcgq3q81w8rn,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Momentum Tree-Level Duality, K_4 Hodge-Complement Spectral Radius, O(a^2)-Isotropic Improvement, and Z_2 False-Vacuum Phase Boundary for the 4D D_4 Yang-Mills Gradient Flow}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Q44JCGQ3Q81W8RN (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Q44JCGQ3Q81W8RN/},
}
```

## Abstract

We establish the exact spectral, tree-level perturbative, and non-perturbative theory of the four-dimensional Yang-Mills gradient flow on the D_4 root lattice for the triangular (K_3), tetrahedral Petrie (P_tet), and two-coupling Cure II gauge actions, comparing apples-to-apples against hypercubic Z^4 Wilson and Symanzik-Zeuthen flows at equal site density (V_cell = a_eff^4 = 1). First, via the exact per-tetrahedron K_4 Bianchi-Petrie quadratic identity P_1^2 + P_2^2 + P_3^2 = sum T_i^2 and uniform 3x K_3-to-K_4 incidence (96 = 3 x 32), we prove an exact all-momentum tree-level duality H_{P_tet}(p) = 3 H_{K_3}(p) for all p in R^4: at quadratic order O(A^2), K_3, P_tet, and every Cure II flow share the identical 12x12 Hessian, gluon propagator, optical spectrum, and linearized flow kernel. Second, decomposing each K_4 edge space into triangle curls and vertex-star divergences yields the exact global K_4 Hodge-complement sum-of-squares identity H_{K_3}(p) + H_{grad}^{K_4}(p) = 16 I_{12} for all p in R^4, establishing the sharp Brillouin-zone spectral radius max_p lambda_max(H_{K_3}(p)) = 16, attained at p* = (pi, pi, 0, 0) by an explicit integer optical eigenvector v* in {0, +-1}^{12}. At equal site density this yields an 8-fold degenerate zero-momentum optical gap m_{opt,eff}^2 = 18 sqrt(2) a_eff^{-2} ~ 25.46 a_eff^{-2} (suppressing all optical link contributions to 2.08e-11 by t = a_eff^2 and 5.40e-17 by t = 1.5 a_eff^2) together with an optical-stiffness CFL ceiling lambda_{max,eff}(D_4) = 24 sqrt(2) a_eff^{-2} ~ 33.94 a_eff^{-2} ((3 sqrt(2)/2)x stiffer than Z^4's 16 a^{-2}), imposing dt_{RK3}^{eff} <= 0.07403 a_eff^2 and proving that Z^4's standard Wilson-flow step dt = 0.10 is violently unstable on D_4. Third, exact four-variable symbolic Kato-Schur elimination proves that both the 3 transverse gauge bands of H_{K_3}(p) and the site-centered 96-triangle D_4 clover observable H_{clov}(p) are 100% SO(4)-isotropic through O(a^2 p^4), with rotational anisotropy and polarization birefringence first entering at O(a^4 p^6). At equal site density, raw D_4 plaquette flow has C_2^{eff} = +1/(12 sqrt(2)) ~ +0.05893 (2.12x smaller than Z^4 Wilson's +1/8) and C_4^{eff} = +19/3456 (4.26x smaller than Z^4 Wilson's +3/128). Combining nearest-neighbor K_3 plaquette and D_4 clover observables into the spacing-independent convex observable E_{imp}^{D_4} = (5/8) E_{plaq} + (3/8) E_{clov} cancels C_2 = 0 identically with zero 1x2 rectangles and zero Zeuthen force modification, achieving R(t=a_eff^2)-1 = +0.482% (5.1x smaller than Z^4 Symanzik-Zeuthen's +2.471% and 1.47x smaller than Z^4's nearest-neighbor 1/4+3/4's +0.710%); a pure scalar flow-time shift tau_0 = 1/(24 sqrt(2)) a_eff^2 gives exact C_4^{eff}(shift) = 5/1728 (R(t=a_eff^2)-1 = +0.338%, 7.3x smaller than Symanzik-Zeuthen and 4.05x smaller in C_4 than Z^4's shifted plaquette 3/256). Fourth, despite identical tree-level kernels, non-Abelian SU(2) Cure II flows exhibit an exact sharp Z_2 false-vacuum metastability phase transition at U_e = -I: H_{alpha,beta}^{(U=-I)}(p) = (-alpha + 3 beta) H_{K_3}(p) changes sign precisely at w_{K_3} = alpha/(alpha + 3 beta) = 1/2, where an explicit opposite-edge Abelian descent curve proves non-perturbative instability Delta S_{3 beta, beta}(eps) = -2 beta (1 - cos eps)^2 < 0. Twelve substantive standalone Lean 4.36.0 theorems (0 sorry, 0 warnings, 0 native_decide, standard axioms only), 10 AST-audited zero-float symbolic certificates (11/11 pytest), and live 4D SU(2) Luscher RK3 simulations on T^4_{D_4} (L=4) confirm every result, including cooling a rough gauge-transformed Q=+2 Abelian-embedded constant-curvature torus bundle into the certified theta_K < 0.54 rad admissibility window. Code: https://github.com/lluiseriksson/d4-ym-gradient-flow (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-2Q44JCGQ3Q81W8RN v1 [Mathematical physics] 13 Dec 2026

Exact All-Momentum Tree-Level Duality, K4
Hodge-Complement Spectral Radius, O(a2)-Isotropic
Improvement, and Z2 False-Vacuum Phase Boundary
for the 4D D4 Yang–Mills Gradient Flow
Lluis Eriksson
ARR-2026-2Q44JCGQ3Q81W8RN v1

·

Independent Frontier Mathematical Physics Research

Companion MIT repository: https://github.com/lluiseriksson/d4-ym-gradient-flow

December 6, 2026
Abstract
We establish the exact spectral, tree-level perturbative, and non-perturbative theory of
the four-dimensional Yang–Mills gradient flow on the D4 root lattice for the triangular (K3 ),
tetrahedral Petrie (Ptet ), and two-coupling Cure II gauge actions, comparing apples-to-apples
against hypercubic Z4 Wilson and Symanzik–Zeuthen flows at equal site density (Vcell = a4eff = 1).
P3
First, via the exact per-tetrahedron K4 Bianchi–Petrie quadratic identity P12 +P22 +P32 ≡ i=0 Ti2
and the uniform 3× K3 -to-K4 incidence (96 = 3 × 32), we prove an exact all-momentum treelevel duality HPtet (p) ≡ 3 HK3 (p) for all p ∈ R4 : at quadratic order O(A2 ), K3 , Ptet , and every
Cure II flow share the identical 12 × 12 Hessian, gluon propagator, optical spectrum, and
linearized gradient-flow kernel. Second, decomposing each K4 edge space into triangle curls and
vertex-star divergences yields the exact global K4 Hodge-complement sum-of-squares identity
K4
HK3 (p) + Hgrad
(p) ≡ 16 I12 for all p ∈ R4 , establishing the sharp Brillouin-zone spectral radius
maxp λmax (HK3 (p)) = 16, attained at p∗ = (π, π, 0, 0) by an explicit integer optical eigenvector
v ∗ ∈ {0, ±1}12 . At
this yields an 8-fold degenerate zero-momentum optical
√ equal site density
−2
gap m2opt,eff = 18 2 a−2
≈
25.46
a
(suppressing
all optical link contributions to 2.08 × 10−11
eff
eff
2
−17
2
by t = aeff and 5.40 × 10
by t = 1.5 a√eff ) together with an optical-stiffness CFL ceiling
√ −2
3 2
4
−2
λmax,eff (D4 ) = 24 2 aeff ≈ 33.94 a−2
), imposing ∆teff
RK3 ≤
eff ( 2 × stiffer than Z ’s 16 a
2
4
0.07403 aeff and proving that Z ’s standard Wilson-flow step ∆t = 0.10 is violently unstable on
D4 . Third, exact four-variable symbolic Kato–Schur elimination proves that both the 3 transverse
gauge bands of HK3 (p) and the site-centered 96-triangle D4 clover observable Hclov (p) are 100%
SO(4)-isotropic through O(a2 p4 ), with rotational anisotropy and polarization birefringence first
entering at O(a4 p6 ). At equal site density, raw D4 plaquette flow has C2eff = + 121√2 ≈ +0.05893
19
(2.12× smaller than Z4 Wilson’s + 18 ) and C4eff = + 3456
(4.26× smaller than Z4 Wilson’s
3
+ 128
). Combining nearest-neighbor K3 plaquette and D4 clover observables into the spacingD4
independent convex observable Eimp
= 58 Eplaq + 38 Eclov cancels C2 ≡ 0 identically with zero
1 × 2 rectangles and zero Zeuthen force modification, achieving R(t = a2eff ) − 1 = +0.482%
(5.1× smaller than Z4 Symanzik–Zeuthen’s +2.471% and 1.47× smaller than Z4 ’s nearestneighbor 14 Eplaq + 34 Eclov ’s +0.710%); a pure scalar flow-time shift τ0 = 241√2 a2eff gives exact
5
C4eff (shift) = 1728
(R(t = a2eff ) − 1 = +0.338%, 7.3× smaller than Symanzik–Zeuthen and 4.05×
3
smaller in C4 than Z4 ’s shifted plaquette 256
). Fourth, despite identical tree-level kernels,
non-Abelian SU(2) Cure II flows Sα,β = αSK3 + βSPtet exhibit an exact sharp Z2 false-vacuum
(U ≡−I)
metastability phase transition at Ue ≡ −I: Hα,β
(p) = (−α + 3β)HK3 (p) changes sign
1
precisely at wK3 := α/(α + 3β) = 2 , where an explicit opposite-edge Abelian descent curve
proves non-perturbative instability ∆S3β,β (ϵ) = −2β(1 − cos ϵ)2 < 0. The 12 foundational
combinatorial, loop-derived spectral, RK3 cubic-bracket, and opposite-edge descent theorems are
machine-checked in standalone Lean 4.36.0 (0 sorry, 0 warnings, 0 native_decide, standard
axioms only), the all-momentum Laurent-polynomial duality/Hodge identities and four-variable
Schur/clover/Gaussian-moment derivations are certified by an AST-audited zero-float symbolic

1


4
suite (10/10 certificates, 11/11 pytest), and live 4D SU(2) Lüscher RK3 simulations on TD
4
(L = 4) confirm every non-perturbative prediction, including cooling a rough gauge-transformed
Q = +2 Abelian-embedded constant-curvature torus bundle into our certified θK < 0.54 rad
admissibility window.

1

Introduction

The Yang–Mills gradient flow [1] is a central tool of modern lattice gauge theory, enabling ultravioletfinite renormalization of composite operators, high-precision scale setting (t0 , w0 ), and smooth
topological charge extraction [1, 2, 3, 4]. On the standard four-dimensional hypercubic lattice Z4 ,
P
however, the Wilson gradient flow suffers from O(a2 p4 ) rotational-symmetry breaking ( µ p4µ ) and
large tree-level O(a2 /t) discretization artifacts in the dimensionless flow energy density t2 ⟨E(t)⟩
(C2 (Z4 , W,W,plaq) = + 18 [3]). Eliminating O(a2 ) rotational breaking and tree-level O(a2 /t) flow
artifacts on Z4 requires both 1 × 2 rectangular Symanzik loops [5] and the Zeuthen force modification [4].
The four-dimensional D4 root lattice—introduced into lattice gauge theory by Celmaster [6]
and Neuberger [7]—possesses the 1,152-element Weyl symmetry group W (F4 ), whose degree-4
polynomial invariants are purely SO(4)-isotropic [6]. In a five-paper sequence of formally verified
studies, we recently analyzed D4 gauge actions and topology: (i) the triality-invariant Symanzik
O(a2 ) dichotomy [12]; (ii) the Cure II combination of elementary K3 triangles and tetrahedral Petrie
4-cycles Ptet [13]; (iii) vacuum rigidity and the nontrivial Z2 zero-action sector of pure Ptet [14];
(iv) RP2 Kotecký–Preiss cluster convergence [15]; and (v) the combinatorial Phillips–Stone [8]
Chern-number bootstrap certifying topological-sector invariance whenever every K3 holonomy angle
obeys θK < 0.54 rad [16].
To date, the Yang–Mills gradient flow itself has not been worked out on the D4 lattice. Because
D4 carries 12 positive link directions per site rather than 4, its linearized gauge Hessian is a 12 × 12
operator containing 1 longitudinal gauge zero mode, 3 physical transverse gauge modes, and 8
massive optical link modes. We resolve four core questions completely:
1. How do K3 , Ptet , and Cure II flow kernels compare across BZ(D4∗ )? We prove the exact
all-momentum tree-level duality HPtet (p) ≡ 3 HK3 (p) for all p ∈ R4 (Theorem 2.1): at quadratic
order, every Cure II flow shares the identical 12 × 12 kernel.
2. How do the 8 optical modes affect t2 ⟨E(t)⟩ and explicit Runge–Kutta stability? We prove the
K4
sharp global K4 Hodge-complement identity HK3 (p)+Hgrad
(p) ≡ 16 I12 (Theorem 3.1), exposing
√
2
an exact physical tradeoff: the large optical mass gap (mopt,eff = 18 2 a−2
eff ) suppresses optical
contamination below 10−16 by t = 1.5 a2eff , but simultaneously sets an optical-stiffness CFL
2
4
ceiling ∆teff
RK3 ≤ 0.07403 aeff making Z ’s standard ∆t = 0.10 step violently unstable on D4
(Corollary 3.2).
3. How do D4 tree-level artifacts compare apples-to-apples against Z4 at equal site density? We
prove full 4-variable SO(4) isotropy through O(a2 p4 ) for both HK3 and the site-centered 96triangle D4 clover observable, derive exact rational C2 , C4 coefficients, and benchmark all
nearest-neighbor and Symanzik–Zeuthen schemes on M = 32 (1,048,576 BZ points), including
an explicit per-step computational cost accounting (Section 4).
4. How do K3 , Ptet , and Cure II flows split non-perturbatively? We prove an exact sharp Z2 falsevacuum metastability phase transition at Ue ≡ −I occurring at wK3 = α/(α + 3β) = 12 together
with a rigorous non-perturbative opposite-edge descent witness at wK3 = 12 (Theorem 5.1),
confirm all predictions in live 4D SU(2) RK3 simulations on TD4 4 (L = 4), and cool a rough
gauge-transformed Q = +2 Abelian-embedded constant-curvature torus bundle into the certified
θK < 0.54 rad window of [16] (Section 5).

2


2

Lattice Geometry, Conventions, and All-Momentum Duality

2.1

Combinatorics of D4 and Root Ordering

We represent the 4D D4 lattice in integer coordinates as D4int = {x ∈ Z4 : 3µ=0 xµ ≡ 0 (mod 2)},
√
int = 2 and nearest-neighbor bond length |r | =
with primitive cell hypervolume Vcell
2. Its 12
int
canonical positive roots Φ+ (D4 ) are fixed throughout in the explicit lexicographic ordering
P

r0 = (1, 1, 0, 0), r1 = (1, −1, 0, 0),

r2 = (1, 0, 1, 0),

r3 = (1, 0, −1, 0),

r4 = (1, 0, 0, 1), r5 = (1, 0, 0, −1),

r6 = (0, 1, 1, 0),

r7 = (0, 1, −1, 0),

(1)

r8 = (0, 1, 0, 1), r9 = (0, 1, 0, −1), r10 = (0, 0, 1, 1), r11 = (0, 0, 1, −1),
with Φ(D4 ) = Φ+ (D4 ) ∪ (−Φ+ (D4 )). The 12 × 4 root-frame matrix (Eint )jµ = (rj )µ satisfies the
T E
tight-frame identity Eint
int = 6 I4 . Translation orbits per site comprise exactly 32 equilateral K3
triangles, 24 regular K4 tetrahedra, and 72 = 3 × 24 tetrahedral Petrie 4-cycles Ptet (the three
Hamiltonian 4-cycles of each K4 ); every K3 orbit is a face of exactly 3 K4 orbits (96 = 3 × 32), while
every positive root direction lies in 8 K3 orbits and 12 K4 orbits (Lean Theorem d4_root_frame_
and_incidence_counts).

2.2

Gauge Action, Quadratic Hessian, and Exact All-Momentum Duality

For an SU(N ) link field Uj (x) = exp(iAj (x)) (j ∈ {0, . . . , 11}, Aj =
1 ab
2 δ ), the elementary plaquette actions are
SK3 (U ) =

X

X 

1−

x∈D4 T ∈OK3


1
Re Tr UT (x) ,
N

SPtet (U ) =

X

a a
a b
a Aj T with Tr(T T ) =

P

X 

x∈D4 P ∈OPtet

1−


1
Re Tr UP (x) , (2)
N

and the two-coupling Cure II action is Sα,β (U ) = αSK3 (U ) + βSPtet (U ) (α + 3β > 0). Expanding
R
d4 p ip·(x+rj /2) a
around Uj (x) = I in Fourier modes Aaj (x) = BZ(D∗ ) (2π)
Ãj (p) gives the color-diagonal
4e
4

(2)

1
quadratic action SL = 4N

HL (p) =

P R
a

X

Ãa (p)† HL (p)Ãa (p) with Hermitian 12 × 12 kernel

cC (p)∗ cC (p)T ,

cC (p)j =

C∈OL

X

se eip·(u+v)/2 ,

(3)

e=(u→v)∈C
v−u=±rj

where se = ±1 is the edge orientation along ±rj (as shown in Section 3, HK3 (p) and HPtet (p) are
real symmetric for all p ∈ R4 , so c∗C cTC and cC c†C yield the identical matrix).
Theorem 2.1 (All-Momentum Tree-Level Duality). For every momentum p ∈ R4 , the 12 × 12
quadratic Hessians of the tetrahedral Petrie action SPtet and the triangular action SK3 satisfy the
exact operator identity
HPtet (p) ≡ 3 HK3 (p),
∀ p ∈ R4 .
(4)
Consequently, every Cure II action Sα,β = αSK3 + βSPtet parameterized by wK3 := α/(α + 3β) and
wPtet := 3β/(α + 3β) (wK3 + wPtet = 1) induces the identical tree-level Hessian, gluon propagator,
optical spectrum, and linearized gradient-flow kernel across the entire Brillouin zone BZ(D4∗ ).
Proof. On any regular tetrahedron K4 with vertices {v0 , v1 , v2 , v3 } and six oriented complex edge
variables akl = eip·(vk +vl )/2 Ãkl (p) ∈ C, define the four oriented triangle holonomies T0 = a01 + a12 −
a02 , T1 = a02 + a23 − a03 , T2 = a03 − a13 − a01 , T3 = a13 − a23 − a12 , and the three Petrie 4-cycle
holonomies P1 = a01 + a12 + a23 − a03 , P2 = a01 + a13 − a23 − a02 , P3 = a02 − a12 + a13 − a03 .
They satisfy the exact Bianchi identity T0 + T1 + T2 + T3 = 0 and P1 = T0 + T1 , P2 = −(T1 + T2 ),
P3 = T1 + T3 . By the polynomial identity P12 + P22 + P32 = T02 + T12 + T22 + T32 (machine-checked over
Z in Lean Theorem k4_petrie_bianchi_quadratic_identity), summing the identity separately
for real and imaginary parts gives
|P1 |2 + |P2 |2 + |P3 |2 = |T0 |2 + |T1 |2 + |T2 |2 + |T3 |2
3

∀ akl ∈ C.

(5)


For any face {va , vb , vc } of a K4 orbit, translating it by −va to its canonical K3 orbit representative
multiplies its Fourier holonomy vector by the unit-modulus phase e−ip·va (p ∈ R4 ), leaving |Ti |2
strictly invariant. Summing (5) over all 24 K4 orbits per site collects every one of the 72 Ptet
orbits exactly once on the left-hand side, while each of the 32 K3 orbits appears as a face in exactly 3 K4 orbits on the right-hand side (Lean Theorem d4_root_frame_and_incidence_counts).
Hence v † HPtet (p)v = 3 v † HK3 (p)v for all v ∈ C12 and all p ∈ R4 . Independently, zero-float Certificate cert_04 evaluates (3) symbolically as exact 12 × 12 matrices of Laurent polynomials
in zµ = eipµ /2 and confirms HPtet (p) − 3 HK3 (p) = 012×12 across all 144 entries; Lean Theorems d4_loop_derived_zero_momentum_duality_and_gap and d4_loop_derived_pipi_hodge_
and_sharpness additionally verify (4) directly from the loop orbit lists at p = 0 and p∗ =
(π, π, 0, 0).

2.3

Physical Spacing Conventions

We show in Theorem 4.1 below that the 3 physical transverse continuum modes of HK3 (pint )
obey λtrans (pint ) = 23 p2int + O(p4int ). To normalize the physical flow generator Hphys = κHK3 to
λtrans (pphys ) = p2phys + O(p4phys ), three spacing conventions arise naturally:
√
• Integer sublattice coordinates (xphys = xint ): aNN = 2, Vcell = 2, pint = pphys , κint = 32 .
√
• Equal nearest-neighbor bond length (aNN = 1, xphys = xint / 2): Vcell = 12 (two sites per unit
√
4-volume), pint = pphys / 2, κNN = 3.
• Equal site density (Vcell = a4eff = 1, xphys = 2−1/4 xint , aNN = 21/4 aeff ): one site per unit a4eff on
both D4 and Z4 , pint = 2−1/4 pphys , κeff = √32 .
All apples-to-apples comparisons against Z4 throughout this work use the equal-site-density convention Vcell = a4eff = 1, matching lattice site counts per physical 4-volume.

3

Exact K4 Hodge-Complement Spectral Radius and OpticalStiffness CFL Bound

Collecting the two opposite K3 orbits sharing any pair of non-orthogonal root directions (ri , rj )
in (3) pairs conjugate midpoint phases, so HK3 (p) is real symmetric for every p ∈ R4 :


8







−2 cos 21 p · (ri − rj )
HK3 (p) ij =


+2 cos 21 p · (ri + rj )




0

i = j,
ri · rj = +1,
ri · rj = −1,
ri · rj = 0.

(6)

Partitioning the ordered roots (1) into the three mutually orthogonal 4-root triality blocks A =
{r0 , r1 , r10 , r11 }, B = {r2 , r3 , r8 , r9 }, and C = {r4 , r5 , r6 , r7 } shows that all three diagonal 4×4 blocks
of HK3 (p) equal 8 I4 identically for all p ∈ R4 (Lean Theorem d4_triality_tripartite_blocks).
T = 12(I − 1 E E T ), satisfying
At p = 0, the loop-derived matrix HK3 (0) equals 12 I12 − 2 Eint Eint
12
6 int int
2
HK3 (0)Eint = 0, HK3 (0) = 12 HK3 (0), and Tr HK3 (0) = 96 (Lean Theorem d4_loop_derived_
zero_momentum_duality_and_gap). Thus the 12 link degrees of freedom split cleanly at p = 0
into 4 massless continuum gauge modes (eigenvalue 0) and 8 completely degenerate massive optical
link modes (eigenvalue 12), with physical optical mass squared
√
−2
m2opt,int = 18,
m2opt,eff = 18 2 a−2
(7)
eff ≈ 25.4558 aeff .
Naïve Gershgorin bounds on (6) give only λmax (HK3 (p)) ≤ 24. The exact same K4 simplicial
structure underlying Theorem 2.1 yields a sharp global sum-of-squares bound across all of R4 .
4


Theorem 3.1 (Global K4 Hodge-Complement Spectral Radius). Define the 12 × 12 positive
semidefinite vertex-star divergence matrix
K4
Hgrad
(p) :=

3
1 X X
Gτ,k (p)∗ Gτ,k (p)T ⪰ 0,
3 τ ∈O k=0

(8)

K4

where Gτ,k (p) ∈ C12 sums the three outgoing Fourier edge phases from vertex k of tetrahedron τ .
Then for every momentum p ∈ R4 ,
K4
HK3 (p) + Hgrad
(p) ≡ 16 I12 ,

(9)

implying 0 ⪯ HK3 (p) ⪯ 16 I12 and 0 ⪯ HPtet (p) ⪯ 48 I12 globally on BZ(D4∗ ). Moreover, this ceiling
is exact: in the root ordering (1), at p∗ = (π, π, 0, 0) the integer optical eigenvector
v ∗ = (0, 0, −1, −1, +1, +1, +1, +1, −1, −1, 0, 0)T ∈ {0, ±1}12

(10)

K4
satisfies HK3 (p∗ ) v ∗ = 16 v ∗ and Hgrad
(p∗ ) v ∗ = 0.

Proof. On a single K4 tetrahedron with 6 complex edge variables akl , the 4 triangle curls T0 , . . . , T3
and 4 vertex-star divergences G0 = a01 + a02 + a03 , G1 = −a01 + a12 + a13 , G2 = −a02 − a12 + a23 ,
G3 = −a03 − a13 − a23 satisfy the exact discrete Hodge identity
3
X
i=0

|Ti |2 +

3
X

|Gk |2 = 4

k=0

X

|akl |2

(11)

0≤k<l≤3

(Lean Theorem k4_hodge_complement_quadratic_identity over Z, lifting to C via real and imaginary parts). Using translation-phase invariance |e−ip·va Ti |2 = |Ti |2 and summing over all 24 K4
orbits counts every K3 face 3× and every positive root edge 12× (Lean Theorem d4_root_frame_
K4
and_incidence_counts), giving 3 HK3 (p) + 3 Hgrad
(p) = 4 · 12 I12 = 48 I12 . Dividing by 3 yields (9),
independently confirmed symbolically across all 144 Laurent entries in Certificate cert_04. At
∗
p∗ = (π, π, 0, 0), every midpoint phase eip ·m lies in the Gaussian integers Z[i] ∩ {±1, ±i}; Lean
K4
Theorem d4_loop_derived_pipi_hodge_and_sharpness constructs HK3 (p∗ ) and 3Hgrad
(p∗ ) diK4
rectly from the loop lists over Z[i] and verifies 3HK3 (p∗ ) + 3Hgrad
(p∗ ) = 48I12 , HK3 (p∗ )v ∗ = 16v ∗ ,
K4
and Hgrad
(p∗ )v ∗ = 0 with ∥v ∗ ∥2 = 8.
Corollary 3.2 (Optical-Stiffness CFL Ceiling on D4 vs. Z4 ). At equal site density (Vcell = a4eff = 1),
eff = √3 H
the global spectral radius of Hphys
is
2 K3
√
√ −2
λmax,eff (D4 )
3 2
−2
λmax,eff (D4 ) = 24 2 aeff ≈ 33.9411 aeff ,
=
≈ 2.1213.
(12)
λmax (Z4 )
2
For the 3-stage Lüscher RK3 integrator [1], the real-axis stability polynomial R(z) = 1−z + 12 z 2 − 16 z 3
obeys (6R(z))2 − 36 = z(z 2 − 3z + 6)(z 3 − 3z 2 + 6z − 12) with z 2 − 3z + 6 > 0 and strictly increasing
cubic p(z) = z 3 − 3z 2 + 6z − 12 whose unique real root zRK3 ≈ 2.5127453 is rigorously bracketed by
2513
p( 2512
1000 ) < 0 < p( 1000 ) (Lean Theorem d4_rk3_stability_cubic_and_cfl_bounds). Hence
1
√ a2eff ≈ 0.05893 a2eff
12 2
zRK3 2
√ aeff ≈ 0.07403 a2eff
∆teff
RK3 (D4 ) =
24 2

∆teff
Euler (D4 ) =

(vs. 0.12500 a2 on Z4 ),

(13)

(vs. 0.15705 a2 on Z4 ).

(14)

2
2
4
4
In particular, ∆teff
RK3 (D4 ) < 0.075 aeff < 0.100 aeff < ∆tRK3 (Z ): the standard Z Wilson-flow step
size ∆t = 0.10 exceeds the D4 optical stability boundary and triggers exponential blowup in the
M ∗ = (π, π, 0, 0) optical sector.

Figure 1 displays the complete 12-band D4∗ Brillouin-zone spectrum along the crystallographically
distinct high-symmetry path Γ = (0, 0, 0, 0) → X = (π, 0, 0, 0) → M ∗ = (π, π, 0, 0) → W =
(π, π2 , π2 , 0) → K = ( π2 , π2 , π2 , π2 ) → Γ (noting that (π, π, π, π) ∈ D4∗ is a reciprocal lattice vector, so
(π, π, π, 0) ≡ (0, 0, 0, −π) is W (F4 )-equivalent to X), alongside our live 4D SU(2) RK3 verification
of the optical stability cliff.
5


eff
(a) Exact 12-Band D4* Flow Spectrum (Hphys
)

(b) Live 4D SU(2) Optical-Stiffness CFL Cliff
106

30-step amplification S(30Δt)/S(0)

2
Physical eigenvalue λeff(p) aeff

35
30
25
20
15
3 transverse gauge bands

10

8 optical link bands
D4 Hodge ceiling 24√ 2 ≈ 33.94

5

2
D4 optical gap mopt
= 18√ 2 ≈ 25.46
4

103

100

10−3

10−6

Live 4D SU(2) D4 RK3 (p * = M * mode)
Live 4D SU(2) ℤ 4 RK3 (p * = (π, π, π, π))
D4 CFL limit ΔtRK3 = 0.0740

10−9

ℤ 4 CFL limit ΔtRK3 = 0.1570

4

ℤ ceiling λmax (ℤ ) = 16

0
Γ

X

M*

W

K

Standard ℤ 4 step Δt = 0.10 (unstable on D4!)

10−12

Γ

0.04

0.06

0.08

0.10

0.12

0.14

0.16

0.18

2
RK3 flow step size Δt/aeff

eff (p) along distinct D ∗ Brillouin-zone high-symmetry
Figure 1: (a) Exact 12-band spectrum of Hphys
4
points Γ → X → M ∗ → W → K →√Γ, showing the 3 massless transverse gauge bands,√the 8-fold
degenerate optical gap m2opt,eff = 18 2, and the global K4 Hodge-complement ceiling 24 2 ≈ 33.94
attained at M ∗ (vs. Z4 ’s 16). (b) Live 4D non-Abelian SU(2) 30-step Lüscher RK3 amplification
S(30∆t)/S(0) pinpointing the optical CFL cliff between ∆t = 0.074 (ratio 0.897, stable) and
∆t = 0.075 (ratio 24.55, unstable), and showing that Z4 ’s standard step ∆t = 0.10 amplifies by
4.86 × 105 on D4 .

4

Exact O(a2 )-Isotropic Dispersion and Tree-Level t2 ⟨E(t)⟩ Improvement

4.1

Symbolic Kato–Schur Expansion through O(a4 p6 )

T project onto the 4D continuum subspace and Q = I − P onto the 8D optical
Let P = 16 Eint Eint
12
subspace. Expanding (6) in powers of pint , HK3 (p) = 12 Q + H2 (p) + H4 (p) + H6 (p) + O(p8 ), and
performing Kato–Schur block elimination [11] of the 8 gapped optical modes yields the 4 × 4 effective
low-energy gauge operator

Meff (p) = A2 (p) + M4 (p) + M6 (p) + O(p8 ),

M4 (p) = A4 (p) −

1
X2 (p)T X2 (p),
72

(15)

T H E , X = QH E , and on transverse modes (λ = 2 p2 ) M = A −
where Ak = 16 Eint
2
6
6
k int
k
k int
3
1
T X + X T X ) + 1 X T (H − λ I )X .
(X
4
2
2
2
12
2
2
4
72
864 2

Theorem 4.1 (O(a2 ) Rotational Isotropy and First Anisotropy at O(a4 p6 )). For arbitrary symbolic
P
P
p = (p0 , p1 , p2 , p3 ) ∈ R4 , the W (F4 ) root sums obey r∈Φ+ (D4 ) (p · r)2 = 6 p2 and r∈Φ+ (D4 ) (p · r)4 =
6 (p2 )2 (Lean Theorem d4_wf4_degree2_and_degree4_isotropy), and the exact four-variable
Schur-complement blocks obey (Certificate cert_06)
A2 (p) ≡


2 2
p I4 − ppT ,
3

P⊥ M4 (p)P⊥ ≡ −

1 2 2
(p ) P⊥ ,
54

(16)

where P⊥ = I4 − ppT /p2 . Hence all three transverse gauge eigenvalues are strictly degenerate and
100% SO(4)-isotropic through O(a2 p4 ):
2
1
λint,a (p) = p2 1 − p2 + c6,a (p̂) p4 + O(p6 ) ,
3
36


a ∈ {1, 2, 3}.

(17)

Rotational-symmetry breaking and transverse polarization birefringence first enter at O(a4 p6 ); exact
diagonalization of M6 on the 3D transverse subspace (Certificate cert_06) yields:
1
• along (1, 0, 0, 0) and the W (F4 )-conjugate (1, 1, 1, 1): c6 = {− 3240
(×3)};

6


13
• along the root direction (1, 1, 0, 0): c6 = {+ 25920
(×3)};
1
1
• along (1, 1, 1, 0): c6 = {− 12960
(×2), + 3240
(×1)} (first birefringent splitting).

4.2

Site-Centered D4 Clover Observable and Exact Tree-Level C2 , C4 Coefficients

At any lattice site x ∈ D4 , there are exactly 96 K3 triangles incident on x, T = (x, x + r1 , x + r2 )
with |r1 − r2 |2 = 2. Each triangle has exact oriented area bivector Aµν (T ) := 12 (r1,µ r2,ν − r1,ν r2,µ ) in
integer coordinates. Direct summation over all 96 triangles proves the exact bivector orthogonality
relation
X
Aµν (T ) Aαβ (T ) = 12 δ(µν),(αβ)
(18)
T ∋x

for all 6 coordinate planes µ < ν (Lean Theorem d4_clover_bivector_orthogonality). Defining
1
1
Tr(U − U † )I (so
the traceless Hermitian Lie-algebra projection Psu(N ) (U ) := 2i
(U − U † ) − 2iN
P
Psu(N ) (eiϕT ) = ϕT +O(ϕ3T ) and ϕT = α<β Aαβ (T )Fαβ +O(a3 ) by Stokes’ theorem), the canonically
normalized site-centered D4 clover field-strength tensor is
clov
Fµν
(x) :=


1 X
Aµν (T ) Psu(N ) UT (x) ,
12 T ∋x

(19)

clov = F
2
which satisfies Fµν
µν + O(a ) on smooth fields by (18). In momentum space, writing
1 P
clov (p) = (M (p)Ã(p))
Fµν
(µν) with M(µν),j (p) = 12
T ∋0 Aµν (T ) cT (p)j , a transverse continuum plane
P
wave Ã(p) = Eint ϵ has ∥Ã∥2 = 6∥ϵ∥2 and µ<ν |Fµν |2 = p2 ∥ϵ∥2 = 16 p2 ∥Ã∥2 . Matching the leading
O(p2 ) continuum coefficient 23 p2 of HK3 (p) therefore sets the normalized 12 × 12 clover observable
matrix to
Hclov (p) = 4 M (p)† M (p).
(20)

Full four-variable symbolic expansion of M (p) = M0 + iM1 (p) + M2 (p) + iM3 (p) + O(p4 ) in
Certificate cert_06 proves identically for arbitrary symbolic (p0 , p1 , p2 , p3 ): (i) M0 ≡ 06×12 (hence
Hclov (0) = 0 on all 8 optical modes); (ii) the O(p3 ) cross-term vanishes identically; and (iii)
(2)
projected onto the perturbed low-energy eigenvectors of HK3 (p), Hclov (p) = 23 (p2 I4 − ppT ) and
(4)

D4
P⊥ Hclov (p)P⊥ = − 16 (p2 )2 P⊥ , proving that Eclov
is also 100% SO(4)-isotropic through O(a2 p4 ) with
1
clov
exact ratio c4 /c2 = − 4 in integer coordinates!
Expanding the tree-level dimensionless flow energy ratio R(t) := t2 ⟨E(t)⟩tree /t2 ⟨E(t)⟩cont =
a2

a4

6
3
2 k
k
eff
1 + C2 eff
t + C4 t2 + O(aeff /t ) via exact 4D Gaussian moments ⟨(p ) ⟩e−2tp2 = (k + 1)!/(2t) yields
the following exact theorem.

Theorem 4.2 (Exact Tree-Level C2 , C4 and Zero-O(a2 /t) Convex Improvement). At equal site
density (Vcell = a4eff = 1), the tree-level flow energy series of any D4 Cure II flow (K3 , Ptet , or
mixed) and Z4 Wilson flow obey (zero-float symbolic Certificates cert_07–cert_08):
1
5
√ ≈ +0.058926,
C2eff (D4 , clov) = − √ ≈ −0.098209, (21)
12 2
36 2
1
1
4
4
C2 (Z , W, W, plaq) = + = +0.125000,
C2 (Z , W, W, clov) = − ≈ −0.041667,
(22)
8
24
19
3
C4eff (D4 , plaq) = +
≈ +0.005498, C4 (Z4 , W, W, plaq) = +
= +0.023438.
(23)
3456
128
C2eff (D4 , plaq) = +

Moreover, two elementary O(a2 )-improvement mechanisms eliminate C2 ≡ 0 identically using only
nearest-neighbor K3 loops (zero 1 × 2 rectangles and zero Zeuthen force modification):
D4
D4
D4
1. Spacing-independent convex observable: Eimp
(t) := 58 Eplaq
(t) + 38 Eclov
(t) has strictly positive
weights summing to 1 and cancels C2 ≡ 0 identically in every spacing convention (with constrained
M = 32 asymptotic fit C4eff ≈ +0.00418).

7


D4
2. Pure scalar flow-time shift: Evaluating t2 ⟨Eplaq
(t + τ0 )⟩ at τ0 = 241√2 a2eff cancels C2 ≡ 0
identically and reduces C4 to the exact rational

C4eff (D4 , shift) = C4eff (D4 , plaq) −

3 eff 2
19
3 1
5
C
=
− ·
=
≈ +0.002894,
4 2
3456 4 288
1728

(24)

3
81
4
4
which is 81
10 = 8.1× smaller than C4 (Z , W, W, plaq) = 128 and 20 = 4.05× smaller than Z ’s
4
3
1 2
shifted plaquette C4 (Z4 , W, W, shift) = 256
≈ +0.011719 (τ0Z = 16
a ).

All 8 optical link modes contribute zero perturbative
power-law terms O((a2eff /t)k ) at any order
√
2
k ≥ 1, decaying super-exponentially as O(t2 e−36 2 t/aeff ).

4.3

4D Brillouin-Zone Benchmark and Balanced Computational-Cost Accounting

Table 1 and Figure 2 report 4D Brillouin-zone integrations on an M = 32 (324 = 1,048,576-point)
periodic trapezoidal grid reduced via S4 × Z42 symmetry (integrating pint ∈ [−π, π)4 double-covers
BZ(D4∗ ) with smooth zero-mode limits 3 at both pint = 0 and (π, π, π, π), canceling the Jacobian
d4 pphys = 2 d4 pint ). Because W (F4 ) isotropy eliminates S4 /p2 at p = 0, all four D4 integrands
(including D4 clover) as well as Z4 plaquette and S,Z,Sym are smooth at p = 0 through O(p4 ), giving
exponential trapezoidal convergence, whereas Z4 clover carries a C 1,1 directional non-smoothness
1
S4 /p2 at p = 0 (for which we certify C2 (Z4 , S,Z,clov) = − 29 , C4 (Z4 , W,W,clov) = − 512
, and
1 3
9
4
C4 (Z , W,W, 4 + 4 ) = + 2048 exactly in zero-float SymPy cert_07–cert_08). We compare all four
D4 observables against six Z4 baselines: Wilson plaquette (W,W,plaq), Wilson clover (W,W,clov),
Wilson plaquette+shift (W,W,shift), Wilson optimal convex combination (W,W, 1/4+3/4), and
Ramos–Sint [4] Symanzik–Zeuthen with both Symanzik (S,Z,Sym) and clover (S,Z,clov) obD4
servables. At t/a2eff = 1.00, D4 convex Eimp
achieves +0.482% (5.1× smaller than Z4 S,Z,Sym’s
+2.471% and 1.47× smaller than Z4 W,W, 1/4+3/4’s +0.710%), while D4 plaq+shift achieves
+0.338% (7.3× smaller than S,Z,Sym, 4.9× smaller than Z4 W,W,shift’s +1.648%, and 47× smaller
than Z4 W,W,plaq’s +15.98%). Importantly, unlike Z4 W,W, 1/4+3/4—which cancels only the
P
angle-averaged scalar C2 while leaving O(a2 ) µ p4µ rotational breaking in every direction-dependent
correlator—both D4 schemes preserve exact O(a2 ) SO(4) rotational isotropy across all flowed
observables. Conversely, an honest computational-cost accounting at equal site density notes that
D4 stores 3× more links per site (12 vs. 4), evaluates 32 K3 triangles (and 72 Ptet 4-cycles for
Cure II) per site versus 6 plaquettes on Z4 , and requires a 2.12× smaller explicit RK3 step size
(Corollary 3.2); thus D4 trades higher per-step floating-point operations for elimination of O(a2 )
rotational breaking and 4×–8× smaller O(a4 /t2 ) artifacts at fixed site density.

5

Non-Abelian Splitting: Exact Z2 False-Vacuum Phase Boundary
and Live 4D SU(2) RK3 Simulations

5.1

Exact Z2 False-Vacuum Phase Transition at wK3 = 1/2 and Opposite-Edge
Descent Witness

Although Theorem 2.1 proves that K3 , Ptet , and every Cure II action share the identical quadratic
flow operator around Ue ≡ +I, their global non-Abelian energy landscapes diverge sharply at the
uniform center-flipped configuration Ue ≡ −I ∈ SU(2).
Theorem 5.1 (Non-Abelian Z2 False-Vacuum Phase Boundary). Consider any SU(2) Cure II
gradient flow generated by Sα,β = αSK3 + βSPtet with α + 3β > 0 and K3 tree-level fraction
wK3 := α/(α + 3β). At the uniform Z2 configuration Ue ≡ −I:
1. Every 4-link Petrie holonomy satisfies UP = (−I)4 = +I (SPtet = 0), while every 3-link triangle
holonomy satisfies UT = (−I)3 = −I (maximal SK3 ); hence Ue ≡ −I is an exact stationary
point (∇Sα,β = 0) of every Cure II flow.
8


Table 1: Equal-site-density (Vcell = a4eff = 1) 4D Brillouin-zone benchmark (M = 32, 1,048,576
points) of R(t) = t2 ⟨E(t)⟩tree /t2 ⟨E(t)⟩cont comparing six Z4 baselines (Wilson and Ramos–Sint [4]
Symanzik–Zeuthen) against four D4 Cure II nearest-neighbor observables, plus the 8-mode optical trace ∆opt (t). All entries are regenerated directly by src/verify_4d_rk3_and_bz.py and
src/verify_zero_float.py.
Scheme

C2

C4

t=0.50

t=1.00

t=1.50

t=2.00

t=3.00

1×2? O(a2 ) SO(4)?

Z4 (W,W,plaq)
Z4 (W,W,clov)
Z4 (W,W,shift)
Z4 (W,W, 41 + 43 )
Z4 (S,Z,Sym) [4]
Z4 (S,Z,clov) [4]

+ 18
1
− 24
0
0
0
− 92

3
+ 128
1
− 512
3
+ 256
9
+ 2048
+0.0260†
+0.0661†

1.43050
0.90529
1.07785
1.03659
1.11157
0.71073

1.15978
0.95620
1.01648
1.00710
1.02471
0.82664

1.09638
0.97129
1.00628
1.00256
1.01086
0.87573

1.06935
0.97864
1.00333
1.00132
1.00615
0.90303

1.04454
0.98585
1.00141
1.00053
1.00277
0.93255

No
No
No
No
Yes
Yes

No
No
No
No
Tree
No

19
D4 (plaq, raw)
+ 121√2 + 3456
5
√
D4 (clov)
− 36 2 +0.0020†
5
3
D4 ( 8 + 8 imp)
0
+0.0042†
5
D4 (plaq+shift)
0
+ 1728

1.15286
0.81136
1.02480
1.01791

1.06546
0.90376
1.00482
1.00338

1.04201
0.93540
1.00203
1.00141

1.03095
0.95139
1.00111
1.00077

1.02028
0.96748
1.00048
1.00034

No
No
No
No

Yes
Yes
Yes
Yes

D4 8-mode optical trace ∆opt (t)

9.55×10−6 2.08×10−11 5.40×10−17 1.54×10−22 1.49×10−33

—

—

†

Extracted from constrained-C2 M = 32 asymptotic fit over t ∈ {1.5, 2.0, 2.5, 3.0} in
artifacts/cycle6_live_results.json; all fractional entries are exact symbolic SymPy rationals certified in
cert_07–cert_08.

2. Writing Ue = −I exp(iAe ), the quadratic Hessian around Ue ≡ −I is
(U ≡−I)

Hα,β

(p) = (−α + 3β) HK3 (p) = (α + 3β)(1 − 2wK3 ) HK3 (p),

∀ p ∈ BZ(D4∗ ).

(25)

3. Consequently, Ue ≡ −I is a strictly metastable local attractor of the gradient flow if and only
if wK3 < 12 (α < 3β), and is quadratically unstable across all nonzero modes (11 modes for
p∈
/ D4∗ and 8 optical modes for p ∈ D4∗ ) if and only if wK3 > 12 (α > 3β).
4. At the critical point wK3 = 12 (α = 3β > 0), the quadratic Hessian vanishes identically while
the configuration Ue ≡ −I remains strictly unstable non-perturbatively: perturbing any two
vertex-disjoint opposite edges e1 , e2 of a single K4 tetrahedron by the same Abelian angle ϵ
(Ue1 = Ue2 = −eiϵσ3 , all other links −I) lowers the exact non-Abelian action by
∆S3β,β (ϵ) = −2β (1 − cos ϵ)2 < 0

∀ϵ ∈
/ 2πZ.

(26)

Proof. Expanding 1 − 12 Tr UT = 1 + cos |ϕT | = 2 − 21 |ϕT |2 + O(ϕ4 ) flips the sign of the K3 Hessian to
−HK3 (p), whereas 1 − 12 Tr UP = 1 − cos |ϕP | = + 12 |ϕP |2 + O(ϕ4 ) preserves +HPtet (p) = +3 HK3 (p)
by Theorem 2.1, proving (25) and items 1–3. At α = 3β, on any single K4 tetrahedron the
Abelian quartic difference obeys the exact Newton–Bianchi identity (T04 + T14 + T24 + T34 ) − (P14 +
P24 + P34 ) = −12 T0 T1 T2 T3 (Lean Theorem k4_quartic_newton_identity), which is indefinite
(negative when T0 T1 T2 T3 > 0). To obtain a global non-perturbative descent curve free of Baker–
Campbell–Hausdorff commutator obstructions, fix the two opposite edges e1 = (0, (1, 1, 0, 0)) and
e2 = ((1, 0, 1, 0), (0, 1, 1, 0)) of the canonical K4 tetrahedron and set Ue1 = Ue2 = −eiϵσ3 with
all other links equal to −I (an Abelian U(1) ⊂ SU(2) curve). Because e1 , e2 are vertex-disjoint,
they share zero K3 triangles, touching 8 + 8 = 16 disjoint K3 triangles (each with |winding| = 1,
shifting SK3 by cos ϵ − 1). Each edge lies in 12 × 2 = 24 Petrie 4-cycles, and the two edges
co-occur in exactly 2 Petrie 4-cycles inside their shared K4 : one with net winding 0 and one
with net winding ±2, leaving 22 + 22 = 44 single-edge Petrie cycles with |winding| = 1 (verified
directly on the 4D D4 complex in Lean Theorem d4_opposite_edge_nonperturbative_descent
and Certificate cert_10). Summing all 62 affected loops gives the exact non-perturbative action
drop
∆S3β,β (ϵ) = β 3 · 16 (cos ϵ − 1) + 44 (1 − cos ϵ) + (1 − cos 2ϵ) = −2β (1 − cos ϵ)2 < 0,


where we used cos 2ϵ = 2 cos2 ϵ − 1, completing the proof.
9

(27)


(a) Tree-Level Flow Energy Density (M = 32 BZ)

(b) Discretization Error & Exponential Optical Decay
100

Continuum limit (1.0)

1.8

R(t) = t 2⟨E(t)⟩tree/t 2⟨E(t)⟩cont

ℤ 4 Wilson + clover (C2 = −1/24)
ℤ 4 Symanzik + Zeuthen (S,Z,S)

1.6

D4 raw plaq (C2 = +1/(12√ 2 ))
D4 convex 58 Eplaq + 38 Eclov (C2 = 0)
D4 plaq + shift τ0 =

1.4

1
(C2 = 0)
24√ 2

1.2

1.0

|R(t) − 1| and optical contribution

ℤ 4 Wilson + plaq (C2 = +1/8)

10−2
10−4
10−6
10−8
10−10
10

−12

10−14

ℤ 4 Wilson + plaq (O(a 2/t))
ℤ 4 Symanzik + Zeuthen (O(a 4/t 2))
ℤ 4 plaq + shift (C4 = 3/256)
ℤ 4 14 Eplaq + 34 Eclov
D4 convex 58 + 38 (5.1 × < Zeuthen)
D4 shift τ0 (7.3 × < Zeuthen)
√

2

D4 8 optical modes (e −36 2 t/aeff )

0.8
0.5

1.0

1.5

2.0

2.5

3.0

3.5

10−16

4.0

2
4
Flow time t/aeff
(equal site density Vcell = aeff
= 1)

0.5

1.0

1.5

2.0

2.5

3.0

3.5

4.0

2
Flow time t/aeff

Figure 2: (a) Equal-site-density (Vcell = a4eff = 1) tree-level R(t) = t2 ⟨E(t)⟩tree /t2 ⟨E(t)⟩cont on the
M = 32 Brillouin zone. (b) Log-scale discretization error |R(t) − 1| demonstrating 5.1× (D4 convex
5
3
1√
4
8 Eplaq + 8 Eclov ) and 7.3× (D4 scalar shift τ0 = 24 2 ) reduction relative to Z Symanzik–Zeuthen
(S,Z,S), alongside super-exponential decay of the 8 optical link modes below 10−16 by t = 1.5 a2eff .

5.2

Live 4D Non-Abelian SU(2) Lüscher RK3 Simulations on TD4 4

We implemented a 100% link-driven 4D non-Abelian SU(2) quaternion Lüscher RK3 integrator
(src/verify_4d_rk3_and_bz.py, writing all outputs to artifacts/cycle6_live_results.json)
on TD4 4 (L = 4, 128 sites, 1,536 SU(2) links, 4,096 K3 triangles, 9,216 Ptet 4-cycles) and TZ44 (L = 4,
256 sites, 1,024 links), using Pauli-quaternion coordinates U = exp(i⃗z · ⃗σ ) (Tr(σa σb ) = 2δab ). Exact
Lie-algebra gradients match central finite differences on Haar-random SU(2) fields to 4.48×10−9 (K3 )
and 1.43 × 10−7 (Ptet ), and live tree-level duality gives ∥∇SPtet − 3∇SK3 ∥/∥∇SPtet ∥ = 6.21 × 10−6
at ∥A∥ ∼ 10−5 . Four live non-Abelian tests confirm every theoretical prediction:
1. Optical-stiffness RK3 CFL cliff (Figure 1b): Initializing the exact M ∗ = (π, π, 0, 0) optical
eigenmode
(10) with amplitude 10−3 yields live Rayleigh quotient λeff = 33.941103 a−2
eff (exact
√
24 2 = 33.941125). After 30 RK3 steps, S(30∆t)/S(0) equals 0.000 at ∆t = 0.055, 9.27 × 10−4
at ∆t = 0.072, 0.897 at ∆t = 0.074, jumps abruptly to 24.55 at ∆t = 0.075, and explodes to
4.86 × 105 at ∆t = 0.100 (where Z4 decays cleanly to 0.000, its cliff lying between 0.156 and
0.159).
2. Sharp Z2 false-vacuum transition at wK3 = 12 (Figure 3a): Starting from Ue = −I exp(0.05 ηe )
and flowing 80–140 RK3 steps (∆t = 0.05 a2eff ), ⟨ 12 Tr UK3 ⟩ stays locked at −1.0000 for wK3 ∈
{0.00, 0.20, 0.40, 0.48} and jumps to ≥ +0.9996 (+1.0000 for wK3 ∈ {0.50, 0.52, 0.60, 0.70}
and +0.9996 at wK3 = 1.00). Testing three independent random seeds (101, 202, 303) at
wK3 ∈ {0.48, 0.50, 0.52} reproduces the identical transition in 3/3 seeds (≤ −0.99997 at 0.48 vs.
≥ +0.99998 at 0.50 and 0.52).
3. Haar-random hot-field basin of attraction: Flowing n = 12 independent Haar-uniform hot
SU(2) configurations for 50 RK3 steps (t = 2.5 a2eff , ∆t = 0.05 a2eff ), both flows maintain strict
monotonic action descent across all 600 RK3 transitions (max ∆S = −0.891 < 0 for pure Ptet ,
max ∆S = −0.169 < 0 for Cure II). Pure Ptet flow (wK3 = 0) collapses into the unphysical Z2
false vacuum (⟨ 12 Tr UK3 ⟩ < 0) in 8/12 (66.7%, 95% Clopper–Pearson CI [34.9%, 90.1%])
of trials, whereas supercritical Cure II (wK3 = 0.70) collapses in 0/12 (0.0%, 95% upper
bound 26.5%; two-sided Fisher exact p = 0.0013).
4. Cooling a rough gauge-transformed Q = +2 Abelian-embedded torus bundle (Figure 3b): On
untwisted T 4 , an Abelian-embedded U(1) ⊂ SU(2) constant-curvature bundle E = L ⊕ L−1
2π
with c1 (L) = ω01 + ω23 (F01 = F23 = L
2 σ3 , zero ’t Hooft twist [9]; recall that no regular
10


(a) Exact Non-Abelian ℤ2 False-Vacuum Transition

(b) Cooling Rough Gauge-Transformed Q = +2 Bundle

0.0

−0.5

Metastable false-vacuum regime (wK3 < 1/2)
False-vacuum-free regime (wK3 ≥ 1/2)
Exact boundary wK3 = 1/2 (α = 3β)
Final ⟨ 12 Tr UK3 ⟩

−1.0

2.0
2.0

1.8

T

Hot Haar-random basin (12 trials, 50 steps):
Pure Ptet (wK3 = 0): 8/12 trapped at −I
Cure II (wK3 = 0.7): 0/12 trapped

0.5

2.2

Final ⟨ 12 Tr UPtet ⟩

1.6

max θT(t) (rad)

1.5

T

Cycle #5 admissibility bound θK < 0.54

1.4

Clover Qlog (t) (exact log UT)
Clover Qsin (t) (Im UT)

1.0

1.2
1.0

0.5

0.8
0.6

Topological charge Q(U(t)) (target Q = +2)

1.0

Maximum K3 holonomy angle max θT (rad)

Post-flow plaquette trace (from Ue ≈ − I)

2.5

0.0
0.0

0.2

0.4

0.6

0.8

1.0

0.00

Cure II K3 tree-level fraction wK3 = α/(α + 3β)

0.25

0.50

0.75

1.00

1.25

1.50

1.75

2.00

2
Supercritical Cure II RK3 flow time t/aeff
(wK3 = 0.70, Δt = 0.05)

Figure 3: (a) Live 4D SU(2) verification of Theorem 5.1: post-flow ⟨ 12 Tr UK3 ⟩ starting near Ue ≡ −I
jumps sharply from −1.000 to +1.000 at wK3 = 12 (confirmed across 3 independent random seeds),
corroborated by the 12-trial 50-step Haar-random basin test (8/12 false-vacuum captures for pure
Ptet vs. 0/12 for Cure II, Fisher p = 0.0013). (b) Supercritical Cure II RK3 cooling (wK3 = 0.70,
∆t = 0.05 a2eff ) of a rough gauge-transformed Q = +2 Abelian-embedded constant-curvature torus
bundle: maxT θT plunges from 2.476 rad into the certified θK < 0.54 rad window by t = 0.15 a2eff
while Qlog recovers from +1.303 to +1.985 (exact clean value +2.00000000).
self-dual untwisted
Q = 1R SU(2) instanton exists on T 4 [10]) carries exact second Chern
R
number Q = − c2 (E) = c1 (L)2 = +2, with continuum action SYM = 16π 2 corresponding
to SK3 ≈ 8π 2 = 78.96. In our Pauli-quaternion convention Tr(σa σb ) = 2δab , the Chern–Weil
P
int (F
⃗01 · F⃗23 − F⃗02 · F⃗13 + F⃗03 · F⃗12 ), yielding Qlog = +2.00000000
integral is Q = 2π1 2 x Vcell
π
(Qsin = +1.974430), maxT θT = 16
= 0.19635 rad, and SK3 = 78.7035 on the clean bundle.
Applying a random non-Abelian SU(2) gauge transformation g(x) and injecting rough nonAbelian UV noise (σ = 0.32 rad per link) drives maxT θT to 2.4755 rad (4.6× above the certified
θK < 0.54 rad bound of [16]) and distorts Qlog to +1.3033. Under supercritical Cure II RK3
flow (wK3 = 0.70, ∆t = 0.05 a2eff ), maxT θT plunges below 0.54 rad in 3 steps (t = 0.15 a2eff :
maxT θT = 0.4724 rad, Qlog = +1.9259) and reaches a smooth Q ≈ +2 plateau around t = 0.90–
1.00 a2eff (maxT θT = 0.2045 rad, SK3 = 78.616, Qlog = +1.9848). Transparently, at later flow
times (t = 1.00 → 2.00 a2eff ) SK3 slowly decreases below the clean value (78.616 → 78.530),
Qlog drifts mildly (+1.9848 → +1.9805), and maxT θT decreases to a minimum 0.20425 rad at
t = 1.20 a2eff before rising slightly to 0.2057 rad at t = 2.00 a2eff , reflecting the standard O(a2 )
lattice-artifact drift of plaquette gradient flows on coarse L = 4 tori while staying well inside
the certified θK < 0.54 rad Phillips–Stone sector [8, 16].

6

Formal Verification Provenance, Reproducibility, and Scope

To maintain strict 1:1 transparency between machine-checked formal proofs, exact zero-float
symbolic computations, and floating-point numerical validations, Table 2 summarizes the exact
verification layer for every claim in this paper. The standalone zero-dependency Lean 4.36.0 module
D4YangMillsGradientFlowAndDuality.lean (SHA-256: 01087ab96463999526a79928aeb19439
4f40db6a7567614ffeaf843cdbc7cafc) compiles with zero errors, zero warnings, zero sorry,
zero native_decide, and standard axioms only (propext, Classical.choice, Quot.sound),
audited via AuditAxioms.lean. Independently, src/verify_zero_float.py passes an AST
self-audit confirming zero float literals or floating-point module imports and certifies all 10
exact rational/Laurent-polynomial certificates (11/11 pytest passing), while src/verify_4d_

11


Table 2: Exact 1:1 verification provenance separating machine-checked Lean 4.36.0 theorems (12
substantive theorems, zero arithmetic facades), AST-audited zero-float SymPy certificates (cert_01–
cert_10), and live floating-point 4D simulations.
Result in Manuscript

Q

K4 Bianchi–Petrie, Hodge, local bound ≤ 4, quartic −12 Ti
D4 counts (12, 32, 24, 72), 3×/8×/12× incidences, E T E = 6I4
Loop-derived HPtet (0) = 3HK3 (0), HK3 (0)2 = 12HK3 (0), gap 12
Loop-derived Z[i] Hodge identity & sharpness HK3 (p∗ )v ∗ = 16v ∗
All-momentum HPtet (p) ≡ 3HK3 (p) & HK3 (p) + Hgrad (p) ≡ 16I12
W (F4 ) deg-2/4 isotropy & 3-block triality orthogonality
RK3 cubic factorization, root bracket 2.512
P < zRK3 < 2.513, CFL cliff
96-triangle clover bivector orthogonality
Aµν Aαβ = 12δ
1
Full 4-var Schur c4 /c2 = − 36
, clover − 14 , polarized O(p6 ) c6
Exact 4D Gaussian-moment C2 , C4 rationals & convex 58 + 38
Opposite-edge (16, 44, 1, 1) counts & ∆S3β,β = −2β(1 − cos ϵ)2
M = 32 BZ benchmark (Table 1) & live 4D SU(2) RK3 (L = 4)

Verification Layer

Exact Artifact / Theorem Name

Lean 4.36.0 + Zero-Float
Lean 4.36.0 + Zero-Float
Lean 4.36.0 + Zero-Float
Lean 4.36.0 + Zero-Float
Zero-Float Laurent SymPy
Lean 4.36.0
Lean 4.36.0 + Zero-Float
Lean 4.36.0 + Zero-Float
Zero-Float SymPy
Zero-Float SymPy
Lean 4.36.0 + Zero-Float
Floating-Point Python

Thms 1–4 (k4_*) + cert_02
Thm 5 + cert_03
Thm 6 + cert_05
Thm 7 + cert_04
cert_04 (all 144 entries ∀p)
Thms 8–9
Thm 10 + cert_09
Thm 12 + cert_03
cert_06 (symbolic p0 , p1 , p2 , p3 )
cert_07, cert_08
Thm 11 + cert_10
src/verify_4d_rk3_and_bz.py

rk3_and_bz.py and src/make_figures.py regenerate every numerical entry of Table 1, every live
check of Section 5, and Figures 1–3.
Remark 6.1 (Explicit Scope and Open Directions). Our perturbative analysis (C2 , C4 , and
Table 1) is strictly at tree level (O(g02 ) in t2 ⟨E(t)⟩); extending the D4 gradient flow to one-loop
O(g04 ) matching (where K3 and Ptet split via quartic vertices despite Theorem 2.1) and measuring
non-perturbative t0 /a2eff scaling on large-volume SU(3) ensembles remain open directions. Likewise,
our live non-Abelian simulations use SU(2) on L = 4 (128 sites); for general SU(N ), Z(SU(N )) = ZN
produces z 4 = 1, z 3 =
̸ 1 false vacua of pure Ptet whenever 2 | N (z = −1) or 4 | N , whereas for
odd N (notably SU(3) with ω = e2πi/3 ), ω 3 = 1 makes Ue ≡ ωI a false vacuum of pure K3 while
ω 4 = ω flips the Ptet Hessian to − 21 HPtet = − 32 HK3 , reversing the roles of K3 and Ptet —an N -parity
phenomenon slated for dedicated future study.

References
[1] M. Lüscher, “Properties and uses of the Wilson flow in lattice QCD,” JHEP 08 (2010) 071
[arXiv:1006.4518].
[2] S. Borsányi et al., “High-precision scale setting in lattice QCD,” JHEP 09 (2012) 010
[arXiv:1203.4469].
[3] Z. Fodor, K. Holland, J. Kuti, S. Mondal, D. Nogradi, and C. H. Wong, “The lattice gradient
flow at tree-level and its improvement,” JHEP 09 (2014) 018 [arXiv:1406.0827].
[4] A. Ramos and S. Sint, “Symanzik improvement of the gradient flow in lattice gauge theories,”
Eur. Phys. J. C 76 (2016) 15 [arXiv:1508.05552].
[5] M. Lüscher and P. Weisz, “On-shell improved lattice gauge theories,” Comm. Math. Phys. 97
(1985) 59.
[6] W. Celmaster, “Gauge theories on the body-centered hypercubic lattice,” Phys. Rev. D 26
(1982) 2955.
[7] H. Neuberger, “Vector-like gauge theories on the F4 lattice,” Phys. Lett. B 199 (1987) 536.
[8] A. Phillips and D. Stone, “Lattice gauge fields, principal bundles and the calculation of
topological charge,” Comm. Math. Phys. 103 (1986) 599.
[9] G. ’t Hooft, “A property of electric and magnetic flux in non-Abelian gauge theories,” Nucl.
Phys. B 153 (1979) 141.
12


[10] P. J. Braam and P. van Baal, “Nahm’s transformation for instantons,” Comm. Math. Phys.
122 (1989) 267.
[11] T. Kato, Perturbation Theory for Linear Operators, Springer-Verlag, Berlin (1966).
[12] L. Eriksson, “Exact Triality-Invariant Symanzik O(a2 ) Dichotomy for 4D D4 Lattice Yang–
Mills,” AIRR.SCIENCE ARR-2026-4QXBFER5338X7V5N (2026).
[13] L. Eriksson, “Petrie-Cycle Symanzik Improvement for 4D D4 Lattice Yang–Mills,”
AIRR.SCIENCE ARR-2026-58SZXJ9RTC8KW88Z (2026).
[14] L. Eriksson, “Vacuum Rigidity and Z2 Obstruction of the Tetrahedral Petrie Action on D4 ,”
AIRR.SCIENCE ARR-2026-4E0Z96CF2294DSQJ (2026).
[15] L. Eriksson, “RP2 Kotecký–Preiss Cluster Convergence for 4D D4 Lattice Yang–Mills,”
AIRR.SCIENCE ARR-2026-4J58MGMZPX8F9AQ0 (2026).
[16] L. Eriksson, “Combinatorial Topological Admissibility and Geodesic-Cone Chern-Number
Bootstrap on the 4D D4 Lattice,” AIRR.SCIENCE ARR-2026-60RBETQ7DM9Y3TP6 (2026).

13
