# Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energies and Casimir Scaling Ratios in Finite-Temperature SU(N) Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/](https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/ARR-2026-03B35EGDTT87XSWV-v1.pdf](https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/ARR-2026-03B35EGDTT87XSWV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-03B35EGDTT87XSWV` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, quark-antiquark free energy, Casimir scaling, reflection positivity, Riccati ODE, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.07/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731268](https://doi.org/10.5281/zenodo.24731268) · **ARK:** [ark:/77985/a1arr202603b35egdtt87xswv.v1](https://n2t.net/ark:/77985/a1arr202603b35egdtt87xswv.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energies and Casimir Scaling Ratios in Finite-Temperature SU(N) Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-03B35EGDTT87XSWV (v1). https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/ https://doi.org/10.5281/zenodo.24731268

```bibtex
@article{arr_2026_03b35egdtt87xswv,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energies and Casimir Scaling Ratios in Finite-Temperature SU(N) Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-03B35EGDTT87XSWV (v1)},
  url     = {https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/},
  doi     = {10.5281/zenodo.24731268},
}
```

## Abstract

We establish three exact non-perturbative theorems governing static quark-antiquark free energies F_R(r, T) and higher-representation Casimir scaling ratios rho_R = sigma_R / sigma_F in finite-temperature SU(N) lattice Yang-Mills theory (N >= 2). First, via Osterwalder-Seiler reflection positivity of the Wilson transfer matrix, we prove universal monotonicity and concavity of the static quark-antiquark free energy F_R(r, T) and exact all-N high-temperature perturbative Casimir scaling ratios C_2(R)/C_2(F) across fundamental, adjoint, symmetric, and antisymmetric representations. Second, in exact 2D SU(2) Wilson Yang-Mills theory, a six-line Riccati-ODE proof of concavity of s -> w_{sqrt(s)}(x) combined with Watson's positive-series Bessel difference proves the global Casimir-deficit sandwich 2j < rho_j^{2D}(beta) < d_C(j) = 4j(j+1)/3 and strict monotone spin suppression for all beta > 0. Third, on finite 4D pure Wilson SU(N) tori, Milnor Ricci curvature and explicit plaquette-Hessian decomposition yield Bakry-Emery variance and Herbst sub-Gaussian concentration bounds for representation-R Polyakov-loop correlators. All 24 rows across Tables 1-3 are certified in zero-float exact rational and 140-digit arithmetic, 4/4 pytest suites, and four standalone zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-03B35EGDTT87XSWV v1 [Mathematical physics] 13 Dec 2026

