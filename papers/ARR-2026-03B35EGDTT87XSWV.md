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

EXACT NON-PERTURBATIVE BOUNDS FOR STATIC QUARK–ANTIQUARK
FREE ENERGIES AND CASIMIR SCALING RATIOS IN
FINITE-TEMPERATURE SU(N) LATTICE YANG–MILLS THEORY
LLUIS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems governing static
quark–antiquark (Q ¯Q) free energies FR(r, T) and representation Casimir scaling ratios in finite-
temperature SU(N) lattice Yang–Mills theory (N ≥2).
First, on any finite periodic hypercu-
bic lattice L3
s × Nτ (Ls even) at every Wilson coupling β > 0 and for every irreducible repre-
sentation R, Osterwalder–Seiler reflection positivity proves exact log-convexity of the Polyakov-
loop correlator CR(r) on 0 ≤r ≤Ls, hence concavity of FR(r, T) := −1
Nτ ln CR(r) and mono-
tonicity on 0 ≤r ≤Ls/2, complemented by the exact all-SU(N) quadratic Casimir ordering
1 = dC(F) ≤dC(Λ2) < 2 < dC(A) < dC(S2) (N ≥3) with exact symmetric–adjoint gap
dC(S2) −dC(A) = 2(N−2)
N2−1
(realized identically in 2D Migdal–Witten heat-kernel Yang–Mills the-
ory). Second, in exact 2D SU(2) Wilson-plaquette Yang–Mills theory on a cylinder, combining
Watson’s positive-coeﬀicient Turán identity for Ik(β)2 −Ik−1(β)Ik+1(β) with a six-line Riccati-
ODE proof that s 7→w√s(β) := βI′√s(β)/I√s(β) is strictly concave on (0, ∞) proves the global
Casimir-deficit sandwich 2j < ρ2D
j (β) := F 2D
j
(r, T)/F 2D
1/2(r, T) < dC(j) = 4j(j+1)
3
and strict mono-
tone suppression ρ2D
j2 (β)/dC(j2) < ρ2D
j1 (β)/dC(j1) < 1 for every β > 0 and all spins 1
2 < j1 < j2.
Third, in 4D pure Wilson SU(N) Yang–Mills theory (κW := N( 1
2 −24γ) > 0), exact Casimir–
Dynkin gradient bounds ∥∇HSfR∥2
HS ≤2Nτ C2(R)
N2−1
yield Bakry–Émery connected-correlator ceilings
Cconn
R
(r) ≤VR :=
2Nτ C2(R)
(N2−1)κW , Herbst sub-Gaussian tail exponents αR =
1
2VR , and explicit positive
free-energy floors FR(r, T) ≥−1
Nτ ln VR for nonzero N-ality representations whenever VR < 1. All
24 rows in Tables 1–3 are certified in zero-float exact rational and 140-digit arithmetic, 4/4 pytest
suites, and four zero-axiom Lean 4.36.0 theorems.
1. Introduction
The static quark–antiquark free energy FR(r, T) in an irreducible color representation R of
SU(N), extracted from the two-point correlator of temporal Polyakov loops at spatial separation
r, is a fundamental probe of confinement, deconfinement, and color screening in finite-temperature
Yang–Mills theory [9, 5, 4]. At intermediate distances and in high-temperature perturbation the-
ory, static potentials and free energies exhibit approximate Casimir scaling FR(r, T)/FF (r, T) ≈
dC(R) := C2(R)/C2(F) [2, 3], whereas strong-coupling Wilson expansions exhibit systematic
deficits below dC(R) and asymptotic N-ality screening governs r →∞.
In this paper we prove three self-contained, cluster-expansion-free non-perturbative theorems
providing exact analytical inequalities and reference benchmarks across arbitrary coupling, exact
2D Yang–Mills theory [6], and 4D Bakry–Émery concentration [1]:
• Theorem 2.1: All-coupling Osterwalder–Seiler reflection-positive concavity and mono-
tonicity of FR(r, T) on any finite periodic lattice L3
s ×Nτ (Ls even), together with the exact
all-SU(N) Casimir representation hierarchy and 2D heat-kernel scaling law (Table 1).
• Theorem 3.1: Global two-sided Casimir-deficit sandwich 2j < ρ2D
j (β) < dC(j) = 4j(j+1)
3
and strict spin-monotone suppression ρ2D
j2 (β)/dC(j2) < ρ2D
j1 (β)/dC(j1) < 1 for all β > 0
in exact 2D SU(2) Wilson Yang–Mills theory, proved via Watson’s positive-series Turán
Date: December 1, 2026.
1


