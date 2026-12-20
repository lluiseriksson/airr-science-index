# Universal Fractional Triangle-Square Bochner-Bregman Decomposition and Sharp Entropic Ricci Curvature of Complete, Johnson, Grassmann, Halved-Cube, Multipartite, and Bilinear Forms Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/](https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/ARR-2026-4NP808DGZP9JFS3C-v1.pdf](https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/ARR-2026-4NP808DGZP9JFS3C-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4NP808DGZP9JFS3C` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Combinatorics, Functional Analysis, Mathematical Physics
- **Keywords:** entropic Ricci curvature, Erbar-Maas curvature, Bernoulli-Laplace model, Johnson graphs, Grassmann graphs, complete graphs, Bochner-Bregman decomposition, modified log-Sobolev inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.28/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264np808dgzp9jfs3c.v1](https://n2t.net/ark:/77985/a1arr20264np808dgzp9jfs3c.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Fractional Triangle-Square Bochner-Bregman Decomposition and Sharp Entropic Ricci Curvature of Complete, Johnson, Grassmann, Halved-Cube, Multipartite, and Bilinear Forms Graphs. AIRR.SCIENCE, ARR-2026-4NP808DGZP9JFS3C (v1). https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/

```bibtex
@article{arr_2026_4np808dgzp9jfs3c,
  author  = {Lluis Eriksson},
  title   = {{Universal Fractional Triangle-Square Bochner-Bregman Decomposition and Sharp Entropic Ricci Curvature of Complete, Johnson, Grassmann, Halved-Cube, Multipartite, and Bilinear Forms Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4NP808DGZP9JFS3C (v1)},
  url     = {https://airr.science/papers/ARR-2026-4NP808DGZP9JFS3C/},
}
```

## Abstract

We establish a universal algebraic decomposition of the Erbar-Maas entropic Bochner functional B_G for any finite simple graph G=(V,E) whose induced 2-paths (non-adjacent wedges) admit a nonnegative fractional cover w: C_4^ind(G) -> R_{>=0} by induced 4-cycles: B_G(rho,psi) = sum_{e in E(G)} B_{K_2}(e) + sum_{tri in T(G)} B_tri(tri) + sum_{sq in C_4^ind(G)} w(sq) T_sq(rho,psi). Here each triangle excess B_tri(tri) is purely diagonal in edge gradients (psi_b - psi_a)^2, and each 4-cycle excess T_sq(rho,psi) >= 0 is an explicit sum of five nonnegative terms: one squared 4-cycle curl and four logarithmic-mean Bregman divergences D_theta(e_bar || e) (Delta psi_e)^2. Combining this identity with a complete resolution of the associated 3-vertex weighted triangle curvature problem -- proving lambda_tri(M) = lambda_Ber(1/(M+2)) exactly for every real M >= 5 (above the globally unique supercritical pitchfork threshold M_* = 4.8893091238...), together with exact symmetric-dipole evaluations for M in {1,2,3,4} -- we obtain a universal curvature law kappa_EM(G) >= (M+2) kappa_Ber(1/(M+2)) whenever every edge lies in M >= 5 triangles. This yields seven concrete consequences: (1) a self-contained proof of exact curvature kappa_EM(K_n)/lambda_1 = kappa_Ber(1/n) for every integer n >= 7 and exact kappa_EM(K_3)/lambda_1 = kappa_dip(3) = 0.9627109899...; (2) uniform improvement over the Erbar-Maas-Tetali (2015) bound on every Bernoulli-Laplace / Johnson graph J(n,k), proving kappa_EM(J(n,k))/lambda_1 >= kappa_Ber(1/n) = 1/2 + 1/(2 log n) + (log log n + 1)/(2 (log n)^2) + O((log log n)^2 / (log n)^3) for all n >= 7 (with exact improvements also for n in {4,5,6}), strictly beating 1/2 + 1/n with an unbounded Theta(n/log n) gain in excess above 1/2; and (3) explicit logarithmic entropic Ricci curvature bounds across five further classical graph families: Grassmann graphs J_q(n,k) (c_ind = q^2), halved d-cubes (1/2)Q_d (c_ind = 1), complete multipartite (Turan) graphs K_{r x m} (c_ind = m-1), bilinear forms graphs Bil_q(d,e) (c_ind = q^2 - q + 1), and a direct reproof of sharp Hamming tensorization kappa_EM(H(d,q)) = q kappa_Ber(1/q) for q >= 7 (with closure under Cartesian products). We complement these lower bounds with exact Markov-lumping upper ceilings, an antipodal-dipole witness showing kappa_EM(J(4,2))/lambda_1 <= 0.967782 < 1, and an exact zero-overcounting 6-vertex octahedron decomposition of J(n,k) with an algebraic ablation of the Bregman and curl terms. All 56 finite algebraic identities, combinatorial invariants, and rational witnesses are verified in standalone Init-only Lean 4.36.0 (zero sorry, zero forbidden axioms); real-analytic properties and infinite tails are proved analytically in the text, while compact 2D/3D analytic inequalities are certified by an AST-audited zero-float 160-digit mpmath.iv interval certifier.

## Full Text

AIRR.SCIENCE · ARR-2026-4NP808DGZP9JFS3C v1 [math.PR] 13 Dec 2026

Universal Fractional Triangle–Square
Bochner–Bregman Decomposition
and Sharp Entropic Ricci Curvature of Complete,
Johnson, Grassmann,
Halved-Cube, Multipartite, and Bilinear Forms Graphs
Lluís Eriksson∗
December 2026

Abstract
We establish a universal algebraic decomposition of the Erbar–Maas entropic Bochner
functional BG for any finite simple graph G = (V, E) whose induced 2-paths (non-adjacent
wedges) admit a nonnegative fractional cover w : C4ind (G) → R≥0 by induced 4-cycles:
X
X
X
BG (ρ, ψ) =
BK2 (e) +
Btri (△) +
w(□) T□ (ρ, ψ).
e∈E(G)

△∈T (G)

□∈C4ind (G)

Here each triangle excess Btri (△) is purely diagonal in edge gradients (ψb − ψa )2 , and each
4-cycle excess T□ (ρ, ψ) ≥ 0 is an explicit sum of five nonnegative terms: one squared 4-cycle curl
and four logarithmic-mean Bregman divergences Dθ (ē ∥ e)(∆ψe )2 . Combining this identity with
a complete resolution of the associated 3-vertex weighted triangle curvature problem—proving
λ△ (M ) = λBer ( M1+2 ) exactly for every real M ≥ 5 (above the globally unique supercritical
pitchfork threshold M∗ = 4.8893091238 . . .), together with exact symmetric-dipole evaluations
for M ∈ {1, 2, 3, 4}—we obtain a universal curvature law κEM (G) ≥ (M + 2)κBer ( M1+2 )
whenever every edge lies in M ≥ 5 triangles. This yields seven concrete consequences:
1. Self-contained exact curvature of complete graphs Kn for all n ≥ 7 and
K3 : κEM (Kn )/λ1 = κBer (1/n) for every integer n ≥ 7 (giving a self-contained proof
covering all n ≥ 7, including all 6,525 intermediate cases 7 ≤ n ≤ 6531) and exact
κEM (K3 )/λ1 = κdip (3) = 0.9627109899 . . ..
2. Uniform improvement over the Erbar–Maas–Tetali (2015) bound on every
Bernoulli–Laplace / Johnson graph J(n, k): for every n ≥ 7 and every 1 ≤ k ≤ n−1,
n)2 
log log n+1
1
κEM (J(n, k))/λ1 ≥ κBer (1/n) = 12 + 2 log
+ O (logloglog
(with exact
3n
n +
2 log2 n
improvements also for n ∈ {4, 5, 6}), strictly beating the EMT bound 12 + n1 for every
(n, k) with an unbounded Θ(n/ log n)-fold gain in the excess above 12 (e.g. 18.3× at
n = 100, 112.5× at n = 1000, and 785.6× at n = 104 ), and sharpening the implied MLSI,
Talagrand W2 -transport, and Gaussian concentration constants by up to 1.424×.
3. Explicit logarithmic entropic Ricci curvature bounds across five further
classical graph families: all Grassmann graphs Jq (n, k) (cind = q 2 ), halved d-cubes
1
1
2 Qd (cind = 1, κEM /λ1 ≥ κBer ( 2d−2 ) for d ≥ 5), complete multipartite (Turán) graphs
Kr×m (cind = m − 1), bilinear forms graphs Bilq (d, e) (cind = q 2 − q + 1), and a direct
reproof of sharp Hamming tensorization κEM (H(d, q)) = q κBer (1/q) for q ≥ 7 (with
closure under arbitrary Cartesian products).
∗
Independent Research. Companion code, zero-float 160-digit interval certifier, and standalone Init-only
Lean 4.36.0 formalization are publicly archived at https://github.com/lluiseriksson/entropic-ricci-johnsontriangle-square.

1


We complement these lower bounds with exact Markov-lumping upper ceilings, an antipodaldipole witness showing κEM (J(4, 2))/λ1 ≤ 0.967782 < 1, and an exact zero-overcounting
6-vertex octahedron decomposition of J(n, k) together with an algebraic ablation showing
that neither the 4-cycle Bregman divergence nor the equatorial curl terms alone can lift the
local curvature above κBer (1/n). All finite algebraic identities, combinatorial invariants, and
rational witnesses are verified in standalone Init-only Lean 4.36.0 (56/56 theorems, zero
sorry, zero forbidden axioms); real-analytic logarithmic-mean properties and infinite tails are
proved analytically in the text, while the remaining compact 2D/3D analytic inequalities are
certified by an AST-audited zero-float 160-digit mpmath.iv interval certifier.

MSC 2020: 60J27, 05C50, 49Q22, 39B62, 53C21.
Keywords: Entropic Ricci curvature, Bernoulli–Laplace model, Johnson graphs, Grassmann
graphs, complete graphs, Bochner–Bregman decomposition, modified log-Sobolev inequality, Lean 4
formal verification.

Contents
1 Introduction and Main Results
1.1 Background: Entropic Ricci Curvature and Related Literature . . . . . . . . . . .
1.2 Overview of the Fractional Triangle–Square Reduction . . . . . . . . . . . . . . . .

2
2
3

2 Universal Fractional Triangle–Square Bochner–Bregman Theory
2.1 Edge, Triangle, and 4-Cycle Building Blocks . . . . . . . . . . . . . . . . . . . . . .
2.2 Proof of Theorem 1.2 and Exact Octahedron Decomposition . . . . . . . . . . . . .

7
7
9

3 Proof of the Exact 3-Vertex Weighted Triangle Theorem
3.1 Schur Criterion and Symmetric-Coordinate Reduction . . . . . . . . . . . . . . . .
3.2 Part (i): Exact Proof of λ△ (M ) = λBer ( M1+2 ) for All Real M ≥ 5 . . . . . . . . . .
3.3 Parts (ii)–(iii): Exact Pitchfork Threshold M∗ and Exact Small-M Curvatures . .

10
10
11
13

4 Universal Curvature Law and Seven Graph Families

15

5 Upper Bounds, Antipodal Separation, and Octahedral Synergy

18

6 Machine Verification Architecture and Reproducibility

19

7 Open Problems

20

1

Introduction and Main Results

1.1

Background: Entropic Ricci Curvature and Related Literature

In the discrete optimal-transport framework of Maas [7], Erbar–Maas [2], and Mielke [8], a reversible
P
finite Markov chain (V, Q, π) with generator (Lf )(x) = y∈V Q(x, y)(f (y) − f (x)) has entropic
Ricci curvature bounded below by κ ∈ R (written κEM (V, Q, π) ≥ κ) if and only if the relative
entropy Entπ (ρ) is κ-geodesically convex along constant-speed geodesics of the discrete Wassersteinlike metric W. By the discrete Bochner characterization of Erbar–Maas [2, Theorem 4.5], this
global geometric property is equivalent to the pointwise quadratic-form inequality
∀ ρ ∈ RV>0 , ∀ ψ ∈ RV ,

B(ρ, ψ) ≥ κ A(ρ, ψ)

2

(1)


where θ(a, b) := log b−a
b−log a (a ̸= b, θ(a, a) := a) is the logarithmic mean, θ1 = ∂1 θ, θ2 = ∂2 θ, and
A(ρ, ψ) :=

1 X
π(x)Q(x, y) θ(ρx , ρy ) (ψy − ψx )2 ,
2 x,y∈V

B(ρ, ψ) :=

h

1 X
π(x)Q(x, y) −θ(ρx , ρy )(ψy − ψx ) (Lψ)y − (Lψ)x
2 x,y∈V

(2)

i

+ θ1 (ρx , ρy )(Lρ)x (ψy − ψx )2 .

(3)

Positive entropic Ricci curvature κEM > 0 implies the full hierarchy of discrete functional
inequalities [2, 5, 10, 9]: the modified logarithmic Sobolev inequality (MLSI) with constant
2
αMLSI ≥ 2κEM , the Talagrand quadratic transport-entropy inequality W(µ, π)2 ≤ κEM
Entπ (µ),
exponential entropy decay, Poincaré spectral gap λ1 ≥ κEM , and Gaussian concentration.
For a finite simple unweighted graph G = (V, E), we consider the canonical uniform-weight
chain Q(x, y) = 1x∼y with uniform stationary measure π ≡ 1/|V | (so π cancels identically from (1),
and rescaling Q 7→ cQ simply rescales both κEM and λ1 by c). Two benchmark families have
played a central role in the theory since 2012:
• Complete graphs Kn : In unit-weight normalization (λ1 (Kn ) = n), Erbar–Maas [2] and
Mielke [8] established the fundamental two-point Bernoulli curvature
κBer (p) :=

1 1
+ λBer (p),
2 2


θ(1, r)
(1 − p) + pr
r>0
r

λBer (p) := inf

(p ∈ (0, 12 ]),

(4)

and Erbar–Maas–Tetali [3] proved the lower bound κEM (Kn )/λ1 ≥ 12 + n1 . While an
earlier preprint by the author [4] treated the asymptotic regime n ≥ 6532 by global
density-profile analysis, the present paper gives a completely self-contained proof of exact
κEM (Kn )/λ1 = κBer (1/n) for every integer n ≥ 7 (without invoking [4]), together with exact
κEM (K3 )/λ1 = κdip (3).
• Bernoulli–Laplace / Johnson graphs J(n, k): The state space is [n]
k , with A ∼ B
iff |A ∩ B| = k − 1. Under the classical probability-kernel normalization QEMT (A, B) =
1
n
k(n−k) 1A∼B , the spectral gap is λ1 = k(n−k) . Erbar, Maas, and Tetali [3, Theorem 4.2]
proved via non-local coupling and a two-step convexity inequality that


n+2
κEM (J(n, k)) ≥ κEMT (J(n, k)) :=
=
2k(n − k)


1 1
+
λ1 .
2 n


(5)

For the modified logarithmic Sobolev inequality alone (without geodesic convexity in W),
sharper bounds on J(n, k) were obtained directly via martingale and induction methods by
Gao–Quastel [6] and Bobkov–Tetali [1]. For the strictly stronger entropic Ricci curvature
κEM (J(n, k))—which simultaneously governs geodesic convexity of relative entropy, the
evolution variational inequality (EVI), Talagrand’s W-transport inequality, and MLSI—
subsequent local curvature frameworks (Fathi–Maas [5], Salez [10], Rapaport–Samson [9])
did not sharpen the quantitative bound (5) on J(n, k) or yield positive logarithmic lower
bounds for Grassmann graphs Jq (n, k), halved cubes 12 Qd , complete multipartite graphs
Kr×m , or bilinear forms graphs Bilq (d, e).

1.2

Overview of the Fractional Triangle–Square Reduction

The obstruction in (5) and in prior global trace arguments is that BG (ρ, ψ) mixes gradient terms
across adjacent edges via (Lψ)y − (Lψ)x . Our first main discovery is that for a vast class of
graphs—every graph whose induced 2-paths admit a nonnegative fractional cover by induced
4-cycles—all off-diagonal gradient couplings in BG reorganize identically, with zero error and zero
slack, into purely diagonal triangle terms plus nonnegative 5-term 4-cycle curl–Bregman forms.
3


Definition 1.1 (Fractional Induced 4-Cycle Wedge Cover). Let G = (V, E) be a finite simple
graph. An induced P3 (or non-adjacent wedge) is an unordered pair of edges {x, a}, {x, b} ∈ E
sharing a center x with a ̸= b and {a, b} ∈
/ E. Let C4ind (G) denote the set of induced 4-cycles of G.
ind
A nonnegative weighting w : C4 (G) → R≥0 is a fractional induced 4-cycle cover of G if every
induced P3 in G lies in induced 4-cycles of total weight 1:
w(□) = 1

X

∀ induced P3 (a − x − b) in G.

□∈C4ind (G): □⊃(a−x−b)

In particular, if every induced P3 lies in the same number c ≥ 1 of induced 4-cycles, then
w(□) ≡ 1/c is a canonical fractional cover (and if G has no induced P3 , e.g. G = Kn , the empty
cover suffices vacuously).
For any positive (a, b), (c, d) ∈ R2>0 , let
Dθ (c, d) ∥ (a, b) := θ(a, b) + θ1 (a, b)(c − a) + θ2 (a, b)(d − b) − θ(c, d) ≥ 0


(6)

be the Bregman divergence of the concave function (a, b) 7→ θ(a, b).
Theorem 1.2 (Universal Fractional Triangle–Square Bochner–Bregman Decomposition). Let
G = (V, E) be any finite simple graph (unit edge weights Q(x, y) = 1x∼y ) admitting a fractional
induced 4-cycle cover w : C4ind (G) → R≥0 . Then for every ρ ∈ RV>0 and ψ ∈ RV ,
BG (ρ, ψ) =

BK2 (e) +

X

Btri (△) +

X
△∈T (G)

e∈E(G)

w(□) T□ (ρ, ψ),

X

(7)

□∈C4ind (G)

where T (G) is the set of triangles of G, and:
(i) For each edge e = {x, y},
θ(ρx , ρy )2
θ(ρx , ρy ) +
(ρx + ρy ) (ψy − ψx )2 .
2ρx ρy
!

BK2 (e) =

(ii) For each triangle △ = {x, y, z}, the triangle excess is purely diagonal:
X
1
θ(ρa , ρb )2
Btri (△) =
θ(ρa , ρb ) +
ρc (ψb − ψa )2 ,
2 {a,b}⊂{x,y,z}
ρa ρb
!

where {c} = {x, y, z} \ {a, b}.
(iii) For each induced 4-cycle □ = (0, 1, 3, 2) (0 ∼ 1 ∼ 3 ∼ 2 ∼ 0, 0 ̸∼ 3, 1 ̸∼ 2), the 4-cycle
excess is a sum of five explicitly nonnegative terms:
T□ (ρ, ψ) =


1
θ01 + θ23 + θ02 + θ13 (ψ0 + ψ3 − ψ1 − ψ2 )2
2


1h
+ Dθ (ρ2 , ρ3 ) ∥ (ρ0 , ρ1 ) (ψ1 − ψ0 )2 + Dθ (ρ0 , ρ1 ) ∥ (ρ2 , ρ3 ) (ψ3 − ψ2 )2
2
i

+ Dθ (ρ1 , ρ3 ) ∥ (ρ0 , ρ2 ) (ψ2 − ψ0 )2 + Dθ (ρ0 , ρ2 ) ∥ (ρ1 , ρ3 ) (ψ3 − ψ1 )2


≥ 0.
(8)

Theorem 1.2 reduces curvature lower bounds on every 4-cycle-covered graph in which every
edge belongs to M triangles to a single 3-vertex weighted triangle problem. For any real M > 0,
define the 3-vertex weighted triangle curvature constant
θ(ρi , ρj )2
(ρi + ρj + M ρk )(ψj − ψi )2
ρ
ρ
i j
1≤i<j≤3
X

λ△ (M ) :=

inf

ρ∈R3>0
ψ∈R3 \R1

(M + 2)

X
1≤i<j≤3

4

θ(ρi , ρj )(ψj − ψi )2

,

(9)


where {k} = {1, 2, 3} \ {i, j}. Also define the one-dimensional symmetric-dipole triangle branch
θ(1,eu )2
(1 + (M + 1)eu ) + 2(2eu + M )
eu
λsym,△ (M ) := inf
,
u>0
(M + 2)(θ(1, eu ) + 2eu )

(10)

attained at ρ = (1, eu , eu ) and ψ = (0, 1, −1). Notice that for M = 1, 12 + 21 λsym,△ (1) is precisely
the complete-graph dipole constant κdip (3) of K3 .
Theorem 1.3 (Exact 3-Vertex Weighted Triangle Theorem and Pitchfork Bifurcation). The
3-vertex weighted triangle curvature λ△ (M ) satisfies:
(i) Exact Bernoulli regime (all real M ≥ 5): For every real number M ≥ 5,
λ△ (M ) = λBer


1
.
M +2


(ii) Globally unique supercritical pitchfork bifurcation: Along the Bernoulli boundary
ρ1 = ρ2 = 1, ρ3 = et∗ , the transverse second variation ∂hh G1/(M +2) (0, t∗ ) has a globally
unique root M∗ ∈ (0, ∞): it is strictly negative on (0, M∗ ) and strictly positive on (M∗ , ∞),
with
M∗ = 4.8893091238760272010864732408 . . . ∈ (4.889309, 4.889310),
n∗ = M∗ + 2 = 6.8893091238760272010864732408 . . . ∈ (6, 7),
so M = 5 (n = 7) is the sharp integer onset of the exact Bernoulli phase.
(iii) Exact small-integer symmetric-dipole regime (M ∈ {1, 2, 3, 4}): For every M ∈
{1, 2, 3, 4},
λ△ (M ) = λsym,△ (M ),
with 40-digit certified values reported in Table 1.
Combining Theorems 1.2 and 1.3 immediately yields our universal curvature law and its seven
flagship applications.
Theorem 1.4 (Universal Curvature Law and Seven Graph Families). Let G = (V, E) be any
finite simple graph admitting a fractional induced 4-cycle cover in which every edge lies in M ≥ 1
triangles. Then, under unit edge weights Q(x, y) = 1x∼y ,
κEM (G) ≥ (M + 2)


1 1
+ λ△ (M )
2 2


M ≥5

=

(M + 2) κBer


1
.
M +2


(11)

Consequently:
(1) Complete graphs Kn : In a self-contained proof, κEM (Kn )/λ1 = κBer (1/n) holds exactly
for every integer n ≥ 7, and κEM (K3 )/λ1 = κdip (3) = 0.962710989954 . . . is exact. For
n ∈ {4, 5, 6}, κEM (Kn )/λ1 ≥ 12 + 12 λsym,△ (n − 2) (respectively 0.931857, 0.911955, 0.898306).
(2) Bernoulli–Laplace / Johnson graphs J(n, k) (n ≥ 4, 2 ≤ k ≤ n − 2): With M = n − 2
1
n
and cind = 1, under the standard EMT normalization QEMT = k(n−k)
1x∼y (λ1 = k(n−k)
),



2


n)
κBer (1/n) = 1 + 1 + log log2n+1 + O (log log
,
κEM (J(n, k))
2
2 log n
2 log n
log3 n
≥
1 + 1λ
λ1
sym,△ (n − 2) ∈ {0.931857, 0.911955, 0.898306},
2

2

n ≥ 7,
n ∈ {4, 5, 6},

strictly improving the Erbar–Maas–Tetali (2015) bound 12 + n1 for every n ≥ 4 and 2 ≤
k ≤ n − 2, with an unbounded Θ(n/ log n) gain in the excess above 12 (and sharpening the
induced MLSI and Talagrand W-transport constants by a bounded factor reaching 1.424×
near n = 20 and tending to 1 as n → ∞).
5


(3) Grassmann graphs Jq (n, k) (q prime power, 2 ≤ k ≤ n − 2): With cind = q 2 and
m −1
M = [n − k + 1]q + [k + 1]q − q − 3 (where [m]q = qq−1
), κEM (Jq (n, k)) ≥ (M + 2)κBer ( M1+2 )
whenever M ≥ 5 (which holds for all q ≥ 2, n ≥ 4, 2 ≤ k ≤ n − 2).
(4) Halved d-cubes 12 Qd (d ≥ 4): With cind = 1, M = 2d − 4, and λ1 ( 12 Qd ) = 2d − 2 = M + 2,
1
κEM ( 12 Qd )/λ1 ≥ κBer ( 2d−2
) for every d ≥ 5 (and ≥ 0.898306 for d = 4).
(5) Complete multipartite (Turán) graphs Kr×m (r ≥ 3, m ≥ 2): With cind = m − 1,
1
M = (r − 2)m, and λ1 = (r − 1)m, κEM (Kr×m ) ≥ ((r − 2)m + 2)κBer ( (r−2)m+2
) whenever
1
1
(r − 2)m ≥ 5 (and ≥ (M + 2)( 2 + 2 λsym,△ (M )) for (r − 2)m ≤ 4).
(6) Bilinear forms graphs Bilq (d, e) (q prime power, d, e ≥ 2): With cind = q 2 − q + 1 and
M = q d + q e − q − 2, κEM (Bilq (d, e)) ≥ (M + 2)κBer ( M1+2 ) for all (q, d, e) ̸= (2, 2, 2) (and
≥ 6 · 0.898306 = 5.389836 for Bil2 (2, 2)).
(7) Hamming graphs H(d, q) (d ≥ 1, q ≥ 7): With cind = 1, M = q − 2, and λ1 = q, (11)
yields κEM (H(d, q)) = q κBer (1/q) exact, directly reproving sharp tensorization from the
same universal formula.
Finally, we pair these lower bounds with sharp upper bounds and an exact 6-vertex octahedral
analysis of the discarded 4-cycle term T□ on J(n, k).
Theorem 1.5 (Upper Ceilings, Antipodal Separation, and Octahedral Ablation). For every
Bernoulli–Laplace / Johnson graph J(n, k) (n ≥ 4, 2 ≤ k ≤ n − 2):
(i) Exact Markov-lumping upper ceiling: κEM (J(n, k))/λ1 ≤ κBer (k/n) for all 1 ≤ k ≤
n − 1.
(ii) Strict separation below λ1 on the octahedron J(4, 2): At the antipodal-dipole density
8411
and potential ψ = (1, 0, 0, 0, 0, −1),
ρ = (R, 1, 1, 1, 1, R) with R = 5000
0.931856926 . . . ≤

κEM (J(4, 2))
≤ 0.967781995 . . . < 1.
λ1

(iii) Exact zero-overcounting 6-vertex octahedron decomposition and algebraic
ablan  n−k+2
tion: With r = k − 1 and s = n − k − 1, BJ(n,k) decomposes identically over all k−2
4
induced copies of the octahedron J(4, 2):
BJ(n,k) =

1 X (r,s)
B
,
rs (S ,F ) oct (S0 ,F )

(12)

0

(r,s)

where each Boct retains both the twelve 4-cycle Bregman terms rs
2 Dθ (ē ∥ e) (one per edge e,
since the three equatorial 4-cycles partition E(J(4, 2)) disjointly) and the three equatorial
P3
2
curl squares rs
q=1 Θq (Spq − Sp′q ) . Dropping Dθ alone forces the octahedral curvature
2
down to ≤ κBer (1/n) identically for every (n, k) (attained on the antipodal spike ρ =
(et∗ (1/n) , 1, 1, 1, 1, et∗ (1/n) ), ψ = (1, 0, 0, 0, 0, −1), where all three curl squares vanish), while
dropping the curl squares alone leaves the single-vertex spike strictly below κBer (k/n) (e.g.
0.8821 < 0.9246 = κBer (2/10) on J(10, 2)). (Numerical exploration of the joint 5-variable
octahedral form is discussed separately in Remark 5.1 and Open Problem 1.)

6


Table 1: Exact 3-vertex weighted triangle constants λ△ (M ) and 12 + 12 λ△ (M ) certified to 40 digits
(Theorem 1.3), showing the sharp symmetric-dipole values for M ∈ {1, 2, 3, 4} and the exact
Bernoulli phase λBer ( M1+2 ) for M ≥ 5.

2

1
+ 12 λ△ (M )
2

M

n=M +2

Regime

λ△ (M ) (exact)

1
2
3
4

3
4
5
6

Sym. dipole
Sym. dipole
Sym. dipole
Sym. dipole

0.925421979908 0.962710989954 K3 (exact)
0.863713852222 0.931856926111 J(4, 2), K4 , H(d, 4)
0.823910813264 0.911955406632 J(5, 2), K5 , K3×3
0.796611937833 0.898305968916 J(6, k), K6 , 12 Q4 , Bil2 (2, 2)

5
6
8
9
98

7
8
10
11
100

Bernoulli
Bernoulli
Bernoulli
Bernoulli
Bernoulli

0.772696349164
0.743173829624
0.695664618363
0.676181426128
0.366062196466

0.886348174582
0.871586914812
0.847832309182
0.838090713064
0.683031098233

Flagship realizations

K7 (exact), J(7, k), H(d, 7) (exact)
K8 (exact), J(8, k), 21 Q5
K10 (exact), J(10, k), K4×4 , H(d, 10)
K11 (exact), J2 (4, 2)
K100 (exact), J(100, k)

Universal Fractional Triangle–Square Bochner–Bregman Theory

Throughout this section, let G = (V, E) be a finite simple unweighted graph (Q(x, y) = 1x∼y ),
and omit the constant factor π ≡ 1/|V | from both AG and BG :
AG (ρ, ψ) =

θ(ρx , ρy )(ψy − ψx )2 ,

X

(13)

{x,y}∈E

BG (ρ, ψ) =

i

1 X Xh
−θ(ρx , ρy )(ψy − ψx ) (Lψ)y − (Lψ)x + θ1 (ρx , ρy )(Lρ)x (ψy − ψx )2 , (14)
2 x∈V y∼x

where (Lf )x = w∼x (fw − fx ). We first record two elementary identities for the logarithmic mean
b−a
(a, b > 0):
θ(a, b) = log(b/a)
P

θ1 (a, b) a + θ2 (a, b) b = θ(a, b),

θ1 (a, b) + θ2 (a, b) =

θ(a, b)2
.
ab

(15)

The first is Euler’s theorem for homogeneous functions of degree 1; the second follows directly
from θ1 (a, b) = − log(b/a)+(b−a)/a
and θ2 (a, b) = log(b/a)−(b−a)/b
, whose sum is (b−a)(1/a−1/b)
=
(log(b/a))2
(log(b/a))2
(log(b/a))2
2
(b−a)2
(and holds continuously at a = b with value 1).
= θ(a,b)
ab
ab(log(b/a))2

2.1

Edge, Triangle, and 4-Cycle Building Blocks

Lemma 2.1 (Self-Edge Form BK2 ). On a single edge K2 = {x, y},
θ(ρx , ρy )2
θ(ρx , ρy ) +
(ρx + ρy ) (ψy − ψx )2 .
2ρx ρy
!

BK2 (ρ, ψ) =

Proof. In K2 , (Lψ)y − (Lψ)x = −2(ψy − ψx ), so the two ordered pairs (x, y) and (y, x) contribute
2θ(ρx , ρy )(ψy − ψx )2 to the Laplacian term of (14). For the density term, (Lρ)x = ρy − ρx and
(Lρ)y = ρx − ρy , so by (15),
θ1 (ρx , ρy )(ρy − ρx ) + θ2 (ρx , ρy )(ρx − ρy ) = θ1 + θ2 (ρx + ρy ) − 2 θ1 ρx + θ2 ρy


=


θ(ρx , ρy )2
(ρx + ρy ) − 2θ(ρx , ρy ).
ρx ρy

Multiplying by 12 (ψy − ψx )2 and adding 2θ(ρx , ρy )(ψy − ψx )2 yields BK2 . (Formalized in Lean 4
as edge_self_euler_reduction.)
7


Lemma 2.2 (Exact Diagonal Triangle Identity). On any triangle K3 = {x, y, z}, subtracting the
three self-edge forms leaves zero off-diagonal ψ-couplings:
BK3 (ρ, ψ) −

BK2 (e) = Btri ({x, y, z})

X
e⊂{x,y,z}

X
1
θ(ρa , ρb )2
:=
θ(ρa , ρb ) +
ρc (ψb − ψa )2 .
2 {a,b}⊂{x,y,z}
ρa ρb
!

Proof. In K3 , for any edge {a, b} with third vertex c,
(Lψ)b − (Lψ)a = (ψa − ψb ) + (ψc − ψb ) − (ψb − ψa ) + (ψc − ψa ) = −3(ψb − ψa ),


so every edge’s Laplacian term is automatically diagonal: subtracting the self-edge coefficient
−2(ψb − ψa ) leaves −(ψb − ψa ), contributing +θ(ρa , ρb )(ψb − ψa )2 per undirected edge. For the
density excess, subtracting (LK2 ρ) leaves (ρc − ρa ) at a and (ρc − ρb ) at b; by (15),
θ1 (ρa , ρb )(ρc − ρa ) + θ2 (ρa , ρb )(ρc − ρb ) = (θ1 + θ2 )ρc − (θ1 ρa + θ2 ρb ) =

θ(ρa , ρb )2
ρc − θ(ρa , ρb ).
ρa ρb
2

2
b)
Multiplying by 12 (ψb − ψa )2 and adding θ(ρa , ρb )(ψb − ψa )2 gives 12 (θ(ρa , ρb ) + θ(ρρaa,ρ
ρb ρc )(ψb − ψa ) .
(Formalized in Lean 4 as triangle_offdiag_exact_cancellation and triangle_density_
euler_reduction.)

Lemma 2.3 (Exact 5-Term 4-Cycle Curl–Bregman Identity). On the 4-cycle Q2 = (0, 1, 3, 2)
(0 ∼ 1 ∼ 3 ∼ 2 ∼ 0, 0 ̸∼ 3, 1 ̸∼ 2),
BQ2 (ρ, ψ) −

X

BK2 (e) = T□ (ρ, ψ) ≥ 0,

e∈E(Q2 )

where T□ (ρ, ψ) is given by (8).
Proof. Set d01 = ψ1 −ψ0 , d23 = ψ3 −ψ2 , d02 = ψ2 −ψ0 , d13 = ψ3 −ψ1 , and C := ψ0 +ψ3 −ψ1 −ψ2 =
d23 − d01 = d13 − d02 . On Q2 ,
(Lψ)1 − (Lψ)0 = −2d01 + C,

(Lψ)3 − (Lψ)2 = −2d23 − C,

(Lψ)2 − (Lψ)0 = −2d02 + C,

(Lψ)3 − (Lψ)1 = −2d13 − C.

After subtracting the self-edge terms −2de , the two ordered orientations of each edge yield the
exact Laplacian excess
Elap (Q2 ) = C θ23 d23 − θ01 d01 + θ13 d13 − θ02 d02 .


Now apply the elementary quadratic identity (valid for all a, b, x, y ∈ R):
2(y − x)(by − ax) = (a + b)(y − x)2 + (a − b)x2 + (b − a)y 2 .
Applying this to the parallel edge pairs (01, 23) (with y − x = C) and (02, 13) (with y − x = C)
gives
1
1
1
Elap (Q2 ) = (θ01 + θ23 + θ02 + θ13 )C 2 + (θ01 − θ23 )d201 + (θ23 − θ01 )d223
2
2
2
1
1
2
2
+ (θ02 − θ13 )d02 + (θ13 − θ02 )d13 .
2
2
Meanwhile, subtracting the K2 self-edge density terms leaves on edge (0, 1) the exact excess
i
1h
θ1 (ρ0 , ρ1 )(ρ2 − ρ0 ) + θ2 (ρ0 , ρ1 )(ρ3 − ρ1 ) d201 ,
2
and analogously on (2, 3), (0, 2), and (1, 3). Adding 12 (θ01 − θ23 )d201 combines by (6) into
1
2
2 Dθ ((ρ2 , ρ3 )∥(ρ0 , ρ1 ))d01 , and similarly on the remaining three edges. Since θ is jointly cont−1
2
cave on R>0 (as the perspective of the concave function t 7→ log
t ), every Bregman divergence
Dθ ≥ 0, proving T□ ≥ 0. (All algebraic identities are formalized in Lean 4 as square_pair_curl_
identity, square_master_five_term_identity, and square_five_term_nonneg.)
8


2.2

Proof of Theorem 1.2 and Exact Octahedron Decomposition

Proof of Theorem 1.2. In (14), expand (Lψ)x = w∼x (ψw − ψx ) and (Lρ)x = w∼x (ρw − ρx ) for
each ordered edge (x, y) and partition the neighbors w ∼ x into three disjoint classes:
P

1. w = y: these terms sum identically to

P

e∈E(G) BK2 (e) by Lemma 2.1.

P

2. w ∈ N (x) ∩ N (y): each triangle {x, y, w} ∈ T (G) collects all six ordered incidences among
P
its vertices, summing identically to △∈T (G) Btri (△) by Lemma 2.2.
3. w ∈ N (x) \ (N (y) ∪ {y}): each such triple forms an induced P3 (y − x − w). Grouping the
two orientations at x yields an exact sum over all induced P3 ’s of G:
BG −

X

BK2 (e) −

X

Btri (△) =

△∈T

e∈E

X

W (y − x − w),

induced P3 : y−x−w

where the wedge functional W (y − x − w) is given by

1
θ(ρx , ρy ) + θ(ρx , ρw ) (ψy − ψx )(ψw − ψx )
2
1
1
+ θ1 (ρx , ρy )(ρw − ρx )(ψy − ψx )2 + θ1 (ρx , ρw )(ρy − ρx )(ψw − ψx )2 .
2
2

W (y − x − w) :=

Specializing this identity to G = Q2 (which has zero triangles and exactly four induced P3 ’s) and
invoking Lemma 2.3 shows that for every induced 4-cycle □ ∈ C4ind (G),
T□ (ρ, ψ) =

W (γ).

X
induced P3 γ⊂□

Multiplying by w(□) and summing over □ ∈ C4ind (G), the cover condition
w(□) T□ (ρ, ψ) =

X

X

X


w(□) W (γ) =

induced P3 γ □⊃γ

□∈C4ind (G)

□⊃γ w(□) = 1 yields

P

X

W (γ),

induced P3 γ

establishing (7) identically.
Proposition 2.4 (Exact 6-Vertex Weighted Octahedron Decomposition of J(n, k)). For n ≥ 4
and 2 ≤ k ≤ n − 2, set r = k − 1 ≥ 1 and s = n − k − 1 ≥ 1 (so r + s = n − 2). Every pair
(S0 , F ) with S0 ⊂ [n], |S0 | = k − 2, and F ⊂ [n]\ S0 , |F | = 4, induces a 6-vertex octahedron
O(S0 , F ) ∼
= J(4, 2) the weighted
= J(4, 2) consisting of {S0 ∪ P : P ∈ F2 }. Defining on each O ∼
quadratic form
3
2
rs X
Θq Spq − Sp′q
θe (∆ψe ) +
2 e∈E(O)
2 q=1

n
(r,s)
Boct (ρ, ψ) :=

X

2

"

+

X
e={x,y}∈E(O)

#

 rs
θe2
ρx + ρy + sρzup (e) + rρzdn (e) + Dθ (ē ∥ e) (∆ψe )2 , (16)
2ρx ρy
2

where zup (e), zdn (e) are the unique up- and down-triangle neighbors of e in O, Θq = e∈□q θe ,
S1 = ψ0 + ψ5 , S2 = ψ1 + ψ4 , S3 = ψ2 + ψ3 are the three antipodal potential sums (with
vertex antipodal pairs {0, 5}, {1, 4}, {2, 3}), and ē is the unique opposite edge of e in the unique
equatorial 4-cycle containing e (specifically, the three equatorial induced 4-cycles □1 = (1, 2, 4, 3),
□2 = (0, 2, 5, 3), □3 = (0, 1, 5, 4) are pairwise edge-disjoint and partition all 12 edges of O:
|E(□1 )| + |E(□2 )| + |E(□3 )| = 4 + 4 + 4 = 12 = |E(O)|). Then we have the exact zero-overcounting
identity
1 X (r,s)
BJ(n,k) (ρ, ψ) =
B
(ρ, ψ).
rs (S ,F ) oct O(S0 ,F )
P

0

9


Proof. Every edge e = {x, y} of J(n, k) determines x ∩ y (size k − 1) and x ∪ y (size k + 1). To
choose (S0 , F ) containing e, one must remove one element from x ∩ y (k − 1 = r choices for S0 )
and add one element from [n] \ (x ∪ y) (n − k − 1 = s choices for F \ (x△y)), so every edge lies in
exactly rs octahedra. Each up-triangle {x, y, z} (sharing a (k − 1)-set) determines F uniquely (as
(x ∪ y ∪ z) \ S0 once S0 ⊂ x ∩ y ∩ z of size k − 2 is chosen), so it lies in exactly r octahedra; dually,
each down-triangle lies in exactly s octahedra. Finally, each induced 4-cycle in J(n, k) consists
of {S0 ∪ {a, c}, S0 ∪ {a, d}, S0 ∪ {b, c}, S0 ∪ {b, d}}, which determines both S0 and F = {a, b, c, d}
uniquely (multiplicity 1). Inside each octahedron O(S0 , F ), the three equatorial 4-cycles □1 , □2 , □3
partition the 12 edges disjointly (E(O) = E(□1 )⊔E(□2 )⊔E(□3 )), so the sum of T□q over q = 1, 2, 3
P
produces exactly the three curl squares 12 3q=1 Θq (Spq − Sp′q )2 plus exactly twelve Bregman terms
1P
2
e∈E(O) Dθ (ē ∥ e)(∆ψe ) (four from each □q , one per edge of O). Summing (16) over all (S0 , F )
2
and dividing by rs reproduces n2 AJ(n,k) , every self-edge weight rs
rs = 1, every up-triangle weight
s·r
r·s
rs·1
rs = 1, every down-triangle weight rs = 1, and every 4-cycle form rs T□ = T□ , matching
Theorem 1.2 identically. (Formalized in Lean 4 as octahedron_edge_weight_balance.)

3

Proof of the Exact 3-Vertex Weighted Triangle Theorem

We now prove Theorem 1.3 in full rigor. Fix M > 0, set p := M1+2 ∈ (0, 12 ), and let λ ∈ (0, 1) be a
candidate curvature level. Given positive densities (ρ1 , ρ2 , ρ3 ) ∈ R3>0 , define the normalized edge
excesses
ẽij :=


θ(ρi , ρj )2
p(ρi + ρj ) + (1 − 2p)ρk − λ θ(ρi , ρj ),
ρi ρj

{i, j, k} = {1, 2, 3}.

(17)

Then λ△ (M ) ≥ λ holds if and only if the 3-vertex weighted Laplacian Q(ψ) := ẽ12 (ψ2 − ψ1 )2 +
ẽ13 (ψ3 − ψ1 )2 + ẽ23 (ψ3 − ψ2 )2 is positive semidefinite for all ρ ∈ R3>0 .

3.1

Schur Criterion and Symmetric-Coordinate Reduction

Lemma 3.1 (3 × 3 Weighted Laplacian Schur Criterion). For any ẽ12 , ẽ13 , ẽ23 ∈ R satisfying
ẽ12 + ẽ13 > 0, we have Q(ψ) ≥ 0 for all ψ ∈ R3 if and only if
G := ẽ12 ẽ13 + ẽ23 (ẽ12 + ẽ13 ) ≥ 0.

(18)

Proof. Setting x = ψ1 − ψ3 and y = ψ2 − ψ3 gives ψ2 − ψ1 = y − x, and completing the square
yields the exact identity
(ẽ12 + ẽ13 ) Q(ψ) = (ẽ12 + ẽ13 )x − ẽ12 y

2

+ ẽ12 ẽ13 + ẽ23 (ẽ12 + ẽ13 ) y 2 .


(Formalized in Lean 4 as laplacian3_schur_identity and laplacian3_psd_of_schur.)
By S3 -symmetry and scale invariance of (17), we may order 0 < ρ1 ≤ ρ2 ≤ ρ3 and rescale by
√
1/ ρ1 ρ2 to put the densities into symmetric coordinates
(ρ1 , ρ2 , ρ3 ) = (e−h , eh , et ),

0 ≤ h ≤ t < ∞.

(19)

u 2

)
θ(1,r)
x
In these coordinates, θ(1,e
= sinhc2 (u/2) where sinhc(x) := sinh
eu
x , and setting fp (r) :=
r ((1−
p) + pr) and P (u) := θ(1, eu )(fp (eu ) − λ), we obtain the exact factorization:

Lemma 3.2 (Exact Symmetric-Coordinate Factorization and Monotonicity). For all 0 ≤ h ≤
t < ∞ and λ = λBer (p), define p+ := e−h P (t + h) ≥ 0, p− := eh P (t − h) ≥ 0, A := 2(1 −
2 t−h
2p) sinh(h) sinhc2 ( t+h
2 ), and B := 2(1 − 2p) sinh(h) sinhc ( 2 ). Then:
ẽ12 (h, t) = sinhc2 (h) 2p cosh h + (1 − 2p)et − λ sinhc(h),

(20)

ẽ13 (h, t) = p+ + A ≥ 0,

(21)


ẽ23 (h, t) = p− − B.
10


In particular, ẽ13 + ẽ23 = p+ + p− + (A − B) ≥ 0 everywhere (since sinhc is increasing on [0, ∞)),
ẽ12 (h, t) > 0 everywhere for p ∈ (0, 21 ), and whenever ẽ12 ≥ B,
Gp (h, t) ≥ ẽ12 (h, t) (A − B) − AB.

(22)

Proof. Using ρ1 = e−h , ρ2 = eh , ρ3 = et , we write p(ρ1 + ρ3 ) + (1 − 2p)ρ2 = e−h (1 − p) + p et+h +
−h

t 2

,e )
(1 − 2p)(e2h − 1) and multiply by θ(eet−h
= sinhc2 ( t+h
2 ), yielding ẽ13 = p+ + A. Replacing
h 7→ −h yields ẽ23 = p− − B. Since fp ≥ λBer (p), both p+ ≥ 0 and p− ≥ 0; since 0 ≤ t − h ≤ t + h,
A ≥ B ≥ 0. Finally,


Gp (h, t) − ẽ12 (A − B) − AB = p+ (ẽ12 − B) + p− (ẽ12 + A) + p+ p− ≥ 0


whenever ẽ12 ≥ B. (Formalized in Lean 4 as G_monotone_drop_bernoulli_excess.)

3.2

Part (i): Exact Proof of λ△ (M ) = λBer ( M1+2 ) for All Real M ≥ 5

We partition the infinite half-strip {(p, h, t) : 0 < p ≤ 17 , 0 ≤ h ≤ t < ∞} into three regions and
establish Gp (h, t) ≥ 0 unconditionally on each.
Proposition 3.3 (M -Independent Infinite Tail t ≥ 2, All M ≥ 5; and Universal Tail t ≥ 5, All
M ≥ 1). Define g(x) := (x/ sinh x)2 = sinhc(x)−2 for x ≥ 0, and for 0 < h ≤ t set
Φ(h, t) :=

2h
sinhc(h)

t+h
g( t−h
2 ) − g( 2 )

.

x

e
Ber (p)
. Consequently, for all M ≥ 5 (where λ1−2p
≤ 75 λBer ( 17 ) <
(a) For all x ≥ 0, sinhc(x) ≤ 1+x
1.09) and all t ≥ 2, 0 ≤ h ≤ t, we have ẽ12 (h, t) > B(h, t). The same holds for all M ≥ 1
λ
with λ ≤ λsym,△ (M ) (where 1−2p
< 2.78) on t ≥ 5.

(b) For all t ≥ 5 and 0 < h ≤ t, Φ(h, t) < et − 2.78 < et − 1.09 holds purely analytically.
(c) On the parameter-free 2-dimensional triangle {2 ≤ t ≤ 5, 0 ≤ h ≤ t}, zero-float interval
arithmetic certifies Φ(h, t) < et − 1.09 strictly (Pillar 1: 280 adaptive boxes, every box
certified with (et − 1.09)/Φ > 1.00104 > 1).
Hence Gp (h, t) ≥ 0 for all real M ≥ 5 and all t ≥ 2, 0 ≤ h ≤ t (and for all M ≥ 1 on t ≥ 5).
Proof. (a) Let φ(x) := (x − 1)e2x + x + 1. Then φ(0) = φ′ (0) = 0 and φ′′ (x) = 4xe2x ≥ 0 for all
x
−x
ex
x ≥ 0, so φ(x) ≥ 0, which rearranges directly to sinhc(x) = e −e
≤ 1+x
. Dividing ẽ12 − B by
2x
t−h 2
t
t−h
(1 − 2p) sinhc(h)e and using 2 sinh(h)/ sinhc(h) = 2h, sinhc( 2 ) ≤ e , and 2he−h ≤ 2/e gives
ẽ12 − B
λ
2
≥ sinhc(h) −
e−t − 2he−h ≥ 1 − 1.09 e−2 − = 0.1167 . . . > 0
(1 − 2p) sinhc(h)et
1 − 2p
e
for t ≥ 2 and M ≥ 5 (since for p ∈ (0, 21 ), fp (r) > 1 on (0, 1) so λBer (p) = inf r≥1 fp (r) is positive
Ber (p)
and increasing in p, hence p 7→ λ1−2p
is strictly increasing on (0, 12 ) and bounded above on (0, 71 ]
by 75 λBer (1/7) = 1.08177 . . . < 1.09; verified rationally in Lean 4 by analytical_e12_minus_B_
rational_witness). For M ≥ 1 on t ≥ 5, 1 − 2.78e−5 − 2/e > 0.245 > 0.
By Lemma 3.2, once ẽ12 > B, Gp (h, t) ≥ 0 follows from ẽ12 (A − B) ≥ AB, which divides by
(1 − 2p)2 sinhc2 (h)(A − B) to the M -independent inequality et − c ≥ Φ(h, t) (with c = 1.09 for
M ≥ 5, c = 2.78 for M ≥ 1).
t+h
(b) For t ≥ 5 and 0 < h ≤ t, set a = t−h
2 and b = 2 , so b − a = h and g(a) − g(b) =
Rb
2s(s coth s−1)
′
′
> 0. We split into three elementary cases:
a (−g (s)) ds where −g (s) =
sinh2 s

11


t+1
• Case 1 (0 < h ≤ 1): Every s ∈ [a, b] satisfies s ≥ t−1
2 ≥ 2 and s ≤ 2 . Since s coth s − 1 ≥
s
s − 1 ≥ 1 and sinh s ≤ e2 , we have −g ′ (s) ≥ 8s(s − 1)e−2s ≥ 16e−1 e−t . Integrating over
[a, b] (length h) and using sinhc(h) ≥ 1 gives

1
et − 2.78
≥ (et − 2.78) ·
· (16he−1 e−t )
Φ(h, t)
2h
= 8e−1 (1 − 2.78e−t ) ≥ 8e−1 (1 − 2.78e−5 ) > 2.88 > 1.
• Case 2 (1 < h ≤ t and a ≥ 2): Using 4x2 e−2x ≤ g(x) ≤ (1 − e−2x )−2 · 4x2 e−2x , for a ≥ 2 we
have (1 − e−2b )−2 ≤ (1 − e−4 )−2 < 1.038 and
h
g(b)
≤ 1.038 1 +
g(a)
a


2


e−2h ≤ 1.038 1 +

h
2

2

e−2h ≤ 1.038 ·

1
9 −2
e
< 0.32 < ,
4
2

since h 7→ (1 + h/2)e−h is strictly decreasing on [0, ∞). Hence g(a) − g(b) ≥ 12 g(a) ≥
2a2 e−(t−h) . Using sinh h ≥ 12 (1 − e−2 )eh for h ≥ 1 and e2h /h2 ≥ e2 for all h > 0, we obtain
et − 2.78
(1 − e−2 )eh
≥ (et − 2.78) ·
· 2a2 eh−t ≥ 2(e2 − 1)(1 − 2.78e−5 ) > 12.5 > 1.
Φ(h, t)
4h2
• Case 3 (1 < h ≤ t and a < 2): Then b = t−a > t−2 ≥ 3, so g(a)−g(b) > g(2)−g(3) > 0.213.
h
h
1
Furthermore sinh
> 0.45 for all h > 0 (for h ∈ (0, 1], sinh
≥ 2h
≥ 12 ; for h ≥ 4,
2h2
2h2
d sinh h
sinh h
dh ( h2 ) > 0 since h coth h > 2; and Pillar 1 certifies minh∈[1,4] 2h2 > 0.45). Thus
et − 2.78
≥ (e5 − 2.78) · 0.45 · 0.213 > 13.9 > 1.
Φ(h, t)
(c) On {2 ≤ t ≤ 5, 0 ≤ h ≤ t}, Pillar 1 uses adaptive outward-rounded mpmath.iv interval
∈ 21 (−g ′ ([a, b])) on boxes touching
subdivision (using the exact MVT integral enclosure g(a)−g(b)
2h
t
−1.09
> 1.00104 > 1 across all 280 terminal boxes.
h = 0), certifying eΦ(h,t)
Proposition 3.4 (Parameter-Free Small-p Reduction on {0 ≤ h ≤ t ≤ 2}, All M ≥ 98). For
1
every p ∈ (0, 100
] (equivalently every real M ≥ 98) and every 0 ≤ h ≤ t ≤ 2, we have Gp (h, t) > 0.
1
Proof. Because p 7→ λBer (p) is strictly increasing on (0, 12 ), every p ∈ (0, 100
] satisfies λBer (p) ≤
1
98
λ0 := λBer ( 100 ) < 0.36606220 and 1 − 2p ≥ 100 . Dropping the nonnegative terms p(ρi + ρj ) ≥ 0
in (17) gives ẽij (p; h, t) ≥ eij (h, t), where

98
sinhc2 (h)et − λ0 θ12 ,
100


98
e13 :=
sinhc2 t+h
eh − λ0 θ13 ,
2
100
e12 :=

e23 :=


98
sinhc2 t−h
e−h − λ0 θ23 .
2
100

By componentwise monotonicity of G (Lean 4 theorem G_monotone_componentwise), if e12 > 0,
e13 > 0, e12 +e23 > 0, e13 +e23 > 0, and G := e12 e13 +e23 (e12 +e13 ) > 0, then Gp (h, t) ≥ G(h, t) > 0.
Pillar 2 certifies all five strict inequalities across the entire 2D triangle {0 ≤ h ≤ t ≤ 2} in 66
interval boxes (minimum certified margin G > 0.0412).
Proposition 3.5 (Exact t∗ -Parameterized Certification on M ∈ [5, 98], {0 ≤ h ≤ t ≤ 2}).
1 1
For every p ∈ [ 100
, 7 ] (equivalently every real M ∈ [5, 98]) and every 0 ≤ h ≤ t ≤ 2, we have
Gp (h, t) ≥ 0, with equality if and only if (h, t) = (0, t∗ (p)).

12


−t

t

−t

Proof. Write fp (et ) = A(t)+pB(t) with A(t) = 1−et and B(t) = e +et −2 . The unique stationarity
equation fp′ (et∗ ) = 0 solves explicitly in closed form for both p and λBer (p) as elementary functions
of the minimizer t∗ > 0:
p(t∗ ) =

1 − (1 + t∗ )e−t∗
,
(t∗ − 1)et∗ − (t∗ + 1)e−t∗ + 2

λ(t∗ ) = A(t∗ ) + p(t∗ ) B(t∗ ).

(23)

18
Pillar 3 certifies p′ (t∗ ) < 0 on the exact rational interval [tmin , tmax ] = [ 134826
100000 , 5 ], together with
1
1 1
p(tmin ) > 71 and p(tmax ) < 100
, so (23) maps [tmin , tmax ] bijectively onto a strict superset of [ 100
, 7 ].
Changing variables to (t∗ , h, δ) with t = t∗ + δ moves the unique zero curve to the fixed axis
(h, δ) = (0, 0) for every t∗ ∈ [tmin , 2.05].
Local ball certification (Part 3A): Fix any interval sub-slice I = [ta , tb ] ⊂ [tmin , 2.05] and radii
Rh , Rδ > 0, and let t∗ ∈ I be arbitrary. Because G(t∗ ; h, t) is smooth and even in h and satisfies
P (t∗ ) = P ′ (t∗ ) = 0, at (h, δ) = (0, 0) we have G = Gh = Gδ = Ghδ = 0 identically. Applying
Taylor’s theorem with Lagrange remainder to ϕ(s) := G(t∗ ; sh, t∗ + sδ) on s ∈ [0, 1] gives, for some
ξ ∈ (0, 1),

1
1
G(t∗ ; h, t∗ + δ) = Ghh (0, t∗ )h2 + Gtt (0, t∗ )δ 2
2
2
1
1
+ Ghhh (ξh, t∗ + ξδ)h3 + Ghht (ξh, t∗ + ξδ)h2 δ
6
2
1
1
+ Ghtt (ξh, t∗ + ξδ)hδ 2 + Gttt (ξh, t∗ + ξδ)δ 3 .
2
6
For every (h, δ) ∈ [0, Rh ] × [−Rδ , Rδ ] and every t∗ ∈ I, the intermediate point (ξh, t∗ + ξδ) lies
in the uniform box B(I) := [0, Rh ] × [ta − Rδ , tb + Rδ ]. Let Mij (I) be rigorous upper bounds on
|∂hi ∂tj G(t∗ ; h, t)| over (t∗ , h, t) ∈ I × B(I) (computed simultaneously for the entire continuum t∗ ∈ I
by evaluating exact degree-3 bivariate interval jets on the interval arguments p(I), λ(I), [0, Rh ],
and [ta −Rδ , tb +Rδ ]), and let Ghh (I), Gtt (I) be corresponding lower bounds on Ghh (0, t∗ ), Gtt (0, t∗ )
over t∗ ∈ I. Using h3 ≤ Rh h2 , h2 |δ| ≤ Rh |h||δ|, hδ 2 ≤ Rh δ 2 , and |δ|3 ≤ Rδ δ 2 , we obtain the exact
uniform lower bound
G(t∗ ; h, t∗ + δ) ≥ aeff (I) h2 + beff (I) δ 2 − ccross (I) |h||δ|
for every t∗ ∈ I and every (h, δ) ∈ [0, Rh ] × [−Rδ , Rδ ], where
1
1
aeff := Ghh − M30 Rh ,
2
6

1
1
1
beff := Gtt − M12 Rh − M03 Rδ ,
2
2
6

1
ccross := M21 Rh .
2

By completing the square, aeff > 0, beff > 0, and c2cross < 4aeff beff (together with ẽ12 + ẽ13 > 0
on I × B(I)) implies G(t∗ ; h, t∗ + δ) ≥ 0 for every t∗ ∈ I and (h, δ) ∈ [0, Rh ] × [−Rδ , Rδ ], with
equality only at (0, 0). Pillar 3A certifies this continuum condition across all of [tmin , 2.05] in 93
1
1
1
t∗ -slices (with Rh = Rδ = 40
on [tmin , 1.40], 25
on [1.40, 1.60], and 18
on [1.60, 2.05]).
Axis-aligned complement certification (Part 3B): Outside the local rectangles, G(t∗ ; h, δ) is
P
strictly positive. Using 3-variable degree-2 Taylor centered forms G(x) ≥ G(m) − i ri |∂i G(m)| −
1P
2
i,j ri rj maxB |∂ij G|, Pillar 3B certifies G > 0 and ẽ12 + ẽ13 > 0 on the entire axis-aligned
2
complement across [tmin , tmax ] in 8,667 certified boxes.

3.3

Parts (ii)–(iii): Exact Pitchfork Threshold M∗ and Exact Small-M Curvatures

Proof of Theorem 1.3(ii)–(iii). For Part (ii), along h = 0 and t = t∗ (p), we have ẽ13 = ẽ23 = 0,
ẽ13,h = −ẽ23,h = 2(1 − 2p) sinhc2 (t∗ /2), and ẽ13,hh = ẽ23,hh , so the transverse second variation
admits the exact closed form


Ψ(t∗ ) := ∂hh Gp(t∗ ) (0, t∗ ) = 2 ẽ12 (0, t∗ ) ẽ13,hh (0, t∗ ) − ẽ13,h (0, t∗ )2 .
13


(b) Positivity Landscape G1/7(h, t) at Sharp Onset M = 5

(a) Exact 3-Vertex Triangle Phase Diagram

Pure-trig tail t ≥ 2

Symmetric-dipole branch κsym, △ (M)

Unique zero (0, t * (1/7))

Pitchfork M * = 4.8893 (n * = 6.8893)

0.96

12.00

2.0

Certified exact regime M ≥ 5 (n ≥ 7)

0.94
M = 5 (K7)
exact onset

0.92

35.00

0.90
0.88
0.86

4.50
Forbidden (h > t)

1.5

1.80
0.70
0.25

1.0

G1/7(h, t) ≥ 0

K3 exact
(0.9627)

Half-spread h = 12 log(ρ2/ρ1)

Normalized curvature 12 + 12 λ △ (M)

0.98

1 )
Bernoulli branch κBer( M +
2

0.08
Pure trig
tail
(all M ≥ 5)

0.5

0.84

0.02
0.01

0.82

0.0
2

4

6

8

10

12

14

0.00
0.0

Triangle multiplicity parameter M (n = M + 2)

0.5

1.0

1.5

2.0

Symmetric log-ratio t = log(ρ3/√ ρ1ρ2 )

Figure 1: (a) Exact 3-vertex weighted triangle curvature phase diagram 12 + 12 λ△ (M ) vs. M ,
displaying the symmetric-dipole branch (red dashed), the Bernoulli branch (navy solid), the
supercritical pitchfork bifurcation M∗ = 4.889309 . . . (n∗ = 6.889309 . . .), and the certified exact
regime M ≥ 5 (n ≥ 7). (b) Positivity landscape of G1/7 (h, t) at the sharp integer onset M = 5,
showing the unique boundary zero (0, t∗ (1/7)), the certified 3rd-order AM–GM local ball, and the
M -independent pure-trigonometric tail t ≥ 2.
Because t∗ ∈ (0, ∞) parameterizes p ∈ (0, 12 ) (hence M = p1 − 2 ∈ (0, ∞)) strictly monotonically
via (23), global uniqueness and sign change of M∗ follow by verifying five exhaustive regimes of
t∗ ∈ (0, ∞):
1. Small-t∗ regime t∗ ∈ (0, 15 ]: From (23), exact rearrangement gives the pure positive powerseries ratio
t∗ cosh t∗ − sinh t∗
1 − 2p(t∗ ) =
=
t∗ sinh t∗ − cosh t∗ + 1

2m
2m+1
m≥1 (2m+1)! t∗
2m−1 2m .
m≥1 (2m)! t∗

P

P

2m
Since (2m−1)(2m+1)
≤ 32 for all m ≥ 1, we have 1 − 2p(t∗ ) ≤ 23 t∗ for all t∗ > 0, while on (0, 15 ]
3

t∗ /3
the leading terms give 1−2p(t∗ ) ≥ 0.51
> 0.65 t∗ , whence 2ẽ213,h = 8(1−2p)2 sinhc4 (t∗ /2) ≥
t2

p∗

3.38 t2∗ . Meanwhile, 1 − λ(t∗ ) ≤ 1 − 2 p(1 − p) = 1 − 1 − (1 − 2p)2 ≤ (1 − 2p)2 ≤ 49 t2∗ and
(1 − 2p)(et∗ − 1) ≤ 0.74 t2∗ , so ẽ12 (0, t∗ ) ≤ 1.19 t2∗ ; Pillar 5 certifies ẽ13,hh (0, t∗ ) < 0.60 on
[0, 15 ] (20 slices). Hence Ψ(t∗ ) ≤ (2 · 1.19 · 0.60 − 3.38)t2∗ = −1.952 t2∗ < 0 for all t∗ ∈ (0, 15 ].
p

2. Intermediate negative regime t∗ ∈ [ 15 , 133
100 ]: Pillar 5 certifies Ψ(t∗ ) < 0 via adaptive 1D
interval evaluation across 1,110 slices.
135
3. Unique crossing window t∗ ∈ [ 133
100 , 100 ]: Using exact 1D automatic differentiation of Ψ(t∗ )
(via sinhc(0,1,2,3) (t∗ /2) and p′ (t∗ ), λ′ (t∗ )), Pillar 5 certifies Ψ′ (t∗ ) > 6.69 > 0 across 32 slices,
135
133 135
with Ψ( 133
100 ) < 0 < Ψ( 100 ). Thus Ψ has a unique root on [ 100 , 100 ], bracketed by 120 exact
160-digit bisections in M ∈ [4.88, 4.90] to 35 digits:

M∗ = 4.8893091238760272010864732408 . . . ,
1
p∗ =
= 0.145152435755 . . . ,
n∗ = M∗ + 2 = 6.889309123876 . . . .
M∗ + 2
205
4. Certified positive regime t∗ ∈ [ 135
100 , 100 ]: Pillar 3A certifies Ψ(t∗ ) > 0 across the entire interval.

5. Infinite positive tail t∗ ∈ [2, ∞): Letting h → 0+ in Proposition 3.3 gives 12 Ψ(t∗ ) ≥

t∗
4(1 − 2p)2 sinhc4 (t∗ /2) eΦ(0−1.09
+ ,t ) − 1 > 0.
∗
14


Hence Ψ(t∗ ) is strictly negative for all M ∈ (0, M∗ ) and strictly positive for all M ∈ (M∗ , ∞),
establishing global uniqueness.
For Part (iii), fix M ∈ {1, 2, 3, 4} and set λ = λsym,△ (M ). By Proposition 3.3(a)–(b), GM ≥ 0
holds analytically for all t ≥ 5. On the remaining compact region t ≤ 5, reparameterize by
(ρ1 , ρ2 , ρ3 ) = (1, eu−s , eu+s ) with 0 ≤ s ≤ u and u + 3s ≤ 10 (since t = (u + 3s)/2). In
these coordinates, GM (u, s) is strictly even in s and vanishes at the unique symmetric-dipole
minimum (u∗ (M ), 0) where GM (u, 0) = e12 (u, 0) hM (u) with hM (u) := e12 (u, 0) + 2e23 (u, 0) and
1
1
1
, u∗ (M ) + 20
e12 (u, 0) > 0. On the local rectangle [u∗ (M ) − 20
] × [0, 20
], Pillar 4 certifies via 32 × 16
′′
interval-jet subboxes that e12 (u, 0) > 0, hM (u) > 0 (so GM (u, 0) ≥ 0), and ∂ss GM (u, s) > 0 (so
GM (u, s) ≥ GM (u, 0) ≥ 0). On the three axis-aligned complement rectangles, Pillar 4 certifies
GM > 0 and e12 + e13 > 0 (879, 963, 1153, 1692 boxes for M = 1, 2, 3, 4, respectively). Since the
symmetric dipole attains λsym,△ (M ), equality λ△ (M ) = λsym,△ (M ) holds exactly.

4

Universal Curvature Law and Seven Graph Families

Proof of Theorem 1.4. Let G = (V, E) satisfy Theorem 1.2 with every edge lying in M ≥ 1
P
triangles. Dropping the nonnegative 4-cycle term □ w(□)T□ ≥ 0 in (7) gives
BG (ρ, ψ) ≥

X




M
 1+
θe +

2

e={x,y}∈E

=

θe2
2ρx ρy




ρx + ρy +

X


ρz  (∆ψe )2

z∈N (x)∩N (y)


θ(ρa , ρb )2
1
M +2
AG (ρ, ψ) +
ρa + ρb + M ρc (ψb − ψa )2 ,
2
2M △={x,y,z}∈T (G) {a,b}⊂△ ρa ρb
X

X

1
because every edge e = {a, b} appears in M triangles △ ∈ T (G), so M
△∋e (ρa + ρb + M ρc ) =
P
ρa + ρb + c∈N (a)∩N (b) ρc . Applying the definition (9) of λ△ (M ) to each triangle △ ∈ T (G) and
P
P
noting that △∈T (G) e⊂△ θe (∆ψe )2 = M AG (ρ, ψ), we obtain

P

M +2
1
AG (ρ, ψ) +
· (M + 2)λ△ (M ) · M AG (ρ, ψ)
2
2M 

1 1
+ λ△ (M ) AG (ρ, ψ).
= (M + 2)
2 2

BG (ρ, ψ) ≥

(Formalized in Lean 4 as universal_curvature_aggregation.) Applying Theorem 1.3 yields (11).
It remains to verify the combinatorial invariants (M, cind , λ1 ) for each of the seven families:
(1) Complete graphs Kn (n ≥ 3). Kn has no induced P3 (cind = 0), every edge lies in M = n−2
triangles, and λ1 = n = M + 2. For n ≥ 7, (11) yields κEM (Kn )/λ1 ≥ κBer (1/n), matching the twopoint Markov-lumping upper bound κEM (Kn )/λ1 ≤ κBer (1/n) identically. For n = 3, K3 is a single
triangle (M = 1), so Theorem 1.3(iii) yields exact κEM (K3 )/λ1 = κdip (3) = 0.962710989954 . . ..
(2) Bernoulli–Laplace / Johnson graphs J(n, k) (n ≥ 4, 2 ≤ k ≤ n − 2). Every edge
e = {A, B} (|A ∩ B| = k − 1, |A ∪ B| = k + 1) lies in s = n − k − 1 up-triangles (third vertex
(A ∩B)∪{u}, u ∈
/ A ∪B) and r = k −1 down-triangles (third vertex (A ∪B) \ {v}, v ∈ A ∩B), for a
total of M = r+s = n−2 triangles per edge (note that splitting ρx +ρy = α(ρx +ρy )+(1−α)(ρx +ρy )
s
with α = n−2
gives the exact same parameter Mup = Mdn = n − 2 on up- and down-cliques
separately; Lean 4 johnson_equal_split_total_weight). Every induced P3 B − A − C with
B ̸∼ C satisfies |B∩C| = k−2 and has A = (B∩C)∪{i, j}, B = (B∩C)∪{i, u}, C = (B∩C)∪{j, v}
with i, j, u, v distinct; the unique vertex completing an induced 4-cycle is D = (B ∩ C) ∪ {u, v},
1
n
so cind = 1. Rescaling by k(n−k)
(where λ1 = k(n−k)
) yields Theorem 1.4(2). To verify strict
dominance over EMT (5) for every n ≥ 7, note that by the logarithmic–geometric mean inequality

15


θ(1, r) ≥

√

r (r > 0) and AM–GM,

√
θ(1, r) 1 − p
√ +p r
fp (r) = √
r
r


q

≥ 2 p(1 − p) > 2p

∀ p ∈ (0, 12 ), ∀ r > 0,

√

whence κBer (1/n) ≥ 12 + n−1
> 21 + n1 unconditionally for every n ≥ 3 (while for n ∈ {4, 5, 6},
n
Table 1 directly dominates 12 + n1 ). Moreover, from the exact t∗ -parameterization (23), p(t∗ ) =

1+O(t∗ e−t∗ )
log(1/p) 
gives t∗ − 1 = log(1/p) − log log(1/p) − 1 + O loglog(1/p)
and λ(t∗ ) = t1∗ + t∗ (t∗1−1) +
(t∗ −1)et∗
(log log n)2 
log log n+1
1
O(e−t∗ ) = t∗1−1 + O(e−t∗ ), yielding κBer (1/n) = 12 + 2 log
. Table 2
n + 2 log2 n + O
log3 n

and Figure 2 detail the quantitative gains.

(3) Grassmann graphs Jq (n, k) (q prime power, 2 ≤ k ≤ n − 2). Vertices are k-subspaces
of Fnq , adjacent iff dim(U ∩ V ) = k − 1. For an edge (U, V ), let L = U ∩ V (dim k − 1) and
H = U + V (dim k + 1). The k-subspaces containing L form a clique of size [n − k + 1]q , while
those contained in H form a clique of size [k + 1]q ; their intersection consists of all k-subspaces W
with L ⊂ W ⊂ H, whose count is [2]q = q + 1 (including U, V ). Hence every edge lies in
M = [n − k + 1]q − 2 + [k + 1]q − 2 − (q − 1) = [n − k + 1]q + [k + 1]q − q − 3


triangles (reducing to n − 2 at q = 1). For any induced P3 V1 − U − V2 with V1 ̸∼ V2 , we have
dim(V1 ∩ V2 ) = k − 2; quotienting by V1 ∩ V2 reduces to Jq (4, 2), where U = ℓ1 ⊕ ℓ2 , V1 = ℓ1 ⊕ ℓ3 ,
V2 = ℓ2 ⊕ ℓ4 with ℓ1 , . . . , ℓ4 independent lines. A 2-subspace W is adjacent to both V1 and
V2 and non-adjacent to U iff W = ℓ′1 ⊕ ℓ′2 with ℓ′1 ⊂ V1 \ {ℓ1 } (q choices) and ℓ′2 ⊂ V2 \ {ℓ2 }
(q choices). Thus cind = q 2 . (The unit-weight spectral gap of Jq (n, k) is λ1 = [n]q , matching
q[k]q [n − k]q − (q 2 [k − 1]q [n − k − 1]q − 1).)
(4) Halved d-cubes 12 Qd (d ≥ 4). Vertices are even-weight vectors in {0, 1}d , adjacent iff
Hamming distance is 2. For an edge (0, e1 + e2 ), a common neighbor has weight 2 and distance
2 from e1 + e2 , so it must be e1 + ej or e2 + ej (j ≥ 3): hence M = 2(d − 2) = 2d − 4. For an
induced P3 e1 + e2 − 0 − e3 + e4 (disjoint supports, since overlapping supports are adjacent), the
unique common neighbor non-adjacent to 0 is e1 + e2 + e3 + e4 (weight 4), so cind = 1. Since

2
the adjacency matrix is 12 (A2Qd − dI), the spectral gap is λ1 = d2 − (d−2)2 −d = 2d − 2 = M + 2
(Lean 4 halved_cube_spectral_gap_identity).
(5) Complete multipartite (Turán) graphs Kr×m (r ≥ 3, m ≥ 2). Every edge joins vertices
in two distinct parts, so its common neighbors are all vertices in the remaining r − 2 parts:
M = (r − 2)m. Every induced P3 has the form a − x − b with a, b in one part Vp and x in another
part Vq ; a vertex d completes an induced 4-cycle iff d ∈ Vq \ {x}, giving cind = m − 1. The
adjacency eigenvalues are (r − 1)m, 0, and −m, so λ1 = (r − 1)m.
(6) Bilinear forms graphs Bilq (d, e) (d, e ≥ 2). Vertices are d × e matrices over Fq , adjacent
iff rank(A − B) = 1. By translation invariance consider the edge (0, E11 ). A rank-1 matrix B
has rank(B − E11 ) = 1 iff B shares either the row space of E11 (q e − 2 choices) or its column
space (q d − 2 choices), with overlap the q − 2 nonzero scalar multiples of E11 other than E11 itself:
hence M = (q d − 2) + (q e − 2) − (q − 2) = q d + q e − q − 2. For an induced P3 A − 0 − B with
rank(A −B) = 2, changing basis reduces to A = E11 , B = E22 in Bilq (2, 2). A rank-2 matrix
D = ac db has rank(D − E11 ) = rank(D − E22 ) = 1 iff ad − bc = d = a ̸= 0, i.e. bc = a(a − 1)
with a ∈ F×
q . For a = 1, bc = 0 gives 2q − 1 solutions; for each of the q − 2 values a ∈ Fq \ {0, 1},
bc = a(a − 1) ̸= 0 gives q − 1 solutions. Hence cind = (2q − 1) + (q − 2)(q − 1) = q 2 − q + 1 (Lean 4
bilinear_forms_c_ind). (By abelian Fourier analysis on Fd×e
q , the adjacency eigenvalues are
θr = q

d+e−r −q d −q e +1

q−1

for 0 ≤ r ≤ min(d, e), giving unit-weight spectral gap λ1 = θ0 − θ1 = q d+e−1 .)
16


(7) Hamming graphs H(d, q) (d ≥ 1, q ≥ 7). Every edge lies in a unique coordinate clique
Kq (M = q − 2), every induced P3 changes two distinct coordinates and completes to a unique
induced 4-cycle (cind = 1), and λ1 = q = M + 2. Thus (11) yields κEM (H(d, q)) ≥ qκBer (1/q),
matching the single-coordinate projection upper bound identically.
Corollary 4.1 (Closure Under Cartesian Products). If finite simple graphs G1 and G2 each
admit a fractional induced 4-cycle cover, then so does their Cartesian product G1 □G2 : every
induced P3 within a fiber is covered by that fiber’s cover, while every crossing induced P3 of
the form (u1 , v1 ) − (u1 , v2 ) − (u2 , v2 ) (u1 ∼ u2 , v1 ∼ v2 ) lies in the unique induced 4-cycle
{(u1 , v1 ), (u1 , v2 ), (u2 , v2 ), (u2 , v1 )} (weight 1). In particular, Theorem 1.2 applies directly to arbitrary products Kn1 □ · · · □Knd and J(n1 , k1 )□ · · · □J(nd , kd ), providing a purely algebraic derivation
of Erbar–Maas tensorization on this class.

Table 2: Certified lower bounds on normalized entropic Ricci curvature κEM (J(n, k))/λ1 (valid
uniformly for all 1 ≤ k ≤ n − 1) compared against the Erbar–Maas–Tetali (2015) bound 12 + n1 ,
showing the unbounded Θ(n/ log n) excess gain factor (κEM /λ1 − 21 )/(1/n) and the implied MLSI
ratio.
n

This work κEM /λ1 (LB)

EMT (2015) 21 + n1

Excess gain factor

EMT
MLSI ratio αMLSI /αMLSI

4
5
6
7
8
10
12
20
50
100
1,000
10,000

0.9318569261
0.9119554066
0.8983059689
0.8863481746
0.8715869148
0.8478323092
0.8294256366
0.7831480494
0.7187797129
0.6830310982
0.6124900295
0.5785561087

0.7500000000
0.7000000000
0.6666666667
0.6428571429
0.6250000000
0.6000000000
0.5833333333
0.5500000000
0.5200000000
0.5100000000
0.5010000000
0.5001000000

1.727×
2.060×
2.390×
2.704×
2.973×
3.478×
3.953×
5.663×
10.939×
18.303×
112.490×
785.561×

1.242×
1.303×
1.347×
1.379×
1.395×
1.413×
1.422×
1.424×
1.382×
1.339×
1.223×
1.157×

Table 3: Showcase of certified unit-weight entropic Ricci curvature lower bounds across all seven
graph families covered by Theorem 1.4.
Graph family

M

cind

κEM (unit LB)

λ1 (unit)

κEM /λ1 (LB)

Complete K7
Complete K100
Johnson J(4, 2) (Octahedron)
Johnson J(10, 5)
Johnson J(100, 50)
Grassmann J2 (4, 2)
Grassmann J2 (6, 3)
Halved 5-cube 12 Q5
Halved 10-cube 12 Q10
Turán K4×4
Turán K6×5
Bilinear Forms Bil2 (2, 2)
Bilinear Forms Bil2 (3, 3)
Hamming H(d, 10) (all d ≥ 1)

5
98
2
8
98
9
25
6
16
8
20
4
12
8

0
0
1
1
1
4
4
1
1
3
4
3
3
1

6.204437
68.303110
3.727428
8.478323
68.303110
9.218998
20.508753
6.972695
14.256843
8.478323
17.058404
5.389836
11.404786
8.478323

7
100
4
10
100
15
63
8
18
12
25
8
32
10

0.886348 (exact)
0.683031 (exact)
0.931857
0.847832
0.683031
0.614600
0.325536
0.871587
0.792047
0.706527
0.682336
0.673729
0.356400
0.847832 (exact)

17


(b) Unbounded Θ(n/log n) Excess Gain Factor
Excess-above-1/2 gain factor over EMT (2015)

(a) Universal Improvement over EMT (2015) on J(n, k)
1.0

Strict improvement over EMT (2015)
This work: κEM(J(n, k))/λ1 ≥ κBer(1/n)

Normalized curvature κEM/λ1

Erbar–Maas–Tetali (2015): 12 + 1n
Markov-lumping ceiling (k = 2): κBer(2/n)

0.9

J(4, 2) antipodal upper witness (0.9678)

0.8

0.7

0.6

0.5
101

102

103

104

Ground-set size n (log scale)

103

1 − 1/2
Certified excess gain κour/λ1/n

785.6x
(n = 10000)

n
Leading asymptotics 2log
n

112.5x
(n = 1000)

102
18.3x
(n = 100)

101

101

102

103

104

Ground-set size n (log scale)

Figure 2: (a) Normalized entropic Ricci curvature κEM (J(n, k))/λ1 vs. n (log scale), showing
our universal lower bound κBer (1/n) (solid navy) strictly dominating Erbar–Maas–Tetali (2015)
1
1
2 + n (dashed crimson) across all n ≥ 4, alongside the k = 2 Markov-lumping upper ceiling
κBer (2/n) and the J(4, 2) antipodal upper witness (0.9678). (b) Certified excess-above- 12 gain
factor over EMT (2015), confirming the unbounded Θ(n/ log n) asymptotic scaling (reaching
785.6× at n = 104 ).

5

Upper Bounds, Antipodal Separation, and Octahedral Synergy

Proof of Theorem 1.5(i)–(ii). (i) Consider the coordinate projection Π : J(n, k) → {0, 1} defined
by Π(A) := 11∈A . Every A with 1 ∈ A has (n − k) neighbors with 1 ∈
/ B, and every A with 1 ∈
/A
has k neighbors with 1 ∈ B. Thus Π is a strong Markov lumping onto the 2-point Bernoulli chain
with weights (k/n, 1 − k/n) and the exact same spectral gap λ1 . Pulling back the optimal 2-point
density and potential gives κEM (J(n, k))/λ1 ≤ κBer (k/n) identically.
(ii) On the octahedron J(4, 2) (unit weights, λ1 = 4), label the six 2-subsets of {0, 1, 2, 3}
so that 0 = {0, 1} and 5 = {2, 3} are antipodal and 1, 2, 3, 4 form the equatorial 4-cycle. Take
ρ = (R, 1, 1, 1, 1, R) (R > 1) and ψ = (1, 0, 0, 0, 0, −1). Then (Lψ)0 = −4, (Lψ)5 = +4, (Lψ)i = 0
for i ∈ {1, 2, 3, 4}; (Lρ)0 = (Lρ)5 = 4(1 − R) and (Lρ)i = 2(R − 1) for i ∈ {1, 2, 3, 4}. Only the 8
polar edges have ∆ψe ̸= 0 (each with (∆ψe )2 = 1), so A = 8θ(1, R) and
B(ρ, ψ)
2θ1 (R, 1)(1 − R) + θ2 (R, 1)(R − 1)
= 1+
.
4A(ρ, ψ)
4θ(R, 1)
Evaluating at the exact rational witness R = 8411
5000 in 160-digit interval arithmetic (Pillar 5) certifies
κEM (J(4, 2))/λ1 ≤ 0.967781995326 < 1.
(r,s)
(iii) The exact identity (12) is Proposition 2.4. For the algebraic ablation on Boct (with
r = k − 1, s = n − k − 1, r + s = n − 2, and antipodal pairs {0, 5}, {1, 4}, {2, 3}):
• Dropping Dθ alone: Take the antipodal double-spike ρ = (R, 1, 1, 1, 1, R) with antisymmetric
potential ψ = (1, 0, 0, 0, 0, −1). Then S1 = S2 = S3 = 0, so all three equatorial curl
squares vanish identically. Only the 8 polar edges are active, each with densities (R, 1),
(∆ψe )2 = 1, and equatorial triangle neighbors zup (e), zdn (e) ∈ {1, 2, 3, 4} of density 1, giving
ρx + ρy + sρzup + rρzdn = R + (n − 1). Hence the normalized octahedral Rayleigh quotient
n−1
1
equals 12 + 12 θ(1,R)
R ( n + n R) identically, whose infimum over R > 0 is exactly κBer (1/n)
for every (n, k). (Restoring Dθ penalizes every polar edge (0, i) via its oppositely oriented
opposite edge (5 − i, 5) with Dθ ((1, R)∥(R, 1)) = (θ2 (R, 1) − θ1 (R, 1))(R − 1) > 0, lifting this
profile strictly above 1 on J(10, 2).)

18


• Dropping the curl squares alone: Take the single-vertex spike ρ = (R, 1, 1, 1, 1, 1) with
ψ = (1, 0, 0, 0, 0, 0). Only the 4 edges incident to vertex 0 are active, each with densities
(R, 1) and light-light opposite edge (1, 1), so the normalized Rayleigh quotient is 12 +
1 θ(1,R) n−1
1
rs Dθ ((1,1)∥(R,1))
. On J(10, 2) (r = 1, s = 7) at R = et∗ (1/10) , this
2 R ( n + n R) + 2n
θ(1,R)
evaluates to 0.882087 < 0.924557 = κBer (2/10), falling strictly short of the Markov-lumping
2
ceiling (whereas restoring the curl squares adds rs
2 (Θ2 + Θ3 )(1) and lifts the Rayleigh
quotient above 1.33).
Remark 5.1 (Numerical Evidence for Joint Bregman–Curl Synergy in Proposition 2.4). When
both Dθ and the three equatorial curl squares are retained simultaneously in (16), the antipodal
double-spike is penalized by Dθ ((1, R)∥(R, 1)) > 0 and the single-vertex spike is penalized by the
curl squares. By contrast, on the triangular face profile ρ = (R, R, R, 1, 1, 1) with ψ = (1, 1, 1, 0, 0, 0)
(corresponding to vertices {0, 1, 2} sharing an element of F ), all three curl squares vanish, every
active crossing edge has identically oriented opposite edge (R, 1) so Dθ ≡ 0, and every crossing
edge sees exact weight ρx + ρy + sρzup + rρzdn = kR + (n − k) (Lean 4 johnson_face_witness_
balance), matching the exact Markov-lumping ceiling κBer (k/n). Direct numerical minimization
of the 5-variable octahedral form (16) suggests that κBer (k/n) is attained as the global octahedral
minimum on J(n, 2) for n ≥ 10, on J(n, 3) for n ≥ 18, and more generally for n ≥ n∗ (k) ≈ 2.5 k 2 ,
while lifting balanced J(10, 5) from κBer (1/10) = 0.8478 to 0.9534. Proving this rigorously is Open
Problem 1.

6

Machine Verification Architecture and Reproducibility

All results are backed by a three-pillar verification architecture archived in the companion
repository, with a strict division of responsibility between formal algebra, hand-checkable analysis,
and outward-rounded interval arithmetic:
1. Standalone Init-only Lean 4.36.0 kernel (lean/Core.lean, lean/AuditAxioms.lean):
56/56 compiled theorems under -DwarningAsError=true with zero Mathlib dependencies,
zero sorry, zero Classical.choice, and zero Lean.ofReduceBool. Because this kernel
uses only Lean’s Init prelude (no real-analysis library), its scope is strictly the finite
algebraic and combinatorial skeleton: exact polynomial identities for Lemmas 2.1–2.3,
Lemma 3.1, Lemma 3.2, the componentwise monotonicity of Proposition 3.4, the exact
combinatorial invariants of all seven graph families, the octahedron weight-balance identities
of Proposition 2.4, and exact rational dominance witnesses. Real-analytic properties of θ
(concavity, Euler identities, infinite tails) are proved analytically in Sections 2–3.
2. AST-audited zero-float 160-digit interval certifier (src/certify_triangle_square_
curvature.py): verified by AST inspection to contain zero Python float literals and
zero float() calls. Executes all five certification pillars (including the global uniqueness
and strict monotonicity of ∂hh G(0, t∗ ) in Pillar 5) using outward-rounded mpmath.iv arithmetic (high precision 160 dps for exact constants and tables, 24 dps for adaptive 2D/3D
branch-and-bound with exact monotonic sinhc derivatives and degree-2/3 Taylor jets), outputting results/triangle_square_certificate.json with STATUS: PASS_ZERO_FLOAT
and canonical SHA-256
d21f5c805ff17db073ce5c96189094ae4a59bdd9a64437c042f7a228f045128f.

3. Independent pytest -W error suite (tests/test_triangle_square_curvature.py):
independently constructs explicit adjacency graphs for all seven families (K7 , J(6, 3), J2 (4, 2),
1
2 Q5 , K4×4 , Bil2 (2, 2), H(2, 4)), verifies (M, cind , λ1 ) and the exact Bochner–Bregman identity (7) to relative error < 10−12 , runs the AST zero-float and Lean source purity audits,
and checks every pillar of the JSON certificate.
19


7

Open Problems
1. Exact curvature of sparse Bernoulli–Laplace / Johnson graphs via the 6-vertex
octahedron: Prove rigorously from Proposition 2.4 that κEM (J(n, k))/λ1 = κBer (k/n)
exactly for n ≥ Ck 2 (in particular, for the line graphs J(n, 2) of Kn for all n ≥ 10),
harnessing the Bregman–curl synergy analyzed in Remark 5.1.
2. Exact curvature of K4 , K5 , K6 and the octahedron J(4, 2): Close the small remaining
intervals for K4 , K5 , K6 (where our triangle bound is within 0.005 of κdip (n)) and determine
whether the antipodal dipole bound 0.967782 . . . is the exact value of κEM (J(4, 2))/λ1 .
3. Balanced-slice asymptotics of J(2m, m): Determine the exact asymptotic behavior of
1
1 − κEM (J(2m, m))/λ1 as m → ∞; our lower bound gives κEM /λ1 ≥ 12 + 2 log(2m)
+ ···,
1
1
while the full octahedral form (16) suggests 2 + log(2m) + · · · and global upper witnesses
remain strictly below 1.
4. 6-Cycle Bochner–Bregman theory for the random transposition model: Extend
Theorem 1.2 to triangle-free Cayley graphs whose non-commuting wedges close in 6-cycles
(such as Cay(Sn , T )), aiming to improve the Erbar–Maas–Tetali [3, Theorem 5.2] curvature
bound n2 for random transpositions.

References
[1] S. G. Bobkov and P. Tetali, Modified logarithmic Sobolev inequalities in discrete settings, J.
Theoret. Probab. 19 (2006), 289–336.
[2] M. Erbar and J. Maas, Ricci curvature of finite Markov chains via convexity of the entropy,
Arch. Ration. Mech. Anal. 206 (2012), 997–1038.
[3] M. Erbar, J. Maas, and P. Tetali, Discrete Ricci curvature bounds for Bernoulli–Laplace and
random transposition models, Electron. J. Probab. 20 (2015), no. 110, 1–23.
[4] L. Eriksson, Exact entropic Ricci curvature of complete graphs and critical mean-field Potts
dynamics, AIRR Record ARR-2026-6JAJ26C2XC8WYRZZ (2026),
https://airr.science/papers/ARR-2026-6JAJ26C2XC8WYRZZ/.
[5] M. Fathi and J. Maas, Entropic Ricci curvature bounds for discrete interacting systems, Ann.
Appl. Probab. 26 (2016), 1774–1806.
[6] F. Gao and J. Quastel, Exponential decay of entropy in the random transposition and
Bernoulli–Laplace models, Ann. Appl. Probab. 13 (2003), no. 4, 1591–1600.
[7] J. Maas, Gradient flows of the entropy for finite Markov chains, J. Funct. Anal. 261 (2011),
2250–2292.
[8] A. Mielke, Geodesic convexity of the relative entropy in reversible Markov chains, Calc. Var.
Partial Differential Equations 48 (2013), 1–31.
[9] M. Rapaport and P.-M. Samson, Criteria for entropic curvature on graph spaces,
arXiv:2311.12465 (2024).
[10] J. Salez, Sparse expanders have negative curvature, Geom. Funct. Anal. 32 (2022),
1486–1513.

20
