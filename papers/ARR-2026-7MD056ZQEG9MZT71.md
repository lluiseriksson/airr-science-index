# Exact All-Coupling SU(2) Georgi-Glashow (Adjoint-Higgs) Lattice Yang-Mills Theory: kappa-Uniform Fundamental Confinement, beta-Independent Adjoint String Breaking, Compact U(1) London Enclosures, and Sharp Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/](https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/ARR-2026-7MD056ZQEG9MZT71-v1.pdf](https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/ARR-2026-7MD056ZQEG9MZT71-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7MD056ZQEG9MZT71` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Georgi-Glashow model, adjoint Higgs lattice gauge theory, fundamental confinement, adjoint string breaking, compact U(1) London limit, Bakry-Emery Ricci curvature, log-Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.15/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24657625](https://doi.org/10.5281/zenodo.24657625) · **ARK:** [ark:/77985/a1arr20267md056zqeg9mzt71.v1](https://n2t.net/ark:/77985/a1arr20267md056zqeg9mzt71.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling SU(2) Georgi-Glashow (Adjoint-Higgs) Lattice Yang-Mills Theory: kappa-Uniform Fundamental Confinement, beta-Independent Adjoint String Breaking, Compact U(1) London Enclosures, and Sharp Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-7MD056ZQEG9MZT71 (v1). https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/ https://doi.org/10.5281/zenodo.24657625

```bibtex
@article{arr_2026_7md056zqeg9mzt71,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling SU(2) Georgi-Glashow (Adjoint-Higgs) Lattice Yang-Mills Theory: kappa-Uniform Fundamental Confinement, beta-Independent Adjoint String Breaking, Compact U(1) London Enclosures, and Sharp Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7MD056ZQEG9MZT71 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/},
  doi     = {10.5281/zenodo.24657625},
}
```

## Abstract