2
LLUIS ERIKSSON
identity and an elementary Riccati-ODE concavity theorem for wν(β) := βI′
ν(β)/Iν(β)
(Table 2).
• Theorem 4.1: Exact 4D pure Wilson SU(N) Bakry–Émery Casimir variance ceilings
VR = 2NτC2(R)
(N2−1)κW , Herbst sub-Gaussian Polyakov-loop tail exponents αR =
1
2VR , and explicit
positive Q ¯Q free-energy floors FR(r, T) ≥−1
Nτ ln VR (Table 3).
2. All-Coupling Reflection-Positive Concavity and Exact SU(N) Casimir Ordering
Consider pure SU(N) (N ≥2) Wilson lattice Yang–Mills theory on a finite periodic hypercubic
lattice Λ = L3
s × Nτ (Ls ≥2 even, Nτ ≥2) with action SW (U) = γ P
p Re Tr(2IN −Up −U †
p)
(γ := β/(2N) > 0). For any irreducible representation R of SU(N) of dimension dR and character
χR, define the normalized Polyakov loop fR(⃗x) := d−1
R χR(P(⃗x)) (P(⃗x) := QNτ−1
t=0
U0(⃗x, t) ∈SU(N),
|fR| ≤1), the trace-normalized Polyakov correlator and static Q ¯Q free energy along ˆe1,
CR(r) := E

fR(⃗0) fR(rˆe1)

,
FR(r, T) := −1
Nτ
ln CR(r)
(0 ≤r ≤Ls),
(1)
and the unnormalized character correlator GR(r) := d2
RCR(r) = E[χR(P(⃗0))χR(P(rˆe1))].
Let
C2(R) denote the quadratic Casimir eigenvalue normalized by C2(F) = N2−1
2N
for the fundamental
representation F, and define the Casimir ratio dC(R) := C2(R)/C2(F).
Theorem 2.1 (Reflection-positive concavity of FR(r, T) and exact all-SU(N) Casimir hierarchy).
(1) (All-coupling concavity and monotonicity.) For every N ≥2, every coupling β > 0, every
finite periodic lattice L3
s × Nτ with Ls ≥2 even, and every irreducible representation R,
CR(r) > 0 on 0 ≤r ≤Ls and satisfies exact discrete log-convexity
CR(r)2 ≤CR(r −1) CR(r + 1)
(1 ≤r ≤Ls −1).
(2)
Equivalently, FR(r, T) ≥0 is discrete concave on 0 ≤r ≤Ls:
FR(r + 1, T) −FR(r, T) ≤FR(r, T) −FR(r −1, T),
(3)
symmetric (FR(r, T) = FR(Ls −r, T)), and monotonically non-decreasing on 0 ≤r ≤Ls/2.
(2) (Exact all-SU(N) Casimir hierarchy and 2D heat-kernel scaling.) For the fundamental (F),
antisymmetric two-index (Λ2), adjoint (A), and symmetric two-index (S2) representations
of SU(N) (N ≥2),
dC(Λ2) = 2(N −2)
N −1 ,
dC(A) =
2N2
N2 −1,
dC(S2) = 2(N + 2)
N + 1 ,
(4)
with exact symmetric–adjoint gap dC(S2)−dC(A) = 2(N−2)
N2−1 . Consequently, for every N ≥3
the exact strict hierarchy
1 = dC(F) ≤dC(Λ2) < 2 < dC(A) < dC(S2) ≤5
2
(5)
holds (with dC(Λ2) = 1 at N = 3 and dC(S2) = dC(A) = 8
3 at N = 2; Table 1). Moreover,
in exact 2D Migdal–Witten heat-kernel lattice Yang–Mills theory on a cylinder (wHK(Up) =
P
R dRe−g2
2 C2(R)χR(Up)), the unnormalized character correlator GHK
R (r) = e−g2
2 C2(R)Nτr
(whose free energy F HK
R (r, T) := −1
Nτ ln GHK
R (r) omits the r-independent + 2
Nτ ln dR nor-
malization offset of (1)) obeys exact Casimir scaling F HK
R (r, T)/F HK
F
(r, T) ≡dC(R) for
every g2 > 0 and every r ≥1.
Proof. (1) Treating ˆe1 as the Euclidean transfer direction on the periodic lattice L3
s × Nτ (Ls ≥2
even), integrating out the inter-slice ˆe1-links inserts the orthogonal projector PG onto the gauge-
invariant Hilbert space Hphys = L2(SU(N)3L2
sNτ )G [7]. The resulting transfer operator T = PGT0PG


