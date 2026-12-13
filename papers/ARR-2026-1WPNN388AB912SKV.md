# Non-Perturbative Bounds for Yang-Mills Wilson Gradient Flow: All-Coupling Energy Envelopes, Exact SU(2) Relaxation, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/](https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/ARR-2026-1WPNN388AB912SKV-v1.pdf](https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/ARR-2026-1WPNN388AB912SKV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1WPNN388AB912SKV` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Wilson gradient flow, Yang-Mills energy density, Luscher scale setting, Riemannian Hessian bounds, antipodal slowing, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731178](https://doi.org/10.5281/zenodo.24731178) · **ARK:** [ark:/77985/a1arr20261wpnn388ab912skv.v1](https://n2t.net/ark:/77985/a1arr20261wpnn388ab912skv.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Perturbative Bounds for Yang-Mills Wilson Gradient Flow: All-Coupling Energy Envelopes, Exact SU(2) Relaxation, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-1WPNN388AB912SKV (v1). https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/ https://doi.org/10.5281/zenodo.24731178

```bibtex
@article{arr_2026_1wpnn388ab912skv,
  author  = {Lluis Eriksson},
  title   = {{Non-Perturbative Bounds for Yang-Mills Wilson Gradient Flow: All-Coupling Energy Envelopes, Exact SU(2) Relaxation, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1WPNN388AB912SKV (v1)},
  url     = {https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/},
  doi     = {10.5281/zenodo.24731178},
}
```

## Abstract

We establish three cluster-expansion-free, non-perturbative theorems for Luscher's lattice Yang-Mills Wilson gradient flow on finite SU(N) lattices. First, on any finite lattice complex with m_e plaquettes per link (Lambda_fl = 4 m_e: 24 in 4D, 4 on an isolated plaquette), we prove the N-independent configuration-wise dissipation ceiling D(V) <= 2 Lambda_fl E_W(V) and uniform Hilbert-Schmidt Hessian ceiling |Hess_HS(N S_fl)| <= Lambda_fl, yielding two-sided exponential dissipation bounds and Gronwall energy envelopes e^{-2 Lambda_fl t} E_W(U) <= E_W(V(t)) <= E_W(U) - ((1 - e^{-2 Lambda_fl t})/(2 Lambda_fl)) D(U). Second, for the isolated SU(2) single-plaquette flow, we derive tan(theta(t)/2) = e^{-4t} tan(theta_0/2), the elementary beta=0 law 2 e^{-8t}(3+e^{-4t})/(1+e^{-4t})^3, a factorially convergent all-coupling Bessel-Poisson series with explicit tail bounds, and the large-t amplitude A_inf(beta) = 4 beta(I_0/I_1 - 1) - 2, proving via Chebyshev's correlation inequality that the antipodal slowing factor R_anti(beta) decreases strictly from 6 to 1 as 1 + 5/(4 beta) + O(beta^{-2}). Third, inside the 4D Bakry-Emery LSI window kappa_QCD > 0 (pure Yang-Mills and staggered QCD), we prove ||D Phi_t|| <= e^{24t}, yielding O(1/(N^2 V)) variance and Theta(N^2 V) Herbst concentration for E_W(V(t)) and Delta_t E_W, and an O(1/V) variance ceiling for t^2 E_W^phys(V(t)). All 24 benchmark rows are certified at 140-digit precision and formally verified in standalone zero-axiom Lean 4.36.0.

## Full Text

NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT
FLOW: ALL-COUPLING ENERGY ENVELOPES, EXACT SU(2) RELAXATION,
AND 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, non-perturbative theorems for Lüscher’s lat-
tice Yang–Mills Wilson gradient flow ˙Ve(t) = −ZL
e (V (t))Ve(t) on finite SU(N) lattices. First, on
any finite lattice complex with me plaquettes per link (covering periodic d-dimensional tori with
me = 2(d −1), Λﬂ= 24 in 4D, and an isolated plaquette with me = 1, Λﬂ= 4) for every N ≥2,
β ≥0, and Nf ≥0, setting Λﬂ:= 4me, we prove the N-independent configuration-wise dissipation
ceiling D(V ) ≤2ΛﬂEW (V ) and uniform Hilbert–Schmidt Hessian ceiling | HessHS(NSﬂ)(V )(η, η)| ≤
Λﬂ∥η∥2
HS, yielding exact all-coupling two-sided exponential dissipation control and Grönwall en-
ergy envelopes e−2ΛfltEW (U) ≤EW (V (t)) ≤EW (U) −1−e−2Λflt
2Λfl
D(U) (which are sharp and coincide
in the weak-coupling limit on an isolated plaquette and in 2D, and serve as conservative ceil-
ings in d ≥3). Second, for the isolated SU(2) single-plaquette Wilson flow (whose t = 0 Gibbs
marginal matches every plaquette of the static open-2D tree-gauge ensemble), we derive the ex-
act configuration-wise closed form tan(θ(t)/2) = e−4t tan(θ0/2), the elementary strong-coupling
law ⟨EW (t)⟩β=0 = 2e−8t(3 + e−4t)/(1 + e−4t)3, an exact all-coupling Bessel–Poisson series for
⟨EW (t)⟩β with explicit factorial tail bounds and no quadrature, and the exact large-t amplitude
A∞(β) = 4β(I0(β)/I1(β) −1) −2, proving via Chebyshev’s correlation inequality that the antipo-
dal critical-manifold slowing factor Ranti(β) := A∞(β)/⟨EW (0)⟩β decreases strictly from 6 (β = 0)
to 1 (β →∞) as 1 +
5
4β + O(β−2). Third, inside the 4D Bakry–Émery logarithmic Sobolev win-
dow κQCD > 0 (both pure Yang–Mills Nf = 0 and staggered QCD Nf ≥1), we prove the exact
flow-Jacobian operator norm ceiling ∥DΦt(U)∥HS→HS ≤e24t, yielding O(1/(N 2V )) variance ceilings
and Θ(N 2V ) sub-Gaussian Herbst concentration for EW (V (t)) and ∆tEW , and an O(1/V ) variance
ceiling (with Θ(V ) absolute-deviation and Θ(N 2V ) relative-deviation Herbst concentration) for the
Lüscher physical scale observable t2Ephys
W
(V (t)) at every finite flow time t ≥0. All 24 benchmark
rows (Tables 1–3) are certified at true 140-digit interval precision without black-box special func-
tions or quadrature, cross-checked by four independent pytest tests (including 4D SU(3) RK3 flow
integration and finite-difference flowed gradients), and formally verified in standalone zero-axiom
Lean 4.36.0.
1. Introduction
Lüscher’s Yang–Mills gradient flow (Wilson flow) [4, 5] has become the standard non-perturbative
smoothing and scale-setting tool in lattice QCD [2, 7]. By evolving gauge links along the steepest
descent of the Wilson plaquette action [9], the flow damps ultraviolet fluctuations over a smear-
ing radius
√
8t and defines renormalized physical scales such as t0 via the dimensionless energy
product t2⟨E(t)⟩. While perturbative expansions [5] and Monte Carlo simulations [4, 2] thoroughly
characterize the weak-coupling regime, non-perturbative analytic control of the finite-lattice flow—
both its exact configuration-wise energy decay envelopes and the statistical concentration of flowed
energy observables across an ensemble—remains scarce.
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems for
Lüscher’s canonical lattice Wilson gradient flow:
(1) All-coupling configuration-wise energy and dissipation envelopes (Theorem 2.2):
On any finite lattice Λ with me plaquettes per link (Λﬂ:= 4me, giving Λﬂ= 24 on a 4D
periodic torus and Λﬂ= 4 on an isolated plaquette), we prove the N-independent dissipation
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
ceiling D(V ) ≤2ΛﬂEW (V ) and uniform Riemannian Hessian ceiling | HessHS(NSﬂ)(V )(η, η)| ≤
Λﬂ∥η∥2
HS, establishing two-sided exponential dissipation bounds and Grönwall lower and up-
per envelopes on EW (V (t)) for every U ∈SU(N)|E|, every t ≥0, every β ≥0, and arbitrary
Nf ≥0 (sharp for me = 1 and d = 2, and conservative ceilings for d ≥3).
(2) Exact all-coupling SU(2) single-plaquette Wilson flow and antipodal slowing
(Theorem 3.1): Integrating the isolated 4-link SU(2) single-plaquette flow (whose t =
0 marginal matches every plaquette of the static open-2D tree-gauge ensemble) yields
tan(θ(t)/2) = e−4t tan(θ0/2), an elementary closed form at β = 0, a factorially conver-
gent all-coupling Bessel–Poisson series for ⟨EW (t)⟩β with explicit tail bounds, and the exact
large-t amplitude A∞(β) = 4β(I0(β)/I1(β) −1) −2. Comparing A∞(β) with ⟨EW (0)⟩β
quantifies the exact antipodal critical-manifold slowing factor Ranti(β) : 6 →1 (strictly
decreasing on [0, ∞)).
(3) 4D Bakry–Émery concentration for flowed energy observables (Theorem 4.1):
Combining the exact flow-Jacobian operator norm ceiling ∥DΦt(U)∥HS→HS ≤e24t with
the 4D Bakry–Émery logarithmic Sobolev inequality (κQCD > 0) [1, 3] yields explicit
O(1/(N2V )) variance ceilings and Θ(N2V ) sub-Gaussian Herbst concentration for EW (V (t))
and the cumulative dissipation ∆tEW = EW (U) −EW (V (t)), together with an O(1/V ) vari-
ance ceiling (and Θ(V ) absolute-deviation Herbst concentration) for t2Ephys
W
(V (t)) at every
finite flow time t ≥0.
All 24 discrete benchmark rows across Tables 1–3 are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, zero black-box Bessel functions, zero quadrature), cross-checked
by four independent pytest tests, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Configuration-Wise Energy and Dissipation Envelopes
Let Λ be a finite connected cell complex of links E and elementary 4-link plaquettes P in which
every link e ∈E belongs to exactly me ≥1 plaquettes and every plaquette □∈P traverses four
distinct links. Two canonical geometries are covered simultaneously:
• a periodic d-dimensional hypercubic torus Λ = TN1 × · · · × TNd (d ≥2, Nµ ≥3 so no
plaquette repeats a link), with V = Q
µ Nµ, |E| = dV , |P| =
d
2

V , and me = 2(d −1) (in
d = 4: |E| = 4V , |P| = 6V , me = 6);
• an isolated single plaquette (|E| = 4, |P| = 1, me = 1), whose static (t = 0) Gibbs marginal
matches that of every plaquette in an open-boundary 2D lattice in axial/tree gauge [6].
Equip the Lie algebra su(N) = {X ∈CN×N : X† = −X, Tr X = 0} (N ≥2) with the bi-
invariant Hilbert–Schmidt inner product ⟨X, Y ⟩HS := Tr(X†Y ) = −Tr(XY ) and induced product
Riemannian metric on G := SU(N)|E|, identifying TV G with su(N)|E| via right translation Xe 7→
XeVe. Let Psu(N)(A) := 1
2(A −A†) −Tr(A−A†)
2N
IN denote the orthogonal projection of A ∈CN×N
onto su(N) with respect to Re Tr(B†C).
Definition 2.1 (Wilson Action Energy Density and Lüscher Canonical Flow). Define the dimen-
sionless Wilson plaquette functional and energy density on G = SU(N)|E| by
Sﬂ(V ) :=
X
□∈P

1 −1
N Re Tr V□

,
EW (V ) :=
1
|P|Sﬂ(V ) ∈[0, 2],
(1)
and, in d = 4, the naive-continuum physical normalization Ephys
W
(V ) := 12N EW (V ) = 2N
V Sﬂ(V ).
Lüscher’s canonical lattice Wilson gradient flow [4] is the autonomous ODE on G:
˙Ve(t) = −ZL
e (V (t)) Ve(t),
Ve(0) = Ue,
ZL
e (V ) :=
X
□∋e
Psu(N)(V□,e) ∈su(N),
(2)


NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT FLOW
3
where V□,e ∈SU(N) is the oriented plaquette product starting with Ve (so replacing Ve by esXVe
replaces V□,e by esXV□,e). We denote the flow map by Φt(U) := V (t; U) and the normalized energy
dissipation rate by
D(V ) :=
1
N|P|
X
e∈E


ZL
e (V )


2
HS ≥0.
(3)
Note that for X ∈su(N) and Ve(s) = esXVe,
d
ds


s=0
N −Re Tr(esXV□,e)

= −Re Tr(XV□,e) = Re Tr
Psu(N)(V□,e)†X

=

Psu(N)(V□,e), X

HS,
so ZL(V ) = gradHS(NSﬂ)(V ), and (2) is the exact Riemannian gradient flow of NSﬂon (G, ⟨·, ·⟩HS)
(equivalently, of 2NSﬂunder the physics metric 2⟨·, ·⟩HS, where bare g2
0 = 2N/β cancels [4]).
Theorem 2.2 (All-Coupling Configuration-Wise Energy, Dissipation, and Hessian Envelopes). Let
Λﬂ:= 4me (so Λﬂ= 24 on a 4D periodic torus and Λﬂ= 4 on an isolated plaquette). For every
N ≥2, every initial configuration U ∈G, and every t ≥0:
(1) Global smoothness and exact dissipation identity: Equation (2) admits a unique
global C∞solution V (t) = Φt(U) ∈G for all t ∈R, satisfying
d
dtEW (V (t)) = −D(V (t)) = −N|P|


∇HSEW (V (t))


2
HS ≤0.
(4)
(2) N-independent dissipation ceiling and Grönwall lower envelope:
D(V ) ≤2ΛﬂEW (V )
∀V ∈G,
(5)
and consequently
EW (V (t)) ≥e−2Λﬂt EW (U)
∀t ≥0.
(6)
(3) Uniform Riemannian Hessian ceiling, dissipation envelope, and upper envelope:
For every V ∈G and every tangent vector η ∈TV G,


HessHS(NSﬂ)(V )(η, η)


 ≤Λﬂ∥η∥2
HS.
(7)
Consequently, the dissipation rate obeys the two-sided exponential envelope
D(U) e−2Λﬂt ≤D(V (t)) ≤D(U) e2Λﬂt,
(8)
and the flowed energy density obeys the non-trivial upper envelope
EW (V (t)) ≤EW (U) −1 −e−2Λﬂt
2Λﬂ
D(U).
(9)
In particular, taking expectations under any gauge-invariant probability measure µ on G
(pure Yang–Mills at any β ≥0, or dynamical QCD with arbitrary Nf ≥1) yields
e−2Λﬂt ⟨EW (0)⟩µ ≤⟨EW (t)⟩µ ≤⟨EW (0)⟩µ −1 −e−2Λﬂt
2Λﬂ
⟨D(0)⟩µ.
(10)
Proof. Since G = SU(N)|E| is compact and ZL is polynomial in V and V †, the ODE (2) has a
unique global C∞flow Φt for all t ∈R. Since ZL = gradHS(NSﬂ) = N|P| ∇HSEW , differentiating
EW (V (t)) gives
d
dtEW (V (t)) =

∇HSEW (V (t)), −ZL(V (t))

HS = −
1
N|P|
X
e∈E
∥ZL
e (V (t))∥2
HS = −D(V (t)),
proving (4).


4
LLUÍS ERIKSSON
For part (2), let W ∈SU(N) have eigenvalues {eiθj}N
j=1. Then 1
2(W −W †) is skew-Hermitian
with eigenvalues {i sin θj}N
j=1, so subtracting its trace lowers its squared Hilbert–Schmidt norm:


Psu(N)(W)


2
HS =
N
X
j=1
sin2 θj −1
N


N
X
j=1
sin θj


2
≤
N
X
j=1
(1 −cos θj)(1 + cos θj)
≤2
N
X
j=1
(1 −cos θj) = 2N

1 −1
N Re Tr W

.
Applying Cauchy–Schwarz to the me plaquettes sharing link e gives
∥ZL
e (V )∥2
HS ≤me
X
□∋e


Psu(N)(V□,e)


2
HS ≤2meN
X
□∋e

1 −1
N Re Tr V□

.
Summing over all e ∈E counts every 4-link plaquette □∈P exactly four times:
X
e∈E
∥ZL
e (V )∥2
HS ≤8meN
X
□∈P

1 −1
N Re Tr V□

= 2ΛﬂN|P| EW (V ).
Dividing by N|P| establishes (5). Combining (4) and (5) gives d
dt(e2ΛﬂtEW (V (t))) ≥0, integrating
to (6).
For part (3), consider a single plaquette h□(V ) := N −Re Tr(V1V2V †
3 V †
4 ) along a geodesic Vk(s) =
esηkVk (ηk ∈su(N)). By unitary cyclicity of the trace, Tr V□(s) = Tr(es˜η1es˜η2es˜η3es˜η4W) where
W := V□(0) ∈SU(N) and each ˜ηk ∈su(N) is unitarily conjugate to ±ηk, hence ∥˜ηk∥HS = ∥ηk∥HS.
Differentiating twice at s = 0 gives
d2
ds2


s=0
h□(V (s)) = −Re Tr




4
X
k=1
˜η2
k + 2
X
1≤j<k≤4
˜ηj ˜ηk

W

.
For any A, B ∈su(N) and W ∈SU(N), Cauchy–Schwarz in the Hilbert–Schmidt inner product
yields | Re Tr(ABW)| ≤∥A†∥HS∥BW∥HS = ∥A∥HS∥B∥HS. Hence


HessHS h□(V )(η, η)


 ≤
 4
X
k=1
∥ηk∥HS
!2
≤4
4
X
k=1
∥ηk∥2
HS.
Summing over all □∈P (each link appearing in me plaquettes) yields (7) with Λﬂ= 4me. Now
differentiate D(V (t)) =
1
N|P|∥ZL(V (t))∥2
HS along ˙V = −ZL(V )V . Using the Levi-Civita covariant
derivative D
dtZL(V (t)) = −HessHS(NSﬂ)(V (t))[ZL(V (t))], metric compatibility gives
d
dtD(V (t)) = −
2
N|P| HessHS(NSﬂ)(V (t))
ZL(V (t)), ZL(V (t))

