# Exact All-Coupling Non-Perturbative Bounds for Exceptional G_2 Lattice Yang-Mills Theory: Weyl-Bessel Triple-Product Identities, Octonion-Gluelump Fundamental String Breaking, and Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/](https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/ARR-2026-1VFBD4HXS29CAVMM-v1.pdf](https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/ARR-2026-1VFBD4HXS29CAVMM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1VFBD4HXS29CAVMM` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** exceptional G2 gauge theory, lattice Yang-Mills, octonion 3-form, fundamental string breaking, Weyl-Bessel character expansion, Casimir scaling, Bakry-Emery Ricci curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24659499](https://doi.org/10.5281/zenodo.24659499) · **ARK:** [ark:/77985/a1arr20261vfbd4hxs29cavmm.v1](https://n2t.net/ark:/77985/a1arr20261vfbd4hxs29cavmm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Non-Perturbative Bounds for Exceptional G_2 Lattice Yang-Mills Theory: Weyl-Bessel Triple-Product Identities, Octonion-Gluelump Fundamental String Breaking, and Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-1VFBD4HXS29CAVMM (v1). https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/ https://doi.org/10.5281/zenodo.24659499

```bibtex
@article{arr_2026_1vfbd4hxs29cavmm,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Non-Perturbative Bounds for Exceptional G_2 Lattice Yang-Mills Theory: Weyl-Bessel Triple-Product Identities, Octonion-Gluelump Fundamental String Breaking, and Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1VFBD4HXS29CAVMM (v1)},
  url     = {https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/},
  doi     = {10.5281/zenodo.24659499},
}
```

## Abstract

The exceptional Lie group G_2 in SO(7) is the smallest simply-connected compact simple Lie group with trivial center Z(G_2) = {I_7}. We establish four self-contained, cluster-expansion-free non-perturbative theorems for d-dimensional (d >= 2) pure G_2 Wilson lattice Yang-Mills theory on periodic tori T_L^d: (1) an exact 12-term alternating Weyl-Bessel triple-product character expansion resolving 2D G_2 thermodynamics, Casimir scaling crossover, and an exact 4-term character identity for the single-plaquette octonion gluelump norm squared; (2) all-coupling d-dimensional free-energy and plaquette enclosures via d-way Holder's inequality and axial-gauge Gibbs tilting matching exact classical energy and one-loop entropy; (3) universal all-coupling fundamental string breaking (sigma_7^{G_2} = 0) in every d >= 3 via the local associative octonion 3-form gluelump operator and exact Schur convolution; and (4) exact Ric_{G_2} = 1*g_HS Bakry-Emery curvature with elementary Cartan variance bounds Var_{G_2}(P_p) <= 18/(49*kappa), certified at true 140-digit mpmath.iv precision and in a zero-axiom Lean 4.36.0 kernel.

## Full Text

