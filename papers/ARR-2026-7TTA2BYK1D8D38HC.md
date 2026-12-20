# Sharp Spectral Pairing for the Detectability Lemma and Finite-Layer Quantum Union Bounds: Exact K_g Constants, Bipartite Jordan-Bisector Contraction, and Coarse-Graining Gap Amplification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/](https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/ARR-2026-7TTA2BYK1D8D38HC-v1.pdf](https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/ARR-2026-7TTA2BYK1D8D38HC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7TTA2BYK1D8D38HC` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum statistical mechanics, Many-body quantum physics, Quantum information
- **Keywords:** detectability lemma, quantum union bound, frustration-free Hamiltonians, spectral gap, coarse-graining gap amplification, Dirichlet-Neumann Laplacian, Jordan lemma, Sion minimax theorem, ferromagnetic XXZ chain, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.41/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267tta2byk1d8d38hc.v1](https://n2t.net/ark:/77985/a1arr20267tta2byk1d8d38hc.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Spectral Pairing for the Detectability Lemma and Finite-Layer Quantum Union Bounds: Exact K_g Constants, Bipartite Jordan-Bisector Contraction, and Coarse-Graining Gap Amplification. AIRR.SCIENCE, ARR-2026-7TTA2BYK1D8D38HC (v1). https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/

```bibtex
@article{arr_2026_7tta2byk1d8d38hc,
  author  = {Lluis Eriksson},
  title   = {{Sharp Spectral Pairing for the Detectability Lemma and Finite-Layer Quantum Union Bounds: Exact K_g Constants, Bipartite Jordan-Bisector Contraction, and Coarse-Graining Gap Amplification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7TTA2BYK1D8D38HC (v1)},
  url     = {https://airr.science/papers/ARR-2026-7TTA2BYK1D8D38HC/},
}
```

## Abstract

The Detectability Lemma (DL) and the Quantum Union Bound (QUB) are dual pillars of quantum many-body spectral theory, underpinning 1D area laws, exponential decay of correlations, and coarse-graining gap amplification for frustration-free local Hamiltonians. Yet a systematic gap has persisted between upper bounds and saturating constructions: the Anshu-Arad-Vidick (AAV, 2016) energy-DL scales as (g-1)^2 on complete non-commutativity graphs K_g whereas their uniform-angle construction yields (g-1)(2g-1)/6 ~ g^2/3, and no exact non-asymptotic constant was known for the L-layer QUB beyond the asymptotic constant 4. Here we prove five main results establishing a sharp spectral pairing between both theories through a single n x n discrete Dirichlet-Neumann Laplacian D_n = B_n^T B_n. First, we prove an exact spectral-norm arbitrary-order DL whose sharp K_g constant is lambda_g* = [4 sin^2(pi/(4g-2))]^{-1} = [lambda_min(D_{g-1})]^{-1} = (4/pi^2) g^2 - (4/pi^2) g + 1/pi^2 + 1/12 + O(g^{-2}), closing AAV's factor-of-3 gap on K_g with a matching single-qubit cosine-step family. Second, introducing intra-layer Pythagorean orthogonalization, we prove via Sion's minimax theorem that the weighted Cauchy-Schwarz layer relaxation equals C_layer(M) = ||sqrt(M)||_{2->2}^2, improving AAV's g_max^2 by 2.00x to 4.28x across 1D-4D bond lattices (pi^2/2 ~ 4.935x asymptotically) and saturating on K_{1,Delta}. Third, for arbitrary 2-layer frustration-free Hamiltonians with cross-layer degrees (Delta_1, Delta_2), a symmetric Jordan-Bisector variational bound gives ||Pi_2 Pi_1 P_0^perp||^2 <= s_*(gamma; Delta_1, Delta_2) = 1 - (Delta_1^{-1} + Delta_2^{-1}) gamma + O(gamma^2), strictly dominating (1 + gamma/min(Delta_1,Delta_2))^{-1} for all gamma > 0 and matched to first order for every (Delta_1, Delta_2) by an explicit rotated-GHZ family H_{Delta_1,Delta_2}(theta), paired with Kitaev's geometric converse ||Pi_2 Pi_1 P_0^perp||^2 >= (1-gamma)_+^2. Fourth, after showing that single-parameter weighted QUBs (Khabbazi Oskouei-Mancini-Wilde, 2019; O'Donnell-Venkateswaran, 2022) cannot beat 4 for L >= 3, we introduce step-varying Chebyshev-ratio Lyapunov weights proving the exact finite-L mixed-state QUB with sharp constant kappa_L* = 4 cos^2(pi/(2L+1)) = lambda_max(D_L) = 4 - pi^2/L^2 + O(L^{-3}), saturated for every L >= 1 by alternating-sine projectors. Fifth, a parity-tight light-cone absorption proof yields coarse-graining gap amplification bar_gamma >= 1 - sech(floor(r/4) arccosh(gamma + sqrt(1+2 gamma))) for all even r = 2b >= 4 (strict amplification already at r = 4 for gamma < gamma_* ~ 0.456311), and exact 1-magnon saturation ||Pi_2 Pi_1 P_0^perp|_{n_down=1}||^2 = (1-gamma)^2 on open 1D ferromagnetic XXZ chains. All algebraic identities, 75-digit interval tables, exact diagonalization benchmarks (AKLT, Majumdar-Ghosh, XXZ, rotated-GHZ), and 28 pure-Init Lean 4.36.0 integer algebraic shadows are verified in an open MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-7TTA2BYK1D8D38HC v1 [Mathematical Physics] 16 Dec 2026

Sharp Spectral Pairing for the Detectability Lemma
and Finite-Layer Quantum Union Bounds: Exact Kg
Constants, Bipartite Jordan–Bisector Contraction, and
Coarse-Graining Gap Amplification
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026
Abstract
The detectability lemma (DL) of Aharonov, Arad, Landau, and Vazirani (2009) and Anshu,
Arad, and Vidick (AAV, 2016), together with its converse via the quantum union bound
(QUB) of Gao (2015) and O’Donnell and Venkateswaran
(2022), relates the spectral gap γ of a
Pm
frustration-free projector Hamiltonian H = i=1 Qi to the contraction of an ordered product
of local ground-space projectors DL(H) = ΠL · · · Π1 . We analyze both inequalities through the
discrete one-dimensional Dirichlet–Neumann Laplacian Dn = Bn⊤ Bn .
First, for any projector ordering with strictly upper-triangular non-commutativity adjacency
matrix A, we prove ⟨ϕ|H|ϕ⟩ ≤ ∥A∥22→2 (∥ψ∥2 − ∥ϕ∥2 ). On the complete graph Kg (g ≥ 2), this
yields the exact energy-DL constant λ∗g = [4 sin2 (π/(4g − 2))]−1 = [λmin (Dg−1 )]−1 ∼ (4/π 2 )g 2 ,
attained in the small-angle limit by an explicit cosine-step family and closing AAV’s factor-of-3
gap on Kg . Second, for L-layer commuting partitions with upper-triangular backward-degree
matrix M , intra-layer Pythagorean orthogonalization and Sion minimax duality
show that the
√
optimal weighted Cauchy–Schwarz relaxation constant is Clayer (M ) = ∥ M ∥22→2 , tightening
2
AAV’s upper bound gmax
by factors 2.00×–4.28× on standard 1D–4D bond lattices (and up to
8.00× on bipartite edge-star models). Third, for 2-layer Hamiltonians with bipartite degree
bounds (∆1 , ∆2 ), minimizing the Rayleigh quotient on the Jordan singular-value plane yields
−1
2
a closed-form contraction bound s∗ (γ; ∆1 , ∆2 ) = 1 − (∆−1
1 + ∆2 )γ + O(γ ) strictly below
−1
(1 + γ/ min(∆1 , ∆2 ))
for all γ > 0, matched to first order for every (∆1 , ∆2 ) ∈ Z2≥1 by
a rotated-GHZ multi-qubit family. Fourth, extending the potential framework of Khabbazi
Oskouei–Mancini–Wilde and O’Donnell–Venkateswaran to step-dependent Chebyshev-ratio
weights establishes the exact non-asymptotic finite-L QUB 1 − Tr(ΠL · · · Π1 ρΠ1 · · · ΠL ) ≤
PL
κ∗L k=1 Tr((I −Πk )ρ) for all mixed states ρ and L ≥ 1, with sharp constant κ∗L = 4 cos2 (π/(2L+
1)) = λmax (DL ). Thus λ∗n+1 = [λmin (Dn )]−1 and κ∗n = λmax (Dn ) are governed by the extreme
eigenvalues of the same operator Dn . Combining our 2-layer contraction bound with Kitaev’s
geometric lemma and a parity-tight
√ light-cone identity yields the 1D coarse-graining gap bound
γ̄ ≥ 1 − sech(⌊r/4⌋ arccosh(γ + 1 + 2γ)), illustrated numerically on 1D AKLT, Majumdar–
Ghosh, and ferromagnetic XXZ chains.

1

Introduction

Frustration-free local Hamiltonians H = m
i=1 Qi , in which every global ground state simultaneously minimizes each local interaction projector Qi , play a central role in quantum many-body
mathematical physics and quantum Hamiltonian complexity. Benchmark models include the Affleck–
Kennedy–Lieb–Tasaki (AKLT) spin-1 chain [4, 5], the Majumdar–Ghosh spin-1/2 dimer chain [25],
and the anisotropic ferromagnetic XXZ spin chain with kink-free boundary conditions [23, 28]. Rigorous analyses of gapped frustration-free ground states—spanning exponential clustering [17], oneand two-dimensional entanglement area laws [16, 10, 9, 7], finite-size spectral-gap criteria [22, 14, 6],
P

1


the martingale method [11, 27], and local spectral gap amplification [1, 13]—frequently approximate the global ground-space projector P0 by an ordered product of local ground-space projectors
Pi = I − Qi .
This approximation is quantified by the detectability lemma (DL), introduced by Aharonov,
Arad, Landau, and Vazirani [1, 2] in connection with quantum gap amplification and the quantum
PCP conjecture [3], and substantially simplified and sharpened by Anshu, Arad, and Vidick
(AAV) [8]. For any ordering of m orthogonal projectors Q1 , . . . , Qm whose non-commutativity
graph has maximum degree at most gmax , AAV proved that |ϕ⟩ = Λ|ψ⟩ := Pm · · · P1 |ψ⟩ satisfies
the energy-loss inequality

2
⟨ϕ|H|ϕ⟩ ≤ gmax
∥ψ∥2 − ∥ϕ∥2 ,
(1)
and hence, on the excited subspace P0⊥ = I − P0 where H|P ⊥ ≥ γ > 0,
0

2
gmax
∥ΛP0⊥ ∥2 ≤
.
2
γ + gmax

(2)

To demonstrate tightness of (1) up to a constant factor, AAV (Section III of [8]) constructed g rank1 projectors in C2 (complete non-commutativity graph Kg , with gmax = g −1) separated by uniform
small angles ϵi = iϵ starting from |0⟩. Using the elementary estimate sin2 ((g − i)ϵ) ≥ 12 (g − i)2 ϵ2 ,
P
(g−1)g(2g−1) 2
⊥ 2
they obtained g−1
ϵ , giving the lower bound (g − 1)(2g − 1)/12 (and
i=1 ∥Qi |ψg ⟩∥ ≥
12
2
2g
2
(g − 1) /12) after dividing by 1 − cos ϵ ∼ gϵ ; the exact small-ϵ limit of their uniform construction
is (g − 1)(2g − 1)/6 ∼ g 2 /3 (or g(2g − 1)/6 ∼ g 2 /3 if initialized at |ψ⟩ ∈ ran(P1 )), leaving a
factor-of-3 gap below their upper bound (g − 1)2 on Kg .
In the reverse direction, a converse to the detectability lemma lower-bounds ∥Λ|ψ⟩∥2 in terms
of ⟨ψ|H|ψ⟩. Following Sen’s square-root quantum union bound [31] and Wilde’s refinement [33],
Gao [12] proved the quadratic quantum union bound
1 − Tr ΠL · · · Π1 ρΠ1 · · · ΠL ≤ 4


L
X

Tr (I − Πk )ρ ,


(3)

k=1

with a single-parameter weighted refinement by Khabbazi Oskouei, Mancini, and Wilde [20]
(Theorem 2.1) and a streamlined geometric proof by O’Donnell and Venkateswaran [29]. O’Donnell
and Venkateswaran also proved that the constant 4 is asymptotically tight as L → ∞ via
alternating angles (−1)k δ in R2 . On 2-layer Hamiltonians, two-subspace angle-gap relations go
back to Jordan [19], Halmos [15], and Kitaev’s geometric lemma [21] (Lemma 14.4), as well as the
Fannes–Nachtergaele–Werner martingale framework [11, 27].
Combining (2) and (3) with a Chebyshev polynomial light-cone argument modeled on Gosset and
Huang [13], AAV [8] (Theorem 4) proved that coarse-graining a 1D nearest-neighbor frustration-free
chain to overlapping blocks of even size r amplifies the spectral gap to
1
1
γ̄ ≥ − exp − (r − 4)
4
2

r 


1.1

γ
.
2

(4)

Summary of Main Results

In this paper we sharpen both the forward detectability lemma and the finite-L quantum union
bound within a unified spectral framework governed by the n × n discrete Dirichlet–Neumann
Laplacian Dn = Bn⊤ Bn . Throughout, H denotes a finite-dimensional complex Hilbert space and
P
H= m
projector Hamiltonian (Q2i = Qi = Q∗i ) with non-trivial
i=1 Qi denotes a frustration-free
Tm
ground space {0} ̸= ker H = i=1 ker Qi =
̸ H, ground-space projector P0 , excited projector
P0⊥ = I − P0 , and spectral gap γ := λmin (H|P ⊥ ) > 0. Set Pi := I − Qi .
0

Theorem 1.1 (Spectral-Norm Arbitrary-Order DL and Exact Kg Constant). Let Q1 , . . . , Qm be
ordered arbitrarily, let Λ := Pm · · · P1 , and define the strictly upper-triangular non-commutativity
adjacency matrix A ∈ {0, 1}m×m by Aij := 1i<j, [Qi ,Qj ]̸=0 .
2


(a) (General spectral-norm bound.) For every |ψ⟩ ∈ H and |ϕ⟩ := Λ|ψ⟩,
⟨ϕ|H|ϕ⟩ ≤ ∥A∥22→2 ∥ψ∥2 − ∥ϕ∥2 ,


∥ΛP0⊥ ∥2 ≤

and consequently

∥A∥22→2
.
γ + ∥A∥22→2

(5)

(b) (Exact sharp energy-DL constant on Kg .) For m = g ≥ 2 projectors with complete noncommutativity graph Kg (maximum degree gmax = g − 1), ∥A∥22→2 = ∥Tg−1 ∥22→2 takes the
closed form
λ∗g :=

1
4 sin2

π
4g−2


−1
4
4
1
1
 = λmin (Dg−1 )
= 2 g2 − 2 g + 2 +
+ O(g −2 ),

π

π

π

12

(6)

strictly closing the factor-of-3 gap on Kg between AAV’s upper bound (g − 1)2 and their
uniform-angle lower bound (g − 1)(2g − 1)/6 for every g ≥ 3.
(c) (Limiting saturation on Kg .) For every g ≥ 2, an explicit cosine-step projector family
P
H(ϵ) = gk=1 Qk (ϵ) on C2 ⊕ C|gs⟩ (frustration-free via the decoupled ground state |gs⟩) with

step angles θk (ϵ) − θk−1 (ϵ) = ϵ cos (2(g−k)+1)π
(k = 2, . . . , g) and |ψ⟩ ∈ P0⊥ satisfies
4g−2
lim

ϵ→0+

⟨ϕ(ϵ)|H(ϵ)|ϕ(ϵ)⟩
= λ∗g .
∥ψ∥2 − ∥ϕ(ϵ)∥2

(7)

Remark 1.2 (Scope of sharpness in Theorem 1.1). Theorem 1.1(c) establishes sharpness of λ∗g
specifically for the energy inequality (5) on the complete graph Kg under the specified ordering
in the ϵ → 0+ limit (not for the spectral-gap form ∥ΛP0⊥ ∥2 ≤ λ/(γ + λ), nor across all maxdegree-(g − 1) graphs). On other graphs, ∥A∥22→2 can be loose: for K∆,∆ ordered side-by-side,
∥A∥22→2 = ∆2 whereas Theorem 1.3 yields ∆.
Next, consider a partition (L1 , . . . , LL ) of {1, . . . , m} into L ≥ 2 non-empty commuting layers
Q
([Qi , Qj ] = 0 for i, j ∈ Lα ), with layer projectors Πα := i∈Lα Pi and DL(H) := ΠL · · · Π1 . Define
(L−1)×(L−1)

the upper-triangular (L − 1) × (L − 1) inter-layer backward-degree matrix M ∈ Z≥0
(indexed by α ∈ {1, . . . , L − 1} and β ∈ {2, . . . , L}, so its main diagonal β = α + 1 carries
adjacent-layer overlaps) by
Mα,β := max {i ∈ Lα : [Qi , Qk ] ̸= 0}
k∈Lβ

and let

√

(α < β),

Mα,β := 0

(α ≥ β),

(8)

M denote its entrywise nonnegative square root.

Theorem 1.3 (Layer-Pythagorean Orthogonalization and Minimax Weighted Cauchy–Schwarz
PL P
Bound). Let H =
α=1
i∈Lα Qi be an L-layer frustration-free projector Hamiltonian with
backward-degree matrix M .
(a) (Exact minimax of the weighted layer-Pythagorean relaxation.) For every |ψ⟩ ∈ H with
|ϕ⟩ = DL(H)|ψ⟩,
⟨ϕ|H|ϕ⟩ ≤ Clayer (M ) ∥Π1 ψ∥2 − ∥ϕ∥2 ,
√
X
Mα,β
Clayer (M ) := inf max
= ∥ M ∥22→2 ,
θ
θ∈Θ(M ) 2≤β≤L
α<β, M
>0 α,β


(9)

α,β

where Θ(M ) is the set of positive weights satisfying β>α, Mα,β >0 θα,β = 1 for each α with nonempty
neighborhood
(with Clayer (0) := 0 when M = 0). Consequently, ∥ DL(H)P0⊥ ∥2 ≤
√ forward
√
2
2
∥ M ∥2→2 /(γ + ∥ M ∥2→2 ).
P

3


(b) (Closed-form r-regular lattice upper bounds.) Suppose that every projector in layer Lα fails
to commute with exactly r projectors in every other layer Lβ (β =
̸ α), so Mα,β = r for all

−1
∗
1 ≤ α < β ≤ L and gmax = r(L − 1). Then Clayer (M ) = r λL = r 4 sin2 (π/(4L − 2)) .
2
Relative to AAV’s upper bound gmax
= r2 (L−1)2 , this tightens the energy-DL upper bound by an
2
asymptotic
factor (π /4)r as L → ∞: specifically, Clayer = 2 vs. 4 for 1D bond chains (2.00×),
√
3 + 5 = 2φ2 ≈ 5.2361 vs. 16 for 2D honeycomb bonds (3.06×), [2 sin2 (π/14)]−1 ≈ 10.0978
vs. 36 for 2D square bonds (3.57×), [2 sin2 (π/22)]−1 ≈ 24.6871 vs. 100 for 2D triangular
and 3D cubic bonds (4.05×), and asymptotically (32/π 2 )D2 vs. 16D2 (π 2 /2 ≈ 4.935×) for
D-dimensional hypercubic bonds.
(c) (Limiting energy-DL saturation on K1,∆ .) For L = 2 and any ∆ ≥ 1, the ∆-qubit rotated-GHZ
star-graph Hamiltonian on (C2 )⊗∆ ⊕ C|gs⟩ (with M1,2 = ∆ and Q0 of rank 2∆ − 1) satisfies
⟨ϕ|H|ϕ⟩/(1 − ∥ϕ∥2 ) = ∆ cos2 θ → ∆ = Clayer as θ → 0+ .
√
Remark 1.4 (Scope of optimality in Theorem 1.3). The equality Clayer (M ) = ∥ M ∥22→2 certifies
optimality within the weighted Cauchy–Schwarz relaxation over Θ(M ), not optimality of the true
detectability constant for general L-layer lattices. Limiting energy-DL saturation is established
here for L = 2 stars (K1,∆ ) and r = 1 complete graphs (KL , Theorem 1.1); the lattice ratios in
2 .
part (b) and Table 2 compare upper bounds against AAV’s gmax
For 2-layer (bipartite) Hamiltonians, converting (9) directly into a spectral-gap contraction
bound loses a factor of 2 because |ϕ⟩ = Π2 Π1 |ψ⟩ satisfies H2 |ϕ⟩ = 0 and therefore cannot be the
ground state of H|P ⊥ . Restoring symmetry between the two layers on the Jordan singular-value
0
plane eliminates this factor.
Theorem 1.5 (Bipartite Jordan–Bisector DL and Harmonic-Degree Sharpness). Let H = H1 +
P
P
H2 = i∈L1 Qi + k∈L2 Qk be any 2-layer frustration-free projector Hamiltonian, let ∆1 ≥
maxi∈L1 degL2 (i) and ∆2 ≥ maxk∈L2 degL1 (k) be positive upper bounds on the bipartite degrees
(∆1 , ∆2 ≥ 1), and let c := ∥Π2 Π1 P0⊥ ∥ ∈ [0, 1).
(a) (Jordan–Bisector contraction bound.) Whenever c ∈ (0, 1), the spectral gap satisfies
γ≤

(∆1 + ∆2 ) −

p

(∆1 − ∆2 )2 + 4c2 ∆1 ∆2
.
2c2

(10)

For all c ∈ [0, 1) (including c = 0), this inverts in closed form to
∥Π2 Π1 P0⊥ ∥2 ≤ s∗ (γ; ∆1 , ∆2 ) :=

B+

p

2∆1 ∆2
,
B 2 − 4γ 2 ∆1 ∆2

B := ∆1 ∆2 + γ(∆1 + ∆2 ). (11)

When ∆1 = ∆2 = ∆, this simplifies to
∥Π2 Π1 P0⊥ ∥ ≤

2
p
,
1 + 1 + 4γ/∆

∥Π2 Π1 P0⊥ ∥2 ≤

2
p
1 + 1 + 4γ/∆

!2

.

(12)

(b) (Strict global dominance.) For every γ > 0 and ∆1 , ∆2 ≥ 1,
s∗ (γ; ∆1 , ∆2 ) <

1
1
≤
,
2
1 + γ/ min(∆1 , ∆2 )
1 + γ/gmax

(13)

−1
2
where gmax := max(∆1 , ∆2 ). As γ → 0+ , s∗ (γ; ∆1 , ∆2 ) = 1−(∆−1
1 +∆2 )γ +O(γ ), improving
−2 by the factor g 2 (∆−1 + ∆−1 ). In particular, when
AAV’s small-gap upper-bound slope gmax
max
1
2
∆1 = ∆2 = ∆ = gmax this ratio equals 2∆ (4× on 1D chains, 6× on 2D kagome triangles, 8×
on edge-spin 2D checkerboard plaquettes), while on asymmetric bipartite edge-spin star models
2 (∆−1 + ∆−1 ) equals
with (∆1 , ∆2 ) = (3, 2) (2D heavy-hex) and (4, 2) (2D Lieb) the ratio gmax
1
2
7.5× and 12×, respectively.

4


(c) (Universal first-order sharpness.) For every (∆1 , ∆2 ) ∈ Z2≥1 , the explicit max(∆1 , ∆2 )-qubit
rotated-GHZ complete bipartite Hamiltonian H∆1 ,∆2 (θ) on (C2 )⊗ max(∆1 ,∆2 ) ⊕ C|gs⟩ has exact
non-commutativity degrees (∆1 , ∆2 ) and satisfies
∥Π2 Π1 P0⊥ ∥2 = cos2 θ = 1 −


1
1
+
γ + O(γ 2 )
∆1 ∆2


(θ → 0+ ),

(14)

matching the exact leading-order Taylor expansion of s∗ (γ; ∆1 , ∆2 ) for all (∆1 , ∆2 ) ∈ Z2≥1 .
For the converse direction on 2-layer Hamiltonians, we record the classical two-subspace bound
resulting directly from Jordan’s lemma [19, 15] and Kitaev’s geometric lemma [21] (Lemma 14.4).
Proposition 1.6 (Two-Layer Converse via Kitaev’s Geometric Lemma [21]). For every 2-layer
frustration-free projector Hamiltonian H = H1 + H2 ,
∥Π2 Π1 P0⊥ ∥ ≥ (1 − γ)+ ,

∥Π2 Π1 P0⊥ ∥2 ≥ (1 − γ)2+ ≥ 1 − 2γ.

hence

(15)

Turning to arbitrary finite layer counts L ≥ 1, our next main result extends the single-parameter
potential framework of [20, 29] to step-dependent Chebyshev-ratio weights, yielding the exact
non-asymptotic finite-L quantum union bound and its spectral pairing with Theorem 1.1.
Theorem 1.7 (Exact Finite-L Quantum Union Bound, Converse DL, and Spectral Pairing). Let
Π1 , . . . , ΠL (L ≥ 1) be arbitrary orthogonal projectors on a Hilbert space H and let ρ be any density
operator on H with individual failure probabilities εk := Tr((I − Πk )ρ).
(a) (Exact finite-L QUB.) For every L ≥ 1 and every density operator ρ,
1 − Tr ΠL · · · Π1 ρΠ1 · · · ΠL


≤ κ∗L

L
X

εk ,

k=1

κ∗L := 4 cos2


π
2L + 1


= λmax (DL ).

(16)

√
In particular, κ∗1 = 1, κ∗2 = φ2 = (3 + 5)/2 ≈ 2.6180, κ∗3 = 4 cos2 (π/7) ≈ 3.2470, κ∗4 =
4 cos2 (π/9) ≈ 3.5321, and κ∗L = 4−π 2 /L2 +O(L−3 ), strictly improving the unweighted constant
4 of [12, 29] for every finite L ≥ 1, and strictly improving the uniform worst-case coefficient
of the single-parameter weighted family of [20, 29] for every L ≥ 3 (Proposition 5.1).
(b) (Exact limiting saturation for every L ≥ 1.) For every L ≥ 1, the single-qubit
alternating
2kπ
k
sine projector family Πk (ϵ) = |vk (ϵ)⟩⟨vk (ϵ)| at angles θk (ϵ) = (−1) ϵ sin 2L+1 relative to |0⟩
satisfies
1 − ∥ΠL (ϵ) · · · Π1 (ϵ)|0⟩∥2
lim PL
= κ∗L .
(17)
2
ϵ→0+
∥(I
−
Π
(ϵ))|0⟩∥
k
k=1
(c) (Converse DL and Dirichlet–Neumann spectral pairing.) For every L-layer frustration-free
projector Hamiltonian H, every state ρ satisfies Tr(DL(H)ρ DL(H)∗ ) ≥ 1−κ∗L Tr(Hρ), whence
∥ DL(H)P0⊥ ∥2 ≥ 1 − κ∗L γ. Moreover, the sharp Kn+1 energy-DL constant λ∗n+1 of Theorem 1.1
and the sharp n-projector QUB constant κ∗n of (16) are determined by the minimum and
maximum eigenvalues of the identical discrete Dirichlet–Neumann Laplacian Dn = Bn⊤ Bn :

−1
λ∗n+1 = λmin (Dn )
=

1

,
π

4 sin2 4n+2

κ∗n = λmax (Dn ) = 4 cos2


π
.
2n + 1


(18)

Finally, combining Theorem 1.5(a), Proposition 1.6 (Kitaev’s geometric lemma [21]), and a selfcontained parity-tight light-cone identity yields a sharpened 1D coarse-graining gap amplification
bound, together with an analytic 1-magnon saturation identity on the open 1D ferromagnetic XXZ
chain.

5


Theorem 1.8 (Sharp 1D Coarse-Graining Gap Amplification and 1-Magnon XXZ Exactness). Let
P −1
H= N
j=1 Qj,j+1 be a 1D nearest-neighbor frustration-free projector Hamiltonian with spectral
gap γ > 0.
(a) (Sharp coarse-graining gap amplification.) For any even block size r = 2b ≥ 4 (b ≥ 2)
and integer block count Kblk ≥ 2 with N = (Kblk + 1)b (so the Kblk overlapping blocks
Sα = {(α − 1)b + 1, . . . , (α + 1)b} for α = 1, . . . , Kblk cover {1, . . . , N } and every bond lies
P blk
inside at least one Sα ), let H̄ = K
α=1 Q̄α be the coarse-grained block-projector Hamiltonian
and set q := ⌊r/4⌋. Then the spectral gap γ̄ of H̄ satisfies


γ̄ ≥ 1 − sech q arccosh γ +

p

1 + 2γ


> 1 − 2 exp −q arccosh γ +

1 + 2γ

p


.

(19)

Relative to AAV’s bound (4), replacing Gao’s general converse on the 2-layer Hamiltonian H̄
with Kitaev’s geometric lemma (Proposition 1.6) raises the asymptotic ceiling from 1/4 to 1,
while
Theorem 1.5(a)
light-cone identity steepen the small-γ exponent by
√
√ √and the parity-tight
√
2 (from (r/(2 2)) γ to (r/2) γ) and yield strict gap amplification γ̄ > γ already at r = 4
(q = 1) for every γ ∈ (0, γ∗ ), where γ∗ ≈ 0.456311 is the unique real root of 2−6γ +4γ 2 −γ 3 = 0
(and in particular on (0, 1/3]).
(b) (Exact 1-magnon saturation on 1D ferromagnetic XXZ.) For every anisotropy η > 1 and chain
length N ≥ 3, the 1D open-boundary frustration-free ferromagnetic XXZ chain satisfies exact
equality ∥Π2 Π1 P0⊥ |n↓ =1 ∥2 = (1 − γ)2 on its 1-magnon sector (where the Koma–Nachtergaele
spectral gap γ = 1 − η −1 cos(π/N ) ∈ (0, 1) is attained).

1.2

Reproducibility and Supplementary Companion Artifacts

All theorems and propositions in this paper are proved analytically and self-containedly in Sections 2–6; no proof depends on computer assistance. To support reproducibility and numerical benchmarking, a public MIT companion repository (https://github.com/lluiseriksson/
detectability-spectral-duality-lean4) provides SymPy symbolic verification scripts (src/
verify_zero_float.py), 75-dps mpmath.iv interval enclosures for Tables 1–3 and γ∗ together
with standard IEEE-754 float64 exact-diagonalization scripts for Tables 4–5 (src/hp_certify.
py), a standalone pure-Init Lean 4 file covering elementary discrete algebraic and cleareddenominator shadows (lean/DetectabilityDuality/CoreAlgebra.lean), and a pytest regression
suite (tests/test_detectability_duality.py). Appendix A summarizes the exact algebraic
statements checked by the SymPy and Lean 4 companions; we emphasize explicitly that the
Lean 4 file covers only elementary discrete/integer identities, not Hilbert-space operator theory or
trigonometry.

2

Discrete Dirichlet–Neumann Spectral Theory and Proof of
Theorem 1.1

We first record the exact spectral decomposition of the n × n discrete Dirichlet–Neumann Laplacian
Dn = Bn⊤ Bn , a classical tridiagonal pseudo-Toeplitz spectrum [30, 24] closely linked to Chebyshev
polynomials of the third and fourth kind [26], which determines the operator norm of the uppertriangular summation matrix Tn as well as both λ∗n+1 and κ∗n .
Lemma 2.1 (Exact Spectrum of the Discrete Dirichlet–Neumann Laplacian). For n ≥ 1, let
Tn ∈ Rn×n be the upper-triangular summation matrix (Tn )ij := 1i≤j and let Bn ∈ Rn×n be the
lower-bidiagonal backward-difference matrix defined by (Bn x)1 := x1 and (Bn x)k := xk − xk−1 for
2 ≤ k ≤ n. Then:
(a) Bn⊤ Tn = In and Tn Bn⊤ = In , hence (Tn⊤ Tn )−1 = Bn⊤ Bn =: Dn and ∥Tn ∥22→2 = [λmin (Dn )]−1 .
6


(b) The symmetric tridiagonal matrix Dn = Bn⊤ Bn has entries (Dn )ii = 2 for 1 ≤ i ≤ n − 1,
(Dn )nn = 1, (Dn )i,i±1 = −1, and 0 otherwise. Its eigenvalues are
2
µ(n)
r = 4 sin


(2r − 1)π
4n + 2


(2r − 1)π
= 2 − 2 cos
,
2n + 1


r = 1, 2, . . . , n.

(20)

(c) The extreme eigenvalues of Dn are
λmin (Dn ) = 4 sin

2


π
,
4n + 2


λmax (Dn ) = 4 sin
(min)

The eigenvector for λmin (Dn ) is vk
(max)

λmax (Dn ) is vk

2


(2n − 1)π
4n + 2


= 4 cos

2


π
. (21)
2n + 1


kπ
= sin 2n+1
(1 ≤ k ≤ n), while the eigenvector for


2kπ
= (−1)k−1 sin 2n+1
(1 ≤ k ≤ n). The top right singular vector of Tn


jπ
coincides with v (min) and has components d∗j = sin 2n+1
= cos (2(n−j)+1)π
(1 ≤ j ≤ n).
4n+2


Proof. Part (a) is immediate: (Bn⊤ )ij = δi,j − δi+1,j , so (Tn Bn⊤ )ik = nj=i (δj,k − δj+1,k ) = 1i≤k −
1i≤k−1 = δi,k . Thus Tn = (Bn⊤ )−1 , giving (Tn⊤ Tn )−1 = Tn−1 (Tn⊤ )−1 = Bn⊤ Bn = Dn and ∥Tn ∥22→2 =
λmax (Tn⊤ Tn ) = [λmin (Dn )]−1 .
P
For (b), direct multiplication gives (Bn⊤ Bn )ij = nk=1 (Bn )ki (Bn )kj , which equals 2 for i = j < n,
1 for i = j = n, and −1 for |i − j| = 1. For any ϕ ∈ (0, π), the vector uk = sin(kϕ) (k = 1, . . . , n)
satisfies u0 = 0 and the interior relation 2uk − uk−1 − uk+1 = (2 − 2 cos ϕ)uk for 1 ≤ k ≤ n − 1. At
the Neumann endpoint k = n, un − un−1 = (2 − 2 cos ϕ)un is equivalent to un+1 = un , i.e.,
P

0 = sin((n + 1)ϕ) − sin(nϕ) = 2 cos (n + 21 )ϕ sin(ϕ/2).

(22)


Since sin(ϕ/2) > 0 on (0, π), the n distinct solutions are ϕr = (2r−1)π
2n+1 (r = 1, . . . , n), giving (20)
2
via 2 − 2 cos ϕr = 4 sin (ϕr /2).
(n)
For (c), µr is strictly increasing in r, so r = 1 yields λmin (Dn ) with uk = sin(kπ/(2n + 1))
π
π
and r = n yields λmax (Dn ) = 4 sin2 ( π2 − 2n+1
) = 4 cos2 ( 2n+1
) with
(n)

uk = sin


(2n − 1)kπ
2n + 1


= sin kπ −

2kπ
2n + 1


= (−1)k−1 sin


2kπ
.
2n + 1


(23)

Since (Tn⊤ Tn )−1 = Dn , the top right singular vector of Tn coincides with the bottom eigenvector
v (min) of Dn , whose components satisfy the complementary-angle identity
d∗j = sin


jπ
2n + 1


π
jπ
= cos
−
2 2n + 1


(2(n − j) + 1)π
= cos
4n + 2


(1 ≤ j ≤ n).

(24)

Proof of Theorem 1.1. Part (a). Set |ψ0 ⟩ := |ψ⟩, |ψk ⟩ := Pk |ψk−1 ⟩ for 1 ≤ k ≤ m (so |ψm ⟩ = |ϕ⟩),
and |δk ⟩ := Qk |ψk−1 ⟩. Since Pk = I − Qk is an orthogonal projector, |ψk−1 ⟩ = |ψk ⟩ + |δk ⟩ with
|ψk ⟩ ⊥ |δk ⟩, yielding the exact Pythagorean telescoping identity
∥ψ∥2 − ∥ϕ∥2 =

m
X

∥δk ∥2 .

(25)

k=1

Fix i ∈ {1, . . . , m} and let Si+ := {k > i : [Qi , Qk ] ̸= 0}. For any k > i with k ∈
/ Si+ , Qi commutes
with Pk , so ∥Qi |ψk ⟩∥ = ∥Pk Qi |ψk−1 ⟩∥ ≤ ∥Qi |ψk−1 ⟩∥. For any k ∈ Si+ , |ψk ⟩ = |ψk−1 ⟩ − |δk ⟩ gives
∥Qi |ψk ⟩∥ ≤ ∥Qi |ψk−1 ⟩∥ + ∥Qi |δk ⟩∥ ≤ ∥Qi |ψk−1 ⟩∥ + ∥δk ∥. Unfolding this recursion downwards from
k = m to k = i, where Qi |ψi ⟩ = Qi Pi |ψi−1 ⟩ = 0, gives
∥Qi |ϕ⟩∥ ≤

X
k∈Si+

7

∥δk ∥ = (Ad)i ,

(26)


where d := (∥δ1 ∥, . . . , ∥δm ∥)⊤ ∈ Rm
≥0 . Summing the squares over i = 1, . . . , m yields
⟨ϕ|H|ϕ⟩ =

m
X

∥Qi |ϕ⟩∥2 ≤ ∥Ad∥22 ≤ ∥A∥22→2 ∥d∥22 = ∥A∥22→2 ∥ψ∥2 − ∥ϕ∥2 .


(27)

i=1

If |ψ⟩ ∈ P0⊥ , then P0 |ϕ⟩ = P0 Pm · · · P1 |ψ⟩ = P0 |ψ⟩ = 0 (since P0 Pk = P0 for every k), so |ϕ⟩ ∈ P0⊥
and ⟨ϕ|H|ϕ⟩ ≥ γ∥ϕ∥2 . Rearranging (γ + ∥A∥22→2 )∥ϕ∥2 ≤ ∥A∥22→2 ∥ψ∥2 yields (5) (including at
A = 0, where Λ = P0 gives 0 ≤ 0).
Part (b). For G = Kg , Aij = 11≤i<j≤g , so A is obtained from Tg−1 by prepending a
zero column and appending a zero row; hence ∥A∥22→2 = ∥Tg−1 ∥22→2 . By Lemma 2.1(a,c) with
n = g − 1, ∥Tg−1 ∥22→2 = [4 sin2 (π/(4g − 2))]−1 = λ∗g . The large-g Laurent expansion follows from
csc2 x = x−2 + 1/3 + O(x2 ) at x = π/(4g − 2).

jπ 
Part (c). On H = C2 ⊕ C|gs⟩, set d∗j := sin 2g−1
= cos (2(g−j)−1)π
for j = 1, . . . , g − 1,
4g−2
∗
⊤
θ1 (ϵ) := 0, and θk (ϵ) := ϵ k−1
j=1 dj for k = 2, . . . , g. Define unit vectors |uk ⟩ := (cos θk , sin θk , 0) ,
|φk ⟩ := (sin θk , − cos θk , 0)⊤ , and rank-1 orthogonal projectors Qk (ϵ) := |φk ⟩⟨φk |. Then Qk (ϵ)|gs⟩ =
P
0 for all k, so H(ϵ) = gk=1 Qk (ϵ) is frustration-free via the decoupled ground state |gs⟩. Two
rank-1 projectors Qj (ϵ), Qk (ϵ) in C2 commute if and only if θk (ϵ) − θj (ϵ) ∈ π2 Z; hence for every
π
0 < ϵ < Pg−1
, every pair j < k satisfies 0 < θk (ϵ) − θj (ϵ) < π/2, guaranteeing both
∗

P

2

j=1

dj

[Qj (ϵ), Qk (ϵ)] ̸= 0 (exact interaction graph Kg ) and ker H(ϵ) = C|gs⟩. Taking |ψ⟩ := |u1 ⟩ ∈ P0⊥ ,
sequential projection Pk = I − Qk maps |uk−1 ⟩ to cos(θk − θk−1 )|uk ⟩, whence
|ϕ(ϵ)⟩ =

g−1
Y


cos(ϵd∗j ) |ug ⟩.

(28)

j=1

As ϵ → 0+ , the squared-norm loss is
1 − ∥ϕ(ϵ)∥ = 1 −
2

g−1
Y


1 − ϵ (d∗j )2 + O(ϵ4 ) = ϵ2
2

j=1

g−1
X

(d∗j )2 + O(ϵ4 ),

(29)

j=1

while the energy of |ϕ(ϵ)⟩ is
⟨ϕ(ϵ)|H(ϵ)|ϕ(ϵ)⟩ = ∥ϕ(ϵ)∥

2

g−1
X

sin2 θg (ϵ) − θi (ϵ) = ϵ2 ∥Tg−1 d∗ ∥22 + O(ϵ4 ).


(30)

i=1

Because d∗ is the top right singular vector of Tg−1 by Lemma 2.1(c), letting ϵ → 0+ yields
∥Tg−1 d∗ ∥22 /∥d∗ ∥22 = ∥Tg−1 ∥22→2 = λ∗g .

3

Layer-Pythagorean Orthogonalization and Minimax Lattice
Bounds

In lattice spin Hamiltonians, local terms are partitioned into L commuting layers (L1 , . . . , LL )
rather than applied as an unstructured chain. Commutativity within each layer eliminates the
intra-layer Cauchy–Schwarz factor via exact pairwise orthogonality.
Lemma 3.1 (Intra-Layer Pythagorean Telescoping). Let Lβ = {j1 , . . . , js } be a non-empty
Q
commuting layer of orthogonal projectors {Qj }j∈Lβ with Pj = I − Qj and Πβ = j∈Lβ Pj . Fix any
vector |χ⟩ ∈ H, define the telescoping increments
(β)

|δja ⟩ := Qja

a−1
Y


Pjr |χ⟩

r=1

8

(1 ≤ a ≤ s),

(31)


+
and let Qi be any orthogonal projector whose non-commuting subset in Lβ is Si,β
:= {k ∈ Lβ :
[Qi , Qk ] ̸= 0}. Then
v
(β)

∥Qi Πβ |χ⟩∥ ≤ ∥Qi |χ⟩∥ + u
t

u X

(32)

∥δk ∥2 .

+
k∈Si,β

+
Proof. Write Si,β
= {k1 , . . . , kd } ordered according to the fixed enumeration j1 < j2 < · · · < js of Lβ
(if d = 0, Qi commutes with Πβ and (32) is immediate). Because all Pj (j ∈ Lβ ) mutually commute
Q
+
and Qi commutes with every Pj for j ∈ Lβ \Si,β
, set Ai,β := j∈Lβ \S + Pj (an orthogonal projector,
i,β

so ∥Ai,β ∥ ≤ 1). Using the algebraic telescoping identity I −
Q
decompose Πβ = Ai,β du=1 Pku as
d
X

Qi Πβ |χ⟩ = Ai,β Qi |χ⟩ − Qi

u=1 Pku =

Qd

Pd

r=1 Qkr

u=1 Pku , we

Qr−1

(33)

|ur ⟩,

r=1

|ur ⟩ :=


Y

Pj

h

Y

Qkr

+
j∈Lβ \Si,β
j>kr

i

Pj |χ⟩ =


Y


(β)

Pj |δkr ⟩.

+
j∈Lβ \Si,β
j>kr

j∈Lβ
j<kr

The vectors {|ur ⟩}dr=1 are strictly pairwise orthogonal: for 1 ≤ r < r′ ≤ d, since all operators in
Lβ commute, |ur ⟩ ∈ ran(Qkr ), whereas kr < kr′ ensures |ur′ ⟩ carries the factor Pkr = I − Qkr so
|ur′ ⟩ ∈ ran(Pkr ). Because Qkr Pkr = 0, ⟨ur |ur′ ⟩ = 0 for all r =
̸ r′ . By the Pythagorean theorem
Q
and contractivity of Ai,β , Qi , and j>kr , j ∈S
/ + Pj ,
i,β

∥Qi Πβ |χ⟩∥ ≤ ∥Ai,β Qi |χ⟩∥ + ∥Qi ∥

d
X

v
v
u d
u d
uX
uX (β)
t
2
|ur ⟩ ≤ ∥Qi |χ⟩∥ +
∥ur ∥ ≤ ∥Qi |χ⟩∥ + t
∥δkr ∥2 .
r=1

r=1

r=1

(34)

Proof of Theorem 1.3. Part (a). Set |ψ0 ⟩ := |ψ⟩ and |ψβ ⟩ := Πβ |ψβ−1 ⟩ for 1 ≤ β ≤ L (so
|ψL ⟩ = |ϕ⟩). Since each Πβ is an orthogonal projector, Pythagoras within each layer gives
∥Π1 ψ∥2 − ∥ϕ∥2 =

L
X

∥ψβ−1 ∥2 − ∥ψβ ∥2 =


β=2

L X
X

(β)

∥δk ∥2 .

(35)

β=2 k∈Lβ

For i ∈ LL , Qi |ϕ⟩ = Qi ΠL |ψL−1 ⟩ = 0. For i ∈ Lα with 1 ≤ α ≤ L − 1, unfolding Lemma 3.1
downwards from β = L to β = α + 1 (terminating at Qi |ψα ⟩ = 0) gives
X

∥Qi |ϕ⟩∥ ≤

β>α, Mα,β >0

v X
u
(β)
u
∥δk ∥2 .
t

(36)

+
k∈Si,β

−
For each k ∈ Lβ and α < β, define the backward neighborhood Sk,α
:= {i ∈ Lα : [Qi , Qk ] ̸= 0},
−
so |Sk,α | ≤ Mα,β by (8). If M = 0, then all layers mutually commute, Qi |ϕ⟩ = 0 for all i, and
√
Clayer (0) = ∥ 0∥22→2 = 0 holds trivially. Assume M ̸= 0. For any weight vector θ ∈ Θ(M ),
Cauchy–Schwarz gives
X
1 X
(β)
∥Qi |ϕ⟩∥2 ≤
∥δk ∥2 .
(37)
θ
+
β>α, M
>0 α,β
k∈Si,β

α,β

Summing over α ∈ {1, . . . , L − 1} and i ∈ Lα and interchanging the order of summation yields
⟨ϕ|H|ϕ⟩ ≤

L X
X


X


β=2 k∈Lβ

α<β, Mα,β



≤  max

2≤β≤L

−
|Sk,α
|

θ
>0 α,β


 ∥δ (β) ∥2
k



X
α<β, Mα,β


Mα,β 
∥Π1 ψ∥2 − ∥ϕ∥2 .
θ
>0 α,β

9

(38)


Taking the infimum over θ ∈ Θ(M
√ ) establishes the first inequality in (9).
We now prove Clayer (M ) = ∥ M ∥22→2 for every nonnegative upper-triangular
M ̸= 0 (including
√
2
sparse matrices with zero entries). First, weak duality Clayer (M ) ≥ ∥ M ∥2→2 : for any θ ∈ Θ(M )
P
and any probability vector p ∈ ∆L−1 (pβ ≥ 0, L
β=2 pβ = 1), Cauchy–Schwarz on each row α with
non-empty forward neighborhood gives
max

X

2≤β≤L

α<β, Mα,β

L−1
X
X
Mα,β
≥
θ
α=1 β>α, M
>0 α,β

α,β

L−1
2
√
XX q
pβ Mα,β
Mα,β pβ = ∥ M u∥22 ,
≥
θα,β
α=1 β>α
>0

(39)

√
where uβ := pβ ≥ 0 satisfies ∥u∥2 = 1. Taking the maximum over u ≥ 0 (∥u∥2 = 1) and using
√
√
entrywise nonnegativity of M [18] gives Clayer (M ) ≥ ∥ M ∥22→2 . Conversely, for any ε > 0, define
Q
(ε)
Mα,β := Mα,β + ε (1 ≤ α < β ≤ L). For any full-support weight vector θ ∈ Θ := L−1
α=1 {θα,· > 0 :

PL
P
δ>α, Mα,δ >0 θα,δ ≥
β=α+1 θα,β = 1}, renormalizing on each non-empty row via θ̃α,β := θα,β /
θα,β produces θ̃ ∈ Θ(M ) with
(ε)

β−1

X Mα,β
Mα,β
max
≤ max
.
2≤β≤L
2≤β≤L
θ
θ̃
α=1 α,β
α<β, Mα,β >0 α,β

(40)

X

(ε)

β−1
Here ∆L−1 is compact and convex, Θ is convex, and (p, θ) 7→ L
β=2 pβ
α=1 Mα,β /θα,β is continuous,
linear (hence concave) in p, and convex in θ. Applying Sion’s minimax theorem [32] (which requires
compactness of only one domain) yields

P

Clayer (M ) ≤ inf max

Mα,β

β=2

α=1

θα,β

L−1
X

L
X

θ∈Θ p∈∆L−1

=

max

∥u∥2 =1, u≥0

(ε)

β−1
X

L
X

pβ

r

= max

(ε)

(ε)

L−1
X

p∈∆L−1

α=1

2

p

Mα,β uβ

P

P

L
X
pβ Mα,β

inf

θ
=1 β=α+1
β>α α,β

= ∥ M (ε) ∥22→2 ,

θα,β
(41)

α=1 β=α+1

q

(ε)

where the inner infimum over the open simplex Θ equals ( β>α Mα,β pβ )2 even on boundary
+
points p ∈ ∂∆L−1 where some
with pβ = 0. Letting
√ pβ 2= 0, by letting θα,β → 0 on indices
√
+
2
ε → 0 gives Clayer (M ) ≤
∥
M
∥
,
establishing
C
(M
)
=
∥
M
∥
layer
2→2
2→2 . The spectral-gap
√
√
bound ∥ DL(H)P0⊥ ∥2 ≤ ∥ M ∥22→2 /(γ + ∥ M ∥22→2 ) follows immediately from γ∥ϕ∥2 ≤ ⟨ϕ|H|ϕ⟩
and ∥Π1 ψ∥2 ≤ ∥ψ∥2 .
Part (b). Under the√ r-regularity hypothesis,
α,β = r for every 1 ≤ α < β ≤ L and
√ M
√
2
gmax = r(L − 1). Then M = r TL−1 , so ∥ M ∥2→2 = r∥TL−1 ∥22→2 = rλ∗L by Lemma 2.1.
Each standard lattice count in Table 2 follows directly from its edge or plaquette coloring: on a
D-dimensional hypercubic lattice, bonds split into L = 2D commuting layers (even and odd along
each axis), and each bond touches one bond of every other color at each endpoint, giving exact
r = 2 regularity and gmax = 2(2D − 1) = 4D − 2. On the 2D checkerboard plaquette model with
spins on the edges of the square lattice (vertices of the medial checkerboard lattice), alternating
black and white 4-edge plaquettes form L = 2 commuting layers with ∆1 = ∆2 = 4. Similarly,
placing spins on the edges of a bipartite vertex graph with bipartition V = A ⊔ B of vertex degrees
(∆1 , ∆2 ) and assigning star projectors Qv to vertices v ∈ A (layer L1 ) and u ∈ B (layer L2 ) yields
L = 2 commuting layers with exact bipartite overlap degrees (∆1 , ∆2 ): (3, 2) on the 2D heavy-hex
lattice and (4, 2) on the 2D Lieb lattice.
Part (c). On H = (C2 )⊗∆ ⊕ C|gs⟩ with θ ∈ (0, π/2), let Qi := |1⟩⟨1|i ⊕ 0 (i = 1, . . . , ∆) form
(2)
layer L1 , so Π1 = |0⊗∆ ⟩⟨0⊗∆ | ⊕ |gs⟩⟨gs|. Let L2 = {Q0 } where P0 = I − Q0 := |w⟩⟨w| ⊕ |gs⟩⟨gs|
with |w⟩ := cos θ|0⊗∆ ⟩ + sin θ|1⊗∆ ⟩ (so Q0 has rank 2∆ − 1). Then [Qi , Q0 ] ̸= 0 for every
i = 1, . . . , ∆ (M1,2 = ∆), ker H = C|gs⟩, and for |ψ⟩ = |0⊗∆ ⟩ ∈ P0⊥ , |ϕ⟩ = Π2 Π1 |ψ⟩ = cos θ|w⟩
satisfies 1 − ∥ϕ∥2 = sin2 θ and ⟨ϕ|H|ϕ⟩ = ∆ cos2 θ sin2 θ. Hence ⟨ϕ|H|ϕ⟩/(1 − ∥ϕ∥2 ) = ∆ cos2 θ → ∆
as θ → 0+ .
P

10


4

Bipartite Jordan–Bisector Contraction and Two-Layer Converse

Proof of Theorem 1.5. Part (a). Since H = H1 + H2 is frustration-free with ker H = ran(Π1 ) ∩
ran(Π2 ) = ran(P0 ), we have P0 Πα = Πα P0 = P0 for α = 1, 2, so both Π1 and Π2 leave P0⊥ invariant.
Let c := ∥Π2 Π1 P0⊥ ∥. If c = 0, (11) holds trivially. Assume c > 0. Because H is finite-dimensional,
P0⊥ Π1 Π2 Π1 P0⊥ attains its top eigenvalue c2 at a unit eigenvector |ψ⟩ ∈ ran(Π1 ) ∩ P0⊥ . Note that
c < 1, because c = 1 would force |ψ⟩ ∈ ran(Π1 ) ∩ ran(Π2 ) = ran(P0 ), contradicting |ψ⟩ ∈ P0⊥ . Set
|ϕ̃⟩ := c−1 Π2 |ψ⟩ ∈ ran(Π2 ) ∩ P0⊥ . Then
Π1 |ϕ̃⟩ = c−1 Π1 Π2 Π1 |ψ⟩ = c|ψ⟩,

Π2 |ψ⟩ = c|ϕ̃⟩,

⟨ψ|ϕ̃⟩ = ⟨ψ|Π1 |ϕ̃⟩ = c.

(42)

Applying Theorem 1.3(a) with L = 2 to the ordered partition (L1 , L2 ) (whose 1 × 1 backwarddegree matrix is maxk∈L2 degL1 (k) ≤ ∆2 ) and to the reversed partition (L2 , L1 ) (whose 1 × 1
backward-degree matrix is maxi∈L1 degL2 (i) ≤ ∆1 ) gives
c2 ⟨ϕ̃|H1 |ϕ̃⟩ = ⟨Π2 Π1 ψ|H|Π2 Π1 ψ⟩ ≤ ∆2 ∥ψ∥2 − ∥Π2 ψ∥2 = ∆2 (1 − c2 ),

(43)

c ⟨ψ|H2 |ψ⟩ = ⟨Π1 Π2 ϕ̃|H|Π1 Π2 ϕ̃⟩ ≤ ∆1 ∥ϕ̃∥ − ∥Π1 ϕ̃∥

(44)


2

2

2

= ∆1 (1 − c ).
2

For any (α, β) ∈ R2 \ {(0, 0)}, consider |χ⟩ := α|ψ⟩ + β|ϕ̃⟩ ∈ P0⊥ . Because c ∈ (0, 1), ∥χ∥2 =
α2 + β 2 + 2cαβ > 0. Moreover, H1 |ψ⟩ = 0 and H2 |ϕ̃⟩ = 0 annihilate both cross terms (⟨ψ|H1 |ϕ̃⟩ = 0
and ⟨ϕ̃|H2 |ψ⟩ = 0), yielding
⟨χ|H|χ⟩ = α2 ⟨ψ|H2 |ψ⟩ + β 2 ⟨ϕ̃|H1 |ϕ̃⟩ ≤


1 − c2
∆1 α2 + ∆2 β 2 .
2
c

(45)

By the Rayleigh–Ritz principle on P0⊥ ,
γ≤

1 − c2
∆1 α 2 + ∆ 2 β 2
min
.
c2 (α,β)̸=(0,0) α2 + β 2 + 2cαβ

The minimum generalized eigenvalue µmin of diag(∆1 , ∆2 ) relative to
(∆1 + ∆2 )µ + ∆1 ∆2 = 0, namely
µmin =

(∆1 + ∆2 ) −

(46)
1 c
c 1


solves (1 − c2 )µ2 −

(∆1 − ∆2 )2 + 4c2 ∆1 ∆2
.
2(1 − c2 )

p

(47)

Multiplying by (1 − c2 )/c2 cancels (1 − c2 ) and yields (10).
To invert (10), let s := c2 ∈ (0, 1) and denote the right-hand side of (10) by
f (s) :=

(∆1 + ∆2 ) −

(∆1 − ∆2 )2 + 4∆1 ∆2 s
2∆1 ∆2 (1 − s)
 . (48)
= 
p
2s
s (∆1 + ∆2 ) + (∆1 − ∆2 )2 + 4∆1 ∆2 s

p

Since f (s) is strictly decreasing on (0, 1] with lims→0+ f (s) = +∞ and f (1) = 0, f (s) ≥ γ
holds if and only if sp≤ s∗ , where s∗ ∈ (0, 1) is the unique solution of f (s∗ ) = γ. Rearranging
(∆1 + ∆2 ) − 2γs∗ = (∆1 − ∆2 )2 + 4∆1 ∆2 s∗ and squaring gives
γ 2 s2∗ − ∆1 ∆2 + γ(∆1 + ∆2 ) s∗ + ∆1 ∆2 = 0,


(49)

whose discriminant equals the strictly positive sum of squares
2

DJB := ∆1 ∆2 +γ(∆1 +∆2 ) −4γ 2 ∆1 ∆2 = (∆1 ∆2 )2 +2γ∆1 ∆2 (∆1 +∆2 )+γ 2 (∆1 −∆2 )2 > 0. (50)
√
√
With B := ∆1 ∆2 +γ(∆1 +∆2 ), the two roots are s± = (B ± DJB )/(2γ 2 ). By (50), DJB > ∆1 ∆2
identically for all γ > 0, so
√
√
B − DJB
B + DJB
2γs− =
< ∆1 + ∆ 2 <
= 2γs+ .
(51)
γ
γ
11


2∆√
1 ∆2
Thus s+ makes (∆1 + ∆2 ) − 2γs strictly negative and is spurious, while s− = B+
is the unique
DJB
p
√
2
valid solution, establishing (11). Setting ∆1 = ∆2 = ∆ gives DJB = ∆ 1 + 4γ/∆ and (12).
Part (b). By symmetry of (11), assume ∆2 = min(∆1 , ∆2 ). Then
√


DJB − ∆1 ∆2 + γ(∆1 − ∆2 )
1
γ
=
,
(52)
− 1+
s∗ (γ; ∆1 , ∆2 )
∆2
2∆1 ∆2

and the exact difference-of-squares identity
DJB − ∆1 ∆2 + γ(∆1 − ∆2 )

2

= 4γ∆1 ∆22 > 0
(53)
√
proves s∗ (γ; ∆1 , ∆2 ) < (1+γ/∆2 )−1 for every γ > 0. Expanding DJB = ∆1 ∆2 +γ(∆1 +∆2 )+O(γ 2 )
−1
2
−2
in (11) gives s∗ = 1 − (∆−1
1 + ∆2 )γ + O(γ ), whose ratio to AAV’s small-γ slope gmax is
−1
−1
2
gmax (∆1 + ∆2 ).
Part (c). By symmetry, assume without loss of generality that n := ∆2 ≥ ∆1 ≥ 1. On
⊕ C|gs⟩, let U be the unitary acting on V := span{|0⊗n ⟩, |1⊗n ⟩} as the rotation
H := (C2 )⊗n

cos θ − sin θ (θ ∈ (0, π/2)) and as the identity on all other 2n − 2 computational basis states.
sin θ cos θ
Define commuting projectors Qi := |1⟩⟨1|i ⊕ 0 (i = 1, . . . , ∆2 ) in L1 and commuting projectors
Rk := (U |1⟩⟨1|k U ∗ ) ⊕ 0 (k = 1, . . . , ∆1 ) in L2 . First, every Qi fails to commute with every Rk
̸ 0 while Rk Qi |0⊗n ⟩ = 0), so the interaction graph is the
(since Qi Rk |0⊗n ⟩ = − sin θ cos θ|1⊗n ⟩ =
P 2
P∆1
complete bipartite graph K∆2 ,∆1 with exact degrees (∆1 , ∆2 ). Second, H = ∆
i=1 Qi +
k=1 Rk
leaves V invariant, where
!

H|V =

∆1 sin2 θ
−∆1 sin θ cos θ
,
−∆1 sin θ cos θ ∆2 + ∆1 cos2 θ

(54)

with Tr(H|V ) = ∆1 + ∆2 and det(H|V ) = ∆1 ∆2 sin2 θ. On every basis state |x⟩ ∈ V ⊥ ∩ (C2 )⊗n ,
the Hamming weight w(x) satisfies 1 ≤ w(x) ≤ n − 1, so H1 |x⟩ = w(x)|x⟩ ≥ |x⟩ while H2 ≥ 0,
whence H|V ⊥ ∩(C2 )⊗n ≥ I (and in the symmetric case ∆1 = ∆2 = ∆, U |V ⊥ = I implies H2 |V ⊥ =
H1 |V ⊥ , yielding the sharper floor H|V ⊥ ∩(C2 )⊗∆ ≥ 2I). Evaluating the characteristic polynomial
p(λ) = λ2 − (∆1 + ∆2 )λ + ∆1 ∆2 sin2 θ of H|V at λ = 1 shows that λ− (H|V ) ≤ 1 if and only if
p(1) = 1 − (∆1 + ∆2 ) + ∆1 ∆2 sin2 θ ≤ 0, i.e., sin2 θ ≤ (∆1 + ∆2 − 1)/(∆1 ∆2 ) (strictly positive since
∆1 + ∆2 − 1 ≥ 1). Thus ker H = C|gs⟩ and, for all θ satisfying sin2 θ ≤ (∆1 + ∆2 − 1)/(∆1 ∆2 ),
the global spectral gap is precisely
γ=

(∆1 + ∆2 ) −

q

(∆1 + ∆2 )2 − 4∆1 ∆2 sin2 θ
2

=

∆1 ∆2
sin2 θ + O(sin4 θ).
∆1 + ∆ 2

(55)

(In the symmetric case ∆1 = ∆2 = ∆, λ− (H|V ) = ∆(1 − cos θ) remains the global gap up to
γ ≤ min(∆, 2) since H|
≥ 2I.) Finally, on P0⊥ = (C2 )⊗n , Π1 = |0⊗n ⟩⟨0⊗n | has rank 1, while
 V∗ ⊥
Q∆1
Π2 = U k=1 |0⟩⟨0|k U satisfies Π2 |0⊗n ⟩ = cos θ U |0⊗n ⟩. Hence ∥Π2 Π1 P0⊥ ∥2 = ∥Π2 |0⊗n ⟩∥2 =
−1
2
cos2 θ = 1 − (∆−1
1 + ∆2 )γ + O(γ ).
Proof of Proposition 1.6. Because H1 = i∈L1 Qi is a sum of commuting orthogonal projectors
with ker H1 = ran(Π1 ), every nonzero eigenvalue of H1 is a positive integer, so H1 ≥ I − Π1 ;
similarly H2 ≥ I − Π2 , whence H ≥ (I − Π1 ) + (I − Π2 ). By Jordan’s lemma [19, 15] and
Kitaev’s geometric lemma [21] (Lemma 14.4 with v = 1), P0⊥ decomposes into orthogonal 1- and
2-dimensional invariant subspaces for {Π1 , Π2 }: on each 2-dimensional Jordan block with principal
angle θa ∈ (0, π/2), (I − Π1 ) + (I − Π2 ) has eigenvalues 1 ± cos θa while Π2 Π1 has singular value
cos θa , and on 1-dimensional blocks (I − Π1 ) + (I − Π2 ) equals 1 or 2 while Π2 Π1 = 0. Hence
γ ≥ λmin (((I − Π1 ) + (I − Π2 ))|P ⊥ ) ≥ 1 − ∥Π2 Π1 P0⊥ ∥, giving (15).
P

0

12


5

Exact Finite-L Quantum Union Bound and Spectral Pairing

We first record the exact uniform-coefficient behavior of the single-parameter weighted quantum
union bound of Khabbazi Oskouei, Mancini, and Wilde [20] (Theorem 2.1) and O’Donnell and
Venkateswaran [29] (Section 3.1, eq. (♣)). Both works introduce a single tunable positive parameter
τ > 0 (denoted c > 0 in [20, 29]) rather than step-dependent weights.
Proposition 5.1 (Worst-Case Uniform Constant of Single-Parameter Weighted QUBs [20, 29]).
For any single parameter τ > 0 and L ≥ 2 projectors, the weighted quantum union bound of [20, 29]
states
1 − Tr ΠL · · · Π1 ρΠ1 · · · ΠL ≤ (2 + τ −1 )ε1 + (2 + τ + τ −1 )


L−1
X

εk + (1 + τ )εL .

(56)

k=2

Let ML (τ ) denote the maximum coefficient appearing on the right-hand side of (56). Then:
(a) For L
sum empty), minτ >0 M2 (τ ) =√minτ >0 max(2 + τ −1 , 1 + τ ) = φ2 =
√ = 2 (middle
(3 + 5)/2 = κ∗2 , attained uniquely at τ = φ = (1 + 5)/2.
(b) For every L ≥ 3 (middle sum non-empty), ML (τ ) ≥ 2 + τ + τ −1 = 4 + (τ − 1)2 /τ ≥ 4 for
every τ > 0, with equality only at τ = 1.
Proof. For L = 2, 2 + τ −1 is strictly decreasing and 1 + τ is strictly increasing on (0, ∞), so
max(2 + τ −1 , 1 + τ ) is uniquely minimized where 2 + τ −1 = 1 + τ , i.e., τ 2 − τ − 1 = 0, giving
τ = φ and 1 + φ = φ2 = κ∗2 . For L ≥ 3, the interior coefficient 2 + τ + τ −1 appears and satisfies
2 + τ + τ −1 − 4 = (τ − 1)2 /τ ≥ 0 for all τ > 0.
Our proof of Theorem 1.7(a) builds directly on the potential/AM–GM/summation-by-parts
architecture underlying [20, 29] (tracking the Euclidean discrepancy xk = ∥ψ − ψk ∥2 ), replacing
their single constant parameter τ by a strictly decreasing sequence of step-dependent weights
w2 > w3 > · · · > wL > 1 determined by a discrete Chebyshev three-term recurrence. While κ∗1 = 1,
κ∗2 = φ2 (via Proposition 5.1(a)), and the asymptotic limit limL→∞ κ∗L = 4 [12, 29] are classical, a
search of the quantum union bound literature [31, 33, 12, 20, 29] indicates that the exact finite-L
constant κ∗L = 4 cos2 (π/(2L + 1)) for general L ≥ 3 has not previously been derived.
Proof of Theorem 1.7. Part (a). By spectral decomposition ρ = a pa |ψa ⟩⟨ψa | (pa ≥ 0, a pa =
1) and linearity of both sides of (16) in ρ, it suffices to prove (16) for every pure unit vector
|ψ⟩ ∈ H. For L = 1, 1 − ∥Π1 ψ∥2 = ∥(I − Π1 )ψ∥2 = 1 · ε1 = 4 cos2 (π/3)ε1 .
Assume L ≥ 2. Set |ψ0 ⟩ := |ψ⟩, |ψk ⟩ := Πk |ψk−1 ⟩, |δk ⟩ := (I − Πk )|ψk−1 ⟩, dk := ∥δk ∥2 ,
P
xk := ∥ψ − ψk ∥2 , and εk := ∥(I − Πk )ψ∥2 for 1 ≤ k ≤ L. By Pythagoras, 1 − ∥ψL ∥2 = L
k=1 dk ,
and at k = 1 we have x1 = d1 = ε1 . Following the potential increment identity of the KMW/OV
scheme, for each k ∈ {2, . . . , L} substituting ψ − ψk = (ψ − ψk−1 ) + δk gives
P

xk − xk−1 = ∥δk ∥2 + 2 Re⟨ψ − ψk−1 |δk ⟩ = −dk + 2 Re⟨(I − Πk )ψ|δk ⟩,

P

(57)

where we used ⟨ψk−1 |δk ⟩ = ⟨ψk−1 |(I − Πk )2 |ψk−1 ⟩ = dk and ⟨ψ|δk ⟩ = ⟨(I − Πk )ψ|δk ⟩. For any stepk
dependent weights w2 , . . . , wL > 1, set tk := wwk −1
> 1 and apply AM–GM: 2 Re⟨(I − Πk )ψ|δk ⟩ ≤
w2

−1
k
tk εk + t−1
k dk . Since wk (1 − tk ) = 1 and wk tk = wk −1 , multiplying by wk yields

dk + wk (xk − xk−1 ) ≤

wk2
εk
wk − 1

(2 ≤ k ≤ L).

(58)

Adding d1 = ε1 and summing by parts over k = 2, . . . , L (with empty sums understood as 0 when
L = 2, and using x1 = ε1 ) yields
L
X
k=1

dk +

L−1
X

(wk − wk+1 )xk + wL xL ≤ (1 + w2 )ε1 +

k=2

13

L
X

wk2
εk .
w −1
k=2 k

(59)


Because |ψk ⟩ ∈ ran(Πk ), (I − Πk )|ψk ⟩ = 0, giving the exact projector-distance floor
εk = ∥(I − Πk )ψ∥2 = ∥(I − Πk )(ψ − ψk )∥2 ≤ ∥ψ − ψk ∥2 = xk

(2 ≤ k ≤ L).

(60)

w2

k
Whenever w2 ≥ w3 ≥ · · · ≥ wL > 1, substituting xk ≥ εk into (59) and simplifying wk −1
− wk =
wk
gives
wk −1

1 − ∥ψL ∥2 =

L
X

dk ≤ (1 + w2 )ε1 +

k=1

L−1
X
k=2

wk
wL
+ wk+1 εk +
εL .
wk − 1
wL − 1


(61)

We now choose the explicit Chebyshev-ratio weights (which equalize all L coefficients in (61)).
2π
Set α := 2L+1
, ϕr := (r + 12 )α for 0 ≤ r ≤ L − 1, and define
uk :=

sin ϕL−k
,
sin ϕL−k+1

wk := 1 + uk

(2 ≤ k ≤ L).

(62)

Since 0 < ϕ0 < ϕ1 < · · · < ϕL−1 = π − α < π, we have sin ϕr > 0 for all 0 ≤ r ≤ L − 1, whence
uk > 0 and wk > 1. Strict monotonicity wk > wk+1 (2 ≤ k ≤ L − 1) follows from
uk − uk+1 =

sin2 α
sin2 ϕL−k − sin(ϕL−k − α) sin(ϕL−k + α)
=
> 0.
sin ϕL−k+1 sin ϕL−k
sin ϕL−k+1 sin ϕL−k

(63)

k
Using wwk −1
= 1 + u1k and κ∗L = 4 cos2 (α/2) = 2 + 2 cos α, every coefficient in (61) equals κ∗L :

• For k = 1: since (L + 12 )α = π, ϕL−2 = π − 2α and ϕL−1 = π − α, so 1 + w2 = 2 + sin(π−2α)
sin(π−α) =
2 + 2 cos α = κ∗L .
k
• For 2 ≤ k ≤ L−1: wwk −1
+wk+1 = 2+ u1k +uk+1 = 2+

sin(ϕL−k +α)+sin(ϕL−k −α)
= 2+2 cos α = κ∗L .
sin ϕL−k

∗
• For k = L: wwL L−1 = 1 + sin(3α/2)
sin(α/2) = 1 + (1 + 2 cos α) = κL .

Substituting into (61) yields (16).
Part (b). On C2 with |ψ⟩ = |0⟩ and Πk (ϵ) = |vk ⟩⟨vk | where |vk ⟩ = (cos θk , sin θk )⊤ at θk (ϵ) =

(max)
(max) 2
2kπ
(−1)k ϵ sin 2L+1
= −ϵvk
(from Lemma 2.1(c)), we have εk = sin2 θk = ϵ2 (vk
) + O(ϵ4 ) and
1 − ∥ΠL · · · Π1 |0⟩∥ = 1 − cos θ1
2

2

L
Y

cos2 (θk − θk−1 ) = ϵ2 ∥BL v (max) ∥22 + O(ϵ4 ).

(64)

k=2
2 (max) ∥2 + O(ϵ4 ) and letting ϵ → 0+ yields λ
∗
Dividing by L
max (DL ) = κL by
k=1 εk = ϵ ∥v
2
Lemma 2.1(c).
P
P
Part (c). Because H = L
α=1 Hα with Hα =
i∈Lα Qi ≥ I − Πα , applying (16) to Π1 , . . . , ΠL
P
∗
∗
∗
immediately yields 1 − Tr(DL(H)ρ DL(H) ) ≤ κL L
α=1 Tr((I − Πα )ρ) ≤ κL Tr(Hρ). Choosing
⊥
2
ρ = |ψ1 ⟩⟨ψ1 | to be a ground state of H|P ⊥ (energy γ) gives ∥ DL(H)P0 ∥ ≥ 1 − κ∗L γ. The spectral
0
pairing (18) follows directly from Lemma 2.1(c).

P

6

Coarse-Graining Gap Amplification and 1-Magnon XXZ Exactness

Proof of Theorem 1.8. Part (a). Label the chain sites {1, . . . , N } and the nearest-neighbor bonds
j ∈ {1, . . . , N − 1} on {j, j + 1}, with Pj = I − Qj . Define the odd-bond and even-bond layer
Q
Q
projectors Πodd := j odd Pj and Πeven := j even Pj , together with the self-adjoint contraction

14


S := Πodd Πeven Πodd . Since P0 commutes with both layer projectors, S|P ⊥ is self-adjoint with
0
spectrum in [0, smax ], where Theorem 1.5(a) with degree upper bounds ∆1 = ∆2 = 2 gives
smax := ∥SP0⊥ ∥ = ∥Πeven Πodd P0⊥ ∥2 ≤ s∗ (γ; 2, 2) =


2
√
1 + 1 + 2γ

2

.

(65)

For the Kblk coarse-grained blocks Sα = {(α−1)b+1, . . . , (α+1)b} (r = 2b ≥ 4, N = (Kblk +1)b), let
Q
P̄α project onto the common ground space of all bonds inside Sα , Q̄α = I − P̄α , Π̄odd := α odd P̄α ,
Q
P blk
and Π̄even := α even P̄α . Because H̄ = K
α=1 Q̄α is a 2-layer frustration-free projector Hamiltonian
with ker H̄ = ker H = ran(P0 ), Kitaev’s geometric lemma (Proposition 1.6) yields
γ̄ ≥ 1 − ∥Π̄even Π̄odd P0⊥ ∥.

(66)

We now prove the parity-tight light-cone absorption identity directly for every even r = 2b ≥ 4,
every Kblk ≥ 2 (both odd and even), and every integer 0 ≤ k ≤ q := ⌊r/4⌋:
Π̄even Π̄odd = Π̄even S k Π̄odd .

(67)

For k = 0, (67) is trivial. Fix 1 ≤ k ≤ q = ⌊b/2⌋, so 2k ≤ b. Because Π2odd = Πodd , S k expands as the
alternating product of 2k + 1 layer projectors W2k+1 W2k · · · W1 , where Wt := Πodd (bond index set
Jt := {j ∈ {1, . . . , N − 1} : j odd}) for odd t, and Wt := Πeven (Jt := {j ∈ {1, . . . , N − 1} : j even})
for even t. For each block Sα , its internal bond set is Iα = {(α − 1)b + 1, . . . , (α + 1)b − 1}. For
every odd block index α = 2ℓ − 1, (α − 1)b = 2(ℓ − 1)b is always even regardless of the parity of
b; consequently, the unique interior gap bond missing between consecutive odd blocks I2ℓ−1 and
I2ℓ+1 is the even bond gℓ := 2ℓb (1 ≤ ℓ ≤ ⌊(Kblk − 1)/2⌋), and when Kblk is even the uncovered
right-boundary tail of bonds is {Kblk b, . . . , (Kblk + 1)b − 1} ⊂ IKblk , whose left endpoint Kblk b is
likewise even. For each t ∈ {1, . . . , 2k + 1}, partition the bond index set Jt into two disjoint subsets
At (left-going cone) and Dt (right-going cone) by declaring j ∈ At if either |j − 2ℓb| ≤ t − 1 for
some interior gap gℓ = 2ℓb or (Kblk even) j ≥ Kblk b − (t − 1), and setting Dt := Jt \ At . Denote
Q
Q
the corresponding commuting sub-layer products by Π(At ) := j∈At Pj and Π(Dt ) := j∈Dt Pj ,
so Wt = Π(At )Π(Dt ). Three elementary properties hold:
(i) Commutation across layers: For any 1 ≤ t < t′ ≤ 2k + 1, any j ∈ At , and any j ′ ∈ Dt′ , the
same gap gℓ = 2ℓb (or right boundary Kblk b when Kblk is even) placing j in At satisfies
|j − 2ℓb| ≤ t − 1 and |j ′ − 2ℓb| ≥ t′ (resp. j ≥ Kblk b − (t − 1) and j ′ ≤ Kblk b − t′ ), so
|j ′ − j| ≥ t′ − (t − 1) ≥ 2. Bonds at index distance ≥ 2 act on disjoint site pairs and commute;
hence Π(Dt′ )Π(At ) = Π(At )Π(Dt′ ) for all t < t′ .
(ii) Right inclusion: Every j ∈ Dt satisfies |j − 2ℓb| ≥ t ≥ 1 (and j ≤ Kblk b − 1 when Kblk is
S
even), so Dt ⊆ α odd Iα . Thus Π(Dt )Π̄odd = Π̄odd .
(iii) Parity-tight left inclusion: Because every gap index 2ℓb (and Kblk b when Kblk is even) is even,
any bond j ∈ At ⊆ Jt has the same parity as t, so |j − 2ℓb| has the same parity as t, whereas
t − 1 has the opposite parity. Therefore |j − 2ℓb| ≤ t − 1 sharpens automatically to |j − 2ℓb| ≤
t − 2 ≤ 2k − 1 ≤ b − 1 (and similarly j ≥ Kblk b − (2k − 1) ≥ (Kblk − 1)b + 1 when Kblk is even).
Since I2ℓ = {2ℓb − (b − 1), . . . , 2ℓb + (b − 1)} and IKblk = {(Kblk − 1)b + 1, . . . , (Kblk + 1)b − 1},
S
every bond in At lies strictly inside α even Iα , so Π̄even Π(At ) = Π̄even .
By (i), we commute all Π(At ) strictly to the left of all Π(Dt′ ), obtaining
S k = Π(A2k+1 ) · · · Π(A1 ) Π(D2k+1 ) · · · Π(D1 ) .


(68)

Absorbing the left factors into Π̄even by (iii) and the right factors into Π̄odd by (ii) establishes (67)
for all even r ≥ 4 and all Kblk ≥ 2 (odd or even).
By linearity of (67), for any real polynomial P (x) of degree at most q with P (1) = 1,
Π̄even Π̄odd = Π̄even P (S)
Π̄odd . Choosing the shifted Chebyshev polynomial of the first kind Pq (x) :=

2
Tq 2x
−
1
/T
−
1
with
s∗ := s∗ (γ; 2, 2), spectral calculus on [0, smax ] ⊆ [0, s∗ ] gives
q
s∗
s∗
∥Π̄even Π̄odd P0⊥ ∥ ≤ ∥Pq (S)P0⊥ ∥ ≤


1
= sech q arccosh(2/s∗ − 1) .
Tq (2/s∗ − 1)

15

(69)


Direct simplification evaluates the Chebyshev argument:
√
p
(1 + 1 + 2γ)2
2
−1=
− 1 = γ + 1 + 2γ.
(70)
s∗
2
√
Combining this with (66) yields (19). Since γ + 1 + 2γ = 1 + 2γ − γ 2 /2 + O(γ 3 ), we have
√
√
√
√
arccosh(γ + 1 +p
2γ) = 2 γ +√O(γ 3/2 ), so√q arccosh(γ + 1 + 2γ) ∼ (r/2) γ exceeds AAV’s
√
exponent 12 (r − 4) γ/2 ∼ (r/(2 2)) γ by 2.
√
At r = 4 (q = 1), T1 (x) = x, so (19) yields 1 − (γ + 1 + 2γ)−1 > γ. For γ ≥ 1, this
√
inequality fails (since 1 − (γ + 1 + 2γ)−1 < 1 ≤ γ) and Q(γ) := 2 − 6γ + 4γ 2 − γ 3 satisfies
Q(γ) ≤ Q(1) = −1 < 0. For γ ∈ (0, 1), both 1 − γ > 0 and 1 − γ + γ 2 > 0, so rearranging and
squaring gives the exact equivalence
1−

p
1
√
> γ ⇐⇒ (1 − γ) 1 + 2γ > 1 − γ + γ 2
γ + 1 + 2γ
⇐⇒ (1 − γ)2 (1 + 2γ) − (1 − γ + γ 2 )2 = γ Q(γ) > 0.

(71)

Because Q′ (γ) = −3γ 2 + 8γ − 6 = −3(γ − 43 )2 − 32 < 0 for all γ ∈ R, with Q(0) = 2 > 0 and Q(1) =
−1 < 0, Q has a unique real root γ∗ ∈ (0, 1) (interval-certified at 75-dps as γ∗ = 0.4563109873 . . .,
and Q(γ) > 0 on (0, 1/3] since Q(γ) = 2(1p− 3γ) + γ 2 (4 − γ) > 0).
Part (b). For η > 1 and qη := η + η 2 − 1, the open-boundary 1D frustration-free ferroP −1
magnetic XXZ Hamiltonian HXXZ = N
j=1 Qj,j+1 has rank-1 bond projectors Qj,j+1 = |ξ⟩⟨ξ|j,j+1
q

with |ξ⟩ = (qη |01⟩ − |10⟩)/ 1 + qη2 [23, 28] (where |0⟩ denotes spin up and |1⟩ denotes spin down).
z decomposes H
Conservation of Stot
XXZ into N + 1 sectors labeled by the number n↓ ∈ {0, . . . , N }
of down spins, each possessing a unique zero-energy ground state (dim ker HXXZ = N + 1). By
Koma and Nachtergaele [23] (Theorem 1.1 and Section 2), the 1-magnon (n↓ = 1, dimension
N ) restriction has exact eigenvalues 0 and 1 − η −1 cos(kπ/N ) (k = 1, . . . , N − 1), and the global
spectral gap γ = 1 − η −1 cos(π/N ) is attained in the n↓ = 1 sector. On the n↓ = 1 sector, each basis
state |j⟩ (1 ≤ j ≤ N , down spin at site j) overlaps at most one odd bond and at most one even
bond, so {Qj,j+1 }j odd are mutually orthogonal on n↓ = 1, and likewise for even j. Consequently,
H1 |n↓ =1 = I − Π1 |n↓ =1 ,

H2 |n↓ =1 = I − Π2 |n↓ =1

(72)

hold with exact operator equality. For every η > 1 and N ≥ 3, cos(π/N ) > 0 forces γ =
1 − η −1 cos(π/N ) ∈ (0, 1) strictly. Since every 1-dimensional Jordan block of {Π1 |n↓ =1 , Π2 |n↓ =1 }
has eigenvalue ≥ 1 > γ, the gap γ must be attained on a 2-dimensional Jordan block with principal
angle θmin ∈ (0, π/2) satisfying 1 − cos θmin = γ, proving ∥Π2 Π1 P0⊥ |n↓ =1 ∥2 = cos2 θmin = (1 − γ)2
identically for all η > 1 and N ≥ 3.

7

Interval-Certified Analytical Tables and Numerical Many-Body
Benchmarks

Tables 1–3 report exact analytical quantities enclosed via 75-dps mpmath.iv interval arithmetic in
src/hp_certify.py. Tables 4–5 report numerical IEEE-754 float64 dense exact diagonalization
(non-interval) benchmarks illustrating the bounds on finite spin chains and the rotated-GHZ family.
Two numerical observations in Tables 4 and 5 illustrate the quantitative effect of these bounds.
First, on the 1D Majumdar–Ghosh chain (N = 10 OBC, dim = 1024, L = 3 commuting layers
with Mα,β = 2), the spectral gap is γ = 0.2552 > 1/4, so Gao’s and O’Donnell–Venkateswaran’s
unweighted converse 1 − 4γ is vacuous (0.0000), whereas the finite-L converse 1 − κ∗3 γ = 0.1713
√
remains strictly positive alongside a 2.96× tighter forward contraction bound via Clayer = 3 + 5.
Second, on the 1D ferromagnetic XXZ chain at N = 8 (dim = 256), the numerical full-space norm
∥Π2 Π1 P0⊥ ∥2 matches the proved 1-magnon value (1 − γ)2 of Theorem 1.8(b) to ≤ 4.4 × 10−16
across all five anisotropies η ∈ {1.05, 1.20, 1.50, 2.00, 3.00}, indicating that no higher-magnon sector
exceeds the 1-magnon singular value at N = 8.
16


Table 1: Interval-certified (75-dps) extreme eigenvalues of the discrete Dirichlet–Neumann Laplacian
Dn = Bn⊤ Bn (Theorems 1.1 and 1.7): exact Kg energy-DL constant λ∗g vs. AAV upper bound
(g − 1)2 and exact small-ϵ limit (g − 1)(2g − 1)/6 of AAV’s uniform-angle family (with Gain
:= (g − 1)2 /λ∗g ), paired with the exact finite-L QUB constant κ∗L vs. 4 (single-qubit saturation
differences at ϵ = 10−12 ).
g

λ∗g

(g − 1)2

Unif. LB

Gain

Sat. diff

L

κ∗L

4 − κ∗L

Sat. diff

2
3
4
5
6
7
8
—

1.000000
2.618034
5.048917
8.290859
12.343538
17.206857
22.880783
—

1
4
9
16
25
36
49
—

0.5000
1.6667
3.5000
6.0000
9.1667
13.0000
17.5000
—

1.000×
1.528×
1.783×
1.930×
2.025×
2.092×
2.142×
—

7.5 × 10−25
3.7 × 10−24
1.1 × 10−23
2.8 × 10−23
5.7 × 10−23
1.0 × 10−22
1.8 × 10−22
—

1
2
3
4
5
6
7
8

1.000000
2.618034
3.246980
3.532089
3.682507
3.770912
3.827091
3.864944

3.000000
1.381966
0.753020
0.467911
0.317493
0.229088
0.172909
0.135056

8.1 × 10−53
2.8 × 10−24
7.1 × 10−24
1.2 × 10−23
1.6 × 10−23
2.0 × 10−23
2.5 × 10−23
2.9 × 10−23

Table 2: Interval-certified (75-dps) upper-bound constants across 1D–4D spin lattices (Theorems 1.3–
2 , Layer-Pythagorean relaxation
1.7): layer count L,√max degree gmax , AAV upper bound gmax
2
constant Clayer = ∥ M ∥2 (ordering the smaller-degree layer second for heavy-hex and Lieb),
−1 −1
bipartite Jordan–Bisector effective constant CJB = (∆−1
(for L = 2), energy UB ratio
1 + ∆2 )
2
2
2 /C
gmax /Clayer , small-gap UB slope ratio (gmax /CJB via Theorem 1.5 for L = 2; gmax
layer via
∗
Theorem 1.3 for L ≥ 3), and finite-L QUB constant κL . Checkerboard, heavy-hex, and Lieb models
place spins on edges so same-layer plaquettes/stars commute.
Lattice

L gmax

1D chain (bonds)
2D kagome (triangles)
2D checkerboard (edge plaq.)
2D heavy-hex (edge stars)
2D Lieb (edge stars)
2D honeycomb (bonds)
2D square (bonds)
2D triangular (bonds)
3D cubic (bonds)
4D hypercubic (bonds)

2
2
2
2
2
3
4
6
6
8

2
gmax

Clayer

2
4.0 2.0000
3
9.0 3.0000
4 16.0 4.0000
3
9.0 2.0000
4 16.0 2.0000
4 16.0 5.2361
6 36.0 10.0978
10 100.0 24.6871
10 100.0 24.6871
14 196.0 45.7616

κ∗L

2
CJB gmax
/Clayer Gap UB ratio

1.0000
1.5000
2.0000
1.2000
1.3333
—
—
—
—
—

2.000×
3.000×
4.000×
4.500×
8.000×
3.056×
3.565×
4.051×
4.051×
4.283×

4.000×
6.000×
8.000×
7.500×
12.000×
3.056×
3.565×
4.051×
4.051×
4.283×

2.6180
2.6180
2.6180
2.6180
2.6180
3.2470
3.5321
3.7709
3.7709
3.8649

Table 3: Interval-certified (75-dps) 1D coarse-graining spectral gap lower bounds γ̄: Theorem 1.8(a)
vs. AAV Theorem 4 [8] across bare gaps γ ∈ {0.01, 0.10, 0.25} and block sizes r ∈ {4, 8, 16, 24, 40}
(q = ⌊r/4⌋). Negative AAV entries are vacuous.
r

q

γ = 0.01
Thm. 1.8
AAV [8]

γ = 0.10
Thm. 1.8
AAV [8]

γ = 0.25
Thm. 1.8
AAV [8]

4
8
16
24
40

1
2
4
6
10

0.019560
0.074586
0.251152
0.446115
0.732712

0.163491
0.461838
0.830671
0.950222
0.995752

0.321917
0.701470
0.953362
0.992872
0.999834

−0.750000
−0.618123
−0.404251
−0.243069
−0.030049

17

−0.750000
−0.389407
−0.011416
0.143122
0.232135

−0.750000
−0.243069
0.130127
0.220857
0.248277


Table 4: Numerical exact diagonalization benchmarks (IEEE-754 float64, non-interval)
on 1D
√
spin-1 AKLT (L = 2) and 1D spin-1/2 Majumdar–Ghosh (L = 3, Clayer = 3 + 5 ≈ 5.2361,
κ∗3 = 4 cos2 (π/7) ≈ 3.2470). Forward UB uses Theorem 1.5(a) for AKLT and Theorem 1.3(a)
for MG; Ratio is (1 − Fwd UB)/(1 − AAV UB). Converse LB uses Kitaev’s geometric lemma
(Proposition 1.6, (1 − γ)2 ) for L = 2 AKLT and Theorem 1.7(c) (1 − κ∗3 γ) for L = 3 MG. On
open-boundary MG chains of even length N = 8, 10, g0 = 5 counts the fully dimerized singlet plus
the 2 × 2 = 4 boundary-dimer states with two unpaired edge spin-1/2 degrees of freedom.
γ ∥ DL P0⊥ ∥2 Fwd UB AAV UB Converse LB Gao LB

dim g0

Model

AKLT N = 4 PBC
81
AKLT N = 6 PBC 729
MG N = 6 PBC
64
MG N = 8 OBC
256
MG N = 10 OBC 1024

1
1
2
5
5

0.3333
0.3479
0.6667
0.3052
0.2552

0.4444
0.4562
0.3652
0.5141
0.5761

0.7621
0.7547
0.8871
0.9449
0.9535

0.9231
0.9200
0.9600
0.9813
0.9843

0.4444
0.4253
0.0000
0.0091
0.1713

0.0000
0.0000
0.0000
0.0000
0.0000

Ratio
3.09×
3.07×
2.82×
2.94×
2.96×

Table 5: Numerical exact diagonalization benchmarks (IEEE-754 float64, non-interval) on the 1D
frustration-free ferromagnetic XXZ chain (N = 8 OBC, dim = 256, g0 = 9, L = 2, ∆ = 2) and
rotated-GHZ family H∆1 ,∆2 (θ) (θ = 0.05). At N = 8, the numerical full-space norm ∥Π2 Π1 P0⊥ ∥2
agrees with the proved 1-magnon value (1 − γ)2 to ≤ 4.4 × 10−16 .
η
1.05
1.20
1.50
2.00
3.00
—

8

γ ∥ DL P0⊥ ∥2 JB UB AAV UB (1 − γ)2
0.1201
0.2301
0.3841
0.5381
0.6920
—

0.7742
0.5927
0.3794
0.2134
0.0948
—

0.8953
0.8202
0.7370
0.6714
0.6180
—

0.9708
0.9456
0.9124
0.8814
0.8525
—

0.7742
0.5927
0.3794
0.2134
0.0948
—

Ratio (∆1 , ∆2 )
3.59×
3.31×
3.00×
2.77×
2.59×
—

(1, 1)
(1, 2)
(1, 3)
(2, 2)
(2, 4)
(3, 3)

γ

1−cos2 θ
γ

−1
∆−1
1 + ∆2

0.001250
0.001666
0.001874
0.002499
0.003332
0.003749

1.9988
1.4992
1.3327
0.9994
0.7496
0.6663

2.0000
1.5000
1.3333
1.0000
0.7500
0.6667

Discussion and Open Directions

We have established a unified spectral analysis of the detectability lemma and finite-layer quantum
union bounds governed by the discrete Dirichlet–Neumann Laplacian Dn = Bn⊤ Bn , yielding the
exact Kg energy-DL constant λ∗g , the optimal weighted Cauchy–Schwarz layer constant Clayer (M ) =
√
∥ M ∥22→2 , the bipartite Jordan–Bisector contraction bound s∗ (γ; ∆1 , ∆2 ) with universal first-order
rotated-GHZ saturation, the sharp finite-L QUB constant κ∗L = 4 cos2 (π/(2L+1)), and a sharpened
1D coarse-graining gap amplification theorem.
Four open questions arise naturally from this work:
(1) True energy-DL constants for L ≥ 3 and r ≥ 2. Determining whether the true energyDL constant on r-regular L-layer interaction graphs (such as 2D honeycomb or 2D square
bond lattices) saturates rλ∗L , or whether an even tighter bound exists beyond the weighted
Cauchy–Schwarz relaxation of Theorem 1.3, remains open.
(2) Multi-layer (L ≥ 3) bisector contraction. For L = 2, Theorem 1.5 improves the small-γ
contraction slope by a factor of 2 via the 2-plane Jordan bisector. Whether
an analogous
√
√
2
L-subspace variational construction yields a strict improvement over ∥ M ∥2 /(γ + ∥ M ∥22 )
for L ≥ 3 is open.
(3) Higher-order (γ 2 ) sharpness of s∗ (γ; ∆1 , ∆2 ). While H∆1 ,∆2 (θ) matches s∗ (γ; ∆1 , ∆2 ) to first
−1
2
order 1 − (∆−1
1 + ∆2 )γ, at finite γ/∆ ∼ O(1) the rotated-GHZ value (1 − γ/∆) (valid
for γ ≤ min(∆, 2) on H∆,∆ (θ), where H|V ⊥ ≥ 2I as shown in Section 4) lies strictly below
s∗ (γ; ∆, ∆). Conversely, in the energy bound c2 ⟨ϕ̃|H1 |ϕ̃⟩ ≤ ∆2 (1 − c2 ), the prefactor c2 cannot
be omitted without losing system-size independence: taking K independent copies of a single
2-projector block with angle θ ∈ (0, π/2) (∆ = 1) on the product vectors |ψ⟩⊗K , |ϕ̃⟩⊗K yields
18


c = cosK θ and ⟨ϕ̃⊗K |H1 |ϕ̃⊗K ⟩ = K sin2 θ → ∞ as K → ∞, whereas c2 ⟨ϕ̃⊗K |H1 |ϕ̃⊗K ⟩ =
K sin2 θ cos2K θ ≤ 1 − cos2K θ = 1 − c2 . Characterizing the exact system-size-independent
optimal curve sopt (γ; ∆1 , ∆2 ) for all γ > 0 remains open.
(4) Global 1-magnon dominance in XXZ and 2D area-law prefactors. Proving analytically
that no n↓ ≥ 2 magnetization sector of the open 1D ferromagnetic XXZ chain exceeds
√
∥Π2 Π1 P0⊥ |n↓ =1 ∥ = 1 − γ for all N ≥ 3, and propagating our 2D honeycomb (Clayer = 3 + 5,
κ∗3 = 4 cos2 (π/7)) and 2D square (Clayer = [2 sin2 (π/14)]−1 , κ∗4 = 4 cos2 (π/9)) constants into
2D AGSP constructions [7], are concrete next steps.

A

Summary of Machine-Checked Algebraic Identities

For transparency, we summarize the exact identities checked by the supplementary scripts archived
at https://github.com/lluiseriksson/detectability-spectral-duality-lean4:
• SymPy (src/verify_zero_float.py): Exact inversion Tn Bn⊤ = Bn⊤ Tn = In and tridiagonal
structure, trace 2n − 1, and determinant 1 of Dn (n = 1, . . . , 6); golden-ratio identities λ∗3 = κ∗2 =
φ2 and honeycomb optimal weight t = φ−2 ; the six trigonometric identities of Theorem 1.7(a)
and eigenvector recurrences of Lemma 2.1; the Jordan–Bisector quadratic inversion, discriminant
sum-of-squares, strict dominance identity, and first-order Taylor expansion; the rotated-GHZ
2 × 2 trace, determinant, gap expansion, and p(1) = 0 threshold; Proposition 5.1; and the
√
Chebyshev argument simplification 2/s∗ (γ; 2, 2) − 1 = γ + 1 + 2γ.
• Lean 4 pure-Init (lean/DetectabilityDuality/CoreAlgebra.lean): Cleared-denominator
integer identities and inequalities for AM–GM, DJB sum-of-squares and positivity, DJB −(∆1 ∆2 +
γ(∆1 − ∆2 ))2 = 4γ∆1 ∆22 > 0, rotated-GHZ trace and determinant, (1 − γ)2 − (1 − 4γ) = γ(2 + γ),
P
2
finite-sum telescoping and weighted summation-by-parts floor bounds, 6 n−1
k=0 k = (n−1)n(2n−
2
1), the Chebyshev argument shadow (1 + r) = 2(1 + γ + r), and homogenized positivity of
Q(p/q) > 0 for 0 < 3p ≤ q.

References
[1] D. Aharonov, I. Arad, Z. Landau, and U. Vazirani, “The detectability lemma and quantum
gap amplification,” in Proceedings of the 41st Annual ACM Symposium on Theory of
Computing (STOC), pp. 417–426 (2009); arXiv:0811.3412.
[2] D. Aharonov, I. Arad, Z. Landau, and U. Vazirani, “Quantum Hamiltonian complexity and
the detectability lemma,” New J. Phys. 13, 113043 (2011).
[3] D. Aharonov, I. Arad, and T. Vidick, “Guest column: the quantum PCP conjecture,” ACM
SIGACT News 44(2), 47–79 (2013).
[4] I. Affleck, T. Kennedy, E. H. Lieb, and H. Tasaki, “Rigorous results on valence-bond ground
states in antiferromagnets,” Phys. Rev. Lett. 59, 799–802 (1987).
[5] I. Affleck, T. Kennedy, E. H. Lieb, and H. Tasaki, “Valence bond ground states in isotropic
quantum antiferromagnets,” Commun. Math. Phys. 115, 477–528 (1988).
[6] A. Anshu, “Improved local spectral gap thresholds for lattices of finite dimension,” Phys. Rev.
B 101, 165104 (2020); arXiv:1909.01516.
[7] A. Anshu, I. Arad, and D. Gosset, “An area law for 2D frustration-free spin systems,” in
Proceedings of the 54th Annual ACM SIGACT Symposium on Theory of Computing (STOC),
pp. 12–18 (2022); arXiv:2103.02492.
[8] A. Anshu, I. Arad, and T. Vidick, “Simple proof of the detectability lemma and spectral gap
amplification,” Phys. Rev. B 93, 205142 (2016); arXiv:1602.01210.
19


[9] I. Arad, A. Kitaev, Z. Landau, and U. Vazirani, “An area law and sub-exponential algorithm
for 1D systems,” arXiv:1301.1162 (2013).
[10] I. Arad, Z. Landau, and U. Vazirani, “Improved one-dimensional area law for frustration-free
systems,” Phys. Rev. B 85, 195145 (2012).
[11] M. Fannes, B. Nachtergaele, and R. F. Werner, “Finitely correlated states on quantum spin
chains,” Commun. Math. Phys. 144, 443–490 (1992).
[12] J. Gao, “Quantum union bounds for sequential projective measurements,” Phys. Rev. A 92,
052331 (2015); arXiv:1410.5688.
[13] D. Gosset and Y. Huang, “Correlation length versus gap in frustration-free systems,” Phys.
Rev. Lett. 116, 097202 (2016); arXiv:1509.06360.
[14] D. Gosset and E. Mozgunov, “Local gap threshold for frustration-free spin systems,” J. Math.
Phys. 57, 091901 (2016).
[15] P. R. Halmos, “Two subspaces,” Trans. Amer. Math. Soc. 144, 381–389 (1969).
[16] M. B. Hastings, “An area law for one-dimensional quantum systems,” J. Stat. Mech. P08024
(2007).
[17] M. B. Hastings and T. Koma, “Spectral gap and exponential decay of correlations,” Commun.
Math. Phys. 265, 781–804 (2006).
[18] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge (2013).
[19] C. Jordan, “Essai sur la géométrie à n dimensions,” Bull. Soc. Math. France 3, 103–174
(1875).
[20] S. Khabbazi Oskouei, S. Mancini, and M. M. Wilde, “Union bound for quantum information
processing,” Proc. R. Soc. A 475, 20180612 (2019); arXiv:1804.08144.
[21] A. Yu. Kitaev, A. H. Shen, and M. N. Vyalyi, Classical and Quantum Computation, Graduate
Studies in Mathematics, Vol. 47, American Mathematical Society, Providence, RI (2002).
[22] S. Knabe, “Energy gaps and elementary excitations for certain VBS-quantum
antiferromagnets,” J. Stat. Phys. 52, 627–638 (1988).
[23] T. Koma and B. Nachtergaele, “The spectral gap of the ferromagnetic XXZ chain,” Lett.
Math. Phys. 40, 1–16 (1997).
[24] D. Kulkarni, D. Schmidt, and S.-K. Tsui, “Eigenvalues of tridiagonal pseudo-Toeplitz
matrices,” Linear Algebra Appl. 297, 63–80 (1999).
[25] C. K. Majumdar and D. K. Ghosh, “On next-nearest-neighbor interaction in linear chain. I,”
J. Math. Phys. 10, 1388–1398 (1969).
[26] J. C. Mason and D. C. Handscomb, Chebyshev Polynomials, Chapman & Hall/CRC, Boca
Raton, FL (2003).
[27] B. Nachtergaele, “The spectral gap for some spin chains with discrete symmetry breaking,”
Commun. Math. Phys. 175, 565–606 (1996).
[28] B. Nachtergaele and S. Starr, “Droplet states in the XXZ Heisenberg chain,” Commun. Math.
Phys. 218, 569–607 (2001).

20


[29] R. O’Donnell and R. Venkateswaran, “The quantum union bound made easy,” in Symposium
on Simplicity in Algorithms (SOSA), pp. 314–320 (2022); arXiv:2103.07827.
[30] D. E. Rutherford, “Some continuant determinants arising in physics and chemistry. II,” Proc.
Roy. Soc. Edinburgh Sect. A 63, 232–241 (1952).
[31] P. Sen, “Achieving the Han–Kobayashi inner bound for the quantum interference channel,” in
IEEE International Symposium on Information Theory (ISIT), pp. 736–740 (2012);
arXiv:1109.0802.
[32] M. Sion, “On general minimax theorems,” Pacific J. Math. 8, 171–176 (1958).
[33] M. M. Wilde, “Sequential decoding of a general classical-quantum channel,” Proc. R. Soc. A
469, 20130259 (2013).

21
