# Exact Non-Perturbative Bounds for Lattice QCD Chiral-Condensate Susceptibilities and U(1)_A Chiral-Partner Splitting: All-Coupling Spectral Envelopes, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Volume-Independent 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/](https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/ARR-2026-7ZG0RHJRM685QS75-v1.pdf](https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/ARR-2026-7ZG0RHJRM685QS75-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7ZG0RHJRM685QS75` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** chiral condensate susceptibility, U(1)_A chiral-partner splitting, disconnected chiral susceptibility, staggered axial Ward identity, 1D SU(3) lattice QCD, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.15/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731274](https://doi.org/10.5281/zenodo.24731274) · **ARK:** [ark:/77985/a1arr20267zg0rhjrm685qs75.v1](https://n2t.net/ark:/77985/a1arr20267zg0rhjrm685qs75.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Chiral-Condensate Susceptibilities and U(1)_A Chiral-Partner Splitting: All-Coupling Spectral Envelopes, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Volume-Independent 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-7ZG0RHJRM685QS75 (v1). https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/ https://doi.org/10.5281/zenodo.24731274

```bibtex
@article{arr_2026_7zg0rhjrm685qs75,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Chiral-Condensate Susceptibilities and U(1)_A Chiral-Partner Splitting: All-Coupling Spectral Envelopes, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Volume-Independent 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7ZG0RHJRM685QS75 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/},
  doi     = {10.5281/zenodo.24731274},
}
```

## Abstract

