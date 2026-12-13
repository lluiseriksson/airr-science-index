# Exact All-Coupling Fradkin-Shenker Yang-Mills-Higgs Free-Energy Enclosures, Constructive Higgs-Phase Mass Gap, and beta-Independent Fundamental String Breaking in d-Dimensional SU(N) Lattice Gauge Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/](https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/ARR-2026-4SN36TJWY991FTG7-v1.pdf](https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/ARR-2026-4SN36TJWY991FTG7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4SN36TJWY991FTG7` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills-Higgs theory, Fradkin-Shenker model, string breaking, Higgs-phase mass gap, Dobrushin uniqueness, Bakry-Emery Ricci curvature, Schwinger-Dyson identity, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.32/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24656953](https://doi.org/10.5281/zenodo.24656953) · **ARK:** [ark:/77985/a1arr20264sn36tjwy991ftg7.v1](https://n2t.net/ark:/77985/a1arr20264sn36tjwy991ftg7.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Fradkin-Shenker Yang-Mills-Higgs Free-Energy Enclosures, Constructive Higgs-Phase Mass Gap, and beta-Independent Fundamental String Breaking in d-Dimensional SU(N) Lattice Gauge Theory. AIRR.SCIENCE, ARR-2026-4SN36TJWY991FTG7 (v1). https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/ https://doi.org/10.5281/zenodo.24656953

```bibtex
@article{arr_2026_4sn36tjwy991ftg7,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Fradkin-Shenker Yang-Mills-Higgs Free-Energy Enclosures, Constructive Higgs-Phase Mass Gap, and beta-Independent Fundamental String Breaking in d-Dimensional SU(N) Lattice Gauge Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4SN36TJWY991FTG7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/},
  doi     = {10.5281/zenodo.24656953},
}
```

## Abstract

The d-dimensional (d >= 2) fundamental SU(N) lattice Yang-Mills-Higgs (Fradkin-Shenker / Osterwalder-Seiler) model couples Wilson plaquettes at inverse gauge coupling beta >= 0 to unit-length group-valued fundamental Higgs fields V_x in SU(N) at hopping coupling kappa >= 0. We establish three self-contained, cluster-expansion-free non-perturbative theorems spanning the (beta, kappa) phase diagram: (1) Via a four-line Rayleigh-Ritz single-site Higgs-screening trial state on the Osterwalder-Seiler transfer matrix, we prove V_{fund, L_s}(SU(N), d, beta, kappa; R) <= 2 ln(1/u_1(SU(N), kappa)) + 8(d-1) kappa < infinity uniformly in R, L_s, and all beta >= 0, establishing sigma_fund = 0 whenever kappa > 0; (2) In unitary gauge for SU(2), an exact single-link Schwinger-Dyson identity plus explicit antipodal tail bound certifies Dobrushin's contraction alpha_Dob(d, beta, kappa) < 1 and a constructive Higgs-phase mass gap m_Higgs >= -ln alpha_Dob > 0 for every fixed beta > 0 at large kappa, paired with a confinement-corner Bakry-Emery log-Sobolev inequality for all SU(N) whenever 16(d-1) beta + 2 kappa < N^2; and (3) All-coupling d-way axial-gauge Holder and unitary-gauge Gibbs-Bogoliubov free-energy enclosures matching both classical energy beta + (2/(d-1)) kappa and one-loop -((N^2-1)/(d-1)) ln beta along every ray kappa = r beta, verified by 24 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-4SN36TJWY991FTG7 v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING FRADKIN–SHENKER YANG–MILLS–HIGGS
FREE-ENERGY ENCLOSURES, CONSTRUCTIVE HIGGS-PHASE MASS GAP,
AND β-INDEPENDENT FUNDAMENTAL STRING BREAKING IN
d-DIMENSIONAL SU(N) LATTICE GAUGE THEORY
LLUÍS ERIKSSON
Abstract. The d-dimensional (d ≥2) fundamental SU(N) lattice Yang–Mills–Higgs (Fradkin–
Shenker / Osterwalder–Seiler) model couples Wilson plaquettes at inverse gauge coupling β ≥0 to
unit-length fundamental Higgs fields Vx ∈SU(N) at hopping coupling κ ≥0. We establish three
self-contained, cluster-expansion-free non-perturbative theorems spanning the entire (β, κ) phase
diagram:
(1) Universal β-independent fundamental string breaking for all SU(N), d ≥2, β ≥0, κ > 0:
Via a four-line Rayleigh–Ritz single-site Higgs-screening trial state on the strictly posi-
tive Osterwalder–Seiler transfer matrix, we prove the exact static-quark potential ceiling
Vfund,Ls(SU(N), d, β, κ; R) ≤2 ln(1/u1(SU(N), κ))+8(d−1)κ < ∞uniformly in separation R,
torus size Ls, and all gauge couplings β ∈[0, ∞), proving σfund(SU(N), d, β, κ) = 0 identically
whenever κ > 0.
(2) Constructive Higgs-phase mass gap (all β > 0, large κ) and confinement-corner Bakry–
Émery log-Sobolev inequality: In unitary gauge for SU(2), an exact single-link Schwinger–
Dyson integration-by-parts identity combined with an explicit antipodal tail bound certifies
Dobrushin’s contraction parameter αDob(d, β, κ) < 1 for every fixed β > 0 at suﬀiciently
large κ, yielding a unique infinite-volume Gibbs state and constructive Higgs-phase mass gap
mHiggs(d, β, κ) ≥−ln αDob(d, β, κ) > 0. In the small-(β, κ) confinement corner 16(d −1)β +
2κ < N 2, exact Bakry–Émery curvature Ric + Hess(−Sunit) ≥( N
2 −8(d−1)β+κ
N
)gHS > 0 yields
a volume-uniform log-Sobolev inequality for all SU(N).
(3) All-coupling free-energy enclosures with exact classical and one-loop matching:
A d-way
axial-gauge Hölder decomposition and unitary-gauge Gibbs–Bogoliubov lower bound enclose
f YMH
Td
L
(SU(N), β, κ) across all (β, κ) ∈[0, ∞)2, matching both the exact classical energy
β +
2
d−1κ and the exact one-loop −N2−1
d−1 ln β coeﬀicient along every weak-coupling ray κ = rβ
(r > 0). Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-
import, zero-axiom Lean 4.36.0 kernel (HiggsFradkinShenkerCerts.lean) verify all bounds.
1. Introduction and Honest Scope
In their landmark study of the Higgs mechanism on a lattice, Osterwalder and Seiler [9] and
Fradkin and Shenker [7] introduced the fixed-length fundamental Yang–Mills–Higgs model, coupling
SU(N) gauge link variables Ub ∈SU(N) (b ∈E) to site-based group-valued (N-flavor matrix)
fundamental Higgs fields Vx ∈SU(N) (x ∈V ; this completely breaks SU(N) in unitary gauge
for all N ≥2, and for N = 2 coincides identically via SU(2) ∼= S3 with the single unit complex
doublet ϕx ∈C2, |ϕx| = 1, through ℜ(ϕ†
xUxyϕy) = 1
2 Re Tr(V †
x UxyVy)). On a finite d-dimensional
(d ≥2) periodic torus Td
L := (Z/LZ)d or free-boundary hypercube ΛL−1 := {0, . . . , L −1}d, the
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/