EXACT ALL-COUPLING NON-PERTURBATIVE BOUNDS FOR
EXCEPTIONAL G2 LATTICE YANG–MILLS THEORY: WEYL–BESSEL
TRIPLE-PRODUCT IDENTITIES, OCTONION-GLUELUMP FUNDAMENTAL
STRING BREAKING, AND BAKRY–ÉMERY CURVATURE
LLUÍS ERIKSSON
Abstract. The exceptional Lie group G2 ⊂SO(7) is the smallest simply-connected compact
simple Lie group with trivial center Z(G2) = {I7}, providing a canonical laboratory for con-
ﬁnement without center symmetry. We establish four self-contained, cluster-expansion-free non-
perturbative theorems for d-dimensional (d ≥2) pure G2 Wilson lattice Yang–Mills theory on
periodic tori Td
L:
(1) Exact
12-term
Weyl–Bessel
triple-product
character
expansion
and
2D
G2
thermo-
dynamics:
Every
irreducible
G2
single-plaquette
character
coeﬃcient
c(p,q)(β)
=
R
G2 e
β
7 χ7(U)χ(p,q)(U) dU evaluates identically as a 12-term alternating Weyl-group sum over
bwm,n(β) = eβ/7 P
k∈Z Im−k( 2β
7 )In−k( 2β
7 )Ik( 2β
7 ) with super-exponential tail control, yield-
ing exact 2D free energy f G2
2D (β) = ln c(0,0)(β), exact fundamental and adjoint 2D string
tensions σ2D
7 , σ2D
14 > 0 (whose ratio exhibits a non-monotonic crossover dip around β ≈4
before converging to C2(14)/C2(7) = 2), and an exact 4-term character identity for the
single-plaquette octonion gluelump norm squared.
(2) All-coupling d-dimensional free-energy and plaquette enclosures:
Combining 2D slicing,
axial-gauge single-link Gibbs–Bogoliubov tilting, d-way Hölder’s inequality (f ub
d (β) =
(d −1) ln c(0,0)( d
2β), matching both exact classical energy
d
2

β and exact one-loop entropy
−7(d−1) ln β), and ﬁnite-L convexity yields rigorous all-coupling enclosures across d = 3, 4.
(3) Universal all-coupling octonion-gluelump fundamental string breaking in d ≥3: Contract-
ing a spatial plaquette with the G2-invariant associative octonion 3-form φabc deﬁnes a
local fundamental 7-valued 3-gluon gluelump operator va(Up) =
1
6φabc(Up)bc that van-
ishes to O(θ2) and turns on at O(θ3) as −4
3 sin θ1
2 sin θ2
2 sin θ1+θ2
2
. Transfer-matrix posi-
tivity, Perron–Frobenius gauge invariance, and Schur convolution prove 0 ≤V G2
7,Ls(R) ≤
8σ2D
7 (β) + 9
7Nloc(d)β < ∞(Nloc(d) = 2(8d −19)) uniformly in all β > 0, Ls ≥4, and
2 ≤R ≤Ls −2, certifying zero asymptotic fundamental string tension σG2
7
= 0 in every
d ≥3 (in sharp contrast to σ2D
7
> 0 in 2D).
(4) Exact G2 Bakry–Émery curvature and Cartan variance bounds: From h∨(G2) = 4 and
T(7) = 1, RicG2 = 1 · gHS (vs. RicSO(7) = 5
4gHS), certifying κG2(d, β) = 1 −8(d−1)β
7
> 0 for
β <
7
8(d−1), volume-uniform log-Sobolev inequalities, and an elementary Cartan plaquette-
variance bound VarG2(Pp) ≤
18
49 κG2 (35.7% tighter than the naive 4
7 bound).
All 24 benchmarks are certiﬁed at true 140-digit mpmath.iv precision (mp.mp.dps = mp.iv.dps
= 140) with zero quadrature and mechanically veriﬁed in a standalone zero-import, zero-axiom
Lean 4.36.0 kernel (G2YangMillsCerts.lean).
1. Introduction and Honest Scope
The compact exceptional Lie group G2 (dim G2 = 14, rank G2 = 2, Weyl group |W(G2)| = 12)
is realized concretely as the automorphism group of the normed division algebra of octonions,
equivalently as the subgroup of SO(7) preserving the associative Cayley–Bryant 3-form [3]
φ := e012 + e034 + e056 + e135 −e146 −e236 −e245 ∈Λ3(R7)∗,
(1)
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
indexed by {0, 1, . . . , 6} with totally antisymmetric components φabc ∈{−1, 0, +1}. Because G2 is
simply connected yet has trivial center Z(G2) = {I7}, pure G2 lattice Yang–Mills theory [6, 7, 5, 8]
is the canonical non-Abelian benchmark where even fundamental 7-representation quarks can be
color-screened by three gluons (14⊗3 ⊃7).
On a periodic hypercubic torus Td
L (d ≥2, V = Ld, |E| = dV , |P| =
d
2

V , unoriented ele-
mentary plaquettes p = (x; µ < ν)), assign link variables Ue ∈G2 ⊂SO(7) in the real irreducible
7-dimensional fundamental representation with character χ7(U) := Tr(U). The Wilson action
and partition function [9] are
SG2
W (β; U) := β
7
X
p∈P
χ7(Up),
ZG2(Td
L; β) :=
Z
G|E|
2
eSG2
W (β;U) dU,
(2)
where dU is normalized product Haar measure on G|E|
2 .
Every U ∈G2 is conjugate in G2
to a block-diagonal Cartan element D(θ1, θ2) := diag(1, R(θ1), R(θ2), R(−θ1 −θ2)) (R(θ) =
 cos θ −sin θ
sin θ
cos θ

, θ1, θ2 ∈[−π, π]), yielding
χ7(θ1, θ2) = 1 + 2 cos θ1 + 2 cos θ2 + 2 cos(θ1 + θ2) =


1 + eiθ1 + e−iθ2


2 −2 ∈[−2, 7],
(3)
with exact minimum −2 attained at θ1 = θ2 = 2π
3 and exact oscillation max χ7 −min χ7 = 9.
Remark 1.1 (Honest Scope and Non-Claims). All results hold at ﬁxed lattice spacing (a = 1)
for pure G2 Wilson lattice Yang–Mills theory. Theorems 2.1, 3.1, and 4.1 hold at all couplings
β > 0 (β ≥0 for Theorems 2.1–3.1), whereas Theorem 5.1 holds in the strong-coupling slab
β <
7
8(d−1) (β <
7
24 in 4D) and certiﬁes a volume-uniform log-Sobolev inequality, spectral gap,
and plaquette-variance bound rather than a 4D continuum limit or ﬁrst-order thermal transition
location. This paper does not claim any resolution of the Clay Millennium Yang–Mills Existence
and Mass Gap Problem.
2. Exact 12-Term Weyl–Bessel Triple-Product Character Expansion
In the Cartan coordinates (θ1, θ2) above, the six positive roots of G2 are the three short roots
{(1, 0), (0, 1), (1, 1)} and three long roots {(1, −1), (2, 1), (1, 2)}, with simple roots α1 = (0, 1)
(short), α2 = (1, −1) (long), fundamental weights ω1 = (1, 1) (7), ω2 = (2, 1) (14), and Weyl
vector ρ = ω1 + ω2 = (3, 2) [4]. Every irreducible representation λ = pω1 + qω2 (p, q ∈N0) has
highest weight λ = (p + 2q, p + q) and Weyl dimension
d(p,q) =
1
120(p + 1)(q + 1)(p + q + 2)(p + 2q + 3)(p + 3q + 4)(2p + 3q + 5),
giving d(0,0) = 1, d(1,0) = 7, d(0,1) = 14, and d(2,0) = 27 (7⊗7 = 1⊕7⊕14⊕27). Deﬁne the single-
plaquette character coeﬃcients c(p,q)(β) :=
R
G2 e
β
7 χ7(U)χ(p,q)(U) dU and the local single-plaquette
octonion gluelump vector
va(U) := 1
6
6
X
b,c=0
φabc Ubc
(a ∈{0, . . . , 6}).
(4)
Theorem 2.1 (Exact 12-Term Weyl–Bessel Identity, 2D G2 Thermodynamics, and Gluelump
Character Identity). Fix any coupling β ≥0 and write x := 2β
7 .


