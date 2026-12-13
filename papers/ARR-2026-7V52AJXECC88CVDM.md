# Exact Non-Perturbative Bounds for Clover-Improved Sheikholeslami-Wohlert SU(N) Lattice QCD: Non-Abelian Clover-Norm Dichotomy, Exact 2D Averaging Cancellation, and 4D Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/](https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/ARR-2026-7V52AJXECC88CVDM-v1.pdf](https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/ARR-2026-7V52AJXECC88CVDM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7V52AJXECC88CVDM` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** clover-improved lattice QCD, Sheikholeslami-Wohlert action, O(a) improvement, non-Abelian clover dichotomy, four-plaquette averaging, Hilbert-Schmidt orthogonality, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.13/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24665763](https://doi.org/10.5281/zenodo.24665763) · **ARK:** [ark:/77985/a1arr20267v52ajxecc88cvdm.v1](https://n2t.net/ark:/77985/a1arr20267v52ajxecc88cvdm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Clover-Improved Sheikholeslami-Wohlert SU(N) Lattice QCD: Non-Abelian Clover-Norm Dichotomy, Exact 2D Averaging Cancellation, and 4D Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-7V52AJXECC88CVDM (v1). https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/ https://doi.org/10.5281/zenodo.24665763

```bibtex
@article{arr_2026_7v52ajxecc88cvdm,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Clover-Improved Sheikholeslami-Wohlert SU(N) Lattice QCD: Non-Abelian Clover-Norm Dichotomy, Exact 2D Averaging Cancellation, and 4D Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7V52AJXECC88CVDM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/},
  doi     = {10.5281/zenodo.24665763},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for clover-improved Sheikholeslami-Wohlert SU(N) lattice QCD (N >= 2): (1) an exact 4D Abelian-vs-non-Abelian clover-norm dichotomy (||M_clov^Ab||_op <= sqrt(3) vs ||M_clov^SU(N)||_op <= 3, attained with exact SU(2) singlet eigenvalue -3 on N_tau, L >= 4), guaranteeing an all-field positivity window delta_SW = m_0 - 3|c_SW| > 0, two-sided all-coupling clover free-energy shift, and exact O(c_SW) sensitivity bounds; (2) an exact 2D four-plaquette non-Abelian clover-averaging cancellation for constant SU(2) links yielding F_01^H = -2 r(1-r) sigma_3 and peak ||M_clov^(2D)||_op = r(1-r) <= 1/4 (strictly half the Abelian saturation 1/2 at Phi = pi/2), together with a closed-form determinant det D_SW(0); and (3) a 4D dynamical clover Bakry-Emery curvature floor kappa_SW > 0 derived via exact Hilbert-Schmidt orthogonality Tr((D_W')^dagger M_clov') = 0, yielding a logarithmic Sobolev inequality LSI(kappa_SW) and volume-uniform clover-condensate susceptibility ceiling |chi_{c_SW}|. All 22 benchmarks are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR CLOVER-IMPROVED
(SHEIKHOLESLAMI–WOHLERT) SU(N) LATTICE QCD: SPECTRAL-GAP
DICHOTOMY, CLOVER-AVERAGING SUPPRESSION, AND 4D
BAKRY–ÉMERY CONTROLS
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for two-
ﬂavor Sheikholeslami–Wohlert clover-improved SU(N) lattice QCD (N ≥2, DSW(U; m0, cSW) =
DW (U; m0)+cSWMclov(U)) on even periodic tori Λ = TNτ ×Td−1
L
. First, decomposing M (4D)
clov (x) =
−1
2
P
µ<ν σµνF H
µν(x) into chiral blocks proves an exact non-Abelian vs. Abelian operator-norm
dichotomy: ∥M (4D)
clov (U)∥op ≤
√
3 for all Abelian or locally commuting backgrounds, whereas for
general SU(N) (N ≥2) the sharp universal ceiling is ∥M (4D)
clov (U)∥op ≤3 (attained on Nτ, L ≥4 with
eigenvalue −3 on the SU(2) spin–color singlet by valid plaquettes Up = iσk ∈SU(2)). Throughout
the resulting all-ﬁeld positivity window m0 > 3|cSW| (δSW := m0−3|cSW| > 0), exact γ5-Hermiticity
gives det(D†
SWDSW) ≥δ8NV
SW
> 0, all-coupling cSW-sensitivity ceiling |∂cSWfSW| ≤24N/δSW, and
exact logarithmic free-energy shift |fSW(β, m0, cSW) −fW (β, m0)| ≤8N ln(m0/δSW) uniformly in
β > 0 and volume V . Second, in d = 2, evaluating the full four-plaquette clover average Q01 =
P1 + P2 + P3 + P4 for the spatially constant non-Abelian SU(2) background U0 = eiασ1, U1 = eiασ2
reveals exact non-Abelian clover-averaging cancellation of the transverse color components σ1, σ2:
F H
01(α) = −2r(1 −r)σ3 (r := sin2 α), peaking at ∥M (2D)
clov (α)∥op = r(1 −r) ≤1
4 (at r = 1
2), strictly
half the universal 2D ceiling 1
2 (which is saturated by a uniform Φ = π/2 Abelian magnetic ﬂux on
4 | L), alongside the exact closed-form zero-momentum determinant det DSW(0) = (a −cSWr(1 −
r))2[(a+cSWr(1−r))2+4r]. Third, for full dynamical 4D clover-improved SU(N) QCD on TNτ ×T3
L
(Nτ, L ≥4 even), exploiting exact Hilbert–Schmidt orthogonality Tr((D′
W )†M ′
clov) = 0 between
oﬀ-diagonal Wilson hopping and site-diagonal clover derivatives yields explicit geodesic bounds
∥M ′
clov∥2
HS ≤24∥X∥2
HS and ∥M ′′
clov∥1 ≤48∥X∥2
HS, establishing the self-contained Bakry–Émery
curvature ﬂoor κSW = N( 1
2 −24γ) − 8+96|cSW|
δSW
+
8+48c2
SW
δ2
SW

> 0, LSI(κSW), and a volume-uniform
ceiling on the dynamical clover susceptibility |χcSW| := |∂2
cSWfSW|.
All 22 benchmarks across
Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arithmetic, independently tested
(4/4 pytest), and their 1012-scaled integer inequalities and combinatorial identities are veriﬁed in
a standalone zero-import, zero-axiom Lean 4.36.0 kernel.
1. Introduction
The Sheikholeslami–Wohlert (SW) clover-improved Wilson Dirac operator [7] eliminates leading
O(a) discretization errors of standard Wilson fermions [8] by adding a single dimension-5 Pauli
chromomagnetic interaction cSWMclov(U) [5, 6, 4]. Because Mclov(U) couples directly to all four
plaquettes incident to each lattice site in every coordinate plane, it modiﬁes both the spectral lower
bound of the Dirac operator and the gauge-ﬁeld Hessian of the dynamical fermion determinant in
ways that have not previously been enclosed by explicit, cluster-expansion-free non-perturbative
bounds.
In this paper we establish three rigorous, self-contained theorems for two-ﬂavor clover-improved
SU(N) lattice QCD:
(1) Exact 4D clover-norm dichotomy, all-ﬁeld positivity window, and all-coupling
free-energy shift (Theorem 2.1): We prove ∥M(4D)
clov (U)∥op ≤
√
3 for all Abelian or
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
locally commuting gauge backgrounds versus the sharp non-Abelian bound ∥M(4D)
clov (U)∥op ≤
3 for SU(N) (N ≥2), explicitly saturated on the SU(2) spin–color singlet. On m0 > 3|cSW|,
this yields strict all-ﬁeld positivity det(D†
SWDSW) ≥δ8NV
SW
> 0, all-β sensitivity |∂cSWfSW| ≤
24N/δSW, and logarithmic shift |fSW −fW | ≤8N ln(m0/δSW).
(2) Exact 2D constant non-Abelian SU(2) clover-averaging suppression vs. Abelian
saturation (Theorem 3.1): For spatially constant links U0 = eiασ1, U1 = eiασ2, the four
oriented clover plaquettes are distinct conjugates whose σ1, σ2 components cancel identi-
cally, giving F H
01(α) = −2r(1 −r)σ3 and ∥M(2D)
clov (α)∥op = r(1 −r) ≤1
4 (peaking at r = 1
2,
strictly half the universal 2D ceiling 1
2 saturated by uniform Φ = π/2 Abelian ﬂux), together
with the closed-form determinant det DSW(0).
(3) 4D dynamical Bakry–Émery curvature and clover susceptibility via geo-
desic orthogonality (Theorem 4.1): Exploiting exact Hilbert–Schmidt orthogonality
Tr((D′
W )†M′
clov) = 0 and pairwise spinor orthogonality Trspin(σµνσαβ) = 4δ{µ,ν},{α,β}, we
derive ∥M′
clov∥2
HS ≤24∥X∥2
HS and ∥M′′
clov∥1 ≤48∥X∥2
HS, yielding the self-contained 4D
curvature ﬂoor κSW > 0, LSI(κSW) [1, 2], and volume-uniform dynamical susceptibility
ceiling |χcSW|.
All 22 benchmarks across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval
arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special
functions, zero quadrature), cross-checked via independent matrix, singlet-saturation, and ﬁnite-
diﬀerence tests (4/4 pytest passing), and their 1012-scaled integer inequalities and combinatorial
identities are mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 kernel
(CloverQcdCerts.lean) [3].
2. Clover-Norm Dichotomy and All-Coupling Positivity Bounds
Let Λ = TNτ ×Td−1
L
(d ∈{2, 4}, Nτ, L ≥2 even, V = |Λ|, |E| = dV unoriented links) carry SU(N)
gauge links Ue with normalized product Haar probability measure dU and Wilson gauge action
SW (U) := β
N
P
p Re Tr(IN−Up) summed over all unoriented plaquettes p. Let {γµ}d−1
µ=0 be Hermitian
Euclidean Dirac matrices ({γµ, γν} = 2δµνIns, ns = 4 in d = 4, ns = 2 in d = 2) with Hermitian
chiral matrix γ5 (γ2
5 = Ins, {γ5, γµ} = 0) and Hermitian tensor generators σµν := i
2[γµ, γν] = iγµγν
(µ < ν, σ†
µν = σµν, σ2
µν = Ins, [γ5, σµν] = 0). Writing P ±
µ := 1
2(Ins ± γµ), (Tµψ)(x) := ψ(x + ˆµ),
and (Uµψ)(x) := U(x,µ)ψ(x), the Wilson operator is DW (U; m0) := (m0 + d)I −Pd−1
µ=0(P −
µ UµTµ +
P +
µ T †
µU†
µ).
At each site x ∈Λ and coordinate plane µ < ν, let Qµν(x) := U(1)
µν (x)+U(2)
µν (x)+U(3)
µν (x)+U(4)
µν (x)
be the sum of the four oriented plaquette holonomies in the (µ, ν) plane starting and ending at
x, and deﬁne the Hermitian lattice clover ﬁeld-strength tensor and site-diagonal Sheikholeslami–
Wohlert clover operator
F H
µν(x) := 1
8i
Qµν(x) −Qµν(x)†,
Mclov(U)ψ
(x) := −1
2
X
µ<ν
σµν F H
µν(x) ψ(x).
(1)
The clover-improved Wilson Dirac operator at bare mass m0 > 0 and Sheikholeslami–Wohlert
coeﬃcient cSW ∈R is DSW(U; m0, cSW) := DW (U; m0) + cSW Mclov(U). For Nf = 2 degenerate
ﬂavors,
ZSW(β, m0, cSW) :=
Z
SU(N)|E| e−SW (U) det
DSW(U; m0, cSW)†DSW(U; m0, cSW)
 dU,
(2)
fSW(β, m0, cSW) := 1
V ln ZSW(β, m0, cSW).


EXACT NON-PERTURBATIVE BOUNDS FOR CLOVER-IMPROVED SU(N) LATTICE QCD
3
Theorem 2.1 (Exact clover-norm dichotomy, all-ﬁeld positivity window, and all-coupling free-en-
ergy shift). Let d ∈{2, 4}, N ≥2, Nτ, L ≥2 even, β > 0, m0 > 0, and cSW ∈R. Set cd := d(d−1)
4
(c2 = 1
2, c4 = 3).
(1) Exact γ5-Hermiticity and 4D non-Abelian vs. Abelian norm dichotomy: For ev-
ery U ∈SU(N)|E|, Mclov(U)† = Mclov(U), [γ5, Mclov(U)] = 0, and γ5DSW(U; m0, cSW)γ5 =
DSW(U; m0, cSW)†.
Uniformly over all U, ∥F H
µν(x)∥op ≤1 and ∥Mclov(U)∥op ≤cd.
In
d = 4, if all six F H
µν(x) mutually commute (in particular for Abelian U(1) ﬁelds), then
∥M(4D)
clov (U)∥op ≤
√
3; for general non-Abelian SU(N) (N ≥2), ∥M(4D)
clov (U)∥op ≤3. On
Nτ, L ≥4 even, both ceilings are sharp for global gauge conﬁgurations U:
√
3 is attained
by Abelian/diagonal plaquettes Up = ±i (or diag(±i, ∓i, 1, . . . , 1)), and 3 is attained with
eigenvalue −3 on the SU(2) spin–color singlet when Ek = Bk = σk (realized by valid pla-
quettes Up = iσk ∈SU(2); Up = −iσk gives +3).
(2) All-ﬁeld positivity window: Whenever m0 > cd|cSW|, setting δSW(m0, cSW) := m0 −
cd|cSW| > 0,
σmin
DSW(U; m0, cSW)
 ≥δSW(m0, cSW) > 0,
det
D†
SWDSW
 ≥δ2nsNV
SW
> 0
(3)
uniformly over all U ∈SU(N)|E|.
(3) All-coupling cSW-sensitivity and logarithmic free-energy shift: On m0 > cd|cSW|,
uniformly in volume V and every gauge coupling β > 0, with fW (β, m0) := fSW(β, m0, 0),


∂cSWfSW(β, m0, cSW)


 ≤
2nsNcd
δSW(m0, cSW),
(4)


fSW(β, m0, cSW) −fW (β, m0)


 ≤2nsN ln

m0
δSW(m0, cSW)

.
Proof. Since σ†
µν = σµν, (F H
µν)† = F H
µν, and [γ5, σµν] = 0 (with γ2
5 = Ins, {γ5, γµ} = 0), Mclov is
Hermitian and commutes with γ5, preserving γ5DSWγ5 = D†
SW. Each plaquette Up ∈SU(N) is
unitary, so ∥Qµν(x)∥op ≤4 and ∥F H
µν(x)∥op ≤1
8(4 + 4) = 1, giving ∥Mclov(U)∥op ≤1
2
d
2
 = cd.
In d = 4, take the explicit Euclidean chiral basis γ0 =
 0 I2
I2 0
, γk =
 0
−iτk
iτk
0
 (k = 1, 2, 3,
Pauli matrices τ1τ2τ3 = +iI2), and γ5 = γ0γ1γ2γ3 = diag(I2, −I2). Direct multiplication yields
σ0k = iγ0γk = diag(−τk, +τk) and σij = iγiγj = −ϵijk diag(τk, τk) (obeying the representation-
independent identity σ23σ31σ12 = −iI4). Writing Ek := F H
0k and Bk := 1
2ϵijkF H
ij (so B1 = F H
23, B2 =
−F H
13, B3 = F H
12), M(4D)
clov (x) = diag(M+(x), M−(x)) with
M±(x) = 1
2
3
X
k=1
τk ⊗
Bk(x) ± Ek(x)
,
∥Bk ± Ek∥op ≤2.
If {Ek, Bk} mutually commute, simultaneous diagonalization reduces M± to scalar Pauli combina-
tions 1
2
P3
k=1 ckτk (|ck| ≤2) whose eigenvalues are ±1
2
q
c2
1 + c2
2 + c2
3 ∈[−
√
3,
√
3]. On Nτ, L ≥4
even, setting all 8 links incident to a site x equal to IN leaves the outer boundary links of the
24 plaquettes incident to x pairwise disjoint across all 6 planes, so all 24 plaquettes at x can
be prescribed independently. Setting them to Up = −i in plane (1, 3) and +i in the other ﬁve
planes (or diag(±i, ∓i, 1, . . . , 1) ∈SU(N)) gives Ek = Bk = 1 (attaining
√
3); setting them in
SU(2) to Up = iσk ∈SU(2) (det(iσk) = +1, with U13 = −iσ2) gives Ek(x) = Bk(x) = σk,
M+(x) = + P3
k=1 τk ⊗σk, and M−(x) = 0, whose exact spectrum is {−3, 0, 0, 0, 0, +1, +1, +1} (at-
taining −3 on the spin–color singlet
1
√
2(| ↑↓⟩−| ↓↑⟩), while Up 7→U†
p gives +3), proving sharpness
of c4 = 3.


4
LLUÍS ERIKSSON
For part (2), each directional Wilson operator Wµ(U) = P −
µ UµTµ+P +
µ T †
µU†
µ is unitary (W †
µWµ =
P −
µ + P +
µ = I), so for any unit vector ψ, Re⟨ψ, DW ψ⟩≥m0, whence
∥DSWψ∥2 ≥Re⟨ψ, DSWψ⟩= Re⟨ψ, DW ψ⟩+ cSW⟨ψ, Mclovψ⟩≥m0 −cd|cSW| = δSW > 0,
proving (3). For part (3), compactness of SU(N)|E| and det(D†
SWDSW) ≥δ2nsNV
SW
> 0 justify C∞
diﬀerentiation under the integral sign. Since ∂cSW ln det(D†
SWDSW) = 2 Re Tr(D−1
SWMclov), pointwise
on SU(N)|E| we have V −1|∂cSW ln det(D†
SWDSW)| ≤2nsN∥D−1
SW∥op∥Mclov∥op ≤2nsNcd/δSW. Aver-
aging yields the ﬁrst bound in (4), and integrating from 0 to |cSW| via
R |cSW|
0
cd
m0−cds ds = ln(m0/δSW)
proves the second.
□
3. Exact 2D Constant Non-Abelian SU(2) Clover-Averaging Suppression
In d = 2 (ns = 2, γ0 = σ1, γ1 = σ2, γ5 = σ3, σ01 = −σ3), consider the spatially constant
non-Abelian SU(2) link background on T2
L:
U(x,0) ≡U0(α) := exp(iασ1),
U(x,1) ≡U1(α) := exp(iασ2),
α ∈(0, π/2).
(5)
Theorem 3.1 (Exact 2D four-plaquette clover-averaging suppression vs. Abelian saturation). For
the constant non-Abelian SU(2) gauge ﬁeld (5) with r := sin2 α ∈(0, 1), s := sin α, c := cos α,
m0 > 1
2|cSW|:
(1) The four oriented counterclockwise clover plaquettes at every site x are distinct conjugates
P1 = U0U1U†
0U†
1, P2 = U†
0P1U0, P3 = (U1U0)†P1(U1U0), and P4 = U†
1P1U1. Their trans-
verse σ1, σ2 components cancel identically in Q01 = P1+P2+P3+P4 = 4(1−2r2)I2−8irc2σ3,
yielding the spatially uniform clover ﬁeld F H
01(α) = −2r(1−r)σ3 = −1
2 sin2(2α) σ3 and exact
norms


F H
01(α)


op = 2r(1 −r) ≤1
2,


M(2D)
clov (α)


op = r(1 −r) ≤1
4,
(6)
peaking at r = 1
2 (α = π/4)—strictly half the universal 2D ceiling 1
2, which is saturated
everywhere on T2
L (4 | L) by the uniform Abelian Φ = π/2 magnetic ﬂux u0(x) = 1,
u1(x) = ei(π/2)x0 (F H
01 ≡+1, ∥M(2D)
clov ∥op = 1
2).
(2) Because (5) is translation-invariant, DSW block-diagonalizes into 4 × 4 Bloch matrices
DSW(k). At k = 0, with a := m0 + 2 −2c,
DSW(0) = aI4 + is(σ1 ⊗σ1 + σ2 ⊗σ2) −cSW r(1 −r) (σ3 ⊗σ3),
(7)
with exact closed-form real positive determinant and mean squared singular value
det DSW(0) =
a −cSWr(1 −r)
2 ha + cSWr(1 −r)
2 + 4r
i
≥
m0 −1
2|cSW|
4,
(8)
1
4 Tr
DSW(0)†DSW(0)
 = a2 + 2r + c2
SWr2(1 −r)2.
Proof. Multiplying U0U1 = c2 + i(cs σ1 + cs σ2 −s2σ3) by U†
0U†
1 = c2 + i(−cs σ1 −cs σ2 −s2σ3)
yields P1 = (1 −2r2)I2 + 2ir(cs σ1 −cs σ2 −c2σ3). Conjugating P1 by U0, U1U0, and U1 ﬂips the
signs of (σ1, σ2) symmetrically across the four quadrants:
P2 = (1 −2r2)I2 + 2ir(cs σ1 + cs σ2 −c2σ3),
P3 = (1 −2r2)I2 + 2ir(−cs σ1 + cs σ2 −c2σ3),
P4 = (1 −2r2)I2 + 2ir(−cs σ1 −cs σ2 −c2σ3).
Summing gives Q01 = P1 + P2 + P3 + P4 = 4(1 −2r2)I2 −8irc2σ3, so F H
01 =
1
8i(Q01 −Q†
01) =
−2r(1 −r)σ3 and M(2D)
clov = −1
2(−σ3) ⊗F H
01 = −r(1 −r)(σ3 ⊗σ3), proving (6). For uniform Abelian
ﬂux Φ = π/2 on 4 | L, every counterclockwise plaquette equals +i, so Q01 = 4i, F H
01 = +1, and
∥M(2D)
clov ∥op = 1
2. At k = 0, −1
2[(I −σ1) ⊗U0 + (I + σ1) ⊗U†
0] = −cI4 + is(σ1 ⊗σ1) (and analogously


EXACT NON-PERTURBATIVE BOUNDS FOR CLOVER-IMPROVED SU(N) LATTICE QCD
5
for µ = 1), yielding (7). In the computational basis (| + +⟩, | −−⟩, | + −⟩, | −+⟩), σ1 ⊗σ1 + σ2 ⊗σ2
vanishes on span{| + +⟩, | −−⟩} and acts as 2(| + −⟩⟨−+ | + | −+⟩⟨+ −|) on span{| + −⟩, | −+⟩},
while σ3 ⊗σ3 equals +1 on the former and −1 on the latter; block-diagonalizing (7) yields (8)
immediately.
□
4. 4D Dynamical Bakry–Émery Curvature and Clover Susceptibility
We now control the full dynamical 4D SU(N) clover-improved QCD measure dµSW
∝
e−SW (U)−SSW(U) dU, where SSW(U) := −ln det(DSW(U)†DSW(U)) = −2 Re ln det DSW(U).
Theorem 4.1 (4D dynamical clover Bakry–Émery curvature ﬂoor and susceptibility ceiling). Let
Λ = TNτ ×T3
L (Nτ, L ≥4 even), N ≥2, γ := β/N2 > 0, m0 > 3|cSW|, and δSW := m0−3|cSW| > 0.
Deﬁne the pure-gauge curvature ﬂoor κYM := N(1
2 −24γ), dynamical clover Hessian constant, and
net curvature ﬂoor
HSW(m0, cSW) := 8 + 96|cSW|
δSW
+ 8 + 48c2
SW
δ2
SW
,
(9)
κSW(N, γ, m0, cSW) := κYM(N, γ) −HSW(m0, cSW).
Whenever κSW(N, γ, m0, cSW) > 0, uniformly in volume V :
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS := P
e∈E Tr(X†
eYe) on SU(N)|E|,
Ric + Hess(SW + SSW) ≥κSW I, so µSW satisﬁes LSI(κSW) and Poincaré spectral gap λ1 ≥
κSW.
(2) The dynamical clover susceptibility χcSW(β, m0, cSW) := ∂2
cSWfSW(β, m0, cSW) obeys the
volume-uniform two-sided bound


χcSW(β, m0, cSW)


 ≤72N
δ2
SW
+
N
κSW(N, γ, m0, cSW)

8
√
6
δSW
+
24
q
1 + 6c2
SW
δ2
SW


2
.
(10)
Proof. For part (1), under ⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY ) on each su(N) link factor, the Killing
form is B(X, Y ) = Trsu(N)(adX adY ) = 2N Tr(XY ) = −2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) =
−1
4B(X, X) = N
2 ∥X∥2
HS. Along bi-invariant geodesics Ue(s) = UeesXe (X†
e = −Xe), diﬀerentiating
a single plaquette holonomy Up(s) = Ue1(s)σ1 · · · Ue4(s)σ4 twice at s = 0 yields four diagonal terms
bounded by ∥X2
ej∥1 = ∥Xej∥2
HS and six cross terms bounded by 2∥Xei∥HS∥Xej∥HS, whence
∥U′′
p ∥1 ≤
 4
X
j=1
∥Xej∥HS
2
≤4
X
e∈∂p
∥Xe∥2
HS,
| Hessp SW (X, X)| ≤4γN
X
e∈∂p
∥Xe∥2
HS.
Summing over 2(d −1) = 6 plaquettes per link in d = 4 proves | Hess SW (X, X)| ≤24γN∥X∥2
HS
and Ric + Hess SW ≥N(1
2 −24γ)I.
Next, for DSW = DW + cSWMclov, write D′
SW = D′
W + cSWM′
clov and D′′
SW = D′′
W + cSWM′′
clov,
so Hess SSW(X, X) = −2 Re Tr(D−1
SWD′′
SW −D−1
SWD′
SWD−1
SWD′
SW). For DW on Nτ, L ≥4 (disjoint
directed edge blocks, rank-2 spinor projectors P ±
e ), ∥D′
W ∥2
HS = 4∥X∥2
HS and ∥D′′
W ∥1 ≤4∥X∥2
HS. For
Mclov, because the six matrices σµν (µ < ν) are pairwise orthogonal in spinor Hilbert–Schmidt inner
product (Trspin(σµνσαβ) = 4δ{µ,ν},{α,β}), at every site x we have ∥M′
clov(x)∥2
HS = P
µ<ν ∥F H ′
µν (x)∥2
HS.
Since each plaquette obeys ∥(Up −U†
p)′∥HS ≤2 P
e∈∂p ∥Xe∥HS, summing over the 4 plaquettes in
plane (µ, ν) at corner x (16 link incidences) and applying Cauchy–Schwarz yields
∥F H ′
µν (x)∥2
HS ≤
1
16


4
X
q=1
X
e∈∂pq
∥Xe∥HS


2
≤
4
X
q=1
X
e∈∂pq
∥Xe∥2
HS.


6
LLUÍS ERIKSSON
Summing over all sites x and planes µ < ν counts each plaquette at its 4 corners and each link
on its 6 incident plaquettes (4 × 6 = 24 times), giving ∥M′
clov∥2
HS ≤24∥X∥2
HS. Crucially, because
D′
W is strictly oﬀ-diagonal in position while M′
clov is strictly site-diagonal, Tr((D′
W )†M′
clov) = 0
identically, yielding
∥D′
SW∥2
HS = ∥D′
W ∥2
HS + c2
SW∥M′
clov∥2
HS ≤
4 + 24c2
SW
∥X∥2
HS.
(11)
For the second derivative, ∥σµν∥1 = 4 gives ∥M′′
clov(x)∥1 ≤2 P
µ<ν ∥F H ′′
µν (x)∥1, and ∥F H ′′
µν (x)∥1 ≤
1
4
P4
q=1 ∥U′′
pq∥1 ≤P4
q=1
P
e∈∂pq ∥Xe∥2
HS.
Summing over x and µ < ν gives ∥M′′
clov∥1 ≤2 ·
24∥X∥2
HS = 48∥X∥2
HS, so ∥D′′
SW∥1 ≤(4 + 48|cSW|)∥X∥2
HS. Applying ∥D−1
SW∥op ≤1/δSW proves
| Hess SSW(X, X)| ≤HSW(m0, cSW)∥X∥2
HS and Ric + Hess(SW + SSW) ≥κSW I > 0, giving
LSI(κSW) [1, 2].
For part (2), compactness of SU(N)|E| and det(D†
SWDSW) ≥δ8NV
SW
> 0 justify diﬀerentiat-
ing (2) twice under the integral sign: χcSW = V −1⟨∂2
cSW ln det(D†
SWDSW)⟩+ V −1 VarµSW(Gc),
where Gc(U) := 2 Re Tr(D−1
SWMclov). Since ∂2
cSW ln det(D†
SWDSW) = −2 Re Tr((D−1
SWMclov)2) and
∥Mclov∥op ≤3, the connected term obeys V −1|⟨· · · ⟩| ≤2(4N)(3/δSW)2 = 72N/δ2
SW. For any unit
tangent vector X (∥X∥HS = 1), ⟨∇Gc, X⟩= 2 Re Tr(D−1
SWM′
clov −D−1
SWD′
SWD−1
SWMclov).
Using
∥D−1
SW∥HS ≤2
√
NV /δSW, ∥M′
clov∥HS ≤2
√
6, ∥D−1
SWMclovD−1
SW∥HS ≤6
√
NV /δ2
SW, and ∥D′
SW∥HS ≤
2
q
1 + 6c2
SW from (11), Cauchy–Schwarz yields ∥∇Gc∥HS ≤
√
NV
 8
√
6
δSW +
24√
1+6c2
SW
δ2
SW
. Applying
the Poincaré inequality VarµSW(Gc) ≤κ−1
SWE[∥∇Gc∥2
HS] cancels V identically and proves (10).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmarks in Tables 1–3 were certiﬁed by certify_clover_qcd.py in mpmath.iv at
140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Tables 1–3 display
6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed bounds).
Table 1. Certiﬁed 140-digit 4D all-coupling (∀β > 0) clover positivity gaps δNA
SW =
m0 −3|cSW| (non-Abelian SU(N)) vs. δAb
SW = m0 −
√
3|cSW| (Abelian/commuting),
cSW-sensitivity ceiling |∂cSWfSW|, and logarithmic shift |fSW −fW | (Theorem 2.1).
N
m0
cSW
δNA
SW ≥
δAb
SW ≥
|∂cSWfSW| ≤
|fSW −fW | ≤
2
4
1
1.000000
2.267949
48.000000
22.180710
3
4
1
1.000000
2.267949
72.000000
33.271065
3
5
1
2.000000
3.267949
36.000000
21.990978
3
5
3/2
0.500000
2.401923
144.000000
55.262043
3
6
3/2
1.500000
3.401923
48.000000
33.271065
3
8
2
2.000000
4.535898
36.000000
33.271065
4
5
1
2.000000
3.267949
48.000000
29.321304
4
6
3/2
1.500000
3.401923
64.000000
44.361420
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Benchmark Kernel. Our repos-
itory provides a four-part test suite (test_clover_qcd.py, 4/4 passing) and a standalone 49-line
Lean 4.36.0 kernel (CloverQcdCerts.lean):
• Direct 4D norm dichotomy and SU(2) singlet spectrum test:
Veriﬁes Trspin(σµνσαβ) =
4δ{µ,ν},{α,β}, ∥MAb
clov∥op ≤
√
3 (attained at Ek = Bk = 1), and exact spectrum {−3, 0, 0, 0, 0, +1, +1, +1}
for valid SU(2) plaquettes iσk.


EXACT NON-PERTURBATIVE BOUNDS FOR CLOVER-IMPROVED SU(N) LATTICE QCD
7
Table 2. Certiﬁed 140-digit 2D constant non-Abelian SU(2) four-plaquette clover
average ∥F H
01∥op = 2r(1−r), operator norm ∥M(2D)
clov ∥op = r(1−r) (peaking at 1/4 for
r = 1/2, strictly half the Φ = π/2 Abelian saturation 1/2), and exact closed-form
determinant det DSW(0) (Theorem 3.1).
sin2 α
m0
cSW
∥F H
01∥op ∈
∥M (2D)
clov ∥op ∈
det DSW(0) ∈
1/4
1
0
[0.375000, 0.375000]
[0.187500, 0.187500]
[4.192378, 4.192379]
1/4
1
1
[0.375000, 0.375000]
[0.187500, 0.187500]
[3.640249, 3.640250]
1/2
1
0
[0.500000, 0.500000]
[0.250000, 0.250000]
[11.353247, 11.353248]
1/2
1
1
[0.500000, 0.500000]
[0.250000, 0.250000]
[9.582027, 9.582028]
1/2
3/2
1
[0.500000, 0.500000]
[0.250000, 0.250000]
[25.127211, 25.127212]
1/
√
2
1
1
[0.414213, 0.414214]
[0.207106, 0.207107]
[21.483779, 21.483780]
Table 3. Certiﬁed 140-digit 4D full dynamical SU(N) clover-improved QCD
Bakry–Émery curvature ﬂoor κSW = κYM −HSW > 0 and volume-uniform dy-
namical clover susceptibility ceiling |χcSW| (Theorem 4.1).
N
γ
m0
cSW
δSW
κYM ≥
HSW ≤
κSW ≥
|χcSW| ≤
2
1/100 250
1
247.0 0.520000 0.421971 0.098029
0.134166
3
1/200 120
1
117.0 1.139999 0.892980 0.247020
0.375593
3
1/100 150
1
147.0 0.779999 0.710075 0.069925
0.806377
3
1/100 220
3/2
215.5 0.779999 0.707835 0.072165
0.363428
4
1/100 120
1
117.0 1.040000 0.892980 0.147020
0.827107
4
1/80
200
1
197.0 0.799999 0.529362 0.270638
0.158513
6
1/100
80
1
77.0
1.559999 1.360095 0.199905
2.183825
6
1/100 120
3/2
115.5 1.559999 1.324713 0.235287
0.826900
r
∥M (2D)
clov (α)∥op
0
0.25
0.50
0.75
1.00
0
0.15
0.30
0.45
0.50
Φ = π/2 Abelian saturation (1/2)
const. SU(2) peak 1/4 (r = 1/2)
(a) 2D clover-averaging suppression
m0
κSW (4D)
50
100
150
200
250
0
0.35
0.70
1.05
1.40
N = 6 (cSW = 1)
N = 3 (cSW = 1)
(b) 4D dynamical clover curvature
Figure 1. Certiﬁed clover-improved QCD proﬁles. (a) Exact 2D four-plaquette
clover norm ∥M(2D)
clov (α)∥op = r(1 −r) for constant SU(2) links (peaking at 1/4 at
r = sin2 α = 1/2) versus the universal ceiling 1/2 saturated by uniform Φ = π/2
Abelian ﬂux (Theorem 3.1). (b) 4D dynamical Bakry–Émery curvature ﬂoor κSW
at γ = 1/100, cSW = 1 (Theorem 4.1).
• Direct 2D four-plaquette clover average and Abelian saturation test: Explicitly sums all four
oriented plaquettes Q01 = P1 +P2 +P3 +P4 to conﬁrm F H
01 = −2r(1−r)σ3, veriﬁes Table 2
to 10−9, and conﬁrms ∥M(2D)
clov ∥op = 1/2 for uniform Φ = π/2 Abelian ﬂux on L = 4.


8
LLUÍS ERIKSSON
• Direct 2D 4×4 lattice orthogonality and ﬁnite-diﬀerence Hessian test: Directly constructs all
four clover plaquettes per site on a random 4×4 SU(2) lattice, conﬁrming Tr((D′
W )†M′
clov) =
0 to 10−10, the clover derivative bounds, and | Hess SSW|.
• Zero-axiom Lean 4.36.0 benchmark kernel: CloverQcdCerts.lean compiles cleanly under
-DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms reporting zero
axioms across all ﬁve theorems certifying all 22 outward-rounded (1012) inequalities and 4D
combinatorial identities (analytical proofs are given in Sections 2–4).
6. Scope and Limitations
(1) All-ﬁeld vs. admissible-ﬁeld clover positivity window: Theorem 2.1 requires m0 > 3|cSW| so
that positivity holds on every U ∈SU(N)|E| without admissibility assumptions; restricting
to smooth Lüscher-admissible ﬁelds (∥Up −IN∥op ≤ε) tightens the clover bound to 3ε|cSW|.
(2) Heavy-quark strong-coupling Bakry–Émery window: Theorem 4.1 requires κSW > 0, re-
stricting dynamical susceptibility control to strong gauge coupling (γ < 1/48) and heavy
bare quark mass (m0 scaling linearly with 96|cSW|/N at large m0); extending O(a)-improved
dynamical control to light quarks at weak coupling remains open.
Data and Code Availability
All veriﬁcation scripts (certify_clover_qcd.py, generate_lean.py), certiﬁed 140-digit data
(clover_qcd_certs.json), independent tests (test_clover_qcd.py), and the standalone zero-
axiom Lean 4.36.0 benchmark kernel (CloverQcdCerts.lean) are archived online at:
https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
4. Karl Jansen and Rainer Sommer, O(a) improvement of lattice QCD with two ﬂavors of Wilson quarks, Nucl. Phys.
B 530 (1998), 185–203.
5. Martin Lüscher, Stefan Sint, Rainer Sommer, and Peter Weisz, Chiral symmetry and O(a) improvement in lattice
QCD, Nucl. Phys. B 478 (1996), 365–400.
6. Martin Lüscher, Stefan Sint, Rainer Sommer, Peter Weisz, and Ulli Wolﬀ, Non-perturbative O(a) improvement of
lattice QCD, Nucl. Phys. B 491 (1997), 323–343.
7. B. Sheikholeslami and R. Wohlert, Improved continuum limit lattice action for QCD with Wilson fermions, Nucl.
Phys. B 259 (1985), 572–596.
8. Kenneth G. Wilson, Conﬁnement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-7V52AJXECC88CVDM/