.
Applying (7) gives | d
dtD(V (t))| ≤2ΛﬂD(V (t)), which integrates via Grönwall to (8).
Finally,
integrating D(V (s)) ≥D(U)e−2Λﬂs over s ∈[0, t] in EW (V (t)) = EW (U)−
R t
0 D(V (s)) ds proves (9),
and taking expectations gives (10).
□
Remark 2.3 (Weak-coupling sharpness for me = 1 and d = 2 vs. conservative ceilings in d ≥3).
On an isolated SU(2) plaquette (me = 1, 2Λﬂ= 8) near the identity (V□= eiθσ3, θ →0),
EW = 1 −cos θ = 1
2θ2 + O(θ4) and D = 4 sin2 θ = 4θ2 + O(θ4) = 8EW + O(θ4), so both the lower
envelope (6) and the upper envelope (9) collapse identically to e−8tEW (U) as θ →0 (and likewise
on a periodic 2D torus, where the weak-coupling Laplacian norm 8d = 16 matches 2Λﬂ= 16). By
contrast, on a periodic d-dimensional torus with d ≥3, weak-coupling gauge-field modes satisfy


NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT FLOW
5
D/EW ≤8d < 16(d −1) = 2Λﬂ(e.g. 32 < 48 in 4D), so (5)–(9) act as conservative plaquette-wise
Cauchy–Schwarz ceilings in d ≥3.
3. Exact All-Coupling SU(2) Single-Plaquette Wilson Flow and Antipodal
Slowing
We now specialize to the isolated SU(2) single-plaquette system (|E| = 4, |P| = 1, me = 1,
Λﬂ= 4) with Gibbs measure
dµβ(U) := Z(β)−1e
β
2 Tr W(U) dµH(U),
W(U) := U1U2U †
3U †
4 ∈SU(2),
(11)
whose static (t = 0) marginal agrees with that of every individual plaquette in an open-boundary 2D
lattice in axial/tree gauge [6] (while dynamical decoupling under Lüscher’s canonical link flow (2)
holds strictly for the isolated 4-link plaquette |P| = 1). Here β ≥0 and the eigenangle θ0 ∈[0, π]
of W(U) (1
2 Tr W(U) = cos θ0) has the exact Weyl class-angle density
pβ(θ0) dθ0 =
( 2
π sin2 θ0 dθ0,
β = 0,
β
πI1(β) sin2 θ0 eβ cos θ0 dθ0,
β > 0,
(12)
with modified Bessel functions In(β) := P∞
m=0
(β/2)n+2m
m!(n+m)! .
Theorem 3.1 (Exact SU(2) Single-Plaquette Wilson Flow, Closed-Form Series, and Antipodal
Slowing). Under Lüscher’s canonical 4-link gradient flow (2) on the SU(2) single plaquette:
(1) Exact configuration-wise flow: For every U ∈SU(2)4 with initial plaquette eigenangle
θ0 ∈[0, π) and every t ≥0, the flowed eigenangle θ(t) satisfies
tan
θ(t)
2

= e−4t tan
θ0
2

,
EW (θ0; t) =
2(1 −cos θ0)
e8t(1 + cos θ0) + (1 −cos θ0),
(13)
while the unstable antipodal point θ0 = π (W = −I2) is stationary with EW (π; t) ≡2.
(2) Exact strong-coupling closed form and all-coupling Bessel–Poisson series: At
β = 0 and every t ≥0,
⟨EW (t)⟩β=0 = 2e−8t(3 + e−4t)
(1 + e−4t)3
,
(14)
and the scale curve S0(t) := t2⟨EW (t)⟩β=0 attains a unique global maximum on (0, ∞) at
t∗≈0.340753 with S0(t∗) ≈0.024994. For every β > 0 and every t ≥0, with ρ(t) :=
tanh(2t) = 1−e−4t
1+e−4t ∈[0, 1),
⟨EW (t)⟩β = βe−4t
I1(β)
 
a0(β) + 2
∞
X
k=1
(−ρ(t))kak(β)
!
,
(15)
where ak(β) := 1
2Ik(β)−1
8(I|k−1|(β)+Ik+1(β))−1
4(I|k−2|(β)+Ik+2(β))+ 1
8(I|k−3|(β)+Ik+3(β))
satisfies |ak(β)| ≤
3
2Ik−3(β) ≤
3
2I0(β) (β/2)k−3
(k−3)!
for all k ≥3, so truncating (15) at any
K ≥max(3, ⌈β⌉+ 2) incurs remainder at most


2
∞
X
k=K+1
(−ρ(t))kak(β)


 ≤3I0(β) ρ(t)K+1 (β/2)K−2
(K −2)!
1 −β/2
K−1

.
(16)
(3) Exact large-t asymptotic amplitude and antipodal slowing factor: For every β ≥0
and t ≥0,
e−8t⟨EW (0)⟩β ≤⟨EW (t)⟩β ≤min

⟨EW (0)⟩β −1 −e−8t
8
⟨D(0)⟩β, e−8tA∞(β)

,
(17)


6
LLUÍS ERIKSSON
where ⟨EW (0)⟩0 = 1, ⟨D(0)⟩0 = 3, A∞(0) = 6, and for β > 0:
⟨EW (0)⟩β = 1 −I2(β)
I1(β),
A∞(β) := lim
t→∞e8t⟨EW (t)⟩β = 4β
I0(β)
I1(β) −1

−2.
(18)
The antipodal slowing factor Ranti(β) := A∞(β)/⟨EW (0)⟩β is strictly decreasing on [0, ∞)
with Ranti(0) = 6, 1 < Ranti(β) < 6 for every β > 0, and weak-coupling expansion
Ranti(β) = 1 + 5
4β + O(β−2)
(β →∞).
(19)
Proof. For part (1), conjugate W(0) = U1U2U †
3U †
4 into diagonal form W(0) = Q diag(eiθ0, e−iθ0)Q†.
Each oriented plaquette V□,e (e = 1, 2, 3, 4) is unitarily conjugate to W(t) (for e = 1, 2) or W(t)†
(for e = 3, 4, since V3, V4 enter inversely in W), and for any X ∈SU(2), Psu(2)(X) = 1
2(X −X†)
commutes with X.
Computing
˙W(t) =
d
dt(V1V2V †
3 V †
4 ) using ˙Ve = −Psu(2)(V□,e)Ve yields four
identical commuting contributions:
˙W(t) = −4 Psu(2)(W(t)) W(t) = −2
W(t) −W(t)†
W(t).
Hence W(t) preserves its eigenbasis Q and its eigenangle obeys ˙θ(t) = −4 sin θ(t). The endpoints
θ0 = 0 and θ0 = π are stationary (θ(t) ≡θ0), and for θ0 ∈(0, π) integrating
dθ
sin θ = −4 dt gives
ln tan(θ(t)/2) = ln tan(θ0/2) −4t, proving the first equality of (13) for all θ0 ∈[0, π). Substituting
1 −cos θ(t) =
2 tan2(θ(t)/2)
1+tan2(θ(t)/2) with tan2(θ0/2) = 1−cos θ0
1+cos θ0 yields the second equality of (13).
For part (2), rewrite the denominator of (13) using r(t) := tanh(4t) =
2ρ(t)
1+ρ(t)2 where ρ(t) =
tanh(2t) ∈[0, 1):
EW (θ; t) =
2(1 −cos θ)
(e8t + 1)(1 + r(t) cos θ) = (1 −r(t))
1 −cos θ
1 + r(t) cos θ.
By the Poisson kernel identity
1−ρ2
1+2ρ cos θ+ρ2 = 1+2 P∞
k=1(−ρ)k cos(kθ) and (1−tanh(4t)) cosh(4t) =
e−4t, we obtain the uniformly convergent Fourier expansion (for every t ≥0, ρ(t) < 1):
EW (θ; t) = e−4t(1 −cos θ)
 
1 + 2
∞
X
k=1
(−ρ(t))k cos(kθ)
!
.
Expanding (1 −cos θ) sin2 θ = 1
2 −1
4 cos θ −1
2 cos 2θ + 1
4 cos 3θ and integrating term by term against
1
πeβ cos θ dθ using 1
π
R π
0 cos(mθ)eβ cos θ dθ = I|m|(β) proves (15). By Soni’s monotonicity inequality [8],
0 ≤In(β) ≤Im(β) for n ≥m ≥0, and comparing the power series term-by-term ( (β/2)m+2j
j!(m+j)!
≤
(β/2)m
m!
(β/2)2j
(j!)2 ) gives Im(β) ≤I0(β) (β/2)m
m!
, so the triangle inequality yields |ak(β)| ≤3
2Ik−3(β) ≤
3
2I0(β) (β/2)k−3
(k−3)!
for all k ≥3 and geometric domination of the factorial ratios yields (16). At β = 0,
Im(0) = δm,0 and limβ→0+
β
I1(β) = 2, leaving only k ∈{0, 1, 2, 3}:
⟨EW (t)⟩β=0 = 2e−4t
1
2 + 1
4ρ −1
2ρ2 −1
4ρ3

= 1
2e−4t(1 −ρ2)(2 + ρ) = 2e−8t(3 + e−4t)
(1 + e−4t)3
,
proving (14).
For part (3), for all θ0 ∈[0, π) and t ≥0, (13) implies e8tEW (θ0; t) =
2(1−cos θ0)
(1+cos θ0)+e−8t(1−cos θ0) ↑
2 1−cos θ0
1+cos θ0 monotonically as t →∞. Since 1−cos θ0
1+cos θ0 sin2 θ0 = (1 −cos θ0)2 = 3
2 −2 cos θ0 + 1
2 cos 2θ0 is


NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT FLOW
7
smooth and bounded on [0, π], monotone convergence gives
A∞(β) = lim
t→∞e8t⟨EW (t)⟩β =
2β
πI1(β)
Z π
0
(1 −cos θ0)2eβ cos θ0 dθ0
= β
3I0(β) −4I1(β) + I2(β)

I1(β)
= 4β
I0(β)
I1(β) −1

−2,
using I2(β) = I0(β) −2
βI1(β). Combining ⟨EW (t)⟩β ≤e−8tA∞(β) with Theorem 2.2 (2Λﬂ= 8)
proves (17), where ⟨D(0)⟩β = ⟨4 sin2 θ0⟩β =
β
I1(β)( 3
2I0(β) −2I2(β) + 1
2I4(β)). Finally, at β = 0,
A∞(0) = 4
π
R π
0 (1 −cos θ)2 dθ = 6; rewriting the ratio as an expectation under the tilted probability
measure dνβ(θ) ∝(1 −cos θ) sin2 θ eβ cos θ dθ on [0, π),
Ranti(β) =
Z π
0
2
1 + cos θ dνβ(θ),
d
dβ Ranti(β) = Covνβ

2
1 + cos θ, cos θ

< 0,
strictly by Chebyshev’s correlation inequality because u 7→
2
1+u is strictly decreasing on (−1, 1] while
u 7→u is strictly increasing. Hence Ranti(β) is strictly decreasing on [0, ∞) with 1 < Ranti(β) <
Ranti(0) = 6 for every β > 0 (as
2
1+cos θ > 1 on (0, π)). As β →∞, the standard Bessel expansion
I0(β)
I1(β) = 1 +
1
2β +
3
8β2 +
3
8β3 + O(β−4) yields ⟨EW (0)⟩β =
3
2β(1 −
1
4β + O(β−2)) and A∞(β) =
3
2β(1 + 1
β + O(β−2)), establishing (19).
□
4. 4D Bakry–Émery Concentration for Flowed Wilson-Action Energy Observables
Let Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, V = N3
s Nτ, |E| = 4V , |P| = 6V , me = 6, Λﬂ= 24)
with pure-gauge Wilson action SW (U) = βSﬂ(U) (N ≥2, β ≥0). To include dynamical fermions
(Nf ≥1 staggered flavors, four continuum tastes each) self-containedly, let D(U) := mI + A(U)
(m > 0) be the standard 4D staggered Dirac operator on CNV , where A(U)† = −A(U) has matrix
elements 1
2ηµ(x)Uµ(x) along positive links and −1
2ηµ(x)Uµ(x−ˆµ)† along negative links with Kogut–
Susskind signs ηµ(x) := (−1)
∑
ν<µ xν ∈{±1} (satisfying ηµ(x −ˆµ) = ηµ(x) on even Ns, Nτ ≥4),
and let H(U) := D(U)†D(U) = m2I −A(U)2 > 0, G−(U) := H(U)−1A(U), and
dµQCD(U) := Z−1
QCD (det D(U))Nf e−SW (U) dµH(U),
(20)
where det D(U) = (det H(U))1/2 > 0 by staggered even-site chirality ϵ(x) := (−1)x1+x2+x3+x4
(ϵA(U)ϵ = −A(U)).
Define the Bakry–Émery curvature lower bound (in the Hilbert–Schmidt
metric ⟨X, Y ⟩HS = Tr(X†Y )):
κQCD := N
2 −24β
N −Nf
m + 1
2m2 .
(21)
Theorem 4.1 (4D Bakry–Émery Concentration for Flowed Energy Observables). Assume κQCD >
0 on the even 4D torus Λ = T3
Ns × TNτ (Ns, Nτ ≥4, N ≥2, Nf ≥0). Then µQCD satisfies the
logarithmic Sobolev inequality LSI(κQCD), and for every finite flow time t ≥0:
(1) Flow-Jacobian operator norm and initial-condition gradient ceiling: For every
U ∈G, the differential DΦt(U) : TUG →TΦt(U)G of Lüscher’s Wilson gradient flow obeys