EXACT NON-PERTURBATIVE BOUNDS FOR STATIC QUARK–ANTIQUARK
FREE ENERGIES AND CASIMIR SCALING RATIOS IN
FINITE-TEMPERATURE SU(N ) LATTICE YANG–MILLS THEORY
LLUIS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems governing static
quark–antiquark (QQ̄) free energies FR (r, T ) and representation Casimir scaling ratios in finitetemperature SU(N ) lattice Yang–Mills theory (N ≥ 2). First, on any finite periodic hypercubic lattice L3s × Nτ (Ls even) at every Wilson coupling β > 0 and for every irreducible representation R, Osterwalder–Seiler reflection positivity proves exact log-convexity of the Polyakovloop correlator CR (r) on 0 ≤ r ≤ Ls , hence concavity of FR (r, T ) := − N1τ ln CR (r) and monotonicity on 0 ≤ r ≤ Ls /2, complemented by the exact all-SU(N ) quadratic Casimir ordering
1 = dC (F ) ≤ dC (Λ2 ) < 2 < dC (A) < dC (S2 ) (N ≥ 3) with exact symmetric–adjoint gap
−2)
dC (S2 ) − dC (A) = 2(N
(realized identically in 2D Migdal–Witten heat-kernel Yang–Mills theN 2 −1
ory). Second, in exact 2D SU(2) Wilson-plaquette Yang–Mills theory on a cylinder, combining
Watson’s positive-coeﬀicient Turán identity for Ik (β)2 − Ik−1 (β)Ik+1 (β) with a six-line Riccati′
√
ODE proof that s 7→ w√s (β) := βI√
s (β)/I s (β) is strictly concave on (0, ∞) proves the global
4j(j+1)
2D
2D
and strict monoCasimir-deficit sandwich 2j < ρ2D
j (β) := Fj (r, T )/F1/2 (r, T ) < dC (j) =
3
2D
2D
tone suppression ρj2 (β)/dC (j2 ) < ρj1 (β)/dC (j1 ) < 1 for every β > 0 and all spins 21 < j1 < j2 .
Third, in 4D pure Wilson SU(N ) Yang–Mills theory (κW := N ( 12 − 24γ) > 0), exact Casimir–
2 (R)
Dynkin gradient bounds k∇HS fR k2HS ≤ 2NNτ 2C−1
yield Bakry–Émery connected-correlator ceilings
2Nτ C2 (R)
conn
, Herbst sub-Gaussian tail exponents αR = 2V1R , and explicit positive
CR
(r) ≤ VR := (N
2 −1)κ
W
free-energy floors FR (r, T ) ≥ − N1τ ln VR for nonzero N -ality representations whenever VR < 1. All
24 rows in Tables 1–3 are certified in zero-float exact rational and 140-digit arithmetic, 4/4 pytest
suites, and four zero-axiom Lean 4.36.0 theorems.

1. Introduction
The static quark–antiquark free energy FR (r, T ) in an irreducible color representation R of
SU(N ), extracted from the two-point correlator of temporal Polyakov loops at spatial separation
r, is a fundamental probe of confinement, deconfinement, and color screening in finite-temperature
Yang–Mills theory [9, 5, 4]. At intermediate distances and in high-temperature perturbation theory, static potentials and free energies exhibit approximate Casimir scaling FR (r, T )/FF (r, T ) ≈
dC (R) := C2 (R)/C2 (F ) [2, 3], whereas strong-coupling Wilson expansions exhibit systematic
deficits below dC (R) and asymptotic N -ality screening governs r → ∞.
In this paper we prove three self-contained, cluster-expansion-free non-perturbative theorems
providing exact analytical inequalities and reference benchmarks across arbitrary coupling, exact
2D Yang–Mills theory [6], and 4D Bakry–Émery concentration [1]:
• Theorem 2.1: All-coupling Osterwalder–Seiler reflection-positive concavity and monotonicity of FR (r, T ) on any finite periodic lattice L3s × Nτ (Ls even), together with the exact
all-SU(N ) Casimir representation hierarchy and 2D heat-kernel scaling law (Table 1).
4j(j+1)
• Theorem 3.1: Global two-sided Casimir-deficit sandwich 2j < ρ2D
j (β) < dC (j) =
3
2D (β)/d (j ) < 1 for all β > 0
and strict spin-monotone suppression ρ2D
(β)/d
(j
)
<
ρ
2
1
C
C
j2
j1
in exact 2D SU(2) Wilson Yang–Mills theory, proved via Watson’s positive-series Turán
Date: December 1, 2026.
1


2

LLUIS ERIKSSON

identity and an elementary Riccati-ODE concavity theorem for wν (β) := βIν′ (β)/Iν (β)
(Table 2).
• Theorem 4.1: Exact 4D pure Wilson SU(N ) Bakry–Émery Casimir variance ceilings
2Nτ C2 (R)
, Herbst sub-Gaussian Polyakov-loop tail exponents αR = 2V1R , and explicit
VR = (N
2 −1)κ
W
positive QQ̄ free-energy floors FR (r, T ) ≥ − N1τ ln VR (Table 3).

2. All-Coupling Reflection-Positive Concavity and Exact SU(N ) Casimir Ordering
Consider pure SU(N ) (N ≥ 2) Wilson lattice Yang–Mills theory on a finite periodic hypercubic
P
lattice Λ = L3s × Nτ (Ls ≥ 2 even, Nτ ≥ 2) with action SW (U ) = γ p Re Tr(2IN − Up − Up† )
(γ := β/(2N ) > 0). For any irreducible representation R of SU(N ) of dimension dR and character
QNτ −1
χR , define the normalized Polyakov loop fR (⃗x) := d−1
x)) (P (⃗x) := t=0
U0 (⃗x, t) ∈ SU(N ),
R χR (P (⃗
|fR | ≤ 1), the trace-normalized Polyakov correlator and static QQ̄ free energy along ê1 ,


1
CR (r) := E fR (⃗0) fR (rê1 ) ,
FR (r, T ) := −
ln CR (r)
(0 ≤ r ≤ Ls ),
(1)
Nτ
and the unnormalized character correlator GR (r) := d2 CR (r) = E[χR (P (⃗0))χR (P (rê1 ))]. Let
R

C2 (R) denote the quadratic Casimir eigenvalue normalized by C2 (F ) = N2N−1 for the fundamental
representation F , and define the Casimir ratio dC (R) := C2 (R)/C2 (F ).
2

Theorem 2.1 (Reflection-positive concavity of FR (r, T ) and exact all-SU(N ) Casimir hierarchy).
(1) (All-coupling concavity and monotonicity.) For every N ≥ 2, every coupling β > 0, every
finite periodic lattice L3s × Nτ with Ls ≥ 2 even, and every irreducible representation R,
CR (r) > 0 on 0 ≤ r ≤ Ls and satisfies exact discrete log-convexity
CR (r)2 ≤ CR (r − 1) CR (r + 1)

(1 ≤ r ≤ Ls − 1).

(2)

Equivalently, FR (r, T ) ≥ 0 is discrete concave on 0 ≤ r ≤ Ls :
FR (r + 1, T ) − FR (r, T ) ≤ FR (r, T ) − FR (r − 1, T ),

(3)

symmetric (FR (r, T ) = FR (Ls − r, T )), and monotonically non-decreasing on 0 ≤ r ≤ Ls /2.
(2) (Exact all-SU(N ) Casimir hierarchy and 2D heat-kernel scaling.) For the fundamental (F ),
antisymmetric two-index (Λ2 ), adjoint (A), and symmetric two-index (S2 ) representations
of SU(N ) (N ≥ 2),
dC (Λ2 ) =

2(N − 2)
,
N −1

dC (A) =

2N 2
,
N2 − 1

dC (S2 ) =

2(N + 2)
,
N +1

(4)

−2)
. Consequently, for every N ≥ 3
with exact symmetric–adjoint gap dC (S2 )−dC (A) = 2(N
N 2 −1
the exact strict hierarchy
5
1 = dC (F ) ≤ dC (Λ2 ) < 2 < dC (A) < dC (S2 ) ≤
(5)
2
holds (with dC (Λ2 ) = 1 at N = 3 and dC (S2 ) = dC (A) = 38 at N = 2; Table 1). Moreover,
in exact 2D Migdal–Witten heat-kernel lattice Yang–Mills theory on a cylinder (wHK (Up ) =
2
2
P
− g2 C2 (R)Nτ r
− g2 C2 (R)
χR (Up )), the unnormalized character correlator GHK
R dR e
R (r) = e
2
(whose free energy FRHK (r, T ) := − N1τ ln GHK
R (r) omits the r-independent + Nτ ln dR norHK
HK
malization offset of (1)) obeys exact Casimir scaling FR (r, T )/FF (r, T ) ≡ dC (R) for
every g 2 > 0 and every r ≥ 1.

Proof. (1) Treating ê1 as the Euclidean transfer direction on the periodic lattice L3s × Nτ (Ls ≥ 2
even), integrating out the inter-slice ê1 -links inserts the orthogonal projector PG onto the gauge2
invariant Hilbert space Hphys = L2 (SU(N )3Ls Nτ )G [7]. The resulting transfer operator T = PG T0 PG


EXACT NON-PERTURBATIVE STATIC QQ̄ FREE-ENERGY AND CASIMIR SCALING BOUNDS

3

is self-adjoint, trace-class, and strictly positive on Hphys (λm > 0): the intra-slice plaquette weight
1/2
β
Wslice is strictly positive, and the inter-slice link kernel exp( N
Re Tr(U ′ U † )) admits a Peter–Weyl
P
character expansion R dR cR (β)χR (U ′ U † ) with strictly positive character coeﬀicients cR (β) > 0
β
(χF + χF̄ )) has positive Taylor coeﬀicients and every R
for every irrep R at β > 0 (since exp( 2N
⊗n
appears in (F ⊕ F̄ ) ), so T0 is strictly positive by Schur’s product theorem. Because T has a
real integral kernel, it admits a real orthonormal eigenbasis {|mi} of Hphys with λm > 0; since the
gauge-invariant Polyakov loop operator OR acts within a single ê1 -slice and commutes with PG , we
obtain

† r
X
TrHphys OR
T OR T Ls −r
|hm|OR |ni|2
r
Ls −r
CR (r) =
c
λ
=
≥ 0.
λ
,
c
:=
mn
mn
m n
TrHphys (T Ls )
TrHphys (T Ls )
m,n
Since {|mi} is real, cmn = cnm (even for complex representations R ∼
6 R̄), giving CR (r) = CR (Ls −
=
r) ∈ R. Since OR 6= 0 and λm > 0 for all m, at least one cmn > 0, so CR (r) > 0 for all 0 ≤ r ≤ Ls .
Applying Cauchy–Schwarz to the nonnegative double sum immediately gives
!2
q
Xq
r−1 Ls −r+1
r+1 Ls −r−1
2
CR (r) =
cmn λm λn
cmn λm λn
≤ CR (r − 1) CR (r + 1),
m,n

proving (2) and (3). Because CR (r) = CR (Ls − r) with Ls even, concavity forces FR (r, T ) to be
non-decreasing on 0 ≤ r ≤ Ls /2, and |fR | ≤ 1 gives CR (r) ≤ 1 =⇒ FR (r, T ) ≥ 0.
2
+1)
(2) From the standard SU(N ) quadratic Casimirs C2 (F ) = N2N−1 , C2 (Λ2 ) = (N −2)(N
, C2 (A) =
N
2(N −2)
(N +2)(N −1)
N , and C2 (S2 ) =
, dividing by C2 (F ) yields (4) and dC (S2 ) − dC (A) = N 2 −1 , provN
ing (5). On a 2D cylinder (Ls → ∞) with heat-kernel plaquette weight wHK , exact character
orthogonality
Z
SU(N )

χR (U V ) χR′ (V † W ) dV = δRR′ d−1
R χR (U W )

2

g
yields GHK
R (r) = exp(− 2 C2 (R)Nτ r), hence

FRHK (r, T ) := −

g2
1
ln GHK
C2 (R) r,
R (r) =
Nτ
2

FRHK (r, T )
≡ dC (R).
FFHK (r, T )
□

3. Exact 2D SU(2) Wilson Casimir-Deficit Sandwich via Riccati Concavity
In exact 2D SU(2) Wilson-plaquette Yang–Mills theory on a cylinder (Ls → ∞), the plaquette
P
weight eβ cos θ = j∈ 1 Z≥0 (2j +1)cj (β)χj (θ) (Tr U = 2 cos θ, χj (θ) = sin((2j+1)θ)
) has exact character
sin θ
2
coeﬀicients
Z

2 π β cos θ
2(2j + 1)
e
sin (2j + 1)θ sin θ dθ = I2j (β) − I2j+2 (β) =
I2j+1 (β), (6)
(2j + 1) cj (β) =
π 0
β
so cj (β) = β2 I2j+1 (β) and uj (β) := cj (β)/c0 (β) = I2j+1 (β)/I1 (β) ∈ (0, 1) for every β > 0 and
Rπ
j ≥ 12 (since Ik (β) − Ik+1 (β) = π1 0 eβ cos θ (cos kθ − cos(k + 1)θ) dθ and Ik+1 (β) < Ik (β) follows
Nτ r (matching
from I0 (β) > I1 (β) and the Turán ratio inequality below) [6]. Thus G2D
j (r) = uj (β)
2
the Ls → ∞ cylinder limit with G2D
j (0) = 1, removing the r-independent + Nτ ln dj normalization
offset of (1)), Fj2D (r, T ) := − N1τ ln G2D
j (r) = r (− ln uj (β)), and the exact 2D Wilson Casimir ratio
is

Fj2D (r, T )
ln I2j+1 (β)/I1 (β)
j(j + 1)
4j(j + 1)
2D
 ,
=
ρj (β) := 2D
dC (j) =
=
.
(7)
3/4
3
F1/2 (r, T )
ln I2 (β)/I1 (β)


4

LLUIS ERIKSSON

Theorem 3.1 (Global 2D SU(2) Wilson Casimir-deficit sandwich and spin monotonicity). For
every coupling β > 0 and every half-integer spin j ∈ 21 Z≥2 (2j ≥ 2):
(1) (Global two-sided Casimir-deficit sandwich.) The exact 2D Wilson ratio (7) obeys
2j < ρ2D
j (β) < dC (j) =

4j(j + 1)
,
3

(8)

interpolating between the strong-coupling Casimir deficit limβ→0+ ρ2D
j (β) = 2j and exact
2D
continuum Casimir recovery limβ→∞ ρj (β) = dC (j) (Table 2).
(2) (Strict spin-monotone suppression below Casimir scaling.) For every 12 < j1 < j2 and every
β > 0,
ρ2D
ρ2D
j2 (β)
j (β)
< 1
< 1.
(9)
dC (j2 )
dC (j1 )
Proof. Step 1 (Lower bound ρ2D
j (β) > 2j via positive-series Turán identity). By Watson’s exact
product identity [8, §5.41],
 2m+µ+ν
∞
X
β
(2m + µ + ν)!
Iµ (β) Iν (β) =
.
m! (m + µ)! (m + ν)! (m + µ + ν)! 2
m=0

Setting (µ, ν) = (k, k) and (k − 1, k + 1) for any integer k ≥ 1 (same sum µ + ν = 2k), every Taylor
coeﬀicient of Ik (β)2 − Ik−1 (β)Ik+1 (β) is strictly positive:


 (2m + 2k)! (m + k + 1) − (m + k)
2m+2k
2
(β/2)
> 0.
Ik (β) − Ik−1 (β)Ik+1 (β) =
m! (m + 2k)! (m + k)! (m + k + 1)!
Hence Ik+1 (β)/Ik (β) < Ik (β)/Ik−1 (β) for all k ≥ 1 and β > 0. Telescoping over k = 2, . . . , 2j + 1
Q2j+1
gives uj (β) = k=2
(Ik (β)/Ik−1 (β)) < (u1/2 (β))2j ; taking negative logarithms and dividing by
− ln u1/2 (β) > 0 proves ρ2D
j (β) > 2j.
Step 2 (Upper bound and monotone suppression via Riccati concavity in s = ν 2 ). For ν > 0 and
x > 0, define wν (x) := xIν′ (x)/Iν (x). By the modified Bessel equation x2 Iν′′ + xIν′ − (x2 + ν 2 )Iν = 0,
wν satisfies the exact Riccati ODE
xwν′ (x) + wν (x)2 = x2 + s,

s := ν 2 > 0.

(10)

Denoting ẇ := ∂s w and ẅ := ∂s2 w, differentiating (10) twice with respect to s gives
xẇ′ + 2wẇ = 1,

xẅ′ + 2wẅ = −2(ẇ)2 .

Because Iν (x) > 0 and wν (x) = xIν′ (x)/Iν (x), multiplying by Iν (x)2 /x forms an exact derivative:
 Iν (x)2

d
d
2
Iν (x)2 ẇν (x) =
> 0,
Iν (x)2 ẅν (x) = − Iν (x)2 (ẇν (x))2 .
dx
x
dx
x
√
2m
P
(x/2)
2
√
As x → 0+ , I√s (x)/(x/2) s =
m≥0 m!Γ(m+ s+1) is smooth in (x , s) on [0, ∞) × (0, ∞), so
√
2
w√s (x) = s + 2(√xs+1) + O(x4 ) can be differentiated term-by-term in s > 0; thus Iν (x)2 ẇν (x) =
O(x2ν ) → 0, Iν (x)2 ẅν (x) = O(x2ν ) → 0, and the integrands are O(x2ν−1 ), hence integrable at
t = 0 for every ν > 0. Integrating from 0 to x > 0 gives ẇν (x) > 0 and hence
Z x
Iν (t)2 (ẇν (t))2
Iν (x)2 ẅν (x) = −2
dt < 0
(∀x > 0, ∀ν > 0).
t
0
Thus s 7→ w√s (x) is strictly concave on (0, ∞) for every x > 0. By strict concavity, the secant
slope

w√s (x)−w1 (x)
is strictly decreasing in s > 1. For any 21 ≤ j1 < j2 , putting si := (2ji + 1)2 (so
s−1


EXACT NON-PERTURBATIVE STATIC QQ̄ FREE-ENERGY AND CASIMIR SCALING BOUNDS
I√ (x)

5

w√ (x)−w1 (x)

d
ln I1s(x) = s x
, we obtain for all x > 0:
si − 1 = 4ji (ji + 1) = 3dC (ji )) and observing dx


 √

d
1
3 w s2 (x) − w1 (x) w√s1 (x) − w1 (x)
1
ln uj2 (x) −
ln uj1 (x) =
−
< 0.
dx dC (j2 )
dC (j1 )
x
s2 − 1
s1 − 1

Since limx→∞ ln uj (x) = 0 (as Iν (x) ∼ √e2πx (1 − 4ν8x−1 )), integrating from β to ∞ yields
x

2

1
1
ln uj2 (β) >
ln uj1 (β).
dC (j2 )
dC (j1 )
1
Dividing by ln u1/2 (β) < 0 proves (9) and, taking j1 = 21 (where ρ2D
1/2 = dC ( 2 ) = 1), the upper
k

(β/2)
2
2D
+
bound ρ2D
j (β) < dC (j) in (8). Finally, Ik (β) =
k! (1 + O(β )) gives ρj (β) → 2j as β → 0 ,

+ O(β −2 ) gives ρ2D
while ln uj (β) = − 2j(j+1)
j (β) → dC (j) as β → ∞.
β

□

4. 4D Pure Wilson Bakry–Émery Casimir Correlator and Free-Energy Bounds
P
Equip SU(N )|E| with the product Hilbert–Schmidt metric hX, Y iHS = e∈E TrF (Xe† Ye ). Because the Killing form of su(N ) is Bsu(N ) (X, Y ) = −2N TrF (X † Y ), Milnor’s formula yields RicHS =
− 14 Bsu(N ) = N2 gHS on every link. Along any geodesic Ue (t) = Ue exp(tve ) (ve ∈ su(N )), for
each plaquette p = (e1 , e2 , e3 , e4 ), parallel-transporting the four tangents preserves HS norms
P4
P4
d2
2
2
andPgives | dt
2 Re Tr Up (t) t=0 | ≤ (
k=1 kvek kHS ) ≤ 4
k=1 kvek kHS ; multiplying by 2γ (in SW =
2γ p (N − Re Tr Up )) and noting that each link lies in 6 plaquettes in 4D yields the global Hessian
bound | HessHS SW (v, v)| ≤ 48γkvk2HS ≤ 24N γkvk2HS (N ≥ 2; note the first bound 48γ is valid up
to γ < N/96, and we use the conservative N ( 21 − 24γ) form below).
Theorem 4.1 (4D Bakry–Émery Casimir variance ceilings, Herbst tails, and free-energy floors).
In 4D pure Wilson SU(N ) lattice Yang–Mills theory (N ≥ 2) on any finite periodic hypercubic
1
lattice L3s × Nτ (Ls ≥ 2 even, Nτ ≥ 2), whenever 0 < γ := β/(2N ) < 48
so that


1
κW := N
− 24γ > 0,
(11)
2
for every irreducible representation R with quadratic Casimir C2 (R) (C2 (F ) = N2N−1 ), the normalconn (r) := Cov(f (⃗
ized Polyakov loop fR (⃗x) := d−1
x)) and connected correlator CR
R 0), fR (rê1 ))
R χR (P (⃗
obey:
(1) (Exact Casimir–Dynkin gradient bound and connected-correlator ceiling.) Defining VR :=
2Nτ C2 (R)
,
(N 2 −1)κW
2

k∇HS fR (U )k2HS ≤

2Nτ C2 (R)
,
N2 − 1

conn
CR
(r) ≤ Var(fR ) ≤ VR .

(12)

−1)κW
(2) (Herbst sub-Gaussian Casimir concentration.) Setting αR := 2V1R = (N
4Nτ C2 (R) , for every
t > 0,


P Re fR (U ) − E[Re fR ] ≥ t ≤ 2 exp −αR t2 .
(13)
2

(3) (Positive QQ̄ free-energy floor for nonzero N -ality.) Whenever R has nonzero N -ality
conn (r) ≤ V < 1
(E[fR ] = 0 by ZN center symmetry) and VR < 1, we have 0 < CR (r) = CR
R
and the volume-independent positive free-energy floor
1
1
ln CR (r) ≥ −
ln VR > 0
(∀ 0 ≤ r ≤ Ls ),
(14)
FR (r, T ) = −
Nτ
Nτ
1
evaluated across 8 strong-coupling SU(N ) regimes in Table 3 (at fixed γ < 48
, VF = NNκτW =
O(Nτ /N 2 ) gives explicit 1/N 2 suppression of fundamental Polyakov fluctuations).


6

LLUIS ERIKSSON

Proof. Under (11), RicHS + HessHS SW (U )  κW gHS globally on SU(N )|E| , so the Bakry–Émery
2
theorem [1] yields the Poincaré inequality Var(g) ≤ κ−1
W E[k∇HS gkHS ] and logarithmic Sobolev in2
x) depends
equality Ent(g 2 ) ≤ 2κ−1
W E[k∇HS gkHS ] for every smooth real g. (1) The Polyakov loop P (⃗
only on the Nτ timelike links above ⃗x. If R is trivial, ∇HS fR ≡ 0 and (12) is trivial. For any nontrivial irrep R, let T (R) > 0 be the Dynkin index defined by TrR (dR(X)† dR(Y )) = 2T (R) TrF (X † Y )
for X, Y ∈ su(N ) (T (F ) = 12 ), satisfying the Casimir–Dynkin identity dR C2 (R) = (N 2 − 1)T (R).
Fix one of the Nτ timelike links e, write P (⃗x) = P1 Ue P2 and Pcyc := P2 P1 Ue ∈ SU(N ), and
N 2 −1
let {Xa }a=1
be an HS-orthonormal
basis of su(N ). By cyclicity of the trace, ∂Xa fR (U ) =
√
−1
d−1
hR(Pcyc )† , ea iHS,R , where {ea := (2T (R))−1/2 dR(Xa )}N
is
a=1
R TrR (R(Pcyc ) dR(Xa )) =
dR
an orthonormal family in the complex Hilbert space (End(CdR ), h·, ·iHS,R ). Applying Bessel’s inequality directly yields
2T (R)

2

k∇e Re fR k2HS + k∇e Im fR k2HS =

2 −1
NX

|∂Xa fR (U )|2

a=1

≤

2C2 (R)
2T (R)
2T (R)
kR(Pcyc )† k2HS,R =
= 2
.
2
dR
N −1
dR

Summing over the Nτ timelike links gives
2Nτ C2 (R)
=: L2R .
N2 − 1
Applying Poincaré to Re fR and Im fR and summing yields Var(fR ) = Var(Re fR ) + Var(Im fR ) ≤
conn (r)| ≤ Var(f ) ≤ V .
L2R /κW = VR , and Cauchy–Schwarz with translation invariance gives |CR
R
R
(2) Since k∇HS Re fR k2HS ≤ L2R globally, Herbst’s argument applied to the LSI Ent(g 2 ) ≤
2
2κ−1
W E[k∇HS gkHS ] yields
k∇HS fR k2HS = k∇HS Re fR k2HS + k∇HS Im fR k2HS ≤


L2
ln E eλ(Re fR −E[Re fR ]) ≤ R λ2
2κW

(∀λ ∈ R);

κW
1
optimizing Markov’s inequality at λ = ±κW t/L2R yields (13) with αR = 2L
2 = 2V .
R
R

(3) Under a ZN center transformation on a single time slice, fR 7→ e2πik/N fR (k 6≡ 0 (mod N )),
conn (r) ≤ V ; taking − 1 ln when V < 1
while SW is invariant, so E[fR ] = 0 and CR (r) = CR
R
R
Nτ
proves (14).
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 certified rows across Tables 1–3 are computed by a zero-float (ast-audited) exact rational and 140-digit script (certify_qqbar_casimir.py, certifying Ik (β) via Taylor series and
ln x via range-reduced atanh series with explicit remainder intervals), independently cross-checked
by four pytest suites (test_qqbar_casimir.py, including 1D SU(2) character quadrature), and
backed by four standalone zero-axiom Lean 4.36.0 theorems in QQbarCasimirCerts.lean verified under lean -DwarningAsError=true. All companion artifacts are archived at AIRR record
ARR-2026-03B35EGDTT87XSWV.
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 provide exact, cluster-expansion-free benchmarks for static QQ̄ free energies
and Casimir scaling across three regimes: all-coupling reflection-positive concavity and exact SU(N )
Casimir ordering, global 2D SU(2) Wilson Casimir-deficit sandwiches proved via Riccati concavity,
and 4D Bakry–Émery Polyakov-loop concentration. We note two honest scope limitations: Theorem 3.1 governs exact 2D SU(2) Yang–Mills theory, and Theorem 4.1 applies to the strong-coupling


EXACT NON-PERTURBATIVE STATIC QQ̄ FREE-ENERGY AND CASIMIR SCALING BOUNDS

ρ2D
1 (β)

dC (R)
2.5

Casimir ceiling dC (1) = 8/3

S2

2.6

A
limit = 2

2.0

7

1.5

2.4
2.2

Λ2

N

1.0

3
5
8
12
(a) All-SU(N ) Casimir hierarchy (Table 1)

j = 1 (Table 2)
Strong-coupling floor 2j = 2

2.0

β

0
2
4
6
8
(b) 2D SU(2) Casimir sandwich (j = 1)

Figure 1. (a) Exact all-SU(N ) quadratic Casimir scaling ratios dC (S2 ) > dC (A) >
2 > dC (Λ2 ) converging to 2 as N → ∞ (Theorem 2.1(2), Table 1). (b) Exact 2D
SU(2) adjoint Wilson Casimir ratio ρ2D
1 (β) strictly sandwiched between the strongcoupling floor 2j = 2 and continuum Casimir ceiling dC (1) = 8/3 (Theorem 3.1,
Table 2).
Table 1. Exact all-SU(N ) (N = 2, . . . , 12) quadratic Casimir scaling ratios dC (Λ2 ),
−2)
dC (A), dC (S2 ) and exact symmetric–adjoint gap dC (S2 ) − dC (A) = 2(N
(TheoN 2 −1
rem 2.1(2)).
N

dC (Λ2 )

dC (A)

dC (S2 )

dC (S2 ) − dC (A)

dC (A) enclosure

1
2
2
3
3
4
4
5
5
6
6
8
7 10
8 12

0
1
4/3
3/2
8/5
12/7
16/9
20/11

8/3
9/4
32/15
25/12
72/35
128/63
200/99
288/143

8/3
5/2
12/5
7/3
16/7
20/9
24/11
28/13

0
1/4
4/15
1/4
8/35
4/21
16/99
20/143

[2.666666, 2.666667]
[2.250000, 2.250000]
[2.133333, 2.133334]
[2.083333, 2.083334]
[2.057142, 2.057143]
[2.031746, 2.031747]
[2.020202, 2.020203]
[2.013986, 2.013987]

Row

Table 2. Certified 140-digit 2D SU(2) Wilson-plaquette Casimir ratios ρ2D
j (β) ∈
2D
(2j, dC (j)) and Casimir-deficit fractions ρj (β)/dC (j) < 1 (Theorem 3.1).
Row

j

β

1
1
1/2
2
1
1
3
1
2
4
1
4
5
1
8
6 3/2
2
7 3/2
6
8
2
4

Floor 2j

Ceiling dC (j)

ρ2D
j (β) enclosure

ρ2D
j (β)/dC (j) enclosure

2
2
2
2
2
3
3
4

8/3
8/3
8/3
8/3
8/3
5
5
8

[2.191570, 2.191571]
[2.270501, 2.270502]
[2.404401, 2.404402]
[2.564248, 2.564249]
[2.643354, 2.643355]
[4.117729, 4.117730]
[4.817540, 4.817541]
[7.077974, 7.077975]

[0.821838, 0.821839]
[0.851438, 0.851439]
[0.901650, 0.901651]
[0.961593, 0.961594]
[0.991257, 0.991258]
[0.823545, 0.823546]
[0.963508, 0.963509]
[0.884746, 0.884747]

1
Bakry–Émery curvature window γ < 48
(κW > 0), leaving the weak-coupling 4D continuum confinement and deconfinement crossover outside these exact analytical bounds.

References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Gunnar S. Bali, Casimir scaling of SU(3) static potentials, Physical Review D 62 (2000), 114503.


8

LLUIS ERIKSSON

Table 3. Certified 4D pure Wilson SU(N ) Bakry–Émery curvature floors κW >
0, connected Polyakov-correlator Casimir ceilings VR , Herbst exponents αR , and
positive free-energy floors FR (r, T ) ≥ − N1τ ln VR (Theorem 4.1).
Row N

R

Nτ

γ

κW floor

VR UB

αR LB

FR floor

1
2
3
4
5
6
7
8

F
A
F
F
Λ2
F
F
F

2
2
4
4
4
6
4
8

1/200
1/200
1/200
1/200
1/200
1/200
1/100
1/100

1.140000
1.140000
1.140000
1.520000
1.520000
2.280000
1.560000
2.080000

0.584796
1.315790
1.169591
0.657895
0.877193
0.438597
0.427351
0.480770

0.855000
0.380000
0.427500
0.760000
0.570000
1.140000
1.170000
1.040000

0.268246
—
—
0.104677
0.032757
0.137362
0.212537
0.091545

3
3
3
4
4
6
6
8

3. Sedigheh Deldar, Static SU(3) potentials for sources in various representations, Physical Review D 62 (2000),
034509.
4. Sourendu Gupta, Kay Hübner, and Olaf Kaczmarek, Renormalized polyakov loops in many representations, Physical
Review D 77 (2008), 034503.
5. Olaf Kaczmarek and Felix Zantow, Static quark-antiquark interactions in zero and finite temperature QCD: I.
Heavy quark free energies, running coupling, and quarkonium binding, Physical Review D 71 (2005), 114510.
6. Alexander A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), 413–418.
7. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
8. George N. Watson, A treatise on the theory of bessel functions, 2nd ed., Cambridge University Press, 1944.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-03B35EGDTT87XSWV/
