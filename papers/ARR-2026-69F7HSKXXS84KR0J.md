# Exact Non-Perturbative Bounds for Stout-Smeared SU(N) Lattice Gauge Theory and Dynamical QCD: Global Diffeomorphism Windows, Exact Single-Plaquette Dynamics, and 4D Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/](https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/ARR-2026-69F7HSKXXS84KR0J-v1.pdf](https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/ARR-2026-69F7HSKXXS84KR0J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69F7HSKXXS84KR0J` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** stout link smearing, Morningstar-Peardon smearing, lattice QCD, global diffeomorphism, Duhamel formula, single-plaquette dynamics, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.58/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24665771](https://doi.org/10.5281/zenodo.24665771) · **ARK:** [ark:/77985/a1arr202669f7hskxxs84kr0j.v1](https://n2t.net/ark:/77985/a1arr202669f7hskxxs84kr0j.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Stout-Smeared SU(N) Lattice Gauge Theory and Dynamical QCD: Global Diffeomorphism Windows, Exact Single-Plaquette Dynamics, and 4D Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-69F7HSKXXS84KR0J (v1). https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/ https://doi.org/10.5281/zenodo.24665771

```bibtex
@article{arr_2026_69f7hskxxs84kr0j,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Stout-Smeared SU(N) Lattice Gauge Theory and Dynamical QCD: Global Diffeomorphism Windows, Exact Single-Plaquette Dynamics, and 4D Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69F7HSKXXS84KR0J (v1)},
  url     = {https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/},
  doi     = {10.5281/zenodo.24665771},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for Morningstar-Peardon stout-smeared SU(N) lattice gauge theory and dynamical staggered QCD (N >= 2) on periodic tori: (1) global Hilbert-Schmidt differential contraction ||X_tilde - X||_HS <= 8(d-1) rho ||X||_HS, proving via covering-space topology on compact simply connected SU(N)^{|E|} that every n_st-step stout map S_rho^{n_st} is a global diffeomorphism for rho < [8(d-1)]^-1 (rho < 1/24 in d = 4) with uniform singular-value enclosure (1 - 8(d-1) rho)^{n_st} <= sigma(d S_rho^{n_st}) <= (1 + 8(d-1) rho)^{n_st} and all-coupling free-energy shift |f_stout^{(n_st)} - f_QCD| <= 2 d(d-1) N_f N n_st rho / m; (2) exact single-plaquette SU(2) stout dynamics theta_{k+1} = theta_k - 4 rho sin(theta_k), P_k = cos(theta_k), classifying monotone contraction (0 < rho <= 1/4, with cubic superlinear convergence at rho = 1/4), damped sign-alternating oscillation (1/4 < rho < 1/2), and period-doubling instability (rho > 1/2); and (3) 4D dynamical stout-smeared Bakry-Emery curvature kappa_stout = N(1/2 - 24 gamma) - N_f[((1+24 rho)^2 + 192 rho)/m + (1+24 rho)^2/(2 m^2)] > 0 via second-order Duhamel and Minkowski bounds, yielding LSI(kappa_stout) and volume-uniform chi_disc^stout <= (1+24 rho)^2 / (2 N m^4 kappa_stout). All 22 benchmarks are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR STOUT-SMEARED SU(N)
LATTICE GAUGE THEORY AND DYNAMICAL QCD: GLOBAL
DIFFEOMORPHISM WINDOWS, EXACT SINGLE-PLAQUETTE DYNAMICS,
AND 4D BAKRY–ÉMERY CURVATURE
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for
Morningstar–Peardon stout-smeared SU(N) lattice gauge theory and dynamical staggered QCD
(N ≥2) on periodic tori Λ = TNτ ×Td−1
L
. First, using Duhamel’s formula on SU(N) and bi-invariant
Hilbert–Schmidt projections, we prove that a single stout-smearing map Sρ : SU(N)|E| →SU(N)|E|
obeys ∥(dSρ)U −I∥op(HS) ≤8(d −1)ρ globally on SU(N)|E|. Because SU(N)|E| is compact and
simply connected, covering-space topology implies that every nst-step stout-smearing map Snst
ρ
is
a global diﬀeomorphism for all ρ < [8(d −1)]−1 (ρ < 1/24 in d = 4), with uniform singular-value
enclosure (1 −8(d −1)ρ)nst ≤σ(dSnst
ρ
) ≤(1 + 8(d −1)ρ)nst and all-coupling (∀β > 0) smeared-
vs.-unsmeared free-energy shift |f (nst)
stout −fQCD| ≤2d(d −1)NfNnstρ/m. Second, for a single open
SU(2) plaquette, we prove that iterated stout smearing reduces identically to the exact 1D discrete
dynamical system θk+1 = θk −4ρ sin θk with plaquette trace Pk = 1
2 Tr U (k)
p
= cos θk, classifying
its exact bifurcation regimes: global monotone contraction (0 < ρ ≤1/4, with cubic superlinear
convergence θk+1 = 1
6θ3
k + O(θ5
k) at ρ = 1/4), damped sign-alternating oscillation (1/4 < ρ < 1/2),
and period-doubling instability (ρ > 1/2).
Third, for full dynamical 4D SU(N) stout-smeared
staggered QCD on TNτ × T3
L (Nτ, L ≥4 even), combining the second-order Duhamel formula
with Minkowski’s triangle inequality yields P
e ∥eU ′′
e ∥1 ≤[(1 + 24ρ)2 + 192ρ]∥X∥2
HS, establishing
an explicit Bakry–Émery curvature ﬂoor κstout = N( 1
2 −24γ) −Nf[ (1+24ρ)2+192ρ
m
+ (1+24ρ)2
2m2
] > 0,
logarithmic Sobolev inequality LSI(κstout), and volume-uniform smeared disconnected chiral sus-
ceptibility ceiling χstout
disc
≤(1 + 24ρ)2/(2Nm4κstout).
All 22 numerical benchmark inequalities
across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arithmetic, independently
tested (4/4 pytest), and veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 arithmetic
kernel.
1. Introduction
Stout link smearing—introduced by Morningstar and Peardon [8] as an analytic, gauge-covariant
exponential projection onto SU(N)—is ubiquitous in modern dynamical lattice QCD simulations
with staggered and Wilson fermions [3, 5] because its diﬀerentiability permits exact hybrid Monte
Carlo (HMC) chain-rule forces [8] while suppressing ultraviolet dislocations and taste breaking.
Despite its widespread numerical use, rigorous non-perturbative questions about stout-smeared
gauge ﬁelds—speciﬁcally, an explicit global invertibility (diﬀeomorphism) threshold for Sρ, exact
nonlinear contraction thresholds for single-plaquette ﬂows, and non-perturbative Bakry–Émery
curvature [1, 2] and susceptibility bounds for the full dynamical smeared fermion determinant
det Dst(Sρ(U); m)—have remained largely untreated by cluster-expansion-free methods.
In this paper we establish three self-contained non-perturbative theorems for stout-smeared
SU(N) lattice gauge theory and dynamical staggered QCD (N ≥2):
(1) Global diﬀeomorphism window and all-coupling free-energy stability (Theo-
rem 2.1): For all ρ < [8(d −1)]−1 (ρ < 1/24 in d = 4), every nst-step stout map Snst
ρ
is
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
a global diﬀeomorphism on SU(N)|E| with explicit Hilbert–Schmidt singular-value enclo-
sure (1 −8(d −1)ρ)nst ≤σ(dSnst
ρ ) ≤(1 + 8(d −1)ρ)nst, and at every coupling β > 0 the
smeared-vs.-unsmeared free-energy density obeys |f(nst)
stout −fQCD| ≤2d(d −1)NfNnstρ/m.
(2) Exact single-plaquette SU(2) stout dynamics and bifurcation regimes (Theo-
rem 3.1):
Iterated stout smearing of an open SU(2) plaquette obeys the exact map
θk+1 = θk −4ρ sin θk (Pk = cos θk), with exact bifurcation thresholds ρ = 1/4 (cubic
superlinear contraction) and ρ = 1/2 (period-doubling instability).
(3) 4D dynamical stout-smeared Bakry–Émery curvature and chiral susceptibility
(Theorem 4.1): Combining self-contained derivations of RicSU(N) = N
2 I and | Hess SW | ≤
24γN∥X∥2
HS with the second-order Duhamel formula and Minkowski’s inequality proves
κstout > 0, LSI(κstout), and a volume-uniform smeared disconnected chiral susceptibility
ceiling χstout
disc ≤(1 + 24ρ)2/(2Nm4κstout).
All 22 quantitative benchmark inequalities across Tables 1–3 are certiﬁed in 140-digit outward-
rounded interval arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-
box special functions, zero quadrature), cross-checked via independent tests (4/4 pytest passing),
and their 1012-scaled integer inequalities are mechanically veriﬁed in a standalone zero-import,
zero-axiom Lean 4.36.0 arithmetic kernel (StoutSmearedQcdCerts.lean) [4].
2. Global Diffeomorphism Window and All-Coupling Free-Energy Stability
Let Λ = TNτ × Td−1
L
(d ≥2, Nτ, L ≥4 even, V = |Λ|, |E| = dV unoriented links) carry SU(N)
gauge links U = {Ue}e∈E with normalized product Haar probability measure dU and Wilson gauge
action SW (U) :=
β
N
P
p Re Tr(IN −Up) summed over all unoriented plaquettes p. For each link
e = (x, µ), let Ce(U) := P
ν̸=µ(S+
e,ν(U)+S−
e,ν(U)) be the sum of the 2(d−1) oriented staples closing
plaquettes p ∋e so that Ce(U)U†
e = P
p∋e Up,e is a sum of 2(d −1) SU(N) plaquette holonomies
based at x. Deﬁne the orthogonal Hilbert–Schmidt projection onto the traceless skew-Hermitian
Lie algebra su(N),
Πsu(N)(M) := 1
2
M −M† −1
2N Tr
M −M† IN,
(1)
and the single-step Morningstar–Peardon stout-smearing map Sρ : SU(N)|E| →SU(N)|E| (ρ > 0)
by
eUe :=
Sρ(U)

e := exp
Ωe(U)
 Ue,
Ωe(U) := ρ Πsu(N)
Ce(U)U†
e
 ∈su(N).
(2)
Equip SU(N)|E| with the bi-invariant Hilbert–Schmidt Riemannian metric ⟨X, Y ⟩HS := P
e∈E Tr(X†
eYe)
on left-translated tangent vectors X = {Xe}e∈E ∈su(N)|E| (Ue(s) = UeesXe). For Nf ≥1 ﬂavors
of staggered quarks [6] of bare mass m > 0,
Dst(U; m) := mI + 1
2
d−1
X
µ=0
ηµ
UµTµ −T †
µU†
µ
,
ηµ(x) := (−1)
P
ν<µ xν,
deﬁne the unsmeared and nst-step stout-smeared QCD free-energy densities
fQCD(β, m) := −1
V ln
Z
SU(N)|E| e−SW (U)det Dst(U; m)
Nf dU,
f(nst)
stout(β, m, ρ) := −1
V ln
Z
SU(N)|E| e−SW (U)det Dst(Snst
ρ (U); m)
Nf dU.
Theorem 2.1 (Global diﬀeomorphism window and all-coupling free-energy stability). Let d ≥2,
N ≥2, Nτ, L ≥4 even, ρ > 0, nst ≥1, Nf ≥1, and m > 0.


EXACT BOUNDS FOR STOUT-SMEARED SU(N) LATTICE GAUGE THEORY AND QCD
3
(1) Exact Hilbert–Schmidt diﬀerential contraction and global diﬀeomorphism: For
every U ∈SU(N)|E| and every tangent vector X ∈su(N)|E|, the left-translated pushforward
eXe := eU†
e(dSρ)U(UX)e ∈su(N) satisﬁes


 eX −X


HS ≤8(d −1)ρ ∥X∥HS
= 24ρ ∥X∥HS in d = 4
.
(3)
Consequently, whenever ρ < [8(d −1)]−1 (ρ < 1/24 in d = 4), every nst-step iterate
Snst
ρ
: SU(N)|E| →SU(N)|E| is a global diﬀeomorphism whose diﬀerential singular
values obey uniformly across all U ∈SU(N)|E|
1 −8(d −1)ρ
nst ≤σmin
dSnst
ρ
 ≤σmax
dSnst
ρ
 ≤
1 + 8(d −1)ρ
nst.
(4)
(2) All-coupling smeared-vs.-unsmeared free-energy stability: For every gauge coupling
β > 0 and every ﬁnite periodic torus Λ,


f(nst)
stout(β, m, ρ) −fQCD(β, m)


 ≤2d(d −1)NfNnst ρ
m

= 24NfNnst ρ
m
in d = 4

.
(5)
Proof. For part (1), diﬀerentiate eUe(s) = eΩe(s)Ue(s) along Ue(s) = UeesXe at s = 0 via Duhamel’s
formula:
eU′
e =
Z 1
0
eτΩeΩ′
ee(1−τ)Ωe dτ

Ue + eΩeUeXe,
eXe = eU†
e eU′
e = Xe + U†
e
Z 1
0
e−τΩeΩ′
eeτΩe dτ

Ue,
after changing τ 7→1 −τ.
By unitary bi-invariance of ∥· ∥HS and triangle inequality for the
integral, ∥eXe −Xe∥HS ≤∥Ω′
e∥HS. Since Πsu(N) is an orthogonal projection in Hilbert–Schmidt
norm, ∥Πsu(N)(M)∥HS ≤∥M∥HS.
Each plaquette p ∋e is a product of four links f ∈∂p, so
∥U′
p,e∥HS ≤P
f∈∂p ∥Xf∥HS, giving
∥Ω′
e∥HS ≤ρ
X
p∋e
X
f∈∂p
∥Xf∥HS.
Because each link e belongs to 2(d −1) plaquettes and each plaquette has 4 links (distinct
since Nτ, L ≥4), this double sum has 8(d −1) terms; Cauchy–Schwarz yields ∥Ω′
e∥2
HS ≤
8(d −1)ρ2 P
p∋e
P
f∈∂p ∥Xf∥2
HS. Summing over e ∈E counts each link f ∈E exactly 8(d −1)
times, yielding
X
e∈E
∥eXe −Xe∥2
HS ≤
X
e∈E
∥Ω′
e∥2
HS ≤
8(d −1)ρ
2∥X∥2
HS,
(6)
which proves (3). By the reverse and standard triangle inequalities, (1−8(d−1)ρ)∥X∥HS ≤∥eX∥HS ≤
(1 + 8(d −1)ρ)∥X∥HS. Whenever ρ < [8(d −1)]−1, dSρ is invertible at every point of the compact
connected manifold M := SU(N)|E|, so Sρ : M →M is a proper local diﬀeomorphism and hence a
ﬁnite-sheeted covering map [7]. Because SU(N) is simply connected (π1(M) = π1(SU(N))|E| = 0),
every covering map M →M is a 1-sheeted global diﬀeomorphism. Iterating nst times proves (4).
For part (2), diagonalize skew-Hermitian Ωe = diag(iθ1, . . . , iθN): since |eiθ −1| = 2| sin(θ/2)| ≤
|θ|, the trace norm obeys
∥eUe −Ue∥1 = ∥eΩe −IN∥1 ≤∥Ωe∥1 ≤
√
N ∥Ωe∥HS ≤
√
N ρ
X
p∋e
∥Up,e∥HS = 2(d −1)Nρ,
using ∥Πsu(N)(M)∥HS ≤∥M∥HS and ∥Up,e∥HS =
√
N.
Along the linear interpolation D(t) :=
(1 −t)Dst(U; m) + tDst( eU; m) (t ∈[0, 1]),̸
D(t)† = −̸
D(t) ensures ∥D(t)−1∥op ≤1/m, while
each edge e ∈E contributes two 1
2-weighted oﬀ-diagonal blocks of trace norm 1
2∥eUe −Ue∥1 to
Dst( eU) −Dst(U), giving


ln det Dst( eU; m) −ln det Dst(U; m)


 ≤
1
m
X
e∈E
∥eUe −Ue∥1 ≤2d(d −1)NV ρ
m
.


4
LLUÍS ERIKSSON
Telescoping over nst steps gives | ln det Dst(Snst
ρ (U); m) −ln det Dst(U; m)| ≤2d(d −1)NV nstρ/m
pointwise for every U ∈SU(N)|E|; multiplying by Nf, integrating against e−SW (U) dU > 0, and
dividing by V proves (5).
□
3. Exact Single-Plaquette SU(2) Stout Dynamics and Bifurcation Regimes
Consider a single open SU(2) plaquette composed of four links U1, U2, U3, U4 ∈SU(2) with
holonomy Up := U1U2U†
3U†
4, where each link has a single staple closing the plaquette: C1 = U4U3U†
2,
C2 = U†
1U4U3, C3 = U†
4U1U2, and C4 = U1U2U†
3. Let U(k) := Sk
ρ(U(0)) denote the k-th stout-
smeared iterate and Pk := 1
2 Tr U(k)
p
∈[−1, 1] its normalized plaquette trace.
Theorem 3.1 (Exact single-plaquette SU(2) stout map and bifurcation classiﬁcation). For any
initial SU(2) plaquette with holonomy conjugate to U(0)
p
= eiθ0σ3 (θ0 ∈[0, π]) and any ρ > 0, the
k-th stout-smearing iterate satisﬁes U(k)
p
∼eiθkσ3 and Pk = cos θk, where θk obeys the exact 1D
discrete dynamical system
θk+1 = Fρ(θk) := θk −4ρ sin θk.
(7)
The trivial vacuum θ = 0 (P = +1) has multiplier F ′
ρ(0) = 1 −4ρ while the center-vortex plaquette
θ = π (P = −1) is always unstable (F ′
ρ(π) = 1 + 4ρ > 1), yielding three exact dynamical regimes
for θ0 ∈(0, π):
(1) Monotone global contraction (0 < ρ ≤1/4): F ′
ρ(θ) = 1 −4ρ cos θ ≥0 everywhere, so
0 < θk+1 < θk and Pk+1 > Pk monotonically for all k ≥0, with θk →0 exponentially at rate
(1−4ρ)k for ρ < 1/4 and cubic superlinear convergence θk+1 = θk−sin θk = 1
6θ3
k+O(θ5
k)
at ρ = 1/4.
(2) Damped sign-alternating oscillation (1/4 < ρ < 1/2): |F ′
ρ(0)| = 4ρ −1 ∈(0, 1) with
F ′
ρ(0) < 0, so small angles converge to 0 with alternating sign θk ∼(1 −4ρ)kθ∗.
(3) Period-doubling instability (ρ > 1/2): F ′
ρ(0) = 1 −4ρ < −1, rendering the trivial
vacuum θ = 0 linearly unstable.
Proof. By gauge covariance of stout smearing we may gauge-ﬁx U2 = U3 = U4 = I2 and U1 =
Up = eiθσ3 at step k. Then C1U†
1 = U†
p = e−iθσ3, C2U†
2 = U†
1U†
pU1 = e−iθσ3, C3U†
3 = Up = e+iθσ3,
and C4U†
4 = Up = e+iθσ3. Because Πsu(2)(e±iθσ3) = ±i sin θ σ3, we obtain eU1 = e−iρ sin θ σ3U1, eU2 =
e−iρ sin θ σ3U2, eU†
3 = U†
3e−iρ sin θ σ3, and eU†
4 = U†
4e−iρ sin θ σ3. All four exponentials commute with Up,
so eUp = eU1 eU2 eU†
3 eU†
4 = ei(θ−4ρ sin θ)σ3, proving (7). For 0 < ρ ≤1/4, F ′
ρ(θ) = 1−4ρ cos θ ≥1−4ρ ≥0
on [0, π] and Fρ(0) = 0, so 0 < Fρ(θ) < θ on (0, π) and θk ↓0, with θ −sin θ = 1
6θ3 + O(θ5) at
ρ = 1/4. For 1/4 < ρ < 1/2, F ′
ρ(0) = 1 −4ρ ∈(−1, 0), giving local alternating contraction; for
ρ > 1/2, F ′
ρ(0) < −1, proving instability.
□
4. 4D Dynamical Stout-Smeared Bakry–Émery Curvature and Susceptibility
We now analyze the full dynamical 4D SU(N) stout-smeared staggered lattice QCD prob-
ability measure dµstout(U) ∝exp(−SW (U) −Sstout
f
(U)) dU on Λ = TNτ × T3
L (Nτ, L ≥4
even), where Sstout
f
(U) := −Nf ln det Dst(Sρ(U); m) (Nf
≥1 ﬂavors, bare mass m > 0,
single-step smearing
eU
= Sρ(U)).
Deﬁne the volume-averaged smeared chiral condensate
¯Σstout(U) := (NV )−1 Re Tr
Dst(Sρ(U); m)−1 and its disconnected chiral susceptibility χstout
disc
:=
V Varµstout(¯Σstout).


EXACT BOUNDS FOR STOUT-SMEARED SU(N) LATTICE GAUGE THEORY AND QCD
5
Theorem 4.1 (4D dynamical stout-smeared Bakry–Émery curvature and chiral susceptibility).
Let Λ = TNτ × T3
L (Nτ, L ≥4 even), N ≥2, γ := β/N2 > 0, ρ > 0, m > 0, and Nf ≥1. Deﬁne
κYM(N, γ) := N
1
2 −24γ

,
(8)
Hstout
f
(m, Nf, ρ) := Nf
 
(1 + 24ρ)2 + 192ρ
m
+ (1 + 24ρ)2
2m2
!
,
κstout(N, γ, m, Nf, ρ) := κYM(N, γ) −Hstout
f
(m, Nf, ρ).
Whenever κstout(N, γ, m, Nf, ρ) > 0, uniformly in lattice volume V :
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) on SU(N)|E|,
Ric + Hess(SW + Sstout
f
) ≥κstout I, so µstout satisﬁes the logarithmic Sobolev inequality
LSI(κstout) and Poincaré spectral gap λ1 ≥κstout.
(2) The smeared disconnected chiral susceptibility obeys the volume-uniform ceiling
χstout
disc
≤
(1 + 24ρ)2
2Nm4 κstout
.
(9)
Proof. We establish each curvature contribution in d = 4 along bi-invariant geodesics Ue(s) =
UeesXe (∥X∥HS = 1, X†
e = −Xe).
Step 1 (Ricci curvature and Wilson gauge Hessian): Under ⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY )
on each su(N) factor, the Killing form is B(X, Y ) = Trsu(N)(adX adY ) = 2N Tr(XY ) =
−2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) = −1
4B(X, X) =
N
2 ∥X∥2
HS.
Diﬀerentiating a plaquette
holonomy Up(s) = Ue1(s)σ1 · · · Ue4(s)σ4 twice at s = 0 yields 4 diagonal terms bounded by
∥X2
ej∥1 = ∥Xej∥2
HS and 6 cross pairs bounded by 2∥Xei∥HS∥Xej∥HS, so | Hessp SW (X, X)| ≤
β
N (P4
j=1 ∥Xej∥HS)2 ≤4γN P
e∈∂p ∥Xe∥2
HS. Summing over 2(d −1) = 6 plaquettes per link in d = 4
gives | Hess SW (X, X)| ≤24γN∥X∥2
HS, hence Ric + Hess SW ≥κYM I.
Step 2 (Second-order Duhamel and Minkowski bound for P
e ∥eU′′
e ∥1): Diﬀerentiating eUe(s) =
eΩe(s)Ue(s) twice at s = 0 gives
eU′′
e
= (eΩe)′′Ue + 2(eΩe)′U′
e + eΩeU′′
e .
First, ∥eΩeU′′
e ∥1 =
∥X2
e ∥1 = ∥Xe∥2
HS and ∥2(eΩe)′U′
e∥1 ≤2∥(eΩe)′∥HS∥Xe∥HS ≤2∥Ω′
e∥HS∥Xe∥HS. Next, diﬀerentiating
Duhamel’s formula (eΩe)′ =
R 1
0 eτΩeΩ′
ee(1−τ)Ωe dτ a second time gives
(eΩe)′′ =
Z 1
0
eτΩeΩ′′
ee(1−τ)Ωe dτ +
Z 1
0
eτΩe′Ω′
ee(1−τ)Ωe + eτΩeΩ′
e
e(1−τ)Ωe′
dτ.
By Duhamel’s formula, ∥(eτΩe)′∥HS ≤τ∥Ω′
e∥HS and ∥(e(1−τ)Ωe)′∥HS ≤(1 −τ)∥Ω′
e∥HS, so ∥AB∥1 ≤
∥A∥HS∥B∥HS bounds the trace norm of the second integral by
R 1
0 (τ + 1 −τ)∥Ω′
e∥2
HS dτ = ∥Ω′
e∥2
HS.
Combining all three terms yields
∥eU′′
e ∥1 ≤
∥Xe∥HS + ∥Ω′
e∥HS
2 + ∥Ω′′
e∥1.
By Minkowski’s triangle inequality on ℓ2(E) and (6) in d = 4, P
e∈E(∥Xe∥HS + ∥Ω′
e∥HS)2 ≤
(∥X∥HS + ∥Ω′∥HS)2 ≤(1 + 24ρ)2∥X∥2
HS.
For Ω′′
e = ρ Πsu(N)(P
p∋e U′′
p,e), any matrix M obeys
∥Πsu(N)(M)∥1 ≤∥A∥1 + | Tr A| ≤2∥M∥1 (A =
1
2(M −M†)), while each plaquette satisﬁes
∥U′′
p,e∥1 ≤(P
f∈∂p ∥Xf∥HS)2 ≤4 P
f∈∂p ∥Xf∥2
HS.
Summing over p ∋e and e ∈E counts each
f ∈E exactly 8(d−1) = 24 times, giving P
e∈E ∥Ω′′
e∥1 ≤2ρ·4·24∥X∥2
HS = 192ρ∥X∥2
HS. Therefore,
X
e∈E
∥eU′′
e ∥1 ≤
(1 + 24ρ)2 + 192ρ
∥X∥2
HS.
(10)
Step 3 (Stout fermion Hessian and Bakry–Émery curvature): Writing D(s) := Dst( eU(s); m),
Hess(−ln det D)(X, X) = −Re Tr(D−1D′′ −D−1D′D−1D′). Each link e ∈E contributes two 1
2-
weighted oﬀ-diagonal blocks to D′′, so ∥D′′∥1 ≤P
e∈E ∥eU′′
e ∥1 ≤((1 + 24ρ)2 + 192ρ)∥X∥2
HS. For D′,


6
LLUÍS ERIKSSON
because Nτ, L ≥4 makes all directed edge blocks pairwise disjoint, ∥D′∥2
HS = 1
2
P
e∈E ∥eU′
e∥2
HS =
1
2∥eX∥2
HS ≤1
2(1 + 24ρ)2∥X∥2
HS by (3). Since ∥D−1∥op ≤1/m, we obtain | Hess Sstout
f
(X, X)| ≤
Hstout
f
∥X∥2
HS, establishing Ric + Hess(SW + Sstout
f
) ≥κstout I > 0 and LSI(κstout) [1, 2].
Step 4 (Smeared chiral susceptibility):
Diﬀerentiating ¯Σstout = (NV )−1 Re Tr(D−1) along
∥X∥HS = 1 yields


⟨∇¯Σstout, X⟩


 =
1
NV


Re Tr
D−2D′


 ≤∥D−2∥HS∥D′∥HS
NV
≤
√
NV
NV m2 · 1 + 24ρ
√
2
=
1 + 24ρ
√
2NV m2 .
Applying the Poincaré inequality Varµstout(¯Σstout) ≤κ−1
stout sup ∥∇¯Σstout∥2
HS and multiplying by V
proves (9).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmarks in Tables 1–3 were certiﬁed by certify_stout_qcd.py in mpmath.iv at
140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Tables 1–3 display
6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed arithmetic bounds).
Table 1. Certiﬁed 140-digit 4D global stout diﬀeomorphism singular-value enclo-
sures σmin, σmax and all-coupling (∀β > 0) Nf = 2 smeared-vs.-unsmeared free-
energy shift ceilings |f(nst)
stout −fQCD| at m = 2 (Theorem 2.1).
N
ρ
nst
m
σmin(dSnst
ρ
) ≥
σmax(dSnst
ρ
) ≤
|f (nst)
stout −fQCD| ≤
3
1/100
1
2
0.759999
1.240000
0.720001
3
1/100
2
2
0.577599
1.537601
1.440001
3
1/100
4
2
0.333621
2.364214
2.880001
3
1/50
1
2
0.520000
1.480001
1.440001
3
1/50
2
2
0.270399
2.190401
2.880001
3
1/30
1
2
0.199999
1.800001
2.400001
4
1/100
2
2
0.577599
1.537601
1.920000
6
1/100
2
2
0.577599
1.537601
2.880001
Table 2. Certiﬁed 140-digit exact single-plaquette SU(2) stout-smearing iterates θk
and plaquette trace Pk = cos θk across monotone (ρ ∈{1/16, 1/8}), cubic superlinear
(ρ = 1/4), and damped oscillatory (ρ = 3/8) regimes (Theorem 3.1).
θ0
ρ
k
θk ∈
Pk = 1
2 Tr U (k)
p
∈
π/2
1/16
4
[0.669073, 0.669074]
[0.784396, 0.784397]
π/2
1/8
2
[0.632005, 0.632006]
[0.806844, 0.806845]
π/2
1/8
4
[0.171472, 0.171473]
[0.985334, 0.985335]
π/2
1/4
2
[0.030494, 0.030495]
[0.999535, 0.999536]
2π/3
1/8
4
[0.380579, 0.380580]
[0.928449, 0.928450]
π/2
3/8
4
[−0.008821, −0.008820]
[0.999961, 0.999962]
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Arithmetic Kernel. Our repos-
itory provides a four-part test suite (test_stout_qcd.py, 4/4 passing) and a standalone 49-line
Lean 4.36.0 kernel (StoutSmearedQcdCerts.lean):
• Direct 4-link SU(2) matrix stout iteration: Explicitly iterates the matrix map (2) on all four
plaquette links and matches Table 2 to 10−10 across all six regimes (including ρ = 3/8 sign
inversion).


EXACT BOUNDS FOR STOUT-SMEARED SU(N) LATTICE GAUGE THEORY AND QCD
7
Table 3. Certiﬁed 140-digit 4D full dynamical Nf = 2 stout-smeared staggered
QCD curvature κstout = κYM−Hstout
f
> 0 and volume-uniform smeared disconnected
chiral susceptibility ceiling χstout
disc
(Theorem 4.1).
N
γ
ρ
m
κYM ≥
Hstout
f
≤
κstout ≥
χstout
disc ≤
2
1/100
1/100
20
0.520000
0.349605
0.170395
0.000015
3
1/200
1/100
10
1.139999
0.706897
0.433103
0.000060
3
1/100
1/100
12
0.779999
0.586945
0.193055
0.000065
3
1/100
1/50
20
0.779999
0.608517
0.171483
0.000014
4
1/100
1/100
10
1.040000
0.706897
0.333103
0.000058
4
1/80
1/100
12
0.799999
0.586945
0.213055
0.000044
6
1/100
1/100
6
1.559999
1.195245
0.364755
0.000272
6
1/100
1/50
10
1.559999
1.227985
0.332015
0.000055
k
Pk = cos θk
0
1
2
3
4
0
0.25
0.50
0.75
1.00
ρ = 1/4
ρ = 1/8
ρ = 1/16
(a) Single-plaquette SU(2) contraction
m
κstout
6
10
14
18
20
0
0.35
0.70
1.05
1.40
N = 6
N = 4
N = 3
(b) 4D stout curvature (γ = ρ = 1/100)
Figure 1. Certiﬁed stout-smearing dynamical proﬁles. (a) Exact single-plaquette
SU(2) stout contraction Pk
= cos θk from θ0 = π/2 (P0 = 0) across ρ ∈
{1/16, 1/8, 1/4} showing cubic superlinear convergence at ρ = 1/4 (Theorem 3.1).
(b) 4D full dynamical Nf = 2 stout-smeared Bakry–Émery curvature ﬂoor κstout vs.
bare mass m at γ = ρ = 1/100 for N ∈{3, 4, 6} (Theorem 4.1).
• Direct 4 × 4 SU(3) ﬁnite-diﬀerence diﬀerential and second-Duhamel check: Veriﬁes ∥eX −
X∥HS ≤8(d −1)ρ∥X∥HS and P
e ∥eU′′
e ∥1 ≤[(1 + 8(d −1)ρ)2 + 64(d −1)ρ]∥X∥2
HS on random
4 × 4 SU(3) gauge ﬁelds.
• Direct ﬁnite-diﬀerence stout fermion Hessian and chiral gradient check: Veriﬁes | Hess Sstout
f
| ≤
Hstout
f
∥X∥2
HS and ∥∇¯Σstout∥HS ≤(1+8(d−1)ρ)/(
√
2NV m2) on random 4×4 SU(2) ﬁelds.
• Zero-axiom Lean 4.36.0 arithmetic benchmark kernel: StoutSmearedQcdCerts.lean com-
piles cleanly under -DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms
reporting zero axioms across all ﬁve theorems certifying the 22 outward-rounded (1012)
integer benchmark inequalities (the analytical proofs of Theorems 2.1–4.1 are given in Sec-
tions 2–4).
6. Scope and Limitations
(1) Practical smearing weight ρ ≈0.1 vs. global diﬀeomorphism threshold ρ < 1/24: Lattice
QCD simulations typically employ ρ ∈[0.10, 0.15] where Sρ is locally smooth on weak-
coupling conﬁgurations near the identity; proving injectivity on high-ﬁeld rough conﬁgu-
rations beyond ρ = 1/24 remains open because σmin(dSρ) can vanish on highly frustrated
plaquettes.


8
LLUÍS ERIKSSON
(2) Multi-step dynamical Hessian and strong-coupling window: Theorem 4.1 treats single-step
smearing (nst = 1) in the strong-coupling heavy-quark regime γ < 1/48, m ≳Θ(1/N);
extending the second-Duhamel curvature bound recursively to nst ≥2 and to weak-coupling
light quarks remains open.
Data and Code Availability
All veriﬁcation scripts (certify_stout_qcd.py, generate_lean.py), certiﬁed 140-digit data
(stout_qcd_certs.json), independent tests (test_stout_qcd.py), and the standalone zero-
axiom Lean 4.36.0 benchmark kernel (StoutSmearedQcdCerts.lean) are archived online at:
https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Szabolcs Borsanyi, Zoltan Fodor, Christian Hoelbling, Sandor D. Katz, Stefan Krieg, Claudia Ratti, and Kalman K.
Szabo, Is there still any Tc mystery in lattice QCD? Results with physical masses in the continuum limit III, JHEP
09 (2010), 073.
4. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
5. Stephan Dürr, Zoltán Fodor, Christian Hoelbling, Sándor D. Katz, Stefan Krieg, Thorsten Kurth, Laurent Lel-
louch, Thomas Lippert, Kálmán K. Szabó, and Gábor Vulvert, Lattice QCD at the physical point: Simulation and
analysis details, JHEP 08 (2011), 148.
6. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
7. John M. Lee, Introduction to smooth manifolds, 2nd ed., Graduate Texts in Mathematics, vol. 218, Springer, 2013.
8. Colin Morningstar and Mike Peardon, Analytic smearing of SU(3) link variables in lattice QCD, Phys. Rev. D 69
(2004), 054501.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-69F7HSKXXS84KR0J/
