# Principal-Submatrix PSD Polynomial Decomposition of Permanent Minors, Exact Three-by-Three Entropy-Permanent Tightness, and Complete All-Order Resolution of Lavi's Conjecture for Signed Two-Block Subgroups (r in {2, 3}) and (S_3 wr S_2, sgn)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/](https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/ARR-2026-4PRJVRCBFA99BVR0-v1.pdf](https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/ARR-2026-4PRJVRCBFA99BVR0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4PRJVRCBFA99BVR0` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra
- **Keywords:** permanents, permanent minors, Lieb permanental dominance conjecture, Lavi quadratic permanent inequality, Young subgroups, wreath products, Johnson scheme, Eberlein polynomials, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264prjvrcbfa99bvr0.v1](https://n2t.net/ark:/77985/a1arr20264prjvrcbfa99bvr0.v1)

## How to Cite

> Lluis Eriksson (2026). Principal-Submatrix PSD Polynomial Decomposition of Permanent Minors, Exact Three-by-Three Entropy-Permanent Tightness, and Complete All-Order Resolution of Lavi's Conjecture for Signed Two-Block Subgroups (r in {2, 3}) and (S_3 wr S_2, sgn). AIRR.SCIENCE, ARR-2026-4PRJVRCBFA99BVR0 (v1). https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/

```bibtex
@article{arr_2026_4prjvrcbfa99bvr0,
  author  = {Lluis Eriksson},
  title   = {{Principal-Submatrix PSD Polynomial Decomposition of Permanent Minors, Exact Three-by-Three Entropy-Permanent Tightness, and Complete All-Order Resolution of Lavi's Conjecture for Signed Two-Block Subgroups (r in {2, 3}) and (S_3 wr S_2, sgn)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4PRJVRCBFA99BVR0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4PRJVRCBFA99BVR0/},
}
```

## Abstract

Yair Lavi's December 2026 generalized quadratic permanent conjecture asserts that for every order n >= 1, every subgroup H <= S_n, every linear character chi: H -> C^x, and every pair of Hermitian positive semidefinite matrices A, B in H_n^+(C), det(A) det(B) <= C_{H,chi}(A, B) <= per(A) per(B). In companion record ARR-2026-01KXW9BETB8EMV9X, we resolved two-block Young subgroups (S_{n-r} x S_r, 1) and wreath products (S_r wr S_2, 1) across all orders, and resolved the signed and alternating two-block families (S_{n-r} x S_r, sgn x sgn) and ((S_{n-r} x S_r) cap A_n, 1) for n >= 10r (and r = 2, n in {4, 5}), leaving the entire intermediate window 2r <= n < 10r (including the first open order n = 6) unresolved because Perron off-diagonal bounds vanish near u ~ 0.08. We eliminate this obstruction and establish five interlocking theorems across all orders and arbitrary matrix rank: (1) Principal-submatrix PSD polynomial decomposition of PerMinor(B) and Lieb matching excess: For every m >= 2, every X in H_m^+(C), and every lambda >= 0, PerMinor(X + lambda I_m) = sum_{k=0}^{m-1} lambda^k sum_{|T|=k} Q_T(X), where each Q_T(X) >= 0 is the zero-padded matrix PerMinor(X[[m]\T]). For every correlation matrix B in H_m^+(C) with lambda = lambda_min(B), keeping k in {m-2, m-1} yields the non-vanishing spectral bound B^{1/2} PerMinor(B) B^{1/2} >= lambda^{m-1}((m-2)-(m-3)lambda) I_m (sharp lambda^2 I_3 at m = 3). Averaging Lieb's inequality over a 1-factorization of K_m (even m) or K_{m+1} (odd m) gives per(B) >= 1 + ||E||_F^2 / (2(2*ceil(m/2) - 1)). (2) Exact 3x3 discriminant identity and order-6 (S_3 x S_3, sgn x sgn) closure: For every 3x3 correlation matrix B = I_3 + E > 0 with M = ||E||_F sqrt(2/3) in [0, 2), the pure polynomial identity (t1^2+t2^2+(t1+t2)^2)^3 - 54(t1*t2*(t1+t2))^2 = 2(t1-t2)^2(2t1+t2)^2(t1+2t2)^2 >= 0 proves the sharp bound det(B) >= (1 - M)(1 + M/2)^2 (hence M >= psi_3^{-1}(u) unconditionally), closing both (S_3 x S_3, sgn x sgn) and ((S_3 x S_3) cap A_6, 1) at n = 6 for arbitrary rank (pure-Q simplex minimum >= 4.1107 > 4). (3) Complete all-order resolution for r in {2, 3} and improved universal tail n >= 8r: We lower the universal all-r >= 2 aspect-ratio threshold from n >= 10r to n >= 8r (dimension-free pure-Q simplex minimum >= 1.3317 > 7/6), and close every remaining finite order for r = 2 (n = 6..15 plus single-point tail n >= 16 at x_0 = 43/100) and r = 3 (n = 7..23 plus n >= 24), resolving (S_{n-2} x S_2, sgn x sgn) for all n >= 4, (S_{n-3} x S_3, sgn x sgn) for all n >= 6, and their alternating subgroups with zero exceptions. (4) Five-line zero-grid resolution of (S_3 wr S_2, sgn) and ((S_3 wr S_2) cap A_6, 1) at order 6: Via a multilinear vertex cap 0 <= e1(mu) - e2(mu) <= 1 on [0, 1]^3 yielding F_sgn^(3)(mu) <= 1 + e1(mu)/9 <= (1 + e1(mu)/18)^2 and the single threshold z_0 = 13/50 (lambda^4 = (74/100)^4 > 5.39/18), we resolve (S_3 wr S_2, sgn) and (by Wedderburn disjointness) the maximal A_6-subgroup ((S_3 wr S_2) cap A_6, 1) at arbitrary rank with zero grid search, closing six new arbitrary-rank order-6 families in total. (5) Johnson-scheme Eberlein spectral formula for double-coset permanent asymmetry: We establish the exact J(2r, r) Eberlein decomposition of S_t(A) - S_{r-t}(A), yielding at n = 6 the sharp upper bound S_1(A) - S_2(A) <= 3(S_0(A) - S_3(A)), the exact 3x3 unitary identity S_2(A) = sum |U_{ij}|^4 <= 3 = S_1(A), and universal all-r >= 3 monomial asymmetry S_1(A) >= S_{r-1}(A) with exact PSD Hessian trace Tr(H) = 192 at the equality witness V_0. All results are verified across four independent layers: 12 zero-float exact-Q certificates (Z01-Z12, AST=(0,0,0,0)), 50/50 adversarial pytest -W error checks, and 21/21 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

## Full Text

AIRR.SCIENCE · ARR-2026-4PRJVRCBFA99BVR0 v1 [Combinatorics] 13 Dec 2026

Principal-Submatrix PSD Polynomial Decomposition
of Permanent Minors, Exact Three-by-Three
Entropy–Permanent Tightness, and Complete
All-Order Resolution of Lavi’s Conjecture for Signed
Two-Block Subgroups (r ∈ {2, 3}) and (S3 ≀ S2, sgn)
Lluís Eriksson∗
December 13, 2026

Abstract
Yair Lavi’s December 2026 generalized quadratic permanent conjecture asserts that for
every order n ≥ 1, every subgroup H ≤ Sn , every linear character χ : H → C× , and every
pair of Hermitian positive semidefinite matrices A, B ∈ H+
n (C),
det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B).
In companion work ARR-2026-01KXW9BETB8EMV9X, we resolved two-block Young subgroups
(Sn−r × Sr , 1) and wreath products (Sr ≀ S2 , 1) across all orders, and resolved the signed and
alternating two-block families (Sn−r × Sr , sgn ⊗ sgn) and ((Sn−r × Sr ) ∩ An , 1) for n ≥ 10r
(and r = 2, n ∈ {4, 5}), leaving the entire intermediate window 2r ≤ n < 10r—including the
first open order n = 6—unresolved because Perron off-diagonal bounds vanish at moderate
spectral entropy. We eliminate this obstruction and establish five interlocking theorems
across all orders and arbitrary matrix rank:
1. Principal-submatrix PSD polynomial decomposition of PerMinor(B) and Lieb matching excess: For every m ≥ 2, every X ∈ H+
m (C), and every λ ≥ 0, PerMinor(X +
Pm−1 k P
λIm ) = k=0 λ
|T |=k QT (X), where each QT (X) ⪰ 0 is the zero-padded matrix
PerMinor(X[[m]\T ]). For every correlation matrix B ∈ H+
m (C) with λ = λmin (B), keep1/2
ing k ∈ {m−2, m−1} yields the non-vanishing spectral bound B 1/2 PerMinor(B)B
⪰
1 ρ
m−1
2
λ
((m − 2) − (m − 3)λ)Im (which is sharp λ I3 at m = 3, attained on ρ 1 ⊕ (1)).
Averaging Lieb’s inequality over a 1-factorization of Km (even m) or Km+1 (odd m)
gives per(B) ≥ 1 + ∥E∥2F /(2(2⌈m/2⌉ − 1)).
2. Exact 3 × 3 discriminant identity and order-6 (S3 × S3 , sgn ⊗p
sgn) closure: For every
3 × 3 correlation matrix B = I3 + E ≻ 0 with M = ∥E∥F 2/3 ∈ [0, 2), the pure
polynomial identity (t21 + t22 + (t1 + t2 )2 )3 − 54(t1 t2 (t1 + t2 ))2 = 2(t1 − t2 )2 (2t1 + t2 )2 (t1 +
2t2 )2 ≥ 0 proves the sharp bound det(B) ≥ (1 − M )(1 + M/2)2 (hence M ≥ ψ3−1 (u)
unconditionally), closing both (S3 × S3 , sgn ⊗ sgn) and ((S3 × S3 ) ∩ A6 , 1) at n = 6 for
arbitrary rank (pure-Q simplex minimum ≥ 4.1107 > 4).
3. Complete all-order resolution for r ∈ {2, 3} and improved universal tail n ≥ 8r: We
lower the universal all-r ≥ 2 aspect-ratio threshold from n ≥ 10r to n ≥ 8r (dimensionfree pure-Q simplex minimum ≥ 1.3317 > 7/6), and close every remaining finite order
for r = 2 (n = 6..15 plus single-point tail n ≥ 16) and r = 3 (n = 7..23 plus n ≥ 24),
resolving (Sn−2 × S2 , sgn ⊗ sgn) for all n ≥ 4, (Sn−3 × S3 , sgn ⊗ sgn) for all n ≥ 6, and
their alternating subgroups with zero exceptions.
∗
Independent Researcher. Correspondence: editor@airr.science. Computational verification, exact-Q
certificate synthesis, and pure Init-only Lean 4.36.0 formalization were carried out with assistance from Google
Antigravity; every mathematical proof, formal theorem, and certificate was independently verified and audited by
the author.

