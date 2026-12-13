# Repulsion-Laplacian Variance Decomposition, Sharp Signed/Unsigned Sub-Gaussian Concentration, Canonical-Correlation Conditioning, and Trace-Finsler Stability of Determinantal Point Processes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/](https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/ARR-2026-11XGR6WRJ28K9SMJ-v1.pdf](https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/ARR-2026-11XGR6WRJ28K9SMJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-11XGR6WRJ28K9SMJ` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** determinantal point processes, negative dependence, hyperuniformity, sub-Gaussian concentration, Schur complement, canonical correlations, trace-Finsler metric, Hilbert projective metric
- **AIRR-RATING-1.4 Screening:** 3.85/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652367](https://doi.org/10.5281/zenodo.24652367) · **ARK:** [ark:/77985/a1arr202611xgr6wrj28k9smj.v1](https://n2t.net/ark:/77985/a1arr202611xgr6wrj28k9smj.v1)

## How to Cite

> Lluis Eriksson (2026). Repulsion-Laplacian Variance Decomposition, Sharp Signed/Unsigned Sub-Gaussian Concentration, Canonical-Correlation Conditioning, and Trace-Finsler Stability of Determinantal Point Processes. AIRR.SCIENCE, ARR-2026-11XGR6WRJ28K9SMJ (v1). https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/ https://doi.org/10.5281/zenodo.24652367

```bibtex
@article{arr_2026_11xgr6wrj28k9smj,
  author  = {Lluis Eriksson},
  title   = {{Repulsion-Laplacian Variance Decomposition, Sharp Signed/Unsigned Sub-Gaussian Concentration, Canonical-Correlation Conditioning, and Trace-Finsler Stability of Determinantal Point Processes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-11XGR6WRJ28K9SMJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-11XGR6WRJ28K9SMJ/},
  doi     = {10.5281/zenodo.24652367},
}
```

## Abstract

Let Y ~ DPP(K) be a finite symmetric Determinantal Point Process on [n] with marginal kernel 0 <= K <= I_n. First, for any linear statistic X_f = sum_{i in Y} f_i, we prove the exact Repulsion-Laplacian variance decomposition Var(X_f) = f^T D_{K-K^2} f + f^T L_{K o K} f = ||(I-K)^{1/2} D_f K^{1/2}||_F^2, giving pure boundary-cut hyperuniformity for projection DPPs and a sharp three-phase spectral ceiling establishing an exact factor-of-2 signed vs. unsigned dichotomy (1/2 ||f||_2^2 signed vs. 1/4 ||f||_2^2 unsigned). Second, we prove unified exponential-tilting DPP closure for all 0 <= K <= I_n (including projection DPPs), yielding sharp signed and unsigned sub-Gaussian tails. Third, we prove the exact Schur-complement repulsion trace drop ||K_{BA} K_{AA}^{-1/2}||_F^2 and exact canonical-correlation inclusion law P(A u B subset Y) = P(A subset Y) P(B subset Y) prod(1 - rho_j^2). Fourth, we prove that the L-ensemble map L -> DPP_L(L) is universally 1-Lipschitz from trace-Finsler distance d_1(L1, L2) into Hilbert's projective metric d_H, and an exact isometry on all diagonal and all Loewner-ordered non-commuting pairs, yielding sharp hyperbolic Total Variation tanh(d_1/4) and Jeffreys-divergence d_1 tanh(d_1/4) perturbation bounds.

## Full Text

Repulsion-Laplacian Variance Decomposition, Sharp
Signed/Unsigned Sub-Gaussian Concentration,
Canonical-Correlation Conditioning, and Trace-Finsler
Stability of Determinantal Point Processes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
Let Y ∼DPP(K) be a finite symmetric Determinantal Point Process on [n] := {1, . . . , n}
(n ≥2) with real symmetric marginal kernel 0 ⪯K ⪯In (encompassing both L-ensembles
K = L(In +L)−1 for L ⪰0 and fixed-cardinality projection DPPs K2 = K). We establish four
exact, non-asymptotic structural theorems uniting spectral graph theory, exponential-tilting
concentration, Schur-complement conditioning, and symmetric-cone Finsler geometry.
First, for any linear statistic Xf := P
i∈Y fi (f ∈Rn), we prove the exact Repulsion-
Laplacian Variance Decomposition
VarDPP(Xf) = f ⊤K◦(In−K)

f = f ⊤DK−K2f + f ⊤LK◦Kf =


(In−K)1/2DfK1/2

2
F ,
where LK◦K is the combinatorial Laplacian of the repulsion graph Wij = K2
ij (i ̸= j). For
projection DPPs (K2 = K), this reduces identically to pure Dirichlet cut hyperuniformity
Var(|Y ∩S|) = ∥PSKPSc∥2
F . Using spectral symmetrization over spec(K) ⊆[α, β] ⊆[0, 1],
we derive a sharp three-phase variance ceiling ν(α, β)∥f∥2
2 establishing an exact factor-of-2
signed vs. unsigned dichotomy: VarDPP(Xf) ≤1
2∥f∥2
2 for arbitrary signed f ∈Rn (attained on
K = 1
211⊤, f = (1, −1)⊤, where negative dependence doubles independent Bernoulli variance),
versus VarDPP(Xf) ≤1
4∥f∥2
2 for all sign-definite f ∈Rn
≥0.
Second, we prove exact closure of arbitrary DPPs (including projection DPPs without
L-ensemble representations) under exponential tilting, with explicit symmetric marginal kernel
K(θ) = e
θ
2 Df K(In −K + eθDf K)−1e
θ
2 Df (0 ⪯K(θ) ⪯In), yielding Λ′′
f(θ) = VarK(θ)(Xf) and
immediate sharp sub-Gaussian tails P(|Xf −EXf| ≥t) ≤2 exp(−t2/∥f∥2
2) for signed f and
2 exp(−2t2/∥f∥2
2) for unsigned f ≥0.
Third, for conditioning on A ⊆Y (det(KA,A) > 0) and any disjoint B ⊆[n], we prove
the exact repulsion trace drop E[|Y ∩B|] −E[|Y ∩B| | A ⊆Y ] = ∥KB,AK−1/2
A,A ∥2
F and the
exact canonical-correlation inclusion law P(A ∪B ⊆Y ) = P(A ⊆Y )P(B ⊆Y ) Qr
j=1(1 −ρ2
j)
in terms of the singular values ρj of K−1/2
A,A KA,BK−1/2
B,B .
Fourth, equipping the positive-definite cone P++
n
with the affine-invariant trace-Finsler
metric d1(L1, L2) := ∥log(L−1/2
1
L2L−1/2
1
)∥S1, we prove via Poincaré eigenvalue interlacing
that the L-ensemble map L 7→DPPL(L) is universally 1-Lipschitz into Hilbert’s projective
metric, dH(DPPL(L1), DPPL(L2)) ≤d1(L1, L2)—and an exact isometry on all coordinate-
diagonal pairs and all Loewner-ordered non-commuting pairs (L2 ⪰L1 or L1 ⪰L2)—yielding
sharp nonlinear Total Variation and Jeffreys-divergence perturbation bounds tanh(d1/4) and
d1 tanh(d1/4).
Keywords: determinantal point processes, negative dependence, hyperuniformity, sub-Gaussian
concentration, Schur complement, canonical correlations, trace-Finsler metric, Hilbert projective
metric.
1
AIRR.SCIENCE  ·  ARR-2026-11XGR6WRJ28K9SMJ v1  [math.PR]  29 Nov 2026


1
Introduction
Finite Determinantal Point Processes (DPPs) [7, 9, 6, 5] model repulsive random subsets Y ⊆[n]
whose inclusion probabilities are principal minors of a symmetric marginal kernel K ∈Rn×n
satisfying 0 ⪯K ⪯In:
P
S ⊆Y
 = det(KS,S)
∀S ⊆[n]
(det(K∅,∅) := 1).
(1)
When K ≺In, Y admits an L-ensemble representation L := K(In −K)−1 ⪰0 (conversely
K = L(In + L)−1) with explicit subset probabilities PL(Y = S) = det(LS,S)/ det(In + L); when
K2 = K (orthogonal projection of rank r), Y is a projection DPP supported on subsets of exact
size |Y | = r with no finite L-ensemble.
DPPs are canonical prototypes of strong Rayleigh negative dependence [2], random matrix
eigenvalue statistics, randomized numerical linear algebra, and diverse subset selection [5, 8].
While concentration for Lipschitz or monotone functions of DPPs has been studied via stochastic
dominance and strong Rayleigh geometry [8, 4], four fundamental non-asymptotic structural laws
have remained separate or unsharpened:
1. Graph-Laplacian repulsion structure and signed vs. unsigned variance dichotomy.
How does VarDPP(Xf) decompose into diagonal randomness and pairwise repulsion energy,
and why can negative dependence double variance for signed statistics while strictly reducing
variance for unsigned statistics?
2. Unified exponential-tilting closure for projection and L-ensemble DPPs. Can
arbitrary linear statistics Xf (signed or unsigned, projection or L-ensemble) be analyzed
through a single closed-form tilted DPP kernel K(θ) yielding sharp sub-Gaussian tails without
strong-Rayleigh induction?
3. Exact canonical-correlation factorization under Schur conditioning. How does
conditioning on A ⊆Y quantitatively contract both expected counts and joint inclusion
probabilities on a disjoint set B?
4. Intrinsic geometric stability of L-ensembles under non-commuting kernel per-
turbations. What affine-invariant metric on P++
n
governs exact Hilbert-projective, Total
Variation, and symmetrized KL stability of L 7→DPPL(L) without requiring commutativity?
Summary of Main Results
We resolve all four questions through four tightly linked, self-contained theorems:
• Theorem 2.1 (Repulsion-Laplacian Decomposition and Factor-of-2 Variance Law):
Proves VarDPP(Xf) = f⊤DK−K2f + f⊤LK◦Kf = ∥(In −K)1/2DfK1/2∥2
F , projection cut
hyperuniformity, a three-phase spectral ceiling ν(α, β)∥f∥2
2, and the sharp factor-of-2 dichotomy
(1
2∥f∥2
2 signed vs. 1
4∥f∥2
2 unsigned).
• Theorem 3.1 (Exponential-Tilting Closure and Sharp Sub-Gaussian Tails): Proves
exact DPP closure under eθXf for all 0 ⪯K ⪯In via K(θ) = e
θ
2 Df K(In −K + eθDf K)−1e
θ
2 Df ,
immediately yielding exact CGF second derivatives Λ′′
f(θ) = VarK(θ)(Xf) and sharp sub-
Gaussian tails.
• Theorem 4.1 (Schur Conditioning Trace Drop and Canonical-Correlation Law):
Establishes the exact repulsion trace drop ∥KB,AK−1/2
A,A ∥2
F and exact canonical-correlation
factorization P(A ∪B ⊆Y ) = P(A ⊆Y )P(B ⊆Y ) Qr
j=1(1 −ρ2
j).
• Theorem 5.1 (Trace-Finsler Isometry and L-Ensemble Perturbation Stability):
Proves universal 1-Lipschitz stability dH(DPPL(L1), DPPL(L2)) ≤d1(L1, L2), exact isometry
2


for all diagonal and all Loewner-ordered non-commuting pairs, and sharp hyperbolic Total
Variation (tanh(d1/4)) and Jeffreys-divergence (d1 tanh(d1/4)) bounds.
All proofs and exact 2n-enumeration benchmarks (4/4 pytest modules) are openly archived at:
https://github.com/lluiseriksson/dpp-repulsion-geometry.
2
Repulsion-Laplacian Decomposition and Factor-of-2 Variance
Law
For any symmetric K ∈Rn×n with 0 ⪯K ⪯In, let K ◦M denote the Hadamard (entrywise)
product, Df := diag(f), DK−K2 := diag(K11 −(K2)11, . . . , Knn −(K2)nn), and let LK◦K be
the combinatorial graph Laplacian of the nonnegative undirected repulsion graph with edge
weights Wij := K2
ij (i ̸= j), i.e., (LK◦K)ii = P
j̸=i K2
ij and (LK◦K)ij = −K2
ij (i ̸= j). Let
Y ind ∼Nn
i=1 Bern(Kii) denote an independent Bernoulli vector matching the marginals of
Y ∼DPP(K).
Theorem 2.1 (Repulsion-Laplacian Variance Decomposition and Three-Phase Spectral Ceiling).
Let 0 ⪯K ⪯In (n ≥2) with spec(K) ⊆[α, β] ⊆[0, 1], and let Y ∼DPP(K) and Xf := P
i∈Y fi
(f ∈Rn).
(a) Exact Repulsion-Laplacian and Operator-Conjugate Identities. For every f ∈Rn,
VarDPP(Xf) = f⊤K◦(In−K)
f = f⊤DK−K2f + f⊤LK◦Kf =


(In−K)1/2DfK1/2

2
F ,
(2)
where DK−K2 ⪰0 and LK◦K ⪰0. In particular, for any projection DPP (K2 = K),
DK−K2 = 0, VarDPP(Xf) = 1
2
P
i̸=j K2
ij(fi −fj)2, and for every spatial window S ⊆[n] with
coordinate projection PS := diag(1S) and complement PSc := In −PS,
VarDPP
|Y ∩S|
 =
X
i∈S, j /∈S
K2
ij =


PSKPSc


2
F .
(3)
(b) Three-Phase Spectral Ceiling and Sharp Signed/Unsigned Dichotomy. Define
ν(α, β) :=







β(1 −β),
β ≤1
2,
α(1 −α),
α ≥1
2,
1
2
α + β −2αβ
,
α ≤1
2 ≤β.
(4)
Then for every signed f ∈Rn,
VarDPP(Xf) ≤ν(α, β) ∥f∥2
2 ≤1
2 ∥f∥2
2,
(5)
with 1
2∥f∥2
2 attained identically on the rank-1 projection DPP K = 1
2121⊤
2 with f = (1, −1)⊤
(zero-padded by 0 for n > 2, where VarDPP(Xf) = 1 = 2 Varind(Xf)). Conversely, for every
sign-definite f ∈Rn
≥0 (or Rn
≤0),
VarDPP(Xf) ≤Varind(Xf) =
n
X
i=1
f2
i Kii(1 −Kii) ≤1
4 ∥f∥2
2,
(6)
and whenever P
i Kii(1 −Kii) > 0, the exact cardinality variance-reduction ratio is
VarDPP(|Y |)
Varind(|Y |)
=
Tr(K −K2)
Pn
i=1 Kii(1 −Kii) = 1 −∥K −diag(K)∥2
F
Pn
i=1 Kii(1 −Kii) ∈[0, 1].
(7)
3


Proof. (a) From (1), P(i ∈Y ) = Kii and P({i, j} ⊆Y ) = KiiKjj −K2
ij (i ̸= j), so
Cov(1i∈Y , 1j∈Y ) = Kii(1 −Kii)δij −K2
ij(1 −δij) = (K ◦(In −K))ij. Hence
VarDPP(Xf) =
n
X
i=1
f2
i Kii(1 −Kii) −
X
i̸=j
fifjK2
ij.
Using (K2)ii = K2
ii + P
j̸=i K2
ij, rewrite Kii(1 −Kii) = (Kii −(K2)ii) + P
j̸=i K2
ij. Substituting
gives
VarDPP(Xf) =
n
X
i=1
Kii −(K2)ii
f2
i + 1
2
X
i̸=j
K2
ij(fi −fj)2 = f⊤DK−K2f + f⊤LK◦Kf.
Since 0 ⪯K ⪯In implies K −K2 = K(In −K) ⪰0, every diagonal entry (K −K2)ii ≥0, so
DK−K2 ⪰0. Moreover,


(In −K)1/2DfK1/2

2
F = Tr
DfKDf(In −K)
 =
n
X
i=1
f2
i Kii −
n
X
i,j=1
fifjK2
ij = VarDPP(Xf),
proving (2). When K2 = K, DK−K2 = 0, and setting f = 1S yields (3).
(b) Let K = Pn
a=1 λauau⊤
a be an orthonormal eigendecomposition with λa ∈[α, β] ⊆[0, 1],
and set Mab := u⊤
a Dfub = Mba.
Expanding the Frobenius norm in (2) and symmetrizing
(a, b) ↔(b, a) gives
VarDPP(Xf) =
n
X
a,b=1
(1 −λa)λb M2
ab =
n
X
a,b=1
λa + λb −2λaλb
2
M2
ab.
The bilinear function h(u, v) := 1
2(u + v −2uv) is affine in each variable separately on [α, β]2,
so its maximum is attained at a vertex (α, α), (β, β), or (α, β). Comparing values via h(α, β) −
h(α, α) = (β −α)(1
2 −α) and h(α, β) −h(β, β) = (β −α)(β −1
2) yields max[α,β]2 h = ν(α, β) ≤
ν(0, 1) = 1
2. Since P
a,b M2
ab = ∥Df∥2
F = ∥f∥2
2, (5) follows immediately. For K = 1
2121⊤
2 and
f = (1, −1)⊤, Y is {1} or {2} with probability 1
2 each, so Xf ∈{+1, −1} symmetrically and
VarDPP(Xf) = 1 = 1
2∥f∥2
2 = 2 Varind(Xf). For f ∈Rn
≥0 (or Rn
≤0), fifjK2
ij ≥0 for all i ̸= j, so
dropping −P
i̸=j fifjK2
ij ≤0 gives (6) (since t(1 −t) ≤1
4 on [0, 1]). Setting f = 1n in (2) gives
VarDPP(|Y |) = Tr(K −K2) = P
i Kii(1 −Kii) −P
i̸=j K2
ij, proving (7).
3
Exponential-Tilting DPP Closure and Sharp Sub-Gaussian
Concentration
For any 0 ⪯K ⪯In and f ∈Rn, recall the cumulant generating function (CGF) of Xf = P
i∈Y fi
[4, 5]:
Λf(θ) := log E
eθXf  = log det

In +
eθDf −In
K

,
θ ∈R.
(8)
Theorem 3.1 (Unified Exponential-Tilting DPP Closure and Sharp Sub-Gaussian Tails). Let
0 ⪯K ⪯In (n ≥2, allowing both L-ensembles and projection DPPs) and f ∈Rn.
(a) Exact Tilted DPP Closure. For every θ ∈R, the matrix In −K + eθDf K is nonsingular,
and the exponentially tilted law Pθ(Y = S) := eθ P
i∈S fi−Λf(θ)P(Y = S) is again a symmetric
DPP with marginal kernel
K(θ) := e
θ
2 Df K
In −K + eθDf K
−1e
θ
2 Df ,
0 ⪯K(θ) ⪯In.
(9)
When K = UU⊤is a rank-r projection (r ≥1, U⊤U = Ir), (9) simplifies to the orthogonal
projection K(θ) = Wθ(W ⊤
θ Wθ)−1W ⊤
θ
where Wθ := e
θ
2 Df U (while r = 0 gives K(θ) = 0).
Moreover,
Λ′
f(θ) = Tr
DfK(θ),
Λ′′
f(θ) = VarK(θ)(Xf) = f⊤K(θ) ◦(In −K(θ))
f.
(10)
4


(b) Sharp Signed and Unsigned Sub-Gaussian Concentration. For every t ≥0,
P
|Xf −EXf| ≥t
 ≤2 exp
 
−t2
∥f∥2
2
!
for all f ∈Rn \ {0},
(11)
P
|Xf −EXf| ≥t
 ≤2 exp
 
−2t2
∥f∥2
2
!
for all f ∈(Rn
≥0 ∪Rn
≤0) \ {0}.
(12)
When K2 = K (projection DPP) and f /∈R1n, Xf −EXf is invariant under shifting
f 7→f −c1n, so ∥f∥2
2 in (11) improves automatically to ∥f −¯f1n∥2
2 ( ¯f := 1
n
P
i fi).
Proof. (a) First assume 0 ≺K ≺In, so K = L(In + L)−1 with L = K(In −K)−1 ≻0.
For every S ⊆[n], eθ P
i∈S fi det(LS,S) = det((e
θ
2 Df Le
θ
2 Df )S,S), so Pθ is the L-ensemble with
L(θ) := e
θ
2 Df Le
θ
2 Df ≻0, whose marginal kernel is
K(θ) = L(θ)In + L(θ)−1 = e
θ
2 Df K(In −K)−1e
θ
2 Df

In + e
θ
2 Df K(In −K)−1e
θ
2 Df
−1
= e
θ
2 Df K

e−θ
2 Df (In −K) + e
θ
2 Df K
−1
= e
θ
2 Df K
In −K + eθDf K
−1e
θ
2 Df ,
which is symmetric and satisfies 0 ≺K(θ) ≺In. For general 0 ⪯K ⪯In (including boundary
eigenvalues 0 and 1), suppose v ∈Rn is a right nullvector of Mθ := In−K +eθDf K, so (In−K)v =
−eθDf Kv. Taking the inner product with Kv and using K(In −K) ⪰0 and eθDf ≻0 gives
0 ≤v⊤K(In −K)v = −(Kv)⊤eθDf (Kv) ≤0, forcing Kv = 0 and hence (In −K)v = 0, so v = 0.
Thus Mθ is universally nonsingular for every 0 ⪯K ⪯In. Approximating Kε := (1 −ε)K + ε
2In
(ε ↓0+) yields 0 ≺Kε ≺In, so every principal minor of K(θ)
ε
converges to the corresponding
tilted inclusion probability Pθ(S ⊆Y ) while preserving symmetry and 0 ⪯K(θ) ⪯In in the
limit. For K = UU⊤(r ≥1), set V1 := e−θ
2 Df col(U)⊥and V2 := e
θ
2 Df col(U) = col(Wθ); for
any w ∈col(U)⊥and u ∈col(U), ⟨e−θ
2 Df w, e
θ
2 Df u⟩= ⟨w, u⟩= 0, so V1 = V ⊥
2
and Rn = V1 ⊕V2.
Direct action of (9) shows that K(θ) vanishes on V1 and acts as the identity on V2, matching the
orthogonal projection Wθ(W ⊤
θ Wθ)−1W ⊤
θ identically. Standard exponential-family differentiation
of Λf(θ) = log P
S eθXf(S)P(S) yields Λ′
f(θ) = Eθ[Xf] = Tr(DfK(θ)) and Λ′′
f(θ) = Varθ(Xf),
giving (10) via Theorem 2.1(a).
(b) Because 0 ⪯K(θ) ⪯In for every θ ∈R, Theorem 2.1(b) gives Λ′′
f(θ) = VarK(θ)(Xf) ≤σ2
globally for all θ ∈R, with σ2 = 1
2∥f∥2
2 for arbitrary f ∈Rn and σ2 = 1
4∥f∥2
2 for f ∈Rn
≥0 (or Rn
≤0).
Integrating twice from θ = 0 (Λf(0) = 0, Λ′
f(0) = EXf) yields Λf(θ) −θ EXf ≤1
2σ2θ2 for all
θ ∈R. Applying the Chernoff bound P(Xf −EXf ≥t) ≤infθ>0 exp(1
2σ2θ2−θt) = exp(−t2/(2σ2))
to both Xf and −Xf proves (11) and (12).
When K2 = K, |Y | = r is deterministic, so
Xf −EXf = Xf−c1n −EXf−c1n for all c ∈R, minimized at c = ¯f.
4
Schur-Complement Conditioning and Canonical-Correlation
Law
Theorem 4.1 (Schur-Complement Repulsion Trace Drop and Canonical-Correlation Inclusion
Law). Let Y ∼DPP(K) with 0 ⪯K ⪯In, and let A, B ⊆[n] be nonempty disjoint subsets with
P(A ⊆Y ) = det(KA,A) > 0.
(a) Schur-Complement Kernel and Exact Repulsion Trace Drop. Conditional on A ⊆Y ,
the restriction Y ∩B is a symmetric DPP on B with marginal kernel given by the Schur
complement
KA
B,B := KB,B −KB,AK−1
A,AKA,B,
0 ⪯KA
B,B ⪯KB,B ⪯I|B|,
(13)
and exact expected-cardinality repulsion drop
E
|Y ∩B|
 −E
|Y ∩B|


 A ⊆Y
 = Tr
KB,AK−1
A,AKA,B
 =


KB,AK−1/2
A,A


2
F ≥0.
(14)
5


(b) Exact Canonical-Correlation Inclusion Factorization. Suppose additionally that
P(B ⊆Y ) = det(KB,B) > 0, and let 1 ≥ρ1 ≥· · · ≥ρr ≥0 (r := min(|A|, |B|)) be the singu-
lar values (canonical correlations) of the whitened cross-kernel CA,B := K−1/2
A,A KA,BK−1/2
B,B .
Then
P
A ∪B ⊆Y
 = P
A ⊆Y
 P
B ⊆Y

r
Y
j=1
1 −ρ2
j
 ≤P
A ⊆Y
 P
B ⊆Y
.
(15)
Proof. (a) For every subset S ⊆B, Schur’s determinant identity applied to the principal submatrix
KA∪S,A∪S yields
P
S ⊆Y ∩B


 A ⊆Y
 = det(KA∪S,A∪S)
det(KA,A)
= det
KS,S −KS,AK−1
A,AKA,S
 = det
(KA
B,B)S,S
,
proving that Y ∩B | (A ⊆Y ) ∼DPP(KA
B,B). Since KA∪B,A∪B ⪰0 and KA,A ≻0, Schur positivity
gives KA
B,B ⪰0, while KB,AK−1
A,AKA,B ⪰0 gives KA
B,B ⪯KB,B ⪯I|B|. Taking traces yields
E[|Y ∩B|] −E[|Y ∩B| | A ⊆Y ] = Tr(KB,B −KA
B,B) = Tr(KB,AK−1
A,AKA,B) = ∥KB,AK−1/2
A,A ∥2
F .
(b) Factoring KA
B,B = K1/2
B,B
I|B| −C⊤
A,BCA,B
K1/2
B,B (where C⊤
A,BCA,B ⪯I|B| since KA
B,B ⪰0,
so all singular values ρj ∈[0, 1]) and taking determinants gives
P(A ∪B ⊆Y ) = det(KA,A) det(KA
B,B) = det(KA,A) det(KB,B) det
I|B| −C⊤
A,BCA,B

= P(A ⊆Y )P(B ⊆Y )
r
Y
j=1
(1 −ρ2
j).
5
Trace-Finsler Isometry and L-Ensemble Perturbation Stability
Let P++
n
denote the open cone of real n × n symmetric positive-definite matrices, equipped with
the affine-invariant trace-Finsler (Schatten-1) geodesic distance [1]
d1(L1, L2) :=


log
L−1/2
1
L2L−1/2
1


S1 =
n
X
j=1
| log µj|,
(16)
where µ1 ≥· · · ≥µn > 0 are the eigenvalues of L−1/2
1
L2L−1/2
1
(generalized eigenvalues of
(L2, L1)). For two strictly positive distributions p, q ∈∆◦
2n on 2[n], recall Hilbert’s projective
metric dH(p, q) := maxS,T⊆[n] log p(S)q(T)
p(T)q(S), Total Variation ∥p −q∥TV := 1
2
P
S |p(S) −q(S)|, and
Jeffreys (symmetrized KL) divergence DJ(p, q) := DKL(p∥q) + DKL(q∥p).
Theorem 5.1 (Trace-Finsler 1-Lipschitz Stability, Loewner Isometry, and Hyperbolic TV/KL
Bounds). For every n ≥1 and every pair of strictly positive-definite L-ensembles L1, L2 ∈P++
n ,
write P1 := DPPL(L1) and P2 := DPPL(L2).
(a) Universal 1-Lipschitz Hilbert Stability and Exact Loewner/Diagonal Isometry.
dH(P1, P2) ≤d1(L1, L2) =


log
L−1/2
1
L2L−1/2
1


S1.
(17)
Moreover, exact equality dH(P1, P2) = d1(L1, L2) holds identically whenever (i) L1, L2 are
diagonal in the coordinate basis, or (ii) L1 and L2 are Loewner-ordered (L2 ⪰L1 or L1 ⪰L2),
regardless of whether L1 and L2 commute.
(b) Sharp Nonlinear Total Variation and Jeffreys-Divergence Bounds.
∥P1 −P2∥TV ≤tanh
dH(P1, P2)
4

≤tanh
d1(L1, L2)
4

≤1
4 d1(L1, L2),
(18)
DJ(P1, P2) ≤dH(P1, P2)∥P1 −P2∥TV ≤d1(L1, L2) tanh
d1(L1, L2)
4

≤1
4 d1(L1, L2)2.
(19)
6


Proof. (a) Because the normalizing constants det(In + L1) and det(In + L2) cancel in the cross-
ratio,
dH(P1, P2) = max
S⊆[n] log det((L2)S,S)
det((L1)S,S) −min
T⊆[n] log det((L2)T,T )
det((L1)T,T ).
Fix any nonempty subset S ⊆[n] of size k = |S|, and let ES ∈Rn×k be the coordinate
inclusion matrix (E⊤
S LES = LS,S). Define the k-dimensional column-orthonormal matrix VS :=
L1/2
1
ES(L1)−1/2
S,S
∈Rn×k (satisfying V ⊤
S VS = Ik). Then
(L1)−1/2
S,S (L2)S,S(L1)−1/2
S,S
= V ⊤
S
L−1/2
1
L2L−1/2
1
VS.
By the Poincaré–Cauchy eigenvalue interlacing theorem [1], the eigenvalues η1 ≥· · · ≥ηk > 0 of
V ⊤
S (L−1/2
1
L2L−1/2
1
)VS satisfy µn−k+j ≤ηj ≤µj for every j = 1, . . . , k. Taking determinants and
logarithms gives
X
j:µj<1
log µj ≤
n
X
j=n−k+1
log µj ≤log det((L2)S,S)
det((L1)S,S) ≤
k
X
j=1
log µj ≤
X
j:µj>1
log µj,
which also holds trivially for S = ∅(log 1 = 0). Subtracting the lower bound from the upper
bound yields
dH(P1, P2) ≤
X
j:µj>1
log µj −
X
j:µj<1
log µj =
n
X
j=1
| log µj| = d1(L1, L2),
proving (17). For exact equality: (i) if L1 = diag(ℓ1), L2 = diag(ℓ2), choosing S+ = {j : ℓ2,j > ℓ1,j}
and S−= {j : ℓ2,j < ℓ1,j} attains both endpoints; (ii) if L2 ⪰L1, then every µj ≥1, and choosing
S = [n] and T = ∅yields log(det L2/ det L1) −log(1/1) = Pn
j=1 log µj = d1(L1, L2) (and
symmetrically S = ∅, T = [n] when L1 ⪰L2).
(b) Let R := dH(P1, P2), S+ := {S : P1(S) ≥P2(S)}, a := P1(S+), b := P2(S+). If a = b then
∥P1 −P2∥TV = 0; otherwise 0 < b < a < 1, and averaging over S+ and Sc
+ yields eR ≥a(1−b)
b(1−a).
Setting s := b/(1−b) > 0, AM–GM gives a−b ≤
eR−1
eRs+s−1+eR+1 ≤
eR−1
(eR/2+1)2 = tanh(R/4), proving
(18) via (17). Finally, letting c := 1
2(maxS log P1(S)
P2(S) + minS log P1(S)
P2(S)), we have
DJ(P1, P2) =
X
S⊆[n]
P1(S) −P2(S)
 
log P1(S)
P2(S) −c

≤R
2
X
S⊆[n]
|P1(S) −P2(S)| = R ∥P1 −P2∥TV,
and applying (17) and (18) establishes (19).
6
Computational Verification and Benchmark Tables
All four theorems were verified programmatically by exact 2n-subset enumeration in
scripts/verify_all.py and the automated test suite tests/test_dpp_geometry.py (4/4
pytest modules passing in 0.14 s). Results are summarized below, tabulated in Table 1, and
plotted in Figures 1 and 2.
• Theorem 2.1 (45 random DPPs across n ∈{5, 6, 7}, comprising 30 L-ensembles
and 15 projection DPPs, seeded by 202611): Exact Repulsion-Laplacian variance
identity (2) matched full 2n enumeration to max error 1.78 × 10−15; projection boundary-cut
hyperuniformity (3) matched to 2.22 × 10−16; zero violations of the three-phase signed ceiling
(5) (0.0) and unsigned ceiling (6) (0.0); exact attainment on K = 1
2121⊤
2 , f = (1, −1)⊤verified
to 0.0.
7


• Theorem 3.1 (30 random DPPs across n ∈{5, 6}, including 10 projection DPPs,
seeded by 202612): Closed-form tilted kernel (9) matched exact tilted subset marginals to
5.55 × 10−16; exact CGF second derivative (10) matched central differences (h = 10−5) to
8.18 × 10−6; zero violations of signed (σ2 = 1
2∥f∥2
2) and unsigned (σ2 = 1
4∥f∥2
2) sub-Gaussian
CGF bounds (0.0).
• Theorem 4.1 (50 random L-ensembles across n ∈{6, 7} with |A| = 2, |B| = 3, seeded
by 202613): Schur-complement conditional marginals (13) matched direct 2n conditioning
to 3.89 × 10−16; repulsion trace drop (14) matched to 6.66 × 10−16; canonical-correlation
inclusion law (15) matched to 2.08 × 10−17.
• Theorem 5.1 (60 random L-ensemble pairs across n ∈{4, 5, 6}, seeded by 202614: 3
coordinate-diagonal pairs ℓi ∼U[0.3, 3.0], 30 Loewner-ordered non-commuting pairs
L1 = 1
nG1G⊤
1 + 0.25In, L2 = L1 + u 1
nG2G⊤
2 with u ∼U[0.05, 0.8], and 27 non-Loewner-
ordered non-commuting pairs L2 = 1
nG2G⊤
2 + 0.25In with i.i.d. standard Gaussian
G1, G2): Zero violations of (17)–(19) (0.0); exact Hilbert–trace-Finsler isometry dH = d1
verified across all coordinate-diagonal pairs (max error 1.33 × 10−15) and all 30 Loewner-
ordered non-commuting pairs (max error < 10−14). Table 1 lists the first representative pair
from each class per dimension, and Figure 1(b) plots the explicit 2 × 2 unsigned L-ensemble
L =
 1.2 0.6
0.6 1.2
 alongside K = 1
2121⊤
2 .
Table 1: Trace-Finsler kernel distance d1(L1, L2) versus exact Hilbert distance dH, Total Variation
∥P1 −P2∥TV, and Jeffreys divergence DJ across coordinate-diagonal, Loewner-ordered non-
commuting (LoewnerNC), and non-Loewner-ordered non-commuting (NonLoewnerNC) L-ensemble
pairs (seeded by numpy.random.default_rng(202614)).
Pair class (n)
d1(L1, L2)
dH(P1, P2)
∥P1 −P2∥TV
tanh(d1/4)
DJ(P1, P2)
d1 tanh(d1/4)
Diagonal (n = 4)
1.7301
1.7301
0.3527
0.4074
0.5252
0.7049
LoewnerNC (n = 4)
0.4066
0.4066
0.0476
0.1013
0.0119
0.0412
NonLoewnerNC (n = 4)
5.8325
2.8396
0.3641
0.8973
0.7393
5.2334
Diagonal (n = 5)
5.6866
5.6866
0.5177
0.8899
1.8655
5.0607
LoewnerNC (n = 5)
3.6956
3.6956
0.3239
0.7277
0.6762
2.6894
NonLoewnerNC (n = 5)
6.4388
4.2080
0.4507
0.9231
1.2367
5.9438
Diagonal (n = 6)
2.5278
2.5278
0.3323
0.5594
0.5501
1.4141
LoewnerNC (n = 6)
1.9241
1.9241
0.1775
0.4471
0.1861
0.8602
NonLoewnerNC (n = 6)
6.5172
3.2623
0.3395
0.9260
0.6872
6.0347
7
Discussion and Open Directions
We have established a unified geometric and concentration theory for finite symmetric Deter-
minantal Point Processes linking repulsion graph Laplacians, exponential-tilting DPP closure,
canonical-correlation Schur conditioning, and trace-Finsler stability on P++
n . Two natural open
directions emerge:
1. Non-symmetric DPPs. Determining whether an analogous repulsion-Laplacian decom-
position and signed/unsigned factor-of-2 variance dichotomy hold for non-symmetric DPPs
with skew-symmetric interaction components [3].
2. Trace-Finsler stability of k-DPPs. Characterizing the exact Hilbert-projective Lipschitz
constant of fixed-size k-DPPs (L 7→DPP(k)
L (L)) with respect to the k-th Ky Fan logarithmic
distance Pk
j=1 log µj −Pn
j=n−k+1 log µj.
8


0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
Spectral span λmax(K) −λmin(K)
0.0
0.1
0.2
0.3
0.4
0.5
Normalized variance VarDPP(Xf)/‖f‖2
2
(a) Sharp Factor-of-2 Signed vs. Unsigned Variance Law
Max signed variance max
‖f‖2 = 1Var(Xf)
Unsigned (f ≥0) variance Var(Xf)
Sharp signed ceiling 1/2 (attained on K = 1
211 ⊤)
Sharp unsigned ceiling 1/4 (factor-of-2 tighter)
−2
−1
0
1
2
Exponential tilt parameter θ
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
1.6
Centered CGF Λf(θ) −θ [Xf]
(b) Exponential-Tilting Sub-Gaussian Envelopes (‖f‖2 = 1)
Universal signed bound 1
4θ2‖f‖2
2 (σ2 = 1
2)
Exact signed CGF (f ∝(1, −1), K = 1
211 ⊤)
Universal unsigned bound 1
8θ2‖f‖2
2 (σ2 = 1
4)
Exact unsigned CGF (f ≥0, 2 × 2 L-ensemble)
Figure 1: (a) Normalized variance VarDPP(Xf)/∥f∥2
2 across 120 random DPPs (n = 8): worst-case
signed directions (red dots) saturate the sharp ceiling 1/2, while unsigned statistics f ≥0 (blue
triangles) stay strictly below 1/4 (exact factor-of-2 separation). (b) Centered CGF Λf(θ)−θ E[Xf]
(∥f∥2 = 1) compared with the universal signed (1
4θ2) and unsigned (1
8θ2) sub-Gaussian envelopes
from Theorem 3.1(b).
0
2
4
6
8
Trace-Finsler kernel distance d1(L1, L2) = ‖log(L−1/2
1
L2L−1/2
1
)‖S1
0
2
4
6
8
Hilbert projective distance dH(DPPL(L1), DPPL(L2))
(a) Exact Trace-Finsler Isometry & 1-Lipschitz Contraction
Exact 1-Lipschitz ceiling dH = d1(L1, L2)
Loewner-ordered non-commuting (dH = d1 exact)
Non-Loewner-ordered non-commuting (dH ≤d1)
0
2
4
6
8
Trace-Finsler kernel distance d1(L1, L2)
0.0
0.2
0.4
0.6
0.8
1.0
Total Variation distance ‖DPPL(L1) −DPPL(L2)‖TV
(b) Nonlinear Hyperbolic TV Perturbation Bound
Theorem 5.1 sharp TV envelope tanh(d1/4)
Linear tangent d1/4
Loewner-ordered non-commuting pairs
Non-Loewner-ordered non-commuting pairs
Figure 2: (a) Exact Hilbert–trace-Finsler isometry dH = d1 on Loewner-ordered non-commuting
pairs (red circles) versus contraction dH ≤d1 on non-Loewner-ordered non-commuting pairs
(blue squares) across n ∈{4, 5, 6}. (b) Sharp nonlinear Total Variation perturbation envelope
∥P1 −P2∥TV ≤tanh(d1(L1, L2)/4) versus its linear tangent d1/4.
9


Reproducibility and Open-Source Code
All exact enumeration benchmarks, tables, figures, and automated tests (4/4 pytest modules) are
openly archived under the MIT license at:
https://github.com/lluiseriksson/dpp-repulsion-geometry.
References
[1] R. Bhatia, Positive Definite Matrices, Princeton University Press, Princeton, NJ, 2007.
[2] J. Borcea, P. Brändén, and T. M. Liggett, Negative dependence and the geometry of polyno-
mials, J. Amer. Math. Soc. 22 (2009), 521–567.
[3] M. Gartrell, V.-E. Brunel, E. Dohmatob, and S. Krichene, Learning nonsymmetric determi-
nantal point processes, Adv. Neural Inf. Process. Syst. 32 (2019), 6718–6728.
[4] J. B. Hough, M. Krishnapur, Y. Peres, and B. Virág, Determinantal processes and indepen-
dence, Probab. Surv. 3 (2006), 206–229.
[5] A. Kulesza and B. Taskar, Determinantal point processes for machine learning, Found. Trends
Mach. Learn. 5 (2012), 123–286.
[6] R. Lyons, Determinantal probability measures, Publ. Math. Inst. Hautes Études Sci. 98 (2003),
167–212.
[7] O. Macchi, The coincidence approach to stochastic point processes, Adv. in Appl. Probab. 7
(1975), 83–122.
[8] R. Pemantle and Y. Peres, Concentration of Lipschitz functionals of determinantal and other
strong Rayleigh measures, Combin. Probab. Comput. 23 (2014), 140–160.
[9] A. Soshnikov, Determinantal random point fields, Russian Math. Surveys 55 (2000), 923–975.
10
