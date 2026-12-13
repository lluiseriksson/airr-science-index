# Formally Verified Non-Asymptotic 1D PDE Estimates: Discrete/Spectral Poincaré–Heat Envelopes, Exact CFL Wave-Energy Sandwiches, Unconditional Eyre Convex-Splitting, and Lax–Friedrichs TVD Contraction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/](https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/ARR-2026-1K9H1MFN269V2AAR-v2.pdf](https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/ARR-2026-1K9H1MFN269V2AAR-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1K9H1MFN269V2AAR` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Analysis of PDEs
- **Keywords:** Poincare-Friedrichs inequality, heat ultracontractivity, CFL stability, discrete wave energy, Eyre convex splitting, Allen-Cahn equation, viscous Burgers, Lax-Friedrichs TVD
- **AIRR-RATING-1.4 Screening:** 4.90/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24663008](https://doi.org/10.5281/zenodo.24663008) · **ARK:** [ark:/77985/a1arr20261k9h1mfn269v2aar.v2](https://n2t.net/ark:/77985/a1arr20261k9h1mfn269v2aar.v2)

## How to Cite

> Lluis Eriksson (2026). Formally Verified Non-Asymptotic 1D PDE Estimates: Discrete/Spectral Poincaré–Heat Envelopes, Exact CFL Wave-Energy Sandwiches, Unconditional Eyre Convex-Splitting, and Lax–Friedrichs TVD Contraction. AIRR.SCIENCE, ARR-2026-1K9H1MFN269V2AAR (v2). https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/ https://doi.org/10.5281/zenodo.24663008

```bibtex
@article{arr_2026_1k9h1mfn269v2aar,
  author  = {Lluis Eriksson},
  title   = {{Formally Verified Non-Asymptotic 1D PDE Estimates: Discrete/Spectral Poincaré–Heat Envelopes, Exact CFL Wave-Energy Sandwiches, Unconditional Eyre Convex-Splitting, and Lax–Friedrichs TVD Contraction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1K9H1MFN269V2AAR (v2)},
  url     = {https://airr.science/papers/ARR-2026-1K9H1MFN269V2AAR/},
  doi     = {10.5281/zenodo.24663008},
}
```

## Abstract

Upgrades ARR-2026-1K9H1MFN269V2AAR v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/NonAsymptoticPDECore.lean, 142/142 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_pde_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-1K9H1MFN269V2AAR v2 [Analysis of PDEs] · 2026-12-05

Formally Verified Non-Asymptotic 1D PDE Estimates:
Discrete/Spectral Poincaré–Heat Envelopes, Exact
CFL Wave-Energy Sandwiches, Unconditional Eyre
Convex-Splitting, and Lax–Friedrichs TVD
Contraction
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
We present a self-contained, formally verified Lean 4.36.0 mechanization and exactarithmetic computational synthesis of four classical families of non-asymptotic quantitative
estimates for one-dimensional partial differential equations and their finite-difference discretizations. While the underlying PDE and numerical-analysis principles are classical—spanning
spectral Poincaré–heat smoothing (Davies, Evans), Courant–Friedrichs–Lewy (CFL) finitedifference stability and staggered wave energy (Courant–Friedrichs–Lewy, Strikwerda, LeVeque),
invariant regions and convex-splitting gradient-flow dissipation (Chueh–Conley–Smoller, Eyre,
Shen–Wang–Wang–Wise), and monotone total-variation diminishing (TVD) conservation-law
contraction (Lax, Crandall–Majda, Harten, Tadmor)—this work unifies them with explicit
non-asymptotic constants, sharp regime transitions, and machine-checked universal proofs
over arbitrary finite grids. First, we establish continuous and discrete 1D Poincaré–Wirtinger
constants, a two-sided mesh-refinement eigenvalue sandwich strict for every finite N ≥ 1 and
asymptotically tight to order (N + 1)−2 with exact leading coefficient π 2 /12, and uniformin-time L2 , sharpened exponential-tail H 1 , and L∞ Dirichlet heat envelopes (Theorem 2.1).
Second, we prove that σ + 2r ≤ 1 is necessary and sufficient for periodic FTUS-CD advection–
diffusion stability and yields the discrete maximum principle; for the periodic leapfrog wave
scheme, we prove exact conservation of the staggered discrete energy E n+1/2 = E 1/2 , establish
n+1/2
n+1/2
the uniform two-sided sandwich (1 − λ2 )Estd
≤ E n+1/2 ≤ Estd
across λ ∈ (0, 1) with
exact attainment on even-N checkerboard modes, and give an elementary proof of exponential checkerboard blowup for all λ > 1 (Theorem 3.1). Third, we prove invariant-interval
preservation for reaction–diffusion equations and unconditional free-energy dissipation with an
explicitly defined nonnegative margin Dn (vanishing iff un+1 = un ) plus [−1, 1] invariance for
Eyre’s Allen–Cahn convex splitting under both periodic and homogeneous Neumann boundary
conditions (Theorem 4.1). Fourth, for periodic viscous Burgers we establish mean conservation,
L∞ monotonicity over all 0 ≤ s ≤ t via the exact (x, u) 7→ (−x, −u) reflection symmetry, and
amplitude-independent L2 decay, paired with Lax–Friedrichs monotonicity, ℓ1 -contraction, and
TVD under CFL λf ≤ 1 (Theorem 5.1). All discrete algebraic, stability, energy-conservation,
convex-splitting, and TVD theorems are machine-checked universally over Fin N → RatQ in a
standalone zero-import Lean 4.36.0 file (lean/NonAsymptoticPDECore.lean: 136 audited public
theorems, 0 sorry, 0 custom axioms), archived alongside an exact-Fraction and deterministic
floating-point Python 3 stdlib-only verifier (10/10 pytest -W error tests passing).

1

Introduction, Attribution, and Verification Architecture

Quantitative stability and dissipation bounds for partial differential equations and their finitedifference discretizations rest on four foundational pillars of twentieth- and twenty-first-century
1


analysis:
(i) spectral Poincaré–Friedrichs–Wirtinger inequalities and parabolic heat-kernel ultracontractivity [6, 5];
(ii) Courant–Friedrichs–Lewy (CFL) von Neumann stability [3, 13] and discrete staggered waveenergy conservation [11];
(iii) positively invariant regions for nonlinear reaction–diffusion equations [1] and unconditionally
gradient-stable convex-splitting time integrators for phase-field models [7, 12]; and
(iv) Cole–Hopf exact integration and nonlinear energy estimates for viscous Burgers [9, 2] together
with monotone, ℓ1 -contractive, total-variation diminishing (TVD) difference schemes for scalar
conservation laws [10, 4, 8, 14].
We emphasize clearly that the underlying mathematical mechanisms in Theorems 2.1–5.1 are
classical and belong to the cited literature above. The contribution of this Version 2 study is a
formally verified, self-contained mechanization and exact-arithmetic synthesis that closes three
recurring gaps between textbook exposition and machine-audited computational science:
1. Standalone Zero-Import Lean 4.36.0 Mechanization: Every discrete summation-byparts identity (periodic, homogeneous Neumann, and homogeneous Dirichlet), finite-mode
spectral Poincaré inequality, Taylor eigenvalue-sandwich core, FTUS-CD stability and Nyquist
instability criterion, leapfrog staggered-energy conservation, CFL energy sandwich, even-N
checkerboard attainment, λ > 1 exponential blowup, periodic and Neumann Eyre convexsplitting dissipation and [−1, 1] maximum principle, Burgers cubic-flux antiderivative identity,
and Lax–Friedrichs discrete maximum principle, ℓ1 -contraction, and TVD theorem is proved
universally over all grid sizes N > 0 and all states u, v : Fin N → RatQ in a standalone
zero-import Lean 4.36.0 module (lean/NonAsymptoticPDECore.lean, compiled with lean
-DwarningAsError=true, 136 audited public theorems, 0 sorry, 0 custom axioms).
2. Tight Non-Asymptotic Refinement: We include exact finite-N vs. asymptotic qualification of the discrete Dirichlet eigenvalue sandwich, a sharpened piecewise-exact H 1 heat bound
2
2
with large-time exponential factor e−νπ t/L , complete coverage of both periodic and homogeneous Neumann boundary conditions in Eyre’s scheme with an explicit sign-characterized
dissipation margin Dn , and complete rigorous justifications of Fourier completeness, termwise
differentiation, Burgers semigroup L∞ monotonicity, and spatial-amplitude reflection symmetry.
3. Self-Contained Reproducibility Archive: All formal proofs, axiom audits (data/lean_
axioms_audit.txt), a Python 3 standard-library-only exact-Fraction and deterministic benchmark verifier (src/verify_pde_v2.py), unit tests (tests/test_pde_v2.py), machine-readable verification report (data/verification_report.json), and vector figures are archived directly inside this
v2 publication bundle with full SHA-256 manifest verification and fully specified closed-form
initial data, domain lengths, grid counts, tolerances, and reference solvers.
Table 1 maps every manuscript theorem to its corresponding machine-checked Lean 4.36.0
theorems.

2

Poincaré–Friedrichs Mesh Sandwiches and Uniform Heat Envelopes

On the interval (0, p
L) (L > 0), consider the Dirichlet Laplacian −∂xx with orthonormal sine
2 (k ≥ 1), together with the
eigenbasis ϕk (x) = 2/L sin(πkx/L) and eigenvalues λk = (πk/L)p
−1/2
complementary orthonormal cosine basis ψ0 (x) = L
, ψk (x) = 2/L cos(πkx/L) (k ≥ 1) of
2


Table 1: One-to-one mapping between manuscript results and standalone Lean 4.36.0 theorems
in lean/NonAsymptoticPDECore.lean (zero external imports, 136 total audited public theorems,
all depending solely on standard axioms [propext, Classical.choice, Quot.sound]).
Manuscript Result

Verified Lean 4.36.0 Theorems (NonAsymptoticPDECore.*)

Grid calculus & SBP

sumFin_shiftPlus, sumFin_shiftMinus, periodic_summation_by_parts,
neumann_summation_by_parts, dirichlet_neg_laplacian_eq_energy,
dirichlet_neg_laplacian_nonneg
discrete_poincare_spectral_lower, taylor_sin_sq_lower_bound, mesh_
refinement_eigenvalue_sandwich, mesh_refinement_eigenvalue_
sandwich_strict
ftus_amplification_sq_identity, ftus_amplification_le_one, ftus_
amplification_gt_one_at_nyquist, ftus_discrete_max_principle
leapfrog_energy_conservation, leapfrog_polarization_identity,
diffPlusPeriodic_normSq_le_four, leapfrog_energy_sandwich,
leapfrog_checkerboard_attainment, leapfrog_checkerboard_
instability, leapfrog_checkerboard_mode_satisfies_scheme
eyre_potential_pointwise_bound, eyre_energy_dissipation_periodic,
eyre_energy_dissipation_neumann, eyre_dissip_nonneg_and_pos_iff_
periodic, eyre_dissip_nonneg_and_pos_iff_neumann, eyre_max_
principle_periodic, eyre_max_principle_neumann
burgers_flux_antiderivative_identity, burgers_flux_derivative_at_
diagonal, burgers_truncation_flux_identity, periodic_telescoping_
sum_zero, lf_commutes_with_shiftPlus, lf_discrete_max_principle,
lf_l1_contraction, lf_tvd

Thm. 2.1(a)
Thm. 3.1(a)
Thm. 3.1(b)

Thm. 4.1(b)

Thm. 5.1(a–b)

N ×N denote the standard second-order finite-difference discretization on
L2 (0, L). Let −∆Dir
h ∈R
N ≥ 1 interior nodes with mesh spacing h = L/(N + 1) and homogeneous Dirichlet endpoints
2
u0 = uN +1 = 0, defined by (−∆Dir
h u)j = (−uj−1 + 2uj − uj+1 )/h (j = 1, . . . , N ).

Theorem 2.1 (Poincaré–Wirtinger Constants, Mesh-Refinement Sandwich, and Uniform Heat
Envelopes). Let L > 0, ν > 0, and N ≥ 1.
(a) Continuous Poincaré–Wirtinger Constants and Discrete Mesh-Refinement Sand2
wich. Every u ∈ H01 (0, L) obeys ∥u∥2L2 ≤ Lπ2 ∥u′ ∥2L2 (attained iff u ∈ span{ϕ1 }), and
R
2
every v ∈ H 1 (0, L) with mean v̄ = L1 0L v dx obeys ∥v − v̄∥2L2 ≤ Lπ2 ∥v ′ ∥2L2 (attained iff
v − v̄ ∈ span{ψ1 }). On the N -point interior grid h = L/(N + 1), the smallest eigenvalue of

(h)
4
π
2
−∆Dir
h is λ1 = h2 sin 2(N +1) , which obeys the strict two-sided finite-N sandwich
π2
1−
12(N + 1)2

!

π2
π2
(h)
<
λ
<
1
L2
L2

(∀N ≥ 1).

(1)

Both inequalities in (1) are strict for every finite N ≥ 1, and the lower bound is asymptotically
tight to order (N + 1)−2 with exact leading coefficient:
(h)

lim (N + 1)

N →∞

2

λ
1 − 21 2
π /L

!

=

π2
.
12

(b) Uniform-in-Time L2 , Sharpened H 1 , and L∞ Heat Envelopes. Let u0 ∈ L2 (0, L) have
P
P∞
2
−νλk t ϕ (x)
sine coefficients ck = ⟨u0 , ϕk ⟩L2 (∥u0 ∥2L2 = ∞
k
k=1 ck ), and let u(x, t) =
k=1 ck e
∞
solve the Dirichlet heat equation ut = νuxx on (0, L) × (0, ∞). Then u ∈ C ([0, L] × (0, ∞)),

3


2

L
and for every t > 0 with transition time t∗ := 2νπ
2,
π2

∥u(t)∥L2 (0,L) ≤ e−ν L2 t ∥u0 ∥L2 (0,L) ,

1


∥u0 ∥L2 (0,L) ,
0 < t ≤ t∗ ,
√
2eνt
∥ux (t)∥L2 (0,L) ≤
π2

π

 e−ν L2 t ∥u0 ∥L2 (0,L) , t ≥ t∗ ,
L s
π2
2
1
∥u(t)∥L∞ (0,L) ≤ e−ν L2 t
+√
∥u0 ∥L2 (0,L) .
L
2πνt
π2

Moreover, the smooth single-expression bound ∥ux (t)∥L2 (0,L) ≤ e−ν L2 t
holds for all t > 0.
Proof. (a) For u ∈ H01 (0, L), integration by parts against ψk (x) =
boundary values u(0) = u(L) = 0 gives
L

⟨u′ , ψk ⟩L2 = u(x)ψk (x) 0 +


πk
L

Z L
0

p

q

(2)
(3)

(4)

π2
1
+ 2eνt
∥u0 ∥L2 (0,L)
L2

2/L cos(πkx/L) (k ≥ 1) with

u(x)ϕk (x) dx =

p

λk ck ,

while ⟨u′ , ψ0 ⟩L2 = L−1/2 (u(L) − u(0)) = 0. By completeness of the orthonormal cosine baP∞
P∞ 2
2
sis {ψk }k≥0 in L2 (0, L) [6], Parseval’s identity yields ∥u′ ∥2L2 =
k=1 λk ck ≥ λ1
k=1 ck =
2
2
1
(π/L) ∥u∥L2 , with equality iff ck = 0 for all k ≥ 2. Analogously, for v ∈ H (0, L) with cosine coefficients dk = ⟨v, ψk ⟩L2 (k ≥ 1), integration by parts against the orthonormal sine basis
{ϕk }k≥1 (which vanishes at x = 0, L) gives
L

⟨v ′ , ϕk ⟩L2 = v(x)ϕk (x) 0 −


πk
L

Z L
0

v(x)ψk (x) dx = − λk dk .
p

∞
2
2
2
2
By completeness of {ϕk }k≥1 in L2 (0, L), ∥v ′ ∥2L2 = ∞
k=1 λk dk ≥ λ1
k=1 dk = (π/L) ∥v − v̄∥L2 ,
with equality iff dk = 0 for all k ≥ 2.
(m)
For −∆Dir
= sin(πmj/(N + 1)) (m = 1, . . . , N ) form an
h , direct substitution verifies that wj

P

(h)

P

4
πm
2
orthogonal eigenbasis of RN with eigenvalues λm = h22 1−cos( Nπm
+1 ) = h2 sin 2(N +1) , minimized


3

at m = 1. Setting θ := 2(Nπ+1) ∈ (0, π/4], the strict alternating Taylor bounds 0 < θ− θ6 < sin θ < θ
√
(valid for all θ ∈ (0, 6)) and the polynomial identity (θ − θ3 /6)2 − θ2 (1 − θ2 /3) = θ6 /36 > 0
(formally checked in Lean taylor_sin_sq_lower_bound) give
θ

2

θ2
1−
3

!

< θ

2

θ2
1−
6

!2

< sin2 θ < θ2 .
2

Multiplying by 4/h2 = 4(N + 1)2 /L2 and using 4θ2 /h2 = π 2 /L2 and θ2 /3 = 12(Nπ+1)2 yields (1)
(formalized in Lean mesh_refinement_eigenvalue_sandwich and strictly in mesh_refinement_eigenvalue_
sandwich_strict).

λ

(h)

Expanding sin2 θ = θ2 − 13 θ4 + O(θ6 ) as θ → 0 gives (N + 1)2 1 − π21/L2 =

π2
−2
12 + O((N + 1) ).


(b) Fix any δ > 0 and integers m, r ≥ 0. Because |ck | ≤
∥u0 ∥L2 and λk = (πk/L)2 , the k-th term
p
of ∂tr ∂xm u(x, t) is bounded uniformly on [0, L]×[δ, ∞) by 2/L∥u0 ∥L2 (νλk )r (πk/L)m e−νλk δ , which
is summable over k ≥ 1 by the ratio test. By the Weierstrass M -test, termwise differentiation
is justified to all orders
on [0, L] × (0, ∞), so u ∈ C ∞ ([0, L] × (0, ∞)) solves ut = νuxx with
√
P∞
ux (x, t) = k=1 ck λk e−νλk t ψk (x).
P∞ 2 −2νλ t
k
Parseval’s identity gives ∥u(t)∥2L2 =
≤ e−2νλ1 t ∥u0 ∥2L2 (proving (2)) and
k=1 ck e
P
∞
∥ux (t)∥2L2 = k=1 λk e−2νλk t c2k . Consider g(s) := se−2νts for s ≥ λ1 , whose derivative g ′ (s) =
(1 − 2νts)e−2νts vanishes at s∗ = (2νt)−1 . If 0 < t ≤ t∗ = (2νλ1 )−1 , then s∗ ≥ λ1 and
4


sups≥λ1 g(s) = g(s∗ ) = (2eνt)−1 ; if t ≥ t∗ , then g ′ (s) ≤ 0 for all s ≥ λ1 , so sups≥λ1 g(s) = g(λ1 ) =
λ1 e−2νλ1 t . Taking square roots proves (3) (note both branches agree at t = t∗ , and equality holds
for all t ≥ t∗ wheneveru0 ∈ span{ϕ1 }). Writing λk e−2νλk t = e−2νλ1 t λ1 + (λk − λ1 ) e−2ν(λk −λ1 )t ≤
e−2νλ1 t λ1 + (2eνt)−1 pgives the smooth single-expression bound.
For (4), |ϕk (x)| ≤ 2/L and Cauchy–Schwarz yield, for every x ∈ (0, L),
r

|u(x, t)| ≤

∞
2 X
|ck |e−νλk t ≤
L k=1

r

∞
X

2
L

!1/2

e

−2νλk t

∥u0 ∥L2 .

k=1
2

Setting c := 2νπ 2 t/L2 > 0, monotonicity of y 7→ e−cy on [0, ∞) and y = 1 + z (z ≥ 0, so
y 2 = 1 + 2z + z 2 ≥ 1 + z 2 ) yield
∞
X
k=1

e

−ck2

≤ e

−c

+

Z ∞

e

−cy 2

1

Multiplying by 2/L, substituting L1

q

dy ≤ e

−c

+e

−c

Z ∞

−cz 2

e
0

−c

dz = e


1
1+
2

r 

π
.
c

π
√1
c = 2πνt , and taking square roots proves (4).

Remark 2.2 (Short-time L∞ constant vs. whole-line heat kernel). As t → 0+ , (4) behaves as
−1/2 e−x2 /(4νt) obeys
(2πνt)−1/4 ∥u0 ∥L2 , whereas the exact 1D whole-line heat kernel Kt (x) = (4πνt)
√
∥Kt ∗ u0 ∥L∞ ≤ ∥Kt ∥L2 ∥u0 ∥L2 = (8πνt)−1/4 ∥u0 ∥L2 [5]. The exact factor 2 discrepancy arises
transparently because (4) replaces |ϕk (x)|2 = L2 sin2 (πkx/L) by its uniform envelope 2/L rather
√
than its spatial average 1/L, trading this factor 2 in the short-time prefactor for a three-line
elementary
proof that remains tight as t → ∞ (recovering the exact first-eigenmode ceiling
p
2
2
2/L e−νπ t/L ∥u0 ∥L2 ).

3

Exact CFL Stability and Conserved Discrete Wave Energy

Consider a uniform N -point periodic grid (N ≥ 1, spacing h > 0) with periodic index arithmetic
modulo N , forward/backward shifts (S± w)j = wj±1 , differences (D+ w)j = (wj+1 − wj )/h and
P −1
(D− w)j = (wj − wj−1 )/h, discrete inner product ⟨u, v⟩h := h N
j=0 uj vj , and norm ∥u∥h :=
p
⟨u, u⟩h . Periodic summation by parts gives ⟨D− D+ u, v⟩h = −⟨D+ u, D+ v⟩h (formalized in Lean
periodic_summation_by_parts).
For the advection–diffusion PDE ut + aux = νuxx (a ∈ R, ν ≥ 0), the Forward-Time
Upwind-Advection Central-Diffusion (FTUS-CD) scheme [13, 11] with σ := |a|∆t/h ≥ 0 and
r := ν∆t/h2 ≥ 0 advances
un+1
= (1 − σ − 2r)unj + (σ1a≥0 + r)unj−1 + (σ1a<0 + r)unj+1 .
j

(5)

For the 1D wave equation utt = c2 uxx (c > 0), the central-difference leapfrog scheme with Courant
number λ := c∆t/h > 0 advances un+1 = 2un − un−1 + c2 ∆t2 D− D+ un .
Theorem 3.1 (FTUS-CD Stability Criterion, Leapfrog Wave-Energy Sandwich, Attainment, and
Blowup).
(a) Necessary and Sufficient Advection–Diffusion CFL Condition. For any a ∈ R and
ν ≥ 0 with σ + 2r > 0, the FTUS-CD amplification factor G(θ) = 1 − (σ + 2r)(1 − cos θ) −
i sgn(a)σ sin θ satisfies supθ∈[−π,π] |G(θ)| ≤ 1 if and only if
σ + 2r ≤ 1.

(6)

Whenever (6) holds, FTUS-CD preserves the exact discrete maximum principle mink u0k ≤
unj ≤ maxk u0k and is ℓ2 -non-expansive: ∥un ∥h ≤ ∥u0 ∥h for all n ≥ 0.
5


(b) Conserved Leapfrog Wave Energy, Uniform CFL Sandwich, Attainment, and
Instability. Along every periodic leapfrog solution, set v n+1/2 := (un+1 − un )/∆t and
ūn+1/2 := 12 (un+1 + un ). Then the staggered discrete energy
E n+1/2 :=

1 n+1/2 2 c2
∥v
∥h + ⟨D+ un+1 , D+ un ⟩h
2
2

(7)

is conserved identically: E n+1/2 = E 1/2 for all n ≥ 0. Defining the nonnegative midpoint
2
n+1/2
standard energy Estd
:= 12 ∥v n+1/2 ∥2h + c2 ∥D+ ūn+1/2 ∥2h , for every N ≥ 1 and λ = c∆t/h ∈
(0, 1),
n+1/2

(1 − λ2 ) Estd

n+1/2

≤ E n+1/2 = E 1/2 ≤ Estd

n+1/2

≤ (1 + λ2 ) Estd

(∀n ≥ 0),

(8)

n+1/2

whence Estd
≤ (1 − λ2 )−1 E 1/2 uniformly for all n ≥ 0. On every even-N periodic grid
(N = 2m, m ≥ 1), the lower constant (1 − λ2 ) is attained identically by the checkerboard state
u0j = −∆t(−1)j , u1j = ∆t(−1)j (whereas for odd N , maxk sin2 (πk/N ) = cos2 (π/(2N )) < 1 so
n+1/2

the lower inequality is strict for every state with Estd
> 0). Moreover, for every λ > 1 on
any even-N periodic grid, the checkerboard mode unj = an (−1)j with a0 = 1, a1 = −(2λ2 − 1)
satisfies (−1)n an ≥ (2λ2 − 1)n → ∞, proving exponential instability.
Proof. (a) Set s := 1 − cos θ ∈ [0, 2] and α := σ + 2r > 0. Using sin2 θ = 2s − s2 ,
h

i

|G(θ)|2 = (1 − αs)2 + σ 2 (2s − s2 ) = 1 + s (α2 − σ 2 )s − 2(α − σ 2 ) .
Since α2 − σ 2 = 4r(σ + r) ≥ 0, the affine function g(s) := (α2 − σ 2 )s − 2(α − σ 2 ) is non-decreasing
on [0, 2] with maxs∈[0,2] g(s) = g(2) = 2α(α − 1). Thus α ≤ 1 implies g(s) ≤ 0 and |G(θ)|2 ≤ 1
on [−π, π], whereas α > 1 gives |G(π)|2 = 1 + 4α(α − 1) > 1 at the Nyquist mode θ = π
(formalized in Lean ftus_amplification_le_one and ftus_amplification_gt_one_at_nyquist). When
α ≤ 1, the three stencil weights in (5) are nonnegative and sum to 1, yielding the discrete
maximum principle (Lean ftus_discrete_max_principle), while discrete Parseval’s identity yields
∥un+1 ∥h ≤ (maxθ |G(θ)|)∥un ∥h ≤ ∥un ∥h .
(b) Taking the ⟨·, ·⟩h inner product of (v n+1/2 − v n−1/2 )/∆t = c2 D− D+ un with 12 (v n+1/2 +
v n−1/2 ) = (un+1 − un−1 )/(2∆t), multiplying by ∆t, and summing by parts gives
1 n+1/2 2 1 n−1/2 2
c2
∥v
∥h − ∥v
∥h = − ⟨D+ un , D+ un+1 − D+ un−1 ⟩h
2
2
2
c2
c2
= − ⟨D+ un+1 , D+ un ⟩h + ⟨D+ un , D+ un−1 ⟩h ,
2
2
proving E n+1/2 = E n−1/2 = E 1/2 by induction (Lean leapfrog_energy_conservation). Applying
a−b 2
2
n+1 and b = D un (with a − b = ∆t D v n+1/2 )
polarization ⟨a, b⟩h = ∥ a+b
+
+
2 ∥h − ∥ 2 ∥h to a = D+ u
yields
c2 ∆t2
n+1/2
E n+1/2 = Estd
−
∥D+ v n+1/2 ∥2h
8
(Lean leapfrog_polarization_identity). Since (a − b)2 ≤ 2a2 + 2b2 and S+ is unitary on the periodic
grid, ∥D+ w∥2h ≤ h42 ∥w∥2h (Lean diffPlusPeriodic_normSq_le_four), giving
0 ≤

c2 ∆t2
c2 ∆t2 n+1/2 2
λ2 n+1/2 2
n+1/2
∥D+ v n+1/2 ∥2h ≤
∥v
∥
=
∥v
∥h ≤ λ2 Estd ,
h
2
8
2h
2

which proves (8) (Lean leapfrog_energy_sandwich).
For even N = 2m, the checkerboard vector χj = (−1)j satisfies S+ χ = −χ, D+ χ = − h2 χ, and
D− D+ χ = − h42 χ. Setting u0 = −∆t χ and u1 = ∆t χ gives ū1/2 = 0, v 1/2 = 2χ, ∥D+ v 1/2 ∥2h =
6


1/2
4
∥v 1/2 ∥2h , and hence E 1/2 = (1 − λ2 )Estd identically (Lean leapfrog_checkerboard_attainment).
h2
Finally, when λ > 1, let b := 2λ2 − 1 > 1. Along the checkerboard ansatz unj = an χj , the leapfrog
scheme reduces to an+1 = 2(1 − 2λ2 )an − an−1 = −2b an − an−1 . Setting xn := (−1)n an with

a0 = 1, a1 = −b yields x0 = 1, x1 = b, and xn+2 = 2b xn+1 − xn . By induction, xn+1 ≥ b xn ≥
xn > 0 implies xn+2 ≥ (2b − 1)xn+1 ≥ b xn+1 , hence (−1)n an = xn ≥ bn → ∞ (Lean leapfrog_
checkerboard_instability, with the full grid-update bridge formalized in leapfrog_checkerboard_mode_
satisfies_scheme).

4

Reaction–Diffusion Invariant Intervals and Unconditional Eyre
Dissipation

Consider a smooth reaction–diffusion PDE ut = νuxx + f (u) (ν > 0) posed either on the periodic
torus Ω = TL = R/LZ or on the interval Ω = (0, L) with homogeneous Neumann boundary
conditions ux (0, t) = ux (L, t) = 0 [1]. For the discrete Allen–Cahn equation with double-well
potential W (z) = 14 (z 2 − 1)2 and interface width ε > 0 on an N -point uniform grid (N ≥ 1,
h > 0), define the discrete difference operator and Laplacian (Dh , ∆h ) in both boundary-condition
settings:
• Periodic BCs: with periodic indices modulo N , (Dh u)j = (uj+1 − uj )/h and (∆h u)j =
(uj+1 − 2uj + uj−1 )/h2 ;
• Homogeneous Neumann BCs: (Dh u)j = (uj+1 −uj )/h for 0 ≤ j ≤ N −2 with (Dh u)N −1 =
0, and (∆h u)j = (uR − 2uj + uL )/h2 with reflected ghost values u−1 = u0 and uN = uN −1 .
In both settings, discrete summation by parts ⟨∆h u, v⟩h = −⟨Dh u, Dh v⟩h holds identically (formalized in Lean periodic_summation_by_parts and neumann_summation_by_parts). Define the discrete
free energy
N
−1
X
ε2
W (uj ).
Eε,h [u] :=
∥Dh u∥2h + h
2
j=0
Given un ∈ RN and any ∆t > 0, Eyre’s first-order convex-splitting scheme [7, 12] computes
un+1 ∈ RN by solving
un+1 − un
= ε2 ∆h un+1 − (un+1 )3 + un ,
(9)
∆t
with (un+1 )3 acting componentwise.
Theorem 4.1 (Invariant Intervals and Unconditional Eyre Free-Energy Dissipation under Periodic
and Neumann BCs).
(a) Continuous Invariant Interval (Periodic and Neumann BCs). Let Ω be either TL or
(0, L) with homogeneous Neumann boundary conditions ux (0, t) = ux (L, t) = 0. Let f ∈ C 1 (R)
satisfy f (a) ≥ 0 ≥ f (b) for constants a < b, and let u ∈ C 2,1 (Ω × [0, T ]) solve ut = νuxx + f (u)
with a ≤ u(x, 0) ≤ b on Ω. Then a ≤ u(x, t) ≤ b for all (x, t) ∈ Ω × [0, T ].
(b) Existence, Uniqueness, Unconditional Energy Dissipation, and [−1, 1] Invariance
for Eyre Splitting (Periodic and Neumann BCs). For either periodic or homogeneous
Neumann boundary conditions, and for every N ≥ 1, h > 0, ∆t > 0, ε > 0, and un ∈ RN ,
the nonlinear system (9) admits a unique solution un+1 ∈ RN . Defining the explicit step
dissipation margin
Dn :=


1
1
ε2
+
∥un+1 − un ∥2h + ∥Dh (un+1 − un )∥2h ,
∆t 2
2


7

(10)


we have Dn ≥ 0 (with Dn > 0 if and only if un+1 =
̸ un , and Dn = 0 at discrete equilibria
un+1 = un ), and the exact unconditional free-energy dissipation inequality
Eε,h [un+1 ] + Dn ≤ Eε,h [un ].

(11)

Moreover, if ∥un ∥∞ ≤ 1, then ∥un+1 ∥∞ ≤ 1 for every ∆t > 0.
Proof. (a) Set M := maxΩ×[0,T ] |u| < ∞ and Lf := max|s|≤M +|a|+|b| |f ′ (s)|. Define the C 1
convex truncation ϕ(z) := 12 max(z, 0)2 , whose derivative ϕ′ (z) = max(z, 0) is Lipschitz with
weak derivative ϕ′′ (z) = 1z>0 a.e. Putting w := u − b and integrating by parts over Ω, the
boundary term ν ϕ′ (w)ux ∂Ω vanishes identically both on TL (by periodicity) and on (0, L) (since
ux (0, t) = ux (L, t) = 0). Hence
d
dt

Z
Ω

ϕ(w) dx =

Z
Ω

ϕ′ (w) νuxx + f (u) dx = −ν


Z
{u>b}

u2x dx +

Z
{u>b}

(u − b)f (u) dx.

d
On
{u > b}, f (u) ≤ f (b) + Lf (u − b) ≤ Lf (u − b), so dt
Ω ϕ(w) dx ≤ 2Lf Ω ϕ(w) dx. Since
R
Ω ϕ(u(·, 0) − b) dx = 0, Grönwall’s inequality forces ϕ(u − b) ≡ 0, i.e. u ≤ b. Applying the identical
e := −u with fe(s) := −f (−s) (obeying fe(−a) = −f (a) ≤ 0 and the same boundary
argument to u
conditions) yields u ≥ a.
(b) In both boundary-condition settings, −∆h is symmetric positive semidefinite by summation
by parts, so (9) is the unique stationarity condition ∇Φ(v) = 0 of the strictly convex, coercive
functional

N
−1 
X
ε2
1 4
1
n 2
2
n
∥v − u ∥h + ∥Dh v∥h + h
v − uj vj ,
Φ(v) :=
2∆t
2
4 j
j=0

R

R

h
h
whose Hessian ∆t
I + hε2 (−∆h ) + 3h diag(vj2 ) ⪰ ∆t
I ≻ 0 is uniformly positive definite; thus un+1
exists and is unique. Split W (z) = Wc (z) − We (z) with convex Wc (z) = 14 z 4 + 14 and We (z) = 12 z 2 .
For every u, v ∈ R, the exact algebraic identity


1
1
1
W (v)−W (u) = (v 3 −u)(v −u)− (v −u)2 − (v −u)2 2v 2 +(v +u)2 ≤ (v 3 −u)(v −u)− (v −u)2
2
4
2

holds pointwise (Lean eyre_potential_pointwise_bound). For the gradient term, the algebraic identity
1
1
2
2
2
2 (∥a∥h − ∥b∥h ) = ⟨a, a − b⟩h − 2 ∥a − b∥h and summation by parts give

ε2
ε2
∥Dh v∥2h − ∥Dh u∥2h = −ε2 ⟨∆h v, v − u⟩h − ∥Dh (v − u)∥2h .
2
2

Setting v = un+1 , u = un , summing the pointwise potential inequality with weight h, and
substituting (9) yields (11) (formalized for both BCs in Lean eyre_energy_dissipation_periodic and
1
eyre_energy_dissipation_neumann). Since ∆t
+ 12 > 0, Dn ≥ 0 always and Dn > 0 ⇐⇒ un+1 ̸= un
(Lean eyre_dissip_nonneg_and_pos_iff_periodic and eyre_dissip_nonneg_and_pos_iff_neumann).
Finally, let j∗ ∈ arg max0≤j<N un+1
. Under both periodic and reflected Neumann stencils,
j
n+1
n+1 )
every neighbor of j∗ is ≤ un+1
,
so
(∆
> 1 while ∥un ∥∞ ≤ 1, then
j∗ ≤ 0. If uj∗
hu
j∗
n+1 3
n
n
(un+1
j∗ − uj∗ )/∆t > 0, whereas the right-hand side of (9) at j∗ is ≤ −(uj∗ ) + uj∗ < −1 + 1 = 0,
a contradiction. By the analogous argument at arg minj un+1
, ∥un+1 ∥∞ ≤ 1 (Lean eyre_max_
j
principle_periodic and eyre_max_principle_neumann).

5

Viscous Burgers Decay and Lax–Friedrichs TVD Contraction

Consider first the 1D periodic viscous Burgers equation ut + ∂x ( 12 u2 ) = νuxx (ν > 0) on TL =
R/LZ [9, 2], and second a general scalar conservation law ut + f (u)x = 0 (f ∈ C 1 (R)) discretized
on an N -point periodic grid (N ≥ 1, h > 0) by the Lax–Friedrichs scheme [10, 4, 8, 14]:
un+1
=
j


1 n
∆t
(uj+1 + unj−1 ) −
f (unj+1 ) − f (unj−1 ) .
2
2h

8

(12)


Define the periodic discrete total variation TV(u) :=
P −1
h N
j=0 |uj |.

PN −1
j=0

|uj+1 − uj | and ℓ1 -norm ∥u∥ℓ1 ,h :=

Theorem 5.1 (Viscous Burgers L2 Decay and Lax–Friedrichs Monotone TVD / ℓ1 Contraction).
(a) Nonlinear-Amplitude-Independent Viscous Burgers Decay and L∞ Monotonicity.
Let u ∈ C 2,1 (TL × [0, T ]) solve ut + ( 12 u2 )x = νuxx (ν > 0). Then:
(i) the spatial mean ū := L1

R

TL u(x, t) dx is conserved in time;
∞
(ii) the L norm is non-increasing over all time intervals: ∥u(t)∥

all 0 ≤ s ≤ t ≤ T ; and

L∞ (TL ) ≤ ∥u(s)∥L∞ (TL ) for

(iii) the L2 deviation decays exponentially at the linear diffusion rate independently of ∥u0 ∥L∞ :
2

∥u(t) − ū∥L2 (TL ) ≤ e−ν(2π/L) t ∥u0 − ū∥L2 (TL )

(∀t ∈ [0, T ]).

(13)

(b) Lax–Friedrichs Monotonicity, TVD, and ℓ1 Contraction. Let u0 , v 0 ∈ [m, M0 ]N and
set M := supz∈[m,M0 ] |f ′ (z)| (more generally, any Lipschitz constant of f on [m, M0 ]). Under
the CFL condition λf := M ∆t/h ≤ 1, the Lax–Friedrichs iterates (12) satisfy, for every n ≥ 0,
m ≤ min u0k ≤ unj ≤ max u0k ≤ M0 ,
k

k
n+1

∥u

TV(un+1 ) ≤ TV(un ),

(14)
(15)

− v n+1 ∥ℓ1 ,h ≤ ∥un − v n ∥ℓ1 ,h .

d
Proof. (a) Integrating ut = ∂xR(νux − 12 u2 ) over TL gives dt
TL u dx = 0, proving mean conservation.
Setting w := u − ū, we have TL w dx = 0 and the exact cubic-flux antiderivative identity

R

Z

w ∂x


TL

1 2
2u


dx =

Z

(u − ū) u ux dx =


Z

∂x
TL

TL

1 3 1 2
u − ū u dx = 0
3
2


(the polynomial antiderivative identity ∂u 31 u3 − 12 ū u = (u − ū)u is formally checked in Lean
burgers_flux_antiderivative_identity and burgers_flux_derivative_at_diagonal). Consequently,

2

d
dt


1
∥w(t)∥2L2
2


=

Z
TL


w νwxx − ∂x ( 12 u2 ) dx = −ν∥wx (t)∥2L2


≤ −ν

2π
L

2

∥w(t)∥2L2 ,

where the final step is the periodic Wirtinger inequality (all nonzero Fourier modes on TL satisfy
|k| ≥ 1 with eigenvalues (2πk/L)2 ≥ (2π/L)2 ). Grönwall’s inequality yields (13).
For L∞ monotonicity over an arbitrary subinterval [s, T ] (0 ≤ s ≤ T ), put Ks := ∥u(·, s)∥L∞ (TL )
and test the PDE on [s, T ] with ϕ′ (u − Ks ) = (u − Ks )+ := max(u − Ks , 0). Using
the truncation
Ks
1
3
2
flux antiderivative identity (u − Ks )+ u ux = ∂x 3 (u − Ks )+ + 2 (u − Ks )+ (Lean burgers_
truncation_flux_identity), the convective integral vanishes on TL and integration by parts gives
d
dt

1
(u − Ks )2+ dx = −ν
2
TL

Z

Z
{u>Ks }

u2x dx ≤ 0

(∀t ∈ [s, T ]).

Since (u(·, s) − Ks )+ ≡ 0, we obtain u(x, t) ≤ Ks for all t ∈ [s, T ]. For the lower bound
e(x, t) := −u(−x, t) satisfies
u(x, t) ≥ −Ks , note that the spatial-and-amplitude reflection u
et = −ut (−x, t), u
ex = +ux (−x, t), u
exx = −uxx (−x, t), and therefore
u
et + u
eu
ex − ν u
exx = − ut + u ux − νuxx (−x, t) = 0,
u


e(·, s)∥L∞ = Ks (note that pure sign negation −u(x, t) without spatial reflection x 7→ −x
with ∥u
e gives −u(−x, t) ≤
does not preserve the Burgers equation). Applying the upper-bound proof to u
Ks , i.e. u(x, t) ≥ −Ks , establishing ∥u(t)∥L∞ ≤ ∥u(s)∥L∞ for all 0 ≤ s ≤ t ≤ T .

9


(b) Write un+1
= H(unj−1 , unj+1 ) with H(y, z) := 12 (y + z) − ∆t
j
2h (f (z) − f (y)). For all y, z ∈
1
∆t ′
1
1
∆t ′
[m, M0 ], ∂y H = 2 (1 + h f (y)) ≥ 2 (1 − λf ) ≥ 0 and ∂z H = 2 (1 − h f (z)) ≥ 21 (1 − λf ) ≥ 0, while
H(c, c) = c; induction immediately yields the discrete maximum principle in (14) (the general
Lipschitz proof is formalized in Lean lf_discrete_max_principle).
For ℓ1 -contraction (15), since un , v n ∈ [m, M0 ]N by the maximum principle, the mean-value
theorem on [m, M0 ] gives f (unk ) − f (vkn ) = cnk (unk − vkn ) with |cnk | ≤ M at every node k and time
level n (for merely Lipschitz f , set cnk := (f (unk ) − f (vkn ))/(unk − vkn ) when unk ̸= vkn and 0 otherwise).
Hence
n,+ n
n,− n
n
n
un+1
− vjn+1 = wj−1
(uj−1 − vj−1
) + wj+1
(uj+1 − vj+1
),
j

wkn,± :=

n
1 ± ∆t
h ck
.
2

Because λf = M ∆t/h ≤ 1, both weights satisfy wkn,± ≥ 0 and wkn,+ + wkn,− = 1. Taking absolute
values and summing over j = 0, . . . , N − 1 modulo N yields
N
−1
X

|un+1
− vjn+1 | ≤
j

j=0

N
−1
X

n,+ n
n
wj−1
|uj−1 − vj−1
|+

j=0

=

N
−1
X

N
−1
X

n,− n
n
wj+1
|uj+1 − vj+1
|

j=0

(wkn,+ + wkn,− )|unk − vkn | =

k=0

N
−1
X

|unk − vkn |,

k=0

proving (15) (Lean lf_l1_contraction). Finally, initialize v 0 := S+ u0 ∈ [m, M0 ]N , where (S+ u)j =
uj+1 is the cyclic shift. Since (12) is translation-invariant and commutes with S+ (Lean lf_commutes_
with_shiftPlus), induction gives v n = S+ un ∈ [m, M0 ]N for every n ≥ 0, and (15) immediately
implies
1
1
TV(un+1 ) = ∥S+ un+1 − un+1 ∥ℓ1 ,h ≤ ∥S+ un − un ∥ℓ1 ,h = TV(un ),
h
h
proving (14) (Lean lf_tvd).

6

Formal Verification, Exact-Rational Checks, and Complete
Quantitative Benchmarks

All archived artifacts in this v2 bundle are verified independently in three complementary layers:
1. Lean 4.36.0 Kernel Audit (lean/NonAsymptoticPDECore.lean): Compiles cleanly with
zero external imports and lean -DwarningAsError=true. All 136 public theorems (including the 36 grid-calculus and PDE theorems listed in Table 1) are audited via #print
axioms in data/lean_axioms_audit.txt and depend strictly on standard axioms [propext,
Classical.choice, Quot.sound] with zero sorry.
2. Exact-Rational Python Verification (src/verify_pde_v2.py, stdlib only): Using
Python’s exact fractions.Fraction arithmetic (zero floating-point rounding), we verify
periodic, Neumann, and Dirichlet summation by parts across N ∈ {5, 8, 16}; FTUS-CD
stability and Nyquist blowup (|G(π)|2 = 36/25 > 1); exact zero-drift leapfrog conservation
(E n+1/2 − E 1/2 = 0 over 40 exact rational steps with E 1/2 = 10243/240), exact checkerboard
1/2
ratio E 1/2 /Estd = 16/25 = 1 − (3/5)2 , and exact checkerboard growth ≥ (47/25)n at λ = 6/5;
exact single-step Eyre dissipation E[v] + Dn ≤ E[u] for both periodic and Neumann BCs
at ∆t = 4 (plus Dn = 0 at u = v = 1); and exact multi-step Lax–Friedrichs TVD and
ℓ1 -contraction for f (u) = u2 /2 at λf = 4/5.
3. Deterministic Benchmarks & Test Suite (tests/test_pde_v2.py): All 10 unit tests
pass under pytest -W error in under 1 s. Every benchmark uses explicit closed-form initial
data (no uninspected random seeds), summarized below and in Table 2:
10


• Benchmark 1 (Thm. 2.1): Mesh sandwich: L = 1, N ∈ {4, 8, 16, 32, 64, 128}; scaled
(h)
relative gap (N + 1)2 (1 − λ1 /λ1 ) increases monotonically from 0.81172 (N = 4) to 0.82245
(N = 128), converging to π 2 /12
p ≈ 0.82247. Dirichlet heat: L = 1, ν = 0.05, exact 5-mode
P5
initial datum
√ u0 (x) = k=1 ck 2/L sin(kπx/L) with (c1 , . . . , c5 ) = (1.5, −1.2, 0.9, −0.6, 0.4)
(∥u0 ∥L2 = 5.02 ≈ 2.2405), transition time t∗ = L2 /(2νπ 2 ) ≈ 1.0132, evaluated analytically
on M = 2001 uniform spatial nodes at t = 10−3 and t = 3.0.
• Benchmark 2 (Thm. 3.1): FTUS-CD: periodic [0, 1], N = 64, a = 1.0, ν = 0.02, σ + 2r =
0.90, u0j = sin(2πj/N ) + 0.5 cos(6πj/N ), 100 steps (∥u∥h : 0.7906 → 0.4725, discrete maximum
principle satisfied). Leapfrog wave: periodic [0, 2π] (L = 2π), N = 64 (h = 2π/64), c = 1.0, λ =
0.6 (∆t = 0.6h), 160 steps (and 400 steps in unit tests), initial data u0j = sin(xj )+0.4 cos(3xj )+
0.25 sin(8xj ), vj0 = 0.5 cos(2xj ) − 0.3 sin(5xj ), u1j = u0j + ∆t vj0 + 12 c2 ∆t2 (D− D+ u0 )j .
• Benchmark 3 (Thm. 4.1): Allen–Cahn on L = 2π, N = 64 (h = 2π/64), ε = 0.3, explicit
diffusion CFL ∆tCFL = h2 /(2ε2 ) ≈ 0.05355, initial datum u0j = 0.6 sin(xj ) + 0.3 cos(3xj ) −
0.05 sin(5xj ) (∥u0 ∥∞ ≈ 0.8664 ≤ 1), tested under both periodic and homogeneous Neumann
BCs at ∆t = 0.2 (3.74× CFL, 40 steps) and ∆t = 4.0 (74.7× CFL, 20 steps). Each nonlinear
step (9) is solved via exact Newton iteration (Thomas/Sherman–Morrison tridiagonal solves)
to residual tolerance ∥∇Φ(un+1 )∥∞ < 10−13 (achieved ≤ 9.07 × 10−14 ).
• Benchmark 4 (Thm. 5.1): Viscous Burgers: periodic T2π (L = 2π), ν = 0.15, explicit
√ initial
datum u0 (x) = 0.5 + 1.5 sin(x) + 0.8 cos(2x) − 0.4 sin(3x) (ū = 0.5, ∥u0 − ū∥L2 = 3.05π ≈
3.0955, ∥u0 ∥L∞ = 2.2000), evaluated to t = 2.0 via the exact analytical Cole–Hopf Fourier
transform [9, 2] (K = 64 Fourier modes, N = 256 quadrature points) and cross-checked against
an explicit conservative finite-difference solver in tests/test_pde_v2.py. Lax–Friedrichs:
periodic [0, 2π] (L = 2π), N = 128, Burgers flux f (u) = 12 u2 on [−1.5, 1.5] (M = 1.5), CFL
λf = 0.8, 100 steps, explicit pair u0j = 0.9 sin(xj ) + 0.5 sgn(sin(2xj )) and vj0 = u0j + 0.15 cos(xj ).

Table 2: Quantitative verification across Theorems 2.1–5.1 (src/verify_pde_v2.py and
data/verification_report.json). Every parameter, domain length L, grid size N , flux, and
solver tolerance is explicitly specified in Section 6.
Theorem

Regime / Parameters

Baseline / Scale

Certified Theorem Bound

Thm. 2.1(a)
Thm. 2.1(b)
Thm. 3.1(a)
Thm. 3.1(b)
Thm. 4.1(b)
Thm. 5.1(a)
Thm. 5.1(b)

Dirichlet mesh L = 1, N = 4 → 128
Heat ν = 0.05, L = 1, M = 2001
FTUS-CD L = 1, N = 64, σ + 2r = 0.90
Leapfrog L = 2π, N = 64, λ = 0.6
Eyre AC L = 2π, N = 64, ε = 0.3
Burgers L = 2π, ν = 0.15, N = 256
LF f (u) = 12 u2 , L = 2π, N = 128

λ1 = π 2 ≈ 9.8696
∥u0 ∥L2 = 2.241; t = 10−3 /3.0
∥u0 ∥h = 0.7906, 100 steps
E 1/2 = 9.983, 160 steps
∆t = 4.0 (74.7× CFL), tol 10−13
∥u0 − ū∥L2 = 3.095, t = 2.0
λf = 0.8, M = 1.5, 100 steps

(1 − 12(Nπ+1)2 )λ1 < λ1 < λ1
L∞ ≤ 17.12/0.887; H 1 ≤ 135.9/1.602
∥un ∥h ≤ ∥u0 ∥h , max principle
Estd /E 1/2 ≤ 1.5625, |∆E| = 0
E[un+1 ] + Dn ≤ E[un ], ∥u∥∞ ≤ 1
L2 (2) ≤ 2.293, ∥u(t)∥∞ ↓
TV(un ) ↓, ℓ1 ↓, DMP on [−1.5, 1.5]

2

(h)

Exact / Empirical
Gap ·(N + 1)2 : 0.8117 → 0.8225
4.807/0.483; 15.64/1.072
∥u100 ∥h = 0.4725, DMP exact
Max 1.0335 (|∆E| = 1.24 × 10−14 )
Per: 1.200 → 0.565; Neu: 1.199 → 0.282
Cole–Hopf 1.421; ∥u∥∞ : 2.200 → 1.281
TV : 7.510 → 3.571; ℓ1 : 0.600 → 0.272

As displayed in Figures 1 and 2, every numerical trajectory satisfies its certified non-asymptotic
envelope to full precision, including unconditional Eyre dissipation at 74.7× explicit CFL for
both periodic and Neumann boundary conditions and machine-precision leapfrog wave-energy
conservation (1.25 × 10−15 relative drift over 160 steps and 3.56 × 10−16 over 400 steps).

7

Conclusion

We have delivered a self-contained, formally verified synthesis of four classical non-asymptotic
1D PDE stability and dissipation frameworks: continuous/discrete Poincaré–Wirtinger meshrefinement sandwiches and uniform L2 /sharpened-H 1 /L∞ heat envelopes; necessary and sufficient
FTUS-CD CFL stability paired with exact conserved leapfrog wave-energy sandwiches, even-N
checkerboard attainment, and λ > 1 exponential blowup; reaction–diffusion invariant intervals
and unconditional Eyre Allen–Cahn dissipation with explicit margin Dn under both periodic
and homogeneous Neumann boundary conditions; and periodic viscous Burgers L2 /L∞ decay
paired with Lax–Friedrichs monotonicity, ℓ1 -contraction, and TVD. Every discrete algebraic and
11


(a) 1D Dirichlet Heat (ν = 0.05, L = 1)

(b) Periodic Leapfrog Wave (λ = 0.6, N = 64)
/E 1/2 (smooth IC)

Ceiling (1 − λ 2)−1 = 1.5625
2

n + 1/2

/E 1/2

L
t * = 2νπ
2

Energy ratio Estd

Norm / Certified Envelope

n + 1/2

Estd

1.6

102

101

Certified L ∞ bound (Thm. 2.1b)
Exact ‖u(t)‖L ∞
Sharp H 1 bound (exp. tail)

100

Exact ‖ux(t)‖L 2

Lower floor E n + 1/2/E 1/2 = 1

1.5
1.4
1.3

Max |ΔE| = 1.24 × 10−14
(exact ℚ drift = 0)

1.2
1.1

Certified L 2 decay

1.0

Exact ‖u(t)‖L 2

10

−3

10

−2

10

−1

10

0

0

20

40

60

80

100

120

140

160

Leapfrog step n

Time t

Figure 1: (a) Theorem 2.1(b): 1D Dirichlet heat equation (ν = 0.05, L = 1, 5-mode explicit
initial datum), confirming the uniform L∞ bound, the sharpened piecewise-exact H 1 envelope
with exponential tail beyond t∗ = L2 /(2νπ 2 ), and exact L2 spectral decay. (b) Theorem 3.1(b):
periodic leapfrog wave equation (L = 2π, N = 64, λ = 0.6, 160 steps), showing machine-precision
energy conservation (|∆E| ≤ 1.24 × 10−14 ; exact Q drift = 0 in src/verify_pde_v2.py) and
n+1/2
uniform containment of Estd /E 1/2 ∈ [1, (1 − λ2 )−1 ] = [1, 1.5625].

(b) Viscous Burgers (L = 2π) & LF TVD (N = 128)

Periodic, Δt = 0.2 (3.7 × CFL)

2

Exact Cole–Hopf ‖u(t) − u‖
̄ L2

Neumann, Δt = 0.2 (3.7 × CFL)

Lax–Friedrichs TV(u n) (λf = 0.8)

Neumann, Δt = 4.0 (74.7 × CFL)

1.0

Burgers ‖u(t) − u‖
̄ L 2(2π)

Discrete free energy ε, h[u n]

Burgers ceiling e −ν(2π/L) t‖u0 − u‖
̄ L2

3.00

Periodic, Δt = 4.0 (74.7 × CFL)

0.8

0.6
[u n + 1] + Dn ≤ [u n]
‖u n‖∞ ≤ 1, tol < 10−13

0.4

2.75

7.5
7.0
6.5

2.50

6.0

2.25

5.5

2.00

5.0
4.5

1.75

Lax–Friedrichs TV(u n)

(a) Unconditional Eyre Allen–Cahn (ε = 0.3, N = 64)
1.2

4.0
1.50
3.5
0

5

10

15

20

25

30

35

40

0.00

Eyre step n

0.25

0.50

0.75

1.00

1.25

1.50

1.75

2.00

Burgers time t (scaled LF step n/50)

Figure 2: (a) Theorem 4.1(b): unconditional Eyre convex-splitting Allen–Cahn free-energy
dissipation (L = 2π, N = 64, ε = 0.3, Newton tolerance 10−13 ) for both periodic and homogeneous
Neumann boundary conditions at ∆t = 0.2 (3.7× explicit CFL) and ∆t = 4.0 (74.7× explicit
CFL), strictly obeying Eε,h [un+1 ] + Dn ≤ Eε,h [un ] with Dn defined in (10) and ∥un ∥∞ ≤ 1. (b)
Theorem 5.1: periodic viscous Burgers L2 deviation decay (L = 2π, ν = 0.15, exact Cole–Hopf
2
solution) beneath e−ν(2π/L) t ∥u0 − ū∥L2 (left axis) alongside monotone Lax–Friedrichs totalvariation contraction TV(un ) for f (u) = u2 /2 at N = 128, λf = 0.8 (right axis).

12


finite-grid theorem is formally proved universally in standalone zero-import Lean 4.36.0 (136
audited public theorems, 0 sorry, 0 custom axioms), and every benchmark is deterministically
verified in an archived Python 3 stdlib-only suite.

References
[1] K. N. Chueh, Charles C. Conley, and Joel A. Smoller. Positively invariant regions for systems
of nonlinear diffusion equations. Indiana University Mathematics Journal, 26(2):373–392,
1977.
[2] Julian D. Cole. On a quasi-linear parabolic equation occurring in aerodynamics. Quarterly
of Applied Mathematics, 9(3):225–236, 1951.
[3] Richard Courant, Kurt Friedrichs, and Hans Lewy. Über die partiellen Differenzengleichungen
der mathematischen Physik. Mathematische Annalen, 100(1):32–74, 1928.
[4] Michael G. Crandall and Andrew Majda. Monotone difference approximations for scalar
conservation laws. Mathematics of Computation, 34(149):1–21, 1980.
[5] E. Brian Davies. Heat Kernels and Spectral Theory, volume 92 of Cambridge Tracts in
Mathematics. Cambridge University Press, Cambridge, 1989.
[6] Lawrence C. Evans. Partial Differential Equations, volume 19 of Graduate Studies in
Mathematics. American Mathematical Society, Providence, RI, 2nd edition, 2010.
[7] David J. Eyre. Unconditionally gradient stable time marching the Cahn–Hilliard equation. In
Computational and Mathematical Models of Microstructural Evolution, volume 529 of MRS
Symposium Proceedings, pages 39–46, 1998.
[8] Ami Harten. High resolution schemes for hyperbolic conservation laws. Journal of Computational Physics, 49(3):357–393, 1983.
[9] Eberhard Hopf. The partial differential equation ut + uux = µuxx . Communications on Pure
and Applied Mathematics, 3(3):201–230, 1950.
[10] Peter D. Lax. Weak solutions of nonlinear hyperbolic equations and their numerical computation. Communications on Pure and Applied Mathematics, 7(1):159–193, 1954.
[11] Randall J. LeVeque. Finite Difference Methods for Ordinary and Partial Differential Equations:
Steady-State and Time-Dependent Problems. SIAM, Philadelphia, PA, 2007.
[12] Jie Shen, Cheng Wang, Xiaoming Wang, and Steven M. Wise. Second-order convex splitting
schemes for gradient flows with Ehrlich–Schwoebel type energy: application to thin film
epitaxy. SIAM Journal on Numerical Analysis, 50(1):105–125, 2012.
[13] John C. Strikwerda. Finite Difference Schemes and Partial Differential Equations. SIAM,
Philadelphia, PA, 2nd edition, 2004.
[14] Eitan Tadmor. A review of numerical methods for nonlinear partial differential equations.
Bulletin of the American Mathematical Society, 49(4):507–554, 2012.

13