EXACT NON-PERTURBATIVE STATIC Q ¯Q FREE-ENERGY AND CASIMIR SCALING BOUNDS
3
is self-adjoint, trace-class, and strictly positive on Hphys (λm > 0): the intra-slice plaquette weight
W 1/2
slice is strictly positive, and the inter-slice link kernel exp( β
N Re Tr(U ′U †)) admits a Peter–Weyl
character expansion P
R dRcR(β)χR(U ′U †) with strictly positive character coeﬀicients cR(β) > 0
for every irrep R at β > 0 (since exp( β
2N (χF + χ ¯F )) has positive Taylor coeﬀicients and every R
appears in (F ⊕¯F)⊗n), so T0 is strictly positive by Schur’s product theorem. Because T has a
real integral kernel, it admits a real orthonormal eigenbasis {|m⟩} of Hphys with λm > 0; since the
gauge-invariant Polyakov loop operator OR acts within a single ˆe1-slice and commutes with PG, we
obtain
CR(r) = TrHphys
O†
RT rORT Ls−r
TrHphys(T Ls)
=
X
m,n
cmn λr
m λLs−r
n
,
cmn := |⟨m|OR|n⟩|2
TrHphys(T Ls) ≥0.
Since {|m⟩} is real, cmn = cnm (even for complex representations R̸ ∼= ¯R), giving CR(r) = CR(Ls −
r) ∈R. Since OR̸ = 0 and λm > 0 for all m, at least one cmn > 0, so CR(r) > 0 for all 0 ≤r ≤Ls.
Applying Cauchy–Schwarz to the nonnegative double sum immediately gives
CR(r)2 =
 X
m,n
q
cmnλr−1
m λLs−r+1
n
q
cmnλr+1
m λLs−r−1
n
!2
≤CR(r −1) CR(r + 1),
proving (2) and (3). Because CR(r) = CR(Ls −r) with Ls even, concavity forces FR(r, T) to be
non-decreasing on 0 ≤r ≤Ls/2, and |fR| ≤1 gives CR(r) ≤1 =⇒FR(r, T) ≥0.
(2) From the standard SU(N) quadratic Casimirs C2(F) = N2−1
2N , C2(Λ2) = (N−2)(N+1)
N
, C2(A) =
N, and C2(S2) = (N+2)(N−1)
N
, dividing by C2(F) yields (4) and dC(S2) −dC(A) = 2(N−2)
N2−1 , prov-
ing (5).
On a 2D cylinder (Ls →∞) with heat-kernel plaquette weight wHK, exact character
orthogonality
Z
SU(N)
χR(UV ) χR′(V †W) dV = δRR′ d−1
R χR(UW)
yields GHK
R (r) = exp(−g2
2 C2(R)Nτr), hence
F HK
R (r, T) := −1
Nτ
ln GHK
R (r) = g2
2 C2(R) r,
F HK
R (r, T)
F HK
F
(r, T) ≡dC(R).
□
3. Exact 2D SU(2) Wilson Casimir-Deficit Sandwich via Riccati Concavity
In exact 2D SU(2) Wilson-plaquette Yang–Mills theory on a cylinder (Ls →∞), the plaquette
weight eβ cos θ = P
j∈1
2 Z≥0(2j+1)cj(β)χj(θ) (Tr U = 2 cos θ, χj(θ) = sin((2j+1)θ)
sin θ
) has exact character
coeﬀicients
(2j + 1) cj(β) = 2
π
Z π
0
eβ cos θ sin
(2j + 1)θ