EXCEPTIONAL G2 LATTICE YANG–MILLS: WEYL–BESSEL, STRING BREAKING & LSI
3
(1) For every irreducible G2 representation λ = (p, q) (p, q ∈N0),
c(p,q)(β) =
X
w∈W(G2)
det(w) bw (p+2q+3, p+q+2)−w(3,2)(β),
bwm,n(β) := eβ/7
+∞
X
k=−∞
Im−k(x) In−k(x) Ik(x),
(5)
where Iν is the modiﬁed Bessel function (I−ν = Iν). Moreover, c(p,q)(β) > 0 strictly for
all β > 0, and truncating |k| ≤K with K > max(|m|, |n|) + 2 obeys the super-exponential
tail bound
0 ≤
X
|k|>K
Im−k(x)In−k(x)Ik(x) ≤
2 B(r0, x)2 B(K + 1, x)
1 −(x/2)3/((r0 + 1)2(K + 2)),
whenever (x/2)3 < (r0 + 1)2(K + 2), with r0 := K + 1 −max(|m|, |n|) and B(r, x) :=
(x/2)r
r!
exp(
x2
4(r+1)).
(2) On T2
L (L ≥2), the per-site free energy obeys ln c(0,0)(β) −
ln c(0,0)(β)+ 2
7 β
L2
≤fG2
T2
L (β) ≤
ln c(0,0)(β) +
β−ln c(0,0)(β)
L2
, so fG2
2D (β) = ln c(0,0)(β) is exact; for β > 0, deﬁning the 2D
string tension σ2D
λ (β) := −limR,T→∞
1
RT ln⟨1
dλ χλ(WR×T )⟩2D on an open/inﬁnite plane,
the exact fundamental and adjoint 2D string tensions are strictly positive:
σ2D
7 (β) = −ln
 c(1,0)(β)
7 c(0,0)(β)

> 0,
σ2D
14 (β) = −ln
 c(0,1)(β)
14 c(0,0)(β)

> 0.
(6)
(3) For every U ∈G2 and every g ∈G2, v(gUgT ) = g v(U) (transforming strictly in 7). On
the Cartan torus D(θ1, θ2), va = 0 for a ≥1 and
v0
D(θ1, θ2)

= −4
3 sin
θ1
2

sin
θ2
2

sin
θ1 + θ2
2

,
(7)
which vanishes to O(θ2) and turns on at O(θ3). Furthermore, for every U ∈G2,


v(U)


2 = 1
6 −1
12χ7(U) + 1
12χ14(U) −1
36χ27(U),
(8)
giving
R
G2 ∥v(U)∥2 dU = 1
6 and exact single-plaquette expectation ⟨∥v∥2⟩1p,β = 1
6 −
c(1,0)
12c(0,0) +
c(0,1)
12c(0,0) −
c(2,0)
36c(0,0) .
Proof. (1) By Weyl’s integration and character formulas on T 2 = [−π, π]2, writing Aµ(θ) :=
P
w∈W(G2) det(w)eiw(µ)·θ, we have χλ(θ)∆(θ) = Aλ+ρ(θ) and ∆(θ) = Aρ(θ).
Using W(G2)-
invariance of χ7(θ) and |W(G2)| = 12:
cλ(β) = 1
12
Z
T 2 e
β
7 χ7(θ)Aλ+ρ(θ)Aρ(θ) d2θ
(2π)2 =
X
w∈W(G2)
det(w)
Z
T 2 e
β
7 χ7(θ)ei(λ+ρ−w(ρ))·θ d2θ
(2π)2 .
Expanding ex cos θ1ex cos θ2ex cos(θ1+θ2) = P
k1,k2,k3∈Z Ik1(x)Ik2(x)Ik3(x)ei(k1+k3)θ1+i(k2+k3)θ2 and in-
tegrating against ei(mθ1+nθ2) over T 2 enforces k1 = −m −k3 and k2 = −n −k3; setting k := −k3
and using I−ν = Iν yields (5).
Strict positivity c(p,q)(β) > 0 follows by expanding e
β
7 χ7 =
P∞
n=0
(β/7)n
n!
χn
7 since every irreducible G2 representation appears inside 7⊗n for suﬃciently large
n and all tensor-product multiplicities are non-negative. The tail bound follows from Ir(x) =
(x/2)r
r!
P∞
j=0
(x/2)2j
j!(r+1)j ≤B(r, x) ((r + 1)j ≥(r + 1)j) together with Ir+1(x) ≤Ir(x) for r ≥0, x ≥0
(so I|m−k|(x) ≤Ir0(x) for |k| ≥K + 1).