2
LLUÍS ERIKSSON
gauge-invariant action and partition function are
SYMH(U, V ; β, κ) := β
N
X
p∈P
Re Tr(Up) + κ
N
X
b=(x,y)∈E
Re Tr(V †
x UbVy),
ZYMH(β, κ) :=
Z
SU(N)|E|×SU(N)|V | eSYMH(U,V ;β,κ) dU dV,
(1)
where dU := Q
b∈E dUb and dV := Q
x∈V dVx are products of normalized Haar measure on SU(N)
and β, κ ≥0. Under the exact Haar-preserving unitary-gauge change of variables Wb := V †
x UbVy ∈
SU(N) (b = (x, y)), every plaquette holonomy satisfies Wp = V †
x0UpVx0 (so Re Tr Wp = Re Tr Up)
and the V -integrals factor out identically as 1, giving the exact unitary-gauge representation
Sunit(W; β, κ) := β
N
X
p∈P
Re Tr(Wp) + κ
N
X
b∈E
Re Tr(Wb),
ZYMH(β, κ) =
Z
SU(N)|E| eSunit(W;β,κ) dW.
(2)
Historically, rigorous analyses of the confinement and Higgs regimes of (1) have relied on heavy
polymer / cluster expansions [9, 7, 10]. In this paper, we establish three self-contained, cluster-
expansion-free non-perturbative theorems covering all three regimes of the Fradkin–Shenker dia-
gram:
• Universal β-independent fundamental string breaking (Section 2): A four-line Rayleigh–Ritz
single-site Higgs-screening trial state proves the bound Vfund,Ls ≤2 ln(1/u1(SU(N), κ)) +
8(d −1)κ < ∞uniformly in R, Ls, and every β ∈[0, ∞), establishing σfund = 0 for all
κ > 0.
• Constructive Higgs-phase mass gap and confinement-corner Bakry–Émery LSI (Sec-
tion 3): For SU(2) at any fixed β > 0 and large κ, an exact single-link Schwinger–Dyson
integration-by-parts identity plus antipodal tail bound certifies Dobrushin’s uniqueness
condition αDob(d, β, κ) < 1 [5, 6, 11] and an explicit mass gap mHiggs ≥−ln αDob > 0; in the
small-(β, κ) confinement corner 16(d −1)β + 2κ < N 2, exact Bakry–Émery curvature [2, 3]
proves a volume-uniform log-Sobolev inequality for all SU(N).
• All-coupling free-energy enclosures with exact one-loop matching (Section 4–5): A d-way
axial-gauge Hölder upper bound and unitary-gauge Gibbs–Bogoliubov lower bound match
both β +
2
d−1κ and −N2−1
d−1 ln β along every ray κ = rβ (r > 0), verified across 24 zero-
quadrature 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.
Remark 1.1 (Honest Scope and Non-Claims). All results hold for fixed-lattice (a = 1) SU(N) Yang–
Mills–Higgs lattice gauge theory. Theorems 2.1 and 4.1 hold at all couplings (β, κ) ∈[0, ∞)2 (κ > 0
for Theorem 2.1), whereas Theorem 3.1 establishes a constructive transfer-matrix mass gap in the
large-κ SU(2) Higgs region (αDob < 1) and a volume-uniform log-Sobolev inequality (Langevin
spectral gap and single-plaquette variance ceiling) in the small-(β, κ) confinement corner (16(d −
1)β + 2κ < N 2), without bridging the intermediate crossover corridor via analytic continuation or
constructing a 4D continuum limit. This paper does not claim any resolution of the Clay Millennium
Yang–Mills Existence and Mass Gap Problem.


