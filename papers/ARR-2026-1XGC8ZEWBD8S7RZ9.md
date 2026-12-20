# Exact Non-Perturbative Bounds for Two-Color SU(2) Lattice QCD at Finite Baryon Chemical Potential: Pseudoreal Kramers Positivity, Exact 1D Silver-Blaze Saturation, and 4D Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/](https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/ARR-2026-1XGC8ZEWBD8S7RZ9-v1.pdf](https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/ARR-2026-1XGC8ZEWBD8S7RZ9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1XGC8ZEWBD8S7RZ9` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** two-color SU(2) lattice QCD, finite baryon chemical potential, Kramers positivity, Silver-Blaze phenomenon, Gor'kov-Nambu diquark Ward identity, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.75/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24667784](https://doi.org/10.5281/zenodo.24667784) · **ARK:** [ark:/77985/a1arr20261xgc8zewbd8s7rz9.v1](https://n2t.net/ark:/77985/a1arr20261xgc8zewbd8s7rz9.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Two-Color SU(2) Lattice QCD at Finite Baryon Chemical Potential: Pseudoreal Kramers Positivity, Exact 1D Silver-Blaze Saturation, and 4D Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-1XGC8ZEWBD8S7RZ9 (v1). https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/ https://doi.org/10.5281/zenodo.24667784

