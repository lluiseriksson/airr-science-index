# Exact Non-Perturbative Bounds for Finite-Temperature Spatial Screening Correlators and Thermal Screening Masses in Lattice QCD: Non-Vanishing Chiral-Limit Matsubara Floor, Z_N Center-Sector Splitting, and 4 arcsinh(m) Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/](https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/ARR-2026-0QGVEMW0D78A8B2M-v1.pdf](https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/ARR-2026-0QGVEMW0D78A8B2M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0QGVEMW0D78A8B2M` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** thermal screening mass, spatial pion correlator, finite-temperature lattice QCD, Matsubara frequency, Z_N center symmetry, Combes-Thomas estimate, Chebyshev polynomials, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731554](https://doi.org/10.5281/zenodo.24731554) · **ARK:** [ark:/77985/a1arr20260qgvemw0d78a8b2m.v1](https://n2t.net/ark:/77985/a1arr20260qgvemw0d78a8b2m.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Finite-Temperature Spatial Screening Correlators and Thermal Screening Masses in Lattice QCD: Non-Vanishing Chiral-Limit Matsubara Floor, Z_N Center-Sector Splitting, and 4 arcsinh(m) Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-0QGVEMW0D78A8B2M (v1). https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/ https://doi.org/10.5281/zenodo.24731554