We prove three cluster-expansion-free, non-perturbative theorems governing the chiral-condensate susceptibility triad (chi_pi, chi_delta, chi_sigma), the disconnected susceptibility chi_disc:= N V Var(Sigma), and the U(1)_A chiral-partner splitting Delta_{pi-delta}:= chi_pi - chi_delta in SU(N) staggered lattice QCD (N >= 2, bare quark mass m > 0). First, on any finite D-dimensional periodic torus with even side lengths (D >= 1) at arbitrary beta >= 0 and N_f >= 0, spectral decomposition of H(U) = D(U)^dag D(U) >= m^2 I proves the exact axial Ward identity chi_pi = <Sigma>/m, the sharp two-sided U(1)_A envelope 2<Sigma>^2 <= 2<Sigma^2> <= Delta_{pi-delta} <= 2 chi_pi <= 2/m^2, and the universal connected window -1/m^2 <= -chi_pi <= chi_delta <= min(1/(8 m^2), chi_pi - 2<Sigma>^2) with chi_sigma = chi_delta + N_f chi_disc >= chi_delta. Second, in 1D SU(2) and SU(3) N_f = 2 staggered QCD on an antiperiodic ring of even length N_tau >= 2, determinant cancellation yields purely rational algebraic closed forms for all six observables (zero series, zero quadrature), proving four-degree leading-power cancellation in chi_disc ~ 4 N_tau / (N(N-1)(m^2+1)) e^{-2 N_tau arcsinh(m)} and exact rational chiral limits 2/3 N_tau (SU(2)) vs 56/69 N_tau (SU(3)). Third, in 4D Bakry-Emery QCD (kappa_QCD > 0), epsilon-chiral annihilation sharpens the gradient ceiling by 64/27x to ||grad_HS Sigma||_HS^2 <= 27/(128 N V m^4), proving spacetime-volume-independent chi_disc <= 27/(128 kappa_QCD m^4) (O(1/(N m^4)) large-N factorization), chi_sigma <= 1/(8 m^2) + 27 N_f/(128 kappa_QCD m^4), and Herbst concentration with rate c_Sigma = 64 kappa_QCD m^4 / 27. All 24 benchmark rows are certified at 140-digit algebraic precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD
CHIRAL-CONDENSATE SUSCEPTIBILITIES AND U(1)A CHIRAL-PARTNER
SPLITTING: ALL-COUPLING SPECTRAL ENVELOPES, EXACT 1D SU(2)
AND SU(3) Nf = 2 ALGEBRAIC SOLUTIONS, AND VOLUME-INDEPENDENT
4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, non-perturbative theorems governing the chiral-
condensate susceptibility triad (χπ, χδ, χσ), the disconnected susceptibility χdisc := NV Var(Σ),
and the U(1)A chiral-partner splitting ∆π−δ := χπ −χδ in SU(N) staggered lattice QCD (N ≥2,
bare quark mass m > 0). First, on any finite D-dimensional periodic torus with even side lengths
(D ≥1) at arbitrary gauge coupling β ≥0 and arbitrary sea-flavor count Nf ≥0, spectral decom-
position of H(U) := D(U)†D(U) ⪰m2I establishes the exact axial Ward identity χπ = ⟨Σ⟩/m,
the universal two-sided U(1)A spectral envelope 2⟨Σ⟩2 ≤2⟨Σ2⟩≤∆π−δ ≤2χπ ≤2/m2 (imme-
diately forcing lim infm→0+ lim infV →∞∆π−δ ≥2Σ2
0 > 0 whenever spontaneous chiral symmetry
breaking gives limm→0+ limV →∞⟨Σ⟩= Σ0 > 0), and the sharp all-coupling connected-susceptibility
window −1/m2 ≤−χπ ≤χδ ≤min(1/(8m2), χπ −2⟨Σ⟩2) together with χσ = χδ + Nfχdisc ≥χδ.
Second, in 1D SU(2) and SU(3) staggered QCD with Nf = 2 dynamical flavors on an antiperi-
odic ring of even length Nτ ≥2, exact determinant cancellation yields purely rational alge-
braic closed forms for all six observables (⟨Σ⟩, χπ, χδ, ∆π−δ, χdisc, χσ) (zero series, zero quadra-
ture, zero special functions), proving strict disconnected positivity χdisc > 0, four-degree polyno-
mial cancellation yielding exponential thermodynamic decay χdisc = O(Nτe−2Nτ arcsinh(m)), and
exact rational chiral limits limm→0+ χπ = limm→0+ χδ = limm→0+ χσ =
2
3Nτ (SU(2)) vs.
56
69Nτ
(SU(3)) with limm→0+ χdisc/m2 =
4
63N 3
τ (SU(2)) vs.
337
1587N 3
τ (SU(3)).
Third, on the 4D torus
T3
Ns × TNτ (Ns, Nτ ≥4 even) inside the Bakry–Émery window κQCD > 0, ϵ-chiral annihilation in
d
dsΣ =
2m
NV Tr(DhopH−2D′) yields the sharpened uniform gradient ceiling ∥∇HSΣ∥2
HS ≤
27
128NV m4
(improving on naive ∥D−2∥HS ≤
√
NV /m2 bounds by 64/27 ≈2.37×), proving the spacetime-
volume-independent disconnected ceiling χdisc ≤
27
128κQCDm4 (scaling as O(1/(Nm4)) at large N),
the total scalar ceiling χσ ≤
1
8m2 +
27Nf
128κQCDm4 , and Herbst concentration with rate cΣ =
64κQCDm4
27
.
All 24 benchmark rows (Tables 1–3) are certified at true 140-digit algebraic interval precision,
cross-checked by four independent pytest tests, and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
The chiral condensate ⟨Σ⟩=
1
NV ⟨Tr D−1⟩and its mass derivative χσ = ∂⟨Σ⟩
∂m = χδ + Nfχdisc are
the fundamental probes of spontaneous chiral symmetry breaking and thermal chiral restoration
in lattice QCD [3, 5]. Closely intertwined is the axial U(1)A anomaly, monitored on the lattice
by the isovector pseudoscalar-minus-scalar susceptibility difference ∆π−δ := χπ −χδ, which tests
whether U(1)A symmetry remains effectively broken across the chiral crossover [1]. While exten-
sive Monte Carlo studies map (χπ, χδ, χdisc, χσ) near Tc, rigorous cluster-expansion-free inequalities
constraining the full susceptibility triad at arbitrary coupling, exact Nf = 2 algebraic closed forms
for disconnected vs. connected chiral susceptibilities, and spacetime-volume-independent 4D con-
centration ceilings for Σ and χdisc remain sparsely documented in certified form.
In this paper we establish three non-perturbative, cluster-expansion-free theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling spectral envelopes for (χπ, χδ, ∆π−δ, χσ) (Theorem 2.1): On any D-
dimensional periodic torus with even side lengths (D ≥1, N ≥2, m > 0, arbitrary β ≥0
and Nf ≥0), spectral analysis of H(U) = D(U)†D(U) ⪰m2I yields the exact Ward
identity χπ = ⟨Σ⟩/m, the sharp U(1)A envelope 2⟨Σ⟩2 ≤2⟨Σ2⟩≤∆π−δ ≤2χπ ≤2/m2, and
the universal connected-susceptibility window −1/m2 ≤−χπ ≤χδ ≤min(1/(8m2), χπ −
2⟨Σ⟩2).
(2) Exact purely algebraic 1D SU(2) and SU(3) Nf = 2 closed forms (Theorem 3.1):
In 1D Nf = 2 staggered QCD on an antiperiodic ring of even length Nτ ≥2 [4], fermion-
determinant cancellation reduces all six observables (⟨Σ⟩, χπ, χδ, ∆π−δ, χdisc, χσ) to exact
rational functions of (m, c, S) (zero series, zero quadrature), proving four-degree leading-
power cancellation in χdisc = O(Nτe−2Nτ arcsinh(m)) and exact rational chiral limits 2
3Nτ
(SU(2)) vs. 56
69Nτ (SU(3)).
(3) Sharpened ϵ-chiral 4D Bakry–Émery concentration and large-N factorization
(Theorem 4.1): On T3
Ns × TNτ (Ns, Nτ ≥4 even) inside the logarithmic Sobolev window
κQCD > 0 [2, 6], ϵ-chiral annihilation proves ∥∇HSΣ∥2
HS ≤
27
128NV m4 , yielding the volume-
independent disconnected ceiling χdisc ≤
27
128κQCDm4 (O(1/(Nm4)) large-N factorization),
the total scalar ceiling χσ ≤
1
8m2 +
27Nf
128κQCDm4 , and Herbst concentration with rate cΣ =
64κQCDm4
27
.
All 24 benchmark rows (Tables 1–3) are certified in true 140-digit purely algebraic interval
arithmetic (mp.mp.dps = mp.iv.dps = 140, zero special functions, zero quadrature), cross-checked
by four independent pytest tests, and verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Spectral Envelopes for Chiral Susceptibilities and U(1)A
Splitting
Let Λ = TD−1
Ns
× TNτ (D ≥1, even side lengths Ns, Nτ ≥2, volume V = ND−1
s
Nτ).
For
link configurations U ∈SU(N)|E| (N ≥2) and bare quark mass m > 0, define the standard
D-dimensional antiperiodic staggered Dirac operator D(U) := mI + Dhop(U) on CNV , where
Dhop(U)ψ

