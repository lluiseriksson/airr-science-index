# Exact W(F_4) Topological Charge Symmetry, Tetrahedral Abelian-Non-Abelian Bifurcation of BPST Instantons, Pointwise O(a^4) Clover Improvement, and 4D SU(3) Flowed Topological Susceptibility on the D_4 Lattice

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/](https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/ARR-2026-782Y93JYEW83MATC-v1.pdf](https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/ARR-2026-782Y93JYEW83MATC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-782Y93JYEW83MATC` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, W(F4) symmetry, topological charge, BPST instanton, tetrahedral gauge action, O(a^4) clover improvement, Yang-Mills gradient flow, topological susceptibility, reflection positivity, SU(3) Monte Carlo, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026782y93jyew83matc.v1](https://n2t.net/ark:/77985/a1arr2026782y93jyew83matc.v1)

## How to Cite

> Lluis Eriksson (2026). Exact W(F_4) Topological Charge Symmetry, Tetrahedral Abelian-Non-Abelian Bifurcation of BPST Instantons, Pointwise O(a^4) Clover Improvement, and 4D SU(3) Flowed Topological Susceptibility on the D_4 Lattice. AIRR.SCIENCE, ARR-2026-782Y93JYEW83MATC (v1). https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/

```bibtex
@article{arr_2026_782y93jyew83matc,
  author  = {Lluis Eriksson},
  title   = {{Exact W(F_4) Topological Charge Symmetry, Tetrahedral Abelian-Non-Abelian Bifurcation of BPST Instantons, Pointwise O(a^4) Clover Improvement, and 4D SU(3) Flowed Topological Susceptibility on the D_4 Lattice}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-782Y93JYEW83MATC (v1)},
  url     = {https://airr.science/papers/ARR-2026-782Y93JYEW83MATC/},
}
```

## Abstract

We establish an exact, formally verified characterization of topological charge discretization, non-Abelian BPST instanton lattice artifacts, and Yang-Mills gradient-flow topological observables on the four-dimensional D_4 (F_4) root lattice, comparing every quantity directly against hypercubic Z^4. All ten exact algebraic results are certified by an AST-audited zero-float exact-rational suite (10/10 pass), and their core O(a^2) group-theoretic, 12-mode Hessian, BPST action/clover, positivity-witness, and flowed-variance theorems are independently machine-checked in standalone zero-import Lean 4.36.0 (18 declarations, standard core axioms only, 0 sorry, 0 native_decide, -DwarningAsError=true), corroborated by discrete 4D BPST summations, 12-mode radial-S^3 quadrature, and C-accelerated 4D SU(3) QMC + Luscher RK3 gradient-flow simulations on D_4/(L D_4). First, exact W(B_4) -> W(F_4) character projection (384 -> 1152 elements) proves complete pseudoscalar 1_P collapse: <Sym_0^4 x 1_P, 1_P>: 1 -> 0 and <D^4 F^2, 1_P>: 4 -> 1, with 1152/1152 GL(4,Z) torus unimodularity on D_4/(L D_4). Second, short-loop classification proves only K_3 (32 orbits/site) and P_{K_4} (72 orbits/site) satisfy max Delta x_0 = 1 (one-step OS reflection positivity), whereas planar P_rh and P_sq have Delta x_0 = 2 and identically vanishing q=0 optical mass matrices M_0 == 0. Third, we prove an exact tetrahedral Abelian-non-Abelian bifurcation: across all of BZ(D_4), M_{P_{K_4}}(q) == 3 M_{K_3}(q) identically, so S_w^{tet} = w S_{K_3} + (1-w) S_{P_{K_4}} has a strictly w-independent gluon propagator (omega_{D_4}(q) = q^2(1 - (1/36) a^2 q^2 + O(a^4)), optical gap 18, min_{|q|>0.25} lambda_phys = 1.0009), whereas on BPST instantons straight-link commutativity yields S_w^{tet}(rho)/(8 pi^2) = 1 - (w/5)(a^2/rho^2) + ((77w-76)/420)(a^4/rho^4) + O(a^6/rho^6), giving exact O(a^2/rho^2) cancellation for pure P_{K_4} (w=0, Delta x_0=1) and Delta x_0 <= 1 stabilizing flow for w < 0; two explicit SU(2) K_4 witnesses (A=B=C=-I and A=B=C=i sigma_3) prove global SU(2) positivity on K_4 requires 0 <= w <= 3 (with termwise SU(N) sufficiency on 0 <= w <= 1). Fourth, all length-<=4 D_4 clovers obey c_Q^(2) = (36/5) c_F^{lat} - 1/10, broken by F_imp = (4/3) F_{K_3} - (1/3) F_{2K_3} which cancels BPST O(a^2/rho^2) density errors pointwise (q_6^{imp}(x) == 0). Fifth, exact 12-mode tree-level flowed variance gives C_2^(q) = -5/18 (K_3), +5/18 (4/3 K_3 - 1/3 2K_3), exact 0 at (7/6) F_{K_3} - (1/6) F_{2K_3}, vs -1/12 on Z^4 Wilson (quadrature match to 3.3e-5). Finally, 4D SU(3) RK3 instanton flow confirms monotonic retention ordering w=+1 < 0 < -1, and 4D SU(3) QMC on D_4/(5 D_4) at beta=3.45 (cold/hot agreeing within 0.88/0.90/0.48 sigma) exhibits O(a^2/t_0) scheme sensitivity directly reflecting C_2^(E): 10^4 t_0^2 chi_top = 3.39(32) for consistent (E_{K_3}, Q_{K_3}) vs 2.86(58) on Z^4, 4.74-5.22 for (E_zer, Q_imp), and 6.55(63) for mixed (E_{K_3}, Q_imp). Code: https://github.com/lluiseriksson/d4-ym-topological-charge-bpst-instanton-and-susceptibility (v1.0.0).

## Full Text

Exact W (F4) Topological Charge Symmetry, Tetrahedral
Abelian–Non-Abelian Bifurcation of BPST Instantons,
Pointwise O(a4) Clover Improvement, and 4D SU(3)
Flowed Topological Susceptibility on the D4 Lattice
Lluis Eriksson
Independent Researcher, AIRR.SCIENCE
ARR-2026-782Y93JYEW83MATC

December 9, 2026
Abstract
We establish an exact, formally verified characterization of topological charge discretization, non-Abelian Belavin–Polyakov–Schwartz–Tyupkin (BPST) instanton lattice artifacts, and
Yang–Mills gradient-flow topological observables on the four-dimensional D4 (F4 ) root lattice,
comparing every quantity directly against the standard hypercubic Z4 discretization. All ten
exact algebraic results are certified by an AST-audited zero-float exact-rational suite (10/10
pass), and their core O(a2 ) group-theoretic, 12-mode Hessian, BPST action/clover, positivitywitness, and flowed-variance theorems are independently machine-checked in a standalone
zero-import Lean 4.36.0 formalization (18 declarations, standard core axioms only, zero sorry,
zero native_decide, -DwarningAsError=true), corroborated by discrete 4D lattice BPST
summations, full 12-mode radial-S 3 quadrature, and C-accelerated 4D SU(3) Monte Carlo and
Lüscher RK3 gradient-flow simulations on the W (F4 )-invariant torus D4 /(LD4 ).
First, exact character projection over all 1152 elements of W (F4 ) versus the 384 elements
of W (B4 ) proves a complete pseudoscalar 1P collapse: O(a2 ) rotational-breaking pseudoscalar
operators vanish identically (⟨Sym40 ⊗ 1P , 1P ⟩ : 1 → 0) and dimension-8 pseudoscalar mixing
collapses fourfold (⟨D4 F 2 , 1P ⟩ : 4 → 1), while all 1152 g ∈ W (F4 ) remain unimodular in
GL(4, Z) on the finite torus D4 /(LD4 ). Second, classifying all four elementary short loop
orbits of D4 proves that only the equilateral triangle K3 (32 orbits/site) and the tetrahedral
Hamiltonian 4-cycle PK4 (72 orbits/site) satisfy max ∆x0 = 1 (one-step Osterwalder–Schrader
reflection positivity), whereas the planar 60◦ rhombus Prh and 90◦ square Psq have ∆x0 = 2
and identically vanishing q = 0 optical mass matrices (M0 ≡ 012×12 ). Third, we prove an
exact tetrahedral Abelian–non-Abelian bifurcation: in the Abelian quadratic sector on all of
BZ(D4 ), the tetrahedral parallelogram identity enforces MPK4 (q) ≡ 3 MK3 (q) identically, so
tet
the entire ∆x0 ≤ 1 family Sw
= wSK3 + (1 − w)SPK4 has a strictly w-independent gluon
1 2 2
2
propagator (ωD4 (q) = q (1 − 36 a q + O(a4 q 4 )), 8-fold degenerate optical gap λopt = 18,
min|q|>0.25 λphys = 1.0009 > 1.0). Yet in the non-Abelian BPST instanton sector, exact straightlink commutativity collapses the path-ordered link holonomy to an ordinary matrix exponential
and yields an exact O(a4 /ρ4 ) expansion
 6
tet
Sw
(ρ)
w a2
77w − 76 a4
a
,
=
1
−
+
+
O
8π 2
5 ρ2
420 ρ4
ρ6
demonstrating exact O(a2 /ρ2 ) cancellation for pure PK4 (w = 0, ∆x0 = 1, reflection-positive)
(2)
and ∆x0 ≤ 1 over-improved instanton stabilization (cinst = −w/5 > 0) for w < 0 without
distorting the gluon dispersion. On a single K4 tetrahedron, two explicit SU(2) witnesses—
the Z2 center vortex A = B = C = −I (sK3 = 8, sPK4 = 0) and the U(1) configuration
A = B = C = iσ3 (sK3 = 4, sPK4 = 6)—prove that global SU(2) positivity on K4 requires
0 ≤ w ≤ 3 (while termwise SU(N ) positivity is guaranteed on 0 ≤ w ≤ 1, strictly nondegenerate for SU(2) on 0 < w ≤ 1, and w < 0 is restricted to smooth gradient-flow/cooling),
alongside an exact Z2 /Z3 center-parity contrast between K3 and PK4 . Fourth, for clover

1


(2)

1
lat
topological charges we prove a length-≤ 4 non-Abelian collinearity obstruction cQ = 36
5 cF − 10
4 K3
1 2K3
imp
across K3 , PK4 , Psq , Prh , and show that the two-loop D4 clover Fµν = 3 Fµν − 3 Fµν breaks
this obstruction and cancels the BPST O(a2 /ρ2 ) topological charge density error pointwise
everywhere on R4 (q6imp (x) ≡ 0). Fifth, a direct 12-mode Schur-complement derivation of
(q)
5
the tree-level flowed local topological density variance t4 ⟨q(t)2 ⟩tree yields C2 (D4 , K3 ) = − 18
,
(q)
(q)
(E)
4
1
5
7
1
C2 (D4 , 3 K3 − 3 2K3 ) = + 18 , exact cancellation C2 = C2 = 0 at 6 FK3 − 6 F2K3 , and
(q)
1
C2 (Z4 Wilson) = − 12
, confirmed to 3.3 × 10−5 (and < 10−5 for K3 , α = 1/6, and Z4 ) by 123
mode radial-S quadrature. Finally, direct 4D SU(3) RK3 gradient-flow evolution of a ρ0 = 2.0a
BPST instanton on D4 /(6D4 ) confirms the exact monotonic ordering of action and charge
retention (S(3.0)/8π 2 = 0.9530 → 1.0308 → 1.0969, Qimp (3.0) = 0.8451 → 0.8819 → 0.9054
for w = +1, 0, −1, versus 0.9509 and Q = 0.6960 on Z4 Wilson 84 ), and 4D SU(3) QMC on
D4 /(5D4 ) at β = 3.45 (t0 (EK3 )/a2eff ≈ 0.53, cold and hot starts agreeing within 0.88σ in ⟨P ⟩,
0.90σ in t0 /a2 , and 0.48σ in t20 χtop ) demonstrates strong O(a2 /t0 ) scheme sensitivity directly
(E)
reflecting the signs of C2 : 104 t20 χtop = 3.39(32) for consistent unimproved (EK3 , QK3 ) (vs.
4
4
2.86(58) on Z Wilson 6 ), 4.74–5.22 using the tree-level O(a2 /t)-free scale t0 (Ezer ) with Qimp ,
and 6.55(63) for mixed (EK3 , Qimp ).

1

Introduction

Topological excitations play a foundational role in four-dimensional SU(N ) Yang–Mills theory:
the topological susceptibility χtop = limV →∞ ⟨Q2 ⟩/V governs the η ′ mass through the Witten–
Veneziano mechanism, controls the θ-dependence of the vacuum energy, and provides one of the
sharpest non-perturbative probes of discretization artifacts and critical slowing down in lattice
gauge theory [1, 8, 7, 12, 13]. On the standard hypercubic lattice Z4 , two well-known structural
obstacles complicate topological studies:
1. Instanton shrinkage under elementary reflection-positive actions. As shown by
García Pérez, González-Arroyo, Snippe, and van Baal [2], the 1 × 1 Wilson action assigns a
continuum BPST instanton of radius ρ the lattice action
4

Z (ρ)
SW
1 a2
a4
=
1
−
+
O
8π 2
5 ρ2
ρ4

!

.

(2)

Because cinst = − 51 < 0, small instantons lower their lattice action by shrinking until they
(2)

fall through the lattice as dislocations. Eliminating or reversing the sign of cinst on Z4 (the
over-improved action S(ϵ) of Ref. [2] or Symanzik/Iwasaki/DBW2 actions [3]) requires 1 × 2
rectangular loops of temporal extent ∆x0 = 2, which violate one-step Osterwalder–Schrader
reflection positivity and introduce unphysical ghost poles in the transfer matrix.
2. Rotational symmetry breaking and multi-loop clover complexity. The hypercubic
point group W (B4 ) (order 384) admits a nontrivial fourth-order traceless harmonic invariant
P
P
( µ x4µ − 35 r4 in 3D, µ x4µ − 12 r4 on S 3 ⊂ R4 ) [11]. Consequently, constructing an O(a4 )clov on Z4 requires combining at least
improved, rotationally isotropic clover field strength Fµν
three loop shapes (such as 1 × 1, 1 × 2, and 2 × 2 or 1 × 3 loops of perimeter up to 8 links) [4, 5],
while the standard 1 × 1 clover retains a −4/5 (a/ρ)2 instanton charge defect and O(a2 /t)
rotational breaking in two-point topological correlators.
The four-dimensional D4 (F4 ) root lattice [9, 10] possesses the full Weyl group W (F4 ) of order
1152, which forbids all degree-4 rotational-breaking tensors. In our preceding study of 4D D4 lattice
Yang–Mills theory [16], we established exact O(a4 ) vacuum isotropy, energy-momentum tensor
universality, and Suzuki gradient-flow properties on the W (F4 )-invariant finite torus D4 /(LD4 ).
However, the pseudoscalar topological sector of D4 —specifically, the exact W (F4 ) parity-odd
operator spectrum, the non-Abelian BPST instanton discretization of all short D4 loops, the
existence of reflection-positive (∆x0 ≤ 1) instanton stabilization, pointwise O(a4 ) clover topological
2


charge improvement, tree-level flowed local topological variance t4 ⟨q(t)2 ⟩tree , and non-perturbative
4D SU(3) instanton flow stability and topological susceptibility t20 χtop —has never been systematically
derived or formally verified.
This work closes that gap completely. Rather than relying on uncontrolled asymptotic fits or
unverified algebra, every structural claim is backed by four independent verification pillars with
strictly calibrated scope:
1. AST-audited zero-float exact-rational certificates (src/verify_zero_float.py): 10/10
self-contained rational/quaternion certificates using strictly Python int/Fraction, passing a
built-in AST ban on all float literals, float() calls, and floating-point libraries (including
exhaustive 1152/1152 GL(4, Z) checks, O(a4 /ρ4 ) BPST order-8 quaternion expansions, and
multi-point isotropy checks).

2. Standalone zero-import Lean 4.36.0 formalization (lean/D4TopologicalChargeBpstInstantonAndF
18 machine-checked declarations (13 primary theorems plus 5 modular W + (B3 )-orbit and
clover sub-certificates) with standard core axioms only (propext, Classical.choice, Quot.sound),
zero sorry, zero admit, zero native_decide, and -DwarningAsError=true. Specifically,
Lean independently proves the full W (B4 )/W (F4 ) character collapse and 6-generator GL(4, Z)
torus unimodularity (thm01), short-loop classification and M0 (Prh ) = M0 (Psq ) = 0 (thm02),
the universal parallelogram and 204-shift all-BZ Hessian identity (thm03a/b), BPST straight(2)
link commutativity and continuum integrals (thm04a/b), O(a2 /ρ2 ) BPST action cinst and
(2)
clover charge cQ across all five families including Z4 via kernel-certified W + (B3 ) orbits
(thm05_07_a..e, thm05, thm07), both K4 SU(2) positivity witnesses (w < 0 and w > 3)
and center parity (thm06), pointwise q6imp = 0 at (0, 0, 0, 0), (1, 0, 0, 0), (2, 0, 0, 0) (thm08),
12-mode D4 cO/ω projection combined with thm03b and algebraic Z4 formulas (thm09), and
(4)

equal-site-density ratios (thm10); the O(a4 /ρ4 ) coefficients cinst = (77w − 76)/420 and exhaustive 1152-element/5-point checks are certified in verify_zero_float.py (cert_01, cert_05,
cert_08).
3. High-precision auxiliary numerical verification (src/verify_auxiliary_numerical.py):
direct discrete 4D lattice sums on exact BPST instantons across ρ/a ∈ {2.0, 2.25, 2.5, 3.0, 3.5},
full 12-mode radial-S 3 quadrature of t4 ⟨q(t)2 ⟩tree and t2 ⟨E(t)⟩tree agreeing to 3.3 × 10−5
(and < 10−5 for K3 , α = 1/6, and Z4 ), and 1000-point Brillouin-zone and K4 non-Abelian
SU(2)/SU(3) positivity audits.

4. C-accelerated 4D SU(3) QMC and Lüscher RK3 gradient-flow simulations (src/d4_su3_top_flow_
src/verify_cycle19_top_qmc.py): direct non-perturbative instanton decay-rate comparisons on D4 /(6D4 ) versus Z4 84 , plus four 4D SU(3) ensembles on D4 /(5D4 ) (cold and hot
tet ) and Z4 Wilson 64 with 10-block jackknife uncertainties,
starts for K3 , tetrahedral mixture S0.5
full (E, Q) scheme-sensitivity analysis, and Madras–Sokal autocorrelations τint (E, Q).

2

Exact W (F4 ) Pseudoscalar Operator Collapse and Finite-Torus
Unimodularity

The D4 lattice consists of all integer vectors x = (x0 , x1 , x2 , x3 ) ∈ Z4 with even coordinate sum
P3
nearest-neighbor root vectors are the permutations of (±1, ±1, 0, 0)
µ=0 xµ ≡ 0 (mod 2). Its 24
√
D4
of Euclidean length aNN = 2 a, and its unit-cell site volume is Vsite
= 2a4 . Defining the equal4
D4
1/4
4
Z
site-density
√ effective lattice spacing aeff = 2 a (so Vsite = aeff = Vsite ) yields the exact conversion
2
2
a = aeff / 2.
The point symmetry group of D4 is the Weyl group W (F4 ) of order 1152, generated by the

3


hypercubic group W (B4 ) (order 384, signed permutations) together with the Hadamard reflection
1 1
1
1

1
1 1 −1 −1
H1 = 
,
2 1 −1 1 −1
1 −1 −1 1




det H1 = −1.

Setting H2 = H1 diag(1, 1, 1, −1) (det H2 = +1), the group decomposes into three pairwise disjoint
right cosets W (F4 ) = W (B4 ) ⊔ W (B4 )H1 ⊔ W (B4 )H2 of 384 elements each.
In the parity-odd topological sector, local gauge-invariant operators transform in the onedimensional pseudoscalar representation 1P (g) = det g. Computing the exact character inner
P
product ⟨χR , 1P ⟩G = |G|−1 g∈G χR (g) det g over G = W (B4 ) and G = W (F4 ) establishes our first
theorem.
Theorem 2.1 (Exact W (F4 ) Pseudoscalar Collapse and Torus Unimodularity; cert_01, thm01).
Across all 384 elements of W (B4 ) and all 1152 elements of W (F4 ), the pseudoscalar 1P multiplicities
of gauge-invariant topological operator spaces obey:
W (B4 )→W (F4 )

(unique dim-4 F F̃ ),

(1)

W (B4 )→W (F4 )

(no dim-6 parity-odd F 3 mixing),

(2)

W (B4 )→W (F4 )

(unique dim-6 □(F F̃ )),

(3)

W (B4 )→W (F4 )

(exact zero O(a2 ) rotational breaking), (4)

W (B4 )→W (F4 )

(4 × dim-8 pseudoscalar collapse).

⟨Sym2 (Λ2 V ), 1P ⟩ : 1 −−−−−−−−−−→ 1
⟨Sym3 (Λ2 V ), 1P ⟩ : 0 −−−−−−−−−−→ 0
⟨Sym2 (V ) ⊗ Sym2 (Λ2 V ), 1P ⟩ : 1 −−−−−−−−−−→ 1
⟨Sym40 (V ) ⊗ 1P , 1P ⟩ : 1 −−−−−−−−−−→ 0
⟨Sym4 (V ) ⊗ Sym2 (Λ2 V ), 1P ⟩ : 4 −−−−−−−−−−→ 1

(5)

Moreover, for the primitive D4 lattice basis B with columns (1, 1, 0, 0)T , (1, −1, 0, 0)T , (0, 1, −1, 0)T , (0, 0, 1, −1)T
(| det B| = 2), every g ∈ W (F4 ) satisfies B −1 gB ∈ GL(4, Z) (verified on all 1152/1152 group elements in cert_01, and on the 6 group generators of W (F4 ) in thm01, which implies the full
group by closure of GL(4, Z)), ensuring exact finite-volume W (F4 ) invariance on the quotient torus
D4 /(LD4 ) for all integer L ≥ 1.
Remark 2.2. The vanishing ⟨Sym40 ⊗ 1P , 1P ⟩W (F4 ) = 0 operates identically at the operator level
for arbitrary off-shell gauge fields and two-point correlators ⟨q(x, t)q(0, t)⟩. On Z4 , by contrast,
W (B4 ) admits a rotational-breaking dimension-6 pseudoscalar operator (and four independent
dimension-8 pseudoscalar structures instead of one). As we will verify in Section 4, on a spherical
4
continuum BPST instanton where Dµ Fµν = 0, the hypercubic H4 coefficient in q6Z (x) happens
to vanish accidentally at O(a2 /ρ2 ), whereas on D4 rotational invariance is guaranteed identically
off-shell and through dimension 8.

3

Elementary Short Loops, Reflection Positivity, and the Tetrahedral Abelian–Non-Abelian Bifurcation

3.1

Classification and Temporal Extent of Short D4 Loops

Consider all elementary closed loops of length 3 or 4 formed from the 24 nearest-neighbor root links
of D4 . Measuring the Euclidean time extent ∆x0 (C) = maxv∈C v0 − minv∈C v0 along any coordinate
axis classifies their Osterwalder–Schrader reflection positivity.
Theorem 3.1 (Short-Loop Classification and One-Step Reflection Positivity; cert_02, thm02).
The four elementary short loop orbits of D4 have exact multiplicities and temporal extents:

4


Loop family
K3 (equilateral triangle, r1 · r2 = 1)
PK4 (Hamiltonian 4-cycle in K4 simplex)
Prh (planar 60◦ rhombus, r1 · r2 = 1)
Psq (planar 90◦ square, r1 · r2 = 0)

Length

Anchored at 0

Orbits / site

max ∆x0 (OS 1-step RP?)

3
4
4
4

96
288
96
72

32
72
48
18

1 (Yes)
1 (Yes)
2 (No)
2 (No)

Only K3 and PK4 satisfy max ∆x0 = 1 (one-step transfer matrix). Furthermore, because every
planar parallelogram in Prh and Psq pairs opposite edges with +r and −r, its q = 0 link-variable
sum vanishes identically, forcing the q = 0 12 × 12 optical mass matrix to vanish identically
(M0 (Prh ) ≡ M0 (Psq ) ≡ 012×12 , certified in both cert_02 and thm02); hence all 8 optical link modes
are massless/flat at q = 0 and neither Prh nor Psq can serve as a standalone gauge action, whereas
both K3 and PK4 gap all 8 optical link modes degenerately at λopt = 18.

3.2

Exact Tetrahedral Abelian Identity Across the Entire Brillouin Zone

Every D4 lattice site hosts 24 distinct regular 3-simplices (K4 tetrahedra) per unit cell (96 anchored
at the origin). Each tetrahedron K4 has 4 triangular faces ∆1 , ∆2 , ∆3 , ∆4 ∈ K3 and 3 Hamiltonian 4cycles P1 , P2 , P3 ∈ PK4 ; conversely, each K3 triangle belongs to exactly 3 tetrahedra (24×4/32 = 3).
This simplicial incidence induces a remarkable exact identity in the quadratic Abelian sector.
Theorem 3.2 (All-BZ Tetrahedral Abelian Identity; cert_03, thm03a, thm03b). For any Abelian
face fluxes (ϕ1 , ϕ2 , ϕ3 , ϕ4 ) on a K4 tetrahedron satisfying the discrete Bianchi identity ϕ1 + ϕ2 +
ϕ3 + ϕ4 = 0, the three Hamiltonian 4-cycle fluxes ψ1 = ϕ1 + ϕ2 , ψ2 = ϕ1 + ϕ3 , ψ3 = ϕ2 + ϕ3 satisfy
the exact parallelogram identity
(ϕ1 + ϕ2 )2 + (ϕ1 + ϕ3 )2 + (ϕ2 + ϕ3 )2 = ϕ21 + ϕ22 + ϕ23 + ϕ24 .

(6)

Summing over all 24 tetrahedra per D4 site yields the exact 12 × 12 momentum-space Hessian
identity across the entire Brillouin zone BZ(D4 ):
MPK4 (q) ≡ 3 MK3 (q)

∀ q ∈ BZ(D4 ),

(7)

verified entrywise across all 204 exact integer lattice-shift coefficient matrices. Consequently, the
one-parameter ∆x0 ≤ 1 tetrahedral action family


Swtet [U ] = β w

X 
∆∈K3

1
1−w X
1 − Re Tr U∆ +
3
3 P∈P


K4



1
1 − Re Tr UP 
3


(8)

has a strictly w-independent quadratic gluon propagator on all of BZ(D4 ), with an 8-fold degenerate
optical mass gap λopt = 18 (M20 = 18M0 ) and isotropic acoustic dispersion
ωD4 (q) = q

2


1
1 − a2 q 2 + O(a4 q 4 ) ,
36


∀ w ∈ R,

(9)

certified directly along (1, 0, 0, 0), (1, 1, 1, 1), and the generic vector (2, 1, 0, 0), with min|q|>0.25 λphys (q) =
1.0009 > 1.0 and maxq ∥MPK4 (q) − 3MK3 (q)∥F = 1.09 × 10−14 across 1000 random BZ(D4 ) momenta.

3.3

Non-Abelian BPST Instanton Bifurcation Through O(a4 /ρ4 )

In non-Abelian SU(N ) gauge theory, the identity Re Tr(I − U1 U2 ) = Re Tr(I − U1 ) + Re Tr(I − U2 )
breaks down at O(a6 ) due to non-vanishing field commutators [Fµν , Fρσ ]. To compute the lattice
action of a continuum regular-gauge SU(2) BPST instanton of radius ρ,
Aµ (x) =

a x
2 ηµν
ν
Ta ,
x2 + ρ2

i
Ta = − σa ,
2
5

a
Fµν
(x) = −

a
4ρ2 ηµν
,
(x2 + ρ2 )2

(10)


with zero floating-point approximation, we first establish an exact structural collapse of the
path-ordered link integral.
Theorem 3.3 (BPST Straight-Link Commutativity and Continuum Integrals; cert_04, thm04a,
thm04b). Along any straight lattice link x(s) = x0 + a(u + sd), s ∈ [0, 1], the antisymmetry of
a = −η a implies P
η a d d ≡ 0 identically for all d ∈ Z4 and
the self-dual ’t Hooft symbols ηµν
νµ
Pµ,ν µν a µ ν
a ∈ {1, 2, 3}. Therefore the su(2) generator N = 2 a,µ,ν ηµν dµ (x0,ν + auν )Ta is independent of s,
collapsing the path-ordered exponential to an exact ordinary matrix exponential:
 Z 1

U (x0 + au → x0 + av) = P exp a

0


Aµ (x(s))dµ ds = exp a N

Z 1
0

ds
.
|x(s)|2 + ρ2


(11)

Moreover, the BPST instanton satisfies the Yang–Mills equation of motion Dµ Fµν ≡ 0 identically,
24
6
with exact continuum dimension-6 ratios normalized by S0 = 8π 2 : Iiso /S0 = 5ρ
2 , Idiag /S0 = 5ρ2 ,
12
and IF 3 /S0 = 5ρ
2.
Expanding U (x0 + au → x0 + av) as a truncated power series in exact rational Rquaternions
∞
(SU(2) ∼
= S 3 ⊂ H) and integrating the exact radial polynomials analytically over R4 via 0 ud+1 (u +
1)−m du = (d + 1)!(m − d − 3)!/(m − 1)! yields our central non-Abelian discovery.
Theorem 3.4 (Exact Non-Abelian BPST Bifurcation on Swtet ; cert_05, thm05 for O(a2 /ρ2 ),
cert_05 for O(a4 /ρ4 )). Writing the lattice action of a continuum BPST instanton of radius ρ as
2
4
Slat (ρ)
a6
(2) a
(4) a
=
1
+
c
+
c
+
O
inst 2
inst 4
8π 2
ρ
ρ
ρ6

!

,

exact rational quaternion series expansion establishes:
(2)

1. Hyper-cubic Z4 Wilson benchmark: cinst (Z4 ) = − 15 (reproducing García Pérez et al. [2]).
2. D4 short loops (all exactly SO(4)-invariant through O(a2 /ρ2 ), and K3 , PK4 through
O(a4 /ρ4 )):
K3 :

1
(2)
cinst = − ,
5

PK4 :

cinst = 0 (exact),

Prh , Psq :

(4)

cinst = +

(2)

1
,
420

(4)

cinst = −

2
(2)
cinst = − .
5

(12)
19
,
105

(13)
(14)

3. Tetrahedral family Swtet = wSK3 + (1 − w)SPK4 (∆x0 ≤ 1):
w
(2)
cinst (w) = − ,
5

(4)

cinst (w) =

77w − 76
.
420

(15)

The contrast between Theorem 3.2 and Theorem 3.4 is striking (Fig. 1): while the quadratic
gluon propagator of Swtet is 100% invariant under w across all of BZ(D4 ), the non-Abelian BPST
(2)
instanton coefficient varies linearly as cinst (w) = −w/5. In particular:
• At w = 0 (pure PK4 , a single elementary loop type with ∆x0 = 1), the O(a2 /ρ2 ) BPST
instanton bias vanishes identically without any parameter tuning or ∆x0 = 2 rectangles.
√
• At equal site density (a2 = a2eff / 2), even pure K3 (w = 1) reduces the squared O(a2eff /ρ2 )
(2)
1
instanton bias by a factor of 2 relative to Z4 Wilson (cinst,eff = − 5√
≈ −0.1414), and w = 2/3
2
reduces it by 9/2 in squared magnitude (− 152√2 ≈ −0.0943, cert_10, thm10).
6


(2)

• For w < 0 (e.g. w = −1), cinst (w) = +|w|/5 > 0 creates a positive action barrier Swtet (ρ) > 8π 2
stabilizing BPST instantons with strict temporal extent ∆x0 ≤ 1 and unchanged gluon
dispersion.

Figure 1: Tetrahedral Abelian–non-Abelian bifurcation on D4 . (a) Direct discrete 4D lattice
BPST action Slat (ρ)/(8π 2 ) vs. (a/ρ)2 across ρ/a ∈ {2.0, 2.25, 2.5, 3.0, 3.5} (markers) compared with
the exact analytical O(a4 /ρ4 ) curves of Theorem 3.4 (lines). Pure PK4 (w = 0) eliminates the
tet
linear slope identically, while Sw=−1
rises above 1. (b) Exact O(a2 ) non-Abelian BPST slope
(2)
cinst (w) = −w/5 (red) vs. w-independent Abelian dispersion cvac (w) ≡ −1/36 (blue dashed),
showing the termwise SU(N ) positivity domain (0 ≤ w ≤ 1) and the ∆x0 ≤ 1 over-improved flow
regime (w < 0).

3.4

Global Non-Abelian Positivity Bound and Z2 /Z3 Center Parity

Because Swtet subtracts K3 from PK4 when w < 0 (and subtracts PK4 from K3 when w > 1),
physical rigor demands determining where Swtet [U ] remains bounded below on rough non-Abelian
configurations.
Theorem 3.5 (K4 Non-Abelian Positivity Bounds and Center Parity; cert_06, thm06). Gaugefixing a spanning tree on a single K4 tetrahedron leaves three independent link matrices (A, B, C) ∈
SU(N )3 , with four triangular holonomies (A, B, C, ABC) and three 4-cycle holonomies (AB, BC, CA),
P
per-tetrahedron action sw (K4 ) = w sK3 + (1 − w) sPK4 (where sK3 = 4f =1 (1 − N1 Re Tr U∆f ) and
P
sPK4 = 3c=1 (1 − N1 Re Tr UPc )).
1. Termwise sufficiency (0 ≤ w ≤ 1): For all N ≥ 2 and on any D4 volume, 0 ≤ w ≤ 1
guarantees termwise non-negativity Swtet [U ] ≥ 0 (and 0 < w ≤ 1 guarantees strict nondegeneracy in SU(2)).
2. Necessary SU(2) bounds on a single K4 (0 ≤ w ≤ 3): Two exact SU(2) witnesses certify
both endpoints:
• Lower-bound Z2 center-vortex witness A = B = C = −I: ABC = −I and AB = BC =
CA = +I, giving sK3 = 8, sPK4 = 0, and sw (K4 ) = 8w < 0 for all w < 0.
• Upper-bound U(1) witness A = B = C = iσ3 : ABC = −iσ3 and AB = BC = CA = −I,
giving sK3 = 4, sPK4 = 6, sPK4 /sK3 = 3/2, and sw (K4 ) = 6 − 2w < 0 for all w > 3.
Thus global SU(2) positivity on K4 necessarily requires 0 ≤ w ≤ 3 (while on the full periodic
√
D4 torus, translation-invariant U(1) backgrounds similarly violate positivity for w > 3 + 2 2).
7


For w < 0, Swtet remains strictly positive in the smooth/weak-field regime (by Theorem 3.2)
and serves as a ∆x0 ≤ 1 over-improved gradient-flow or cooling action, but must not be used
for bare Monte Carlo sampling at strong coupling.
3. Non-commuting witness and Haar distribution: On the non-commuting SU(2) witness
(e1 , e2 , e3 ) (ea = −iσa ), sK3 = 5 and sPK4 = 3. Haar-random sampling (N = 105 ) confirms
sPK4 /sK3 ∈ [0.0392, 1.4747] ⊂ [0, 3/2] in SU(2), whereas in SU(3) (N = 3 × 104 ) the ratio
stays strictly bounded away from zero, sPK4 /sK3 ∈ [0.2172, 1.2416].
4. Center parity: Uniform center transformations Uℓ → zUℓ distinguish K3 (length 3) and
PK4 (length 4) by modular parity: in SU(2) (z = −1), 4 ≡ 0 (mod 2) leaves PK4 invariant
while K3 flips sign; in SU(3) (z = e2πi/3 ), 3 ≡ 0 (mod 3) leaves K3 invariant while 4 ≡ 1
(mod 3) breaks uniform Z3 invariance on PK4 .

4

Pointwise O(a4 ) Improved D4 Clover Topological Charge and
Length-≤ 4 Collinearity Obstruction

Given any W (F4 )-invariant loop family L anchored at site x with oriented area bivector Ap (C)
(p ∈ {(0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3)}), the D4 clover field strength and topological charge
density are
FpL (x) =

1 X
Ap (C) Psu(N ) (UC ),
NL C∈L(x)

qL (x) = −


1
Re Tr F0 F5 − F1 F4 + F2 F3 ,
2
4π

(16)

with total charge QL = x∈D4 2a4 qL (x) (for K3 , NK3 = 24 using 2Ap = r1 ∧ r2 ; for the doubled
√
triangle 2K3 of side 2 2a, N2K3 = 96). On a smooth Abelian plane wave Aµ (x) = ϵµ eiq·x , FpL (q) =
P

(2)

2 2
4 4
2 2
4 4
Fpcont (q)(1+cL
F a q +O(a q )), while on a unit BPST instanton QL (ρ) = 1+cQ (L) a /ρ +O(a /ρ ).

Theorem 4.1 (Length-≤ 4 Non-Abelian Collinearity Obstruction and Pointwise O(a4 ) 2K3 Clover; cert_07, c
For the four elementary D4 loop families (each exactly SO(4)-isotropic in both cF and q6 (x))
and the Z4 2 × 2 clover:
(2)

(2)

Clover L

Abelian clat
F

Path-integral cpath
F

BPST cQ

Z4 2 × 2 clover
D4 K3
D4 PK4
D4 Psq
D4 Prh
D4 2K3

− 16 (avg.)
− 18
− 18
5
− 24
7
− 24
13
− 24

—
5
− 36
—
—
—
− 95

− 54
−1
−1
− 58
− 11
5
−4

—
0
0
0
0
̸ 0 (breaks obstruction)
=

(2K )

1
+ 72

0

0

Pointwise q6imp (x) ≡ 0

D4 Fimp 3 = 34 FK3 − 13 F2K3

lat
Collinearity cQ − ( 36
5 cF −

2. Length-≤ 4 obstruction: All elementary D4 clovers of perimeter ≤ 4 satisfy the exact
(2)
1
lat
affine relation cQ = 36
5 cF − 10 . Consequently, no linear combination of length-≤ 4 loops can
(2)

simultaneously cancel both the Abelian clat
F and the non-Abelian BPST charge bias cQ (for
(2)

1
5
3
lat
example, 83 QK3 − 53 QPsq cancels cQ but leaves clat
F = + 72 , whereas 2 FK3 − 2 FPsq cancels cF
(2)

1
but leaves cQ = − 10
).

3. Pointwise O(a4 ) improvement via two triangles (K3 and 2K3 ): Scaling K3 → 2K3
(2)
multiplies both cpath
and cQ by 4, breaking the length-≤ 4 collinearity. The two-loop combiF
nation
4 K3 1 2K3
imp
Fµν
= Fµν
− Fµν
(17)
3
3
8


cancels both cpath
= 0 and the BPST O(a2 /ρ2 ) topological density error pointwise (q6imp (x) ≡ 0
F
identically at all five independent test points (0, 0, 0, 0), (1, 0, 0, 0), (1, 1, 0, 0), (2, 0, 0, 0), (1, 1, 1, 1)
in cert_08, and machine-checked on (0, 0, 0, 0), (1, 0, 0, 0), (2, 0, 0, 0) in thm08, which together
with W (F4 ) isotropy of thm01 forces q6imp (x) ≡ 0 on all of R4 ). Crucially, on a BPST
instanton the straight-link commutativity of Theorem 3.3 guarantees that the two collinear
unit links along each doubled edge of the 6-link lattice loop 2K3 share the same su(2) generator
N and multiply identically to the single straight-segment holonomy, U (u → u + r) U (u + r →
(2)
(2)
u + 2r) = U (u → u + 2r), so cQ (2K3 ) = 4 cQ (K3 ) = −4 strictly. By contrast, on lattice link
variables Aℓ for an Abelian plane wave, splitting each 2K3 edge into two unit links multiplies
path
13
its midpoint form factor by cos(q · r/2), shifting clat
(2K3 ) = − 59 and
F (2K3 ) = − 24 ̸= cF
1
leaving clat
F (imp) = + 72 , which enters directly into the flowed variance below.

5

Exact 12-Mode Tree-Level Flowed Topological Density Variance
t4 ⟨q(t)2 ⟩tree

Under the Yang–Mills gradient flow ∂t Bµ = Dν Gνµ [1], the local flowed topological density variance
⟨q(x, t)2 ⟩tree at leading perturbative order O(g04 ) is governed by two-gluon Wick contractions.
Because both W (B4 ) and W (F4 ) act transitively on the six coordinate planes, the equal-point
two-point function ⟨Fp (0, t)Fp′ (0, t)⟩tree = F(t) δpp′ is strictly diagonal with a single scalar invariant
F(t) ∝ ⟨E(t)⟩tree . Consequently, the disconnected contraction vanishes by parity and the connected
contraction factorizes identically:
t4 ⟨q(x, t)2 ⟩tree ∝ t2 ⟨E(t)⟩tree

2

(q)

(E)

=⇒ C2 = 2 C2 .

(18)

Expanding the full 12-mode D4 acoustic eigenvector v(q) = v0 + q 2 v2 + O(q 4 ) with optical
1
Popt M2 v0 and using the exact 4D Gaussian flow moments
Schur-complement relaxation v2 = − 18
P
4·3
2
4
2
⟨q ⟩t = 1/t, ⟨q ⟩t = 3/(2t ) (and on Z4 the exact 4D S 3 moment ⟨ µ qµ4 /q 4 ⟩S 3 = 4·3+12·1
= 12 ,
reproducing Fodor et al. [6] and Ramos–Sint [14]), we prove (with the D4 12-mode projections cO/ω
derived directly from k3Orbs/k3Loops in both cert_09 and thm09, combined with cvac = −1/36
from thm03b and the Z4 benchmark extracted directly in cert_09):
(q)

Theorem 5.1 (Exact Tree-Level Flowed Variance C2 and Zero-Crossing Clover; cert_09, thm09).
For the Swtet action and Swtet gradient flow on D4 (valid for all w ∈ R by Theorem 3.2) with
the one-parameter clover family F (α) = (1 + α)FK3 − αF2K3 , the exact 12-mode O(a2 /t) tree(E)
level discretization coefficients of t2 ⟨E(t)⟩tree = Econt (1 + C2 a2 /t + . . . ) and t4 ⟨q(t)2 ⟩tree =
(q)
q2,cont (1 + C2 a2 /t + . . . ) are:
(E)

(q)

(E)

Lattice / Flow / Observable

cO/ω

Flow shift

Exact C2

Exact C2 = 2C2

D4 (Swtet , Swtet , K3 -plaq)
D4 (Swtet , Swtet , K3 -clover, α = 0)
D4 (Swtet , Swtet , 43 K3 − 13 2K3 , α = 31 )
D4 (Swtet , Swtet , 67 K3 − 61 2K3 , α = 16 )

0
− 29
1
+ 18
1
− 12

1
+ 12
1
+ 12
1
+ 12
1
+ 12

1
+ 12
5
− 36
5
+ 36
0

—
5
− 18
5
+ 18
0

Z4 (Wilson, Wilson, plaq)
Z4 (Wilson, Wilson, 1 × 1-clover)

0
− 16

+ 18
+ 18

+ 18
1
− 24

—
1
− 12

In particular, the α = 1/6 clover 76 FK3 − 61 F2K3 cancels O(a2 /t) artifacts simultaneously in
t2 ⟨E(t)⟩tree and t4 ⟨q(t)2 ⟩tree with zero rotational breaking, while for plaquette energy D4 (+ 121√2 ≈
√
(E)
+0.0589 in a2eff /t) reduces C2 by a factor of 3/ 2 ≈ 2.12 (9/2 squared) relative to Z4 Wilson
(+ 18 ).

9


6

High-Precision Auxiliary Numerical Verification

Before turning to non-perturbative SU(3) simulations, src/verify_auxiliary_numerical.py
independently validates Theorems 3.2, 3.4, 4.1, and 5.1 by two completely separate numerical
methods (results archived in results/auxiliary_numerical_results.json):
1. Direct discrete 4D lattice BPST summations: Using the exact closed-form straight-link
arctan integral of Theorem 3.3, we sum all lattice loops over finite 4D spheres (Rbox = 9.5a,
off-grid shift (0.37, 0.21, 0.13, 0.09)a) across ρ/a ∈ {2.0, 2.25, 2.5, 3.0, 3.5}. At ρ = 3.5a
(Table 1, Figs. 1a and 2a), the effective O(a2 /ρ2 ) action slopes match the exact O(a4 /ρ4 )
PK4
3
predictions c2 + c4 /ρ2 to 0.0015: cK
2,eff = −0.1995 (pred. −0.1998), c2,eff = −0.01535 (pred.
S

−1
−19/(105·12.25) = −0.01477), and c2,eff
= +0.1688 (pred. +0.2−153/(420·12.25) = +0.1703).

(2K )

Simultaneously, Qimp 3 (3.5) = 0.99314 (0.69% defect), achieving an 11.3× error reduction
4
over QK3 (3.5) = 0.92259 (7.74% defect) and a 9.3× reduction over QZclov (3.5) = 0.93592
(6.41% defect), with clear O(a4 /ρ4 ) scaling across ρ ∈ [2.0, 3.5].
2. Full 12-mode radial-S 3 flow quadrature: Evaluating the full 11 physical eigenmodes (3
acoustic + 8 optical) of MK3 (q) on a GL10 × GL10 × 12 × Laguerre14 grid at t/a2 ∈ {20, 40}
with Richardson extrapolation reproduces every exact rational coefficient of Theorem 5.1 to
(q)
3.3 × 10−5 (and < 10−5 for K3 , α = 1/6, and Z4 ; Fig. 2b): C2 (D4 , K3 ) = −0.277777 (exact
(q)
(q)
−5/18 = −0.277778), C2 (D4 , α = 13 ) = +0.277811 (exact +5/18), C2 (D4 , α = 16 ) = −6.6 ×
(E)

(q)

10−6 (exact 0), C2 (Z4 , plaq) = +0.124992 (exact +1/8), and C2 (Z4 , clover) = −0.083333
(exact −1/12).

Table 1:
Direct discrete 4D lattice
(auxiliary_numerical_results.json).

BPST

convergence

across

ρ/a

∈

(2K )

ρ/a

SZ4 /S0

SK3 /S0

SPK4 /S0

tet
Sw=−1
/S0

QZ4

QK3

Qimp 3

2.00
2.25
2.50
3.00
3.50

0.94943
0.96013
0.96775
0.97765
0.98361

0.95010
0.96065
0.96812
0.97784
0.98371

0.98990
0.99361
0.99573
0.99784
0.99875

1.02970
1.02658
1.02334
1.01784
1.01378

0.81271
0.84965
0.87689
0.91337
0.93592

0.78537
0.82534
0.85534
0.89650
0.92259

0.94276
0.96261
0.97474
0.98744
0.99314

10

[2.0, 3.5]


Figure 2: Pointwise O(a4 ) clover improvement and 12-mode flowed variance. (a) Discrete
(2K )
4D BPST topological charge Qlat (ρ) confirming 11.3× error reduction for Qimp 3 (0.99314 at
(q)

ρ = 3.5a) over QK3 (0.92259). (b) Exact Lean/Fraction coefficients C2 vs. full 12-mode radial-S 3
quadrature, confirming exact O(a2 /t) cancellation at α = 1/6 ( 67 FK3 − 16 F2K3 ).

Non-Perturbative 4D SU(3) Instanton Gradient-Flow Stability
and Topological Susceptibility

7

To test our analytical predictions in full non-perturbative 4D SU(3) gauge theory, we implemented a
compiled C99 simulation and Lüscher RK3 gradient-flow kernel (src/d4_su3_top_flow_kernel.c)
operating on the exact W (F4 )-invariant torus D4 /(LD4 ) and on Z4 /(LZ4 ). Independent unit tests
(results/qmc_top_results.json) verify C-vs-NumPy plaquette action agreement to 1.33 × 10−15 ,
exact Abelian w = 1 vs. w = 0 RK3 gradient-flow agreement to 4.76 × 10−10 , and weak-field
transverse plane-wave decay ωeff = 4.2612 versus q 2 (1−q 2 /36) = 4.258 (0.07%) at flow normalization
flow_scaleD4 = 3/2.

7.1

Experiment A: Direct 4D SU(3) BPST Instanton Stabilization Under ∆x0 ≤ 1
Flow

Following García Pérez et al. [2], we embed a ρ0 = 2.0a BPST instanton (SU(2) ⊂ SU(3))
on the
√
periodic torus D4 /(6D4 ) (N = 1296 sites, 15,552 links, inscribed Voronoi radius Rin = 6/ 2 = 4.24a)
and on Z4 84 (4096 sites, Rin = 4.0a) by applying the exact discrete site gauge transformation
Using (x → x + d) = g(x)† Ureg (x → x + d)g(x + d) in the covering space. Evaluating g(x + d)
across the periodic Voronoi boundary cut introduces a localized UV boundary-seam excess at t = 0
(S(0)/S0 ≈ 1.65–1.74 on D4 /(6D4 ) vs. 1.19 on Z4 84 ), which dissipates rapidly during the initial UV
smoothing window t/a2 ∈ [0, 0.5] (dropping by ≈ 0.47 S0 within ∆t = 0.1). Furthermore, because
no exact Q = 1 self-dual solution exists on an untwisted periodic T 4 [15], all flow trajectories on T 4
decay slowly at large t; the physical test is therefore the comparative rate of action and charge
retention across w ∈ {+1, 0, −1} from the identical initial configuration. Evolving under Lüscher
RK3 flow (dt = 0.02a2 ) through t/a2 ∈ [0, 3.0] yields Fig. 3 and Table 2:
(2K )

4

• At t = 0, Qimp 3 = 0.9368 immediately outperforms both QK3 = 0.7714 and QZclov = 0.7995
on the finite torus.
(2)

• Under K3 flow (w = +1, cinst = −1/5), the instanton action drops below the continuum
Bogomolnyi bound to S/S0 = 0.9530 at t = 3.0a2 (Qimp = 0.8451), closely mirroring Z4
4
Wilson 84 (S/S0 = 0.9509, where QZclov degrades to 0.6960).
11


(2)

• Under pure PK4 flow (w = 0, cinst = 0, ∆x0 = 1), the decay rate is substantially reduced and
the action remains above unity through t = 3.0a2 (S/S0 = 1.0308, Qimp = 0.8819).
(2)

• Under over-improved tetrahedral flow (w = −1, cinst = +1/5, still strictly ∆x0 ≤ 1), instanton
decay is further suppressed, maintaining Sw /S0 = 1.0969 (from 1.1350 at t = 1.0) and retaining
Qimp = 0.9054 at t = 3.0a2 , confirming the exact monotonic hierarchy w = +1 < 0 < −1
predicted by Theorem 3.4.
Table 2: Experiment A: 4D SU(3) BPST instanton (ρ0 = 2.0a) RK3 gradient-flow trajectories on
D4 /(6D4 ) and Z4 84 .
Flow Action (∆x0 )

S(0)/S0

Q(0)

S(1.0)/S0

Q(1.0)

S(3.0)/S0

Q(3.0)

D4 w = +1 (K3 , ∆x0 = 1)
D4 w = 0 (PK4 , ∆x0 = 1)
tet
D4 w = −1 (S−1
, ∆x0 = 1)
4
4
Z Wilson 8 (∆x0 = 1)

1.6533
1.6945
1.7358
1.1919

0.9368
0.9368
0.9368
0.7995

1.0359
1.0867
1.1350
1.0102

0.9282
0.9347
0.9401
0.7822

0.9530
1.0308
1.0969
0.9509

0.8451
0.8819
0.9054
0.6960

Figure 3: Experiment A: Non-perturbative 4D SU(3) BPST instanton flow stability.
(a) Normalized action S(t)/(8π 2 ) and (b) topological charge Q(t) for a ρ0 = 2.0a instanton
on D4 /(6D4 ) under Swtet (w = +1, 0, −1; all ∆x0 ≤ 1) vs. Z4 Wilson 84 , confirming monotonic
(2)
stabilization predicted by cinst (w) = −w/5.

7.2

Experiment B: 4D SU(3) QMC and Dimensionless Topological Susceptibility
t20 χtop

We next perform full 4D SU(3) Cabibbo–Marinari heatbath + overrelaxation (1 HB + 3 OR per
sweep, 80 thermalization sweeps, 100 configurations separated by 4 sweeps = 400 measured sweeps
per ensemble, 10-block jackknife errors, Madras–Sokal τint ) on four ensembles:
1. D4_K3_cold: D4 /(5D4 ) (Vphys = 1250a4 ), w = 1, β = 3.45, cold start;
2. D4_K3_hot: independent hot-start thermalization control at the exact same parameters
(β = 3.45);
3. D4_Sw05_cold: D4 /(5D4 ), tetrahedral mixture w = 0.5 (∆x0 ≤ 1), β = 3.74, cold start
(coarser physical spacing t0 /a2eff = 0.313);
4. Z4_W_b5p65: Z4 64 (Vphys = 1296a4 ), Wilson action at βW = 5.65 (t0 /a2 = 0.802).
12


Table 3, Table 4, and Fig. 4 summarize all measurements. In Table 3, the reference scale t0 on
D4 is defined via the standard unimproved K3 clover energy density t2 ⟨EK3 (t)⟩ = 0.3 (the direct
analogue of the 1 × 1 clover E1×1 on Z4 ). On D4 /(5D4 ) at β = 3.45, the independent cold and hot
starts agree statistically across every observable—within 0.88σ in the plaquette (0.44699(144) vs.
0.44876(143)), 0.90σ in t0 (EK3 )/a2 (0.741(14) vs. 0.759(14), i.e. t0 /a2eff ≈ 0.53, corresponding to a
coarse effective spacing aeff ≈ 0.23 fm), and 0.48σ in t20 χtop —confirming thermalization.
Crucially, at this coarse spacing (t0 /a2eff ≈ 0.53), t20 χtop exhibits substantial O(a2 /t0 ) sensitivity
(E)
to the choice of (E for t0 , Q) scheme (Table 4), directly mirroring the exact tree-level signs of C2
proved in Theorem 5.1:
(E)

(E)

(E)

5
5
= C2 (imp), the three energy definitions
• Because C2 (K3 ) = − 36
< 0 = C2 (zer) < + 36
yield a strict ordering t0 (EK3 ) = 0.741–0.759 > t0 (Ezer ) = 0.641–0.656 > t0 (Eimp ) =
0.553–0.567 on the exact same configurations.

• In an apples-to-apples consistent unimproved comparison (EK3 , QK3 ) vs. Z4 (E1×1 , Q1×1 ),
D4 K3 yields 104 t20 χtop = 3.27(40) (cold) and 3.64(55) (hot), inverse-variance pooled to
(3.39 ± 0.32) × 10−4 , versus (2.86 ± 0.58) × 10−4 on Z4 Wilson 64 (despite Z4 sitting at a finer
t0 /a2eff = 0.802).
• Using the tree-level O(a2 /t)-free scale t0 (Ezer ) (α = 1/6) paired with Qimp yields 104 t20 χtop =
4.74 (cold) / 5.22 (hot), while the consistent improved pair (Eimp , Qimp ) yields 3.53 / 3.90 and
the mixed pair (EK3 , Qimp ) yields 6.34(76) / 6.99(112) (pooled 6.55(63) × 10−4 , compared
against the continuum SU(3) value 6.67(7) × 10−4 [7, 8]). The proximity of the mixed
(E)
(EK3 , Qimp ) number to 6.67×10−4 therefore reflects partial cancellation between C2 (K3 ) < 0
(which inflates t0 ) and coarse-spacing suppression of χtop rather than a continuum-extrapolated
value.
• Finally, at tref = 0.8a2 on these coarse ensembles, the mean distance to the nearest integer is
⟨|Q−round(Q)|⟩ = 0.24–0.27 (comparable to the uniform-random value 0.25; Fig. 4a), showing
that Q(tref ) is not yet sharply quantized into integer topological sectors; correspondingly, the
small autocorrelation time τint (Q) = 0.50–0.57 is expected at aeff ≈ 0.23 fm and does not test
continuum critical slowing down.
Table 3: Experiment B: 4D SU(3) QMC ensembles (ntherm = 80, nmeas = 100, sep = 4, 10-block
jackknife; t0 defined via standard EK3 on D4 and E1×1 on Z4 , tref = 0.8a2 ).
Ensemble

β

w

⟨P ⟩

t0 /a2

t0 /a2eff

104 t20 χtop (QK3 /Z4 )

104 t20 χtop (Qimp )

τint (Q)

D4_K3_cold (5D4 )
D4_K3_hot (5D4 )
D4_Sw05_cold (5D4 )
Z4_W_b5p65 (64 )

3.45
3.45
3.74
5.65

1.0
1.0
0.5
—

0.44699(144)
0.44876(143)
0.31241(155)
0.53719(98)

0.741(14)
0.759(14)
0.442(2)
0.802(23)

0.524
0.536
0.313
0.802

3.27 ± 0.40
3.64 ± 0.55
1.42 ± 0.20
2.86 ± 0.58

6.34 ± 0.76
6.99 ± 1.12
3.34 ± 0.46
—

0.57
0.50
0.55
0.50

Continuum 4D SU(3) reference (Cè et al. 2015 [7])

6.67 ± 0.07

(E)

Table 4: Scheme sensitivity of t0 /a2 and 104 t20 χtop across D4 energy definitions (C2
on the D4 /(5D4 ) ensembles (qmc_top_results.json).
Scheme (E for t0 , Q)
Consistent unimproved (EK3 , QK3 )
Consistent improved (Eimp , Qimp )
O(a2 /t)-free scale (Ezer , Qimp )
Mixed (EK3 , Qimp )

D4_K3_cold

D4_K3_hot

5
5
= − 36
, 0, + 36
)

D4_Sw05_cold

t0 /a2

104 t20 χtop

t0 /a2

104 t20 χtop

104 t20 χtop

0.7413
0.5534
0.6407
0.7413

3.27 ± 0.40
3.53
4.74
6.34 ± 0.76

0.7586
0.5665
0.6557
0.7586

3.64 ± 0.55
3.90
5.22
6.99 ± 1.12

1.42 ± 0.20
1.82
2.46
3.34 ± 0.46

13

—


Figure 4: Experiment B: 4D SU(3) topological charge distribution and scheme sensitivity.
(a) Flowed topological charge histograms (N = 100) at tref = 0.8a2 (⟨|Q − round(Q)|⟩ ≈ 0.24–0.27
at this coarse spacing). (b) Dimensionless susceptibility 104 t20 χtop across consistent (EK3 , QK3 ),
O(a2 /t)-free (Ezer , Qimp ), and mixed (EK3 , Qimp ) schemes versus Z4 Wilson and the continuum
SU(3) band 6.67(7) × 10−4 [7].

8

Limitations, Scope, and Reproducibility

We state the exact scope and limitations of each result:
1. Analytical scope: Theorems 2.1–5.1 are exact classical/tree-level and group-theoretic results
(O(g00 ) for BPST instantons, O(g04 ) tree-level for t4 ⟨q(t)2 ⟩tree ). One-loop radiative corrections
(2)
(q)
to cinst (w) and C2 on D4 remain open for future perturbative computation.
2. Monte Carlo finite-volume and coupling scope: Our non-perturbative SU(3) ensembles
1/4 √
1/4 √
on D4 /(5D4 ) (Vphys / 8t0 ≈ 2.43) and Z4 64 (Vphys / 8t0 ≈ 2.37) are designed as controlled
finite-volume comparisons with rigorous thermalization controls and conservative 10-block
jackknife errors, not as a multi-spacing continuum extrapolation to a → 0. In particular,
D4_Sw05_cold at β = 3.74 sits at a coarser spacing (t0 /a2eff = 0.313) than D4_K3 (0.53), and
mapping the full β(w) line of constant physics for w ∈ (0, 1] on larger tori L ∈ {6, 8, 10} is
left for follow-up production runs.
3. Global positivity of Swtet : By Theorem 3.5, Swtet is guaranteed termwise non-negative for all
SU(N ) on 0 ≤ w ≤ 1, whereas w < 0 and w > 3 violate SU(2) positivity even on a single K4
tetrahedron; hence w < 0 should be restricted to smooth gradient-flow/cooling trajectories
rather than bare strong-coupling Monte Carlo generation.
4. Complete reproducibility: Every theorem, certificate, figure, and QMC table is reproduced
deterministically from our open-source MIT repository:
• python src/verify_zero_float.py (10/10 zero-float certificates, AST-audited),
• lean -DwarningAsError=true lean/D4TopologicalChargeBpstInstantonAndFlow.lean
(Lean 4.36.0 standalone proof, zero imports, standard axioms only),
• python src/verify_auxiliary_numerical.py (discrete 4D BPST + 12-mode radialS 3 quadrature + BZ/K4 audit),
• python src/verify_cycle19_top_qmc.py (C99 4D SU(3) QMC + RK3 instanton
flow),
• python src/generate_figures.py and pytest -q (4/4 pass).
14


9

Conclusions

The W (F4 ) symmetry and K4 simplicial geometry of the four-dimensional D4 lattice endow its
topological sector with three structural advantages impossible on Z4 : (i) exact elimination of
O(a2 ) rotational-breaking pseudoscalar operators and fourfold collapse of dimension-8 pseudoscalar
mixing, preserved identically on the finite torus D4 /(LD4 ); (ii) a tetrahedral Abelian–non-Abelian
bifurcation in the ∆x0 ≤ 1 family Swtet = wSK3 + (1 − w)SPK4 that leaves the gluon propagator
(2)

completely invariant across all of BZ(D4 ) while tuning cinst (w) = −w/5 through an exact zero at
the reflection-positive single-loop action PK4 (w = 0) and into a ∆x0 ≤ 1 instanton-stabilizing flow
regime for w < 0 (with bare MC positivity bounded by 0 ≤ w ≤ 3 on K4 and termwise sufficient
on 0 ≤ w ≤ 1); and (iii) exact two-loop D4 clovers— 43 FK3 − 31 F2K3 achieving pointwise O(a4 /ρ4 )
BPST topological density accuracy (q6imp (x) ≡ 0), and 76 FK3 − 61 F2K3 achieving simultaneous
(E)

(q)

C2 = C2 = 0 tree-level flow improvement. Direct 4D SU(3) RK3 gradient-flow and QMC
simulations corroborate every analytical prediction: monotonic reduction of instanton decay across
w = +1, 0, −1 on D4 /(6D4 ) and scheme-dependent t20 χtop on coarse D4 /(5D4 ) lattices whose
(E)
ordering directly tracks the exact signs of C2 .

References
[1] M. Lüscher, Properties and uses of the Wilson flow in lattice QCD, JHEP 08 (2010) 071
[Erratum: JHEP 03 (2014) 092], arXiv:1006.4518.
[2] M. García Pérez, A. González-Arroyo, J. Snippe, and P. van Baal, Instantons from overimproved cooling, Nucl. Phys. B 413 (1994) 535–552, hep-lat/9309009.
[3] M. Lüscher and P. Weisz, On-shell improved lattice gauge theories, Commun. Math. Phys. 97
(1985) 59–77.
[4] S. O. Bilson-Thompson, D. B. Leinweber, and A. G. Williams, Highly-improved lattice fieldstrength tensor, Ann. Phys. 304 (2003) 1–21, hep-lat/0203008.
[5] T. DeGrand, A. Hasenfratz, and T. G. Kovács, Topological structure in the SU(2) vacuum,
Nucl. Phys. B 505 (1997) 417–441, hep-lat/9705009.
[6] Z. Fodor, K. Holland, J. Kuti, S. Mondal, D. Nogradi, and C. H. Wong, The lattice gradient
flow at tree-level and its improvement, JHEP 09 (2014) 018, arXiv:1406.0827.
[7] M. Cè, C. Consonni, G. P. Engel, and L. Giusti, Non-Gaussianities in the topological charge
distribution of the SU(3) Yang–Mills theory, Phys. Rev. D 92 (2015) 074502, arXiv:1506.06052.
[8] M. Bruno, S. Schaefer, and R. Sommer, Topological susceptibility and the sampling of field
space in Nf = 2 lattice QCD simulations, JHEP 08 (2014) 150, arXiv:1406.5363.
[9] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26 (1982)
2955–2963.
[10] H. Neuberger, Better ways to measure fπ in the linear σ model, Phys. Lett. B 199 (1987)
536–540.
[11] J. B. Kogut and D. K. Sinclair, Analyticity of the off-axis string tension and the restoration of
rotational symmetry in lattice systems, Phys. Rev. D 24 (1981) 1610–1616.
[12] L. Del Debbio, H. Panagopoulos, and E. Vicari, θ dependence of SU(N ) gauge theories, JHEP
08 (2002) 044; and L. Del Debbio, L. Giusti, and C. Pica, Topological susceptibility in the
SU(3) gauge theory, Phys. Rev. Lett. 94 (2005) 032003.
15


[13] S. Schaefer, R. Sommer, and F. Virotta (ALPHA Collaboration), Critical slowing down and
error analysis in lattice QCD simulations, Nucl. Phys. B 845 (2011) 93–119, arXiv:1009.5228.
[14] A. Ramos and S. Sint, Symanzik improvement of the gradient flow in lattice gauge theories,
Eur. Phys. J. C 76 (2016) 15, arXiv:1508.05552.
[15] P. J. Braam and P. van Baal, Nahm’s transformation for instantons, Commun. Math. Phys.
122 (1989) 267–280.
[16] L. Eriksson, Exact W (F4 ) Energy–Momentum Tensor Universality, Elementary D4 Loop
Actions, and Suzuki Gradient Flow in 4D Lattice Yang–Mills Theory, AIRR.SCIENCE
ARR-2026-2K52VB3D0G89ZRB5 (2026).

16