The d-dimensional (d >= 2) SU(2) Georgi-Glashow lattice gauge theory couples Wilson plaquettes at inverse coupling beta >= 0 to unit-length adjoint-representation Higgs fields Phi_x = phi_x. sigma (phi_x in S^2) at hopping coupling kappa >= 0, preserving global Z(SU(2)) = Z_2 center symmetry identically for all kappa in [0, infinity]. Without invoking polymer or cluster expansions, we establish three self-contained non-perturbative theorems: (1) Simultaneous kappa-uniform fundamental confinement (sigma_fund^{GG} >= -ln(tanh|beta|/rho_d^4) > 0 across all kappa in [0, infinity], including the compact U(1) London limit, whenever tanh|beta| < rho_d^4) and beta-independent universal adjoint string breaking (V_{adj,L_s}^{GG} <= 2 ln(1/m(kappa)) + 8(d-1)kappa, sigma_{adj}^{GG} = 0 for all L_s >= 3, 1 <= R <= L_s-1, beta >= 0, kappa > 0) via an End(R^3)-valued two-gluelump Rayleigh-Ritz state and spectral Jensen's inequality; (2) All-coupling free-energy enclosures bridging pure SU(2) and the compact U(1) London limit with uniform-in-L convergence; and (3) Sharp unitary-gauge Bakry-Emery Ricci curvature kappa_{GG} = 1 - 4(d-1)beta - 2 kappa > 0 attaining both +/-2 kappa ||X||_HS^2 Hessian extrema, verified by 24 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-7MD056ZQEG9MZT71 v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING SU(2) GEORGI–GLASHOW (ADJOINT-HIGGS)
LATTICE YANG–MILLS THEORY: κ-UNIFORM FUNDAMENTAL
CONFINEMENT, β-INDEPENDENT ADJOINT STRING BREAKING,
COMPACT U(1) LONDON ENCLOSURES, AND SHARP BAKRY–ÉMERY
CURVATURE
LLUÍS ERIKSSON
Abstract. The d-dimensional (d ≥2) SU(2) Georgi–Glashow lattice gauge theory couples Wilson
plaquettes at inverse coupling β ≥0 to unit-length adjoint-representation Higgs fields Φx =⃗ϕx ·⃗σ
(⃗ϕx ∈S2) at hopping coupling κ ≥0. In contrast to the fundamental Fradkin–Shenker model (where
fundamental strings break at every κ > 0), the adjoint-Higgs action preserves global Z(SU(2)) = Z2
center symmetry identically for all κ ∈[0, ∞]. Without invoking polymer or cluster expansions, we
establish three self-contained non-perturbative theorems:
(1) Simultaneous κ-uniform fundamental confinement and β-independent adjoint string breaking:
Four-line Ginibre Z2 domination plus Weighted-Kraft queue closure proves σGG
fund(d, β, κ) ≥
−ln(tanh |β|/ρ4
d) > 0 uniformly across all κ ∈[0, ∞] (including the κ = ∞compact U(1)
London limit) whenever tanh |β| < ρ4
d (ρ3 = 0.55, ρ4 = 0.39), while a single-site adjoint-Higgs
Rayleigh–Ritz trial state on the Osterwalder–Seiler transfer matrix simultaneously proves
V GG
adj,Ls(d, β, κ; R) ≤2 ln(1/m(κ)) + 8(d −1)κ < ∞(σGG
adj = 0) for all Ls ≥3, 1 ≤R ≤Ls −1,
β ≥0, and κ > 0 via the exact Langevin function m(κ) = coth κ −κ−1.
(2) All-coupling free-energy enclosures and compact U(1) London reduction: (U, Φ)-variable d-way
axial-gauge Hölder upper bounds paired with factorized unitary-gauge Abelian-Higgs Gibbs–
Bogoliubov lower bounds enclose fGG(d, β, κ) across all (β, κ) ∈[0, ∞)2, recovering both κ = 0
pure SU(2) and the κ →∞compact U(1) London limit.
(3) Sharp Bakry–Émery Ricci curvature: Exact unitary-gauge geodesic Hessian analysis proves
| Hess(−Sunit
Higgs)(X, X)| ≤2κ∥X∥2
HS (attained sharply with +2κ∥X∥2
HS at U = I2, X = iσ1 and
−2κ∥X∥2
HS at U = iσ1, X = iσ1), certifying κGG = 1 −4(d −1)β −2κ > 0, a volume-uniform
log-Sobolev inequality, and VarGG(Pp) ≤2/κGG.
Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-import, zero-
axiom Lean 4.36.0 kernel (GeorgiGlashowCerts.lean) verify all 24 numerical bounds.
1. Introduction and Honest Scope
The lattice SU(2) Georgi–Glashow model [5, 13, 12, 10, 4, 3] is the canonical non-Abelian gauge-
Higgs system with an unbroken residual U(1) subgroup (SU(2) →U(1)) and unbroken global center
Z(SU(2)) = Z2. On a periodic hypercubic torus Td
L (d ≥2, V = Ld, |E| = dV , |P| =
d
2

V ), assign
gauge links Ue ∈SU(2) and unit-length adjoint Higgs fields⃗ϕx ∈S2 (Φx :=⃗ϕx ·⃗σ, Φ†
x = Φx,
Φ2
x = I2, Tr Φx = 0), with Euclidean action and partition function
SGG(U, Φ; β, κ) := β
2
X
p∈P
Tr(Up) + κ
2
X
e=(x,µ)
Tr
ΦxUeΦx+eµU †
e

,
ZGG(Td
L; β, κ) :=
Z
SU(2)|E|×(S2)V eSGG(U,Φ;β,κ) dU dΦ,
(1)
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/


2
LLUÍS ERIKSSON
where dU and dΦ are normalized product Haar/surface measures, and R(U) ∈SO(3) denotes
the adjoint representation defined by U(⃗v ·⃗σ)U † = (R(U)⃗v) ·⃗σ, so 1
2 Tr(ΦxUeΦx+eµU †
e) =⃗ϕx ·
R(Ue)⃗ϕx+eµ ∈[−1, 1].
Because SU(2) acts transitively on S2, local gauge invariance permits fixing unitary gauge⃗ϕx ≡ˆe3
(Φx ≡σ3) at every site x ∈V , reducing the adjoint-Higgs action to an exact independent product
over links:
Sunit
Higgs(U; κ) = κ
2
X
e∈E
Tr
σ3Ueσ3U †
e

= κ
X
e∈E
2|u11(Ue)|2 −1

= κ
X
e∈E
ye,
(2)
where parametrizing Ue =

cos θe eiψe
sin θe eiχe
−sin θe e−iχe cos θe e−iψe

