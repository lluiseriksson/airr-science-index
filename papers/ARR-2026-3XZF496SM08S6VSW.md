# Exact Non-Perturbative Bounds for the Axial U(1)_A Anomaly Susceptibility in Lattice QCD: Matsubara Chiral Restoration, 81x SU(3) Center-Sector Suppression, Exact 1D Rational Slopes, and O(m^{-12}) 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/](https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/ARR-2026-3XZF496SM08S6VSW-v1.pdf](https://airr.science/papers/ARR-2026-3XZF496SM08S6VSW/ARR-2026-3XZF496SM08S6VSW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3XZF496SM08S6VSW` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** axial U(1)_A anomaly, chiral symmetry restoration, finite-temperature lattice QCD, Matsubara frequency, Z_3 center symmetry, Weyl character integration, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.77/10 (4★, n=3 models)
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

AIRR.SCIENCE · ARR-2026-3XZF496SM08S6VSW v1 [Mathematical physics] 13 Dec 2026

EXACT NON-PERTURBATIVE BOUNDS FOR THE AXIAL U (1)A ANOMALY
SUSCEPTIBILITY IN LATTICE QCD: MATSUBARA CHIRAL
RESTORATION, 81× SU(3) CENTER-SECTOR SUPPRESSION, EXACT 1D
RATIONAL SLOPES, AND O(m−12 ) 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems for the staggered
(
)
2
axial U (1)A anomaly susceptibility χU (1)A (U ; m) := χπ (U ; m)−χδ (U ; m) = 2m
Tr (m2 I−Dhop (U )2 )−2
NV
in finite-temperature SU(N ) lattice QCD (N ≥ 2) on D-dimensional even periodic-spatial / antiperiodic-temporal tori (T = 1/Nτ ). First, at every gauge coupling β ≥ 0, we establish the univer2
sal spectral sandwich (m22m
≤ χU (1)A (U ; m) ≤ m22 and a near-zero-mode lower bound quan+D 2 )2
tifying topological anomaly enhancement. Conversely, for arbitrary static non-Abelian spatial
gauge backgrounds Usp paired with any uniform ZN center-sector Polyakov loop W = e2πiq/N IN ,
temporal Matsubara gap protection proves exact quadratic U (1)A restoration χU (1)A (U ; m) ≤
2m2
→ 0 as m → 0+ , separating SU(3) trivial-center (q = 0) from Z3 -center (q = ±1)
(m2 +ω 2 (q;N ))2
min

τ