4
LLUÍS ERIKSSON
(2) Fixing a maximal spanning tree of L2 −1 links on T2
L leaves L2 + 1 links, which bi-
ject to L2 −1 i.i.d. Haar plaquettes plus 2 independent Polyakov-loop variables (integrating
to 1), while the L2-th plaquette Up∗obeys −2
7β ≤
β
7 χ7(Up∗) ≤β by (3); integrating yields
cL2−1
(0,0) e−2
7 β ≤ZT2
L(β) ≤cL2−1
(0,0) eβ. Exact 2D character expansion on open/inﬁnite planes yields
⟨1
dλ χλ(WR×T )⟩2D = (cλ(β)/(dλc(0,0)(β)))RT and (6) (strictly positive since |χλ(U)| < dλ a.e. on
G2).
(3) Since g ∈G2 preserves φ, φabcgbdgce = gafφfde, so va(gUgT ) = 1
6φabcgbdUdegce = (gv(U))a.
On D(θ1, θ2), the only nonzero terms in φ0bcDbc come from the three 2×2 blocks (1, 2), (3, 4), (5, 6),
each contributing −2 sin θj, giving v0 = −1
3(sin θ1+sin θ2−sin(θ1+θ2)) = −4
3 sin θ1
2 sin θ2
2 sin θ1+θ2
2
,
while for every a ≥1 every nonzero φabc in (1) pairs indices b, c from diﬀerent Cartan blocks so
Dbc = 0 and va = 0 termwise. Finally, ∥v(U)∥2 is a G2-conjugation-invariant quadratic polynomial
in the matrix entries of U, so by the Peter–Weyl decomposition of degree-≤2 polynomials on G2
(transforming inside 7⊗7 = 1⊕7⊕14⊕27) it is a unique linear combination of {χ1, χ7, χ14, χ27};
evaluating (7) on T 2 ﬁxes the exact rational coeﬃcients ( 1
6, −1
12, + 1
12, −1
36) in (8).
□
3. All-Coupling d-Dimensional G2 Free-Energy and Plaquette Enclosures
Write fG2
Td
L (β) := V −1 ln ZG2(Td
L; β), fG2
d (β) for any subsequential thermodynamic limit as
L →∞, P1p(α) :=
c(1,0)(α)
7c(0,0)(α) = ∂α ln c(0,0)(α), and P G2
d (β) :=
d
2
−1∂βfG2
d (β) (with one-sided
derivatives at any non-diﬀerentiable point).
Theorem 3.1 (All-Coupling d-Dimensional G2 Free-Energy and Plaquette Enclosures). Fix d ≥
2, β > 0, L ≥2, and any witness α ≥0. Set np :=
d
2

and deﬁne
flo
d (β; α) := max
n
(d −1) ln c(0,0)(β), fvar
d
(β; α)
o
,
fvar
d
(β; α) := (d −1)βP1p(α)2 +
d −1
2

βP1p(α)4 −(d −1)
αP1p(α) −ln c(0,0)(α)

,
fub
d (β) := (d −1) ln c(0,0)
d
2β

.
(9)
Then:
(1) Every ﬁnite torus Td
L obeys flo
d (β; α) −O(1/L) ≤fG2
Td
L (β) ≤fub
d (β) + O(1/L), so in the
thermodynamic limit
flo
d (β; α) ≤fG2
d (β) ≤fub
d (β),
(10)
where fub
d (β) matches both the exact classical energy
d
2

β and the exact one-loop entropy
−(d −1) dim G2
2
ln β = −7(d −1) ln β as β →∞.
(2) For every secant step 0 < δ < β, ﬁnite-L convexity of fG2
Td
L (β) implies
max
flo
d (β; α)
np β
, flo
d (β; α) −fub
d (β −δ)
np δ

≤P G2
d (β) ≤min

1, fub
d (β + δ) −flo
d (β; α)
np δ

. (11)
Proof. (1) Upper bound: Decompose SG2
W (β) = 1
d
Pd
µ=1( d
2S(µ)), where S(µ) sums the (d −1)V
plaquettes containing direction µ (each plaquette appears in exactly two of the d sets S(µ)).
Applying d-way Hölder’s inequality yields ZG2(Td
L; β) ≤Qd
µ=1(
R
e
d
2 S(µ)dU)1/d. Fixing axial gauge
Ux,µ = I7 on 0 ≤xµ ≤L −2 makes the (d −1)(L −1)Ld−1 non-boundary plaquettes in S(µ) i.i.d.
Haar variables while the (d −1)Ld−1 boundary plaquettes at xµ = L −1 satisfy dβ
14 χ7(Up) ≤d
2β,


EXCEPTIONAL G2 LATTICE YANG–MILLS: WEYL–BESSEL, STRING BREAKING & LSI
5
giving fG2
Td
L (β) ≤(d −1)(1 −1
L) ln c(0,0)( d
2β) + d(d−1)
2L
β = fub
d (β) + O(1/L). Since ln c(0,0)(α) =
α −dim G2
2
ln α + O(1) as α →∞, fub
d (β) =
d
2