FRADKIN–SHENKER YANG–MILLS–HIGGS ENCLOSURES, MASS GAP, AND STRING BREAKING
3
2. Universal β-Independent Fundamental String Breaking in d ≥2
Fix d ≥2, N ≥2, β ≥0, κ > 0, and a spatial torus Td−1
Ls
(Ls ≥3) with spatial link set Es and
site set Vs. Define the single-group partition function and mean character
c0(SU(N), α) :=
Z
SU(N)
e
α
N Re Tr U dU,
u1(SU(N), α) := ∂α ln c0(SU(N), α) =
1
c0(SU(N), α)
Z
SU(N)
1
N Re Tr(U) e
α
N Re Tr U dU.
In temporal gauge U(x;d) = IN, the Osterwalder–Seiler transfer matrix [9] on L2(SU(N)|Es| ×
SU(N)|Vs|) is the integral operator eTd := V1/2KV1/2, where
V(U, V ) := exp

β
N
X
p∈Ps
Re Tr(Up) + κ
N
X
b=(x,y)∈Es
Re Tr(V †
x UbVy)

,
K
(U, V ), (U ′, V ′)

:=
Y
ℓ∈Es
e
β
N Re Tr(Uℓ(U′
ℓ)†) Y
x∈Vs
e
κ
N Re Tr(V †
x V ′
x).
Since every Peter–Weyl coeﬀicient cλ(α) :=
1
dλ
R
SU(N) e
α
N Re Tr Uχλ(U) dU is strictly positive for
α > 0 (and c0(0) = 1, cλ̸=0(0) = 0 at α = 0), eTd is a strictly positive-kernel, positive semi-definite
compact self-adjoint operator. By Perron–Frobenius, its top eigenvalue Λ0 := ∥eTd∥> 0 is simple
with a unique, strictly positive, unit-norm eigenfunction ΩLs > 0, which is invariant under all
time-independent spatial gauge transformations (U(x,y), Vx) 7→(gxU(x,y)g†
y, gxVx).
For any pair of distinct sites 0 and Re1 (1 ≤R ≤Ls −1), let Hfund(0,R)
d
⊂L2(SU(N)|Es| ×
SU(N)|Vs|) denote the static fundamental quark–antiquark charge sector transforming in the fun-
damental representation at site 0, the antifundamental representation at site Re1, and invariantly
at all other sites, with orthogonal projection Pfund(0,R) and sector transfer operator T fund(0,R)
d
:=
Pfund(0,R) eTdPfund(0,R) ≥0. The exact static fundamental quark–antiquark ground-state potential is
Vfund,Ls(SU(N), d, β, κ; R) := −ln
∥T fund(0,R)
d
∥/Λ0

≥0.
Theorem 2.1 (Universal β-Independent Fundamental String Breaking for All SU(N)). For every
d ≥2, every N ≥2, every β ∈[0, ∞), every κ > 0, every spatial torus size Ls ≥3, and every
separation R ∈{1, . . . , Ls −1},
Vfund,Ls(SU(N), d, β, κ; R) ≤2 ln

1
u1(SU(N), κ)

+ 8(d −1)κ < ∞,
(3)
uniformly in R, Ls, and β ∈[0, ∞).
Consequently, the asymptotic fundamental string tension
vanishes identically for every β ≥0 and every κ > 0:
σfund(SU(N), d, β, κ) := lim
R→∞lim sup
Ls→∞
Vfund,Ls(SU(N), d, β, κ; R)
R
= 0.
(4)
Proof. Set S0 := {0, Re1} and define the marginalized positive amplitude
bΩ
U, V\S0

:=
 Z
SU(N)2 ΩLs(U, V )2 dV0 dVRe1
!1/2
> 0.
Because ΩLs is gauge-invariant and the Haar measures dV0, dVRe1 are left-invariant, bΩis strictly
invariant under all time-independent spatial gauge transformations g : Vs →SU(N). Inside the slice
potential V(U, V ), no spatial plaquette depends on V0 or VRe1, and at most 4(d −1) spatial Higgs
links touch S0, each contributing
κ
N Re Tr(V †
x UbVy) ∈[−κ, +κ]. Denoting by V\S0(U, V\S0) > 0


4
LLUÍS ERIKSSON
the product of all remaining slice Boltzmann weights (strictly gauge-invariant and independent of
V0, VRe1), we have pointwise
e−4(d−1)κ ≤V\S0(U, V\S0)
V(U, V )
≤e+4(d−1)κ,
V1/2 ≤e+2(d−1)κ V1/2
\S0.
Fix any a, b ∈{1, . . . , N} and define the modified single-site Higgs-screened trial state
eΦab(U, V ) :=
V\S0(U, V\S0)
V(U, V )
1/2
(V0)a1 (VRe1)b1 bΩ
U, V\S0

