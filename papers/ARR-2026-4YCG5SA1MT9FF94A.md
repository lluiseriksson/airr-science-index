# Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory via Multiscale Dyadic Renormalization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/](https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/ARR-2026-4YCG5SA1MT9FF94A-v1.pdf](https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/ARR-2026-4YCG5SA1MT9FF94A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4YCG5SA1MT9FF94A` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** Lattice Yang-Mills theory, Logarithmic Sobolev inequality, Multiscale dyadic renormalization group, Li-Yau heat-kernel floor, Antiferromagnetic SO(3), Compact Lie groups, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.75/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264ycg5sa1mt9ff94a.v1](https://n2t.net/ark:/77985/a1arr20264ycg5sa1mt9ff94a.v1)

## How to Cite

> Lluis Eriksson (2026). Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory via Multiscale Dyadic Renormalization. AIRR.SCIENCE, ARR-2026-4YCG5SA1MT9FF94A (v1). https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/

```bibtex
@article{arr_2026_4ycg5sa1mt9ff94a,
  author  = {Lluis Eriksson},
  title   = {{Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory via Multiscale Dyadic Renormalization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4YCG5SA1MT9FF94A (v1)},
  url     = {https://airr.science/papers/ARR-2026-4YCG5SA1MT9FF94A/},
}
```

## Abstract

