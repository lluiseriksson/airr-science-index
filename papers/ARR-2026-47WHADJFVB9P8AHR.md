# Exact Non-Perturbative Bounds for Heavy-Quark Momentum Diffusion Color-Electric Correlators, Exact SU(2) Quadratic-Casimir Identities, and 4D Bakry-Emery Concentration in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/](https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/ARR-2026-47WHADJFVB9P8AHR-v1.pdf](https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/ARR-2026-47WHADJFVB9P8AHR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-47WHADJFVB9P8AHR` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** heavy-quark momentum diffusion, color-electric field correlator, Caron-Huot-Laine-Moore minus sign, Osterwalder-Seiler reflection positivity, SU(2) quadratic Casimir identity, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731282](https://doi.org/10.5281/zenodo.24731282) · **ARK:** [ark:/77985/a1arr202647whadjfvb9p8ahr.v1](https://n2t.net/ark:/77985/a1arr202647whadjfvb9p8ahr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Heavy-Quark Momentum Diffusion Color-Electric Correlators, Exact SU(2) Quadratic-Casimir Identities, and 4D Bakry-Emery Concentration in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-47WHADJFVB9P8AHR (v1). https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/ https://doi.org/10.5281/zenodo.24731282

```bibtex
@article{arr_2026_47whadjfvb9p8ahr,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Heavy-Quark Momentum Diffusion Color-Electric Correlators, Exact SU(2) Quadratic-Casimir Identities, and 4D Bakry-Emery Concentration in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-47WHADJFVB9P8AHR (v1)},
  url     = {https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/},
  doi     = {10.5281/zenodo.24731282},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the gauge-invariant, Z_N-center-invariant adjoint color-electric field correlator G_E^{CLM}(tau) (the lattice probe of heavy-quark momentum diffusion and electric gluelump propagation) in SU(N) lattice gauge theory and dynamical lattice QCD (N >= 2): (1) all-coupling ceilings, exact beta=0 Haar contact energy 1/2 + delta_{N,2}/4, site- and dual-cut link-plane Osterwalder-Seiler time-reflection positivity proving G_E^{CLM}(tau) >= 0 for all 1 <= tau <= N_tau - 1 (explaining the Caron-Huot-Laine-Moore minus sign), and exact 1-plaquette SU(2) identity (3/beta) I_2(beta)/I_1(beta) in (0, 3/4); (2) on the exact N_tau-plaquette closed SU(2) ring, Peter-Weyl integration collapses the correlator to the quadratic-Casimir expectation (4/beta^2) E_w[C_2(j)] > 0 obeying the strict Gauss-law/Bianchi ceiling (N_tau-1) G_E^{CLM} < G_E(0) for N_tau >= 3, weak-coupling saturation rho_GL -> 1, and a certified intermediate peak; and (3) in dynamical 4D QCD (kappa_QCD > 0), exact link-multiplicity counting yields O(1/N^2) variance ceilings and Theta(N^2) Herbst concentration. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR HEAVY-QUARK MOMENTUM
DIFFUSION COLOR-ELECTRIC CORRELATORS, EXACT SU(2) CASIMIR
IDENTITIES, AND 4D BAKRY–ÉMERY CONCENTRATION IN SU(N)
LATTICE GAUGE THEORY AND QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the
gauge-invariant, ZN-center-invariant adjoint color-electric field correlator GCLM
E
(τ) (defined via
−
1
(d−1)N
P
i⟨Re Tr(Ei(0)U(τ, 0)Ei(τ)U(τ, 0)†)⟩, the lattice probe of heavy-quark momentum dif-
fusion and electric gluelump propagation) in SU(N) lattice gauge theory and dynamical lattice
QCD (N ≥2) on periodic Euclidean tori Λ = TNτ × Td−1
Ns . First (Theorem 2.1), at every cou-
pling β > 0 in pure SU(N) Wilson gauge theory (Nτ, Ns ≥4 even), |GCLM
E
(τ)| ≤GE(0) =
1
2(1 −⟨1
N Re Tr(U 2
p1d)⟩) ≤1 with exact β = 0 Haar value GE(0) =
1
2 +
δN,2
4 ; site-plane and
link-plane Osterwalder–Seiler time-reflection positivity prove GCLM
E
(τ) ≥0 for every separation
1 ≤τ ≤Nτ −1 (explaining the Caron-Huot–Laine–Moore minus sign from time-reflection oddness
of Ei); and exact integration by parts gives the 1-plaquette SU(2) identity G(1p)
E
(0) =
3
β
I2(β)
I1(β).
Second (Theorem 3.1), on the exact Nτ-plaquette closed SU(2) ring (P0 · · · PNτ −1 = I2, Nτ ≥2),
Peter–Weyl integration collapses the perfect-square electric correlator to the exact SU(2) quadratic-
Casimir expectation GCLM
E
(β; Nτ) =
4
β2 Ew[C2(j)] > 0 (wn ∝(n + 1)2cn(β)Nτ , C2(j) = n(n+2)
4
),
obeying the strict Gauss-law/Bianchi ceiling 0 < GCLM
E
(β; Nτ) <
1
Nτ −1GE(0) for Nτ ≥3, saturat-
ing ρGL :=
(Nτ −1)GCLM
E
GE(0)
→1 as β →∞(βGCLM
E
→
3
Nτ ), and exhibiting a certified intermediate-
coupling peak (GCLM
E
(3; 4) ∈[0.115834, 0.115835]).
Third (Theorem 4.1), in full dynamical 4D
SU(N) lattice QCD (Nf ∈Z≥0, m > 0, κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0), exact link-multiplicity
counting yields ∥∇bGE(0)∥2
HS ≤
16
3NV and ∥∇bGCLM
E
(τ)∥2
HS ≤12(τ+2)2+16
3NV
(1 ≤τ ≤Nτ/2 −1), prov-
ing volume-uniform O(1/N 2) variance ceilings and Θ(N 2) Herbst concentration. Analytic proofs
appear in Sections 2–4; 22 discrete benchmark rows are certified in 140-digit mpmath.iv arith-
metic (zero black-box special functions, zero quadrature) and verified in standalone zero-axiom
Lean 4.36.0.
1. Introduction
The momentum diffusion of a heavy quark in a thermal Yang–Mills or QCD medium is governed
non-perturbatively by the Euclidean color-electric field two-point correlator GE(τ) inserted along
a temporal Wilson line [2, 6]. In the ZN-center-invariant adjoint static-line (electric gluelump)
channel [3], GCLM
E
(τ) carries a characteristic minus sign relative to ⟨Tr(Ei(0)UEi(τ)U †)⟩and stays
non-trivial on every finite periodic torus even when ⟨Tr P⟩= 0.
In this paper we prove three cluster-expansion-free non-perturbative theorems on periodic Wilson
lattices [9] (with Kogut–Susskind staggered quarks [4] in 4D dynamical QCD):
(1) All-coupling reflection positivity and contact bounds (Theorem 2.1): At every
β > 0 in pure SU(N) Wilson gauge theory, site- and link-plane Osterwalder–Seiler reflection
positivity [8] prove GCLM
E
(τ) ≥0 for all 1 ≤τ ≤Nτ −1, anchored by GE(0)|β=0 = 1
2 + δN,2
4
and G(1p)
E
(0) = 3
β
I2(β)
I1(β) for SU(2).
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact SU(2) closed-ring Casimir identity (Theorem 3.1): Exact Peter–Weyl integra-
tion [7] yields GCLM
E
(β; Nτ) =
4
β2 Ew[C2(j)] > 0, the strict Bianchi ceiling (Nτ −1)GCLM
E
<
GE(0) (Nτ ≥3), weak-coupling saturation ρGL →1, and a certified intermediate peak.
(3) Dynamical 4D QCD concentration (Theorem 4.1): Inside κQCD > 0, link-multiplicity
counting and Bakry–Émery hypercontractivity [1, 5] yield O(1/N2) variance ceilings and
Θ(N2) Herbst concentration for bGE(0) and bGCLM
E
(τ).
2. All-Coupling Reflection Positivity and Contact Electric-Field Bounds
Let Λ = TNτ ×Td−1
Ns (d ≥2, Nτ, Ns ≥4 even, V = NτNd−1
s
, |E| = dV ) carry links U ∈SU(N)|E|
(N ≥2) with Wilson action SW (U) = β P
p∈P (1−1
N Re Tr Up) (β ≥0). At each site x = (x, τ) ∈Λ
and spatial direction i ∈{1, . . . , d −1}, let Upid(x) := Ux,i Ux+ˆei,d U †
x+ˆed,i U †
x,d ∈SU(N) denote
the forward (i, d) temporal plaquette, define the Hermitian color-electric field matrix Ei(x) :=
1
2i(Upid(x) −U †
pid(x)) (E†
i = Ei, ∥Ei∥op ≤1), and write U(τ2, τ1) := Qτ2−1
t=τ1 U(0,t),d for the temporal
Wilson line along x = 0. Define the contact electric-field energy and Caron-Huot–Laine–Moore
(CLM) adjoint color-electric correlator (1 ≤τ ≤Nτ −1):
(1)
GE(0) :=
1
(d −1)N
d−1
X
i=1

Tr
Ei(0, 0)2
,
GCLM
E
(τ) := −
1
(d −1)N
d−1
X
i=1

Re Tr
Ei(0, 0) U(τ, 0) Ei(0, τ) U(τ, 0)†
.
Theorem 2.1 (All-Coupling Ceilings, Reflection Positivity Sign, and 1-Plaquette Identity). For
pure SU(N) Wilson gauge theory (N ≥2, d ≥2) on Λ = TNτ × Td−1
Ns
(Nτ, Ns ≥4 even):
(1) All-coupling ceiling and exact β = 0 Haar contact energy: At every β ≥0 and every
1 ≤τ ≤Nτ −1,
(2)


GCLM
E
(τ)


 ≤GE(0) = 1
2

1 −1
N

Re Tr(U 2
p1d)

≤1,
GE(0)


β=0 = 1
2 + δN,2
4 .
(2) All-coupling time-reflection positivity of the CLM minus sign: At every β > 0,
(3)
GCLM
E
(τ) ≥0
∀1 ≤τ ≤Nτ −1.
(3) Exact 1-plaquette SU(2) integration-by-parts identity: For the single-plaquette SU(2)
ensemble Z1p(β) =
R
SU(2) e
β
2 Tr U dU at every β > 0,
(4)
G(1p)
E
(0) =

sin2 θ

1p = 3
β
I2(β)
I1(β) ∈

0, 3
4

.
Proof. For part (1), since E2
i = −1
4(Up −U †
p)2 =
1
2IN −1
4(U 2
p + (U †
p)2), we have
1
N Tr(E2
i ) =
1
2(1 −1
N Re Tr(U 2
p )) ∈[0, 1].
Cauchy–Schwarz for the Hilbert–Schmidt inner product gives the
bound | Re Tr(Ei(0)U(τ, 0)Ei(τ)U(τ, 0)†)| ≤∥Ei(0)∥HS∥Ei(τ)∥HS, whence |GCLM
E
(τ)| ≤GE(0) by
time-translation invariance. At β = 0, decomposing Tr(U 2) = χSym2(U) −χΛ2(U) on SU(N) gives
R
SU(N) Tr(U 2) dU = −δN,2 (since Λ2(CN) is trivial if and only if N = 2), yielding GE(0)|β=0 =
1
2(1 + δN,2
2 ) = 1
2 + δN,2
4 , proving (2).
For part (2), odd separations τ = 2k + 1 (0 ≤k ≤Nτ/2 −1) follow from site-plane Osterwalder–
Seiler time reflection Θ0 : t 7→−t (mod Nτ) across {t = 0} (and {t = Nτ/2}) [8].
Define
Ai,ab(U+) := (U(k, 0) Ei(0, k) U(k, 0)†)ab, which depends strictly on links in {0 ≤t ≤Nτ/2}. Un-
der Θ0, the temporal plaquette pid(0, k) spanning [k, k + 1] reflects to pid(0, −k −1) with reversed
orientation, so Θ0(Ei(0, k)) = −U †
(0,−k−1),dEi(0, −k −1)U(0,−k−1),d and Θ0(U(k, 0)) = U(0, −k)†,


HEAVY-QUARK COLOR-ELECTRIC CORRELATORS, CASIMIR IDENTITIES, AND 4D CONCENTRATION
3
whence Θ0(U(k, 0)) U †
(0,−k−1),d = U(0, −k−1)†. Using E†
i = Ei, we obtain Θ0(Ai,ab) = −(U(0, −k−
1)†Ei(0, −k−1)U(0, −k−1))ba, so summing over a, b, collapsing U(0, −k−1)U(k, 0) = U(k, −k−1),
and shifting time by +(k + 1) yields GCLM
E
(2k + 1) =
1
(d−1)N
P
i,a,b⟨Ai,abΘ0(Ai,ab)⟩≥0. Even sepa-
rations τ = 2k +2 (0 ≤k ≤Nτ/2−2) follow identically from link-plane reflection Θ1/2 : t 7→−t−1
(mod Nτ) across {t = −1
2} and {t = Nτ
2 −1
2} (after fixing temporal gauge U(x,−1),d = IN and
U(x,Nτ/2−1),d = IN on both cut slices, which is valid for Nτ ≥4 and decouples all cross-plane
Wilson weights with positive-definite kernels cR(β) > 0 [8]), mapping [k, k + 1] to [−k −2, −k −1]
at separation 2k + 2 and proving (3).
For part (3), Weyl integration on SU(2) gives G(1p)
E
(0) = (
R π
0 eβ cos θ sin2 θ dθ)−1 R π
0 eβ cos θ sin4 θ dθ.
Integrating the numerator by parts via eβ cos θ sin θ = −β−1 d
dθeβ cos θ gives 3
β
R π
0 eβ cos θ sin2 θ cos θ dθ,
whose ratio to the denominator equals 3
β⟨cos θ⟩1p = 3
β
I2(β)
I1(β) > 0; writing ak :=
(β/2)2k
k!(k+1)! > 0, the
power series gives 3
β
I2(β)
I1(β) = 3
4(P∞
k=0
2
k+2ak)/(P∞
k=0 ak) < 3
4 because
2
k+2 < 1 for all k ≥1, prov-
ing (4).
□
3. Exact SU(2) Closed-Ring Casimir Identity and Gauss-Law Saturation
Consider the exact Nτ-plaquette SU(2) closed ring (Nτ ≥2, β > 0) formed by plaquette
holonomies P0, . . . , PNτ−1 ∈SU(2) subject to the Bianchi constraint P0P1 · · · PNτ−1 = I2 (equiv-
alently, a 1 × Nτ cylinder in temporal gauge Ut = I2 with Pt = Ux(t)Ux(t + 1)†), with Wilson
partition function Zring(β; Nτ) :=
R
SU(2)Nτ −1 e
β
2
PNτ −1
t=0
Tr Pt dP0 · · · dPNτ−2. Write Et := 1
2i(Pt −P †
t ),
GE(0) := 1
2⟨Tr(E2
0)⟩ring, GCLM
E
(β; Nτ) := −1
2⟨Tr(E0E1)⟩ring, and define the Gauss-law/Bianchi sat-
uration ratio ρGL(β; Nτ) := (Nτ−1)GCLM
E
(β;Nτ)
GE(0)
. Recall cn(β) := 2
βIn+1(β) > 0, dn := n + 1, and the
spin-j (j = n/2) SU(2) quadratic Casimir C2(j) := j(j + 1) = n(n+2)
4
.
Theorem 3.1 (Exact SU(2) Casimir Identity, Bianchi Ceiling, and Weak-Coupling Saturation).
For the Nτ-plaquette SU(2) closed ring at every Nτ ≥2 and every β > 0:
(1) Exact perfect-square and Casimir identity:
With Zring = P∞
n=0 d2
ncn(β)Nτ and
weights wn := d2
ncn(β)Nτ /Zring > 0,
(5)
GCLM
E
(β; Nτ) =
P∞
n=1 n(n + 2) cn(β)Nτ−2cn−1(β) −cn+1(β)
2
4 Zring(β; Nτ)
= 4
β2 Ew(β;Nτ)

C2(j)

> 0.
(2) Exact Gauss-law/Bianchi ceiling: For every Nτ ≥2 and β > 0,
(6)
0 < GCLM
E
(β; Nτ) ≤
1
Nτ −1 GE(0)
(strict for Nτ ≥3, equality for Nτ = 2),
so ρGL(β; Nτ) ∈(0, 1) for all Nτ ≥3 and β > 0.
(3) Weak-coupling saturation and intermediate-coupling peak: For every Nτ ≥3,
(7)
lim
β→0+ GCLM
E
(β; Nτ) = 0,
lim
β→∞β GCLM
E
(β; Nτ) = 3
Nτ
,
lim
β→∞β GE(0) = 3(Nτ −1)
Nτ
,
lim
β→∞ρGL(β; Nτ) = 1.
Consequently, GCLM
E
(β; Nτ) attains a strictly positive global maximum on (0, ∞) (certified
near β = 3 for Nτ = 4 in Table 1: GCLM
E
(3; 4) ∈[0.115834, 0.115835]).
Proof. For part (1), using the SU(2) Cayley–Hamilton identity P +P † = (Tr P)I2 gives Tr(P0P1)+
Tr(P †
0P1) = (Tr P0)(Tr P1) and therefore −1
2 Tr(E0E1) = 1
2 Tr(P0P1) −p0p1 (pt := 1
2 Tr Pt). In-
serting δ(P0 · · · PNτ−1) = P∞
n=0 dnχn(P0 · · · PNτ−1) and e
β
2 Tr P = P
m dmcmχm(P) yields Zring =


4
LLUÍS ERIKSSON
P∞
n=0 d2
ncNτ
n
and Zring⟨p0p1⟩= P∞
n=0 d2
ncNτ−2
n
(c′
n)2 = 1
4
P∞
n=0 cNτ−2
n
(dn−1cn−1+dn+1cn+1)2 (d−1 :=
0). For ⟨1
2 Tr(P0P1)⟩, setting Q := P0P1 and integrating P0 first yields P
m dmc2
mχm(Q); multi-
plying by 1
2χ1(Q) and integrating Q against P
n dncNτ−2
n
χn(Q) via χ1χn = χn−1 + χn+1 gives
Zring⟨1
2 Tr(P0P1)⟩=
1
2
P∞
n=0 dncNτ−2
n
(dn−1c2
n−1 + dn+1c2
n+1).
For n = 0 the difference vanishes
(c2
1 −c2
1 = 0), while for n ≥1 substituting 2dn = dn−1 + dn+1 yields 1
4dn−1dn+1(cn−1 −cn+1)2 =
1
4n(n + 2)(cn−1 −cn+1)2, proving the first equality in (5). Applying the exact Bessel recurrence
In(β) −In+2(β) = 2(n+1)
β
In+1(β) gives cn−1(β) −cn+1(β) = 2dn
β cn(β), collapsing the numerator to
β−2 P∞
n=0 n(n + 2)d2
ncNτ
n
=
4
β2 ZringEw[C2(j)] > 0, proving (5).
For part (2), expanding the non-negative Hermitian square
1
2Nτ ⟨Tr((PNτ−1
t=0
Et)2)⟩= GE(0) −
(Nτ −1)GCLM
E
(β; Nτ) ≥0 (since Peter–Weyl integration over the remaining Nτ −2 holonomies
yields the identical bivariate marginal density proportional to P∞
n=0 dncn(β)Nτ−2χn(PaPb) for every
distinct pair (Pa, Pb)) proves (6).
For Nτ = 2, P1 = P †
0 gives E0 + E1 = 0 identically; for
Nτ ≥3, PNτ−1
t=0
Et is not identically zero on {P0 · · · PNτ−1 = I2} (e.g., P0 = P1 = exp(i 2π
3 σ3),
P2 = exp(i 2π
3 σ3) when Nτ = 3 has P Et = 3
√
3
2 σ3̸ = 0, padded by I2 for Nτ > 3), making the
inequality strict.
For part (3), as β →0+, wn = O(βnNτ ) gives GCLM
E
= O(βNτ−2) →0 for Nτ ≥3.
As
β →∞, parameterizing Pt = exp(iβ−1/2⃗ϕt ·⃗σ) (t = 0, . . . , Nτ −2) around Pt = I2 yields⃗
ϕNτ−1 = −PNτ−2
t=0⃗
ϕt + O(β−1/2) and Gaussian covariance E[ϕa,µϕb,ν] = δµν(δab −
1
Nτ ) (from
(INτ−1 + 11⊤)−1 = INτ−1 −
1
Nτ 11⊤). Since Et = β−1/2⃗ϕt ·⃗σ + O(β−3/2), Laplace asymptotics
gives βGE(0) →E[|⃗ϕ0|2] = 3(1 −
1
Nτ ) and βGCLM
E
→−E[⃗ϕ0 ·⃗ϕ1] =
3
Nτ , whence ρGL →1, prov-
ing (7).
□
4. Dynamical 4D QCD Bakry–Émery Electric-Correlator Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric =
N
2 I).
For Nf ∈Z≥0 degenerate dy-
namical Kogut–Susskind staggered quark flavors of bare mass m > 0 (D0(U) = mI + K0(U),
(K0ψ)(x) = 1
2
P4
µ=1 ηµ(x)(Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)), ηµ(x) := (−1)
P
ν<µ xν, dµdyn(U) ∝
e−SW (U)(det D0(U))Nf dU, β ≥0, γ := β/N2), recall κQCD := N( 1
2 −24γ) −Nf m+1
2m2 .
For
1 ≤τ ≤Nτ/2 −1, define the spacetime-averaged contact and τ-separated color-electric estimators
(8)
bGE(0) := 1
3V
X
x∈Λ
3
X
i=1
1
N Tr
Ei(x)2
,
bGCLM
E
(τ) := −1
3V
X
x∈Λ
3
X
i=1
1
N Re Tr
Ei(x) U(x + τ ˆe4, x) Ei(x + τ ˆe4) U(x + τ ˆe4, x)†
.
Theorem 4.1 (Dynamical 4D QCD Heavy-Quark Electric-Correlator Concentration). Let Λ =
TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0, and
set Kτ := 12(τ + 2)2 + 16. Then µdyn satisfies LSI(κQCD), and for every 1 ≤τ ≤Nτ/2 −1:
(1) Exact link-multiplicity Riemannian gradient ceilings: For every U ∈SU(N)|E|,
(9)


∇bGE(0)


2
HS ≤
16
3NV ,


∇bGCLM
E
(τ)


2
HS ≤
Kτ
3NV = 12(τ + 2)2 + 16
3NV
.


HEAVY-QUARK COLOR-ELECTRIC CORRELATORS, CASIMIR IDENTITIES, AND 4D CONCENTRATION
5
(2) Volume-uniform O(1/N2) variance ceilings and Herbst concentration: For all
t > 0, with c0 := 3NκQCD
32
and cτ := 3NκQCD
2Kτ
,
(10)
V Varµdyn
 bGE(0)

≤
16
3NκQCD
,
µdyn


 bGE(0) −E bGE(0)


 ≥t

≤2 exp
−c0V t2
,
V Varµdyn
 bGCLM
E
(τ)

≤
Kτ
3NκQCD
,
µdyn


 bGCLM
E
(τ) −E bGCLM
E
(τ)


 ≥t

≤2 exp
−cτV t2
.
Proof. In d = 4 (Nτ, Ns ≥4 even), Ric = N
2 I, | Hess SW [X, X]| ≤24γN∥X∥2
HS, and each staggered
flavor obeys | Hess(−ln det D0)[X, X]| ≤m+1
2m2 ∥X∥2
HS (via disjoint 2|E| hopping blocks and chiral
trace annihilation), so Bakry–Émery proves LSI(κQCD) [1].
For part (1), writing
1
N Tr(E2
p) =
1
2 −
1
2N Re Tr(U 2
p ), each link of a temporal plaquette p ∈
Pτ satisfies |∂Xe( 1
2N Re Tr(U 2
p ))| =
1
N | Re Tr(U 2
p e
Xe)| ≤
1
√
N ∥Xe∥HS. Each of the 3V spatial links
enters 2 temporal plaquettes (contributing 3V ·
4
9NV 2 =
4
3NV ), and each of the V temporal links
enters 6 temporal plaquettes (contributing V ·
36
9NV 2 =
4
NV ), totaling
16
3NV . For bGCLM
E
(τ), since
∥Ei∥op ≤1, each link occurrence inside Ei(x) or Ei(x + τ ˆe4) contributes at most
1
√
N ∥Xe∥HS to
|∂Xe( 1
N Re Tr(· · · ))|, while each temporal link occurrence inside U(x+τ ˆe4, x) (appearing twice, as U
and U †) contributes at most
2
√
N ∥Xe∥HS. Each of the 3V spatial links enters 4 electric-field factors
across all 3V summands (2 as Ei(x) and 2 as Ei(x + τ ˆe4)), contributing 3V ·
16
9NV 2 =
16
3NV . Each of
the V temporal links enters 12 electric-field factors (6 at x, 6 at x+τ ˆe4) plus 3τ Wilson-line factors
(contributing 6τ units of
1
√
N ), totaling
12+6τ
3V
√
N = 2(τ+2)
V
√
N
and summing to V · 4(τ+2)2
NV 2
= 4(τ+2)2
NV
.
Adding spatial and temporal contributions gives
16
3NV + 4(τ+2)2
NV
= 12(τ+2)2+16
3NV
, proving (9), and
Poincaré + Herbst [5] yield (10).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by the Python script certify_heavy_
quark_diffusion.py in true 140-digit interval arithmetic (mp.mp.dps = 140, mp.iv.dps = 140)
with zero black-box special functions and zero quadrature: Iν(β) are enclosed via 120-term power
series plus geometric tails, and the exact SU(2) closed-ring series (5) are enclosed via 65 harmonics
plus a rigorous tail bound (< 3.2 × 10−91 at β = 12, Nτ = 4). Every bound is rounded outward
at scale 1012 (archived in certs_heavy_quark_diffusion.json) and outward to 6 decimals in
Tables 1–3. The standalone zero-import Lean 4.36.0 file HeavyQuarkDiffusionCerts.lean checks
all 22 scaled rows, the strict Bianchi ceiling (Nτ −1)GCLM
E
< GE(0), the certified grid peak near
β = 3, monotone Gauss-law saturation ρGL, Nτ-decay, and 4D large-N concentration across 6
theorems under lean with -DwarningAsError=true, 0 sorry, and 0 axioms (analytic proofs are
in Sections 2–4). Four independent pytest checks verify Table 1 against 3.5 × 105-sample direct
Haar Monte Carlo on the Nτ = 4 SU(2) ring, check (4) by 64-point Gauss–Legendre quadrature,
validate both 4D Riemannian gradient ceilings (9) at τ = 1 by central finite differences on a 4 × 23
SU(3) torus, and independently recompute all 22 JSON rows at 100-digit precision.
6. Scope and Limitations
(1) Euclidean lattice correlator vs. continuum transport coeﬀicient κHQ: Extracting
the real-time heavy-quark momentum diffusion coeﬀicient κHQ = limω→0 2T
ω ρE(ω) from
Euclidean lattice data GCLM
E
(τ) requires ill-posed spectral inversion and continuum renor-
malization [2, 6], which remain outside our Euclidean finite-lattice bounds.


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit exact Nτ = 4 SU(2) closed-ring contact electric energy
GE(0), Casimir electric correlator GCLM
E
(β; 4) (peaking near β = 3), and Gauss-law
saturation ratio ρGL = 3GCLM
E
/GE(0) ↗1 (Theorem 3.1, outward-rounded to 6
decimals).
β
GE(0)
GCLM
E
(β; 4)
ρGL(β; 4)
1/2
[0.742077, 0.742078]
[0.011237, 0.011238]
[0.045431, 0.045432]
1
[0.717501, 0.717502]
[0.039584, 0.039585]
[0.165509, 0.165510]
2
[0.624712, 0.624713]
[0.097407, 0.097408]
[0.467772, 0.467773]
5/2
[0.569586, 0.569587]
[0.111226, 0.111227]
[0.585828, 0.585829]
3
[0.517337, 0.517338]
[0.115834, 0.115835]
[0.671713, 0.671714]
7/2
[0.470691, 0.470692]
[0.114901, 0.114902]
[0.732336, 0.732337]
4
[0.430115, 0.430116]
[0.111194, 0.111195]
[0.775567, 0.775568]
6
[0.315702, 0.315703]
[0.091045, 0.091046]
[0.865168, 0.865169]
8
[0.247793, 0.247794]
[0.074658, 0.074659]
[0.903884, 0.903885]
12
[0.172591, 0.172592]
[0.054020, 0.054021]
[0.938999, 0.939000]
Table 2. Certified 140-digit Nτ-scaling decay of GCLM
E
(3; Nτ) and ρGL(3; Nτ) at
fixed β = 3 (Theorem 3.1).
Nτ
GE(0)
GCLM
E
(3; Nτ)
ρGL(3; Nτ)
3
[0.477035, 0.477036]
[0.200163, 0.200164]
[0.839197, 0.839198]
4
[0.517337, 0.517338]
[0.115834, 0.115835]
[0.671713, 0.671714]
6
[0.550594, 0.550595]
[0.040829, 0.040830]
[0.370771, 0.370772]
8
[0.562049, 0.562050]
[0.013922, 0.013923]
[0.173392, 0.173393]
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2, τ =
1, K1 = 124) heavy-quark electric-correlator variance ceilings V Var( bGE(0)) ≤
16
3NκQCD , V Var( bGCLM
E
(1)) ≤
124
3NκQCD , and Herbst rates c0, c1 (Theorem 4.1).
N
γ
m
κQCD ≥
V Var( bGE(0)) ≤
c0 ≥
V Var( bGCLM
E
(1)) ≤
c1 ≥
3
1/200
3
0.695555
2.555911
0.195624
19.808307
0.025241
3
1/100
3
0.335555
5.298014
0.094374
41.059603
0.012177
3
1/100
4
0.467499
3.802734
0.131484
29.471183
0.016965
3
1/80
4
0.287499
6.183575
0.080859
47.922706
0.010433
4
1/100
3
0.595555
2.238806
0.223333
17.350747
0.028817
4
1/100
4
0.727500
1.832761
0.272812
14.203895
0.035201
6
1/100
3
1.115555
0.796813
0.627499
6.175299
0.080967
8
1/100
3
1.635555
0.407609
1.226666
3.158968
0.158279
(2) Strong-coupling Bakry–Émery window and continuum physics: Theorem 2.1 holds
at every β > 0, whereas Theorem 4.1 operates strictly inside the strong-coupling heavy-
quark Bakry–Émery window (γ < 1/48). Proving continuum heavy-quark transport co-
eﬀicients or a 4D Yang–Mills mass gap at weak coupling remains completely open; no
continuum mass-gap claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. S. Caron-Huot, M. Laine, and G. D. Moore, A way to estimate the heavy quark thermalization rate from the lattice,
Journal of High Energy Physics 2009 (2009), no. 04, 053.


HEAVY-QUARK COLOR-ELECTRIC CORRELATORS, CASIMIR IDENTITIES, AND 4D CONCENTRATION
7
β
SU(2) Ring Electric Correlator
0
2
4
6
8
10
12
0
1
2
3
20 GCLM
E
(peak β ≈3)
2.5 ρGL (↗2.5)
(a) SU(2) Ring (Nτ = 4)
N
4D Electric Concentration
3
4
6
8
0
1
2
3
17 c1 (Θ(N2))
V Var( bGCLM
E
)/18
(b) 4D QCD (Nf = 2, m = 3, τ = 1)
Figure 1. (a) Exact Nτ
= 4 SU(2) closed-ring scaled color-electric correla-
tor 20 GCLM
E
(β; 4) peaking near β = 3 and scaled Gauss-law saturation ratio
2.5 ρGL(β; 4) ↗2.5 (Table 1, Theorem 3.1).
(b) Dynamical 4D QCD (Nf = 2,
γ = 1/100, m = 3, τ = 1, Table 3) Θ(N2) Herbst rate 17 c1 and O(1/N2) variance
ceiling V Var( bGCLM
E
(1))/18 (Theorem 4.1).
3. M. Foster and C. Michael, Hadrons with a heavy color-adjoint particle, Physical Review D 59 (1999), no. 9, 094509.
4. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
5. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
6. Harvey B. Meyer, Transport properties of the quark-gluon plasma: A lattice QCD perspective, European Physical
Journal A 47 (2011), no. 7, 86.
7. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
8. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-47WHADJFVB9P8AHR/