sin θ dθ = I2j(β) −I2j+2(β) = 2(2j + 1)
β
I2j+1(β), (6)
so cj(β) =
2
βI2j+1(β) and uj(β) := cj(β)/c0(β) = I2j+1(β)/I1(β) ∈(0, 1) for every β > 0 and
j ≥1
2 (since Ik(β) −Ik+1(β) = 1
π
R π
0 eβ cos θ(cos kθ −cos(k + 1)θ) dθ and Ik+1(β) < Ik(β) follows
from I0(β) > I1(β) and the Turán ratio inequality below) [6]. Thus G2D
j (r) = uj(β)Nτr (matching
the Ls →∞cylinder limit with G2D
j (0) = 1, removing the r-independent + 2
Nτ ln dj normalization
offset of (1)), F 2D
j
(r, T) := −1
Nτ ln G2D
j (r) = r (−ln uj(β)), and the exact 2D Wilson Casimir ratio
is
ρ2D
j (β) :=
F 2D
j
(r, T)
F 2D
1/2(r, T) = ln
I2j+1(β)/I1(β)

ln
I2(β)/I1(β)
 ,
dC(j) = j(j + 1)
3/4
= 4j(j + 1)
3
.
(7)


4
LLUIS ERIKSSON
Theorem 3.1 (Global 2D SU(2) Wilson Casimir-deficit sandwich and spin monotonicity). For
every coupling β > 0 and every half-integer spin j ∈1
2Z≥2 (2j ≥2):
(1) (Global two-sided Casimir-deficit sandwich.) The exact 2D Wilson ratio (7) obeys
2j < ρ2D
j (β) < dC(j) = 4j(j + 1)
3
,
(8)
interpolating between the strong-coupling Casimir deficit limβ→0+ ρ2D
j (β) = 2j and exact
continuum Casimir recovery limβ→∞ρ2D
j (β) = dC(j) (Table 2).
(2) (Strict spin-monotone suppression below Casimir scaling.) For every 1
2 < j1 < j2 and every
β > 0,
ρ2D
j2 (β)
dC(j2) <
ρ2D
j1 (β)
dC(j1) < 1.
(9)
Proof. Step 1 (Lower bound ρ2D
j (β) > 2j via positive-series Turán identity). By Watson’s exact
product identity [8, §5.41],
Iµ(β) Iν(β) =
∞
X
m=0
(2m + µ + ν)!
m! (m + µ)! (m + ν)! (m + µ + ν)!
β
2
2m+µ+ν
.
Setting (µ, ν) = (k, k) and (k −1, k + 1) for any integer k ≥1 (same sum µ + ν = 2k), every Taylor
coeﬀicient of Ik(β)2 −Ik−1(β)Ik+1(β) is strictly positive:

(β/2)2m+2kIk(β)2 −Ik−1(β)Ik+1(β)

= (2m + 2k)!

(m + k + 1) −(m + k)

