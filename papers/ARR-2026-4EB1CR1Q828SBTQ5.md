# Exact Gauge-Invariant Non-Abelian Curved-Background Bochner-Weitzenbock Dominance on 4D Z^4 and tilde-D4, Explicit PSD White-Noise Finite-Range Decomposition of the Hard-Blocking m^2=0 Balaban Covariance, and Coupled Finite-Range Kotecky-Preiss Convergence

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/](https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/ARR-2026-4EB1CR1Q828SBTQ5-v1.pdf](https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/ARR-2026-4EB1CR1Q828SBTQ5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4EB1CR1Q828SBTQ5` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Balaban renormalization group, curved non-Abelian background, D4 root lattice, Bochner-Weitzenbock dominance, finite-range decomposition, Kotecky-Preiss cluster expansion, constructive quantum field theory
- **AIRR-RATING-1.4 Screening:** 6.17/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264eb1cr1q828sbtq5.v1](https://n2t.net/ark:/77985/a1arr20264eb1cr1q828sbtq5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Gauge-Invariant Non-Abelian Curved-Background Bochner-Weitzenbock Dominance on 4D Z^4 and tilde-D4, Explicit PSD White-Noise Finite-Range Decomposition of the Hard-Blocking m^2=0 Balaban Covariance, and Coupled Finite-Range Kotecky-Preiss Convergence. AIRR.SCIENCE, ARR-2026-4EB1CR1Q828SBTQ5 (v1). https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/

```bibtex
@article{arr_2026_4eb1cr1q828sbtq5,
  author  = {Lluis Eriksson},
  title   = {{Exact Gauge-Invariant Non-Abelian Curved-Background Bochner-Weitzenbock Dominance on 4D Z^4 and tilde-D4, Explicit PSD White-Noise Finite-Range Decomposition of the Hard-Blocking m^2=0 Balaban Covariance, and Coupled Finite-Range Kotecky-Preiss Convergence}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4EB1CR1Q828SBTQ5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4EB1CR1Q828SBTQ5/},
}
```

## Abstract

Two core constructive bottlenecks remained open in single-step b=2 Balaban renormalization-group (RG) control of four-dimensional SU(N) lattice Yang-Mills theory at zero infrared mass (m^2=0) and infinite volume (|V|=infinity): (i) extending unconditional background-field gauge (BFG) fluctuation positivity from constant Abelian chromomagnetic backgrounds to arbitrary non-uniform, non-Abelian curved small-field backgrounds U = {U_e in SU(N)} with purely gauge-invariant curvature bounds; and (ii) promoting m^2=0 multi-block Kotecky-Preiss (KP) polymer convergence from the block-diagonal reference measure to off-block coupled covariances without differentiating the sharp small-field indicator chi_{R,X}. We resolve both problems via three constructive theorems backed by 24 outward-rounded rows across Tables 1-3 from a strict zero-float 35-digit interval certifier, a 7-test independent verification suite, and 5 zero-axiom Lean 4.36.0 Nat combinatorial checks. First (Theorem 2.1), we derive the exact channel-factorized non-Abelian m-gon second variation around any U_p in SU(N), prove the exact 4x4 unitary tridiagonalization of A_4 yielding a Schur-complement square Zeeman bound asymptotically (1+sqrt(2))x sharper than naive, prove exact 3-corner cancellation on Z^4 (||D_lag||_1 <= 6 sin theta_max) and 11-corner cancellation on tilde-D4 (||D_lag||_1 <= 56 sin theta_max), and certify unconditional |V|=infinity curved-background positivity purely via the gauge-invariant plaquette spectral angle theta_max <= 0.06 on Z^4 (+0.427128) and theta_max <= 0.010 on tilde-D4 (+0.192719) for all N >= 2 and all kappa in [10, infinity]. Second (Theorem 3.1), on the hard-blocking subspace H_0(U) = ker Q_Lambda(U), exact local sum-of-squares upper bounds Lambda_ub^Lambda yield an explicit positive-semidefinite White-Noise Finite-Range Decomposition (WN-FRD) C_Lambda(U; infinity) = sum_j (C_even^(j) + C_odd^(j)) with exact truncation identity C_{loc,J} = C_Lambda(I - K_tilde^{2J}) and quartic-exponential per-DOF KL divergence <= rho_tilde^{4J}/(4(1-rho_tilde^{2J})). Third (Theorem 4.1), Finner's generalized Holder inequality on the J=1 white-noise product space yields explicit m^2=0 multi-block KP convergence thresholds g_{KP,1}^Lambda(theta_max; N) > 0 on the off-block coupled measure dmu_{C_{loc,1}(U)} across SU(2), SU(3), and SU(4) on curved 4D Z^4 (q_1=23, D_{cov,1}=323) and curved 4D tilde-D4 (q_1=90, D_{cov,1}=1093).

## Full Text

AIRR.SCIENCE · ARR-2026-4EB1CR1Q828SBTQ5 v1 [Mathematical Physics] 6 Dec 2026

Exact Gauge-Invariant Non-Abelian
Curved-Background Bochner–Weitzenböck Dominance
on 4D Z4 and D̃4, Explicit PSD White-Noise
Finite-Range Decomposition of the Hard-Blocking
2
m = 0 Bałaban Covariance, and Coupled Finite-Range
Kotecký–Preiss Convergence
Lluís Eriksson∗
December 6, 2026

Abstract
Two core constructive bottlenecks remained open in single-step b = 2 Bałaban renormalizationgroup (RG) control of four-dimensional SU(N ) lattice Yang–Mills theory at zero infrared mass
(m2 = 0) and infinite volume (|V | = ∞): (i) extending unconditional background-field gauge
(BFG) fluctuation positivity from constant Abelian chromomagnetic backgrounds [8, 9] to
arbitrary non-uniform, non-Abelian curved small-field backgrounds U = {Ue ∈ SU(N )} with
purely gauge-invariant curvature bounds; and (ii) promoting m2 = 0 multi-block Kotecký–Preiss
(KP) polymer convergence from the block-diagonal reference measure dµCdiag [9] to off-block
coupled covariances without differentiating the sharp small-field indicator χR,X . We resolve both
problems via three constructive theorems, backed by 24 outward-rounded rows across Tables 1–3
from a strict zero-float 35-digit interval certifier, a 7-test independent verification suite (including
live curved SU(2) and SU(3) lattice checks), and 5 zero-axiom Lean 4.36.0 Nat combinatorial
checks. First (Theorem 2.1), we derive the exact channel-factorized non-Abelian m-gon second
variation around any Up ∈ SU(N ), prove the exact 4 × 4 tridiagonalization of A4 (yielding
a
√
√
Schur-complement square Zeeman bound asymptotically (1 + 2)× sharper than 1+2 2 sin θp ),
Z4
Z4
prove exact 3-corner cancellation in Dlag
(U ) (∥Dlag
(U )∥1 ≤ 6 sin θmax ) and 11-corner cancellation
D̃4
D̃4
in Dlag
(U ) (∥Dlag
(U )∥1 ≤ 56 sin θmax ), and certify unconditional infinite-volume (|V | = ∞, all
N ≥ 2, all κ ∈ [10, ∞]) curved-background positivity purely in terms of the gauge-invariant
4
plaquette spectral angle θmax = supp maxr | arg λr (Up )|: λZ∞ ≥ +0.427128 up to θmax ≤ 0.06 and
4
λD̃
∞ ≥ +0.192719 up to θmax ≤ 0.010 (Table 1), with zero translation invariance and zero IMS
error. Second (Theorem 3.1), on the hard-blocking subspace H0 (U ) = kerP
QΛ (U ) (κ = ∞), we
∗
construct an exact local sum-of-squares upper bound ΛΛ
I
−
H
(U
)
=
H
0
0
ub
α Aα (U ) Aα (U ) ⪰
0, yielding an explicit positive-semidefinite White-Noise Finite-Range Decomposition (WNP∞
(j)
(j)
FRD) CΛ (U ; ∞) =
j=0 (Ceven (U ) + Codd (U )) with exact truncation identity Cloc,J (U ) =
CΛ (U ; ∞)(I − K̃(U )2J ), exact relative spectral error ≤ ρ̃2J , and exact quartic-exponential perρ̃4J
DOF Kullback–Leibler divergence ≤ 4(1−
(Table 2). Third (Theorem 4.1), because every
ρ̃2J )
finite-range truncation aloc ∼ dµCloc,J (U ) is an exact finite-range linear functional of independent
local Gaussian white noises, Finner’s generalized Hölder inequality applies directly on the whitenoise product space with zero differentiation of χR,X , certifying explicit m2 = 0 multi-block KP
Λ
thresholds gKP,1
(θmax ; N ) > 0 on the off-block coupled measure dµCloc,1 (U ) across SU(2), SU(3),
and SU(4) on curved 4D Z4 (q1 = 23, Dcov,1 = 323) and curved 4D D̃4 (q1 = 90, Dcov,1 = 1093;
Table 3).

∗

Independent Researcher, Östersund, Sweden. Record ARR-2026-4EB1CR1Q828SBTQ5 (airr.science).

1


1

Introduction

In Bałaban’s constructive renormalization-group (RG) program for four-dimensional SU(N ) lattice
Yang–Mills theory [1, 2, 3, 7, 11], each b = 2 blocking step expands fluctuations Ue (a) = Ue eig0 ae
around a non-uniform, non-Abelian small-field background U = {Ue ∈ SU(N )} constrained by a
hard block-averaging map QΛ (U ) (κ = ∞). In companion works [8, 9], we established unconditional
infinite-volume (|V | = ∞) fluctuation positivity, κ-uniform coarse-block Combes–Thomas decay, and
m2 = 0 Kotecký–Preiss [12] polymer bounds around constant Abelian chromomagnetic backgrounds
on 4D Z4 and the unit-volume D4 root lattice D̃4 = 2−1/4 D4 [6].
Two major obstacles stood between those constant-background estimates and genuine curved
non-Abelian single-step control:
1. Curved non-Abelian backgrounds without translation invariance: In a realistic
RG trajectory, the background U is neither constant nor Abelian, nor does it admit a
Bloch momentum decomposition. Can covariant Bochner–Weitzenböck dominance certify
unconditional infinite-volume (|V | = ∞, all N ≥ 2, all κ ∈ [10, ∞]) fluctuation positivity on
both 4D Z4 and 4D D̃4 purely in terms of the gauge-invariant elementary plaquette spectral
angle θmax := supp maxr | arg λr (Up )|?
2. Coupled off-block covariances without differentiating χR,X : In [9], multi-block KP
convergence at m2 = 0 was proved on the block-diagonal reference measure dµCdiag . Direct
Brydges–Kennedy–Abdesselam–Rivasseau (BKAR) forest interpolation [5] on the full covariance CΛ (U ; ∞) would differentiate the sharp small-field indicator χR,X (or suffer Gevrey-s
factorial blowup on C ∞ bumps at unbounded tree vertex degree). Can one construct an
explicit, positive-semidefinite, zero-translation-invariance finite-range decomposition [4] of
CΛ (U ; ∞) whose finite-range truncations Cloc,J (U ) admit an exact independent white-noise
product-space representation, enabling coupled off-block multi-block KP convergence with
zero differentiation of χR,X ?
Scope. Theorems 2.1 and 3.1 hold unconditionally for every arbitrary non-uniform, non-Abelian
SU(N ) configuration U obeying supp θp ≤ θmax (without assuming classical equations of motion).
Theorem 4.1 certifies multi-block KP convergence at m2 = 0 for the Wilson non-Gaussian remainder
VX (a) around any Bałaban constrained small-field minimizer U = U∗ (V ) (where the first variation
vanishes identically on H0 (U ) = ker QΛ (U )) on the off-block coupled finite-range Gaussian measure
dµCloc,J (U ) at fixed finite J ≥ 1 (explicitly certified for J = 1 in Table 3), together with exact
exponential spectral and KL tail bounds comparing Cloc,J (U ) to CΛ (U ; ∞). Uniform-in-J (J = ∞)
full-covariance KP convergence, Haar exponential-coordinate and Faddeev–Popov gauge-fixing
Jacobians, and multi-step continuum limits remain open problems for subsequent RG work.

2

Curved-Background Non-Abelian Bochner–Weitzenböck Dominance

On Λ ∈ {Z4 , D̃4 }, let PΛ denote the set of elementary m-gon plaquettes (m = 4 squares on Z4 ,
√
4
4
cZnorm = 2; m = 3 canonical triangles on D̃4 , cD̃
= 3 2). Write each link fluctuation as ae =
norm
PdG
1 αβ
α
2
α β
α=1 ae,α T ∈ su(N ) (dG = N − 1) with Hermitian generators Tr(T T ) = 2 δ , so the Frobenius
P
d
1
G
norm satisfies ∥ae ∥2F = Tr(a2e ) = 2 α=1
a2e,α . Define the real coordinate inner product ⟨a, b⟩coord :=
P
P
2
dG
e,α ae,α be,α = 2
e Tr(ae be ) = 2⟨a, b⟩F on ℓ (E(Λ); R ). Around an arbitrary non-Abelian
background U = {Ue ∈ SU(N )}, parameterize fluctuations by right multiplication Ue (t) = Ue eitae .
∗ )ω(x) − ω(x + r) =:
Under an infinitesimal gauge transformation g(x) = eitω(x) , δax,r = Ad(Ux,r
(G(U )ω)x,r , so ax,r transforms covariantly at its right endpoint y = x + r. With fp (t) := Re Tr(IN −
(2),Λ

Up (t)), the quadratic Wilson action SW

Λ

(a) = cnorm
2

2

P

1
′′
Λ
p∈PΛ fp (0) =: 2 ⟨a, HW,phys (U )a⟩coord satisfies


√

4

D̃4
Z
HW,phys
(I) = 3 2 2 C ∗ C, and the physical BFG fluctuation operators are
(I) = C ∗ C and HW,phys
4

1
D̃4
D̃4
(U ) + √ G(U )G(U )∗ .
(U ) := HW,phys
HBFG,phys
3 2

4

Z
Z
HBFG,phys
(U ) := HW,phys
(U ) + G(U )G(U )∗ ,

For any W ∈ SU(N ), define its gauge-invariant spectral angle θ(W ) := max1≤r≤N | arg λr (W )|
in [0, π]. Then ∥W − IN ∥op = 2 sin(θ(W )/2) and, for θ(W ) ≤ π2 , ∥ Ad(W ) − Isu(N ) ∥op =
maxr,s |ei(ϕr −ϕs ) − 1| ≤ 2 sin θ(W ).
Theorem 2.1 (Non-Abelian m-Gon Schur Zeeman Bound, Exact Corner Cancellation, and
Curved-Background Positivity). Let U = {Ue ∈ SU(N )} (N ≥ 2) be any background gauge field on
Λ ∈ {Z4 , D̃4 } satisfying the gauge-invariant small-field condition supp∈PΛ θ(Up ) ≤ θmax < π2 .
1. Exact non-Abelian channel-factorized m-gon second variation and 4 × 4 tridiagonal
Schur Zeeman bound. Transporting the link fluctuations of an m-gon plaquette p along
its boundary prefix Pk to its base vertex yields isometric variables X1 , . . . , Xm ∈ su(N )
P
(Sp := m
k=1 Xk ) obeying
X
 1

1 ′′
1
fp (0) = Tr Sp2 Upsym +
Tr [Xj , Xk ] Upanti ,
2
2
2 1≤j<k≤m

(1)

where Upsym = 12 (Up + Up∗ ) and Upanti = 12 (Up − Up∗ ). For every c ∈ (0, 1), the 4 × 4 Hermitian
matrix A4 ((A4 )jk = −i for j < k, +i for j >√k) is unitarily tridiagonalized in the orthonormal
basis {v0 , u1 , u2 , u3 } with superdiagonals (+i 5, +i √25 , +i √15 ), yielding the exact 4 × 4 Schurcomplement bound
M4 (2θp ) :=

1
c
1
cos θp J4 + sin θp A4 ⪰ cos θp J4 − λZ,4 (2θp ; c) I4 ,
2
2
2
2

where λZ,4 (2θp ; c) := 12 ad +

(2)

(a2 /d)2 + 4b2 with d = 2(1 − c) cos θp , a2 = 54 sin2 θp , and
√
√
b = 12 sin θp (asymptotically (1 + 2)× sharper than 1+2 2 sin θp ; certified via 4 × 4 complex
interval Cholesky in Table 1, Rows 1–2). Channel-by-channel in the eigenbasis of Up , every
p


a2

square (m = 4) and triangle (m = 3, using the 3 × 3 Schur bound λZ,3 (2θt ; c) := 12 d33 +
q

√θt from [9]) obeys
(a23 /d3 )2 + 4b23 with d3 = 23 (1 − c) cos θt , a23 = 23 sin2 θt , b3 = sin
2 3


4

Z
HW,phys,p
(U ) ⪰ c cos θp Cp∗ Cp − 2λZ,4 (2θp ; c) 1p ,
√

3 2
D̃4
HW,phys,t (U ) ⪰
c cos θt Ct∗ Ct − 2λZ,3 (2θt ; c) 1t .
2

(3)

2. Exact 3-corner (Z4 ) and 11-corner (D̃4 ) covariant Bochner–Weitzenböck cancellation. Under right-endpoint alignment y = x + r, the same-polarization block of
C(U )∗ C(U ) + G(U )G(U )∗ on Z4 (resp. S(U )∗ S(U ) + G(U )G(U )∗ on D̃4 ) equals the covariant scalar Laplacian (G(U )∗ G(U )) ⊗ IdΛ identically. For every pair of distinct directions,
3 of 4 adjacent corners cancel identically in every non-Abelian background U , leaving exactly 3
nonzero cross-polarization blocks per link on Z4 and 11 (8 rhombi, 3 squares) on D̃4 , whence
4

Z
Dlag
(U ) 1 ≤ 6 sin θmax ,

D̃4
Dlag
(U ) 1 ≤ 56 sin θmax .

(4)

On D̃4 , exact topological triangle-filling across all 66 four-cycles and all 3 nontrivial D4∗ /D4
16-cell families in the canonical lex-sorted triangle basis Ccan gives Γ6 (U ) ≤ 9 + 3 sin θmax and
∥Rcan (U )∗ Rcan (U )∥op ≤ 2688 sin2 θmax .

3


3. Unconditional infinite-volume (|V | = ∞, all N ≥ 2, all κ ∈ [10, ∞]) curvedbackground positivity. Define PΛ (U ) = QΛ (U )∗ QΛ (U ) via right-endpoint parallel transport along the b = 2 lexicographic hypercube spanning tree Tcube on Z4 (15 tree edges,
17 non-tree edges with plaquette counts {1 : 11, 2 : 5, 3 : 1}, Perron–Frobenius ceiling
λmax (Wcube ) = 4.982204) and the 16-site Voronoi BFS spanning tree Tvor on D̃4 (15 tree edges,
47 non-tree edges with triangle counts {1 : 32, 2 : 12, 4 : 3}, λmax (Wvor ) = 11.350331, flat floor
λvor (0; 10) = 0.874467). Then uniformly for all |V | ≤ ∞, all N ≥ 2, and all κ ∈ [10, ∞] (on
Z4 , all κ ∈ [2, ∞]):
4

Z
HBFG,phys
(U ) + κPZ4 (U ) ⪰


c cos θmax 2 − (2λmax (Wcube ) + 6) sin θmax


− 12λZ,4 (2θmax ; c) I,
D̃4
(U ) + κPD̃4 (U ) ⪰
HBFG,phys

(5)

2λmax (Wvor ) + 56
√
sin θmax
3 2


√
2688(1 + ϵ)
√
−
sin2 θmax − 24 2 λZ,3 (2θmax ; c) I,
3 2ϵ

 

α λvor (0; 10) −

(6)

9c cos θmax
where α = (1+ϵ)(9+3
1 (using the exact D4 incidence count 32 · 3/12 = 8 triangles
sin θmax ) ≤
√
√
per link, giving 8 · 3 2 = 24 2). Evaluating (5)–(6) in 35-digit mpmath.iv certifies Table 1
4
Rows 3–8: unconditional curved positivity holds up to θmax ≤ 0.06 on Z4 (λZ∞ ≥ +0.427128)
4
and θmax ≤ 0.010 on D̃4 (λD̃
∞ ≥ +0.192719).

Proof. Part 1. Transporting each edge ek of p along the prefix Pk−1 = W1 (0) · · · Wk−1 (0) gives
Up (t) = eitX1 · · · eitXm Up with Xk = + Ad(Pk )aek for forward edges and Xk = − Ad(Pk−1 )aek for
P
P
backward edges. Differentiating twice gives fp′′ (0) = Re Tr[( k Xk2 + 2 j<k Xj Xk )Up ]. Writing
Xj Xk = 12 {Xj , Xk } + 12 [Xj , Xk ] and Up = Upsym + Upanti , Hermitian–skew-Hermitian cross-traces are
purely imaginary and drop under Re Tr, proving (1). In an eigenbasis of Up with eigenvalues eiϕr
P
ϕs
2
(|ϕr | ≤ θp , Upsym = diag(cos ϕr ), Upanti = i diag(sin ϕr )), Tr(Sp2 Upsym ) = r,s cos ϕr +cos
2 P |Sp,rs | ≥
P
P
cos θp r,s |Sp,rs |2 , while symmetrizing (r, s) ↔ (s, r) yields j<k Tr([Xj , Xk ]Upanti ) = 12 r,s (sin ϕr −
∗ A X
′′
sin ϕs )X:,rs
m :,rs . Since | sin ϕr − sin ϕs | ≤ 2 sin θp , every (r, s)-channel of fp (0) is bounded below
1 ′′
∗ M (2θ )X
by 2X:,rs
m
p
:,rs (so 2 fp (0) has factor 1).
For m = 4, setting v0 = 12 (1, 1, 1, 1)T , u1 = √120 (3, 1, −1, −3)T , u2 = 12 (1, −1, −1, 1)T , u3 =
√1 (1, −3, 3, −1)T gives an orthonormal basis of C4 in which U ∗ A4 U is strictly tridiagonal with
20
√
superdiagonals (i 5, i √25 , i √15 ) (note b21 + b22 = 45 + 15 = 1). Thus M4 (2θp ) − 2c cos θp J4 + λI4 is

unitarily equivalent to the 4 × 4 Hermitian tridiagonal matrix with diagonal (d + λ, λ, λ, λ) and
1
′2
2
2
off-diagonal moduli (a, b′1 , b′2 ) where b′2
1 + b2 = b = 4 sin θp . By Sylvester’s criterion (evaluating
Schur complements from top-left and bottom-right), this matrix is positive definite for λ > b′2
2

b′2

a
2
2
′2
′2
whenever (λ − d+λ
)(λ − λ2 ) ≥ b′2
1 . Choosing λ = λZ,4 (2θp ; c) so that λ(λ − a /d) = b = b1 + b2
gives λ > b > b′2 and

a2
λ−
d+λ

!

b′2
λ− 2
λ

!

− b′2
1

>

a2
λ−
d

!

b′2
λ− 2
λ

proving (2). Summing over channels (r, s) (using Tr(X 2 ) = 12
(2),Λ

!

P

− b′2
1 =

a2 b′2
2
> 0,
dλ

2
Λ
α xα ) and multiplying by cnorm /2

Λ
matches SW = 12 ⟨a, HW,phys
a⟩coord and proves (3).
Part 2. For any two distinct directions ra =
̸ rb (coordinate axes on Z4 , positive roots on
∗
D̃4 ), expanding the 4-cycle curl Sx;ra ,rb with (P1 , P2 , P3 ) = (Ux,ra , Ux,ra Ux+ra ,rb , P2 Ux+r
)
b ,ra
∗
against G(x,r),x = Ad(Ux,r ) and G(x,r),x+r = −I shows: (i) on same-polarization entries (x, ra ) ↔
(x ± rb , ra ), (S ∗ S + GG∗ ) matches (G∗ G) shifted to right-endpoint y = x + ra identically; (ii) on
cross-polarization corners (x + ra , rb ), (x − rb , rb ), and (x + ra − rb , rb ), the S ∗ S and GG∗ blocks
∗ )(I − Ad(U
cancel identically; and (iii) only (x, rb ) survives, with entry Ad(Ux,r
4-cycle )) Ad(Ux,rb ),
a

4


∗
where U4-cycle = Ux,ra Ux+ra ,rb Ux+r
U ∗ . By the elementary triangle inequality in the orthogonal
b ,ra x,rb
adjoint representation, any closed loop filled by m elementary plaquettes p1 , . . . , pm (expressed via
Q
±1 −1
van Kampen’s lemma as a product of conjugates m
k=1 gk Upk gk ) satisfies

Ad(Uloop ) − Isu(N ) op ≤

m
X

Ad(Upk ) − Isu(N ) op ≤ 2m sin θmax .

(7)

k=1
4

Z (U )∥ ≤ 3 · 2 sin θ
On Z4 , each link has 3 orthogonal directions (m = 1), giving ∥Dlag
1
max = 6 sin θmax .
On D̃4 , each positive root ra has 8 roots rb with ra ·rb = ±1 (rhombi, m = 2) and 3 roots with ra ·rb = 0
D̃4
(equatorial squares of a 16-cell, m = 4), giving ∥Dlag
(U )∥1 ≤ (8 · 2 + 3 · 4) · 2 sin θmax = 56 sin θmax ,
proving (4).
For Rcan (U ) = S(U ) − B0 (U )Ccan (U ) on D̃4 , anchoring every triangle at its lex-min vertex
and transporting its base vertex to the 4-cycle origin along a shortest D4 path ensures exact flat
cancellation (Rcan (I) = 0) and expresses every nonzero block as a zero-sum linear combination of
parallel transports. Exact rational enumeration across all 66 four-cycles gives block-Schur bounds
∥Rcan (U )∥row ≤ 14 · 2 sin θmax and ∥Rcan (U )∥col ≤ 48 · 2 sin θmax , whence ∥Rcan (U )∗ Rcan (U )∥op ≤
(28 · 96) sin2 θmax = 2688 sin2 θmax . Similarly, each row of Brhomb (U ) contains 2 orthogonal-matrix
entries ± Ad(Wk ) of operator norm 1 while each canonical triangle has 3 edges and thus appears
in 3 rhombus rows, giving ∥Brhomb (U )∥2op ≤ ∥Brhomb ∥row ∥Brhomb ∥col ≤ 2 · 3 = 6. Across all 3
(f )

nontrivial D4∗ /D4 16-cell families, the 6 × 6 Gram matrix G6 (U ) has exact diagonal I6dG and
flat off-diagonal 0, with exact off-diagonal block row-sum bound 12 · 2 sin θmax = sin θmax , yielding
(f )

∥B0 (U )∥2op ≤ 6 + 2f =0 ∥G6 (U )∥op ≤ 9 + 3 sin θmax .
Part 3. Dropping inter-cell links of −∆Λ
cov (U ) + κPΛ (U ) and applying the local unitary gauge
transformation ãY +z−r,r = Ad(WY (z))aY +z−r,r (at right endpoint y = Y +z) along the cell spanning
1
tree TΛ maps PΛ (U ) identically to 16
J16 ⊗ IdΛ dG , sets all 15 tree edges to Ũe = IN , and replaces each
non-tree edge (u, v) by its fundamental-cycle holonomy of muv elementary plaquettes. By (7), the off1
Λ (U ; κ)−M Λ (I; κ) satisfies ∥E ∥
diagonal perturbation E := Mcell
uv op ≤ 2muv sin θmax (scaled by 3√2
cell
P

on D̃4 ). For any block vector v = (vu ), |⟨v, Ev⟩| ≤ u,w Wuw ∥vu ∥F ∥vw ∥F ≤ λmax (W ) u ∥vu ∥2F , so
∥E∥op ≤ 2λmax (W ) sin θmax . Combining with the flat floors (2 on {0, 1}4 for all κ ≥ 2; λvor (0; 10) =
0.874467 on D̃4 for all κ ≥ 10) and 16 × 16 interval Cholesky on λmax (W )I16 − W proves (5)–(6)
and Table 1.
P

3

P

Explicit PSD White-Noise Finite-Range Decomposition (WNFRD) of the Hard-Blocking m2 = 0 Covariance

On the hard-blocking subspace H0 (U ) := ker QΛ (U ) (κ = ∞), let Π0 (U ) = X∈BΛ Π0,X (U ) be the
Λ
block-diagonal orthogonal projection onto H0 (U ), and let H0 (U ) := Π0 (U )HBFG,phys
(U )Π0 (U ) with
−1
covariance CΛ (U ; ∞) := H0 (U ) on H0 (U ). Because H0 (U ) is simultaneously strictly positive
and bounded with strictly local interactions—even in an arbitrary non-uniform curved background
U with zero translation invariance—it admits an exact, square-root-free, positive-semidefinite
White-Noise Finite-Range Decomposition (WN-FRD).
L

Theorem 3.1 (Local Sum-of-Squares Upper Bound, Explicit PSD WN-FRD, and Exact Quartic-Exponential KL Tail Decay). Let U satisfy Theorem 2.1 on Λ ∈ {Z4 , D̃4 } with certified floor
λΛ
∞ (θmax ) > 0.
1. Exact local sum-of-squares upper bound. Define the gauge-invariant uniform upper
bounds
√ 
√
√
4
4
ΛZub (θmax ) := 16 + 12 + 6 2 sin θmax ,
ΛD̃
(8)
ub (θmax ) := 44 2 + 12 6 sin θmax .

5


Table 1:
Certified Table 1 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym235_certified.json). Rows 1–2:
exact 4 × 4 tridiagonal Schur-complement square Zeeman
√
1+ 2
bound λZ,4 (2θp ; 0.80) vs. naive 2 sin θp and ratio. Rows 3–5: unconditional infinite-volume
(|V | = ∞, all N ≥ 2, all κ ∈ [2, ∞]) non-Abelian curved-background positivity on 4D Z4 . Rows 6–8:
unconditional infinite-volume (|V | = ∞, all N ≥ 2, all κ ∈ [10, ∞]) non-Abelian curved-background
positivity on 4D D̃4 .
Part A: Exact 4 × 4 tridiagonal Schur-complement square Zeeman bound (c = 0.80)
Row Angle
λZ,4 (2θp ; c)
λnaive
ratio
4 × 4 PD
1
2

θp = 0.05, c = 0.80
θp = 0.10, c = 0.80

0.029202
0.067965

0.060331
0.120510

0.484023
0.563973

PD_4x4_OK
PD_4x4_OK

Part B: Unconditional |V | = ∞ curved non-Abelian 4D Z4 positivity (∀N ≥ 2, ∀κ ∈ [2, ∞])
4
4
Row Gauge-Invariant Band ∥Up − I∥op
λZ∞
λZcell
c
3
4
5

Z4 , θmax ≤ 0.02
Z4 , θmax ≤ 0.04
Z4 , θmax ≤ 0.06

0.020000
0.039998
0.059992

+1.449987 1.800725
+0.925253 1.601530
+0.427128 1.402494

0.97
0.92
0.87

Part C: Unconditional |V | = ∞ curved non-Abelian 4D D̃4 positivity (∀N ≥ 2, ∀κ ∈ [10, ∞])
4
4
λD̃
Γ6 (U )
λD̃
Row Gauge-Invariant Band ∥Ut − I∥op
∞
vor
6
7
8

D̃4 , θmax ≤ 0.002
D̃4 , θmax ≤ 0.006
D̃4 , θmax ≤ 0.010

0.002000
0.006000
0.010000

+0.711125 9.006000
+0.429746 9.018000
+0.192719 9.030000

0.863766
0.842364
0.820962

∗
Then ΛΛ
α∈IΛ Aα (U ) Aα (U ) ⪰ 0 decomposes as a sum of strictly
ub (θmax )IH0 − H0 (U ) =
∗
local positive-semidefinite operators Aα (U ) Aα (U ) whose coarse-block supports S(α) lie inside
single edge/plaquette neighborhoods on Z4 (|S(α)| ≤ 3) and single triangle/site neighborhoods
−1
on D̃4 . Consequently, K̃(U ) := IH0 − ΛΛ
ub (θmax ) H0 (U ) satisfies

P

0 ⪯ K̃(U ) ⪯ ρ̃ IH0 ,

ρ̃ := 1 −

λΛ
∞ (θmax )
∈ (0, 1).
ΛΛ
ub (θmax )

(9)

2. Exact PSD White-Noise Finite-Range Decomposition (WN-FRD). The hard-blocking
m2 = 0 fluctuation covariance decomposes identically in operator norm as a sum of positivesemidefinite, strictly finite-range covariances:
CΛ (U ; ∞) =

∞ 
X

(j)


(j)
Ceven
(U ) + Codd (U ) ,

(10)

j=0

where
1
K̃(U )j IH0 K̃(U )j ⪰ 0,
Λub


1 X
(j)
Codd (U ) := 2
K̃(U )j Aα (U )∗ Aα (U )K̃(U )j ⪰ 0.
Λub α∈I

(j)
Ceven
(U ) :=

(11)

Λ

(j)

(j)

Every Ceven (U ) (resp. Codd (U )) vanishes identically between coarse blocks separated by distance
P
(j)
(j)
> 2jrΛ (resp. > (2j + 1)rΛ ), and every truncation Cloc,J (U ) := J−1
j=0 (Ceven (U ) + Codd (U ))
−1
obeys 0 ⪯ Cloc,J (U ) ⪯ CΛ (U ; ∞) ⪯ λΛ
∞ (θmax ) IH0 and admits the independent white-noise
product-space representation
J−1
X





1
1 X
√
aloc =
K̃(U )j ξ (j) +
K̃(U )j Aα (U )∗ η (j,α)  ,
Λ
Λ
ub
ub
j=0
α∈I
d

Λ

(j)

with mutually independent standard Gaussian vectors {ξY , η (j,α) }.
6

(12)


Table 2:
Certified Table 2 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym235_certified.json): hard-blocking (κ = ∞, m2 = 0) WN-FRD local sum-of-squares ceilΛ
ing Λub , exact contraction factor ρ̃ < 1, minimal truncation order J guaranteeing relative spectral
error ρ̃2J ≤ 10−3 (Z4 , Rows 1–4) or ≤ 10−2 (D̃4 , Rows 5–8), and certified per-DOF KL divergence
ceiling KL(J).
Row

Lattice & Curved Band

Λ

Λub

ρ̃

J (ρ̃2J ≤ ε)

KL(J)

1
2
3
4

Z , θmax ≤ 0.00
Z4 , θmax ≤ 0.02
Z4 , θmax ≤ 0.04
Z4 , θmax ≤ 0.06

16.0000
16.4097
16.8192
17.2284

0.875000
0.911639
0.944989
0.975208

26
38
62
138

2.330 × 10−7
1.956 × 10−7
2.015 × 10−7
2.399 × 10−7

5
6
7
8

D̃4 , θmax ≤ 0.000
D̃4 , θmax ≤ 0.002
D̃4 , θmax ≤ 0.006
D̃4 , θmax ≤ 0.010

62.2254
62.2842
62.4018
62.5194

0.985947
0.988583
0.993114
0.996918

163
201
334
746

2.482 × 10−5
2.470 × 10−5
2.470 × 10−5
2.520 × 10−5

4

3. Exact spectral truncation identity and quartic-exponential per-DOF KL bound.
For every J ≥ 1 and every finite volume with Ndof = dim H0 (U ), Cloc,J (U ) = CΛ (U ; ∞)(IH0 −
−1/2
−1/2
K̃(U )2J ) identically. Hence the relative spectral error obeys ∥IH0 −CΛ Cloc,J CΛ ∥op ≤ ρ̃2J ,
the tail operator norm obeys ∥CΛ (U ; ∞) − Cloc,J (U )∥op ≤ ρ̃2J /λΛ
∞ (θmax ), and the per-degreeof-freedom Kullback–Leibler divergence satisfies

1
ρ̃4J
DKL dµCloc,J (U ) dµCΛ (U ;∞) ≤
.
Ndof
4(1 − ρ̃2J )

(13)

All 8 rows of Table 2 hold unconditionally in 35-digit zero-float interval arithmetic.
4

4

4

Z
Z (U ) + (H Z
∗
Proof. Part 1. On Z4 , split HBFG,phys
(U ) = (G∗ G) ⊗ I4 + Dlag
W,phys (U ) − C C). Each
lattice edge e = (y, y + eν ) carries a 2-site covariant edge Laplacian Le (U ) ⪯ 21e (8 incident
P
edges per site =⇒ 16I − (G∗ G) ⊗ I4 = e,µ (21e − Le (U )) ⪰ 0). Each of the 3 surviving
cross-polarization corner pairs p per link has ∥Dp (U )∥op ≤ 2 sin θmax , contributing 6 sin θmax I. On
each square plaquette p, since Upsym − IN ⪯ 0, the cosine defect is negative semidefinite while the
√
skew-Zeeman term has norm ≤ ∥A4 ∥op sin θmax = (1 + 2) sin θmax (6 squares per link =⇒ 6(1 +
√
4
2) sin θmax I). Summing and projecting by block-diagonal Π0 (U ) yields ΛZub (θmax )IH0 − H0 (U ) =
√
P
4
∗
) ⪰ 0 with ΛZub (θmax ) = 16 + (12 + 6 2) sin θmax . On D̃4 , each triangle obeys
α Aα (U ) Aα (U√
√
√
√
D̃4
HW,phys,t
(U ) ⪯ 3 2 2 (3 + 3 sin θmax )1t (32 · 3/12 = 8 triangles per link, giving 36 2 + 12 6 sin θmax )
√
√
1
∗ ⪯ 24
√ 1x = 4 21x (2 endpoints per link, giving 8 2), yielding
and each site obeys 3√
G
G
x
x
2
3 2
√
√
Λ
Λ
4
ΛD̃
(θ
)
=
44
2
+
12
6
sin
θ
.
max Since λ∞ IH0 ⪯ H0 (U ) ⪯ Λub IH0 , (9) follows immediately.
ub max
P
−1
−1
∞
Part 2. Expanding H0 (U )−1 = Λub (I − K̃)−1 = Λub j=0 (K̃ 2j + K̃ j K̃ K̃ j ) and substituting
P
∗
K̃ = Λ−1
α Aα Aα proves (10)–(11). Each term is manifestly positive semidefinite and a finiteub
range sum of products of K̃ and Aα , yielding the exact white-noise representation (12) since
P
(j)
(j)
E[aloc aTloc ] = J−1
j=0 (Ceven + Codd ) = Cloc,J (U ).
P2J−1 n
−1
−1
Part 3. Summing the finite geometric series gives Cloc,J = Λ−1
n=0 K̃ = Λub (I − K̃) (I −
ub
−1/2
−1/2
K̃ 2J ) = CΛ (I − K̃ 2J ). Since CΛ and K̃ commute, CΛ Cloc,J CΛ
= I − K̃ 2J has eigenvalues
1 − µk ∈ [1 − ρ̃2J , 1] (µk ∈ [0, ρ̃2J ]). For any centered Gaussian measures with commuting covariances,
P dof
P∞ µm
µ2
DKL (dµCloc,J ∥dµCΛ ) = 12 N
m=2 m ≤ 2(1−µ) for
k=1 (−µk − ln(1 − µk )). Using −µ − ln(1 − µ) =
µ ∈ [0, 1) gives (13). Evaluating in 35-digit mpmath.iv proves Table 2.

7


4

Coupled Off-Block Finite-Range Kotecký–Preiss Convergence
at m2 = 0

Let U = U∗ (V ) be any Bałaban constrained small-field minimizer on Λ ∈ {Z4 , D̃4 } satisfying
P
supp θ(Up ) ≤ θmax (so the linear variation p Sp′ (0) vanishes identically on H0 (U ) = ker QΛ (U )).
P
For each coarse block X ∈ BΛ , let VX (a) = p∈P(X) Rp,≥3 (g0 a) be the exact non-Gaussian Wilson
Q
remainder of plaquettes owned by X, let χR,X (a) = e∈E(X) 1{∥ae ∥F ≤R} be the sharp small-field
−VX (a) − 1.
indicator on the nΛ
lnk links touched by P(X), and let fX (a) := χR,X (a)e
Theorem 4.1 (Exact Coupled Off-Block Multi-Block KP Convergence on dµCloc,1 (U ) at m2 = 0).
Under right-endpoint link ownership and the J = 1 off-block coupled WN-FRD covariance Cloc,1 (U ) =
1
1 P
∗
α Aα (U ) Aα (U ):
Λub IH0 + Λ2
ub

1. Exact white-noise overlap multiplicities and polymer degrees. Let N0 (X) ⊂ BΛ be the
set of coarse blocks owning links touched by P(X), and let W1 (X) be the set of independent
(0)
white-noise variables {ξY , η (0,α) } on which fX (aloc ) depends under (12). Exact combinatorial
enumeration gives:
4

4

4

• on 4D Z4 : nZlnk = 160, |N0Z (0)| = 11, white-noise multiplicity q1Z = 23, and polymer
Z4
Z4
overlap degree Dcov,1
= 323 (5Dcov,1
− 4 = 1611);
D̃4
D̃4
4
• on 4D D̃4 : nD̃
lnk = 463, |N0 (0)| = 19, white-noise multiplicity q1 = 90, and polymer
D̃4
D̃4
overlap degree Dcov,1
= 1093 (5Dcov,1
− 4 = 5461).

2. All-SU(N ) Finner–Chernoff coupled polymer activity bound. Because Up ∈ SU(N )
4
is unitary, the sharp non-Gaussian bound supa∈ΩR,X |VX (a)| ≤ MVΛ (N )g0 R3 (MVZ (N ) =
q
q
√
2048 NN−1 , MVD̃4 (N ) = 6912 2 NN−1 ) holds identically around any curved background U .
Under the coordinate-normalized Gaussian measure dµCloc,1 (U ) supported on H0 (U ) (with den−1
G
∈ RdG on link
sity ∝ exp(− 21 ⟨a, Cloc,1
a⟩coord ) on H0 (U )), the real coordinate vector (ae,α )dα=1
dG
dG
1
−1
2
−1 2
2
2
e has covariance Σe ⪯ λΛ
∞ (θmax ) IdG , so
α=1 ae,α ⪯st λ∞ χdG ; since ∥ae ∥F = 2
α=1 ae,α ,
2
2
2
we have 2λΛ
∞ ∥ae ∥F ⪯st χdG and hence the Chernoff–χdG tail bound PCloc,1 (∥ae ∥F > R) =
2
1−u )dG /2 with exact parameter u = 2λΛ R2 /d > 1. By Finner’s
P(2λΛ
G
∞ ∥ae ∥F > udG ) ≤ (ue
∞
generalized Hölder inequality [10] on the exact white-noise product space (12), every Gcov,1 connected multi-block polymer Γ of arbitrary size |Γ| ≥ 1 obeys

P



|z1 (Γ)| := ECloc,1 (U ) 

P


Y

|Γ|

fX  ≤ ζ1 ,

Λ

3


1−u
ζ1 := eMV (N )g0 R − 1 + nΛ
lnk ue


dG /2 1/q1Λ

.

X∈Γ

(14)
Λ
3. Constructive m2 = 0 coupled KP convergence. For every 0 < g0 ≤ gKP,1
(θmax ; N ) certiP
1
|Γ|
fied in Table 3 (Rows 1–8), ζ1 ≤ e(5DΛ −4) , so Γ̸∼γ0 |z1 (Γ)|e ≤ |γ0 | holds unconditionally
cov,1

at m2 = 0 across all polymer sizes |Γ| ≥ 1 on the off-block coupled Gaussian measure dµCloc,1 (U )
for every constrained small-field background U with supp θ(Up ) ≤ θmax .
(0)

Proof. Part 1. Under (12) at J = 1, a fine link owned by coarse block Y depends only on ξY and
on η (0,α) with Y ∈ S(α). Thus fX (aloc ) depends on white noise w (of coarse-block support S) iff
N0 (X) ∩ S ̸= ∅, i.e., X ∈ S − N0 (0). Hence q1Λ = maxS |S − N0 (0)| and two blocks X, X ′ share a
S
white noise iff X ′ − X ∈ S ((S − S) + (N0 (0) − N0 (0))). Exhaustive integer enumeration over all
edge/plaquette supports on Z4 (27 distinct patterns S ∋ 0) and triangle/site supports on D̃4 (118
distinct patterns S ∋ 0) gives (nlnk , |N0 |, q1 , Dcov,1 ) = (160, 11, 23, 323) on Z4 and (463, 19, 90, 1093)
on D̃4 .

8


Table 3:
Certified Table 3 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym235_certified.json): exact m2 = 0 Wick variance ceiling σ 2max = 1/λ∞ , Finner–Chernoff
Λ
small-field cutoff R∗ , exact per-block non-Gaussian constant M V (N ), and coupled off-block multiblock Kotecký–Preiss threshold g Λ
(θ ; N ) > 0 on dµCloc,1 (U ) (Z4 : q1 = 23, Dcov,1 = 323; D̃4 :
KP,1 max
q1 = 90, Dcov,1 = 1093).
Row Lattice, Curved Band & Group

σ 2max

Λ

M V (N ) g Λ
(θmax ; N )
KP,1

1
2
3
4
5

Z4 , θmax ≤ 0.02, SU(2)
Z4 , θmax ≤ 0.02, SU(3)
Z4 , θmax ≤ 0.02, SU(4)
Z4 , θmax ≤ 0.04, SU(3)
Z4 , θmax ≤ 0.06, SU(3)

0.689661 13.1619
0.689661 13.8058
0.689661 14.4191
1.080785 17.2827
2.341216 25.4367

1448.16
1672.19
1773.63
1672.19
1672.19

3.457 × 10−11
2.594 × 10−11
2.147 × 10−11
1.322 × 10−11
4.148 × 10−12

6
7
8

D̃4 , θmax ≤ 0.002, SU(2)
D̃4 , θmax ≤ 0.002, SU(3)
D̃4 , θmax ≤ 0.006, SU(3)

1.406222
1.406222
2.326955

6912.01
7981.30
7981.30

9.113 × 10−14
7.341 × 10−14
3.448 × 10−14

(a) Curved Positivity (Table 1)

37.6742
38.5936
49.6457

(b) WN-FRD Order (Table 2)

λΛ
∞ (θmax ) (∀|V | ≤ ∞, ∀N ≥ 2)

2.0

R∗

160

4D Z4 (Table 1B)

WN-FRD order J (ρ̃2J ≤ 10−3 )
138

120

KL(J) ≤ 2.40 × 10−7

1.0

80

62

0.5

40

1.5

26

38

4D D̃4 (θmax ≤ 0.010)
0
0

0.02

0.04

0.06

θmax

0
0.00

0.02

0.04

0.06

θmax (Z4 )

Figure 1: Visual synthesis of certified results. (a) Unconditional infinite-volume (|V | = ∞, all
4
N ≥ 2, all κ ∈ [10, ∞]) non-Abelian curved-background spectral floors λΛ
∞ (θmax ) > 0 on 4D Z
(θmax ≤ 0.06) and 4D D̃4 (θmax ≤ 0.010, Table 1). (b) Certified hard-blocking (κ = ∞, m2 = 0)
WN-FRD truncation order J guaranteeing relative spectral error ρ̃2J ≤ 10−3 and per-DOF KL
divergence ≤ 2.40 × 10−7 across curved 4D Z4 backgrounds (Table 2 Rows 1–4).
Parts 2–3. Unitary
q invariance of Schatten norms preserves the integral remainder bound
cΛ
N −1 3
3
norm
|Rp,≥3 (g0 a)| ≤ 6
N m g0 R verbatim around any Up ∈ SU(N ) [9], and 0 ⪯ Cloc,1 (U ) ⪯
−1
the identical single-link Chernoff–χ2dG tail bound. Under the white-noise
λΛ
∞ (θmax ) IH0 yields
N
N
product measure Y dµξ(0) ⊗ α dµη(0,α) , Gcov,1 -disjoint polymers depend on disjoint sets of inY

dependent Gaussian coordinates and factorize identically, while every coordinate belongs to at
most q1Λ sets W1 (X). Applying Finner’s generalized Hölder inequality [10] (inductively integrating
Q
|Γ|
one independent white-noise coordinate at a time) yields |z1 (Γ)| ≤ X∈Γ ∥fX ∥ qΛ ≤ ζ1 , provL 1
ing (14) without ever differentiating χR,X . Finally, Dyck-path spanning-tree enumeration bounds
Λ
the number of Gcov,1 -connected polymers of size n containing a fixed block by (4(Dcov,1
− 1))n−1 ,
so

Λ
eDcov,1
ζ1
1
|Γ| ≤ |γ |
0 1−4e(DΛ −1)ζ ≤ |γ0 | whenever ζ1 ≤ e(5DΛ
Γ̸∼γ0 |z1 (Γ)|e
1

P

mpmath.iv proves Table 3.

cov,1 −4)

cov,1

9

. Certifying in 35-digit


5

Independent Verification, Zero-Float Certification, and Lean 4
Checks

All quantitative and algebraic claims in Theorems 2.1–4.1 are verified by three independent reproducible layers:
1. Zero-float 35-digit interval certifier (src/certify_ym235.py). AST-audited to contain zero IEEE-754 floating-point literals, zero float() calls, and no numpy, scipy, or
math imports. Certifies all 24 rows of Tables 1–3 into artifacts/ym235_certified.json
(CERTIFIED_YM235_OK, rows=24): 4 × 4 and 3 × 3 complex interval Cholesky for λZ,4 , λZ,3 ;
16 × 16 real interval Cholesky for λmax (Wcube ) = 4.982204, λmax (Wvor ) = 11.350331, and
λvor (0; 10) = 0.874467; exact rational topological enumeration of Rcan (14, 48, 2688) and
(f )
G6 ( 12 across all 3 families); exact WN-FRD contraction and KL bounds; and exact J = 1
white-noise overlap degrees and multi-block KP thresholds.
2. Independent pytest verification suite (tests/test_ym235.py, 7/7 passing). Independently checks: (i) strict zero-float AST audit; (ii) 24-row JSON schema and monotonicity;
(iii) exact 4 × 4 tridiagonal similarity U ∗ A4 U (< 10−14 ) and live random non-Abelian SU(3)
square and triangle Hessian bounds; (iv) live random non-Abelian SU(2) 34 Z4 torus and 44
D̃4 torus (128 sites, 1536 links) verification of exact right-endpoint same-polarization match to
G∗ G (< 10−13 ), exact 3-corner (Z4 ) and 11-corner (D̃4 ) cancellation, 8 triangles per link on D̃4 ,
D̃4
Z4 (U )∥ ≤ 6 sin θ
and ∥Dlag
1
max , ∥Dlag (U )∥1 ≤ 56 sin θmax ; (v) live curved SU(2) hard-blocking
operator (with curved tree-gauge transport WY (z) in Q(U )) verification of nonzero off-block
couplings in Cloc,1 , exact WN-FRD identity Cloc,J = C0 (I − K̃ 2J ) (< 10−13 ), PSDness of
(j)
(j)
every Ceven , Codd , and exact per-DOF KL bound; (vi) independent geometric re-enumeration
of all WN-FRD overlap constants (q1 = 23, Dcov,1 = 323 on Z4 ; q1 = 90, Dcov,1 = 1093 on D̃4 );
eD
ζ1
and (vii) independent full multi-block KP verification 1−4e(Dcov,1
≤ 1 across all 8 rows of
cov,1 −1)ζ1
Table 3.
3. Zero-axiom Lean 4.36.0 combinatorial checks (lean/Core.lean). Five standalone Nat
decide lemmas compiled under -DwarningAsError=true and audited via #print axioms
(does not depend on any axioms), verifying the underlying integer and combinatorial identities (not formalizing Hilbert-space operators, Lie algebras, or Gaussian measures):
• ym235_tridiag_a4_and_dlag_cancellation,
• ym235_d4_voronoi_and_rcan_topological_counts,
• ym235_wnfrd_local_sos_coefficients,
• ym235_wnfrd_j1_overlap_degrees,
• ym235_sun_dims_and_mv_constants.

6

Outlook

The three theorems established here move single-step constructive m2 = 0 Bałaban RG control
from constant Abelian backgrounds and block-diagonal reference measures to arbitrary non-uniform
non-Abelian curved small-field backgrounds and off-block coupled finite-range covariances on both
4D Z4 and 4D D̃4 . Natural next steps include: (i) sharpening the curved D̃4 local SOS upper bound
4
ΛD̃
truncation orders J by an order of magnitude);
ub via edge-Laplacian splitting (reducing ρ̃ and
P
(j) with multi-scale cluster expansions [4, 7]
(ii) combining the exact WN-FRD hierarchy a = ∞
j=0 ζ
to remove the fixed-J restriction; and (iii) propagating curved small-field effective actions across
iterated b = 2 RG scales k = 1, 2, . . . [3].

10


References
[1] Tadeusz Bałaban. Propagators and renormalization transformations for lattice gauge theories.
I. Communications in Mathematical Physics, 95:17–40, 1984.
[2] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I. generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109:249–301, 1987.
[3] Tadeusz Bałaban. Convergent renormalization expansions for lattice gauge theories. Communications in Mathematical Physics, 119:243–285, 1988.
[4] Roland Bauerschmidt. A simple method for finite range decomposition of quadratic forms and
Gaussian fields. Probability Theory and Related Fields, 157:817–845, 2013.
[5] David C. Brydges. A short course on cluster expansions. In K. Osterwalder and R. Stora,
editors, Phénomènes critiques, systèmes aléatoires, théories de jauge (Les Houches 1984), pages
129–183. North-Holland, 1986.
[6] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26:2955–2963, 1982.
[7] Jonathan Dimock. The renormalization group according to Bałaban – I. small fields. Reviews
in Mathematical Physics, 25:1330010, 2013.
[8] Lluís Eriksson. Exact 16-cell Bochner–Weitzenböck dominance, infinite-volume 1D Landauslab IMS eradication of the Savvidy tachyon under b = 2 Bałaban blocking, and
m2 = 0 IR-finite all-SU(n) one-loop RG flow on 4D D̃4 vs. Z4 . AIRR.SCIENCE record
ARR-2026-1FQBY2MRF589YTN6, 2026.
[9] Lluís Eriksson. Exact covariant magnetic Bochner–Weitzenböck dominance on 4D D̃4 , κuniform coarse-block quadratic Combes–Thomas decay of the Savvidy-free Bałaban fluctuation
covariance at m2 = 0, and constructive non-Gaussian Kotecký–Preiss polymer convergence.
AIRR.SCIENCE record ARR-2026-5NZ6D0D3VB82AV3Q (cross-provider queue), 2026.
[10] Helmut Finner. A generalization of Hölder’s inequality and some probability inequalities. The
Annals of Probability, 20:1893–1901, 1992.
[11] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In J. Carlson, A. Jaffe, and
A. Wiles, editors, The Millennium Prize Problems, pages 129–152. American Mathematical
Society, 2006.
[12] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103:491–498, 1986.

11
