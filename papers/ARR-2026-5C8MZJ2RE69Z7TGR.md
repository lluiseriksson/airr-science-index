# Laplace-Hafnian Duality, Exponential Permanent-on-Top Blowup, Point-Stabilizer Breakdown at Order Eight, and All-Order Survival of Lavi's Quadratic Permanent Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/](https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/ARR-2026-5C8MZJ2RE69Z7TGR-v1.pdf](https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/ARR-2026-5C8MZJ2RE69Z7TGR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5C8MZJ2RE69Z7TGR` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra
- **Keywords:** permanents, immanants, Lieb permanental dominance conjecture, Lavi quadratic permanent inequality, permanent-on-top conjecture, hafnian, Schur-Weyl duality, Funk-Hecke theorem, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.54/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265c8mzj2re69z7tgr.v1](https://n2t.net/ark:/77985/a1arr20265c8mzj2re69z7tgr.v1)

## How to Cite

> Lluis Eriksson (2026). Laplace-Hafnian Duality, Exponential Permanent-on-Top Blowup, Point-Stabilizer Breakdown at Order Eight, and All-Order Survival of Lavi's Quadratic Permanent Inequality. AIRR.SCIENCE, ARR-2026-5C8MZJ2RE69Z7TGR (v1). https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/

```bibtex
@article{arr_2026_5c8mzj2re69z7tgr,
  author  = {Lluis Eriksson},
  title   = {{Laplace-Hafnian Duality, Exponential Permanent-on-Top Blowup, Point-Stabilizer Breakdown at Order Eight, and All-Order Survival of Lavi's Quadratic Permanent Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5C8MZJ2RE69Z7TGR (v1)},
  url     = {https://airr.science/papers/ARR-2026-5C8MZJ2RE69Z7TGR/},
}
```

## Abstract

Lavi (December 2026) formulated a generalized quadratic conjecture for permanents of complex Hermitian positive semidefinite (PSD) matrices A, B of order n: for every subgroup H <= S_n and irreducible character chi of H, det(A) det(B) <= C_{H,chi}(A, B) <= per(A) per(B), unifying Lieb's permanental-dominance conjecture, Chollet's inequality, and Lavi's full-group quadratic conjecture, and proved the upper bound through order n <= 5. We establish five interlocking results advancing this problem to order n >= 6 and arbitrary order n. (1) Exact Laplace-Hafnian Operator Decomposition: for every complex rank-2 PSD matrix A = V^* V and every two-row partition lambda = (n-r, r), the nonzero spectrum of rho_lambda(T_A) equals that of the (n-2r+1) x (n-2r+1) operator M_{n,r}(V) = r! sum_{|S|=2r} haf(D[S]) |Phi_{S^c}><Phi_{S^c}|, where D_{ij} = |det(v_i, v_j)|^2; in particular, for n = 2m and lambda = (m, m), rho_{(m,m)}(T_A) has rank at most 1 with unique nonzero eigenvalue Imm_{(m,m)}(A) = m! haf(D) and C_{S_{2m},(m,m)}(A) = Imm_{(m,m)}(A)^2 / C_m. (2) Sharp Bloch-Gaussian Bound and Exponential POT Blowup: for unit spinors with Bloch second-moment eigenvalues alpha_1 >= alpha_2 >= alpha_3 >= 0, haf(D) <= m! P_m(alpha) <= m! Q_m(alpha_1) <= m!, sharp at antipodal poles. On k-fold regular octahedra (n = 6k, rank 2), Imm_{(3k,3k)}(A_k) / per(A_k) = Theta((27/8)^k) = Theta((3/2)^{n/2}) grows exponentially (exact 7/5 at n=6, 10/3 at n=12, and 311/66 for the regular icosahedron at n=12), contrasting sharply with real rank-2 PSD matrices where POT holds in every order. (3) Unconditional All-Order Survival of Lavi's Inequality: coupling the Bloch-Gaussian bound with an equatorial Funk-Hecke / Donsker-Varadhan lower bound on the Bombieri permanent (l=2 eigenvalue I_2 = -1/6, relative entropy H(rho_1) = ln 6 - 5/3), we prove C_{S_{2m},(m,m)}(A) <= per(A)^2 for all m >= 1 and all complex rank-2 PSD matrices A, plus fixed-excess extensions to lambda = (m+1, m) for all m >= 5 (n >= 11) and lambda = (m+2, m) for all m >= 8 (n >= 18). (4) Exact Order-8 Gaussian-Integer Standard-Rep / Point-Stabilizer POT Breakdown: an explicit rank-2 witness V in Z[i]^{2x8}, w in Z[i]^8 (sum w_j = 0, ||w||^2 = 202) satisfies w^* P(A) w = 73546265983500000 > 73439831646000000 = per(A) ||w||^2, proving at order n=8 (rank 2), and by padding A + I_{n-8} at every order n >= 8 (rank n-6), that operator-norm POT on P(A) and V_{(n-1,1)} fails permanently, while C_{S_8,(7,1)}/per^2 approx 0.1869 and max_{j=1..8} C_{K_j,1}/per^2 approx 0.3940 survive comfortably. (5) Exotic PGL_2(5) <= S_6 Multiplicity-Free Reduction: C_{PGL_2(5),sgn}(A) = (1/6) det(A)^2 + (1/30)(6 L_{PGL_2(5),sgn}(A) - det(A))^2 identically on H_6^+(C), sharpening Lieb's bound to L <= sqrt(5/6) per on singular matrices. All discrete, inductive, 24-interval bracketing, and Gaussian-integer cores are machine-checked in pure Init-only Lean 4.36.0 (25 audited theorems, 0 sorry, 0 Classical.choice, 0 warnings) and independently verified by an AST-audited zero-float exact-Q Python verifier (C01-C16, AST=(0,0,0,0)) with 60 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-5C8MZJ2RE69Z7TGR v1 [Combinatorics] 13 Dec 2026

Laplace–Hafnian Duality, Exponential
Permanent-on-Top Blowup, Point-Stabilizer
Breakdown at Order Eight, and All-Order Survival of
Lavi’s Quadratic Permanent Inequality
Lluís Eriksson∗
December 13, 2026

Abstract
Lavi recently formulated a generalized quadratic conjecture for permanents of complex
Hermitian positive semidefinite (PSD) matrices A, B ∈ H+
n (C): for every subgroup H ≤ Sn
and irreducible character χ ∈ Irr(H),
det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B),
unifying Lieb’s permanental-dominance conjecture, Chollet’s inequality, and Lavi’s full-group
quadratic conjecture, and proved the upper bound through order n ≤ 5. We establish five
interlocking results advancing this problem to order n ≥ 6 and arbitrary order n:
1. Exact Laplace–Hafnian Operator Decomposition (Theorem 2.1): For every complex rank2 PSD matrix A = V ∗ V ∈ H+
n (C) and every two-row partition λ = (n − r, r) (0 ≤ r ≤
⌊n/2⌋), the nonzero spectrum
of ρλ (TA ) equals that of the (n − 2r + 1) × (n − 2r + 1) opP
erator Mn,r (V ) = r! |S|=2r haf(D[S]) |ΦS c ⟩⟨ΦS c |, where Dij = | det(vi , vj )|2 . In particular, for n = 2m and λ = (m, m), ρ(m,m) (TA ) has rank at most 1 with unique nonzero
eigenvalue Imm(m,m) (A) = m! haf(D) and CS2m ,(m,m) (A) = Imm(m,m) (A)2 /Cm .
2. Sharp Bloch–Gaussian Bound and Exponential POT Blowup (Theorem 3.1): For
unit vectors with Bloch second-moment eigenvalues α1 ≥ α2 ≥ α3 ≥ 0, haf(D) ≤
m! Pm (α1 , α2 , α3 ) ≤ m! Qm (α1 ) ≤ m!, sharp at antipodal poles. On
 k-fold regular
octahedra (n = 6k, rank 2), Imm(3k,3k) (Ak )/ per(Ak ) = Θ (27/8)k = Θ (3/2)n/2
grows exponentially (exact values 7/5 at n = 6, 10/3 at n = 12, and 311/66 for the
regular icosahedron at n = 12), sharply contrasting with real rank-2 matrices where
Permanent-on-Top (POT) holds in every order.
3. Unconditional All-Order Survival of Lavi’s Inequality (Theorem 4.2): Coupling the
Bloch–Gaussian bound with an equatorial Funk–Hecke / Donsker–Varadhan lower
bound on the Bombieri permanent (ℓ = 2 eigenvalue I2 = −1/6, relative entropy
H(ρ1 ) = ln 6 − 5/3), we prove CS2m ,(m,m) (A) ≤ per(A)2 for all m ≥ 1 and all complex
rank-2 PSD matrices A, plus fixed-excess extensions to λ = (m + 1, m) for all m ≥ 5
(n ≥ 11) and λ = (m + 2, m) for all m ≥ 8 (n ≥ 18).
4. Exact Order-8 Gaussian-Integer Standard-Rep / Point-Stabilizer POT Breakdown
P
(Theorem 5.1): An explicit rank-2 witness V ∈ Z[i]2×8 and vector w ∈ Z[i]8 ( wj = 0,
∥w∥2 = 202) satisfy w∗ P (A)w = 73,546,265,983,500,000 > 73,439,831,646,000,000 =
per(A)∥w∥2 , proving at order n = 8 (rank 2), and by padding A ⊕ In−8 at every order
n ≥ 8 (rank n − 6), that operator-norm POT on the point-stabilizer coset operator
P (A) = π(A)|ℓ2 (Sn /Sn−1 ) and the standard representation V(n−1,1) fails permanently,
while CS8 ,(7,1) / per2 ≈ 0.1869 and maxj=1..8 CKj ,1 / per2 ≈ 0.3940 survive comfortably.
∗
Independent Researcher, AIRR.SCIENCE (editor@airr.science). AI-assisted research and formalization
disclosure: portions of the algebraic exploration, exact-Q certificate engineering, Lean 4 formalization, and
manuscript drafting were developed with Google Antigravity; the author audited all proofs, certificates, and
formal artifacts and takes full responsibility for the contents.