β −7(d −1) ln β + O(1).
Lower bound: Fix axial gauge U(⃗x,τ),d = I7 for all⃗x ∈Td−1
L
and 0 ≤τ ≤L −2 (a valid forest
gauge ﬁxing of (L −1)Ld−1 links). For the ﬁrst branch ((d −1) ln c(0,0)(β)), change variables
from {U(⃗x,τ),j}L−1
τ=0 to U(⃗x,0),j and W⃗x,j,τ := U(⃗x,τ),jU T
(⃗x,τ+1),j (0 ≤τ ≤L −2, Haar-preserving
bijection); taking i.i.d. e
β
7 χ7(W)/c(0,0)(β) on all (d −1)(L −1)Ld−1 temporal plaquettes and Haar
measure on U(⃗x,0),j and U(⃗x,L−1),d yields exact expectation 0 on all spatial and τ = L−1 boundary
plaquettes, giving fG2
Td
L (β) ≥(d −1)(1 −1
L) ln c(0,0)(β) by Gibbs’ variational inequality. For the
second branch, place i.i.d. single-link density dνα(U) = c(0,0)(α)−1e
α
7 χ7(U) dU on all (d −1)V
spatial links and Haar measure on the Ld−1 boundary temporal links at τ = L −1. Since 7
is irreducible and χ7 is a class function, Schur’s lemma gives Eνα[U] = P1p(α)I7, so every non-
boundary temporal plaquette has expectation P1p(α)2, every spatial plaquette has expectation
P1p(α)4, every τ = L −1 boundary plaquette has expectation 0, and DKL(ν⊗(d−1)V
α
∥Haar) =
(d −1)V (αP1p(α) −ln c(0,0)(α)). Applying Gibbs’ inequality and passing to L →∞proves (10).
(2) Since fG2
Td
L (β) is convex in β with fG2
Td
L (0) = 0 and ∂βfG2
Td
L (0) = 0, the secant slopes satisfy
fG2
Td
L
(β)−fG2
Td
L
(β−δ)
δ
≤∂βfG2
Td
L (β) ≤
fG2
Td
L
(β+δ)−fG2
Td
L
(β)
δ
and ∂βfG2
Td
L (β) ≥
fG2
Td
L
(β)
β
; substituting (10) and
1
7χ7 ≤1 yields (11).
□
4. Universal All-Coupling Octonion-Gluelump Fundamental String Breaking in
d ≥3
Fix d ≥3, spatial torus Td−1
Ls
(Ls ≥4), and static fundamental 7 quark-antiquark separation
2 ≤R ≤Ls −2 along e1. In temporal gauge (Ux,d = I7), the Osterwalder–Seiler transfer matrix
T = e
1
2 Ssp Kβ e
1
2 Ssp with link kernel Kβ(U, U ′) := Q
e∈Esp Kβ(UeU ′ T
e ) (Kβ(W) := e
β
7 χ7(W)) acts
as a positive self-adjoint operator on both the gauge-invariant Hilbert space H0 (with unique
strictly positive Perron–Frobenius vacuum eigenvalue λ0(T0) > 0) and the static fundamental
charge sector H7⊗7(⃗0, Re1) of R7×7-valued wavefunctions obeying Ψ(g · U) = g⃗0 Ψ(U) gT
Re1 (inner
product ⟨Φ, Ψ⟩= P6
a,b=0⟨Φab, Ψab⟩L2). Deﬁne the ﬁnite-volume static fundamental potential and
asymptotic string tension
V G2
7,Ls(d, β; R) := −ln
∥T |H7⊗7(⃗0,Re1)∥op
λ0(T0)
,
σG2
7 (d, β) := lim sup
R→∞
lim sup
Ls→∞
V G2
7,Ls(d, β; R)
R
.
Theorem 4.1 (All-Coupling Octonion-Gluelump Fundamental String Breaking in d ≥3). For
every dimension d ≥3, every coupling β > 0, every spatial side Ls ≥4, and every separation
2 ≤R ≤Ls −2, setting Nloc(d) := 2(8d −19) (10 in 3D, 26 in 4D),
0 ≤V G2
7,Ls(d, β; R) ≤8 σ2D
7 (β) + 9
7 Nloc(d) β < ∞,
σG2
7 (d, β) = 0.
(12)
Proof. Positivity V G2
7,Ls ≥0 follows from the diamagnetic inequality:
deﬁning the pointwise
Frobenius norm |Ψ|(U) := (P6
a,b=0 |Ψab(U)|2)1/2, invariance ∥g⃗0Ψ(U)gT
Re1∥F = ∥Ψ(U)∥F ensures
|Ψ| ∈H0, so pointwise positivity of the scalar kernel T (U, U ′) > 0 gives |⟨Ψ, T Ψ⟩| ≤⟨|Ψ|, T |Ψ|⟩≤
λ0(T0)∥Ψ∥2
2.
For the upper bound, since Ls ≥4 and 2 ≤R ≤Ls −2, the two spatial plaquettes p⃗0 :=
(⃗0; e1, e2) and p⃗R := (Re1; e1, e2) have completely disjoint link sets; set Eloc := E(p⃗0) ∪E(p⃗R)
(|Eloc| = 8) and Eext := Esp \ Eloc. Each spatial link belongs to 2(d −2) spatial plaquettes, so


6
LLUÍS ERIKSSON
each plaquette p⃗0 or p⃗R shares a link with 1 + 4(2(d −2) −1) = 8d −19 spatial plaquettes; hence
Ssp(U) = Sloc(U) + Sext(Uext) where Sloc contains at most Nloc(d) = 2(8d −19) plaquettes and
Sext depends only on Uext. By (3), −2
7Nloc(d)β ≤Sloc(U) ≤Nloc(d)β pointwise.
Let Text := e
1
2 Sext Kext e
1
2 Sext on L2(G|Eext|
2
). Because Text has a strictly positive continuous
kernel and commutes with the full spatial gauge group GLd−1
s
2
, the Krein–Rutman / Perron–
Frobenius theorem yields a unique strictly positive normalized top eigenfunction Ωext > 0 with
TextΩext = λ0(Text)Ωext and ∥Text∥L2→L2 = λ0(Text); uniqueness forces Ωext to be strictly gauge-
invariant at every vertex (including⃗0 and Re1). Meanwhile, on L2(G2), convolution by Kβ(W) =
P
λ cλ(β)χλ(W) has eigenvalue cλ(β)/dλ ≤c(0,0)(β) on the λ-isotypic block, so ∥Kloc∥op =
c(0,0)(β)8. For any unit vector f ∈L2(G|Esp|
2
), setting g := e
1
2 Slocf (∥g∥2
2 ≤eNloc(d)β) yields
λ0(T0) =
sup
∥f∥2=1

