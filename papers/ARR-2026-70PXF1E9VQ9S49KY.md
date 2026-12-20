# Exact Linear Single-Trace Bootstrap, Gribov-Free Correlated-Gaussian Free-Energy Bounds, and Certified Two-Sided Enclosures for Four-Dimensional Pure SU(2) Wilson Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/](https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/ARR-2026-70PXF1E9VQ9S49KY-v1.pdf](https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/ARR-2026-70PXF1E9VQ9S49KY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-70PXF1E9VQ9S49KY` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** SU(2) lattice gauge theory, four-dimensional Wilson Yang-Mills theory, Makeenko-Migdal Schwinger-Dyson bootstrap, Sum-of-Squares dual semidefinite programming, quaternionic staple-Bessel Pick concavity, temporal-axial correlated-Gaussian variational bound, concentric-shell Haar pullback, reflection positivity, zero-float interval certification, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.65/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202670pxf1e9vq9s49ky.v1](https://n2t.net/ark:/77985/a1arr202670pxf1e9vq9s49ky.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Linear Single-Trace Bootstrap, Gribov-Free Correlated-Gaussian Free-Energy Bounds, and Certified Two-Sided Enclosures for Four-Dimensional Pure SU(2) Wilson Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-70PXF1E9VQ9S49KY (v1). https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/

```bibtex
@article{arr_2026_70pxf1e9vq9s49ky,
  author  = {Lluis Eriksson},
  title   = {{Exact Linear Single-Trace Bootstrap, Gribov-Free Correlated-Gaussian Free-Energy Bounds, and Certified Two-Sided Enclosures for Four-Dimensional Pure SU(2) Wilson Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-70PXF1E9VQ9S49KY (v1)},
  url     = {https://airr.science/papers/ARR-2026-70PXF1E9VQ9S49KY/},
}
```

## Abstract

We establish a fully non-perturbative, Monte-Carlo-free framework of certified two-sided enclosures for the plaquette expectation u_1(beta) = E[(1/2) Tr U_P] and free-energy density f(beta) = lim_{L->inf} (1/(6 L^4)) ln Z_L(beta) of four-dimensional pure SU(2) Wilson lattice gauge theory (gamma = 0) across 26 rational couplings beta in [1/10, 20]. Our framework unifies three components: (1) Zero-float Level-10 linear SDP bootstrap with quaternionic Pick cuts: exploiting the pointwise single-trace closure of the SU(2) Makeenko-Migdal hierarchy via the Mandelstam/Fricke-Vogt identity (for which we also record an explicit pointwise obstruction for every SU(N), N >= 3), we combine all 6 exact length-<=6 Schwinger-Dyson equations, 37 exact standard-torus Path-Gram, Site- and Link-Reflection-Positivity, and Scalar Closed-Loop PSD matrices (267 canonical loops up to length 10, valid unconditionally on every standard even periodic torus Z^4_L with L >= 12), and an exact linear tangent and chordal cut family from the Pick/Stieltjes concavity of the quaternionic staple-Bessel map phi_beta(x) = sqrt(x) I_2(beta sqrt(x))/I_1(beta sqrt(x)) = sum_{n>=1} 2 beta x / (beta^2 x + j_{1,n}^2). Lifting Wedderburn-reduced duals back to the original matrices yields explicit rational Sum-of-Squares dual certificates verified in zero-float 50-digit interval arithmetic (mpmath.iv) with zero solver trust, giving u_{1,L}(10) <= 0.930376 and u_{1,L}(20) <= 0.964783 uniformly for all even L >= 12. (2) Non-perturbative free-energy lower bounds reaching the exact 1-loop constant: a transfer-matrix Rayleigh-quotient dimensional induction gives f_{d,L}(beta) >= ln c_0(beta) for all d >= 2, L >= 2, beta > 0, and G = SU(N), while at weak coupling an exact temporal-axial forest-gauge correlated-Gaussian variational bound with an exact concentric-shell Haar pullback on su(2) = R^3 and explicit grid-free O(a^6) Wick-Minkowski spatial plaquette bounds proves f(beta) >= beta - (3/4) ln beta + C_{1-loop}(Z^4, SU(2)) - (7/24) beta^{-1/3} - O(beta^{-2/3}) with certified C_{1-loop} in [-1.113055, -1.112594] and f(20) >= 16.489691. (3) Coupled thermodynamic convexity-monotonicity closure via Griffiths' lemma (without assuming differentiability of f) elevates the unconditional Rayleigh-convexity plaquette floor to u_1(10) in [0.768550, 0.930376] and u_1(20) in [0.883000, 0.964783]. The algebraic, combinatorial, and SOS-soundness backbone is machine-checked in standalone Init-only Lean 4.36.0 (27/27 theorems, 0 sorry, 0 Classical.choice), and all 26 couplings are verified by an AST-audited zero-float certifier (PASS_ZERO_FLOAT, 7/7 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-70PXF1E9VQ9S49KY v1 [Mathematical physics] 13 Dec 2026

Exact Linear Single-Trace Bootstrap, Gribov-Free
Correlated-Gaussian
Free-Energy Bounds, and Certified Two-Sided
Enclosures for
Four-Dimensional Pure SU(2) Wilson Yang–Mills Theory
Lluı́s Eriksson
Independent Research Laboratory, Eriksson Lab
https://airr.science

December 9, 2026
Abstract
We establish a fully non-perturbative, Monte-Carlo-free framework of certified two-sided
enclosures for the plaquette expectation u1 (β) = E[ 12 Tr UP ] and free-energy density f (β) =
limL→∞ 6L1 4 ln ZL (β) of four-dimensional pure SU(2) Wilson lattice gauge theory (γ = 0) across
the coupling axis β ∈ (0, 20]. Our framework unifies three components:
1. Zero-Float Level-10 Linear SDP Bootstrap with Quaternionic Pick Cuts (Theorems 1.1,
1.2, and 1.3): Exploiting the pointwise single-trace closure of the SU(2) Makeenko–Migdal
hierarchy via the classical Mandelstam/Fricke–Vogt identity (for which we also record an
explicit pointwise obstruction for every SU(N ), N ≥ 3), we combine all 6 exact length-≤ 6
Schwinger–Dyson equations, 37 exact standard-torus Path-Gram, Site- and Link-ReflectionPositivity, and Scalar Closed-Loop PSD matrices (up to loop length 10, valid unconditionally
on every standard even periodic torus Z4L with L ≥ 12), and an exact linear tangent and
chordal cut family
concavity of the quaternionic staple-Bessel
P∞
√ derived
√ from the
√ Pick/Stieltjes
2βx
map ϕβ (x) = x I2 (β x)/I1 (β x) = n=1 β 2 x+j
. Lifting Wedderburn-reduced dual
2
1,n

solutions back to the original rational matrices yields explicit rational Sum-of-Squares (SOS)
dual certificates verified in zero-float 50-digit interval arithmetic (mpmath.iv) with zero solver
trust. At weak coupling, these rigorous upper bounds enclose benchmark 4D SU(2) Monte
Carlo values within 0.85% at β = 10 (u1 (10) ≤ 0.930376 vs. 0.9225) and 0.28% at β = 20
(u1 (20) ≤ 0.964783 vs. 0.9621), and at strong coupling within 0.0006 at β = 0.1 and 0.035 at
β = 0.5.
2. Non-Perturbative Free-Energy Lower Bounds Reaching the Exact 1-Loop Constant
(Theorems 1.4 and 1.5): At strong and intermediate coupling, a five-line Rayleighquotient dimensional induction on the positive gauge-invariant transfer matrix Td (β) =
per
Kd (β)1/2 Md−1 (β)Kd (β)1/2 proves fd,L
(β) ≥ ln c0 (β) for all d ≥ 2, L ≥ 2, β > 0, and
G = SU(N ) (ln(2I1 (β)/β) for SU(2), matching MC to 3 × 10−4 at β = 0.5). At weak
coupling, combining exact temporal-axial forest-gauge fixing (zero Jacobian, zero Gribov
copies), an exact concentric-shell Haar pullback on su(2) ∼
= R3 , universal compact-Lie-group
Rauch 1-Lipschitz and commutator geodesic bounds dG (eX eY , eX+Y ) ≤ 21 ∥[X, Y ]∥, and an
explicit grid-free O(a6 ) Wick-contraction spatial plaquette lower bound, we prove without
renormalization group or Monte Carlo that for 4D pure SU(2),
7 −1/3
f (β) ≥ β − 34 ln β + C1-loop (Z4 , SU(2)) − 24
β
− O(β −2/3 ),

with certified constant C1-loop (Z4 , SU(2)) = 14 ln π2 − 12 I4D ∈ [−1.113055, −1.112594], giving
f (20) ≥ 16.48969 (within 0.93% of MC 16.645).
3. Coupled Thermodynamic Convexity–Monotonicity Closure (Theorem 1.6): Because our Level10 single-β SDP admits a disordered Z2 pseudo-solution of the plaquette Schwinger–Dyson

1


equation and stalls near 0 for single-β plaquette lower bounds, coupling our certified SDP upper
′
′
bounds with our certified free-energy lower bounds through convexity (f−
(β) ≤ u1 (β) ≤ f+
(β))
2I1 (β)
1
elevates the unconditional Rayleigh-convexity floor β ln β to u1 (10) ∈ [0.768550, 0.930376]
and u1 (20) ∈ [0.883000, 0.964783] across all 26 rational couplings β ∈ [1/10, 20].
The finite algebraic, combinatorial, and dual-soundness backbone is machine-checked in standalone
Init-only Lean 4.36.0 (27/27 theorems, zero sorryAx, zero Classical.choice), while all analytic
interval bounds and 26 dual certificates are verified by an AST-audited zero-float Python certifier
(PASS ZERO FLOAT, 7/7 pytest checks).

Contents
1 Introduction and Main Results
1.1 Context, Prior Literature, and Obstacles . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Statement of Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Pointwise Single-Trace Closure for SU(2) and Obstruction for N ≥ 3

6

3 Quaternionic Staple-Bessel Pick Representation

7

4 Finite-Torus Reflection Positivity and Zero-Float Level-10 SOS Bootstrap
4.1 Finite-Torus Positivity Matrices (All Even L ≥ 12) . . . . . . . . . . . . . . . . . . .
4.2 Zero-Float Rational Sum-of-Squares Dual Certification . . . . . . . . . . . . . . . . .

7
7
8

5 Gribov-Free Non-Perturbative Free-Energy Lower Bounds
5.1 Rayleigh-Quotient Dimensional Induction (Theorem 1.4) . . . . . . . . . . . . . . . .
5.2 Geodesic Lemmas and Exact Concentric-Shell Haar Pullback . . . . . . . . . . . . .
5.3 Temporal-Axial Correlated Gaussian and Proof of Theorem 1.5 . . . . . . . . . . . .

9
9
9
10

