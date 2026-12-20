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

AIRR.SCIENCE · ARR-2026-0QGVEMW0D78A8B2M v1 [Mathematical physics] 13 Dec 2026

EXACT NON-PERTURBATIVE BOUNDS FOR FINITE-TEMPERATURE
SPATIAL SCREENING CORRELATORS AND THERMAL SCREENING
MASSES IN LATTICE QCD: NON-VANISHING CHIRAL-LIMIT MATSUBARA
FLOOR, ZN CENTER-SECTOR SPLITTING, AND 4 arcsinh(m) BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative
theorems for finite-temperature
∑Nz −1
spatial pion screening correlators Cπscr (z; U ) := N1V
Tr(Π
G(U
)Πs G(U )† ) and thermal
s+z
s=0
screening masses in SU(N ) lattice QCD (N ≥ 2) with unrooted staggered quarks on D-dimensional
D−2
× TNz × TNτ (D ≥ 2, T = 1/Nτ ).
even periodic-spatial / anti-periodic-temporal tori Λ = TN
⊥
First, for arbitrary static non-Abelian spatial gauge backgrounds Usp ∈ SU(N )|Esp | paired with any
uniform ZN center-sector temporal Polyakov loop W = e2πiq/N IN (q ∈ {0, . . . , N − 1}), an exact
site-diagonal unitary chiral rotation Uk = exp( 2i ϕk ϵsp ) converts the complex Matsubara frequency
√
m ± iωk into the real effective mass meﬀ,k = m2 + ωk2 , yielding an exact non-vanishing spatial
√
2
(q; Nτ ) that survives
Combes–Thomas screening-mass floor Mπscr (U ; m) ≥ 2 arcsinh m2 + ωmin
identically in the exact chiral limit m = 0 at every spatial gauge coupling. In SU(3), this separates
the deconfined trivial center (q = 0, ωmin = sin(π/Nτ ) ∼ πT , screening floor ∼ 2πT ) from the nontrivial Z3 center sectors (q = ±1, ωmin = sin(π/(3Nτ )), screening floor ∼ 2π
T ) by a certified factor
3
approaching 3 as Nτ → ∞. Second, on 2D and 3D free staggered tori with Nz ≡ 0 (mod 4), exact
Chebyshev rational propagators yield closed-form rational numbers for Cπscr (z) even at m = 0, certifying exact chiral-limit effective screening masses above the Matsubara floor for both trivial and
Z3 center sectors. Third, in 4D dynamical Bakry–Émery lattice QCD (κQCD (N, Nf , m, γ) > 0),
spatial Combes–Thomas block slicing and an exact finite-torus slice-sum bound on TNz yield a
purely algebraic, volume-independent 4 arcsinh(m) variance and Herbst concentration bound for
Cπscr (z; U ) sharpening the naive O(m−6 ) Bakry–Émery bound by > 1.767 × 1011 × at (m, z) = (4, 6)
and > 9.895 × 1014 × at (m, z) = (6, 6). All 24 benchmark rows are certified in exact rational and
true 140-digit purely algebraic interval arithmetic (zero black-box special functions, zero quadrature), independently verified by 4/4 numerical and 3D non-Abelian tests, and checked as discrete
inequalities in standalone zero-axiom Lean 4.36.0.

1. Introduction and Main Contributions
In finite-temperature Quantum Chromodynamics, spatial correlation functions of hadronic currents at Euclidean separation z along a spatial axis decay exponentially with thermal screening
masses M scr (T ) [5, 6, 8, 3]. In the high-temperature deconfined phase, anti-periodic fermionic
temporal boundary conditions shift the lowest Matsubara frequency to ω0 = πT , driving the pseudoscalar (pion) screening mass toward 2πT even in the chiral limit m → 0+ ; in contrast, non-trivial
Z3 Polyakov-loop center phases shift the effective Matsubara frequency down to π3 T and dramatically soften spatial screening.
This paper establishes three cluster-expansion-free non-perturbative theorems governing finitetemperature spatial screening correlators for unrooted staggered quarks:
• Theorem 2.1 (Non-vanishing chiral-limit Matsubara Combes–Thomas floor and
ZN center-sector splitting): For any static non-Abelian spatial gauge background Usp ∈
SU(N )|Esp | and uniform ZN center Polyakov loop W = e2πiq/N IN , an exact site-diagonal
unitary chiral rotation Uk = exp( 2i ϕk ϵsp ) proves 0 ≤ Cπscr (z; U ) ≤ e−2αd(z) (meﬀ − sinh α)−2
Date: December 1, 2026.
1


2

LLUÍS ERIKSSON