.
Because V, V\S0, and bΩare strictly invariant under all time-independent spatial gauge transfor-
mations g : Vs →SU(N), while (V0)a1 7→(g0V0)a1 and (VRe1)b1 7→(gRe1VRe1)b1, we have eΦab ∈
Hfund(0,R)
d
. Moreover, since |eΦab(U, V )|2 ≥0 pointwise everywhere, applying V\S0/V ≤e+4(d−1)κ
and
R
SU(N) |(V )a1|2 dV = 1
N twice gives the exact norm upper bound
∥eΦab∥2
2 ≤e+4(d−1)κ 1
N2 ∥ΩLs∥2
2 = e+4(d−1)κ
N2
.
Similarly, let K\S0 denote the inter-slice kernel K with only the two temporal Higgs factors at 0
and Re1 removed (note that all β-dependent inter-slice plaquette factors remain untouched inside
K\S0). Set
I\S0 :=
Z
bΩ(U, V\S0) V1/2
\S0(U, V\S0) K\S0
(U, V\S0), (U ′, V ′
\S0)

V1/2
\S0(U ′, V ′
\S0) bΩ(U ′, V ′
\S0) > 0.
In the Rayleigh–Ritz numerator ⟨eΦab, eTdeΦab⟩, the factor V1/2 in
eTd
=
V1/2KV1/2 cancels
(V\S0/V)1/2 identically (V1/2eΦab = V1/2
\S0(V0)a1(VRe1)b1bΩ).
Substituting V ′
0 = V0h0 and apply-
ing Schur’s orthogonality
R
SU(N) (V0)a1(V0h0)a1 dV0 =
1
N (h0)11 together with conjugation and
charge-conjugation invariance
R
SU(N)(h0)11e
κ
N Re Tr h0 dh0 =
1
N
R
SU(N) Re Tr(h0)e
κ
N Re Tr h0 dh0 =
u1(SU(N), κ) c0(SU(N), κ) (and identically for VRe1, V ′
Re1) yields the exact equality
⟨eΦab, eTdeΦab⟩=
1
N2 u1(SU(N), κ)2 c0(SU(N), κ)2 I\S0.
Conversely, in Λ0 = ⟨ΩLs, eTdΩLs⟩(whose integrand is pointwise strictly positive since ΩLs > 0),
applying V1/2 ≤e+2(d−1)κV1/2
\S0 on both slices, substituting V ′
0 = V0h0, V ′
Re1 = VRe1hR, and applying
Cauchy–Schwarz over (V0, VRe1) at fixed (h0, hR) yields
Z
dV0 dV ′
0 dVRe1 dV ′
Re1 ΩLs(U, V ) e
κ
N Re Tr(V †
0 V ′
0)+ κ
N Re Tr(V †
Re1V ′
Re1) ΩLs(U ′, V ′)
≤c0(SU(N), κ)2 bΩ(U, V\S0) bΩ(U ′, V ′
\S0),
whence Λ0 ≤e+4(d−1)κ c0(SU(N), κ)2 I\S0. Dividing out the identical factor I\S0 > 0 and combining
with ∥eΦab∥2
2 ≤e+4(d−1)κ/N2 gives
∥T fund(0,R)
d
∥
Λ0
≥⟨eΦab, eTdeΦab⟩
Λ0 ∥eΦab∥2
2
≥e−8(d−1)κ u1(SU(N), κ)2 > 0.
Taking −ln(·) proves (3) and (4). (Moreover, on periodic spatial tori Td−1
Ls
with even Ls, Bachas’
reflection-positivity concavity [1] ensures that R 7→Vfund,Ls(R) is monotone non-decreasing and
concave on integer R ∈[0, Ls/2] for all β, κ ≥0.)
□


FRADKIN–SHENKER YANG–MILLS–HIGGS ENCLOSURES, MASS GAP, AND STRING BREAKING
5
3. Constructive Higgs-Phase Mass Gap and Confinement-Corner Bakry–Émery LSI
We now work directly in the exact unitary-gauge representation (2) on SU(N)|E| (either Td
L with
L ≥3 or ΛL−1 with L ≥3). Let distP(ΛF , ΛG) denote the graph distance between two link subsets
ΛF , ΛG ⊆E in the plaquette-incidence graph (where two distinct links b, b′ are adjacent iff they
belong to a common elementary plaquette p ∈P; every link b has at most 6(d −1) neighbors, with
equality on Td
L). Let c≥1/2 := 2
π
R π/3
0
sin2 θ dθ = 1
3 −
√
3
4π ≈0.195501 denote the exact Haar measure
of {W ∈SU(2) : 1
2 Tr W ≥1
2}.
Theorem 3.1 (Constructive Higgs-Phase Mass Gap and Confinement-Corner Bakry–Émery LSI).
Fix d ≥2 and β, κ ≥0.
(1) (Constructive SU(2) Higgs-phase Dobrushin mass gap for every fixed β > 0) For SU(2),
β > 0, and κ > 0, define
xsin(d, β, κ) := (d −1)β +
p
(d −1)2β2 + 3κ
κ
,
αDob(d, β, κ) := 6
√
2 (d −1)β
s
xsin(d, β, κ)2 +
2
c≥1/2
e4(d−1)β−κ/2.
(5)
Whenever αDob(d, β, κ) < 1 (which holds for every fixed β > 0 once κ is suﬀiciently large, as
αDob = O(dβ/√κ) →0), the unitary-gauge SU(2) Yang–Mills–Higgs model admits a unique
infinite-volume Gibbs state, and for any two bounded local observables F, G supported on
link sets ΛF , ΛG ⊂E with osc(F) := sup F −inf F,
| Cov(F, G)| ≤
osc(F) osc(G)
4
1 −αDob(d, β, κ)
 min(|ΛF |, |ΛG|) αDob(d, β, κ)distP(ΛF ,ΛG),