(θe ∈[0, π/2], ψe, χe ∈[0, 2π)) with ye :=
cos(2θe) = 2|u11(Ue)|2 −1 ∈[−1, 1] factorizes Haar measure on SU(2) identically as
dUe = dye
2
dψe
2π
dχe
2π .
(3)
Hence the single-link β = 0 adjoint-Higgs partition function and expectation are the exact elemen-
tary functions
Zlink(κ) :=
Z
SU(2)
eκy dU = sinh κ
κ
,
m(κ) := ∂
∂κ ln Zlink(κ) = coth κ −1
κ ∈(0, 1).
(4)
Remark 1.1 (Honest Scope and Non-Claims). All results hold at fixed lattice spacing (a = 1) for d-
dimensional SU(2) Georgi–Glashow lattice gauge theory. Theorem 2.1(2) (adjoint string breaking)
and Theorem 3.1 (free-energy enclosures) hold at all couplings (β, κ) ∈[0, ∞)2 (κ > 0 for breaking),
whereas Theorem 2.1(1) holds in the strong-gauge-coupling slab tanh |β| < ρ4
d (uniformly for all
κ ∈[0, ∞]) and Theorem 4.1 holds in the symmetric corner 4(d −1)β + 2κ < 1 (certifying a
volume-uniform log-Sobolev inequality, not a 4D continuum mass gap or 3D Polyakov monopole-
gas continuum limit). This paper does not claim any resolution of the Clay Millennium Yang–Mills
Existence and Mass Gap Problem.
2. Simultaneous κ-Uniform Fundamental Confinement and Adjoint String Breaking
For d ≥3 and ρ ∈(0, 1), let Fd(ρ) := ρ
2[(1+ρ)2d−3−(1−ρ)2d−3] denote the odd-subset Weighted-
Kraft branching polynomial (F3(0.55) = 0.99900625 ≤1, F4(0.39) = 0.995362843761 ≤1), and
FC,d(ρ) := 1
2[(1 + ρ)2(d−1) −(1 −ρ)2(d−1)]. Define the fundamental lower string tension
σGG
fund(d, β, κ) := lim inf
R,T→∞lim inf
L→∞−1
RT ln


1
2 Tr UCR,T

GG


 ,
and, via the Osterwalder–Seiler transfer matrix T adj(0,R)
d
≥0 on the Hilbert space Hadj(0,R)
d
of
two static adjoint sources at 0 and Re1 on Td−1
Ls
(with vacuum eigenvalue Λ0 > 0), define the
finite-volume static adjoint ground-state potential and asymptotic adjoint string tension by
V GG
adj,Ls(d, β, κ; R) := −ln ∥T adj(0,R)
d
∥
Λ0
,
σGG
adj (d, β, κ) := lim sup
R→∞
lim sup
Ls→∞
V GG
adj,Ls(d, β, κ; R)
R
.
Theorem 2.1 (Simultaneous κ-Uniform Fundamental Area Law and β-Independent Adjoint Break-
ing). Fix d ≥3, β ∈R, and κ ≥0.
(1) (κ-uniform constructive fundamental confinement) Let ρd ∈(0, 1) satisfy Fd(ρd) ≤1 (e.g.
ρ3 = 55/100, ρ4 = 39/100).
Whenever 0 < tanh |β| < ρ4
d, every R × T rectangular
fundamental Wilson loop on Td
L (1 ≤R, T ≤L −1) with RT ≤L2/2 (in particular, all


ALL-COUPLING SU(2) GEORGI–GLASHOW ADJOINT-HIGGS LATTICE YANG–MILLS BOUNDS
3
1 ≤R, T ≤L/2) obeys uniformly in L and in all κ ∈[0, ∞] (including the κ = ∞compact
U(1) London limit),


1
2 Tr UCR,T

GG


 ≤FC,d(ρd)2(R+T)
tanh |β|
ρ4
d
RT
=⇒σGG
fund(d, β, κ) ≥−ln
tanh |β|
ρ4
d

> 0.
(5)
(2) (β-independent universal adjoint string breaking) For every β ≥0, every κ > 0, every spatial
side Ls ≥3, and every integer separation 1 ≤R ≤Ls −1, the static adjoint ground-state
potential and the two-gluelump temporal correlator Ggl(R, T) := ⟨eΦ, (T adj(0,R)
d
/Λ0)T eΦ⟩/∥eΦ∥2
2
(T ≥1) obey
V GG
adj,Ls(d, β, κ; R) ≤−lim
T→∞
1
T ln Ggl(R, T) ≤2 ln

1
m(κ)

