# Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Quark-Gluon Plasma Energy Density, Pressure, and Enthalpy Anisotropy: Chiral Static-Magnetic Floors, Exact 2D and 1D SU(2)/SU(3) Algebraic Equations of State, and Volume-Independent 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/](https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/ARR-2026-4KD9JT8Z049YBTE3-v1.pdf](https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/ARR-2026-4KD9JT8Z049YBTE3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4KD9JT8Z049YBTE3` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** quark-gluon plasma equation of state, lattice QCD enthalpy anisotropy, finite-temperature staggered fermions, chiral static-magnetic Matsubara floor, 1D SU(3) thermal pressure, Peter-Weyl Parseval positivity, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.07/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731148](https://doi.org/10.5281/zenodo.24731148) · **ARK:** [ark:/77985/a1arr20264kd9jt8z049ybte3.v1](https://n2t.net/ark:/77985/a1arr20264kd9jt8z049ybte3.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Quark-Gluon Plasma Energy Density, Pressure, and Enthalpy Anisotropy: Chiral Static-Magnetic Floors, Exact 2D and 1D SU(2)/SU(3) Algebraic Equations of State, and Volume-Independent 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-4KD9JT8Z049YBTE3 (v1). https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/ https://doi.org/10.5281/zenodo.24731148

```bibtex
@article{arr_2026_4kd9jt8z049ybte3,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Quark-Gluon Plasma Energy Density, Pressure, and Enthalpy Anisotropy: Chiral Static-Magnetic Floors, Exact 2D and 1D SU(2)/SU(3) Algebraic Equations of State, and Volume-Independent 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4KD9JT8Z049YBTE3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/},
  doi     = {10.5281/zenodo.24731148},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for finite-temperature quark kinetic energy densities, thermal pressures, and ultraviolet-finite quark-gluon plasma (QGP) enthalpy anisotropies in SU(N) lattice QCD (N >= 2) with staggered fermions on D-dimensional even periodic-spatial / anti-periodic-temporal tori T_{N_s}^{D-1} x T_{N_tau} (N_s, N_tau >= 4, T = 1/N_tau). First, at every beta >= 0 and N_f >= 0 (m > 0), we prove reality, the exact configuration-wise energy-condensate sum rule m*Sigma(U) + sigma_sp(U) + eps_F(U) = 1, universal bounds |eps_F(U)| <= 1/(2m), |sigma_sp(U)| <= (D-1)/(2m), and 0 <= 1 - m*Sigma(U) <= D^2/(m^2 + D^2); moreover, in arbitrary static non-Abelian magnetic backgrounds (U_D = I_N), anticommutation {D_D, D_sp} = 0 yields strictly positive Matsubara floors and ceilings valid down to the exact chiral limit m = 0. Second, we derive purely algebraic closed forms in 2D free staggered theory (with 7 exact rational checkpoints A_F^{2D} = 1/5, 1/7, 1/6, 7/45 at m = 0 and 1/9, 1/20, 1/27 at m > 0) and in 1D anti-periodic SU(2) and SU(3) N_f = 2 lattice QCD via exact rational Weyl polynomials and Peter-Weyl Parseval positivity E_P^{(N)}(T) >= 1 + 4u^2 > 1. Third, in 4D Bakry-Emery lattice QCD (kappa_QCD > 0), Hilbert-Schmidt duality proves ||grad_HS eps_F||_HS^2 <= (m^2 + 2m + 2)/(2 m^4 NV) and ||grad_HS A_F||_HS^2 <= (5m^2 + 24m + 36)/(9 m^4 NV), yielding volume-independent O((NV)^{-1}) variance and Herbst concentration. All 24 benchmark rows are certified at 140 digits, cross-checked by 4/4 pytest, and checked as discrete inequalities in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR FINITE-TEMPERATURE
LATTICE QCD QUARK–GLUON PLASMA ENERGY DENSITY, PRESSURE,
AND ENTHALPY ANISOTROPY: CHIRAL STATIC-MAGNETIC FLOORS,
EXACT 2D AND 1D SU(2)/SU(3) ALGEBRAIC EQUATIONS OF STATE, AND
VOLUME-INDEPENDENT 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems for finite-temperature
quark kinetic energy densities, thermal pressures, and ultraviolet-finite quark–gluon plasma (QGP)
enthalpy anisotropies in SU(N) lattice QCD (N ≥2) with staggered fermions on D-dimensional
even periodic-spatial / anti-periodic-temporal tori Λ = TD−1
Ns
× TNτ (Ns, Nτ ≥4, temperature
T = 1/Nτ). Decomposing the staggered Dirac operator as D(U) = mI + Dsp(U) + DD(U), we
study the temporal kinetic density εF (U) :=
1
NV Tr(DD(U)G(U)), spatial kinetic density σsp(U) :=
1
NV Tr(Dsp(U)G(U)), and QGP enthalpy anisotropy AF (U) := εF (U)−
1
D−1σsp(U). First, at every
gauge coupling β ≥0 and flavor number Nf ≥0 (m > 0), we prove reality (εF (U), σsp(U) ∈R),
the exact configuration-wise energy–condensate sum rule mΣ(U) + σsp(U) + εF (U) ≡1, and uni-
versal bounds |εF (U)| ≤
1
2m, |σsp(U)| ≤D−1
2m , and 0 ≤1 −mΣ(U) ≤
D2
m2+D2 ; moreover, in arbi-
trary static non-Abelian (D −1)-dimensional magnetic backgrounds (UD = IN), anticommutation
{DD, Dsp} = 0 yields strictly positive Matsubara floors and ceilings
1
Nτ
∑
r
sin2 ωr
m2+(D−1)2+sin2 ωr ≤
εF (Usp, IN) ≤
1
Nτ
∑
r
sin2 ωr
m2+sin2 ωr valid down to the exact chiral limit m = 0.
Second, we de-
rive purely algebraic closed forms in two benchmark settings: (i) in 2D free staggered theory
(Ns ∈{4, 6, 8, 12}, Nτ ∈{4, 6, 8}), yielding exact rational checkpoints A2D
F
= 1/5, 1/7, 1/6, 7/45 at
m = 0 and 1/9, 1/20, 1/27 at m > 0; and (ii) in 1D anti-periodic SU(2) and SU(3) lattice QCD
with Nf = 2 dynamical flavors, yielding exact rational Weyl-polynomial expectations for ⟨ε1D
F ⟩N
and the UV-subtracted thermal pressure exponential EP (T) := 22NZN(cosh(Nτµ))e−2NNτ µ > 1.
Third, in 4D strong-coupling Bakry–Émery lattice QCD (κQCD := N( 1
2 −24γ) −Nf m+1
2m2 > 0,
γ := β/N 2), Hilbert–Schmidt duality via ∥dDD∥2
HS = 1
2∥ηtmp∥2
HS and ∥dDsp∥2
HS = 1
2∥ηsp∥2
HS proves
∥∇HSεF (U)∥2
HS ≤
m2+2m+2
2m4NV
and ∥∇HSAF (U)∥2
HS ≤
5m2+24m+36
9m4NV
, yielding volume-independent
O((NV )−1) variance and sub-Gaussian Herbst concentration. All 24 benchmark rows are certi-
fied in 140-digit purely algebraic interval arithmetic, cross-checked by 4/4 numerical and 4D SU(3)
finite-difference tests, and checked as discrete inequalities in standalone zero-axiom Lean 4.36.0.
1. Introduction and Main Contributions
Determining the equation of state—energy density ε(T), pressure p(T), and entropy density
s(T) = (ε + p)/T—of the quark–gluon plasma (QGP) is a central program of finite-temperature
lattice QCD [16, 7, 11, 6, 10, 5, 3]. In the staggered fermion formulation [12, 9, 14, 8] on a D-
dimensional finite-temperature torus Λ = TD−1
Ns
× TNτ (T = 1/Nτ), differentiating the partition
function with respect to the temporal versus spatial lattice spacings expresses the fermionic enthalpy
density εF + pF = TsF directly in terms of the anisotropy between the temporal and spatial
quark kinetic traces εF (U) :=
1
NV Tr(DD(U)G(U)) and σsp(U) :=
1
NV Tr(Dsp(U)G(U)), namely
AF (U) := εF (U) −
1
D−1σsp(U). Because the ultraviolet divergence cancels between temporal and
spatial derivatives, AF (U) vanishes in the T →0 infinite-volume limit (Ns, Nτ →∞) without
requiring an external zero-temperature subtraction.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
This paper establishes three cluster-expansion-free non-perturbative theorems governing εF (U),
σsp(U), AF (U), and the thermal pressure:
• Theorem 2.1 (Configuration-wise sum rule, all-coupling bounds, and chiral
static-magnetic floors): For every U ∈SU(N)|E|, β ≥0, Nf ≥0, and m > 0, we
prove εF (U), σsp(U) ∈R, mΣ(U) + σsp(U) + εF (U) ≡1, |εF (U)| ≤
1
2m, |σsp(U)| ≤D−1
2m ,
and 0 ≤1 −mΣ(U) ≤
D2
m2+D2 . Furthermore, for arbitrary static non-Abelian (D −1)-
dimensional magnetic backgrounds (UD = IN), anticommutation {DD, Dsp} = 0 establishes
explicit strictly positive Matsubara lower and upper envelopes on εF (Usp, IN) valid even in
the exact chiral limit m = 0.
• Theorem 3.1 (Exact 2D thermal QGP anisotropy and exact 1D SU(2)/SU(3)
Nf = 2 algebraic equations of state): We derive purely algebraic quadratic-radical
closed forms for ε2D
F , σ2D
sp , and A2D
F
across Ns ∈{4, 6, 8, 12} and Nτ ∈{4, 6, 8} (including
exact chiral m = 0 rational checkpoints A2D
F
= 1/5, 1/7, 1/6, 7/45 and massive checkpoints
1/9, 1/20, 1/27), alongside exact rational Weyl-polynomial expectations for 1D anti-periodic
SU(2) and SU(3) Nf = 2 quark energy density ⟨ε1D
F ⟩N and UV-subtracted thermal pressure
exponential EP (T) := 22NZN(cosh(Nτµ))e−2NNτµ > 1.
• Theorem 4.1 (Volume-independent 4D Bakry–Émery concentration for εF and
AF ): Whenever κQCD > 0, Hilbert–Schmidt duality combining explicit link variations
with propagator variations proves ∥∇HSεF (U)∥2
HS ≤
m2+2m+2
2m4NV
and ∥∇HSAF (U)∥2
HS ≤
5m2+24m+36
9m4NV
, yielding volume-independent O((NV )−1) variance ceilings and sub-Gaussian
Herbst concentration for both observables.
Organization. Section 2 defines εF , σsp, and AF and proves Theorem 2.1. Section 3 proves
Theorem 3.1 for the 2D thermal lattice and 1D SU(2)/SU(3) Nf = 2 models. Section 4 proves
Theorem 4.1 via Bakry–Émery logarithmic Sobolev inequalities. Section 5 reports all 24 certified
140-digit / exact rational rows (Tables 1–3) and Figure 1. Section 6 documents reproducibility, 4/4
independent cross-checks, standalone zero-axiom Lean 4.36.0 checking of exported discrete bounds,
and physical scope boundaries.
2. Energy–Condensate Sum Rule and Chiral Static-Magnetic Matsubara Floors
Let Λ := TD−1
Ns
× TNτ (D ≥2, Ns, Nτ ≥4 even, Vs := ND−1
s
, V := VsNτ, |E| = DV ), with
gauge links Uµ(x) ∈SU(N) (N ≥2), staggered phases ηµ(x) := (−1)
∑µ−1
ν=1 xν (η1 ≡1), anti-periodic
temporal boundary sign σ+
µ (x) := −1 if µ = D and xD = Nτ −1 else +1 (σ−
µ (x) := σ+
µ (x −ˆµ)),
and site parity ϵ(x) := (−1)
∑D
µ=1 xµ. Split the staggered Dirac operator D(U) = mI + Dhop(U) =
mI + Dsp(U) + DD(U) (m ≥0) into its spatial (µ < D) and temporal (µ = D) hopping parts:
Dsp(U)ψ

(x) := 1
2
D−1
X
µ=1
ηµ(x)

Uµ(x)ψ(x + ˆµ) −Uµ(x −ˆµ)†ψ(x −ˆµ)

,
(1)
DD(U)ψ

(x) := 1
2ηD(x)

σ+
D(x)UD(x)ψ(x + ˆD) −σ−
D(x)UD(x −ˆD)†ψ(x −ˆD)

.
(2)
Both Dsp and DD are skew-Hermitian and ϵ-anticommuting (D†
sp = −Dsp = ϵDspϵ, D†
D = −DD =
ϵDDϵ), with operator norms ∥DD(U)∥op ≤1, ∥Dsp(U)∥op ≤D −1, and ∥Dhop(U)∥op ≤D. For
m > 0, det D(U) ≥mNV > 0, SF (U) := −Nf ln det D(U) is globally real-analytic, dµQCD(U) :=
Z−1
QCD exp(−SW (U) −SF (U)) Q
e dHaar(Ue) (SW := −β
N
P
p∈P Re Tr Up, γ := β/N2) is strictly pos-
itive, and G(U) := D(U)−1 satisfies ϵG(U)ϵ = G(U)†.


QUARK–GLUON PLASMA ENERGY DENSITY, PRESSURE, AND ENTHALPY BOUNDS
3
Whenever D(U) is invertible, define the chiral condensate, temporal and spatial quark kinetic
densities, and QGP enthalpy anisotropy:
Σ(U) :=
1
NV Tr G(U),
εF (U) :=
1
NV Tr
DD(U)G(U)

,
(3)
σsp(U) :=
1
NV Tr
Dsp(U)G(U)

,
AF (U) := εF (U) −
1
D −1σsp(U).
(4)
Denote the fermionic Matsubara frequencies by ωr := (2r + 1)π/Nτ (r = 0, . . . , Nτ −1).
Theorem 2.1 (Energy–Condensate Sum Rule, All-Coupling Bounds, and Chiral Static-Magnetic
Floors). Let D ≥2, N ≥2, and Ns, Nτ ≥4 be even.
(1) Reality and exact configuration-wise sum rule: For every m > 0 and every U ∈
SU(N)|E|, εF (U), σsp(U), AF (U) ∈R, and
m Σ(U) + σsp(U) + εF (U) = 1,
AF (U) =
D
D −1εF (U) −1 −m Σ(U)
D −1
.
(5)
(2) All-coupling uniform bounds: For every m > 0 and every U ∈SU(N)|E| (and hence
under µQCD at every β ≥0 and Nf ≥0),


εF (U)


 ≤
1
2m,


σsp(U)


 ≤D −1
2m ,
0 ≤1 −m Σ(U) ≤
D2
m2 + D2 .
(6)
(3) Chiral static-magnetic Matsubara floors and ceilings (m ≥0): Let U = (Usp, IN) be
any static gauge configuration whose spatial links Uµ(x, xD) = Uµ(x) ∈SU(N) (µ < D) are
independent of xD and whose temporal links are UD ≡IN. Then for every m ≥0 (including
the exact chiral limit m = 0), D(Usp, IN) is invertible with D†D ⪰(m2 +sin2(π/Nτ))I > 0,
both εF (Usp, IN) > 0 and σsp(Usp, IN) ≥0, and
εlb(m, D, Nτ) := 1
Nτ
Nτ−1
X
r=0
sin2 ωr
m2 + (D −1)2 + sin2 ωr
≤εF (Usp, IN) ≤1
Nτ
Nτ−1
X
r=0
sin2 ωr
m2 + sin2 ωr
.
(7)
Proof. For part (1), using ϵDDϵ = −DD = D†
D and ϵGϵ = G†,
Tr(DDG) = Tr(G†D†
D) = Tr(ϵGϵ · ϵDDϵ) = Tr(GDD) = Tr(DDG),
so εF (U) ∈R, and identically σsp(U) ∈R.
Taking
1
NV Tr of (mI + Dsp + DD)G = I yields
mΣ(U) + σsp(U) + εF (U) = 1, and substituting σsp = 1 −mΣ −εF into AF = εF −
1
D−1σsp
gives (5).
For part (2), write H := D†D = m2I −D2
hop ⪰m2I and G = (mI −Dhop)H−1.
Because
ϵDDϵ = −DD while ϵH−1ϵ = H−1, Tr(mDDH−1) = 0, leaving
εF (U) = −1
NV Tr
DDDhopH−1
.
Since Dhop is skew-Hermitian with spectrum {±iλj} (λj ∈[0, D]), ∥DhopH−1∥op ≤supλ≥0
λ
m2+λ2 =
1
2m, and ∥DD∥op ≤1 gives |εF (U)| ≤∥DD∥op∥DhopH−1∥op ≤
1
2m; replacing DD by Dsp (∥Dsp∥op ≤
D −1) gives |σsp(U)| ≤
D−1
2m .
Likewise, 1 −mΣ(U) =
1
NV
P
j
λ2
j
m2+λ2
j ∈[0,
D2
m2+D2 ] since u 7→
u/(m2 + u) is increasing on [0, D2].
For part (3), when Uµ(x, xD) = Uµ(x) (µ < D) and UD ≡IN, Dsp acts purely on spatial
coordinates (x, a) while DD = ηD(x) ⊗∂ap
D acts on xD multiplied by the spatial parity ηD(x) =
(−1)
∑D−1
µ=1 xµ, which anticommutes with every spatial hopping shift x 7→x± ˆµ. Hence {DD, Dsp} =
0, so D2
hop = D2
sp+D2
D and H = m2I−D2
sp−D2
D. Diagonalizing the anti-periodic temporal difference
operator ∂ap
D into Matsubara modes ωr = (2r + 1)π/Nτ (−D2
D = sin2 ωr ≥sin2(π/Nτ) > 0)


4
LLUÍS ERIKSSON
decouples H into blocks m2 + sin2 ωr −D2
sp ⪰(m2 + sin2(π/Nτ))I > 0, ensuring invertibility
even at m = 0.
Using Tr(DDDspH−1) = 0 (since DDDsp = −DspDD is Hermitian traceless
on each eigenspace, or directly because Tr(DDDspH−1) = Tr(DspH−1DD) = Tr(DspDDH−1) =
−Tr(DDDspH−1) as DD commutes with H) yields
εF (Usp, IN) =
1
NV
Nτ−1
X
r=0
TrCNVs

sin2 ωr
m2 + sin2 ωr −D2sp

,
σsp(Usp, IN) =
1
NV
Nτ−1
X
r=0
TrCNVs

−D2
sp
m2 + sin2 ωr −D2sp

.
Since 0 ⪯−D2
sp ⪯(D −1)2I, every eigenvalue of −D2
sp lies in [0, (D −1)2], proving σsp ≥0
and (7).
□
3. Exact 2D Thermal Anisotropy and 1D SU(2)/SU(3) Nf = 2 Equations of State
Theorem 3.1 (Exact 2D Thermal QGP Anisotropy and 1D SU(2)/SU(3) Nf = 2 Algebraic
Solutions). Let Ns, Nτ ≥4 be even.
(1) Exact 2D thermal QGP observables (m ≥0): On TNs × TNτ at U ≡I, set pj :=
2πj/Ns, mj :=
q
m2 + sin2 pj, and µj := arcsinh(mj). Then for every m ≥0 (interpreting
the mj = 0 summand at m = 0, sin pj = 0 by its continuous limit 1 in ε2D
F
and 0 in σ2D
sp ),
ε2D
F
= 1 −1
Ns
Ns−1
X
j=0
mj tanh
 Nτ
2 µj

q
m2
j + 1
,
σ2D
sp = 1
Ns
Ns−1
X
j=0
sin2 pj tanh
 Nτ
2 µj

mj
q
m2
j + 1
,
(8)
A2D
F
= ε2D
F −σ2D
sp = 1 −1
Ns
Ns−1
X
j=0
(m2 + 2 sin2 pj) tanh
 Nτ
2 µj

mj
q
m2
j + 1
.
(9)
For Ns ∈{4, 6, 8, 12}, (8)–(9) are purely algebraic in quadratic radicals of m. In particular,
exact rational checkpoints occur at Nτ = 4 and Nτ = 6:
A2D
F (0, 6, 4) = 1
5,
A2D
F (0, 6, 6) = 1
7,
A2D
F (0, 8, 4) = 1
6,
A2D
F (0, 12, 4) = 7
45,
A2D
F
1
2, 6, 4

= 1
9,
A2D
F
1
2, 6, 6

= 1
20,
A2D
F (1, 6, 4) = 1
27.
(10)
Note that A2D
F (m, Ns, Ns) > 0 even at Nτ = Ns because temporal boundary conditions are
anti-periodic whereas spatial boundary conditions are periodic; A2D
F
→0 as Ns, Nτ →∞
jointly.
(2) Exact 1D SU(2) and SU(3) Nf = 2 quark energy density and thermal pressure:
On TNτ (Nτ ≥4 even, anti-periodic BCs, m > 0, µ := arcsinh(m), c := cosh(Nτµ),
S := sinh(Nτµ)) with Nf = 2 Haar-weighted measure ∝(det D1(W))2 dW (det D1(W) =
2(1−Nτ)N QN
a=1(c + cos θa) [4, 15]), the exact normalized Weyl partition polynomials are
Z2(c) = c4 + 3
2c2 + 1
8,
Z3(c) = c6 −1
2c4 + c3 + 3
16c2 −3
8c + 1
8.
(11)
The exact Nf = 2 quark energy density and UV-subtracted thermal pressure exponential
E(N)
P
(T) := exp
Nτ∆p1D
F (T)

(where ∆p1D
F (T) :=
1
Nτ ln ZN(c) −limNτ→∞
1
Nτ ln ZN(c) +
2N
Nτ ln 2) are given algebraically by
⟨ε1D
F ⟩N = 1 −
mS
√
m2 + 1
Z′
N(c)
2NZN(c),
E(N)
P
(T) := 22NZN(c) e−2NNτµ > 1.
(12)


QUARK–GLUON PLASMA ENERGY DENSITY, PRESSURE, AND ENTHALPY BOUNDS
5
As Nτ →∞(T →0), ⟨ε1D
F ⟩N →1 −
m
√
m2+1 and E(N)
P
(T) →1 exponentially for every
N ≥2.
Proof. For part (1), by Theorem 2.1(3) at U ≡I (−D2
sp has eigenvalues sin2 pj, j = 0, . . . , Ns −1),
ε2D
F
=
1
NsNτ
Ns−1
X
j=0
Nτ−1
X
r=0
sin2 ωr
m2
j + sin2 ωr
,
σ2D
sp =
1
NsNτ
Ns−1
X
j=0
Nτ−1
X
r=0
sin2 pj
m2
j + sin2 ωr
.
When mj = 0 (m = 0, sin pj = 0), sin2 ωr/(0 + sin2 ωr) = 1 and 0/ sin2 ωr = 0. When mj > 0,
using
sin2 ωr
m2
j+sin2 ωr = 1−
m2
j
m2
j+sin2 ωr and the exact anti-periodic Matsubara sum
1
Nτ
PNτ−1
r=0
1
m2
j+sin2 ωr =
tanh( Nτ
2 µj)
mj
√
m2
j+1 (from the t = 0 Green’s function F0(mj) of (m2
j + 1
2)gt −1
4(gt+2 +gt−2) = δt,0) yields (8)–
(9). Since tanh(2µj) =
2mj
√
m2
j+1
2m2
j+1
and tanh(3µj) =
mj(4m2
j+3)
√
m2
j+1(4m2
j+1), the factor
q
m2
j + 1 cancels
completely at Nτ = 4 and Nτ = 6 for every rational m2
j, giving exact rational expressions; direct
arithmetic for Ns ∈{6, 8, 12} establishes all seven values in (10) (for instance, at (m, Ns, Nτ) =
(0, 6, 4), the two zero modes contribute 1 to εF and 0 to σsp, while the four modes with sin2 pj = 3/4
have 2m2
j + 1 = 5/2, contributing 1 −3/2
5/2 = 2
5 to εF and 3/2
5/2 = 3
5 to σsp, whence εF = 3
5, σsp = 2
5,
and AF = 1
5).
For part (2), in 1D with Polyakov loop W having eigenvalues {eiθa}N
a=1, differentiating ln det D1(W) =
(1−Nτ)N ln 2+ PN
a=1 ln(c+cos θa) with respect to m (using dµ
dm =
1
√
m2+1 and dc
dm =
NτS
√
m2+1) gives
Σ1D(W) =
1
NNτ
∂
∂m ln det D1(W) =
S
√
m2+1 · 1
N
PN
a=1(c + cos θa)−1. By the 1D sum rule ε1D
F (W) =
1 −mΣ1D(W) and Weyl integration on SU(2) (weight
2
π sin2 θ dθ on [0, π]) and SU(3) (weight
1
6(2π)2
Q
a<b |eiθa −eiθb|2 dθ1 dθ2 with θ3 = −θ1 −θ2), we obtain (11) and ⟨1
N
P
a(c + cos θa)−1⟩N =
Z′
N(c)
2NZN(c), yielding the first equation in (12). For the pressure exponential, setting u := e−Nτµ ∈(0, 1)
gives 2(c + cos θa)e−Nτµ = 1 + 2u cos θa + u2 = |1 + ueiθa|2, so
E(N)
P
(T) =
Z
SU(N)
N
Y
a=1


1 + ueiθa


4 dW =
Z
SU(N)


f(W)


2 dW,
f(W) :=
N
Y
a=1
(1 + ueiθa)2 = 1 + 2u Tr W + O(u2).
By Peter–Weyl Parseval orthogonality on SU(N), since the trivial character coeﬀicient has constant
term 1 (with non-negative O(u2) corrections) and the fundamental character coeﬀicient is 2u, we
have E(N)
P
(T) ≥1+4u2 > 1 for every u > 0 and every N ≥2 (specifically E(2)
P (T) = 1+10u2+O(u4)
and E(3)
P (T) = 1 + 4u2 + O(u3)). As Nτ →∞, u = e−Nτµ →0 gives E(N)
P
(T) = 1 + O(u2) →1 and
⟨ε1D
F ⟩N →1 −
m
√
m2+1.
□
4. Volume-Independent 4D Bakry–Émery Concentration for εF and AF
Let Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, V = N3
s Nτ, |E| = 4V ).
Endowing SU(N)|E| with
the bi-invariant Hilbert–Schmidt metric (RicHS = N
2 I) and setting γ := β/N2 ≥0, let κQCD :=
N( 1
2 −24γ) −Nf m+1
2m2 . For bare quark mass m > 0, define the exact rational squared gradient
prefactors
Bε(m) := m2 + 2m + 2
2m4
,
BA(m) := 5m2 + 24m + 36
9m4
.
(13)


6
LLUÍS ERIKSSON
Theorem 4.1 (Volume-Independent 4D Bakry–Émery Concentration for εF and AF ). Assume
κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ∈Z≥0, γ = β/N2 ≥0, m > 0). Then
µQCD satisfies LSI(κQCD), and for every U ∈SU(N)|E| and every u > 0:
(1) Uniform Hilbert–Schmidt gradient ceilings:


∇HSεF (U)


2
HS ≤Bε(m)
NV
,


∇HSAF (U)


2
HS ≤BA(m)
NV
.
(14)
(2) Volume-independent variance and sub-Gaussian Herbst concentration:
With
cε(m) :=
κQCD
2Bε(m) and cA(m) :=
κQCD
2BA(m),
NV VarµQCD
εF

≤Bε(m)
κQCD
,
NV VarµQCD
AF

≤BA(m)
κQCD
,
(15)
µQCD
|εF −E[εF ]| ≥u

≤2e−cε(m)NV u2,
µQCD
|AF −E[AF ]| ≥u

≤2e−cA(m)NV u2.
(16)
Proof. The curvature lower bound RicHS + HessHS(SW + SF ) ⪰κQCDI follows from the Bakry–
Émery criterion [1, 13, 2] exactly as for staggered lattice QCD (| HessHS SW (η, η)| ≤24γN∥η∥2
HS
since Ns, Nτ ≥4 implies each 4D link lies in 6 distinct plaquettes; | HessHS SF (η, η)| ≤Nf m+1
2m2 ∥η∥2
HS
via ∥D′∥2
HS = 1
2∥η∥2
HS, ∥D′′∥1 ≤∥η∥2
HS, ∥G−∥op ≤
1
2m, and Tr(mH−1D′′) = 0 by ϵ-chiral symme-
try), establishing LSI(κQCD).
For part (1), differentiate εF (U) =
1
NV Tr(D4G) and AF (U) =
1
NV Tr((D4 −1
3Dsp)G) along
Ue(τ) = eτηeUe (η = (ηsp, ηtmp) ∈su(N)|E|). Writing D′ = dDsp[ηsp] + dD4[ηtmp], Kε := GD4G,
and KA := G(D4 −1
3Dsp)G, the product rule yields
dεF [η] =
1
NV Tr

(G −Kε) dD4[ηtmp] −Kε dDsp[ηsp]

,
dAF [η] =
1
NV Tr

(G −KA) dD4[ηtmp] −
1
3G + KA

dDsp[ηsp]

.
Each oriented link e contributes a 2 × 2 site block to dD with prefactor 1
2, so ∥dD4[ηtmp]∥2
HS =
1
2∥ηtmp∥2
HS and ∥dDsp[ηsp]∥2
HS =
1
2∥ηsp∥2
HS.
Applying the Hilbert–Schmidt Cauchy–Schwarz in-
equality twice (| Tr(AB)+Tr(CE)|2 ≤(∥A∥2
HS +∥C∥2
HS)(∥B∥2
HS +∥E∥2
HS)) together with ∥M∥2
HS ≤
NV ∥M∥2
op gives


dεF [η]


2 ≤
1
2NV

∥G −Kε∥2
op + ∥Kε∥2
op

∥η∥2
HS,


dAF [η]


2 ≤
1
2NV

∥G −KA∥2
op +


1
3G + KA


2
op

∥η∥2
HS.
Using ∥G∥op ≤m−1, ∥D4∥op ≤1, and ∥Dsp∥op ≤3 gives ∥Kε∥op ≤m−2, ∥G −Kε∥op ≤m+1
m2 ,
∥KA∥op ≤(1 + 1
3 · 3)m−2 =
2
m2 , ∥G −KA∥op ≤m+2
m2 , and ∥1
3G + KA∥op ≤m+6
3m2 . Substituting these
bounds yields
1
2
"m + 1
m2
2
+ 1
m4
#
= m2 + 2m + 2
2m4
= Bε(m),
1
2
"m + 2
m2
2
+
m + 6
3m2
2#
= 5m2 + 24m + 36
9m4
= BA(m),
proving (14) by duality over η ∈su(N)|E|. Part (2) follows immediately from Poincaré’s inequality
and Herbst’s sub-Gaussian concentration bound under LSI(κQCD) [2].
□


QUARK–GLUON PLASMA ENERGY DENSITY, PRESSURE, AND ENTHALPY BOUNDS
7
5. Certified 140-Digit Benchmarks and Visual Diagnostics
Tables 1–3 report all 24 certified benchmark rows computed in purely algebraic 140-digit inter-
val arithmetic (mp.mp.dps = mp.iv.dps = 140, zero black-box special functions, zero quadrature)
with exact integer divmod outward rounding (Tables 1–2) and exact rational floor/ceiling bounds
(Table 3). Table 1 verifies the exact 2D finite-temperature staggered quark temporal kinetic density
ε2D
F , spatial kinetic density σ2D
sp , UV-finite QGP enthalpy anisotropy A2D
F
= ε2D
F −σ2D
sp , and chi-
ral/magnetic lower floor εlb(m, 2, Nτ) (Theorems 2.1 and 3.1), confirming all seven exact rational
checkpoints in (10) across both m = 0 and m > 0. Table 2 certifies the exact interacting 1D anti-
periodic SU(2) and SU(3) Nf = 2 quark energy density ⟨ε1D
F ⟩N, its T →0 limit 1 −m/
√
m2 + 1,
and the algebraic thermal pressure exponential E(N)
P
(T) = 22NZN(c)e−2NNτµ > 1. Table 3 certifies
the exact rational 4D Bakry–Émery curvature lower bound κQCD, volume-independent variance
ceilings for εF and AF , and sub-Gaussian Herbst exponents cε(m) and cA(m) at γ = 1/100. Fig-
ure 1 displays the temperature dependence of A2D
F
versus T = 1/Nτ at Ns = 12 and the mass
dependence of the 1D thermal pressure excess E(N)
P
(T) −1 for SU(2) versus SU(3) at Nτ = 4.
Table 1. Certified 140-digit purely algebraic 2D finite-temperature staggered quark
kinetic densities ε2D
F
and σ2D
sp , QGP enthalpy anisotropy A2D
F
= ε2D
F
−σ2D
sp , and
static-magnetic lower floor εlb(m, 2, Nτ) (Theorems 2.1 and 3.1).
Exact rational
values A2D
F
= 1/5, 1/7, 1/6, 7/45, 1/9, 1/20, 1/27 appear in rows 1–4, 6, 7, 9.
m Ns Nτ
ε2D
F
interval
σ2D
sp interval
A2D
F
interval
εlb(m, 2, Nτ ) interval
0
6
4 [0.599999, 0.600001] [0.399999, 0.400001] [0.199999, 0.200001]
[0.333333, 0.333334]
0
6
6 [0.571428, 0.571429] [0.428571, 0.428572] [0.142857, 0.142858]
[0.299999, 0.300000]
0
8
4 [0.583333, 0.583334] [0.416666, 0.416667] [0.166666, 0.166667]
[0.333333, 0.333334]
0
12
4 [0.577777, 0.577778] [0.422222, 0.422223] [0.155555, 0.155556]
[0.333333, 0.333334]
0
12
8 [0.522104, 0.522105] [0.477895, 0.477896] [0.044208, 0.044209]
[0.294117, 0.294118]
1/2
6
4 [0.444444, 0.444445] [0.333333, 0.333334] [0.111111, 0.111112]
[0.285714, 0.285715]
1/2
6
6 [0.399999, 0.400001] [0.349999, 0.350001] [0.049999, 0.050001]
[0.259259, 0.259260]
1/2
12
4 [0.436507, 0.436508] [0.345238, 0.345239] [0.091269, 0.091270]
[0.285714, 0.285715]
1
6
4 [0.259259, 0.259260] [0.222222, 0.222223] [0.037037, 0.037038]
[0.199999, 0.200000]
2
6
4 [0.100529, 0.100530] [0.095238, 0.095239] [0.005291, 0.005292]
[0.090909, 0.090910]
Table 2. Certified 140-digit exact 1D anti-periodic SU(2) and SU(3) Nf = 2 quark
energy density ⟨ε1D
F ⟩N, zero-temperature limit 1−m/
√
m2 + 1, and algebraic thermal
pressure exponential E(N)
P
(T) = 22NZN(c)e−2NNτµ > 1 (Theorem 3.1(2)).
N
m
Nτ
⟨ε1D
F ⟩N interval
1 −m/
√
m2 + 1 interval
E(N)
P
(T ) interval
2
1/2
4
[0.595105, 0.595106]
[0.552786, 0.552787]
[1.222021, 1.222022]
2
1/2
6
[0.559604, 0.559605]
[0.552786, 0.552787]
[1.031249, 1.031250]
3
1/2
4
[0.570714, 0.570715]
[0.552786, 0.552787]
[1.115545, 1.115546]
3
1/2
6
[0.554949, 0.554950]
[0.552786, 0.552787]
[1.013910, 1.013911]
3
1
4
[0.293782, 0.293783]
[0.292893, 0.292894]
[1.003678, 1.003679]
3
1
6
[0.292917, 0.292918]
[0.292893, 0.292894]
[1.000103, 1.000104]
6. Reproducibility, Independent Cross-Checks, and Physical Scope
(1) True 140-digit purely algebraic interval arithmetic and exact rationals: All 24
rows of Tables 1–3 are produced by code/certify_qgp_pressure.py with mp.mp.dps =
mp.iv.dps = 140 (zero black-box special functions, zero quadrature) and exact rational
arithmetic for Table 3.
(2) Independent 4/4 numerical and 4D SU(3) finite-difference verification: The test
suite in tests/test_qgp_pressure.py (4/4 passing under pytest) independently verifies:
(i) the 4D SU(3) sum rule mΣ + σsp + εF = 1, reality, uniform bounds, and chiral m = 0


8
LLUÍS ERIKSSON
Table 3. Certified exact-rational 4D Bakry–Émery concentration bounds for εF
and AF at γ = 1/100 (Theorem 4.1, valid on any even torus with Ns, Nτ ≥4): curva-
ture lower bound κQCD, outward-rounded variance ceilings Bε/κQCD and BA/κQCD,
and outward-rounded sub-Gaussian Herbst exponents cε and cA.
N
Nf
m
κQCD ≥
NV Var(εF ) ≤
NV Var(AF ) ≤
cε(m) ≥
cA(m) ≥
2
0
2
0.520000
0.600962
1.388889
0.832000
0.360000
3
0
2
0.780000
0.400642
0.925926
1.248000
0.540000
3
0
3
0.780000
0.134537
0.269073
3.716470
1.858235
3
2
2
0.030000
10.416667
24.074075
0.048000
0.020769
3
2
3
0.335555
0.312730
0.625460
1.598823
0.799411
3
2
4
0.467500
0.108623
0.196822
4.603076
2.540377
4
2
3
0.595555
0.176203
0.352405
2.837647
1.418823
5
2
3
0.855555
0.122656
0.245311
4.076470
2.038235
T
A2D
F
0.00
0.05
0.10
0.15
0.20
0.25
0.00
0.04
0.08
0.12
0.16
m = 0 (chiral)
m = 1/2
m = 1
(a) 2D (Ns = 12): QGP anisotropy A2D
F
vs T
m
E(N)
P
(T) −1
0.0
0.4
0.8
1.2
1.6
0.0
0.8
1.6
2.4
3.2
SU(2) (Nf = 2)
SU(3) (Nf = 2)
(b) 1D (Nτ = 4): thermal pressure excess EP −1
Figure 1. Exact diagnostic curves from Theorem 3.1. (a) Exact 2D QGP enthalpy
anisotropy A2D
F
at Ns = 12 versus T = 1/Nτ (Nτ ∈{4, 6, 8, 12, 16, 24}) for m ∈
{0, 1/2, 1}, displaying finite-volume chiral Casimir anisotropy (7/45 ≈0.1556 at
Nτ = 4) and massive thermal suppression. (b) Exact 1D Nf = 2 thermal pressure
excess E(N)
P
(T) −1 > 0 at Nτ = 4 for SU(2) and SU(3) versus bare quark mass m.
static 3D magnetic-sector floors to < 10−13; (ii) direct 2D matrix inversion (including
m = 0) matching Table 1 to < 10−11, direct 1D inversion, and 25,000-sample Haar SU(3)
Monte Carlo matching Table 2; (iii) central finite-difference verification (< 10−8) of full
4D SU(3) Riemannian gradients of εF (U) and AF (U) confirming Theorem 4.1; and (iv)
independent 100-digit and exact-rational recomputation of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking of exported discrete bounds: The
file lean/QgpPressureCerts.lean (generated by code/generate_lean.py) compiles un-
der lean (-DwarningAsError=true) with 0 imports, 0 sorry, and 0 axioms, checking via
rfl all 24 exported discrete/rational inequalities across Tables 1–3. The analytical proofs of
Theorems 2.1–4.1 are established mathematically in Sections 2–4; the Lean artifact formally
certifies the exported finite numerical tables rather than the continuum/analytic proofs.
(4) Physical scope boundaries: Theorem 2.1(1)–(2) holds at all β ≥0 and Nf ≥0 (m > 0),
while the chiral m = 0 Matsubara floor in part (3) applies specifically to static temporal-
gauge magnetic backgrounds (UD = IN, modeling the high-temperature dimensionally re-
duced magnetic sector) rather than fully fluctuating 4D gauge ensembles near the chiral
crossover. Theorem 3.1 covers free 2D staggered fermions and interacting 1D SU(2)/SU(3)
Nf = 2 rings (without transverse gluons). Theorem 4.1 operates in the strong-coupling


QUARK–GLUON PLASMA ENERGY DENSITY, PRESSURE, AND ENTHALPY BOUNDS
9
heavy-quark Bakry–Émery regime κQCD > 0 (γ < 1/48 for Nf = 0), providing non-
asymptotic finite-volume concentration guarantees complementary to weak-coupling con-
tinuum QGP equation-of-state simulations.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, 1123:177–206, 1985.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion Operators.
Springer, 2014.
[3] A. Bazavov, T. Bhattacharya, C. DeTar, H.-T. Ding, S. Gottlieb, R. Gupta, P. Hegde, U. M. Heller, F. Karsch,
E. Laermann, et al. Equation of state in (2 + 1)-flavor QCD. Physical Review D, 90(9):094503, 2014.
[4] Neven Bilić and Krešimir Demeterfi. One-dimensional QCD with finite chemical potential. Physics Letters B,
212(1):83–87, 1988.
[5] Szabolcs Borsányi, Zoltán Fodor, Christian Hoelbling, Sándor D. Katz, Stefan Krieg, and Kálmán K. Szabó.
Full result for the QCD equation of state with 2 + 1 flavors. Physics Letters B, 730:99–104, 2014.
[6] G. Boyd, J. Engels, F. Karsch, E. Laermann, C. Legeland, M. Lütgemeier, and B. Petersson. Thermodynamics
of SU(3) lattice gauge theory. Nuclear Physics B, 469(3):419–444, 1996.
[7] J. Engels, F. Karsch, H. Satz, and I. Montvay. Gauge field thermodynamics for the SU(2) Yang–Mills system.
Nuclear Physics B, 205(4):545–577, 1982.
[8] Christof Gattringer and Christian B. Lang. Quantum Chromodynamics on the Lattice: An Introductory Presen-
tation. Springer, 2010.
[9] U. Heller and F. Karsch. Finite-temperature SU(2) lattice gauge theory with dynamical fermions. Nuclear Physics
B, 258:29–45, 1985.
[10] Joseph I. Kapusta and Charles Gale. Finite-Temperature Field Theory: Principles and Applications. Cambridge
University Press, 2006.
[11] Frithjof Karsch. SU(n) gauge theory couplings on asymmetric lattices. Nuclear Physics B, 205(2):285–300, 1982.
[12] John Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[13] Michel Ledoux. Concentration of measure and logarithmic Sobolev inequalities. Séminaire de Probabilités
XXXIII, Lecture Notes in Mathematics, 1709:120–216, 1999.
[14] István Montvay and Gernot Münster. Quantum Fields on a Lattice. Cambridge University Press, 1994.
[15] L. Ravagli and J. J. M. Verbaarschot. QCD in one dimension at nonzero chemical potential. Physical Review D,
76(5):054506, 2007.
[16] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-4KD9JT8Z049YBTE3/