We close the superlinear coupling-exponent gap in all-coupling volume-uniform log-Sobolev inequalities (LSI) for two-dimensional lattice Yang-Mills theory on open boxes Lambda_L = {0,...,L}^2 with Wilson action. Prior single-scale block-disintegration arguments by Piazza and Shen (2026) and Eriksson (2026a) established volume-uniform bounds of the form C_LS(mu_{L,G,beta}) <= exp(C_G beta^2 log(2+|beta|)), whereas single-plaquette center-vacuum metastability lower bounds grow exponentially linearly in |beta| for SU(N) (N >= 5, beta >= beta_0(N)) and antiferromagnetic SU(3) (beta <= -beta_0). We introduce a multiscale dyadic renormalization group (RG) disintegration proving the linear-exponent upper bound C_LS(mu_{L,G,beta}) <= exp(C_G (1 + |beta|)) for all L >= 1 and all beta >= 0 on every compact connected matrix Lie group G subset U(d) equipped with the bi-invariant Hilbert-Schmidt metric, and for all beta in R whenever -I in G, G = SU(N) (N >= 2), or G = SO(3). The proof combines: (i) a Haar-averaged corollary of the Li-Yau parabolic Harnack inequality yielding an explicit heat-kernel floor p_t(U) >= (2Dt/(diam(G)^2+2Dt))^{D/2} e^{-D/2} exp(-diam(G)^2/(4t)), paired with a Binomial-Mixture/Paley-Zygmund lower bound that eliminates exponential p_0^k loss and gives osc(log w_beta^{*k}) <= A_0(G)|beta|/k + D log(2+|beta|) + B_0(G); (ii) a top-down balanced binary block partition of Lambda_L valid for every L >= 1, together with exact non-abelian p x q RG marginalization and a Pinsker-Young one-scale LSI recurrence whose per-scale exponents sum as the convergent geometric series sum_{k=1}^M 4^{-(k-1)} < 4/3 (giving leading exponent (8d + (19/3) A_0(G))|beta| + O_G(log^2(2+|beta|))); and (iii) explicit Poisson-summation minorizations for U(1) and SU(2) (two-regime for SU(2)) yielding explicit leading linear coefficients 217|beta| and 2645|beta|. Modulo cited classical theorems (Li-Yau heat-kernel bounds, Otto-Villani/Bobkov-Gentil-Ledoux T_2, Holley-Stroock perturbation, and Pinsker's inequality), complete proofs of all supporting analytic inputs -- including heat-kernel minorization, Laplace bounds, uniform C^2 mixing, a compact-Riemannian random-scan Glauber Dobrushin-LSI theorem, and single-plaquette metastability lower bounds -- are provided in the paper and Appendix A. Combining our upper bound with the metastability lower bounds establishes the sharp exponential growth order log sup_{L >= 1} C_LS(mu_{L,SU(N),beta}) = Theta_N(beta) for all N >= 5 and beta >= beta_0(N), and log sup_{L >= 1} C_LS(mu_{L,SU(3),beta}) = Theta(|beta|) for beta <= -beta_0. Finally, we resolve the antiferromagnetic SO(3) regime (beta <= 0): using classical Bessel index monotonicity I_j(x) > I_{j+1}(x) (with a one-line ODE proof), we obtain |hat{w}_{-b}(j)| <= (2j+1)^{-1} uniformly in b >= 0, forcing constant-scale 3x3 random-scan Glauber mixing uniformly for all beta <= 0 and the fully explicit non-asymptotic bound C_LS(mu_{L,SO(3),beta}) <= 3e7 (1+|beta|)^4 exp(36|beta|). The discrete combinatorial and telescoping backbones -- together with cleared-denominator integer-arithmetic checks whose numerical bracket parameters are free Nat hypotheses not discharged in Lean -- are formalized in standalone pure-Init Lean 4.36.0 (47 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool); all real-number and transcendental inequalities (including every Lean bracket parameter) are certified exclusively by a 50-digit outward-rounded interval and exact-rational verifier (2,853 checks, AST_AUDIT = (0,0,0), 7/7 pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4YCG5SA1MT9FF94A v1 [Mathematical physics] 11 Dec 2026

Linear-Exponent All-Coupling Log-Sobolev
Inequalities for Two-Dimensional Lattice Yang–Mills
Theory via Multiscale Dyadic Renormalization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

Abstract
We close the superlinear coupling-exponent gap in all-coupling volume-uniform log-Sobolev
inequalities (LSI) for two-dimensional lattice Yang–Mills theory on open boxes ΛL = {0, . . . , L}2
with Wilson action. Prior single-scale block-disintegration arguments by Piazza and Shen
(2026) and Eriksson (2026a) established volume-uniform bounds of the form CLS (µL,G,β ) ≤
exp(CG β 2 log(2 + |β|)), whereas single-plaquette center-vacuum metastability lower bounds
grow exponentially linearly in |β| for SU(N ) (N ≥ 5, β ≥ β0 (N )) and antiferromagnetic SU(3)
(β ≤ −β0 ). We introduce a multiscale dyadic renormalization group (RG) disintegration
proving the linear-exponent upper bound

CLS (µL,G,β ) ≤ exp CG (1 + |β|)
(∀L ≥ 1)
for all β ≥ 0 on every compact connected matrix Lie group G ⊂ U(d) equipped with the
bi-invariant Hilbert–Schmidt metric, and for all β ∈ R whenever −I ∈ G, G = SU(N ) (N ≥ 2),
or G = SO(3). The proof combines: (i) a standard Haar-averaged corollary of the Li–Yau
parabolic Harnack inequality yielding an explicit heat-kernel floor pt (U ) ≥ (2Dt/(diam(G)2 +
2Dt))D/2 e−D/2 exp(− diam(G)2 /(4t)), paired with a Binomial-Mixture/Paley–Zygmund lower
bound that eliminates exponential pk0 loss and gives osc(log wβ∗k ) ≤ A0 (G)|β|/k+D log(2+|β|)+
B0 (G); (ii) a top-down balanced binary block partition of ΛL valid for every L ≥ 1, together
with exact non-abelian p × q RG marginalization and a Pinsker–Young
PMone-scale LSI recurrence
whose per-scale exponents sum as the convergent geometric series k=1 4−(k−1) < 43 ; and (iii)
explicit Poisson-summation minorizations for U(1) and SU(2) (two-regime for SU(2)) yielding
explicit leading linear coefficients 217|β| and 2645|β| (with non-explicit OG (log2 (2 + |β|)) remainders). Modulo cited classical theorems (Li–Yau heat-kernel bounds, Otto–Villani/Bobkov–
Gentil–Ledoux T2 , Holley–Stroock perturbation, and Pinsker’s inequality), complete proofs
of all supporting analytic inputs—including heat-kernel minorization, Laplace bounds, uniform C 2 mixing, a compact-Riemannian random-scan Glauber Dobrushin–LSI theorem, and
single-plaquette metastability lower bounds—are provided in the paper and Appendix A.
Combining our upper bound with the metastability lower bounds establishes the sharp exponential growth order log supL≥1 CLS (µL,SU(N ),β ) = ΘN (β) for all N ≥ 5 and β ≥ β0 (N ), and
log supL≥1 CLS (µL,SU(3),β ) = Θ(|β|) for β ≤ −β0 . Finally, we resolve the antiferromagnetic
SO(3) regime (β ≤ 0): using classical Bessel index monotonicity Ij (x) > Ij+1 (x) (with a
one-line ODE proof), we obtain |ŵ−b (j)| ≤ (2j + 1)−1 uniformly in b ≥ 0, forcing constant-scale
3 × 3 random-scan Glauber mixing uniformly for all β ≤ 0 and the fully explicit non-asymptotic
bound CLS (µL,SO(3),β ) ≤ 3 · 107 (1 + |β|)4 e36|β| . The discrete combinatorial and telescoping
backbones—together with cleared-denominator integer-arithmetic checks whose numerical
bracket parameters are free N hypotheses not discharged in Lean—are formalized in standalone
pure-Init Lean 4.36.0 (47 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool);
all real-number and transcendental inequalities (including every Lean bracket parameter) are
certified exclusively by a 50-digit outward-rounded interval and exact-rational verifier (2,853
checks, AST_AUDIT = (0,0,0) excluding Python IEEE-754 float and math).

1


Contents
1 Introduction and Main Results
1.1 Geometric Setup and Normalization Conventions . . . . . . . . . . . . . . . . . . .
1.2 Statements of the Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Proof of Theorem 1.1: Li–Yau Floor and Binomial-Mixture Decay

5

3 Proof of Theorem 1.2 and Corollary 1.3: Multiscale Dyadic RG
3.1 Top-Down Balanced Binary Partition for All L ≥ 1 . . . . . . . . . . . . . . . . . .
3.2 Exact Non-Abelian RG Marginalization for Arbitrary Rectangular Merges . . . . .
3.3 General Pinsker–Young One-Scale LSI Recurrence . . . . . . . . . . . . . . . . . .
3.4 Completion of the Proof of Theorem 1.2 and Corollary 1.3 . . . . . . . . . . . . . .

7
7
7
8
9

4 Proof of Theorem 1.4: Explicit Leading-Exponent Poisson Bounds for U(1) and
SU(2)
12
1
4.1 Explicit U(1) Bound via Poisson Summation
√ on S . . . . . . . . . . . . . . . . . . 12
4.2 Two-Regime SU(2) Poisson Bound on S3 ( 2) . . . . . . . . . . . . . . . . . . . . . 13
5 Proof of Theorem 1.5: Antiferromagnetic SO(3) Constant-Scale Mixing
14
5.1 Bessel Monotonicity, Constant-Scale Mixing, and Two-Scale LSI . . . . . . . . . . . 14
5.2 Remark on Higher-Rank Antiferromagnetic SO(2k + 1) . . . . . . . . . . . . . . . 16
6 Formal Verification, Reproducibility, and Open Problems
16
6.1 Exact Scope of Machine Verification . . . . . . . . . . . . . . . . . . . . . . . . . . 16
6.2 Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17
A Supporting Analytic Inputs (Modulo Classical Theorems)

1

17

Introduction and Main Results

The functional-inequality analysis of lattice Yang–Mills measures has advanced rapidly, motivated
by the problem of establishing uniform-in-volume mixing rates for Langevin dynamics and
quantifying metastability across all coupling regimes [3, 8, 12, 5, 6]. In two dimensions on a finite
open-boundary box ΛL = {0, 1, . . . , L}2 , the Wilson lattice Yang–Mills measure µL,G,β enjoys exact
gauge-invariant plaquette marginalization under spatial coarse-graining. Exploiting this property
via a single-scale disintegration into m × m macro-blocks of area n = m2 ≍ β log(2 + β), Piazza and
Shen [12, Theorem 1.1] established an all-coupling volume-uniform log-Sobolev inequality (LSI)
for compact simple matrix Lie groups with RicG > 0 and β > 0 (and double-exponential bounds
on the torus via Doeblin minorization), while [5, Theorem 1.1] extended the single-scale open-box
and heat-kernel framework to zero-Ricci compact connected matrix Lie groups (including U(1) and
U(N )) and negative couplings β < 0 for −I ∈ G and odd-N SU(N ), obtaining single-exponential
upper bounds of the form
CLS (µL,G,β ) ≤ exp CG (1 + β 2 log(2 + |β|))


(∀L ≥ 1).

(1)

At the same time, [5, Theorem 1.3 and Proposition 1.4] proved volume-uniform center-vacuum
metastability lower bounds showing that for SU(N ) (N ≥ 5, β ≥ β0 (N )) and antiferromagnetic
SU(3) (β ≤ −β0 ), supL≥1 CLS (µL,G,β ) grows exponentially linearly in |β| (proved directly below in
Corollary 1.3 without external dependency). In contrast, for the heat-kernel action on open boxes
inv (Λ , HK, β, G) = O (β)
ΛL , [6, Theorem 1.2] established a polynomial volume-uniform bound CLS
L
G
via an exact Kac–Murdock–Szegő Toeplitz telescoping identity.
This left two principal open problems for the 2D Wilson action [5, Section 7]:
2


(a) Closing the coupling-exponent gap: reducing the upper bound (1) from exp(CG β 2 log(2+
|β|)) to the linear-in-|β| upper bound exp(CG (1 + |β|)) (matching the exponential metastability lower bounds in the regimes of Corollary 1.3);
(b) Antiferromagnetic odd orthogonal groups: resolving SO(2k + 1) at β < 0, where
−I ∈
/ G and the minimum of ℜ Tr(U ) is attained on the positive-dimensional projective
submanifold M− ∼
= RP2k rather than isolated central points.
The present paper resolves problem (a) for all β ≥ 0 on every compact connected matrix Lie
group G ⊂ U(d) and for all β ∈ R whenever −I ∈ G, G = SU(N ) (N ≥ 2), or G = SO(3), and
resolves problem (b) explicitly for SO(3) (while leaving general negative-β groups without −I, such
as SO(2k + 1) for k ≥ 2, G2 ⊂ U(7), and adjoint PSU(N ), as Open Problem 2). The mechanism
behind (a) is structurally simple: integrating out an m × m block of n = m2 ≍ β log β plaquettes
in one step incurs a Holley–Stroock factor exp(O(βn)) = exp(O(β 2 log β)). By instead integrating
out ΛL across M = O(log(2 + |β|)) dyadic scales 2k × 2k , merging at most 2 × 2 sub-blocks at
each scale k, each conditional potential sums at most 4 renormalized block potentials log wβ∗nB of
area nB ≥ 4k−1 whose oscillation decays as O(|β|/nB + log(2 + |β|)). The per-scale exponential
P
−(k−1) < 4 , while all polynomial
costs therefore sum as the convergent geometric series M
k=1 4
3
prefactors accumulate to only exp(O(log2 (2 + |β|))) = exp(o(|β|)).

1.1

Geometric Setup and Normalization Conventions

Let G ⊂ U(d) be a compact connected matrix Lie group of real dimension D = dimR G ≥ 1 with
Lie algebra g ⊂ u(d), equipped with the unified bi-invariant Hilbert–Schmidt Riemannian metric
gHS (X, Y ) = − Tr(XY )

(X, Y ∈ g),

(2)

geodesic distance dG , diameter diam(G) = supU,V ∈G dG (U, V ), and normalized Haar probability measure dU . Because gHS is bi-invariant, the sectional curvature of (G, gHS ) on any gHS orthonormal pair X, Y ∈ g is K(X, Y ) = 14 ∥[X, Y ]∥2HS ≥ 0, hence RicG ≥ 0 everywhere. Fix an
orthonormal basis {E1 , . . . , ED } of (g, gHS ) identified with left-invariant vector fields on G. For
f ∈ C 2 (G), we define the C 1 (G) and C 2 (G) norms via left-invariant derivatives:
∥f ∥C 1 (G) := ∥f ∥∞ +

sup

∥f ∥C 2 (G) := ∥f ∥C 1 (G) +

∥Xf ∥∞ ,

∥X∥gHS =1

sup

∥X∥gHS =∥Y ∥gHS =1

∥XY f ∥∞ . (3)

Every compact connected Lie group satisfies a positive single-copy log-Sobolev inequality with
constant ρLSI (G) > 0:
Entµ (f ) :=

Z

f log f dµ −

Z


f dµ log

Z

f dµ


≤ 2 CLS (µ) Eµ ∥∇ f ∥2gHS


p


(4)

for all smooth f > 0, where CLS (G, dU ) = ρLSI (G)−1 . Explicitly: ρLSI (U(1)) = 1 by the sharp circle
LSI–spectral gap identity [14, 4] (not Bakry–Émery, since RicU(1) = 0); ρLSI (SU(2), gHS ) = 32 ≥ 1
√
on S3 ( 2) [10] (where Bakry–Émery from Ric = gHS gives ≥ 1); and ρLSI (SO(3), gHS ) ≥ 41 by
Bakry–Émery [1] since
RicSO(3),gHS = 14 gHS . We use the analyst’s heat kernel pt (U ) solving
R
∂t pt = ∆gHS pt with G pt (U ) dU = 1 for all t > 0.
For any integer L ≥ 1, let ΛL = {0, 1, . . . , L}2 be the open-boundary L × L square lattice with
oriented edge set E(ΛL ) and unit plaquette set P (ΛL ) (|P (ΛL )| = L2 ). For β ∈ R, the normalized
Wilson plaquette density on G (without the N -factor of ’t Hooft scaling) is
wβ (U ) :=

eβℜ Tr(U )
,
ZG (β)

ZG (β) :=

Z

eβℜ Tr(U ) dU,

G

(5)

which is a smooth strictly positive
class function (wβ (V U V −1 ) = wβ (U )) satisfying inversion
R
−1
invariance wβ (U ) = wβ (U ) and G wβ (U ) dU = 1. On the simply connected box ΛL , axial-gauge
peeling gives partition function 1 under normalized plaquette densities:
µL,G,β (dU ) =

Y

wβ (Wp (U ))

p∈P (ΛL )

Y
e∈E(ΛL )

3

dUe ,

(6)


where Wp (U ) ∈ G denotes the ordered boundary holonomy of plaquette p.

1.2

Statements of the Main Theorems

Theorem 1.1 (Explicit Li–Yau Floor and Binomial-Mixture Oscillation Decay). Let G ⊂ U(d) be
a compact connected matrix Lie group of real dimension D = dimR G ≥ 1 with bi-invariant metric
gHS .
(i) (Haar-averaged Li–Yau floor) For every t > 0 and every U ∈ G,
pt (U ) ≥


2Dt
diam(G)2 + 2Dt

D/2

e

−D/2

diam(G)2
exp −
4t

!

.

(7)

(ii) (Binomial-Mixture / Paley–Zygmund convolution floor) If a class probability density w on G
obeys w(U ) ≥ p0 pt0 (U ) for all U ∈ G with constants p0 ∈ (0, 1] and t0 > 0, then for every
integer k ≥ 1,
p0
(8)
inf w∗k (U ) ≥
inf p p k (W ).
U ∈G
4 W ∈G 02 t0
(iii) (Inverse-area oscillation decay) There exist constants A0 (G), B0 (G) > 0 depending only on G
(existential for general G; explicit leading constants A0 for U(1) and SU(2) in Theorem 1.4)
such that for all k ≥ 1 and all β ≥ 1 (and also all β ≤ −1 whenever −I ∈ G or G =
SU(2m + 1) with m ≥ 1),
osc log wβ∗k


≤

A0 (G) |β|
+ D log(2 + |β|) + B0 (G).
k

(9)

Theorem 1.2 (Multiscale Dyadic RG Linear-Exponent LSI). Let G ⊂ U(d) be a compact connected
matrix Lie group of real dimension D = dimR G ≥ 1 equipped with gHS . There exists a constant
CG > 0 depending only on G such that for every box size L ≥ 1,
CLS (µL,G,β ) ≤ exp CG (1 + |β|)

(10)


holds for all β ≥ 0, and moreover for all β ∈ R whenever −I ∈ G, G = SU(N ) (N ≥ 2), or
G = SO(3). More precisely, for |β| ≥ 1 in the regimes of Theorem 1.1(iii),
log CLS (µL,G,β ) ≤


8d +


19
A0 (G) |β| + OG log2 (2 + |β|)
3


(∀L ≥ 1).

(11)

Corollary 1.3 (Exact Exponential Growth Order Θ(β) of 2D Wilson Yang–Mills LSI). There
exist thresholds β0 (N ) ≥ 1 (N ≥ 5) and β0 ≥ 1 such that the optimal volume-uniform LSI constant
of 2D open-box Wilson lattice Yang–Mills theory obeys the exact exponential growth laws
log sup CLS (µL,SU(N ),β ) = ΘN (β)

(∀N ≥ 5, β ≥ β0 (N )),

(12)

log sup CLS (µL,SU(3),β ) = Θ(|β|)

(β ≤ −β0 ).

(13)

L≥1

L≥1

Theorem 1.4 (Explicit Leading-Exponent
Poisson Bounds for U(1) and SU(2)). Direct Poisson
√
summation on S1 and S3 ( 2) replaces the existential heat-kernel minorization constant p0 (G)
of Proposition A.1 with explicit rational floors (and bypasses the Li–Yau heat-kernel floor (7)
completely for U(1)). In both parts below, the leading exponential rates (217|β| and 2645|β|) are
explicit, while the lower-order O(log2 (2 + |β|)) remainders carry non-explicit group-dependent
constants (in contrast to the fully explicit non-asymptotic bound of Theorem 1.5(iii)):
2
3
(i) (U(1)) For all β ≥ 1 and θ ∈ [−π, π], wβ (θ) ≥ 10
p1/(2β) (θ) and pt (θ) ≥ e−π/4 e−π /(4t) for
2
all t > 0. Consequently, A0 (U(1)) = 10π
3 < 33 and for all L ≥ 1 and β ∈ R,
log CLS (µL,U(1),β ) ≤ 217 |β| + O log2 (2 + |β|) .


4

(14)


3π
1
(ii) (SU(2)) A two-regime Poisson pairing on [0, 3π
4 ] and [ 4 , π] proves wβ (θ) ≥ 21 p1/(2β) (θ) for
all β ≥ 1 and θ ∈ [0, π]. Combining this with Theorem 1.1(i)–(ii) yields A0 (SU(2)) = 42π 2 <
415 and for all L ≥ 1 and β ∈ R,

log CLS (µL,SU(2),β ) ≤ 2645 |β| + O log2 (2 + |β|) .


(15)

Theorem 1.5 (Antiferromagnetic SO(3) Constant-Scale Mixing and Explicit LSI). Let G = SO(3)
with metric gHS (RicgHS = 14 gHS , ρLSI (SO(3)) ≥ 14 ).
(i) (Uniform antiferromagnetic Fourier decay) By Bessel index monotonicity Ij (x) > Ij+1 (x)
(x > 0, j ≥ 0; [13], with a one-line ODE proof below), for every antiferromagnetic coupling
β = −b ≤ 0 and every j ≥ 1, the normalized spin-j character coefficient obeys
ŵ−b (j) =

Ij (2b) + Ij+1 (2b)
1
≤
.
(2j + 1) (I0 (2b) + I1 (2b))
2j + 1

(16)

(ii) (Constant-scale mixing independent of β ≤ 0) Uniformly for all β ≤ 0,
π2
1
−1 < ,
8
4
∥wβ∗9 − 1∥∞ ≤ 4.72 × 10−4 ,
∥wβ∗4 − 1∥∞ ≤

5
osc(log wβ∗4 ) ≤ log ,
3
sup ∥∇e ∇e′ log wβ∗9 (W∂B )∥op ≤ 2.63 × 10−4 ,

e̸=e′

(17)
(18)

and the coarse-grid measure on any {3, 4, 5, 6} × {3, 4, 5, 6} block partition of ΛL (L ≥ 4)
satisfies the compact-Riemannian random-scan Glauber Dobrushin–LSI criterion (Proposition A.3(i)) with certified margin ρmin (1 − 2η − η 2 ) > 0.22475 > 51 (hence Ccoarse ≤ 5)
uniformly for all β ≤ 0 and all L ≥ 4.
(iii) (Explicit non-asymptotic volume-uniform LSI) Two-scale disintegration via the Frobenius
refinement {3, 4, 5, 6} → {2, 3} → {1} yields, for every L ≥ 1 and every β ≤ 0,
CLS (µL,SO(3),β ) ≤ 3 · 107 (1 + |β|)4 exp 36|β| .


2

(19)

Proof of Theorem 1.1: Li–Yau Floor and Binomial-Mixture
Decay

Proof of Theorem 1.1(i). Because (G, gHS ) is a compact connected D-dimensional Riemannian
manifold with RicG ≥ 0, the Li–Yau parabolic gradient estimate [9] yields for every positive
solution u(x, s) > 0 of (∂s − ∆gHS )u = 0:
∥∇u∥2 ∂s u
D
−
≤
u2
u
2s

(∀s > 0).

(20)

Integrating (20) along a constant-speed minimizing geodesic from (x, t1 ) to (y, t2 ) (0 < t1 < t2 )
gives the standard Li–Yau parabolic Harnack inequality [9]:
u(x, t1 ) ≤ u(y, t2 )


t2
t1

D/2

dG (x, y)2
exp
.
4(t2 − t1 )
!

Applying this to u(x, s) = ps (x) atR t2 = t > 0 and t1 = αt (α ∈ (0, 1)) and integrating x ∈ G
against Haar probability measure ( G pαt (x) dx = 1, dG (x, y) ≤ diam(G)) gives
1 =

Z
G

pαt (x) dx ≤ pt (y) α

−D/2

diam(G)2
exp
4(1 − α)t

!

.
2

diam(G)
2Dt
Making the convenient explicit choice α := diam(G)
2 +2Dt ∈ (0, 1) (so 1 − α = diam(G)2 +2Dt )
2

2

diam(G)
simplifies the exponent identically to diam(G)
+D
4t
2 . Rearranging yields (7) for every
4(1−α)t =
t > 0 and every y ∈ G.

5


Proof of Theorem 1.1(ii). Suppose w ≥ p0 pt0 with p0 ∈ (0, 1] and t0 > 0. If p0 = 1, then w −pt0 ≥
0 has integral 0 and is continuous on G, so w = pt0 everywhere and w∗k = pkt0 ≥ 14 inf G pkt0 /2 by
semigroup monotonicity. For p0 ∈ (0, 1), set ν(U ) := (1 − p0 )−1 (w(U ) − p0 pt0 (U )) ≥ 0, a class
probability density on G. Because class functions commute in the convolution algebra L1 (G) and
p∗r
t0 = prt0 , the binomial expansion gives
k
X
k

∗k

w (U ) =

r=0

r

!

pr0 (1 − p0 )k−r prt0 ∗ ν ∗(k−r) (U ).

(21)


Since ν ∗(k−r) is a probability measure, for every r ≥ 1 we have (prt0 ∗ν ∗(k−r) )(U ) ≥ inf W ∈G prt0 (W )
for all U ∈ G (while the r = 0 term (1−p0 )k ν ∗k (U ) ≥ 0 is nonnegative and dropped when restricting
to r ≥ p0 k/2 > 0). Moreover, Rt 7→ inf W ∈G pt (W ) is nondecreasing on (0, ∞) directly from the
semigroup property pt+s (U ) = G pt (U V −1 )ps (V ) dV ≥ inf G pt . Letting R ∼ Binomial(k, p0 ) and
restricting (21) to r ≥ p02k yields


w∗k (U ) ≥ P R ≥

p0 k
2


inf p p0 k t (W ).

W ∈G

2

0

By the Paley–Zygmund inequality applied to R (E[R] = p0 k, E[R2 ] = (p0 k)2 + p0 (1 − p0 )k),
1
P R ≥ E[R]
2


≥

1 (E[R])2
1
p0 k
p0
=
≥
2
4 E[R ]
4 p0 k + 1 − p0
4

(∀k ≥ 1),

p0 k
where the final step holds for every k ≥ 1 since k 7→ p0 k+1−p
is nondecreasing and equals p0 at
0
k = 1 (Nat shadow binomial_paley_zygmund_floor). This proves (8).

Proof of Theorem 1.1(iii). First consider β ≥ 1. By the heat-kernel minorization and Laplace
bound of Proposition A.1(i), there exist constants p0 (G) ∈ (0, 1], κ0 (G) > 0, and K2 (G) > 0
depending only on G such that for all β ≥ 1,
wβ (U ) ≥ p0 (G) pt0 (U )


t0 :=


1
,
4κ0 (G)β

∥wβ∗k ∥∞ ≤ ∥wβ ∥∞ ≤ K2 (G) (2 + β)D/2 .

(G)
p0 (G)k
≥ 8κp00 (G)β
gives
Applying (8) and (7) at t = p0 (G)k
t0 = 8κ
2
0 (G)β

− log inf wβ∗k (U ) ≤
U ∈G

2κ0 (G) diam(G)2 β
D
+
log(2 + β) + B1 (G),
p0 (G)
k
2
2

2κ0 (G) diam(G)
+
and adding log ∥wβ∗k ∥∞ ≤ D
.
2 log(2 + β) + log K2 (G) yields (9) with A0 (G) :=
p0 (G)
∗k
∗k
k
Now consider β ≤ −1. If −I ∈ G, then wβ (U ) = w|β| (−U ) and wβ (U ) = w|β| ((−I) U ), so
∗k ) identically with the same constant A+ (G). If G = SU(N ) with odd
osc(log wβ∗k ) = osc(log w|β|
0
N = 2m + 1 ≥ 3, then Proposition A.1(ii) proves both the Laplace upper bound ∥wβ∗k ∥∞ ≤
∥wβ ∥∞ ≤ K2′ (N )(2 + |β|)D/2 (via the two non-degenerate central minima ζ± I = e±iπ(N −1)/N I of
−1
ℜ Tr) and the pair-convolution minorization wβ∗2 (U ) ≥ q0 (N ) p2t0 (U ) with t0 = (4κ−
0 (N )|β|) .
For every k ≥ 2, write k = 2r + s with r = ⌊k/2⌋ ≥ 1 and s ∈ {0, 1}; since 3r ≥ k for all k ≥ 2
(odd_sun_r_ge_k_div_3), applying (8) to (wβ∗2 )∗r and convolving with wβ∗s yields

inf

U ∈SU(N )
2

wβ∗k (U ) ≥

inf

U ∈SU(N )

(wβ∗2 )∗r (U ) ≥

q0 (N )
inf p
(W ),
4 W ∈SU(N ) q0 (N )rt0

3κ− (N ) diam(SU(N ))2

))
|β|
where diam(SU(N
≤ 0
k . For k = 1, osc(log wβ ) ≤ 2N |β| directly. Therefore (9)
4q0 (N )rt0
q0 (N )
holds simultaneously for all k ≥ 1 and all |β| ≥ 1 upon setting
2
2κ0 (N ) diam(SU(N ))2 3κ−
0 (N ) diam(SU(N ))
A0 (SU(2m + 1)) := max
,
, 2N .
p0 (N )
q0 (N )

!

6


3

Proof of Theorem 1.2 and Corollary 1.3: Multiscale Dyadic RG

3.1

Top-Down Balanced Binary Partition for All L ≥ 1

Lemma 3.1 (Balanced Binary Block Partition). Fix any integers L ≥ 1 and J ≥ 0. Set M := J
if L ≥ 2J , and M := ⌊log2 L⌋ ∈ {0, . . . , J − 1} if 1 ≤ L < 2J . There exists a nested sequence of
2
rectangular block partitions {Bk }M
k=−1 of ΛL = {0, . . . , L} such that:
(i) B−1 is the L × L grid of unit 1 × 1 plaquettes (E (−1) = E(ΛL )).
(ii) For every scale k ∈ {0, . . . , M }, every block B ∈ Bk has horizontal and vertical side lengths
ℓ1 , ℓ2 ∈ [2k , 2k+1 ], area nB = ℓ1 ℓ2 ∈ [4k , 4k+1 ], and perimeter |∂B| = 2(ℓ1 + ℓ2 ) ≤ 8 · 2k .
(iii) For every scale k ∈ {0, . . . , M }, each macro-block B̃ ∈ Bk is a p × q union of sub-blocks in
Bk−1 with p, q ∈ {1, 2} (at most 4 sub-blocks).
(iv) At the top scale M : if L ≥ 2J , then every block B ∈ BJ has area nB ≥ 4J ; if 1 ≤ L < 2J ,
then BM = {ΛL } consists of a single block of area L2 ≥ 4M .
Proof. Construct a nested sequence of 1D partitions {Ik }M
k=−1 of [0, L] top-down and set Bk :=
Ik × Ik . At scale M : if L ≥ 2J , let R := ⌊L/2J ⌋ ≥ 1 and partition [0, L] into R intervals of lengths
in {⌊L/R⌋, ⌈L/R⌉} ⊆ [2J , 2J+1 − 1] (formalized in top_scale_len_lo and top_scale_len_hi).
If 1 ≤ L < 2J , set IM := {[0, L]} of length L ∈ [2M , 2M +1 − 1]. For k = M, M − 1, . . . , 1,
bisect every interval of length ℓ ∈ [2k , 2k+1 ] into ⌊ℓ/2⌋ and ⌈ℓ/2⌉, both of which lie in [2k−1 , 2k ]
(balanced_bisection_invariant). At k = 0, every interval has length in {1, 2}; splitting length-2
intervals into 1 + 1 yields I−1 , giving (i)–(iv) (block_area_ge, block_perim_le).

3.2

Exact Non-Abelian RG Marginalization for Arbitrary Rectangular Merges

Let Bfine ≺ Bcoarse be any pair of nested rectangular grid partitions of ΛL (so each coarse block
B̃ ∈ Bcoarse is a pB̃ × qB̃ sub-grid of blocks in Bfine for arbitrary positive integers pB̃ , qB̃ ≥ 1). For
S
any rectangular partition B of ΛL with surviving edge set E(B) := B∈B ∂B, define the probability
measure on G|E(B)| by
µB (dY ) :=

Y

wβ∗nB W∂B (Y )

B∈B

 Y

(22)

dYe ,

e∈E(B)

where nB = |B| is the number of unit plaquettes in B. Write Y = E(Bcoarse ) and X =
F
E(Bfine ) \ E(Bcoarse ) = B̃∈Bcoarse XB̃ .
Lemma 3.2 (Exact Non-Abelian Marginalization for Arbitrary p × q Merges). For any nested
rectangular partitions Bfine ≺ Bcoarse of ΛL and every macro-block B̃ ∈ Bcoarse formed as a p × q
sub-grid (p, q ≥ 1) of blocks B ∈ Bfine ,
Z
G

Y
|X

B̃

|

∗n

wβ∗nB W∂B (xB̃ , y∂ B̃ ) dxB̃ = wβ B̃ W∂ B̃ (y∂ B̃ )


(23)

B∈Bfine , B⊂B̃

holds identically for all y∂ B̃ ∈ G|∂ B̃| . Consequently, the marginal of µBfine on Y = E(Bcoarse ) is
identically µBcoarse , and the conditional law factorizes across macro-blocks:
µBfine (dx | y) =

O

µB̃ (dxB̃ | y∂ B̃ ).

B̃∈Bcoarse

Proof. Observe first the elementary two-block gluing identity: if two adjacent rectangles R1 , R2
share a single boundary edge-segment σ (a path of m ≥ 1 edges) whose ordered holonomy product
is Wσ ∈ G, then by left/right Haar invariance the pushforward of Haar measure on Gm under
(U1 , . . . , Um ) 7→ Wσ is Haar measure on G. Writing W∂R1 = A1 Wσ and W∂R2 = Wσ−1 A2 (with
W∂(R1 ∪R2 ) = A1 A2 ) and using class-function and inversion invariance of wβ∗n gives
Z
Gm

∗(n1 +n2 )

wβ∗n1 (A1 Wσ ) wβ∗n2 (Wσ−1 A2 ) dUσ = wβ
7

(A1 A2 ).


Now let B̃ be a p × q sub-grid of rectangles {Bi,j : 1 ≤ i ≤ p, 1 ≤ j ≤ q}. Integrate the internal
edges XB̃ in two stages:
(1) Horizontal row merges: For each row j ∈ {1, . . . , q}, apply the two-block gluing identity
inductively p − 1 times to integrate out the p − 1 vertical interior segments separating
S
B1,j , . . . , Bp,j . This collapses row j into a single horizontal strip Sj = pi=1 Bi,j with
∗nS
Pp
weight wβ j (W∂Sj ), where nSj =
i=1 nBi,j . After all vertical interior segments are
integrated out, each of the q − 1 horizontal interior lines separating Sj and Sj+1 is a
single unbranched shared boundary segment. (For combinatorial bookkeeping, the segmentcounting identity q(p − 1) + p(q − 1) = (pq − 1) + (p − 1)(q − 1) is also recorded in
rect_merge_internal_segments.)
(2) Vertical strip merges: Apply the two-block gluing identity inductively q − 1 times to integrate
∗n
out the q−1 horizontal interior lines separating S1 , . . . , Sq . This yields wβ B̃ (W∂ B̃ ) identically,
Pq
with nB̃ = j=1 nSj .
Because the interior edge sets {XB̃ }B̃∈Bcoarse are pairwise disjoint, Fubini’s theorem establishes
both the marginal identity and the product factorization of µBfine (· | y).

3.3

General Pinsker–Young One-Scale LSI Recurrence

Lemma 3.3 (Uniform Gradient Bound for Convolved Wilson Densities). For every compact
connected matrix Lie group G ⊂ U(d) with metric gHS , every β ∈ R, and every integer n ≥ 1,
√
∇ log wβ∗n ∞ ≤ ∇ log wβ ∞ ≤ d |β|.
(24)
Proof. For n = 1 and U ∈ G, X ∈ g, differentiating ℜ Tr(U esX ) at s = 0 gives
U∗ − U
d
ℜ Tr(U esX ) = ℜ Tr(U X) = − Tr
X
ds s=0
2


= gHS Πg

 ∗

U −U

2


,X ,
∗

where Πg is the gHS -orthogonal projection onto g ⊂ u(d). Hence ∥∇ℜ Tr(U )∥2gHS ≤ ∥ U 2−U ∥2HS =
√
1
2
d|β|. For n ≥ 2, using class-function commutativity
2 ℜ Tr(I − U ) ≤ d, proving ∥∇ log wβ ∥∞ ≤
∗(n−1)

write wβ∗n (U ) = G wβ (V −1 U ) wβ
(V ) dV . Left-invariant differentiation U 7→ U esX now hits
V −1 U directly on the right without conjugation:
R

(∇ log wβ∗n )(U )

=

Z
G

∗(n−1)

−1

(∇ log wβ )(V

U)

wβ (V −1 U ) wβ

(V )

wβ∗n (U )

dV.

Since the integrand is averaged against
√ a probability density in V , the triangle inequality gives
∥∇ log wβ∗n (U )∥gHS ≤ ∥∇ log wβ ∥∞ ≤ d|β|.
Lemma 3.4 (General Pinsker–Young One-Scale LSI Induction). Let Bfine ≺ Bcoarse be any nested
pair of rectangular partitions of ΛL , and set Pmax := maxB̃∈Bcoarse |∂ B̃| and Γ2 := Pmax d β 2 .
Suppose µBcoarse satisfies LSI(Ccoarse ) and every macro-block conditional law µB̃ (· | y) (B̃ ∈ Bcoarse )
satisfies LSI(Ccond ) uniformly in y. Setting Cecoarse := max(Ccoarse , 1), the fine measure µBfine
satisfies LSI(Cfine ) with
Cefine := max(Cfine , 1) ≤


2 + 1 + 4Γ2 Ccond Cecoarse .

(25)

Proof. Let f > 0 be smooth on G|X| × G|Y | and set g(y) := EµB (·|y) [f ]. By the exact chain rule
fine
of relative entropy,
EntµBfine (f ) = EµBcoarse EntµB

(·|Y ) (f )
fine


8


+ EntµBcoarse (g).

(26)


Because wβ∗nB is smooth and strictly positive on the compact manifold G, the conditional density
y 7→ µBfine (dx | y) is C ∞ and differentiation under the integral sign is justified. Writing H(x, y) =
P
− B∈Bfine log wβ∗nB (W∂B (x, y)), for each outer edge e ∈ Y = E(Bcoarse ) we have
∇e g(y) = Eµ(·|y) [∇e f ] − Covµ(·|y) f, ∇e H .


√
√
By Young’s inequality (a + b)2 ≤ 2a2 + 2b2 and Cauchy–Schwarz on E[∇Y f ] = E[2 f ∇Y f ],
p
∥ Covµ(·|y) (f, ∇Y H)∥2


∥∇Y g(y)∥2
≤ 2 Eµ(·|y) ∥∇Y f ∥2 + 2
.
4g(y)
4g(y)

(27)

Each edge e ∈ Y lies on ∂ B̃ for at most 2 macro-blocks B̃ ∈ Bcoarse , and within each such B̃ it lies
on ∂B(B̃, e) for a unique sub-block B(B̃, e) ∈ Bfine inside B̃. Identifying TUe G ∼
= (g, gHS ) via left
∗nB(B̃,e)
P
translation and defining ΦB̃,e (xB̃ , y) := −∇e log wβ
(W∂B(B̃,e) ), we have ∇e H = B̃∋e ΦB̃,e
and hence
X
X
2
2
Cov(f, ∇Y H) ≤ 2
Covµ(·|y) (f, ΦB̃,e ) .
B̃∈Bcoarse e∈∂ B̃

By Lemma 3.3, the vector ΦB̃ := (ΦB̃,e )e∈∂ B̃ satisfies supxB̃ ,y ∥ΦB̃ ∥22 ≤ |∂ B̃| d β 2 ≤ Γ2 , so
|⟨v, ΦB̃ ⟩| ≤ ∥ΦB̃ ∥2 ≤ Γ for every unit vector v (∥v∥2 = 1) by Cauchy–Schwarz. Note that
whenever a macro-block B̃ is a 1 × 1 merge (XB̃ = ∅), the conditional law µB̃ is a point mass,
so EntµB̃ (f ) = 0 and CovµB̃ (f, ΦB̃ ) = 0 identically; thus the estimate below holds trivially for
all such blocks regardless of Ccond . Fixing B̃ with XB̃ =
̸ ∅ and factoring µ(· | y) = µB̃ ⊗ µ−B̃
by Lemma 3.2, for any probability measure π, smooth h > 0 with h̄ = Eπ [h], and vector Φ
with sup |⟨v, Φ⟩| ≤ Γ (∥v∥2 = 1),
q let dπ̃ = (h/h̄) dπ. By the Csiszár–Kullback–Pinsker inequality
R

|dπ̃ − dπ| ≤

p

2 KL(π̃∥π) =

⟨v, Covπ (h, Φ)⟩ = h̄

2 Entπ (h)/h̄,

Z

Z

⟨v, Φ⟩ d(π̃ − π) ≤ Γ h̄

|dπ̃ − dπ| ≤

√

2Γ

q

h̄ Entπ (h).

Applying this to π = µB̃ for each fixed x−B̃ and integrating over µ−B̃ via Minkowski’s integral
inequality and Cauchy–Schwarz gives
∥ Covµ(·|y) (f, ∇Y H)∥2
≤ Γ2
4g(y)

X

Eµ(·|y) EntµB̃ (f ) .


B̃∈Bcoarse

Substituting this and (27) into (26), applying LSI(Ccoarse ) to EntµBcoarse (g), applying subadditivity
N
of entropy on the product measure B̃ µB̃ to the first term of (26), and invoking LSI(Ccond ) on
each µB̃ yields
EntµBfine (f ) ≤ 2 (2Ccoarse ) E ∥∇Y


f ∥2 + 2 Ccond 1 + 4Ccoarse Γ2 E ∥∇X

p


 

p

f ∥2 .


Hence Cfine ≤ max(2Ccoarse , Ccond (1 + 4Ccoarse Γ2 )) ≤ (2 + (1 + 4Γ2 )Ccond )Cecoarse (Nat shadow
pinsker_young_step_dominance), which is ≥ 2 ≥ 1 and proves (25).

3.4

Completion of the Proof of Theorem 1.2 and Corollary 1.3

Proof of Theorem 1.2. For |β| ≤ 1, Proposition A.3(ii) in Appendix A provides a volume-uniform
′ for all L ≥ 1. For G = SO(3) at β ≤ 0, (10) follows directly from the
bound CLS (µL,G,β ) ≤ CG
stronger explicit bound (19) proved in Section 5.
Now assume |β| ≥ 1 lies in the regime of Theorem 1.1(iii). By the uniform C 2 mixing bound
of Proposition A.2, there exist constants γG > 0 and C3 (G) > 0 depending only on G such that
wβ∗n − 1 C 2 (G)

≤ C3 (G) (2 + |β|)

3D
+2
4

9

γG (n − 2)
exp −
1 + |β|


(∀n ≥ 3).


Choose the target coarse scale J = J(G, β) ≥ 1 as the smallest integer satisfying
4J ≥ 2 +

C∗ (G)
(1 + |β|) log(2 + |β|),
γG

where C∗ (G) > 0 is chosen large enough that for every n ≥ 4J , both osc(log wβ∗n ) ≤ 14 log 2 and
2 (8 · 2J − 1)

∥wβ∗n − 1∥C 2
∥wβ∗n − 1∥2C 1
+
1 − ∥wβ∗n − 1∥∞ (1 − ∥wβ∗n − 1∥∞ )2

!

≤

1 1
· ρLSI (G).
8 2

This choice of C∗ (G) is non-circular: 2J grows like C∗ (G) (1 + |β|) log(2 + |β|) whereas the
exponential mixing factor decays like (2 + |β|)−C∗ (G) ≤ 3−C∗ (G) , so choosing C∗ (G) sufficiently
largep(depending only on G) enforces both inequalities uniformly for all |β| ≥ 1. Since 2J =
OG ( (1 + |β|) log(2 + |β|)), we have J = OG (log(2 + |β|)).
For any L ≥ 1, construct the balanced binary partition {Bk }M
k=−1 of Lemma 3.1 with M ≤ J,
(k)
and set µ := µBk .
p

Top-scale bound CeM . If L ≥ 2J (M = J), every block B ∈ BJ has area nB ≥ 4J and perimeter
≤ 8 · 2J (note that when R = ⌊L/2J ⌋ = 1, BJ = {ΛL } is a single block of area L2 ≥ 4J and
perimeter 4L < 8 · 2J , with each edge in one block, so Proposition A.3(i) still applies verbatim);
each edge e ∈ E (J) touches at most 2 blocks and interacts with at most 2(8 · 2J − 1) other
∗nB

edges. Its single-edge conditional LSI constant obeys ρe ≥ ρLSI (G)e−2 osc(log wβ ) ≥ 12 ρLSI (G) by
Holley–Stroock. For distinct edges e ̸= e′ on ∂B, let F := log wβ∗nB = log(1+h) with h := wβ∗nB −1.
σ ′
By cyclic invariance of the class function F , we may write W∂B = Ueσe AUe′e C (σe , σe′ ∈ {±1},
with A, C independent of Ue , Ue′ ). Perturbing Ue 7→ Ue esX and Ue′ 7→ Ue′ etY (gHS -unit X, Y ∈ g)
and using e−sX Ue−1 = Ue−1 e−s AdUe (X) (and similarly for Ue′ ) together with cyclic invariance
F (P Q) = F (QP ) brings both exponentials adjacent without (s, t)-dependent conjugation:
F W∂B (s, t) = F V0 esX̃ etỸ ,


(28)


where V0 ∈ G is conjugate to W∂B (0, 0) and X̃, Ỹ ∈ g are gHS -unit vectors (obtained from
±X, ±Y via Ad-action of products of A, C, Ue , Ue′ evaluated at s = t = 0, hence independent of
s, t). Differentiating (28) first in t at t = 0 and then in s at s = 0 yields ∇e ∇e′ F (W∂B )(X, Y ) =
Ỹ h)(V0 )
0 ) (Ỹ h)(V0 )
(X̃(Ỹ F ))(V0 ) = (X̃1+h(V
− (X̃h)(V
, with no commutator term. Letting mee′ := #{B ∈
(1+h(V0 ))2
0)
′
BJ : e, e ∈ ∂B} ∈ {0, 1, 2} denote the number of coarse blocks containing both e and e′ (accounting
explicitly for multiplicity 2 when adjacent blocks share a boundary segment of length ≥ 2), we
therefore obtain supU ∥∇e ∇e′ HBJ (U )∥op ≤ κee′ := mee′ κop = κe′ e , where κop is the C 2 /C 1 ratio
P
P
above; summing over e′ ̸= e yields e′ ̸=e κee′ ≤ B∋e (|∂B| − 1)κop ≤ 2(8 · 2J − 1)κop ≤ η ρmin
with η = 18 and ρmin = 12 ρLSI (G). By the compact-Riemannian random-scan Glauber Dobrushin–
−1 < 4ρ
−1
LSI theorem (Proposition A.3(i)), CJ ≤ [ρmin (1 − 2η − η 2 )]−1 = 128
LSI (G) ,
47 ρLSI (G)
so log CeJ = OG (1). If 1 ≤ L < 2J (M = ⌊log2 L⌋ < J), BM = {ΛL } is a single block of
area L2 ≥ 4M , and Holley–Stroock on G4L plus Theorem 1.1(iii) gives CM ≤ ρLSI (G)−1 (2 +
|β|)D eB0 (G) exp(A0 (G)|β|). In both cases, log CeM ≤ A0 (G)|β| + D log(2 + |β|) + OG (1).
(k)

Conditional Holley–Stroock bounds Ccond . At each scale k ∈ {0, . . . , M }, each macro-block
B̃ ∈ Bk merges at most 4 sub-blocks in Bk−1 . By Holley–Stroock on the product Haar measure
G|XB̃ | (whose LSI constant is ρLSI (G)−1 independently of |XB̃ |):
• At k = 0: each sub-block is a unit plaquette (nB = 1) with osc(log wβ ) ≤ 2d|β|, so
(0)
Ccond ≤ ρLSI (G)−1 exp(8d|β|).
• At k ∈ {1, . . . , M }: each sub-block has area nB ≥ 4k−1 , so by Theorem 1.1(iii),
(k)
Ccond

≤ ρLSI (G)

−1

(2 + |β|)

4D 4B0 (G)

10

e

4A0 (G) |β|
exp
.
4k−1


Telescoping geometric collapse. Iterating Lemma 3.4 (with Pmax ≤ 8 · 2k , so Γ2k ≤ 8 · 2k dβ 2 )
(k)
(k)
from k = M down to k = 0 and noting that 2 + (1 + 4Γ2k )Ccond ≤ (3 + 4Γ2k ) max(1, Ccond ) (handling
any group with ρLSI (G)−1 < 1) gives
CLS (µL,G,β ) ≤ Ce−1 ≤ CeM

M
Y

(k)

3 + 32 · 2k d β 2 max 1, Ccond .


k=0
−(k−1) < 4 (Lean dyadic_
Taking logarithms and summing over k = 0, . . . , M using M
k=1 4
3
PM
exponent_sum_lt) and k=0 k = M (M2 +1) = OG (log2 (2 + |β|)) (triSum_closed) yields

P

log CLS (µL,G,β ) ≤ A0 (G)|β| + 8d|β| +

M
X
4A0 (G)|β|

4k−1

k=1


≤

+

M
X

OG (log(2 + |β|)) + k log 2


k=0


19
8d +
A0 (G) |β| + OG log2 (2 + |β|) ,
3


which is (11) and implies (10).
Proof of Corollary 1.3. The upper bounds follow from Theorem 1.2. For self-contained matching
lower bounds valid uniformly in L ≥ 1, fix any single plaquette q0 ∈ P (ΛL ) and test (4) on any
smooth h : G → (0, ∞) pulled back via f (U ) := h(Wq0 (U )). By exact axial-gauge peeling on
the simply connected open box ΛL , the marginal law of Wq0 under µL,G,β is identically wβ , so
EntµL,G,β (h◦Wq0 ) = Entwβ (h). Since Wq0 depends only on the 4 edges of ∂q0 and gHS is bi-invariant,
√
√
p
√
∥∇e h ◦ Wq0 ∥gHS = ∥∇ h(Wq0 )∥gHS for each e ∈ ∂q0 , hence EµL,G,β [∥∇ f ∥2 ] = 4 Ewβ [∥∇ h∥2 ].
Consequently,
1
1
CLS (µL,G,β ) ≥ CLS (wβ ) ≥ CP (wβ )
(∀L ≥ 1),
(29)
4
4
where CP (wβ ) = supϕ Varwβ (ϕ)/Ewβ [∥∇ϕ∥2 ] is the Poincaré constant (using the standard linearization CLS ≥ CP ). We bound CP (wβ ) directly in both regimes:
(1) Ferromagnetic SU(N ), N ≥ 5, β ≥ β0 (N ): At the center element ζN I := e2πi/N IN ∈
1
2π
2
3
SU(N ), ℜ Tr(ζN exp(X)) = N cos( 2π
N ) − 2 cos( N )∥X∥HS + O(∥X∥HS ) for X ∈ su(N ).
2π
Because cos( N ) > 0 for every N ≥ 5, ζN I is a strict non-degenerate local maximum
of ℜ Tr. Hence there exist rN > 0 and δN > 0 such that ℜ Tr(U ) ≤ N cos( 2π
N ) − δN
on the annulus AN := {U : rN /2 ≤ dG (ζN I, U ) ≤ rN } and I ∈
/ B(ζN I, rN ). Let
ϕ ∈ C ∞ (SU(N ), [0, 1]) satisfy ϕ ≡ 1 on B(ζN I, rN /2) and ϕ ≡ 0 outside B(ζN I, rN ). Since
ϕ is supported on B(ζN I, rN ), Cauchy–Schwarz gives (Ewβ [ϕ])2 ≤ wβ (B(ζN I, rN )) Ewβ [ϕ2 ]
with wβ (B(ζN I, rN )) → 0 exponentially as β → ∞ (mass concentrates at I), so for β ≥ β0 (N )
we have Varwβ (ϕ) ≥ 21 Ewβ [ϕ2 ] ≥ 12 wβ (B(ζN I, β −1/2 )) ≥ c1 ZSU(N ) (β)−1 β −D/2 eβN cos(2π/N ) .
Meanwhile, ∇ϕ is supported on AN , so Ewβ [∥∇ϕ∥2 ] ≤ C1 ZSU(N ) (β)−1 eβ(N cos(2π/N )−δN ) .
Canceling ZSU(N ) (β) yields CP (wβ ) ≥ cN β −D/2 eδN β , proving (12) for β ≥ β0 (N ) (and [5,
Theorem 1.3] computes the exact mountain-pass barrier ∆YM
under ’t Hooft scaling
N
β = N βtH ).
(2) Antiferromagnetic SU(3), β = −b ≤ −β0 : The two global minima of ℜ Tr(U ) on SU(3) are
ζ± I = e±2πi/3 I3 with ℜ Tr(ζ± I) = − 23 , separated by the real-trace wall Σ := {U ∈ SU(3) :
ℑ Tr(U ) = 0}. For eigenvalues eiθ1 , eiθ2 , e−i(θ1 +θ2 ) of U ∈ SU(3), the trigonometric identity
ℑ Tr(U ) = sin θ1 + sin θ2 − sin(θ1 + θ2 ) = 4 sin

θ 
1

2

sin

θ 
2

2

sin

θ + θ 
1
2

2

vanishes if and only if at least one eigenvalue equals +1, in which case ℜ Tr(U ) = 1+2 cos θ ≥
−1 (attained at diag(1, −1, −1)). By uniform continuity on compact SU(3), there exists
δ0 > 0 such that ℜ Tr(U ) ≥ − 98 whenever |ℑ Tr(U )| ≤ δ0 . Choosing a smooth odd cutoff
ϕ(U ) = χ(ℑ Tr(U )) with χ(t) = ±1 for ±t ≥ δ0 (shrinking δ0 if necessary so that δ0 <
11


√
3 3
2 = |ℑ Tr(ζ± I)|, ensuring ϕ ≡ ±1 on neighborhoods of ζ± I), inversion/adjoint symmetry
U 7→ U ∗ gives Ew−b [ϕ] = 0, Varw−b (ϕ) → 1 as b → ∞, while ∇ϕ is supported on {|ℑ Tr | ≤ δ0 }
3
3
where w−b (U ) ≤ Cb4 e− 8 b (using ZSU(3) (−b) ≥ cb−4 e 2 b from Proposition A.1(ii)). Thus
3
CP (w−b ) ≥ c3 b−4 e 8 b for b ≥ β0 (see also [5, Proposition 1.4] for the sharp barrier 12 |β| under
β = 3βtH ), proving (13).

4

Proof of Theorem 1.4: Explicit Leading-Exponent Poisson
Bounds for U(1) and SU(2)

4.1

Explicit U(1) Bound via Poisson Summation on S1

On U(1) ∼
= S1 = R/2πZ with gHS = dθ2 , D = 1, d = 1, diam = π, the Wilson density is
wβ (θ) = eβ cos θ /I0 (β) and the analyst’s heat kernel (∂t pt = ∂θ2 pt ) is given by Poisson summation:
pt (θ) =

π X
(θ + 2πm)2
exp −
t m∈Z
4t

r

!

.

Fix β ≥ 1 and set t0 := (2β)−1 .
(1) Two-sided Gaussian bounds on e−β I0 (β): By Jordan’s inequality 1 − cos θ = 2 sin2 (θ/2) ≥
2 2
θ on [−π, π],
π2
1
2π

e−β I0 (β) =

Z π

e−β(1−cos θ) dθ ≤

−π

1
2π

Z ∞
−∞

2β 2

e− π2 θ dθ =

√
π
√ ,
2 2β

√

2β −βθ2 /2
e
for all θ ∈ [−π, π]. Conversely, restricting
π
−1/2
the integral to |θ| ≤ β
≤ 1 < π and splitting [0, β −1/2 ] at the midpoint 12 β −1/2 (where
2
e−βθ /2 is decreasing) gives

and since 1 − cos θ ≤ 12 θ2 , wβ (θ) ≥

−β

e

1
I0 (β) ≥
π

Z β −1/2

2

√

2

e−βθ /2 dθ ≥

0

e−1/8 + e−1/2
1
√
> √
2π β
2 2πβ
−1/8 +e−1/2

certified in outward-rounded 50-digit
mpmath.iv in C04 ( e
√
√1 ), so ∥w ∗k ∥∞ ≤ ∥wβ ∥∞ ≤ 2 2πβ.
β
2 2π

2π

(∀β ≥ 1),
> 0.2369 > 0.1995 >
2

(2) Upper bound on pt0 (θ): For θ ∈ [−π, π] and β ≥ 1, the m = 0 term is e−βθ /2 ; of m = ±1,
one has (θ + 2πm)2 ≥ θ2 and the other (θ + 2πm)2 ≥ θ2 + 4π 2 ; for |m| ≥ 2, (θ + 2πm)2 − θ2 =
4πm(πm + θ) ≥ 8π 2 (|m| − 1). Hence
2

p1/(2β) (θ) ≤

p

2πβ e

−βθ2 /2

Dividing yields wβ (θ)/p1/(2β) (θ) ≥

−2π 2

2+e

2e−4π
+
1 − e−4π2

!

2

< 2.001 2πβ e−βθ /2 .
p

2
2
3
> 0.31830988 > 2.001π
> 10
π(2+e−2π2 +2e−4π2 /(1−e−4π2 ))

(certified in C04, with cleared-denominator integer check u1_poisson_p0_gt_three_tenths).
(3) Heat-kernel
floor for all t > 0 (bypassing Li–Yau): Keeping the m = 0 term gives pt (θ) ≥
p
2
2
π/t e−π /(4t) ≥ e−π /(4t) for 0 < t ≤ π. For t > π, semigroup monotonicity gives
2
2
inf pt ≥ inf pπ ≥ e−π/4 > e−π/4 e−π /(4t) . Hence pt (θ) ≥ e−π/4 e−π /(4t) for all t > 0.
2
2 β
3
1
0k
Applying Theorem 1.1(ii) with p0 = 10
and t0 = 2β
gives t = p4β
and π4t = 10π
3 k , i.e.,
2

19
A0 (U(1)) = 10π
3 < 33. Substituting d = 1 and A0 (U(1)) < 33 into (11) gives 8(1) + 3 (33) = 217
(u1_explicit_linear_exponent_cert), proving (14) (and for β ≤ −1 by −I ∈ U(1)).

12


4.2

√
Two-Regime SU(2) Poisson Bound on S3 ( 2)

√
On SU(2) ∼
classes√are parametrized by
= S3 ( 2) with gHS (X, Y ) = − Tr(XY ), conjugacy
√
iθ
−iθ
θ ∈ [0, π] via U ∼ diag(e , e ), with dHS (I, U ) = 2θ, diam = 2π, D = 3, d = 2,
Weyl Haar measure π2 sin2 (θ) dθ, wβ (θ) = e2β cos θ /ZSU(2) (β) where ZSU(2) (β) = I1 (2β)/β, and
−∆gHS eigenvalues n(n + 2)/2 (n ≥ 0). Poisson summation of the character expansion pt (θ) =
P∞
−tn(n+2)/2 sin((n+1)θ) yields, for θ ∈ (0, π),
n=0 (n + 1)e
sin θ
!
√
2π X θ + 2πm
(θ + 2πm)2
t/2
pt (θ) = e
exp −
.
(30)
2t
2t3/2 m∈Z sin θ

2

√

√ 1/(4β) 3/2
2π
πe
β
and u2 /(2t0 ) = βu2 . Define
3/2 = 2
2t0
2
Because g ′ (u) = (1 − 2βu2 )e−βu , the function g is strictly decreasing on

Fix β ≥ 1 and set t0 := (2β)−1 , so et0 /2

g(u) := ue−βu .
[(2β)−1/2 , ∞).
(1) Lower bound on wβ (θ): Using 1 − cos θ ≥ π22 θ2 and sin θ ≤ θ on [0, π],
e

−2β

2
ZSU(2) (β) =
π

Z π

−2β(1−cos θ)

e
0

2
sin θ dθ ≤
π
2

Z ∞
0

4β

2

e− π2 θ θ2 dθ =

π 5/2
,
16 β 3/2

3/2

so wβ (θ) ≥ 16β
e−2β(1−cos θ) for all θ ∈ [0, π].
π 5/2
(2) Regime 1 (θ ∈ [0, 3π
4 ]): odd pairing around θ = 0 with ZERO positive tail. Regroup the
absolutely convergent sum (30) by pairing +k with −k (k ≥ 1):
X g(θ + 2πm)
m∈Z

sin θ

=

∞
X
θ −βθ2
g(2πk + θ) − g(2πk − θ)
e
+
sin θ
sin θ
k=1

(noting g(θ − 2πk) = −g(2πk − θ) since g is odd). For every k ≥ 1, θ ∈ [0, 3π
4 ], and β ≥ 1,
5π
25π 2
2
we have 2πk − θ ≥ 4 , hence 2β(2πk − θ) ≥ 8 > 30 > 1. Thus g is strictly decreasing
≤0
on [2πk − θ, 2πk + θ], so every k ≥ 1 summand is strictly nonpositive: g(2πk+θ)−g(2πk−θ)
sin θ
′
(extending continuously to√ θ = 0, where it equals 2g (2πk) < 0). Dropping all nonpositive
terms and using sinθ θ ≤ 3π4 2 < 3.34 and 2(1 − cos θ) ≤ θ2 yields
√
p1/(2β) (θ) ≤ 3.34 · 2 π e1/4 β 3/2 e−2β(1−cos θ)


h

∀θ ∈ 0,


3π i
, ∀β ≥ 1 .
4

3π
(3) Regime 2 (θ ∈ [ 3π
4 , π]): reflection pairing around θ = π. On [ 4 , π], regroup (30) by pairing
m ≥ 0 with −1 − m:

X g(θ + 2πm)
m∈Z

sin θ

=

∞
X

fm (t0 , θ),

m=0

fm (t0 , θ) :=

g(um ) − g(vm )
,
sin θ

where um := θ + 2πm ≤ vm := 2π(m + 1) − θ. Set ϕ := π − θ ∈ [0, π4 ]; then vm − um = 2ϕ
and sin θ = sin ϕ ≥ π2 ϕ uniformly on [ 3π
4 , π]. By the Mean Value Theorem on [um , vm ], since
2
3π
9π 2
2
u ≥ um ≥ 4 implies βu ≥ 16 > 5.5 > 1 and u 7→ 2βu2 e−βu is decreasing for βu2 ≥ 1,
fm (t0 , θ) ≤

2ϕ
2
sup |g ′ (u)| ≤ 2πβu2m e−βum
(2/π)ϕ u∈[um ,vm ]

(∀m ≥ 0).

For m = 0 (u0 = θ): let δ(θ) := θ2 − 2(1 − cos θ), which is increasing on (0, π] (δ ′ (θ) =
√
3π
9π 2
2(θ − sin θ) > 0). On [ 3π
2) > 2.1 > 1 (certified in
4 , π], δ(θ) ≥ δ( 4 ) = 16 − (2 +
C04; cleared-denominator integer check su2_split_gap_gt_21_tenths) and θ2 /δ(θ) is
d
strictly decreasing because dθ
(θ2 /δ(θ)) = 2θ(θ sin θ − 2(1 − cos θ))/δ(θ)2 < 0 (on [ 3π
4 , π],
√
√
3π
3π
′
√
(θ sin θ) = sin θ +θ cos θ ≤ (1− 4 )/ 2 < 0, so θ sin θ ≤ 4 2 < 1.67 < 2+ 2 ≤ 2(1−cos θ)),
13


while x 7→ xe−x is decreasing for x ≥ 1. Hence for all β ≥ 1 and θ ∈ [ 3π
4 , π) (and at θ = π
+
by continuity as ϕ → 0 ),
f0 (t0 , θ)
e−2β(1−cos θ)


θ2
9π 2 −δ(3π/4)
βδ(θ)e−βδ(θ) ≤ 2π ·
e
< 4.12
δ(θ)
16

≤ 2π

(with C04 also verifying < 4.129 independently across a 200-subinterval covering of [ 3π
4 , π]).
2 − 4) ≥
For all m ≥ 1: since um ≥ 2πm + 3π
2πm
and
2(1
−
cos
θ)
≤
4,
we
have
β(u
>
m
4
β(4π 2 m2 − 4) ≥ 35m2 > 1 for all β ≥ 1. Monotonicity of xe−x on [1, ∞) bounds the
2 2
m-th term uniformly for all β ≥ 1 by its β = 1 value Tm := 2π(4π 2 m2 )e−(4π m −4) . Since
2
Tm+1 /Tm ≤ 4e−12π < 10−40 for all m ≥ 1, the entire infinite tail obeys
∞
X

fm (t0 , θ)

m=1

e−2β(1−cos θ)

≤

T1
< 10−11
1 − 4e−12π2


∀θ ∈

h 3π

4

i


, π , ∀β ≥ 1 ,

certified end-to-end in outward-rounded 50-digit mpmath.iv in C04 (≤ 9.70×10−14 ), together
with a 350-subinterval covering of [0, π].
Combining Regimes 1 and 2 (extending to θ ∈ {0, π} by continuity of wβ and p1/(2β) ) gives
√
p1/(2β) (θ) ≤ 4.13 · 2 πe1/4 β 3/2 e−2β(1−cos θ) on all of [0, π], whence
wβ (θ)
8
1
≥
>
1/4
3
p1/(2β) (θ)
21
4.13 e π

(∀β ≥ 1, ∀θ ∈ [0, π]),

certified in C04 (p0 > 0.04865379, cleared-denominator integer check su2_poisson_p0_gt_
1
1
one_over_21). Applying Theorem 1.1(i)–(ii) with p0 = 21
, t0 = 2β
(corresponding to κ0 (SU(2)) =
1
2
2
2
2 in Theorem 1.1), and diam(SU(2)) = 2π yields A0 (SU(2)) = 42π < 415 and leading coefficient
8(2)+ 19
3 (415) < 2645 (cleared-denominator integer check su2_explicit_linear_exponent_cert),
establishing (15).

5

Proof of Theorem 1.5: Antiferromagnetic SO(3) Constant-Scale
Mixing

5.1

Bessel Monotonicity, Constant-Scale Mixing, and Two-Scale LSI

Proof of Theorem 1.5. Part (i). Bessel index monotonicity Ij (x) > Ij+1 (x) (x > 0, j ≥ 0) is a
classical result of Soni [13] (also derived via SO(3) character positivity in [6]) with an immediate
′
one-line ODE proof: from Ij′ (x) = xj Ij (x) + Ij+1 (x) and Ij+1
(x) = Ij (x) − j+1
x Ij+1 (x),

i
dh x
ex 
e Ij (x) − Ij+1 (x) =
j Ij (x) + (j + 1) Ij+1 (x) > 0
(∀x > 0),
dx
x
and at x = 0 we have I0 (0)−I1 (0) = 1 > 0 while Ij (0)−Ij+1 (0) = 0 for j ≥ 1, so strict monotonicity
on (0, ∞) gives Ij (x) > Ij+1 (x) > 0 for all x > 0 and all j ≥ 0. On SO(3), conjugacy classes are
θ
parametrized by θ ∈ [0, π] with Tr(U ) = 1 + 2 cos θ, Weyl Haar measure 1−cos
dθ, and spin-j
π

sin((j+ 12 )θ)
sin(θ/2) of dimension 2j + 1. Using χj (θ)(1 − cos θ) = cos(jθ) − cos((j + 1)θ)
R
P
2β
cos
θ
2β cos θ(U ) dU = I (2β)−I
and e
= I0 (2β)+2 ∞
j
j+1 (2β).
m=1 Im (2β) cos(mθ) gives SO(3) χj (U )e
ν
j
For β = −b ≤ 0, parity Iν (−2b) = (−1) Iν (2b) gives Ij (−2b)−Ij+1 (−2b) = (−1) (Ij (2b)+Ij+1 (2b)).

characters χj (θ) =

Therefore

ŵ−b (j) =

Ij (2b) + Ij+1 (2b)
1
≤
(2j + 1) (I0 (2b) + I1 (2b))
2j + 1

Part (ii). Expanding wβ∗n (U ) − 1 =
gives, for n = 4 and all β ≤ 0,
wβ∗4 − 1 ∞

≤

(∀b ≥ 0, ∀j ≥ 1).

P∞

n
j=1 (2j + 1) ŵβ (j) χj (U ) and using |χj (U )| ≤ 2j + 1

∞
X

1
π2
1
=
−1 < ,
2
(2j + 1)
8
4
j=1
14


where the strict bound < 41 also follows elementarily via (2j + 1)2 > 4j(j + 1) and induction (closed
for all N ∈ N in Lean odd_sq_sum_lt_quarter). Hence wβ∗4 (U ) ∈ [ 34 , 54 ] and osc(log wβ∗4 ) ≤ log 53
for all β ≤ 0.
For left-invariant
derivatives of χj (U√) = Tr(πj (U )) on (SO(3), gHS ), the
√
√ gHS -unit generator
E3 = J3 / 2 has spin-j eigenvalues im/ 2 (|m| ≤ j), so ∥dπ
√ j (X)∥op = j/ 2 for every gHS -unit
X ∈ so(3) by Ad-invariance. Thus |Xχj (U )| ≤ (2j + 1)j/ 2 and |XY χj (U )| ≤ (2j + 1)j 2 /2 for
all gHS -unit X, Y ∈ so(3). For n ≥ 9 and all β ≤ 0, writing h := wβ∗n − 1,
∞
X

1
,
(2j + 1)n−2
j=1
√
∞
X
j/ 2
sup |Xh| ≤ ε1 (n) :=
,
(2j + 1)n−2
∥X∥=1
j=1
∥h∥∞ ≤ ε0 (n) :=

sup

∥X∥=∥Y ∥=1

|XY h| ≤ ε2 (n) :=

∞
X

j 2 /2
.
(2j + 1)n−2
j=1

At n = 9, our 50-digit outward-rounded interval certifier (C05) asserts ε0 (9) ≤ 4.7155 × 10−4 ,
ε1 (9) ≤ 3.4491 × 10−4 , and ε2 (9) ≤ 2.6265 × 10−4 . For two distinct edges e ̸= e′ on ∂B, applying
the cyclic-invariance identity (28) gives ∇e ∇e′ log wβ∗9 (W∂B )(X, Y ) = (X̃(Ỹ log(1 + h)))(V0 ) for
gHS -unit X̃, Ỹ ∈ so(3) independent of the perturbation parameters, so the cross-Hessian operator
norm is bounded directly by
ε2 (9)
κop :=
+
1 − ε0 (9)


ε1 (9)
1 − ε0 (9)

2

≤ 2.6289 × 10−4

(establishing (18)). Because ρLSI (SO(3), gHS ) ≥ 14 , every single-edge conditional LSI constant on a
{3, 4, 5, 6} × {3, 4, 5, 6} block grid (area nB ≥ 9, perimeter ≤ 24, and summing κee′ := mee′ κop
P
P
over e′ ̸= e gives e′ ̸=e κee′ ≤ B∋e (|∂B| − 1)κop ≤ 46 κop ) obeys
ρe ≥

1
4


1 − ε0 (9)
1 + ε0 (9)

2

> 0.24952,

η :=

√
46 κop
< 0.0485 < 2 − 1,
ρmin

and therefore ρmin (1 − 2η − η 2 ) > 0.22475 > 15 (all explicitly asserted in C05, including the Lean
bracket inequalities κop < 2.63 × 10−4 and ρmin > 0.2495; cleared-denominator integer check
so3_n9_glauber_margin_cert). By the compact-Riemannian random-scan Glauber Dobrushin–
LSI theorem (Proposition A.3(i)), Ccoarse ≤ 5 uniformly for all L ≥ 4 and all β ≤ 0.
Part (iii). For L ∈ {1, 2, 3}, ΛL has L2 ≤ 9 plaquettes, each with osc(log wβ ) = 4|β|, so
Holley–Stroock gives CLS (µL,SO(3),β ) ≤ 4e36|β| . For every L ≥ 4, by the Frobenius partition
lemma (so3_scale2_partition), L decomposes into intervals in {3, 4, 5, 6} (specifically {4, 5, 6}
for L ̸= 7, and 3 + 4 for L = 7), forming a coarse rectangular partition B1 . Splitting each interval in
{3, 4, 5, 6} into at most 2 intervals in {2, 3} (3 = 3, 4 = 2 + 2, 5 = 2 + 3, 6 = 3 + 3) yields B0 (note
that for L = 7, the 3 × 3 block is a 1 × 1 merge with XB̃ = ∅, handled directly in Lemma 3.4), and
splitting into unit intervals yields the unit-plaquette grid B−1 = P (ΛL ) (matching the indexing
of Lemma 3.1). Because Lemma 3.2 and Lemma 3.4 hold for arbitrary nested rectangular p × q
partitions (including 3 × 3 merges at Scale 0 → −1):
• Scale 1 → 0 (B0 ≺ B1 , Pmax ≤ 24): Ce1 = Cecoarse ≤ 5, Γ21 ≤ 24 · 3β 2 = 72β 2 ; each of
P
2−nB ≤
the ≤ 4 sub-blocks in B0 has area nB ∈ {4, 6, 9}, so ∥wβ∗nB − 1∥∞ ≤ ∞
j=1 (2j + 1)
(1)

< 14 , whence osc(log wβ∗nB ) ≤ log 35 and Ccond ≤ 4( 53 )4 = 2500
81 < 31
2
e
(so3_n4_osc_and_holley_stroock). By Lemma 3.4, C0 ≤ (2 + (1 + 288β ) · 31) · 5 =
165 + 44640β 2 ≤ 44700(1 + β 2 ).
• Scale 0 → −1 (B−1 ≺ B0 , Pmax ≤ 12): Γ20 ≤ 12 · 3β 2 = 36β 2 ; each block in B0 is an
(0)
a × b merge (a, b ∈ {2, 3}) of at most 9 unit plaquettes, giving Ccond ≤ 4e36|β| . Since
2 + 4(1 + 144β 2 )e36|β| ≤ 576(1 + β 2 )e36|β| and (1 + β 2 )2 ≤ (1 + |β|)4 , Lemma 3.4 and
so3_antiferro_prefactor_cert give
P∞

j=1 (2j + 1)

−2

CLS (µL,SO(3),β ) ≤ 576 · 44700 (1 + β 2 )2 e36|β| ≤ 3 · 107 (1 + |β|)4 e36|β| .
15


5.2

Remark on Higher-Rank Antiferromagnetic SO(2k + 1)

Although not used in the SO(3) LSI proof above, the following elementary generating-function
identity motivates Open Problem 2 by showing that symmetric traceless (spherical) characters
decay as Ok (n−1 ) on the antiferromagnetic minimum manifold M− ∼
= RP2k ⊂ SO(2k + 1) for every
k ≥ 1 (controlling all remaining irreducible representations of SO(2k + 1) for k ≥ 2 remains open;
see Open Problem 2).
Proposition 5.1 (All-Rank SO(2k + 1) Antiferromagnetic Symmetric-Traceless Ratio). For every
integer k ≥ 1, every n ≥ 0, and every U0 ∈ M− = {2vv ⊤ − I : v ∈ S2k } ⊂ SO(2k + 1),
χ(n,0,...,0) (U0 )
2k − 1
= (−1)n
.
dim V(n,0,...,0)
2n + 2k − 1

(31)

. Since the
harmonic quotient
Proof. Conjugate U0 to diag(1, −1, . . . , −1) on R2k+1 = R1 ⊕ R2k

n+2k−2
V(n,0,...,0) = Symn (R2k+1 )/r2 Symn−2 (R2k+1 ) has dimension n+2k
and
TrSymn (U0 ) has
−
2k
2k
−1
−2k
generating function (1 − t) (1 + t) ,
∞
X
n=0

∞
X
1 − t2
1
n + 2k − 2 n
=
=
=
(−1)n
t .
2k
2k−1
(1 − t)(1 + t)
(1 + t)
2k − 2
n=0

!

χ(n,0,...,0) (U0 ) t

n

n+2k−2
Comparing coefficients and applying the exact binomial identity (2k −1)( n+2k
) = (2n+
2k −
2k

n+2k−2
2k − 1) 2k−2 (Lean shadows so_odd_binomial_identity for n ≥ 2 and so_odd_binomial_
n0_n1 for n ∈ {0, 1}) yields (31).


6

Formal Verification, Reproducibility, and Open Problems

6.1

Exact Scope of Machine Verification

All verification artifacts are publicly archived under the MIT license at https://github.com/
lluiseriksson/ym2d-dyadic-rg-lsi. To delineate the exact boundary between machinechecked discrete algebra, interval enclosures, and classical analysis:
• Standalone pure-Init Lean 4.36.0 (YM2DDyadicRG.lean): 47 public theorems compiled under strict warnings-as-errors (-DwarningAsError=true, lean-toolchain pinned
to v4.36.0) with zero external imports, audited via AuditAxioms.lean (logged in lean/
audit_axioms_output.txt) with zero sorryAx, zero Classical.choice, and zero Lean.of
ReduceBool. These comprise (a) genuine combinatorial, inductive, and telescoping theorems
over Nat—including top_scale_len_hi, balanced_bisection_invariant, so3_scale2_
partition, binomial_paley_zygmund_floor, dyadic_exponent_sum_lt, triSum_closed,
odd_sq_sum_lt_quarter (closed for all N ∈ N), and so_odd_binomial_identity (for all
k ≥ 1, n ≥ 0)—and (b) cleared-denominator integer-arithmetic checks (including elementary
identities such as half_split_sum, rg_multiplier_ge_two, and the parameterized bracket
reductions of Sections 4–5). Important scope boundary: the numerical bracket hypotheses
in Sections 4–5 (such as pi_hi ≤ 31416, pi2_hi ≤ 987, e14_hi ≤ 12841, kappa_hi ≤
263, and rho_lo ≥ 2495) are free Nat parameters not discharged in Lean. Lean certifies
no real-number or transcendental inequality; every real-analytic numerical bound is certified
exclusively by the 50-digit outward-rounded mpmath.iv layer below.
• Interval and exact-rational verifier (verify_zero_float.py): 2,853 checks across C01–
C06 (PASS_INTERVAL_AND_EXACT_Q, mpmath 1.3.0, 7/7 pytest -v -W error), audited
by an AST pass confirming zero Python IEEE-754 float() calls, zero float literals, and
zero math references (AST_AUDIT = (0,0,0)). Every series truncation tail is evaluated
strictly in outward-rounded 50-digit mpmath.iv. Specifically, C01 and C05(4) are exact
integer/Fraction verifications; C04 and C05(2–3) are rigorous outward-rounded interval
16


certificates explicitly asserting every decimal bound quoted in the text and discharging
every real-constant bracket parameter of Lean Sections 4–5 one-to-one (including the U(1)
midpoint Laplace floor, a 350-subinterval covering of [0, π] and uniform-in-β ≥ 1 tail bound
for SU(2), and the SO(3) random-scan Glauber margin > 0.22475 > 15 ); C02, C03, and
C05(1) are non-exhaustive finite-grid high-precision sanity checks on which no theorem
depends (with C03 assuming symmetric-decreasing unimodality of wβ∗k on S1 ); and C06
audits the script AST and the 47-theorem Lean axiom-audit log (2,806 checks if the audit log
is absent). The logged report_payload_sha256 hashes the JSON report for reproducibility
tracking.
• Classical analytic proofs (Sections 2–5 and Appendix A): All continuous Riemannian,
Lie-theoretic, and functional-analytic arguments (modulo the cited classical results: Li–
Yau [9], Otto–Villani/Bobkov–Gentil–Ledoux T2 [11, 2], Holley–Stroock [7], and Pinsker’s
inequality) are proved classically in this paper.
Table 1: Summary of certified numerical constants and machine-verified bounds (50-digit outwardrounded mpmath.iv + exact Fraction, 2,853 checks). For U(1), SU(2), and SO(3), all real-number
inequalities and Lean bracket parameters are asserted solely in mpmath.iv (C04/C05); Lean verifies
only the cleared-denominator integer arithmetic.
Result / Group

Regime

Certified Constant / Bound

Verification

Li–Yau floor (Theorem 1.1)
U(1) Wilson (Theorem 1.4)
SU(2) Wilson (Theorem 1.4)
SO(3) antiferro (Theorem 1.5)
SO(2k + 1) ratio (Proposition 5.1)
SU(N ) (N ≥ 5), SU(3)

t > 0, RicG ≥ 0
L ≥ 1, β ∈ R
L ≥ 1, β ∈ R
L ≥ 1, β ≤ 0
k ≥ 1, n ≥ 0
|β| ≥ β0

− diam(G)2 /(4t) exponent
3
p0 > 0.3183 > 10
; 217|β|
1
p0 > 0.0486 > 21
; 2645|β|
margin > 0.2247; 3 · 107 (1 + |β|)4 e36|β|
2k−1
|χ(n,0,...,0) (U0 )|/ dim = 2n+2k−1
log supL CLS = Θ(|β|)

C02 (45 iv sanity)
C04 (iv); Lean int. arith.
C04 (350-iv); Lean int. arith.
C05 (iv); Lean int. arith.
Lean (comb.) + C05 (52 Q)
Corollary 1.3

6.2

Open Problems

Open Problem 1. Low-rank Wilson scaling (U(1), SU(2), SU(3), SU(4) at β > 0): Corollary 1.3 settles log supL CLS = ΘN (β) for SU(N ) (N ≥ 5, β ≥ β0 (N )) and
antiferromagnetic SU(3) (β ≤ −β0 ), where single-plaquette metastability
barriers force exponential growth. For SU(2), SU(3), SU(4) at β > 0 and U(1)
on open boxes ΛL , no local-minimum barrier exists on a single plaquette; determining whether CLS (µL,G,β ) grows only polynomially in β (as established
for the heat-kernel action in [6, Theorem 1.2]) remains open.
Open Problem 2. General negative-β groups without −I (SO(2k + 1) for k ≥ 2, G2 ,
adjoint PSU(N )): Extending the linear-exponent LSI at β < 0 beyond
groups with −I ∈ G, SU(N ), and SO(3)—for instance by proving uniformin-β ≤ 0 constant-scale C 2 mixing across all irreducible representations of
SO(2k + 1) (k ≥ 2)—remains open.
Open Problem 3. Sharp linear prefactor: Tightening the multiscale dyadic RG prefactor
8d + 19
3 A0 (G) (for instance by replacing A0 |β|/nB with min(2dnB , A0 /nB )|β|
at low scales) toward the true single-plaquette metastability barriers remains
open.

A

Supporting Analytic Inputs (Modulo Classical Theorems)

Modulo cited classical results (Li–Yau heat-kernel bounds [9], Otto–Villani/Bobkov–Gentil–Ledoux
T2 [11, 2], Holley–Stroock perturbation [7], and Pinsker’s inequality), we provide complete proofs
of the heat-kernel minorization, Laplace upper bounds, uniform C 2 exponential mixing rate, a
compact-Riemannian random-scan Glauber Dobrushin–LSI theorem, and the small-|β| volumeuniform LSI without relying on unrefereed external proofs. For general G, the resulting group17


′ ) are existential (inheriting the non-explicit
dependent constants (p0 (G), K2 (G), γG , C3 (G), CG
Li–Yau and compactness constants); explicit leading constants for U(1) and SU(2) and a fully
explicit non-asymptotic bound for antiferromagnetic SO(3) are proved separately in Sections 4–5.

Proposition A.1 (Heat-Kernel Minorization and Laplace Upper Bounds). Let G ⊂ U(d) be a
compact connected D-dimensional matrix Lie group equipped with gHS .
(i) (β ≥ 1) There exist constants κ0 (G) > 0, p0 (G) ∈ (0, 1], and K2 (G) > 0 depending only on
G such that for all β ≥ 1 and U ∈ G,
wβ (U ) ≥ p0 (G) pt0 (U )


t0 :=


1
,
4κ0 (G)β

∥wβ ∥∞ ≤ K2 (G) (2 + β)D/2 .

(ii) (Odd-N SU(N ), β ≤ −1) Let G = SU(N ) with odd N = 2m + 1 ≥ 3. There exist constants
′
q0 (N ) ∈ (0, 1], κ−
0 (N ) > 0, and K2 (N ) > 0 such that for all β ≤ −1 and U ∈ SU(N ),
wβ∗2 (U ) ≥ q0 (N ) p2t0 (U )


t0 :=


1
,
4κ−
0 (N )|β|

∥wβ ∥∞ ≤ K2′ (N ) (2 + |β|)D/2 .

Proof. (i) For any U = exp(X) ∈ G with minimizing geodesic tangent X ∈ g (∥X∥HS = dG (I, U )),
P
the eigenvalues eiθj of U satisfy dj=1 θj2 = ∥X∥2HS = dG (I, U )2 and
d
X

d
1X
1
θj2 = dG (I, U )2 .
d − ℜ Tr(U ) =
(1 − cos θj ) ≤
2
2
j=1
j=1
β

2

Hence eβℜ Tr(U ) ≥ eβd e− 2 dG (I,U ) globally on G. Restricting the integral ZG (β) = G eβℜ Tr(U ) dU
to the geodesic ball B(I, β −1/2 ) (whose Haar volume is ≥ cvol (G)β −D/2 for β ≥ 1) yields
ZG (β) ≥ cvol (G)e−1/2 β −D/2 eβd , proving ∥wβ ∥∞ = eβd /ZG (β) ≤ K2 (G)(2 + β)D/2 . Conversely,
since I is the unique global maximum of ℜ Tr(U ) on G ⊂ U(d) with non-degenerate Hessian HessI (−ℜ Tr)(X, X) = ∥X∥2HS , compactness of G yields a constant c1 (G) > 0 such that
d − ℜ Tr(U ) ≥ c1 (G)dG (I, U )2 for all U ∈ G. Integrating over G in exponential coordinates gives
ZG (β) ≤ K4 (G)β −D/2 eβd for all β ≥ 1. On the other hand, the Li–Yau Gaussian upper bound [9]
(with parameter
ε = 1, giving 4 + ε = 5, combined with the compact-manifold volume lower bound
√
Vol(B(I, t)) ≥ cvol (G)tD/2 for t ∈ (0, 1]) gives pt (U ) ≤ KLY (G)t−D/2 exp(−dG (I, U )2 /(5t))
for all t ∈ (0, 1] and U ∈ G. Setting t0 := 4κ10 β with κ0 = 1 (so 5t10 = 45 β > 12 β) and
p0 (G) := min(1, (K4 (G)KLY (G)4D/2 )−1 ) ∈ (0, 1], we obtain for all β ≥ 1 and U ∈ G,
wβ (U ) =

R

β D/2 − β dG (I,U )2
e−β(d−ℜ Tr(U ))
≥
e 2
≥ p0 (G) pt0 (U ).
e−βd ZG (β)
K4 (G)

(ii) For G = SU(N ) with N = 2m + 1 ≥ 3 and β = −b ≤ −1, by conjugation invariance
P
of ℜ Tr, minimizing ℜ Tr(U ) over SU(N ) reduces to minimizing N
j=1 cos θj over the maximal
PN
N
−1
N
torus T
= {(θ1 , . . . , θN ) ∈ (R/2πZ) : j=1 θj ≡ 0 (mod 2π)}, a compact manifold without
boundary, so every global minimum is a constrained Lagrange critical point. We verify that the
global minimum is attained uniquely at the two central elements ζ± I := e±iπ(N −1)/N I with value
mN := −N cos(π/N ) < 0. By Lagrange multipliers, any critical point obeys sin θj = λ for all j,
so every eigenangle takes at most two values α and π − α (α ∈ [− π2 , π2 ], hence cos α ≥ 0). If r
angles equal π − α and N − r equal α (0 ≤ r ≤ N ), then ℜ Tr(U ) = (N − 2r) cos α. Checking
the parity of N = 2m + 1: the minimum of (N − 2r) cos α occurs when all N angles are equal
(r = N , cos α = cos(π/N ) with π − α = ±π(N − 1)/N , giving −N cos(π/N )), since any mixed
π2
π
configuration (1 ≤ r ≤ N − 1) satisfies |N − 2r| cos α ≤ N − 2 < N (1 − 2N
2 ) < N cos( N ) for
2
π2
every odd N ≥ 3 (because 2N
≤ π6 < 2). Near U = ζ± exp(X) (X ∈ su(N )), ℜ Tr(ζ± exp(X)) =
cos( π(NN−1) )ℜ Tr(exp(X))∓sin( π(NN−1) )ℑ Tr(exp(X)), and since Tr(X) = 0 and Tr(X 2 ) = −∥X∥2HS
(so ℑ Tr(exp(X)) = O(∥X∥3HS )), the Taylor expansion is
ℜ Tr(ζ± exp(X)) − mN =

π
1
cos
∥X∥2HS + O(∥X∥3HS ).
2
N

18


Thus both ζ+ I and ζ− I are strict non-degenerate global minima of ℜ Tr. Repeating the geodesicball Laplace argument around ζ± I yields c− (N )b−D/2 e−bmN ≤ ZSU(N ) (−b) ≤ K− (N )b−D/2 e−bmN
for all b ≥ 1, which gives ∥w−b ∥∞ ≤ K2′ (N )(2 + b)D/2 . Moreover, since ζ+ ζ− = 1, for every
−1
V ∈ SU(N ) and U ∈ B(ζ+ I, b−1/2 ) we have dG (ζ− I, U −1 V ) = dG (U ζ+
, V ) ≤ dG (ζ+ I, U ) +
−1/2
−1
2
−1
2
dG (I, V ) ≤ b
+ dG (I, V ), so dG (ζ− I, U V ) ≤ 2b + 2dG (I, V ) . Using the global quadratic
upper bound ℜ Tr(ζ± W )−mN ≤ c2 (N )dG (I, W )2 (from Taylor expansion near I plus compactness)
and integrating U over B(ζ+ I, b−1/2 ) (volume ≥ cvol b−D/2 ) yields
Z

∗2
w−b
(V ) ≥

B(ζ+ I,b−1/2 )

w−b (U ) w−b (U −1 V ) dU
2

≥ c3 (N ) bD/2 e−2c2 (N )b dG (I,V ) ≥ q0 (N ) p2t0 (V )
1
−1 with κ− (N ) := max(1, 5c (N )) (ensuring both 2t ≤ 1 ≤ 1 and
for t0 = (4κ−
2
0
0 (N )b)
0
2
5(2t0 ) =
2 −
5 κ0 (N )b ≥ 2c2 (N )b for all b ≥ 1) and the Li–Yau Gaussian upper bound on p2t0 .

Proposition A.2 (Uniform C 2 Exponential Mixing). Let G ⊂ U(d) be a compact connected matrix
Lie group with first nonzero Laplacian eigenvalue µ1 (G) > 0. In every regime of Theorem 1.1(iii)
(|β| ≥ 1), there exist constants γG > 0 and C3 (G) > 0 depending only on G such that
wβ∗n − 1 C 2 (G)

≤ C3 (G) (2 + |β|)

3D
+2
4

γG (n − 2)
exp −
1 + |β|


(∀n ≥ 3).

(32)

Proof. Suppose first that β ≥ 1, so Proposition A.1(i) gives wβ = p0 pt0 + (1 − p0 )ν with
p0 = p0 (G) ∈ (0, 1] and t0 = (4κ0 (G)β)−1 . For every nontrivial irreducible representation λ ̸= 0 of
G with −∆gHS eigenvalue µλ ≥ µ1 (G) > 0, the normalized Peter–Weyl Fourier coefficient satisfies
p̂t0 (λ) = e−t0 µλ and |ν̂(λ)| ≤ 1, hence
|ŵβ (λ)| ≤ p0 e−t0 µλ + (1 − p0 ) = 1 − p0 1 − e−t0 µλ


≤ 1 − p0 1 − e−t0 µ1 (G) .


+
1 (G) p0 (G)
Using 1 − e−u ≥ min( u2 , 21 ) for u > 0 and 1 − x ≤ e−x yields, for γG
:= min( p0 (G)µ
8κ0 (G) , 2 ) > 0
and all β ≥ 1,

1
,
|ŵβ (λ)| ≤ exp −p0 (G) min
8κ0 (G)β 2


 µ (G)
1


γ+
≤ exp − G
1+β

!

.

For β ≤ −1 when −I ∈ G, wβ (U ) = w|β| (−U ) implies |ŵβ (λ)| = |χλ (−I)/dλ | · |ŵ|β| (λ)| =
+
|ŵ|β| (λ)| ≤ exp(−γG
/(1 + |β|)) (since −I acts as ±I on each irreducible representation). For
odd-N SU(N ) at β ≤ −1, Proposition A.1(ii) gives wβ∗2 = q0 (N )p2t0 + (1 − q0 (N ))ν̃ with
−1
∗2
t0 = (4κ−
0 (N )|β|) . Applying the same spectral estimate to wβ yields
µ1 (G)
1
.
|ŵβ (λ)| ≤ exp −q0 (N ) min
,
4κ−
0 (N )|β| 2
!


2

(N )µ1 (G) q0 (N )
−
+ −
Define γG
:= min( q08κ
, 4 ) > 0, and set γG := min(γG
, γG ) for odd-N SU(N ) (and
−
(N )
0

(N )µ1 (G)
2γG
+
2
0 (N )µ1 (G)
γG := γG
otherwise). For every |β| ≥ 1, we have q4κ
≥ 1+|β|
· q08κ
≥ 1+|β|
and
−
−
(N )|β|
(N )
0

0

q0 (N )
)
2γG
2γG
= 2 · q0 (N
(since 1 + |β| ≥ 2 > 1), hence |ŵβ (λ)|2 ≤ exp(− 1+|β|
) and |ŵβ (λ)| ≤
≥ 1+|β|
2
4
γG
exp(− 1+|β| ) uniformly across both signs of β!
By Parseval’s identity on L20 (G), for every n ≥ 3,
∗(n−1)
wβ
− 1 L2 (G)

γG (n − 2)
≤ exp −
1 + |β|


∥wβ − 1∥L2 (G) ≤

19


1/2
∥wβ ∥∞
exp

γG (n − 2)
−
.
1 + |β|


∗(n−1)

Writing wβ∗n − 1 = (wβ
− 1) ∗ wβ and applying Young’s convolution inequality for left-invariant
R
derivatives (X(f ∗ g) = f ∗ (Xg), XY (f ∗ g) = f ∗ (XY g) when f ∗ g(U ) = f (V )g(V −1 U ) dV )
gives
wβ∗n − 1 C 2 (G) ≤

∗(n−1)

− 1 L1 (G) ∥wβ ∥C 2 (G) ≤

wβ

∗(n−1)

wβ

− 1 L2 (G) ∥wβ ∥C 2 (G) .

Since ∥wβ ∥C 2 (G) ≤ K5 (G)(1 + |β|)2 ∥wβ ∥∞ (from ∇ℜ Tr and ∇2 ℜ Tr bounded on G) and ∥wβ ∥∞ ≤
max(K2 (G), K2′ (G))(2 + |β|)D/2 by Proposition A.1, we obtain (32).
Proposition A.3 (Compact-Riemannian Random-Scan Glauber Dobrushin–LSI Theorem and
Small-|β| LSI). Let G ⊂ U(d) be a compact connected matrix Lie group equipped with gHS .
Q
(i) (Random-scan Glauber Dobrushin–LSI theorem on G|E| ) Let ν(dU ) = Z −1 e−H(U ) e∈E dUe
L
be a smooth probability measure on the finite product manifold (G|E| , e∈E gHS ). Assume
every single-edge conditional law νe (· | U−e ) satisfies LSI(ρ−1
min ) on (G, gHS ) uniformly in U−e
′
(ρmin > 0), and for every pair of distinct edges e ̸= e , the symmetric cross-Hessian operator
norm satisfies supU ∥∇e ∇e′ H(U )∥op ≤ κee′ = κe′ e . If
X
√
max
κee′ ≤ η ρmin
with 0 ≤ η < 2 − 1,
e∈E

e′ ̸=e

then ν satisfies LSI with volume-independent constant
CLS (ν) ≤

1
.
ρmin 1 − 2η − η 2

(33)

′ > 0 depending only on G such that
(ii) (Small-|β| volume-uniform LSI) There exists CG
′
CLS (µL,G,β ) ≤ CG for all L ≥ 1 and all |β| ≤ 1.

Proof. (i) For any smooth f > 0 on G|E| and any e ∈ E, define (Pe f )(U ) := Eνe (·|U−e ) [f ],
√
√
P
ge := ∥∇e f ∥gHS , ae := (Eν [ge2 ])1/2 , and E(f ) := e∈E a2e . Clearly ∇e Pe f = 0. For every e′ ̸= e,
differentiating under the integral sign gives
∇e′ (Pe f ) = Pe (∇e′ f ) − Covνe (·|U−e ) (f, ∇e′ H).
Fix any gHS -unit tangent vector v ∈ TUe′ G and set ϕ(Ue ) := ⟨v, ∇e′ H(Ue , U−e )⟩gHS . Because the
product metric on G|E| has zero cross-Christoffel symbols (∇Xe Ye′ = 0 for e ̸= e′ ), ∥∇e ϕ∥gHS ≤ κee′
everywhere on G, so ϕ is κee′ -Lipschitz with respect to dG . By the Otto–Villani and Bobkov–Gentil–
Ledoux theorem on the compact smooth Riemannian manifold (G, gHS ) [11, 2], single-site LSI(ρ−1
min )
2
implies Talagrand’s quadratic transport-entropy inequality W2 (µ, νe (· | U−e ))2 ≤ ρmin
KL(µ∥νe (· |
U−e )) for all probability measures µ on G (with no curvature assumption on G). Applying
Kantorovich–Rubinstein duality, T2 (ρmin ), and LSI(ρ−1
min ) to dµ̃ := (f /Pe f ) dνe (· | U−e ) yields
s

Covνe (·|U−e ) (f, ϕ) ≤ (Pe f ) κee′ W2 (µ̃, νe ) ≤ κee′
≤

2
ρmin

(Pe f ) Entνe (f )

2κee′ q
(Pe f ) Pe (ge2 ).
ρmin

√
√
Taking sup∥v∥=1 , dividing by 2 Pe f , and applying Cauchy–Schwarz to ∥Pe (∇e′ f )∥/(2 Pe f ) ≤
q

Pe (ge2′ ) yields
∇e′

p

Pe f g

HS

≤

q

Pe (ge2′ ) +

κee′ q
Pe (ge2 )
ρmin

(∀e′ ̸= e).

2
2
−1 2
′
Squaring via Young’s inequality
√ (x2+ y) ≤ 2(1 + ε)x + (1 + ε )y with ε := κee /ρmin whenever
κee′ > 0 (and directly ∥∇e′ Pe f ∥ ≤ Pe (ge′ ) whenever κee′ = 0, requiring no ε), taking Eν [ · ]

20


(using ν-invariance Eν [Pe (·)] = Eν [·]), and summing over all e′ ̸= e and then over all e ∈ E (using
P
symmetry κee′ = κe′ e and e′ ̸=e κee′ ≤ ηρmin ) yields the random-scan Glauber energy contraction
(cf. [15])
1 X
1 − 2η − η 2
E(Pe f ) ≤ ϑ E(f ),
ϑ := 1 −
< 1.
|E| e∈E
|E|
On the other hand, averaging the single-site entropy chain rule Entν (f ) = Eν [Entνe (·|U−e ) (f )] +
2
Entν (Pe f ) ≤ ρmin
a2e + Entν (Pe f ) over all e ∈ E and iterating T times gives
Entν (f ) ≤

TX
−1
X
2
1
Entν (PeT · · · Pe1 f ).
ϑt E(f ) +
T
|E| ρmin t=0
|E| e ,...,e ∈E
1

T

Because |E| is finite and H is bounded on compact G|E| , Holley–Stroock gives a finite qualitative
constant Cqual (ν) < ∞, so the remainder is at most 2Cqual (ν) ϑT E(f ) → 0 as T → ∞. Letting
2
T → ∞ gives Entν (f ) ≤ ρmin (1−2η−η
2 ) E(f ), proving (33).
(ii) On the compact interval |β| ≤ 1, the smooth density wβ obeys inf |β|≤1,U ∈G wβ (U ) ≥
e−2d > 0 (uniform Doeblin minorization wβ ≥ e−2d · 1) and M2 (G) := sup|β|≤1 ∥wβ ∥C 2 (G) < ∞.
∗(n−1)

Hence for every |β| ≤ 1 and n ≥ 2, ∥wβ
− 1∥L1 (G) ≤ 2(1 − e−2d )n−1 and ∥wβ∗n − 1∥C 2 (G) ≤
−2d
n−1
2M2 (G)(1 − e )
. Because the interaction degree on a scale-J0 grid of Lemma 3.1 with
J
0
m0 := 2 (block side lengths in [m0 , 2m0 − 1], area ≥ m20 , perimeter ≤ 8m0 ) is at most
2
2(8m0 − 1) = O(m0 ) while (1 − e−2d )m0 −1 decays super-exponentially in m0 , there exists an integer
J0 = J0 (G) ≥ 1 (m0 = 2J0 ) such that for all n ≥ m20 and |β| ≤ 1, osc(log wβ∗n ) ≤ 14 log 2 and
2(8m0 − 1)

∥wβ∗n − 1∥C 2
∥wβ∗n − 1∥2C 1
+
1 − ∥wβ∗n − 1∥∞ (1 − ∥wβ∗n − 1∥∞ )2

!

≤

1 1
· ρLSI (G).
8 2

By Part (i) (using the cross-Hessian identity (28) to bound κee′ = mee′ κop ), the coarse measure
on the scale-J0 grid of Lemma 3.1 satisfies Ccoarse ≤ 4ρLSI (G)−1 uniformly for all L ≥ m0 and
2
|β| ≤ 1. One application of Lemma 3.2 and Lemma 3.4 (with Ccond ≤ ρLSI (G)−1 e8dm0 , and direct
′ uniformly for all L ≥ 1 and |β| ≤ 1.
Holley–Stroock for 1 ≤ L < m0 ) yields CLS (µL,G,β ) ≤ CG

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer, 1985, pp. 177–206.
[2] S. G. Bobkov, I. Gentil, and M. Ledoux, Hypercontractivity of Hamilton–Jacobi equations, J.
Math. Pures Appl. 80 (2001), 669–696.
[3] B. K. Driver, YM2 : Continuum expectations, lattice convergence, and lassos, Comm. Math.
Phys. 123 (1989), 575–616.
[4] M. Émery and J. E. Yukich, A simple proof of the logarithmic Sobolev inequality on the circle,
Séminaire de Probabilités XXI, Lecture Notes in Math. 1247, Springer, 1987, pp. 173–175.
[5] L. Eriksson, All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang–Mills
Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum
Metastability, AIRR.SCIENCE Record ARR-2026-4MJFWXS04X9WP8TJ (December 11, 2026),
https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/.
[6] L. Eriksson, Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel
LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang–
Mills Theory, AIRR.SCIENCE Record ARR-2026-6T90JZ8PJY9MCVF1 (December 9, 2026),
https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/.
21


[7] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J.
Stat. Phys. 46 (1987), 1159–1194.
[8] T. Lévy, Yang–Mills measure on compact surfaces, Mem. Amer. Math. Soc. 166 (2003),
no. 790.
[9] P. Li and S.-T. Yau, On the parabolic kernel of the Schrödinger operator, Acta Math. 156
(1986), 153–201.
[10] C. E. Mueller and F. B. Weissler, Hypercontractivity for the heat semigroup for ultraspherical
polynomials and on the n-sphere, J. Funct. Anal. 48 (1982), 252–283.
[11] F. Otto and C. Villani, Generalization of an inequality by Talagrand and links with the
logarithmic Sobolev inequality, J. Funct. Anal. 173 (2000), 361–400.
[12] L. Piazza and H. Shen, Log-Sobolev inequalities for two-dimensional lattice Yang–Mills,
arXiv:2610.35286 (October 26, 2026).
[13] R. P. Soni, On an inequality for modified Bessel functions, J. Math. and Phys. 44 (1965),
406–407.
[14] F. B. Weissler, Logarithmic Sobolev inequalities and hypercontractive estimates on the circle,
J. Funct. Anal. 37 (1980), 218–234.
[15] B. Zegarlinski, The strong decay to equilibrium for the stochastic dynamics of unbounded spin
systems on a lattice, Comm. Math. Phys. 175 (1996), 401–432.

22
