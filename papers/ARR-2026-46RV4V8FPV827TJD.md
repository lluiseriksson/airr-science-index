# Exact Non-Perturbative Bounds for Flavor-Singlet vs. Non-Singlet Meson Correlators, Disconnected Hairpin Sum Rules, and Large-N OZI Suppression in SU(N) Lattice QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/](https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/ARR-2026-46RV4V8FPV827TJD-v1.pdf](https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/ARR-2026-46RV4V8FPV827TJD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-46RV4V8FPV827TJD` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** flavor-singlet mesons, disconnected hairpin diagrams, OZI suppression, Witten-Veneziano scaling, staggered fermions, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.05/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24671529](https://doi.org/10.5281/zenodo.24671529) · **ARK:** [ark:/77985/a1arr202646rv4v8fpv827tjd.v1](https://n2t.net/ark:/77985/a1arr202646rv4v8fpv827tjd.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Flavor-Singlet vs. Non-Singlet Meson Correlators, Disconnected Hairpin Sum Rules, and Large-N OZI Suppression in SU(N) Lattice QCD. AIRR.SCIENCE, ARR-2026-46RV4V8FPV827TJD (v1). https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/ https://doi.org/10.5281/zenodo.24671529

```bibtex
@article{arr_2026_46rv4v8fpv827tjd,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Flavor-Singlet vs. Non-Singlet Meson Correlators, Disconnected Hairpin Sum Rules, and Large-N OZI Suppression in SU(N) Lattice QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-46RV4V8FPV827TJD (v1)},
  url     = {https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/},
  doi     = {10.5281/zenodo.24671529},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems comparing flavor-singlet and flavor-non-singlet meson two-point correlators, disconnected hairpin diagrams, and large-N OZI suppression in SU(N) lattice QCD (N >= 2) with N_f degenerate staggered quark flavors of mass m > 0: (1) all-coupling pointwise reality and caps on time-slice traces s(t; U) and q(t; U), universal lower bound C_pi(0) >= N m^2/(m^2+d^2)^2, exact McKean-Singer zero-sum rule sum_t D_ps(t) = 0 forcing sign alternation whenever D_ps(0) > 0, and positive scalar sum rule sum_t D_sc(t) = V N^2 Var(Sigma); (2) exact 1D SU(2) rational hairpin correlators and susceptibility ratio R_{disc/pi} peaking at intermediate quark mass; and (3) full dynamical 4D QCD Bakry-Emery hairpin ceiling N/(2 m^4 kappa_QCD), O(N_f/N) OZI fractional ratio bound N_f|D|/C_pi(0) <= N_f(m^2+16)^2/(2 m^6 kappa_QCD) (strictly below 1 already at N=3, m=4, certifying C_{eta'_loc}(0) > 0), and Herbst concentration at rate c_H = m^4 kappa_QCD/N. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR FLAVOR-SINGLET VS.
NON-SINGLET MESON CORRELATORS, DISCONNECTED HAIRPIN SUM
RULES, AND LARGE-N OZI SUPPRESSION IN SU(N) LATTICE QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems compar-
ing flavor-singlet and flavor-non-singlet meson two-point correlators, disconnected hairpin dia-
grams, and large-N Okubo–Zweig–Iizuka (OZI) suppression in SU(N) lattice QCD (N ≥2) with
Nf degenerate staggered quark flavors of mass m > 0 on even periodic tori Λ = TNτ × Td−1
Ns .
First (Theorem 2.1), at every gauge coupling β ≥0 and bare mass m > 0, chiral decomposi-
tion D−1
0
= Sf + Af proves that the time-slice scalar and local-pseudoscalar traces s(t; U) =
V −1
s
Tr(ΠtSf) ∈(0, N/m] and q(t; U) = V −1
s
Tr(ΠtϵSf) ∈[−N/m, N/m] are real pointwise, the
connected pion correlator obeys the universal lower bound Cπ(0) ≥
Nm2
(m2+d2)2 , the local pseu-
doscalar hairpin Dps(t) = Vs⟨q(t)q(0)⟩obeys Cη′
loc(0) = Cπ(0) −NfDps(0) ≤Cπ(0) together with
the exact McKean–Singer zero-sum rule ∑Nτ −1
t=0
Dps(t) = 0 (forcing sign alternation whenever
Dps(0) > 0), whereas the scalar hairpin Dsc(t) = Vs Cov(s(t), s(0)) sums to the non-negative dis-
connected chiral susceptibility ∑
t Dsc(t) = V N 2 Var(Σ(U; m)) ≥0. Second (Theorem 3.1), in 1D
SU(2) dynamical Nf = 1 staggered QCD (Nτ ≥2 even), exact Weyl integration yields closed-form
rational expressions D(1D)
sc
(0) =
4A2
m
(4C2m+1)2 , χ(1D)
π
=
4AmCm
m(4C2m+1), and hairpin-to-pion susceptibility
ratio R(1D)
disc/π =
Nτ mAm
Cm(4C2m+1) (Cm = cosh(Nτ arsinh m), Am = 2 sinh(Nτ arsinh m)/
√
1 + m2), which
vanishes as 2
5N 2
τ m2 as m →0+ and exponentially as m →∞, attaining an exact intermediate-mass
peak. Third (Theorem 4.1), in full dynamical 4D SU(N) lattice QCD inside the Bakry–Émery win-
dow κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0, chiral cancellation yields ∥∇q(0)∥2
HS, ∥∇s(0)∥2
HS ≤
N
2Vsm4 ,
the volume-uniform hairpin ceiling |Dps(t)|, |Dsc(t)| ≤
N
2m4κQCD , the exact O(Nf/N) OZI / Witten–
Veneziano suppression bound Nf|Dps(t)|/Cπ(0) ≤
Nf (m2+16)2
2m6κQCD
(which drops strictly below 1 already
at physical N = 3, m = 4, certifying strict positivity Cη′
loc(0) > 0), and Herbst sub-Gaussian con-
centration at per-spatial-site rate cH =
m4κQCD
N
(exponent −cHVst2). Analytic proofs appear in
Sections 2–4; 22 discrete benchmark rows are certified in 140-digit mpmath.iv arithmetic (exact
polynomial Chebyshev recurrences, zero black-box special functions, zero quadrature) and verified
in standalone zero-axiom Lean 4.36.0.
1. Introduction
The splitting between flavor-singlet and flavor-non-singlet meson correlators—exemplified by the
η′–π pseudoscalar splitting and the σ/f0–a0/δ scalar splitting—is governed entirely by disconnected
quark-line (“hairpin”) diagrams [5, 9, 6]. In large-N QCD at fixed ’t Hooft coupling, the Okubo–
Zweig–Iizuka (OZI) rule and the Witten–Veneziano mechanism predict that disconnected hairpin
correlators are suppressed by O(Nf/N) relative to connected meson correlators [5, 9, 6]. With
staggered lattice fermions, the local pseudoscalar bilinear ¯ψϵψ carries distinct chiral-index properties
from the non-local taste-singlet γ5 operator [2, 7], making exact non-perturbative control of both
scalar and local-pseudoscalar hairpins structurally revealing.
In this paper we prove three cluster-expansion-free non-perturbative theorems for staggered
lattice QCD [8, 3]:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling hairpin sum rules and connected Cπ(0) lower bound (Theorem 2.1):
At every β ≥0 and m > 0, we establish pointwise reality and bounds on s(t; U) and
q(t; U), the universal lower bound Cπ(0) ≥
Nm2
(m2+d2)2 , the exact McKean–Singer zero-sum
rule P
t Dps(t) = 0 forcing sign alternation of the local staggered pseudoscalar hairpin, and
the positive scalar hairpin sum rule P
t Dsc(t) = V N 2 Var(Σ(U; m)) ≥0.
(2) Exact 1D SU(2) hairpin benchmark and intermediate-mass peak (Theorem 3.1):
Exact Weyl integration yields closed-form rational expressions for D(1D)
sc
(0), χ(1D)
π
, and the
ratio R(1D)
disc/π(m, Nτ), proving quadratic chiral vanishing, exponential heavy-quark decou-
pling, and an intermediate-mass peak.
(3) 4D Bakry–Émery OZI suppression and concentration (Theorem 4.1): Inside the
Bakry–Émery window [1, 4], we prove volume-uniform ceilings on |Dps(t)| and |Dsc(t)|, exact
O(Nf/N) suppression of Nf|Dps(t)|/Cπ(0) (strictly below 1 at N = 3, m = 4, certifying
Cη′
loc(0) > 0), and Herbst sub-Gaussian concentration for q(0; U) and s(0; U).
2. All-Coupling Flavor-Singlet Correlators and Hairpin Sum Rules
Let Λ = TNτ × Td−1
Ns
(d ≥1, Nτ, Ns ≥4 even for d ≥2 and Nτ ≥2 even for d = 1, Vs = Nd−1
s
,
V = NτVs, |E| = dV ) carry gauge links U ∈SU(N)|E| (N ≥2) with Wilson action SW (U) =
β P
p∈P (1 −1
N Re Tr Up) (γ := β/N2). For Nf ≥1 degenerate staggered quark flavors of bare mass
m > 0, define D0(U; m) := mI + K0(U) on CNV , where
(1)
K0(U)ψ

(x) := 1
2
d
X
µ=1
ηµ(x)

Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)

,
with ηµ(x) = (−1)
∑
ν<µ xν and ϵ(x) = (−1)
∑d
ν=1 xν. Since K†
0 = −K0 and {ϵ, K0} = 0, det D0 ≥
mNV > 0, and the dynamical measure is dµdyn(U) ∝e−SW (U)(det D0)Nf dU. Decompose G :=
D−1
0
= Sf + Af with Hermitian Sf := m(m2I −K2
0)−1 > 0 (ϵSfϵ = Sf, ∥Sf∥op ≤m−1) and anti-
Hermitian Af := −(m2I −K2
0)−1K0 (ϵAfϵ = −Af, ∥Af∥op ≤
1
2m). Let Πt (t ∈{0, . . . , Nτ −1})
be the orthogonal projector onto time slice t (Tr Πt = NVs, [Πt, ϵ] = 0), and define the time-slice
scalar and local-pseudoscalar traces and chiral condensate
(2)
s(t; U) := 1
Vs
Tr(ΠtG),
q(t; U) := 1
Vs
Tr(ΠtϵG),
Σ(U; m) :=
1
NV Tr G =
1
NNτ
Nτ−1
X
t=0
s(t; U).
Define the connected (flavor-non-singlet) pseudoscalar correlator Cπ(t), the disconnected pseu-
doscalar and scalar hairpin correlators Dps(t), Dsc(t), and the flavor-singlet local pseudoscalar cor-
relator Cη′
loc(t):
Cπ(t) := 1
Vs

Tr(ΠtϵGΠ0ϵG)

µdyn = 1
Vs

∥ΠtGΠ0∥2
HS

µdyn,
Dps(t) := Vs Covµdyn
q(t; U), q(0; U)

,
Dsc(t) := Vs Covµdyn
s(t; U), s(0; U)

,
(3)
with Cη′
loc(t) := Cπ(t) −NfDps(t) for d ≥2 (where ⟨q(t; U)⟩µdyn = 0, so Dps(t) = Vs⟨q(t)q(0)⟩µdyn).
Theorem 2.1 (All-Coupling Hairpin Sum Rules and Connected Pion Lower Bound). For every
d ≥1, even periodic torus Λ, N ≥2, Nf ≥1, β ≥0, and m > 0:
(1) Pointwise reality, trace caps, and connected Cπ(0) lower bound: For every U ∈
SU(N)|E| and every t ∈{0, . . . , Nτ −1},
(4)
s(t; U) = 1
Vs
Tr(ΠtSf) ∈

0, N
m

,
q(t; U) = 1
Vs
Tr(ΠtϵSf) ∈

−N
m, N
m

,


FLAVOR-SINGLET MESON CORRELATORS, HAIRPIN SUM RULES, AND LARGE-N OZI SUPPRESSION
3
and the connected pion correlator at t = 0 obeys the universal lower bound
(5)
Cπ(0) ≥
Nm2
(m2 + d2)2 > 0,
Nτ−1
X
t=0
Cπ(t) = N
m

Σ(U; m)

µdyn.
(2) McKean–Singer local pseudoscalar zero-sum rule vs. positive scalar sum rule:
For every U ∈SU(N)|E|, PNτ−1
t=0
q(t; U) =
1
Vs Tr(ϵSf) = 0 identically. Consequently,
(6)
Nτ−1
X
t=0
Dps(t) = 0,
Nτ−1
X
t=0
Dsc(t) = V N 2 Varµdyn
Σ(U; m)

≥0.
In particular, for d ≥2, ⟨q(t; U)⟩µdyn = 0, Cη′
loc(0) = Cπ(0) −NfDps(0) ≤Cπ(0),
P
t Cη′
loc(t) = P
t Cπ(t), and whenever Dps(0) > 0 there exists t ∈{1, . . . , Nτ −1} with
Dps(t) < 0.
Proof. For part (1), because [Πt, ϵ] = 0 and ϵAfϵ = −Af, cyclicity of trace yields Tr(ΠtAf) =
Tr(ϵΠtAfϵ) = −Tr(ΠtAf) = 0 and likewise Tr(ΠtϵAf) = 0.
Because Sf > 0 is Hermitian
with ∥Sf∥op ≤m−1 and Tr Πt = NVs, s(t; U) = V −1
s
Tr(ΠtSfΠt) ∈(0, N/m] and q(t; U) =
V −1
s
Tr(ΠtϵSfΠt) ∈[−N/m, N/m] are real, proving (4).
Since G† = ϵGϵ, Tr(ΠtϵGΠ0ϵG) =
Tr(ΠtGΠ0G†) = ∥ΠtGΠ0∥2
HS; summing over t gives P
t ∥ΠtGΠ0∥2
HS = Tr(Π0G†G) =
1
m Tr(Π0Sf),
whose expectation equals N
m⟨Σ⟩by temporal translation invariance. At t = 0, chiral parity kills
Tr(Π0SfΠ0A†
f) = 0, so ∥Π0GΠ0∥2
HS = ∥Π0SfΠ0∥2
HS +∥Π0AfΠ0∥2
HS ≥∥Π0SfΠ0∥2
HS. From (1), each
direction contributes a difference of two unitary shifts divided by 2, so ∥K0∥op ≤d, 0 ≤−K2
0 ≤d2I,
and Sf = m(m2I−K2
0)−1 ≥
m
m2+d2 I. Thus all NVs eigenvalues of Π0SfΠ0 on Ran(Π0) are ≥
m
m2+d2 ,
giving V −1
s
∥Π0SfΠ0∥2
HS ≥
Nm2
(m2+d2)2 pointwise and proving (5).
For part (2), write K0 = iH (H† = H, ϵHϵ = −H). Every nonzero eigenpair Hψλ = λψλ pairs
with H(ϵψλ) = −λ(ϵψλ), which is orthogonal to ψλ, so ⟨ψλ|ϵ|ψλ⟩= 0. On an even periodic torus Λ,
the even and odd sublattices have equal dimension 1
2NV and H is off-diagonal between them, so
dim ker(H|ϵ=+1) = dim ker(H|ϵ=−1). Hence PNτ−1
t=0
q(t; U) = V −1
s
Tr(ϵSf) = (mVs)−1(dim ker H+−
dim ker H−) = 0 identically.
Taking the covariance with Vsq(0; U) gives P
t Dps(t) = 0.
For
the scalar channel, temporal translation invariance gives PNτ−1
t=0
Dsc(t) =
Vs
Nτ Var(P
t s(t; U)) =
Vs
Nτ Var(NNτΣ(U; m)) = V N 2 Var(Σ(U; m)) ≥0, proving (6). For d ≥2, the unit spatial trans-
lation U ′
x,µ = Ux+ˆe1,µ paired with the staggered shift unitary (S1ψ)(x) := (−1)
∑
ν>1 xνψ(x + ˆe1)
satisfies S1D0(U)S†
1 = D0(U ′), [S1, Πt] = 0, and S†
1ϵS1 = −ϵ [2], preserving dµdyn while flip-
ping q(t; U ′) = −q(t; U).
This forces ⟨q(t; U)⟩µdyn = 0 and Dps(0) = Vs Var(q(0; U)) ≥0, so
Cη′
loc(0) ≤Cπ(0) and P
t Dps(t) = 0 forces Dps(t) < 0 for some t ≥1 whenever Dps(0) > 0.
□
3. Exact 1D SU(2) Hairpin Benchmark and Intermediate-Mass Peak
In one dimension (d = 1, N = 2, Nτ ≥2 even, Vs = 1, V = Nτ), diagonalizing the temporal
holonomy W = QNτ−1
t=0
Ut ∼diag(eiϕ, e−iϕ) (ϕ ∈[0, π], Haar measure 2
π sin2 ϕ dϕ) yields the exact
Nf = 1 determinant
(7)
det D(1D)
0
(U; m) = 22−2Nτ Cm −cos ϕ
2,
Cm := cosh(Nτ arsinh m) > 1.
Define the companion Chebyshev polynomial Am := 2 sinh(Nτ arsinh m)/
√
1 + m2 > 0, which (like
Cm) is an exact integer-coeﬀicient polynomial in m for every even Nτ ≥2 (e.g., Cm = 1 + 2m2,
Am = 4m at Nτ = 2, and Cm = 1+8m2 +8m4, Am = 8m(1+2m2) at Nτ = 4). Define the 1D pion
susceptibility χ(1D)
π
:= PNτ−1
t=0
C(1D)
π
(t) and the time-integrated scalar hairpin-to-pion susceptibility
ratio R(1D)
disc/π(m, Nτ) :=
∑Nτ −1
t=0
D(1D)
sc
(t)
χ(1D)
π
.


4
LLUÍS ERIKSSON
Theorem 3.1 (Exact 1D SU(2) Disconnected Hairpin and Intermediate-Mass Peak). For dynam-
ical Nf = 1 one-dimensional SU(2) staggered QCD at every even Nτ ≥2 and every m > 0:
(1) Exact rational hairpin correlators and ratio: For all t ∈{0, . . . , Nτ −1},
D(1D)
sc
(t) =
4A2
m
4C2m + 1
2 > 0,
D(1D)
ps
(t) = (−1)tD(1D)
sc
(0),
(8)
χ(1D)
π
=
4AmCm
m
4C2m + 1
 > 0,
R(1D)
disc/π(m, Nτ) =
NτmAm
Cm
4C2m + 1
 > 0.
(9)
(2) Chiral vanishing, heavy-quark decoupling, and intermediate-mass peak:
(10) R(1D)
disc/π(m, Nτ) = 2
5N2
τ m2 + O(m4)
(m →0+),
R(1D)
disc/π(m, Nτ) ∼
2Nτ
(2m)2Nτ
(m →∞).
In particular, m 7→R(1D)
disc/π(m, Nτ) attains a strictly positive global maximum at intermediate
quark mass (e.g., ≥0.133333 at m = 1/2 for Nτ = 2, and ≥0.141574 at m = 1/4 for
Nτ = 4).
Proof. Differentiating ln det D(1D)
0
in (7) with respect to m using
dCm
dm
=
Nτ sinh(Nτ arsinh m)
√
1+m2
=
1
2NτAm gives Tr G =
NτAm
Cm−cos ϕ. Because shifting the 1D circle by one link conjugates W without
changing Tr G(t, t), s(t; U) =
1
Nτ Tr G =
Am
Cm−cos ϕ is independent of t, and q(t; U) = (−1)ts(t; U).
Integrating against w(ϕ) dϕ =
2
π sin2 ϕ dϕ with ⟨1⟩= 1, ⟨cos ϕ⟩= 0, and ⟨cos2 ϕ⟩=
1
4 yields
Z0 =
R
(Cm −cos ϕ)2w(ϕ) dϕ = C2
m + 1
4,
⟨s(0)⟩µdyn = AmCm
C2m + 1
4
= 4AmCm
4C2m + 1,
⟨s(0)2⟩µdyn =
A2
m
C2m + 1
4
=
4A2
m
4C2m + 1.
Subtracting gives D(1D)
sc
(t) = Var(s(0)) = 4A2
m(4C2
m+1−4C2
m)
(4C2m+1)2
=
4A2
m
(4C2m+1)2 , and q(t) = (−1)ts(0) gives
D(1D)
ps
(t) = (−1)tD(1D)
sc
(0) (verifying P
t D(1D)
ps
(t) = 0).
By (5), χ(1D)
π
=
1
m⟨s(0)⟩=
4AmCm
m(4C2m+1),
and dividing NτD(1D)
sc
(0) by χ(1D)
π
proves (9). Finally, as m →0+, Cm = 1 + O(m2) and Am =
2Nτm + O(m3), giving 2
5N2
τ m2 + O(m4); as m →∞, Cm ∼1
2(2m)Nτ and mAm ∼2Cm, giving
Nτ
2C2m ∼
2Nτ
(2m)2Nτ , proving (10) and existence of an intermediate-mass global maximum.
□
4. Dynamical 4D QCD Bakry–Émery O(Nf/N) OZI Suppression
On the 4D even periodic torus Λ = TNτ ×T3
Ns (Nτ, Ns ≥4 even, Vs = N3
s , V = NτVs, |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I). For Nf ≥1 degenerate dynamical
staggered flavors of bare mass m > 0, define the Bakry–Émery curvature margin
(11)
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 ,
γ := β
N2 .
Theorem 4.1 (Dynamical 4D Bakry–Émery Hairpin Ceiling and O(Nf/N) OZI Suppression). Let
Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ≥1, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0.
Then µdyn satisfies LSI(κQCD), and uniformly in Vs = N3
s and Nτ ≥4:
(1) Pointwise gradient ceiling for time-slice traces: For every U ∈SU(N)|E| and every
t ∈{0, . . . , Nτ −1},
(12)


∇q(t; U)


2
HS ≤
N
2Vsm4 ,


∇s(t; U)


2
HS ≤
N
2Vsm4 .


FLAVOR-SINGLET MESON CORRELATORS, HAIRPIN SUM RULES, AND LARGE-N OZI SUPPRESSION
5
(2) Volume-uniform hairpin ceiling and O(Nf/N) OZI suppression: For every t ∈
{0, . . . , Nτ −1},
(13)


Dps(t)


 ≤
N
2m4 κQCD
,


Dsc(t)


 ≤
N
2m4 κQCD
,
and the fractional flavor-singlet hairpin ratio relative to the connected pion correlator obeys
(14)
Nf


Dps(t)


Cπ(0)
≤Nf(m2 + 16)2
2m6 κQCD
,
Nf


Dsc(t)


Cπ(0)
≤Nf(m2 + 16)2
2m6 κQCD
.
At fixed γ < 1/48 and m > 0, this relative hairpin ratio vanishes rigorously at the exact
OZI / Witten–Veneziano rate O(Nf/N) as N →∞; whenever the RHS of (14) is strictly
below 1, strict positivity Cη′
loc(0) = Cπ(0) −NfDps(0) > 0 is certified unconditionally.
(3) Herbst sub-Gaussian concentration: For every δ > 0 and every t ∈{0, . . . , Nτ −1},
(15)
µdyn


q(t; U)


 ≥δ

≤2 exp
−cHVsδ2
,
µdyn


s(t; U) −⟨s(t)⟩


 ≥δ

≤2 exp
−cHVsδ2
,
with exact per-spatial-site Herbst rate cH := m4κQCD
N
.
Proof. In d = 4 (Nτ, Ns ≥4 even), Ric = N
2 I; each link belongs to 6 unoriented plaquettes and
Cauchy–Schwarz across the 4 plaquette links gives | Hess SW [X, X]| ≤24β
N ∥X∥2
HS = 24γN∥X∥2
HS.
For each staggered flavor, disjointness of the 2|E| hopping blocks yields ∥K′
0∥2
HS = 1
2∥X∥2
HS and
∥K′′
0 ∥1 ≤∥X∥2
HS, while chiral trace annihilation kills Tr(SfK′′
0 ), giving | Hess(−ln det D0)[X, X]| ≤
(∥G∥2
op∥K′
0∥2
HS + ∥Af∥op∥K′′
0 ∥1) ≤
m+1
2m2 ∥X∥2
HS.
Summing Nf flavors yields Ric + Hess VQCD ≥
κQCDI, hence LSI(κQCD) and the Poincaré inequality [1].
For part (1), let M denote either Πtϵ (for q(t; U)) or Πt (for s(t; U)), so M† = M, ϵMϵ = M,
and ∥M∥HS = √Tr Πt = √NVs.
Differentiating f(U) := V −1
s
Tr(MG) along Ue(s) = UeesXe
gives f′(0) = −V −1
s
Tr((GMG)K′
0). Expanding GMG = (Sf + Af)M(Sf + Af), the ϵ-even part
SfMSf +AfMAf is orthogonal in trace to the ϵ-odd operator K′
0, leaving only SfMAf +AfMSf.
Using ∥Sf∥op ≤m−1, ∥Af∥op ≤
1
2m, and ∥K′
0∥HS =
1
√
2∥X∥HS (disjoint 2|E| hopping blocks for
Nτ, Ns ≥4), we obtain


f′(0)


 ≤2
Vs
∥Sf∥op ∥Af∥op ∥M∥HS ∥K′
0∥HS
≤1
Vs
·
√NVs
m2
· ∥X∥HS
√
2
=
√
N
√2Vs m2 ∥X∥HS,
whose square proves (12).
For part (2), Cauchy–Schwarz, temporal translation invariance, and the Poincaré inequality yield
|Dps(t)| ≤Dps(0) = Vs Var(q(0)) ≤
Vs
κQCD ·
N
2Vsm4 =
N
2m4κQCD (with Vs canceling identically), and
identically for Dsc(t), proving (13). Dividing Nf times (13) by Theorem 2.1’s d = 4 lower bound
Cπ(0) ≥
Nm2
(m2+16)2 cancels N in the numerator and yields (14).
Finally, Herbst’s sub-Gaussian
concentration inequality [4] (µdyn(|f −Ef| ≥δ) ≤2 exp(−κQCD
2L2 δ2) with L2 =
N
2Vsm4 and ⟨q(t)⟩= 0)
proves (15).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_hairpin.py in true
140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special func-
tions and zero quadrature (Table 1 uses the exact step-2 integer-coeﬀicient polynomial Cheby-
shev recurrences for Cm and Am). Every bound is rounded outward at scale 1012 (archived in
certs_hairpin.json) and outward to 6 decimals in Tables 1–3.
The standalone zero-import


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit 1D SU(2) dynamical Nf = 1 staggered QCD discon-
nected hairpin D(1D)
sc
(0), pion susceptibility χ(1D)
π
, and susceptibility ratio R(1D)
disc/π =
NτmAm
Cm(4C2m+1) showing exact intermediate-mass peaks near m = 1/2 (Nτ = 2) and
m = 1/4 (Nτ = 4) (Theorem 3.1, outward-rounded to 6 decimals).
(Nτ, m)
D(1D)
sc
(0)
χ(1D)
π
R(1D)
disc/π
(2, 1/10)
[0.024022, 0.024023]
[3.161810, 3.161811]
[0.015195, 0.015196]
(2, 1/4)
[0.108831, 0.108832]
[2.969072, 2.969073]
[0.073310, 0.073311]
(2, 1/2)
[0.159999, 0.160000]
[2.399999, 2.400000]
[0.133333, 0.133334]
(2, 3/4)
[0.099070, 0.099071]
[1.783606, 1.783607]
[0.111089, 0.111090]
(2, 1)
[0.046749, 0.046750]
[1.297297, 1.297298]
[0.072072, 0.072073]
(4, 1/10)
[0.082773, 0.082774]
[6.218990, 6.218991]
[0.053238, 0.053239]
(4, 1/4)
[0.187984, 0.187985]
[5.311253, 5.311254]
[0.141574, 0.141575]
(4, 1/2)
[0.057600, 0.057601]
[3.360000, 3.360001]
[0.068571, 0.068572]
Table 2. Certified 140-digit all-coupling 4D connected pion lower bound Cπ(0) ≥
Nm2
(m2+16)2 and pointwise time-slice trace cap |q(t)|, s(t) ≤N
m (Theorem 2.1).
N
m
Cπ(0) ≥
|q(t)|, s(t) ≤
3
1
0.010380
3.000000
3
2
0.029999
1.500000
3
3
0.043200
1.000000
3
4
0.046875
0.750000
6
4
0.093750
1.500000
8
4
0.125000
2.000000
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2) Bakry–
Émery hairpin ceiling |Dps(t)|, |Dsc(t)| ≤
N
2m4κQCD , O(Nf/N) OZI fractional ratio
ceiling Nf|D|/Cπ(0) ≤Nf(m2+16)2
2m6κQCD
(values < 1 certify Cη′
loc(0) > 0), and Herbst rate
cH = m4κQCD
N
(Theorem 4.1).
N
γ
m
κQCD ≥
|Dps(t)|, |Dsc(t)| ≤
Nf|D|/Cπ(0) ≤
cH ≥
3
1/200
3
0.695555
0.026625
1.232596
18.779999
3
1/100
3
0.335555
0.055188
2.554984
9.059999
3
1/100
4
0.467499
0.012534
0.534760
39.893333
3
1/80
4
0.287499
0.020381
0.869566
24.533333
4
1/100
3
0.595555
0.041460
1.439562
12.059999
4
1/100
4
0.727500
0.010739
0.343643
46.560000
6
1/100
4
1.247499
0.009394
0.200401
53.226666
8
1/100
4
1.767500
0.008841
0.141443
56.560000
Lean 4.36.0 file HairpinCerts.lean checks all 22 scaled rows, the 1D intermediate-mass peak at
Nτ = 2 and Nτ = 4, strict sub-unity OZI bounds (< 1) certifying Cη′
loc(0) > 0, and 4D large-N
decay across 6 theorems under lean -DwarningAsError=true with 0 sorry and 0 axioms (analytic
proofs remain in Sections 2–4). Four independent pytest checks verify Theorem 2.1’s zero-sum
rule P
t q(t) = 0 and Cπ(0) lower bound on random 4 × 4 SU(3) lattices, cross-check Table 1 via
64-point Gauss–Legendre Weyl quadrature, validate (12) by central finite differences, and indepen-
dently recompute all 22 JSON rows at 100-digit precision.


FLAVOR-SINGLET MESON CORRELATORS, HAIRPIN SUM RULES, AND LARGE-N OZI SUPPRESSION
7
m
R(1D)
disc/π(m, Nτ)
0
0.25
0.50
0.75
1.00
0
0.04
0.08
0.12
0.16
Nτ = 2
Nτ = 4
(a) 1D SU(2) Hairpin Peak
N
4D OZI Ratio Ceiling
3
4
6
8
0
0.2
0.4
0.6
Nf|D|/Cπ(0) cap
Herbst cH/100
(b) 4D OZI Suppression (γ =
1
100, m = 4)
Figure 1. (a) Exact 1D SU(2) disconnected hairpin-to-pion susceptibility ratio
R(1D)
disc/π(m, Nτ) (Table 1), rising quadratically from 0, peaking at intermediate mass,
and decoupling exponentially at large m (Theorem 3.1). (b) Dynamical 4D QCD
(Nf = 2, γ = 1/100, m = 4, Table 3) O(Nf/N) OZI fractional hairpin ceiling
(strictly below 1 already at N = 3, certifying Cη′
loc(0) > 0) alongside the scaled
Herbst concentration rate cH/100 (Theorem 4.1).
6. Scope and Limitations
(1) Local staggered ϵ vs. taste-singlet γ5 anomaly: Theorem 2.1(2) proves that the local
staggered pseudoscalar operator ¯ψϵψ satisfies the exact zero-sum rule P
t Dps(t) = 0 (zero
net topological susceptibility), whereas extracting the physical Witten–Veneziano η′ mass
shift in staggered QCD requires the four-link taste-singlet γts
5 operator [2, 7], which lies
outside the scope of Theorems 2.1 and 4.1.
(2) Strong-coupling heavy-quark Bakry–Émery window: Theorem 2.1 holds at every
β ≥0 and m > 0, whereas Theorem 4.1 requires κQCD > 0 (γ < 1/48, heavy staggered
quarks). Establishing continuum η′–π mass splittings, chiral restoration, or a continuum 4D
Yang–Mills mass gap at weak coupling remains completely open; no continuum mass-gap
claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. Gregory W. Kilcup and Stephen R. Sharpe, A tool kit for staggered fermions, Nuclear Physics B 283 (1987),
493–550.
3. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
4. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
5. G. ’t Hooft, A planar diagram theory for strong interactions, Nuclear Physics B 72 (1974), no. 3, 461–473.
6. G. Veneziano, U(1) without instantons, Nuclear Physics B 159 (1979), no. 1–2, 213–224.
7. Latha Venkataraman and Gregory Kilcup, The η′ meson with staggered fermions, arXiv:hep-lat/9711006, 1997.
8. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
9. Edward Witten, Current algebra theorems for the U(1) “Goldstone boson”, Nuclear Physics B 156 (1979), no. 2,
269–283.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-46RV4V8FPV827TJD/