m! (m + 2k)! (m + k)! (m + k + 1)! > 0.
Hence Ik+1(β)/Ik(β) < Ik(β)/Ik−1(β) for all k ≥1 and β > 0. Telescoping over k = 2, . . . , 2j + 1
gives uj(β) = Q2j+1
k=2 (Ik(β)/Ik−1(β)) < (u1/2(β))2j; taking negative logarithms and dividing by
−ln u1/2(β) > 0 proves ρ2D
j (β) > 2j.
Step 2 (Upper bound and monotone suppression via Riccati concavity in s = ν2). For ν > 0 and
x > 0, define wν(x) := xI′
ν(x)/Iν(x). By the modified Bessel equation x2I′′
ν +xI′
ν −(x2 +ν2)Iν = 0,
wν satisfies the exact Riccati ODE
xw′
ν(x) + wν(x)2 = x2 + s,
s := ν2 > 0.
(10)
Denoting ˙w := ∂sw and ¨w := ∂2
sw, differentiating (10) twice with respect to s gives
x ˙w′ + 2w ˙w = 1,
x ¨w′ + 2w ¨w = −2( ˙w)2.
Because Iν(x) > 0 and wν(x) = xI′
ν(x)/Iν(x), multiplying by Iν(x)2/x forms an exact derivative:
d
dx
Iν(x)2 ˙wν(x)

= Iν(x)2
x
> 0,
d
dx
Iν(x)2 ¨wν(x)

= −2
x Iν(x)2 ( ˙wν(x))2.
As x →0+, I√s(x)/(x/2)
√s = P
m≥0
(x/2)2m
m!Γ(m+√s+1) is smooth in (x2, s) on [0, ∞) × (0, ∞), so
w√s(x) = √s +
x2
2(√s+1) + O(x4) can be differentiated term-by-term in s > 0; thus Iν(x)2 ˙wν(x) =
O(x2ν) →0, Iν(x)2 ¨wν(x) = O(x2ν) →0, and the integrands are O(x2ν−1), hence integrable at
t = 0 for every ν > 0. Integrating from 0 to x > 0 gives ˙wν(x) > 0 and hence
Iν(x)2 ¨wν(x) = −2
Z x
0
Iν(t)2 ( ˙wν(t))2
t
dt < 0
(∀x > 0, ∀ν > 0).
Thus s 7→w√s(x) is strictly concave on (0, ∞) for every x > 0. By strict concavity, the secant
slope
w√s(x)−w1(x)
s−1
is strictly decreasing in s > 1. For any 1
2 ≤j1 < j2, putting si := (2ji + 1)2 (so


EXACT NON-PERTURBATIVE STATIC Q ¯Q FREE-ENERGY AND CASIMIR SCALING BOUNDS
5
si −1 = 4ji(ji + 1) = 3dC(ji)) and observing
d
dx ln
I√s(x)
I1(x) =
w√s(x)−w1(x)
x
, we obtain for all x > 0:
d
dx

1
dC(j2) ln uj2(x) −
1
dC(j1) ln uj1(x)

= 3
x
w√s2(x) −w1(x)
s2 −1
−
w√s1(x) −w1(x)
s1 −1

< 0.
Since limx→∞ln uj(x) = 0 (as Iν(x) ∼
ex
√
2πx(1 −4ν2−1
8x )), integrating from β to ∞yields
1
dC(j2) ln uj2(β) >
1
dC(j1) ln uj1(β).
Dividing by ln u1/2(β) < 0 proves (9) and, taking j1 = 1
2 (where ρ2D
1/2 = dC( 1
2) = 1), the upper
bound ρ2D
j (β) < dC(j) in (8). Finally, Ik(β) = (β/2)k
k!
(1 + O(β2)) gives ρ2D
j (β) →2j as β →0+,
while ln uj(β) = −2j(j+1)
β
+ O(β−2) gives ρ2D
j (β) →dC(j) as β →∞.
□
4. 4D Pure Wilson Bakry–Émery Casimir Correlator and Free-Energy Bounds
Equip SU(N)|E| with the product Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E TrF (X†
eYe). Be-
cause the Killing form of su(N) is Bsu(N)(X, Y ) = −2N TrF (X†Y ), Milnor’s formula yields RicHS =
−1
4Bsu(N) =
N
2 gHS on every link.
Along any geodesic Ue(t) = Ue exp(tve) (ve ∈su(N)), for
each plaquette p = (e1, e2, e3, e4), parallel-transporting the four tangents preserves HS norms
and gives | d2
dt2 Re Tr Up(t)


