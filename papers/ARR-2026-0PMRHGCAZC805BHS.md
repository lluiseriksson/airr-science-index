# Exact Non-Perturbative Bounds for Lattice QCD Conserved Vector-Current Correlators, Pion Electromagnetic Form-Factor Plateaus, 1D Susceptibility Order Reversal, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/](https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/ARR-2026-0PMRHGCAZC805BHS-v1.pdf](https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/ARR-2026-0PMRHGCAZC805BHS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0PMRHGCAZC805BHS` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** conserved vector current, pion electromagnetic form factor, staggered Ward-Takahashi identity, quark-number susceptibility order reversal, 1D SU(2) lattice QCD, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.12/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731284](https://doi.org/10.5281/zenodo.24731284) · **ARK:** [ark:/77985/a1arr20260pmrhgcazc805bhs.v1](https://n2t.net/ark:/77985/a1arr20260pmrhgcazc805bhs.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Conserved Vector-Current Correlators, Pion Electromagnetic Form-Factor Plateaus, 1D Susceptibility Order Reversal, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-0PMRHGCAZC805BHS (v1). https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/ https://doi.org/10.5281/zenodo.24731284

```bibtex
@article{arr_2026_0pmrhgcazc805bhs,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Conserved Vector-Current Correlators, Pion Electromagnetic Form-Factor Plateaus, 1D Susceptibility Order Reversal, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0PMRHGCAZC805BHS (v1)},
  url     = {https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/},
  doi     = {10.5281/zenodo.24731284},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for Kogut-Susskind staggered conserved vector-current two-point correlators, pion electromagnetic three-point form-factor functions, and quark-number susceptibilities in SU(N) lattice QCD (N >= 2, m > 0): (1) configuration-by-configuration matrix Ward identities V_d(t)-V_d(t-1)=[P_t,D(U)] and V_d(t)^2=(1/4)(P_t+P_{t+1}) prove exact two-plateau pion EM normalization (Z_V = 1, F_pi^em(0) = 1) with step jump C_PP(t_f; U), exact midpoint symmetry under unitary staggered time reflection R, exact constancy of C_{V_d V_d}(t; U) on 1 <= t <= N_tau - 1, exact zero-momentum tadpole cancellation, and sharp spectral ceilings 1/(2m^2) and 1/(2m^3) at all beta >= 0; (2) in exact 1D SU(2) staggered QCD, Euler Beta integrals and heavy-quark asymptotics prove a complete all-Nf susceptibility order reversal across bare quark mass (reversal factor 4N_f+1) with closed forms for N_f in {0,1,2,3} and exact algebraic crossings c_01, c_02, c_12; and (3) in 4D dynamical QCD (kappa_QCD > 0), Bakry-Emery LSI and disjoint hopping-block bounds prove separation-uniform O(1/(N^2 V)) variances and Theta(N^2 V) Herbst concentration. All 22 benchmark rows are certified at 140-digit precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD CONSERVED
VECTOR-CURRENT CORRELATORS, PION ELECTROMAGNETIC
FORM-FACTOR PLATEAUS, EXACT 1D SUSCEPTIBILITY ORDER
REVERSAL, AND 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the ex-
act point-split conserved Kogut–Susskind staggered vector current Vd(t), three-point pion electro-
magnetic form-factor correlators CP VdP (tf, tJ), connected quark-number susceptibilities χconn
q
, and
conserved vector-current two-point correlators CVdVd(t) in SU(N) lattice QCD (N ≥2, bare quark
mass m > 0) on even periodic tori Λ = TNτ × Td−1
Ns . First (Theorem 2.1), at every coupling β ≥0
and on every individual gauge configuration U, the Hermitian conserved vector current satisfies
the exact commutator identity Vd(t) −Vd(t −1) = [Pt, D(U)] and Vd(t)2 = 1
4(Pt + Pt+1). Conse-
quently, on every configuration U, the three-point pion electromagnetic correlator CP VdP (tf, tJ; U)
is strictly piecewise constant in the current insertion time tJ—taking constant value Q+(tf; U) on
0 ≤tJ ≤tf −1 and Q−(tf; U) on tf ≤tJ ≤Nτ −1—with exact jump Q+(tf; U) −Q−(tf; U) ≡
CP P (tf; U) (proving exact unit charge renormalization ZV = 1 and F em
π (0) ≡1 with zero discretiza-
tion artifacts), charge-conjugation reality ⟨CP VdP ⟩∈R, and exact half-torus midpoint symmetry
⟨Q+(Nτ/2)⟩= −⟨Q−(Nτ/2)⟩=
1
2⟨CP P (Nτ/2)⟩via unitary staggered time reflection R. Simul-
taneously, CVdVd(t; U) is strictly real and constant across all 1 ≤t ≤Nτ −1, and the temporal
hopping tadpole cancels identically: χconn
q
(U) := Td(U) + PNτ −1
t=0
CVdVd(t; U) = NτCVdVd(1; U).
Second (Theorem 3.1), in exact 1D SU(2) staggered QCD (Nτ ≥4 even, antiperiodic boundary
conditions, c := cosh(Nτ arsinh m)), we prove an exact all-Nf susceptibility order-reversal theorem:
for every Nf ∈Z≥0, the chiral limit limm→0+ χq/Nτ =
2(Nf +1)
4Nf +1
strictly decreases in Nf (from
2 at Nf = 0 down to
1
2 as Nf →∞), whereas the heavy-quark asymptote χq/(Nτe−2Nτ µ) →
2(Nf + 1) strictly increases linearly in Nf (an exact reversal factor 4Nf + 1), with closed forms
for Nf ∈{0, 1, 2, 3} and exact algebraic crossing thresholds c01 =
√
2+
√
13
2
and c12 =
q
7+
√
57
8
separating all four (Nf = 0, 1, 2) ordering regimes. Third (Theorem 4.1), in full dynamical 4D
SU(N) lattice QCD (κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0), exploiting P
s V4(s)2 = 1
2I and disjoint
nearest-neighbor blocks proves separation-uniform gradient ceilings ∥∇bCV4V4(t)∥2
HS ≤2m2+1
NV m6 and
∥∇bCP V4P (tf, tJ)∥2
HS ≤
m2+4
NV m8 , yielding O(1/(N 2V )) variance ceilings and Θ(N 2V ) Herbst con-
centration. Analytic proofs appear in Sections 2–4; 22 benchmark rows are certified in 140-digit
mpmath.iv arithmetic and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
Conserved electromagnetic vector currents play a dual foundational role in lattice quantum
chromodynamics: three-point insertions along a charged pseudoscalar propagator determine the
pion electromagnetic form factor Fπ(Q2) and charge normalization ZV [7], while two-point temporal
charge-current correlators govern the quark-number susceptibility χq probing deconfinement and
baryon-number fluctuations [3]. With Kogut–Susskind staggered quarks [9, 5], the exact point-split
conserved vector current [4] enforces exact current conservation configuration by configuration at
every bare quark mass m > 0.
In this paper we prove three cluster-expansion-free non-perturbative theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling vector Ward identities, exact pion EM plateaus, and tadpole can-
cellation (Theorem 2.1): Exact matrix conservation Vd(t)−Vd(t−1) = [Pt, D(U)], piece-
wise constancy of CPVdP (tf, tJ; U) with exact jump Q+ −Q−= CPP (tf; U), exact midpoint
symmetry ⟨Q+(Nτ/2)⟩= 1
2⟨CPP (Nτ/2)⟩, constancy of CVdVd(t; U) on 1 ≤t ≤Nτ −1, and
exact tadpole cancellation χconn
q
(U) = NτCVdVd(1; U).
(2) Exact 1D SU(2) all-Nf susceptibility order-reversal theorem (Theorem 3.1): In
1D staggered QCD [2, 8], exact Wallis/Beta evaluation proves χq(0+)/Nτ = 2(Nf+1)
4Nf+1 (de-
creasing in Nf) versus heavy-quark asymptote 2(Nf + 1)e−2Nτµ (increasing in Nf), with
exact algebraic crossing points c01 =
√
2+
√
13
2
and c12 =
q
7+
√
57
8
traversing all four ordering
regimes of (Nf = 0, 1, 2).
(3) Dynamical 4D QCD concentration (Theorem 4.1): Inside κQCD > 0, P
s V4(s)2 = 1
2I
and Bakry–Émery hypercontractivity [1, 6] prove uniform O(1/(N2V )) variance ceilings and
Θ(N2V ) Herbst concentration for bCV4V4(t) and bCPV4P (tf, tJ).
2. All-Coupling Conserved Vector Ward Identities and Pion EM Plateaus
Let Λ = TNτ × Td−1
Ns
(d ≥2, Nτ, Ns ≥4 even, V = NτNd−1
s
, Vs = Nd−1
s
, |E| = dV ) carry
SU(N) links (N ≥2) with Wilson action SW (U) = β P
p∈P (1 −1
N Re Tr Up) (β ≥0), periodic
fermion boundary conditions, and Kogut–Susskind staggered Dirac operator D(U) = mI+̸ D(U)
(m > 0), where̸
D(U)xy :=
1
2
Pd
µ=1 ηµ(x)(Ux,µδy,x+ˆeµ −U †
y,µδy,x−ˆeµ), ηµ(x) := (−1)
∑
ν<µ xν,
ε(x) := (−1)
∑d
µ=1 xµ, G(U) := D(U)−1 (∥G(U)∥op ≤
1
m, G(U)† = εG(U)ε), and dµdyn(U) ∝
e−SW (U)(det D(U))Nf dU (Nf ∈Z≥0). For each time slice t ∈ZNτ , let Pt denote the orthogonal
slice projector ((Pt)xy = δxd,tδxy), E(t)xy := ε(x)δxd,tδxy, and define the zero-momentum point-split
conserved temporal vector current Vd(t) and temporal hopping operator Kd(t) on CNV by
Vd(t)xy := 1
2ηd(x) δxd,t Ux,d δy,x+ˆed + 1
2ηd(y) δyd,t U †
y,d δx,y+ˆed,
Kd(t)xy := 1
2ηd(x) δxd,t Ux,d δy,x+ˆed −1
2ηd(y) δyd,t U †
y,d δx,y+ˆed.
(1)
Notice that Vd(t)† = Vd(t) (Hermitian), εVd(t)ε = −Vd(t), ∥Vd(t)∥op =
1
2, and directly from
unitarity of Ux,d,
Vd(t)2 = 1
4
Pt + Pt+1

,
Nτ−1
X
t=0
Vd(t)2 = 1
2I.
(2)
In the connected flavor-nonsinglet channel (exact for a charged pion π+ = ¯dγ5u when Nf ≥2),
define for 1 ≤tf ≤Nτ −1 and t, tJ ∈ZNτ the pseudoscalar two-point correlator CPP (tf; U) :=
1
NVs Tr(E(tf)G(U)E(0)G(U)) ≥0, the three-point pion electromagnetic form-factor correlator, the
two-point temporal vector-current correlator, and the temporal hopping tadpole:
CPVdP (tf, tJ; U) :=
1
NVs
Tr
E(tf) G(U) Vd(tJ) G(U) E(0) G(U)

,
CVdVd(t; U) := −
1
NVs
Tr
Vd(t) G(U) Vd(0) G(U)

,
Td(U) :=
1
NVs
Tr
Kd(0) G(U)

.
(3)
Theorem 2.1 (All-Coupling Vector Ward Identities, Pion EM Plateaus, and Tadpole Cancella-
tion). For SU(N) lattice QCD (N ≥2, d ≥2, Nτ, Ns ≥4 even, β ≥0, Nf ∈Z≥0, m > 0):
(1) Exact matrix conservation and piecewise-constant pion EM plateaus: On every
U ∈SU(N)|E| and every t, tJ ∈ZNτ (1 ≤tf ≤Nτ −1),
Vd(t) −Vd(t −1) =

Pt, D(U)

,
(4)


CONSERVED VECTOR CURRENTS, PION EM PLATEAUS, AND SUSCEPTIBILITY REVERSAL
3
and the three-point pion electromagnetic correlator obeys
CPVdP (tf, tJ; U) −CPVdP (tf, tJ −1; U) =
δtJ,0 −δtJ,tf

CPP (tf; U).
(5)
Hence, on every individual configuration U, CPVdP (tf, tJ; U) takes exactly two plateau val-
ues: Q+(tf; U) on 0 ≤tJ ≤tf −1 and Q−(tf; U) on tf ≤tJ ≤Nτ −1, with exact
unit-charge jump Q+(tf; U) −Q−(tf; U) ≡CPP (tf; U), giving ZV = 1 and F em
π (0; tf) :=
⟨Q+(tf) −Q−(tf)⟩/⟨CPP (tf)⟩≡1 whenever ⟨CPP (tf)⟩> 0.
(2) Charge-conjugation reality and midpoint symmetry: Under µdyn, ⟨CPVdP (tf, tJ)⟩∈
R is real, and at the midpoint tf = Nτ/2,

Q+(Nτ/2)

= −

Q−(Nτ/2)

= 1
2

CPP (Nτ/2)

≥0.
(6)
(3) Exact CVdVd(t) constancy, tadpole cancellation, and spectral ceilings: On every
U ∈SU(N)|E|, CVdVd(t; U) ∈R is constant for all 1 ≤t ≤Nτ −1, satisfies CVdVd(1; U) −
CVdVd(0; U) = Td(U), and obeys the exact connected quark-number susceptibility identity
χconn
q
(U) := Td(U) +
Nτ−1
X
t=0
CVdVd(t; U) = Nτ CVdVd(1; U),
(7)
with sharp universal spectral ceilings |CVdVd(t; U)| ≤
1
2m2 (asymptotically attained at t = 0
as m →∞) and |CPVdP (tf, tJ; U)| ≤
1
2m3 .
Proof. For part (1), letting Πx denote the single-site projector ((Πx)yz = δxyδxz) and defining
Vi(x)yz := 1
2ηi(x)(Ux,iδyxδz,x+ˆei+U †
x,iδy,x+ˆeiδzx) with ηµ(x−ˆeµ) = ηµ(x) gives Pd
µ=1(Vµ(x)−Vµ(x−
ˆeµ)) = [Πx, D(U)] at every site x (the diagonal mass term mI commutes with Πx). Summing
over x ∈Td−1
Ns
at fixed xd = t telescopes every spatial divergence to 0, proving (4). From (4),
G(Vd(tJ) −Vd(tJ −1))G = GPtJ −PtJG; substituting into (3) and using PtJE(s) = E(s)PtJ =
δtJ,sE(s) yields
Tr
E(tf)(GPtJ −PtJG)E(0)G

=
δtJ,0 −δtJ,tf

Tr
E(tf)GE(0)G

,
proving (5) and the two-plateau structure with jump Q+(tf; U) −Q−(tf; U) = CPP (tf; U).
For part (2), complex conjugation U 7→U ∗preserves Haar measure, SW (U ∗) = SW (U), and
det D(U ∗) = det D(U) = det D(U) > 0, while satisfying G(U ∗) = G(U)∗, Vd(t; U ∗) = Vd(t; U)∗,
and E(t)∗= E(t), so CPVdP (tf, tJ; U ∗) = CPVdP (tf, tJ; U), proving ⟨CPVdP (tf, tJ)⟩∈R. Under the
unitary staggered time-reflection operator (Rψ)(x, t) := (−1)tψ(x, −t) and reflected configuration
U T (U T
(x,t),i = U(x,−t),i, U T
(x,t),d = U †
(x,−t−1),d), we have RD(U)R† = D(U T ) (preserving µdyn),
RE(t)R† = E(−t), and RVd(t; U)R† = −Vd(−t −1; U T ) (because (−1)t(−1)t+1 = −1 flips the
sign on temporal links). At tf = Nτ/2 (−tf ≡tf (mod Nτ)), choosing tJ = 0 maps −tJ −1 =
Nτ −1 ≥tf, yielding Q+(Nτ/2; U) = −Q−(Nτ/2; U T ); taking expectations and combining with
⟨Q+ −Q−⟩= ⟨CPP (Nτ/2)⟩proves (6).
For part (3), using G† = εGε, Vd(t)† = Vd(t), and εVd(t)ε = −Vd(t) gives Tr(Vd(t)GVd(0)G) =
Tr(G†Vd(0)G†Vd(t)) = Tr(GVd(0)GVd(t)), so CVdVd(t; U) ∈R. Applying (4) gives CVdVd(t; U) −
CVdVd(t −1; U) = −
1
NVs Tr((PtD −DPt)GVd(0)G) = −
1
NVs Tr([Pt, Vd(0)]G). Since Vd(0) connects
only slices 0 and 1, [Pt, Vd(0)] = 0 for all 2 ≤t ≤Nτ −1, proving CVdVd(t; U) = CVdVd(1; U)
for all 1 ≤t ≤Nτ −1. At t = 1, direct entry inspection gives [P1, Vd(0)]x,x+ˆed = −1
2ηd(x)Ux,d
(xd = 0) and [P1, Vd(0)]x+ˆed,x = + 1
2ηd(x)U †
x,d, i.e., [P1, Vd(0)] = −Kd(0), yielding CVdVd(1; U) −
CVdVd(0; U) =
1
NVs Tr(Kd(0)G) = Td(U). Summing CVdVd(0; U) = CVdVd(1; U) −Td(U) with the
Nτ −1 equal terms CVdVd(1; U) cancels Td(U) identically and proves (7).
Finally, by Cauchy–
Schwarz, ∥G∥op ≤
1
m, and (2), ∥Vd(t)∥2
HS =
1
4 Tr(Pt + Pt+1) =
1
2NVs, whence |CVdVd(t; U)| ≤


4
LLUÍS ERIKSSON
1
NVs ∥Vd(t)∥HS∥G∥2
op∥Vd(0)∥HS ≤
1
2m2 (and CVdVd(0; U) = −
1
2m2 + O(m−4) as m →∞), while
rank(E(tf)) = NVs, ∥E(t)∥op = 1, and ∥Vd(tJ)∥op = 1
2 yield |CPVdP (tf, tJ; U)| ≤
1
2m3 .
□
3. Exact 1D SU(2) All-Nf Quark-Number Susceptibility Order Reversal
Consider 1D SU(2) dynamical staggered QCD [2, 8] on an even temporal ring TNτ (Nτ ≥4
even, antiperiodic boundary conditions, bare mass m > 0, Nf ∈Z≥0 degenerate flavors, µ :=
arsinh m > 0, c := cosh(Nτµ) > 1, s := sinh(Nτµ) > 0). Introducing a quark chemical potential
µq multiplies forward temporal links by e+µq and backward links by e−µq, shifting the Polyakov
eigenangle θ 7→θ−iNτµq in det D1D(m, θ; µq) = 21−Nτ (cosh(Nτµ)+cos(θ−iNτµq)). Differentiating
twice at µq = 0 gives the single-color connected quark-number susceptibility
χq(θ) := 1
Nτ
∂2
∂µ2q
ln det D1D(m, θ; µq)


µq=0 = Nτ
1 + c cos θ
(c + cos θ)2 ,
(8)
and the Nf-flavor SU(2) expectation with Haar-Weyl measure dµH(θ) = 2
π sin2 θ dθ on [0, π] is
χSU(2)
q
(m; Nτ, Nf)
Nτ
=
R π
0 (1 + c cos θ)(c + cos θ)2Nf−2 sin2 θ dθ
R π
0 (c + cos θ)2Nf sin2 θ dθ
.
(9)
Theorem 3.1 (Exact 1D SU(2) All-Nf Quark-Number Susceptibility Order Reversal). For 1D
SU(2) staggered QCD (Nτ ≥4 even, antiperiodic boundary conditions, m > 0, µ = arsinh m,
c = cosh(Nτµ) > 1):
(1) Exact closed forms for Nf ∈{0, 1, 2, 3}: For every m > 0,
χq(Nf = 0)
Nτ
= 2 e−2Nτµ = 2
c −
p
c2 −1
2,
χq(Nf = 1)
Nτ
=
1
c2 + 1
4
,
χq(Nf = 2)
Nτ
=
6c2 + 1
4
c4 + 3
2c2 + 1
8
,
χq(Nf = 3)
Nτ
=
2c4 + 2c2 + 1
8
c6 + 15
4 c4 + 15
8 c2 + 5
64
.
(10)
(2) All-Nf order-reversal theorem: For every Nf ∈Z≥0,
lim
m→0+
χq(m; Nτ, Nf)
Nτ
= 2(Nf + 1)
4Nf + 1 ,
lim
m→∞
χq(m; Nτ, Nf)
Nτ e−2Nτµ
= 2(Nf + 1).
(11)
Thus the chiral limit strictly decreases in Nf (from 2 at Nf = 0 down to 1
2 as Nf →∞),
whereas the heavy-quark asymptote strictly increases linearly in Nf, yielding an exact chiral-
to-heavy reversal factor of 4Nf + 1 for every Nf ∈Z≥0.
(3) Exact algebraic crossing thresholds and four ordering regimes: For (Nf = 0, 1, 2),
the pairwise crossings occur at exact unique thresholds 1 < c01 < c02 < c12 given by
c01 =
p
2 +
√
13
2
≈1.183802,
c02 ≈1.220276,
c12 =
s
7 +
√
57
8
≈1.348603,
(12)
partitioning c ∈(1, ∞) into all four strict flavor-ordering regimes: χq(0) > χq(1) > χq(2)
on (1, c01); χq(1) > χq(0) > χq(2) on (c01, c02); χq(1) > χq(2) > χq(0) on (c02, c12); and
the completely inverted hierarchy χq(2) > χq(1) > χq(0) on (c12, ∞).
Proof. For part (1), set I(c) := 2
π
R π
0
sin2 θ
c+cos θ dθ = 2(c−
√
c2 −1) = 2e−Nτµ (evaluated via the Poisson
kernel
sin2 θ
c+cos θ = c −cos θ −
c2−1
c+cos θ and 1
π
R π
0
dθ
c+cos θ = (c2 −1)−1/2). At Nf = 0, writing
1+c cos θ
(c+cos θ)2 =
c
c+cos θ −
c2−1
(c+cos θ)2 yields χq(0)
Nτ
= c I(c)+(c2 −1)I′(c) = 2c(c−s)+s2 · −2(c−s)
s
= 2(c−s)2 = 2e−2Nτµ.
For Nf ∈{1, 2, 3}, the denominator (c + cos θ)2 cancels completely against (c + cos θ)2Nf , leaving
polynomials in cos θ integrated via the exact Haar moments 2
π
R π
0 cos2k θ sin2 θ dθ = 1, 1
4, 1
8, 5
64 for
k = 0, 1, 2, 3 (odd moments vanish), directly giving (10).


CONSERVED VECTOR CURRENTS, PION EM PLATEAUS, AND SUSCEPTIBILITY REVERSAL
5
For part (2), for Nf = 0 the limits in (11) follow immediately from 2e−2Nτµ (which gives 2 at
m →0+ and coeﬀicient 2 at m →∞). For every Nf ≥1, setting c = 1 in (9) and substituting
θ = 2ϕ (ϕ ∈[0, π/2], 1 + cos θ = 2 cos2 ϕ, sin2 θ = 4 sin2 ϕ cos2 ϕ) evaluates the ratio via Euler’s
Beta function B(a, b) = Γ(a)Γ(b)
Γ(a+b) :
lim
m→0+
χq(m; Nτ, Nf)
Nτ
= 1
2
R π/2
0
cos4Nf ϕ sin2 ϕ dϕ
R π/2
0
cos4Nf+2 ϕ sin2 ϕ dϕ
= B(2Nf + 1
2, 3
2)
2 B(2Nf + 3
2, 3
2) = 2(Nf + 1)
4Nf + 1 .
As m →∞(c →∞, c−2 = 4e−2Nτµ(1 + O(e−2Nτµ))), expanding the integrand in (9) gives
(1 + cx)(c + x)2Nf−2 = c2Nf−21 + cx + (2Nf −2)x2 + O(c−1)

with x = cos θ; taking the Haar expectation (⟨1⟩H = 1, ⟨x2⟩H = 1
4, and all odd moments ⟨x2k+1⟩H =
0, so the next non-vanishing term enters at O(c−2)) and dividing by ZNf = c2Nf (1+O(c−2)) yields
χq
Nτ = 1+(2Nf−2)/4
c2
(1 + O(c−2)) = Nf+1
2c2 (1 + O(c−2)) ∼2(Nf + 1)e−2Nτµ, proving (11).
For part (3), setting y := e2Nτµ > 1 (c2 =
y+2+y−1
4
), the equality χq(0) = χq(1) becomes
2
y =
4y
y2+3y+1
⇐⇒
y2 −3y −1 = 0, with unique root y01 = 3+
√
13
2
(y01 + y−1
01 =
√
13), giving
c01 =
√
2+
√
13
2
. Similarly, χq(1) = χq(2) ⇐⇒4(c4 + 3
2c2 + 1
8) = (6c2 + 1)(c2 + 1
4) ⇐⇒8c4 −
14c2 −1 = 0, with unique positive root c12 =
q
7+
√
57
8
> c01. Finally, χq(0)/χq(2) =
8(c4+ 3
2 c2+1/8)
(6c2+1)y
equals 3 > 1 at c = 1, equals χq(1)(c01)
χq(2)(c01) > 1 at c = c01, and equals χq(0)(c12)
χq(1)(c12) < 1 at c = c12;
direct differentiation confirms χq(0)/χq(2) is strictly decreasing on (1, ∞) (yielding a unique root
c02 ∈(c01, c12)), proving (12) and all four regimes.
□
4. Dynamical 4D QCD Bakry–Émery Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ), equip
SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I). For Nf ∈Z≥0 degenerate Kogut–Susskind
staggered flavors of bare mass m > 0 and γ := β/N2 ≥0, recall κQCD := N( 1
2 −24γ) −Nf m+1
2m2 .
For any t, tf, tJ ∈ZNτ , define the spacetime-averaged conserved vector-current two-point estimator
and three-point pion electromagnetic form-factor estimator
bCV4V4(t; U) := −1
NV
Nτ−1
X
s=0
Tr
V4(s + t) G(U) V4(s) G(U)

,
bCPV4P (tf, tJ; U) :=
1
NV
Nτ−1
X
s=0
Re Tr
E(s + tf) G(U) V4(s + tJ) G(U) E(s) G(U)

.
(13)
Theorem 4.1 (Dynamical 4D QCD Concentration for bCV4V4(t) and bCPV4P (tf, tJ)). Let Λ = TNτ ×
T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0. Then
µdyn satisfies LSI(κQCD), and for all t, tf, tJ ∈ZNτ :
(1) Separation- and volume-uniform Riemannian gradient ceilings: For every U ∈
SU(N)|E|,


∇bCV4V4(t)


2
HS ≤2m2 + 1
NV m6 ,


∇bCPV4P (tf, tJ)


2
HS ≤m2 + 4
NV m8 .
(14)


6
LLUÍS ERIKSSON
(2) Volume-uniform O(1/(N2V )) variance ceilings and Θ(N2V ) Herbst concentra-
tion: For every u > 0, setting cV V := Nm6κQCD
2(2m2+1) and cPV P := Nm8κQCD
2(m2+4) ,
V Varµdyn( bCV4V4(t)) ≤
2m2 + 1
Nm6κQCD
,
µdyn
| bCV4V4(t) −E bCV4V4(t)| ≥u

≤2e−cV V V u2,
V Varµdyn( bCPV4P (tf, tJ)) ≤
m2 + 4
Nm8κQCD
,
µdyn
| bCPV4P −E bCPV4P | ≥u

≤2e−cP V P V u2.
(15)
Proof. On the even 4D torus, Ric = N
2 I and | Hess SW [X, X]| ≤24γN∥X∥2
HS. For each staggered
flavor, writing G = mH−̸
DH with H := (D†D)−1 = (m2I−̸
D2)−1, the ε-even part mH
annihilates Tr(mHD′′) = 0 against the ε-odd second derivative D′′, while ∦ DH∥op ≤
1
2m, ∥D′′∥1 ≤
∥X∥2
HS, and ∥D′∥2
HS = 1
2∥X∥2
HS (by disjointness of the 2|E| hopping blocks) yield


Hess(−ln det D)[X, X]


 =


Tr(GD′′ −GD′GD′)


 ≤m + 1
2m2 ∥X∥2
HS;
hence Bakry–Émery proves LSI(κQCD) [1].
For part (1), because Nτ, Ns ≥4 ensures all 2|E| = 8V ordered nearest-neighbor pairs (x, x ±
ˆeµ) index pairwise disjoint N × N blocks of any matrix M, any resolvent variation δF (1) =
−1
NV Re Tr(M δD) obeys ∥∇(1)F∥2
HS ≤
1
2N2V 2 ∥M∥2
HS ≤
1
2NV ∥M∥2
op, and any temporal-link varia-
tion δF (2) =
1
NV
PNτ−1
r=0
Re Tr((δV4(r))Kr) obeys ∥∇(2)F∥2
HS ≤
1
2N2V 2
PNτ−1
r=0
∥Kr∥2
HS. We bound
both parts using ∥G∥op ≤1
m, P
s Ps = I, and P
s V4(s)2 = 1
2I from (2):
• For bCV4V4(t), the resolvent matrix is MV V = −G(Tt+T−t)G where Tt := P
s V4(s+t)GV4(s).
For any unit vectors u, v ∈CNV , Cauchy–Schwarz and (2) give


⟨u, Ttv⟩


 ≤1
m
 Nτ−1
X
s=0
∥V4(s + t)u∥2
2
!1/2 Nτ−1
X
s=0
∥V4(s)v∥2
2
!1/2
=
1
2m,
so ∥MV V ∥op ≤
1
m3 and ∥∇(1)∥2
HS ≤
1
2NV m6 . For the explicit δV4(r) term, Kr = −(GV4(r −
t)G + GV4(r + t)G); using ∥A + B∥2
HS ≤2∥A∥2
HS + 2∥B∥2
HS and
Nτ−1
X
r=0
∥GV4(r)G∥2
HS ≤1
m2 Tr
 
G†
 Nτ−1
X
r=0
V4(r)2
!
G
!
=
1
2m2 Tr(G†G) ≤NV
2m4
gives P
r ∥Kr∥2
HS ≤
2NV
m4 , hence ∥∇(2)∥2
HS ≤
1
NV m4 . Combining via ∥∇(1) + ∇(2)∥2
HS ≤
2∥∇(1)∥2
HS + 2∥∇(2)∥2
HS yields ∥∇bCV4V4(t)∥2
HS ≤
1
NV m6 +
2
NV m4 = 2m2+1
NV m6 .
• For bCPV4P (tf, tJ), the resolvent matrix is MPV P = G(A1 + A2 + A3)G, where
A1 :=
X
s
E(s)GE(s + tf)GV4(s + tJ),
A2 :=
X
s
V4(s + tJ)GE(s)GE(s + tf),
A3 :=
X
s
E(s + tf)GV4(s + tJ)GE(s).
Cauchy–Schwarz with P
s E(s)2 = I and P
s V4(s)2 = 1
2I yields ∥A1∥op, ∥A2∥op ≤
1
√
2 m2
and ∥A3∥op ≤
1
2m2 , hence ∥MPV P ∥op ≤
2
√
2+1
2m4
<
2
m4 and ∥∇(1)∥2
HS ≤
2
NV m8 .
For the
δV4(s + tJ) term, Ls := GE(s)GE(s + tf)G obeys
Nτ−1
X
s=0
∥Ls∥2
HS ≤1
m4 Tr
 
G†
 Nτ−1
X
s=0
Ps
!
G
!
≤NV
m6 ,


CONSERVED VECTOR CURRENTS, PION EM PLATEAUS, AND SUSCEPTIBILITY REVERSAL
7
Table
1. Certified
140-digit
exact
1D
SU(2)
quark-number
susceptibility
χq(m; 6, Nf)/6 across all four (Nf = 0, 1, 2) ordering regimes separated by c01 ∈
[1.183802, 1.183803], c02 ≈1.220276, and c12 ∈[1.348602, 1.348603] (exact integer
c(1/2) = 9 and c(1) = 99, outward-rounded to 6 decimals, Theorem 3.1).
m
c = cosh(6µ)
χq(Nf = 0)/6
χq(Nf = 1)/6
χq(Nf = 2)/6
1/20
[1.045300, 1.045301]
[1.097897, 1.097898]
[0.744794, 0.744795]
[0.638628, 0.638629]
2/25
[1.117174, 1.117175]
[0.766568, 0.766569]
[0.667521, 0.667522]
[0.596969, 0.596970]
1/10
[1.184831, 1.184832]
[0.603589, 0.603590]
[0.604658, 0.604659]
[0.560694, 0.560695]
3/25
[1.269248, 1.269249]
[0.475485, 0.475486]
[0.537347, 0.537348]
[0.519096, 0.519097]
7/50
[1.371480, 1.371481]
[0.374781, 0.374782]
[0.469272, 0.469273]
[0.473662, 0.473663]
4/25
[1.492794, 1.492795]
[0.295598, 0.295599]
[0.403480, 0.403481]
[0.425994, 0.425995]
1/5
[1.798847, 1.798848]
[0.184310, 0.184311]
[0.286873, 0.286874]
[0.330351, 0.330352]
3/10
[3.032127, 3.032128]
[0.057559, 0.057560]
[0.105889, 0.105890]
[0.142629, 0.142630]
1/2
[8.999999, 9.000001]
[0.006211, 0.006212]
[0.012307, 0.012308]
[0.018218, 0.018219]
1
[98.999999, 99.000001]
[0.000051, 0.000052]
[0.000102, 0.000103]
[0.000153, 0.000154]
Table 2. Certified 140-digit exact all-Nf order reversal across Nf ∈{0, 1, 2, 3} at
Nτ = 6: strictly decreasing chiral limit 2(Nf+1)
4Nf+1
versus strictly increasing reversed
hierarchy at m = 1/4 and heavy-quark coeﬀicient 2(Nf + 1) (Theorem 3.1).
Nf
Chiral
2(Nf +1)
4Nf +1
χq(1/10)/6
χq(1/4)/6
2(Nf + 1)
4Nf + 1
0
2 (2.000000)
[0.603589, 0.603590]
[0.102647, 0.102648]
2
1
1
4/5 (0.800000)
[0.604658, 0.604659]
[0.177498, 0.177499]
4
5
2
2/3 ([0.666666, 0.666667])
[0.560694, 0.560695]
[0.223891, 0.223892]
6
9
3
8/13 ([0.615384, 0.615385])
[0.534239, 0.534240]
[0.250484, 0.250485]
8
13
giving ∥∇(2)∥2
HS ≤
1
2NV m6 . Combining via 2∥∇(1)∥2
HS + 2∥∇(2)∥2
HS gives ∥∇bCPV4P ∥2
HS ≤
m2+4
NV m8 , proving (14).
Applying Poincaré and Herbst’s sub-Gaussian inequality [6] proves (15).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_pion_em_form_factor.py
in true 140-digit interval arithmetic (mp.mp.dps = 140, mp.iv.dps = 140) with zero black-box
special functions and zero quadrature: e±µ =
√
1 + m2 ± m and the algebraic crossings c01, c12
are enclosed via interval-verified Newton square roots, while Table 3 is evaluated via exact ratio-
nal arithmetic. Every bound is outward-rounded at scale 1012 (archived in certs_pion_em_form_
factor.json) and outward to 6 decimals in Tables 1–3. The standalone zero-import Lean 4.36.0 file
PionEmFormFactorCerts.lean checks all 22 scaled rows, all four flavor-ordering regimes of Table 1,
the complete four-flavor order reversal across Nf ∈{0, 1, 2, 3} in Table 2, exact rational Table 3
bounds, and 4D large-N scaling across 7 theorems under lean with -DwarningAsError=true, 0
sorry, and 0 axioms. Four independent pytest checks verify: (i) exact 4D SU(3) vector con-
servation, three-point EM plateau jump, CVdVd constancy, tadpole cancellation, and unitary time
reflection R; (ii) Table 1 via 2 × 105-sample direct Haar Monte Carlo on SU(2) across all four
ordering regimes plus exact crossing checks at c01, c12; (iii) both 4D gradient ceilings (14) on a
full 44 even torus and by central finite differences on 4D SU(3); and (iv) independent 100-digit
recomputation of all 22 JSON rows.


8
LLUÍS ERIKSSON
Table 3. Certified exact-rational dynamical 4D SU(N) lattice QCD (Nf = 2,
κQCD = N( 1
2 −24γ) −m+1
m2 ) Bakry–Émery variance ceilings and Herbst rates for
bCV4V4(t) and bCPV4P (tf, tJ) (Theorem 4.1, outward-rounded to 6 decimals).
N
γ
m
κQCD ≥
V Var( bCV4V4) ≤
cV V ≥
V Var( bCP V4P ) ≤
cP V P ≥
3
1/200
3
0.695555
0.012491
40.031052
0.000950
526.562307
3
1/100
3
0.335555
0.025891
19.312105
0.001969
254.028461
3
1/100
4
0.467500
0.005745
87.040000
0.000218
2297.856000
3
1/80
4
0.287500
0.009342
53.527272
0.000354
1413.120000
4
1/100
3
0.595555
0.010941
45.701052
0.000832
601.144615
4
1/100
4
0.727500
0.002769
180.596363
0.000105
4767.744000
6
1/100
3
1.115555
0.003894
128.406315
0.000297
1689.036923
8
1/100
3
1.635555
0.001992
251.014736
0.000152
3301.809230
m
χq/6
0.05
0.10
0.15
0.20
0
0.4
0.8
1.2
c01
c12
Nf = 0 (quench.)
Nf = 1
Nf = 2
(a) Triple crossover reversal (Nτ = 6)
Nf
χq(Nf)/χq(0)
0
1
2
3
0
1
2
3
4
Heavy (m→∞): Nf + 1
m = 1/4 (Nτ = 6)
Chiral: (Nf + 1)/(4Nf + 1)
(b) Complete all-Nf order reversal
Figure 1. Certified 1D SU(2) quark-number susceptibility order reversal (Tables 1–
2). (a) Exact curves χq(m; 6, Nf)/6 traversing all four ordering regimes across the
algebraic crossings c01 (m ≈0.0997) and c12 (m ≈0.1358). (b) Complete flavor-
hierarchy inversion of χq(Nf)/χq(0) from strictly decreasing
Nf+1
4Nf+1 (m →0+) to
strictly increasing Nf + 1 (m →∞).
6. Scope and Limitations
Our theorems are cluster-expansion-free and non-perturbative, with clear physical scope bound-
aries: (i) Theorem 2.1 holds at every coupling β ≥0 and bare mass m > 0 on finite even periodic
lattices for the zero-momentum conserved vector current (Q2 = 0), establishing exact ZV = 1
and F em
π (0) = 1; it does not evaluate nonzero-momentum charge radii ⟨r2
π⟩= −6F ′
π(0) in 4D
weak-coupling QCD. (ii) Theorem 3.1 is an exact 1D SU(2) staggered QCD result without spatial
plaquettes; the linear heavy-quark degeneracy 2(Nf + 1) reflects 1D SU(2) diquark/baryon states
rather than 4D SU(3) nucleons. (iii) Theorem 4.1 holds inside the strong-coupling heavy-quark
Bakry–Émery window κQCD > 0 (γ <
1
48), well away from the 4D weak-coupling continuum limit.
(iv) The standalone Lean 4.36.0 kernel verifies all 22 scaled benchmark intervals, all four ordering
regimes, and all-Nf order reversal, while the analytic operator, Beta-integral, and Bakry–Émery
proofs appear in Sections 2–4.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Phys. Lett. B 212
(1988), 83–87.


CONSERVED VECTOR CURRENTS, PION EM PLATEAUS, AND SUSCEPTIBILITY REVERSAL
9
3. Steven Gottlieb, W. Liu, D. Toussaint, R. L. Renken, and R. L. Sugar, Fermion-number susceptibility in lattice
gauge theory, Phys. Rev. D 38 (1988), 2888–2896.
4. Gregory W. Kilcup and Stephen R. Sharpe, A tool kit for staggered fermions, Nucl. Phys. B 283 (1987), 493–564.
5. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
6. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
7. G. Martinelli and C. T. Sachrajda, A lattice calculation of the pion’s form factor and structure function, Nucl.
Phys. B 306 (1988), 865–889.
8. L. Ravagli and J. J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Phys. Rev. D 76
(2007), 054506.
9. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-0PMRHGCAZC805BHS/
