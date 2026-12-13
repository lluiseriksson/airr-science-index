# Exact Non-Perturbative Bounds for Gauge-Invariant Chromoelectric Flux-Tube Profiles, Michael Action Sum Rules, and 4D Bakry-Emery Flux-Tube Concentration in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/](https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/ARR-2026-3N42NANM3K86HTDN-v1.pdf](https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/ARR-2026-3N42NANM3K86HTDN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3N42NANM3K86HTDN` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** chromoelectric flux tube, Michael action sum rules, plaquette-Polyakov correlator, Riccati barrier inequality, large-N factorization, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.53/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24671509](https://doi.org/10.5281/zenodo.24671509) · **ARK:** [ark:/77985/a1arr20263n42nanm3k86htdn.v1](https://n2t.net/ark:/77985/a1arr20263n42nanm3k86htdn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Gauge-Invariant Chromoelectric Flux-Tube Profiles, Michael Action Sum Rules, and 4D Bakry-Emery Flux-Tube Concentration in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-3N42NANM3K86HTDN (v1). https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/ https://doi.org/10.5281/zenodo.24671509

```bibtex
@article{arr_2026_3n42nanm3k86htdn,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Gauge-Invariant Chromoelectric Flux-Tube Profiles, Michael Action Sum Rules, and 4D Bakry-Emery Flux-Tube Concentration in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3N42NANM3K86HTDN (v1)},
  url     = {https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/},
  doi     = {10.5281/zenodo.24671509},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the gauge-invariant chromoelectric flux-tube profile rho_p(r) = Cov(W_r, Pi(p))/C_av(r) surrounding a static quark-antiquark pair in SU(N) lattice gauge theory and dynamical lattice QCD (N >= 2): (1) exact anisotropic electric/magnetic, isotropic, and UV-self-energy-free difference Michael lattice action sum rules plus unconditional Popoviciu covariance ceilings; (2) exact 2D SU(2) infinite-cylinder zero-transverse-width flux tube with interior excess rho_in(beta) = (1-u^2)/u - 3/beta > 0, a 3-line Riccati barrier proving 0 < beta*rho_in(beta) < 1 for all beta > 0, and an intermediate-coupling peak of beta^2*rho_in(beta) strictly above its exact g^4 asymptote 3/2; and (3) 4D Bakry-Emery O(1/N^2) large-N factorization ceilings and dynamical QCD spatially averaged estimator concentration at per-spatial-site Herbst rate c_F = N*kappa_QCD/(8 N_tau + 28). All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR GAUGE-INVARIANT
CHROMOELECTRIC FLUX-TUBE PROFILES, MICHAEL ACTION SUM
RULES, AND 4D BAKRY–ÉMERY FLUX-TUBE CONCENTRATION IN SU(N)
LATTICE GAUGE THEORY AND QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the
gauge-invariant chromoelectric flux-tube profile ρp(r) = Cov(Wr, Π(p))/Cav(r) (Wr := Re(Φ(0)Φ(r)))
surrounding a static quark–antiquark pair in SU(N) lattice gauge theory and dynamical lattice QCD
(N ≥2) on periodic Euclidean tori Λ = TNτ × Td−1
Ns . First (Theorem 2.1), at every gauge coupling
β > 0 in pure SU(N) Wilson gauge theory, differentiating ln Cav(r) yields the exact Michael lat-
tice action sum rule P
p∈P ρp(r) = −Nτ∂βFQ ¯
Q(r, β) (with an exact anisotropic electric–magnetic
splitting and UV-self-energy-free difference sum rule), together with unconditional all-coupling
Popoviciu covariance ceilings | Cov(Re(Φ(0)Φ(r)), Π(p))| ≤1 and | Cov(|Φ(0)|2, Π(p))| ≤1
2. Sec-
ond (Theorem 3.1), in 2D SU(2) Wilson Yang–Mills on the infinite spatial cylinder (Ns →∞),
exact axial-gauge integration yields a zero-transverse-width flux tube: ρ(2D)
p
(r) ≡0 outside the
Nτ × r strip and ρin(β) = u′(β)/u(β) = 1−u(β)2
u(β)
−3
β > 0 (u(β) = I2(β)/I1(β)) identically on every
interior plaquette. A three-line Riccati barrier proves 0 < βρin(β) < 1 for all β > 0 (interpolat-
ing from 1 as β →0+ to 0 as β →∞), while the weak-coupling invariant β2ρin(β) rises from 0,
overshoots its exact g4 asymptote 3
2 to an intermediate-coupling peak (≥1.785606 at β = 4), and
decays to
3
2 from above as β →∞. Third (Theorem 4.1), inside the 4D Bakry–Émery window
(γ = β/N 2 < 1/48), pure SU(N) Yang–Mills obeys the O(1/N 2) large-N factorization ceilings
| Cov(Wr, Π(p))| ≤
√8Nτ
NκYM (r̸ = 0) and | Cov(|Φ(0)|2, Π(p))| ≤
4√Nτ
NκYM ; in full dynamical 4D QCD
(Nf staggered flavors, κQCD > 0), the spatially averaged plaquette–Polyakov estimator b
F(r, ∆)
obeys ∥∇b
F∥2
HS ≤
4Nτ +14
NVs
, Vs Var( b
F) ≤
4Nτ +14
NκQCD , and Herbst sub-Gaussian concentration at per-
spatial-site rate cF =
NκQCD
8Nτ +28 (exponent −cF Vst2).
Analytic proofs appear in Sections 2–4; 22
discrete benchmark rows are certified in 140-digit mpmath.iv arithmetic (zero black-box special
functions, zero quadrature) and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
Direct lattice measurements of the chromoelectric and chromomagnetic field distributions around
static quark–antiquark sources rely on connected correlators between a Polyakov-loop pair (or
Wilson loop) and a local plaquette probe Π(p) = 1
N Re Tr Up [2, 3]. Integrating this local profile over
all plaquettes recovers the Michael lattice action sum rules linking the field energy stored inside the
flux tube to coupling derivatives of the static interquark free energy [6, 7]. Despite extensive Monte
Carlo studies, rigorous non-perturbative bounds controlling the magnitude, scaling, and statistical
concentration of connected plaquette–Polyakov flux-tube estimators without cluster expansions
remain scarce.
In this paper we establish three cluster-expansion-free non-perturbative theorems on periodic
Wilson lattices [9, 4]:
(1) All-coupling Michael action sum rules and Popoviciu covariance ceilings (Theo-
rem 2.1): At every β > 0 and N ≥2, we prove the exact Michael sum rule P
p∈P ρp(r) =
−Nτ∂βFQ ¯Q(r, β), its anisotropic electric/magnetic split, its UV-self-energy-free difference
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
form, and unconditional covariance ceilings | Cov(Wr, Π(p))| ≤1 and | Cov(|Φ(0)|2, Π(p))| ≤
1
2.
(2) Exact 2D SU(2) flux-tube profile, Riccati bound, and intermediate-coupling peak
(Theorem 3.1): Exact axial-gauge integration yields a zero-transverse-width flux tube
with interior plaquette excess ρin(β) = 1−u(β)2
u(β)
−3
β > 0, a three-line Riccati barrier proof
of 0 < βρin(β) < 1 for all β > 0, and an intermediate-coupling overshoot of β2ρin(β) above
its exact weak-coupling asymptote 3
2.
(3) 4D Bakry–Émery large-N factorization and dynamical QCD flux-tube concen-
tration (Theorem 4.1):
Inside the Bakry–Émery window [1, 5], we prove O(1/N2)
large-N suppression of the connected plaquette–Polyakov covariance and volume-uniform
O(1/(N2Vs)) variance and Herbst sub-Gaussian concentration for the spatially averaged
estimator bF(r, ∆) in full dynamical 4D lattice QCD.
2. All-Coupling Michael Action Sum Rules and Popoviciu Ceilings
Let Λ = TNτ ×Td−1
Ns (d ≥2, Nτ ≥2, Ns ≥4 even, Vs = Nd−1
s
, V = NτVs, |E| = dV ) carry gauge
links U ∈SU(N)|E| (N ≥2) with normalized Haar measure dU. Write Π(p) := 1
N Re Tr Up ∈[−1, 1]
for each unoriented plaquette p ∈P = Pτ ⊔Ps (partitioned into timelike electric plaquettes Pτ and
spacelike magnetic plaquettes Ps), and consider the anisotropic Wilson action
(1)
SW (U; βτ, βs) := βτ
X
p∈Pτ
1 −Π(p)

+ βs
X
p∈Ps
1 −Π(p)

,
which reduces to the isotropic Wilson action SW (U; β) = β P
p∈P (1 −Π(p)) at βτ = βs = β > 0
(γ := β/N2). For spatial sites x ∈Td−1
Ns , let Φ(x) := 1
N Tr QNτ−1
τ=0
U(x,τ),d ∈C (|Φ(x)| ≤1), define
the real-part two-point observable
(2)
Wr(U) := Re
Φ(0) Φ(r)

∈[−1, 1],
Cav(r) :=

Wr

,
and, whenever Cav(r) > 0 (which holds unconditionally for every on-axis r = (r, 0⊥) at every β > 0
by spatial transfer-matrix positivity), define the static Q ¯Q free energy FQ ¯Q(r) := −1
Nτ ln Cav(r)
and the gauge-invariant flux-tube profile [2, 3]
(3)
ρp(r) :=

Wr Π(p)

Cav(r)
−

Π(p)

= Cov
Wr, Π(p)

Cav(r)
.
Note that in Euclidean signature the Wick rotation EMink
j
= iEEucl
j
gives schematically 1−Π(pτ) ∝
−a4(EMink
j
)2 (up to the positive g2/(2N) color-coupling prefactor), so a positive Minkowskian
chromoelectric field excess inside the flux tube corresponds to ρpτ (r) > 0 (enhanced plaquette trace
/ reduced Euclidean action density).
Theorem 2.1 (All-Coupling Michael Action Sum Rules and Popoviciu Covariance Ceilings). For
pure SU(N) Wilson gauge theory (N ≥2) on Λ = TNτ × Td−1
Ns
(d ≥2, Nτ ≥2, Ns ≥4 even) at
every βτ, βs > 0 (and isotropically at every β > 0):
(1) Exact Michael electric/magnetic and difference sum rules: For every separation
r ∈Td−1
Ns
with Cav(r) > 0,
X
p∈Pτ
ρp(r) = −Nτ∂βτ FQ ¯Q(r),
X
p∈Ps
ρp(r) = −Nτ∂βsFQ ¯Q(r),
(4)
X
p∈P
ρp(r) = −Nτ∂βFQ ¯Q(r),
X
p∈P
ρp(r) −ρp(0)

= −Nτ∂β
FQ ¯Q(r) −FQ ¯Q(0)

.
(5)


CHROMOELECTRIC FLUX-TUBE PROFILES, MICHAEL SUM RULES, AND 4D CONCENTRATION
3
(2) Unconditional all-coupling Popoviciu covariance ceilings: Uniformly for all βτ, βs ≥
0, N ≥2, d ≥2, Λ, r ∈Td−1
Ns , and p ∈P,
(6)


Cov
Wr, Π(p)


 ≤1,


Cov
|Φ(0)|2, Π(p)


 ≤1
2.
Proof. For part (1), because Wr is independent of (βτ, βs) and ∂βτ (−SW ) = P
p∈Pτ (Π(p) −1),
differentiating Cav(r) = Z−1 R
Wre−SW dU yields
∂Cav(r)
∂βτ
=
X
p∈Pτ

Wr Π(p)

−

Wr

Π(p)

= Cav(r)
X
p∈Pτ
ρp(r).
Dividing by Cav(r) > 0 gives P
p∈Pτ ρp(r) = ∂βτ ln Cav(r) = −Nτ∂βτ FQ ¯Q(r), and identically for βs,
proving (4). Setting βτ = βs = β sums both identities into the isotropic Michael sum rule, and
subtracting r = 0 cancels the static quark self-energy contribution, proving (5).
For part (2), any real random variable X ∈[a, b] obeys Popoviciu’s variance bound Var(X) ≤
1
4(b −a)2. Since Π(p) ∈[−1, 1] and Wr ∈[−1, 1], both satisfy Var(Π(p)) ≤1 and Var(Wr) ≤
1; at r = 0, W0 = |Φ(0)|2 ∈[0, 1] obeys Var(|Φ(0)|2) ≤
1
4.
Cauchy–Schwarz | Cov(X, Y )| ≤
p
Var(X) Var(Y ) immediately proves (6).
□
3. Exact 2D SU(2) Flux-Tube Profile, Riccati Bound, and Intermediate Peak
Consider d = 2 pure SU(2) Wilson Yang–Mills (N = 2, β > 0) on the infinite spatial cylinder
TNτ × Z (Nτ ≥2, obtained as the limit L →∞of TNτ × [−L, L] with free spatial boundaries, or
Ns →∞of the periodic torus). In 2D every plaquette is timelike (P = Pτ), and the single-plaquette
expectation value is
(7)
u(β) :=

Π(p)

1p = I2(β)
I1(β) ∈(0, 1),
where Iν(β) are modified Bessel functions [8]. For a static Q ¯Q pair at x = 0 and x = r ≥1, denote
by Sr := {0, 1, . . . , r −1} × {0, . . . , Nτ −1} the interior rectangular plaquette strip between the two
Polyakov loops.
Theorem 3.1 (Exact 2D SU(2) Flux-Tube Profile, Riccati Barrier, and Intermediate Peak). For
2D SU(2) Wilson Yang–Mills on the infinite spatial cylinder at every β > 0, Nτ ≥2, and r ≥1:
(1) Zero transverse width and exact interior profile: For every plaquette p = (x, τ),
(8)
ρ(2D)
p
(r) =





ρin(β) := u′(β)
u(β) = 1 −u(β)2
u(β)
−3
β > 0,
p ∈Sr,
0,
p /∈Sr.
In particular, the flux tube has zero transverse width and obeys the exact Michael action
sum rule P
p ρ(2D)
p
(r) = Nτr ρin(β) = −Nτ∂βF (2D)
Q ¯Q (r, β).
(2) Global Riccati barrier bound: For every β > 0,
(9)
0 < β ρin(β) < 1,
lim
β→0+ β ρin(β) = 1,
lim
β→∞β ρin(β) = 0.
(3) Weak-coupling g4 asymptote and intermediate-coupling overshoot: As β →∞,
(10)
β2 ρin(β) = 3
2 + 3
2β + O(β−2) −→3
2,
approaching 3
2 strictly from above. Because limβ→0+ β2ρin(β) = 0 and β2ρin(β) > 3
2 for all
large β (with certified value 42ρin(4) ≥1.785606 > 3
2), β 7→β2ρin(β) attains an intermediate-
coupling maximum strictly exceeding its weak-coupling asymptote 3
2.


4
LLUÍS ERIKSSON
Proof. For part (1), on TNτ × [−L, L] (L > r) with inhomogeneous per-plaquette couplings {βp},
gauge-fixing all spatial links Ux ≡I2 makes all plaquette variables Wp = Uτ(x, τ)Uτ(x + 1, τ)†
mutually independent with density proportional to eβpΠ(p), and completely independent of the
column-0 links {Uτ(0, τ)}. As each plaquette satisfies E[Wp] = u(βp)I2 and P(0) is Haar-distributed
(E[| Tr P(0)|2] = 1), conditioning on {Uτ(0, τ)} yields the exact inhomogeneous correlator
C(2D)
av
(r; {βp}) = 1
4
Y
p∈Sr
u(βp).
Differentiating ln C(2D)
av
(r; {βp}) with respect to βp and setting βp = β immediately yields ρ(2D)
p
(r) =
0 for p /∈Sr and ρ(2D)
p
(r) = u′(β)/u(β) for p ∈Sr. Because u′(β) = Var1p(cos θ) > 0, ρin(β) > 0.
Using the exact Bessel identities I′
1(β) = I2(β) + 1
βI1(β) and I′
2(β) = I1(β) −2
βI2(β), we obtain the
Riccati equation
(11)
u′(β) = I′
2I1 −I2I′
1
I2
1
= 1 −3
β u(β) −u(β)2,
dividing which by u(β) proves (8).
For part (2), define the barrier function g(β) := u(β)2 + 4
βu(β) −1 for β > 0. From I1(β) =
β
2 (1 + β2
8 + O(β4)) and I2(β) =
β2
8 (1 + β2
12 + O(β4)), we have u(β) =
β
4 (1 −β2
24 + O(β4)), so
g(β) = β2
16 + (1 −β2
24) −1 + O(β4) = β2
48 + O(β4) > 0 for all suﬀiciently small β > 0, and βρin(β) =
1 −O(β2) →1. At any point β0 > 0 where g(β0) = 0, we have 1 −u(β0)2 =
4
β0 u(β0), so (11) gives
u′(β0) = u(β0)
β0 , and differentiating g yields
g′(β0) = 2u(β0)u′(β0) + 4
β0
u′(β0) −4
β2
0
u(β0) = 2u(β0)2
β0
> 0.
Hence g can never cross zero from above to below, so g(β) > 0 for all β > 0. Rearranging g(β) > 0
gives 1 −u2 < 4
βu, i.e., βρin(β) = β(1−u2)
u
−3 < 1 for all β > 0, proving (9).
For part (3), the Hankel asymptotic expansion Iν(β) =
eβ
√2πβ
1−4ν2−1
8β
+ (4ν2−1)(4ν2−9)
128β2
+O(β−3)

gives u(β) = 1 −
3
2β +
3
8β2 + O(β−3), so the Riccati equation (11) yields u′(β) = 1 −3
βu −u2 =
3
2β2 −
3
4β3 + O(β−4) directly and
ρin(β) = u′(β)
u(β) =
3
2β2

1 −1
2β + O(β−2)
 
1 + 3
2β + O(β−2)

=
3
2β2

1 + 1
β + O(β−2)

,
proving (10) and the overshoot above 3
2 (hence existence of a global maximum on (0, ∞) by conti-
nuity and limβ→0+ β2ρin(β) = 0).
□
4. 4D Bakry–Émery Flux-Tube Factorization and Dynamical QCD Concentration
On the 4D periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, Vs = N3
s , V = NτVs, |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I). Recall the pure-gauge curvature
margin κYM := N( 1
2 −24γ) (γ := β/N2) and, for Nf degenerate dynamical staggered quark flavors
of bare mass m > 0—Dirac operator D0 = mI + K0, where (K0ψ)(x) := 1
2
P4
µ=1 ηµ(x)(Ux,µψ(x +
ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)) satisfies K†
0 = −K0, {ϵ, K0} = 0, and dµdyn ∝e−SW (det D0)Nf dU—the
dynamical curvature margin
(12)
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .


CHROMOELECTRIC FLUX-TUBE PROFILES, MICHAEL SUM RULES, AND 4D CONCENTRATION
5
Fix a spatial separation r ∈T3
Ns and a spatial displacement ∆∈T3
Ns, let px+∆denote the timelike
(1, 4) plaquette at site (x + ∆, τ = 0), write Wx,r := Re(Φ(x)Φ(x + r)), and define the spatially
averaged plaquette–Polyakov flux-tube estimator
(13)
bF(r, ∆) := 1
Vs
X
x∈T3
Ns
Wx,r Π(px+∆),
whose expectation value equals ⟨Wr Π(p∆)⟩by spatial translation invariance.
Theorem 4.1 (4D Bakry–Émery Large-N Flux-Tube Factorization and Concentration). Let Λ =
TNτ × T3
Ns (Nτ, Ns ≥4 even, N ≥2).
(1) Connected plaquette–Polyakov covariance ceilings and O(1/N2) large-N factor-
ization: In pure 4D SU(N) Yang–Mills whenever κYM > 0 (and identically in dynamical
4D QCD with κYM replaced by κQCD > 0), for every plaquette p ∈P and uniformly in
Vs = N3
s :


Cov
Wr, Π(p)


 ≤
√8Nτ
NκYM
=
2√2Nτ
N2( 1
2 −24γ)
(r̸ = 0),
(14)


Cov
|Φ(0)|2, Π(p)


 ≤4√Nτ
NκYM
=
4√Nτ
N2( 1
2 −24γ).
(15)
Combined with Theorem 2.1(2),


Cov(Wr, Π(p))


 ≤min
1,
√8Nτ
NκYM

, which decays at exact
large-N factorization rate O(1/N2) at fixed γ < 1/48.
(2) Dynamical 4D QCD flux-tube estimator concentration: Whenever κQCD > 0, the
spatially averaged estimator (13) satisfies the pointwise gradient ceiling
(16)


∇bF(r, ∆)


2
HS ≤4Nτ + 14
NVs
for every U ∈SU(N)|E|, and hence the volume-uniform variance ceiling and Herbst sub-
Gaussian tail bound
(17)
Vs Varµdyn
 bF(r, ∆)

≤4Nτ + 14
NκQCD
,
µdyn


 bF(r, ∆) −E bF


 ≥t

≤2 exp
−cF Vst2
for all t > 0, with exact per-spatial-site Herbst rate cF := NκQCD
8Nτ+28 (scaling as Θ(N2) at large
N).
Proof. In d = 4 (Nτ, Ns ≥4 even), Ric = N
2 I; each link touches 2(d −1) = 6 unoriented pla-
quettes and Cauchy–Schwarz across the 4 plaquette links gives | Hess SW [X, X]| ≤24β
N ∥X∥2
HS =
24γN∥X∥2
HS. For each staggered flavor, disjointness of the 2|E| hopping blocks yields ∥K′
0∥2
HS =
1
2∥X∥2
HS and ∥K′′
0 ∥1 ≤∥X∥2
HS, while chiral trace annihilation kills Tr(m(m2I −K2
0)−1K′′
0 ), giving
| Hess(−ln det D0)[X, X]| ≤(∥D−1
0 ∥2
op∥K′
0∥2
HS + ∥(m2I −K2
0)−1K0∥op∥K′′
0 ∥1) ≤m+1
2m2 ∥X∥2
HS. Thus
Bakry–Émery yields LSI(κYM) in pure Yang–Mills and LSI(κQCD) in dynamical QCD [1], together
with the Poincaré inequality Var(f) ≤κ−1E[∥∇f∥2
HS].
For part (1), any single link e ∈p enters Π(p) =
1
N Re Tr Up via ∂XeΠ(p) =
1
N Re Tr(QeXe)
(Qe ∈SU(N), ∥Qe∥HS =
√
N), giving |∂XeΠ(p)| ≤
1
√
N ∥Xe∥HS and hence ∥∇Π(p)∥2
HS ≤
4
N over
the 4 links of p. For r̸ = 0, Wr = Re(Φ(0)Φ(r)) depends on 2Nτ disjoint temporal links (Nτ at 0
and Nτ at r); since |Φ| ≤1, each link contributes |∂XeWr| ≤
1
√
N ∥Xe∥HS, so ∥∇Wr∥2
HS ≤2Nτ
N . For
r = 0, W0 = |Φ(0)|2 depends on Nτ temporal links with product-rule factor 2, giving ∥∇W0∥2
HS ≤
4Nτ
N .
Applying Cauchy–Schwarz and the Poincaré inequality (| Cov(f, g)| ≤
p
Var(f) Var(g) ≤


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit 2D SU(2) infinite-cylinder chromoelectric flux-tube
interior profile ρin(β) = 1−u2
u
−3
β (u = I2/I1), Riccati-bounded invariant βρin(β) ∈
(0, 1), and weak-coupling invariant β2ρin(β) peaking above its asymptote 3
2 near
β = 4 (Theorem 3.1, outward-rounded to 6 decimals).
β
u(β) = I2/I1
ρin(β)
β ρin(β)
β2 ρin(β)
1/2
[0.123717, 0.123718]
[1.959184, 1.959185]
[0.979592, 0.979593]
[0.489796, 0.489797]
1
[0.240193, 0.240194]
[0.923112, 0.923113]
[0.923112, 0.923113]
[0.923112, 0.923113]
2
[0.433127, 0.433128]
[0.375661, 0.375662]
[0.751323, 0.751324]
[1.502647, 1.502648]
3
[0.567923, 0.567924]
[0.192876, 0.192877]
[0.578629, 0.578630]
[1.735887, 1.735888]
4
[0.658047, 0.658048]
[0.111600, 0.111601]
[0.446401, 0.446402]
[1.785606, 1.785607]
5
[0.719340, 0.719341]
[0.070821, 0.070822]
[0.354107, 0.354108]
[1.770537, 1.770538]
8
[0.819249, 0.819250]
[0.026380, 0.026381]
[0.211040, 0.211041]
[1.688325, 1.688326]
12
[0.877849, 0.877850]
[0.011298, 0.011299]
[0.135585, 0.135586]
[1.627024, 1.627025]
κ−1q
E[∥∇f∥2
HS]E[∥∇g∥2
HS]) gives 1
κ
q
2Nτ
N · 4
N =
√8Nτ
Nκ
for r̸ = 0 and 1
κ
q
4Nτ
N · 4
N = 4√Nτ
Nκ
for r = 0,
proving (14)–(15).
For part (2), decompose all links entering bF(r, ∆) into four disjoint sets (using Nτ, Ns ≥4 to
prevent wraparound self-overlap):
• Vs spatial x1-links at τ = 0 and Vs spatial x1-links at τ = 1: each appears in exactly
1 plaquette px+∆and 0 Polyakov loops, so |∂Xe bF| ≤
1
√
NVs ∥Xe∥HS (since |Wx,r| ≤1),
contributing 2Vs ·
1
NV 2
s =
2
NVs .
• Vs(Nτ −1) temporal links e = ((y, τ), 4) at τ ∈{1, . . . , Nτ −1}: each appears in 0 plaquettes
px+∆and in at most 2 Polyakov summands (x = y and x = y−r, collapsing to one summand
with product-rule factor 2 when r = 0), giving |∂Xe bF| ≤
2
√
NVs ∥Xe∥HS (since |Π(p)|, |Φ| ≤1)
and contributing Vs(Nτ −1) ·
4
NV 2
s = 4(Nτ−1)
NVs
.
• Vs temporal links e = ((y, 0), 4) at τ = 0: each appears in 2 adjacent plaquettes (py and
py−ˆe1) and in the Polyakov summands as above, so by the triangle inequality |∂Xe bF| ≤
2+2
√
NVs ∥Xe∥HS =
4
√
NVs ∥Xe∥HS, contributing Vs ·
16
NV 2
s =
16
NVs .
Summing these disjoint contributions yields ∥∇bF∥2
HS ≤
2+4(Nτ−1)+16
NVs
=
4Nτ+14
NVs
, proving (16).
Applying the Poincaré inequality and Herbst’s sub-Gaussian concentration inequality [5] (µdyn(|f −
Ef| ≥t) ≤2 exp(−κQCD
2L2 t2) with L2 = 4Nτ+14
NVs
) proves (17).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_flux_tube.py in true 140-
digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special functions
and zero quadrature: I1(β) and I2(β) are enclosed from exact power series plus geometric tail re-
mainders. Every bound is rounded outward at scale 1012 (archived in certs_flux_tube.json) and
outward to 6 decimals in Tables 1–3. The standalone zero-import Lean 4.36.0 file FluxTubeCerts.lean
checks all 22 scaled rows, the Riccati bound 0 < βρin(β) < 1, the peak of β2ρin(β) at β = 4 above
3
2, and 4D large-N decay across 7 theorems under lean -DwarningAsError=true with 0 sorry
and 0 axioms (analytic proofs are in Sections 2–4). Four independent pytest checks cross-check
Table 1 via 64-point Gauss–Legendre Weyl quadrature, validate the Michael sum rule by central
finite differences, verify the 4D gradient bounds (including (16)) by finite differences across all link
classes, and recompute all 22 JSON rows at 100-digit precision.


CHROMOELECTRIC FLUX-TUBE PROFILES, MICHAEL SUM RULES, AND 4D CONCENTRATION
7
Table 2. Certified 140-digit pure 4D SU(N) Yang–Mills (Nτ = 4) Bakry–Émery
connected plaquette–Polyakov covariance ceilings displaying O(1/N2) large-N fac-
torization (Theorem 4.1(1); for N ≤4 Theorem 2.1(2) provides the tighter Popoviciu
cap 1 and 1
2, whereas for N ≥6 Bakry–Émery improves strictly below 1).
N
γ
κYM ≥
| Cov(Wr, Π(p))| ≤(r̸ = 0)
| Cov(|Φ(0)|2, Π(p))| ≤
3
1/200
1.139999
1.654051
2.339182
3
1/100
0.779999
2.417460
3.418804
4
1/100
1.040000
1.359821
1.923077
6
1/100
1.559999
0.604365
0.854701
8
1/100
2.080000
0.339956
0.480770
8
1/60
0.799999
0.883884
1.250001
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2, Nτ = 4)
connected flux-tube covariance ceiling | Cov(Wr, Π(p))| ≤
√8Nτ
NκQCD , spatially averaged
estimator variance ceiling Vs Var( bF(r, ∆)) ≤4Nτ+14
NκQCD , and Herbst rate cF = NκQCD
8Nτ+28
(Theorem 4.1).
N
γ
m
κQCD ≥
| Cov(Wr, Π(p))| ≤
Vs Var( b
F) ≤
cF ≥
3
1/200
3
0.695555
2.710953
14.376997
0.034777
3
1/100
3
0.335555
5.619392
29.801325
0.016777
3
1/100
4
0.467499
4.033408
21.390375
0.023374
3
1/80
4
0.287499
6.558672
34.782609
0.014374
4
1/100
3
0.595555
2.374613
12.593284
0.039703
4
1/100
4
0.727500
1.943937
10.309279
0.048500
6
1/100
3
1.115555
0.845148
4.482072
0.111555
8
1/100
3
1.635555
0.432335
2.292799
0.218074
β
2D Flux-Tube Invariants
0
2
4
6
8
10
12
0
0.5
1.0
1.5
2.0
asymptote 3/2
β2ρin(β)
βρin(β) < 1
(a) 2D SU(2) Flux-Tube Peak
N
4D Flux-Tube Bounds
3
4
6
8
0
0.5
1.0
1.5
2.0
2.5
3.0
Popoviciu cap 1
YM | Cov | cap
Dyn. QCD 10 cF
(b) 4D Large-N Bounds (γ =
1
100, Nτ = 4)
Figure 1. (a) Exact 2D SU(2) chromoelectric flux-tube invariants βρin(β) ∈(0, 1)
and β2ρin(β) (Table 1), exhibiting an intermediate-coupling peak near β = 4 strictly
above the weak-coupling asymptote 3
2 (Theorem 3.1). (b) Large-N O(1/N2) decay
of the pure 4D Yang–Mills connected plaquette–Polyakov covariance ceiling below
the Popoviciu cap 1 (Table 2) alongside the Θ(N2) growth of the dynamical 4D
QCD (Nf = 2, m = 3) Herbst rate 10 cF (Table 3, Theorem 4.1).


8
LLUÍS ERIKSSON
6. Scope and Limitations
(1) Zero transverse width in 2D vs. roughening in d ≥3: The zero transverse width
of ρ(2D)
p
(r) in Theorem 3.1 is exact in 2D where no transverse spatial plaquettes exist; in
d ≥3, transverse quantum fluctuations broaden the chromoelectric flux tube (logarithmic
roughening in the confining phase), which is not constrained by Theorem 2.1 or Theorem 4.1.
(2) Lattice units and renormalization: The Michael sum rules (4)–(5) and plaquette pro-
files ρp(r) are exact bare lattice identities; continuum flux-tube energy densities require the
lattice beta-function factor a ∂β
∂a [6, 7].
(3) Strong-coupling Bakry–Émery window: Theorem 2.1 holds at every β > 0, whereas
Theorem 4.1 operates strictly inside the strong-coupling Bakry–Émery window (γ < 1/48,
heavy staggered quarks for Nf > 0).
Proving 4D flux-tube formation, string tension,
or a continuum 4D Yang–Mills mass gap at weak coupling remains completely open; no
continuum mass-gap claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. A. Di Giacomo, M. Maggiore, and Š. Olejník, Confinement and chromoelectric flux tubes in lattice QCD, Nuclear
Physics B 347 (1990), no. 1–2, 441–460.
3. Richard W. Haymaker and Jacek Wosiek, Distribution of the color fields around static quarks: Lattice sum rules,
Physical Review D 43 (1991), no. 8, 2676–2690.
4. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
5. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
6. C. Michael, Lattice action sum rules, Nuclear Physics B 280 (1987), 13–24.
7.
, Lattice sum rules for the colour fields, Physical Review D 53 (1996), no. 7, 4102–4105.
8. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-3N42NANM3K86HTDN/