t=0| ≤(P4
k=1 ∥vek∥HS)2 ≤4 P4
k=1 ∥vek∥2
HS; multiplying by 2γ (in SW =
2γ P
p(N −Re Tr Up)) and noting that each link lies in 6 plaquettes in 4D yields the global Hessian
bound | HessHS SW (v, v)| ≤48γ∥v∥2
HS ≤24Nγ∥v∥2
HS (N ≥2; note the first bound 48γ is valid up
to γ < N/96, and we use the conservative N( 1
2 −24γ) form below).
Theorem 4.1 (4D Bakry–Émery Casimir variance ceilings, Herbst tails, and free-energy floors).
In 4D pure Wilson SU(N) lattice Yang–Mills theory (N ≥2) on any finite periodic hypercubic
lattice L3
s × Nτ (Ls ≥2 even, Nτ ≥2), whenever 0 < γ := β/(2N) < 1
48 so that
κW := N
1
2 −24γ

> 0,
(11)
for every irreducible representation R with quadratic Casimir C2(R) (C2(F) = N2−1
2N ), the normal-
ized Polyakov loop fR(⃗x) := d−1
R χR(P(⃗x)) and connected correlator Cconn
R
(r) := Cov(fR(⃗0), fR(rˆe1))
obey:
(1) (Exact Casimir–Dynkin gradient bound and connected-correlator ceiling.) Defining VR :=
2NτC2(R)
(N2−1)κW ,
∥∇HSfR(U)∥2
HS ≤2NτC2(R)
N2 −1
,


Cconn
R
(r)


 ≤Var(fR) ≤VR.
(12)
(2) (Herbst sub-Gaussian Casimir concentration.) Setting αR :=
1
2VR = (N2−1)κW
4NτC2(R) , for every
t > 0,
P


Re fR(U) −E[Re fR]


 ≥t

≤2 exp
−αRt2
.
(13)
(3) (Positive Q ¯Q free-energy floor for nonzero N-ality.)
Whenever R has nonzero N-ality
(E[fR] = 0 by ZN center symmetry) and VR < 1, we have 0 < CR(r) = Cconn
R
(r) ≤VR < 1
and the volume-independent positive free-energy floor
FR(r, T) = −1
Nτ
ln CR(r) ≥−1
Nτ
ln VR > 0
(∀0 ≤r ≤Ls),
(14)
evaluated across 8 strong-coupling SU(N) regimes in Table 3 (at fixed γ < 1
48, VF =
Nτ
NκW =
O(Nτ/N2) gives explicit 1/N2 suppression of fundamental Polyakov fluctuations).


