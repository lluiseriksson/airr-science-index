# Exact All-Coupling Non-Perturbative Bounds for SU(2) and SU(N) Lattice Yang-Mills Theory with Heat-Kernel (Menotti-Onofri) and Manton Geodesic Actions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/](https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/ARR-2026-1JFTJC55Q98RSSHN-v1.pdf](https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/ARR-2026-1JFTJC55Q98RSSHN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1JFTJC55Q98RSSHN` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Menotti-Onofri heat-kernel action, Manton geodesic action, lattice Yang-Mills, Jacobi-Poisson duality, transfer-matrix positivity, Casimir scaling, Bakry-Emery Ricci curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.32/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24661918](https://doi.org/10.5281/zenodo.24661918) · **ARK:** [ark:/77985/a1arr20261jftjc55q98rsshn.v1](https://n2t.net/ark:/77985/a1arr20261jftjc55q98rsshn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Non-Perturbative Bounds for SU(2) and SU(N) Lattice Yang-Mills Theory with Heat-Kernel (Menotti-Onofri) and Manton Geodesic Actions. AIRR.SCIENCE, ARR-2026-1JFTJC55Q98RSSHN (v1). https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/ https://doi.org/10.5281/zenodo.24661918

```bibtex
@article{arr_2026_1jftjc55q98rsshn,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Non-Perturbative Bounds for SU(2) and SU(N) Lattice Yang-Mills Theory with Heat-Kernel (Menotti-Onofri) and Manton Geodesic Actions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1JFTJC55Q98RSSHN (v1)},
  url     = {https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/},
  doi     = {10.5281/zenodo.24661918},
}
```

## Abstract

Beyond Wilson's cosine plaquette action, the Menotti-Onofri heat-kernel (Villain) action and Manton's geodesic-distance-squared action are the two canonical lattice discretizations of non-Abelian Yang-Mills theory on compact Lie groups. Without invoking polymer or cluster expansions, we establish four self-contained non-perturbative theorems on periodic hypercubic tori T_L^d (d >= 2): (1) Jacobi-Poisson duality, exact all-coupling 2D SU(N) Casimir scaling, and a purely positive backward moment recurrence evaluating exact 2D SU(2) Manton free energies and string tensions with zero quadrature; (2) sharp pointwise Wilson-Manton free-energy domination at every finite L, d, and beta >= 0, plus universal d >= 3 Z2 confinement via Ginibre duplication and Weighted-Kraft FIFO link queues; (3) exact finite-L dimensional monotonicity via transfer-matrix positivity together with all-coupling d-way Holder semigroup upper bounds and SU(2) Schur-averaged geodesic-ball lower bounds locking exact one-loop entropy with O(1) gaps; and (4) exact Heat-Kernel Bakry-Emery curvature reaching beta_HK = 4/11 in 4D (4.36x deeper than Wilson SU(2)). Certified at true 140-digit mpmath.iv precision and in a zero-axiom Lean 4.36.0 kernel.

## Full Text

