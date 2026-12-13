# Background-Transporter Karcher-Mean Blocking Tangent-Frame Positivity, Volume-Uniform su(N) One-Loop Determinant Hessian Bounds, and Quantum-Corrected Two-Step (b=2 -> b=4) Curved Positivity at m^2=0 on 4D Z^4 and tilde-D4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/](https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/ARR-2026-2GRZJ9NWT191SSP5-v1.pdf](https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/ARR-2026-2GRZJ9NWT191SSP5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2GRZJ9NWT191SSP5` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** constructive Yang-Mills theory, Balaban renormalization group, Karcher-mean blocking, Maurer-Cartan differential, Schatten trace-class bounds, one-loop determinant Hessian, Schur complement, two-step RG positivity, D4 lattice
- **AIRR-RATING-1.4 Screening:** 6.53/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262grzj9nwt191ssp5.v1](https://n2t.net/ark:/77985/a1arr20262grzj9nwt191ssp5.v1)

## How to Cite

> Lluis Eriksson (2026). Background-Transporter Karcher-Mean Blocking Tangent-Frame Positivity, Volume-Uniform su(N) One-Loop Determinant Hessian Bounds, and Quantum-Corrected Two-Step (b=2 -> b=4) Curved Positivity at m^2=0 on 4D Z^4 and tilde-D4. AIRR.SCIENCE, ARR-2026-2GRZJ9NWT191SSP5 (v1). https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/

```bibtex
@article{arr_2026_2grzj9nwt191ssp5,
  author  = {Lluis Eriksson},
  title   = {{Background-Transporter Karcher-Mean Blocking Tangent-Frame Positivity, Volume-Uniform su(N) One-Loop Determinant Hessian Bounds, and Quantum-Corrected Two-Step (b=2 -> b=4) Curved Positivity at m^2=0 on 4D Z^4 and tilde-D4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2GRZJ9NWT191SSP5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2GRZJ9NWT191SSP5/},
}
```

## Abstract

We resolve three quantitative bridges in the constructive 4D SU(N) Balaban renormalization group at zero bare mass (m^2=0) on both the hypercubic lattice Z^4 and the isotropic D4 root lattice tilde-D4 (for finite periodic simple-graph tori with at least two b=2 blocks per axis). First, we lift curved-background Hessian positivity from the linearized blocking subspace ker Q_L^{lin}(U) to the exact tangent space ker D_U F_Lambda^{blk}(U; U) of the globally well-defined background-transporter-fixed b=2 Karcher-mean blocking equation via exact integral representations of D exp and D ln (zero BCH series, zero sqrt(N) loss), proving a uniform-in-N operator-norm Banach contraction for the exact Karcher mean V_{X,r}^* in SU(N), a self-consistent holonomy bound 2 sin(h/2) - (1/2) h^2 <= 2(m_max + m_bar) sin(theta_max/2), a block-local linear bijection T_grp(U), and strictly positive PSD-shift reverse-triangle floors (reaching 1.732028 on Z^4 and 0.683841 on tilde-D4). Second, via the su(N) Killing-form identity ||ad_{iA}||_{HS}^2 = ||ad_{iA}^2||_1 = -Tr_{su(N)}(ad_{iA}^2) = 2N ||A||_F^2 and exact elementary plaquette and vertex-star Schatten/trace-class bounds, we prove volume-uniform one-loop determinant Hessian bounds for the reference-background frozen-subspace functional Gamma_{1-loop}(U; U_0) = -ln det_{ker Q_{sc}^{lin}(U_0)} M_FP(U,0) + (1/2) ln det_{ker Q_1^{lin}(U_0)} H_U^{Lambda_0}, exhibiting exact 't Hooft g_0^2 N scaling. Third, combining these bounds with the exact Schur harmonic-lift estimate ||L_U||_{op}^2 <= Lambda_{ub,II}/lambda_{inf,II}^{(2)}, we prove that the one-loop quantum-corrected two-step (b=2 -> b=4) curved non-Abelian Hessian retains a strict spectral floor (1/2) lambda_{inf,II}^{(2)} > 0 for all g_0 <= g_{1-loop}^{Lambda,(2)}(theta_max, N) and admits a norm-convergent coarse-lattice PSD Neumann multi-shell decomposition. All 24 certified rows across Tables 1-3 are verified via strict zero-float 35-digit outward-rounded interval arithmetic with exact dyadic rational back-verification, 7/7 independent pytest checks, and 5/5 zero-axiom Lean 4.36.0 combinatorial theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-2GRZJ9NWT191SSP5 v1 [Mathematical Physics] 7 Dec 2026

Background-Transporter Karcher-Mean Blocking
Tangent-Frame Positivity, Volume-Uniform su(N )
One-Loop Determinant Hessian Bounds, and
Quantum-Corrected Two-Step (b = 2 → b = 4) Curved
Positivity at m2 = 0 on 4D Z4 and D̃4
Lluı́s Eriksson
Independent Researcher, Östersund, Sweden

December 7, 2026

Abstract
We resolve three quantitative bridges in the constructive 4D SU(N ) Balaban renormalization group at zero bare mass (m2 = 0) on both the hypercubic lattice Z4 and the isotropic
D4 root lattice D̃4 (for finite periodic simple-graph tori with at least two b = 2 blocks per
axis). First, we lift curved-background Hessian positivity from the linearized blocking subblk
space ker Qlin
L (U ) to the exact tangent space ker DU FΛ (U ; U ) of the globally well-defined
blk
background-transporter-fixed b = 2 Karcher-mean blocking equation FX,r
(U, VX,r ; U (0) ) =
P
8
−1
1
1
(0)
)VX,r
) = 0. Using exact integral representations of D exp and D ln (zero
p=1 i ln(Wp (U ; U
4
√
Baker–Campbell–Hausdorff series and zero N loss), we prove a uniform-in-N operator-norm
∗
Banach contraction giving existence and uniqueness of the exact Karcher mean VX,r
∈ SU(N ),
1 2
a self-consistent holonomy bound 2 sin(h/2) − 2 h ≤ 2(mmax + m̄) sin(θmax /2) from the exact
4
4
loop-fill areas mZp ∈ {0, 2, 2, 2, 4, 4, 4, 6} and mD̃
∈ {0, 4, 4, 8, 4, 8, 8, 4}, a block-local linear
p
∼
blk
lin
blk
→ ker DU FΛ (U ; U ) with ∥DU FX,r
bijection Tgrp (U ) : ker QL (U ) −
(U ; U ) − Qlin
X,r (U )∥op ≤
Λ
Λ
ψ(βmax ) < 1, and strictly positive PSD-shift reverse-triangle floors λ∞,grp (θmax ) > 0 directly on ker DU FΛblk (U ; U ) (reaching 1.732028 on Z4 at θmax ≤ 0.002 and 0.683841 on D̃4
at θmax ≤ 0.0005). Second, via the su(N ) Killing-form identity ∥ adiA ∥2HS = ∥ ad2iA ∥1 =
− Trsu(N ) (ad2iA ) = 2N ∥A∥2F (for adiA (B) = i[A, B] on traceless Hermitian su(N )) and exact
elementary plaquette and vertex-star Schatten/trace-class bounds, we prove volume-uniform
one-loop determinant Hessian bounds for the reference-background frozen-subspace functional
Λ0
Γ1-loop (U ; U0 ) = − ln detker Qlin
MFP (U, 0) + 12 ln detker Qlin
HU
, exhibiting exact ’t Hooft
sc (U0 )
1 (U0 )
2
Λ
g0 N scaling with explicit constants C1-loop (θmax ) strictly independent of N and volume. Third,
Λ,(2)

0
combining these bounds with the exact Schur harmonic-lift estimate ∥LU ∥2op ≤ ΛΛ
ub,II /λ∞,II ,
we prove that the one-loop quantum-corrected two-step (b = 2 → b = 4) curved non-Abelian
(1)
(1)
Hessian Heff,1-loop (U ) := Heff,II (U ) + ∇2a(1) Γ̃1-loop (0; U ) on ker Qlin
2 retains a strict spectral floor

1 Λ,(2)
2 λ∞,II

Λ,(2)

> 0 for all g0 ≤ g1-loop (θmax , N ) and admits a norm-convergent coarse-lattice PSD
Neumann multi-shell decomposition. All 24 certified rows across Tables 1–3 are verified via
strict zero-float 35-digit outward-rounded interval arithmetic with exact dyadic rational backverification, 7/7 independent pytest checks (including live SU(3) Karcher-mean, PSD-shift, and
log-determinant Hessian tests), and 5/5 zero-axiom Lean 4.36.0 combinatorial theorems.

Keywords: Constructive Yang–Mills theory; Balaban renormalization group; Karcher-mean blocking;
Maurer–Cartan differential; Schatten trace-class bounds; one-loop determinant Hessian; Schur
complement; two-step RG positivity; D4 lattice.

1


1

Introduction

In Balaban’s constructive renormalization group (RG) program for four-dimensional SU(N ) lattice
Yang–Mills theory [1, 2, 3, 4, 6], each block-spin step from a fine lattice Λ0 to a coarse lattice
Λ1 = bΛ0 (b = 2) splits the gauge field into a constrained background minimizer U ∗ (V ) and a
small-field fluctuation orthogonal to the coarse-link blocking constraint, followed by integration over
the fluctuation and Faddeev–Popov ghost fields. In our preceding constructive series at zero bare
mass (m2 = 0) on both Z4 and the isotropic D4 root lattice D̃4 [9, 8, 7, 10, 11], we established:
(i) gauge-invariant curved-background Bochner–Weitzenböck dominance and explicit PSD whitenoise finite-range decompositions (FRDs; cf. [5]) of the hard-blocking covariance [9]; (ii) exact
all-SU(N ) Haar exponential-coordinate Jacobian bounds and Gribov-free Faddeev–Popov ghost
positivity [8]; (iii) all-order off-block ghost-loop resummation and nonlinear hard-blocking constraint
Jacobians [7]; (iv) quantitative nonlinear slice reparameterization and J → ∞ Radon–Nikodym
free-energy control [10]; and (v) exact second-fundamental-form Hessian absorption for constrained
minimizers (µLag > 0), uniform-in-volume coarse effective-action control, and tree-level iterated
two-step (b = 2 → b = 4) curved non-Abelian Schur-complement positivity [11].
As explicitly identified in Section 5.2 of [11], two quantitative bridges remained open before a
genuinely quantum-corrected second RG step on global group-level blocking manifolds can be closed:
1. Background-transporter group-level blocking tangent frame. In [10, 11], curved positivity was
−1 2
proved on the linearized blocking subspace ker Qlin
L (U ), leaving an O(g0 θmax ) mismatch
blk
relative to the tangent space ker DU FΛ (U ; U )P
of the background-transporter-fixed group-level
8
1
blk (U, V
(0) ) = 1
(0) )V −1 ) = 0.
Karcher blocking map FX,r
;
U
X,r
p=1 i ln(Wp (U ; U
X,r
4
2. Volume-uniform one-loop determinant Hessian and quantum two-step stability. In [11], twostep (b = 2 → b = 4) curved positivity on ker Qlin
2 was proved for the classical (tree-level)
(1)
Schur complement Heff,II (U ). Showing that the one-loop fluctuation and ghost determinants
Λ0
− ln detker Qlin
MFP (U, 0) + 12 ln detker Qlin (U0 ) HU
do not destabilize this two-step spectral
sc (U0 )
1
floor requires an explicit volume-independent bound on the second derivative of the logdeterminants along curved backgrounds.

The present paper resolves both bridges quantitatively at m2 = 0 across Z4 and D̃4 , in three
self-contained theorems:
 Theorem 2.3 (Section 2): Proves existence and uniqueness of the exact group-level Karcher
∗ ∈ SU(N ) solving F blk (U, V ∗ ; U ) = 0 via an elementary uniform-in-N operatormean VX,r
X,r
X,r
norm Banach contraction (zero BCH series), derives an exact self-consistent holonomy bound
∼
Λ (θ
lin
βmax
→ ker DU FΛblk (U ; U )
max ), constructs a block-local linear bijection Tgrp (U ) : ker QL (U ) −
annihilating the background-transporter blocking differential identically, and proves strictly
blk
positive curved floors λΛ
∞,grp (θmax ) > 0 directly on ker DU FΛ (U ; U ) via a PSD-shift reversetriangle inequality (Table 1).
 Theorem 3.2 (Section 3): Proves volume-uniform Schatten/Casimir bounds on the second
derivative of both the Faddeev–Popov ghost and reference-subspace Wilson–Landau gauge
(0)
one-loop determinants along U (t) = eig0 ta U0 on simple-graph periodic tori, yielding exact
Λ
’t Hooft g02 N scaling |∇2a(0) Γ1-loop (U0 ; U0 )| ≤ g02 N C1-loop
(θmax ) ∥a(0) ∥2coord (Table 2).
 Theorem 4.2 (Section 4): Combines the exact Schur harmonic-lift bound ∥LU ∥2op ≤
Λ,(2)

(1)

Λ,(2)

1
lin
0
ΛΛ
ub,II /λ∞,II with Theorem 3.2 to prove strict positivity Heff,1-loop (U ) ⪰ 2 λ∞,II I on ker Q2
Λ,(2)

for all g0 ≤ g1-loop (θmax , N ), together with a norm-convergent coarse-lattice PSD Neumann
multi-shell decomposition (Table 3).

1.1

Lattice Geometry, Lie-Algebra Conventions, and Small-Field Domain

Let Λ0 denote a finite periodic 4D lattice of Nblk fine b = 2 blocks with at least two fine b = 2
blocks (≥ 4 fine sites) along every lattice basis axis (standard coordinate axes on Z4 ; standard D4
2


simple-root basis on D̃4 ), so that Λ0 is a simple graph (free of parallel opposite wraparound edges
(x, x + r) and (x + r, x)), either:
 Λ = Z4 : 16-vertex hypercube cells Q2 = {0, 1}4 , coordination zZ4 = 8, plaquette length m = 4,
4
4
nZpl = 6 plaquettes per link, Wilson action prefactor cZW = 2, and scalar gauge-fixing prefactor
4

cZsc = 1.
√
 Λ = D̃4 : the D4 root lattice scaled by 1/ 2 with 24 nearest neighbors ±r (r ∈ Φ+ , |Φ+ | = 12),
16-vertex Voronoi blocks Vor16 and 12 W (D4 )-isometric 59-edge directional cells Sr = gr (S0 )
4
[10], coordination zD̃4 = 24, equilateral triangle length m = 3, nD̃
pl = 8 triangles per link,
√
√
D̃4
4
Wilson prefactor cD̃
W = 3 2, and scalar prefactor csc = 1/(3 2).
G
For N ≥ 2, fix an orthonormal basis {T a }da=1
(dG = N 2 − 1) of traceless Hermitian N × N
matrices satisfying Tr(T a T b ) = 12 δab , and identify su(N ) with traceless Hermitian matrices via the
left-multiplication
chart Ue (t) = eitθe Ue for each directed link e ∈ E(Λ0 ). Writing θe = g0 ae =
PdG a a
g0 a=1 ae T , the Frobenius and coordinate norms are related by

1
∥θe ∥2F = Tr(θe2 ) = g02 ∥ae ∥2coord ,
2

∥a∥2coord :=

dG
X X
(aae )2 .

(1)

e∈E(Λ0 ) a=1

The Wilson action [16] and background-Landau gauge-fixing operator are
Λ
SW
(U ) =

cΛ
W
g02

X

Λ0
Λ
HU
:= HW
(U ) + cΛ
sc

Re Tr(I − Up ),

X

Gx (U )∗ Gx (U ),

(2)

x∈Λ0

p∈P(Λ0 )

Λ (U ) = g 2 ∇2
Λ
where HW
0 θ,coord SW (U ) is the dimensionless Wilson Hessian in coordinate normalization
2
Λ
′
(1),
) is the unscaled Lie-algebra gradient, and Gx (U )a := (d∗U a)x =
P S̃W (U ) :=Pg0 ∇θ,coord SW (U
∗
e=(x,y) ae −
e=(z,x) Ad(Ue ) ae is the gauge-covariant divergence at vertex x ∈ Λ0 (the adjoint
cΛ
W ∗
2 d d (i.e.
3 2 ∗
∗
4
∗
d d on Z and 2 d d on D̃4 ), while theFaddeev–Popov ghost
operator MFP (U, 0) := cΛ
sc dU dU

P
I
− Ad(Ue )
equals cΛ
. For each b = 2 vertex block BX
sc
e=(x,y) Le (U ) with Le (U ) =
− Ad(Ue )∗
I

of (dU ϕ)(x,y) = ϕx − Ad(Ue )ϕy ). Notice that the free (U ≡ I) Wilson Hessian equals
√

F
(BX = X + Q2 on Z4 or BX = X + Vor16 on D̃4 , partitioning Λ0 = X BX ) with local spanning
tree TX rooted at X and background parallel transporters γX→x (U
) ∈ SU(N ), define the block-local
1P
lin
gauge-covariant scalar averaging co-projection (Qsc (U )ϕ)X := 4 x∈BX Ad(γX→x (U ))ϕx (satisfying
lin
∗
lin
Qlin
sc (U )Qsc (U ) = I); its kernel ker Qsc (U ) is the U -covariant zero-block-mean ghost subspace
(equivalently the
Fplain zero-block-mean subspace after placing U in b = 2 block-spanning-tree axial
gauge on Λ0 = X BX ).
Definition 1.1 (Small-field background domain UΛ (θmax )). A link configuration U = {Ue }e∈E(Λ0 ) ∈
SU(N )E(Λ0 ) lies in UΛ (θmax ) (θmax ∈ (0, π/16)) if every elementary plaquette (on Z4 ) or equilateral
triangle (on D̃4 ) holonomy Up satisfies ∥Up − I∥op ≤ 2 sin(θmax /2) (equivalently every eigenangle
of Up lies in [−θmax , θmax ]) and Tr( 1i ln Up ) = 0 (so 1i ln Up ∈ su(N ); this trace-zero condition is
automatic for N < 2π/θmax and is imposed explicitly for N ≥ 2π/θmax ).
For every U ∈ UΛ (θmax ), [9, 10, 11] establish the m2 = 0 curved spectral inequalities
λΛ
sc,0 (θmax )I ⪯ MFP (U, 0) ker Qlin (U ) ,

(3)

sc

Λ0
λΛ
∞ (θmax )I ⪯ HU ker Qlin (U ) ,

Λ0
HU
⪯ ΛΛ
ub (θmax )I

1

Λ0
Λ
HU
+ σcurv
(θmax )I ⪰ 0

on all of R|E(Λ0 )|dG ,

on all of R|E(Λ0 )|dG ,

(4)
(5)

Λ (θ
where σcurv
max ) > 0 collects all negative curvature and non-Abelian commutator lower bounds from
lin
the Bochner–Weitzenböck decomposition [9, 10], and Qlin
1 = QL is the block-local partial-isometric

3


lin ∗
co-projection (Qlin
1 (Q1 ) = I) onto the b = 2 linearized coarse-link constraints (16 matching links
per coarse link (X, r), weight 1/4 per link). Specifically, on Z4 :
4

4

λZsc,0 = 2 − 2 PF(Q2 ) sin θmax ,
4

4

Z
σcurv
= 6c cos θmax sin θmax + 12λZ4 (θmax , c),
√
Z4
Λub = 16 + (12 + 6 2) sin θmax ,

4

Z
λZ∞ = c cos θmax λZsc,0 − σcurv
,
9c cos θmax
and on D̃4 (with α0 := (1+ε)(9+3
sin θmax ) ≤ 1):

2 PF(S ′ )

2 PF(Vor16 )
4
√
sin θmax ,
λD̃
sc,0 = λ0 (Vor16 ) −
3 2

4
√ 0 sin θmax ,
λD̃
sc,S0 = λ0 (S0 ) −
3 2
√
√
4
ΛD̃
ub = 44 2 + 12 6 sin θmax ,

D̃4
D̃4
4
λD̃
∞ = α0 λsc,S0 − σcurv ,

where
D̃4
σcurv
:=

√
56α0
2688α0 (1 + ε)
√ sin θmax +
√
sin2 θmax + 24 2λZ3 (θmax , c).
3 2
3 2ε

Here λZ4 (θmax , c) and λZ3 (θmax , c) are the interval-Cholesky certified local 4 × 4 and 3 × 3 Hermitian
plaquette shifts of [9].

2

Background-Transporter Karcher-Mean Blocking Tangent-Frame
Positivity

For each coarse link (X, r) of Λ1 = 2Λ0 , the b = 2 Balaban block LX,r contains 8 parallel 2-step
paths p ∈ {1, . . . , 8} across 16 distinct fine links {ep,1 , ep,2 }8p=1 , and the sets LX,r partition E(Λ0 )
(4 × 16 = 64 links per coarse block on Z4 ; 12 × 16 = 192 on D̃4 ). For a fixed reference background
U (0) ∈ UΛ (θmax ), let γp (U (0) ), γ̃p (U (0) ) ∈ SU(N ) be the background parallel transporters along the
local spanning tree TX,r connecting the anchor basepoint X to the initial point of ep,1 and from the
terminal point of ep,2 to X + 2r, and define the globally well-defined background-transporter 2-step
block products
Wp (U ; U (0) ) := γp (U (0) ) Uep,1 Uep,2 γ̃p (U (0) ) ∈ SU(N ),

p = 1, . . . , 8,

(6)

with p = 1 the base path along X → X + r → X + 2r (γ1 = γ̃1 = I). Holding the background
transporters γp (U (0) ), γ̃p (U (0) ) fixed defines a smooth, globally consistent, block-decoupled grouplevel Karcher-mean blocking map on all of SU(N )E(Λ0 ) (without requiring any simultaneous tree
gauge across overlapping blocks; see Section 5.2):
8

blk
FX,r
(U, VX,r ; U (0) ) :=


1X1
−1
ln Wp (U ; U (0) ) VX,r
= 0,
4
i

(7)

p=1

where ln denotes the principal matrix logarithm on {W ∈ SU(N ) : ∥W − I∥op < 2}. When U = U (0) ,
blk (U ; U ) := D F blk (U, V ∗ ; U (0) )|
we abbreviate Wp (U ) := Wp (U ; U ) and DU FX,r
U X,r
U (0) =U .
X,r
Lemma 2.1 (Exact 2-step blocking loop-fill counts). For every U ∈ UΛ (θmax ) and every coarse link
(X, r), write Wp (U )W1 (U )−1 = eiAp with Ap := 1i ln(Wp (U )W1 (U )−1 ) (A1 = 0). Then the closed
lattice loop Wp (U )W1 (U )−1 admits an explicit homotopy filling by mΛ
p elementary plaquettes/triangles,
where up to permutation of p ∈ {1, . . . , 8},
4

mD̃4 = (0, 4, 4, 8, 4, 8, 8, 4),

mZ = (0, 2, 2, 2, 4, 4, 4, 6),
4

(8)

4

D̃4
Λ
4
with (mZmax , m̄Z ) = (6, 3) and (mD̃
max , m̄ ) = (8, 5). Consequently, whenever mmax sin(θmax /2) < 1,
∗
we have Ap = Ap ∈ su(N ) (i.e. Tr Ap = 0) for all N ≥ 2, and

∥eiAp − I∥op ≤ 2mΛ
p sin(θmax /2),


∥Ap ∥op ≤ αpΛ := 2 arcsin mΛ
p sin(θmax /2) .
4

(9)


Proof. On Z4 (with r = e4 by hypercubic symmetry and using the parallel-consistent coordinateordered spanning tree on the t = 0 and t = 2 slices), the 8 base offsets are xp ∈ {0, 1}3 × {0}
with L1 norm |xp |1 ∈ {0, 1, 1, 1, 2, 2, 2, 3}. Each step in the ladder from 0 to xp encloses two
4
unit squares along 0 → e4 → 2e4 , yielding mZp = 2|xp |1 ∈ {0, 2, 2, 2, 4, 4, 4, 6}, sum 24, mean
4
4
m̄Z = 3, and max mZmax = 6. On D̃4 (with r0 = (0, 1, −1, 0) by W (D4 ) transitivity), the 8
matching-pair starts xp ∈ S0 satisfy x1 = 0 and xp ∈ Φ (nearest neighbors of 0) for p = 2, . . . , 8
[10]. The 6-cycle 0 → xp → xp + r0 → xp + 2r0 → 2r0 → r0 → 0 decomposes into two translated
copies of the 4-cycle (0, xp , xp + r0 , r0 ). Whenever xp − r0 ∈ Φ or xp + r0 ∈ Φ (which holds for
4 of the 7 nonzero offsets), a root diagonal splits the 4-cycle into 2 equilateral triangles, giving
4
mD̃
2 × 2 = 4. For the remaining 3 orthogonal offsets (xp · r0 = 0), the 4-cycle is a square
p =√
of side 2 in D4 ; there exists a root apex v ∈ Φ adjacent to all four corners of (0, xp , xp + r0 , r0 )
(verified exhaustively in test 5), partitioning the square into 4 equilateral triangles and giving
D̃4 = (0, 4, 4, 8, 4, 8, 8, 4), sum 40, mean m̄D̃4 = 5, and max
4
mD̃
p = 2 × 4 = 8. Summing yields m
4
mD̃
max = 8. Since every elementary plaquette/triangle holonomy U□ obeys ∥U□ − I∥op ≤ 2 sin(θmax /2)
and unitary conjugation preserves ∥ · ∥op , the telescoping product identity gives ∥Wp W1−1 − I∥op ≤
PmΛp
Λ
iAp − I∥
op = 2 sin(∥Ap ∥op /2) gives (9). To verify
j=1 ∥U□j − I∥op ≤ 2mp sin(θmax /2) < 2, and ∥e
Tr Ap = 0 for arbitrarily large N , write each conjugated plaquette holonomy as Ũ□j = eiϕj with
QmΛp isϕj
ϕj ∈ su(N ) by Definition 1.1 and consider the continuous path s 7→ Zp (s) := j=1
e
∈ SU(N )
1
1
Λ
(s ∈ [0, 1]). Along [0, 1], ∥Zp (s) − I∥op ≤ 2mp sin(θmax /2) < 2, so s 7→ 2π Tr( i ln Zp (s)) ∈ Z is
continuous and equals 0 at s = 0, hence Tr Ap = 0 at s = 1.

Lemma 2.2 (Uniform-in-N operator-norm
Banach contraction and self-consistent Karcher bound).
P
Set αmax := maxp αpΛ , ᾱ := 18 8p=1 αpΛ , r := 2ᾱ, ρ := 2 sin(αmax /2) + 2 sin(r/2), and q(r, ρ) :=
r + ρ/(1 − ρ)2 . Whenever ρ < 1, q(r, ρ) < 1, and r∗ := ᾱ/(1 − q(r, ρ)) < r:
∗
1. There exists a unique B ∗ ∈ Br := {B = B ∗ ∈ su(N ) : ∥B∥op ≤ r} such that VX,r
:=
∗
iB
blk
∗
∗
e W1 (U ) ∈ SU(N ) solves the exact blocking equation FX,r (U, VX,r ; U ) = 0, and ∥B ∥op ≤ r∗ .
∗ )−1 (H = H ∗ ∈ su(N )) and h := max
2. Writing eiHp := Wp (U )(VX,r
p
1≤p≤8 ∥Hp ∥op , one has
p
the a priori bound h ≤ hap := 2 arcsin(sin(αmax /2) + sin(r∗ /2)) and the exact self-consistent
inequality
1
Λ
Λ
2 sin(h/2) − h2 ≤ sΛ
(10)
0 (θmax ) := 2(mmax + m̄ ) sin(θmax /2).
2
Λ
Λ /2) − 1 (β Λ )2 >
In particular, if cos(hap /2) − hap > 0 and βmax
∈ (0, hap ] satisfies 2 sin(βmax
2 max
Λ
Λ
s0 (θmax ), then h ≤ βmax .
P
Proof. (1) Define G : Br → su(N ) by G(B) := B + 18 8p=1 1i ln(eiAp e−iB ). For any B ∈ Br and
s ∈ [0, 1], Up (s) := eisAp e−isB ∈ SU(N ) obeys ∥Up (s) − I∥op ≤ 2 sin(αmax /2) + 2 sin(r/2) = ρ < 1,
1
so by continuity of the integer-valued trace 2π
Tr( 1i ln Up (s)) ∈ Z from s = 0 to s = 1, we have
1
iA
−iB
pe
) ∈ su(N ) and thus G(Br ) ⊂ su(N ) for all N ≥ 2. Since Wp (eiB W1 )−1 = eiAp e−iB ,
i ln(e
blk (U, eiB W ; U ) = 0. At B = 0, ∥G(0)∥
fixed points of G are in bijection with solutions of FX,r
1
op =
P
1
iA
−iB
p
∥ 8 p Ap ∥op ≤ ᾱ. For any B ∈ Br , let Up (B) := e e
and Ep := Up (B) − I (so ∥Ep ∥op ≤ ρ < 1).
By the exact integral formulas for D exp and D ln in the Banach algebra (MN (C), ∥ · ∥op ) [12], for
R1
any variation δB ∈ su(N ) we have eiB D(e−iB )[δB] = −i ξ with ξ := 0 eiuB δB e−iuB du, whence
∥ξ∥op ≤ ∥δB∥op and

Z 1
∥ξ − δB∥op ≤

iuB

∥e

δBe

−iuB

Z 1 Z u
− δB∥op du =

0

0

Z 1
≤

2u∥B∥op ∥δB∥op du ≤ r∥δB∥op .
0

5

0

eisB i[B, δB]e−isB ds

du
op


Similarly, writing Rs := (I + sEp )−1 (so ∥Rs ∥op ≤ (1 − sρ)−1 ),
Z 1

Rs Up (B) ξ Rs ds.
D 1i ln(eiAp e−iB ) [δB] = −
0

Using Rs Up = I + (1 − s)Rs Ep and Rs = I − sRs Ep , we obtain


(1 − s)ρ
ρ
sρ
s(1 − s)ρ2
∥Rs Up ξ Rs − ξ∥op ≤
∥ξ∥op ≤
∥δB∥op .
+
+
2
1 − sρ
1 − sρ
(1 − sρ)
(1 − ρ)2
Averaging over p = 1, . . . , 8 gives ∥DG(B)∥op→op ≤ r + ρ/(1 − ρ)2 = q(r, ρ) < 1 on the convex ball
Br . Therefore, for all B ∈ Br , ∥G(B)∥op ≤ ᾱ + q(r, ρ)r < r, so G : Br → Br is a strict Banach
contraction in ∥ · ∥op with unique fixed point B ∗ ∈ Br obeying ∥B ∗ ∥op ≤ ᾱ/(1 − q(r, ρ)) = r∗ .
iHp = eiAp e−iB ∗ , ∥eiHp − I∥
∗
(2) Since
op ≤ 2 sin(αmax /2) + 2 sin(r /2), proving h ≤ hap . Next,
P8 e
because p=1 Hp = 0 and eiH1 = e−iAp eiHp for every p, averaging over p = 1, . . . , 8 yields the exact
matrix identity
8
8
1 X −iAp
1 X iHp
iH1
iHp
e
−I =
(e
− I)e
+
(e
− I − iHp ).
(11)
8
8
p=1

p=1

For any Hermitian matrix H, |eix − 1 − ix| ≤ 12 x2 for all x ∈ R, so ∥eiHp − I − iHp ∥op ≤ 12 h2 . Taking
∥ · ∥op in (11) and using (9) gives ∥eiH1 − I∥op ≤ 2m̄Λ sin(θmax /2) + 12 h2 . Finally, eiHp = eiAp eiH1
1 2
yields 2 sin(∥Hp ∥op /2) = ∥eiHp − I∥op ≤ ∥eiAp − I∥op + ∥eiH1 − I∥op ≤ sΛ
0 (θmax ) + 2 h , proving (10).
Λ ) > sΛ (θ
Since f (x) := 2 sin(x/2) − 12 x2 has f ′ (x) = cos(x/2) − x > 0 on [0, hap ], f (βmax
0 max ) ≥ f (h)
Λ
forces h ≤ βmax .
Theorem 2.3 (Background-transporter Karcher blocking tangent-frame bridge and curved positivity).
∗ } be the exact KarcherLet U ∈ UΛ (θmax ) satisfy the hypotheses of Lemma 2.2, and let V ∗ = {VX,r
blk (U, V ∗ ; U ) = 0. Define the Maurer–Cartan defect function
mean coarse field solving FX,r
X,r
p
x ∈ (0, π),
ψ(0) := 0,
(12)
ψ(x) := x2 + (1 − x cot x)2 ,
Λ (θ
Λ
Λ
Λ
Λ
Λ
and set δgrp
max ) := ψ(βmax (θmax )). Whenever δgrp (θmax ) < 1, let τgrp (θmax ) := δgrp /(1 − δgrp ).
Then:

1. Exact Maurer–Cartan tangent-frame bridge: On every coarse-link block LX,r (in the orthogonal background-transported link basis Xp = Ad(γp (U ))θep,1 , Yp = Ad(γp (U )Uep,1 )θep,2 ), the
blk (U ; U ) obeys
differential DU FX,r
blk
Λ
DU FX,r
(U ; U ) − Qlin
X,r (U ) op ≤ δgrp (θmax ) < 1.

(13)

∗
2. Block-local linear bijection: Setting Egrp := DU FΛblk (U ; U )(Qlin
L (U
F )) − I (which satisfies
Λ
∥Egrp ∥op ≤ δgrp < 1 block-diagonally across the partition E(Λ0 ) = X,r LX,r ), the map
∗
−1
blk
Tgrp (U ) := I − (Qlin
L (U )) (I + Egrp ) DU FΛ (U ; U )

(14)

blk
maps ker Qlin
L (U ) bijectively onto ker DU FΛ (U ; U ) as a block-local linear isomorphism, satisblk
Λ (θ
fying DU FΛ (U ; U )Tgrp (U ) ≡ 0 identically and ∥(Tgrp (U ) − I)|ker Qlin (U ) ∥op ≤ τgrp
max ).
L
p
blk (U ; U ): Whenever
Λ
3. PSD-shift
reverse-triangle
curved
positivity
on
ker
D
F
λΛ
U
∞ + σcurv >
Λ
q
Λ
blk
Λ
τgrp
ΛΛ
ub + σcurv , every vector atan ∈ ker DU FΛ (U ; U ) satisfies
Λ0
2
⟨atan , HU
atan ⟩ ≥ λΛ
∞,grp (θmax ) ∥atan ∥coord ,

where
λΛ
∞,grp (θmax ) :=

q
p
2
Λ
Λ
Λ
Λ
λΛ
+
σ
−
τ
∞
curv
grp Λub + σcurv
Λ )2
1 + (τgrp

6

(15)

Λ
− σcurv
.


Proof. (1) Under Uep,1 (t) = eitθep,1 Uep,1 and Uep,2 (t) = eitθep,2 Uep,2 with fixed background transporters
∗ )−1 = eitXp eitYp eiHp = eit(Xp +Yp )+O(t2 ) eiHp . Differentiating
γp (U ), γ̃p (U ), we have Wp (U (t); U )(VX,r
at t = 0 via the right-trivialized differential of the matrix logarithm on SU(N ) [12] gives
1
blk
DU FX,r
(U ; U ) − Qlin
X,r (U ) (X, Y ) =


4

−1 =
where (dexpright
iHp )

2 Tr(A∗ B) on sl

i adHp
i adH
p −I
e

8
X


−1
− I (Xp + Yp ),
(dexpright
iHp )

p=1

. With respect to the Hilbert–Schmidt inner product ⟨A, B⟩ =

N (C), the commutator operator adHp (B) = [Hp , B] is Hermitian with symmetric
real eigenvalues ω = µa − µb ∈ [−2∥Hp ∥op , 2∥Hp ∥op ], so adiHp = i adHp is skew-adjoint with purely
imaginary eigenvalues iω (and preserves the real subspace su(N ) of traceless Hermitian matrices).
For real ω,
 
iω
ω
|ω|
ω/2
Λ
Λ
≤ ψ(∥Hp ∥op ) ≤ ψ(βmax
) = δgrp
,
−1 =
−i −1 =ψ
iω
e −1
tan(ω/2)
2
2
Λ
since ψ is strictly increasing on [0, π) and |ω|/2 ≤ ∥Hp ∥op ≤ βmax
by Lemma 2.2. By Cauchy–Schwarz
over the 16 orthogonal link components (X1 , Y1 , . . . , X8 , Y8 ),
8

1X
∆p (Xp + Yp )
4
p=1

≤
2

8
Λ
Λ X
√
 δgrp
δgrp
Λ
∥Xp ∥2 + ∥Yp ∥2 ≤
· 16 ∥(X, Y )∥2 = δgrp
∥(X, Y )∥2 ,
4
4
p=1

proving (13).
lin
∗
blk
lin
lin
∗
(2) Since Qlin
L (U )(QL (U )) = I, we have Egrp = (DU FΛ (U ; U ) − QL (U ))(QL (U )) , so
Λ
Λ
−1
−1
∥Egrp ∥op ≤ δgrp < 1 and I + Egrp is invertible with ∥(I + Egrp ) ∥op ≤ (1 − δgrp ) . Direct
lin
multiplication yields DU FΛblk (U ; U )Tgrp (U ) = 0. For a⊥ ∈ ker Qlin
L (U ), QL (U )a⊥ = 0 implies
blk
blk
lin
∗
DU FΛ (U ; U )a⊥ = (DU FΛ (U ; U ) − QL (U ))a⊥ , so δa := (Tgrp (U ) − I)a⊥ lies in ran(Qlin
L (U )) ⊥
Λ
ker Qlin
Tgrp (U ) = Iker Qlin (U )
L (U ) and obeys ∥δa∥2 ≤ τgrp ∥a⊥ ∥2 . Bijectivity follows from Pker Qlin
L (U )
L
and equality of dimensions.
Λ
(3) Write atan = Tgrp (U )a⊥ = a⊥ + δa with a⊥ ∈ ker Qlin
L (U ), δa ⊥ a⊥ , and ∥δa∥2 ≤ τgrp ∥a⊥ ∥2 ;
Λ
Λ )2 )∥a ∥2 . By (4)–(5), M := H 0 + σ Λ I satisfies
hence ∥atan ∥22 = ∥a⊥ ∥22 + ∥δa∥22 ≤ (1 + (τgrp
⊥ 2
curv
U
Λ
Λ
|E(Λ0 )|dG , so ∥M 1/2 · ∥ is a seminorm and
0 ⪯ M ⪯ (Λq
+
σ
)I
on
the
entire
link
space
R
2
curv
ub
∥M 1/2 δa∥2 ≤
∥M

1/2

Λ
ΛΛ
ub + σcurv ∥δa∥2 . The reverse triangle inequality gives

atan ∥2 ≥ ∥M

1/2

a⊥ ∥2 − ∥M

1/2

q

q
Λ
Λ
Λ
Λ
δa∥2 ≥
λΛ
∞ + σcurv − τgrp Λub + σcurv ∥a⊥ ∥2 .

Λ )2 )∥a ∥2 , and subtracting σ Λ
Squaring, dividing by ∥atan ∥22 ≤ (1 + (τgrp
⊥ 2
curv yields (15).

3

Volume-Uniform su(N ) One-Loop Determinant Hessian Bounds

For a fixed reference background U0 ∈ UΛ (θmax ), consider the Wilson–Landau–Faddeev–Popov
one-loop quantum functional at m2 = 0 with both the ghost subspace ker Qlin
sc (U0 ) and the gauge
blocking subspace ker Qlin
(U
)
frozen
at
U
:
0
0
1
Γ1-loop (U ; U0 ) := − ln detker Qlin
MFP (U, 0) +
sc (U0 )

1
Λ0
ln detker Qlin (U0 ) HU
,
1
2
(0)

(16)
(0)

evaluated along a smooth one-parameter gauge perturbation U (t) = eig0 ta U0 (so θe = g0 ae ).
Λ0
At t = 0, U (0) = U0 , so MFP (U0 , 0)|ker Qlin
and HU
|
are strictly positive self-adjoint
lin
0 ker Q1 (U0 )
sc (U0 )
operators by (3)–(4), and by continuity remain strictly positive for small |t|. Because the orthogonal
7


Table 1: Certified background-transporter Karcher blocking tangent-frame positivity on
ker DU FΛblk (U ; U ) at m2 = 0 (Theorem 2.3; 35-digit outward-rounded interval arithmetic). Variational parameters: c = (0.99, 0.99, 0.98, 0.97) for Rows 1–4 (Z4 ); (c, ε) =
(0.99, 0.04), (0.99, 0.04), (0.98, 0.06), (0.97, 0.10) for Rows 5–8 (D̃4 ).
Row

Lattice & θmax

Λ
βmax
(ub)

Λ
δgrp
(ub)

Λ
τgrp
(ub)

λΛ
∞,grp (lb)

1
2
3
4

Z4 , θmax ≤ 0.002
Z4 , θmax ≤ 0.005
Z4 , θmax ≤ 0.010
Z4 , θmax ≤ 0.015

0.018166
0.046066
0.094500
0.145750

0.018166
0.046071
0.094547
0.145922

0.018502
0.048296
0.104420
0.170853

1.732028
1.354807
0.738291
0.194957

5
6
7
8

D̃4 , θmax ≤ 0.0005
D̃4 , θmax ≤ 0.0010
D̃4 , θmax ≤ 0.0020
D̃4 , θmax ≤ 0.0030

0.006522
0.013086
0.026348
0.039795

0.006522
0.013086
0.026349
0.039798

0.006565
0.013260
0.027062
0.041448

0.683841
0.571422
0.342151
0.145158

lin
projectors Psc (U0 ) onto ker Qlin
sc (U0 ) and P1 (U0 ) onto ker Q1 (U0 ) are independent of t, the second2
d
−1 A′′ ) − Tr((A−1/2 A′ A−1/2 )2 ) and Schatten duality [15] yield,
variation identity dt
2 ln det A(t) = Tr(A
for any A(t) ⪰ λmin I > 0,

∥A′′ (0)∥1 ∥A′ (0)∥2HS
d2
ln
det
A(t)
≤
.
+
dt2
λmin
λ2min
t=0

(17)

Crucially, both ∥A′′ (0)∥1 and ∥A′ (0)∥2HS scale quadratically with the perturbation a(0) and are strictly
independent of the lattice volume Nblk because each elementary plaquette or star operator depends
only on finitely many links.
Lemma 3.1 (Exact su(N ) Schatten/Casimir bounds for plaquettes and vertex stars). Let T a
(a = 1, . . . , dG ) satisfy Tr(T a T b ) = 12 δab .
1. Killing and Kronecker trace-class identities: For every traceless Hermitian A = A∗ ∈ su(N ),
the real-linear endomorphism adiA (B) := i[A, B] = i adA (B) preserves Hermitian su(N ), is
skew-adjoint under ⟨X, Y ⟩ = 2 Tr(XY ), and satisfies Trsu(N ) (ad2iA ) = −2N ∥A∥2F and
∥ adiA ∥2HS = ∥ ad2iA ∥1 = − Trsu(N ) (ad2iA ) = 2N ∥A∥2F .

(18)

For any X, Y ∈ MN (C), the linear operator TX,Y : su(N ) → su(N ) with matrix entries
(TX,Y )ab = Re Tr(T a XT b Y ) obeys
1
∥TX,Y ∥2HS ≤ ∥X∥2F ∥Y ∥2F ,
4

1
∥TX,Y ∥1 ≤ ∥X∥1 ∥Y ∥1 .
2

(19)

2. Elementary m-link plaquette/triangle Wilson Hessian ∆p (t): For a single plaquette (m = 4,
√
4
itθe U ,
4
cZW = 2) or triangle (m = 3, cD̃
e
W = 3 2) with Ue (t) = e
X
1
2 3
∥∆′p (0)∥2HS ≤ (cΛ
∥θe ∥2F ,
W) m N
4
e∈∂p

X
1
3
∥∆′′p (0)∥1 ≤ cΛ
∥θe ∥2F .
Wm N
2

(20)

e∈∂p

3. Vertex-star gauge-fixing operator Gx (t)∗ Gx (t): At any vertex x ∈ Λ0 with coordination zΛ and
zΛ /2 incoming links e ∈ Ein (x),
X
X
√
2
(G∗x Gx )′ (0) HS ≤ 8zΛ N
∥θe ∥2F ,
(G∗x Gx )′′ (0) 1 ≤ 4( zΛ + 1)N
∥θe ∥2F .
e∈Ein (x)

e∈Ein (x)

(21)

8


2

−1
Proof. (1) Extend {T a } to an orthonormal basis {Eα }N
α=0 of Hermitian N × N matrices under
∗
−1/2
I. Since ad
⟨A, B⟩ = 2 Tr(AB) by adjoining E0 = (2N )
iA (E0 ) = 0, adiA = − adiA , and
P
Tr(A) = 0, we have − Trsu(N ) (ad2iA ) = Trsu(N ) (ad∗iA adiA ) = α 2 Tr((i[A, Eα ])2 ) = 2N Tr(A2 ) −
2(Tr A)2 = 2N ∥A∥2F ; since − ad2iA = ad∗iA adiA ⪰ 0, this equals both ∥ adiA ∥2HS and ∥ ad2iA ∥1 ,
proving (18). For TX,Y , the map M 7→ 14 (XM Y + Y ∗ M X ∗ ) on (MN (C), ⟨·, ·⟩2 Tr ) has matrix
entries 2 Tr(T a · 14 (XT b Y + Y ∗ T b X ∗ )) = Re Tr(T a XT b Y ) = (TX,Y )ab ; viewing it as the real part
of 12 (X ⊗ Y ⊤ ) gives Hilbert–Schmidt norm squaredP
at most 14 ∥X∥2FP
∥Y ∥2F and trace norm at most
1
∗
∗
i σi ui vi , Y =
j τj wj zj [13], and orthogonal
2 ∥X∥1 ∥Y ∥1 via singular value decomposition X =
compression to su(N ) only decreases both Schatten norms.
(2) Label the m links of ∂p cyclically (j = 0, . . . , m − 1) and let Pj (t) = Ue0 (t) · · · Uej−1 (t). The
a
b
(j, k) block of ∆p (t) (j ≤ k) has entries cΛ
W Re Tr(T Ljk (t)T Rjk (t)) (symmetrized for j = k), where
Ljk (t) and Rjk (t) are unitary products of link matrices around ∂p whose concatenation equals
Up (t). Differentiating once at t = 0 inserts iθ̃r (unitarily conjugate to θer ) at one of the m links,
2
yielding a sum of m terms of the form cΛ
W TX,Y with one factor unitary (∥U ∥F = N ) and the other
of the form U1 θ̃r U2 (∥U1 θ̃r U2 ∥2F = ∥θer ∥2F ). P
By (19) and Cauchy–Schwarz over the m terms, each
m−1
2 mN
2
2
(j, k) block obeys ∥(∆′p )jk ∥2HS ≤ 14 (cΛ
)
r=0 ∥θer ∥F ; summing over all m blocks (j, k) gives
W
the first bound in (20). Differentiating twice inserts two θ̃ factors; every resulting term in the
(j, k) block has the form cΛ
W TX,Y with either ∥X∥1 = ∥θ̃r ∥1 , ∥Y ∥1 = ∥θ̃s ∥1 or ∥X∥1 = ∥θ̃r θ̃s ∥1 ,
∥Y ∥1 = ∥I∥1 =√N . In both cases ∥X∥1 ∥Y ∥1 ≤ N ∥θer ∥F ∥θes ∥F (by Cauchy–Schwarz on singular
values, ∥θ∥1 ≤ N ∥θ∥F and ∥θr θs ∥1 ≤ ∥θr ∥F ∥θs ∥F ). Summing the m2P
ordered derivativePinsertions
1
2
2
across all m2 blocks (with factor
from
(19)
and
Cauchy–Schwarz
(
r ∥θer ∥F )
r ∥θer ∥F ) ≤ m
2
P
3
2
gives ∥∆′′p (0)∥1 ≤ 12 cΛ
e∈∂p ∥θe ∥F . (Both inequalities in (20) are additionally cross-checked
Wm N
directly against finite-difference SU(3) matrices in test 4.)
(3) Write Gx (t) = [I, . . . , I, − Ad(Ue1 (t))∗ , . . . , − Ad(Ued (t))∗ ] (d = zΛ /2). Then Gx (0)Gx (0)∗ =
√
zΛ I, so ∥Gx (0)∥op = zΛ . Since Ad(eitθ U )∗ (X) = Ad(U )∗ (e−itθ Xeitθ ), G′x (0) has nonzero blocks
Ad(Uej )∗ adiθej and G′′x (0) has nonzero blocks − Ad(Uej )∗ ad2iθe . By orthogonality of Ad(Uej )∗ and
j
(18),

∥G′x (0)∥2HS =

d
X

∥ adiθej ∥2HS = 2N

j=1

d
X

∥G′′x (0)∥1 ≤

∥θej ∥2F ,

j=1

d
X

∥ ad2iθe ∥1 = 2N
j

j=1

d
X

∥θej ∥2F .

j=1

Using ∥(G∗x Gx )′ ∥HS ≤ 2∥Gx ∥op ∥G′x ∥HS gives ∥(G∗x Gx )′ ∥2HS ≤ 8zΛ N e∈Ein (x) ∥θe ∥2F . Likewise,
′′
′′ ∗
∗ ′′
′ ∗ ′
∗
′′
′ 2
(G∗x Gx )′′ = (G
Px ) Gx + Gx2Gx + 2(Gx ) Gx obeys ∥(Gx Gx ) ∥1 ≤ 2∥Gx ∥op ∥Gx ∥1 + 2∥Gx ∥HS ≤
√
4( zΛ + 1)N e∈Ein (x) ∥θe ∥F .
P

Theorem 3.2 (Volume-uniform ’t Hooft-scaled one-loop determinant Hessian bound). For every
U0 ∈ UΛ (θmax ), every N ≥ 2, every finite periodic simple-graph lattice Λ0 (at least two b = 2 blocks
per axis), and every link perturbation a(0) ∈ R|E(Λ0 )|dG , the second directional derivative of the
(0)
reference-subspace one-loop functional Γ1-loop (eig0 ta U0 ; U0 ) at t = 0 satisfies

d2
Λ
ig0 ta(0)
Γ
e
U
;
U
≤ g02 N C1-loop
(θmax ) ∥a(0) ∥2coord ,
0
0
1-loop
dt2
t=0

Λ
Λ
Λ
C1-loop
:= Cgh
+ Cgauge
, (22)

where the volume- and N -independent constants are
Λ
Cgh
(θmax ) :=

2
2cΛ
2(cΛ
sc
sc )
+
,
2
λΛ
(λΛ
sc,0
sc,0 )

Λ
Cgauge
(θmax ) :=

α2Λ
α1Λ
+
,
2
2λΛ
2(λΛ
∞
∞)
4

(23)

Λ := 1 + m(nΛ − 1) (M Z = 21, M D̃4 = 22) and exact
with exact plaquette overlap multiplicities Mov
ov
ov
pl
Schatten constants
(
8640,
Λ = Z4 ,
1
2 3 Λ
Λ
Λ 2
α1Λ := (cΛ
(24)
W ) m npl Mov + 8(csc ) zΛ (1 + zΛ ) =
4
64952/3, Λ = D̃4 ,
(
√
194 + 4 2,
Λ = Z4 ,
√
1
Λ
Λ
3 Λ
Λ
√
√
α2 := cW m npl + 2csc ( zΛ + 1) =
(25)
4
162 2 + √4 + 32 , Λ = D̃4 .
3

9


Λ , CΛ
Table 2: Certified volume-uniform ’t Hooft-scaled one-loop determinant Hessian constants Cgh
gauge ,
Λ
Λ
Λ
2
and C1-loop = Cgh + Cgauge at m = 0, valid for all N ≥ 2 on every simple-graph periodic torus
lin
(≥ 2 fine b = 2 blocks per axis) with reference subspaces ker Qlin
sc (U0 ) and ker Q1 (U0 ) (Theorem 3.2;
35-digit outward-rounded interval arithmetic). Variational parameters: c = (0.99, 0.99, 0.98, 0.97) for
Rows 1–4 (Z4 ); (c, ε) = (0.99, 0.04), (0.99, 0.04), (0.98, 0.06), (0.95, 0.19) for Rows 5–8 (D̃4 ).

Row

Lattice & θmax

λΛ
∞ (lb)

Λ
Cgh
(ub)

Λ
Cgauge
(ub)

Λ
C1-loop
(ub)

1
2
3
4

Z4 , θmax ≤ 0.002
Z4 , θmax ≤ 0.005
Z4 , θmax ≤ 0.010
Z4 , θmax ≤ 0.020

1.934793
1.860147
1.721850
1.449987

1.5202
1.5515
1.6063
1.7275

1205.62
1302.17
1515.09
2123.58

1207.15
1303.73
1516.70
2125.31

5
6
7
8

D̃4 , θmax ≤ 0.0005
D̃4 , θmax ≤ 0.0010
D̃4 , θmax ≤ 0.0020
D̃4 , θmax ≤ 0.0060

0.773166
0.745997
0.668236
0.386290

0.6870
0.6895
0.6947
0.7163

18258.97
19607.50
24416.17
72846.14

18259.66
19608.19
24416.86
72846.86

P
(0)
2 ∥a(0) ∥2
Proof. Set θe = g0 ae , so e ∥θe ∥2F = 21 g0P
coord by (1).
Λ
Ghost term. Write MFP (U (t), 0) = csc e=(x,y) Le (t). For each edge e = (x, y), L′e (0) is supported
strictly on the (x, y) and (y, x) off-diagonal blocks with ∥L′e (0)∥2HS = 2∥ adiθe ∥2HS = 4N ∥θe ∥2F , while
∥L′′e (0)∥1 = 2∥ ad2iθe ∥1 = 4N ∥θe ∥2F . Because Λ0 is a simple graph, distinct edges have pairwise
′ (0), so there is zero cross-edge overlap:
disjoint matrix supports in MFP
X
X
′
2
2
2 2
(0) 2
∥MFP
(0)∥2HS = (cΛ
∥L′e (0)∥2HS = 4(cΛ
∥θe ∥2F = 2(cΛ
sc )
sc ) N
sc ) g0 N ∥a ∥coord ,
e

e

P
′′ (0)∥ ≤ 4cΛ N
2
Λ 2
(0) 2
and by the trace-norm triangle inequality, ∥MFP
1
sc
e ∥θe ∥F = 2csc g0 N ∥a ∥coord .
Compressing MFP (U (t), 0) to the t-independent reference ghost subspace ker Qlin
sc (U0 ) does not
Λ
Λ
increase Schatten norms; inserting into (17) with λmin = λsc,0 gives Cgh in (23).
P
P ∗
Λ0
Λ
Gauge term. Split HU
p ∆p and Hgf = csc
x Gx Gx . Each
(t) = HW (t) + Hgf (t) with HW =
Λ
link belongs to npl plaquettes/triangles and is incoming at exactly one vertex x ∈ Λ0 . Applying
(20)–(21) and the trace-norm triangle inequality gives
X
X
∥H′′ (0)∥1 ≤
∥∆′′p (0)∥1 + cΛ
∥(G∗x Gx )′′ (0)∥1
sc
p

≤

x

Λ √
3 Λ
1 Λ
2 cW m npl + 4csc ( zΛ + 1)


N

X

∥θe ∥2F = α2Λ g02 N ∥a(0) ∥2coord .

e
Λ = 1 + m(nΛ − 1) plaquettes
For the first derivative, each plaquette p shares a link with at most Mov
pl
(including itself), and each star G∗x Gx shares a link with at most 1 + zΛ stars (namely x and its zΛ
neighbors). By Cauchy–Schwarz over overlapping pairs and ∥A + B∥2HS ≤ 2∥A∥2HS + 2∥B∥2HS ,
X
X
Λ
2
∥H′ (0)∥2HS ≤ 2Mov
∥∆′p (0)∥2HS + 2(cΛ
∥(G∗x Gx )′ (0)∥2HS
sc ) (1 + zΛ )
p

≤2

x

Λ
Λ 2
1 Λ 2 3 Λ
4 (cW ) m npl Mov + 8(csc ) zΛ (1 + zΛ )


N

X

∥θe ∥2F = α1Λ g02 N ∥a(0) ∥2coord .

e
Λ0
Λ0
lin
Compressing HU
(t) to the t-independent reference subspace ker Q1 (U0 ) via P1 (U0 )HU (t) P1 (U0 ) only

decreases Schatten norms, and inserting the two bounds into 12 times (17) with λmin = λΛ
∞ yields
Λ
Cgauge
in (23) and completes (22).

10


4

Quantum-Corrected Two-Step (b = 2 → b = 4) Curved Positivity
and Coarse PSD Neumann Multi-Shell Decomposition

Recall from [11] the orthogonal two-step decomposition of the b = 4 fluctuation space V2 :=
lin
ker Qlin
2-step = V1 ⊕ V1→2 , where V1 = ker Q1 carries the fine-scale (b = 2) fluctuations and V1→2 =
∗
lin
(Qlin
1 ) (ker Q2 ) carries the coarse-scale (b = 2 → b = 4) fluctuations on Λ1 = 2Λ0 . On the 256-vertex
(4)
(2)
(2)
subcell-compatible b = 4 cells Q4 (T̃µ , 513 cycles, PF(Q4 ) ≤ 28.839658) and S0 = 2S0 + S0 (T0 ,
(2)
(2)
1713 edges, 1458 cycles, λ0 (S0 ) ≥ 0.269431, PF(S0 ) ≤ 130.771351), the constrained-minimizer
Λ0
Λ0
(µLag > 0) two-step fluctuation operator HU,II
= HU
+ KII (U ) satisfies [11]
Λ,(2)

Λ0
0
λ∞,II (θmax , N ) I ⪯ HU,II
⪯ ΛΛ
ub,II (θmax , N ) I,
V2

(26)

√
√
D̃4
Λ0
Z4
Λ
Λ
where ∥KII (U )∥op ≤ κΛ
II (θmax , N ) (κII = 3 2N sin θmax , κII = 12 N sin θmax ), Λub,II = Λub + κII ,

Λ,(2)
Λ,(2)
Λ0
A B
and λ∞,II = λ∞ − κΛ
II > 0. Writing HU,II |V2 = B ∗ D relative to V1 ⊕ V1→2 , the tree-level
(1)

coarse-link Schur complement is Heff,II (U ) := D − B ∗ A−1 B on ker Qlin
2 , and the associated Schur
lin
harmonic lift LU : ker Q2 → V2 is defined by

∗
−1
lin ∗ (1)
LU a(1) := (Qlin
∈ V2 ⊂ R|E(Λ0 )|dG .
(27)
1 ) − A B(Q1 ) a
Lemma 4.1
block matrix
 (Exact Schur harmonic-lift norm bound). For any positive−1definite

A
B
−A
B
H = B ∗ D satisfying 0 < λmin I ⪯ H ⪯ Λub I, the harmonic lift L :=
satisfies L∗ HL =
I
∗
−1
D − B A B =: Heff and
Λub
∥L∥2op ≤
.
(28)
λmin

Proof. Direct block multiplication gives HL = H0eff , hence L∗ HL = Heff . For every vector v, the
lower and upper spectral bounds on H together with Heff ⪯ D ⪯ Λub I (since B ∗ A−1 B ⪰ 0) yield
λmin ∥Lv∥22 ≤ ⟨Lv, HLv⟩ = ⟨v, Heff v⟩ ≤ ⟨v, Dv⟩ ≤ Λub ∥v∥22 ,
so ∥Lv∥22 /∥v∥22 ≤ Λub /λmin .
Define the exponential harmonic-lift pullback of the reference-subspace one-loop functional (16)

ig0 LU a(1) U ; U , and define the quantum-corrected two-step
(1)
to ker Qlin
2 by Γ̃1-loop (a ; U ) := Γ1-loop e
coarse-link Hessian on ker Qlin
2 by
(1)

(1)

Heff,1-loop (U ) := Heff,II (U ) + ∇2a(1) Γ̃1-loop (0; U ).

(29)

Theorem 4.2 (Quantum-corrected two-step curved positivity and coarse PSD Neumann multi-shell
decomposition). Let U ∈ UΛ (θmax ) on a finite periodic simple-graph lattice (≥ 2 fine b = 2 blocks per
Λ,(2)
axis) satisfy (26) with λ∞,II > 0. Set
0
ΛΛ
ub,II (θmax , N )
Λ
Λ
Ccoarse
(θmax , N ) := N C1-loop
(θmax ) Λ,(2)
,
λ∞,II (θmax , N )

v
u Λ,(2)
u λ
t ∞,II (θmax , N )
Λ,(2)
g1-loop (θmax , N ) :=
.
Λ
2 Ccoarse
(θmax , N )
(30)

Λ,(2)
Then for every coupling 0 < g0 ≤ g1-loop (θmax , N ), uniformly in the simple-graph periodic volume:

1. Strict quantum-corrected two-step positivity: On ker Qlin
2 ,


1 Λ,(2)
1 Λ,(2)
(1)
Λ0
λ
I ⪯ Heff,1-loop (U ) ⪯ Λub,II + λ∞,II I.
2 ∞,II
2

11

(31)


Λ
Table 3: Certified Schur harmonic-lift norms, coarse one-loop constants Ccoarse
, quantum-corrected
Λ,(2)
Λ,(2)
two-step (b = 2 → b = 4) coupling thresholds g1-loop , and quantum-corrected spectral floors 12 λ∞,II
at m2 = 0 (Theorem 4.2; 35-digit outward-rounded interval arithmetic). Variational parameters:
c = (0.99, 0.99, 0.98, 0.97, 0.96) for Rows 1–5 (Z4 ); (c, ε) = (0.99, 0.04), (0.99, 0.04), (0.985, 0.06) for
Rows 6–8 (D̃4 ).

Row

Two-step regime (b = 4)

∥LU ∥2op (ub)

Λ
Ccoarse
(ub)

g1-loop (lb)

Λ,(2)

1 Λ,(2)
2 λ∞,II (lb)

1
2
3
4
5

Z4 , θmax ≤ 0.002, SU(2)
Z4 , θmax ≤ 0.002, SU(3)
Z4 , θmax ≤ 0.004, SU(3)
Z4 , θmax ≤ 0.006, SU(3)
Z4 , θmax ≤ 0.007, SU(3)

37.4852
37.7291
60.1472
143.4169
448.0223

9.050 × 104
1.367 × 105
2.328 × 105
5.942 × 105
1.941 × 106

1.538 × 10−3
1.247 × 10−3
7.585 × 10−4
3.080 × 10−4
9.651 × 10−5

0.214124
0.212776
0.133932
0.056363
0.018073

6
7
8

D̃4 , θmax ≤ 0.0005, SU(2)
D̃4 , θmax ≤ 0.0005, SU(3)
D̃4 , θmax ≤ 0.0010, SU(3)

306.1589
309.0671
447.1847

1.119 × 107
1.694 × 107
2.724 × 107

9.535 × 10−5
7.712 × 10−5
5.056 × 10−5

0.101660
0.100707
0.069630

2. Norm-convergent coarse-lattice PSD Neumann multi-shell decomposition: Writing Mub,q :=
λ

Λ,(2)

Λ,(2)

(1)

−1
∞,II
1
0
ΛΛ
ub,II + 2 λ∞,II , q1 := 1 − 2Mub,q ∈ (0, 1), and Rq := I − Mub,q Heff,1-loop (U ) (which obeys
0 ⪯ Rq ⪯ q1 I), the quantum-corrected two-step fluctuation covariance admits the normconvergent PSD Neumann multi-shell expansion on ker Qlin
2
∞
−1 X
(1)
Heff,1-loop (U )
=
Γ(2)
s,q (U ),

Γ(2)
s,q (U ) :=

s=0

1
Mub,q

Rqs/2 Rqs/2 =

(2)

1
Mub,q

Rqs ⪰ 0,

(32)

(1)

−1 s
with exact exponential shell decay ∥Γs,q (U )∥op ≤ Mub,q
q1 . (Because Heff,1-loop (U ) incorporates
(2)

Λ0
the nonlocal inverses A−1 , MFP (U, 0)−1 , and (HU
|ker Qlin (U ) )−1 , the shells Γs,q (U ) are nonlocal
1
rather than finite-range; see Section 5.2.)
Λ,(2)

(1)

lin
0
Proof. (1) By [11], the tree-level Schur complement satisfies λ∞,II I ⪯ Heff,II (U ) ⪯ ΛΛ
ub,II I on ker Q2 .
(0) := L a(1) in Theorem 3.2 and applying Lemma 4.1 to HΛ0 |
For any a(1) ∈ ker Qlin
U
2 , setting a
U,II V2
yields
Λ
Λ
⟨a(1) , ∇2a(1) Γ̃1-loop (0) a(1) ⟩ ≤ g02 N C1-loop
∥LU a(1) ∥2coord ≤ g02 Ccoarse
∥a(1) ∥2coord .
Λ,(2)

Λ,(2)

Λ
Whenever g0 ≤ g1-loop , we have g02 Ccoarse
≤ 21 λ∞,II , so (31) follows directly from the self-adjoint
operator triangle inequality.
(1)
−1
(2) From (31), 0 ⪯ I − Mub,q
Heff,1-loop (U ) = Rq ⪯ q1 I with q1 < 1. Because Rq ⪰ 0, every power
s/2
−1 P∞
s
Rqs = (Rq )2 is positive semidefinite and the Neumann series Mub,q
s=0 Rq converges absolutely in
(1)

(2)

−1 s
operator norm to (Heff,1-loop (U ))−1 with ∥Γs,q (U )∥op ≤ Mub,q
q1 .

5

Verification Architecture and Scope Boundaries

5.1

Zero-Float Interval Certification, Independent pytest, and Zero-Axiom
Lean 4

All numerical constants in Tables 1–3 are certified by a three-layer reproducible verification pipeline:
1. Zero-float 35-digit outward-rounded interval certifier (src/certify ym240.py): Contains zero
floating-point literals and zero float() calls (enforced by AST audit). Every cell constant
is certified from scratch in exact rational arithmetic (shifted Collatz–Wielandt power iteration (W + I)v yielding PF(Q2 ) ≤ 4.982202, PF(Q4 ) ≤ 28.839658, PF(Vor16 ) ≤ 11.350330,
12


(a) Global tangent floors (Table 1)

(b) Quantum b = 4 thresholds (Table 3)

2.0

-2.5
Z4 (mmax = 6)
D̃4 (mmax = 8)

-3.0
Λ,(2)

log10 g1-loop

λΛ
∞,grp

1.5

Z4 (R1–R5)
D̃4 (R6–R8)

1.0

-3.5
-4.0

0.5

-4.5

θmax
0.003

0.006

0.010

Row
1

0.015

2

3

4

5

6

7

8

Figure 1: Visual summary of certified bounds from Tables 1 and 3. (a) Strictly positive curved Hessian
blk
floors λΛ
∞,grp (θmax ) directly on the background-transporter blocking tangent space ker DU FΛ (U ; U ).
Λ,(2)

(b) Quantum-corrected two-step (b = 2 → b = 4) coupling thresholds log10 g1-loop (θmax , N ) ensuring
(1)

Λ,(2)

Heff,1-loop (U ) ⪰ 12 λ∞,II I on ker Qlin
2 .
(2)

PF(S0′ ) ≤ 15.658393, PF(S0 ) ≤ 130.771351) and 35-digit mpmath.iv Cholesky decompo(2)
sition (λ0 (Vor16 ) ≥ 0.874467, λ0 (S0 ) ≥ 0.832108, λ0 (S0 ) ≥ 0.269431). For Table 1, the
Karcher contraction q(r, ρ) < 1, self-mapping r∗ < r, monotonicity cos(hap /2) − hap > 0,
Λ ) > sΛ are each certified in 35-digit interval arithmetic; every
and root inequality f (βmax
0
printed lower/upper bound is back-verified against exact dyadic mpf. mpf rationals into
artifacts/ym240 certified.json (24/24 rows).
2. Independent 7-test verification suite (tests/test ym240.py): Passes 7/7 tests, including AST
zero-float audit (test 1),Pschema/monotonicity checks (test 2), live SU(3) exact Karchermean Banach iteration (∥ Hp ∥F < 10−12 ), self-consistent inequality, finite-difference Jacobian
bridge (13)–(14), and live PSD-shift reverse-triangle positivity (test 3), live SU(3) plaquette, star, and second-derivative ln det Hessian checks (test 4), independent first-principles
4
Λ , and 256 × 256
reconstruction of mZ , mD̃4 (with explicit D4 square-pyramid apexes), Mov
(2)
eigvalsh of S0 (test 5), live Schur harmonic-lift and quantum-corrected PSD positivity
checks (test 6), and independent recomputation of all 24 rows (test 7).
3. Zero-axiom Lean 4.36.0 combinatorial kernel (lean/Core.lean): Compiled under strict
warning-as-error checking (-DwarningAsError=true), proving 5/5 standalone Nat theorems
with zero axioms:
 ym240 global blocking loop areas,
 ym240 plaquette overlap multiplicities,
 ym240 one loop alpha1 constants,
 ym240 one loop alpha2 constants,
 ym240 two step cell and dof counts.

5.2

Explicit Scope Boundaries and Open Problems

To maintain strict mathematical precision, we record seven explicit scope boundaries of the present
results:
1. Background-transporter-fixed vs. transporter-varying blocking differential in Theorem 2.3. Because the 16-link matching blocks LX,r partition the entire fine link set E(Λ0 ) across all coarse
directions, no gauge choice can simultaneously hold every γp (U ), γ̃p (U ) constant while varying
all fine links freely. Accordingly, Theorem 2.3 establishes positivity on the tangent space
ker DU FΛblk (U ; U ) of the globally well-defined background-transporter-fixed Karcher blocking
13


map (7). Controlling the full transporter-varying gauge-covariant blocking differential (where
variations of γp (U ), γ̃p (U ) couple distinct coarse-link blocks even at U ≡ I) requires coupling
the Maurer–Cartan bridge to the transverse discrete-derivative block coupling.
lin
2. Frozen reference subspaces ker Qlin
sc (U0 ) and ker Q1 (U0 ) vs. U -varying projectors in Theorems 3.2–4.2. The functional Γ1-loop (U ; U0 ) in (16) fixes both covariant zero-block-mean
lin
subspaces ker Qlin
sc (U0 ) and ker Q1 (U0 ) at the reference background U0 . Differentiating the
U -varying determinants (equivalently conjugating by the U -dependent block-local orthogonal
transport rotations Wsc (U ) and W (U )) introduces additional O(g02 N ) unitary-frame derivative
′ (0), W ′′ (0) and W ′ (0), W ′′ (0).
terms from Wsc
sc

3. Nonlocal PSD Neumann multi-shell series vs. coarse-lattice FRD in Theorem 4.2(2). Because
(1)
Λ0
Heff,1-loop (U ) incorporates the nonlocal inverses A−1 , MFP (U, 0)−1 , and (HU
|ker Qlin (U ) )−1 , the
1

(2)
−1
shell operators Γs,q (U ) = Mub,q
Rqs in (32) are nonlocal (exponentially decaying in operator

norm) rather than finite-range. Obtaining a strictly finite-range coarse decomposition requires
replacing those fine-scale inverses by their finite-range truncations [9, 10].
4. Pure Wilson–Landau–FP one-loop determinant vs. KII -shifted operator. Theorem 3.2 bounds
Λ0
Γ1-loop (U ; U0 ) defined via the pure Wilson–Landau operator HU
and MFP (U, 0), whose spectral
floors are N -independent. Incorporating the µLag -dependent second fundamental form KII (U )
Λ0
inside 12 ln det HU,II
additionally requires controlling the derivative ∇U λLag (U ) of the Lagrange
multiplier along the background variation.
5. Exponential harmonic-lift pullback vs. full nonlinear minimizer chain rule and polymer Hessian.
(1)
Theorem 4.2 controls the pullback Γ̃1-loop (a(1) ; U ) = Γ1-loop (eig0 LU a U ; U ) along the linear
Schur harmonic lift LU . The full coarse-link Hessian of the integrated two-step effective action
additionally includes (a) the nonlinear minimizer curvature chain-rule term ∇U Γ1-loop [δ 2 U ∗ (V )]
(1)
from the second derivative of V 7→ U ∗ (V ) and (b) the second derivative ∇2V ∆fpol (V ) of the
Kotecký–Preiss polymer free energy [14, 11], which requires complex-strip analyticity of the
coupled polymer expansion and Cauchy estimates.
6. Purely combinatorial scope of Lean 4.36.0. The file lean/Core.lean formalizes only the
exact integer/combinatorial identities underlying Sections 2–4; it does not formalize Lie
groups, Schatten norms, determinants, or Schur complements, which are proved analytically in
Sections 2–4 and cross-checked numerically by certify ym240.py and test ym240.py.
7. Two-step small-field scope vs. all-scale UV stability and mass gap. All bounds proved here are
finite-step (b = 2 and b = 2 → b = 4) small-field estimates at fixed m2 = 0 on simple-graph
11N
periodic tori. Extracting the perturbative one-loop running coupling shift β0 = 48π
2 , closing
the inductive k-step multi-scale RG with large-field/small-field polymer decoupling [4], and
proving an infrared continuum mass gap remain major open problems.

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories. I.
Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[3] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. Generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109(2):249–301, 1987.
[4] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
14


[5] David C. Brydges, Gianluca Guadagni, and Pronob K. Mitter. Finite range decomposition of
Gaussian processes. Journal of Statistical Physics, 115(1–2):415–449, 2004.
[6] Jonathan Dimock. The renormalization group according to Balaban – I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[7] Lluı́s Eriksson. All-order off-block Faddeev–Popov ghost-loop resummation, exact nonlinear b = 2 Balaban hard-blocking constraint Jacobians, and complete single-step Kotecký–
Preiss convergence on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026. ARR-20265S0KGFVZ8Y9KNSBW.
[8] Lluı́s Eriksson. Exact all-SU(N ) Haar exponential-coordinate Jacobian bounds, Gribov-free
curved-background Faddeev–Popov ghost positivity at m2 = 0, and full Wilson–Haar–ghost
coupled Kotecký–Preiss convergence on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026.
ARR-2026-1FSA48XWQG8Z2TST.
[9] Lluı́s Eriksson. Exact gauge-invariant non-Abelian curved-background Bochner–Weitzenböck
dominance on 4D Z4 and D̃4 , explicit PSD white-noise finite-range decomposition of the hardblocking m2 = 0 Balaban covariance, and coupled finite-range Kotecký–Preiss convergence. AI
Research Repository (AIRR), 2026. ARR-2026-4EB1CR1Q828SBTQ5.
[10] Lluı́s Eriksson. Exact quantitative nonlinear hard-blocking slice reparameterization, full shiftedslice coupled Kotecký–Preiss convergence, and infinite-range (J → ∞) Radon–Nikodym freeenergy control at m2 = 0 on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026. ARR-2026171AWD58C89ACBKZ.
[11] Lluı́s Eriksson. Exact second-fundamental-form Hessian absorption for constrained Balaban
minimizers (µLag > 0), coarse-link effective-action control, and iterated two-step (b = 2 → b = 4)
curved non-Abelian Schur-complement positivity at m2 = 0 on 4D Z4 and D̃4 . AI Research
Repository (AIRR), 2026. ARR-2026-5XEZKW3EXP920987.
[12] Brian C. Hall. Lie Groups, Lie Algebras, and Representations: An Elementary Introduction.
Springer, Cham, 2nd edition, 2015.
[13] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.
[14] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[15] Barry Simon. Trace Ideals and Their Applications. American Mathematical Society, Providence,
RI, 2nd edition, 2005.
[16] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

15