DΦt(U)


HS→HS ≤e24t,
(22)
and the flowed energy density Ft(U) := EW (Φt(U)) satisfies the uniform gradient ceiling


∇U,HSFt(U)


2
HS ≤e48t
NV min
4, 8 EW (Φt(U))

≤4e48t
NV .
(23)


8
LLUÍS ERIKSSON
(2) Variance ceilings and sub-Gaussian Herbst concentration: For every t ≥0 and
every u > 0, EW (Φt(U)) obeys O(1/(N2V )) variance and Θ(N2V ) Herbst concentration,
while t2Ephys
W
(Φt(U)) = 12Nt2EW (Φt(U)) obeys an O(1/V ) variance ceiling (and Θ(V )
absolute-deviation / Θ(N2V ) relative-deviation Herbst concentration):
VarµQCD
EW (Φt(U))

≤
4e48t
κQCD NV ,
(24)
µQCD


EW (Φt(U)) −⟨EW (t)⟩QCD


 ≥u

≤2 exp

−κQCD NV u2
8e48t

,
(25)
VarµQCD
t2Ephys
W
(Φt(U))

≤576 N t4e48t
κQCD V
.
(26)
Moreover, the cumulative flow dissipation ∆tEW (U) := EW (U) −EW (Φt(U)) satisfies