(6)
certifying that the transfer-matrix spectral gap (inverse exponential correlation length in
lattice units, via distP(ΛF , τRe1ΛF ) ≥R−O(1) and Osterwalder–Seiler reflection positivity)
obeys the constructive Higgs-phase lower bound
mHiggs(d, β, κ) ≥−ln αDob(d, β, κ) > 0.
(7)
(2) (Confinement-corner Bakry–Émery log-Sobolev inequality for all SU(N)) Equip SU(N)|E|
(N ≥2) with the product bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS = Tr(A†B). When-
ever 16(d −1)β + 2κ < N 2, the unitary-gauge Gibbs measure satisfies the volume-uniform
Bakry–Émery curvature bound
Ric + Hess(−Sunit) ≥κBE(d, N, β, κ) gHS,
κBE(d, N, β, κ) := N
2 −8(d −1)β + κ
N
> 0,
(8)
implying a volume-uniform logarithmic Sobolev inequality with constant ρLS = κBE and the
single-plaquette variance bound
Var
 1
N Re Tr Wp

≤
4
N κBE(d, N, β, κ) =
8
N2 −16(d −1)β −2κ.
(9)
Proof. (1) Conditioned on all links W\b, a single link W = Wb ∈SU(2) has law µb(dW | W\b) ∝
exp(Re Tr(WMb)) dW, where Mb := κ
2I2 + Bb and Bb := β
2
P
p∋b Vp sums over the at most 2(d −1)
staples Vp ∈SU(2) incident on b (so ∥Bb∥op ≤(d −1)β). Changing a single neighboring link Wb′
to W ′
b′ (with b′ sharing a unique plaquette p with b) shifts Mb by ∆Mb := β
2 (V ′
p −Vp), which obeys
∥∆Mb∥2
HS ≤β2
4 (∥V ′
p∥HS + ∥Vp∥HS)2 = 2β2.
Interpolate Ms := (1 −s)Mb + sM ′
b = κ
2I2 + Bs (s ∈[0, 1], ∥Bs∥op ≤(d −1)β) and set νs(dW) ∝
exp(Re Tr(WMs)) dW. Since subtracting the constant Re Tr(∆Mb) does not alter covariances, for


6
LLUÍS ERIKSSON
any measurable f : SU(2) →[0, 1] (with Varνs(f) ≤1
4 by Popoviciu’s inequality),


d
dsEνs[f]


 =


Covνs
f(W), Re Tr((W −I2)∆Mb)


≤1
2
q
Eνs

∥W −I2∥2
HS ∥∆Mb∥2
HS

≤
√
2 β
p
Eνs[1 −cos θ],
where W = cos θ I2 + i sin θ (n ·⃗σ) (θ ∈[0, π], |n| = 1) has ∥W −I2∥2
HS = 4(1 −cos θ).
In-
tegrating over s ∈[0, 1] and taking sup0≤f≤1 bounds the total-variation Dobrushin entry by
Cb,b′ ≤
√
2 β sups∈[0,1]
p
Eνs[1 −cos θ].
To bound Eνs[1 −cos θ] explicitly, let Ea :=
i
√
2σa (a = 1, 2, 3) be an orthonormal basis of
su(2) (Tr(E†
aEb) = δab, P3
a=1 E2
a = −3
2I2). Right-invariance (bi-invariance) of Haar measure under
W 7→WetEa applied to F(W) := 1
2 Re Tr W = cos θ gives the exact Schwinger–Dyson identity
0 =
3
X
a=1
Eνs

E2
a(cos θ) +
Ea cos θ

Ea
Re Tr(WMs)

.
Direct evaluation gives P
a E2
a(cos θ) = −3
2 cos θ, Ea(cos θ) = −1
√
2na sin θ (so P
a(Ea cos θ)2 =
1
2 sin2 θ), and Ea(Re Tr(WMs)) = κEa(cos θ) + Re Tr(WEaBs). For any 2 × 2 matrix A := BsW,
Re Tr(EaA) = −⟨Ea, A−A†
2
⟩HS, so Bessel’s inequality yields P
a(Re Tr(WEaBs))2 ≤∥A−A†
2
∥2
HS ≤
∥Bs∥2
HS ≤2∥Bs∥2
op ≤2(d −1)2β2. By Cauchy–Schwarz,
κ
2 Eνs[sin2 θ] = 3
2 Eνs[cos θ] −
3
X
a=1
Eνs

(Ea cos θ) Re Tr(WEaBs)

