# Nonlinear Constrained-Minimizer Second-Variation Curvature delta^2 U^*(V), K_II-Shifted Unfrozen One-Loop Determinant Hessians via Implicit Lagrange-Multiplier Differentiation, and Strictly Finite-Range L-Shell Quantum-Corrected Coarse PSD FRDs at m^2=0 on 4D Z^4 and tilde-D4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/](https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/ARR-2026-1NWNY25DD08JRBXF-v1.pdf](https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/ARR-2026-1NWNY25DD08JRBXF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1NWNY25DD08JRBXF` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** constructive Yang-Mills theory, Balaban renormalization group, Combes-Thomas exponential decay, constrained minimizer second variation, one-loop determinant Hessian, Kotecky-Preiss cluster expansion, finite-range decomposition, D4 root lattice
- **AIRR-RATING-1.4 Screening:** 6.32/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261nwny25dd08jrbxf.v1](https://n2t.net/ark:/77985/a1arr20261nwny25dd08jrbxf.v1)

## How to Cite

> Lluis Eriksson (2026). Nonlinear Constrained-Minimizer Second-Variation Curvature delta^2 U^*(V), K_II-Shifted Unfrozen One-Loop Determinant Hessians via Implicit Lagrange-Multiplier Differentiation, and Strictly Finite-Range L-Shell Quantum-Corrected Coarse PSD FRDs at m^2=0 on 4D Z^4 and tilde-D4. AIRR.SCIENCE, ARR-2026-1NWNY25DD08JRBXF (v1). https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/

```bibtex
@article{arr_2026_1nwny25dd08jrbxf,
  author  = {Lluis Eriksson},
  title   = {{Nonlinear Constrained-Minimizer Second-Variation Curvature delta^2 U^*(V), K_II-Shifted Unfrozen One-Loop Determinant Hessians via Implicit Lagrange-Multiplier Differentiation, and Strictly Finite-Range L-Shell Quantum-Corrected Coarse PSD FRDs at m^2=0 on 4D Z^4 and tilde-D4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1NWNY25DD08JRBXF (v1)},
  url     = {https://airr.science/papers/ARR-2026-1NWNY25DD08JRBXF/},
}
```

## Abstract

We resolve three structural open problems in two-step (b=2 -> b=4) constructive 4D SU(N) lattice Yang-Mills renormalization at zero bare mass (m^2=0) on Z^4 and the 4D D_4 root lattice tilde-D_4. First, we prove a volume-uniform Combes-Thomas exponential decay bound in l^1(B; l^2) on the b=2 block graph for the constrained-minimizer fluctuation operator A = H_{U_0,II}^{Lambda_0}|_{V_1} >= lambda_{inf,II}^{Lambda,(1)} I together with the exact 4D L^inf shell sum Sigma_4(gamma) = 1 + 64q(1+4q+q^2)(1-q)^{-4} + 16q(1-q)^{-2}, yielding volume-uniform nonlinear constrained-minimizer curvature bounds ||delta^2 U^*(V_0)[a^{(1)}, a^{(1)}]||_{l^1(B; l^2)} <= g_0 C_{curv,l^1}^Lambda ||a^{(1)}||_2^2 and l^inf-l^1 second-variation chain-rule bounds for both one-loop determinant and polymer free-energy gradients. Second, we differentiate the implicit Lagrange-multiplier equation lambda_{Lag}(U) = Q_1^{lin}(U) nabla S_W(U) and establish exact tree-transporter cancellation and Killing Hilbert-Schmidt and trace-norm bounds for the K_II-shifted unfrozen one-loop determinant Hessian. Third, we construct an explicitly matrix-inversion-free, strictly finite-range (K_*, L_*, R_{C,*})-shell quantum-corrected coarse operator combining K-shell harmonic lifts, L-shell polynomial inverse truncations inside nabla^2 ln det, and total-size R_C weighted Kotecky-Preiss (b_C=1) cluster truncations, proving genuine finite-range PSD covariance approximation with total error eps_{cov,q} <= 10^{-3} and complete non-Gaussian positivity floor (1/2) lambda_{inf,II}^{Lambda,(2)} > 0 across 24 zero-float 35-digit certified rows, 7/7 pytest checks, and 5/5 standalone zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-1NWNY25DD08JRBXF v1 [Mathematical Physics] 8 Dec 2026

Nonlinear Constrained-Minimizer Second-Variation Curvature
δ 2 U ∗ (V ),
KII -Shifted Unfrozen One-Loop Determinant Hessians via Implicit
Lagrange-Multiplier
Differentiation, and Strictly Finite-Range L-Shell
Quantum-Corrected Coarse PSD FRDs
at m2 = 0 on 4D Z4 and D̃4
Lluı́s Eriksson
December 8, 2026
Abstract
We resolve three structural open problems in two-step (b = 2 → b = 4) constructive 4D SU(N ) lattice
Yang–Mills renormalization at zero bare mass (m2 = 0) on Z4 and the 4D D4 root lattice D̃4 left open by our
preceding work [13]. First, we prove a volume-uniform Combes–Thomas exponential decay bound in ℓ1 (B; ℓ2 )
Λ,(1)
Λ0
on the b = 2 block graph for the constrained-minimizer fluctuation operator A = HU
|V1 ⪰ λ∞,II I, together
0 ,II
−4
−2
∞
2
−γ
with the exact 4D L shell sum Σ4 (γ) = 1+64q(1+4q+q )(1−q) +16q(1−q) (q = e ). Using this decay,
we bound the nonlinear constrained-minimizer second-variation curvature ∥δ 2 U ∗ (V0 )[a(1) , a(1) ]∥ℓ1 (B;ℓ2 ) ≤
Λ
(1) 2
g0 Ccurv,ℓ
∥2 in the background-transporter-fixed blocking chart and establish volume-uniform ℓ∞ –ℓ1
1 ∥a
second-variation chain-rule bounds for both the unfrozen one-loop determinant gradient and the polymer
free-energy gradient, removing the frozen-minimizer approximation. Second, we differentiate the implicit
ig0 ta(0)
Lagrange-multiplier equation λLag (U ) = Qlin
U0 and prove exact Killing
1 (U )∇SW (U ) along U (t) = e
Hilbert–Schmidt and trace-norm bounds on the second-fundamental-form Hessian K̃II (λLag (U )), extending
Λ0
volume-uniform unfrozen one-loop determinant Hessian bounds to the full KII -shifted gauge operator HU,II
=
Λ0
HU + KII (U ). Third, we construct an explicitly matrix-inversion-free, strictly finite-range (K∗ , L∗ , RC,∗ )(1),K,L,R
shell quantum-corrected coarse operator Heff,FR,q C combining K-shell harmonic lifts, L-shell polynomial
inverse truncations inside ∇2 ln det, and RC -shell weighted Kotecký–Preiss (bC = 1) cluster truncations,
proving genuine finite-range PSD covariance approximation with total error εcov,q ≤ 10−3 and complete
Λ,(2)
non-Gaussian positivity floor 12 λ∞,II > 0. All 24 certified rows across SU(2) and SU(3) are verified by a
zero-float 35-digit mpmath.iv script with exact dyadic back-verification, 7/7 independent pytest checks, and
5/5 standalone zero-axiom Lean 4.36.0 combinatorial theorems.

1

Introduction and Lattice Block-Graph Architecture

In Balaban’s multi-scale renormalization group (RG) approach to 4D SU(N ) lattice Yang–Mills theory [1, 2,
3, 4, 7], each blocking step b = 2 maps fine gauge configurations U to coarse configurations V = Qnl
1 (U ) via
a constrained minimizer U ∗ (V ) solving the Euler–Lagrange equations of the Wilson action SW (U ) subject to
ig0 ta(1)
Qnl
V0 and the
1 (U ) = V , with Lagrange multiplier λLag (U ). Writing the coarse fluctuation path as V (t) = e
induced constrained minimizer as U ∗ (V (t)) = eig0 u(t) U0 with u(0) = 0, u̇ = LU0 a(1) , and ü = δ 2 U ∗ (V0 )[a(1) , a(1) ],
the full second variation of the two-step small-field effective action
(1)

Seff,full,II (V ) =

1
(1)
∗
∗
SW (U ∗ (V )) + Γvar
1-loop,II (U (V )) + ∆fpol,sf (U (V ))
g02

(1)

at V0 decomposes via the exact second-order chain rule as
(1)

(1)

(1)

2
∗
Heff,full,II (V0 ) = Heff,II (U0 ) + L∗U0 ∇2u Γvar
1-loop,II (U0 )LU0 + LU0 ∇u ∆fpol,sf (U0 )LU0 + Rchain (V0 ),

1

(2)


(1)

Λ0
where Heff,II (U0 ) = D − B ∗ A−1 B is the classical Schur complement of the KII -shifted gauge Hessian HU
=
0 ,II
Λ0
HU0 + KII (U0 ) [12], and Rchain (V0 ) is the nonlinear constrained-minimizer curvature quadratic form
(1)

⟨a(1) , Rchain (V0 ) a(1) ⟩ := ∇u Γvar
1-loop,II (U0 )[ü] + ∇u ∆fpol,sf (U0 )[ü].

(3)

Our preceding paper [13] established unfrozen orthogonal tree-frame one-loop Hessians for the unshifted operator
(1)
Λ0
HU
, cluster-by-cluster Cauchy bounds for ∇2u ∆fpol,sf , and strictly finite-range K-shell PSD finite-range
(1)

decompositions (FRDs) [5] for the classical Schur complement Heff,II . However, Section 5.2 of [13] explicitly left
three structural gaps open:
(i) Minimizer curvature chain-rule remainder Rchain : bounding ü = δ 2 U ∗ (V0 )[a(1) , a(1) ] uniformly in the lattice
(1)
volume |Λ| and pairing it with single-block gradients of Γvar
1-loop,II and ∆fpol,sf .
Λ0
(ii) Unfrozen KII -shifted one-loop determinant: replacing HU
inside Γvar
1-loop by the full KII -shifted operator
Λ0
Λ0
HU,II = HU + KII (U ) with U -dependent Lagrange multiplier λLag (U ) = Qlin
1 (U )∇SW (U ).

(iii) Strictly finite-range quantum-corrected coarse FRD: removing all nonlocal inverses from the quantum
(1)
2
Hessian L∗U0 (∇2u Γvar
1-loop,II + ∇u ∆fpol,sf )LU0 so that the full quantum-corrected coarse covariance admits an
inversion-free, strictly finite-range PSD FRD.
The present paper closes all three gaps simultaneously on both 4D Z4 and D̃4 at m2 = 0, with explicit
zero-float 35-digit interval-certified constants across eight SU(2) and SU(3) curved-background regimes.

1.1

Conventions, Lie-Algebra Norms, and Exact Block-Graph Geometry

We retain the exact SU(N ) conventions of [10, 8, 11, 12, 9, 13]. Elements of su(N ) are represented as traceless
G
Hermitian N × N matrices with orthonormal basis {T a }da=1
(dG = N 2 − 1) satisfying tr(T a T b ) = 12 δab ,
√
inner product ⟨X, Y ⟩su(N ) = 2 tr(XY ), coordinate norm ∥X∥coord = (2 tr(X 2 ))1/2 = 2∥X∥F , and universal
commutator bound
√
√
√
∥[X, Y ]∥coord = 2∥XY − Y X∥F ≤ 2 2∥X∥op ∥Y ∥F ≤ 2∥X∥coord ∥Y ∥coord ,
(4)
valid for all N ≥ 2 since ∥X∥op ≤ ∥X∥F = √12 ∥X∥coord . For any M ∈ su(N ), the real antisymmetric adjoint
matrix (adiM )ab = 2 tr(T a i[M, T b ]) satisfies the exact Killing Hilbert–Schmidt identity and trace-norm bound
p
√
∥ adiM ∥2HS = trsu(N ) (ad∗iM adiM ) = N ∥M ∥2coord ,
∥ adiM ∥1 ≤ dG ∥ adiM ∥HS ≤ N N ∥M ∥coord . (5)
0
Link perturbations along a background U0 ∈ AΛ
θmax (maximal plaquette angle θmax on a finite torus Λ0 of b = 2
blocks B) are parameterized as Ue (t) = eig0 ue (t) U0,e with normalized
field ue ∈ su(N ) and link angle θe = g0 ue .
F
For any u = (ue )e∈E , we equip the block decomposition E = X∈B Eown (X) with the mixed ℓ1 (B; ℓ2 ) norm
P
P
∥u∥ℓ1 (B;ℓ2 ) := X∈B ∥uX ∥2 , where ∥uX ∥2 = ( e∈Eown (X) ∥ue ∥2coord )1/2 .
On Z4 , each b = 2 block X ∈ B ∼
= Z4 owns the 16 sites 2X + {0, 1}4 and nown = 64 directed links
4
Eown (X) = {(x, µ) : x ∈ 2X + {0, 1} , µ ∈ {0, 1, 2, 3}}; each coarse link block LX,µ ⊂ Eown (X) consists of 8
disjoint two-link paths (16 fine links) all rooted inside Eown (X). On D̃4 , the 12 positive roots r ∈ Φ+ carry Weylconjugate 16-site coset representatives Sr = gr (S0 ) of D4 /2D4 (each partitioned into 8 pairs {xp , xp + r} ⊂ Sr ),
4
so every directed fine link (x, r) has a unique owner block
F c(X) ∈ Z (in the simple-root basis of 2D4 ) with
x ∈ 2X +Sr , giving nown = 192 owned links Eown (X) = r∈Φ+ LX,r . Crucially, on both lattices every coarse link
lin
const
∗
block LX,r lies entirely inside Eown (X). Consequently, the linearized blocking operator
L Q1 (U ) = Q1 Ttree (U )
const
const ∗
lin
(with Q1 (Q1 ) = I), the fluctuation subspace V1 (U ) = ker Q1 (U ) =
X∈B V1,X (U ), its orthogonal
projection PV1 , and the second-fundamental-form operator KII (U ) are all strictly block-diagonal with respect to
B.
Direct lattice enumeration in certify ym242.py certifies the exact off-diagonal block-graph degree Dblk ,
Λ0
maximal L∞ coupling step smax of HU
, and exact single-block support ranks (rsc , rg ) for ∇X Γvar
1-loop,II :
0 ,II

Z4 : smax = 1,

Dblk = 20,

rsc = 80,

rg = 1344,

D̃4 : smax = 2,

Dblk = 86,

rsc = 320,

rg = 16704.

2

(6)


The single-step and two-step cell spectral floors and Perron–Frobenius bounds from [13] are recertified from
scratch in certify ym242.py (PFQ2 ≤ 4.982202, PFQ4 ≤ 28.839658, λVor ≥ 0.874467, PFVor ≤ 11.350330,
λS0 ≥ 0.832108, PFS0 ≤ 15.658393, λS (2) ≥ 0.269431, PFS (2) ≤ 130.771351), together with the Wilson plaquette
0
0
√
√
weight (cW , mpl , npl ) = (2, 4, 6) on Z4 and (3 2, 3, 8) on D̃4 , Lagrange multiplier bound µLag = 24 N sin θmax
√
(1)
(1)
sc
sc
(Z4 ) and 48 2N sin θmax (D̃4 ), and tree-frame combinatorics (Stree
, Sskew
, Stree , Sskew ) = (20, 12, 61, 36) (Z4 )
and (3, 1, 34, 11) (D̃4 ). The eight certified regimes in Tables 1–3 use the exact Bochner–Weitzenböck splitting
parameters (c, ε) of [13]: on Z4 (ε = 0), c = 0.99 (Rows 1–2), 0.98 (Row 3), 0.97 (Row 4), 0.96 (Row 5); on D̃4 ,
(c, ε) = (0.99, 0.04) (Rows 6–7) and (0.985, 0.06) (Row 8). For self-containedness, we also recall the√closed-form
unfrozen one-loop constants from [13,
with scalar coupling weight csc = 1 (Z4 ) or (3 2)−1 (D̃4 ),
√ Theorem 2.3]:
4
Λ
ghost bounds Λub,gh = 16 (Z ) or 8 2 (D̃4 ) and λsc,gh = 2 − 2PFQ2 sin θmax (Z4 ) or λVor − 2csc PFVor sin θmax
√
√
√
0
(D̃4 ), gauge upper bound ΛΛ
+ (12 + 6 2) sin θmax (Z4 )√or 44 2√+ 12√6 sin θmax (D̃4 ), and frozen-frame
ub = 16 √
constants (α1 , α2 ) = (8640, 194 + 4 2) (Z4 ) or (64952/3, 162 2 + 4/ 3 + 2/3) (D̃4 ), one has
var
B1,gh
=
var
Cgh
=

p

2c2sc + 2Λub,gh

var
B2,gh

λΛ
sc,gh

var
B2,g
= α2 + 4

+

var
B1,gh
2
(λΛ
sc,gh )

2
p
sc
Stree
,

p
var
sc
sc
sc + 2Λ
B2,gh
= 2csc + 4 2c2sc Stree
ub,gh (Sskew + 2Stree ),
q
2
√
(1)
var
0
α1 + 2ΛΛ
S
B1,g
=
,
tree
ub

,

(7)

q
(1)
(1) 
(1)
0
α1 Stree + 2ΛΛ
ub Sskew + 2Stree .

On D̃4 , every tree edge of the spanning tree inside Sr (Y ) either is incident to the block root 2Y or lies in
LY,r ⊂ Eown (Y ); hence any block Y whose W1 tree paths traverse an edge in Eown (X) either is already coupled
to X by a plaquette/vertex star or has root 2Y equal to an endpoint of Eown (X), yielding the exact support
count rg = 16704 in (6).
Throughout Section 2, the nonlinear blocking map Qnl
1 is differentiated in the background-transporterfixed blocking chart of [12, 9], where the U0 -tree gauge transporters τe (U0 ) are held fixed along the variation
(1)
V (t) = eig0 ta V0 and each two-link path product combines via the exact SU(N ) BCH law 1i ln(eig0 ũp,1 eig0 ũp,2 );
in Section 3, by contrast, the tree transporters τe (U (t)) vary fully with U (t) inside both W1 (U (t)) and λLag (U (t)).

2

Pillar 1: Combes–Thomas ℓ1 (B; ℓ2 ) Decay and Nonlinear Minimizer
Curvature δ 2 U ∗ (V )

Λ0
Lemma 2.1 (Combes–Thomas Block-Graph Decay and Exact 4D L∞ Shell Sum). Let A = HU
| satisfy
0 ,II V1
Λ,(1)

0
λ∞,II I ⪯ A ⪯ ΛΛ
ub,II I with block-graph parameters (smax , Dblk ) from (6). Set

γCT :=

Λ,(1)

1
smax

ln 1 +

!

λ∞,II

0
2Dblk ΛΛ
ub,II

q := e−γCT ∈ (0, 1),

(8)

16q
64q(1 + 4q + q 2 )
+
.
(1 − q)4
(1 − q)2

(9)

> 0,

and define the exact 4D L∞ shell sum
Σ4 (γCT ) :=

X

e−γCT ∥m∥∞ = 1 +

m∈Z4

Then every block (A−1 )XY : V1,Y → V1,X obeys ∥(A−1 )XY ∥op ≤

2
−γCT ∥c(X)−c(Y )∥∞
, and A−1 is bounded
Λ,(1) e
λ∞,II

on ℓ1 (B; ℓ2 ) uniformly in the torus volume |Λ|:
Λ
∥A−1 F ∥ℓ1 (B;ℓ2 ) ≤ CCT
∥F ∥ℓ1 (B;ℓ2 ) ,

Λ
CCT
:=

2
Λ,(1)
λ∞,II

Σ4 (γCT ).

(10)

Proof. Fix a reference block Y ∈ B and define the bounded weight ϕ(X) := γCT dist∞ (c(X), c(Y )) on the torus
block graph (using periodic L∞ distance, which is bounded above by the Z4 distance in the universal cover).
3


L
Since V1 = X∈B V1,X is an orthogonal block direct sum, the diagonal multiplication operator eϕ preserves V1 .
Let Aϕ := eϕ Ae−ϕ . For any ψ ∈ V1 ,
X

′
((Aϕ − A)ψ)X =
eϕ(X)−ϕ(X ) − 1 AXX ′ ψX ′ .
X ′ ̸=X
′

Whenever AXX ′ ̸= 0 with X ′ ̸= X, we have |ϕ(X) − ϕ(X ′ )| ≤ γCT smax , so |eϕ(X)−ϕ(X ) − 1| ≤ eγCT smax − 1.
0
Moreover, ∥AXX ′ ∥op ≤ ∥A∥op ≤ ΛΛ
ub,II ; by symmetry of fine-link adjacency and translation covariance of block
ownership, each block X has identical outgoing and incoming off-diagonal neighbor counts bounded by Dblk .
By Schur’s test [6],
 1 Λ,(1)
γCT smax
0
∥Aϕ − A∥op ≤ Dblk ΛΛ
− 1 = λ∞,II ,
ub,II e
2
Λ,(1)

Λ,(1)

by (8). Hence Re⟨ψ, Aϕ ψ⟩ ≥ ⟨ψ, Aψ⟩ − ∥Aϕ − A∥op ∥ψ∥22 ≥ 12 λ∞,II ∥ψ∥22 , so ∥A−1
ϕ ∥op ≤ 2/λ∞,II . Since
−1
−1
−ϕ(X)
ϕ(Y )
(A )XY = e
(Aϕ )XY e
and ϕ(Y ) = 0, taking operator norms yields
∥(A−1 )XY ∥op ≤

2

e−γCT dist∞ (c(X),c(Y )) .

Λ,(1)
λ∞,II

4
For the exact 4D shell sum, the number of lattice points m ∈ ZP
with ∥m∥∞ = r ≥ 1 is (2r + 1)4 − (2r −
∞
3
1)
+ 16r. Using the exact Eulerian generating functions r=1 r3 q r = q(1 + 4q + q 2 )/(1 − q)4 and
P∞= 64r
r
2
1
2
r=1 rq = q/(1 − q) gives (9). Finally, for any F ∈ ℓ (B; ℓ ),
X X
∥A−1 F ∥ℓ1 (B;ℓ2 ) ≤
∥(A−1 )XY ∥op ∥FY ∥2
4

X∈B Y ∈B

≤

2

X

Λ,(1)

λ∞,II Y ∈B

X

∥FY ∥2

Λ
e−γCT dist∞ (c(X),c(Y )) ≤ CCT
∥F ∥ℓ1 (B;ℓ2 ) ,

X∈B

since the torus sum over X is bounded above by the infinite-lattice sum (9).
Theorem 2.2 (Nonlinear Constrained-Minimizer Curvature δ 2 U ∗ (V ) and Volume-Uniform Chain-Rule Bounds).
(1)
Work in the background-transporter-fixed blocking chart along V (t) = eig0 ta V0 with U ∗ (V (t)) = eig0 u(t) U0 ,
(1)
(1),lin
restricted to coarse second-step fluctuations a(1) ∈ V1 (V0 ) := ker Q1
(V0 ) so that the harmonic lift u̇ =
(1)
(1)
(2)
LU0 a lies in the fine two-step fluctuation subspace V (U0 ) := V1 (U0 ) ⊕ Q∗1 (V1 (V0 )) = ker Qlin
2 (U0 ). Assume
(2)
the fine-lattice two-step coercivity floor certified from the Q4 /S0 cell bounds [12, 13]:
Λ,(2)

Λ0
HU
⪰ λ∞,II I > 0
0 ,II V (2) (U )
0

=⇒

(1)

Λ,(2)

Heff,II (U0 ) V (1) (V ) ⪰ λ∞,II I > 0.
1

0

(11)

Λ,(2)

0
Denote κlift := ΛΛ
ub,II /λ∞,II and define
√
√
cW m2pl npl
2
1 Λ0 √
2
Λ0
Λ
Λ
Λ
√
C∥ :=
κlift ,
Csrc := (Dblk + 1)Λub,II C∥ +
κlift + √ Λub,II κlift +
µLag κlift ,
8
3
2 2
2 2

(12)

Λ
Λ
Λ
Λ
and Ccurv,ℓ
1 := C∥ + CCT Csrc . Then:

(a) Volume-uniform ℓ1 (B; ℓ2 ) minimizer curvature:
Λ
(1) 2
∥ü∥ℓ1 (B;ℓ2 ) ≤ g0 Ccurv,ℓ
∥2 .
1 ∥a

√
(b) Volume-uniform chain-rule remainder: Letting GΛ
1-loop,∞ :=

var
3rsc B1,gh

λΛ
sc,gh

(13)
√
+

var
4rg B1,g,II
Λ,(1)

2λ∞,II

var
var
(with B1,gh
, B1,g,II
from

Theorem 3.2) and letting aC
∗ be the weighted KP (bC = 1) cluster bound at complex field strip radius ρ̃0 = 10
(Section 4), the second-variation chain-rule remainder (3) satisfies uniformly in |Λ|:
 (1) 2
Λ
Λ
⟨a(1) , Rchain (V0 ) a(1) ⟩ ≤ g02 Cchain,1-loop
+ g0 Cchain,pol
∥a ∥2 ,
(14)
Λ
where Cchain,1-loop
:=

√

Λ
Λ
N dG GΛ
1-loop,∞ Ccurv,ℓ1 and Cchain,pol :=

4

√

nown aC
Λ
∗
Ccurv,ℓ
1.
ρ̃0


(1)
Proof. Decompose ü = ü∥ + ü⊥ orthogonally into ü∥ = Q∗1 ξ¨ ∈ Ran(Q∗1 ) and ü⊥ ∈ V1 . Because a(1) ∈ V1 (V0 ),
its harmonic lift u̇ = LU0 a(1) = Q∗1 a(1) − A−1 Ba(1) lies in V (2) (U0 ). Applying the fine two-step coercivity (11)
(1)
0
directly on u̇ ∈ V (2) (U0 ) (and noting Heff,II (U0 ) = D − B ∗ A−1 B ⪯ D ⪯ ΛΛ
ub,II I) gives

∥u̇∥22 ≤

1
Λ,(2)
λ∞,II

Λ0
⟨LU0 a(1) , HU
L a(1) ⟩ =
0 ,II U0

1
Λ,(2)
λ∞,II

(1)

⟨a(1) , Heff,II (U0 )a(1) ⟩ ≤ κlift ∥a(1) ∥22 .
(1)

(In particular, since ∥a(1) ∥22 = ∥Q∗1 a(1) ∥22 ≤ ∥u̇∥22 , (11) also implies the coarse Schur floor Heff,II (U0 )|V (1) ⪰
1

Λ,(2)

λ∞,II I.)
(1)

ig0 u(t)
Step 1: Parallel component ü∥ . Differentiating the nonlinear constraint Qnl
U0 ) = eig0 ta V0 twice at
1 (e
1
i 2
ig0 X ig0 Y
3
t = 0 using i ln(e
e
) = g0 (X + Y ) + 2 g0 [X, Y ] + O(g0 ) on each of the 8 two-link paths p ∈ LX,r gives
ig0 P8
2
2
¨
˙
˙
ξX,r = − 4
p=1 [ũp,1 , ũp,2 ]. By (4) and 2ab ≤ a + b ,

√
∥ξ¨X,r ∥coord ≤

√
8
X
2 X
2
g0
g0
∥u̇e ∥2coord .
∥u̇p,1 ∥coord ∥u̇p,2 ∥coord ≤
4
8
p=1
e∈LX,r

Since Q∗1 is strictly block-diagonal across B and isometric on each coarse link (LX,r ⊂ Eown (X)), summing over
(X, r) yields
√
XX
2
¨
∥ü∥ ∥ℓ1 (B;ℓ2 ) ≤
∥ξX,r ∥coord ≤
g0 ∥u̇∥22 ≤ g0 C∥Λ ∥a(1) ∥22 .
8
r
X∈B

Step 2: Perpendicular component ü⊥ . The constrained Euler–Lagrange equation is G(u(t), λ(t)) :=
ig0 u(t)
PV1 ∇u SW (eig0 u(t) U0 ) − (Du Qnl
U0 ))∗ λ(t) = 0. Differentiating once at t = 0 yields Au̇⊥ + B u̇∥ = 0
1 (e
∗
(since PV1 Q1 = 0) and the exact first-variation Schur envelope identity
(1)

Λ0
∗ −1
λ̇ = Qlin
B)a(1) = Heff,II (U0 )a(1) ,
1 HU0 ,II u̇ = (D − B A

(1)
0
∥λ̇∥2 ≤ ΛΛ
∥2 .
ub,II ∥a

2
Differentiating G(u(t), λ(t)) = 0 twice at t = 0 (noting PV1 Q∗1 λ̈ = 0 and Dλλ
G = 0) gives

Aü⊥ = −B ü∥ − g0 F3W + F3λ + F3Q ,

(15)

where F3W = PV1 D3 SW (U0 )[u̇, u̇], F3λ = 2PV1 K̃II (λ̇)u̇ (up to sign convention), and F3Q = −PV1 Du3 ⟨λ0 , Qnl
1 ⟩[u̇, u̇].
We bound each source term in ℓ1 (B; ℓ2 ) using block-diagonality of PV1 (∥PV1 ,X ∥op ≤ 1):
Λ0
 Off-diagonal lift term B ü∥ : Since B = PV1 HU
Q∗1 couples each block X to at most Dblk + 1 blocks (itself
0 ,II
Λ0
Λ
(1) 2
0
plus Dblk neighbors) with block norm ≤ ΛΛ
∥2 .
ub,II , ∥B ü∥ ∥ℓ1 (B;ℓ2 ) ≤ (Dblk + 1)Λub,II g0 C∥ ∥a

 Wilson cubic term F3W : For each plaquette p of length mpl , the third derivative of Sp = cW Re tr(I − Up )
cW m2

satisfies |D3 Sp [u̇, u̇, w]| ≤ 2√2pl ∥u̇p ∥22 ∥w∥∞ (verified live on SU(3) in test 4), whence by ℓ1 –ℓ∞ duality
P
cW m2pl
3
2
W
√
e∈p ∥(D Sp [u̇, u̇])e ∥coord ≤ 2 2 ∥u̇p ∥2 . Summing over all plaquettes (npl per link) yields ∥F3 ∥ℓ1 (B;ℓ2 ) ≤
cW m2 npl
cW m2pl npl
√
∥u̇∥22 ≤ 2√pl2 κlift ∥a(1) ∥22 .
2 2

 Lagrange-variation term F3λ : On each coarse link block LX,r , (K̃II (λ̇)u̇)p,1 = 8i [ũ˙ p,2 , λ̇X,r ] and (K̃II (λ̇)u̇)p,2 =
√
2 2
i
1
˙
√
8 [λ̇X,r , ũp,1 ]. By (4), ∥2(K̃II (λ̇)u̇)X,r ∥2 ≤
8 ∥λ̇X,r ∥coord ∥u̇LX,r ∥2 = 2 2 ∥λ̇X,r ∥coord ∥u̇LX,r ∥2 . Applying
√
1
1
Cauchy–Schwarz over all (X, r) gives ∥F3λ ∥ℓ1 (B;ℓ2 ) ≤ 2√
∥λ̇∥2 ∥u̇∥2 ≤ 2√
ΛΛ0
κlift ∥a(1) ∥22 .
2
2 ub,II
1
1
 BCH cubic term F3Q : Differentiating g3 (X, Y ) = − 12
[X, [X, Y ]]+ 12
[Y, [X, Y ]] in 14 ⟨λ0,X,r , g3 (ũp,1 , ũp,2 )⟩su(N )
and applying ∥[A, [B, C]]∥F ≤ 2∥A∥coord ∥B∥coord ∥C∥F to all six polarized commutators yields
2
X


1
∥(D3 Qpair [u̇, u̇])p,j ∥coord ≤ √ ∥λ0,X,r ∥F ∥u̇p,1 ∥2coord + ∥u̇p,2 ∥2coord
2 2
j=1
√

2
≤
µLag ∥u̇p,1 ∥2coord + ∥u̇p,2 ∥2coord
3
5


Λ
Table 1: Certified Combes–Thomas decay rates γCT , ℓ1 (B; ℓ2 ) resolvent norms CCT
, nonlinear constrainedΛ
Λ
Λ
minimizer curvature constants Ccurv,ℓ
,
and
chain-rule
constants
C
and
C
1
chain,1-loop
chain,pol (Theorem 2.2;
zero-float 35-digit interval arithmetic).

Row

Regime

γCT (lb)

Λ
CCT
(ub)

Λ
Ccurv,ℓ
1 (ub)

Λ
Cchain,1-loop
(ub)

Λ
Cchain,pol
(ub)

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

2.989 × 10−3
2.985 × 10−3
2.852 × 10−3
2.721 × 10−3
2.643 × 10−3

4.998 × 1012
5.037 × 1012
6.303 × 1012
7.948 × 1012
9.181 × 1012

2.407 × 1016
2.441 × 1016
4.872 × 1016
1.465 × 1017
5.282 × 1017

4.619 × 1020
9.381 × 1020
1.949 × 1021
6.103 × 1021
2.258 × 1022

6.417 × 1012
6.509 × 1012
1.300 × 1013
3.906 × 1013
1.409 × 1014

6
7
8

D̃4 , θmax ≤ 0.0005, SU(2)
D̃4 , θmax ≤ 0.0005, SU(3)
D̃4 , θmax ≤ 0.0010, SU(3)

3.570 × 10−5
3.561 × 10−5
3.325 × 10−5

6.177 × 1020
6.256 × 1020
8.820 × 1020

2.018 × 1026
2.063 × 1026
4.208 × 1026

7.621 × 1031
1.562 × 1032
3.412 × 1032

9.317 × 1022
9.525 × 1022
1.944 × 1023

1
<
(since 2√
2

√

Q
2
1
2
3 ). Summing over all pairs gives ∥F3 ∥ℓ (B;ℓ ) ≤

√

2
(1) 2
∥2 .
3 µLag κlift ∥a

Λ
Λ
Applying Lemma 2.1 to (15) gives ∥ü⊥ ∥ℓ1 (B;ℓ2 ) ≤ g0 CCT
Csrc
∥a(1) ∥22 , and adding ∥ü∥ ∥ℓ1 (B;ℓ2 ) proves (13).
∞ 1
Step 3: Single-block gradients and ℓ –ℓ pairing. Let wX be a unit-norm direction (∥wX ∥2 = 1) supported
solely in Eown (X). For the ghost term − ln det Agh (U ), the derivative

∗
′
′
A′gh (0)[wX ] = Wsc
Hgh
(0)[wX ] + [Ksc
(0)[wX ], Hgh (0)] Wsc
′
′
has both Hgh
(0)[wX ] and the block-diagonal tree-frame generator Ksc
(0)[wX ] supported inside at most rsc scalar
′
′
′
sites, so by commutator rank subadditivity rank(Agh (0)[wX ]) ≤ rank(Hgh
) + 2 rank(Ksc
) ≤ 3rsc dG . Similarly,
1
for the KII -shifted gauge term 2 ln det Ag,II (U ),

′
A′g,II (0)[wX ] = W1∗ HU
(0)[wX ] + [K1′ (0)[wX ], HU0 ] W1 + W1 (0)∗ K̃II (λ′ (0)[wX ])W1 (0)

has all three operators supported on at most rg fine links (since λ′ (0)[wX ] is supported only on blocks coupled
to Eown (X) by ∇2 SW or W1 tree paths), giving rank(A′g,II (0)[wX ]) ≤ 4rg dG . Applying | tr(M −1 M ′ )| ≤
p
∥M −1 ∥op rank(M ′ )∥M ′ ∥HS with the Theorem 3.2 bounds
q
q
var ,
var
∥A′gh (0)[wX ]∥HS ≤ g0 N B1,gh
∥A′g,II (0)[wX ]∥HS ≤ g0 N B1,g,II
yields
sup ∥∇u,X Γvar
1-loop,II (U0 )∥2 ≤ g0

X∈B

p

N dG GΛ
1-loop,∞ .

(1)

For the polymer free energy ∆fpol,sf , varying any single link e ∈ Eown (X) along Ue (ζ) = eig0 ζ ŵe U0,e (∥ŵe ∥coord =
1) stays analytic on |ζ| ≤ ρ̃0 , with the sum over clusters touching e (a subset of clusters touching block
(1)
C
X) bounded by aC
∗ . By the first-order Cauchy integral formula, ∥∂ue ∆fpol,sf (U0 )∥coord ≤ a∗ /ρ̃0 , whence
√
(1)
∞
2
∥∇u,X ∆fpol,sf (U0 )∥2 ≤ nown aC
∗ /ρ̃0 . Pairing these ℓ (B; ℓ ) bounds with (13) yields (14).

3

Pillar 2: KII -Shifted Unfrozen One-Loop Determinant Hessians

We now remove the omission of KII (U ) from the unfrozen one-loop determinant Γvar
1-loop (U ) of [13]. Along
(0)

any smooth background path U (t) = eig0 ta U0 (a(0) ∈ ℓ2 (E; su(N ))), let W1 (t) = Ttree (t)W1 (0) be the
const
orthogonal tree-transporter frame for V1 (U (t)) = ker Qlin
), and
1 (U (t)) (W1 (0) constant isometric onto ker Q1
lin
const
∗
let λ(t) := λLag (U (t)) = Q1 (U (t))∇SW (U (t)) = Q1 Ttree (t) ∇SW (U (t)).
Lemma 3.1 (Exact Implicit Lagrange-Multiplier Derivatives and K̃II Schatten Bounds). Define
√ q
√
q
cW m2pl npl
1
2
2
(1)
(1)
(1)
(1) 
Λ0
Λ0
Λ
Λ
√
L1 := Λub + µLag Stree ,
L2 :=
+
Stree Λub +
µLag Sskew + 2Stree .
2
2
16
8 2
Then:
6

(16)


(a) In the orthogonal tree frame W1 (t) = Ttree (t)W1 (0), the KII -shift obeys the exact cancellation identity
W1 (t)∗ KII (U (t))W1 (t) = W1 (0)∗ K̃II (λ(t))W1 (0),
where K̃II (λ) is linear in λ, with 8 off-diagonal 2 × 2 blocks 81


(17)

0
adiλX,r 
per coarse link (X, r).
− adiλX,r
0

(b) The derivatives λ′ (0), λ′′ (0) satisfy the volume-uniform bounds
X
(0)
(0) 2
∥λ′ (0)∥2 ≤ g0 LΛ
∥2 ,
∥λ′′X,r (0)∥coord ≤ g02 LΛ
∥2 .
1 ∥a
2 ∥a

(18)

(X,r)

(c) Consequently, the derivatives of K̃II (λ(t)) satisfy the exact Killing identity and trace-norm bound
∥K̃II (λ′ (0))∥2HS =

√
2
(0) 2
∥K̃II (λ′′ (0))∥1 ≤ 2N N LΛ
∥2 .
2 g0 ∥a

N
N ′
∥λ (0)∥22 ≤ (LΛ
)2 g02 ∥a(0) ∥22 ,
4
4 1

(19)

iu
Proof. (a) In tree-transporter coordinates ũ = Ttree (t)∗ u, the quadratic BCH form of ⟨λ(t), Qnl
1 (e U (t))⟩ is
∗
∗
∗
⟨u, KII (U (t))u⟩ = ⟨Ttree (t) u, K̃II (λ(t))Ttree (t) u⟩, so KII (U (t)) = Ttree (t)K̃II (λ(t))Ttree (t) . Conjugating by
W1 (t) = Ttree (t)W1 (0) cancels Ttree (t)∗ Ttree (t) = I identically, proving (17).
√
(b) At U0 , each fine link gradient obeys ∥∇e SW (U0 )∥F ≤ 41 µLag , hence ∥∇e SW (U0 )∥coord ≤ 42 µLag .
Λ0
∗
0
Moreover, HU
= ∇2 SW (U0 ) + dU0 d∗U0 ⪯ ΛΛ
ub I with dU0 dU0 ⪰ 0, while any curvature-induced negative part
0
Λ0
2
2
0
of ∇ SW (U0 ) is bounded by O(sin θmax ) ≪ Λub , so ∥∇ SW (U0 )∥op ≤ ΛΛ
ub strictly. Without loss of generality
P
(1)
∗
conjugate to Ttree (0) = I, so (Ttree
)′ (0)e = g0 adiωe with e ∥ωe ∥2coord ≤ Stree ∥a(0) ∥22 . Since ∥Qconst
∥op = 1,
1
∗
∥λ′ (0)∥2 ≤ ∥Qconst
g0 ∇2 SW (U0 )a(0) ∥2 + ∥Qconst
(Ttree
)′ (0)∇SW (U0 )∥2
1
1
√ √
q
2· 2
(1)
(0)
0
µ
≤ g0 ΛΛ
∥a
∥
+
g
Stree ∥a(0) ∥2 ,
2
0
Lag
ub
4
′′
const
using (4), giving LΛ
averages 16 links in LX,r with weight 14 and {LX,r } partitions E,
1 . For λ (0), since Q1

X

∥λ′′X,r (0)∥coord ≤

(X,r)

1 X 2
∗
g0 ∥(D3 SW [a(0) , a(0) ])e ∥coord + 2g0 ∥(Ttree
)′ (0)e (∇2 SW a(0) )e ∥coord
4
e∈E

∗
+ ∥(Ttree
)′′ (0)e ∇e SW (U0 )∥coord .
cW m2 npl

cW m2 npl

√pl
The first term is bounded by 14 2√pl2 g02 ∥a(0) ∥22 =
g02 ∥a(0) ∥22 . The second term is bounded via (4)
8 2
q
√
(1)
(0) 2
0
and Cauchy–Schwarz by 2 4 2 g02 Stree ΛΛ
∥2 . For the third term, differentiating the ordered path product
ub ∥a
∗
τe (t) twice and using the Jacobi identity gives


X
∗
(Ttree
)′′ (0)e X = −g02 [ωe , [ωe , X]] +
[[ãfs , ãfr ], X] ,
1≤r<s≤|γe |

whose coordinate norm is bounded by 2g02 (∥ωe ∥2coord + r<s ∥ãfs ∥coord ∥ãfr ∥coord )∥X∥coord . Summing over e ∈ E
√
√
P P
(1)
(1)
with e 2 r<s ∥ãfs ∥∥ãfr ∥ ≤ Sskew ∥a(0) ∥22 , ∥X∥coord ≤ 42 µLag , and multiplying by 14 gives 162 µLag (Sskew +
(1)
2Stree )g02 ∥a(0) ∥22 , proving (18).
(c) Each coarse link block (X, r) contains 8 pairs of 2 × 2 off-diagonal blocks ± 81 adiλ′X,r , so by (5),
P

∥K̃II (λ′ (0))∥2HS =

X

8·2·

(X,r)

1
1 X
N
∥ adiλ′X,r (0) ∥2HS =
N ∥λ′X,r (0)∥2coord = ∥λ′ (0)∥22 .
64
4
4
(X,r)

Similarly, the singular values of 8 − ad0 iM 0
are two copies of 18 times those of adiM , so its trace norm per
√
coarse link (X, r) is 8 · 2 · 18 ∥ adiλ′′X,r (0) ∥1 ≤ 2N N ∥λ′′X,r (0)∥coord by (5). Summing over (X, r) and applying
(18) gives (19).

1


adiM

7


Λ,(1)

Table 2: Certified KII -shifted one-step spectral floor λ∞,II , implicit Lagrange-multiplier derivative constants
var,Λ
Λ
LΛ
1 , L2 (Lemma 3.1), and unfrozen KII -shifted one-loop determinant Hessian constant C1-loop,II (Theorem 3.2).
Regime

λ∞,II (lb)

Λ,(1)

LΛ
1 (ub)

LΛ
2 (ub)

var,Λ
C1-loop,II
(ub)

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

1.922793
1.920096
1.840824
1.762183
1.714392

16.307
16.366
16.732
17.097
17.280

106.51
106.73
108.11
109.50
110.19

25110.60
25181.38
26960.98
28957.54
30275.85

6
7
8

D̃4 , θmax ≤ 0.0005, SU(2)
D̃4 , θmax ≤ 0.0005, SU(3)
D̃4 , θmax ≤ 0.0010, SU(3)

0.764681
0.762774
0.712361

62.381
62.412
62.598

283.96
284.04
284.51

710641.72
714307.81
818427.17

Row

Theorem 3.2 (Volume-Uniform KII -Shifted Unfrozen One-Loop Determinant Hessian). Let Γvar
1-loop,II (U ) :=
Λ0
1
var
var
var
var
var
− ln detker Qlin
MFP (U, 0) + 2 ln detker Qlin
HU,II . Let (B1,gh , B2,gh , Cgh ) and (B1,g , B2,g ) be the unfrozen
sc (U )
1 (U )
tree-frame Schatten constants of [13, Theorem 2.3], and define
var
B1,g,II
:=

q

2
var + 1 LΛ
B1,g
,
2 1

√
var
var
B2,g,II
:= B2,g
+ 2 N LΛ
2,

var,Λ
var
C1-loop,II
:= Cgh
+

var
B2,g,II

var
B1,g,II

2λ∞,II

2(λ∞,II )2

+
Λ,(1)

Λ,(1)

. (20)

Then for every a(0) ∈ ℓ2 (E; su(N )), uniformly in the torus volume |Λ|,
(0)
d2
var,Λ
Γvar
(eig0 ta U0 ) ≤ g02 N C1-loop,II
∥a(0) ∥22 .
dt2 t=0 1-loop,II

(21)

Λ0
∗
Proof. Write Ag,II (t) = W1 (t)∗ HU
(t),II W1 (t) = Ag (t) + W1 (0) K̃II (λ(t))W1 (0) via Lemma 3.1(a). Since W1 (0)
∗
is an isometry, ∥W1 (0) XW1 (0)∥p ≤ ∥X∥p for p ∈ {1, 2}. Combining the unshifted bounds ∥A′g (0)∥HS ≤
p
var ∥a(0) ∥ and ∥A′′ (0)∥ ≤ g 2 N B var ∥a(0) ∥2 [13, Theorem 2.3] with Lemma 3.1(c) by the triangle
g0 N B1,g
1
2
g
0
2,g
2
inequality gives
q
var
var ∥a(0) ∥ ,
∥A′′g,II (0)∥1 ≤ g02 N B2,g,II
∥a(0) ∥22 .
∥A′g,II (0)∥HS ≤ g0 N B1,g,II
2
Λ,(1)

Using (ln det A)′′ = tr(A−1 A′′ ) − tr(A−1 A′ A−1 A′ ), | tr(A−1 A′′ )| ≤ (λ∞,II )−1 ∥A′′ ∥1 , and | tr(A−1 A′ A−1 A′ )| ≤
Λ,(1)

Λ,(1)

var
(λ∞,II )−2 ∥A′ ∥2HS for Ag,II (0) ⪰ λ∞,II I together with the unchanged ghost bound Cgh
yields (21).

4

Pillar 3: Strictly Finite-Range L-Shell Quantum-Corrected Coarse
PSD FRDs

The exact quantum coarse Hessian (2) contains three sources of infinite range: the exact harmonic lift
LU0 = Q∗1 − A−1 B, the exact inverses Agh (0)−1 and Ag,II (0)−1 inside ∇2u Γvar
1-loop,II (U0 ), and arbitrarily large
(1)

polymer clusters Γ inside ∇2u ∆fpol,sf (U0 ). We replace all three by explicitly matrix-inversion-free finite-shell
operators:
−1
0
(1) K-shell harmonic lift and classical Schur operator: With RA := I − (ΛΛ
A (0 ⪯ RA ⪯ qA I, qA :=
ub,II )
P
Λ,(1)
(K)
(1),K
K−1
Λ0
Λ0
(K),−1
−1
s
∗
(K),−1
1 − λ∞,II /Λub,II ), set A
:= (Λub,II )
B, and Heff,FR (U0 ) :=
s=0 RA , LU0 := Q1 − A
D − B ∗ A(K),−1 B [13, Theorem 4.2].

8


(2) L-shell one-loop determinant Hessian: For M0 ∈ {Agh (0), Ag,II (0)} with λmin I ⪯ M0 ⪯ Λub I, RM :=
PL−1 s
(L),−1
I − Λ−1
:= Λ−1
s=0 RM , define the strictly finite-range quadratic form
ub M0 , and M0
ub
h

(L),−1
(L),−1
(L),−1
(L),K
⟨a(1) , Q1-loop,II (U0 ) a(1) ⟩ := 12 tr Ag,II A′′g,II − Ag,II A′g,II Ag,II A′g,II
i
(22)
(L),−1 ′′
(L),−1 ′
(L),−1 ′ 
− tr Agh
Agh − Agh
Agh Agh
Agh (0) (K) (1) .
a

=LU

0

a

(3) RC -shell polymer Hessian: Equip the complex-strip Kotecký–Preiss condition [14, 13] with spatial cluster
C
decay weight bC = 1 per polymer vertex (e(a∗ +1)|C| in the KP prefactor, with certified cap aC
∗ ≤ 1/3000 at
fine
C
2
ρ̃0 = 10),
giving
fine
polymer
Hessian
norm
C
=
2a
/ρ̃
and
total-size-R
cluster
truncation
(where
C
∗
0
pol
P
|Γ| := C∈Γ |C| is the total number of polymer vertices in Γ)


X
Y
(R ),K
(K)
(K)
QpolC (U0 ) := (LU0 )∗ ∇2u −
ΦT (Γ)
K(C; U )
LU0 .
(23)
U0

C∈Γ

Γ: |Γ|≤RC

The resulting strictly finite-range quantum-corrected coarse operator is
(1),K,L,R

(1),K

(L),K

(R ),K

Heff,FR,q C (U0 ) := Heff,FR (U0 ) + Q1-loop,II (U0 ) + QpolC

(U0 ).

(24)

Lemma 4.1 (L-Shell One-Loop Truncation, Lift-Replacement, and Weighted KP Tail Errors). Assume the
(1)
fine two-step coercivity (11) and restrict coarse fluctuations to a(1) ∈ V1 (V0 ). Let qgh := 1 − λΛ
sc,gh /Λub,gh and
var,Λ
fine
2
coarse
fine
coarse
fine
q1-loop := max(qgh , qA ). Set Q1-loop := g0 N C1-loop,II , Q1-loop := Q1-loop κlift , and Cpol := Cpol κlift . Then:
(1)

(K)

(a) Monotonicity and lift-replacement error: On V1 (V0 ), the K-shell lift obeys ∥LU0 ∥op ≤ ∥LU0 ∥op ≤
and
q
(K)
Λ,(1)
K
0
∥LU0 − LU0 ∥op ≤ qA
ΛΛ
ub,II /λ∞,II .

√

κlift

Consequently, for any symmetric operator Q with ∥Q∥op ≤ MQ ,
0
ΛΛ
ub,II
(K) ∗
(K)
K
∗
LU0 QLU0 − (LU0 ) QLU0 op,V (1) ≤ 2MQ qA q
.
1
Λ,(1) Λ,(2)
λ∞,II λ∞,II

(25)

(b) L-shell one-loop inverse truncation: For any SPD M0 with λmin I ⪯ M0 ⪯ Λub I and qM = 1 − λmin /Λub ,
L
qM
∥M ′′ ∥1 ,
λmin
2q L
(L),−1
(L),−1
tr(M0−1 M ′ M0−1 M ′ ) − tr(M0
M ′ M0
M ′ ) ≤ 2M ∥M ′ ∥2HS .
λmin
(L),−1

tr (M0−1 − M0

)M ′′


≤

(26)

Applying (26) to both ghost and KII -shifted gauge sectors gives
(L),K

(K)

(K)

Q1-loop,II (U0 ) − (LU0 )∗ ∇2u Γvar
1-loop,II (U0 )LU0

(1)

op,V1

L
≤ 2q1-loop
Qcoarse
1-loop .

(27)

(c) RC -shell polymer cluster tail: Under the weighted KP condition with bC = 1, every omitted cluster Γ with
|Γ| > RC satisfies the exact integer inequality |Γ| ≥ RC + 1, yielding
(R ),K

QpolC

(K)

(1)

(K)

(U0 ) − (LU0 )∗ ∇2u ∆fpol,sf (U0 )LU0

(1)

op,V1

coarse
≤ e−(RC +1) Cpol
.

(28)

Proof. (a) Since Ran(A(K),−1 ) ⊂ V1 ⊥ Ran(Q∗1 ) and 0 ⪯ A(K),−1 ⪯ A−1 commute, (A(K),−1 )2 ⪯ (A−1 )2 , so for
(1)
every a ∈ V1 (V0 ) (using LU0 a ∈ V (2) (U0 ) and (11)),
(K)

∥LU0 a∥22 = ∥Q∗1 a∥22 + ∥A(K),−1 Ba∥22 ≤ ∥Q∗1 a∥22 + ∥A−1 Ba∥22 = ∥LU0 a∥22 ≤ κlift ∥a∥22 .
9


K −1
−1/2
0
Moreover, A−1 − A(K),−1 = RA
A , and B ∗ A−1 B ⪯ D ⪯ ΛΛ
B∥op ≤
ub,II I gives ∥A

∥(A

−1

−A

(K),−1

K
K
)B∥op ≤ ∥RA
∥op ∥A−1/2 ∥op ∥A−1/2 B∥op ≤ qA

q

q
0
ΛΛ
ub,II ; thus
Λ,(1)

0
ΛΛ
ub,II /λ∞,II .

Writing ⟨La, QLa⟩ − ⟨L(K) a, QL(K) a⟩ = ⟨(L − L(K) )a, Q(L + L(K) )a⟩ proves (25).
(L),−1
(L),−1
L
L
(b) Since 0 ⪯ M0−1 − M0
= RM
M0−1 ⪯ (qM
/λmin )I and 0 ⪯ M0−1 + M0
⪯ (2/λmin )I, the first
bound in (26) follows from | tr(XY )| ≤ ∥X∥op ∥Y ∥1 , and the second from the cyclicity identity
(L),−1

tr(M0−1 M ′ M0−1 M ′ ) − tr(M0
(L),−1

bounded by ∥M0−1 − M0

(L),−1

M ′ M0

(L),−1

∥op ∥M0−1 + M0

(L),−1

M ′ ) = tr (M0−1 − M0

(L),−1

)M ′ (M0−1 + M0


)M ′ ,

(K)

∥op ∥M ′ ∥2HS . Combining with Theorem 3.2 and ∥LU0 ∥2

(1)

op,V1

≤

κlift proves (27).
P
Q
(c) In the weighted KP estimate Γ∋X |ΦT (Γ) C∈Γ K(C)|ebC |Γ| ≤ aC
∗ with bC = 1 [14], restricting the sum
to clusters with |Γ| > RC (hence |Γ| ≥ RC + 1) extracts a uniform factor e−(RC +1) inside the cluster-by-cluster
second-order Cauchy bound of [13, Theorem 3.2], proving (28).
Theorem 4.2 (Strictly Finite-Range Quantum-Corrected Coarse PSD FRD and Complete Positivity). Fix
any regime in Tables 1–3 under the fine two-step coercivity (11), restricted to the coarse second-step fluctuation
(1)
(1),lin
subspace V1 (V0 ) = ker Q1
(V0 ) (with b = 4-block-diagonal orthogonal projector PV (1) ). Set target covariance
1

Λ
Λ
Λ
Λ
Λ
Λ
tolerance εtol = 10−3 and coupling 0 < g0 ≤ gfull,II
, where gfull,II
:= min(g1-loop,II
, gchain
, gKP,w
). Here gKP,w
Λ,(2)

Λ,(2)

1
coarse
Λ
Λ
certifies the weighted KP bound aC
≤ 81 λ∞,II ), g1-loop,II
enforces Qcoarse
∗ ≤ 1/3000 (Cpol
1-loop ≤ 4 λ∞,II , and gchain
is the exact positive root of

1
εtol 2 
Λ,(2)
Λ
Λ
g02 Cchain,1-loop
+ g0 Cchain,pol
= min λ∞,II , 0.90 ·
λ ,
8
4 q

λq :=

1 Λ,(2)
.
λ
2 ∞,II

Choose (K∗ , L∗ , RC,∗ ) as the minimal integers meeting the three 0.95 · (εtol /4)λ2q shell budgets in (25), (27),
and (28), and let dunit < ∞ denote the volume-independent L∞ (B) diameter of a single polymer unit in the
incompatibility graph (Dcov = 251 on Z4 , 1357 on D̃4 ). Then:
(a) Complete non-Gaussian two-step positivity: Both the exact full quantum Hessian (2) and its finite-range
(1)
truncation (24) are strictly positive definite on V1 (V0 ) uniformly in |Λ|:
(1)

Heff,full,II (V0 ) V (1) ⪰ λq I =
1

1 Λ,(2)
I > 0,
λ
2 ∞,II

(1),K ,L ,RC,∗

∗
∗
Heff,FR,q

(U0 ) V (1) ⪰ λq,tr I > 0,

(29)

1


Λ,(2)
L∗
coarse
−(RC,∗ +1) coarse
> 0.
+ 2q1-loop
Qcoarse
Cpol
where λq,tr := λ∞,II − Qcoarse
1-loop + e
1-loop + Cpol
(1),K ,L ,R

∗
∗
C,∗
(b) Strictly finite-range interaction and covariance approximation: Heff,FR,q
(U0 ) involves zero matrix
∞
inversions, has strictly finite L block interaction radius on B bounded by


Rint,∞ ≤ max (2K∗ + L∗ + 1)smax , 2K∗ smax + RC,∗ dunit
(30)

(where smax = 1 on Z4 and smax = 2 on D̃4 ; conjugating by the b = 4-block-diagonal projector PV (1) adds at
1
most the O(1) diameter of one b = 4 superblock), and approximates the full quantum coarse covariance on
(1)
V1 (V0 ) uniformly in |Λ| with certified error
(1)

Heff,full,II (V0 ) V (1)
1

−1

(1),K ,L ,RC,∗

∗
∗
− Heff,FR,q

(U0 ) V (1)

−1

1

op

≤ εcov,q ≤ 10−3 ,

(31)

where εcov,q := (δcl + δlift + δ1-loop + δpol + δchain )/(λq λq,tr ).
(1),K ,L ,RC,∗

∗
∗
(c) Genuine finite-range PSD FRD: Extending H̃q := PV (1) Heff,FR,q
1

(1),lin ∗

PV (1) + λq,tr (Q1
1

(1),lin

) Q1

to the

full coarse link space preserves strict finite range and satisfies λq,tr I ⪯ H̃q ⪯ M I with volume-uniform
10


Table 3: Certified finite-range shells (K∗ /L∗ /RC,∗ ), full quantum covariance error εcov,q ≤ 10−3 , complete
Λ,(2)
Λ
Λ
Λ
Λ
coupling threshold gfull,II
= min(g1-loop,II
, gchain
, gKP,w
), and retained quantum positivity floor 12 λ∞,II (TheΛ
Λ
Λ
−6
orem 4.2). In all 8 rows gfull,II = gchain ; component thresholds g1-loop,II ∈ [5.631 × 10 , 2.384 × 10−4 ] and
Λ
gKP,w
∈ [1.002 × 10−17 , 9.628 × 10−16 ] are recorded in artifacts/ym242 certified.json.
Row

Regime

K∗ /L∗ /RC,∗

εcov,q (ub)

Λ
gfull,II
(lb)

1 Λ,(2)
λ
(lb)
2 ∞,II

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

112/1/3
112/1/3
125/1/4
147/1/7
172/1/10

2.717 × 10−4
2.767 × 10−4
3.047 × 10−4
2.744 × 10−4
3.243 × 10−4

1.607 × 10−18
1.565 × 10−18
3.106 × 10−19
1.830 × 10−20
5.218 × 10−22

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

1380/1/6
1385/1/6
1548/1/7

3.236 × 10−4
3.263 × 10−4
3.413 × 10−4

2.495 × 10−29
2.395 × 10−29
5.613 × 10−30

0.101660
0.100707
0.069630

Λ,(2)

−1
0
spectral ceiling M := ΛΛ
H̃q ⪯ (1 − λq,tr /M )I, and the nonnegative
ub,II + λ∞,II . Consequently, 0 ⪯ I − M
P
(1)
−1
−1
j
−1
Neumann series H̃q = M
H̃q ) (projected onto V1 (V0 )) yields a strictly finite-range
j≥0 (I − M
−1 P
(1),K∗ ,L∗ ,RC,∗
(j)
(j)
|V (1)
PSD FRD Heff,FR,q
= j≥0 Cq with Cq ⪰ 0 and L∞ block range growing linearly in j
1
[10, 13].
(1)

(1)

Λ,(2)

Λ
coarse
Proof. (a) On V1 (V0 ), (11) gives Heff,II (U0 )|V (1) ⪰ λ∞,II I. By construction of gfull,II
, Qcoarse
+
1-loop + Cpol
1

Λ,(2)

Λ,(2)

(1)

Λ,(2)

Λ
Λ
(g02 Cchain,1-loop
+ g0 Cchain,pol
) ≤ ( 14 + 18 + 18 )λ∞,II = 12 λ∞,II , giving Heff,full,II (V0 )|V (1) ⪰ 21 λ∞,II I. For the
1

(1),K

(1)

Λ,(2)

(1)

truncated operator, Heff,FR∗ (U0 ) ⪰ Heff,II (U0 ) ⪰ λ∞,II I on V1
(L ),K

(R

∗
∗
norm bounds on Q1-loop,II
and QpolC,∗

),K∗

(since A(K∗ ),−1 ⪯ A−1 ), and subtracting the
(1),K ,L ,RC,∗

∗
∗
from Lemma 4.1(b)–(c) gives Heff,FR,q

(U )| (1) ⪰ λ

I.

0 V
q,tr
1
(1)
K∗
0
on V1 into the classical K∗ -shell error (δcl = ΛΛ
ub,II qA ),
fine
lift-replacement error (δlift from (25) with MQ = Qfine
1-loop + Cpol ), L∗ -shell one-loop error (δ1-loop from (27)),
Λ
Λ
RC,∗ -shell polymer tail (δpol from (28)), and chain-rule remainder (δchain = g02 Cchain,1-loop
+ g0 Cchain,pol
from
−1
−1
−1
−1
Theorem 2.2(b)), the resolvent identity H1 − H2 = H1 (H2 − H1 )H2 yields (31). For (30), each application
(K )
of A, B, D or M0 advances the L∞ block coordinate on B by at most smax , so LU0 ∗ = Q∗1 − A(K∗ ),−1 B has L∞
(1),K
(L ),−1
(L ),−1
radius ≤ K∗ smax , Heff,FR∗ has radius ≤ (K∗ + 1)smax , the L∗ -shell trace tr(M0 ∗
M ′ M0 ∗
M ′ ) couples
′
′
supports of M [wX ], M [wY ] (each of radius ≤ smax ) across at most (L∗ − 1)smax steps (giving kernel radius
(1),K∗ ,L∗ ,RC,∗
(1)
(b) Decomposing Heff,full,II − Heff,FR,q

≤ (L∗ + 1)smax and lifted radius ≤ (2K∗ + L∗ + 1)smax ), and every connected cluster Γ with |Γ| ≤ RC,∗ has
L∞ block diameter ≤ RC,∗ dunit (giving lifted radius ≤ 2K∗ smax + RC,∗ dunit ).
(RC,∗ ),K∗
(1),K
(L∗ ),K∗
Λ,(2)
0
(c) Since Heff,FR∗ ⪯ D ⪯ ΛΛ
are strictly bounded by λ∞,II
ub,II I and the norms of Q1-loop,II and Qpol
(1)

Λ,(2)

−1
0
on V1 , we have H̃q ⪯ M I with M = ΛΛ
H̃q ⪰ 0 is strictly finite-range, so every
ub,II + λ∞,II . Hence I − M
(j)

Neumann summand Cq := M −1 PV (1) (I − M −1 H̃q )j PV (1) is PSD and strictly finite-range.
1

1

Remark 4.3 (Role of L∗ = 1 in Table 3). Across all 8 certified regimes in Table 3, the coupling bottleneck
Λ
Λ
−31
gfull,II
= gchain
≤ 1.607 × 10−18 makes Qcoarse
≪ 14 εtol λ2q , so even the zero-hop scalar inverse
1-loop ≲ 10
(1),−1

M0
= Λ−1
ub I (L∗ = 1) already satisfies the L-shell budget in (27). In regimes with relaxed chain-rule constants
Λ
where g0 approaches g1-loop,II
, Lemma 4.1(b) automatically selects L∗ > 1 with the exact (2K∗ + L∗ + 1)smax
interaction radius of (30).

5

Verification Architecture and Candid Scope Boundaries

5.1

Three-Layer Verification Architecture

All quantitative bounds and combinatorial identities are independently audited by three machine-checked layers:
11


1 Λ,(2)
2 λ∞,II

log10 (constant)
Z4

1034

D̃4

Z4

0.24

Λ
Cchain,1-loop
Λ
Ccurv,ℓ
1
Λ
Cchain,pol

1028

εcov,q × 104
D̃4

10.0

εtol = 10−3
1 Λ,(2)
2 λ∞,II (left axis)
εcov,q (right axis)

0.18

7.5

1022

0.12

5.0

1016

0.06

2.5

1010

R1

R2

R3

R4 R5 R6
Regime Row

R7

0.00

R8

(a) Minimizer curvature and chain-rule bounds

R1

R2

R3

R4 R5 R6
Regime Row

R7

R8

0

(b) Retained quantum floor and covariance error

Figure 1: Certified 4D two-step quantum-corrected RG parameters across all 8 regimes (Tables 1–3; baseline
1010 in panel (a) and 0.00 in panel (b)). Panel (a) displays the volume-uniform nonlinear constrainedΛ
Λ
Λ
minimizer curvature Ccurv,ℓ
1 and chain-rule constants Cchain,1-loop , Cchain,pol , illustrating the sharper decay on
4
Z (smax = 1, Dblk = 20) than on D̃4 (smax = 2, Dblk = 86). Panel (b) shows the strictly positive retained
Λ,(2)
quantum floor 12 λ∞,II alongside the finite-range covariance error εcov,q , which remains below 3.5 × 10−4 against
the 10−3 target across all 8 regimes.
(1) Zero-float 35-digit interval certification (src/certify ym242.py): Executes with zero floating-point literals
and zero float() calls (enforced by AST inspection), computing all 24 rows of Tables 1–3 in 35-digit
mpmath.iv interval arithmetic with outward rounding, exact dyadic endpoint back-verification via mpi ,
exact rational Collatz–Wielandt Perron–Frobenius bounds, and exact interval Cholesky positivity checks.
Output is written to artifacts/ym242 certified.json.
(2) Independent 7-test verification suite (tests/test ym242.py): Passes 7/7 checks, covering (i) AST zero-float
audit, (ii) JSON schema and monotonicity across rows, (iii) exact validation of Σ4 (γ) against direct 4D lattice
sums and live Combes–Thomas exponential decay on 20-block SPD matrices, (iv) live SU(3) finite-difference
verification of the Wilson third-derivative bound, BCH third-derivative bound, and Schur envelope identity
(1)
′
λ̇ = Heff,II a(1) , (v) live SU(2)/SU(3)/SU(4) verification of the Killing identity ∥K̃II
(0)∥2HS = N4 ∥λ′ (0)∥22
√
and trace-norm bound ∥ adiM ∥1 ≤ N N ∥M ∥coord , (vi) live verification of the Lemma 4.1 L-shell inverse
truncation and lift-replacement bounds, and (vii) complete independent float64 recomputation of all 24
certified rows from first principles.
(3) Standalone zero-axiom Lean 4.36.0 combinatorial checks (lean/Core.lean): Verifies 5/5 standalone Nat
theorems using lean -DwarningAsError=true with zero axioms (#print axioms confirms empty axiom
lists):
 ym242 combes thomas block counts,
 ym242 lagrange sff pair identities,
 ym242 local gradient support counts,
 ym242 quantum frd budget identities,
 ym242 finite range shell identities.

5.2

Candid Scope Boundaries

To preserve complete mathematical precision, we record five explicit boundaries of the present results:
(1) Background-transporter-fixed chart in Pillar 1: Theorem 2.2 bounds δ 2 U ∗ (V ) in the background-transporterfixed blocking chart of [12, 9], where the U0 -tree transporters are held fixed during variation of Qnl
1 . Including
additional curvature terms from fully U -varying Karcher-mean transporters inside Qnl
1 itself remains open.
12


(1)

(2) Small-field-cutoff J = 1 polymer model: As in [13], the polymer free energy ∆fpol,sf is certified for the
single-shell (J = 1) small-field-cutoff interaction with fixed background λLag,0 inside the polymer vertices.
Extending analyticity to J → ∞ multi-shell polymers, propagating ∇U λLag (U ) inside polymer vertices,
and coupling to Balaban’s large-field R-operation [4] are not proved here.
Λ
Λ
(3) Bottleneck on gfull,II
: In Table 3, the coupling threshold gfull,II
is dominated by the linear-in-g0 polymer
Λ
chain-rule bound g0 Cchain,pol
(reflecting the large 4D Combes–Thomas sum Σ4 (γCT ) on D̃4 , where smax =
2, Dblk = 86). Sharper anisotropic or L2 -weighted Combes–Thomas estimates could substantially relax
Λ
gchain
.

(4) Lean 4 formalization scope: lean/Core.lean formalizes only the finite integer and combinatorial identities
listed in Section 5.1(3); it does not formalize SU(N ) Lie groups, Combes–Thomas resolvents, Schatten
norms, or Kotecký–Preiss cluster expansions.
(5) Two-step small-field RG scope: Our results control two RG steps (b = 2 → b = 4) on small-field curved
11N
var
backgrounds at m2 = 0. Extracting the one-loop running coupling β0 = 48π
2 from Γ1-loop,II , closing an
k
inductive k-step contraction (b = 2 ), and proving a nonperturbative continuum Yang–Mills mass gap
remain open.

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories. I. Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical
Physics, 98(1):17–51, 1985.
[3] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. Generation of
effective actions in a small field approximation and a coupling constant renormalization in four dimensions.
Communications in Mathematical Physics, 109(2):249–301, 1987.
[4] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for the R
operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[5] David C. Brydges, Giambattista Guadagni, and Pronob K. Mitter. Finite range decomposition of Gaussian
processes. Journal of Statistical Physics, 115(1–2):415–449, 2004.
[6] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for multiparticle
Schrödinger operators. Communications in Mathematical Physics, 34(4):251–270, 1973.
[7] Jonathan Dimock. The renormalization group according to Balaban – I. Small fields. Reviews in Mathematical Physics, 25(7):1330010, 2013.
[8] Lluı́s Eriksson. All-order off-block Faddeev–Popov ghost-loop resummation, exact nonlinear b = 2 Balaban
hard-blocking constraint Jacobians, and complete single-step Kotecký–Preiss convergence on 4D Z4 and
D̃4 . AI Research Repository (AIRR), 2026. ARR-2026-5S0KGFVZ8Y9KNSBW.
[9] Lluı́s Eriksson. Background-transporter Karcher-mean blocking tangent-frame positivity, volume-uniform
su(N ) one-loop determinant Hessian bounds, and quantum-corrected two-step (b = 2 → b = 4) curved positivity at m2 = 0 on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026. ARR-2026-2GRZJ9NWT191SSP5.
[10] Lluı́s Eriksson. Curved-background Bochner–Weitzenböck positivity and massless (m2 = 0) PSD finite-range
decompositions for 4D SU(n) lattice Yang–Mills on Z4 and D̃4 . AI Research Repository (AIRR), 2026.
ARR-2026-41X8V9C03D8C6D6W.
[11] Lluı́s Eriksson. Exact quantitative nonlinear hard-blocking slice reparameterization, full shifted-slice coupled
Kotecký–Preiss convergence, and infinite-range (J → ∞) Radon–Nikodym free-energy control at m2 = 0
on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026. ARR-2026-171AWD58C89ACBKZ.
13


[12] Lluı́s Eriksson. Exact second-fundamental-form Hessian absorption for constrained Balaban minimizers
(µLag > 0), coarse-link effective-action control, and iterated two-step (b = 2 → b = 4) curved nonAbelian Schur-complement positivity at m2 = 0 on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026.
ARR-2026-5XEZKW3EXP920987.
[13] Lluı́s Eriksson. Unfrozen U -varying blocking-subspace one-loop determinant Hessians via orthogonal tree
frames, volume-uniform cluster-by-cluster Cauchy polymer-Hessian bounds, and strictly finite-range K-shell
two-step (b = 2 → b = 4) coarse FRDs at m2 = 0 on 4D Z4 and D̃4 . AI Research Repository (AIRR), 2026.
ARR-2026-1BZRAYAYPT95FAFZ.
[14] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in
Mathematical Physics, 103(3):491–498, 1986.

14