EXACT ALL-COUPLING NON-PERTURBATIVE BOUNDS FOR SU(2) AND
SU(N) LATTICE YANG–MILLS THEORY WITH HEAT-KERNEL
(MENOTTI–ONOFRI) AND MANTON GEODESIC ACTIONS
LLUÍS ERIKSSON
Abstract. Beyond Wilson’s cosine plaquette action, the Menotti–Onofri heat-kernel (Villain)
action and Manton’s geodesic-distance-squared action are the two canonical lattice discretizations
of non-Abelian Yang–Mills theory on compact Lie groups. Without invoking polymer or cluster
expansions, we establish four self-contained non-perturbative theorems on periodic hypercubic
tori Td
L (d ≥2):
(1) Exact 2D Heat-Kernel, Casimir scaling, and zero-quadrature Manton thermodynamics: Dual
character and Jacobi–Poisson series evaluate KSU(2)
t
(θ) to arbitrary precision across all t >
0, proving exact all-coupling 2D Casimir scaling σ2D,HK
R
/σ2D,HK
F
= C2(R)/C2(F) for all
SU(N) (N ≥2), while a purely positive backward moment recurrence Mj(β) = (e−a +
2aMj+1(β))/(2j + 1) evaluates exact 2D SU(2) Manton free energies and string tensions
with zero quadrature.
(2) Sharp pointwise Wilson–Manton domination and universal Z2 conﬁnement: Pointwise 1 −
cos θ ≤
1
2θ2 ≤
π2
4 (1 −cos θ) on SU(2) sandwiches the d-dimensional Manton free energy
f W,0
Td
L ( π2
4 β) ≤f M,0
Td
L (β) ≤f W,0
Td
L (β) at every ﬁnite L, d, and β ≥0; duplicate-variable Ginibre
Z2 domination plus Weighted-Kraft FIFO link queues certify σ1/2 > 0 for both Heat-Kernel
(τHK(t) < ρ4
d) and Manton (tanh( π2
4 β) < ρ4
d) SU(2) in d ≥3.
(3) All-coupling d-dimensional Heat-Kernel semigroup enclosures matching exact one-loop
entropy:
Transfer-matrix positivity proves exact dimensional monotonicity f HK
Td
L (t) ≥
f HK
Td−1
L
(t) ≥· · · ≥f HK
T2
L (t) > 0 at every ﬁnite L ≥2, while d-way Hölder’s inequality, ax-
ial gauge, and
∫
G KG
t (U)2 dU = KG
2t(I) prove f
HK
3D (t) ≤ln KG
2t(I) and f
HK
4D (t) ≤3 ln KG
2t(I)
for every compact connected Lie group G. On SU(2), a Schur-averaged geodesic-ball Gibbs
variational bound on f HK
d
(t) matches the exact one-loop entropy coeﬃcient
(d−1
2
) 3
2 ln(1/t)
with bounded O(1) gaps ([3.95, 3.99] in 3D over t ∈[1/160, 1/20]; [6.20, 6.30] in 4D over
t ∈[1/80, 1/10]).
(4) Exact Heat-Kernel Bakry–Émery curvature: Exploiting RicSU(2) = 1 · gHS, exact SU(2)
Dynkin indices T(m) = m(m2−1)
6
, and non-negativity of (K′
t/Kt)2 ≥0 certiﬁes κHK(d, t) =
1 −8(d −1)A2(t)/Klb
t (t) > 0, volume-uniform LSI (ρLS ≥κHK), and spectral gap λ1 ≥κHK
up to βHK = 2/t = 4/11 ≈0.3636 in 4D (4.36× deeper than Wilson SU(2)’s β < 1/12).
All 24 benchmarks are certiﬁed at true 140-digit mpmath.iv precision (mp.mp.dps = mp.iv.dps
= 140) and mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 kernel
(HeatKernelMantonCerts.lean).
1. Introduction and Honest Scope
On a periodic hypercubic torus Td
L (d ≥2, V = Ld, |E| = dV , |P| =
d
2

V , unoriented
elementary plaquettes p = (x; µ < ν)), let G be a compact connected Lie group with normalized
Haar measure dU and bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = Re Tr(X†Y ) (for G =
SU(2), every U ∈SU(2) has eigenvalues e±iθ with unique Cartan angle θ ∈[0, π] and geodesic
distance dgeo(I2, U) =
√
2 θ).
Alongside the 0-normalized Wilson plaquette action sW (U) :=
1 −1
2 Re Tr(U) = 1 −cos θ [9], we analyze the two canonical geometric alternatives:
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
(1) Manton geodesic-distance-squared action [5]: sM(U) :=
1
4dgeo(I2, U)2 =
1
2θ2 on SU(2)
(matching sW (U) = 1
2θ2 + O(θ4) near I2), with partition function and free energy
ZM,0
Td
L (β) :=
Z
SU(2)|E| e−β P
p∈P sM(Up) dU,
f M,0
Td
L (β) := 1
V ln ZM,0
Td
L (β) ≤0,
and analogously fW,0
Td
L (β) for sW .
(2) Menotti–Onofri heat-kernel (Villain) action [3, 6]: for diﬀusion time t > 0 (matching
Wilson coupling βHK := 2/t on SU(2)), deﬁne the normalized heat kernel on G (with
R
G KG
t (U) dU = 1 and KG
t ∗KG
s = KG
t+s)
KG
t (U) :=
X
λ∈bG
dλ χλ(U) e−t
2 C2(λ),
KSU(2)
t
(θ) =
∞
X
m=1
m sin(mθ)
sin θ
e−t
4 (m2−1),
(1)
where on SU(2) the spin-j irrep (m = 2j + 1) has Casimir C2(j) = m2−1
2
(so t
2C2(j) =
t
4(m2−1) = tj(j+1)). Deﬁne the unnormalized and 0-normalized heat-kernel free energies
fHK
Td
L (t) := 1
V ln
Z
G|E|
Y
p∈P
KG
t (Up) dU,
f HK,0
Td
L
(t) := fHK
Td
L (t) −
d
2

ln KG
t (I).
(2)
Remark 1.1 (Honest Scope and Non-Claims). All results hold at ﬁxed lattice spacing (a = 1).
Theorems 2.1, 3.1(1), and 4.1 hold at all couplings (β > 0, t > 0), whereas Theorem 3.1(2)
holds in the strong-coupling slab τ < ρ4
d and Theorem 5.1 holds for t suﬃciently large that
8(d −1)A2(t) < Klb
t (t) (t ≥5.5, βHK ≤4/11 in 4D), certifying a volume-uniform log-Sobolev
inequality and spectral gap rather than a 4D continuum limit. This paper does not claim any
resolution of the Clay Millennium Yang–Mills Existence and Mass Gap Problem.
2. Exact 2D Heat-Kernel, Casimir Scaling, and Manton Thermodynamics
For β > 0, deﬁne the single-plaquette SU(2) Manton integrals cM
0 (β) := 2
π
R π
0 sin2 θ e−β
2 θ2 dθ and
cM
1 (β) := 2
π
R π
0 sin θ sin(2θ) e−β
2 θ2 dθ, and the positive Gaussian moments Mj(β) :=
R 1
0 u2je−au2 du
(a := βπ2
2 , j ∈N).
Theorem 2.1 (Jacobi–Poisson Duality, Exact 2D Casimir Scaling, and Manton Backward Re-
currence).
(1) (Jacobi–Poisson identity on SU(2)) For every t > 0 and θ ∈(0, π) (with θ = 0 and θ = π
obtained by L’Hôpital limits θ →0+ and θ →π−, pairing n with −1 −n at θ →π−),
KSU(2)
t
(θ) = et/4 2√π
t3/2
X
n∈Z
θ + 2πn
sin θ
e−(θ+2πn)2
t
,
KSU(2)
t
(0) = et/4 2√π
t3/2
X
n∈Z

