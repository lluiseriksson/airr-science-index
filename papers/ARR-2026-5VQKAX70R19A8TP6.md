# Master Compound-Adjugate Loewner Positivity, Exact 2(n-1)/n Sharp All-n Two-Column and Hook Immanant Dominance via Hermitian Effective Resistance, and Unconditional Top Hermite-Biehler Positivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/](https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/ARR-2026-5VQKAX70R19A8TP6-v1.pdf](https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/ARR-2026-5VQKAX70R19A8TP6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5VQKAX70R19A8TP6` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Linear Algebra, Combinatorics
- **Keywords:** Immanants, Loewner monotonicity, Matrix adjugate, Two-column dominance, Hook immanants, Effective resistance, Hermitian Laplacians, Hermite-Biehler coefficients, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.55/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265vqkax70r19a8tp6.v1](https://n2t.net/ark:/77985/a1arr20265vqkax70r19a8tp6.v1)

## How to Cite

> Lluis Eriksson (2026). Master Compound-Adjugate Loewner Positivity, Exact 2(n-1)/n Sharp All-n Two-Column and Hook Immanant Dominance via Hermitian Effective Resistance, and Unconditional Top Hermite-Biehler Positivity. AIRR.SCIENCE, ARR-2026-5VQKAX70R19A8TP6 (v1). https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/

```bibtex
@article{arr_2026_5vqkax70r19a8tp6,
  author  = {Lluis Eriksson},
  title   = {{Master Compound-Adjugate Loewner Positivity, Exact 2(n-1)/n Sharp All-n Two-Column and Hook Immanant Dominance via Hermitian Effective Resistance, and Unconditional Top Hermite-Biehler Positivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5VQKAX70R19A8TP6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5VQKAX70R19A8TP6/},
}
```

## Abstract

We establish three interlocking, completely unconditional all-n matrix-analytic theorems bridging Loewner operator monotonicity, symmetric-group immanant dominance, electrical-network effective resistance, and Hermite--Biehler stability theory on the cone ℍ_n⁺ of n × n Hermitian positive semidefinite (PSD) matrices. First (Theorem~), for every m ≥ 2, every 1 ≤ r ≤ m, and every m × m Hermitian positive definite matrix B succ 0, Loewner monotonicity of the adjugate map (X succeq Y succ 0 implies adj(X) succeq adj(Y)) yields the Master Compound-Adjugate Loewner Inequality \[ M_{m, r}(B):= \sum_{\substack{S \subseteq [m] \\ |S| = r}} \det(B[S])\, \iota_S\!\Big(\adj\big((B^{-1})[S]\big)\Big) \;\succeq\; \binom{m - 2}{r - 1}\diag(B) + \binom{m - 2}{r - 2} B. \] Combined with rank-(n-1) Schur-complement splitting Y = Y₀ + s_n E_nn and Hodge duality, this proves the All-(n, k) Sharpened Compound-Schur Inequality \[ F_k(Y) - \binom{n}{k}\det(Y) \;\ge\; \binom{n - 2}{k - 1}\big(F_1(Y) - n\det(Y)\big) \qquad \forall\, n \ge 3,\; 1 \le k \le n - 1,\; Y \succeq 0, \] with exact equality on every rank-1 perturbation of the identity Y = α I_n + β u u* (α > 0, α + β ≥ 0, ‖u‖ = 1). At k = 2, this sharpens the classical two-column dominance d_(2,2,1ⁿ⁻⁴)(Y) ≥ d_(2,1ⁿ⁻²)(Y) (Heyfron 1991, Pate 1992) by the sharp attained factor 2 - 2/n: \[ \bar{d}_{(2,2,1^{n-4})}(Y) - \det(Y) \;\ge\; \frac{2(n - 1)}{n}\big(\bar{\Phi}_2(Y) - \det(Y)\big) \qquad \forall\, n \ge 4,\; Y \succeq 0, \] and at n = 4 yields an exact sum-of-squared-2 × 2-off-diagonal-minors identity holding for all (even indefinite) 4 × 4 Hermitian matrices. Second (Theorem~), applying the Master Compound-Adjugate Inequality at r = n - 2 proves the Sharp All-n Single-Index Star Inequality \[ \sum_{j \ne i} \det(Y[\{i, j\}])\det\big((Y^{-1})[\{i, j\}]\big) \;\ge\; \sum_{r=1}^n Y_{rr}(Y^{-1})_{rr} - 1 + (n - 4)\big(Y_{ii}(Y^{-1})_{ii} - 1\big) \] for every n ≥ 4, i ∈ [n], and Y succ 0 (exact at every index i on J₂ ⊕ I_(n-2) + ε I_n, and summing over i recovers k = 2 with zero loss). This yields pointwise branching dominance and proves unconditional all-n positivity of the leading Hermite--Biehler coefficients C_(n-1)^(2,2,1ⁿ⁻⁴)(Y) ≥ (n - 4)∑_(i=1)ⁿ det(B⁽ⁱ⁾)(Y_iidet(B⁽ⁱ⁾) - det(Y)) ≥ 0 (where B⁽ⁱ⁾:= Y[{i}^c]) and C_(n-1)^(Φ₃)(Y) ≥ 0 in ImPart[d_λ(I + itY)det(I - itY)] = ∑_(k=0)ⁿ⁻¹ C_k^(λ)(Y) t^(2k+1). Third (Theorem~), we prove a sharp Hermitian Laplacian Effective-Resistance Inequality: for every n ≥ 3 and every rank-(n-1) Hermitian PSD matrix L succeq 0 with L1 = 0, \[ \sum_{1 \le i < j \le n} |L_{ij}|^2 \, (e_i - e_j)^* L^+ (e_i - e_j) \;\ge\; \frac{1}{n}\tr(L), \] with equality if and only if L = c(n I_n - J_n) (c > 0, uniform complete graph K_n). Reducing rank-(n-1) PSD matrices to Hermitian Laplacians via diagonal congruence and Kirchhoff's complex cofactor identity proves the singular Loewner bound E_(n-1)(B) succeq 2/n(diag(B) + B) and establishes the Exact Sharp All-n Third-vs-Second Hook Dominance \[ \bar{\Phi}_3(Y) - \det(Y) \;\ge\; \frac{2(n - 1)}{n}\big(\bar{\Phi}_2(Y) - \det(Y)\big) \qquad \forall\, n \ge 3,\; Y \succeq 0, \] with exact equality on the singular equicorrelated projection Y = I_n - 1/n J_n, sharpening Heyfron's 1988 hook dominance Φ₃ ≥ Φ₂ by the exact factor 2 - 2/n despite Φ₃ and d_(2,2,1ⁿ⁻⁴) being incomparable on ℍ_n⁺. The discrete combinatorial, algebraic, and Cauchy--Schwarz foundations are machine-checked in zero-import Lean~4.36.0 (21 theorems, 0 sorry, 0 Classical.choice), and all matrix inequalities are corroborated over exact ℚ[i] (including scaling tests) in a pure-stdlib zero-float Python suite (AST=(0,0,0)).

## Full Text

AIRR.SCIENCE · ARR-2026-5VQKAX70R19A8TP6 v1 [Linear Algebra] 7 Dec 2026

Master Compound-Adjugate Loewner Positivity, Exact
2(n−1)
Sharp All-n Two-Column and Hook Immanant
n
Dominance via Hermitian Effective Resistance, and
Unconditional Top Hermite–Biehler Positivity
Lluı́s Eriksson
AI Research Repository (airr.science)
Record ARR-2026-5VQKAX70R19A8TP6 (v1)

December 7, 2026

Abstract
We establish three interlocking, completely unconditional all-n matrix-analytic theorems
bridging Loewner operator monotonicity, symmetric-group immanant dominance, electricalnetwork effective resistance, and Hermite–Biehler stability theory on the cone H+
n of n × n
Hermitian positive semidefinite (PSD) matrices.
First (Theorem 2.3), for every m ≥ 2, every 1 ≤ r ≤ m, and every m × m Hermitian positive
definite matrix B ≻ 0, Loewner monotonicity of the adjugate map (X ⪰ Y ≻ 0 =⇒ adj(X) ⪰
adj(Y )) yields the Master Compound-Adjugate Loewner Inequality


X

m−2
m−2
−1
Mm,r (B) :=
det(B[S]) ιS adj (B )[S]
⪰
diag(B) +
B.
r−1
r−2
S⊆[m]
|S|=r

Combined with rank-(n − 1) Schur-complement splitting Y = Y0 + sn Enn and Hodge duality,
this proves the All-(n, k) Sharpened Compound-Schur Inequality
 


n
n−2
Fk (Y ) −
det(Y ) ≥
F1 (Y ) − n det(Y )
∀ n ≥ 3, 1 ≤ k ≤ n − 1, Y ⪰ 0,
k
k−1
with exact equality on every rank-1 perturbation of the identity Y = αIn + βuu∗ (α > 0,
α + β ≥ 0, ∥u∥ = 1). At k = 2, this sharpens the classical two-column dominance d¯(2,2,1n−4 ) (Y ) ≥
d¯(2,1n−2 ) (Y ) (Heyfron 1991, Pate 1992) by the sharp attained factor 2 − n2 :

2(n − 1)
d¯(2,2,1n−4 ) (Y ) − det(Y ) ≥
Φ̄2 (Y ) − det(Y )
n

∀ n ≥ 4, Y ⪰ 0,

and at n = 4 yields an exact sum-of-squared-2 × 2-off-diagonal-minors identity holding for all
(even indefinite) 4 × 4 Hermitian matrices.
Second (Theorem 3.1), applying the Master Compound-Adjugate Inequality at r = n − 2
proves the Sharp All-n Single-Index Star Inequality
X
j̸=i

n
X


det(Y [{i, j}]) det (Y −1 )[{i, j}] ≥
Yrr (Y −1 )rr − 1 + (n − 4) Yii (Y −1 )ii − 1
r=1

for every n ≥ 4, i ∈ [n], and Y ≻ 0 (exact at every index i on J2 ⊕ In−2 + εIn , and summing
over i recovers k = 2 with zero loss). This yields pointwise branching dominance and proves
(2,2,1n−4 )

unconditional all-n positivity of the leading Hermite–Biehler coefficients Cn−1
(Y ) ≥ (n −
Pn
(Φ3 )
(i)
(i)
(i)
c
4) i=1 det(B )(Yii det(B ) − det(Y )) ≥ 0 (where B
:= Y [{i} ]) and Cn−1 (Y ) ≥ 0 in
Pn−1 (λ)
Im[dλ (I + itY ) det(I − itY )] = k=0 Ck (Y )t2k+1 .

1


Third (Theorem 4.2), we prove a sharp Hermitian Laplacian Effective-Resistance Inequality:
for every n ≥ 3 and every rank-(n − 1) Hermitian PSD matrix L ⪰ 0 with L1 = 0,
X

|Lij |2 (ei − ej )∗ L+ (ei − ej ) ≥

1≤i<j≤n

1
tr(L),
n

with equality if and only if L = c(nIn − Jn ) (c > 0, uniform complete graph Kn ). Reducing
rank-(n − 1) PSD matrices to Hermitian Laplacians via diagonal congruence and Kirchhoff’s
complex cofactor identity proves the singular Loewner bound En−1 (B) ⪰ n2 (diag(B) + B) and
establishes the Exact Sharp All-n Third-vs-Second Hook Dominance

2(n − 1)
Φ̄2 (Y ) − det(Y )
n

Φ̄3 (Y ) − det(Y ) ≥

∀ n ≥ 3, Y ⪰ 0,

with exact equality on the singular equicorrelated projection Y = In − n1 Jn , sharpening Heyfron’s
1988 hook dominance Φ̄3 ≥ Φ̄2 by the exact factor 2 − n2 despite Φ̄3 and d¯(2,2,1n−4 ) being
incomparable on H+
n . The discrete combinatorial, algebraic, and Cauchy–Schwarz foundations are
machine-checked in zero-import Lean 4.36.0 (21 theorems, 0 sorry, 0 Classical.choice), and
all matrix inequalities are corroborated over exact Q[i] (including scaling tests) in a pure-stdlib
zero-float Python suite (AST=(0,0,0)).

1

Introduction and Preliminaries

For an irreducible character χλ of the symmetric group Sn (λ ⊢ n, degree χλ (id)), the immanant
[12, 13] and normalized immanant of an n × n complex matrix Y are
dλ (Y ) :=

X
σ∈Sn

χλ (σ)

n
Y

Yi,σ(i) ,

i=1

dλ (Y )
.
d¯λ (Y ) :=
χλ (id)

Schur’s classical theorem [16] proves that d¯λ (Y ) ≥ det(Y ) for every Y ∈ H+
n (Hermitian PSD). Two
landmark refinements of Schur’s inequality govern the bottom of the dominance lattice:
James [9]): Along the single-hook chain Φk (Y ) :=
 Hook dominance (Heyfron [6],

n−1
d(k,1n−k ) (Y ) (with Φ̄k := Φk / k−1 ),
per(Y ) = Φ̄n (Y ) ≥ · · · ≥ Φ̄3 (Y ) ≥ Φ̄2 (Y ) ≥ Φ̄1 (Y ) = det(Y ).
 Two-column dominance (Heyfron [7], Pate [14, 15]): Along the two-column chain
λj = (2j , 1n−2j ),

d¯(2⌊n/2⌋ ,1n mod 2 ) (Y ) ≥ · · · ≥ d¯(2,2,1n−4 ) (Y ) ≥ d¯(2,1n−2 ) (Y ) ≥ det(Y ).
Both families are tightly connected to the compound-product and permanental-compound functions
X
X
Fk (Y ) :=
det(Y [S]) det(Y [S c ]),
F2per (Y ) :=
per(Y [{i, j}]) det(Y [{i, j}c ]),
1≤i<j≤n

S⊆[n]
|S|=k

where [n] := {1, . . . , n}, Y [S] is the |S| × |S| principal submatrix on index set S, and S c := [n] \ S.
By the Pieri decomposition of IndSSnk ×Sn−k (sgn) [12, 3],
min(k,n−k)

Fk (Y ) =

X

d(2j ,1n−2j ) (Y ),

j=0

F2per (Y ) = Φ3 (Y ) + Φ2 (Y ) = F2 (Y ) + 2

X
1≤i<j≤n

2

|Yij |2 det(Y [{i, j}c ]),

(1)


so in particular F0 = det, F1 = Φ2 + det, F2 = d(2,2,1n−4 ) + Φ2 + det, and
Φ3 (Y ) = F2 (Y ) − F1 (Y ) + det(Y ) + 2

X

|Yij |2 det(Y [{i, j}c ]).

(2)

1≤i<j≤n

In our companion studies on right-half-plane (RHP) Hurwitz stability of immanantal polynomials
dλ (zIn − H) [1, 2, 3], we proved unconditional all-n RHP-Hurwitz stability of Φ2 , F2 , and F2per =
Φ3 + Φ2 via compound-resolvent min–max Herglotz positivity, while observing that separating the
irreducible components d(2,2,1n−4 ) = F2 − F1 and Φ3 = F2per − Φ2 depends on quantitative lower
bounds for the excess d¯λ (Y ) − det(Y ) relative to Φ̄2 (Y ) − det(Y ) and on positivity of the odd
P
(λ)
(λ)
2k+1 .
Hermite–Biehler coefficients Ck (Y ) in Im[dλ (I + itY ) det(I − itY )] = n−1
k=0 Ck (Y )t
In this paper we resolve both the quantitative excess problem and the top Hermite–Biehler
coefficient problem unconditionally for all n. The sharp quantitative factor 2(n−1)
is identical
n
for d¯(2,2,1n−4 ) and Φ̄3 , yet is attained by two different extremal geometries (rank-1 perturbations
αIn + βuu∗ vs. the singular equicorrelated projection In − n1 Jn ) and proved by two complementary
mechanisms: Loewner monotonicity of matrix adjugates (Sections 2–3) and Hermitian effective
resistance (Section 4).
We recall one elementary multilinear identity used throughout: for any n × n matrix Y0 , any
c
scalar
s, and
P
Qnany class function χ on Sn , writing B := Y0 [{n} ], expanding dχ (Y0 + sEnn ) =
σ∈Sn χ(σ)
i=1 (Y0 + sEnn )i,σ(i) isolates the terms with σ(n) = n (which form Sn−1 ), giving the
exact Schur-splitting identity
dχ (Y0 + sEnn ) = dχ (Y0 ) + s dResSn

Sn−1 χ

2

(B).

(3)

Master Compound-Adjugate Loewner Positivity and Sharp All-n
Two-Column Dominance

Throughout, for S ⊆ [m] with |S| = r and an r × r matrix X, we write ιS (X) for the m × m matrix
whose (S, S) principal block equals X and whose remaining entries are zero. For B ≻ 0, let diag(B)
denote the diagonal matrix with the same diagonal as B, and let adj(X) := det(X)X −1 be the
classical adjugate.
Lemma 2.1 (Loewner Monotonicity of the Adjugate Map). If X ⪰ Y ≻ 0 are r × r Hermitian
positive definite matrices, then adj(X) ⪰ adj(Y ).
Proof. Conjugating adj(X) ⪰ adj(Y ) by Y 1/2 (equivalently multiplying on left and right by Y 1/2
and dividing by det(Y ) > 0) transforms the claim into
det(W ) W −1 ⪰ Ir ,

W := Y −1/2 XY −1/2 ⪰ Ir .

−1 are
Let
Q µ1 , . . . , µr ≥ 1 be the eigenvalues of W . Then the eigenvalues of det(W )W
q̸=p µq ≥ 1 (1 ≤ p ≤ r; certified inductively over arbitrary finite lists in Lean 4 by
OV96.adjugate eigenvalue ge one). Hence det(W )W −1 ⪰ Ir , so adj(X) ⪰ adj(Y ).

Lemma 2.2 (Rank-(n−1) Hodge-Duality Quadratic Form). Let B ≻ 0 be (n−1)×(n−1) Hermitian
positive definite, let α ∈ Cn−1 , and set the rank-(n − 1) bordered PSD matrix


B
Bα
Y0 :=
∈ H+
(4)
n.
α∗ B α∗ Bα
Then for every subset S ⊆ [n − 1] of cardinality r ∈ {1, . . . , n − 1} (with S c = [n] \ S ∋ n),

det(Y0 [S c ]) = det(B) αS∗ adj (B −1 )[S] αS ,

3

(5)


where αS ∈ Cr is the restriction of α to S. Consequently, defining for m ≥ 1 and 1 ≤ r ≤ m the
m × m Hermitian PSD matrix

X

Mm,r (B) :=
det(B[S]) ιS adj (B −1 )[S] ,
(6)
S⊆[m]
|S|=r

we have Mm,1 (B) = diag(B), Mm,m (B) = B, and for every 1 ≤ k ≤ n − 1,


Fk (Y0 )
= α∗ Mn−1,k (B) + Mn−1,n−k (B) α.
det(B)

(7)

Proof. For ε > 0, set Yε := Y0 + εEnn ≻ 0. By the block matrix inversion formula, det(Yε ) = ε det(B)
and
 −1

B + ε−1 αα∗ −ε−1 α
−1
Yε =
.
−ε−1 α∗
ε−1
Applying Jacobi’s complementary minor identity [8] to Yε on S ⊆ [n − 1] (|S| = r) and the matrix
determinant lemma for a rank-1 update gives


 
det(Yε [S c ]) = det(Yε ) det (Yε−1 )[S] = ε det(B) det (B −1 )[S] + ε−1 αS∗ adj (B −1 )[S] αS .
Letting ε → 0+ yields (5) immediately. Now split the sum defining Fk (Y0 ) into subsets
S ⊆ [n] of size k with n ∈
/ S and subsets with n ∈ S. For n ∈
/ S, det(Y0 [S]) det(Y0 [S c ]) =
det(B[S]) det(B) αS∗ adj((B −1 )[S])αS , summing to det(B) α∗ Mn−1,k (B)α. For n ∈ S, replacing S
by T := S c ⊆ [n − 1] (|T | = n − k) yields the identical sum det(B) α∗ Mn−1,n−k (B)α, proving (7).
At r = 1, adj((B −1 )[{a}]) = 1 gives Mm,1 (B) = diag(B); at r = m, det(B) adj(B −1 ) = B gives
Mm,m (B) = B.
Theorem 2.3 (Master Compound-Adjugate Loewner & Two-Column Dominance). (a) (Master
Compound-Adjugate Loewner Inequality) For every integer m ≥ 2, every 1 ≤ r ≤ m,
 and
a
a
every m × m Hermitian positive definite matrix B ≻ 0 (with the convention −1
= a+1
= 0),

Mm,r (B) ⪰


m−2
m−2
diag(B) +
B.
r−1
r−2

(8)

(b) (All-(n, k) Sharpened Compound-Schur Inequality) For every integer n ≥ 3, every 1 ≤ k ≤ n−1,
and every n × n Hermitian PSD matrix Y ⪰ 0,
 


n
n−2
Fk (Y ) −
det(Y ) ≥
F1 (Y ) − n det(Y ) .
(9)
k
k−1
Moreover, exact equality holds in (9) for every n ≥ 3, every 1 ≤ k ≤ n − 1, and every rank-1
perturbation of the identity Y = αIn + βuu∗ (α > 0, α + β ≥ 0, ∥u∥ = 1).
(c) (Sharp All-n Two-Column Dominance and n = 4 Indefinite-Hermitian Identity) For every
integer n ≥ 4 and every n × n Hermitian PSD matrix Y ⪰ 0,

2(n − 1)
d¯(2,2,1n−4 ) (Y ) − det(Y ) ≥
Φ̄2 (Y ) − det(Y ) ,
n

(10)

with exact equality on every Y = αIn + βuu∗ . At n = 4, for every (even indefinite) 4 × 4
Hermitian matrix Y ,
d(2,2) (Y ) − d(2,1,1) (Y ) + det(Y )


2
2
2
= 2 det Y [{1, 2}, {3, 4}] + det Y [{1, 3}, {2, 4}] + det Y [{1, 4}, {2, 3}]
≥ 0.
(11)
4


Proof. (a) For every S ⊆ [m] with |S| = r, the Schur complement block inversion formula yields
(B −1 )[S] − (B[S])−1 ⪰ 0, so (B −1 )[S] ⪰ (B[S])−1 ≻ 0. Applying Lemma 2.1 and multiplying by
det(B[S]) > 0 gives


det(B[S]) adj (B −1 )[S] ⪰ det(B[S]) adj (B[S])−1 = B[S].

Embedding via ιS and summing over all m
entry Baa
r subsets S ⊆ [m] of size r, each diagonal


m−1
m−2
appears in r−1 subsets while each off-diagonal entry Bab (a =
̸ b) appears in r−2 subsets. By


m−2
m−2
Pascal’s identity m−1
−
=
(Lean
4:
OV96.compound
diag offdiag pascal),
r−1
r−2
r−1
Mm,r (B) ⪰

X
|S|=r


m−2
m−2
ιS (B[S]) =
diag(B) +
B.
r−1
r−2

(b) By continuity,

 it suffices to
 prove (9) for Y ≻ 0. We induct on n ≥ 3. At n = 3, k ∈ {1, 2},
F1 = F2 , 31 = 32 = 3, and 10 = 11 = 1, so (9) is an identity. Now assume n ≥ 4 and (9)
holds in dimension n − 1. For k = 1 or k = n − 1, Fn−1 = F1 and (9) is again an identity; assume
2 ≤ k ≤ n − 2. Write
Y = Y0 + sn Enn ,

B := Y [{n}c ] ≻ 0,

sn :=

det(Y )
> 0,
det(B)

where Y0 has the exact form (4) with α = B −1 v (vi = Yin , i < n). By multilinearity of the
determinant in the n-th row and column, det(Y ) = sn det(B) and


Fk (Y ) = Fk (Y0 ) + sn Fk (B) + Fk−1 (B) ,
F1 (Y ) = F1 (Y0 ) + sn F1 (B) + det(B) ,
whence
 
n
Fk (Y ) −
det(Y )
k


 


n−1
n−1
= Fk (Y0 ) + sn Fk (B) −
det(B) + Fk−1 (B) −
det(B) .
k
k−1


For the sn bracket, the induction hypothesis on B (size n − 1) and Pascal’s identity n−3
+ n−3
=
k−1
k−2

n−2
k−1 give


 


n−1
n−1
n−2
Fk (B) −
det(B) + Fk−1 (B) −
det(B) ≥
F1 (B)−(n−1) det(B) .
k
k−1
k−1
For the singular term Fk (Y0 ), applying
Lemma
2.2 and adding
(8) at m = n − 1 for r = k and


n−3
n−3
n−3
n−2
r = n − k (using n−3
+
=
+
=
,
proved
for all p, q ∈ N in Lean 4 by
k−1
n−k−1
k−2
n−k−2
k−1
OV96.singular both coeffs equal comb) yields


n−2
n−2
Mn−1,k (B) + Mn−1,n−k (B) ⪰
diag(B) + B =
Mn−1,1 (B) + Mn−1,n−1 (B) ,
k−1
k−1

so Fk (Y0 ) ≥ n−2
k−1 F1 (Y0 ). Adding the singular and sn bounds yields
Fk (Y ) −

 


n
n−2 
det(Y ) ≥
F1 (Y0 ) + sn F1 (B) − (n − 1) det(B)
k
k−1


n−2
=
F1 (Y ) − n det(Y ) .
k−1

5


∗
2
For equality on Y = αIn + βuu
P (∥u∥ = 1, ps := |usc| ), scaling so α = 1 and
P writing x := 1 + β > 0
gives det(Y [S]) = 1 + (x − 1) s∈S ps and det(Y [S ]) = 1 + (x − 1)(1 − s∈S ps ), so
!
!
 
X X
X
n
2
Fk (Y ) −
x = (x − 1)
ps
1−
ps
k
s∈S
|S|=k s∈S
! 


n
X

n−2
2 n−2
2
= (x − 1)
1−
ps =
F1 (Y ) − nx ,
k−1
k−1
s=1

extending to x = 0 (β = −α) by continuity.
(c) Setting k = 2 in (9) and substituting F2 = d(2,2,1n−4 ) + Φ2 + det and F1 = Φ2 + det yields
d(2,2,1n−4 ) (Y ) −


n(n − 3)
det(Y ) ≥ (n − 3) Φ2 (Y ) − (n − 1) det(Y )
2

(Lean 4:
OV96.heyfron two column factor identities).
Dividing both sides by
n(n−3)
n−4
dim(2, 2, 1
) =
yields (10).
At n = 4, evaluating χ(2,2) − χ(2,1,1) + χ(14 )
2
on the five conjugacy classes (14 ), (2, 12 ), (22 ), (3, 1), (4) gives [0, 0, 4, 0, −2] (Lean 4:
OV96.n4 indefinite symmetric minor squares).
Expanding the right-hand side of (11)
for any 4 × 4 Hermitian matrix Y (Yji = Yij ):

2
2 Y12 Y34 − Y14 Y32 = 2|Y12 |2 |Y34 |2 + 2|Y14 |2 |Y23 |2 − 2 Y12 Y23 Y34 Y41 + Y14 Y43 Y32 Y21 ,

2
2 Y12 Y43 − Y13 Y42 = 2|Y12 |2 |Y34 |2 + 2|Y13 |2 |Y24 |2 − 2 Y12 Y24 Y43 Y31 + Y13 Y34 Y42 Y21 ,

2
2 Y13 Y24 − Y14 Y23 = 2|Y13 |2 |Y24 |2 + 2|Y14 |2 |Y23 |2 − 2 Y13 Y32 Y24 Y41 + Y14 Y42 Y23 Y31 .
Summing
all three identities produces 4(|Y12 |2 |Y34 |2 + |Y13 |2 |Y24 |2 + |Y14 |2 |Y23 |2 ) −
P
Q
2 6 4-cycles 4i=1 Yi,σ(i) , which equals d(2,2) (Y ) − d(2,1,1) (Y ) + det(Y ) identically.

3

Sharp Single-Index Star Inequality and Unconditional All-n Top
Hermite–Biehler Positivity

We now show that applying Theorem 2.3(a) at r = n − 2 yields a localized, index-by-index refinement
of (9) at k = 2, which in turn proves unconditional positivity of the top Hermite–Biehler coefficients
for both d(2,2,1n−4 ) and Φ3 .
Theorem 3.1 (Sharp Single-Index Star Inequality, Branching Dominance, and Top Hermite–Biehler
Positivity). Let n ≥ 4 and let Y ∈ H+
n be Hermitian positive definite (Y ≻ 0).
(a) (Sharp Single-Index Star Inequality) For every index i ∈ {1, . . . , n},
X
j̸=i

n
X


det(Y [{i, j}]) det (Y −1 )[{i, j}] ≥
Yrr (Y −1 )rr − 1 + (n − 4) Yii (Y −1 )ii − 1 , (12)
r=1

with exact equality at every i ∈ [n] on Y = (J2 + εI2 ) ⊕ In−2 (ε > 0). Summing (12) over
i = 1, . . . , n recovers (9) at k = 2 with zero loss.
(b) (Pointwise Branching Dominance) Setting B (i) := Y [{i}c ] for each i ∈ [n],

d(2,2,1n−4 ) (Y )
dRes(2,2,1n−4 ) (B (i) )
−1
≥
+
(n
−
4)
Y
(Y
)
−
1
,
(13)
ii
ii
det(Y )
det(B (i) )
X


dRes(Φ3 ) (B (i) )
Φ3 (Y )
−1
≥
+
(n
−
4)
Y
(Y
)
−
1
+
2
|Yij |2 det (Y −1 )[{i, j}] .
ii
ii
(i)
det(Y )
det(B )
j̸=i
(14)
Moreover, at n = 3, Φ3 (Y )/ det(Y ) ≥ dRes(Φ3 ) (B (i) )/ det(B (i) ) holds as well.
6


(c) (Unconditional All-n Top Hermite–Biehler
{(2, 2, 1n−4 ), (3, 1n−3 )} and any Y ⪰ 0, expand

Coefficient

Positivity)

For

∈

λ

X (λ)
 n−1
Im dλ (In + itY ) det(In − itY ) =
Ck (Y ) t2k+1 .


k=0

Then for every Y ⪰ 0 (writing B (i) := Y [{i}c ]),
(2,2,1n−4 )

Cn−1

(Y ) ≥ (n − 4)

n
X

det(B (i) ) Yii det(B (i) ) − det(Y )


≥ 0

(∀ n ≥ 4),

(15)

i=1
(Φ )

3
Cn−1
(Y ) ≥ 0

(∀ n ≥ 3).

(16)

Proof. (a) By permutation symmetry, set i = n and split Y = Y0 + sn Enn with B := Y [{n}c ] ≻ 0,
sn = det(Y )/ det(B) = 1/(Y −1 )nn > 0, and Y0 as in (4). Multiplying (12) by det(Y ) and using
Jacobi’s identity det((Y −1 )[S]) = det(Y [S c ])/ det(Y ) turns the left-hand side into
n−1
X

det(Y [{n, j}]) det(Y [{n, j}c ]) =

j=1

n−1
X

det(Y0 [{n, j}]) det(Y0 [{n, j}c ]) + sn

j=1

n−1
X

Bjj det(B[{j}c ]),

j=1

where the sn term equals sn F1 (B). On the right-hand side, F1 (Y ) − det(Y ) = F1 (Y0 ) + sn F1 (B),
so the sn F1 (B) terms cancel identically! Meanwhile, since α∗ Bα = Ynn − sn = Ynn − 1/(Y −1 )nn ,
multiplying by det(B) = det(Y )(Y −1 )nn gives

det(B) (α∗ Bα) = det(Y ) Ynn (Y −1 )nn − 1 .
On the singular left-hand side, each T := {n, j}c ⊆ [n − 1] has cardinality |T | = n − 2 and
satisfies det(Y0 [{n, j}]) det(Y0 [T ]) = det(B[T ]) det(B) αT∗ adj((B −1 )[T ])αT by Lemma 2.2, summing
to det(B) α∗ Mn−1,n−2 (B)α. Hence (12) multiplied by det(Y )/ det(B) is identically equivalent to


α∗ Mn−1,n−2 (B)α ≥ α∗ diag(B) + B α + (n − 4) α∗ Bα = α∗ diag(B) + (n − 3)B α,

which holds unconditionally by Theorem 2.3(a) at m = n − 1 and r = n − 2, since n−3
= 1
n−3

n−3
and n−4 = n − 3! Summing (12) over i = 1, . . . , n counts every pair {i, j} twice on the left

(2F2 (Y )/ det(Y )) and gives n(F1 / det −1) + (n − 4)(F1 / det −n) = 2 n2 + 2(n − 2)(F1 / det −n) on the
right (Lean 4: OV96.heyfron two column factor identities). Direct evaluation on (J2 + εI2 ) ⊕
In−2 verifies exact equality at i ∈ {1, 2} (both sides equal (n − 3) + (n − 1)(1 + ε)2 /(ε(2 + ε))) and
at i ≥ 3 (both sides equal (n − 3) + 2(1 + ε)2 /(ε(2 + ε))).
(b) For n ≥ 4, Frobenius branching gives ResSSnn−1 (2, 2, 1n−4 ) = (2, 2, 1n−5 ) + (2, 1n−3 ) (where
(2, 2, 1−1 ) := ∅ at n = 4), so by (1),
dRes(2,2,1n−4 ) (B (i) ) = F2 (B (i) ) − det(B (i) )

(n ≥ 5),

dRes(2,2) (B (i) ) = F1 (B (i) ) − det(B (i) )

(n = 4)

(checked on S4 , S5 in Lean 4 by OV96.branching identities s4 s5; note F2 = F1 on 3×3 matrices).
Splitting F2 (Y )/ det(Y ) into 2-subsets avoiding i and 2-subsets containing i, Schur-complement
monotonicity (Y −1 )[{i}c ] ⪰ (B (i) )−1 gives det((Y −1 )[S]) ≥ det(((B (i) )−1 )[S]) for every S ⊆ [n] \ {i},
whence
X

F2 (B (i) )
det(Y [S]) det (Y −1 )[S] ≥
.
det(B (i) )
|S|=2
i∈S
/

Combining this with (12) and d(2,2,1n−4 ) (Y )/ det(Y ) = F2 (Y )/ det(Y ) − F1 (Y )/ det(Y ) immediately
gives (13). Similarly, ResSSnn−1 (3, 1n−3 ) = (3, 1n−4 ) + (2, 1n−3 ) = F2per on B (i) (at n = 3, Res(3) =
7


(2) = per2 ). For n ≥ 4, combining (2), (13), and det((Y −1 )[{a, b}]) ≥ det(((B (i) )−1 )[{a, b}]) for all
a < b in [n] \ {i} yields (14). At n = 3, splitting Y = Y0 + si Eii gives per(Y ) = per(Y0 ) + si per(B (i) )
and det(Y ) = si det(B (i) ), so per(Y )/ det(Y ) − per(B (i) )/ det(B (i) ) = per(Y0 )/ det(Y ) ≥ 0.
P
P
(λ)
(c) Expanding dλ (In + itY ) = nr=0 ir tr Er (Y ) and det(In − itY ) = ns=0 (−i)s ts es (Y ), the
coefficient of t2n−1 in the imaginary part is
(λ)

(λ)

Cn−1 (Y ) = En(λ) (Y )en−1 (Y ) − En−1 (Y )en (Y ) =

n 
X


dλ (Y ) det(B (i) ) − det(Y )dRes χλ (B (i) ) .

i=1

For Y ≻ 0, multiplying (13) and (14) by det(Y ) det(B (i) ) > 0 and using the exact Jacobi identity
(Y −1 )ii = det(B (i) )/ det(Y ) gives


det(Y ) det(B (i) ) Yii (Y −1 )ii − 1 = det(B (i) ) Yii det(B (i) ) − det(Y ) ≥ 0,
where nonnegativity of each summand follows from Fischer’s inequality Yii det(B (i) ) ≥ det(Y ) (and
both sides are homogeneous of degree 2n − 1 in Y ). Summing over i = 1, . . . , n directly yields (15)
and (16), which extend to all Y ⪰ 0 by continuity.

4

Hermitian Effective Resistance and Exact 2(n−1)
Sharp All-n
n
Third-vs-Second Hook Immanant Dominance

Although Φ̄3 (Y ) and d¯(2,2,1n−4 ) (Y ) are incomparable on H+
n (for instance, on Y = J2 ⊕ In−2
we have Φ̄3 > d¯(2,2,1n−4 ) , whereas on Y = J2 ⊕ J2 at n = 4 we have Φ3 = d(2,2) = 4 giving
Φ̄3 = 4 < 2 = d¯(2,2) ), we now prove that Φ̄3 (Y ) − det(Y ) satisfies the exact same sharp factor 2(n−1)
3

n

relative to Φ̄2 (Y ) − det(Y ) via Hermitian graph Laplacians and electrical effective resistance [10, 4].
Lemma 4.1 (Complex Kirchhoff Effective-Resistance Cofactor Identity). Let L ∈ H+
n (n ≥ 3) be
a rank-(n − 1) Hermitian PSD matrix satisfying L1 = 0, and let L+ denote its Moore–Penrose
pseudoinverse. Then all (n − 1) × (n − 1) principal minors det(L[{i}c ]) coincide with a common
positive constant τ > 0, and for every pair 1 ≤ i < j ≤ n,
det(L[{i, j}c ]) = τ (ei − ej )∗ L+ (ei − ej ).

(17)

Q
Proof. Since L ⪰ 0 has ker(L) = span(1), its adjugate satisfies adj(L) = τ Jn with τ = n1 n−1
k=1 λk > 0,
where λ1 , . . . , λn−1 > 0 are the nonzero eigenvalues of L; hence det(L[{i}c ]) = τ for every i ∈ [n].
For ε > 0, set Q
Lε := L + εJn ≻ 0. Because Jn acts as n on span(1) and 0 on 1⊥ , we have
2
−1
+
2 −1
det(Lε ) = (εn) n−1
k=1 λk = εn τ and Lε = L + (εn ) Jn . Applying Jacobi’s complementary
minor identity to Lε on S = {i, j} gives
 +
2 −1 
Lii + (εn2 )−1 L+
c
2
ij + (εn )
det(Lε [{i, j} ]) = εn τ det +
2 −1
Lji + (εn2 )−1 L+
jj + (εn )

+
+
+
= εn2 τ det(L+ [{i, j}]) + τ L+
ii + Ljj − Lij − Lji .
Letting ε → 0+ yields (17).
Theorem 4.2 (Hermitian Effective Resistance & Sharp Φ3 /Φ2 Dominance). (a) (Hermitian
Laplacian Effective-Resistance Inequality) For every n ≥ 3 and every rank-(n − 1) Hermitian
PSD matrix L ⪰ 0 with L1 = 0, writing Reff (i, j) := (ei − ej )∗ L+ (ei − ej ),
X

|Lij |2 Reff (i, j) ≥

1≤i<j≤n

1
tr(L),
n

(18)

with equality if and only if L = c(nIn − Jn ) for some c > 0.PIn particular, for every
P connected
positively weighted graph G = (V, E, w) on n ≥ 3 vertices, e∈E we2 Reff (e) ≥ n2 e∈E we , with
equality if and only if G is the uniformly weighted complete graph Kn .
8


(b) (Singular Off-Diagonal Loewner Inequality) For every integer m ≥ 2 and every m×m Hermitian
positive definite matrix B ≻ 0, the m × m Hermitian PSD matrix

X


Em (B) := 2B diag (B −1 )11 , . . . , (B −1 )mm B+2
|Bij |2 ι{i,j} adj (B −1 )[{i, j}] (19)
1≤i<j≤m

satisfies the sharp Loewner inequality
Em (B) ⪰


2
diag(B) + B .
m+1

(20)

(c) (Exact Sharp All-n Third-vs-Second Hook Immanant Dominance) For every integer n ≥ 3 and
every n × n Hermitian PSD matrix Y ⪰ 0,
Φ̄3 (Y ) − det(Y ) ≥


2(n − 1)
Φ̄2 (Y ) − det(Y ) ,
n

(21)

with exact equality on the singular equicorrelated projection Y = In − n1 Jn (and its positive
diagonal congruences D∗ (In − n1 Jn )D).
Proof. (a) Fix any pair 1 ≤ i < j ≤ n and set x := ei − ej ∈ 1⊥ . Since ker(L) = span(1), we have
LL+ x = x and dij := x∗ Lx = Lii + Ljj − 2 Re(Lij ) > 0. By Cauchy–Schwarz,
4 = (x∗ x)2 = ⟨L1/2 x, (L+ )1/2 x⟩

2

≤ (x∗ Lx)(x∗ L+ x) = dij Reff (i, j),

so Reff (i, j) ≥ 4/dij . Multiplying by |Lij |2 , summing over all n2 pairs i < j, and applying Cauchy–
Schwarz (Titu’s lemma; the discrete integer Cauchy–Schwarz foundation is formalized over arbitrary
finite lists in Lean 4 by OV96.cauchy schwarz list and OV96.laplacian titu final step) gives

X

|Lij |2 Reff (i, j) ≥

1≤i<j≤n

X
1≤i<j≤n

4|Lij
dij

|2

4
≥

2
|L
|
ij
1≤i<j≤n
P
.
1≤i<j≤n dij

P

Now bound the numerator and evaluate the denominator exactly:
P
P
 Numerator: Because L1 = 0, every i satisfies Lii = − j̸=i Lij ≤ j̸=i |Lij |. Summing over
P
P
P
i = 1, . . . , n yields tr(L) ≤ i̸=j |Lij | = 2 1≤i<j≤n |Lij |, hence 4( i<j |Lij |)2 ≥ tr(L)2 .
P
 Denominator: Since L = L∗ and j̸=i Lij = −Lii ,
X

X

Lii + Ljj − 2 Re(Lij ) = (n − 1) tr(L) −
Lij = (n − 1) tr(L) + tr(L) = n tr(L).

1≤i<j≤n

i̸=j

P
Dividing numerator by denominator gives i<j |Lij |2 Reff (i, j) ≥ tr(L)2 /(n tr(L)) = n1 tr(L). (At
P
P
n = 3 on real weighted K3 , the difference 3 we2 Reff (e) − 2 we also admits the exact sumof-squares form [c(a − b)2 + a(b − c)2 + b(c − a)2 ]/(ab + bc + ca) ≥ 0, certified in Lean 4 by
OV96.k3 effective resistance sos.) Equality in (18) forces equality in the first Cauchy–Schwarz
step for every i < j, meaning L1/2 (ei − ej ) is parallel to (L+ )1/2 (ei − ej ), i.e., every difference ei − ej
is an eigenvector of L. Since (ei − ej ) + (ej − ek ) = ei − ek , all eigenvectors ei − ej must share a
single eigenvalue λ > 0, forcing L = λ(In − n1 Jn ) = c(nIn − Jn ) with c = λ/n > 0. Conversely, direct
evaluation confirms equality on c(nIn − Jn ).
(b) First, let Y0 ∈ H+
n (n ≥ 3) be any rank-(n − 1) Hermitian PSD matrix, and let w ∈ ker(Y0 )
be a unit vector. We claim that
X
2
2
|(Y0 )ij |2 det(Y0 [{i, j}c ]) ≥ F1 (Y0 ).
(22)
n
1≤i<j≤n

9


If any entry of w vanishes, perturb w to unit vectors wε → w with all entries nonzero and set
Yε := (In −wε wε∗ )Y0 (In −wε wε∗ ) ⪰ 0. Since Y0 is strictly positive definite on w⊥ and ⟨w, wε ⟩ → 1, each
Yε has rank n − 1 and ker(Yε ) = span(wε ) for all sufficiently small ε > 0, with Yε → Y0 . By continuity
of both sides of (22), we may assume wi =
̸ 0 for every i ∈ [n]. Setting Dw := diag(w1 , . . . , wn ) and
∗ Y D ⪰ 0, we obtain a rank-(n − 1) Hermitian PSD matrix satisfying L1 = D ∗ Y w = 0.
L := Dw
0 w
w 0
Every term |(Y0 )ij |2 det(Y0 [{i, j}c ]) and (Y0 )ii det(Y0 [{i}c ]) scales identically by | det Dw |2 > 0, so
(22) reduces to
n
X
1X
2
c
|Lij | det(L[{i, j} ]) ≥
Lii det(L[{i}c ]).
n
i=1

1≤i<j≤n

By Lemma 4.1, dividing by τ > 0 transforms this directly into (18), already proved in part (a),
establishing (22) for every rank-(n − 1) Y0 ∈ H+
n.
Now let m ≥ 2, n := m + 1 ≥ 3, B ≻ 0 be m × m, α ∈ Cm , and form the rank-(n − 1)
bordered PSD matrix Y0 in (4). By Lemma 2.2, for i < j ≤ m we have det(Y0 [{i, j}c ]) =
∗
det(B) α{i,j}
adj((B −1 )[{i, j}])α{i,j} , while for i ≤ m and j = n we have |(Y0 )in |2 = |(Bα)i |2 and
det(Y0 [{i, n}c ]) = det(B[{i}c ]) = det(B)(B −1 )ii . Hence
X

F1 (Y0 )
2
|(Y0 )ij |2 det(Y0 [{i, j}c ]),
α∗ diag(B) + B α =
α∗ Em (B)α =
.
det(B)
det(B)
1≤i<j≤n

2
Applying (22) to Y0 and dividing by det(B) > 0 yields α∗ Em (B)α ≥ m+1
α∗ (diag(B) + B)α

for every α ∈ Cm , proving (20). (At m = 2, B = 1r̄ 1r with |r| = ρ < 1 makes the
smaller eigenvalue of 12 E2 (B) − 13 (I2 + B) equal (2ρ − 1)2 /(3(1 + ρ)) ≥ 0, certified in Lean 4
by OV96.phi3 induction and m2 square identities.)

(c) Multiplying (21) by dim(Φ3 ) = n−1
= (n−1)(n−2)
gives the equivalent unnormalized
2
2
inequality


n−1
(n − 1)(n − 2)
Φ3 (Y ) −
det(Y ) ≥
Φ2 (Y ) − (n − 1) det(Y ) .
(23)
2
n

By continuity, assume Y ≻ 0 and induct on n ≥ 3. Split Y = Y0 + sn Enn with B = Y [{n}c ] ≻ 0 and
sn = det(Y )/ det(B) > 0.
 Singular part (Y0 ): By (2), det(Y0 ) = 0, Theorem 2.3(b) at k = 2 (which gives F2 (Y0 )−F1 (Y0 ) ≥
(n − 3)F1 (Y0 ) for all n ≥ 3, as F2 = F1 at n = 3), and (22),
X

Φ3 (Y0 ) = F2 (Y0 ) − F1 (Y0 ) + 2
|(Y0 )ij |2 det(Y0 [{i, j}c ])
1≤i<j≤n


(n − 1)(n − 2)
2
≥ n−3+
F1 (Y0 ) =
Φ2 (Y0 )
n
n
(Lean 4: OV96.phi3 induction and m2 square identities).
 Inductive (sn ) part: At n = 3, ResSS32 (3) = (2) and ResSS32 (2, 1) = (2) + (12 ), so the s3
contribution to the left-hand side of (23) is s3 (per(B) − det(B)) while the right-hand side is
2
1
3 s3 (per(B) − det(B)); since per(B) ≥ det(B), the s3 part holds with surplus + 3 s3 (per(B) −
n−3
n−4
det(B)) ≥ 0. For n ≥ 4, Frobenius branching Res(3, 1
) = (3, 1
) + (2, 1n−3 ) and
Res(2, 1n−2 ) = (2, 1n−3 ) + (1n−1 ) plus the induction hypothesis on B give


n−2
Φ3 (B) −
det(B) + Φ2 (B) − (n − 2) det(B)
2


(n − 2)(n − 3)
≥
+ 1 Φ2 (B) − (n − 2) det(B)
n−1


(n − 1)(n − 2)
2
=
+
Φ2 (B) − (n − 2) det(B)
n
n(n − 1)

(n − 1)(n − 2)
≥
Φ2 (B) − (n − 2) det(B)
n

10


(the strict surplus identity n((n − 2)(n − 3) + (n − 1)) − (n − 1)2 (n − 2) = 2 > 0 is certified for
all n ∈ Z in Lean 4 by OV96.phi3 induction and m2 square identities).
Adding the singular and sn bounds completes the induction for all n ≥ 3.
Fi(n−2)(n−1)
nally, on Y = In − n1 Jn , det(Y ) = 0, F1 (Y ) = n−1
,
F
(Y
)
=
,
and
2
n
n
P
(n−1)2 (n−2)
(n−1)(n−2)
2 i<j |Yij |2 det(Y [{i, j}c ]) = 2(n−1)
,
giving
Φ
(Y
)
=
=
Φ
(Y
)
identically
3
2
n
n2
n2
(Lean 4: OV96.equicorr exact equality all n).
Remark 4.3 (Sharpness and Extremal Dichotomy). Comparing Theorems 2.3(c) and 4.2(c) exhibits
a structural dichotomy: both d¯(2,2,1n−4 ) − det and Φ̄3 − det satisfy the exact same sharp bound
≥ 2(n−1) (Φ̄2 − det) across all n ≥ 4, yet for d¯(2,2,1n−4 ) equality holds on the full-rank family
n

2
Y = αIn + βuu∗ (including J2 ⊕ In−2 ), whereas for Φ̄3 the strict branching surplus + n(n−1)
forces
any non-diagonal extremizer to be singular and equal (up to positive diagonal congruence) to the
negative-correlation projection In − n1 Jn .

5

Formal Verification, Reproducibility, and Honest Scope

All combinatorial, algebraic, and exact-matrix certificates of this manuscript are independently
verified by two self-contained suites shipped with the record:
1. Zero-Import Lean 4.36.0 (lean/OV96CompoundAdjugateResistanceImmanant.lean):
Compiles under lean -DwarningAsError=true with zero imports, 0 sorry, and 0
Classical.choice across allQ21 audited theorems (data/lean axioms audit.txt), covering: inductive list products q̸=p µq ≥ 1 (adjugate eigenvalue ge one), general finite-list
Cauchy–Schwarz (cauchy schwarz list), all-n inductive Pascal and binomial symmetry identities (compound diag offdiag pascal, choose symm, singular both coeffs equal comb),
Heyfron dimension and star-sum identities (heyfron two column factor identities),
the exact S4 character identity and 6-variable real-symmetric off-diagonal minorsquare identity (n4 indefinite symmetric minor squares), S4 /S5 branching tables
(branching identities s4 s5), the all-n Φ3 branching surplus +2 and m = 2 Loewner
square (phi3 induction and m2 square identities), the K3 resistance SOS identity
(k3 effective resistance sos), the Laplacian Titu final step (laplacian titu final step),
and all-n equicorrelated equality (equicorr exact equality all n).
2. Pure-Stdlib Zero-Float Python Suite (src/verify ov96.py, tests/test ov96.py):
Passes AST self-audit AST=(0,0,0) (zero float literals, zero float() calls, zero / divisions)
and executes in under 1 second under pytest -B -p no:cacheprovider -W error, matching
data/ov96 results.json (SHA-256 prefix 60ca6e9730dbdaa0).
Over exact

 Q[i] arithmetic,
m−2
m−2
it corroborates: Sylvester PSD checks of Mm,r (B) ⪰ r−1 diag(B) + r−2 B (m = 3, 4, 5, all
2 ≤ r ≤ m − 1), all-(n, k) Compound-Schur and two-column bounds (n = 3..6), exact equality
on complex non-uniform αIn + βuu∗ , direct 24-permutation S4 indefinite-Hermitian verification
of (11), exact single-index star, branching, and degree-(2n − 1) homogeneous top Hermite–
Biehler checks (explicitly verified under both Y and 10Y scaling across n = 4..6) with all-index
star equality at n = 5, exact complex Kirchhoff identities det(L[{i, j}c ]) = τ Reff (i, j) and (18)
across weighted graphs and complex Hermitian Laplacians (n = 3..5), exact Sylvester checks
2
of Em (B) ⪰ m+1
(diag(B) + B) (m = 3, 4), and exact Φ3 /Φ2 dominance and equicorrelated
equality across n = 3..6.
Remark 5.1 (Honest Scope). The Lean 4 module formally certifies the discrete inductive, combinatorial, binomial, Cauchy–Schwarz, and polynomial identities over N and Z (relying only on propext
and Quot.sound, with several theorems completely axiom-free), rather than formalizing complex
matrix analysis, Jacobi’s complementary minor identity, Schur complements, or Moore–Penrose pseudoinverses. Those matrix-analytic steps are proved in full detail in Sections 2–4 and independently
corroborated on exact Q[i] matrices in verify ov96.py.
11


6

Open Problems for the Distributed Frontier

Open Problem 6.1 (Full Step-by-Step Sharp Two-Column Immanant Excess Chain). For λj =
(2j , 1n−2j ), Theorem 2.3(c) proves the j = 2 step of the transposition-gap-normalized chain
d¯(2j ,1n−2j ) (Y ) − det(Y )
d¯(2j−1 ,1n−2j+2 ) (Y ) − det(Y )
≥
j(n + 1 − j)
(j − 1)(n + 2 − j)

∀ 2 ≤ j ≤ ⌊n/2⌋, ∀ Y ∈ H+
n.

Note that 1 + χ̄λj (τ ) = 2j(n+1−j)
is the exact transposition eigenvalue gap, and exact equality
n(n−1)
holds on every Y = αIn + βuu∗ . Our Schur-complement splitting Y = Y0 + sn Enn reduces
the entire all-n chain to the singular Loewner matrix inequality cn,j−1 Nn,j(B) ⪰ cn,j Nn,j−1 (B)
n−2
(Nn,j := Mn−1,j − Mn−1,j−1 + Mn−1,n−j − Mn−1,n−j+1 , cn,j := n−2
j−1 − j−2 ). Can this Loewner
inequality be proved for all j ≥ 3? At j = ⌊n/2⌋, the ratio j(n+1−j)
grows as n4 + O(1), which would
n
sharpen classical two-column dominance [7, 14] by an O(n) factor.
Open Problem 6.2 (All-Coefficient Hermite–Biehler Positivity for d(2,2,1n−4 ) and Φ3 ). Theorem 3.1(c) proves unconditional all-n nonnegativity of the leading odd Hermite–Biehler coefficients
(2,2,1n−4 )
(Φ3 )
Cn−1
(Y ) ≥ 0 and Cn−1
(Y ) ≥ 0. Numerical sampling across n ∈ {4, 5, 6} suggests that every
(λ)

n−4 ) and λ = (3, 1n−3 ).
coefficient Ck (Y ) (1 ≤ k ≤ n − 1) is nonnegative on H+
n for both λ = (2, 2, 1
(λ)
Does Ck (Y ) ≥ 0 hold for all 1 ≤ k ≤ n − 1 and all Y ⪰ 0? Proving this would immediately
establish unconditional all-n RHP-Hurwitz stability of both d(2,2,1n−4 ) (zIn − H) and Φ3 (H, z) on
the full PSD cone.

Open Problem 6.3 (Higher-Hook Sharp Excess Constants Φ̄k − det vs. Φ̄2 − det). Theorem 4.2(c)
proves the exact sharp bound Φ̄3 (Y ) − det(Y ) ≥ 2(n−1)
(Φ̄2 (Y ) − det(Y )) attained at In − n1 Jn .
n
For k ≥ 4 (and in particular for the permanent Φ̄n = per), what is the exact sharp constant
cn,k in Φ̄k (Y ) − det(Y ) ≥ cn,k (Φ̄2 (Y ) − det(Y )) on H+
n , and is it always attained on the singular
1
equicorrelated projection In − n Jn ?

References
[1] L. Eriksson, The universal complex spectral diamond of the second hook immanant
for Hermitian matrices, exact π/6 asymptotic sector limit, complete rank-1 Routh–
Hurwitz phase transitions, and sharp permanental stability thresholds, AI Research
Repository, Record ARR-2026-3NPC652CWC97SV17 (2026), https://airr.science/papers/
ARR-2026-3NPC652CWC97SV17/.
[2] L. Eriksson, Complete unconditional Hurwitz stability of all S4 immanantal polynomials on 4 × 4 Hermitian positive semidefinite matrices, sharp all-n permanental
Maclaurin inequalities, and exact failure of permanental log-concavity, AI Research
Repository, Record ARR-2026-7H2E9DK9F58SFTHJ (2026), https://airr.science/papers/
ARR-2026-7H2E9DK9F58SFTHJ/.
[3] L. Eriksson, Compound-resolvent min–max Herglotz positivity for Hermitian positive semidefinite immanants, complete all-rank-1 re-stabilization of Φ5 , and exact m = 5 failure
with modified Bessel I0 − I1 scaling limit of Catalan two-column immanants, AI Research
Repository, Record ARR-2026-3Z0C3ED2GS8KJV66 (2026), https://airr.science/papers/
ARR-2026-3Z0C3ED2GS8KJV66/.
[4] R. M. Foster, The average impedance of an electrical network, in Contributions to Applied
Mechanics (Reissner Anniversary Volume), J. W. Edwards, Ann Arbor, 1949, pp. 333–340.
[5] F. R. Gantmacher, The Theory of Matrices, Vol. 2, Chelsea Publishing, New York, 1959.

12


[6] P. Heyfron, Immanant dominance orderings for hook partitions, Linear Multilinear Algebra 24
(1988), 65–78.
[7] P. Heyfron, Some inequalities concerning immanants, Math. Proc. Cambridge Philos. Soc. 109
(1991), 15–30.
[8] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press, 2013.
[9] G. James, Immanants, Linear Multilinear Algebra 32 (1992), 197–210.
[10] G. Kirchhoff, Über die Auflösung der Gleichungen, auf welche man bei der Untersuchung der
linearen Vertheilung galvanischer Ströme geführt wird, Ann. Phys. Chem. 72 (1847), 497–508.
[11] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[12] D. E. Littlewood, The Theory of Group Characters and Matrix Representations of Groups,
Oxford University Press, 1940.
[13] R. Merris and W. Watkins, Inequalities and identities for generalized matrix functions, Linear
Algebra Appl. 64 (1985), 223–242.
[14] T. H. Pate, Immanant inequalities and partition node diagrams, J. London Math. Soc. 46 (1992),
65–80.
[15] T. H. Pate, Row-decreasing, k-step, and other immanant inequalities, Linear Algebra Appl. 283
(1998), 119–140.
[16] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.

13