6 Coupled Thermodynamic Closure and Certified Results
6.1 Verification Architecture and Exact Scope . . . . . . . . . . . . . . . . . . . . . . . .

12
13

7 Limitations and Open Problems

14

A Complete Derivation of Covariance, Pointwise Trig, and Wick–Minkowski Bounds 14
A.1 Fourier Covariances of the Temporal-Axial Gaussian (27) . . . . . . . . . . . . . . . 14
A.2 Pointwise Trigonometric Inequalities (All r1 , r2 ≥ 0) . . . . . . . . . . . . . . . . . . 15
A.3 Exact Quaternionic 4-Link Decomposition, Wick Contractions, and Assembly of (31) 15
B Inventory of Level-10 Schwinger–Dyson Equations and PSD Matrices

1

17

Introduction and Main Results

Establishing rigorous, quantitative, non-perturbative control of four-dimensional pure Wilson lattice
gauge theory on Z4 with compact non-Abelian gauge group SU(N ) is a foundational problem of
mathematical physics [1, 2, 3, 4, 5]. Throughout this paper we use 1-indexed Euclidean lattice
coordinates x = (x1 , x2 , x3 , x4 ) ∈ Z4L := (Z/LZ)4 , with unit basis vectors e1 , e2 , e3 , e4 and signed
steps s ∈ {±1, ±2, ±3, ±4} where step ±µ shifts coordinate xµ by ±1 (mod L). On Z4L (vertex
count L4 , edge count 4L4 , unoriented plaquette count 6L4 ), the pure Wilson partition function for
G = SU(2) at inverse coupling β > 0 is


Z
X
Y
1
ZL (β) =
expβ
u(UP )
dµHaar (Ue ),
u(U ) := Tr(U ) ∈ [−1, 1], (1)
2
SU(2)EL
P ∈PL

e∈EL

2


where UP = Ue1 Ue2 Ue−1
Ue−1
is the ordered holonomy around plaquette P and µHaar is the normalized
3
4
Haar probability measure on SU(2). The finite-volume free-energy density per plaquette and average
plaquette expectation are
fL (β) :=

1
ln ZL (β),
6L4

u1,L (β) := fL′ (β) = Eβ,L [u(UP )] ,

(2)


P
with thermodynamic limit f (β) = limL→∞ fL (β). Since fL′′ (β) = 6L1 4 Varβ,L
P u(UP ) ≥ 0, each
fL and hence f is convex on (0, ∞), so one-sided derivatives f−′ (β) ≤ f+′ (β) exist everywhere and
agree outside an at most countable set. If u1,L (t) ≤ uhi (t) uniformly for all even L ≥ 12 and uhi is
nondecreasing, then for any 0 ≤ β1 < β2 ,
Z β2
f (β2 ) − f (β1 ) = lim

L→∞ β1

u1,L (t) dt ≤ (β2 − β1 ) uhi (β2 ),

(β1 )
whence f−′ (β2 ) ≤ uhi (β2 ) (and symmetrically any secant lower bound f (ββ22)−f
lower-bounds
−β1
(β1 )
f−′ (β2 ) ≤ f+′ (β2 ), while any secant upper bound f (ββ22)−f
upper-bounds f+′ (β1 ) ≥ f−′ (β1 )). Wher−β1
ever f is differentiable we write u1 (β) := f ′ (β).

1.1

Context, Prior Literature, and Obstacles

Two lines of research motivate our work:
 Lattice Yang–Mills Bootstrap: Following the Makeenko–Migdal loop equations [6], semidefinite programming (SDP) bootstraps for lattice gauge theory were pioneered in the planar large-N
limit by Anderson–Kruczenski [9] and dramatically sharpened by Kazakov–Zheng [10]. In the planar SU(∞) limit, factorization makes the loop equations quadratic and non-convex, necessitating
outer relaxations. Recently, Kazakov–Zheng [11] extended the numerical bootstrap to finite N
(including SU(2) and SU(3)) using floating-point SDP solvers, observing sharp numerical bounds
at high loop cutoff (up to length 16 in d = 2, 3, 4) alongside strong coupling/weak coupling
asymmetries. By contrast, our focus here is on 100% mathematically certified, zero-float dual
bounds valid unconditionally on finite even tori Z4L (L ≥ 12) without trusting any floating-point
interior-point solver, augmented by two new ingredients: (i) exact concave Pick/Stieltjes tangent and chordal cuts from conditional single-link integration, and (ii) coupled thermodynamic
convexity–monotonicity closure.
 Rigorous Free-Energy Asymptotics and Lower Bounds: The rigorous weak-coupling
asymptotics of the lattice Yang–Mills free energy were established by Chatterjee [5] (proving the
2
exact leading β − N d−1 ln β + C1-loop behavior for 4D SU(N ) via a sophisticated multi-scale/gaugefixing analysis). For our thermodynamic bootstrap, we require explicit, computable, nonasymptotic numerical lower bounds flo (β) ≤ f (β) valid at concrete finite couplings β ∈ [0.1, 20]
with zero Monte Carlo input and zero uncertified discretization error. We obtain such explicit
bounds in two elementary ways: a five-line transfer-matrix Rayleigh-quotient induction at strong
coupling (β ≤ 4), and a Gribov-free temporal-axial correlated-Gaussian variational bound with
an exact concentric-shell Haar pullback at weak coupling (β ≥ 5) that simultaneously recovers
7 −1/3
the exact 1-loop constant C1-loop (Z4 , SU(2)) with explicit remainder − 24
β
− O(β −2/3 ).

A key phenomenon we observe in our Level-10 single-β SU(2) SDP is that while the SDP produces
sharp upper bounds u1,L (β) ≤ uhi (β) (within 0.85% of MC at β = 10 and 0.28% at β = 20), single-β
lower bounds stall near 0 because the plaquette Schwinger–Dyson equation (21) admits a disordered
Z2 pseudo-solution (u1 = 0, u(P 2 ) = 1). Coupling the certified SDP upper bounds with our certified
free-energy lower bounds via convexity secants resolves this asymmetry cleanly without requiring
length-16 moment matrices.

3


1.2

Statement of Main Results

Theorem 1.1 (Pointwise Single-Trace Closure for SU(2) and Pointwise Obstruction for N ≥ 3). In
d-dimensional pure Wilson lattice gauge theory (d ≥ 2) with gauge group G = SU(N ) (N ≥ 2):
(a) For N = 2, by Tr(U −1 ) = Tr(U ) and the classical Mandelstam/Fricke–Vogt identity 2u(A)u(B) =
u(AB) + u(AB −1 ), every Makeenko–Migdal Schwinger–Dyson equation at arbitrary loop length
closes pointwise and linearly on single-trace Wilson loops u(C) = 12 Tr(UC ) (explicitly given
in (20)), and every scalar closed-loop Gram or reflection-positivity matrix on basepoint-sharing
loops closes linearly on single-trace loops.
(b) For every N ≥ 3, neither pointwise closure holds: the explicit diagonal witness UN :=
−1
diag(i, i, −1, 1, . . . , 1) ∈ SU(N ) satisfies Tr(UN
− UN ) = −4i ̸= 0, demonstrating that the
β
−1
action multi-trace factor − 4N 2 Tr(UC ) Tr(UP − UP ) does not vanish pointwise for any N ≥ 3;
moreover, for N = 3 and A = B = U3 , Tr(A) Tr(B) = −3 − 4i cannot be expressed as any real
linear combination of Tr(AB) = −1 and Tr(AB −1 ) = 3.
Theorem 1.2 (Quaternionic Staple-Bessel Pick Representation and Positivity). On every finite
P2(d−1)
torus ZdL (d ≥ 2, L ≥ 3) and for every β > 0, let Se = k=1 Sk be the sum of the 2(d − 1) SU(2)
staples surrounding a link e, and let Re2 := det(Se ) ∈ [0, 4(d − 1)2 ]. Then:
(a) Re2 is an exact linear combination of single-trace length-6 loops; in d = 4,
Re2 = 6 + 6 u(W2×1 ) + 24 u(Wchair ) ∈ [0, 36]

pointwise on SU(2)EL .

(3)

(b) Integrating out Ue conditioned on UEL \{e} yields the exact identity
√
∞
X
√ I2 (β x)
2βx
√
ϕβ (x) := x
=
2 ,
2
I1 (β x)
β x + j1,n
n=1


2(d − 1) u1,L (β) = Eβ,L ϕβ (Re2 ) ,

(4)

where 0 < j1,1 < j1,2 < · · · are the positive zeros of J1 .
(c) Consequently, ϕβ is strictly increasing and strictly concave on [0, ∞), yielding for every x0 > 0
and every L ≥ 3 the exact linear upper cut

2(d − 1) u1,L (β) ≤ ϕβ (x0 ) + ϕ′β (x0 ) Eβ,L [Re2 ] − x0
(5)
and the exact linear chordal lower cut
u1,L (β) ≥

ϕβ (4(d − 1)2 ) Eβ,L [Re2 ]
·
.
4(d − 1)2
2(d − 1)

(6)

(In d = 4, Site Reflection Positivity gives uL (W2×1 ) ≥ 0 unconditionally on every even torus
Z4L , L ≥ 4; moreover, combining Theorem 1.4 with convexity fL (0) = 0 yields the unconditional

strictly positive floor u1,L (β) ≥ β1 ln 2I1β(β) > 0 for all L ≥ 2 and all β > 0.)
Theorem 1.3 (Level-10 Zero-Float Certified SOS Dual Upper Bounds). For every standard even
periodic torus Z4L with L ≥ 12, the 6 exact length-≤ 6 Makeenko–Migdal equations, 37 exact
PSD correlation matrices (Path-Gram, Site-RP, Link-RP, and Scalar Closed-Loop Gram/Site-RP
on 267 canonical loops up to length 10, inventoried in Appendix B), and the Quaternionic Pick
cuts (5)–(6) admit explicit rational Sum-of-Squares dual certificates at all 26 rational couplings
β ∈ {1/10, 1/5, . . . , 20} verified in zero-float 50-digit interval arithmetic. In particular, uniformly for
all even L ≥ 12,
u1,L (1/10) ≤ 0.025548,

u1,L (1/2) ≤ 0.160983,

u1,L (2) ≤ 0.673187,

u1,L (6) ≤ 0.885375,

u1,L (10) ≤ 0.930376,

u1,L (20) ≤ 0.964783.

4


Theorem 1.4 (Rayleigh-Quotient Dimensional Induction Free-Energy Lower Bound). For every
dimension d ≥ 2, every lattice size L ≥ 2, every β > 0, and every compact gauge group G whose
Wilson Boltzmann kernel exp(βu(U )) has nonnegative Peter–Weyl character coefficients cλ (β) ≥ 0
(in particular G = SU(N ) for every N ≥ 2), the periodic-torus free-energy density per plaquette
satisfies
2
d − 2 per
per
fd,L
(β) ≥
ln c0 (β) +
fd−1,L (β),
(7)
d
d
and by induction from d = 2,
per
fd,L
(β) ≥ ln c0 (β)