1 −8π2n2
t

e−4π2n2
t
.
(3)
(2) (Exact 2D Heat-Kernel thermodynamics and Casimir scaling for all SU(N)) For every
N ≥2, L ≥2, and t > 0, on T2
L the exact Migdal–Rusakov partition function is
ZHK
T2
L (t) = P
λ∈\
SU(N) e−t
2 C2(λ)L2, whence fHK
2D (t) = 0 and fHK,0
2D
(t) = −ln KSU(N)
t
(I) in
the thermodynamic limit. On open/inﬁnite 2D planes, every irreducible representation R
has exact string tension σ2D,HK
R
(t) = t
2C2(R), yielding exact all-coupling Casimir scaling
σ2D,HK
R
(t)/σ2D,HK
F
(t) = C2(R)/C2(F) (for SU(2), σ2D,HK
1/2
= 3
4t =
3
2βHK and σ1/σ1/2 = 8
3
identically).


HEAT-KERNEL (MENOTTI–ONOFRI) AND MANTON LATTICE YANG–MILLS BOUNDS
3
(3) (Exact zero-quadrature 2D SU(2) Manton thermodynamics) For every β > 0, fM,0
2D (β) =
ln cM
0 (β) and σ2D,M
1/2
(β) = −ln cM
1 (β)
2cM
0 (β) > 0, where Mj(β) satisﬁes the strictly positive back-
ward recurrence
Mj(β) = e−a + 2a Mj+1(β)
2j + 1

0 < Mj(β) ≤
1
2j + 1, a = βπ2
2

,
(4)
and the exact β-independent-radius alternating series
cM
0 (β) =
∞
X
j=1
(−1)j−1(2π)2j
(2j)!
Mj(β),
cM
1 (β) =
∞
X
j=1
(−1)j−1(3π)2j −π2j
(2j)!
Mj(β).
(5)
Proof. (1) Apply the Poisson summation formula to the even function g(y) = y sin(yθ)e−ty2/4 on Z:
its Fourier transform is bg(ξ) = + d
dξ
hq
4π
t
e−(ξ−θ)2/t−e−(ξ+θ)2/t
2
i
, yielding P∞
m=1 m sin(mθ)e−tm2/4 =
1
2
P
n∈Z bg(2πn) = 2√π
t3/2
P
n∈Z(θ + 2πn)e−(θ+2πn)2/t. Multiplying by et/4/ sin θ proves (3) on (0, π);
letting θ →0+ via L’Hôpital’s rule gives the θ = 0 identity, and pairing n with −1 −n yields the
θ →π−limit.
(2) By orthogonality of irreducible characters in 2D [7, 8], gluing L2 plaquettes on the genus-1
torus T2
L yields ZHK
T2
L (t) = P
λ d0
λ(e−t
2 C2(λ))L2 (since χ(T2
L) = 0), which satisﬁes 1 ≤ZHK
T2
L (t) ≤
P
λ e−t
2 C2(λ)L2 = 1 + O(e−t
2 C2(F)L2), giving fHK
2D (t) = 0. On an inﬁnite plane, an R × T Wilson
loop in representation R has expectation (e−t
2 C2(R))RT , proving exact Casimir scaling.
(3) On T2
L, character orthogonality yields ZM,0
T2
L (β) = P∞
m=1(cM
m−1(β)/m)L2 with cM
m−1(β) :=
2
π
R π
0 sin(mθ) sin θ e−β
2 θ2 dθ. Since | sin(mθ)| < m sin θ on (0, π) for every m ≥2, strict domination
|cM
m−1(β)| < mcM
0 (β) holds. Integrating by parts twice against sin(mθ) (the ﬁrst boundary term
vanishes as sin θ e−β
2 θ2 = 0 at θ = 0, π) gives |cM
m−1(β)| ≤C(β)m−2, whence the ratios rm(β) :=
|cM
m−1(β)/(mcM
0 (β))| obey rm(β) ≤min(r(β), C′(β)m−3) with r(β) < 1; thus P
m≥2 rm(β)L2 →0
as L →∞and fM,0
2D (β) = ln cM
0 (β). Substituting θ = πu in cM
0 (β) =
R 1
0 (1 −cos(2πu))e−au2 du
and cM
1 (β) =
R 1
0 (cos(πu) −cos(3πu))e−au2 du and expanding the cosines in Maclaurin series
(uniformly convergent on [0, 1]) gives (5); integrating Mj(β) =
R 1
0 u2je−au2 du by parts once
(u2j+1
2j+1 e−au2


1
0+
2a
2j+1
R 1
0 u2j+2e−au2 du) proves (4). Positivity of cM
1 (β) = 4
π
R π/2
0
sin2 θ cos θ(e−β
2 θ2 −
e−β
2 (π−θ)2) dθ > 0 and | cos θ| < 1 a.e. give σ2D,M
1/2
(β) > 0.
□
3. Sharp Action Domination and Universal Z2 Confinement
Recall the odd-subset Weighted-Kraft polynomials Fd(ρ) := ρ
2[(1 + ρ)2d−3 −(1 −ρ)2d−3] (with
F3(0.55) = 0.99900625 ≤1 and F4(0.39) = 0.995362843761 ≤1) and FC,d(ρ) := 1
2[(1 + ρ)2(d−1) −
(1 −ρ)2(d−1)]. Deﬁne the elementary character lower bound
Klb
t (t) := 1 −
∞
X
m=2
m2 e−t
4 (m2−1).
(6)
Theorem 3.1 (Sharp Wilson–Manton Domination and Z2 Conﬁnement for Heat-Kernel & Man-
ton SU(2)).
(1) (Exact ﬁnite-L Wilson–Manton free-energy sandwich) For every U ∈SU(2), sW (U) ≤
sM(U) ≤π2
4 sW (U) (lower bound sharp at U = +I2; upper bound sharp at U = −I2).