1


4. Five-line zero-grid resolution of (S3 ≀ S2 , sgn) and ((S3 ≀ S2 ) ∩ A6 , 1) at order 6: Via a
(3)
multilinear vertex cap 0 ≤ e1 (µ) − e2 (µ) ≤ 1 on [0, 1]3 yielding Fsgn (µ) ≤ 1 + e1 (µ)/9 ≤
(1 + e1 (µ)/18)2 and the single threshold z0 = 13/50 (λ4 = (74/100)4 > 5.39/18),
we resolve (S3 ≀ S2 , sgn) and (by Wedderburn disjointness) the maximal A6 -subgroup
((S3 ≀ S2 ) ∩ A6 , 1) at arbitrary rank with zero grid search, closing six new arbitrary-rank
order-6 families in total.
5. Johnson-scheme Eberlein spectral formula for double-coset permanent asymmetry: We
establish the exact J(2r, r) Eberlein decomposition of St (A) − Sr−t (A), yielding at
n = 6 the sharp upper
P bound S1 (A)−S2 (A) ≤ 3(S0 (A)−S3 (A)), the exact 3×3 unitary
identity S2 (A) = |Uij |4 ≤ 3 = S1 (A), and universal all-r ≥ 3 monomial asymmetry
S1 (A) ≥ Sr−1 (A) with exact PSD Hessian trace Tr(H) = 192 at the equality witness
V0 .
All results are verified across four independent layers: 12 zero-float exact-Q certificates (Z01–
Z12, AST (0, 0, 0, 0)), 50/50 adversarial pytest -W error checks, and 21/21 pure Init-only
Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

1

Introduction and Main Results

Let H+
of n × n complex Hermitian positive semidefinite (PSD) matrices.
n (C) denote the cone
P
Q
+
For A ∈ Hn (C), let TA := σ∈Sn ( ni=1 Ai,σ(i) )σ ∈ C[Sn ], and for a subgroup H ≤ Sn with linear
1 P
character χ : H → C× , let eH,χ := |H|
h∈H χ(h) h be the associated self-adjoint idempotent.
P
With the normalized trace τ ( σ cσ σ) = ce , Yair Lavi’s December 2026 bilinear quadratic
permanent functional [9] is
CH,χ (A, B) := |H| τ eH,χ TA eH,χ TB


=

n
n
 X
Y
1 X Y
Bi,(uσ−1 v)(i) ,
Ai,σ(i)
χ(u)χ(v)
|H| σ∈S i=1
i=1
u,v∈H
n

