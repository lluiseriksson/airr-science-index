# Exact Non-Perturbative Bounds for Lattice QCD Static-Light B-Meson Correlators and String-Breaking Matrix Elements: All-Coupling Combes-Thomas Ceilings, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/](https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/ARR-2026-357FQBW32E8EWR2G-v1.pdf](https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/ARR-2026-357FQBW32E8EWR2G-v1.pdf)
- **AIRR Identifier:** `ARR-2026-357FQBW32E8EWR2G` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** static-light B-meson correlator, string breaking in lattice QCD, Combes-Thomas localization, 1D SU(3) lattice QCD, Bakry-Emery logarithmic Sobolev inequality, Herbst concentration, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.25/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731190](https://doi.org/10.5281/zenodo.24731190) · **ARK:** [ark:/77985/a1arr2026357fqbw32e8ewr2g.v1](https://n2t.net/ark:/77985/a1arr2026357fqbw32e8ewr2g.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Static-Light B-Meson Correlators and String-Breaking Matrix Elements: All-Coupling Combes-Thomas Ceilings, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-357FQBW32E8EWR2G (v1). https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/ https://doi.org/10.5281/zenodo.24731190

```bibtex
@article{arr_2026_357fqbw32e8ewr2g,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Static-Light B-Meson Correlators and String-Breaking Matrix Elements: All-Coupling Combes-Thomas Ceilings, Exact 1D SU(2) and SU(3) N_f = 2 Algebraic Solutions, and Exponentially Distance-Decaying 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-357FQBW32E8EWR2G (v1)},
  url     = {https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/},
  doi     = {10.5281/zenodo.24731190},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for static-light B-meson correlators and two-meson B-Bbar string-breaking matrix elements in SU(N) lattice QCD (N >= 2) with staggered quarks of bare mass m > 0 and anti-periodic temporal fermion boundary conditions. First, at every beta >= 0, N_f >= 0, and D >= 1 on even periodic tori (N_s, N_tau >= 4), directional Combes-Thomas conjugation proves pointwise gauge-invariant ceilings |C_B(x, t; U)| <= Phi(d(t), m), |M_{W->BB}(x, R, t; U)| <= Phi(d_s(R), m), |C_{BB}^{dir}| <= Phi(d(t), m)^2, and |C_{BB}^{box}| <= Phi(d_s(R), m)^2. Second, in 1D SU(N) staggered QCD we prove a universal configuration-wise affine identity expressing C_B(t; W) linearly in the chiral condensate Sigma(W) for every N >= 2 and N_f >= 0, yielding purely rational algebraic closed forms for <C_B(t)> and Var(C_B(t)) in N_f = 2 SU(2) and SU(3), universal N_tau -> inf saturation to e^{-t mu}/cosh(mu), and an exact dynamical (N_f >= 1) chiral parity dichotomy (<C_B(t_odd)> -> 1, <C_B(t_even)> -> 0). Third, on 4D tori in the Bakry-Emery strong-coupling window kappa_QCD > 0, two-sided Combes-Thomas slice-block conjugation proves ||grad_HS C_bar_B(t)||_HS^2 <= B(t, m)/(NV) (0 <= t <= N_tau/2), improving variance and Herbst rates over t = 0 by certified factors > 1.03e4 at (m, t) = (3, 6) and > 1.49e5 at (4, 6). All 24 benchmark rows are certified at 140 digits, cross-checked by 4/4 pytest, and checked in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD
STATIC–LIGHT B-MESON CORRELATORS AND STRING-BREAKING
MATRIX ELEMENTS: ALL-COUPLING COMBES–THOMAS CEILINGS,
EXACT 1D SU(2) AND SU(3) Nf = 2 ALGEBRAIC SOLUTIONS, AND
EXPONENTIALLY DISTANCE-DECAYING 4D BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We establish three rigorous, cluster-expansion-free non-perturbative theorems for static–
light B-meson correlators and two-meson B ¯B string-breaking matrix elements in SU(N) lattice
QCD (N ≥2) with staggered quarks of bare mass m > 0 and anti-periodic temporal fermion bound-
ary conditions. First, at every Wilson coupling β ≥0, every Nf ≥0, and every spacetime dimension
D ≥1 on periodic tori Λ = TD−1
Ns
× TNτ with even side lengths Ns, Nτ ≥4, directional Combes–
Thomas conjugation proves pointwise gauge-invariant exponential decay ceilings for the static–light
B-meson correlator |CB(x, t; U)| ≤Φ(d(t), m) (d(t) := min(t, Nτ −t)) and for all three compo-
nents of the 2 × 2 static-quark / B ¯B string-breaking basis: |MW →B ¯
B(x, R, t; U)| ≤Φ(ds(R), m)
(ds(R) := min(R, Ns −R)), |Cdir
B ¯
B(x, R, t; U)| ≤Φ(d(t), m)2, and |Cbox
B ¯
B(x, R, t; U)| ≤Φ(ds(R), m)2.
Second, in 1D SU(N) staggered QCD on an even ring TNτ , we prove a universal configuration-wise
linear identity expressing CB(t; W) directly in terms of the chiral condensate Σ(W) for every N ≥2,
every Nf ≥0, and every holonomy W ∈SU(N): CB(t; W) = cosh(tµ) Σ(W) −sinh(tµ)/ cosh µ
for even t and CB(t; W) = cosh(tµ)/ cosh µ −sinh(tµ) Σ(W) for odd t (µ := arcsinh m).
This
yields purely rational algebraic closed forms in c = cosh(Nτµ) for ⟨CB(t)⟩and Var(CB(t)) in
Nf = 2 SU(2) and SU(3), proves universal Nτ →∞saturation to e−tµ/ cosh µ, and establishes
an exact chiral parity dichotomy as m →0+ (⟨CB(todd)⟩→1, ⟨CB(teven)⟩→0).
Third, on
4D periodic tori in the Bakry–Émery strong-coupling window κQCD > 0, a two-sided Combes–
Thomas conjugation bound on temporal- and spatial-link resolvent derivatives yields the expo-
nentially distance-decaying Hilbert–Schmidt gradient ceiling ∥∇HSCB(t)∥2
HS ≤B(t, m)/(NV ) with
B(t, m) = 1
2Φ(t/2, m)4 + (t Φ(t, m) + Φ(max(t −1, 0)/2, m)2)2 (0 ≤t ≤Nτ/2). This improves the
variance ceiling and Herbst sub-Gaussian concentration rate over the distance-independent t = 0
bound by certified factors exceeding 1.03×104 at (m, t) = (3, 6) and 1.49×105 at (m, t) = (4, 6). All
24 benchmark rows are certified in purely algebraic 140-digit mpmath.iv interval arithmetic (zero
black-box special functions, zero quadrature), cross-checked by 4/4 independent pytest suites, and
the 24 exported discrete inequalities and exact rational Bakry–Émery bounds are formally verified
without axioms in standalone zero-import Lean 4.36.0 via rfl (while the analytical theorems are
proved on paper).
1. Introduction
Heavy–light B-mesons in the static heavy-quark limit [6] and string breaking from a static quark–
antiquark flux tube into a static–light B ¯B meson pair [3] are fundamental non-perturbative probes
of confinement and dynamical sea quarks in lattice QCD [10, 8]. Unlike pure-gauge Wilson loops,
a static–light B-meson correlator couples a temporal Wilson line Pt(x; U) directly to a dynamical
light-quark propagator D(U)−1
x+t ˆD,x, while the 2 × 2 string-breaking correlation matrix [3] couples
the static flux-tube channel to the off-diagonal transition amplitude MW→B ¯B(x, R, t) and to both
the direct (Cdir
B ¯B) and quark-exchange box (Cbox
B ¯B) B ¯B Wick contractions.
Because static–light
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
correlators suffer exponential signal-to-noise degradation in Monte Carlo simulations, exact all-
coupling upper envelopes, analytic finite-volume benchmarks, and distance-decaying finite-volume
concentration bounds are valuable for both mathematical physics and numerical validation.
We establish three complementary, cluster-expansion-free results:
(1) All-coupling pointwise Combes–Thomas ceilings (Theorem 2.1): Combining uni-
tarity of temporal and spatial Wilson lines with directional Combes–Thomas conjugation [5]
of the staggered Dirac operator D(U) = mI + Dhop(U), we prove pointwise bounds valid
for every gauge configuration U, every β ≥0, every Nf ≥0, and every D ≥1 on even
periodic tori Λ = TD−1
Ns
× TNτ (Ns, Nτ ≥4):
|CB(x, t; U)| ≤Φ(d(t), m),
|MW→B ¯B(x, R, t; U)| ≤Φ(ds(R), m),
|Cdir
B ¯B(x, R, t; U)| ≤Φ(d(t), m)2,
|Cbox
B ¯B(x, R, t; U)| ≤Φ(ds(R), m)2,
where d(t) := min(t, Nτ −t), ds(R) := min(R, Ns −R), and Φ(d, m) is the explicit algebraic
Combes–Thomas envelope (9).
(2) Universal 1D static–light identity and exact SU(2)/SU(3) Nf = 2 algebraic so-
lutions (Theorem 3.1): In 1D SU(N) staggered QCD on an anti-periodic even ring
TNτ [4, 9], we prove a configuration-wise aﬀine identity expressing CB(t; W) linearly in the
single-site chiral condensate Σ(W) for every N ≥2, every Nf ≥0, and every holonomy
W ∈SU(N) (Eq. (16)). This reduces both ⟨CB(t)⟩and Var(CB(t)) in Nf = 2 SU(2) and
SU(3) to explicit rational functions of c := cosh(Nτµ), proves exact Nτ →∞saturation
to e−tµ/ cosh µ, and reveals an exact chiral parity dichotomy as m →0+ (⟨CB(todd)⟩→1,
⟨CB(teven)⟩→0).
(3) Exponentially distance-decaying 4D Bakry–Émery concentration (Theorem 4.1):
In the 4D strong-coupling Bakry–Émery window κQCD > 0 [1, 2], we introduce a two-sided
Combes–Thomas conjugation bound on slice-localized resolvent blocks QsD−1PtD−1Qs′,
yielding ∥∇HSCB(t)∥2
HS ≤B(t, m)/(NV ) for 0 ≤t ≤Nτ/2. After a short-distance bump
at t = 1, 2 from differentiating the t explicit temporal links of Pt, the variance ceiling
and Herbst rate improve exponentially in t, surpassing 1.03 × 104× at (m, t) = (3, 6) and
1.49 × 105× at (m, t) = (4, 6).
Section 2 sets up the lattice model and proves Theorem 2.1. Section 3 proves Theorem 3.1.
Section 4 proves Theorem 4.1. Section 5 reports all 24 certified benchmark rows (Tables 1–3) and
Figure 1. Section 6 documents verification methodology, candid scope boundaries, and the exact
scope of the zero-axiom Lean 4.36.0 formal check (the 24 exported discrete inequalities and exact
rational bounds via rfl, while the analytical theorems are proved on paper).
2. Lattice Setup and All-Coupling Combes–Thomas Ceilings
Let Λ = TD−1
Ns
× TNτ be a D-dimensional periodic hypercubic torus (D ≥1) with even side
lengths Ns, Nτ ≥4 and volume V = ND−1
s
Nτ (for D = 1, Λ = TNτ and V = Nτ). To each oriented
edge e = (x, µ) (µ ∈{1, . . . , D}, with µ = D denoting Euclidean time, written µ = 4 in D = 4) we
assign Uµ(x) ∈SU(N) (N ≥2). The Wilson plaquette action is
SW (U) := β
X
p∈P

1 −1
N Re Tr Up

,
β ≥0,
(1)
where P is the set of unoriented elementary plaquettes (SW ≡0 in D = 1) and Up is the ordered
product of four links around p. For bare quark mass m > 0, the thermal staggered Dirac operator [7]
acts on ℓ2(Λ; CN) by D(U) := mI + Dhop(U), where the skew-Hermitian hopping operator with


STATIC–LIGHT B-MESON AND STRING-BREAKING BOUNDS
3
anti-periodic temporal fermion boundary conditions is
Dhop(U)ψ

(x) := 1
2
D
X
µ=1
ηµ(x)

σ+
µ (x) Uµ(x)ψ(x + ˆµ) −σ−
µ (x) Uµ(x −ˆµ)†ψ(x −ˆµ)

,
(2)
with Kawamoto–Smit phases ηµ(x) := (−1)
∑
ν<µ xν ∈{±1} and anti-periodic temporal boundary
signs σ+
D(x) := −1 if xD = Nτ −1 (and +1 otherwise), σ−
D(x) := −1 if xD = 0 (and +1 otherwise),
and σ±
µ (x) := +1 for µ < D. Because Dhop(U)† = −Dhop(U) and ϵDhop(U)ϵ = −Dhop(U) for
ϵ(x) := (−1)
∑
µ xµ, the nonzero eigenvalues of Dhop(U) come in ±iλ pairs, so det D(U) > 0 for
every U ∈SU(N)|E| and m > 0. Thus the dynamical lattice QCD probability measure
dµQCD(U) := 1
Z e−SW (U)det D(U)
Nf dµH(U)
(3)
is strictly positive for every Nf ∈Z≥0, β ≥0, and m > 0, where dµH(U) is normalized product
Haar measure on SU(N)|E|.
For 0 ≤t ≤Nτ and x ∈Λ, define the forward temporal Wilson line
Pt(x; U) := UD(x) UD(x + ˆD) · · · UD
x + (t −1) ˆD

∈SU(N)
(P0(x; U) := IN),
(4)
the staggered temporal sign ζt(x) := Qt−1
k=0 ηD(x + k ˆD) = ηD(x)t ∈{±1}, and the anti-periodic
crossing sign σap(xD, t) := Qt−1
k=0 σ+
D(x + k ˆD) ∈{±1} (which equals −1 if xD + t ≥Nτ and +1
otherwise for 0 ≤t < Nτ, and −1 for t = Nτ). Under a local gauge transformation Uµ(x) 7→
Ω(x)Uµ(x)Ω(x + ˆµ)†, we have Pt(x; U) 7→Ω(x)Pt(x; U)Ω(x + t ˆD)† and D(U)−1
x+t ˆD,x 7→Ω(x +
t ˆD)D(U)−1
x+t ˆD,xΩ(x)†. Hence the normalized static–light B-meson correlator [6] and its spacetime
average
CB(x, t; U) := ζt(x) σap(xD, t)
N
Re TrCN

Pt(x; U) D(U)−1
x+t ˆD, x

,
CB(t; U) := 1
V
X
x∈Λ
CB(x, t; U)
(5)
are strictly gauge-invariant and Euclidean-time translation-invariant (after ensemble averaging,
E[CB(x, t; U)] = E[CB(t; U)] is independent of x ∈Λ, since temporal translations move the anti-
periodic seam via a diagonal Z2 gauge flip and spatial staggered shifts cancel ζt(x+ ˆν) = (−1)tζt(x)
against the staggered shift phase ξν(x + t ˆD)ξν(x) = (−1)t on even Ns, Nτ).
For D ≥2 and
0 ≤R ≤Ns, let SR(x; U) := QR−1
j=0 U1(x + jˆ1) ∈SU(N) denote the spatial Wilson line from x to
x + Rˆ1. In the 2 × 2 static-quark / B ¯B string-breaking basis [3], the gauge-invariant off-diagonal
static-to-B ¯B transition correlator, the direct two-meson B ¯B correlator, and the quark-exchange
box B ¯B correlator are
MW→B ¯B(x, R, t; U) := 1
N Re TrCN

SR(x; U) Pt(x + Rˆ1; U) D(U)−1
x+Rˆ1+t ˆD, x+t ˆD Pt(x; U)†
,
(6)
Cdir
B ¯B(x, R, t; U) := CB(x, t; U) CB(x + Rˆ1, t; U),
(7)
Cbox
B ¯B(x, R, t; U) := 1
N Re TrCN

Pt(x; U) D(U)−1
x+t ˆD, x+Rˆ1+t ˆD Pt(x + Rˆ1; U)† D(U)−1
x+Rˆ1, x

. (8)
Each of (6)–(8) forms a closed gauge-covariant trace returning to Ω(x) and is strictly invariant
under all local SU(N) gauge transformations.


4
LLUÍS ERIKSSON
For any real distance d ≥0 and mass m > 0, define the purely algebraic Combes–Thomas
envelope
Φ(d, m) :=
inf
0≤α<arcsinh m
e−αd
m −sinh α =







1
m,
dm ≤1,
z−d
∗
m −1
2(z∗−z−1
∗),
dm > 1,
z∗:= dm +
p
d2(m2 + 1) −1
d + 1
> 1.
(9)
For every d ∈1
2Z≥0, Φ(d, m) is purely algebraic in (d, m) (requiring only arithmetic and square
roots), and limd→∞(−1
d ln Φ(d, m)) = arcsinh(m).
Theorem 2.1 (All-Coupling Pointwise Combes–Thomas Ceilings for B-Mesons and String Break-
ing). Let D ≥1, N ≥2, Nf ∈Z≥0, β ≥0, m > 0, and let Λ = TD−1
Ns
× TNτ have even side lengths
Ns, Nτ ≥4. Write d(t) := min(t, Nτ −t) (0 ≤t ≤Nτ) and ds(R) := min(R, Ns −R) (0 ≤R ≤Ns).
Then for every gauge configuration U ∈SU(N)|E| and every x ∈Λ:
(1) Single-propagator Combes–Thomas operator bound: For any x, y ∈Λ and any axis
µ ∈{1, . . . , D} with periodic distance dµ(x, y) := distTNµ(xµ, yµ),


D(U)−1
x,y


op ≤Φ
dµ(x, y), m

.
(10)
(2) Pointwise and ensemble B-meson ceiling:


CB(x, t; U)


 ≤Φ(d(t), m),


EµQCD[CB(t)]


 ≤Φ(d(t), m).
(11)
In particular, whenever EB := lim inft→∞lim infNs,Nτ→∞(−1
t ln |EµQCD[CB(t)]|) exists, EB ≥
arcsinh(m).
(3) Pointwise and ensemble string-breaking ceilings (D ≥2):


MW→B ¯B(x, R, t; U)


 ≤Φ(ds(R), m),
(12)


Cdir
B ¯B(x, R, t; U)


 ≤Φ(d(t), m)2,
(13)


Cbox
B ¯B(x, R, t; U)


 ≤Φ(ds(R), m)2,
(14)
with the identical ceilings holding after taking EµQCD[ · ] at every β ≥0 and Nf ≥0.
Proof. For part (1), fix y ∈Λ, an axis µ ∈{1, . . . , D}, and set ρ(z) := distTNµ(zµ, yµ) ∈[0, Nµ/2].
For α ∈[0, arcsinh m), let (Mαψ)(z) := eαρ(z)ψ(z) and Dα(U) := MαD(U)M−1
α . Hopping terms
with ν̸ = µ commute with Mα and remain skew-Hermitian. Along axis µ, the Hermitian part of
Dα(U) is
1
2
Dα(U) + Dα(U)†
= mI + 1
2
MαDhop,µM−1
α
−M−1
α Dhop,µMα

,
whose off-diagonal edge blocks carry coeﬀicients −1
2ηµ(z)σ+
µ (z) sinh
α(ρ(z + ˆµ)−ρ(z))

on forward
hops z →z + ˆµ and −1
2ηµ(z)σ−
µ (z) sinh
α(ρ(z) −ρ(z −ˆµ))

on backward hops z →z −ˆµ, each of
modulus at most 1
2 sinh α since |ρ(z±ˆµ)−ρ(z)| ≤1. Because each site has two µ-neighbors and every
link is unitary, Cauchy–Schwarz over all µ-edges yields ∥1
2(MαDhop,µM−1
α
−M−1
α Dhop,µMα)∥op ≤
2 · 1
2 sinh α = sinh α, whence Re⟨ψ, Dα(U)ψ⟩≥(m −sinh α)∥ψ∥2
2 and ∥Dα(U)−1∥op ≤(m −
sinh α)−1.
Since D(U)−1
x,y = e−α(ρ(x)−ρ(y))(Dα(U)−1)x,y with ρ(y) = 0 and ρ(x) = dµ(x, y), we
obtain ∥D(U)−1
x,y∥op ≤e−αdµ(x,y)/(m −sinh α). Minimizing over α ∈[0, arcsinh m) yields α∗= 0
when dm ≤1, and when dm > 1 the stationary equation d(m −sinh α) = cosh α rearranges to
(d + 1)z2
∗−2dmz∗−(d −1) = 0 for z∗= eα∗> 1, proving (9) and (10).
For part (2), unitarity of Pt(x; U) ∈SU(N) and | 1
N Re Tr A| ≤∥A∥op give |CB(x, t; U)| ≤
∥Pt(x; U)∥op∥D(U)−1
x+t ˆD,x∥op ≤Φ(d(t), m), and averaging over x and dµQCD preserves the ceiling.
Since −1
t ln Φ(t, m) →arcsinh(m) as t →∞(with t ≤Nτ/2), EB ≥arcsinh(m).


STATIC–LIGHT B-MESON AND STRING-BREAKING BOUNDS
5
For part (3), in (6) all three Wilson lines SR, Pt(x + Rˆ1), Pt(x)† are unitary, so submultiplicativ-
ity and part (1) along µ = 1 give |MW→B ¯B(x, R, t; U)| ≤∥D(U)−1
x+Rˆ1+t ˆD, x+t ˆD∥op ≤Φ(ds(R), m).
Bound (13) follows directly from (7) and part (2), while in (8) submultiplicativity and two appli-
cations of part (1) along µ = 1 yield |Cbox
B ¯B(x, R, t; U)| ≤∥D(U)−1
x+t ˆD, x+Rˆ1+t ˆD∥op∥D(U)−1
x+Rˆ1, x∥op ≤
Φ(ds(R), m)2.
□
3. Exact 1D Universal Static–Light Identity and SU(2)/SU(3) Nf = 2 Solutions
In D = 1 on an even periodic ring Λ = TNτ (Nτ ≥4 even, SW ≡0, η1 ≡1) with anti-periodic
fermion boundary conditions, gauge invariance reduces every gauge-invariant correlator to a single
Haar integral over the Polyakov-loop holonomy W := PNτ (0; U) = U1(0)U1(1) · · · U1(Nτ −1) ∈
SU(N) [4, 9]. Set µ := arcsinh(m) > 0 (so m = sinh µ,
√
m2 + 1 = cosh µ, eµ = m +
√
m2 + 1),
c := cosh(Nτµ), and S := sinh(Nτµ).
For 0 ≤t ≤Nτ −1, CB(t; W) := CB(0, t; U) and the
configuration-wise chiral condensate Σ(W) := 1
N TrCN (D1(W)−1
0,0) depend only on the eigenphases
{eiθa}N
a=1 of W:
det D1(W) = 2−NNτ
N
Y
a=1
2c + 2 cos θa

,
Σ(W) =
S
N cosh µ
N
X
a=1
1
c + cos θa
.
(15)
Theorem 3.1 (Universal 1D Static–Light Identity and Exact Nf = 2 SU(2)/SU(3) Algebraic
Solutions). Let D = 1, Nτ ≥4 even, m > 0, µ := arcsinh(m), c := cosh(Nτµ), and S := sinh(Nτµ).
(1) Universal configuration-wise linear identity (all N ≥2, all Nf ≥0, all W ∈
SU(N)): For every 0 ≤t ≤Nτ −1,
CB(t; W) =







cosh(tµ) Σ(W) −sinh(tµ)
cosh µ ,
t even,
cosh(tµ)
cosh µ
−sinh(tµ) Σ(W),
t odd.
(16)
In particular, for every N ≥2, every Nf ≥0, and every 0 ≤t ≤Nτ −1,
Var
CB(t)

=
(
cosh2(tµ) Var(Σ),
t even,
sinh2(tµ) Var(Σ),
t odd.
(17)
(2) Exact Nf = 2 SU(2) and SU(3) rational closed forms: Writing ZN(c) :=
R
SU(N)
QN
a=1(c+
cos θa)2 dW, we have the exact polynomials
Z2(c) = c4 + 3
2c2 + 1
8,
Pdisc,2(c) := 4c4 −c2 + 1
2,
(18)
Z3(c) = c6 −1
2c4 + c3 + 3
16c2 −3
8c + 1
8,
(19)
Pdisc,3(c) := 2c8 + 4c7 + 2c6 −3c5 −5
8c4 + 1
4c3 + 7
16c2 + 1
8c + 5
64,
(20)
and for N ∈{2, 3} with Nf = 2,
⟨Σ⟩=
S
2N cosh µ
Z′
N(c)
ZN(c),
Var(Σ) =
S2
4N2 cosh2 µ
Pdisc,N(c)
ZN(c)2 ,
(21)
which via (16)–(17) express ⟨CB(t)⟩and Var(CB(t)) in closed algebraic form (with zero
series and zero quadrature).


6
LLUÍS ERIKSSON
(3) Universal thermodynamic saturation (Nf ≥0) and dynamical chiral parity di-
chotomy (Nf ≥1): For every N ≥2, Nf ≥0, fixed t ≥0, and m > 0,
lim
Nτ→∞⟨CB(t)⟩= C(∞)
B
(t; m) := e−tµ
cosh µ = (m +
√
m2 + 1)−t
√
m2 + 1
,
lim
Nτ→∞Var
CB(t)

= 0.
(22)
Moreover, for every N ≥2, every dynamical Nf ≥1, every fixed even Nτ ≥4, and every
0 ≤t ≤Nτ −1, as m →0+,
lim
m→0+⟨CB(t)⟩=
(
1,
t odd,
0,
t even,
lim
m→0+ Var
CB(t)

= 0.
(23)
Proof. For part (1), transform to temporal gauge U1(k) = IN (0 ≤k ≤Nτ−2), U1(Nτ−1) = W, and
diagonalize W = V diag(eiθ1, . . . , eiθN )V †. Then Pt(0; U) = IN and σap(0, t) = 1 for 0 ≤t ≤Nτ −1,
while D1(W) decouples into N scalar Nτ ×Nτ matrices D(a) with (D(a)ψ)k = mψk+ 1
2(ψk+1−ψk−1)
(1 ≤k ≤Nτ −2) and anti-periodic boundary condition ψNτ = −eiθaψ0, ψ−1 = −e−iθaψNτ−1. Let
Gk(θ) := (D(a))−1
k,0 for 0 ≤k ≤Nτ −1 and GNτ (θ) := −eiθG0(θ), so CB(t; W) = 1
N
PN
a=1 Re Gt(θa).
The homogeneous recurrence 1
2(Gk+1 −Gk−1)+ mGk = 0 (1 ≤k ≤Nτ −1) has roots e−µ and −eµ,
so
Gk(θ) = A(θ) e−kµ + B(θ) (−1)kekµ
(0 ≤k ≤Nτ).
Using Nτ even, the anti-periodic condition GNτ = −eiθG0 gives (e−Nτµ +eiθ)A+(eNτµ +eiθ)B = 0.
The k = 0 source equation mG0 + 1
2(G1 + e−iθGNτ−1) = 1 simplifies via m = 1
2(eµ −e−µ) and
Nτ −1 odd to
1
2
h
(eµ + e−iθe−(Nτ−1)µ)A −(e−µ + e−iθe(Nτ−1)µ)B
i
= 1,
whose unique solution is
Gk(θ) = (eNτµ + eiθ)e−kµ −(−1)k(e−Nτµ + eiθ)ekµ
2 cosh µ (c + cos θ)
.
(24)
In particular, at k = 0 we recover G0(θ) =
S
cosh µ (c+cos θ), proving the Σ(W) formula in (15) (and
det D1(W) follows from
∂
∂m ln det D1(W) = NNτΣ(W) plus large-m normalization). Taking the
real part of (24):
• For even t, Re Gt(θ) = sinh((Nτ−t)µ)−cos θ sinh(tµ)
cosh µ (c+cos θ)
= S cosh(tµ)−(c+cos θ) sinh(tµ)
cosh µ (c+cos θ)
= cosh(tµ)G0(θ)−
sinh(tµ)
cosh µ .
• For odd t, Re Gt(θ) =
cosh((Nτ−t)µ)+cos θ cosh(tµ)
cosh µ (c+cos θ)
=
(c+cos θ) cosh(tµ)−S sinh(tµ)
cosh µ (c+cos θ)
=
cosh(tµ)
cosh µ
−
sinh(tµ)G0(θ).
Averaging over a = 1, . . . , N proves (16), and taking the variance immediately yields (17).
For part (2), for Nf = 2 the measure weight is proportional to w(W) := QN
a=1(c + cos θa)2.
Expanding w(W) in characters of SU(2) and SU(3) (via Weyl integration over θ1, . . . , θN) yields
the exact polynomials Z2(c) and Z3(c) in (18)–(19). Differentiating ZN(c) with respect to c gives
Z′
N(c)
ZN(c) = 2

PN
a=1(c + cos θa)−1
, proving the ⟨Σ⟩identity in (21). Differentiating a second time
yields
Z′′
N(c)
ZN(c) −
Z′
N(c)
ZN(c)
2
= 4 Var
 N
X
a=1
1
c + cos θa
!
−2
* N
X
a=1
1
(c + cos θa)2
+
.
Crucially, because Nf = 2, the double pole (c + cos θa)−2 cancels the factor (c + cos θa)2 in w(W),
so JN(c) :=
R
SU(N) w(W) PN
a=1(c + cos θa)−2 dW is itself an exact polynomial: J2(c) = 2c2 + 1
2
and J3(c) = 3c4 + c2 −c + 11
16. Consequently, 4 Var(P
a(c + cos θa)−1) = Pdisc,N(c)/ZN(c)2 where


STATIC–LIGHT B-MESON AND STRING-BREAKING BOUNDS
7
Pdisc,N(c) := ZN(c)Z′′
N(c) −Z′
N(c)2 + 2ZN(c)JN(c), which simplifies directly to (18) and (20) (with
four-degree leading cancellation deg Pdisc,N = 4N −4 vs. deg(Z2
N) = 4N).
For part (3), for any W ∈SU(N) we have c −1 ≤c + cos θa ≤c + 1, so by (15),
S
(c + 1) cosh µ ≤Σ(W) ≤
S
(c −1) cosh µ.
As Nτ →∞at fixed m > 0, S/(c ± 1) = 1 + O(e−Nτµ), so Σ(W) =
1
cosh µ + O(e−Nτµ) uniformly in
W. Substituting into (16) gives CB(t; W) = cosh(tµ)−sinh(tµ)
cosh µ
+ O(e−(Nτ−t)µ) =
e−tµ
cosh µ + O(e−(Nτ−t)µ)
for both even and odd t uniformly in W, proving (22). Finally, as m →0+ at fixed even Nτ ≥4 and
Nf ≥1, we have µ = m + O(m3), S = Nτm + O(m3), c = 1 + 1
2N2
τ m2 + O(m4), and ZN,Nf (1) :=
R
SU(N)
QN
a=1(1 + cos θa)Nf dW > 0. Because Nf ≥1, each pole (c + cos θa)−1 in wNf (W)Σ(W) is
canceled by one factor of (c+cos θa)Nf , so
R
wNf (W) P
a(c+cos θa)−1 dW stays uniformly bounded
as c →1+ and ⟨Σ⟩= O(S) = O(m) →0. Likewise, for Nf ≥2 the double pole (c + cos θa)−2 is
completely canceled, giving ⟨Σ2⟩= O(S2) = O(m2) →0, while for Nf = 1 the remaining single
pole satisfies
R 2π
0 (c + cos θ)−1 dθ = 2π/
√
c2 −1 = O(m−1), so ⟨Σ2⟩= O(S2m−1) = O(m) →0
(and hence Var(Σ) →0 for every Nf ≥1). Substituting ⟨Σ⟩→0, Var(Σ) →0, cosh(tµ) →1,
sinh(tµ) →0, and cosh µ →1 into (16)–(17) yields (23). (By contrast, in the quenched Nf = 0
theory with N ≥3, the uncanceled single pole at θa = π yields a nonzero m →0+ limit for ⟨Σ⟩.)
□
4. Exponentially Distance-Decaying 4D Bakry–Émery Concentration
Let Λ = T3
Ns × TNτ be a 4D periodic torus with even side lengths Ns, Nτ ≥4 (V = N3
s Nτ,
|E| = 4V ). Equip SU(N)|E| with the bi-invariant Hilbert–Schmidt Riemannian metric ⟨η, ξ⟩HS =
P
e∈E Tr(η†
eξe) (ηe ∈su(N)), for which RicHS = N
2 I. Writing γ := β/N2 ≥0, define the Bakry–
Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(25)
For 0 ≤t ≤Nτ/2 and bare quark mass m > 0, define the distance-dependent squared gradient
prefactor and improvement gain over the uniform-in-t baseline evaluated at t = 0, B(0, m) =
3
2m4 :
B(t, m) := 1
2Φ
 t
2, m
4
+
 
t Φ(t, m) + Φ
max(t −1, 0)
2
, m
2!2
,
Gain(t, m) := B(0, m)
B(t, m) .
(26)
Theorem 4.1 (Exponentially Distance-Decaying 4D Bakry–Émery Concentration for CB(t)). As-
sume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ∈Z≥0, γ = β/N2 ≥0, m > 0).
Then µQCD satisfies the logarithmic Sobolev inequality LSI(κQCD), and for every 0 ≤t ≤Nτ/2,
every U ∈SU(N)|E|, and every u > 0:
(1) Two-sided Combes–Thomas Hilbert–Schmidt gradient ceiling:


∇HSCB(t; U)


2
HS ≤B(t, m)
NV
.
(27)
(2) Volume-independent variance ceiling and Herbst sub-Gaussian concentration:
Setting cB(t, m) :=
κQCD
2B(t,m),
NV VarµQCD
CB(t)

≤B(t, m)
κQCD
,
(28)
µQCD


CB(t) −EµQCD[CB(t)]


 ≥u

≤2 exp
−cB(t, m) NV u2
.
(29)


8
LLUÍS ERIKSSON
In particular, as t increases with t ≤Nτ/2, B(t, m) decays exponentially at rate 2 arcsinh(m)
(up to polynomial factors in t), yielding exponential sharpening of both the variance ceiling
and the Herbst concentration rate over B(0, m) =
3
2m4 .
Proof. We first verify LSI(κQCD) via the Bakry–Émery criterion [1, 2] on the compact manifold
SU(N)|E| (RicHS = N
2 I). For SW (U) = N2γ P
p∈P(1−1
N Re Tr Up) on Ns, Nτ ≥4, no plaquette re-
peats an edge; differentiating along Ue(s) = esηeUe gives U ′′
p (0) = (P4
j=1 ˜η2
j +2 P
1≤j<k≤4 ˜ηj ˜ηk)Up(0)
where each ˜ηj ∈su(N) is unitarily conjugate to ±ηej. By Cauchy–Schwarz and unitarity of Up,
| Re Tr(˜ηj ˜ηkUp)| ≤∥˜ηj∥HS∥˜ηk∥HS, so | d2
ds2 Re Tr Up|s=0| ≤(P4
j=1 ∥ηej∥HS)2 ≤4 P
e∈p ∥ηe∥2
HS. Since
each edge in 4D belongs to exactly 6 elementary plaquettes, | HessHS SW (η, η)| ≤Nγ · 6 · 4∥η∥2
HS =
24γN∥η∥2
HS.
For the fermion action SF (U) := −Nf ln det D(U), write D′ :=
d
dsD(U(s))|s=0
and D′′ :=
d2
ds2 D(U(s))|s=0. Since D(U) = mI + Dhop(U) is linear in each link, each oriented
edge e = (x, µ) contributes a 2 × 2 site block of D′ with
1
2 weight and skew-Hermitian cou-
pling, giving ∥D′∥2
HS = 1
4
P
e(∥ηe∥2
HS + ∥η†
e∥2
HS) = 1
2∥η∥2
HS. Similarly, each edge block of D′′ is
1
2ηµ(x)σ+
µ (x)

0
η2
eUe
−U†
e (η†
e)2
0

, whose trace norm is 1
2(∥η2
e∥1 + ∥η2
e∥1) = ∥ηe∥2
HS, so ∥D′′∥1 ≤∥η∥2
HS.
Setting H := D†D = m2I −D2
hop ⪰m2I and G−:= DhopH−1, we have ∥D−1∥op ≤m−1,
∥G−∥op ≤supλ≥0
λ
m2+λ2 =
1
2m, and Tr(mH−1D′′) = 0 (because H−1 commutes with the even/odd
parity ϵ whereas D′′ anticommutes with ϵ). Therefore


HessHS SF (η, η)


 = Nf


Tr(D−1D′D−1D′) −Tr(D−1D′′)


 = Nf


Tr(D−1D′D−1D′) + Tr(G−D′′)


≤Nf
∥D′∥2
HS
m2
+ ∥D′′∥1
2m

≤Nf
m + 1
2m2 ∥η∥2
HS.
Combining RicHS + HessHS(SW + SF ) ⪰κQCDI establishes LSI(κQCD) whenever κQCD > 0.
For part (1), fix 0 ≤t ≤Nτ/2 and define the unitary operator (Ptψ)(x) := ζt(x)σap(x4, t) Pt(x; U) ψ(x+
tˆ4) on ℓ2(Λ; CN), so that CB(t; U) =
1
NV Re Tr(PtD(U)−1). Set M := D(U)−1PtD(U)−1, and let
Qs (s ∈TNτ ) be the orthogonal projection onto time slice {z ∈Λ : z4 = s}. We first prove the
two-sided Combes–Thomas slice-block bounds
∥QsMQs∥op ≤Φ
 t
2, m
2
,
max
∥Qs+1MQs∥op, ∥QsMQs+1∥op

≤Φ
max(t −1, 0)
2
, m
2
.
(30)
For fixed s ∈TNτ , set ρs(z) := distTNτ (z4, s) and (Mαψ)(z) := eαρs(z)ψ(z) for any α ∈[0, arcsinh m).
Factoring M as
M = Mα
M−1
α D(U)−1Mα
M−1
α PtM−1
α
MαD(U)−1M−1
α

Mα = Mα D−α(U)−1 M−1
α PtM−1
α

Dα(U)−1 Mα,
the proof of Theorem 2.1(1) gives ∥D±α(U)−1∥op ≤(m−sinh α)−1. Because Pt maps slice y4 +t to
slice y4 unitarily, M−1
α PtM−1
α
multiplies each (y, y+tˆ4) block by e−α(ρs(y)+ρs(y+tˆ4)). By the triangle
inequality on TNτ and 0 ≤t ≤Nτ/2, ρs(y) + ρs(y + tˆ4) ≥distTNτ (y4, y4 + t) = t for every y ∈Λ,
so ∥M−1
α PtM−1
α ∥op ≤e−αt. Since ρs ≡0 on slice s and ρs ≡1 on slice s + 1, we have ∥QsMα∥op =
∥MαQs∥op = 1 and ∥Qs+1Mα∥op = ∥MαQs+1∥op = eα. Thus ∥QsMQs∥op ≤e−αt/(m −sinh α)2 =
(e−α(t/2)/(m−sinh α))2, and optimizing over α ∈[0, arcsinh m) yields the first inequality of (30). For
Qs+1MQs and QsMQs+1, when t ≥1 we obtain eαe−αt/(m−sinh α)2 = (e−α(t−1)/2/(m−sinh α))2,
optimizing to Φ((t−1)/2, m)2; when t = 0, the direct bound ∥M∥op ≤∥D−1∥2
op ≤m−2 = Φ(0, m)2
closes (30).
We now bound the spatial and temporal components of ∇HSCB(t; U) separately. For any spatial
link e = (x, µ) (µ ∈{1, 2, 3}, x4 = s), Pt is independent of Ue, so differentiating D(U)−1 along


STATIC–LIGHT B-MESON AND STRING-BREAKING BOUNDS
9
Ue(τ) = eτηeUe (ηe ∈su(N)) yields
deCB(t)[ηe] = −ηµ(x)
2NV Re TrCN

ηe
Uµ(x)Mx+ˆµ,x + Mx,x+ˆµUµ(x)†
,
whence ∥∇eCB(t)∥HS ≤
1
2NV (∥Mx+ˆµ,x∥HS+∥Mx,x+ˆµ∥HS) and ∥∇eCB(t)∥2
HS ≤
1
2N2V 2 (∥Mx+ˆµ,x∥2
HS+
∥Mx,x+ˆµ∥2
HS). Because Ns ≥4, the six nearest-neighbor offsets ±ˆ1, ±ˆ2, ±ˆ3 on slice s are pairwise
distinct, so the blocks {Mx+ˆµ,x, Mx,x+ˆµ : µ ∈{1, 2, 3}, x4 = s} occupy pairwise disjoint sub-blocks
of the NN 3
s × NN 3
s slice operator QsMQs.
Therefore, summing over all 3V spatial links and
using (30) gives
3
X
µ=1
X
x∈Λ


∇(x,µ)CB(t)


2
HS ≤
1
2N2V 2
Nτ−1
X
s=0
∥QsMQs∥2
HS ≤
1
2N2V 2
Nτ−1
X
s=0
NN 3
s ∥QsMQs∥2
op ≤
1
2NV Φ
 t
2, m
4
.
(31)
For each temporal link e = (x, 4) (x4 = s), ∇eCB(t) = ∇line
e
CB(t)+∇prop
e
CB(t). In the Wilson-line
derivative ∇line
e
, the link U4(x) appears once in each of the t temporal Wilson lines Pt(x−kˆ4; U) (0 ≤
k ≤t−1), each contributing a unitary-conjugated block of D(U)−1
x+(t−k)ˆ4, x−kˆ4 with Hilbert–Schmidt
norm at most
√
N
NV Φ(t, m) =
1
V
√
N Φ(t, m) by Theorem 2.1(1). Thus ∥∇line
(x,4)CB(t)∥HS ≤t Φ(t,m)
V
√
N ,
giving (P
x∈Λ ∥∇line
(x,4)∥2
HS)1/2 ≤
t Φ(t,m)
√
NV .
In the resolvent derivative ∇prop
e
, ∥∇prop
(x,4)CB(t)∥HS ≤
1
2NV (∥Mx+ˆ4,x∥HS+∥Mx,x+ˆ4∥HS). By Minkowski’s inequality on ℓ2(Λ) together with P
x:x4=s ∥Mx+ˆ4,x∥2
HS ≤
∥Qs+1MQs∥2
HS ≤NN 3
s ∥Qs+1MQs∥2
op (and symmetrically for QsMQs+1) and (30),
 X
x∈Λ


∇prop
(x,4)CB(t)


2
HS
!1/2
≤
1
2NV
√
NV Φ

max(t−1,0)
2
, m
2
+
√
NV Φ

max(t−1,0)
2
, m
2
=
1
√
NV
Φ

max(t−1,0)
2
, m
2
.
Applying Minkowski’s inequality to ∇(x,4) = ∇line
(x,4) + ∇prop
(x,4), squaring, and adding (31) proves (27).
Part (2) follows immediately from (27) by the Poincaré inequality VarµQCD(f) ≤κ−1
QCDE[∥∇HSf∥2
HS]
and Herbst’s sub-Gaussian concentration inequality under LSI(κQCD) [2].
□
5. Certified 140-Digit Benchmarks and Visual Diagnostics
Tables 1–3 report all 24 certified benchmark rows computed in purely algebraic 140-digit interval
arithmetic (mp.mp.dps = mp.iv.dps = 140, zero black-box special functions, zero quadrature) with
exact outward rounding via integer divmod from 1012-scaled (Tables 1–2) and 1018-scaled (Table 3)
integer bounds. Table 1 illustrates the 1D SU(3) Nf = 2 static–light correlator across light and
heavy masses, even and odd separations t, and ring lengths Nτ = 4, 6, confirming the all-coupling
Combes–Thomas ceiling |⟨CB(t)⟩| ≤Φ(d(t), m) and showing how odd-t correlators approach 1 while
even-t correlators bend down toward 0 as m →0+. Table 2 contrasts SU(2) vs. SU(3), demonstrates
the m = 1/100 chiral saturation ⟨CB(1)⟩∈[0.999675, 0.999676] with variance < 10−6, and shows
rapid Nτ →∞convergence to C(∞)
B
(t; m) = e−tµ/ cosh µ (at m = 1/2, Nτ = 10, t = 3, finite-
volume ⟨CB(3)⟩≈0.211307 already agrees with C(∞)
B
≈0.211146 to 0.08%).
Table 3 certifies
the 4D Bakry–Émery variance ceilings, Herbst rates cB(t, m), and exponential improvement factor
Gain(t, m) = B(0, m)/B(t, m) at γ = 1/100, demonstrating the brief t = 2 dip (Gain ≈0.415)
followed by certified gains exceeding 1.030×104 at (m, t) = (3, 6) and 1.496×105 at (m, t) = (4, 6).


10
LLUÍS ERIKSSON
Table 1. Certified 140-digit purely algebraic 1D SU(3) Nf = 2 static–light B-
meson correlator ⟨CB(t)⟩, variance Var(CB(t)), Combes–Thomas ceiling Φ(d(t), m)
(d(t) = min(t, Nτ −t)), and thermodynamic limit C(∞)
B
(t; m) = e−tµ/ cosh µ (Theo-
rems 2.1 and 3.1).
m
Nτ
t
⟨CB(t)⟩interval
Var(CB(t)) interval
Φ(d(t), m) interval
C(∞)
B
(t; m) interval
1/10
4
1
[0.968272, 0.968273]
[0.000099, 0.000100]
[9.999999, 10.000001]
[0.900496, 0.900497]
1/10
4
2
[0.123616, 0.123617]
[0.010307, 0.010308]
[9.999999, 10.000001]
[0.814937, 0.814938]
1/2
4
1
[0.570714, 0.570715]
[0.001393, 0.001394]
[2.000000, 2.000000]
[0.552786, 0.552787]
1/2
4
2
[0.287855, 0.287856]
[0.012537, 0.012538]
[2.000000, 2.000000]
[0.341640, 0.341641]
1/2
4
3
[0.282858, 0.282859]
[0.022289, 0.022290]
[2.000000, 2.000000]
[0.211145, 0.211146]
1
4
2
[0.118651, 0.118652]
[0.000969, 0.000970]
[0.760129, 0.760130]
[0.121320, 0.121321]
1/2
6
1
[0.554949, 0.554950]
[0.000168, 0.000169]
[2.000000, 2.000000]
[0.552786, 0.552787]
1/2
6
2
[0.335152, 0.335153]
[0.001517, 0.001518]
[2.000000, 2.000000]
[0.341640, 0.341641]
1/2
6
3
[0.219796, 0.219797]
[0.002697, 0.002698]
[1.823595, 1.823596]
[0.211145, 0.211146]
1/2
6
4
[0.115355, 0.115356]
[0.008260, 0.008261]
[2.000000, 2.000000]
[0.130495, 0.130496]
Table 2. Certified 140-digit 1D SU(2) vs. SU(3) Nf = 2 comparison, chiral odd-t
saturation (m = 1/100), and large-Nτ / heavy-quark saturation to C(∞)
B
(t; m) (The-
orem 3.1).
N
m
Nτ
t
⟨CB(t)⟩interval
Var(CB(t)) interval
Φ(d(t), m) interval
C(∞)
B
(t; m) interval
2
1/10
4
1
[0.973907, 0.973908]
[0.000047, 0.000048]
[9.999999, 10.000001]
[0.900496, 0.900497]
2
1/2
4
2
[0.214682, 0.214683]
[0.026213, 0.026214]
[2.000000, 2.000000]
[0.341640, 0.341641]
2
1/2
6
3
[0.238416, 0.238417]
[0.009373, 0.009374]
[1.823595, 1.823596]
[0.211145, 0.211146]
3
1/100
4
1
[0.999675, 0.999676]
[0.000000, 0.000001]
[99.999999, 100.000001]
[0.990000, 0.990001]
3
1/2
10
3
[0.211307, 0.211308]
[0.000048, 0.000049]
[1.823595, 1.823596]
[0.211145, 0.211146]
3
2
6
3
[0.005884, 0.005885]
[0.000001, 0.000002]
[0.054807, 0.054808]
[0.005883, 0.005884]
Table 3. Certified 4D Bakry–Émery exponentially distance-decaying bounds for
CB(t) at γ = 1/100 (0 ≤t ≤Nτ/2, Theorem 4.1).
Arrows indicate rigorous
outward rounding (↓: certified lower bound; ↑: certified upper bound). At t = 0,
Gain(0, m) = 1 exactly.
N
Nf
m
t
κQCD (↓)
B(t, m) (↑)
NV Var(CB(t)) (↑)
cB(t, m) (↓)
Gain(t, m) (↓)
3
0
3
0
0.780000
1.852 × 10−2
2.375 × 10−2
2.105 × 101
9.999 × 10−1
3
0
3
2
0.780000
4.459 × 10−2
5.716 × 10−2
8.747 × 100
4.153 × 10−1
3
0
3
4
0.780000
5.149 × 10−4
6.602 × 10−4
7.574 × 102
3.596 × 101
3
0
3
6
0.780000
1.797 × 10−6
2.303 × 10−6
2.171 × 105
1.030 × 104
3
2
3
4
0.335555
5.149 × 10−4
1.535 × 10−3
3.258 × 102
3.596 × 101
3
2
3
6
0.335555
1.797 × 10−6
5.353 × 10−6
9.340 × 104
1.030 × 104
3
2
4
6
0.467500
3.916 × 10−8
8.376 × 10−8
5.969 × 106
1.496 × 105
4
2
3
6
0.595555
1.797 × 10−6
3.016 × 10−6
1.657 × 105
1.030 × 104
6. Verification, Cross-Checks, and Scope Boundaries
(1) Purely algebraic 140-digit certification: certify_heavy_light.py evaluates all 24
rows in Tables 1–3 using true 140-digit mpmath.iv interval arithmetic (mp.mp.dps = mp.iv.dps
= 140), employing exclusively arithmetic and interval square roots via eµ = m +
√
m2 + 1
(zero black-box special functions, zero quadrature, and exact integer divmod outward round-
ing from exact Fraction and 1012/1018-scaled integer bounds).
(2) Independent pytest cross-checks (4/4 passing): test_heavy_light.py independently
verifies: (i) exact gauge invariance and pointwise Theorem 2.1 Combes–Thomas ceilings
for CB, MW→B ¯B, Cdir
B ¯B, and Cbox
B ¯B on random 4D SU(3) lattices; (ii) 25,000-sample Haar
SU(3) importance-sampling Monte Carlo cross-check of Theorem 3.1 for both ⟨CB(t)⟩and
Var(CB(t)); (iii) central finite-difference verification (to < 10−8) of the full 4D SU(3) Rie-
mannian gradient of CB(t) and direct confirmation of Theorem 4.1’s ceiling ∥∇HSCB(t)∥2
HS ≤


STATIC–LIGHT B-MESON AND STRING-BREAKING BOUNDS
11
m
⟨CB(t)⟩
0
0.3
0.6
0.9
1.2
1.5
0.0
0.2
0.4
0.6
0.8
1.0
t = 1 (Nτ = 6)
t = 2 (Nτ = 6)
t = 3 (Nτ = 6)
C(∞)
B
(t; m)
(a) 1D SU(3) Nf = 2 (Nτ = 6)
t
log10 Gain(t, m)
0
1
2
3
4
5
6
7
8
−1
1
3
5
7
9
m = 4
m = 3
m = 2
Gain = 1
(b) 4D gain log10 Gain(t, m)
Figure 1. Exact diagnostics from Theorems 3.1 and 4.1. (a) 1D SU(3) Nf = 2
static–light correlator ⟨CB(t)⟩at Nτ = 6 (solid) vs. C(∞)
B
(t; m) = e−tµ/ cosh µ
(dashed), displaying the exact odd-t →1 vs. even-t →0 chiral parity dichotomy
as m →0+ and rapid saturation for m ≳0.5.
(b) Exponential improvement
log10 Gain(t, m) = log10(B(0, m)/B(t, m)) of the two-sided Combes–Thomas 4D
Bakry–Émery bound (26) over B(0, m) =
3
2m4 : after a mild t = 1, 2 dip caused by
differentiating Pt, the gain exceeds 104× at (m, t) = (3, 6) and 1.49 × 105× at
(m, t) = (4, 6).
B(t, m)/(NV ); and (iv) independent 100-digit recomputation of all 24 JSON rows using
mp.asinh, mp.cosh, and mp.sinh.
(3) Standalone zero-axiom Lean 4.36.0 scope: The standalone file HeavyLightCerts.lean
passes lean (-DwarningAsError=true) with zero imports, zero warnings, zero sorry, and
zero axioms across 4 theorems proved strictly by rfl. As stated in the Abstract and In-
troduction, the Lean 4 kernel formally certifies the 24 exported discrete inequalities and
exact rational Bakry–Émery inequalities (matching Tables 1–3), while the analytical proofs
of Theorems 2.1–4.1 are carried out on paper.
(4) Physical scope boundaries: Theorem 2.1 holds at all couplings β ≥0 and all Nf ≥0,
but gives upper envelopes rather than lower bounds on string-breaking mixing. Theorem 3.1
is exact in 1D (where SW ≡0) and provides algebraic finite-volume benchmarks rather than
4D dynamics. Theorem 4.1 requires κQCD > 0 (i.e., m+1
m2 < 3( 1
2 −24γ) at N = 3, Nf = 2,
which requires γ < 1/48 and e.g. m > 1.942 at γ = 1/100), lying in the strong-coupling
heavy-quark regime rather than the 4D continuum scaling window; however, the two-sided
Combes–Thomas gradient ceiling (27) itself holds pointwise for every U ∈SU(N)|E| at
every β ≥0.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Gunnar S. Bali, Hartmut Neff, Thomas Düssel, Thomas Lippert, and Klaus Schilling, Observation of string
breaking in QCD, Physical Review D 71 (2005), no. 11, 114513.
4. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Physics Letters B 212
(1988), no. 1, 83–87.
5. Jean-Michel Combes and Lawrence Thomas, Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger
operators, Communications in Mathematical Physics 34 (1973), no. 4, 251–270.


12
LLUÍS ERIKSSON
6. Estia Eichten and Brian Hill, An effective field theory for the calculation of matrix elements involving heavy
quarks, Physics Letters B 234 (1990), no. 4, 511–516.
7. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
8. István Montvay and Gernot Münster, Quantum fields on a lattice, Cambridge University Press, 1994.
9. Lorenzo Ravagli and Jacobus J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Physical
Review D 76 (2007), no. 5, 054506.
10. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: eriksson.lluis@gmail.com
URL: https://airr.science/papers/ARR-2026-357FQBW32E8EWR2G/