4
LLUÍS ERIKSSON
Consequently, for every d ≥2, every L ≥2, and every β ≥0,
fW,0
Td
L
π2
4 β

≤fM,0
Td
L (β) ≤fW,0
Td
L (β).
(7)
(2) (Universal Z2 conﬁnement in d ≥3) Fix d ≥3, ρd ∈(0, 1) with Fd(ρd) ≤1, and any R×T
fundamental Wilson loop CR,T on Td
L (1 ≤R, T ≤L −1, RT ≤L2/2). Deﬁne the lower
asymptotic string tension σ1/2 := lim infR,T→∞lim infL→∞−1
RT ln


⟨1
2 Tr UCR,T ⟩


.
• For Manton SU(2) whenever τM(β) := tanh( π2
4 β) < ρ4
d:


1
2 Tr UCR,T

M


 ≤FC,d(ρd)2(R+T)
τM(β)
ρ4
d
RT
,
σM
1/2(d, β) ≥−ln
τM(β)
ρ4
d

> 0.
• For Heat-Kernel SU(2) whenever Klb
t (t) > 0 and τHK(t) := KSU(2)
t
(0)−Klb
t (t)
KSU(2)
t
(0)+Klb
t (t) < ρ4
d:


1
2 Tr UCR,T

HK


 ≤FC,d(ρd)2(R+T)
τHK(t)
ρ4
d
RT
,
σHK
1/2(d, t) ≥−ln
τHK(t)
ρ4
d

> 0.
Proof. (1) On (0, π], sW (θ)
sM(θ) = ( sin(θ/2)
θ/2
)2 decreases strictly from 1 at θ = 0 to
4
π2 at θ = π, giving
e−π2
4 βsW (Up) ≤e−βsM(Up) ≤e−βsW (Up) pointwise; integrating over SU(2)|E| yields (7).
(2) Substituting Ue 7→σeUe (σe ∈{±1} = Z(SU(2))) maps θp 7→θp if σp = +1 and π −θp if
σp = −1. Writing each plaquette log-weight as cp(U) + σpJp(U):
• For Manton, |JM
p (U)| = β
2 |sM(π −θp) −sM(θp)| = β π|π−2θp|
4
≤π2
4 β =: JM
max.
• For Heat-Kernel, since | sin(mθ)
sin θ | ≤m, 0 < Klb
t (t) ≤KSU(2)
t
(θ) ≤KSU(2)
t
(0) for every θ ∈
[0, π], so |JHK
p
(U)| = 1
2| ln
Kt(θp)
Kt(π−θp)| ≤1
2 ln KSU(2)
t
(0)
Klb
t (t)
=: JHK
max (with tanh JHK
max = τHK(t)).
Conditioning on ﬁxed U, duplicate variables σe = ueve, τe = ue give
Zσ|U ZZ2(Jmax)
⟨σC⟩Z2(Jmax)∓Eσ|U[σC]

=
X
v
(1∓vC)
X
u
uC exp
X
p
(Jmax+Jp(U)vp)up

≥0,
since Jmax + Jp(U)vp ≥0 guarantees the inner u-sum is ≥0 by Griﬃths’ ﬁrst inequality [4].
Expanding ⟨σC⟩Z2(Jmax) = (P
∂S=C τ |S|)/(P
∂S0=∅τ |S0|) (τ = tanh Jmax), cancelling edge-disjoint
closed components against the denominator, using |S1| ≥min(RT, L2 −RT) = RT, and exploring
S1 by a deterministic FIFO link queue splitting each plaquette weight ρ4
d into four edge-credits
ρd (where even-parity interior links contribute ≤ρ2
d
2 [(1 + ρd)2d−4 + (1 −ρd)2d−4] < Fd(ρd) ≤1 and
boundary links ≤FC,d(ρd)) completes the proof.
□
4. All-Coupling d-Dimensional Heat-Kernel Semigroup Enclosures
For any t > 0 and δ ∈(0, π), deﬁne the Jacobi–Poisson mean-value remainder
ηt(δ) :=
2δ
sin δ
∞
X
n=1

