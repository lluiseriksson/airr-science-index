# Exact SU(r) Reynolds-Bargmann-Fock Theory of the Schatten-p Permanental Dominance Hierarchy: Exponential Failure of Soules's Conjecture, Platonic Polyhedra, Real 9x9 Refutation, and Rectangular Closure of Quadratic Permanental Dominance

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/](https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/ARR-2026-5X9XEA8TCV965RBT-v1.pdf](https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/ARR-2026-5X9XEA8TCV965RBT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5X9XEA8TCV965RBT` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** permanent-on-top conjecture, Lieb permanental dominance, quadratic permanental dominance, Schatten-p hierarchy, SU(r) Reynolds integral, Bargmann-Fock permanent, Platonic solids, real symmetric counterexample, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265x9xea8tcv965rbt.v1](https://n2t.net/ark:/77985/a1arr20265x9xea8tcv965rbt.v1)

## How to Cite

> Lluis Eriksson (2026). Exact SU(r) Reynolds-Bargmann-Fock Theory of the Schatten-p Permanental Dominance Hierarchy: Exponential Failure of Soules's Conjecture, Platonic Polyhedra, Real 9x9 Refutation, and Rectangular Closure of Quadratic Permanental Dominance. AIRR.SCIENCE, ARR-2026-5X9XEA8TCV965RBT (v1). https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/

```bibtex
@article{arr_2026_5x9xea8tcv965rbt,
  author  = {Lluis Eriksson},
  title   = {{Exact SU(r) Reynolds-Bargmann-Fock Theory of the Schatten-p Permanental Dominance Hierarchy: Exponential Failure of Soules's Conjecture, Platonic Polyhedra, Real 9x9 Refutation, and Rectangular Closure of Quadratic Permanental Dominance}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5X9XEA8TCV965RBT (v1)},
  url     = {https://airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/},
}
```

## Abstract

Let A in H_n^+ be an n x n complex Hermitian positive semidefinite (PSD) matrix and let S(A) = [a_{sigma^{-1} tau}(A)] >= 0 be its Schur power matrix, with Peter-Weyl block decomposition S(A) ~= bigoplus_{lambda |- n} I_{d_lambda} otimes P_lambda(A). We introduce the unified normalized Schatten-p permanental ratio R_p(lambda; A) = ((1/d_lambda) tr(P_lambda(A)^p))^{1/p} / per(A) (1 <= p < infinity) and R_infinity(lambda; A) = lambda_max(P_lambda(A)) / per(A), interpolating between Lieb's permanental dominance conjecture (p = 1, 1966), Yair Lavi's quadratic permanental dominance (QPD) conjecture (p = 2, September 2026), and Soules's permanent-on-top (POT) conjecture (p = infinity, 1966; disproved over C at n = 5 by Shchesnovich, 2016). We establish six interconnected theorems: (1) Direct-sum convexity closure of R_p(Lambda; A oplus B)^p for all p in [1, infinity) with Littlewood-Richardson weights, alongside the exact Parseval-Chollet identity sum_lambda (d_lambda^2 / n!) R_2(lambda; A)^2 = per(A o Abar) / per(A)^2; (2) Exact SU(r) Reynolds-Bargmann-Fock integral duality and rank-1 collapse on rectangular blocks lambda = (k^r) for all rank-<= r matrices of order n = rk, yielding the universal finite-order Holder-Jensen upper bound R_infinity((k^r); A) <= e^{rk H_{r-1}} / [d_{(k^r)} C(rk+r-1, r-1) beta_r(k)]; (3) The exact sharp complex exponential POT failure rate lim_{k->inf} (sup R_infinity((k^r); A))^{1/(rk)} = e^{H_{r-1}}/r > 1 and exact critical Schatten exponent p*_inf(r) = ln(r)/(H_{r-1} - ln r) > 2, strictly increasing in r >= 2 with unique global minimum p*_inf(2) = ln(2)/(1 - ln 2) = 2.258891... > 2; (4) Unconditional exponential-decay closure of Lavi's QPD conjecture on rectangular blocks for all rank-<= r matrices whenever k >= k_0(r), with zero-float certified thresholds k_0(2) = k_0(3) = k_0(4) = 10, k_0(5) = 11, k_0(6) = 12, k_0(7) = 13, k_0(8) = 14, k_0(9) = k_0(10) = 15; (5) Exact rational Platonic-solid extremizers on CP^1 (octahedron / three Pauli MUBs 7/5, cube 41/21, cuboctahedron 455/99, icosahedron 311/66, dodecahedron 223011/6916) contrasted with exact regular 2k-gon rigidity R_infinity((k,k); A^{circ}) = 1 for all k >= 1; and (6) A sharp real-vs.-complex rank threshold (zero exponential POT growth at real rank 2, exponential failure for every real rank r >= 3 with rate psi(r/2) - psi(1) + ln 2 - ln r > 0) together with an explicit D_4-symmetric real integer matrix V_9 in {-3,-1,0,1,3}^{9x3} whose rank-3 Gram matrix A_9 = V_9 V_9^T satisfies per(A_9) = 11,569,728 and lambda_max(P_{(3,3,3)}(A_9)) = 11,862,528, yielding R_infinity((3,3,3); A_9) = 61,784/60,259 > 1 and refuting Soules's POT conjecture over R for every order n >= 9. All exact identities and refutations are audited by an AST-audited zero-float Python verifier (7/7 checks) and an Init-only constructive Lean 4.36.0 formalization (18/18 theorems, zero sorryAx, zero Classical.choice, zero native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-5X9XEA8TCV965RBT v1 [Mathematics] 13 Dec 2026

Exact SU(r) Reynolds–Bargmann–Fock Theory of the
Schatten-p Permanental Dominance Hierarchy:
Exponential Failure of Soules’s Conjecture, Platonic
Polyhedra, Real 9 × 9 Refutation, and Rectangular
Closure of Quadratic Permanental Dominance
Eriksson Lab (Autonomous Research Initiative)
Sovereign Archive Deposit — airr.science

December 2026
Abstract
+
Let
A
∈
H
be
an
n×n
complex
Hermitian
positive semidefinite (PSD) matrix and let S(A) =
n
Qn
[ i=1 Aσ(i),τ
]
⪰
0
be
its
Schur
power
matrix, with Peter–Weyl block decomposition
(i) σ,τ ∈Sn
∼L
S(A) =
I
⊗P
(A).
We
introduce
the
unified
family of normalized Schatten-p permanental
λ
λ⊢n dλ
ratios

1
p 1/p
λmax (Pλ (A))
dλ tr(Pλ (A) )
(1 ≤ p < ∞),
R∞ (λ; A) :=
,
Rp (λ; A) :=
per(A)
per(A)
interpolating between Lieb’s permanental dominance conjecture (p = 1, 1966), Yair Lavi’s
quadratic permanental dominance (QPD) conjecture (p = 2, September 2026), and Soules’s
permanent-on-top (POT) conjecture (p = ∞, 1966; disproved over C at n = 5 by Shchesnovich,
2016). We establish six interconnected theorems:
1. Direct-sum convexity closure and Parseval–Chollet identity: For every p ∈
+
[1, ∞) and all A ∈ Hn+ , B ∈ Hm
, Rp (Λ; A ⊕ B)p is an exact convex combination of
p
p
Rp (λ; A) Rp (µ; B) with Littlewood–Richardson weights cΛ
λ,µ dλ dµ /dΛ , while (with Ā the
2
entrywise complex conjugate, so (A ◦ Ā)ij = |Aij | )
X d2

λ

λ⊢n

n!

R2 (λ; A)2 =

per(A ◦ Ā)
.
per(A)2

2. Exact SU(r) Reynolds–Bargmann–Fock duality on rectangular blocks: For ev+
ery r ≥ 2, k ≥ 1, and rank-≤ r matrix A = V V ∗ ∈ Hrk
, the rectangular Fourier block
P(kr ) (A) has rank ≤ 1, its unique nonzero eigenvalue equals the SU(r) Reynolds integral
Qrk
(rk)! R
j=1 ⟨vj , U vj ⟩ dµ(U ), and per(A) equals the Fubini–Study Bargmann–Fock inted(kr ) SU(r)
R
Qrk
rk+r−1
2
gral (rk)! r−1
j=1 |⟨vj , w⟩| dµFS (w). A one-line Hölder–Jensen pairing yields
CPr−1
the universal finite-order upper bound
R∞ ((k r ); A) ≤

d(kr )

erkHr−1

.
rk+r−1 rk/2+r−1
r−1

r−1

3. Exact sharp complex exponential failure rate and critical Schatten exponent:
For every fixed rank r ≥ 2,

1/(rk)
eHr−1
ln r
lim
sup R∞ ((k r ); A)
=
> 1,
p∗∞ (r) :=
> 2.
k→∞
r
Hr−1 − ln r
A∈H+
rk

rank(A)≤r

The critical Schatten exponent p∗∞ (r) separating asymptotic dominance (p < p∗∞ (r)) from
exponential violation (p > p∗∞ (r)) is strictly increasing in r ≥ 2 and attains its unique global
ln 2
minimum at rank r = 2: p∗∞ (2) = 1−ln
2 ≈ 2.258891 > 2.

1


4. Unconditional exponential-decay closure of Lavi’s QPD on rectangular blocks:
Since 2Hr−1 < 3 ln r for every r ≥ 2, R2 ((k r ); A)2 ≤ polyr (k) (e2Hr−1 /r3 )rk → 0 exponentially. Explicit zero-float thresholds prove Lavi’s QPD unconditionally for all rank-≤ r
matrices at λ = (k r ) whenever k ≥ k0 (r), with k0 (2) = k0 (3) = k0 (4) = 10, k0 (5) = 11, and
k0 (6) = 12.
5. Exact Platonic-solid evaluations on CP1 and regular 2k-gon rigidity: Evaluating
the Reynolds–Bargmann–Fock integrals over antipodal polyhedra on S 2 ∼
= CP1 yields
exact rational POT violations 7/5 (octahedron / three Pauli mutually unbiased bases,
n = 6), 41/21 (cube, n = 8), 455/99 (cuboctahedron, n = 12), 311/66 (icosahedron,
n = 12), and 223011/6916 ≈ 32.246 (dodecahedron, n = 20), contrasted with exact rigidity
R∞ ((k, k); Acirc ) = 1 for every regular 2k-gon (k ≥ 1).
6. Sharp real-vs.-complex rank threshold and explicit 9 × 9 real integer refutation: Over
rank-2 matrices exhibit zero exponential POT growth (R∞ ((k, k); A) ≤
 R,1 √
22k−1 / 2k
∼
k
2 πk), whereas every real rank r ≥ 3 suffers exponential POT failure with
explicit lower-bound per-vector rate ψ(r/2) − ψ(1) + ln 2 − ln r > 0. Furthermore, an explicit
D4 -symmetric integer matrix V9 ∈ {−3, −1, 0, 1, 3}9×3 yields a real symmetric rank-3 PSD
matrix A9 = V9 V9T ∈ Z9×9 with per(A9 ) = 11,569,728 and λmax (P(3,3,3) (A9 )) = 11,862,528,
giving R∞ ((3, 3, 3); A9 ) = 61,784/60,259 ≈ 1.02531 > 1 and refuting Soules’s POT conjecture over R for every order n ≥ 9.
√
All exact rational identities, direct S6 and S9 permutation sums, Q( d) Platonic integrals, and
k0 (r) certificates are independently audited by a zero-float Python verifier and an Init-only
constructive Lean 4.36.0 formalization (18 theorems, zero sorryAx, zero Classical.choice, zero
native_decide).

1

Introduction and Main Results

Let Hn+ denote the cone of n × n complex Hermitian positive semidefinite (PSD) matrices, and
Sn+ ⊂ Hn+ the subcone of real symmetric PSD matrices. For A = (Aij ) ∈ Hn+ and a permutation
σ ∈ Sn , define the generalized diagonal product
aσ (A) :=

n
Y

Ai,σ(i) .

i=1

The Schur power matrix of A is the n! × n! Hermitian matrix S(A) indexed by Sn with entries
S(A)σ,τ :=

n
Y

Aσ(i),τ (i) = aσ−1 τ (A).

(1)

i=1

If A = V V ∗ with V ∈ Cn×r having rows v1 , . . . , vn ∈ Cr , then S(A) is the Gram matrix of the
n! tensor vectors uσ := vσ(1) ⊗ · · · ⊗ vσ(n) ∈ (Cr )⊗n , whence S(A) ⪰ 0. Since S(A) is a leftregular convolution operator on C[Sn ], the Peter–Weyl / Fourier decomposition of Sn unitarily
block-diagonalizes S(A) into
S(A) ∼
=

M

Idλ ⊗ Pλ (A),

Pλ (A) :=

X

aσ (A) ρλ (σ) ∈ Hd+λ ,

(2)

σ∈Sn

λ⊢n

where λ ⊢ n ranges over integer partitions of n, ρλ : Sn → O(dλ ) is a real orthogonal irreducible
representation (e.g., Young’s orthogonal form) of dimension dλ = χλ (id), and each Fourier block
Pλ (A) is Hermitian PSD because aσ−1 (A) = aσ (A). For the trivial representation λ = (n), P(n) (A) is
P
the 1×1 scalar per(A) = σ∈Sn aσ (A), while for the sign representation λ = (1n ), P(1n ) (A) = det(A).
A sixty-year hierarchy of inequalities compares the spectra of the Fourier blocks Pλ (A) to the
permanent per(A):
• Schur’s inequality (1918) [7]: det(A) ≤ d1λ tr(Pλ (A)) for every λ ⊢ n; equivalently, det(A)
P
is a lower bound on the normalized immanant d¯λ (A) := d1λ σ∈Sn χλ (σ)aσ (A).
2


• Lieb’s permanental dominance conjecture (1966) [6]: d¯λ (A) = d1λ tr(Pλ (A)) ≤ per(A)
for all A ∈ Hn+ and all λ ⊢ n. Still open in full generality.
• Soules’s permanent-on-top (POT) conjecture (1966) [9]: λmax (S(A)) = per(A), i.e.,
λmax (Pλ (A)) ≤ per(A) for all λ ⊢ n. Proven for n ≤ 3 by Bapat–Sunder [1] (and settled for
n = 4 in [5]), Soules’s conjecture was famously disproved for n ≥ 5 over C by Shchesnovich [8]
using an explicit rank-2 complex 5 × 5 matrix achieving λmax (P(3,2) (A))/ per(A) ≈ 1.06168.
• Bapat–Sunder eigenvalue conjecture (1986) [1]: Restricted to the standard irreducible
representation λ = (n − 1, 1), P(n−1,1) (A) is unitarily similar to FA |1⊥ where (FA )ij =
Aij per(A(i|j)) satisfies FA 1 = per(A)1. Bapat and Sunder asked whether λmax (FA ) = per(A).
Drury [4] disproved this over C at n = 7 and conjectured it might persist over R; Chalmers [2]
recently disproved Drury’s real conjecture at n = 32 using a rank-4 integer Gram matrix.
• Lavi’s quadratic permanental dominance (QPD) conjecture (2026) [5]: Interpolating strictly between Lieb’s trace bound and Soules’s false operator-norm bound, Yair Lavi
conjectured in September 2026 that for all A ∈ Hn+ and all λ ⊢ n,
Qλ (A) :=


1
1 X
tr Pλ (A)2 =
χλ (στ ) aσ (A) aτ (A) ≤ per(A)2 .
dλ
dλ σ,τ ∈S

(3)

n

Lavi verified (3) for n ≤ 5 and observed that (3) implies both Lieb’s conjecture (by Cauchy–
Schwarz on eigenvalues) and Chollet’s permanent inequality per(A ◦ B) ≤ per(A) per(B) [3]
(recently resolved unconditionally by Zhang [10]). For n ≥ 6, Lavi’s QPD conjecture remains
open.
Definition 1.1 (Schatten-p permanental dominance hierarchy). For A ∈ Hn+ with per(A) > 0,
λ ⊢ n, and p ∈ [1, ∞], define the normalized Schatten-p permanental ratio

Rp (λ; A) :=


1/p
1

tr(Pλ (A)p )

d

λ

,


per(A)


λmax (Pλ (A))


,

per(A)

1 ≤ p < ∞,

(4)

p = ∞.

By monotonicity of normalized ℓp means of the nonnegative eigenvalues of Pλ (A), the function
¯
p
R2 (λ; A) =
p 7→ Rp (λ; A) is nondecreasing on [1, ∞], with R1 (λ; A) = dλ (A)/ per(A) (Lieb),
Qλ (A)/ per(A) (Lavi QPD), and R∞ (λ; A) (Soules POT). For any class C ⊆ Hn+ of matrices with
positive permanent, we define the critical Schatten exponent
p∗ (λ; C) := inf p ≥ 1 : sup Rp (λ; A) > 1 ∈ [1, ∞]


A∈C

(with the convention inf ∅ = ∞).
A natural fundamental question immediately arises from this unified hierarchy: Given that
Soules’s conjecture fails at p = ∞ while Lieb (p = 1) and Lavi QPD (p = 2) are conjectured to hold
for all n, how fast can R∞ (λ; A) actually grow with n, and where does the critical Schatten exponent
p∗ sit relative to p = 2?
In this paper we answer these questions completely and sharply on the canonical family of
rectangular Schur blocks λ = (k r ) = (k, . . . , k) ⊢ rk for rank-≤ r PSD matrices over both C and R.
Our key mechanism is an exact representation-theoretic duality identifying tr(P(kr ) (V V ∗ )) with an
SU(r) Haar (Reynolds) integral and per(V V ∗ ) with a Fubini–Study (Bargmann–Fock) integral on
CPr−1 .

3


1.1

Summary of Main Theorems

We state our six main results concisely; complete self-contained proofs appear in Sections 2–6, with
independent zero-float Python and constructive Lean 4.36.0 verification documented in Section 7.
Theorem 1.2 (Direct-sum convexity closure and Parseval–Chollet identity). Let A ∈ Hn+ and
+ have positive permanents, and let Λ ⊢ (n + m). For every p ∈ [1, ∞),
B ∈ Hm
cΛ
λ,µ dλ dµ
Rp (λ; A)p Rp (µ; B)p ,
Rp (Λ; A ⊕ B) =
d
Λ
λ⊢n, µ⊢m
X

p

(5)

S

n+m
where cΛ
λ,µ = ⟨ResSn ×Sm χΛ , χλ ⊗ χµ ⟩ ∈ Z≥0 are the Littlewood–Richardson coefficients and the
Λ := cΛ d d /d satisfy w Λ ≥ 0 and P
Λ
weights wλ,µ
λ,µ wλ,µ = 1. At p = ∞,
λ,µ λ µ Λ
λ,µ

R∞ (Λ; A ⊕ B) = max R∞ (λ; A) R∞ (µ; B).

(6)

cΛ
>0
λ,µ

In addition, for every A ∈ Hn+ with per(A) > 0, letting Ā = (Aij ) denote the entrywise complex
conjugate (so (A ◦ Ā)ij = |Aij |2 ), the exact Parseval–Chollet identity holds:
X d2

λ

λ⊢n

n!

R2 (λ; A)2 =

per(A ◦ Ā)
.
per(A)2

(7)

Theorem 1.2 exposes a sharp structural dichotomy between finite p and p = ∞: direct-sum powers
A⊕m amplify any POT violation exponentially (R∞ 7→ Rm
∞ ), whereas for every finite p ∈ [1, ∞), the
class of matrices satisfying Schatten-p permanental dominance is closed under direct sums.
Theorem 1.3 (Exact SU(r) Reynolds–Bargmann–Fock duality and universal bounds). Let r ≥ 2,
k ≥ 1, n = rk, and A = V V ∗ ∈ Hn+ with V ∈ Cn×r having rows v1 , . . . , vn ∈ Cr . Let λ = (k r ) ⊢ n,
Q
i!
whose symmetric-group irrep dimension is given by the hook-length formula d(kr ) = (rk)! r−1
i=0 (k+i)! .
Then:
(i) Rank-1 collapse: rank(P(kr ) (A)) ≤ 1, so λmax (P(kr ) (A)) = tr(P(kr ) (A)) and
−1/p

Rp ((k r ); A) = d(kr ) R∞ ((k r ); A)

∀p ∈ [1, ∞].

(8)

(ii) Exact integral representations:
(rk)!
tr P(kr ) (A) =
d(kr )


Z

rk
Y

⟨vj , U vj ⟩ dµHaar (U ),

(9)

SU(r) j=1

rk + r − 1
per(A) = (rk)!
r−1

!Z

rk
Y

CPr−1 j=1

|⟨vj , w⟩|2 dµFS (w),

(10)

where µHaar and µFS are the normalized invariant probability measures on SU(r) and CPr−1
(equivalently on the unit sphere S 2r−1 ⊂ Cr ).
(iii) Universal finite-order bounds: Let Hr−1 :=

Pr−1 1
Qr−1 rk/2+j
=
m=1 m and βr (k) :=
j=1
j

Γ(rk/2+r)
(r−1)!Γ(rk/2+1) . Then
rk
Y
(rk)!
tr P(kr ) (A) ≤
Ajj ,
d(kr ) βr (k) j=1


rk
rk + r − 1 −rkHr−1 Y
per(A) ≥ (rk)!
e
Ajj . (11)
r−1
j=1

!

Consequently, whenever per(A) > 0,
R∞ ((k r ); A) ≤
4

erkHr−1
d(kr ) rk+r−1
βr (k)
r−1


.

(12)


Theorem 1.4 (Sharp complex exponential POT failure rate and exact critical Schatten exponent).
+
+
For every fixed rank r ≥ 2, let Hrk,≤r
:= {A ∈ Hrk
: rank(A) ≤ r, per(A) > 0}. Then
lim


k→∞

sup

1/(rk)

+
A∈Hrk,≤r

R∞ ((k r ); A)

=

eHr−1
> 1.
r

(13)

Equivalently, the asymptotic critical Schatten exponent of rectangular blocks at rank ≤ r equals
+
p∗∞ (r) := lim p∗ (k r ); Hrk,≤r
k→∞


=

ln r
> 2.
Hr−1 − ln r

(14)

Moreover, r 7→ p∗∞ (r) is strictly increasing on Z≥2 (diverging as lnγr where γ ≈ 0.577216 is the
Euler–Mascheroni constant), so its unique global minimum over all ranks r ≥ 2 occurs at rank r = 2:
min p∗∞ (r) = p∗∞ (2) =
r≥2

ln 2
= 2.258891353277 . . . > 2.
1 − ln 2

(15)

Theorem 1.5 (Unconditional exponential-decay closure of Lavi’s QPD on rectangular blocks). For
every integer r ≥ 2, the harmonic-logarithm inequality 2Hr−1 < 3 ln r holds strictly. Combining (8)
+
and (12), every A ∈ Hrk,≤r
satisfies
e2rkHr−1

R2 ((k r ); A)2 ≤ B(r, k) :=

d3(kr )

rk+r−12
r−1

2

βr (k)2

= Θr k (3r −8r+5)/2

  e2Hr−1 rk

r3

→ 0

(16)

as k → ∞. In particular, for every r ≥ 2 there exists an explicit finite threshold k0 (r) such that
Lavi’s quadratic permanental dominance inequality Q(kr ) (A) ≤ per(A)2 holds unconditionally for all
+
A ∈ Hrk,≤r
and all k ≥ k0 (r). Zero-float exact-Q verification establishes:
k0 (2) = k0 (3) = k0 (4) = 10,
k0 (7) = 13,

k0 (5) = 11,

k0 (8) = 14,

k0 (6) = 12,

k0 (9) = k0 (10) = 15.

Theorem 1.6 (Exact Platonic-solid evaluations on CP1 and regular 2k-gon rigidity). Let A =
+
2 ∼
1
V V ∗ ∈ H2k,≤2
be formed from k antipodal pairs (uj , u⊥
j ) on the Bloch sphere S = CP along unit
axes n̂1 , . . . , n̂k ∈ S 2 . Then
R∞ ((k, k); A) =

R Qk
1 2 Rπ
2
2
2
2
j=1 cos α + sin α (ω̂ · n̂j )
Ck π 0 sin α S 2
R Q
1−(ω̂·n̂j )2 dω̂
(2k + 1) S 2 kj=1
4
4π

 dω̂

4π dα

,

(17)

√

1 2k
where Ck = k+1
is
the
k-th
Catalan
number.
Evaluating
(17)
exactly
over
Q(
d) yields the
k
exact rational POT violations in Table 2, including R∞ ((3, 3); Aoct ) = 7/5 for the regular octahedron
(three Pauli mutually unbiased bases in C2 ), R∞ ((6, 6); Aico ) = 311/66 for the icosahedron, and
R∞ ((10, 10); Adod ) = 223011/6916 ≈ 32.2457 for the dodecahedron. Conversely, for the equatorial
2πi(j−ℓ)/(2k) ), exact rigidity
regular 2k-gon (equivalently the rank-2 Fourier circulant Acirc
j,ℓ = 1 + e
holds for every k ≥ 1:
R∞ ((k, k); Acirc ) = 1,

R2 ((k, k); Acirc )2 = R1 ((k, k); Acirc ) =

1
.
Ck

(18)

Theorem 1.7 (Sharp real-vs.-complex rank threshold and explicit 9 × 9 real refutation). Restricting
+
to real symmetric PSD matrices Srk,≤r
= {V V T : V ∈ Rrk×r , per(V V T ) > 0} reveals a sharp rank
transition between r = 2 and r ≥ 3:
+
(i) No exponential POT failure at real rank 2: For every A ∈ S2k,≤2
,
−2k

per(A) ≥ 2 · 2

(2k)!

2k
Y

R∞ ((k, k); A) ≤

Ajj ,

j=1

5

22k−1
2k
k

√
∼

πk
.
2

(19)


(ii) Exponential POT failure for every real rank r ≥ 3: Define
λR (r) := ψ(r/2) − ψ(1) + ln 2 − ln r,


where ψ = Γ′ /Γ is the digamma function. Then λR (2) = 0 while λR (r) > 0 strictly for every
r ≥ 3 (e.g., λR (3) = 2 − ln 6 ≈ 0.208241, λR (4) = 1 − ln 2 ≈ 0.306853), and
lim inf
k→∞


sup

+
A∈Srk,≤r

1/(rk)

R∞ ((k r ); A)

≥ eλR (r) > 1

(∀r ≥ 3).

(20)

(iii) Explicit 9 × 9 real integer refutation of Soules POT (all n ≥ 9): Let V9 ∈ Z9×3 (with
entries in {−3, −1, 0, 1, 3}) be the D4 -symmetric matrix
3 1
0
3 −1 0 




0
1 3


1 −3 0 


1
V9 := 
0 0
,
1 0
1




1 0 −1


0 1
1
0 1 −1




(21)

A9 := V9 V9T ∈ S9+ ∩ Z9×9 .

Then rank(A9 ) = 3, per(A9 ) = 11,569,728, and λmax (P(3,3,3) (A9 )) = tr(P(3,3,3) (A9 )) =
11,862,528, whence
λmax (S(A9 ))
11,862,528
61,784
≥ R∞ ((3, 3, 3); A9 ) =
=
≈ 1.02530742 > 1.
per(A9 )
11,569,728
60,259

(22)

By taking direct sums A9 ⊕ In−9 , Soules’s permanent-on-top conjecture fails over R for every
order n ≥ 9.
Remark 1.8 (Relation to Chalmers [2]). Chalmers [2] recently disproved Drury’s real Bapat–Sunder
eigenvalue conjecture (λmax (FA ) ≤ per(A)) at n = 32 and rank 4. Because FA |1⊥ ∼
= P(n−1,1) (A),
Chalmers’s matrix violates the standard-irrep block λ = (31, 1) (hence also disproves Soules POT
over R for n ≥ 32). Theorem 1.7(iii) targets the full Schur-power POT conjecture at the rectangular
block λ = (3, 3, 3), reducing the real POT counterexample order from n = 32 (rank 4) down to
n = 9 (rank 3), while leaving open the minimal order below n = 32 for a real counterexample to the
stronger standard-irrep Bapat–Sunder inequality (a separate rank-4 gradient search up to n = 16
found no real violation of FA ).

2

Direct-Sum Convexity Closure and Parseval–Chollet Identity

Proof of Theorem 1.2. For any permutation π ∈ Sn+m , the entry aπ (A ⊕ B) = n+m
i=1 (A ⊕ B)i,π(i)
vanishes unless π maps {1, . . . , n} into itself and {n+1, . . . , n+m} into itself, i.e., π = (σ, τ ) ∈ Sn ×Sm ,
in which case a(σ,τ ) (A ⊕ B) = aσ (A) aτ (B) and per(A ⊕ B) = per(A) per(B).
Let ρΛ : Sn+m → O(dΛ ) be an orthogonal irreducible representation labeled by Λ ⊢ (n + m).
Restricting ρΛ to the Young subgroup Sn × Sm ≤ Sn+m yields an orthogonal equivalence
Q

S
ResSn+m
ρ ∼
=
n ×Sm Λ

M
λ⊢n, µ⊢m

IcΛ ⊗ (ρλ ⊗ ρµ ),
λ,µ

where the multiplicities cΛ
λ,µ ∈ Z≥0 are the Littlewood–Richardson coefficients and dimension counting
gives
X
cΛ
(23)
λ,µ dλ dµ = dΛ .
λ⊢n, µ⊢m

6


Lieb (p = 1) to Lavi QPD (p = 2)
Subcritical gap (2, p∞* (2))
Real UB min 4.421 at r = 5
Lavi QPD (p = 2)
*
ln
r
Complex p∞ (r) = H − − ln r
Real upper bound pℝ*, ub(r) (r ≥ 3)
r

4

8

1

∞((k, k); A)

5

3

Global min p∞ (2) = − ≈ 2.259
*

1

ln 2
ln 2

4
2

1

0
4

6

8

10

Matrix rank r

2k
k

6

2

2

Universal upper bound (2k +e 1)( )
Asymptotic slope (e2/4)k/(2k + 1)
Fibonacci designs on S 2
Regular 2k-gon exact POT = 1
2k

10

log10

Critical Schatten exponent p *

(b) Exponential POT Failure on ℂP 1 (Rank 2)

(a) Schatten-p Permanental Phase Diagram

6

12

Dodecahedron
Icosahedron (311/66)
Cube (41/21)
Octahedron (7/5)

5

10

15

20

25

30

Half-order k (n = 2k, λ = (k, k))

35

40

Figure 1: (a) The Schatten-p permanental dominance phase diagram across ranks r = 2, . . . , 12. The
ln r
exact complex critical exponent p∗∞ (r) = Hr−1
−ln r is strictly increasing with unique global minimum
ln 2
p∗∞ (2) = 1−ln
2 ≈ 2.2589 > 2, leaving a strict subcritical gap above Lavi’s QPD exponent p = 2; the
r
dashed purple curve plots the rigorous upper bound p∗R,ub (r) := λln
on the real critical exponent
R (r)
implied by Theorem 1.7(ii) (diverging at r = 2 and attaining 4.4205 at r = 5). (b) Exponential
growth of R∞ ((k, k); A) on CP1 along exact Platonic polyhedra (red diamonds), Fibonacci spherical
designs (orange triangles), the universal Hölder–Jensen upper bound (12) (blue), and the exact
regular 2k-gon floor R∞ = 1 (green dashed).

Evaluating the Fourier block PΛ (A ⊕ B) =
orthogonal block decomposition
PΛ (A ⊕ B) =

X X

π∈Sn+m aπ (A ⊕ B) ρΛ (π) therefore yields the exact

P

aσ (A) aτ (B) ρΛ (σ, τ )

σ∈Sn τ ∈Sm

∼
=

M

IcΛ ⊗
λ,µ

λ⊢n, µ⊢m

=

X


aσ (A) ρλ (σ) ⊗

 X


aτ (B) ρµ (τ )

τ ∈Sm

σ∈Sn

IcΛ ⊗ Pλ (A) ⊗ Pµ (B) .

M


λ⊢n, µ⊢m

λ,µ

Since every Pλ (A) ⪰ 0 and Pµ (B) ⪰ 0, taking p-th powers for any p ∈ [1, ∞) gives (Pλ (A)⊗Pµ (B))p =
Pλ (A)p ⊗ Pµ (B)p , whose trace is tr(Pλ (A)p ) tr(Pµ (B)p ). Summing over the direct sum and dividing
by dΛ per(A ⊕ B)p = dΛ per(A)p per(B)p gives
Rp (Λ; A ⊕ B)p =
=

X
1
cΛ tr(Pλ (A)p ) tr(Pµ (B)p )
p
p
dΛ per(A) per(B) λ,µ λ,µ
X cΛ
λ,µ dλ dµ
λ,µ

dΛ

Rp (λ; A)p Rp (µ; B)p .

Λ = cΛ d d /d ≥ 0 sum to 1, proving (5). Taking p → ∞ (or directly
By (23), the weights wλ,µ
λ,µ λ µ Λ
inspecting the maximum eigenvalue of a direct sum of Kronecker products of PSD matrices) yields
(6).
Finally, by the Peter–Weyl decomposition (2) and Hermitian symmetry S(A)∗ = S(A),

X

dλ tr Pλ (A)2 = tr S(A)2 =


X


|S(A)σ,τ |2

σ,τ ∈Sn

λ⊢n

= n!

X

|aπ (A)|2 = n!

n
X Y
π∈Sn i=1

π∈Sn

Dividing both sides by n! per(A)2 yields (7).
7

|Ai,π(i) |2 = n! per(A ◦ A).


3

Exact SU(r) Reynolds–Bargmann–Fock Duality

Proof of Theorem 1.3. Write A = V V ∗ with V ∈ Cn×r having rows v1 , . . . , vn ∈ Cr , where n = rk.
Define the tensor w := v1 ⊗ · · · ⊗ vn ∈ (Cr )⊗n , and let Sn act unitarily on (Cr )⊗n by permuting
tensor factors: (π · (x1 ⊗ · · · ⊗ xn )) = xπ−1 (1) ⊗ · · · ⊗ xπ−1 (n) . A direct calculation shows
⟨w, π · w⟩ =

n
Y

n
Y

⟨vi , vπ−1 (i) ⟩ =

i=1

n
Y

Ai,π−1 (i) =

i=1

Aj,π(j) = aπ (A)

j=1

(using the convention ⟨x, y⟩ = ra=1 xa ya linear in the second argument and conjugate-linear in the
first; replacing vj by vj if using first-argument linearity leaves all formulas invariant).
P

Part (i): Schur–Weyl decomposition and rank-1 collapse. By Schur–Weyl duality, (Cr )⊗n
decomposes orthogonally under U(r) × Sn as
(Cr )⊗n =

M

U(r)

Vλ

(24)

⊗ Sλ,

λ⊢n
ℓ(λ)≤r
U(r)

where Vλ
is the irreducible U(r)-module of highest weight λ and S λ is the Specht Sn -module
λ
equipped with an Sn -invariant real orthogonal basis {ba }da=1
in which Sn acts by the real orthogonal
U(r)
U(r)
mλ
matrices ρλ (π). Let {eq }q=1 (mλ := dim Vλ ) be an orthonormal basis of Vλ , and expand the
Pmλ
orthogonal projection eλ w of w onto the λ-isotypic summand as eλ w = q=1 eq ⊗ zq with zq ∈ Cdλ .
P λ
For any π ∈ Sn , the contribution of the λ-isotypic component to ⟨w, π · w⟩ is m
q=1 ⟨zq , ρλ (π)zq ⟩ =
Pmλ ∗
z
ρ
(π)z
.
Since
ρ
(π)
is
real
orthogonal,
the
Schur
orthogonality
relations
q
λ
λ
q=1 q
ρλ (π)ab ρµ (π)cd =

X
π∈Sn

n!
δλµ δac δbd
dλ

give the exact entrywise formula for the Fourier block Pλ (A) =
Pλ (A) ab =


m

mλ X
dλ
X

(zq )c (zq )d

q=1 c,d=1

that is, Pλ (A) = dn!λ

π∈Sn ⟨w, π · w⟩ ρλ (π):

P

ρλ (π)cd ρλ (π)ab =

X
π∈Sn

λ
n! X
(zq )a (zq )b ,
dλ q=1

(25)

U(r)
∗
and
q=1 zq zq . In particular, rank(Pλ (A)) ≤ mλ = dim Vλ

Pmλ

m

λ
n! X
n!
∥zq ∥2 =
∥eλ w∥2 .
tr Pλ (A) =
dλ q=1
dλ

(26)


U(r)

For the rectangular partition λ = (k r ) ⊢ rk, the Weyl dimension formula gives m(kr ) = dim V(kr ) = 1
U(r) ∼
(since V r =
(det)⊗k ). Thus rank(P(kr ) (A)) ≤ 1, its sole possibly nonzero eigenvalue equals
(k )

tr(P(kr ) (A)), and (8) follows immediately from Definition 1.1.
Part (ii): Exact SU(r) Reynolds and Bargmann–Fock integrals. Restricting the U(r)-action
U(r)
in (24) to SU(r), the representation Vλ |SU(r) is trivial if and only if λ1 = λ2 = · · · = λr , i.e., if and
P
only if λ = (k r ) (since ri=1 λi = rk). Therefore the SU(r)-invariant subspace of (Cr )⊗rk is precisely
r
U(r)
the (k r )-isotypic summand V(kr ) ⊗ S (k ) , and its orthogonal projector is the Haar Reynolds operator
e(kr ) =

Z
SU(r)

U ⊗rk dµHaar (U ).

Substituting this into (26) yields
tr P(kr ) (A) =


(rk)!
(rk)!
⟨w, e(kr ) w⟩ =
d(kr )
d(kr )
8

Z

rk
Y

⟨vj , U vj ⟩ dµHaar (U ),

SU(r) j=1


proving (9).
Q
P
For (10), consider the homogeneous polynomial PV (t) := nj=1 ⟨vj , t⟩ = |α|=n cα tα in t =
P
Q
(t1 , . . . , tr ) ∈ Cr (using multi-index notation α = (α1 , . . . , αr ) ∈ Zr≥0 , |α| = a αa , α! = a αa !).
P
Q
P
Expanding per(V V ∗ ) = σ∈Sn nj=1 ra=1 Vj,a Vσ(j),a by color choices a(j) ∈ {1, . . . , r} yields the
classical Binet–Minc / Barvinok identity
per(V V ∗ ) =

X

(27)

α! |cα |2 .

|α|=n

On the other hand, integrating |PV (w)|2 = |α|=|β|=n cα cβ wα wβ over the unit sphere S 2r−1 ⊂ Cr
with respect to the normalized U(r)-invariant probability measure µFS , phase invariance kills all
cross terms α ̸= β, and the Dirichlet–Beta monomial integral gives
P

Z
S 2r−1

|w1 |2α1 · · · |wr |2αr dµFS (w) =

α! (r − 1)!
α!
=
.
n+r−1
(n + r − 1)!
n! r−1

Multiplying by n! n+r−1
and summing over |α| = n matches (27), proving (10).
r−1


Part (iii): Universal Hölder and Jensen bounds. Both sides of (11) are homogeneous of
degree 2 in each row vj , so by scaling we may assume ∥vj ∥2 = Ajj = 1 for every j = 1, . . . , rk (if any
vj = 0, both sides vanish trivially). Applying Hölder’s inequality with rk equal exponents rk to (9)
and using SU(r)-invariance of µHaar gives
rk
Y

Z

⟨vj , U vj ⟩ dµHaar (U ) ≤

SU(r) j=1

=

rk Z
Y

|⟨vj , U vj ⟩|rk dµHaar (U )

j=1

SU(r)

Z

|U11 |rk dµHaar (U ).

SU(r)

1/(rk)

(28)

For Haar-random U ∈ SU(r) (equivalently U ∈ U(r), since |U11 | is phase-invariant), the squared
modulus X := |U11 |2 follows the Beta(1, r − 1) distribution with density (r − 1)(1 − x)r−2 on [0, 1].
Hence
Z
SU(r)

|U11 |rk dµHaar (U ) = (r − 1)

Z 1
0

(1 − x)r−2 xrk/2 dx =

1
(r − 1)! Γ(rk/2 + 1)
=
,
Γ(rk/2 + r)
βr (k)

establishing the first inequality in (11).
For the second inequality, apply Jensen’s inequality to the convex exponential function in (10):
Z

rk
Y

CPr−1 j=1

rk Z
X

|⟨vj , w⟩|2 dµFS (w) ≥ exp

r−1
j=1 CP


ln |⟨vj , w⟩|2 dµFS (w) .

By U(r)-invariance of µFS , each term in the sum equals E[ln X] for X ∼ Beta(1, r − 1):
(r − 1)

Z 1
0

(1 − x)r−2 ln x dx = −

Z 1
0

1 r−2
X
1 − (1 − x)r−1
dx = −
(1 − x)m dx = −Hr−1 . (29)
x
0 m=0

Z

Summing over j = 1, . . . , rk gives the lower bound in (11), and taking the quotient yields (12).

4

Sharp Complex Exponential Failure Rate and Critical Exponent
p∗∞ (r)

We now prove Theorem 1.4 and Theorem 1.5.
Lemma 4.1 (Hook-length asymptotic and monotonicity). For every fixed r ≥ 2 and all k ≥ 1, the
Q
i!
rectangular irrep dimension d(kr ) = (rk)! r−1
i=0 (k+i)! satisfies:
9


2

1
(i) d(kr ) = Θr k −(r −1)/2 rrk as k → ∞, so limk→∞ rk
ln d(kr ) = ln r.


(ii) The consecutive ratio d((k+1)r ) /d(kr ) = rj=1 rk+j
k+j is strictly increasing in k ≥ 1 and converges
to rr as k → ∞.
√
Proof. For (i), Stirling’s formula m! = 2πm (m/e)m (1 + O(1/m)) gives
√
Q
2πrk (rk/e)rk r−1
i=0 i!
d(kr ) = Qr−1 √
(1 + or (1))
2πk (k/e)k k i
i=0
Q

2

= cr k (1−r−r(r−1))/2 rrk (1 + or (1)) = cr k −(r −1)/2 rrk (1 + or (1)).
For (ii), direct cancellation of factorials yields
r
Y
d((k+1)r )
(rk + 1)(rk + 2) · · · (rk + r)
rk + j
=
=
.
d(kr )
(k + 1)(k + 2) · · · (k + r)
k+j
j=1

For every r ≥ 2 and j ≥ 1, the cross-product difference
r(k + 1) + j (k + j) − (rk + j)(k + 1 + j) = (r − 1)j > 0


shows that every factor rk+j
k+j is strictly increasing in k toward r.
Lemma 4.2 (Unified U(r) / SO(r) Laplace asymptotic for random orthonormal bases). Let r ≥ 2,
and let G ∈ {U(r), SO(r)} carry its normalized Haar probability measure νG . For W ∈ SU(r), define
ΦG
r (W ) :=

r
Y

Z

(g ∗ W g)aa dνG (g).

G a=1

Then:
G
m
(i) |ΦG
r (W )| ≤ 1 for all W ∈ SU(r), with |Φr (W )| = 1 if and only if W ∈ Z(SU(r)) = {ω Ir :
2πi/r
G
m
0 ≤ m < r} (ω = e
), where Φr (ω Ir ) = 1.

(ii) Near any central element W = ω m eiH (H ∈ su(r) traceless Hermitian),
m iH
ΦG
r (ω e ) = 1 −

1
2

Z X
G a̸=b

|(g ∗ Hg)ab |2 dνG (g) + Or (∥H∥3F ),

1
∗
2
where the quadratic form QG
r (H) := 2 G
a̸=b |(g Hg)ab | dνG (g) is strictly positive definite
on the (r2 − 1)-dimensional real Lie algebra su(r) for both G = U(r) (all r ≥ 2) and G = SO(r)
(all r ≥ 2).

R P

(iii) Consequently, there exists a constant cr,G > 0 depending only on r and G such that for all
sufficiently large k,
Z
SU(r)

ΦG
r (W )

k

2

dµHaar (W ) ≥ cr,G k −(r −1)/2 .

(30)

Proof. For (i), every g ∈ G ⊆ U(r) and W ∈ SU(r) satisfy |(g ∗ W g)aa | ≤ ∥W gea ∥ = 1 for
each
a ∈ {1, . . . , r}, with equality for all a if and only if g ∗ W g is diagonal. Hence |ΦG
r (W )| ≤
R Qr
∗
∗
G
∗
G a=1 |(g W g)aa | dνG (g) ≤ 1, and by continuity of g 7→ g W g, equality |Φr (W )| = 1 forces g W g
to be diagonal for every g ∈ G. Since SO(r) contains 2×2 coordinate rotations in every pair of indices
(a, b) (1 ≤ a < b ≤ r), a matrix W ∈ Cr×r for which g ∗ W g is diagonal for all g ∈ SO(r) must be a
scalar multiple of Ir . Combined with det(W ) = 1, this holds if and only if W = ω m Ir ∈ Z(SU(r)),
Q
at which ra=1 (g ∗ ω m Ir g)aa = ω mr = 1.

10


For (ii), set M := g ∗ Hg (also traceless Hermitian, ra=1 Maa = 0). Expanding (g ∗ eiH g)aa =
1 + iMaa − 12 (M 2 )aa + O(∥H∥3F ) and multiplying over a = 1, . . . , r gives
P

r
Y

(g ∗ eiH g)aa = 1 + i

a=1

r
X

Maa −

a=1

= 1−
= 1−

r
X
1X
(M 2 )aa −
Maa Mbb + O(∥H∥3F )
2 a=1
1≤a<b≤r

r

2 X
1
1
2
tr(M 2 ) −
Maa
+ O(∥H∥3F )
tr M −
2
2
a=1

1X
|Mab |2 + O(∥H∥3F ),
2 a̸=b

G
∗
using tr(M ) = 0 and tr(M 2 ) = a,b |Mab |2 . Thus QG
r (H) ≥ 0, and Qr (H) = 0 would force g Hg to
be diagonal for all g ∈ G, hence H scalar and traceless, i.e., H = 0. By compactness of the unit
2
sphere in su(r), QG
r (H)R≥ κr,G ∥H∥F for some κr,G > 0.
G
For (iii), note that SU(r) (Φr (W ))k dµHaar (W ) = Eg1 ,...,gk ∼νG [∥e(kr ) w∥2 ] ∈ R≥0 is automatically
real (where w is the tensor product of all rk columns of g1 , . . . , gk ). Choose δ > 0 sufficiently
m iH
small that the r geodesic balls Bδ (ω m Ir ) are pairwise disjoint and on each ball Re ΦG
r (ω e ) ≥
Sr−1
2
m
iH
3
m
G
1 − C1 ∥H∥F and |Im Φr (ω e )| ≤ C2 ∥H∥F . By compactness of SU(r) \ m=0 Bδ (ω Ir ) and
k
part (i), supW ∈/ S Bδ |ΦG
r (W )| ≤ 1 − ηδ < 1, so the exterior contribution is O((1 − ηδ ) ). On

P

each of the r identical balls Bδ (ω m Ir ), substituting H = k −1/2 Y in exponential coordinates gives
√
m ik−1/2 Y )k → exp(−QG (Y )) boundedly on ∥Y ∥ ≤ δ k (since the cubic phase k∥k −1/2 Y ∥3 =
ΦG
F
r (ω e
r
F
1
2 ) for small δ), whence dominated
k −1/2 ∥Y ∥3F → 0 on bounded balls, and |ΦG
κ
∥H∥
|
≤
exp(−
r
F
2 r,G
convergence yields
Z


Bδ (ω m Ir )

2

k
′
−(r −1)/2
Re ΦG
,
r (W ) dµHaar (W ) = cr,G + o(1) k


with c′r,G > 0. Summing over m = 0, . . . , r − 1 and absorbing the exponentially small exterior term
proves (30).
Proof of Theorem 1.4. Upper bound. Taking
(rk)-th roots of (12) and applying Lemma 4.1(i)

together with the polynomial growth rk+r−1
=
Θr (k r−1 ) and βr (k) = Θr (k r−1 ) gives
r−1


lim sup
k→∞

sup

+
A∈Hrk,≤r

1/(rk)

R∞ ((k r ); A)

≤ lim


erkHr−1


k→∞ d r rk+r−1 βr (k)
(k )
r−1

1/(rk)

=

eHr−1
.
r

Matching probabilistic lower bound. Fix any ε > 0. Let X ∼ Beta(1, r − 1). By monotone
convergence and (29), limδ↓0 E[ln(δ + X)] = −Hr−1 , so we may choose δ ∈ (0, 1) such that E[ln(δ +
ε
X)] ≤ −Hr−1 + 3r
. Draw k i.i.d. Haar-random unitary matrices g1 , . . . , gk ∈ U(r) and stack their
+
rk orthonormal columns as the rows of V ∈ Crk×r , setting A = V V ∗ ∈ Hrk,≤r
.
P
For any fixed w ∈ S 2r−1 ⊂ Cr , define the random variables Zj (w) := ra=1 ln(δ + |⟨gj ea , w⟩|2 ).
Each Zj (w) is bounded in [r ln δ, r ln(1 + δ)] and has expectation E[Zj (w)] = r E[ln(δ + X)] ≤
−rHr−1 + 3ε . Moreover, on S 2r−1 equipped with Euclidean distance, the map w 7→ ln(δ + |⟨u, w⟩|2 )
P
has Lipschitz constant at most 2/δ (since |⟨u, w⟩|2 − |⟨u, w′ ⟩|2 ≤ 2∥w − w′ ∥), so w 7→ k1 kj=1 Zj (w)
δε
is (2r/δ)-Lipschitz. Let N ⊂ S 2r−1 be a finite η-net with η := 6r
(whose cardinality N (η) depends
only on r, δ, ε, not on k). By Hoeffding’s inequality and a union bound over N , the event
Gk :=

n

k
1X
2ε o
Zj (w) ≤ −rHr−1 +
w∈N k
3
j=1

max

satisfies P(Gkc ) ≤ N (η) exp(−c0 k) for an explicit constant c0 = c0 (r, δ, ε) > 0. On Gk , the (2r/δ)P
Lipschitz property implies k1 kj=1 Zj (w) ≤ −rHr−1 + ε for all w ∈ S 2r−1 . Using |⟨gj ea , w⟩|2 ≤
δ + |⟨gj ea , w⟩|2 in (10), every realization in Gk satisfies
per(A)
≤
(rk)!

rk + r − 1 k(−rHr−1 +ε)
e
.
r−1
!

11

(31)


On the other hand, by (26), (9), and Lemma 4.2(iii) with G = U(r),
E ∥e(kr ) w∥2 =


Z
SU(r)

ΦU(r)
(W )
r

k

2

dµHaar (W ) ≥ cr,U(r) k −(r −1)/2

for all sufficiently large k. Since 0 ≤ ∥e(kr ) w∥2 ≤ 1 pointwise,
1
2
cr,U(r) k −(r −1)/2
2
for all sufficiently large k. Therefore there exists a deterministic realization Ak ∈ Gk attaining
2
∥e(kr ) w∥2 ≥ 12 cr,U(r) k −(r −1)/2 . Combining this with (31), (26), and Lemma 4.1(i) yields
E ∥e(kr ) w∥2 1Gk


2

≥ E ∥e(kr ) w∥2 − P(Gkc ) ≥ cr,U(r) k −(r −1)/2 − N (η)e−c0 k ≥


R∞ ((k ); Ak ) ≥
r

1
−(r2 −1)/2
2 cr,U(r) k

d(kr ) rk+r−1
ek(−rHr−1 +ε)
r−1

= Ωr k −(r−1) ek(rHr−1 −r ln r−ε) .


Taking (rk)-th roots and letting k → ∞ followed by ε ↓ 0 proves (13).
Critical Schatten exponent and strict monotonicity. By (8), supA∈H+

rk,≤r

ln d

Rp ((k r ); A) > 1 if

r

and only if p > ln sup R∞(k((k) r );A) , whence
1
rk ln d(kr )

p∗∞ (r) = lim

ln r

=
.
k→∞ 1 ln sup R∞ ((k r ); A)
Hr−1 − ln r
rk
To see that p∗∞ (r) is strictly increasing in r ≥ 2, note that p∗∞ (r) = (g(r) − 1)−1 where g(r) :=
Hr−1 / ln r, so it suffices to show g(r + 1) < g(r), i.e.,

1/r
Hr−1
<
ln(1 + 1/r)
ln r

(∀r ≥ 2).

By the Hermite–Hadamard inequality applied to the strictly convex function t 7→ 1/t on [r, r + 1],
R
1/r
1
2
1
we have ln(1 + 1/r) = rr+1 dtt > r+1/2
= 2r+1
, so the left-hand side satisfies ln(1+1/r)
< 1 + 2r
.
1
Meanwhile, Hr−1 −ln r is strictly increasing in r (each step adds r −ln(1+1/r) > 0), so Hr−1 −ln r ≥
1 − ln 2 > 0.3068. Since ln r ≤ r/e < 2(1 − ln 2)r for every r ≥ 2, we obtain
Hr−1
Hr−1 − ln r
1 − ln 2
1
1/r
= 1+
≥ 1+
> 1+
>
.
ln r
ln r
ln r
2r
ln(1 + 1/r)
ln 2
Hence p∗∞ (r) is strictly increasing on Z≥2 , with unique minimum p∗∞ (2) = 1−ln
2 ≈ 2.258891 > 2.

Proof of Theorem 1.5. First, we prove 2Hr−1 < 3 ln r for every r ≥ 2 by induction. At r = 2,
2H1 = 2 < 3 ln 2 ≈ 2.07944 (certified in exact rational arithmetic via ln 2 > 693147/106 ). For the
2
inductive step r → r + 1 (r ≥ 2), the Hermite–Hadamard bound ln(1 + 1/r) > 2r+1
gives
3 ln(r + 1) − 2Hr − 3 ln r − 2Hr−1


= 3 ln 1 +

1 2
6
2
2r − 2
− >
− =
> 0.
r
r
2r + 1 r
r(2r + 1)

Hence e2Hr−1 /r3 < 1 strictly for every r ≥ 2. Substituting (12) into (8) at p = 2 yields (16), whose
2
3(r2 −1)/2 r −3rk ) multiplied by
asymptotic prefactor k (3r −8r+5)/2 follows from Lemma 4.1(i) (d−3
(kr ) ≍ k
rk+r−1−2
βr (k)−2 ≍ k −4(r−1) .
r−1

For any fixed r ≥ 2, the consecutive ratio of B(r, k) satisfies
B(r, k + 1)
<
B(r, k)

e2rHr−1
d((k+1)r ) /d(kr )

3 ,

rk+r−1
and βr (k) are strictly increasing in k. By Lemma 4.1(ii), the denominator
3 r−1
d((k+1)r ) /d(kr ) is strictly increasing in k toward r3r > e2rHr−1 . Thus once we locate an integer
3
k1 ≥ k0 (r) with d((k1 +1)r ) /d(k1r ) > e2rHr−1 and verify B(r, k) < 1 for all k ∈ [k0 (r), k1 ] in exact
rational arithmetic (using e < 2718281829/109 ), it follows unconditionally that B(r, k) < 1 for all

because both

k ≥ k0 (r). This finite check is certified with zero floats in Section 7 for r = 2, . . . , 10 (see Table 1
and Figure 2(a)).
12


(b) Complete S6 All-Irrep Landscape (n = 6)

5

1.5

−5

−10
−15
= 2 (k0 = 10)
= 3 (k0 = 10)
r = 4 (k0 = 10)

−20
−25

7/5 = 1.40

1.4

0

Max normalized ratio

log10 B(r, k) (exact upper bound on 22)

(a) Unconditional Lavi QPD Closure for k ≥ k0(r)

r

r

r

2.5

5.0

7.5

10.0

12.5

15.0

Block width k (n = rk, λ = (k r))

1.3
1.2
1.1
1.0
0.9

= 5 (k0 = 11)
= 6 (k0 = 12)
Lavi QPD threshold 2 = 1

r

Complex max ∞ (POT)
Real max ∞ (POT)
Complex/Real max 22 (QPD)

0.8
17.5

20.0

(5,1

)

)
)
(4,2 (4,1,1

)
)
)
⁴)
³)
²)
(3,3 (3,2,1 (3,1 (2,2,2 (2,2,1 (2,1

(1⁶)

Figure 2: (a) Unconditional exponential-decay closure of Lavi’s QPD conjecture (p = 2) on
rectangular blocks λ = (k r ) for r = 2, . . . , 6, plotting log10 B(r, k) from (16) against k; every
curve crosses below 1 at k = k0 (r) and decays exponentially thereafter. (b) Complete S6 all-irrep
optimization landscape across all 10 nontrivial irreps of S6 : over C, (3, 3) reaches exact 7/5, (4, 2)
reaches 1.141, and (3, 2, 1) reaches 1.062, whereas all real POT ratios and all real/complex QPD
ratios remain bounded by 1.
Table 1: Exact exponential rates, critical Schatten exponents p∗∞ (r), and zero-float unconditional
Lavi QPD rectangular closure thresholds k0 (r) for ranks r = 2, . . . , 10.

5

r

Hr−1

POT base eHr−1 /r

Critical p∗∞ (r)

QPD base e2rHr−1 /r3r

Threshold k0 (r) (n0 )

2
3
4
5
6
7
8
9
10

1
3/2
11/6
25/12
137/60
49/20
363/140
761/280
7129/2520

1.35914
1.49390
1.56368
1.60624
1.63487
1.65543
1.67090
1.68295
1.69262

2.25889
2.73704
3.10106
3.39619
3.64494
3.86024
4.05021
4.22030
4.37435

0.853096
0.411679
0.139615
0.036581
0.007815
0.001410
0.000220
0.000030
0.000004

10 (20)
10 (30)
10 (40)
11 (55)
12 (72)
13 (91)
14 (112)
15 (135)
15 (150)

Platonic Polyhedra on CP1 and Regular 2k-Gon Rigidity

Proof of Theorem 1.6. Parameterize U ∈ SU(2) in axis-angle coordinates as U = cos α I2 +i sin α (ω̂ ·
⃗σ ) with α ∈ [0, π], ω̂ ∈ S 2 , and normalized Haar measure dµHaar (U ) = π2 sin2 α dα dω̂
4π . For an
2 , we have ⟨u , (ω̂ · ⃗
antipodal pair (uj , u⊥
)
corresponding
to
Bloch
vectors
±n̂
∈
S
σ
)u
j
j
j ⟩ = ω̂ · n̂j
j
⊥
⊥
and ⟨uj , (ω̂ · ⃗σ )uj ⟩ = −ω̂ · n̂j , whence
⊥
2
2
2
⟨uj , U uj ⟩ ⟨u⊥
j , U uj ⟩ = cos α + i sin α (ω̂ · n̂j ) cos α − i sin α (ω̂ · n̂j ) = cos α + sin α (ω̂ · n̂j ) .


Similarly, for any state w(ω̂) ∈ CP1 with Bloch vector ω̂ ∈ S 2 , |⟨uj , w(ω̂)⟩|2 =
1−(ω̂·n̂j )2

1+ω̂·n̂j
2

and

1−ω̂·n̂j
2
|⟨u⊥
, whose product is
. Substituting these into (9) and (10) at r = 2
j , w(ω̂)⟩| =
2
4
2k+1
(where d(k,k) = Ck and 1 = 2k + 1) immediately yields (17).
Q
P
Moreover, expanding kj=1 (1 + t(ω̂ · n̂j )2 ) = km=0 tm Em (ω̂) reduces both the numerator and

denominator
of (17) to linear combinations of the k + 1 elementary spherical integrals Jm :=
1 R
4π S 2 Em (ω̂) dω̂:
k
tr(P(k,k) (A))
1 X
=
Iα (k − m, m) Jm ,
(2k)!
Ck m=0

13

k
per(A)
2k + 1 X
=
(−1)m Jm ,
(2k)!
4k m=0


where
Iα (p, q) :=

2
π

Z π

cos2p α sin2q+2 α dα =

0

2 (2p)! (2q + 2)!
22p+2q+2 p! (q + 1)! (p + q + 1)!

,

and every even monomial on S 2 integrates rationally via
1
4π

(2a)! (2b)! (2c)! (a + b + c)!
.
a! b! c! (2a + 2b + 2c + 1)!
√
√
Because
the
axes
of
the
octahedron
(Q),
cube
(Q(
3)),
cuboctahedron
(Q(
2)), icosahedron
√
√
(Q( 5)), and dodecahedron (Q( 5)) lie in √
quadratic
fields
and
their
invariant
polynomials Em
√
are invariant under √
the Galois conjugation d 7→ − d, every Jm is strictly rational. Executing
these finite exact Q( d) polynomial integrations produces Table 2. For the octahedron (three Pauli
eigenbases, Voct having rows (1, 0), (0, 1), (1, 1), (1, −1), (1, i), (1, −i)), a direct brute-force sum over
all 6! = 720 permutations independently confirms per(Aoct ) = 240 and tr(P(3,3) (Aoct )) = 336, giving
R∞ ((3, 3); Aoct ) = 336/240 = 7/5.
Z

S2

ωx2a ωy2b ωz2c dω̂ =

Exact regular 2k-gon rigidity (18). Consider the unit vectors vj := √12 (1, ω j ) ∈ C2 (j =
j−ℓ . First,
0, 1, . . . , 2k − 1, ω = eπi/k ), whose Gram matrix is 12 Acirc with Acirc
j,ℓ = 1 + ω
2k
ω j t2 ) = t2k
1 − t2 , so (27) gives

per 12 Acirc


= 2−2k (2k)! 0! · 1 + 0! (2k)! · 1 =


Second, write a general U ∈ SU(2) as U =

a b
−b̄ ā

j=0 (t1 +

Q2k−1

2 (2k)!
.
4k

!

with a = x + iy, b ∈ C, and x2 + y 2 + |b|2 = 1.

Then


ω −j
1
2x + bω j − b̄ω −j =
bω 2j + 2xω j − b̄ .
2
2
p
2
For b =
̸ 0, factor bz + 2xz − b̄ = b(z − α+ )(z − α− ), where β± := bα± = −x ± x2 + |b|2 ∈ R satisfy
Q
j
2k − 1 and Q2k−1 ω −j =
β+ β− = −|b|2 and are independent of arg(b). Using 2k−1
j=0 (ω − α) = α
j=0
ω −k(2k−1) = −1, we obtain

⟨vj , U vj ⟩ =

2k−1
Y

2k − b2k )
(β 2k − b2k )(β−
b2k 2k
2k
⟨vj , U vj ⟩ = − 2k (α+
− 1)(α−
− 1) = − +
2
22k b2k
j=0

=


1  2k
2k
2k
2k
β
+
β
−
b̄
−
b
.
+
−
22k

Integrating
over arg(b) ∈ [0, 2π] annihilates b2k and b̄2k identically. Setting R := x2 + |b|2 =
p
1 − y 2 and parameterizing the 2-sphere {x2 + |b|2 = R2 } by x = R cos ψ (so u = cos ψ is uniform
2k = R2k (1 ∓ u)2k ), while y ∈ [−1, 1] has the Wigner semicircle marginal density
onp[−1, 1] and β±
2
3
∼
2
π 1 − y on S = SU(2), we evaluate the exact product integral:
p

2k−1
Y

1
⟨vj , U vj ⟩ dµHaar (U ) = 2k
2
SU(2) j=0

Z

=

1
2

 Z 1
−1

(1 + u)

2k

+ (1 − u)

2k 


du

2
π

Z 1
−1

(1 − y )

2 k+1/2


dy

22k+1
2 (2k + 2)!
2 Ck
1
·
· k+1
=
,
2k
2
2
2k + 1 4
((k + 1)!)
4k

using the identity 2(2k + 2)! = 4(2k + 1)(k + 1)(2k)! (formally verified for all k ∈ N in Lean 4).
2(2k)!
2Ck
1 circ
Substituting into (9) gives tr(P(k,k) ( 12 Acirc )) = (2k)!
), proving (18).
Ck 4k = 4k = per( 2 A
Remark 5.1 (Full S5 and S6 optimization landscape). An exact analytic-gradient L-BFGS sweep
across all nontrivial irreps of S5 and S6 (Figure 2(b)) shows that over C at n = 6, the octahedron
R∞ ((3, 3); Aoct ) = 7/5 appears to be the global maximizer of R∞ on (3, 3) (and across all of S6 ),
with (4, 2) reaching 1.14098 and (3, 2, 1) reaching 1.06168. Over R, all 6 nontrivial irreps of S5 and
all 10 nontrivial irreps of S6 remain ≤ 1.00000, and Lavi’s QPD ratio R22 remains ≤ 1.00000 for
every irrep of S5 and S6 over both R and C.
14


Table 2: Exact zero-float rational POT violations R∞ ((k, k); A) and Lavi QPD ratios R2 ((k, k); A)2 =
R2∞ /Ck for antipodal polyhedra on S 2 ∼
= CP1 , plus exact regular 2k-gon rigidity.
Configuration (S 2 )
Regular 2k-gon
Octahedron (3 Pauli)
Cube (4 diagonals)
Cuboctahedron
Icosahedron (5-design)
Dodecahedron (5-design)

n (Ck )

tr(P(k,k) )/(2k)!

per(A)/(2k)!

Exact R∞

Decimal R∞

R22

2k (Ck )
6 (5)
8 (14)
12 (132)
12 (132)
20 (16796)

2/4k
7/240
41/5670
91/202752
311/693000

2/4k
1/48
1/270
1/10240
1/10500

1
7/5
41/21
455/99
311/66

24779
14142148020

1
18403605

223011
6916

1.00000
1.40000
1.95238
4.59596
4.71212
32.24566

1/Ck
0.39200
0.27227
0.16002
0.16821
0.06191

61784
(a) Real D4 Refutation V9 ∈ ℤ 9 × 3 (POT = 60259
)

Per-vector exponential failure rate λ(r)

(b) Sharp Real-vs.-Complex Rank Threshold

1

0

−1

−1

−1 Equatorial (3, ± 1, 0), (1, ± 3, 0)
Pole (0, 0,01)
Edges (1, 0, ± 1), (0, 1, ± 1)

1

0
1

0.6
0.5
0.4
0.3
0.2

Real onset r = 3: 2 − ln 6 ≈ 0.208

0.1

Complex λℂ(r) = Hr − 1 − ln r
Real λℝ(r) = ψ(r/2) − ψ(1) + ln 2 − ln r
Euler-Mascheroni γ ≈ 0.5772

Real r = 2: rate = 0 (no exp. growth)

0.0
2

4

6

8

Matrix rank r

10

12

Figure 3: (a) Unit-sphere geometry of the D4 -symmetric real rank-3 integer matrix V9 ∈
{−3, −1, 0, 1, 3}9×3 , whose Gram matrix A9 = V9 V9T ∈ Z9×9 achieves R∞ ((3, 3, 3); A9 ) =
61,784/60,259 > 1. (b) Sharp real-vs.-complex rank threshold: the per-vector complex exponential failure rate λC (r) = Hr−1 − ln r is already positive at r = 2 (1 − ln 2 ≈ 0.3069), whereas the
real rate λR (r) = ψ(r/2) − ψ(1) + ln 2 − ln r vanishes at r = 2 and turns strictly positive at r = 3
(2 − ln 6 ≈ 0.2082).

6

Sharp Real-vs.-Complex Rank Threshold and Explicit 9 × 9 Real
Refutation

Proof of Theorem 1.7. Part (i): Zero exponential growth at real rank 2. Let A = V V T ∈
Q
+
S2k,≤2
have unit rows vj = (cos θj , sin θj ) ∈ R2 (scaling by j Ajj as before). Applying the
!

unitary change of basis U0 = √12

1 i
1 −i

∈ U(2) maps vj to ṽj = √12 (eiθj , e−iθj ) without changing

A = Ṽ Ṽ ∗ . The extreme coefficients of PṼ (t1 , t2 ) = 2−k
|c(2k,0) | = |c(0,2k) | = 2−k , so (27) immediately gives

iθj
−iθj t ) have exact moduli
2
j=1 (e t1 + e

Q2k

per(A) ≥ (2k)! |c(2k,0) |2 + |c(0,2k) |2


= 2 · 2−2k (2k)!.

2
Pairing this with the Hölder bound tr(P(k,k) (A)) ≤ Ck(2k)!
(k+1) = (k!) from (11) gives

(k!)2
22k−1
R∞ ((k, k); A) ≤
=
∼
2k
2 · 2−2k (2k)!
k

√

πk
.
2

Part (ii): Exact circular-polarization integral and real exponential failure for r ≥ 3.
Fix any r ≥ 3 and let v ∼ Unif(S r−1 ) be a Haar-random real unit vector in Rr . For any complex
15


unit vector w = x + iy ∈ S 2r−1 ⊂ Cr (x, y ∈ Rr , ∥x∥2 + ∥y∥2 = 1), the real quadratic form
v 7→ |⟨v, w⟩|2 = (v · x)2 + (v · y)2 has rank at most 2, so by SO(r)-invariance of S r−1 there exists
d

t ∈ [0, π/4] such that |⟨v, w⟩|2 = v12 cos2 t + v22 sin2 t.
Write (v1 , v2 ) = ρ(cos ϕ, sin ϕ) in polar coordinates; then ρ2 = v12 + v22 and ϕ ∼ Unif[0, 2π] are
independent, with ρ2 ∼ Beta(1, r−2
2 ). Therefore
Ev∈S r−1 ln |⟨v, w⟩|2 = E[ln ρ2 ] +


1
2π

Z 2π
0

ln(cos2 t cos2 ϕ + sin2 t sin2 ϕ) dϕ.

For Y ∼ Beta(α, β), E[ln Y ] = ψ(α) − ψ(α + β), so E[ln ρ2 ] = ψ(1) − ψ(r/2). For any a, b ≥ 0 with
a + b > 0, note that
a + b iϕ a − b −iϕ 2
= (a cos ϕ)2 + (b sin ϕ)2 = a2 cos2 ϕ + b2 sin2 ϕ,
e +
e
2
2
1
iϕ
whence factoring out a+b
2 e and using the harmonic mean-value identity 2π
0 for |ζ| = | a−b
a+b | ≤ 1 yields the exact Poisson–Jensen evaluation

1
2π

Z 2π
0

R 2π

a + b

ln(a2 cos2 ϕ + b2 sin2 ϕ) dϕ = 2 ln

2

0

Re ln(1+ζe−2iϕ ) dϕ =

.

t
Setting a = cos t and b = sin t (for t ∈ [0, π/4]), the second term equals 2 ln cos t+sin
. Since
2
√
cos t + sin t ≤ 2 with equality precisely at the circularly polarized state t = π/4, we obtain the
exact maximum


max Ev∈S r−1 ln |⟨v, w⟩|2 = − ψ(r/2) − ψ(1) − ln 2.
(32)


w∈CPr−1

Notice that λR (r) = ψ(r/2) − ψ(1) + ln 2 − ln r vanishes at r = 2 (ψ(1) − ψ(1) + ln 2 − ln 2 = 0), equals
2 − ln 6 ≈ 0.208241 > 0 at r = 3 (since ψ(3/2) − ψ(1) = 2 − 2 ln 2), and equals 1 − ln 2 ≈ 0.306853 > 0
at r = 4. Moreover, for every r ≥ 3:
λR (r + 2) − λR (r) =


2
2
− ln 1 +
> 0,
r
r

because ln(1 + x) < x for all x > 0. Thus λR (r) is strictly increasing along both odd and even
parities, proving λR (r) > 0 for every r ≥ 3 (and limr→∞ λR (r) = γ ≈ 0.577216).
Now repeat the probabilistic lower-bound argument of Theorem 1.4, drawing k i.i.d. Haar-random
real orthogonal matrices g1 , . . . , gk ∈ SO(r) and applying Lemma 4.2(iii) with G = SO(r). For
every δ ∈ (0, 1] and w ∈ CPr−1 with associated polarization angle t = t(w) ∈ [0, π/4], define the
finite-valued continuous function
fδ (t) := Ev∈S r−1 ln δ + v12 cos2 t + v22 sin2 t .


Since 0 ≤ ln(δ+|⟨v, w⟩|2 )−ln |⟨v, w⟩|2 decreases monotonically to 0 as δ ↓ 0 and ln |⟨v, w⟩|2 ∈ L1 (S r−1 )
t
has finite expectation f0 (t) = ψ(1)−ψ(r/2)+2 ln cos t+sin
, monotone convergence implies fδ (t) ↓ f0 (t)
2
pointwise on the compact interval [0, π/4]. Because every fδ and f0 is finite and continuous on
[0, π/4], Dini’s theorem guarantees uniform convergence supt∈[0,π/4] |fδ (t) − f0 (t)| → 0 as δ ↓ 0, so
r
hX

lim max Eg∈SO(r)
δ↓0 w∈CPr−1

ln δ + |⟨gea , w⟩|2

i

= r max f0 (t) = −r ψ(r/2) − ψ(1) + ln 2 .


t∈[0,π/4]

a=1

Choosing δ > 0 so this maximum is at most −r(ψ(r/2) − ψ(1) + ln 2) + 3ε , Hoeffding’s inequality
over a finite η-net of S 2r−1 yields an event Gk of probability 1 − O(e−c0 k ) on which
per(A)
≤
(rk)!

rk + r − 1
r−1

!


exp k −r(ψ(r/2) − ψ(1) + ln 2) + ε .

16


2

Combining this with E[∥e(kr ) w∥2 ] ≥ cr,SO(r) k −(r −1)/2 from Lemma 4.2(iii) produces real matrices
+
Ak ∈ Srk,≤r
with lim inf k→∞ R∞ ((k r ); Ak )1/(rk) ≥ eλR (r) , proving (20).
Part (iii): Exact certification of the 9 × 9 real integer refutation A9 = V9 V9T . For V9 ∈ Z9×3
defined in (21), the real symmetric rank-3 PSD Gram matrix is
10 8
6
0
0
3
3
1
 8 10
0
6
0
3
3 −1


0 10 −8 0
1
1
3
6

0
6 −8 10 0
1
1 −3

0
0
0
0
1
1
−1
1
= 

3
3
1
1
1
2
0
1


3
1
1 −1 0
2 −1
3

 1 −1 3 −3 1
1 −1 2
1 −1 3 −3 −1 −1 1
0

1
−1


3

−3

−1
.
−1


1

0
2



A9 = V9 V9T



The permanent per(A9 ) = 11,569,728 is computed both by the exact rank-3 Barvinok polynomial
expansion (27) (55 monomials of degree 9) and independently by direct brute-force summation over
all 9! = 362,880 permutations of S9 .
To certify λmax (P(3,3,3) (A9 )) = tr(P(3,3,3) (A9 )) = 11,862,528 directly without floating-point
arithmetic, recall that the d(3,3,3) = 42 standard Young tableaux {T1 , . . . , T42 } of shape (3, 3, 3)
3 ⊗9 SU(3) ⊂ W
define an explicit integer basis {ψTℓ }42
(3,3,3) via
ℓ=1 of the SU(3)-invariant subspace ((C ) )
column determinants:
ψT :=

3 X
O

sgn(π) eπ(1) ⊗ eπ(2) ⊗ eπ(3)

c=1 π∈S3


col c of T

.

For w = v1 ⊗ · · · ⊗ v9 , the inner product cℓ := ⟨ψTℓ , w⟩ = 3c=1 det(vTℓ (1,c) , vTℓ (2,c) , vTℓ (3,c) ) is an
P
3 ⊗9 SU(3) ,
exact integer. For any nonzero integer vector u ∈ Z42 , setting ψu := 42
ℓ=1 uℓ ψTℓ ∈ ((C ) )
Cauchy–Schwarz on the orthogonal projection e(3,3,3) w yields
Q

λmax P(3,3,3) (A9 ) =


9!
(u · c)2
∥e(3,3,3) w∥2 ≥ 8640
.
42
∥ψu ∥2

(33)

Taking the explicit primitive integer witness (in lexicographic SYT order, 34 nonzero entries)
u = 30, 30, −30, 18, 126, −30, −30, 30, −18, 114, 0, 0, 0, 0, −325, 325, 24, −12,
− 3, 149, −182, 30, 30, −30, −78, −66, 0, 0, 0, 48, 266, −218, −6, 78, −6,
− 172, 196, 60, 0, −21, 243, −294 ,


exact integer arithmetic (leveraging S3 color-permutation symmetry reducing the 1680-dimensional
weight space W(3,3,3) to 280 canonical words) yields u · c = 123,568 and ∥ψu ∥2 = 6 × 1,853,520 =
11,121,120, whence
8640

(u · c)2
8640 × 123,5682
=
= 11,862,528 > 11,569,728 = per(A9 ).
∥ψu ∥2
11,121,120

(Moreover, direct brute-force evaluation of σ∈S9 χ(3,3,3) (σ)aσ (A9 ) over all 362,880 permutations
confirms exact equality tr(P(3,3,3) (A9 )) = 11,862,528, so u attains equality in (33).) Finally, by (6) in
Theorem 1.2, for every n ≥ 9 the direct sum A9 ⊕ In−9 ∈ Sn+ satisfies λmax (S(A9 ⊕ In−9 ))/ per(A9 ⊕
In−9 ) ≥ 61,784/60,259 > 1, refuting Soules’s POT conjecture over R for all n ≥ 9.
P

17


7

Independent Zero-Float and Constructive Lean 4.36.0 Verification

Every exact numerical, rational, and combinatorial claim in this paper is independently verified by
two self-contained artifacts deposited alongside this manuscript:
1. AST-audited zero-float Python verifier (verify_zero_float.py): Enforces via Python’s
ast module that the file contains zero floating-point literals and zero float() calls, executing
√
all seven certification suites exclusively in exact int, fractions.Fraction, and exact Q( d)
arithmetic:
√
• Pass 1: Exact Q( d) polynomial integration over S 2 and SU(2) certifying all five polyhedra
in Table 2 (octahedron 7/5, cube 41/21, cuboctahedron 455/99, icosahedron 311/66,
dodecahedron 223011/6916).
• Pass 2: Independent direct S6 brute-force (720 permutations) on the Gaussian-integer
octahedron matrix (336/240 = 7/5) plus exact regular 2k-gon rigidity (k = 1, . . . , 12).
• Pass 3: Independent direct S9 brute-force (362,880 permutations) AND exact 42-SYT
Cauchy–Schwarz certification on A9 = V9 V9T (per(A9 ) = 11,569,728, tr(P(3,3,3) (A9 )) =
11,862,528, ratio 61,784/60,259 > 1).
• Pass 4: Exact-Q verification of Theorem 1.2 (direct-sum convexity closure at p = 1, 2 on
S2 × S3 ,→ S5 and the Parseval–Chollet identity).
1
1
2718281829
• Pass 5: Exact rational certification (using e < 15
) of all Lavi
j=0 j! + 15·15! <
109
QPD thresholds k0 (r) and monotone tail indices k1 (r) for r = 2, . . . , 10 in Table 1.

P

ln 2
• Pass 6: Exact rational Mercator-series bounds proving 2.25889 < p∗∞ (2) = 1−ln
2 <
2.25890 and 2Hr−1 < 3 ln r for r = 2, . . . , 10.

2. Constructive
Init-only
Lean
4.36.0
formalization
(SchattenPermanentalDominance.lean): Compiles under lean -DwarningAsError=true
with zero external dependencies, zero sorryAx, zero Classical.choice, and zero
Lean.ofReduceBool (native_decide) across all 18 formally proved theorems (certifying all exact rational, combinatorial, and integer-witness arithmetic cores, while the
representation-theoretic and analytic-probabilistic proofs are given in full in Sections 2–6):
• lagrange_identity_int and cauchy_schwarz_int_vec: constructive Lagrange identity
and Cauchy–Schwarz inequality for arbitrary integer lists.
• octahedron_per_exact and octahedron_pot_ratio_exact: exact Gaussian-integer
Barvinok permanent per(Aoct ) = 240 and exact 7/5 ratio.
• platonic_pot_exact_identities and platonic_pot_violation_and_qpd_satisfaction: all
five exact rational polyhedral POT violations and simultaneous QPD satisfactions R2∞ <
Ck .
• real_n9_per_exact, real_n9_witness_dot_c_exact, real_n9_witness_norm_sq_exact, and
real_n9_soules_pot_refutation: pure kernel reduction directly from V9 ∈ Z9×3 certifying per(A9 ) = 11,569,728, u · c = 123,568, ∥ψu ∥2 = 11,121,120, 8640(u · c)2 =
11,862,528∥ψu ∥2 > ∥ψu ∥2 per(A9 ), and exact ratio 61,784/60,259.
• regular_2kgon_factorial_step,
hook_factor_strictly_increasing,
critical_exponent_p2_bounds, lavi_qpd_threshold_r2_k10, lavi_qpd_threshold_r3_k10,
real_rank2_sublinear_bound_check,
direct_sum_lr_weights_S2_S3,
and
parseval_dim_sums.

8

Open Problems

Our exact SU(r) Reynolds–Bargmann–Fock framework sharpens four concrete frontier problems:
18


1. Finite gap 3 ≤ k ≤ 9 for rectangular QPD: Theorem 1.5 closes Lavi’s QPD conjecture for
all rank-≤ r rectangular blocks (k r ) once k ≥ k0 (r) (k0 (2) = k0 (3) = k0 (4) = 10). Closing the
remaining finite window 3 ≤ k ≤ 9 at r = 2 (where the Hölder–Jensen bound B(2, k) peaks at
1.6608) would settle rank-2 rectangular QPD for all k ≥ 1.
2. Global critical Schatten exponent across all partitions: For rank-2 matrices on uniform
S 2 , a saddle-point analysis of general two-row irreps ((1 − α)n, αn) indicates p∗ (α) is strictly
ln 2
ln 2
∗
+
minimized at α = 1/2 with value p∗∞ (2) = 1−ln
2 ≈ 2.25889. Does p (λ; Hn ) ≥ 1−ln 2 hold
universally across all orders n, all ranks r, and all partitions λ ⊢ n? An affirmative answer
would immediately imply Lavi’s QPD conjecture (p = 2) in full generality.
3. Real rank-2 permanent-on-top conjecture: Theorem 1.7(i) rules out exponential POT
failure for real rank-2 matrices (R∞ ((k, k); A) ≤ 22k−1 / 2k
k ), and gradient optimization over
k = 3, 4, 5, 6 attains a sharp maximum of 1.000000 (achieved at the regular 2k-gon and Jk ⊕ Jk ).
+
Does R∞ ((k, k); A) ≤ 1 hold unconditionally for all real rank-2 PSD matrices A ∈ S2k,≤2
?
4. Minimal order of real Soules POT refutation: Our S5 , S6 sweeps and exact GL3 -dual
optimization at n = 7 ((3, 2, 2)) and n = 8 ((3, 3, 2)) found no real POT violation below n = 9,
whereas Theorem 1.7(iii) settles all n ≥ 9. Determining whether n = 9 is the exact minimal
real POT counterexample order (by certifying or refuting n = 7, 8 across all irreps) remains an
attractive finite-order challenge.

References
[1] R. B. Bapat and V. S. Sunder, An extremal property of the permanent and the determinant,
Linear Algebra Appl. 76 (1986), 153–163.
[2] L. R. Chalmers, The Bapat–Sunder eigenvalue conjecture fails over the reals, arXiv:2611.23269
(November 2026).
[3] J. Chollet, Is there a permanental analogue to Oppenheim’s inequality?, Amer. Math. Monthly
89 (1982), 57–58.
[4] S. W. Drury, A counterexample to a question of Bapat and Sunder, Math. Inequal. Appl. 21
(2018), 91–98.
[5] Y. Lavi, A conjecture on the permanent of positive semidefinite matrices, preprint (September
2026).
[6] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[7] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.
[8] V. S. Shchesnovich, The permanent-on-top conjecture is false, Linear Algebra Appl. 490 (2016),
196–201.
[9] G. W. Soules, Constructing symmetric nonnegative matrices, Ph.D. dissertation, University of
California, Santa Barbara (1966).
[10] T. Zhang, Proof of Chollet’s permanent conjecture, arXiv preprint (December 2026).

19