(x) := 1
2
D
X
µ=1
ηµ(x)

σ+
µ (x)Uµ(x)ψ(x + ˆµ) −σ−
µ (x)Uµ(x −ˆµ)†ψ(x −ˆµ)

,
with Kogut–Susskind phases ηµ(x) := (−1)
∑
ν<µ xν ∈{±1} and antiperiodic temporal boundary
signs σ±
µ (x) = −1 when µ = D and the link wraps across the temporal boundary (+1 other-
wise).
Then Dhop(U)† = −Dhop(U) anti-commutes with the site-parity involution (ϵψ)(x) :=
(−1)
∑D
µ=1 xµψ(x), whence ϵD(U)ϵ = D(U)†, H(U) := D(U)†D(U) = m2I −Dhop(U)2 ⪰m2I is
strictly positive definite, and det D(U) > 0. Under the dynamical staggered QCD measure with
Wilson action SW (U) := β P
p∈P(1 −1
N Re Tr Up) (β ≥0, Nf ∈Z≥0 degenerate flavors),
dµdyn(U) :=
1
Z(m) e−SW (U)det D(U)
Nf dµH(U),
(1)
define the per-configuration observables and ensemble susceptibilities by
Σ(U) :=
1
NV Tr
D(U)−1
,
χπ(U) :=
1
NV Tr
H(U)−1
,
χδ(U) := −1
NV Tr
D(U)−2
,
∆π−δ(U) := χπ(U) −χδ(U),
χdisc := NV Varµdyn(Σ),
χσ := ∂⟨Σ⟩
∂m .
(2)


EXACT BOUNDS FOR LATTICE QCD CHIRAL SUSCEPTIBILITIES AND U(1)A SPLITTING
3
Here χπ := ⟨χπ(U)⟩is the Goldstone pion susceptibility (since
1
NV
P
x,y ∥G(y, x)∥2
HS =
1
NV Tr(D−1†D−1) =
1
NV Tr(H−1)), χδ := ⟨χδ(U)⟩is the connected (isovector scalar a0/δ) chiral susceptibility, and
∆π−δ := ⟨∆π−δ(U)⟩= χπ −χδ is the U(1)A chiral-partner splitting.
Theorem 2.1 (All-Coupling Chiral Ward Identity, U(1)A Envelope, and Connected Window). For
every D ≥1, every periodic torus Λ with even side lengths, every N ≥2, every m > 0, every β ≥0,
every Nf ∈Z≥0, and every gauge configuration U ∈SU(N)|E|:
(1) Pointwise axial Ward identity and U(1)A positivity:
Σ(U) = m χπ(U) ∈

0, 1
m

,
∆π−δ(U) = 2m2
NV Tr
H(U)−2
> 0,
(3)
and χσ = χδ + Nf χdisc ≥χδ.
(2) Sharp two-sided U(1)A spectral envelope:
2 Σ(U)2 ≤∆π−δ(U) ≤2 χπ(U) ≤2
m2 ,
2 ⟨Σ⟩2 ≤2 ⟨Σ2⟩≤∆π−δ ≤2⟨Σ⟩
m
≤2
m2 .
(4)
In particular, along any thermodynamic limit with spontaneous chiral symmetry breaking
(limm→0+ limV →∞⟨Σ⟩= Σ0 > 0), we have lim infm→0+ lim infV →∞∆π−δ ≥2Σ2
0 > 0.
(3) Universal connected-susceptibility window:
−1
m2 ≤−χπ(U) ≤χδ(U) ≤min
 1
8m2 , χπ(U) −2 Σ(U)2

,
(5)
and hence −1
m2 ≤−χπ ≤χδ ≤min
1
8m2 , χπ −2⟨Σ⟩2
. Moreover, if m > D (heavy quarks
exceeding ∥Dhop(U)∥op ≤D), then χδ(U) < 0 strictly for every U.
Proof. Because A := −iDhop(U) is Hermitian and anti-commutes with ϵ, its spectrum {λj}NV
j=1 ⊂
[−D, D] is symmetric about 0 (each λ paired with −λ), while D(U) = mI + iA has eigenvalues
{m + iλj} and H(U) = m2I + A2 has eigenvalues µj := m2 + λ2
j ≥m2. Pairing ±λj (or using
ϵDhopϵ = −Dhop =⇒Tr(DhopH−1) = 0) gives
Σ(U) =
1
NV
NV
X
j=1
m −iλj
m2 + λ2
j
=
m
NV
NV
X
j=1
1
µj
= m χπ(U) ∈

0, 1
m