```bibtex
@article{arr_2026_0qgvemw0d78a8b2m,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Finite-Temperature Spatial Screening Correlators and Thermal Screening Masses in Lattice QCD: Non-Vanishing Chiral-Limit Matsubara Floor, Z_N Center-Sector Splitting, and 4 arcsinh(m) Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0QGVEMW0D78A8B2M (v1)},
  url     = {https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/},
  doi     = {10.5281/zenodo.24731554},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for finite-temperature spatial pion screening correlators C_pi^{scr}(z; U) and thermal screening masses in SU(N) lattice QCD (N >= 2) with unrooted staggered quarks on D-dimensional even periodic-spatial / anti-periodic-temporal tori (D >= 2, T = 1/N_tau). First, for arbitrary static non-Abelian spatial gauge backgrounds U_{sp} paired with any uniform Z_N center-sector temporal Polyakov loop W = e^{2 pi i q / N} I_N, an exact site-diagonal unitary chiral rotation U_k = exp((i/2) phi_k epsilon_{sp}) yields an exact non-vanishing spatial Combes-Thomas screening-mass floor M_pi^{scr}(U; m) >= 2 arcsinh(sqrt(m^2 + omega_min^2)) surviving identically in the exact chiral limit m = 0 at every spatial gauge coupling and separating SU(3) trivial center (q = 0) from Z_3 center sectors (q = +-1) by a factor approaching 3 as N_tau -> infinity. Second, on 2D and 3D free staggered tori with N_z = 4K, exact Chebyshev rational propagators yield closed-form rational C_pi^{scr}(z) even at m = 0. Third, in 4D dynamical Bakry-Emery lattice QCD (kappa_{QCD} > 0), spatial Combes-Thomas block slicing and an exact finite-torus slice-sum bound on T_{N_z} yield a volume-independent 4 arcsinh(m) variance and Herbst concentration bound sharpening the naive O(m^{-6}) bound by > 1.767e11x at (4,6) and > 9.895e14x at (6,6). All 24 rows are certified in exact rational / 140-digit purely algebraic interval arithmetic, 4/4 pytest, and standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR FINITE-TEMPERATURE
SPATIAL SCREENING CORRELATORS AND THERMAL SCREENING
MASSES IN LATTICE QCD: NON-VANISHING CHIRAL-LIMIT MATSUBARA
FLOOR, ZN CENTER-SECTOR SPLITTING, AND 4 arcsinh(m) BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems for finite-temperature
spatial pion screening correlators Cscr
π (z; U) :=
1
NV
∑Nz−1
s=0
Tr(Πs+zG(U)ΠsG(U)†) and thermal
screening masses in SU(N) lattice QCD (N ≥2) with unrooted staggered quarks on D-dimensional
even periodic-spatial / anti-periodic-temporal tori Λ = TD−2
N⊥
× TNz × TNτ (D ≥2, T = 1/Nτ).
First, for arbitrary static non-Abelian spatial gauge backgrounds Usp ∈SU(N)|Esp| paired with any
uniform ZN center-sector temporal Polyakov loop W = e2πiq/NIN (q ∈{0, . . . , N −1}), an exact
site-diagonal unitary chiral rotation Uk = exp( i
2ϕk ϵsp) converts the complex Matsubara frequency
m ± iωk into the real effective mass meﬀ,k =
√
m2 + ω2
k, yielding an exact non-vanishing spatial
Combes–Thomas screening-mass floor M scr
π (U; m) ≥2 arcsinh
√
m2 + ω2
min(q; Nτ) that survives
identically in the exact chiral limit m = 0 at every spatial gauge coupling. In SU(3), this separates
the deconfined trivial center (q = 0, ωmin = sin(π/Nτ) ∼πT, screening floor ∼2πT) from the non-
trivial Z3 center sectors (q = ±1, ωmin = sin(π/(3Nτ)), screening floor ∼2π
3 T) by a certified factor
approaching 3 as Nτ →∞. Second, on 2D and 3D free staggered tori with Nz ≡0 (mod 4), exact
Chebyshev rational propagators yield closed-form rational numbers for Cscr
π (z) even at m = 0, cer-
tifying exact chiral-limit effective screening masses above the Matsubara floor for both trivial and
Z3 center sectors. Third, in 4D dynamical Bakry–Émery lattice QCD (κQCD(N, Nf, m, γ) > 0),
spatial Combes–Thomas block slicing and an exact finite-torus slice-sum bound on TNz yield a
purely algebraic, volume-independent 4 arcsinh(m) variance and Herbst concentration bound for
Cscr
π (z; U) sharpening the naive O(m−6) Bakry–Émery bound by > 1.767×1011× at (m, z) = (4, 6)
and > 9.895 × 1014× at (m, z) = (6, 6). All 24 benchmark rows are certified in exact rational and
true 140-digit purely algebraic interval arithmetic (zero black-box special functions, zero quadra-
ture), independently verified by 4/4 numerical and 3D non-Abelian tests, and checked as discrete
inequalities in standalone zero-axiom Lean 4.36.0.
1. Introduction and Main Contributions
In finite-temperature Quantum Chromodynamics, spatial correlation functions of hadronic cur-
rents at Euclidean separation z along a spatial axis decay exponentially with thermal screening
masses Mscr(T) [5, 6, 8, 3].
In the high-temperature deconfined phase, anti-periodic fermionic
temporal boundary conditions shift the lowest Matsubara frequency to ω0 = πT, driving the pseu-
doscalar (pion) screening mass toward 2πT even in the chiral limit m →0+; in contrast, non-trivial
Z3 Polyakov-loop center phases shift the effective Matsubara frequency down to π
3 T and dramati-
cally soften spatial screening.
This paper establishes three cluster-expansion-free non-perturbative theorems governing finite-
temperature spatial screening correlators for unrooted staggered quarks:
• Theorem 2.1 (Non-vanishing chiral-limit Matsubara Combes–Thomas floor and
ZN center-sector splitting): For any static non-Abelian spatial gauge background Usp ∈
SU(N)|Esp| and uniform ZN center Polyakov loop W = e2πiq/NIN, an exact site-diagonal
unitary chiral rotation Uk = exp( i
2ϕk ϵsp) proves 0 ≤Cscr
π (z; U) ≤e−2αd(z)(meﬀ−sinh α)−2
Date: December 1, 2026.
1


2
LLUÍS ERIKSSON
for meﬀ:=
q
m2 + ω2
min(q; Nτ) > 0, every m ≥0 (including m = 0), and every α ∈
[0, arcsinh meﬀ). For SU(3), this rigorously establishes the ∼3× screening-mass splitting
between the trivial center (q = 0) and Z3 center sectors (q = ±1), while for general non-
static 4D gauge fields at m > 0 we obtain the universal all-coupling decay 2 arcsinh(m).
• Theorem 3.1 (Exact rational 2D and 3D Chebyshev screening propagators at
m = 0 and m > 0): On Nz ≡0 (mod 4) staggered tori (K = Nz/4), exact Chebyshev
rational propagators AK(j; a) =
T|K−j|(1+2a)
2a(1+a)UK−1(1+2a) yield closed-form rational numbers for
Cscr
π (z) in 2D and 3D even at m = 0 for both trivial and Z3 center sectors.
• Theorem 4.1 (Volume-independent 4 arcsinh(m) 4D Bakry–Émery spatial screen-
ing concentration): In 4D dynamical lattice QCD with κQCD(N, Nf, m, γ) > 0 [1, 2],
Combes–Thomas block slicing [4] and an exact finite-torus slice-sum bound on TNz yield the
purely algebraic, volume-independent gradient ceiling Bscr(m, z; s) := 2(1+2E2)(2d(z)+r/s)2
(m−s)6E4d(z)
(r =
√
1 + s2, E = r +s), sharpening the naive O(m−6) variance bound by > 1.767×1011×
at (4, 6) and > 9.895 × 1014× at (6, 6) alongside Herbst sub-Gaussian concentration.
2. Lattice Setup, Unitary Chiral Rotation, and Matsubara Screening Floor
Let Λ := TD−2
N⊥
× TNz × TNτ (D ≥2, N⊥, Nz, Nτ ≥2 even; V⊥:= ND−2
⊥
Nτ with N0
⊥:= 1 for
D = 2, V := NzV⊥, |E| = DV ) carry gauge links Ue ∈SU(N) (N ≥2). Index coordinates as x =
(x⊥, xz, xD) where xz ∈Z/NzZ is the screening axis and xD ∈Z/NτZ is Euclidean time (T = 1/Nτ).
The staggered Dirac operator [9, 7] is Dst(U; m) := mI+Dhop(U) with Dhop(U) := Dsp(U)+DD(U),
where Dsp := 1
2
PD−1
µ=1 (Tµ −T †
µ) has periodic spatial BC and DD := 1
2(TD −T †
D) has anti-periodic
temporal BC σD(x) := (−1)δxD,Nτ −1 and staggered sign ηD(x) = (−1)
∑D−1
µ=1 xµ =: ϵsp(x) (the (D−1)-
dimensional spatial site parity). Here Dz := 1
2(Tz −T †
z ) denotes the hopping operator along the
screening axis xz. Let Πs (s ∈Z/NzZ) be the orthogonal projector onto the spatial hyperplane
{x ∈Λ : xz = s}, let d(z) := min(z mod Nz, Nz −(z mod Nz)) ∈{0, . . . , Nz/2}, and define the
torus distance dist(r, s) := d(r−s) for r, s ∈Z/NzZ. Whenever Dst(U; m) is invertible (G := D−1
st ),
define the spatial-slice local pion screening correlator at separation z:
Cscr
π (z; U) :=
1
NV
Nz−1
X
s=0
Tr
Πs+z G(U; m) Πs G(U; m)†
=
1
NV
X
x∈Λ
X
y:yz=xz+z


G(U; y, x)


2
HS ≥0.
(1)
For any family of gauge backgrounds U defined on even tori with fixed (N⊥, Nτ) and screening
length Nz →∞, we define the asymptotic Combes–Thomas spatial screening mass as the optimal
uniform exponential decay rate
Mscr
π (U; m) := sup
n
µ ≥0 :
sup
Nz even
sup
0≤z≤Nz/2
eµd(z) Cscr
π (z; U) < ∞
o
.
For any integer q ∈{0, . . . , N −1} (writing q = −1 for q ≡N −1 (mod N), e.g. q = ±1 ∈{1, 2}
(mod 3) in SU(3)), define the ZN center-sector Matsubara frequency floor
ωmin(q; Nτ) :=
min
0≤k<Nτ


sin π(2k + 1) + 2πq/N
Nτ


 .
(2)
Notice that a bona fide SU(N) temporal configuration UD(x⊥, xz, xD) = IN for xD < Nτ −1 and
UD(x⊥, xz, Nτ −1) = e2πiq/NIN ∈SU(N) (which has Polyakov loop W = e2πiq/NIN) is mapped
by the site-diagonal U(1) gauge transformation g(x) := e−2πiqxD/(NNτ)IN to the uniform temporal
background ˜UD(x) ≡e2πiq/(NNτ)IN without changing any spatial link Usp, any plaquette, any
operator norm, or Cscr
π (z; U).


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS
3
Theorem 2.1 (Non-vanishing chiral-limit Matsubara Combes–Thomas floor and ZN center split-
ting). Let D ≥2, N ≥2, and N⊥, Nz, Nτ ≥2 even.
(1) (Exact static non-Abelian chiral-limit Matsubara screening floor.) Let U = (Usp, W) be
any static SU(N) gauge configuration with arbitrary xD-independent spatial links Uµ(x) =
Uµ(x⊥, xz) ∈SU(N) (µ < D) and temporal Polyakov loop W = e2πiq/NIN (equivalently, via
g(x) = e−2πiqxD/(NNτ)IN, uniform links ˜UD(x) ≡e2πiq/(NNτ)IN). For every m ≥0 such
that meﬀ:=
p
m2 + ωmin(q; Nτ)2 > 0, Dst(U; m) is invertible even at m = 0, and for every
α ∈[0, arcsinh meﬀ) and every separation z,


WαG(U; m)W −1
α


op ≤
1
meﬀ−sinh α,
0 ≤Cscr
π (z; U) ≤
e−2αd(z)
meﬀ−sinh α
2 ,
(3)
where Wα(x) := eα dist(xz,s0) for any fixed s0. Hence the spatial screening mass obeys the
non-vanishing chiral-limit floor Mscr
π (U; m) ≥2 arcsinh
p
m2 + ωmin(q; Nτ)2 uniformly over
all static non-Abelian Usp.
(2) (SU(3) center-sector splitting.) For N = 3 and every even Nτ ≥2,
ωmin(0; Nτ) = sin
 π
Nτ

,
ωmin(±1; Nτ) = sin
 π
3Nτ

,
lim
Nτ→∞
2 arcsinh ωmin(0; Nτ)
2 arcsinh ωmin(±1; Nτ) = 3.
(4)
(3) (Universal all-coupling 4D spatial Combes–Thomas bound for general non-static U.) For ev-
ery (not necessarily static) gauge field U ∈SU(N)|E|, every m > 0, every α ∈[0, arcsinh m),
and every s, r ∈Z/NzZ,


Πr G(U; m) Πs


op ≤e−α dist(r,s)
m −sinh α,
0 ≤Cscr
π (z; U) ≤
e−2αd(z)
(m −sinh α)2 .
(5)
Remark 2.2. Strict positivity Cscr
π (z; U) > 0 fails in general under the hypotheses of Theorem 2.1:
on Nz = 2 with U ≡IN, Dz ≡0 gives Cscr
π (1; IN) = 0; similarly, on Nz = 4K in SU(2) with a
single spatial Z2 center twist Uz(·, Nz −1) = −I2, anti-periodic spatial momentum quantization
causes exact destructive interference between ±z paths at z = Nz/2, giving Cscr
π (Nz/2; U) = 0. On
free periodic Nz = 4K tori (Theorem 3.1), Cscr
π (z) > 0 holds strictly for every 0 ≤z ≤Nz/2 (and
strictly for all 0 ≤z < Nz/2 at z odd since AK(j; a) is strictly decreasing in j).
Proof. (1) Applying the U(1) gauge transformation g(x) = e−2πiqxD/(NNτ)IN replaces the temporal
links by the color-scalar uniform links ˜UD ≡e2πiq/(NNτ)IN without altering Usp, operator norms,
or Cscr
π (z; U). Because Usp is independent of xD and ˜UD is scalar in color, the temporal Fourier
transform ψ(x⊥, xz, xD) = N−1/2
τ
PNτ−1
k=0
eipkxD ˆψk(x⊥, xz) with pk := π(2k+1)
Nτ
block-diagonalizes
Dst(U; m) into Nτ independent spatial blocks. On block k, TD acts as ϵsp(x)eiθk with θk := pk+ 2πq
NNτ ,
so DD = iωk ϵsp where ωk := sin θk ∈R satisfies |ωk| ≥ωmin(q; Nτ). Decomposing the spatial
Hilbert space into ϵsp = +1 and ϵsp = −1 subspaces (since ϵspDspϵsp = −Dsp and Wα commutes
with ϵsp), the boosted operator Dα,k := Wα(mI + iωkϵsp + Dsp)W −1
α
takes the 2 × 2 block form
Dα,k =

(m + iωk)I
Aα
Bα
(m −iωk)I

,
Dsp,α =

0
Aα
Bα
0

.
Let meﬀ,k :=
q
m2 + ω2
k ≥meﬀ> 0 and define ϕk ∈(−π, π] by eiϕk = m−iωk
meﬀ,k (so eiϕk(m + iωk) =
e−iϕk(m −iωk) = meﬀ,k). Define the site-diagonal unitary matrix
Uk := exp
 i
2ϕk ϵsp

= diag
eiϕk/2I, e−iϕk/2I

.


4
LLUÍS ERIKSSON
Direct 2 × 2 block multiplication (using eiϕk/2Aαe−iϕk/2 = Aα and e−iϕk/2Bαeiϕk/2 = Bα) yields
the exact unitary equivalence
Uk Dα,k Uk = meﬀ,kI + Dsp,α.
(6)
On the even circle TNz, ∆+(xz) := dist(xz, s0) −dist(xz + 1, s0) ∈{−1, +1} everywhere, so
WαDzW −1
α
= (cosh α)Dz + (sinh α)Nz with Nz := 1
2(∆+Tz + T †
z ∆+) obeying ∥Nz∥op ≤1. Writing
Dsp,α = Dsp+(cosh α−1)Dz +(sinh α)Nz, the first two terms are anti-Hermitian while ∥Nz∥op ≤1,
so the Hermitian part satisfies 1
2(UkDα,kUk + (UkDα,kUk)†) ⪰(meﬀ,k −sinh α)I ⪰(meﬀ−sinh α)I.
Since Uk is unitary, ∥D−1
α,k∥op ≤(meﬀ−sinh α)−1 for every k, proving the first bound in (3). Ap-
plying WαGW −1
α
(centered at s0 = xz) to each basis vector ex,c (c = 1, . . . , N) and summing over
y with yz = xz + z (where Wα(y) = eαd(z) and Wα(x) = 1) yields e2αd(z) P
y:yz=xz+z ∥G(y, x)∥2
HS ≤
N(meﬀ−sinh α)−2; averaging over x ∈Λ yields (3) and, letting α ↑arcsinh meﬀ, Mscr
π (U; m) ≥
2 arcsinh meﬀ.
(2) For N = 3 and even Nτ ≥2, the angles π(2k+1)
Nτ
(q = 0) lie closest to 0 (mod π) at k = 0 ( π
Nτ ),
while for q = ±1 the angles π(2k+1±2/3)
Nτ
lie closest to 0 (mod π) at ±
π
3Nτ (specifically, k = Nτ/2−1
for q = +1 gives π −
π
3Nτ , and k = 0 for q = −1 gives
π
3Nτ ), giving (4); L’Hôpital’s rule yields
limNτ→∞
arcsinh sin(π/Nτ)
arcsinh sin(π/(3Nτ)) = 3.
(3) For any U ∈SU(N)|E| and m > 0, WαDstW −1
α
= mI + Dhop + (cosh α −1)Dz + (sinh α)Nz
has Hermitian part ⪰(m −sinh α)I, giving ∥WαGW −1
α ∥op ≤(m −sinh α)−1 and hence (5).
□
3. Exact Rational 2D and 3D Chebyshev Screening Propagators
On the free staggered torus with Usp ≡IN and Polyakov loop W = e2πiq/NIN (gauge-equivalent
to ˜UD ≡e2πiq/(NNτ)IN) on Nz = 4K (K ≥1) and D ∈{2, 3}, let Tn, Un denote Chebyshev
polynomials of the first and second kind. For any a > 0 and z ∈{0, 1, . . . , Nz/2}, define the exact
rational 1D screening kernel
SNz(z; a) :=
(
a AK(j; a)2,
z = 2j even,
1
4
AK(j + 1; a) −AK(j; a)
2,
z = 2j + 1 odd,
AK(j; a) :=
T|K−j|(1 + 2a)
2a(1 + a) UK−1(1 + 2a).
(7)
Theorem 3.1 (Exact rational 2D and 3D spatial screening correlators at m = 0 and m > 0). Let
Nz = 4K (K ≥1), Nτ ≥2 even, and q ∈{0, . . . , N −1} with m2 + ωmin(q; Nτ)2 > 0. In 2D
(N⊥= 1) and 3D (N⊥≥2 even), setting p⊥(k⊥) := 2πk⊥
N⊥
and θk := π(2k+1)+2πq/N
Nτ
,
Cscr
π (z) =
1
N⊥Nτ
N⊥−1
X
k⊥=0
Nτ−1
X
k=0
SNz

z; m2 + sin2 p⊥(k⊥) + sin2 θk

.
(8)
In particular, whenever N⊥∈{1, 4, 6}, (Nτ, q) ∈{(2, 0), (2, ±1), (4, 0), (6, 0)} (with N = 3 for
q = ±1), and m ∈Q≥0 (including the exact chiral limit m = 0), every spatial screening correlator
Cscr
π (z) is an exact rational number.
Proof. Because the directional staggered hopping operators satisfy {Dµ, Dν} = 0 for µ̸ = ν, the
positive operator D†
stDst = m2I −P
µ D2
µ is diagonal in full momentum space with eigenvalue
m2 + sin2 p⊥+ sin2 pz + sin2 θk (for D = 2, the sin2 p⊥term is absent).
Writing G = (mI −
Dsp −DD)(D†
stDst)−1, the pairwise anti-commutators {Dµ, Dν} = 0 and the parity of xz render
the directional components mR, D⊥R, DDR, and DzR mutually orthogonal in the slice-summed
Hilbert–Schmidt norm; Parseval’s identity in the transverse coordinates (x⊥, xD) therefore reduces
Cscr
π (z) to the average over (k⊥, k) of a|A(z; a)|2+|B(z; a)|2 at a = m2+sin2 p⊥+sin2 θk > 0. On the


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS
5
Nz = 4K periodic ring with pz = 2πl
4K , the even-distance component A(z; a) =
1
4K
P4K−1
l=0
eipzz
a+sin2 pz
vanishes for odd z while the odd-distance component B(z; a) =
1
4K
P4K−1
l=0
i sin pz eipzz
a+sin2 pz
vanishes for
even z. For even z = 2j, writing a + sin2 pz = 1
2(x −cos(2pz)) with x := 1 + 2a = cosh(2θ) reduces
the sum to the 2K-site periodic Green’s function
2
2K
P2K−1
r=0
e2πirj/(2K)
x−cos(2πr/(2K)) =
2 cosh((K−j)·2θ)
sinh(2θ) sinh(2Kθ) =
T|K−j|(x)
2a(1+a)UK−1(x) = AK(j; a). For odd z = 2j + 1, i sin pz eipz(2j+1) = 1
2(eipz(2j+2) −eipz(2j)) gives
B(2j + 1; a) = 1
2(AK(j + 1; a) −AK(j; a)), proving (7)–(8). For the listed (N⊥, Nτ, q), all values of
sin2 p⊥and sin2 θk lie in {0, 1
4, 1
2, 3
4, 1} ⊂Q, making Cscr
π (z) ∈Q.
□
4. Volume-Independent 4 arcsinh(m) 4D Bakry–Émery Concentration
Equip SU(N)|E| in D = 4 (N⊥, Nz, Nτ ≥4 even) with the bi-invariant Hilbert–Schmidt metric
⟨X, Y ⟩HS := Tr(X†Y ) on su(N) (RicHS = N
2 I) and the standard Wilson plaquette action SW (U) :=
β
N
P
P Re Tr(I −UP ) with coupling γ := β/N2 ≥0. For Nf ≥1 degenerate staggered flavors of bare
mass m > 0, define the Bakry–Émery curvature floor and the purely algebraic spatial-boost gradient
ceiling (for any s ∈(0, m) and 1 ≤d(z) ≤Nz/2, setting r :=
√
1 + s2 and E := r + s = earcsinh s):
κQCD(N, Nf, m, γ) := N
1
2 −24γ

−Nf
m + 1
2m2 ,
Bscr(m, z; s) := 2(1 + 2E2)(2d(z) + r/s)2
(m −s)6 E4d(z)
,
B∗
scr(m, z) :=
min
1≤k≤39 Bscr

m, z; k
40m

. (9)
Theorem 4.1 (Volume-independent 4 arcsinh(m) 4D Bakry–Émery spatial screening concentra-
tion). Let D = 4, N ≥2, Nf ≥1, N⊥, Nz, Nτ ≥4 even, β ≥0, m > 0, and 1 ≤d(z) ≤Nz/2.
(1) (Volume-independent 4 arcsinh(m) gradient ceiling.) For every U ∈SU(N)|E| and every
s ∈(0, m),


∇HSCscr
π (z; U)


2
HS ≤min
2/m6, Bscr(m, z; s)

NV
≤B∗
scr(m, z)
NV
.
(10)
(2) (Bakry–Émery variance and Herbst sub-Gaussian concentration.)
With fermion action
SF := −Nf ln det Dst(U; m), one has
RicHS + HessHS(SW + SF ) ⪰κQCD(N, Nf, m, γ) I.
Whenever κQCD(N, Nf, m, γ) > 0,
NV VarQCD
Cscr
π (z; U)

≤
B∗
scr(m, z)
κQCD(N, Nf, m, γ),
µQCD


Cscr
π (z; U) −⟨Cscr
π (z)⟩QCD


 ≥δ

≤2 exp

−
κQCD
2B∗scr(m, z)NV δ2

(∀δ > 0).
(11)
Proof. (1) Differentiating (1) along η ∈su(N)|E| gives dCscr
π (z)[η] = −2
NV Re Tr(Kz dD[η]), where
Kz := PNz−1
s=0
G Πs G† Πs+z G = GQzG with Qz := PNz−1
s=0
ΠsG†Πs+z. Because N⊥, Nz, Nτ ≥4,
forward and backward hops x+ˆµ and x−ˆµ are distinct on every axis, ensuring ∥dD[η]∥2
HS = 1
2∥η∥2
HS
identically.
For the un-boosted bound, ∥Qz∥2
HS ≤NV/m2 and ∥G∥op ≤1/m give ∥Kz∥HS ≤
√
NV /m3, so Cauchy–Schwarz gives ∥∇HSCscr
π ∥2
HS ≤
2
m6NV .
For the boosted bound, split dD[η] = dD⊥[η⊥] + dDz[ηz] into transverse links (coupling only
r′ = r) and z-links (coupling only r′ = r ± 1), with ∥dD⊥[η⊥]∥2
HS = 1
2∥η⊥∥2
HS and ∥dDz[ηz]∥2
HS =
1
2∥ηz∥2
HS. Applying (5) with α = arcsinh s (sinh α = s, eα = E, coth α = r/s) to each slice block


6
LLUÍS ERIKSSON
Πr′KzΠr = PNz−1
s=0 (Πr′GΠs)(ΠsG†Πs+z)(Πs+zGΠr) gives


Πr′KzΠr


HS ≤
√NV⊥e−αd(z)
(m −s)3
Nz−1
X
s=0
e−α(dist(r′,s)+dist(s+z,r)).
Set d∗:= dist(r′, r −z) ∈{0, . . . , Nz/2} and M := Nz/2. We claim that on any even periodic torus
TNz and for every 0 ≤d∗≤M and α > 0,
Nz−1
X
s=0
e−α(dist(r′,s)+dist(s+z,r)) ≤e−αd∗2d∗+ coth α

.
(12)
Indeed, if d∗= M then every s ∈TNz satisfies dist(r′, s) + dist(s + z, r) = M, giving exact
sum 2Me−αM < e−αM(2M + coth α). If d∗= 0, the exact sum is 1 + 2 PM−1
k=1 e−2αk + e−2αM <
1 +
2e−2α
1−e−2α = coth α. If 1 ≤d∗≤M −1, translating coordinates places r′ = 0 and r −z = d∗: the
d∗+ 1 sites s ∈{0, . . . , d∗} have distance sum d∗; the two symmetric flanks of M −d∗−1 sites each
have sums d∗+ 2k (1 ≤k ≤M −d∗−1); and the d∗+ 1 antipodal sites s ∈{M, . . . , M + d∗} have
sum Nz −d∗= d∗+ 2(M −d∗). Grouping two of the antipodal sites with the flanks yields
eαd∗
Nz−1
X
s=0
e−α(dist(r′,s)+dist(s+z,r)) = (d∗+ 1) + 2
M−d∗
X
k=1
e−2αk + (d∗−1)e−2α(M−d∗)
< (d∗+ 1) + (coth α −1) + (d∗−1)
= 2d∗−1 + coth α < 2d∗+ coth α,
proving (12) in all cases. For r′ = r we have d∗= d(z), giving e−αd(z)(2d(z) + r/s). For r′ =
r ± 1, the triangle inequality gives d∗∈{d(z) −1, d(z), d(z) + 1} (capped at M). If d∗≤d(z),
then e−αd∗(2d∗+ r/s) ≤e−α(d(z)−1)(2d(z) + r/s) directly; if d∗= d(z) + 1, the exact identity
(E2 −1)(r/s) = 2sE ·(r/s) = 2r(r +s) > 2 implies (E2 −1)(2d(z)+r/s) > 2, i.e. 2d(z)+2+r/s <
E2(2d(z) + r/s), so
e−α(d(z)+1)2d(z) + 2 + r/s

< e−α(d(z)−1)2d(z) + r/s

.
Summing ∥Πr′KzΠr∥2
HS over r = 0, . . . , Nz −1 (converting Nz · NV⊥= NV ) yields transverse
squared gradient norm ≤
2
(NV )2 NV (2d(z)+r/s)2
(m−s)6
e−4αd(z) and longitudinal squared gradient norm
(from r′ = r ± 1) ≤
2
(NV )2 NV · 2 (2d(z)+r/s)2
(m−s)6
e−4αd(z)+2α. Summing both orthogonal contributions
yields (10).
(2) For SW (U) =
β
N
P
P Re Tr(I −UP ), each link lies in 6 plaquettes in D = 4 and each pla-
quette contributes at most 4 β
N to the Hessian norm, giving | HessHS SW (η, η)| ≤24γN∥η∥2
HS.
For S1
F = −ln det Dst, ∥dD[η]∥2
HS = 1
2∥η∥2
HS and staggered parity (∥G(x + ˆµ, x)∥op ≤
1
2m) give
| HessHS S1
F (η, η)| ≤m+1
2m2 ∥η∥2
HS, hence RicHS + HessHS(SW +SF ) ⪰κQCDI. Applying Bakry–Émery
Poincaré and Herbst inequalities [1, 2] to (10) establishes (11).
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are certified in exact rational arithmetic (Python
Fraction) and true 140-digit purely algebraic interval arithmetic (mpmath.iv at 140 decimal digits,
using Machin’s formula for π and Taylor series with rigorous Lagrange remainders for sin and ln—
zero black-box special functions, zero quadrature, exact integer outward rounding).


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS
7
Table 1. Certified exact rational 2D and 3D spatial screening correlators Cscr
π (z),
effective screening masses meﬀ(z →z+1) = ln(C(z)/C(z+1)), and Matsubara floors
2 arcsinh
q
m2 + ω2
min (Theorems 2.1 and 3.1). Rows 1–7 sit in the exact chiral limit
m = 0; Rows 5–6 directly contrast trivial (q = 0) vs. Z3-center screening at Nτ = 2.
Row
Geometry / Sector
(m, z)
Cscr
π (z)
meﬀ(z →z + 1)
Floor ≥
1
12 × 4 (q = 0)
(0, 2)
[0.048395, 0.048396]
[1.366091, 1.366092]
1.316957
2
16 × 4 (q = 0)
(0, 4)
[0.003472, 0.003473]
[1.366091, 1.366092]
1.316957
3
12 × 6 (q = 0)
(0, 2)
[0.086581, 0.086582]
[1.146901, 1.146902]
0.962423
4
4 × 12 × 4 (q = 0)
(0, 2)
[0.027425, 0.027426]
[1.427300, 1.427301]
1.316957
5
12 × 2 (q = 0)
(0, 2)
[0.014744, 0.014745]
[1.774606, 1.774607]
1.762747
6
12 × 2 (Z3)
(0, 2)
[0.122500, 0.122500]
[1.119231, 1.119232]
0.962423
7
4 × 12 × 2 (Z3)
(0, 2)
[0.065984, 0.065985]
[1.159971, 1.159972]
0.962423
8
12 × 4 (q = 0)
(1/2, 2)
[0.024990, 0.024991]
[1.588857, 1.588858]
1.566799
9
4 × 12 × 4 (q = 0)
(1/2, 2)
[0.014797, 0.014798]
[1.661554, 1.661555]
1.566799
10
6 × 12 × 6 (q = 0)
(1, 2)
[0.004349, 0.004350]
[2.118623, 2.118624]
1.924847
Table
2. Certified
140-digit
SU(3)
Matsubara
screening-mass
floors
Mmin
scr (q; Nτ, m) = 2 arcsinh
p
m2 + ωmin(q; Nτ)2 comparing trivial center (q = 0)
against Z3 center (q = ±1) (Theorem 2.1(1)–(2)).
At m = 0, the ratio climbs
monotonically toward 3.
Row
(Nτ, m)
M min
scr (q = 0)
M min
scr (Z3)
Ratio q = 0/Z3
1
(4, 0)
[1.316957, 1.316958]
[0.512026, 0.512027]
[2.572050, 2.572051]
2
(6, 0)
[0.962423, 0.962424]
[0.345574, 0.345575]
[2.784998, 2.784999]
3
(8, 0)
[0.747819, 0.747820]
[0.260316, 0.260317]
[2.872728, 2.872729]
4
(12, 0)
[0.512026, 0.512027]
[0.174091, 0.174092]
[2.941133, 2.941134]
5
(4, 1/2)
[1.566799, 1.566800]
[1.073708, 1.073709]
[1.459241, 1.459242]
6
(6, 1/2)
[1.316957, 1.316958]
[1.014519, 1.014520]
[1.298109, 1.298110]
Table 3. Certified 4D dynamical Bakry–Émery 4 arcsinh(m) spatial-screening vari-
ance ceilings NV VarQCD(Cscr
π (z)) ≤B∗
scr(m, z)/κQCD (Nf = 2, valid uniformly on
every finite even periodic torus TNz for all 1 ≤d(z) ≤Nz/2) and sharpening gain
over the naive O(m−6) bound 2/(m6κQCD) (Theorem 4.1; k∗denotes the optimal
rational boost s = k∗
40m).
Row
(N, m, z, γ)
k∗
κQCD ≥
NV VarQCD(Cscr
π (z)) ≤
Gain ≥
1
(3, 2, 4, 1/200)
26
0.390000
2.194 × 10−3
3.653 × 101×
2
(3, 2, 5, 1/200)
29
0.390000
3.703 × 10−5
2.164 × 103×
3
(3, 3, 4, 1/200)
27
0.695555
8.163 × 10−7
4.832 × 103×
4
(3, 4, 4, 1/200)
28
0.827500
2.953 × 10−9
1.998 × 105×
5
(3, 4, 6, 1/200)
31
0.827500
3.338 × 10−15
1.767 × 1011×
6
(3, 6, 4, 1/100)
28
0.585555
1.559 × 10−12
4.697 × 107×
7
(3, 6, 6, 1/100)
31
0.585555
7.399 × 10−20
9.895 × 1014×
8
(2, 4, 6, 1/100)
31
0.207500
1.332 × 10−14
1.767 × 1011×


8
LLUÍS ERIKSSON
Nτ
M min
scr
2
4
6
8
10
12
0.0
0.5
1.0
1.5
2.0
q = 0 (trivial)
Z3 (q = ±1)
2πT = 2π/Nτ
(a) Chiral-limit (m = 0) Matsubara floor
z
log10 Cscr
π (z)
0
1
2
3
4
-4
-3
-2
-1
0
12 × 2 (Z3)
12 × 4 (q = 0)
12 × 2 (q = 0)
(b) Exact m = 0 decay (Nz = 12)
Figure 1. Chiral-limit (m
=
0) thermal spatial screening diagnostics from
Theorems 2.1 and 3.1.
(a) Certified SU(3) Matsubara screening-mass floor
Mmin
scr (q; Nτ, 0) = 2 arcsinh ωmin(q; Nτ) vs. Nτ for the trivial deconfined center (q = 0,
approaching 2πT, solid blue) and Z3 center (q = ±1, dashed red), showing the exact
factor-3 splitting. (b) Exact rational m = 0 spatial screening correlator log10 Cscr
π (z)
on Nz = 12 across z ∈{0, . . . , 4}, illustrating rapid exponential screening at m = 0
and strong Z3-center softening.
6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit purely algebraic certification: All verification scripts,
data, and Lean certificates are archived at AIRR record ARR-2026-0QGVEMW0D78A8B2M.
Running certify_screening_mass.py regenerates certs_screening_mass.json (all 24
rows of Tables 1–3) using exact rational arithmetic (fractions.Fraction) and true 140-
digit interval arithmetic (mpmath.iv at 140 decimal digits, zero black-box special functions,
zero quadrature, exact integer outward rounding).
(2) Independent 4/4 numerical and 3D non-Abelian verification: Running pytest -q
on test_screening_mass.py passes all 4/4 tests: (i) direct 2D and 3D real-space staggered
matrix inversion at m = 0 and m > 0 matching (8) to < 10−12; (ii) random static 3D 43
SU(3) non-Abelian verification of (3) at m = 0 for both q = 0 (W = I3) and Z3 center (W =
e2πi/3I3); (iii) random 3D 4 × 6 × 4 SU(2) central finite-difference link gradients matching
the analytic gradient to < 10−9 and obeying (10), together with exhaustive verification
of (12) on TNz; and (iv) independent 100-digit recomputation of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on ThermalScreeningMassCerts.lean passes with 0 warnings,
0 sorry, and 0 axioms across all 4 theorems (#print axioms reports does not depend
on any axioms for every theorem). Formalization boundary: Lean mechanically checks
all 24 exported discrete inequalities via definitional reflection (rfl), whereas the analytic
derivations of Theorems 2.1–4.1 are proved in Sections 2–4.
(4) Physical scope boundaries: Theorem 2.1(1)–(2) holds at every spatial gauge coupling
for static non-Abelian spatial fields in uniform ZN center sectors (including m = 0), while
Theorem 2.1(3) and Theorem 4.1(1) hold for arbitrary non-static gauge fields at all β ≥0
and m > 0. Theorem 4.1(2) requires the strong-coupling heavy-quark condition κQCD > 0;
proving a non-vanishing chiral-limit (m = 0) screening-mass floor for fully fluctuating non-
static 4D gauge fields across the weak-coupling continuum crossover [3] remains open.


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS
9
References
[1] D. Bakry and M. Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, 1123:177–206, 1985.
[2] D. Bakry, I. Gentil, and M. Ledoux. Analysis and Geometry of Markov Diffusion Operators. Springer, 2014.
[3] A. Bazavov et al. Meson screening masses in (2 + 1)-flavor QCD. Physical Review D, 100:094510, 2019.
[4] J.-M. Combes and L. Thomas. Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger operators.
Communications in Mathematical Physics, 34:251–270, 1973.
[5] C. DeTar and J. B. Kogut. The hadronic spectrum of the quark plasma. Physical Review Letters, 59(4):399–402,
1987.
[6] V. L. Eletsky and B. L. Ioffe. On temperature dependence of correlators of hadronic currents. Sov. J. Nucl. Phys.,
48:384–388, 1988.
[7] J. Kogut and L. Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review D,
11(2):395–408, 1975.
[8] M. Laine and M. Vepsäläinen. Mesonic correlation lengths in high-temperature QCD. Journal of High Energy
Physics, 2004(02):004, 2004.
[9] K. G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-0QGVEMW0D78A8B2M/