1 + 2(2πn + δ)2
t

e−4πn(πn−δ)
t
,
(8)
and for any geodesic-ball radius ε ∈(0, π/4) on SU(2), deﬁne V (ε) :=
ε−sin ε cos ε
π
, u1(ε) :=
2 sin3 ε
3(ε−sin ε cos ε), and γ(δ) :=
δ2
1−cos δ.
Theorem 4.1 (Dimensional Monotonicity, Semigroup Hölder Upper Bound, and Schur-Averaged
Ball Lower Bound). Set fHK
d
(t) := lim infL→∞fHK
Td
L (t) and f
HK
d
(t) := lim supL→∞fHK
Td
L (t), with
fHK,0
d
(t) and f
HK,0
d
(t) obtained by subtracting
d
2

ln KG
t (I).


HEAT-KERNEL (MENOTTI–ONOFRI) AND MANTON LATTICE YANG–MILLS BOUNDS
5
(1) (Exact dimensional monotonicity and all-group semigroup upper bound) For every com-
pact connected Lie group G, every d ≥2, every ﬁnite L ≥2, and every t > 0,
fHK
Td
L (t) ≥fHK
Td−1
L
(t) ≥· · · ≥fHK
T2
L (t) > 0,
whence fHK
d
(t) ≥0,
and in the thermodynamic limit,
f
HK
3D (t) ≤ln KG
2t(I),
f
HK
4D (t) ≤3 ln KG
2t(I),
f
HK
d
(t) ≤(d −1)

ln KG
2t(I) +
d
2 −2

ln KG
t (I)

(d ≥4),
(9)
matching the exact d-dimensional one-loop entropy coeﬃcient
d−1
2
 dim G
2
ln(1/t) (equiva-
lently −(d −1) dim G
2
ln(1/t) for f
HK,0
d
(t)) as t →0+.
(2) (Schur-averaged geodesic-ball lower bound on SU(2)) For every d ≥3, t > 0, and ε ∈
(0, π/4) with ηt(4ε) < 1, setting L0(t) := t
4 + ln(2√π) −3
2 ln t,
fHK
d
(t) ≥fHK,lo
d
(t; ε) := max
n
0, (d −1)Etemp(t; ε) +
d −1
2

Espat(t; ε) + (d −1) ln V (ε)
o
,
Etemp(t; ε) := L0(t) + ln
1 −ηt(2ε)

−γ(2ε)
t
1 −u1(ε)2
,
Espat(t; ε) := L0(t) + ln
1 −ηt(4ε)

−γ(4ε)
t
1 −u1(ε)4
,
(10)
which for ε ≍
√
t also matches the exact one-loop entropy coeﬃcient
d−1
2
 3
2 ln(1/t) with
O(1) gap as t →0+.
Proof. (1) Dimensional monotonicity via transfer-matrix positivity: Split Td
L = Td−1
L
×(Z/LZ) into
L spatial slices with link variables U (τ) ∈GE(Td−1
L
) and temporal links g(τ) ∈GV (Td−1
L
). On H :=
L2(GE(Td−1
L
), dU), let Ks be linkwise convolution by KG
s (K2
t/2 = Kt), let Πinv be the orthogonal
projection onto gauge-invariant functions, and let Vt be multiplication by Q
p∈P(Td−1
L
) KG
t (Up) > 0.
Because KG
s is central and smooth, Kt/2 is self-adjoint and Hilbert–Schmidt and commutes with
Πinv; integrating out the temporal links g(τ) yields the exact trace representation
ZHK
Td
L (t) = TrH(eTL),
eT := Πinv Kt/2 Vt Kt/2 Πinv = (V1/2
t
Kt/2Πinv)∗(V1/2
t
Kt/2Πinv) ≥0.
Since eT is trace-class and positive semideﬁnite, every eigenvalue λn(eT) ≥0.
Testing on the
normalized constant state 1 ∈H (Πinv1 = 1 and Kt/21 = 1 since
R
G KG
t/2 = 1) gives
ZHK
Td
L (t) =
X
n
λn(eT)L ≥λmax(eT)L ≥⟨1, eT 1⟩L = ⟨1, Vt 1⟩L =
ZHK
Td−1
L
(t)
L,
so fHK
Td
L (t) ≥fHK
Td−1
L
(t). Inducting down to d = 2, where ZHK
T2
L (t) = P
λ e−t
2 C2(λ)L2 > 1 (Theo-
rem 2.1(2)), proves fHK
Td
L (t) ≥fHK
T2
L (t) > 0 for all d ≥2 and L ≥2, whence fHK
d
(t) ≥0.
Semigroup Hölder upper bound: Group plaquettes into the d axial sets P (µ) (all (d −1)V
plaquettes containing direction µ; each plaquette lies in exactly 2 sets) and apply d-way Hölder’s
inequality:
ZHK
Td
L (t) =
Z
G|E|
d
Y
µ=1
 Y
p∈P (µ)
KG
t (Up)d/2
!1/d
dU ≤
d
Y
µ=1


Z
G|E|
Y
p∈P (µ)
KG
t (Up)d/2 dU