.
Similarly, pairing ±λj in D(U)−2 yields
χδ(U) = −1
NV
NV
X
j=1
m2 −λ2
j
(m2 + λ2
j)2 =
1
NV
NV
X
j=1
 
1
µj
−2m2
µ2
j
!
= χπ(U) −2m2
NV Tr
H(U)−2
,
proving (3). Differentiating ⟨Σ⟩=
1
NfNV
∂
∂m ln Z(m) for Nf ≥1 (or directly
∂
∂mΣ(U) = −1
NV Tr(D−2) =
χδ(U) for Nf = 0) yields χσ = ⟨∂Σ
∂m⟩+ NfNV Var(Σ) = χδ + Nfχdisc ≥χδ.
For part (2), Cauchy–Schwarz on {µ−1
j }NV
j=1 gives
1
NV
P
j µ−2
j
≥( 1
NV
P
j µ−1
j )2 = χπ(U)2 =
Σ(U)2/m2, so ∆π−δ(U) = 2m2
NV
P
j µ−2
j
≥2 Σ(U)2. Conversely, µj ≥m2
=⇒
2m2
µ2
j
≤
2
µj ≤
2
m2 ,
giving ∆π−δ(U) ≤2χπ(U) ≤2/m2. Taking expectations and using Jensen’s inequality ⟨Σ2⟩≥⟨Σ⟩2
proves (4).
For part (3), on µ ≥m2 the function f(µ) := 1
µ −2m2
µ2
satisfies f′(µ) = 4m2−µ
µ3
, so f attains its
unique global maximum at µ = 4m2 with f(4m2) =
1
8m2 , while f(µ) ≥−1
µ ≥−1
m2 (since λ2
j ≥0).
Averaging over j = 1, . . . , NV and combining with χδ(U) = χπ(U) −∆π−δ(U) ≤χπ(U) −2Σ(U)2


4
LLUÍS ERIKSSON
proves (5). Finally, since each site connects to 2D neighbors with hopping weight 1
2, ∥Dhop(U)∥op ≤
D; if m > D, then λ2
j ≤D2 < m2 for all j, so χδ(U) < 0 strictly.
□
3. Exact Algebraic 1D SU(2) and SU(3) Nf = 2 Solutions
In 1D SU(N) staggered lattice QCD (D = 1, N ∈{2, 3}, Nf = 2) on an antiperiodic ring TNτ
of even length Nτ ≥2 [4], gauge-fixing reduces the path integral to a single Haar integral over the
Polyakov loop W ∈SU(N) with eigenvalues {eiθa}N
a=1:
det D1(W) = 2−N(Nτ−1)
N
Y
a=1
(c + cos θa),
Σ(W) =
S
N cosh µ
N
X
a=1
1
c + cos θa
,
(6)
where µ := arcsinh(m), cosh µ =
√
m2 + 1, c := cosh(Nτµ), and S := sinh(Nτµ) (all purely
algebraic functions of m via eµ = m +
√
m2 + 1). Define the exact Weyl partition polynomials
ZN(c) :=
R
SU(N)
QN
a=1(c + cos θa)2 dµH(W) and disconnected variance numerators Pdisc,N(c):
Z2(c) = c4 + 3
2c2 + 1
8,
Pdisc,2(c) := 4c4 −c2 + 1
2,
Z3(c) = c6 −1
2c4 + c3 + 3
16c2 −3
8c + 1
8,
Pdisc,3(c) := 2c8 + 4c7 + 2c6 −3c5 −5
8c4 + 1
4c3 + 7
16c2 + 1
8c + 5
64.
(7)
Theorem 3.1 (Exact Algebraic 1D SU(2) and SU(3) Nf = 2 Chiral Susceptibilities). For every
N ∈{2, 3}, every bare mass m > 0, and every even ring length Nτ ≥2 in 1D Nf = 2 staggered
QCD:
(1) Purely algebraic rational closed forms for all six observables:
⟨Σ⟩=
S
2N cosh µ
Z′
N(c)
ZN(c),
χπ = ⟨Σ⟩
m ,
(8)
χσ =
1
2N

Nτc
cosh2 µ −
mS
cosh3 µ
 Z′
N(c)
ZN(c) + NτS2
cosh2 µ
Z′′
N(c)ZN(c) −(Z′
N(c))2
ZN(c)2

,
(9)
χdisc =
NτS2
4N cosh2 µ
Pdisc,N(c)
ZN(c)2
> 0,
(10)
χδ = χσ −2 χdisc,
∆π−δ = χπ −χδ > 0.
(11)
(2) Four-degree cancellation and exponential thermodynamic decay: Because deg Pdisc,N =
2 deg ZN −4 (four leading powers of c cancel identically), as Nτ →∞at fixed m > 0:
lim
Nτ→∞⟨Σ⟩=
1
√
m2 + 1
,
χdisc ∼
4Nτ
N(N −1)(m2 + 1) e−2Nτµ →0,
lim
Nτ→∞∆π−δ =
2m2 + 1
m(m2 + 1)3/2 .
(12)
(3) Exact rational finite-volume chiral limits (m →0+ at fixed even Nτ ≥2):
SU(2) :
lim
m→0+ χπ = lim
m→0+ χδ = lim
m→0+ χσ = 2
3 Nτ,
lim
m→0+
χdisc
m2 = 4
63 N3
τ ,
SU(3) :
lim
m→0+ χπ = lim
m→0+ χδ = lim
m→0+ χσ = 56
69 Nτ,
lim
m→0+
χdisc
m2 = 337
1587 N3
τ ,
(13)
with exact finite-volume U(1)A restoration limm→0+ ∆π−δ = 0 in both gauge groups.