1


5. Exotic PGL2 (5) ≤ S6 Multiplicity-Free Reduction (Theorem 6.1): For the transpositionfree index-6 subgroup PGL2 (5) ∼
= S5 ≤ S6 , the identity CPGL2 (5),sgn (A) = 16 det(A)2 +
1
(A) − det(A))2 holds identically on H+
6 (C), sharpening Lieb’s bound
30 (6LPGL2 (5),sgnp
L ≤ per to L ≤ 5/6 per on singular matrices.
Every discrete, inductive, polynomial-bracketing, and Gaussian-integer core is machinechecked in pure Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, 0 native_decide,
0 warnings) and independently reproduced by an AST-audited zero-float exact-Q Python
verifier (C01–C16) with 60 adversarial unit tests.

1

Introduction

Let H+
n (C) denote the cone of n × n complex Hermitian positiveQsemidefinite (PSD) matrices.
For A = (Aij ) ∈ H+
a permutation σ ∈ Sn , write Aσ = ni=1 Ai,σ(i) , so that per(A) =
n (C) and
P
P
σ∈Sn Aσ and det(A) =
σ∈Sn sgn(σ)Aσ . Given an embedded subgroup H ≤ Sn and an
irreducible complex character χ ∈ Irr(H), the normalized generalized matrix function (immanant
when H = Sn ) is
LH,χ (A) =

1 X
χ(h) Ah
χ(1) h∈H

(and Immλ (A) =

X

χλ (σ)Aσ = fλ LSn ,χλ (A)),

σ∈Sn

where fλ = χλ (1) is the dimension of the Specht module Vλ . Lieb’s 1966 permanental-dominance
conjecture [7] asks whether LH,χ (A) ≤ per(A) for all A ∈ H+
n (C), H ≤ Sn , and χ ∈ Irr(H)
(with Schur’s determinant lower bound det(A) ≤ LH,χ (A) established in [13]). Despite recent
major progress on Lieb’s conjecture for all subgroups of S5 and S6 [11, 12, 18] and for fullgroup immanants of all sufficiently large orders [4], as well as complete proofs of Chollet’s
Hadamard-product conjecture per(A ◦ B) ≤ per(A) per(B) [2, 9, 19], the general conjecture
remains open.
In December 2026, Yair Lavi [6] introduced a unified two-matrix quadratic conjecture generalizing Lieb’s conjecture, Chollet’s inequality, and his earlier full-group quadratic conjecture [5]:
Conjecture 1.1 (Lavi’s Generalized Quadratic Inequality [6]). For every n ≥ 1, every pair
A, B ∈ H+
n (C), every subgroup H ≤ Sn , and every χ ∈ Irr(H), define
CH,χ (A, B) :=

1 X X
χ(u) χ(v) Aσ Buσ−1 v .
|H| σ∈S u,v∈H

(1)

n

Then

det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B).

(2)

In the group algebra C[Sn ] equipped with the convolution element TA = σ∈Sn Aσ σ (which
acts as a PSD operator π(A) on ℓ2 (Sn ) via Schur’s theorem) and the central minimal idempotent
P
eH,χ = χ(1)
h∈H χ(h)h, Lavi [6] proved the lower bound in every order, proved that the mixed
|H|
upper bound is equivalent to its self-form B = A,
P

CH,χ (A) := CH,χ (A, A) =

∥eH,χ TA eH,χ ∥22
≤ per(A)2 ,
τ (eH,χ )

(3)

where τ ( cσ σ) = cid , and established the upper bound for all n ≤ 5 using the order-four
Permanent-on-Top (POT) theorem [5, 8], the full-group order-five quadratic theorem [5], a pointstabilizer operator-norm estimate (Proposition 3.3 of [6]), and eleven exact polynomial-square
certificates. When H = Sn and χ = χλ , Plancherel’s formula gives
P

CSn ,λ (A) =


1
Tr ρλ (TA )2 ,
fλ

2

(4)


revealing the exact structural relationship between three hierarchies of permanent inequalities:
∥ρλ (TA )∥op ≤ per(A) =⇒
|

{z

}

Permanent-on-Top (POT)


1
1
Tr ρλ (TA )2 ≤ per(A)2 =⇒
Tr ρλ (TA ) ≤ per(A) .
fλ
fλ
|

{z

}

Lavi quadratic CSn ,λ (A)≤per(A)2

|

{z

Lieb LSn ,λ (A)≤per(A)

(5)

}

Because POT is false in general—first disproved by Shchesnovich [14] and Tran [16] at order 5—a
central question beyond n = 5 is how catastrophically POT fails at higher orders and whether
the quadratic Hilbert–Schmidt averaging 1/fλ in Lavi’s conjecture truly rescues the upper bound
where operator-norm mechanisms break down.

1.1

Summary of Contributions and Epistemic Scope

This paper answers both sides of that question for complex rank-2 PSD matrices across all
orders n ≥ 1 and analyzes the boundary at n = 6 and n = 8. Our results are structured in five
theorems:
• Theorem 2.1 (Section 2): Exact Laplace–Hafnian spectral decomposition of ρ(n−r,r) (TA )
for all complex rank-2 A ∈ H+
n (C) and all 0 ≤ r ≤ ⌊n/2⌋.
• Theorem 3.1 (Section 3): Globally sharp Bloch–Gaussian upper bound haf(D) ≤
m! Pm (α1 , α2 , α3 ) ≤ m! Qm (α1 ) ≤ m!, paired with an explicit k-fold regular
octahedron

family (n = 6k, rank 2) exhibiting exponential POT blowup Θ (3/2)n/2 while Lavi’s ratio
decays exponentially to 0.
• Theorem 4.2 (Section 4): Unconditional proof of CS2m ,(m,m) (A) ≤ per(A)2 for all m ≥ 1
and every complex rank-2 PSD matrix A, plus fixed-excess extensions to λ = (m + 1, m)
(m ≥ 5, n ≥ 11) and λ = (m+2, m) (m ≥ 8, n ≥ 18), powered by a coupled Bloch–Gaussian
and equatorial Funk–Hecke lower bound.
• Theorem 5.1 (Section 5): Explicit Gaussian-integer rank-2 witness (V, w) at order n = 8
breaking operator-norm POT on the point-stabilizer coset operator P (A) = π(A)|ℓ2 (Sn /Sn−1 )
and the standard representation V(n−1,1) for every n ≥ 8 (via A ⊕ In−8 , rank n − 6), while
CS8 ,(7,1) and all eight conjugate point-stabilizer functionals CKj ,1 survive with wide margin.
• Theorem 6.1 (Section 6): Exact multiplicity-free reduction for the exotic index-6
1
subgroup PGL2 (5) ≤ S6 showing CPGL2 (5),sgn (A) = 16 det(A)2 + 30
(6LPGL2 (5),sgn (A) −
2
det(A)) , paired with a full 56-subgroup / 317-irrep numerical stress audit at n = 6.
To maintain complete transparency between machine-checked formal proofs, exact rational
certificates, analytic proofs, and empirical sweeps, Table 1 maps every claim to its exact
verification layer.

2

Exact Laplace–Hafnian Operator Decomposition

2×n has columns
Let A = V ∗ V ∈ H+
n (C) have rank(A) ≤ 2, where V = [v1 , . . . , vn ] ∈ C
vj = (aj , bj )T ∈ C2 . Define the n×n nonnegative symmetric matrix of squared 2×2 determinants

Dij := | det(vi , vj )|2 = |ai bj − bi aj |2

(1 ≤ i, j ≤ n),

(6)

so Dii = 0 and Dij = Dji ≥ 0. For any even-cardinality subset S ⊆ [n] with |S| = 2r, the
hafnian of the principal submatrix D[S] is
haf(D[S]) :=

X

Y

M∈PM(S) {i,j}∈M

3

Dij ,

(7)


Table 1: Verification architecture and epistemic scope separating Lean 4.36.0 kernel proofs,
exact-Q AST-audited certificates (C01–C16), analytic proofs, and exploratory sweeps.
Result / Component

Lean 4.36.0 (Init-only)