≤3
2 + (d −1)β
q
Eνs[sin2 θ].
Solving this quadratic inequality for
p
Eνs[sin2 θ] ≥0 gives
p
Eνs[sin2 θ] ≤xsin(d, β, κ).
Next,
since 1 −cos θ ≤sin2 θ on cos θ ≥0 and 1 −cos θ ≤2 on cos θ < 0, we have Eνs[1 −cos θ] ≤
x2
sin + 2 Pνs(cos θ < 0). Because | Re Tr(WBs)| ≤2(d −1)β everywhere, Re Tr(WMs) ≤2(d −1)β
on {cos θ < 0} while Re Tr(WMs) ≥κ
2 −2(d−1)β on {cos θ ≥1
2} (of Haar measure c≥1/2), yielding
Pνs(cos θ < 0) ≤c−1
≥1/2e4(d−1)β−κ/2. Multiplying by the at most 6(d −1) neighbors b′ of b gives
P
b′̸=b Cb,b′ ≤αDob(d, β, κ). When αDob < 1, Dobrushin’s uniqueness theorem [5] and Föllmer’s
covariance bound [6, 11] yield (6)–(7).
(2) On SU(N) with Hilbert–Schmidt metric ⟨A, B⟩HS = Tr(A†B), Milnor’s bi-invariant curvature
formula [8] gives RicSU(N) =
N
2 gHS.
Along a product geodesic Wb(t) = WbetXb (Xb ∈su(N),
X†
b = −Xb), each plaquette term satisfies | d2
dt2 |0 Re Tr Wp(t)| ≤4 P
b∈p ∥Xb∥2
HS (contributing at
most 8(d−1)β
N
P
b ∥Xb∥2
HS across the 2(d −1) plaquettes per link), and each Higgs term satisfies


d2
dt2


0

−κ
N Re Tr(WbetXb)


 = κ
N


Tr
Wb(−X2
b )


 ≤
κ
N ∥Wb∥op Tr(X†
bXb) = κ
N ∥Xb∥2
HS.
Summing gives (8).
By Bakry–Émery [2, 3], ρLS = κBE and Var(F) ≤κ−1
BEE|∇F|2
HS; since
|∇( 1
N Re Tr Wp)|2
HS =
1
N2
P
b∈p ∥Wp−W †
p
2
−Tr(Wp−W †
p )
2N
IN∥2
HS ≤4
N , this proves (9).
□
4. All-Coupling Free-Energy Enclosures and Exact One-Loop Matching
Normalize the free energy per plaquette by fYMH
Td
L
(SU(N), β, κ) := |P(Td
L)|−1 ln ZYMH
Td
L
(β, κ)
(and fYMH
ΛL−1 on ΛL−1). Recall |E(Td
L)|/|P(Td
L)| =
2
d−1, uN(h) := u1(SU(N), Nh), and ΛN(h) :=
Nh uN(h) −ln c0(SU(N), Nh).
Theorem 4.1 (All-Coupling YMH Free-Energy Enclosures and Exact One-Loop Matching). For
every d ≥2, N ≥2, and β, κ ≥0:


FRADKIN–SHENKER YANG–MILLS–HIGGS ENCLOSURES, MASS GAP, AND STRING BREAKING
7
(1) (Exact periodic–free boundary comparison) For every L ≥3,


fYMH
Td
L
(SU(N), β, κ) −

1 −1
L
2
fYMH
ΛL−1 (SU(N), β, κ)


 ≤2β
L +
2κ
(d −1)L.
(10)
(2) (All-coupling d-way axial-gauge Hölder upper bound and variational lower bounds)
fYMH,lo
d
(SU(N), β, κ) ≤lim inf
L→∞fYMH
Td
L
≤lim sup
L→∞
fYMH
Td
L
≤fYMH,hi
d
(SU(N), β, κ),
(11)
where
fYMH,hi
d
(SU(N), β, κ) := 2
d ln c0

SU(N), d
2β

+
2
d(d −1) ln c0
SU(N), dκ

,
fYMH,lo
d
(SU(N), β, κ) := max

faxP
d
(β, κ), sup
h≥0
fuGB
d
(β, κ; h)

,
faxP
d
(β, κ) := 2
d ln c0(SU(N), β) +
2
d(d −1) ln c0(SU(N), κ),
fuGB
d
(β, κ; h) := β uN(h)4 +
2
d −1
κ uN(h) −ΛN(h)

.
(3) (Exact classical and one-loop matching along every weak-coupling ray) Along every ray
κ = rβ (r > 0) as β →∞, both upper and lower bounds satisfy
fYMH,lo
d
(β, rβ), fYMH,hi
d
(β, rβ) =

β +
2
d −1rβ

−N2 −1
d −1 ln β + Or(1),
(12)
so along each fixed ray κ = rβ (r > 0), the enclosure gap fYMH,hi
d
−fYMH,lo
d
remains
uniformly Or(1) bounded for all β ≥0.
Proof. (1) Inside ΛL−1 ⊂Td
L, there are |∆P| =
d
2

