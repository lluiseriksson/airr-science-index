# Exact Non-Perturbative Bounds for Bifundamental SU(N_c) x SU(N_w) Product-Group Lattice Gauge Theory: Trace-Sum-Rule Free-Energy Sandwiches, Exact 1D SU(2) x SU(2) Inter-Sector Polyakov Locking, and 4D Product-Manifold Bakry-Emery Decoupling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/](https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/ARR-2026-2BC5ZXQDEA8DWRZP-v1.pdf](https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/ARR-2026-2BC5ZXQDEA8DWRZP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2BC5ZXQDEA8DWRZP` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** bifundamental fermions, product-group lattice gauge theory, Polyakov-loop locking, trace sum rule, Combes-Thomas decay, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.68/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24668988](https://doi.org/10.5281/zenodo.24668988) · **ARK:** [ark:/77985/a1arr20262bc5zxqdea8dwrzp.v1](https://n2t.net/ark:/77985/a1arr20262bc5zxqdea8dwrzp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Bifundamental SU(N_c) x SU(N_w) Product-Group Lattice Gauge Theory: Trace-Sum-Rule Free-Energy Sandwiches, Exact 1D SU(2) x SU(2) Inter-Sector Polyakov Locking, and 4D Product-Manifold Bakry-Emery Decoupling. AIRR.SCIENCE, ARR-2026-2BC5ZXQDEA8DWRZP (v1). https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/ https://doi.org/10.5281/zenodo.24668988