for all d ≥ 2, L ≥ 2, β > 0.

(8)


per
For G = SU(2), c0 (β) = 2I1β(β) , giving fd,L
(β) ≥ ln 2I1β(β) .
Theorem 1.5 (Gribov-Free Temporal-Axial Correlated-Gaussian Lower Bound for 4D SU(2)).


R
R
P4
d4 k
d4 k P4
2 kµ
2 kµ −1
Let I4D := [0,2π)4 (2π)
and G4D (0) := [0,2π)4 (2π)
. By
4 ln
4
µ=1 4 sin 2
µ=1 4 sin 2
completely-monotone midpoint/trapezoid interval certification with analytic tails,
G4D (0) ∈ [0.1548397, 0.1552430],

I4D ∈ [1.9993960, 2.0003184],

C1-loop := 14 ln π2 − 21 I4D ∈ [−1.1130549, −1.1125937].

(9)

For every β > 0 and every variational pair (α, m2L ) ∈ (0, ∞)2 with link variance σ 2 (α, m2L ) :=
2
√1 2
≤ 15 , the infinite-volume free-energy density of 4D pure SU(2) Wilson
3α G4D (0) +
3mL

mL +4α

Yang–Mills satisfies the explicit, grid-free, zero-Monte-Carlo lower bound
f (β) ≥ fWickO6 (β; α, m2L ),

(10)

defined explicitly in Section 5 and derived completely in Appendix A. Setting α = β and m2L = β 1/3
(so mL = β 1/6 ) proves the exact 1-loop weak-coupling asymptotic lower bound with explicit rate
O(β −1/3 ):
f (β) ≥ β −

7
3
ln β + C1-loop (Z4 , SU(2)) − β −1/3 − O(β −2/3 )
4
24

(β → ∞).

(11)

Theorem 1.6 (Coupled Thermodynamic Convexity–Monotonicity Closure). Let 0 = β0 < β1 < · · · <
(0)
(0)
(0)
βM be any finite coupling grid with certified bounds ulo (βk ) ≤ u1 (βk ) ≤ uhi (βk ) and flo (βk ) ≤ f (βk )
(from Theorems 1.3, 1.4, and 1.5). Then every iterate of the monotonicity–secant operator


(t+1)
(t)
(t)
(t)
fhi (βk ) = min fhi (βk ), fhi (βk−1 ) + (βk − βk−1 )uhi (βk ) ,
(12)
!
(t)
(t+1)
f (βk ) − fhi (βj )
(t+1)
(t)
(t)
ulo (βk ) = max ulo (βk ), ulo (βk−1 ), max lo
,
(13)
0≤j<k
βk − βj
!
(t+1)
(t)
fhi (βj ) − flo (βk )
(t+1)
(t)
(t)
uhi (βk ) = min uhi (βk ), uhi (βk+1 ), min
(14)
k<j≤M
βj − βk
remains rigorously valid for f (βk ) and every subsequential infinite-volume plaquette limit u1 (βk ) ∈
[f−′ (βk ), f+′ (βk )]. On our 26-point grid β ∈ [1/10, 20], this closure elevates the certified plaquette
lower bound from the unconditional Rayleigh-convexity floor (0.628076 at β = 10, 0.763068 at β = 20)
to u1 (10) ∈ [0.768550, 0.930376] and u1 (20) ∈ [0.883000, 0.964783], and encloses the free energy
within f (10) ∈ [6.938459, 7.805546] and f (20) ∈ [16.489691, 17.352608] (complete table in Table 1).

5


2

Pointwise Single-Trace Closure for SU(2) and Obstruction for
N ≥3
2

