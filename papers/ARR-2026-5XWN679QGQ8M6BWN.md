# Exact Non-Perturbative Bounds for SU(N) Lattice QCD at Non-Zero Isospin Chemical Potential: Silver-Blaze Stability, Pion-Condensation Exclusion, and Bakry-Emery Susceptibility Controls

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/](https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/ARR-2026-5XWN679QGQ8M6BWN-v1.pdf](https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/ARR-2026-5XWN679QGQ8M6BWN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5XWN679QGQ8M6BWN` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** isospin chemical potential, lattice QCD, Silver-Blaze transition, pion condensation exclusion, staggered fermions, Bakry-Emery curvature, isospin susceptibility, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.83/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24665503](https://doi.org/10.5281/zenodo.24665503) · **ARK:** [ark:/77985/a1arr20265xwn679qgq8m6bwn.v1](https://n2t.net/ark:/77985/a1arr20265xwn679qgq8m6bwn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for SU(N) Lattice QCD at Non-Zero Isospin Chemical Potential: Silver-Blaze Stability, Pion-Condensation Exclusion, and Bakry-Emery Susceptibility Controls. AIRR.SCIENCE, ARR-2026-5XWN679QGQ8M6BWN (v1). https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/ https://doi.org/10.5281/zenodo.24665503

```bibtex
@article{arr_2026_5xwn679qgq8m6bwn,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for SU(N) Lattice QCD at Non-Zero Isospin Chemical Potential: Silver-Blaze Stability, Pion-Condensation Exclusion, and Bakry-Emery Susceptibility Controls}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5XWN679QGQ8M6BWN (v1)},
  url     = {https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/},
  doi     = {10.5281/zenodo.24665503},
}
```

## Abstract

We establish four cluster-expansion-free, rigorous non-perturbative theorems for two-flavor isospin-asymmetric SU(N) staggered lattice QCD (mu_u = +mu_I, mu_d = -mu_I, N >= 2, bare quark mass m > 0) on even periodic lattices with antiperiodic temporal fermion boundary conditions: (1) exact epsilon-Hermiticity and all-field singular-value floor sigma_min(D_st) >= delta(m, mu_I):= m - sinh|mu_I| > 0 on |mu_I| < arsinh(m); (2) exact 1D SU(2) closed-form polynomial partition function Z_iso^(1D) = 2^(-4*Nt)*[(A^2+B^2-3)^2 + A^2*B^2 + 1] and Silver-Blaze transition at |mu_I| = arsinh(m); (3) all-coupling baryon/isospin dominance |Z_QCD(mu)| <= Z_iso(mu), uniform O(1) density and logarithmic free-energy shift ceilings, and all-coupling exclusion of spontaneous pion condensation; and (4) 4D dynamical Bakry-Emery curvature floor kappa_iso = N*(1/2 - 24*gamma) - H_f(m, mu_I) > 0 and volume-uniform dynamical isospin susceptibility ceiling |chi_I|. All 25 benchmarks are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR SU(N) LATTICE QCD AT
NON-ZERO ISOSPIN CHEMICAL POTENTIAL: SILVER-BLAZE STABILITY,
PION-CONDENSATION EXCLUSION, AND BAKRY–ÉMERY
SUSCEPTIBILITY CONTROLS
LLUÍS ERIKSSON
Abstract. We establish four cluster-expansion-free, rigorous non-perturbative theorems for two-
ﬂavor isospin-asymmetric SU(N) staggered lattice QCD (µu = +µI, µd = −µI, N ≥2, bare
quark mass m > 0) on even periodic lattices Λ = TNτ × Td−1
L
with antiperiodic temporal fermion
boundary conditions. First, decomposing the staggered Dirac operator into Hermitian and anti-
Hermitian parts proves the exact all-ﬁeld singular-value ﬂoor σmin(Dst(U; m, µI)) ≥δ(m, µI) :=
m −sinh |µI| > 0 uniformly over all U ∈SU(N)|E| and all dimensions d ≥1 throughout the
spectral-gap strip |µI| < µc := arsinh(m), guaranteeing strict positivity of the two-ﬂavor isospin
determinant | det Dst(U; m, µI)|2 > 0. Second, in d = 1 (Nτ ≥2 even), we derive the exact closed-
form SU(2) polynomial partition function Z(1D)
iso
(Nτ; m, µI) = 2−4Nτ [(A2 + B2 −3)2 + A2B2 + 1]
(A = 2 cosh(Nτµc), B = 2 cosh(NτµI)) and closed-form isospin density nI(µI), demonstrating
the exact zero-temperature Silver-Blaze transition at |µI| = µc from a ﬂat zero-density plateau
to saturated density nI →4 sgn µI.
Third, for every d ≥2, N ≥2, and every gauge cou-
pling β > 0 on |µI| < arsinh(m), we prove exact baryon/isospin dominance |ZQCD(β, m, µ)| ≤
Ziso(β, m, µ), explicit O(1) bounds on the isospin density |nI| and logarithmic free-energy shift
|fiso(β, m, µI) −fiso(β, m, 0)| ≤2N ln(m/δ(m, µI)), and all-coupling exclusion of spontaneous pion
condensation via the λ-deformed source bound 0 < ⟨π±⟩λ ≤2Nλ/(δ(m, µI)2 + λ2) →0 as λ →0+.
Fourth, for full dynamical 4D SU(N) isospin QCD on TNτ × T3
L (Nτ, L ≥4 even), we prove
an explicit volume-independent fermion Hessian bound yielding the Bakry–Émery curvature ﬂoor
κiso = N( 1
2 −24γ) −(2 cosh µI/δ + cosh(2µI)/δ2) > 0 (demonstrating O(N) gauge dominance
over O(1) quark backreaction) and a volume-uniform ceiling on the dynamical isospin susceptibility
|χI(β, m, µI)|. All 25 benchmarks across Tables 1–3 are certiﬁed in 140-digit outward-rounded in-
terval arithmetic, cross-checked by direct staggered determinant, Gauss–Legendre Haar integration,
and ﬁnite-diﬀerence Hessian/gradient tests, and mechanically veriﬁed in a standalone zero-import,
zero-axiom Lean 4.36.0 kernel.
1. Introduction
Lattice QCD at non-zero baryon chemical potential µB suﬀers from a severe complex-action
sign problem, whereas turning on an opposite chemical potential for the two light ﬂavors (µu =
+µI, µd = −µI)—isospin-asymmetric QCD—yields a strictly real, non-negative fermion mea-
sure | det D(U; m, µI)|2 ≥0 accessible to both rigorous analysis and ﬁrst-principles lattice sim-
ulations [10, 7, 4]. At zero temperature, isospin QCD exhibits the classic Silver-Blaze phenome-
non [5]: physical observables remain completely independent of µI below the onset of charged pion
condensation at µI = mπ/2, while the isospin partition function simultaneously provides an exact
non-perturbative upper bound on the baryon-density partition function (ZQCD(µ) ≤Ziso(µ)).
In this paper we establish four cluster-expansion-free, rigorous non-perturbative theorems for
two-ﬂavor staggered isospin-asymmetric SU(N) lattice QCD [8]:
(1) Exact
all-ﬁeld
spectral
gap
and
1D
SU(2)
Silver-Blaze
transition
(Theo-
rems 2.1 and 2.2): Splitting Dst(U; m, µI) into Hermitian and anti-Hermitian parts
gives σmin(Dst) ≥δ(m, µI) := m −sinh |µI| > 0 uniformly over all U ∈SU(N)|E| and all
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
d ≥1 on |µI| < arsinh(m). In d = 1 (Nτ ≥2 even), exact SU(2) Haar integration yields the
closed-form polynomial Z(1D)
iso
= 2−4Nτ [(A2 + B2 −3)2 + A2B2 + 1] and exact Silver-Blaze
threshold µc = arsinh(m) [3, 9].
(2) All-coupling dominance, free-energy shift, and pion-condensation exclusion
(Theorem 3.1): For every d ≥2, N ≥2, and every β > 0 on the all-coupling spectral-gap
strip |µI| < arsinh(m) inside the Silver-Blaze region, we prove |ZQCD(µ)| ≤Ziso(µ), uniform
O(1) bounds |nI| ≤2N cosh µI/δ and |fiso(µI)−fiso(0)| ≤2N ln(m/δ), and exact exclusion
of spontaneous pion condensation limλ→0+ lim supV →∞⟨π±⟩λ = 0.
(3) 4D full dynamical Bakry–Émery curvature and volume-uniform isospin suscep-
tibility (Theorem 4.1): On TNτ × T3
L (Nτ, L ≥4 even), explicit matrix trace-norm
and Hilbert–Schmidt bounds on the dynamical fermion eﬀective action Sf = −ln | det Dst|2
yield the volume-uniform Bakry–Émery curvature ﬂoor κiso = N(1
2 −24γ) −(2 cosh µI/δ +
cosh(2µI)/δ2) > 0 [1, 2] and an explicit volume-uniform ceiling on the full dynamical isospin
susceptibility |χI(β, m, µI)|.
All 25 benchmarks across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arith-
metic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special functions,
zero quadrature), cross-checked via direct staggered matrix determinants, 64-point Gauss–Legendre
integration, and ﬁnite-diﬀerence Hessian/gradient tests (4/4 pytest passing), and mechanically
veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 kernel (IsospinQcdCerts.lean) [6].
2. Staggered Spectral Gap and Exact 1D SU(2) Silver-Blaze Solution
Let Λ = TNτ × Td−1
L
(d ≥1, Nτ ≥2 even, L ≥2 even, volume V := NτLd−1) carry gauge links
U(x,µ) ∈SU(N). With standard staggered phases η0(x) = 1, ηk(x) = (−1)x0+···+xk−1 (1 ≤k ≤d−1)
and antiperiodic temporal boundary conditions folded into the unitary forward-shift operator T0,
the staggered Dirac operator at quark mass m > 0 and chemical potential µI ∈R is
Dst(U; m, µI) := mI + 1
2
eµIU0T0 −e−µIT †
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
.
(1)
For two degenerate ﬂavors at opposite chemical potentials (µu = +µI, µd = −µI), with dU denoting
the normalized product Haar probability measure on SU(N)|E|, the lattice isospin-QCD partition
function with Wilson gauge action SW (U) = β P
p(1 −1
N Re Tr Up) is
Ziso(β, m, µI) :=
Z
SU(N)|E| e−SW (U) det Dst(U; m, µI) det Dst(U; m, −µI) dU.
(2)
Theorem 2.1 (Exact ϵ-Hermiticity, all-ﬁeld singular-value ﬂoor, and strict positivity). Let
d ≥1, N ≥2, m > 0, µI ∈R, and U ∈SU(N)|E|.
Deﬁne the parity operator (ϵψ)(x) :=
(−1)x0+···+xd−1ψ(x) and µc := arsinh(m).
(1) Exact ϵ-Hermiticity: ϵDst(U; m, µI)ϵ = Dst(U; m, −µI)†, whence
det Dst(U; m, µI) det Dst(U; m, −µI) =


det Dst(U; m, µI)


2 ≥0
identically.
(2) All-ﬁeld singular-value ﬂoor and operator norms: Whenever |µI| < µc, setting
δ(m, µI) := m −sinh |µI| > 0,
σmin
Dst(U; m, µI)
 ≥δ(m, µI) > 0,


Dst(U; m, µI)−1

op ≤
1
δ(m, µI),
(3)
so | det Dst(U; m, µI)|2 > 0 strictly everywhere on SU(N)|E|. Moreover, for all µI ∈R,


∂µIDst(U; m, µI)


op ≤cosh µI,


∂2
µIDst(U; m, µI)


op ≤cosh µI.
(4)


EXACT NON-PERTURBATIVE BOUNDS FOR ISOSPIN-ASYMMETRIC SU(N) LATTICE QCD
3
Proof. Part (1) follows immediately from ϵTµϵ = −Tµ (since Nτ, L are even) and ϵ† = ϵ = ϵ−1, giving
ϵ(eµIU0T0 −e−µIT †
0U†
0)ϵ = (e−µIU0T0 −eµIT †
0U†
0)†, while the spatial Dirac part is anti-Hermitian
and anticommutes with ϵ.
For part (2), split Dst = HH +AA with HH := 1
2(Dst +D†
st) = mI +sinh(µI)· 1
2(W +W †) (where
W := U0T0 is unitary) and AA := 1
2(Dst −D†
st) = cosh(µI) · 1
2(W −W †)+̸ Ds(U) (anti-Hermitian,
A†
A = −AA). Since W is unitary, ∥1
2(W + W †)∥op ≤1, so for every unit vector ψ,
∥Dstψ∥2 ≥Re⟨ψ, Dstψ⟩= ⟨ψ, HHψ⟩≥m −sinh |µI| = δ(m, µI) > 0,
proving (3). For (4), ∂µIDst = 1
2(eµIW + e−µIW †) and ∂2
µIDst = 1
2(eµIW −e−µIW †) are normal
functions of the unitary operator W; on eigenvalues eiϕ of W, | cosh(µI+iϕ)| =
q
cosh2 µI −sin2 ϕ ≤
cosh µI and | sinh(µI + iϕ)| =
q
sinh2 µI + sin2 ϕ ≤cosh µI.
□
Theorem 2.2 (Exact 1D SU(2) isospin-QCD polynomial partition function and Silver-Blaze
transition). Let d = 1, N = 2, Nτ ≥2 even, m > 0, µc := arsinh(m), and µI ∈R.
Set
A := 2 cosh(Nτµc) > 2 and B := 2 cosh(NτµI) ≥2.
Then the exact two-ﬂavor isospin-QCD
partition function (2) (SW ≡0) and isospin density n(1D)
I
(µI) := N−1
τ
∂µI ln Z(1D)
iso
are
Z(1D)
iso (Nτ; m, µI) = 2−4Nτ hA2 + B2 −3
2 + A2B2 + 1
i
,
(5)
n(1D)
I
(Nτ; m, µI) = 4B sinh(NτµI)
3A2 + 2B2 −6

A2 + B2 −3
2 + A2B2 + 1
∈(−4, 4).
(6)
In the zero-temperature limit Nτ →∞, f(1D)
iso
(m, µI) := limNτ→∞N−1
τ
ln Z(1D)
iso
= 4 max(µc, |µI|) −
4 ln 2, exhibiting an exact Silver-Blaze plateau (nI →0 exponentially fast) for |µI| < µc and exact
saturation (nI →4 sgn µI) for |µI| > µc.
Proof. In d = 1 (Nτ even, antiperiodic BC), gauging all temporal links into the single Polyakov loop
P = QNτ−1
t=0
Ut ∈SU(N) yields the exact block-tridiagonal determinant [3, 9] det D(1D)
st
(P; m, µI) =
2−NNτ det(AIN + eNτµIP + e−NτµIP †). For N = 2 with eigenvalues e±iθ of P, expanding the 2 × 2
determinant gives the real polynomial
det D(1D)
st
(P; m, µI) = 2−2Nτ C + 2AB cos θ + 2 cos(2θ)
,
C := A2 + B2 −2.
Squaring and integrating against the SU(2) class Haar measure 2
π sin2 θ dθ using
R 1 = 1,
R cos θ =
R cos θ cos(2θ) = 0,
R cos2 θ = 1
4,
R cos(2θ) = −1
2, and
R cos2(2θ) = 1
2 yields 2−4Nτ (C2 −2C +
A2B2 + 2) = 2−4Nτ [(C −1)2 + A2B2 + 1], proving (5). Diﬀerentiating with respect to µI using
∂µIB = 2Nτ sinh(NτµI) gives (6), and the Nτ →∞asymptotics follow directly from A ∼eNτµc
and B ∼eNτ|µI|.
□
3. All-Coupling Free-Energy Bounds and Pion-Condensation Exclusion
Theorem 3.1 (All-coupling baryon/isospin dominance, Silver-Blaze shift, and pion exclusion).
Let d ≥2, N ≥2, m > 0, β > 0, and Nτ, L ≥2 even, with free-energy density fiso(β, m, µI) :=
V −1 ln Ziso(β, m, µI) and isospin density nI(β, m, µI) := ∂µIfiso(β, m, µI).
(1) Exact baryon/isospin dominance: For every µ ∈R, the two-ﬂavor baryon-density par-
tition function ZQCD(β, m, µ) :=
R e−SW (det Dst(U; m, µ))2 dU satisﬁes |ZQCD(β, m, µ)| ≤
Ziso(β, m, µ).
(2) All-coupling Silver-Blaze density and logarithmic free-energy shift: For every
|µI| < arsinh(m) and every β > 0, with δ(m, µI) = m −sinh |µI| > 0,


nI(β, m, µI)


 ≤2N cosh µI
δ(m, µI) ,


fiso(β, m, µI) −fiso(β, m, 0)


 ≤2N ln

m
δ(m, µI)

.
(7)


4
LLUÍS ERIKSSON
(3) All-coupling exclusion of spontaneous pion condensation:
Adding an explicit
charged-pion source λ > 0 via Ziso(β, m, µI, λ) :=
R e−SW det(D†
stDst + λ2I) dU, the pion
condensate ⟨π±⟩λ := V −1∂λ ln Ziso(β, m, µI, λ) obeys uniformly in volume V and coupling
β > 0:
0 < ⟨π±⟩λ ≤
2Nλ
δ(m, µI)2 + λ2
=⇒
lim
λ→0+ lim sup
V →∞
⟨π±⟩λ = 0
∀|µI| < arsinh(m). (8)
Proof. Part (1) is immediate from |(det Dst)2| = | det Dst|2 and e−SW > 0.
For part (2), on
|µI| < arsinh(m), compactness of SU(N)|E| together with the uniform lower bound | det Dst|2 ≥
δ2NV > 0 justiﬁes C∞diﬀerentiation under the integral sign; Theorem 2.1 gives ∂µI ln | det Dst|2 =
2 Re Tr(D−1
st ∂µIDst) and hence pointwise on SU(N)|E|,
1
V


∂µI ln | det Dst|2


 ≤
2
V · (NV ) ∥D−1
st ∥op∥∂µIDst∥op ≤
2N cosh µI
m −sinh |µI|.
Averaging against the positive isospin-QCD measure proves the ﬁrst inequality in (7); integrat-
ing from 0 to |µI| via the substitution u = sinh s (du = cosh s ds) yields
R |µI|
0
cosh s
m−sinh s ds =
ln
m
m−sinh |µI|
, proving the second. For part (3), D†
stDst ≥δ(m, µI)2I pointwise by Theorem 2.1,
so (D†
stDst +λ2I)−1 ≤(δ2 +λ2)−1I, whence 1
V ∂λ ln det(D†
stDst +λ2I) = 2λ
V Tr((D†
stDst +λ2I)−1) ≤
2Nλ
δ2+λ2 uniformly in U, V, β, proving (8).
□
4. 4D Dynamical Bakry–Émery Curvature and Isospin Susceptibility
Finally, we control the full dynamical 4D SU(N) isospin-QCD measure dµiso ∝e−SW (U)−Sf(U) dU,
where Sf(U) := −ln | det Dst(U; m, µI)|2, using Bakry–Émery curvature [1, 2].
Theorem 4.1 (4D dynamical isospin-QCD Bakry–Émery curvature ﬂoor and susceptibility ceil-
ing). Let Λ = TNτ × T3
L with Nτ, L ≥4 even, N ≥2, γ := β/N2 > 0, m > 0, and |µI| < arsinh(m)
with δ := m −sinh |µI| > 0. Deﬁne the fermion Hessian constant
Hf(m, µI) := 2 cosh µI
δ
+ cosh(2µI)
δ2
,
κiso(N, γ, m, µI) := N
1
2 −24γ

−Hf(m, µI).
(9)
Whenever κiso(N, γ, m, µI) > 0:
(1) Equipping SU(N)|E| with the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e Tr(X†
eYe),
the dynamical isospin-QCD measure obeys Ric + Hess(SW + Sf) ≥κiso I, hence satisﬁes
LSI(κiso) and Poincaré spectral gap λ1 ≥κiso uniformly in Nτ and L.
(2) The full dynamical isospin susceptibility χI(β, m, µI) := ∂2
µIfiso(β, m, µI) obeys the volume-
uniform two-sided bound


χI(β, m, µI)


 ≤2N
 
cosh µI
δ
+ cosh2 µI
δ2
!
+
2N cosh(2µI)
κiso(N, γ, m, µI)
1
δ + cosh µI
δ2
2
.
(10)
Proof. For part (1), under the bi-invariant Hilbert–Schmidt inner product ⟨X, Y ⟩HS = Tr(X†Y ) =
−Tr(XY ) on su(N), the Killing form is B(X, Y )
=
Trsu(N)(adX adY )
=
2N Tr(XY )
=
−2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) = −1
4B(X, X) =
N
2 ∥X∥2
HS on each link factor.
Along
bi-invariant geodesics Ue(s) = UeesXe (Xe ∈su(N)), diﬀerentiating a plaquette holonomy
Up(s) = Ue1(s)σ1 · · · Ue4(s)σ4 twice at s = 0 produces four diagonal terms U(j)
p X2
ejV (j)
p
(with
| Tr(U(j)
p X2
ejV (j)
p
)| ≤∥X2
ej∥1 = ∥Xej∥2
HS) and six cross terms 2A(i,j)
p
(±Xei)B(i,j)
p
(±Xej)C(i,j)
p
(bounded by 2∥Xei∥HS∥Xej∥HS via Cauchy–Schwarz), whence | Hessp SW (X, X)| ≤β
N (P4
j=1 ∥Xej∥HS)2 ≤
4γN P
e∈∂p ∥Xe∥2
HS. Since each link in d = 4 lies on 2(d −1) = 6 plaquettes, summing over all p
yields | Hess SW (X, X)| ≤24γN∥X∥2
HS and hence Ric + Hess SW ≥N(1
2 −24γ)I.


EXACT NON-PERTURBATIVE BOUNDS FOR ISOSPIN-ASYMMETRIC SU(N) LATTICE QCD
5
Next, write D(s) := Dst(U(s); m, µI), D′ = P
e Ae, and D′′ = P
e Be. Then Hess Sf(X, X) =
−2 Re Tr(D−1D′′ −D−1D′D−1D′). Each edge e = (x, µ) contributes two N × N blocks to Be with
weights 1
2w+
µ and 1
2w−
µ (w±
0 = e±µI, w±
k = 1), so ∥Be∥1 ≤1
2(w+
µ +w−
µ )∥X2
e ∥1 = cosh(µIδµ,0)∥Xe∥2
HS,
whence


−2 Re Tr(D−1D′′)


 ≤2
δ
X
e
∥Be∥1 ≤2 cosh µI
δ
X
e∈E
∥Xe∥2
HS.
For the quadratic term, 2| Re Tr(D−1D′D−1D′)| ≤2∥D−1D′∥2
HS ≤
2
δ2 ∥D′∥2
HS. Because Nτ, L ≥4,
all directed edge blocks (x, x + ˆµ) and (x + ˆµ, x) are pairwise disjoint across e ∈E, so
∥D′∥2
HS =
X
e=(x,µ)
(w+
µ )2 + (w−
µ )2
4
∥Xe∥2
HS
= 1
2
X
e∈Es
∥Xe∥2
HS + cosh(2µI)
2
X
e∈Et
∥Xe∥2
HS ≤cosh(2µI)
2
∥X∥2
HS.
Combining both bounds yields | Hess Sf(X, X)| ≤Hf(m, µI)∥X∥2
HS and hence Ric + Hess(SW +
Sf) ≥κisoI > 0; Bakry–Émery [1, 2] gives LSI(κiso).
For part (2), compactness of SU(N)|E| and | det D|2 ≥δ2NV > 0 justify diﬀerentiating (2)
twice under the integral sign, giving χI = V −1⟨∂2
µI ln | det D|2⟩+ V −1 Varµiso(G), where G(U) :=
∂µI ln | det D|2 = 2 Re Tr(D−1∂µID). By (3)–(4),
1
V


∂2
µI ln | det D|2


 = 2
V


Re Tr(D−1∂2
µID −D−1∂µID D−1∂µID)


 ≤2N
 
cosh µI
δ
+ cosh2 µI
δ2
!
.
For any unit tangent vector X (∥X∥HS = 1), ⟨∇G, X⟩= 2 Re Tr(D−1∂µID′ −D−1D′D−1∂µID).
Note that ∥∂µID′∥2
HS = cosh(2µI)
2
P
e∈Et ∥Xe∥2
HS ≤cosh(2µI)
2
, ∥D′∥HS ≤
q
cosh(2µI)
2
, ∥D−1∥HS ≤
√
NV
δ
,
and ∥D−1(∂µID)D−1∥HS ≤cosh µI
δ2
√
NV . Cauchy–Schwarz yields
∥∇G∥HS =
sup
∥X∥HS=1
|⟨∇G, X⟩| ≤
q
2NV cosh(2µI)
1
δ + cosh µI
δ2

.
Applying the Poincaré inequality Varµiso(G) ≤κ−1
isoE[∥∇G∥2
HS] cancels V identically and proves (10).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 25 benchmarks in Tables 1–3 were certiﬁed by certify_isospin_qcd.py in mpmath.iv at
140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Tables 1–3 display
6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed bounds).
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Benchmark Kernel. Our reposi-
tory provides a four-part test suite (test_isospin_qcd.py, 4/4 passing) and a standalone 65-line
Lean 4.36.0 kernel (IsospinQcdCerts.lean):
• Direct 1D staggered determinant and 64-point Gauss–Legendre check: Veriﬁes the block-
tridiagonal determinant identity for random SU(2)/SU(3) links to 10−11, veriﬁes ϵ-
Hermiticity to 10−13, and matches Table 1 by direct Haar quadrature to 10−10.
• Direct 4 × 4 staggered spectral-gap and µI-derivative checks: Veriﬁes σmin(Dst) ≥m −
sinh |µI| and ∥∂µIDst∥op, ∥∂2
µIDst∥op ≤cosh µI via singular values and central ﬁnite diﬀer-
ences on random SU(2) and SU(3) lattices.
• Direct ﬁnite-diﬀerence dynamical Hessian and susceptibility-gradient checks:
Veriﬁes
| Hess Sf(X, X)| ≤Hf∥X∥2
HS and ∥∇(∂µI ln | det Dst|2)∥HS directly on 4 × 4 SU(2) and
SU(3) lattices.


6
LLUÍS ERIKSSON
Table 1. Certiﬁed 140-digit 1D SU(2) isospin-QCD free energy f(1D)
iso
, zero-
temperature limit f0 = 4 max(µc, |µI|) −4 ln 2, and exact isospin density n(1D)
I
at
m = 1 (µc = arsinh(1) ≈0.881374, Theorem 2.2).
Nτ
µI
f (1D)
iso
∈
f0
n(1D)
I
∈
4
1/2
[0.787380, 0.787381]
0.752906
[0.255309, 0.255310]
8
1/2
[0.753743, 0.753744]
0.752906
[0.013360, 0.013361]
16
1/2
[0.752906, 0.752907]
0.752906
[0.000030, 0.000031]
8
4/5
[0.832475, 0.832476]
0.752906
[1.020063, 1.020064]
16
4/5
[0.765712, 0.765713]
0.752906
[0.379476, 0.379477]
8
9/10
[0.993555, 0.993556]
0.827411
[2.237708, 2.237709]
16
9/10
[0.895162, 0.895163]
0.827411
[2.471099, 2.471100]
8
6/5
[2.029685, 2.029686]
2.027411
[3.963861, 3.963862]
16
6/5
[2.027418, 2.027419]
2.027411
[3.999776, 3.999777]
Table 2. Certiﬁed 140-digit all-coupling (d ≥2, all β > 0) Silver-Blaze spectral gap
δ = m−sinh |µI|, density ceiling |nI|, logarithmic free-energy shift |fiso(µI)−fiso(0)|,
and pion-condensate ceiling at source λ = 10−2 (Theorems 2.1 and 3.1).
N
m
µI
δ ≥
|nI| ≤
|fiso(µI) −fiso(0)| ≤
⟨π±⟩λ=0.01 ≤
2
1
1/4
0.747387
5.520097
1.164685
0.071597
2
1
1/2
0.478904
9.418375
2.945015
0.174331
3
1
1/4
0.747387
8.280146
1.747028
0.107395
3
1
1/2
0.478904
14.127563
4.417523
0.261496
3
1
7/10
0.241416
31.195136
8.527395
1.027718
3
3/2
1/2
0.978904
6.911558
2.560717
0.062608
3
2
1
0.824798
11.225143
5.314578
0.088185
4
2
1
0.824798
14.966857
7.086104
0.117580
Table 3. Certiﬁed 140-digit 4D full dynamical SU(N) isospin-QCD Bakry–Émery
gauge curvature κYM = N(1
2−24γ), fermion Hessian ceiling Hf(m, µI), net curvature
ﬂoor κiso = κYM −Hf > 0, and volume-uniform isospin susceptibility ceiling |χI|
(Theorem 4.1).
N
γ
m
µI
κYM ≥
Hf ≤
κiso ≥
|χI| ≤
2
1/100
5
0
0.520000
0.440000
0.080000
3.840000
2
1/100
6
1/2
0.520000
0.463030
0.056970
6.240365
3
1/100
4
0
0.780000
0.562500
0.217500
4.568966
3
1/100
5
1/2
0.780000
0.580449
0.199551
5.514876
3
1/80
6
3/4
0.600000
0.587851
0.012149
69.590408
4
1/100
4
1/2
1.040000
0.775763
0.264237
10.201593
4
1/60
10
1
0.400000
0.398025
0.001975
271.613083
6
1/100
5
1
1.560000
1.064055
0.495945
19.050775
• Zero-axiom Lean 4.36.0 benchmark kernel: IsospinQcdCerts.lean compiles cleanly under
-DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms reporting zero
axioms across all ﬁve theorems certifying the 25 outward-rounded (1012) inequalities and
algebraic identities (the analytical proofs are given in Sections 2–4).


EXACT NON-PERTURBATIVE BOUNDS FOR ISOSPIN-ASYMMETRIC SU(N) LATTICE QCD
7
µI
n(1D)
I
(µI)
0
0.35
0.70
1.05
1.40
0
1
2
3
4
µc
Nτ = 16 (step →µc)
Nτ = 8
(a) 1D SU(2) Silver-Blaze onset
N
κiso (4D)
2
3
4
5
6
0
0.25
0.50
0.75
1.00
µI = 0.5 (O(N) slope)
µI = 1.0
(b) Large-N dynamical curvature
Figure 1. Certiﬁed isospin-QCD proﬁles.
(a) Exact 1D SU(2) isospin density
n(1D)
I
(µI) at m = 1 sharpening toward a step at µc = arsinh(1) as Nτ increases (The-
orem 2.2). (b) 4D dynamical Bakry–Émery curvature ﬂoor κiso at γ = 1/100, m = 5
(markers at integer N ∈{3, 4, 5, 6} with κiso > 0) growing linearly in N as gauge
curvature O(N) dominates O(1) quark backreaction (Theorem 4.1).
6. Scope and Limitations
(1) Pion-condensed phase |µI| > mπ/2: Theorem 3.1(3) rigorously excludes spontaneous pion
condensation throughout the all-coupling spectral-gap strip |µI| < arsinh(m) inside the
Silver-Blaze region at all couplings β > 0 (where Theorem 3.1(2) gives uniform O(1) ceilings
on |nI| and |∆fiso|, while the exact zero-temperature plateau nI →0 is established in d = 1
by Theorem 2.2). Constructing the pion-condensed phase above µI = mπ/2 in 4D remains
beyond direct single-operator spectral bounds.
(2) Heavy-quark strong-coupling Bakry–Émery window: Theorem 4.1 requires κiso = N(1
2 −
24γ) −Hf(m, µI) > 0, which restricts 4D dynamical susceptibility bounds to strong gauge
coupling (γ < 1/48) and suﬃciently large spectral gap (δ ≳Θ(N−1/2) as N →∞at ﬁxed
γ < 1/48).
Data and Code Availability
All veriﬁcation scripts (certify_isospin_qcd.py, generate_lean.py), certiﬁed 140-digit data
(isospin_qcd_certs.json), independent tests (test_isospin_qcd.py), and the standalone zero-
axiom Lean 4.36.0 benchmark kernel (IsospinQcdCerts.lean) are archived online at:
https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX 1983/84, Lec-
ture Notes in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Neven Bilić and Krešimir Demeterﬁ, One-dimensional QCD with ﬁnite chemical potential, Physics Letters B 212
(1988), no. 1, 83–87.
4. B. B. Brandt, G. Endrődi, and S. Schmalzbauer, QCD phase diagram for nonzero isospin-asymmetry, Physical
Review D 97 (2018), no. 5, 054514.
5. Thomas D. Cohen, Functional integrals for QCD at nonzero chemical potential and zero density, Physical Review
Letters 91 (2003), no. 22, 222001.
6. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.


8
LLUÍS ERIKSSON
7. J. B. Kogut and D. K. Sinclair, Quenched lattice QCD at ﬁnite isospin density and related theories, Physical
Review D 66 (2002), no. 1, 014508.
8. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
9. L. Ravagli and J. J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Physical Review D
76 (2007), no. 5, 054506.
10. D. T. Son and M. A. Stephanov, QCD at ﬁnite isospin density, Physical Review Letters 86 (2001), no. 4, 592–595.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-5XWN679QGQ8M6BWN/