EXACT BOUNDS FOR LATTICE QCD CHIRAL SUSCEPTIBILITIES AND U(1)A SPLITTING
5
Proof. For part (1), ln ZN,Nf=2(m) = ln ZN(c) −2N(Nτ −1) ln 2. Using dµ
dm =
1
cosh µ,
dc
dm =
NτS
cosh µ,
dS
dm =
Nτc
cosh µ, and d cosh µ
dm
=
m
cosh µ, differentiating ln ZN,Nf=2(m) once gives (8) and differentiating a
second time gives (9). To evaluate ⟨Σ2⟩, note from (6) that multiplying Σ(W)2 =
S2
N2 cosh2 µ(P
a,b(c+
cos θa)−1(c + cos θb)−1) by the Nf = 2 determinant factor QN
j=1(c + cos θj)2 cancels every denom-
inator identically (both diagonal (c + cos θa)−2 and off-diagonal (c + cos θa)−1(c + cos θb)−1). For
SU(2) (e±iθ, Weyl weight
2
π sin2 θ), P2
a=1(c + cos θa)−1 =
2
c+cos θ gives ⟨Σ2⟩=
S2
cosh2 µ
Q2(c)
Z2(c) with
Q2(c) = 2
π
R π
0 (c+cos θ)2 sin2 θ dθ = c2 + 1
4, so Var(Σ) =
S2
16 cosh2 µ
16Q2Z2−(Z′
2)2
Z2
2
and 16Q2Z2 −(Z′
2)2 =
4c4 −c2 + 1
2 = Pdisc,2(c), yielding (10) for N = 2. For SU(3), extracting the constant term [z0
1z0
2]
against 1
6|∆(z1, z2, z3)|2 (z3 = z−1
1 z−1
2 ) gives Z3(c) in (7), diagonal sum 3c4+c2−c+ 11
16, off-diagonal
sum 6c4 −2c2 +2c−1
4, and total numerator Q3(c) = 9c4 −c2 +c+ 7
16, so 4Q3Z3 −(Z′
3)2 = Pdisc,3(c)
in (7) and χdisc = 3Nτ Var(Σ) =
NτS2
12 cosh2 µ
Pdisc,3(c)
Z3(c)2 . Since Σ(W) is non-constant on SU(N) for m > 0,
χdisc = NNτ Var(Σ) > 0 strictly, and (11) follows from Theorem 2.1(1).
For part (2), as Nτ →∞at fixed m > 0, c ∼S ∼1
2eNτµ, Z′
N(c)
ZN(c) ∼2N
c gives ⟨Σ⟩→
1
cosh µ =
1
√
m2+1,
and the leading term of Pdisc,N(c)/ZN(c)2 is 4c−4 (N = 2) and 2c−4 (N = 3), i.e.,
4
N−1c−4 for
N ∈{2, 3}. Substituting S2/c4 ∼4e−2Nτµ into (10) yields χdisc ∼
Nτ
4N(m2+1) ·
4
N−1 · 4e−2Nτµ =
4Nτ
N(N−1)(m2+1)e−2Nτµ →0. In (9), writing ZN(c) = c2N + a2c2N−2 + . . . (with vanishing c2N−1
term for both N = 2, 3) and S2 = c2 −1 gives c Z′
N
ZN = 2N −2a2
c2 + O(c−3) and S2 Z′′
NZN−(Z′
N)2
Z2
N
=
−2N + 2N+6a2
c2
+ O(c−3), so their sum equals 2N+4a2
c2
+ O(c−3) = O(c−2) (10c−2 for N = 2, 4c−2
for N = 3); hence the O(Nτ) terms cancel exponentially (Nτ/c2 →0), leaving χσ →−
m
(m2+1)3/2
and χπ →
1
m
√
m2+1, whence ∆π−δ = χπ −χσ + 2χdisc →
2m2+1
m(m2+1)3/2 , proving (12).
For part (3), as m →0+ at fixed even Nτ ≥2, c = 1 + O(m2), S = Nτm + O(m3), and cosh µ =
1 + O(m2). Evaluating (7) at c = 1 gives Z2(1) = 21
8 , Z′
2(1) = 7, Pdisc,2(1) = 7
2, and Z3(1) = 23
16,
Z′
3(1) = 7, Pdisc,3(1) =
337
64 .
Hence χπ →
NτZ′
N(1)
2NZN(1) equals 2
3Nτ (N = 2) and 56
69Nτ (N = 3),
χdisc/m2 →N3
τ Pdisc,N(1)
4NZN(1)2
equals
4
63N3
τ (N = 2) and
337
1587N3
τ (N = 3), and χσ →NτZ′
N(1)
2NZN(1) = χπ(0+)
(since S2 = O(m2)), forcing χδ →χπ(0+) and ∆π−δ →0, proving (13).
□
4. 4D Bakry–Émery Disconnected Susceptibility Ceiling and Large-N
Factorization
On the 4D periodic torus Λ = T3
Ns × TNτ with even side lengths Ns, Nτ ≥4 (V = N3
s Nτ,
|E| = 4V ), equip SU(N)|E| with the Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X†Y ) and consider
dµdyn in (1) (γ := β/N2 ≥0, Nf ∈Z≥0, m > 0) with Bakry–Émery curvature bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(14)
Theorem 4.1 (Sharpened ϵ-Chiral 4D Gradient Ceiling, Volume-Independent χdisc, and Herbst
Concentration). Assume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ≥0, m > 0).
Then µdyn satisfies LSI(κQCD), and for every U ∈SU(N)|E| and every u > 0:
(1) Sharpened ϵ-chiral Hilbert–Schmidt gradient ceiling:


