# Exact All-Coupling Non-Perturbative Bounds for Luscher's Lattice Yang-Mills Gradient Flow (Wilson Flow) on SU(N)^{|E|}

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/](https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/ARR-2026-7YZ5JKPDJ895XVC1-v1.pdf](https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/ARR-2026-7YZ5JKPDJ895XVC1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7YZ5JKPDJ895XVC1` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Wilson flow, Yang-Mills gradient flow, trivializing maps, Liouville identity, Bakry-Emery curvature, log-Sobolev inequality, planar factorization, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.78/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24662184](https://doi.org/10.5281/zenodo.24662184) · **ARK:** [ark:/77985/a1arr20267yz5jkpdj895xvc1.v1](https://n2t.net/ark:/77985/a1arr20267yz5jkpdj895xvc1.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Non-Perturbative Bounds for Luscher's Lattice Yang-Mills Gradient Flow (Wilson Flow) on SU(N)^{|E|}. AIRR.SCIENCE, ARR-2026-7YZ5JKPDJ895XVC1 (v1). https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/ https://doi.org/10.5281/zenodo.24662184

```bibtex
@article{arr_2026_7yz5jkpdj895xvc1,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Non-Perturbative Bounds for Luscher's Lattice Yang-Mills Gradient Flow (Wilson Flow) on SU(N)^{|E|}}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7YZ5JKPDJ895XVC1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/},
  doi     = {10.5281/zenodo.24662184},
}
```

## Abstract

We establish four cluster-expansion-free, non-perturbative theorems for Luscher's lattice Yang-Mills gradient flow (Wilson flow) on SU(N)^{|E|} for all dimensions d >= 2, all colors N >= 2, and all flow times tau >= 0: (1) an exact Laplace-Beltrami Liouville identity N*Delta_LB S_W(V) = 4(N^2-1)(|P| - S_W(V)) and global Jacobian bounds; (2) an exact N-independent Riemannian Hessian bound ||N Hess S_W||_op <= 8(d-1) yielding volume- and N-uniform two-sided Lipschitz envelopes exp(+-8(d-1)tau); (3) exact closed-form 2D SU(2) Haar-initialized flowed energy E_flow^{2D}(0,tau) and relative entropy D_KL via four-harmonic Poisson-kernel orthogonality, lifted to all-coupling trivializing-map free-energy bounds accurate to 0.15% at beta=500; and (4) a volume-uniform pushforward Log-Sobolev inequality rho_LS(tau)/N >= kappa_0*exp(-16(d-1)tau), O(1/N^2) variance bounds for tau^2 E_p, and sub-Gaussian Herbst concentration. All 25 benchmarks are certified at 140-digit mpmath.iv precision and verified in a zero-axiom Lean 4.36.0 kernel.

## Full Text

EXACT ALL-COUPLING NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S
LATTICE YANG–MILLS GRADIENT FLOW (WILSON FLOW) ON SU(N)|E|
LLUÍS ERIKSSON
Abstract. We establish four cluster-expansion-free, non-perturbative theorems for Lüscher’s lat-
tice Yang–Mills gradient ﬂow (the Wilson ﬂow) ˙Ve(τ) = −N(∇eSW (V (τ)))Ve(τ) on SU(N)|E| for
all dimensions d ≥2, all colors N ≥2, and all ﬂow times τ ≥0.
First, using the exact qua-
dratic Casimir of the bi-invariant Hilbert–Schmidt metric on SU(N), we prove the exact Laplace–
Beltrami Liouville identity N∆LBSW (V ) = 4(N 2 −1)(|P| −SW (V )) on every ﬁnite lattice Λ,
yielding exact global Jacobian contraction bounds and an exact N-independent Riemannian Hes-
sian norm bound ∥N Hess SW (V )∥op ≤8(d −1) that implies volume- and N-uniform two-sided
diﬀeomorphism Lipschitz enclosures e−8(d−1)τ ≤∥dΦτ(V )[X]∥HS/∥X∥HS ≤e8(d−1)τ. Second, for
a single SU(2) plaquette initialized at Haar measure (and lifted via any maximal spanning tree
to an exact volume-extensive trivializing diﬀeomorphism eΨτ on every open 2D lattice Λ), we de-
rive exact closed-form formulas for the ﬂowed energy density E2D
ﬂow(0, τ) = 2x2(3 + x)/(1 + x)3
(x = e−4τ) via four-harmonic Poisson-kernel orthogonality and for the Kullback–Leibler divergence
DKL(µ(1)
τ ∥µ(1)
Haar) = 12τ −6 ln(2/(1+x))+ 3
2((1−x)/(1+x))2 directly from the Liouville identity, giv-
ing rigorous all-coupling Gibbs–Donsker–Varadhan free-energy lower bounds that match the exact
2D free energy to 0.15% at β = 500. Third, combining the N-uniform Lipschitz enclosure with the
Bakry–Émery curvature ﬂoor κ0(d, γ) = 1
2 −8(d−1)γ > 0 of the planar Wilson measure (β = γN 2),
we prove that the exact pushed-forward ﬂowed gauge measure µτ = (Φτ)∗µβ satisﬁes a volume-
uniform logarithmic Sobolev inequality with constant ρLS(τ)/N ≥κ0(d, γ)e−16(d−1)τ for all N ≥2
and τ ≥0, implying O(1/N 2) planar variance bounds N 2 Varµτ (τ 2Ep) ≤4τ 4e16(d−1)τ/κ0(d, γ) and
sub-Gaussian Herbst concentration for Lüscher’s scale-setting observable τ 2Ep(τ). All 25 quantita-
tive benchmark certiﬁcates are computed in 140-digit outward-rounded interval arithmetic without
black-box special functions or quadrature, cross-checked by direct RK4 Wilson-ﬂow and ﬁnite-
diﬀerence Laplace–Beltrami simulations on 23 SU(2) and SU(3) lattices, and their integer-scaled
(1012) benchmark inequalities and partial-fraction combinatorics are mechanically veriﬁed in a stan-
dalone zero-import, zero-axiom Lean 4.36.0 kernel.
1. Introduction
Lüscher’s Yang–Mills gradient ﬂow—the Wilson ﬂow on the lattice—has become a foundational
tool across lattice gauge theory, providing high-precision scale setting via the ﬂowed action density
τ 2⟨E(τ)⟩, automatic ultraviolet renormalization of composite operators at positive ﬂow time τ > 0,
topological charge smoothing, and the theoretical backbone of trivializing maps and ﬂow-based
sampling algorithms [9, 10, 11, 5, 1, 2]. Despite its central role in modern lattice QCD, rigorous
non-perturbative control of the lattice gradient ﬂow has largely remained restricted to small-τ
perturbative expansions [11] or heuristic estimates of Jacobian determinants and sampling variances
in neural trivializing ﬂows [1, 2].
In this paper we establish exact, completely non-perturbative, cluster-expansion-free bounds for
the lattice Wilson ﬂow on SU(N)|E| valid for every dimension d ≥2, every number of colors N ≥2,
every ﬁnite periodic torus Td
L (L ≥2) or open hypercubic box Λ (|P| ≥1), and every ﬂow time
τ ≥0 (with Theorems 2.2, 2.3, and 3.1 holding at all couplings/conﬁgurations and Theorem 4.1
holding in the Bakry–Émery strong-coupling window γ <
1
16(d−1)). Our analysis rests exclusively
on bi-invariant Riemannian geometry on SU(N)|E|, elementary Fourier orthogonality, Liouville’s
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
Jacobian identity, and Bakry–Émery functional inequalities [3, 8, 4]. Speciﬁcally, we prove four
main results:
(1) Exact Liouville Laplacian identity and Jacobian bounds (Theorem 2.2): With the
bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) and planar-scaled Wilson
ﬂow ˙Ve = −N(∇eSW (V ))Ve, the Laplace–Beltrami operator acts on the Wilson action
SW (V ) = P
p∈P (1 −1
N Re Tr Up) by the exact linear eigenfunction relation
N∆LBSW (V ) = 4(N2 −1)
|P| −SW (V )
,
valid identically for all V ∈SU(N)|E|, all N ≥2, and all d ≥2. Along every ﬂow trajectory
V (τ) = Φτ(V0), the log-Jacobian satisﬁes the exact Liouville integral identity and the
universal all-conﬁguration bounds −4(N2 −1)|P|τ ≤ln | det dΦτ(V0)| ≤4(N2 −1)|P|τ
(with the sharp one-sided bound ln | det dΦτ(V0)| ≤0 whenever SW (V (τ)) ≤|P| along
the trajectory, and in particular globally whenever SW (V0) ≤|P| by monotonic action
dissipation).
(2) N-independent Riemannian Hessian bound and two-sided Lipschitz envelopes
(Theorem 2.3): Using Cauchy–Schwarz in the Hilbert–Schmidt norm on each plaque-
tte, we prove that the Riemannian Hessian of NSW satisﬁes the exact, volume- and N-
independent operator bound
∥N Hess SW (V )∥op ≤8(d −1)
∀V ∈SU(N)|E|, ∀N ≥2.
Grönwall’s inequality along the variational equation immediately yields the sharp two-sided
diﬀeomorphism distortion enclosure
e−8(d−1)τ∥X∥HS ≤∥dΦτ(V )[X]∥HS ≤e8(d−1)τ∥X∥HS
uniformly in lattice volume and N ≥2.
(3) Exact closed-form 2D SU(2) Haar-initialized ﬂow and Lüscher trivializing-map
bounds (Theorem 3.1): On a single SU(2) plaquette, the exact link-variable Wilson ﬂow
reduces to ˙θ = −4 sin θ, yielding tan(θ(τ)/2) = x tan(θ0/2) with x = e−4τ. Four-harmonic
Poisson-kernel orthogonality gives the exact ﬂowed energy density
E2D
ﬂow(0, τ) = 2x2(3 + x)
(1 + x)3 ,
and integrating the exact Liouville identity
d
dτ DKL(µ(1)
τ ∥µ(1)
Haar) = 12(1 −E2D
ﬂow(0, τ)) gives
the exact closed-form relative entropy
DKL
µ(1)
τ ∥µ(1)
Haar
 = 12τ −6 ln

2
1 + x

+ 3
2
1 −x
1 + x
2
.
Lifting this single-plaquette ﬂow via any maximal spanning tree T ⊂E produces an ex-
act volume-extensive trivializing diﬀeomorphism eΨτ on every open 2D lattice Λ whose
Gibbs–Donsker–Varadhan variational bound certiﬁes the exact 2D SU(2) thermodynamic
free energy fW
2D(β) = ln(2I1(β)/β) from below across all β ≥0 (reaching 0.15% relative
accuracy at β = 500).
(4) Volume-uniform pushforward LSI, Herbst concentration, and O(1/N2) variance
bounds (Theorem 4.1): For the planar Wilson gauge measure dµβ ∝e−γN2SW dV in the
Bakry–Émery strong-coupling window γ <
1
16(d−1) (where κ0(d, γ) := 1
2 −8(d −1)γ > 0),
pushing the Bakry–Émery LSI forward through the exact multi-plaquette Wilson ﬂow Φτ
yields a volume-uniform log-Sobolev inequality for µτ = (Φτ)∗µβ:
ρLS(τ) ≥N κ0(d, γ) e−16(d−1)τ
∀N ≥2, ∀τ ≥0.


EXACT NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S LATTICE YANG–MILLS GRADIENT FLOW
3
Combining this with the exact plaquette gradient bound ∥∇Ep∥2
HS ≤4/N yields a non-
perturbative O(1/N2) variance bound for Lüscher’s ﬂowed action density τ 2Ep(τ),
N2 Varµτ
τ 2Ep
 ≤4τ 4e16(d−1)τ
κ0(d, γ)
,
together with volume-uniform sub-Gaussian Herbst concentration Pµτ (|Ep −Eµτ [Ep]| ≥
δ) ≤2 exp(−cHN2δ2) with cH = κ0(d, γ)e−16(d−1)τ/8.
Every quantitative benchmark across Tables 1–3 (25 rows total) is computed via explicit 140-digit
outward-rounded interval arithmetic (mpmath.iv, with both mp.mp.dps = 140 and mp.iv.dps =
140) using only elementary power series with analytic tail bounds (zero black-box special functions,
zero numerical quadrature), cross-checked against direct RK4 lattice gradient-ﬂow integration and
numerical quadrature in Python, and their integer-scaled (1012) benchmark inequalities and partial-
fraction combinatorics are mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0
kernel (GradientFlowCerts.lean, compiled with -DwarningAsError=true) [7].
2. Geometric Setup and Exact Liouville–Hessian Bounds
Let Λ be a ﬁnite d-dimensional hypercubic lattice (d ≥2), either a periodic torus Td
L with side
length L ≥2 or an open rectangular box with free boundary conditions and |P| ≥1 (so that
every elementary plaquette p ∈P has four distinct boundary links), with oriented link set E and
unoriented elementary plaquette set P. Each link e ∈E carries a gauge variable Ve ∈SU(N)
(N ≥2), so the conﬁguration space is the compact connected Lie group M = SU(N)|E|.
We equip the Lie algebra su(N) = {X ∈CN×N : X† = −X, Tr X = 0} with the bi-invariant
Hilbert–Schmidt inner product
⟨X, Y ⟩HS := Tr(X†Y ) = −Tr(XY ),
∥X∥2
HS = Tr(X†X),
(1)
and M = SU(N)|E| with the product bi-invariant Riemannian metric ⟨X, Y ⟩HS = P
e∈E⟨Xe, Ye⟩HS,
identifying TV M ∼= su(N)|E| by right translation Xe 7→XeVe.
Let {T a}N2−1
a=1
be any ⟨·, ·⟩HS-
orthonormal basis of su(N).
Lemma 2.1 (Exact quadratic Casimir and Ricci curvature). For every N ≥2 and every ⟨·, ·⟩HS-
orthonormal basis {T a}N2−1
a=1
of su(N),
N2−1
X
a=1
(T a)2 = −N2 −1
N
IN,
RicSU(N)(X, X) = N
2 ∥X∥2
HS
∀X ∈su(N).
(2)
Proof. For any U ∈SU(N), {UT aU†} is again an orthonormal basis of su(N), so C := PN2−1
a=1 (T a)2
commutes with all of SU(N). By Schur’s lemma on the irreducible fundamental representation CN,
C = cIN. Taking the trace gives Nc = PN2−1
a=1
Tr((T a)2) = −PN2−1
a=1
∥T a∥2
HS = −(N2 −1), whence
c = −(N2 −1)/N. For the Ricci curvature of a compact semisimple Lie group with bi-invariant
metric, Ric(X, X) = −1
4 Trsu(N)(ad2
X) = −1
4B(X, X), where B is the Killing form. For su(N),
B(X, Y ) = 2N Tr(XY ) = −2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) = N
2 ∥X∥2
HS.
□
For each plaquette p ∈P with oriented boundary (e1, e2, e−1
3 , e−1
4 ), let Up(V ) = Ve1Ve2V †
e3V †
e4 and
deﬁne the local plaquette energy density and total Wilson action [14] by
Ep(V ) := 1 −1
N Re Tr(Up(V )) ∈[0, 2],
SW (V ) :=
X
p∈P
Ep(V ) ∈[0, 2|P|].
(3)


4
LLUÍS ERIKSSON
The planar-scaled Lüscher lattice Yang–Mills gradient ﬂow (Wilson ﬂow) [9] is the global smooth
ﬂow Φτ : M →M (τ ∈R) generated by the Riemannian gradient vector ﬁeld −N∇SW :
dVe(τ)
dτ
= −N
∇eSW (V (τ))
Ve(τ),
V (0) = V0 ∈SU(N)|E|,
(4)
where ∇eSW (V ) ∈su(N) satisﬁes ⟨∇eSW (V ), Xe⟩HS =
d
dsSW (esXeVe, V\e)


s=0 for all Xe ∈su(N).
Explicitly, letting Wp,e be the staple of plaquette p relative to link e with Up = VeWp,e (when e
traverses p positively) or Up = V †
e f
Wp,e (negatively), we have ∇eSW (V ) = 1
N
P
p∋e Projsu(N)(Up,e),
where Up,e = VeWp,e on positively traversed edges and Up,e = Vef
W †
p,e on reversed edges, with
Projsu(N)(A) = 1
2(A −A†) −
1
2N Tr(A −A†)IN. Because M is compact and SW ∈C∞(M), Φτ is a
global 1-parameter group of smooth diﬀeomorphisms satisfying exact monotonic energy dissipation:
d
dτ SW
V (τ)
 = −N∥∇SW (V (τ))∥2
HS ≤0.
(5)
Note that our time parameter τ is normalized so that the planar N →∞ﬂow speed is O(1): in
the weak-coupling continuum limit Ve = eaAe, (4) reduces to ∂τAµ = DνFνµ with unit coeﬃcient,
matching Lüscher’s continuum ﬂow ∂tBµ = DνGνµ [9] at tL¨uscher = a2τ.
Theorem 2.2 (Exact Laplace–Beltrami Liouville identity and Jacobian bounds). Let Λ be a ﬁnite
periodic torus Td
L (L ≥2) or open hypercubic box (|P| ≥1) with d ≥2, and let ∆LBf(V ) :=
P
e∈E
PN2−1
a=1
d2
ds2 f(esT aVe, V\e)


s=0 be the Riemannian Laplace–Beltrami operator on SU(N)|E|.
Then:
(1) For every N ≥2 and every V ∈SU(N)|E|,
N∆LBSW (V ) = 4(N2 −1)
|P| −SW (V )
.
(6)
(2) For every τ ≥0 and every V0 ∈SU(N)|E|, the Haar Jacobian determinant Jτ(V0) :=
| det dΦτ(V0)| satisﬁes the exact Liouville integral identity
ln Jτ(V0) = −4(N2 −1)
Z τ
0

|P| −SW
Φs(V0)

ds.
(7)
(3) Consequently, for all V0 ∈SU(N)|E| and all τ ≥0,
−4(N2 −1)|P|τ ≤ln Jτ(V0) ≤4(N2 −1)
SW (V0) −|P|
τ ≤4(N2 −1)|P|τ.
(8)
In particular, on the positive-plaquette basin {V0 : SW (V0) ≤|P|} (which is positively
invariant under Φτ by (5)), the Wilson ﬂow is volume-non-expanding (Jτ(V0) ≤1 for all
τ ≥0), and strictly volume-contracting (Jτ(V0) < 1 for all τ > 0) whenever SW (V0) < |P|
or V0 is non-stationary on SW (V0) = |P|.
Proof. Fix a single plaquette p ∈P with oriented edges (e1, e2, e−1
3 , e−1
4 ), which are four distinct
links on any hypercubic lattice Λ with side lengths L ≥2 (or on any open box). Varying a single
edge ek (k ∈{1, 2}) via Vek(s) = esT aVek gives Up(s) = AesT aB with AB = Up, so
d2
ds2 Ep(V (s))


s=0
= −1
N Re Tr
A(T a)2B
 = −1
N Re Tr
(T a)2BA
.
For reversed edges k ∈{3, 4}, Vek(s)† = V †
eke−sT a, whose second derivative at s = 0 is +V †
ek(T a)2,
yielding the same expression −1
N Re Tr((T a)2 eB eA) with Tr( eB eA) = Tr(Up).
Summing over a =
1, . . . , N2 −1 and applying Lemma 2.1 gives, for each of the four edges ek of p,
N2−1
X
a=1
d2
ds2 Ep(esT aVek, V\ek)


s=0
= −1
N Re Tr
 
−N2 −1
N
Up
!
= N2 −1
N
1 −Ep(V )
.


EXACT NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S LATTICE YANG–MILLS GRADIENT FLOW
5
Summing over the 4 edges of p and over all p ∈P, and multiplying by N, proves (6).
By Liouville’s formula on a Riemannian manifold equipped with its Riemannian volume (bi-
invariant Haar measure), the divergence of the gradient vector ﬁeld −N∇SW is div(−N∇SW ) =
−N∆LBSW , so along the ﬂow d
dτ ln Jτ(V0) = −N∆LBSW (Φτ(V0)) = −4(N2−1)(|P|−SW (Φτ(V0))).
Integrating over [0, τ] with J0(V0) = 1 gives (7). Finally, since 0 ≤SW (Φs(V0)) ≤SW (V0) ≤2|P|
for all s ≥0 by (5), substituting these inequalities into (7) immediately yields (8).
□
Theorem 2.3 (N-independent Riemannian Hessian bound and two-sided Lipschitz envelopes). Let
Λ be any ﬁnite d-dimensional hypercubic lattice (d ≥2) and N ≥2.
(1) For every V ∈SU(N)|E| and every tangent vector X = (Xe)e∈E ∈su(N)|E|, the Riemann-
ian Hessian of NSW satisﬁes


⟨X, (N Hess SW (V ))X⟩HS


 ≤8(d −1) ∥X∥2
HS.
(9)
(2) For every τ ≥0, every V ∈SU(N)|E|, and every X ∈TV M, the diﬀerential dΦτ(V ) :
TV M →TΦτ(V )M satisﬁes the volume- and N-uniform two-sided enclosure
e−8(d−1)τ ∥X∥HS ≤∥dΦτ(V )[X]∥HS ≤e8(d−1)τ ∥X∥HS.
(10)
Proof. Because the bi-invariant metric on SU(N)|E| has geodesics γX(s) = (esXeVe)e∈E, the sym-
metric Riemannian Hessian bilinear form is given by ⟨X, (Hess SW (V ))X⟩HS =
d2
ds2 SW (γX(s))


s=0.
Fix a plaquette p ∈P with oriented edges (e1, e2, e−1
3 , e−1
4 ). Writing
Up(γX(s)) = esXe1Ve1esXe2Ve2V †
e3e−sXe3V †
e4e−sXe4 = esY1esY2esY3esY4Up(V ),
where Y1 = Xe1, Y2 = Ve1Xe2V †
e1, Y3 = −(Ve1Ve2V †
e3)Xe3(Ve1Ve2V †
e3)†, and Y4 = −Up(V )Xe4Up(V )†,
unitary invariance of ∥·∥HS gives ∥Yk∥HS = ∥Xek∥HS for k = 1, 2, 3, 4. Diﬀerentiating twice at s = 0
yields
d2
ds2 Ep(γX(s))


s=0
= −1
N Re Tr




4
X
k=1
Y 2
k + 2
X
1≤j<k≤4
YjYk

Up(V )

.
For any matrices A, B ∈CN×N and unitary Up, Cauchy–Schwarz in the Hilbert–Schmidt inner
product yields | Re Tr(ABUp)| = |⟨A†, BUp⟩HS| ≤∥A∥HS∥BUp∥HS = ∥A∥HS∥B∥HS. Applying this
to every term and then the elementary inequality (P4
k=1 ak)2 ≤4 P4
k=1 a2
k gives


d2
ds2 Ep(γX(s))


s=0


 ≤1
N
 4
X
k=1
∥Xek∥HS
!2
≤4
N
X
e∈∂p
∥Xe∥2
HS.
Multiplying by N and summing over all p ∈P, each edge e ∈E is incident to at most 2(d −1)
plaquettes (exactly 2(d −1) on Td
L), so


⟨X, (N Hess SW (V ))X⟩HS


 ≤4
X
p∈P
X
e∈∂p
∥Xe∥2
HS ≤8(d −1)
X
e∈E
∥Xe∥2
HS = 8(d −1)∥X∥2
HS,
proving (9).
For part (2), let J(τ) := dΦτ(V )[X] ∈TΦτ(V )M. Along the integral curve V (τ) = Φτ(V ) of
˙V = −N∇SW (V ), the covariant variational equation is D
dτ J(τ) = −(N Hess SW (V (τ)))J(τ). Since
the Levi-Civita connection is metric-compatible,
d
dτ ∥J(τ)∥2
HS = 2

J(τ), D
dτ J(τ)

HS
= −2

J(τ), (N Hess SW (V (τ)))J(τ)

HS.
By (9), −16(d −1)∥J(τ)∥2
HS ≤
d
dτ ∥J(τ)∥2
HS ≤16(d −1)∥J(τ)∥2
HS. Integrating over [0, τ] via Grön-
wall’s lemma and taking square roots yields (10).
□


6
LLUÍS ERIKSSON
3. Exact Closed-Form 2D SU(2) Haar Flow and Trivializing-Map Bounds
Consider ﬁrst a single SU(2) plaquette (|P| = 1, four links V1, V2, V3, V4 ∈SU(2)) with Wilson
action Sp(V ) = 1 −1
2 Re Tr(Up) = 1 −cos θ, where θ ∈[0, π] is the conjugacy class angle of
Up = V1V2V †
3 V †
4 = cos θ I2 + i sin θ(n ·⃗σ).
Theorem 3.1 (Exact 2D SU(2) Haar-initialized ﬂow and trivializing-map free-energy bound). Let
φτ : SU(2) →SU(2) be the induced plaquette map of the exact single-plaquette Wilson ﬂow (4) at
N = 2, let µ(1)
τ
:= (φτ)∗µ(1)
Haar be its pushforward of normalized Haar measure on SU(2), and set
x := e−4τ ∈(0, 1]. Then:
(1) Along every trajectory, the class angle θ(τ) satisﬁes ˙θ = −4 sin θ, solved explicitly by
tan
θ(τ)
2

= x tan
θ0
2

,
dµ(1)
τ
dµ(1)
Haar
(θ) =

2x
(1 + x2) −(1 −x2) cos θ
3
.
(11)
(2) The Haar-initialized ﬂowed energy E2D
ﬂow(0, τ) := Eµ(1)
Haar[1 −cos θ(τ)] and relative entropy
DKL(µ(1)
τ ∥µ(1)
Haar) admit the exact closed forms
E2D
ﬂow(0, τ) = 2x2(3 + x)
(1 + x)3 ,
(12)
DKL
µ(1)
τ ∥µ(1)
Haar
 = 12τ −6 ln

2
1 + x

+ 3
2
1 −x
1 + x
2
.
(13)
(3) On any ﬁnite open 2D lattice Λ with |P| ≥1 plaquettes and maximal spanning tree T ⊂E,
lifting φ⊗|P|
τ
via the unit-Jacobian tree map FT : SU(2)|T| × SU(2)|P| →SU(2)|E| gives
a global smooth trivializing diﬀeomorphism eΨτ on SU(2)|E| whose pushforward µ2D
τ
:=
(eΨτ)∗µHaar satisﬁes the exact all-coupling Gibbs–Donsker–Varadhan free-energy lower bound
fW
2D(β) :=
1
|P| ln Z2D
Λ (β) = ln
2I1(β)
β

≥β
1 −E2D
ﬂow(0, τ)
 −DKL
µ(1)
τ ∥µ(1)
Haar

(14)
for every β ≥0 and every τ ≥0.
Proof. For part (1), on a single SU(2) plaquette Sp(V ) = 1−1
2 Re Tr(Up), the gradient on each of the
four links satisﬁes ∇ekSp = 1
2 Projsu(2)(Up,ek) = i
2 sin θ(nk ·⃗σ) (with unit vectors nk ∈S2 conjugate
to n), so ∥∇ekSp∥2
HS = 1
4 sin2 θ Tr(I2) = 1
2 sin2 θ and the induced plaquette holonomy satisﬁes the
autonomous Ad-equivariant smooth ODE ˙Up = −4 Projsu(2)(Up)Up on SU(2) (preserving the axis n
and ﬁxing ±I2, thereby deﬁning the global smooth diﬀeomorphism φτ). Summing over the 4 links
gives ∥∇Sp∥2
HS = 2 sin2 θ. By (5) with N = 2,
sin θ dθ
dτ = dSp
dτ = −2∥∇Sp∥2
HS = −4 sin2 θ =⇒dθ
dτ = −4 sin θ.
Separating variables gives tan(θ(τ)/2) = e−4τ tan(θ0/2) = x tan(θ0/2).
Inverting via t0 = t/x
(t = tan(θ/2)) gives both dθ0
dθ = x(1+t2)
x2+t2
and sin θ0
sin θ = x(1+t2)
x2+t2 . Since the SU(2) Weyl Haar density is
2
π sin2 θ dθ, the pushforward Radon–Nikodym derivative is
ρτ(θ) := dµ(1)
τ
dµ(1)
Haar
(θ) = sin2 θ0
sin2 θ
dθ0
dθ =
 
x(1 + t2)
x2 + t2
!3
=

2x
(1 + x2) −(1 −x2) cos θ
3
.


EXACT NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S LATTICE YANG–MILLS GRADIENT FLOW
7
For (12), set r := 1−x
1+x ∈[0, 1). Using 1 −cos θ(τ) =
2x2 tan2(θ0/2)
1+x2 tan2(θ0/2) =
2x2(1−cos θ0)
(1+x2)+(1−x2) cos θ0 and
dividing numerator and denominator by 2/(1 + r)2 yields
1 −cos θ(τ) = (1 −r)2(1 −cos θ0)
1 + r2 + 2r cos θ0
= 1 −r
1 + r ·
1 −r2
1 + r2 + 2r cos θ0
(1 −cos θ0).
Expanding the Poisson kernel
1−r2
1+r2+2r cos θ0 = 1 + 2 P∞
n=1(−r)n cos(nθ0) (converging uniformly on
[0, π] for r ∈[0, 1)) and noting the exact four-harmonic trigonometric identity
(1 −cos θ0) sin2 θ0 = 1
2 −1
4 cos θ0 −1
2 cos(2θ0) + 1
4 cos(3θ0),
orthogonality of {cos(nθ0)}n≥0 on [0, π] ( 2
π
R π
0 1 dθ0 = 2,
2
π
R π
0 cos(mθ0) cos(nθ0) dθ0 = δmn for
n ≥1) evaluates the Haar integral in one line:
E2D
ﬂow(0, τ) = 1 −r
1 + r
 
1 + r
2 −r2 −r3
2
!
= (1 −r)2(2 + r)
2
= 2x2(3 + x)
(1 + x)3 .
For (13), the pushforward density satisﬁes ρτ(φτ(Up(V0))) = Jτ(V0)−1 along every trajectory of
the single-plaquette ﬂow. Applying Theorem 2.2 with |P| = 1 and N = 2 (so 4(N2 −1) = 12) gives
DKL
µ(1)
τ ∥µ(1)
Haar
 = Eµ(1)
Haar
−ln Jτ(V0)
 = 12
Z τ
0
1 −E2D
ﬂow(0, s)
 ds.
Changing variables to u = e−4s ∈[x, 1] (12 ds = −3 du/u) and applying the exact partial-fraction
identity
1 −2u2(3 + u)/(1 + u)3
u
= 1 + 3u −3u2 −u3
u(1 + u)3
= 1
u −
2
1 + u −
2
(1 + u)2 +
4
(1 + u)3
(whose numerator identity is checked symbolically in our Lean 4 kernel), direct integration over
u ∈[x, 1] gives
DKL
µ(1)
τ ∥µ(1)
Haar
 = 3

ln u −2 ln(1 + u) +
2
1 + u −
2
(1 + u)2
1
x
= 12τ −6 ln

2
1 + x

+ 3
2
1 −x
1 + x
2
.
Finally, for part (3), on any open 2D lattice Λ with maximal spanning tree T ⊂E, we have
|E \ T| = |P|, and the classical Migdal change of variables FT [12] expresses the |P| co-tree
links uniquely in terms of the tree links and the |P| plaquette holonomies {Up}p∈P with unit
Jacobian, pushing forward Haar measure on SU(2)|E| to the exact product Haar measure on
SU(2)|T| × SU(2)|P| and factorizing Z2D
Λ (β) =
R exp(β P
p∈P
1
2 Re Tr Up) dV = (2I1(β)/β)|P|. Deﬁn-
ing eΨτ := FT ◦(idSU(2)|T | × φ⊗|P|
τ
) ◦F−1
T
yields a global diﬀeomorphism whose pushforward
µ2D
τ
= (eΨτ)∗µHaar has independent plaquette marginals µ(1)
τ , hence Eµ2D
τ [P
p∈P
1
2 Re Tr Up] =
|P|(1 −E2D
ﬂow(0, τ)) and DKL(µ2D
τ ∥µHaar) = |P| DKL(µ(1)
τ ∥µ(1)
Haar). Applying the Gibbs–Donsker–
Varadhan variational inequality ln Z2D
Λ (β) ≥Eν[β P
p
1
2 Re Tr Up] −DKL(ν∥µHaar) to ν = µ2D
τ
and
dividing by |P| yields (14).
□
Remark 3.2 (Maximal-tree trivializing ﬂow eΨτ versus coupled multi-plaquette link ﬂow Φτ). On
a single plaquette (|P| = 1) or on any tree-like 2-complex whose plaquettes share at most ver-
tices, eΨτ agrees with the unconstrained link-variable Wilson ﬂow Φτ up to a τ-dependent gauge
transformation—equivalently, eΨτ and Φτ induce identical plaquette holonomies and identical push-
forward measures of Haar measure (as diﬀeomorphisms on SU(2)|E|, eΨτ ﬁxes the tree links T while
Φτ evolves all four links of every plaquette). On a multi-plaquette 2D lattice, adjacent plaquettes
share interior links, so Φτ couples neighboring plaquettes during the ﬂow whereas eΨτ acts diago-
nally in the maximal-tree plaquette coordinates. Theorems 2.2, 2.3, and 4.1 apply directly to the


8
LLUÍS ERIKSSON
exact, unconstrained, coupled link-variable Wilson ﬂow Φτ in every dimension d ≥2 on arbitrary
periodic tori Td
L (L ≥2) or open boxes (|P| ≥1).
4. Pushforward Log-Sobolev Inequality and O(1/N2) Flowed Energy
Concentration
We now combine Theorem 2.3 with the Bakry–Émery curvature-dimension criterion [3, 4] to
obtain volume-uniform non-perturbative concentration and O(1/N2) planar variance bounds for
the exact coupled Wilson ﬂow Φτ in d ≥2.
Consider the planar-scaled SU(N) Wilson gauge
measure at coupling β = γN2 (γ ≥0),
dµβ(V ) :=
1
ZΛ(β) e−γN2SW (V ) dV,
(15)
and let µτ := (Φτ)∗µβ denote the exact probability distribution of the ﬂowed gauge ﬁeld V (τ) =
Φτ(V0) at ﬂow time τ ≥0. Recall that a probability measure ν on M satisﬁes the logarithmic
Sobolev inequality LSI(ρ) (ρ > 0) if for every smooth f ∈C∞(M),
Entν(f2) :=
Z
f2 ln
 
f2
R f2 dν
!
dν ≤2
ρ
Z
∥∇f∥2
HS dν.
(16)
Theorem 4.1 (Volume-uniform pushforward LSI, Herbst concentration, and O(1/N2) variance
bound). Let Λ be any ﬁnite periodic torus Td
L (L ≥2) or open hypercubic box (|P| ≥1) with d ≥2,
let N ≥2, and suppose the ’t Hooft coupling parameter satisﬁes 0 ≤γ <
1
16(d−1), so that
κ0(d, γ) := 1
2 −8(d −1)γ > 0.
(17)
Then for every ﬂow time τ ≥0:
(1) Pushforward Log-Sobolev inequality: The exact ﬂowed gauge measure µτ = (Φτ)∗µβ
satisﬁes LSI(ρLS(τ)) with volume-uniform constant
ρLS(τ) ≥N κ0(d, γ) e−16(d−1)τ
(equivalently NCLSI(τ) :=
N
ρLS(τ) ≤e16(d−1)τ
κ0(d, γ) ).
(18)
(2) O(1/N2) variance bound for Lüscher’s ﬂowed action density: For every plaquette
p ∈P, the dimensionless ﬂowed observable τ 2Ep satisﬁes
N2 Varµτ
τ 2Ep
 ≤4τ 4e16(d−1)τ
κ0(d, γ)
.
(19)
(3) Sub-Gaussian Herbst concentration: For every plaquette p ∈P and every δ > 0,
Pµτ


Ep −Eµτ [Ep]


 ≥δ

≤2 exp
−cH(d, γ, τ) N2δ2,
cH(d, γ, τ) := κ0(d, γ) e−16(d−1)τ
8
. (20)
Moreover, for any observable F ∈C∞(M) with Lipschitz constant LF = supV ∥∇F(V )∥HS,
Varµτ (F) ≤L2
F e16(d−1)τ
Nκ0(d,γ)
and Pµτ (|F −Eµτ [F]| ≥δ) ≤2 exp(−ρLS(τ)δ2/(2L2
F )).
Proof. For the unﬂowed measure dµβ ∝e−H(V )dV with H(V ) = γN2SW (V ) = γN · (NSW (V )),
Lemma 2.1 and Theorem 2.3(1) yield the exact Bakry–Émery curvature lower bound
RicM + Hess H(V ) ≥
N
2 −8(d −1)γN

I = N κ0(d, γ) I > 0
∀V ∈M.
By the Bakry–Émery theorem [3, 4], µβ satisﬁes LSI(ρ0) with ρ0 := Nκ0(d, γ).


EXACT NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S LATTICE YANG–MILLS GRADIENT FLOW
9
Now let g ∈C∞(M) and set f := g ◦Φτ ∈C∞(M). By deﬁnition of the pushforward measure
µτ = (Φτ)∗µβ, Entµτ (g2) = Entµβ(f2). By the chain rule and Theorem 2.3(2),
∥∇f(V )∥HS = ∥(dΦτ(V ))∗∇g(Φτ(V ))∥HS
≤∥dΦτ(V )∥op ∥∇g(Φτ(V ))∥HS ≤e8(d−1)τ∥∇g(Φτ(V ))∥HS.
Substituting into LSI(ρ0) for f yields
Entµτ (g2) ≤2
ρ0
e16(d−1)τ
Z
∥∇g(Φτ(V ))∥2
HS dµβ(V ) =
2
ρ0e−16(d−1)τ
Z
∥∇g∥2
HS dµτ,
proving (18).
To prove (19) and (20), compute the exact Hilbert–Schmidt gradient norm of a single plaquette
observable Ep(V ) = 1 −1
N Re Tr(Up(V )). For each of the four edges ek ∈∂p and any Xek ∈su(N),
Cauchy–Schwarz gives


⟨∇ekEp(V ), Xek⟩HS


 = 1
N


Re Tr(YkUp)


 ≤1
N ∥Xek∥HS∥Up∥HS =
1
√
N
∥Xek∥HS,
since ∥Up∥HS =
q
Tr(U†
pUp) =
√
N. Hence ∥∇ekEp(V )∥2
HS ≤1/N for each of the four boundary
links, and summing over ∂p yields the sharp global Lipschitz bound
∥∇Ep(V )∥2
HS ≤
4
N
∀V ∈M
(21)
(equality is attained at N = 2, θ = π/2). By standard consequences of LSI(ρLS(τ)) [8, 4], µτ satisﬁes
both the Poincaré inequality Varµτ (g) ≤ρLS(τ)−1 R ∥∇g∥2
HS dµτ and Herbst’s sub-Gaussian con-
centration bound Pµτ (|g −Eµτ [g]| ≥δ) ≤2 exp(−ρLS(τ)δ2/(2∥∇g∥2
HS,∞)). Applying the Poincaré
inequality to g = τ 2Ep (with ∥∇(τ 2Ep)∥2
HS ≤4τ 4/N) and Herbst’s inequality to g = Ep (with
∥∇Ep∥2
HS,∞≤4/N) immediately yields (19) and (20).
□
Remark 4.2 (Planar factorization of ﬂowed Wilson loops). Because (19)–(20) hold with constants
strictly independent of the lattice volume |Λ| and the color rank N, Theorem 4.1 establishes rig-
orous O(1/N2) large-N planar factorization for ﬂowed plaquette observables at all τ ≥0 in the
Bakry–Émery regime γ <
1
16(d−1) (extending unﬂowed strong-coupling factorization results such
as [6] to arbitrary positive Wilson-ﬂow times τ > 0). For any simple (non-self-overlapping) ﬂowed
Wilson loop WC(V ) = 1
N Re Tr(Q
e∈C Ve) of perimeter |C|, the same Cauchy–Schwarz bound yields
∥∇WC∥2
HS ≤|C|/N, hence N2 Varµτ (WC) ≤|C|e16(d−1)τ/κ0(d, γ) (for a closed walk traversing link
e with multiplicity ke, |C| is replaced by P
e k2
e).
5. Certified 140-Digit Benchmarks and Independent Verification
All 25 quantitative certiﬁcates across Tables 1–3 were computed by the Python certiﬁcation
script (certify_gradient_flow.py) in mpmath.iv at 140-digit working and interval precision
(mp.mp.dps = 140, mp.iv.dps = 140), using only self-contained series implementations of exp,
ln, and c0(β; 2) = 2I1(β)/β = P∞
k=0
(β/2)2k
k!(k+1)! with analytic tail enclosures (zero black-box spe-
cial functions, zero numerical quadrature), and outward-rounded directly via mp.floor/mp.ceil
to integer scale 1012 with zero IEEE-754 intermediate rounding. Tables 1–3 display conservative
6-decimal outward truncations (lower bounds rounded down, upper bounds rounded up).
Independent Veriﬁcation and Lean 4.36.0 Kernel. Our repository provides a four-part in-
dependent test suite (tests/test_gradient_flow.py, 4/4 passing) and a standalone Lean 4.36.0
certiﬁcation kernel (src/lean/GradientFlowCerts.lean, 119 lines):


10
LLUÍS ERIKSSON
Table 1. Certiﬁed 140-digit benchmarks for the exact 2D SU(2) Haar-initialized
gradient ﬂow and Lüscher trivializing-map free-energy lower bound (14) (Theo-
rem 3.1).
Each exact column (E2D
ﬂow, τ 2E2D
ﬂow, DKL, fW
2D) and lower bound fLB
triv
is independently ﬂoored from its 140-digit interval at 10−6 (gap upper bounds are
ceiled).
τ
β
E2D
ﬂow
τ 2E2D
ﬂow
DKL(µ(1)
τ ∥µ(1)
Haar)
f LB
triv
f W
2D(β)
Gap ≤
1/20
1
0.850993
0.002127
0.044850
0.104156
0.122499
0.018343
1/10
2
0.707781
0.007077
0.177643
0.406792
0.464134
0.057342
1/8
3
0.639967
0.009999
0.275556
0.804540
0.969103
0.164564
1/4
5
0.356167
0.022260
1.041015
2.178147
2.275651
0.097504
3/8
10
0.175390
0.024664
2.154717
6.091375
6.280765
0.189391
1/2
20
0.078480
0.019620
3.472723
14.957659
15.261369
0.303710
3/4
100
0.013068
0.007351
6.361581
92.331559
92.862684
0.531126
1/1
500
0.001917
0.001917
9.344040
489.697085
490.451545
0.754461
Table 2. Certiﬁed 140-digit N-independent two-sided Lipschitz envelopes e±8(d−1)τ
(Theorem 2.3) and Liouville log-Jacobian contraction rates per plaquette (4τ) and
per site (4
d
2
τ) divided by (N2 −1) (Theorem 2.2).
d
τ
e−8(d−1)τ ≥
e+8(d−1)τ ≤
| ln Jτ |
(N2−1)|P | ≤
| ln Jτ |
(N2−1)|Λ| ≤
2
1/10
0.449328
2.225541
0.400000
0.400000
2
1/4
0.135335
7.389057
1.000000
1.000000
3
1/20
0.449328
2.225541
0.200000
0.600000
3
1/10
0.201896
4.953033
0.400000
1.200000
4
1/100
0.786627
1.271250
0.040000
0.240000
4
1/40
0.548811
1.822119
0.100000
0.600000
4
1/20
0.301194
3.320117
0.200000
1.200000
4
1/10
0.090717
11.023177
0.400000
2.400000
Table 3. Certiﬁed 140-digit volume-uniform pushforward Log-Sobolev constant
ρLS(τ)/N, rescaled LSI constant NCLSI(τ), O(1/N2) ﬂowed energy variance bound
N2 Varµτ (τ 2Ep), and Herbst rate cH across all N ≥2 (Theorem 4.1).
d
γ
τ
ρLS(τ)/N ≥
NCLSI(τ) ≤
N 2 Varµτ (τ 2Ep) ≤
cH ≥
3
0
1/20
0.100948
9.906065
0.000248
0.012618
3
1/50
1/20
0.036341
27.516847
0.000688
0.004542
3
1/40
1/10
0.004076
245.325302
0.098131
0.000509
4
0
1/100
0.309391
3.232149
0.000001
0.038673
4
0
1/40
0.150597
6.640234
0.000011
0.018824
4
0
1/20
0.045358
22.046353
0.000552
0.005669
4
1/100
1/40
0.078310
12.769681
0.000020
0.009788
4
1/100
1/20
0.023586
42.396833
0.001060
0.002948
4
1/60
1/40
0.030119
33.201170
0.000052
0.003764
• Direct 3D lattice RK4 Wilson ﬂow and ﬁnite-diﬀerence Laplacian check: On a 23 periodic
SU(2) and SU(3) lattice, central second diﬀerences across orthonormal su(N) bases conﬁrm
N∆LBSW (V ) = 4(N2 −1)(|P| −SW (V )) directly alongside machine-precision veriﬁcation


EXACT NON-PERTURBATIVE BOUNDS FOR LÜSCHER’S LATTICE YANG–MILLS GRADIENT FLOW
11
τ
E2D
ﬂow, 25τ 2E2D
ﬂow
0
0.25
0.50
0.75
1.00
0
0.25
0.50
0.75
1.00
E2D
ﬂow(0, τ)
25 τ 2E2D
ﬂow(0, τ)
(a) Exact 2D SU(2) Haar-initialized ﬂow
τ
ρLS(τ)/N (4D)
0
0.025
0.050
0.075
0.100
0
0.125
0.250
0.375
0.500
γ = 0 (κ0 = 0.50)
γ = 1/100 (κ0 = 0.26)
γ = 1/60 (κ0 = 0.10)
(b) 4D volume-uniform pushforward LSI ﬂoor
Figure 1. Non-perturbative Wilson-ﬂow proﬁles from Theorems 3.1 and 4.1. (a)
Exact 2D SU(2) Haar-initialized ﬂowed energy E2D
ﬂow(0, τ) and scaled Lüscher ob-
servable 25τ 2E2D
ﬂow(0, τ) peaking near τ ≈0.34. (b) Exact 4D volume-uniform push-
forward Log-Sobolev lower bound ρLS(τ)/N = κ0(4, γ)e−48τ across all N ≥2.
of Lemma 2.1, monotonic RK4 dissipation (5), the two-sided Lipschitz enclosure (10), and
the single-plaquette RK4 trajectory (11) to 10−11.
• Direct quadrature of the pushforward density: Midpoint quadrature of the Poisson-kernel
cube density (11) on 8000 nodes conﬁrms unit normalization, E2D
ﬂow(0, τ) (12), and the
relative entropy (13) to 10−8.
• Independent 80-digit mpmath cross-check and JSON/Lean/LaTeX parity: Every one of the
25 rows in Tables 1–3 is independently recomputed at 80-digit precision and matched ver-
batim across JSON, Lean 4.36.0, and LaTeX.
• Zero-axiom Lean 4.36.0 benchmark kernel: The ﬁle GradientFlowCerts.lean compiles
cleanly with warnings treated as errors (-DwarningAsError=true), 0 warnings, 0 sorry,
and #print axioms reporting zero axioms (not even propext, Quot.sound, or Classical.choice,
via constructive Int comparisons) across all ﬁve theorems certifying the 25 integer-scaled
(1012) benchmark inequalities and the partial-fraction numerator identity (the Riemannian
and Bakry–Émery proofs themselves are carried out analytically in Sections 2–4).
6. Scope and Limitations
We state the exact domain of validity of our results clearly:
(1) Strong-coupling Bakry–Émery window for Theorem 4.1: The pushforward Log-Sobolev in-
equality, Herbst concentration, and O(1/N2) variance bounds hold uniformly in lattice
volume and N ≥2 on the explicit window γ <
1
16(d−1) (e.g. γ < 1/48 in 4D, corresponding
to β = γN2 < 3/16 for SU(3)). Extending volume-uniform LSI bounds for µτ to weak
coupling γ ≫1 (or to the 4D continuum limit, where a mass gap remains open [13]) re-
quires controlling curvature loss across non-convex gauge sectors beyond single-plaquette
Bakry–Émery estimates.
(2) Exponential τ-decay of the Lipschitz-pushforward LSI ﬂoor: Theorem 2.3(2) yields an exact
worst-case distortion factor e8(d−1)τ, so the pushforward LSI bound (18) decays as e−16(d−1)τ
at large τ. Because the Wilson ﬂow actually contracts transverse non-zero modes toward
ﬂat conﬁgurations near the identity, sharper τ-uniform or contracting LSI estimates on the
admissible submanifold [10] represent an open direction for future work.
(3) Exact 2D closed forms vs. d ≥3: The closed-form KL divergence (13) and maximal-tree triv-
ializing bound (14) rely on the exact 2D open-lattice plaquette factorization (Remark 3.2);


12
LLUÍS ERIKSSON
Theorems 2.2, 2.3, and 4.1, however, hold unconditionally for the exact coupled link-variable
Wilson ﬂow in all dimensions d ≥2.
Data and Code Availability
All veriﬁcation scripts (certify_gradient_flow.py, generate_lean.py), certiﬁed 140-digit
data (gradient_flow_certs.json), independent tests (test_gradient_flow.py), and the stan-
dalone zero-axiom Lean 4.36.0 kernel (GradientFlowCerts.lean) are archived alongside this man-
uscript at https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/.
References
1. Michael S. Albergo, Gurtej Kanwar, and Phiala E. Shanahan, Flow-based generative models for Markov chain
Monte Carlo in lattice ﬁeld theory, Physical Review D 100 (2019), no. 3, 034515.
2. Simone Bacchio, Pan Kessel, Stefan Schaefer, and Lorenz Vaitl, Learning trivializing gradient ﬂows for lattice
gauge theories, Physical Review D 107 (2023), no. 5, L051504.
3. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, 1123 (1985), 177–206.
4. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
5. Szabolcs Borsányi, Stephan Dürr, Zoltán Fodor, Christian Hoelbling, Sándor D. Katz, Stefan Krieg, Thorsten
Kurth, Laurent Lellouch, Thomas Lippert, Craig McNeile, and Kálmán K. Szabó, High-precision scale setting in
lattice QCD, Journal of High Energy Physics 2012 (2012), no. 9, 010.
6. Sourav Chatterjee, Rigorous solution of strongly coupled SO(N) lattice gauge theory in the large N limit, Com-
munications in Mathematical Physics 366 (2019), no. 1, 203–268.
7. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
8. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, 2001.
9. Martin Lüscher, Properties and uses of the Wilson ﬂow in lattice QCD, Journal of High Energy Physics 2010
(2010), no. 8, 071.
10.
, Trivializing maps, the Wilson ﬂow and the HMC algorithm, Communications in Mathematical Physics
293 (2010), no. 3, 899–919.
11. Martin Lüscher and Peter Weisz, Perturbative analysis of the gradient ﬂow in non-abelian gauge theories, Journal
of High Energy Physics 2011 (2011), no. 2, 051.
12. Alexander A. Migdal, Recursion equations in gauge ﬁeld theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
13. Konrad Osterwalder and Erhard Seiler, Gauge ﬁeld theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
14. Kenneth G. Wilson, Conﬁnement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-7YZ5JKPDJ895XVC1/
