# Nonlinear Choi-Jamiolkowski Duality, Projective Unitary d-Designs, and Exponential Growth of the k-Positivity Threshold

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/](https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/ARR-2026-5B0SSE6BHG8F3AVS-v1.pdf](https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/ARR-2026-5B0SSE6BHG8F3AVS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5B0SSE6BHG8F3AVS` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Operator Algebras, Representation Theory, Quantum Information
- **Keywords:** nonlinear completely positive maps, Ando-Choi theorem, k-positivity threshold, Schur-Weyl duality, projective unitary d-designs, Heisenberg-Weyl basis, Littlewood-Richardson projection, algebraic Riemann curvature tensor, Schur multipliers, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265b0sse6bhg8f3avs.v1](https://n2t.net/ark:/77985/a1arr20265b0sse6bhg8f3avs.v1)

## How to Cite

> Lluis Eriksson (2026). Nonlinear Choi-Jamiolkowski Duality, Projective Unitary d-Designs, and Exponential Growth of the k-Positivity Threshold. AIRR.SCIENCE, ARR-2026-5B0SSE6BHG8F3AVS (v1). https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/

```bibtex
@article{arr_2026_5b0sse6bhg8f3avs,
  author  = {Lluis Eriksson},
  title   = {{Nonlinear Choi-Jamiolkowski Duality, Projective Unitary d-Designs, and Exponential Growth of the k-Positivity Threshold}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5B0SSE6BHG8F3AVS (v1)},
  url     = {https://airr.science/papers/ARR-2026-5B0SSE6BHG8F3AVS/},
}
```

## Abstract

By Choi's classical theorem (1975), a linear map Phi: M_n(C) -> M_m(C) is completely positive if and only if it is min(n,m)-positive; in particular, every positive linear functional (m=1) is automatically completely positive (K_Lin(n,1,1)=1). For nonlinear complex (holomorphic) homogeneous degree-d polynomial maps Phi(X) = Psi(X^{otimes d}) in the sense of Ando and Choi (1986), the optimal k-positivity threshold K_NL(n,m,d) exhibits radically different behavior. We establish five exact structural theorems across arbitrary dimensions n, m >= 1 and degrees d >= 1: (1) Universal Non-Covariant Equivalence and Projective Unitary d-Designs (Theorem 2.3): dropping all U(n)-covariance assumptions, we prove via Schur-Weyl duality and Peter-Weyl orthogonality on PSU(n) that Phi is NL-CP if and only if it is NL-k-P for k equal to the cardinality k_design(n,d) of any weighted projective unitary d-design in PSU(n), and equivalently iff Psi|_{A_{n,d}} is linearly CP on A_{n,d} = End_{S_d}((C^n)^{otimes d}) (zero non-covariant gap). For n=2 and all m >= 1, the chiral polyhedral groups A_4, S_4, A_5 subset PSU(2) give K_NL(2,m,2) <= 12, K_NL(2,m,3) <= 24, K_NL(2,m,4) <= 60, and K_NL(2,m,5) <= 60. (2) Non-Covariant Schur-Multiplied Quadratic Maps (Theorem 2.6): Phi_{M,alpha,beta}(X) = M o (alpha Tr(X) X + beta X^2) is NL-CP iff (alpha+beta)M >= 0 and (alpha-beta)M_{(-r,-r)} >= 0 for all 1 <= r <= n; thus M o ((Tr X)X - X^2) is NL-CP iff every (n-1)x(n-1) principal submatrix of M is PSD (admitting strictly indefinite Schur multipliers lambda_min(M) < 0 for every n >= 3), whereas M o X^2 is NL-CP iff M = 0. (3) Exact All-n, All-k Adjoint-Determinant Law (Theorem 3.2): Phi_{n,c}(X) = s_{(2,1^{n-2})}(X) - c det(X) is NL-k-P iff c <= max(0, (n^2 - k)/k), saturated at every k <= n^2 by the Heisenberg-Weyl basis in SU(n), proving K_NL(n,1,n) >= n^2 (breaking k=2n for all n >= 3). (4) Universal Box-Duality Polynomials and Exponential Explosion (Theorem 4.1 & Corollary 4.2): K_NL(n,1,rn) >= max_{mu subseteq (r^n)} d_mu(n) >= binom(n+r-1, r), yielding unbounded polynomial growth Omega_n(d^{n-1}) at fixed n (including K_NL(2,1,2r) >= r+1) and exponential explosion K_NL(n,1,n^2) >= binom(2n-1, n) >= 4^{n-1}/n. (5) Exact Algebraic Riemann Curvature Norm and K_NL(2,1,4) >= 5 (Theorem 5.1): all lower bounds unify under a single Littlewood-Richardson spectral invariant M_{mu,r}(R); for n=2, r=2 we prove M_{(2),2}(R) = sqrt(2(R-1)/(3R)) < sqrt(2/3) on S_{(2,2)}(C^R) for all R >= 2, proving s_{(4)} + s_{(3,1)} - (1/8) det^2 is NL-4-P yet not NL-CP (K_NL(2,1,4) >= 5 > 2n) with exact A_4 saturation c_*(12) = 0. All core algebraic, combinatorial, curvature-norm, projective-design, Heisenberg-Weyl, and indefinite Schur-multiplier identities are formally verified in standalone Lean 4.36.0 (30 theorems, zero sorry, zero Mathlib, core axioms only) alongside an AST-audited zero-float exact SymPy test suite (6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-5B0SSE6BHG8F3AVS v1 [Mathematics] 6 Dec 2026

Nonlinear Choi–Jamiołkowski Duality, Projective
Unitary d-Designs,
and Exponential Growth of the k-Positivity Threshold
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
By Choi’s classical theorem (1975), a linear map Φ : Mn (C) → Mm (C) is completely
positive if and only if it is min(n, m)-positive; in particular, every positive linear functional
(m = 1) is automatically completely positive (KLin (n, 1, 1) = 1). For nonlinear homogeneous
degree-d polynomial maps Φ(X) = Ψ(X ⊗d ) in the sense of Andô and Choi (1986), the optimal
k-positivity threshold KNL (n, m, d) exhibits radically different behavior. We establish five
exact structural theorems governing nonlinear k-positivity and complete positivity across
arbitrary dimensions n, m ≥ 1 and degrees d ≥ 1:
1. Universal Non-Covariant Equivalence and Projective Unitary d-Designs (Theorem 2.3): Dropping all U(n)-covariance assumptions, we prove via Schur–Weyl duality
and Peter–Weyl orthogonality on PSU(n) that Φ is nonlinearly completely positive (NLCP) if and only if it is NL-k-P for k equal to the cardinality of any weighted projective
unitary d-design in PSU(n), and equivalently if and only if Ψ|An,d is linearly completely
positive on An,d = EndSd ((Cn )⊗d ). There is zero non-covariant gap. Explicitly, for
all m ≥ 1, the chiral polyhedral groups A4 , S4 , A5 ⊂ PSU(2) yield KNL (2, m, 2) ≤ 12,
KNL (2, m, 3) ≤ 24, KNL (2, m, 4) ≤ 60, and KNL (2, m, 5) ≤ 60.
2. Classification of Non-Covariant Schur-Multiplied Quadratic Maps (Theorem 2.6): For every n ≥ 2, Hermitian M ∈ Mn (C), and α, β ∈ R, the map ΦM,α,β (X) =
M ◦ (α(Tr X)X + βX 2 ) is NL-CP if and only if (α + β)M ≥ 0 and (α − β)M(−r,−r) ≥ 0 for
all 1 ≤ r ≤ n. In particular, M ◦((Tr X)X −X 2 ) is NL-CP if and only if all (n−1)×(n−1)
principal submatrices of M are positive semidefinite, admitting strictly indefinite Schur
multipliers (λmin (M ) < 0) for every n ≥ 3.
3. Exact All-n, All-k Adjoint–Determinant Law (Theorem 3.2): For every n ≥ 2
and every k ≥ 1, the scalar degree-n polynomial Φn,c (X) = s(2,1n−2 ) (X) − c det(X) =

Vn−1
2
Tr(X) Tr(
X) − (c + 1) det(X) is NL-k-P if and only if c ≤ max 0, n k−k , with
exact saturation at every k ≤ n2 by the Heisenberg–Weyl unitary basis in SU(n). Thus
KNL (n, 1, n) ≥ n2 , breaking the quadratic threshold 2n for all n ≥ 3.
4. Box-Duality Polynomials and Exponential Explosion (Theorem 4.1): For every
n ≥ 2, r ≥ 1, and partition µ ⊆ (rn ) with box complement µ∨ and Schur dimension
D −k
Dµ = dµ (n), the polynomial sµ (X)sµ∨ (X)−(c+1) det(X)r is NL-k-P for all c ≤ µk yet

n+r−1
never NL-CP for c > 0. Consequently KNL (n, 1, rn) ≥ maxµ⊆(rn ) dµ (n) ≥
, giving
r
unbounded polynomial growth Ωn (dn−1 ) in fixed dimension (including KNL (2, 1, 2r) ≥
 4n−1
r + 1) and exponential explosion KNL (n, 1, n2 ) ≥ 2n−1
≥ n .
n
5. Exact Algebraic Riemann Curvature Norm and KNL (2, 1, 4) ≥ 5 (Theorem 5.1):
All lower bounds unify under a single spectral invariant Mµ,r (R) of the Littlewood–
Richardson projector Π(rn ) . For n = 2, r = 2, we prove the exact sharp identity
q
q
2
R
M(2),2 (R) = 2(R−1)
<
3R
3 on the algebraic Riemann curvature space S(2,2) (C ) for
all R ≥ 2, proving that s(4) (X) + s(3,1) (X) − 18 det(X)2 is NL-4-P yet not NL-CP
(KNL (2, 1, 4) ≥ 5 > 2n), while A4 saturates c∗ (12) = 0.

1


All core combinatorial, representation-theoretic, curvature-norm, projective-design, Heisenberg–
Weyl, and indefinite Schur-multiplier identities are formally verified in a standalone Lean 4.36.0
kernel suite (30 theorems, zero sorry, zero Mathlib dependencies, core axioms only) alongside
an AST-audited zero-float exact SymPy test suite.

MSC 2020: 46L07, 47B65, 15A45, 20C30, 81P45.
Keywords: nonlinear completely positive maps, Andô–Choi theorem, k-positivity threshold,
Schur–Weyl duality, projective unitary d-designs, Heisenberg–Weyl basis, Littlewood–Richardson
projection, algebraic Riemann curvature tensor.

1

Introduction

A central pillar of matrix analysis and quantum information theory is Choi’s characterization of
completely positive linear maps [6]: a linear map Φ : Mn (C) → Mm (C) is completely positive
(CP) if and only if its k-amplification idk ⊗Φ preserves positive semidefiniteness for k = min(n, m).
In particular, for scalar-valued linear functionals (m = 1), positivity (k = 1) already implies
complete positivity.
In their foundational 1986 paper, Andô and Choi [1] extended complete positivity to nonlinear
maps between C ∗ -algebras.
Definition 1.1 (Nonlinear k-positivity and complete positivity [1]). Let Φ : Mn (C) → Mm (C)
be a (not necessarily linear) map. For an integer k ≥ 1, the k-th entrywise block amplification
Φ(k) : Mk (Mn (C)) → Mk (Mm (C)) is defined by
k

Φ(k) [Xij ]ki,j=1 := Φ(Xij ) i,j=1 .


We say that Φ is nonlinearly k-positive (NL-k-P) if Φ(k) (X) ≥ 0 for every positive semidefinite
block matrix X = [Xij ]ki,j=1 ∈ Mk (Mn (C))+ , and nonlinearly completely positive (NL-CP) if Φ
is NL-k-P for all k ≥ 1.
When Φ : Mn (C) → Mm (C) is a complex (holomorphic) homogeneous polynomial map of
degree d ≥ 1 in the matrix entries {Xij } (i.e. excluding mixed (X, X) ∗-polynomials), every
such map admits a (non-unique) linearization Φ(X) = Ψ(X ⊗d ) for a linear map Ψ : Mn (C)⊗d →
Mm (C). Define the optimal homogeneous nonlinear k-positivity threshold:
(

)

every homogeneous degree-d NL-k-P
KNL (n, m, d) := inf k ≥ 1 :
.
map Φ : Mn (C) → Mm (C) is NL-CP

(1)

Notice that embedding scalar maps ϕ : Mn (C) → C into Mm (C) via Φ(X) = ϕ(X)E11 yields the
elementary monotonicity KNL (n, 1, d) ≤ KNL (n, m, d) for all m ≥ 1. For d = 1, Choi’s theorem
gives KNL (n, m, 1) = KLin (n, m, 1) = min(n, m), so KNL (n, 1, 1) = 1. For d ≥ 2, however, two
fundamental questions arise—highlighted in operator-algebraic positivity theory [1, 11, 2, 3, 4]
and recently sharpened in the context of Schur multipliers and quadratic maps [12, 7]:
(Q1) Finiteness and the non-covariant gap: Is KNL (n, m, d) < ∞ for all n, m, d ≥ 1?
Without U(n)-covariance (for example, for Schur-multiplied polynomial maps M ◦ P (X)),
does there exist any separation between NL-CP and linear complete positivity of Ψ
restricted to the tensor-power span An,d = span{X ⊗d }?
(Q2) Asymptotic growth of KNL (n, 1, d): Even for scalar-valued (m = 1) U(n)-invariant
homogeneous polynomials, how fast does KNL (n, 1, d) grow with the matrix size n and
the degree d? In particular, can KNL (n, 1, d) break linear-in-n thresholds such as k = 2n,
grow unboundedly with d in fixed dimension n = 2, or grow exponentially in n?
2


1.1

Overview of main results

We resolve both (Q1) and (Q2) completely. Our approach fuses five domains: Schur–Weyl duality
for polynomial representations [8, 9, 2], projective unitary d-designs from quantum information
theory [10, 13], the Heisenberg–Weyl unitary operator basis, Littlewood–Richardson box duality,
and the spectral geometry of the algebraic Riemann curvature tensor space S(2,2) (CR ).
• Answer to (Q1) (Theorems 2.3 and 2.6): We show that KNL (n, m, d) is always finite
and bounded above by the cardinality kdesign (n, d) of any finite weighted projective unitary
d-design in PSU(n), completely independent of the output dimension m and requiring no
U(n)-covariance. Moreover, NL-CP is equivalent to linear complete positivity of Ψ|An,d
(zero non-covariant gap). Applying this to non-covariant Schur-multiplied quadratic maps
M ◦(α(Tr X)X+βX 2 ) uncovers a striking phenomenon: for α+β = 0 (i.e. M ◦((Tr X)X−X 2 )),
complete positivity requires only that all (n − 1) × (n − 1) principal submatrices of M be
PSD, so strictly indefinite Schur multipliers generate NL-CP maps for every n ≥ 3.
• Answer to (Q2) (Theorems 3.2, 4.1, and 5.1): We introduce a unified spectral invariant
Mµ,r (R) of the rank-1 Littlewood–Richardson projector Π(rn ) : Sµ (CR )⊗Sµ∨ (CR ) → S(rn ) (CR )
that yields a master k-positivity inequality valid across all Gram ranks R ≥ 1. Evaluating
Mµ,r (R) in three regimes yields:
(a) Exact n2 law at degree d = n: M(1),1 (R) ≡ n−1/2 is constant in R, yielding the exact

2
threshold c∗ (n, k) = max 0, n k−k for s(2,1n−2 ) − c det, saturated by the Heisenberg–Weyl
basis at every k ≤ n2 (KNL (n, 1, n) ≥ n2 ).
(b) Universal polynomial and exponential explosion: The universal bound Mµ,r (R) ≤ 1
proves KNL (n, 1, rn) ≥ maxµ⊆(rn ) dµ (n) ≥ n+r−1
, giving Ωn (dn−1 ) growth in fixed
r

n−1
dimension n and exponential growth KNL (n, 1, n2 ) ≥ 2n−1
≥ 4n .
n
(c) Sharp algebraic curvature norm atqn = 2, d =q
4: For µ = (2), r = 2, we prove the exact
closed-form identity M(2),2 (R) =
A4 attains c∗ (12) = 0.

2(R−1)
<
3R

2
3 , showing KNL (2, 1, 4) ≥ 5 > 2n while

Table 1 and Figure 1 summarize the quantitative bounds established in this paper.
Table 1: Summary of exact bounds on the nonlinear k-positivity threshold KNL (n, m, d) proved
in this work.
Regime (n, m, d)

Bound on KNL (n, m, d)

Mechanism / Witness

Ref.

Linear (n, m, 1)
General (n, m, d)
n = 2, m ≥ 1, d = 2
n = 2, m ≥ 1, d = 3
n = 2, m ≥ 1, d = 4
n = 2, m ≥ 1, d = 5
n ≥ 2, m = 1, d = n
n ≥ 2, m = 1, d = rn
n = 2, m = 1, d = 2r
n ≥ 2, m = 1, d = n2

= min(n, m) (= 1 if m = 1)
≤ kdesign (n, d) (indep. of m)
4 ≤ KNL (2, 1, 2) ≤ KNL (2, m, 2) ≤ 12
≤ 24
5 ≤ KNL (2, 1, 4) ≤ KNL (2, m, 4) ≤ 60
≤ 60
2
≥ n2 (exact c∗ (n, k) = n k−k )
n+r−1
≥ maxµ⊆(rn ) dµ (n) ≥
r
≥ r + 1 (unbounded in d)
 4n−1
≥ 2n−1
≥ n
n

Choi’s theorem
Projective d-design in PSU(n)
HW W2 (LB); A4 ⊂ PSU(2) (UB)
Chiral octahedral S4 ⊂ PSU(2)
Curvature S(2,2) (LB); A5 (UB)
Chiral icosahedral A5 ⊂ PSU(2)
s(2,1n−2 ) − c det + HW Wn
Box-duality sµ sµ∨ − (c + 1) detr
s2(r) − (c + 1) detr
Diagonal box µ = (n) ⊆ (nn )

[6]
Thm. 2.3
Thms. 2.3, 3.2
Thm. 2.3
Thms. 2.3, 5.1
Thm. 2.3
Thm. 3.2
Thm. 4.1
Cor. 4.2
Cor. 4.2

3


log2 KNL (n, 1, d)
d = n2 : ≥

9

2n−1
n


≥ 4n−1 /n (Thm. 4.1)

7
d = n: ≥ n2 (Thm. 3.2)

5

k = 2n reference

3
1
2

3

4

5

6

d = 1: KLin = 1
7 n

Figure 1: Separation of scalar nonlinear k-positivity thresholds KNL (n, 1, d) (vertical axis ticks
show log2 K). Linear Choi theory collapses to KLin (n, 1, 1) = 1; degree-n adjoint–determinant
maps require KNL (n, 1, n) ≥ n2 (breaking k = 2n for all n ≥ 3); and diagonal degree-n2 boxduality polynomials explode exponentially as 2n−1
≥ 4n−1 /n.
n

2

Universal Non-Covariant Equivalence, Projective Unitary dDesigns, and Schur Multipliers

Let n, m, d ≥ 1 be integers, and let Sd act on (Cn )⊗d by permuting tensor factors. By Schur–Weyl
duality [8, 9], as a (U(n) × Sd )-bimodule,
(Cn )⊗d ∼
=

Sλ (Cn ) ⊗ Vλ ,

M

(2)

λ⊢d
ℓ(λ)≤n

where Sλ (Cn ) is the irreducible polynomial representation ρλ of U(n) of dimension dλ (n) =
dim Sλ (Cn ) (given by the hook-content formula) and Vλ is the irreducible Specht module of Sd .
Let
M
M


∼
An,d := EndSd (Cn )⊗d =
End Sλ (Cn ) ⊗ IVλ ∼
Mdλ (n) (C).
=
λ⊢d
ℓ(λ)≤n

λ⊢d
ℓ(λ)≤n

For any X ∈ Mn (C), the tensor power X ⊗d commutes with Sd and corresponds under this
L
isomorphism to λ ρλ (X).
Lemma 2.1 (Span of tensor powers and canonical linearization). For every n, d ≥ 1, spanC {X ⊗d :
X ∈ Mn (C)} = spanC {U ⊗d : U ∈ U(n)} = An,d . Consequently, every homogeneous degree-d
polynomial map Φ : Mn (C) → Mm (C) determines a unique linear map Ψ : An,d → Mm (C)
L
such that Φ(X) = Ψ(X ⊗d ) for all X ∈ Mn (C), with block decomposition Ψ = λ⊢d, ℓ(λ)≤n Ψλ ,
Ψλ : Mdλ (n) (C) → Mm (C), and Choi blocks
(λ)

CΨ :=

dλ (n)

X

(λ)

(λ) 

Eab ⊗ Ψλ Eab

∈ Mdλ (n) (Mm (C)).

a,b=1

Proof. Because U(n) is Zariski-dense in Mn (C) (the Lie algebra u(n) spans Mn (C) over C) and
X 7→ X ⊗d is polynomial, spanC {X ⊗d : X ∈ Mn (C)} = spanC {U ⊗d : U ∈ U(n)}. The latter
is a finite-dimensional unital ∗-subalgebra of End((Cn )⊗d ) whose commutant is the image of
C[Sd ] in End((Cn )⊗d ) by Schur–Weyl duality; by von Neumann’s bicommutant theorem, it
equals EndSd ((Cn )⊗d ) = An,d . Uniqueness of Ψ on An,d and its block decomposition follow from
semisimplicity of An,d .
4


Definition 2.2 (Weighted projective unitary d-design). A finite weighted ensemble D =
P
{(wr , [Ur ])}kr=1 with wr > 0, kr=1 wr = 1, and Ur ∈ SU(n) is a weighted projective unitary
d-design in PSU(n) = U(n)/U(1) if for all λ, µ ⊢ d with ℓ(λ), ℓ(µ) ≤ n and all matrix indices
a, b ∈ {1, . . . , dλ (n)}, c, e ∈ {1, . . . , dµ (n)},
k
X

wr ρλ (Ur )a,b ρµ (Ur )c,e =

r=1

Z
U(n)

ρλ (U )a,b ρµ (U )c,e dU =

δλ,µ δa,c δb,e
.
dλ (n)

(3)

Let kdesign (n, d) denote the minimum cardinality k of a weighted projective unitary d-design in
PSU(n).
Note that the right-hand side of (3) is well-defined on PSU(n) for two structural reasons:
(i) For every λ, µ ⊢ d with ℓ(λ), ℓ(µ) ≤ n, the restrictions ρλ |SU(n) and ρµ |SU(n) are isomorphic
if and only if λi −µi = c is constant for i = 1, . . . , n; summing over i yields 0 = d−d = nc, so
c = 0 and λ = µ. Thus {ρλ |SU(n) } are pairwise non-isomorphic irreducible representations
of SU(n).
(ii) Every central element eiϕ In ∈ U(n) acts on ρλ as eidϕ independently of λ ⊢ d, so ρλ (eiϕ U )⊗
L
ρµ (eiϕ U ) = ρλ (U ) ⊗ ρµ (U ). Hence the entire representation λ,µ⊢d ρλ ⊗ ρµ descends
faithfully to PSU(n).
By the existence of finite cubature rules on compact connected manifolds [14] (and explicit
unitary d-design constructions [10, 13]), kdesign (n, d) < ∞ for all n, d ≥ 1.
Theorem 2.3 (Universal Non-Covariant Nonlinear Choi–Jamiołkowski Equivalence). Let
n, m, d ≥ 1, let Φ : Mn (C) → Mm (C) be any homogeneous degree-d polynomial map (with
no U(n)-covariance assumption), and let Ψ : An,d → Mm (C) be its unique linearization from
Lemma 2.1. The following five statements are equivalent:
(1) Φ is NL-CP;
(2) Φ is NL-k-P for k = kdesign (n, d);
(λ)
(3) CΨ ≥ 0 for every partition λ ⊢ d with ℓ(λ) ≤ n;
(4) Ψ : An,d → Mm (C) is linearly completely positive;
⊗d ) for some linearly completely positive map Ψ
e
e : Mn (C)⊗d → Mm (C).
(5) Φ(X) = Ψ(X
In particular, KNL (n, m, d) ≤ kdesign (n, d) independently of m, and there is zero gap between
NL-CP and linear complete positivity on An,d . Moreover, for n = 2 and every output dimension
∼ PSU(2) establish the explicit
m ≥ 1, the chiral polyhedral subgroups A4 , S4 , A5 ⊂ SO(3) =
uniform upper bounds
KNL (2, m, 2) ≤ 12,

KNL (2, m, 3) ≤ 24,

KNL (2, m, 4) ≤ 60,

KNL (2, m, 5) ≤ 60. (4)

Proof. (1) ⇒ (2) is immediate from Definition 1.1.
(2) ⇒ (3): Let D = {(wr , [Ur ])}kr=1 be a weighted projective unitary d-design in PSU(n)
of cardinality k = kdesign (n, d) with Ur ∈ SU(n). Consider the k × k block Gram matrix
X = [Xrs ]kr,s=1 ∈ Mk (Mn (C)) defined by Xrs := Ur∗ Us . Writing U = [U1 , . . . , Uk ] ∈ Mn×kn (C),
we have X = U∗ U ≥ 0. Fix any λ ⊢ d with ℓ(λ) ≤ n and arbitrary vectors y1 , . . . , ydλ (n) ∈ Cm ,
d (n)

λ
forming y = (ya )a=1
∈ Cdλ (n) ⊗ Cm . Define test vectors v1 , . . . , vk ∈ Cm by

dλ (n)

vr := wr

X

ρλ (Ur )1,a ya

(r = 1, . . . , k).

a=1

Using Φ(Ur∗ Us ) =

P Pdµ (n)
µ

Pdµ (n)
(µ)
∗
∗
p,q=1 ρµ (Ur Us )p,q Ψµ (Epq ) and ρµ (Ur Us )p,q =
l=1 ρµ (Ur )l,p ρµ (Us )l,q ,

5


with inner products linear in the second argument, we evaluate:
k
X

⟨vr , Φ(Xrs )vs ⟩ =

r,s=1

µ (n) dλ (n)
X dX
X

k
X

µ p,q,l=1 a,b=1

r=1

×

!

wr ρλ (Ur )1,a ρµ (Ur )l,p

k
X

!
(µ)
ws ρλ (Us )1,b ρµ (Us )l,q ⟨ya , Ψµ (Epq
)yb ⟩.

s=1

Applying (3) to both parenthesized sums collapses the sum over µ, l, p, q identically to µ = λ,
l = 1, p = a, q = b, yielding
k
X

d (n)

⟨vr , Φ(Xrs )vs ⟩ =

r,s=1

λ
X
1
1
(λ)
(λ)
⟨ya , Ψλ (Eab )yb ⟩ =
y, CΨ y .
2
dλ (n) a,b=1
dλ (n)2

(5)
(λ)

Since Φ is NL-k-P and X ≥ 0, the left-hand side of (5) is non-negative for all y, hence CΨ ≥ 0.
(3) ⇔ (4) is Choi’s theorem [6] applied to each simple summand Mdλ (n) (C) of An,d .
(4) ⇒ (5): Define the Sd -twirling conditional expectation E : Mn (C)⊗d → An,d by E(T ) :=
1 P
∗
π∈Sd Pπ T Pπ , where Pπ permutes tensor factors. Then E is linearly CP and fixes An,d
d!
⊗d ) = Ψ(X ⊗d ) = Φ(X).
e := Ψ ◦ E is linearly CP on Mn (C)⊗d and satisfies Ψ(X
e
pointwise, so Ψ
(5) ⇒ (1): Given any k ≥ 1 and any PSD block matrix X = [Xij ]ki,j=1 ≥ 0, write its Gram
⊗d
⊗d k
∗
factorization Xij = A∗i Aj with Ai ∈ MR×n (C). Then Xij⊗d = (A⊗d
i ) (Aj ), so [Xij ]i,j=1 ∈
⊗d k
e is linearly CP, Φ(k) (X) = (id ⊗ Ψ)([X
e
Mk (Mn (C)⊗d )+ . Since Ψ
k
ij ]i,j=1 ) ≥ 0.
Finally, to prove (4) for n = 2, observe that for any λ = (d − r, r), µ = (d − s, s) ⊢ d,
ρλ |SU(2) ∼
= V(d−2r)/2 and ρµ |SU(2) ∼
= V(d−2s)/2 , so the tensor product ρλ ⊗ ρµ decomposes over
∼
PSU(2) = SO(3) into integer-spin irreps Vj with 0 ≤ j ≤ d. For any finite subgroup G ⊂ SO(3),
(j)
1 P
the group average PG = |G|
g∈G πj (g) is the orthogonal projector onto the G-invariant
(j)

(j)

1
subspace VjG , so PG = 0 ⇐⇒ Tr(PG ) = |G|
g∈G χj (g) = 0. Therefore G ⊂ SO(3) is an
P
unweighted projective unitary d-design if and only if g∈G χj (g) = 0 for every 1 ≤ j ≤ d. Using
the Chebyshev recurrence χ0 = 1, χ1 (θ) = 1 + 2 cos θ, χj+1 (θ) = 2 cos θ χj (θ) − χj−1 (θ) across
the conjugacy classes of A4 (order 12), S4 (order 24), and A5 (order 60):
1 P
• For A4 : 12
g∈A4 χj (g) = (1, 0, 0, 1) for j = 0, 1, 2, 3 (exact 2-design, sharp failure at
d = 3);
1 P
• For S4 : 24
g∈S4 χj (g) = (1, 0, 0, 0, 1) for j = 0, 1, 2, 3, 4 (exact 3-design, sharp failure at
d = 4);
1 P
• For A5 : 60
g∈A5 χj (g) = (1, 0, 0, 0, 0, 0, 1) for j = 0, . . . , 6 (exact 5-design, sharp failure
at d = 6).
All three exact character tables (and direct entrywise Peter–Weyl orthogonality on A4 and S4 )
are verified without floating-point arithmetic in Lean 4 and SymPy, yielding (4).

P

Remark 2.4 (Relation to Beltiţă–Neeb [2, 3] and Andô–Choi [1]). Andô and Choi [1] decomposed
general analytic NL-CP maps into compressions of linear CP maps on infinite symmetric Fock
spaces, and Beltiţă–Neeb [2, 3] developed Schur–Weyl duality and dilation theory for nonlinear
completely positive maps on involutive algebras; in particular, the equivalences (1) ⇔ (4) ⇔ (5)
specialize their factorization framework to finite-dimensional homogeneous polynomials. The
core new structural theorem here is the finite-level collapse (2) ⇒ (3): a single Gram test
matrix of size k = kdesign (n, d) built from any weighted projective unitary d-design in PSU(n)
(λ)
already enforces complete positivity of every Choi block CΨ with zero cross-block leakage, zero
dependence on m, and zero non-covariant gap.
Corollary 2.5 (Scalar U(n)-invariant polynomials and Schur positivity). Let Φ(X) = λ⊢d, ℓ(λ)≤n cλ sλ (X)
be a U(n)-invariant homogeneous degree-d scalar polynomial on Mn (C), where sλ (X) = Tr(ρλ (X))
is the Schur polynomial. Then Φ is NL-CP if and only if cλ ≥ 0 for every λ ⊢ d with ℓ(λ) ≤ n.
P

6


λ cλ Tr(ρλ (X)), each linear block Ψλ : Mdλ (n) (C) → C is Ψλ (T ) = cλ Tr(T ),
(λ)
whose Choi matrix is CΨ = cλ Idλ (n) . By Theorem 2.3, Φ is NL-CP iff cλ Idλ (n) ≥ 0 for all λ, i.e.

Proof. For Φ(X) =

P

cλ ≥ 0 for all λ.

2.1

Complete classification of non-covariant Schur-multiplied quadratic maps

Motivated by the interplay between Schur multipliers and nonlinear complete positivity [5, 7], we
apply Theorem 2.3 to non-covariant quadratic maps obtained by Hadamard-multiplying a U(n)covariant quadratic map by a fixed matrix M ∈ Mn (C). For Hadamard powers ΦM (X) = M ◦X ◦d ,
testing X = Jn (k = 1) immediately gives NL-1-P ⇐⇒ M ≥ 0 ⇐⇒ NL-CP (by the Schur
product theorem [5]). For non-entrywise quadratic maps, the picture is far richer.
Theorem 2.6 (Non-covariant Schur-multiplied quadratic maps). Let n ≥ 2, let M ∈ Mn (C) be
Hermitian, and let α, β ∈ R. Define the homogeneous quadratic map ΦM,α,β : Mn (C) → Mn (C)
by

ΦM,α,β (X) := M ◦ α(Tr X)X + βX 2 .
Then ΦM,α,β is NL-CP if and only if both of the following hold:
(α + β)M ≥ 0

(α − β)M(−r,−r) ≥ 0

and

for every r ∈ {1, . . . , n},

(6)

where M(−r,−r) ∈ Mn−1 (C) denotes the principal submatrix obtained by deleting row r and
column r.
In particular:
(i) If α + β > 0 and α − β ≥ 0 (for example M ◦ (Tr X)X and M ◦ ((Tr X)X + X 2 )), then
ΦM,α,β is NL-CP ⇐⇒ M ≥ 0.
(ii) If α + β = 0 and α − β > 0, i.e. ΦM (X) = M ◦ ((Tr X)X − X 2 ) (up to positive scalar),
then ΦM is NL-CP if and only if every (n − 1) × (n − 1) principal submatrix of M is
positive semidefinite. For every n ≥ 3, there exist strictly indefinite Hermitian matrices M
(λmin (M ) < 0) for which ΦM is NL-CP; explicitly, for n = 3 and M (t) = (1 − t)I3 + tJ3
with t = − 34 , λmin (M ) = − 12 < 0 yet ΦM is NL-CP.
(iii) If α + β > 0 and α − β < 0 (in particular M ◦ X 2 , where α = 0, β = 1), then (6) forces both
M ≥ 0 and −M(−r,−r) ≥ 0 for every r, whence ΦM,α,β is NL-CP ⇐⇒ M = 0 (reflecting
that X 7→ X 2 is not NL-CP for n ≥ 2).
∼ End(Sym2 (Cn )) ⊕ End(V2 (Cn )). Identifying Sym2 (Cn ) and V2 (Cn )
Proof. For d = 2, An,2 =
with the spaces of symmetric and skew-symmetric n × n matrices equipped with the Frobenius
V
inner product, let {Sa } and {Aa } be real orthonormal bases of Sym2 (Cn ) and 2 (Cn ). For any
T ∈ Mn (C)⊗2 , the quadratic map ΦM,α,β (X) = Ψ(X ⊗2 ) acts entrywise as
Ψ(T )p,q = Mp,q

n 
X


α T(p,r),(q,r) + β T(p,r),(r,q) .

r=1

When T = |Sa ⟩⟨Sb | ∈ End(Sym2 (Cn )), symmetry (Sb )r,q = (Sb )q,r collapses the two terms
P
into (α + β) nr=1 (Sa )p,r (Sb )q,r . Hence for any vector w = (wa,p ) ∈ Sym2 (Cn ) ⊗ Cn , defining
P
n
the symmetric matrix Wp :=
a wa,p Sa for each p ∈ {1, . . . , n} and vectors zr ∈ C by
(zr )p := (Wp )p,r , we obtain
(Sym2 )

w, CΨ

w

= (α + β)

n
X

z∗r M zr .

r=1

Conversely, given arbitrary vectors z1 , . . . , zn ∈ Cn , choosing Wp :=

Epr +Erp
r=1 (zr )p 1+δpr

Pn

∈

Sym (Cn ) yields (Wp )p,r = (zr )p for all p, r. Thus the map w 7→ (z1 , . . . , zn ) is surjective onto
(Sym2 )
(Cn )n , and CΨ
≥ 0 ⇐⇒ (α + β)M ≥ 0.
2

7


Similarly, on 2 (Cn ), skew-symmetry (Ab )r,q = −(Ab )q,r gives the factor (α − β): setting
P
V
Wp := a wa,p Aa ∈ 2 (Cn ) and (zr )p := (Wp )p,r yields
V

V2

(
w, CΨ

)

w

= (α − β)

n
X

z∗r M zr .

r=1

Because Wp is skew-symmetric, (zr )r = (Wr )r,r = 0 identically; conversely, given any z1 , . . . , zn ∈
P
V
Cn with (zr )r = 0, choosing Wp := r̸=p (zr )p (Epr − Erp ) ∈ 2 (Cn ) achieves (Wp )p,r = (zr )p for
V2

(

)

all p ̸= r. Hence CΨ
≥ 0 ⇐⇒ (α − β)M(−r,−r) ≥ 0 for every r ∈ {1, . . . , n}. Theorem 2.3
concludes the proof of (6).


1
1
For (ii), when n ≥ 3, consider M (t) = (1 − t)In + tJn with t ∈ − n−2
: its minimum
, − n−1
eigenvalue is 1 + (n − 1)t < 0, whereas every (n − 1) × (n − 1) principal submatrix has eigenvalues
1 − t > 0 and 1 + (n − 2)t ≥ 0. At n = 3, t = − 34 , λmin (M ) = − 12 < 0 while every 2 × 2 principal
submatrix has eigenvalues 14 , 47 > 0. (In the degenerate case n = 2, (Tr X)X − X 2 = det(X)I2 is
diagonal, so only the diagonal entries M11 , M22 ≥ 0 enter ΦM .)

3

A Master Spectral Invariant and the Exact All-n, All-k Adjoint–
Determinant Law

We now turn to (Q2): proving sharp lower bounds on KNL (n, 1, d) for scalar U(n)-invariant
homogeneous polynomials. The unifying mechanism behind Theorems 3.2, 4.1, and 5.1 is a
single Littlewood–Richardson spectral invariant.

3.1

The master box-duality inequality

Fix n ≥ 2, r ≥ 1, and a partition µ = (µ1 , . . . , µn ) contained in the n × r rectangle (rn ), i.e.
r ≥ µ1 ≥ · · · ≥ µn ≥ 0. Its box complement is the partition µ∨ := (r − µn , . . . , r − µ1 ) ⊆ (rn ).
By Littlewood–Richardson duality, dµ∨ (n) = dµ (n) =: Dµ , and in the tensor product of Weyl
modules for any R ≥ n, the rectangular module S(rn ) (CR ) occurs with multiplicity exactly 1
inside Sµ (CR ) ⊗ Sµ∨ (CR ):
sµ (X) sµ∨ (X) = det(X)r +

cνµ,µ∨ sν (X),

X
ν⊢rn, ℓ(ν)≤n
ν̸=(rn )

where all Littlewood–Richardson coefficients cνµ,µ∨ are non-negative integers.
(R)

Let Π(rn ) : Sµ (CR ) ⊗ Sµ∨ (CR ) → S(rn ) (CR ) denote the unique (up to unit phase) U(R)(R)

equivariant orthogonal projection (partial isometry with (Π(rn ) )∗ isometric). For any unit vector
(R)

ξ ∈ S(rn ) (CR ), its image Ψξ := (Π(rn ) )∗ (ξ) ∈ Sµ (CR ) ⊗ Sµ∨ (CR ) has Hilbert–Schmidt norm
∥Ψξ ∥2 = 1 and defines a linear operator Φξ : Sµ∨ (CR )∗ → Sµ (CR ). Define the Littlewood–
Richardson spectral constant
Mµ,r (R) :=

sup

ξ∈S(rn ) (CR )

∥Φξ ∥op =

sup

u∈Sµ (CR ), v∈Sµ∨ (CR )

∥ξ∥2 =1

(R)

Π(rn ) (u ⊗ v) 2 .

(7)

∥u∥2 =∥v∥2 =1

−1/2

Observe that Dµ
≤ Mµ,r (R) ≤ 1 for all R ≥ n: the upper bound holds because ∥Φξ ∥op ≤
PDµ
ea
∥Φξ ∥HS = 1, while at R = n, Ψξ is the unique SU(n)-invariant singlet ωn = √1
a=1 ua ⊗ u
Dµ

−1/2
−1/2
with all Dµ singular values equal to Dµ , giving Mµ,r (n) = Dµ .

8


Proposition 3.1 (Master Box-Duality k-Positivity Inequality). Let n ≥ 2, r ≥ 1, µ ⊆ (rn ),
and k ≥ 1. For every PSD block matrix X = [Xij ]ki,j=1 ∈ Mk (Mn (C))+ of Gram rank R =
rank(X) ≥ n and every vector v = (v1 , . . . , vk ) ∈ Ck ,
k
X

v̄i vj sµ (Xij ) sµ∨ (Xij ) ≥

i,j=1

k
X
Dµ
v̄i vj det(Xij )r .
k Mµ,r (R)2 i,j=1

(8)

(If R < n, then det(Xij ) = 0 for all i, j, and the left-hand side of (8) is non-negative.)
∗ := sup
Consequently, letting Mµ,r
R≥n Mµ,r (R) ≤ 1, the scalar degree-rn polynomial
Φµ,c (X) := sµ (X) sµ∨ (X) − (c + 1) det(X)r =

cνµ,µ∨ sν (X) − c det(X)r

X
ν̸=(rn )
D

is not NL-CP for any c > 0, yet is NL-k-P for every c ≤ (M ∗ µ)2 k − 1.
µ,r

Proof. Write the Gram factorization Xij = A∗i Aj with Ai ∈ Hom(Cn , CR ). If R < n, every Xij
is singular, so det(Xij ) = 0 while [sµ (Xij )sµ∨ (Xij )] is the Hadamard product of two PSD Gram
matrices [⟨Sµ (Ai ), Sµ (Aj )⟩HS ] and [⟨Sµ∨ (Ai ), Sµ∨ (Aj )⟩HS ].
Assume R ≥ n. Let H1 := Hom(Sµ (Cn ), Sµ (CR )) and H2 := Hom(Sµ∨ (Cn ), Sµ∨ (CR )) with
Hilbert–Schmidt inner products, and form the tensor
K :=

k
X

vi Sµ (Ai ) ⊗ Sµ∨ (Ai ) ∈ H1 ⊗ H2 .

i=1

Viewed as a C-linear operator K : H2∗ → H1 , K has rank(K) ≤ k and squared Hilbert–Schmidt
norm
k
X

∥K∥2HS =

v̄i vj Tr Sµ (A∗i Aj ) Tr Sµ∨ (A∗i Aj ) =


i,j=1

k
X

v̄i vj sµ (Xij ) sµ∨ (Xij ).

i,j=1

Fix a unit generator edet ∈ S(rn ) (Cn ) ∼
= C, so that ⟨S(rn ) (Ai )edet , S(rn ) (Aj )edet ⟩ = det(A∗i Aj )r =
r
det(Xij ) and therefore
k
X

k
X

v̄i vj det(Xij )r =

i,j=1

2

vi S(rn ) (Ai )edet .
2

i=1

If this norm is 0, (8) holds trivially; otherwise let ξ ∈ S(rn ) (CR ) be the unit vector parallel
P
to ki=1 vi S(rn ) (Ai )edet . Note that the standard coordinate isometry ι : Cn ,→ CR induces
isometric embeddings of the Weyl modules Sµ (Cn ) ,→ Sµ (CR ), Sµ∨ (Cn ) ,→ Sµ∨ (CR ), and
S(rn ) (Cn ) ,→ S(rn ) (CR ), and the entire highest-weight space of GLR -weight (rn , 0R−n ) inside
Sµ (CR ) ⊗ Sµ∨ (CR ) lies inside Sµ (Cn ) ⊗ Sµ∨ (Cn ). Consequently, the isometric normalization of
(R)
Π(rn ) is independent of R ≥ n, and by GL-naturality of the Littlewood–Richardson projector
under linear maps Ai : Cn → CR ,
(R)

S(rn ) (Ai )edet = Π(rn ) ◦ Sµ (Ai ) ⊗ Sµ∨ (Ai ) ωn ,


PDµ
ea ∈ Sµ (Cn ) ⊗ Sµ∨ (Cn ). Under the canonical
a=1 ua ⊗ u
Dµ


identification H1 ⊗ H2 ∼
= Sµ (CR ) ⊗ Sµ∨ (CR ) ⊗ Sµ (Cn )∗ ⊗ Sµ∨ (Cn )∗ , form the tensor Uξ :=
Ψξ ⊗ ωn ∈ H1 ⊗ H2 . Viewed as a C-linear operator Uξ : H2∗ → H1 , Uξ factors as the tensor
(n)

where ωn := (Π(rn ) )∗ (edet ) = √1

9


product Uξ = Φξ ⊗ Ωn , where Ωn : Sµ∨ (Cn ) → Sµ (Cn )∗ has all Dµ singular values equal to
−1/2
Dµ . Therefore, by multiplicativity of the operator norm under tensor products,
∥Φξ ∥op
Mµ,r (R)
p
≤ p
.
Dµ
Dµ

∥Uξ ∥op = ∥Φξ ∥op ∥Ωn ∥op =
On the other hand,
⟨Uξ , K⟩HS =

k
X

vi Ψξ , (Sµ (Ai ) ⊗ Sµ∨ (Ai ))ωn

i=1

=

k
X

vi ξ, S(rn ) (Ai )edet =

i=1

k
X

vi S(rn ) (Ai )edet .
2

i=1

Since rank(K) ≤ k, von Neumann’s trace inequality and Cauchy–Schwarz on the singular values
of K give
√
k
X
Mµ,r (R) k
p
∥K∥HS .
vi S(rn ) (Ai )edet
= |⟨Uξ , K⟩HS | ≤ ∥Uξ ∥op ∥K∥1 ≤
2
Dµ
i=1
Squaring both sides yields (8). Finally, Φµ,c has coefficient −c < 0 on s(rn ) = detr , so by
Corollary 2.5 it is never NL-CP for c > 0.

3.2

The exact all-n, all-k adjoint–determinant law

Setting r = 1 and µ = (1) in Proposition 3.1 gives µ∨ = (1n−1 ), D(1) = n, and the Pieri
V
identity s(1) (X)s(1n−1 ) (X) = Tr(X) Tr( n−1 X) = s(2,1n−2 ) (X) + det(X). Crucially, in the
exterior-algebra regime r = 1, the spectral constant M(1),1 (R) is completely independent of R.
Theorem 3.2 (Exact All-n, All-k Adjoint–Determinant Law). For every n ≥ 2 and every k ≥ 1,
the scalar U(n)-invariant degree-n polynomial
Φn,c (X) := s(2,1n−2 ) (X) − c det(X) = Tr(X) Tr

n−1
^

!

X

− (c + 1) det(X) : Mn (C) → C

satisfies the exact characterization
Φn,c is NL-k-P

n2 − k
c ≤ max 0,
k

⇐⇒

!

(9)

.

In particular, Φn,1/(n2 −1) is NL-(n2 − 1)-P yet not NL-CP, proving
KNL (n, 1, n) ≥ n2

for every n ≥ 2,

which strictly exceeds the quadratic threshold 2n for every n ≥ 3.
Proof. Step 1: Exact R-independence of M(1),1 (R). For µ = (1) and µ∨ = (1n−1 ), the orthogonal
(R)

projector Π(1n ) : CR ⊗

Vn−1

(CR ) →

Vn

(R)

(CR ) is given on pure tensors by Π(1n ) (u ⊗ z) = √1n u ∧ z.

Indeed, on the standard orthonormal bases {ei } of CR and {eJ : |J| = n − 1} of n−1 (CR ), each
V
basis vector eI ∈ n (CR ) (|I| = n) arises from exactly n orthogonal pairs (ei , eI\{i} ) with signs
V

(R)

±1, so (Π(1n ) )∗ (eI ) = √1n

a−1 e ⊗ e
ia
I\{ia } is isometric.
a=1 (−1)
V
n−1
Now let u ∈ CR and z ∈
(CR ) be unit vectors. By U(R)-invariance we may rotate

Pn

so that u = e1 . Decomposing z = e1 ∧ z ′ + z ′′ orthogonally with z ′′ ∈
∥z ′ ∥22 + ∥z ′′ ∥22 = ∥z∥22 = 1 and u ∧ z = e1 ∧ z ′′ , whence

Vn−1 ⊥
(e1 ), we have

1
1
1
(R)
Π(1n ) (u ⊗ z) 2 = √ ∥e1 ∧ z ′′ ∥2 = √ ∥z ′′ ∥2 ≤ √ .
n
n
n
10


∗
Thus M(1),1 (R) = √1n for every R ≥ n. Substituting D(1) = n and M(1),1
= n−1/2 into
2

n
Proposition 3.1 proves that Φn,c is NL-k-P whenever c ≤ (1/n)k
− 1 = n k−k (and for c ≤ 0, Φn,c
is NL-CP by Corollary 2.5).
Step 2: Exact saturation at every k ≤ n2 via Heisenberg–Weyl. Let ω = e2πi/n and
define the cyclic shift and clock unitaries Xn ej = ej+1 mod n and Zn ej = ω j ej in U(n). Since
det(Xn ) = det(Zn ) = (−1)n−1 , setting η = 1 for odd n and η = eiπ/n for even n yields
SU(n) matrices Ua,b := (ηXn )a (ηZn )b for 0 ≤ a, b ≤ n − 1. This n2 -element Heisenberg–
Weyl basis Wn ⊂ SU(n) satisfies det(Ui∗ Uj ) = 1 and the exact Hilbert–Schmidt orthogonality
relation Tr(Ui∗ Uj ) = n δi,j for all i, j ∈ {1, . . . , n2 }. Because W = Ui∗ Uj ∈ SU(n) satisfies
V
Tr( n−1 W ) = Tr(W −1 ) = Tr(W ), we obtain identically

Tr(Ui∗ Uj ) Tr

n−1
^

!

(Ui∗ Uj )

= | Tr(Ui∗ Uj )|2 = n2 δi,j .

Choosing any k ≤ n2 distinct elements U1 , . . . , Uk ∈ Wn and forming the PSD Gram matrix
Xij = Ui∗ Uj , we get
2
Φ(k)
n,c (X) = n Ik − (c + 1)Jk ,
whose eigenvalues are n2 (multiplicity k − 1) and n2 − (c + 1)k (on the all-ones vector 1k ). Hence
2
(k)
Φn,c (X) ≥ 0 ⇐⇒ n2 − (c + 1)k ≥ 0 ⇐⇒ c ≤ n k−k . For k ≥ n2 , including all n2 elements of
Wn forces c ≤ 0, completing the proof of (9).

4

Universal Box-Duality Polynomials and Exponential Explosion
of KNL (n, 1, d)

∗ ≤ 1 yields immediate, unCombining Proposition 3.1 with the trivial universal bound Mµ,r
conditional polynomial and exponential lower bounds on KNL (n, 1, d) for arbitrary degrees
d = rn.

Theorem 4.1 (Universal Box-Duality Lower Bound). For every n ≥ 2, every r ≥ 1, and
every partition µ ⊆ (rn ) with Schur dimension Dµ = dµ (n), the scalar degree-rn polynomial
D −k
Φµ,c (X) = sµ (X)sµ∨ (X) − (c + 1) det(X)r is NL-k-P for all c ≤ µk yet not NL-CP for any
c > 0. Consequently,
n+r−1
.
r
!

KNL (n, 1, rn) ≥ maxn dµ (n) ≥ d(r) (n) =
µ⊆(r )

(10)

Proof. Because ∥Φξ ∥op ≤ ∥Φξ ∥HS = ∥ξ∥2 = 1 for every R ≥ n and every unit ξ ∈ S(rn ) (CR ), we
Dµ −k
∗ ≤ 1. Proposition 3.1 therefore shows that Φ
have Mµ,r
µ,c is NL-k-P whenever c ≤
k . For
1
n
any µ ⊆ (r ) with Dµ ≥ 2, taking k = Dµ − 1 and c = Dµ −1 > 0 produces an NL-(Dµ − 1)-P
homogeneous degree-rn scalar polynomial that is not NL-CP; hence KNL (n, 1, rn) > Dµ − 1, i.e.
KNL (n, 1, rn) ≥ Dµ . Choosing µ = (r) ⊆ (rn ) gives d(r) (n) = dim Symr (Cn ) = n+r−1
.
r
Corollary 4.2 (Unbounded degree growth and exponential
explosion in n). (i) Fixed n ≥

2, growing degree d = rn: KNL (n, 1, rn) ≥ n+r−1
=
Ωn (dn−1 ). In particular, even for
r
2 × 2 scalar polynomials, KNL (2, 1, 2r) ≥ r + 1 grows unboundedly with the degree d = 2r.
(ii) Diagonal degree d = n2 (r = n): For every n ≥ 2,
KNL (n, 1, n ) ≥
2

2n − 1
n

!

≥

4n−1
.
n

Explicitly, for n = 2, 3, 4, 5, 6, 7, 8, KNL (n, 1, n2 ) ≥ 3, 10, 35, 126, 462, 1716, 6435.
11


Proof. Part (i) is immediate from Theorem 4.1 with µ = (r) (d(r) (2) = r + 1). For (ii),


setting r = n gives KNL (n, 1, n2 ) ≥ 2n−1
. By the exact absorption recurrence (n + 1) 2n+1
=
n
n+1
2n−1
2n−1
1
2n−1
0
n−1
2(2n+1) n ≥ 4n n and induction from n = 1 (1· 1 = 1 = 4 ), we obtain n n ≥ 4
for all n ≥ 1 (formally proved in Lean 4 as half_central_binom_exponential_lb).

5

Exact Algebraic Riemann Curvature Operator Norm and
KNL (2, 1, 4) ≥ 5

A subtle phenomenon distinguishes r ≥ 2 from the exterior regime r = 1: whereas M(1),1 (R) ≡
n−1/2 is constant in R, for r ≥ 2 the Littlewood–Richardson spectral constant Mµ,r (R) strictly
increases with the Gram rank R. We determine M(2),2 (R) in exact closed form for all R ≥ 2,
connecting nonlinear k-positivity directly to the algebraic Riemann curvature tensor space
2
2
S(2,2) (CR ) ⊂ Sym2 (CR ) ⊗ Sym2 (CR ) (of dimension R (R12 −1) ).
Theorem 5.1 (Exact Algebraic Riemann Curvature Norm and n = 2, d = 4 Threshold). For
every integer R ≥ 2, identify Sym2 (CR ) with the space of complex symmetric R × R matrices
equipped with the Frobenius inner product ⟨A, B⟩ = Tr(A∗ B).
(R)
(i) For all A, B ∈ Sym2 (CR ), the orthogonal projection Π(2,2) : Sym2 (CR ) ⊗ Sym2 (CR ) →
S(2,2) (CR ) satisfies the exact identity
(R)

2

Π(2,2) (A ⊗ B) 2 =


1
∥A∥2F ∥B∥2F + | Tr(A∗ B)|2 − 2∥A∗ B∥2F .
3

(11)

(ii) Consequently, the Littlewood–Richardson spectral constant for n = 2, r = 2, µ = (2) equals
s

M(2),2 (R) =

2(R − 1)
<
3R

r

2
3

(for all R ≥ 2),

(12)

attained identically at the isotropic curvature tensor A = B = R−1/2 IR .
(iii) For the degree-4 scalar polynomial Φ(2),c (X) := s(2) (X)2 − (c + 1) det(X)2 = s(4) (X) +
s(3,1) (X) − c det(X)2 on M2 (C):
• Φ(2),c is NL-k-P (for all Gram ranks R ≥ 1) whenever c ≤ 9−2k
2k (and on rank-2 block
matrices whenever c ≤ 9−k
);
k
• At k = 4 = 2n, Φ(2),1/8 is NL-4-P yet not NL-CP, proving KNL (2, 1, 4) ≥ 5 > 4 = 2n;
• On the 12-element chiral tetrahedral group A4 ⊂ PSU(2), the Gram matrix [s(2) (Ui∗ Uj )2 −
det(Ui∗ Uj )2 ]12
i,j=1 is positive semidefinite with kernel containing 112 , proving exact
saturation c∗ (12) = 0 for Φ(2),c .
Proof. Proof of (i). Under the GLR -module decomposition Sym2 (CR )⊗Sym2 (CR ) = Sym4 (CR )⊕
S(3,1) (CR )⊕S(2,2) (CR ), the swap symmetrizer P+ (A⊗B) = 12 (A⊗B+B⊗A) projects orthogonally
onto Sym4 (CR ) ⊕ S(2,2) (CR ) with kernel S(3,1) (CR ). Therefore
(R)

2

2

Π(2,2) (A ⊗ B) 2 = ∥P+ (A ⊗ B)∥22 − ΠSym4 (A ⊗ B) 2 .
Clearly ∥P+ (A⊗B)∥22 = 12 (∥A∥2F ∥B∥2F +|⟨A, B⟩|2 ). For ΠSym4 , averaging over all 24 permutations
of (i, j, k, l) collapses by symmetry Aij = Aji , Bkl = Blk to the three pairings of {1, 2, 3, 4}:
ΠSym4 (A ⊗ B)ijkl =


1
Aij Bkl + Bij Akl + Aik Bjl + Bik Ajl + Ail Bjk + Bil Ajk .
6

Computing ∥ΠSym4 (A ⊗ B)∥22 = ⟨A ⊗ B, ΠSym4 (A ⊗ B)⟩ term by term:

• The first two terms yield 16 ∥A∥2F ∥B∥2F + | Tr(A∗ B)|2 .
12


• The third and fifth terms are equal by A = AT , B = B T . Using (A∗ A)jk =
P
(BB ∗ )jk = l Bjl Bkl , each equals
X

Aij Aik Bkl Bjl =

i,j,k,l

i Aij Aik and

P

(A∗ A)jk (BB ∗ )jk = Tr (A∗ A)(BB ∗ )T = Tr (A∗ A)(B ∗ B) .

X


j,k

Because A = AT and B = B T , we have (A∗ A)T = AA∗ and (B ∗ B)T = BB ∗ ; taking the
transpose inside the trace gives
Tr (A∗ A)(B ∗ B) = Tr (B ∗ B)T (A∗ A)T = Tr (BB ∗ )(AA∗ ) = Tr(B ∗ AA∗ B) = ∥A∗ B∥2F .


• The fourth and sixth terms are likewise equal; using (AB ∗ )jk = (AT B̄)jk = (B ∗ A)kj , each
equals
X

Aij Bik Bkl Ajl =

i,j,k,l

X

(A∗ B)jk (AB ∗ )jk =

X

(A∗ B)jk (B ∗ A)kj

j,k

j,k
= Tr(A BB A) = ∥A B∥2F .
∗

∗

∗

Summing all six terms gives ∥ΠSym4 (A ⊗ B)∥22 = 16 (∥A∥2F ∥B∥2F + | Tr(A∗ B)|2 + 4∥A∗ B∥2F ).
Subtracting from ∥P+ (A ⊗ B)∥22 yields (11).
Proof of (ii). Let ∥A∥F = ∥B∥F = 1 and set Z := A∗ B ∈ MR (C). By Cauchy–Schwarz on
the R diagonal entries of Z,
| Tr(Z)|2 ≤ R

R
X

|Zii |2 ≤ R∥Z∥2F

=⇒

| Tr(Z)|2
.
R

∥Z∥2F ≥

i=1

Because R ≥ 2, the coefficient 1 − R2 is non-negative, and | Tr(Z)|2 = |⟨A, B⟩|2 ≤ ∥A∥2F ∥B∥2F = 1.
Substituting into (11) yields


1 + 1 − R2 | Tr(Z)|2
2(R − 1)
2
1 + | Tr(Z)|2 − 2∥Z∥2F
2
(R)
≤
≤
< .
Π(2,2) (A ⊗ B) 2 =
3
3
3R
3
Equality holds at A = B = R−1/2 IR , where ∥A∥F = ∥B∥F = 1, | Tr(Z)|2 = 1, and ∥Z∥2F = 1/R.
Proof of (iii). Substitute D(2) = 3 and M(2),2 (R)2 = 2(R−1)
< 23 into Proposition 3.1: for
3R
all R ≥ 2, M

D(2)
2
(2),2 (R) k

9R
9
= 2(R−1)k
> 2k
(and at R = 2, exactly k9 ). Hence Φ(2),c is NL-k-P for

9−8
1
all c ≤ 9−2k
2k . At k = 4, 8 = 8 > 0, proving KNL (2, 1, 4) ≥ 5 > 4 = 2n. Finally, for the
12-element group A4 ⊂ PSU(2) (represented by 12 lifts in SU(2)), det(Ui∗ Uj ) = 1, and since A4
is a projective unitary 2-design (Theorem 2.3),

1 X
s (g)2 =
12 g∈A (2)
4

(12)

Hence 1∗12 Φ(2),0 ([Ui∗ Uj ])112 = 12
thus c∗ (12) = 0 for Φ(2),c .

6

Z
SU(2)

χ1 (U )2 dU = 1 =

g∈A4 (s(2) (g)

P

1 X
det(g)2 .
12 g∈A
4

2 − 1) = 0, while Φ

(2),0 is NL-CP by Corollary 2.5;

Formal Verification and Reproducibility Scope

To ensure complete transparency and reproducibility, we separate explicitly what is formally
verified in the Lean 4.36.0 kernel from what is verified by exact symbolic computation:
1. Standalone Lean 4.36.0 Kernel Suite (lean/NonlinearChoiWeyl.lean, lean/Audit
Axioms.lean): Compiles under lean -DwarningAsError=true with zero Mathlib dependencies, zero sorry, zero floating-point arithmetic, and exclusively standard core axioms
(propext, Classical.choice, Quot.sound). Across 30 exported theorems, it formally proves:
13


• Binomial absorption, symmetry, central recurrence, exact n = 2 dimension d(r) (2) =

r + 1, and the all-n exponential lower bound n 2n−1
≥ 4n−1 (half_central_binom_
n
exponential_lb);
• Exact multivariable Pieri identities for n = 2, 3, 4, box-duality identity for n = 2, d = 4,
2
strict monotonicity of c∗ (n, k) = n k−k , n2 > 2n for n ≥ 3, and the Heisenberg–Weyl
eigenvalue equivalence;
• Finite-dimensional integer Cauchy–Schwarz (sum_sq_le_len_mul_sum_sq), the master
curvature inequality R(D + s − 2t) ≤ 2(R − 1)D < 2RD (curvature_norm_master_
1
bound), exact isotropic attainment, and k = 4 break 9−2·4
2·4 = 8 > 0;
• Exhaustive entrywise Peter–Weyl 2-design orthogonality over Z[i] for all 100 matrixcoefficient pairs of A4 ⊂ PSU(2) (a4_proj_2design_exact), exact A4 saturation of
Φ(2),0 at k = 12, and exact SO(3) spin-j character sums proving A4 (2-design, fails at
3), S4 (3-design, fails at 4), and A5 in Z[ϕ] (5-design, fails at 6);
• Exhaustive Heisenberg–Weyl saturation det(Ui∗ Uj ) = 1 and | Tr(Ui∗ Uj )|2 = n2 δij for
n = 2 over Z[i] and n = 3 over Z[ω];
• The strictly indefinite n = 3 Schur-multiplier witness M = 4I3 − 3(J3 − I3 ) with
1T M 1 = −6 < 0 and sum-of-squares positivity of every 2 × 2 principal submatrix
(indefinite_schur_n3_witness).
2. AST-Audited Zero-Float SymPy Suite (scripts/verify_nonlinear_choi_weyl.py,
tests/test_nonlinear_choi_weyl.py): Passes static AST audit (ZERO_FLOAT_AST_CLEAN,
zero float literals/calls/NumPy/SciPy) and 6/6 pytest checks, verifying: entrywise Peter–Weyl
2-design (A4 ) and 3-design (S4 ) orthogonality
and direct non-covariant Choi-block isolation on
V
(Sym2 )

(

2

)

A4 ; exact factorization of CΨ
and CΨ
for Schur-multiplied quadratic maps (n = 2, 3);
exact cyclotomic Heisenberg–Weyl saturation for n = 2, 3, 4, 5; Hook-Content dimensions
for n ≤ 8; exact symbolic verification of (11) and (12) for R = 2, 3; and exact eigenvalue
spectrum of the 12 × 12 A4 Gram matrix for Φ(2),0 .
The continuous analytic arguments (von Neumann’s bicommutant theorem, Haar integration, von
Neumann’s trace inequality, and general Littlewood–Richardson naturality) are proved by hand
in Sections 2–5, with their finite combinatorial, algebraic, and design pillars machine-checked in
Lean 4 and exact SymPy.

7

Open Problems for Future Research

Our results open three sharp, concrete problems connecting operator theory, algebraic combinatorics, and quantum t-designs:
Open Problem 7.1 (Exact value of KNL (2, 1, 2) and KNL (2, 1, 4)). Theorems 2.3, 3.2, and 5.1
establish the two-sided brackets
4 ≤ KNL (2, 1, 2) ≤ 12

and

5 ≤ KNL (2, 1, 4) ≤ 60.

What are the exact values of KNL (2, 1, 2) and KNL (2, 1, 4)? In particular, is KNL (2, 1, 2) = 4
(matching Heisenberg–Weyl saturation of s(2) − c det), or does there exist a non-covariant
quadratic functional on M2 (C) requiring k > 4? Likewise, for Φ(2),c in degree 4, numerical
optimization at rank R = 2 suggests strict positivity up to k = 11 with exact saturation at A4
(k = 12); does KNL (2, 1, 4) ≥ 12 hold across all ranks R ≥ 2?
Open Problem 7.2 (Asymptotic gap between KNL (n, 1, d) and projective unitary d-designs).
For fixed n ≥ 2 and growing degree d = rn, Theorem 4.1 gives KNL (n, 1, d) = Ωn (dn−1 ), while
2
projective unitary d-designs in PSU(n) have minimum cardinality kdesign (n, d) = Θn (dn −1 )
(scaling with the real dimension n2 − 1 of PSU(n) [13]). Can higher-rank Littlewood–Richardson
families or non-covariant polynomial maps improve the exponent of d from n − 1 toward n2 − 1,
or does KNL (n, 1, d) remain strictly smaller than kdesign (n, d)?
14


Open Problem 7.3 (Exact closed form of Mµ,r (R) for general rectangular boxes). Theorem
3.2
q

shows M(1),1 (R) ≡ n−1/2 is constant in R, whereas Theorem 5.1 shows M(2),2 (R) = 2(R−1)
3R
p
increases monotonically to 2/3 < 1. Does supR≥n Mµ,r (R) < 1 hold strictly for every box-dual
pair (µ, µ∨ ) with Dµ ≥ 2, and what is the exact asymptotic limit limR→∞ M(r),r (R) for n = 2
and general r ≥ 3?
Acknowledgments and AI Disclosure. This work was conducted within the AIRR.SCIENCE
autonomous research framework. Symbolic exploration, proof drafting, Lean 4 formalization,
and verification scripts were developed with the assistance of Google Antigravity, with every
formal proof machine-checked independently by the Lean 4.36.0 kernel and zero-float SymPy test
suite. The author thanks sibling research threads in the AIRR family whose Schur-multiplier
investigations [7] motivated Theorem 2.6 and Question (Q1).

References
[1] T. Andô and M.-D. Choi, Non-linear completely positive maps, in: Aspects of Positivity in Functional
Analysis (R. Nagel, U. Schlotterbeck, and M. P. H. Wolff, eds.), North-Holland Math. Stud. 122,
North-Holland, Amsterdam, 1986, pp. 3–13.
[2] D. Beltiţă and K.-H. Neeb, Schur–Weyl theory for C ∗ -algebras, Math. Nachr. 285 (2012), no. 10,
1170–1198.
[3] D. Beltiţă and K.-H. Neeb, Nonlinear completely positive maps and dilation theory for real involutive
algebras, Integral Equations Operator Theory 83 (2015), no. 4, 517–562.
[4] A. Belton, D. Guillot, A. Khare, and M. Putinar, Matrix positivity preservers in fixed dimension. I,
Adv. Math. 298 (2016), 325–368.
[5] R. Bhatia, Positive Definite Matrices, Princeton Series in Applied Mathematics, Princeton University
Press, Princeton, NJ, 2007.
[6] M.-D. Choi, Completely positive linear maps on complex matrices, Linear Algebra Appl. 10 (1975),
no. 3, 285–290.
[7] L. Eriksson, Schur multipliers, Kubo–Ando operator means, and nonlinear positivity thresholds,
AIRR.SCIENCE Archive ARR-2026-509WYBT8PJ953AWW, 2026.
[8] W. Fulton and J. Harris, Representation Theory: A First Course, Graduate Texts in Mathematics
129, Springer-Verlag, New York, 1991.
[9] R. Goodman and N. R. Wallach, Symmetry, Representations, and Invariants, Graduate Texts in
Mathematics 255, Springer, New York, 2009.
[10] D. Gross, K. Audenaert, and J. Eisert, Evenly distributed unitaries: on the structure of unitary
designs, J. Math. Phys. 48 (2007), no. 5, 052104.
[11] F. Hiai and T. Sano, Loewner matrices of matrix convex and monotone functions, J. Math. Soc.
Japan 64 (2012), no. 2, 343–364.
[12] MathOverflow Question #211274,
questions/211274.

Non-linear positive map,

https://mathoverflow.net/

[13] A. Roy and A. J. Scott, Unitary designs and codes, Des. Codes Cryptogr. 53 (2009), no. 1, 13–31.
[14] P. D. Seymour and T. Zaslavsky, Averaging sets: a generalization of mean values and spherical
designs, Adv. Math. 52 (1984), no. 3, 213–240.

15