+ 8(d −1)κ < ∞,
σGG
adj (d, β, κ) = 0.
(6)
Proof. (1) Substitute Ue 7→σeUe (σe ∈{±1} = Z(SU(2))). Because σ2
e = 1, the adjoint-Higgs term
κ
2 Tr(ΦxUeΦyU †
e) is identically invariant under every center flip σ ∈{±1}|E|, whereas β
2 Tr(Up) 7→
σpJp(U) with |Jp(U)| = | β
2 Tr(Up)| ≤|β| and Tr UCR,T 7→σCR,T Tr UCR,T . Conditioning on any fixed
(U, Φ) and applying four-line Ginibre Z2 domination [6, 7] (σe = ηeτe, Kp(η) = |β| + Jp(U)ηp ≥0)
gives |Eσ|(U,Φ)[σCR,T ]| ≤⟨σCR,T ⟩Z2(|β|) pointwise for every (U, Φ) and every κ ∈[0, ∞]. Averaging
over (U, Φ) and applying the Weighted-Kraft FIFO link-queue code on Z2 plaquette surfaces (with
branching sum ≤Fd(ρd) ≤1, boundary factor FC,d(ρd)2(R+T), and minimal homological area
|S| ≥min(RT, L2 −RT) = RT on Td
L whenever RT ≤L2/2) proves the first inequality of (5);
taking lim infL→∞prior to R, T →∞gives the unconditional string-tension bound.
(2) Fix temporal gauge Ux,d = I2 on Td−1
Ls ×Z. By Osterwalder–Seiler reflection positivity [9, 11],
the transfer matrix eTd = V1/2KV1/2 is positive semi-definite on L2(SU(2)Es × (S2)Vs) (since both
e
β
2 Tr(U(U′)†) on SU(2) and eκ⃗ϕ·⃗ϕ′ on S2 have strictly positive character/Legendre coeﬀicients) with
unique strictly positive normalized ground state ΩLs > 0 (eTdΩLs = Λ0ΩLs). Set S0 := {0, Re1} and
define the marginalized gauge-invariant amplitude bΩ(U,⃗ϕ\S0) := (
R
(S2)2 ΩLs(U,⃗ϕ)2 d⃗ϕ0 d⃗ϕRe1)1/2 >
0. Removing only the at most 4(d −1) spatial adjoint-Higgs links touching S0 (leaving all spa-
tial plaquettes intact) defines V\S0 > 0 obeying e−4(d−1)κ ≤V\S0/V ≤e+4(d−1)κ.
Define the
End(R3)-valued local two-gluelump trial state eΦ = (eΦab)3
a,b=1 ∈Hadj(0,R)
d
(transforming covariantly
as R(g0)eΦR(gRe1)T under spatial gauge transformations g ∈SU(2)Vs, equipped with the Hilbert–
Schmidt inner product ⟨Ψ, Φ⟩= P3
a,b=1⟨Ψab, Φab⟩L2):
eΦab(U,⃗ϕ) :=
V\S0
V
1/2
(⃗ϕ0)a(⃗ϕRe1)b bΩ(U,⃗ϕ\S0).
Since P3
a,b=1(⃗ϕ0)2
a(⃗ϕRe1)2
b = |⃗ϕ0|2|⃗ϕRe1|2 = 1 pointwise, ∥eΦ∥2
2 ≤e+4(d−1)κ. Inside ⟨eΦ, T adj(0,R)
d
eΦ⟩,
V1/2 cancels (V\S0/V)1/2 identically, and
3
X
a=1
Z
(S2)2(⃗ϕ)a(⃗ϕ′)aeκ⃗ϕ·⃗ϕ′ d⃗ϕ d⃗ϕ′ =
Z
(S2)2(⃗ϕ ·⃗ϕ′)eκ⃗ϕ·⃗ϕ′ d⃗ϕ d⃗ϕ′ = m(κ)Zlink(κ),
yielding the exact equality ⟨eΦ, T adj(0,R)
d
eΦ⟩= m(κ)2Zlink(κ)2I\S0, where I\S0 > 0 is the marginalized
kernel expectation without the two temporal Higgs links at S0.
Conversely, bounding V1/2 ≤
e+2(d−1)κV1/2
\S0 on both slices in Λ0 = ⟨ΩLs, eTdΩLs⟩and applying Cauchy–Schwarz over (⃗ϕ0,⃗ϕRe1)
gives Λ0 ≤e+4(d−1)κZlink(κ)2I\S0. Cancelling I\S0Zlink(κ)2 > 0 yields the Rayleigh quotient bound