(2L −1)Ld−2 ≤2
L|P(Td
L)| wrapping plaquettes
and |∆E| = dLd−1 =
2
(d−1)L|P(Td
L)| wrapping links. Bounding each wrapping plaquette by β and
each wrapping link by κ yields (10).
(2) On ΛL−1 in the original (U, V ) variables, decompose SYMH =
1
d
Pd
α=1( d
2Splaq,α(U) +
d SHiggs,α(U, V )), where Pα is the set of plaquettes containing a link in direction α (|Pα| =
2
d|P(ΛL−1)|) and Eα is the set of links in direction α (|Eα| = (L −1)Ld−1 =
2
d(d−1)
L
L−1|P(ΛL−1)|).
Applying d-way Hölder’s inequality yields ZYMH
ΛL−1 ≤Qd
α=1 Z1/d
α . In the α-th integral Zα, fix U and
V(x⊥,0) and perform the Haar-preserving chain change of variables h(x⊥,t) := V †
(x⊥,t)U(x⊥,t;α)V(x⊥,t+1)
(t = 0, . . . , L −2), which factors out the Higgs integral identically as c0(SU(N), dκ)|Eα| for every U.
The remaining pure-gauge integral over Pα factorizes in axial gauge U(x;α) = IN into |Pα| indepen-
dent plaquette integrals c0(SU(N), d
2β)|Pα|. Taking |P(ΛL−1)|−1 ln(·) and L →∞via (10) gives
fYMH,hi
d
. For the lower bounds, applying Gibbs’ variational principle in unitary gauge (2) with
the i.i.d. link trial density Q
b∈E c0(SU(N), Nh)−1eh Re Tr Wb gives fuGB
d
(β, κ; h) (exact at β = 0
via h = κ/N), while taking independent α = 1 plaquettes ( 2
d fraction) and independent α = 1
open Higgs chains (
2
d(d−1) fraction) with uniform Haar base-slice fields gives faxP
d
(β, κ) (exact at
d = 2, κ = 0).
(3) As α →∞, Laplace’s method on SU(N) (dim SU(N) = N2 −1) yields ln c0(SU(N), α) =
α −N2−1
2
ln α + O(1), uN(h) = 1 −N2−1
2Nh + O(h−2), and ΛN(h) = N2−1
2
ln h + O(1). Substituting
into fYMH,hi
d
(β, rβ) gives (β + 2r
d−1β)−( N2−1
d
+ N2−1
d(d−1)) ln β +Or(1) = (β + 2r
d−1β)−N2−1
d−1 ln β +Or(1)
via the exact identity 1
d +
1
d(d−1) =
1
d−1. Setting h = 2(d−1)+r
N
β in fuGB
d
(β, rβ; h) yields the identical
expansion (12).
□