1/d
.


6
LLUÍS ERIKSSON
Fixing axial gauge Ux,µ = I on 0 ≤xµ ≤L −2 makes the (d −1)(L −1)Ld−1 non-boundary pla-
quettes in P (µ) i.i.d. Haar variables while the (d−1)Ld−1 boundary plaquettes obey KG
t (Up)d/2 ≤
KG
t (I)d/2 (O(1/L) per site), giving f
HK
d
(t) ≤(d −1) ln
R
G KG
t (U)d/2 dU. By the exact semigroup
identity
R
G KG
t (U)2 dU = (KG
t ∗KG
t )(I) = KG
2t(I): for d = 4, d/2 = 2 yields 3 ln KG
2t(I) directly;
for d = 3, Cauchy–Schwarz gives
R
K3/2
t
≤(
R
Kt)1/2(
R
K2
t )1/2 = KG
2t(I)1/2, yielding ln KG
2t(I); for
d ≥4, Kd/2
t
≤Kt(I)d/2−2K2
t yields (9).
(2) Pair (+n, −n) in (3): for fn(θ) := (2πn + θ)e−(2πn+θ)2/t −(2πn −θ)e−(2πn−θ)2/t, the Mean
Value Theorem on [−θ, θ] gives ξ ∈(−θ, θ) with fn(θ)/ sin θ =
2θ
sin θ(1−2(2πn+ξ)2
t
)e−(2πn+ξ)2/t. For
every θ ∈[0, δ] (0 < δ < π),
θ
sin θ ≥1 and 2πn + ξ ∈[2πn −δ, 2πn + δ], yielding
KSU(2)
t
(θ) ≥et/4 2√π
t3/2 e−θ2/t1 −ηt(δ)

(∀θ ∈[0, δ]).
Now ﬁx axial gauge U(⃗x,τ),d = I2 on 0 ≤τ ≤L−2, and take as Gibbs variational trial measure the
product of uniform Haar measures µε restricted to the geodesic ball Bε(I2) = {θ(U) ≤ε} on all
(d−1)V spatial links (with Haar measure on the Ld−1 boundary temporal links, an O(1/L) term).
Direct integration gives Vol(Bε) = 2
π
R ε
0 sin2 θ dθ = V (ε) and Eµε[cos θ] =
2
πV (ε)
R ε
0 sin2 θ cos θ dθ =
u1(ε), so by SU(2) Schur’s lemma Eµε[U] = u1(ε)I2. By the triangle inequality for dgeo, every
non-boundary temporal plaquette has θp ≤2ε and every spatial plaquette has θp ≤4ε; since
θ2/(1 −cos θ) ≤γ(δ) on [0, δ], Eµε[θ(U1U −1
2 )2] ≤γ(2ε)(1 −u1(ε)2) and Eµε[θ(U1U2U −1
3 U −1
4 )2] ≤
γ(4ε)(1 −u1(ε)4). Since DKL(µ⊗(d−1)V
ε
∥Haar) = −(d −1)V ln V (ε), Gibbs’ variational inequality
and L →∞prove (10).
□
5. Exact Heat-Kernel Bakry–Émery Curvature on SU(2)
Equip SU(2)|E| with the product bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X†Y )
(RicSU(2) = 1 · gHS), write −SHK(U) := −P
p∈P ln KSU(2)
t
(Up), and set
A2(t) :=
∞
X
m=2
m2(m2 −1)
6
e−t
4 (m2−1).
(11)
Theorem 5.1 (Exact Heat-Kernel Bakry–Émery Curvature and Volume-Uniform LSI). Fix d ≥
2, L ≥2, and t > 0 with Klb
t (t) > 0. Deﬁne
κHK(d, t) := 1 −8(d −1) A2(t)
Klb
t (t).
(12)
Then every geodesic Ue(s) = esXeUe (X ∈su(2)|E|) satisﬁes Hess(−SHK)(X, X) ≥−8(d −
1) A2(t)
Klb
t (t)∥X∥2
HS. Whenever κHK(d, t) > 0, Ric + Hess(−SHK) ≥κHK gHS > 0 uniformly in L ≥
2, certifying a volume-uniform log-Sobolev inequality Entµ(f2) ≤
2
ρLS Eµ[|∇f|2
HS] with ρLS ≥
κHK [1, 2], Poincaré spectral gap λ1 ≥κHK, and VarHK(Pp) ≤
2
κHK for Pp(U) := 1
2 Re Tr(Up).
Proof. Along any geodesic Ue(s) = esXeUe, diﬀerentiating −ln KSU(2)
t
(Up(s)) twice gives
d2
ds2


s=0
−ln KSU(2)
t
(Up(s))

= −(KSU(2)
t
(Up))′′
KSU(2)
t
(Up)
+
 
(KSU(2)
t
(Up))′
KSU(2)
t
(Up)
!2
≥−


(KSU(2)
t
(Up))′′


Klb
t (t)
,
dropping the non-negative square. For each spin-j irrep ρm (m = 2j + 1), the Dynkin index
is T(m) = m(m2−1)
6
, so Trm(dρm(X)†dρm(X)) = m(m2−1)
6
∥X∥2
HS for all X ∈su(2). Expanding


