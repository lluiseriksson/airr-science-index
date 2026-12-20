# Exact Non-Perturbative Bounds for Lattice Yang-Mills Rectangular Wilson Loops and Creutz Ratios: All-Coupling Reflection-Positivity Area Floors, Exact 2D SU(2) and SU(3) Benchmarks, and Isotropic 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/](https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/ARR-2026-7F4AQ1WAN58NQBDM-v1.pdf](https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/ARR-2026-7F4AQ1WAN58NQBDM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7F4AQ1WAN58NQBDM` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Wilson loop, Creutz ratio, reflection positivity, string tension, 2D SU(2) and SU(3) Yang-Mills, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.57/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731457](https://doi.org/10.5281/zenodo.24731457) · **ARK:** [ark:/77985/a1arr20267f4aq1wan58nqbdm.v1](https://n2t.net/ark:/77985/a1arr20267f4aq1wan58nqbdm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice Yang-Mills Rectangular Wilson Loops and Creutz Ratios: All-Coupling Reflection-Positivity Area Floors, Exact 2D SU(2) and SU(3) Benchmarks, and Isotropic 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-7F4AQ1WAN58NQBDM (v1). https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/ https://doi.org/10.5281/zenodo.24731457

```bibtex
@article{arr_2026_7f4aq1wan58nqbdm,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice Yang-Mills Rectangular Wilson Loops and Creutz Ratios: All-Coupling Reflection-Positivity Area Floors, Exact 2D SU(2) and SU(3) Benchmarks, and Isotropic 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7F4AQ1WAN58NQBDM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/},
  doi     = {10.5281/zenodo.24731457},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative bounds for rectangular Wilson loops W(R,T) and Creutz ratios chi(R,T) in SU(N) lattice Yang-Mills theory (N >= 2). First, at every coupling beta > 0 and in every dimension D >= 2 on periodic tori with even side lengths N_s, N_tau >= 4 (without requiring N_tau = N_s), gauge-invariant Osterwalder-Seiler transfer matrices and a spatial/temporal plaquette convexity argument prove strict positivity W(R,T) > 0, two-axis log-convexity, monotone effective potentials, the universal plaquette area floor W(R,T) >= P(beta)^{RT}, and the average Creutz ceiling (1/(RT)) sum chi(r,t) <= -ln P(beta). Second, on 2D tori T_L^2 we derive exact finite-torus SU(2) Wilson loops and Creutz ratios (with L >= 2 area log-convexity) and thermodynamic SU(3) Bars-Green string-tension saturation. Third, on 4D tori in the Bakry-Emery window kappa_QCD > 0, isotropic 6-plane averaging sharpens the squared Hilbert-Schmidt gradient ceiling by 4(R^2+T^2)/(R+T)^2 in [2,4) to (R+T)^2/(NV), yielding volume-independent variance bounds, Herbst concentration, and an explicit finite-volume Creutz-ratio tail bound. All 26 benchmark rows are certified at 140-digit precision, cross-checked by 4/4 pytest tests, and checked as discrete inequalities in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE YANG–MILLS
RECTANGULAR WILSON LOOPS AND CREUTZ RATIOS: ALL-COUPLING
REFLECTION-POSITIVITY AREA FLOORS, EXACT 2D SU(2) AND SU(3)
BENCHMARKS, AND ISOTROPIC 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, non-perturbative theorems for rectangular R×T
Wilson loops W(R, T) := ⟨1
N Re Tr U∂R⟩β and Creutz ratios χ(R, T) := −ln
( W (R,T )W (R−1,T −1)
W (R,T −1)W (R−1,T )
)
in
SU(N) lattice gauge theory (N ≥2). First, on any D-dimensional periodic torus Λ = TD−1
Ns
× TNτ
(D ≥2, Ns, Nτ ≥4 even) at arbitrary pure-gauge Wilson coupling β > 0, positivity of both the
vacuum transfer matrix T0 ⪰0 and the static quark–antiquark transfer matrix TR ⪰0 (along both
temporal and spatial axes) proves strict positivity W(R, T) > 0 (1 ≤R < Ns, 1 ≤T < Nτ),
discrete log-convexity W(R, T)2 ≤W(R, T −1)W(R, T + 1) for all 1 ≤T ≤Nτ −2 (including
W(R, 0) = 1), monotonicity of the effective static potential Veﬀ(R, T) := −ln(W(R, T)/W(R, T −
1)), the unconditional plaquette-area lower bound W(R, T) ≥max(W(R, 1)T , W(1, T)R) ≥P(β)RT
(P(β) := W(1, 1)), and the exact rectangle-averaged Creutz-ratio ceiling
1
RT
∑R
r=1
∑T
t=1 χ(r, t) ≤
−ln P(β). Second, on the 2D periodic torus T2
L (Atot = L2), exact Migdal–Rusakov disk–punctured-
torus character gluing yields the closed-form SU(N) finite-torus Wilson loop W SU(N)
2D
(R, T; β) =
1
NZnorm
∑
R1,R2 N R2
R1,fund
dR1
dR2 uRT
R1 uAtot−RT
R2
, exact SU(2) finite-volume Creutz ratios quantifying de-
viations below σSU(2)(β) = −ln(I2(β)/I1(β)), and exact thermodynamic area-law benchmarks
W SU(3)
2D
(R, T) = u3(β)RT evaluated via the Bars–Green 3 × 3 Toeplitz Bessel determinant. Third,
on the 4D torus T3
Ns × TNτ inside the Bakry–Émery window κQCD > 0, isotropic 6-plane averaging
sharpens the single-plane gradient ceiling ∥∇HSW R,T ∥2
HS ≤4(R2+T 2)
NV
by a factor 4(R2+T 2)
(R+T )2
∈[2, 4)
to ∥∇HSW
iso
R,T ∥2
HS ≤
(R+T )2
NV
, yielding V Var(W
iso
R,T ) ≤
(R+T )2
NκQCD , Herbst concentration with rate
ciso
R,T =
NκQCD
2(R+T )2 , and explicit finite-volume Creutz-ratio concentration bounds. All 26 benchmark
rows (Tables 1–3) are certified in 140-digit interval arithmetic (zero black-box special functions,
zero quadrature), cross-checked by four independent pytest tests, and have their exported discrete
inequalities and exact rational Bakry–Émery bounds formally verified in standalone zero-axiom
Lean 4.36.0.
1. Introduction
The rectangular R × T Wilson loop W(R, T) is the defining gauge-invariant probe of the static
quark–antiquark potential and confinement in lattice gauge theory [9]. Because perimeter and cor-
ner self-energies obscure the area-law coeﬀicient in ln W(R, T), Creutz [3] introduced the double-
ratio combination χ(R, T) := −ln
 W(R,T)W(R−1,T−1)
W(R,T−1)W(R−1,T)

, which cancels perimeter and corner terms
identically to isolate the string tension σ(β). Despite the foundational role of W(R, T) and χ(R, T),
self-contained, cluster-expansion-free derivations combining all-coupling reflection-positivity in-
equalities at finite Nτ, exact finite-torus 2D benchmarks for SU(2) and SU(3), and isotropic 6-plane
4D concentration bounds remain sparsely documented in certified form.
In this paper we prove three non-perturbative, cluster-expansion-free theorems:
(1) All-coupling reflection-positivity log-convexity, plaquette-area floor, and Creutz
ceiling (Theorem 2.1): On any D-dimensional periodic torus TD−1
Ns
× TNτ (D ≥2,
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
Ns, Nτ ≥4 even, N ≥2, β > 0), positivity of both the vacuum and static q¯q trans-
fer matrices (T0 ⪰0, TR ⪰0) [6, 8] yields W(R, T)2 ≤W(R, T −1)W(R, T + 1) down
to T = 1 (W(R, 0) = 1), monotonicity of Veﬀ(R, T), the plaquette-area lower bound
W(R, T) ≥max(W(R, 1)T , W(1, T)R) ≥P(β)RT , and the average Creutz-ratio ceiling
1
RT
PR
r=1
PT
t=1 χ(r, t) ≤−ln P(β).
(2) Exact 2D finite-torus SU(2) and thermodynamic SU(3) Wilson-loop benchmarks
(Theorem 3.1): Exact Migdal–Rusakov disk–punctured-torus gluing [5, 7] gives the exact
finite-torus formula for W SU(N)
2D
(R, T; β) (used in Table 1 and Figure 1(a) to quantify finite-
volume Creutz-ratio deviations below σSU(2)(β) on T2
L) and proves W SU(N)
2D
(R, T; β) →
ufund(β)RT as L →∞(evaluated for physical SU(3) via the Bars–Green 3 × 3 Toeplitz
Bessel determinant [2]).
(3) Isotropic 6-plane 4D Bakry–Émery concentration and Creutz confidence bounds
(Theorem 4.1): Inside the 4D Bakry–Émery window κQCD > 0 [1, 4], isotropic 6-plane
averaging improves the single-plane gradient ceiling 4(R2+T 2)
NV
by a factor 4(R2+T 2)
(R+T)2
∈[2, 4)
to ∥∇HSW
iso
R,T ∥2
HS ≤(R+T)2
NV
, yielding V Var(W
iso
R,T ) ≤(R+T)2
NκQCD , Herbst rate ciso
R,T =
NκQCD
2(R+T)2 ,
and explicit finite-volume Creutz-ratio deviation tails.
All 26 benchmark rows (Tables 1–3) are certified in true 140-digit interval arithmetic (mp.mp.dps
= mp.iv.dps = 140, zero black-box special functions, zero quadrature), cross-checked by four
independent pytest tests, and have their exported discrete inequalities and exact rational Bakry–
Émery bounds formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Reflection-Positivity Area Floors and Creutz Ceilings
Let Λ = TD−1
Ns
× TNτ (D ≥2, even side lengths Ns, Nτ ≥4, N ≥2) under the pure Wilson
measure dµβ(U) := Z−1
β e−SW (U) dµH(U) with action SW (U) := β P
p∈P(1 −1
N Re Tr Up) (β ≥0).
For any site x ∈Λ, distinct axes µ̸ = ν, and side lengths 1 ≤R < Nµ, 1 ≤T < Nν, let
∂R(x; µ, ν; R, T) denote the positively oriented rectangular boundary of size R × T starting at x
along +ˆµ then +ˆν, and define
WR,T (x, µ, ν; U) := 1
N Re Tr
U∂R(x;µ,ν;R,T)

∈[−1, 1],
W(R, T) :=

WR,T (0, 1, D; U)

β,
W(R, 0) := W(0, T) := W(0, 0) := 1,
P(β) := W(1, 1),
Veﬀ(R, T) := −ln
W(R, T)
W(R, T −1),
χ(R, T) := −ln
W(R, T) W(R −1, T −1)
W(R, T −1) W(R −1, T)

.
(1)
Theorem 2.1 (All-Coupling Log-Convexity, Plaquette-Area Floor, and Average Creutz Ceiling).
For every D ≥2, even Ns, Nτ ≥4, N ≥2, and every Wilson coupling β > 0:
(1) Strict positivity and finite-torus discrete log-convexity: For every 1 ≤R ≤Ns −1
and 1 ≤T ≤Nτ −1, W(R, T) > 0 strictly. Moreover, for every 1 ≤R ≤Ns −1 and
1 ≤T ≤Nτ −2,
W(R, T)2 ≤W(R, T −1) W(R, T + 1),
(2)
and hence Veﬀ(R, T) is non-increasing in T ∈{1, . . . , Nτ −1}: Veﬀ(R, 1) ≥Veﬀ(R, 2) ≥
· · · ≥Veﬀ(R, Nτ −1). By the same argument along spatial axis 1, W(R, T)2 ≤W(R −
1, T) W(R + 1, T) for all 1 ≤R ≤Ns −2 and 1 ≤T ≤Nτ −1.
(2) Unconditional plaquette-area lower bound: For every 1 ≤R ≤Ns −1 and 1 ≤T ≤
Nτ −1,
W(R, T) ≥max
W(R, 1)T , W(1, T)R
≥P(β)RT .
(3)


EXACT BOUNDS FOR LATTICE YANG–MILLS WILSON LOOPS AND CREUTZ RATIOS
3
In particular, taking Ns, Nτ →∞first (with infinite-volume plaquette P∞(β) := limNs,Nτ→∞P(β)
and Wilson loop W∞(R, T)), lim supR,T→∞
−1
RT ln W∞(R, T)

= −lim infR,T→∞
1
RT ln W∞(R, T) ≤
−ln P∞(β).
(3) Exact rectangle-averaged Creutz-ratio ceiling: For every 1 ≤R ≤Ns −1 and 1 ≤
T ≤Nτ −1,
1
RT
R
X
r=1
T
X
t=1
χ(r, t) = −1
RT ln W(R, T) ≤−ln P(β).
(4)
Proof. For part (1), fix 1 ≤R ≤Ns −1 and 1 ≤T ≤Nτ −1. Integrating over all temporal links
UD(⃗x, t) between adjacent time slices in the gauge-invariant Osterwalder–Seiler transfer-matrix
formalism [6, 8] yields two compact, self-adjoint, positive semi-definite transfer matrices: T0 ⪰
0 on the neutral vacuum slice Hilbert space H0 (eigenvalues {λ0,n} ⊂[0, ∞)) and TR ⪰0 on
the static quark–antiquark Hilbert space HR carrying fundamental/anti-fundamental color charges
at⃗0 and Rˆ1 (eigenvalues {µR,α} ⊂[0, ∞)), because every inter-slice Wilson plaquette weight
exp( β
N Re Tr Up) = P
ρ cρ(β)χρ(Up) has strictly positive character coeﬀicients cρ(β) > 0 for β > 0.
Writing ΨR : H0 →HR for multiplication by the R-link spatial string SR := QR−1
j=0 U1(jˆ1, 0) ∈
SU(N) (satisfying Ψ†
RΨR = Tr(S†
RSR)I = NI), the spectral representation gives (with 00 := 1)
W(R, T) = TrH0
T Nτ−T
0
Ψ†
R T T
R ΨR

N TrH0(T Nτ
0
)
=
1
NZβ
X
n,α
w(R)
n,α λNτ−T
0,n
µT
R,α,
w(R)
n,α :=


⟨α|ΨR|n⟩


2 ≥0.
(5)
Notice that (5) evaluates to
1
NZβ TrH0(T Nτ
0
· NI) = 1 = W(R, 0) at T = 0, and an identical non-
negative spectral representation holds along spatial axis 1 (with R and T interchanged and Nτ
replaced by Ns). To prove strict positivity W(R, T) > 0 for all β > 0 and all even Ns, Nτ ≥4
(including D ≥3 with Nτ̸ = Ns), partition P = Psp ⊔Ptmp into spatial plaquettes (containing
no temporal links) and temporal plaquettes (containing two temporal links along axis D, with
|Ptmp| = (D −1)V ), and define g(s) :=
R
dµH(U) exp( β
N
P
p∈Psp Re Tr Up + s
N
P
p∈Ptmp Re Tr Up)
for s ∈[0, β].
Because every p ∈Ptmp contains two distinct temporal links (Ns ≥4) that
do not appear in Psp, Haar integration over temporal links gives g′(0) = 0; strict convexity
g′′(s) =
R
( 1
N
P
p∈Ptmp Re Tr Up)2 exp(· · · ) dµH(U) > 0 for all s ≥0 then gives g′(β) > 0. Since
the symmetries of TD−1
Ns
× TNτ act transitively on Ptmp, we have g′(β) = |Ptmp| g(β) P(β) > 0,
proving P(β) = W(1, 1) > 0 for every β > 0, D ≥2, and even Ns, Nτ ≥4. If W(R, T) = 0
for some 1 ≤R ≤Ns −1 and 1 ≤T ≤Nτ −1, then every non-negative summand in (5) must
vanish, forcing w(R)
n,αλ0,nµR,α = 0 for all (n, α) and therefore W(R, 1) = 0; applying the identical
spectral representation along spatial axis 1 then forces W(1, 1) = P(β) = 0, a contradiction. Thus
W(R, T) > 0 strictly for all 1 ≤R ≤Ns −1, 1 ≤T ≤Nτ −1, and β > 0. For every 1 ≤T ≤Nτ −2,
Cauchy–Schwarz on (5) gives
W(R, T) =
1
NZβ
X
n,α
q
w(R)
n,α λ
Nτ −T +1
2
0,n
µ
T −1
2
R,α
q
w(R)
n,α λ
Nτ −T −1
2
0,n
µ
T +1
2
R,α

≤
p
W(R, T −1) W(R, T + 1),
proving (2). Dividing by W(R, T −1)W(R, T) > 0 gives
W(R,T)
W(R,T−1) ≤W(R,T+1)
W(R,T) , so Veﬀ(R, T) is non-
increasing in T. Applying the same argument along axis 1 yields W(R, T)2 ≤W(R −1, T)W(R +
1, T) for 1 ≤R ≤Ns −2.
For part (2), telescoping W(R,1)
1
≤W(R,2)
W(R,1) ≤· · · ≤
W(R,T)
W(R,T−1) yields W(R, T) ≥W(R, 1)T . Simi-
larly, telescoping log-convexity along axis 1 gives W(R, T) ≥W(1, T)R and W(R, 1) ≥W(1, 1)R =
P(β)R (without requiring Nτ = Ns), proving (3).


4
LLUÍS ERIKSSON
For part (3), expanding the telescoping double sum with W(r, 0) = W(0, t) = 1 gives
R
X
r=1
T
X
t=1
χ(r, t) =
R
X
r=1
T
X
t=1
−ln W(r, t)+ln W(r−1, t)+ln W(r, t−1)−ln W(r−1, t−1)

= −ln W(R, T),
and dividing by RT and applying (3) proves (4).
□
3. Exact 2D Finite-Torus SU(2) and Thermodynamic SU(3) Benchmarks
On the 2D periodic torus T2
L of total area Atot = L2 (L ≥2), the Migdal–Rusakov character
expansion [5, 7] expresses the Boltzmann weights of a disk D2 of area A (Euler characteristic
+1) and a punctured torus T2 \ D2 of area B (Euler characteristic −1) with boundary holonomy
W ∈SU(N) as
Zdisk(A; W) = cA
1
X
R
dR uR(β)A χR(W),
Zptorus(B; W −1) = cB
1
X
R
1
dR
uR(β)B χR(W),
(6)
where uR(β) := cR(β)/(dRc1(β)) ∈(0, 1] (u1 = 1). For SU(2), uk/2(β) = Ik+1(β)/I1(β) (k ∈Z≥0,
dk/2 = k + 1). For SU(3), u3(β) obeys the Bars–Green Toeplitz Bessel determinant identity [2]
ZSU(3)(3x) =
∞
X
n=−∞
det

I|j−k+n|(x)

1≤j,k≤3,
u3(β) = d
dβ ln ZSU(3)(β) =
d
dx

ZSU(3)(3x)

3 ZSU(3)(3x)


x=β/3
.
(7)
Theorem 3.1 (Exact 2D Finite-Torus SU(N) Wilson Loops and Thermodynamic Area Law). On
the 2D periodic torus T2
L (Atot = L2, 1 ≤R, T < L) at any Wilson coupling β > 0:
(1) Exact finite-torus SU(N) Wilson loop (N ≥2): Writing A := RT and Znorm :=
P
R uR(β)Atot,
W SU(N)
2D
(R, T; β) =
1
N Znorm
X
R1,R2
NR2
R1,fund
dR1
dR2
uR1(β)A uR2(β)Atot−A,
(8)
which depends on (R, T) solely through the enclosed area A = RT and equals 1 at A = 0.
(2) Exact finite-torus SU(2) closed form: Setting uk := Ik+1(β)/I1(β) (k ≥0, u0 = 1),
W SU(2)
2D
(R, T; β) =
1
2Znorm
∞
X
k=0
k + 1
k + 2 uA
k uAtot−A
k+1
+ k + 2
k + 1 uA
k+1 uAtot−A
k

,
(9)
with exact single-plaquette expectation P SU(2)
2D
(β; L) = W SU(2)
2D
(1, 1; β) and W SU(2)
2D
(R, T; β) ≥
P SU(2)
2D
(β; L)RT for every L ≥2 and 1 ≤R, T < L.
(3) Exact thermodynamic area law and Creutz saturation (L →∞): For every N ≥2,
β > 0, and fixed R, T ≥1,
lim
L→∞W SU(N)
2D
(R, T; β) = ufund(β)RT = e−σSU(N)(β) RT ,
lim
L→∞χSU(N)
2D
(R, T; β) = σSU(N)(β) := −ln ufund(β),
(10)
where for physical SU(3), u3(β) is given by (7).
Proof. For part (1), cutting T2
L along the embedded rectangle ∂R separates it into a disk of area
A = RT and a punctured torus of area Atot −A. Integrating Zdisk(A; W)Zptorus(Atot −A; W −1)
against 1
N Re Tr W =
1
2N (χfund(W)+χfund(W)) and using charge-conjugation invariance (uR = uR,
dR = dR) plus Schur orthogonality
R
dW χR1(W)χfund(W)χR2(W) = NR2
R1,fund ∈{0, 1} yields (8).
At A = 0, for every R2 we have P
R1 NR2
R1,funddR1 = P
R1 NR1
R2,funddR1 = NdR2, so the sum equals
NZnorm and W2D(0) = 1.


EXACT BOUNDS FOR LATTICE YANG–MILLS WILSON LOOPS AND CREUTZ RATIOS
5
For part (2), the SU(2) Clebsch–Gordan rule j⊗1
2 = (j+ 1
2)⊕(j−1
2) selects precisely the adjacent
pairs (R1, R2) = (k/2, (k + 1)/2) and ((k + 1)/2, k/2) with dimensions k + 1 and k + 2 (k ∈Z≥0),
directly yielding (9).
Moreover, for any L ≥2 (even or odd), (9) is a strictly positive linear
combination of (uR1/uR2)A with W SU(2)
2D
(0) = 1, so Cauchy–Schwarz gives discrete log-convexity in
A (W(A)2 ≤W(A −1)W(A + 1)) and telescoping yields W SU(2)
2D
(R, T; β) ≥W SU(2)
2D
(1, 1; β)RT =
P SU(2)
2D
(β; L)RT .
For part (3), evaluating exp( β
N Re Tr U) = P
R cR(β)χR(U) at U = I yields P
R d2
RuR(β) =
eβ/c1(β) < ∞, so umax := maxR̸=1 uR(β) < 1 and Znorm →1 as Atot = L2 →∞. In (8), every
term with R2̸ = 1 satisfies dR1 ≤NdR2 (by Pieri’s rule) and #{R1 : NR2
R1,fund = 1} ≤N, so all
R2̸ = 1 terms are bounded by NuAtot−A−1
max
P
R2̸=1 uR2(β) →0. The unique surviving term R2 = 1
forces R1 = fund (dR1 = N, dR2 = 1, ufund = ufund), proving (10).
□
4. Isotropic 6-Plane 4D Bakry–Émery Concentration and Creutz Bounds
On the 4D periodic torus Λ = T3
Ns × TNτ with even side lengths Ns, Nτ ≥4 (V = N3
s Nτ,
|E| = 4V ), consider dµdyn(U) := Z−1e−SW (U)(det D(U))Nf dµH(U) (γ := β/N2 ≥0, Nf ∈Z≥0,
staggered Dirac mass m > 0) with Bakry–Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(11)
For 1 ≤R, T < min(Ns, Nτ), define the single-plane and isotropic 6-plane translation-averaged
Wilson-loop estimators:
W R,T (U) := 1
V
X
x∈Λ
WR,T (x, 1, 4; U),
W
iso
R,T (U) :=
1
12V
X
1≤µ,ν≤4
µ̸=ν
X
x∈Λ
WR,T (x, µ, ν; U).
(12)
On the symmetric 4D torus (Nτ = Ns), define Wdyn(R, T) := Eµdyn[WR,T (0, 1, 4; U)] = Eµdyn[W
iso
R,T ] =
Eµdyn[W R,T ] (agreeing with W(R, T) when Nf = 0).
Theorem 4.1 (Isotropic 6-Plane 4D Bakry–Émery Concentration and Creutz Confidence Bound).
Assume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ≥0, m > 0). Then µdyn
satisfies LSI(κQCD), and for every 1 ≤R, T < min(Ns, Nτ), every U ∈SU(N)|E|, and every u > 0:
(1) Single-plane vs. isotropic 6-plane Hilbert–Schmidt gradient ceilings:


∇HSW R,T (U)


2
HS ≤4(R2 + T 2)
NV
,


∇HSW
iso
R,T (U)


2
HS ≤(R + T)2
NV
,
(13)
so isotropic 6-plane averaging sharpens the squared gradient ceiling by the exact geometric
factor 4(R2+T 2)
(R+T)2
∈[2, 4) (2× for squares R = T, approaching 4× for elongated loops R ≫T).
(2) Variance ceilings and Herbst sub-Gaussian concentration: Setting ciso
R,T :=
NκQCD
2(R+T)2 ,
V Varµdyn
W
iso
R,T

≤(R + T)2
NκQCD
,
(14)
µdyn


W
iso
R,T −EW
iso
R,T


 ≥u

≤2 exp
−ciso
R,T V u2
,
(15)
with analogous bounds for W R,T replacing (R + T)2 by 4(R2 + T 2).
(3) Finite-volume Creutz-ratio concentration (symmetric torus Nτ = Ns): For 2 ≤
R, T < Ns, assume Wmin := min{Wdyn(R, T), Wdyn(R −1, T), Wdyn(R, T −1), Wdyn(R −
1, T −1)} > 0 (which holds unconditionally for pure Yang–Mills Nf = 0 by Theorem 2.1(1)),


6
LLUÍS ERIKSSON
let χdyn(R, T) := −ln Wdyn(R,T)Wdyn(R−1,T−1)
Wdyn(R,T−1)Wdyn(R−1,T), and define bχiso(R, T) := −ln
W iso
R,T W iso
R−1,T −1
W iso
R,T −1W iso
R−1,T
on the event E+ := {min(r,t)∈{R−1,R}×{T−1,T} W
iso
r,t > 0}. For any δ ∈(0, 1), setting η :=
1 −e−δ/4 ∈(0, 1),
µdyn

Ec
+ ∪
E+ ∩


bχiso(R, T) −χdyn(R, T)


 ≥δ
	
≤8 exp

−NκQCD
2(R + T)2 V η2W 2
min

.
(16)
Proof. Because Ns, Nτ ≥4, RicHS = N
2 I, | HessHS SW (η, η)| ≤24γN∥η∥2
HS, and for Nf ≥1 setting
H := D†D ⪰m2I and G−:= DhopH−1 gives ∥G−∥op ≤
1
2m, ∥D−1∥op ≤m−1, ∥D′∥2
HS = 1
2∥η∥2
HS,
∥D′′∥1 ≤∥η∥2
HS, and Tr(mH−1D′′) = 0, establishing LSI(κQCD) by Bakry–Émery [1].
For part (1), since R, T < min(Ns, Nτ), no rectangular loop repeats any link. For any single
loop WR,T containing link e = (x, µ) once, differentiating along Ue(s) = esηeUe yields
d
dsWR,T =
± 1
N Re Tr(ηeVloop) with unitary Vloop ∈SU(N), so ∥∇eWR,T ∥HS = 1
N ∥Πsu(N)(Vloop)∥HS ≤1
N ∥Vloop∥HS =
1
√
N . In W R,T (U), each direction-1 link belongs to exactly 2R loops (as one of R bottom or R top
links), each direction-4 link belongs to exactly 2T loops, and direction-2, 3 links appear in 0 loops.
By the triangle inequality, ∥∇eW R,T ∥HS ≤
2R
V
√
N on all V direction-1 links and ≤
2T
V
√
N on all V
direction-4 links; summing squared norms over all 4V links yields ∥∇HSW R,T ∥2
HS ≤4(R2+T 2)
NV
. In
W
iso
R,T (U), each link e = (x, µ) participates in 3 orthogonal planes {(µ, ν) : ν̸ = µ}; within each
plane it appears in 2R loops of orientation (µ, ν) and 2T loops of orientation (ν, µ), for a total of
6(R+T) loops out of 12V . Thus ∥∇eW
iso
R,T ∥HS ≤6(R+T)
12V
√
N =
R+T
2V
√
N on every link, and summing over
all 4V links proves (13).
Part (2) follows immediately from Poincaré’s inequality and Herbst’s sub-Gaussian concentration
bound [4] under LSI(κQCD).
For part (3), on the good event G := T
(r,t)∈{R−1,R}×{T−1,T}{|W
iso
r,t −Wdyn(r, t)| < ηWmin}, every
corner satisfies W
iso
r,t/Wdyn(r, t) ∈(1−η, 1+η) ⊂(e−δ/4, eδ/4) (using 1+η = 2−e−δ/4 ≤eδ/4 for all
δ > 0). Hence G ⊂E+ (all four factors are strictly positive) and | ln(W
iso
r,t/Wdyn(r, t))| < δ/4 on G,
yielding |bχiso(R, T) −χdyn(R, T)| < δ. Applying a union bound to µdyn(Gc) over the four corners
using (15) and monotonicity ciso
r,t ≥ciso
R,T yields (16).
□
5. Certified 140-Digit Benchmarks, Lean 4 Verification, and Cross-Checks
All 26 discrete benchmark rows (Tables 1–3) are certified by certify_wilson_loops.py in
true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) using convergent power series
with explicit rigorous geometric/factorial remainder tails for In(x), the Bars–Green determinant
sum (7), and −ln(·) via binary scaling plus the atanh series (zero black-box special functions,
zero quadrature), with exact rational arithmetic for Table 3. The standalone zero-import, zero-
axiom Lean 4.36.0 file WilsonLoopCerts.lean passes lean -DwarningAsError=true with zero
warnings and zero axioms across 6 theorems proved strictly by rfl. Four independent pytest
tests pass: (1) direct 2D SU(2) 4 × 4 Metropolis Monte Carlo at β = 4 verifying W(2, 2) and P 4;
(2) 25,000-sample Haar SU(3) importance-sampling cross-check of (7); (3) 4D SU(3) (34 lattice)
central finite-difference verification of both single-plane and isotropic 6-plane link gradient ceilings
in (13); and (4) independent 100-digit recomputation of all 26 rows using mp.besseli and mp.log.
Artifacts are archived at https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/.
6. Limitations and Scope
We record four clear scope boundaries:


EXACT BOUNDS FOR LATTICE YANG–MILLS WILSON LOOPS AND CREUTZ RATIOS
7
Table 1. Certified 140-digit exact 2D SU(2) finite-torus (T2
L) rectangular Wilson
loops W(R, T), plaquette-area lower bounds P(β)RT (Theorem 2.1), exact finite-
volume Creutz ratios χ(R, T), and infinite-volume string tensions σSU(2)(β) (Theo-
rem 3.1).
β
L
R × T
W (R, T ) interval
P (β)RT interval
χ(R, T ) interval
σSU(2)(β) interval
2
4
2 × 2
[0.035204, 0.035205]
[0.035193, 0.035194]
[0.836433, 0.836434]
[0.836723, 0.836724]
3
4
2 × 2
[0.104302, 0.104303]
[0.104046, 0.104047]
[0.563543, 0.563544]
[0.565768, 0.565769]
4
4
2 × 2
[0.188994, 0.188995]
[0.187668, 0.187669]
[0.412371, 0.412372]
[0.418478, 0.418479]
6
4
2 × 2
[0.345311, 0.345312]
[0.339549, 0.339550]
[0.257020, 0.257021]
[0.270856, 0.270857]
4
6
2 × 2
[0.187512, 0.187513]
[0.187511, 0.187512]
[0.418477, 0.418478]
[0.418478, 0.418479]
6
6
2 × 2
[0.338465, 0.338466]
[0.338439, 0.338440]
[0.270793, 0.270794]
[0.270856, 0.270857]
4
6
2 × 3
[0.081198, 0.081199]
[0.081197, 0.081198]
[0.418470, 0.418471]
[0.418478, 0.418479]
6
6
2 × 3
[0.196950, 0.196951]
[0.196888, 0.196889]
[0.270640, 0.270641]
[0.270856, 0.270857]
6
6
3 × 3
[0.087523, 0.087524]
[0.087363, 0.087364]
[0.269574, 0.269575]
[0.270856, 0.270857]
8
6
3 × 3
[0.167294, 0.167295]
[0.166280, 0.166281]
[0.195721, 0.195722]
[0.199366, 0.199367]
Table 2. Certified 140-digit exact 2D SU(3) infinite-volume rectangular Wilson
loops W SU(3)
2D
(R, T) = u3(β)RT and string tensions σSU(3)(β) = −ln u3(β) via the
Bars–Green 3 × 3 Toeplitz Bessel determinant (7).
β
R × T
u3(β) interval
σSU(3)(β) interval
W SU(3)
2D
(R, T) interval
2
1 × 2
[0.128627, 0.128628]
[2.050832, 2.050833]
[0.016545, 0.016546]
3
2 × 2
[0.203075, 0.203076]
[1.594179, 1.594180]
[0.001700, 0.001701]
4
2 × 2
[0.279619, 0.279620]
[1.274326, 1.274327]
[0.006113, 0.006114]
6
2 × 2
[0.422531, 0.422532]
[0.861490, 0.861491]
[0.031874, 0.031875]
6
2 × 3
[0.422531, 0.422532]
[0.861490, 0.861491]
[0.005690, 0.005691]
6
3 × 3
[0.422531, 0.422532]
[0.861490, 0.861491]
[0.000429, 0.000430]
9
2 × 2
[0.580375, 0.580376]
[0.544079, 0.544080]
[0.113458, 0.113459]
9
3 × 3
[0.580375, 0.580376]
[0.544079, 0.544080]
[0.007471, 0.007472]
Table 3. Certified 4D Bakry–Émery variance ceilings V Var(W
iso
R,T ) ≤(R+T)2
Nκ
(↑)
vs. single-plane V Var(W R,T ) ≤
4(R2+T 2)
Nκ
(↑) and isotropic Herbst rates ciso
R,T =
Nκ
2(R+T)2 (↓) from Theorem 4.1 (note 20/9 ≈2.22× gain on 2 × 4).
N
Nf
m
γ
R × T
κ (↓)
V Var(W iso) (↑)
V Var(W) (↑)
ciso
R,T (↓)
3
0
—
1/100
1 × 1
0.780000
1.709402
3.418804
0.292500
3
0
—
1/100
2 × 2
0.780000
6.837607
13.675214
0.073125
3
0
—
1/100
2 × 4
0.780000
15.384616
34.188035
0.032500
3
0
—
1/100
3 × 3
0.780000
15.384616
30.769231
0.032500
3
0
—
1/60
2 × 2
0.300000
17.777778
35.555556
0.028125
4
0
—
1/100
2 × 2
1.040000
3.846154
7.692308
0.130000
3
2
3
1/100
2 × 2
0.335555
15.894040
31.788080
0.031458
3
2
4
1/100
2 × 2
0.467500
11.408200
22.816400
0.043828
(1) Strong-coupling 4D Bakry–Émery window: Theorem 4.1 requires κQCD > 0 (γ < 1/48 in
pure Yang–Mills), lying deep in strong coupling outside the 4D continuum scaling regime.
(2) Dimensionality of exact closed forms: Theorem 3.1 exploits exact 2D surface gluing; 4D
Wilson loops have no closed-form character factorization.
(3) Signal-to-noise vs. variance bounds: Theorem 4.1(3)’s Creutz confidence bound (16) de-
pends on W 2
min, which decays exponentially with area RT in the confined phase, reflecting
the intrinsic lattice signal-to-noise problem for large Wilson loops.


8
LLUÍS ERIKSSON
β
χ(R, T)
2
3
4
5
6
7
8
0.1
0.3
0.5
0.7
0.9
σSU(2)(β) (L = ∞)
χ(2, 2) (L = 6)
χ(3, 3) (L = 6)
χ(2, 2) (L = 4)
(a) 2D SU(2) finite-torus Creutz ratios
R + T
V Var ceiling
2
3
4
5
6
7
8
0
10
20
30
40
50
60
Single-plane (R = 1)
Single-plane (R = T )
Isotropic 6-plane
(b) 4D SU(3) (γ = 1/100) variance ceilings
Figure 1. Exact 2D SU(2) Creutz ratios and 4D isotropic vs. single-plane Wilson-
loop variance ceilings.
(a) Exact finite-torus Creutz ratios χ(R, T) on T2
L (L =
4, 6) compared with the infinite-volume string tension σSU(2)(β) = −ln(I2(β)/I1(β))
(Theorem 3.1). (b) Certified 4D SU(3) pure-YM (γ = 1/100) variance ceilings V Var
vs. half-perimeter R + T (Theorem 4.1), illustrating the 2×–4× variance reduction
of isotropic 6-plane averaging (dots mark Table 3 benchmarks).
(4) Scope of Lean 4 verification: WilsonLoopCerts.lean formally verifies all 26 discrete interval
inequalities and exact rational Bakry–Émery bounds in Tables 1–3; the analytical proofs of
Theorems 2.1–4.1 are verified by human inspection and four independent pytest tests.
Within these rigorous boundaries, Theorems 2.1–4.1 deliver all-coupling reflection-positivity
plaquette-area floors and Creutz ceilings, exact 2D SU(2) and SU(3) benchmarks, and isotropic
6-plane 4D Bakry–Émery concentration bounds.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX, volume 1123
of Lecture Notes in Math., pages 177–206. Springer, 1985.
[2] Itzhak Bars and Frederic Green. Complete integration of U(N) lattice gauge theory in a large-N limit. Phys. Rev.
D, 20(12):3311–3330, 1979.
[3] Michael Creutz. Monte Carlo study of quantized SU(2) gauge theory. Phys. Rev. D, 21(8):2308–2315, 1980.
[4] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, Providence, RI, 2001.
[5] Alexander A. Migdal. Recursion equations in gauge field theories. Sov. Phys. JETP, 42(3):413–418, 1975.
[6] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Ann. Phys., 110(2):440–471, 1978.
[7] Boris Ye. Rusakov. Loop averages and partition functions in U(N) gauge theory on two-dimensional manifolds.
Mod. Phys. Lett. A, 5(9):693–703, 1990.
[8] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical Mechanics,
volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.
[9] Kenneth G. Wilson. Confinement of quarks. Phys. Rev. D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-7F4AQ1WAN58NQBDM/