4
LLUÍS ERIKSSON
⟨eΦ, (T adj(0,R)
d
/Λ0)eΦ⟩/∥eΦ∥2
2 ≥e−8(d−1)κm(κ)2.
Because T adj(0,R)
d
/Λ0 ≥0 is positive self-adjoint,
Jensen’s inequality on its spectral probability measure for eΦ gives Ggl(R, T) ≥(e−8(d−1)κm(κ)2)T
for every T ≥1, while Ggl(R, T) ≤(∥T adj(0,R)
d
∥/Λ0)T , establishing (6). (As standard in lattice
string-breaking analyses, a bare pure-gauge adjoint Wilson loop achieves the same asymptotic decay
rate whenever the spatial Wilson-line state has nonzero overlap with the ground-state sector.)
□
3. All-Coupling Free-Energy Enclosures and Compact U(1) London Reduction
Let fGG,L(d, β, κ) := V −1 ln ZGG(Td
L; β, κ) denote the finite-volume per-site free energy, write
fGG(d, β, κ) for any subsequential thermodynamic limit as L →∞(the inequalities below hold for
both lim infL→∞and lim supL→∞), and set c0(SU(2), α) = 2I1(α)/α (with continuous extensions
sinh(0)/0 := 1 and m(0) := 0 at κ = 0).
Theorem 3.1 (All-Coupling Georgi–Glashow Free-Energy Enclosures and London Reduction).
For every d ≥2, β ≥0, and κ ≥0,
flo
GG(d, β, κ) ≤fGG(d, β, κ) ≤fhi
GG(d, β, κ),
(7)
where the upper and lower bounds are given explicitly by
fhi
GG(d, β, κ) := min

(d −1) ln c0

SU(2), d
2β

+ ln
sinh(dκ)
dκ

,
d
2

β + d ln
sinh κ
κ

,
flo
GG(d, β, κ) := d ln
sinh κ
κ

+ sup
h≥0
(d
2

β
1 + m(κ)
2
I1(h)
I0(h)
4
+ d

ln I0(h) −h I1(h)
I0(h)

)
.
(8)
In the κ →∞London limit, the subtracted excess free energy efGG,L(d, β, κ) := fGG,L(d, β, κ) −
d ln(sinh κ/κ) converges uniformly in L to the finite-volume compact U(1) Wilson free energy
fU(1),L(d, β) (hence efGG(d, β, κ) →fU(1)(d, β) in the thermodynamic limit), and the lower bound
in (8) converges to the compact U(1) Gibbs–Bogoliubov bound
sup
h≥0
(d
2

β
I1(h)
I0(h)
4
+ d

ln I0(h) −h I1(h)
I0(h)

)
.
Proof. For the first branch of fhi
GG, decompose the (U, Φ)-variable action (1) across the d coordinate
directions as SGG = 1
d
Pd
µ=1( d
2S(µ)
W (U)+d S(µ)
Higgs(U, Φ)), where S(µ)
W collects the (d−1)V plaquettes
with a leg along µ and S(µ)
Higgs collects the V Higgs links along µ. Applying d-way Hölder’s inequality
and fixing axial gauge Ux,1 = I2 on the L −1 slices x1 ∈{0, . . . , L −2} leaves Ld−1 Polyakov links
U(L−1,x⊥),1 on the L-th slice; bounding the Ld−1 boundary Higgs links by edκLd−1 and the (d −
1)Ld−1 boundary plaquettes by e
d(d−1)
2
βLd−1 decouples the remaining (L−1)-bond chains into Ld−1
independent open 1D Heisenberg chains of coupling dκ (exact bond integral sinh(dκ)/(dκ)) and (d−
1)Ld−1 independent open 1D SU(2) chains of coupling d
2β (exact plaquette integral c0(SU(2), d
2β)).
Taking V −1 ln(·) and L →∞eliminates the O(1/L) boundary term and gives the first branch; the
second branch follows immediately from β
2 Tr(Up) ≤β in unitary gauge (2).
For flo
GG, work in unitary gauge (2)–(3) with the factorized i.i.d. link trial measure
dρκ,h(Ue) :=
eκye
sinh(κ)/κ
dye
2 · eh cos ψe
I0(h)
dψe
2π · dχe
2π .
Because χe is uniform on [0, 2π), off-diagonal entries of Ue have zero mean, while the diagonal entries
give Eρκ,h[Ue] = c(κ) I1(h)
I0(h)I2 with c(κ) := Eκ[
p
(1 + y)/2] ≥Eκ[(1 + y)/2] = 1+m(κ)
2
(since √u ≥u
on [0, 1]). Hence Eρκ,h[ 1
2 Tr Up] = c(κ)4(I1(h)/I0(h))4 ≥( 1+m(κ)
2
I1(h)
I0(h))4. Meanwhile, the ye-energy


