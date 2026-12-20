# Exact Topological Capacity, Unitarity Deficits, and Sharp Commutator-Gap Uncertainty Laws for Clifford and Odd Spectral Localisers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/](https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/ARR-2026-0T8VR98ND49SJV2G-v1.pdf](https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/ARR-2026-0T8VR98ND49SJV2G-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0T8VR98ND49SJV2G` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Spectral Theory, Operator Algebras, Linear Algebra
- **Keywords:** spectral localiser, Clifford pseudospectrum, odd index pairing, Sylvester inertia, Cauchy interlacing, commutator uncertainty inequality, central binomial signature, Hodge duality, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260t8vr98nd49sjv2g.v1](https://n2t.net/ark:/77985/a1arr20260t8vr98nd49sjv2g.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Topological Capacity, Unitarity Deficits, and Sharp Commutator-Gap Uncertainty Laws for Clifford and Odd Spectral Localisers. AIRR.SCIENCE, ARR-2026-0T8VR98ND49SJV2G (v1). https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/

```bibtex
@article{arr_2026_0t8vr98nd49sjv2g,
  author  = {Lluis Eriksson},
  title   = {{Exact Topological Capacity, Unitarity Deficits, and Sharp Commutator-Gap Uncertainty Laws for Clifford and Odd Spectral Localisers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0T8VR98ND49SJV2G (v1)},
  url     = {https://airr.science/papers/ARR-2026-0T8VR98ND49SJV2G/},
}
```

## Abstract

The spectral localiser of Loring and Schulz-Baldes translates noncommutative K-theoretic index pairings into the half-signature nu = (1/2) sig(L) of a finite-dimensional self-adjoint Dirac operator. While standard index-pairing theorems establish stability under sufficiently small commutators, the exact extremal capacity, unitary structural obstructions, and sharp commutator-gap uncertainty constants of finite-dimensional spectral localisers have remained largely unexplored. We establish five exact theorems governing both odd and multi-matrix Clifford spectral localisers: (1) Exact 3-Matrix Clifford Capacity (Theorem 2.1): for every n >= 1 and all (A_1, A_2, A_3) in Herm_n^3, max |sig(A_1 otimes sigma_x + A_2 otimes sigma_y + A_3 otimes sigma_z)| = 2*floor(n/2), proved via the orthogonal-complement kernel bound dim ker(L) >= 2*max(0, n - 2*n_-(L)) and saturated by floor(n/2) decoupled Pauli triples; (2) Exact Odd Localiser Capacity and Unitarity Deficit (Theorem 3.1): for every n >= 1, kappa > 0, X in Herm_n, and U in U(n), the odd spectral localiser L_kappa(X,U) = [[X, kappa U], [kappa U^*, -X]] obeys max |sig(L_kappa(X,U))| = 2*floor((n-1)/2), exhibiting a strict 1-unit index deficit below Theorem 2.1 at every even dimension n = 2k, proved by combining Weyl's inequality, a Schur-complement determinantal contradiction kappa^{2k} < det(P)det(Q) < kappa^{2k} (revealing a razor-sharp transition at condition number kappa(W) = 1), and a two-case singular-boundary perturbation; exact spectral symmetry holds in n = 2, and saturation for all n >= 3 is achieved by an explicit geometric staircase with cyclic shift S_{2k+1}; (3) Sharp Commutator-Gap Uncertainty Laws and Simultaneous Saturation (Theorem 4.1): conjugating L_kappa(X,U) by W = H diag(I_n, U) yields [[B + kappa I_n, M], [M, B - kappa I_n]] with B = (1/2)(X - U X U^*); by Cauchy interlacing, every invertible L_kappa(X,U) with index |nu| = k >= 1 and spectral gap mu_0 = sigma_min(L_kappa) > 0 satisfies lambda_j(sgn(nu)(X - U X U^*)) >= 2(kappa + mu_0) (1 <= j <= k), ||[X,U]||_op >= 2(kappa + mu_0) (doubling the naive L^2-block bound kappa), ||[X,U]||_1 >= 4k(kappa + mu_0), and ||[X,U]||_F^2 >= (4kn/(n-k))(kappa + mu_0)^2, all simultaneously saturated with exact equality for every k >= 1 and every mu_0 in (0, kappa/2] by X = diag(kappa+mu_0, -(kappa+mu_0), 0)^{oplus k}, U = S_3^{oplus k} (yielding the integer Pythagorean spectrum {5, 1^3, -4^2} of 2 L_1 at mu_0 = kappa/2); (4) Higher-Dimensional Chiral Rank-Deficiency Vanishing and Spinor-Pair Capacity Bounds (Theorem 5.1): for odd d = 2r+1 (s = 2^r), dim_R span_R{A_1,...,A_d} < d (in particular n < sqrt(d)) forces sig(sum A_j otimes Gamma_j) = 0; universally |sig(L_d)| <= 2*floor((s-1)n/2), while in d = 5 an explicit small-integer 3x3 Gaussian-integer quintuple achieves sig = +4; (5) Exact All-Dimension Spectrum, Central-Binomial Signature, and Single-Sphere Collapse of L_lambda^Cl (Theorem 6.1): for every odd d = 2r+1 (r >= 1) and every lambda in R^{2r+1}, det(sum_{j=1}^{2r+1}(Gamma_j - lambda_j I_{2^r}) otimes Gamma_j) = (||lambda||^2 - 1)^{binom(2r-1,r-1)} prod_{m=1}^r (||lambda||^2 + 4m^2 - 1)^{binom(2r,r-m)}, collapsing the entire real Clifford spectrum onto the single unit sphere S^{2r} = {||lambda||_2 = 1} with kernel dimension binom(2r-1,r-1) and interior signature +binom(2r,r). All finite-matrix spectral certificates (4x4 Pauli, 6x6 Pythagorean, 16x16 d=5 Clifford spectra and 3-dim unit-sphere kernel), inductive exterior-Casimir and central-binomial/Pascal identities, staircase negativity chains, and conditional integer/algebraic bridge lemmas (24 exported theorems, all 24 axiom-audited, zero sorry, zero Mathlib, core axioms only) are formally checked in Lean 4.36.0, complemented by an AST-audited zero-float SymPy suite covering all symbolic, unimodular Sylvester-congruence, and d=3,5,7 certificates.

## Full Text

AIRR.SCIENCE · ARR-2026-0T8VR98ND49SJV2G v1 [Mathematics] 6 Dec 2026

Exact Topological Capacity, Unitarity Deficits, and
Sharp Commutator–Gap Uncertainty Laws for Clifford
and Odd Spectral Localisers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
The spectral localiser of Loring and Schulz-Baldes translates noncommutative K-theoretic
index pairings into the half-signature ν = 12 sig(L) of a finite-dimensional self-adjoint Dirac operator. While standard index-pairing theorems establish stability under sufficiently small commutators, the exact extremal capacity, unitary structural obstructions, and sharp commutator–gap
uncertainty constants of finite-dimensional spectral localisers have remained largely unexplored. We establish five exact theorems governing both odd and multi-matrix Clifford spectral
localisers:
1. Exact 3-Matrix Clifford Capacity (Theorem 2.1): For every n ≥ 1 and all
(A1 , A2 , A3 ) ∈ Herm3n ,
jnk
max
sig(A1 ⊗ σx + A2 ⊗ σy + A3 ⊗ σz ) = 2
,
A1 ,A2 ,A3 ∈Hermn
2
proved via an orthogonal-complement kernel bound dim ker(L) ≥ 2 max(0, n − 2n− (L)) and
saturated by ⌊n/2⌋ decoupled Pauli triples.
2. Exact Odd Localiser Capacity and Unitarity Deficit (Theorem 3.1): For every
X κU
∗
n ≥ 1, κ > 0, X ∈ Hermn , and U ∈ U(n), the odd spectral localiser Lκ (X, U ) := κU
−X
obeys


n−1
max
sig(Lκ (X, U )) = 2
,
2
X∈Hermn , U ∈U(n)
exhibiting a strict 1-unit index deficit below Theorem 2.1 at every even dimension n =
2k. The upper bound combines Weyl’s inequality, a Schur-complement determinantal
contradiction κ2k < det(P ) det(Q) < κ2k (revealing a razor-sharp transition at condition
number κ(W ) = 1), and a two-case singular-boundary perturbation; exact spectral symmetry
holds in n = 2, and saturation for all n ≥ 3 is achieved by an explicit geometric staircase
with cyclic shift S2k+1 .
3. Sharp Commutator–Gap Uncertainty Laws and Simultaneous Saturation
 (TheoM
n
rem 4.1): Conjugating Lκ (X, U ) by W = H diag(In , U ) yields B+κI
M
B−κIn with B =
1
∗
2 (X −U XU ). By Cauchy interlacing, every invertible Lκ (X, U ) with index |ν| = k ≥ 1 and
spectral gap µ0 := σmin (Lκ ) > 0 satisfies λj (sgn(ν)(X − U XU ∗ )) ≥ 2(κ + µ0 ) (1 ≤ j ≤ k),
∥[X, U ]∥op ≥ 2(κ + µ0 ) (doubling the naive L2 -block bound κ), ∥[X, U ]∥1 ≥ 4k(κ + µ0 ),
4kn
and ∥[X, U ]∥2F ≥ n−k
(κ + µ0 )2 . All three inequalities are simultaneously saturated with
exact equality for every k ≥ 1 and every µ0 ∈ (0, κ/2] by X = diag(κ + µ0 , −(κ + µ0 ), 0)⊕k ,
U = S3⊕k (yielding the integer Pythagorean spectrum {5, 13 , −42 } of 2L1 at µ0 = κ/2).
4. Higher-Dimensional Chiral Rank-Deficiency Vanishing and Capacity Bounds
(Theorem
5.1): For odd d = 2r + 1 (s = 2r ), dimR spanR {A1 , . . . , Ad } < d (in particular
√
Pd
n < d) forces sig( j=1 Aj ⊗ Γj ) = 0; in general | sig(Ld )| ≤ 2⌊(s − 1)n/2⌋, while in d = 5
we exhibit a small-integer 3 × 3 witness achieving sig = +4.

1


5. Exact All-Dimension Spectrum, Central-Binomial Signature, and Single-Sphere
Collapse of LCl
every odd d = 2r + 1 (r ≥ 1) and every λ ∈ R2r+1 ,
λ (Theorem 6.1): For
P
2r+1
r
the diagonal Clifford localiser LCl
λ :=
j=1 (Γj − λj I2 ) ⊗ Γj has closed-form determinant
det LCl
λ


=

∥λ∥2 − 1

r 
Y
(2r−1
r−1 )

2r
(r−m
)
∥λ∥2 + 4m2 − 1
,

m=1
2r
collapsing the entire real Clifford
spectrum onto the single

 unit sphere S = {∥λ∥2 = 1}
2r−1
2r
with kernel dimension r−1 and interior signature + r .
All finite-matrix spectral certificates (4×4 Pauli, 6×6 Pythagorean, 16×16 d = 5 Clifford spectra
and 3-dimensional unit-sphere kernel), inductive exterior-Casimir and central-binomial/Pascal
identities, staircase negativity chains, and conditional integer/algebraic bridge lemmas (24
exported theorems, all 24 axiom-audited, zero sorry, zero Mathlib dependencies, core axioms
only) are formally checked in Lean 4.36.0, complemented by an AST-audited zero-float SymPy
suite covering all symbolic, unimodular Sylvester-congruence, and d = 3, 5, 7 certificates.

MSC 2020: 15A42, 15A18, 46L80, 15A66, 81Q10.
Keywords: spectral localiser, Clifford pseudospectrum, odd index pairing, Sylvester inertia,
Cauchy interlacing, commutator uncertainty inequality, central binomial signature, Hodge duality.

1

Introduction

The spectral localiser, introduced by Loring [8] and developed into a systematic finite-volume
K-theory calculus by Loring and Schulz-Baldes [9, 10], embeds noncommutative operator tuples
directly into a finite-dimensional self-adjoint Dirac matrix whose half-signature ν = 12 sig(L)
computes topological invariants such as winding numbers, Chern numbers, and Bott indices
[3, 4, 2]. Recent E-theoretic and KK-theoretic formulations by Li and Mesland [6] and van den
Dungen [11] further clarify how the odd spectral localiser pairs a K1 -unitary with an unbounded
spectral triple via quasi-projections and asymptotic morphisms.
In finite dimension n, two canonical spectral localisers stand at the center of this theory:
Definition 1.1 (Multi-matrix Clifford and odd spectral localisers). Let n ≥ 1.
(i) For an odd integer d = 2r + 1 ≥ 3 (r ≥ 1) with spinor dimension s := 2r , fix an irreducible
set of Hermitian Clifford generators Γ1 , . . . , Γd ∈ Herms satisfying {Γj , Γk } = 2δjk Is and
the chirality normalization i−r Γ1 Γ2 · · · Γd = Is (for d = 3, Γ1 , Γ2 , Γ3 = σx , σy , σz ). For any
d-tuple (A1 , . . . , Ad ) ∈ Hermdn and probe point λ = (λ1 , . . . , λd ) ∈ Rd , the d-matrix Clifford
spectral localiser is
Lλ (A1 , . . . , Ad ) :=

d
X

(Aj − λj In ) ⊗ Γj ∈ Hermsn ,

(1)

j=1

with L(A1 , . . . , Ad ) := L0 (A1 , . . . , Ad ). Its real Clifford spectrum is ΛCl (A1 , . . . , Ad ) := {λ ∈
Rd : det Lλ (A1 , . . . , Ad ) = 0}.
(ii) For any Hermitian X ∈ Hermn , unitary U ∈ U(n), and scaling parameter κ > 0, the odd
spectral localiser is
!
X
κU
Lκ (X, U ) :=
∈ Herm2n ,
(2)
κU ∗ −X
which coincides with L(κA1 , κA2 , X) for the special case A1 − iA2 = U ∈ U(n).
For any matrix W ∈ Mn (C), we write σmin (W ) and σmax (W ) for its smallest and largest singular
values, respectively; when M ∈ Hermn is Hermitian, σmin (M ) = min | spec(M )| is its spectral
gap around 0. For any Hermitian matrix M , we write n+ (M ), n0 (M ) = dim ker(M ), and
n− (M ) for the numbers of strictly positive, zero, and strictly negative eigenvalues (counted
with multiplicity), and sig(M ) := n+ (M ) − n− (M ) for its signature. When M ∈ Herm2n is
2


invertible, sig(M ) = 2(n+ (M ) − n) is even and ν(M ) := 12 sig(M ) ∈ Z is its integer localiser
index. For odd d = 2r + 1 ≥ 3 and n ≥ 1, we define the d-matrix Clifford topological capacity
Σd (n) := max(A1 ,...,Ad )∈Hermdn | sig(L(A1 , . . . , Ad ))|.
While existing results show that sufficiently small commutators guarantee invertibility and
preserve topological invariants (in the spirit of Voiculescu’s obstruction [12] and Lin’s theorem
[7]), three fundamental finite-dimensional questions have lacked exact answers:
• Topological capacity: What is the exact maximum possible | sig(L)| achievable in matrix
dimension n, and how does imposing unitarity on U ∈ U(n) alter that capacity?
• Sharp commutator–gap uncertainty: Given an invertible odd localiser Lκ (X, U ) with
nonzero index |ν| = k and spectral gap µ0 = σmin (Lκ ) > 0, what are the exact sharp lower
bounds on ∥[X, U ]∥op , ∥[X, U ]∥1 , and ∥[X, U ]∥2F ?
• Exact higher-dimensional Clifford geometry: What is the full spectrum and real
algebraic singularity locus ΛCl (Γ1 , . . . , Γ2r+1 ) ⊂ R2r+1 of the canonical diagonal Clifford
localiser LCl
λ in arbitrary odd dimension d = 2r + 1?
This paper answers all three questions in exact closed form. Table 1 and Figure 1 summarize
our five main theorems.
Table 1: Summary of exact spectral localiser capacity, uncertainty, and Clifford-surface laws proved
in this work.
Setting

Operator / Constraint

d = 3, Aj ∈ Hermn
Odd Lκ (X, U ), U ∈ U(n)
Odd Lκ (X, U ), |ν| = k, gap µ0
Odd d = 2r + 1 (s = 2r )

L = j=1 Aj ⊗ σj

X κU
∗
Lκ = κU
−X
D = sgn(ν)(X − U XU ∗ )
Pd
Ld = j=1 Aj ⊗ Γj

Diagonal LCl
λ , d = 2r + 1

P2r+1

P3

j=1

(Γj − λj I) ⊗ Γj

max |ν|
3-matrix Clifford ⌊n/2⌋
4
3

Exact Law Proved

Reference

max | sig(L)| = 2⌊n/2⌋ (Pauli direct sums)
max | sig(Lκ )| = 2⌊(n − 1)/2⌋ (even-n deficit; even χ at n = 2)
4kn
λj (D) ≥ 2(κ + µ0 ), ∥[X, U ]∥1 ≥ 4k(κ + µ0 ), ∥[X, U ]∥2F ≥ n−k
(κ + µ0 )2
dim span{Aj } < d =⇒ sig = 0; | sig | ≤ 2⌊(s − 1)n/2⌋; Σ5 (3) ≥ 4

2r−1 Q
2r
r
det = (∥λ∥2 − 1)( r−1 )
(∥λ∥2 + 4m2 − 1)(r−m) , sig(LCl ) = 2r

Thm. 2.1
Thm. 3.1
Thm. 4.1
Thm. 5.1

2r
sig(LCl
λ )/ r

1
2

Odd Lκ (X, U ): ⌊(n − 1)/2⌋

1 2 3 4 5 6 7 8 n
(a) Even-n unitarity deficit (Thms. 2.1–3.1)

r

Thm. 6.1


1

Interior: + 2r
r

−1 deficit

2
1

0

m=1

S 2r : ker =

2r−1
r−1


Exterior: 0

1
2 ∥λ∥2
(b) Universal S 2r collapse (Thm. 6.1)

Figure 1: (a) Exact topological index capacity max |ν| for unrestricted 3-matrix Clifford localisers
(⌊n/2⌋) versus unitary odd localisers Lκ (X, U ) (⌊(n − 1)/2⌋), separated by an exact 1-unit deficit
at every even n = 2k. (b) Across every odd dimension d = 2r + 1, all real singularities of the
diagonal Clifford localiser LCl
the single unit sphere S 2r = {∥λ∥2 = 1} with kernel
λ collapse onto 
2r−1
2r
dimension r−1 and interior signature + r .

2

Exact Topological Capacity of the 3-Matrix Clifford Localiser

We begin with the unrestricted 3-matrix Clifford spectral localiser L(A1 , A2 , A3 ) = A1 ⊗ σx + A2 ⊗
σy + A3 ⊗ σz . Although L ∈ Herm2n is a traceless 2n × 2n Hermitian matrix—which in isolation
could have signature as large as 2n − 2—the tensor-product structure with Pauli matrices cuts the
maximum possible signature by a factor of 2.
3


Theorem 2.1 (Exact 3-Matrix Clifford Topological Capacity). For every integer n ≥ 1 and every
triple of Hermitian matrices (A1 , A2 , A3 ) ∈ Herm3n , let L := A1 ⊗ σx + A2 ⊗ σy + A3 ⊗ σz ∈ Herm2n .
Then

n0 (L) ≥ 2 max 0, n − 2n− (L)
(3)
and consequently
max

A1 ,A2 ,A3 ∈Hermn

sig(A1 ⊗ σx + A2 ⊗ σy + A3 ⊗ σz ) = 2

n
.
2

 

(4)

Proof. Replacing (A1 , A2 , A3 ) by (−A1 , −A2 , −A3 ) negates L, so it suffices to bound sig(L) =
n+ (L) − n− (L) from above. Write m := n− (L) and let 
V− ⊂Cn ⊕ Cn denote the m-dimensional
strictly negative eigenspace of L, spanned by vectors
subspace
S :=

n

(j)

(j)

u1

(j)

u2

(j = 1, . . . , m). Define the linear

(j)

v ∈ Cn : ⟨v, u1 ⟩ = 0 and ⟨v, u2 ⟩ = 0 for all j = 1, . . . , m

o

⊂ Cn .

Since S is defined by 2m linear equations in Cn , we have dim S ≥ max(0, n − 2m).
Fix any v ∈ S, and consider the two orthogonal vectors w1 := ( v0 ) and w2 := ( v0 ) in Cn ⊕ Cn .
By definition of S, both w1 and w2 lie in V−⊥ , the nonnegative eigenspace of L on which L|V ⊥ ⪰ 0.
−

Because L =


A3
A1 −iA2
A1 +iA2 −A3


, we have

0 ≤ ⟨w1 , Lw1 ⟩ = ⟨v, A3 v⟩,

0 ≤ ⟨w2 , Lw2 ⟩ = −⟨v, A3 v⟩,

which forces ⟨w1 , Lw1 ⟩ = ⟨w2 , Lw2 ⟩ = 0. Since L is positive semidefinite on V−⊥ and w1 , w2 ∈ V−⊥ ,
Cauchy–Schwarz for the positive semidefinite form ⟨·, L·⟩ on V−⊥ gives ⟨y, Lwa ⟩ = 0 for all y ∈ V−⊥ ;
meanwhile V− is L-invariant, so ⟨z, Lwa ⟩ = ⟨Lz, wa ⟩ = 0 for all z ∈ V− . Hence Lw1 = Lw2 = 0,
proving (S ⊕ S) ⊂ ker(L) and therefore n0 (L) ≥ 2 dim S ≥ 2 max(0, n − 2m), establishing (3).
Now count all 2n eigenvalues of L: n+ (L) + m + n0 (L) = 2n. Thus
sig(L) = n+ (L) − m = 2n − 2m − n0 (L) ≤ min 2n − 2m, 2m ≤ 2


n
,
2

 

since min(n − m, m) ≤ ⌊n/2⌋ for every integer m ≥ 0 (verified in Lean 4 as clifford_d3_
capacity_bound).
To prove attainability, note that for n = 2 the Pauli triple (σx , σy , σz ) gives
L(σx , σy , σz ) = σx ⊗ σx + σy ⊗ σy + σz ⊗ σz = 2 SWAP − I4 ,
whose eigenvalues are +1 (multiplicity 3) and −3 (multiplicity 1), giving sig = +2 (verified in
Lean 4). Taking the direct sum of k = ⌊n/2⌋ copies of (σx , σy , σz ) (padded with a 1 × 1 zero block
when n = 2k + 1 is odd) yields sig(L) = 2k = 2⌊n/2⌋.
Remark 2.2 (Spin-j fuzzy sphere). Every nontrivial irreducible spin-j representation (Jx , Jy , Jz ) of
su(2) with j ∈ 12 Z≥1 (dimension n = 2j + 1 ≥ 2) satisfies L(Jx , Jy , Jz ) = (J + S)2 − J2 − S2 (where
S := 12 σ) with eigenvalues +j > 0 (multiplicity 2j + 2) and −(j + 1) < 0 (multiplicity 2j), yielding
sig = +2 regardless of n ≥ 2. (For the trivial j = 0, n = 1 representation, L(0, 0, 0) = 0 ∈ Herm2
has eigenvalue 0 of multiplicity 2 and sig = 0.) Thus for n ≥ 4, maximizing topological index
capacity requires breaking global irreducibility into decoupled two-level blocks.

4


3

Odd Spectral Localiser Capacity and the Unitarity Deficit
Phenomenon


X κU
Every odd spectral localiser Lκ (X, U ) = κU
(X ∈ Hermn , U ∈ U(n), κ > 0) is a special
∗ −X
instance of the 3-matrix Clifford localiser L(κA1 , κA2 , X) with W := A1 − iA2 = U ∈ U(n).
Notice, however, that the Pauli extremizer of Theorem 2.1 uses W = σx − iσy = ( 02 00 ), which
has rank 1 and is strictly singular. We now prove that restricting W to the unitary group U(n)
imposes an exact 1-unit topological index deficit at every even dimension n = 2k.

Theorem 3.1 (Exact Odd Localiser Capacity and Unitarity Deficit). Let n ≥ 1 and κ > 0.
(a) Exact Capacity: Over all Hermitian X ∈ Hermn and unitary U ∈ U(n),
max

X∈Hermn , U ∈U(n)

sig(Lκ (X, U )) = 2


n−1
.
2


(5)

In particular, at every even dimension n = 2k ≥ 2, unitarity enforces the strict deficit
2(k − 1) < 2k = 2⌊n/2⌋.
(b) Condition-Number Phase Transition
For any even n = 2k ≥ 2 and any
 at U(2k):

X W
invertible W ∈ GL2k (C), achieving | sig( W ∗ −X )| = 2k requires the positive and negative
parts X ≃ P ⊕ (−Q) (P, Q ≻ 0) to satisfy
σmin (W )2k < det(P ) det(Q) < σmax (W )2k ,

(6)

which is impossible whenever κ(W ) := σmax (W )/σmin (W ) = 1 (i.e., W ∈ R>0 · U(2k)).

0 1 ⊕k (with condition number κ(W ) =
Conversely, for every ε > 0, the matrix Wε := 1+ε
ε
0
1 + ε) attains sig = 2k via Xε = diag(1 + 2ε , −(1 + 2ε ))⊕k .
(c) Exact Spectral Symmetry in n = 2: For every X ∈ Herm2 , U ∈ U(2), and κ > 0, the characteristic polynomial det(λI4 − Lκ (X, U )) is an even polynomial in λ, so spec(Lκ (X, U )) =
{±λ1 , ±λ2 } is identically symmetric around 0.
Proof. Rescaling X 7→ κ−1 X reduces without loss of generality to κ = 1, since Lκ (X, U ) =
κL1 (κ−1 X, U ).
Proof of (a)
 and (b),
 upper bound. Let W ∈ GLn (C) be invertible (in particular W = U ∈ U(n)),
X W
and let L := W ∗ −X . By Theorem 2.1, we already know | sig(L)| ≤ 2⌊n/2⌋; for odd n = 2k + 1,
this equals 2⌊(n − 1)/2⌋, immediately establishing the upper bound in (a) for all odd n.
Suppose now that n = 2k ≥ 2 is even, and suppose for contradiction (or to derive (6))
that | sig(L)| = 2k; replacing X by −X if necessary, assume sig(L) = +2k. Then n+ (L) = 3k,
n− (L) = k, and n0 (L) = 0, so L isstrictly invertible. We first establish that any invertible
X′ W
X ′ ∈ Herm2k satisfying sig( W
∗ −X ′ ) = +2k must have inertia (p, 0, q) = (k, 0, k) and satisfy
′
′
∗
′
−1
S := X + W (X ) W ≺ 0. Indeed, for any invertible X ′ with p positive and q = 2k − p
negative
eigenvalues,
performing block congruence by the lower-triangular unit-determinant matrix


In
0
−W ∗ (X ′ )−1 In gives
In
0
∗
′
−1
−W (X )
In

!

X′
W
∗
W −X ′

!

In −(X ′ )−1 W
0
In

!

!

=

X′
0
.
′
0 −(X + W ∗ (X ′ )−1 W )

(7)

By Sylvester’s law of inertia [5], writing S ′ := X ′ + W ∗ (X ′ )−1 W , we obtain the exact identity
sig(L′ ) = sig(X ′ ) − sig(S ′ ) = (p − q) − n+ (S ′ ) − n− (S ′ ) .


(8)

Because W is invertible, W ∗ (X ′ )−1 W has the same inertia (p, 0, q) as X ′ . By Weyl’s inequality
[13, 5], the sum S ′ = X ′ + W ∗ (X ′ )−1 W of two Hermitian matrices with p positive eigenvalues

5


each satisfies n+ (S ′ ) ≥ max(0, 2p − n) = max(0, p − q). Since S ′ is invertible (as L′ is invertible),
n− (S ′ ) = n − n+ (S ′ ), so
2k = sig(L′ ) = (p − q) + n − 2n+ (S ′ ) ≤ (p − q) + n − 2 max(0, p − q) = 2 min(p, q).
Since p + q = 2k, this forces p = q = k, n+ (S ′ ) = 0, and hence S ′ = X ′ + W ∗ (X ′ )−1 W ≺ 0 (strictly
negative definite).
Now return to our original matrix X with sig(L) = +2k (and L invertible). For sufficiently
small δ> 0, both perturbed matrices X+ := X + δIn and X− := X − δIn are invertible and keep
X
W
L± := W±∗ −X± invertible with sig(L± ) = +2k. Applying the conclusion n+ (X ′ ) = k to both
X+ and X− yields
n+ (X) + n0 (X) = n+ (X+ ) = k = n+ (X− ) = n+ (X),
forcing n0 (X) = 0! Hence X itself is necessarily invertible with p = q = k and S := X +
W ∗ X −1 W ≺ 0.


0
Conjugating (X, W ) by a unitary diagonalizing X, write X = P0 −Q
with P, Q ≻ 0 (k × k),


−1 = V11 V12 into k × k blocks.
11 W12
and partition W = W
W21 W22 and W
V21 V22
1. Looking at the top-left k × k principal block of X + W ∗ X −1 W ≺ 0:
∗ −1
∗ −1
P +W11
P W11 −W21
Q W21 ≺ 0

=⇒

∗ −1
∗ −1
Q W21 .
0 ≺ P ⪯ P +W11
P W11 ≺ W21

Taking determinants (monotonic on the positive definite cone) and using | det W21 | ≤
∥W21 ∥kop ≤ ∥W ∥kop = σmax (W )k (as W21 is a submatrix of W ),
det(P ) < | det W21 |2 det(Q)−1 ≤ σmax (W )2k det(Q)−1
=⇒

det(P ) det(Q) < σmax (W )2k .

2. Multiplying X + W ∗ X −1 W ≺ 0 on the left by (W ∗ )−1 and on the right by W −1 yields the
congruent strictly negative definite matrix X −1 + (W −1 )∗ XW −1 ≺ 0. Its top-left k × k
principal block satisfies
∗
∗
P −1 + V11
P V11 − V21
QV21 ≺ 0

=⇒

∗
0 ≺ P −1 ≺ V21
QV21 .

Taking determinants and using | det V21 | ≤ ∥V21 ∥kop ≤ ∥W −1 ∥kop = σmin (W )−k ,
det(P )−1 < | det V21 |2 det(Q) ≤ σmin (W )−2k det(Q)
=⇒

det(P ) det(Q) > σmin (W )2k .

This establishes (6). When W = U ∈ U(2k), σmin (U ) = σmax (U ) = 1, producing the contradiction
1 < det(P ) det(Q) < 1 and ruling out | sig(L)| = 2k.
It remains to rule out the singular boundary case sig(L) = 2k−1 for even n = 2k with U ∈ U(2k).
Suppose n+ (L) − n− (L) = 2k − 1. If n− (L) ≤ k − 1, then (3) forces n0 (L) ≥ 2(2k − 2n− (L)) and
hence n+ (L) − n− (L) ≤ 4k − 2n− (L) − n0 (L) ≤ 2n− (L) ≤ 2k − 2, impossible. Thus necessarily
n− (L) = k, n0 (L) = 1, and n+ (L) = 3k − 1. Let w = ( uv ) ∈ ker(L) be a unit nullvector, so
Xu + U v = 0 and U ∗ u − Xv = 0 (in particular ∥Xu∥ = ∥v∥, ∥Xv∥ = ∥u∥, and u, v ̸= 0). We
exhibit a smooth perturbation (X(δ), U (δ)) ∈ Herm2k × U(2k) whose first-order eigenvalue shift
λ̇(0) = ⟨w, L̇(0)w⟩ is strictly nonzero, moving the simple zero eigenvalue strictly positive for one
sign of δ while preserving the signs of all 4k − 1 nonzero eigenvalues—producing an invertible
L(X(δ), U (δ)) with sig = 2k, which we have already ruled out! Indeed:
• Case 1: |u⟩⟨u| =
̸ |v⟩⟨v|. Set H := |u⟩⟨u| − |v⟩⟨v| ∈ Herm2k \ {0} and (X(δ), U (δ)) :=
(X + δH, U ); then λ̇(0) = ⟨u, Hu⟩ − ⟨v, Hv⟩ = Tr(H 2 ) > 0.

6


• Case 2: |u⟩⟨u| = |v⟩⟨v|. Then v = eiθ u for some θ ∈ R with ∥u∥ = ∥v∥ > 0, whence
⟨v, Xv⟩ = +⟨u, Xu⟩. On the other hand, the nullvector equations Xu = −U v and Xv = U ∗ u
yield ⟨v, Xv⟩ = ⟨v, U ∗ u⟩ = ⟨u, U v⟩ = −⟨u, Xu⟩. Comparing the two equalities forces
⟨u, Xu⟩ = 0 automatically, so Xu ⊥ u with ∥Xu∥ = ∥U v∥ = ∥v∥ = ∥u∥ > 0. Define the
Hermitian generator K := i(|u⟩⟨Xu| −
 |Xu⟩⟨u|) ∈ Herm2k and the smooth unitary path
iδK
(X(δ), U (δ)) := (X, e U ), so L̇(0) = −iU0∗ K iKU
. Because ⟨u, Xu⟩ = 0 and U v = −Xu,
0
2
we have K(Xu) = i∥Xu∥ u and hence iKU v = −iK(Xu) = +∥Xu∥2 u, giving
λ̇(0) = 2 Re⟨u, iKU v⟩ = 2∥u∥2 ∥Xu∥2 = 2∥u∥4 > 0.
In both cases a contradiction follows, proving | sig(Lκ (X, U ))| ≤ 2k − 2 = 2⌊(n − 1)/2⌋ for every
even n = 2k (including singular X and singular L).
Proof of (a), attainability for all n ≥ 1. For n ∈ {1, 2}, the trivial pair (X, U ) = (0, In ) gives
sig(L1 (0, In )) = 0 = 2⌊(n − 1)/2⌋. For odd n = 2k + 1 (k ≥ 1), set b0 := 2, aj := 4j−1 , and
bj := 2·41j−1 for j = 1, . . . , k, and define the diagonal matrix
Xk := diag a1 , −b1 , a2 , −b2 , . . . , ak , −bk , −b0


∈ Herm2k+1 ,

paired with the cyclic shift unitary S2k+1 ∈ U(2k + 1) defined by S2k+1 em = e(m+1) mod (2k+1) (so
∗
(S2k+1
Xk−1 S2k+1 )m,m = (Xk )−1
(m+1) mod (2k+1), (m+1) mod (2k+1) ). Then Xk has p = k positive and
∗
q = k + 1 negative eigenvalues (sig(Xk ) = −1), while S := Xk + S2k+1
Xk−1 S2k+1 is diagonal with
entries:
• aj − b1j = 4j−1 − 2 · 4j−1 = −4j−1 < 0 (j = 1, . . . , k);
1
= − 2·41j−1 + 41j = − 41j < 0 (j = 1, . . . , k − 1);
• −bj + aj+1

• −bk − b10 = − 2·41k−1 − 12 < 0;
• −b0 + a11 = −2 + 1 = −1 < 0.
Hence S ≺ 0 (sig(S) = −(2k + 1)), so (8) gives sig(L1 (Xk , S2k+1 )) = −1 − (−(2k + 1)) = +2k =
2⌊(n − 1)/2⌋. For even n = 2k + 2, padding with the 1 × 1 block (0, 1) (whose eigenvalues are ±1,
contributing 0 to sig) achieves sig = +2k = 2⌊(n − 1)/2⌋.

0 1 and X = diag(1 + ε , −(1 + ε )),
Proof of (b), attainability for κ(W ) = 1 + ε. For Wε = 1+ε
ε
0
2
2
direct evaluation gives
Xε + Wε∗ Xε−1 Wε

ε(4 + ε)
ε(4 + 3ε)
= diag −
, −
2(2 + ε)
2(2 + ε)


≺ 0,

so (8) yields sig = 0 − (−2) = +2; taking k-fold direct sums attains sig = 2k.
Proof of (c). For n = 2 and κ = 1, write Y := U ∗ XU 
(so Tr(Y ) = Tr(X) =: t and
A −U
det(Y ) = det(X) =: δ). Using the block determinant identity det −U
= det(U ∗ AU D − I2 )
∗ D
(valid because U ∗ is invertible and det(U ∗ ) det(U ) = 1), we obtain
det λI4 − L1 (X, U ) = det (λI2 − Y )(λI2 + X) − I2


= det λ2 I2 + λ(X − Y ) − (Y X + I2 ) .


For any 2×2 matrices A, B, det(λ2 I2 +λA+B) = λ4 +λ3 Tr(A)+λ2 (det A+Tr B)+λ Tr(adj(A)B)+
det B. Here A = X − Y has Tr(A) = 0, so the λ3 -coefficient vanishes and adj(A) = −A = Y − X.
Therefore the λ1 -coefficient equals
Tr (Y − X)(−Y X − I2 ) = Tr(XY X − Y 2 X) + Tr(X − Y ) = Tr(X 2 Y − Y 2 X).


By the 2 × 2 Cayley–Hamilton theorem, X 2 = tX − δI2 and Y 2 = tY − δI2 , whence
Tr(X 2 Y − Y 2 X) = t Tr(XY − Y X) − δ Tr(Y − X) = 0.
Thus both odd coefficients vanish identically, proving det(λI4 −Lκ (X, U )) = det(−λI4 −Lκ (X, U )).

7


4

Sharp Commutator–Gap Uncertainty Laws via Hadamard Conjugation

2
Standard
localiser
 2 2
 stability bounds deduce invertibility of Lκ (X, U ) from Lκ (X, U ) =
X +κ In κ[X,U ]
, which discards X 2 ⪰ 0 and gives only ∥[X, U ]∥op ≥ κ whenever sig(Lκ ) ̸= 0.
κ[X,U ]∗ X 2 +κ2 In
We now introduce a one-line unitary Hadamard conjugation that extracts the exact sharp
commutator–gap uncertainty inequalities across operator, nuclear, and Frobenius norms simultaneously—and achieves exact simultaneous equality for every index k ≥ 1.

Theorem 4.1 (Sharp Commutator–Gap Uncertainty Laws and Simultaneous Saturation). Let
n ≥ 1, κ > 0, X ∈ Hermn , and U ∈ U(n), and define Y := U XU ∗ , M := 12 (X + Y ), and
B := 12 (X − Y ).


(a) Exact Hadamard–Cauchy Interlacing: The unitary matrix W := √12
U(2n) conjugates Lκ (X, U ) to

In In
In −In

In 0
0 U

∈

!

B + κIn
M
.
M
B − κIn

W Lκ (X, U ) W ∗ =

(9)

Ordering eigenvalues non-increasingly (λ1 ≥ λ2 ≥ · · · ), Cauchy interlacing yields, for every
j ∈ {1, . . . , n},
λn+j Lκ (X, U ) ≤ λj (B) − κ,


λj Lκ (X, U ) ≥ λj (B) + κ.

(10)


(b) Sharp Commutator–Gap Uncertainty Inequalities: Suppose Lκ (X, U ) is invertible
with index ν := 12 sig(Lκ (X, U )) (|ν| = k ≥ 1) and spectral gap µ0 := σmin (Lκ (X, U )) > 0.
Set D := sgn(ν)(X − U XU ∗ ) ∈ Hermn (which is traceless and equals sgn(ν)[X, U ]U ∗ , hence
shares all singular values with [X, U ] by right-unitary invariance). Then:
λj (D) ≥ 2(κ + µ0 )

(j = 1, . . . , k),

in particular ∥[X, U ]∥op ≥ 2(κ + µ0 ),
(11)

∥[X, U ]∥1 ≥ 4k(κ + µ0 ) = 2 sig(Lκ (X, U )) κ + σmin (Lκ (X, U )) ,
4kn
∥[X, U ]∥2F ≥
(κ + µ0 )2 .
n−k

(12)


(13)

(c) Simultaneous Exact Saturation: For every integer k ≥ 1, every κ > 0, and
 every
010
spectral gap µ0 ∈ (0, κ/2], let β := κ + µ0 , X0 := diag(β, −β, 0), and S3 := 0 0 1 ∈ U(3).
100

In dimension n = 3k, the block-diagonal pair (X, U ) := (X0⊕k , S3⊕k ) has exact signature
sig(Lκ (X, U )) = +2k, exact spectral gap σmin (Lκ (X, U )) = µ0 , and attains simultaneous
exact equality in all three bounds (11)–(13):
λ1 (D) = · · · = λk (D) = ∥[X, U ]∥op = 2(κ + µ0 ),
∥[X, U ]∥1 = 4k(κ + µ0 ),

∥[X, U ]∥2F = 6k(κ + µ0 )2 .

At the Pythagorean boundary µ0 = κ/2, the rescaled operator κ2 Lκ (X0 , S3 ) has the exact
integer spectrum {+5, +1, +1, +1, −4, −4}.
Proof. Proof of (a). First conjugate Lκ (X, U ) by diag(In , U ):
In 0
0 U

!

X
κU
κU ∗ −X

!

In 0
0 U∗

!

X κIn
κIn −Y

=

8

!

!

=

M +B
κIn
.
κIn
−M + B


Now conjugate by the real orthogonal Hadamard block matrix H := √12


1 M + B + κIn κIn − M + B
M +B
κIn
H
H=
κIn
−M + B
2 M + B − κIn κIn + M − B
!

In In
In −In

!


:

In In
In −In

!

!

=

B + κIn
M
,
M
B − κIn

proving (9). Applying Cauchy’s interlacing theorem [5, 1] to the n × n principal submatrices
B − κIn and B + κIn of the 2n × 2n Hermitian matrix (9) yields (10).
Proof of (b). Replacing X by −X negates both ν and X − U XU ∗ while leaving σmin (Lκ ) and
all singular values of [X, U ] unchanged, so assume ν = +k ≥ 1. Then Lκ (X, U ) has n + k strictly
positive eigenvalues, all ≥ µ0 ; in particular, λn+j (Lκ ) ≥ µ0 for all j = 1, . . . , k. By (10),
µ0 ≤ λn+j (Lκ ) ≤ λj (B) − κ =

1
λj (D) − κ
2

=⇒

λj (D) ≥ 2(κ + µ0 )

(j = 1, . . . , k),

proving (11). Because D = X − U XU ∗ is Hermitian and traceless (Tr(D) = Tr(X) − Tr(U XU ∗ ) =
0), the sum of its positive eigenvalues equals the sum of the absolute values of its negative
eigenvalues, so
∥[X, U ]∥1 = ∥D∥1 = 2

X

λj (D) ≥ 2

k
X

λj (D) ≥ 4k(κ + µ0 ),

j=1

λj (D)>0

proving (12). Finally, let S+ := kj=1 λj (D) ≥ 2k(κ + µ0 ). Since Tr(D) = 0, the remaining n − k
P
eigenvalues of D satisfy nj=k+1 λj (D) = −S+ (note n − k ≥ 1 by Theorem 3.1(a)). Applying
P

Cauchy–Schwarz to those n − k eigenvalues gives
Pk
2
2
j=1 λj (D) ≥ 4k(κ + µ0 ) . Adding these yields
∥[X, U ]∥2F =

n
X

λj (D)2 ≥ 4k(κ + µ0 )2 +

j=1

j=k+1 λj (D)

Pn

2

S2

2

2

0)
+
≥ n−k
≥ 4k (κ+µ
, while
n−k

4kn
4k 2 (κ + µ0 )2
=
(κ + µ0 )2 ,
n−k
n−k

proving (13).
Proof of (c). Because X0 = diag(β, −β, 0) is diagonal and S3 is a permutation matrix,
Y0 = S3 X0 S3∗ = diag(−β, 0, β) is also diagonal, hence both M0 = 12 (X0 + Y0 ) = diag(0, − β2 , β2 )
and B0 = 12 (X
− Y0 ) = diag(β, − β2 , − β2 ) are diagonal. By (9), Lκ (X0 , S3 ) decouples into three
0
b +κ m

j
2 × 2 blocks jmj bj −κ
(j = 0, 1, 2):
• j = 0: (b0 , m0 ) = (β, 0) yields exact eigenvalues β + κ = 2κ + µ0√> 0 and β − κ = µ0 > 0;

−β±

β 2 +4κ2

⇐⇒

µ0 ≤

• j = 1, 2: (bj , mj ) = (− β2 , ∓ β2 ) each yield exact eigenvalues
(one positive, one
2
negative).
Thus Lκ (X0 , S3 ) has 4 positive and 2 negative eigenvalues (sig = +2). Moreover, the positive root
of λ2 + βλ − κ2 = 0 satisfies λ ≥ µ0 if and only if
µ20 + (κ + µ0 )µ0 − κ2 = (2µ0 − κ)(µ0 + κ) ≤ 0
√
β+

β 2 +4κ2

κ
,
2

while the negative root has |λ| =
> β > µ0 . Hence σmin (Lκ (X0 , S3 )) = µ0 for all
2
µ0 ∈ (0, κ/2]. Meanwhile D0 = 2B0 = diag(2β, −β, −β) satisfies λ1 (D0 ) = ∥D0 ∥op = 2(κ + µ0 ),
4kn
∥D0 ∥1 = 4(κ + µ0 ), and ∥D0 ∥2F = 6(κ + µ0 )2 . Taking k-fold direct sums gives n = 3k, n−k
= 6k,
p
and exact simultaneous equality in (11)–(13). At µ0 = κ/2 (β = 32 κ), β 2 + 4κ2 = 52 κ (the (3, 4, 5)
Pythagorean triple!), so κ2 Lκ (X0 , S3 ) has the exact integer spectrum {+5, +1, +1, +1, −4, −4}.

9


5

Higher-Dimensional Clifford Localisers: Chiral Rank Obstructions and Spinor-Pair Bounds

We now turn to general odd-dimensional Clifford localisers Ld (A1 , . . . , Ad ) = dj=1 Aj ⊗ Γj ∈
Hermsn (d = 2r + 1 ≥ 3, s = 2r ). Two general structural laws govern their topological capacity.
P

Theorem 5.1 (Chiral Rank-Deficiency Vanishing and Universal Spinor-Pair Capacity Bound).
Let d = 2r + 1 ≥ 3 (r ≥ 1) with spinor dimension s = 2r , and let A1 , . . . , Ad ∈ Hermn (n ≥ 1).
(a) Chiral Rank-Deficiency Vanishing: If dimR spanR {A1 , . . . , Ad } < d, then Ld (A1 , . . . , Ad )
anticommutes with a unitary chiral involution In ⊗ Γu , forcing
√ exact ±λ spectral symmetry
and sig(Ld ) = 0. In particular, sig(Ld ) ≡ 0 whenever n < d (and for real symmetric Aj
whenever n(n+1)
< d, or for traceless Aj whenever n2 − 1 < d).
2
(b) Universal Spinor-Pair Capacity Bound: For all n ≥ 1 and all (A1 , . . . , Ad ) ∈ Hermdn ,
n0 (Ld ) ≥ s max 0, n − 2n− (Ld )


=⇒

sig(Ld (A1 , . . . , Ad )) ≤ 2


(s − 1)n
. (14)
2


(c) Exact Sharpness of the d = 5 Dimension Threshold: In d = 5 (s = 4), max | sig(L5 )| =
0 for n ∈ {1, 2} by (a), whereas at n = 3 an explicit small-integer quintuple A1 , . . . , A5 ∈
Herm3 (Z[i]) achieves sig(L5 ) = +4 (certified via exact rational Sylvester congruence in
scripts/verify_clifford_odd_localiser.py), and at n = 4 the diagonal Clifford localiser L5 (Γ1 , . . . , Γ5 ) achieves sig(L5 ) = +6.
Proof. Proof of (a). Since dimR spanR {A1 , . . . , Ad } < d, there exists a unit vector u =
P
(u1 , . . . , ud ) ∈ S d−1 ⊂ Rd such that dj=1 uj Aj = 0. Define the Hermitian unitary matrix
P
P
Γu := dj=1 uj Γj ∈ Herms (which satisfies Γ2u = dj=1 u2j Is = Is ). Using {Γu , Γk } = 2uk Is , we
compute
(In ⊗ Γu ) Ld + Ld (In ⊗ Γu ) =

d
X

Ak ⊗ {Γu , Γk } = 2

k=1

d
X

!

uk Ak

⊗ Is = 0.

k=1

Hence (In ⊗ Γu )Ld (In ⊗ Γu ) = −Ld , so spec(Ld ) = − spec(Ld ) and sig(Ld ) = 0. Because
dimR Hermn = n2 (resp. n(n+1)
for real symmetric matrices, n2 − 1 for traceless Hermitian
2
matrices), the stated dimension inequalities follow immediately.
(1)
(s/2)
Proof of (b). Choose an orthonormal basis {e+ , . . . , e+ } of the +1-eigenspace of Γd in Cs ,
(b)
(b)
and set e− := Γ1 e+ for b = 1, . . . , s/2. Because Γ1 is unitary and anticommutes with Γd , the
(1)
(s/2)
vectors {e− , . . . , e− } form an orthonormal basis of the −1-eigenspace of Γd . Moreover, every
(b)
(b)
(b)
(b)
Γj (1 ≤ j ≤ d − 1) anticommutes with Γd , so ⟨e± , Γj e± ⟩ = 0 for j < d, while ⟨e+ , Γd e+ ⟩ = +1
(b)
(b)
and ⟨e− , Γd e− ⟩ = −1.
Let V− ⊂ Cn ⊗ Cs be the m-dimensional negative eigenspace of Ld (m := n− (Ld )). For each
b ∈ {1, . . . , s/2}, define
Sb :=

n

(b)

(b)

o

v ∈ Cn : v ⊗ e+ ⊥ V− and v ⊗ e− ⊥ V− ,
(b)

(b)

so dim Sb ≥ max(0, n−2m). For any v ∈ Sb , both w+ := v⊗e+ and w− := v⊗e− lie in V−⊥ (where
Ld |V ⊥ ⪰ 0) and satisfy ⟨w+ , Ld w+ ⟩ = ⟨v, Ad v⟩ ≥ 0 and ⟨w− , Ld w− ⟩ = −⟨v, Ad v⟩ ≥ 0, forcing
−

(b)

(b)

w+ , w− ∈ ker(Ld ) exactly as in Theorem 2.1. Because the s/2 subspaces Hb := Cn ⊗span{e+ , e− }
are pairwise orthogonal,
n0 (Ld ) ≥

s/2
X

2 dim Sb ≥ s max(0, n − 2m).

b=1

10


Using n+ (Ld ) + m + n0 (Ld ) = sn gives sig(Ld ) = sn − 2m − n0 (Ld ) ≤ min(sn − 2m, 2(s − 1)m) ≤
2⌊(s − 1)n/2⌋ for every integer m ≥ 0 (machine-checked in Lean 4 as clifford_general_s_
capacity_bound).
Proof of (c). The vanishing for n ≤ 2 follows from 22 = 4 < 5. At n = 3, consider the explicit
small-integer Gaussian-integer quintuple A1 , . . . , A5 ∈ Herm3 (Z[i]):

2
0
3+i
−2
−2 + 2i ,
A2 =  0
3 − i −2 − 2i
0


−2
1 − 4i 1
0
−i ,
A4 = 1 + 4i
1
i
2




−1
−1 − i −2i
2
1 + 4i ,
A1 = −1 + i
2i
1 − 4i
−1


−3
−2 + 2i
i
1
−3 + i ,
A3 = −2 − 2i
−i
−3 − i
2


0
−3 − i 1 + 2i
1
2 .
A5 = −3 + i
1 − 2i
2
0



In the standard Cl5 representation Γ1 = σx ⊗ I2 , Γ2 = σy ⊗ I2 , Γ3 = σz ⊗ σx , Γ4 = σz ⊗ σy ,
P
Γ5 = σz ⊗ σz , the 12 × 12 Hermitian matrix L5 = 5j=1 Aj ⊗ Γj has a 24 × 24 real symmetric
embedding Areal admitting an exact rational unimodular congruence P T Areal P = D (det P = ±1)
with 16 strictly positive and 8 strictly negative diagonal entries (verified with zero floating-point
arithmetic in scripts/verify_clifford_odd_localiser.py), certifying (n+ , n0 , n− ) = (8, 0, 4)
and sig(L5 ) = +4. The n = 4 value sig = +6 is a special case of Theorem 6.1 below.

6

Exact All-Dimension Spectrum and Single-Sphere Collapse of
LCl
λ

For d = 3, it is well known that the Pauli triple (σx , σy , σz ) has exact Clifford spectrum equal
to the unit 2-sphere S 2 . We prove that this single-sphere collapse holds in every odd dimension
V
d = 2r + 1, governed by the Hodge star involution on the exterior algebra ∗ C2r and producing
the exact central binomial signature 2r
r .
Theorem 6.1 (Exact All-Dimension Spectrum, Central-Binomial Signature, and Single-Sphere
Collapse). Let d = 2r + 1 ≥ 3 (r ≥ 1, s = 2r ), and consider the diagonal Clifford spectral localiser
LCl
λ :=

2r+1
X

(Γj − λj Is ) ⊗ Γj ∈ Herm4r

(λ ∈ R2r+1 ).

j=1

(a) Exact Closed-Form Spectrum: For every λ ∈ R2r+1 , the complete 4r -element spectrum
of LCl
λ (with multiplicities as exponents) is
spec LCl
λ


=

2r−1
2r−1
(1 − ∥λ∥2 )( r−1 ) , (1 + ∥λ∥2 )( r−1 )

n

o

∪

r n
[

(−1)m ±

4m2 + ∥λ∥22 (r−m) .

q


m=1

In particular, at the origin λ = 0, the eigenvalues are (2r + 1) − 2k with multiplicity
for 0 ≤ k ≤ 2r + 1 satisfying k ≡ r (mod 2).
(b) Exact Closed-Form Determinant and Single-Sphere Collapse:
det LCl
λ


r 
 2r−1 Y

= ∥λ∥22 − 1 ( r−1 )

( 2r )

∥λ∥22 + 4m2 − 1

r−m

.

2r

o

(15)

2r+1
k

(16)

m=1

Consequently, the exact real Clifford spectrum ΛCl (Γ1 , . . . , Γ2r+1 ) collapses completely onto
the single unit sphere S 2r = {λ ∈ R2r+1 : ∥λ∥2 = 1} with uniform kernel dimension
11


2r−1
1 2r
r−1 = 2 r , and

sig LCl
λ


2r

+ r ,


=

∥λ∥2 < 1,
∥λ∥2 = 1,
∥λ∥2 > 1.


+ 2r−1
,
r−1


0,

(17)

Proof. First, observe SO(2r + 1)-invariance: for any R ∈ SO(2r + 1), there exists UR ∈ Spin(2r +
P
Pd
Cl
1) ⊂ U(s) satisfying UR Γj UR∗ = dl=1 Rjl Γl . Conjugating LCl
j=1 Γj ⊗Γj
λ by UR ⊗UR leaves L0 =
Pd
Pd
T
∗
T
Cl
invariant and rotates λ 7→ R λ (since j=1 λj UR Γj UR = l=1 (R λ)l Γl ). Thus spec(Lλ ) depends
only on ρ := ∥λ∥2 ≥ 0, and choosing R ∈ SO(2r + 1) with RT λ = (0, . . . , 0, ρ) reduces to
Cl
LCl
λ = L0 − ρ(Is ⊗ Γd ).
Because {ΓTj } and {(−1)r Γj } are both irreducible Hermitian representations of Cl2r+1 with
Q
r
r(2r+1) i−r (Γ · · · Γ ) = (−1)r I —indeed,
the same chirality invariant i−r 2r+1
1
s
d
j=1 ((−1) Γj ) = (−1)
(Γ1 · · · Γd )T = ΓTd · · · ΓT1 = (−1)d(d−1)/2 ΓT1 · · · ΓTd = (−1)r(2r+1) ΓT1 · · · ΓTd = (−1)r ΓT1 · · · ΓTd , matching the chirality of {(−1)r Γj }—there exists a unitary charge-conjugation matrix C ∈ U(s) such
that
C ΓTj C ∗ = (−1)r Γj
(j = 1, . . . , 2r + 1).
(18)
∼

Using the vectorization isometry vec : Ms (C) −
→ Cs ⊗ Cs (under which (A ⊗ B) vec(X) =
T
∗
vec(AXB )), right-multiplication by C transports LCl
0 − ρ(Is ⊗ Γd ) to the linear superoperator
Lρ on Ms (C) defined by
Lρ (X) := (−1)

r

d
X

Γj XΓj − (−1)r ρ XΓd .

j=1

Now recall that the products ΓI := Γi1 · · · Γik over subsets I = {i1 < · · · < ik } ⊂ {1, . . . , 2r}
P
2r
r
(excluding index d = 2r + 1) form an orthogonal basis of Ms (C) of size 2r
k=0 k = 4 (since
i−r Γ1 · · · Γ2r Γd = Is expresses every product containing Γd as a scalar multiple of a complementary
product without Γd ). Let us compute the action of both terms of Lρ on ΓI (|I| = k ∈ {0, . . . , 2r}):
1. Action of L0 : For j ∈ I (k choices), Γj ΓI Γj = (−1)k−1 ΓI ; for j ∈ {1, . . . , d} \ I
(d − k choices), Γj ΓI Γj = (−1)k ΓI . Summing over j = 1, . . . , d (verified in Lean 4 as
clifford_exterior_casimir_eigenvalue) gives
L0 (ΓI ) = (−1)r+k (d − 2k) ΓI = (−1)r+k 2(r − k) + 1 ΓI .

(19)


Note that for k = r, L0 (ΓI ) = +1 · ΓI .
2. Action of right-multiplication by (−1)r Γd : From the chirality normalization i−r Γ1 · · · Γ2r Γd =
Is and (Γ1 · · · Γ2r )2 = (−1)r(2r−1) Is = (−1)r Is , multiplying on the left by (−1)r ir Γ1 · · · Γ2r
gives Γd = (−1)r ir Γ1 · · · Γ2r . Hence multiplying ΓI on the right by (−1)r Γd maps ΓI to
a unimodular multiple ηI ΓI c (|ηI | = 1) of the complementary basis element ΓI c (I c :=
{1, . . . , 2r} \ I, of size |I c | = 2r − k), and squares to ((−1)r Γd )2 = Is .
Thus Lρ decomposes orthogonally
into:

V
• Central degree k = r ( 2r
forms):
On r C2r , L0 = +I, while right-multiplication by
r
(−1)r Γd is a traceless Hermitian involution (pairing I ↔ I c with I ̸= I c since 2r is even and
V
2r−1
2r−1
r ≥ 1), splitting r C2r into 12 2r
r = r−1 eigenvalues +1 and r−1 eigenvalues −1. Hence

Vr 2r
Lρ acts on
C with exact eigenvalues (1 − ρ) and (1 + ρ), each of multiplicity 2r−1
r−1 !
• Complementary
degree pairs {k, 2r − k} with k = r − m (m = 1, . . . , r): For each of the
2r 
subsets
I
⊂
{1,
. . . , 2r} of size r − m, the 2-dimensional subspace span{ΓI , ηI ΓI c } is
r−m
Lρ -invariant. By (19), the two L0 -eigenvalues are (−1)m (2m+1) (on ΓI ) and (−1)m (−2m+1)
(on ΓI c , since r + (r + m) ≡ m (mod 2)), while (−1)r Γd acts as the Pauli swap ( 01 10 ). Thus
the 2 × 2 block of Lρ is
!

(−1)m (2m + 1)
−ρ
−ρ
(−1)m (1 − 2m)

!

(−1)m 2m
−ρ
= (−1) I2 +
,
−ρ
−(−1)m 2m
m

12


whose exact eigenvalues are (−1)m ± 4m2 + ρ2 and whose determinant is 1 − (4m2 + ρ2 ) =
−(ρ2 + 4m2 − 1)!

This proves (15). At ρ = 0, collecting eigenvalues across k = r (+1, mult 2r
) and m = 1, . . . , r
r
2r 
2r
2r+1
gives (2r + 1) − 2j with multiplicity j−1 + j = j for all j ≡ r (mod 2)!

Multiplying the block determinants over the 2r−1
+ ρ) = −(ρ2 − 1) and the
r−1 pairs (1 − ρ)(1 P
r
2r−1
2r

Pr
2r−1
2r
blocks −(ρ2 + 4m2 − 1) gives a total sign factor (−1)( r−1 )+ m=1 (r−m) = (−1)2
=
p

m=1 r−m

2r−1 is even for every r ≥ 1), establishing (16). Finally, for every m ≥ 1 and every
+1 (since
p2
ρ ≥ 0, 4m2 + ρ2 ≥ 2m ≥ 2 > 1, so each m ≥ 1 pair contributes exactly one positive
and
2r−1
Cl
one negative eigenvalue (net signature 0). Thus sig(Lλ ) comes exclusively from the r−1 pairs

2r
2r−1
{1 − ρ, 1 + ρ}, yielding 2 2r−1
r−1 = r for ρ < 1, + r−1 for ρ = 1, and 0 for ρ > 1 (Pascal
identities machine-checked for all r ≥ 1 in Lean 4).

7

Formal Verification and Reproducibility Scope

We separate explicitly what is formally verified in the Lean 4.36.0 kernel from what is verified by
exact symbolic computation and analytic proof:
1. Standalone Lean 4.36.0 Kernel Suite: Files lean/CliffordOddLocaliser.lean and
lean/AuditAxioms.lean compile via lean -DwarningAsError=true with zero Mathlib dependencies, zero sorry, zero floating-point arithmetic, and exclusively standard core axioms
(propext, Classical.choice, Quot.sound) across all 24 exported theorems (100% audited in
AuditAxioms.lean). To maintain an honest scope boundary, we distinguish the two categories
of Lean 4 theorems:
• Unconditional finite-matrix and inductive combinatorial certificates (19 theorems): exact
4×4 Pauli localiser Hermiticity, minimal polynomial (L0 −I)(L0 +3I) = 0, and power traces
(0, 12, −24); exact 6 × 6 Pythagorean extremal witness 2L1 (symmetry, minimal polynomial
(M − 5I)(M − I)(M + 4I) = 0, traces (0, 60, 0, 1140)) and simultaneous commutatornorm saturation; exact 16 × 16 d = 5 diagonal Clifford localiser (entrywise equality to
P5
j=1 Γj ⊗ Γj , Hermiticity, minimal polynomial (L0 − 5I)(L0 − I)(L0 + 3I) = 0, traces
(0, 80, 0), and 3 mutually orthogonal unit-sphere kernel vectors); strict even-n capacity
deficit and all-m geometric staircase negativity inequalities; exact all-(d, k) exterior-form

Casimir eigenvalue identity; and inductive all-r binomial/Pascal theorems ( nk = 0 for


n
2r−1
k > n, nn = 1, n−k
= nk , even/odd Pascal sums, 2r
r = 2 r−1 , and all-r Pascal
signature cancellation).
• Conditional integer and algebraic bridge lemmas (5 theorems): clifford_d3_capacity_
bound, clifford_general_s_capacity_bound, weyl_odd_localiser_inertia_bound,
hadamard_block_conjugation, and odd_localiser_commutator_frobenius_bound,
which machine-check the exact integer counting and algebraic reductions taking the
analytic spectral-theory premises (Sylvester inertia, Weyl’s inequality, Cauchy interlacing,
perturbation theory, and Spin(2r + 1) vectorization proved in Sections 2–6) as typed
hypotheses.
2. AST-Audited Zero-Float SymPy Suite: The files scripts/verify_clifford_odd_
localiser.py and tests/test_clifford_odd_localiser.py pass static AST audit (ZERO_
FLOAT_AST_CLEAN) and 6/6 pytest checks, verifying: Pauli (n = 1, . . . , 6 direct sums), spin-0
(n = 1, sig = 0), and spin-1 (n = 3) d = 3 spectra; full symbolic n = 2 even characteristic
polynomial of Lκ (X, U ) over Herm2 × SU(2); exact unimodular Sylvester-congruence signatures 2⌊(n − 1)/2⌋ for geometric staircases (n = 2, . . . , 7), symbolic condition-number 1 + ε
transition, and symbolic Case 2 boundary perturbation derivative +2∥u∥4 ; symbolic Hadamard
conjugation, full symbolic 3 × 3 extremal saturation family, and both k = 1 (n = 3) and k = 2
(n = 6) Pythagorean witnesses; symbolic 20-parameter d = 5, n = 2 chiral anticommutation
and exact unimodular Sylvester congruence for the explicit d = 5, n = 3 sig = +4 witness; and
exact d = 3 (full 3-variable symbolic), d = 5 (radial symbolic + 5D non-axis rational), and
13


d = 7 (64 × 64 minimal polynomial, Vandermonde multiplicities, 10-dim unit-sphere kernel,
and exact r = 2 determinant) certificates.

8

Open Problems for Future Research

Open Problem 8.1 (Exact higher-dimensional Clifford capacity Σ2r+1 (n) for r ≥ 2). Theorem 2.1
determines Σ3 (n) = 2⌊n/2⌋ for all n ≥ 1, while Theorem 5.1 gives Σ5 (1) = Σ5 (2) = 0, 4 ≤ Σ5 (3) ≤
8, and 6 ≤ Σ5 (4) ≤ 12. What is the exact value of Σ5 (n) for all n ≥ 3 (in particular, is Σ5 (3) = 4
2r
r
and Σ5 (4) = 6, matching the diagonal Clifford localiser LCl
5 )? More generally, does Σ2r+1 (2 ) = r
hold for every r ≥ 1?
Open Problem 8.2 (Sharp commutator–gap uncertainty laws for 3-matrix and 5-matrix Clifford
localisers). Theorem 4.1 establishes exact sharp operator, nuclear, and Frobenius commutator–gap
inequalities for the odd spectral localiser Lκ (X, U ). For the unrestricted 3-matrix Clifford localiser
L(A1 , A2 , A3 ) with curvature operator K := L2 − (A21 + A22 + A23 ) ⊗ I2 , spin-j fuzzy spheres satisfy
∥K∥1 /(µ0 ∥L∥op ) = 4 for every j ∈ 12 Z≥1 and ∥K∥1 /µ20 = 4(j + 1)/j → 4+ . What is the exact
universal lower bound on ∥K∥1 /(|ν|µ20 ) over all (A1 , A2 , A3 ) ∈ Herm3n with |ν| ≥ 1?
Open Problem 8.3 (Exact spectral gap threshold for simultaneous saturation in odd n ̸= 3k).
Theorem 4.1(c) proves simultaneous exact saturation of (11)–(13) whenever n = 3k and µ0 ∈
(0, κ/2]. For fixed n and k ≤ ⌊(n − 1)/2⌋, what is the exact maximum achievable localiser spectral
gap µ0 at which ∥[X, U ]∥1 = 4k(κ + µ0 ) can be attained, and is the optimal constant in (12)
strictly larger than 4k(κ + µ0 ) when µ0 > κ/2?
Acknowledgments and AI Disclosure. This work was conducted within the AIRR.SCIENCE
autonomous research framework. Exploratory computation, proof drafting, Lean 4 formalization,
and exact verification scripts were developed with the assistance of Google Antigravity, with every
formal identity machine-checked independently by the Lean 4.36.0 kernel and zero-float SymPy
test suite.

References
[1] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, New York, 1997.
[2] A. Cerjan and T. A. Loring, Local invariants identify topology in metals and gapless systems, Phys.
Rev. B 106 (2022), no. 6, 064109.
[3] R. Exel and T. A. Loring, Invariants of almost commuting unitaries, J. Funct. Anal. 95 (1991), no. 2,
364–376.
[4] M. B. Hastings and T. A. Loring, Almost commuting matrices, localized Wannier functions, and the
quantum Hall effect, J. Math. Phys. 51 (2010), no. 1, 015214.
[5] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press, Cambridge,
2013.
[6] Y. Li and B. Mesland, The odd spectral localiser via asymptotic morphisms and quasi-projections,
arXiv:2506.17143, 2025.
[7] H. Lin, Almost commuting selfadjoint matrices and applications, in: Operator Algebras and Their
Applications, Fields Inst. Commun. 13, Amer. Math. Soc., Providence, RI, 1997, pp. 193–233.
[8] T. A. Loring, K-theory and pseudospectra for topological insulators, Ann. Physics 356 (2015), 383–416.
[9] T. A. Loring and H. Schulz-Baldes, Finite volume calculation of K-theory invariants, New York J.
Math. 23 (2017), 1111–1140.
[10] T. A. Loring and H. Schulz-Baldes, The spectral localizer for even index pairings, J. Noncommut.
Geom. 14 (2020), no. 1, 1–23.
[11] K. van den Dungen, A KK-theoretic note on the spectral localiser, arXiv:2602.20961, 2026.

14


[12] D. Voiculescu, Asymptotically commuting finite rank unitary operators without commuting approximants,
Acta Sci. Math. (Szeged) 45 (1983), 429–431.
[13] H. Weyl, Das asymptotische Verteilungsgesetz der Eigenwerte linearer partieller Differentialgleichungen,
Math. Ann. 71 (1912), 441–479.

15