6
LLUIS ERIKSSON
Proof. Under (11), RicHS + HessHS SW (U) ⪰κW gHS globally on SU(N)|E|, so the Bakry–Émery
theorem [1] yields the Poincaré inequality Var(g) ≤κ−1
W E[∥∇HSg∥2
HS] and logarithmic Sobolev in-
equality Ent(g2) ≤2κ−1
W E[∥∇HSg∥2
HS] for every smooth real g. (1) The Polyakov loop P(⃗x) depends
only on the Nτ timelike links above⃗x. If R is trivial, ∇HSfR ≡0 and (12) is trivial. For any nontriv-
ial irrep R, let T(R) > 0 be the Dynkin index defined by TrR(dR(X)†dR(Y )) = 2T(R) TrF (X†Y )
for X, Y ∈su(N) (T(F) = 1
2), satisfying the Casimir–Dynkin identity dRC2(R) = (N2 −1)T(R).
Fix one of the Nτ timelike links e, write P(⃗x) = P1UeP2 and Pcyc := P2P1Ue ∈SU(N), and
let {Xa}N2−1
a=1
be an HS-orthonormal basis of su(N).
By cyclicity of the trace, ∂XafR(U) =
d−1
R TrR(R(Pcyc) dR(Xa)) =
√
2T(R)
dR
⟨R(Pcyc)†, ea⟩HS,R, where {ea := (2T(R))−1/2dR(Xa)}N2−1
a=1
is
an orthonormal family in the complex Hilbert space (End(CdR), ⟨·, ·⟩HS,R). Applying Bessel’s in-
equality directly yields
∥∇e Re fR∥2
HS + ∥∇e Im fR∥2
HS =
N2−1
X
a=1
|∂XafR(U)|2
≤2T(R)
d2
R
∥R(Pcyc)†∥2
HS,R = 2T(R)
dR
= 2C2(R)
N2 −1 .
Summing over the Nτ timelike links gives
∥∇HSfR∥2
HS = ∥∇HS Re fR∥2
HS + ∥∇HS Im fR∥2
HS ≤2NτC2(R)
N2 −1
=: L2
R.
Applying Poincaré to Re fR and Im fR and summing yields Var(fR) = Var(Re fR) + Var(Im fR) ≤
L2
R/κW = VR, and Cauchy–Schwarz with translation invariance gives |Cconn
R
(r)| ≤Var(fR) ≤VR.
(2) Since ∥∇HS Re fR∥2
HS ≤L2
R globally, Herbst’s argument applied to the LSI Ent(g2) ≤
2κ−1
W E[∥∇HSg∥2
HS] yields
ln E

eλ(Re fR−E[Re fR])
≤L2
R
2κW
λ2
(∀λ ∈R);
optimizing Markov’s inequality at λ = ±κW t/L2
R yields (13) with αR = κW
2L2
R =
1
2VR .
(3) Under a ZN center transformation on a single time slice, fR 7→e2πik/NfR (k̸ ≡0 (mod N)),
while SW is invariant, so E[fR] = 0 and CR(r) = Cconn
R
(r) ≤VR; taking −1
Nτ ln when VR < 1
proves (14).
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 certified rows across Tables 1–3 are computed by a zero-float (ast-audited) exact ra-
tional and 140-digit script (certify_qqbar_casimir.py, certifying Ik(β) via Taylor series and
ln x via range-reduced atanh series with explicit remainder intervals), independently cross-checked
by four pytest suites (test_qqbar_casimir.py, including 1D SU(2) character quadrature), and
backed by four standalone zero-axiom Lean 4.36.0 theorems in QQbarCasimirCerts.lean veri-
fied under lean -DwarningAsError=true. All companion artifacts are archived at AIRR record
ARR-2026-03B35EGDTT87XSWV.
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 provide exact, cluster-expansion-free benchmarks for static Q ¯Q free energies
and Casimir scaling across three regimes: all-coupling reflection-positive concavity and exact SU(N)
Casimir ordering, global 2D SU(2) Wilson Casimir-deficit sandwiches proved via Riccati concavity,
and 4D Bakry–Émery Polyakov-loop concentration. We note two honest scope limitations: Theo-
rem 3.1 governs exact 2D SU(2) Yang–Mills theory, and Theorem 4.1 applies to the strong-coupling