Exact-Q
Cert.

Analytic / Empirical
Layer

Thm. 2.1:
Laplace–Hafnian spectral
identity
Thm. 3.1(a):
Bloch–Gaussian bound &
Schur monotonicity

—

Full analytic proof via
Schur–Weyl singlet projection
(Sec. 2)
Full analytic proof via
Wick/Isserlis + AM–GM
(Sec. 3)

Thm. 3.1(b): Octahedron
(7/5, 10/3, k-fold) &
icosahedron (311/66)
Prop. 4.1: Equatorial
Funk–Hecke permanent
lower bound

octahedron_n6_*,
twofold_*, threefold_*,
icosahedron_n12_*
—

Thm. 4.2(a): All-m
survival on λ = (m, m)

n2_per_minus_det_nonneg,
lavi_rect_m3..m9_bracket,
lavi_rect_all_m_ge_10

Thm. 4.2(b): Fixed-excess
d = 1 (m ≥ 5), d = 2
(m ≥ 8)

fixed_excess_
d1_step_all_m_ge_16,
fixed_excess_d1_base_m16,
fixed_excess_
d2_step_all_m_ge_24,
fixed_excess_d2_base_m24
order8_P_hermitian,
order8_standard_rep_*,
order8_lavi_*
pgl25_spectral_*,
pgl25_singular_*,
octahedron_pgl25_exact

C01
(n = 4, 5, 6,
exact diff = 0)
C06
(m = 1 . . . 12,
antipodal
sharpness)
C02, C03
(k = 1 . . . 12),
C04, C05
C07
(I2 = −1/6,
H(ρ1 ) rational
part)
C08 (m = 3..5),
C09 (m = 6..9),
C10 (m ≥ 10),
C15
C11 (d = 1),
C12 (d = 2)

C13 (exact Z[i]
ints + Lavi
ratios)
C14 (character
decomp. +
exact tests)

Direct A ⊕ In−8 padding
corollary for all n ≥ 8

Thm. 5.1: Order-8 Z[i]
standard-rep POT
breakdown
Thm. 6.1: Exotic
PGL2 (5) ≤ S6 reduction
+ S6 audit

—

4

Exact saddle-point
asymptotics (27/8)k (Sec. 3)
Full analytic proof via
Bombieri +
Donsker–Varadhan (Sec. 4)
Combined with Prop. 4.1,
Thm. 3.1(a), and m = 2 [5, 8]

Cauchy–Schwarz + spectral
transfer on Mn,m (V )

Exploratory 56-subgroup /
317-irrep CSR+BFGS sweep
(non-certified)


where PM(S) is the set of (2r − 1)!! perfect matchings of S (with haf(D[∅]) = 1). For any subset
T ⊆ [n] of size d, let |ΦT ⟩ ∈ Symd (C2 ) denote the symmetrized tensor product
1 X O
|ΦT ⟩ := √
vτ (k) ∈ Symd (C2 ),
d! τ ∈ST k∈T

(8)

whose squared norm in (C2 )⊗d is ⟨ΦT |ΦT ⟩ = per(A[T ]).
Theorem 2.1 (Laplace–Hafnian Operator Decomposition). Let A = V ∗ V ∈ H+
n (C) with
V ∈ C2×n , let 0 ≤ r ≤ ⌊n/2⌋, and let λ = (n − r, r) with row excess d = n − 2r. Then:
(a) ρµ (TA ) = 0 for every partition µ ⊢ n having more than two rows (ℓ(µ) > 2).
(b) The nonzero spectrum (with multiplicities) of the fλ × fλ Hermitian PSD matrix ρλ (TA )
coincides with the nonzero spectrum of the (d + 1) × (d + 1) Hermitian PSD operator on
Symd (C2 ) given by
X
Mn,r (V ) := r!
haf(D[S]) |ΦS c ⟩⟨ΦS c |.
(9)
S⊆[n]
|S|=2r

In particular, rank(ρλ (TA )) ≤ d + 1, and
Imm(n−r,r) (A) = Tr ρλ (TA ) = Tr Mn,r (V ) = r!


X

haf(D[S]) per(A[S c ]).

(10)

S⊆[n]
|S|=2r

(c) When n = 2m and λ = (m, m) (d = 0), ρ(m,m) (TA ) has rank at most 1 with unique nonzero
eigenvalue

λmax ρ(m,m) (TA ) = Imm(m,m) (A) = m! haf(D),
(11)
and Lavi’s full-group quadratic functional reduces to
Imm(m,m) (A)2
(m!)2 haf(D)2
CS2m ,(m,m) (A) =
=
,
Cm
Cm

1
2m
Cm =
.
m+1 m
!

(12)

Proof. Consider the tensor W := v1 ⊗ · · · ⊗ vn ∈ (C2 )⊗n and the unitary permutation action U (σ)(u1 ⊗ · · · ⊗ un ) = uσ−1 (1) ⊗ · · · ⊗ uσ−1 (n) . By direct expansion, ⟨W |U (σ)|W ⟩ =
Qn
2
2 ⊗n defined by F(δ ) = U (σ)W
σ
i=1 ⟨vi , vσ −1 (i) ⟩ = Aσ −1 , so the linear map F : ℓ (Sn ) → (C )
∗
satisfies (F F)σ,τ = Aτ −1 σ , which is the right-regular convolution operator and is unitarily
equivalent to π(A)T (hence isospectral to π(A) on every λ-isotypic block). Therefore π(A) and
P
FF ∗ = σ∈Sn U (σ)|W ⟩⟨W |U (σ)∗ share the same nonzero spectrum on each isotypic component.
L⌊n/2⌋
By Schur–Weyl duality, (C2 )⊗n ∼
= r=0 Wn−2r ⊗ V(n−r,r) as an SU (2) × Sn -module, where
∼ Symd (C2 ) has dimension d + 1. No partitions with ℓ(µ) > 2 occur because dim C2 = 2,
Wd =
proving (a). On the λ = (n − r, r) isotypic component, the central projection Pλ splits into
fλ isomorphic copies of Wd , and averaging FF ∗ over Sn yields an Sn -intertwining operator
Bλ ⊗ IVλ on Wd ⊗ Vλ whose nonzero eigenvalues coincide with those of ρλ (TA ) (each eigenvalue
of Bλ has multiplicity fλ in FF ∗ , corresponding to the fλ -fold multiplicity of Vλ in the regular
representation ℓ2 (Sn ), so ρλ (TA ) on a single copy of Vλ has the exact same nonzero spectrum as
Bλ on Wd !).
To evaluate Bλ explicitly, note that Wd is realized inside (C2 )⊗n by contracting r disjoint
pairs of tensor factors with the normalized SU (2)-invariant singlet |ψ − ⟩ = √12 (e1 ⊗ e2 − e2 ⊗ e1 )

and symmetrizing the remaining d = n − 2r factors. Specifically, let E0 : (C2 )⊗n → Symd (C2 )
be the partial contraction
E0 (u1 ⊗ · · · ⊗ un ) =

r
Y


⟨ψ − |u2q−1 ⊗ u2q ⟩ ΠSymd (u2r+1 ⊗ · · · ⊗ un ),

q=1

5


where ΠSymd is the orthogonal projector onto Symd (C2 ). Because E0 is SU (2)-equivariant,
Schur’s lemma implies that E0 vanishes on every isotypic component Wn−2r′ ⊗ V(n−r′ ,r′ ) with
r′ ̸= r, and acts on Wd ⊗ Vλ as IWd ⊗ φ∗ for a fixed nonzero linear functional φ ∈ Vλ∗ independent
P
of V . Consequently, the Sn -averaged operator σ∈Sn E0 U (σ)|W ⟩⟨W |U (σ)∗ E0∗ equals cn,r Bλ
on Symd (C2 ) with a universal positive constant cn,r = ∥φ∥2 independent of V . Evaluating on
a permutation σ ∈ Sn assigns r ordered pairs (σ −1 (2q − 1), σ −1 (2q)) to the r singlets and the
complementary set S c of size d to ΠSymd . Since ⟨ψ − |vi ⊗ vj ⟩ = √12 det(vi , vj ), we have
E0 U (σ)W =

r
1 Y

2r/2

 1
det(vσ−1 (2q−1) , vσ−1 (2q) ) √ |ΦS c ⟩.
d!
q=1

Summing |E0 U (σ)W ⟩⟨E0 U (σ)W | over all σ ∈ Sn , each unordered perfect matching M on S
arises in 2r r! ways (choosing the order of the r pairs and the orientation of each pair), and the
remaining d elements of S c permute in d! ways, cancelling the factors 2−r and (d!)−1 :
X

E0 U (σ)|W ⟩⟨W |U (σ)∗ E0∗ = r!

σ∈Sn

X

haf(D[S]) |ΦS c ⟩⟨ΦS c | = Mn,r (V ).

S⊆[n]
|S|=2r

To confirm the normalization constant cn,r = 1, test V consisting of r copies of e1 , r copies of
e2 , and d copies of e1 (a block-diagonal rank-2 matrix A = Jn−r ⊕ Jr with Jk the k × k all-ones
matrix). On this matrix, Dij = 1 iff i and j lie in opposite blocks, so every S with r indices