−1
Let G = SU(N ) with anti-Hermitian Lie-algebra basis {T a }N
normalized by Tr(T a T b ) =
a=1
− 12 δ ab . For any closed lattice loop C = (s0 , s1 , . . . , sm−1 ) anchored at the origin with first step
s0 along directed edge e, let La denote the left-invariant directional derivative on Ue : La f (Ue ) :=
d
tT a U ). Haar integration by parts gives
e
dt t=0 f (e
2 −1 Z
NX

0 =

"
dµHaar (Ue ) La Tr(T a UC ) exp β

X 1
P ∋e

a=1

N

!#
Re Tr(UP )

.

(15)

P 2 −1 a
1
1
a
By the SU(N ) Fierz identity N
a=1 (T )pq (T )rs = − 2 (δps δqr − N δpq δrs ), for each plaquette P
traversing e positively (UP = Ue SP ),
2 −1
NX


a

Tr(T UC ) La

a=1


1
1
1
−1
−1
Tr UC (UP − UP ) −
Re Tr(UP ) = −
Tr(UC ) Tr(UP − UP ) .
N
4N
N
(16)

Proof of Theorem 1.1. Part (a): N = 2. Identify SU(2) with the unit quaternions {q = w +xi+yj+
zk : w2 + x2 + y 2 + z 2 = 1} via U = wI + i(xσ1 + yσ2 + zσ3 ), so U −1 = q̄, u(U ) = 12 Tr(U ) = w, and
Tr(U −1 ) = 2w = Tr(U ). Since Tr(UP −UP−1 ) = 0 identically on SU(2), the N1 multi-trace term in (16)
P
vanishes identically. Using generators X a = iσa = 2T a ( 3a=1 (X a )2 = −3I), direct quaternion
multiplication establishes four exact identities (verified in Lean 4 as YM248.fricke vogt exact,
YM248.su2 casimir exact, YM248.su2 fierz same dir, YM248.su2 fierz opp dir, and YM248.
su2 fierz action term):
2 u(A) u(B) = u(AB) + u(AB −1 ),
3
X

u(X a X a A) = −3 u(A),

a=1
3
X

3
X

(17)

u(X a A) u(X a B) =

a=1

u(X a M X a N ) = −u(M N ) − 2 u(M N −1 ).


1
u(AB −1 ) − u(AB) ,
2

(18)

(19)

a=1

Evaluating (15) with X a = 2T a and multiplying by 2 yields the exact integer-coefficient linear
single-trace Makeenko–Migdal equation for any closed loop C at edge position 0:


X 
X 
−1
−1
0 = − 6 u(C) −
2 u(C) + 4 u(C[:j] C[j:]
) +
2 u(C) + 4 u(C[:j+1] C[j+1:]
)
j>0: ej =+e

+β

X

j>0: ej =−e


u(P −1 C) − u(P C) .

(20)

P ∋e

Likewise, for any finite family {Ci } of closed loops sharing a basepoint, (17) linearizes every scalar
moment entry E[u(Ci )u(Cj )] = 12 (u(Ci Cj ) + u(Ci Cj−1 )) into single-trace loops.
Part (b): Pointwise obstruction for N ≥ 3. For any integer N ≥ 3, UN :=
diag(i, i, −1, 1, . . . , 1) is unitary with det UN = i · i · (−1) · 1N −3 = +1 (YM248.witness det unit),
−1
hence UN ∈ SU(N ). Its trace is Tr(UN ) = (N − 4) + 2i, while Tr(UN
) = (N − 4) − 2i, giving
−1
Tr(UN
− UN ) = −4i ̸= 0 (YM248.sun rank ge3 trace obstruction). For N = 3 and A = B = U3 ,
Tr(AB) = Tr(diag(−1, −1, 1)) = −1 and Tr(AB −1 ) = Tr(I3 ) = 3 are purely real, whereas
Tr(A) Tr(B) = (−1 + 2i)2 = −3 − 4i has imaginary part −4 ̸= 0 (YM248.su3 fricke nonlinearity),
so Tr(A) Tr(B) is not any real linear combination of Tr(AB) and Tr(AB −1 ).

6


Remark 2.1 (Plaquette Equation and Disordered Z2 Pseudo-Solution). For the elementary plaquette
P = (1, 2, −1, −2) in d = 4, (20) reads


6 u1 (β) = β 1 − u(Wdbl ) + u(W2×1 ) − u(Wpin,2×1 ) + 4 u(Wchair ) − 4 u(Wpin,chair ) .
(21)
While u1 (β) = β4 + O(β 3 ) as β → 0, notice that the Z2 -like assignment u(Wdbl ) = 1, u1 = 0,
u(W2×1 ) = u(Wpin,2×1 ), u(Wchair ) = u(Wpin,chair ) satisfies (21) for every β > 0. In our Level-10
single-β SDP, this low-action branch caps single-β plaquette lower bounds near 0, motivating our
coupled thermodynamic closure (Theorem 1.6).

3

Quaternionic Staple-Bessel Pick Representation

Proof of Theorem 1.2. Fix a directed edge e along +1 on ZdL (L ≥ 3). The 2(d − 1) plaquettes
P2(d−1)
containing e share no other edge, so the part of the action depending on Ue is β k=1 u(Ue Sk−1 ) =
P2(d−1)
†
β
Sk .
k=1
2 Tr(Ue Se ), where Se =
√
Part (a): In the quaternion algebra SU(2) ⊂ H, Se = Re Ve with Ve ∈ SU(2) and Re = det Se =
P2(d−1)
P
∥Se ∥R4 ≥ 0, so Re2 = k=1 1 + j̸=k u(Sj Sk−1 ) ∈ [0, 4(d − 1)2 ]. In d = 4, the 6 transverse signed
directions {±2, ±3, ±4} form 30 ordered distinct pairs: exactly 6 antiparallel pairs (sj = −sk , closing
into W2×1 ) and 24 orthogonal pairs (sj ⊥ sk , closing into Wchair ), giving (3) (verified in Lean 4 as
YM248.staple 6 norm and range and YM248.staple 4d combinatorial counts).
Part (b): Conditioned on UEL \{e} , set W = Ue Ve−1 ∈ SU(2) with eigenangle θ ∈ [0, π]
 2I2 (z)
Rπ
d 2I1 (z)
(dµHaar (W ) = π2 sin2 θ dθ). Using π2 0 ez cos θ sin2 θ dθ = 2I1z(z) and dz
= z ,
z


2(d−1)
X
I2 (βRe )
u(UPk ) UEL \{e}  = Re
Eβ,L 
= ϕβ (Re2 ).
I1 (βRe )
k=1

Averaging Q
over UEL \{e} yields 2(d − 1)u1,L (β) = Eβ,L [ϕβ (Re2 )]. Q
From the Weierstrass product
∞
z
2 /j 2 ) [13], setting z = iw gives I (w) = w
2 2
J1 (z) = 2 ∞
(1
−
z
1
1,n
n=1
n=1 (1 + w /j1,n ); logarithmic
2
′
P
√
I1 (w)
∞
1
2w
differentiation yields II21 (w)
n=1 w2 +j 2 , and substituting w = β x establishes (4).
(w) = I1 (w) − w =
1,n

Part (c): Differentiating (4) termwise on (0, ∞) gives
ϕ′β (x)

=

∞
X

2
2β j1,n

n=1

2 )2
(β 2 x + j1,n

ϕ′′β (x)

> 0,

= −

∞
X

2
4β 3 j1,n

n=1

2 )3
(β 2 x + j1,n

< 0.

Strict concavity on [0, 4(d − 1)2 ] with ϕβ (0) = 0 immediately implies the tangent upper bound (5)
and chordal lower bound (6) for all L ≥ 3.
For (6), note that on every even torus Z4L (L ≥ 4), the 3-step staple γ = (+2, +1, −2) from
(0, 0, 0, 0) to (1, 0, 0, 0) lies in {0 ≤ x2 ≤ L/2} with endpoints on x2 = 0; under site reflection
θsite,2 (x2 7→ −x2 mod L), γ θsite,2 (γ)−1 = (+2, +1, −2, −2, −1, +2) is the planar 2 × 1 rectangle W2×1 ,
so Site Reflection Positivity (Section 4) gives uL (W2×1 ) ≥ 0 unconditionally. Moreover, for every
L ≥ 2 and β > 0, convexity of fL with fL (0) = 0 yields β u1,L (β) = β fL′ (β) ≥ fL (β), and combining

this with Theorem 1.4 yields the unconditional strictly positive floor u1,L (β) ≥ β1 ln 2I1β(β) > 0.

4

Finite-Torus Reflection Positivity and Zero-Float Level-10 SOS
Bootstrap

4.1

Finite-Torus Positivity Matrices (All Even L ≥ 12)

Let Z4L be the standard axis-aligned periodic torus with even L = 2m ≥ 12 and 1-indexed coordinates
(x1 , x2 , x3 , x4 ). Four families of exact single-trace PSD matrices hold unconditionally on every even
Z4L (L ≥ 12):
7


1. Matrix Path-Gram (Gram4, Gram5):PFor any fixed endpoint y and
P open non-backtracking
1
2
paths {γi }ni=1 from 0 to y (length ≤ 5), i,j ci cj E[u(Uγi Uγ−1
)]
=
E[∥
i ci Uγi ∥HS ] ≥ 0, valid for
2
j
every L ≥ 1.
2. Site Reflection Positivity (SiteRP4, SiteRP5): For θsite,1 (x1 , x2 , x3 , x4 ) = (−x1 mod
L, x2 , x3 , x4 ), both bounding hyperplanes x1 ≡ 0 and x1 ≡ m (mod L) are fixed pointwise
by θsite,1 (Lean 4 YM248.site rp torus fixed planes), and every plaquette lies wholly in
Λ+ = {0 ≤ x1 ≤ m} or Λ− = {m ≤ x1 ≤ L} (splitting fixed-hyperplane plaquettes symmetrically). By Osterwalder–Seiler reflection positivity [2], for paths {γi } in Λ+ of length
≤ 5 < m (Lean 4 YM248.torus level10 no wrapping) ending at a fixed site on x1 = 0,
MijSiteRP := u(γi θsite,1 (γj )−1 ) ⪰ 0.
3. Link Reflection Positivity (LinkRP3, LinkRP4): For θlink,1 (x1 , x2 , x3 , x4 ) = (1 − x1 mod
L, x2 , x3 , x4 ) across x1 = 1/2 and x1 = m + 1/2, fixing temporal gauge on the crossing links
and expanding the crossing-plaquette kernels in positive characters cj (β) > 0 shows that
for paths {γi } in {1 ≤ x1 ≤ m} of length ≤ 4 < m − 1 from (1, 0, 0, 0) to (1, y2 , y3 , y4 ),
MijLinkRP := u (+1) γi (−1) θlink,1 (γj )−1 ⪰ 0.
4. Scalar Closed-Loop Gram and Site-RP: On {1} ∪ {all 24 origin plaquettes} (restricted to
the 18 origin plaquettes contained in {x1 ≥ 0} for Site-RP), Fricke–Vogt (17) yields 2 exact
single-trace PSD matrices (ScalarGram plaq25 of size 25 and ScalarSiteRP plaq of size 19)
with loop lengths ≤ 8.
Remark 4.1 (Diagonal Reflection Positivity Requires a Rotated Torus). On the standard axisaligned periodic torus Z4L (L = 2m), the diagonal reflection θdiag,12 (x1 , x2 , x3 , x4 ) = (x2 , x1 , x3 , x4 )
fixes the hyperplane h(x) := (x1 − x2 ) mod L = 0 pointwise, but on the antipodal hyperplane
h(x) = m it acts as the nontrivial glide shift (x1 , x2 ) 7→ (x2 , x1 ) = (x1 + m, x2 + m) (mod 2m) rather
than fixing h = m pointwise; hence standard Osterwalder–Seiler diagonal reflection positivity does
not hold on the axis-aligned torus Z4L , and instead holds on the rotated
periodic torus Λdiag
2m :=

Z4 / Z(2m, 2m, 0, 0) + Z(2m, −2m, 0, 0) + Z(0, 0, 2m, 0) + Z(0, 0, 0, 2m) , where both x1 − x2 ≡ 0
and x1 − x2 ≡ 2m are fixed pointwise (Lean 4 YM248.rotated torus diag fixed). Because our
finite-volume theorems are stated strictly on the standard axis-aligned torus Z4L (L ≥ 12), we
exclude all diagonal-RP blocks from our certified SOS duals; doing so leaves 37 unconditionally valid
standard-torus PSD matrices while weakening the weak-coupling upper bound by only 0.0006 at
β = 20 and 0.0013 at β = 10.

4.2

Zero-Float Rational Sum-of-Squares Dual Certification

The complete Level-10 problem (inventoried in Appendix B) consists of nvars = 267 canonical loops
up to length 10, 6 exact integer Schwinger–Dyson equalities Aeq (β)x = beq (β), 552 linear inequalities
Aub (β)x ≤ bub (β) (box bounds |xi | ≤ 1, 17 rational
P267 Pick tangents (5), and the chordal inequality (6)),
and 37 exact PSD matrices Mm (x) = Cm + i=1 xi Mm,i ⪰ 0 whose entries after scaling by 2 are
exact integers.
An offline solver (clarabel 0.11.1) uses W (B4 ) Wedderburn block-diagonalization to solve the
SDP at 26 rational couplings β = p/q ∈ [1/10, 20], lifts every positive block eigenvector back to the
original un-rotated matrix Mm , and rationalizes the resulting SOS witness. Neither clarabel nor
the Wedderburn bases are trusted during verification:
Proposition 4.2 (Soundness of Zero-Float Rational SOS Dual Certificates). For a fixed rational
K
β = p/q > 0, given rational vectors yeq ∈ Q6 , yub ∈ Q552
≥0 , and SOS terms {(mα , wα , vα )}α=1 with
d
267
wα ∈ Q>0 and vα ∈ Q mα , define the stationarity residual r ∈ R
by
K
X


ri := −δi,iplaq + Aeq (β)T yeq i + Aub (β)T yub i −
wα vαT Mmα ,i vα .
α=1

8

(22)


Then for EVERY Wilson-loop expectation vector x of 4D pure SU(2) Wilson Yang–Mills on any
even torus Z4L (L ≥ 12),
T
T
u1,L (β) = xiplaq ≤ yeq
beq (β) + yub
bub (β) +

K
X

267
 X
wα vαT Cmα vα +
|ri |.

α=1

(23)

i=1

Proof. Multiplying (22) by xi and summing over i = 1, . . . , 267 yields
T
T
xiplaq = yeq
(Aeq x) + yub
(Aub x) −

K
X


wα vαT Mmα (x) − Cmα vα − rT x.

α=1

P
Using Aeq x = beq , Aub x ≤ bub with yub ≥ 0, vαT Mmα (x)vα ≥ 0 with wα > 0, and −rT x ≤ i |ri | since
|xi | ≤ 1 gives (23) (Lean 4 YM248.dot le l1 of box and YM248.sos dual upper bound sound).
Our independent certifier src/certify ym248.py evaluates every quadratic form vαT (2Mmα ,i )vα
in exact integer arithmetic, evaluates every Bessel function Iν (z) via its monotone power series
PK−1 (z/2)2k+ν
4
k=0 k!(k+ν)! with certified remainder enclosure [0, 3 tK ] in 50-digit mpmath.iv, passes an AST
zero-float self-audit (PASS ZERO FLOAT), and certifies all 26 couplings with ∥r∥1 ≤ 1.44 × 10−5 ,
proving Theorem 1.3.

5

Gribov-Free Non-Perturbative Free-Energy Lower Bounds

5.1

Rayleigh-Quotient Dimensional Induction (Theorem 1.4)

Proof of Theorem 1.4. Fix d ≥ 2, L ≥ 2, and β > 0. On ZdL , fix temporal axial gauge on the L − 1
d−1
interior time slices U(x,t),d = I (0 ≤ t ≤ L − 2), retaining the spatial links Usp (t) ∈ G(d−1)L
and last-slice temporal links Wx = U(x,L−1),d . Integrating over Wx projects onto the spatially
d−1
gauge-invariant subspace Hinv ⊂ L2 (G(d−1)L , dµHaar ):

per
Zd,L
(β) = TrHinv Td (β)L ,
Td (β) := Kd (β)1/2 Md−1 (β) Kd (β)1/2 ,
where Md−1 (β) multiplies by exp(βS
d−1 (Usp )) and Kd (β) convolves every spatial edge with
P
−1
βu(U
)
exp(βu(U V )). Since e
= λ dλ cλ (β)χλ (U ) has cλ (β) ≥ 0 (strictly positive for all SU(N ),
N ≥ 2, by the Toeplitz determinant positivity of modified Bessel functions [2, 3]; explicitly
2I
(β)
cj (β) = 2j+1
> 0 for SU(2)), Kd (β) and Kd (β)1/2 are positive self-adjoint and commute with
β
spatial gauge transformations, so Td (β) ≥ 0 on Hinv .
Testing the normalized gauge-invariant constant vector 1 ∈ Hinv , which satisfies Kd (β)1/2 1 =
1
d−1
c0 (β) 2 (d−1)L 1, gives
per
Zd,L
(β) = TrHinv Td (β)L


d

≥ ⟨1, Td (β) 1⟩L = c0 (β)(d−1)L

per
Zd−1,L
(β)

L

.

P 2
2
2
per
1
ln yields (7). In the base case d = 2, Z2,L
(β) =
dλ cλ (β)L ≥ c0 (β)L , and
λ
d
( )L

P
induction on d (using dk=2 (k − 1) = d2 , Lean 4 YM248.rayleigh dimensional induction count)

Taking

d
2

gives (8).

5.2

Geodesic Lemmas and Exact Concentric-Shell Haar Pullback

Lemma 5.1 (Universal Compact-Lie-Group 1-Lipschitz Exponential and Commutator Bound). Let
G be any compact Lie group with a bi-invariant Riemannian metric induced by an Ad-invariant inner
product ∥ · ∥ on g, with geodesic distance dG . Then for all X, Y ∈ g: (a) dG (eX , eY ) ≤ ∥X − Y ∥;
(b) dG (eX eY , eX+Y ) ≤ 12 ∥[X, Y ]∥. For G = SU(2) (U = ei⃗a·⃗σ , ∥i⃗a · ⃗σ ∥ = |⃗a|), in particular
u(ei⃗u·⃗σ e−i⃗v·⃗σ ) ≥ 1 − 12 |⃗u − ⃗v |2 for all ⃗u, ⃗v ∈ R3 .
9


− ad

Proof. (a) In left-trivialized coordinates, d expX (Z) = 1−eadX X (Z). Since adX is skew-adjoint
−iλ

with purely imaginary eigenvalues iλ, 1−eiλ
= | sinc(λ/2)| ≤ 1, so ∥d expX ∥op ≤ 1 everywhere;
X
Y
integrating along (1 − t)Y + tX gives dG (e , e ) ≤ ∥X − Y ∥. (b) Along γ(t) := etX etY e−t(X+Y )
(t ∈ [0, 1]), using
Ad(etY )(Y ) = Y gives γ ′ (t)γ(t)−1 = Ad(etX )(I − et adY )X, whose norm is ∥(I −
R
t
et adY )X∥ = ∥ 0 es adY (adY X) ds∥ ≤ t∥[X, Y ]∥. Integrating over t ∈ [0, 1] gives dG (eX eY , eX+Y ) ≤
1 2
1
i⃗
u·⃗
σ e−i⃗v ·⃗
σ ) ≥ 1 − 1 |⃗
v |2 .
2 ∥[X, Y ]∥. For SU(2), cos θ ≥ 1 − 2 θ gives u(e
2 u−⃗
Lemma 5.2 (Exact Concentric-Shell Haar Pullback and Data-Processing KL Bound). Let Φ(⃗a) :=
3
exp(i⃗a · ⃗σ ) : R3 → SU(2), and partition
P∞R into concentric shells Sk := {kπ ≤ |⃗a| < (k + 1)π}
(k ≥ 0). For any weights wk > 0 with k=0 wk = 1,
dµX (⃗a) := w⌊|⃗a|/π⌋

sin2 |⃗a| 3
d ⃗a
2π 2 |⃗a|2

(24)

is a probability measure on R3 with Φ∗ µX = µHaar exactly. Hence, for any Gaussian measure ν̃ on
4
(R3 )3L with identical single-link marginal N (0, σ 2 I3 ) (σ 2 ≤ 1/5) and single-color precision matrix
4
Qsp , its pushforward ν := Φ⊗3L
ν̃ satisfies
∗


3
1
1
1
⊗3L4
D
ν
∥
µ
≤ − (1 + ln(2π)) +
ln det Qsp − EN (0,σ2 I3 ) [ln pX (⃗a)],
(25)
KL
Haar
4
4
6L
4
4L
2
and with w0 = 1 − ε, wk = ε2−k (k ≥ 1, ε = 10−10 ),
3
EN (0,σ2 I3 ) [ln pX (⃗a)] ≥ − ln(2π 2 ) − σ 2 − σ 4 + ln(1 − ε) − π ln(2π) pσ (π/2) − 52π pσ (π),
4
q
2
2
2
where pσ (r) := π2 σr 3 e−r /(2σ ) .

(26)

Proof. On each shell Sk , Φ|Sk is a smooth bijection outside {|⃗a| = kπ} onto SU(2) \ {±I}, and
R (k+1)π sin2 r
·4πr2 dr = 1. Thus Φ∗ µX = µHaar , and (25) follows from the Data Processing Inequality
kπ
2π 2 r2
P
2
22n+1 |B2n | 2n−1
d
for KL divergence. For (26), dr
ln sinr2 r = 2(cot r − 1r ) = − ∞
has strictly
r
n=1
(2n)!
P∞ 22n+1 |B2n | 2n−4 4/π−π/3
negative Taylor coefficients on (0, π); on [0, π/2], n=2 (2n)! r
≤ (π/2)3 ≈ 0.05832 < 15 , so
2

4

2

r
integrating yields ln sinr2 r ≥ − r3 − 20
on [0, π/2]. Extending the negative integrand to [0, ∞) bounds
√
1
the [0, π/2] contribution below by − 13 E[r2 ] − 20
E[r4 ] = −σ 2 − 34 σ 4 . For σ 2R ≤ 1/5, 2σ < 0.64 < π/2,
π
so pσ (r) decreases strictly on [π/2, ∞). Using ln(sin2 r/r2 ) ≤ 0 and π/2 ln(sin2 r) dr = −π ln 2
gives the middle bound −π ln(2π) pσ (π/2); for k ≥ 1, pσ ((k + 1)π)/pσ (kπ) ≤ 4e−73 < 41 and
R (k+1)π
P
2
−(k−1) (30 + 6k) = 50 2 < 52
[ln(ε2−k ) + ln sinr2 r ] dr ≥ −π(30 + 6k), and summing ∞
k=1 4
3
kπ
gives (26).

5.3

Temporal-Axial Correlated Gaussian and Proof of Theorem 1.5

On Z4L , fix exact temporal-axial forest gauge U(x,t),4 = I for 0 ≤ t ≤ L − 2 (Jacobian = 1, zero Gribov
copies), and take the single boundary slice U(x,L−1),4 independent Haar-distributed (zero KL cost;
since |u(UP )| ≤ 1, the 3L3 boundary temporal plaquettes have zero expectation under ν, whereas in
fL they contribute at most 3L3 β/(6L4 ) = β/(2L) → 0 as L → ∞). On the 3L4 spatial links ⃗ax,i ∈ R3
P
(i ∈ {1, 2, 3}), define the 3D spatial momentum norm squared k̂2sp := 3i=1 k̂i2 (with k̂µ = 2 sin(kµ /2)
∥

and 4D norm squared k̂ 2 = k̂2sp + k̂42 ), the orthogonal 3D longitudinal projector Pij (k) := k̂i k̂j /k̂2sp
∥

(for k ̸= 0), and Pij⊥ (k) := δij − Pij (k). Choose the color-isotropic translation-invariant Gaussian
measure ν̃ with 3 × 3 momentum-space precision matrix
 ∥
Qij (k) = α k̂ 2 Pij⊥ (k) + α k̂42 + m2L Pij (k)
(k ̸= 0),
(27)
and Qij (0, k4 ) = (αk̂42 + m2L )δij for k = 0, k4 =
̸ 0, with Q(0, 0) = I3 . Because ln det Q(0, 0) = 0 and
the k = 0 mode contributes O(L−4 ) to σL2 while k̂ −2 is integrable at k = 0 in d = 4, every discrete
10


finite-L Brillouin-zone average converges as L → ∞ to its continuum Brillouin-zone integral (28)–(30),
so taking limL→∞ in the finite-volume Gibbs bound yields (10) with zero boundary or zero-mode
remainder.
As proved in full detail in Appendix A, as L → ∞ every single-color covariance statistic evaluates
in closed form via I4D and G4D (0):
q


m
+
m2L + 4α
L
1
,
ln det Qsp → 2(ln α + I4D ) + 2 ln
(28)
L4
2
(1)

1
2
G4D (0) + invL ,
3α
3

invL :=

(1)

1
mL
− q
,
2α 3α m2 + 4α

qspat := E[(curl12 )2 ] →

σ 2 := E[(ax,1 )2 ] →
(1)

qtemp := E[(ax+e4 ,1 − ax,1 )2 ] →

1
q
,
mL m2L + 4α
(1)

(29)
1
.
2α

(30)

L

completely-monotone enclosures for GR4D (0) and I4D .
Proof of Theorem 1.5. Step 1: Certified
R 2π
2
∞
dk
By Frullani’s identity and g(t) := 0 e−4t sin (k/2) 2π
= e−2t I0 (2t), we have G4D (0) = 0 g(t)4 dt and
R 1 1−g(t)4
R 1 1−e−t
R ∞ e−t
R ∞ g(t)4
I4D = 0
dt− 0 t dt+ 1 t dt− 1
is completely monotone on
t
t dt. Every integrand
R 1 −λut
1−e−λt
(0, ∞) (positive, decreasing, and convex; in particular
=λ 0 e
du is completely monotone
t
for every λ ≥ 0, and averaging over λ = k̂ 2 preserves complete monotonicity). Hence on every
subinterval [a, b] the midpoint rule lower-bounds the integral and the trapezoid rule upper-bounds
√
R∞
2
2 dk
it. On the tail [T, ∞), | sin(k/2)| ≥ |k|/π on [−π, π] gives 0 < g(t) ≤ −∞ e−4tk /π 2π
= 4√πt , so
R∞
R∞
4
π2
π2
0 ≤ T g(t)4 dt ≤ 256T
and 0 ≤ T g(t)
t dt ≤ 512T 2 . Evaluating at T = 160 in 50-digit mpmath.iv
(with certified Bessel power series) establishes (9).
Step 2: Exact-Wick variational lower bound fWickO6 . By Lemma 5.1, interior temporal
plaquettes satisfy ut ≥ ut,lb := 1 − 32 qtemp . For spatial plaquettes, Appendix A derives from first
principles the exact zero-MC lower bound us ≥ us,WickO6 (α, m2L ) := 1 − 21 Uspat , where
√
2
2
Uspat := 3qspat + 24σ 4 + (−14σ 2 + invL ) qspat + NW
24 σ 2 NV4
+
N
+
2
V
3
4
q
√
p
2

+ 2 3qspat + 24 σ 2 + NW3 + NV4 NR + NR2 +
6σ 2 qspat + Nds ,

(31)

√
√
√
√
8
4
with explicit constants NW3 = 83 105 σ 3 , NV4 = 23 945 σ 4 , NR = 15
10395 σ 5 + 45
135135 σ 6 ,
√
and Nds = 43 945 σ 4 . Substituting ut,lb , us,WickO6 , (28), and Lemma 5.2 into the Gibbs variational
principle f (β) ≥ β2 (ut + us ) − limL→∞ 6L1 4 DKL (ν∥µHaar ) defines fWickO6 (β; α, m2L ) and proves (10).
7 −1/3
Step 3: Exact 1-loop asymptotics and − 24
remainder. Set α = β and m2L = β 1/3
β
(so mL = β 1/6 ). Then as β → ∞:
 invL = β −1/6 (β 1/3 + 4β)−1/2 = 12 β −2/3 + O(β −4/3 ), so σ 2 = 16 β −2/3 + O(β −1 ) (satisfying σ 2 ≤ 1/5
for all sufficiently large β).
1/6

 Temporal plaquette action: β2 ut,lb = β2 − 38 + 14 √ β1/3
β

+4β

= β2 − 83 + 18 β −1/3 + O(β −1 ).

1
 Spatial plaquette action: in β2 (1 − 12 Uspat ) = β2 − β4 Uspat , the quadratic curl gives − β4 (3 · 2β
) = − 38 ,
1 −4/3
the quartic commutator gives − β4 (24σ 4 ) = −6β( 36
β
+ O(β −5/3 )) = − 16 β −1/3 + O(β −2/3 ),
β
−2/3
while every remaining term in 4 Uspat is at most O(β
) (specifically β invL qspat = O(β −2/3 ),
2 = O(β −1 ), and β √q
−7/6 )).
βσ 2 qspat = O(β −2/3 ), βNW
spat NR = O(β
3
√

mL + m2L +4β
 KL divergence term: from (25), (26), and (28), using ln
= 12 ln β + arsinh 2m√Lβ =
2

11


1
1 −1/3
+ O(β −1 ),
2 ln β + 2 β


1
3 3
1
1
1 1
1 −1/3
2
− 4 DKL ≥ + ln(2π) − ln(2π ) − (ln β + I4D ) −
ln β + β
− O(β −2/3 )
6L
4 4
2
2
2 2
2


1
1 2 1
3 3
ln − I4D − β −1/3 − O(β −2/3 ).
= − ln β +
4 4
4 π 2
4
Summing the temporal, spatial, and KL contributions, the ± 34 constants cancel identically and
7
the β −1/3 coefficients sum to + 18 − 16 − 41 = − 24
, establishing (11). (For comparison
with weakP
coupling perturbation theory and Chatterjee [5]: in our normalization S = β P 12 Tr(UP ), the
1-loop lattice-gluon expansion per plaquette is β − 34 ln β + 14 ln π2 − 21 I4D + O(β −1 ), corresponding
3
to u1 (β) = 1 − 4β
− O(β −2 ); Theorem 1.5 proves the explicit non-asymptotic lower bound attaining
this exact constant.)
Remark 5.3 (Structural Extension to General d ≥ 2 and SU(N )). In d ≥ 2 dimensions with
2
G = SU(N ) (N ≥ 2), the same temporal-axial forest gauge leaves d−1 spatial links in su(N ) ∼
= RN −1
with d − 2 transverse modes (αk̂ 2 ) and 1 longitudinal mode (αk̂d2 + m2L ). The formal 1-loop Gaussian
2 −1)
2
bookkeeping gives − (d−1)(N
ln β = − N d−1 ln β (Lean 4 YM248.one loop log beta exponent)
2(d2)
2 −1)(d−2)
Id per plaquette, matching the rigorous leading-term
and log-determinant constant − (N d(d−1)
free-energy asymptotics of Chatterjee [5]. Completing a fully explicit non-asymptotic lower bound of
the form (10) for N ≥ 3 requires replacing the concentric-shell pullback (24) (specific to SU(2) ∼
= S3)
with a certified Weyl-chamber Jacobian pullback on su(N ) and explicit SU(N ) quartic commutator
bounds; we leave this as an attractive follow-up problem.

6

Coupled Thermodynamic Closure and Certified Results

Proof of Theorem 1.6. Because each fL is convex on [0, ∞) and converges pointwise to the convex
function f , Griffiths’ lemma gives f−′ (βk ) ≤ lim inf L→∞ u1,L (βk ) ≤ lim supL→∞ u1,L (βk ) ≤ f+′ (βk )
at every βk > 0, so every subsequential limit u1 (βk ) lies in [f−′ (βk ), f+′ (βk )]. In particular, for any
0 ≤ βj < βk , convexity of f yields
(βk − βj ) f+′ (βj ) ≤ f (βk ) − f (βj ) ≤ (βk − βj ) f−′ (βk ).
(t)

(t)

(t)

Maintain the induction invariants flo (βk ) ≤ f (βk ) ≤ fhi (βk ), ulo (βk ) ≤ f−′ (βk ), and u1 (βk ) ≤
(t)
(t)
(0)
uhi (βk ) (for every cluster point u1 (βk ), hence in particular f−′ (βk ) ≤ uhi (βk )). At t = 0, ulo (βk ) =
(0)
2I1 (βk )
1
k)
′
≤ f (β
βk ln
βk
βk ≤ f− (βk ) and u1 (βk ) ≤ uhi (βk ) by Theorems 1.3 and 1.4. At step t → t + 1:
(t)

(t)

f (βk ) ≤ f (βk−1 ) + (βk − βk−1 )f−′ (βk ) ≤ fhi (βk−1 ) + (βk − βk−1 )uhi (βk ); for j < k, f−′ (βk ) ≥
f (βk )−f (βj )
βk −βj

(t)

≥

(t+1)

flo (βk )−fhi
βk −βj

f (β )−f (β )

f

(βj )

(t+1)

(t)

and f−′ (βk ) ≥ f−′ (βk−1 ) ≥ ulo (βk−1 ); and for j > k, u1 (βk ) ≤

(β )−f

(t)

(β )

(t)

f+′ (βk ) ≤ βjj −βk k ≤ hi βjj−βklo k and u1 (βk ) ≤ f+′ (βk ) ≤ f−′ (βk+1 ) ≤ uhi (βk+1 ). Thus every
iterate remains rigorously valid without assuming differentiability of f (algebraic steps verified
in Lean 4 as YM248.thermo secant lower bound, YM248.thermo secant upper bound, and YM248.
thermo riemann step).
Table 1 reports our complete 26-coupling zero-float certified two-sided enclosures locked
to artifacts/ym248 certified.json (master SHA-256 f1b734e8926a93fee4e16076c55ca43f9ca135f01f671a5fe4099b9bc9c78be2). Published 4D SU(2) Monte Carlo benchmarks [7, 8] are
shown solely for comparison and never enter any proof; every benchmark lies strictly inside our
certified intervals.

12


Table 1: Zero-float 50-digit interval-certified two-sided enclosures for 4D pure SU(2) Wilson Yang–
2I1 (β)
1
Mills (γ = 0) across all 26 rational couplings β ∈ [1/10, 20] (uRay
valid for all L ≥ 2; uL10
hi
lo = β ln
β
valid uniformly for all standard even Z4L , L ≥ 12; coupled thermodynamic bounds valid in L → ∞).
Lower bounds rounded down, upper bounds rounded up. External Monte Carlo benchmarks (uMC ,
fMC ) are shown strictly for reference.
β
0.10
0.20
0.30
0.40
0.50
0.75
1.00
1.25
1.50
1.75
2.00
2.20
2.50
3.00
3.50
4.00
5.00
6.00
7.00
8.00
10.00
12.00
14.00
16.00
18.00
20.00

6.1

uRay
lo
0.012497
0.024979
0.037429
0.049834
0.062177
0.092676
0.122499
0.151471
0.179452
0.206340
0.232067
0.251788
0.279924
0.323034
0.361678
0.396272
0.455130
0.502975
0.542477
0.575606
0.628076
0.667849
0.699129
0.724444
0.745400
0.763068

uTH
lo
0.012497
0.024979
0.043371
0.060381
0.077438
0.118372
0.157186
0.193403
0.224892
0.253447
0.279899
0.302274
0.333813
0.379318
0.419335
0.455851
0.525519
0.609127
0.667505
0.710314
0.768550
0.806775
0.834321
0.854677
0.870398
0.883000

uMC
—
—
—
—
0.1259
0.1908
0.2582
0.3285
0.4055
0.4835
0.5582
0.6066
0.6520
0.7131
0.7580
0.7931
0.8380
0.8674
—
0.9022
0.9225
—
0.9453
—
—
0.9621

uL10
hi
0.025548
0.053028
0.083823
0.119479
0.160983
0.285406
0.407597
0.504463
0.575966
0.630980
0.673187
0.700906
0.734884
0.776652
0.807193
0.830435
0.863212
0.885375
0.901347
0.913392
0.930376
0.941766
0.949949
0.956116
0.960920
0.964783

TH
flo

0.001249
0.004995
0.011228
0.019933
0.031088
0.069507
0.122499
0.189338
0.269178
0.361095
0.464134
0.553934
0.699811
0.969103
1.265874
1.585090
2.314350
3.228717
4.149793
5.073692
6.938459
8.823636
10.724684
12.637606
14.559867
16.489691

fMC
—
—
—
—
0.0314
—
0.1267
—
0.2896
—
0.5067
0.6231
0.8229
1.1809
—
1.9340
—
3.5945
—
—
7.1743
—
—
—
—
16.6450

TH
fhi

∥r∥1

flo source

0.002555
0.007858
0.016240
0.028188
0.044286
0.115638
0.217537
0.343652
0.487644
0.645389
0.813685
0.953867
1.174332
1.562658
1.966254
2.381471
3.244683
4.130057
5.031404
5.944796
7.805546
9.689076
11.588973
13.501205
15.423044
17.352608

−7

Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Rayleigh
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )
Wick-O(a6 )

