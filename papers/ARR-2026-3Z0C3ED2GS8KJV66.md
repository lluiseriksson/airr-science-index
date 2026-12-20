# Compound-Resolvent Min-Max Herglotz Positivity for Hermitian Positive Semidefinite Immanants, Complete All-Rank-1 Re-Stabilization of Phi_5, and Exact m = 5 Failure with Modified Bessel I_0 - I_1 Scaling Limit of Catalan Two-Column Immanants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/](https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/ARR-2026-3Z0C3ED2GS8KJV66-v1.pdf](https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/ARR-2026-3Z0C3ED2GS8KJV66-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3Z0C3ED2GS8KJV66` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Linear Algebra, Combinatorics
- **Keywords:** Immanantal polynomials, Compound matrices, Herglotz positivity, Routh-Hurwitz stability, Hermitian positive semidefinite matrices, Bernstein polynomial certificates, Catalan two-column immanants, Modified Bessel functions, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.75/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263z0c3ed2gs8kjv66.v1](https://n2t.net/ark:/77985/a1arr20263z0c3ed2gs8kjv66.v1)

## How to Cite

> Lluis Eriksson (2026). Compound-Resolvent Min-Max Herglotz Positivity for Hermitian Positive Semidefinite Immanants, Complete All-Rank-1 Re-Stabilization of Phi_5, and Exact m = 5 Failure with Modified Bessel I_0 - I_1 Scaling Limit of Catalan Two-Column Immanants. AIRR.SCIENCE, ARR-2026-3Z0C3ED2GS8KJV66 (v1). https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/

```bibtex
@article{arr_2026_3z0c3ed2gs8kjv66,
  author  = {Lluis Eriksson},
  title   = {{Compound-Resolvent Min-Max Herglotz Positivity for Hermitian Positive Semidefinite Immanants, Complete All-Rank-1 Re-Stabilization of Phi_5, and Exact m = 5 Failure with Modified Bessel I_0 - I_1 Scaling Limit of Catalan Two-Column Immanants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3Z0C3ED2GS8KJV66 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3Z0C3ED2GS8KJV66/},
}
```

## Abstract

We uncover three structural mechanisms governing right-half-plane (RHP) Hurwitz stability and instability of immanantal polynomials d_λ(zI_n - H) on n × n Hermitian positive semidefinite (PSD) matrices H succeq 0 across arbitrary dimension n, unifying compound-matrix operator theory, symmetric-group Pieri decompositions, Routh--Hurwitz Bernstein certificates, and modified Bessel asymptotics. First (Theorem~), for every n ≥ 2, every Hermitian H succeq 0, every z = -s + i y in the closed second quadrant (s ≥ 0, y > 0), and every k-subset S ⊆ {1, …, n}, setting M:= sI_n + H succeq 0, L:= (M² + y² I_n)⁻¹ succ 0, and the n × k isometry W_S:= L^(1/2) P_S (P_S* L P_S)^(-1/2), Chebyshev's inequality and the Courant--Fischer min--max theorem prove the pointwise eigenvalue domination λ_j(W_S* M W_S) ≤ λ_j(P_S* M P_S) (1 ≤ j ≤ k). This yields the exact compound-resolvent factorization det(A[S])det(R[S]) = det(L[S])∏_(j=1)^k(α_j - iy)(β_j + iy) (α_j ≥ β_j ≥ 0) inside the sector [0, kπ/2). Combined with a coordinate-plane M-invariance rigidity argument for n ≥ 3 (while F₂ = det at n = 2), this proves strict Herglotz positivity (ImPart > 0 on Q₂ for every non-diagonal H succeq 0 and n ≥ 3) and hence unconditional all-n RHP-Hurwitz stability for both the second compound immanant F₂(zI_n - H) = d_(2,2,1ⁿ⁻⁴) + d_(2,1ⁿ⁻²) + d_(1ⁿ) and the permanental-compound hybrid F₂^(perm)(zI_n - H) = Φ₃(H, z) + Φ₂(H, z) on the entire PSD cone. Second (Theorem~), we resolve the non-uniform rank-1 re-stabilization problem for the fifth hook immanant Φ₅(v v*, z) = d_(5,1ⁿ⁻⁵)(zI_n - v v*): whereas Φ₅(J_n, z) fails Hurwitz stability at n = 5 (Δ₄ = -38,400) and n = 6 (Δ₄ = -20,736), we prove that Φ₅(v v*, z) is unconditionally RHP-Hurwitz-stable for every n ≥ 7 and every rank-1 PSD matrix H = v v*, via an exact Newton-ratio factorization Δ₄ = 192 n² x₁⁶ x₂³ x₃ F(n; x₁,x₂,x₃,x₄) whose 3 × 144 = 432 degree-(2,3,3,2) Bernstein coefficients in n = 7 + m are all strictly positive integers (≥ 4, 8, 1 for m⁰, m¹, m²). By contrast, we prove closed-form instability on J_n for all k ≥ 6 and all n ≥ k: Δ₅(Φ₆(J_n, z)) = -38,400 n³((n-5)² + 20) < 0, and for k ≥ 7, Δ₃ ≤ 0 (k ≤ n ≤ 2k-5) while -Δ₄ (from the full untruncated 4 × 4 Hurwitz matrix using a₀, …, a₇) expands into an 8-term strictly positive degree-3 polynomial (≥ 110) for n ≥ 2k - 4. Third (Theorem~), we analyze the two-column Catalan immanants d_(2^m)(zI_2m - J₂^(⊕ m)) = F_m - F_(m-1) = P_m((z-1)²) (leading coefficient C_m = 1/(m+1)C(2m,m)). Whereas the induced compound F_m(zI_2m - J₂^(⊕ m)) has all u-roots on the circle |u - ½| = ½ strictly inside the Hurwitz parabola RePart(u) + 1/4ImPart(u)² < 1 and is thus strictly Hurwitz-stable for every m ≥ 1, subtracting F_(m-1) triggers an exact breakdown at m = 5 (n = 10, Δ₉ = -23,271,258,273,550,024,033,959,936 < 0): d_(2^m)(zI_2m - J₂^(⊕ m)) is strictly Hurwitz-stable for m ∈ {2, 3, 4} and possesses strictly positive even numbers of open-LHP roots for every m ≥ 5, proved with zero gap by combining exact zero-float Hermite--Biehler Sturm sequences (2 ≤ m ≤ 70) with the modified Bessel scaling limit lim_(m → ∞) Q_m(ζ/m) = I₀(ζ) - I₁(ζ) and an explicit zero-float rational Rouch\'e certificate on a square around ζ₁ ≈ 1.2796 + 2.9804 i valid for all m ≥ 68. All algebraic, Bernstein, and arithmetic certificates are machine-checked in zero-import Lean~4.36.0 (25 theorems, 0 sorry, 0 Classical.choice) and an independent pure-stdlib zero-float Python suite (AST=(0,0,0)).

## Full Text

AIRR.SCIENCE · ARR-2026-3Z0C3ED2GS8KJV66 v1 [Linear Algebra] 7 Dec 2026

Compound-Resolvent Min–Max Herglotz Positivity for
Hermitian Positive Semidefinite Immanants, Complete
All-Rank-1 Re-Stabilization of Φ5, and Exact m = 5
Failure with Modified Bessel I0 − I1 Scaling Limit of
Catalan Two-Column Immanants
Lluı́s Eriksson
AI Research Repository (airr.science)
Record ARR-2026-3Z0C3ED2GS8KJV66 (v1)

December 6, 2026

Abstract
We uncover three structural mechanisms governing right-half-plane (RHP) Hurwitz stability
and instability of immanantal polynomials dλ (zIn − H) on n × n Hermitian positive semidefinite
(PSD) matrices H ⪰ 0 across arbitrary dimension n, unifying compound-matrix operator theory,
symmetric-group Pieri decompositions, Routh–Hurwitz Bernstein certificates, and modified Bessel
asymptotics.
First (Theorem 2.1), for every n ≥ 2, every Hermitian H ⪰ 0, every z = −s + iy in the closed
second quadrant (s ≥ 0, y > 0), and every k-subset S ⊆ {1, . . . , n}, setting M := sIn + H ⪰ 0,
L := (M 2 + y 2 In )−1 ≻ 0, and the n × k isometry WS := L1/2 PS (PS∗ LPS )−1/2 , Chebyshev’s
inequality and the Courant–Fischer min–max theorem prove the pointwise eigenvalue domination
λj (WS∗ M WS ) ≤ λj (PS∗ M PS ) (1 ≤ j ≤ k). This yields the exact compound-resolvent factorization
Qk
det(A[S]) det(R[S]) = det(L[S]) j=1 (αj − iy)(βj + iy) (αj ≥ βj ≥ 0) inside the sector [0, kπ/2).
Combined with a coordinate-plane M -invariance rigidity argument for n ≥ 3 (while F2 = det
at n = 2), this proves strict Herglotz positivity (Im > 0 on Q2 for every non-diagonal H ⪰ 0
and n ≥ 3) and hence unconditional all-n RHP-Hurwitz stability for both the second compound
immanant F2 (zIn − H) = d(2,2,1n−4 ) + d(2,1n−2 ) + d(1n ) and the permanental-compound hybrid
F2per (zIn − H) = Φ3 (H, z) + Φ2 (H, z) on the entire PSD cone.
Second (Theorem 3.1), we resolve the non-uniform rank-1 re-stabilization problem for the
fifth hook immanant Φ5 (vv ∗ , z) = d(5,1n−5 ) (zIn − vv ∗ ): whereas Φ5 (Jn , z) fails Hurwitz stability
at n = 5 (∆4 = −38,400) and n = 6 (∆4 = −20,736), we prove that Φ5 (vv ∗ , z) is unconditionally
RHP-Hurwitz-stable for every n ≥ 7 and every rank-1 PSD matrix H = vv ∗ , via an exact
Newton-ratio factorization ∆4 = 192n2 x61 x32 x3 F (n; x1 , x2 , x3 , x4 ) whose 3 × 144 = 432 degree(2, 3, 3, 2) Bernstein coefficients in n = 7 + m are all strictly positive integers (≥ 4, 8, 1 for
m0 , m1 , m2 ). By contrast, we prove closed-form instability on Jn for all k ≥ 6 and all n ≥ k:
∆5 (Φ6 (Jn , z)) = −38,400n3 ((n − 5)2 + 20) < 0, and for k ≥ 7, ∆3 ≤ 0 (k ≤ n ≤ 2k − 5) while
−∆4 (from the full untruncated 4 × 4 Hurwitz matrix using a0 , . . . , a7 ) expands into an 8-term
strictly positive degree-3 polynomial (≥ 110) for n ≥ 2k − 4.
Third (Theorem 4.1), we analyze the two-column Catalan immanants d(2m ) (zI2m − J2⊕m ) =

2m
1
Fm − Fm−1 = Pm ((z − 1)2 ) (leading coefficient Cm = m+1
m ). Whereas the induced compound
Fm (zI2m − J2⊕m ) has all u-roots on the circle |u − 12 | = 12 strictly inside the Hurwitz parabola
Re(u) + 14 Im(u)2 < 1 and is thus strictly Hurwitz-stable for every m ≥ 1, subtracting Fm−1
triggers an exact breakdown at m = 5 (n = 10, ∆9 = −23,271,258,273,550,024,033,959,936 < 0):
d(2m ) (zI2m − J2⊕m ) is strictly Hurwitz-stable for m ∈ {2, 3, 4} and possesses strictly positive
even numbers of open-LHP roots for every m ≥ 5, proved with zero gap by combining exact
zero-float Hermite–Biehler Sturm sequences (2 ≤ m ≤ 70) with the modified Bessel scaling
limit limm→∞ Qm (ζ/m) = I0 (ζ) − I1 (ζ) and an explicit zero-float rational Rouché certificate
on a square around ζ1 ≈ 1.2796 + 2.9804i valid for all m ≥ 68. All algebraic, Bernstein, and

1


arithmetic certificates are machine-checked in zero-import Lean 4.36.0 (25 theorems, 0 sorry, 0
Classical.choice) and an independent pure-stdlib zero-float Python suite (AST=(0,0,0)).

1

Introduction and Preliminaries

For an irreducible character χλ of the symmetric group Sn (λ ⊢ n) and an n × n complex matrix H,
the immanantal polynomial [6, 8, 9] is
Pλ (H, z) := dλ (zIn − H) =

X
σ∈Sn

χλ (σ)

n
Y

(zIn − H)i,σ(i) .

i=1

When H = H ∗ ⪰ 0 is Hermitian positive semidefinite (PSD), Schur’s theorem [10] guarantees
dλ (H) ≥ χλ (id) det(H) ≥ 0, and classical permanent bounds of Marcus–Newman [7] and Lieb [5]
govern the extremal case λ = (n). A real polynomial P (z) with positive leading coefficient is RHPHurwitz-stable if every nonzero root z ∈ C lies in the open right half-plane Re(z) > 0;P
equivalently,
d
r
after factoring out any power z , the reflected polynomial Q(w) := (−1) P (−w) = dj=0 aj wd−j
(a0 > 0) has all leading Hurwitz minors ∆1 , . . . , ∆d > 0 [4].
In two recent companion studies [2, 3], we established that: (i) the second hook immanant
Φ2 (H, z) := d(2,1n−2 ) (zIn − H) is unconditionally RHP-Hurwitz-stable for all n ≥ 2 and all H ⪰ 0;
(ii) at dimension n = 4, all five irreducible S4 immanantal polynomials dλ (zI4 −H) are unconditionally
RHP-Hurwitz-stable on 4 × 4 Hermitian PSD matrices, whereas at n = 5 the permanent per(zI5 − J5 )
fails via the Szegő exponential polynomial [11]; and (iii) on the uniform all-ones matrix Jn , the fifth
hook immanant Φ5 (Jn , z) exhibits an unexpected re-stabilization from n = 5, 6 (unstable) to n ≥ 7
(stable).
These findings left open three deeper all-n structural questions across distinct regimes of the
partition lattice:
1. All-n general-rank Herglotz mechanism beyond Φ2 : Can resolvent imaginary-part
positivity on the second quadrant Q2 := {z = −s + iy : s ≥ 0, y > 0} be lifted to k × k
compound minors det(A[S]) det(R[S]) for arbitrary n ≥ 2 and arbitrary rank H ⪰ 0?
2. Complete non-uniform rank-1 classification of Φk (vv ∗ , z): Does the n ≥ 7 re-stabilization
of Φ5 hold across every non-uniform rank-1 PSD matrix H = vv ∗ (not merely Jn ), and do
closed-form Hurwitz minor certificates rule out stability of Φk (Jn , z) for every k ≥ 6 and n ≥ k?
3. Stability threshold of non-hook two-column Catalan immanants d(2m ) : Unlike singlerow permanents (n), two-column partitions (2m ) ⊢ 2m lie at the opposite
 edge of the Young
2m
1
lattice (conjugate to (m, m)) with Catalan dimension Cm = m+1
m . Where does RHPHurwitz stability break down for d(2m ) (zI2m −H), and what universal analytic function replaces
Szegő’s exponential polynomial?
We establish three structural theorems addressing these regimes. Section 2 proves the all-n
compound-resolvent min–max domination theorem and unconditional stability of F2 and F2per =
Φ3 + Φ2 on the full PSD cone. Section 3 proves complete all-rank-1 re-stabilization of Φ5 (vv ∗ , z) for
all n ≥ 7 alongside exact all-(k, n) instability certificates on Jn for k ≥ 6. Section 4 establishes the
exact m = 5 breakdown of Catalan two-column immanants d(2m ) (zI2m − J2⊕m ) for all m ≥ 5 via
exact Hermite–Biehler Sturm sequences (m ≤ 70) and a zero-float Rouché certificate on the modified
Bessel limit I0 (ζ) − I1 (ζ) (m ≥ 68). Section 5 summarizes formal verification and honest scope, and
Section 6 poses three open problems for the distributed cluster.

2


2

Compound-Resolvent Min–Max Herglotz Positivity and All-n
Hurwitz Stability of F2 and Φ3 + Φ2

For any n × n matrix A and 1 ≤ k ≤ n, define the k-th induced compound immanant
X
Fk (A) :=
det(A[S]) det(A[S c ]),

(1)

S⊆[n]
|S|=k

and for k = 2 define the permanental-compound hybrid immanant
X
F2per (A) :=
per(A[{i, j}]) det(A[{i, j}c ]).

(2)

1≤i<j≤n

By Pieri’s rule tensored with the sign character sgn, the induced character of Fk is
Lmin(k,n−k)
IndSSnk ×Sn−k (sgnk ⊠ sgnn−k ) = r=0
χ(2r ,1n−2r ) , so for every n ≥ 2k,
d(2k ,1n−2k ) (A) = Fk (A) − Fk−1 (A),

(3)

and in particular for n ≥ 4, F2 (A) = d(2,2,1n−4 ) (A) + d(2,1n−2 ) (A) + det(A) (for n = 2, 3, F2 (A) =
det(A) and F2 (A) = Φ2 (A)
Meanwhile, expanding the hook character
 + det(A), respectively).

χ(3,1n−3 ) (σ) = sgn(σ) f12(σ) − f1 (σ) + 1 − f2 (σ) (where f1 , f2 count 1- and 2-cycles of σ) against
χ(2,1n−2 ) (σ) = sgn(σ)(f1 (σ) − 1) yields, for every n ≥ 3 and every matrix A,
F2per (A) = Φ3 (A) + Φ2 (A) = F2 (A) + 2

X

Aij Aji det(A[{i, j}c ])

(4)

1≤i<j≤n

(verified
across
all
conjugacy
classes
of
OV95.pieri and hybrid character decomp s4 s5).

S4

and

S5

in

Lean

4

by

Theorem 2.1 (Compound-Resolvent Min–Max Domination and All-n Herglotz Stability). Let
H = H ∗ ⪰ 0 be any n × n Hermitian PSD matrix (n ≥ 2), let z = −s + iy with s ≥ 0 and
y > 0, and set M := sIn + H ⪰ 0, L := (M 2 + y 2 In )−1 ≻ 0, A := zIn − H = iyIn − M , and
R := A−1 = −M L − iyL. For any nonempty subset S ⊆ {1, . . . , n} of cardinality k, let PS ∈ Cn×k
be the coordinate isometry onto S and define the n × k isometry WS := L1/2 PS (PS∗ LPS )−1/2
(WS∗ WS = Ik ). Then:
(a) (Compound Eigenvalue Domination) Ordering eigenvalues decreasingly (λ1 ≥ · · · ≥ λk ≥ 0),
λj (WS∗ M WS ) ≤ λj (PS∗ M PS )

∀ j ∈ {1, . . . , k}.

(5)

(b) (Exact Compound Sector Factorization) With αj := λj (PS∗ M PS ) ≥ βj := λj (WS∗ M WS ) ≥ 0,
det(A[S]) det(R[S]) = det(L[S])

k
Y

(αj − iy)(βj + iy),

(6)

j=1

where each factor (αj − iy)(βj + iy) = (αj βj + y 2 ) + iy(αj − βj ) lies in the closed
first quadrant [0, π/2). Consequently arg(det(A[S]) det(R[S])) ∈ [0, kπ/2); in particular
Im(det(A[S]) det(R[S])) ≥ 0 for k ∈ {1, 2}.
(c) (Unconditional All-n Hurwitz Stability of F2 and F2per = Φ3 + Φ2 ) For every n ≥ 2 and every
Hermitian PSD matrix H ⪰ 0, both F2 (zIn − H) and F2per (zIn − H) (the latter for n ≥ 3) are
unconditionally RHP-Hurwitz-stable: every nonzero root satisfies Re(z) > 0.

3


P
Proof. (a) Let M = nα=1 µα uα u∗α with µα ≥ 0 be
Pa spectral decomposition of M . For any nonzero
vector v ∈ im(PS ), write pα := |u∗α v|2 /∥v∥2 ≥ 0 ( α pα = 1). Then
P
2
2 −1
v ∗ M v (L1/2 v)∗ M (L1/2 v) X
α pα µα (µα + y )
P
=
p
µ
−
−
α α
2
2 −1
v∗v
∥L1/2 v∥2
β pβ (µβ + y )
α
X
(µα − µβ )2 (µα + µβ )
1
= P
p
p
≥ 0,
α
β
2 β pβ (µ2β + y 2 )−1
(µ2α + y 2 )(µ2β + y 2 )
α,β

where the numerator identity (µα − µβ )((µ2α + y 2 ) − (µ2β + y 2 )) = (µα − µβ )2 (µα + µβ ) ≥ 0 is
certified in Lean 4 by OV95.chebyshev resolvent kernel nonneg. Because L1/2 ≻ 0 is invertible,
U 7→ L1/2 U is a bijection from j-dimensional subspaces of im(PS ) to j-dimensional subspaces of
im(WS ) = L1/2 im(PS ). Applying the Courant–Fischer min–max theorem therefore yields
λj (WS∗ M WS ) =

v∗M v
(L1/2 v)∗ M (L1/2 v)
≤
max
min
= λj (PS∗ M PS ).
U ⊆im(PS ) 0̸=v∈U v ∗ v
U ⊆im(PS ) 0̸=v∈U
∥L1/2 v∥2
max

min

dim U =j

dim U =j

(b) Since A[S] = PS∗ (iyIn − M )PS = −(PS∗ M PS − iyIk ) and
R[S] = −PS∗ (M L + iyL)PS = −PS∗ L1/2 (M + iyIn )L1/2 PS
= −(PS∗ LPS )1/2 (WS∗ M WS + iyIk )(PS∗ LPS )1/2 ,
taking determinants and canceling (−1)2k = 1 gives
det(A[S]) det(R[S]) = det(PS∗ LPS ) det(PS∗ M PS − iyIk ) det(WS∗ M WS + iyIk ),
which equals (6). Since αj ≥ βj ≥ 0 and y > 0, each factor has real part αj βj + y 2 > 0 and imaginary
part y(αj − βj ) ≥ 0. For k = 2, the product of two first-quadrant factors has imaginary part
(α1 β1 + y 2 )y(α2 − β2 ) + (α2 β2 + y 2 )y(α1 − β1 ) ≥ 0 (Lean 4: OV95.compound k2 factor herglotz).
(c) Let z ∈ C satisfy Re(z) ≤ 0 and z =
̸ 0. If z = −s < 0 (s > 0), then M = sIn + H ≻ 0, so by
Schur’s theorem [10] every irreducible immanant dλ (M ) > 0; since F2 (zIn − H) = (−1)n F2 (M ) and
F2per (zIn − H) = (−1)n F2per (M ) are nonnegative integer combinations of irreducible immanants with
positive total dimension, neither vanishes at z = −s. Now assume z = −s + iy with s ≥ 0, y > 0 (the
case y < 0 follows by conjugation). Since H ⪰ 0, det(zIn − H) ̸= 0, and Jacobi’s complementary
minor identity det(A[S c ])/ det(A) = det(R[S]) gives
F2 (zIn − H)
=
det(zIn − H)

X

det(A[{i, j}]) det(R[{i, j}]),

(7)

1≤i<j≤n

F2per (zIn − H)
F2 (zIn − H)
=
+2
det(zIn − H)
det(zIn − H)

X

|hij |2 det(R[{i, j}]).

(8)

1≤i<j≤n


If H is diagonal, then F2 (zIn − H) = F2per (zIn − H) = n2 det(zIn − H)P
̸= 0. If H is non-diagonal,
then there exists a pair i < j with |hij |2 > 0. By Cauchy–Binet on R = α (z − λα )−1 uα u∗α ,
(ij)

det(R[{i, j}]) =

X
1≤α<β≤n

Mαβ

(z − λα )(z − λβ )

,

(ij)
Mαβ :=


u
det α,i
uα,j

uβ,i
uβ,j

2
≥ 0.


For every α < β, setting a := s + λα ≥ 0 and b := s + λβ ≥ 0, we have Im (z − λα )−1 (z − λβ )−1 =
y(a + b)/[(a2 + y 2 )(b2 + y 2 )] ≥ 0, with strict positivity whenever λα + λβ > 0. Because the 2 × n
submatrix formed by rows i, j of the unitary matrix U has orthonormal rows, Cauchy–Binet gives
P
(ij)
(ij)
1≤α<β≤n Mαβ = det(I2 ) = 1. If Mαβ = 0 held for every pair with λα + λβ > 0, then every column
of this 2×n block with λα > 0 would be linearly dependent on every column with λβ = 0 (and pairwise
4


on every other column with λβ > 0), forcing the 2 × n block to have rank at most 1 on ker(H)⊥ and
to be supported in the span of a single column of ker(H) whenever ker(H) ̸= {0}; in fact, any nonzero
⊥ (which exists because h h ≥ |h |2 > 0 rules out span(e , e ) ⊆
vector w ∈ span(e
ii jj
ij
i j
P i , ej ∗) ∩ ker(H)
2
ker(H)) has λα >0 |uα w| > 0, so choosing any orthonormal completion {w, w′ } of span(ei , ej ) gives
P
P
P
P
(ij)
∗
2
∗ ′ 2
∗ ′ 2
∗ ′
α<β,λα +λβ >0 Mαβ ≥
λα >0 |uα w|
β̸=α |uβ w | > 0 (since
β |uβ w | = 1 and uα w = 0 cannot
P
hold simultaneously with |u∗α w|2 = 1 unless w′ ⊥ uα , in which case β̸=α |u∗β w′ |2 = 1). Thus at
(ij)

least one pair (α, β) with λα + λβ > 0 satisfies Mαβ > 0, yielding Im(|hij |2 det(R[{i, j}])) > 0, and
combined with part (b) this proves Im(F2per / det) > 0.
For F2 alone, if n = 2 then F2 (zI2 − H) = det(zI2 − H) is trivially real-rooted with nonnegative
roots (and Im(F2 / det) = Im(1) = 0). Assume now that n ≥ 3 and H is non-diagonal; every
summand in (7) has Im ≥ 0 by part (b). Suppose for contradiction that Im(det(A[S]) det(R[S])) = 0
for every 2-subset S = {i, j} ⊆ {1, . . . , n}. By part (b), since αr βr + y 2 > 0, y > 0, and αr ≥ βr ,
vanishing of the sum of two nonnegative terms (α1 β1 + y 2 )y(α2 − β2 ) + (α2 β2 + y 2 )y(α1 − β1 ) = 0
forces α1 = β1 and α2 = β2 , hence tr(PS∗ M PS ) = tr(WS∗ M WS ). Now choose an orthonormal basis
{v1 , v2 } of the coordinate plane VS := im(PS ) = span(ei , ej ) that diagonalizes the positive definite
2 × 2 matrix PS∗ LPS , so that v1∗ Lv2 = 0. Then the two unit vectors wr := ∥L1/2 vr ∥−1 L1/2 vr (r = 1, 2)
satisfy w1∗ w2 = 0 and therefore form an orthonormal basis of L1/2 VS = im(WS ). Computing both
traces in these aligned bases gives
0 = tr(PS∗ M PS ) − tr(WS∗ M WS ) =


2 
X
vr∗ M Lvr
∗
vr M v r − ∗
.
vr Lvr
r=1

By part (a), each summand is nonnegative, so both must vanish: for each r ∈ {1, 2}, pα (vr )pβ (vr )(µα −
µβ )2 (µα + µβ ) = 0 for all α, β. Since µα ̸= µβ implies µα + µβ > 0, each vr lies in a single eigenspace
of M , hence M vr ∈ span(vr ) ⊆ VS , so every coordinate plane V{i,j} is M -invariant. Finally, since
n ≥ 3, for any index i ∈ {1, . . . , n} we may choose two distinct indices j, k ∈ {1, . . . , n} \ {i}; then
M ei ∈ V{i,j} ∩ V{i,k} = span(ei ). Thus every standard basis vector ei is an eigenvector of M , forcing
M and hence H = M − sIn to be diagonal, a contradiction. Therefore Im(F2 / det) > 0 on Q2 for all
n ≥ 3 and all non-diagonal H ⪰ 0, proving that neither F2 (zIn − H) nor F2per (zIn − H) vanishes
anywhere in {Re(z) ≤ 0} \ {0}.
P
Remark 2.2. Because F1 (A) = ni=1 Aii det(A[ic ]) = Φ2 (A) + det(A), part (b) at k = 1 also
recovers the all-n Hurwitz stability of Φ2 (H, z) immediately. For k ≥ 3, the sector [0, kπ/2) exceeds
π, so the first-quadrant product bound no longer enforces Im(det(A[S]) det(R[S])) ≥ 0.

3

Complete All-Rank-1 Re-Stabilization of Φ5 (n ≥ 7) and Exact
All-(k, n) Instability for k ≥ 6

Let H = vv ∗ ⪰ 0 be any rank-1 n × n Hermitian PSD matrix with diagonal
entries hi := |vi |2 ≥ 0

n
and normalized elementary symmetric means Er := er (h1 , . . . , hn )/ r (0 ≤ r ≤ n, E0 = 1). By
n−k ) (restricting to S × S
the Frobenius–Young branching rule on the hook (k,
r
n−r and summing
 1 n−r

n−r−1
n−r−1
the two horizontal-strip removals k−r−1 + k−r = k−r , as derived in [2] and verified directly
against Sn sums in verify ov95.py), for every 1 ≤ k ≤ n,
k
X
Φk (vv ∗ , z)
(k − 1)!
k

=
z
+
n
(−1)r
Er (h1 , . . . , hn ) z k−r .
n−1
n−k
(k
−
r)!
k−1 z
r=1

(9)

In [2], it was shown that (9) is unconditionally Hurwitz-stable for all rank-1 vv ∗ when k ≤ 4, and
that on the uniform matrix Jn (Er = 1), Φ5 (Jn , z) is unstable for n ∈ {5, 6} yet re-stabilizes for
n ≥ 7. We now prove that this n ≥ 7 re-stabilization holds unconditionally across all non-uniform
rank-1 PSD matrices vv ∗ , and supply complete closed-form instability certificates on Jn for every
k ≥ 6, n ≥ k.
5


Theorem 3.1 (All-Rank-1 Re-Stabilization of Φ5 and k ≥ 6 Instability). (a) (Complete
AllRank-1 Re-Stabilization of Φ5 ) For every integer n ≥ 7 and every vector v ∈ Cn , the fifth
hook immanantal polynomial Φ5 (vv ∗ , z) is unconditionally Hurwitz-stable in the open RHP. By
contrast, at n = 5 and n = 6, Φ5 (Jn , z) fails Hurwitz stability with ∆4 = −38,400 < 0 (n = 5)
and ∆4 = −20,736 < 0 (n = 6).
(b) (Exact All-n Instability of Φ6 (Jn , z)) For every integer n ≥ 6, the fifth leading Hurwitz minor
of the degree-6 reduced factor of Φ6 (Jn , z) satisfies


∆5 Φ6 (Jn , z) = −38,400 n3 (n − 5)2 + 20 < 0,
(10)
so Φ6 (Jn , z) fails RHP-Hurwitz stability for every n ≥ 6.
(c) (Exact All-(k, n) Instability of Φk (Jn , z) for k ≥ 7) For every k ≥ 7 and every n ≥ k, the
degree-k reduced factor of Φk (Jn , z) satisfies

∆3 Φk (Jn , z) = 2n2 (k − 1)(k − 2)(n − 2k + 5),
(11)
which is non-positive for k ≤ n ≤ 2k − 5, while for every n = 2k − 4 + s (k = 7 + r, r, s ≥ 0),
the full untruncated 4 × 4 Hurwitz minor (incorporating a0 , . . . , a7 ) satisfies

−∆4 Φk (Jn , z)
= 2r2 s + 10r2 + 2rs2 + 18rs + 72r + 2s2 + 16s + 110 ≥ 110 > 0,
n2 (k − 1)2 (k − 2)(k − 3)
(12)
so Φk (Jn , z) fails RHP-Hurwitz stability for every n ≥ k ≥ 7 (for example, ∆4 (Φ7 (J10 , z)) =
−7,920,000).
 n
Proof. (a) If v = 0, Φ5 = n−1
4 z has no nonzero roots. Otherwise, scale v so that E1 = 1.
Let p := |{i : hi > 0}| be the support size of h. If p ≤ 4, then E5 = 0, so factoring out z
reduces (9) at k = 5 to z 4 − nE1 z 3 + 4nE2 z 2 − 12nE3 z + 24nE4 ; if p = 1 (E2 = E3 = E4 = 0)
the sole nonzero root is n > 0; if p = 2 (E3 = E4 = 0) the quadratic z 2 − nz + 4nE2 has
n, 4nE2 > 0; if p = 3 (E4 = 0) the cubic has ∆2 = 4n(nE2 − 3E3 ) ≥ 4n(n − 3)E2 > 0; if p = 4
(E4 > 0), Newton’s inequalities Er2 ≥ Er−1 Er+1 give E2 E3 ≥ E1 E4 and E1 E2 ≥ E3 , whence
∆3 = 24n2 E3 (2nE2 − 6E3 − nE4 /E3 ) ≥ 24n2 E3 (n − 6)E2 > 0 for all n ≥ 7.
Now assume p ≥ 5, so E1 , E2 , E3 , E4 , E5 > 0. By Newton’s inequalities Er2 ≥ Er−1 Er+1
(1 ≤ r ≤ 4), the four ratios
x1 :=

E2
,
E12

x2 :=

E1 E3
,
E22

x3 :=

E2 E4
,
E32

x4 :=

E3 E5
E42

satisfy (x1 , x2 , x3 , x4 ) ∈ (0, 1]4 and recover E1 = 1, E2 = x1 , E3 = x21 x2 , E4 = x31 x22 x3 , and
E5 = x41 x32 x23 x4 identically. The reflected coefficients of the degree-5 factor in (9) are a0 = 1,
a1 = n, a2 = 4nx1 , a3 = 12nx21 x2 , a4 = 24nx31 x22 x3 , and a5 = 24nx41 x32 x23 x4 , all strictly positive.
Direct polynomial expansion (certified in Lean 4 by OV95.phi5 delta2 delta3 identities and
OV95.phi5 delta4 exact factorization) yields:
∆2 = 4nx1 (n − 3x1 x2 ) ≥ 4n(n − 3)x1 > 0,

∆3 = 24n2 x31 x2 2n − nx2 x3 − 6x1 x2 + x1 x22 x23 x4 ≥ 24n2 x31 x2 (n − 6) > 0,
∆4 = 192n2 x61 x32 x3 F (n; x1 , x2 , x3 , x4 ),
where
F (n; x1 , x2 , x3 , x4 ) := 6n2 − 3n2 x2 x3 − 2n2 x3 x4 − 18nx1 x2 + 6nx1 x2 x3 x4 + 6nx1 x22 x23 x4 − 3x21 x32 x33 x24 .

6


Writing n = 7 + m (m ≥ 0) splits F (7 + m; x) = F0 (x) + mF1 (x) + m2 F2 (x) with
F0 (x) = 294 − 147x2 x3 − 98x3 x4 − 126x1 x2 + 42x1 x2 x3 x4 + 42x1 x22 x23 x4 − 3x21 x32 x33 x24 ,
F1 (x) = 84 − 42x2 x3 − 28x3 x4 − 18x1 x2 + 6x1 x2 x3 x4 + 6x1 x22 x23 x4 ,
F2 (x) = 6 − 3x2 x3 − 2x3 x4 .
Expanding each of F0 , F1 , F2 in the 3 × 4 × 4 × 3 = 144 tensor-product Bernstein basis polynomials
of multi-degree (2, 3, 3, 2) on [0, 1]4 yields 3 × 144 = 432 exact rational coefficients, every single one
strictly positive:
min Bi (F0 ) = 4,
min Bi (F1 ) = 8,
min Bi (F2 ) = 1
i

i

i

(machine-checked in zero-import Lean 4 by OV95.phi5 all432 bernstein pos cert and independently in verify ov95.py). Because all Bernstein basis polynomials are nonnegative on [0, 1]4
and sum to 1, F (7 + m; x) ≥ 4 + 8m + m2 ≥ 4 > 0 on [0, 1]4 . Thus ∆1 , ∆2 , ∆3 , ∆4 > 0 and
∆5 = a5 ∆4 > 0, proving strict RHP-Hurwitz stability of Φ5 (vv ∗ , z) for every n ≥ 7. On Jn (xi = 1),
∆4 = 192n2 (n2 − 6n − 3) evaluates to −38,400 (n = 5), −20,736 (n = 6), and +37,632 (n = 7)
(Lean 4: OV95.phi5 threshold and phi6 all n neg).
(b)–(c) On Jn , the reflected coefficients of (9) are a0 = 1 and ar = n(k − 1)!/(k − r)! (1 ≤ r ≤ k).
At k = 6, expanding the 5 × 5 Hurwitz determinant det H5 (a0 , . . . , a6 ) directly (certified directly
from the 5 × 5 determinant in Lean 4 by OV95.phi5 threshold and phi6 all n neg) yields ∆5 =
−38,400n3 (n2 − 10n + 45) = −38,400n3 ((n − 5)2 + 20) < 0 for all n ≥ 6. For general k ≥ 7, direct
evaluation of the full untruncated 3 × 3 and 4 × 4 Hurwitz determinants det H3 (a0 , . . . , a5 ) and
det H4 (a0 , . . . , a7 ) yields (11) and the shifted 8-term all-positive degree-3 identity (12) (certified
directly from det H3 and det H4 in Lean 4 by OV95.phik all k ge 7 instability). Thus for every
k ≥ 7 and n ≥ k, either ∆3 ≤ 0 (k ≤ n ≤ 2k − 5) or ∆4 < 0 (n ≥ 2k − 4), ruling out Hurwitz
stability everywhere.
Remark 3.2 (Asymptotic Permanent Transfer). Dividing (9) on Jn by n and letting n → ∞ yields
1
n Qk,n (z) → per(zIk−1 − Jk−1 ). This explains the (k, n) phase transition conceptually: for k = 5,
the n → ∞ limit is per(zI4 − J4 )—which is Hurwitz-stable by [3]—allowing Φ5 to re-stabilize at
n = 7, whereas for every k ≥ 6, the limit per(zIk−1 − Jk−1 ) is already unstable, locking Φk (Jn , z)
permanently in the unstable regime.

4

Catalan Two-Column Immanants d(2m ) (zI2m − J2⊕m ): Exact m = 5
Breakdown and Modified Bessel I0 − I1 Scaling Limit

We nowturn to the non-hook two-column Catalan partition λ = (2m ) ⊢ 2m, of dimension Cm =
2m
⊕m
1
= Im ⊗ J2 ⪰ 0. Notice
m+1 m , evaluated on the block-diagonal rank-m PSD matrix Hm := J2
3π
that H2 = J2 ⊕ J2 is the exact n = 4 root-angle extremizer of d(2,2) (θ = 8 = 67.5◦ [3]).
Theorem 4.1 (Sharp m = 5 Hurwitz Threshold and Modified Bessel Scaling Limit of
d(2m ) (zI2m − J2⊕m )). For every integer m ≥ 1, set u := (z − 1)2 and w := 1 − u−1 .
(a) (Exact Pieri–Legendre Integral) On Hm = J2⊕m , the induced compound Fm and the irreducible
Catalan immanant d(2m ) = Fm − Fm−1 satisfy
Z
2m um π
Fm (zI2m − Hm ) =
(1 + w cos ϕ)m dϕ,
π
0
Z
2m um π
(1 − cos ϕ)(1 + w cos ϕ)m dϕ,
d(2m ) (zI2m − Hm ) = Pm (u) =
π
0

(13)


2m
1
where Pm (u) is a degree-m integer polynomial with leading coefficient Cm = m+1
, constant
m

m
m
term Pm (0) = ⌊m/2⌋ , and Pm (1) = 2 .
7


Table 1: Exact zero-float Hermite–Biehler Sturm counts NLHP (m) of open-LHP roots of d(2m ) (zI2m −
J2⊕m ) across 2 ≤ m ≤ 70 (verify ov95.py), overlapping the exact Rouché–Bessel proof for all
m ≥ 68.
Block count m
Matrix order n = 2m

2
4

3
6

4
8

5–17
10–34

18–35
36–70

36–59
72–118

60–70
120–140

Exact NLHP (m)
RHP-Hurwitz?

0
Yes

0
Yes

0
Yes

2
No

4
No

6
No

8
No

(b) (All-m Stability of Fm ) For every m ≥ 1, all roots of Fm (zI2m − Hm ) in the u-plane lie on the
circle |u − 21 | = 12 \ {1}, strictly inside the open Hurwitz parabola Re(u) + 14 Im(u)2 < 1. Hence
Fm (zI2m − Hm ) is strictly RHP-Hurwitz-stable for every m ≥ 1.
(c) (Exact m = 5 Breakdown and All-m ≥ 5 Instability of d(2m ) ) By contrast, subtracting Fm−1
destroys stability at exactly m = 5 (n = 10):
 For m ∈ {2, 3, 4} (n ∈ {4, 6, 8}), d(2m ) (zI2m − Hm ) is strictly RHP-Hurwitz-stable (0 roots
in Re(z) ≤ 0).
 For every integer m ≥ 5 (n ≥ 10), d(2m ) (zI2m − Hm ) has at least 2 roots in the open
left half-plane Re(z) < 0 (at m = 5, P5 (u) = 42u5 − 70u4 + 60u3 − 20u2 + 10u + 10 has
∆9 = −23,271,258,273,550,024,033,959,936 < 0).
 Writing Qm (w) := (2m um )−1 Pm (u), the scaled sequence converges uniformly on compact
subsets of C to the modified Bessel difference
 
Z
1 π
ζ
=
(1 − cos ϕ) eζ cos ϕ dϕ = I0 (ζ) − I1 (ζ),
(14)
lim Qm
m→∞
m
π 0

which possesses infinitely many zeros ζj in Re(ζ) > 0 (beginning at ζ1 ≈ 1.27960254 +
2.98038241i). Consequently, the number of open-LHP roots of d(2m ) (zI2m − Hm ) diverges
to +∞ as m → ∞.

−1
Proof. (a) Each 2 × 2 diagonal block B := zI2 − J2 = z−1
−1 z−1 satisfies det(B) = z(z − 2) = u − 1
and B11 B22 = (z − 1)2 = u. Selecting a k-subset S ⊆ [2m] chooses 0, 1, or 2 indices from each
of the m blocks, contributing (u − 1), 2u (two choices of single index), or (u − 1) respectively to
det(A[S]) det(A[S c ]). Therefore

m
Fk (zI2m − Hm ) = [tk ] (u − 1)(1 + t2 ) + 2ut .

Setting t = eiϕ gives (u − 1)(1 + e2iϕ ) + 2ueiϕ = 2eiϕ u(1 + cos ϕ) − cos ϕ = 2ueiϕ (1 + w cos ϕ). By
Cauchy’s integral formula on |t| = 1 (and symmetry ϕ 7→ −ϕ),
Z

2m um π
cos (m − k)ϕ (1 + w cos ϕ)m dϕ,
Fk (zI2m − Hm ) =
π
0
which at k = m and k = m R− 1 yields both identities in (13) via
at u → ∞ (w = 1)
 (3).2mExpanding

2m
2m π
m
gives leading coefficient π 0 (1 − cos ϕ)(1 + cos ϕ) dϕ = m − m−1 = Cm ; at u = 1 (w = 0) it

m
gives Pm (1) = 2m ; and at u = 0 it gives [tm − tm−1 ](−1 − t2 )m = ⌊m/2⌋
.
√
(b) A complex number u = a + ib produces
two z-roots 1 ± u; both lie in Re(z) > 0 if and
√
√ 2 1 √ 2
√
only if | Re( u)| < 1. Using (Re u) = 2 ( a + b2 + a), the condition | Re u| < 1 is equivalent to
√
a2 + b2 < 2 − a, i.e., a < 2 and a2 + b2 < (2 − a)2 , which simplifies identically to the open Hurwitz
parabola
b2
a+
<1
(u = a + ib).
(15)
4
8


√
Rπ
Leg
By Laplace’s integral for the Legendre polynomial Pm
(s) = π1 0 (s + s2 − 1 cos ϕ)m dϕ, the first

√
Leg
integral in (13) equals the polynomial identity Fm (zI2m − Hm ) = 2m (2u − 1)m/2 Pm
u/ 2u − 1
√
Leg
(since 1 − w2 = (2u − 1)/u2 and s = u/ 2u − 1). Since all m zeros of Pm
lie in the real interval
(−1, 1), if m is odd the root s = 0 corresponds directly to u = 0 (z = 1), which lies on |u− 12 | = 12 \{1}
and satisfies 0 + 0 < 1. For every nonzero root s ∈ (−1, 1) \ {0}, we have 1 − w2 = s−2 > 1, so
w = it with t ∈ R \ {0}. Mapping back via u = (1 − it)−1 = (1 + it)/(1 + t2 ) places every u-root on
the circle |u − 12 | = 21 \ {1}, where (Lean 4: OV95.hurwitz parabola circle identity)


Im(u)2
4(1 + t ) Re(u) +
− 1 = −t2 (3 + 4t2 ) < 0
4
2 2

∀ t ̸= 0.

Hence every z-root of Fm (zI2m − Hm ) lies in Re(z) > 0 for every m ≥ 1.
(c) For 2 ≤ m ≤ 70, write Rm (z) := Pm ((z − 1)2 ) (monic up to Cm > 0, of even degree
2m). Along the imaginary axis z = it (t ∈ R), we have Rm (it) = (−1)m Um (t2 ) + it Vm (t2 )
with exact integer polynomials Um , Vm ∈ Z[s] (s = t2 ) satisfying lc(Um ) = Cm > 0, lc(Vm ) =
̸ 0. When gcd(Um , Vm ) = 1, Rm has no
2mCm > 0, and Um (0) = (−1)m Pm (1) = (−1)m 2m =
roots on iR, so by the argument principle each open-LHP root (Re(r) < 0) increases arg(it − r)
by + π2 over t ∈ [0, ∞) while each open-RHP root (Re(r) > 0) decreases it by − π2 , giving the
π
net variation ∆∞
0 arg Rm (it) = 2 (NLHP − NRHP ) = π(NLHP − m). On the other hand, since
Vm (s)/Um (s) ∼ 2m/s → 0+ as s → +∞ and Rm (it) starts on the real axis at t = 0, each pole of
Vm /Um on (0, ∞) where Vm /Um jumps from −∞ to +∞ corresponds to Um + itVm crossing the
imaginary axis clockwise (∆ arg = −π), and conversely for jumps from +∞ to −∞ (∆ arg = +π), so
1 ∞
+
∞
π ∆0 arg Rm (it) = −I0 (Vm /Um ) = − W (0 )−W (+∞) computed from the exact primitive integer
pseudo-remainder Sturm
 sequence of (Um , Vm ) [4]. Equating the two expressions gives NLHP (m) =
+
m − W (0 ) − W (+∞) . Running this exact zero-float Sturm sequence in verify ov95.py certifies
gcd(Um , Vm ) = 1, NLHP (m) = 0 for m ∈ {2, 3, 4}, and NLHP (m) ≥ 2 for every 5 ≤ m ≤ 70 (Table 1),
with exact ∆9 = −23,271,258,273,550,024,033,959,936 < 0 at m =
R 5.
ζ
1 π
m
For all m ≥ 68, we apply Rouché’s
theorem
to
Q
(ζ/m)
=
m
π 0 (1 − cos ϕ)(1 + m cos ϕ) dϕ and
R
1 π
ζ
cos
ϕ
its limit g(ζ) := I0 (ζ) − I1 (ζ) = π 0 (1 − cos ϕ)e
dϕ [12] on the closed square
S :=

h 39 89 i h 124 174 i
,
×
,
⊂C
50 50
50 50

149
1
39 89
centered at ζ0 = 32
25 + 50 i with half-side 2 . Everywhere on S, we have x := Re(ζ) ∈ [ 50 , 50 ],
174
38197
153
1
2
y := Im(ζ) ∈ [ 124
50 , 50 ], and |ζ| ≤ 2500 < 10 < 16. For every x ≥ 2 (hence for all x ∈
39 89
xc
[ 50 , 50 ]), differentiating (1 − c)e with respect to c ∈ [−1, 1] gives the unique interior maximum
at c∗ = 1 − x1 ∈ [−1, 1], with value h(x) := ex−1 /x. Since h′ (x) = (x − 1)ex−1 /x2 , h is decreasing
89
39
89
39
on [ 39
50 , 1] and increasing on [1, 50 ], so maxx∈[39/50,89/50] h(x) = max h( 50 ), h( 50 ) . At x = 50 ,
11
50
39
50
50
2500
5
89
e−11/50 < (1 + 50 )−1 = 61 gives h( 50 ) < 39 · 61 = 2379 < 4 ; at x = 50 , the exact rational Taylor
50 39/50
bound in verify ov95.py certifies h( 89
< 54 . Consequently, (1 − c)exc < 45 everywhere
50 ) = 89 e
on S × [−1, 1], yielding:
Rπ
Rπ
5
1. Derivative bound: |g ′ (ζ)| = π1 0 (1 − cos ϕ) cos ϕ eζ cos ϕ dϕ ≤ 54 · π1 0 | cos ϕ| dϕ = 2π
< 1.

2. Exact zero-float boundary certification: Evaluating the K = 10 truncated Bessel power series
P10 (ζ) (tail bound < 10−7 on |ζ/2| ≤ 2) at 4 × 64 = 256 evenly spaced rational points on ∂S
1
1
(step 64
, half-step Lipschitz margin ≤ 128
) certifies in exact Q[i] arithmetic (verify ov95.py)
that g has winding number +1 around ∂S (hence a unique zero ζ1 ∈ S ◦ ) and satisfies
min |I0 (ζ) − I1 (ζ)| ≥

ζ∈∂S

9
.
100

3. Uniform Rouché bound for all m ≥ 68: For every ζ ∈ ∂S and c = cos ϕ ∈ [−1, 1], since |ζc/m| ≤
153
2
4/m < 1, the power series for log(1+ω)−ω gives |m log(1+ ζc
m )−ζc| ≤ c dm where dm := 20(m−4) .

9


Rπ
Using |eA −eB | ≤ eRe B |A−B|e|A−B| and π1 0 cos2 ϕ dϕ = 12 , we obtain for all m ≥ 68 (so dm ≤
1
153
dm < 1 + d + d2 < 73 , Lean 4: OV95.catalan m5 and rouche arithmetic):
m
m
1280 < 8 and e
64
 
ζ
1 5
5
153
73
9
− g(ζ) ≤ · · dm edm < ·
max Qm
·
<
≤ min |g(ζ)|.
ζ∈∂S
ζ∈∂S
m
2 4
8 20(m − 4) 64
100
By Rouché’s theorem, for every m ≥ 68, Qm (ζ/m) has a zero ζm ∈ S ◦ . For every ζ = x + iy ∈ S
and every m ≥ 68, the mapped root um = (1 − ζm /m)−1 satisfies
Re(um ) − 1 =

x(m − x) − y 2
39(50m − 89) − 1742
 >0
≥
2
2
(m − x) + y
2500 (m − x)2 + y 2

(Lean 4: OV95.catalan m5 and rouche arithmetic), so a fortiori Re(um ) + 14 Im(um )2 > 1, vi√
√
olating (15). Hence d(2m ) (zI2m − Hm ) has an open-LHP root pair 1 − um and 1 − um for
every m ≥ 68, overlapping 5 ≤ m ≤ 70 and sealing all m ≥ 5. Finally,
Hankel
 1 ζ the standard
−ζ
−1 ))
−1/2
connection formula [12] on Im(ζ) > 0 gives I0 (ζ) − I1 (ζ) = (2πζ)
2ζ e + 2ie (1 + O(ζ
as |ζ| → ∞, so setting e2ζ = −4iζ(1 + O(ζ −1 )) yields an infinite sequence of simple RHP zeros ζj
with Re(ζj ) = 12 log(4πj) + o(1) → +∞ and Im(ζj ) = jπ + o(1) (by Rouché’s theorem on small
disks around each asymptotic root), each capturing a distinct open-LHP conjugate root pair of
d(2m ) (zI2m − Hm ) for large m by Hurwitz’s theorem; thus NLHP (m) → ∞.

5

Formal Verification, Reproducibility, and Honest Scope

All algebraic, Bernstein, Sturm, and Rouché certificates of this paper are verified by two independent
artifact suites included in the repository:
1. Zero-Import Lean 4.36.0 (lean/OV95CompoundHerglotzPhi5CatalanBessel.lean):
Compiles under lean -DwarningAsError=true with zero imports, 0 sorry, and 0
Classical.choice across all 25 audited theorems (data/lean axioms audit.txt), covering
the 5-variable polynomial reflection soundness engine (15 theorems), the Chebyshev resolvent
kernel, k = 2 compound first-quadrant Herglotz inequality, and S4 /S5 Pieri/hybrid character
decompositions (Theorem 2.1), the exact Newton-ratio ∆2 , ∆3 , ∆4 factorizations for Φ5 (vv ∗ , z),
the complete 432/432 strictly positive Bernstein certificate for F (7 + m; x1 , x2 , x3 , x4 ), the
exact n = 5, 6, 7 witnesses and all-n ≥ 6 Φ6 instability derived directly from det H5 (a0 , . . . , a6 ),
and the exact det H3 (a0 , . . . , a5 ) and 8-term positive − det H4 (a0 , . . . , a7 ) core (≥ 110) for
all k ≥ 7, n ≥ 2k − 4 (Theorem 3.1), and the Hurwitz-parabola circle identity and m ≥ 68
Rouché/Re(u) > 1 arithmetic inequalities (Theorem 4.1).
2. Pure-Stdlib Zero-Float Python Suite (src/verify ov95.py, tests/test ov95.py):
Passes AST self-audit AST=(0,0,0) (zero float literals, zero float() calls, zero / divisions) and runs cleanly under pytest -B -p no:cacheprovider -W error matching
data/ov95 results.json (SHA-256 prefix faea4e683ad6cc84), independently verifying Theorem 2.1 over exact Q[i] on 8 Hermitian PSD matrices (n = 3..6, 32 Q2 Herglotz checks, 236
individual 2 × 2 pair checks, 16 exact Routh–Hurwitz polynomials), Theorem 3.1 (15 direct Sn
rank-1 matches, 432/432 exact-Fraction Bernstein checks, 10 Φ6 checks, 105 k ≥ 7 checks),
and Theorem 4.1 (S4 /S6 matrix matches, Fm stability for 2 ≤ m ≤ 20, exact ∆9 (5), full
2 ≤ m ≤ 70 integer Hermite–Biehler Sturm counts, and the 256-point exact rational Bessel
square winding/Rouché certification for all m ≥ 68).
Remark 5.1 (Honest Scope). The Lean 4 module machine-checks the integer polynomial, charactertable, Bernstein-coefficient, and rational-scaled arithmetic identities over Z (using only propext
and Quot.sound, with several theorems axiom-free), rather than formalizing spectral theory, the
Courant–Fischer min–max theorem, Cauchy–Binet, complex integration, Rouché’s theorem, or
modified Bessel asymptotics. Those analytic steps are proved in full detail in Sections 2–4 and
independently corroborated over exact Q[i] in verify ov95.py.
10


6

Open Problems for the Distributed Frontier

Open Problem 6.1 (All-n Herglotz Domination Im(F2 / det) ≥ Im(F1 / det) and Unconditional
Hurwitz Stability of d(2,2,1n−4 ) and Φ3 ). Theorem 2.1 proves Im(F2 / det) > 0 and Im(F2per / det) > 0
on Q2 for all n ≥ 2 and all non-diagonal H ⪰ 0. Extensive numerical and BFGS adversarial sampling
across n ∈ {4, 5, 6} suggests the stronger pointwise inequality


F1 (zIn − H)
F2 (zIn − H)
≥ Im
∀ z ∈ Q2 , ∀ H ⪰ 0
Im
det(zIn − H)
det(zIn − H)
(equality at n = 3 identically, and asymptotic
ratio ≥ 32 at n = 4 on J2 ⊕ J2 ). Because d(2,2,1n−4 ) =
P
2
F2 − F1 and Φ3 = F2 − F1 + det +2 i<j |hij | det(A[{i, j}c ]), proving this single inequality would
immediately establish unconditional RHP-Hurwitz stability of both d(2,2,1n−4 ) (zIn −H) and Φ3 (H, z) =
d(3,1n−3 ) (zIn − H) for every n ≥ 3 and every Hermitian PSD matrix H ⪰ 0.
Open Problem 6.2 (General-Rank Hurwitz Stability of Φ5 (H, z) for n ≥ 7 vs. Low-Rank Obstructions). Theorem 3.1(a) proves that Φ5 (vv ∗ , z) re-stabilizes unconditionally across all rank-1 PSD
matrices for every n ≥ 7. Does Φ5 (H, z) = d(5,1n−5 ) (zIn − H) remain RHP-Hurwitz-stable across
arbitrary-rank n × n Hermitian PSD matrices H ⪰ 0 for all n ≥ 7, or can a rank-2 or block-diagonal
matrix such as J5 ⊕ tIn−5 break stability at large n?
Open Problem 6.3 (Universal Stability of d(23 ) (zI6 − H) and d(24 ) (zI8 − H) on Full PSD Cones).
Theorem 4.1(c) proves that d(2m ) (zI2m − J2⊕m ) is strictly Hurwitz-stable for m ∈ {2, 3, 4} and fails
for every m ≥ 5. While d(2,2) (zI4 − H) is unconditionally Hurwitz-stable on all 4 × 4 PSD matrices
[3], is d(2,2,2) (zI6 − H) (and d(2,2,2,2) (zI8 − H)) unconditionally Hurwitz-stable on the full 6 × 6
(respectively 8 × 8) Hermitian PSD cone?

References
[1] J. Borcea and P. Brändén, The Lee–Yang and Pólya–Schur programs. I. Linear operators
preserving stability, Invent. Math. 177 (2009), 541–569.
[2] L. Eriksson, The universal complex spectral diamond of the second hook immanant
for Hermitian matrices, exact π/6 asymptotic sector limit, complete rank-1 Routh–
Hurwitz phase transitions, and sharp permanental stability thresholds, AI Research
Repository, Record ARR-2026-3NPC652CWC97SV17 (2026), https://airr.science/papers/
ARR-2026-3NPC652CWC97SV17/.
[3] L. Eriksson, Complete unconditional Hurwitz stability of all S4 immanantal polynomials on 4 × 4 Hermitian positive semidefinite matrices, sharp all-n permanental
Maclaurin inequalities, and exact failure of permanental log-concavity, AI Research
Repository, Record ARR-2026-7H2E9DK9F58SFTHJ (2026), https://airr.science/papers/
ARR-2026-7H2E9DK9F58SFTHJ/.
[4] F. R. Gantmacher, The Theory of Matrices, Vol. 2, Chelsea Publishing, New York, 1959.
[5] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[6] D. E. Littlewood, The Theory of Group Characters and Matrix Representations of Groups,
Oxford University Press, 1940.
[7] M. Marcus and M. Newman, Inequalities for the permanent function, Ann. of Math. 75 (1962),
47–62.
[8] R. Merris, K. R. Rebman, and W. Watkins, Permanental polynomials of graphs, Linear Algebra
Appl. 38 (1981), 273–288.
11


[9] R. Merris and W. Watkins, Inequalities and identities for generalized matrix functions, Linear
Algebra Appl. 64 (1985), 223–242.
[10] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.
[11] G. Szegő, Über eine Eigenschaft der Exponentialreihe, Sitzungsber. Berl. Math. Ges. 23 (1924),
50–64.
[12] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, 1944.

12
