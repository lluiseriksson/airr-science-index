# Exact Non-Perturbative Bounds for Lattice QCD N-Quark Baryon Correlators: All-Coupling Weingarten-Combes-Thomas Floors, Exact All-N 1D SU(N) Schur-Orthogonality Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/](https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/ARR-2026-17MXMXEDK194N8QB-v1.pdf](https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/ARR-2026-17MXMXEDK194N8QB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-17MXMXEDK194N8QB` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice QCD baryon correlator, Weingarten nucleon-pion inequality, Combes-Thomas exponential decay, Schur orthogonality exterior powers, fermionic midpoint zero, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.28/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731231](https://doi.org/10.5281/zenodo.24731231) · **ARK:** [ark:/77985/a1arr202617mxmxedk194n8qb.v1](https://n2t.net/ark:/77985/a1arr202617mxmxedk194n8qb.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD N-Quark Baryon Correlators: All-Coupling Weingarten-Combes-Thomas Floors, Exact All-N 1D SU(N) Schur-Orthogonality Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-17MXMXEDK194N8QB (v1). https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/ https://doi.org/10.5281/zenodo.24731231

```bibtex
@article{arr_2026_17mxmxedk194n8qb,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD N-Quark Baryon Correlators: All-Coupling Weingarten-Combes-Thomas Floors, Exact All-N 1D SU(N) Schur-Orthogonality Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-17MXMXEDK194N8QB (v1)},
  url     = {https://airr.science/papers/ARR-2026-17MXMXEDK194N8QB/},
  doi     = {10.5281/zenodo.24731231},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the local color-singlet N-quark staggered baryon (nucleon for N = 3) correlator C_B(t; U) in SU(N) lattice QCD (N >= 2, m > 0). First, on any finite even D-dimensional torus (D >= 1) at arbitrary gauge coupling beta >= 0, combining AM-GM / ell_{N/2} <= ell_1 monotonicity with Combes-Thomas exponential resolvent weighting along the temporal axis proves the pointwise fixed-source Weingarten inequality |C_B^{(x)}(t; U)| <= C_{PP}^{(x)}(t; U)^{N/2} and the unconditional, Jensen-free dynamical-expectation hierarchy |<C_B(t)>| <= Phi(d, m)^{N-2} <C_{PP}(t)> <= Phi(d, m)^N, establishing both all-coupling mass floors M_B >= M_pi + (N-2) arcsinh(m) and M_B >= N arcsinh(m). Second, in 1D SU(N) staggered QCD with N_f = 1 dynamical flavor on any even antiperiodic ring of length N_tau >= 2, exact fermion-determinant cancellation and Schur orthogonality on the exterior powers Lambda^k C^N yield the closed form C_B(t; m, N_tau, N, 1) = (2^N / cosh^N mu) (A_t^N + B_t^N) / (sinh((N+1)N_tau mu)/sinh(N_tau mu) + 2) for every N >= 2, proving exact N_tau -> infinity saturation M_B = N arcsinh(m), exact fermionic-vs.-bosonic midpoint dichotomy (C_B(N_tau/2) = 0 identically for odd N and 4 | N_tau vs. strictly positive otherwise), and the exact rational chiral odd-t plateau 2^{N+1}/(N+3). Third, in 4D dynamical SU(N) lattice QCD (kappa_QCD > 0, even N_mu >= 4), Jacobi's determinant variation, a sharp cyclic adjugate Hilbert-Schmidt inequality ||adj(A)||_HS^2 <= ||A||_op^{2N-4} ||A||_HS^2, and Combes-Thomas slice norms prove ||nabla C_B(t)||_HS^2 <= N Phi(d, m)^{2N-2} / (2 V m^4), yielding variance ceilings Theta(d^{2N-2} e^{-2(N-1) arcsinh(m) d}/V) and Herbst rates Theta(d^{-(2N-2)} e^{2(N-1) arcsinh(m) d}) (> 2.46e8x tightening for SU(3) nucleons at m = 3, d = 4). All 22 benchmark rows are certified at 140-digit precision and formally verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD N-QUARK
BARYON CORRELATORS: ALL-COUPLING
WEINGARTEN–COMBES–THOMAS FLOORS, EXACT ALL-N 1D SU(N)
SCHUR-ORTHOGONALITY SOLUTIONS, AND EXPONENTIALLY
DISTANCE-DECAYING 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the lo-
cal color-singlet N-quark staggered baryon (nucleon for N = 3) correlator bCB(t; U) in SU(N)
lattice QCD (N ≥2, bare quark mass m > 0).
First, on any finite even D-dimensional torus
(D ≥1) at arbitrary gauge coupling β ≥0, combining AM–GM / ℓN/2 ≤ℓ1 monotonicity with
Combes–Thomas exponential resolvent weighting along the temporal axis proves the pointwise
fixed-source Weingarten inequality | bC(x)
B (t; U)| ≤bC(x)
P P (t; U)N/2 and the unconditional, Jensen-
free dynamical-expectation hierarchy |⟨bCB(t)⟩| ≤Φ(dNτ (t, 0), m)N−2⟨bCP P (t)⟩≤Φ(dNτ (t, 0), m)N,
where Φ(d, m) = Θ(d e−arcsinh(m) d) has an exact closed-form algebraic optimizer eα∗(d,m); this es-
tablishes both all-coupling mass floors MB ≥Mπ + (N −2) arcsinh(m) and MB ≥N arcsinh(m)
(in SU(3), MN ≥Mπ + arcsinh(m) and MN ≥3 arcsinh(m)). Second, in 1D SU(N) staggered
QCD with Nf = 1 dynamical flavor on any even antiperiodic ring of length Nτ ≥2, exact cancel-
lation of the fermion determinant against the baryon denominator followed by Schur orthogonality
on the fundamental exterior representations ΛkCN yields the closed form CB(t; m, Nτ, N, Nf =
1) =
2N
coshN µ
AN
t +BN
t
sinh((N+1)Nτ µ)/ sinh(Nτ µ)+2 for every N ≥2, proving exact Nτ →∞saturation
MB = N arcsinh(m), exact fermionic-vs.-bosonic midpoint dichotomy (CB(Nτ/2) ≡0 for odd
N and 4 | Nτ versus strict positivity for even N or Nτ ≡2 (mod 4)), and the exact rational chi-
ral odd-t plateau 2N+1/(N + 3). Third, in 4D dynamical SU(N) lattice QCD (κQCD > 0, even
Nµ ≥4), combining Jacobi’s determinant variation, a sharp cyclic adjugate Hilbert–Schmidt in-
equality ∥adj(A)∥2
HS ≤∥A∥2N−4
op
∥A∥2
HS, and Combes–Thomas slice norms proves ∥∇bCB(t)∥2
HS ≤
N Φ(d,m)2N−2
2V m4
, yielding exponentially distance-decaying variance ceilings Θ(d2N−2e−2(N−1)µd/V )
and Herbst rates Θ(d−(2N−2)e2(N−1)µd) (µ := arcsinh(m), > 2.46 × 108× tightening for SU(3) nu-
cleons at m = 3, d = 4). All 22 discrete benchmark rows are certified at true 140-digit interval
precision and formally verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
Understanding the non-perturbative relation between baryon (nucleon) and meson (pion) cor-
relators is a cornerstone of lattice QCD [10, 6, 9, 11, 5]. In Weingarten’s classic argument [9], a
configuration-wise Hölder/AM–GM bound dominates the three-quark nucleon propagator by the
3/2-power of the pseudoscalar pion propagator; yet in dynamical gauge averages, the nonlinear-
ity u 7→uN/2 (N ≥3) runs opposite to Jensen’s inequality when passing expectations inside the
power, so obtaining unconditional dynamical-expectation mass floors directly from configuration-
wise bounds requires an additional uniform-in-U operator bound. Likewise, exact analytical baryon
benchmarks for general color number N ≥2 and rigorous 4D dynamical variance/concentration
bounds that capture the exponential suppression of N-quark fluctuations with temporal separation
d = dNτ (t, 0) have remained scarce without perturbative or cluster expansions.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems for
the local color-singlet N-quark staggered baryon correlator bCB(t; U) in SU(N) lattice QCD (N ≥2,
m > 0):
(1) All-coupling Weingarten and Combes–Thomas baryon–pion hierarchy (Theo-
rem 2.1): On any finite even D-dimensional torus (D ≥1) at arbitrary coupling β ≥
0, AM–GM and ℓN/2 ≤ℓ1 monotonicity give the exact fixed-source Weingarten bound
| bC(x)
B (t; U)| ≤bC(x)
PP (t; U)N/2, while Combes–Thomas exponential temporal weighting [3] re-
places (N −2) propagator factors by the deterministic ceiling Φ(d, m)N−2, yielding the
Jensen-free dynamical-expectation hierarchy |⟨bCB(t)⟩| ≤Φ(d, m)N−2⟨bCPP (t)⟩≤Φ(d, m)N
and hence MB ≥Mπ +(N −2) arcsinh(m) and MB ≥N arcsinh(m) for all N ≥2 (in SU(3):
MN ≥Mπ + arcsinh(m) and MN ≥3 arcsinh(m)).
(2) Exact all-N 1D SU(N) Nf = 1 Schur-orthogonality baryon correlator (Theo-
rem 3.1): On any even antiperiodic 1D SU(N) staggered ring [2, 8], exact determinant
cancellation and Schur orthogonality on the exterior powers ΛkCN [4] yield an explicit
closed-form correlator for every N ≥2, saturating MB = N arcsinh(m) as Nτ →∞, prov-
ing an exact fermionic-vs.-bosonic midpoint zero dichotomy at t = Nτ/2 for 4 | Nτ (odd
N vanishes identically, even N stays strictly positive), and identifying the exact rational
chiral odd-t plateau 2N+1/(N + 3).
(3) Exponentially distance-decaying 4D Jacobi-adjugate Bakry–Émery concentra-
tion (Theorem 4.2): Inside the 4D dynamical Bakry–Émery logarithmic Sobolev window
κQCD > 0 [1, 7] (even Nµ ≥4), Jacobi’s determinant variation, a sharp cyclic adjugate
Hilbert–Schmidt bound ∥adj(A)∥2
HS ≤∥A∥2N−4
op
∥A∥2
HS, and Combes–Thomas slice norms
prove ∥∇bCB(t)∥2
HS ≤N Φ(d,m)2N−2
2V m4
, yielding variance ceilings Θ(d2N−2e−2(N−1)µd/V ) and
Herbst rates Θ(d−(2N−2)e2(N−1)µd) (µ := arcsinh(m)) that tighten over the separation-
uniform bound by > 2.46 × 108× for SU(3) nucleons at m = 3, d = 4.
All 22 discrete benchmark rows (Tables 1–3) are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, no black-box special functions, no quadrature), cross-checked by
four independent pytest tests, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Weingarten and Combes–Thomas Baryon Bounds
Let Λ = QD
µ=1 TNµ (D ≥1, all Nµ ≥2 even, Nτ := ND, V = |Λ|, |E| = DV ) with periodic
spatial boundary conditions (µ < D) and antiperiodic (APBC: σx,D = −1 on xD = Nτ −1, +1
otherwise) or periodic (PBC: σx,D ≡+1) temporal boundary conditions along xD ∈ZNτ . For
U = {Ux,µ} ∈SU(N)|E| (N ≥2) and bare mass m > 0, the Kogut–Susskind staggered Dirac
operator D(U) = mI +̸ D(U) acts on CNV by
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
µ=1 xµ satisfy̸ D† = −̸ D, ε̸ Dε = −̸ D, and
D(U)†D(U) = m2I −̸ D(U)2 ⪰m2I, whence G(U) := D(U)−1 obeys ∥G(U)∥op ≤1/m.
De-
note by G(y, x; U) ∈CN×N the color block connecting source x ∈Λ to sink y ∈Λ, and by Ps
(s ∈ZNτ ) the orthogonal projector onto the time slice {x ∈Λ : xD = s} (so rank(Ps) = NV/Nτ).


EXACT BOUNDS FOR LATTICE QCD BARYON CORRELATORS
3
For the local color-singlet N-quark staggered baryon operator (built from N degenerate staggered
flavors contracted with εa1···aN ), the point-to-point baryon and pseudoscalar (pion) correlators are
CB(y, x; U) := det
N×N G(y, x; U),
CPP (y, x; U) := 1
N ∥G(y, x; U)∥2
HS = 1
N Tr
G(y, x; U)†G(y, x; U)

≥0.
(2)
Under an SU(N) gauge transformation g : Λ →SU(N), G(y, x; U g) = g(y)G(y, x; U)g(x)†, so
det g(y) = det g(x)† = 1 renders CB(y, x; U) manifestly gauge-invariant. For any time separation
t ∈{0, 1, . . . , Nτ −1} and source x ∈Λ, define the fixed-source zero-spatial-momentum correlators
and the spacetime-averaged correlators by
bC(x)
B (t; U) :=
X
y:yD−xD≡t
det G(y, x; U),
bC(x)
PP (t; U) :=
X
y:yD−xD≡t
CPP (y, x; U),
bCB(t; U) := 1
V
X
x∈Λ
σB(xD, t) Re bC(x)
B (t; U),
bCPP (t; U) :=
1
NV
Nτ−1
X
s=0
∥Ps+tG(U)Ps∥2
HS,
(3)
noting that bCPP (t; U) =
1
V
P
x∈Λ bC(x)
PP (t; U) identically, and where σB(xD, t) := (−1)N·1xD+t≥Nτ
under temporal APBC (and σB ≡+1 under temporal PBC) unwraps the boundary sign flip across
xD = Nτ −1 →0 so that temporal translation invariance holds site-by-site for odd N as well as
even N.
Let dNτ (t, 0) := min(t, Nτ −t) be the geodesic distance on TNτ , and for d ∈Z≥0 and m > 0
define the Combes–Thomas envelope
Φ(d, m) :=







1
m,
d = 0 or dm ≤1,
e−α∗(d,m) d
m −sinh α∗(d, m),
dm > 1,
eα∗(d,m) := dm +
p
d2(m2 + 1) −1
d + 1
. (4)
Theorem 2.1 (All-Coupling Weingarten and Combes–Thomas Baryon–Pion Hierarchy). Let D ≥
1, N ≥2, m > 0, and Nµ ≥2 even (µ = 1, . . . , D). For every gauge configuration U ∈SU(N)|E|,
every x ∈Λ, and every t ∈{0, . . . , Nτ −1} with d := dNτ (t, 0):
(1) Pointwise and fixed-source Weingarten inequalities:


det G(y, x; U)


 ≤CPP (y, x; U)N/2,


 bC(x)
B (t; U)


 ≤bC(x)
PP (t; U)N/2.
(5)
(2) All-coupling Combes–Thomas slice ceiling: For every s ∈ZNτ ,


Ps+tG(U)Ps


op ≤Φ(d, m),
(6)
where Φ(d, m) = inf0≤α<arcsinh(m)
e−αd
m−sinh α satisfies limd→∞1
d ln Φ(d, m) = −arcsinh(m)
and Φ(d, m) = Θ(d e−arcsinh(m) d) as d →∞at fixed m > 0.
(3) Configuration-wise and Jensen-free dynamical-expectation baryon–pion hierar-
chy:


 bCB(t; U)


 ≤Φ(d, m)N−2 bCPP (t; U) ≤Φ(d, m)N.
(7)
Consequently, for any positive gauge probability measure ⟨·⟩(at arbitrary coupling β ≥0
and flavor count Nf ∈Z≥0),


⟨bCB(t)⟩


 ≤Φ(d, m)N−2 ⟨bCPP (t)⟩≤Φ(d, m)N,
(8)
which implies both universal all-coupling mass floors (whenever the thermodynamic decay
rates MB, Mπ exist):
MB ≥Mπ + (N −2) arcsinh(m)
and
MB ≥N arcsinh(m).
(9)


4
LLUÍS ERIKSSON
Proof. For part (1), let σ1 ≥σ2 ≥· · · ≥σN ≥0 be the singular values of A := G(y, x; U) ∈CN×N.
By AM–GM on σ2
1, . . . , σ2
N,
| det A| =


N
Y
j=1
σ2
j


1/2
≤

1
N
N
X
j=1
σ2
j


N/2
= CPP (y, x; U)N/2.
Since N ≥2 gives N/2 ≥1, the ℓN/2 ≤ℓ1 monotonicity inequality P
y aN/2
y
≤(P
y ay)N/2 (ay ≥0)
yields | bC(x)
B (t; U)| ≤P
y:yD−xD≡t CPP (y, x; U)N/2 ≤bC(x)
PP (t; U)N/2.
For part (2), fix s ∈ZNτ and α ∈[0, arcsinh(m)), and define the positive diagonal Combes–
Thomas weight (Wα,sψ)x := eαdNτ (xD,s)ψx on CNV and tilted operator Dα,s := Wα,sD(U)W −1
α,s.
Spatial hopping terms (µ < D) commute with Wα,s and remain skew-Hermitian, while each tem-
poral hop changes dNτ (xD, s) by ∆∈{−1, 0, +1}. Writing e±α∆= cosh(α∆) ± sinh(α∆), the
cosh(α∆) pieces remain skew-Hermitian whereas the sinh(α∆) pieces form a Hermitian perturba-
tion of operator norm at most sinh α (since for each x there are at most two temporal neighbors,
each weighted by 1
2| sinh(α∆)| ≤1
2 sinh α). Thus Re(Dα,s) = 1
2(Dα,s+D†
α,s) ⪰(m−sinh α)I, which
implies ∥D−1
α,s∥op ≤(m −sinh α)−1. Since Wα,sPs = Ps and Ps+tW −1
α,s = e−αdPs+t,


Ps+tG(U)Ps


op =


Ps+tW −1
α,sD−1
α,sWα,sPs


op ≤
e−αd
m −sinh α.
Maximizing f(α) := αd + ln(m −sinh α) (equivalently minimizing e−f(α) =
e−αd
m−sinh α, since f′′(α) =
−m sinh α+1
(m−sinh α)2 < 0) over α ∈[0, arcsinh(m)) gives f′(α) = d −
cosh α
m−sinh α = 0, i.e., dm −d sinh α =
cosh α. When d = 0 or dm ≤1, f′(0) = d −1/m ≤0 so the maximum of f (minimum of e−f) is
attained at α∗= 0 with Φ(d, m) = 1/m. When dm > 1, writing z := eα > 1 turns dm−d
2(z−z−1) =
1
2(z + z−1) into (d + 1)z2 −2dmz −(d −1) = 0, whose unique root in (1, m +
√
m2 + 1) is eα∗(d,m)
in (4). Expanding (4) as d →∞at fixed m > 0 gives eα∗= d(m+cosh µ)+O(d−1)
d+1
= eµ1−1
d +O(d−2)

(µ := arcsinh(m)), whence m −sinh α∗= cosh µ
d
+ O(d−2) = Θ(d−1) and Φ(d, m) = Θ(d e−µd).
For part (3), for any A = G(y, x; U) with yD −xD ≡t, AM–GM and
1
N
PN
j=1 σ2
j ≤σ2
1 = ∥A∥2
op
give
| det A| ≤

1
N
N
X
j=1
σ2
j


N−2
2 
1
N
N
X
j=1
σ2
j

≤∥A∥N−2
op
CPP (y, x; U).
(10)
Because G(y, x; U) is an N × N sub-block of PxD+tG(U)PxD, part (2) gives ∥G(y, x; U)∥op ≤
Φ(d, m).
Averaging (10) over all x ∈Λ and y with yD −xD ≡t (using |σB(xD, t)| = 1)
proves | bCB(t; U)| ≤Φ(d, m)N−2 bCPP (t; U). Moreover, bCPP (t; U) =
1
NV
PNτ−1
s=0
Tr(PsG†Ps+tGPs) ≤
1
NV
PNτ−1
s=0
∥Ps+tGPs∥2
op Tr(Ps) ≤
1
NV ·Nτ ·Φ(d, m)2 · NV
Nτ = Φ(d, m)2, proving (7). Because Φ(d, m)
is deterministic (independent of U), taking ⟨·⟩yields (8) without any Jensen obstruction, and taking
−limt→∞1
t ln(·) yields (9).
□
Remark 2.2 (Avoiding the Jensen obstruction in dynamical QCD). For N ≥3, applying expectation
directly to (5) gives ⟨| bC(x)
B (t)|⟩≤⟨bC(x)
PP (t)N/2⟩, which cannot be bounded above by ⟨bC(x)
PP (t)⟩N/2
because u 7→uN/2 is convex. By contrast, pulling out the deterministic Combes–Thomas factor
Φ(d, m)N−2 in (10) keeps the gauge expectation purely linear in bCPP (t) and establishes MB ≥
Mπ + (N −2) arcsinh(m) unconditionally for all β ≥0 and all Nf ≥0.
3. Exact All-N 1D SU(N) Nf = 1 Schur-Orthogonality Baryon Correlator
We now specialize to D = 1 on an even antiperiodic temporal ring TNτ (Nτ ≥2 even) with
gauge group SU(N) (N ≥2) and Nf = 1 dynamical staggered quark of mass m > 0. In temporal


EXACT BOUNDS FOR LATTICE QCD BARYON CORRELATORS
5
gauge U0 = · · · = UNτ−2 = IN, UNτ−1 = W ∈SU(N) (with APBC twist −W on the last link
Nτ −1 →0), the dynamical expectation is
CB(t; m, Nτ, N, Nf = 1) :=
R
SU(N) det G(t, 0; W) det D(W) dU
R
SU(N) det D(W) dU
=

 bCB(t)

Nf=1,
where the second equality holds identically because the APBC sign σB(s, t) = (−1)N·1s+t≥Nτ in (3)
restores exact translation invariance across all s ∈ZNτ and charge-conjugation invariance W 7→W
of the Haar measure and det D(W) makes ⟨det G(t, 0; W)⟩Nf=1 real. Set µ := arcsinh(m) > 0,
c := cosh(Nτµ), and for t ∈{0, 1, . . . , Nτ −1} define
(At, Bt) :=
(sinh(µ(Nτ −t)), −sinh(µt)

,
t even,
cosh(µ(Nτ −t)), + cosh(µt)

,
t odd.
(11)
Theorem 3.1 (Exact All-N 1D SU(N) Nf = 1 Baryon Correlator, Saturation, and Parity Di-
chotomy). For every N ≥2, every even Nτ ≥2, every bare mass m > 0, and every t ∈
{0, 1, . . . , Nτ −1}:
(1) Exact Schur-orthogonality closed form:
CB(t; m, Nτ, N, Nf = 1) =
2N
coshN µ
AN
t + BN
t
sinh((N + 1)Nτµ)
sinh(Nτµ)
+ 2
.
(12)
(2) Reflection parity and exact fermionic-vs.-bosonic midpoint dichotomy: For every
1 ≤t ≤Nτ −1, CB(Nτ −t; m, Nτ, N, Nf = 1) = (−1)N(t+1)CB(t; m, Nτ, N, Nf = 1). At
the temporal midpoint t = Nτ/2:
• If 4 | Nτ (so Nτ/2 is even), then
CB
 Nτ
2 ; m, Nτ, N, Nf = 1

(
= 0
identically for all m > 0,
if N is odd (fermionic baryons),
> 0
strictly for all m > 0,
if N is even (bosonic baryons).
(13)
• If Nτ ≡2 (mod 4) (so Nτ/2 is odd), then CB(Nτ/2; m, Nτ, N, Nf = 1) > 0 strictly for
every N ≥2 and m > 0.
(3) Exact Nτ →∞saturation of the N arcsinh(m) floor: For every fixed t ≥0 and m > 0,
lim
Nτ→∞CB(t; m, Nτ, N, Nf = 1) = e−N arcsinh(m) t
(1 + m2)N/2 ,
(14)
so MB(m, N) = N arcsinh(m) saturates (9) identically for every N ≥2.
(4) Exact rational chiral odd-t plateau and even-t vanishing (m →0+): For every
N ≥2 and even Nτ ≥2,
lim
m→0+ CB(t; m, Nτ, N, Nf = 1) = 2N+1
N + 3
(t odd),
CB(t; m, Nτ, N, Nf = 1) =
2N
N + 3
(Nτ −t)N + (−t)N
mN + O(mN+2)
(t even).
(15)
Proof. Diagonalize W = V diag(z1, . . . , zN)V † with za = eiθa and QN
a=1 za = 1. For a single U(1)
eigenvalue z = eiθ, the Nτ × Nτ antiperiodic staggered Dirac matrix D1(z) from (1) has diagonal
entries (D1)t,t = m and skew-Hermitian hopping part with (D1)t,t+1 = + 1
2 (0 ≤t ≤Nτ −2)
and (D1)Nτ−1,0 = −1
2z for Nτ ≥4 (for Nτ = 2, the forward and wrap-around hops add on the


6
LLUÍS ERIKSSON
same off-diagonal pair, giving (D1)0,1 = 1
2(1 + z−1) and (D1)1,0 = −1
2(1 + z)). Its eigenvalues are
m + i sin (2k+1)π+θ
Nτ
(k = 0, . . . , Nτ −1), whose product equals [2, 8]
det D1(z) = 21−Nτ cosh(Nτµ) + cos θ

= 21−Nτ (c + cos θ),
so det D(W) = QN
a=1 det D1(za) = 2N(1−Nτ) QN
a=1(c + cos θa) > 0.
To obtain the exact Green function entry g(t; z) := (D1(z)−1)t,0 for 0 ≤t ≤Nτ −1, check the
linear recurrence (D1(z)g)t = δt,0 directly: setting
g(t; z) :=
At + Btz
cosh µ (c + cos θ),
using m = sinh µ, the hyperbolic addition identities sinh µ sinh(µu)+ 1
2(cosh(µ(u−1))−cosh(µ(u+
1))) = 0 (even t ≥2) and sinh µ cosh(µu)+ 1
2(sinh(µ(u −1)) −sinh(µ(u +1))) = 0 (odd t ≤Nτ −3)
verify (D1g)t = 0 for all 1 ≤t ≤Nτ −2; at t = Nτ −1 (odd), ANτ−1 = cosh µ, BNτ−1 =
cosh(µ(Nτ −1)), ANτ−2 = sinh(2µ), BNτ−2 = −sinh(µ(Nτ −2)), A0 = sinh(Nτµ), B0 = 0, whence
m(ANτ−1 + BNτ−1z) −1
2z(A0 + B0z) −1
2(ANτ−2 + BNτ−2z) = 0
identically; and at t = 0,
mA0+ 1
2(A1+B1z)+ 1
2z−1(ANτ−1+BNτ−1z) = cosh µ
cosh(Nτµ)+ 1
2(z+z−1)

= cosh µ (c+cos θ),
confirming (D1g)0 = 1.
Taking the color determinant yields
det G(t, 0; W) =
N
Y
a=1
g(t; za) =
QN
a=1(At + Btza)
coshN µ QN
a=1(c + cos θa)
.
Multiplying by det D(W) cancels QN
a=1(c + cos θa) identically!
Expanding QN
a=1(At + Btza) =
PN
k=0 AN−k
t
Bk
t ek(W), where ek(W) := Tr(ΛkW) is the character of the k-th fundamental exterior
representation ΛkCN of SU(N) [4], note that Λ1CN, . . . , ΛN−1CN are pairwise non-isomorphic
nontrivial irreducible representations of SU(N) whereas e0(W) = 1 and eN(W) = det W = 1 are
both the trivial character. By Schur orthogonality,
R
SU(N) ek(W) dU = δk,0+δk,N, so the numerator
Haar integral equals AN
t +BN
t
coshN µ .
For the denominator Z(N)
1
(c) :=
R
SU(N)
QN
a=1(c+cos θa) dU, set r := e−Nτµ ∈(0, 1), so c+cos θa =
1
2r(1 + rza)(1 + rz−1
a ) and
N
Y
a=1
(c + cos θa) =
1
(2r)N


N
X
j=0
rjej(W)


 N
X
k=0
rkek(W)
!
.
Applying Schur orthogonality again—remembering that e0 = eN = 1 yields (1+rN)2 = 1+2rN+r2N
while 1 ≤j, k ≤N −1 contribute PN−1
k=1 r2k—gives
Z(N)
1
(c) =
1
(2r)N
 N
X
k=0
r2k + 2rN
!
= 1
2N
 N
X
k=0
e(N−2k)Nτµ + 2
!
= 1
2N
sinh((N + 1)Nτµ)
sinh(Nτµ)
+ 2

.
Dividing the numerator by Z(N)
1
(c) proves (12).
Parts (2)–(4) follow directly from (11)–(12). For 1 ≤t ≤Nτ −1, even t gives (ANτ−t, BNτ−t) =
(−Bt, −At) and CB(Nτ −t) = (−1)NCB(t), whereas odd t gives (ANτ−t, BNτ−t) = (Bt, At) and
CB(Nτ −t) = CB(t); setting t = Nτ/2 yields (13). For fixed t ≥0 as Nτ →∞, At = 1
2eµ(Nτ−t)(1 +
O(e−2µNτ )), Bt = O(eµt), and the denominator equals eNNτµ(1+O(e−2Nτµ)), yielding (14). Finally,


EXACT BOUNDS FOR LATTICE QCD BARYON CORRELATORS
7
as m →0+, µ = m+O(m3), cosh µ = 1+O(m2), the denominator approaches (N +3)+O(m2), and
(At, Bt) →(1, 1) for odd t while (At, Bt) = ((Nτ −t)m, −tm) + O(m3) for even t, proving (15).
□
Remark 3.2 (Physical origin of the fermionic midpoint zero). Under temporal reflection t 7→Nτ −t
on an antiperiodic ring with 4 | Nτ, the reflection factor is (−1)N(t+1) = ((−1)N)t+1. At the even
midpoint t = Nτ/2 (so t + 1 is odd), an odd-N baryon (fermion) has (−1)N(t+1) = (−1)N = −1,
forcing CB(Nτ/2) = −CB(Nτ/2) = 0 identically, whereas an even-N baryon (bosonic diquark for
SU(2), tetraquark for SU(4), etc.) has (−1)N(t+1) = +1 and remains strictly positive for all m > 0.
4. Exponentially Distance-Decaying 4D Jacobi-Adjugate Bakry–Émery
Concentration
Let Λ = TNx × TNy × TNz × TNτ (Nx, Ny, Nz, Nτ ≥4 even, V = NxNyNzNτ, |E| = 4V ),
with Wilson plaquette action SW (U) := β
N
P
□Re Tr(I −U□) (β ≥0, γ := β/N2) and Nf ∈Z≥0
degenerate flavors of bare mass m > 0.
Define the dynamical 4D QCD measure dµdyn(U) :=
Z−1e−SW (U)(det D(U))Nf dµH(U) on SU(N)|E| equipped with the product bi-invariant Hilbert–
Schmidt Riemannian metric ∥X∥2
HS = P
e∈E Tr(T 2
e ) (Xe = iUeTe, Te ∈isu(N)), and the Bakry–
Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
Here LSI(κ) denotes the logarithmic Sobolev inequality Entµdyn(f2) ≤2
κEµdyn∥∇f∥2
HS for all smooth
f : SU(N)|E| →R.
Lemma 4.1 (Sharp Cyclic Adjugate Hilbert–Schmidt Inequality). For every N ≥2 and every
complex N × N matrix A ∈CN×N,


adj(A)


2
HS ≤∥A∥2N−4
op
∥A∥2
HS,
(16)
with equality whenever A = c Q for a scalar c ≥0 and unitary Q ∈U(N).
Proof. Let σ1 ≥σ2 ≥· · · ≥σN ≥0 be the singular values of A. From the SVD A = U1ΣU †
2, the
adjugate satisfies adj(A) = det(U1U †
2) U2 adj(Σ)U †
1, so the singular values of adj(A) are Q
j̸=k σj
(k = 1, . . . , N). For each k ∈{1, . . . , N}, let k′ := (k mod N) + 1̸ = k; then σ2
k′ is one of the N −1
factors in Q
j̸=k σ2
j , while the remaining N −2 factors are each at most σ2
1 = ∥A∥2
op. Summing over
k = 1, . . . , N gives


adj(A)


2
HS =
N
X
k=1
Y
j̸=k
σ2
j ≤σ2N−4
1
N
X
k=1
σ2
k′ = ∥A∥2N−4
op
∥A∥2
HS.
□
Theorem 4.2 (Exponentially Distance-Decaying 4D QCD Concentration for bCB(t)). Let Λ =
TNx × TNy × TNz × TNτ (Nx, Ny, Nz, Nτ ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0
satisfy κQCD > 0. Then µdyn satisfies LSI(κQCD), and for every t ∈{0, . . . , Nτ −1} with d :=
dNτ (t, 0) and Φ(d, m) given by (4):
(1) Exponentially distance-decaying Riemannian gradient ceiling:
For every U ∈
SU(N)|E|,


∇bCB(t)


2
HS ≤N Φ(d, m)2N−2
2V m4
.
(17)
(2) Exponentially tightening variance ceiling and Herbst concentration: With µ :=
arcsinh(m) and cB(t) :=
m4κQCD
N Φ(d,m)2N−2 , which scales as Θ
d−(2N−2)e2(N−1)µd
as d →∞


8
LLUÍS ERIKSSON
(with even Nτ ≥2d →∞at fixed N, m, γ, Nf), for every u > 0,
V Varµdyn
 bCB(t)

≤N Φ(d, m)2N−2
2m4κQCD
= Θ

d2N−2e−2(N−1)µd
,
µdyn


 bCB(t) −E bCB(t)


 ≥u

≤2 e−cB(t) V u2.
(18)
Proof. On the even 4D torus with Nµ ≥4, RicSU(N)|E| = N
2 I, | Hess SW [X, X]| ≤24γN∥X∥2
HS,
and splitting G = mH−1 −̸ DH−1 (H := D†D, bare-mass chiral annihilation Tr(mH−1D′′) =
0, ∦ DH−1∥op ≤
1
2m, ∥D′′∥1 ≤∥X∥2
HS, and ∥D′∥2
HS =
1
2∥X∥2
HS by block disjointness) gives
| Hess(−ln det D)[X, X]| ≤m+1
2m2 ∥X∥2
HS, establishing LSI(κQCD) via Bakry–Émery [1].
For part (1), by Jacobi’s formula δ(det A) = Tr(adj(A) δA) and δG = −G(δD)G,
δ bCB(t; U) = −1
V Re Tr
MB(t; U) δD(U)

,
MB(t; U) := G(U) B(t; U) G(U),
where B(t; U) ∈CNV ×NV has N × N color blocks B(t; U)x,y := σB(xD, t) adj(G(y, x; U)) when
yD −xD ≡t (mod Nτ) and 0 otherwise. Along an orthonormal Hermitian basis {Ta} of isu(N)
at link e = (x, µ) (x′ = x + ˆeµ), ∂e,a bCB(t) = −ηµ(x)σx,µ
2V
Tr(KeTa) with Ke :=
i
2(Ze −Z†
e) and
Ze := Mx′,xUe + U †
eMx,x′. Using ∥Ke∥2
HS ≤∥Ze∥2
HS ≤2(∥Mx′,x∥2
HS + ∥Mx,x′∥2
HS) and summing over
all e ∈E—where Nµ ≥4 guarantees that all 2|E| = 8V ordered nearest-neighbor pairs (x, x ± ˆeµ)
index pairwise disjoint N × N blocks of MB(t; U)—yields


∇bCB(t)


2
HS ≤
1
2V 2


MB(t; U)


2
HS ≤
1
2V 2 ∥G(U)∥4
op


B(t; U)


2
HS ≤
1
2V 2m4


B(t; U)


2
HS.
Applying Lemma 4.1 and Theorem 2.1(2) (∥G(y, x; U)∥op ≤Φ(d, m) and |σB| = 1) to each nonzero
block of B(t; U) yields


B(t; U)


2
HS =
X
x∈Λ
X
y:yD−xD≡t


adj(G(y, x; U))


2
HS ≤Φ(d, m)2N−4
Nτ−1
X
s=0


Ps+tG(U)Ps


2
HS
≤Φ(d, m)2N−4
Nτ−1
X
s=0


Ps+tG(U)Ps


2
op Tr(Ps) ≤Φ(d, m)2N−4 · Nτ · Φ(d, m)2 · NV
Nτ
= NV Φ(d, m)2N−2.
Substituting this into the gradient inequality proves (17). Poincaré’s inequality and Herbst’s sub-
Gaussian concentration bound [7] under LSI(κQCD) then yield (18).
□
Remark 4.3 (Exponential (N −1)-quark amplification of concentration tightening). At d = 0,
Φ(0, m) = 1/m gives the separation-uniform ceiling N/(2V m2N+2). For every d ≥1 with dm > 1,
the gain factor
1/m2N−2
Φ(d,m)2N−2 grows exponentially at rate 2(N −1)µ as Θ(d−(2N−2)e2(N−1)µd) (µ :=
arcsinh(m))—squared for SU(3) nucleons (2N −2 = 4) and raised to the tenth power for SU(6)
baryons (2N−2 = 10) relative to Φ(d, m)—yielding > 2.46×108× tightening at N = 3, m = 3, d = 4
and > 6.11 × 107× already at N = 6, m = 3, d = 2 (Table 3).
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_baryon_correlator.py
in true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero quadrature: square roots use verified interval Newton iterations, arcsinh(1) uses
argument-reduced interval Taylor logarithms with explicit remainder bounds, and the 1D denomi-
nator sinh((N+1)Nτµ)
sinh(Nτµ)
+ 2 is summed directly as PN
k=0 e(N−2k)Nτµ + 2. Every benchmark is outward-
rounded to integer scale 1012 (archived in certs_baryon_correlator.json) and formatted by


EXACT BOUNDS FOR LATTICE QCD BARYON CORRELATORS
9
Table 1. Certified 140-digit exact 1D SU(N) Nf = 1 baryon correlators on Nτ = 8
(Theorem 3.1) vs. the all-coupling SU(3) Combes–Thomas ceiling Φ(d, m)3 (Theo-
rem 2.1), outward-rounded to 6 decimals. Note the exact fermionic nucleon midpoint
zero CB(4) ≡0 for SU(3) versus strict positivity for bosonic SU(2) and SU(4) (at
m = 1, t = 4, CSU(4)
B
∈[3.741 × 10−7, 3.742 × 10−7]).
m
t
CSU(2)
B
(t)
CSU(3)
B
(t)
CSU(4)
B
(t)
Φ(d, m)3
1/2
0
[0.798190, 0.798191]
[0.714232, 0.714233]
[0.638551, 0.638552]
[8.000000, 8.000000]
1/2
1
[0.307692, 0.307693]
[0.169515, 0.169516]
[0.093779, 0.093780]
[8.000000, 8.000000]
1/2
2
[0.117647, 0.117648]
[0.039409, 0.039410]
[0.013451, 0.013452]
[8.000000, 8.000000]
1/2
3
[0.052488, 0.052489]
[0.010257, 0.010258]
[0.002104, 0.002105]
[6.064365, 6.064366]
1/2
4
[0.032579, 0.032580]
0 (exact)
[0.000531, 0.000532]
[3.280503, 3.280504]
1
0
[0.499998, 0.499999]
[0.353552, 0.353553]
[0.249999, 0.250000]
[1.000000, 1.000000]
1
2
[0.014729, 0.014730]
[0.001785, 0.001786]
[0.000216, 0.000217]
[0.439200, 0.439201]
1
4
[0.000865, 0.000866]
0 (exact)
[0.000000, 0.000001]
[0.014691, 0.014692]
Table 2. Certified 140-digit all-N SU(N) baryon invariants (Theorem 3.1): ex-
act saturated mass floor MB(m = 1) = N arcsinh(1), exact rational chiral odd-t
plateau 2N+1/(N + 3), and Nτ = 8, m = 1/2 midpoint CB(4) showcasing the exact
fermionic/bosonic dichotomy (at N = 8, CB(4) ∈[1.415 × 10−7, 1.416 × 10−7]).
N
Statistics
MB(1) = N arcsinh(1)
Chiral odd-t plateau
CB(4; 1
2, 8, N, 1)
2
Bosonic
[1.762747, 1.762748]
8/5 = 1.600000
[0.032579, 0.032580]
3
Fermionic
[2.644120, 2.644121]
8/3 ∈[2.666666, 2.666667]
0 (exact)
4
Bosonic
[3.525494, 3.525495]
32/7 ∈[4.571428, 4.571429]
[0.000531, 0.000532]
5
Fermionic
[4.406867, 4.406868]
8/1 = 8.000000
0 (exact)
6
Bosonic
[5.288241, 5.288242]
128/9 ∈[14.222222, 14.222223]
[0.000008, 0.000009]
8
Bosonic
[7.050988, 7.050989]
512/11 ∈[46.545454, 46.545455]
[0.000000, 0.000001]
exact integer arithmetic (avoiding floating-point rounding) to outward-rounded decimal/scientific
intervals in Tables 1–3.
The standalone zero-import Lean 4.36.0 file BaryonCorrelatorCerts.lean formally verifies all
22 scaled rows, domination of every SU(3) nucleon correlator by Φ(d, m)3 in Table 1, exact midpoint
zeros for odd N ∈{3, 5} versus strict positivity for even N ∈{2, 4, 6, 8} and exact rational chiral
plateaus 2N+1/(N + 3) in Table 2, and exact rational κQCD positivity plus > 2.46 × 108× (N =
3, d = 4) and > 6.11 × 107× (N = 6, d = 2) tightening in Table 3 across 7 theorems under lean
-DwarningAsError=true with 0 sorry and 0 axioms.
Four independent pytest checks verify:
(i) the pointwise/fixed-source Weingarten inequalities (5) and Combes–Thomas hierarchy (7) on
random 4D SU(3); (ii) single-configuration 1D SU(3) matrix inversion (agreement < 10−12) and
60,000-sample direct Haar Monte Carlo for SU(2), SU(3), SU(4) on Nτ = 8; (iii) the exponentially
decaying 4D gradient ceiling (17) on a 44 torus and by central finite differences on 4D SU(3); and
(iv) independent 100-digit recomputation of all 22 JSON rows.
6. Scope, Limitations, and Outlook
We delineate the exact boundaries of our theorems:
(i) Chiral and continuum limits: The all-coupling Combes–Thomas floors MB ≥Mπ + (N −
2) arcsinh(m) and MB ≥N arcsinh(m) in Theorem 2.1 hold at arbitrary coupling β ≥0


10
LLUÍS ERIKSSON
Table 3. Certified 140-digit exponentially distance-decaying 4D dynamical SU(N)
lattice QCD (Nf = 2, γ = 1/100) Bakry–Émery baryon concentration ceilings
(Theorem 4.2), outward-rounded (upper bounds rounded up, lower bounds rounded
down).
N
m
d
κQCD (exact)
V Var( bCB(t)) ≤
cB(t) ≥
Gain ≥
3
3
0
151/450 ≥0.335555
6.8133 × 10−4
7.3385 × 102
1.0000 × 100
3
3
1
151/450 ≥0.335555
8.8301 × 10−5
5.6624 × 103
7.7160 × 100
3
3
2
151/450 ≥0.335555
5.2333 × 10−7
9.5543 × 105
1.3019 × 103
3
3
3
151/450 ≥0.335555
1.4374 × 10−9
3.4785 × 108
4.7400 × 105
3
3
4
151/450 ≥0.335555
2.7623 × 10−12
1.8100 × 1011
2.4665 × 108
3
4
2
187/400 = 0.467500
4.6092 × 10−9
1.0848 × 108
1.0622 × 104
4
3
2
134/225 ≥0.595555
1.2107 × 10−9
4.1300 × 108
4.6976 × 104
6
3
2
251/225 ≥1.115555
9.1932 × 10−15
5.4388 × 1013
6.1160 × 107
t
log10 CB(t)
0
1
2
3
4
−3
−2
−1
0
1
CSU(3)
B
(4) = 0
Φ(d, 1
2 )3
SU(2)
SU(3)
SU(4)
(a) 1D Nτ = 8, m = 1/2, Nf = 1 vs. Φ(d, 1
2)3
N
MB(1), log2(plateau)
2
3
4
5
6
7
8
0
2
4
6
8
MB(1) = N arcsinh(1)
log2(2N+1/(N + 3))
(b) All-N mass floor & chiral odd-t plateau
Figure 1. Exact 1D SU(N) Nf = 1 baryon correlators and all-N invariants (The-
orem 3.1).
(a) Decay of log10 CB(t; 1/2, 8, N, 1) across t ∈{0, . . . , 4} for SU(2),
SU(3), and SU(4), strictly dominated by the all-coupling Combes–Thomas ceiling
Φ(d, 1/2)3 (Theorem 2.1), with the exact fermionic midpoint zero CSU(3)
B
(4) = 0.
(b) Linear all-N saturation MB(1) = N arcsinh(1) alongside log2(2N+1/(N +3)) for
the exact rational chiral odd-t plateau across N ∈{2, . . . , 8}.
and bare mass m > 0, but vanish linearly in m as m →0+; they do not establish a non-zero
chiral-limit nucleon mass gap MN(0) > 0 in 4D continuum QCD.
(ii) Dimensionality and flavor count of the exact solution: Theorem 3.1 solves 1D SU(N)
staggered QCD with Nf = 1 (no spatial plaquettes, where exact cancellation of Q
a(c +
cos θa) reduces the numerator to a pure Haar polynomial); extending closed forms to Nf ≥2
involves higher symmetric/antisymmetric SU(N) character overlaps.
(iii) Strong-coupling heavy-quark LSI window: Theorem 4.2 requires κQCD > 0 (hence γ =
β/N2 < 1/48 and m large enough that Nf m+1
2m2 < N( 1
2 −24γ)), well outside the weak-
coupling 4D continuum scaling regime.
(iv) Scope of formal Lean 4 verification: The standalone Lean 4.36.0 file BaryonCorrelator
Certs.lean formally verifies the 22 discrete scaled benchmark rows, domination, exact
midpoint zeros, rational plateaus, and exponential gains in Tables 1–3, while the analytic
proofs of Theorems 2.1–4.2 are established mathematically in Sections 2–4.


EXACT BOUNDS FOR LATTICE QCD BARYON CORRELATORS
11
Within these rigorous boundaries, Theorems 2.1–4.2 provide cluster-expansion-free all-coupling
baryon–pion mass inequalities, an exact all-N SU(N) fermionic-vs.-bosonic baryon benchmark, and
exponentially distance-decaying 4D Bakry–Émery concentration ceilings for lattice QCD.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX, volume
1123 of Lecture Notes in Mathematics, pages 177–206. Springer, 1985.
[2] N. Bilić and K. Demeterfi. One-dimensional QCD with finite chemical potential. Physics Letters B, 212(1):83–87,
1988.
[3] J.-M. Combes and L. Thomas. Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger operators.
Communications in Mathematical Physics, 34(4):251–270, 1973.
[4] William Fulton and Joe Harris. Representation Theory:
A First Course, volume 129 of Graduate Texts in
Mathematics. Springer, 1991.
[5] H. Kluberg-Stern, A. Morel, O. Napoly, and B. Petersson. Flavours of Lagrangian Susskind fermions. Nuclear
Physics B, 220(4):447–470, 1983.
[6] John Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[7] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, 2001.
[8] L. Ravagli and J. J. M. Verbaarschot. QCD in one dimension at nonzero chemical potential. Physical Review D,
76(5):054506, 2007.
[9] Don Weingarten. Mass inequalities for QCD. Physical Review Letters, 51(20):1830–1833, 1983.
[10] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
[11] Edward Witten. Some inequalities among hadron masses. Physical Review Letters, 51(26):2351–2354, 1983.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science
