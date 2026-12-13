# Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Spatial Meson Screening Correlators: All-Coupling Matsubara-Combes-Thomas Floors, Exact 2D Thermal Cylinder and 1D SU(2)/SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/](https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/ARR-2026-0HA9ZD2SWC9X2B63-v1.pdf](https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/ARR-2026-0HA9ZD2SWC9X2B63-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0HA9ZD2SWC9X2B63` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** spatial meson screening mass, finite-temperature lattice QCD, Matsubara frequency floor, Combes-Thomas localization, 1D SU(3) lattice QCD, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.23/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731172](https://doi.org/10.5281/zenodo.24731172) · **ARK:** [ark:/77985/a1arr20260ha9zd2swc9x2b63.v1](https://n2t.net/ark:/77985/a1arr20260ha9zd2swc9x2b63.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Spatial Meson Screening Correlators: All-Coupling Matsubara-Combes-Thomas Floors, Exact 2D Thermal Cylinder and 1D SU(2)/SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-0HA9ZD2SWC9X2B63 (v1). https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/ https://doi.org/10.5281/zenodo.24731172

```bibtex
@article{arr_2026_0ha9zd2swc9x2b63,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Finite-Temperature Lattice QCD Spatial Meson Screening Correlators: All-Coupling Matsubara-Combes-Thomas Floors, Exact 2D Thermal Cylinder and 1D SU(2)/SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0HA9ZD2SWC9X2B63 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/},
  doi     = {10.5281/zenodo.24731172},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for finite-temperature spatial pseudoscalar meson screening correlators C_scr^{slice}(z; U) in SU(N) lattice QCD (N >= 2) with staggered quarks of bare mass m >= 0 and anti-periodic temporal fermion boundary conditions on even periodic tori T_{N_s}^{D-1} x T_{N_tau} (N_s, N_tau >= 4, T = 1/N_tau). First, at every beta >= 0 and N_f >= 0 (m > 0), we prove the exact spatial screening axial Ward identity sum_z C_scr^{slice}(z; U) = Sigma(U)/m <= 1/m^2 and universal Combes-Thomas envelope 0 <= C_scr^{pt}(z) <= C_scr^{slice}(z) <= Phi(d_s(z), m)^2; moreover, for arbitrary static non-Abelian 3D magnetic gauge backgrounds U_sp(x) with U_D = I_N, Kawamoto-Smit anticommutation lifts the effective mass to m_th = sqrt(m^2 + sin^2(pi/N_tau)), proving a strictly positive chiral screening mass M_scr(T) >= 2 arcsinh(sin(pi/N_tau)) even at m = 0. Second, we derive purely algebraic closed forms for the 2D thermal cylinder (saturating 2 arcsinh(m_th) sharply at m = 0) and exact rational 1D periodic spatial-ring SU(2) and SU(3) N_f = 2 solutions via a universal configuration-wise identity. Third, in 4D Bakry-Emery QCD (kappa_QCD > 0), two-sided spatial Combes-Thomas conjugation proves monotone 4*arcsinh(m) gradient decay ||grad_HS C_scr^{slice}(z)||_HS^2 <= B_scr(z, m)/(NV), improving variance and Herbst rates by > 1.97e6x at (m,z)=(3,4) and > 3.69e11x at (3,6). All 24 benchmark rows are certified at 140 digits, cross-checked by 4/4 pytest, and checked as discrete inequalities in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR FINITE-TEMPERATURE
LATTICE QCD SPATIAL MESON SCREENING CORRELATORS:
ALL-COUPLING MATSUBARA–COMBES–THOMAS FLOORS, EXACT 2D
THERMAL CYLINDER AND 1D SU(2)/SU(3) Nf = 2 ALGEBRAIC SOLUTIONS,
AND EXPONENTIALLY DISTANCE-DECAYING 4D BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three rigorous, cluster-expansion-free non-perturbative theorems for finite-
temperature spatial pseudoscalar meson screening correlators Cslice
scr (z; U) in SU(N) lattice QCD
(N ≥2) with staggered quarks of bare mass m ≥0 and anti-periodic temporal fermion boundary
conditions on periodic tori Λ = TD−1
Ns
×TNτ (Ns, Nτ ≥4 even, temperature T = 1/Nτ). First, at ev-
ery Wilson coupling β ≥0 and every Nf ≥0 (m > 0), we prove the exact configuration-wise spatial
screening axial Ward identity ∑Ns−1
z=0
Cslice
scr (z; U) = Σ(U)/m ≤1/m2 and the universal Combes–
Thomas envelope 0 ≤Cpt
scr(z; U) ≤Cslice
scr (z; U) ≤Φ(ds(z), m)2 (ds(z) := min(z, Ns −z)), implying
Mscr ≥2 arcsinh(m). Moreover, for arbitrary non-Abelian static 3D magnetic gauge backgrounds
Usp(⃗x) ∈SU(N) with UD ≡IN (high-temperature dimensional reduction), anticommutation of the
Kawamoto–Smit phase ηD with spatial hopping yields the non-perturbative thermal Matsubara
floor Cslice
scr (z; Usp, IN) ≤Φ(ds(z), mth)2 with mth :=
√
m2 + sin2(π/Nτ), proving a strictly positive
chiral screening mass Mscr(T) ≥2 arcsinh(sin(π/Nτ)) ∼2πT even at m = 0. Second, we derive
exact purely algebraic closed forms (zero series, zero quadrature) both for the 2D finite-temperature
spatial screening correlator at Nτ ∈{4, 6, 8, 12} (saturating 2 arcsinh(mth) sharply at m = 0, with
exact rational values 25/144, 1/18, 1/144 at m = 0, Nτ = 4, Ns = 8) and for the interacting 1D
periodic spatial-ring SU(2) and SU(3) Nf = 2 screening correlator via a universal configuration-
wise identity in (c −cos θa)−1 and (c −cos θa)−2. Third, on 4D periodic tori in the Bakry–Émery
strong-coupling window κQCD > 0, two-sided spatial Combes–Thomas conjugation proves the mono-
tone exponentially distance-decaying gradient ceiling ∥∇HSCslice
scr (z)∥2
HS ≤Bscr(z, m)/(NV ) with
Bscr(z, m) := 4 Φ(z, m)2[ 1
2Φ(z/2, m)4 + Φ(max(z −1, 0)/2, m)4] (0 ≤z ≤Ns/2), decaying at rate
4 arcsinh(m) and achieving certified variance and Herbst concentration gains exceeding 1.97 × 106
at (m, z) = (3, 4) and 3.69 × 1011 at (m, z) = (3, 6). All 24 benchmark rows are certified in purely
algebraic 140-digit mpmath.iv interval arithmetic, cross-checked by 4/4 independent pytest suites,
and the 24 exported discrete inequalities and exact rational Bakry–Émery bounds are formally ver-
ified without axioms in standalone zero-import Lean 4.36.0 via rfl (while the analytical theorems
are proved on paper).
1. Introduction
Spatial hadronic screening masses in finite-temperature QCD, introduced by DeTar and Kogut [6]
and computed extensively in (2 + 1)-flavor lattice QCD [3], diagnose the thermal structure of
the quark–gluon plasma through the exponential decay of equal-time or time-integrated meson
correlators along a spatial direction ˆ1. In the high-temperature deconfined phase (T = 1/Nτ), anti-
periodic temporal boundary conditions induce a lowest fermionic Matsubara frequency ω0 = π/Nτ,
driving the free-theory pseudoscalar screening mass toward Mscr →2πT even in the exact chiral
limit m = 0. In interacting 4D lattice QCD [10, 8], however, static 3D magnetic gauge fields remain
non-perturbatively confining at arbitrarily high temperatures, raising the natural question of what
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
rigorous, cluster-expansion-free lower bounds on Mscr and finite-volume concentration bounds on
Cslice
scr (z) hold without perturbative approximations.
We prove three complementary non-perturbative theorems:
(1) All-coupling screening Ward identity, Combes–Thomas floor, and non-perturbative
3D magnetic Matsubara floor (Theorem 2.1): At every β ≥0, Nf ≥0, D ≥2, and
m > 0 on even periodic tori Λ = TD−1
Ns
× TNτ (Ns, Nτ ≥4), the hyperplane-summed
spatial pseudoscalar screening correlator obeys the exact configuration-wise axial Ward
identity PNs−1
z=0
Cslice
scr (z; U) = Σ(U)/m ≤1/m2 and the universal envelope 0 ≤Cpt
scr(z; U) ≤
Cslice
scr (z; U) ≤Φ(ds(z), m)2 (ds(z) := min(z, Ns −z)). Furthermore, for arbitrary static
non-Abelian 3D magnetic gauge fields Usp(⃗x) ∈SU(N) with UD ≡IN, exact anticom-
mutation of the Kawamoto–Smit phase ηD with spatial hopping lifts the effective Combes–
Thomas mass to mth :=
p
m2 + sin2(π/Nτ), proving Cslice
scr (z; Usp, IN) ≤Φ(ds(z), mth)2 and
Mscr(T) ≥2 arcsinh(sin(π/Nτ)) > 0 even at m = 0.
(2) Exact purely algebraic 2D thermal cylinder and 1D SU(2)/SU(3) Nf = 2 screening
solutions (Theorem 3.1): On the 2D thermal cylinder TNs × TNτ (U ≡IN), Matsub-
ara diagonalization yields exact closed forms for C2D
scr(z; m, Ns, Nτ) (purely algebraic for
Nτ ∈{4, 6, 8, 12}, proving Theorem 2.1(3) is sharp with M2D
scr = 2 arcsinh(mth) even at
m = 0). In interacting 1D periodic spatial-ring SU(N) QCD [4, 9], we prove a universal
configuration-wise identity expressing C1D
scr(z; W) in terms of (c−cos θa)−1 and (c−cos θa)−2
(c = cosh(Nsµ)), yielding exact rational closed forms for Nf = 2 SU(2) and SU(3).
(3) Exponentially distance-decaying 4D Bakry–Émery spatial screening concentra-
tion (Theorem 4.1): In the 4D Bakry–Émery strong-coupling window κQCD > 0 [1, 2],
expressing ∇HSCslice
scr (z) via the block-shifted operator Wz = P
s Q(1)
s (D−1)†Q(1)
s+z (∥Wz∥op ≤
Φ(z, m)) and applying two-sided spatial Combes–Thomas conjugation yields ∥∇HSCslice
scr (z)∥2
HS ≤
Bscr(z, m)/(NV ) (0 ≤z ≤Ns/2), decaying monotonically at rate 4 arcsinh(m) (twice the
static–light rate) with certified variance and Herbst rate gains exceeding 1.97 × 106 at
(m, z) = (3, 4) and 3.69 × 1011 at (m, z) = (3, 6).
Section 2 establishes the setup and proves Theorem 2.1. Section 3 proves Theorem 3.1. Section 4
proves Theorem 4.1. Section 5 presents all 24 certified benchmark rows (Tables 1–3) and Figure 1.
Section 6 documents the 140-digit algebraic certification, the 4/4 pytest suite, physical scope
boundaries, and the exact scope of the zero-axiom Lean 4.36.0 check (verifying the 24 exported
discrete inequalities and exact rational bounds via rfl, while the analytical theorems are proved
on paper).
2. Lattice Setup, All-Coupling Screening Envelopes, and 3D Magnetic Matsubara
Floor
Let Λ = TD−1
Ns
×TNτ be a D-dimensional periodic torus (D ≥2) with even side lengths Ns, Nτ ≥
4, volume V = ND−1
s
Nτ, and hyperplane cross-section V⊥:= ND−2
s
Nτ. Each oriented edge e =
(x, µ) (µ ∈{1, . . . , D}, Euclidean time µ = D) carries Uµ(x) ∈SU(N) (N ≥2), with Wilson
plaquette action
SW (U) := β
X
p∈P

1 −1
N Re Tr Up

,
β ≥0.
(1)
For bare quark mass m ≥0, the thermal staggered Dirac operator [7] on ℓ2(Λ; CN) is D(U) :=
mI + Dhop(U) with skew-Hermitian hopping operator
Dhop(U)ψ

(x) := 1
2
D
X
µ=1
ηµ(x)

σ+
µ (x) Uµ(x)ψ(x + ˆµ) −σ−
µ (x) Uµ(x −ˆµ)†ψ(x −ˆµ)

,
(2)


FINITE-TEMPERATURE SPATIAL MESON SCREENING BOUNDS
3
where ηµ(x) := (−1)
∑
ν<µ xν are the Kawamoto–Smit phases, σ+
D(x) := −1 at xD = Nτ −1 (+1
otherwise), σ−
D(x) := −1 at xD = 0 (+1 otherwise), and σ±
µ (x) := +1 for µ < D (periodic
spatial, anti-periodic temporal fermion boundary conditions).
Denote the staggered site-parity
operator by ϵ(x) := (−1)
∑D
µ=1 xµ, which satisfies ϵDhop(U)ϵ = −Dhop(U) on even periodic tori. For
m > 0, det D(U) > 0 strictly for all U, defining the positive probability measure dµQCD(U) :=
Z−1e−SW (U)(det D(U))Nf dµH(U) (Nf ∈Z≥0).
For s ∈TNs, let Q(1)
s
be the orthogonal projection onto the spatial hyperplane {x ∈Λ : x1 = s}
(of dimension NV⊥). For spatial separation 0 ≤z ≤Ns −1, define the gauge-invariant point-to-
point and hyperplane-summed (DeTar–Kogut [6]) pseudoscalar spatial meson screening correlators
(using ϵ(x)D(U)−1
x,yϵ(y) = (D(U)−1
y,x)† so the staggered Goldstone pseudoscalar contraction equals
∥D(U)−1
y,x∥2
HS):
Cpt
scr(z; U) :=
1
NV
X
x∈Λ


D(U)−1
x+zˆ1, x


2
HS,
(3)
Cslice
scr (z; U) :=
1
NV
Ns−1
X
s=0


Q(1)
s+z D(U)−1 Q(1)
s


2
HS =
1
NV
X
x∈Λ
X
y∈Λ
y1≡x1+z
(mod Ns)


D(U)−1
y,x


2
HS.
(4)
As in [5], for any real distance d ≥0 and mass scale M > 0, define the algebraic Combes–Thomas
envelope
Φ(d, M) :=
inf
0≤α<arcsinh M
e−αd
M −sinh α =







1
M ,
dM ≤1,
z−d
∗
M −1
2(z∗−z−1
∗),
dM > 1,
(5)
where z∗:=
dM +
p
d2(M2 + 1) −1

/(d + 1) > 1.
Theorem 2.1 (All-Coupling Screening Ward Identity, Combes–Thomas Floor, and 3D Magnetic
Matsubara Floor). Let D ≥2, N ≥2, Nf ∈Z≥0, β ≥0, and Λ = TD−1
Ns
× TNτ with even
Ns, Nτ ≥4. Set ds(z) := min(z, Ns −z) for 0 ≤z ≤Ns −1.
(1) Exact configuration-wise spatial screening axial Ward identity (m > 0): For every
U ∈SU(N)|E|, with Σ(U) :=
1
NV Tr D(U)−1,
Ns−1
X
z=0
Cslice
scr (z; U) =
1
NV Tr
D(U)†D(U)
−1
= Σ(U)
m
≤1
m2 .
(6)
(2) All-coupling pointwise and ensemble Combes–Thomas ceilings (m > 0): For every
U ∈SU(N)|E| and 0 ≤z ≤Ns −1,
0 ≤Cpt
scr(z; U) ≤Cslice
scr (z; U) ≤Φ(ds(z), m)2,
(7)
and identically 0 ≤EµQCD[Cpt
scr(z)] ≤EµQCD[Cslice
scr (z)] ≤Φ(ds(z), m)2. In particular, when-
ever the thermodynamic screening mass
Mscr := lim inf
z→∞lim inf
Ns→∞

−1
z ln EµQCD

Cslice
scr (z)

exists, it obeys Mscr ≥2 arcsinh(m).
(3) Non-perturbative 3D magnetic Matsubara floor (all m ≥0, including the exact
chiral limit m = 0): Let U = (Usp, IN) be any static gauge configuration with arbitrary
non-Abelian spatial magnetic links Uµ(⃗x, xD) = Uµ(⃗x) ∈SU(N) (µ = 1, . . . , D −1, inde-
pendent of xD) and trivial temporal links UD(⃗x, xD) ≡IN. Define the lowest Matsubara


4
LLUÍS ERIKSSON
effective mass mth(m, Nτ) :=
p
m2 + sin2(π/Nτ) > 0. Then D(Usp, IN) is invertible even
at m = 0, and for every 0 ≤z ≤Ns −1,
0 ≤Cpt
scr(z; Usp, IN) ≤Cslice
scr (z; Usp, IN) ≤Φ
ds(z), mth(m, Nτ)
2.
(8)
In particular, in the high-temperature dimensionally reduced magnetic sector, the screening
mass satisfies Mscr(T) ≥2 arcsinh
p
m2 + sin2(π/Nτ)

≥2 arcsinh
sin(π/Nτ)

> 0 for all
m ≥0, remaining strictly positive even at m = 0.
Proof. For part (1), summing (4) over z = 0, . . . , Ns −1 collects all (y, x) ∈Λ × Λ, yielding
1
NV ∥D(U)−1∥2
HS =
1
NV Tr((D†D)−1). Since D(U) = mI + Dhop(U) with D†
hop = −Dhop, D†D =
m2I −D2
hop ⪰m2I commutes with Dhop and Tr(Dhop(D†D)−1) = 0 (by chiral pairing ϵDhopϵ =
−Dhop), so Σ(U) =
1
NV Tr(D†(D†D)−1) =
m
NV Tr((D†D)−1), proving (6).
For part (2), non-negativity and Cpt
scr(z; U) ≤Cslice
scr (z; U) follow directly from (3)–(4), since Cpt
scr
retains only the y⊥= x⊥terms of the non-negative sum Cslice
scr . For any fixed slice s ∈TNs, set
ρs(x) := distTNs(x1, s) and (Mαψ)(x) := eαρs(x)ψ(x) for α ∈[0, arcsinh m). Conjugating Dα(U) :=
MαD(U)M−1
α
leaves all µ̸ = 1 hopping terms skew-Hermitian and adds a Hermitian perturbation
along µ = 1 of operator norm at most sinh α, giving Re⟨ψ, Dα(U)ψ⟩≥(m −sinh α)∥ψ∥2
2 and
∥Dα(U)−1∥op ≤(m −sinh α)−1. Since Q(1)
s+zD(U)−1Q(1)
s
= e−αds(z)Q(1)
s+zDα(U)−1Q(1)
s , optimizing
over α ∈[0, arcsinh m) yields ∥Q(1)
s+zD(U)−1Q(1)
s ∥op ≤Φ(ds(z), m). Because Q(1)
s+zD(U)−1Q(1)
s
acts
between spaces of dimension NV⊥, ∥Q(1)
s+zD(U)−1Q(1)
s ∥2
HS ≤NV⊥Φ(ds(z), m)2.
Summing over
s = 0, . . . , Ns −1 and dividing by NV = NNsV⊥proves (7).
For part (3), because Uµ(⃗x, xD) = Uµ(⃗x) (µ < D) is independent of xD and UD ≡IN with
anti-periodic temporal boundary conditions, Fourier transformation along Euclidean time xD block-
diagonalizes D(Usp, IN) into Nτ independent spatial operators D(k) = mI+i sin(ωk)ηD+Dhop,sp(Usp)
indexed by the fermionic Matsubara frequencies ωk := (2k+1)π
Nτ
(k = 0, . . . , Nτ −1). For any fixed
spatial slice s ∈TNs and α ∈[0, arcsinh mth), the spatial weight Mα(x) = eα distTNs (x1,s) depends
only on x1, hence commutes with both the temporal Fourier transform and the diagonal sign
ηD(⃗x) = (−1)
∑
ν<D xν. Conjugating D(k) by Mα yields D(k)
α
= mI + i sin(ωk)ηD + Aα + Sα, where
A†
α = −Aα is skew-Hermitian, S†
α = Sα is Hermitian with ∥Sα∥op ≤sinh α, and Aα anticommutes
with ηD (because every spatial hop changes P
ν<D xν by ±1, flipping ηD, and Mα commutes with
ηD). Set K := i sin(ωk)ηD + Aα and D0 := mI + K. Then K† = −K and
K†K = (−i sin ωk ηD −Aα)(i sin ωk ηD + Aα)
= sin2(ωk) η2
D + A†
αAα −i sin(ωk)
ηDAα + AαηD

= sin2(ωk) I + A†
αAα ⪰sin2(ωk) I,
using η2
D = I and ηDAα + AαηD = 0. Therefore D†
0D0 = m2I + K†K ⪰(m2 + sin2 ωk)I ⪰m2
thI,
so ∥D0ψ∥2 ≥mth∥ψ∥2 for all ψ. By the triangle inequality, ∥D(k)
α ψ∥2 ≥∥D0ψ∥2 −∥Sαψ∥2 ≥
(mth−sinh α)∥ψ∥2, whence ∥(D(k)
α )−1∥op ≤(mth−sinh α)−1 for every k = 0, . . . , Nτ −1. Optimizing
over α ∈[0, arcsinh mth) gives ∥Q(1)
s+zD(Usp, IN)−1Q(1)
s ∥op ≤Φ(ds(z), mth), and summing squared
Hilbert–Schmidt norms over s proves (8).
□
3. Exact 2D Thermal Cylinder and 1D SU(2)/SU(3) Nf = 2 Algebraic Solutions
Theorem 3.1 (Exact Purely Algebraic 2D Thermal and 1D SU(2)/SU(3) Nf = 2 Screening
Benchmarks). Let Ns, Nτ ≥4 be even integers and 0 ≤z ≤Ns −1.
(1) Exact 2D finite-temperature spatial screening correlator (U ≡IN, all m ≥0): On
TNs × TNτ with periodic spatial and anti-periodic temporal fermion boundary conditions,
denote the hyperplane-summed screening correlator (4) at U ≡IN by C2D
scr(z; m, Ns, Nτ) :=


FINITE-TEMPERATURE SPATIAL MESON SCREENING BOUNDS
5
Cslice
scr (z; IN), and set ωk := (2k+1)π
Nτ
, mk :=
p
m2 + sin2 ωk > 0, and µk := arcsinh(mk)
(eµk = mk +
q
m2
k + 1). Then
C2D
scr(z; m, Ns, Nτ) = 1
Nτ
Nτ−1
X
k=0
1
(m2
k + 1) sinh2 Ns
2 µk

(
cosh2( Ns
2 −z)µk

,
z even,
sinh2( Ns
2 −z)µk

,
z odd,
(9)
with thermodynamic limit limNs→∞C2D
scr(z; m, Ns, Nτ) = C2D,(∞)
scr
(z; m, Nτ) :=
1
Nτ
PNτ−1
k=0
e−2zµk
m2
k+1
and exact screening mass M2D
scr (m, Nτ) = 2 arcsinh
p
m2 + sin2(π/Nτ)

(proving Theo-
rem 2.1(3) is sharp). For Nτ ∈{4, 6, 8, 12}, all sin2 ωk are explicitly expressible by quadratic
radicals ({ 1
2}, { 1
4, 1}, { 2±
√
2
4
}, { 2±
√
3
4
, 1
2}), making (9) directly computable via arithmetic
and square roots; at m = 0, Nτ = 4, Ns = 8, C2D
scr(1) =
25
144, C2D
scr(2) =
1
18, and C2D
scr(3) =
1
144
are exact rationals.
(2) Universal 1D periodic spatial-ring identity (all N ≥2, Nf ≥0, m > 0, W ∈
SU(N)): On the 1D periodic spatial ring TNs with holonomy W = QNs−1
j=0
U1(j) ∈SU(N)
(eigenphases {eiθa}N
a=1), let µ := arcsinh(m), c := cosh(Nsµ), S := sinh(Nsµ), and define
τz := sinh((Ns −z)µ) sinh(zµ) for even z and τz := cosh((Ns −z)µ) cosh(zµ) for odd z.
Then configuration-by-configuration,
C1D
scr(z; W) := 1
N


D1(W)−1
z,0


2
HS = (−1)z
m2 + 1
"
S2
N
N
X
a=1
1
(c −cos θa)2 −2τz
N
N
X
a=1
1
c −cos θa
#
.
(10)
(3) Exact 1D Nf = 2 SU(2) and SU(3) rational closed forms (m > 0): With Zper
N (c) :=
R
SU(N)
QN
a=1(c−cos θa)2 dW and Jper
N (c) :=
R
SU(N)
QN
b=1(c−cos θb)2 PN
a=1(c−cos θa)−2 dW,
we have the exact polynomials
Zper
2
(c) = c4 + 3
2c2 + 1
8,
Jper
2
(c) = 2c2 + 1
2,
(11)
Zper
3
(c) = c6 −1
2c4 −c3 + 3
16c2 + 3
8c + 1
8,
Jper
3
(c) = 3c4 + c2 + c + 11
16,
(12)
and for N ∈{2, 3} with Nf = 2,

C1D
scr(z)

=
(−1)z
N(m2 + 1)

S2 Jper
N (c)
Zper
N (c) −τz
(Zper
N )′(c)
Zper
N (c)

,
lim
Ns→∞

C1D
scr(z)

= e−2zµ
m2 + 1.
(13)
Proof. For part (1), by temporal Fourier transformation, C2D
scr(z; m, Ns, Nτ) =
1
Nτ
PNτ−1
k=0
|(D(k))−1
z,0|2
where D(k) = mI + i sin(ωk)η2 + Dhop,1 on TNs.
Since (D(k))†D(k) = m2
kI −D2
hop,1, writing
Rz := ((m2
kI −D2
hop,1)−1)z,0 gives Rz = 0 for odd z and (m2
k + 1
2)R2r −1
4(R2r+2 + R2r−2) =
δr,0 for even z = 2r.
Using cosh(2µk) = 2m2
k + 1, the unique periodic solution on TNs is
R2r =
cosh(( Ns
2 −2r)µk)
mk cosh µk sinh( Ns
2 µk).
From (D(k))−1 = ((D(k))†D(k))−1(D(k))†: for even z, (D(k))−1
z,0 =
(m−i sin ωk)Rz so |(D(k))−1
z,0|2 = m2
kR2
z; for odd z, (D(k))−1
z,0 = −1
2(Rz+1−Rz−1) =
sinh(( Ns
2 −z)µk)
cosh µk sinh( Ns
2 µk),
proving (9). Taking Ns →∞gives
1
Nτ
P
k
e−2zµk
m2
k+1 , dominated at large z by the lowest Matsubara
modes mk = mth with decay rate 2 arcsinh(mth).
For part (2), in axial gauge U1(j) = IN (0 ≤j ≤Ns−2), U1(Ns−1) = W = V diag(eiθ1, . . . , eiθN )V †,
each eigenmode satisfies the periodic boundary condition GNs(θ) = eiθG0(θ) and source equation
mG0 + 1
2(G1 −e−iθGNs−1) = 1, yielding
Gz(θ) = (eNsµ −eiθ)e−zµ −(−1)z(e−Nsµ −eiθ)ezµ
2 cosh µ (c −cos θ)
.


6
LLUÍS ERIKSSON
For even z, the numerator equals 2 sinh((Ns −z)µ) + 2eiθ sinh(zµ), whose squared modulus via
cos θ = c −(c −cos θ) and the identity sinh2((Ns −z)µ) + sinh2(zµ) + 2c sinh((Ns −z)µ) sinh(zµ) =
sinh2(Nsµ) = S2 equals 4[S2 −2τz(c −cos θ)].
For odd z, the numerator equals 2 cosh((Ns −
z)µ) −2eiθ cosh(zµ), whose squared modulus via cosh2((Ns −z)µ) + cosh2(zµ) −2c cosh((Ns −
z)µ) cosh(zµ) = −S2 equals 4[2τz(c−cos θ)−S2]. Dividing by 4 cosh2 µ (c−cos θ)2 = 4(m2 +1)(c−
cos θ)2 and averaging over a = 1, . . . , N proves (10).
For part (3), in 1D with periodic boundary conditions we have det D1(W) = 2(1−Ns)N QN
a=1(c −
cos θa), so the constant prefactor cancels in Nf = 2 expectations and direct Weyl integration
on SU(2) (measure 2
π sin2 θ dθ on [0, π]) and SU(3) (Vandermonde weight
1
6(2π)2
Q
a<b |eiθa −eiθb|2)
yields the exact polynomials (11)–(12). Since ⟨P
a(c−cos θa)−1⟩= 1
2(Zper
N )′(c)/Zper
N (c) and ⟨P
a(c−
cos θa)−2⟩= Jper
N (c)/Zper
N (c), taking the expectation of (10) gives (13); as Ns →∞, c ± cos θa =
c(1 + O(c−1)) yields the exact limit e−2zµ/(m2 + 1).
□
4. Exponentially Distance-Decaying 4D Bakry–Émery Spatial Screening
Concentration
Let Λ = T3
Ns × TNτ be a 4D periodic torus with even side lengths Ns, Nτ ≥4 (V = N3
s Nτ,
V⊥= N2
s Nτ, |E| = 4V ). With bi-invariant Hilbert–Schmidt metric on SU(N)|E| (RicHS = N
2 I) and
γ := β/N2 ≥0, define
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(14)
For 0 ≤z ≤Ns/2 and bare quark mass m > 0, define the spatial screening squared gradient
prefactor and monotone exponential gain over the z = 0 baseline Bscr(0, m) =
6
m6 :
Bscr(z, m) := 4 Φ(z, m)2
"
1
2Φ
z
2, m
4
+ Φ
max(z −1, 0)
2
, m
4#
,
Gain(z, m) := Bscr(0, m)
Bscr(z, m).
(15)
Theorem 4.1 (Exponentially Distance-Decaying 4D Bakry–Émery Spatial Screening Concentra-
tion). Assume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ∈Z≥0, γ = β/N2 ≥0,
m > 0). Then µQCD satisfies LSI(κQCD), and for every 0 ≤z ≤Ns/2, every U ∈SU(N)|E|, and
every u > 0:
(1) Two-sided spatial Combes–Thomas Hilbert–Schmidt gradient ceiling:


∇HSCslice
scr (z; U)


2
HS ≤Bscr(z, m)
NV
.
(16)
(2) Volume-independent variance ceiling and Herbst sub-Gaussian concentration:
Setting cscr(z, m) :=
κQCD
2Bscr(z,m),
NV VarµQCD
Cslice
scr (z)

≤Bscr(z, m)
κQCD
,
(17)
µQCD


Cslice
scr (z) −EµQCD[Cslice
scr (z)]


 ≥u

≤2 exp
−cscr(z, m) NV u2
.
(18)
In particular, as z increases (0 ≤z ≤Ns/2), Bscr(z, m) decays monotonically and exponen-
tially at rate 4 arcsinh(m) (up to polynomial factors), sharpening both the variance ceiling
and the Herbst concentration rate without any short-distance dip.
Proof. We first establish LSI(κQCD) via the Bakry–Émery criterion [1, 2].
On Ns, Nτ ≥4, no
elementary plaquette repeats an edge; differentiating along Ue(τ) = eτηeUe (ηe ∈su(N)) gives
| d2
dτ 2 Re Tr Up|τ=0| ≤(P
e∈p ∥ηe∥HS)2 ≤4 P
e∈p ∥ηe∥2
HS, and since each link in 4D belongs to 6
plaquettes, | HessHS SW (η, η)| ≤24γN∥η∥2
HS. For SF (U) = −Nf ln det D(U), each oriented edge


FINITE-TEMPERATURE SPATIAL MESON SCREENING BOUNDS
7
e contributes a 2 × 2 site block to D′ with coeﬀicient 1
2, so ∥D′∥2
HS = 1
4
P
e(∥ηe∥2
HS + ∥η†
e∥2
HS) =
1
2∥η∥2
HS; similarly each edge block of D′′ has trace norm ∥ηe∥2
HS, so ∥D′′∥1 ≤∥η∥2
HS.
Setting
H := D†D ⪰m2I and G−:= DhopH−1, we have ∥D−1∥op ≤m−1, ∥G−∥op ≤supλ≥0
λ
m2+λ2 =
1
2m,
and Tr(mH−1D′′) = 0 (since H−1 commutes while D′′ anticommutes with ϵ), yielding


HessHS SF (η, η)


 = Nf


Tr(D−1D′D−1D′) + Tr(G−D′′)


 ≤Nf
m + 1
2m2 ∥η∥2
HS.
Hence RicHS + HessHS(SW + SF ) ⪰κQCDI, proving LSI(κQCD) whenever κQCD > 0.
For part (1), fix 0 ≤z ≤Ns/2 and define the block-shifted operator
Wz :=
Ns−1
X
s=0
Q(1)
s
D(U)−1† Q(1)
s+z,
Kz := D(U)−1 Wz D(U)−1.
Because Cslice
scr (z; U) =
1
NV
PNs−1
s=0
Tr(Q(1)
s+zD−1Q(1)
s (D−1)†), differentiating along Ue(τ) = eτηeUe
gives
deCslice
scr (z)[ηe] = −2
NV Re Tr
Kz ∂eD[ηe]

= −ηµ(x)σ+
µ (x)
NV
Re TrCN

ηe
Uµ(x)(Kz)x+ˆµ,x + (Kz)x,x+ˆµUµ(x)†
,
(19)
whence ∥∇eCslice
scr (z)∥HS ≤
1
NV (∥(Kz)x+ˆµ,x∥HS + ∥(Kz)x,x+ˆµ∥HS). Since {Q(1)
s }Ns−1
s=0
are mutually
orthogonal projections and Wz maps slice s+z to slice s, the operator norm of Wz is the maximum
of its block norms:
∥Wz∥op =
max
0≤s<Ns


Q(1)
s (D−1)†Q(1)
s+z


op ≤Φ(z, m)
by the spatial Combes–Thomas bound of Theorem 2.1(2) (since ds(z) = z for 0 ≤z ≤Ns/2). Now
fix any hyperplane index r ∈TNs, set ρr(x) := distTNs(x1, r), and let (Mαψ)(x) := eαρr(x)ψ(x) for
α ∈[0, arcsinh m). Factoring
Kz = Mα D−α(U)−1 M−1
α WzM−1
α

Dα(U)−1 Mα,
we have ∥D±α(U)−1∥op ≤(m −sinh α)−1, while each block (s, s + z) of M−1
α WzM−1
α
is scaled by
e−α(ρr(s)+ρr(s+z)) ≤e−αz (by the triangle inequality ρr(s) + ρr(s + z) ≥distTNs(s, s + z) = z).
Thus ∥M−1
α WzM−1
α ∥op ≤e−αz∥Wz∥op ≤e−αzΦ(z, m). Since ∥Q(1)
r Mα∥op = ∥MαQ(1)
r ∥op = 1 and
∥Q(1)
r+1Mα∥op = ∥MαQ(1)
r+1∥op = eα, optimizing over α ∈[0, arcsinh m) yields


Q(1)
r KzQ(1)
r


op ≤Φ(z, m) Φ
z
2, m
2
,
max


Q(1)
r+1KzQ(1)
r


op,


Q(1)
r KzQ(1)
r+1


op

≤Φ(z, m) Φ
max(z −1, 0)
2
, m
2
,
(20)
where for z = 0 the direct bound ∥K0∥op ≤∥D−1∥3
op ≤m−3 = Φ(0, m)3 closes the second inequality.
For the 3V transverse links (µ ∈{2, 3, 4}), squaring (19) gives


∇(x,µ)Cslice
scr (z)


2
HS ≤
2
N2V 2


(Kz)x+ˆµ,x


2
HS +


(Kz)x,x+ˆµ


2
HS

.
Because Ns, Nτ ≥4, the six transverse nearest-neighbor offsets ±ˆ2, ±ˆ3, ±ˆ4 within hyperplane x1 = r
occupy pairwise disjoint sub-blocks of the NV⊥× NV⊥operator Q(1)
r KzQ(1)
r , giving
4
X
µ=2
X
x∈Λ


∇(x,µ)Cslice
scr (z)


2
HS ≤
2
N2V 2
Ns−1
X
r=0
NV⊥


Q(1)
r KzQ(1)
r


2
op ≤
2
NV Φ(z, m)2 Φ
z
2, m
4
.


8
LLUÍS ERIKSSON
For the V longitudinal links (µ = 1), applying Minkowski’s inequality on ℓ2(Λ) to ∥∇(x,1)Cslice
scr (z)∥HS ≤
1
NV (∥(Kz)x+ˆ1,x∥HS +∥(Kz)x,x+ˆ1∥HS) together with P
x:x1=r ∥(Kz)x+ˆ1,x∥2
HS ≤NV⊥∥Q(1)
r+1KzQ(1)
r ∥2
op
(and symmetrically for Q(1)
r KzQ(1)
r+1) yields
X
x∈Λ


∇(x,1)Cslice
scr (z)


2
HS ≤
4
NV Φ(z, m)2 Φ
max(z −1, 0)
2
, m
4
.
Adding the transverse and longitudinal sums proves (16). Part (2) follows immediately from (16)
via Poincaré’s inequality and Herbst’s sub-Gaussian concentration bound under LSI(κQCD) [2].
□
5. Certified 140-Digit Benchmarks and Visual Diagnostics
Tables 1–3 report all 24 certified benchmark rows computed in purely algebraic 140-digit inter-
val arithmetic (mp.mp.dps = mp.iv.dps = 140, zero black-box special functions, zero quadrature)
with exact outward rounding via integer divmod from 1012-scaled (Tables 1–2) and 1024-scaled
(Table 3) integer bounds.
Table 1 verifies the exact 2D finite-temperature screening correla-
tor (Theorem 3.1(1)) across Nτ ∈{4, 6, 8, 12} including the exact chiral limit m = 0 (where
mth = sin(π/Nτ) > 0 enforces exponential spatial screening), confirming the Matsubara ceiling
C2D
scr(z) ≤Φ(ds(z), mth)2 and the exact rational values 25/144, 1/18, 1/144 at (m, Ns, Nτ) = (0, 8, 4).
Table 2 certifies the exact interacting 1D spatial-ring SU(2) and SU(3) Nf = 2 screening correlators
(Theorem 3.1(3)) against Φ(ds(z), m)2 and the Ns →∞limit e−2zµ/(m2 + 1). Table 3 certifies the
4D Bakry–Émery variance ceilings, Herbst rates cscr(z, m), and monotone exponential improvement
factor Gain(z, m) = Bscr(0, m)/Bscr(z, m) at γ = 1/100, reaching certified gains > 1.972 × 106 at
(m, z) = (3, 4) and > 3.694 × 1011 at (m, z) = (3, 6).
Table 1. Certified 140-digit purely algebraic 2D finite-temperature spatial me-
son screening correlator C2D
scr(z; m, Ns, Nτ), lowest Matsubara effective mass mth =
p
m2 + sin2(π/Nτ), thermal Matsubara ceiling Φ(ds(z), mth)2, and Ns →∞limit
C2D,(∞)
scr
(z) (Theorems 2.1 and 3.1).
m Ns
Nτ
z
mth interval
C2D
scr(z) interval
Φ(ds(z), mth)2 interval
C2D,(∞)
scr
(z) interval
0
8
4 1 [0.707106, 0.707107] [0.173611, 0.173612]
[1.999999, 2.000001]
[0.178632, 0.178633]
0
8
4 2 [0.707106, 0.707107] [0.055555, 0.055556]
[1.756423, 1.756424]
[0.047864, 0.047865]
0
8
4 3 [0.707106, 0.707107] [0.006944, 0.006945]
[0.999999, 1.000001]
[0.012825, 0.012826]
0
8
6 2 [0.500000, 0.500000] [0.111874, 0.111876]
[4.000000, 4.000000]
[0.082718, 0.082719]
0
8
8 2 [0.382683, 0.382684] [0.173010, 0.173011]
[6.828427, 6.828428]
[0.107628, 0.107629]
0
8
12 2 [0.258819, 0.258820] [0.297673, 0.297674]
[14.928203, 14.928204]
[0.133745, 0.133746]
1/2
8
4 2 [0.866025, 0.866026] [0.027210, 0.027211]
[0.950967, 0.950968]
[0.024891, 0.024892]
1/2
8
4 3 [0.866025, 0.866026] [0.003265, 0.003266]
[0.415843, 0.415844]
[0.005195, 0.005196]
1/2
8
6 3 [0.707106, 0.707107] [0.004965, 0.004966]
[0.999999, 1.000001]
[0.009010, 0.009011]
1
8
4 3 [1.224744, 1.224745] [0.000624, 0.000626]
[0.068323, 0.068324]
[0.000819, 0.000820]
Table 2. Certified 140-digit purely algebraic 1D periodic spatial-ring SU(2) and
SU(3) Nf = 2 screening correlators ⟨C1D
scr(z)⟩, all-coupling ceilings Φ(ds(z), m)2,
and Ns →∞limits e−2zµ/(m2 + 1) (Theorem 3.1(3)).
N
m
Ns
z
⟨C1D
scr(z)⟩interval
Φ(ds(z), m)2 interval
e−2zµ/(m2 + 1) interval
2
1/2
6
1
[0.322852, 0.322853]
[4.000000, 4.000000]
[0.305572, 0.305573]
2
1/2
6
2
[0.117543, 0.117544]
[4.000000, 4.000000]
[0.116718, 0.116719]
3
1/2
6
1
[0.314385, 0.314386]
[4.000000, 4.000000]
[0.305572, 0.305573]
3
1/2
6
2
[0.131276, 0.131277]
[4.000000, 4.000000]
[0.116718, 0.116719]
3
1/2
6
3
[0.091554, 0.091555]
[3.325499, 3.325500]
[0.044582, 0.044583]
3
1
6
2
[0.015135, 0.015136]
[0.577796, 0.577797]
[0.014718, 0.014719]


FINITE-TEMPERATURE SPATIAL MESON SCREENING BOUNDS
9
Table 3. Certified 4D Bakry–Émery exponentially distance-decaying bounds for
Cslice
scr (z) at γ = 1/100 (0 ≤z ≤Ns/2, Theorem 4.1).
Arrows denote rigorous
outward rounding (↓: certified lower bound; ↑: certified upper bound). At z = 0,
Gain(0, m) = 1 exactly.
N
Nf
m
z
κQCD (↓)
Bscr(z, m) (↑)
NV Var(Cslice
scr (z)) (↑)
cscr(z, m) (↓)
Gain(z, m) (↓)
3
0
3
0
0.780000
8.231 × 10−3
1.056 × 10−2
4.738 × 101
9.999 × 10−1
3
0
3
2
0.780000
1.288 × 10−4
1.651 × 10−4
3.028 × 103
6.391 × 101
3
0
3
4
0.780000
4.174 × 10−9
5.351 × 10−9
9.344 × 107
1.972 × 106
3
0
3
6
0.780000
2.228 × 10−14
2.857 × 10−14
1.750 × 1013
3.694 × 1011
3
2
3
2
0.335555
1.288 × 10−4
3.838 × 10−4
1.302 × 103
6.391 × 101
3
2
3
4
0.335555
4.174 × 10−9
1.244 × 10−8
4.020 × 107
1.972 × 106
3
2
3
6
0.335555
2.228 × 10−14
6.640 × 10−14
7.531 × 1012
3.694 × 1011
4
2
3
4
0.595555
4.174 × 10−9
7.008 × 10−9
7.135 × 107
1.972 × 106
z
log10 C2D,(∞)
scr
(z)
0
1
2
3
4
5
6
−4
−3
−2
−1
0
1
2
Nτ = 4 (T = 1/4)
Nτ = 6 (T = 1/6)
Nτ = 12 (T = 1/12)
Φ(z, mth)2 (matching colors)
(a) Chiral m = 0 thermal screening (2D)
z
log10 Gain(z, m)
0
1
2
3
4
5
6
0
3
6
9
12
15
m = 4
m = 3
m = 2
(b) 4D gain log10 Gain(z, m)
Figure 1. Exact diagnostics from Theorems 2.1–4.1. (a) Exact 2D chiral (m =
0) infinite-Ns spatial screening correlators log10 C2D,(∞)
scr
(z) (solid) vs. the non-
perturbative Matsubara–Combes–Thomas ceilings log10 Φ(z, sin(π/Nτ))2 (dashed)
at Nτ ∈{4, 6, 12}, showing parallel asymptotic slopes −2 arcsinh(sin(π/Nτ))/ ln 10
even at m = 0.
(b) Monotone exponential improvement log10 Gain(z, m) =
log10(Bscr(0, m)/Bscr(z, m)) of Theorem 4.1 over Bscr(0, m) = 6/m6, exceeding 106×
at (m, z) = (3, 4) and 3.69 × 1011× at (m, z) = (3, 6).
6. Verification, Cross-Checks, and Scope Boundaries
(1) Purely algebraic 140-digit certification:
certify_screening_mass.py certifies all
24 rows in Tables 1–3 using true 140-digit mpmath.iv interval arithmetic (mp.mp.dps =
mp.iv.dps = 140), employing solely arithmetic and interval square roots (zero black-box
special functions, zero quadrature, and exact integer divmod outward rounding from exact
Fraction and 1012/1024-scaled integer bounds).
(2) Independent pytest cross-checks (4/4 passing): test_screening_mass.py indepen-
dently verifies: (i) the spatial screening axial Ward identity P
z Cslice
scr (z) = Σ/m to < 10−12
on random 4D SU(3) lattices and the chiral (m = 0) 3D static non-Abelian magnetic Mat-
subara floor (Theorem 2.1(3)); (ii) direct 2D staggered matrix inversion matching Table 1 to
< 10−11, direct 1D periodic matrix inversion matching (10) to < 10−13, and 25,000-sample
Haar SU(3) MC matching Table 2; (iii) central finite-difference verification (< 10−8) of the
4D SU(3) Riemannian gradient of Cslice
scr (z) and confirmation of Theorem 4.1’s ceiling (16);
and (iv) independent 100-digit recomputation of all 24 JSON rows using mp.sin, mp.asinh,
mp.cosh, and mp.sinh.


10
LLUÍS ERIKSSON
(3) Standalone zero-axiom Lean 4.36.0 scope: The standalone file ScreeningMassCerts.lean
passes lean (-DwarningAsError=true) with zero imports, zero warnings, zero sorry, and
zero axioms across 4 theorems proved strictly by rfl.
As stated in the Abstract and
Introduction, Lean 4 formally checks the 24 exported discrete inequalities and exact ratio-
nal Bakry–Émery inequalities (matching Tables 1–3), while the analytical proofs of Theo-
rems 2.1–4.1 are carried out on paper.
(4) Physical scope boundaries: Theorem 2.1(1)–(2) hold at all couplings β ≥0 and all
Nf ≥0, whereas the chiral Matsubara floor of Theorem 2.1(3) assumes static temporal
links UD ≡IN (the dimensionally reduced 3D magnetic sector relevant at T ≫Tc, rather
than fluctuating UD(⃗x, xD) near the crossover). Theorem 3.1 provides exact 2D thermal
and 1D SU(N) benchmarks rather than 4D interacting dynamics. Theorem 4.1 requires
κQCD > 0 (i.e., N( 1
2 −24γ) > Nf m+1
2m2 , which lies in the strong-coupling heavy-quark
regime), although the two-sided Combes–Thomas gradient ceiling (16) itself holds pointwise
for every U ∈SU(N)|E| at every β ≥0.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. A. Bazavov et al., Meson screening masses in (2 + 1)-flavor QCD, Physical Review D 100 (2019), no. 9, 094510.
4. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Physics Letters B 212
(1988), no. 1, 83–87.
5. Jean-Michel Combes and Lawrence Thomas, Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger
operators, Communications in Mathematical Physics 34 (1973), no. 4, 251–270.
6. Carleton DeTar and John B. Kogut, Measuring the hadronic spectrum of the quark plasma, Physical Review D
36 (1987), no. 9, 2828–2838.
7. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
8. István Montvay and Gernot Münster, Quantum fields on a lattice, Cambridge University Press, 1994.
9. Lorenzo Ravagli and Jacobus J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Physical
Review D 76 (2007), no. 5, 054506.
10. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: eriksson.lluis@gmail.com
URL: https://airr.science/papers/ARR-2026-0HA9ZD2SWC9X2B63/