∇U,HS∆tEW (U)


2
HS ≤4(1 + e24t)2
NV
,
VarµQCD
∆tEW

≤4(1 + e24t)2
κQCD NV .
Proof. On (G, ⟨·, ·⟩HS), the bi-invariant Ricci tensor equals RicHS = N
2 I. By Theorem 2.2(3) with
Λﬂ= 24, | HessHS SW (η, η)| =
β
N | HessHS(NSﬂ)(η, η)| ≤24β
N ∥η∥2
HS. When Nf ≥1, differentiating
Sf(U) := −Nf ln det D(U) twice along a constant-speed geodesic Ue(s) = esηeUe uses D−1 =
mH−1 −G−and ϵ-chiral annihilation Tr(mH−1D′′) = 0 (since D′′ = A′′ anti-commutes with ϵ) to
yield
d2
ds2


s=0
Sf(U(s)) = Nf Tr(G−D′′) + Nf Tr
(D−1D′)2
.
Since ∥D′∥2
HS = 1
2∥η∥2
HS, ∥D′′∥1 ≤∥η∥2
HS, ∥H−1∥op ≤m−2, and ∥G−∥op = supλ≥0
λ
m2+λ2 ≤
1
2m, we
obtain | HessHS Sf(η, η)| ≤Nf m+1
2m2 ∥η∥2
HS. Thus RicHS + HessHS(SW + Sf) ≥κQCDI > 0, establish-
ing LSI(κQCD) via Bakry–Émery [1].
For part (1), let U(s) be any smooth curve in G with velocity ξ ∈TUG at s = 0, and let
η(t) := DΦt(U)[ξ] = ∂sΦt(U(s))


s=0 ∈TV (t)G. By torsion-freeness of the Levi-Civita connection
along the gradient flow ˙V = −gradHS(NSﬂ)(V ), the Jacobi field η(t) obeys the exact variational
equation
D
dtη(t) = −HessHS(NSﬂ)(V (t))[η(t)].
Differentiating ∥η(t)∥2
HS and applying (7) (Λﬂ= 24) yields
d
dt∥η(t)∥2
HS = −2 HessHS(NSﬂ)(V (t))(η(t), η(t)) ≤48 ∥η(t)∥2
HS,
so Grönwall’s inequality gives ∥η(t)∥HS ≤e24t∥ξ∥HS, proving (22). Next, by the chain rule,


∇U,HSFt(U)


HS =
sup
∥ξ∥HS=1


⟨∇V,HSEW (V (t)), DΦt(U)[ξ]⟩HS


 ≤e24t 

∇V,HSEW (V (t))


HS.
We bound ∥∇V,HSEW (V )∥2
HS in two ways. First, for each W ∈SU(N), ∥Psu(N)(W)∥HS ≤
√
N, so
each of the 4V links has ∥ZL
e (V )∥HS ≤6
√
N, giving


