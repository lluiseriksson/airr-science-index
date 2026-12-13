# Exact Two-Dimensional SU(2) Yang-Mills Theory: Weyl Integration, Heat-Kernel Positivity, Original-Edge Tree-Cotree Gauge Fixing, and the Exact Simple-Loop Area Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/](https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/ARR-2026-1DNF7Z9F579X8SQA-v2.pdf](https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/ARR-2026-1DNF7Z9F579X8SQA-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1DNF7Z9F579X8SQA` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, two-dimensional Yang-Mills theory, SU(2) heat kernel, Weyl integration, Jacobi triple product, Migdal invariance, tree-cotree gauge fixing, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261dnf7z9f579x8sqa.v2](https://n2t.net/ark:/77985/a1arr20261dnf7z9f579x8sqa.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Two-Dimensional SU(2) Yang-Mills Theory: Weyl Integration, Heat-Kernel Positivity, Original-Edge Tree-Cotree Gauge Fixing, and the Exact Simple-Loop Area Law. AIRR.SCIENCE, ARR-2026-1DNF7Z9F579X8SQA (v2). https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/

```bibtex
@article{arr_2026_1dnf7z9f579x8sqa,
  author  = {Lluis Eriksson},
  title   = {{Exact Two-Dimensional SU(2) Yang-Mills Theory: Weyl Integration, Heat-Kernel Positivity, Original-Edge Tree-Cotree Gauge Fixing, and the Exact Simple-Loop Area Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1DNF7Z9F579X8SQA (v2)},
  url     = {https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/},
}
```

## Abstract

We present a self-contained analytical proof and a companion zero-dependency formal and symbolic verification of the exact heat-kernel solution of two-dimensional SU(2) lattice Yang-Mills theory on certified finite combinatorial disk cellulations. Starting from the normalized Haar probability measure on SU(2) ~= S^3, we derive the Weyl integration formula (2/pi) int_{-1}^1 f_tilde(x) sqrt(1-x^2) dx, the uniform first-rail squared-mass law u = |a|^2 ~ Unif([0,1]), and a singularity-free proof of the all-order Chebyshev orbital integral covering the endpoints x = +/-1. We establish scalar character orthogonality, the all-order Clebsch-Gordan product identity, translated character convolution chi_n * chi_m = (delta_{nm}/(n+1)) chi_n, and the infinite heat-kernel semigroup K_s * K_t = K_{s+t} (s, t > 0) by dominated convergence. Using the Jacobi triple product representation of theta_3(theta/2, e^{-t/4}), we prove strict pointwise positivity K_t(g) > 0 for all t > 0 and all g in SU(2) without singular trigonometric denominators, confirming that K_t(g) dg is a genuine strictly positive probability measure with unit mass. To close the original-edge lattice integral for arbitrary cellulations -- resolving the open bridge of version 1 -- we define certified simple-boundary combinatorial disk cellulations via transitive orientable rotation systems (sigma, alpha, phi = sigma o alpha) with single-cycle exterior boundary f_inf and sphere Euler characteristic |V| - |E| + (|F_int| + 1) = 2, ruling out isolated dummy vertices, pinched boundaries, and higher-genus anomalies. We treat both fixed-boundary arcs (Regime A, |T_int| = |V_int|, |E_int \ T_int| = |F_int| - 1) and full original-edge integration (Regime B, |T| = |V| - 1, |E \ T| = |F_int|), constructing explicit product-Haar-preserving tree-cotree equivalences, proving simultaneous facial-holonomy transport, and collapsing the dual spanning tree T*_int by iterated two-face Migdal moves. Under the dimensionless time convention t_f = g_YM^2 Area(f) and free-boundary (planar-exterior) weighting, this yields the exact simple-loop area law E_C^{edge}[W_n(H_partial)] = exp[-c_n sum_{f in F_int} t_f] with c_n = n(n+2)/4, while on a closed sphere S^2 of exterior area T_out the exact Clebsch-Gordan expectation converges to the disk law as T_out -> infinity. All analytic identities are classical; the contribution is a complete, anomaly-free end-to-end derivation paired with a standalone zero-Mathlib Lean 4.36.0 formalization of 29 audited algebraic and combinatorial declarations (0 sorry, 0 warnings, 0 custom axioms) and an AST-audited zero-float SymPy verifier at https://github.com/lluiseriksson/exact-2d-su2-yang-mills-lean-v2 (tag v1.0.1). No claim is made regarding four-dimensional continuum Yang-Mills theory or a four-dimensional mass gap.

## Full Text

--- Page 1 ---
Exact Two-Dimensional SU(2) Yang–Mills Theory:
Weyl Integration, Heat-Kernel Positivity,
Original-Edge Tree–Cotree Gauge Fixing, and the
Exact Simple-Loop Area Law
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026 (Version 2; AIRR Record ARR-2026-1DNF7Z9F579X8SQA)
Abstract
We present a self-contained analytical proof and a companion zero-dependency formal
and symbolic verification of the exact heat-kernel solution of two-dimensional SU(2)
lattice Yang–Mills theory on certified finite combinatorial disk cellulations. Starting
from the normalized Haar probability measure on SU(2) ≃ S3, we derive the Weyl
integration formula 2 π ∫ 1 −1 ˜f(x) √ 1 −x2 dx, the uniform first-rail squared-mass law u =
|a|2 ∼ Unif([0, 1]), and a singularity-free proof of the all-order Chebyshev orbital integral
covering the endpoints x = ±1. We establish scalar character orthogonality, the all-order
Clebsch–Gordan product identity, translated character convolution χn∗χm = δnm n+1 χn, and
the infinite heat-kernel semigroup Ks ∗Kt = Ks+t (s,t> 0) by dominated convergence.
Using the Jacobi triple product representation of ϑ3(θ/2,e−t/4), we prove strict pointwise
positivity Kt(g) > 0 for all t > 0 and all g ∈ SU(2) without singular trigonometric
denominators, confirming that Kt(g) dg is a genuine strictly positive probability measure
with unit mass.
To close the original-edge lattice integral for arbitrary cellulations—resolving the open
bridge of version 1—we define certified simple-boundary combinatorial disk cellulations via
transitive orientable rotation systems (σ,α,φ = σα) with single-cycle exterior boundary
f∞ and sphere Euler characteristic |V|−|E| + (|Fint| + 1) = 2, ruling out isolated dummy
vertices, pinched boundaries, and higher-genus anomalies. We treat both fixed-boundary
arcs (Regime A, |Tint| = |Vint|, |Eint \Tint| = |Fint|− 1) and full original-edge integration
(Regime B, |T| = |V|− 1, |E\T| = |Fint|), constructing explicit product-Haar-preserving
tree–cotree equivalences, proving simultaneous facial-holonomy transport, and collapsing
thedualspanningtreeT∗ int byiteratedtwo-faceMigdalmoves. Underthedimensionlesstime
convention tf = g2 YM Area(f) and free-boundary (planar-exterior) weighting, this yields
the exact simple-loop area law Eedge C [Wn(H∂)] = exp[−cn ∑ f∈Fint tf] with cn = n(n+2)/4,
while on a closed sphere S2 of exterior area Tout the exact Clebsch–Gordan expectation
converges to the disk law as Tout →∞. All analytic identities are classical; the contribution
is a complete, anomaly-free end-to-end derivation paired with a standalone zero-Mathlib
Lean 4.36.0 formalization of 29 audited algebraic and combinatorial declarations (0
sorry, 0 warnings, 0 custom axioms) and an AST-audited zero-float SymPy verifier
at https://github.com/lluiseriksson/exact-2d-su2-yang-mills-lean-v2 (tag
v1.0.1). No claim is made regarding four-dimensional continuum Yang–Mills theory or a
four-dimensional mass gap.
1
AIRR.SCIENCE  ·  ARR-2026-1DNF7Z9F579X8SQA v2  [Mathematical Physics]  6 Dec 2026

