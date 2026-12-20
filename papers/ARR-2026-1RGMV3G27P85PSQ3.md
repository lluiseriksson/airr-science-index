# Exact Non-Perturbative Bounds for Naik-Improved and HISQ SU(N) Lattice QCD: Periodic Combes-Thomas Floors, Exact 1D Three-Pole Ghost Collision, and 4D Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/](https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/ARR-2026-1RGMV3G27P85PSQ3-v1.pdf](https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/ARR-2026-1RGMV3G27P85PSQ3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1RGMV3G27P85PSQ3` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Naik improved staggered fermions, HISQ lattice QCD, ghost pole collision, Combes-Thomas decay, hyperbolic Cardano, Bakry-Emery curvature, chiral susceptibility, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24666969](https://doi.org/10.5281/zenodo.24666969) · **ARK:** [ark:/77985/a1arr20261rgmv3g27p85psq3.v1](https://n2t.net/ark:/77985/a1arr20261rgmv3g27p85psq3.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Naik-Improved and HISQ SU(N) Lattice QCD: Periodic Combes-Thomas Floors, Exact 1D Three-Pole Ghost Collision, and 4D Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-1RGMV3G27P85PSQ3 (v1). https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/ https://doi.org/10.5281/zenodo.24666969

```bibtex
@article{arr_2026_1rgmv3g27p85psq3,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Naik-Improved and HISQ SU(N) Lattice QCD: Periodic Combes-Thomas Floors, Exact 1D Three-Pole Ghost Collision, and 4D Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1RGMV3G27P85PSQ3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/},
  doi     = {10.5281/zenodo.24666969},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for Naik 3-link O(a^2)-improved staggered fermions coupled to SU(N) gauge fields (N >= 2) on even periodic tori: (1) strict all-field determinant positivity det D_Naik >= m^{NV} > 0, all-coupling Naik-vs-staggered free-energy shift |f_Naik - f_st| <= d N_f N / (6 m), and zero-boundary-artifact periodic Combes-Thomas meson/baryon mass floors M_pi^Naik >= 2 alpha_Naik(m), M_{B_N}^Naik >= N alpha_Naik(m) via closed-form hyperbolic Cardano inversion; (2) exact 1D 3-pole closed-form Naik quark propagator for 0 < m < m_* = 2*sqrt(2)/3 exhibiting O(m^5) dispersion improvement E_1(m) = m + (3/40) m^5 + O(m^7) and exact physical/ghost pole collision at (m_*, E_*) = (2*sqrt(2)/3, arsinh(sqrt(2))) with complex-conjugate oscillations for m > m_*; and (3) 4D dynamical Naik Bakry-Emery curvature floor kappa_Naik = N(1/2 - 24 gamma) - N_f(3/(2 m) + 41/(64 m^2)) > 0 on N_tau, L >= 8 even, yielding LSI(kappa_Naik) and volume-uniform chi_disc^Naik <= 41/(64 N m^4 kappa_Naik). All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR NAIK-IMPROVED AND HISQ
SU(N) LATTICE QCD: PERIODIC COMBES–THOMAS FLOORS, EXACT 1D
THREE-POLE GHOST COLLISION, AND 4D BAKRY–ÉMERY CURVATURE
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for Naik
3-link O(a2)-improved staggered fermions—the fermionic core of Asqtad and HISQ lattice QCD—
coupled to SU(N) gauge ﬁelds (N ≥2) on even periodic tori Λ = TNτ × Td−1
L
. First, for canonical
tree-level Naik weights (c1, c3) = ( 9
8, −1
24) on Nτ, L ≥6 even at every gauge coupling β ≥0, we
prove strict all-ﬁeld determinant positivity det DNaik(U; m) ≥mNV > 0, an all-coupling Naik-vs.-
unimproved staggered free-energy shift |fNaik(β, m)−fst(β, m)| ≤dNfN/(6m), and zero-boundary-
artifact ﬁnite-torus periodic Combes–Thomas propagator decay ∥GNaik(x, y; U)∥op ≤e−αt/(m −
5
4 sinh α −1
6 sinh3 α), yielding sharp all-coupling meson and N-quark baryon mass ﬂoors M Naik
π
≥
2αNaik(m) and M Naik
BN
≥NαNaik(m) where αNaik(m) is given in closed form by hyperbolic Cardano
inversion. Second, via exact contour integration on the 1D free Naik chain, we derive the closed-
form 3-pole quark propagator G(1D)
Naik(t; m) for all 0 < m < m∗:= 2
√
2
3
≈0.942809 in terms of the
three trigonometric Cardano roots of w3 −6w + 6m = 0: a positive-residue physical pole E1(m) =
m +
3
40m5 + O(m7) (eliminating the O(m3) unimproved staggered dispersion error identically), a
negative-residue unphysical Naik ghost pole E2(m) ∈(arsinh
√
2, arsinh
√
6), and a heavy (−1)t-
oscillatory pole E3(m) > arsinh
√
6. At the exact heavy-quark threshold m = m∗, the physical and
ghost poles collide at E∗= arsinh
√
2 = ln(
√
2+
√
3) ≈1.146216 and split into a complex-conjugate
pair for m > m∗, providing a rigorous analytical explanation of the HISQ charm-quark tuning
threshold. Third, for full dynamical 4D SU(N) Naik-improved staggered QCD on TNτ ×T3
L (Nτ, L ≥
8 even), pairwise disjointness of all 1-link and 3-link blocks ({+1, −1, +3, −3} distinct modulo
Nτ, L) yields ∥D′
Naik∥2
HS ≤
41
64∥X∥2
HS and ∥D′′
Naik∥1 ≤
3
2∥X∥2
HS, establishing a dynamical Bakry–
Émery curvature ﬂoor κNaik = N( 1
2 −24γ) −Nf( 3
2m +
41
64m2 ) > 0, logarithmic Sobolev inequality
LSI(κNaik), and volume-uniform disconnected chiral susceptibility ceiling χNaik
disc ≤
41
64Nm4κNaik . All
22 benchmark rows across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arithmetic,
independently tested (4/4 pytest), and veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0
arithmetic kernel.
1. Introduction
The Naik 3-link O(a2)-improved staggered Dirac operator [7]—which cancels the tree-level
O(a2p3) dispersion error by combining 1-link and 3-link covariant hops with weights (c1, c3) =
(9
8, −1
24)—forms the fermionic discretization underlying modern Asqtad [8] and Highly Improved
Staggered Quark (HISQ) [5] lattice QCD simulations.
While O(a2) improvement dramatically
reduces discretization errors for light quarks, extending Naik fermions to heavy (charm) quarks
encounters a well-known non-unitary ghost-pole collision that motivates the HISQ mass-dependent
Naik tuning parameter ϵNaik [5].
In this paper we establish three self-contained, cluster-expansion-free non-perturbative theorems
for SU(N) Naik-improved lattice QCD (N ≥2):
(1) All-ﬁeld positivity, all-coupling free-energy stability, and periodic Combes–
Thomas hadron mass ﬂoors (Theorem 2.1): At every coupling β > 0, det DNaik(U; m) ≥
mNV > 0, |fNaik(β, m) −fst(β, m)| ≤dNfN/(6m), and periodic triangle-weight conju-
gation [3] establishes sharp ﬁnite-torus meson and N-quark baryon mass ﬂoors MNaik
π
≥
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
2αNaik(m) and MNaik
BN
≥NαNaik(m) with closed-form hyperbolic Cardano decay rate
αNaik(m).
(2) Exact 1D three-pole propagator, O(m5) dispersion improvement, and ghost-
collision threshold m∗=
2
√
2
3
(Theorem 3.1): Exact residue integration yields the
closed-form 3-pole 1D Naik quark propagator for all 0 < m < m∗= 2
√
2
3 , quantiﬁes the
O(m5) dispersion error E1(m)−m = 3
40m5+O(m7) vs. unimproved O(m3), and proves exact
collision of the physical pole E1(m) and negative-residue ghost pole E2(m) at (m∗, E∗) =
(2
√
2
3 , arsinh
√
2) with complex-conjugate oscillatory splitting for m > m∗.
(3) 4D dynamical Bakry–Émery curvature and chiral susceptibility (Theorem 4.1):
Self-contained derivations of RicSU(N) = N
2 I, | Hess SW | ≤24γN∥X∥2
HS, and exact disjoint-
block 1-link/3-link Naik derivative bounds establish κNaik > 0, LSI(κNaik) [1, 2], and volume-
uniform χNaik
disc ≤
41
64Nm4κNaik .
All 22 benchmark rows across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arith-
metic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special functions,
zero quadrature), cross-checked via independent tests (4/4 pytest passing), and their 1012-scaled
integer inequalities are mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0
arithmetic kernel (NaikHisqQcdCerts.lean) [4].
2. All-Field Positivity, Free-Energy Stability, and Periodic Combes–Thomas
Floors
Let Λ = TNτ × Td−1
L
(d ≥1, Nτ, L ≥6 even, V = |Λ|, |E| = dV unoriented links) carry SU(N)
gauge links Ue with normalized product Haar measure dU and Wilson gauge action SW (U) :=
β
N
P
p Re Tr(IN −Up) [9]. Let (Tµψ)(x) := ψ(x+ ˆµ), (Uµψ)(x) := U(x,µ)ψ(x), ηµ(x) := (−1)
P
ν<µ xν
(η0 = 1), site parity ϵ(x) := (−1)
Pd−1
µ=0 xµ, and deﬁne the straight 3-link parallel transporter
U(3)
µ (x) := Uµ(x)Uµ(x + ˆµ)Uµ(x + 2ˆµ) ∈SU(N). Because ηµ(x) is independent of xµ, ηµ commutes
with both Tµ and T 3
µ. For bare mass m > 0 and canonical tree-level Naik weights (c1, c3) := (9
8, −1
24)
(satisfying c1 + 3c3 = 1 and c1 + 27c3 = 0), the Naik-improved staggered Dirac operator [7, 6] is
DNaik(U; m) := mI+̸ DNaik(U),
(1)̸
DNaik(U) := 1
2
d−1
X
µ=0
ηµ
h
c1
UµTµ −T †
µU†
µ
 + c3
U(3)
µ T 3
µ −(T †
µ)3(U(3)
µ )†i
,
while unimproved staggered Dst(U; m) corresponds to (c1, c3) = (1, 0). Deﬁne the Nf-ﬂavor free-
energy densities fNaik(β, m) := −V −1 ln
R e−SW (det DNaik)Nf dU and fst(β, m) := −V −1 ln
R e−SW (det Dst)Nf dU,
the quark propagator GNaik(x, y; U) := DNaik(U; m)−1
x,y ∈CN×N, the pseudoscalar meson correlator
CNaik
π
(x, y; U) := ∥GNaik(x, y; U)∥2
HS, and the local N-quark baryon correlator CNaik
BN (x, y; U) :=
detcol(GNaik(x, y; U)). For a zero-momentum time-slice correlator CO(t) := P
x∈Td−1
L
CO((t, x), (0, 0))
at ﬁxed spatial torus Td−1
L
(or point-to-point uniformly in L), deﬁne its eﬀective mass by
MO := lim inft→∞lim infNτ→∞
−1
t ln |⟨CO(t)⟩|
.
Theorem 2.1 (All-ﬁeld positivity, all-coupling free-energy stability, and periodic Combes–Thomas
ﬂoors). Let d ≥1, N ≥2, Nτ, L ≥6 even, β ≥0, Nf ≥1, and m > 0.
(1) Strict all-ﬁeld positivity and spectral bounds: For every U ∈SU(N)|E|,̸ D†
Naik = −̸
DNaik and ϵ̸ DNaikϵ = −̸ DNaik, so det DNaik(U; m) ≥mNV > 0, ∥DNaik(U; m)−1∥op ≤
1/m, and ∥DNaik(U; m)∥op ≤
p
m2 + (7d/6)2.


EXACT BOUNDS FOR NAIK-IMPROVED AND HISQ SU(N) LATTICE QCD
3
(2) All-coupling Naik-vs.-unimproved free-energy stability: For every coupling β ≥0
and ﬁnite periodic torus Λ,


fNaik(β, m) −fst(β, m)


 ≤dNfN
6m

= 2NfN
3m
in d = 4

.
(2)
(3) Zero-boundary-artifact periodic Combes–Thomas decay and hadron mass ﬂoors:
Let t := distTNτ (x0, y0) := min(|x0−y0|, Nτ −|x0−y0|), and deﬁne the closed-form hyperbolic
Cardano decay rate
αNaik(m) := arsinh
R(m) + 3m
1/3 −
R(m) −3m
1/3
,
R(m) :=
r
9m2 + 125
8 .
(3)
Then αNaik(m) is the unique positive solution of
5
4 sinh α + 1
6 sinh3 α = m (obeying
0 < αNaik(m) < arsinh(m)), and uniformly over every U
∈SU(N)|E| and every
α ∈(0, αNaik(m)),


GNaik(x, y; U)


op ≤
e−αt
m −5
4 sinh α −1
6 sinh3 α,
(4)
implying the all-coupling (∀β > 0) meson and N-quark baryon mass ﬂoors MNaik
π
≥
2αNaik(m) and MNaik
BN
≥NαNaik(m).
Proof. For part (1), each 1-link and 3-link hopping pair in (1) is manifestly skew-Hermitian, and
because both x 7→x ± ˆµ and x 7→x ± 3ˆµ ﬂip ϵ(x) (ϵ(x ± 3ˆµ) = −ϵ(x)), ϵ̸ DNaikϵ = −̸ DNaik. Thus
the nonzero eigenvalues of̸ DNaik come in conjugate imaginary pairs ±iλj, giving det DNaik(U; m) =
mn0 Q
j(m2 + λ2
j) ≥mNV > 0, ∥D−1
Naik∥op ≤1/m, and ∦ DNaik∥op ≤d(|c1| + |c3|) = 7d/6.
For part (2), interpolate linearly D(s) := (1 −s)Dst(U; m) + sDNaik(U; m) (s ∈[0, 1]). Since
D(s) = mI+̸ D(s) with̸ D(s)† = −̸ D(s), ∥D(s)−1∥op ≤1/m. Each directed link contributes two
1
2-weighted N × N unitary blocks with weight |c1 −1| = 1
8 and each 3-link path contributes two
1
2-weighted unitary blocks with weight |c3| = 1
24, so ∥DNaik −Dst∥1 ≤dV N(|c1 −1|+|c3|) = 1
6dNV .
Hence | ln det DNaik −ln det Dst| ≤dNV
6m pointwise for all U; multiplying by Nf, integrating against
e−SW (U) dU > 0, and dividing by V proves (2).
For part (3), ﬁx y0 ∈TNτ and deﬁne the periodic diagonal weight (Ωαψ)(x) := eαϕ(x0)ψ(x) with
ϕ(x0) := distTNτ (x0, y0). Because |ϕ(x0 + 1) −ϕ(x0)| ≤1 and |ϕ(x0 + 3) −ϕ(x0)| ≤3 everywhere
on TNτ , writing s1(x0) := ϕ(x0 + 1) −ϕ(x0) ∈[−1, 1] and s3(x0) := ϕ(x0 + 3) −ϕ(x0) ∈[−3, 3], the
Hermitian part of Dα
Naik := ΩαDNaikΩ−1
α
satisﬁes
1
2
Dα
Naik + (Dα
Naik)† ≥
m −|c1| sinh α −|c3| sinh(3α)
 I.
Using the identity sinh(3α) = 3 sinh α + 4 sinh3 α with |c1| = 9
8 and |c3| =
1
24 gives |c1| sinh α +
|c3| sinh(3α) = 5
4 sinh α + 1
6 sinh3 α. Setting u := sinh α > 0, the depressed cubic u3 + 15
2 u −6m = 0
has positive discriminant everywhere and unique positive real Cardano root u = (R(m) + 3m)1/3 −
(R(m) −3m)1/3 with R(m) =
p
(3m)2 + (5/2)3 =
p
9m2 + 125/8, proving (3)–(4).
Applying
∥GNaik∥2
HS ≤N∥GNaik∥2
op and | detcol GNaik| ≤∥GNaik∥N
op and taking Nτ →∞, t →∞, and
α ↑αNaik(m) establishes MNaik
π
≥2αNaik(m) and MNaik
BN
≥NαNaik(m).
□
3. Exact 1D Three-Pole Naik Propagator and Heavy-Quark Ghost Collision
On the inﬁnite 1D free chain (U ≡IN, m > 0), the Fourier symbol of (1) is DNaik(k) =
(m + iωNaik(k))IN, where the triple-angle identity sin(3k) = 3 sin k −4 sin3 k yields
ωNaik(k) := 9
8 sin k −1
24 sin(3k) = sin k

1 + 1
6 sin2 k

= k −3
40k5 + O(k7).
(5)


4
LLUÍS ERIKSSON
Theorem 3.1 (Exact 1D three-pole Naik propagator and heavy-quark ghost collision at m∗= 2
√
2
3 ).
Deﬁne the critical Naik heavy-quark mass threshold and collision energy
m∗:= 2
√
2
3
≈0.942809,
E∗:= arsinh(
√
2) = ln
√
2 +
√
3
 ≈1.146216.
(6)
(1) Exact 3-pole closed-form propagator (0 < m < m∗): Set ϕ(m) := 1
3 arcsin
 3m
2
√
2
 ∈
(0, π
6 ). The three real roots of the Naik pole cubic w3 −6w + 6m = 0 are
w1(m) = 2
√
2 sin ϕ ∈(0,
√
2),
w2(m) = 2
√
2 sin
π
3 −ϕ

∈(
√
2,
√
6),
w3(m) = −2
√
2 sin
π
3 + ϕ

< −
√
6.
With pole energies Ej(m) := arsinh(|wj(m)|), for every integer t ≥1 the exact 1D Naik
quark propagator G(1D)
Naik(t; m) = g(1D)
Naik(t; m) IN is given by the exact three-pole sum
g(1D)
Naik(t; m) =
e−tE1(m)
q
w2
1 + 1
1 −1
2w2
1
 −
e−tE2(m)
q
w2
2 + 1
 1
2w2
2 −1
 +
(−1)t e−tE3(m)
q
w2
3 + 1
 1
2w2
3 −1
,
(7)
comprising a positive-residue physical quark pole E1(m), a negative-residue unphysical ghost
pole E2(m) > E1(m), and a heavy (−1)t-oscillatory pole E3(m) > arsinh
√
6.
(2) O(m5) dispersion improvement: As m →0+, the physical pole satisﬁes E1(m) =
m + 3
40m5 + O(m7) (zero O(m3) discretization error), in contrast to unimproved staggered
Est(m) = arsinh(m) = m −1
6m3 + O(m5).
(3) Heavy-quark ghost collision and supercritical oscillations (m ≥m∗): As m ↑m∗,
E1(m) ↑E∗and E2(m) ↓E∗collide into a double pole at z = e−E∗. For all m > m∗,
w3 −6w + 6m = 0 has a single negative real root w3 < −2
√
2 and a complex-conjugate pair
w± = a ± ib (a, b > 0), giving complex-conjugate leading poles E±(m) = Ere(m) ± iθ(m)
(θ(m) > 0) and sign oscillations in g(1D)
Naik(t; m) as t varies.
Proof. Setting z = eik in g(1D)
Naik(t; m) =
1
2π
R π
−π
eikt
m+iωNaik(k) dk and introducing w(z) := 1
2(z−1 −z)
gives i sin k = −w(z) and i sin(3k) = −4w3 −3w, so the denominator reduces identically to
f(z) := m + iωNaik(k) = m −w(z) + 1
6w(z)3 = 1
6
w(z)3 −6w(z) + 6m
.
For 0 < m < m∗, the depressed cubic P(w) = w3 −6w + 6m has local minimum P(
√
2) =
6m −4
√
2 < 0 and three distinct real Cardano roots w1 ∈(0,
√
2), w2 ∈(
√
2,
√
6), and w3 ∈
(−2
√
2, −
√
6). Each wj yields two solutions of z−1 −z = 2wj, exactly one of which lies inside
|z| < 1: z1 = +e−E1, z2 = +e−E2, and z3 = −e−E3. Since g(1D)
Naik(t; m) =
1
2πi
H
|z|=1
zt−1
f(z) dz (t ≥1,
analytic at z = 0 since f(z) ∼
1
48z−3 as z →0), Cauchy’s residue theorem yields P3
j=1
zt
j
zjf′(zj).
Using zf′(z) = (−1 + 1
2w2)
−1
2(z−1 + z)
: at z1 = +e−E1, z1f′(z1) = + cosh E1(1 −1
2w2
1); at
z2 = +e−E2, z2f′(z2) = −cosh E2(1
2w2
2 −1); and at z3 = −e−E3, −1
2(z−1
3
+ z3) = + cosh E3 gives
z3f′(z3) = + cosh E3(1
2w2
3 −1) with zt
3 = (−1)te−tE3. Since cosh Ej =
q
w2
j + 1, this proves (7).
Expanding w1(m) = m+ 1
6m3+ 1
12m5+O(m7) in E1(m) = arsinh(w1(m)) = w1−1
6w3
1+ 3
40w5
1+O(w7
1)
cancels the m3 coeﬃcient identically and yields E1(m) = m + 3
40m5 + O(m7). Finally, for m = m∗,
P(
√
2) = P ′(
√
2) = 0 produces the collision E1 = E2 = E∗; for m > m∗, P(
√
2) > 0 leaves one
negative real root w3 and a complex-conjugate pair w± with e−E± = |z±|e∓iθ (θ > 0), causing
oscillatory sign changes in g(1D)
Naik(t; m).
□


EXACT BOUNDS FOR NAIK-IMPROVED AND HISQ SU(N) LATTICE QCD
5
4. 4D Dynamical Naik-Improved Bakry–Émery Curvature and Susceptibility
Consider the full dynamical 4D SU(N) Naik-improved staggered QCD probability mea-
sure dµNaik(U) ∝exp(−SW (U) −SNaik
f
(U)) dU on Λ = TNτ × T3
L (Nτ, L ≥8 even), where
SNaik
f
(U) := −Nf ln det DNaik(U; m) (Nf ≥1, m > 0). Deﬁne the volume-averaged chiral con-
densate ¯ΣNaik(U) := (NV )−1 Re Tr(DNaik(U; m)−1) and its disconnected chiral susceptibility
χNaik
disc := V VarµNaik(¯ΣNaik).
Theorem 4.1 (4D dynamical Naik-improved Bakry–Émery curvature and chiral susceptibility).
Let Λ = TNτ × T3
L (Nτ, L ≥8 even), N ≥2, γ := β/N2 > 0, m > 0, and Nf ≥1. Deﬁne
κYM(N, γ) := N
1
2 −24γ

,
HNaik
f
(m, Nf) := Nf
 3
2m +
41
64m2

,
(8)
κNaik(N, γ, m, Nf) := κYM(N, γ) −HNaik
f
(m, Nf).
Whenever κNaik(N, γ, m, Nf) > 0, uniformly in lattice volume V :
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) on SU(N)|E|,
Ric + Hess(SW + SNaik
f
) ≥κNaik I, so µNaik satisﬁes LSI(κNaik) and Poincaré spectral gap
λ1 ≥κNaik.
(2) The Naik disconnected chiral susceptibility obeys the volume-uniform ceiling
χNaik
disc
≤
41
64Nm4 κNaik
.
(9)
Proof. Along bi-invariant geodesics Ue(s) = UeesXe (∥X∥HS = 1, X†
e = −Xe):
Step 1 (Ricci curvature and Wilson gauge Hessian): Under ⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY )
on each su(N) factor, the Killing form is B(X, Y ) = 2N Tr(XY ) = −2N⟨X, Y ⟩HS, giv-
ing RicSU(N)(X, X)
=
−1
4B(X, X)
=
N
2 ∥X∥2
HS.
Diﬀerentiating each plaquette holonomy
Up(s) = Ue1(s)σ1 · · · Ue4(s)σ4 twice at s = 0 gives | Hessp SW (X, X)| ≤
β
N (P4
j=1 ∥Xej∥HS)2 ≤
4γN P
e∈∂p ∥Xe∥2
HS; summing over 2(d−1) = 6 plaquettes per link in d = 4 yields | Hess SW (X, X)| ≤
24γN∥X∥2
HS, hence Ric + Hess SW ≥κYM I.
Step 2 (Disjoint-block Naik derivative bounds): Because Nτ, L ≥8, the four oﬀsets {+1, −1, +3, −3}
are pairwise distinct modulo Nτ and L, so all 1-link blocks (x, x± ˆµ) and 3-link blocks (x, x±3ˆµ) in
D′
Naik occupy pairwise disjoint (x, y) entries. (On a length-6 direction, +3ˆµ ≡−3ˆµ (mod 6) would
collide and double the c2
3 term from 9
2c2
3 to 9c2
3, replacing 41
64 by
83
128.) Each 1-link e contributes
two blocks of HS-norm squared c2
1
4 ∥Xe∥2
HS, totaling c2
1
2 ∥X∥2
HS. Each 3-link path U(3)
µ (x) = UaUbUc
obeys ∥(UaUbUc)′∥2
HS ≤3(∥Xa∥2
HS + ∥Xb∥2
HS + ∥Xc∥2
HS) and contributes two c3
2 -weighted blocks
(total weight c2
3
2 ); since every link e belongs to exactly 3 distinct 3-link paths,
∥D′
Naik∥2
HS ≤
 
c2
1
2 + 9c2
3
2
!
∥X∥2
HS = 1
2
81
64 +
9
576

∥X∥2
HS = 41
64∥X∥2
HS.
For D′′
Naik, each 1-link contributes two |c1|
2 -weighted blocks of trace norm ∥X2
e ∥1 = ∥Xe∥2
HS (to-
tal |c1|∥X∥2
HS), while each 3-link path obeys ∥(UaUbUc)′′∥1 ≤(∥Xa∥HS + ∥Xb∥HS + ∥Xc∥HS)2 ≤
3(∥Xa∥2
HS +∥Xb∥2
HS +∥Xc∥2
HS) across two |c3|
2 -weighted blocks. Since every link belongs to 3 paths,
∥D′′
Naik∥1 ≤
|c1| + 9|c3|
∥X∥2
HS =
9
8 + 9
24

∥X∥2
HS = 3
2∥X∥2
HS.
Using Hess(−ln det DNaik)(X, X) = −Re Tr(D−1
NaikD′′
Naik−D−1
NaikD′
NaikD−1
NaikD′
Naik) and ∥D−1
Naik∥op ≤
1/m gives | Hess SNaik
f
(X, X)| ≤Nf( 3
2m +
41
64m2 )∥X∥2
HS, establishing Ric + Hess(SW + SNaik
f
) ≥
κNaik I > 0 and LSI(κNaik) [1, 2].


6
LLUÍS ERIKSSON
Step 3 (Chiral susceptibility): Diﬀerentiating ¯ΣNaik = (NV )−1 Re Tr(D−1
Naik) along ∥X∥HS = 1
yields


⟨∇¯ΣNaik, X⟩


 =
1
NV


Re Tr
D−2
NaikD′
Naik


 ≤
√
NV
NV m2
r41
64 =
√
41
8
√
NV m2 .
Applying the Poincaré inequality VarµNaik(¯ΣNaik) ≤κ−1
Naik sup ∥∇¯ΣNaik∥2
HS and multiplying by V
proves (9).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmarks in Tables 1–3 were certiﬁed by certify_naik_hisq.py in mpmath.iv at
140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Tables 1–3 display
6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed arithmetic bounds).
Table 1. Certiﬁed 140-digit all-coupling (∀β > 0) Naik periodic Combes–Thomas
decay rate αNaik(m), meson/baryon mass ﬂoors, and 4D Nf
= 2 Naik-vs.-
unimproved free-energy shift ceiling |fNaik −fst| (Theorem 2.1).
N
m
αNaik(m) ≥
M Naik
π
≥
M Naik
BN
≥
|fNaik −fst| ≤
2
1/4
0.197660
0.395320
0.395320
10.666667
3
1/4
0.197660
0.395320
0.592981
16.000001
3
1/2
0.382569
0.765139
1.147709
8.000001
3
1
0.689055
1.378110
2.067166
4.000001
3
2
1.081015
2.162031
3.243047
2.000001
4
1/2
0.382569
0.765139
1.530278
10.666667
4
1
0.689055
1.378110
2.756221
5.333334
6
1/2
0.382569
0.765139
2.295418
16.000001
Table 2. Certiﬁed 140-digit exact 1D Naik physical pole E1(m), ghost pole E2(m),
O(m5) dispersion error |E1(m) −m| vs. unimproved staggered |Est(m) −m|, and
exact 3-pole propagator g(1D)
Naik(t; m) (Theorem 3.1).
m
t
E1(m) ∈
E2(m) ∈
|E1 −m| ≤|Est −m| ≥
g(1D)
Naik(t; m) ∈
1/10 2 [0.100000, 0.100001] [1.608618, 1.608619]
0.000001
0.000165
[0.817045, 0.817046]
1/5
2 [0.200024, 0.200025] [1.587130, 1.587131]
0.000025
0.001309
[0.667154, 0.667155]
1/4
2 [0.250074, 0.250075] [1.575588, 1.575589]
0.000075
0.002533
[0.602812, 0.602813]
1/2
2 [0.502553, 0.502554] [1.506705, 1.506706]
0.002554
0.018788
[0.364321, 0.364322]
1/2
4 [0.502553, 0.502554] [1.506705, 1.506706]
0.002554
0.018788
[0.136902, 0.136903]
4/5
2 [0.836259, 0.836260] [1.370904, 1.370905]
0.036260
0.067331
[0.203807, 0.203808]
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Arithmetic Kernel. Our repos-
itory provides a four-part test suite (test_naik_hisq.py, 4/4 passing) and a standalone 46-line
Lean 4.36.0 kernel (NaikHisqQcdCerts.lean):
• Direct 6 × 6 SU(3) all-ﬁeld positivity and periodic Combes–Thomas check: Veriﬁes strict
determinant positivity, free-energy shift (2), and periodic Combes–Thomas decay (4) on
random 6 × 6 SU(3) gauge conﬁgurations.
• Direct 1024-site 1D Fourier propagator and supercritical oscillation check: Independently
matches Table 2 to 10−10 across all six subcritical benchmarks and conﬁrms oscillatory sign
changes in g(1D)
Naik(t; 1.5) above m∗= 2
√
2/3.


EXACT BOUNDS FOR NAIK-IMPROVED AND HISQ SU(N) LATTICE QCD
7
Table 3. Certiﬁed 140-digit 4D full dynamical Nf = 2 Naik-improved staggered
QCD curvature κNaik = κYM −HNaik
f
> 0 and volume-uniform disconnected chiral
susceptibility ceiling χNaik
disc (Theorem 4.1).
N
γ
m
κYM ≥
HNaik
f
≤
κNaik ≥
χNaik
disc ≤
2
1/100
8
0.520000
0.395020
0.124980
0.000626
3
1/200
4
1.139999
0.830079
0.309921
0.002692
3
1/100
5
0.779999
0.651251
0.128749
0.002654
3
1/80
6
0.599999
0.535591
0.064409
0.002559
4
1/100
4
1.040000
0.830079
0.209921
0.002981
4
1/80
5
0.799999
0.651251
0.148749
0.001723
6
1/100
3
1.559999
1.142362
0.417638
0.003157
8
1/100
3
2.080000
1.142362
0.937638
0.001055
m
Pole energy E
0
0.25
0.50
0.75
1.00
0
0.5
1.0
1.5
Ghost E2(m)
Physical E1(m)
Unimproved arsinh m
(m∗, E∗)
(a) 1D Naik ghost collision (m∗= 2
√
2/3)
m
κNaik
3
4
5
6
7
8
0
0.35
0.70
1.05
1.40
N = 6
N = 4
N = 3
(b) 4D Naik curvature (γ = 1/100, Nf = 2)
Figure 1. Certiﬁed Naik-improved spectral and dynamical proﬁles.
(a) Exact
1D Naik physical pole E1(m) and negative-residue ghost pole E2(m) colliding at
(m∗, E∗) = (2
√
2/3, arsinh
√
2), compared against unimproved staggered arsinh m
(Theorem 3.1). (b) 4D full dynamical Nf = 2 Naik Bakry–Émery curvature ﬂoor
κNaik ≥0 vs. bare mass m at γ = 1/100 for N ∈{3, 4, 6} down to exact positivity
thresholds (Theorem 4.1).
• Direct 8 × 8 SU(2) ﬁnite-diﬀerence Naik Hessian and chiral gradient check: Independently
veriﬁes ∥D′
Naik∥2
HS ≤
41
64∥X∥2
HS, ∥D′′
Naik∥1 ≤
3
2∥X∥2
HS, | Hess SNaik
f
| ≤HNaik
f
∥X∥2
HS, and
∥∇¯ΣNaik∥HS ≤
√
41
8
√
NV m2 on an 8 × 8 lattice where {+1, −1, +3, −3} are disjoint.
• Zero-axiom Lean 4.36.0 arithmetic benchmark kernel: NaikHisqQcdCerts.lean compiles
cleanly under -DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms
reporting zero axioms across all ﬁve theorems certifying the 22 outward-rounded (1012)
integer benchmark rows (the analytical proofs of Theorems 2.1–4.1 are given in Sections 2–
4).
6. Scope and Limitations
(1) HISQ fat-link smearing and heavy-quark ϵNaik tuning: The full HISQ action [5] combines the
Naik 3-link operator (1) with double-level fat-link smearing and a mass-dependent charm-
quark tuning c3(m) = −1
24(1 + ϵNaik(m)) with ϵNaik(m) < 0 (paired with the corresponding
c1 normalization, e.g., c1 = 1 −3c3 or ﬁxed-c1 mass rescaling as in [5]) to mitigate the
m > m∗ghost collision; extending Theorem 4.1 to smeared Naik links and tuned ϵNaik(m)
follows by composing our disjoint-block bounds with smeared-link diﬀerential estimates.


8
LLUÍS ERIKSSON
(2) Strong-coupling heavy-quark curvature window: Theorem 4.1 requires strong gauge coupling
(γ < 1/48) and m ≳Θ(N−1/2) as N →∞at ﬁxed γ < 1/48 (governed by the 1/m2 term
once m < 1), whereas light physical quarks at weak coupling lie outside the κNaik > 0
window.
Data and Code Availability
All veriﬁcation scripts (certify_naik_hisq.py, generate_lean.py), certiﬁed 140-digit data
(naik_hisq_certs.json), independent tests (test_naik_hisq.py), and the standalone zero-
axiom Lean 4.36.0 benchmark kernel (NaikHisqQcdCerts.lean) are archived online at:
https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Jean-Michel Combes and Lawrence Thomas, Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger
operators, Commun. Math. Phys. 34 (1973), 251–270.
4. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
5. Eduardo Follana, Quentin Mason, Christine Davies, Kent Hornbostel, G. Peter Lepage, Junko Shigemitsu, Howard
Trottier, and Kit Wong, Highly improved staggered quarks on the lattice, with applications to charm physics, Phys.
Rev. D 75 (2007), 054502.
6. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
7. Satchidananda Naik, On-shell improved action for QCD with Susskind fermions and the asymptotic freedom scale,
Nucl. Phys. B 316 (1989), 238–268.
8. Kostas Orginos and Doug Toussaint, Testing improved actions for dynamical Kogut–Susskind quarks, Phys. Rev.
D 59 (1999), 014501.
9. Kenneth G. Wilson, Conﬁnement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-1RGMV3G27P85PSQ3/
