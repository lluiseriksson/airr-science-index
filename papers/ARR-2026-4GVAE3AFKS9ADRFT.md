# The Re-entrant Geodesic Wasserstein Phase Transition in the Gross-Witten-Wadia Model, Exact Antipodal Instanton Ceiling 2 beta / pi^2, and the One-Cut Topological Dichotomy for Free Circular Transportation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/](https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/ARR-2026-4GVAE3AFKS9ADRFT-v1.pdf](https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/ARR-2026-4GVAE3AFKS9ADRFT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4GVAE3AFKS9ADRFT` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Gross-Witten-Wadia phase transition, re-entrant geodesic Wasserstein-2 transportation, one-cut vs multi-cut topological dichotomy, antipodal instanton ceiling 2 beta / pi^2, circular displacement convexity, Bregman corner theorem, Peyre H^{-1} Wasserstein bound, Cayley conformal logarithmic energy isometry, local convex-arc free HWI and LSI, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264gvae3afks9adrft.v1](https://n2t.net/ark:/77985/a1arr20264gvae3afks9adrft.v1)

## How to Cite

> Lluis Eriksson (2026). The Re-entrant Geodesic Wasserstein Phase Transition in the Gross-Witten-Wadia Model, Exact Antipodal Instanton Ceiling 2 beta / pi^2, and the One-Cut Topological Dichotomy for Free Circular Transportation. AIRR.SCIENCE, ARR-2026-4GVAE3AFKS9ADRFT (v1). https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/

```bibtex
@article{arr_2026_4gvae3afks9adrft,
  author  = {Lluis Eriksson},
  title   = {{The Re-entrant Geodesic Wasserstein Phase Transition in the Gross-Witten-Wadia Model, Exact Antipodal Instanton Ceiling 2 beta / pi^2, and the One-Cut Topological Dichotomy for Free Circular Transportation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4GVAE3AFKS9ADRFT (v1)},
  url     = {https://airr.science/papers/ARR-2026-4GVAE3AFKS9ADRFT/},
}
```

## Abstract

We determine the complete global and local phase diagram of geodesic circular Wasserstein-2 (W_2) free transportation inequalities on the unit circle T across gapped potentials and across the third-order Gross-Witten-Wadia (GWW) single-plaquette lattice Yang-Mills transition Q_beta(theta) = -beta cos(theta) at beta_c = 1. In sharp contrast to both free logarithmic Sobolev inequalities (which vanish identically for every gapped potential via antipodal gap-saddle droplet nucleation) and Popescu's equal-mean lifted metric cal_W_2 (which vanishes identically for every gapped potential via rotation gap-wrapping), we prove that the standard geodesic distance W_2 on T obeys a sharp topological dichotomy and a re-entrant phase transition. First, for every gapped potential Q in C^2(T) whose equilibrium measure mu_Q is supported on a single proper closed arc [a, b] strictly inside T with integrable inverse density p_Q^{-1} in L^q([a, b]) for some q > 1 (automatically holding for every generic soft square-root edge with q = 3/2) and positive quadratic gap barrier V_eff(theta) - c_Q >= kappa dist(theta, [a, b])^2 on T \ [a, b], the global geodesic Talagrand inequality rho_g(Q) W_2^2(mu, mu_Q) <= E_Q(mu) - E_Q(mu_Q) holds for all mu in P(T) with an explicit strictly positive constant rho_g(Q) > 0; conversely, if supp(mu_Q) has two or more connected components separated by a positive gap (e.g. Q(theta) = -beta cos(2 theta) for beta > 1/2), inter-cut mass transfer forces rho_*^{T,W_2}(Q) = 0 identically. Second, for Q_beta(theta) = -beta cos(theta) (beta >= 0), rho_*^{T,W_2}(Q_beta) > 0 if and only if beta != 1: positive on [0, 1), uniquely vanishing at criticality beta_c = 1 (where W_2^6(mu, mu_1) <= 64 pi^4 (E_{Q_1}(mu) - E_{Q_1}(mu_1))), and re-entrantly positive on the entire supercritical gapped phase (1, infinity). Third, using strict uniform convexity -d^2/ds^2 log(2 sin(s/2)) = 1/(4 sin^2(s/2)) >= 1/4 and a three-line Bregman corner theorem, we prove an explicit circular displacement-convexity bound c_Breg(beta) > 0 for every beta > beta_0 = 1 + 4 u_0^2 approx 6.43413 (tan u_0 = 2 u_0) that matches the antipodal droplet ceiling kappa(beta) = Delta_*(beta)/(pi - alpha_beta)^2 to leading order, yielding the exact limit lim_{beta -> inf} rho_*^{T,W_2}(Q_beta)/beta = 2/pi^2 approx 0.202642367 < 1/2, permanently suppressed by the universal factor 4/pi^2 below the Euclidean Biane-Voiculescu semicircle constant beta/2. Fourth, under Phi(theta) = 2 sqrt(beta) sin(theta/2), Phi_# mu_beta = mu_sc and V_eff - c_beta = V_sc o Phi - c_sc identically; under Psi(theta) = tan(theta/2), E(mu - mu_beta) = E_R(Psi_# mu - Psi_# mu_beta) identically; and for measures supported in any convex arc [-theta_*, theta_*] in (-pi/2, pi/2) (beta > csc^2(theta_*/2)), local geodesic T_{W_2}((beta cos theta_*)/2), local HWI(beta cos theta_*), and local unsubtracted free LSI((beta cos theta_*)/2) all hold and recover the Euclidean beta/2 scaling as theta_* -> 0. All analytic proofs are completely self-contained; the underlying 26 algebraic and inequality identities and 50-digit numerical tables are independently machine-checked in standalone Lean 4.36.0 (0 sorryAx, 0 Classical.choice) and an AST-audited zero-float interval certifier (PASS_ZERO_FLOAT, 6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-4GVAE3AFKS9ADRFT v1 [Mathematical physics] 13 Dec 2026

The Re-entrant Geodesic Wasserstein Phase Transition
in the Gross–Witten–Wadia Model, Exact Antipodal
Instanton Ceiling 2β/π 2, and the One-Cut Topological
Dichotomy for Free Circular Transportation
Lluis Eriksson
Independent Researcher, Östersund, Sweden

December 9, 2026
Abstract
We determine the complete global and local phase diagram of geodesic circular Wasserstein2 (W2 ) free transportation inequalities on the unit circle T across gapped potentials and across
the third-order Gross–Witten–Wadia (GWW) single-plaquette lattice Yang–Mills transition
Qβ (θ) = −β cos θ at βc = 1. In sharp contrast to both free logarithmic Sobolev inequalities
(which vanish identically for every gapped potential via antipodal gap-saddle droplet nucleation)
and Popescu’s equal-mean lifted metric W2 (which vanishes identically for every gapped
potential via rotation gap-wrapping), we prove that the standard geodesic distance W2 on T
obeys a sharp topological dichotomy and a re-entrant phase transition:
1. Universal one-cut vs. multi-cut topological dichotomy: For every gapped potential Q ∈
C 2 (T) whose equilibrium measure µQ is supported on a single proper closed arc [a, b] ⊊ T
q
with integrable inverse density p−1
Q ∈ L ([a, b]) for some q > 1 (automatically holding
for every generic soft square-root edge with q = 32 ) and positive quadratic gap barrier
Veff (θ) − cQ ≥ κ dist(θ, [a, b])2 on T \ [a, b], the global geodesic Talagrand inequality
ρg (Q) W22 (µ, µQ ) ≤ EQ (µ) − EQ (µQ ) holds for all µ ∈ P(T) with an explicit strictly
positive constant ρg (Q) > 0. Conversely, if supp(µQ ) has two or more connected
components separated by a positive gap (e.g. Q(θ) = −β cos(2θ) for β > 12 ), inter-cut
2
mass transfer forces ρT,W
(Q) = 0 identically.
∗
2. Re-entrant GWW geodesic phase transition across βc = 1: For Qβ (θ) = −β cos θ (β ≥ 0),
2
ρT,W
(Qβ ) > 0
∗

⇐⇒

β ̸= 1.

2

T,W2
2
Specifically, ρT,W
(Qβ ) ≥ (1−β)
(Q1 ) = 0 uniquely at criticality
∗
2(1+β) > 0 on [0, 1), ρ∗
2
βc = 1 (where W26 (µ, µ1 ) ≤ 64π 4 (EQ1 (µ) − EQ1 (µ1 ))), and ρT,W
(Qβ ) > 0 re-emerges
∗
on the entire supercritical gapped phase β ∈ (1, ∞)—establishing macroscopic separation between geodesic W2 transportation and both free LSI and Popescu’s lifted W2
transportation throughout (1, ∞).

3. Exact high-β limit and universal 4/π 2 topological suppression: Using strict uniform
d2
s
1
1
convexity − ds
2 log(2 sin 2 ) = 4 sin2 (s/2) ≥ 4 of the circular logarithmic kernel and a
three-line Bregman corner theorem, we prove an explicit circular displacement-convexity
bound cBreg (β) > 0 for every β > β0 = 1 + 4u20 ≈ 6.43413 (tan u0 = 2u0 ) that matches
∆∗ (β)
the antipodal droplet ceiling κ(β) = (π−α
2 to leading order, yielding the exact limit
β)
2
ρT,W
(Qβ )
2
1
∗
= 2 ≈ 0.202642367 < .
β→∞
β
π
2