g, (Kloc ⊗Text) g

≤eNloc(d)β c(0,0)(β)8 λ0(Text).
(13)
Now deﬁne the factorized octonion two-gluelump trial state Ψ ∈H7⊗7(⃗0, Re1) by
Ψab(Uloc, Uext) := e−1
2 Sloc(U) va(Up⃗0) vb(Up⃗R) Ωext(Uext),
which is strictly gauge-covariant in 7⃗0 ⊗7Re1 by Theorem 2.1(3) and gauge invariance of Sloc and
Ωext. Its norm obeys ∥Ψ∥2
2 ≤e
2
7 Nloc(d)β(
R
G4
2 ∥v(Up)∥2dUp)2 = 1
36e
2
7 Nloc(d)β. In ⟨Ψ, T Ψ⟩, the factors
e± 1
2 Sloc cancel identically. Moreover, va(U1U2U T
3 U T
4 ) is multilinear of degree 1 in each of the 4
links of p in the 7 representation, and by Schur orthogonality
R
G2 Kβ(UU ′ T )U ′
ij dU ′ =
c(1,0)(β)
7
Uij.
Hence Kpva = (
c(1,0)(β)
7
)4va is an exact eigenfunction of Kp, giving
⟨Ψ, T Ψ⟩= λ0(Text)
c(1,0)(β)
7
8 Z
G4
2
∥v(Up)∥2 dUp
!2
= 1
36 λ0(Text)
c(1,0)(β)
7
8
.
Dividing by λ0(T0)∥Ψ∥2
2 via (13) cancels
1
36λ0(Text) identically and yields
e−V G2
7,Ls(d,β;R) ≥
⟨Ψ, T Ψ⟩
λ0(T0)∥Ψ∥2
2
≥e−9
7 Nloc(d)β
 c(1,0)(β)
7 c(0,0)(β)
8
= exp

−8σ2D
7 (β) −9
7Nloc(d)β

,
proving (12). Dividing by R and letting Ls, R →∞gives σG2
7 (d, β) = 0.
□
5. Exact G2 Bakry–Émery Curvature and Sharp Cartan Variance Bounds
Equip G|E|
2
⊂SO(7)|E| with the product bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS =
Tr(XT Y ) on g2 ⊂so(7), and write Pp(U) := 1
7χ7(Up) for the normalized single-plaquette ob-
servable.
Theorem 5.1 (Exact G2 Ricci Curvature, Volume-Uniform LSI, and Sharp Cartan Variance
Bound). Fix d ≥2, L ≥2, and β ≥0.
(1) The bi-invariant Hilbert–Schmidt Ricci curvature of G2 is exact:
RicG2 = 1 · gHS

versus RicSO(7) = 5
4 gHS

.
(14)
(2) Every geodesic Ue(t) = etXeUe (X ∈g|E|
2 ) satisﬁes | Hess(−SG2
W )(X, X)| ≤8(d−1)β
7
∥X∥2
HS.
Whenever
κG2(d, β) := 1 −8(d −1)β
7
> 0

β <
7
8(d −1)

,
(15)


EXCEPTIONAL G2 LATTICE YANG–MILLS: WEYL–BESSEL, STRING BREAKING & LSI
7
Ric + Hess(−SG2
W ) ≥κG2 gHS > 0 uniformly in L ≥2, certifying a volume-uniform log-
Sobolev inequality with constant ρLS = κG2 [1, 2] (Entµ(f2) ≤
2
κG2 Eµ|∇f|2
HS), Poincaré
spectral gap λ1 ≥κG2, and the elementary Cartan plaquette-variance bound
VarG2(Pp) ≤
18
49 κG2(d, β),
(16)
tighter by 35.7% than the naive ∥Up∥2
HS = 7 bound
4
7κG2 =
28
49κG2 (and mildly conservative
relative to the numerical G2 supremum maxG2 ∥Πg2(U T )∥2
HS ≈4.1309 < 9
2 because the
non-negative −6∥v(U)∥2 term is dropped).
Proof. (1) For any simple compact Lie group with bi-invariant metric, RicG(X, X) = −1
4 Trg(ad2
X).
For G2, the dual Coxeter number is h∨(G2) = 4 and the Dynkin index of 7 is T(7) = 1 (equiva-
lently, Tradj(ad2
X) = 4 Tr7(X2) for all X ∈g2; direct veriﬁcation on the 14-dimensional Lie algebra
preserving (1) conﬁrms this to 10−15). Hence RicG2(X, X) = −Tr7(X2) = Tr(XT X) = ∥X∥2
HS,
proving (14).
(2) For any plaquette p = (e1, e2, e3, e4), expanding
d2
dt2 Tr(Up(t))|t=0 yields 4 diagonal terms
Tr( e
X2
j Up) (|·| ≤∥Xj∥2
HS) and 6 cross terms 2 Tr( e
Xj e
XkUp) (|·| ≤∥Xj∥2
HS+∥Xk∥2
HS), summing to ≤
4 P4
j=1 ∥Xj∥2
HS. Since every link lies in 2(d−1) plaquettes, | Hess(−SG2
W )(X, X)| ≤8(d−1)β
7
∥X∥2
HS,
giving Ric + Hess(−SG2
W ) ≥κG2 gHS. For the sharp gradient norm of Pp(U) = 1
7 Tr(Up), the link-
wise gradient ∇ejPp has squared norm 1
49∥Πg2(U rot T
p
)∥2
HS, where Πg2 is orthogonal projection onto
g2 ⊂so(7) = g2 ⊕7. Using the exact orthogonal decomposition 1
2(U T −U) = Πg2(U T ) + Π7(U T )
with ∥Π7(U T )∥2
HS = 6∥v(U)∥2 and Cartan eigenvalues {1, e±iθ1, e±iθ2, e±i(θ1+θ2)},