HEAT-KERNEL (MENOTTI–ONOFRI) AND MANTON LATTICE YANG–MILLS BOUNDS
7
d2
ds2 χm(Up(s))|s=0 over the 4 links of p via Cauchy–Schwarz gives


χm(Up)′′


 ≤m(m2 −1)
6
 4
X
j=1
∥Xej∥HS
!2
≤2
3m(m2 −1)
4
X
j=1
∥Xej∥2
HS.
Multiplying by me−t
4 (m2−1) and summing m ≥2 yields |(KSU(2)
t
(Up))′′| ≤4A2(t) P4
j=1 ∥Xej∥2
HS.
Since each link lies in 2(d −1) plaquettes, summing over p ∈P yields Hess(−SHK)(X, X) ≥
−8(d−1) A2(t)
Klb
t (t)∥X∥2
HS. Combining with RicSU(2)|E| = 1·gHS and |∇Pp|2
HS = 2 sin2 θp ≤2 completes
the proof.
□
6. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certiﬁed benchmarks from certify_heat_kernel_manton.py
at true 140-digit mpmath.iv precision (mp.mp.dps = mp.iv.dps = 140) with zero black-box spe-
cial functions and zero quadrature (direct outward ﬂooring/ceiling at scale 1012, displayed to 6
outward-rounded decimal places).
(a) 2D SU(2) String Tensions (σM vs. σHK)
0
1.0
2.0
3.0
0
3
6
9
12
Heat-Kernel 3/(2β)
Manton σ2D,M
1/2
Coupling β = 2/t
2D String tension σ1/2
(b) 4D Heat-Kernel One-Loop Lock
0
5
10
15
20
10
20
40
80
UB 3 ln K2t(0)
LB Ball Gibbs
Inverse diﬀusion time 1/t (log scale)
Free energy fHK
4D (t)
Figure 1. Certiﬁed 140-digit non-perturbative bounds for Heat-Kernel and Man-
ton SU(2) lattice Yang–Mills theory (Tables 1 and 2). (a) Exact 2D fundamental
string tensions σ2D,M
1/2
(β) vs. σ2D,HK
1/2
=
3
2β converging cleanly at weak coupling
(Theorem 2.1). (b) Parallel linear growth in ln(1/t) of the 4D Heat-Kernel semi-
group upper bound 3 ln K2t(0) and Schur-averaged ball lower bound (locked con-
stant gap ≈6.20), conﬁrming exact one-loop entropy matching 9
2 ln(1/t) (Theo-
rem 4.1).
Remark 6.1 (Scope of Mechanical Veriﬁcation in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 kernel HeatKernelMantonCerts.lean (src/lean/) compiles cleanly
under lean -DwarningAsError=true with exit code 0 and 0 axioms (not even propext,
Quot.sound, or Classical.choice), mechanically verifying the SU(2) Dynkin indices, Weighted-
Kraft polynomials, and all 24 1012-scaled outward integer inequalities (while the continuous Haar-
measure, Jacobi–Poisson, semigroup, and Riemannian Hessian derivations are proved analyti-
cally in Sections 2–5): hk_manton_combinatorics_verified, table1_2d_actions_certified,
table2_semigroup_enclosures_certified, table3_confinement_and_bakry_certified, and
all_24_hk_manton_benchmarks_certified. Direct Jacobi–Poisson, Manton quadrature, MVT
ball, SU(2)4 ﬁnite-diﬀerence Hessian, 80-digit, and JSON/Lean/LATEX parity tests pass in tests/
test_heat_kernel_manton.py (4/4 pytest).


8
LLUÍS ERIKSSON
Table 1. Eight exact 140-digit 2D SU(2) Wilson–Manton–Heat-Kernel compar-
ison certiﬁcates (β = 2/t, Theorems 2.1 and 3.1(1)): every row veriﬁes the exact
pointwise domination sandwich fW,0
2D ( π2
4 β) ≤fM,0
2D (β) ≤fW,0
2D (β) and exact 2D
fundamental string tensions. Lower bounds round downward; upper bounds up-
ward.
β
f W,0
2D ( π2
4 β) (LB)
f M,0
2D (β) (LB)
f W,0
2D (β) (UB)
f HK,0
2D
(2/β) (LB)
σ2D,M
1/2
(LB)
σ2D,HK
1/2
(LB)
1/2
−1.049126
−0.604749
−0.468911
−0.184131
1.623513
3.000000
1
−1.784053
−1.064796
−0.877500
−0.725792
1.064808
1.500000
2
−2.705942
−1.724189
−1.535865
−1.515513
0.629882
0.750000
3
−3.283042
−2.188593
−2.030896
−2.040377
0.445443
0.499999
4
−3.700100
−2.544838
−2.414909
−2.430233
0.344070
0.375000
6
−4.294421
−3.075472
−2.982148
−2.996764
0.236174
0.249999
8
−4.719204
−3.467351
−3.395147
−3.407454
0.179707
0.187500
12
−5.320786
−4.035328
−3.985810
−3.994818
0.121531
0.124999
Table 2. Eight 140-digit all-coupling 3D and 4D SU(2) Heat-Kernel semigroup
free-energy enclosures (Theorem 4.1) with geodesic-ball radius witness ε, bounding
both unnormalized fHK
d
(t), f
HK
d
(t) and 0-normalized fHK,0
d
(t), f
HK,0
d
(t).
Across
all doublings of 1/t, the gap stays inside [3.95, 3.99] (3D, t ∈[1/160, 1/20]) and
[6.20, 6.30] (4D, t ∈[1/80, 1/10]), conﬁrming exact one-loop entropy matching.
Lower bounds round downward; upper bounds upward.
d
t
Witness ε
f HK,lo
d
(LB)
f HK,ub
d
(UB)
f HK,0,lo
d
(LB)
f HK,0,ub
d
(UB)
3
1/20
0.18
0.757491
4.744390
−16.557341
−12.570441
3
1/40
0.12
1.805210
5.771611
−18.610034
−14.643633
3
1/80
0.09
2.852295
6.805082
−20.672736
−16.719949
3
1/160
0.06
3.888065
7.841678
−22.751441
−18.797828
4
1/10
0.20
4.888878
11.189007
−23.577461
−17.277331
4
1/20
0.14
7.992289
14.233170
−26.637374
−20.396493
4
1/40
0.10
11.106621
17.314832
−29.723867
−23.515656
4
1/80
0.07
14.218102
20.415244
−32.831961
−26.634818
Table 3. Eight 140-digit certiﬁcates for d ≥3 Z2 strong-coupling fundamental
conﬁnement (Rows 1–4, Theorem 3.1(2) with ρ3 = 0.55, ρ4 = 0.39) and exact
Heat-Kernel SU(2) Bakry–Émery LSI curvature (Rows 5–8, Theorem 5.1, reaching
βHK = 4/11 in 4D — 4.36× deeper than Wilson SU(2)’s 1/12; note Varub
HK =
2/κHK > 1 at N = 2 is conservative alongside the trivial |Pp| ≤1 bound, while
ρLS ≥κHK > 0 and λ1 ≥κHK are strictly non-trivial).
Lower bounds round
downward; upper bounds upward.
Regime
d
Parameter
τ ub / Klb
t
Hub
HK / —
σlo
1/2 / κlo
HK
Guarantee
HK Z2 conf.
3
t = 6
τ ≤0.044492
—
σ ≥0.721113
Area law
HK Z2 conf.
4
t = 8
τ ≤0.009917
—
σ ≥0.847169
Area law
Manton Z2 conf.
3
β = 1/40
τ ≤0.061607
—
σ ≥0.395633
Area law
Manton Z2 conf.
4
β = 1/125
τ ≤0.019737
—
σ ≥0.158844
Area law
HK Bakry–Émery
2
t = 5
Klb
t ≥0.905520
H ≤0.420361
κ ≥0.579639
LSI + gap
HK Bakry–Émery
3
t = 5
Klb
t ≥0.905520
H ≤0.840721
κ ≥0.159279
LSI + gap
HK Bakry–Émery
4
t = 11/2
Klb
t ≥0.935195
H ≤0.834755
κ ≥0.165245
LSI + gap
HK Bakry–Émery
4
t = 7
Klb
t ≥0.979002
H ≤0.257528
κ ≥0.742472
LSI + gap


HEAT-KERNEL (MENOTTI–ONOFRI) AND MANTON LATTICE YANG–MILLS BOUNDS
9
7. Conclusion
We have established four cluster-expansion-free non-perturbative theorems for Menotti–Onofri
Heat-Kernel and Manton geodesic lattice Yang–Mills theory: exact Jacobi–Poisson and positive
backward-recurrence 2D thermodynamics with exact all-coupling Casimir scaling; exact ﬁnite-L
Wilson–Manton domination and Z2 conﬁnement in d ≥3; exact dimensional monotonicity and
all-coupling d-dimensional Heat-Kernel semigroup enclosures matching exact one-loop entropy
across every compact connected Lie group; and Heat-Kernel Bakry–Émery curvature reaching
4.36× deeper into weak coupling in 4D than Wilson’s action.
Extending the Schur-averaged
geodesic-ball lower bound to higher-rank SU(N) (N ≥3) heat kernels is a natural next step.
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diﬀusion operators,
Springer, 2014.
3. Jean-Michel Drouﬀe, Transitions and duality in gauge lattice systems, Physical Review D 18 (1978), no. 4,
1174–1182.
4. Jean Ginibre, General formulation of Griﬃths’ inequalities, Communications in Mathematical Physics 16 (1970),
no. 4, 310–328.
5. Nicholas S. Manton, An alternative action for lattice gauge theories, Physics Letters B 96 (1980), no. 3–4,
328–330.
6. Pietro Menotti and Enrico Onofri, The action of SU(N) lattice gauge theory in terms of the heat kernel on the
group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
7. Alexander A. Migdal, Recursion equations in gauge ﬁeld theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
8. B. E. Rusakov, Loop averages and partition functions in U(N) gauge theory on two-dimensional manifolds,
Modern Physics Letters A 5 (1990), no. 9, 693–703.
9. Kenneth G. Wilson, Conﬁnement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-1JFTJC55Q98RSSHN/
