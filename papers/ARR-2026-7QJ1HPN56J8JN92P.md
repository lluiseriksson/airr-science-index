# Exact Non-Perturbative Bounds for Lattice Yang-Mills Glueball Correlators and Plaquette Spectral Gaps: All-Coupling Reflection-Positivity Spectral Ceilings, Exact 2D SU(2) and SU(3) Character-Expansion Benchmarks, and Volume-Independent 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/](https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/ARR-2026-7QJ1HPN56J8JN92P-v1.pdf](https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/ARR-2026-7QJ1HPN56J8JN92P-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7QJ1HPN56J8JN92P` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills glueball correlator, plaquette susceptibility, Osterwalder-Seiler reflection positivity, Migdal-Rusakov character expansion, Gross-Witten-Wadia crossover, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.77/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731261](https://doi.org/10.5281/zenodo.24731261) · **ARK:** [ark:/77985/a1arr20267qj1hpn56j8jn92p.v1](https://n2t.net/ark:/77985/a1arr20267qj1hpn56j8jn92p.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice Yang-Mills Glueball Correlators and Plaquette Spectral Gaps: All-Coupling Reflection-Positivity Spectral Ceilings, Exact 2D SU(2) and SU(3) Character-Expansion Benchmarks, and Volume-Independent 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-7QJ1HPN56J8JN92P (v1). https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/ https://doi.org/10.5281/zenodo.24731261