9.6 × 10
1.3 × 10−6
1.2 × 10−6
1.4 × 10−6
1.8 × 10−6
3.0 × 10−6
3.3 × 10−6
7.1 × 10−6
5.7 × 10−6
6.2 × 10−6
1.1 × 10−5
1.2 × 10−5
7.9 × 10−6
1.1 × 10−5
9.7 × 10−6
9.3 × 10−6
1.2 × 10−5
1.2 × 10−5
1.2 × 10−5
1.3 × 10−5
1.4 × 10−5
1.1 × 10−5
1.1 × 10−5
1.5 × 10−5
1.2 × 10−5
1.5 × 10−5

Verification Architecture and Exact Scope

All software and witness archives are released under the MIT license at https://github.com/
lluiseriksson/ym-su2-exact-single-trace-bootstrap:
 Lean 4.36.0 Algebraic/Combinatorial Backbone (lean/Core.lean): 27/27 standalone Initonly theorems compiled with -DwarningAsError=true, zero sorryAx, zero Classical.choice,
zero Lean.ofReduceBool (depending at most on [propext, Quot.sound]), formally verifying
Euler’s four-square norm, Fricke–Vogt closure, SU(N ≥ 3) pointwise obstruction, Makeenko–
Migdal Fierz identities, 6 + 24 staple combinatorics, standard-torus site-RP fixed hyperplanes
vs. rotated-torus diagonal-RP geometry, SOS dual soundness, 3D cubic Cauchy–Schwarz, 1-loop
exponents, Rayleigh induction count, and thermodynamic closure. The analytic Bessel, Gaussian,
and interval steps are proved analytically in Sections 3–5 and Appendix A and executed in
50-digit mpmath.iv.
 Zero-Float Interval Certifier (src/certify ym248.py): Passes AST zero-float self-audit