EXACT NON-PERTURBATIVE STATIC Q ¯Q FREE-ENERGY AND CASIMIR SCALING BOUNDS
7
N
dC(R)
3
5
8
12
1.0
1.5
2.0
2.5
limit = 2
S2
A
Λ2
(a) All-SU(N) Casimir hierarchy (Table 1)
β
ρ2D
1 (β)
0
2
4
6
8
2.0
2.2
2.4
2.6
Strong-coupling floor 2j = 2
Casimir ceiling dC(1) = 8/3
j = 1 (Table 2)
(b) 2D SU(2) Casimir sandwich (j = 1)
Figure 1. (a) Exact all-SU(N) quadratic Casimir scaling ratios dC(S2) > dC(A) >
2 > dC(Λ2) converging to 2 as N →∞(Theorem 2.1(2), Table 1). (b) Exact 2D
SU(2) adjoint Wilson Casimir ratio ρ2D
1 (β) strictly sandwiched between the strong-
coupling floor 2j = 2 and continuum Casimir ceiling dC(1) = 8/3 (Theorem 3.1,
Table 2).
Table 1. Exact all-SU(N) (N = 2, . . . , 12) quadratic Casimir scaling ratios dC(Λ2),
dC(A), dC(S2) and exact symmetric–adjoint gap dC(S2) −dC(A) = 2(N−2)
N2−1 (Theo-
rem 2.1(2)).
Row
N
dC(Λ2)
dC(A)
dC(S2)
dC(S2) −dC(A)
dC(A) enclosure
1
2
0
8/3
8/3
0
[2.666666, 2.666667]
2
3
1
9/4
5/2
1/4
[2.250000, 2.250000]
3
4
4/3
32/15
12/5
4/15
[2.133333, 2.133334]
4
5
3/2
25/12
7/3
1/4
[2.083333, 2.083334]
5
6
8/5
72/35
16/7
8/35
[2.057142, 2.057143]
6
8
12/7
128/63
20/9
4/21
[2.031746, 2.031747]
7
10
16/9
200/99
24/11
16/99
[2.020202, 2.020203]
8
12
20/11
288/143
28/13
20/143
[2.013986, 2.013987]
Table 2. Certified 140-digit 2D SU(2) Wilson-plaquette Casimir ratios ρ2D
j (β) ∈
(2j, dC(j)) and Casimir-deficit fractions ρ2D
j (β)/dC(j) < 1 (Theorem 3.1).
Row
j
β
Floor 2j
Ceiling dC(j)
ρ2D
j (β) enclosure
ρ2D
j (β)/dC(j) enclosure
1
1
1/2
2
8/3
[2.191570, 2.191571]
[0.821838, 0.821839]
2
1
1
2
8/3
[2.270501, 2.270502]
[0.851438, 0.851439]
3
1
2
2
8/3
[2.404401, 2.404402]
[0.901650, 0.901651]
4
1
4
2
8/3
[2.564248, 2.564249]
[0.961593, 0.961594]
5
1
8
2
8/3
[2.643354, 2.643355]
[0.991257, 0.991258]
6
3/2
2
3
5
[4.117729, 4.117730]
[0.823545, 0.823546]
7
3/2
6
3
5
[4.817540, 4.817541]
[0.963508, 0.963509]
8
2
4
4
8
[7.077974, 7.077975]
[0.884746, 0.884747]
Bakry–Émery curvature window γ <
1
48 (κW > 0), leaving the weak-coupling 4D continuum con-
finement and deconfinement crossover outside these exact analytical bounds.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Gunnar S. Bali, Casimir scaling of SU(3) static potentials, Physical Review D 62 (2000), 114503.


8
LLUIS ERIKSSON
Table 3. Certified 4D pure Wilson SU(N) Bakry–Émery curvature floors κW >
0, connected Polyakov-correlator Casimir ceilings VR, Herbst exponents αR, and
positive free-energy floors FR(r, T) ≥−1
Nτ ln VR (Theorem 4.1).
Row
N
R
Nτ
γ
κW floor
VR UB
αR LB
FR floor
1
3
F
2
1/200
1.140000
0.584796
0.855000
0.268246
2
3
A
2
1/200
1.140000
1.315790
0.380000
—
3
3
F
4
1/200
1.140000
1.169591
0.427500
—
4
4
F
4
1/200
1.520000
0.657895
0.760000
0.104677
5
4
Λ2
4
1/200
1.520000
0.877193
0.570000
0.032757
6
6
F
6
1/200
2.280000
0.438597
1.140000
0.137362
7
6
F
4
1/100
1.560000
0.427351
1.170000
0.212537
8
8
F
8
1/100
2.080000
0.480770
1.040000
0.091545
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
