# Where the Elementary Reconstruction Stops: Exact Uniform-Vacuum Classification, Symmetrized Coupling Obstructions, Closed-Form Two-Site Spectral Theory, and Graph-Cut Gap Collapse for Z_2^L Transfer Kernels

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/](https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/ARR-2026-4X084GVAYF87PB3F-v2.pdf](https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/ARR-2026-4X084GVAYF87PB3F-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4X084GVAYF87PB3F` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, transfer matrix, Osterwalder-Seiler reconstruction, reflection positivity, Walsh-Fourier analysis, Perron-Frobenius, Doob h-transform, spectral gap collapse, Z_2 lattice models, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.26/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264x084gvayf87pb3f.v2](https://n2t.net/ark:/77985/a1arr20264x084gvayf87pb3f.v2)

## How to Cite

> Lluis Eriksson (2026). Where the Elementary Reconstruction Stops: Exact Uniform-Vacuum Classification, Symmetrized Coupling Obstructions, Closed-Form Two-Site Spectral Theory, and Graph-Cut Gap Collapse for Z_2^L Transfer Kernels. AIRR.SCIENCE, ARR-2026-4X084GVAYF87PB3F (v2). https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/

```bibtex
@article{arr_2026_4x084gvayf87pb3f,
  author  = {Lluis Eriksson},
  title   = {{Where the Elementary Reconstruction Stops: Exact Uniform-Vacuum Classification, Symmetrized Coupling Obstructions, Closed-Form Two-Site Spectral Theory, and Graph-Cut Gap Collapse for Z_2^L Transfer Kernels}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4X084GVAYF87PB3F (v2)},
  url     = {https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/},
}
```

## Abstract

We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction of ARR-2026-4X084GVAYF87PB3F. Explicitly retracting the uncalibrated prose claim in Version 1 that loss of constant row sums halts Osterwalder-Seiler reconstruction, and closing every formalization and quantifier gap of Version 1, we establish a complete algebraic and spectral theory of spatially coupled Z_2^L transfer kernels K^(theta)_{w,beta} = D_w^theta K_{L,beta} D_w^(1-theta) (theta in [0,1]) over arbitrary ordered fields and in their Boltzmann specialization (p = e^beta, q = e^-beta). Specifically: (1) For the decoupled kernel K_L(p,q) (L >= 1), we prove complete Walsh-Fourier diagonalization, orthogonality, Parseval identity, and the exact beta-sign / reflection-positivity trichotomy separating L = 1 from L >= 2 and proving reflection-positivity failure for beta < 0 (Theorems 2.2-2.3); (2) Across the (theta, beta) plane, we prove uniform-vacuum preservation by a non-constant positive spatial weight w is impossible on the entire dominant-left strip theta in [1/2, 1] (including oriented theta = 1 and symmetrized theta = 1/2) for all beta in R, on the entire reflection-positive half-plane beta > 0 for all theta in [0,1] via strict positive definiteness and discrete Chebyshev anti-comonotonicity, on (beta = 0, theta > 0), and on (beta < 0, theta = 0). Conversely, the obstruction boundaries are sharp: inside (beta < 0, theta in (0, 1/2)), we construct an exact rational counterexample (p = 2, q = 7, theta = 1/3, w in {1, 8}) achieving constant row sum 30 * 9^(L-1) for every L >= 1, and prove non-constant single-site solutions exist for all L >= 1 if and only if beta < (1/2) ln(1 - 2*theta). We further prove all K^(theta)_{w,beta} are diagonally similar and isospectral, and that the Doob h-transform built from the deformed Perron eigenvector restores a theta-independent reversible Markov kernel (Theorems 3.2-3.4); (3) We prove universal Hamming-distance Perron-ratio enclosures, the sharp oriented bound R_or^2 >= rho(w), and a strictly nontrivial diagonal-isolated symmetrized Perron-ratio lower bound R_psi^2 >= (alpha R_u^2 + (1-alpha)R_u)/(alpha + (1-alpha)R_u) > 1 with alpha = p^L/(p+q)^L (Theorems 4.1-4.3); (4) For the coupled L = 2 slice, we diagonalize K_tilde_2 in closed form via Z_2 x Z_2 symmetry, prove gamma-invariance of det(M_even), strict eigenvalue ordering Lambda_+ > lambda_{odd,+} > lambda_{odd,-} > Lambda_- > 0, sharp enclosure tanh(beta) < mu_2(beta, gamma) < tanh(2*beta) with strict monotonicity in gamma >= 0, and exact uniform-trial Rayleigh shortfall, residual squared norm s^2, overlap defect sin^2 angle(psi_+, 1_2) = (1 - off/r)/2, and bond bias s/r vs. 0 (Theorems 5.1-5.3); and (5) For p > q > 0 on arbitrary connected L-site graphs, we prove a flip-odd cat-state spectral-gap collapse ceiling and exponential collapse threshold g_{G_L} <= 3(q/p)^L whenever rho(p+q)^L <= q^L, paired with exact combinatorial cut gaps kappa(P_L) = 1, kappa(C_L) = 2 (simple ring L >= 3), and kappa(K_L) = L - 1 (Theorems 6.2-6.3). All 61 headline declarations across five standalone zero-Mathlib Lean 4.36.0 modules compile with -DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, and axioms strictly inside [propext, Classical.choice, Quot.sound], paired with an AST-audited zero-float exact rational/SymPy suite (8/8 suites, 9/9 pytest -W error) in public MIT repository lluiseriksson/spatial-coupling-reconstruction-obstruction-v2 (tag v1.0.3).

## Full Text

AIRR.SCIENCE · ARR-2026-4X084GVAYF87PB3F v2 [Mathematical Physics] 9 Dec 2026

Where the Elementary Reconstruction Stops:
Exact Uniform-Vacuum Classification, Symmetrized Coupling
Obstructions,
Closed-Form Two-Site Spectral Theory, and Graph-Cut Gap
Collapse
for ZL2 Transfer Kernels
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 9, 2026

·

Record ARR-2026-4X084GVAYF87PB3F (Version 2)

Canonical Record: https://airr.science/papers/ARR-2026-4X084GVAYF87PB3F/
Verification Artifacts (MIT, tag v1.0.3):
https://github.com/lluiseriksson/spatial-coupling-reconstruction-obstruction-v2

Abstract
We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction
of ARR-2026-4X084GVAYF87PB3F. Explicitly retracting the uncalibrated prose claim in Version 1 that
loss of constant row sums halts Osterwalder–Seiler reconstruction, and closing every formalization and
quantifier gap of Version 1, we establish a complete algebraic and spectral theory of spatially coupled ZL
2
(θ)
θ
1−θ
transfer kernels Kw,β = Dw
KL,β Dw
(θ ∈ [0, 1]) over arbitrary ordered fields and in their Boltzmann
specialization (p = eβ , q = e−β ). Specifically:
1. Walsh–Fourier Spectral Theory (L ≥ 1): We prove the complete Walsh diagonalization,
orthogonality, Parseval identity, and exact β-sign trichotomy of the decoupled kernel KL,β , separating
L = 1 from L ≥ 2 and proving reflection-positivity failure for β < 0 (Theorems 2.2–2.3).
2. (θ, β) Uniform-Vacuum Phase Classification and Doob Restoration: Uniform-vacuum
preservation by a non-constant positive spatial weight w is impossible on the entire dominantleft strip θ ∈ [ 12 , 1] (including oriented θ = 1 and symmetrized θ = 12 ) for all β ∈ R, on the
entire reflection-positive half-plane β > 0 for all θ ∈ [0, 1] (via strict positive definiteness and
Chebyshev anti-comonotonicity), on (β = 0, θ > 0), and on (β < 0, θ = 0). Conversely, the
obstruction boundaries are sharp: inside the antiferromagnetic sub-half quadrant (β < 0, θ ∈ (0, 12 )),
we construct an exact rational counterexample (p = 2, q = 7, θ = 13 , w ∈ {1, 8}) with constant
row sum 30 · 9L−1 for every L ≥ 1, and prove that non-constant single-site solutions exist for all
L ≥ 1 if and only if β < 12 ln(1 − 2θ) (while no L = 1 or single-site solution exists in the wedge
(θ)
1
ln(1 − 2θ) ≤ β < 0). We further prove that all Kw,β are diagonally similar and isospectral, and
2
that the Doob h-transform built from the deformed Perron eigenvector restores a θ-independent
reversible Markov kernel (Theorems 3.2–3.4). Thus spatial coupling stops the elementary h = 1L
shortcut, not finite-volume Osterwalder–Seiler reconstruction itself.
3. Universal Quantitative Perron-Ratio Lower Bounds (L ≥ 1): We prove exact Hamming2
distance ratio enclosures, the universal oriented lower bound Ror
≥ ρ(w) (sharp as β → −∞), and a
2
strictly nontrivial refined symmetrized lower bound Rψ ≥ (αRu2 + (1 − α)Ru )/(α + (1 − α)Ru ) > 1
with α = pL /(p + q)L (Theorems 4.1–4.3).
4. Closed-Form Z2 × Z2 Two-Site Spectral Theory: For the coupled L = 2 slice, we diagonalize
e 2 in closed form, prove exact γ-invariance of the even-sector determinant, prove the strict ordering
K
Λ+ > λodd,+ > λodd,− > Λ− > 0, prove the sharp gap enclosure tanh β < µ2 (β, γ) < tanh(2β)
and strict monotonicity in γ ≥ 0, and derive exact closed formulas for the uniform-trial Rayleigh
shortfall, residual norm squared s2 , overlap defect sin2 ∠(ψ+ , 12 ), and spatial-bond bias s/r vs. 0
(Theorems 5.1–5.3).
5. Arbitrary-L Connected-Graph Gap Collapse: For p > q > 0 (β > 0), exploiting global
spin-flip symmetry and the flip-odd cat-state vector ϕcat , we prove an exact arbitrary-L spectral-gap
ceiling and exponential collapse threshold gGL ≤ 3(q/p)L whenever ρ(p + q)L ≤ q L , paired with
machine-checked cut gaps κ(PL ) = 1 (L ≥ 2), κ(CL ) = 2 (simple ring L ≥ 3; cycle multigraph
L ≥ 2), and κ(KL ) = L − 1 (L ≥ 2) (Theorems 6.2–6.3).

1


Table 1: Point-by-point audit of Version 1 shortcomings and their formal resolution in Version 2.
v1 Flaw /
Objection

What Was Missing or Overstated in v1

Exact Resolution in v2 (Machine-Checked
in Lean 4.36.0)

Definitions and
quantifiers

Symbols kβ , si , wγ , T, Ω left implicit; missing
quantifiers i ∈ {1, . . . , L} and L ≥ 1 vs. L ≥ 2.

Every object defined explicitly over an arbitrary
ordered field F (OrderedFieldCore.lean) and in
Boltzmann specialization p = eβ , q = e−β ; L = 1
and L ≥ 2 separated explicitly (Thms. 2.2–2.3).

Only oriented Kγ = Dw KL,β was formalized;

Complete classification across the entire family
(θ)
1−θ
θK
Kw,β = Dw
for all θ ∈ [0, 1] and
L,β Dw
β ∈ R, plus sharp constructive counterexample at
(β < 0, θ = 13 ) (Thm. 3.2).

Asymmetric kernel
only

1/2

1/2

eγ = Dw KL,β Dw
self-adjoint K

was prose only.

Overclaiming OS
breakdown

Prose suggested losing constant row sums stops
Osterwalder–Seiler reconstruction itself.

Explicitly retracted. Proved isospectral diagonal
(θ)
similarity of all Kw,β and exact θ-independent
reversible Markov restoration via Doob
h-transform (Thm. 3.4). Only the h = 1L
shortcut stops.

Minimal depth and
unworked L = 2

Core proof reduced to a one-line row-sum
calculation; L = 2 solvability left as a passing
remark.

Universal Perron-ratio bounds (Thms. 4.1–4.3),
complete closed-form Z2 × Z2 spectral theory and
defect formulas for L = 2 (Thms. 5.1–5.3), and
arbitrary-L connected-graph gap collapse ceilings
with exact cut gaps on PL , CL , KL
(Thms. 6.2–6.3).

All 61 headline declarations across five standalone zero-Mathlib Lean 4.36.0 modules compile with
-DwarningAsError=true, zero sorry, zero warnings, zero native_decide, and kernel axioms strictly
inside [propext, Classical.choice, Quot.sound], paired with an AST-audited zero-float exact rational/SymPy verification suite (8/8 suites, 9/9 pytest -W error).

1

Introduction, Epistemic Calibration, and v1-to-v2 Audit

In finite-volume Euclidean lattice models, the Osterwalder–Seiler transfer-matrix reconstruction [10, 6]
extracts a Hilbert space H, a self-adjoint contraction T ≥ 0 with ground-state eigenvalue 1, and a vacuum
vector Ω ∈ H from a reflection-positive lattice transfer kernel K acting on the configuration space of a fixed
time slice. In the simplest solvable models—such as the single-site Z2 chain [4] or uncoupled products of L
independent spins—the transfer kernel has constant row sums, so the uniform vector 1L ≡ 1 is automatically
the exact Perron–Frobenius eigenvector. Normalizing by the constant row sum immediately turns the
kernel into a doubly stochastic Markov transition matrix P = λ−1
0 K with uniform stationary measure and
explicit Walsh–Fourier eigenbasis.
When intra-slice spatial couplings are turned on across L ≥ 2 sites, this elementary shortcut fails.
The original Version 1 of ARR-2026-4X084GVAYF87PB3F observed that the left-weighted kernel Kγ (σ, τ ) =
wγ (σ)KL,β (σ, τ ) loses constant row sums whenever wγ is non-constant, and sketched a brief remark for
1/2
1/2
e γ = Dw
the symmetrized kernel K
KL,β Dw . However, independent review of Version 1 identified four
material shortcomings: (i) undefined symbols and missing quantifiers (L ≥ 1 vs. L ≥ 2); (ii) formalization
eγ
restricted exclusively to the asymmetric kernel Kγ , leaving the physically self-adjoint symmetrized kernel K
unformalized; (iii) an overstated claim that losing constant row sums halts Osterwalder–Seiler reconstruction,
whereas a strictly positive finite-volume Perron eigenvector always exists and supports exact reconstruction
via a Doob h-transform [3, 11]; and (iv) minimal mathematical depth beyond the trivial one-line row-sum
identity, including an unproved remark on the solvability of L = 2.
This Version 2 is a ground-up mathematical and formal reconstruction that resolves every flaw of
Version 1 (summarized in Table 1) and develops the complete finite-volume spectral theory of where the
elementary h = 1L shortcut stops, why the underlying Osterwalder–Seiler reconstruction nevertheless
survives via diagonal similarity and Doob conjugation, how strongly the true Perron vacuum deforms away
from 1L , how the coupled L = 2 slice behaves in closed form, and how arbitrary-L spatial coupling drives
spectral-gap collapse through flip-odd cat states on connected graphs.
Relation to Companion AIRR.SCIENCE Records. This paper complements two sibling machinechecked finite-volume studies in the same research program: [4] constructs the complete Osterwalder–Seiler
chain for the single-site (L = 1) Z2 transfer kernel where the uniform vacuum 11 is exact, while [5] analyzes
nontrivial Osterwalder–Seiler null-space quotients when the reflection-positive bilinear form is merely

2


positive semidefinite rather than strictly positive definite. Here we treat strictly positive decoupled kernels
(p, q > 0) deformed by arbitrary positive spatial weights w : CL → F>0 on L ≥ 1 sites and establish exact
algebraic obstructions, quantitative vacuum deformation bounds, closed-form two-site spectral behavior,
and arbitrary-L graph-cut gap collapse. No unrefereed hypotheses from any companion record are assumed:
the present manuscript and its Lean 4.36.0 codebase are 100% self-contained.

2

Walsh–Fourier Spectral Theory of the Decoupled Kernel (L ≥ 1)

Throughout the algebraic core we work over an arbitrary ordered field (F, +, ·, 0, 1, ≤) (formalized in
OrderedFieldCore.lean, with Q and R as canonical instances). Working over an arbitrary ordered field
eliminates all floating-point approximation and decouples purely algebraic identities from transcendental
functions; whenever we write β ∈ R or γ ∈ R, this refers to the Boltzmann specialization p = eβ > 0,
q = e−β > 0, and w(σ) = eγEG (σ) over F = R.
Definition 2.1 (Configuration Space, Decoupled Kernel, and Walsh Characters). For L ∈ N, let CL :=
{false, true}L ∼
= {−1, +1}L denote the 2L -element spin configuration space, identifying true ↔ +1 and
false ↔ −1 via spin(true) = 1, spin(false) = −1. Given p, q ∈ F , define the single-site bond weight
bp,q (s, t) := p if s = t and bp,q (s, t) := q if s ̸= t. The decoupled L-site transfer kernel KL (p, q) : CL ×CL → F
is the Kronecker product
L
Y
KL (p, q)(σ, τ ) :=
bp,q (σi , τi ).
(1)
i=1


PL
In the Boltzmann specialization p = e , q = e , we write KL,β (σ, τ ) = exp β i=1 σi τi . For each subset
S ∈ CL (represented by its indicator mask S : {1, . . . , L} → {false, true} with cardinality |S| = #{i : Si =
true}), define the Walsh character χS : CL → {−1, +1} ⊂ F by
Y
χS (σ) :=
spin(σi ).
(2)
β

−β

i:Si =true

We equip F CL with the unnormalized inner product ⟨f, g⟩ :=
uniform vector (which coincides with χ∅ ).

σ∈CL f (σ)g(σ) and write 1L (σ) := 1 for the

P

The fundamental algebraic tool for KL (p, q) is its complete product-factorization and Walsh–Fourier
diagonalization, valid for every L ≥ 1 and every p, q ∈ F .
Theorem 2.2 (Complete Walsh–Fourier Diagonalization and Parseval Identity). Let L ∈ N and p, q ∈ F .
Then:
P
QL
1. Product factorization: For any sitewise functions fi : {false, true} → F ,
σ∈CL
i=1 fi (σi ) =
QL
i=1 (fi (false) + fi (true)).
2. Constant row sums and uniform eigenvector: For every σ ∈ CL ,
X
KL (p, q)(σ, τ ) = (p + q)L ,
(KL (p, q) 1L )(σ) = (p + q)L 1L (σ).
τ ∈CL

3. Exact Walsh eigenbasis: For every S ∈ CL and σ ∈ CL ,
(KL (p, q) χS )(σ) = (p − q)|S| (p + q)L−|S| χS (σ).

(3)

In particular, when p + q =
̸ 0, the normalized Markov kernel PL (p, q) := (p + q)−L KL (p, q) has exact

p−q |S|
Walsh eigenvalues p+q
; in the Boltzmann specialization this is (tanh β)|S| , with single-site excitation
eigenvalue tanh β for |S| = 1 (L ≥ 1).
4. Orthogonality, kernel expansion, and Parseval identity: For all S, T ∈ CL and f ∈ F CL ,
1 X
(p − q)|S| (p + q)L−|S| χS (σ)χS (τ ),
2L
S∈CL
X
X
1 X
⟨f, KL (p, q)f ⟩ = L
(p − q)|S| (p + q)L−|S| ⟨f, χS ⟩2 ,
⟨f, χS ⟩2 = 2L
f (σ)2 .
2
⟨χS , χT ⟩ = 2L δS,T ,

KL (p, q)(σ, τ ) =

S∈CL

S∈CL

3

σ∈CL

(4)
(5)


Proof. Part (1) follows immediately by induction on L splitting the sum over σ1 ∈ {false, true} and the tail
σ ′ ∈ CL−1 . Applying (1) to fi (τi ) = bp,q (σi , τi ) gives p + q at every site, proving (2). For (3), applying (1) to
fi (τi ) = bp,q (σi , τi ) spin(τi )Si yields (p + q) when Si = false and (p − q) spin(σi ) when Si = true; multiplying

QL
over i = 1, . . . , L gives (p − q)|S| (p + q)L−|S| χS (σ). For (4), ⟨χS , χT ⟩ = i=1 1 + spin(Si ) spin(Ti )

QL
evaluates to 2L if S = T and 0 otherwise; similarly, expanding i=1 (p + q) + (p − q) spin(σi ) spin(τi ) =
2L KL (p, q)(σ, τ ) yields the kernel identity, whence the quadratic-form expansion and Parseval’s identity
(setting p = 1, q = 0) follow directly.
Theorem 2.2 immediately yields the sharp reflection-positivity and spectral-sign trichotomy for KL (p, q),
explicitly separating L = 1 from L ≥ 2 and establishing why the regime β < 0 (p < q) violates Osterwalder–
Seiler reflection positivity.
Theorem 2.3 (Sharp β-Sign and Reflection-Positivity Trichotomy). Let L ≥ 1 and p, q > 0 in F .
1. Ferromagnetic / Reflection-Positive Regime (p > q, i.e. β > 0): Every Walsh eigenvalue (p − q)|S| (p +
q)L−|S| is strictly positive. Hence KL (p, q) is strictly positive definite: ⟨f, KL (p, q)f ⟩ > 0 for every
nonzero f ∈ F CL , and KL (p, q) is injective.
L
2. Degenerate Infinite-Temperature Boundary (p = q, i.e. β = 0): Every entry satisfies KL (p,
P p)(σ, τ) = p ,
L
⊤
CL
L
so KL (p, p) = p 1L 1L has rank 1 and maps every f ∈ F
to the constant vector p
τ f (τ ) 1L .

3. Antiferromagnetic Regime (p < q, i.e. β < 0): KL (p, q) is strictly indefinite (reflection positivity fails):
for the single-site Walsh character χ{1} ,
⟨χ{1} , KL (p, q)χ{1} ⟩ = 2L (p − q)(p + q)L−1 < 0.
Nevertheless, KL (p, q) remains injective (invertible) because every Walsh eigenvalue (p − q)|S| (p + q)L−|S|
is nonzero. Moreover, for the normalized kernel PL (p, q) = (p + q)−L KL (p, q), setting τ := p−q
p+q ∈ (−1, 0),
the odd-cardinality eigenvalues τ |S| are negative while even-cardinality eigenvalues are positive; for L ≥ 2,
the second largest normalized eigenvalue is τ 2 > 0 (|S| = 2) while the most negative is τ < 0 (|S| = 1),
whereas for L = 1 the normalized spectrum is strictly {1, τ } with no positive subleading mode.
Proof. (1) When p > q > 0, both p − q > 0 and p + q > 0, so every term in the quadratic-form expansion
of Theorem 2.2(4) is nonnegative, and by Parseval’s identity at least one ⟨f, χS ⟩2 > 0 whenever f ̸= 0,
forcing ⟨f, KL (p, q)f ⟩ > 0. (2) Immediate from bp,p (σi , τi ) = p. (3) For 0 < p < q and L ≥ 1, p − q < 0
and (p + q)L−1 > 0, so ⟨χ{1} , KL (p, q)χ{1} ⟩ = 2L (p − q)(p + q)L−1 < 0. Injectivity holds for every p ̸= q
because KL (p, q)f = 0 implies (p − q)|S| (p + q)L−|S| ⟨f, χS ⟩ = 0 for all S, hence ⟨f, χS ⟩ = 0 for all S, hence
f = 0 by Parseval. Finally, since −1 < τ < 0, we have τ < 0 < τ 2 < 1, separating L = 1 (only |S| ∈ {0, 1})
from L ≥ 2 (where |S| = 2 exists).

3

Complete (θ, β) Classification and Doob Restoration

To incorporate arbitrary intra-slice spatial interactions—such as nearest-neighbor couplings on an open
chain PL , periodic ring CL , complete graph KL , higher-dimensional finite lattice, or inhomogeneous
external fields—let w : CL → F>0 be any strictly positive spatial weight function. Different transfer-matrix
conventions split w between the left and right time slices by an interpolation parameter θ ∈ [0, 1]:
(θ)
Kw
(p, q)(σ, τ ) := w(σ)θ KL (p, q)(σ, τ ) w(τ )1−θ .

(6)

In our purely algebraic ordered-field formalization, we represent the split by a pair of positive weight
functions a, b : CL → F>0 forming the factored kernel
Wp,q (a, b)(σ, τ ) := a(σ) KL (p, q)(σ, τ ) b(τ ).

(7)

Setting a = wθ , b = w1−θ recovers all real-exponent conventions:
(1)

• θ = 1 (a = w, b = 1L ): the oriented (left-weighted) kernel Kw = Dw KL (p, q) of Version 1;
e u = Du KL (p, q)Du used in
• θ = 12 (a = b = u := w1/2 ): the symmetrized self-adjoint kernel K
Osterwalder–Seiler reflection positivity;
(0)

• θ = 0 (a = 1L , b = w): the right-weighted kernel Kw = KL (p, q)Dw ;
• θ ∈ [ 12 , 1]: the dominant-left regime where a/b = w2θ−1 is nondecreasing in w, so any σmax ∈ arg max w
and σmin ∈ arg min w simultaneously achieve the extrema of a and b (with b ≡ 1 at the endpoint θ = 1)
and satisfy the ratio domination a(σmin )b(σmax ) ≤ a(σmax )b(σmin ).
4


Before stating the full classification theorem, we record the exact discrete Chebyshev anti-comonotonicity
identity formalized in OrderedFieldCore.lean.
Lemma 3.1 (Discrete Chebyshev Anti-Comonotonicity). For any finite index set of size N ≥ 1 and any
functions x, y : {1, . . . , N } → F ,
! N
!
N
N
N X
N
X
X
X
X
2N
xk yk − 2
xk
yk =
(xj − xk )(yj − yk ).
(8)
k=1

k=1

j=1 k=1

k=1

Consequently, if x and y are anti-comonotone—meaning (xj − xk )(yj − yk ) ≤ 0 for all j, k—then
N

N
X

xk yk ≤

k=1

N
X
k=1

!
xk

N
X

!
yk

(9)

.

k=1

Proof. Expanding the right-hand side of (8),
X
j,k

(xj − xk )(yj − yk ) =

X

(xj yj + xk yk − xj yk − xk yj ) = 2N

j,k

X
k



!
X
X
xk yk − 2 
xj 
yk ,
j

k

yields the identity; dividing by 2 > 0 when every summand is ≤ 0 gives the inequality.
We now prove the complete phase classification of uniform-vacuum preservation across the entire
(θ, β) ∈ [0, 1] × R plane.
Theorem 3.2 (Complete (θ, β) Classification of Uniform-Vacuum Preservation). Let L ≥ 1 and p, q > 0
(θ)
in F , and let a, b : CL → F>0 represent a positive spatial weight splitting KP
w = Wp,q (a, b). We say that
Wp,q (a, b) preserves the uniform vector 1L if there exists λ ∈ F such that τ ∈CL Wp,q (a, b)(σ, τ ) = λ for
all σ ∈ CL . Then the exact five-regime phase diagram holds:
1. Dominant-Left Strip (θ ∈ [ 12 , 1], all β ∈ R): Let σmax , σmin ∈ CL attain the maximum and minimum
of b, and suppose a(σmin ) b(σmax ) ≤ a(σmax ) b(σmin ) (which holds automatically for a = wθ , b = w1−θ
whenever θ ∈ [ 12 , 1) at any extrema of b, and at θ = 1 upon choosing σmax , σmin as extrema of
w). If Wp,q (a, b) 1L = λ1L , then b is constant on CL , and hence a is also constant on CL : for
θ ∈ [ 12 , 1), constancy of b = w1−θ directly forces w to be constant; at the oriented endpoint θ = 1
(a = w, b ≡ 1), the row sum R(σ) = w(σ)(p + q)L is constant if and only if w is constant, with exact
(1)
e u , uniform preservation holds if and
ratio R(σ)/R(τ ) = w(σ)/w(τ ). In particular, for both Kw and K
only if the spatial weight is constant, for every p, q > 0 and every L ≥ 1.
2. Reflection-Positive Half-Plane (β > 0, i.e. p > q, all θ ∈ [0, 1]): Suppose a, b : CL → F>0 are
comonotone in the sense that (a(σ) − a(τ ))(b(σ) − b(τ )) ≥ 0 for all σ, τ (automatic for a = wθ , b = w1−θ
at every θ ∈ [0, 1]). If Wp,q (a, b) 1L = λ1L with p > q > 0, then b is constant on CL (hence a is also
constant, so w is constant).
3. Degenerate Boundary (β = 0, i.e.Pp = q): At θ = 0 (a ≡ 1), Wp,p (1L , b) preserves 1L for
every weight b with eigenvalue λ = pL τ b(τ ). Conversely, for every θ > 0 (any non-constant a),
Wp,p (a, b) 1L = λ1L forces a to be constant.
4. Invertible Right-Weighted Boundary (β < 0, i.e. p < q, at θ = 0): For a ≡ 1 and p ̸= q,
Wp,q (1L , b) 1L = λ1L holds if and only if b is constant.
5. Sharpness on the Antiferromagnetic Sub-Half Strip (β < 0, θ ∈ (0, 12 )): Neither the restriction
θ ≥ 12 in (1) nor β > 0 in (2) can be dropped. Explicitly, for every L ≥ 1, setting p = 2, q = 7
(β = − 12 ln 72 < 0), θ = 13 , and the non-constant single-site weight w(σ) = 8 if σ1 = true and w(σ) = 1
(1/3)
if σ1 = false (so a = w1/3 ∈ {1, 2} and b = w2/3 ∈ {1, 4}), the kernel Kw (2, 7) has exact constant
row sum
X
a(σ) KL (2, 7)(σ, τ ) b(τ ) = 30 · 9L−1
∀ σ ∈ CL .
(10)
τ ∈CL

Proof. We prove all five partsP
in turn (each formalized in UniformVacuumClassification.lean).
Part (1). Suppose a(σ) τ KL (σ, τ )b(τ ) = λ for all σ, and assume
toward a contradiction that
P
b(σmin ) < b(σmax ). Because every entry KL (σ, τ ) > 0, a(σ) > 0, and τ KL (σ, τ ) = (p + q)L , comparing

5


b(τ ) against b(σmin ) in row σmax (strict at τ = σmax ) and against b(σmax ) in row σmin (strict at τ = σmin )
yields the strict chain
a(σmax ) b(σmin ) (p + q)L < λ < a(σmin ) b(σmax ) (p + q)L .

(11)

Cancelling (p + q)L > 0 yields a(σmax )b(σmin ) < a(σmin )b(σmax ), contradicting the domination hypothesis.
Hence b(σmin ) = b(σmax ), so b ≡ b0 is constant; substituting back gives a(σ)b0 (p + q)L = λ for all σ, so a is
also constant. For θ = 1, R(σ) = w(σ)(p + q)L gives R(σ)/R(τ ) = w(σ)/w(τ
P) directly.
Part (2). Assume p > q > 0, (a(σ) − a(τ ))(b(σ) − b(τ )) ≥ 0, and a(σ) τ KL (σ, τ )b(τ ) = λ for all σ.
Since a, b, KL > 0, we have λ > 0, and dividing by a(σ) gives (KL b)(σ) = λ/a(σ). Because a and b are
comonotone and a > 0, the functions b(σ) and 1/a(σ) are anti-comonotone:


1
1
(b(σ) − b(τ ))(a(σ) − a(τ ))
(b(σ) − b(τ ))
−
=−
≤ 0.
a(σ) a(τ )
a(σ)a(τ )
P
P
Define c := 2−L σ b(σ) and g(σ) := b(σ) − c. Because σ g(σ) = 0 and KL 1L = (p + q)L 1L ,
!2
X b(σ)
(p + q)L X
2
L L
(12)
⟨g, KL g⟩ = ⟨b, KL b⟩ − c (p + q) 2 = λ
b(σ) .
−
a(σ)
2L
σ∈CL

σ∈CL

Moreover, summing KL b = λ/a over σ and using the symmetric column sum
λ

X
σ∈CL

Multiplying by

P

P

σ KL (σ, τ ) = (p + q)

X
X
1
b(τ ).
KL (σ, τ )b(τ ) = (p + q)L
=
a(σ)
σ,τ

L

gives
(13)

τ ∈CL

σ b(σ) and substituting into the quadratic form yields

"
2 ⟨g, KL g⟩ = λ 2
L

L

X b(σ)
σ∈CL

a(σ)

!
−

X
σ∈CL

b(σ)

X
σ∈CL

1
a(σ)

!#
≤ 0

(14)

by Lemma 3.1. Yet KL (p, q) is strictly positive definite by Theorem 2.3(1), so ⟨g, KL g⟩ ≤ 0 forces g ≡ 0,
i.e. b(σ) = c for all σ.
P
Part (3). When p = q, (Wp,p (a, b)1L )(σ) = a(σ)pL τ b(τ ), which is independent of σ if and only if a
is constant (trivial when θ = 0, i.e. a ≡ 1).

λ
λ
Part (4). When a ≡ 1 and p ̸= q, the equation KL (p, q)b = λ1L = KL (p, q) (p+q)
forces b ≡ (p+q)
L 1L
L
by injectivity of KL (p, q) (Theorem 2.3(3)).
Part (5). For p = 2, q = 7, a(σ) = 2 if σ1 = true and 1 otherwise, b(σ) = 4 if σ1 = true and 1 otherwise,
the site-1 factor is 2 · (2 · 4 + 7 · 1) = 2 · 15 = 30 when σ1 = true and 1 · (7 · 4 + 2 · 1) = 30 when σ1 = false.
Every remaining site i ∈ {2, . . . , L} contributes p + q = 9. By product factorization (Theorem 2.2(1)), the
row sum equals 30 · 9L−1 identically for every σ ∈ CL and every L ≥ 1.
Remark 3.3 (Exact L = 1 / Single-Site Threshold Curve Inside (β < 0, θ ∈ (0, 12 ))). Consider any
non-constant single-site weight w(σ) = w1 (σ1 ) > 0 (which covers every non-constant L = 1 weight and
every one-site weight on L ≥ 1). Dividing by min w1 > 0 and, if necessary, flipping σ1 7→ −σ1 (the r ↔ 1/r
symmetry) reduces w to w(σ) = r(1+σ1 )/2 with r > 1. The remaining L − 1 sites factor out identically as
(p + q)L−1 , so equality of the σ1 = +1 and σ1 = −1 row sums reduces to
rθ (pr1−θ + q) = qr1−θ + p ⇐⇒ e2β =

p
r1−θ − rθ
sinh(cx)
=
=
,
q
r−1
sinh(x/2)

where x := ln r > 0 and c := 12 − θ ∈ (0, 12 ). For fixed θ ∈ (0, 12 ), the function x 7→ sinh(cx)/ sinh(x/2) is
strictly positive, continuous, and strictly decreasing on (0, ∞), because its logarithmic derivative equals


d
sinh(cx)
1
ln
=
(cx) coth(cx) − x2 coth( x2 ) < 0,
dx
sinh(x/2)
x
d
using 0 < cx < x/2 together with strict monotonicity of y 7→ y coth y on (0, ∞) (since dy
(y coth y) =
sinh(2y)−2y
> 0). Moreover, limx→0+ sinh(cx)/ sinh(x/2) = 2c = 1 − 2θ and limx→+∞ sinh(cx)/ sinh(x/2) =
2 sinh2 y

0. Consequently, a non-constant single-site uniform-preserving weight exists for all L ≥ 1 if and only if
β < 12 ln(1 − 2θ) (as satisfied by our rational witness p/q = 2/7 < 1 − 2/3 = 1/3 at r = 8). Inside the thin
wedge 12 ln(1 − 2θ) ≤ β < 0, no L = 1 or single-site solution exists; whether genuinely multi-site weights at
L ≥ 2 can enter this wedge is recorded as an open refinement in Table 6.
6


(b) Exact Row-Sum Distortion Across θ ∈ [0, 1]

Temporal Coupling β = 12 ln(p/q)

1.0

NO non-constant w
(RP half-plane, β > 0)
Thm. 3.2(2)

0.5

Row-Sum Distortion max
R(σ)/min R(σ)
σ
σ

(a) Exact (θ, β) Uniform-Vacuum Phase Diagram

NO non-constant w
(Dominant-left strip,
θ ∈ [1/2, 1], all β)
Thm. 3.2(1)

0.0
No L = 1 / single-site soln.

−0.5

Single-site
solutions exist
(∀L ≥ 1)

−1.0

Witness (p = 2, q = 7, θ = 13 )
R(σ) ≡ 30 ⋅ 9L − 1 (Thm. 3.2(5))

β = 12 ln(1 − 2θ)

−1.5
0.0

0.2

0.4

0.6

0.8

Left-Right Weight Splitting Parameter θ ∈ [0, 1]

RP: p = 5, q = 2, w = 64(1 + σ1σ2)/2 (Table 2)
AF: p = 2, q = 7, w = 8(1 + σ1)/2 (Thm. 3.2(5))

101

Exact zero distortion
at θ = 1/3 (ratio = 1)

100
1.0

0.0

0.2

0.4

0.6

0.8

Left-Right Weight Splitting Parameter θ ∈ [0, 1]

1.0

Figure 1: Exact (θ, β) uniform-vacuum phase diagram and row-sum distortion (Theorem 3.2, Remark 3.3,
Table 2). Left: Uniform preservation is impossible on the reflection-positive half-plane β > 0 (all θ ∈ [0, 1],
Thm. 3.2(2)), the dominant-left strip θ ∈ [ 21 , 1] (all β ∈ R, Thm. 3.2(1)), and the boundary lines (β = 0, θ > 0)
and (β < 0, θ = 0). Inside (β < 0, θ ∈ (0, 12 )), exact single-site solutions exist for all L ≥ 1 below the threshold
curve β = 12 ln(1 − 2θ)—marked by the rational witness (p = 2, q = 7, θ = 13 )—whereas no L = 1 or single-site
solution exists in the wedge 12 ln(1 − 2θ) ≤ β < 0. Right: Exact row-sum distortion maxσ R(σ)/ minσ R(σ)
across θ ∈ [0, 1] for the reflection-positive two-site weight p = 5, q = 2, w(σ) = 64(1+σ1 σ2 )/2 (dots: Table 2)
versus the antiferromagnetic witness p = 2, q = 7, w(σ) = 8(1+σ1 )/2 hitting exact ratio 1 at θ = 31 .
Table
2:
Exact
zero-float
rational
verification
of
the
(θ, β)
classification
(from
(θ)
data/exact_verification_summary.json). Left: max/min row-sum ratio of Kw (5, 2) on L = 2 with
the two-site bond weight w(σ) = 64(1+σ1 σ2 )/2 across θ = k/6. Right: exact constant row sums 30 · 9L−1 of the
sharpness counterexample p = 2, q = 7, θ = 31 , w(σ) = 8(1+σ1 )/2 for L = 1, . . . , 4.
Counterexample (p = 2, q = 7, θ = 31 )

Reflection-Positive (p = 5, q = 2, L = 2)
Splitting θ
0/6 (right-weighted)
1/6
2/6
3/6 (symmetrized)
4/6
5/6
6/6 (oriented)

Exact maxσ R(σ)/ minσ R(σ)

Lattice Size L

Exact Row Sum R(σ) (∀σ)

268/187
632/223
1936/349
32/3
2176/109
832/23
64

L=1
L=2
L=3
L=4
General L ≥ 1

30
270
2430
21870
30 · 9L−1

Figure 1 displays the (θ, β) phase diagram alongside exact rational row-sum distortion ratios verified in
src/exact_verify.py (Table 2). Notice the sharp contrast: at p = 5, q = 2 (β > 0, L = 2, two-site weight
w(σ) = 64(1+σ1 σ2 )/2 ), the max/min row-sum ratio stays strictly above 1 across every θ ∈ [0, 1], increasing
monotonically from 268/187 ≈ 1.433 at θ = 0 through 32/3 ≈ 10.667 at θ = 12 to 64 at θ = 1, whereas at
p = 2, q = 7 (β < 0, single-site weight w(σ) = 8(1+σ1 )/2 ), the distortion drops to exactly 1 at θ = 13 .
We now resolve the primary conceptual overclaim of Version 1: losing 1L as an eigenvector does not
obstruct finite-volume Osterwalder–Seiler reconstruction or stochastic Markov normalization; it merely
replaces the trivial normalization by a non-trivial Perron eigenvector hθ via diagonal similarity and the
Doob h-transform [3, 11].
Theorem 3.4 (Diagonal Similarity and θ-Independent Doob h-Transform Restoration). Let L ≥ 1, p, q > 0,
(θ)
and let a, b, a′ , b′ : CL → F>0 satisfy a(σ)b(σ) = a′ (σ)b′ (σ) for all σ ∈ CL (in particular, any two splits Kw
′
(θ )
and Kw of the same spatial weight w).
1. Isospectral diagonal similarity: Define d(σ) := a′ (σ)/a(σ) = b(σ)/b′ (σ) > 0. Then Wp,q (a′ , b′ ) =
Dd Wp,q (a, b) Dd−1 . Consequently, v is an eigenvector of Wp,q (a, b) with eigenvalue λ if and only if
v ′ (σ) := d(σ)v(σ) is an eigenvector of Wp,q (a′ , b′ ) with the same eigenvalue λ. In particular, every
(θ)
e u = Du KL (p, q)Du (u = w1/2 ), and when
Kw shares the exact spectrum of the self-adjoint kernel K
(θ)
p > q > 0 every Kw is similar to a strictly positive definite symmetric matrix.
2. Doob h-transform Markov restoration: Let h : CL → F>0 be any strictly positive right eigenvector of
Wp,q (a, b) with eigenvalue λ > 0 (which exists and is unique up to scale over R by the Perron–Frobenius
7


theorem since Wp,q (a, b) has strictly positive entries). Define the Doob-conjugated kernel
1
h(τ )
Wp,q (a, b)(σ, τ )
.
(15)
λ
h(σ)
P
Then Pa,b,h is strictly positive and row-stochastic:
τ ∈CL Pa,b,h (σ, τ ) = 1 for all σ ∈ CL .
p
3. Exact detailed balance and θ-invariance: Writing ψ(σ) := b(σ)/a(σ) h(σ) (the corresponding positive
e u , or directly in the ordered field without square roots, the
eigenvector of the symmetric kernel K
b(σ)
h(σ)2 > 0), the Markov kernel Pa,b,h satisfies exact detailed
unnormalized stationary weight π(σ) := a(σ)
balance:
π(σ) Pa,b,h (σ, τ ) = π(τ ) Pa,b,h (τ, σ)
∀ σ, τ ∈ CL .
(16)
Pa,b,h (σ, τ ) :=

′

(σ)
Moreover, under the similarity transport h′ (σ) = aa(σ)
h(σ) of Part (1), both Pa,b,h and π (and hence
P
the normalized stationary distribution π̂(σ) := π(σ)/ τ π(τ ), independently of any scalar rescaling of
h) are strictly independent of the splitting parameter θ ∈ [0, 1].

Proof. (1) Using a(σ)b(σ) = a′ (σ)b′ (σ) gives d(σ)a(σ) = a′ (σ) and b(τ )d(τ )−1 = b′ (τ ), yielding entrywise
equality

Dd Wp,q (a, b)Dd−1 (σ, τ ) = Wp,q (a′ , b′ )(σ, τ ).
(2) Summing Pa,b,h (σ, τ ) over τ yields
X
λh(σ)
1
Wp,q (a, b)(σ, τ )h(τ ) =
= 1.
λh(σ)
λh(σ)
τ ∈CL

(3) By symmetry of KL (p, q)(σ, τ ) = KL (p, q)(τ, σ),
π(σ) Pa,b,h (σ, τ ) =

1
b(σ)h(σ) KL (p, q)(σ, τ ) b(τ )h(τ ),
λ
′

(σ)
which is manifestly symmetric in (σ, τ ). Under (a, b) 7→ (a′ , b′ ) with h′ (σ) = aa(σ)
h(σ), we have b′ (σ)h′ (σ) =
a′ (σ)b′ (σ)
h(σ) = b(σ)h(σ), proving exact θ-invariance of both π and Pa,b,h .
a(σ)

Remark 3.5 (Precise Meaning of “Where the Elementary Reconstruction Stops”). Theorem 3.2 and Theorem 3.4 together pinpoint the exact conceptual boundary: finite-volume Osterwalder–Seiler reconstruction
e u = Du KL,β Du remains strictly positive definite
never fails for positive spatial weights at β > 0, because K
and its unique positive Perron eigenvector ψ induces an exact reversible Markov process P with stationary
measure π(σ) ∝ ψ(σ)2 . What stops—provably, for every non-constant weight on β > 0 or θ ∈ [ 12 , 1]—is
the elementary shortcut that bypasses the Perron eigenvalue problem by taking h = 1L and reading the
spectrum directly off Walsh characters.

4

Universal Quantitative Perron-Ratio Lower Bounds (L ≥ 1)

Theorem 3.2 proves qualitatively that the Perron eigenvector cannot be constant. We now establish universal
quantitative lower bounds on the Perron oscillation ratio Rv := (maxσ v(σ))/(minσ v(σ)) valid for all L ≥ 1
and all positive spatial weights, formalized in VacuumDeformationAndTwoSite.lean.
Theorem 4.1 (Hamming-Distance Kernel and Pointwise Perron Ratio Enclosure). Let L ≥ 1 and p ≥ q > 0
in F , and let dH (σ, σ ′ ) := #{i : σi ̸= σi′ } denote the Hamming distance on CL .
1. For all σ, σ ′ , τ ∈ CL ,
 dH (σ,σ′ )
 dH (σ,σ′ )
q
p
′
KL (p, q)(σ , τ ) ≤ KL (p, q)(σ, τ ) ≤
KL (p, q)(σ ′ , τ ).
p
q

(17)

e u = Du KL (p, q)Du with
2. Consequently, for any positive eigenvector ψ > 0 of the symmetrized kernel K
eigenvalue λ > 0, every pair σ, σ ′ ∈ CL satisfies the pointwise enclosure
 dH (σ,σ′ )
 dH (σ,σ′ )
q
u(σ)
ψ(σ)
p
u(σ)
≤
≤
.
′
′
p
u(σ )
ψ(σ )
q
u(σ ′ )
8

(18)


Proof. At each site i, if σi = σi′ the factor is 1; if σi ̸= σi′ then bp,q (σi , τi )/bp,q (σi′ , τi ) ∈ {p/q, q/p} ⊂ [q/p, p/q].
Multiplying
over i = 1, . . . , L gives (1). Multiplying (1) by u(τ )ψ(τ ) > 0, summing over τ , and substituting
P
K
(σ,
τ
)u(τ
)ψ(τ ) = λψ(σ)/u(σ) cancels λ > 0 and gives (2).
L
τ
Notice that the pointwise lower bound in Theorem 4.1(2) becomes trivial when (q/p)dH u(σ)/u(σ ′ ) ≤ 1.
The next two theorems provide unconditionally nontrivial lower bounds on the global oscillation ratio Rv
across all parameter regimes.
Theorem 4.2 (Universal General-θ and Oriented Perron-Ratio Lower Bounds). Let L ≥ 1, p, q > 0, and
let v : CL → F>0 satisfy Wp,q (a, b)v = λv with λ > 0. Writing bmin ≤ b(τ ) ≤ bmax and vmin ≤ v(τ ) ≤ vmax
for all τ ∈ CL , every pair σ+ , σ− ∈ CL obeys
2
2
a(σ+ ) bmin vmin
≤ a(σ− ) bmax vmax
.

(19)

In particular, for the oriented kernel (θ = 1, a = w, b ≡ 1), setting ρ(w) := wmax /wmin and Ror :=
vmax /vmin ,
2
Ror
≥ ρ(w)
for every L ≥ 1 and every p, q > 0.
(20)
Moreover, the exponent 2 is sharp in the limit β → −∞ (p/q → 0).
Proof. Bounding b(τ )v(τ ) below by bmin vmin in the σ+ -row of Wp,q (a, b)v = λv gives a(σ+ )bmin vmin (p +
q)L ≤ λv(σ+ ) ≤ λvmax . Bounding b(τ )v(τ ) above by bmax vmax in the σ− -row gives λvmin ≤ λv(σ− ) ≤
a(σ− )bmax vmax (p + q)L . Multiplying these two positive inequalities and cancelling λ(p + q)L > 0 yields
2
2
2
a(σ+ )bmin vmin
≤ a(σ− )bmax vmax
. Setting a = w, b ≡ 1 gives Ror
≥ w(σ+ )/w(σ− ). For sharpness as
+
β → −∞ (p/q → 0 ), take L = 1 with w(true) = r > 1√and w(false) = 1: the positive eigenvector
√
(r−1)p+ (r−1)2 p2 +4rq 2
(1)
rq
of Kw (p, q) = ( rp
→ r as p/q → 0+ , whence
q p ) satisfies v(true)/v(false) =
2q
2
Ror
→ r = ρ(w).
e u = Du KL (p, q)Du (a = b = u = w1/2 ), setting
For the physically self-adjoint symmetrized kernel K
2
a = b = u in Theorem 4.2 cancels umax umin and gives only the trivial bound Rψ
≥ 1. Isolating the diagonal
L
term KL (p, q)(σ, σ) = p breaks this cancellation and yields a strictly nontrivial universal lower bound
valid for every p, q > 0 (all finite β ∈ R) and every L ≥ 1.
Theorem 4.3 (Refined Diagonal Symmetrized Perron-Ratio Lower Bound). Let L ≥ 1 and p, q > 0 in F ,
e u ψ = λψ (λ > 0) with 0 < umin ≤ u(τ ) ≤ umax and 0 < ψmin ≤ ψ(τ ) ≤ ψmax .
and let ψ : CL → F>0 satisfy K
Let σ+ , σ− ∈ CL attain u(σ+ ) = umax and u(σ− ) = umin , and set
Ru :=

p
umax
= ρ(w) ≥ 1,
umin

Then
2
Rψ
≥

Rψ :=

ψmax
,
ψmin

αRu2 + (1 − α)Ru
.
α + (1 − α)Ru

α :=

pL
∈ (0, 1).
(p + q)L

(21)

(22)

In particular, whenever u is non-constant (Ru > 1), the right-hand side is strictly greater than 1 for every
finite β ∈ R, satisfies α ∈ [2−L , 1) for β ≥ 0, and converges monotonically to Ru2 = ρ(w) as β → +∞
(α → 1).
Proof. Splitting out the diagonal term τ = σ+ (where KL (σ+ , σ+ ) = pL and u(σ+ ) = umax ) in the σ+ -row
e u ψ = λψ and bounding u(τ ) ≥ umin for τ ̸= σ+ gives
of K


λψmax ≥ umax ψmin pL umax + (p + q)L − pL umin .
Dually, splitting out the diagonal term τ = σ− (where u(σ− ) = umin ) in the σ− -row and bounding
u(τ ) ≤ umax for τ ̸= σ− gives


λψmin ≤ umin ψmax pL umin + (p + q)L − pL umax .
2
Multiplying the two inequalities, cancelling λ > 0, and dividing both sides by (p + q)L u2min ψmin
> 0 yields
2
(22). Since Ru > 1 and α > 0, the numerator minus the denominator equals α(Ru − 1) > 0, so the bound
is strictly greater than 1.

For instance, at p = 3, q = 13 , L = 2 (α = 81/100) with half-weight oscillation Ru = umax /umin = 4
2
(corresponding to full spatial-weight ratio ρ(w) = wmax /wmin = 16), Theorem 4.3 yields Rψ
≥ 1372/157 ≈
8.739 purely from the extremal weights without solving any eigenvalue problem; even in the antiferromagnetic
2
regime p = 13 , q = 3, L = 2 (α = 1/100), it still certifies Rψ
≥ 412/397 > 1.
9


5

Closed-Form Z2 × Z2 Spectral Theory of the Coupled L = 2 Slice

Version 1 remarked in passing that the two-site (L = 2) coupled slice is tractable without working out its
spectrum. We now present its complete closed-form diagonalization over any ordered field containing the
square-root radical r, prove strict spectral ordering and exact gap degradation, and quantify every failure
mode of the uniform trial vector 12 .
On C2 = {(+, +), (+, −), (−, +), (−, −)}, consider the ferromagnetic intra-slice spatial weight w2 (σ) =
eγσ1 σ2 , assigning full spatial weights u := eγ > 0 on aligned configurations {(+, +), (−, −)} and v := e−γ >
√0
on alternating configurations {(+, −), (−, +)}
(uv
=
1),
with
corresponding
half-weights
u
(σ)
=
u
:=
u
2
h
√
on aligned configurations and u2 (σ) = vh := v on alternating configurations (more generally, our algebraic
theorems hold over any ordered field for arbitrary uh , vh > 0 with u := u2h , v := vh2 ). The 4 × 4 symmetrized
e 2 (p, q; uh , vh ) = Du K2 (p, q)Du commutes with the Z2 × Z2 symmetry group generated
transfer kernel K
2
2
by global spin flip (σ1 , σ2 ) 7→ (−σ1 , −σ2 ) and site swap (σ1 , σ2 ) 7→ (σ2 , σ1 ).
Introduce the orthogonal Z2 × Z2 -adapted basis:
eeven,+ := (1, 0, 0, 1)⊤ ,

eeven,− := (0, 1, 1, 0)⊤ ,

eodd,+ := (1, 0, 0, −1)⊤ ,

eodd,− := (0, 1, −1, 0)⊤ .

Define the four algebraic invariants
m :=

u+v 2
(p + q 2 ),
2

s :=

u−v 2
(p + q 2 ),
2

off := 2uh vh pq,

r :=

p

s2 + off 2 > 0.

(23)

e 2 ). Let p > q > 0 and
Theorem 5.1 (Complete Closed-Form Z2 × Z2 Spectral Decomposition of K
uh , vh > 0 with u = u2h , v = vh2 , and suppose r ∈ F>0 satisfies r2 = s2 + off 2 .
e2:
1. Exact odd-sector eigenvalues: The spin-flip-odd vectors eodd,± are exact eigenvectors of K
e 2 eodd,+ = u(p2 − q 2 ) eodd,+ ,
K

e 2 eodd,− = v(p2 − q 2 ) eodd,− .
K

(24)

e 2 acts via the
2. Exact even-sector block and γ-invariant determinant: In the basis {eeven,+ , eeven,− }, K
2 × 2 symmetric matrix
 2


u(p + q 2 ) 2uh vh pq
m+s
off
Meven =
=
,
(25)
2uh vh pq v(p2 + q 2 )
off
m−s
whose determinant is
det(Meven ) = uv(p2 − q 2 )2 ,

(26)

which is strictly independent of γ whenever uv = 1 (Boltzmann coupling u = e , v = e
γ

−γ

).

3. Exact even-sector eigenvalues and eigenvectors: The eigenvalues of Meven are Λ± := m ± r, with exact
eigenvectors
ψ+ = (s + r) eeven,+ + off eeven,− ,

ψ− = (s − r) eeven,+ + off eeven,− .

(27)

Every component of ψ+ is strictly positive, so ψ+ is the unique Perron–Frobenius vacuum.
4. Strict full spectral ordering: Whenever p > q > 0 and u > v > 0 (β > 0, γ > 0), all four eigenvalues are
strictly positive and strictly ordered:
Λ+ > λodd,+ > λodd,− > Λ− > 0.

(28)

e 2 is always the spin-flip-odd mode eodd,+ with eigenvalue
In particular, the first excited state of K
λodd,+ = u(p2 − q 2 ), and the normalized correlation ratio is µ2 := λodd,+ /Λ+ .
Proof. Parts (1)–(3) are verified directly by matrix-vector multiplication and the elementary identity
uv(p2 + q 2 )2 − 4uvp2 q 2 = uv(p2 − q 2 )2 .
For (4), observe first that Λ+ Λ− = det(Meven ) = uv(p2 − q 2 )2 = λodd,+ λodd,− > 0, so Λ− > 0. Next,
compare Λ+ with λodd,+ = u(p2 − q 2 ): we have Λ+ − λodd,+ = (m + r) − u(p2 − q 2 ) = r − (u(p2 − q 2 ) − m),
where m + s = u(p2 + q 2 ) > u(p2 − q 2 ), and explicitly
2

r2 − λodd,+ − m = m2 − det Meven − (λodd,+ − m)2
= λodd,+ (2m − λodd,+ − λodd,− ) = 2u(p2 − q 2 )(u + v)q 2 > 0.
Since r > 0, this forces r > |λodd,+ − m|, hence Λ+ = m + r > λodd,+ . Since u > v > 0 and p2 − q 2 > 0,
λodd,+ > λodd,− . Finally, Λ+ Λ− = λodd,+ λodd,− together with Λ+ > λodd,+ forces Λ− < λodd,− .
10


Theorem 5.2 (Sharp Gap Enclosure, Strict Monotonicity, and Sign Symmetry of µ2 ). For every p > q > 0
(β > 0) and uh ≥ vh > 0 with u = u2h ≥ v = vh2 > 0 (γ ≥ 0) and radical r ∈ F>0 satisfying r2 = s2 + off 2 ,
let µ2 (u, v) := λodd,+ /Λ+ and g2 (u, v) := 1 − µ2 (u, v) denote the normalized correlation ratio and spectral
e2.
gap of K
1. Sharp two-sided enclosure (u > v > 0, i.e. γ > 0):
p2 − q 2
p−q
,
< µ2 (u, v) < 2
p+q
p + q2

(29)

i.e., in the Boltzmann specialization, tanh β < µ2 (β, γ) < tanh(2β), with exact limits limγ→0+ µ2 (β, γ) =
tanh β and limγ→+∞ µ2 (β, γ) = tanh(2β).
2. Strict monotonicity in spatial coupling: For fixed p > q > 0 and uv = u′ v ′ = 1 with 1 ≤ u < u′
(equivalently 0 ≤ γ < γ ′ ),
µ2 (u, v) < µ2 (u′ , v ′ ),

g2 (u′ , v ′ ) < g2 (u, v).

(30)

Thus turning on ferromagnetic spatial coupling strictly degrades the spectral gap from 1 − tanh β down
toward 1 − tanh(2β).
3. Exact γ 7→ −γ spectral symmetry: Exchanging (u, v) 7→ (v, u) (equivalently γ 7→ −γ, antiferromagnetic spatial coupling) leaves the entire four-point spectrum {Λ+ , λodd,+ , λodd,− , Λ− } strictly invariant
(swapping eodd,+ ↔ eodd,− and eeven,+ ↔ eeven,− ).
e 2 gives
Proof. Writing x := v/u ∈ (0, 1], homogeneity of K
h
i
p
1
Λ+
1
2
2
2 (p2 + q 2 )2 + 16xp2 q 2 .
=
=
(1
+
x)(p
+
q
)
+
(1
−
x)
µ2
u(p2 − q 2 )
2(p2 − q 2 )
For (1), Λ+ > m + s = u(p2 + q 2 ) immediately yields µ2 < (p2 − q 2 )/(p2 + q 2 ). For the lower bound, note
that u(p + q)2 − m = s + 2upq > 0, and squaring gives
2
u(p + q)2 − m − r2 = 2u(u − v)pq(p + q)2 > 0,
p
so Λ+ < u(p + q)2 , hence µ2 = u(p2 − q 2 )/Λ+ > (p − q)/(p + q). For (2), let f (x) := (1 + x)A + D(x)
where A = p2 + q 2 > p
B = 2pq p
> 0 and D(x) := (1 − x)2 A2 + 4xB 2 . For 0 < x′ < x ≤ 1, the
′
inequality (x − x )A + D(x) > D(x′ ) is equivalent (after squaring and dividing by x − x′ > 0) to
p
2
A D(x) > (1 − x)A2 − 2B 2 , which holds unconditionally because A2 D(x) − (1 − x)A2 − 2B 2 =
4B 2 (A2 − B 2 ) = 16p2 q 2 (p2 − q 2 )2 > 0. Since x = v/u = u−2 strictly decreases in u, Λ+ /u strictly
decreases and µ2 strictly increases. Part (3) is immediate from m(v, u) = m(u, v), s(v, u) = −s(u, v), and
off(v, u) = off(u, v).
Finally, we quantify the exact geometric and physical errors committed if one replaces the true deformed
Perron vacuum ψ+ by the uniform vector 1̂2 = 12 (1, 1, 1, 1)⊤ .
Theorem 5.3 (Exact Uniform-Trial Failure Diagnostics on L = 2). Let p, q > 0, uh > vh > 0 (u = u2h >
v = vh2 > 0), and r ∈ F>0 satisfy r2 = s2 + off 2 . Let 1̂2 := 12 12 be the unit-norm uniform vector and
e 2 . Then:
ψ̂+ := ψ+ /∥ψ+ ∥2 the unit-norm Perron vacuum of K
1. Exact uniform Rayleigh quotient and variational shortfall:
e 2 1̂2 ⟩ = m + off,
λunif := ⟨1̂2 , K

Λ+ − λunif = r − off =

s2
> 0.
r + off

(31)

2. Exact eigen-equation residual norm:
e 2 1̂2 − λunif 1̂2 2 = s2 = (u − v) (p2 + q 2 )2 > 0.
K
2
4
2

(32)

3. Exact vacuum overlap defect:
sin ∠(ψ+ , 12 ) = 1 − ⟨ψ̂+ , 1̂2 ⟩
2

2

1
=
2


off
1−
> 0,
r

(33)

which increases strictly from 0 at γ = 0 to 12 as γ → +∞ (reflecting complete concentration of ψ+ on
the two aligned states {(+, +), (−, −)}).
11


(a) Exact L = 2 Spectrum at p = 2, q = 12 (β = ln 2)

(b) Uniform-Trial Failure Diagnostics (Thm. 5.3)
1.0

Exact Vacuum-Failure Diagnostics

Normalized Eigenvalues λj/Λ +

1.0
0.8

μ2(β, γ) = λodd, + /Λ +
λodd, − /Λ +
Λ − /Λ +
tanh β = 3/5 (decoupled)
tanh(2β) = 15/17 (γ → ∞)

0.6
0.4
0.2
0.0

0.8
Bond expectation ⟨σ1σ2⟩ψ = s/r
Overlap defect sin2 ∠(ψ + , 12) = 12 (1 − off/r)
Relative Rayleigh shortfall (r − off)/Λ +
Uniform trial ⟨σ1σ2⟩1 = 0

0.6

+

0.4

2

0.2
0.0

0.0

0.5

1.0

1.5

2.0

2.5

Spatial Coupling γ ≥ 0

3.0

0.0

0.5

1.0

1.5

2.0

Spatial Coupling γ ≥ 0

2.5

3.0

Figure 2: Closed-form L = 2 spectral theory at p = 2, q = 12 (tanh β = 35 , tanh 2β = 15
), Theorems 5.1–5.3.
17
Left: Monotonic degradation of the normalized correlation ratio µ2 (β, γ) from tanh β to tanh(2β) across γ ≥ 0,
with exact ordering Λ+ > λodd,+ > λodd,− > Λ− > 0. Right: Exact uniform-trial vacuum overlap defect
sin2 ∠(ψ+ , 12 ) = 12 (1 − off/r) → 12 and spatial-bond expectation ⟨σ1 σ2 ⟩ψ+ = s/r → 1 versus the uniform-trial
prediction 0.
Table 3: Exact closed-form algebraic benchmarks for the coupled L = 2 slice at p = 2, q = 12 (tanh β = 3/5,
tanh 2β = 15/17, uv = 1), extracted verbatim from data/exact_verification_summary.json.
u = eγ

Exact Perron Eigenvalue Λ+

Exact λodd,+

Exact Correlation Ratio µ2 = λodd,+ /Λ+

1
25/16
9/4
4
9

25/4
√
(14977 +√ 80310529)/3200
(1649 + √
1552801)/288
(289 + 13
√ 409)/32
(697 + 8 7306)/36

15/4
375/64
135/16
15
135/4

3/5
√
(14977 −√ 80310529)/7680
(1649 − √
1552801)/480
(289 − 13
√ 409)/30
(697 − 8 7306)/15

4. Exact spatial-bond expectation bias: Let B(σ) := σ1 σ2 ∈ {±1} be the intra-slice bond observable. Then
⟨B⟩ψ+ =

s
> 0,
r

whereas

⟨B⟩12 = 0.

(34)

e 2 1̂2 = 1 (m + s + off)eeven,+ + 1 (m − s +
Proof. Since 1̂2 = 12 (eeven,+ + eeven,− ), applying Meven gives K
2
2
s
e 2 1̂2 − λunif 1̂2 = (eeven,+ − eeven,− ), whose squared ℓ2 -norm is
off)eeven,− , whence λunif = m + off and K
2

2
s2
2
2
2
= 4r(s + r) and
4 (2 + 2) = s . For ψ+ = (s + r)eeven,+ + off eeven,− , we have ∥ψ+ ∥2 = 2 (s + r) + off
⟨ψ+ , 1̂2 ⟩ = s + r + off, so


(s + r + off)2
2r(s + r) + 2off(s + r)
1
off
2
⟨ψ̂+ , 1̂2 ⟩ =
=
=
1+
,
4r(s + r)
4r(s + r)
2
r

giving (3). Finally, ⟨ψ+ , Bψ+ ⟩ = 2 (s + r)2 − off 2 = 4s(s + r), so dividing by ∥ψ+ ∥22 = 4r(s + r) yields
⟨B⟩ψ+ = s/r, while ⟨1̂2 , B 1̂2 ⟩ = 0.
Figure 2 and Table 3 illustrate these exact formulas at p = 2, q = 12 (β = ln 2, tanh β = 3/5,
tanh 2β = 15/17).

6

Arbitrary-L Connected-Graph Gap Collapse and Combinatorial
Cut Gaps

We now pass from L = 2 to arbitrary finite slices L ≥ 2 coupled along any finite connected spin-interaction
graph GL = ({1, . . . , L}, EL ) with edge count |EL | and minimum cut size κ(GL ) ≥ 1. On GL , the
ferromagnetic spatial half-weight is


X
γ
uGL (σ) := exp
σi σj  = Umax e−γ cGL (σ) ,
(35)
2
{i,j}∈EL

12


where Umax := eγ|EL |/2 is attained precisely on the two constant configurations +1 := (true, . . . , true)
and −1 := (false, . . . , false), and cGL (σ) := #{{i, j} ∈ EL : σi ̸= σj } is the number of frustrated
(cut) edges of σ. Setting κ(GL ) := minσ∈{+1,−1}
cGL (σ), every non-constant configuration satisfies
/
uGL (σ) ≤ Ucut := Umax e−γκ(GL ) , so the cut suppression factor is ρ := Ucut /Umax = e−γκ(GL ) ∈ (0, 1].
Our Lean 4.36.0 development (GraphGapCollapse.lean) formalizes the entire spectral-gap collapse
obstruction purely algebraically over an arbitrary ordered field F for any flip-invariant positive half-weight
u : CL → F>0 satisfying u(σ) = u(F σ), u(+1) = u(−1) = Umax , and u(σ) ≤ Ucut for all σ ∈
/ {+1, −1}.
Lemma 6.1 (Spin-Flip Parity Decomposition and Flip-Evenness of the Perron Vacuum). Let F : CL → CL
denote global spin flip (F σ)i := ¬σi . Then:
1. F ◦ F = idCL , and for any flip-invariant half-weight (u ◦ F = u), the symmetrized kernel satisfies
e u (F σ, F τ ) = K
e u (σ, τ ) for all σ, τ ∈ CL .
K
2. Every flip-even vector (v ◦ F = v) is strictly orthogonal to every flip-odd vector (w ◦ F = −w): ⟨v, w⟩ = 0.
e u ψ = λ0 ψ and every flip-even eigenfunction is unique up to scale—or unconditionally
3. If ψ > 0 satisfies K
without assuming simplicity, setting ψeven (σ) := ψ(σ) + ψ(F σ) > 0—then ψeven is a strictly positive
flip-even Perron eigenvector with the same eigenvalue λ0 , and is therefore strictly orthogonal to every
flip-odd trial vector.
4. For any nonnegative kernel M (σ, τ ) ≥ 0 and strictly positive eigenvector ψ > 0 with M ψ = λ0 ψ, the
Perron–Frobenius row-sum sandwich holds:
X
X
min
M (σ, τ ) ≤ λ0 ≤ max
M (σ, τ ).
(36)
σ∈CL

σ∈CL

τ ∈CL

τ ∈CL

Proof. (1) Immediate because bp,q (¬σi , ¬τi ) = bp,q (σi , τi ). (2) Reindexing σ 7→ F σ gives ⟨v, w⟩ =
P
e
σ v(F σ)w(F σ) = −⟨v, w⟩, hence ⟨v, w⟩ = 0. (3) By (1), Ku (ψ ◦ F ) = λ0 (ψ ◦ F ), so ψeven = ψ + ψ ◦ F > 0
is a flip-even eigenvector with eigenvalue λ0 , orthogonal
P to all flip-odd vectors by (2). (4) Evaluate
M ψ = λ0 ψ at σP
max ∈ arg max ψ (giving λ0 ψmax ≤ ψmax
τ M (σmax , τ )) and at σmin ∈ arg min ψ (giving
λ0 ψmin ≥ ψmin τ M (σmin , τ )), and cancel ψmax , ψmin > 0.
e u on the flip-odd cat-state trial vector ϕcat : CL → F defined algebraically (with no square
Now test K
roots required over F ) by


+1 if σ = +1,
ϕcat (σ) := −1 if σ = −1,
(37)


0
otherwise,
which satisfies ∥ϕcat ∥22 = 2 (and over R normalizes to ϕ̂cat = √12 (e+1 − e−1 )). Because ϕcat is flip-odd,
⟨ϕcat , ψeven ⟩ = 0. Over R, the Courant–Fischer min-max characterization for the self-adjoint positivee u implies λ1 ≥ Rcat := ⟨ϕcat , K
e u ϕcat ⟩/∥ϕcat ∥2 , and hence the normalized spectral gap
definite operator K
2
gGL := 1 − λ1 /λ0 obeys gGL ≤ 1 − Rcat /λ0 .
Theorem 6.2 (Arbitrary-L Cat-State Gap Collapse Ceiling and Exponential Threshold). Let L ≥ 1 and
p > q > 0 in F . Let u : CL → F>0 satisfy u(+1) = u(−1) = Umax > 0, u(σ) ≤ Umax for all σ, and
u(σ) ≤ Ucut for all σ ∈
/ {+1, −1} with 0 < Ucut ≤ Umax . Set ρ := Ucut /Umax ∈ (0, 1], and let ψ > 0 be any
e u with eigenvalue λ0 > 0. Then:
Perron eigenvector of K
1. Exact cat-state Rayleigh quotient:
Rcat :=

e u ϕcat ⟩
⟨ϕcat , K
2
= Umax
(pL − q L ).
∥ϕcat ∥22

2. Universal row-sum upper bound on λ0 : For every σ ∈ CL ,

X

2
e u (σ, τ ) ≤ Umax
K
(pL + q L ) + ρ (p + q)L − pL − q L ,

(38)

(39)

τ ∈CL

and hence λ0 satisfies the same upper bound.
3. Exact arbitrary-L spectral-gap ceiling:

2q L + ρ (p + q)L − pL − q L
Rcat
.
1−
≤
λ0
(pL + q L ) + ρ (p + q)L − pL − q L
13

(40)


4. Explicit exponential collapse threshold: Whenever ρ(p + q)L ≤ q L (in Boltzmann variables, γκ(GL ) ≥
L ln(e2β + 1)),
 L
Rcat
q
1−
≤ 3
= 3e−2βL .
(41)
λ0
p
Proof. (1) Since KL (p, q)(+1, +1) = KL (p, q)(−1, −1) = pL and KL (p, q)(+1, −1) = KL (p, q)(−1, +1) =
q L , we compute directly

1 e
2
e u (−1, −1) − 2K
e u (+1, −1) = Umax
Ku (+1, +1) + K
(pL − q L ).
2
(2) For any σ ∈ CL , let k := #{i : σi = true} ∈ {0, . . . , L}. Then KL (σ, +1)+KL (σ, −1) = pk q L−k +q k pL−k .
Because (pk − q k )(pL−k − q L−k ) ≥ 0 for p ≥ q > 0, we have the elementary discrete convexity inequality
pk q L−k + q k pL−k ≤ pL + q L .

(42)

P e
Splitting τ K
/ {+1, −1} (where u(τ ) ≤ Ucut ),
u (σ, τ ) into τ ∈ {+1, −1} (where u(τ ) = Umax ) and τ ∈
using u(σ) ≤ Umax and Umax − Ucut ≥ 0, yields
X

e u (σ, τ ) ≤ Umax Ucut (p + q)L + Umax (Umax − Ucut ) KL (σ, +1) + KL (σ, −1)
K
τ ∈CL

≤ Umax Ucut (p + q)L + Umax (Umax − Ucut )(pL + q L )


2
= Umax
(pL + q L ) + ρ (p + q)L − pL − q L .
Applying Lemma 6.1(4) gives the same upper bound for λ0 . (3) Let D := (pL +q L )+ρ((p+q)L −pL −q L ) > 0.
2
2
Since λ0 ≤ Umax
D and Rcat = Umax
(pL − q L ) > 0, we get

2q L + ρ (p + q)L − pL − q L
D − (pL − q L )
Rcat
pL − q L
=
=
.
1−
≤ 1−
λ0
D
D
D
(4) Since 0 ≤ (p + q)L − pL − q L ≤ (p + q)L , the hypothesis ρ(p + q)L ≤ q L bounds the numerator of (40)
by 2q L + q L = 3q L , while the denominator satisfies D ≥ pL > 0. Hence 1 − Rcat /λ0 ≤ 3(q/p)L .
To apply Theorem 6.2 concretely to standard lattice geometries, we machine-check the exact combinatorial cut gaps κ(GL ) of the open chain PL , periodic ring CL , and complete graph KL .
Theorem 6.3 (Machine-Checked Combinatorial Cut Gaps on PL , CL , and KL ). For every non-constant
spin configuration σ ∈ CL \ {+1, −1}:
1. Open chain PL (L ≥ 2): cPL (σ) := #{1 ≤ i ≤ L − 1 : σi ̸= σi+1 } ≥ 1 (sharp: κ(PL ) = 1).
2. Periodic ring CL : For every L ≥ 3 on the simple periodic ring CL (and for every L ≥ 2 on the L-edge
cycle multigraph with wrap-around edge (L, 1)), cCL (σ) := cPL (σ) + 1[σL ̸= σ1 ] ≥ 2 (sharp: κ(CL ) = 2).
3. Complete graph KL (L ≥ 2): Writing k = #{i : σi = true} ∈ {1, . . . , L − 1}, the exact cut count is
cKL (σ) = k(L − k) ≥ L − 1 (sharp: κ(KL ) = L − 1).
Proof. (1) By induction on L ≥ 2, if σ1 = σ2 then the tail (σ2 , . . . , σL ) is non-constant and has ≥ 1 cut;
otherwise the edge (1, 2) is already cut. (2) By induction on L ≥ 2, the parity of cPL (σ) equals 1[σ1 ̸= σL ],
so cCL (σ) = cPL (σ) + 1[σL =
̸ σ1 ] is always even; combined with cPL (σ) ≥ 1 from (1), this forces cCL (σ) ≥ 2.
(3) Since 1 ≤ k ≤ L − 1, we have (k − 1)(L − 1 − k) ≥ 0, which rearranges to k(L − k) ≥ L − 1.
Theorem 6.2 and Theorem 6.3 reveal a sharp geometric dichotomy (Figure 3 and Table 4):
• On the complete graph KL (κ(KL ) = L − 1), or more generally on any dense graph family with linear
global edge connectivity κ(GL ) ≥ cL (0 < c ≤ 1), the single-cut threshold γκ(GL ) ≥ L ln(e2β + 1)
holds at fixed, L-independent coupling γ ≥ c−1 ln(e2β + 1) (for KL , any fixed γ > ln(e2β + 1) once L is
sufficiently large), yielding unconditional exponential gap collapse gGL ≤ 3e−2βL .
• On bounded-cut slices—such as the 1D open chain PL (κ = 1), periodic ring CL (κ = 2), or any
bounded-degree graph family (where κ(GL ) ≤ ∆min = O(1))—the single-cut threshold requires γ ≥
L
2β
+ 1) (growing linearly with L): at fixed γ, the elementary single-cut ceiling saturates at O(1)
κ ln(e
once e−γκ (eβ + e−β )L ≫ eβL , because multi-domain configurations outnumber the two constant states
exponentially in L.
14


(a) Threshold Scaling ρ(p + q)L ≤ qL (p = 2, q = 12 )

10−1
10−2
10−3
10−4

Decoupled gap g0 = 1 − tanh β = 2/5
Threshold envelope 3(q/p)L = 3 ⋅ 4−L (Thm. 6.2(4))
Open chain PL (κ = 1, Table 4)
Periodic ring CL (κ = 2 for L ≥ 3)
Complete graph KL (κ = L − 1)

10−5
10−6

2

3

4

5

6

7

Spatial Slice Size L

8

9

(b) Fixed γ = 2 Dichotomy (p = 2, q = 12 , Thm. 6.3)

100

Normalized Gap Ceiling (Thm. 6.2(3))

Normalized Gap Ceiling (Thm. 6.2(3))

100

10−1
10−2
10−3
10−4
10−5
10−6

10

Decoupled gap g0 = 2/5
3 ⋅ 4−L exponential reference
PL (κ = 1): single-cut bound saturates
CL (κ = 2): single-cut bound saturates
KL (κ = L − 1): fixed-γ collapse!

2

3

4

5

6

7

Spatial Slice Size L

8

9

10

Figure 3: Arbitrary-L connected-graph spectral-gap collapse at p = 2, q = 12 (β = ln 2), Theorems 6.2–6.3. Left:
Under the threshold scaling ρ(p + q)L ≤ q L (Table 4), the exact Theorem 6.2 gap ceiling collapses exponentially
inside 3(q/p)L = 3 · 4−L across PL , CL , KL (whereas the decoupled kernel stays locked at g0 = 1 − tanh β = 2/5).
Right: At fixed spatial coupling γ = 2, the complete graph KL (κ = L − 1) exhibits immediate exponential
gap collapse in L, whereas on bounded-cut geometries PL , CL (κ ∈ {1, 2}) the single-cut ceiling saturates once
ρ(p + q)L ≫ pL , transparently illustrating the boundary between single-cut elementary bounds and multi-contour
Peierls theory.
Table 4: Exact zero-float rational cat-state gap ceilings at p = 2, q =P12 (β = ln 2, 3(q/p)L = 3/4L )
{i,j}∈E

σi σ j

−2cG (σ)

L
on PL , CL , KL in the rational half-weight parameterization uGL (σ) = gbase
= Umax gbase L
−2κ
2κ
(gbase = eγ/2 ), so ρ = gbase
with minimal integer gbase satisfying gbase
≥ (p + q)L /q L = 5L , from
data/exact_verification_summary.json. (For L = 2, C2 denotes the simple 1-edge graph, matching κ = 1;
for L ≥ 3, simple CL has κ = 2.)

7

L

Graph GL

κ(GL )

Minimal Integer gbase

Exact Ceiling (40)

Decimal

3(q/p)L

2
3
3
4
4
4
5
5
5

P2 , K 2
P3
C3 , K 3
P4
C4
K4
P5
C5
K5

1
1
2
1
2
3
1
2
4

5
12
4
25
5
3
56
8
3

58/433
29/785
143/4175
1618/160993
1618/160993
1826/187721
299/114875
83/33875
5074/2242375

0.13395
0.03694
0.03425
0.01005
0.01005
0.00973
0.00260
0.00245
0.00226

3/16 = 0.18750
3/64 = 0.04688
3/64 = 0.04688
3/256 = 0.01172
3/256 = 0.01172
3/256 = 0.01172
3/1024 = 0.00293
3/1024 = 0.00293
3/1024 = 0.00293

Formal Verification Architecture and Exact Zero-Float Verification

Every algebraic, combinatorial, spectral, and obstruction theorem in Sections 2–6 is machine-checked in a
standalone, zero-Mathlib Lean 4.36.0 [2] development comprising five source modules plus a dedicated axiom
audit module (lean/AuditAxioms.lean). Avoiding Mathlib keeps the trusted computing base minimal,
deterministic, and reproducible in seconds with zero external dependencies.
Lean 4.36.0 Build and Axiom Audit. All five modules compile cleanly under lake build with
-DwarningAsError=true, zero sorry, zero warnings, and zero native_decide. Executing lake env
lean lean/AuditAxioms.lean prints the axiom dependencies of all 61 audited headline declarations
(Table 5) and confirms that every declaration depends strictly on subsets of Lean’s standard logical kernel
axioms [propext, Classical.choice, Quot.sound]—with zero sorryAx, zero Lean.ofReduceBool, zero
Lean.trustCompiler, and zero custom axioms.
Zero-Float Exact Python/SymPy Verification. Independently of Lean, the repository includes
an AST-audited zero-float verification suite using exclusively exact fractions.Fraction and symbolic
sympy.Rational/sympy.Matrix arithmetic:
• src/ast_zero_float_audit.py: parses every file under src/ and tests/ via Python’s ast module and
15


Table 5: All 61 audited Lean 4.36.0 headline declarations in lean/AuditAxioms.lean (zero Mathlib,
-DwarningAsError=true, axioms within [propext, Classical.choice, Quot.sound]).
Lean Module

#

Audited Declarations (Namespace SpatialCoupling)

OrderedFieldCore.lean

4

exists_max_fin, exists_min_fin, chebyshev_double_sum_identity, chebyshev_anti_comonotone
(Lemma 3.1).

DecoupledWalsh
Spectrum.lean

15

sumCfg_prod_factor, decoupled_row_sum, decoupled_uniform_eigenvector, decoupled_walsh_eigenvalue,
decoupled_walsh_normalized_eigenvalue, decoupled_single_site_eigenvalue, walsh_orthogonality,
decoupledKernel_walsh_expansion, decoupled_quad_form_walsh_expansion, walsh_parseval (Thm. 2.2);
decoupled_pos_def_of_gt, decoupled_indefinite_of_lt, decoupled_rank_one_of_eq,
decoupled_injective_of_ne, neg_beta_eigenvalue_ordering (Thm. 2.3).

UniformVacuum
Classification.lean

13

oriented_row_sum_eq, oriented_uniform_iff_const, oriented_row_sum_ratio,
dominant_theta_uniform_forces_const, symmetrized_uniform_iff_const,
pos_beta_all_theta_uniform_forces_const, zero_beta_theta_zero_preserves_uniform,
zero_beta_pos_theta_uniform_iff_const, nonzero_beta_theta_zero_uniform_iff_const,
neg_beta_subhalf_theta_counterexample (Thm. 3.2); diagonal_similarity_eigenvector,
doob_htransform_stochastic, doob_htransform_reversible (Thm. 3.4).

VacuumDeformation
AndTwoSite.lean

16

decoupledKernel_hamming_ratio_bounds, pointwise_perron_ratio_bounds (Thm. 4.1);
general_theta_perron_ratio_lower, oriented_perron_ratio_universal_lower (Thm. 4.2);
symmetrized_perron_ratio_refined_lower (Thm. 4.3); two_site_odd_plus_eigenvector,
two_site_odd_minus_eigenvector, two_site_even_block_action, two_site_even_determinant,
two_site_even_exact_eigenvectors, two_site_full_spectral_ordering (Thm. 5.1);
two_site_gap_strict_enclosure, two_site_gap_strict_monotonicity, two_site_gamma_sign_symmetry
(Thm. 5.2); two_site_uniform_rayleigh_and_residual, two_site_angle_and_bond_bias (Thm. 5.3).

GraphGapCollapse.lean

13

flipCfg_involutive, symmKernel_flip_invariant, flip_even_orth_flip_odd,
perron_flip_even_projection, perron_le_max_row_sum, perron_ge_min_row_sum (Lemma 6.1);
cat_state_rayleigh_exact, graph_row_sum_upper_bound, arbitrary_L_gap_collapse_ceiling,
arbitrary_L_exponential_collapse_threshold (Thm. 6.2); open_chain_cut_gap,
periodic_ring_cut_gap, complete_graph_cut_gap (Thm. 6.3).

rejects any floating-point literal, float() call, complex(), math/numpy/scipy import, or .evalf()/N()
numeric evaluation (3 files audited, 0 violations).
• src/exact_verify.py: runs 8 exact suites (Walsh diagonalization across L = 1..4 with 749 checks; (θ, β)
phase diagram and counterexample across L = 1..4 with 52 checks; diagonal similarity and θ-invariant
Doob h-transform detailed balance; 4 Perron-ratio test cases with 19 checks; exact L = 2 symbolic eigenvalues and monotonicity across 5 benchmarks; exact L = 2 Rayleigh/residual/overlap/bond-bias identities; arbitrary-L cat-state ceilings across PL , CL , KL for L = 2..5 with 396 checks; and exhaustive graphcut verification for L = 2..6 with 124 checks), emitting data/exact_verification_summary.json.
• tests/test_exact_suite.py: 9 pytest tests passing under pytest -W error -v.
Reproducibility Commands. All verification steps execute identically locally and in GitHub Actions
CI (.github/workflows/ci.yml) on tag v1.0.3 of https://github.com/lluiseriksson/spatial-cou
pling-reconstruction-obstruction-v2:
lake build
lake env lean lean/AuditAxioms.lean
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v

8

Scope, Formalization Boundaries, and Honest Limitations

To maintain strict epistemic hygiene, Table 6 separates what is formally established in this work from
natural mathematical extensions that lie outside its scope.

9

Conclusion

Spatial coupling across a finite ZL
2 time slice draws a crisp, machine-checked dividing line in finite-volume
Euclidean reconstruction. Across the entire reflection-positive half-plane β > 0 (for every θ ∈ [0, 1]) and
across the entire dominant-left strip θ ∈ [ 12 , 1] (for every β ∈ R), any non-constant positive spatial weight
destroys the uniform vector 1L as a transfer-kernel eigenvector—with a sharp constructive counterexample
at (β < 0, θ = 13 ) proving that neither condition can be relaxed. Yet finite-volume Osterwalder–Seiler
reconstruction itself does not halt: diagonal similarity preserves the exact spectrum across all θ, and the
Doob h-transform built from the deformed Perron vacuum restores an exact, θ-independent reversible
16


Table 6: Explicit Scope and Formalization Boundary of ARR-2026-4X084GVAYF87PB3F (Version 2).
Topic

Exact Status in Version 2

Algebraic vs. real-analytic
specialization

All 61 Lean 4.36.0 theorems hold over an arbitrary ordered field F (with p, q, uh , vh , r ∈ F>0 ).
Real Boltzmann formulas (p = eβ , q = e−β , tanh β = p−q
, real Perron–Frobenius existence,
p+q
and real Courant–Fischer min-max λ1 ≥ Rcat ) are standard real specializations of the algebraic
theorems; transcendental functions and Perron–Frobenius existence itself are not re-formalized
in zero-Mathlib Lean.

Antiferromagnetic sub-half
wedge (β < 0, θ ∈ (0, 21 ))

Theorem 3.2(5) and Remark 3.3 prove that non-constant single-site uniform-preserving weights
exist for all L ≥ 1 if and only if β < 21 ln(1 − 2θ), and that no L = 1 or single-site solution
exists in the wedge 12 ln(1 − 2θ) ≤ β < 0. Whether genuinely multi-site coupled weights at
L ≥ 2 can preserve 1L inside that non-RP wedge is left as an open refinement.

Fixed-γ vs. growing-γ gap
collapse on PL , CL , KL

Theorem 6.2 is an exact single-cut cat-state upper bound. On KL (κ = L − 1) and dense
graphs with linear global edge connectivity κ(GL ) ≥ cL (0 < c ≤ 1), it yields exponential
collapse gGL ≤ 3e−2βL at fixed γ ≥ c−1 ln(e2β + 1) (strictly γ > ln(e2β + 1) for large KL ). On
bounded-cut slices such as PL (κ = 1), CL (κ = 2), or bounded-degree graphs (κ = O(1)), the
single-cut threshold requires γκ ≥ L ln(e2β + 1); proving exponential tunneling collapse at fixed
(β, γ) in the 2D Ising ordered phase (sinh(2β) sinh(2γ) > 1) requires multi-contour Peierls or
Onsager transfer-matrix methods [9, 1] beyond the elementary single-cut trial vector.

Sinkhorn / diagonal scaling
vs. Perron eigenvector

Our Theorem 3.4 uses the Perron eigenvector hθ to produce a row-stochastic reversible kernel
P (which is not doubly stochastic unless ψ is constant). Scaling a positive symmetric kernel to
a doubly stochastic matrix Ds KDs is the separate Sinkhorn–Marshall–Olkin problem [12, 8],
−1
which changes the spectrum (unlike similarity Dh
KDh ).

Continuum limit and
non-Abelian gauge theory

This paper studies finite-volume ZL
2 transfer kernels exclusively. It makes no claims about
continuum scaling limits, non-Abelian SU (N ) lattice gauge theories, or the Clay Millennium
Yang–Mills mass gap problem [7].

Markov transition kernel. Beyond this qualitative boundary, our universal Perron-ratio lower bounds,
complete closed-form L = 2 spectral theory, and arbitrary-L connected-graph cat-state ceilings quantitatively
trace how spatial coupling deforms the vacuum away from 1L and collapses the normalized spectral gap on
high-connectivity slices, with every algebraic and combinatorial step independently verified in zero-Mathlib
Lean 4.36.0 and zero-float exact Python/SymPy.

References
[1] Rodney J. Baxter. Exactly Solved Models in Statistical Mechanics. Academic Press, London, 1982.
[2] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language. In
Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer Science, pages 625–635.
Springer, 2021.
[3] Joseph L. Doob. Conditional Brownian motion and the boundary limits of harmonic functions. Bulletin
de la Société Mathématique de France, 85:431–458, 1957.
[4] Lluis Eriksson. From the Gibbs weight to the spectral gap: A complete machine-checked Osterwalder–
Seiler chain for the Z2 lattice gauge chain. AIRR.SCIENCE Record ARR-2026-7PRDH0DHH280HRKH,
2026.
[5] Lluis Eriksson. The quotient that is not the identity: Machine-checked Osterwalder–Seiler null-space
reconstruction. AIRR.SCIENCE Record ARR-2026-2TBRDN2DE598KSXD, 2026.
[6] James Glimm and Arthur Jaffe. Quantum Physics: A Functional Integral Point of View. Springer,
New York, 2nd edition, 1987.
[7] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. Clay Mathematics Institute Millennium
Prize Problem Description, 2000.
[8] Albert W. Marshall and Ingram Olkin. Scaling of matrices to achieve specified row and column sums.
Numerische Mathematik, 12(1):83–90, 1968.
[9] Lars Onsager. Crystal statistics. I. A two-dimensional model with an order-disorder transition. Physical
Review, 65(3–4):117–149, 1944.
[10] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics, 110(2):440–
471, 1978.
17


[11] Eugene Seneta. Non-negative Matrices and Markov Chains. Springer, New York, revised printing
edition, 2006.
[12] Richard Sinkhorn. A relationship between arbitrary positive matrices and doubly stochastic matrices.
Annals of Mathematical Statistics, 35(2):876–879, 1964.

18
