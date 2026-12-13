# Exact Non-Perturbative Bounds for the Axial U(1)_A Anomaly Susceptibility in Lattice QCD: Matsubara Chiral Restoration, 81x SU(3) Center-Sector Suppression, Exact 1D Rational Slopes, and O(m^{-12}) 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/](https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/ARR-2026-3XZF496SM08S6VSW-v1.pdf](https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/ARR-2026-3XZF496SM08S6VSW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3XZF496SM08S6VSW` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** axial U(1)_A anomaly, chiral symmetry restoration, finite-temperature lattice QCD, Matsubara frequency, Z_3 center symmetry, Weyl character integration, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.80/10 (4★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731482](https://doi.org/10.5281/zenodo.24731482) · **ARK:** [ark:/77985/a1arr20263xzf496sm08s6vsw.v1](https://n2t.net/ark:/77985/a1arr20263xzf496sm08s6vsw.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for the Axial U(1)_A Anomaly Susceptibility in Lattice QCD: Matsubara Chiral Restoration, 81x SU(3) Center-Sector Suppression, Exact 1D Rational Slopes, and O(m^{-12}) 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-3XZF496SM08S6VSW (v1). https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/ https://doi.org/10.5281/zenodo.24731482

```bibtex
@article{arr_2026_3xzf496sm08s6vsw,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for the Axial U(1)_A Anomaly Susceptibility in Lattice QCD: Matsubara Chiral Restoration, 81x SU(3) Center-Sector Suppression, Exact 1D Rational Slopes, and O(m^{-12}) 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3XZF496SM08S6VSW (v1)},
  url     = {https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/},
  doi     = {10.5281/zenodo.24731482},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for the staggered axial U(1)_A anomaly susceptibility chi_{U(1)_A}(U; m) = chi_pi - chi_delta = (2 m^2 / NV) Tr((m^2 I - D_hop^2)^{-2}) in finite-temperature SU(N) lattice QCD (N >= 2). First, at every coupling beta >= 0, we prove universal spectral sandwiches, a near-zero-mode topological anomaly floor, and for arbitrary static non-Abelian spatial fields paired with Polyakov-gauge Z_N center temporal links, exact quadratic Matsubara restoration chi_{U(1)_A} <= 2 m^2 / (m^2 + omega_min^2)^2 -> 0 as m -> 0+, separating SU(3) trivial-center from Z_3-center ceilings by a factor approaching 3^4 = 81. Second, in 1D staggered lattice QCD on any even temporal ring, exact Weyl-integral Laurent extraction yields closed-form rational susceptibilities and exact quadratic chiral slopes (472/69 at N_tau=2 and 960/23 at N_tau=4 in SU(3), N_f=2). Third, in 4D dynamical Bakry-Emery lattice QCD (kappa_{QCD} > 0), midpoint subtraction on M^3 via Tr(D_hop dD_hop) === 0 yields an O(m^{-12}) variance and Herbst concentration ceiling beating the unconstrained O(m^{-6}) un-subtracted bound by > 262.6x at m=12 and > 1240x at m=16 (and beating the lattice-clamped |lambda|<=4 bound by > 231.5x and > 804.3x). All 24 rows are certified in exact rational / 140-digit purely algebraic arithmetic, 4/4 pytest, and standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR THE AXIAL U(1)A ANOMALY
SUSCEPTIBILITY IN LATTICE QCD: MATSUBARA CHIRAL
RESTORATION, 81× SU(3) CENTER-SECTOR SUPPRESSION, EXACT 1D
RATIONAL SLOPES, AND O(m−12) 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems for the staggered
axial U(1)A anomaly susceptibility χU(1)A(U; m) := χπ(U; m)−χδ(U; m) = 2m2
NV Tr
(
(m2I−Dhop(U)2)−2)
in finite-temperature SU(N) lattice QCD (N ≥2) on D-dimensional even periodic-spatial / anti-
periodic-temporal tori (T = 1/Nτ). First, at every gauge coupling β ≥0, we establish the univer-
sal spectral sandwich
2m2
(m2+D2)2 ≤χU(1)A(U; m) ≤
2
m2 and a near-zero-mode lower bound quan-
tifying topological anomaly enhancement.
Conversely, for arbitrary static non-Abelian spatial
gauge backgrounds Usp paired with any uniform ZN center-sector Polyakov loop W = e2πiq/NIN,
temporal Matsubara gap protection proves exact quadratic U(1)A restoration χU(1)A(U; m) ≤
2m2
(m2+ω2
min(q;Nτ ))2 →0 as m →0+, separating SU(3) trivial-center (q = 0) from Z3-center (q = ±1)
ceilings by a factor approaching 34 = 81 as m →0+ and Nτ →∞. Second, in 1D finite-temperature
staggered lattice QCD on any even temporal ring TNτ , exact Weyl-integral Laurent extraction yields
closed-form rational formulas for ⟨χU(1)A⟩1D in SU(3) (Nf = 2) and SU(2) (Nf = 1, 2), proving
exact quadratic O(m2) restoration with rational chiral slopes 472
69 (Nτ = 2) and 960
23 (Nτ = 4) for
SU(3), Nf = 2. Third, in 4D dynamical Bakry–Émery lattice QCD (κQCD > 0, Ns, Nτ ≥4 even),
subtracting the spectral midpoint of M 3 via Tr(Dhop dDhop[η]) ≡0 yields an O(m−12) variance and
Herbst concentration ceiling Bmid
A
(m) = 4096(3m4+48m2+256)2
m8(m2+16)6
sharpening the unconstrained (λ ∈R)
un-subtracted O(m−6) spectral ceiling
3125
1458m6 by > 262.6× at m = 12 and > 1240× at m = 16 (and
beating the lattice-clamped |λ| ≤4 un-subtracted ceiling by > 231.5× and > 804.3×, respectively).
All 24 benchmark rows are certified in exact rational and true 140-digit purely algebraic interval
arithmetic, 4/4 independent numerical tests, and standalone zero-axiom Lean 4.36.0.
1. Introduction and Main Contributions
Effective restoration of the anomalous axial U(1)A symmetry [7] near the thermal crossover of
two-flavor QCD directly governs the universality class and order of the chiral transition [6, 1, 4].
On the lattice, U(1)A breaking is probed by the difference of connected pseudoscalar (π) and scalar
(δ) susceptibilities, χU(1)A := χπ −χδ, which receives an O(m−2) enhancement from Dirac zero
modes yet vanishes as O(m2) whenever the Dirac spectrum has an infrared gap [1].
We establish three cluster-expansion-free non-perturbative theorems for staggered quarks [8, 5]:
• Theorem 2.1 (Spectral sandwiches, zero-mode floor, and 81× SU(3) suppression):
For every D-dimensional gauge field U,
2m2
(m2+D2)2 ≤χU(1)A(U; m) ≤
2
m2 , with an explicit
near-zero-mode floor. For arbitrary static spatial links Usp with Polyakov-gauge ZN center
links (W = e2πiq/NIN), Matsubara gap protection forces χU(1)A(U; m) ≤
2m2
(m2+ω2
min(q;Nτ))2 =
O(m2), suppressing q = 0 relative to q = ±1 ceilings in SU(3) by a factor approaching
34 = 81.
• Theorem 3.1 (Exact rational 1D U(1)A susceptibilities and chiral slopes): On any
even temporal ring TNτ (Nτ = 2K ≥2), Weyl-integral Laurent extraction yields closed-form
Date: December 1, 2026.
1


2
LLUÍS ERIKSSON
rational formulas for ⟨χU(1)A⟩1D in SU(3) (Nf = 2) and SU(2) (Nf = 1, 2), proving exact
O(m2) restoration with rational slopes 472
69 (Nτ = 2) and 960
23 (Nτ = 4) in SU(3), Nf = 2.
• Theorem 4.1 (O(m−12) midpoint-cancellation 4D Bakry–Émery concentration):
In 4D dynamical lattice QCD (κQCD > 0, Ns, Nτ ≥4 even) [2, 3], subtracting the spectral
midpoint of M3 via Tr(Dhop dDhop[η]) ≡0 upgrades the gradient ceiling from the uncon-
strained (λ ∈R) un-subtracted O(m−6) bound Bspec
A
(m) =
3125
1458m6 to Bmid
A
(m) = O(m−12),
sharpening variance and Herbst concentration bounds by > 262.6× at m = 12 and > 1240×
at m = 16.
2. Staggered U(1)A Identity, Spectral Sandwiches, and Matsubara Restoration
Let Λ := TD−1
Ns
× TNτ (D ≥2, Ns, Nτ ≥2 even, V := ND−1
s
Nτ, |E| = DV ) carry gauge links
Uµ(x) ∈SU(N) (N ≥2). The staggered Dirac operator is Dst(U; m) := mI + Dhop(U), where the
anti-Hermitian hopping operator acts by
Dhop(U)ψ

(x) := 1
2
D
X
µ=1
ηµ(x)

σµ(x) Uµ(x)ψ(x + ˆµ)
−σµ(x −ˆµ) Uµ(x −ˆµ)†ψ(x −ˆµ)

,
(1)
with staggered phases ηµ(x) := (−1)
∑
ν<µ xν, periodic spatial BC (σµ ≡1 for µ < D), and anti-
periodic temporal BC σD(x) := (−1)δxD,Nτ −1. Write G := Dst(U; m)−1 and M := (D†
stDst)−1 =
(m2I −D2
hop)−1 for m > 0.
Since H := −iDhop is Hermitian with real eigenvalues {λk}NV
k=1
obeying |λk| ≤∥Dhop∥op ≤D, the staggered chiral condensate, pseudoscalar (π) susceptibility, and
connected scalar (δ) susceptibility are
Σ(U; m) =
1
NV Tr(G) =
m
NV Tr(M),
χπ(U; m) :=
1
NV Tr(G†G) = Σ(U; m)
m
,
χδ(U; m) := −1
NV Tr(G2) = ∂Σ(U; m)
∂m
=
1
NV
NV
X
k=1
λ2
k −m2
(m2 + λ2
k)2 .
Taking the difference defines the axial U(1)A susceptibility observable:
χU(1)A(U; m) := χπ(U; m) −χδ(U; m) =
1
NV
NV
X
k=1
2m2
(m2 + λ2
k)2 = 2m2
NV Tr
M(U; m)2
> 0.
(2)
For q ∈{0, . . . , N −1} (writing q = −1 for q ≡N −1 (mod N)), define the Matsubara gap
ωmin(q; Nτ) :=
min
0≤k<Nτ


sin π(2k + 1) + 2πq/N
Nτ


 .
Theorem 2.1 (All-coupling U(1)A spectral bounds, zero-mode floor, and 81× Matsubara suppres-
sion). Let D ≥2, N ≥2, Ns, Nτ ≥2 even, and m > 0.
(1) (Universal all-coupling spectral sandwich and near-zero-mode floor.) For every gauge con-
figuration U ∈SU(N)|E|,
2m2
(m2 + D2)2 ≤χU(1)A(U; m) ≤2
m2 .
(3)
Moreover, if Dhop(U) has n0(U; ϵ) eigenvalues with |λk| ≤ϵ, then
χU(1)A(U; m) ≥
2m2
(m2 + ϵ2)2
n0(U; ϵ)
NV

= 2 n0(U; 0)
m2 NV
for exact zero modes ϵ = 0

.
(4)


AXIAL U(1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD
3
(2) (Static non-Abelian quadratic Matsubara U(1)A restoration.) Let U = (Usp, W) be any
static SU(N) background with arbitrary xD-independent spatial links Uµ(x) = Uµ(xsp) in
SU(N) (µ < D) and Polyakov-gauge ZN center temporal links UD(xsp, xD) = IN for xD <
Nτ −1, UD(xsp, Nτ −1) = W := e2πiq/NIN (equivalent via g(x) = e−2πiqxD/(NNτ)IN to
˜UD ≡e2πiq/(NNτ)IN). Then every eigenvalue of H = −iDhop(U) obeys |λk| ≥ωmin(q; Nτ),
and consequently
2m2
(m2 + D2)2 ≤χU(1)A(U; m) ≤
2m2
m2 + ωmin(q; Nτ)22
m→0+
−−−−→0.
(5)
(3) (81× SU(3) center-sector ceiling suppression.)
For N = 3 and even Nτ ≥2, writing
CMat(q; Nτ, m) :=
2m2
(m2+ωmin(q;Nτ)2)2 with ωmin(0; Nτ) = sin(π/Nτ) and ωmin(±1; Nτ) =
sin(π/(3Nτ)),
lim
m→0+
CMat(±1; Nτ, m)
CMat(0; Nτ, m) =
 sin(π/Nτ)
sin(π/(3Nτ))
4
Nτ→∞
−−−−→34 = 81.
(6)
Proof. (1) Each hopping direction in (1) has operator norm ≤1, so ∥H∥op = ∥Dhop∥op ≤D and
every λ2
k ∈[0, D2]. Since u 7→
2m2
(m2+u)2 is strictly decreasing on [0, ∞), (2) yields (3); retaining only
the n0(U; ϵ) modes with λ2
k ≤ϵ2 yields (4).
(2) Applying the U(1) gauge transformation g(x) = e−2πiqxD/(NNτ)IN replaces the temporal links
by color-scalar ˜UD ≡e2πiq/(NNτ)IN without changing the spectrum of Dhop. Because Usp is xD-
independent, temporal Fourier modes pk = π(2k+1)
Nτ
block-diagonalize Dhop into blocks Dsp + iωkϵsp
with ωk := sin(pk + 2πq
NNτ ) and spatial site parity ϵsp := ηD. Since ϵspDsp + Dspϵsp = 0, the squared
operator decouples identically as
−(Dsp + iωkϵsp)2 = −D2
sp + ω2
kI ⪰ωmin(q; Nτ)2I,
implying λ2
j ≥ωmin(q; Nτ)2 for every eigenvalue λj of H. Substituting this spectral gap into (2)
gives (5).
(3) Letting m →0+ cancels 2m2 in CMat(±1)/CMat(0), leaving
ωmin(0; Nτ)/ωmin(±1; Nτ)
4,
which approaches 34 = 81 as Nτ →∞.
□
3. Exact Rational 1D U(1)A Susceptibilities and Chiral Slopes
On an even 1D temporal ring TNτ (Nτ = 2K ≥2) with Polyakov loop P = U0 · · · UNτ−1 ∈
SU(N) (eigenangles {θa}N
a=1) and Nf degenerate staggered flavors (SW ≡0), det(mI + D1D(U)) =
2N(1−Nτ) QN
a=1(c + cos θa) with exact positive-integer polynomials c := cosh(Nτ arcsinh m) > 1
and α := sinh(Nτ arcsinh m)/
√
1 + m2 > 0, giving Σ1D = α fW (P; c) where fW :=
1
N
PN
a=1(c +
cos θa)−1. Define g2(P; c) := −∂cfW (P; c) = 1
N
PN
a=1(c + cos θa)−2.
Theorem 3.1 (Exact rational 1D SU(3) and SU(2) U(1)A susceptibilities and quadratic chiral
slopes). Let Nτ = 2K ≥2 even and m > 0.
(1) (Exact 1D U(1)A reduction.) For every U ∈SU(N)Nτ ,
χ1D
U(1)A(U; m, Nτ) =
 α
m −Nτc −mα
1 + m2

fW (P; c) + Nτα2 g2(P; c).
(7)
In particular, for Nτ = 2 (c = 1 + 2m2, α = 2m), χ1D
U(1)A(U; m, 2) = 8m2 g2(P; 1 + 2m2).


4
LLUÍS ERIKSSON
(2) (Exact rational Weyl integrals.)
Setting Q3,2(c) := 16c6 −8c4 + 16c3 + 3c2 −6c + 2,
Q2,2(c) := 8c4 + 12c2 + 1, and Q2,1(c) := 4c2 + 1:
⟨fW ⟩3,2 = 48c5 −16c3 + 24c2 + 3c −3
3Q3,2(c)
,
⟨g2⟩3,2 = 48c4 + 16c2 −16c + 11
3Q3,2(c)
,
(8)
⟨fW ⟩2,2 = 2c(4c2 + 3)
Q2,2(c)
,
⟨g2⟩2,2 = 2(4c2 + 1)
Q2,2(c) ,
(9)
⟨fW ⟩2,1 =
4c
Q2,1(c),
⟨g2⟩2,1 =
4
Q2,1(c).
(10)
(3) (Exact quadratic chiral-limit restoration slopes.) For (N, Nf) ∈{(3, 2), (2, 2), (2, 1)} and
every even Nτ ≥2, ⟨χ1D
U(1)A⟩N,Nf is an exact rational number for every m ∈Q>0 and obeys
lim
m→0+
⟨χ1D
U(1)A(m, Nτ)⟩N,Nf
m2
= N3
τ ⟨g2⟩N,Nf


c=1 −Nτ(N2
τ −4)
3
⟨fW ⟩N,Nf


c=1 > 0,
(11)
yielding exact rational slopes 472
69 (Nτ = 2) and 960
23 (Nτ = 4) for SU(3), Nf = 2; 80
21 (Nτ = 2)
and 416
21 (Nτ = 4) for SU(2), Nf = 2; and 32
5 (Nτ = 2) for SU(2), Nf = 1.
Proof. (1) Differentiating Σ1D = α(m, Nτ) fW (P; c(m, Nτ)) using ∂mc = Nτα, ∂cfW = −g2, and
∂mα = Nτc−mα
1+m2
gives χ1D
U(1)A = Σ1D
m −∂mΣ1D = ( α
m −∂mα)fW + Nτα2g2, proving (7).
(2) For SU(3), Nf = 2, multiplying fW and g2 by the determinant weight D2
1 = Q3
a=1(c +
cos θa)2 cancels all denominators, leaving symmetric Laurent polynomials fW D2
1 and g2D2
1 =
1
3
P
a<b(c + cos θa)2(c + cos θb)2.
Extracting the constant term [z0
1z0
2] against the Weyl factor
1
6|∆(z1, z2, (z1z2)−1)|2 yields Z3,2(c) = Q3,2(c)/16 and (8); similarly, [z0] of 1
2(2 −z2 −z−2)(c +
cos θ)2Nf−p for p ∈{0, 1, 2} (giving Z, Z⟨fW ⟩, and Z⟨g2⟩) yields (9)–(10).
(3) As m →0+, c = 1 + N2
τ
2 m2 + O(m4) and α = Nτm + Nτ(N2
τ −4)
6
m3 + O(m5), so α
m −∂mα =
−Nτ(N2
τ −4)
3
m2+O(m4) and Nτα2 = N3
τ m2+O(m4). Since Q3,2(1) = 23, Q2,2(1) = 21, and Q2,1(1) =
5 are strictly positive, dividing (7) by m2 and letting m →0+ yields (11), which is strictly positive
for every even Nτ ≥2 because 1 + cos θa ≤2 implies g2(P; 1) ≥1
2fW (P; 1) > 1
3fW (P; 1) pointwise
(hence N3
τ ⟨g2⟩|c=1 > Nτ(N2
τ −4)
3
⟨fW ⟩|c=1). Evaluating (⟨fW ⟩, ⟨g2⟩)|c=1 = ( 56
69, 59
69) for SU(3), Nf = 2,
( 14
21, 10
21) for SU(2), Nf = 2, and ( 4
5, 4
5) for SU(2), Nf = 1 yields the stated rational slopes.
□
4. O(m−12) Midpoint-Cancellation 4D Bakry–Émery Concentration
Let Λ := T3
Ns ×TNτ (Ns, Nτ ≥4 even, V := N3
s Nτ, |E| = 4V ) carry SU(N) gauge links equipped
with the Hilbert–Schmidt metric ⟨X, Y ⟩HS := Tr(X†Y ) on su(N) (RicHS =
N
2 I), unoriented-
plaquette Wilson action SW (U) := β
N
P
P Re Tr(I −UP ) (γ := β/N2 ≥0), and Nf ≥1 staggered
flavors (SF := −Nf ln det(mI + Dhop(U))). Define the curvature floor, the unconstrained (λ ∈R)
un-subtracted O(m−6) spectral gradient ceiling, and the O(m−12) midpoint-cancellation gradient
ceiling:
κQCD(N, Nf, m, γ) := N
1
2 −24γ

−Nf
m + 1
2m2 ,
Bspec
A
(m) :=
3125
1458 m6 ,
Bmid
A
(m) := 4096
3m4 + 48m2 + 256
2
m8(m2 + 16)6
,
B∗
A(m) := min
Bspec
A
(m), Bmid
A
(m)

.
(12)
Theorem 4.1 (O(m−12) 4D Bakry–Émery concentration for χU(1)A(U; m)). Let D = 4, N ≥2,
Nf ≥1, Ns, Nτ ≥4 even, β ≥0, and m > 0.


AXIAL U(1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD
5
(1) (O(m−12) midpoint-cancellation gradient ceiling.) For every U ∈SU(N)|E|,


∇HSχU(1)A(U; m)


2
HS ≤B∗
A(m)
NV
= O

1
m12 NV

.
(13)
(2) (Bakry–Émery variance and Herbst concentration.) Whenever κQCD(N, Nf, m, γ) > 0,
NV VarQCD
χU(1)A(U; m)

≤
B∗
A(m)
κQCD(N, Nf, m, γ),
µQCD


χU(1)A(U; m) −⟨χU(1)A⟩QCD


 ≥δ

≤2 exp

−κQCD
2B∗
A(m)NV δ2

(∀δ > 0).
(14)
Proof. (1) Differentiating (2) along η ∈su(N)|E| using dM = M(Dhop dDhop + dDhop Dhop)M and
cyclicity of the trace yields
dχU(1)A[η] = 8m2
NV Re Tr
M3Dhop dDhop[η]

.
Because Ns, Nτ ≥4, forward and backward hops are disjoint on every axis, ensuring ∥dDhop[η]∥2
HS =
1
2∥η∥2
HS and the gauge-invariant 2-step trace identity Tr(Dhop(U)2) ≡−2NV .
Differentiating
Tr(D2
hop) ≡−2NV gives Tr(Dhop dDhop[η]) ≡0, so subtracting the spectral midpoint c3 := 1
2
 1
m6 +
1
(m2+16)3

of M3 (since spec(M3) ⊆[(m2 + 16)−3, m−6]) leaves dχU(1)A[η] invariant:
dχU(1)A[η] = 8m2
NV Re Tr
(M3 −c3I)Dhop dDhop[η]

.
Using ∥M3 −c3I∥op ≤(m2+16)3−m6
2m6(m2+16)3 = 8(3m4+48m2+256)
m6(m2+16)3
, ∥Dhop∥2
HS = 2NV , and Cauchy–Schwarz
with ∥dDhop[η]∥2
HS = 1
2∥η∥2
HS yields


∇HSχU(1)A


2
HS ≤32m4
(NV )2 · 2NV · 64(3m4 + 48m2 + 256)2
m12(m2 + 16)6
= Bmid
A
(m)
NV
.
Without midpoint subtraction, supλ∈R |λ|(m2 + λ2)−3 =
25
√
5
216m5 (attained at |λ| = m/
√
5) yields
∥M3Dhop∥2
HS ≤
3125
46656m10 NV , so the unconstrained un-subtracted bound is 32m4
NV ·
3125
46656m10 = Bspec
A
(m)
NV
(for m > 4
√
5, clamping |λ| ≤4 without midpoint subtraction gives
512m4
(m2+16)6 = O(m−8), which
Bmid
A
(m) = O(m−12) still beats by > 231.5× at m = 12 and > 804.3× at m = 16), proving (13).
(2) In D = 4, each unoriented plaquette has 4-edge Hessian bound 4 β
N and each link lies in 6
plaquettes, giving | HessHS SW (η, η)| ≤24γN∥η∥2
HS. For S1
F = −ln det Dst,
HessHS S1
F (η, η) = Tr
G dDhop[η] G dDhop[η]

−Tr
G d2Dhop[η, η]

;
bipartite staggered parity makes mM d2Dhop traceless so only −DhopM (with ∥DhopM∥op ≤
1
2m) pairs with ∥d2Dhop∥1 ≤∥η∥2
HS, while ∥G∥op ≤m−1 and ∥dDhop[η]∥2
HS =
1
2∥η∥2
HS yield
| HessHS SF (η, η)| ≤Nf m+1
2m2 ∥η∥2
HS.
Combining with RicHS =
N
2 I gives RicHS + HessHS(SW +
SF ) ⪰κQCDI, and applying the Bakry–Émery Poincaré and Herbst inequalities [2, 3] to (13)
yields (14).
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are certified in exact rational arithmetic (Python
Fraction) and true 140-digit purely algebraic interval arithmetic (mpmath.iv at 140 decimal digits,
using Machin’s formula for π and Taylor series with rigorous Lagrange remainders for sin—zero
black-box special functions, zero quadrature, exact integer outward rounding).


6
LLUÍS ERIKSSON
Table 1. Certified exact rational 1D axial U(1)A susceptibility ⟨χ1D
U(1)A⟩, normalized
ratio ⟨χ1D
U(1)A⟩/m2, and exact chiral-limit quadratic slope limm→0+⟨χ1D
U(1)A⟩/m2 (The-
orem 3.1).
Row (N, Nf, Nτ, m)
c
⟨χ1D
U(1)A⟩
⟨χ1D
U(1)A⟩/m2
Chiral slope
1
(3, 2, 2, 1/10)
51/50
[0.066597, 0.066598]
[6.659717, 6.659718]
[6.840579, 6.840580]
2
(3, 2, 2, 1/4)
9/8
[0.362429, 0.362430]
[5.798868, 5.798869]
[6.840579, 6.840580]
3
(3, 2, 2, 1/2)
3/2
[0.907075, 0.907076]
[3.628303, 3.628304]
[6.840579, 6.840580]
4
(3, 2, 2, 1)
3
[0.929691, 0.929692]
[0.929691, 0.929692]
[6.840579, 6.840580]
5
(3, 2, 4, 1/10)
1351/1250 [0.386983, 0.386984]
[38.698323, 38.698324]
[41.739130, 41.739131]
6
(3, 2, 4, 1/4)
49/32
[1.598676, 1.598677]
[25.578830, 25.578831]
[41.739130, 41.739131]
7
(3, 2, 4, 1/2)
7/2
[1.907166, 1.907167]
[7.628665, 7.628666]
[41.739130, 41.739131]
8
(2, 2, 2, 1/4)
9/8
[0.209037, 0.209038]
[3.344602, 3.344603]
[3.809523, 3.809524]
9
(2, 2, 4, 1/4)
49/32
[0.918726, 0.918727]
[14.699618, 14.699619]
[19.809523, 19.809524]
10
(2, 1, 2, 1/4)
9/8
[0.329896, 0.329897]
[5.278350, 5.278351]
[6.400000, 6.400000]
Table 2. Certified 140-digit static non-Abelian SU(3) Matsubara U(1)A restoration
ceilings CMat(q; Nτ, m) =
2m2
(m2+ω2
min)2 comparing trivial center (q = 0) vs. Z3 center
(q = ±1) (Theorem 2.1(2)–(3); ratio approaches 34 = 81; Row 6’s 1.280001 reflects
outward interval rounding on Taylor sin(π/6) around exact 32/25 = 1.28).
Row
(Nτ, m)
CMat(q = 0) ≤
CMat(Z3) ≤
Ratio Z3/(q = 0)
1
(4, 1/10)
0.076894
3.374364
[43.883594, 43.883595]
2
(6, 1/10)
0.295858
12.404495
[41.927192, 41.927193]
3
(8, 1/20)
0.225377
13.099370
[58.122144, 58.122145]
4
(12, 1/50)
0.176171
12.512123
[71.022687, 71.022688]
5
(4, 1/4)
0.395062
7.455138
[18.870817, 18.870818]
6
(6, 1/4)
1.280001
14.560778
[11.375607, 11.375608]
Table
3. Certified
4D
dynamical
Bakry–Émery
O(m−12)
variance
ceilings
NV VarQCD(χU(1)A) ≤B∗
A(m)/κQCD and sharpening gain Bspec
A
(m)/B∗
A(m) over
the unconstrained (λ ∈R) un-subtracted O(m−6) spectral bound
3125
1458m6 (Theo-
rem 4.1).
Row
(N, Nf, m, γ)
κQCD ≥
NV VarQCD(χU(1)A) ≤
Gain ≥
1
(3, 2, 6, 1/200)
0.945555
4.498 × 10−6
1.080 × 101×
2
(3, 2, 8, 1/200)
0.999375
2.273 × 10−7
3.600 × 101×
3
(3, 2, 10, 1/200)
1.030000
2.006 × 10−8
1.037 × 102×
4
(3, 2, 12, 1/200)
1.049722
2.604 × 10−9
2.626 × 102×
5
(3, 2, 16, 1/200)
1.073593
9.596 × 10−11
1.240 × 103×
6
(3, 2, 12, 1/100)
0.689722
3.963 × 10−9
2.626 × 102×
7
(3, 3, 10, 1/100)
0.615000
3.360 × 10−8
1.037 × 102×
8
(2, 2, 12, 1/100)
0.429722
6.360 × 10−9
2.626 × 102×
6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit purely algebraic certification: All verification scripts,
data, and Lean certificates are archived at AIRR record ARR-2026-3XZF496SM08S6VSW.
Running certify_u1a.py regenerates certs_u1a.json (all 24 rows of Tables 1–3) using


AXIAL U(1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD
7
m
⟨χ1D
U(1)A⟩
0.0
0.2
0.4
0.6
0.8
1.0
0.0
0.5
1.0
1.5
2.0
SU(3), Nτ = 4
SU(3), Nτ = 2
SU(2), Nτ = 2
(a) Exact 1D U(1)A (Nf = 2)
Nτ
CMat(Z3)/CMat(0)
2
4
6
8
10
12
0
20
40
60
80
m →0+ (→81)
m = 0.10
m = 0.25
(b) SU(3) center suppression
Figure 1. Axial U(1)A restoration diagnostics from Theorems 2.1 and 3.1. (a)
Exact rational 1D ⟨χ1D
U(1)A⟩(Nf = 2) vs. quark mass m ∈[0, 1], showing quadratic
O(m2) restoration as m →0+ with exact rational slopes
472
69 and
960
23 (SU(3)).
(b) Static non-Abelian SU(3) Matsubara ceiling ratio CMat(Z3)/CMat(0) vs. Nτ,
climbing monotonically toward 34 = 81 in the chiral limit.
exact rational arithmetic and 140-digit mpmath.iv Machin π and Taylor sin (zero black-box
special functions, zero quadrature, exact integer outward rounding).
(2) Independent 4/4 numerical, Monte Carlo, and 3D non-Abelian verification: Run-
ning pytest -q on test_u1a.py passes all 4/4 tests: (i) direct 1D matrix traces match-
ing (7) to < 10−12 plus 40,000-sample SU(3) Haar Monte Carlo matching (8); (ii) random
static 3D 43 SU(3) non-Abelian verification of (5) for both q = 0 and Z3 center; (iii) random
3D 43 SU(2) central finite-difference link gradients matching analytic gradients to < 10−9
and obeying the midpoint-cancellation ceiling; and (iv) independent 100-digit recomputa-
tion of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on AxialU1ACerts.lean passes with 0 warnings, 0 sorry, and 0
axioms across all 4 theorems (#print axioms reports does not depend on any axioms
for every theorem). Formalization boundary: Lean mechanically verifies all 24 exported
discrete inequalities via rfl, whereas the analytic spectral, Weyl-integral, and Bakry–Émery
proofs reside in Sections 2–4.
(4) Physical scope boundaries: Theorem 2.1(1) holds for arbitrary gauge fields at all β ≥0,
while Theorem 2.1(2)–(3) applies to static non-Abelian spatial fields in uniform center
sectors and Theorem 3.1 treats the 1D temporal-ring reduction. Theorem 4.1(2) requires
the strong-coupling heavy-quark condition κQCD > 0; resolving whether U(1)A is effectively
restored in the chiral limit of fully fluctuating 4D continuum QCD near Tc [1, 4] remains
open.
References
[1] Sinya Aoki, Hidenori Fukaya, and Yusuke Taniguchi. Chiral symmetry restoration, eigenvalue density of Dirac
operator, and axial U(1) anomaly at finite temperature. Physical Review D, 86:114512, 2012.
[2] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, 1123:177–206,
1985.
[3] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion Operators.
Springer, 2014.
[4] A. Bazavov et al. Chiral transition and U(1)A symmetry restoration from lattice QCD using domain wall fermions.
Physical Review D, 86:094503, 2012.


8
LLUÍS ERIKSSON
[5] John B. Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[6] Edward Shuryak. Which chiral symmetry is restored in hot QCD? Comments on Nuclear and Particle Physics,
21(4):235–248, 1994.
[7] Gerard ’t Hooft. Symmetry breaking through Bell–Jackiw anomalies. Physical Review Letters, 37(1):8–11, 1976.
[8] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/