∇V,HSEW (V )


2
HS =
1
(6NV )2
X
e∈E
∥ZL
e (V )∥2
HS ≤4V · 36N
36N2V 2 =
4
NV .
Second, by (4) and (5) (|P| = 6V , 2Λﬂ= 48), ∥∇V,HSEW (V )∥2
HS =
1
6NV D(V ) ≤
8
NV EW (V ). Taking
the minimum and multiplying by e48t establishes (23).
For part (2), Poincaré’s inequality VarµQCD(f) ≤κ−1
QCDE∥∇HSf∥2
HS and Herbst’s sub-Gaussian
concentration inequality [3] under LSI(κQCD) yield (24)–(25).
Scaling by (12Nt2)2 = 144N2t4


NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT FLOW
9
gives (26), and Minkowski’s inequality ∥∇U,HS∆tEW ∥HS ≤∥∇U,HSEW ∥HS+∥∇U,HSFt∥HS ≤
2
√
NV (1+
e24t) completes the proof.
□
5. Certified 140-Digit Benchmarks, Lean 4 Verification, and Cross-Checks
All 24 discrete benchmark rows in Tables 1–3 are certified by certify_wilson_flow.py at
true 140-digit interval precision (mp.mp.dps = mp.iv.dps = 140, zero black-box special func-
tions, zero quadrature), constructing every In(β) from its exact power series with explicit geomet-
ric tail bounds and truncating (15) at K = 140 with the rigorous factorial tail bound of Theo-
rem 3.1(2). Every displayed 6-decimal bound is outward-rounded strictly via exact integer divmod
arithmetic from scale-1012 integer enclosures in certs_wilson_flow.json. The standalone zero-
import, zero-axiom Lean 4.36.0 file WilsonFlowCerts.lean passes lean -DwarningAsError=true
with zero warnings and zero axioms, verifying all 24 rows, strict envelope ordering, exact β = 0
identities, strict monotonicity of Ranti(β), rational κQCD checks, and unified geometric constants
strictly by rfl. Four independent pytest tests pass: (1) 4D SU(3) Lüscher RK3 flow verifica-
tion of Theorem 2.2; (2) 4-link SU(2) RK3 ODE check (< 10−8) and 40,000-sample Haar–Wilson
Monte Carlo check of Theorem 3.1; (3) 4D SU(3) finite-difference Riemannian Hessian (≤24)
and flowed gradient (≤4e48t/(NV )) verification; and (4) independent 100-digit recomputation of
all 24 JSON rows.
All reproduction artifacts are archived at https://airr.science/papers/
ARR-2026-1WPNN388AB912SKV/.
Table 1. Certified 140-digit SU(2) single-plaquette Wilson gradient flow bench-
marks (Theorem 3.1): Grönwall lower bound LB = e−8t⟨EW (0)⟩β, exact ⟨EW (t)⟩β,
short-time dissipation upper bound UBdiss, late-time antipodal upper bound
UBasym = e−8tA∞(β), and scale observable t2⟨EW (t)⟩β. All entries are outward-
rounded.
β
t
LB (↓)
⟨EW (t)⟩β interval
UBdiss (↑)
UBasym (↑)
t2⟨EW (t)⟩β (↓)
0
0.00
1.000000
[1.000000, 1.000000]
1.000000
6.000000
0.000000
0
0.05
0.670320
[0.850993, 0.850994]
0.876371
4.021921
0.002127
0
0.10
0.449328
[0.707781, 0.707782]
0.793499
2.695974
0.007077
0
0.25
0.135335
[0.356167, 0.356168]
0.675751
0.812012
0.022260
0
0.50
0.018315
[0.078480, 0.078481]
0.631869
0.109894
0.019620
1
0.10
0.341402
[0.496323, 0.496324]
0.561405
1.330362
0.004963
1
0.25
0.102828
[0.223215, 0.223216]
0.448276
0.400698
0.013950
2
0.10
0.254712
[0.342126, 0.342127]
0.387990
0.658276
0.003421
2
0.25
0.076717
[0.138057, 0.138058]
0.285991
0.198269
0.008628
4
0.10
0.153649
[0.183924, 0.183925]
0.206065
0.237586
0.001839
4
0.25
0.046278
[0.064158, 0.064159]
0.128582
0.071560
0.004009
8
0.10
0.081216
[0.088847, 0.088848]
0.096163
0.097047
0.000888
Table 2. Certified 140-digit antipodal critical-manifold slowing factor Ranti(β) =
A∞(β)/⟨EW (0)⟩β flowing strictly from 6 (β = 0) to 1 (β →∞), together with initial
energy ⟨EW (0)⟩β and dissipation ⟨D(0)⟩β.
β
⟨EW (0)⟩β (↓)
⟨D(0)⟩β (↓)
A∞(β) interval
Ranti(β) interval
0
1.000000
3.000000
[6.000000, 6.000000]
[6.000000, 6.000000]
1
0.759806
2.882324
[2.960774, 2.960775]
[3.896749, 3.896750]
2
0.566872
2.598764
[1.465019, 1.465020]
[2.584389, 2.584390]
4
0.341952
1.974141
[0.528756, 0.528757]
[1.546284, 1.546285]
8
0.180750
1.228874
[0.215981, 0.215982]
[1.194912, 1.194913]
16
0.092185
0.680861
[0.100150, 0.100151]
[1.086402, 1.086403]