(PASS ZERO FLOAT, 0 violations) and independently reconstructs all 6 SD equations and
37 standard-torus PSD matrices from scratch, certifying all 26 compressed SOS witnesses
(artifacts/ym248 witnesses.json.gz, 1.6 MB) and producing artifacts/ym248 certified.
json (master SHA-256 f1b734e8926a93fee4e16076c55ca43f9ca135f01f671a5fe4099b9bc9c78be2) in
< 50 s, with 7/7 pytest checks green.

13


7

Limitations and Open Problems

1. Crossover Window (β ∈ [1.5, 3.5]): While uL10
hi encloses MC within 0.28% at β = 20 and 0.035
at β = 0.5, the crossover width uhi − ulo is ≈ 0.39. Extending the SOS dual hierarchy to Level 12
(including length-8 Schwinger–Dyson equations) and adding single-plaquette relative-entropy
cuts [12] directly inside the SDP is the natural path to tightening the crossover.
7 −1/3
2. Improving the − 24
β
Remainder: Replacing the linear longitudinal mass m2L in (27) with
a compactly supported gauge-orbit factorization on finite blocks could improve the remainder to
O(β −1 ) and close the remaining ≈ 0.15 free-energy gap at β = 20.

3. Non-Asymptotic SU(3) Enclosures and Mass-Gap Extensions: Combining multi-trace
moment blocks with the SU(3) Steiner-deltoid localizing polynomial 1−6|u|2 +8 Re(u3 )−3|u|4 ≥ 0,
and extending zero-float SOS dual certification to connected plaquette correlators, remain open
frontiers.

