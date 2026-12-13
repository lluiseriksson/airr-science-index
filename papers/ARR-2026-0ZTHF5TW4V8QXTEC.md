# Exact Non-Perturbative Bounds for Lattice QCD U(1)_A Isovector Scalar-Pseudoscalar Splitting, Two-Propagator Combes-Thomas Envelopes, Exact 1D SU(2) Three-Regime Chiral Restoration, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/](https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/ARR-2026-0ZTHF5TW4V8QXTEC-v1.pdf](https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/ARR-2026-0ZTHF5TW4V8QXTEC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0ZTHF5TW4V8QXTEC` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** U(1)_A axial symmetry restoration, isovector scalar-pseudoscalar splitting, two-propagator Combes-Thomas envelope, Chebyshev sea-quark suppression, Kogut-Susskind staggered fermions, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.05/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731210](https://doi.org/10.5281/zenodo.24731210) · **ARK:** [ark:/77985/a1arr20260zthf5tw4v8qxtec.v1](https://n2t.net/ark:/77985/a1arr20260zthf5tw4v8qxtec.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD U(1)_A Isovector Scalar-Pseudoscalar Splitting, Two-Propagator Combes-Thomas Envelopes, Exact 1D SU(2) Three-Regime Chiral Restoration, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-0ZTHF5TW4V8QXTEC (v1). https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/ https://doi.org/10.5281/zenodo.24731210