∇HSΣ(U)


2
HS ≤
27
128 NV m4 .
(15)


6
LLUÍS ERIKSSON
(2) Spacetime-volume-independent disconnected and total scalar susceptibility ceil-
ings:
χdisc = NV Varµdyn(Σ) ≤
27
128 κQCD m4 ,
χσ ≤
1
8m2 +
27 Nf
128 κQCD m4 .
(16)
In particular, at fixed γ <
1
48, Nf ≥0, and m > 0 as N →∞(κQCD = Θ(N)), χdisc =
O(1/(Nm4)) →0 uniformly in V (non-perturbative large-N factorization of the chiral
condensate).
(3) Herbst sub-Gaussian concentration for Σ(U): Setting cΣ := 64 κQCD m4
27
,
µdyn


Σ −⟨Σ⟩


 ≥u

≤2 exp
−cΣ NV u2
.
(17)
Proof. Since Ns, Nτ ≥4, no plaquette repeats a link, RicHS = N
2 I, and each link participates in 6
plaquettes of 4 links each, giving | HessHS SW (η, η)| ≤β
N
P
p(P4
k=1 ∥ηp,k∥HS)2 ≤24γN∥η∥2
HS. For
Nf ≥1, setting H := D†D ⪰m2I and G−:= DhopH−1 gives ∥G−∥op ≤
1
2m, ∥D−1∥op ≤m−1,
∥D′∥2
HS = 1
2∥η∥2
HS, and (decomposing D′′ = P
e∈E D′′
e into edge 2×2 blocks, distinct for Ns, Nτ ≥4)
∥D′′∥1 ≤P
e ∥D′′
e∥1 = ∥η∥2
HS, together with
d2
ds2 (−Nf ln det D) = Nf Tr(G−D′′) + Nf Tr((D−1D′)2)
(via ϵ-chiral annihilation Tr(mH−1D′′) = 0), establishing LSI(κQCD) by Bakry–Émery [2].
For part (1), differentiate Σ(U(s)) =
1
NV Tr(D(U(s))−1) along a constant-speed geodesic Ue(s) =
esηeUe (ηe ∈su(N)):
d
ds


s=0
Σ(U(s)) = −1
NV Tr
D−2D′
= −1
NV Tr

(mI −Dhop)2H−2D′
.
Expand (mI−Dhop)2H−2 = (m2I+D2
hop)H−2−2mDhopH−2. Because (m2I+D2
hop)H−2 commutes
with ϵ while D′ anti-commutes with ϵ (ϵD′ϵ = −D′), trace cyclicity forces Tr((m2I+D2
hop)H−2D′) =
0 identically, leaving
d
ds


s=0
Σ(U(s)) = 2m
NV Tr
DhopH−2D′
.
(18)
Let {λj}NV
j=1 be the real eigenvalues of A = −iDhop. Then ∥DhopH−2∥2
HS = PNV
j=1
λ2
j
(m2+λ2
j)4 . Maxi-
mizing g(u) :=
u
(m2+u)4 over u ≥0 gives g′(u) =
m2−3u
(m2+u)5 = 0 at u = m2/3, with global maximum
g(m2/3) =
m2/3
(4m2/3)4 =
27
256 m6 . Hence ∥DhopH−2∥2
HS ≤27 NV
256 m6 . Since ∥D′∥HS =
1
√
2∥η∥HS, Cauchy–
Schwarz in (18) yields


d
ds


s=0
Σ(U(s))


 ≤2m
NV ·
r
27 NV
256 m6 · ∥η∥HS
√
2
=
r
27
128 NV m4 ∥η∥HS,
which squares to (15) (improving on the naive ∥D−2∥HS ≤
√
NV /m2 ceiling
1
2NV m4 =
64
128NV m4 by
the exact factor 64/27 ≈2.37).
For parts (2)–(3), Poincaré’s inequality Var(Σ) ≤κ−1
QCDE[∥∇HSΣ∥2
HS] under LSI(κQCD) gives
χdisc = NV Var(Σ) ≤
27
128κQCDm4 ; combining with Theorem 2.1(1),(3) (χσ = χδ + Nfχdisc and
χδ ≤
1
8m2 ) proves (16). Finally, Herbst’s sub-Gaussian concentration bound [6] with L2 =
27
128NV m4
gives exponent κQCD
2L2 u2 = 64κQCDm4
27
NV u2, proving (17).
□