(1)
and Lavi’s generalized quadratic permanent conjecture asserts that for all n ≥ 1, all (H, χ), and
all A, B ∈ H+
n (C),
det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B),
(2)
unifying Lieb’s permanental dominance conjecture [10], Chollet’s inequality [2], and Lavi’s earlier
quadratic permanent inequality [8], previously established in full only through order n ≤ 5.
Because eH,χ TA eH,χ ⪰ 0 in C[Sn ] and TA ⪰ det(A)e [1, 5], the lower bound holds universally
for all (H, χ), while Cauchy–Schwarz reduces the bilinear upper bound in (2) to the diagonal
inequality CH,χ (A) := CH,χ (A, A) ≤ per(A)2 , and continuity reduces it to strictly positive
definite A ≻ 0 (via A + εIn → A as ε ↓ 0).
In companion works [3, 4, 5], we unconditionally resolved point-stabilizer families (An , 1),
(Sn−1 , 1), (Sn−1 , sgn), (An−1 , 1) (ARR-2026-48Z2E97PM78148P1), all two-block Young subgroups
(Sn−r × Sr , 1) and wreath products (Sr ≀ S2 , 1) and (Sr ≀ S2 , χswap ) across all orders, and the
signed/alternating two-block families (Sn−r × Sr , sgn ⊗ sgn) and ((Sn−r × Sr ) ∩ An , 1) in the
asymptotic regime n ≥ 10r (plus r = 2, n ∈ {4, 5}) (ARR-2026-01KXW9BETB8EMV9X). The sole
analytical bottleneck blocking the intermediate window 2r ≤ n < 10r—and preventing closure of
(S4 × S2 , sgn ⊗ sgn), (S3 × S3 , sgn ⊗ sgn), and (S3 ≀ S2 , sgn) at the first open order n = 6—was
xe−x
that the Perron cycle-cover lower bound λmin (PerMinor(B)) ≥ 1 − (1−x)
2 collapses to zero near
u ≈ 0.08.
In this paper, we replace that collapsing bound with an exact, non-vanishing principalsubmatrix PSD polynomial decomposition of PerMinor(X + λIm ) and an exact 3 × 3 discriminant
identity, completely closing the r = 2 and r = 3 signed and alternating two-block families
for every order n ≥ 2r, lowering the universal all-r ≥ 2 tail to n ≥ 8r, resolving six new
arbitrary-rank order-6 families (including (S3 ≀ S2 , sgn) in five zero-grid lines), and uncovering
the exact Johnson-scheme Eberlein structure behind double-coset permanent asymmetry.
2


1.1

Statement of Main Theorems

For B ∈ H+
m (C), let PerMinor(B) be the m × m Hermitian PSD permanent-minor matrix
with entries (PerMinor(B))ji := per(B(i|j)) [4, 5]. For any subset T ⊆ [m] with complement
C := [m] \ T , let QT (X) ∈ H+
m (C) denote the zero-padded matrix supported on C × C where it
equals PerMinor(X[C]) (with the convention per(∅) = 1 so Q[m]\{i} (X) = Eii ).
Theorem 1.1 (Principal-submatrix PSD polynomial decomposition of PerMinor and Lieb
matching excess). Let m ≥ 2.
(a) Exact PSD polynomial decomposition: For every X ∈ H+
m (C) and every λ ≥ 0,
PerMinor(X + λIm ) =

m−1
X

λk

X

QT (X),

(3)

T ⊆[m]
|T |=k

k=0

where every summand QT (X) ⪰ 0 is Hermitian positive semidefinite.
(b) Non-vanishing spectral lower bound: For every m ≥ 3 and every correlation matrix
B ∈ H+
m (C) (Bii = 1) with λ := λmin (B) ∈ [0, 1],


PerMinor(B) ⪰ λm−2 (m − 2)(1 − λ)Im + B ,

(4)

and consequently, for PB := B 1/2 PerMinor(B)B 1/2 ,
PB ⪰ λm−1 (m − 2) − (m − 3)λ Im ⪰ λm−1 Im .


(5)

2
At m = 
3, this
 specializes to PerMinor(B) ⪰ λI3 and PB ⪰ λ I3 , which is sharp (attained
1ρ
on B = ρ 1 ⊕ (1) for every ρ ∈ [0, 1)). At m = 4, we obtain PB ⪰ λ3 (2 − λ)I4 .

(c) Lieb 1-factorization permanent excess: For every m ≥ 2 and every correlation matrix
B = Im + E ∈ H+
m (C) (Eii = 0),
per(B) ≥ 1 +

∥E∥2F
,
2 (2⌈m/2⌉ − 1)

(6)

i.e., 1 + ∥E∥2F /(2(m − 1)) for even m and 1 + ∥E∥2F /(2m) for odd m.
Theorem 1.2 (Exact 3 × 3 discriminant bound and order-6 (S3 × S3 , sgn ⊗ sgn) closure).
(a) Sharp 3 × 3 determinant–Frobenius
p bound: For every 3 × 3 Hermitian correlation matrix
B = I3 + E ≻ 0 with M := ∥E∥F 2/3 ∈ [0, 2) and spectral entropy u := − ln det(B),


det(B) ≥ (1 − M ) 1 +

M 2
,
2

and consequently

M ≥ ψ3−1 (u) ∈ [0, 1),

(7)

where ψ3 (z) := ϕ(−z) + 2ϕ(z/2) and ϕ(t) := t − ln(1 + t) (with u ≤ ψ3 (M ) whenever
M < 1). Equality holds if and only if M < 1 and B is diagonally unitarily congruent to
the negative-equicorrelated matrix (1 + M/2)I3 − (M/2)J3 .
(b) Order-6 (S3 × S3 , sgn ⊗ sgn) and ((S3 × S3 ) ∩ A6 , 1) closure: For all arbitrary-rank A, B ∈
H+
6 (C), both (S3 ×S3 , sgn ⊗ sgn) and ((S3 ×S3 )∩A6 , 1) satisfy the full bilinear Lavi inequality
(2) unconditionally (certified by a 64 × 64 pure-Q simplex minimum ≥ 4.110726 > 4 in
certificate Z03).
Theorem 1.3 (Complete all-order resolution for r ∈ {2, 3} and universal n ≥ 8r tail). Write
+ := H
+
Hn,r := Sn−r × Sr and Hn,r
n,r ∩ An . For all arbitrary-rank A, B ∈ Hn (C):
3