ceilings by a factor approaching 34 = 81 as m → 0+ and Nτ → ∞. Second, in 1D finite-temperature
staggered lattice QCD on any even temporal ring TNτ , exact Weyl-integral Laurent extraction yields
closed-form rational formulas for ⟨χU (1)A ⟩1D in SU(3) (Nf = 2) and SU(2) (Nf = 1, 2), proving
(Nτ = 2) and 960
(Nτ = 4) for
exact quadratic O(m2 ) restoration with rational chiral slopes 472
69
23
SU(3), Nf = 2. Third, in 4D dynamical Bakry–Émery lattice QCD (κQCD > 0, Ns , Nτ ≥ 4 even),
subtracting the spectral midpoint of M 3 via Tr(Dhop dDhop [η]) ≡ 0 yields an O(m−12 ) variance and
4
+48m2 +256)2
mid
Herbst concentration ceiling BA
(m) = 4096(3m
sharpening the unconstrained (λ ∈ R)
m8 (m2 +16)6
3125
by
>
262.6×
at
m = 12 and > 1240× at m = 16 (and
un-subtracted O(m−6 ) spectral ceiling 1458m
6
beating the lattice-clamped |λ| ≤ 4 un-subtracted ceiling by > 231.5× and > 804.3×, respectively).
All 24 benchmark rows are certified in exact rational and true 140-digit purely algebraic interval
arithmetic, 4/4 independent numerical tests, and standalone zero-axiom Lean 4.36.0.

1. Introduction and Main Contributions
Effective restoration of the anomalous axial U (1)A symmetry [7] near the thermal crossover of
two-flavor QCD directly governs the universality class and order of the chiral transition [6, 1, 4].
On the lattice, U (1)A breaking is probed by the difference of connected pseudoscalar (π) and scalar
(δ) susceptibilities, χU (1)A := χπ − χδ , which receives an O(m−2 ) enhancement from Dirac zero
modes yet vanishes as O(m2 ) whenever the Dirac spectrum has an infrared gap [1].
We establish three cluster-expansion-free non-perturbative theorems for staggered quarks [8, 5]:
• Theorem 2.1 (Spectral sandwiches, zero-mode floor, and 81× SU(3) suppression):
2
≤ χU (1)A (U ; m) ≤ m22 , with an explicit
For every D-dimensional gauge field U , (m22m
+D 2 )2
near-zero-mode floor. For arbitrary static spatial links Usp with Polyakov-gauge ZN center
2
links (W = e2πiq/N IN ), Matsubara gap protection forces χU (1)A (U ; m) ≤ (m2 +ω22m(q;N ))2 =
min

τ

O(m2 ), suppressing q = 0 relative to q = ±1 ceilings in SU(3) by a factor approaching
34 = 81.
• Theorem 3.1 (Exact rational 1D U (1)A susceptibilities and chiral slopes): On any
even temporal ring TNτ (Nτ = 2K ≥ 2), Weyl-integral Laurent extraction yields closed-form
Date: December 1, 2026.
1


2

LLUÍS ERIKSSON

rational formulas for hχU (1)A i1D in SU(3) (Nf = 2) and SU(2) (Nf = 1, 2), proving exact
960
O(m2 ) restoration with rational slopes 472
69 (Nτ = 2) and 23 (Nτ = 4) in SU(3), Nf = 2.
−12
• Theorem 4.1 (O(m ) midpoint-cancellation 4D Bakry–Émery concentration):
In 4D dynamical lattice QCD (κQCD > 0, Ns , Nτ ≥ 4 even) [2, 3], subtracting the spectral
midpoint of M 3 via Tr(Dhop dDhop [η]) ≡ 0 upgrades the gradient ceiling from the unconspec
3125
−12 ),
mid
strained (λ ∈ R) un-subtracted O(m−6 ) bound BA
(m) = 1458m
6 to BA (m) = O(m
sharpening variance and Herbst concentration bounds by > 262.6× at m = 12 and > 1240×
at m = 16.
2. Staggered U (1)A Identity, Spectral Sandwiches, and Matsubara Restoration
D−1 N , |E| = DV ) carry gauge links
Let Λ := TD−1
τ
Ns × TNτ (D ≥ 2, Ns , Nτ ≥ 2 even, V := Ns
Uµ (x) ∈ SU(N ) (N ≥ 2). The staggered Dirac operator is Dst (U ; m) := mI + Dhop (U ), where the
anti-Hermitian hopping operator acts by
D


1X
Dhop (U )ψ (x) :=
ηµ (x) σµ (x) Uµ (x)ψ(x + µ̂)
2
µ=1

†


− σµ (x − µ̂) Uµ (x − µ̂) ψ(x − µ̂) ,

(1)

∑

with staggered phases ηµ (x) := (−1) ν<µ xν , periodic spatial BC (σµ ≡ 1 for µ < D), and anti†
periodic temporal BC σD (x) := (−1)δxD ,Nτ −1 . Write G := Dst (U ; m)−1 and M := (Dst
Dst )−1 =
2 )−1 for m > 0. Since H := −iD
NV
(m2 I − Dhop
hop is Hermitian with real eigenvalues {λk }k=1
obeying |λk | ≤ kDhop kop ≤ D, the staggered chiral condensate, pseudoscalar (π) susceptibility, and
connected scalar (δ) susceptibility are
Σ(U ; m) =

1
m
Tr(G) =
Tr(M ),
NV
NV

χπ (U ; m) :=

1
Σ(U ; m)
Tr(G† G) =
,
NV
m

1
∂Σ(U ; m)
1 X λ2k − m2
χδ (U ; m) := −
Tr(G2 ) =
=
.
NV
∂m
NV
(m2 + λ2k )2
NV

k=1

Taking the difference defines the axial U (1)A susceptibility observable:

1 X
2m2
2m2
=
Tr M (U ; m)2 > 0.
2
2
2
NV
NV
(m + λk )
NV

χU (1)A (U ; m) := χπ (U ; m) − χδ (U ; m) =

(2)

k=1

For q ∈ {0, . . . , N − 1} (writing q = −1 for q ≡ N − 1 (mod N )), define the Matsubara gap
ωmin (q; Nτ ) := min

0≤k<Nτ

sin

π(2k + 1) + 2πq/N
.
Nτ

Theorem 2.1 (All-coupling U (1)A spectral bounds, zero-mode floor, and 81× Matsubara suppression). Let D ≥ 2, N ≥ 2, Ns , Nτ ≥ 2 even, and m > 0.
(1) (Universal all-coupling spectral sandwich and near-zero-mode floor.) For every gauge configuration U ∈ SU(N )|E| ,
2m2
2
≤ χU (1)A (U ; m) ≤ 2 .
2
2
2
(m + D )
m
Moreover, if Dhop (U ) has n0 (U ; ϵ) eigenvalues with |λk | ≤ ϵ, then
 2 n (U ; 0)

n0 (U ; ϵ)
2m2
0
=
for
exact
zero
modes
ϵ
=
0
.
χU (1)A (U ; m) ≥
(m2 + ϵ2 )2 N V
m2 N V

(3)

(4)


AXIAL U (1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD

3

(2) (Static non-Abelian quadratic Matsubara U (1)A restoration.) Let U = (Usp , W ) be any
static SU(N ) background with arbitrary xD -independent spatial links Uµ (x) = Uµ (xsp ) in
SU(N ) (µ < D) and Polyakov-gauge ZN center temporal links UD (xsp , xD ) = IN for xD <
Nτ − 1, UD (xsp , Nτ − 1) = W := e2πiq/N IN (equivalent via g(x) = e−2πiqxD /(N Nτ ) IN to
ŨD ≡ e2πiq/(N Nτ ) IN ). Then every eigenvalue of H = −iDhop (U ) obeys |λk | ≥ ωmin (q; Nτ ),
and consequently
2m2
2m2
m→0+
≤
χ
(U
;
m)
≤
2 −−−−→ 0.
U (1)A
2
2
2
(m + D )
m2 + ωmin (q; Nτ )2

(5)

(3) (81× SU(3) center-sector ceiling suppression.) For N = 3 and even Nτ ≥ 2, writing
2m2
with ωmin (0; Nτ ) = sin(π/Nτ ) and ωmin (±1; Nτ ) =
CMat (q; Nτ , m) := (m2 +ωmin
(q;Nτ )2 )2
sin(π/(3Nτ )),

4
sin(π/Nτ )
CMat (±1; Nτ , m)
N →∞
lim
=
−−τ−−→ 34 = 81.
(6)
sin(π/(3Nτ ))
m→0+ CMat (0; Nτ , m)
Proof. (1) Each hopping direction in (1) has operator norm ≤ 1, so kHkop = kDhop kop ≤ D and
2
every λ2k ∈ [0, D 2 ]. Since u 7→ (m2m
2 +u)2 is strictly decreasing on [0, ∞), (2) yields (3); retaining only
the n0 (U ; ϵ) modes with λ2k ≤ ϵ2 yields (4).
(2) Applying the U(1) gauge transformation g(x) = e−2πiqxD /(N Nτ ) IN replaces the temporal links
by color-scalar ŨD ≡ e2πiq/(N Nτ ) IN without changing the spectrum of Dhop . Because Usp is xD block-diagonalize Dhop into blocks Dsp + iωk ϵsp
independent, temporal Fourier modes pk = π(2k+1)
Nτ
2πq
with ωk := sin(pk + N Nτ ) and spatial site parity ϵsp := ηD . Since ϵsp Dsp + Dsp ϵsp = 0, the squared
operator decouples identically as
2
−(Dsp + iωk ϵsp )2 = −Dsp
+ ωk2 I  ωmin (q; Nτ )2 I,

implying λ2j ≥ ωmin (q; Nτ )2 for every eigenvalue λj of H. Substituting this spectral gap into (2)
gives (5).
4
(3) Letting m → 0+ cancels 2m2 in CMat (±1)/CMat (0), leaving ωmin (0; Nτ )/ωmin (±1; Nτ ) ,
which approaches 34 = 81 as Nτ → ∞.
□
3. Exact Rational 1D U (1)A Susceptibilities and Chiral Slopes
On an even 1D temporal ring TNτ (Nτ = 2K ≥ 2) with Polyakov loop P = U0 · · · UNτ −1 ∈
SU(N ) (eigenangles {θa }N
a=1 ) and Nf degenerate staggered flavors (SW ≡ 0), det(mI + D1D (U )) =
QN
N
(1−N
)
τ
2
exact positive-integer polynomials c := cosh(Nτ arcsinh m) > 1
a=1 (c + cos θa ) with
√
P
and α := sinh(Nτ arcsinh m)/ 1 + m2 > 0, giving Σ1D = α fW (P ; c) where fW := N1 N
a=1 (c +
1 PN
−2
−1
cos θa ) . Define g2 (P ; c) := −∂c fW (P ; c) = N a=1 (c + cos θa ) .
Theorem 3.1 (Exact rational 1D SU(3) and SU(2) U (1)A susceptibilities and quadratic chiral
slopes). Let Nτ = 2K ≥ 2 even and m > 0.
(1) (Exact 1D U (1)A reduction.) For every U ∈ SU(N )Nτ ,


α
Nτ c − mα
1D
χU (1)A (U ; m, Nτ ) =
fW (P ; c) + Nτ α2 g2 (P ; c).
−
m
1 + m2

(7)

2
2
In particular, for Nτ = 2 (c = 1 + 2m2 , α = 2m), χ1D
U (1)A (U ; m, 2) = 8m g2 (P ; 1 + 2m ).


4

LLUÍS ERIKSSON

(2) (Exact rational Weyl integrals.) Setting Q3,2 (c) := 16c6 − 8c4 + 16c3 + 3c2 − 6c + 2,
Q2,2 (c) := 8c4 + 12c2 + 1, and Q2,1 (c) := 4c2 + 1:
hfW i3,2 =

48c5 − 16c3 + 24c2 + 3c − 3
,
3Q3,2 (c)

2c(4c2 + 3)
,
Q2,2 (c)
4c
hfW i2,1 =
,
Q2,1 (c)
hfW i2,2 =

hg2 i3,2 =

48c4 + 16c2 − 16c + 11
,
3Q3,2 (c)

2(4c2 + 1)
,
Q2,2 (c)
4
hg2 i2,1 =
.
Q2,1 (c)
hg2 i2,2 =

(8)
(9)
(10)

(3) (Exact quadratic chiral-limit restoration slopes.) For (N, Nf ) ∈ {(3, 2), (2, 2), (2, 1)} and
every even Nτ ≥ 2, hχ1D
U (1)A iN,Nf is an exact rational number for every m ∈ Q>0 and obeys
lim

m→0+

hχ1D
U (1)A (m, Nτ )iN,Nf
m2

= Nτ3 hg2 iN,Nf c=1 −

Nτ (Nτ2 − 4)
hfW iN,Nf c=1 > 0,
3

(11)

960
80
yielding exact rational slopes 472
69 (Nτ = 2) and 23 (Nτ = 4) for SU(3), Nf = 2; 21 (Nτ = 2)
416
32
and 21 (Nτ = 4) for SU(2), Nf = 2; and 5 (Nτ = 2) for SU(2), Nf = 1.

Proof. (1) Differentiating Σ1D = α(m, Nτ ) fW (P ; c(m, Nτ )) using ∂m c = Nτ α, ∂c fW = −g2 , and
Σ1D
α
2
τ c−mα
∂m α = N1+m
gives χ1D
2
U (1)A = m − ∂m Σ1D = ( m − ∂m α)fW + Nτ α g2 , proving (7).
Q
(2) For SU(3), Nf = 2, multiplying fW and g2 by the determinant weight D12 = 3a=1 (c +
cos
θa )2 cancels all denominators, leaving symmetric Laurent polynomials fW D12 and g2 D12 =
1P
2
2
0 0
a<b (c + cos θa ) (c + cos θb ) . Extracting the constant term [z1 z2 ] against the Weyl factor
3
1
1
−1 2
0
2
−2
6 |∆(z1 , z2 , (z1 z2 ) )| yields Z3,2 (c) = Q3,2 (c)/16 and (8); similarly, [z ] of 2 (2 − z − z )(c +
2N
−p
f
cos θ)
for p ∈ {0, 1, 2} (giving Z, ZhfW i, and Zhg2 i) yields (9)–(10).
2
2
α
(3) As m → 0+ , c = 1 + N2τ m2 + O(m4 ) and α = Nτ m + Nτ (N6τ −4) m3 + O(m5 ), so m
− ∂m α =

− Nτ (N3τ −4) m2 +O(m4 ) and Nτ α2 = Nτ3 m2 +O(m4 ). Since Q3,2 (1) = 23, Q2,2 (1) = 21, and Q2,1 (1) =
5 are strictly positive, dividing (7) by m2 and letting m → 0+ yields (11), which is strictly positive
for every even Nτ ≥ 2 because 1 + cos θa ≤ 2 implies g2 (P ; 1) ≥ 12 fW (P ; 1) > 13 fW (P ; 1) pointwise
2

56 59
, 69 ) for SU(3), Nf = 2,
(hence Nτ3 hg2 i|c=1 > Nτ (N3τ −4) hfW i|c=1 ). Evaluating (hfW i, hg2 i)|c=1 = ( 69
14 10
4 4
( 21 , 21 ) for SU(2), Nf = 2, and ( 5 , 5 ) for SU(2), Nf = 1 yields the stated rational slopes.
□
2

4. O(m−12 ) Midpoint-Cancellation 4D Bakry–Émery Concentration
Let Λ := T3Ns × TNτ (Ns , Nτ ≥ 4 even, V := Ns3 Nτ , |E| = 4V ) carry SU(N ) gauge links equipped
with the Hilbert–Schmidt metric hX, Y iHS := Tr(X † Y ) on su(N ) (RicHS = N2 I), unorientedβ P
2
plaquette Wilson action SW (U ) := N
P Re Tr(I − UP ) (γ := β/N ≥ 0), and Nf ≥ 1 staggered
flavors (SF := −Nf ln det(mI + Dhop (U ))). Define the curvature floor, the unconstrained (λ ∈ R)
un-subtracted O(m−6 ) spectral gradient ceiling, and the O(m−12 ) midpoint-cancellation gradient
ceiling:


1
3125
m+1
spec
κQCD (N, Nf , m, γ) := N
,
BA
(m) :=
,
− 24γ − Nf
2
2m2
1458 m6
2

4096 3m4 + 48m2 + 256
spec
mid
∗
mid
BA (m) :=
,
BA
(m) := min BA
(m), BA
(m) . (12)
8
2
6
m (m + 16)
Theorem 4.1 (O(m−12 ) 4D Bakry–Émery concentration for χU (1)A (U ; m)). Let D = 4, N ≥ 2,
Nf ≥ 1, Ns , Nτ ≥ 4 even, β ≥ 0, and m > 0.


AXIAL U (1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD

5

(1) (O(m−12 ) midpoint-cancellation gradient ceiling.) For every U ∈ SU(N )|E| ,


B ∗ (m)
1
2
∇HS χU (1)A (U ; m) HS ≤ A
=O
.
NV
m12 N V

(13)

(2) (Bakry–Émery variance and Herbst concentration.) Whenever κQCD (N, Nf , m, γ) > 0,

N V VarQCD χU (1)A (U ; m) ≤

∗ (m)
BA
,
κQCD (N, Nf , m, γ)


κQCD
2
µQCD χU (1)A (U ; m) − hχU (1)A iQCD ≥ δ ≤ 2 exp − ∗
NV δ
2BA (m)

(∀ δ > 0).

(14)

Proof. (1) Differentiating (2) along η ∈ su(N )|E| using dM = M (Dhop dDhop + dDhop Dhop )M and
cyclicity of the trace yields
dχU (1)A [η] =


8m2
Re Tr M 3 Dhop dDhop [η] .
NV

Because Ns , Nτ ≥ 4, forward and backward hops are disjoint on every axis, ensuring kdDhop [η]k2HS =
1
2
2
2 kηkHS and the gauge-invariant 2-step trace identity Tr(Dhop (U ) ) ≡ −2N V . Differentiating
1 1
2 ) ≡ −2N V gives Tr(D
Tr(Dhop
hop dDhop [η]) ≡ 0, so subtracting the spectral midpoint c3 := 2 m6 +

1
of M 3 (since spec(M 3 ) ⊆ [(m2 + 16)−3 , m−6 ]) leaves dχU (1)A [η] invariant:
(m2 +16)3
dχU (1)A [η] =


8m2
Re Tr (M 3 − c3 I)Dhop dDhop [η] .
NV

+48m +256)
+16) −m
= 8(3m
, kDhop k2HS = 2N V , and Cauchy–Schwarz
Using kM 3 − c3 Ikop ≤ (m
2m6 (m2 +16)3
m6 (m2 +16)3
2

3

6

4

2

with kdDhop [η]k2HS = 21 kηk2HS yields
2

∇HS χU (1)A HS ≤

mid (m)
BA
32m4
64(3m4 + 48m2 + 256)2
.
·
2N
V
·
=
(N V )2
m12 (m2 + 16)6
NV

√
√
25 5
Without midpoint subtraction, supλ∈R |λ|(m2 + λ2 )−3 = 216m
5) yields
5 (attained at |λ| = m/
4

B spec (m)

3125
32m
3125
A
kM 3 Dhop k2HS ≤ 46656m
10 N V , so the unconstrained un-subtracted bound is N V · 46656m10 =
NV
√
4
−8 ), which
(for m > 4 5, clamping |λ| ≤ 4 without midpoint subtraction gives (m512m
2 +16)6 = O(m
mid (m) = O(m−12 ) still beats by > 231.5× at m = 12 and > 804.3× at m = 16), proving (13).
BA
β
(2) In D = 4, each unoriented plaquette has 4-edge Hessian bound 4 N
and each link lies in 6
1
2
plaquettes, giving | HessHS SW (η, η)| ≤ 24γN kηkHS . For SF = − ln det Dst ,


HessHS SF1 (η, η) = Tr G dDhop [η] G dDhop [η] − Tr G d2 Dhop [η, η] ;

bipartite staggered parity makes mM d2 Dhop traceless so only −Dhop M (with kDhop M kop ≤
1
1
−1 and kdD
2
2
2
2
hop [η]kHS = 2 kηkHS yield
2m ) pairs with kd Dhop k1 ≤ kηkHS , while kGkop ≤ m
N
m+1
2
| HessHS SF (η, η)| ≤ Nf 2m2 kηkHS . Combining with RicHS = 2 I gives RicHS + HessHS (SW +
SF )  κQCD I, and applying the Bakry–Émery Poincaré and Herbst inequalities [2, 3] to (13)
yields (14).
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are certified in exact rational arithmetic (Python
Fraction) and true 140-digit purely algebraic interval arithmetic (mpmath.iv at 140 decimal digits,
using Machin’s formula for π and Taylor series with rigorous Lagrange remainders for sin—zero
black-box special functions, zero quadrature, exact integer outward rounding).


6

LLUÍS ERIKSSON

Table 1. Certified exact rational 1D axial U (1)A susceptibility hχ1D
U (1)A i, normalized
1D
2
2
ratio hχU (1)A i/m , and exact chiral-limit quadratic slope limm→0+ hχ1D
U (1)A i/m (Theorem 3.1).
Row (N, Nf , Nτ , m)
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

(3, 2, 2, 1/10)
(3, 2, 2, 1/4)
(3, 2, 2, 1/2)
(3, 2, 2, 1)
(3, 2, 4, 1/10)
(3, 2, 4, 1/4)
(3, 2, 4, 1/2)
(2, 2, 2, 1/4)
(2, 2, 4, 1/4)
(2, 1, 2, 1/4)

hχ1D
U (1)A i

c
51/50
9/8
3/2
3
1351/1250
49/32
7/2
9/8
49/32
9/8

2
hχ1D
U (1)A i/m

Chiral slope

[0.066597, 0.066598] [6.659717, 6.659718]
[6.840579, 6.840580]
[0.362429, 0.362430] [5.798868, 5.798869]
[6.840579, 6.840580]
[0.907075, 0.907076] [3.628303, 3.628304]
[6.840579, 6.840580]
[0.929691, 0.929692] [0.929691, 0.929692]
[6.840579, 6.840580]
[0.386983, 0.386984] [38.698323, 38.698324] [41.739130, 41.739131]
[1.598676, 1.598677] [25.578830, 25.578831] [41.739130, 41.739131]
[1.907166, 1.907167] [7.628665, 7.628666] [41.739130, 41.739131]
[0.209037, 0.209038] [3.344602, 3.344603]
[3.809523, 3.809524]
[0.918726, 0.918727] [14.699618, 14.699619] [19.809523, 19.809524]
[0.329896, 0.329897] [5.278350, 5.278351]
[6.400000, 6.400000]

Table 2. Certified 140-digit static non-Abelian SU(3) Matsubara U (1)A restoration
2m2
ceilings CMat (q; Nτ , m) = (m2 +ω
2 )2 comparing trivial center (q = 0) vs. Z3 center
min

(q = ±1) (Theorem 2.1(2)–(3); ratio approaches 34 = 81; Row 6’s 1.280001 reflects
outward interval rounding on Taylor sin(π/6) around exact 32/25 = 1.28).
Row

(Nτ , m)

CMat (q = 0) ≤

CMat (Z3 ) ≤

Ratio Z3 /(q = 0)

1
2
3
4
5
6

(4, 1/10)
(6, 1/10)
(8, 1/20)
(12, 1/50)
(4, 1/4)
(6, 1/4)

0.076894
0.295858
0.225377
0.176171
0.395062
1.280001

3.374364
12.404495
13.099370
12.512123
7.455138
14.560778

[43.883594, 43.883595]
[41.927192, 41.927193]
[58.122144, 58.122145]
[71.022687, 71.022688]
[18.870817, 18.870818]
[11.375607, 11.375608]

Table 3. Certified 4D dynamical Bakry–Émery O(m−12 ) variance ceilings
spec
∗
∗ (m)/κ
N V VarQCD (χU (1)A ) ≤ BA
QCD and sharpening gain BA (m)/BA (m) over
3125
the unconstrained (λ ∈ R) un-subtracted O(m−6 ) spectral bound 1458m
6 (Theorem 4.1).
Row
1
2
3
4
5
6
7
8

(N, Nf , m, γ)
(3, 2, 6, 1/200)
(3, 2, 8, 1/200)
(3, 2, 10, 1/200)
(3, 2, 12, 1/200)
(3, 2, 16, 1/200)
(3, 2, 12, 1/100)
(3, 3, 10, 1/100)
(2, 2, 12, 1/100)

κQCD ≥
0.945555
0.999375
1.030000
1.049722
1.073593
0.689722
0.615000
0.429722

N V VarQCD (χU (1)A ) ≤
−6

4.498 × 10
2.273 × 10−7
2.006 × 10−8
2.604 × 10−9
9.596 × 10−11
3.963 × 10−9
3.360 × 10−8
6.360 × 10−9

Gain ≥
1.080 × 101 ×
3.600 × 101 ×
1.037 × 102 ×
2.626 × 102 ×
1.240 × 103 ×
2.626 × 102 ×
1.037 × 102 ×
2.626 × 102 ×

6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit purely algebraic certification: All verification scripts,
data, and Lean certificates are archived at AIRR record ARR-2026-3XZF496SM08S6VSW.
Running certify_u1a.py regenerates certs_u1a.json (all 24 rows of Tables 1–3) using


AXIAL U (1)A ANOMALY SUSCEPTIBILITY BOUNDS IN LATTICE QCD

hχ1D
U (1)A i

CMat (Z3 )/CMat (0)
SU(3), Nτ = 4
SU(3), Nτ = 2
SU(2), Nτ = 2

2.0

80

1.5

60

1.0

40

0.5

20

m

0.0
0.0

7

0.2

0.4

0.6

0.8

m → 0+ (→ 81)
m = 0.10
m = 0.25

0

1.0

2

(a) Exact 1D U (1)A (Nf = 2)

4

6

8

10

12

Nτ

(b) SU(3) center suppression

Figure 1. Axial U (1)A restoration diagnostics from Theorems 2.1 and 3.1. (a)
Exact rational 1D hχ1D
U (1)A i (Nf = 2) vs. quark mass m ∈ [0, 1], showing quadratic
960
2
O(m ) restoration as m → 0+ with exact rational slopes 472
69 and 23 (SU(3)).
(b) Static non-Abelian SU(3) Matsubara ceiling ratio CMat (Z3 )/CMat (0) vs. Nτ ,
climbing monotonically toward 34 = 81 in the chiral limit.
exact rational arithmetic and 140-digit mpmath.iv Machin π and Taylor sin (zero black-box
special functions, zero quadrature, exact integer outward rounding).
(2) Independent 4/4 numerical, Monte Carlo, and 3D non-Abelian verification: Running pytest -q on test_u1a.py passes all 4/4 tests: (i) direct 1D matrix traces matching (7) to < 10−12 plus 40,000-sample SU(3) Haar Monte Carlo matching (8); (ii) random
static 3D 43 SU(3) non-Abelian verification of (5) for both q = 0 and Z3 center; (iii) random
3D 43 SU(2) central finite-difference link gradients matching analytic gradients to < 10−9
and obeying the midpoint-cancellation ceiling; and (iv) independent 100-digit recomputation of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on AxialU1ACerts.lean passes with 0 warnings, 0 sorry, and 0
axioms across all 4 theorems (#print axioms reports does not depend on any axioms
for every theorem). Formalization boundary: Lean mechanically verifies all 24 exported
discrete inequalities via rfl, whereas the analytic spectral, Weyl-integral, and Bakry–Émery
proofs reside in Sections 2–4.
(4) Physical scope boundaries: Theorem 2.1(1) holds for arbitrary gauge fields at all β ≥ 0,
while Theorem 2.1(2)–(3) applies to static non-Abelian spatial fields in uniform center
sectors and Theorem 3.1 treats the 1D temporal-ring reduction. Theorem 4.1(2) requires
the strong-coupling heavy-quark condition κQCD > 0; resolving whether U (1)A is effectively
restored in the chiral limit of fully fluctuating 4D continuum QCD near Tc [1, 4] remains
open.
References
[1] Sinya Aoki, Hidenori Fukaya, and Yusuke Taniguchi. Chiral symmetry restoration, eigenvalue density of Dirac
operator, and axial U (1) anomaly at finite temperature. Physical Review D, 86:114512, 2012.
[2] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, 1123:177–206,
1985.
[3] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion Operators.
Springer, 2014.
[4] A. Bazavov et al. Chiral transition and U (1)A symmetry restoration from lattice QCD using domain wall fermions.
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
