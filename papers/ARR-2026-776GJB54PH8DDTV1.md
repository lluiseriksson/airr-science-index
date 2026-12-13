# Exact Non-Perturbative Bounds for Axial U(1)_A Symmetry Breaking and Restoration in SU(N) Lattice QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/](https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/ARR-2026-776GJB54PH8DDTV1-v1.pdf](https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/ARR-2026-776GJB54PH8DDTV1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-776GJB54PH8DDTV1` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** axial U(1)_A anomaly, chiral susceptibility, pion-delta splitting, staggered fermions, Chebyshev recurrence, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.67/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24670973](https://doi.org/10.5281/zenodo.24670973) · **ARK:** [ark:/77985/a1arr2026776gjb54ph8ddtv1.v1](https://n2t.net/ark:/77985/a1arr2026776gjb54ph8ddtv1.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Axial U(1)_A Symmetry Breaking and Restoration in SU(N) Lattice QCD. AIRR.SCIENCE, ARR-2026-776GJB54PH8DDTV1 (v1). https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/ https://doi.org/10.5281/zenodo.24670973

```bibtex
@article{arr_2026_776gjb54ph8ddtv1,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Axial U(1)_A Symmetry Breaking and Restoration in SU(N) Lattice QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-776GJB54PH8DDTV1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/},
  doi     = {10.5281/zenodo.24670973},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the axial U(1)_A susceptibility difference Delta_{U(1)_A} = chi_pi - chi_delta in SU(N) lattice QCD (N >= 2) with staggered quarks on even periodic tori: (1) all-coupling spectral/differential identity Delta = (2m^2/(NV)) Tr((D^dag D)^{-2}) = -m d/dm(Sigma/m) > 0, universal ensemble no-go bound <Delta> >= 2<Sigma>^2, and O(m^2) spectral-gap restoration ceiling; (2) exact 1D SU(2) dynamical N_f=1 Chebyshev closed form proving non-commuting limits (8/15) N_tau(N_tau^2+2) m^2 -> 0 vs thermodynamic 1/m divergence; and (3) full dynamical 4D QCD Bakry-Emery gradient bound 3125/(1458 N V m^6), volume-uniform variance and plaquette-covariance ceilings, and Herbst sub-Gaussian concentration at rate c_A = 729 N m^6 kappa_QCD / 3125. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR AXIAL U(1)A SYMMETRY
BREAKING AND RESTORATION IN SU(N) LATTICE QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the axial
U(1)A susceptibility difference ∆U(1)A(U; m) := χπ(U; m) −χδ(U; m) in SU(N) lattice QCD (N ≥
2) with staggered quarks on even periodic tori Λ = TNτ ×Td−1
Ns . First (Theorem 2.1), at every gauge
coupling β ≥0, bare quark mass m > 0, and configuration U ∈SU(N)|E|, we establish the exact
spectral and differential identity ∆U(1)A(U; m) = 2m2
NV Tr((D†
stDst)−2) = −m∂m(¯Σ(U; m)/m) > 0,
the universal pointwise envelope max(
2m2
(m2+d2)2 , 2¯Σ(U; m)2) ≤∆U(1)A(U; m) ≤
2
m2 , the uncondi-
tional ensemble inequality ⟨∆U(1)A⟩µ ≥2⟨¯Σ⟩2
µ (proving that spontaneous chiral symmetry breaking
forbids U(1)A restoration while U(1)A restoration forces ⟨¯Σ⟩→0), and the spectral-gap restoration
ceiling ∆U(1)A(U; m) ≤
2m2
(m2+λ2
0)2 = O(m2) whenever λmin(U) ≥λ0 > 0. Second (Theorem 3.1), in
dynamical Nf = 1 one-dimensional SU(2) staggered QCD (Nτ ≥2 even), Weyl integration evalu-
ates ⟨∆U(1)A⟩(1D)
dyn (m, Nτ) in exact rational Chebyshev form, proving that the two non-commuting
limits obey ⟨∆U(1)A⟩(1D)
dyn
=
8
15Nτ(N 2
τ + 2)m2 + O(m4) →0 as m →0+ at fixed Nτ, whereas
limNτ →∞⟨∆U(1)A⟩(1D)
dyn =
1+2m2
m(1+m2)3/2 ∼
1
m →∞as m →0+. Third (Theorem 4.1), in full dynami-
cal 4D SU(N) lattice QCD inside the Bakry–Émery window κQCD = N( 1
2 −24γ)−∑Nf
f=1
mf +1
2m2
f
> 0
(γ = β/N 2), we prove the exact pointwise gradient bound ∥∇∆U(1)A(U; m)∥2
HS ≤
3125
1458NV m6 ,
volume-uniform variance and plaquette-covariance ceilings V Var(∆U(1)A) ≤
3125
1458Nm6κQCD and
V | Cov(∆U(1)A, ¯Pg)| ≤
25
√
10
27Nm3κQCD , and Herbst sub-Gaussian concentration at per-site rate cA =
729Nm6κQCD
3125
(exponent −cAV t2). Analytic proofs appear in Sections 2–4; 22 discrete benchmark
rows are certified in 140-digit mpmath.iv interval arithmetic (exact Chebyshev recurrence, zero
black-box special functions, zero quadrature) and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
The fate of the anomalous axial U(1)A symmetry of QCD [8, 3] across the finite-temperature
chiral crossover controls the universality class of the two-flavor chiral phase transition [7] and
remains a central focus of non-perturbative lattice QCD [4, 1]. The standard lattice probe of U(1)A
breaking is the susceptibility difference ∆U(1)A := χπ −χδ between the isovector pseudoscalar (π)
and connected isovector scalar (δ/a0) channels, which vanishes identically if U(1)A symmetry is
effectively restored.
While spectral-density arguments connect ∆U(1)A to near-zero Dirac eigenvalues [1], exact finite-
cutoff, cluster-expansion-free inequalities relating ∆U(1)A directly to the chiral condensate, exact
dynamical one-dimensional models exhibiting the non-commuting m →0+ vs. Nτ →∞order of
limits, and full dynamical 4D non-perturbative concentration bounds on ∆U(1)A have not been
assembled in a unified theorem framework. In this paper we prove three such theorems:
(1) All-coupling spectral identity, chiral lower bound, and gap restoration (Theo-
rem 2.1): For staggered quarks [5] at every β ≥0, N ≥2, and m > 0, ∆U(1)A(U; m) =
2m2
NV Tr((D†
stDst)−2) = −m∂m(¯Σ/m) obeys the unconditional bound ⟨∆U(1)A⟩µ ≥2⟨¯Σ⟩2
µ and
the O(m2) spectral-gap restoration ceiling ∆U(1)A ≤
2m2
(m2+λ2
0)2 .
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact 1D SU(2) dynamical U(1)A susceptibility and order of limits (Theorem 3.1):
Evaluating the Nf = 1 staggered SU(2) Haar integral in closed Chebyshev form reveals exact
O(m2) finite-Nτ restoration contrasted with 1/m thermodynamic-limit divergence.
(3) Full dynamical 4D QCD Bakry–Émery U(1)A concentration (Theorem 4.1): Com-
bining LSI(κQCD) [2, 6] with the sharp spectral norm supλ≥0
λ
(m2+λ2)3 =
25
√
5
216m5 yields exact
O(N−2m−6) variance, O(N−2m−3) plaquette-covariance, and Herbst sub-Gaussian concen-
tration bounds for ∆U(1)A.
2. All-Coupling Staggered U(1)A Spectral Representation and Envelopes
Let Λ = TNτ × Td−1
Ns
(d ≥1, Nτ, Ns ≥2 even, V = |Λ| = NτNd−1
s
, |E| = dV ) carry gauge links
U = (Ue)e∈E ∈SU(N)|E| (N ≥2) with product normalized Haar measure dU and Wilson action [9]
SW (U) = β P
p∈P (1 −1
N Re Tr Up) over unoriented plaquettes p = (x; µν) (1 ≤µ < ν ≤d). For
bare quark mass m > 0, the staggered Dirac operator Dst(U; m) := mI+̸ Dst(U) on CNV is given
by
(1)
̸
Dst(U)ψ

(x) := 1
2
d
X
µ=1
ηµ(x)

Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)

,
ηµ(x) := (−1)
∑
ν<µ xν.
The Hermitian operator H(U) := −i̸ Dst(U) anticommutes with the staggered chiral sign ϵ(x) :=
(−1)
∑d
ν=1 xν (ϵ2 = I, Tr ϵ = 0 on even Λ), so its eigenvalues occur in exact ±λj(U) pairs (j =
1, . . . , NV/2, λj(U) ≥0), whence det Dst(U; m) = QNV/2
j=1 (m2 + λ2
j) ≥mNV > 0. By the triangle
inequality on (1), ∥H(U)∥op ≤
1
2
Pd
µ=1(1 + 1) = d, so 0 ≤λj(U) ≤d for every j and every
U ∈SU(N)|E|.
Define the configuration-level chiral condensate ¯Σ, connected isovector pseudoscalar (π) and
scalar (δ) susceptibilities, and axial U(1)A susceptibility difference:
¯Σ(U; m) :=
1
NV Tr
Dst(U; m)−1
,
χπ(U; m) :=
1
NV Tr
Dst(U; m)†Dst(U; m)
−1
,
χδ(U; m) := −1
NV Tr
Dst(U; m)−2
,
∆U(1)A(U; m) := χπ(U; m) −χδ(U; m).
(2)
Theorem 2.1 (All-Coupling U(1)A Spectral Identity, Chiral Lower Bound, and Gap Restoration).
For every d ≥1, even periodic torus Λ, N ≥2, m > 0, and U ∈SU(N)|E|:
(1) Exact spectral and differential representation:
(3)
∆U(1)A(U; m) = 2m2
NV Tr
D†
stDst
−2
= 4m2
NV
NV/2
X
j=1
1
m2 + λj(U)22 = −m ∂
∂m
 ¯Σ(U; m)
m

> 0.
(2) Universal pointwise envelope and ensemble chiral no-go bound:
(4)
max

2m2
(m2 + d2)2 , 2 ¯Σ(U; m)2

≤∆U(1)A(U; m) ≤2
m2 .
Consequently, for any probability measure µ on SU(N)|E| (including quenched and full
dynamical Nf-flavor lattice QCD at every β ≥0),
(5)
⟨∆U(1)A(U; m)⟩µ ≥2⟨¯Σ(U; m)2⟩µ ≥2⟨¯Σ(U; m)⟩2
µ.
(3) Spectral-gap U(1)A restoration law: If λmin(U) := minj λj(U) ≥λ0 > 0, then
(6)
∆U(1)A(U; m) ≤
2m2
(m2 + λ2
0)2 ≤2
λ4
0
m2.


AXIAL U(1)A SYMMETRY BREAKING AND RESTORATION BOUNDS
3
Proof. Because Dst = mI + iH has conjugate eigenvalue pairs m ± iλj (j = 1, . . . , NV/2),
¯Σ(U; m) = 2m
NV
NV/2
X
j=1
1
m2 + λ2
j
= m χπ(U; m),
χδ(U; m) = −1
NV
NV/2
X
j=1

1
(m + iλj)2 +
1
(m −iλj)2

=
2
NV
NV/2
X
j=1
λ2
j −m2
(m2 + λ2
j)2 .
Subtracting yields χπ −χδ =
2
NV
P
j
(m2+λ2
j)−(λ2
j−m2)
(m2+λ2
j)2
= 4m2
NV
P
j
1
(m2+λ2
j)2 = 2m2
NV Tr((D†
stDst)−2).
Differentiating ¯Σ/m =
2
NV
P
j(m2 + λ2
j)−1 with respect to m gives −m∂m(¯Σ/m) = ∆U(1)A(U; m),
proving (3).
For part (2), 0 ≤λj ≤d directly implies
2m2
(m2+d2)2 ≤∆U(1)A ≤
2
m2 . Applying Cauchy–Schwarz
to the NV/2 terms in ¯Σ gives
¯Σ(U; m)2 =

2m
NV
NV/2
X
j=1
1
m2 + λ2
j


2
≤
4m2
(NV )2 · NV
2
NV/2
X
j=1
1
(m2 + λ2
j)2 = 1
2 ∆U(1)A(U; m),
proving (4); taking µ-expectations and applying Jensen’s inequality ⟨¯Σ2⟩µ ≥⟨¯Σ⟩2
µ gives (5). Finally,
replacing each λj ≥λ0 in (3) yields (6).
□
3. Exact 1D SU(2) Dynamical U(1)A Susceptibility and Order of Limits
In one dimension (d = 1, N = 2, Nτ ≥2 even, V = Nτ), consider dynamical Nf = 1 staggered
SU(2) QCD with measure dµ(1D)
dyn (U) = Z1D(m)−1 det D(1D)
st
(U; m) dU. Rotating the temporal ho-
lonomy W := QNτ−1
τ=0
Uτ ∈SU(2) to diag(eiϕ, e−iϕ) (ϕ ∈[0, π]) with Weyl Haar measure 2
π sin2 ϕ dϕ
and gauge-fixing the remaining Nτ −1 links to I2, Fourier diagonalization along the periodic Nτ-site
ring gives the exact determinant identity
(7)
det D(1D)
st
(U; m) = 22−2Nτ Cm −cos ϕ
2,
Cm := cosh
Nτ arsinh m

,
and we set Sm := sinh(Nτ arsinh m) and Um := Sm/
√
1 + m2. Because Nτ ≥2 is even, Cm and Um
are exact integer-coeﬀicient polynomials in m satisfying the recurrence C2 = 1 + 2m2, U2 = 2m,
C2k+2 = C2C2k + U2(1 + m2)U2k, U2k+2 = U2C2k + C2U2k.
Theorem 3.1 (Exact 1D SU(2) Dynamical U(1)A Susceptibility and Non-Commuting Limits).
For dynamical Nf = 1 one-dimensional SU(2) staggered QCD at every even Nτ ≥2 and every
m > 0:
(1) Exact rational closed forms:
⟨¯Σ⟩(1D)
dyn (m, Nτ) = CmUm
C2m + 1
4
,
⟨∆U(1)A⟩(1D)
dyn (m, Nτ) =
1+2m2
m
CmUm −Nτ
(1 + m2)
C2m + 1
4
.
(8)
(2) Non-commuting chiral and thermodynamic limits: At every fixed even Nτ ≥2,
(9)
⟨∆U(1)A⟩(1D)
dyn (m, Nτ) = 8
15 Nτ
N2
τ + 2

m2 + O(m4) m→0+
−−−−→0,
whereas taking Nτ →∞at fixed m > 0 yields the strictly larger thermodynamic limit
(10)
∆(1D)
∞
(m) :=
lim
Nτ→∞⟨∆U(1)A⟩(1D)
dyn (m, Nτ) =
1 + 2m2
m (1 + m2)3/2 > ⟨∆U(1)A⟩(1D)
dyn (m, Nτ),
which diverges as ∆(1D)
∞
(m) = m−1+O(m) →+∞while limNτ→∞⟨¯Σ⟩(1D)
dyn = (1+m2)−1/2 →
1 as m →0+.


4
LLUÍS ERIKSSON
Proof. Differentiating
1
2Nτ ln det D(1D)
st
in (7) with respect to m via ∂mCm = NτUm yields ¯Σ(ϕ; m) =
Um/(Cm −cos ϕ). Applying Theorem 2.1(1), ∆U(1)A(ϕ; m) = ¯Σ/m −∂m ¯Σ, and using ∂mUm =
(NτCm −mUm)/(1 + m2) together with C2
m −(1 + m2)U 2
m = C2
m −S2
m = 1, we obtain
∆U(1)A(ϕ; m) =
1+2m2
m
Um(Cm −cos ϕ) −Nτ(1 −Cm cos ϕ)
(1 + m2)(Cm −cos ϕ)2
.
Under the Nf = 1 dynamical weight (Cm−cos ϕ)2 2
π sin2 ϕ dϕ, the denominator (Cm−cos ϕ)2 cancels
completely! Using ⟨1⟩Haar = 1, ⟨cos ϕ⟩Haar = 0, and ⟨cos2 ϕ⟩Haar = 1
4 gives Z1D ∝C2
m + 1
4 and (8)
immediately.
For part (2), expanding arsinh m = m −1
6m3 + O(m5) gives CmSm = 1
2 sinh(2Nτ arsinh m) =
Nτm + ( 2
3N3
τ −1
6Nτ)m3 + O(m5) and
1+2m2
m
√
1+m2 = m−1(1 + 3
2m2 + O(m4)). Multiplying, subtracting
Nτ, and dividing by (1 + m2)(C2
m + 1
4) =
5
4 + O(m2) gives
4
5( 2
3N3
τ + 4
3Nτ)m2 =
8
15Nτ(N2
τ +
2)m2 +O(m4), proving (9). For (10), since Um/Cm = tanh(Nτ arsinh m)/
√
1 + m2 < (1+m2)−1/2,
C2
m/(C2
m + 1
4) < 1, and Nτ > 0, every term in (8) is strictly smaller than
1+2m2
m(1+m2)3/2 , while
Um/Cm →(1 + m2)−1/2 and Nτ/C2
m →0 exponentially as Nτ →∞.
□
4. Dynamical 4D QCD Bakry–Émery U(1)A Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ), con-
sider full dynamical SU(N) lattice QCD with Nf ≥0 staggered flavors of masses m1, . . . , mNf >
0, measure dµdyn(U) ∝e−SW (U) QNf
f=1 det Dst(U; mf) dU, Hilbert–Schmidt metric ⟨X, Y ⟩HS =
P
e∈E Tr(X†
eYe) (RicSU(N)|E| = N
2 I), and Bakry–Émery curvature margin
(11)
κQCD := N
1
2 −24γ

−
Nf
X
f=1
mf + 1
2m2
f
,
γ := β
N2 .
Let ¯Pg(U) :=
1
6V
P
p∈P
1
N Re Tr Up denote the average Wilson plaquette.
Theorem 4.1 (Dynamical 4D QCD Bakry–Émery U(1)A Variance, Covariance, and Concentra-
tion). Let Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ≥0, m1, . . . , mNf > 0, γ = β/N2 ≥0
satisfy κQCD > 0, and let m > 0 be any valence probe quark mass. Then µdyn satisfies LSI(κQCD)
and the Poincaré inequality with gap ≥κQCD, and uniformly in V = NτN3
s :
(1) Pointwise gradient ceiling: For every U ∈SU(N)|E|,
(12)


∇∆U(1)A(U; m)


2
HS ≤
3125
1458 NV m6 .
(2) Volume-uniform variance and plaquette-covariance ceilings:
V Varµdyn
∆U(1)A(U; m)

≤
3125
1458 N m6 κQCD
,
V


Covµdyn
∆U(1)A(U; m), ¯Pg


 ≤
25
√
10
27 N m3 κQCD
.
(13)
(3) Herbst sub-Gaussian concentration: For every t > 0,
(14)
µdyn


∆U(1)A(U; m) −⟨∆U(1)A⟩µdyn


 ≥t

≤2 exp

−729 NV m6 κQCD
3125
t2

.
Proof. As in the standard Bakry–Émery bound on SU(N)|E|, | Hess SW (X, X)| ≤24γN∥X∥2
HS,
while for each staggered flavor Df(s) = mfI + K(s) along Ue(s) = UeesXe, pairwise disjointness of


AXIAL U(1)A SYMMETRY BREAKING AND RESTORATION BOUNDS
5
the 2|E| hopping blocks (Nτ, Ns ≥4) yields ∥K′∥2
HS = 1
2∥X∥2
HS and | Tr((D−1
f K′)2)| ≤
1
2m2
f ∥X∥2
HS;
splitting D−1
f
= Sf +Af into Hermitian Sf := mf(m2
fI+H2)−1 and anti-Hermitian Af := −(m2
fI+
H2)−1K gives ϵSfϵ = Sf (since ϵHϵ = −H implies ϵH2ϵ = H2) and ϵK′′(0)ϵ = −K′′(0), whence
Tr(SfK′′(0)) = 0, leaving ∥Af∥op ≤
1
2mf and ∥K′′(0)∥1 ≤∥X∥2
HS, so | Hess(−ln det Df)(X, X)| ≤
mf+1
2m2
f ∥X∥2
HS. Thus Ric + Hess VQCD ≥κQCDI, yielding LSI(κQCD) and the Poincaré inequality [2].
For part (1), set M(s) := Dst(U(s); m)†Dst(U(s); m) = m2I −K(s)2 along Ue(s) = UeesXe.
Differentiating ∆U(1)A(U(s); m) =
2m2
NV Tr(M(s)−2) at s = 0 via M′(0) = −(K′K + KK′) and
cyclicity of trace gives
d
ds


s=0
∆U(1)A(U(s); m) = −4m2
NV Tr
M−3M′
= 8m2
NV Tr
M−3KK′
.
Because M = m2I+H2 and K = iH, the operator M−3K has singular values
λj
(m2+λ2
j)3 . Maximizing
g(λ) := λ(m2 + λ2)−3 on λ ≥0 yields g′(λ) = (m2 −5λ2)(m2 + λ2)−4 = 0 at λ∗= m/
√
5, giving
∥M−3K∥op ≤g
 m
√
5

=
m/
√
5
(6m2/5)3 = 25
√
5
216 m5 ,
∥M−3K∥HS ≤
√
NV
25
√
5
216 m5 .
Applying Cauchy–Schwarz with ∥K′∥HS =
1
√
2∥X∥HS gives


d
ds


s=0
∆U(1)A(U(s); m)


 ≤8m2
NV ·
√
NV 25
√
5
216 m5 · ∥X∥HS
√
2
=
25
√
10
54
√
NV m3 ∥X∥HS,
whose square is
6250
2916NV m6 =
3125
1458NV m6 , proving (12). Since ∥∇¯Pg∥2
HS ≤
4
NV (each of the 4V links
belongs to 6 plaquettes, giving link gradient norm ≤6
√
N
6NV =
1
√
NV ), the Poincaré inequality, Cauchy–
Schwarz, and Herbst’s Gaussian concentration bound [6] (µdyn(|F −⟨F⟩| ≥t) ≤2 exp(−κQCD
2L2 t2))
directly yield (13) and (14).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_u1a_axial.py in true
140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special func-
tions and zero numerical quadrature: Table 1 uses the exact integer-polynomial Chebyshev re-
currence for Cm and Um. All bounds are rounded outward first at integer scale 1012 (archived
in certs_u1a_axial.json) and then outward to 6 decimals in Tables 1–3. The standalone zero-
import Lean 4.36.0 kernel U1aAxialCerts.lean checks all 22 scaled rows, the universal bound
2⟨¯Σ⟩2 < ⟨∆U(1)A⟩< ∆∞, monotone Nτ-growth, strict 4D spectral-gap ordering, and 4D large-N
tightening with lean -DwarningAsError=true (0 sorry, 0 axioms; analytic proofs remain paper-
level in Sections 2–4). Four independent pytest checks confirm Theorem 2.1 on random 2D 4 × 4
SU(3) configurations, cross-check Table 1 and (9) via 64-point Gauss–Legendre Weyl quadrature,
validate (12) by central finite differences, and independently recompute all 22 JSON rows at 100-
digit precision.
6. Scope and Limitations
(1) Connected vs. disconnected scalar susceptibility: Our ∆U(1)A = χπ −χδ compares
the connected pseudoscalar and connected scalar channels (standard for the isovector π–δ
difference [4, 1]); flavor-singlet η′–σ channels additionally contain disconnected quark-line
diagrams.


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit 1D SU(2) dynamical Nf = 1 chiral condensate ⟨¯Σ⟩dyn,
universal chiral floor 2⟨¯Σ⟩2
dyn, exact U(1)A susceptibility ⟨∆U(1)A⟩dyn, and thermo-
dynamic limit ∆(1D)
∞
(m) (Theorem 3.1, outward-rounded to 6 decimals).
(Nτ, m)
⟨¯Σ⟩dyn
2⟨¯Σ⟩2
dyn ≥
⟨∆U(1)A⟩dyn
∆(1D)
∞
(m)
(2, 1/4)
[0.371134, 0.371135]
0.275480
[0.329896, 0.329897]
[4.108838, 4.108839]
(2, 1/2)
[0.599999, 0.600000]
0.719999
[0.799999, 0.800000]
[2.146625, 2.146626]
(2, 1)
[0.648648, 0.648649]
0.841490
[0.864864, 0.864865]
[1.060660, 1.060661]
(2, 2)
[0.443076, 0.443077]
0.392634
[0.393846, 0.393847]
[0.402492, 0.402493]
(4, 1/4)
[0.663906, 0.663907]
0.881544
[1.360933, 1.360934]
[4.108838, 4.108839]
(4, 1/2)
[0.840000, 0.840001]
1.411200
[1.760000, 1.760001]
[2.146625, 2.146626]
(6, 1/4)
[0.836574, 0.836575]
1.399713
[2.540794, 2.540795]
[4.108838, 4.108839]
(6, 1/2)
[0.886153, 0.886154]
1.570537
[2.067692, 2.067693]
[2.146625, 2.146626]
Table 2. Certified 140-digit all-coupling 4D (d = 4) pointwise U(1)A lower bound
2m2
(m2+16)2 , spectral-gap restoration ceiling
2m2
(m2+λ2
0)2 , and universal upper cap
2
m2 (The-
orem 2.1).
m
λ0
4D floor ≥
Gap ceiling ≤
Universal cap
2
m2 ≤
1/10
1/2
0.000078
0.295858
200.000001
1/10
1
0.000078
0.019606
200.000001
1/5
1/2
0.000310
0.951249
50.000001
1/5
1
0.000310
0.073965
50.000001
1/2
1
0.001893
0.320000
8.000000
1
1
0.006920
0.500000
2.000000
Table 3. Certified 140-digit full dynamical 4D SU(N) lattice QCD (Nf = 2 stag-
gered flavors of mass m) Bakry–Émery U(1)A variance, plaquette-covariance, and
Herbst concentration rate cA = 729Nm6κQCD
3125
(Theorem 4.1).
N
γ
m
κQCD ≥
V Var(∆U(1)A) ≤
V | Cov(∆U(1)A, ¯Pg)| ≤
cA ≥
3
1/200
3
0.695555
0.001410
0.051971
354.860870
3
1/100
3
0.335555
0.002921
0.107728
171.194860
3
1/100
4
0.467499
0.000374
0.032621
1340.109619
3
1/80
4
0.287499
0.000607
0.053045
824.131583
4
1/100
3
0.595555
0.001235
0.045523
405.123379
4
1/100
4
0.727500
0.000180
0.015722
2780.548300
6
1/100
3
1.115555
0.000440
0.016203
1138.275763
8
1/100
3
1.635555
0.000225
0.008289
2225.155276
(2) Finite lattice spacing and strong-coupling window: Theorem 4.1 requires κQCD > 0
(γ < 1/48, heavy staggered quark masses), whereas Theorem 2.1 holds at every β ≥0 and
m > 0 in lattice units; restoring physical lattice spacing a > 0 (¯Σphys = a−3 ¯Σ, ∆phys =
a−2∆), Eq. (5) carries an explicit cutoff factor ∆phys ≥2a4⟨¯Σphys⟩2
µ. Establishing whether
U(1)A symmetry is restored at the physical continuum 4D chiral transition or proving a
continuum 4D Yang–Mills mass gap remains completely open; no continuum mass-gap claim
is made here.


AXIAL U(1)A SYMMETRY BREAKING AND RESTORATION BOUNDS
7
m
⟨∆U(1)A⟩(1D)
dyn
0
0.5
1.0
1.5
2.0
0
1
2
3
4
Nτ →∞(∆(1D)
∞
)
Nτ = 6
Nτ = 4
Nτ = 2
(a) 1D SU(2) U(1)A Order of Limits
N
4D Ceiling
3
4
6
8
0
0.04
0.08
0.12
V | Cov(∆U(1)A, ¯Pg)|
20 V Var(∆U(1)A)
(b) 4D QCD U(1)A Ceilings (γ =
1
100, m = 3)
Figure 1. (a) Exact 1D SU(2) dynamical Nf = 1 U(1)A susceptibility ⟨∆U(1)A⟩(1D)
dyn
(Table 1) illustrating non-commuting limits:
O(m2) →0 restoration at fixed
Nτ ∈{2, 4, 6} versus 1/m divergence of the thermodynamic limit ∆(1D)
∞
(m) (dashed,
Theorem 3.1). (b) Volume-uniform 4D dynamical QCD (Nf = 2, γ = 1/100, m = 3,
Table 3) Bakry–Émery ceilings on V | Cov(∆U(1)A, ¯Pg)| and 20 V Var(∆U(1)A) decay-
ing at O(N−2) large-N rate (Theorem 4.1).
(3) Staggered taste symmetry: At finite lattice spacing, staggered fermions preserve a single
exact U(1)ϵ chiral symmetry rather than full continuum SU(Nf)L × SU(Nf)R, so ∆U(1)A
probes the staggered pseudoscalar–scalar taste-Goldstone difference.
References
1. Sinya Aoki, Hidenori Fukaya, and Yusuke Taniguchi, Chiral symmetry restoration, eigenvalue density of Dirac
operator, and axial U(1) anomaly at finite temperature, Physical Review D 86 (2012), no. 11, 114512.
2. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
3. T. Banks and A. Casher, Chiral symmetry breaking in confining theories, Nuclear Physics B 169 (1980), no. 1–2,
103–125.
4. Shailesh Chandrasekharan, Dong Chen, Norman H. Christ, Weonjong Lee, Robert Mawhinney, and Pavlos M.
Vranas, Anomalous chiral symmetry breaking above the QCD phase transition, Physical Review Letters 82 (1999),
no. 12, 2463–2466.
5. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
6. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
7. Robert D. Pisarski and Frank Wilczek, Remarks on the chiral phase transition in chromodynamics, Physical Review
D 29 (1984), no. 2, 338–341.
8. G. ’t Hooft, Symmetry breaking through Bell–Jackiw anomalies, Physical Review Letters 37 (1976), no. 1, 8–11.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-776GJB54PH8DDTV1/
