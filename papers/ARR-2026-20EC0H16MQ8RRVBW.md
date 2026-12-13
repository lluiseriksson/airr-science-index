# Exact Non-Perturbative Bounds for Lattice QCD Equation of State, Conformal Trace Anomaly, Speed-of-Sound Ceilings, and Pressure-Energy Concentration in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/](https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/ARR-2026-20EC0H16MQ8RRVBW-v1.pdf](https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/ARR-2026-20EC0H16MQ8RRVBW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-20EC0H16MQ8RRVBW` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice QCD equation of state, conformal trace anomaly, speed of sound bound, 2D SU(2) torus thermodynamics, Riccati Bessel monotonicity, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.45/10 (3★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731205](https://doi.org/10.5281/zenodo.24731205) · **ARK:** [ark:/77985/a1arr202620ec0h16mq8rrvbw.v1](https://n2t.net/ark:/77985/a1arr202620ec0h16mq8rrvbw.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Equation of State, Conformal Trace Anomaly, Speed-of-Sound Ceilings, and Pressure-Energy Concentration in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-20EC0H16MQ8RRVBW (v1). https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/ https://doi.org/10.5281/zenodo.24731205

```bibtex
@article{arr_2026_20ec0h16mq8rrvbw,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Equation of State, Conformal Trace Anomaly, Speed-of-Sound Ceilings, and Pressure-Energy Concentration in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-20EC0H16MQ8RRVBW (v1)},
  url     = {https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/},
  doi     = {10.5281/zenodo.24731205},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the finite-temperature equation of state, conformal trace anomaly, speed of sound squared c_s^2, and bare thermal plaquette concentration in SU(N) lattice gauge theory and dynamical lattice QCD (N >= 2): (1) all-coupling positive semidefiniteness of the 2x2 anisotropic susceptibility Hessian H_{ab}, universal bare lattice caps, and exact thermodynamic equivalence c_s^2(T) <= 1/3 iff Theta'(T) >= 0 iff T Delta'(T) >= -4 Delta(T); (2) on periodic 2D SU(2) tori of area A >= 2, a Riccati barrier proving r_k'(beta) > 0 establishes unconditional positivity of thermal pressure P_2D(beta; A) > 0 and bare trace anomaly du_2D(beta; A) > 0 and proves an intermediate-coupling peak (certified near beta = 4 for A = 4); and (3) in dynamical 4D QCD (kappa_QCD > 0), exact link-multiplicity counting proves O(1/N^2) variance ceilings V Var(Delta_hat_{tau s}) <= 16/(N kappa_QCD), V Var(Sigma_hat_{tau s}) <= 144/(N kappa_QCD), and Theta(N^2) Herbst concentration. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD EQUATION OF
STATE, CONFORMAL TRACE ANOMALY, SPEED-OF-SOUND CEILINGS,
AND PRESSURE–ENERGY CONCENTRATION IN SU(N) LATTICE GAUGE
THEORY AND QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the
finite-temperature equation of state (EoS), conformal trace anomaly, speed of sound squared c2
s,
and bare thermal plaquette concentration in SU(N) lattice gauge theory and dynamical lattice
QCD (N ≥2) on periodic Euclidean tori Λ = TNτ × Td−1
Ns . First (Theorem 2.1), at every coupling
βs, βτ ≥0 in 4D SU(N) Wilson gauge theory (Nτ ≥2), the 2 × 2 anisotropic susceptibility ma-
trix Hab = ∂βa∂βb( 1
V ln Z) is positive semidefinite (with strictly positive diagonal susceptibilities),
while pointwise trace bounds enforce |∆τs| = |uτ −us| ≤2, |Ilat| ≤12, and |plat/T 4| ≤12βN 4
τ ; for
any smooth thermodynamic EoS with heat capacity cV (T) = ε′(T) > 0, the exact trace-anomaly
identity c2
s(T) =
1
3 −
Θ′(T )
3cV (T ) (Θ = ε −3p) proves the equivalence c2
s(T) ≤
1
3
⇐⇒
Θ′(T) ≥
0 ⇐⇒T∆′(T) ≥−4∆(T) (∆= Θ/T 4). Second (Theorem 3.1), in 2D SU(2) Wilson Yang–Mills
on the periodic A-plaquette torus (A = NτNs ≥2, Z2D(β; A) = P∞
n=0 cn(β)A, cn(β) = 2
β In+1(β)),
a Riccati barrier on rk(β) = Ik+1(β)/Ik(β) proves r′
k(β) > 0 for all k ≥0 and β > 0, estab-
lishing unconditional positivity of the thermal pressure density P2D(β; A) =
1
A ln(Z2D/cA
0 ) > 0,
strict positivity of the bare 2D trace anomaly ∆u2D(β; A) = u2D −u0 = ∂βP2D > 0, monotonic
growth of P2D in β, and an intermediate-coupling trace-anomaly peak (certified near β = 4 for
A = 4: ∆u2D(4; 4) ∈[0.020614, 0.020615]) between ∆u2D →0 as β →0+ and ∆u2D ∼
1
2Aβ →0
as β →∞. Third (Theorem 4.1), in full dynamical 4D SU(N) lattice QCD (Nf ∈Z≥0, m > 0,
κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0), exact link-multiplicity counting yields ∥∇b∆τs∥2
HS ≤
16
NV
and ∥∇bΣτs∥2
HS ≤
144
NV , proving volume-uniform O(1/N 2) variance ceilings V Var(b∆τs) ≤
16
NκQCD ,
V Var(bΣτs) ≤
144
NκQCD , and Θ(N 2) Herbst concentration. Analytic proofs appear in Sections 2–4;
22 discrete benchmark rows are certified in 140-digit mpmath.iv arithmetic (zero black-box special
functions, zero quadrature) and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
The finite-temperature equation of state (EoS) of SU(N) Yang–Mills theory and QCD—encoded
in the pressure p(T), energy density ε(T), conformal trace anomaly (interaction measure) Θ(T) =
ε(T) −3p(T), and speed of sound squared c2
s(T) = dp/dε—is computed non-perturbatively on
the lattice via the Engels–Karsch integral method from the difference between finite-Nτ and zero-
temperature plaquette averages [3, 2]. Two hallmark non-perturbative features are the pronounced
peak of Θ(T)/T 4 just above the deconfinement transition and the competition between c2
s(T) and
the conformal ceiling 1
3.
In this paper we establish three cluster-expansion-free non-perturbative theorems on periodic
Wilson lattices [8] (with Kogut–Susskind staggered quarks [4] in 4D dynamical QCD):
(1) All-coupling lattice thermodynamic bounds and conformal c2
s equivalence (The-
orem 2.1): Positive semidefiniteness of the 2 × 2 anisotropic susceptibility matrix bounds
cross-coupling derivatives while pointwise trace inequalities cap ∆τs, Ilat, and plat/T 4 at
every β ≥0, and c2
s(T) = 1
3 −Θ′(T)
3cV (T) proves c2
s(T) ≤1
3 ⇐⇒Θ′(T) ≥0.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact 2D SU(2) torus thermal EoS, Riccati monotonicity, and trace-anomaly
peak (Theorem 3.1): From the exact Migdal–Rusakov torus partition function [6, 7] and
a Riccati barrier proving r′
k(β) > 0, we prove P2D(β; A) > 0, ∆u2D(β; A) > 0 for all β > 0,
and an exact intermediate-coupling trace-anomaly peak.
(3) Dynamical 4D QCD Bakry–Émery concentration of thermal anisotropy and
trace anomaly (Theorem 4.1): Inside κQCD > 0, exact link-multiplicity counting and
Bakry–Émery hypercontractivity [1, 5] prove V Var(b∆τs) ≤
16
NκQCD , V Var(bΣτs) ≤
144
NκQCD ,
and Θ(N2) Herbst concentration.
2. All-Coupling Lattice Thermodynamic Identities and Speed-of-Sound Criterion
On the 4D periodic torus Λ = TNτ × T3
Ns (Nτ ≥2, Ns ≥4, Vs = N3
s , V = NτVs, T = 1/Nτ),
consider the anisotropic SU(N) Wilson action (N ≥2, βs, βτ ≥0)
(1)
Saniso(U) := βs
X
p∈Ps

1 −1
N Re Tr Up

+ βτ
X
p∈Pτ

1 −1
N Re Tr Up

,
where |Ps| = |Pτ| = 3V are the spatial and temporal plaquette sets.
Define the normalized
plaquette averages P a :=
1
3V
P
p∈Pa
1
N Re Tr Up ∈[−1, 1] (a ∈{s, τ}), expectations ua := ⟨P a⟩,
thermal anisotropy ∆τs := uτ −us, and (at isotropic coupling βs = βτ = β, with symmetric zero-
temperature reference plaquette u0(β) := ⟨P s⟩Nτ=Ns ∈[−1, 1]) the bare dimensionless lattice trace
anomaly and integral-method pressure density [3, 2]
(2)
Ilat(β; Nτ) := 3
uτ(β; Nτ) + us(β; Nτ) −2u0(β)

,
plat(β; Nτ)
T 4
:= N4
τ
Z β
0
Ilat(β′; Nτ) dβ′.
For any smooth continuum equation of state p(T) (T > 0) with entropy s(T) = p′(T), energy
density ε(T) = Tp′(T) −p(T), heat capacity cV (T) = ε′(T) = Tp′′(T), trace anomaly Θ(T) :=
ε(T) −3p(T), dimensionless interaction measure ∆(T) := Θ(T)/T 4, and speed of sound squared
c2
s(T) := p′(T)/ε′(T), we have:
Theorem 2.1 (Anisotropic Susceptibility, Bare EoS Caps, and Conformal c2
s Criterion). Let Λ =
TNτ × T3
Ns (Nτ ≥2, Ns ≥4, N ≥2).
(1) All-coupling 4D susceptibility matrix and bare caps: For every βs, βτ ≥0, the 2 × 2
Hessian
Hab :=
∂2
∂βa∂βb
 1
V ln Z

= 9V Cov(P a, P b)
(a, b ∈{s, τ})
is positive semidefinite, with ∂βτ uτ = 3V Var(P τ) > 0, ∂βsus = 3V Var(P s) > 0, and
(∂βsuτ)2 ≤(∂βτ uτ)(∂βsus). At isotropic coupling β ≥0,
(3)


∆τs(β; Nτ)


 ≤2,


Ilat(β; Nτ)


 ≤12,


plat(β; Nτ)
T 4


 ≤12βN 4
τ ,
and ∆τs(β; Ns) = 0 identically whenever Nτ = Ns.
(2) Exact speed-of-sound vs. trace-anomaly criterion: For any T, T0 > 0 whenever
cV (T) = ε′(T) > 0,
(4)
c2
s(T) = 1
3 −Θ′(T)
3 cV (T),
p(T)
T 4
−p(T0)
T 4
0
=
Z T
T0
Θ(T ′)
(T ′)5 dT ′.
Consequently, at every temperature T > 0 with cV (T) > 0,
(5)
c2
s(T) ≤1
3 ⇐⇒Θ′(T) ≥0 ⇐⇒T∆′(T) ≥−4∆(T).


LATTICE QCD EQUATION OF STATE, TRACE ANOMALY, AND 4D CONCENTRATION
3
Proof. For part (1), differentiating
1
V ln Z(βs, βτ) (with Z =
R
e3V (βs(P s−1)+βτ(P τ−1)) dU) yields
∂βa( 1
V ln Z) = 3(ua −1) and Hab = 9V Cov(P a, P b), which is a Gram covariance matrix and hence
positive semidefinite; strict positivity of the diagonal entries holds because P s, P τ are non-constant
on SU(N)|E| with strictly positive Gibbs density. Cauchy–Schwarz gives |Hτs| ≤√HττHss, i.e.,
|∂βsuτ| ≤
p
(∂βτ uτ)(∂βsus). Because |P a| ≤1 pointwise, |ua| ≤1 and |u0| ≤1, directly giving (3);
when Nτ = Ns, 90◦Euclidean rotation symmetry equates uτ = us, so ∆τs = 0.
For part (2), differentiating Θ(T) = ε(T) −3p(T) yields Θ′(T) = ε′(T) −3p′(T), which equals
cV (T)(1−3c2
s(T)); dividing by 3cV (T) > 0 gives the first identity in (4). Furthermore,
d
dT (p/T 4) =
Tp′(T)−4p(T)
T 5
= ε(T)−3p(T)
T 5
= Θ(T)
T 5 , integrating to the second identity in (4). Writing Θ(T) = T 4∆(T)
gives Θ′(T) = T 3(4∆(T) + T∆′(T)), proving (5).
□
3. Exact 2D SU(2) Torus Thermal EoS, Riccati Barrier, and Trace-Anomaly Peak
Consider 2D pure SU(2) Wilson Yang–Mills (N = 2, β > 0) on a finite periodic Nτ × Ns torus
of area A = NτNs ≥2 plaquettes. With single-plaquette character weights cn(β) := 2
βIn+1(β) > 0
(n ≥0, dn := n+1), the exact Migdal–Rusakov partition function on the torus (Euler characteristic
χ(T2) = 0) is [6, 7]
(6)
Z2D(β; A) =
∞
X
n=0
cn(β)A,
u2D(β; A) := 1
A
∂
∂β ln Z2D(β; A) =
∞
X
n=0
˜wn(β; A)c′
n(β)
cn(β),
where ˜wn(β; A) := cn(β)A/Z2D(β; A) > 0.
In the infinite-area (T = 0) limit A →∞, since
c0(β) > c1(β) > · · · > 0, the free-energy density and mean plaquette converge to f0(β) = −ln c0(β)
and u0(β) = c′
0(β)
c0(β) = I2(β)
I1(β). Define the exact 2D thermal pressure density and bare 2D thermal trace
anomaly (plaquette excess)
(7)
P2D(β; A) := f0(β) −f(β; A) = 1
A ln
Z2D(β; A)
c0(β)A

,
∆u2D(β; A) := u2D(β; A) −u0(β) = ∂
∂β P2D(β; A).
Theorem 3.1 (Riccati Monotonicity, Strict Trace-Anomaly Positivity, and Intermediate Peak).
For every integer A ≥2 and every coupling β > 0 in 2D SU(2) Wilson Yang–Mills:
(1) Strict Riccati monotonicity of Bessel ratios: For every k ≥0 and β > 0, the ratio
rk(β) := Ik+1(β)/Ik(β) obeys the strict barrier and monotonicity
(8)
0 < rk(β) < gk(β) :=
β
k + 1
2 +
q
(k + 1
2)2 + β2
,
r′
k(β) > 0.
(2) Unconditional positivity of pressure and trace anomaly: Hence (cn/c0)′(β) > 0 for
every n ≥1, proving unconditionally
(9)
P2D(β; A) > 0,
∆u2D(β; A) = ∂
∂β P2D(β; A) > 0
∀β > 0,
so P2D(β; A) is strictly increasing in β and strictly decreasing in A at fixed β > 0.
(3) Existence of an intermediate-coupling trace-anomaly peak: For every fixed A ≥2,
(10)
lim
β→0+ ∆u2D(β; A) = 0,
lim
β→∞∆u2D(β; A) = 0,
max
β>0 ∆u2D(β; A) > 0.
For A = 4, Table 1 certifies a peak near β = 4 (∆u2D(4; 4) ∈[0.020614, 0.020615]), strictly
exceeding both ∆u2D(3; 4) ≤0.019521 and ∆u2D(6; 4) ≤0.017667.


4
LLUÍS ERIKSSON
Proof. For part (1), from I′
k = Ik+1 + k
βIk and I′
k+1 = Ik −k+1
β Ik+1, the ratio rk = Ik+1/Ik > 0
satisfies the Riccati ODE r′
k(β) = 1 −2k+1
β
rk(β) −rk(β)2. The positive root of 1 −2k+1
β
g −g2 = 0
is gk(β) = u/(1 +
√
1 + u2) with u := β/(k + 1
2) > 0, whose derivative is g′
k(β) = (k + 1
2)−1(1 +
u2)−1/2(1+
√
1 + u2)−1 > 0 for all β > 0. As β →0+, rk(β) =
β
2k+2+O(β3) <
β
2k+1+O(β3) = gk(β).
If rk ever reached gk at a first β0 > 0, we would require r′
k(β0) ≥g′
k(β0) > 0, contradicting
r′
k(β0) = 1 −2k+1
β0 gk(β0) −gk(β0)2 = 0.
Hence 0 < rk(β) < gk(β) for all β > 0, so r′
k(β) =
(gk(β) −rk(β))(rk(β) + gk(β)−1) > 0, proving (8).
For part (2), cn(β)
c0(β) = In+1(β)
I1(β)
= Qn
k=1 rk(β) ∈(0, 1), so
d
dβ ln(cn/c0) = Pn
k=1
r′
k(β)
rk(β) > 0 for every
n ≥1. Since P2D(β; A) =
1
A ln(1 + P∞
n=1(cn/c0)A) > 0 and P∞
n=1(cn/c0)A converges together
with its β-derivative uniformly on compact subsets of (0, ∞) (by cn(β) ≤(β/2)n
(n+1)!eβ2/4), termwise
differentiation gives ∆u2D(β; A) = P∞
n=1 ˜wn(β; A) d
dβ ln(cn/c0) > 0, proving (9). Strict monotonic
decrease of P2D(β; A) in A ≥2 follows directly because 0 < cn(β)/c0(β) < 1 for every n ≥1,
whence ln(1 + P
n≥1(cn/c0)A+1) < ln(1 + P
n≥1(cn/c0)A) while (A + 1)−1 < A−1.
For part (3), for every A ≥2 and n ≥1, cn(β)A = O(βnA) = O(β2) as β →0+, so Z2D(β; A) =
1 + O(β2) and both u2D(β; A) and u0(β) vanish as β →0+ (by contrast, on the degenerate 1-
plaquette torus A = 1, c1(β) =
β
4 + O(β3) gives u2D(0+; 1) =
1
4), yielding ∆u2D(β; A) →0
for all A ≥2.
As β →∞, u0(β) = I2(β)/I1(β) = 1 −
3
2β + O(β−2) and u2D(β; A) ≤1, so
0 < ∆u2D(β; A) ≤1 −u0(β) = O(β−1) →0 (more precisely, ∆u2D(β; A) ∼
1
2Aβ from the Gaussian
sum P
n≥0 e−An(n+2)/(2β) ∼
p
πβ/(2A)). Continuity and strict positivity on (0, ∞) guarantee a
strictly positive global maximum on (0, ∞), proving (10).
□
4. Dynamical 4D QCD Bakry–Émery Thermal Anisotropy and Trace-Anomaly
Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric =
N
2 I).
For Nf ∈Z≥0 degenerate dy-
namical Kogut–Susskind staggered quark flavors of bare mass m > 0 (D0(U) = mI + K0(U),
(K0ψ)(x) = 1
2
P4
µ=1 ηµ(x)(Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)), ηµ(x) := (−1)
P
ν<µ xν, dµdyn(U) ∝
e−SW (U)(det D0(U))Nf dU, β ≥0, γ := β/N2), recall κQCD := N( 1
2 −24γ) −Nf m+1
2m2 . Define the
spacetime-averaged thermal anisotropy and bare action-density trace-anomaly estimators
(11)
b∆τs(U) := P τ(U) −P s(U),
bΣτs(U) := 3
P τ(U) + P s(U)

,
whose dynamical expectations Eµdyn[b∆τs] and Eµdyn[bΣτs] give the Nf-flavor plaquette anisotropy
and bare action density.
Theorem 4.1 (Dynamical 4D QCD Thermal Anisotropy and Trace-Anomaly Concentration). Let
Λ = TNτ ×T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0.
Then µdyn satisfies LSI(κQCD), and uniformly in V = NτN3
s :
(1) Exact link-multiplicity Riemannian gradient ceilings: For every U ∈SU(N)|E|,
(12)


∇b∆τs(U)


2
HS ≤16
NV ,


∇bΣτs(U)


2
HS ≤144
NV .


LATTICE QCD EQUATION OF STATE, TRACE ANOMALY, AND 4D CONCENTRATION
5
(2) Volume-uniform O(1/N2) variance ceilings and Herbst concentration: For all
t > 0,
V Varµdyn
b∆τs

≤
16
NκQCD
,
µdyn


b∆τs −Eb∆τs


 ≥t

≤2 exp
−c∆V t2
,
c∆:= NκQCD
32
,
V Varµdyn
bΣτs

≤
144
NκQCD
,
µdyn


bΣτs −EbΣτs


 ≥t

≤2 exp
−cΣV t2
,
cΣ := NκQCD
288
.
(13)
In particular, the bare gauge-action susceptibility satisfies ∂β⟨bΣτs⟩= V Varµdyn(bΣτs) ≤
144
NκQCD = O(1/N2) uniformly in V .
Proof. In d = 4 (Nτ, Ns ≥4 even), Ric = N
2 I and | Hess SW [X, X]| ≤24γN∥X∥2
HS. For each stag-
gered flavor, disjointness of the 2|E| hopping blocks and chiral trace annihilation yield the fermion
Hessian bound | Hess(−ln det D0)[X, X]| ≤m+1
2m2 ∥X∥2
HS, so Bakry–Émery proves LSI(κQCD) [1].
For part (1), each plaquette trace
1
N Re Tr Up has directional derivative bounded by
1
√
N ∥Xe∥HS
on each of its 4 links. Every link e ∈E (4V links in total: 3V spatial and V temporal) belongs
to exactly 6 unoriented plaquettes: each spatial link enters 4 spatial plaquettes and 2 temporal
plaquettes, whereas each temporal link enters 0 spatial plaquettes and 6 temporal plaquettes. In
b∆τs = P τ −P s, each plaquette carries coeﬀicient ± 1
3V , so every link (spatial or temporal) satisfies
|∂Xe b∆τs| ≤6 ·
1
3V
√
N ∥Xe∥HS =
2
V
√
N ∥Xe∥HS, whence ∥∇e b∆τs∥2
HS ≤
4
NV 2 ; summing over all 4V
links gives ∥∇b∆τs∥2
HS ≤4V ·
4
NV 2 =
16
NV . In bΣτs = 3(P τ + P s) = 1
V
P
p∈P
1
N Re Tr Up, every link
enters 6 plaquettes at coeﬀicient 1
V , giving ∥∇ebΣτs∥2
HS ≤
36
NV 2 and summing over all 4V links gives
144
NV , proving (12). Applying the Poincaré and Herbst sub-Gaussian concentration inequalities [5]
yields (13).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by the Python script certify_eos_
trace_anomaly.py in true 140-digit interval arithmetic (mp.mp.dps = 140, mp.iv.dps = 140)
with zero black-box special functions and zero quadrature: Iν(β) are enclosed via 120-term power
series plus geometric tails, and the exact 2D torus series (6) are enclosed via 65 harmonics plus
a rigorous tail bound (< 1.3 × 10−102 at β = 12, A = 4). Every bound is rounded outward at
scale 1012 (archived in certs_eos_trace_anomaly.json) and outward to 6 decimals in Tables 1–
3. The standalone zero-import Lean 4.36.0 file EosTraceAnomalyCerts.lean checks all 22 scaled
rows, monotone pressure growth, the certified grid peak near β = 4, strict area decay, and 4D
large-N concentration across 6 theorems under lean with -DwarningAsError=true, 0 sorry, and
0 axioms (analytic proofs are in Sections 2–4). Four independent pytest checks verify Table 1
against 3.5 × 105-sample direct Haar Monte Carlo on the periodic 2 × 2 SU(2) torus, validate the
Riccati barrier (8) and conformal criterion (4), verify both 4D Riemannian gradient ceilings (12)
by central finite differences on a 4D SU(3) torus, and independently recompute all 22 JSON rows
at 100-digit precision.
6. Scope and Limitations
(1) Bare lattice vs. renormalized 4D continuum EoS: Theorem 2.1 and Theorem 4.1
control bare lattice plaquette anisotropies and trace-anomaly estimators; converting Ilat to
the physical renormalized trace anomaly (ε −3p)/T 4 in 4D requires the non-perturbative
beta function −a dβ/da across the weak-coupling scaling window [2], which remains open
analytically.


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit exact 2D SU(2) periodic torus (A = 4 plaquettes)
infinite-area plaquette u0(β), finite-area plaquette u2D(β; 4), thermal pressure den-
sity P2D(β; 4) > 0, and bare trace anomaly ∆u2D(β; 4) > 0 peaking near β = 4
(Theorem 3.1, outward-rounded to 6 decimals).
β
u0(β)
u2D(β; 4)
P2D(β; 4)
∆u2D(β; 4)
1/2
[0.123717, 0.123718]
[0.124176, 0.124177]
[0.000058, 0.000059]
[0.000458, 0.000459]
1
[0.240193, 0.240194]
[0.243260, 0.243261]
[0.000831, 0.000832]
[0.003066, 0.003067]
3/2
[0.344144, 0.344145]
[0.351965, 0.351966]
[0.003493, 0.003494]
[0.007821, 0.007822]
2
[0.433127, 0.433128]
[0.446144, 0.446145]
[0.008724, 0.008725]
[0.013017, 0.013018]
5/2
[0.507195, 0.507196]
[0.524286, 0.524287]
[0.016317, 0.016318]
[0.017091, 0.017092]
3
[0.567923, 0.567924]
[0.587444, 0.587445]
[0.025537, 0.025538]
[0.019520, 0.019521]
4
[0.658047, 0.658048]
[0.678662, 0.678663]
[0.045920, 0.045921]
[0.020614, 0.020615]
6
[0.762726, 0.762727]
[0.780392, 0.780393]
[0.084564, 0.084565]
[0.017666, 0.017667]
8
[0.819249, 0.819250]
[0.833754, 0.833755]
[0.116605, 0.116606]
[0.014504, 0.014505]
12
[0.877849, 0.877850]
[0.888227, 0.888228]
[0.165553, 0.165554]
[0.010378, 0.010379]
Table 2. Certified 140-digit area-scaling decay of 2D SU(2) torus thermal pressure
P2D(3; A) and bare trace anomaly ∆u2D(3; A) at fixed β = 3 (Theorem 3.1).
A
u2D(3; A)
P2D(3; A)
∆u2D(3; A)
2
[0.635202, 0.635203]
[0.164229, 0.164230]
[0.067279, 0.067280]
4
[0.587444, 0.587445]
[0.025537, 0.025538]
[0.019520, 0.019521]
6
[0.574270, 0.574271]
[0.005533, 0.005534]
[0.006347, 0.006348]
8
[0.569993, 0.569994]
[0.001347, 0.001348]
[0.002070, 0.002071]
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2) thermal
anisotropy variance ceiling V Var(b∆τs) ≤
16
NκQCD , bare trace-anomaly susceptibility
ceiling V Var(bΣτs) ≤
144
NκQCD , and Herbst rates c∆, cΣ (Theorem 4.1).
N
γ
m
κQCD ≥
V Var(b∆τs) ≤
c∆≥
V Var(bΣτs) ≤
cΣ ≥
3
1/200
3
0.695555
7.667732
0.065208
69.009585
0.007245
3
1/100
3
0.335555
15.894040
0.031458
143.046358
0.003495
3
1/100
4
0.467499
11.408200
0.043828
102.673797
0.004869
3
1/80
4
0.287499
18.550725
0.026953
166.956522
0.002994
4
1/100
3
0.595555
6.716418
0.074444
60.447762
0.008271
4
1/100
4
0.727500
5.498282
0.090937
49.484537
0.010104
6
1/100
3
1.115555
2.390439
0.209166
21.513945
0.023240
8
1/100
3
1.635555
1.222827
0.408888
11.005435
0.045432
(2) Strong-coupling Bakry–Émery window and continuum physics: Theorem 2.1 holds
at every β ≥0, whereas Theorem 4.1 operates strictly inside the strong-coupling heavy-
quark Bakry–Émery window (γ < 1/48). Proving the 4D deconfinement transition, contin-
uum QCD EoS, or a 4D Yang–Mills mass gap at weak coupling remains completely open;
no continuum mass-gap claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. G. Boyd, J. Engels, F. Karsch, E. Laermann, C. Legeland, M. Lütgemeier, and B. Petersson, Thermodynamics of
SU(3) lattice gauge theory, Nuclear Physics B 469 (1996), no. 3, 419–444.


LATTICE QCD EQUATION OF STATE, TRACE ANOMALY, AND 4D CONCENTRATION
7
β
2D SU(2) Torus EoS
0
2
4
6
8
10
12
0
1
2
3
100 ∆u2D(β; 4) (peak β ≈4)
10 P2D(β; 4) (monotone)
(a) 2D SU(2) Torus (A = 4)
N
4D EoS Concentration
3
4
6
8
0
1
2
3
6.5 c∆(Θ(N2))
V Var(bΣτs)/60
(b) 4D QCD EoS (Nf = 2, m = 3)
Figure 1. (a) Exact 2D SU(2) periodic torus (A = 4, Table 1, Theorem 3.1) scaled
bare trace anomaly 100 ∆u2D(β; 4) peaking near β = 4 and monotonically rising
scaled pressure 10 P2D(β; 4). (b) Dynamical 4D QCD (Nf = 2, γ = 1/100, m = 3,
Table 3) Θ(N2) anisotropy Herbst rate 6.5 c∆and O(1/N2) scaled trace-anomaly
susceptibility ceiling V Var(bΣτs)/60 (Theorem 4.1).
3. J. Engels, F. Karsch, H. Satz, and I. Montvay, Gauge field thermodynamics for the SU(2) Yang–Mills system,
Nuclear Physics B 205 (1982), no. 4, 545–577.
4. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
5. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
6. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
7. B. E. Rusakov, Loop averages and partition functions in U(N) gauge theory on two-dimensional manifolds, Modern
Physics Letters A 5 (1990), no. 9, 693–703.
8. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-20EC0H16MQ8RRVBW/