10
LLUÍS ERIKSSON
Table 3. Certified 4D Bakry–Émery concentration ceilings (Theorem 4.1) on L4
tori at deviation u = 0.05 (β = 0.05 for SU(3), β = 0.10 for SU(4); dynamical QCD
row has Nf = 2, m = 4). Columns ∥∇Ft∥2
HS, Var(EW (t)), 2e−cH, and Var(t2Ephys
W
)
report Theorem 4.1 upper ceilings outward-rounded upward (↑, with 0 exact at
t = 0); κQCD and cH := κQCDNV u2/(8e48t) are outward-rounded downward (↓, e.g.
4.223999 from the scale-1012 interior enclosure of exact 4.224 in row 1).
Benchmark (N, L, Nf, t)
κQCD (↓)
∥∇Ft∥2
HS (↑)
Var(EW (t)) (↑)
cH (↓)
2e−cH (↑)
Var(t2Ephys
W
) (↑)
SU(3), 84, Nf = 0, t = 0.00
1.100000
3.256e-04
2.960e-04
4.223999
2.928e-02
0
SU(3), 84, Nf = 0, t = 0.02
1.100000
8.502e-04
7.729e-04
1.617339
3.969e-01
1.603e-07
SU(3), 124, Nf = 0, t = 0.05
1.100000
7.088e-04
6.444e-04
1.939912
2.875e-01
5.220e-06
SU(3), 124, Nf = 2, t = 0.05
0.787500
7.088e-04
9.001e-04
1.388801
4.988e-01
7.291e-06
SU(3), 164, Nf = 0, t = 0.08
1.100000
9.466e-04
8.606e-04
1.452623
4.680e-01
4.568e-05
SU(4), 164, Nf = 0, t = 0.08
1.400000
7.100e-04
5.071e-04
2.465058
1.701e-01
4.786e-05
t
⟨EW (t)⟩β
0
0.1
0.2
0.3
0.4
0.5
0.0
0.2
0.4
0.6
0.8
1.0
β =0 exact
β =2 exact
min(UBdiss, UBasym)
e−8t⟨EW (0)⟩β
(a) Exact SU(2) flow ⟨EW (t)⟩β & envelopes
β
Ranti(β)
0
4
8
12
16
1
2
3
4
5
6
Exact Ranti(β)
1 +
5
4β asymptote
Table 2 rows
(b) Antipodal slowing Ranti(β) : 6 →1
Figure 1. Exact SU(2) single-plaquette Wilson gradient flow benchmarks (Theo-
rem 3.1). (a) Exact ⟨EW (t)⟩β at β = 0 (blue) and β = 2 (red) bracketed by the
matching-color Grönwall lower envelope e−8t⟨EW (0)⟩β (dotted) and piecewise up-
per envelope min(UBdiss, UBasym) (dashed), showing the crossover from short-time
dissipation control to late-time antipodal control. (b) Exact antipodal slowing fac-
tor Ranti(β) = A∞(β)/⟨EW (0)⟩β flowing strictly monotonically from 6 (β = 0) to 1
(β →∞), compared with the weak-coupling 1 + 5
4β asymptote.
6. Limitations and Scope
We state the exact boundaries of our theorems candidly:
(i) Global vs. weak-coupling flow-Jacobian growth: Theorem 2.2 holds at every coupling β ≥0
and every t ≥0, and Theorem 4.1 establishes explicit concentration ceilings for every
fixed flow time t ≥0. However, the global plaquette-wise Cauchy–Schwarz Hessian bound
HessHS(NSﬂ) ≥−24 (which is strict on T4: vertex corner cancellations restrict V□= −I to
−4d = −16, whereas −4 is attained at V□= −I on an isolated plaquette me = 1) produces
the conservative exponential factor e48t in (23)–(26), restricting practical concentration
bounds at fixed V to short-to-moderate flow times t = O( 1
48 ln(NV )) rather than the weak-
coupling t ∼L2 regime where the flow is locally contractive.
(ii) Isolated single-plaquette flow vs. multi-plaquette lattices: Theorem 3.1 solves the isolated
4-link SU(2) single-plaquette flow (|P| = 1, me = 1), whose t = 0 Gibbs marginal matches
every plaquette of the static open-2D tree-gauge ensemble; on multi-plaquette open-2D


NON-PERTURBATIVE BOUNDS FOR YANG–MILLS WILSON GRADIENT FLOW
11
lattices (interior me = 2) and periodic 4D tori (me = 6), shared links couple neighboring
plaquettes dynamically for t > 0.
(iii) Strong-coupling LSI window: Theorem 4.1 requires κQCD > 0 (hence β/N2 < 1/48, plus
heavy staggered quarks when Nf ≥1), outside the weak-coupling 4D continuum scaling
window where physical scale setting (t0) is performed.
(iv) Scope of Lean 4 verification: The standalone file WilsonFlowCerts.lean formally verifies
the 24 discrete scaled benchmark rows, envelope orderings, monotonicity of Ranti(β), ratio-
nal κQCD identities, and geometric constants in Tables 1–3, whereas the analytic proofs of
Theorems 2.2–4.1 are established mathematically in Sections 2–4.
Within these rigorous boundaries, Theorems 2.2–4.1 provide exact all-coupling Wilson gradient
flow envelopes, a fully solved SU(2) strong-to-weak flow relaxation benchmark quantifying antipodal
slowing, and explicit 4D Bakry–Émery concentration ceilings for flowed energy observables.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, Lecture Notes
in Math., 1123:177–206, 1985.
[2] Szabolcs Borsányi, Stephan Dürr, Zoltán Fodor, Christian Hoelbling, Sándor D. Katz, Stefan Krieg, Thorsten
Kurth, Laurent Lellouch, Thomas Lippert, Craig McNeile, and Kálmán K. Szabó. High-precision scale setting in
lattice QCD. JHEP, 09:010, 2012.
[3] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, Providence, RI, 2001.
[4] Martin Lüscher. Properties and uses of the Wilson flow in lattice QCD. JHEP, 08:071, 2010. Erratum: JHEP 03
(2014) 092.
[5] Martin Lüscher and Peter Weisz. Perturbative analysis of the gradient flow in non-abelian gauge theories. JHEP,
02:051, 2011.
[6] Alexander A. Migdal. Recursion equations in gauge field theories. Sov. Phys. JETP, 42:413–418, 1975.
[7] Rajamani Narayanan and Herbert Neuberger. Infinite N phase transitions in continuum Wilson loop operators.
JHEP, 03:064, 2006.
[8] R. P. Soni. On an inequality for modified Bessel functions. J. Math. and Phys., 44:406–407, 1965.
[9] Kenneth G. Wilson. Confinement of quarks. Phys. Rev. D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-1WPNN388AB912SKV/
