# Exact Non-Perturbative Bounds for Transfer-Matrix Correlators, Effective-Mass Monotonicity, and Signal-to-Noise Ceilings in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/](https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/ARR-2026-66KQKQ08698FSAPJ-v1.pdf](https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/ARR-2026-66KQKQ08698FSAPJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-66KQKQ08698FSAPJ` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** transfer matrix positivity, effective mass monotonicity, Lepage-Parisi signal-to-noise problem, glueball correlators, Clebsch-Gordan character expansion, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24670968](https://doi.org/10.5281/zenodo.24670968) · **ARK:** [ark:/77985/a1arr202666kqkq08698fsapj.v1](https://n2t.net/ark:/77985/a1arr202666kqkq08698fsapj.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Transfer-Matrix Correlators, Effective-Mass Monotonicity, and Signal-to-Noise Ceilings in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-66KQKQ08698FSAPJ (v1). https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/ https://doi.org/10.5281/zenodo.24670968

```bibtex
@article{arr_2026_66kqkq08698fsapj,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Transfer-Matrix Correlators, Effective-Mass Monotonicity, and Signal-to-Noise Ceilings in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-66KQKQ08698FSAPJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/},
  doi     = {10.5281/zenodo.24670968},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems governing Euclidean two-point correlators, effective masses, and the Lepage-Parisi signal-to-noise (StN) problem in SU(N) lattice gauge theory (N >= 2) and dynamical staggered lattice QCD on even periodic tori: (1) for any symmetry-odd time-slice observable at every beta > 0 and finite even N_tau >= 4, transfer-matrix positivity yields log-convexity C(t)^2 <= C(t-1)C(t+1), monotonic effective-mass descent on 0 <= t <= N_tau/2 - 1, and universal StN ceiling StN_O(t) <= C(t)/sqrt(C(0)^2 - C(t)^2); (2) on the 2D SU(2) cylinder, exact Clebsch-Gordan decomposition chi_{1/2}^2 = chi_0 + chi_1 yields closed-form StN_{1/2}(t) and multi-state effective-mass monotonicity; and (3) in full dynamical 4D QCD inside the Bakry-Emery window kappa_QCD > 0, time-averaged 2++ shear-glueball correlators satisfy Var(C_hat_G(t)) <= 2304/(N^2 V V_s kappa_QCD^2) and Herbst sub-Gaussian concentration. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR TRANSFER-MATRIX
CORRELATORS, EFFECTIVE-MASS MONOTONICITY, AND
SIGNAL-TO-NOISE CEILINGS IN SU(N) LATTICE GAUGE THEORY AND
QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems governing
Euclidean two-point correlators, effective masses, and the Lepage–Parisi signal-to-noise (StN) prob-
lem in SU(N) lattice gauge theory (N ≥2) and dynamical staggered lattice QCD on even periodic
tori Λ = TNτ ×Td−1
Ns . First (Theorem 2.1), for any real-valued, gauge-invariant, symmetry-odd time-
slice observable O(τ) in pure SU(N) Wilson gauge theory at every positive coupling β > 0 and every
finite even temporal extent Nτ ≥4, transfer-matrix positivity yields exact correlator log-convexity
C(t)2 ≤C(t −1)C(t + 1), monotonic non-increasing effective mass meﬀ(t) = ln(C(t)/C(t + 1)) ≥0
on 0 ≤t ≤Nτ/2 −1 (converging monotonically from above to the ground-state gap E1 as
Nτ →∞), and via diagonal spectral Jensen’s inequality the exact non-asymptotic signal-to-noise
ceiling StNO(t) ≤C(t)/
p
C(0)2 −C(t)2 (≤(e2E1t−1)−1/2 as Nτ →∞). Second (Theorem 3.1), on
the 2D SU(2) cylinder TNτ × TL (Nτ →∞), the exact character transfer matrix with eigenvalues
ρj(β)L = (I2j+1(β)/I1(β))L and the Clebsch–Gordan identity χ2
1/2 = χ0 + χ1 yield the closed-form
signal-to-noise law StN1/2(t; L, β) = ρLt
1/2/
q
1 + ρLt
1 −ρ2Lt
1/2 (strictly below the Theorem 2.1 ceiling
by the adjoint j = 1 variance excess ρLt
1
> 0), together with a multi-state center-odd operator Oα =
χ1/2 + αχ3/2 obeying strict monotonicity E1/2 < m(α)
eﬀ(t + 1) < m(α)
eﬀ(t) < E1/2 + ln(1 + α2e−∆E t).
Third (Theorem 4.1), in full dynamical 4D SU(N) lattice QCD (Nf ≥0 staggered flavors of masses
mf > 0) inside the Bakry–Émery window κQCD = N( 1
2 −24γ)−PNf
f=1
mf +1
2m2
f
> 0 (γ = β/N 2), we es-
tablish exact volume- and color-scaling ceilings for the 2++ spatial shear-glueball time-slice operator
G(τ) and its time-averaged empirical correlator bCG(t) = N −1
τ
P
τ G(τ +t)G(τ): CG(0) ≤
24
NVsκQCD ,
Var( bCG(t)) ≤
2304
N2V Vsκ2
QCD (capturing exact O(N −4N −1
τ
V −2
s
) scaling), and Herbst sub-Gaussian
concentration at per-site rate cC = NκQCD/768 (exponent −cCV δ2). Analytic proofs appear in
Sections 2–4; 22 discrete benchmark rows are certified at 140-digit mpmath.iv precision (power
series with geometric tail remainders, zero black-box special functions) and checked in standalone
zero-axiom Lean 4.36.0.
1. Introduction
Extracting hadron and glueball masses from Euclidean two-point correlators C(t) = ⟨O(t)O(0)⟩
is the foundational numerical task of lattice QCD [9, 2]. Two structural phenomena control ev-
ery lattice spectroscopy calculation: first, excited-state contamination causes the finite-time ef-
fective mass meﬀ(t) = ln(C(t)/C(t + 1)) to approach the ground-state energy E1 monotonically
from above [6, 8]; second, the Parisi–Lepage signal-to-noise (StN) degradation causes the relative
statistical error of C(t) to grow exponentially with Euclidean separation t because the variance
correlator ⟨O(t)2O(0)2⟩couples to lower-energy even states—most severely the vacuum itself when
O is symmetry-odd [7, 4].
While Parisi–Lepage scaling is universally invoked asymptotically at large t, exact non-asymptotic
finite-Nτ ceilings, closed-form two-dimensional benchmarks displaying exact Clebsch–Gordan vari-
ance channels, and full dynamical 4D non-perturbative concentration bounds on time-averaged
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
empirical correlators bC(t) are rarely formulated as sharp, cluster-expansion-free theorems. Here we
establish three such results:
(1) All-coupling transfer-matrix convexity and StN ceiling (Theorem 2.1): Using
Osterwalder–Seiler transfer-matrix positivity [6] and a diagonal spectral Jensen bound, we
prove log-convexity of C(t), monotonic effective-mass descent on 0 ≤t ≤Nτ/2 −1, and the
non-asymptotic ceiling StNO(t) ≤C(t)/
p
C(0)2 −C(t)2 for every symmetry-odd observable
at every β > 0 and every finite even Nτ ≥4.
(2) Exact 2D SU(2) StN law and multi-state effective mass (Theorem 3.1): On the 2D
SU(2) cylinder [5], we evaluate StN1/2(t; L, β) in closed form via χ2
1/2 = χ0 + χ1 and certify
strict effective-mass monotonicity and excited-state decay envelopes for Oα = χ1/2 +αχ3/2.
(3) Full dynamical 4D QCD Bakry–Émery shear-glueball correlator concentration
(Theorem 4.1): Within the dynamical Bakry–Émery curvature window [1, 3], exploiting
the disjoint spatial-link support of distinct time slices yields an exact O(N−4N−1
τ
V −2
s
)
Poincaré variance ceiling and Herbst sub-Gaussian tail bounds for the time-averaged 2++
shear-glueball correlator bCG(t).
2. All-Coupling Transfer-Matrix Convexity and Universal StN Ceiling
Consider pure SU(N) Wilson lattice gauge theory (N ≥2, β > 0) on a d-dimensional even
periodic hypercubic torus Λ = TNτ × Td−1
Ns
(d ≥2, Nτ ≥4 even, Vs = Nd−1
s
, V = NτVs), with
normalized Haar measure dU = Q
e∈E dµHaar(Ue) and Wilson plaquette action
(1)
SW (U) := β
X
p∈P

1 −1
N Re Tr Up

,
summed over unoriented plaquettes p = (x; µν) (1 ≤µ < ν ≤d) with holonomy Ux,µν =
Ux,µUx+ˆµ,νU †
x+ˆν,µU †
x,ν. In temporal gauge on the finite spatial slice Td−1
Ns , the Wilson gauge theory
admits a bounded, strictly positive, self-adjoint transfer matrix T on the physical gauge-invariant
Hilbert space Hphys with discrete spectrum {e−En}n≥0 (0 = E0 ≤E1 ≤E2 ≤. . . after shifting by
the ground-state energy) and partition function ZNτ = Tr(T Nτ ) = P
n≥0 e−EnNτ [6, 8].
Let O(τ) (τ ∈ZNτ ) be any non-trivial, real-valued, gauge-invariant observable supported exclu-
sively on spatial links of time slice τ (represented by a bounded self-adjoint multiplication operator
ˆO on Hphys) that is symmetry-odd under an exact symmetry of SW and dU (such as center symmetry
ZN for a Polyakov loop, or spatial 1 ↔2 axis swap for a 2++ shear glueball), so that ⟨O(τ)⟩β = 0.
Define the Euclidean two-point correlator, effective mass, single-configuration variance correlator,
and signal-to-noise ratio for t ∈{0, 1, . . . , Nτ −1}:
C(t) := ⟨O(t)O(0)⟩β = Tr(T Nτ−t ˆOT t ˆO)
Tr(T Nτ )
,
meﬀ(t) := ln
C(t)
C(t + 1),
VO(t) := Varβ
O(t)O(0)

= ⟨O(t)2O(0)2⟩β −C(t)2,
StNO(t) :=
C(t)
p
VO(t)
.
(2)
Theorem 2.1 (All-Coupling Log-Convexity, Effective-Mass Descent, and StN Ceiling). For every
d ≥2, N ≥2, positive coupling β > 0, finite even Nτ ≥4, and non-trivial symmetry-odd time-slice
observable O(τ) with C(0) > 0:
(1) Positivity, symmetry, and log-convexity: For every t ∈{0, 1, . . . , Nτ}, C(Nτ −t) =
C(t) > 0, and for every 1 ≤t ≤Nτ −1,
(3)
C(t)2 ≤C(t −1) C(t + 1).


TRANSFER-MATRIX CORRELATORS, EFFECTIVE MASS, AND SIGNAL-TO-NOISE
3
(2) Monotonic effective-mass descent: The effective mass meﬀ(t) is non-negative and
monotonically non-increasing on the half-torus:
(4)
meﬀ(0) ≥meﬀ(1) ≥· · · ≥meﬀ
Nτ
2 −1

≥0.
In the zero-temperature limit Nτ →∞, C∞(t) = P
n≥1 |cn|2e−Ent (cn = ⟨n| ˆO|0⟩), whence
meﬀ(t) ≥meﬀ(t + 1) ≥E1 for all t ≥0 and limt→∞meﬀ(t) = E1 whenever c1̸ = 0 (with
strict inequalities whenever two distinct energy levels contribute).
(3) Universal non-asymptotic Lepage–Parisi StN ceiling: For every finite even Nτ ≥4
and every t ∈{0, 1, . . . , Nτ},
(5)
⟨O(t)2O(0)2⟩β ≥C(0)2,
VO(t) ≥C(0)2 −C(t)2.
Consequently, whenever 0 < C(t) < C(0),
(6)
StNO(t) ≤
C(t)
p
C(0)2 −C(t)2 =
C(t)/C(0)
q
1 −
C(t)/C(0)
2 ,
and in the zero-temperature limit Nτ →∞(where C∞(t) ≤C∞(0)e−E1t),
(7)
StNO(t) ≤
e−E1t
√
1 −e−2E1t =
1
√
e2E1t −1
(∀t ≥1).
Proof. In an orthonormal eigenbasis {|m⟩} of T with T|m⟩= e−Em|m⟩,
C(t) =
X
m,n
amn(t),
amn(t) := |⟨m| ˆO|n⟩|2
ZNτ
e−Em(Nτ−t)e−Ent ≥0.
Swapping (m, n) gives C(Nτ −t) = C(t), and C(0) > 0 implies some amn(0) > 0, hence C(t) > 0
for all t.
For 1 ≤t ≤Nτ −1, amn(t)2 = amn(t −1) amn(t + 1) term by term, so Cauchy–
Schwarz on the double sum yields (3). Taking logarithms gives meﬀ(t −1) = ln(C(t −1)/C(t)) ≥
ln(C(t)/C(t + 1)) = meﬀ(t).
At t = Nτ/2, symmetry C(Nτ/2 −1) = C(Nτ/2 + 1) combined
with (3) gives C(Nτ/2)2 ≤C(Nτ/2 −1)2, so C(Nτ/2 −1) ≥C(Nτ/2) and meﬀ(Nτ/2 −1) ≥0,
proving (4). As Nτ →∞(assuming unique vacuum E0 = 0 < E1 and ⟨0| ˆO|0⟩= 0 by symmetry),
C∞(t) = P
n≥1 |cn|2e−Ent gives C∞(t)/C∞(t + 1) ≥eE1 with equality iff a single energy level
contributes, establishing part (2).
For part (3), expand ⟨O(t)2O(0)2⟩β in the same eigenbasis of T, discard all non-negative off-
diagonal terms (m̸ = n), and apply Jensen’s inequality with probability weights pm := e−EmNτ /ZNτ
to the real diagonal matrix elements dm := ⟨m| ˆO2|m⟩≥0:
⟨O(t)2O(0)2⟩β =
1
ZNτ
X
m,n
|⟨m| ˆO2|n⟩|2e−Em(Nτ−t)e−Ent
≥
X
m
pmd2
m ≥
 X
m
pmdm
!2
= ⟨O(0)2⟩2
β = C(0)2.
Subtracting C(t)2 gives (5), from which (6) and (7) follow immediately since x 7→x/
√
1 −x2 is
strictly increasing on (0, 1).
□
3. Exact 2D SU(2) Clebsch–Gordan StN Law and Multi-State Effective Mass
In two dimensions (d = 2, N = 2), pure SU(2) Wilson gauge theory on the periodic cylinder TNτ ×
TL (L ≥1) is solved exactly by the Migdal character expansion [5]. For SU(2), irreducible characters


4
LLUÍS ERIKSSON
χj(ϕ) = sin((2j+1)ϕ)
sin ϕ
(j ∈1
2Z≥0, ϕ ∈[0, π]) form an orthonormal basis of L2(SU(2)/Ad, 2
π sin2 ϕ dϕ),
and the single-plaquette Boltzmann weight expands as
(8)
e−β(1−cos ϕ) = e−β
∞
X
n=0
(n + 1) cn(β) χn/2(ϕ),
cn(β) := 2
β In+1(β),
where Iν(β) = P
k≥0
(β/2)ν+2k
k!(ν+k)! . Integrating out all L timelike links in a single time-step strip of
spatial circumference L via the orthogonality identities
R
SU(2) χj(AU)χj′(U †B) dU =
δj,j′
2j+1χj(AB)
and
R
SU(2) χj(AUBU †) dU =
1
2j+1χj(A)χj(B) cancels all L factors of (n + 1) and yields the exact
strip transfer kernel between spatial Polyakov loops P(τ), P(τ + 1) ∈SU(2):
(9)
KL
P(τ), P(τ + 1)

= e−βL
X
j∈1
2 Z≥0
 2
β I2j+1(β)
L
χj
P(τ)

χj
P(τ + 1)

.
Normalizing by the vacuum (j = 0) eigenvalue e−βL( 2
βI1(β))L, the normalized transfer matrix eTL
is diagonal in {χj} with exact eigenvalues and energy levels
(10)
eTLχj = ρj(β)Lχj,
ρj(β) := I2j+1(β)
I1(β)
∈(0, 1)
j ≥1
2

,
Ej(β, L) := L ln
I1(β)
I2j+1(β) > 0.
Because Iν+1(β) < Iν(β) for every ν ≥0 and β > 0, the spectrum is strictly ordered: 0 = E0 <
E1/2 < E1 < E3/2 < . . . .
Theorem 3.1 (Exact 2D SU(2) Signal-to-Noise Law and Multi-State Effective Mass). On the
zero-temperature 2D SU(2) cylinder (Nτ →∞, spatial circumference L ≥1, β > 0):
(1) Exact fundamental Polyakov-loop StN law: The center-odd fundamental Polyakov-
loop observable O1/2(τ) := χ1/2(P(τ)) satisfies C1/2(0) = 1, C1/2(t) = ρ1/2(β)Lt = e−E1/2t,
exact variance V1/2(t) = 1 + ρ1(β)Lt −ρ1/2(β)2Lt, and exact signal-to-noise ratio
(11)
StN1/2(t; L, β) =
ρ1/2(β)Lt
q
1 + ρ1(β)Lt −ρ1/2(β)2Lt <
ρ1/2(β)Lt
q
1 −ρ1/2(β)2Lt =
1
p
e2E1/2t −1
(∀t ≥1).
(2) Exact multi-state effective-mass monotonicity and decay envelope: For any α̸ =
0, the center-odd two-state operator Oα(τ) := χ1/2(P(τ)) + α χ3/2(P(τ)) has correlator
Cα(t) = ρ1/2(β)Lt + α2ρ3/2(β)Lt and exact effective mass
(12)
m(α)
eﬀ(t) = E1/2 + ln
1 + α2e−∆E t
1 + α2e−∆E (t+1) ,
∆E := E3/2 −E1/2 = L ln I2(β)
I4(β) > 0,
which obeys strict monotonic descent and the exponential excited-state ceiling
(13)
E1/2 < m(α)
eﬀ(t + 1) < m(α)
eﬀ(t) < E1/2 + ln
1 + α2e−∆E t
(∀t ≥0).
Proof. For part (1), orthonormality of χ1/2 and χ0 = 1 yields C1/2(t) = ⟨χ1/2| eT t
L|χ1/2⟩= ρ1/2(β)Lt.
By the SU(2) Clebsch–Gordan decomposition 1
2 ⊗1
2 = 0 ⊕1, we have χ2
1/2 = χ0 + χ1 pointwise, so
⟨O1/2(t)2O1/2(0)2⟩∞= ⟨χ0 + χ1| eT t
L|χ0 + χ1⟩= 1 + ρ1(β)Lt.
Subtracting C1/2(t)2 = ρ1/2(β)2Lt gives V1/2(t) and (11), with strict inequality against (7) because
ρ1(β)Lt > 0.
For part (2), orthogonality of χ1/2 and χ3/2 gives Cα(t) = ⟨χ1/2 + αχ3/2| eT t
L|χ1/2 + αχ3/2⟩=
e−E1/2t + α2e−E3/2t, yielding (12). Setting xt := α2e−∆E t > 0 and r := e−∆E ∈(0, 1), the excess


TRANSFER-MATRIX CORRELATORS, EFFECTIVE MASS, AND SIGNAL-TO-NOISE
5
ln 1+xt
1+rxt is strictly positive, strictly less than ln(1 + xt) (since 1 + rxt > 1), and strictly increasing
in xt (derivative
1−r
(1+x)(1+rx) > 0), hence strictly decreasing in t, proving (13).
□
4. Dynamical 4D QCD Bakry–Émery Glueball Correlator Concentration
We now turn to full dynamical 4D SU(N) lattice QCD on Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even,
Vs = N3
s , V = NτVs, |E| = 4V ) with Nf ≥0 dynamical staggered quark flavors of bare masses
m1, . . . , mNf > 0. Recall the staggered Dirac operator Dst(U; mf) = mfI+̸ Dst(U), where
(14)
̸
Dst(U)ψ

(x) := 1
2
4
X
µ=1
ηµ(x)

Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)

,
ηµ(x) := (−1)
∑
ν<µ xν,
and the positive dynamical probability measure dµdyn(U) ∝e−SW (U) QNf
f=1 det Dst(U; mf) dU.
Equip MΛ = SU(N)|E| with the Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (RicMΛ =
N
2 I) and define the Bakry–Émery curvature margin
(15)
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
On each time slice τ ∈ZNτ , define the zero-momentum 2++ spatial shear-glueball operator G(τ)
and its time-slice-averaged empirical correlator bCG(t):
G(τ) := 1
Vs
X
x∈T3
Ns

1 −1
N Re Tr U(x,τ),13

−

1 −1
N Re Tr U(x,τ),23

∈[−2, 2],
bCG(t) := 1
Nτ
Nτ−1
X
τ=0
G(τ + t) G(τ),
CG(t) := Eµdyn
 bCG(t)

= ⟨G(t) G(0)⟩µdyn.
(16)
Under the spatial axis swap x1 ↔x2 intertwined with S12(x) = (−1)x1x2, both SW (U) and
det Dst(U; mf) are invariant while G(τ) 7→−G(τ), so ⟨G(τ)⟩µdyn = 0 identically for every β ≥0
and Nf ≥0.
Theorem 4.1 (Dynamical 4D QCD Shear-Glueball Correlator Variance and Concentration). Let
Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ≥0, m1, . . . , mNf > 0, and γ = β/N2 ≥0 satisfy
κQCD > 0.
Then µdyn satisfies LSI(κQCD) and the Poincaré inequality with gap ≥κQCD, and
uniformly over all Nτ, Ns ≥4 and every separation t ∈{0, 1, . . . , Nτ −1}:
(1) Single-slice glueball variance and zero-lag correlator ceiling:
(17)


CG(t)


 ≤CG(0) = Varµdyn
G(0)

≤
24
NVsκQCD
.
(2) Exact O(N−4N−1
τ
V −2
s
) empirical correlator variance ceiling:
(18)
Varµdyn
 bCG(t)

≤
96
NV κQCD
CG(0) ≤
2304
N2V Vsκ2
QCD
.
(3) Herbst sub-Gaussian concentration: For every δ > 0,
µdyn
|G(τ)| ≥δ

≤2 exp

−NVsκQCD
48
δ2

,
µdyn


 bCG(t) −CG(t)


 ≥δ

≤2 exp

−NV κQCD
768
δ2

.
(19)


6
LLUÍS ERIKSSON
Proof. The gauge Hessian satisfies | Hess SW (X, X)| ≤24γN∥X∥2
HS (6 unoriented plaquettes per
link, 4 links per plaquette). For each staggered flavor Df(s) = mfI + K(s) along Ue(s) = UeesXe,
pairwise disjointness of the 2|E| hopping blocks (Nτ, Ns ≥4) gives ∥K′∥2
HS =
1
2∥X∥2
HS and
| Tr((D−1
f K′)2)| ≤
1
2m2
f ∥X∥2
HS; splitting D−1
f
= Hf + Af into Hermitian Hf = mf(m2
fI −K2)−1
and anti-Hermitian Af = −(m2
fI −K2)−1K yields Tr(HfK′′(0)) = 0 by chiral anticommutation
(ϵHfϵ = Hf, ϵK′′(0)ϵ = −K′′(0)), with ∥Af∥op ≤
1
2mf and ∥K′′(0)∥1 ≤∥X∥2
HS, so | Tr(D−1
f K′′)| ≤
1
2mf ∥X∥2
HS. Thus RicMΛ + Hess VQCD ≥κQCDI, yielding LSI(κQCD) and the Poincaré inequal-
ity [1].
Because G(τ) depends solely on spatial links of time slice τ, its gradient vanishes on all timelike
links and on all other time slices. Each single-plaquette gradient component has Hilbert–Schmidt
norm at most N−1/2. At any spatial site x on slice τ, a link in direction 1 lies in 2 plaquettes of the
(1, 3) plane, a link in direction 2 lies in 2 plaquettes of the (2, 3) plane, and a link in direction 3 lies
in 2 plaquettes of (1, 3) and 2 plaquettes of (2, 3) (4 plaquettes total). By the triangle inequality
and summing over all Vs spatial sites on slice τ,
(20)
∥∇G(τ)∥2
HS ≤Vs · 22 + 22 + 42
NV 2
s
=
24
NVs
.
Since ⟨G(τ)⟩µdyn = 0, the Poincaré inequality and Cauchy–Schwarz give (17), and Herbst’s argu-
ment [3] gives the first tail bound in (19).
Now differentiate bCG(t) on the spatial links of time slice s ∈ZNτ :
∇s bCG(t) = 1
Nτ
G(s + t) + G(s −t)

∇sG(s).
Because distinct time slices s have pairwise disjoint spatial link sets,
(21) ∥∇bCG(t)∥2
HS =
Nτ−1
X
s=0
G(s + t) + G(s −t)
2
N2τ
∥∇sG(s)∥2
HS ≤
24
NVsN2τ
Nτ−1
X
s=0
G(s+t)+G(s−t)
2.
Taking expectations in (21) and applying (a + b)2 ≤2a2 + 2b2 together with time-translation
invariance E[G(s±t)2] = CG(0) yields E[∥∇bCG(t)∥2
HS] ≤
96
NV CG(0); applying the Poincaré inequality
and substituting (17) proves (18). Finally, the pointwise bound |G(s ± t)| ≤2 in (21) gives the
uniform Lipschitz cap ∥∇bCG(t)∥2
HS ≤
24·16
NVsNτ =
384
NV , from which Herbst’s bound µdyn(| bCG(t) −
CG(t)| ≥δ) ≤2 exp(−κQCD
2L2 δ2) establishes the second inequality in (19).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_correlator_stn.py in
true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero quadrature: I1, I2, I3, I4 are enclosed directly from 100-term exact power se-
ries with rigorous geometric tail remainders. Every bound is rounded outward at integer scale
1012 (archived in certs_correlator_stn.json) and then outward to 6 decimals in Tables 1–3.
The standalone zero-import Lean 4.36.0 kernel CorrelatorStnCerts.lean mechanically verifies
all 22 scaled rows, strict StN decay, strict multi-state effective-mass descent, and 4D large-N im-
provement under lean -DwarningAsError=true with 0 sorry and 0 axioms (the analytic proofs
of Theorems 2.1–4.1 remain paper-level in Sections 2–4). Four independent pytest checks ver-
ify Theorem 2.1 on random positive transfer matrices at Nτ ∈{6, 8, 10}, cross-check Tables 1–2
via 64-point Gauss–Legendre Weyl quadrature, validate (20) and (21) on random 4D 24 SU(3)
configurations, and independently recompute all 22 JSON rows at 100-digit precision.


TRANSFER-MATRIX CORRELATORS, EFFECTIVE MASS, AND SIGNAL-TO-NOISE
7
Table 1. Certified 140-digit 2D SU(2) fundamental Polyakov-loop correlator
C1/2(t), exact Clebsch–Gordan variance V1/2(t), exact StN1/2(t), and universal The-
orem 2.1 ceiling StNceil(t) = C1/2/
q
1 −C2
1/2 at L = 2 (outward-rounded to 6
decimals).
(β, t)
E1/2
C1/2(t)
V1/2(t)
StN1/2(t)
StNceil(t) ≤
(2, 1)
[1.673446, 1.673447]
[0.187599, 0.187600]
[0.982694, 0.982695]
[0.189244, 0.189245]
0.190991
(2, 2)
[1.673446, 1.673447]
[0.035193, 0.035194]
[0.999081, 0.999082]
[0.035209, 0.035210]
0.035216
(2, 3)
[1.673446, 1.673447]
[0.006602, 0.006603]
[0.999962, 0.999963]
[0.006602, 0.006603]
0.006603
(3, 1)
[1.131536, 1.131537]
[0.322537, 0.322538]
[0.954906, 0.954907]
[0.330065, 0.330066]
0.340748
(3, 2)
[1.131536, 1.131537]
[0.104030, 0.104031]
[0.992651, 0.992652]
[0.104414, 0.104415]
0.104598
(3, 3)
[1.131536, 1.131537]
[0.033553, 0.033554]
[0.999078, 0.999079]
[0.033569, 0.033570]
0.033573
(5, 1)
[0.658840, 0.658841]
[0.517450, 0.517451]
[0.912468, 0.912469]
[0.541701, 0.541702]
0.604702
(5, 2)
[0.658840, 0.658841]
[0.267755, 0.267756]
[0.960787, 0.960788]
[0.273164, 0.273165]
0.277903
Table 2. Certified 140-digit 2D SU(2) multi-state effective mass m(1)
eﬀ(t) for O1 =
χ1/2 + χ3/2 at β = 4, L = 2 (E1/2 ∈[0.836957, 0.836958]), demonstrating strict
monotonic descent to E1/2 and certified excited-state ceiling ln(1 + e−∆E t) (Theo-
rem 3.1).
t
m(1)
eﬀ(t)
Excess m(1)
eﬀ(t) −E1/2
Ceiling ln(1 + e−∆E t) ≤
0
[1.482616, 1.482617]
[0.645659, 0.645660]
0.693148
1
[0.882081, 0.882082]
[0.045124, 0.045125]
0.047488
2
[0.839204, 0.839205]
[0.002247, 0.002248]
0.002363
3
[0.837066, 0.837067]
[0.000109, 0.000110]
0.000116
4
[0.836962, 0.836963]
[0.000005, 0.000006]
0.000006
5
[0.836957, 0.836958]
[0.000000, 0.000001]
0.000001
Table 3. Certified 140-digit full dynamical 4D SU(N) lattice QCD (Nf = 2 degen-
erate staggered flavors of bare mass m) 2++ shear-glueball zero-lag correlator ceiling,
empirical correlator variance ceiling V Vs Var( bCG(t)) ≤2304/(N2κ2
QCD), and Herbst
rates cG = NκQCD/48, cC = NκQCD/768 (Theorem 4.1).
N
γ
m
κQCD ≥
VsCG(0) ≤
V Vs Var( bCG) ≤
cG ≥
cC ≥
3
1/200
3
0.695555
11.501598
529.146976
0.043472
0.002717
3
1/100
3
0.335555
23.841060
2273.584492
0.020972
0.001310
3
1/100
4
0.467499
17.112300
1171.323172
0.029218
0.001826
3
1/80
4
0.287499
27.826087
3097.164462
0.017968
0.001123
4
1/100
3
0.595555
10.074627
405.992426
0.049629
0.003101
4
1/100
4
0.727500
8.247423
272.079924
0.060625
0.003789
6
1/100
3
1.115555
3.585658
51.427756
0.139444
0.008715
8
1/100
3
1.635555
1.834240
13.457733
0.272592
0.017037
6. Scope and Limitations
(1) Pure-gauge transfer matrix vs. staggered quarks: Theorem 2.1 requires a strictly
positive self-adjoint single-time-step transfer matrix T, which holds unconditionally in pure
SU(N) Wilson gauge theory for every β > 0 [6] (at β = 0, links factorize so C(t) = 0 for
1 ≤t ≤Nτ −1, where (3) and (5) hold trivially while meﬀ(t) is undefined); with staggered


8
LLUÍS ERIKSSON
t
m(1)
eﬀ(t)
0
1
2
3
4
5
0.8
1.0
1.2
1.4
1.6
E1/2 ≈0.837
exact m(1)
eﬀ(t)
excited-state ceiling
ground gap E1/2
(a) 2D SU(2) Effective-Mass Descent
t
StN1/2(t)
1
2
3
0
0.2
0.4
0.6
β = 5 exact StN
β = 3 exact StN
β = 2 exact StN
Thm. 2.1 ceiling
(b) 2D SU(2) Signal-to-Noise Ceilings
Figure 1. (a) Strict monotonic descent of the multi-state effective mass m(1)
eﬀ(t) for
O1 = χ1/2 + χ3/2 at β = 4, L = 2 (Table 2) bounded above by E1/2 + ln(1 + e−∆E t)
and below by E1/2 (Theorem 3.1).
(b) Exact 2D SU(2) fundamental Polyakov-
loop signal-to-noise ratio StN1/2(t) (solid, Table 1) lying strictly below the universal
Theorem 2.1 ceiling C1/2/
q
1 −C2
1/2 (dashed).
quarks, positivity holds for the two-time-slice transfer matrix T 2 (giving monotonicity on
even separations t ∈2Z≥0).
(2) Strong-coupling heavy-quark Bakry–Émery window: Theorem 4.1 operates inside
κQCD > 0, requiring γ = β/N2 < 1/48 and heavy staggered quark masses. Extending
Bakry–Émery correlator concentration to the weak-coupling continuum scaling regime (β →
∞) or proving a continuum 4D Yang–Mills mass gap remains completely open; no continuum
mass-gap claim is made here.
(3) Symmetry-odd observables: The universal StN ceiling (6) applies to symmetry-odd
operators with ⟨O⟩= 0; symmetry-even operators (such as scalar 0++ glueballs) require
vacuum subtraction before defining connected correlators.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
3. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
4. G. Peter Lepage, The analysis of algorithms for lattice field theory, From Actions to Answers: Proceedings of the
1989 TASI Summer School (Thomas DeGrand and Doug Toussaint, eds.), World Scientific, 1990, pp. 97–120.
5. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
6. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
7. Giorgio Parisi, The strategy for computing the hadronic mass spectrum, Physics Reports 103 (1984), no. 1–4,
203–211.
8. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics 159 (1982), 1–192.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-66KQKQ08698FSAPJ/