```bibtex
@article{arr_2026_7qj1hpn56j8jn92p,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice Yang-Mills Glueball Correlators and Plaquette Spectral Gaps: All-Coupling Reflection-Positivity Spectral Ceilings, Exact 2D SU(2) and SU(3) Character-Expansion Benchmarks, and Volume-Independent 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7QJ1HPN56J8JN92P (v1)},
  url     = {https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/},
  doi     = {10.5281/zenodo.24731261},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for scalar (0++) spatial-plaquette glueball correlators C_{0++}(t) and plaquette susceptibilities in SU(N) lattice Yang-Mills theory and QCD (N >= 2) on periodic tori T_{N_s}^{D-1} x T_{N_tau}. First, at every beta >= 0 in any dimension D >= 3 with even N_tau >= 4, Osterwalder-Seiler reflection positivity proves non-negativity, spectral convexity, monotonicity of C_{0++}(t), and the exact all-coupling spectral upper bound M_{0++}(N_s) <= 2 arccoth(chi_{0++}^{(inf)} / G_0^{(inf)}) on the fixed-N_s transfer-matrix gap. Second, in 2D SU(2) and SU(3) lattice Yang-Mills theory on T_L^2 (L >= 2), exact Migdal-Rusakov character expansions yield the representation-variance identity C_{pp} = Var_{w_R}(c_R'/c_R) and rigorous exponential tail bounds O(u_max^{L^2}) via |c_R'|, |c_R''| <= d_R c_1, certifying the SU(3) Gross-Witten-Wadia crossover peak (~0.0767 near beta ~ 3.48) and SU(2)/SU(3) crossing (~3.90). Third, in 4D lattice QCD at strong coupling kappa_QCD > 0, Bakry-Emery logarithmic Sobolev inequalities and exact spatial-slice link counting prove volume-independent variance and sub-Gaussian Herbst concentration for both O_s and the time-averaged correlator estimator C_{0++}(t) with explicit constants 16/(3N) and 64/(3N). All 26 benchmark rows are certified at 140 digits, cross-checked by 4/4 pytest, and verified as discrete inequalities in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE YANG–MILLS
SCALAR 0++ GLUEBALL PLAQUETTE CORRELATORS: ALL-COUPLING
REFLECTION-POSITIVITY SPECTRAL FLOORS AND MASS-GAP BOUNDS,
EXACT 2D SU(2) AND SU(3) CLOSED FORMS, AND
VOLUME-INDEPENDENT 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three rigorous, cluster-expansion-free non-perturbative theorems for scalar
0++ spatial-plaquette glueball correlators G0++(t) and plaquette susceptibilities χ0++ in SU(N) lat-
tice Yang–Mills theory (N ≥2). First, in every dimension D ≥3 and at every Wilson coupling
β > 0 on periodic tori Λ = TD−1
Ns
× TNτ with even side lengths Ns, Nτ ≥4, we prove strict posi-
tivity of the Osterwalder–Seiler transfer matrix T0 > 0 (via strict positivity of all SU(N) Wilson
character coeﬀicients cR(β) > 0), establishing strict positivity G0++(t) > 0, discrete log-convexity
G0++(t)2 ≤G0++(t−1)G0++(t+1), monotone non-increasing effective glueball masses Meﬀ(t), geo-
metric lower bounds G0++(t) ≥G0++(0)(G0++(1)/G0++(0))t, and in the Nτ →∞limit at fixed Ns
the exact all-coupling mass-gap upper bound M0++(Ns) ≤2 arccoth(χ(∞)
0++/G(∞)
0
) = ln
χ(∞)
0++ +G(∞)
0
χ(∞)
0++ −G(∞)
0
whenever χ(∞)
0++ > G(∞)
0
. Second, on the 2D periodic torus T2
L (L ≥2), we prove an exact topo-
logical variance identity for the connected two-plaquette correlator between any two distinct pla-
quettes p1̸ = p2, namely Cpp(β; L) = VarwR(c′
R(β)/cR(β)) ≥0 with wR ∝(cR(β)/dR)L2, showing
how Cpp(β; L) vanishes exponentially in L2 as L →∞while the global plaquette susceptibility
converges to χ2D
P (β) =
d
dβ ufund(β). For physical SU(3), exact Bars–Green Toeplitz Bessel differen-
tiation certifies the non-monotone 2D Gross–Witten–Wadia specific-heat crossover peak (χ2D,SU(3)
P
rising from 1/18 ≈0.0556 at β = 0 to a peak ≈0.0767 near β ≈3.48, with ≈0.0762 at β = 3,
and overtaking monotone SU(2) near β ≈3.90). Third, on 4D periodic tori in the Bakry–Émery
strong-coupling window κQCD > 0 (both pure Yang–Mills Nf = 0 and staggered QCD Nf ≥1),
spatial-slice gradient counting (4 spatial plaquettes per spatial link, 0 per temporal link) proves
the volume-independent bounds G0++(0) ≤
16
3NκQCD , χ0++ ≤
16
3NκQCD , V Var( bC0++(t)) ≤
64
3NκQCD ,
and sub-Gaussian Herbst concentration for both O and the two-slice glueball correlator estimator
bC0++(t). All 26 benchmark rows are certified in true 140-digit mpmath.iv interval arithmetic (zero
black-box special functions, zero quadrature), cross-checked by 4/4 independent pytest suites, and
the 26 exported discrete inequalities and exact rational Bakry–Émery bounds are formally verified
without axioms in standalone zero-import Lean 4.36.0 via rfl (while the analytical theorems are
proved on paper).
1. Introduction
The lightest JPC = 0++ scalar glueball mass M0++ is the primary non-perturbative mass gap
of pure SU(N) Yang–Mills theory [10, 6, 5]. On a Euclidean lattice, the standard interpolating
operator for the 0++ channel at time slice t is the slice-averaged spatial plaquette Ot(U), whose
connected two-slice correlator G0++(t) = ND−1
s
Cov(Ot, O0) and zero-momentum susceptibility
χ0++ = P
t G0++(t) govern both the effective glueball mass and the bulk specific heat. Establishing
exact, cluster-expansion-free spectral bounds, finite-volume 2D benchmarks, and rigorous 4D finite-
volume variance and concentration inequalities for Ot and bC0++(t) provides clean analytic anchors
for lattice glueball spectroscopy.
We prove three complementary non-perturbative theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling reflection-positivity spectral bounds and mass-gap ceiling (Theo-
rem 2.1): At every coupling β > 0 and every D ≥3 on periodic tori Λ = TD−1
Ns
× TNτ
(Ns, Nτ ≥4 even), strict positivity of all SU(N) character coeﬀicients cR(β) > 0 implies
T0 > 0 on the gauge-invariant slice Hilbert space H0 [7, 9]. Consequently, G0++(t) > 0
strictly for all 0 ≤t ≤Nτ −1, G0++(t) is log-convex with non-increasing effective mass
Meﬀ(t), G0++(t) ≥G0++(0)rt (r := G0++(1)/G0++(0)), and in the Nτ →∞limit the exact
spectral mass gap obeys M0++ ≤ln χ0+++G0++(0)
χ0++−G0++(0) = 2 arccoth(χ0++/G0++(0)).
(2) Exact 2D finite-torus connected plaquette correlator and Bars–Green SU(3)
crossover peak (Theorem 3.1): On T2
L (L ≥2) via Migdal–Rusakov character ex-
pansion [4, 8], the connected correlator between any two distinct plaquettes p1̸ = p2
equals the exact representation-ensemble variance Cpp(β; L) = VarwR(c′
R(β)/cR(β)) ≥0
(wR ∝(cR/dR)L2), while χ2D
P (β; L) = Var(Pp) + (L2 −1)Cpp(β; L) →
d
dβufund(β) as
L →∞. For SU(3), analytic second differentiation of the Bars–Green Toeplitz Bessel de-
terminant [3] certifies the non-monotone Gross–Witten–Wadia specific-heat peak (≈0.0767
near β ≈3.48).
(3) Volume-independent 4D Bakry–Émery concentration for 0++ glueball observ-
ables (Theorem 4.1): In the 4D Bakry–Émery window κQCD > 0 [1, 2], counting the
4 spatial plaquettes per spatial link (0 per temporal link) proves G0++(0) ≤
16
3NκQCD ,
χ0++ ≤
16
3NκQCD , V Var( bC0++(t)) ≤
64
3NκQCD , and Herbst sub-Gaussian tails with explicit
rates cO = 3NκQCD
32
and cC = 3NκQCD
128
.
Section 2 defines the observables and proves Theorem 2.1. Section 3 proves Theorem 3.1. Sec-
tion 4 proves Theorem 4.1. Section 5 presents all 26 certified benchmark rows (Tables 1–3) and
Figure 1. Section 6 summarizes the 140-digit certification, the 4/4 pytest suite, scope bound-
aries, and the exact scope of the zero-axiom Lean 4.36.0 formal check (the 26 exported discrete
inequalities and exact rational bounds via rfl, while the analytical theorems are proved on paper).
2. All-Coupling Reflection-Positivity Spectral Bounds for 0++ Glueballs
Let Λ = TD−1
Ns
×TNτ (D ≥3) be a D-dimensional periodic torus with even side lengths Ns, Nτ ≥
4, spatial volume Vs := ND−1
s
, and total volume V = VsNτ. With link variables Uµ(x) ∈SU(N)
(N ≥2) and Wilson action
SW (U) := β
X
p∈P

1 −1
N Re Tr Up

,
β > 0,
(1)
let dµβ(U) := Z−1
β e−SW (U) dµH(U) be the pure Yang–Mills Gibbs measure. On each time slice
t ∈TNτ , let P(t)
sp denote the set of
D−1
2

Vs unoriented spatial elementary plaquettes contained
entirely within slice xD = t, and define the scalar 0++ slice-averaged spatial-plaquette operator
and its spacetime average:
Ot(U) :=
1
|P(t)
sp |
X
p∈P(t)
sp
1
N Re Tr Up ∈[−1, 1],
O(U) := 1
Nτ
Nτ−1
X
t=0
Ot(U).
(2)
Define the connected 0++ glueball time-slice correlator, effective mass, and zero-momentum sus-
ceptibility:
G0++(t) := Vs Covµβ(Ot, O0),
Meﬀ(t) := −ln
G0++(t)
G0++(t −1),
χ0++ :=
Nτ−1
X
t=0
G0++(t) = V Varµβ(O).
(3)


SCALAR 0++ GLUEBALL PLAQUETTE CORRELATOR BOUNDS
3
Theorem 2.1 (All-Coupling Reflection-Positivity Spectral Floors and Mass-Gap Ceiling). Let
D ≥3, N ≥2, β > 0, and let Λ = TD−1
Ns
× TNτ have even side lengths Ns, Nτ ≥4.
(1) Strict positivity of T0 and G0++(t):
The Osterwalder–Seiler transfer matrix T0 on
the gauge-invariant slice Hilbert space H0 is strictly positive definite (ker T0 = {0}, all
eigenvalues λn > 0). Consequently, G0++(t) > 0 strictly for every 0 ≤t ≤Nτ −1, with
G0++(Nτ −t) = G0++(t).
(2) Discrete log-convexity, monotone effective mass, and geometric floor: For every
1 ≤t ≤Nτ −2,
G0++(t)2 ≤G0++(t −1) G0++(t + 1),
(4)
so Meﬀ(t) is monotonically non-increasing for 1 ≤t ≤Nτ/2. Setting r := G0++(1)/G0++(0) ∈
(0, 1), for every 0 ≤t ≤Nτ/2,
G0++(t) ≥G0++(0) rt,
χ0++ ≥G0++(0)

1 + 2
Nτ/2−1
X
t=1
rt + rNτ/2

.
(5)
(3) Infinite-Nτ spectral mass-gap upper bound: At fixed even Ns ≥4 as Nτ →∞, let
λ0 > λ1 ≥λ2 ≥· · · > 0 be the eigenvalues of T0 on H0 (with unique Perron–Frobenius
vacuum |0⟩) and M0++(Ns) := ln(λ0/λ1) > 0. Setting G(∞)
0
:= limNτ→∞G0++(0) > 0 and
χ(∞)
0++ := limNτ→∞χ0++ > G(∞)
0
, we have
χ(∞)
0++
G(∞)
0
≤coth
M0++(Ns)
2

⇐⇒
M0++(Ns) ≤ln
 
χ(∞)
0++ + G(∞)
0
χ(∞)
0++ −G(∞)
0
!
= 2 arccoth
 
χ(∞)
0++
G(∞)
0
!
,
(6)
as well as M0++(Ns) ≤−ln(G(∞)
1
/G(∞)
0
).
Proof. For part (1), dropping the irrelevant additive constant β|P| from SW (which cancels iden-
tically in all Gibbs expectations and rescales both T0 and Zβ = TrH0(T Nτ
0
) consistently) and
integrating out temporal links between adjacent time slices yields the compact self-adjoint transfer
matrix T0 on H0 := L2(SU(N)|Esp|)gauge [7, 9]. In temporal gauge on the inter-slice kernel (which
preserves H0 inner products by gauge invariance), for any ψ ∈H0 set ϕ(U) := e−1
2 Ssp(U)ψ(U).
Expanding each inter-slice plaquette weight e
β
N Re Tr(UeV †
e ) = P
R cR(β)χR(UeV †
e ) gives
⟨ψ, T0ψ⟩=
X
{Re}

Y
e∈Esp
cRe(β)
dRe



bϕ{Re}


2
HS,
where bϕ{Re} denotes the orthonormal Peter–Weyl Fourier coeﬀicients of ϕ (normalized with Q
e
p
dRe
so that ∥ϕ∥2
L2 = P
{Re} ∥bϕ{Re}∥2
HS). Because exp( β
N Re Tr U) = P
k,l≥0
(β/(2N))k+l
k!l!
(Tr U)k(Tr U)l
and every irreducible representation R of SU(N) occurs with strictly positive integer multiplic-
ity in (fund)⊗k ⊗(fund)⊗l for some (k, l) (and non-negative multiplicity for all (k, l)), we have
cR(β) > 0 strictly for every irrep R and every β > 0. Thus ⟨ψ, T0ψ⟩= 0 forces bϕ{Re} = 0 for all
{Re}, hence ϕ = 0 and ψ = 0, proving T0 > 0 (λn > 0 for all n). Because Ot depends solely on
spatial links inside slice t, writing e
O := b
O0 −⟨O0⟩I as a multiplication operator on H0 yields the
spectral representation
G0++(t) = Vs
Zβ
TrH0
T Nτ−t
0
e
O T t
0 e
O

= Vs
Zβ
X
n,k


⟨n| e
O|k⟩


2 λNτ−t
n
λt
k.
(7)
Since O0 is non-constant on SU(N)|Esp|, e
O̸ = 0, so at least one matrix element |⟨n| e
O|k⟩|2 > 0;
combined with λn, λk > 0, this proves G0++(t) > 0 strictly for all 0 ≤t ≤Nτ −1.


4
LLUÍS ERIKSSON
For part (2), applying Cauchy–Schwarz to (7) yields
G0++(t) = Vs
Zβ
X
n,k

|⟨n| e
O|k⟩|λ
Nτ −t+1
2
n
λ
t−1
2
k

|⟨n| e
O|k⟩|λ
Nτ −t−1
2
n
λ
t+1
2
k

≤
p
G0++(t −1) G0++(t + 1),
proving (4) and monotonicity of Meﬀ(t). Since G0++(1) < G0++(0) (by strict non-commutativity
of e
O with T0, or strictly r ∈(0, 1] with equality impossible for non-constant e
O since T0 has strictly
positive integral kernel), telescoping G(1)
G(0) ≤G(2)
G(1) ≤· · · ≤
G(t)
G(t−1) yields G0++(t) ≥G0++(0)rt, and
summing over t = 0, . . . , Nτ −1 using G(Nτ −t) = G(t) proves (5).
For part (3), the strictly positive smooth integral kernel of T0 ensures that T0 is trace-class
(P
n≥0 λn < ∞) with a unique simple top eigenvalue λ0 > λ1 and strictly positive Perron–
Frobenius ground state ψ0 > 0 (hence G(∞)
0
= Vs Varψ2
0(O0) > 0). Let e
O∞:= b
O0 −⟨0| b
O0|0⟩I;
since |⟨O0⟩µβ −⟨0| b
O0|0⟩| = O((λ1/λ0)Nτ ) and Tr(T0)/λ0 < ∞, the double sum over n, k ≥1 and
the n = k = 0 subtraction in (7) decay uniformly as O((λ1/λ0)min(t,Nτ−t)) with total Nτ-sum
O(Nτ(λ1/λ0)Nτ ) →0. Therefore G0++(t) →G(∞)
t
= P
n≥1 wne−Ent (with wn := Vs|⟨n| e
O∞|0⟩|2 ≥
0, P
n≥1 wn = G(∞)
0
> 0, En := ln(λ0/λn) ≥M0++(Ns) > 0), and dominated convergence justi-
fies limNτ→∞
PNτ−1
t=0
G0++(t) = G(∞)
0
+ 2 P∞
t=1 G(∞)
t
= χ(∞)
0++. (Note that every excited state with
wn > 0 lies in the 0++ sector and obeys En ≥ln(λ0/λ1), so (6) holds a fortiori for the 0++-channel
gap as well.) Hence G(∞)
1
= P
n≥1 wne−En ≤e−M0++(Ns)G(∞)
0
gives M0++(Ns) ≤−ln(G(∞)
1
/G(∞)
0
),
and summing G(∞)
0
+ 2 P∞
t=1 G(∞)
t
yields
χ(∞)
0++ =
X
n≥1
wn
1 + e−En
1 −e−En =
X
n≥1
wn coth
En
2

≤coth
M0++(Ns)
2
 X
n≥1
wn = G(∞)
0
coth
M0++(Ns)
2

,
since coth(x) is strictly decreasing on (0, ∞). Inverting coth(M/2) ≥χ/G0 > 1 proves (6).
□
3. Exact 2D Connected Plaquette Correlators and Bars–Green SU(3) Crossover
On the 2D periodic torus T2
L (L ≥2, area A := L2), the Migdal–Rusakov character expansion [4,
8] gives the exact partition function
ZT2
L(β) =
X
R
fR(β)A,
fR(β) := cR(β)
dR
,
cR(β) :=
Z
SU(N)
e
β
N Re Tr U χR(U) dU.
(8)
For any plaquette p, write Pp :=
1
N Re Tr Up, P(β; L) := E[Pp], Var(Pp) := E[P 2
p ] −P(β; L)2,
Cpp(β; L) := Cov(Pp1, Pp2) for any two distinct plaquettes p1̸ = p2, and χ2D
P (β; L) := A Var( 1
A
P
p Pp) =
1
A
d2
dβ2 ln ZT2
L(β).
Theorem 3.1 (Exact 2D Connected Plaquette Variance Identity and SU(2)/SU(3) Benchmarks).
On T2
L (L ≥2, A = L2) at any Wilson coupling β > 0 and any N ≥2:
(1) Exact topological representation-variance identity: Define the discrete probability
distribution wR(β; L) := fR(β)A/ZT2
L(β) over irreps R of SU(N). Then Cpp(β; L) is inde-
pendent of the separation between any two distinct plaquettes p1̸ = p2 and equals
P(β; L) = EwR
c′
R(β)
cR(β)

,
Var(Pp) = EwR
c′′
R(β)
cR(β)

−P(β; L)2,
Cpp(β; L) = VarwR
c′
R(β)
cR(β)

≥0,
(9)
with χ2D
P (β; L) = Var(Pp) + (A −1)Cpp(β; L).


SCALAR 0++ GLUEBALL PLAQUETTE CORRELATOR BOUNDS
5
(2) Exact finite-torus SU(2) Bessel series: For N = 2, indexing irreps by k = 2j ∈Z≥0
(dk = k + 1),
ck(β) = Ik(β) −Ik+2(β) = 2(k + 1)
β
Ik+1(β),
c′
k(β) = I|k−1|(β) −Ik+3(β)
2
,
c′′
k(β) = I|k−2|(β) + Ik(β) −Ik+2(β) −Ik+4(β)
4
.
(10)
(3) Thermodynamic limit (L →∞) and exact SU(3) Bars–Green susceptibility: For
every N ≥2 and β > 0, Cpp(β; L) →0 exponentially in L2 while limL→∞χ2D
P (β; L) =
limL→∞Var(Pp) =
d2
dβ2 ln c1(β) =
d
dβufund(β). For physical SU(3), setting g(x) := ZSU(3)(3x) =
P∞
n=−∞det[I|j−k+n|(x)]1≤j,k≤3 (x = β/3) [3],
u3(β) = g′(x)
3 g(x)


x=β/3
,
χ2D,SU(3)
P
(β) = d
dβ u3(β) = 1
9
"
g′′(x)
g(x) −
g′(x)
g(x)
2#


x=β/3
.
(11)
Proof. For part (1), differentiate ZT2
L(β) = P
R fR(β)A twice with respect to β using f′
R/fR = c′
R/cR
and f′′
R/fR = c′′
R/cR:
Z′
Z = A
X
R
wR
c′
R
cR
,
Z′′
Z = A
X
R
wR
c′′
R
cR
+ A(A −1)
X
R
wR
c′
R
cR
2
.
On the other hand, writing SP := P
p∈P Pp gives Z′/Z = E[SP ] = AP(β; L) and Z′′/Z = E[S2
P ] =
AE[P 2
p ]+P
p1̸=p2 E[Pp1Pp2]. To separate the diagonal and off-diagonal expectations directly without
assuming p1̸ = p2 independence, assign independent couplings {βp}p∈P to each plaquette in the
exact 2D gluing identity ZT2
L({βp}) = P
R
Q
p∈P fR(βp) [8]. Differentiating with respect to βp1 and
βp2 at βp ≡β yields E[P 2
p ] = P
R wR(c′′
R/cR) for p1 = p2 and E[Pp1Pp2] = P
R wR(c′
R/cR)2 for every
distinct pair p1̸ = p2. Subtracting P(β; L)2 proves (9) and χ2D
P
= Var(Pp) + (A −1)Cpp.
For part (2), Weyl integration on SU(2) gives ck(β) = 2
π
R π
0 eβ cos θ sin((k +1)θ) sin θ dθ = Ik(β)−
Ik+2(β) = 2(k+1)
β
Ik+1(β), and repeated application of I′
m(β) = 1
2(I|m−1|(β) + Im+1(β)) yields (10).
For part (3), since P
R d2
R(fR(β)/f1(β)) = eβ/c1(β) < ∞and umax := maxR̸=1 fR/f1 < 1, we
have w1(β; L) = 1 −O(uL2
max) and P
R̸=1 wR = O(uL2
max). Because |P(U)| ≤1, |χR(U)| ≤dR,
and eβP(U) > 0, differentiating cR(β) =
R
eβP(U)χR(U) dU gives |c′
R(β)|, |c′′
R(β)| ≤dRc1(β), i.e.,
|c′
R/cR|, |c′′
R/cR| ≤f1/fR. Consequently, for L ≥2 (L2 ≥4) and every R̸ = 1,
wR
c′
R
cR
2
≤
fR
f1
L2−2
,
wR


c′
R
cR


 ≤
fR
f1
L2−1
,
wR


c′′
R
cR


 ≤
fR
f1
L2−1
.
Summing over R̸ = 1 using P
R fR/f1 ≤P
R d2
R(fR/f1) = eβ/c1(β) < ∞shows that EwR[c′
R/cR] =
c′
1/c1 + O(uL2
max), EwR[(c′
R/cR)2] = (c′
1/c1)2 + O(uL2
max), and EwR[c′′
R/cR] = c′′
1/c1 + O(uL2
max). Hence
Cpp(β; L) = VarwR(c′
R/cR) = O(uL2
max) →0, while Var(Pp) →c′′
1/c1 −(c′
1/c1)2 =
d2
dβ2 ln c1(β) =
d
dβufund(β). For SU(3), c1(β) = g(β/3) yields (11) directly by the chain rule
d
dβ = 1
3
d
dx.
□
4. Volume-Independent 4D Bakry–Émery Concentration for 0++ Glueball
Observables
Let Λ = T3
Ns×TNτ be a 4D periodic torus with even side lengths Ns, Nτ ≥4 (Vs = N3
s , V = VsNτ,
|E| = 4V ). Consider the dynamical lattice QCD measure dµQCD(U) := Z−1e−SW (U)(det D(U))Nf dµH(U)
(γ := β/N2 ≥0, Nf ∈Z≥0, staggered Dirac operator D(U) = mI + Dhop(U) with bare quark mass


6
LLUÍS ERIKSSON
m > 0 and Kawamoto–Smit hopping Dhop(U) as in [5], reducing to pure Yang–Mills when Nf = 0),
with Bakry–Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(12)
In D = 4, each time slice t ∈TNτ contains |P(t)
sp | = 3Vs spatial plaquettes, and we define the
two-slice 0++ glueball product estimator at separation 0 ≤t ≤Nτ −1:
bC0++(t; U) := 1
Nτ
Nτ−1
X
s=0
Os+t(U) Os(U).
(13)
Theorem 4.1 (Volume-Independent 4D Bakry–Émery Concentration for 0++ Glueball Observ-
ables). Assume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ∈Z≥0, γ = β/N2 ≥0,
m > 0). Then µQCD satisfies LSI(κQCD), and for every U ∈SU(N)|E|, every 0 ≤t ≤Nτ −1, and
every u > 0:
(1) Spatial-plaquette Hilbert–Schmidt gradient ceilings:


∇HSOt(U)


2
HS ≤
16
3NVs
,


∇HSO(U)


2
HS ≤
16
3NV ,


∇HS bC0++(t; U)


2
HS ≤
64
3NV .
(14)
(2) Volume-independent variance and susceptibility ceilings (O(1/N2) large-N sup-
pression for Nf = 0):
G0++(0) = Vs VarµQCD(Ot) ≤
16
3NκQCD
,
χ0++ = V VarµQCD(O) ≤
16
3NκQCD
,
V VarµQCD
 bC0++(t)

≤
64
3NκQCD
.
(15)
(3) Herbst sub-Gaussian concentration: Setting cO := 3NκQCD
32
and cC := 3NκQCD
128
,
µQCD


O −EµQCD[O]


 ≥u

≤2 exp
−cO V u2
,
(16)
µQCD


 bC0++(t) −EµQCD[ bC0++(t)]


 ≥u

≤2 exp
−cC V u2
.
(17)
Proof. Because Ns, Nτ ≥4, no elementary plaquette repeats a link; on SU(N)|E| with bi-invariant
Hilbert–Schmidt metric (RicHS = N
2 I), each link belongs to 6 plaquettes giving | HessHS SW (η, η)| ≤
24γN∥η∥2
HS. For Nf ≥1, because ϵDhopϵ = −Dhop = D†
hop on even tori guarantees det D(U) > 0
strictly for m > 0, the fermion action SF (U) := −Nf ln det D(U) is globally real-analytic; writing
H := D†D ⪰m2I and G−:= DhopH−1, each edge contributes a 2×2 site block to D′ with coeﬀicient
1
2 so ∥D′∥2
HS = 1
2∥η∥2
HS, ∥D′′∥1 ≤∥η∥2
HS, ∥G−∥op ≤
1
2m, and Tr(mH−1D′′) = 0 by even/odd parity
ϵ, giving | HessHS SF (η, η)| ≤Nf m+1
2m2 ∥η∥2
HS. Thus RicHS + HessHS(SW + SF ) ⪰κQCDI, proving
LSI(κQCD) by Bakry–Émery [1, 2].
For part (1), for any single plaquette Pp = 1
N Re Tr Up containing link e once, differentiating along
Ue(τ) = eτηeUe gives ∥∇ePp∥HS ≤
1
√
N . In Ot(U) =
1
3Vs
P
p∈P(t)
sp Pp, each of the 3Vs spatial links
lying in time slice t participates in exactly 4 spatial plaquettes (two in each of the two orthogonal
spatial planes containing that link), whereas all temporal links and all links on slices s̸ = t have zero
derivative. Hence ∥∇eOt∥HS ≤
4
3Vs
√
N on all 3Vs spatial links of slice t, and summing squared norms
gives ∥∇HSOt∥2
HS ≤3Vs·
16
9V 2
s N =
16
3NVs . For O =
1
Nτ
PNτ−1
t=0
Ot, the supports of ∇Ot across different
time slices t are pairwise disjoint, so ∥∇HSO∥2
HS =
1
N2τ
PNτ−1
t=0
∥∇HSOt∥2
HS ≤
16
3NVsNτ =
16
3NV . For
bC0++(t) =
1
Nτ
PNτ−1
s=0
Os+tOs, any spatial link e on slice s appears only in Os, which enters two


SCALAR 0++ GLUEBALL PLAQUETTE CORRELATOR BOUNDS
7
terms in the sum with multiplier
1
Nτ (Os+t + Os−t) (reducing to
2
Nτ Os at t = 0 and
2
Nτ Os+Nτ/2
at t = Nτ/2). Since |Os±t(U)| ≤1 pointwise, ∥∇e bC0++(t)∥HS ≤
2
Nτ ∥∇eOs∥HS ≤
8
3V
√
N on all 3V
spatial links (and 0 on temporal links), yielding ∥∇HS bC0++(t)∥2
HS ≤3V ·
64
9V 2N =
64
3NV , proving (14).
Parts (2) and (3) follow immediately from (14) by Poincaré’s inequality and Herbst’s sub-
Gaussian concentration bound under LSI(κQCD) [2].
□
5. Certified 140-Digit Benchmarks and Visual Diagnostics
Tables 1–3 report all 26 certified benchmark rows computed in true 140-digit interval arith-
metic (mp.mp.dps = mp.iv.dps = 140, zero black-box special functions, zero quadrature) using
convergent power series with explicit rigorous remainder tails for In(x) and the Bars–Green deter-
minant sum, and exact rational arithmetic (‘Fraction‘) with exact integer floor/ceil for Table 3.
Table 1 certifies the exact 2D SU(2) finite-torus plaquette expectation P(β; L), single-plaquette
variance Var(Pp), topological off-diagonal connected correlator Cpp(β; L) = VarwR(c′
R/cR), and
global susceptibility χ2D
P (β; L) = Var(Pp)+(L2 −1)Cpp (Theorem 3.1(1)–(2)), demonstrating rapid
exponential suppression of Cpp from 4.83 × 10−3 at (L, β) = (2, 2) down to < 10−6 by L = 6. Ta-
ble 2 certifies the exact 2D thermodynamic SU(3) Bars–Green plaquette u3(β) and susceptibility
χ2D,SU(3)
P
(β) alongside SU(2), resolving the non-monotone SU(3) Gross–Witten–Wadia specific-heat
peak (≈0.0767 near β ≈3.48, with ≈0.0762 at β = 3, overtaking SU(2) near β ≈3.90). Table 3
certifies the exact rational 4D Bakry–Émery ceilings for G0++(0), χ0++, V Var( bC0++(t)), and Herbst
rates cO, cC across N ∈{2, 3, 4}, Nf ∈{0, 2}, and γ ∈{1/200, 1/100, 1/60}.
Table 1. Certified 140-digit exact 2D SU(2) finite-torus (T2
L) plaquette expecta-
tion P(β; L), single-plaquette variance Var(Pp), topological off-diagonal connected
correlator
Cpp(β; L)
=
VarwR(c′
R/cR),
and
susceptibility
χ2D
P (β; L)
(Theo-
rem 3.1(1)–(2)).
β
L
P (β; L) interval
Var(Pp) interval
Cpp(β; L) interval
χ2D
P (β; L) interval
1
2
[0.243260, 0.243261]
[0.221013, 0.221014]
[0.002825, 0.002826]
[0.229491, 0.229492]
2
2
[0.446144, 0.446145]
[0.157848, 0.157849]
[0.004828, 0.004829]
[0.172335, 0.172336]
4
2
[0.678662, 0.678663]
[0.065724, 0.065725]
[0.002402, 0.002403]
[0.072931, 0.072932]
1
4
[0.240193, 0.240194]
[0.221725, 0.221726]
[0.000000, 0.000001]
[0.221725, 0.221726]
2
4
[0.433128, 0.433129]
[0.162709, 0.162710]
[0.000000, 0.000001]
[0.162712, 0.162713]
4
4
[0.658185, 0.658186]
[0.073385, 0.073386]
[0.000015, 0.000016]
[0.073615, 0.073616]
6
4
[0.763353, 0.763354]
[0.036695, 0.036696]
[0.000030, 0.000031]
[0.037146, 0.037147]
4
6
[0.658047, 0.658048]
[0.073438, 0.073439]
[0.000000, 0.000001]
[0.073438, 0.073439]
6
6
[0.762728, 0.762729]
[0.036885, 0.036886]
[0.000000, 0.000001]
[0.036889, 0.036890]
8
6
[0.819269, 0.819270]
[0.021607, 0.021608]
[0.000000, 0.000001]
[0.021625, 0.021626]
Table 2. Certified 140-digit exact 2D thermodynamic (L →∞) SU(3) Bars–Green
plaquette u3(β) and susceptibility χ2D,SU(3)
P
(β) =
d
dβu3(β) vs. SU(2) (Theo-
rem 3.1(3)).
β
u3(β) interval
χ2D,SU(3)
P
(β) interval
u2(β) interval
χ2D,SU(2)
P
(β) interval
1
[0.060126, 0.060127]
[0.064575, 0.064576]
[0.240193, 0.240194]
[0.221725, 0.221726]
2
[0.128627, 0.128628]
[0.072018, 0.072019]
[0.433127, 0.433128]
[0.162709, 0.162710]
3
[0.203075, 0.203076]
[0.076216, 0.076217]
[0.567923, 0.567924]
[0.109539, 0.109540]
4
[0.279619, 0.279620]
[0.076131, 0.076132]
[0.658047, 0.658048]
[0.073438, 0.073439]
6
[0.422531, 0.422532]
[0.064880, 0.064881]
[0.762726, 0.762727]
[0.036885, 0.036886]
8
[0.535753, 0.535754]
[0.048391, 0.048392]
[0.819249, 0.819250]
[0.021611, 0.021612]
10
[0.618175, 0.618176]
[0.034763, 0.034764]
[0.854185, 0.854186]
[0.014111, 0.014112]
12
[0.677672, 0.677673]
[0.025364, 0.025365]
[0.877849, 0.877850]
[0.009918, 0.009919]


8
LLUÍS ERIKSSON
Table 3. Certified exact-rational 4D Bakry–Émery ceilings for G0++(0) and χ0++
(≤
16
3NκQCD ), V Var( bC0++(t)) (≤
64
3NκQCD ), and Herbst rates cO, cC (Theorem 4.1).
Arrows denote rigorous outward rounding (↓: lower bound; ↑: upper bound); m = –
indicates pure Yang–Mills (Nf = 0).
N
Nf
γ
m
κQCD (↓)
G0++(0), χ0++ (↑)
V Var( b
C0++) (↑)
cO (↓)
cC (↓)
2
0
1/100
–
0.520000
5.128206
20.512821
0.097500
0.024375
3
0
1/200
–
1.140000
1.559455
6.237817
0.320625
0.080156
3
0
1/100
–
0.780000
2.279203
9.116810
0.219375
0.054843
3
0
1/60
–
0.300000
5.925926
23.703704
0.084375
0.021093
4
0
1/100
–
1.040000
1.282052
5.128206
0.390000
0.097500
3
2
1/100
3
0.335555
5.298014
21.192053
0.094375
0.023593
3
2
1/100
4
0.467500
3.802734
15.210933
0.131484
0.032871
4
2
1/100
3
0.595555
2.238806
8.955224
0.223333
0.055833
β
χ2D
P (β)
0
2
4
6
8
10
12
0.00
0.05
0.10
0.15
0.20
0.25
SU(2) (L →∞)
SU(3) Bars–Green
(a) 2D χ2D
P (β) (SU(3) crossover peak)
γ
16
3NκQCD
0
0.004
0.008
0.012
0.016
0
3
6
9
12
SU(2), Nf = 0
SU(3), Nf = 2 (m = 3)
SU(3), Nf = 0
SU(4), Nf = 0
(b) 4D Bakry–Émery χ0++ ceiling vs. γ
Figure 1. Exact diagnostics from Theorems 3.1 and 4.1. (a) Exact 2D thermody-
namic plaquette susceptibility χ2D
P (β): monotone decrease for SU(2) vs. the non-
monotone SU(3) Gross–Witten–Wadia specific-heat crossover peak (≈0.0767 near
β ≈3.48, marked dot). (b) Volume-independent 4D Bakry–Émery susceptibility
ceiling G0++(0), χ0++ ≤
16
3NκQCD vs. γ = β/N2 across N ∈{2, 3, 4} (Nf = 0) and
dynamical SU(3) (Nf = 2, m = 3), exhibiting O(1/N2) large-N suppression for
Nf = 0.
6. Verification, Cross-Checks, and Scope Boundaries
(1) 140-digit interval certification: certify_glueball.py certifies all 26 rows in Tables 1–3
using true 140-digit mpmath.iv (mp.mp.dps = mp.iv.dps = 140), convergent power series
with explicit rigorous remainder tails for In(x) and the Bars–Green determinant sum (zero
black-box special functions, zero quadrature), and exact Fraction integer rounding for
Table 3.
(2) Independent pytest cross-checks (4/4 passing): test_glueball.py verifies: (i) di-
rect 2D SU(2) 2 × 2 Metropolis Monte Carlo at β = 2 matching P, Var(Pp), Cpp, χ2D
P ; (ii)
40,000-sample Haar SU(3) importance-sampling MC cross-checking u3(β) and the χ2D,SU(3)
P
crossover peak; (iii) central finite-difference verification of the 4D SU(3) gradient ceilings
in (14); and (iv) independent 100-digit recomputation of all 26 rows using mp.besseli and
mp.diff.
(3) Standalone zero-axiom Lean 4.36.0 scope: The standalone file GlueballPlaqCerts.lean
passes lean (-DwarningAsError=true) with zero imports, zero warnings, zero sorry, and


SCALAR 0++ GLUEBALL PLAQUETTE CORRELATOR BOUNDS
9
zero axioms across 4 theorems proved strictly by rfl. As stated in the Abstract and In-
troduction, Lean 4 formally checks the 26 exported discrete inequalities and exact rational
Bakry–Émery bounds (matching Tables 1–3), while the analytical proofs of Theorems 2.1–
4.1 are carried out on paper.
(4) Physical scope boundaries: Theorem 2.1 holds at every β > 0 in all D ≥3 and gives
upper bounds on M0++(Ns) from χ0++/G0 (not a lower bound on the continuum mass gap).
Theorem 3.1 is exact in 2D where there are no propagating transverse gluons (M2D
0++ = +∞
as L →∞). Theorem 4.1 requires κQCD > 0 (γ < 1/48 for Nf = 0, or N( 1
2 −24γ) > Nf m+1
2m2
for Nf ≥1), which lies in the strong-coupling regime rather than the 4D continuum scaling
window; however, the gradient ceilings (14) hold pointwise for every U ∈SU(N)|E| at every
β ≥0.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Itzhak Bars and Frederic Green, Complete integration of U(N) lattice gauge theory in a large-N limit, Physical
Review D 20 (1979), no. 12, 3311–3330.
4. Alexander A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), 413–418.
5. István Montvay and Gernot Münster, Quantum fields on a lattice, Cambridge University Press, 1994.
6. Colin J. Morningstar and Mike J. Peardon, The glueball spectrum from an anisotropic lattice study, Physical
Review D 60 (1999), no. 3, 034509.
7. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
8. B. Ye. Rusakov, Loop averages and partition functions in U(N) gauge theory on two-dimensional manifolds,
Modern Physics Letters A 5 (1990), no. 9, 693–703.
9. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, 1982.
10. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: eriksson.lluis@gmail.com
URL: https://airr.science/papers/ARR-2026-7QJ1HPN56J8JN92P/