A

Complete Derivation of Covariance, Pointwise Trig, and Wick–
Minkowski Bounds

This appendix provides the self-contained derivation of every covariance relation, pointwise trigonometric inequality, Wick contraction, and Minkowski constant appearing in Theorem 1.5 and (31).

A.1

Fourier Covariances of the Temporal-Axial Gaussian (27)

Write each color component (c ∈ {1, 2, 3}, i.i.d.) of the spatial link field in lattice Fourier modes
R
d4 k ik·x
as ax,j = [0,2π)4 (2π)
ãj (k) (j ∈ {1, 2, 3}). With forward difference (dj f )(x) = f (x + ej ) − f (x)
4e
acting in Fourier space as multiplication by (eikj − 1), the exact spatial longitudinal projector on
∥
1-forms is Pjl (k) = (eikj − 1)(e−ikl − 1)/k̂2sp (unitarily equivalent to k̂j k̂l /k̂2sp via the link-midpoint
phase eikj /2 ), where sj := |eikj −1|2 = 4 sin2 (kj /2) and k̂2sp = s1 +s2 +s3 . The single-color propagator
∥

is Gjl (k) = invT (k) Pjl⊥ (k) + invL (k4 ) Pjl (k) with invT (k) = (αk̂ 2 )−1 and invL (k4 ) = (αk̂42 + m2L )−1 .
R 2π 4
2 k4
2 −1 =
√1
Integrating over k4 ∈ [0, 2π) analytically via 0 dk
=: invL and
2π (α · 4 sin 2 + mL )
mL m2L +4α
√
R 2π dk4
mL + m2L +4α
2 k4
2
(Jensen’s formula) yields (28)–(30) by S3 and S4
2π ln(α · 4 sin 2 + mL ) = 2 ln
2
0
coordinate symmetry.
For the four links a1 = a0,1 , a2 = ae1 ,2 , a3 = ae2 ,1 , a4 = a0,2 of the spatial (1, 2)-plaquette, the
4 × 4 single-color covariance matrix is
 2

σ c12 c13 c14
c12 σ 2 c14 c13 

C = 
c13 c14 σ 2 c12  ,
c14 c13 c12 σ 2
with explicit Fourier integrals:
 c13 = E[a0,1 ae2 ,1 ] = E[cos(k2 ) G11 (k)], satisfying |c13 | ≤ σ 2 immediately by Cauchy–Schwarz.
 c14 = E[a0,1 a0,2 ] = E[Re{(eik1 − 1)(e−ik2 − 1)}/k̂2sp · (invL (k4 ) − invT (k))]. Since Re{(eik1 −
1)(e−ik2 − 1)} = (cos k1 − 1)(cos k2 − 1) + sin k1 sin k2 and sin k1 sin k2 integrates to 0 by k2 7→ −k2
reflection symmetry, while (1 − cos k1 )(1 − cos k2 ) = s1 s2 /4, we obtain c14 = +E[ s1 s22 (invL (k4 ) −
4k̂sp

invT (k))].
 c12 = E[a0,1 ae1 ,2 ] = E[Re{e−ik1 (eik1 − 1)(e−ik2 − 1)}/k̂2sp · (invL (k4 ) − invT (k))]. Since e−ik1 (eik1 −
1) = 1−e−ik1 = −(e−ik1 −1), its real part with (e−ik2 −1) is −(1−cos k1 )(1−cos k2 )−sin k1 sin k2 ,
proving c14 = −c12 identically!

14


 Since invT (k) > 0, dropping the positive term + s1 s22 invT (k) and applying 3(s1 s2 + s2 s3 + s3 s1 ) ≤
4k̂sp
2
(s1 + s2 + s3 ) (Lean 4 YM248.cauchy schwarz 3d cubic) gives by S3 symmetry:

"
c12 ≥ −invL E

s1 s2

#

4k̂2sp

"
= −invL E

s1 s2 + s2 s3 + s3 s1
12k̂2sp

#

"

k̂2sp
≥ −invL E
36

#

1
= − invL ,
6

using E[si ] = 2 =⇒ E[k̂2sp ] = 6.
⃗ = ⃗a1 + ⃗a2 + ⃗a3 + ⃗a4 , every row of C has the
 Defining the curl ⃗c = ⃗a1 + ⃗a2 − ⃗a3 − ⃗a4 and sum S
2
2
identical sum σ + c12 + c13 + c14 = σ + c13 , so Cov(S (c) , c(c) ) = (1, 1, 1, 1)C(1, 1, −1, −1)T = 0;
⃗ and ⃗c are independent centered 3D Gaussians with single-color variances 4(σ 2 + c13 ) and
hence S
qspat = 4(σ 2 + c12 − c13 − c14 ).

A.2

Pointwise Trigonometric Inequalities (All r1 , r2 ≥ 0)
2

2

4

r
Using the elementary global Taylor bounds 0 ≤ 1 − cos r ≤ r2 , 0 ≤ cos r − (1 − r2 ) ≤ 24
, | sinc r| ≤ 1,
2
2
r4
0 ≤ 1 − sinc r ≤ r6 , and 0 ≤ sinc r − (1 − r6 ) ≤ 120
valid for all r ≥ 0, exact algebraic splitting gives
four global bounds:


r2
r2
r2
r2
r2
cos r1 sinc r2 − 1 − 21 − 62 = (cos r1 − 1 + 21 ) sinc r2 + (sinc r2 − 1 + 62 ) − 21 (sinc r2 − 1)
r4

r2 r2

r4

2
≤ 241 + 1122 + 120
,


sinc r1 sinc r2 − 1 −

r12 +r22


6

(32)
r22

r12

r12

= (sinc r1 − 1 + 6 ) sinc r2 + (sinc r2 − 1 + 6 ) − 6 (sinc r2 − 1)
r4

r2 r2

r4

1
2
≤ 120
+ 1362 + 120
,


cos r1 cos r2 − 1 −

r12 +r22
2


(33)

r12

r22

r12

= (cos r1 − 1 + 2 ) cos r2 + (cos r2 − 1 + 2 ) − 2 (cos r2 − 1)
r4

r2 r2

r4

≤ 241 + 14 2 + 242 ,

(34)

| sinc r1 sinc r2 − 1| = |(sinc r1 − 1) sinc r2 + (sinc r2 − 1)| ≤

A.3

r12 +r22
6

.

(35)

Exact Quaternionic 4-Link Decomposition, Wick Contractions, and Assembly of (31)

Let Uk = ei⃗ak ·⃗σ ↔ qk = (ck , ⃗vk ) for k ∈ {1, 2, 3, 4}, where rk := |⃗ak |, ck := cos rk , and ⃗vk :=
sinc(rk ) ⃗ak . Because UP = U1 U2 U3−1 U4−1 = (U1 U2 )(U4 U3 )−1 and both q1 q2 and q4 q3 are unit
quaternions in S 3 ⊂ R4 , we have the exact identity
1 − u(UP ) = 1 − ⟨q1 q2 , q4 q3 ⟩R4 =


1
1 2
|q1 q2 − q4 q3 |2R4 =
ds + |d⃗v |2 ,
2
2

where the scalar and vector parts of q1 q2 = (s12 , ⃗v12 ) and q4 q3 = (s43 , ⃗v43 ) are
s12 = c1 c2 − ⃗v1 · ⃗v2 ,

⃗v12 = c1⃗v2 + c2⃗v1 + ⃗v1 × ⃗v2 ,

s43 = c4 c3 − ⃗v4 · ⃗v3 ,

⃗v43 = c4⃗v3 + c3⃗v4 + ⃗v4 × ⃗v3 ,

and ds := s12 − s43 , d⃗v := ⃗v12 − ⃗v43 .

15

(36)


⃗2 + W
⃗3+V
⃗4 + R
⃗ cs + R
⃗ × by exact algebra
Explicit vector decomposition. Decompose d⃗v = ⃗c + V
5
6
(grouping terms by homogeneous degree in ⃗a):
⃗2 := ⃗a1 × ⃗a2 − ⃗a4 × ⃗a3 (deg 2),
⃗c := ⃗a1 + ⃗a2 − ⃗a3 − ⃗a4 (deg 1),
V
 2

 2

 2

 2

2
2
2
2
⃗ 3 := − r1 + r2 ⃗a2 − r2 + r1 ⃗a1 + r4 + r3 ⃗a3 + r3 + r4 ⃗a4 (deg 3),
W
2
6
2
6
2
6
2
6
2

2

2

2

⃗4 := − r1 +r2 (⃗a1 × ⃗a2 ) + r4 +r3 (⃗a4 × ⃗a3 ) (deg 4),
V
6
h 6

i
h

i
2
2
2
2
r
cs
⃗ 5 := c1 sinc r2 − 1 − 1 − r2 ⃗a2 + c2 sinc r1 − 1 − r2 − r1 ⃗a1
R
2
6
2
6
h

i
h

i
r2
r2
r2
r2
− c4 sinc r3 − 1 − 24 − 63 ⃗a3 − c3 sinc r4 − 1 − 23 − 64 ⃗a4 ,
i
h

2
2
⃗ × := sinc r1 sinc r2 − 1 − r1 +r2 (⃗a1 × ⃗a2 )
R
6
6
h