EXACT BOUNDS FOR LATTICE QCD CHIRAL SUSCEPTIBILITIES AND U(1)A SPLITTING
7
5. Certified 140-Digit Benchmarks, Lean 4 Verification, and Cross-Checks
All 24 discrete benchmark rows (Tables 1–3) are certified by certify_chiral_susc.py in true
140-digit purely algebraic interval arithmetic (mp.mp.dps = mp.iv.dps = 140, zero special func-
tions, zero quadrature, evaluating eµ = m+
√
m2 + 1 purely algebraically) and exact rational arith-
metic for Table 3, with outward-rounded decimal strings generated via exact signed integer divmod
arithmetic. The standalone zero-import, zero-axiom Lean 4.36.0 file ChiralSuscCerts.lean passes
lean -DwarningAsError=true with zero warnings and zero axioms across 6 theorems proved
strictly by rfl. Four independent pytest tests pass: (1) 4D SU(3) exact staggered Dirac inversion
verifying Theorem 2.1; (2) 25,000-sample Haar SU(3) Nf = 2 Monte Carlo plus chiral-limit slope
checks ( 2
3Nτ and 56
69Nτ at m = 10−5) verifying Theorem 3.1; (3) 4D SU(3) central finite-difference
verification of (18) (to < 10−8) and (15); and (4) independent 100-digit recomputation of all 24
rows. Artifacts are archived at https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/.
Table 1. Certified 140-digit exact 1D SU(3) Nf = 2 chiral condensate and sus-
ceptibility benchmarks (Theorem 3.1), illustrating the transition from light-quark
positive χδ > 0 to heavy-quark negative χδ < 0, strict U(1)A splitting ∆π−δ ≥2⟨Σ⟩2,
and exponential decay of χdisc with Nτ.
m
Nτ
⟨Σ⟩interval
χπ interval
χδ interval
∆π−δ interval
χdisc interval
1/10
4
[0.317270, 0.317271]
[3.172707, 3.172708]
[2.785724, 2.785725]
[0.386983, 0.386984]
[0.118888, 0.118889]
1/5
4
[0.588221, 0.588222]
[2.941106, 2.941107]
[1.716596, 1.716597]
[1.224509, 1.224510]
[0.296099, 0.296100]
1/2
4
[0.858570, 0.858571]
[1.717141, 1.717142]
[−0.190025, −0.190024]
[1.907166, 1.907167]
[0.066867, 0.066868]
1
4
[0.706217, 0.706218]
[0.706217, 0.706218]
[−0.350456, −0.350455]
[1.056672, 1.056673]
[0.001292, 0.001293]
2
4
[0.447207, 0.447208]
[0.223603, 0.223604]
[−0.178873, −0.178872]
[0.402476, 0.402477]
[0.000005, 0.000006]
1/10
6
[0.465415, 0.465416]
[4.654157, 4.654158]
[3.525450, 3.525451]
[1.128707, 1.128708]
[0.338352, 0.338353]
1/5
6
[0.788358, 0.788359]
[3.941794, 3.941795]
[1.251639, 1.251640]
[2.690155, 2.690156]
[0.424722, 0.424723]
1/2
6
[0.890101, 0.890102]
[1.780203, 1.780204]
[−0.330588, −0.330587]
[2.110790, 2.110791]
[0.012137, 0.012138]
1
6
[0.707082, 0.707083]
[0.707082, 0.707083]
[−0.353437, −0.353436]
[1.060518, 1.060519]
[0.000052, 0.000053]
1/2
8
[0.893852, 0.893853]
[1.787704, 1.787705]
[−0.353261, −0.353260]
[2.140964, 2.140965]
[0.002098, 0.002099]
Table 2. Certified 140-digit 1D Nf = 2 color-group comparison: SU(2) (chiral
slope 2
3Nτ) vs. SU(3) (chiral slope 56
69Nτ), showing total scalar χσ = χδ + 2χdisc and
thermodynamic convergence at Nτ = 10.
N
m
Nτ
⟨Σ⟩interval
χπ interval
χδ interval
χdisc interval
χσ interval
2
1/10
4
[0.260920, 0.260921]
[2.609204, 2.609205]
[2.420239, 2.420240]
[0.037937, 0.037938]
[2.496114, 2.496115]
2
1/2
4
[0.809788, 0.809789]
[1.619577, 1.619578]
[0.029662, 0.029663]
[0.093204, 0.093205]
[0.216071, 0.216072]
2
1
6
[0.707016, 0.707017]
[0.707016, 0.707017]
[−0.353050, −0.353049]
[0.000152, 0.000153]
[−0.352744, −0.352743]
3
1/20
4
[0.161406, 0.161407]
[3.228127, 3.228128]
[3.125727, 3.125728]
[0.032897, 0.032898]
[3.191522, 3.191523]
3
1/2
10
[0.894346, 0.894347]
[1.788692, 1.788693]
[−0.357005, −0.357004]
[0.000364, 0.000365]
[−0.356277, −0.356276]
3
3
4
[0.316227, 0.316228]
[0.105409, 0.105410]
[−0.094869, −0.094868]
[0.000000, 0.000001]
[−0.094868, −0.094867]
6. Limitations and Scope
We record four clear scope boundaries:
(1) Strong-coupling heavy-quark 4D window: Theorem 4.1 requires κQCD > 0 (γ < 1/48 and
heavy staggered quarks when Nf ≥1), lying outside the weak-coupling 4D chiral-crossover
and continuum scaling regimes.
(2) 1D gauge reduction: Theorem 3.1 solves 1D Nf = 2 staggered QCD without spatial pla-
quettes, serving as a rigorous, purely algebraic benchmark for connected vs. disconnected
chiral susceptibilities and U(1)A restoration.
(3) Staggered discretization: The exact identity Σ(U) = mχπ(U) and ϵ-chiral annihilation
in (18) rely on the staggered Dirac symmetry ϵDhopϵ = −Dhop; Wilson–Dirac fermions
break this symmetry explicitly.