```bibtex
@article{arr_2026_0zthf5tw4v8qxtec,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD U(1)_A Isovector Scalar-Pseudoscalar Splitting, Two-Propagator Combes-Thomas Envelopes, Exact 1D SU(2) Three-Regime Chiral Restoration, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0ZTHF5TW4V8QXTEC (v1)},
  url     = {https://airr.science/papers/ARR-2026-0ZTHF5TW4V8QXTEC/},
  doi     = {10.5281/zenodo.24731210},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the connected isovector U(1)_A scalar-pseudoscalar chiral-splitting correlator Delta_{U(1)_A}(t; U):= C_pi(t; U) - C_delta(t; U) and its temporal sum chi_{U(1)_A}(U):= chi_pi(U) - chi_delta(U) for Kogut-Susskind staggered fermions in SU(N) lattice QCD (N >= 2, m > 0). First, on any finite even D-dimensional torus (D >= 1) at arbitrary coupling beta >= 0, decomposing G(U) = m H(U)^{-1} - Dslash(U) H(U)^{-1} cancels the entire epsilon-odd sector identically configuration by configuration, proving strict positivity Delta_{U(1)_A}(t; U) = (2 m^2 / (NV)) sum_s ||P_{s+t} H^{-1} P_s||_HS^2 >= 0, reflection symmetry, the exact integrated sum rule chi_{U(1)_A}(U) = 2 m^2 zeta_2(U) in (0, 2/m^2], and an exact two-propagator Combes-Thomas ceiling Delta_{U(1)_A}(t; U) <= 2 m^2 Psi(d, m)^2 establishing M_{U(1)_A} >= 2 arcsinh(m). Second, in 1D SU(2) staggered QCD on any even antiperiodic ring (N_tau >= 2), Delta_{U(1)_A}(t) vanishes identically for odd t, admits exact closed forms for even t and N_f in {0, 1, 2} (simplifying rationally at N_f = 2), obeys unconditional Chebyshev sea-quark suppression Delta_{U(1)_A}(N_f+1) < Delta_{U(1)_A}(N_f) at every m > 0, and exhibits a sharp three-regime chiral restoration transition across N_f = 0 (linear 2 N_tau^2 m), N_f = 1 (quadratic minus non-analytic -2 N_tau^4 m^3), and N_f >= 2 (real-analytic even O(m^2)). Third, in 4D dynamical SU(N) QCD (kappa_QCD > 0, even N_mu >= 4), orthogonal-slice block norms yield ||nabla Delta_{U(1)_A}(t)||_HS^2 <= 32 Psi(d, m)^2 / (N V m^2) and ||nabla chi_{U(1)_A}||_HS^2 <= 32 / (N V m^6), giving exponentially tightening variance ceilings Theta(d^4 e^{-2 mu d}/(N^2 V)) and > 2.46e8x gain at m=3, d=8. All 22 benchmark rows are certified at 140-digit precision and formally verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD U(1)A
ISOVECTOR SCALAR–PSEUDOSCALAR SPLITTING, TWO-PROPAGATOR
COMBES–THOMAS ENVELOPES, EXACT 1D SU(2) THREE-REGIME
CHIRAL RESTORATION, AND EXPONENTIALLY DISTANCE-DECAYING 4D
BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the con-
nected isovector U(1)A scalar–pseudoscalar chiral-splitting correlator b∆U(1)A(t; U) := bCπ(t; U) −
bCδ(t; U) and its temporal sum, the U(1)A susceptibility bχU(1)A(U) := bχπ(U) −bχδ(U), for Kogut–
Susskind staggered fermions in SU(N) lattice QCD (N ≥2, m > 0). First, on any finite even
D-dimensional torus (D ≥1) at arbitrary coupling β ≥0, decomposing G(U) = mH(U)−1 −̸
D(U)H(U)−1 cancels the entire ε-odd resolvent sector identically configuration by configuration,
proving strict positivity b∆U(1)A(t; U) =
2m2
NV
P
s ∥Ps+tH−1Ps∥2
HS ≥0, reflection symmetry, the
exact integrated susceptibility identity bχU(1)A(U) = 2m2bζ2(U) ∈(0, 2/m2], and an exact two-
propagator Combes–Thomas ceiling b∆U(1)A(t; U) ≤2m2Ψ(dNτ (t, 0), m)2 with closed-form algebraic
optimizer eβ∗(d,m) establishing MU(1)A ≥2 arcsinh(m). Second, in 1D SU(2) staggered QCD with
Nf ∈Z≥0 dynamical flavors on any even antiperiodic ring of length Nτ ≥2, ∆U(1)A(t) vanishes
identically for odd t, admits exact closed forms for all even t and Nf ∈{0, 1, 2} (simplifying at
Nf = 2 to the exact rational formula
2(sinh2(µ(Nτ −t))+sinh2(µt))
(1+m2)(cosh2(Nτ µ)+1/4) ), obeys unconditional Chebyshev
sea-quark suppression ∆U(1)A(Nf + 1) < ∆U(1)A(Nf) at every m > 0 and even t, and exhibits a
sharp three-regime chiral restoration transition as m →0+: non-analytic linear 2N 2
τ m + O(m2) at
Nf = 0, quadratic with non-analytic cubic
Nτ (5N2
τ +4)
3
m2−2N 4
τ m3+O(m4) at Nf = 1, and pure real-
analytic even-in-m restoration
Nτ (Nf +2)((Nf +4)N2
τ +4(2Nf −1))
3(2Nf +1)(2Nf −1)
m2 + O(m4) for every Nf ≥2. Third,
in 4D dynamical SU(N) lattice QCD (κQCD > 0, even Nµ ≥4), combining orthogonal-slice block
norms with Ψ(d, m) proves ∥∇b∆U(1)A(t)∥2
HS ≤32 Ψ(d,m)2
NV m2
and ∥∇bχU(1)A∥2
HS ≤
32
NV m6 , yielding ex-
ponentially distance-decaying variance ceilings Θ(d4e−2µd/(N 2V )) and Herbst rates Θ(N 2d−4e2µd)
(µ := arcsinh(m), > 2.46 × 108× tightening at m = 3, d = 8). All 22 discrete benchmark rows
are certified at true 140-digit interval precision and formally verified in standalone zero-axiom
Lean 4.36.0.
1. Introduction
The splitting between connected isovector pseudoscalar (π) and scalar (δ/a0) channels is the pri-
mary non-perturbative diagnostic of anomalous U(1)A symmetry breaking and its effective restora-
tion in finite-temperature lattice QCD [10, 7, 5, 3, 1].
Because the U(1)A transformation ro-
tates the isovector pseudoscalar bilinear into the isovector scalar bilinear, any nonzero difference
b∆U(1)A(t; U) := bCπ(t; U) −bCδ(t; U) or integrated susceptibility bχU(1)A(U) := bχπ(U) −bχδ(U) di-
rectly measures the combined breaking of U(1)A by explicit bare quark mass and near-zero Dirac
eigenmodes.
In this paper we prove three cluster-expansion-free, rigorous non-perturbative theorems for
Kogut–Susskind staggered U(1)A splitting in SU(N) lattice QCD (N ≥2, m > 0):
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling U(1)A positivity, sum rule, and two-propagator Combes–Thomas
envelope (Theorem 2.1): On any finite even D-dimensional torus (D ≥1) at arbi-
trary β ≥0, splitting G = G+ + G−cancels the ε-odd sector G−= −̸ DH−1 identi-
cally configuration by configuration, proving b∆U(1)A(t; U) = 2m2
NV
P
s ∥Ps+tH−1Ps∥2
HS ≥0
(hence bCπ(t; U) ≥bCδ(t; U) pointwise), reflection symmetry, the sum rule bχU(1)A(U) =
2m2bζ2(U) ∈(0, 2/m2], and a two-propagator Combes–Thomas envelope [6] Ψ(d, m) yield-
ing b∆U(1)A(t; U) ≤2m2Ψ(d, m)2 and MU(1)A ≥2 arcsinh(m).
(2) Exact 1D SU(2) U(1)A correlator, sea-quark suppression, and three-regime chiral
restoration (Theorem 3.1): On any even antiperiodic 1D SU(2) ring (Nτ ≥2) [4, 9],
∆U(1)A(t) vanishes identically for odd t and admits closed forms for even t and Nf ∈{0, 1, 2}
(simplifying rationally at Nf = 2). Chebyshev association proves that sea quarks strictly
suppress ∆U(1)A(t) and χU(1)A at every m > 0, while Euler Beta asymptotics establish a
sharp three-regime chiral restoration hierarchy across Nf = 0 (non-analytic linear 2N2
τ m),
Nf = 1 (quadratic minus non-analytic cubic −2N4
τ m3), and Nf ≥2 (real-analytic even
O(m2)).
(3) Exponentially distance-decaying 4D Bakry–Émery concentration (Theorem 4.1):
Inside the 4D dynamical Bakry–Émery logarithmic Sobolev window κQCD > 0 [2, 8] (even
Nµ ≥4), orthogonal-slice block norms and Ψ(d, m) yield ∥∇b∆U(1)A(t)∥2
HS ≤32 Ψ(d,m)2
NV m2
and
∥∇bχU(1)A∥2
HS ≤
32
NV m6 , giving exponentially tightening variances Θ(d4e−2µd/(N2V )) and
Herbst rates Θ(N2d−4e2µd) (µ := arcsinh(m), > 2.46 × 108× gain at m = 3, d = 8).
All 22 discrete benchmark rows (Tables 1–3) are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, no black-box special functions, no quadrature), cross-checked by
four independent pytest tests, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling U(1)A Positivity and Two-Propagator Combes–Thomas Envelope
Let Λ = QD
µ=1 TNµ (D ≥1, all Nµ ≥2 even, Nτ := ND, V = |Λ|, |E| = DV ) with periodic
spatial boundary conditions (µ < D) and antiperiodic (APBC: σx,D = −1 on xD = Nτ −1, +1
otherwise) or periodic (PBC: σx,D ≡+1) temporal boundary conditions along xD ∈ZNτ . For
U = {Ux,µ} ∈SU(N)|E| (N ≥2) and bare mass m > 0, the staggered Dirac operator D(U) =
mI +̸ D(U) acts on CNV by
(̸ D(U)ψ)x := 1
2
D
X
µ=1
ηµ(x)

σx,µUx,µψx+ˆeµ −σx−ˆeµ,µU †
x−ˆeµ,µψx−ˆeµ

,
(1)
where ηµ(x) := (−1)
∑
ν<µ xν and ε(x) := (−1)
∑D
µ=1 xµ satisfy̸ D† = −̸ D, ε̸ Dε = −̸ D, and H(U) :=
D(U)†D(U) = m2I −̸ D(U)2 ⪰m2I.
Thus D(U) is normal ([D, D†] = 0), G(U) := D(U)−1
obeys εGε = G† and ∥G∥op ≤1/m, and G = G+ + G−decomposes into its ε-even Hermitian part
G+ := mH−1 (εG+ε = G+) and ε-odd anti-Hermitian part G−:= −̸ DH−1 (εG−ε = −G−).
Denote by Ps (s ∈ZNτ ) the orthogonal projector onto {x ∈Λ : xD = s} (rank(Ps) = NV/Nτ,
[Ps, ε] = 0). For t ∈ZNτ , define the connected zero-spatial-momentum isovector pseudoscalar (π)


EXACT BOUNDS FOR LATTICE QCD U(1)A CHIRAL SPLITTING
3
and scalar (δ) correlators, their U(1)A chiral splitting, and the corresponding integrated suscepti-
bilities by
bCπ(t; U) :=
1
NV
Nτ−1
X
s=0
Tr
Ps+tG†PsG

,
bCδ(t; U) := −1
NV
Nτ−1
X
s=0
Tr
Ps+tGPsG

,
b∆U(1)A(t; U) := bCπ(t; U) −bCδ(t; U),
bχU(1)A(U) :=
Nτ−1
X
t=0
b∆U(1)A(t; U) = bχπ(U) −bχδ(U).
(2)
Let dNτ (t, 0) := min(t, Nτ −t) be the geodesic distance on TNτ , and for d ∈Z≥0 and m > 0 define
the two-propagator Combes–Thomas envelope
Ψ(d, m) :=







1
m2 ,
d = 0 or dm ≤2,
e−β∗(d,m) d
(m −sinh β∗(d, m))2 ,
dm > 2,
eβ∗(d,m) := dm +
p
d2(m2 + 1) −4
d + 2
.
(3)
Theorem 2.1 (All-Coupling U(1)A Positivity, Sum Rule, and Two-Propagator Combes–Thomas
Ceiling). Let D ≥1, N ≥2, m > 0, and Nµ ≥2 even (µ = 1, . . . , D). For every gauge configuration
U ∈SU(N)|E| and every t ∈ZNτ with d := dNτ (t, 0):
(1) Configuration-wise U(1)A positivity, reflection symmetry, and integrated sum
rule:
b∆U(1)A(t; U) = 2m2
NV
Nτ−1
X
s=0


Ps+tH(U)−1Ps


2
HS ≥0,
b∆U(1)A(Nτ −t; U) = b∆U(1)A(t; U),
(4)
so bCπ(t; U) ≥bCδ(t; U) identically for every U and t, and
0 < bχU(1)A(U) = 2m2
NV


H(U)−1

2
HS = 2m2bζ2(U) ≤2
m2 ,
(5)
where bζ2(U) :=
1
NV Tr(H(U)−2) is the second Dirac spectral moment.
(2) Two-propagator Combes–Thomas slice ceiling: For every s ∈ZNτ ,


Ps+tH(U)−1Ps


op ≤Ψ(d, m),
(6)
where Ψ(d, m) = inf0≤β<arcsinh(m)
e−βd
(m−sinh β)2 satisfies limd→∞1
d ln Ψ(d, m) = −arcsinh(m)
and Ψ(d, m) = Θ(d2e−arcsinh(m) d) as d →∞(at fixed m > 0).
(3) All-coupling exponential decay of b∆U(1)A(t): For every U ∈SU(N)|E|,
0 ≤b∆U(1)A(t; U) ≤2m2Ψ(d, m)2 = Θ

d4e−2 arcsinh(m) d
.
(7)
Consequently, for any gauge probability measure ⟨·⟩(at arbitrary β ≥0 and Nf ≥0), 0 ≤
⟨b∆U(1)A(t)⟩≤2m2Ψ(d, m)2, establishing the all-coupling U(1)A decay-rate floor MU(1)A ≥
2 arcsinh(m) whenever the thermodynamic decay rate exists.
Proof. For part (1), substitute G = G+ + G−and G† = G+ −G−into (2). Because [Ps, ε] =
0, εG+ε = G+, and εG−ε = −G−, conjugating any cross-trace by ε gives Tr(Ps+tG+PsG−) =


4
LLUÍS ERIKSSON
−Tr(Ps+tG+PsG−) = 0. Hence
bCπ(t; U) =
1
NV
Nτ−1
X
s=0

∥Ps+tG+Ps∥2
HS + ∥Ps+tG−Ps∥2
HS

,
bCδ(t; U) =
1
NV
Nτ−1
X
s=0

−∥Ps+tG+Ps∥2
HS + ∥Ps+tG−Ps∥2
HS

,
so subtracting cancels G−identically and yields
b∆U(1)A(t; U) =
2
NV
Nτ−1
X
s=0


Ps+tG+Ps


2
HS = 2m2
NV
Nτ−1
X
s=0


Ps+tH−1Ps


2
HS ≥0.
Since H−1 is Hermitian, ∥Ps+tH−1Ps∥2
HS = ∥PsH−1Ps+t∥2
HS, so re-indexing s′ = s + t gives
b∆U(1)A(Nτ −t; U) = b∆U(1)A(t; U). Summing (4) over t ∈ZNτ using P
t Ps+t = I gives bχU(1)A(U) =
2m2
NV Tr(H−2) = 2m2bζ2(U) > 0, bounded above by 2m2∥H−1∥2
op ≤2/m2.
For part (2), fix s ∈ZNτ and β ∈[0, arcsinh(m)), and set (Wβ,sψ)x := eβdNτ (xD,s)ψx and
D±β,s := W±β,sD(U)W −1
±β,s. For both signs ±β, spatial hops commute with W±β,s and temporal
hops change dNτ (xD, s) by ∆∈{−1, 0, +1}, so the Hermitian perturbation of D±β,s has operator
norm at most sinh β, giving Re(D±β,s) ⪰(m −sinh β)I and ∥D−1
±β,s∥op ≤(m −sinh β)−1. Since
H−1 = G†G, Wβ,sG†W −1
β,s = (D†
−β,s)−1, Wβ,sPs = Ps, and Ps+tW −1
β,s = e−βdPs+t,


Ps+tH(U)−1Ps


op =


Ps+tW −1
β,s(D†
−β,s)−1D−1
β,sWβ,sPs


op ≤
e−βd
(m −sinh β)2 .
Maximizing g(β) := βd + 2 ln(m −sinh β) (i.e., minimizing e−g(β), since g′′(β) = −2 m sinh β+1
(m−sinh β)2 < 0)
over β ∈[0, arcsinh(m)) gives g′(β) = d −
2 cosh β
m−sinh β = 0, i.e., dm −d sinh β = 2 cosh β. When
d = 0 or dm ≤2, g′(0) = d −2/m ≤0 so the maximum of g (minimum of e−g) occurs at β∗= 0
with Ψ(d, m) = 1/m2. When dm > 2, setting z := eβ > 1 turns dm −d
2(z −z−1) = z + z−1
into (d + 2)z2 −2dmz −(d −2) = 0, whose unique root in (1, m +
√
m2 + 1) is eβ∗(d,m) in (3).
Expanding (3) as d →∞at fixed m > 0 gives eβ∗= eµ(1 −2
d + O(d−2)) (µ := arcsinh(m)), whence
m −sinh β∗= 2 cosh µ
d
+ O(d−2) = Θ(d−1) and Ψ(d, m) = Θ(d2e−µd).
For part (3), using ∥Ps+tH−1Ps∥2
HS ≤∥Ps+tH−1Ps∥2
op Tr(Ps) ≤Ψ(d, m)2 NV
Nτ and summing over
s ∈ZNτ in (4) yields b∆U(1)A(t; U) ≤2m2Ψ(d, m)2.
□
3. Exact 1D SU(2) U(1)A Correlators, Sea-Quark Suppression, and Three-Regime
Chiral Restoration
Specialize now to D = 1 on an even antiperiodic temporal ring TNτ (Nτ ≥2 even) with gauge
group SU(2) and Nf ∈Z≥0 dynamical staggered flavors of bare mass m > 0. In temporal gauge with
Polyakov loop W ∼diag(eiθ, e−iθ) (θ ∈[0, π]), the Weyl-reduced SU(2) Haar weight is 2
π sin2 θ dθ
and det D1(eiθ) det D1(e−iθ) = 22(1−Nτ)(c+cos θ)2; following the standard 1D SU(2) reduced-flavor
convention [4, 9], define the Nf-flavor measure dµNf (θ) := INf (c)−1 2
π sin2 θ (c + cos θ)Nf dθ with
Ik(c) := 2
π
R π
0 sin2 θ (c + cos θ)k dθ (so Nf = 2 corresponds to one full unrooted staggered SU(2)
flavor). Set µ := arcsinh(m) > 0, c := cosh(Nτµ), s := sinh(Nτµ), and for even t ∈{0, 2, . . . , Nτ−2}
define
At := sinh(µ(Nτ −t)),
Bt := −sinh(µt),
Pt := A2
t + B2
t −2cAtBt,
Qt := 2AtBt.
(8)


EXACT BOUNDS FOR LATTICE QCD U(1)A CHIRAL SPLITTING
5
Denote the dynamical 1D SU(2) expectations by
∆U(1)A(t; m, Nτ, Nf) := ⟨b∆U(1)A(t)⟩Nf ,
χU(1)A(m; Nτ, Nf) :=
Nτ−1
X
t=0
∆U(1)A(t; m, Nτ, Nf).
Theorem 3.1 (Exact 1D SU(2) U(1)A Correlators, Sea-Quark Suppression, and Three-Regime
Chiral Restoration). For every even Nτ ≥2, every bare mass m > 0, and every Nf ∈Z≥0:
(1) Exact odd-t vanishing and all-Nf even-t representation: ∆U(1)A(t; m, Nτ, Nf) = 0
identically for every odd t ∈{1, 3, . . . , Nτ −1}. For every even t ∈{0, 2, . . . , Nτ −2},
∆U(1)A(t; m, Nτ, Nf) =
2
cosh2 µ · Pt INf−2(c) + Qt INf−1(c)
INf (c)
,
(9)
giving the explicit closed forms for Nf ∈{0, 1, 2}:
∆U(1)A(t; m, Nτ, 0) =
4
1 + m2
c
s −1

Pt + (c −s)Qt

,
∆U(1)A(t; m, Nτ, 1) =
2
1 + m2 · 2(c −s)Pt + Qt
c
,
∆U(1)A(t; m, Nτ, 2) = 2
sinh2(µ(Nτ −t)) + sinh2(µt)

(1 + m2)
c2 + 1
4

.
(10)
(2) Unconditional sea-quark suppression: For every m > 0, every even t ∈{0, 2, . . . , Nτ −
2}, and every Nf ∈Z≥0,
∆U(1)A(t; m, Nτ, Nf + 1) < ∆U(1)A(t; m, Nτ, Nf),
χU(1)A(m; Nτ, Nf + 1) < χU(1)A(m; Nτ, Nf).
(11)
(3) Sharp three-regime chiral restoration (m →0+):
• Quenched (Nf = 0, non-analytic linear):
For every even t, ∆U(1)A(t; m, Nτ, 0) =
4Nτm + O(m2) uniformly, and
χU(1)A(m; Nτ, 0) = 2N2
τ m + O(m2).
(12)
• One flavor (Nf = 1, quadratic with non-analytic cubic):
χU(1)A(m; Nτ, 1) = Nτ(5N2
τ + 4)
3
m2 −2N4
τ m3 + O(m4).
(13)
• Two or more flavors (Nf ≥2, real-analytic even-in-m restoration): Extending (9) by 0
at m = 0, χU(1)A(m; Nτ, Nf) is a real-analytic even function of m around m = 0, with
exact even-t and integrated chiral slopes
lim
m→0+
∆U(1)A(t; m, Nτ, Nf)
m2
=
2(Nf + 2)
(2Nf + 1)(2Nf −1)

(Nf + 1)N2
τ −2(2Nf −1) t(Nτ −t)

,
χU(1)A(m; Nτ, Nf) = Nτ(Nf + 2)
(Nf + 4)N2
τ + 4(2Nf −1)

3(2Nf + 1)(2Nf −1)
m2 + O(m4).
(14)
Proof. For a single U(1) eigenvalue z = eiθ, the antiperiodic 1D staggered Dirac matrix D1(z)
from (1) has diagonal entries m and skew-Hermitian hopping entries (D1)t,t+1 = + 1
2 (0 ≤t ≤
Nτ −2), (D1)Nτ−1,0 = −1
2z for Nτ ≥4 (and (D1)0,1 =
1
2(1 + z−1), (D1)1,0 = −1
2(1 + z) for
Nτ = 2).
Its exact inverse entry is g(t; z) = (D1(z)−1)t,0 =
At+Btz
cosh µ (c+cos θ), where for even t,
(At, Bt) = (sinh(µ(Nτ −t)), −sinh(µt)), and for odd t, (At, Bt) = (cosh(µ(Nτ −t)), + cosh(µt)).
Because G+ = mH−1 is ε-even and in D = 1 the site parity is ε(t) = (−1)t, (mH−1)t,0 = 0
identically for odd t while (mH−1)t,0 = g(t; z) for even t. By temporal translation invariance on


6
LLUÍS ERIKSSON
TNτ (every shift conjugates H−1 by a diagonal sign/unitary leaving |(H−1)s+t,s|2 invariant) and
θ ↔−θ symmetry of W ∼diag(eiθ, e−iθ),
b∆U(1)A(t; θ) = 2


(mH−1
1 (eiθ))t,0


2 = 2
A2
t + B2
t + 2AtBt cos θ

cosh2 µ (c + cos θ)2
=
2
cosh2 µ

Pt
(c + cos θ)2 +
Qt
c + cos θ

for even t (writing cos θ = (c + cos θ) −c), and 0 for odd t. Integrating against dµNf (θ) proves (9).
Substituting the exact Chebyshev/residue integrals I0(c) = 1, I1(c) = c, I2(c) = c2 + 1
4, I−1(c) =
2(c −s), and I−2(c) = 2( c
s −1) yields (10); at Nf = 2, PtI0(c) + QtI1(c) = (A2
t + B2
t −2cAtBt) +
2cAtBt = A2
t + B2
t cancels the cross-term identically.
For part (2), write x := c + cos θ > 0 and differentiate ht(x) := Pt
x2 + Qt
x :
h′
t(x) = −2Pt + Qtx
x3
= −2
A2
t + B2
t + (−AtBt)(c −cos θ)

x3
< 0
strictly for all θ ∈[0, π], m > 0, and even t, because At = sinh(µ(Nτ −t)) > 0, −Bt = sinh(µt) ≥0,
and c = cosh(Nτµ) > 1 ≥cos θ.
Since x = c + cos θ is non-constant on (0, π) and strictly
increasing in x while ht(x) is strictly decreasing in x, Chebyshev’s association inequality gives
ENf [x ht(x)] < ENf [x] ENf [ht(x)], i.e., ∆U(1)A(t; Nf + 1) < ∆U(1)A(t; Nf). Summing over even t
yields χU(1)A(Nf + 1) < χU(1)A(Nf).
For part (3), expand as m →0+: µ = m + O(m3), c = 1 + 1
2N2
τ m2 + O(m4), s = Nτm + O(m3),
At = (Nτ −t)m + O(m3), Bt = −tm + O(m3), Pt = N2
τ m2 + O(m4), and Qt = −2t(Nτ −
t)m2 + O(m4). At Nf = 0, c
s −1 =
1
Nτm −1 + O(m) gives ∆U(1)A(t; 0) = 4Nτm + O(m2) for
each of the Nτ/2 even slices, yielding (12). For Nf ≥1, substituting 1 + cos θ = 2 cos2(θ/2) into
Ik(1) = 2
π
R π
0 sin2 θ(1 + cos θ)k dθ = 2k+3
π B( 3
2, k + 3
2) yields the exact Beta ratios
INf−1(1)
INf (1)
= Nf + 2
2Nf + 1,
INf−2(1)
INf (1)
=
(Nf + 2)(Nf + 1)
(2Nf + 1)(2Nf −1).
Inserting these into (9) gives the first line of (14), and summing over t = 2k (k = 0, . . . , Nτ/2 −1)
via PNτ/2−1
k=0
(2k)(Nτ −2k) = Nτ(N2
τ −4)
12
gives the leading m2 coeﬀicient of (13) and (14). At Nf = 1,
I−1(c) = 2(c −s) = 2(1 −Nτm + O(m2)) introduces a single odd-in-m correction −2Nτm · 2Pt =
−4N3
τ m3 on each of the Nτ/2 even slices, summing to −2N4
τ m3 in (13). For Nf ≥2, INf−2(c),
INf−1(c), and INf (c) are all polynomials in c = cosh(Nτµ) (even and real-analytic in m, with
INf (1) > 0), so χU(1)A(m; Nτ, Nf) is even and real-analytic at m = 0, proving (14).
□
4. Exponentially Distance-Decaying 4D Bakry–Émery Concentration
Let Λ = TNx × TNy × TNz × TNτ (Nx, Ny, Nz, Nτ ≥4 even, V = NxNyNzNτ, |E| = 4V ), with
Wilson plaquette action SW (U) := β
N
P
□Re Tr(I −U□) (β ≥0, γ := β/N2), Nf ∈Z≥0 degenerate
flavors of bare mass m > 0, dynamical measure dµdyn(U) := Z−1e−SW (U)(det D(U))Nf dµH(U)
under the bi-invariant Hilbert–Schmidt metric ∥X∥2
HS = P
e∈E Tr(T 2
e ) (with left-invariant tan-
gent vectors Xe = iUeTe, Hermitian traceless Te ∈isu(N), Ue(τ) = UeeiτTe), and Bakry–Émery
curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
Here LSI(κ) denotes Entµdyn(f2) ≤2
κEµdyn∥∇f∥2
HS for all smooth f : SU(N)|E| →R.


EXACT BOUNDS FOR LATTICE QCD U(1)A CHIRAL SPLITTING
7
Theorem 4.1 (Exponentially Distance-Decaying 4D QCD Concentration for b∆U(1)A(t) and bχU(1)A).
Let Λ = TNx × TNy × TNz × TNτ (Nx, Ny, Nz, Nτ ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and
γ = β/N2 ≥0 satisfy κQCD > 0. Then µdyn satisfies LSI(κQCD), and for every t ∈ZNτ with
d := dNτ (t, 0) and Ψ(d, m) given by (3):
(1) Exponentially distance-decaying Riemannian gradient ceilings: For every U ∈
SU(N)|E|,


∇b∆U(1)A(t)


2
HS ≤32 Ψ(d, m)2
NV m2
,


∇bχU(1)A


2
HS ≤
32
NV m6 .
(15)
(2) Exponentially tightening variance ceilings and Herbst concentration: With µ :=
arcsinh(m) and cU(1)A(t) := Nm2κQCD
64 Ψ(d,m)2 , which scales jointly as Θ(N2d−4e2µd) as d →∞
(even Nτ ≥2d →∞) and N →∞(at fixed γ < 1/48, m, Nf, where κQCD = Θ(N)), for
every u > 0,
V Varµdyn
b∆U(1)A(t)

≤32 Ψ(d, m)2
Nm2κQCD
= Θ
d4e−2µd
N2

,
µdyn


b∆U(1)A(t) −Eb∆U(1)A(t)


 ≥u

≤2 e−cU(1)A(t) V u2,
(16)
and the integrated susceptibility bχU(1)A satisfies the same bounds with Ψ(d, m) replaced by
Ψ(0, m) = 1/m2.
Proof. On the even 4D torus (Nµ ≥4), RicSU(N)|E| = N
2 I, | Hess SW [X, X]| ≤24γN∥X∥2
HS, and
splitting G = mH−1−̸ DH−1 (using bare-mass chiral annihilation Tr(mH−1D′′) = 0, ∥G−∥op ≤
1
2m,
∥D′′∥1 ≤∥X∥2
HS, and ∥D′∥2
HS = 1
2∥X∥2
HS by block disjointness) gives | Hess(−ln det D)[X, X]| ≤
m+1
2m2 ∥X∥2
HS, establishing LSI(κQCD) via Bakry–Émery [2].
For part (1), differentiating b∆U(1)A(t; U) = 2m2
NV
P
s Tr(Ps+tH−1PsH−1) with δ(H−1) = −H−1(δH)H−1
and δH = (δD†)D + D†(δD), and defining Rt := PNτ−1
s=0
Ps+tH−1Ps, gives
δ b∆U(1)A(t) = −2m2
NV Tr
(Rt + R†
t)H−1(δH)H−1
= −4m2
NV Re Tr
H−1(Rt + R†
t)H−1D† δD

= −1
NV Re Tr
Mt δD

,
Mt := 4m2H−1(Rt + R†
t)G,
where we used H−1D† = G (since D is normal, H−1 = GG† and GG†D† = G). Because the source
slices {Ps} are pairwise orthogonal and the target slices {Ps+t} are pairwise orthogonal, the block-
permutation operator Rt satisfies ∥Rt∥op = maxs ∥Ps+tH−1Ps∥op ≤Ψ(d, m) by Theorem 2.1(2),
whence ∥Rt + R†
t∥op ≤2Ψ(d, m). Together with ∥H−1∥op ≤1/m2 and ∥G∥op ≤1/m, this yields
∥Mt∥op ≤
8 Ψ(d,m)
m
.
Since Nµ ≥4 ensures that all 2|E| = 8V ordered nearest-neighbor pairs
(x, x± ˆeµ) index pairwise disjoint N ×N blocks of Mt, summing the squared directional derivatives
over all links gives


∇b∆U(1)A(t)


2
HS ≤
1
2N2V 2 ∥Mt∥2
HS ≤
1
2NV ∥Mt∥2
op ≤32 Ψ(d, m)2
NV m2
.
For bχU(1)A = P
t b∆U(1)A(t), P
t Rt = H−1 is Hermitian with ∥H−1∥op ≤1/m2 = Ψ(0, m), yielding
∥∇bχU(1)A∥2
HS ≤32/(NV m6). Poincaré’s inequality and Herbst’s sub-Gaussian bound [8] under
LSI(κQCD) complete part (2).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_u1a_splitting.py in true
140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special functions


8
LLUÍS ERIKSSON
Table 1. Certified 140-digit exact 1D SU(2) (Nτ = 8) time-sliced U(1)A correla-
tors ∆U(1)A(t; m, 8, Nf) (Theorem 3.1) vs. the all-coupling two-propagator Combes–
Thomas ceiling 2m2Ψ(d, m)2 (Theorem 2.1), outward-rounded to 6 decimals.
m
t
Nf = 0
Nf = 1
Nf = 2
2m2Ψ(d, m)2
1/2
0
[1.599275, 1.599276]
[1.597826, 1.597827]
[1.596380, 1.596381]
[8.000000, 8.000000]
1/2
1
0 (exact)
0 (exact)
0 (exact)
[8.000000, 8.000000]
1/2
2
[0.236955, 0.236956]
[0.236124, 0.236125]
[0.235294, 0.235295]
[8.000000, 8.000000]
1/2
4
[0.066666, 0.066667]
[0.065911, 0.065912]
[0.065158, 0.065159]
[8.000000, 8.000000]
1
0
[0.999999, 1.000000]
[0.999997, 0.999998]
[0.999996, 0.999997]
[2.000000, 2.000000]
1
2
[0.029461, 0.029462]
[0.029460, 0.029461]
[0.029459, 0.029460]
[2.000000, 2.000000]
1
4
[0.001731, 0.001732]
[0.001730, 0.001731]
[0.001730, 0.001731]
[0.667698, 0.667699]
1/4
0
[1.846450, 1.846451]
[1.777332, 1.777333]
[1.712613, 1.712614]
[32.000000, 32.000000]
Table 2. Certified 140-digit exact 1D SU(2) (Nτ = 6) integrated U(1)A suscepti-
bility χU(1)A(m; 6, Nf) vs. the universal all-coupling ceiling 2/m2 (outward-rounded
to 6 decimals), showcasing strict sea-quark suppression χ(0) > χ(1) > χ(2) at every
m > 0 (strict separation holds at scale 1012 even for m = 2, 3 where the flavors agree
to 6 decimals).
m
Nf = 0
Nf = 1
Nf = 2
Universal 2/m2
1/20
[2.461282, 2.461283]
[0.632275, 0.632276]
[0.287824, 0.287825]
800.000000
1/5
[3.558941, 3.558942]
[2.816699, 2.816700]
[2.273676, 2.273677]
50.000000
1/2
[2.110144, 2.110145]
[2.088797, 2.088798]
[2.067692, 2.067693]
8.000000
1
[1.060480, 1.060481]
[1.060376, 1.060377]
[1.060272, 1.060273]
2.000000
2
[0.402492, 0.402493]
[0.402492, 0.402493]
[0.402492, 0.402493]
0.500000
3
[0.200277, 0.200278]
[0.200277, 0.200278]
[0.200277, 0.200278]
[0.222222, 0.222223]
and zero quadrature, outward-rounded at scale 1012 (archived in certs_u1a_splitting.json) and
formatted by exact integer arithmetic. The standalone zero-import Lean 4.36.0 file U1aSplittingCerts.lean
verifies all 22 scaled rows, exact odd-t zeros and strict sea-quark suppression in Table 1, strict sus-
ceptibility suppression across Table 2, the exact chiral slopes 368 (Nf = 1, Nτ = 6) and 608/5
(Nf = 2, Nτ = 6), and exact rational κQCD plus > 2.46 × 108× tightening at m = 3, d = 8 in
Table 3 across 7 theorems under lean with -DwarningAsError=true, 0 sorry, and 0 axioms. Four
independent pytest checks verify: (i) eqs. (4)–(7) on random 4D SU(3); (ii) 80,000-sample direct
Haar Monte Carlo on 1D SU(2) (Nτ = 8, Nf ∈{0, 1, 2}); (iii) the exponentially decaying 4D gra-
dient ceiling (15) on a 44 torus and by central finite differences on 4D SU(3); and (iv) independent
100-digit recomputation of all 22 JSON rows.
6. Scope, Limitations, and Outlook
We state the exact boundaries of our theorems:
(i) Chiral and continuum limits: Theorem 2.1 proves all-coupling U(1)A positivity bCπ(t; U) ≥
bCδ(t; U) and exponential decay at rate ≥2 arcsinh(m) for all m > 0 and β ≥0; however,
2 arcsinh(m) vanishes as m →0+ and does not determine whether limm→0+ limV →∞χU(1)A >
0 persists above Tc in 4D continuum QCD.
(ii) Reduced 1D SU(2) benchmark: Theorem 3.1 solves 1D SU(2) staggered QCD (no spatial
plaquettes or topological zero modes, using the standard Weyl weight sin2 θ (c + cos θ)Nf );
hence χU(1)A →0 as m →0+ at finite Nτ even at Nf = 0, 1, with the quenched vs.


EXACT BOUNDS FOR LATTICE QCD U(1)A CHIRAL SPLITTING
9
Table 3. Certified 140-digit exponentially distance-decaying 4D dynamical SU(N)
lattice QCD (Nf = 2, γ = 1/100) Bakry–Émery U(1)A concentration ceilings (Theo-
rem 4.1), outward-rounded (upper bounds rounded up, lower bounds rounded down),
where Gain := (1/m4)/Ψ(d, m)2 = cU(1)A(t)/cU(1)A(0).
N
m
d
κQCD (exact)
V Var(b∆U(1)A(t)) ≤
cU(1)A(t) ≥
Gain ≥
3
3
0
151/450 ≥0.335555
4.3606 × 10−2
1.1466 × 101
1.0000 × 100
3
3
2
151/450 ≥0.335555
5.6513 × 10−3
8.8476 × 101
7.7160 × 100
3
3
4
151/450 ≥0.335555
3.3493 × 10−5
1.4928 × 104
1.3019 × 103
3
3
6
151/450 ≥0.335555
9.1993 × 10−8
5.4352 × 106
4.7400 × 105
3
3
8
151/450 ≥0.335555
1.7679 × 10−10
2.8282 × 109
2.4665 × 108
3
4
4
187/400 = 0.467500
5.2442 × 10−7
9.5344 × 105
1.0622 × 104
4
3
6
134/225 ≥0.595555
3.8874 × 10−8
1.2862 × 107
4.7400 × 105
6
3
6
251/225 ≥1.115555
1.3836 × 10−8
3.6138 × 107
4.7400 × 105
m
χU(1)A(m)
0
0.3
0.6
0.9
1.2
1.5
0
1
2
3
4
Nf = 0 (O(m))
Nf = 1 (m2−2N 4
τ m3)
Nf = 2 (even O(m2))
(a) 1D SU(2) (Nτ = 6) χU(1)A(m)
d
log10(gain)
0
2
4
6
8
0
2
4
6
8
10
m = 4
m = 3
m = 2
(b) 4D Bakry–Émery gain (1/m4)/Ψ(d, m)2
Figure 1. Exact 1D SU(2) U(1)A restoration and 4D exponential concentration
gain.
(a) Integrated U(1)A susceptibility χU(1)A(m; 6, Nf) across Nf ∈{0, 1, 2}
(Theorem 3.1), displaying strict sea-quark suppression χ(0) > χ(1) > χ(2) at every
m > 0 and the three-regime chiral transition from linear O(m) (Nf = 0) to qua-
dratic O(m2) (Nf ≥1). (b) Exponential growth of log10((1/m4)/Ψ(d, m)2) across
temporal separations d ∈{0, 2, 4, 6, 8} for m ∈{2, 3, 4} (Theorem 4.1), reaching
> 2.46 × 108× at m = 3, d = 8.
dynamical distinction appearing through the non-analytic O(m) (Nf = 0) and −2N4
τ m3
(Nf = 1) singularities.
(iii) Strong-coupling heavy-quark LSI window: Theorem 4.1 requires κQCD > 0 (hence γ =
β/N2 < 1/48 and heavy quarks satisfying Nf m+1
2m2 < N( 1
2 −24γ)), outside the weak-coupling
4D continuum scaling regime.
(iv) Scope of formal Lean 4 verification: The standalone Lean 4.36.0 file U1aSplittingCerts.
lean verifies all 22 scaled benchmark rows, odd-t zeros, strict sea-quark suppression, chiral
slope identities, and exponential gains in Tables 1–3, while the analytic proofs of Theo-
rems 2.1–4.1 are established in Sections 2–4.
Within these rigorous boundaries, Theorems 2.1–4.1 establish configuration-wise U(1)A positivity
and two-propagator Combes–Thomas decay at arbitrary coupling, a complete 1D SU(2) three-
regime chiral restoration benchmark with unconditional sea-quark suppression, and exponentially
distance-decaying 4D Bakry–Émery concentration ceilings for lattice QCD.


10
LLUÍS ERIKSSON
References
[1] Sinya Aoki, Hidenori Fukaya, and Yusuke Taniguchi. Chiral symmetry restoration, eigenvalue density of Dirac
operator and axial U(1) anomaly at finite temperature. Physical Review D, 86(11):114512, 2012.
[2] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX, volume
1123 of Lecture Notes in Mathematics, pages 177–206. Springer, 1985.
[3] A. Bazavov, T. Bhattacharya, M. I. Buchoff, M. Cheng, N. H. Christ, H.-T. Ding, R. Gupta, P. Hegde, C. Jung,
F. Karsch, Z. Lin, R. D. Mawhinney, S. Mukherjee, P. Petreczky, R. A. Soltz, P. M. Vranas, and H. Yin. Chiral
transition and U(1)A symmetry restoration from lattice QCD using domain wall fermions. Physical Review D,
86(9):094503, 2012.
[4] N. Bilić and K. Demeterfi. One-dimensional QCD with finite chemical potential. Physics Letters B, 212(1):83–87,
1988.
[5] S. Chandrasekharan and N. Mehta. Effects of the anomaly on the two-flavor QCD chiral phase transition. Physical
Review Letters, 82(11):2248–2251, 1999.
[6] J.-M. Combes and L. Thomas. Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger operators.
Communications in Mathematical Physics, 34(4):251–270, 1973.
[7] John Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[8] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, 2001.
[9] L. Ravagli and J. J. M. Verbaarschot. QCD in one dimension at nonzero chemical potential. Physical Review D,
76(5):054506, 2007.
[10] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science