from block 1 and r from block 2 has haf(D[S])
= r! and per(A[S c ]) = d!; there are n−r
such
r

r!
subsets, giving Tr(Mn,r (V )) = r! n−r
d!
=
(n
−
r)!r!.
On
the
other
hand,
A
=
1
precisely
σ
r
P
when σ preserves both blocks (i.e. σ ∈ Sn−r × Sr ), so Imm(n−r,r) (A) = σ∈Sn−r ×Sr χ(n−r,r) (σ) =
L
(n − r)!r! ⟨χ(n−r,r) |Sn−r ×Sr , 1⟩ = (n − r)!r! by the Pieri rule (since IndSSnn−r ×Sr (1) = rj=0 V(n−j,j)
contains V(n−r,r) with multiplicity 1). Hence cn,r = 1, proving (b). Setting n = 2m, r = m,
d = 0 gives dim Sym0 (C2 ) = 1, f(m,m) = Cm , and (12).
Certificate C01 independently verifies (10) with exact difference 0 against brute-force Sn character summation on complex Gaussian-integer rank-2 Gram matrices across all two-row
partitions for n ∈ {4, 5, 6}.

3

Sharp Bloch–Gaussian Hafnian Bound and Exponential POT
Blowup

Because per(A), Immλ (A), and CH,χ (A) are multilinear homogeneous of degree 1 (resp. 2) in
the squared norms ∥vj ∥2 of the columns of V , any matrix with a zero column reduces trivially
to 0 = 0; hence without loss of generality we assume ∥vj ∥ = 1 for all j = 1, . . . , n. Each unit
vector vj ∈ S 3 ⊂ C2 defines a Bloch vector xj ∈ S 2 ⊂ R3 via vj vj∗ = 21 (I2 + xj · ⃗σ ), satisfying
|⟨vj , vk ⟩|2 =

1 + xj · xk
,
2

Djk = | det(vj , vk )|2 = 1 − |⟨vj , vk ⟩|2 =

1 − xj · xk
.
2

(13)

Let M := n1 nj=1 xj xTj ∈ R3×3 be the Bloch second-moment matrix, which is symmetric PSD
with Tr(M ) = 1 and eigenvalues α1 ≥ α2 ≥ α3 ≥ 0, α1 + α2 + α3 = 1, hence α1 ∈ [1/3, 1]. For
α = (α1 , α2 , α3 ) in the simplex, define the homogeneous symmetric polynomial
P

Pm (α1 , α2 , α3 ) := [tm ] (1 − t)−1/2

3
Y

!

(1 − αi t)−1/2 ,

(14)

i=1

and the single-variable envelope
Qm (α1 ) := Pm α1 , min(α1 , 1 − α1 ), max(0, 1 − 2α1 )
6


(α1 ∈ [1/3, 1]).

(15)


Theorem 3.1 (Sharp Bloch–Gaussian Hafnian Bound and Exponential POT Blowup).
(a) Bloch–Gaussian Upper Bound. For every m ≥ 1 and every 2m unit vectors v1 , . . . , v2m ∈ C2
with Bloch second-moment eigenvalues α1 ≥ α2 ≥ α3 ≥ 0,
haf(D) ≤ m! Pm (α1 , α2 , α3 ) ≤ m! Qm (α1 ) ≤ m!.

(16)

The function Qm : [1/3, 1] → R is monotone nondecreasing with Qm (1) = 1, and equality
haf(D) = m! is attained at m copies of the North pole and m copies of the South pole.
(b) Exponential Complex Rank-2 POT Blowup. Let Ak ∈ H+
6k (C) be the rank-2 Gram matrix
of k copies of the 6 vertices of a regular octahedron on S 2 (the 3 mutually unbiased bases
of C2 repeated k times, with entries in 12 Z[i]). Then
k
1 X
k
per(Ak ) = k
16 j=0 j

!2

(k + 4j)! (5k − 4j)!,

(17)

3
Y
(3k)!
2(k − ar )
Imm(3k,3k) (Ak ) = (k!)
,
B
a ! a ! a ! b ! b ! b ! 2 r=1
k − ar
0≤a ,a ,a ≤k 1 2 3 12 13 23

!

X

6

1

2

(18)

3

b12 ,b13 ,b23 ≥0

where b23 = k + a1 − a2 − a3 , b13 = k + a2 − a1 − a3 , b12 = k + a3 − a1 − a2 , and
B = b12 + b13 + b23 . As k → ∞ (n = 6k),
Imm(3k,3k) (Ak )
=Θ
per(Ak )


27
8

k !

=Θ

 n/2 !
3

2

(19)

−→ ∞,

while Lavi’s quadratic ratio decays exponentially:
Imm(3k,3k) (Ak )2
CS6k ,(3k,3k) (Ak )
729
=
= Θ k 3/2
2
2
per(Ak )
C3k per(Ak )
4096


k !

−→ 0.

(20)

i.i.d.

Proof. Part (a). Let g0 , g1 , g2 , g3 ∼ N (0, 1) with g = (g1 , g2 , g3 )T ∈ R3 , and define the
centered complex Gaussian variables
Yj :=

g0 + i(g · xj )
√
2

(j = 1, . . . , 2m).

Their pseudo-covariance matrix matches D identically, including the zero diagonal:
E[Yj Yk ] =

E[g02 ] − E[(g · xj )(g · xk )]
1 − xj · xk
=
= Djk .
2
2

By Isserlis’s (Wick’s) theorem, the triangle inequality, and the AM–GM inequality,








=E

g02 + g T M g
2

2m
Y

m 



2m
1 X
haf(D) = E
Yj  ≤ E
|Yj | ≤ E
|Yj |2  
2m
j=1
j=1
j=1

"

2m
Y

!m #

"

=E

g02 + α1 g̃12 + α2 g̃22 + α3 g̃32
2

!m #

,

where g̃ = OT g ∼ N (0, I3 ) diagonalizes M . Since the moment generating function of 12 Z 2 for
2
Z ∼ N (0, 1) is E[etZ /2 ] = (1 − t)−1/2 for |t| < 1, independence yields
3

t 2 X
E exp
g0 +
αi g̃i2
2
i=1

"

!#

= (1 − t)−1/2

3
Y

(1 − αi t)−1/2 ,

i=1

7


and extracting m![tm ] proves haf(D) ≤ m! Pm (α1 , α2 , α3 ).
P
r
To prove Schur-convexity of Pm on R3≥0 , write (1 − α1 t)−1/2 (1 − α2 t)−1/2 = ∞
r=0 sr (α1 , α2 )t .
Computing the Schur–Ostrowski derivative on the factor product:


i
t2 (α1 − α2 )
∂ h
∂
−
(1 − α1 t)−1/2 (1 − α2 t)−1/2 =
(1 − α1 t)−3/2 (1 − α2 t)−3/2 .
∂α1 ∂α2
2

Because every Taylor coefficient of (1 − ct)−p (c ≥ 0, p > 0) is nonnegative, multiplying by
(1 − t)−1/2 (1 − α3 t)−1/2 shows (α1 − α2 )(∂α1 Pm − ∂α2 Pm ) ≥ 0 for all α1 , α2 , α3 ≥ 0. Hence Pm
is Schur-convex. For fixed α1 ∈ [1/3, 1], every valid triple (α1 , α2 , α3 ) with α1 ≥ α2 ≥ α3 ≥ 0
and α2 + α3 = 1 − α1 is majorized by (α1 , min(α1 , 1 − α1 ), max(0, 1 − 2α1 )), and these extreme
triples themselves increase in majorization order as α1 increases on [1/3, 1] to (1, 0, 0). Thus
Pm (α) ≤ Qm (α1 ) ≤ Qm (1) = Pm (1, 0, 0) = [tm ](1 − t)−1 = 1. At m North poles and m
South poles, D is the 2m × 2m off-diagonal all-ones bipartite matrix, whose hafnian equals the
permanent of Jm , namely m!.
Part (b). For the k-fold regular octahedron, the six Bloch directions ±e1 , ±e2 , ±e3 each appear
with multiplicity k, corresponding to the unit spinors (1, 0)T , (0, 1)T , √12 (1, ±1)T , √12 (1, ±i)T .
By Bombieri’s formula for rank-2 matrices,
per(Ak ) =

z 2 −z 2

z 2 +z 2 k 2

z1 z2 · 1 2 2 · 1 2 2

Bomb

=

2
1
.
z1k z2k (z14 − z24 )k
k
Bomb
16

4(k−j)

Expanding (z14 − z24 )k = kj=0 (−1)j kj z14j z2
and using ∥z1p z2q ∥2Bomb = p! q! immediately
yields (17).
For Imm(3k,3k) (Ak ) = (3k)! haf(Dk ), note that Dk has block entries Duv = 1 between
opposite poles of the same axis, 0 between identical poles, and 1/2 between poles on distinct axes.
Let ar (r ∈ {1, 2, 3}) be the number of opposite-pole edges on axis r, and let brs (1 ≤ r < s ≤ 3)
be the number of inter-axis edges between axes r and s. Since each axis has 2k vertices
P
(k of each sign), the degree constraint on axis r is 2(k − ar ) = s̸=r brs , solving uniquely to
b23 = k +a1 −a2 −a3 and cyclic permutations. Enumerating matchings with prescribed edge-type
counts gives 2−B from the B = b12 + b13 + b23 weight-1/2 edges and exact combinatorial factor