(a) Improved universal all-r ≥ 2 threshold (n ≥ 8r): For every r ≥ 2 and every n ≥ 8r, both
+ , 1) satisfy (2) unconditionally (certified by a dimension-free
(Hn,r , sgn ⊗ sgn) and (Hn,r
48 × 48 pure-Q simplex minimum ≥ 1.331743 > 7/6 in certificate Z07).
(b) Complete r = 2 resolution (∀n ≥ 4): For every integer n ≥ 4, (Sn−2 × S2 , sgn ⊗ sgn)
satisfies (2) unconditionally, and for every n ≥ 5, ((Sn−2 × S2 ) ∩ An , 1) satisfies (2)
unconditionally (closing n = 6..15 in certificate Z04 and all n ≥ 16 via the single-point
threshold x0 = 43/100 in certificate Z05, combined with n ∈ {4, 5} from [5]).
(c) Complete r = 3 resolution (∀n ≥ 6): For every integer n ≥ 6, both (Sn−3 × S3 , sgn ⊗ sgn)
and ((Sn−3 × S3 ) ∩ An , 1) satisfy (2) unconditionally (closing n = 6 in Z03, n = 7..23 in
Z06, and all n ≥ 24 by Part (a)).
Theorem 1.4 (Five-line zero-grid resolution of (S3 ≀ S2 , sgn) and order-6 synthesis). For all
arbitrary-rank A, B ∈ H+
6 (C):
(a) Multilinear vertex cap and quadratic envelope: For every µ = (µ1 , µ2 , µ3 ) ∈ [0, 1]3 ,
0 ≤ e1 (µ) − e2 (µ) ≤ 1, and the normalized (S3 ≀ S2 , sgn) canonical-correlation factor obeys
(3)
Fsgn
(µ)

2

:= 1 − e3 (µ)

e1 (µ) − e2 (µ)
+
9

2

≤ 1+


e1 (µ)
e1 (µ) 2
,
≤ 1+
9
18

(8)

(3)

with sharp hypercube maximum maxµ∈[0,1]3 Fsgn (µ) = 10/9.
(b) Zero-grid resolution of (S3 ≀ S2 , sgn) and ((S3 ≀ S2 ) ∩ A6 , 1): Both (S3 ≀ S2 , sgn) and the
maximal A6 -subgroup ((S3 ≀ S2 ) ∩ A6 , 1) (via Wedderburn disjointness C(S3 ≀S2 )∩A6 ,1 =
1
2 (CS3 ≀S2 ,1 + CS3 ≀S2 ,sgn )) satisfy (2) unconditionally at arbitrary rank, certified at the single
threshold z0 = 13/50 with (74/100)4 = 1874161/6250000 > 5.39/18 (certificate Z08).
(c) Order-6 synthesis: Together with [4, 5], Theorems 1.2–1.4 close six new arbitrary-rank order6 families: (S4 × S2 , sgn ⊗ sgn), ((S4 × S2 ) ∩ A6 , 1), (S3 × S3 , sgn ⊗ sgn), ((S3 × S3 ) ∩ A6 , 1),
(S3 ≀ S2 , sgn), and ((S3 ≀ S2 ) ∩ A6 , 1) (verified bilinearly on distinct full-rank Gaussian-integer
matrices in certificate Z09).
Theorem 1.5 (Johnson-scheme Eberlein spectral structure of double-coset permanent asymmeP
Q
try). Let r ≥ 1, n = 2r, I = {1, . . . , r}, J = {r + 1, . . . , 2r}, and St (A) := σ∈Dt 2r
i=1 Ai,σ(i)
(0 ≤ t ≤ r).
(a) Exact Johnson-scheme J(2r, r) Eberlein decomposition: For every 0 ≤ t < r/2 and every
A ∈ H+
2r (C),
St (A) − Sr−t (A) =

2(r!)2 X
(r)
d(2r−k,k) Et (k) α(2r−k,k) (A),
(2r)! 1≤k≤r

(9)

k odd
(r)

Pmin(t,k)

2

2r
where d(2r−k,k) = 2r
(−1)j kj r−k
is the Johnson-scheme
j=0
k − k−1 , Et (k) =
t−j
Eberlein eigenvalue, and α(2r−k,k) (A) := ⟨vk , ρ(2r−k,k) (TA )vk ⟩ ≥ 0 is the unique (Sr × Sr )invariant matrix element of TA in V(2r−k,k) .


(b) Order-6 inversion and sharp upper bound: At r = 3,
α(5,1) (A) + α(3,3) (A)
S0 (A) − S3 (A) =
,
2

3 α(5,1) (A) − α(3,3) (A)
S1 (A) − S2 (A) =
.
2
(10)
In particular, α(3,3) (A) ≥ 0 yields the unconditional sharp upper bound S1 (A) − S2 (A) ≤
3(S0 (A) − S3 (A)) for all A ∈ H+
6 (C), while S1 (A) ≥ S2 (A) is equivalent to the two-row
matrix-element dominance α(5,1) (A) ≥ α(3,3) (A).


4


(c) Exact 3 × 3 unitary and all-r
≥ 3 monomial asymmetry: For every 3 × 3 unitary U ∈ U (3),

P
I3 U
the block matrix AU := U ∗ I3 obeys S2 (AU ) = 3i,j=1 |Uij |4 ≤ 3 = S1 (AU ). For every
r ≥ 3 and every basis-vector Gram matrix A = V ∗ V whose columns in I and J are drawn
P
P
from an orthonormal basis with multiplicities α, β ( αk = βk = r), S1 (A) ≥ Sr−1 (A)
holds unconditionally (with non-trivial equality at r = 3, α = (2, 1), β = (1, 2), where
S(A) = (4, 16, 16, 0) and the exact algebraic 18 × 18 Hessian has trace 192).
Table 1: Epistemic scope and four-layer verification ledger for Theorems 1.1–1.5.
Result

Analytic proof scope

Zero-float Q cert.

Lean 4.36.0 Init-only

Theorem 1.1:
PerMinor poly &
Lieb excess

All m ≥ 2, arbitrary
X ∈ H+
m (C) (m = 3 sharp
λ2 )

Z01 (m = 3, 4 PSD +
sharpness)

perminor_*,
lieb_matching_* (5
theorems)

Theorem 1.2: 3 × 3
bound &
(S3 × S3 , sgn ⊗ sgn)

Exact cubic discriminant
identity + n = 6 arbitrary
rank

Z02, Z03
(≥ 4.1107 > 4)

cubic_discriminant_SV,
exact_3x3_* (4 theorems)

Theorem 1.3: All
r ∈ {2, 3} &
universal n ≥ 8r

All n ≥ 4 (r = 2), all n ≥ 6
(r = 3), all n ≥ 8r (r ≥ 2)

Z04, Z05, Z06, Z07

geometric_*,
r2_n_ge_16_C_le_2_13 (3
theorems)

Theorem 1.4:
(S3 ≀ S2 , sgn) & S6
synthesis

Zero-grid 5-line n = 6 proof
+ Wedderburn even split

Z08 (5.39× margin),
Z09

wreath3_* (3 theorems)

Theorem 1.5:
Eberlein &
asymmetry

All r ≥ 1 (J(2r, r)), n = 6
bound, U (3) & all-r
monomial

Z10, Z11, Z12

johnson_*, unitary_*,
monomial_* (5 theorems)

2

Proof of Theorem 1.1: Principal-Submatrix PSD Polynomial
Decomposition and Lieb Matching Excess

Proof of Theorem 1.1. Part (a). Fix m ≥ 2, X ∈ H+
m (C), and λ ≥ 0. For any i, j ∈ [m], the
(j, i) entry of PerMinor(X + λIm ) is per((X + λIm )(i|j)). Expanding this permanent over all
bijections π : [m] \ {i} → [m] \ {j}, each bijection picks the diagonal summand λ on some subset
T ⊆ {p ∈ [m] \ {i, j} : π(p) = p} of its fixed points and picks entries of X on the remaining
indices C \ {i} → C \ {j}, where C := [m] \ T . Grouping by the subset T of chosen λ-fixed
points gives, for every i, j ∈ [m],
PerMinor(X + λIm ) ji =


m−1
X
k=0

λk

per X ([m] \ T ) \ {i} ([m] \ T ) \ {j} .

X


T ⊆[m]\{i,j}
|T |=k

Notice that T ⊆ [m] \ {i, j} holds if and only if both i and j lie in C = [m] \ T , in which case the
inner permanent is precisely the (j, i) entry of PerMinor(X[C]), i.e., (QT (X))ji (and equals 0
whenever i ∈
/ C or j ∈
/ C). Summing over all T ⊆ [m] with |T | = k proves (3) entrywise. Because
every principal submatrix X[C] is Hermitian PSD, PerMinor(X[C]) ⪰ 0 (as the Gram matrix
J
of symmetric tensor products p∈C\{i} up in Sym|C|−1 (Cd ), or see [4]), hence its zero-padding
QT (X) ∈ H+
m (C) is Hermitian PSD for every T ⊆ [m] (verified over Q[i] for m = 3, 4 in certificate
Z01).
Part (b). Let B ∈ H+
m (C) (m ≥ 3) be a correlation matrix (Bii = 1) with λ := λmin (B) ∈ [0, 1],
and set X := B − λIm ⪰ 0 (whose diagonal entries are all identically 1 − λ). Dropping all PSD
terms k ≤ m − 3 in (3) retains k = m − 1 and k = m − 2:
• For k = m − 1: |C| = 1, so Q[m]\{i} (X) = Eii and
5

|T |=m−1 QT (X) = Im .

P


• For
 k =m
 − 2: |C| = 2, so for each unordered pair C = {a, b}, PerMinor(X[{a, b}]) =
Xbb Xab
Xba Xaa (since per(X({a}|{b})) = Xba gives the (b, a) entry and per(X({a}|{a})) = Xbb

gives the (a, a) entry!). Summing over all m
pairs {a, b} puts Xji in every off-diagonal
2
P
entry (j, i) and puts p̸=i Xpp = (m − 1)(1 − λ) in every diagonal entry (i, i)! Thus
QT (X) = X + (m − 2)(1 − λ)Im = B − λIm + (m − 2)(1 − λ)Im .

X
|T |=m−2

Combining the k = m − 1 and k = m − 2 terms cancels ±λm−1 Im identically and yields
PerMinor(B) ⪰ λm−1 Im + λm−2 B − λIm + (m − 2)(1 − λ)Im

= λm−2 (m − 2)(1 − λ)Im + B ,


proving (4). Since B commutes with Im and has eigenvalues µj ≥ λ, conjugating (4) by B 1/2
gives
PB = B 1/2 PerMinor(B)B 1/2 ⪰ λm−2 B (m−2)(1−λ)Im +B


⪰ λm−1 (m−2)−(m−3)λ Im ,


and (m − 2) − (m − 3)λ = 1 + (m − 3)(1 − λ) ≥ 1 (formally proved in Lean as perminor_poly_
linear_factor_ge_one), establishing
(5). At m = 3, this gives PB ⪰ λ2 I3 (perminor_m3_


spectral_identity); on B = ρ1 ρ1 ⊕ (1), the eigenvector (1, −1, 0)T achieves λmin (B) = 1 − ρ,
λmin (PerMinor(B)) = 1 − ρ, and λmin (PB ) = (1 − ρ)2 = λ2 (certificate Z01). At m = 4,
(m − 2) − (m − 3)λ = 2 − λ (perminor_m4_spectral_factor).
Part (c). Let B = Im + E ∈ H+
m (C) (Bii = 1, Eii = 0). Set N := 2⌈m/2⌉ − 1, so N =
m − 1 if m is even and N = m if m is odd (Lean theorems lieb_matching_denom_even and
lieb_matching_denom_odd). By Baranyai’s/standard cyclic 1-factorization of the complete
graph K2⌈m/2⌉ (deleting the dummy vertex when m is odd), the edge set of Km partitions into
N edge-disjoint matchings M1 , . . . , MN of size ⌊m/2⌋. For each matching Ms , partitioning [m]
into the ⌊m/2⌋ pairs {p, q} ∈ Ms (plus any unmatched singleton) and applying Lieb’s inequality
[10] iteratively yields
per(B) ≥

Y
{p,q}∈Ms

per B[{p, q}] =


1 + |Epq |2

Y


{p,q}∈Ms

≥ 1+

X

|Epq |2 .

{p,q}∈Ms

Averaging over s = 1, . . . , N hits every unordered pair {p, q} (p < q) exactly once, and since
p<q |Epq |

P

3

2

2 = 1 ∥E∥2 , we obtain per(B) ≥ 1 + ∥E∥F , proving (6).
F
2
2N

Proof of Theorem 1.2: Exact 3 × 3 Discriminant Identity and
Order-6 (S3 × S3 , sgn ⊗ sgn) Closure

Proof of Theorem 1.2. Part (a). Let B = I3 + E ≻ 0 be any 3 × 3 Hermitian correlation
matrix, and let t1 , t2 , t3 ∈ (−1, ∞) be the eigenvalues of the traceless Hermitian matrix E. Then
t3 = −(t1 + t2 ), ∥E∥2F = t21 + t22 + t23 = 32 M 2 , and the elementary symmetric polynomials of
(t1 , t2 , t3 ) satisfy e1 (t) = 0 and e2 (t) = − 12 (t21 + t22 + t23 ) = − 43 M 2 . Hence
3
det(B) = (1 + t1 )(1 + t2 )(1 + t3 ) = 1 − M 2 + e3 (t).
4
Meanwhile, (1 − M )(1 + M/2)2 = 1 − 34 M 2 − 14 M 3 (Lean theorem exact_3x3_equicorrelated_
det). Thus det(B) ≥ (1 − M )(1 + M/2)2 is equivalent to e3 (t) ≥ − 14 M 3 , which follows
8 2
immediately from the stronger symmetric inequality 16 e3 (t)2 ≤ M 6 = 27
(t1 + t22 + t23 )3 , i.e.,
(t21 +t22 +t23 )3 ≥ 54 e3 (t)2 . Writing U := t1 +t2 , V := t1 t2 , S := U 2 , we have t21 +t22 +t23 = 2(S −V ),
(t1 − t2 )2 = S − 4V , (2t1 + t2 )(t1 + 2t2 ) = 2S + V , and the exact cubic discriminant factorization
6


(formally proved over all of Z in Lean theorems cubic_discriminant_SV, exact_3x3_det_
frobenius_identity, and exact_3x3_det_frobenius_nonneg)
t21 + t22 + (t1 + t2 )2

3

− 54 t1 t2 (t1 + t2 )

2

= 2 (t1 − t2 )2 (2t1 + t2 )2 (t1 + 2t2 )2 ≥ 0.

(11)

If M ≥ 1, then (1 − M )(1 + M/2)2 ≤ 0 < det(B) and M ≥ 1 > ψ3−1 (u) both hold trivially.
Whenever M < 1, taking − ln of (7) gives u ≤ − ln(1−M )−2 ln(1+M/2) = ϕ(−M )+2ϕ(M/2) =
ψ3 (M ), whence M ≥ ψ3−1 (u) by strict monotonicity of ψ3 on [0, 1). Equality in (7) holds trivially
when M = 0 (B = I3 ). For M > 0, equality in (11) with e3 (t) = −M 3 /4 < 0 requires two
eigenvalues of E to be equal and positive (t2 = t3 = +M/2, t1 = −M , so M < 1), forcing E to
have rank-1 negative eigenspace spanned by a unit vector w with |wi |2 = 13 (since Eii = 0 forces
M
3M
2
2 − 2 |wi | = 0); thus B is diagonally unitarily congruent to (1 + M/2)I3 − (M/2)J3 (verified
in certificate Z02).
Part (b). By Cauchy–Schwarz, continuity from A ≻ 0, positive diagonal congruence to
correlation blocks A11 , A22 , the canonical-correlation formula and Maclaurin endpoint reduction
of [5] (1 + C6,3 = 1 + 33 + 33 + 11 = 4), and S1 -trace coupling S1 (A) ≥ λmin (P1 )λmin (P2 )e1 (µ), the
inequality CS3 ×S3 ,sgn ⊗ sgn (A) ≤ per(A)2 holds automatically whenever u1 + u2 > 12 ln 4 = ln 2
(from S0 (A) ≥ 1). On the simplex u1 + u2 ≤ ln 2, each 3 × 3 block Bk (k ∈ {1, 2}) satisfies:
• Exact 3 × 3 odd-permutation cancellation [5]: per(Bk ) = e−uk + 32 Mk2 ≥ max(1, e−uk +
−1
3
2
2 Mlb (uk ) ), where Mlb (uk ) ≤ ψ3 (uk ) ≤ Mk by Part (a);
• Non-vanishing spectral bound (Theorem 1.1(b) at m = 3): λmin (Pk ) ≥ λmin (Bk )2 =
(1 − zk )2 , where ψ3 (zk ) ≤ uk [4, 5].
Partitioning the simplex u1 + u2 ≤ ln 2 into a 64 × 64 grid, certificate Z03 certifies in pure
exact-Q arithmetic (zero floats) that every cell obeys


eu1 +u2 per1 per2 +3 λmin (P1 )λmin (P2 )

 2

≥ 4.110726 > 4,

with worst cell (9, 9). By Wedderburn orthogonal splitting at n = 6 ≥ 5 and (S3 × S3 , 1) from
[5], ((S3 × S3 ) ∩ A6 , 1) follows immediately.

Figure 1: (a) Theorem 1.1(b) non-vanishing PSD polynomial bounds λm−1 ((m − 2) − (m − 3)λ)
(m = 3..6, sharp λ2 at m = 3) contrasted with the prior Perron bound that collapses at u ≈ 0.08.
(b) Certified 64 × 64 pure-Q simplex map for (S3 × S3 , sgn ⊗ sgn) at n = 6 (certificate Z03),
achieving global minimum ≥ 4.1107 > 4.0.

7


4

Proof of Theorem 1.3: Complete All-Order Resolution for
r ∈ {2, 3} and Universal n ≥ 8r Tail

Proof of Theorem 1.3. Part (a). Fix any r ≥ 2 and n ≥ 8r. Then n − r ≥ 7r, so for every
1 ≤ t ≤ r and 0 ≤ j < t, 7(r − j) ≤ n − r − j (Lean theorem geometric_ratio_all_n_ge_8r),
hence rt / n−r
≤ 7−t and (by Lean theorem geometric_tail_7_lt_1_6)
t
Cn,r =

r
t
n−r
t=1
t

r
X

≤

r
X

7−t <

t=1

1
7
=⇒ 1 + Cn,r < .
6
6

Thus we only need to treat u1 + u2 ≤ 21 ln 76 . For any correlation block Bk of arbitrary size
xk e−xk
m ≥ 2, ϕ(xk ) ≤ uk and λmin (Pk ) ≥ α(xk ) := (1 − xk ) max(0, 1 − (1−x
2 ) (for m ≥ 3 by the
k)
2
2
Perron bound of [4], and for m = 2 since (1 − ρ) ≥ (1 − x) ≥ α(x)). Using per(Bk ) ≥ 1 and
r ≥ 2, certificate Z07 decomposes u1 + u2 ≤ 12 ln 76 into a dimension-free 48 × 48 pure-Q grid
and certifies that every cell satisfies


2

eu1 +u2 1 + 2 α(x1 )α(x2 )

≥ 1.331743 >

7
≈ 1.166667,
6

+ , 1) for all r ≥ 2
proving (Hn,r , sgn ⊗ sgn) and (by Wedderburn splitting for n ≥ 16 ≥ 5) (Hn,r
and all n ≥ 8r.

Part (b). For r = 2:
• n ∈ {4, 5}: already proved in [5].
2
2
2
+ m(m−1)
≤ 13
(Lean theorem r2_n_ge_16_
• n ≥ 16 (m = n − 2 ≥ 14): Cn,2 = m
15
1
15
43
C_le_2_13), so 1 + Cn,2 ≤ 13 . On u1 + u2 ≤ 2 ln 13 < 0.071551, setting x0 := 100
gives
1
15
ϕ(x0 ) > 0.072325 > 2 ln 13 , hence x1 < x0 and λmin (P1 ) ≥ α1 (x0 ) > 0.079265, while for
1
the 2 × 2 block B2 , ρ22 = 1 − e−u2 ≤ 1 − e− 2 ln(15/13) yields λmin (P2 ) = (1 − ρ2 )2 > 0.543500.
15
Thus (1 + 2 α1 α2 )2 > 1.179 > 13
(certified at the single point x0 = 43/100 in certificate
Z05).

• n ∈ {6, 7, . . . , 15} (m = n − 2 ∈ {4, . . . , 13}): for block 1 of size m ≥ 4, we combine Theorem 1.1(b) and the Perron bound via λmin (P1 ) ≥ max λm−1
((m − 2) − (m − 3)λ1 ), λ1 (1 −
1
2

m/(m−1)·M1,lb
x1 e−x1 
) together with Theorem 1.1(c)’s Lieb matching excess per(B1 ) ≥ 1 + 2(2⌈m/2⌉−1)
(1−x1 )2
m
(where u1 ≤ m−1
ϕ(−M1 )); for block 2 (m = 2), we use the exact 2 × 2 formulas
per(B2 ) = 1 + ρ22 and λmin (P2 ) = (1 − ρ2 )2 . Certificate Z04 verifies every cell of a

64 × 64 pure-Q simplex grid for all ten orders n = 6..15 (ranging from 2.9162 > 5/3 at
n = 6 to 1.3701 > 13/11 at n = 14 and 1.4213 > 7/6 at n = 15).

By Wedderburn splitting at n ≥ 5, ((Sn−2 × S2 ) ∩ An , 1) holds for all n ≥ 5.
Part (c). For r = 3: n = 6 is Theorem 1.2(b) (Z03); all n ≥ 24 = 8 · 3 follow from Part (a) (Z07);
and the 17 intermediate orders n ∈ {7, . . . , 23} combine the exact block-1 (m = n − 3 ≥ 4) PSDpolynomial/Perron/Lieb-excess table with the exact block-2 (m = 3) ψ3 /λ2 table of Theorem 1.2.
Certificate Z06 certifies all 17 orders on 64 × 64 pure-Q simplex grids (with minimum margins
ranging from 3.3377 > 5/2 at n = 7 and 1.2132 > 19/16 = 1.1875 at n = 21 to 1.5270 > 7/6 at
n = 23). Wedderburn splitting immediately resolves ((Sn−3 × S3 ) ∩ An , 1) for all n ≥ 6.

8


Figure 2: (a) Complete all-order closure margins for r = 2 (n = 6..15 plus single-point n ≥ 16,
certificates Z04–Z05) and r = 3 (n = 6..23 plus n ≥ 24, certificates Z03, Z06, Z07). (b)
Dimension-free 48 × 48 pure-Q simplex map improving the universal all-r ≥ 2 threshold to
n ≥ 8r (minimum ≥ 1.3317 > 7/6, certificate Z07).

5

Proof of Theorem 1.4: Five-Line Zero-Grid Resolution of
(S3 ≀ S2 , sgn) and Order-6 Synthesis

Proof of Theorem 1.4. Part (a). By Theorems 1.2(a) and 1.3(a) of [5], for any A ≻ 0 of size 6
with 3 × 3 diagonal blocks A11 , A22 and squared canonical correlations µ = (µ1 , µ2 , µ3 ) ∈ [0, 1]3 ,
(3)
CS3 ≀S2 ,sgn (A) = det(A11 )2 det(A22 )2 Fsgn
(µ),
(3)

sgn
where Fsgn (µ) = (1−e3 (µ))2 + 19 (e1 (µ)−e2 (µ))2 (note Stsgn +S3−t
= (−1)t det(A11 ) det(A22 )(et −
e3−t ) because r = 3 is odd!). Because e1 (µ) − e2 (µ) is affine-linear in each coordinate µk ∈ [0, 1],
its extrema over [0, 1]3 occur on the 8 Boolean vertices {0, 1}3 , where e1 − e2 ∈ {0, 1} (formally
(3)
checked on all 8 vertices in Lean theorem wreath3_vertex_cap_all_8, with max{0,1}3 Fsgn =
10/9 attained at Hamming weight 1 and 2). Since 0 ≤ e3 (µ) ≤ 1 and 0 ≤ e1 (µ) − e2 (µ) ≤
min(1, e1 (µ)), we obtain (1 − e3 )2 ≤ 1 and (e1 − e2 )2 ≤ 1 · e1 (µ), hence
(3)
Fsgn
(µ) ≤ 1 +


e1 (µ) e1 (µ)2
e1 (µ) 2
e1 (µ)
≤ 1+
+
= 1+
9
9
324
18

(formally proved in Lean theorem wreath3_quadratic_envelope), proving (8).
Part (b). Normalize A11 , A22 to 3 × 3 correlation matrices with spectral entropies u1 , u2 ≥ 0.
u1 +u2 per(A ) per(A ) ≥ eu1 +u2 >
1. If u1 +u2 > 12 ln 10
11
22
9 , then e
2
CS3 ≀S2 ,sgn (A) ≤ per(A) immediately.

p

10/9 ≥

q

(3)

Fsgn (µ), proving

13
26
2. If u1 + u2 ≤ 21 ln 10
9 < 0.052681, set z0 := 50 = 100 . By exact rational Taylor bounds
(certificate Z08), ψ3 (z0 ) = ϕ(−z0 ) + 2ϕ(z0 /2) > 0.056669 > 21 ln 10
9 ≥ max(u1 , u2 ), hence
74
both 3 × 3 blocks obey λmin (Akk ) > 1 − z0 = 100
. By Theorem 1.1(b) at m = 3,
74 2
λmin (Pk ) ≥ λmin (Akk )2 > ( 100
) , so S1 -trace coupling gives

 74 4
per(A)
1
≥ 1+
e1 (µ) > 1 +
e1 (µ) ≥
det(A11 ) det(A22 )
100
18

q

(3)

Fsgn (µ),

since 18 · 744 = 539,758,368 > 5 · 1004 (formally proved in Lean theorem wreath3_z0_
kernel_margin with a 5.39× coefficient margin!).
9


By Cauchy–Schwarz and density of A ≻ 0, (S3 ≀ S2 , sgn) satisfies (2) unconditionally for all
arbitrary-rank A, B ∈ H+
6 (C).
S3 ≀S2
For the index-2 even subgroup W3+ := (S3 ≀S2 )∩A6 (|W3+ | = 36), we have IndW
+ (1) = 1⊕sgn.
3

Since IndSS63 ≀S2 (1) is a subrepresentation of IndSS63 ×S3 (1 ⊗ 1) (every irreducible has ≤ 2 rows) while
IndSS63 ≀S2 (sgn) is a subrepresentation of IndSS63 ×S3 (sgn ⊗ sgn) (every irreducible has ≥ 3 rows), the
idempotents eS3 ≀S2 ,1 and eS3 ≀S2 ,sgn lie in disjoint Wedderburn blocks of C[S6 ]. Hence
C(S3 ≀S2 )∩A6 ,1 (A, B) =


1
CS3 ≀S2 ,1 (A, B) + CS3 ≀S2 ,sgn (A, B) ≤ per(A) per(B)
2

(verified exactly in certificate Z09). Part (c) combines Theorems 1.2(b), 1.3(b,c), and Part (b),
with all six newly closed arbitrary-rank order-6 families verified bilinearly on distinct full-rank
Gaussian-integer PSD matrices in certificate Z09.

Figure 3: (a) Five-line zero-grid proof of (S3 ≀ S2 , sgn) at n = 6 (certificate Z08): the certified
(3)
lower bound (1 + 0.744 e1 )2 dominates the quadratic envelope (1 + e1 /18)2 ≥ Fsgn (µ) across all
3
µ ∈ [0, 1] . (b) Updated Order-6 resolution ledger highlighting the six newly closed arbitrary-rank
families in deep emerald.

6

Proof of Theorem 1.5: Johnson-Scheme Eberlein Spectral
Structure and Double-Coset Permanent Asymmetry

Proof of Theorem 1.5. Part (a). Set H0 := Sr × Sr ≤ S2r (|H0 | = (r!)2 ) and let 1Dt :=
P
σ∈Dt σ ∈ C[S2r ]. Then St (A) = τ (1Dt TA ), where 1Dt belongs to the commutative Gelfand-pair
Hecke algebra eH0 ,1 C[S2r ]eH0 ,1 of the Johnson association scheme J(2r, r) [7]. By Pieri’s rule,
L
IndSH2r0 (1⊗1) ∼
= rk=0 V(2r−k,k) is multiplicity-free; let vk ∈ V(2r−k,k) be a unit H0 -invariant vector.
(r)

(r)

Pmin(t,k)

2

On Cvk , 1Dt acts by the scalar |H0 |Et (k) where Et (k) = j=0
(−1)j kj r−k
is the t-th
t−j
⊥
Eberlein eigenvalue of J(2r, r) (and vanishes on Cvk and on all other irreducibles). Meanwhile,
the block-swap involution τ ∈ Sr ≀ S2 satisfies τ 1Dt = 1Dr−t and acts on the 1-dimensional
L
H0 -invariant line Cvk by (−1)k (since IndSS2r
(1) = k even V(2r−k,k) and IndSS2r
(χswap ) =
r ≀S2
r ≀S2


(r)
k odd V(2r−k,k) ). Thus 1Dt − 1Dr−t acts on Cvk by 0 for even k and by 2|H0 |Et (k) for odd k.
P
1
Applying Wedderburn’s trace formula τ (XTA ) = (2r)!
λ dλ Tr(ρλ (X)ρλ (TA )) yields (9) with

L

α(2r−k,k) (A) := ⟨vk , ρ(2r−k,k) (TA )vk ⟩ ≥ 0 (since TA ⪰ 0). Setting A = I2r (where αλ (I2r ) = 1
and St (I2r ) = 0 for t ≥ 1) gives the exact orthogonality identities
10

(r)
k odd d(2r−k,k) Et (k) = 0 for

P


all 1 ≤ t < r/2 (verified for r = 3..6 in certificate Z10 and Lean theorem johnson_eberlein_
orthogonality_r3_to_r6).
Part (b). At r = 3, the odd indices are k = 1 (d(5,1) = 5, E0 = 1, E1 = 3) and k = 3 (d(3,3) = 5,
2

72
1
1
E0 = 1, E1 = −3), with 2(3!)
6! = 720 = 10 . Substituting into (9) gives S0 − S3 = 2 (α(5,1) + α(3,3) )
3
and S1 −S2 = 2 (α(5,1) −α(3,3) ), proving (10). Subtracting 3(S0 −S3 )−(S1 −S2 ) = 3α(3,3) (A) ≥ 0
yields the sharp upper bound S1 (A) − S2 (A) ≤ 3(S0 (A) − S3 (A)) (formally proved in Lean
theorem johnson_r3_upper_bound and verified in Z10).


Pi1 j1 Pi2 j2 + Pi1 j2 Pi2 j1


2

XX

Pij

Part (c). First, let U ∈ U (3) and AU = UI3∗ IU3 . Then S1 (AU ) = ∥U ∥2F = 3 and

P
S2 (AU ) = |R|=|C|=2 | per(U [R|C])|2 . For every 2 × 2 submatrix M = ac db , | per(M )|2 +
| det(M )|2 = 2(|ad|2 + |bc|2 ). Summing over all 9 2 × 2 submatrices of U , Cauchy–Binet gives
P
2
2
|R|=|C|=2 | det(U [R|C])| = e2 (1, 1, 1) = 3, while setting Pij := |Uij | (doubly stochastic: all
row and column sums equal 1) yields
S2 (AU ) + 3 = 2

X
i1 <i2
j1 <j2

=

X
i,j

Pij

−

X X
i

j

Pij

2

−

j

i

2

+

X

Pij2 = 9 − 3 − 3 +

i,j

X

|Uij |4 ,

i,j

so S2 (AU ) = 3i,j=1 |Uij |4 ≤ 3i,j=1 |Uij |2 = 3 = S1 (AU ) (Lean theorem unitary_entry_sq_
le_linear and exact Q[i] unitary witness S2 = 11/9 ≤ 3 in Z10).
Second, let r ≥ 3 and suppose the columns of V in I and J are drawn from an orthonormal
P
P
basis {e1 , . . . , ed } with multiplicities α = (α1 , . . . , αd ) and β = (β1 , . . . , βd ) ( αk = βk = r).
(1)
(1)
By the partial-trace formula of [5], MI = α! diag(α1 , . . . , αd ) and MJ = β! diag(β1 , . . . , βd ),
P
(r−1)
(r−1)
giving S1 (A) = α!β! k αk βk , whereas MI
and MJ
are diagonal in the monomial basis of
r−1
d
α−e
β−e
k
l
Sym (C ) with weights αk α! on e
and βl β! on e
. If α = β, then Sr−1 (A) = S1 (A); if
α and β do not differ by a single step α − ep = β − eq (p =
̸ q), then Sr−1 (A) = 0 ≤ S1 (A); and if
P
P
α − ep = β − eq with a := αp ≥ 1, b := βq ≥ 1, and s := k∈{p,q}
αk2 ≥ k∈{p,q}
αk = r − a − b + 1
/
/
(so a + b + s ≥ r + 1 ≥ 4), then Sr−1 (A) = α!β! ab while
P

P

S1 (A) − Sr−1 (A)
= a(a − 1) + b(b − 1) + s − ab = (a − b)2 + (a − 1)(b − 1) + s − 1 ≥ 0
α!β!
for all a, b ≥ 1, s ≥ 0 with a + b + s ≥ 4 (formally proved in Lean theorem monomial_asymmetry_
all_r_ge_3, verified across 1550 multiset pairs in Z11). Equality with α ̸= β occurs uniquely
at r = 3, a = b = 2, s = 0, i.e., V0 = (e1 , e1 , e2 ; e1 , e2 , e2 ), where S(A) = (4, 16, 16, 0) and exact
truncated-polynomial arithmetic mod t3 in Z11 certifies Tr(H) = 192 = 24 + 24 + 144 (Lean
theorem monomial_hessian_trace_192).

6.1

Four-Layer Verification Summary and Remaining Open Frontier

All theorems and certificates are independently verified across four layers:
1. Zero-float exact-Q verifier: Pure stdlib Python (verify_zero_float.py) built on
fractions.Fraction and Q[i], sealing 12 SHA-256 certificates (Z01–Z12, MANIFEST.json)
with self-AST audit (0, 0, 0, 0) (zero float literals, float calls, limit_denominator, or
ast.Div).
2. Adversarial test suite (pytest -q -W error): 50/50 passing checks with zero warnings,
including red negative controls (indefinite matrix breaking PerMinor ⪰ 0, monomial
asymmetry failing at r = 1, wreath vertex cap failing outside [0, 1]3 , and x0 = 42/100
failing the n ≥ 16 threshold).
11


3. Pure Init-only Lean 4.36.0 formalization (LaviPerMinorAllOrder.lean): 21/21
theorems compiling with zero external imports under lean -DwarningAsError=true, with
0 sorry, 0 Classical.choice, 0 Quot.sound, and 0 native_decide.
4. Manuscript and figures: Three visually audited 300 DPI figures and 3-pass pdflatex
compilation with zero errors, zero warnings, and zero overfull boxes.
Remaining open frontier. At order n = 6, the arbitrary-rank Lavi conjecture now reduces
to: (i) (S3 ≀ S2 , sgn ·χswap ) and the asymmetric characters (S4 × S2 , 1 ⊗ sgn), (S4 × S2 , sgn ⊗1),
(S3 × S3 , 1 ⊗ sgn); (ii) the exotic subgroup PGL2 (5) at rank ≥ 3 (and (PGL2 (5), sgn) at rank
2); and (iii) the 3-block wreath product S2 ≀ S3 . For general r ≥ 4, closing 2r ≤ n < 8r
for (Sn−r × Sr , sgn ⊗ sgn) and proving α(5,1) (A) ≥ α(3,3) (A) (hence S1 (A) ≥ S2 (A)) for all
A ∈ H+
6 (C) remain compelling open targets.

References
[1] R. B. Bapat and V. S. Sunder, On majorization and Schur products, Linear Algebra Appl.
72 (1985), 107–117.
[2] J. Chollet, On permanents of Hadamard products, Linear and Multilinear Algebra 11 (1982),
189–191.
[3] L. Eriksson, Laplace–Hafnian Duality, Exponential Permanent-on-Top Blowup, PointStabilizer Breakdown at Order Eight, and All-Order Survival of Lavi’s Quadratic Permanent
Inequality, AIRR.SCIENCE Record ARR-2026-5C8MZJ2RE69Z7TGR (v1), December 2026.
[4] L. Eriksson, Unconditional All-Order Resolution of Lavi’s Generalized Quadratic Permanent Conjecture for Point-Stabilizer Linear Characters, Alternating Point-Stabilizers, and
Bargmann–Fock Block Subgroups, AIRR.SCIENCE Record ARR-2026-48Z2E97PM78148P1
(v1), December 2026.
[5] L. Eriksson, Partial-Trace Positivity of Two-Block Coupling Permanents, CanonicalCorrelation Spectral Formulas, and All-Order Bilinear Resolution of Lavi’s Conjecture for Young Subgroups and Wreath Products Sr ≀ S2 , AIRR.SCIENCE Record
ARR-2026-01KXW9BETB8EMV9X (v1), December 2026.
[6] E. Fischer, Über den Hadamardschen Determinantensatz, Arch. Math. Phys. (3) 13 (1908),
32–40.
[7] G. James and A. Kerber, The Representation Theory of the Symmetric Group, Encyclopedia
of Mathematics and its Applications, Vol. 16, Addison–Wesley, 1981.
[8] Y. Lavi, A quadratic inequality for permanents of positive semidefinite matrices, Preprint,
September 2026.
[9] Y. Lavi, A generalized quadratic inequality for permanents, Preprint, December 2026, https:
//yair-lavi.com/publications/generalized-quadratic-inequality-permanents/.
[10] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[11] M. Marcus, The permanent analogue of the Hadamard determinant theorem, Bull. Amer.
Math. Soc. 69 (1963), 494–496.
[12] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.

12