Πg2(U T )


2
HS =


U −U T
2


2
HS
−6∥v(U)∥2 ≤2
sin2 θ1 + sin2 θ2 + sin2(θ1 + θ2)

= 3 −1
2
|1 + e2iθ1 + e−2iθ2|2 −3

≤9
2.
Summing over the 4 links of p yields |∇Pp|2
HS ≤4
49 · 9
2 = 18
49, and Bakry–Émery Poincaré gives (16).
□
6. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certiﬁed benchmarks from certify_g2_ym.py at true 140-
digit mpmath.iv precision (mp.mp.dps = mp.iv.dps = 140) with zero black-box special functions
and zero quadrature (Bessel Maclaurin series + geometric tails; exact 12-term W(G2) triple-
product sums; direct outward ﬂooring/ceiling at scale 1012, displayed to 6 outward-rounded dec-
imal places).
Remark 6.1 (Scope of Mechanical Veriﬁcation in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 kernel G2YangMillsCerts.lean (src/lean/) compiles cleanly under
lean -DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound,
or Classical.choice), mechanically verifying the G2 representation dimensions, octonion-
gluelump character normalization, local plaquette counts Nloc(d), and all 24 1012-scaled out-
ward integer certiﬁcate inequalities (while the continuous Haar-measure, Weyl–Bessel, transfer-
matrix, and Riemannian Ricci derivations are proved analytically in Sections 2–5):
g2_
combinatorics_verified, table1_2d_g2_certified, table2_dd_g2_enclosures_certified,
table3_gluelump_and_bakry_certified, and all_24_g2_ym_benchmarks_certified. Direct


8
LLUÍS ERIKSSON
(a) 2D G2 Casimir Ratio σ2D
14 /σ2D
7
1.82
1.88
1.94
2.00
C2(14)/C2(7) = 2
0
5
10
15
20
dip at β ≈4
Gauge coupling β
Tension ratio σ14/σ7
(b) 4D G2 Free-Energy Enclosure f G2
4D (β)
0
20
40
60
0
5
10
15
20
UB 3 ln c0(2β)
LB f lo
4D(β)
Gauge coupling β
Free energy fG2
4D (β)
Figure 1. Certiﬁed 140-digit non-perturbative bounds for exceptional G2 lattice
Yang–Mills theory (Tables 1 and 2). (a) Exact 2D adjoint-to-fundamental string-
tension ratio σ2D
14 /σ2D
7
showing the non-monotonic crossover dip near β ≈4 before
converging to the Casimir ratio C2(14)/C2(7) = 2 (Theorem 2.1). (b) All-coupling
4D free-energy enclosures fG2
4D (β) ∈[flo
4D, 3 ln c(0,0)(2β)] from Theorem 3.1, match-
ing both the exact classical energy 6β and exact one-loop entropy −21 ln β as
β →∞.
Table 1. Eight exact 140-digit 2D G2 thermodynamics, string-tension, Casimir-
scaling, and octonion-gluelump certiﬁcates (Theorem 2.1) via the 12-term Weyl–
Bessel triple-product identity (5). Free-energy enclosures [flo
2D, f hi
2D] diﬀer only by
10−6 display rounding; string tensions, ratios, and ⟨∥v∥2⟩1p are shown rounded
downward (upper endpoints are +10−6).
β
f G2
2D (LB)
f G2
2D (UB)
σ2D
7
(LB)
σ2D
14 (LB)
σ2D
14 /σ2D
7
(LB)
⟨∥v∥2⟩1p (LB)
1/2
0.002612
0.002613
4.549056
8.562584
1.882276
0.160643
1
0.010707
0.010708
3.819675
7.128434
1.866240
0.154480
2
0.044976
0.044977
3.053595
5.646840
1.849242
0.141751
4
0.198479
0.198480
2.217432
4.078418
1.839252
0.115033
7
0.697436
0.697437
1.476712
2.742761
1.857343
0.075124
10
1.583148
1.583149
1.016823
1.928580
1.896671
0.042970
14
3.347551
3.347552
0.668740
1.300812
1.945165
0.018822
21
7.545617
7.545618
0.402448
0.797361
1.981273
0.005517
Table 2. Eight 140-digit all-coupling 3D and 4D G2 free-energy and average-
plaquette enclosures (Theorem 3.1) using the d-way Hölder upper bound fub
d (β) =
(d −1) ln c(0,0)( d
2β), listing the winning lower-bound branch (2d-slice vs.
axial-var with witness α) and secant step δ. Lower bounds round downward;
upper bounds upward.
d
β
δ
Branch
Witness α
f lo
d (LB)
f ub
d
(UB)
P lo
d (LB)
P ub
d
(UB)
3
1
1/10
2d-slice
0
0.021414
0.049373
0.007138
0.129223
3
4
1/2
2d-slice
0
0.396959
0.981282
0.033079
0.590967
3
14
2
2d-slice
0
6.695103
15.091236
0.159407
1.000000
3
24
2
axial-var
80.3399
25.004822
37.569169
0.347289
1.000000
4
1
1/10
2d-slice
0
0.032121
0.134931
0.005353
0.221265
4
4
1/2
2d-slice
0
0.595439
2.843917
0.024809
1.000000
4
14
2
axial-var
64.6971
17.022705
37.620577
0.202651
1.000000
4
20
2
axial-var
101.8648
44.691503
66.144076
0.372429
1.000000