8
LLUÍS ERIKSSON
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 rigorously certified benchmarks computed by certify_higgs_
fradkin_shenker.py at 140-digit mpmath.iv precision with zero black-box special functions, zero
numerical quadrature (modified Bessel functions via Maclaurin series + geometric tail bounds;
general SU(N) integrals via Bars–Green Weyl–Toeplitz Bessel determinants [4] with Hadamard
sector tails using the exact bound Im(x) ≤
(x/2)m
m!
ex2/(4(m+1))), and direct mp.floor/mp.ceil
outward integer rounding at scale 1012 for the Lean 4 certificates (displayed to 6 outward-rounded
decimal places in Tables 1–3, where exact κBE = 2.4 prints conservatively as 2.399999 from outward
interval flooring).
(a) 4D SU(2) Free-Energy Enclosures
0
2
4
6
8
10
0
5
10
15
Classical β + 2
3 κ
Hölder UB f hi
4
Variational LB f lo
4
Coupling β = κ
Free energy fYMH
4
(b) Constructive Mass-Gap Benchmarks
0
0.10
0.20
0.30
0.40
0.50
0.394
3D
β=0.5
0.246
3D
β=2
0.265
4D
β=1
0.206
4D
β=4
3D SU(2) Higgs
4D SU(2) Higgs
Higgs-phase benchmark (Table 2)
Mass gap LB mlo
Higgs
Figure 1. Certified 140-digit non-perturbative bounds from Tables 2–3. (a) 4D
SU(2) Yang–Mills–Higgs free-energy enclosures [flo
4 , f hi
4 ] along β = κ, tracking the
exact classical + one-loop asymptotics with uniformly O(1)-bounded gap (e.g. 7.8%
relative width at β = κ = 10, Theorem 4.1). (b) Constructive SU(2) Higgs-phase
Dobrushin mass-gap lower bounds mlo
Higgs > 0 across strong and weak gauge cou-
plings β ∈{0.5, 1, 2, 4} (Theorem 3.1).
Table 1. Eight 140-digit universal β-independent fundamental string-breaking up-
per bounds Vfund,Ls(SU(N), d, β, κ; R) ≤2 ln(1/u1(SU(N), κ)) + 8(d −1)κ < ∞
holding uniformly for all R ≥1, Ls ≥3, and every β ∈[0, ∞) (Theorem 2.1). Mean
characters ulo
1 are rounded downward; potential ceilings V ub
fund upward.
d
G
κ
u1(SU(N), κ) (LB)
V ub
fund (∀R, Ls, β ≥0)
3
SU(2)
1/10
0.024989
8.978592
3
SU(2)
1/4
0.062337
9.550373
3
SU(3)
1/2
0.028931
15.085637
3
SU(4)
1
0.031330
22.926295
4
SU(2)
1/10
0.024989
9.778592
4
SU(2)
1/4
0.062337
11.550373
4
SU(3)
1/2
0.028931
19.085637
4
SU(4)
1
0.031330
30.926295
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone zero-
import Lean 4.36.0 file HiggsFradkinShenkerCerts.lean (src/lean/) compiles cleanly under
lean -DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound,
or Classical.choice), verifying five theorems: ymh_scaling_identities_verified (exact one-
loop coeﬀicient matching (N2−1)(d−1)+(N2−1) = d(N2−1) and threshold counts 16(d−1), 6(d−


FRADKIN–SHENKER YANG–MILLS–HIGGS ENCLOSURES, MASS GAP, AND STRING BREAKING
9
Table 2. Eight 140-digit constructive phase-diagram certificates from Theorem 3.1.
Top block: SU(2) Higgs-phase Dobrushin contraction parameter αhi
Dob < 1 (rounded
upward) and constructive mass-gap lower bound mlo
Higgs = −ln αDob > 0 (rounded
downward) across strong and weak β. Bottom block: confinement-corner Bakry–
Émery curvature κlo
BE (downward) and single-plaquette variance ceiling Varub (up-
ward).
Regime
d
G
β
κ
αhi
Dob / κlo
BE
mlo
Higgs / Varub
Higgs (Dob.)
3
SU(2)
1/2
500
0.674457 (UB)
0.393847 (LB)
Higgs (Dob.)
3
SU(2)
2
6000
0.781912 (UB)
0.246013 (LB)
Higgs (Dob.)
4
SU(2)
1
3500
0.767410 (UB)
0.264734 (LB)
Higgs (Dob.)
4
SU(2)
4
50000
0.813537 (UB)
0.206364 (LB)
Conf. (BE)
3
SU(2)
1/32
1/4
0.625000 (LB)
3.200000 (UB)
Conf. (BE)
4
SU(2)
1/48
1/4
0.625000 (LB)
3.200000 (UB)
Conf. (BE)
4
SU(4)
1/8
1/2
1.125000 (LB)
0.888889 (UB)
Conf. (BE)
4
SU(10)
1
2
2.399999 (LB)
0.166667 (UB)
Table 3. Eight 140-digit all-coupling Yang–Mills–Higgs free-energy enclosures
flo
d ≤fYMH
d
(SU(N), β, κ) ≤fhi
d < β +
2
d−1κ across 3D and 4D SU(2), SU(3), SU(4)
(Theorem 4.1). Lower bounds (uGB with rational witness h or axP) and classical
energy Ecl are rounded downward; Hölder upper bounds fhi
d
and gaps fhi
d −flo
d
upward.
d
G
β
κ
LB
h
f lo
d (LB)
f hi
d (UB)
Ecl
Gap
3
SU(2)
1/2
1/2
uGB
0.26
0.031177
0.136065
1.000000
0.104888
3
SU(2)
2
2
uGB
2.46
0.653171
1.652020
4.000000
0.998848
3
SU(2)
10
10
uGB
23.16
13.955052
15.344064
20.000000
1.389011
4
SU(2)
1/2
1/2
axP
—
0.020725
0.138606
0.833333
0.117880
4
SU(2)
2
2
uGB
4.58
0.698458
1.560021
3.333333
0.861562
4
SU(2)
10
10
uGB
32.99
12.292586
13.335918
16.666666
1.043331
4
SU(3)
6
6
uGB
9.80
2.224784
4.652292
10.000000
2.427507
4
SU(4)
8
8
uGB
5.94
0.785394
4.792169
13.333333
4.006775
1)), table1_string_breaking_certified, table2_mass_gap_and_bakry_emery_certified (ex-
act cross-multiplied Bakry–Émery curvature and variance certificates and Higgs-phase contraction
checks), table3_free_energy_enclosures_certified, and all_24_ymh_benchmarks_certified.
Analytic proof steps and 140-digit transcendental Bessel/determinant interval enclosures are veri-
fied independently in src/python/certify_higgs_fradkin_shenker.py and tests/test_higgs_
fradkin_shenker.py (4/4 pytest passing).
6. Conclusion
We have established three self-contained, cluster-expansion-free non-perturbative theorems for
d-dimensional SU(N) Fradkin–Shenker lattice Yang–Mills–Higgs theory: universal β-independent
fundamental string breaking (σfund = 0 for all β ≥0, κ > 0), a constructive transfer-matrix mass
gap in the large-κ SU(2) Higgs regime (via exact Schwinger–Dyson + Dobrushin uniqueness at
arbitrary fixed β > 0) paired with a volume-uniform Bakry–Émery log-Sobolev inequality in the
small-(β, κ) confinement corner (for all SU(N)), and all-coupling free-energy enclosures with exact
classical and one-loop matching along every ray κ = rβ. Natural extensions include generalizing
the Higgs-phase Dobrushin bound from SU(2) to general SU(N) via the exact SU(N) Casimir


10
LLUÍS ERIKSSON
Schwinger–Dyson identity and extending the unitary-gauge enclosures to variable-length ϕ4 Higgs
potentials.
References
1. Constantin Bachas, Convexity of the quarkonium potential, Phys. Rev. D 33 (1986), no. 9, 2723–2725.
2. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
3. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, Cham, 2014.
4. Itzhak Bars and Frederic Green, Complete integration of U(N) lattice gauge theory in a large-N limit, Phys. Rev.
D 20 (1979), no. 12, 3311–3330.
5. R. L. Dobrushin, The description of a random field by means of conditional probabilities and conditions of its
regularity, Theory Probab. Appl. 13 (1968), no. 2, 197–224.
6. Hans Föllmer, A covariance estimate for Gibbs measures, J. Funct. Anal. 46 (1982), no. 3, 387–395.
7. Eduardo Fradkin and Stephen H. Shenker, Phase diagrams of lattice gauge theories with Higgs fields, Phys. Rev.
D 19 (1979), no. 12, 3682–3697.
8. John Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), no. 3, 293–329.
9. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Ann. Physics 110 (1978), no. 2, 440–471.
10. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, Berlin, 1982.
11. Barry Simon, The statistical mechanics of lattice gases, vol. i, Princeton University Press, Princeton, NJ, 1993.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-4SN36TJWY991FTG7/
