# All-Rank Antiferromagnetic SO(2k+1) Constant-Scale Mixing, Doob h-Transformed Non-Colliding Walk Monotonicity, and Linear-Exponent Log-Sobolev Inequalities on Open Boxes and Periodic Tori

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/](https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/ARR-2026-4MFVARBEJT8NZBQY-v1.pdf](https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/ARR-2026-4MFVARBEJT8NZBQY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4MFVARBEJT8NZBQY` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** Lattice Yang-Mills theory, Logarithmic Sobolev inequality, Odd orthogonal groups, Karlin-McGregor theorem, Doob h-transform, Monotone coupling, Periodic torus, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264mfvarbejt8nzbqy.v1](https://n2t.net/ark:/77985/a1arr20264mfvarbejt8nzbqy.v1)

## How to Cite

> Lluis Eriksson (2026). All-Rank Antiferromagnetic SO(2k+1) Constant-Scale Mixing, Doob h-Transformed Non-Colliding Walk Monotonicity, and Linear-Exponent Log-Sobolev Inequalities on Open Boxes and Periodic Tori. AIRR.SCIENCE, ARR-2026-4MFVARBEJT8NZBQY (v1). https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/

```bibtex
@article{arr_2026_4mfvarbejt8nzbqy,
  author  = {Lluis Eriksson},
  title   = {{All-Rank Antiferromagnetic SO(2k+1) Constant-Scale Mixing, Doob h-Transformed Non-Colliding Walk Monotonicity, and Linear-Exponent Log-Sobolev Inequalities on Open Boxes and Periodic Tori}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4MFVARBEJT8NZBQY (v1)},
  url     = {https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/},
}
```

## Abstract

We establish all-coupling volume-uniform logarithmic Sobolev inequalities (LSI) for antiferromagnetic odd orthogonal two-dimensional lattice Yang-Mills theory (SO(2k+1) at beta <= 0, for every integer k >= 1) on both open boxes Lambda_L = {0,...,L}^2 and periodic tori T_L^2 = (Z/LZ)^2, addressing Open Problem 2 of Eriksson (2026b) across the entire B_k series. Unlike groups containing -I, the antiferromagnetic minimum of Tr(U) on SO(2k+1) is attained on the positive-dimensional projective conjugacy class M_- ~= RP^{2k} rather than isolated central points, rendering standard heat-kernel minorization ineffective at large |beta|. Our central analytic step is an exact probabilistic representation and monotone coupling for the antiferromagnetic Peter-Weyl coefficients hat{w}_{-b}(lambda) (b = -beta >= 0, lambda = (lambda_1 >=... >= lambda_k >= 0)): via the Weyl integration formula and the Andreief identity, (-1)^{|lambda|} dim(V_lambda) hat{w}_{-b}(lambda) = Q_b(rho, ell) / Q_b(rho, rho) equals a ratio of Karlin-McGregor non-colliding transition kernels for k continuous-time simple symmetric random walks on Z_{>= 0} + 1/2 with Neumann reflection at 0. We prove via discrete Andreief summation that the Vandermonde polynomial h(ell) = prod_{1 <= i < j <= k} (ell_i^2 - ell_j^2) satisfies Q_b h = h identically, identify the Doob h-transformed semigroup P_b(ell, ell') = (h(ell')/h(ell)) Q_b(ell, ell') with the uniformized rate-4k chain e^{-4kb} sum_{m=0}^infty ((4kb)^m/m!) K_{4k}^m, and construct an explicit one-step monotone coupling of K_{4k} on the Weyl chamber W_k. This proves the sharp uniform-in-b Fourier decay bound 0 <= (-1)^{|lambda|} hat{w}_{-b}(lambda) <= prod_{i=1}^k (2k - 2i + 1)/(2 lambda_i + 2k - 2i + 1) for all k >= 1, b >= 0, and lambda, saturated as b -> infty. Consequently, w_{-b}^{*n} -> 1 in C^2(SO(2k+1)) exponentially in n >= 4k + 2 with an explicit closed-form prefactor C_mix(k) completely independent of beta <= 0, and an explicit closed-form sufficient coarse block side length m_suff(k) = ceil(2 k^{3/2}) + 4. Applying a unified embedded-rectangle renormalization-group (RG) marginalization, Pinsker-Young one-scale LSI induction, and random-scan Glauber Dobrushin-LSI criterion yields: (i) absence of coarse-scale topological freezing on T_L^2 at beta <= 0 (uniform coarse constant C_coarse <= 16/(2k-1) for all L >= 2 m_*(k) and beta <= 0), and (ii) all-coupling volume-uniform linear-exponent LSI bounds C_LS(mu_{Lambda_L / T_L^2, SO(2k+1), beta}) <= C_1(k) (1 + |beta|)^2 exp(C_0(k)|beta|) for all L >= 1 and beta <= 0 on both Lambda_L and T_L^2 (qualitatively improving previous double-exponential torus bounds to single-exponential in |beta|). For SO(5) (k=2) and SO(7) (k=3), we establish fully explicit non-asymptotic bounds 6.3e7 (1+|beta|)^4 e^{200|beta|} and 1.1e7 (1+|beta|)^4 e^{588|beta|} on Lambda_L (and on T_L^2 for L >= 8 and L >= 12, with (4/3)e^{392|beta|} and (4/5)e^{1452|beta|} for smaller tori). Modulo cited classical theorems, all analytic proofs are complete in the paper. Discrete algebraic, coupling-monotonicity, partition, and k=2 general / k=3 witness harmonicity identities -- together with cleared-denominator integer checks whose 8 numerical bracket parameters are free Nat hypotheses not discharged in Lean -- are formalized in standalone pure-Init Lean 4.36.0 (32 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool); all real-number inequalities and all 8 Lean bracket parameters are discharged one-to-one by a 50-digit outward-rounded mpmath.iv and exact-rational verifier (1,378 checks, AST_AUDIT = (0,0,0), 7/7 pytest -W error; archived with SHA-256 hashes).

## Full Text

AIRR.SCIENCE · ARR-2026-4MFVARBEJT8NZBQY v1 [Mathematical physics] 12 Dec 2026

All-Rank Antiferromagnetic SO(2k + 1) Constant-Scale
Mixing, Doob h-Transformed Non-Colliding Walk
Monotonicity, and Linear-Exponent Log-Sobolev
Inequalities on Open Boxes and Periodic Tori
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026

Abstract
We establish all-coupling volume-uniform logarithmic Sobolev inequalities (LSI) for antiferromagnetic odd orthogonal two-dimensional lattice Yang–Mills theory (SO(2k + 1) at β ≤ 0,
for every integer k ≥ 1) on both open boxes ΛL = {0, . . . , L}2 and periodic tori T2L = (Z/LZ)2 ,
addressing Open Problem 2 of Eriksson (2026b) across the entire Bk series. Unlike groups
containing −I, the antiferromagnetic minimum of Tr(U ) on SO(2k + 1) is attained on the
positive-dimensional projective conjugacy class M− ∼
= RP2k rather than isolated central points,
rendering standard heat-kernel minorization ineffective at large |β|. Our central analytic step
is an exact probabilistic representation and monotone coupling for the antiferromagnetic Peter–
Weyl coefficients ŵ−b (λ) (b = −β ≥ 0, λ = (λ1 ≥ · · · ≥ λk ≥ 0)): via the Weyl integration
formula and the Andréief identity, (−1)|λ| dim(Vλ ) ŵ−b (λ) = Qb (ρ, ℓ)/Qb (ρ, ρ) equals a ratio
of Karlin–McGregor non-colliding transition kernels for k continuous-time simple symmetric
random walks on Z≥0 + 12 with Neumann reflection atQ0. We prove via discrete Andréief
summation that the Vandermonde polynomial h(ℓ) = 1≤i<j≤k (ℓ2i − ℓ2j ) satisfies Qb h = h
′

)
′
identically, identify the Doob h-transformed semigroup Pb (ℓ, ℓ′ ) = h(ℓ
h(ℓ) Qb (ℓ, ℓ ) with the unim
P
∞
m
formized rate-4k chain e−4kb m=0 (4kb)
m! K4k , and construct an explicit one-step monotone
coupling of K4k on the Weyl chamber Wk . This proves the sharp uniform-in-b Fourier decay
bound

0 ≤ (−1)|λ| ŵ−b (λ) ≤

k
Y

2k − 2i + 1
2λi + 2k − 2i + 1
i=1

\
(∀k ≥ 1, ∀b ≥ 0, ∀λ ∈ SO(2k
+ 1)),

∗n
which is saturated as b → ∞. Consequently, w−b
→ 1 in C 2 (SO(2k + 1)) exponentially in
n ≥ 4k + 2 with an explicit closed-form prefactor Cmix (k) completely independent of β ≤ 0,
and an explicit closed-form sufficient coarse block side length msuff (k) = ⌈2k 3/2 ⌉ + 4. Applying
a unified embedded-rectangle renormalization-group (RG) marginalization, Pinsker–Young
one-scale LSI induction, and random-scan Glauber Dobrushin–LSI criterion yields: (i) absence
16
of coarse-scale topological freezing on T2L at β ≤ 0 (uniform coarse constant Ccoarse ≤ 2k−1
for all L ≥ 2m∗ (k) and β ≤ 0), and (ii) all-coupling volume-uniform linear-exponent LSI
bounds CLS (µΛL /T2L , SO(2k+1), β ) ≤ C1 (k)(1 + |β|)2 exp(C0 (k)|β|) for all L ≥ 1 and β ≤ 0
on both ΛL and T2L (qualitatively improving previous double-exponential torus bounds to
single-exponential in |β|). For SO(5) (k = 2) and SO(7) (k = 3), we establish fully explicit
non-asymptotic bounds 6.3 · 107 (1 + |β|)4 e200|β| and 1.1 · 107 (1 + |β|)4 e588|β| on ΛL (and on T2L
for L ≥ 8 and L ≥ 12, with e392|β| and e1452|β| for smaller tori). Modulo cited classical theorems
(Weyl character/integration formulas, Karlin–McGregor, Bakry–Émery, Otto–Villani/Bobkov–
Gentil–Ledoux T2 , Holley–Stroock, and Pinsker), all analytic proofs are complete in the paper.
Discrete algebraic, coupling-monotonicity, partition, and k = 2 general / k = 3 witness
harmonicity identities—together with cleared-denominator integer checks whose 8 numerical

1


bracket parameters are free N hypotheses not discharged in Lean—are formalized in standalone
pure-Init Lean 4.36.0 (32 theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool);
all real-number inequalities and all 8 Lean bracket parameters are discharged one-to-one by a
50-digit outward-rounded mpmath.iv and exact-rational verifier (1,378 checks, AST_AUDIT =
(0,0,0), 7/7 pytest; archived with SHA-256 hash).

Contents
1 Introduction and Main Results
1.1 Geometric Setup, Metric Normalization, and Single LSI Convention . . . . . . . .
1.2 Statements of the Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Proof of Theorem 1.1: Andréief–Karlin–McGregor and Doob h-Transform
Monotonicity
5
2.1 Exact Andréief–Karlin–McGregor Identity . . . . . . . . . . . . . . . . . . . . . . . 5
2.2 Exact Harmonicity Qb h = h, Uniformization, and Rate-4k Monotone Coupling . . 7
3 Proof of Theorem 1.2: All-Rank Constant-Scale C 2 Mixing

9

4 Unified Open-Box and Periodic-Torus RG Framework and Proof of Theorem 1.3 11
4.1 Embedded-Rectangle RG Marginalization on ΛL and T2L . . . . . . . . . . . . . . . 11
4.2 Random-Scan Glauber Dobrushin–LSI, Cyclic Cross-Hessian, and Pinsker–Young . 12
5 Proof of Theorem 1.4: Explicit Non-Asymptotic SO(5) and SO(7) Bounds

14

6 Formal Verification Boundary and Open Problems
16
6.1 Exact Scope of Machine Verification . . . . . . . . . . . . . . . . . . . . . . . . . . 16
6.2 Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17

1

Introduction and Main Results

Recent progress on all-coupling volume-uniform logarithmic Sobolev inequalities (LSI) for twodimensional lattice Yang–Mills theory with Wilson action has highlighted a sharp structural divide
between ferromagnetic (β ≥ 0) and antiferromagnetic (β < 0) gauge groups [4, 10, 13, 5, 6]. (We
note that [13] is a recent arXiv preprint and [5, 6, 7] are unrefereed archival records cited strictly
for context and comparison; all proofs in the present paper are self-contained modulo classical
published theorems.) On open boxes ΛL = {0, . . . , L}2 , multiscale dyadic renormalization-group
(RG) disintegration [6, Theorem 1.2] improved the single-scale upper bound exp(CG β 2 log(2 + |β|))
of [13, 5] to a linear-exponent upper bound CLS (µΛL ,G,β ) ≤ exp(CG (1 + |β|)) for all β ≥ 0 on every
compact connected matrix Lie group G ⊂ U(d), and for all β ∈ R whenever −I ∈ G, G = SU(N )
(N ≥ 2), or G = SO(3).
For odd orthogonal groups SO(2k + 1) (k ≥ 1) at antiferromagnetic couplings β = −b ≤ 0,
however, −I ∈
/ SO(2k + 1), and the minimum of Tr(U ) is attained on the positive-dimensional
conjugacy class
M− :=

2vv ⊤ − I2k+1 : v ∈ S2k


∼
= RP2k

Tr(U ) = 1 − 2k


rather than isolated central points. At k = 1 (SO(3)), classical Bessel index monotonicity
Ij (x) > Ij+1 (x) [14] gave |ŵ−b (j)| ≤ (2j + 1)−1 uniformly in b ≥ 0, forcing constant-scale
3 × 3 mixing and an explicit linear-exponent LSI [6, Theorem 1.5]. For k ≥ 2, the Peter–
Weyl character coefficients ŵ−b (λ) become k × k Hankel–Toeplitz Bessel determinants whose
non-symmetric representations could not be controlled by one-dimensional Bessel monotonicity;
resolving SO(2k + 1) (k ≥ 2) at β < 0 was therefore left as Open Problem 2 of [6]. Meanwhile,
2


on the periodic two-dimensional torus T2L = (Z/LZ)2 , the best previously available all-coupling
volume-uniform upper bounds for non-abelian Wilson lattice Yang–Mills were double-exponential
exp(exp(c|β|)) (via Doeblin minorization in [13]), reflecting the ferromagnetic topological-freezing
obstruction when π1 (G) ̸= 0 [7].
The present paper treats the entire infinite family SO(2k + 1) (k ≥ 1) at β ≤ 0 simultaneously
on both open boxes ΛL and periodic tori T2L . The key mechanism is an all-rank probabilistic proof
of uniform-in-b Peter–Weyl decay via the Karlin–McGregor non-colliding reflected random walk
and a uniformized rate-4k monotone coupling of its Vandermonde Doob h-transform.

1.1

Geometric Setup, Metric Normalization, and Single LSI Convention

Fix an integer k ≥ 1 and let G = SO(2k +1) ⊂ U(d) with matrix size d := 2k +1 and Lie dimension
D := dimR SO(2k + 1) = k(2k + 1). Equip g = so(2k + 1) with the bi-invariant Hilbert–Schmidt
Riemannian metric
gHS (X, Y ) := − Tr(XY )

(X, Y ∈ so(2k + 1)),

(1)

geodesic distance distG , and normalized Haar probability measure dU . For f ∈ C 2 (G), define the
C 1 (G) and C 2 (G) norms via left-invariant derivatives along gHS -unit tangent vectors:
∥f ∥C 1 (G) := ∥f ∥∞ +

sup

∥f ∥C 2 (G) := ∥f ∥C 1 (G) +

∥Xf ∥∞ ,

∥X∥gHS =1

sup

∥X∥gHS =∥Y ∥gHS =1

∥XY f ∥∞ . (2)

A smooth probability measure µ on a finite product (G|E| , e∈E gHS ) satisfies the logarithmic
Sobolev inequality LSI(C) (C > 0) if for every smooth f > 0,
L

Entµ (f ) :=

Z

f log f dµ −

Z


f dµ log

Z


f dµ

≤ 2 C Eµ ∥∇ f ∥2gHS ,


p


(3)

and we denote the optimal constant by CLS (µ) and the single-copy Haar constant by ρLSI (G) :=
CLS (G, dU )−1 . Throughout this paper we adopt one unified Holley–Stroock perturbation convention [8]: if dµ̃ = Z −1 e−V dµ with osc(V ) := sup V − inf V , then
CLS (µ̃) ≤ CLS (µ) eosc(V ) .

(4)

For β ∈ R, the normalized Wilson plaquette density on G = SO(2k + 1) is the smooth strictly
positive class function
eβ Tr(U )
wβ (U ) :=
,
Zk (β)

Z

Zk (β) :=

SO(2k+1)

eβ Tr(U ) dU,

(5)

which obeys inversion invariance wβ (U −1 ) = wβ (U ) and single-plaquette oscillation osc(log wβ ) =
|β| ((2k + 1) − (1 − 2k)) = 4k|β| (so_odd_geometry). Let ΩL ∈ {ΛL , T2L } denote either the open
box ΛL = {0, 1, . . . , L}2 or the periodic torus T2L = (Z/LZ)2 (L ≥ 1), with oriented edge set E(ΩL )
and unit plaquette set P (ΩL ) (|P (ΩL )| = L2 ). The 2D Wilson lattice Yang–Mills probability
measure on G|E(ΩL )| is
µΩL ,SO(2k+1),β (dU ) :=

1

Y

ZΩL ,k (β) q∈P (Ω )
L

wβ Wq (U )


Y

dUe ,

(6)

e∈E(ΩL )

where Wq (U ) ∈ G is the ordered boundary holonomy of plaquette q (with ZΛL ,k (β) = 1 on open
boxes by axial-gauge peeling, and ZT2 ,k (β) > 0 on periodic tori).
L

3


1.2

Statements of the Main Theorems

The irreducible representations of SO(2k + 1) are indexed by dominant integer weights λ =
P
(λ1 , . . . , λk ) ∈ Zk with λ1 ≥ λ2 ≥ · · · ≥ λk ≥ 0; write |λ| := ki=1 λi , ρ := (k − 12 , k − 32 , . . . , 12 ),
ℓ := λ + ρ in the discrete Weyl chamber
Wk :=

n

ℓ = (ℓ1 , . . . , ℓk ) ∈ Z≥0 + 12

k

o

: ℓ1 > ℓ2 > · · · > ℓk > 0 ,

equipped with the coordinatewise partial order ℓ ⪯ ℓ′ ⇐⇒ ℓi ≤ ℓ′iR(∀i ∈ {1, . . . , k}). For each λ,
let χλ be its character, dim Vλ = χλ (I), and ŵ−b (λ) := (dim Vλ )−1 SO(2k+1) χλ (U ) w−b (U ) dU be
its normalized Peter–Weyl Fourier coefficient.
Theorem 1.1 (Exact Andréief–Karlin–McGregor Identity and Sharp All-Rank Antiferromagnetic
Fourier Decay). Fix any integer k ≥ 1 and any b ≥ 0.
−2b (I
(i) (Exact Karlin–McGregor representation) Let pref
|a−c| (2b) + Ia+c (2b))
b (a, c) := e
1
(a, c ∈ Z≥0 + 2 ) be the transition kernel of the continuous-time simple symmetric random walk on Z≥0 + 12 with Neumann reflection between − 12 and + 12 , and set
′
Qb (ℓ, ℓ′ ) := det(pref
b (ℓi , ℓj ))1≤i,j≤k on Wk . For every dominant weight λ (ℓ = λ + ρ ∈ Wk ),
(−1)|λ| det I|ℓi −ρj | (2b) + Iℓi +ρj (2b) 1≤i,j≤k
(−1)|λ| Qb (ρ, ℓ)

=
ŵ−b (λ) =
.
dim Vλ Qb (ρ, ρ)
dim Vλ det I|i−j| (2b) + I2k+1−i−j (2b) 1≤i,j≤k


(7)

(ii) (Doob h-transform harmonicity and stochastic monotonicity) The Vandermonde polynomial
Q
h(ℓ) := 1≤i<j≤k (ℓ2i −ℓ2j ) > 0 satisfies Qb h = h identically on Wk for all b ≥ 0. The reversible
′

)
′
Doob h-transformed Markov semigroup Pb (ℓ, ℓ′ ) := h(ℓ
h(ℓ) Qb (ℓ, ℓ ) equals the uniformized chain

e−4kb

P∞

m=0

(4kb)m m
m! K4k and is stochastically monotone on (Wk , ⪯).

\
(iii) (Sharp uniform-in-b Fourier decay) Consequently, for every b ≥ 0 and every λ ∈ SO(2k
+ 1),
(−1)|λ| ŵ−b (λ)

the rescaled ratio Qk

2k−2i+1
i=1 2λi +2k−2i+1

(ℓ,ρ)
= PPbb(ρ,ρ)
is coordinatewise nonincreasing in λ, and

0 ≤ (−1)|λ| ŵ−b (λ) ≤

k
Y

2k − 2i + 1
,
2λi + 2k − 2i + 1
i=1

(8)
|λ|

with equality in the antiferromagnetic limit b → ∞ (where (−1)|λ| ŵ−b (λ) → (−1)dimχVλλ(U0 ) =
Qk
2k−2i+1
i=1 2λi +2k−2i+1 for any U0 ∈ M− ).
Theorem 1.2 (All-Rank Constant-Scale C 2 Mixing Independent of β ≤ 0). Fix any integer
k ≥ 1. Under gHS , (SO(2k + 1), gHS ) has exact Ricci curvature Ric = 2k−1
4 gHS and hence
2k−1
ρLSI (SO(2k + 1), gHS ) ≥ 4 . Define the explicit rational constants
K0 (k) :=

(2k − 2i + 1)2
,
2 − (2k − 2j + 1)2
(2k
−
2i
+
1)
1≤i<j≤k

(9)

Y

Cmix (k) := K0 (k)

2

k(2k − 1)2
1+
8

!

k
2k − 1 Y
2k − 2i + 1
1+
.
2 i=2
8i − 2


Then for every integer n ≥ 4k + 2 and every antiferromagnetic coupling β = −b ≤ 0,
∗n
w−b
− 1 C 2 (SO(2k+1))

3
≤ Cmix (k)
2


2k − 1
2k + 1

n−(4k+2)

.

(10)

In particular, the closed-form block side length msuff (k) := ⌈2k 3/2 ⌉ + 4 (and hence the minimal
1
admissible threshold m∗ (k) ≤ msuff (k) satisfying ε0 (k, m2 ) < 10
and η ≤ 18 , independent of
4


β ≤ 0 and L) ensures that on any {m∗ (k), . . . , 2m∗ (k) − 1}2 partition of ΛL (L ≥ m∗ (k)) or T2L
(L ≥ 2m∗ (k)) (where every block has area nB ≥ m∗ (k)2 ), the coarse block measure satisfies the
random-scan Glauber Dobrushin–LSI criterion with η ≤ 18 and volume- and coupling-uniform

11 2 4
8.2
16
coarse LSI constant Ccoarse ≤ 64
47 9
2k−1 < 2k−1 < 2k−1 for all β ≤ 0.
Theorem 1.3 (All-Rank Linear-Exponent LSI on Open Boxes and Periodic Tori). For every
integer k ≥ 1, there exist explicit k-dependent constants C0 (k), C1 (k) > 0 (depending only on
k, independent of L and β) such that for every lattice size L ≥ 1 and every antiferromagnetic
coupling β ≤ 0,
CLS µΩL ,SO(2k+1),β


≤ C1 (k) (1 + |β|)2 exp C0 (k) |β|


ΩL ∈ {ΛL , T2L } .


(11)

Moreover, on the periodic torus T2L , the coarse-scale measure at scale m∗ (k) ≤ ⌈2k 3/2 ⌉ + 4 exhibits
16
zero topological freezing uniformly in L ≥ 2m∗ (k) and β ≤ 0 (Ccoarse (T2L ) ≤ 2k−1
), qualitatively
improving previous double-exponential torus bounds to a single-exponential bound in |β| (with
explicit closed-form C0 (k) = 16k m∗ (k)2 ≤ 16k(⌈2k 3/2 ⌉ + 4)2 ).
Theorem 1.4 (Fully Explicit Non-Asymptotic Bounds for SO(5) and SO(7)). Combining Theorem 1.1 with two-scale Frobenius disintegration and 50-digit outward-rounded interval enclosures
(C03–C04 in verify_zero_float.py) yields fully explicit non-asymptotic bounds with zero hidden
constants for all β ≤ 0:
(i) (SO(5), k = 2, ρLSI ≥ 43 ) Uniformly for all β ≤ 0, ∥wβ∗9 − 1∥∞ ≤ 0.4773 < 12 (so
osc(log wβ∗n ) ≤ log 3 for all n ≥ 9), and at n = 25 the per-block cross-Hessian obeys
7
κop ≤ 3.580 × 10−5 , giving random-scan Glauber margin > 0.7447 > 10
(Ccoarse ≤ 32 ) on
every {5, 6, 7, 8, 9}2 block grid. Consequently,
CLS µΛL ,SO(5),β


≤ 6.3 · 107 (1 + |β|)4 exp(200|β|)

(∀L ≥ 1, ∀β ≤ 0),
(12)

6.3 · 107 (1 + |β|)4 e200|β|
4 392|β|
3e

(

CLS µT2 ,SO(5),β


L

≤

(L ≥ 8, β ≤ 0),
(1 ≤ L ≤ 7, β ≤ 0).

(13)

(ii) (SO(7), k = 3, ρLSI ≥ 54 ) Uniformly for all β ≤ 0, ∥wβ∗16 − 1∥∞ ≤ 0.3204 < 13 (so
osc(log wβ∗n ) ≤ log 2 for all n ≥ 16), and at n = 36 the per-block cross-Hessian obeys
κop ≤ 1.355 × 10−4 , giving random-scan Glauber margin > 1.2252 > 1 (Ccoarse ≤ 1) on every
{6, 7, 8, 9, 10, 11}2 block grid. Consequently,
CLS µΛL ,SO(7),β


≤ 1.1 · 107 (1 + |β|)4 exp(588|β|)

(∀L ≥ 1, ∀β ≤ 0),
(14)

(

CLS µT2 ,SO(7),β
L


≤

1.1 · 107 (1 + |β|)4 e588|β|
4 1452|β|
5e

(L ≥ 12, β ≤ 0),
(1 ≤ L ≤ 11, β ≤ 0).

(15)

Remark 1.5. The k = 1 case (SO(3)) falls under Theorem 1.3 and recovers the 3 × 3 open-box
bound 3 · 107 (1 + |β|)4 e36|β| of [6, Theorem 1.5]; applying Lemma 4.1(ii) to the n = 9 certificate
of [6] (not re-certified in the present repository) extends that bound directly to T2L for L ≥ 6.

2

Proof of Theorem 1.1: Andréief–Karlin–McGregor and Doob
h-Transform Monotonicity

2.1

Exact Andréief–Karlin–McGregor Identity

Proof of Theorem 1.1(i). Every conjugacy class of SO(2k +1) is represented by a block-diagonal
θ − sin θ and eigenangles θ = (θ , . . . , θ ) ∈
rotation diag(R(θ1 ), . . . , R(θk ), 1) with R(θ) = cos
1
k
sin θ cos θ
5


[0, π]k , for which Tr(U ) = 1 + 2 kj=1 cos θj . By the classical Weyl character and integration
formulas for type Bk [15, 3], writing ρi = k − i + 12 and ℓi = λi + ρi ,
P

det sin(ℓi θj ) 1≤i,j≤k


χλ (θ) =
Z
SO(2k+1)

det sin(ρi θj ) 1≤i,j≤k


f (U ) dU = ck

Z

,


[0,π]k

f (θ) det sin(ρi θj ) 1≤i,j≤k


2

dθ1 · · · dθk ,

for an explicit normalization constant ck > 0 depending only on k that cancels in ratios. Therefore,
for β = −b ≤ 0,
Z

ŵ−b (λ) =

1
dim Vλ

k
 Y
det sin(ℓi θj ) det sin(ρi θj )
e−2b cos θj dθj
k


[0,π]

j=1

Z


[0,π]k

det sin(ρi θj )

k
 2 Y

.

e−2b cos θj dθj

j=1

Applying the Andréief identity
1
k!

Z
[0,π]k

det ϕi (θj ) det ψi (θj )


k
Y

Z π

dµ(θj ) = det

j=1

0


ϕi (θ)ψj (θ) dµ(θ)

to both numerator and denominator gives
det Aij (ℓ, ρ; b) 1≤i,j≤k
1

ŵ−b (λ) =
,
dim Vλ det Aij (ρ, ρ; b) 1≤i,j≤k


Aij (ℓ, ρ; b) :=

1
π

Z π
0

sin(ℓi θ) sin(ρj θ) e−2b cos θ dθ.

Since ℓi , ρj ∈ Z≥0 + 12 , both ℓi − ρj and ℓi + ρRj are integers. Using sin(ℓi θ) sin(ρj θ) = 12 [cos((ℓi −
ρj )θ) − cos((ℓi + ρj )θ)], the Bessel integral π1 0π cos(mθ)e−2b cos θ dθ = I|m| (−2b) = (−1)m I|m| (2b),
and the parity identity
2ρj = 2(k − j) + 1 is odd =⇒ (−1)ℓi +ρj = (−1)ℓi −ρj +2ρj = −(−1)ℓi −ρj ,
the minus sign flips to a plus sign for every entry (i, j):
Aij (ℓ, ρ; b) =


1
e2b
(−1)ℓi −ρj I|ℓi −ρj | (2b) + Iℓi +ρj (2b) =
(−1)λi −i (−1)j pref
b (ℓi , ρj ),
2
2
2b

where we used ℓi − ρj = λi + (k − i + 12 ) − (k − j + 12 ) = λi + j − i. Factoring e2 (−1)λi −i out of row
2b

k Q

2b

k

2b

k

k
λi −i k (−1)j = e
i and (−1)j out of column j produces e2
(−1)|λ| (and e2
j=1
i=1 (−1)
2
ref
ref
in the denominator where λ = 0). Since pb (a, c) = pb (c, a) is symmetric, det(pref
b (ℓi , ρj )) =
ref
det(pb (ρi , ℓj )) = Qb (ρ, ℓ), proving (7).
−2b (I
Finally, verify that pref
|a−c| (2b) + Ia+c (2b)) is indeed the exact transition kernel
b (a, c) = e
of the continuous-time simple symmetric random walk on Z≥0 + 12 with jump rate 1 in each
direction and Neumann reflection at 0 (generator (L1 f )(x) = f (x + 1) + f (x − 1) − 2f (x) for x ≥ 23 ,
and (L1 f )( 12 ) = f ( 32 ) − f ( 12 )): let X(b) = a + N1 (b) − N2 (b) where N1 (b), N2 (b) ∼ Poisson(b)
are independent; then P(X(b) = c) = e−2b I|a−c| (2b) on Z + 12 , and folding x 7→ |x| maps
−c to +c (with − 21 7→ + 12 ), giving P(|X(b)| = c) = e−2b (I|a−c| (2b) + Ia+c (2b)) = pref
b (a, c).
′ (2b) = 1 (I
ref (·, c) = L pref (·, c)
Differentiating Im
(2b)
+
I
(2b))
(I
=
I
)
confirms
∂
p
m+1
−1
1
1 b
b b
2 m−1
everywhere including at a = 12 . Because trajectories of continuous-time birth–death chains
jump only by ±1 and cannot cross without colliding, the Karlin–McGregor theorem [9] identifies
Qb (ℓ, ℓ′ ) = Pℓ (X(b) = ℓ′ , X1 (s) > · · · > Xk (s) > 0 ∀s ∈ [0, b]) ≥ 0 (strictly positive for b > 0, and
Q0 (ℓ, ℓ′ ) = δℓ,ℓ′ at b = 0) for all ℓ, ℓ′ ∈ Wk .

Q

6


2.2

Exact Harmonicity Qb h = h, Uniformization, and Rate-4k Monotone Coupling

Lemma 2.1 (Exact Vandermonde Harmonicity and Uniformized Semigroup Identity). Let h(ℓ) :=
Q
2(k−r)
2
2
)1≤i,r≤k > 0 on Wk .
1≤i<j≤k (ℓi − ℓj ) = det(ℓi
P
(i) (Exact Qb -harmonicity) For every b ≥ 0 and every ℓ ∈ Wk , ℓ′ ∈Wk Qb (ℓ, ℓ′ ) h(ℓ′ ) = h(ℓ).
(ii) (Uniformly bounded jump rates) For every ℓ ∈ Wk , define the neighbor jump rates ri± (ℓ) :=
h(ℓ ± ei )/h(ℓ) when ℓ ± ei ∈ Wk and ri± (ℓ) := 0 otherwise (for i ∈ {1, . . . , k}). Then the
total exit rate satisfies
S(ℓ) :=

k
X

ri+ (ℓ) + ri− (ℓ) = 2k − 1{ℓk =1/2} ≤ 2k.

(16)


i=1

(iii) (Exact rate-4k uniformization) Define the Markov transition matrix K4k on Wk by K4k (ℓ, ℓ ±
1 ±
1
′
ei ) := 4k
ri (ℓ) (when ℓ ± ei ∈ Wk ), K4k (ℓ, ℓ) := 1 − S(ℓ)
4k ≥ 2 , and K4k (ℓ, ℓ ) := 0 otherwise.
′
)
′
Then the Doob h-transformed kernel Pb (ℓ, ℓ′ ) := h(ℓ
h(ℓ) Qb (ℓ, ℓ ) satisfies the exact operatornorm-convergent identity on ℓ∞ (Wk ):
∞
X
(4kb)m

Pb (ℓ, ℓ′ ) = e−4kb

m!

m=0

m
K4k
(ℓ, ℓ′ )

(∀b ≥ 0, ∀ℓ, ℓ′ ∈ Wk ).

(17)

Proof. (i) For any a ∈ Z≥0 + 12 and integer s ≥ 0, let Z(b) := N1 (b) − N2 (b) (N1 (b), N2 (b) ∼
Poisson(b) independent, so Z(b) is symmetric with finite moments of all orders and odd moments
zero). Since |a + Z(b)|2s = (a + Z(b))2s ,
2s
pref
b (a, c) c

X

= E (a + Z(b))

2s 


= a

2s

+

s−1
X
u=0

c∈Z≥0 + 12


2s 
E Z(b)2(s−u) a2u .
2u
!

(18)

′
′
′ 2(k−r) ) are both antisymmetric in
Because Qb (ℓ, ℓ′ ) = det(pref
b (ℓi , ℓj )) and h(ℓ ) = det((ℓj )
(ℓ′1 , . . . , ℓ′k ) (hence vanish whenever two coordinates coincide), summing over the ordered chamber
1
Wk equals k!
times the sum over all (Z≥0 + 12 )k . For every integer ν ≥ 0 and b ≥ 0, the power series
R
P
ν
bν+2r
bν −2b
e−2b Iν (2b) = e−2b ∞
I0 (2b) ≤ bν! (using e−2b I0 (2b) = π1 0π e−2b(1−cos θ) dθ ≤ 1)
r=0 r!(ν+r)! ≤ ν! e
yields

b|a−c|
ba+c
−2b
pref
I|a−c| (2b) + Ia+c (2b) ≤
+
,
b (a, c) = e
|a − c|! (a + c)!

which decays super-exponentially in c uniformly for b ∈ [0, B]. Hence the series is absolutely
convergent, and the discrete Andréief / Cauchy–Binet identity yields



X
ℓ′ ∈Wk

Qb (ℓ, ℓ′ ) h(ℓ′ ) = det


= det

X
c∈Z≥0 + 12

2(k−r)
pref

b (ℓi , c) c

2(k−r)
ℓi
+


1≤i,r≤k

k−r−1
X
u=0

!

ck−r,u (b) ℓ2u
i

.
1≤i,r≤k

′
Each lower-order term ℓ2u
i (u < k − r) is a multiple of a column to the right (r = k − u > r), so
2(k−r)
elementary column operations cancel every lower-order term identically, leaving det(ℓi
) = h(ℓ).
2(k−r)
1 k
(ii) Extend h to all of (Z + 2 ) by h(ℓ) = det M (ℓ) where M (ℓ)i,r := ℓi
(1 ≤ i, r ≤ k).
Ps−1 2s  2u
1
2s
2s
2s
For every x ∈ Z≥0 + 2 and s ≥ 0, expanding (x + 1) + (x − 1) − 2x = u=0 2 2u x (which
holds equally at x = 12 since (− 21 )2s = (+ 12 )2s ; Lean lap1_sq_interior, lap1_sq_boundary,
lap1_pow4_interior, lap1_pow4_boundary) shows that applying L1 to the r-th column of M (ℓ)

7


produces a linear combination of strictly rightward columns (r′ > r), i.e., (L1 M )(ℓ) = M (ℓ)N for
a constant strictly lower-triangular k × k matrix N (Nr′ ,r =
̸ 0 only for r′ > r, hence Tr N = 0).
By the Leibniz rule for the determinant across rows and Jacobi’s identity,
(Lh)(ℓ) =

k
X

det M (ℓ) with row i replaced by L1 (row i)


i=1

=


d
det M (ℓ)(I + tN ) = h(ℓ) Tr(N ) = 0
dt t=0

identically (with Lean formalizing the general k = 2 case in harmonic_k2_interior, harmonic_
k2_boundary and three k = 3 witnesses in harmonic_k3_witnesses). Since h(ℓ±ei ) = 0 whenever
ℓ ± ei has two equal coordinates (collision boundary) and h(ℓ − ek ) = h(ℓ) when ℓk = 12 (by
P
evenness), ki=1 (h(ℓ + ei ) + h(ℓ − ei )) = 2k h(ℓ) rearranges directly to (16).
(iii) Let LP := 4k(K4k − I), a bounded linear operator on ℓ∞ (Wk ) with ∥LP ∥ℓ∞ →ℓ∞ ≤ 8k,
P
(4kb)m m
so ebLP = e−4kb ∞
operator norm on ℓ∞ (Wk ). By (i) and Karlin–
m=0 m! K4k converges in
P
P
′
McGregor positivity Qb ≥ 0, Pb (ℓ, ℓ ) ≥ 0 and ℓ′ ∈Wk Pb (ℓ, ℓ′ ) = 1, so (Tb f )(ℓ) := ℓ′ Pb (ℓ, ℓ′ )f (ℓ′ )
′
defines a contraction on ℓ∞ (Wk ) with T0 = I. Differentiating Qb (ℓ, ℓ′ ) = det(pref
b (ℓi , ℓj )) row-byref
row using ∂b pref
b = L1 pb (dropping zero collision terms by antisymmetry of the determinant)
′
gives ∂b Pb (ℓ, ℓ ) = (LP Pb (·, ℓ′ ))(ℓ). For fixed ℓ ∈ Wk and b ∈ [0, B], super-exponential decay of
d
pref
b (a, c) uniformly on [0, B] justifies differentiating under the sum: db (Tb f )(ℓ) = (LP Tb f )(ℓ) for
every f ∈ ℓ∞ (Wk ). RSetting E(b) := Tb f − ebLRP f ∈ ℓ∞ (Wk ), we have E(0) = 0, ∥E(s)∥∞ ≤ 2∥f ∥∞ ,
and |E(b)(ℓ)| = | 0b (LP E(s))(ℓ) ds| ≤ 8k 0b ∥E(s)∥∞ ds for every ℓ ∈ Wk . Taking supℓ∈Wk
and applying Grönwall’s inequality gives ∥E(b)∥∞ = 0 for all b ≥ 0. Testing on f = 1{ℓ′ }
proves (17).
Proof of Theorem 1.1(ii)–(iii). By (17), to prove that Pb preserves the cone of bounded coordinatewise nonincreasing functions on (Wk , ⪯) for all b ≥ 0, it suffices to prove that a single step
K4k preserves this cone: for every ℓ ⪯ ℓ′ in Wk and every bounded nonincreasing f : Wk → R,
(K4k f )(ℓ) ≥ (K4k f )(ℓ′ ).
First observe that any pair ℓ ⪯ ℓ′ in Wk is connected by a finite covering chain ℓ = ℓ(0) ⪯
(1)
ℓ
⪯ · · · ⪯ ℓ(N ) = ℓ′ inside Wk in which each step increments a single coordinate by +1:
indeed, incrementing coordinate 1 from ℓ1 to ℓ′1 one unit at a time strictly increases the gap
ℓ1 − ℓ2 > 0, and inductively incrementing coordinate j from ℓj to ℓ′j one unit at a time satisfies
ℓ′j−1 > ℓ′j ≥ ℓj + s > ℓj+1 at every intermediate step (Lean weyl_chamber_cover_step). By
transitivity, it suffices to consider a single covering pair ℓ′ = ℓ + em ∈ Wk (m ∈ {1, . . . , k}).
We verify that for every coordinate i =
̸ m (where x := ℓi = ℓ′i and y := ℓj ≤ y ′ := ℓ′j for all
j ̸= i),
ri+ (ℓ) ≤ ri+ (ℓ′ )
and
ri− (ℓ) ≥ ri− (ℓ′ ).
(19)
If ℓ + ei ∈
/ Wk , then ri+ (ℓ) = 0 ≤ ri+ (ℓ′ ) trivially; otherwise ℓ + ei ∈ Wk implies ℓ′ + ei ∈ Wk (since
′
ℓi−1 ≥ ℓi−1 > ℓi + 1 = ℓ′i + 1). Similarly, if ℓ′ − ei ∈
/ Wk , then ri− (ℓ′ ) = 0 ≤ ri− (ℓ) trivially; otherwise
ℓ′ − ei ∈ Wk implies ℓ − ei ∈ Wk (since ℓi+1 ≤ ℓ′i+1 < ℓ′i − 1 = ℓi − 1, and ℓk = ℓ′k ≥ 32 when i = k).
|(ℓi ±1)2 −ℓ2j |
compares factor-by-factor (Lean frac_mul_le):
|ℓ2i −ℓ2j |
• Case 1 (j < i, so x < y ≤ y ′ ): y 7→ 1 − y2x+1
2 −x2 is nondecreasing (giving the upward factor
inequality; Lean coupling_up_case1_cleared) and y 7→ 1 + y2x−1
2 −x2 is nonincreasing (giving

When nonzero, ri± (ℓ) =

Q

j̸=i

the downward factor inequality; Lean coupling_down_case1_cleared).
• Case 2 (j > i, so 0 < y ≤ y ′ < x): y 7→ 1 + x2x+1
2 −y 2 is nondecreasing (upward factor; Lean
2x−1
coupling_up_case2_cleared) and y 7→ 1 − x2 −y2 is nonincreasing (downward factor; Lean
coupling_down_case2_cleared).
Multiplying the positive factors proves (19).
Now construct an explicit monotone coupling Π of K4k (ℓ, ·) and K4k (ℓ′ , ·) on Wk × Wk (writing
weights scaled by 4k, so total weight is 4k):
8


(1) For each i ̸= m, assign weight ri+ (ℓ) to (ℓ + ei , ℓ′ + ei ) (valid by ri+ (ℓ) ≤ ri+ (ℓ′ )).
(2) For each i ̸= m, assign weight ri− (ℓ′ ) to (ℓ − ei , ℓ′ − ei ) (valid by ri− (ℓ′ ) ≤ ri− (ℓ)).
+ (ℓ) to (ℓ′ , ℓ′ ) (valid since ℓ′ ’s stay-put weight is 4k − S(ℓ′ ) ≥ 2k ≥ S(ℓ) ≥
(3) Assign weight rm
+
rm (ℓ) by (16)).
− (ℓ′ ) to (ℓ, ℓ) (valid since ℓ’s stay-put weight is 4k−S(ℓ) ≥ 2k ≥ S(ℓ′ ) ≥ r − (ℓ′ )
(4) Assign weight rm
m
by (16)).
(5) The remaining unallocated marginal measure µrem of ℓ (weights ri− (ℓ) − ri− (ℓ′ ) ≥ 0 on
− (ℓ) on ℓ − e , and 4k − S(ℓ) − r − (ℓ′ ) ≥ 0 on ℓ) is supported entirely
ℓ − ei for i ̸= m, rm
m
m
on {y ∈ Wk : y ⪯ ℓ}; the remaining unallocated marginal measure νrem of ℓ′ (weights
+ (ℓ′ ) on ℓ′ + e , and 4k − S(ℓ′ ) − r + (ℓ) ≥ 0 on ℓ′ )
ri+ (ℓ′ ) − ri+ (ℓ) ≥ 0 on ℓ′ + ei for i ̸= m, rm
m
m
′
′
is supported entirely on {y ∈ Wk : ℓ ⪯ y ′ }. Both have the exact same total weight
Wrem := 4k −

k
X

ri+ (ℓ) −

i=1

k
X

ri− (ℓ′ ) ≥ 4k − S(ℓ) − S(ℓ′ ) ≥ 0

i=1

1
(Lean rate_4k_coupling_balance). Putting the product measure Wrem
(µrem ⊗ νrem ) on
the remaining mass (when Wrem > 0) completes a coupling Π with exact marginals K4k (ℓ, ·)
and K4k (ℓ′ , ·) supported entirely on {(y, y ′ ) ∈ Wk2 : y ⪯ y ′ }.
P
Hence (K4k f )(ℓ) − (K4k f )(ℓ′ ) = y⪯y′ (f (y) − f (y ′ )) Π(y, y ′ ) ≥ 0 for every bounded nonincreasing
f , and by (17), (Pb f )(ℓ) ≥ (Pb f )(ℓ′ ) for all b ≥ 0. This proves (ii).
For (iii), note that at b = 0 we have P0 (ℓ, ρ) = δℓ,ρ and ŵ0 (λ) = δλ,0 , for which (8) holds
trivially. For any b ≥ 0, ρ = (k − 12 , . . . , 21 ) is the unique minimum element of (Wk , ⪯) (ρ ⪯ ℓ
for all ℓ ∈ Wk ), so f0 (ℓ′ ) := 1{ρ} (ℓ′ ) is bounded and coordinatewise nonincreasing on Wk .
Therefore ℓ 7→ (Pb f0 )(ℓ) = Pb (ℓ, ρ) is coordinatewise nonincreasing on Wk , and in particular
0 ≤ Pb (ℓ, ρ) ≤ Pb (ρ, ρ) for every ℓ ∈ Wk (with Pb (ρ, ρ) = Qb (ρ, ρ) > 0 for all b ≥ 0). By symmetry
Qb (ρ, ℓ) = Qb (ℓ, ρ), we have

Pb (ℓ, ρ)
=
Pb (ρ, ρ)

h(ρ)
h(ℓ) Qb (ℓ, ρ)

=

Qb (ρ, ρ)

h(ρ) Qb (ρ, ℓ)
.
h(ℓ) Qb (ρ, ρ)

Combining this with (7) and the Weyl dimension formula for SO(2k + 1),
dim Vλ =

k
Y
ℓi
i=1

!

ρi

h(ℓ)
,
h(ρ)

(20)

yields
Qb (ρ, ℓ)
1
=
(−1)|λ| ŵ−b (λ) =
dim Vλ Qb (ρ, ρ)

k
Y
ρi
i=1

ℓi

!

Pb (ℓ, ρ)
∈
Pb (ρ, ρ)

"

k
Y

2k − 2i + 1
0,
.
2λi + 2k − 2i + 1
i=1
#

Finally, since Tr(U ) = 1 + 2 kj=1 cos θj attains its unique global minimum 1 − 2k on [0, π]k at
θ = (π, . . . , π) (the single conjugacy class M− = [U0 ] with U0 = diag(1, −1, . . . , −1)), Laplace’s
principle implies that the normalized probability measures w−b dU converge weakly as b → ∞
to the unique SO(2k + 1)-invariant probability measure on M− . Setting θj = π − εj (εj → 0)
in sin(ℓi (π − εj )) = (−1)λi +k−i cos(ℓi εj ) and taking the leading Vandermonde Taylor term of
P

|λ|

h(ℓ)
det(cos(ℓi εj )) yields χλ (U0 ) = (−1)|λ| h(ρ)
, so limb→∞ (−1)|λ| ŵ−b (λ) = (−1)dimχVλλ(U0 ) =

3

ρi
i=1 ℓi .

Qk

Proof of Theorem 1.2: All-Rank Constant-Scale C 2 Mixing

Lemma 3.1 (Exact Ricci Curvature and Representation Derivative Bounds on SO(2k + 1)). Equip
G = SO(2k + 1) (k ≥ 1) with gHS (X, Y ) = − Tr(XY ).
9


(i) The Ricci tensor of (G, gHS ) is Ric = 2k−1
4 gHS , and by Bakry–Émery [1], ρLSI (SO(2k +
2k−1
1), gHS ) ≥ 4 .
(ii) For every dominant weight λ = (λ1 , . . . , λk ), every U ∈ G, and all gHS -unit X, Y ∈ so(2k+1),
∥λ∥22
dim Vλ .
2
(21)
Q
(iii) With K0 (k) as in (9), every dominant weight λ obeys dim Vλ ≤ K0 (k) ki=1 (ℓi /ρi )2k−2i+1 .
∥dπλ (X)∥op ≤

∥λ∥2
√ ,
2

∥λ∥2
√ dim Vλ ,
2

|Xχλ (U )| ≤

|XY χλ (U )| ≤

Proof. (i) An orthonormal basis of (so(N ), gHS ) (N = 2k + 1) is {Eab := √12 (eab − eba ) : 1 ≤ a <
b ≤ N }. Because gHS is bi-invariant, the sectional curvature on any orthonormal pair (X, Y )
P
is K(X, Y ) = 14 ∥[X, Y ]∥2HS , so Ric(E12 , E12 ) = 14 a<b ∥[E12 , Eab ]∥2HS . The bracket [E12 , Eab ] is
nonzero if and only if {a, b} shares exactly one index with {1, 2}, giving 2(N − 2) pairs {1, c} and
{2, c} (c ∈ {3, . . . , N }), each with ∥[E12 , E1c ]∥2HS = ∥ − √12 E2c ∥2HS = 12 . Hence Ric(E12 , E12 ) =

1
1
N −2
2k−1
4 · 2(N − 2) · 2 = 4 = 4 . By Ad-invariance of Ric and gHS (and irreducibility of so(2k + 1)
for k ≥ 1), Ric = 2k−1
4 gHS .
(ii) √Every gHS -unit X ∈ so(2k + 1) is Ad(G)-conjugate to √a Cartan element H =
Pk
Pk
2
2
j=1 cj 2 E2j−1,2j with 1 = ∥H∥HS = 2
j=1 cj , so ∥c∥2 = 1/ 2. On the unitary repP
resentation Vλ , the eigenvalues of the skew-Hermitian operator dπλ (H) are i kj=1 wj cj as

w ranges over the weights of Vλ . Every weight w lies in the convex hull of the Weyl
orbit WBk · λ (signed permutations of λ, which
∥λ∥2 . By
√ preserve ∥ · ∥2 ), so ∥w∥2 ≤ √
Cauchy–Schwarz, |w · c| ≤ ∥w∥2 ∥c∥2 ≤ ∥λ∥2 / 2, giving ∥dπλ (X)∥op ≤ ∥λ∥2 / 2. Since
Xχλ (U ) = Tr(πλ (U ) dπλ (X)) and XY χλ (U ) = Tr(πλ (U ) dπλ (X) dπλ (Y )) with πλ (U ) unitary,
the elementary bound | Tr(A)| ≤ (dim Vλ )∥A∥op proves (21).
ℓ2 −ℓ2

ℓ2

ρ2

ℓi 2
i
i
(iii) In (20), each factor for 1 ≤ i < j ≤ k satisfies ρi2 −ρj2 ≤ ρ2 −ρ
2 = ρ2 −ρ2 ( ρ ) . Multiplying
i
j

i

j

i

i

j

over all 1 ≤ i < j ≤ k collects 2(k − i) powers of ℓi /ρi alongside the factor ℓi /ρi , yielding
Q
dim Vλ ≤ K0 (k) ki=1 (ℓi /ρi )2k−2i+1 .
∗n (U ) − 1 =
n
Proof of Theorem 1.2. By Peter–Weyl expansion, w−b
λ̸=0 (dim Vλ ) ŵ−b (λ) χλ (U ).
Using (8) and (21), define for r ∈ {0, 1, 2} the b-independent majorants

P

εr (k, n) :=

X

(dim Vλ )

2


λ̸=0

∥λ∥2
√
2

r Y
k 
i=1

ρi
ℓi

n

(22)

,

∗n − 1∥
∗n
∗n
so that ∥w−b
∞ ≤ ε0 (k, n), sup∥X∥=1 ∥Xw−b ∥∞ ≤ ε1 (k, n), and sup∥X∥=∥Y ∥=1 ∥XY w−b ∥∞ ≤
ε2 (k, n) uniformly for all b ≥ 0. For any n ≥ 4k + 2 (all_rank_c2_exponent) and any λ ̸= 0, we
have λ1 ≥ 1, so ρℓ11 ≤ 2k−1
2k+1 , and by Lemma 3.1(iii),

(dim Vλ )

2

∥λ∥22
1+
2

! k  
Y ρi n
i=1

ℓi

k(2k − 1)2
1+
8

≤ K0 (k)

2


×

ρ1
ℓ1

2 Y
k 
i=2

ρi
ℓi

!

2k − 1
2k + 1

n−(4k+2)

4i

,

where we used n − 2(2k − 2i + 1) ≥ (4k + 2) − (4k − 4i + 2) = 4i for i ≥ 2, and for i = 1 we
2
used 1 ≤ (ℓ1 /ρ1 )2 together with 12 ∥λ∥22 ≤ k2 λ21 < k2 ρ21 (ℓ1 /ρ1 )2 = k(2k−1)
(ℓ1 /ρ1 )2 (absorbing two
8
powers of ℓ1 /ρ1 into n − 2(2k − 1) − 2 = n − 4k = 2 + (n − (4k + 2))). Summing over λ1 ≥ 1 and
λ2 , . . . , λk ≥ 0 (dropping λ1 ≥ · · · ≥ λk only increases the positive sum) and bounding each 1D
sum by its integral:
∞ 
X
λ1 =1

ρ1
λ1 + ρ 1

2

≤

Z ∞
0

ρ1
x + ρ1
10

2

dx = ρ1 =

2k − 1
,
2


and for i ≥ 2,

R ∞ ρi 4i
ρi
ρi
2k−2i+1
4i
λi =0 ( λi +ρi ) ≤ 1 + 0 ( x+ρi ) dx = 1 + 4i−1 = 1 + 8i−2 . Hence

P∞

ε0 (k, n) + ε2 (k, n) ≤ Cmix (k)


2k − 1
2k + 1

Moreover, by Cauchy–Schwarz in (22), ε1 (k, n) ≤
therefore
∗n
w−b
− 1 C 2 (SO(2k+1))

p

n−(4k+2)

(∀n ≥ 4k + 2).

(23)

ε0 (k, n) ε2 (k, n) ≤ 12 (ε0 (k, n) + ε2 (k, n)), and

3
≤ ε0 (k, n) + ε1 (k, n) + ε2 (k, n) ≤ Cmix (k)
2


2k − 1
2k + 1

n−(4k+2)

,

n−(4k+2) .)
proving (10). (Note also that max(ε0 , ε1 , ε2 ) ≤ ε0 + ε2 ≤ Cmix (k)( 2k−1
2k+1 )
For the explicit closed-form sufficient block side length msuff (k) := ⌈2k 3/2 ⌉ + 4: from
rho_sq_diff_factor, 4(ρ2i − ρ2j ) = 4(j − i)(2k − i − j + 1) > 2(j − i)(2k − 2i + 1), so
ρ2i
ρ2i −ρ2j

<

2k−2i+1
2(j−i)

<

k
j−i .

r

Multiplying over j = i + 1, . . . , k and using kr! < ek for each

r = k − i ∈ {1, . . . , k − 1} gives
k−1
Y

k−1
Y
kr
2
K0 (k) ≤
≤
ek = ek(k−1) < ek
r!
r=1
r=1
2

(verified in C05 for k = 1, . . . , 10; empty products equal 1 at k = 1). Moreover, (1+ k(2k−1)
) 2k−1
8
2 ≤
9
k 4 for all k ≥ 1 (checking k = 1: 16
< 1, and k ≥ 2: (1 + 12 k 3 )k < k 4 ), and using 1 + x ≤ ex with
8i − 2 ≥ 14 (i ≥ 2) gives
k 
Y

2k − 2i + 1
1+
8i − 2
i=2


k
1 X
(2k − 2i + 1)
≤ exp
14 i=2

!

(k − 1)2
= exp
14

!

.

2

< 3k 2 for every
Using 4 log k ≤ 4(k − 1) yields log Cmix (k) < 2k(k − 1) + 4(k − 1) + (k−1)
14
14 2
k2
13
38
2
2
k ≥ 1 (since 3k − (2k + 2k − 4 + 14 ) = 14 (k − 13 ) + 13 > 0). By convexity of t 7→ t−1 ,
R 2k+1 dt
2k+1
2
1
3/2 ⌉ + 4 and n := m2 , we have n ≥
log 2k−1
= 2k−1
t > 2k = k . Setting m := msuff (k) = ⌈2k
4k 3 + 16k 3/2 + 16 > 4k + 2 and m ≤ 2k 3/2 + 5 ≤ 7k 3/2 , so log(960m) ≤ log(6720) + 32 log k < 9 + 32 k
and hence
√
2 (k − 3 ) + k(16 k − 13) + 14
k
n − (4k + 2)
2
− 3k 2 − log(960m) >
> 0
(∀k ≥ 1).
k
k
1
ε
ε 2
1
100
n−(4k+2) <
Thus ε := Cmix (k)( 2k−1
2k+1 )
960m < 10 . Consequently, κop ≤ 1−ε + ( 1−ε ) ≤ 81 ε,
2(8m−5)κop
< 16m·(100/81)ε
< 120mε < 18 uniformly for all
ρmin
(81/484)
β ≤ 0. Hence the minimal admissible threshold obeys m∗ (k) ≤ msuff (k) = ⌈2k 3/2 ⌉ + 4 for every
1−ε 2
81
1
ρmin ≥ 2k−1
4 ( 1+ε ) ≥ 4 · 121 , and η =

k ≥ 1 (verified in C05 for k = 1, . . . , 10). Applying the random-scan Glauber Dobrushin–LSI
−1
1 −1
theorem (Proposition 4.3) on the coarse grid yields Ccoarse ≤ [ρmin (1 − 28 − 64
)] = 64
47 ρmin ≤
64
11 2
4
8.2
16
47 · ( 9 ) · 2k−1 < 2k−1 < 2k−1 .

4

Unified Open-Box and Periodic-Torus RG Framework and
Proof of Theorem 1.3

4.1

Embedded-Rectangle RG Marginalization on ΛL and T2L

Lemma 4.1 (Universal Frobenius Partition and Embedded Torus Blocks). Fix any integers
m ≥ 1 and L ≥ m, and set R := ⌊L/m⌋ ≥ 1. Partitioning the L unit-plaquette column/row
indices {0, . . . , L − 1} (for ΛL ) or Z/LZ (for T2L ) into R consecutive intervals of lengths in
{⌊L/R⌋, ⌈L/R⌉} yields a rectangular product partition Bcoarse of ΩL ∈ {ΛL , T2L } such that:
11


(i) Every block B ∈ Bcoarse has horizontal and vertical side lengths s1 , s2 ∈ {m, . . . , 2m − 1},
area nB = s1 s2 ∈ [m2 , (2m − 1)2 ], and perimeter |∂B| ≤ 8m − 4 (frobenius_interval_lo,
frobenius_interval_hi, coarse_grid_degree_bound).
(ii) For ΩL = T2L and L ≥ 2m, we have R ≥ 2 and 2m − 1 < L (torus_embedded_blocks), so
every block B ∈ Bcoarse is a simply connected embedded rectangle in T2L whose boundary ∂B
is a simple closed cycle of distinct edges (no edge appears twice on ∂B).
Proof. Since L ≥ m, R = ⌊L/m⌋ ≥ 1 and mR ≤ L < m(R + 1), giving ⌊L/R⌋ ≥ m and
⌈L/R⌉ = ⌊(L + R − 1)/R⌋ ≤ 2m − 1 (since L + R − 1 ≤ mR + (m − 1) + R − 1 ≤ 2mR − 1
whenever m ≥ 1, R ≥ 1). For L ≥ 2m, R ≥ 2 and every side length is ≤ 2m − 1 < L, preventing
wrap-around self-intersection on T2L .
For any rectangular partition B of ΩL ∈ {ΛL , T2L } whose blocks are simply connected embedded
S
rectangles (always true on ΛL , and true on T2L whenever R ≥ 2), let E(B) := B∈B ∂B and define
L
µΩ
B (dY ) :=

1

Y

ZΩL ,k (β) B∈B

wβ∗nB W∂B (Y )

 Y

dYe .

(24)

e∈E(B)

Lemma 4.2 (Exact Non-Abelian p × r RG Marginalization on ΛL and T2L ). Let Bfine ≺ Bcoarse
be any nested pair of simply connected embedded rectangular partitions of ΩL ∈ {ΛL , T2L } (so
each B̃ ∈ Bcoarse is a p × r sub-grid of blocks in Bfine ). Write Y = E(Bcoarse ) and X = E(Bfine ) \
F
ΩL
L
E(Bcoarse ) = B̃∈Bcoarse XB̃ . Then the marginal of µΩ
Bfine on Y is identically µBcoarse , and the
conditional law factorizes across macro-blocks (with ZΩL ,k (β) canceling identically):
L
µΩ
Bfine (dx | y) =

O

µB̃ (dxB̃ | y∂ B̃ ).

B̃∈Bcoarse

Proof. Because every B̃ ∈ Bcoarse is a simply connected embedded rectangle, its interior edge
sets {XB̃ } are pairwise disjoint and contain no boundary edges of ∂ B̃. Inside each B̃ (p × r
sub-grid {Ba,c }), orient all block boundaries counterclockwise so that each shared interior segment
σ appears with opposite orientations in its two adjacent blocks; every interior vertex on a vertical
interior segment has degree 2 in the edge set of that row of blocks, so a Haar change of variables
replaces the individual edges of σ by its single segment holonomy Wσ , giving the two-block gluing
R
∗(n +n )
identity Gs wβ∗n1 (A1 Wσ )wβ∗n2 (Wσ−1 A2 ) dUσ = wβ 1 2 (A1 A2 ) (by Haar invariance, class-function
property, and inversion invariance): first integrate all p − 1 vertical interior segments in each
row c ∈ {1, . . . , r} to form r horizontal strips S1 , . . . , Sr ; after all vertical interior segments are
integrated out, every interior vertex on a horizontal interior line has had its vertical incident
edges eliminated (reducing its degree to 2), so each of the r − 1 horizontal interior lines is a single
unbranched segment shared by exactly two strips Sc , Sc+1 . Integrating these r − 1 horizontal lines
∗n
yields wβ B̃ (W∂ B̃ (y∂ B̃ )) identically. Fubini’s theorem establishes both the marginal identity and
the product factorization.

4.2

Random-Scan Glauber Dobrushin–LSI, Cyclic Cross-Hessian, and Pinsker–
Young

Proposition 4.3 (Random-Scan Glauber Dobrushin–LSI Criterion on G|E| , after Zegarlinski [16]
Q
and Otto–Reznikoff [11]). Let ν(dU ) = Z −1 e−H(U ) e∈E dUe be a smooth probability measure on
L
the finite product manifold G|E| equipped with e∈E gHS . Assume every single-edge conditional
law νe (· | U−e ) satisfies LSI(ρ−1
every pair of distinct
min ) uniformly in U−e (ρmin > 0), and for
P
′
edges e ̸= e , we have supU ∥∇e ∇e′ H(U )∥op ≤ κee′ = κe′ e . If maxe∈E e′ ̸=e κee′ ≤ η ρmin with
√
0 ≤ η < 2 − 1, then
1
CLS (ν) ≤
.
(25)
ρmin (1 − 2η − η 2 )
12


√
Proof. For smooth f > 0 on G|E| , define (Pe f )(U ) := Eνe (·|U−e ) [f ], ge := ∥∇e f ∥gHS , ae :=
√
P
(Eν [ge2 ])1/2 , and E(f ) := e∈E a2e . Clearly ∇e Pe f = 0. For e′ ̸= e, differentiating under
the integral sign gives ∇e′ (Pe f ) = Pe (∇e′ f ) − Covνe (f, ∇e′ H). For any gHS -unit v ∈ TUe′ G,
the function ϕ(Ue ) := ⟨v, ∇e′ H(Ue , U−e )⟩gHS is κee′ -Lipschitz with respect to distG (zero crossChristoffel symbols on the product manifold). By the Otto–Villani / Bobkov–Gentil–Ledoux
theorem [12, 2] on compact (G, gHS ), single-site LSI(ρ−1
min ) implies T2 (ρmin ), so Kantorovich–
Rubinstein duality and LSI(ρ−1
)
on
dµ̃
=
(f
/P
f
)
dν
give
e
e
min
s

Covνe (f, ϕ) ≤ (Pe f ) κee′ W2 (µ̃, νe ) ≤ κee′

2
ρmin

(Pe f ) Entνe (f ) ≤

2κee′ q
(Pe f ) Pe (ge2 ).
ρmin

√
√
Taking sup∥v∥=1 , dividing by 2 Pe f , and applying Cauchy–Schwarz yields ∥∇e′ Pe f ∥gHS ≤
q

κ

ee′
Pe (ge2′ ) + ρmin
Pe (ge2 ). Squaring via Young’s inequality (x + y)2 ≤ (1 + ε)x2 + (1 + ε−1 )y 2
with ε := κee′ /ρmin when κee′ > 0 (and directly when κee′ = 0), taking Eν [ · ], and summing over

p

e′ ̸= e and e ∈ E—using κee′ = κe′ e and

κ2ee′
κee′
2
e′ ̸=e ( ρmin + ρ2 ) ≤ η + η (since κee′ ≥ 0 implies

P

min

P
2
2
2 2
e′ ̸=e κee′ ≤ ( e′ ̸=e κee′ ) ≤ η ρmin )—yields the random-scan Glauber energy contraction (an

P

explicit-constant version of the Dobrushin–LSI criterion [16, 11])
1 X
E(Pe f ) ≤ ϑ E(f ),
|E| e∈E

ϑ := 1 −

1 − 2η − η 2
< 1.
|E|

1
Iterating the averaged single-site entropy chain rule Entν (f ) ≤ |E|ρ2min E(f ) + |E|

P

e∈E Entν (Pe f )

P −1 t
ϑ E(f ) + 2Cqual (ν)ϑT E(f ) (where Cqual (ν) < ∞ by (4)
for T steps gives Entν (f ) ≤ |E|ρ2min Tt=0

on compact G|E| ). Letting T → ∞ proves (25).
Lemma 4.4 (Cyclic Cross-Hessian Bound and Pinsker–Young One-Scale LSI Induction). Let
G = SO(2k + 1) ⊂ U(d) (d = 2k + 1) with metric gHS .
(i) (Per-block cross-Hessian) For any simply connected block B (distinct boundary edges) and
n ≥ 1 with ε0 (k, n) < 1, every pair of distinct edges e ̸= e′ on ∂B obeys
sup
Y

∗n
∇e ∇e′ log w−b
(W∂B (Y )) op

ε2 (k, n)
≤ κop (k, n) :=
+
1 − ε0 (k, n)


ε1 (k, n)
1 − ε0 (k, n)

2

.

(26)

(ii) (Uniform gradient bound) For every n ≥ 1 and β ∈ R, ∥∇ log wβ∗n ∥∞ ≤ ∥∇ log wβ ∥∞ ≤
√
d |β|.
(iii) (Pinsker–Young one-scale induction) Let Bfine ≺ Bcoarse be any nested pair of simply connected
embedded rectangular partitions of ΩL ∈ {ΛL , T2L }, with Pmax := maxB̃∈Bcoarse |∂ B̃| and
L
Γ2 := Pmax d β 2 . If µΩ
Bcoarse satisfies LSI(Ccoarse ) and every conditional law µB̃ (· | y) satisfies
L
LSI(Ccond ) uniformly in y, then with Cecoarse := max(Ccoarse , 1), µΩ
Bfine satisfies LSI(Cfine )
with


Cefine := max(Cfine , 1) ≤ 2 + 1 + 4Γ2 Ccond Cecoarse .
(27)
∗n = log(1 + ψ) with ψ := w ∗n − 1. Because e ̸= e′ each occur once
Proof. (i) Write F := log w−b
−b
σ ′
on ∂B, cyclic invariance of F reorders W∂B = Ueσe AUe′e C (σe , σe′ ∈ {±1}, A, C independent
of Ue , Ue′ ). Perturbing Ue 7→ Ue esX , Ue′ 7→ Ue′ etY (gHS -unit X, Y ) and using e−sX Ue−1 =
Ue−1 e−s AdUe (X) plus cyclic invariance F (P Q) = F (QP ) brings both exponentials adjacent without
(s, t)-dependent conjugation: F (W∂B (s, t)) = F (V0 esX̃ etỸ ), where V0 is conjugate to W∂B (0, 0)
and X̃, Ỹ ∈ so(2k +1) are gHS -unit and independent of (s, t). Differentiating first in t at 0 and then
in s at 0 gives ∇e ∇e′ F (W∂B )(X, Y ) = (X̃ Ỹ ψ)(V0 )/(1 + ψ(V0 )) − (X̃ψ)(V0 )(Ỹ ψ)(V0 )/(1 + ψ(V0 ))2 ,
whose modulus is bounded by (26).

13


⊤

d
(ii) For n = 1, ds
|s=0 Tr(U esX ) = Tr(U X) = gHS (Πg ( U 2−U ), X), so ∥∇ Tr(U )∥2gHS ≤
⊤

∗(n−1)

∥ U 2−U ∥2HS = 12 Tr(I − U 2 ) ≤ d. For n ≥ 2, writing wβ∗n (U ) = G wβ (V −1 U )wβ
(V ) dV
expresses (∇ log wβ∗n )(U ) as a probability average of (∇ log wβ )(V −1 U ).
N
(iii) Let f > 0 be smooth and g(y) := Eµ(·|y) [f ], where µ(· | y) =
B̃ µB̃ (· | y∂ B̃ ) by
Lemma 4.2. By the entropy chain rule, Ent(f ) = E[Entµ(·|Y ) (f )] + EntµBcoarse (g). For each
P
e ∈ Y , ∇e g = E[∇e f ] − Cov(f, ∇e H) where H = − B∈Bfine log wβ∗nB (W∂B ); Young’s inequality
√
2
2
Y g∥
Y H)∥
gives ∥∇4g
. Because each outer edge e ∈ Y lies on ∂ B̃
≤ 2E[∥∇Y f ∥2 ] + 2 ∥ Cov(f,∇
4g
for at most 2 macro-blocks B̃ (and within each B̃ on a unique sub-block B ⊂ B̃), writing
P P
ΦB̃,e := −∇e log wβ∗nB (W∂B ) yields ∥ Cov(f, ∇Y H)∥2 ≤ 2 B̃ e∈∂ B̃ ∥ Cov(f, ΦB̃,e )∥2 . By (ii),
∥ΦB̃ ∥22 ≤ |∂ B̃|dβ 2 ≤ Γ2 , so |⟨v, ΦB̃ ⟩| ≤ Γ for unit v by Cauchy–Schwarz. For blocks with XB̃ = ∅
(1 × 1 merges), EntµB̃ (f ) = 0 and CovµB̃ = 0 identically; for XB̃ ̸= ∅, Pinsker’s inequality on
√ q
dπ̃ = (u/ū) dµB̃ gives |⟨v, CovµB̃ (u, ΦB̃ )⟩| ≤ 2 Γ ū EntµB̃ (u), and Minkowski + Cauchy–Schwarz
R

2

Y H)∥
over µ−B̃ yield ∥ Cov(f,∇
≤ Γ2
4g
of entropy, and LSI(Ccond ) yields

B̃ E[EntµB̃ (f )]. Applying LSI(Ccoarse ), product subadditivity

P

Cfine ≤ max 2Ccoarse , Ccond (1 + 4Ccoarse Γ2 ) ≤ 2 + (1 + 4Γ2 )Ccond Cecoarse


(28)

(Nat shadow pinsker_young_nat_shadow).
Proof of Theorem 1.3. Fix k ≥ 1 and let m∗ := m∗ (k) from Theorem 1.2. For ΩL = ΛL with
1 ≤ L < m∗ (resp. ΩL = T2L with 1 ≤ L < 2m∗ ), ΩL has L2 < 4m2∗ unit plaquettes, each with
4
osc(log wβ ) = 4k|β|, so direct Holley–Stroock (4) gives CLS (µΩL ,SO(2k+1),β ) ≤ 2k−1
exp(16km2∗ |β|).
2
For ΩL = ΛL with L ≥ m∗ (resp. ΩL = TL with L ≥ 2m∗ ), form the coarse partition Bcoarse of
Lemma 4.1 with blocks in {m∗ , . . . , 2m∗ − 1}2 . Every block B is a simply connected embedded
rectangle of area nB ≥ m2∗ and perimeter |∂B| ≤ 8m∗ − 4. Each coarse edge e ∈ E(Bcoarse )
P
belongs to at most 2 blocks, so its single-edge conditional potential Ve = − B∋e log wβ∗nB (W∂B )
2k−1 1−ε0 2
0
has osc(Ve ) ≤ 2 log 1+ε
1−ε0 , giving single-edge conditional LSI constant ρmin ≥
4 ( 1+ε0 ) by (4).
Letting mee′ := #{B ∈ Bcoarse : e, e′ ∈ ∂B} ∈ {0, 1, 2}, Lemma 4.4(i) gives total cross-Hessian
P
P
bound κee′ = mee′ κop = κe′ e and e′ ̸=e κee′ ≤ B∋e (|∂B| − 1)κop ≤ 2(8m∗ − 5)κop ≤ 81 ρmin .
16
Hence Proposition 4.3 gives Ccoarse ≤ 2k−1
uniformly for all L ≥ 2m∗ (and L ≥ m∗ on ΛL )
and all β ≤ 0 (confirming zero coarse-scale topological freezing on T2L ). Finally, applying the
first inequality of (28) directly from Bcoarse to the unit-plaquette partition P (ΩL ) (valid for all
k ≥ 1 including k ≥ 9 where Ccoarse < 1, with Pmax ≤ 8m∗ − 4, Γ2 ≤ (8m∗ − 4)(2k + 1)β 2 , and
4
exp(4k(2m∗ − 1)2 |β|) by (4)) yields (11) with explicit C0 (k) := 16km2∗ and
Ccond ≤ 2k−1
32
4
64(8m∗ − 4)(2k + 1)
C1 (k) :=
+
1+
,
2k − 1 2k − 1
2k − 1


4
which also dominates 2k−1
for the small-L branch.

5

Proof of Theorem 1.4: Explicit Non-Asymptotic SO(5) and
SO(7) Bounds

To obtain sharp explicit exponents for SO(5) (k = 2) and SO(7) (k = 3), we combine rigorous 50digit outward-rounded enclosures of εr (k, n) (evaluating the finite sum over λ1 ≤ Lcut plus the exact
factorized integral tail bound for λ1 ≥ Lcut +1) with a two-scale refinement B1 ≻ B0 ≻ B−1 = P (ΩL )
whose intermediate blocks B0 already have coupling-independent oscillation O(1).
Lemma 5.1 (Rigorous Factorized Integral Tail Bound for εr (k, n)). For any k ≥ 2, integer cutoff
Lcut ≥ 1, r ∈ {0, 1, 2}, and n ≥ 4k + r, the tail of (22) over λ1 ≥ Lcut + 1 (0 ≤ λk ≤ · · · ≤ λ1 )

14


satisfies
X

(dim Vλ )

λ1 ≥Lcut +1
λ1 ≥···≥λk ≥0

2


∥λ∥2
√
2

r Y
k 
i=1

ρi
ℓi

n

!r
√

pr −1
k ρ1
ρ1
ρ1
√
pr − 1 Lcut + ρ1
2

≤ K0 (k)

2

×

k 
Y

1+

i=2

ρi
,
n − 2(2k − 2i + 1) − 1


(29)

where pr := n − (4k − 2) − r ≥ 2.

√
√
√
√
√
Proof. By Lemma 3.1(iii)
and ∥λ∥2 / 2 ≤ kλ1 / 2 < ( kρ1 / 2)(ℓ1 /ρ1 ), each summand is
√
Q
bounded by K0 (k)2 ( √kρ21 )r ( ρℓ11 )pr ki=2 ( ρℓii )qi with qi := n−2(2k −2i+1). Extending each λi (i ≥ 2)
P
ρ1
pr ≤
to Z≥0 factors the sum into k independent monotone series, bounded by ∞
λ1 =Lcut +1 ( λ1 +ρ1 )
R∞
P
ρ1
ρ1 pr
ρ1
ρi
ρi
∞
pr −1 and
qi
λi =0 ( λi +ρi ) ≤ 1 + qi −1 .
Lcut ( x+ρ1 ) dx = pr −1 ( Lcut +ρ1 )
Proof of Theorem 1.4. (i) SO(5) (k = 2, d = 5, ρLSI ≥ 34 , osc(log wβ ) = 8|β|). Here K0 (2) =
2

2

ρ = ( 32 , 21 ), and dim V(λ1 ,λ2 ) = ab(a24−b ) with a = 2λ1 + 3, b = 2λ2 + 1 (integrality in
Lean so5_weyl_dim_div24). Applying Lemma 5.1 in 50-digit outward-rounded mpmath.iv (C03,
Lcut = 60 for n = 9 and Lcut = 35 for n ∈ {16, 25}) certifies:
• At n = 9: ε0 (2, 9) ≤ 0.4773 < 0.48 < 12 , hence for all n ≥ 9 and β ≤ 0, osc(log wβ∗n ) ≤
1+ε0
log 1−ε
< log 3 (cleared-denominator check so5_n9_intermediate_cert).
0
• At n = 25 on any {5, 6, 7, 8, 9}2 grid (Pmax ≤ 36, interaction degree ≤ 70): ε0 (2, 25) ≤
7.121 × 10−5 , ε1 (2, 25) ≤ 5.045 × 10−5 , ε2 (2, 25) ≤ 3.5791 × 10−5 , per-block cross-Hessian
0 2
κop ≤ 3.580 × 10−5 < 3.6 × 10−5 , ρmin ≥ 34 ( 1−ε
1+ε0 ) ≥ 0.74978 > 0.7497, η = 70κop /ρmin ≤
7
0.003342 < 0.0034, and margin ρmin (1 − 2η − η 2 ) ≥ 0.7447 > 10
(cleared-denominator check
3
so5_n25_glauber_margin_cert), so Proposition 4.3 gives Ce1 ≤ 10
7 < 2.
For every open box ΛL with L ≥ 5 and every torus T2L with L ≥ 10, Lemma 4.1 (m = 5) yields a
coarse partition B1 with sides in {5, 6, 7, 8, 9} (simply connected on T2L since R ≥ 2). Splitting
every side in {5, 6, 7, 8, 9} into 1 or 2 intervals in {3, 4, 5} (so5_two_scale_split) yields B0
(blocks of area nB ∈ [9, 25], at most 4 sub-blocks per macro-block), and refining to unit plaquettes
gives B−1 = P (ΩL ):
(1)
• Scale 1 → 0 (B0 ≺ B1 , Pmax ≤ 36): Ce1 ≤ 32 , Γ21 ≤ 36 · 5β 2 = 180β 2 , Ccond ≤ 34 · 34 = 108;
by (27), Ce0 ≤ (2 + (1 + 720β 2 ) · 108) · 23 = 165 + 116640β 2 ≤ 117000(1 + β 2 ).
9
8,

(0)

• Scale 0 → −1 (B−1 ≺ B0 , Pmax ≤ 20): Γ20 ≤ 20 · 5β 2 = 100β 2 , area ≤ 25, so Ccond ≤ 43 e200|β| .
Since 2 + 43 (1 + 400β 2 )e200|β| ≤ 538(1 + β 2 )e200|β| , (1 + β 2 )2 ≤ (1 + |β|)4 , and 538 · 117000 <
6.3 · 107 (so5_two_scale_prefactor_cert), (27) yields 6.3 · 107 (1 + |β|)4 e200|β| .
For open boxes 1 ≤ L ≤ 4, L2 ≤ 16 gives 43 e128|β| , proving (12). For tori T2L with L ∈ {8, 9},
R = 2 blocks of sides in {4, 5} (nB ≥ 16, Pmax ≤ 20, degree ≤ 38) have C03-certified ε0 (2, 16) ≤
7.332 × 10−3 , κop ≤ 4.222 × 10−3 < 4.23 × 10−3 , ρmin ≥ 0.72832 > 0.7283, η ≤ 0.2203 < 0.225,
and margin ≥ 0.3721 > 31 (so5_n16_torus89_margin_cert), so Ccoarse ≤ 3, and one application
of (27) directly to unit plaquettes gives (2 + 43 (1 + 400β 2 )e200|β| ) · 3 ≤ 1614(1 + β 2 )e200|β| <
6.3 · 107 (1 + |β|)4 e200|β| . For 1 ≤ L ≤ 7, L2 ≤ 49 gives 43 e392|β| , proving (13).
5 3 1
(ii) SO(7) (k = 3, d = 7, ρLSI ≥ 54 , osc(log wβ ) = 12|β|). Here K0 (3) = 1875
1024 and ρ = ( 2 , 2 , 2 ).
Applying Lemma 5.1 in C04 (Lcut = 20 for n = 16 and Lcut = 14 for n = 36) asserts ε0 (3, 16) ≤
0.3204 < 0.33 < 31 (so osc(log wβ∗n ) ≤ log 2 for all n ≥ 16; so7_n16_intermediate_cert), and
at n = 36 on {6, 7, 8, 9, 10, 11}2 (Pmax ≤ 44, degree ≤ 86): ε0 (3, 36) ≤ 2.694 × 10−4 , perblock κop ≤ 1.355 × 10−4 < 1.36 × 10−4 , ρmin ≥ 1.2486 > 1.248, η ≤ 0.009331 < 0.0095, and
margin ≥ 1.2252 > 1 (so7_n36_glauber_margin_cert), giving Ccoarse ≤ 1 (Ce1 = 1). Splitting
{6, 7, 8, 9, 10, 11} → {4, 5, 6, 7} (so7_two_scale_split, area nB ∈ [16, 49]) gives:
(1)
• Scale 1 → 0 (Pmax ≤ 44): Ce1 = 1, Γ21 ≤ 44 · 7β 2 = 308β 2 , Ccond ≤ 45 · 24 = 64
5 < 13, so
2
2
2
e
C0 ≤ 2 + (1 + 1232β ) · 13 = 15 + 16016β ≤ 16100(1 + β ).
15


(0)

• Scale 0 → −1 (Pmax ≤ 28): Γ20 ≤ 28 · 7β 2 = 196β 2 , area ≤ 49, Ccond ≤ 45 e588|β| . Since
2 + 45 (1 + 784β 2 )e588|β| ≤ 630(1 + β 2 )e588|β| and 630 · 16100 < 1.1 · 107 (so7_two_scale_
prefactor_cert), (27) yields 1.1 · 107 (1 + |β|)4 e588|β| for all ΛL (L ≥ 6; L ≤ 5 gives 45 e300|β| )
and all T2L (L ≥ 12; L ≤ 11 gives 54 e1452|β| ).

6

Formal Verification Boundary and Open Problems

6.1

Exact Scope of Machine Verification

All verification artifacts are archived under the MIT license in the companion repository https:
//github.com/lluiseriksson/ym2d-so-odd-antiferro-lsi. To delineate the exact boundary
between machine-checked discrete algebra, interval certification, and classical analysis:
• Standalone pure-Init Lean 4.36.0 (YM2DSOOddAntiferro.lean): 32 public theorems compiled under -DwarningAsError=true (leanprover/lean4:v4.36.0) with zero
external imports, audited via AuditAxioms.lean (lean/audit_axioms_output.txt)
with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool. These consist of (a) algebraic, combinatorial, and inductive theorems over Nat—including all
four monotone-coupling factor inequalities (coupling_up_case1_cleared, coupling_
down_case1_cleared, coupling_up_case2_cleared, coupling_down_case2_cleared),
rate_4k_coupling_balance, discrete harmonicity (lap1_pow4_interior, harmonic_k2_
interior, harmonic_k2_boundary), universal Frobenius/torus partitions (frobenius_
interval_lo, frobenius_interval_hi, torus_embedded_blocks), so5_weyl_dim_div24,
rho_sq_diff_factor, and pinsker_young_nat_shadow—and (b) cleared-denominator
integer checks in Section 5. Scope boundary: the 8 numerical bracket parameters in Lean
Section 5 (e0_hi, rho_lo, kap_hi) are free Nat hypotheses not discharged in Lean. Lean
certifies no real-number or transcendental inequality; every real-number bound is certified
exclusively by the 50-digit outward-rounded mpmath.iv verifier below.
• 50-digit outward-rounded interval and exact-rational verifier (verify_zero_
float.py): 1,378 checks across C01–C06 (PASS_INTERVAL_AND_EXACT_Q, mpmath 1.3.0,
7/7 pytest -v -W error; full JSON report and SHA-256 hash archived in certificates/
report.json), audited by an AST pass enforcing zero Python IEEE-754 float() calls, zero
float literals, and zero math references (AST_AUDIT = (0,0,0)). Specifically: C01 (1,176
exact int/Fraction checks) verifies Frobenius partitions, harmonicity, rate-4k coupling
balance, and Weyl dimensions; C02 (104 checks) provides finite-grid 50-digit sanity checks
of (7)–(8) (60 checks) and strict Doob h-transform monotonicity Pb (ℓ′ , ρ) < Pb (ℓ, ρ) along
covering pairs ℓ ≺ ℓ′ (44 checks), on which no theorem depends; C03 (23 checks) and C04
(12 checks) are rigorous 50-digit outward-rounded mpmath.iv certificates with analytic tail
bounds (Lemma 5.1) that explicitly assert every decimal bound quoted in Theorem 1.4,
Section 5, and Table 1, and discharge all 8 Lean Section 5 bracket parameters one-to-one
(while also printing verified upper/lower bounds and artifact SHA-256 hashes in the JSON
report); C05 (30 checks) verifies the closed-form all-rank constants K0 (k), Cmix (k) and
m∗ (k) ≤ msuff (k) = ⌈2k 3/2 ⌉ + 4 for k = 1, . . . , 10; and C06 (33 checks; 1 without audit log,
giving 1,346 checks if absent) audits the AST and all 32 Lean axiom lines.
• Classical analytic proofs (Sections 2–5): Complete proofs of all continuous Lie-theoretic,
probabilistic, and functional-analytic arguments are given in this paper modulo cited
classical results (Weyl character/integration formulas [15], Karlin–McGregor [9], Bakry–
Émery [1], Otto–Villani / Bobkov–Gentil–Ledoux T2 [12, 2], Holley–Stroock [8], and Pinsker’s
inequality).

16


Table 1: Summary of certified numerical constants and machine-verified bounds (50-digit outwardrounded mpmath.iv + exact Fraction, 1,378 checks). For SO(5) and SO(7), every quoted decimal
bound and all 8 Lean bracket parameters are explicitly asserted in mpmath.iv (C03/C04); Lean
checks only the discrete algebra and cleared-denominator integer arithmetic.
Result / Group

Regime

Certified Bound / Constant

Verification

Qk

2k−2i+1
i=1 2λi +2k−2i+1

Lean (alg.) + C01/C02
Doob h-trans. (Theorem 1.1) k ≥ 1, b ≥ 0
|ŵ−b (λ)| ≤
16
All-rank (Theorem 1.3)
ΛL , T2L , β ≤ 0
Ccoarse ≤ 2k−1
; C1 (k)(1 + |β|)2 eC0 (k)|β| Lean (comb.) + C05
SO(5) (Theorem 1.4)
ΛL , T2L (L ≥ 8) margin > 0.7447; 6.3 · 107 (1 + |β|)4 e200|β| C03 (iv); Lean clr.-den.
SO(7) (Theorem 1.4)
ΛL , T2L (L ≥ 12) margin > 1.2252; 1.1 · 107 (1 + |β|)4 e588|β| C04 (iv); Lean clr.-den.

6.2

Open Problems

Open Problem 1. Exceptional and adjoint antiferromagnetic groups (G2 ⊂ SO(7) and
PSU(N ) at β < 0): On G2 (min Tr7 = −2 on G2 /SU(3) ∼
= S6 ) and adjoint
2
PSU(3) (min TrAd = −1 on SU(3)/T , where |χλ (U∗ )| ∈ {0, 1}), the antiferromagnetic minimum is again a single positive-dimensional conjugacy class
whose orbital measure mixes at constant scale. Constructing an analogous
uniform-in-b monotone coupling (or direct non-determinantal Fourier bound)
for G2 and PSU(N ) (N ≥ 3) at finite b ≥ 0 remains open.
Open Problem 2. Optimal coupling scaling for antiferromagnetic SO(2k + 1): Since
w−b has no isolated false-vacuum local maxima on SO(2k + 1) and mixes at
constant scale n∗ (k), determining whether CLS (µΩL ,SO(2k+1),−b ) grows only
polynomially in b (rather than exp(C0 (k)b)) remains open.

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer, 1985, pp. 177–206.
[2] S. G. Bobkov, I. Gentil, and M. Ledoux, Hypercontractivity of Hamilton–Jacobi equations, J.
Math. Pures Appl. 80 (2001), 669–696.
[3] D. Bump, Lie Groups, 2nd ed., Graduate Texts in Mathematics 225, Springer, 2013.
[4] B. K. Driver, YM2 : Continuum expectations, lattice convergence, and lassos, Comm. Math.
Phys. 123 (1989), 575–616.
[5] L. Eriksson, All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang–Mills
Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum
Metastability, AIRR.SCIENCE Record ARR-2026-4MJFWXS04X9WP8TJ (December 11, 2026),
https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/.
[6] L. Eriksson, Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional
Lattice Yang–Mills Theory via Multiscale Dyadic Renormalization, AIRR.SCIENCE
Record ARR-2026-4YCG5SA1MT9FF94A (December 11, 2026), https://airr.science/
papers/ARR-2026-4YCG5SA1MT9FF94A/.
[7] L. Eriksson, Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel
LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang–
Mills Theory, AIRR.SCIENCE Record ARR-2026-6T90JZ8PJY9MCVF1 (December 9, 2026),
https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/.
[8] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J.
Stat. Phys. 46 (1987), 1159–1194.
17


[9] S. Karlin and J. McGregor, Coincidence probabilities, Pacific J. Math. 9 (1959), 1141–1164.
[10] T. Lévy, Yang–Mills measure on compact surfaces, Mem. Amer. Math. Soc. 166 (2003),
no. 790.
[11] F. Otto and M. G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two
applications, J. Funct. Anal. 243 (2007), 121–157.
[12] F. Otto and C. Villani, Generalization of an inequality by Talagrand and links with the
logarithmic Sobolev inequality, J. Funct. Anal. 173 (2000), 361–400.
[13] L. Piazza and H. Shen, Log-Sobolev inequalities for two-dimensional lattice Yang–Mills,
arXiv:2610.35286 (October 26, 2026).
[14] R. P. Soni, On an inequality for modified Bessel functions, J. Math. and Phys. 44 (1965),
406–407.
[15] H. Weyl, The Classical Groups: Their Invariants and Representations, 2nd ed., Princeton
Univ. Press, 1946.
[16] B. Zegarlinski, The strong decay to equilibrium for the stochastic dynamics of unbounded spin
systems on a lattice, Comm. Math. Phys. 175 (1996), 401–432.

18