Q
r)
(k!)6 r 2(k−a
k−ar /(a1 !a2 !a3 !b12 !b13 !b23 !), yielding (18) (verified identically against brute-force
D-hafnian in C02–C03).
For the exact asymptotics (19), apply Stirling’s approximation to (17) with j = θk, θ ∈ [0, 1]:
the exponential growth base of the j-th summand is


P

Φ(θ) =

1 (1 + 4θ)1+4θ (5 − 4θ)5−4θ
·
.
16
θ2θ (1 − θ)2(1−θ) e6

d
Setting dθ
ln Φ(θ) = 0 gives (1 + 4θ)4 (1 − θ)2 = (5 − 4θ)4 θ2 , whose positive square root
factors as (1 − 2θ)(16θ2 − 16θ + 1) = 0. On (0, 1) this yields a local minimum at θ√= 1/2
(where Φ(1/2) = 729/(4e6 ) < 216/e6 ) and two symmetric global maxima θ∗ = 2−4 3 and
√

1 − θ∗ = 2+4 3 (mapped to each other by the θ ↔ 1 − θ symmetry of (17)). At θ∗ , we have
√
√
√
√
√
√
√
1 + 4θ∗ = 3 − 3, 5 − 4θ∗ = 3 + 3, (3 − 3)(3 + 3) = 6, (3 + 3)/(3
−
3)
=
2
+
3,
√
√
√ √3
√ √3
3
and (2 − 3)(2 + 3) = 1. Hence the numerator equals 6 (2
+ 3)
= 216(2
+ 3)
√ √3
√ √3
∗
∗)
1
∗2θ
∗
2(1−θ
−2
while the denominator θ
(1 − θ )
equals 4 (2 + 3) = 16 (2 + 3) . Both the
√ √
1/16 prefactor and the irrational factor (2 + 3) 3 cancel identically
at both saddles, giving

Φ(θ∗ ) = Φ(1 − θ∗ ) = 216/e6 and per(Ak ) = Θ k 1/2 (216k 6 /e6 )k .
In (18), the symmetric interior point (a1 , a2 , a3 ) = (k/3, k/3, k/3) (b12 = b13 = b23 = 2k/3,
B = 2k, k − ar = 2k/3) is the unique strict global maximizer of the summand’s log-asymptotic
growth (with negative-definite 3 × 3 Hessian). Stirling’s formula gives single-term magnitude
8


Θ k −1 (729k 6 /e6 )k , since the numerical base evaluates to


33k · 3k ·

3
2

 2k

· 2−2k · 42k = 36k = 729k .

√
Summing over the 3-dimensional Gaussian neighborhood of width Θ( k) around (k/3, k/3, k/3)
contributes a factor Θ(k 3/2 ), so Imm(3k,3k) (Ak ) scales as Θ k 1/2 (729k 6 /e6 )k . In addition,
the explicit non-asymptotic lower bound Imm(3k,3k) (Ak )/ per(Ak ) ≥ 5√2 k (27/8)k is certified

for k = 1, . . . , 16 in C04. Dividing by per(Ak ) = Θ k 1/2 (216k 6 /e6 )k cancels kp1/2 and yields
729/216 = 27/8 = (3/2)3 , proving (19). Squaring and dividing by C3k ∼ 64k / π(3k)3 yields
(27/8)2 /64 = 729/4096 with prefactor Θ(k 3/2 ), proving (20).


Remark 3.2 (Exact Values and Contrast with Real Rank-2). Table 2 and Figure 1(a) exhibit
the exact rational values certified in C02–C05 and Lean 4.36.0. Even at the first open order
n = 6, the regular octahedron violates POT by 7/5 = 1.40 while satisfying
Lavi’s inequality at
√
49/125 = 0.392; at n = 12, the regular icosahedron (entries in Q( 5)) attains Imm(6,6) / per =
311/66 ≈ 4.712 with Lavi ratio 96721/574992 ≈ 0.1682. By k = 12 (n = 72), the k-fold
octahedron POT ratio exceeds 7.4 × 105 while Lavi’s ratio falls below 1.5 × 10−8 . This stands in
stark contrast with real rank-2 PSD matrices, where Permanent-on-Top holds for all n [3].

Table 2: Exact certified POT ratios Imm(m,m) / per versus Lavi quadratic ratios CS2m ,(m,m) / per2
on rank-2 Platonic Bloch frames (C02, C03, C05; Lean 4.36.0). For k = 4, the exact Lavi ratio is
1106171752009/267714694187500.
Rank-2 Complex Frame
Regular octahedron (k = 1)
2-fold octahedron (k = 2)√
Regular icosahedron (Q( 5))
3-fold octahedron (k = 3)
4-fold octahedron (k = 4)
12-fold octahedron (k = 12)

n = 2m

Cm POT Ratio Imm(m,m) / per

6
5
12
132
12
132
18
4862
24 208012
72
C36

Lavi Ratio CSn ,(m,m) / per2

7/5 = 1.4000
49/125 = 0.3920
10/3 ≈ 3.3333
25/297 ≈ 0.0842
311/66 ≈ 4.7121
96721/574992 ≈ 0.1682
3671/385 ≈ 9.5351 13476241/720669950 ≈ 0.0187
1051747/35875 ≈ 29.317 ≈ 0.004132 (exact in caption)
> 7.4 × 105
< 1.5 × 10−8

Figure 1: (a) Exact POT ratios Imm(3k,3k) / per on k-fold regular octahedra (n = 6k) grow
exponentially at exact base (27/8)k = (3/2)n/2 , whereas Lavi’s quadratic ratios CS6k ,(3k,3k) / per2
decay exponentially below 10−7 . (b) Uncoupled tail bounds Rd (m) for λ = (m+d, m) (d = 0, 1, 2)
contract geometrically at rate (e4 /64)m past the certified bases m0 = 10, 16, 24.

9


4

Unconditional All-Order Survival of Lavi’s Conjecture on
Two-Row Shapes

To prove Lavi’s conjecture for all complex rank-2 PSD matrices and all m ≥ 1 on λ = (m, m)
(not merely the symmetric octahedron), we must lower-bound per(A) in terms of the same Bloch
concentration parameter α1 ∈ [1/3, 1] governing Theorem 3.1(a).
Proposition 4.1 (Equatorial Funk–Hecke / Donsker–Varadhan Permanent Lower Bound). Let
A = V ∗ V ∈ H+
. , vn ∈ C2 with Bloch vectors x1 , . . . , xn ∈ S 2 and
n (C) have unit columns v1 , . .P
1
second-moment top eigenvalue α1 = λmax n nj=1 xj xTj ∈ [1/3, 1]. Then
per(A) ≥ (n + 1)! max e

−n

e5/3
n(3α1 − 1)
,
exp −n +
6
12


!

(21)

.

Proof. By the Fubini–Study integral representation of the Bombieri norm of a homogeneous
Q
polynomial f (z) = nj=1 ⟨z, vj ⟩ of degree n on C2 ,
per(A) = ∥f ∥2Bomb = (n + 1)!

Z

n
Y

CP 1 j=1

|⟨z, vj ⟩|2 dµ(z) = (n + 1)!

Z


n 
Y
1 + u · xj

2

S 2 j=1

dσ(u),

where dσ is normalized surface Rmeasure on S 2 . For any probability density ρ(u) dσ(u) on S 2 with
finite relative entropy H(ρ) := S 2 ρ(u) ln ρ(u) dσ(u), Jensen’s inequality (the Donsker–Varadhan
variational formula) yields




n
X
1 + u · xj
per(A)
exp
ln
ln
= ln
− ln ρ(u) ρ(u) dσ(u)
2
(n + 1)!
2
S
j=1

Z

n Z
X

1 + u · xj
ln
≥
2
2
j=1 S


(22)

ρ(u) dσ(u) − H(ρ).


1
dt
Regime 0 (Isotropic). Taking ρ0 ≡ 1 gives H(ρ0 ) = 0 and −1
ln 1+t
2
2 = −1, proving
−n
per(A) ≥ (n + 1)! e .
P
Regime 1 (Equatorial). Let e1 ∈ S 2 be a unit eigenvector of M = n1 nj=1 xj xTj with
eigenvalue α1 , and choose the nonnegative probability density

R

ρ1 (u) := 1 − P2 (u · e1 ) =


3
1 − (u · e1 )2 ,
2

where P2 (t) = 12 (3t2 − 1) is the degree-2 Legendre polynomial. By the Funk–Hecke theorem on
S 2 , the zonal kernel
K(t) = ln 1+t
2 acts on spherical harmonics of degree ℓ by the eigenvalue

Iℓ = 12

R1

−1 ln

1+t
2

Pℓ (t) dt. Direct integration by parts gives I0 = −1 and

1 1
1+t
ln
(3t2 − 1) dt
4 −1
2


Z
Z
1
1+t 1
1 1 t3 − t
1 1 2
1
3
=
(t − t) ln
−
dt = −
(t − t) dt = − .
4
2 −1 4 −1 1 + t
4 −1
6

I2 =

Z


Consequently, for each j ∈ [n],
Z
S2

ln


1 + u · xj
2


ρ1 (u) dσ(u) = I0 − I2 P2 (xj · e1 ) = −1 +

10

3(xj · e1 )2 − 1
.
12


Summing over j = 1, . . . , n and using
Finally, the relative entropy of ρ1 is
1
H(ρ1 ) =
2

n(3α1 −1)
2
T
.
j=1 (xj · e1 ) = n e1 M e1 = nα1 gives −n +
12

Pn

3
3
(1 − t2 ) ln + ln(1 − t) + ln(1 + t) dt
2
−1 2


Z
3
5
5
3 3 1
(1 − t2 ) ln(1 + t) dt = ln + 2 ln 2 −
= ln 6 − ,
= ln +
2 2 −1
2
3
3
Z 1


so e−H(ρ1 ) = e5/3 /6 (verified algebraically in C07). Substituting into (22) completes the proof.
Theorem 4.2 (All-Order Survival of Lavi’s Conjecture on Rectangular and Fixed-Excess Shapes).
Let A ∈ H+
n (C) be any complex PSD matrix of rank at most 2.
(a) Rectangular shapes (all m ≥ 1). For every integer m ≥ 1 (n = 2m),
CS2m ,(m,m) (A) ≤ per(A)2 ,

(23)

with strict inequality for all m ≥ 3 and nonzero A without zero columns (and equality at
m = 1 iff A is diagonal).
(b) Fixed row-excess d = n − 2m ≥ 1. For every fixed d ≥ 1, there exists an explicit threshold
m0 (d) such that CSn ,(m+d,m) (A) ≤ per(A)2 holds for all m ≥ m0 (d). Explicitly:
• For d = 1, λ = (m + 1, m): holds for all m ≥ 5 (n ≥ 11), in addition to m ∈ {1, 2}
(n ∈ {3, 5}) from [5].
• For d = 2, λ = (m + 2, m): holds for all m ≥ 8 (n ≥ 18), in addition to m = 1
(n = 4) from [5, 8].
Proof. Part (a). For m = 1 (n = 2), CS2 ,(1,1) (A) = det(A)2 ≤ per(A)2 follows directly from
per(A) − det(A) = 2|A12 |2 ≥ 0 (Lean n2_per_minus_det_nonneg). For m = 2 (n = 4), the
order-4 complex POT theorem of Lavi [5] and M. Liu [8] implies CS4 ,(2,2) (A) ≤ per(A)2 for all
A ∈ H+
4 (C) (with exact witness checks for m = 1, 2 in C15).
For m ≥ 3, combining Theorem 2.1(c), Theorem 3.1(a), and Proposition 4.1 gives
CS2m ,(m,m) (A)
1
≤
per(A)2
Cm

(m!)2 Qm (α1 )
(2m + 1)!

!2


min e4m , 36 e4m−10/3−m(3α1 −1)/3


=: min U0,m (α1 ), U1,m (α1 ) .


(24)

Universal inductive tail (m ≥ 10). Using the uncoupled
bound Qm (α1 ) ≤ 1 and Regime 0 (U0,m ),

and substituting (2m + 1)!/(m!)2 = (2m + 1) 2m
=
(2m
+ 1)(m + 1)Cm , we obtain
m
CS2m ,(m,m) (A)
e4m
.
≤
R
(m)
:=
0
3
per(A)2
(2m + 1)2 (m + 1)2 Cm

(25)

Using the exact Catalan recurrence (m + 2)Cm+1 = 2(2m + 1)Cm (Lean catalan_recurrence),
the ratio of consecutive bounds satisfies
(m + 1)2 (m + 2)
R0 (m + 1)
= e4
.
R0 (m)
8(2m + 3)2 (2m + 1)
From the Taylor-remainder upper bound e4 < 54,598,151/106 (C07), the strict inequality
54,598,151 (m + 1)2 (m + 2) < 8,000,000 (2m + 3)2 (2m + 1)
holds for all m ≥ 10 (setting m = k+10, every coefficient of the expanded cubic in k ≥ 0 is strictly
negative on LHS minus RHS; proved constructively in Lean lavi_step_ineq_shifted), and at
11


the base m = 10, R0 (10) < 0.930975 < 1 (Lean lavi_rect_base_m10, C10). By induction on
k ∈ N (Lean lavi_rect_all_m_ge_10), R0 (m) < 1 for every m ≥ 10 (contracting geometrically
at rate e4 /64 ≈ 0.8531).
Coupled 24-interval bracketing (3 ≤ m ≤ 9). Partition [1/3, 1] into 24 uniform subintervals
2j
Ij = [tj−1 , tj ] (tj = 13 + 72
, j = 1, . . . , 24). Because Qm (α1 ) is monotone nondecreasing and
α1 7→ exp(−m(3α1 − 1)/3) is monotone decreasing, on every Ij we have
b0,m (tj ), U
b1,m (tj−1 , tj ) ,
sup min U0,m (α1 ), U1,m (α1 ) ≤ min U


α1 ∈Ij

b0,m , U
b1,m evaluate Qm (tj ) in exact rational arithmetic and bound all exponentials
where U
rigorously from above via exact-Q Taylor-remainder brackets (C07). Every one of the 7×24 = 168
subintervals is strictly below 1, with worst-case upper bound 0.848259 < 1 at m = 3 (Figure 2,
certificates C08–C09, and Lean kernel proofs lavi_rect_m3_bracket–lavi_rect_m9_bracket).

Part (b). For n = 2m + d and λ = (m + d, m), because Mn,m (V ) in Theorem 2.1(b) is Hermitian PSD, Tr(Mn,m (V )2 ) ≤ (Tr Mn,m (V ))2 = Imm(m+d,m) (A)2 , and hence CSn ,(m+d,m) (A) ≤
Imm(m+d,m) (A)2 /f(m+d,m) . Because A has unit diagonal (|Aij | ≤ 1), each d-element subset S c satisfies per(A[S c ]) ≤ d!. For any 2m-subset S, the Bloch second-moment matrix
1 P
n
n
T
MS = 2m
j∈S xj xj ⪯ 2m M satisfies α1 (S) ≤ min(1, 2m α1 ), so Theorem 3.1(a) yields
Imm(m+d,m) (A) ≤ m!


n
m! Qm min 1, 2m
α1

X


!

· d! =

|S|=2m


n
n
α1 .
d! (m!)2 Qm min 1, 2m
d

Using Qm ≤ 1 and Regime 0 gives the uncoupled bound
CSn ,(m+d,m) (A)
e2n
≤
R
(m)
:=
= Θd m1/2
d
2m2
2
per(A)2
(n + 1)
f(m+d,m)
m

2

e4
64

!m !

−→ 0,

2m+d
d+1
since (n + 1)2 = Θ(m2 ), 2m
= Θ(16m /m), and f(m+d,m) = m+d+1
= Θd (4m /m3/2 ).
m
m
Moreover, the exact step ratio satisfies for every m ≥ m0 :


e4 2m + d + 1
m+1 2
m+1
m+d+2
Rd (m + 1)
=
·
·
·
·
Rd (m)
4 2m + d + 3
2m + 1
2m + d + 2 2m + d + 3

2
4
e
m0 + 1
m0 + d + 2
≤
·
·
,
8
2m0 + 1
2m0 + d + 3


m+1
1
m+1
m+d+2
because 2m+d+1
2m+d+3 < 1, 2m+d+2 ≤ 2 , and both 2m+1 and 2m+d+3 are strictly decreasing in m. For
the finite windows m ∈ {5, . . . , 15} (d = 1) and m ∈ {8, . . . , 23} (d = 2), we partition [1/3, 1]
into 24 uniform subintervals Ij = [tj−1 , tj ] and apply the coupled monotonicity bound

2

n


CSn ,(m+d,m) (A)
Qm min(1, 2m
tj )
2n
2n−10/3−n(3tj−1 −1)/6
sup
≤
min
e
,
36
e
,

2
per(A)2
α1 ∈Ij
(n + 1)2 2m f(m+d,m)
m

evaluating all factors in exact rational arithmetic with Taylor-remainder exponential brackets (C07). For d = 1 and m0 = 16, R1 (16) < 0.850860 < 1 and the universal factorwise
step bound is < 0.9559 < 1 for all m ≥ 16 (proved universally for all k ∈ N in Lean by
fixed_excess_d1_base_m16 and fixed_excess_d1_step_all_m_ge_16, and verified in C11),
while the 24-interval coupled bracket closes m = 5, . . . , 15 (worst bound 0.825140 at m = 5,
C11). For d = 2 and m0 = 24, R2 (24) < 0.735878 < 1 and the universal factorwise step bound
is < 0.9386 < 1 for all m ≥ 24 (proved universally in Lean by fixed_excess_d2_base_m24
and fixed_excess_d2_step_all_m_ge_24, and verified in C12), while the 24-interval coupled
bracket closes m = 8, . . . , 23 (worst bound 0.968616 at m = 8, C12).
12


Figure 2: (a) Coupled Bloch–Gaussian / equatorial Funk–Hecke envelope for the tightest
rectangular order m = 3 (n = 6): Regime 0 controls small α1 while Regime 1 (H(ρ1 ) = ln 6−5/3)
controls concentrated Bloch configurations, keeping the exact-Q 24-interval upper bound strictly
below 0.8483 < 1. (b) Certified worst-case upper bounds across all m = 3 . . . 9 (coupled bracket)
and m ≥ 10 (universal inductive tail).

5

Exact Order-8 Gaussian-Integer Breakdown of Standard-Rep
and Point-Stabilizer POT

At order n = 5, a key pillar of Lavi’s proof [6, Proposition 3.3] is the point-stabilizer operatornorm estimate ∥π(A)z∥2 ≤ per(A) for vectors z supported on K = Sn−1 , derived from the
order-4 POT theorem. Passing to the n-dimensional coset space ℓ2 (Sn /Sn−1 ) ∼
= C1 ⊕ V(n−1,1) ,
the restriction of π(A) is unitarily equivalent to the n × n Hermitian PSD permanent-minor
matrix

P (A)ij := Aij per A(i | j)
(1 ≤ i, j ≤ n),
(26)
whose row sums all equal per(A) (by Laplace expansion of the permanent), so P (A)1 = per(A)1
∼ ρ(n−1,1) (TA ). For n ≤ 5 and for all real rank-2 matrices, P (A) ⪯ per(A)In holds.
and P (A)|1⊥ =
We construct an exact Gaussian-integer witness proving that this operator-norm bound breaks
down permanently at n = 8 even for complex rank-2 PSD matrices.
Theorem 5.1 (Order-8 Gaussian-Integer Standard-Rep / Point-Stabilizer POT Breakdown).
Let Vint ∈ Z[i]2×8 and wint ∈ Z[i]8 be given by
!

Vint =

5 −2 + i
5
2 + 4i
5
1 −1 − 3i
5
,
0
5
2 + 3i
5
−2 − 3i 5
5
−3 + i

T
wint
= −5, 2 − i, −3 + 7i, 2 − 7i, −1 − 3i, 6, 1 + 3i, −2 + i ,


+
∗ V
and set A = Vint
int ∈ H8 (C) (rank 2). Then in exact integer arithmetic:

(a)

⊥ ∼
2
j=1 (wint )j = 0 (so wint ∈ 1 = V(7,1) ) and ∥wint ∥2 = 202.

P8

(b) per(A) = 363,563,523,000,000, every row sum of P (A) equals per(A), and
∗
wint
P (A)wint = 73,546,265,983,500,000 > 73,439,831,646,000,000 = per(A) ∥wint ∥22 ,
(27)
with exact positive surplus +106,434,337,500,000 (Rayleigh quotient w∗ P w/(per ∥w∥2 ) ≈
1.001449, top eigenvalue λmax (P |1⊥ )/ per ≈ 1.004418 > 1).

13


(c) By padding An = A ⊕ In−8 (which has rank n − 6), operator-norm POT on both the
point-stabilizer coset operator P (An ) and the standard representation V(n−1,1) fails for
every n ≥ 8.
(d) On the same matrix A, the full-group standard-representation Lavi bound and all eight
conjugate point-stabilizer Lavi bounds Kj = StabS8 (j) ∼
= S7 (j = 1, . . . , 8) hold strictly with
wide margin:
CS8 ,(7,1) (A)
Tr(P (A)2 ) − per(A)2
=
≈ 0.186913 < 1,
per(A)2
7 per(A)2

2
CKj ,1 (A)
1
1 8P (A)jj
= +
− 1 ≤ 0.393965 < 1
per(A)2
8 56 per(A)

(28)
(1 ≤ j ≤ 8),

(29)

with CK8 ,1 (A)/ per(A)2 ≈ 0.142537, maximum at j = 3 (0.393964), and average stabilizerP
(A)2 )
block squared norm 18 8j=1 ∥π(A)zKj ∥22 / per(A)2 = Tr(P
≈ 0.288549 < 1 (individual
8 per(A)2
maximum 0.482047 < 1 at j = 3).
Proof. For any rank-2 matrix A = V ∗ V , expanding the (n − 1) × (n − 1) permanent minor
Q
per(A(i|j)) via the Bombieri inner product of the degree-(n − 1) polynomials pi (x) = k̸=i (ak +
bk x) yields
P (A)ij = Aij

n−1
X

r! (n − 1 − r)! [xr ]pi [xr ]pj ,

r=0

which is manifestly Hermitian for all V (proved universally in Lean by order8_P_hermitian).
At n = 8, gcd{r!(7 − r)! : 0 ≤ r ≤ 7} = 48, so P (A) = 48 Pe (A) with exact Gaussian-integer
entries computed from weights [105, 15, 5, 3, 3, 5, 15, 105].
∼ S7 . Since
For the point-stabilizer identity in (d), fix any j ∈ {1, . . . , 8} and Kj = StabS8 (j) =
S8
IndKj (1) = 1 ⊕ V(7,1) is multiplicity-free, the idempotent eKj ,1 acts as a rank-1 projection inside 1
(trace weight 1/8!) plus a rank-1 projection onto the Kj -fixed line inside V(7,1) (trace weight 7/8!,
total τ (eKj ,1 ) = 1/7!). Writing eKj ,1 TA eKj ,1 = per(A) e1 + µj e2 , taking traces gives P (A)jj =
1
LKj ,1 (A) = (per(A) + 7µj )/8 and CKj ,1 (A) = (per(A)2 + 7µ2j )/8 = 18 per(A)2 + 56
(8P (A)jj −
2
2
2
per(A)) . Clearing denominators, CKj ,1 (A) < per(A) ⇐⇒ 7 per(A) + (8P (A)jj − per(A))2 <
56 per(A)2 . Parts (a), (b), and (d) are verified directly by kernel reduction in Lean 4.36.0 (via
the order8_* theorems in Table 1, including order8_lavi_all_point_stabs_survival and
order8_avg_stab_block_norm_survival) and independently in C13. For (c), An = A ⊕ In−8
has per(An ) = per(A), rank n − 6, and P (An ) = P (A) ⊕ per(A)In−8 , so padding wint by n − 8
zeros yields a vector in 1⊥
n with the exact same Rayleigh quotient > 1.
Notice why Theorem 5.1 illuminates the structural barrier beyond n = 5: although V(n−1,1)
is the lowest nontrivial representation of Sn (appearing with multiplicity 1 in IndSSnn−1 (1)), its
operator norm already exceeds per(A) at n = 8 even for complex rank-2 inputs (Figure 3(a)).
Yet the remaining six eigenvalues of P (A)|1⊥ / per(A) are all below 0.37, so the Hilbert–Schmidt
P
average 17 7k=1 λ2k ≈ 0.1869 stays far beneath 1.

6

Order-6 Exotic PGL2 (5) Reduction and Full S6 Stress Audit

A genuinely new group-theoretic phenomenon first enters Conjecture 1.1 at order n = 6: the
outer automorphism of S6 maps the point-stabilizer S5 ≤ S6 to the transitive, transposition-free
index-6 subgroup H = PGL2 (5) ∼
= S5 ≤ S6 acting on P1 (F5 ). Because H fixes no point and
contains no transpositions, neither point-stabilizer reductions nor transposition-mass inequalities
apply directly.

14


Theorem 6.1 (Multiplicity-Free Reduction for PGL2 (5) ≤ S6 ). Let H = PGL2 (5) ≤ S6
(|H| = 120, 0 transpositions) and let χ = sgn |H be its sign character.
(a) The induced representation decomposes multiplicity-freely as IndSH6 (sgn) = sgnS6 ⊕V(3,3) .
(b) For every A ∈ H+
6 (C), Lavi’s quadratic functional satisfies the exact algebraic identity
CPGL2 (5),sgn (A) =

2
1
1
det(A)2 +
6 LPGL2 (5),sgn (A) − det(A) .
6
30

(30)

2
(c) On every singular A ∈ H+
6 (C) (det(A) = 0), Lavi’s inequality CPGL2 (5),sgn (A) ≤ per(A) is
algebraically equivalent to

LPGL2 (5),sgn (A) ≤

r

5
per(A) ≈ 0.91287 per(A),
6

(31)

strictly stronger than Lieb’s bound LPGL2 (5),sgn (A) ≤ per(A). On the order-6 regular
octahedron (labeled along (0, 1, 2, 4, 3, 5)), LPGL2 (5),sgn / per = 1/2 and CPGL2 (5),sgn / per2 =
3/10 < 1.
Proof. The conjugacy-class cycle-type counts of PGL2 (5) inside S6 are (16 ) : 1, (23 ) : 10,
(22 , 12 ) : 15, (32 ) : 20, (4, 12 ) : 30, (5, 1) : 24, and (6) : 20 (verified in C14). Computing inner
products ⟨χµ |H , sgn |H ⟩H over all 11 partitions µ ⊢ 6 yields 1 for µ = (16 ) and µ = (3, 3) and 0
otherwise, proving (a) by Frobenius reciprocity.
Because IndSH6 (sgn) = V(16 ) ⊕ V(3,3) is multiplicity-free, the central idempotent eH,sgn embeds
into C[S6 ] as a rank-1 projection inside the 1-dimensional block V(16 ) plus a rank-1 projection
inside the 5-dimensional block V(3,3) : writing eH,sgn TA eH,sgn = d0 e1 + λ1 e2 with τ (e1 ) = 1/720,
τ (e2 ) = 5/720, and τ (eH,sgn ) = 1/120, taking traces against 1 and against TA yields:
d0 = det(A),

LH,sgn (A) =

τ (eH,sgn TA )
d0 + 5λ1
=
,
τ (eH,sgn )
6

CH,sgn (A) =

d20 + 5λ21
.
6

Substituting 5λ1 = 6LH,sgn (A) − d0 gives 30 CH,sgn (A) = 5d20 + (6LH,sgn (A) − d0 )2 , proving (30)
(Lean pgl25_spectral_quadratic_identity, verified on full-rank and singular test matrices in C14). Setting d0 = 0 immediately gives CH,sgn (A) = 65 LH,sgn (A)2 ; since LH,sgn (A) ≥
det(A) = 0 by Schur’s theorem [13] (and per(A)
p ≥ 0), taking nonnegative square roots yields
CH,sgn (A) ≤ per(A)2 ⇐⇒ LH,sgn (A) ≤ 5/6 per(A) (Lean pgl25_singular_threshold,
octahedron_pgl25_exact; Figure 3(b)).
Remark 6.2 (Exploratory Full-S6 Stress Audit (Non-Certified)). To test whether any counterexample to Conjecture 1.1 exists at order n = 6, we enumerated all 56 conjugacy classes
of subgroups of S6 (317 irreducible characters) and executed a batched sparse-matrix numerical sweep over random complex Wishart, low-rank (ranks 2–5), and symmetric-frame PSD
ensembles, followed by targeted L-BFGS-B optimization on S6 irreps and PGL2 (5) characters.
No violation of CH,χ (A) ≤ per(A)2 was observed anywhere at n = 6. This numerical sweep is
strictly exploratory and is not used in any proof above.

7

Open Problems and Conclusion

Our five theorems clarify the exact geometry of Lavi’s generalized quadratic permanent conjecture
beyond order five:
1. Operator-norm mechanisms (Permanent-on-Top) fail catastrophically for complex rank-2
PSD matrices—exponentially as (3/2)n/2 on rectangular shapes λ = (m, m) (Theorem 3.1)
and permanently from n = 8 onward even on the point-stabilizer coset / standard
representation λ = (n − 1, 1) (Theorem 5.1).
15


Figure 3: (a) Order-8 Gaussian-integer witness (Theorem 5.1): top standard-rep eigenvalue
λ1 (P |1⊥ )/ per ≈ 1.00442 > 1 and exact Z[i] Rayleigh quotient 1.00145 > 1, contrasted with
Lavi ratios CS8 ,(7,1) / per2 = 0.187 and maxj CKj ,1 / per2 = 0.394. (b) Exact feasible region of
p
Theorem 6.1 for exotic PGL2 (5) ≤ S6 , highlighting the singular threshold 5/6 ≈ 0.9129 and
exact octahedron point (0, 1/2).
2. Nevertheless, the 1/fλ Hilbert–Schmidt normalization in Lavi’s conjecture survives unconditionally for all complex rank-2 matrices on every rectangular shape λ = (m, m) (m ≥ 1)
and on fixed-excess shapes λ = (m + d, m) for all m ≥ m0 (d) (Theorem 4.2).
Four sharp open problems emerge directly from this work:
• Problem 1 (Full Order 6): Close Conjecture 1.1 for all 56 subgroup classes of S6
on arbitrary full-rank A ∈ H+
the exotic (PGL2 (5), sgn) case
6 (C). Theorem 6.1 reduces q

to bounding LPGL2 (5),sgn (A) inside the ellipse 6L ≤ det + 30 per2 −5 det2 (Figure 3(b)),
suggesting an intriguing target for exact SOS or analytic bounds.

• Problem 2 (Remaining Fixed-Excess Gaps): Close the small finite gaps m ∈ {3, 4}
(n ∈ {7, 9}) for d = 1 and m ∈ {2, 3, . . . , 7} (n ∈ {6, 8, . . . , 16}) for d = 2 on complex
rank-2 PSD matrices, for example via an improved higher-harmonic (ℓ = 4) equatorial
Donsker–Varadhan density or direct eigenvalue bounds on Mn,m (V ).
• Problem 3 (Small-r Two-Row Shapes on Rank 2): Prove CSn ,(n−r,r) (A) ≤ per(A)2
uniformly in n for fixed r ≥ 1 (starting with the standard representation r = 1, where
Theorem 5.1 rules out POT for n ≥ 8).
• Problem 4 (Higher Rank on Rectangular Shapes): Extend Theorem 4.2(a) beyond
rank 2 to arbitrary A ∈ H+
2m (C) on λ = (m, m), where ρ(m,m) (TA ) has rank ≥ 2 and
higher-rank Gaussian/Weingarten bounds are required.

Reproducibility and Formal Artifacts
All computational and formal artifacts accompanying this paper are released under open licenses
(MIT for code/Lean/certificates; CC-BY-4.0 for manuscript and figures):
• lean/LaviPermanents.lean: Pure Init-only Lean 4.36.0 formalization (zero external dependencies, compiled under -DwarningAsError=true), audited via #print axioms to confirm zero sorryAx, zero Classical.choice, zero Quot.sound, and zero native_decide.

16


• verify_zero_float.py and certificates/C01..C16.json + MANIFEST.json: Purestdlib exact-Q verifier with self-AST audit tuple (0,0,0,0) (zero float literals, zero
float() calls, zero limit_denominator calls, zero true-division operators /).
• tests/test_adversarial.py: 60 adversarial pytest checks (run with pytest -q -W
error), including negative red controls that deliberately perturb witnesses and thresholds
to confirm every certificate check catches violations.

References
[1] R. B. Bapat and V. S. Sunder, An extremal property of the permanent and the determinant,
Linear Algebra Appl. 76 (1986), 153–163.
[2] J. Chollet, Is there a permanental analogue to Oppenheim’s inequality?, Amer. Math.
Monthly 89 (1982), no. 1, 57–58.
[3] L. Eriksson, Unconditional resolution of the real rank-2 permanent-on-top conjecture via
SU(2) Clebsch–Gordan parity-involution matrix sum-of-squares, AIRR.SCIENCE record
ARR-2026-7GMYV3Z39S8FDBFR (10 December 2026).
[4] D. Kunisky, Lieb’s permanental dominance conjecture for immanants of all sufficiently large
orders, preprint (December 2026).
[5] Y. Lavi, A conjecture on the permanent of positive semidefinite matrices, preprint (2026),
doi:10.5281/zenodo.23001182.
[6] Y. Lavi, The generalized quadratic inequality for permanents through order five, preprint
(10 December 2026), doi:10.5281/zenodo.25072092.
[7] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), no. 2,
127–134.
[8] M.
Liu,
Permanent-on-top
doi:10.5281/zenodo.22950691.