8
LLUÍS ERIKSSON
Table 3. Certified 4D Bakry–Émery spacetime-volume-independent disconnected
chiral susceptibility ceilings χdisc ≤
27
128κm4 (↑), total scalar ceilings χσ ≤
1
8m2 +
27Nf
128κm4 (↑), and Herbst concentration rates cΣ = 64κm4
27
(↓) from Theorem 4.1.
N
Nf
m
γ
κ (↓)
χdisc ceiling (↑)
χσ ceiling (↑)
cΣ (↓)
3
0
2
1/100
0.780000
0.016903
0.031250
29.582222
3
0
3
1/100
0.780000
0.003339
0.013889
149.760000
3
2
3
1/100
0.335555
0.007761
0.029411
64.426666
3
2
4
1/100
0.467500
0.001763
0.011338
283.685925
3
2
5
1/100
0.540000
0.000625
0.006250
800.000000
3
2
3
1/80
0.155555
0.016742
0.047372
29.866666
4
2
3
1/100
0.595555
0.004373
0.022635
114.346666
2
2
3
1/100
0.075555
0.034467
0.082823
14.506666
m
Susceptibility
0.0
0.5
1.0
1.5
2.0
−0.5
0.0
1.0
2.0
3.0
χπ
χδ
∆π−δ
2⟨Σ⟩2 floor
χdisc
(a) 1D SU(3) Nf = 2 (Nτ = 4) chiral triad
m
log10 χmax
disc
3.0
3.5
4.0
4.5
5.0
−3.5
−3.0
−2.5
−2.0
−1.5
−1.0
N = 2, Nf = 2
N = 3, Nf = 2
N = 4, Nf = 2
N = 3, Nf = 0
(b) 4D volume-independent χdisc ceiling
Figure 1. Exact 1D SU(3) Nf = 2 chiral susceptibilities and 4D Bakry–Émery
disconnected ceilings. (a) Exact 1D SU(3) Nf = 2 susceptibilities at Nτ = 4 vs.
bare mass m (Theorem 3.1), displaying the U(1)A splitting ∆π−δ strictly above
the 2⟨Σ⟩2 floor (dashed, Theorem 2.1), the zero-crossing of χδ, and chiral-limit
restoration ∆π−δ →0. (b) Spacetime-volume-independent 4D disconnected ceiling
log10
27
128κQCDm4

at γ = 1/100 vs. m ∈[2.8, 5.0] (Theorem 4.1; dots mark Table 3
benchmarks).
(4) Scope of Lean 4 verification: ChiralSuscCerts.lean formally verifies all 24 discrete in-
terval inequalities, exact chiral slope fractions, and exact rational Bakry–Émery ceilings in
Tables 1–3; the analytical proofs of Theorems 2.1–4.1 are verified by human inspection and
four independent pytest tests.
Within these rigorous boundaries, Theorems 2.1–4.1 establish all-coupling spectral envelopes
for the staggered chiral-susceptibility triad and U(1)A splitting, purely algebraic 1D SU(2) and
SU(3) Nf = 2 closed forms, and spacetime-volume-independent 4D Bakry–Émery disconnected
susceptibility ceilings and large-N factorization.
References
[1] Sinya Aoki, Hidenori Fukaya, and Yusuke Taniguchi. Chiral symmetry restoration, the eigenvalue density of the
Dirac operator, and the axial U(1) anomaly at finite temperature. Phys. Rev. D, 86(11):114512, 2012.
[2] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX, volume 1123
of Lecture Notes in Math., pages 177–206. Springer, 1985.
[3] Thomas Banks and Aharon Casher. Chiral symmetry breaking in confining theories. Nucl. Phys. B, 169(1–2):103–
125, 1980.


EXACT BOUNDS FOR LATTICE QCD CHIRAL SUSCEPTIBILITIES AND U(1)A SPLITTING
9
[4] Neven Bilić and Krešimir Demeterfi. One-dimensional QCD with finite chemical potential. Phys. Lett. B,
212(1):83–87, 1988.
[5] Frithjof Karsch and Edwin Laermann. Susceptibilities, the specific heat, and a cumulant in two-flavor QCD. Phys.
Rev. D, 50(11):6954–6962, 1994.
[6] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, Providence, RI, 2001.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-7ZG0RHJRM685QS75/