lim

Even as µβ concentrates arbitrarily sharply at θ = 0, global circular topology permanently
suppresses the transportation constant by the exact factor 4/π 2 ≈ 0.40528 below the
Euclidean Biane–Voiculescu semicircle constant β/2.

1


4. Exact
semicircle/Cayley isomorphisms and local convex-arc recovery: Under Φ(θ) =
√
2 β sin(θ/2), Φ# µβ = µsc on [−2, 2] and Veff − cβ = Vsc ◦ Φ − csc identically; under
the Cayley map Ψ(θ) = tan(θ/2), E(µ − µβ ) = ER (Ψ# µ − Ψ# µβ ) identically; and for
measures supported in any convex arc [−θ∗ , θ∗ ] ⊂ (− π2 , π2 ) (β > csc2 (θ∗ /2)), local geodesic
θ∗
g β cos θ∗ ) all hold and
TW2 ( β cos
), local HWI(β cos θ∗ ), and local unsubtracted free LSI(
2
2
recover the Euclidean β/2 scaling as θ∗ ↓ 0.
All analytic proofs are completely self-contained; the underlying 26 algebraic and inequality
identities and 50-digit numerical tables are independently machine-checked in standalone
Lean 4.36.0 and an AST-audited zero-float interval certifier.

1

Introduction and Main Results

dθ
Let T = {eiθ : θ ∈ [−π, π)} carry normalized Haar measure dα(θ) = 2π
and geodesic arc-length
distance dT (θ, ϕ) := mink∈Z |θ − ϕ + 2πk| ∈ [0, π]. For µ, ν ∈ P(T) (Borel probability measures on
T), the standard geodesic circular Wasserstein-2 distance is

W2 (µ, ν) :=

inf

1/2

ZZ

π∈Π(µ,ν)

T2

dT (θ, ϕ)2 dπ(θ, ϕ)

(1)

,

where Π(µ, ν) denotes the set of couplings of µ and ν [12]. For a C 2 potential Q : T → R, the
circular logarithmic energy is
EQ (µ) := E(µ) +

Z

Q dµ,

E(µ) := −

ZZ
T2

T

log |eiθ − eiϕ | dµ(θ) dµ(ϕ) =

∞
X
|µ̂(k)|2
k=1

k

,

(2)

where µ̂(k) := T e−ikθ dµ(θ) [11, 4]. Its unique minimizer µQ ∈ P(T)
is characterized by the
R
variational conditions on Veff (θ) := Q(θ) + (KµQ )(θ) ((Kµ)(θ) := −2 T log |eiθ − eiϕ | dµ(ϕ)): there
exists cQ ∈ R such that Veff ≥ cQ on T and Veff = cQ on supp(µQ ), whence for every µ ∈ P(T)
with EQ (µ) < ∞,
R

EQ (µ) − EQ (µQ ) =

Z

Veff (θ) − cQ dµ(θ) + E(µ − µQ ).


T\supp(µQ )

(3)

We say that Q satisfies the geodesic free circular transportation inequality TW2 (ρ) (ρ ≥ 0) if
ρ W22 (µ, µQ ) ≤ EQ (µ) − EQ (µQ )

∀ µ ∈ P(T),

(4)

2
and let ρT,W
(Q) ≥ 0 denote the supremum of all such ρ.
∗
In the free probability literature on T [5, 6, 10], transportation
inequalities
were formulated
R
R
via the equal-mean lifted distance W2 (µ, ν) := sup{W2,R (µ̄u , ν̄v ) : x dµ̄u = x dν̄v } over lifts to
[u, u + 2π) and [v, v + 2π) [10, Section 7], which satisfies W2 (µ, ν) ≤ W2 (µ, ν). Under uniform
curvature Q′′ ≥ ρ − 21 , Hiai–Petz–Ueda [5, 6] and Popescu [10] obtained TW2 (ρ/2) and free
LSI(ρ/2)—a condition that fails at β = 12 for the canonical Gross–Witten–Wadia (GWW) singleplaquette potential [3, 14]
Qβ (θ) := −β cos θ
(β ≥ 0),
(5)

whose equilibrium density dµβ (θ) = pβ (θ) dα(θ) undergoes a third-order phase transition at βc = 1:

1 + β cos θ
pβ (θ) =
q 1
θ


2β cos 2

β − sin

(0 ≤ β ≤ 1, supp(µβ ) = T),

2 θ
2

+

(β > 1, supp(µβ ) = [−αβ , αβ ]),

(6)

with sin(αβ /2) = β −1/2 (αβ ∈ (0, π) for β > 1). For any gapped potential (supp(µQ ) ⊊ T),
rotating µQ by ε ↓ 0 forces an equal-mean cut jump across the gap with W22 (Rε µQ , µQ ) = Θ(ε)
2
against ∆EQ = O(ε2 ), collapsing Popescu’s lifted constant ρT,W
(Q) = 0 identically; similarly,
∗
2


nucleating an ε-mass droplet at the interior gap maximum of Veff collapses both unsubtracted and
LSI
subtracted free circular LSIs (ρLSI
∗ (Q) = ρ̃∗ (Q) = 0).
By contrast, geodesic rotation costs W22 (Rε µQ , µQ ) = ε2 , raising the question of whether
geodesic W2 transportation survives into the gapped phase β > 1 and how its optimal constant
behaves as β → ∞ relative to the Euclidean Biane–Voiculescu semicircle constant β/2 [2, 7]. We
establish the global and local geodesic phase diagram in four theorems.
Theorem 1.1 (Universal One-Cut vs. Multi-Cut Topological Dichotomy on T). Let Q ∈ C 2 (T)
be a potential whose equilibrium measure µQ is gapped (supp(µQ ) ⊊ T).
(a) One-cut geodesic restoration: Suppose supp(µQ ) = [a, b] ⊊ T is a single proper closed arc of
complement length g := 2π − (b − a) > 0, with density dµQ = pQ dα satisfying
Jq (Q) :=

Z b
a

!1/q

pQ (θ)

−q

dα(θ)

< ∞

for some q > 1, and quadratic gap coercivity
κ(Q) :=

Veff (θ) − cQ

inf

θ∈T\[a,b] dist(θ, [a, b])2

> 0.

Then Q satisfies the global geodesic circular transportation inequality TW2 (ρg (Q)) for all
µ ∈ P(T) with explicit strictly positive constant




1
2
2
(Q) ≥ ρg (Q) := 
ρT,W
+ 32π 2 Jq (Q)  2
+
∗
κ(Q)
g κ(Q)

Cp
1
√ +√
πg
2π
p

!2 −1


> 0,
(7)

p (p−2)/p
2 ζ( p−2
)
< ∞ (in particular, for every generic soft
3
(θ − a)(b − θ), q = 2 , p = 6, and C6 = (2 ζ(3/2))2/3 ≈ 3.0110).

2q
where p := q−1
> 2 and Cp :=
p

square-root edge pQ (θ) ≍

(b) Multi-cut collapse: Conversely, if supp(µQ ) is disconnected (admitting a decomposition
supp(µQ ) = K1 ⊔ K2 into non-empty compact subsets with g0 := distT (K1 , K2 ) > 0),
then transferring mass ε → 0 between K1 and K2 yields EQ (µε ) − EQ (µQ ) = O(ε2 ) while
2
W22 (µε , µQ ) ≥ g02 ε, proving ρT,W
(Q) = 0 identically. In particular, for the two-harmonic
∗
T,W2
potential Q(θ) = −β cos(2θ), ρ∗
(Q) = 0 for every β > 12 .
Theorem 1.2 (Re-entrant Geodesic W2 Phase Transition of Gross–Witten–Wadia). For the
Gross–Witten–Wadia potential Qβ (θ) = −β cos θ (β ≥ 0) on T,
2
ρT,W
(Qβ ) > 0
∗

⇐⇒

β ̸= 1.

(8)

More precisely:
2

(1−β)
2
2
(a) Subcritical phase β ∈ [0, 1): ρT,W
(Qβ ) ≥ 2(1+β)
> 0 (with ρT,W
(Q0 ) = 12 ).
∗
∗
2
(b) Critical point βc = 1: ρT,W
(Q1 ) = 0 uniquely, while W26 (µ, µ1 ) ≤ 64π 4 (EQ1 (µ) − EQ1 (µ1 ))
∗
for all µ ∈ P(T).

V

(θ)−c

eff
β
(c) Supercritical re-entrant phase β ∈ (1, ∞): The gap quotient θ 7→ (θ−α
is strictly
2
β)
decreasing on (αβ , π], attaining its exact minimum at the antipodal point θ = π:
p
√ 
∆∗ (β)
β(β − 1) − arccosh β

κ(β) =
=
> 0,
(9)
(π − αβ )2
2 arccos2 β −1/2
p
√
where ∆∗ (β) := 2 β(β − 1) − 2 arccosh( β) and g(β) = 4 arccos(β −1/2 ). Moreover, pβ−1 ∈
L3/2 ([−αβ , αβ ]) for every β > 1, so Theorem 1.1(a) yields an explicit strictly positive global
2
constant ρT,W
(Qβ ) ≥ ρSob (β) > 0 for all β > 1.
∗

3


Theorem 1.3 (Circular Displacement Convexity and Exact High-β Limit 2β/π 2 ). For the
Gross–Witten–Wadia potential Qβ (θ) = −β cos θ (β > 1):
(a) Universal antipodal instanton ceiling: For every β > 1, nucleating a smooth ε-mass droplet
at the antipodal gap saddle θ∗ = π gives
p
√ 
β(β − 1) − arccosh β
T,W2

ρ∗
(Qβ ) ≤ κ(β) =
,
(10)
2 arccos2 β −1/2
√
which vanishes as 13 β − 1 (β ↓ 1+ ) and grows as π22 β (β → ∞).
(b) Circular Bregman-variance inequality and exact threshold β0 : For every β > 0 and every
smooth µ ∈ P(T) with monotone optimal transport map T : [−αβ , αβ ] → [−π, π] pushing µβ
to µ (αβ := π for β ≤ 1),
EQβ (µ) − EQβ (µβ ) ≥

1
Varµβ (T − id) +
4

Z αβ
−αβ

BQβ T (θ); θ dµβ (θ),


(11)

where BQβ (y; θ) := Qβ (y) − Qβ (θ) − Q′β (θ)(y − θ). On [−αβ , αβ ] × [−π, π], the Bregman
quotient BQβ (y; θ)/(y − θ)2 achieves its exact global minimum at the corner (αβ , π), equal to
cBreg (β) :=


√
(β − 1) − 2 β − 1 arccos β −1/2

2 arccos2 β −1/2


.

(12)

We have cBreg (β) > 0 if and only if β > β0 := 1 + 4u20 ≈ 6.4341315, where u0 ≈ 1.1655612 ∈
2
(0, π2 ) is the unique root of tan u0 = 2u0 , yielding ρT,W
(Qβ ) ≥ cBreg (β) for every β > β0 .
∗
(c) Exact high-β topological suppression: Combining (10) and (12) establishes
2
(Qβ )
ρT,W
2
1
∗
= 2 ≈ 0.202642367 < ,
β→∞
β
π
2

lim

(13)

permanently suppressed by the universal factor π42 ≈ 0.405285 below the Euclidean Biane–
Voiculescu semicircle constant 12 .
Theorem 1.4 (Exact Semicircle/Cayley Isomorphisms and Local Convex-Arc Recovery). Let
β > 1.
√
(a) Exact semicircle pushforward and Cayley energy isometry: Under Φ(θ) :=p2 β sin(θ/2)
1
on [−π, π], Φ# µβ = µsc is identically Wigner’s standard semicircle law 2π
(4 − x2 )+ dx
on [−2, 2], and Veff (θ) − cβ = Vsc (Φ(θ)) − csc identically on [−π, π]. Under the Cayley
stereographic map Ψ(θ) := tan(θ/2) on (−π, π), the circular and real-line logarithmic
energies satisfy the exact isometry
E(µ − µβ ) = ER (Ψ# µ − Ψ# µβ )

∀ µ ∈ P(T) with µ({π}) = 0.

(14)

g on convex arcs: Fix any θ∗ ∈ (0, π )
(b) Local recovery of TW2 , HWI, and unsubtracted LSI
2
2
and any β > csc (θ∗ /2) (so supp(µβ ) = [−αβ , αβ ] ⊂ (−θ∗ , θ∗ )). Then for every probability
measure µ ∈ P([−θ∗ , θ∗ ]) supported inside the convex arc [−θ∗ , θ∗ ],

β cos θ∗ 2
W2 (µ, µβ ),
2
q
β cos θ∗ 2
EQβ (µ) − EQβ (µβ ) ≤ W2 (µ, µβ ) I˜Qβ (µ) −
W2 (µ, µβ ),
2
1
EQβ (µ) − EQβ (µβ ) ≤
I˜Q (µ),
2β cos θ∗ β
EQβ (µ) − EQβ (µβ ) ≥

4

(15)
(16)
(17)


where I˜Qβ (µ) := T (Hµ − Q′β )2 dµ is the unsubtracted circular free Fisher information [13, 6].
In particular, local geodesic transportation and local unsubtracted free LSI hold with constants
β cos θ∗
(recovering the exact Euclidean Biane–Voiculescu constant β2 as θ∗ ↓ 0, and strictly
2
exceeding the global antipodal ceiling κ(β) once β cos θ∗ /2 > κ(β)).
R

Remark 1.5 (Global-vs.-Local Topological Contrast on T). Theorems 1.1–1.4 reveal a sharp
separation on the unit circle absent on R [1, 7]. For any gapped potential Q ∈ C 2 (T) with gap
length Rg > 0, rotating µQ by ε ∈ (0, g/4) preserves E and gives EQ (Rε µQ ) − EQ (µQ ) ≤ 12 ∥Q′′ ∥∞ ε2
(since Q′ dµQ = 0), whereas matching the mean of the canonical lift of Rε µQ forces the cut
ε
point of µQ to enter supp(µQ ) and wrap mass pε = 2π
across the gap by distance ≥ g − ε, giving
2

T,W2
W22 (Rε µQ , µQ ) ≥ (g−ε)
(Q) = 0. Similarly, nucleating an ε-mass semicircle
2π√ ε and thus ρ∗
′ (θ ) = 0 and ∆ =
droplet of half-width ε at an interior gap maximum θ∗ of Veff (where Veff
∗
∗
2
2
Veff (θ∗ ) − cQ > 0) costs ∆EQ = ∆∗ ε + O(ε log(1/ε)) while I˜Q = O(ε ), driving global free circular
LSIs to zero. By contrast, in the gapped GWW phase β > 1: (i) global geodesic TW2 is re-entrantly
positive on all of (1, ∞), yet permanently capped at π22 β by antipodal instantons at θ = π; and (ii)
restricting supp(µ) to a convex arc [−θ∗ , θ∗ ] ⊂ (− π2 , π2 ) excludes the antipodal saddle and restores
g simultaneously (extending the local real-line
the Euclidean β2 scaling for TW2 , HWI, and LSI
framework of [9] to T).

2

Proof of Theorem 1.1: Universal One-Cut vs. Multi-Cut Dichotomy

We begin with a completely self-contained proof of the one-dimensional Peyre inequality [8] without
any uniform positivity assumption on the reference density ρQ or regularity assumption on µ̂.
Lemma 2.1 (Unconditional 1D Peyre Ḣ −1 (µQ ) Bound). Let [a, b] ⊂ R be a compact interval, let
µQ ∈ P([a, b]) have a density ρQ > 0 a.e. on (a, b) with cumulative distribution function FQ (x) :=
µQ ([a, x]), and let µ̂ ∈ P([a, b]) be any Borel probability measure with CDF Fb (x) := µ̂([a, x]).
Writing ∆(x) := Fb (x) − FQ (x), we have
2
W2,R
(µ̂, µQ )

≤ 4

∆(x)2
dx.
a ρQ (x)

Z b

(18)

Proof. If the right-hand side is +∞ there is nothing to prove; assume ab ∆(x)2 /ρQ (x) dx < ∞.
Step 1 (Smooth strictly positive densities). First assume ρ0 , ρ1 ∈ C ∞ ([a, b]) are strictly
positive probability densities on [a, b] with CDF difference ∆0 (x) := F1 (x) − F0 (x) (so ∆0 (a) =
∆0 (b) = 0). For t ∈ [0, 1], set ρt (x) := (1 − t)ρ0 (x) + tρ1 (x) > 0 and define the smooth velocity
field vt (x) := −∆0 (x)/ρt (x), which satisfies vt (a) = vt (b) = 0 and the continuity equation
∂t ρt + ∂x (ρt vt ) = (ρ1 − ρ0 ) − ∆′0 (x) = 0. The flow ϕ̇t (x) = vt (ϕt (x)), ϕ0 (x) = x, maps [a, b] onto
[a, b] and satisfies (ϕt )# (ρ0 dx) = ρt dx for all t ∈ [0, 1]. Using ϕ1 as a transport map from ρ0 to
ρ1 , Minkowski’s integral inequality, the pushforward identity, and ρt ≥ (1 − t)ρ0 give
R

W2,R (ρ1 , ρ0 ) ≤
≤

Z b Z 1

vt (ϕt (x)) dt ρ0 (x) dx

a

0

Z 1

Z b

0

a

Z 1

dt
√
1−t

≤
0

!1/2

2

!1/2

vt (ϕt (x)) ρ0 (x) dx

dt =

2

 Z b
∆0 (y)2
a

ρ0 (y)

Z 1
0

!1/2

dy

∆0 (y)2
dy
a ρt (y)

Z b

=2

∆0 (y)2
dy
a ρ0 (y)

Z b

!1/2

dt

!1/2

.

Step 2 (General µ̂ and vanishing ρQ via Titu’s lemma). For any fixed δ ∈ (0, 1), regularize the
(δ)
(δ)
δ
δ
reference measure to µQ := (1−δ)µQ +δ λ[a,b] with density ρQ (x) := (1−δ)ρQ (x)+ b−a
≥ b−a
>0
5


(δ)

(δ,n)

and CDF FQ (x) = (1 − δ)FQ (x) + δ x−a
b−a . Choose smooth strictly positive densities ρ0
(δ,n)

in L1 ([a, b]) with ρ0
(δ,n)

(δ)

→ ρQ

δ
≥ 2(b−a)
on [a, b]; passing to a subsequence (still indexed by n), we have

(δ)

(δ,n)

(δ)

ρ0
→ ρQ a.e. on [a, b] as well as F0
→ FQ uniformly on [a, b]. To approximate µ̂ smoothly
b−a
b−a
inside [a, b], push µ̂ forward by the contraction Tn (x) := (1 − n1 )x + a+b
2n into [a + 2n , b − 2n ],
1
b−a
convolve with a C ∞ probability mollifier supported in [− b−a
4n , 4n ], and mix with n λ[a,b] to obtain
smooth strictly positive densities µ̂n on [a, b] satisfying W2,R (µ̂n , µ̂) → 0 and Fbn → Fb at all
continuity points of Fb (hence a.e. on (a, b)). Thus the integrand converges pointwise a.e. on [a, b]
; Step 1 and the bounded convergence theorem yield
and is uniformly bounded by 2(b−a)
δ
(δ)
(δ,n)
2
2
W2,R
(µ̂, µQ ) = lim W2,R
(µ̂n , ρ0 )
n→∞

≤ 4

(δ)

(δ)

2

Z b

Fb (x) − FQ (x)

a

δ
(1 − δ)ρQ (x) + b−a

dx.
2

(A+B)
Writing Fb (x) − FQ (x) = (1 − δ)∆(x) + δ Fb (x) − x−a
b−a and applying Titu’s inequality C+D ≤


A2
B2
C + D (Lean Theorem 2) pointwise gives
(δ)
2
W2,R
(µ̂, µQ )

b
∆(x)2
x−a 2
≤ 4(1 − δ)
Fb (x) −
dx.
dx + 4δ(b − a)
b−a
a ρQ (x)
a

Z b

Z


(δ)

Since the second term is at most 4δ(b − a)2 → 0 and W2,R (µ̂, µQ ) → W2,R (µ̂, µQ ) as δ ↓ 0+ ,
letting δ ↓ 0+ proves (18).
Proof of Theorem 1.1(a). After a rotation of T, assume supp(µQ ) = [−α, α] ⊂ (−π, π), so g =
2(π − α) > 0 and the gap is G := [−π, −α) ∪ (α, π]. Let µ ∈ P(T) satisfy EQ (µ) < ∞ (in particular
µ has no atoms, since an atom yields E(µ) = +∞). Lift µ canonically to [−π, π] (still denoted µ),
and write (3) as
∆EQ (µ) := EQ (µ)−EQ (µQ ) = Egap +Elog ,

Egap :=

Z
G

Veff (θ)−cQ dµ(θ),


Elog := E(µ−µQ ).

Define the clamping map Tclamp (θ) := min(max(θ, −α), α) on [−π, π] and set µ̂ := (Tclamp )# µ ∈
P([−α, α]). We combine four elementary steps:
Step 1 (Clamping triangle inequality). Since W2 ≤ W2,R on [−π, π], the triangle inequality and
(x + y)2 ≤ 2x2 + 2y 2 (Lean Theorem 1) give
2
2
(µ, µ̂) + 2 W2,R
(µ̂, µQ ).
W22 (µ, µQ ) ≤ 2 W2,R

(19)

Using the deterministic transport map Tclamp itself and the gap coercivity Veff (θ) − cQ ≥
κ dist(θ, [−α, α])2 on G,
2
W2,R
(µ, µ̂)

≤

Z
G

dist(θ, [−α, α])2 dµ(θ) ≤

Egap
.
κ(Q)

(20)

Step 2 (Peyre bound on [−α, α] and Hölder). Let F (θ) := µ([−π, θ]), FQ (θ) := µQ ([−π, θ]), and
∆(θ) := F (θ) − FQ (θ) on [−π, π] (so ∆(−π) = ∆(π) = 0). By definition of Tclamp , the CDF Fb of
µ̂ agrees identically with F on (−α, α), so Fb − FQ = ∆ a.e. on (−α, α). Since ρQ (θ) = pQ (θ)/(2π)
2q
and dθ = 2π dα(θ), Lemma 2.1 and Hölder’s inequality with exponents (p/2, q) (p = q−1
, so
2
1
p + q = 1) give
2
W2,R
(µ̂, µQ ) ≤ 16π 2

∆(θ)2
dα(θ) ≤ 16π 2 Jq (Q) ∥∆∥2Lp (α) .
−α pQ (θ)

Z α

6

(21)


ˆ
Step 3 (Exact Ḣ 1/2 identity and Gap-Poincaré control of ∆(0)).
Because ∆ is continuous and
2π-periodic with ∆(−π) = ∆(π) = 0 and distributional derivative d∆ = d(µ − µQ ), integrating by
parts gives for every k ∈ Z \ {0}
ˆ
∆(k)
=

Z π
−π

∆(θ)e−ikθ

dθ
µ̂(k) − µ̂Q (k)
=
,
2π
2πik

and therefore (Lean Theorem 4)
∞
X

2
ˆ
k |∆(k)|
=

k=1

∞
Elog
|µ̂(k) − µ̂Q (k)|2
1 X
.
=
2
4π k=1
k
4π 2

(22)

P∞ ˆ
P∞
Elog
2
2
˜ := ∆ − ∆(0),
ˆ
˜ 22
ˆ
Write ∆
so ∥∆∥
k=1 |∆(k)| ≤ 2
k=1 k|∆(k)| = 2π 2 . On the gap
L (α) = 2
G = [−π, −α) ∪ (α, π], FQ ≡ 0 on [−π, −α) and FQ ≡ 1 on (α, π], so |∆(θ)| = µ([−π, θ]) on
[−π, −α) and |∆(θ)| = µ((θ, π]) on (α, π]. By Fubini’s theorem and Cauchy–Schwarz,
Z
G

|∆(θ)| dθ =

Z
G

Z

dist(θ, [−α, α]) dµ(θ) ≤

G

dist(θ, [−α, α])2 dµ(θ)

s

1/2

≤

˜ over G (length |G| = g) and applying Cauchy–Schwarz to
ˆ
Averaging ∆(0)
=∆−∆
√
˜
2πg ∥∆∥L2 (α) yields
1
ˆ
|∆(0)|
≤
g

s

Egap
+
κ(Q)

s

2π
g

s

Elog
1
=
2
2π
g

s

Egap
1 q
Elog .
+√
κ(Q)
πg

Egap
.
κ(Q)
˜

G |∆| dθ ≤

R

(23)

2q
> 2, its Hölder
Step 4 (Subcritical Hausdorff–Young H 1/2 (T) ,→ Lp (T)). Since p = q−1
p
p−2
′
′
conjugate p = p−1 ∈ (1, 2) satisfies 2 − p = p−1 > 0, whence

2 − p′
p−2
=
′
2p
2p

p′
p
=
> 1,
′
2−p
p−2

ˆ˜ ′ on
˜ Lp (α) ≤ ∥∆∥
(Lean Theorem 5 for p = 6). Applying the Hausdorff–Young inequality ∥∆∥
ℓp
2
T followed by Hölder’s inequality with conjugate exponents r := p2′ > 1 and r′ := 2−p
′ > 1 (so
p
p−2
1 p′
1
1
′
rp′ = 2 , 2 · r = p−2 , and r′ p′ = 2p ) yields

1/p′



˜ Lp (α) ≤ 
∥∆∥

X

ˆ

|∆(k)|
p′

1/p′



=

k̸=0

X

ˆ
|k|1/2 |∆(k)|

≤ 

2
ˆ
|k| |∆(k)|

= 



1/(r′ p′ )
X



k̸=0

′

′

|k|−(p /2)r 

k̸=0

1/2


X

|k|

−p′ /2

k̸=0

1/(rp′ ) 


X

p ′

2
ˆ
|k| |∆(k)|


k̸=0

p
2ζ
p−2


p−2
2p

s

=

q

Cp

Elog
,
2π 2

P
2 = 2 P∞ k |∆(k)|
2 = Elog by (22) and C = (2 ζ( p ))(p−2)/p < ∞
ˆ
ˆ
where k̸=0 |k| |∆(k)|
p
k=1
p−2
2π 2
2q
p
3
6
3 p−2
′
(specifically, at q = 2 , p = q−1 = 6, p = 5 , p−2 = 2 , 2p = 13 , and C6 = (2 ζ(3/2))2/3 ).
ˆ
˜ Lp (α) gives ∥∆∥Lp (α) ≤
Combining with (23) via the triangle inequality ∥∆∥Lp (α) ≤ |∆(0)|
+ ∥∆∥
√
p
p
p
Cp
A Egap + B Elog with A := √1
and B := √1πg + √2 π . By Cauchy–Schwarz (A Egap +
g

κ(Q)

B Elog )2 ≤ (A2 + B 2 )∆EQ (µ) (Lean Theorem 3), substituting into (19)–(21) yields
p

W22 (µ, µQ ) ≤


2
+ 32π 2 Jq (Q) A2 + B 2 ∆EQ (µ),
κ(Q)


proving (7).
7


Proof of Theorem 1.1(b). Suppose supp(µQ ) = K1 ⊔ K2 with K1 , K2 non-empty compact subsets
at geodesic distance g0 := distT (K1 , K2 ) > 0. Set mj := µQ (Kj ) > 0 (m1 + m2 = 1) and
define the probability measures µj := m−1
j µQ |Kj (j = 1, 2). For any ε ∈ (0, min(m1 , m2 )), set
µε := (m1 + ε)µ1 + (m2 − ε)µ2 = µQ + ε(µ1 − µ2 ) ∈ P(T). Because supp(µε ) = supp(µQ ), the
gap potential term in (3) vanishes identically, so
EQ (µε ) − EQ (µQ ) = ε2 E(µ1 − µ2 )
with 0 < E(µ1 − µ2 ) < ∞ (since E(µQ ) < ∞ implies E(µ1 ), E(µ2 ) < ∞). On the other hand,
in any coupling π ∈ Π(µε , µQ ), the mass π(K1 × K2 ) transported across the gap is at least
µε (K1 ) − µQ (K1 ) = ε, and every pair (θ, ϕ) ∈ K1 × K2 has dT (θ, ϕ) ≥ g0 , so W22 (µε , µQ ) ≥ g02 ε.
By Lean Theorem 24,
EQ (µε ) − EQ (µQ )
E(µ1 − µ2 )
≤
ε −→ 0
2
W2 (µε , µQ )
g02

(ε ↓ 0+ ),

2
proving ρT,W
(Q) = 0. For Q(θ) = −β cos(2θ) (β > 12 ), pulling back the GWW equilibrium
∗
measure µ2β under the double cover θ 7→ 2θ gives the exact two-cut equilibrium measure supported
on [−γβ , γβ ] ⊔ [π − γβ , π + γβ ] with sin γβ = (2β)−1/2 and inter-cut gap g2 (β) = π − 2γβ > 0 (Lean
2
Theorem 25, certified in Block 4), so ρT,W
(Q) = 0 for every β > 12 .
∗

3

Proof of Theorem 1.2: Re-entrant GWW Transition Across
βc = 1

Proof of Theorem 1.2. Parts (a)–(b): Subcritical positivity and critical vanishing. Let
β ∈ [0, 1] and let µ = p dα have a Rsmooth strictly positive density
on T. For any cut point u ∈ R,
Rπ
dt
the centered lift mean m(u) := uu+2π (x − u − π) dµ̄u (x) = −π
t p(u + π + t) 2π
is continuous
R 2π
R
π
du
dt
and 2π-periodic with period average 0 m(u) 2π = −π t 2π = 0, and likewise for mβ (u). Hence
u 7→ m(u) − mβ (u) is continuous with zero mean over [0, 2π], so by the intermediate value theorem
there exists u ∈ R where µ̄u and µ̄β,u on [u, u + 2π) have equal mean. On [u, u + 2π], define the
2π-periodic displacement ∆(x) := 2π(Fµ (x) − Fβ (x)) (∆(u) = ∆(u + 2π) = 0). Integration by
parts gives
Z u+2π
Z u+2π
dx
ˆ
∆(0) =
∆(x)
=−
x d(µ̄u − µ̄β,u )(x) = 0,
2π
u
u
ˆ
and ∆(k)
=

µ̂(k)−µ̂β (k)
(k ̸= 0), so by Parseval’s identity
ik

Z u+2π
u

∆(x)2

∞
X

|µ̂(k) − µ̂β (k)|2
dx
=2
≤ 2 E(µ − µβ ) = 2 EQβ (µ) − EQβ (µβ ) .
2
2π
k
k=1

(24)

1
Moreover, because dµ(x) = dµβ (x) + 2π
∆′ (x) dx and ∆(u) = ∆(u + 2π) = 0, periodic integration
by parts yields the exact identity

Z u+2π
u

∆(x)2 dµ(x) =

Z u+2π
u

∆(x)2 dµβ (x) +

1
2π

Z u+2π
u

∆(x)2 ∆′ (x) dx =

Z u+2π
u

∆(x)2 pβ (x)

R u+2π

dx
,
2π
(25)

since u
∆(x)2 ∆′ (x) dx = 31 [∆(x)3 ]uu+2π = 0.
Now consider the monotone quantile coupling a(s) := Fβ−1 (s) and b(s) := Fµ−1 (s) (s ∈ (0, 1)),
so Fµ (b(s)) = s = Fβ (a(s)). Evaluating ∆ at b(s) (whose pushforward law under ds is dµ) gives
∆(b(s)) = 2π Fµ (b(s)) − Fβ (b(s)) = 2π Fβ (a(s)) − Fβ (b(s)) =


8

Z a(s)
b(s)

pβ (t) dt.


• For β ∈ [0, 1): since 1 − β ≤ pβ (t) ≤ 1 + β everywhere on T, we have (1 − β)|a(s) − b(s)| ≤
|∆(b(s))| pointwise. Squaring, integrating over s ∈ (0, 1), and applying (25) and (24) yield
W22 (µ, µβ ) ≤

Z 1

u+2π
1
∆(x)2 dµ(x)
2
(1 − β) u
Z u+2π
1
dx
=
∆(x)2 pβ (x)
2
(1 − β) u
2π

2(1 + β)
EQβ (µ) − EQβ (µβ )
≤
2
(1 − β)

Z

|a(s) − b(s)|2 ds ≤

0

(Lean Theorem 26). For general µ ∈ P(T) with EQβ (µ) < ∞, the Fejér approximations
pn := µ ∗ Fn ∈ C ∞ (T) converge weakly to µ on the compact circle T, so W2 (pn , µ) → 0
(since
W2 metrizes
weak convergence on compact metric spaces [12, Theorem 7.12]) and
R
R
Qβ dpn → Qβ dµ (as Qβ ∈ C(T)), while |F̂n (k)|2 = max(0, 1 − |k|/(n + 1))2 ↑ 1 yields
P
2
2
E(pn ) = ∞
k=1 |F̂n (k)| |µ̂(k)| /k ↑ E(µ) by monotone convergence; taking n → ∞ extends
both the subcritical inequality and the β = 1 bound to all µ ∈ P(T). At β = 0, p0 ≡ 1
2
gives W22 (µ, α) ≤ 2E(µ) (so ρT,W
(Q0 ) ≥ 12 ). Conversely, for dµ = (1 + ε cos θ) dα (ε ∈
∗
2
1
(0,
)), E(µ)
= ε4 , while choosing ψ(ϕ) := ε cos ϕ in Kantorovich duality 12 W22 (µ, α) ≥
R 2
R c
ψ dµ + ψ dα with | cos(θ + t) − (cos θ − t sin θ)| ≤ 21 t2 gives ψ c (θ) = inf t ( 12 t2 − ε cos(θ +
2

2

2

ε (1−2ε)
ε sin θ
2
2
t)) ≥ inf t ( 1−ε
2 t + εt sin θ − ε cos θ) = −ε cos θ − 2(1−ε) , whence W2 (µ, α) ≥ 2(1−ε) and
2

ε /4
2
2
ρT,W
(Q0 ) ≤ limε↓0 ε2 (1−2ε)/(2(1−ε))
= 12 ; thus ρT,W
(Q0 ) = 21 .
∗
∗

• For βc = 1: with p1 (t) = 1 + cos t and y := |a(s) − b(s)|/2 ∈ (0, π], we have |∆(b(s))| =
R a(s)
a+b
3
b(s) (1 + cos t) dt = 2y + 2 sin y cos( 2 ) ≥ 2(y − sin y). Since f (y) := (y − sin y)/(4y ) has
f ′ (y) = −g(y)/(4y 4 ) where g(y) := 2y + y cos y − 3 sin y satisfies g(0) = g ′ (0) = g ′′ (0) = 0
and g ′′′ (y) = y sin y > 0 on (0, π), f (y) ≥ f (π) = 4π1 2 , hence |a(s) − b(s)|3 ≤ 4π 2 |∆(b(s))|.
By Hölder’s inequality, (25), and (24) (with p1 ≤ 2),
W26 (µ, µ1 ) ≤

Z 1

3

|a(s) − b(s)|2 ds

0

≤

Z 1

|a(s) − b(s)|6 ds

0

Z u+2π

dx
2π
u

≤ 64π 4 EQ1 (µ) − EQ1 (µ1 ) .

≤ 16π

4

∆(x)2 p1 (x)

2
Conversely, to prove ρT,W
(Q1 ) = 0, fix δ ∈ (0, π4 ) and define the bounded even density
∗
pδ := p1 + uδ ≥ 0 by setting uδ (θ) := −p1 (θ) on the notch Aδ := {|θ − π| < δ}, uδ (θ) :=
πmδ
on the flanking arcs Bδ := {δ ≤ |θ − π| ≤ 2δ}, and uδ (θ) := 0 elsewhere, where
δ
R
2
2
δ
δ3
δ3
mδ := Aδ p1 dα = δ−sin
. Using t3 ≤ 1 − cos t ≤ t2 for |t| ≤ π4 gives 9π
≤ mδ ≤ 6π
. In
π
3

δ
any coupling of p1 and pδ on T, all mass in Aδ/2 (mδ/2 ≥ 72π
) lies at geodesic distance
δ
δ 2
δ5
2
≥ 2 from supp(pδ ) ⊂ {|ϕ − π| ≥ δ}, so W2 (pδ , p1 ) ≥ mδ/2 ( 2 ) ≥ 288π
. For the energy
R
P
2 /k, set K := ⌊1/δ⌋: for 1 ≤ k ≤ K,
E(uδ ) = ∞
|û
(k)|
u
dα
=
0
and
|e−ikθ − e−ikπ | ≤
δ
k=1 δ
P
2
2
k|θ − π| ≤ 2kδ on Aδ ∪ Bδ give |ûδ (k)| ≤ (2kδ)(2mδ ) ≤ 3π
kδ 4 , whence K
k=1 |ûδ (k)| /k ≤
P
4
4
5
K
4 8
4 8 2
4 6
1
δ δ
δ
δ
2
δ
k=1 k ≤ 9π 2 δ K ≤ 9π 2 δ ; for k > K, k < δ and ∥uδ ∥L2 (α) ≤ π ( 4 + 36 ) < 3π give
9π 2
δ
δ6
4
1
2
2
6
k>K |ûδ (k)| /k ≤ 2 ∥uδ ∥L2 (α) < 6π . Thus EQ1 (pδ ) − EQ1 (p1 ) = E(uδ ) < ( 9π 2 + 6π )δ <
EQ1 (pδ )−EQ1 (p1 )
1 6
2
(Q1 ) = 0 (matching the
< 91 δ → 0 as δ ↓ 0+ , so ρT,W
∗
10 δ , yielding
W22 (pδ ,p1 )
−1
non-integrability of p1 , Lean Theorem 7).

P

Part (c): Strict monotonicity of the gap quotient and re-entrant positivity for β > 1.
Fix β > 1 and set h(θ) := Veff (θ) − cβ on [αβ , π] (symmetric on [−π, −αβ ]). For the GWW
9


equilibrium measure (6), the exact derivative on (αβ , π] is
 s

 s

αβ
θ − αβ
θ + αβ
θ
θ
θ
sin2
− sin2
= 2β cos
sin
sin
.
h′ (θ) = 2β cos
2
2
2
2
2
2
√
√
√
Integrating via u = β sin(θ/2) ∈ [1, β] gives h(θ) = 2(u u2 − 1 − arccosh u) and h(π) =
p
√
h′ (θ)
∆∗ (β) = 2 β(β − 1) − 2 arccosh( β) > 0. Now factor q1 (θ) := θ−α
on (αβ , π] as
β
 


v 
 v


u
u
θ+αβ
  u sin θ−αβ
u
2
sin
u
θ
t
2
2
q1 (θ) = β cos
·t
·
.

2

θ−αβ
2

θ − αβ

On (αβ , π], all three factors are positive and strictly decreasing:
(i) cos(θ/2) is strictly decreasing on [0, π];
(ii) sinx x is strictly decreasing on (0, π), applied to x =

θ−αβ
∈ (0, π2 );
2

′ (θ)
sin((θ+αβ )/2)
θ+α 
θ+α
1
, we have FF (θ)
= 12 cot 2 β − θ−α
< 0: indeed, if 2 β ≥ π2
θ−αβ
β
θ+αβ 
θ+αβ
θ+α
θ−α
2
π
then cot ≤ 0 < θ−α
,
while
if
(0,
)
then
tan
x
>
x
gives
tan
∈
> 2 β > 2 β.
2
2
2
β

(iii) setting F (θ) :=

Hence q1 is strictly decreasing on (αβ , π]. For every θ ∈ (αβ , π], integrating h′ (t) = (t − αβ )q1 (t)
gives
Z θ
Z θ
1
h(θ) =
(t − αβ ) q1 (t) dt > q1 (θ)
(t − αβ ) dt = (θ − αβ ) h′ (θ).
2
αβ
αβ
(θ−α )h′ (θ)−2h(θ)

h(θ)
h(θ)
β
d
By Lean Theorem 17, dθ
=
< 0 on (αβ , π], so (θ−α
2 attains its exact
(θ−αβ )2
(θ−αβ )3
β)
global minimum at θ = π, proving
(9).
p
√
Finally, substituting u = β sin(θ/2) = cos ϕ (ϕ ∈ [0, π]), we have pβ (θ) = 2 β − cos2 ϕ sin ϕ
and dα(θ) = √sin ϕ dϕ2 , so


π

β−cos ϕ

1
pβ (θ)−3/2 dα(θ) = √
2 2π
−αβ

Z αβ

Z π
0

sin−1/2 ϕ
1
√
dϕ
≤
(β − cos2 ϕ)5/4
2 2 π (β − 1)5/4

Z π
0

sin−1/2 ϕ dϕ < ∞

(26)
(Lean Theorem 6). Thus all hypotheses of Theorem 1.1(a) hold with q =
p = 6, and
T,W2
2/3
C6 = (2ζ(3/2)) , giving ρ∗
(Qβ ) ≥ ρSob (β) > 0 for every β > 1. Together with (a) and (b),
this proves (8).
3
2,

4

Proof of Theorem 1.3: Circular Displacement Convexity and
Exact Limit 2β/π 2
π−α

Proof of Theorem 1.3(a). Fix β > 1 and any small δ ∈ (0, 4 β ). For ε ∈ (0, 14 ) and w := ε,
let σε ∈ C ∞ (T) be a smooth nonnegative probability density supported in [π − ε, π + ε] with
∥σε ∥∞ ≤ 2π
ε (so E(σε ) = O(log(1/ε))). Define µε := (1 − ε)µβ + εσε ∈ P(T). By (3), since
Veff (θ) − cβ ≤ ∆∗ (β) everywhere on T and E(σε − µβ ) = O(log(1/ε)),
EQβ (µε ) − EQβ (µβ ) = ε

Z

Veff (θ) − cβ dσε (θ) + ε2 E(σε − µβ ) ≤ ∆∗ (β) ε + Cβ ε2 log(1/ε).


T

On the other hand, in any coupling π ∈ Π(µε , µβ ), the entire mass ε of εσε supported in
[π−ε, π+ε] lies at geodesic distance at least π−αβ −ε from supp(µβ ) = [−αβ , αβ ], so W22 (µε , µβ ) ≥
(π − αβ − ε)2 ε. Dividing (Lean Theorem 18) and letting ε ↓ 0+ yields
∆∗ (β) ε + Cβ ε2 log(1/ε)
∆∗ (β)
=
= κ(β),
2
+
(π − αβ − ε) ε
(π − αβ )2
ε↓0

2
ρT,W
(Qβ ) ≤ lim
∗

10


proving (10). As β = 1 + t ↓ 1+ , ∆∗ (1 + t) = 43 t3/2 + O(t5/2 ) and (π − α1+t )2 = 4t + O(t2 ),
√
giving κ(1 + t) = 13 t + O(t3/2 ) (Lean Theorem 16); as β → ∞, ∆∗ (β) = 2β − O(log β) and
π − αβ = π − √2 + O(β −3/2 ), giving κ(β)/β → π22 .
β

Proof of Theorem 1.3(b)–(c). Consider f (s) := − log(2 sin 2s ) on (0, 2π). Its derivatives are f ′ (s) =
− 12 cot 2s and f ′′ (s) = 4 sin21(s/2) ≥ 41 everywhere on (0, 2π) (Lean Theorem 8). By Taylor’s theorem,
for all s0 , s1 ∈ (0, 2π),
f (s1 ) − f (s0 ) − f ′ (s0 )(s1 − s0 ) ≥

1
(s1 − s0 )2 .
8

(27)

Let µ ∈ P(T) first have a smooth strictly positive density supported in [−π + δ, π − δ] (δ > 0),
and let T := Fµ−1 ◦ Fβ : [−αβ , αβ ] → [−π + δ, π − δ] be the smooth strictly increasing transport
map pushing µβ to µ, with displacement ξ(θ) := T (θ) − θ (Lipschitz on [−αβ , αβ ]). For every pair
θ ̸= ϕ in [−αβ , αβ ], setting s0 = |θ − ϕ| ∈ (0, 2αβ ] and s1 = |T (θ) − T (ϕ)| ∈ (0, 2π − 2δ] in (27)
and noting that sgn(T (θ) − T (ϕ)) = sgn(θ − ϕ) gives pointwise
θ−ϕ
1
T (θ) − T (ϕ)
θ−ϕ
+ log 2 sin
+ cot
− log 2 sin
2
2
2
2


ξ(θ) − ξ(ϕ) ≥

2
1
ξ(θ) − ξ(ϕ) .
8

Because ξ is Lipschitz, cot( θ−ϕ
2 )(ξ(θ) − ξ(ϕ)) is bounded and continuous across the diagonal
θ = ϕ. Integrating against dµβ (θ) dµβ (ϕ), using skew-symmetry
of cot together with the Euler–
RR
Lagrange identity Hµβ = Q′β on [−αβ , αβ ], and expanding 18 (ξ(θ) − ξ(ϕ))2 dµβ (θ) dµβ (ϕ) =

R 2
R
1
2 = 1 Var (ξ) (Lean Theorem 9) yields
µβ
8 2 ξ dµβ − 2( ξ dµβ )
4
E(µ) − E(µβ ) +

Z αβ
−αβ

Q′β (θ) ξ(θ) dµβ (θ) ≥

1
Varµβ (ξ).
4

R αβ

Adding −αβ (Qβ (T (θ)) − Qβ (θ)) dµβ (θ) to both sides gives (11) for every smooth strictly positive
µ supported in [−π + δ, π − δ].
To extend the resulting W22 inequality to any µ ∈ P(T) with EQβ (µ) < ∞ (hence atomless,
so µ({±π}) = 0), let Sδ (θ) := (1 − δ)θ contract [−π, π] into [−π(1 − δ), π(1 − δ)]. For every
t ∈ [0, π] and c := 1 − δ ∈ (0, 1), sin(ct) ≥ c sin t (since t 7→ sin(ct)/ sin t is increasing on (0, π)
with limit c at 0+ ), so − log |2 sin (1−δ)(θ−ϕ)
| ≤ − log |2 sin θ−ϕ
2
2 | − log(1 − δ) pointwise, yielding
E((Sδ )# µ) ≤ E(µ) − log(1 − δ). Convolving (Sδ )# µ on R with a C ∞ probability mollifier ηε
P
2
supported in [− 2δ , 2δ ] does not increase E (as |η̂ε (k)| ≤ 1 in E(ν) = ∞
k=1 |ν̂(k)| /k), and mixing
with ε times the uniform density on [−π(1 − δ/2), π(1 − δ/2)] yields smooth strictly positive
densities µδ,ε supported in [−π(1 − δ/2), π(1 − δ/2)] satisfying lim supδ,ε↓0 EQβ (µδ,ε ) ≤ EQβ (µ)
and W2 (µδ,ε , µβ ) → W2 (µ, µβ ).
Three-line Bregman corner theorem. For any θ ∈ [−αβ , αβ ] and y ∈ [−π, π] (y ̸= θ), integrating by
parts verifies the exact representation
g(θ, y) :=

Z 1
BQβ (y; θ)

cos θ − cos y − sin θ (y − θ)
=
=
(1 − s) cos (1 − s)θ + sy ds
2
2
β(y − θ)
(y − θ)
0

(continuously extending to g(θ, θ) = 12 cos θ). For every s ∈ [0, 1], the triangle inequality gives
(Lean Theorem 10)
(1 − s)θ + sy ≤ (1 − s)|θ| + s|y| ≤ (1 − s)αβ + sπ ≤ π.
Since cos(t) = cos(|t|) is strictly decreasing on [0, π] and 1 − s ≥ 0, we obtain pointwise cos((1 −
s)θ + sy) ≥ cos((1 − s)αβ + sπ) and hence
g(θ, y) ≥ g(αβ , π) =

1 + cos αβ − (π − αβ ) sin αβ
(π − αβ )2
11

∀ (θ, y) ∈ [−αβ , αβ ] × [−π, π].


√
Substituting 1 + cos αβ = 2(1 − β1 ), sin αβ = β2 β − 1, and π − αβ = 2 arccos(β −1/2 ) (Lean
Theorem
11) yields β g(αβ , π) = cBreg (β) in (12). Setting u := arccos(β −1/2 ) ∈ (0, π2 ), so
√
β − 1 = tan u, we have cBreg (β) > 0 ⇐⇒ tan u > 2u (Lean Theorem 12). Since u 7→ tan u − 2u
vanishes at 0, decreases on (0, π4 ] (sec2 u ≤ 2), and is strictly convex on [0, π2 ) with limit +∞
as u ↑ π2 , it has a unique positive root u0 ∈ ( π4 , π2 ), giving β0 = sec2 u0 = 1 + 4u20 ≈ 6.4341315
(Lean Theorem 13, Block 1). For every β > β0 and every smooth strictly positive µ supported
in [−π + δ, π − δ] (so T ([−αβ , αβ ]) ⊂ [−π + δ, π − δ] ⊂ [−π, π]), applying the corner bound
BQβ (T (θ); θ) ≥ cBreg (β)(T (θ) − θ)2 pointwise inside (11) yields
EQβ (µ) − EQβ (µβ ) ≥ cBreg (β)

Z αβ
−αβ

T (θ) − θ

2

dµβ (θ) ≥ cBreg (β) W22 (µ, µβ ).

Passing to any general µ ∈ P(T) with EQβ (µ) < ∞ via the smooth strictly positive approximations
µδ,ε constructed above (which satisfy µδ,ε ⇀ µ weakly on compact T, hence W2 (µδ,ε , µβ ) →
2
W2 (µ, µβ ), and lim supδ,ε↓0 EQβ (µδ,ε ) ≤ EQβ (µ)) establishes ρT,W
(Qβ ) ≥ cBreg (β) for every
∗
π
−1/2
−3/2
−1/2
β > β0 . Finally, as β → ∞, arccos(β
) = 2 −β
+ O(β
), so cBreg (β)/β → π22 while
κ(β)/β → π22 , proving (13) (and π22 < 21 , Lean Theorems 14–15).

5

Proof of Theorem 1.4: Semicircle/Cayley Isomorphisms and
Local Convex-Arc Recovery

√
√
Proof of Theorem 1.4(a). Let x = Φ(θ) = 2 β sin(θ/2) on [−π, π], so dx = β cos(θ/2) dθ and
Φ([−αβ , αβ ]) = [−2, 2]. By (6) and Lean Theorem 19,
 s

1
θ
dµβ (θ) =
2β cos
2π
2

1
θ
1 p
4 − x2 dx = dµsc (x),
− sin2
dθ =
β
2
2π
√
√
proving Φ# µβ = µsc . On [−π, π] \ [−αβ , αβ ], setting u = β sin(|θ|/2) = |x|/2 ∈ (1, β] gives
√
2
Veff (θ) − cβ = 2(u u2 − 1 − arccosh u) = x2 + (KR µsc )(x) − csc = Vsc (x) − csc identically.
For the Cayley map y = Ψ(θ) = tan(θ/2) on (−π, π), the exact trigonometric identity
|eiθ −eiϕ |
| sin((θ−ϕ)/2)|
|y − y ′ | = | tan 2θ − tan ϕ2 | = cos(θ/2)
cos(ϕ/2) = 2 cos(θ/2) cos(ϕ/2) (Lean Theorem 20) yields
 

θ
− log |e − e | = − log |y − y | − log 2 cos
2
iθ

iϕ


′


ϕ
− log 2 cos
.
2


Integrating against ν(θ)ν(ϕ) for ν := µ − µβ (which has ν(T) = 0 and µ({π}) = 0) cancels the
two separable terms identically (Lean Theorem 21), proving (14).
Proof of Theorem 1.4(b). Fix θ∗ ∈ (0, π2 ) and β > csc2 (θ∗ /2), so αβ = 2 arcsin(β −1/2 ) < θ∗ and
Q′′β (θ) = β cos θ ≥ β cos θ∗ > 0 everywhere on [−θ∗ , θ∗ ].
For (15), let µ ∈ P([−θ∗ , θ∗ ]) have a smooth strictly positive density on [−θ∗ , θ∗ ] (general
µ ∈ P([−θ∗ , θ∗ ]) with EQβ (µ) < ∞ follows by the exact contraction-and-mollification argument
of Section 4 inside [−θ∗ , θ∗ ]). Since T ([−αβ , αβ ]) ⊂ [−θ∗ , θ∗ ] and Q′′β ≥ β cos θ∗ on [−θ∗ , θ∗ ],
θ∗
BQβ (T (θ); θ) ≥ β cos
(T (θ) − θ)2 pointwise, so (11) immediately yields EQβ (µ) − EQβ (µβ ) ≥
2
β cos θ∗
W22 (µ, µβ ).
2
For (16)–(17), assume µ = p dα ∈ P([−θ∗ , θ∗ ]) has smooth density p with I˜Qβ (µ) < ∞
(approximating p by smooth strictly positive densities on [−θ∗ , θ∗ ]), and let S := FRβ−1 ◦ Fµ :
[−θ∗ , θ∗ ] → [−αβ , αβ ] be the monotone optimal transport map pushing µ to µβ (so (S(θ) −
2 (µ, µ ) = W 2 (µ, µ ), because [−θ , θ ] has diameter 2θ < π). Applying (27) in
θ)2 dµ(θ) = W2,R
∗ ∗
∗
β
β
2
the reverse direction with s0 = |θ − ϕ| ∈ (0, 2θ∗ ] ⊂ (0, π) and s1 = |S(θ) − S(ϕ)| ∈ (0, 2αβ ] and
integrating against dµ(θ) dµ(ϕ) gives
E(µβ ) − E(µ) +

Z θ∗
−θ∗

(Hµ)(θ) S(θ) − θ dµ(θ) ≥


12

1
Varµ (S − id) ≥ 0.
4


Simultaneously, uniform convexity Q′′β ≥ β cos θ∗ on [−θ∗ , θ∗ ] gives
Z θ∗ 
−θ∗

Qβ (S(θ)) − Qβ (θ) − Q′β (θ) S(θ) − θ


dµ(θ) ≥

β cos θ∗ 2
W2 (µ, µβ ).
2

Adding both inequalities, rearranging, and applying Cauchy–Schwarz yields (16):
EQβ (µ) − EQβ (µβ ) ≤

Z θ∗
−θ∗

(Hµ)(θ) − Q′β (θ) S(θ) − θ dµ(θ) −


β cos θ∗ 2
≤ W2 (µ, µβ ) I˜Qβ (µ) −
W2 (µ, µβ ).
2

β cos θ∗ 2
W2 (µ, µβ )
2

q

Completing the square (Lean Theorem 22) immediately gives (17): EQβ (µ) − EQβ (µβ ) ≤
1
g β cos θ∗ ).
˜
2β cos θ∗ IQβ (µ), i.e. local unsubtracted LSI(
2

6

Certified Phase-Diagram Tables, Formal Verification, and Open
Problems

While every analytic theorem in Sections 2–5 is proved completely self-contained above, we independently verify all algebraic identities and tabulate 50-digit outward-rounded interval enclosures
across three verification layers in the companion MIT repository:
1. Standalone Lean 4.36.0 (lean/Core.lean): 26 standalone Init-only theorems compiled under lean -DwarningAsError=true with zero Mathlib dependencies, 0 sorryAx, 0
Classical.choice, and 0 Lean.ofReduceBool (depending exclusively on [], [propext],
or [propext, Quot.sound]), certifying the clamping triangle inequality, Titu’s regularization lemma, Cauchy–Schwarz energy split, Bregman corner angle domination and numerator
factorization, β0 enclosure, strict suppression 2/π 2 < 1/2, semicircle/Cayley identities, local
HWI-to-LSI square completion, and multi-cut collapse scaling.
2. Zero-Float 50-Digit Interval Certifier (src/certify_ym254.py): Passes an internal AST zero-float gate (PASS_ZERO_FLOAT, zero float literals, zero numpy/scipy/math
imports) and certifies all five blocks in fractions.Fraction and 55-digit mpmath.iv (including rigorous integral-tail enclosures for ζ(3/2) and analytic singularity-splitting for
Ip (β) in (26)), producing artifacts/ym254_certified.json (SHA-256 512e19cfbd6d1b6f
4f11ee04eafb466ff1f35e3e226299d3433b9c2aca463be4).
3. Adversarial Test Suite (tests/test_ym254.py): 6/6 tests pass under pytest -W error.
Open Problems.

Three sharp problems remain open:

2
1. (OP1: Exact saturation of the antipodal ceiling.) Theorem 1.3 proves ρT,W
(Qβ ) ≤
∗
T,W2
T,W2
κ(β) for all β > 1 and ρ∗
(Qβ )/κ(β) → 1 as β → ∞. Does ρ∗
(Qβ ) = κ(β) hold
identically for all sufficiently large β, or even for every β > 1?
2
2. (OP2: Exact critical exponent of ρT,W
(Qβ ) as β ↓ 1+ and β ↑ 1− .) Theorem 1.3(a)
∗
T,W2
1√
3/2
caps ρ∗
(Qβ ) ≤ 3 β − 1 + O((β − 1) ) as β ↓ 1+ . From Theorem 1.2(c), as β ↓ 1+
we have g(β) = Θ((β − 1)1/2 ), κ(β) = Θ((β − 1)1/2 ), and Ip (β) = O((β − 1)−5/4 ) by (26),
so J3/2 (β) = Ip (β)2/3 = O((β − 1)−5/6 ) and A2 = (g 2 κ)−1 = Θ((β − 1)−3/2 ), whence
J3/2 (β)A2√= O((β − 1)−7/3 ) and ρSob (β) = Ω((β − 1)7/3 ). Does the exact critical scaling
match Θ( β − 1) from above and Θ((1 − β)γ ) from below, and is the critical exponent
symmetric across βc = 1?

13


Table 1: Certified 50-digit global re-entrant geodesic W2 transportation bounds in the supercritical
GWW phase β > 1: Sobolev–Peyre bound ρSob (β) (Theorem 1.2(c)), Bregman bound cBreg (β)
(positive above β0 ≈ 6.43413, Theorem 1.3(b)), best lower bound, and antipodal instanton ceiling
κ(β) (Theorem 1.3(a)), converging to π22 β ≈ 0.202642β.
β
1.05
1.10
1.20
1.50
2.00
3.00
5.00
6.50
8.00
10.0
20.0
50.0
100
500
1000

Gap g(β) ρSob (β) (lb) cBreg (β) (lb)

Best global lb

Ceiling κ(β) (ub)

<0
<0
<0
<0
<0
<0
<0
0.008367
0.205201
0.482569
2.009104
7.100616
16.121807
92.496101
190.309899

0.000038
0.000159
0.000598
0.002732
0.006931
0.015078
0.029892
0.040216
0.205201
0.482569
2.009104
7.100616
16.121807
92.496101
190.309899

0.075883
0.109168
0.159431
0.273942
0.431904
0.714021
1.235338
1.610049
1.976891
2.457634
4.783802
11.473805
22.310842
106.425451
210.075290

0.879952
1.225109
1.682137
2.461919
3.141593
3.821266
4.428595
4.670957
4.837717
4.996183
5.381132
5.715597
5.882516
6.104125
6.156663

0.000038
0.000159
0.000598
0.002732
0.006931
0.015078
0.029892
0.040216
0.050110
0.062814
0.121338
0.274967
0.501383
>0
>0

Table 2: Certified local-vs.-global topological separation (Theorem 1.4(b), left) and two-cut collapse
gaps for Q(θ) = −β cos(2θ) (Theorem 1.1(b), right).
θ∗ /π

β

αβ

θ∗
ρloc = β cos
2

ρloc /κ(β)

β (2-cut)

γβ

Gap g2 (β)

1/3
1/4
1/6
1/12

10
20
50
100

0.643501
0.451027
0.283794
0.200335

2.500000
7.071068
21.650635
48.296291

1.017238
1.478127
1.886962
2.164700

0.75
1.00
2.00
5.00

0.955317
0.785398
0.523599
0.321751

1.230959
1.570796
2.094395
2.498092

3. (OP3: Sharp finite-N unitary matrix concentration across βc = 1.) Do the finite-N
U(N ) and SU(N ) single-plaquette Wilson measures exhibit a matching re-entrant Talagrand
W2 -concentration constant across βc = 1 with high-β asymptote 2β/π 2 , contrasting with
the loss of uniform-in-N log-Sobolev constants?

References
[1] P. Biane, Logarithmic Sobolev inequalities, matrix models and free entropy, Acta Math. Sin.
(Engl. Ser.) 19 (2003), no. 3, 497–506.
[2] P. Biane and D. Voiculescu, A free probability analogue of the Wasserstein metric on the
trace-state space, Geom. Funct. Anal. 11 (2001), no. 6, 1125–1138.
[3] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge
theory, Phys. Rev. D 21 (1980), no. 2, 446–453.
[4] F. Hiai and D. Petz, The Semicircle Law, Free Random Variables and Entropy, Mathematical
Surveys and Monographs, Vol. 77, AMS, 2000.
[5] F. Hiai, D. Petz, and Y. Ueda, Free transportation cost inequalities via random matrix
approximation, Probab. Theory Related Fields 130 (2004), 199–221.
[6] F. Hiai, D. Petz, and Y. Ueda, A free logarithmic Sobolev inequality on the circle, Canad.
Math. Bull. 49 (2006), no. 3, 389–406.
14


[7] M. Ledoux and I. Popescu, Mass transportation proofs of free functional inequalities, and free
Poincaré inequalities, J. Funct. Anal. 257 (2009), no. 4, 1175–1221.
[8] R. Peyre, Comparison between W2 distance and Ḣ −1 norm, and localization of Wasserstein
distance, ESAIM Control Optim. Calc. Var. 24 (2018), no. 4, 1489–1501.
[9] I. Popescu, Local functional inequalities in one-dimensional free probability, J. Funct. Anal.
264 (2013), no. 6, 1456–1479.
[10] I. Popescu, Free functional inequalities on the circle, Adv. Math. 330 (2018), 1101–1159
(arXiv:1511.05274).
[11] E. B. Saff and V. Totik, Logarithmic Potentials with External Fields, Grundlehren der
mathematischen Wissenschaften, Vol. 316, Springer, 1997.
[12] C. Villani, Topics in Optimal Transportation, Graduate Studies in Mathematics, Vol. 58,
AMS, 2003.
[13] D. Voiculescu, The analogues of entropy and of Fisher’s information measure in free probability
theory, V: Noncommutative Hilbert transforms, Invent. Math. 132 (1998), no. 1, 189–227.
[14] S. R. Wadia, N = ∞ phase transition in a class of exactly soluble model lattice gauge theories,
Phys. Lett. B 93 (1980), no. 4, 403–410.

15