--- Page 2 ---
1 Introduction, Conventions, and Claim Boundary
Two-dimensional pure Yang–Mills theory on a compact Lie group is exactly solvable at
finite area through Migdal’s heat-kernel subdivision invariance [9], Rusakov’s lattice char-
acter expansion [11], Witten’s partition-function calculus [14], and the rigorous contin-
uum constructions of Driver [3], Sengupta [12], and Lévy [8]. Version 1 of this record
(https://airr.science/papers/ARR-2026-1DNF7Z9F579X8SQA/) established the compact-
group analytic chain and a reduced binary-schedule evaluator, while leaving open the bridge
from the unreduced original-edge product-Haar integral to the reduced amplitude for general
cellulations with dual cycles (beyond the three-spoke K3 disk), along with several formal
hygiene points: explicit statement of the Weyl integration formula and scalar character
orthogonality, proof of strict positivity Kt > 0 justifying probability terminology, explicit
L1 regularity hypotheses for gauge-slice integrals, explicit coupling-scale normalization, and
exclusion of degenerate dummy-vertex or higher-genus maps from the combinatorial disk
axioms.
Version 2 replaces the earlier version 1 draft with a completely self-contained, rigorously
audited treatment that resolves every one of those points directly inside this manuscript and
backs the algebraic, combinatorial, and exact-symbolic pillars with open, zero-dependency,
CI-verified software artifacts [7].
1.1 Normalization and Physical Conventions
Let dg denote the unique bi-invariant normalized Haar probability measure on SU(2)
(
∫
SU(2) dg = 1). Every irreducible unitary representation of SU(2) is indexed by an integer
n∈ N = {0, 1, 2,...} (equivalently spin j = n/2 ∈ 1 2 N), with dimension dn = n + 1 = 2j + 1
and real-valued character
χn(g) := Un
(
1
2 tr g
)
, Wn(g) := χn(g) dn = χn(g) n + 1 , (1)
where Un is the Chebyshev polynomial of the second kind (U0(x) = 1, U1(x) = 2x, Un+2(x) =
2xUn+1(x) −Un(x)). We normalize the Lie algebra su(2) by the skew-Hermitian Pauli basis
Ta = −i 2 σa (a = 1, 2, 3), satisfying [Ta,Tb] = εabcTc. The associated bi-invariant negative
Laplacian −∆SU(2) = −∑3 a=1 L2 Ta acts on the n-th isotypic component with quadratic Casimir
eigenvalue
cn := n(n + 2) 4 = j(j + 1) = d2 n − 1 4 . (2)
For a face f of Euclidean area Area(f) > 0 and two-dimensional Yang–Mills coupling gYM > 0,
we define the dimensionless heat-kernel time
tf := g2 YM Area(f) > 0, Ttot := ∑
f∈Fint
tf = g2 YM Area(C). (3)
Thus setting gYM = 1 identifies tf directly with Area(f), while retaining explicit g2 YM restores
physical units throughout. For every t> 0 and g∈ SU(2), the heat kernel is defined by the
character series
Kt(g) :=
∞∑
n=0
dne−tcn χn(g) =
∞∑
n=0
(n + 1) e−tn(n+2)/4 Un
(
1
2 tr g
)
. (4)
Convolution on L1(SU(2),dg) is defined by
(f ∗h)(g) :=
∫
SU(2)
f(x) h(x−1g) dx. (5)
2

--- Page 3 ---
1.2 Epistemic Boundaries and Three-Tier Verification Architecture
We state the mathematical and computational claim boundary explicitly:
1. Classical analytic content. Every mathematical theorem proved here (Weyl integration,
Chebyshev orbital law, heat-kernel semigroup, Jacobi-product positivity, tree–cotree gauge
fixing, Migdal collapse, and the simple-loop area law) is classical two-dimensional compact-
group harmonic analysis and lattice gauge theory [9, 14, 3, 12, 8, 1].
2. Separation from 4D Yang–Mills and cluster expansions. Nothing in this paper
constructs four-dimensional continuum Yang–Mills theory or implies a four-dimensional
mass gap. The exact 2D heat-kernel identity proved here is logically independent of
the strong-coupling Kotecký–Preiss cluster-expansion area-law inequality in [6]. For a
separate Mathlib-based formalization of Haar measure theory and conditioned original-
edge amplitudes, see the companion record [4]; for positive-area heat-kernel evolution, see
[5].
3. Transparent separation of verification tiers. To eliminate any ambiguity between
prose proofs, Lean 4 kernel checks, and symbolic algebra, Table 1 records the exact scope
of each verification tier in our companion MIT repository [7] (tag v1.0.1).
Table 1: Exact separation of analytical proofs and automated verification tiers in [7] (tag
v1.0.1).
Tier Scope Covered Audit / Tooling Guarantee
Analytic proofs
(Sections 2–7)
Real/complex S3 measure theory, Weyl
formula, orbital integral, dominated
convergence for Ks ∗ Kt = Ks+t,
Jacobi-product positivity Kt > 0, L1
Fubini/product-Haar invariance of ΨT ,
rotation-system disk duality,
free-boundary vs. closed-S2 limits.
Complete, self-contained, step-by-step
proofs directly in this manuscript.
Tier 1: Standalone
Lean 4.36.0
(Exact2DSU2Yang
Mills.lean)
Exact group-level gauge equivalences
(K3, arbitrary star, rooted spanning-tree
vertex map, global edge-space tree–cotree
bijection ΨT ), simultaneous
walk-holonomy transport, tree
trivialization, Euler/tree–cotree counts +
concrete disks (K3, W4, 2 × 2), all-order
Chebyshev Un(±1) & Clebsch–Gordan,
moment recurrences, modewise heat
semigroup & schedule permutation
invariance.
Zero Mathlib (Init only);
lean-DwarningAsError=true; 29
declarations audited by
AuditAxioms.lean; 0 sorry, 0
warnings, 0 native_decide, 0
custom axioms.
Tier 2: Zero-float
SymPy (verify_z
ero_float.py)
Exact symbolic S3 first-rail moments
(k ≤ 12), Weyl moments & Un
orthogonality (n, m ≤ 8), orbital
Chebyshev integral (m ≤ 8 including
±1), Jacobi triple product q-series match
through q28, noncommutative symbolic
word transport on K3 and 2 × 2 disks,
exact S2 Clebsch–Gordan fusion
coefficients (n, p, q ≤ 4).
Strict AST audit rejects all float
literals, float(), evalf/N, and
numerical libraries; pytest -W error
7/7 passing in CI.
Tier 3: Numerical
diagnostics
(generate_figur
es.py)
Character series vs. Jacobi product
cross-check (max |∆| < 10−12), Weyl
unit-mass quadrature, S2 → R2
convergence plots, vector PDF figures.
Strictly separated from Tier 2;
reproducible script generating
Figures 1 and 2.
3

--- Page 4 ---
2 Haar Measure on SU(2) ≃ S3, Weyl Integration, and Orbital
Law
Every element g∈ SU(2) admits a unique representation
g =
(
a b
−¯b ¯a
)
, a = x0 + ix1, b = x2 + ix3, |a|2 + |b|2 =
3∑
j=0
x2 j = 1, (6)
identifying SU(2) diffeomorphically with the unit 3-sphere S3 ⊂ R4. Left multiplication h↦→gh
and right multiplication h ↦→ hg act on R4 ∼= C2 as real-linear orthogonal transformations
(SO(4) isometries), preserving the normalized spherical surface measure σS3 (
∫
S3 dσS3 = 1,
where the Euclidean 3-volume of S3 is 2π2). By uniqueness of normalized Haar measure on a
compact Hausdorff group, the transported Haar probability measure dg coincides identically
with dσS3 .
2.1 First-Rail Squared-Mass Law and Weyl Integration Formula
Proposition 2.1 (Uniform first-rail squared mass and moment law). Under normalized Haar
measure dg on SU(2), the squared modulus u(g) := |a|2 ∈ [0, 1] of the (1, 1)-entry is uniformly
distributed on [0, 1]: for every bounded Borel function ϕ : [0, 1] → C,
∫
SU(2)
ϕ(|a|2) dg =
∫ 1
0
ϕ(u) du, and in particular
∫
SU(2)
|a|2kdg = 1 k + 1 (k∈ N).
(7)
Proof. Use Hopf coordinates on S3:
a = cos αeiϕ1 , b = sin αeiϕ2 , α∈ [0, π 2 ], ϕ1,ϕ2 ∈ [0, 2π).
The induced Riemannian metric on S3 is ds2 = dα2 +cos2 αdϕ2 1 +sin2 αdϕ2 2, whose normalized
volume element is
dg = 1 2π2 cos α sin αdαdϕ1 dϕ2.
Integrating out ϕ1,ϕ2 ∈ [0, 2π) contributes (2π)2, leaving the radial density 2 cos α sin αdα on
[0,π/2]. Substituting u = cos2 α gives du = −2 cos α sin αdα with u(0) = 1 and u(π/2) = 0,
so
∫
SU(2) ϕ(|a|2) dg = ∫ 1 0 ϕ(u) du. Setting ϕ(u) = uk yields Mk = ∫ 1 0 ukdu = (k + 1)−1,
which equivalently satisfies the moment recurrence (k + 2)Mk+1 = (k + 1)Mk with M0 = 1
(verified in Lean 4 as firstRailMoment_closed_form) and uniquely identifies the pushforward
probability measure on [0, 1] by Weierstrass polynomial density.
Theorem 2.2 (Weyl integration formula for SU(2) class functions). Every g ∈ SU(2) is
conjugate to diag(eiθ,e−iθ) for a unique class angle θ ∈ [0,π] determined by x := 1 2 tr g =
Re(a) = cos θ ∈ [−1, 1]. For every integrable class function f ∈ L1(SU(2),dg), writing
f(g) = ˜f( 1 2 tr g),
∫
SU(2)
f(g) dg = 2 π ∫ π 0 ˜f(cos θ) sin2 θdθ = 2 π ∫ 1 −1 ˜f(x) √ 1 −x2 dx. (8)
In particular, the Weyl moments of x = 1 2 tr g are µ2k+1 = 0 and µ2k = Ck 4k = 1 (k+1)4k (2k k )
(k∈ N), where Ck is the k-th Catalan number.
Proof. ParameterizeS3 by polar angleθ∈ [0,π] along thex0-axis: x0 = cos θ and (x1,x2,x3) =
sin θω with ω ∈S2. Since the Euclidean area of S2 is 4π and the volume of S3 is 2π2, the
normalized spherical measure decomposes as
dg = sin2 θdθdAreaS2 (ω) 2π2 = 2 π sin2 θdθdσS2 (ω).
4

--- Page 5 ---
A class function depends only on 1 2 tr g = x0 = cos θ, so integrating over ω ∈ S2 gives
2
π
∫π
0 ˜f(cos θ) sin2 θdθ. Substituting x = cos θ (dx = − sin θdθ, sin θ = √ 1 −x2 ≥ 0 on [0,π])
gives the second equality in (8). For ˜f(x) = xm, odd moments vanish by x↦→−x, while even
moments obey the integration-by-parts recurrence (2k + 4)µ2k+2 = (2k + 1)µ2k with µ0 = 1,
matching µ2k = Ck/4k via the integer recurrence (k + 1) (2k+2 k+1 ) = 2(2k + 1) (2k k ) (verified in
Lean 4 as weylMoment_centralBinom_recurrence).
2.2 Singularity-Free All-Order Chebyshev Orbital Integral
Theorem 2.3 (All-order orbital Chebyshev law). For every m∈ N and every a,b∈ SU(2)
(including the central endpoints a = ±I and b = ±I),
∫
SU(2)
Um
(
1
2 tr(kak−1b) ) dk = Um( 1 2 tr a) Um( 1 2 tr b) m + 1 . (9)
Proof. Diagonalize a = h1Dαh−1 1 and b = h2Dβh−1 2 with Dα = diag(eiα,e−iα), Dβ =
diag(eiβ,e−iβ), α,β ∈ [0,π]. By cyclicity of the trace and left/right Haar invariance un-
der k ↦→h2kh−1 1 , the integral equals ∫ SU(2) Um( 1 2 tr(kDαk−1Dβ)) dk. Writing k =
(
p q
−¯q ¯p
)
with |p|2 = u∈ [0, 1] and |q|2 = 1 −u, direct matrix multiplication gives
kDαk−1 =
(
ueiα + (1 −u)e−iα −pq(eiα −e−iα)
−¯p¯q(eiα −e−iα) (1 −u)eiα + ue−iα
)
,
and therefore
1
2 tr(kDαk−1Dβ) = 1 2
[(
ueiα + (1 −u)e−iα) eiβ + ( (1 −u)eiα + ue−iα) e−iβ ]
= u cos(α + β) + (1 −u) cos(α−β) = cos α cos β− (2u− 1) sin α sin β.
(10)
By Proposition 2.1, the SU(2) integral reduces identically to the one-variable integral
Im(α,β) :=
∫ 1
0
Um
(
u cos(α + β) + (1 −u) cos(α−β)
)
du.
Case 1: sin α sin β ̸= 0. Since the Chebyshev polynomial of the first kind Tm+1(cos φ) =
cos((m + 1)φ) satisfies T′ m+1(w) = (m + 1)Um(w) everywhere on R, the fundamental theorem
of calculus gives
Im(α,β) = Tm+1(cos(α + β)) −Tm+1(cos(α−β)) (m + 1) ( cos(α + β) − cos(α−β) )
= cos((m + 1)(α + β)) − cos((m + 1)(α−β)) (m + 1)(−2 sin α sin β)
= −2 sin((m + 1)α) sin((m + 1)β) −2(m + 1) sin α sin β = Um(cos α) Um(cos β) m + 1 .
Case 2: sin α = 0 or sin β = 0. By symmetry assume α∈{0,π}, so cos α = ε∈{+1,−1} and
sin α = 0. Then (10) is constant in u and equals ε cos β. Because Um(−x) = (−1)mUm(x) and
Um(ε) = εm(m + 1) (proved in Lean 4 as chebU_one and chebU_neg_one), we obtain
Im(α,β) = Um(ε cos β) = εmUm(cos β) = Um(ε) Um(cos β) m + 1 .
In both cases no division by a vanishing sine enters the statement or endpoint proof.
5

--- Page 6 ---
3 Character Orthogonality, Clebsch–Gordan, and Translated
Convolution
Lemma 3.1 (Scalar character orthogonality and Clebsch–Gordan rule). For all n,m∈ N:
(i) Scalar orthogonality: ∫
SU(2)
χn(g) χm(g) dg = δnm. (11)
(ii) All-order Clebsch–Gordan product rule: for m≤n and every x∈ R,
Un(x) Um(x) =
m∑
j=0
Un+m−2j(x). (12)
(iii) Triple character integral (fusion coefficient): for all n,p,q∈ N,
Nq n,p :=
∫
SU(2)
χn(g)χp(g)χq(g) dg =
{
1, if |p−q|≤n≤p + q and n + p + q∈ 2N,
0, otherwise.
(13)
Proof. (i) By Theorem 2.2 and χn(cos θ) sin θ = sin((n + 1)θ) (which holds continuously at
θ = 0,π),
∫
SU(2)
χn(g)χm(g) dg = 2 π ∫ π 0 sin((n + 1)θ) sin((m + 1)θ) dθ
= 1 π ∫ π 0 [ cos((n−m)θ) − cos((n + m + 2)θ) ] dθ = δnm.
(ii) By strong induction on m: m = 0 is Un · 1 = Un; m = 1 (n≥ 1) is 2xUn = Un+1 + Un−1;
for m = k + 2 ≤n, substituting Uk+2 = 2xUk+1 −Uk and 2xUn = Un+1 + Un−1 gives
UnUk+2 = Un+1Uk+1 + Un−1Uk+1 −UnUk
=
k+1∑
j=0
Un+k+2−2j +
k+1∑
j=0
Un+k−2j −
k∑
j=0
Un+k−2j =
k+2∑
j=0
Un+k+2−2j,
which is proved formally over Z in Lean 4 (chebU_clebsch_gordan) and holds as a polynomial
identity in R[x]. (iii) Expanding χpχq via (ii) and applying (i) gives Nq n,p = 1 iff n appears in
{|p−q|,|p−q| + 2,...,p + q}.
Theorem 3.2 (All-order translated character convolution). For all n,m ∈ N and every
g∈ SU(2),
(χn ∗χm)(g) =
∫
SU(2)
χn(x) χm(x−1g) dx = δnm n + 1 χn(g). (14)
Proof. Since χn and χm are continuous on compact SU(2), Fubini’s theorem applies to the
product integral against dkdx. Replacing x by k−1xk leaves dx invariant (by bi-invariance
of Haar measure) and leaves χn(k−1xk) = χn(x) invariant (as a class function), while
χm((k−1xk)−1g) = χm(k−1x−1kg) = χm(kgk−1x−1). Averaging over k ∈ SU(2), applying
Fubini, and invoking Theorem 2.3 with a = g and b = x−1 yields
(χn ∗χm)(g) =
∫
SU(2)
χn(x)
(∫
SU(2)
χm(kgk−1x−1) dk
)
dx =
∫
SU(2)
χn(x) χm(g) χm(x−1) m + 1 dx
= χm(g) m + 1 ∫ SU(2) χn(x) χm(x) dx = δnm n + 1 χn(g),
where we used that tr(x) = 2 Re(a) ∈ R for x∈ SU(2), hence tr(x−1) = tr(¯xT ) = tr(x) = tr(x)
and χm(x−1) = χm(x), together with Lemma 3.1(i).
6

--- Page 7 ---
4 Infinite Heat-Kernel Semigroup and Strict Positivity
Theorem 4.1 (Uniform convergence and infinite heat-kernel semigroup). For every t> 0, the
series (4) converges absolutely and uniformly on SU(2) to a smooth, real-valued class function
Kt ∈ C∞(SU(2)) satisfying Kt(g−1) = Kt(g), unit Haar mass ∫ SU(2) Kt(g) dg = 1, and the
semigroup identity
(Ks ∗Kt)(g) =
∫
SU(2)
Ks(x) Kt(x−1g) dx = Ks+t(g) (∀s,t> 0, ∀g∈ SU(2)). (15)
Proof. Since χn(g) = Un(cos θ) = ∑n r=0 ei(n−2r)θ, we have the uniform bound |χn(g)| ≤
n + 1 = dn for all g ∈ SU(2). Hence every term of (4) is bounded in magnitude by
Mn(t) := (n + 1)2e−tn(n+2)/4. For any t > 0, ∑∞ n=0 Mn(t) < ∞ by the ratio test, so the
partial sums K(N) t (g) := ∑N n=0 dne−tcn χn(g) converge uniformly on SU(2) to a continuous class
function Kt; indeed Kt ∈C∞(SU(2)) because every r-th order left-invariant Lie derivative of
χn grows at most polynomially in n (bounded by Cr(n+1)1+r), so the resulting r-th derivative
majorants Cr(n + 1)2+re−tn(n+2)/4 still converge uniformly by the ratio test. Integrating
term-by-term with Lemma 3.1(i) against χ0 ≡ 1 yields
∫
SU(2) Kt(g) dg = d0e−tc0 = 1.
For s,t> 0 and cutoff N, linearity and Theorem 3.2 give
(K(N) s ∗K(N) t )(g) =
N∑
n=0
N∑
m=0
dndme−scn−tcm (χn ∗χm)(g) =
N∑
n=0
dne−(s+t)cn χn(g) = K(N) s+t (g),
using d2 n/(n+1) = dn (formalized algebraically in Lean 4 as heatMode_semigroup). Moreover,
|K(N) s (x)K(N) t (x−1g)|≤ (∑ n≥0 Mn(s) )(∑ m≥0 Mm(t) ) < ∞ uniformly in N and x ∈ SU(2).
Since dg is a finite measure, dominated convergence passes N →∞ inside the Haar integral
and yields (15).
Version 1 proved unit mass
∫
SU(2) Kt(g) dg = 1 but did not establish pointwise positivity
Kt(g) > 0, which is necessary to interpret Kt(g) dg as a genuine probability measure rather
than merely a unit-mass signed density. We close this gap completely by an elementary,
singularity-free Jacobi triple product proof.
Theorem 4.2 (Strict positivity of the SU(2) heat kernel). For every t> 0 and every g∈ SU(2)
with x = 1 2 tr g = cos θ∈ [−1, 1], setting q := e−t/4 ∈ (0, 1), the heat kernel admits the exact
representation
Kt(g) =
[ ∞∏
m=1
(1 −q2m) ( 1 + 2q2m−1x + q4m−2)
] ∞∑
m=1
q2m−2
1 + 2q2m−1x + q4m−2 . (16)
Consequently Kt(g) > 0 for all t > 0 and all g ∈ SU(2), and Kt(g) dg is a strictly positive
smooth probability measure on SU(2).
Proof. Since cn = ((n + 1)2 − 1)/4, setting k = n + 1 ≥ 1 and q = e−t/4 ∈ (0, 1) rewrites (4) as
Kt(cos θ) = q−1
∞∑
k=1
kqk2 Uk−1(cos θ).
Consider the Jacobi theta function ϑ3(θ/2,q) := 1+2 ∑∞ k=1 qk2 cos(kθ). By the classical Jacobi
triple product identity [13, Ch. XXI], valid absolutely and uniformly for |q|< 1 and θ∈ R,
ϑ3(θ/2,q) =
∞∏
m=1
(1 −q2m) ( 1 + 2q2m−1 cos θ + q4m−2) . (17)
7

--- Page 8 ---
For every m≥ 1 and every x = cos θ∈ [−1, 1], the quadratic factor satisfies
1 + 2q2m−1x + q4m−2 ≥ (1 −q2m−1)2 > 0,
and 1 −q2m > 0, so ϑ3(θ/2,q) > 0 everywhere on R and the infinite product converges
uniformly with all θ-derivatives. Differentiating both sides of (17) with respect to θ gives, for
every θ∈ R,
− ∂ ∂θϑ3(θ/2,q) = 2 ∞∑ k=1 kqk2 sin(kθ) = ϑ3(θ/2,q) ∞∑ m=1 2q2m−1 sin θ 1 + 2q2m−1 cos θ + q4m−2 .
For θ ∈ (0,π), dividing both sides by 2q sin θ > 0 yields (16) immediately because
sin(kθ)/ sin θ = Uk−1(cos θ). Since both sides of (16) are continuous functions of
x = cos θ on the entire closed interval [−1, 1] (the series on the right is majorized by∑
m≥1 q2m−2/(1−q)2 <∞), equality extends to the endpoints x = ±1 (θ = 0,π) by continuity.
Every factor in the infinite product and every term in the sum is strictly positive for q∈ (0, 1)
and x∈ [−1, 1], so Kt(g) > 0 everywhere on SU(2). Combined with
∫
SU(2) Kt(g) dg = 1 from
Theorem 4.1, Kt(g) dg is a strictly positive probability measure on SU(2).
Remark 4.3. Identity (16) is additionally verified symbolically as an exact formal power-series
identity in Q[x][[q]] through degree q28 in our zero-float SymPy verifier [7] and numerically
across t∈ [0.25, 4.0] with discrepancy < 10−12 (Figure 2a).
5 Two-Face Migdal Move and Measure-Preserving Gauge
Maps
Theorem 5.1 (Two-face Migdal subdivision move). For all a,b∈ SU(2) and all s,t> 0,
∫
SU(2)
Ks(ax) Kt(x−1b) dx = Ks+t(ab). (18)
Equivalently, reversing the shared edge orientation gives
∫
SU(2) Ks(ax−1) Kt(xb) dx = Ks+t(ab).
Proof. Perform the left-Haar-invariant change of variables y = ax (x = a−1y, x−1b = y−1ab)
and apply Theorem 4.1:
∫
SU(2)
Ks(ax) Kt(x−1b) dx =
∫
SU(2)
Ks(y) Kt(y−1ab) dy = (Ks ∗Kt)(ab) = Ks+t(ab).
The reversed-edge version follows by x↦→x−1 (Haar inversion invariance).
5.1 Regularity-Explicit Finite-Star and Rooted-Tree Measure Preservation
For any finite index set I, write dµI := ⨂ i∈I dgi for the normalized product Haar probability
measure on SU(2)I.
Proposition 5.2 (Arbitrary finite-valence star gauge fixing). Let I be any finite set. The
diffeomorphism ΦI : SU(2) × SU(2)I → SU(2) × SU(2)I defined by
ΦI(x,y) :=
(
x, (x−1yi)i∈I ) , Φ−1 I (u,v) = ( u, (uvi)i∈I ) (19)
preserves the product Haar measure: (ΦI)∗(dg ⊗dµI) = dg ⊗dµI. Moreover, for every
integrable function F ∈L1(SU(2)×SU(2)I,dg⊗dµI; C) (and in particular every continuous or
bounded measurable F) that is invariant under the diagonal left action (x,y) ↦→ (gx, (gyi)i∈I)
for all g∈ SU(2),
∫
SU(2)×SU(2)I
F (x,y) dg(x) dµI(y) =
∫
SU(2)I
F (1,v) dµI(v). (20)
8

--- Page 9 ---
Proof. Explicit left/right inversion Φ−1 I ◦ ΦI = id and ΦI ◦ Φ−1 I = id is immediate (and proved
for any group G in Lean 4 as finiteStarGaugeEquiv). For any non-negative Borel test function
ψ : SU(2) × SU(2)I → [0,∞], Tonelli’s theorem and left-Haar invariance of dµI at each fixed
u∈ SU(2) yield
∫
ψ(Φ−1 I (u,v)) dµI(v) dg(u) =
∫
ψ(u,y) dµI(y) dg(u),
proving (ΦI)∗(dg ⊗ dµI) = dg ⊗ dµI. If F ∈ L1(dg ⊗ dµI) is diagonally left-invariant,
then F (Φ−1 I (u,v)) = F (u · 1, (uvi)i) = F (1,v) for all u,v (finiteStar_diag_inva
riant_slice). By change of variables and Fubini’s theorem,
∫
F (x,y) dg(x) dµI(y) =∫
SU(2)
(∫
SU(2)I F (1,v) dµI(v)
)
dg(u) =
∫
SU(2)I F (1,v) dµI(v) since
∫
SU(2) dg(u) = 1.
Remark 5.3 (Non-integrable functions and totalized Bochner integrals). The L1 hypothesis in
Proposition 5.2 cannot be dropped for classical Lebesgue integrals: if A⊂ SU(2)I is non-Haar-
measurable, F (x,y) = 1A(x−1y) is diagonally invariant but non-measurable. In Mathlib’s
totalized Bochner integral convention, both sides default to 0 for non-integrable F, whereas
every heat-kernel application involves smooth bounded densities F ∈C∞(SU(2) × SU(2)I) ⊂
L1.
Corollary 5.4 (Cyclic three-spoke K3 disk identity). For all fixed boundary arcs a,b,c∈ SU(2)
and face areas t1,t2,t3 > 0,
∫
SU(2)3
Kt1 (xay−1) Kt2 (ybz−1) Kt3 (zcx−1) dxdydz = Kt1+t2+t3 (abc). (21)
Proof. Specialize Proposition 5.2 to I = {1, 2}(Φ(x,y,z) = (x,x−1y,x−1z), Lean 4 threeSpoke
GaugeEquiv). Under (x,y,z) = (u,uv,uw), the three face holonomies conjugate simultaneously
by u (threeSpoke_holonomies_conjugate), so class invariance of Kti removes u identically
(threeSpoke_class_density_factorizes) and reduces (21) to
∫
SU(2)2
Kt1 (av−1) Kt2 (vbw−1) Kt3 (wc) dvdw.
Applying Theorem 5.1 first to w gives Kt2+t3 (vbc) and then to v gives Kt1+t2+t3 (abc) with
the exact noncommutative boundary ordering abc.
Proposition 5.5 (Global rooted spanning-tree vertex coordinate map). Let T be a rooted
spanning tree on a finite vertex set V indexed by {0, 1,...,n} with root 0 and parent function
p : {1,...,n}→{0,...,n} satisfying p(k) <k. Then the triangular map Ψvert T : SU(2)n+1 →
SU(2)n+1 given by
(Ψvert T (x))0 = x0, (Ψvert T (x))k = x−1 p(k)xk (1 ≤k≤n)
is a diffeomorphism preserving ⨂n k=0 dgk, with explicit recursive inverse x0 = v0, xk = xp(k)vk.
Proof. Leftandrightinversionareprovedbystronginductionon k inLean4(vertexTreeGaugeEquiv).
Measure preservation follows by induction on n: splitting off the final coordinate xn applies
left translation by x−1 p(n) (which depends only on (x0,...,xn−1)) to the independent Haar
factor dgn, preserving dgn fiberwise by Tonelli’s theorem.
9

--- Page 10 ---
6 Certified Combinatorial Disks and Original-Edge Tree–
Cotree Closure
A central critique of version 1 was twofold: (1) its abstract cellulation structure enforced only
dual-graph connectedness and |V|−|E| + |F| = 1, which fails to rule out higher-genus maps
padded with 2g isolated dummy vertices or multi-component/pinched boundaries; and (2)
beyond the three-spoke K3 disk, it did not bridge the unreduced original-edge integral over
SU(2)E to the post-gauge-fixed amplitude. We now close both gaps completely.
6.1 Anomaly-Free Combinatorial Disk Cellulations
Definition 6.1 (Certified simple-boundary combinatorial disk cellulation). A certified finite
combinatorial disk cellulation is a tuple C = (H,α,σ,f∞,{tf}f∈Fint ) consisting of:
(D1) A finite nonempty set of half-edges H with a fixed-point-free involution α : H → H
(α2 = id, α(h) ̸= h), whose orbits define the finite edge set E := H/⟨α⟩ (|H| = 2|E|).
(D2) A vertex-rotation permutation σ : H →H whose cycles define the vertex set V := H/⟨σ⟩
(so every vertex has degree ≥ 1; no isolated dummy vertices can exist).
(D3) A face-boundary permutation φ := σ◦α : H →H whose cycles partition into a nonempty
set of bounded interior faces Fint (|Fint|≥ 1) and a single distinguished exterior face
cycle f∞.
(D4) Primal connectedness: the permutation group ⟨σ,α⟩ acts transitively on H (equivalently
the primal graph Gprimal = (V,E) is connected).
(D5) Zero-genus sphere Euler certificate:
|V|−|E| + (|Fint| + 1) = 2 ⇐⇒ |V|−|E| + |Fint| = 1. (22)
(D6) Simple Jordan boundary: the single exterior cycle f∞ has length L ≥ 1 and visits L
distinct boundary vertices V∂ ⊆V along L distinct boundary edges E∂ ⊆E, such that
every e∈E∂ separates f∞ from a face in Fint (no boundary bridges or pinched vertices)
and every internal edge e∈Eint := E\E∂ has both half-edges on faces in Fint.
(D7) Positive face areas tf > 0 for every f ∈Fint.
Lemma 6.2 (Topological adequacy and exact tree–cotree counting). Let C be a certified
simple-boundary combinatorial disk cellulation with V = Vint ⊔V∂, E = Eint ⊔E∂, and
|V∂| = |E∂| = L≥ 1. Then:
(i) The closed orientable combinatorial surface ˆC = (H,α,σ) obtained by capping f∞ has
genus g( ˆC) = 1 − 1 2 (|V|−|E| + |Fint| + 1) = 0 (a combinatorial 2-sphere), so C = ˆC\f∞
is a genuine combinatorial disk with connected internal dual graph Gdual on Fint.
(ii) Interior Euler balance: |Vint| + |Fint| = |Eint| + 1, hence |Vint|≤|Eint|.
(iii) Regime A (fixed boundary arcs): contracting V∂ to a single root vertex produces a
connected graph on |Vint| + 1 vertices with edge set Eint; any spanning tree Tint ⊆Eint of
this contracted graph has |Tint| = |Vint| edges, and its complement Cint := Eint \Tint has
|Cint| = |Fint|− 1 edges and forms a spanning tree T∗ int of the internal dual graph Gdual.
(iv) Regime B (all original edges): choosing any root vertex r∈V∂ and any boundary edge e∗∈
E∂ incident to r, the boundary path P∂ := E∂\{e∗} has L−1 edges, and T := P∂⊔Tint is
a rooted spanning tree of the entire primal graph Gprimal with |T| = |V|−1 = |Vint|+(L−1)
edges. Its cotree E\T = {e∗}⊔Cint has |E\T| = |Fint| edges, consisting of the single
closing boundary edge e∗ together with the dual spanning tree T∗ int of Gdual.
10

--- Page 11 ---
Proof. (i) Transitivity of ⟨σ,α⟩ on H implies ˆC is a connected closed orientable combinatorial
map [10]; by Euler–Poincaré classification its genus is g = 1 − 1 2 (|V|−|E| + |Fint| + 1) = 0.
Since f∞ is a single simple cycle, removing f∞ leaves a connected disk whose interior faces
Fint form a connected dual graph Gdual (no cycle of interior edges can separate two non-
empty subsets of Fint without crossing Eint). (ii) Subtracting |V∂| = |E∂| = L from (22)
gives |Vint|−|Eint| + |Fint| = 1. (iii)–(iv) Since Gprimal is connected and P∂ spans V∂ with
L− 1 edges and no cycles, extending P∂ to a spanning tree T = P∂ ⊔Tint of Gprimal uses
|Tint| = (|V|− 1) − (L− 1) = |Vint| internal edges, which is precisely a spanning tree of
Gprimal/V∂. On the genus-0 sphere ˆC, classical planar tree–cotree duality [10, Ch. 2] states that
E\T is a spanning tree T∗ of the full dual graph ˆGdual on Fint ⊔{f∞}. Because P∂ ⊆T, the
unique edge of E\T incident to f∞ is the boundary edge e∗ (so f∞ is a leaf of T∗ attached via
e∗). Deleting the leaf f∞ and its unique incident dual edge e∗ from T∗ leaves a spanning tree
T∗ int of the internal dual graph Gdual on Fint with edge set Cint = Eint \Tint of size |Fint|− 1.
The integer identities in (ii)–(iv) and concrete disk instances (K3, W4, 2 × 2 grid) are verified
in Lean 4 (disk_euler_total, regimeA_cotree_count, regimeB_tree_and_cotree_counts,
concrete_disks_verified).
6.2 Global Edge-Space Gauge Equivalence and Simultaneous Facial Trans-
port
Fix an arbitrary reference orientation e = (src(e) → dst(e)) for each edge e ∈ E. For a
link configuration U ∈ SU(2)E and any oriented walk w = (s1,...,sm) along edges of C, let
Hw(U) := ∏m r=1 Uϵr er (ϵr = ±1) denote the ordered walk holonomy. For each interior face
f ∈Fint, fix a base vertex vf and write Hf(U) for the cyclic face-boundary holonomy starting
at vf; similarly let H∂(U) be the exterior boundary holonomy along f∞ based at r∈V∂.
Given any vertex gauge field g : V → SU(2), define the gauge-transformed link configuration
(g·U)e := g(src(e)) Ueg(dst(e))−1 (∀e∈E). (23)
Theorem 6.3 (Global edge-space tree–cotree equivalence and simultaneous holonomy trans-
port). Let C be a certified simple-boundary combinatorial disk cellulation, and let T =
P∂ ⊔Tint ⊆ E be a compatible rooted spanning tree (with root r ∈ V∂ and cotree C =
E\T = {e∗}⊔Cint) from Lemma 6.2. For any UT ∈ SU(2)T and v∈V, let gv(UT ) ∈ SU(2)
be the unique ordered product of link variables along the unique T-path from r to v (with
gr(UT ) = 1). Then:
(i) Product-Haar-preserving edge bijection: The map ΨT : SU(2)T × SU(2)C → SU(2)T ×
SU(2)C defined by
ΨT (UT,UC) :=
(
UT,
(
gsrc(e)(UT ) Uegdst(e)(UT )−1) e∈C ) (24)
is a diffeomorphism preserving the product Haar measure dµT ⊗dµC = dµE on SU(2)E ≃
SU(2)T × SU(2)C.
(ii) Simultaneous facial-holonomy transport and tree trivialization: Setting ~U := g(UT ) ·U,
we have ~Ue = 1 identically for every tree edge e∈T and ~Ue = (ΨT (UT,UC))e for every
cotree edge e∈C. Simultaneously, for every interior face f ∈Fint and for the exterior
boundary cycle ∂C based at r,
Hf( ~U) = gvf (UT ) Hf(U) gvf (UT )−1, H∂( ~U) = H∂(U) = ~Uϵ∗ e∗, (25)
where ϵ∗∈{+1,−1} is the orientation sign of e∗ along f∞. Consequently,
∏
f∈Fint
Ktf
(
Hf(U)
)
=
∏
f∈Fint
Ktf
(
Hf(1T,WC)
) (
WC := pr2(ΨT (UT,UC))
)
(26)
is completely independent of the |V|− 1 tree variables UT ∈ SU(2)T.
11

--- Page 12 ---
Proof. (i) The explicit inverse Ψ−1 T (UT,WC) = ( UT, (gsrc(e)(UT )−1Wegdst(e)(UT ))e∈C ) satisfies
Ψ−1 T ◦ ΨT = id and ΨT ◦ Ψ−1 T = id for any group (proved in Lean 4 as edgeTreeCotreeEquiv).
At each fixed UT ∈ SU(2)T, the map on the cotree fiber SU(2)C acts independently on each
factor e∈C by left multiplication by gsrc(e)(UT ) and right multiplication by gdst(e)(UT )−1. By
bi-invariance of Haar measure on SU(2) and Tonelli’s theorem, (ΨT )∗(dµT⊗dµC) = dµT⊗dµC.
(ii) Along every tree edge e = (u → v) ∈ T directed away from r, the path potential
satisfies gv(UT ) = gu(UT )Ue, so (g(UT ) ·U)e = guUeg−1 v = 1 (and similarly if e is directed
toward r; proved in Lean 4 as treeEdge_gauged_to_one). For any connected walk w from u to
v, telescoping adjacent interior factors g(wk)−1g(wk) = 1 yields Hw(g·U) = g(u)Hw(U)g(v)−1
(proved by walk induction in Lean 4 as walkHolonomy_gaugeTransform). For each closed
face walk (u = v = vf), class invariance of Ktf implies Ktf (Hf(U)) = Ktf (Hf( ~U)) =
Ktf (Hf(1T,WC)) (closedWalk_classFn_gauge_invariant). For the boundary cycle f∞
based at r, gr(UT ) = 1 gives H∂(U) = H∂( ~U) = H∂(1T,WC); since every boundary edge
in P∂ = E∂ \{e∗} lies in T and has ~Ue = 1, only the single closing edge e∗ survives, giving
H∂(U) = Wϵ∗ e∗.
6.3 Dual Spanning-Tree Collapse and Exact Original-Edge Area Law
Theorem 6.4 (Original-edge evaluation in Regimes A and B). Let C be a certified simple-
boundary combinatorial disk cellulation with total dimensionless area Ttot = ∑ f∈Fint tf.
(i) Regime A (Fixed boundary arcs b∂ ∈ SU(2)E∂ ): Integrating over all original internal
edge variables Uint ∈ SU(2)Eint yields the exact boundary-conditioned heat kernel
Zint C (b∂) :=
∫
SU(2)Eint
∏
f∈Fint
Ktf
(
Hf(Uint,b∂)
)
dµEint (Uint) = KTtot
(
H∂(b∂)
)
. (27)
(ii) RegimeB(Fulloriginal-edgeintegralwithfreeboundary): Integrating over all original edge
variables U ∈ SU(2)E gives unit partition function Zedge C := ∫ SU(2)E ∏ f∈Fint Ktf (Hf(U)) dµE(U) =
1, strictly positive probability measure dPedge C (U) := ∏ f∈Fint Ktf (Hf(U)) dµE(U), and for
every irreducible label n∈ N, the exact simple-loop area law
Eedge C [ Wn(H∂) ] := ∫ SU(2)E Wn ( H∂(U) ) ∏ f∈Fint Ktf ( Hf(U) ) dµE(U)
= exp

−n(n + 2) 4 ∑ f∈Fint tf

.
(28)
Proof. We prove (i) first; (ii) then follows cleanly.
Proof of (i) (Regime A). Keep b∂ ∈ SU(2)E∂ fixed and choose a boundary-rooted spanning
forest Tint ⊆Eint of Vint from Lemma 6.2(iii). For every boundary vertex v∈V∂, set gv := 1;
for every interior vertex v ∈ Vint, let gv(UTint ) be the unique Tint-path product from the
boundary root of v’s tree component to v. Because gv ≡ 1 on V∂, the gauge transformation
g·(Uint,b∂) leaves every boundary edge be (e∈E∂) strictly unchanged, trivializes every e∈Tint
to 1, and acts as a product-Haar-preserving bijection on SU(2)Eint = SU(2)Tint × SU(2)Cint by
the exact same bi-invariance argument as Theorem 6.3(i). Integrating out UTint ∈ SU(2)Tint
contributes factor 1, leaving an integral over the |Fint|− 1 cotree variables WCint ∈ SU(2)Cint .
By Lemma 6.2(iii), Cint is a spanning tree T∗ int of the internal dual graph Gdual on Fint.
We proceed by induction on |Fint|≥ 1:
• If |Fint| = 1, then Cint = ∅ and every internal edge lies in the boundary-rooted spanning
forest Tint. Because every e ∈ Tint has gauge-fixed link variable ~Ue = 1, any internal
12

--- Page 13 ---
tree-spike excursion along the unique bounded face’s cyclic boundary walk evaluates to 1
and cancels, leaving precisely the cyclic product of the exterior boundary edges H∂(b∂)
(up to cyclic shift/conjugation and overall orientation reversal, both preserved by Kt1 ),
which yields Kt1 (H∂(b∂)).
• If |Fint|≥ 2, the finite tree T∗ int has a leaf face f1 ∈ Fint incident to a unique dual-tree
edge e1 ∈ Cint separating f1 from its unique neighbor f2 ∈ Fint (f2 ̸= f1). Because e1
separates two distinct interior faces, deleting e1 from C merges the two cycles f1,f2 into
a single interior face cycle f1 ∪e1 f2 while leaving V and the simple exterior cycle f∞
untouched (removing e1 cannot disconnect Gprimal since e1 /∈T and T still spans V, nor
create an isolated vertex since e1 is not in the spanning tree T; |E| and |Fint| each drop by
1, preserving |V|−|E| + |Fint| = 1). Thus the merged cellulation C′ = C\{e1} satisfies all
axioms (D1)–(D7) with |F′ int| = |Fint|− 1 and contracted dual spanning tree T∗ int \{e1}. In
the integral, w := We1 enters only the two factors Ktf1 (Hf1 ) and Ktf2 (Hf2 ), once positively and once negatively (as the two half-edges of e1 traverse the oriented face boundaries in
opposite directions). Cyclically shifting both face holonomies by conjugation invariance
writes their product as Ktf1 (Aw) Ktf2 (w−1B) where A and B do not depend on w. By Fubini’s theorem (all factors are bounded continuous) and Theorem 5.1, integrating out
w ∈ SU(2) produces Ktf1 +tf2 (AB), which is precisely the face holonomy of the merged face f1 ∪e1 f2 in C′.
Repeating this |Fint|− 1 times merges all interior faces into a single disk face of area ∑ f∈Fint tf
whose boundary holonomy is H∂(b∂), yielding (27).
Proof of (ii) (Regime B). Applying Theorem 6.3 with T = P∂ ⊔Tint and integrating out
UT ∈ SU(2)T (mass 1) expresses the full-edge integral as
∫
SU(2)
Wn(Wϵ∗ e∗ )


∫
SU(2)Cint
∏
f∈Fint
Ktf
(
Hf(1T,We∗,WCint )
)
dµCint

dWe∗.
The inner integral over WCint is precisely the Regime A gauge-fixed integral with fixed
boundary holonomy H∂ = Wϵ∗ e∗, which equals KTtot (Wϵ∗ e∗ ) by (i). Since Wn(h−1) = Wn(h) and
Kt(h−1) = Kt(h), substituting h = Wϵ∗ e∗ gives
Eedge C [Wn(H∂)] =
∫
SU(2)
Wn(h) KTtot (h) dh.
Strict positivity Ktf > 0 (Theorem 4.2) ensures dPedge C is a strictly positive measure, while
n = 0 (W0 ≡ 1) gives Zedge C = ∫ SU(2) KTtot (h) dh = 1. Finally, expanding KTtot via (4) and
integrating term-by-term (justified by uniform convergence in Theorem 4.1) with Lemma 3.1(i)
yields
∫
SU(2)
χn(h)
n + 1
∞∑
m=0
(m + 1)e−Ttotcm χm(h) dh = n + 1 n + 1e−Ttotcn = exp ( −n(n + 2) 4 Ttot ) ,
establishing (28).
7 Schedule Independence and Closed-Sphere (S2) Comparison
7.1 Explicit Binary Elimination Schedules
Independently of the geometric tree–cotree realization, a binary face-elimination schedule S
over a finite face set Fint is a binary tree whose leaves are labeled by elements of Fint (each
13

--- Page 14 ---
x → 1
v = x−1y
w = x−1z
a (t1)
b (t2)
c (t3)
F1
F2
F3
(a) Cyclic K3 Disk (Regime A: |Tint| = 1, |T * int| = 2)
Tree edge Tint (gauged to 1)
Internal cotree Eint ∖ Tint
F1 F2
F3 F4
r = 0 1 2
3 4 5
6 7 8
(b) 2 × 2 Disk (Regime B: |T| = 8, |T * int| = 3, + e * )
Spanning tree T (|T| = 8, gauged to 1)
Internal cotree Eint ∖ Tint (3 edges)
Closing boundary edge e *  ( ̃Ue * = H∂)
Figure 1: Tree–cotree gauge fixing and dual spanning-tree elimination in Regimes A and B. (a)
Cyclic three-spoke K3 disk (V = 4,E = 6,Fint = 3,Vint = 1,Eint = 3) under fixed boundary
arcs a,b,c: gauging one internal tree spoke x→ 1 leaves |T∗ int| = 2 internal cotree spokes v,w
collapsed via two Migdal moves. (b) 2 × 2 square grid disk (V = 9,E = 12,Fint = 4,L = 8)
under full original-edge integration: the rooted spanning tree T (|T| = 8, green) is trivialized
identically to 1, leaving the closing boundary edge e∗ (~Ue∗ = H∂, blue) and the dual spanning
tree T∗ int (3 red dashed edges) collapsed in order F2 →F4 →F3 →F1 (purple arrows), verified
symbolically with noncommutative words in verify_zero_float.py.
face appearing exactly once). Writing the explicit leaf base case and recursive merge rule
cleanly without notation overloading:
Aleaf(f)(a,b) := Ktf (ab), (29)
Amerge(L,R)(a,b) :=
∫
SU(2)
AL(a,x) AR(x−1,b) dx. (30)
Proposition 7.1 (Schedule evaluation, independence, and consistency with the original-edge
integral). For every certified disk cellulation C:
(i) Every valid binary elimination schedule S covering Fint satisfies AC,S(a,b) = K∑
f ∈Fint tf (ab)
for all a,b∈ SU(2); hence AC,S1 = AC,S2 for any two valid schedules S1,S2.
(ii) Setting a = 1 and b = H∂(b∂), the schedule evaluator agrees identically with the physical
original-edge Regime A amplitude (27):
Zint C (b∂) = AC,S ( 1,H∂(b∂) ) = KTtot ( H∂(b∂) ) .
Proof. (i) Structural induction on S: the leaf case (29) is immediate; at a merge node
merge(L,R), the induction hypotheses give AL(a,x) = KT (L)(ax) and AR(x−1,b) =
KT (R)(x−1b), so (30) evaluates by Theorem 5.1 to KT (L)+T (R)(ab). Because every valid
schedule lists each f ∈Fint once, T (S) = ∑ f∈Fint tf is permutation-invariant (formalized in
Lean 4 as evalScheduleMode_eq_heatMode and schedule_amplitude_invariant). (ii) Compare
directly with Theorem 6.4(i).
7.2 Free-Boundary Disk vs. Closed-Sphere (S2) Simple-Loop Expectation
As noted in the referee review of version 1, the pure exponential area law exp(−cnTin) requires
a free-boundary (or planar R2) exterior: on a compact surface without boundary such as
14

--- Page 15 ---
S2, the exterior cap of finite area Tout > 0 also carries a heat-kernel weight KTout (H−1 ∂ ) that
modifies the Wilson expectation.
Proposition 7.2 (Exact closed-sphere S2 expectation and planar-exterior limit). Let C
be a simple closed loop partitioning the 2-sphere S2 into two certified disk cellulations of
total dimensionless areas Tin > 0 and Tout > 0. Applying Theorem 6.4(i) to both disks
yields the closed-sphere partition function ZS2 (Tin + Tout) =
∫
SU(2) KTin (h)KTout (h−1) dh =
KTin+Tout (I) = ∑∞ k=0(k + 1)2e−(Tin+Tout)ck and the exact normalized Wilson-loop expectation
ES2
[
Wn(C)
]
=
∫
SU(2) Wn(h) KTin (h) KTout (h−1) dh
ZS2 (Tin + Tout)
=
1
n+1
∑∞
q=0
∑∞
p=0(p + 1)(q + 1)Nq n,pe−Tincp−Toutcq
∑∞
k=0(k + 1)2e−(Tin+Tout)ck ,
(31)
where Nq n,p ∈{0, 1} is the Clebsch–Gordan fusion coefficient (13). In the infinite-exterior
(planar R2) limit Tout →∞ at fixed Tin > 0,
lim
Tout→∞
ES2
[
Wn(C)
]
= e−Tincn = Eedge C [ Wn(H∂) ] . (32)
Proof. Applying Theorem 6.4(i) independently to the interior disk (area Tin) and the exterior
disk (area Tout, whose oriented boundary walk reverses C) integrates out all non-loop edges
and leaves an integral over the L shared loop edges b∂ ∈ SU(2)E∂ whose integrand depends
only on the ordered loop holonomy H∂(b∂) = be1 ···beL :
∫
SU(2)E∂
Φ
(
H∂(b∂)
)
dµE∂ (b∂) =
∫
SU(2)
Φ(h) dh
for any integrable Φ, by left/right Haar invariance on the closing edge beL (equivalently
fixing the L− 1 boundary-path edges P∂ to 1 as in Theorem 6.3 and setting h = We∗).
Expanding KTin (h) and KTout (h−1) = KTout (h) via (4) and integrating term-by-term (justified
by uniform Casimir majorants) with Lemma 3.1(iii) immediately gives the numerator of
(31), while Theorem 4.1 at g = I gives ZS2 = KTin+Tout (I) = ∑ k≥0(k + 1)2e−(Tin+Tout)ck . As
Tout →∞, since c0 = 0 and ck ≥c1 = 3/4 > 0 for all k ≥ 1, the denominator converges to
1 + O(e−3(Tin+Tout)/4) → 1. In the numerator, all q≥ 1 terms are O(e−3Tout/4) → 0 uniformly
(by the majorant ∑ p,q(p + 1)(q + 1)e−Tincp−Toutcq ), leaving only q = 0. Since N 0 n,p = δnp, the
q = 0 term equals 1 n+1 (n + 1)e−Tincn = e−Tincn .
8 Formal Verification, Exact Signatures, and Reproducibility
The companion MIT-licensed repository [7] (https://github.com/lluiseriksson/exact
-2d-su2-yang-mills-lean-v2, release tag v1.0.1) provides two independent, CI-executed
machine-verification tiers plus the figure-generation script:
8.1 Tier 1: Standalone Zero-Mathlib Lean 4.36.0 Formalization
The file lean/Exact2DSU2YangMills.lean compiles cleanly under lean-DwarningAsError=true
using Lean 4.36.0 [2] core (Init) only, with zero Mathlib dependency, zero sorry, zero
warnings, zero native_decide, and zero custom axioms. To make the exact formal statements
inspectable directly inside this PDF, representative kernel-checked signatures are shown below:
15

--- Page 16 ---
0.0 0.2 0.4 0.6 0.8 1.0
Class angle θ/π  (1 2tr g = cos θ)
10−14
10−12
10−10
10−8
10−6
10−4
10−2
100
102
Heat kernel density Kt(θ) (log scale)
(a) Strict Positivity of Kt(θ) > 0 via Jacobi Product
t = 0.25
t = 0.5
t = 1
t = 2
t = 4
Haar limit K∞ ≡ 1
0.0 0.5 1.0 1.5 2.0 2.5 3.0
Dimensionless loop area Tin = g2 YMArea(C)
10−5
10−4
10−3
10−2
10−1
100
Normalized Wilson expectation [Wn(C)]
(b) Exact Free-Boundary Area Law vs. Closed S2 Limit
Disk / ℝ2: n = 1 (c1 = 0.75)
Disk / ℝ2: n = 2 (c2 = 2)
Disk / ℝ2: n = 3 (c3 = 3.75)
S2 (Tout = 2): n = 1
S2 (Tout = 8): n = 1
S2 (Tout = 2): n = 2
S2 (Tout = 8): n = 2
Figure 2: (a) Strict pointwise positivity of Kt(θ) > 0 across all class angles θ ∈ [0,π] and
positive times t∈{0.25, 0.5, 1.0, 2.0, 4.0} evaluated by the singularity-free Jacobi triple product
representation (16), agreeing with the character series (4) to < 10−12. (b) Exact free-boundary
disk / R2 simple-loop area law exp(−cnTin) (n = 1, 2, 3) contrasted with exact finite-area
closed-sphere S2 expectations (31) at Tout = 2 (dashed) and Tout = 8 (dotted), illustrating
the quantitative convergence ES2 [Wn(C)] →e−cnTin as Tout →∞.
def edgeTreeCotreeEquiv {V T_idx C_idx : Type}
(pot : (T_idx -> G) -> V -> G) (src dst : C_idx -> V) :
Equiv ((T_idx -> G) x (C_idx -> G)) ((T_idx -> G) x (C_idx -> G))
theorem walkHolonomy_gaugeTransform {V E : Type} (src dst : E -> V)
(g : V -> G) (U : E -> G) {u v : V} {w : List (WalkStep E)}
(hw : IsWalk src dst u v w) :
walkHolonomy (gaugeTransform src dst g U) w =
g u * walkHolonomy U w * (inv (g v))
theorem treeEdge_gauged_to_one {n : Nat} (T : RootedTreeOrder n)
(U_T : Fin n -> G) (j : Fin n) :
let k : Fin (n + 1) := <j.val + 1, Nat.succ_lt_succ j.isLt>
treePotential T U_T (T.parent k) * U_T j * inv (treePotential T U_T k) = one
theorem chebU_clebsch_gordan : forall (m n : Nat) (x : Int), m <= n ->
chebU n x * chebU m x = cgSum n m x
theorem schedule_amplitude_invariant {F : Type} {R : Type u} (M : ExpModel R)
(area : F -> Nat) (S1 S2 : ElimSchedule F)
(hp : ListPerm S1.leaves S2.leaves) (n : Nat) :
evalScheduleMode M area S1 n = evalScheduleMode M area S2 n
Executing lean/AuditAxioms.lean audits all 29 principal declarations across six sections:
• Concrete non-abelian SU(2) subgroup Q8 (2): Q8.q8_nonabelian, Q8.q8_trace_isClassFn.
• Local gauge equivalences (5): threeSpokeGaugeEquiv, threeSpoke_holonomies_conjugate,
threeSpoke_class_density_factorizes, finiteStarGaugeEquiv, finiteStar_diag_invari
ant_slice.
• Global spanning-tree & edge-space transport (7): vertexTreeGaugeEquiv, treePotent
ial_zero, treePotential_step, edgeTreeCotreeEquiv, walkHolonomy_gaugeTransform,
closedWalk_classFn_gauge_invariant, treeEdge_gauged_to_one.
• Combinatorial disk invariants (4): disk_euler_total, regimeA_cotree_count, regimeB_tr
ee_and_cotree_counts, concrete_disks_verified.
16

--- Page 17 ---
• Chebyshev, Clebsch–Gordan & exact moments (6): chebU_one, chebU_neg_one, chebU_
clebsch_gordan, firstRailMoment_closed_form, weylMoment_centralBinom_recurrence,
casimir4_eq_sq_sub_one.
• Modewise heat semigroup & schedule invariance (5): heatMode_semigroup, wilson_tri
vial_normalization, evalScheduleMode_eq_heatMode, schedule_amplitude_invariant,
scheduleOfNonempty_eval.
Every audited declaration depends exclusively on subsets of Lean’s three standard kernel
axioms {propext, Classical.choice, Quot.sound} (with Q8.q8_nonabelian depending on
no axioms at all). Any finite rooted spanning tree T in Theorem 6.3 admits a breadth-first
or depth-first enumeration {0,...,n} with p(k) < k matching RootedTreeOrder, and the
polynomial identity chebU_clebsch_gordan proved for all x∈ Z determines the corresponding
identity in R[x] identically. We emphasize honestly that this zero-Mathlib Lean layer checks the
exact algebraic, group-theoretic, combinatorial, and modewise structures, while real/complex
Lebesgue measure theory, dominated convergence, general planar tree–cotree duality, and
the analytic Jacobi triple product are proved analytically in Sections 2–7 (with Mathlib
measure-theoretic formalization treated separately in [4]).
8.2 Tier 2: AST-Audited Zero-Float Symbolic Verification and CI
The script verification/verify_zero_float.py contains a self-auditing Python AST gate
rejecting any floating-point constant, float()/Float() cast, .evalf()/N() call, or numerical
library import (math, numpy, scipy, mpmath, decimal, random). Under pytest -W error
(7/7 tests passing in GitHub Actions CI on release v1.0.1), it verifies symbolically:
1. First-rail S3 hyperspherical Jacobian moments ∫π/2 0 (cos2 α)k · 2 sin α cos αdα = 1 k+1 for
0 ≤k≤ 12.
2. Exact Weyl moments µ2k = Ck/4k (0 ≤ k ≤ 12) and Chebyshev orthogonality
(2/π)
∫π
0 UnUm sin2 θdθ = δnm for 0 ≤n,m≤ 8.
3. Singularity-free orbital Chebyshev law
∫ 1
0 Um(cos α cos β − (2u − 1) sin α sin β) du =
Um(cos α)Um(cos β)/(m + 1) for 0 ≤m≤ 8, including explicit cos α = ±1 endpoints.
4. Exact formal power-series equivalence of (4) and the Jacobi triple product heat kernel
(16) in Q[x][[q]] through degree q28.
5. Exact noncommutative free-group word transport on both the K3 three-spoke disk
(Regime A) and the 2×2 square grid disk (V = 9,E = 12,Fint = 4, Regime B), confirming
trivialization of all 8 tree edges, simultaneous conjugation of all 4 face holonomies, exact
preservation H∂ = ~Ue∗, and telescopic Migdal collapse along the 3-edge dual spanning
tree F2 →F4 →F3 →F1.
6. Exact S2 Clebsch–Gordan fusion coefficients Nq n,p for 0 ≤n,p,q≤ 4.
9 Scope Limits and Open Frontiers
Within the finite two-dimensional SU(2) heat-kernel lattice model on certified simple-boundary
combinatorial disks, the analytic and original-edge evaluation chain is now closed completely.
The following boundaries remain deliberately outside the scope of this work:
• Non-simple and self-intersecting loops: Loops with transverse crossings require Makeenko–
Migdal crossing/skein identities rather than single-disk Migdal collapse.
17

--- Page 18 ---
• Higher-genus surfaces and continuum measure: Partition functions and loop expectations
on genus-g ≥ 1 compact surfaces (ZΣg (T ) = ∑ n≥0 d2−2g n e−Tcn ) and projective-limit
continuum Yang–Mills measures [3, 12, 8] are not constructed here.
• General compact groups and four dimensions: Extending the explicit S3/Chebyshev
formulas to SU(Nc) (Nc ≥ 3) requires Weyl’s character formula on higher-rank maximal
tori; four-dimensional lattice or continuum Yang–Mills theory is completely outside scope.
References
[1] Daniel Bump. Lie Groups, volume 225 of Graduate Texts in Mathematics. Springer, 2nd
edition, 2013.
[2] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in
Computer Science, pages 625–635. Springer, 2021.
[3] Bruce K. Driver. Yang–Mills theory and the heat equation on compact Lie groups.
Journal of Functional Analysis, 110(1):1–34, 1992.
[4] Lluis Eriksson. A machine-checked exact evaluation of the two-dimensional SU(2) heat-
kernel lattice model on certified finite combinatorial disk cellulations: From Haar measure
to conditioned original-edge amplitudes. AIRR Record ARR-2026-2PB36YR0B89WSB71,
https://airr.science/papers/ARR-2026-2PB36YR0B89WSB71/, 2026.
[5] Lluis Eriksson. Machine-checked positive-area evolution of the infinite SU(2) class
heat kernel and Migdal face amplitudes. AIRR Record ARR-2026-4H8JZ663XA9XCBMN,
https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/, 2026.
[6] Lluis Eriksson. A machine-checked volume-uniform Wilson-loop area law via a formalized
cluster expansion. AIRR Record ARR-2026-2ZQ6F57N2H8MG91V, https://airr.scien
ce/papers/ARR-2026-2ZQ6F57N2H8MG91V/, 2026.
[7] Lluis Eriksson. exact-2d-su2-yang-mills-lean-v2: Standalone Lean 4.36.0 and zero-
float SymPy verification artifact for two-dimensional SU(2) Yang–Mills theory (release
v1.0.1). GitHub repository (MIT license), https://github.com/lluiseriksson/exa
ct-2d-su2-yang-mills-lean-v2, 2026.
[8] Thierry Lévy. Yang–Mills Measure on Compact Surfaces, volume 166 of Memoirs of the
American Mathematical Society. American Mathematical Society, 2003.
[9] A. A. Migdal. Recursion equations in gauge field theories. Soviet Physics JETP, 42:413–
418, 1975.
[10] Bojan Mohar and Carsten Thomassen. Graphs on Surfaces. Johns Hopkins University
Press, 2001.
[11] B. E. Rusakov. Loop averages and partition functions in U(N) gauge theory on two-
dimensional manifolds. Modern Physics Letters A, 5(9):693–703, 1990.
[12] Ambar Sengupta. Gauge theory on compact surfaces. Memoirs of the American Mathe-
matical Society, 126(600), 1997.
[13] E. T. Whittaker and G. N. Watson. A Course of Modern Analysis. Cambridge University
Press, 4th edition, 1927.
18

--- Page 19 ---
[14] Edward Witten. On quantum gauge theories in two dimensions. Communications in
Mathematical Physics, 141(1):153–209, 1991.
19