EXCEPTIONAL G2 LATTICE YANG–MILLS: WEYL–BESSEL, STRING BREAKING & LSI
9
Table 3. Eight 140-digit certiﬁcates for d ≥3 octonion-gluelump fundamental
string breaking (Rows 1–4, Theorem 4.1: V G2
7,Ls(R) ≤V ub
7
= 8σ2D
7
+ 9
7Nlocβ < ∞
uniformly in Ls ≥4, 2 ≤R ≤Ls −2) and exact G2 Bakry–Émery LSI curvature
/ sharp Cartan plaquette variance (Rows 5–8, Theorem 5.1: every row achieves a
non-trivial variance ceiling < 1).
Curvatures round downward; upper bounds
upward.
Regime
d
β
Nloc / Hub
W
σ2D,ub
7
/ κlo
G2
V ub
7
/ Varub
G2(Pp)
Guarantee
String breaking
3
1/2
Nloc = 10
4.549057
42.821025
σG2
7
= 0
String breaking
3
1
Nloc = 10
3.819676
43.414548
σG2
7
= 0
String breaking
3
2
Nloc = 10
3.053596
50.143052
σG2
7
= 0
String breaking
4
1
Nloc = 26
3.819676
63.985977
σG2
7
= 0
Bakry–Émery
2
1/2
Hub
W = 0.571429
κ ≥0.428571
Var ≤0.857143
LSI + gap
Bakry–Émery
3
1/4
Hub
W = 0.571429
κ ≥0.428571
Var ≤0.857143
LSI + gap
Bakry–Émery
4
1/8
Hub
W = 0.428572
κ ≥0.571428
Var ≤0.642858
LSI + gap
Bakry–Émery
4
1/6
Hub
W = 0.571429
κ ≥0.428571
Var ≤0.857143
LSI + gap
7 × 7 Lie-algebra and octonion 3-form tests, independent 2D Weyl quadrature and geodesic Hes-
sian checks, 80-digit cross-checks, and JSON/Lean/LATEX parity pass in tests/test_g2_ym.py
(4/4 pytest).
7. Conclusion
We have established four self-contained, cluster-expansion-free non-perturbative theorems for
exceptional G2 lattice Yang–Mills theory: an exact 12-term Weyl–Bessel triple-product character
expansion resolving 2D G2 thermodynamics, Casimir scaling, and octonion-gluelump moments
to 140-digit precision; all-coupling d-dimensional free-energy and plaquette enclosures matching
exact classical energy and one-loop entropy via d-way Hölder’s inequality and axial-gauge Gibbs
tilting; universal all-coupling fundamental string breaking (σG2
7
= 0) in every d ≥3 via the local
single-plaquette octonion 3-form gluelump operator; and exact RicG2 = 1 · gHS Bakry–Émery
curvature with elementary Cartan variance bounds VarG2(Pp) ≤
18
49κG2 . Natural next directions
include coupling G2 Yang–Mills to dynamical fundamental Higgs ﬁelds (tracking the Higgs-to-
conﬁnement crossover [7]) and extending the Weyl–Bessel triple-product method to higher-rank
exceptional groups (F4).
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diﬀusion operators,
Springer, 2014.
3. Robert L. Bryant, Metrics with exceptional holonomy, Annals of Mathematics 126 (1987), no. 3, 525–576.
4. William Fulton and Joe Harris, Representation theory: A ﬁrst course, Springer, 1991.
5. JeﬀGreensite, Kurt Langfeld, Štefan Olejník, Hugo Reinhardt, and Torsten Tok, Color screening, casimir scaling,
and domain structure in G(2) and SU(N) gauge theories, Physical Review D 75 (2007), no. 3, 034501.
6. Kieran Holland, Peter Minkowski, Michele Pepe, and Uwe-Jens Wiese, Exceptional conﬁnement in G2 gauge
theory, Nuclear Physics B 668 (2003), no. 1–2, 207–236.
7. Michele Pepe and Uwe-Jens Wiese, Exceptional deconﬁnement in G2 gauge theory, Nuclear Physics B 768 (2007),
no. 1–2, 21–37.
8. Björn H. Wellegehausen, Andreas Wipf, and Christian Wozar, Casimir scaling and string breaking in G2 gluo-
dynamics, Physical Review D 83 (2011), no. 1, 016001.
9. Kenneth G. Wilson, Conﬁnement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.


10
LLUÍS ERIKSSON
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-1VFBD4HXS29CAVMM/