bounds

in

order

four,

preprint

(2026),

[9] Z. Liu, Gram variance and permutation information in Chollet’s permanent inequality,
preprint (November 2026), doi:10.5281/zenodo.24423034.
[10] M. Marcus, The permanent analogue of the Hadamard determinant theorem, Bull. Amer.
Math. Soc. 69 (1963), 494–496.
[11] J. McBee, Lieb’s permanental dominance conjecture for all subgroups of S5 , preprint (2026),
doi:10.5281/zenodo.24596022.
[12] J. McBee, Lieb’s permanental dominance conjecture for all subgroups of S6 , preprint (2026),
doi:10.5281/zenodo.24633502.
[13] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.
[14] V. S. Shchesnovich, The permanent-on-top conjecture is false, Linear Algebra Appl. 490
(2016), 196–201.
[15] G. W. Soules, An approach to the permanental-dominance conjecture, Linear Algebra Appl.
201 (1994), 211–229.
[16] H. A. Tran, A simple counterexample for the permanent-on-top conjecture, Math. Inequal.
Appl. 25 (2022), no. 1, 1–16; arXiv:2101.03428.
17


[17] I. M. Wanless, Lieb’s permanental dominance conjecture, in The Physics and Mathematics
of Elliott Lieb, vol. 2, EMS Press, 2022, pp. 501–516.
[18] Y. Yu, Lieb’s permanental dominance conjecture for all subgroups of S5 , preprint (December
2026), doi:10.5281/zenodo.24764459.
[19] T. Zhang, A solution to Chollet’s permanent conjecture, preprint (December 2026),
arXiv:2612.07595.

18