ALL-COUPLING SU(2) GEORGI–GLASHOW ADJOINT-HIGGS LATTICE YANG–MILLS BOUNDS
5
κm(κ) cancels the ye-entropy term −κm(κ) inside E[Sunit
Higgs] −DKL(ρκ,h∥Haar) identically, leaving
d ln(sinh κ/κ)+d[ln I0(h)−hI1(h)/I0(h)]. Taking suph≥0 proves (7)–(8); as κ →∞, m(κ) →1 gives
1+m(κ)
2
→1. Finally, writing D(ψe) := diag(eiψe, e−iψe), we have ∥Ue −D(ψe)∥op ≤(1 −cos θe) +
sin θe ≤2 sin θe =
p
2(1 −ye), so telescoping around each plaquette gives |SW (U) −SU(1)(ψ)| ≤
2
√
2(d −1)β P
e∈E
√1 −ye.
Because the ye are i.i.d. under µκ(dy) =
κeκy
2 sinh κ dy independently
of (ψe, χe), this yields | efGG,L(d, β, κ) −fU(1),L(d, β)| ≤d ln Eµκ[e2
√
2(d−1)β√1−y] →0 as κ →∞
uniformly in L by dominated convergence, justifying the L →∞and κ →∞limit interchange.
□
4. Sharp Bakry–Émery Ricci Curvature and Log-Sobolev Inequality
Equip unitary-gauge SU(2)|E| with the product bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS =
Tr(A†B), for which RicSU(2) = 2
2gHS = gHS [8].
Theorem 4.1 (Sharp Unitary-Gauge Bakry–Émery Curvature and Volume-Uniform LSI). Fix
d ≥2, L ≥2, β ≥0, and κ ≥0.
(1) Every geodesic Ue(t) = etXeUe (X = (Xe) ∈su(2)|E|) satisfies the sharp adjoint-Higgs
Hessian bound


Hess(−Sunit
Higgs)(X, X)


 ≤2κ∥X∥2
HS,
(9)
with both extrema attained sharply: +2κ∥X∥2
HS at (Ue, Xe) = (I2, iσ1) and −2κ∥X∥2
HS
(saturating the Bakry–Émery lower bound below) at (Ue, Xe) = (iσ1, iσ1).
(2) Whenever κGG(d, β, κ) := 1 −4(d −1)β −2κ > 0, Ric + Hess(−Sunit
GG ) ≥κGG gHS > 0
uniformly in L ≥2, certifying a volume-uniform log-Sobolev inequality with constant ρLS =
κGG [1, 2], Poincaré spectral gap λ1 ≥κGG, and plaquette variance ceiling VarGG(Pp) ≤
2/κGG (Pp = 1
2 Tr Up).
Proof. (1) For a single link with X = i⃗a·⃗σ ∈su(2) (∥X∥2
HS = 2|⃗a|2) and eσ := Uσ3U † =⃗n·⃗σ (|⃗n| = 1),
set g(t) := 1
2 Tr(e−tXσ3etXeσ). Expanding e−tXσ3etX = σ3 + t[σ3, X] + t2
2 [[σ3, X], X] + O(t3) gives
[[σ3, X], X] = −4(a2
1 + a2
2)σ3 + 4a3(a1σ1 + a2σ2), whose Euclidean coeﬀicient norm is
4
q
(a2
1 + a2
2)2 + a2
3(a2
1 + a2
2) = 4|⃗a|
q
a2
1 + a2
2 ≤4|⃗a|2 = 2∥X∥2
HS.
Hence |g′′(0)| = | 1
2 Tr([[σ3, X], X]eσ)| ≤2∥X∥2
HS, attained with −g′′(0) = +2∥X∥2
HS at (U, X) =
(I2, iσ1) (g(t) = + cos(2t)) and with −g′′(0) = −2∥X∥2
HS at (U, X) = (iσ1, iσ1) (eσ = −σ3, g(t) =
−cos(2t)). Summing over e ∈E proves (9).
(2) Combining (9) with | Hess(−SW )(X, X)| ≤8(d−1)β
2
∥X∥2
HS = 4(d−1)β∥X∥2
HS and RicSU(2)|E| =
gHS gives Ric + Hess(−Sunit
GG ) ≥κGG gHS > 0. Since |∇Pp|2
HS ≤4/2 = 2, Poincaré’s inequality gives
VarGG(Pp) ≤2/κGG.
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certified benchmarks from certify_georgi_glashow.py at
140-digit mpmath.iv precision with zero black-box special functions and zero quadrature (Bessel
series + geometric tails; hyperbolic functions via mpmath.iv exp; Lean 4 integers outward-rounded
at scale 1012).
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 file GeorgiGlashowCerts.lean (src/lean/) compiles cleanly under lean
-DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound, or
Classical.choice), verifying five theorems:
georgi_glashow_kraft_thresholds_verified,
table1_confinement_and_adjoint_breaking_certified,
table2_free_energy_london_
enclosures_certified, table3_sharp_bakry_emery_certified, and all_24_georgi_glashow_