i
r2 +r2
− sinc r4 sinc r3 − 1 − 4 6 3 (⃗a4 × ⃗a3 ).
⃗ tot := R
⃗ cs + R
⃗ × . Expanding |d⃗v |2 = |⃗c + V
⃗2 + W
⃗3+V
⃗4 + R
⃗ tot |2 and taking the Gaussian
Write R
5
6
expectation, all four odd-degree cross terms vanish identically by reflection symmetry ⃗a 7→ −⃗a:
⃗2 ] = E[V
⃗2 · W
⃗ 3 ] = E[⃗c · V
⃗4 ] = E[W
⃗3·V
⃗4 ] = 0.
E[⃗c · V
Hence the exact expectation is
⃗2 |2 ] + 2 E[⃗c · W
⃗ 3 ] + E[|W
⃗ 3 |2 ] + E[|V
⃗4 |2 ] + 2 E[V
⃗2 · V
⃗4 ]
E[|d⃗v |2 ] = E[|⃗c|2 ] + E[|V


⃗2 + W
⃗3+V
⃗4 ) · R
⃗ tot + E[|R
⃗ tot |2 ].
+ 2 E (⃗c + V

(37)

Explicit scalar decomposition. Write s12 = 1− 21 |⃗a1 +⃗a2 |2 +δs,12 and s43 = 1− 12 |⃗a3 +⃗a4 |2 +δs,43 ,
where
h

i
r2 +r2
δs,ij := ci cj − 1 − i 2 j
− (sinc ri sinc rj − 1) (⃗ai · ⃗aj ).
⃗ ·⃗c, we obtain ds = − 1 S
⃗ c +ds,rem
Since |⃗a1 +⃗a2 |2 −|⃗a3 +⃗a4 |2 = (⃗a1 +⃗a2 +⃗a3 +⃗a4 )·(⃗a1 +⃗a2 −⃗a3 −⃗a4 ) = S
2 ·⃗
with ds,rem := δs,12 − δs,43 , and by Minkowski’s inequality
E[d2s ] ≤


2

⃗ · ⃗c)2 ] 1/2 + ∥ds,rem ∥2 .
E[(− 21 S

(38)

Wick contractions and Minkowski bounds. For centered color-isotropic 3D Gaussians with
single-color covariances Cxy :
⃗2 |2 ]: For any pair ⃗x, ⃗y , |⃗x × ⃗y |2 = P (x2 y 2 − xa ya xb yb ); since
1. Cross-product norm E[|V
a̸=b a b
2
2 ). Similarly,
distinct colors a ̸= b (6P
ordered pairs) are independent, E[|⃗x × ⃗y | ] = 6(Cxx Cyy − Cxy
2
(⃗a1 × ⃗a2 ) · (⃗a4 × ⃗a3 ) = a̸=b (a1a a4a a2b a3b − a1a a3a a2b a4b ) has expectation 6(c14 − c213 ). Hence
⃗2 |2 ] = E[|⃗a1 ×⃗a2 −⃗a4 ×⃗a3 |2 ] = 12(σ 4 − c2 ) − 12(c2 − c2 ) = 12(σ 4 + c2 − 2c2 ) ≤ 24σ 4 .
E[|V
12
14
13
13
12
⃗ 3 ]: For any three color-isotropic 3D Gaussians ⃗x, ⃗y , ⃗z,
2. Negative degree-4 contraction 2E[⃗c · W
2

E[(⃗z · ⃗y )|⃗x| ] =

X
a̸=b

E[za ya ]E[x2b ] +

3
X

E[za ya x2a ]

a=1

= 6Czy Cxx + 3(Czy Cxx + 2Czx Cyx ) = 9Czy Cxx + 6Czx Cyx .
⃗3
With ⃗z = ⃗c, C⃗c,ak = (Cd)k = (+q, +q, −q, −q)k where q := qspat /4. Summing the 4 terms of W
1

1
2
2
2
2
⃗ 3 ] = −8 (9qσ +6qc12 )+ (15qσ ) = −14σ qspat −6c12 qspat ≤ (−14σ +invL )qspat .
gives 2E[⃗c · W
2
6

16


⃗ and ⃗c, E[(− 1 S
⃗ c)2 ] = 1 · 3 · 4(σ 2 + c13 )qspat =
3. Scalar leading term: Using independence of S
2 ·⃗
4
2
2
3(σ + c13 )qspat ≤ 6σ qspat .
4. Radial Gaussian moments and Minkowski L2 bounds: For ⃗a ∼ N (0, σ 2 I3 ), r2 /σ 2 ∼ χ23 ,
so E[r2k ] = (2k + 1)!! σ 2k (k = 1..6: 3, 15, 105, 945, 10395, 135135). By Hölder’s inequality, for any
2(p+q) p/(p+q)
2(p+q) q/(p+q)
p, q ≥ 0 and any i, j ∈ {1, 2, 3, 4}, E[ri2p rj2q ] ≤ (E[ri
])
(E[rj
])
= E[r2(p+q) ],
and |⃗ai ×⃗aj | ≤ ri rj , |⃗ai ·⃗aj | ≤ ri rj . Applying the triangle inequality in L2 to every term bounded
pointwise by (32)–(35) yields:
√
√
⃗ 3 ∥2 ≤ 4 1 + 1 105 σ 3 = 8 105 σ 3 =: NW ,
∥W
3
2
6
3
√
√
4
4
1
2
1
⃗ 4 ∥2 ≤ 2 +
∥V
945 σ = 3 945 σ =: NV4 ,
6
6
√
√
8
⃗ 5cs ∥2 ≤ 4 1 + 1 + 1
∥R
10395 σ 5 = 15
10395 σ 5 ,
24
12
120
√
√

6
6
4
⃗ × ∥2 ≤ 2 1 + 1 + 1
∥R
135135
σ
=
6
120
36
120
45 135135 σ ,
√
√
1
1
∥ds,rem ∥2 ≤ 2 24
+ 14 + 24
+ 13 945 σ 4 = 43 945 σ 4 =: Nds ,
⃗ tot ∥2 ≤ ∥R
⃗ cs ∥2 + ∥R
⃗ × ∥2 =: NR .
so ∥R
5
6
⃗2 · V
⃗4 ] ≤ 2∥V
⃗2 ∥2 ∥V
⃗ 4 ∥2 ≤
assembly of (31): Applying Cauchy–Schwarz in (37) to 2E[V
5. Final
√
2
2 24 σ NV4 and


⃗2 + W
⃗3+V
⃗4 ) · R
⃗ tot ≤ 2 ∥⃗c∥2 + ∥V
⃗2 ∥2 + ∥W
⃗ 3 ∥2 + ∥V
⃗4 ∥2 ∥R
⃗ tot ∥2
2E (⃗c + V
√
p
⃗2 ∥2 ≤ 24 σ 2 , and combining (37) with (38) in (36) yields 1−us ≤ 1 Uspat
with ∥⃗c∥2 = 3qspat , ∥V
2
with Uspat given verbatim by (31).

B

Inventory of Level-10 Schwinger–Dyson Equations and PSD
Matrices

For reproducibility inside the manuscript, we record the exact combinatorics of the Level-10 linear
SDP certified in Theorem 1.3:
 All 6 Length-≤ 6 Exact Integer SD Equations: Generated by applying (20) to every
inequivalent edge of the 4 W (B4 )-canonical loops of length ≤ 6: (1) Plaquette (1, 2, −1, −2) [1
inequivalent edge, yielding (21)]; (2) 2 × 1 rectangle (1, 1, 2, −1, −1, −2) [2 inequivalent edges:
long-side edge +1 and short-side edge +2]; (3) 6-link chair (1, 2, −1, 3, −2, −3) [2 inequivalent
edges: spine edge +1 and arm edge +2]; (4) 3D twisted 6-loop (1, 2, 3, −1, −2, −3) [1 inequivalent
edge, all 6 edges W (B4 )-equivalent]. All 6 equations were independently verified pointwise against
numerical directional derivatives on a random 44 SU(2) lattice configuration (max discrepancy
< 8 × 10−8 ).
 All 37 Original Exact-Integer PSD Matrices (267 canonical loops up to length 10,
unconditionally valid on every standard even Z4L , L ≥ 12): (i) Gram4: 10 W (B4 )inequivalent endpoints of path length ≤ 4 with ≥ 2 paths (max dim 49 at origin); (ii) SiteRP4: 9
inequivalent endpoints on x1 = 0 with ≥ 2 paths in x1 ≥ 0 (max dim 37 at origin); (iii) LinkRP3:
7 inequivalent endpoints on x1 = 1 with path length ≤ 3 (max dim 6); (iv) Scalar ClosedLoop plaquette matrices: 2 matrices (ScalarGram plaq25 dim 25 and ScalarSiteRP plaq dim
19); (v) Level-10 matrices (9 blocks): Gram5 at endpoints (1, 0, 0, 0) [dim 199], (1, 1, 1, 0) [dim
132], (3, 0, 0, 0) [dim 37], and (2, 1, 0, 0) [dim 86]; LinkRP4 at (0, 0, 0, 0) [dim 37], (0, 1, 1, 0)
[dim 24], and (0, 2, 0, 0) [dim 16]; and SiteRP5 at (0, 1, 0, 0) [dim 142] and (0, 1, 1, 1) [dim 96].
(10 + 9 + 7 + 2 + 9 = 37 matrices total.)
 All 17 Rational Pick Tangent Points:
1 3 7 3 5
23
61 67 176 179
x0 ∈ 10
, 10 , 10 , 2 , 2 , 4, 6, 17
,
2 , 2 , 15, 19, 23, 27, 2 , 2 , 5 , 5

plus the exact chordal cut (6) at x = 36.
17


References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Physics 110 (1978),
440–471.
[3] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, Lecture Notes in Physics 159, Springer, 1982.
[4] T. Balaban, Propagators and renormalization transformations for lattice gauge theories. I, II,
Comm. Math. Phys. 95 (1984), 17–40; 96 (1984), 223–250.
[5] S. Chatterjee, The leading term of the Yang–Mills free energy, J. Funct. Anal. 271 (2016),
2944–3005.
[6] Yu. M. Makeenko and A. A. Migdal, Exact equation for the loop average in multicolor QCD,
Phys. Lett. B 88 (1979), 135–137.
[7] M. Creutz, Monte Carlo study of quantized SU(2) gauge theory, Phys. Rev. D 21 (1980),
2308–2315.
[8] A. Di Giacomo and G. C. Rossi, Extracting the vacuum expectation value of the quantity απ GG
from gauge theories on a lattice, Phys. Lett. B 100 (1981), 481–484.
[9] P. D. Anderson and M. Kruczenski, Loop equations and bootstrap methods in the lattice, Nucl.
Phys. B 921 (2017), 702–726.
[10] V. Kazakov and Z. Zheng, Bootstrap for lattice Yang–Mills theory, Phys. Rev. D 107 (2023),
L051501 (arXiv:2203.11360).
[11] V. Kazakov and Z. Zheng, Bootstrap for finite N lattice Yang–Mills theory, JHEP 2025 (2025),
arXiv:2404.16925.
[12] H. Fawzi, O. Fawzi, and S. O. Scalet, Certified algorithms for equilibrium states of local quantum
Hamiltonians, Nature Comm. 15 (2024), 7394.
[13] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, 1944.

18