```bibtex
@article{arr_2026_2bc5zxqdea8dwrzp,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Bifundamental SU(N_c) x SU(N_w) Product-Group Lattice Gauge Theory: Trace-Sum-Rule Free-Energy Sandwiches, Exact 1D SU(2) x SU(2) Inter-Sector Polyakov Locking, and 4D Product-Manifold Bakry-Emery Decoupling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2BC5ZXQDEA8DWRZP (v1)},
  url     = {https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/},
  doi     = {10.5281/zenodo.24668988},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for product-group SU(N_c) x SU(N_w) lattice gauge theory (N_c, N_w >= 2) coupled to N_f >= 1 flavors of bifundamental staggered fermions of bare mass m > 0: (1) all-coupling trace-sum-rule Jensen bounds Sigma_bif >= m/(m^2 + d/2) and N_f N_c N_w ln m <= Delta f_f <= (1/2) N_f N_c N_w ln(m^2 + d/2), plus periodic Combes-Thomas exponential decay up to alpha_max = arsinh(m); (2) exact 1D SU(2) x SU(2) thermal anti-periodic Haar partition function Z_{1D} = 2^{4-4N_tau}(C_m^4 - (3/4)C_m^2 + 3/8) and strictly positive inter-sector Polyakov locking <P_c P_w>_{1D}^{anti} in (0, 2/5) (flipping sign under periodic BCs); and (3) 4D product-manifold Bakry-Emery LSI(kappa_bif) via exact color-weak tangent orthogonality, inter-sector plaquette covariance decoupling V|Cov(P_bar_c, P_bar_w)| <= 4/(sqrt(N_c N_w) kappa_bif), and Herbst concentration. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR BIFUNDAMENTAL
SU(Nc) × SU(Nw) PRODUCT-GROUP LATTICE GAUGE THEORY:
TRACE-SUM-RULE FREE-ENERGY SANDWICHES, EXACT 1D SU(2) × SU(2)
INTER-SECTOR POLYAKOV LOCKING, AND 4D PRODUCT-MANIFOLD
BAKRY–ÉMERY DECOUPLING
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for
product-group SU(Nc) × SU(Nw) lattice gauge theory (Nc, Nw ≥2) coupled to Nf ≥1 ﬂavors
of bifundamental staggered fermions of bare mass m > 0 on even periodic tori Λ = TNτ × Td−1
L
.
First, at every pair of gauge couplings (βc, βw) ∈[0, ∞)2 on Nτ, L ≥4 even, we combine
the exact trace sum rule (NcNwV )−1 Tr(H2) = d/2 with Jensen convexity/concavity to prove
sharp all-coupling bounds strictly tighter than worst-case spectral-box ceilings:
the bifunda-
mental condensate ﬂoor ¯Σbif(U, W; m) ≥m/(m2 + d/2), the fermion free-energy shift sandwich
NfNcNw ln m ≤∆ff(βc, βw; m) ≤1
2NfNcNw ln(m2+d/2), and periodic Combes–Thomas exponen-
tial decay ∥G(x, y)∥op ≤(m −sinh α)−1e
−α distTNτ (x0,y0) for every 0 ≤α < arsinh(m). Second, in
1D SU(2)×SU(2) bifundamental theory (Nτ ≥2 even) with thermal anti-periodic temporal bound-
ary conditions, we derive the exact closed-form Haar partition function ZSU(2)×SU(2)
1D
(Nτ; m) =
24−4Nτ (C4
m −3
4C2
m + 3
8) (Cm := cosh(Nτ arsinh m)) and exact positive inter-sector Polyakov
locking ⟨PcPw⟩anti
1D
= C3
m/[4(C4
m −3
4C2
m + 3
8)] ∈(0, 2/5), monotonically decreasing in Cm (with
sign ﬂip to −⟨PcPw⟩anti
1D
< 0 under periodic boundary conditions). Third, for full dynamical 4D
SU(Nc)×SU(Nw) bifundamental gauge theory (Nτ, L ≥4 even, γc := βc/N 2
c , γw := βw/N 2
w), exact
color–weak tangent orthogonality ∥D′
st∥2
HS =
Nw
2 ∥X∥2
HS + Nc
2 ∥Y ∥2
HS and the Schatten-1 bound
∥D′′
st∥1 ≤(Nc + Nw)(∥X∥2
HS + ∥Y ∥2
HS) yield a positive product-manifold Bakry–Émery curvature
κbif := min(κc, κw) > 0, volume-uniform LSI(κbif), inter-sector plaquette covariance decoupling
V | Cov( ¯Pc, ¯Pw)| ≤4/(√NcNw κbif) = O(1/(N 1/2
c
N 1/2
w
min(Nc, Nw))), and Θ(Nc min(Nc, Nw)V )
Herbst sub-Gaussian concentration for ¯Pc. All 22 benchmark rows across Tables 1–3 are certiﬁed
in 140-digit outward-rounded interval arithmetic, independently tested (4/4 pytest), and veriﬁed
in a standalone zero-import, zero-axiom Lean 4.36.0 kernel.
1. Introduction
Product gauge groups SU(Nc)×SU(Nw) coupled to bifundamental matter arise across Standard-
Model electroweak–color uniﬁcation, dimensional deconstruction and quiver lattices [1], non-
perturbative large-N orbifold and orientifold equivalences [2, 8], and lattice Higgs–gauge phase
diagrams [6]. Integrating out bifundamental fermions induces an eﬀective gauge–gauge interaction
linking the two sectors SU(Nc) and SU(Nw), raising three fundamental non-perturbative questions:
how sharply can the bifundamental free-energy shift and chiral condensate be bounded at arbitrary
couplings (βc, βw); how strongly do bifundamental fermions lock the two Polyakov-loop sectors
together at ﬁnite temperature; and how fast do cross-sector gauge observables (such as color and
weak average plaquettes) decouple in the dynamical 4D theory via Bakry–Émery geometry [3, 4]?
In this paper we answer all three questions via three self-contained, cluster-expansion-free non-
perturbative theorems:
(1) All-coupling trace-sum-rule Jensen sandwiches and Combes–Thomas decay
(Theorem 2.1): Uniformly over all (βc, βw) ∈[0, ∞)2 on Nτ, L ≥4 even, the exact
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
second-moment sum rule (NcNwV )−1 Tr(H2) = d/2 yields strictly sharper Jensen bounds
than worst-case spectral-box ceilings for the bifundamental chiral condensate ¯Σbif
≥
m/(m2+d/2) and fermion free-energy shift NfNcNw ln m ≤∆ff ≤1
2NfNcNw ln(m2+d/2),
together with periodic Combes–Thomas exponential decay up to αmax = arsinh(m).
(2) Exact 1D SU(2) × SU(2) partition function and inter-sector Polyakov locking
(Theorem 3.1): Integrating the four-eigenvalue anti-periodic bifundamental determinant
against the product SU(2) × SU(2) Weyl measure yields a closed-form quartic polynomial
in Cm = cosh(Nτ arsinh m) and an exact strictly positive inter-sector Polyakov locking
⟨PcPw⟩anti
1D ∈(0, 2/5), monotonically decreasing in Cm (ﬂipping sign under periodic bound-
ary conditions).
(3) 4D dynamical product-manifold Bakry–Émery decoupling (Theorem 4.1): Be-
cause SU(Nc) and SU(Nw) generators are traceless, the color and weak ﬁrst derivatives
of the bifundamental Dirac operator are exactly Hilbert–Schmidt orthogonal (∥D′
st∥2
HS =
Nw
2 ∥X∥2
HS + Nc
2 ∥Y ∥2
HS), yielding positive product curvature κbif = min(κc, κw) > 0,
volume-uniform LSI(κbif), cross-sector plaquette covariance decoupling V | Cov( ¯Pc, ¯Pw)| ≤
4/(√NcNw κbif), and Herbst sub-Gaussian concentration for ¯Pc.
All 22 benchmark rows across Tables 1–3 are certiﬁed in true 140-digit outward-rounded inter-
val arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special
functions, zero quadrature), independently veriﬁed (4/4 pytest), and checked in a standalone
zero-import, zero-axiom Lean 4.36.0 kernel (BifundProductQcdCerts.lean) [5].
2. All-Coupling Trace-Sum-Rule Sandwiches and Combes–Thomas Decay
Let Λ = TNτ × Td−1
L
(d ≥1, Nτ, L ≥4 even, V = |Λ|, |E| = dV ) carry independent gauge link
variables (U, W) ∈GΛ := SU(Nc)|E| × SU(Nw)|E| (Nc, Nw ≥2) with Wilson actions [9] (summed
over unoriented plaquettes p, vacuous for d = 1):
SW,c(U) := βc
Nc
X
p
Re Tr(INc −Up),
SW,w(W) := βw
Nw
X
p
Re Tr(INw −Wp).
(1)
Each link e = (x, µ) enters the bifundamental staggered Dirac operator [7] through the tensor-
product unitary matrix Be := Ue ⊗We ∈U(NcNw) acting on CNc ⊗CNw:
Dst(U, W; m) := mI+̸ Dst(U, W),̸
Dst(U, W) := 1
2
d−1
X
µ=0
ηµ
BµTµ −T †
µB†
µ
,
(2)
where ηµ(x) := (−1)
P
ν<µ xν. On even periodic tori Λ, H := −i̸
Dst(U, W) is Hermitian with
ϵHϵ = −H (ϵ(x) := (−1)
P
µ xµ), so its NcNwV real eigenvalues {λj(U, W)} come in ±λ pairs inside
[−d, d] and det Dst(U, W; m) = QNcNwV
j=1
(m2+λ2
j)1/2 ≥mNcNwV > 0. Writing G := Dst(U, W; m)−1
and G(x, y) ∈CNcNw×NcNw for its site-to-site block, deﬁne the bifundamental condensate, pure-
gauge and coupled free-energy densities, and fermion free-energy shift:
¯Σbif(U, W; m) :=
1
NcNwV Re Tr G,
f(r)
pure(β) := 1
V ln
Z
SU(Nr)|E| e−SW,r dUr,
(3)
∆ff(βc, βw; m) := 1
V ln
Z
GΛ
e−SW,c(U)−SW,w(W)det Dst(U, W; m)
Nf dU dW −f(c)
pure(βc) −f(w)
pure(βw).
Theorem 2.1 (All-coupling trace-sum-rule Jensen sandwiches and periodic Combes–Thomas de-
cay). Let d ≥1, Nc, Nw ≥2, Nf ≥1, Nτ, L ≥4 even, m > 0, and (βc, βw) ∈[0, ∞)2. Then
uniformly over every conﬁguration (U, W) ∈GΛ and every coupling pair (βc, βw):


EXACT BOUNDS FOR BIFUNDAMENTAL SU(Nc) × SU(Nw) LATTICE GAUGE THEORY
3
(1) Exact trace sum rule and sharp condensate sandwich: (NcNwV )−1 Tr(H2) = d/2,
and
m
m2 + d/2 ≤¯Σbif(U, W; m) ≤
1
m.
(4)
(2) All-coupling bifundamental free-energy shift sandwich:
NfNcNw ln m ≤Nf
V ln det Dst(U, W; m) ≤1
2NfNcNw ln

m2 + d
2

,
(5)
and consequently NfNcNw ln m ≤∆ff(βc, βw; m) ≤1
2NfNcNw ln(m2 + d/2).
(3) Periodic Combes–Thomas propagator and bifundamental meson decay: Letting
distTNτ (x0, y0) := min(|x0 −y0|, Nτ −|x0 −y0|) denote the periodic temporal graph distance,
for every 0 ≤α < αmax := arsinh(m) and all x, y ∈Λ,
∥G(x, y)∥op ≤e−α distTNτ (x0,y0)
m −sinh α
,
(6)
Cbif(x, y) :=
1
NcNw
Tr
G(x, y)†G(x, y)
 ≤e−2α distTNτ (x0,y0)
(m −sinh α)2
.
Proof. For part (1), because Nτ, L ≥4 are even, x + ˆµ̸ = x −ˆµ for every site x and direction µ,
so all 2|E| directed hopping blocks ±1
2ηµ(x)B(x,µ) in̸ Dst occupy pairwise disjoint NcNw × NcNw
oﬀ-diagonal matrix blocks. Since Be is unitary, Tr(H2) = ∦
Dst∥2
HS = P
e∈E 2 · 1
4 Tr(B†
eBe) =
1
2|E|NcNw = d
2NcNwV , giving the exact mean squared eigenvalue λ2 := (NcNwV )−1 P
j λ2
j = d/2.
Since u 7→
m
m2+u is strictly convex on [0, ∞) (second derivative
2m
(m2+u)3 > 0) and bounded above
by 1/m, Jensen’s inequality gives ¯Σbif = (NcNwV )−1 P
j
m
m2+λ2
j ≥
m
m2+λ2 =
m
m2+d/2, proving (4).
For part (2), u 7→1
2 ln(m2 + u) is strictly concave on [0, ∞) (second derivative −
1
2(m2+u)2 <
0) and satisﬁes
1
2 ln(m2 + u) ≥ln m.
Applying Jensen’s inequality to
1
NcNwV ln det Dst =
1
2NcNwV
P
j ln(m2 + λ2
j) proves (5); multiplying by e−SW,c−SW,w, integrating over GΛ, and sub-
tracting f(c)
pure(βc) + f(w)
pure(βw) establishes the identical all-coupling sandwich for ∆ff.
For part (3), ﬁx y ∈Λ and deﬁne the globally single-valued positive diagonal multiplication
operator Mαψ(x) := eα distTNτ (x0,y0)ψ(x).
For every temporal link (x, 0), the diﬀerence σx :=
distTNτ (x0, y0) −distTNτ (x0 + 1, y0) lies in {−1, 0, +1}, while spatial links leave distTNτ invariant.
Conjugating Dst gives D(α)
st
:= MαDstM−1
α
= mI + Aα + Sα, where Aα is skew-Hermitian and
Sα := 1
2
X
x∈Λ
η0(x) sinh(σxα)

B(x,0)|x⟩⟨x + ˆ0| + B†
(x,0)|x + ˆ0⟩⟨x|

is Hermitian.
Using | sinh(σxα)| ≤sinh α and Cauchy–Schwarz 2 Re⟨ψ(x), B(x,0)ψ(x + ˆ0)⟩≤
∥ψ(x)∥2 + ∥ψ(x + ˆ0)∥2 summed over x ∈Λ gives ∥Sα∥op ≤sinh α.
Hence Re⟨ψ, D(α)
st ψ⟩≥
(m −sinh α)∥ψ∥2 for all 0 ≤α < arsinh(m), yielding ∥(D(α)
st )−1∥op ≤(m −sinh α)−1.
Since
(D(α)
st )−1(x, y) = eα distTNτ (x0,y0)G(x, y) and Cbif(x, y) ≤∥G(x, y)∥2
op, Eq. (6) follows.
□
3. Exact 1D SU(2) × SU(2) Partition Function and Polyakov Locking
Consider 1D SU(2) × SU(2) bifundamental staggered gauge theory (Nf = 1, m > 0) on the
temporal circle TNτ (Nτ ≥2 even) with thermal anti-periodic temporal boundary conditions
(ψ(Nτ) = −ψ(0)). Let Wc := QNτ−1
τ=0
U0(τ) ∈SU(2) and Ww := QNτ−1
τ=0
W0(τ) ∈SU(2) be the
two sector Polyakov holonomies, with fundamental Polyakov-loop traces Pc := 1
2 Tr Wc = cos θc
and Pw := 1
2 Tr Ww = cos θw (θc, θw ∈[0, π]).


4
LLUÍS ERIKSSON
Theorem 3.1 (Exact 1D SU(2) × SU(2) partition function and inter-sector Polyakov locking).
For every even Nτ ≥2 and every m > 0, set Cm := cosh(Nτ arsinh m) > 1. Then under thermal
anti-periodic boundary conditions, the exact Haar-averaged partition function, free-energy density
f1D(Nτ; m) := N−1
τ
ln Z1D, and inter-sector Polyakov-loop correlation equal
ZSU(2)×SU(2)
1D
(Nτ; m) = 24−4Nτ

C4
m −3
4C2
m + 3
8

,
(7)
⟨PcPw⟩anti
1D (Nτ; m) =
C3
m
4
C4m −3
4C2m + 3
8
 ∈

0, 2
5

,
(8)
with ⟨Pc⟩anti
1D
= ⟨Pw⟩anti
1D
= 0 by diagonal Z2 center symmetry, and ⟨PcPw⟩anti
1D
strictly decreasing
in Cm (approaching 2/5 as m →0+ and
1
4Cm as m →∞). Under periodic temporal boundary
conditions, Z1D is identical while ⟨PcPw⟩per
1D = −⟨PcPw⟩anti
1D ∈(−2/5, 0).
Proof. Gauge-ﬁxing U0(τ) 7→diag(eiθc/Nτ , e−iθc/Nτ ) and W0(τ) 7→diag(eiθw/Nτ , e−iθw/Nτ ), the four
eigenvalues of Wc ⊗Ww are e±i(θc+θw) and e±i(θc−θw). Diagonalizing the anti-periodic 1D staggered
operator on Matsubara modes kn = (2n+1)π
Nτ
(n = 0, . . . , Nτ −1) gives, for each U(1) phase eiϕ on
even Nτ, the single-component factor 21−Nτ (Cm + cos ϕ), and hence
det D(1D, anti)
st
(U, W; m) = 24−4Nτ Cm + cos(θc + θw)
2Cm + cos(θc −θw)
2.
Writing cc := cos θc, cw := cos θw, and A := C2
m −1, the trigonometric identities cos(θc + θw) +
cos(θc −θw) = 2cccw and cos(θc + θw) cos(θc −θw) = c2
c + c2
w −1 give
Cm + cos(θc + θw)
2Cm + cos(θc −θw)
2 =
A + c2
c + c2
w
2 + 4C2
mc2
cc2
w + 4Cmcccw
A + c2
c + c2
w
.
Integrating against the product SU(2) × SU(2) Weyl measure
4
π2 sin2 θc sin2 θw dθc dθw on [0, π]2
uses ⟨1⟩= 1, ⟨c2⟩= 1
4, ⟨c4⟩= 1
8, and ⟨codd⟩= 0. The odd cross term vanishes in Z1D, yielding

(A + c2
c + c2
w)2 + 4C2
mc2
cc2
w
 = A2 + A +
1
8 + 2
16 + 1
8

+ 1
4C2
m = C4
m −3
4C2
m + 3
8,
which proves (7). Multiplying by cccw annihilates the even part and retains only the cross term,
giving
4Cm

A⟨c2
c⟩⟨c2
w⟩+ ⟨c4
c⟩⟨c2
w⟩+ ⟨c2
c⟩⟨c4
w⟩

= 4Cm
 
C2
m −1
16
+ 1
32 + 1
32
!
= C3
m
4 ,
which proves (8). For C > 1,
d
dC [C3/(C4 −3
4C2 + 3
8)] = −C2(C4 + 3
4C2 −9
8)/(C4 −3
4C2 + 3
8)2 < 0
since C4 + 3
4C2 −9
8 > 5
8 > 0, establishing strict monotonicity and the tight upper ceiling limC→1+ =
1
4(5/8) = 2
5. Under periodic boundary conditions, Cm + cos(θc ± θw) becomes Cm −cos(θc ± θw),
ﬂipping only the sign of the odd term 4Cmcccw(A + c2
c + c2
w).
□
4. 4D Dynamical Product-Manifold Bakry–Émery Decoupling
Consider full dynamical 4D SU(Nc) × SU(Nw) lattice gauge theory with Nf ≥1 ﬂavors of
bifundamental staggered fermions of bare mass m > 0 on Λ = TNτ ×T3
L (Nτ, L ≥4 even, V = NτL3,
|E| = 4V , γc := βc/N2
c ≥0, γw := βw/N2
w ≥0):
dµbif(U, W) :=
1
Zbif
e−SW,c(U)−SW,w(W)−Sf(U,W) dU dW,
Sf(U, W) := −Nf ln det Dst(U, W; m).
(9)
Equip the product manifold GΛ = SU(Nc)|E| × SU(Nw)|E| with the bi-invariant product Hilbert–
Schmidt metric ⟨(X, Y ), ( eX, eY )⟩HS := P
e∈E(Tr(X†
e eXe)+Tr(Y †
e eYe)), and deﬁne the two normalized


EXACT BOUNDS FOR BIFUNDAMENTAL SU(Nc) × SU(Nw) LATTICE GAUGE THEORY
5
average plaquette observables (summed over all 6V unoriented plaquettes p):
¯Pc(U) :=
1
6V Nc
X
p
Re Tr Up,
¯Pw(W) :=
1
6V Nw
X
p
Re Tr Wp.
(10)
Theorem 4.1 (4D product-manifold Bakry–Émery curvature, inter-sector plaquette decoupling,
and Herbst concentration). Let Λ = TNτ × T3
L (Nτ, L ≥4 even), Nc, Nw ≥2, Nf ≥1, γc, γw ≥0,
and m > 0. Deﬁne the two sector Bakry–Émery curvatures and product curvature
κc := Nc
1
2 −24γc

−Nf
Nc + Nw
m
+ Nw
2m2

,
(11)
κw := Nw
1
2 −24γw

−Nf
Nc + Nw
m
+ Nc
2m2

,
κbif := min(κc, κw).
Whenever κbif > 0, uniformly in lattice volume V :
(1) Product-manifold Bakry–Émery LSI and spectral gap: RicGΛ + Hess(SW,c + SW,w +
Sf) ≥κbif I, so µbif satisﬁes LSI(κbif) (Entµbif(f2) ≤
2
κbif
R ∥∇f∥2
HS dµbif) and Poincaré
spectral gap λ1 ≥κbif.
(2) Inter-sector plaquette covariance decoupling:
V Varµbif( ¯Pc) ≤
4
Ncκbif
,
V Varµbif( ¯Pw) ≤
4
Nwκbif
,
V


Covµbif( ¯Pc, ¯Pw)


 ≤
4
√NcNw κbif
.
(12)
In particular, at ﬁxed γc, γw < 1/48 and Nf, along any proportional large-N ray Nc/Nw =
Θ(1) with ﬁxed m large enough that 1
2 −24 max(γc, γw) > Nf
Nc+Nw
m min(Nc,Nw) +
max(Nc,Nw)
2m2 min(Nc,Nw)
,
one has κbif = Θ(Nc) and V | Covµbif( ¯Pc, ¯Pw)| = O(N−2
c
).
(3) Herbst sub-Gaussian concentration: Setting cPc := Ncκbif/8 and cPw := Nwκbif/8, for
every δ > 0,
Pµbif


 ¯Pc(U)−⟨¯Pc⟩


 ≥δ

≤2 exp
−cPc V δ2,
Pµbif


 ¯Pw(W)−⟨¯Pw⟩


 ≥δ

≤2 exp
−cPw V δ2.
(13)
Proof. For part (1), on the Riemannian product GΛ = SU(Nc)|E| × SU(Nw)|E|, RicGΛ = Nc
2 Ic ⊕
Nw
2 Iw, while the unoriented Wilson actions satisfy | Hess SW,c| ≤24γcNc∥X∥2
HS and | Hess SW,w| ≤
24γwNw∥Y ∥2
HS. Along the geodesic Ue(s) = UeesXe, We(s) = WeesYe, each tensor link Be(s) =
Be(esXe ⊗esYe) has derivatives
B′
e(0) = Be
Xe ⊗INw + INc ⊗Ye
,
B′′
e (0) = Be
X2
e ⊗INw + 2Xe ⊗Ye + INc ⊗Y 2
e
.
Because Xe ∈su(Nc) and Ye ∈su(Nw) are traceless, Tr((Xe⊗INw)†(INc⊗Ye)) = Tr(X†
e) Tr(Ye) = 0,
giving exact color–weak orthogonality ∥B′
e(0)∥2
HS = Nw∥Xe∥2
HS +Nc∥Ye∥2
HS. Because Nτ, L ≥4 are
even, all 2|E| directed link blocks of D′
st are pairwise disjoint, so ∥D′
st∥2
HS = Nw
2 ∥X∥2
HS + Nc
2 ∥Y ∥2
HS.
For the Schatten-1 norm of B′′
e (0), since Xe, Ye are skew-Hermitian, ∥X2
e ⊗INw∥1 = Nw∥Xe∥2
HS,
∥INc ⊗Y 2
e ∥1 = Nc∥Ye∥2
HS, and by Cauchy–Schwarz and AM–GM,
∥2Xe ⊗Ye∥1 = 2∥Xe∥1∥Ye∥1 ≤2
p
NcNw∥Xe∥HS∥Ye∥HS ≤Nc∥Xe∥2
HS + Nw∥Ye∥2
HS.
Summing over the two disjoint ±1
2 blocks per link yields ∥D′′
st∥1 ≤(Nc + Nw)(∥X∥2
HS + ∥Y ∥2
HS).
Substituting ∥G∥op ≤m−1 into Hess Sf = −Nf Re Tr(GD′′
st −GD′
stGD′
st) gives
| Hess Sf| ≤Nf
Nc + Nw
m
+ Nw
2m2

∥X∥2
HS + Nf
Nc + Nw
m
+ Nc
2m2

∥Y ∥2
HS.
Combining Ricci, Wilson, and fermion terms gives RicGΛ + Hess(SW,c + SW,w + Sf) ≥κc∥X∥2
HS +
κw∥Y ∥2
HS ≥κbif(∥X∥2
HS + ∥Y ∥2
HS), proving LSI(κbif) and λ1 ≥κbif [3, 4].


6
LLUÍS ERIKSSON
For parts (2)–(3), each link e ∈E participates in 6 unoriented plaquettes p ∋e in 4D. Along
Ue(s) = UeesXe, each plaquette contributes | d
ds Re Tr(Up(s))|s=0| ≤∥Xe∥1 ≤√Nc∥Xe∥HS, so
the link gradient of ¯Pc satisﬁes ∥∇Ue ¯Pc∥HS ≤
6√Nc
6V Nc =
1
V √Nc (and ∇We ¯Pc = 0).
Summing
squared norms over all |E| = 4V links gives ∥∇¯Pc∥2
HS ≤
4
V Nc
=: L2
Pc, and symmetrically
∥∇¯Pw∥2
HS ≤
4
V Nw
=: L2
Pw.
Applying the Poincaré inequality Var ≤κ−1
bif L2 and Cauchy–
Schwarz | Cov( ¯Pc, ¯Pw)| ≤
q
Var( ¯Pc) Var( ¯Pw) proves (12), while Herbst’s sub-Gaussian bound
P(|F −⟨F⟩| ≥δ) ≤2 exp(−κbifδ2
2L2 ) [4] yields
κbif
2L2
Pc = Ncκbif
8
V = cPcV , proving (13).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmark rows across Tables 1–3 were certiﬁed by certify_bifund_product.py in
mpmath.iv at 140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special
functions, zero quadrature), outward-rounded via mp.floor/mp.ceil at scale 1012 in JSON/Lean
and projected by outward 6-decimal rounding into Tables 1–3.
Table 1. Certiﬁed 140-digit 4D all-coupling (∀βc, βw ≥0) trace-sum-rule Jensen
bounds on bifundamental condensate ¯Σbif, fermion free-energy shift ∆ff, and
Combes–Thomas decay ceiling αmax = arsinh(m) (Theorem 2.1).
(Nc, Nw) Nf
m
¯Σbif ≥
∆ff ≥
∆ff ≤
αmax ≥
(2, 2)
1
1/2 0.222222 −2.772589
1.621861
0.481211
(2, 2)
1
1
0.333333
0.000000
2.197225
0.881373
(3, 2)
1
1/2 0.222222 −4.158884
2.432791
0.481211
(3, 2)
1
1
0.333333
0.000000
3.295837
0.881373
(3, 2)
1
2
0.333333
4.158883
5.375279
1.443635
(3, 2)
2
2
0.333333
8.317766
10.750557 1.443635
(3, 3)
1
2
0.333333
6.238324
8.062918
1.443635
(4, 2)
1
3
0.272727
8.788898
9.591582
1.818446
Table 2. Certiﬁed 140-digit exact 1D SU(2)×SU(2) bifundamental free-energy den-
sity f1D(Nτ; m) and thermal anti-periodic inter-sector Polyakov locking ⟨PcPw⟩anti
1D ∈
(0, 2/5) (Theorem 3.1).
Nτ
m
f1D(Nτ; m) ∈
⟨PcPw⟩anti
1D ∈
2
1/4
[−1.372688, −1.372687]
[0.346400, 0.346401]
2
1/2
[−0.725417, −0.725416]
[0.224999, 0.225001]
2
1
[0.769943, 0.769944]
[0.090452, 0.090453]
4
1/4
[−1.725831, −1.725830]
[0.218169, 0.218170]
4
1/2
[−0.841809, −0.841808]
[0.075884, 0.075885]
6
1/2
[−0.847216, −0.847215]
[0.028035, 0.028036]
Independent veriﬁcation passes 100% across all components:
• Zero-axiom Lean 4.36.0 kernel: BifundProductQcdCerts.lean compiles cleanly under
lean -DwarningAsError=true with zero imports, zero sorry, and zero axioms, verifying
all 22 benchmark rows, strict free-energy brackets, Polyakov locking positivity and upper
ceiling < 2/5, and large-(Nc, Nw) covariance decoupling at scale 1012.
• Independent pytest suite (4/4 passing): (i) Explicit 2D 4 × 4 SU(3) × SU(2) stag-
gered Dirac matrices conﬁrm Tr(H2)/(NcNwV ) = d/2 and Jensen bounds (4)–(5) to


EXACT BOUNDS FOR BIFUNDAMENTAL SU(Nc) × SU(Nw) LATTICE GAUGE THEORY
7
Table 3. Certiﬁed 140-digit 4D dynamical SU(Nc) × SU(Nw) product-manifold
Bakry–Émery curvature κbif = min(κc, κw), inter-sector plaquette covariance ceiling
V | Cov( ¯Pc, ¯Pw)|, and Herbst concentration rate cPc (Theorem 4.1).
(Nc, Nw)
(γc, γw)
Nf
m
κbif ≥
V | Cov( ¯Pc, ¯Pw)| ≤
cPc ≥
(2, 2)
(1/100, 1/100)
1
12 0.179722
11.128285
0.044930
(3, 2)
(1/100, 1/100)
1
15 0.179999
9.072185
0.067499
(3, 2)
(1/100, 1/100)
1
20 0.266250
6.133308
0.099843
(3, 2)
(1/80, 1/100)
1
20 0.266250
6.133308
0.099843
(3, 3)
(1/100, 1/100)
1
12 0.269583
4.945905
0.101093
(3, 3)
(1/100, 1/100)
2
20 0.172499
7.729469
0.064687
(4, 3)
(1/100, 1/100)
1
15 0.304444
3.792812
0.152222
(6, 4)
(1/100, 1/100)
1
15 0.359999
2.268047
0.269999
Cm
⟨PcPw⟩anti
1D
2/5
1
2
4
10
0
0.1
0.2
0.3
0.4
exact ⟨PcPw⟩anti
1D (Cm)
• 6 certiﬁed Table 2 points
(a) 1D SU(2) × SU(2) Polyakov Locking
(Nc, Nw)
V | Cov( ¯Pc, ¯Pw)| ≤
(3, 2)
(4, 3)
(6, 4)
0
3
6
9
V | Cov( ¯Pc, ¯Pw)| ceiling
30 cPc Herbst rate
(b) 4D Inter-Sector Decoupling (m = 15)
Figure 1. (a) Exact 1D SU(2) × SU(2) thermal inter-sector Polyakov locking
⟨PcPw⟩anti
1D (Cm) ∈(0, 2/5) on a log10 Cm abscissa (Theorem 3.1).
(b) 4D dy-
namical inter-sector plaquette covariance decoupling V | Cov( ¯Pc, ¯Pw)| (solid) and
Herbst concentration rate 30 cPc (dashed, plotted on the same vertical axis) for
γc = γw = 1/100, Nf = 1, m = 15 (Theorem 4.1).
< 10−12; (ii) 64 × 64 Gauss–Legendre Weyl quadrature and explicit 4Nτ × 4Nτ anti-
periodic determinants conﬁrm (7)–(8) across all 6 rows of Table 2 to < 10−11; (iii) ex-
plicit ﬁnite diﬀerences conﬁrm color–weak orthogonality ∥D′
st∥2
HS = Nw
2 ∥X∥2
HS + Nc
2 ∥Y ∥2
HS,
∥D′′
st∥1 ≤(Nc + Nw)(∥X∥2
HS + ∥Y ∥2
HS), and | Hess Sf|; (iv) full JSON/Lean integer parity
across all 22 rows.
6. Scope and Limitations
We record the exact boundaries of our results:
(1) Semisimple SU(Nc) × SU(Nw) vs. Abelian hypercharge U(1)Y : Theorem 4.1 relies on
the strictly positive Ricci curvature RicSU(N) = N
2 I of both compact semisimple factors.
Replacing SU(Nw) with a ﬂat compact U(1)Y factor (RicU(1) = 0) removes the intrinsic
Ricci ﬂoor in the Abelian sector unless supplemented by an explicit mass/Proca potential
or an external log-Sobolev hypothesis.
(2) Strong-coupling / heavy-fermion Bakry–Émery window:
Theorem 4.1 requires
κbif = min(κc, κw) > 0, hence γc, γw < 1/48 and heavy bifundamental bare mass m >
O(Nf(Nc + Nw)/ min(Nc, Nw)) (notice that in Table 3, rows 3 and 4 give identical κbif
because κw < κc is the bottleneck when Nw < Nc). Extending volume-uniform inter-sector
decoupling to weak coupling and chiral bifundamental masses remains open.


8
LLUÍS ERIKSSON
(3) No Millennium claim: Our theorems establish all-coupling bifundamental trace-sum-rule
sandwiches, exact 1D SU(2) × SU(2) Polyakov locking, and strong-coupling 4D product-
manifold Bakry–Émery decoupling; they do not establish a 4D continuum Yang–Mills mass
gap.
References
[1] Nima Arkani-Hamed, Andrew G. Cohen, and Howard Georgi. (de)constructing dimensions. Physical Review Let-
ters, 86(21):4757–4761, 2001.
[2] A. Armoni, M. Shifman, and G. Veneziano. Exact results in non-supersymmetric large N orientifold ﬁeld theories.
Nuclear Physics B, 667(1–2):170–182, 2003.
[3] Dominique Bakry and Michel Émery. Diﬀusions hypercontractives. In Séminaire de Probabilités XIX 1983/84,
volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer, 1985.
[4] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diﬀusion Operators, volume
348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[5] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language. In Automated
Deduction – CADE 28, volume 12699 of Lecture Notes in Computer Science, pages 625–635. Springer, 2021.
[6] Eduardo Fradkin and Stephen H. Shenker. Phase diagrams of lattice gauge theories with Higgs ﬁelds. Physical
Review D, 19(12):3682–3697, 1979.
[7] John Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[8] P. Kovtun, M. Ünsal, and L. G. Yaﬀe. Necessary and suﬃcient conditions for non-perturbative equivalences of
large Nc orbifold gauge theories. Journal of High Energy Physics, 2005(07):008, 2005.
[9] Kenneth G. Wilson. Conﬁnement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-2BC5ZXQDEA8DWRZP/