6
LLUÍS ERIKSSON
(a) κ-Uniform σlo
fund in 3D & 4D
0
0.5
1.0
1.5
0
0.02
0.04
0.06
0.08
3D (ρ3 = 0.55)
4D (ρ4 = 0.39)
Gauge coupling β
Tension LB σlo
fund
(b) 4D Free-Energy Enclosure vs. κ
0
50
100
150
200
250
(1, .5)
(4, 4)
(10, 10) (10, 50)
Certified [f lo
GG, f hi
GG]
London (κ = 50): 5.1% of f hi
Couplings (β, κ)
Per-site free energy fGG
Figure 1. Certified 140-digit non-perturbative bounds for the SU(2) Georgi–
Glashow adjoint-Higgs model (Tables 1 and 2).
(a) Constructive fundamental
string-tension lower bounds σlo
fund > 0 valid uniformly across all κ ∈[0, ∞] (The-
orem 2.1(1)), coexisting with universal adjoint string breaking σGG
adj = 0 (Theo-
rem 2.1(2)). (b) All-coupling 4D per-site free-energy enclosures [flo
GG, f hi
GG] extend-
ing into the compact U(1) London regime at κ = 50 (Theorem 3.1, where the gap
is 5.1% of the unsubtracted fhi
GG and 21.2% of the subtracted excess free energy
efhi
GG).
Table 1. Eight 140-digit simultaneous confinement and adjoint-breaking certifi-
cates (Theorem 2.1): σlo
fund > 0 holds uniformly across all κ ∈[0, ∞] (ρ3 = 0.55,
ρ4 = 0.39), while V ub
adj = 2 ln(1/m(κ)) + 8(d −1)κ < ∞holds uniformly across all
Ls ≥3, 1 ≤R ≤Ls −1, and all β ≥0. Lower bounds round downward; upper
bounds upward.
d
β
κ
ρd
σlo
fund (all κ ≥0)
m(κ)lo
V ub
adj (all β ≥0)
3
0.02
0.25
0.55
1.520808
0.082988
8.978115
3
0.05
0.5
0.55
0.605217
0.163953
11.616346
3
0.08
1
0.55
0.136510
0.313035
18.322879
3
1/12
2
0.55
0.095869
0.537314
33.242343
4
0.005
0.2
0.39
1.531891
0.066489
10.221421
4
0.01
0.5
0.39
0.838769
0.163953
15.616346
4
1/60
1
0.39
0.328002
0.313035
26.322879
4
0.02
2
0.39
0.145722
0.537314
49.242343
Table 2. Eight 140-digit all-coupling per-site free-energy enclosures flo
GG
≤
fGG(d, β, κ) ≤fhi
GG (Theorem 3.1) in 3D and 4D, extending into the compact U(1)
London regime (κ = 50). All upper bounds attain their minimum on the (U, Φ)-
variable d-way axial-gauge Hölder branch; lower bounds use the Abelian-Higgs wit-
ness h and round downward while upper bounds and gaps round upward.
d
β
κ
Witness h
f lo
GG (LB)
f hi
GG (UB)
Gap
3
1
0.5
0.00
0.123974
0.888676
0.764701
3
4
4
7.60
6.880684
14.857650
7.976965
3
10
10
31.02
37.513752
47.278149
9.764397
3
10
50
36.87
156.813064
165.668711
8.855647
4
1
0.5
0.00
0.165299
1.987624
1.822325
4
4
4
12.42
12.962901
26.348824
13.385922
4
10
10
47.33
65.475483
81.402082
15.926598
4
10
50
56.10
227.466603
239.792645
12.326041