q
2 (q; N ) > 0, every m ≥ 0 (including m = 0), and every α ∈
for meﬀ :=
m2 + ωmin
τ
[0, arcsinh meﬀ ). For SU(3), this rigorously establishes the ∼ 3× screening-mass splitting
between the trivial center (q = 0) and Z3 center sectors (q = ±1), while for general nonstatic 4D gauge fields at m > 0 we obtain the universal all-coupling decay 2 arcsinh(m).
• Theorem 3.1 (Exact rational 2D and 3D Chebyshev screening propagators at
m = 0 and m > 0): On Nz ≡ 0 (mod 4) staggered tori (K = Nz /4), exact Chebyshev
T|K−j| (1+2a)
yield closed-form rational numbers for
rational propagators AK (j; a) = 2a(1+a)U
K−1 (1+2a)
scr
Cπ (z) in 2D and 3D even at m = 0 for both trivial and Z3 center sectors.
• Theorem 4.1 (Volume-independent 4 arcsinh(m) 4D Bakry–Émery spatial screening concentration): In 4D dynamical lattice QCD with κQCD (N, Nf , m, γ) > 0 [1, 2],
Combes–Thomas block slicing [4] and an exact finite-torus slice-sum bound on TNz yield the
2 )(2d(z)+r/s)2
purely algebraic, volume-independent gradient ceiling Bscr (m, z; s) := 2(1+2E
(m−s)6 E 4d(z)
√
−6
2
(r = 1 + s , E = r + s), sharpening the naive O(m ) variance bound by > 1.767 × 1011 ×
at (4, 6) and > 9.895 × 1014 × at (6, 6) alongside Herbst sub-Gaussian concentration.
2. Lattice Setup, Unitary Chiral Rotation, and Matsubara Screening Floor
D−2
Nτ with N⊥0 := 1 for
Let Λ := TD−2
N⊥ × TNz × TNτ (D ≥ 2, N⊥ , Nz , Nτ ≥ 2 even; V⊥ := N⊥
D = 2, V := Nz V⊥ , |E| = DV ) carry gauge links Ue ∈ SU(N ) (N ≥ 2). Index coordinates as x =
(x⊥ , xz , xD ) where xz ∈ Z/Nz Z is the screening axis and xD ∈ Z/Nτ Z is Euclidean time (T = 1/Nτ ).
The staggered Dirac operator [9, 7] is Dst (U ; m) := mI+Dhop (U ) with Dhop (U ) := Dsp (U )+DD (U ),
P
†
†
1
where Dsp := 21 D−1
µ=1 (Tµ − Tµ ) has periodic spatial BC and DD := 2 (TD − TD ) has anti-periodic
∑D−1

temporal BC σD (x) := (−1)δxD ,Nτ −1 and staggered sign ηD (x) = (−1) µ=1 xµ =: ϵsp (x) (the (D−1)dimensional spatial site parity). Here Dz := 12 (Tz − Tz† ) denotes the hopping operator along the
screening axis xz . Let Πs (s ∈ Z/Nz Z) be the orthogonal projector onto the spatial hyperplane
{x ∈ Λ : xz = s}, let d(z) := min(z mod Nz , Nz − (z mod Nz )) ∈ {0, . . . , Nz /2}, and define the
−1
),
torus distance dist(r, s) := d(r − s) for r, s ∈ Z/Nz Z. Whenever Dst (U ; m) is invertible (G := Dst
define the spatial-slice local pion screening correlator at separation z:
Cπscr (z; U ) :=

Nz −1

1 X
1 X X
2
Tr Πs+z G(U ; m) Πs G(U ; m)† =
G(U ; y, x) HS ≥ 0.
NV
NV
y:y =x +z
s=0

x∈Λ

z

z

(1)
For any family of gauge backgrounds U defined on even tori with fixed (N⊥ , Nτ ) and screening
length Nz → ∞, we define the asymptotic Combes–Thomas spatial screening mass as the optimal
uniform exponential decay rate
n
o
Mπscr (U ; m) := sup µ ≥ 0 : sup
sup eµd(z) Cπscr (z; U ) < ∞ .
Nz even 0≤z≤Nz /2

For any integer q ∈ {0, . . . , N − 1} (writing q = −1 for q ≡ N − 1 (mod N ), e.g. q = ±1 ∈ {1, 2}
(mod 3) in SU(3)), define the ZN center-sector Matsubara frequency floor
ωmin (q; Nτ ) := min

0≤k<Nτ

sin

π(2k + 1) + 2πq/N
.
Nτ

(2)

Notice that a bona fide SU(N ) temporal configuration UD (x⊥ , xz , xD ) = IN for xD < Nτ − 1 and
UD (x⊥ , xz , Nτ − 1) = e2πiq/N IN ∈ SU(N ) (which has Polyakov loop W = e2πiq/N IN ) is mapped
by the site-diagonal U(1) gauge transformation g(x) := e−2πiqxD /(N Nτ ) IN to the uniform temporal
background ŨD (x) ≡ e2πiq/(N Nτ ) IN without changing any spatial link Usp , any plaquette, any
operator norm, or Cπscr (z; U ).


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS

3

Theorem 2.1 (Non-vanishing chiral-limit Matsubara Combes–Thomas floor and ZN center splitting). Let D ≥ 2, N ≥ 2, and N⊥ , Nz , Nτ ≥ 2 even.
(1) (Exact static non-Abelian chiral-limit Matsubara screening floor.) Let U = (Usp , W ) be
any static SU(N ) gauge configuration with arbitrary xD -independent spatial links Uµ (x) =
Uµ (x⊥ , xz ) ∈ SU(N ) (µ < D) and temporal Polyakov loop W = e2πiq/N IN (equivalently, via
D /(N Nτ ) I , uniform links Ũ (x) ≡ e2πiq/(N Nτ ) I ). For every m ≥ 0 such
g(x) = e−2πiqx
N
D
N
p
that meﬀ := m2 + ωmin (q; Nτ )2 > 0, Dst (U ; m) is invertible even at m = 0, and for every
α ∈ [0, arcsinh meﬀ ) and every separation z,
Wα G(U ; m)Wα−1 op ≤

1
,
meﬀ − sinh α

0 ≤ Cπscr (z; U ) ≤

e−2αd(z)
meﬀ − sinh α

2 ,

(3)

where Wα (x) := eα dist(xz ,s0 ) for any fixed s0 . Hence the
p spatial screening mass obeys the
scr
non-vanishing chiral-limit floor Mπ (U ; m) ≥ 2 arcsinh m2 + ωmin (q; Nτ )2 uniformly over
all static non-Abelian Usp .
(2) (SU(3) center-sector splitting.) For N = 3 and every even Nτ ≥ 2,
 


2 arcsinh ωmin (0; Nτ )
π
π
ωmin (0; Nτ ) = sin
,
ωmin (±1; Nτ ) = sin
,
lim
= 3.
Nτ →∞ 2 arcsinh ωmin (±1; Nτ )
Nτ
3Nτ
(4)
(3) (Universal all-coupling 4D spatial Combes–Thomas bound for general non-static U .) For every (not necessarily static) gauge field U ∈ SU(N )|E| , every m > 0, every α ∈ [0, arcsinh m),
and every s, r ∈ Z/Nz Z,
Πr G(U ; m) Πs op ≤

e−α dist(r,s)
,
m − sinh α

0 ≤ Cπscr (z; U ) ≤

e−2αd(z)
.
(m − sinh α)2

(5)

Remark 2.2. Strict positivity Cπscr (z; U ) > 0 fails in general under the hypotheses of Theorem 2.1:
on Nz = 2 with U ≡ IN , Dz ≡ 0 gives Cπscr (1; IN ) = 0; similarly, on Nz = 4K in SU(2) with a
single spatial Z2 center twist Uz (·, Nz − 1) = −I2 , anti-periodic spatial momentum quantization
causes exact destructive interference between ±z paths at z = Nz /2, giving Cπscr (Nz /2; U ) = 0. On
free periodic Nz = 4K tori (Theorem 3.1), Cπscr (z) > 0 holds strictly for every 0 ≤ z ≤ Nz /2 (and
strictly for all 0 ≤ z < Nz /2 at z odd since AK (j; a) is strictly decreasing in j).
Proof. (1) Applying the U(1) gauge transformation g(x) = e−2πiqxD /(N Nτ ) IN replaces the temporal
links by the color-scalar uniform links ŨD ≡ e2πiq/(N Nτ ) IN without altering Usp , operator norms,
or Cπscr (z; U ). Because Usp is independent of xD and ŨD is scalar in color, the temporal Fourier
−1/2 PNτ −1 ipk xD
transform ψ(x⊥ , xz , xD ) = Nτ
ψ̂k (x⊥ , xz ) with pk := π(2k+1)
block-diagonalizes
k=0 e
Nτ
iθ
k
Dst (U ; m) into Nτ independent spatial blocks. On block k, TD acts as ϵsp (x)e with θk := pk + N2πq
Nτ ,
so DD = iωk ϵsp where ωk := sin θk ∈ R satisfies |ωk | ≥ ωmin (q; Nτ ). Decomposing the spatial
Hilbert space into ϵsp = +1 and ϵsp = −1 subspaces (since ϵsp Dsp ϵsp = −Dsp and Wα commutes
with ϵsp ), the boosted operator Dα,k := Wα (mI + iωk ϵsp + Dsp )Wα−1 takes the 2 × 2 block form


(m + iωk )I
Aα
0 Aα
Dα,k =
,
Dsp,α =
.
Bα
(m − iωk )I
Bα 0
q
iϕk (m + iω ) =
k
Let meﬀ,k := m2 + ωk2 ≥ meﬀ > 0 and define ϕk ∈ (−π, π] by eiϕk = m−iω
k
meﬀ,k (so e
e−iϕk (m − iωk ) = meﬀ,k ). Define the site-diagonal unitary matrix


Uk := exp 2i ϕk ϵsp = diag eiϕk /2 I, e−iϕk /2 I .


4

LLUÍS ERIKSSON

Direct 2 × 2 block multiplication (using eiϕk /2 Aα e−iϕk /2 = Aα and e−iϕk /2 Bα eiϕk /2 = Bα ) yields
the exact unitary equivalence
Uk Dα,k Uk = meﬀ,k I + Dsp,α .
(6)
On the even circle TNz , ∆+ (xz ) := dist(xz , s0 ) − dist(xz + 1, s0 ) ∈ {−1, +1} everywhere, so
Wα Dz Wα−1 = (cosh α)Dz + (sinh α)Nz with Nz := 12 (∆+ Tz + Tz† ∆+ ) obeying ∥Nz ∥op ≤ 1. Writing
Dsp,α = Dsp +(cosh α−1)Dz +(sinh α)Nz , the first two terms are anti-Hermitian while ∥Nz ∥op ≤ 1,
so the Hermitian part satisfies 21 (Uk Dα,k Uk + (Uk Dα,k Uk )† ) ⪰ (meﬀ,k − sinh α)I ⪰ (meﬀ − sinh α)I.
−1
Since Uk is unitary, ∥Dα,k
∥op ≤ (meﬀ − sinh α)−1 for every k, proving the first bound in (3). Applying Wα GWα−1 (centered at s0 = xz ) to each basis vector ex,c (c = 1, . . . , N ) and summing over
P
y with yz = xz + z (where Wα (y) = eαd(z) and Wα (x) = 1) yields e2αd(z) y:yz =xz +z ∥G(y, x)∥2HS ≤
N (meﬀ − sinh α)−2 ; averaging over x ∈ Λ yields (3) and, letting α ↑ arcsinh meﬀ , Mπscr (U ; m) ≥
2 arcsinh meﬀ .
(q = 0) lie closest to 0 (mod π) at k = 0 ( Nπτ ),
(2) For N = 3 and even Nτ ≥ 2, the angles π(2k+1)
Nτ
π
while for q = ±1 the angles π(2k+1±2/3)
lie closest to 0 (mod π) at ± 3N
(specifically, k = Nτ /2 − 1
Nτ
τ
π
π
for q = +1 gives π − 3Nτ , and k = 0 for q = −1 gives 3Nτ ), giving (4); L’Hôpital’s rule yields
arcsinh sin(π/Nτ )
limNτ →∞ arcsinh
sin(π/(3Nτ )) = 3.

(3) For any U ∈ SU(N )|E| and m > 0, Wα Dst Wα−1 = mI + Dhop + (cosh α − 1)Dz + (sinh α)Nz
□
has Hermitian part ⪰ (m − sinh α)I, giving ∥Wα GWα−1 ∥op ≤ (m − sinh α)−1 and hence (5).
3. Exact Rational 2D and 3D Chebyshev Screening Propagators

On the free staggered torus with Usp ≡ IN and Polyakov loop W = e2πiq/N IN (gauge-equivalent
to ŨD ≡ e2πiq/(N Nτ ) IN ) on Nz = 4K (K ≥ 1) and D ∈ {2, 3}, let Tn , Un denote Chebyshev
polynomials of the first and second kind. For any a > 0 and z ∈ {0, 1, . . . , Nz /2}, define the exact
rational 1D screening kernel
(
a AK (j; a)2 ,
z = 2j even,
SNz (z; a) :=

2
1
4 AK (j + 1; a) − AK (j; a) , z = 2j + 1 odd,
AK (j; a) :=

T|K−j| (1 + 2a)
.
2a(1 + a) UK−1 (1 + 2a)

(7)

Theorem 3.1 (Exact rational 2D and 3D spatial screening correlators at m = 0 and m > 0). Let
Nz = 4K (K ≥ 1), Nτ ≥ 2 even, and q ∈ {0, . . . , N − 1} with m2 + ωmin (q; Nτ )2 > 0. In 2D
π(2k+1)+2πq/N
⊥
,
(N⊥ = 1) and 3D (N⊥ ≥ 2 even), setting p⊥ (k⊥ ) := 2πk
N⊥ and θk :=
Nτ
Cπscr (z) =

NX
τ −1
⊥ −1 N


X
1
SNz z; m2 + sin2 p⊥ (k⊥ ) + sin2 θk .
N⊥ Nτ

(8)

k⊥ =0 k=0

In particular, whenever N⊥ ∈ {1, 4, 6}, (Nτ , q) ∈ {(2, 0), (2, ±1), (4, 0), (6, 0)} (with N = 3 for
q = ±1), and m ∈ Q≥0 (including the exact chiral limit m = 0), every spatial screening correlator
Cπscr (z) is an exact rational number.
Proof. Because the directional staggered hopping operators satisfy {Dµ , Dν } = 0 for µ ̸= ν, the
P
†
positive operator Dst
Dst = m2 I − µ Dµ2 is diagonal in full momentum space with eigenvalue
m2 + sin2 p⊥ + sin2 pz + sin2 θk (for D = 2, the sin2 p⊥ term is absent). Writing G = (mI −
†
Dsp − DD )(Dst
Dst )−1 , the pairwise anti-commutators {Dµ , Dν } = 0 and the parity of xz render
the directional components mR, D⊥ R, DD R, and Dz R mutually orthogonal in the slice-summed
Hilbert–Schmidt norm; Parseval’s identity in the transverse coordinates (x⊥ , xD ) therefore reduces
Cπscr (z) to the average over (k⊥ , k) of a|A(z; a)|2 +|B(z; a)|2 at a = m2 +sin2 p⊥ +sin2 θk > 0. On the


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS

5

1 P4K−1 eipz z
Nz = 4K periodic ring with pz = 2πl
l=0
4K , the even-distance component A(z; a) = 4K
a+sin2 pz
1 P4K−1 i sin pz eipz z
vanishes for odd z while the odd-distance component B(z; a) = 4K l=0
vanishes for
a+sin2 p
z

even z. For even z = 2j, writing a + sin2 pz = 21 (x − cos(2pz )) with x := 1 + 2a = cosh(2θ) reduces
2 cosh((K−j)·2θ)
2 P2K−1
e2πirj/(2K)
the sum to the 2K-site periodic Green’s function 2K
r=0 x−cos(2πr/(2K)) = sinh(2θ) sinh(2Kθ) =
T|K−j| (x)
2a(1+a)UK−1 (x)

= AK (j; a). For odd z = 2j + 1, i sin pz eipz (2j+1) = 12 (eipz (2j+2) − eipz (2j) ) gives

B(2j + 1; a) = 21 (AK (j + 1; a) − AK (j; a)), proving (7)–(8). For the listed (N⊥ , Nτ , q), all values of
sin2 p⊥ and sin2 θk lie in {0, 41 , 12 , 43 , 1} ⊂ Q, making Cπscr (z) ∈ Q.
□
4. Volume-Independent 4 arcsinh(m) 4D Bakry–Émery Concentration
Equip SU(N )|E| in D = 4 (N⊥ , Nz , Nτ ≥ 4 even) with the bi-invariant Hilbert–Schmidt metric
⟨X, Y ⟩HS := Tr(X † Y ) on su(N ) (RicHS = N2 I) and the standard Wilson plaquette action SW (U ) :=
β P
2
P Re Tr(I −UP ) with coupling γ := β/N ≥ 0. For Nf ≥ 1 degenerate staggered flavors of bare
N
mass m > 0, define the Bakry–Émery curvature floor and the purely
algebraic spatial-boost gradient
√
ceiling (for any s ∈ (0, m) and 1 ≤ d(z) ≤ Nz /2, setting r := 1 + s2 and E := r + s = earcsinh s ):


1
m+1
κQCD (N, Nf , m, γ) := N
− 24γ − Nf
,
2
2m2


2(1 + 2E 2 )(2d(z) + r/s)2
k
∗
,
Bscr (m, z) := min Bscr m, z;
Bscr (m, z; s) :=
m . (9)
1≤k≤39
40
(m − s)6 E 4d(z)
Theorem 4.1 (Volume-independent 4 arcsinh(m) 4D Bakry–Émery spatial screening concentration). Let D = 4, N ≥ 2, Nf ≥ 1, N⊥ , Nz , Nτ ≥ 4 even, β ≥ 0, m > 0, and 1 ≤ d(z) ≤ Nz /2.
(1) (Volume-independent 4 arcsinh(m) gradient ceiling.) For every U ∈ SU(N )|E| and every
s ∈ (0, m),

min 2/m6 , Bscr (m, z; s)
B ∗ (m, z)
2
scr
∇HS Cπ (z; U ) HS ≤
≤ scr
.
(10)
NV
NV
(2) (Bakry–Émery variance and Herbst sub-Gaussian concentration.) With fermion action
SF := −Nf ln det Dst (U ; m), one has
RicHS + HessHS (SW + SF ) ⪰ κQCD (N, Nf , m, γ) I.
Whenever κQCD (N, Nf , m, γ) > 0,

N V VarQCD Cπscr (z; U ) ≤

∗ (m, z)
Bscr
,
κQCD (N, Nf , m, γ)


κQCD
2
scr
scr
NV δ
µQCD Cπ (z; U ) − ⟨Cπ (z)⟩QCD ≥ δ ≤ 2 exp − ∗
2Bscr (m, z)

(∀ δ > 0).

(11)

Proof. (1) Differentiating (1) along η ∈ su(N )|E| gives dCπscr (z)[η] = − N2V Re Tr(Kz dD[η]), where
P z −1
PNz −1
†
†
Kz := N
s=0 G Πs G Πs+z G = GQz G with Qz :=
s=0 Πs G Πs+z . Because N⊥ , Nz , Nτ ≥ 4,
forward and backward hops x+ µ̂ and x− µ̂ are distinct on every axis, ensuring ∥dD[η]∥2HS = 21 ∥η∥2HS
identically.
For the un-boosted bound, ∥Qz ∥2HS ≤ N V /m2 and ∥G∥op ≤ 1/m give ∥Kz ∥HS ≤
√
3
N V /m , so Cauchy–Schwarz gives ∥∇HS Cπscr ∥2HS ≤ m62N V .
For the boosted bound, split dD[η] = dD⊥ [η⊥ ] + dDz [ηz ] into transverse links (coupling only
r′ = r) and z-links (coupling only r′ = r ± 1), with ∥dD⊥ [η⊥ ]∥2HS = 21 ∥η⊥ ∥2HS and ∥dDz [ηz ]∥2HS =
1
2
α
2 ∥ηz ∥HS . Applying (5) with α = arcsinh s (sinh α = s, e = E, coth α = r/s) to each slice block


6

LLUÍS ERIKSSON

Πr ′ K z Πr =

PNz −1
s=0

(Πr′ GΠs )(Πs G† Πs+z )(Πs+z GΠr ) gives
√
Πr′ Kz Πr HS ≤

N −1

z
N V⊥ e−αd(z) X
′
e−α(dist(r ,s)+dist(s+z,r)) .
3
(m − s)

s=0

Set d∗ := dist(r′ , r − z) ∈ {0, . . . , Nz /2} and M := Nz /2. We claim that on any even periodic torus
TNz and for every 0 ≤ d∗ ≤ M and α > 0,
NX
z −1


′
e−α(dist(r ,s)+dist(s+z,r)) ≤ e−αd∗ 2d∗ + coth α .

(12)

s=0

Indeed, if d∗ = M then every s ∈ TNz satisfies dist(r′ , s) + dist(s + z, r) = M , giving exact
PM −1 −2αk
sum 2M e−αM < e−αM (2M + coth α). If d∗ = 0, the exact sum is 1 + 2 k=1
e
+ e−2αM <
2e−2α
′
1 + 1−e−2α = coth α. If 1 ≤ d∗ ≤ M − 1, translating coordinates places r = 0 and r − z = d∗ : the
d∗ + 1 sites s ∈ {0, . . . , d∗ } have distance sum d∗ ; the two symmetric flanks of M − d∗ − 1 sites each
have sums d∗ + 2k (1 ≤ k ≤ M − d∗ − 1); and the d∗ + 1 antipodal sites s ∈ {M, . . . , M + d∗ } have
sum Nz − d∗ = d∗ + 2(M − d∗ ). Grouping two of the antipodal sites with the flanks yields
e

αd∗

NX
z −1

e

−α(dist(r′ ,s)+dist(s+z,r))

= (d∗ + 1) + 2

s=0

MX
−d∗

e−2αk + (d∗ − 1)e−2α(M −d∗ )

k=1

< (d∗ + 1) + (coth α − 1) + (d∗ − 1)
= 2d∗ − 1 + coth α < 2d∗ + coth α,
proving (12) in all cases. For r′ = r we have d∗ = d(z), giving e−αd(z) (2d(z) + r/s). For r′ =
r ± 1, the triangle inequality gives d∗ ∈ {d(z) − 1, d(z), d(z) + 1} (capped at M ). If d∗ ≤ d(z),
then e−αd∗ (2d∗ + r/s) ≤ e−α(d(z)−1) (2d(z) + r/s) directly; if d∗ = d(z) + 1, the exact identity
(E 2 − 1)(r/s) = 2sE · (r/s) = 2r(r + s) > 2 implies (E 2 − 1)(2d(z) + r/s) > 2, i.e. 2d(z) + 2 + r/s <
E 2 (2d(z) + r/s), so


e−α(d(z)+1) 2d(z) + 2 + r/s < e−α(d(z)−1) 2d(z) + r/s .
Summing ∥Πr′ Kz Πr ∥2HS over r = 0, . . . , Nz − 1 (converting Nz · N V⊥ = N V ) yields transverse
2
squared gradient norm ≤ (N 2V )2 N V (2d(z)+r/s)
e−4αd(z) and longitudinal squared gradient norm
(m−s)6
2

e−4αd(z)+2α . Summing both orthogonal contributions
(from r′ = r ± 1) ≤ (N 2V )2 N V · 2 (2d(z)+r/s)
(m−s)6
yields (10).
β P
(2) For SW (U ) = N
P Re Tr(I − UP ), each link lies in 6 plaquettes in D = 4 and each plaβ
quette contributes at most 4 N
to the Hessian norm, giving | HessHS SW (η, η)| ≤ 24γN ∥η∥2HS .
1
For SF1 = − ln det Dst , ∥dD[η]∥2HS = 21 ∥η∥2HS and staggered parity (∥G(x + µ̂, x)∥op ≤ 2m
) give
m+1
2
1
| HessHS SF (η, η)| ≤ 2m2 ∥η∥HS , hence RicHS + HessHS (SW +SF ) ⪰ κQCD I. Applying Bakry–Émery
Poincaré and Herbst inequalities [1, 2] to (10) establishes (11).
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are certified in exact rational arithmetic (Python
Fraction) and true 140-digit purely algebraic interval arithmetic (mpmath.iv at 140 decimal digits,
using Machin’s formula for π and Taylor series with rigorous Lagrange remainders for sin and ln—
zero black-box special functions, zero quadrature, exact integer outward rounding).


FINITE-TEMPERATURE SPATIAL SCREENING MASS BOUNDS

7

Table 1. Certified exact rational 2D and 3D spatial screening correlators Cπscr (z),
effective screening
masses meﬀ (z → z+1) = ln(C(z)/C(z+1)), and Matsubara floors
q

2
2 arcsinh m2 + ωmin
(Theorems 2.1 and 3.1). Rows 1–7 sit in the exact chiral limit
m = 0; Rows 5–6 directly contrast trivial (q = 0) vs. Z3 -center screening at Nτ = 2.

Row Geometry / Sector

(m, z)

Cπscr (z)

meﬀ (z → z + 1)

Floor ≥

12 × 4 (q = 0)
16 × 4 (q = 0)
12 × 6 (q = 0)
4 × 12 × 4 (q = 0)
12 × 2 (q = 0)
12 × 2 (Z3 )
4 × 12 × 2 (Z3 )
12 × 4 (q = 0)
4 × 12 × 4 (q = 0)
6 × 12 × 6 (q = 0)

(0, 2)
(0, 4)
(0, 2)
(0, 2)
(0, 2)
(0, 2)
(0, 2)
(1/2, 2)
(1/2, 2)
(1, 2)

[0.048395, 0.048396]
[0.003472, 0.003473]
[0.086581, 0.086582]
[0.027425, 0.027426]
[0.014744, 0.014745]
[0.122500, 0.122500]
[0.065984, 0.065985]
[0.024990, 0.024991]
[0.014797, 0.014798]
[0.004349, 0.004350]

[1.366091, 1.366092]
[1.366091, 1.366092]
[1.146901, 1.146902]
[1.427300, 1.427301]
[1.774606, 1.774607]
[1.119231, 1.119232]
[1.159971, 1.159972]
[1.588857, 1.588858]
[1.661554, 1.661555]
[2.118623, 2.118624]

1.316957
1.316957
0.962423
1.316957
1.762747
0.962423
0.962423
1.566799
1.566799
1.924847

1
2
3
4
5
6
7
8
9
10

Table
2. Certified 140-digit
SU(3) Matsubara screening-mass floors
p
min (q; N , m) = 2 arcsinh
2+ω
2
Mscr
m
τ
min (q; Nτ ) comparing trivial center (q = 0)
against Z3 center (q = ±1) (Theorem 2.1(1)–(2)). At m = 0, the ratio climbs
monotonically toward 3.
Row (Nτ , m)
1
2
3
4
5
6

(4, 0)
(6, 0)
(8, 0)
(12, 0)
(4, 1/2)
(6, 1/2)

min
Mscr
(q = 0)

min
Mscr
(Z3 )

Ratio q = 0/Z3

[1.316957, 1.316958]
[0.962423, 0.962424]
[0.747819, 0.747820]
[0.512026, 0.512027]
[1.566799, 1.566800]
[1.316957, 1.316958]

[0.512026, 0.512027]
[0.345574, 0.345575]
[0.260316, 0.260317]
[0.174091, 0.174092]
[1.073708, 1.073709]
[1.014519, 1.014520]

[2.572050, 2.572051]
[2.784998, 2.784999]
[2.872728, 2.872729]
[2.941133, 2.941134]
[1.459241, 1.459242]
[1.298109, 1.298110]

Table 3. Certified 4D dynamical Bakry–Émery 4 arcsinh(m) spatial-screening vari∗ (m, z)/κ
ance ceilings N V VarQCD (Cπscr (z)) ≤ Bscr
QCD (Nf = 2, valid uniformly on
every finite even periodic torus TNz for all 1 ≤ d(z) ≤ Nz /2) and sharpening gain
over the naive O(m−6 ) bound 2/(m6 κQCD ) (Theorem 4.1; k ∗ denotes the optimal
∗
rational boost s = k40 m).
Row
1
2
3
4
5
6
7
8

(N, m, z, γ)
(3, 2, 4, 1/200)
(3, 2, 5, 1/200)
(3, 3, 4, 1/200)
(3, 4, 4, 1/200)
(3, 4, 6, 1/200)
(3, 6, 4, 1/100)
(3, 6, 6, 1/100)
(2, 4, 6, 1/100)

k∗
26
29
27
28
31
28
31
31

κQCD ≥
0.390000
0.390000
0.695555
0.827500
0.827500
0.585555
0.585555
0.207500

N V VarQCD (Cπscr (z)) ≤
−3

2.194 × 10
3.703 × 10−5
8.163 × 10−7
2.953 × 10−9
3.338 × 10−15
1.559 × 10−12
7.399 × 10−20
1.332 × 10−14

Gain ≥
3.653 × 101 ×
2.164 × 103 ×
4.832 × 103 ×
1.998 × 105 ×
1.767 × 1011 ×
4.697 × 107 ×
9.895 × 1014 ×
1.767 × 1011 ×


8

LLUÍS ERIKSSON

log10 Cπscr (z)

min
Mscr

2.0

0
q = 0 (trivial)
Z3 (q = ±1)
2πT = 2π/Nτ

1.5

-1

1.0

-2

0.5

-3

0.0
2

4

6

8

10

12

Nτ

(a) Chiral-limit (m = 0) Matsubara floor

12 × 2 (Z3 )
12 × 4 (q = 0)
12 × 2 (q = 0)

z

-4
0

1

2

3

4

(b) Exact m = 0 decay (Nz = 12)

Figure 1. Chiral-limit (m = 0) thermal spatial screening diagnostics from
Theorems 2.1 and 3.1. (a) Certified SU(3) Matsubara screening-mass floor
min (q; N , 0) = 2 arcsinh ω
Mscr
τ
min (q; Nτ ) vs. Nτ for the trivial deconfined center (q = 0,
approaching 2πT , solid blue) and Z3 center (q = ±1, dashed red), showing the exact
factor-3 splitting. (b) Exact rational m = 0 spatial screening correlator log10 Cπscr (z)
on Nz = 12 across z ∈ {0, . . . , 4}, illustrating rapid exponential screening at m = 0
and strong Z3 -center softening.

6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit purely algebraic certification: All verification scripts,
data, and Lean certificates are archived at AIRR record ARR-2026-0QGVEMW0D78A8B2M.
Running certify_screening_mass.py regenerates certs_screening_mass.json (all 24
rows of Tables 1–3) using exact rational arithmetic (fractions.Fraction) and true 140digit interval arithmetic (mpmath.iv at 140 decimal digits, zero black-box special functions,
zero quadrature, exact integer outward rounding).
(2) Independent 4/4 numerical and 3D non-Abelian verification: Running pytest -q
on test_screening_mass.py passes all 4/4 tests: (i) direct 2D and 3D real-space staggered
matrix inversion at m = 0 and m > 0 matching (8) to < 10−12 ; (ii) random static 3D 43
SU(3) non-Abelian verification of (3) at m = 0 for both q = 0 (W = I3 ) and Z3 center (W =
e2πi/3 I3 ); (iii) random 3D 4 × 6 × 4 SU(2) central finite-difference link gradients matching
the analytic gradient to < 10−9 and obeying (10), together with exhaustive verification
of (12) on TNz ; and (iv) independent 100-digit recomputation of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on ThermalScreeningMassCerts.lean passes with 0 warnings,
0 sorry, and 0 axioms across all 4 theorems (#print axioms reports does not depend
on any axioms for every theorem). Formalization boundary: Lean mechanically checks
all 24 exported discrete inequalities via definitional reflection (rfl), whereas the analytic
derivations of Theorems 2.1–4.1 are proved in Sections 2–4.
(4) Physical scope boundaries: Theorem 2.1(1)–(2) holds at every spatial gauge coupling
for static non-Abelian spatial fields in uniform ZN center sectors (including m = 0), while
Theorem 2.1(3) and Theorem 4.1(1) hold for arbitrary non-static gauge fields at all β ≥ 0
and m > 0. Theorem 4.1(2) requires the strong-coupling heavy-quark condition κQCD > 0;
proving a non-vanishing chiral-limit (m = 0) screening-mass floor for fully fluctuating nonstatic 4D gauge fields across the weak-coupling continuum crossover [3] remains open.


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