```bibtex
@article{arr_2026_1xgc8zewbd8s7rz9,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Two-Color SU(2) Lattice QCD at Finite Baryon Chemical Potential: Pseudoreal Kramers Positivity, Exact 1D Silver-Blaze Saturation, and 4D Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1XGC8ZEWBD8S7RZ9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/},
  doi     = {10.5281/zenodo.24667784},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for two-color SU(2) staggered lattice QCD at finite baryon chemical potential mu in R on even periodic tori: (1) unconditional pseudoreal Kramers positivity det D_st(U; m, mu) >= 0 via left quaternionic (K^2 = -I) structure on real generalized eigenspaces, subcritical gap delta_mu = m - sinh|mu| > 0 with |n_B(U)| <= 2 cosh(mu)/delta_mu and |p_{SU(2)}(beta, m, mu) - p_{SU(2)}(beta, m, 0)| <= 2 N_f ln(m/delta_mu), and all-mu Gor'kov-Nambu positivity det M_GN = det(D_st^dag D_st + j^2 I) >= j^{4V} with exact diquark Ward identity chi_diq = Delta_diq/j; (2) exact 1D SU(2) Haar partition function Z_{1D}^{SU(2)} and zero-temperature Silver-Blaze / Pauli step function 0 -> sgn(mu) -> 2 sgn(mu); and (3) full dynamical 4D finite-mu Bakry-Emery curvature kappa_{SU(2)} = (1 - 48 gamma) - N_f(cosh(mu)/delta_mu + cosh(2 mu)/(2 delta_mu^2)) > 0 and volume-uniform disconnected baryon susceptibility ceiling chi_B^disc. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR TWO-COLOR SU(2) LATTICE
QCD AT FINITE BARYON CHEMICAL POTENTIAL: PSEUDOREAL
KRAMERS POSITIVITY, EXACT 1D SILVER-BLAZE SATURATION, AND 4D
BAKRY–ÉMERY CURVATURE
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for two-
color SU(2) staggered lattice QCD at nonzero baryon chemical potential µ ∈R on even periodic
tori Λ = TNτ × Td−1
L
.
First, exploiting pseudoreality τ2U ∗
e τ2 = Ue of SU(2), we prove exact
Kramers degeneracy of real Dirac eigenvalues and hence det Dst(U; m, µ) ≥0 for every µ ∈R, every
U ∈SU(2)|E|, and every ﬂavor count Nf ≥1 (zero sign problem). Inside the subcritical window
|µ| < µc(m) := arsinh(m), the spectral gap δµ := m −sinh |µ| > 0 yields strict positivity det Dst ≥
δ2V
µ , pointwise baryon-density control |nB(U)| ≤2 cosh µ/δµ, and the exact all-coupling (∀β ≥0)
pressure shift |pSU(2)(β, m, µ) −pSU(2)(β, m, 0)| ≤2Nf ln(m/δµ). Introducing a Gor’kov–Nambu
diquark source j > 0 yields strict positivity det MGN = det(D†
stDst + j2I) ≥j4V > 0 and the exact
pointwise diquark Ward identity χdiq(U; m, µ, j) = j−1∆diq(U; m, µ, j) across all µ ∈R. Second, on
the 1D ﬁnite-temperature circle TNτ (Nτ ≥2 even, Nf = 1), exact SU(2) Haar integration yields
the closed-form partition function ZSU(2)
1D
(Nτ; m, µ) = 22−2Nτ (cosh2(Nτ arsinh m)+sinh2(Nτµ)+ 1
4)
and baryon density ⟨nB⟩1D = sinh(2Nτµ)/(cosh2(Nτ arsinh m) + sinh2(Nτµ) + 1
4), converging as
Nτ →∞to the exact step function 0 →1 →2 separating the Silver-Blaze plateau (|µ| < arsinh m)
from Pauli-exclusion saturation (|µ| > arsinh m). Third, for full dynamical 4D two-color SU(2)
QCD at ﬁnite µ on TNτ × T3
L (Nτ, L ≥4 even, |µ| < arsinh m), Bakry–Émery curvature κSU(2) =
2( 1
2 −24γ) −Nf( cosh µ
δµ
+ cosh(2µ)
2δ2µ
) > 0 establishes LSI(κSU(2)) and a volume-uniform disconnected
baryon-number susceptibility ceiling χdisc
B
≤
cosh(2µ)
κSU(2) (δ−1
µ
+ δ−2
µ
cosh µ)2. All 22 benchmark rows
across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arithmetic, independently
tested (4/4 pytest), and veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 arithmetic
kernel.
1. Introduction
Two-color (SU(2)) lattice QCD at nonzero quark chemical potential µ [5, 8] is the canonical
benchmark for dense strongly interacting matter: because the fundamental representation of SU(2)
is pseudoreal, the fermion determinant remains real and non-negative even at µ̸ = 0, eliminating
the complex-phase sign problem of SU(3) and permitting direct non-perturbative access to the
Silver-Blaze threshold, diquark (baryon) condensation, and Pauli-exclusion saturation [6, 4].
In this paper we establish three self-contained, cluster-expansion-free non-perturbative theorems
for two-color SU(2) staggered lattice QCD at ﬁnite µ:
(1) Pseudoreal Kramers positivity, all-coupling pressure stability, and all-µ di-
quark Ward identity (Theorem 2.1): We prove det Dst(U; m, µ) ≥0 for all µ ∈
R and Nf ≥1, establish the subcritical spectral gap δµ = m −sinh |µ| > 0, point-
wise baryon-density bound |nB(U)| ≤2 cosh µ/δµ, and exact all-coupling pressure shift
|pSU(2)(β, m, µ)−pSU(2)(β, m, 0)| ≤2Nf ln(m/δµ), and prove strict positivity and the point-
wise diquark Ward identity χdiq = ∆diq/j for the Gor’kov–Nambu operator across all µ ∈R.
(2) Exact 1D SU(2) ﬁnite-µ partition function and Silver-Blaze / Pauli-saturation
step function (Theorem 3.1):
Exact Haar integration yields ZSU(2)
1D
(Nτ; m, µ) and
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
⟨nB⟩1D in closed form, proving exact convergence to the 0 →1 →2 step function at
µc = arsinh(m) as Nτ →∞.
(3) 4D dynamical ﬁnite-density Bakry–Émery curvature and baryon susceptibility
(Theorem 4.1): Self-contained derivations of RicSU(2) = I, | Hess SW | ≤48γ∥X∥2
HS, and
ﬁnite-µ staggered fermion Hessians establish κSU(2) > 0, LSI(κSU(2)) [1, 2], and a volume-
uniform disconnected baryon-number susceptibility ceiling χdisc
B .
All 22 benchmark rows across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arith-
metic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special functions,
zero quadrature), cross-checked via independent tests (4/4 pytest passing), and their 1012-scaled
integer inequalities are mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0
arithmetic kernel (TwoColorSu2DensityCerts.lean) [3].
2. Pseudoreal Kramers Positivity, Pressure Stability, and Diquark Ward Identity
Let Λ = TNτ × Td−1
L
(d ≥1, Nτ, L ≥2 even, V = |Λ|, |E| = dV coordinate links) carry SU(2)
gauge links Ue with normalized product Haar measure dU and Wilson gauge action SW (U) :=
β
2
P
p Re Tr(I2 −Up) [9].
With Hasenfratz–Karsch chemical potential µ ∈R [6] and bare mass
m > 0, the staggered Dirac operator [7] is
Dst(U; m, µ) := mI + 1
2
eµU0T0 −e−µT †
0U†
0
 + 1
2
d−1
X
k=1
ηk
UkTk −T †
kU†
k
,
(1)
where ηk(x) := (−1)
P
ν<k xν. Deﬁne the pressure density
pSU(2)(β, m, µ) := 1
V ln
Z
SU(2)|E| e−SW (U)det Dst(U; m, µ)
Nf dU,
(2)
the single-ﬂavor baryon-number density observable (deﬁned whenever det Dst > 0) nB(U; m, µ) :=
V −1∂µ ln det Dst(U; m, µ) = V −1 Re Tr(D−1
st ∂µDst), and for any diquark source j > 0 the Gor’kov–
Nambu operator MGN(U; m, µ, j) :=
 Dst
jI
−jI D†
st
 [8], with diquark condensate ∆diq(U; m, µ, j) :=
(4V )−1∂j ln det MGN and integrated diquark susceptibility χdiq(U; m, µ, j) := (2V )−1 Tr((D†
stDst +
j2I)−1).
Theorem 2.1 (Pseudoreal Kramers positivity, all-coupling pressure shift, and diquark Ward iden-
tity). Let d ≥1, Nτ, L ≥2 even, β ≥0, Nf ≥1, and m > 0.
(1) Exact Kramers positivity for all µ ∈R: Let T2 := IV ⊗τ2 (τ2 =
 0 −i
i
0
). For every
U ∈SU(2)|E| and every µ ∈R, T2Dst(U; m, µ)∗T2 = Dst(U; m, µ), every real eigenvalue
of Dst(U; m, µ) has even Kramers multiplicity, and hence det Dst(U; m, µ) ≥0 is real and
non-negative (zero sign problem for all Nf ≥1).
(2) Subcritical spectral gap, baryon density, and exact all-coupling pressure shift:
Whenever |µ| < µc(m) := arsinh(m), setting δµ := m −sinh |µ| > 0, uniformly over every
U ∈SU(2)|E| and every β ≥0,
det Dst(U; m, µ) ≥δ2V
µ
> 0,


nB(U; m, µ)


 ≤2 cosh µ
δµ
,
(3)


pSU(2)(β, m, µ) −pSU(2)(β, m, 0)


 ≤2Nf ln
 
m
δµ
!
.


EXACT BOUNDS FOR TWO-COLOR SU(2) LATTICE QCD AT FINITE CHEMICAL POTENTIAL
3
(3) All-µ Gor’kov–Nambu positivity and exact diquark Ward identity: For every µ ∈
R (including |µ| ≥arsinh m), every j > 0, and every U ∈SU(2)|E|,
det MGN(U; m, µ, j) = det
D†
stDst + j2I
 ≥j4V > 0,
(4)
χdiq(U; m, µ, j) = 1
j ∆diq(U; m, µ, j),
0 < ∆diq(U; m, µ, j) ≤1
j .
Proof. For part (1), every Ue ∈SU(2) satisﬁes τ2U∗
e τ2 = Ue, while m, e±µ, ηk ∈R, giving T2D∗
stT2 =
Dst. Thus the characteristic polynomial det(zI −Dst) = det(zI −D∗
st) has real coeﬃcients, so non-
real eigenvalues occur in conjugate pairs {λ, ¯λ} of equal algebraic multiplicity with λ¯λ > 0. For any
real eigenvalue λ ∈R, the generalized eigenspace Vλ := ker((Dst −λI)2V ) ⊂C2V is invariant under
the C-antilinear operator K(ψ) := T2ψ∗, because (Dst −λI)2V K(ψ) = T2((Dst −λI)2V ψ)∗= 0.
Since K2(ψ) = T2T ∗
2 ψ = −ψ (as τ ∗
2 = −τ2 and τ 2
2 = I2), K equips Vλ with a left quaternionic
(H-vector space) structure: any H-basis {v1, . . . , vr} of Vλ yields a C-basis {v1, Kv1, . . . , vr, Kvr} of
Vλ, forcing dimC Vλ = 2r ∈2Z≥0 unconditionally for every U ∈SU(2)|E| and every µ ∈R. Hence
every real eigenvalue has even algebraic multiplicity, proving det Dst(U; m, µ) ≥0.
For part (2), the Hermitian part of (1) is
1
2(Dst + D†
st) = mI + 1
2 sinh µ (U0T0 + T †
0U†
0) ≥
(m −sinh |µ|)I = δµI > 0, so ∥D−1
st ∥op ≤δ−1
µ
and | det Dst| = det Dst ≥δ2V
µ
> 0. Since ∂µDst =
1
2(eµU0T0 + e−µT †
0U†
0) satisﬁes ∥∂µDst∥op ≤cosh µ on C2V , |nB(U; m, µ)| = V −1| Tr(D−1
st ∂µDst)| ≤
2 cosh µ/δµ. Integrating from 0 to |µ| using
R |µ|
0
cosh s
m−sinh s ds = ln(m/δµ) yields | ln det Dst(U; m, µ)−
ln det Dst(U; m, 0)| ≤2V ln(m/δµ) pointwise for all U; multiplying by Nf, integrating against
e−SW (U) dU > 0, and dividing by V proves (3).
For part (3), because jI commutes with Dst and D†
st, the block determinant identity gives
det MGN = det(D†
stDst + j2I) ≥j4V > 0, and diﬀerentiating ln det(D†
stDst + j2I) with respect to
j gives ∆diq = (2V )−1 Tr(j(D†
stDst + j2I)−1) = j χdiq ∈(0, 1/j], proving (4).
□
3. Exact 1D SU(2) Partition Function and Silver-Blaze Saturation
Consider the 1D ﬁnite-temperature periodic circle TNτ (Nτ ≥2 even) carrying SU(2) temporal
links U0(0), . . . , U0(Nτ −1) with Polyakov holonomy W := QNτ−1
τ=0
U0(τ) ∈SU(2) (1
2 Tr W = cos θ,
θ ∈[0, π]) and Nf = 1 staggered ﬂavor at mass m > 0 and chemical potential µ ∈R.
Theorem 3.1 (Exact 1D SU(2) ﬁnite-µ partition function and Silver-Blaze / Pauli step function).
For every even Nτ ≥2, m > 0, and µ ∈R, setting Cm := cosh(Nτ arsinh m):
(1) Exact single-conﬁguration determinant: For every U ∈SU(2)Nτ with 1
2 Tr W = cos θ,
det D(1D)
st
(U; m, µ) = 22−2NτhCm −cosh(Nτµ) cos θ
2 + sinh2(Nτµ) sin2 θ
i
≥0.
(5)
(2) Exact Haar-averaged partition function and baryon density: Integrating (5) over
normalized Haar measure on SU(2)Nτ (β = 0) yields
ZSU(2)
1D
(Nτ; m, µ) = 22−2Nτ

cosh2Nτ arsinh m
 + sinh2(Nτµ) + 1
4

,
(6)
⟨nB⟩1D(Nτ; m, µ) = 1
Nτ
∂ln ZSU(2)
1D
∂µ
=
sinh(2Nτµ)
cosh2(Nτ arsinh m) + sinh2(Nτµ) + 1
4
.
(3) Exact zero-temperature Silver-Blaze plateau and Pauli saturation: As Nτ →∞,
lim
Nτ→∞⟨nB⟩1D(Nτ; m, µ) =







0,
|µ| < arsinh(m),
sgn(µ),
|µ| = arsinh(m),
2 sgn(µ),
|µ| > arsinh(m).
(7)


4
LLUÍS ERIKSSON
Proof. Gauge-ﬁxing to uniform diagonal links U0(τ) = diag(eiθ/Nτ , e−iθ/Nτ ) and diagonalizing
on Matsubara modes kn =
2πn
Nτ
gives det D(1D)
st
= Q
σ=±1
QNτ−1
n=0 (m + i sin(kn + σθ/Nτ −iµ)).
For even Nτ and any α ∈C, the trigonometric product identity QNτ−1
n=0 (m + i sin(kn + α)) =
21−Nτ (cosh(Nτ arsinh m) −cos(Nτα)) (veriﬁed by matching the 2Nτ zeros w = e2πin/Nτ e−arsinh m
and w = −e2πin/Nτ e+ arsinh m, n = 0, . . . , Nτ −1, in w = eiα, which map to the two zeros
z = e±Nτ arsinh m in z = eiNτα, together with leading coeﬃcients in z) yields
det D(1D)
st
(U; m, µ) = 22−2Nτ Cm −cos(θ −iNτµ)
Cm −cos(θ + iNτµ)
,
which expands via cos(θ∓iNτµ) = cos θ cosh(Nτµ)±i sin θ sinh(Nτµ) to (5). Using sin2 θ = 1−cos2 θ
and cosh2 −sinh2 = 1, the bracket in (5) simpliﬁes to C2
m + sinh2(Nτµ) −2Cm cosh(Nτµ) cos θ +
cos2 θ. Integrating against the SU(2) Weyl measure 2
π sin2 θ dθ on [0, π] using ⟨1⟩= 1, ⟨cos θ⟩= 0,
and ⟨cos2 θ⟩=
1
4 proves (6).
Writing cosh2(Nτ arsinh m) =
1
2(cosh(2Nτ arsinh m) + 1) and
sinh2(Nτµ) =
1
2(cosh(2Nτµ) −1), the denominator of ⟨nB⟩1D equals
1
2 cosh(2Nτ arsinh m) +
1
2 cosh(2Nτµ) + 1
4, whose ratio with sinh(2Nτµ) converges immediately to (7) as Nτ →∞.
□
4. 4D Dynamical Finite-Density Bakry–Émery Curvature and Susceptibility
We now control the full dynamical 4D two-color SU(2) ﬁnite-density probability measure
dµSU(2),µ(U) ∝exp(−SW (U) −Sf(U)) dU on Λ = TNτ × T3
L (Nτ, L ≥4 even, |µ| < arsinh m),
where Sf(U) := −Nf ln det Dst(U; m, µ) is strictly real and smooth by Theorem 2.1. Deﬁne the
disconnected baryon-number susceptibility χdisc
B
:= V VarµSU(2),µ(nB(U)).
Theorem 4.1 (4D dynamical two-color ﬁnite-density Bakry–Émery curvature and baryon sus-
ceptibility). Let Λ = TNτ × T3
L (Nτ, L ≥4 even), γ := β/4 ≥0, m > 0, |µ| < arsinh(m),
δµ := m −sinh |µ| > 0, and Nf ≥1. Deﬁne
κYM(γ) := 2
1
2 −24γ

= 1 −48γ,
HSU(2)
f
(m, µ, Nf) := Nf
 
cosh µ
δµ
+ cosh(2µ)
2δ2µ
!
,
(8)
κSU(2)(γ, m, µ, Nf) := κYM(γ) −HSU(2)
f
(m, µ, Nf).
Whenever κSU(2) > 0, uniformly in lattice volume V :
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) on SU(2)|E|,
Ric + Hess(SW + Sf) ≥κSU(2) I, so µSU(2),µ satisﬁes LSI(κSU(2)) and Poincaré spectral gap
λ1 ≥κSU(2).
(2) The disconnected baryon-number susceptibility obeys the volume-uniform ceiling
χdisc
B
≤cosh(2µ)
κSU(2)
 
1
δµ
+ cosh µ
δ2µ
!2
.
(9)
Proof. Along bi-invariant geodesics Ue(s) = UeesXe (∥X∥HS = 1, X†
e = −Xe):
Step 1 (Ricci curvature and Wilson gauge Hessian): On su(2) with ⟨X, Y ⟩HS = −Tr(XY ),
the Killing form is B(X, Y ) = 4 Tr(XY ) = −4⟨X, Y ⟩HS, giving RicSU(2)(X, X) = −1
4B(X, X) =
∥X∥2
HS. Each plaquette gives | Hessp SW | ≤β
2 (P4
j=1 ∥Xej∥HS)2 ≤8γ P
e∈∂p ∥Xe∥2
HS; summing over
6 plaquettes per link in d = 4 gives | Hess SW | ≤48γ∥X∥2
HS, hence Ric + Hess SW ≥(1 −48γ)I.
Step 2 (Finite-µ staggered fermion Hessian): Because Nτ, L ≥4, all 2|E| directed link blocks of
D′
st are pairwise disjoint. Each spatial link e contributes two blocks of HS-norm squared 1
4∥Xe∥2
HS
(sum 1
2∥Xe∥2
HS) and trace-norm sum ∥Xe∥2
HS to D′′
st, whereas each temporal link e carries weights


EXACT BOUNDS FOR TWO-COLOR SU(2) LATTICE QCD AT FINITE CHEMICAL POTENTIAL
5
1
2eµ and 1
2e−µ, contributing 1
4(e2µ + e−2µ)∥Xe∥2
HS =
1
2 cosh(2µ)∥Xe∥2
HS to ∥D′
st∥2
HS and 1
2(eµ +
e−µ)∥Xe∥2
HS = cosh µ ∥Xe∥2
HS to ∥D′′
st∥1. Since cosh(2µ) ≥1 and cosh µ ≥1,
∥D′
st∥2
HS ≤1
2 cosh(2µ)∥X∥2
HS,
∥D′′
st∥1 ≤cosh µ ∥X∥2
HS.
Using Hess(−ln det Dst) = −Re Tr(D−1
st D′′
st−D−1
st D′
stD−1
st D′
st) and ∥D−1
st ∥op ≤δ−1
µ
gives | Hess Sf| ≤
HSU(2)
f
∥X∥2
HS, establishing Ric + Hess(SW + Sf) ≥κSU(2) I > 0 and LSI(κSU(2)) [1, 2].
Step 3 (Disconnected baryon-number susceptibility): Diﬀerentiating nB(U) = V −1 Re Tr(D−1
st ∂µDst)
along ∥X∥HS
=
1 gives ⟨∇nB, X⟩
=
V −1 Re Tr(D−1
st (∂µDst)′ −D−1
st D′
stD−1
st ∂µDst).
Here
∥(∂µDst)′∥2
HS ≤
1
2 cosh(2µ), ∥D−1
st ∥HS ≤
√
2V /δµ, and ∥D−1
st (∂µDst)D−1
st ∥HS ≤
√
2V cosh µ/δ2
µ,
yielding


⟨∇nB, X⟩


 ≤
1
V
 √
2V
δµ
+
√
2V cosh µ
δ2µ
! s
cosh(2µ)
2
=
p
cosh(2µ)
√
V
 
1
δµ
+ cosh µ
δ2µ
!
.
Applying the Poincaré inequality Var(nB) ≤κ−1
SU(2) sup ∥∇nB∥2
HS and multiplying by V proves (9).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmark rows in Tables 1–3 were certiﬁed by certify_two_color_su2.py in mpmath.iv
at 140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Tables 1–3 display
6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed arithmetic bounds).
Table 1. Certiﬁed 140-digit all-coupling (∀β ≥0) two-color SU(2) subcriti-
cal spectral gap δµ, pointwise baryon-density ceiling |nB(U)|, and pressure shift
|pSU(2)(β, m, µ) −pSU(2)(β, m, 0)| (Theorem 2.1).
m
µ
Nf
δµ ≥
|nB(U)| ≤
|∆pSU(2)| ≤
1/2
1/4
1
0.247387
8.338436
1.407303
1
1/4
1
0.747387
2.760049
0.582343
1
1/2
1
0.478904
4.709188
1.472508
2
1/2
1
1.478904
1.524948
0.603691
2
1
1
0.824798
3.741715
1.771526
4
1/2
1
3.478904
0.648265
0.279154
4
1
1
2.824798
1.092525
0.695715
4
1/2
2
3.478904
0.648265
0.558308
Table 2. Certiﬁed 140-digit exact 1D SU(2) (Nf = 1) ﬁnite-µ partition function
ZSU(2)
1D
and baryon density ⟨nB⟩1D, showing Silver-Blaze suppression (µ < arsinh m)
and Pauli saturation (⟨nB⟩1D →2 for µ > arsinh m) (Theorem 3.1).
Nτ
m
µ
ZSU(2)
1D
∈
⟨nB⟩1D ∈
4
1
1/2
[4.725064, 4.725065]
[0.090243, 0.090244]
8
1
1/2
[20.365844, 20.365845]
[0.004466, 0.004467]
4
1
1
[16.156087, 16.156088]
[1.441483, 1.441484]
8
1
1
[155.911644, 155.911645]
[1.739334, 1.739335]
8
1
3/2
[404212.247388, 404212.247389]
[1.999899, 1.999900]
8
1/2
1
[135.624977, 135.624978]
[1.999503, 1.999504]


6
LLUÍS ERIKSSON
Table 3. Certiﬁed 140-digit 4D full dynamical two-color SU(2) ﬁnite-density
Bakry–Émery curvature κSU(2) = κYM −HSU(2)
f
> 0 and volume-uniform discon-
nected baryon susceptibility ceiling χdisc
B
(Theorem 4.1).
γ
m
µ
Nf
κYM ≥
HSU(2)
f
≤
κSU(2) ≥
χdisc
B
≤
1/200
3
1/4
1
0.759999
0.450112
0.309888 0.911986
1/200
4
1/2
1
0.759999
0.387882
0.372118 0.600739
1/100
4
1/4
1
0.520000
0.315385
0.204615 0.638190
1/100
5
1/2
1
0.520000
0.290225
0.229775 0.524549
1/80
6
1/4
1
0.399999
0.196527
0.203473 0.233389
1/200
5
1/4
2
0.759999
0.484552
0.275448 0.269142
1/100
6
1/4
2
0.520000
0.393053
0.126947 0.374080
1/100
8
1/2
2
0.520000
0.329136
0.190864 0.191412
µ
⟨nB⟩1D
0
0.5
1.0
1.5
0
0.5
1.0
1.5
2.0
Nτ = 8
Nτ = 4
µc = arsinh 1
(a) 1D SU(2) Silver-Blaze & saturation
µ
κSU(2)
0
0.25
0.50
0.70
0
0.10
0.20
0.30
0.40
m = 6
m = 5
m = 4
(b) 4D SU(2) curvature (γ = 1/100, Nf = 1)
Figure 1. Certiﬁed two-color SU(2) ﬁnite-density proﬁles. (a) Exact 1D SU(2)
baryon density ⟨nB⟩1D at m = 1 for Nτ = 4, 8, illustrating Silver-Blaze suppression
below µc = arsinh(1) and Pauli saturation ⟨nB⟩1D →2 above µc (Theorem 3.1). (b)
4D full dynamical Nf = 1 ﬁnite-density Bakry–Émery curvature ﬂoor κSU(2) vs. µ
at γ = 1/100 for m ∈{4, 5, 6} (Theorem 4.1).
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Arithmetic Kernel. Our reposi-
tory provides a four-part test suite (test_two_color_su2.py, 4/4 passing) and a standalone 41-line
Lean 4.36.0 kernel (TwoColorSu2DensityCerts.lean):
• Direct 2D 4 × 4 SU(2) Kramers positivity, pressure shift, and Gor’kov–Nambu Ward check:
Veriﬁes T2D∗
stT2 = Dst and det Dst > 0 across both subcritical (µ = 0.5) and supercritical
(µ = 1.5 > arsinh 1) regimes, pressure shift (3), and exact diquark Ward identity (4).
• Direct 1D matrix determinant and 4096-point Weyl integral check: Matches (5) to 10−11
against explicit 2Nτ × 2Nτ matrix determinants and matches Table 2 (ZSU(2)
1D
and ⟨nB⟩1D)
to 10−9.
• Direct 2D 4 × 4 SU(2) ﬁnite-diﬀerence ﬁnite-µ Hessian and density-gradient check: Inde-
pendently veriﬁes | Hess(−ln det Dst)| ≤cosh µ
δµ
+ cosh(2µ)
2δ2µ
and ∥∇nB∥HS ≤
q
cosh(2µ)
V
(δ−1
µ
+
δ−2
µ cosh µ).
• Zero-axiom Lean 4.36.0 arithmetic benchmark kernel: TwoColorSu2DensityCerts.lean
compiles cleanly under -DwarningAsError=true with 0 warnings, 0 sorry, and #print
axioms reporting zero axioms across all ﬁve theorems certifying the 22 outward-rounded


EXACT BOUNDS FOR TWO-COLOR SU(2) LATTICE QCD AT FINITE CHEMICAL POTENTIAL
7
(1012) integer benchmark rows and Silver-Blaze / Pauli monotonicity chains (the analytical
proofs of Theorems 2.1–4.1 are given in Sections 2–4).
6. Scope and Limitations
(1) Supercritical BEC/BCS diquark phase (|µ| ≥arsinh m): While Kramers positivity (Theo-
rem 2.1(1)) and the Gor’kov–Nambu diquark Ward identity (4) hold across all µ ∈R, the 4D
dynamical Bakry–Émery curvature ﬂoor (Theorem 4.1) requires |µ| < arsinh(m) and strong
coupling γ < 1/48; proving spontaneous diquark condensation (limj→0+ limV →∞⟨∆diq⟩> 0)
in 4D supercritical SU(2) QCD remains open.
(2) Extension to N ≥3: Pseudoreality is speciﬁc to SU(2); for SU(N) (N ≥3) at real baryon
chemical potential µB̸ = 0, det Dst is generically complex, so real-measure Bakry–Émery
methods apply only to phase-quenched or isospin-asymmetric formulations rather than the
unquenched baryon-density measure.
Data and Code Availability
All veriﬁcation scripts (certify_two_color_su2.py, generate_lean.py), certiﬁed 140-digit
data (two_color_su2_certs.json), independent tests (test_two_color_su2.py), and the stan-
dalone zero-axiom Lean 4.36.0 benchmark kernel (TwoColorSu2DensityCerts.lean) are archived
online at:
https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
4. Simon Hands, Seyong Kim, and Jon-Ivar Skullerud, Deconﬁnement in dense 2-color QCD, Eur. Phys. J. C 48
(2006), 193–206.
5. Simon Hands, John B. Kogut, Maria-Paola Lombardo, and Susan E. Morrison, Symmetries and spectrum of SU(2)
lattice gauge theory at ﬁnite chemical potential, Nucl. Phys. B 558 (1999), 327–346.
6. Peter Hasenfratz and Frithjof Karsch, Chemical potential on the lattice, Phys. Lett. B 125 (1983), 308–310.
7. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
8. John B. Kogut, Misha A. Stephanov, Dominique Toublan, Jacobus J. M. Verbaarschot, and Ariel Zhitnitsky,
QCD-like theories at ﬁnite baryon density, Nucl. Phys. B 582 (2000), 477–513.
9. Kenneth G. Wilson, Conﬁnement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-1XGC8ZEWBD8S7RZ9/