ALL-COUPLING SU(2) GEORGI–GLASHOW ADJOINT-HIGGS LATTICE YANG–MILLS BOUNDS
7
Table
3. Eight 140-digit sharp unitary-gauge Bakry–Émery curvature and
plaquette-variance certificates (Theorem 4.1) across d ∈{2, 3, 4}. Lower bounds
κlo
GG round downward and variance ceilings Varub
GG = 2/κGG upward (exact rational
values such as 3/5 = 0.6, 1/5 = 0.2, 1/4 = 0.25 round outward by 10−6 under strict
mpmath.iv enclosure of non-dyadic fractions).
d
β
κ
κlo
GG (LSI LB)
Varub
GG(Pp)
2
1/20
1/10
0.599999
3.333334
2
1/10
1/5
0.199999
10.000001
3
1/40
1/10
0.599999
3.333334
3
1/20
1/5
0.199999
10.000001
3
1/16
1/8
0.250000
8.000000
4
1/60
1/10
0.599999
3.333334
4
1/30
1/5
0.199999
10.000001
4
1/24
1/8
0.249999
8.000001
benchmarks_certified. Exact SU(2) Haar/Langevin Monte Carlo checks, sharp Hessian satura-
tion tests on 200 random pairs plus (U, X) = (I2, iσ1), 80-digit cross-checks, and JSON/Lean/LATEX
parity are verified in tests/test_georgi_glashow.py (4/4 pytest passing).


8
LLUÍS ERIKSSON
6. Conclusion
We have established three self-contained, cluster-expansion-free non-perturbative theorems for
the d-dimensional SU(2) Georgi–Glashow adjoint-Higgs lattice gauge theory:
simultaneous κ-
uniform fundamental quark confinement (σGG
fund > 0 for all κ ∈[0, ∞]) and β-independent universal
adjoint string breaking (σadj = 0 for all β ≥0, κ > 0), all-coupling free-energy enclosures smoothly
bridging pure SU(2) and the compact U(1) London limit, and a sharp unitary-gauge Bakry–Émery
curvature threshold 4(d −1)β + 2κ < 1. Natural next directions include extending adjoint-Higgs
center-symmetry confinement and gluelump breaking bounds to general SU(N) (N ≥3) and prov-
ing constructive Higgs-phase mass-gap bounds at large κ in 4D via Dobrushin uniqueness.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Richard C. Brower, David A. Kessler, Terry Schalk, Herbert Levine, and Michael Nauenberg, SU(2) adjoint Higgs
model, Physical Review D 25 (1982), no. 12, 3319–3324.
4. Eduardo Fradkin and Stephen H. Shenker, Phase diagrams of lattice gauge theories with Higgs fields, Physical
Review D 19 (1979), no. 12, 3682–3697.
5. Howard Georgi and Sheldon L. Glashow, Unified weak and electromagnetic interactions without neutral currents,
Physical Review Letters 28 (1972), no. 22, 1494–1497.
6. Jean Ginibre, General formulation of Griﬀiths’ inequalities, Communications in Mathematical Physics 16 (1970),
no. 4, 310–328.
7. Gerhard Mack and Valentina B. Petkova, Comparison of lattice gauge theories with gauge groups Z2 and SU(2),
Annals of Physics 123 (1979), no. 2, 442–467.
8. John Milnor, Curvatures of left invariant metrics on Lie groups, Advances in Mathematics 21 (1976), no. 3,
293–329.
9. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
10. Alexander M. Polyakov, Quark confinement and topology of gauge theories, Nuclear Physics B 120 (1977), no. 3,
429–458.
11. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, Berlin, 1982.
12. Gerard ’t Hooft, Magnetic monopoles in unified gauge theories, Nuclear Physics B 79 (1974), no. 2, 276–284.
13. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-7MD056ZQEG9MZT71/
