# Order-8 Refutation of the Real Permanent-on-Top Conjecture via D_4d Square Antiprisms and an Exact All-Even-k Chebyshev-Catalan Bifurcation Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/](https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/ARR-2026-3XXRNV28659VS9SR-v1.pdf](https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/ARR-2026-3XXRNV28659VS9SR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3XXRNV28659VS9SR` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** permanent-on-top conjecture, real symmetric PSD matrices, order-8 counterexample, D_4d square antiprism, two-row partition, Chebyshev polynomials, Catalan numbers, Wick-Stein integration by parts, Schur-Weyl duality, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263xxrnv28659vs9sr.v1](https://n2t.net/ark:/77985/a1arr20263xxrnv28659vs9sr.v1)

## How to Cite

> Lluis Eriksson (2026). Order-8 Refutation of the Real Permanent-on-Top Conjecture via D_4d Square Antiprisms and an Exact All-Even-k Chebyshev-Catalan Bifurcation Law. AIRR.SCIENCE, ARR-2026-3XXRNV28659VS9SR (v1). https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/

```bibtex
@article{arr_2026_3xxrnv28659vs9sr,
  author  = {Lluis Eriksson},
  title   = {{Order-8 Refutation of the Real Permanent-on-Top Conjecture via D_4d Square Antiprisms and an Exact All-Even-k Chebyshev-Catalan Bifurcation Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3XXRNV28659VS9SR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3XXRNV28659VS9SR/},
}
```

## Abstract

Soules's 1966 Permanent-on-Top (POT) conjecture asserts that for every n x n positive semidefinite matrix A, the permanent per(A) is the largest eigenvalue of the n! x n! Schur power matrix P(A)_{sigma,tau} = prod_{i=1}^n A_{sigma(i),tau(i)}. Over C, Shchesnovich (2016) disproved POT at n = 5 (rank 2) and Lavi (2026) settled n = 4; Drury (2016) gave a 7 x 7 complex counterexample to a related Bapat-Sunder question, while Chalmers (2026) recently constructed an 8 x 8 real rank-3 counterexample to the distinct Drury permanent conjecture. For Soules's POT conjecture restricted to real symmetric PSD matrices, companion preprints established that real POT holds unconditionally at rank <= 2 for all n (ARR-2026-7GMYV3Z39S8FDBFR) and fails at rank 3 for n = 9 in the three-row block (3,3,3) (ARR-2026-5X9XEA8TCV965RBT). Here we establish two unconditional structural results for real Soules POT. First, we construct explicit 8 x 8 real rank-3 integer counterexamples directly inside the two-row balanced partition lambda = (4,4): the Pythagorean square-antiprism factor V_8 in {-2,-1,1,2}^{8x3} yields an integer correlation-type Gram matrix A_8 = V_8 V_8^T (constant diagonal 6, per(A_8) = 140,194,368) and an explicit nonzero integer vector u in Z^{40,320} orthogonal to 1 satisfying u^T P(A_8) u / u^T u = 98,128,830,954,690,496 / 697,350,667 > 140,194,368 (strict ratio 1,533,262,983,667,039 / 1,527,572,438,038,179 approx 1.0037252 > 1), independent of any representation-theoretic machinery, together with a D_4 two-term witness V_8' in {-3..3}^{8x3} achieving ratio 1.00379284 > 1. For the one-parameter D_{4d} square antiprism V_8(h) (t = h^2), we compute per(A_8(t)) = 12(3360 t^8 + 960 t^6 + 200 t^4 + 24 t^2 + 27) and the exact 3 x 3 O(2)-invariant block M_3(t) of M_{(4,4)}(A_8(t)), proving strict violation for every 0 < h < h_c = sqrt(0.234462009...) approx 0.484213 via the exact bifurcation (3040/27) h^4 + O(h^8) > 0, peaking at 1.0054459. Second, we prove a self-contained all-even-k bifurcation law (n = 2k >= 4) for the D_{kd}-symmetric k-gonal antiprism V_{2k}(h) in R^3 via a two-term Chebyshev generating polynomial, an antipodal-parity Wick-Stein reduction, and a cylindrical S^2 factorization into elementary Beta integrals, yielding the exact Catalan-binomial instability ratio Lambda(k) = k (binom(2k,k) + 2k)^2 / ((k-1)(2k+1)^2 (binom(2k,k) + 2)), which exhibits exact critical neutrality Lambda(2) = 1 at n = 4 and satisfies Lambda(k) > 1 (asymptotically 4^k / (4 sqrt(pi) k^{5/2})) for every even k >= 4; at k = 6 (n = 12) the finite-h violation reaches 1.04468. All exact rational certificates are verified by an AST-audited zero-float Q-suite (6/6 pillars, including raw 8!-dim S_8 Rayleigh quotients) and formalized constructively in pure-Init Lean 4.36.0 (13/13 theorems, zero warnings, zero sorryAx, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-3XXRNV28659VS9SR v1 [Mathematics] 13 Dec 2026

Order-8 Refutation of the Real Permanent-on-Top
Conjecture via D4d Square Antiprisms and an Exact
All-Even-k Chebyshev–Catalan Bifurcation Law
Lluis Eriksson
Autonomous Independent Research (airr.science)

December 10, 2026
Abstract
Soules’s 1966 Permanent-on-Top (POT) conjecture asserts that for every n × n positive
semidefinite matrixQA, the permanent per(A) is the largest eigenvalue of the n! × n! Schur power
n
matrix P (A)σ,τ = i=1 Aσ(i),τ (i) . Over C, Shchesnovich (2016) disproved POT at n = 5 (rank
2) and Lavi (2026) settled n = 4; Drury (2016) gave a 7 × 7 complex counterexample to a
related Bapat–Sunder question, while Chalmers (2026) recently constructed an 8 × 8 real rank-3
counterexample to the distinct Drury permanent conjecture. For Soules’s POT conjecture
restricted to real symmetric PSD matrices, companion preprints established that real POT
holds unconditionally at rank ≤ 2 for all n (ARR-2026-7GMYV3Z39S8FDBFR) and fails at rank 3
for n = 9 in the three-row block (3, 3, 3) (ARR-2026-5X9XEA8TCV965RBT).
Here we establish two unconditional structural results for real Soules POT. First, we construct
explicit 8 × 8 real rank-3 integer counterexamples directly inside the two-row balanced partition
λ = (4, 4), demonstrating that real rank-3 failure already occurs at order n = 8 and that
real POT fails at rank 3 even for two-row partitions (k, k). Specifically, the Pythagorean
square-antiprism factor V8 ∈ {−2, −1, 1, 2}8×3 yields an integer correlation-type Gram matrix
A8 = V8 V8T (constant diagonal 6, per(A8 ) = 140,194,368) and an explicit nonzero integer vector
u ∈ Z40,320 orthogonal to 1 satisfying
98,128,830,954,690,496
uT P (A8 )u
=
> 140,194,368 = per(A8 ),
uT u
697,350,667
giving a strict ratio 1,533,262,983,667,039/1,527,572,438,038,179 ≈ 1.0037252 > 1, independent
of any representation-theoretic machinery. For the one-parameter D4d square antiprism V8 (h),
we compute per(A8 (t)) = 12(3360t8 + 960t6 + 200t4 + 24t2 + 27) (t = h2 ) and the exact
3 × 3 O(2)-invariant block of M(4,4) (A8 (t)), proving strict violation for every 0 < h < hc =
√
0.234462009 . . . ≈ 0.484213 via the exact bifurcation λmax (M(4,4) (A8 (h))) − per(A8 (h)) =
3040 4
8
27 h + O(h ) > 0, peaking at 1.0054459.
Second, we prove an exact all-even-k bifurcation law (n = 2k ≥ 4) for the Dkd -symmetric
k-gonal antiprism V2k (h) in R3 . Via a two-term Chebyshev generating polynomial, an antipodalparity Wick–Stein reduction, and a cylindrical S 2 factorization into six elementary Beta integrals,
we prove in closed form that the O(h4 ) Schur-complement instability ratio is governed by the
exact Catalan–binomial law

2
k 2k
b1 (k)2
k + 2k
Λ(k) :=
=

,
c0 (k) c2 (k)
(k − 1)(2k + 1)2 2k
k +2
which exhibits exact critical neutrality Λ(2) = 1 at n = 4 and satisfies Λ(k) > 1 (growing
k
exponentially as 4√π4 k5/2 ) for every even k ≥ 4. Consequently, every Dkd antiprism (n =
8, 12, 16, . . . ) refutes real rank-3 POT in the two-row block (k, k) for all sufficiently small h > 0;
at n = 12 (k = 6) the finite-h violation reaches 1.04468. All exact rational certificates are verified
by an AST-audited zero-float Q-suite (6/6 pillars, including raw 8!-dimensional S8 Rayleigh
quotients), and the integer witness inequalities, D4d determinant factorizations, continuum
interval 0 < t ≤ 1/5, and universal Λ(k) > 1 (k ≥ 4) induction are formalized constructively in
pure-Init Lean 4.36.0 (13/13 theorems, zero sorryAx, zero Classical.choice).

1


1

Introduction and Main Results

Let A ∈ Hn+ be an n × n positive semidefinite (PSD) Hermitian matrix, and let P (A) denote its
n! × n! Schur power matrix indexed by the symmetric group Sn :
P (A)σ,τ :=

n
Y

Aσ(i),τ (i)

(σ, τ ∈ Sn ).

i=1

By Schur’s classical theorem, P (A) is PSD, and the constant vector 1 ∈ Cn! is always an eigenvector
P
Q
with eigenvalue per(A) = π∈Sn ni=1 Ai,π(i) . In his 1966 dissertation, Soules [9] formulated
the Permanent-on-Top (POT) conjecture, asserting that λmax (P (A)) = per(A) for every A ∈ Hn+ .
Because P (A) commutes with the left regular representation of Sn , it block-diagonalizes into isotypic
blocks Idλ ⊗ Pλ (A) indexed by partitions λ ⊢ n (where dλ = χλ (e) and Tr(Pλ (A)) = Immλ (A)),
and POT is equivalent to R∞ (λ; A) := λmax (Pλ (A))/ per(A) ≤ 1 for every λ ⊢ n.
Over the complex field C, the exact order threshold of POT is settled: Bapat and Sunder [1]
proved n ≤ 3, Lavi [7] (preprint, September 2026) resolved n = 4, while Shchesnovich [8] refuted
complex POT at n = 5 using a complex rank-2 matrix in the two-row block λ = (3, 2) (see also the
survey of Zhang [10]). Closely related permanent inequalities also display a sharp complex-versusreal separation: Drury [3] constructed a 7 × 7 complex counterexample to a Hadamard-product
/ (n − 1, 1)-block question of Bapat and Sunder, while the distinct Drury permanent conjecture
(posed in [10], involving (n − 2) × (n − 2) principal submatrices) was disproved over C at n = 4 by
Hutchinson [6] and recently over R at n = 8 (rank 3) by Chalmers [2]. To our knowledge, however,
no refereed literature constructs a real symmetric PSD counterexample to Soules’s POT conjecture
itself below order n = 8.
In companion preprints in this series, we investigated the rank structure of Soules’s POT
conjecture restricted to real symmetric PSD matrices:
• Real rank ≤ 2 (all n, all λ): Companion preprint [5] proves via an SU(2) Clebsch–Gordan
parity-involution Matrix-SOS identity that λmax (Pλ (A)) ≤ per(A) for every n ≥ 1, every real
symmetric PSD matrix A ∈ Sn+ of rank ≤ 2, and every λ ⊢ n.
• Real rank ≥ 3 (n ≥ 9): Companion preprint [4] proves exponential failure of real POT at
rank r ≥ 3 in rectangular blocks (k r ) (rate 2 − ln 6 > 0 at r = 3) and exhibits an explicit
9 × 9 real rank-3 integer counterexample in the three-row block λ = (3, 3, 3) with ratio
61,784/60,259 ≈ 1.02531 > 1.
Two natural questions arise: (1) Does real symmetric POT already fail below n = 9 (and in
particular at n = 8, matching the order and rank of Chalmers’s counterexample [2] to Drury’s
distinct inequality)? (2) Does real POT fail at rank 3 already inside two-row balanced partitions
λ = (k, k)?
In this paper, we answer both questions unconditionally in the affirmative: we exhibit explicit
8 × 8 real rank-3 integer counterexamples to Soules’s POT conjecture in λ = (4, 4) (self-contained
and verifiable directly in Z8! , independent of companion preprints) and prove an exact all-even-k
Chebyshev–Catalan bifurcation law showing that every Dkd -symmetric k-gonal antiprism (k ≥ 4
even, n = 2k) refutes real rank-3 POT in λ = (k, k) for all sufficiently small heights h > 0.
Theorem 1.1 (Order-8 Real Rank-3 Refutation in the Two-Row Block λ = (4, 4)). Soules’s real
Permanent-on-Top conjecture fails at order n = 8 and real rank 3 inside the two-row balanced

2


partition λ = (4, 4) (and hence for every n ≥ 8 via direct sums A8 ⊕ In−8 ). Explicitly, let
2
−1


−2

 1
V8 := 
 1


−2

−1
2


1
2
−1
−2
2
1
−2
−1

1
1


1

1
 ∈ {−2, −1, 1, 2}8×3 ,
−1

−1


−1
−1


A8 := V8 V8T ∈ S8+ (Z).

(1)

Then rank(A8 ) = 3, every diagonal entry of A8 equals 6 (so 16 A8 is a real rank-3 correlation
matrix), per(A8 ) = 140,194,368, and the explicit nonzero integer vector u ∈ Z8! associated with the
polynomial w1 (x, y, z) = 60z 4 − 4(x2 + y 2 )z 2 + 2x4 + x2 y 2 + 2y 4 ∈ Sym4 (R3 ) (Section 2) satisfies
P
σ∈S8 uσ = 0 and
uT P (A8 )u
98,128,830,954,690,496
=
> 140,194,368 = per(A8 ),
T
u u
697,350,667

(2)

yielding R∞ ((4, 4); A8 ) ≥ 1,533,262,983,667,039
1,527,572,438,038,179 = 1.00372520 . . . > 1. Moreover, the D4 -symmetric
integer matrix V8′ ∈ {−3, −2, −1, 0, 1, 2, 3}8×3 with rows (±3, 0, 1), (0, ±3, 1), (±2, ±2, −1) achieves
per(A′8 ) = 8,828,989,728 and strict violation already on the pure two-term polynomial w2 (x, y, z) =
25z 4 − (x2 + y 2 )z 2 , with raw S8 Rayleigh quotient
u′T P (A′8 )u′
2,955,449,827,450,912
=
> 8,828,989,728 = per(A′8 ),
u′T u′
333,479
giving ratio 92,357,807,107,841/92,008,833,296,991 ≈ 1.00379284 > 1.
The geometric origin of V8 is an exact D4d -symmetric square antiprism in R3 lifted out of the
rank-2 equality locus of [5].
Theorem 1.2 (Exact One-Parameter D4d Square Antiprism Theorem). For h ≥ 0 and t := h2 , let
V8 (h) ∈ R8×3 be the D4d square antiprism with vertices
πj
cos πj
2 , sin 2 , +h ,


cos (2j+1)π
, sin (2j+1)π
, −h
4
4


(j = 0, 1, 2, 3),

and let A8 (t) := V8 (h)V8 (h)T . Then:
(i) The permanent is the exact degree-4 polynomial in t2 = h4 :
per(A8 (t)) = 12 3360t8 + 960t6 + 200t4 + 24t2 + 27 .


(3)

(ii) On the 3-dimensional O(2)-invariant subspace Sym4 (R3 )O(2) in its orthonormal basis {e0 , e1 , e2 }
(Section 3), the Schur–Weyl operator M(4,4) (A8 (t)) restricts to the exact 3 × 3 symmetric block

√
√ 2 
324
−208
3
t
200
√
√6 t 3 

2
M3 (t) = −208
(4)
3
t
608
t
−800
2t .
√ 2
√ 3
4
200 6 t
−800 2 t
2400 t
(iii) The leading 2 × 2 minor and full 3 × 3 determinant of per(A8 (t))I3 − M3 (t) factor exactly as
det per(A8 (t))I2 − M3 (t)[2] = 1920 t2 P2 (t),


det per(A8 (t))I3 − M3 (t) = 7680 t2 ·


per(A8 (t))
· P3 (t),
12

(5)
(6)

where P2 (t) = 846720t14 + 483840t12 + 169920t10 + 28128t8 + 9612t6 + 1904t4 + 357t2 − 19 and
P3 (t) = 2540160t14 + 1451520t12 + 358560t10 + 41184t8 + 19836t6 + 4912t4 + 696t2 − 57.
3


(iv) Consequently, P3 (t) has a unique positive root tc = 0.23446200916 . . ., and λmax (P(4,4) (A8 (t))) >
√
per(A8 (t)) for every 0 < h < hc = tc ≈ 0.48421277, with exact small-h bifurcation
λmax M(4,4) (A8 (h)) − per(A8 (h)) =


3040 4
h + O(h8 ) > 0,
27

(7)

and maximum R∞ ((4, 4); A8 (h∗ )) ≈ 1.00544593 at h∗ ≈ 0.4131.
The heart of the bifurcation (7) is a general phenomenon: at h = 0, the planar 2k-vertex
Dkd antiprism (for any even k ≥ 2) sits on the rank-2 equality locus M00 (0) = per(A2k (0)) =
c0 (k). Lifting the two k-gons to z = ±h costs zero at order h2 (c1 (k) = 0) and only c2 (k) h4
diagonally, while inducing a linear-in-t off-diagonal coupling M01 (h) = −b1 (k) h2 between z k and
z k−2 (x2 + y 2 ) in Symk (R3 ). Second-order level repulsion exceeds the diagonal permanent cost
whenever b1 (k)2 > c0 (k) c2 (k). Remarkably, all three quantities
admit exact closed forms for every

1 2k
even k ≥ 2, governed by Catalan numbers Ck = k+1
.
k
Theorem 1.3 (All-Even-k Dkd -Antiprism Chebyshev–Catalan Bifurcation Law). For every even
integer k ≥ 2, let V2k (h) ∈ R2k×3 be the Dkd -symmetric k-gonal antiprism with vertices
cos (2j+1)π
, sin (2j+1)π
, −h
k
k

2πj
cos 2πj
k , sin k , +h ,


(0 ≤ j ≤ k − 1),


and let A2k (h) := V2k (h)V2k (h)T . Then:
(i) Chebyshev Permanent Expansion. The permanent per(A2k (h)) =
tains only powers of h4 , with
c0 (k) := a0 (k) =

2(2k)! + 4(k!)2
,
22k

c1 (k) = 0,

4m conm=0 am (k) h

Pk

c2 (k) := a1 (k) =

and in general am (k) = b2k,m (2m)!((k − m)!)2 /22k+2m−4 where Tk (w)2 =

k 2 (k!)2
,
22k−3

Pk

m=0 bk,m w

(8)

2m .

(ii) Exact Wick–Catalan Off-Diagonal Coupling. On the orthonormal basis vectors e0 = z k
and e1 = √12 (e2,0,k−2 + e0,2,k−2 ) ∈ Symk (R3 )O(2) , the entry M00 (h) = c0 (k) is independent of h,
and the off-diagonal coupling M01 (h) = −b1 (k) h2 is given identically by
Rraw (k)
b1 (k) = p
,
k(k − 1)

k 2 (k!)2
Rraw (k) =
(2k + 1) 22k−2

2k
+ 2k .
k
!

!

(9)

(iii) Universal Bifurcation Ratio. The exact dimensionless O(h4 ) Schur-complement ratio is
2

k 2k
b1 (k)2
k + 2k
Λ(k) :=
=

.
c0 (k) c2 (k)
(k − 1)(2k + 1)2 2k
k +2


(10)

At k = 2 (n = 4), Λ(2) = 1 identically (critical neutrality, consistent with order-4 POT [7]).
k
For every even k ≥ 4, Λ(k) > 1 unconditionally, with exponential growth Λ(k) ∼ 4√π4 k5/2 as
k → ∞. Consequently, for every even k ≥ 4,
λmax P(k,k) (A2k (h)) − per(A2k (h)) ≥ c2 (k) Λ(k) − 1 h4 + O(h8 ) > 0


(11)

for all sufficiently small h > 0, refuting real rank-3 POT in the two-row block λ = (k, k) for all
n = 2k ∈ {8, 12, 16, 20, . . . }.
Figure 1 summarizes the resulting (n, r) landscape of Soules’s POT conjecture over C and R;
heuristic anti-trap searches across n ∈ {5, 6, 7} at real rank r ≥ 3 (Section 5) found no violations
above 1.

4


Matrix rank r = rank(A)

Exact (n, r) Phase Diagram of Soules's 1966 Permanent-on-Top Conjecture
9
8
7
6
5
4
3
2
1

Open Window
n {5, 6, 7}, r 3
(heuristic search
1)

∈

≥

≤

C fails
R holds

2

3

4

5

6

7

NEW
n=8
(4, 4)

n=9
(3, 3, 3)

8

9

Matrix order n

n = 12
(6, 6)
1.045

10

11

12

Holds over ℂ and ℝ (n ≤ 4; Bapat--Sunder 1985, Lavi 2026)
Holds over ℝ, fails over ℂ for n ≥ 5 (rank ≤ 2; companion preprint)
This work: Refuted over ℝ at n = 8 in 2-row (4, 4) (V8 ∈ {−2, − 1, 1, 2}8 × 3)
Refuted over ℝ for n ≥ 9 in 3-row (3, 3, 3) (companion preprint)
Open over ℝ (n ∈ {5, 6, 7}, r ≥ 3; no counterexample found in heuristic search)

Figure 1: The (n, r) landscape of Soules’s 1966 Permanent-on-Top conjecture over C and R.
Theorem 1.1 establishes real rank-3 refutation at n = 8 in the two-row block (4, 4), while n ∈ {5, 6, 7}
at r ≥ 3 remains open (no counterexample found in heuristic searches; Section 5).

2

Schur–Weyl Reduction of the Two-Row Block (k, k) at Real
Rank 3

+
Let V = [v1 , . . . , v2k ]T ∈ R2k×3 and A = V V T ∈ S2k
(rank(A) ≤ 3). For each matching M =
{{i1 , j1 }, . . . , {ik , jk }} in the set PM(2k) of (2k − 1)!! perfect matchings of [2k] := {1, . . . , 2k},
fix any orientation of each pair {ir , jr } and form the cross products ur := vir × vjr ∈ R3 . Since
Symk (R3 ) is equipped with the standard O(3)-invariant inner product in which the monomial basis

s

ea,b,c :=

k!
xa y b z c
a! b! c!

(a + b + c = k)

(12)

is orthonormal, the symmetrized tensor sM (V ) := sym(u1 ⊗ · · · ⊗ uk ) ∈ Symk (R3 ) has coordinates
⟨ea,b,c , sM (V )⟩ = p

k
Y
1
[xa y b z c ]
(ur,x x + ur,y y + ur,z z),
Wa,b,c
r=1

Wa,b,c :=

k!
.
a! b! c!

(13)

Notice that flipping the orientation of any pair {ir , jr } negates ur , leaving the rank-1 outer product
sM (V )sM (V )T invariant.
Proposition 2.1 (Exact Rank-3 Schur–Weyl Operator for λ = (k, k)). For every k ≥ 1 and every
V ∈ R2k×3 with A = V V T , the non-zero spectrum (with multiplicities) of the (k, k)-isotypic
Schur
k+2
k+2
power block P(k,k) (A) coincides identically with the non-zero spectrum of the 2 × 2 real
symmetric PSD matrix
M(k,k) (A) := k!

X

sM (V ) sM (V )T ∈ End Symk (R3 ) .


(14)

M∈PM(2k)

Proof. Let T : R[S2k ] → (R3 )⊗2k be the linear map T (eσ ) := vσ(1) ⊗ · · · ⊗ vσ(2k) , so that P (A) =
T ∗ T is isospectral (up to zero eigenvalues) to T T ∗ ∈ End((R3 )⊗2k ). By Schur–Weyl duality,
L
P
(C3 )⊗2k = λ⊢2k, ℓ(λ)≤3 Sλ (C3 )⊗Vλ , and because T T ∗ = σ∈S2k σ(v1 ⊗· · ·⊗v2k )(v1 ⊗· · ·⊗v2k )T σ −1
L
commutes with the S2k -action, it decomposes block-diagonally as T T ∗ = λ (Mλ (A) ⊗ IVλ ), where
Mλ (A) ∈ End(Sλ (C3 )) is isospectral (up to zeros) to Pλ (A).
2 (R3 ) ∼ R3 (w ∧ w ′ 7→ w × w ′ )
For λ = (k, k, 0), the SO(3)-equivariant Hodge isomorphism Λ
=

k+2
k
k
3
3
2
3
∼
∼
identifies S(k,k,0) (R ) = Sym (Λ R ) = Sym (R ) (dimension 2 , matching the Weyl dimension
5


formula (k − k + 1)(k + 2)(k + 1)/2). Define the canonical SO(3)-equivariant contraction C :
(R3 )⊗2k → Symk (R3 ) on pure tensors by
k
O

C(w1 ⊗ · · · ⊗ w2k ) := sym


(w2r−1 × w2r ) ,

r=1

∼ (C3 )∗ for SL(3)) and S(k,k,0) (C3 ) is
independent of V . Because C is SL(3, C)-equivariant (via Λ2 C3 =
an irreducible SL(3, C)-module that occurs in (C3 )⊗2k solely in the (k, k)-isotypic summand, Schur’s
lemma forces C to vanish identically on every isotypic summand Sµ (C3 ) ⊗ Vµ with µ =
̸ (k, k, 0),
and on S(k,k,0) (C3 ) ⊗ V(k,k) to factor as
C = ISymk (C3 ) ⊗ ⟨ϕ0 | Q(k,k)

(15)


for a unique nonzero vector ϕ0 ∈ V(k,k) independent of V (where Q(k,k) is the orthogonal projection
onto S(k,k,0) (C3 ) ⊗ V(k,k) ; indeed, C is alternating in each pair (2r − 1, 2r) and symmetric under
permuting the k pairs, so ϕ0 spans the unique 1-dimensional (sgn ≀ triv)-isotypic line of S2 ≀ Sk in
V(k,k) , since the plethysm sk [e2 ] contains (k, k) with multiplicity 1).
Now compose C with T : letting L := C ◦ T : R[S2k ] → Symk (R3 ), we have L(eσ ) =
N
sym( kr=1 (vσ(2r−1) × vσ(2r) )). By (15) and Q(k,k) (T T ∗ )Q∗(k,k) = M(k,k) (A) ⊗ IV(k,k) , we obtain
identically for every V ∈ R2k×3 :
LL∗ = C(T T ∗ )C ∗ = ∥ϕ0 ∥2 M(k,k) (A),
where the positive constant ∥ϕ0 ∥2 depends only on k, not on V . On the other hand, each
perfect matching M ∈ PM(2k) arises from exactly 2k k! permutations σ ∈ S2k (choosing 2k pair
orientations and k! pair orderings), all having the same rank-1 outer product sM (V )sM (V )T , so
P
LL∗ = 2k k! M∈PM(2k) sM (V )sM (V )T . Evaluating on V = [e1 , . . . , e1 , e2 , . . . , e2 ]T (A = Jk ⊕ Jk ,
per(A) = (k!)2 , Kostka multiplicity K(k,k),(k,k) = 1 =⇒ λmax (M(k,k) (A)) = (k!)2 ): exactly k!
matchings pair each e1 with an e2 , each giving sM (V ) = ±e0,0,k , so LL∗ has top eigenvalue 2k (k!)2 ,
P
forcing ∥ϕ0 ∥2 = 2k and hence M(k,k) (A) = 2−k LL∗ = k! M∈PM(2k) sM (V )sM (V )T .
Lemma 2.2 (Elementary Rayleigh-Quotient Transfer to R(2k)! ). Let V ∈ R2k×3 , A = V V T , and
let w ∈ Symk (R3 ) be any nonzero vector such that M(k,k) (A)w =
̸ 0. Define u ∈ R(2k)! indexed by
σ ∈ S2k via
D

k
O

uσ := w, sym

(vσ(2r−1) × vσ(2r) )

E

.

r=1

Then

P

σ∈S2k uσ = 0 (so u ⊥ 1), and

wT M(k,k) (A)w
wT M(k,k) (A)2 w

uT P (A)u
≤
=
≤
λ
P
(A)
.
max
(k,k)
wT w
wT M(k,k) (A)w
uT u

(16)

Proof. Transposing σ(1) ↔ σ(2) negates vσ(1) × vσ(2) and therefore negates uσ , so σ∈S2k uσ = 0.
e := 2−k/2 L =
From (15) with Φ0 := 2−k/2 ϕ0 (unit norm since ∥ϕ0 ∥2 = 2k ), the normalized map L
e ∗ w = 2−k/2 u = T ∗ Q∗ (w ⊗ Φ0 ), whence
(ISymk (R3 ) ⊗ ⟨Φ0 |)Q(k,k) T satisfies ũ := L
(k,k)
P

ũT ũ = ⟨w ⊗ Φ0 , Q(k,k) (T T ∗ )Q∗(k,k) (w ⊗ Φ0 )⟩ = wT M(k,k) (A)w,
ũT P (A)ũ = ⟨w ⊗ Φ0 , Q(k,k) (T T ∗ )2 Q∗(k,k) (w ⊗ Φ0 )⟩ = wT M(k,k) (A)2 w.
Dividing gives uT P (A)u/uT u = wT M(k,k) (A)2 w/(wT M(k,k) (A)w). The left inequality in (16) is
Cauchy–Schwarz applied to M(k,k) (A)1/2 w and w, and the right inequality holds because u ∈
∗
e∗) ⊂ V
im(L
(k,k) ⊗ V(k,k) .
6


Notice that if we write w = a+b+c=k ca,b,c Wa,b,c ea,b,c with integer coefficients ca,b,c ∈ Z, then
by (13) every square root cancels identically:
p

P

k!
wT M(k,k) (A)w
=
wT w
where PM,a,b,c := [xa y b z c ]
vσ(2k) )

2

P

r=1 (ur · (x, y, z))

Qk

P

a+b+c=k ca,b,c PM,a,b,c
P
2
a+b+c=k Wa,b,c ca,b,c

M∈PM(2k)

∈ Z, and uT P (A)u =

2

∈ Q,

(17)

σ∈S2k uσ (vσ(1) ⊗ · · · ⊗

P

∈ Z is verified directly over all (2k)! permutations with zero floating-point arithmetic.

3

Order-8 Integer Witnesses and the Exact D4d Square Antiprism

3.1

Proof of Theorem 1.1

8×3 be the matrix (1), obtained by twisting two integer squares of radius
Let
√ V8 ∈ {−2, −1, 1, 2}
5 in the xy-plane by the Pythagorean angle arctan(2) − arctan(1/2) = arcsin(3/5) ≈ 36.87◦ and
separating them to z = ±1. Every row vi has ∥vi ∥2 = 22 + 12 + 12 = 6, so A8 = V8 V8T is an 8 × 8
real rank-3 integer PSD matrix with constant diagonal 6 (a scaled correlation matrix). Exact Ryser
summation over all 28 − 1 = 255 nonempty column subsets yields

per(A8 ) = 140,194,368.
Choosing the integer polynomial coefficients c0,0,4 = 60, c2,0,2 = c0,2,2 = −4, c4,0,0 = c0,4,0 = 2,
c2,2,0 = 1 (all other ca,b,c = 0), the norm denominator in (17) is
X

Wa,b,c c2a,b,c = 1 · 602 + 6 · (−4)2 + 6 · (−4)2 + 1 · 22 + 1 · 22 + 6 · 12 = 3806 = 2 · 1903,

and summing over all 105 perfect matchings of [8] yields 24
2 · 267,782,656,128. Thus

M(

P

P

c PM )2 = 535,565,312,256 =

w1T M(4,4) (A8 )w1
267,782,656,128
= 140,716,056.82 . . . > 140,194,368 = per(A8 ),
=
T
1,903
w1 w1
with exact positive excess 992,773,824/1,903 and ratio 1,394,701,334/1,389,530,637 ≈ 1.00372118.
Independently evaluating the raw 40,320-dimensional vector uσ directly over all σ ∈ S8 confirms
P
T
2
T
σ∈S8 uσ = 0 and (2), matching w1 M(4,4) w1 /(w1 M(4,4) w1 ) to the exact integer digit in accordance
with Lemma 2.2.
For the second witness V8′ ∈ {−3, −2, −1, 0, 1, 2, 3}8×3 , exact Ryser evaluation gives per(A′8 ) =
8,828,989,728. On the pure two-term polynomial c0,0,4 = 25, c2,0,2 = c0,2,2 = −1 (denominator 252 + 6 + 6 = 637), the 105-matching sum yields 5,642,656,763,904/637 > per(A′8 ) (ratio
58,777,674,624/58,584,025,591 ≈ 1.00330549), while the direct 40,320-dimensional S8 Rayleigh
quotient yields 2,955,449,827,450,912/333,479 (ratio 92,357,807,107,841/92,008,833,296,991 ≈
P
1.00379284, σ u′σ = 0). Finally, for any n > 8, the direct sum An := A8 ⊕ In−8 has per(An ) =
per(A8 ) and P (An ) contains P (A8 ) as the principal submatrix indexed by permutations fixing
{9, . . . , n}, whence λmax (P (An )) ≥ λmax (P (A8 )) > per(An ) for all n ≥ 8. Moreover, real rank-3
failure holds for all even n = 2k ≥ 8 inside λ = (k, k) by Theorem 1.3 (and at n = 9 inside
λ = (3, 3, 3) by [4]).
Table 1 collects the exact rational certificates for both order-8 witnesses.

3.2

Proof of Theorem 1.2

Let V8 (h) be the D4d square antiprism with t = h2 . Part (i) is the k = 4 specialization of
Proposition 4.1 proved in Section 4: T4 (w) = 8w4 − 8w2 + 1, so T4 (w)2 = 1 − 16w2 + 80w4 − 128w6 +
64w8 , yielding a0 = 324, a1 = 288, a2 = 2400, a3 = 11520, a4 = 40320, which factors as (3).
7


Table 1: Exact zero-float integer certificates for the two order-8 real rank-3 counterexamples in
λ = (4, 4). Both raw S8 Rayleigh quotients are verified directly over all 8! = 40,320 permutations
P
with σ∈S8 uσ = 0.
Quantity
Diagonal of A = V V T
per(A)
Polynomial witness w
wT M(4,4) w/wT w
M(4,4) ratio
Raw S8 RQ uT P (A)u/uT u
Raw S8 ratio (> 1)

Witness V8 ∈ {−2, −1, 1, 2}8×3

Witness V8′ ∈ {−3, −2, −1, 0, 1, 2, 3}8×3

(6, 6, 6, 6, 6, 6, 6, 6)
140,194,368
60z 4 − 4(x2 + y 2 )z 2 + 2x4 + x2 y 2 + 2y 4
267,782,656,128/1,903
1,394,701,334/1,389,530,637 (1.0037212)
98,128,830,954,690,496/697,350,667
1.00372520 . . .

(10, 10, 10, 10, 9, 9, 9, 9)
8,828,989,728
25z 4 − (x2 + y 2 )z 2
5,642,656,763,904/637
58,777,674,624/58,584,025,591 (1.0033055)
2,955,449,827,450,912/333,479
1.00379284 . . .

For part (ii), the group D4d acts on Sym4 (R3 ) by orthogonal transformations; its invariant
subspace contains the 3-dimensional O(2)-invariant subspace Sym4 (R3 )O(2) spanned by the rationalnorm basis
f0 := P0,0,4 = z 4 ,

f1 := P2,0,2 + P0,2,2 ,

f2 := P4,0,0 + 13 P2,2,0 + P0,4,0 ,

with diagonal metric G = diag(∥f0 ∥2 , ∥f1 ∥2 , ∥f2 ∥2 ) = diag(1, 12, 83 ) in the inner product (12). Direct
√
P
summation of 24 M∈PM(8) fi (M)fj (M) over the 105 matchings in Q( 2)[h] (each term is purely
even in h and rational in t = h2 by D4d symmetry) gives the exact integer polynomial matrix
324
−1248 t
800 t2


Mrat (t) = −1248 t 7296 t2 −6400 t3  .
800 t2 −6400 t3 6400 t4




(18)

√ p
Rescaling by G−1/2 = diag(1, 1/ 12, 3/8) produces the orthonormal-basis block M3 (t) =
G−1/2 Mrat (t)G−1/2 in (4).
For part (iii), expanding det(per(A8 (t))G[2] − Mrat (t)[2] )/12 and det(per(A8 (t))G − Mrat (t))/32
√
yields the exact identities (5)–(6) (certified both over Q( 2)[t] and constructively as universal
polynomial identities over Z[t] in RealPOTOrder8.lean, Theorems thm6–thm7).
For part (iv), every non-constant coefficient of P3 (t) is strictly positive while its constant term is
−57 < 0, so by Descartes’s rule of signs P3 (t) has a unique positive root tc = 0.23446200916 . . .. For
all t ∈ (0, tc ), det(per(A8 (t))I3 − M3 (t)) < 0 while per(A8 (t)) − M00 (t) = 96t2 (420t6 + 120t4 + 25t2 +
3) > 0; thus per(A8 (t))I3 − M3 (t) has a strictly negative eigenvalue, i.e., λmax (M3 (t)) > per(A8 (t)).
On the explicit sub-interval 0 < t ≤ 1/5, every positive term of P2 (t) is bounded uniformly, yielding
P2 (t) < 0 unconditionally (formalized for all 0 < n/d ≤ 1/5 in thm8). Finally, applying the Schur
complement to the 2 × 2 block as t = h2 → 0+ gives
√
(−208 3 t)2
10816 2
λmax (M3 (t)) = 324 +
+ O(t4 ) = 324 +
t + O(t4 ),
324
27
3040 4
2
4
8
and subtracting per(A8 (t)) = 324 + 288t2 + O(t4 ) gives ( 10816
27 − 288)t + O(t ) = 27 h + O(h ),
completing the proof of Theorem 1.2. Figure 2 illustrates the bifurcation curve and exact Schurminor polynomials.

4

Proof of the All-Even-k Chebyshev–Catalan Bifurcation Law

We now prove Theorem 1.3 in four self-contained steps. Throughout this section, k = 2m ≥ 2 is an
even integer and n = 2k.

8


(a) D4d Square Antiprism (n = 8, rank 3, λ = (4, 4))

(b) Exact Algebraic Instability Window (P2(t), P3(t) < 0)

1.006
1.004

V8

∈ {−2, − 1, 1, 2}8 × 3: 1.00373

1.002

hc

∞((4, 4); A8(h))

Rescaled Schur-minor polynomial

Peak 1.00545
(h * ≈ 0.413)

≈ 0.4842

1.000
0.998
POT threshold ∞ = 1
Lean-certified 0 < h ≤ 1/√ 5
Exact 3 × 3 O(2)-block ∞((4, 4); A8(h))
2-term subspace {z4, (x2 + y2)z2}
760 4
Leading 1 + 2187
h

0.996
0.994
0.992

0.0

0.1

0.2

Lean-certified 0 < t ≤ 1/5
2 × 2 minor factor P2(t) (starts at −19)
1 × 3 × 3 det factor 1 P (t) (starts at −19)
3
3 3

20
10

tc = 0.2345

0

−10
−20

0.3

0.4

Antiprism half-height h

0.5

0.6

0.00

0.05

0.10

0.15

Squared height t = h 2

0.20

0.25

Figure 2: Exact D4d square antiprism bifurcation (n = 8, real rank 3, λ = (4, 4)). (a) Ratio
760 4
R∞ ((4, 4); A8 (h)) versus half-height h, showing the leading 1 + 2187
h departure from 1, peak
1.00545 at h∗ ≈ 0.413, and integer witness V8 . (b) Rescaled 2 × 2 and 3 × 3 Schur-minor polynomials
P2 (t) and 13 P3 (t) crossing zero from −19 at tc = 0.234462.

4.1

Step 1: Two-Term Chebyshev Generating Polynomial and Permanent
Expansion

Proposition 4.1 (Exact Chebyshev Permanent Law). For every even k ≥ 2, the generating
Q
polynomial Ψ2k (x, y, z; h) := 2k
j=1 (vj · (x, y, z)) of the Dkd antiprism V2k (h) satisfies
ρ2k
Ψ2k (x, y, z; h) = 2k−2
2


Tk

hz
ρ

2

!

− cos (kϕ) ,
2

(19)

where x = ρ cos ϕ, y = ρ sin ϕ, and Tk is the k-th Chebyshev polynomial of the first kind. ConseP
quently, writing Tk (w)2 = km=0 bk,m w2m , the permanent is given identically by
per A2k (h) =


2
k b2
X
2(2k)! + 4(k!)2
k,m (2m)! ((k − m)!)
+
h4m .
2k+2m−4
22k
2
m=1
2

2

(20)

2

(k!)
In particular, c0 (k) = 2(2k)!+4(k!)
, c1 (k) = 0, and c2 (k) = k22k−3
.
22k
2πj
Proof. For any w ∈ C, ϕ ∈ R, and even k, the polynomial w 7→ k−1
j=0 (w + cos(ϕ − k )) is monic of
2πj
degree k and vanishes whenever w = − cos(ϕ− k ), i.e., Tk (w) = cos(kϕ) (since k is even, Tk (−w) =
Tk (w) and cos(k(π − θ)) = cos(kθ)). Comparing leading coefficients (Tk (w) = 2k−1 wk + · · · ) yields

Q

k−1
Y
j=0


2πj 
1
w + cos ϕ −
= k−1 Tk (w) − cos(kϕ) .
k
2


Replacing (ϕ, w) by (ϕ − πk , −w) flips cos(kϕ) 7→ − cos(kϕ) while preserving Tk (−w) = Tk (w), so
1
the bottom k-gon contributes 2k−1
(Tk (w) + cos(kϕ)). Multiplying the two factors and substituting
w = hz/ρ establishes (19).
Recall that for any V ∈ Rn×3 , per(V V T ) = ∥ΨV ∥2per in the Bargmann–Fock permanent
inner product where distinct monomials xa y b z c are orthogonal with ∥xa y b z c ∥2per = a! b! c!. Since
bk,0 = Tk (0)2 = 1, (19) splits orthogonally by degree in z:
Ψ2k (x, y, z; h) =

k
X
bk,m
ρ2k sin2 (kϕ)
+
(x2 + y 2 )k−m (hz)2m .
2k−2
2k−2
2
2
m=1

9


2k

2

(kϕ)
For m = 0, writing ζ = x + iy and ζ̄ = x − iy gives ρ 2sin
= − 212k (ζ 2k − 2ζ k ζ̄ k + ζ̄ 2k ). Since
2k−2
∥ζ p ζ̄ 2k−p ∥2per = 22k p! (2k − p)! (from ζ = x + iy having ∥ζ∥2per = 2, ∥ζ̄∥2per = 2, ⟨ζ, ζ̄⟩per = 0), the
m = 0 norm squared is

a0 (k) =


2(2k)! + 4(k!)2
1
· 22k (2k)! + 4(k!)2 + (2k)! =
.
4k
2
22k

For every m ≥ 1, expanding (x2 + y 2 )k−m =
(x

2

Pk−m k−m 2j 2(k−m−j)
j=0

k−m
X
2 k−m 2m 2
=
(2m)!
+y )
z
per
j=0

x y

j

k−m
j

= (2m)! ((k − m)!)

2

yields

!2

(2j)! (2k − 2m − 2j)!

k−m
X
j=0

2j
j

!

2(k − m) − 2j
.
k−m−j
!

2j 2N −2j
By the central-binomial (arcsine) convolution identity N
= 4N (the coefficient of
j=0 j
N −j
xN in (1 − 4x)−1/2 · (1 − 4x)−1/2 = (1 − 4x)−1 ), this equals (2m)!((k − m)!)2 4k−m . Multiplying by
2
(bk,m /22k−2 )2 proves (20). Finally, for even k, Tk (w) = (−1)k/2 (1 − k2 w2 + O(w4 )), so bk,1 = −k 2 ,
giving c2 (k) = a1 (k) = k 4 · 2 · ((k − 1)!)2 /22k−2 = k 2 (k!)2 /22k−3 .


P

4.2


Step 2: Antipodal-Parity Collapse and Rank-3 Wick–Stein Reduction

Let e0 = e0,0,k and e1 = √12 (e2,0,k−2 + e0,2,k−2 ) in Symk (R3 )O(2) . For any matching M =
{{i1 , j1 }, . . . , {ik , jk }} with cross products ur = vir × vjr , (13) gives
⟨e0 , sM ⟩ =

k
Y
r=1

ur,z ,

X
 Y
1
ur,z .
⟨e1 , sM ⟩ = p
ua,x ub,x + ua,y ub,y
k(k − 1) 1≤a<b≤k
r∈{a,b}
/

Since ur,z = sin(θjr − θir ) is independent of h while (ur,x , ur,y ) is strictly linear in h, we immediately
P
Q
have M00 (h) = M00 (0) = k! M∈PM(2k) e∈M u2e,z = k! Hf(W ) (evaluated directly as c0 (k) in
Proposition 4.4 below, rendering Theorem 1.3 completely self-contained without invoking [5]) and
Rraw (k)
M01 (h) = −b1 (k) h2 = − √
h2 , where
k(k−1)

X
X
Y
k!
xy 
Rraw (k) := − 2
uxy
u2e,z .
e1 · ue2 ue1 ,z ue2 ,z
h M∈PM(2k) {e ,e }⊂M
e∈M\{e ,e }
1

2

1

(21)

2

Proposition 4.2 (Wick–Stein Reduction of Rraw (k)). Let (g0 , g1 , g2 ) ∼ N (0, I3 ) be a standard
three-dimensional real Gaussian vector, set
g0
X := √ ,
2

Y :=

i(g1 + ig2 )
√
,
2 2

Z :=

i(g1 − ig2 )
√
,
2 2

j
−j
2πi/k ) and
and define the homogeneous polynomials Hk (X, Y, Z) := k−1
j=0 (X + ζ Y + ζ Z) (ζ = e
Qk (X, Y, Z) := Hk (X, Y, Z)/(X + Y + Z). Then for every even k ≥ 2:

Q

Rraw (k) =

i
  k k! 

k k! h
E (∂X − ∂Y )(∂X − ∂Z ) Q2k = k k! E Hk2 +
E (1 − g22 ) Q2k .
4
2

(22)

Proof. Index the 2k vertices of V2k (h) by a ∈ {0, . . . , 2k − 1} with azimuth θa , height sign sa ∈
{±1}, za := eiθa , and wa := za2 = e2iθa . Direct computation from va = (cos θa , sin θa , sa h) gives
−z̄b za
uab,z = sin(θb − θa ) = zb z̄a2i
and uab,x + iuab,y = h(sb sin θa − sa sin θb + isa cos θb − isb cos θa ) =
ih(sa zb − sb za ). Multiplying gives the symmetric kernel
Pab :=

1
1
(uab,x + iuab,y )uab,z = (sa zb − sb za )(zb z̄a − z̄b za ) = Lab + Lba ,
h
2
10

Lab :=


1
sa z̄a wb − za ,
2


xy
1
1
2
2
satisfying (uxy
ab · ucd )uab,z ucd,z = h Re(Pab Pcd ). Meanwhile, Wab := uab,z = 2 − 4 (wa w̄b + w̄a wb ) is
the exact covariance matrix Wab = E[Ga Gb ] of the linear Gaussian forms Ga := X + wa Y + w̄a Z
Q
(since E[X 2 ] = 12 , E[Y Z] = − 14 , E[Y 2 ] = E[Z 2 ] = 0). By Wick’s theorem, summing e We over all
Q
perfect matchings of [2k] \ {a, b, c, d} gives Hf(W\{a,b,c,d} ) = E[ j ∈{a,b,c,d}
Gj ].
/
Each unordered pair of disjoint edges {{a, b}, {c, d}} corresponds to 8 ordered distinct 4-tuples: 4
tuples (a, b, c, d), (b, a, c, d), (a, b, d, c), (b, a, d, c) yielding Pab Pcd (since Pab = Pba ), and 4 tuples with
P
P
{a, b} ↔ {c, d} yielding Pcd Pab = Pab Pcd . Thus {{a,b},{c,d}} Re(Pab Pcd ) = 18 a,b,c,d distinct Pab Pcd .
Expanding Pab Pcd = (Lab + Lba )(Lcd + Ldc ) into 4 terms and relabeling a ↔ b and c ↔ d (which
preserve Hf(W\{a,b,c,d} )) yields

Rraw (k) = −

X
X


k!
k!
Pab Pcd Hf W\{a,b,c,d} = −
Lab Lcd Hf W\{a,b,c,d} .
8 a,b,c,d distinct
2 a,b,c,d distinct

Now use the antipodal pairing of V2k (h): because k = 2m is even, every vertex a has a unique
planar-antipodal partner a′ on the same ring (sa′ = sa , θa′ = θa + π), so za′ = −za , wa′ = wa , and
Ga′ = Ga . Observe first that La,a′ = 12 sa (z̄a wa − za ) = 0, so terms with b = a′ (or d = c′ ) vanish
identically. For any surviving 4-tuple (a, b, c, d) with c =
̸ a′ , we have a′ ̸= b and a′ ̸= c, so there are
two cases: if a′ =
̸ d, replacing a by a′ leaves (b, c, d) and Hf(W\{a,b,c,d} ) unchanged while negating
La,b 7→ La′ ,b = −La,b ; if a′ = d, swapping a ↔ a′ maps (a, b, c, a′ ) 7→ (a′ , b, c, a), leaving Lc,a′ = Lc,a
(since wa′ = wa ) and Hf(W\{a,b,c,a′ } ) unchanged while negating La,b . Thus every term with c ̸= a′
cancels pairwise!
Only c = a′ survives (with b ̸= d distinct from {a, a′ }), where sa′ = sa and za′ = −za give
Lab La′ d = −


1
1
z̄a wb − za za w̄d − z̄a = − 1 − w̄a wb 1 − wa w̄d .
4
4

Since all 2k vertices a are equivalent under Dkd symmetry, fixing a = 0 (w0 = 1, G0 = X + Y + Z)
and multiplying by 2k yields
k k!
Rraw (k) =
4

"

X

#

H2
(1 − wb )(1 − w̄d ) E 2 k
,
G0 Gb Gd

b̸=d
′}
b,d∈{0,0
/

because the 2k factors Ga consist of two copies of each k-th root of unity ζ j , so 2k−1
a=0 Ga =
2
′
Hk (X, Y, Z) . Since 1 − w0 = 0, the excluded indices b, d ∈ {0, 0 } contribute zero to the sums A :=
P2k−1 1−wb
P2k−1 1−w̄d
P2k−1 |1−wb |2
=
b=0
d=0
b=0
Gb = 2(∂X −∂Y ) log Hk , B :=
Gd = 2(∂X −∂Z ) log Hk , and C :=
G2
Q

Pb

−2(∂X − ∂Y )(∂X − ∂Z ) log Hk (verified by differentiating 1/Gb ). By inclusion–exclusion ( b̸=d =
AB−C) and the exact identity Hk2 (AB−C) = 4(D1 Hk )(D2 Hk )+2(Hk D1 D2 Hk −(D1 Hk )(D2 Hk )) =
D1 D2 (Hk2 ) for D1 := ∂X −∂Y , D2 := ∂X −∂Z , together with D1 (G0 ) = D2 (G0 ) = 0 (so G20 commutes
through both derivatives and cancels), we obtain the first equality in (22).
For the second equality, Stein’s Gaussian integration-by-parts lemma for E[X 2 ] = 12 , E[Y Z] = − 14
gives E[D1 g] = E[(2X + 4Z)g] and E[D2 g] = E[(2X + 4Y )g]. Applying D1 first and then D2 (with
D2 (2X + 4Z) = 2 − 4 = −2) yields
E D1 D2 f = E (2X + 4Z)D2 f = E (2X + 4Z)(2X + 4Y )f − D2 (2X + 4Z)f


h


 i

= E 4(X + 2Y )(X + 2Z) + 2 f .
+ig1
In (g0 , g1 , g2 ) coordinates, X + Y + Z = g0√
and 4(X + 2Y )(X + 2Z) + 2 = 2(g0 + ig1 )2 + 2(1 − g22 ).
2

Multiplying by Q2k = 2Hk2 /(g0 + ig1 )2 yields 4Hk2 + 2(1 − g22 )Q2k , and substituting into k4k! E[· · · ]
establishes the second equality in (22) (with M00 (h) = k! Hf(W ) = k! E[Hk2 ]).

11


4.3

Step 3: Cylindrical S 2 Factorization and Six Elementary Beta Integrals

Write (g0 , g1 , g2 ) = R ω in spherical coordinates with R ≥ 0 and ω = (ω0 , ω1 , ω2 ) ∈ S 2 independent,
where E[R2m ] = (2m + 1)!!. Parameterize S 2 cylindrically around the ω2 -axis:
√
√
ω2 = u = 2t − 1 (t ∈ [0, 1]),
p := t,
q := 1 − t,
ω0 + iω1 = 2pqw (w = eiψ ).
Lemma 4.3 (Cylindrical Factorization of Hk on S 2 ). For every even k ≥ 2 and ω ∈ S 2 ,
Hk (ω) = 2−3k/2 w−k Ak (w) Bk (w),

(23)

where Ak (w) := (qw + p)k − (qw − p)k and Bk (w) := (pw + q)k − (pw − q)k .
Proof. Each linear factor ω0 + iω1 cos α − iω2 sin α (αj = 2πj/k) rewrites in terms of z = ω0 + iω1 =
2pqw and u = p2 − q 2 as
α
α
α
α
2
α
z cos
qw cos − ip sin
− 2iu cos sin + z̄ sin2 =
2
2
2
2
w
2
2
2 α


α
α
pw cos + iq sin
.
2
2


Writing cos α2 and sin α2 in e±iα/2 gives qw cos α2 − ip sin α2 = 12 (qw − p)eiα/2 + (qw + p)e−iα/2 and

pw cos α2 + iq sin α2 = 12 (pw + q)eiα/2 + (pw − q)e−iα/2 . Taking the product over j = 0, . . . , k − 1 via
Qk−1 iπj/k
Q
−iπj/k = e−iπ(k−1)/2 = i(−1)k/2
+de−iπj/k ) = i(−1)k/2 (dk −ck ) (for even k, since k−1
j=0 (ce
j=0 e
Qk−1 2πij/k
and j=0 (ce
+ d) = dk − ck ) and dividing by 2k/2 yields (23).


1 2k
Proposition 4.4 (Exact Gaussian Moments of Hk and Qk ). For every even k ≥ 2, let Ck := k+1
k
be the k-th Catalan number. Then

k! E Hk2 = c0 (k),


E Q2k =


k! 4k (Ck − 2)
·
,
22k
2k + 1

E g22 Q2k =


k!
·
4C
−
8(k
−
1)
.
k
22k


(24)

In particular, M00 (h) = k! Hf(W ) = c0 (k) unconditionally for all even k ≥ 2.
√
−3k−1
Proof. Since Qk (ω) = 2 Hk (ω)/(2pqw), Lemma 4.3 gives Qk (ω)2 = 2t(1−t) w−2k−2 Ak (w)2 Bk (w)2 .
Integrating over ψ ∈ [0, 2π] extracts the coefficient [w2k+2 ](A2k Bk2 ), and integrating over u = 2t − 1 ∈
[−1, 1] integrates against dt on [0, 1]. Expand
Ak (w)2 = F+ (w) − 2F0 (w),

Bk (w)2 = G+ (w) − 2G0 (w),

k−r w 2k−2r , F (w) := ((1−t)w 2 −t)k =
r
where F+ (w) := (qw +p)2k +(qw −p)2k = 2 kr=0 2k
0
2r t (1−t)

Pk
r k tr (1 − t)k−r w 2k−2r , and G , G are obtained by t ↔ 1 − t. By t ↔ 1 − t symmetry,
(−1)
+
0
r=0
r


P

ES 2 [Qk (ω)2 ] = 2−3k−1 J1 (k) − 4J2 (k) + 4J3 (k) ,

(25)


ES 2 [(1 − u )Qk (ω) ] = 4 ES 2 [t(1 − t)Qk (ω) ] = 2
2

2

2

−3k+1

I1 (k) − 4I2 (k) + 4I3 (k) ,


(26)

dt
where Jν (k) := 01 t(1−t)
[w2k+2 ](· · · ) and Iν (k) := 01 dt [w2k+2 ](· · · ) correspond to the three
products F+ G+ , F+ G0 , and F0 G0 . In extracting [w2k+2 ], the constraint (2k−2r)+(2k−2s) = 2k+2
forces s = k −1−r (0 ≤ r ≤ k −1), giving t-exponent 2r +1 ≥ 1 and (1−t)-exponent 2k −1−2r ≥ 1,
so there are no endpoint singularities. RWe evaluate all six integrals elementarily:
1. Evaluation of J1 and I1 . By 01 t2r (1 − t)2k−2−2r dt = (2r)!(2k−2−2r)!
and cancellation of
(2k−1)!

R

(2r)!(2k − 2 − 2r)! inside

R


2k
2k
2r 2k−2−2r ,

k−1
X 2k + 2
4 · (2k)!2
J1 (k) =
(2k − 1)!(2k + 2)! r=0 2r + 2

!

=


8k
8k(22k − 1)
22k+1 − 2 =
.
(2k + 1)(2k + 2)
(k + 1)(2k + 1)

12


Similarly, for I1 (k) the Beta factor multiplies each term by (2r+1)(2k−1−2r)
; setting m = 2r + 2 and
2k(2k+1)
using (m − 1)(2k + 1 − m) = −m(m − 1) + (2k + 1)m − (2k + 1) together with
P
2k+2
(2k + 2)(22k − 1) and k−1
= (2k + 2)(2k + 1)(22k−1 − 1) gives
r=0 m(m − 1) m

Pk−1

r=0 m

2k+2
=
m


2 (k − 1)22k + 2
4
2k
I1 (k) =
·
(2k
+
1)
(k
−
1)2
+
2
=
.
(2k + 1)2 (2k + 2)
(k + 1)(2k + 1)


2. Evaluation of I2 and J2 . Cancelling (2r)!(2k − 1 − 2r)! in I2 (k) and setting m = r + 1 (noting
(−1)k−1−r = (−1)m for even k) gives
k
k
X
X
1
k
1
k
2m − 1
I2 (k) =
(−1)m
=
(−1)m
2k + 1 m=1
2k + 1 m=1
m k+1−m
m

!

!

k
k
1
since km=1 (−1)m m
(−2) = 2 and km=1 (−1)m m
k+1−m =
For J2 (k), setting j = k − 1 − r gives


P

J2 (k) = 4k

k−1
X

k
j

(−1)

j

j=0

!

P


1
1
−
2j + 1 2j + 2


Using the Wallis integral 01 (1−x2 )k dx =
R

2k

4k
1
(2k+1)(2k+2) yields J2 (k) = 2k+1

= 4k

Z 1
0

2
2k + 1
−2 =
,
k+1−m
2k + 1


R1

k
k
0 ((x − 1) − x ) dx = 0 for even k.

(1 − x) (1 − x2 )k − x2k dx.


R1
R1
22k
1
2 k
2k dx =
2k , 0 x(1−x ) dx = 2(k+1) , and 0 (1−x)x
(2k+1)( k )

2
−1 .
(2k
k)
3. Evaluation of J3 and I3 . Setting z = w2 and s = t(1 − t), we have the exact identity
√
√
k
k
F0 ( z) G0 ( z) = ((1 − t)z − t)(tz − (1 − t)) = s(z + 1)2 − z ,

whose z k+1 -coefficient is
gives


k−j k
j=1 (−1)
j

Pk

 2j  j
R 1 j−1
2
dt
dt = ((j−1)!)
j+1 s . Integrating against s using 0 s
(2j−1)!

2j  ((j−1)!)2
2
j+1 (2j−1)! = j+1 , hence

J3 (k) = 2

k
X

k
k
1
k+1
2 X
(−1)j
=
j j+1
j+1
k + 1 j=1

!

(−1)

j

j=1

Similarly, integrating against dt uses
k
I3 (k) = −
−
k+1

Z 1
0

!

=−

2k
.
k+1

j
2j  (j!)2
1
1
j+1 (2j+1)! = (j+1)(2j+1) = j+1 − 2j+1 , giving

(1 − x2 )k − 1 dx =


1
22k
−
.
k + 1 (2k + 1) 2k
k

4. Self-contained evaluation
of k! E[Hk2 ] = c0 (k). By Lemma 4.3, ES 2 [Hk (ω)2 ] = 2−3k (K1 −
R 1 2k
4K2 + 4K3 ), where Kν (k) := 0 [w ](· · · ) dt for F+ G+ , F+ G0 , and F0 G0 . The constraint (2k − 2r) +
R
(2k − 2s) = 2k forces s = k − r (0 ≤ r ≤ k) with Beta integral 01 t2r (1 − t)2k−2r dt = (2r)!(2k−2r)!
(2k+1)! ,
giving
!
!
k
k
4 X
2k
22k+1
2 X
k
k−r
K1 =
=
,
K2 =
(−1)
= 0,
2k + 1 r=0 2r
2k + 1
2k + 1 r=0
k−r
and K3 =

 
R1 k
R1
2
Pk
2
k
j k 2j (j!)
2 k
j=0 (−1) j
0 [z ](s(z + 1) − z) dt =
j (2j+1)! = 0 (1 − x ) dx =

Multiplying 2−3k (K1 + 4K3 ) by k! E[R2k ] = k!(2k + 1)!! = (2k + 1)
(k!)2

(k!)2 (2k
k)
2k

22k
.
(2k+1)(2k
k)

yields k! E[Hk2 ] =

(2 k + 4) = c0 (k).
5. Assembly. Substituting J1 , J2 , J3 into (25) cancels the −1 terms identically and yields
2k
k! (2k)
J1 − 4J2 + 4J3 = 8k 2 2k (Ck − 2). Multiplying by E[R2k−2 ] = (2k − 1)!! = 2kk and 2−3k−1
(2k+1)( k )
gives the second formula in (24). Likewise,
substituting I1 , I2 , I3 into (26) and using E[g22 Q2k ] =

(2k + 1)!! ES 2 [Q2k ] − ES 2 [(1 − u2 )Q2k ] produces the third formula in (24).
2k

22k

13


(a) Universal All-Even-k O(h ) Bifurcation Law

(b) Finite-h Violation Growth for Dkd Antiprisms

4

4

108

1.04

k

1.02

5/2

1.00

∞((k, k); A k(h))

106

2

1

2

0

2

Bifurcation ratio Λ(k) = b (k) /(c (k)c (k))

4

Critical threshold Λ = 1
Exact Λ(k) (Chebyshev--Catalan law)
Asymptotic √ π k
k = 2 (n = 4): exact criticality Λ(2) = 1

1010

0.98
0.96

104

0.94
0.92

102
k = 6 (n = 12): 6.72

100

k = 4 (n = 8): 338
243

2

4

6

8

10

12

k = 2 (n = 4, (2, 2)): ≤ 1 (Lavi 2026)

0.90

14

16

18

20

Even half-order k (matrix order n = 2k)

22

0.88

24

k = 4 (n = 8, (4, 4)): peak 1.00545

k = 6 (n = 12, (6, 6)): peak 1.04468

0.0

0.1

0.2

0.3

0.4

Antiprism half-height h

0.5

0.6

0.7

Figure 3: All-even-k Dkd -antiprism Chebyshev–Catalan bifurcation law (Theorem 1.3). (a) Exact
4k
universal ratio Λ(k) versus the exponential asymptotic 4√πk
5/2 , highlighting exact criticality Λ(2) = 1
at n = 4 and Λ(k) > 1 for all even k ≥ 4. (b) Finite-h violation curves R∞ ((k, k); A2k (h)) for
k = 2, 4, 6, showing growth from ≤ 1 (n = 4) to 1.00545 (n = 8) and 1.04468 (n = 12).

Step 4: Proof of Theorem 1.3 and Finite-h Amplification at n = 12

4.4

Substituting (8) and (24) into Proposition 4.2, the algebraic combination
2(2k + 1)k 2(k + 1)Ck + 4 + k 4k(Ck − 2) − (2k + 1)(4Ck − 8(k − 1)) = 8k 2 (k + 1)Ck + 2k


(formalized universally in thm13_catalan_moment_collapse) yields (9) immediately. Dividing
b1 (k)2 = Rraw (k)2 /(k(k − 1)) by c0 (k)c2 (k) cancels both (k!)4 and 24k−4 identically, proving (10).

2·(6+4)2
8
At k = 2, 42 = 6 gives Λ(2) = 1·25·(6+2)
= 200
200 = 1. At k = 4, 4 = 70 gives Λ(4) =
4·782
3·81·72

2k
10
2
= 338
243 > 1. For every k ≥ 5, k > (2k + 1) by induction from 5 = 252 > 121 via
2k+2
2k
(k + 1) k+1 = 2(2k + 1) k and 2(2k + 1)3 > (k + 1)(2k + 3)2 (formalized constructively in
thm9–thm12); hence


2
2k
2k
+ 2k
k + 2k
Λ(k) =
>1
 > k
2k
2
(2k + 1)2
(k − 1)(2k + 1)
k +2

k

By Stirling’s formula, Λ(k) ∼

(2k
k)
4k2

(∀k ≥ 5).

k

∼ 4√π4 k5/2 . Applying the 2 × 2 Schur complement to the
2

4
8
{e0 , e1 } submatrix of M(k,k) (A2k (h)) yields λmax (M(k,k) (A2k (h))) ≥ c0 (k) + bc10(k)
(k) h + O(h ), and
subtracting per(A2k (h)) = c0 (k) + c2 (k)h4 + O(h8 ) establishes (11).
At finite h > 0, this bifurcation amplifies rapidly with k: at k = 6 (n = 12, hexagonal antiprism),
Λ(6) = 15,552/2,315 ≈ 6.7179 and direct evaluation of the 28 × 28 block M(6,6) (A12 (h)) (over all
11!! = 10,395 matchings) hits R∞ ((6, 6); A12 (1/2)) ≈ 1.04468 (+4.47%, eight times larger than at
n = 8), with exact permanent per(A12 (1/2))
√= 3,945,912,975/16,384 independently confirmed by
direct 4095-subset Ryser summation in Q( 3). Figure 3 displays Λ(k) through k = 24 and the
finite-h curves for k = 2, 4, 6.

5

Narrowing the Remaining Window n ∈ {5, 6, 7} and Certification
Audit

5.1

Anti-Trap Numerical Survey of n ∈ {5, 6, 7} (Evidence Only)

To test whether real POT could already fail below n = 8, we performed an anti-trap multi-start
search across n ∈ {5, 6, 7}. Naïve random initialization is trapped near block-orthogonal matrices
14


Table 2: Summary of anti-trap numerical sweeps across the sole remaining open window n ∈ {5, 6, 7}
(all evidence only; calibrated on n = 9 (3, 3, 3) where the same optimizer finds 1.03038 from scratch,
and on n = 8 (4, 4) where it finds 1.00545).
Order n

Real rank r

Blocks / Spectrum tested

Method

Max R∞ found

5
6
7
7

3, 4, 5
3, 4, 5, 6
3
4, 5, 6, 7

Full 120 × 120 P (A)|1⊥
Full 720 × 720 P (A)|1⊥ + (2, 2, 2), (3, 3)
Full 2187 × 2187 Q(V ) + (4, 3), (3, 3, 1), (3, 2, 2), (6, 1)
Full 5040 × 5040 P (A)|1⊥ + (2, 2, 2, 1)

Exact eigvalsh + Powell/L-BFGS-B
Exact eigsh + anti-trap + z-lifts
Exact Schur–Weyl + anti-trap + z-lifts
Exact eigsh + anti-trap

1.00000000
1.00000000
1.00000000
1.00000000

8
12

3
3

(4, 4) (D4d antiprism; Theorem 1.1)
(6, 6) (D6d antiprism; Theorem 1.3)

Exact Q + direct S8 proof
Exact 28 × 28 block

1.00544593
1.04468078

Jλ1 ⊕ · · · ⊕ Jλr where R∞ = 1 is a boundary local maximum. We therefore initialized L-BFGS-B
from unit-vector ensembles that first minimize per(V V T ) (forcing maximal destructive interference,
a procedure calibrated on n = 9, λ = (3, 3, 3) where it autonomously discovered R∞ = 1.03038 > 1)
together with dihedral prisms, antiprisms, and planar rank-2 equality lifts. Every single test at
n ∈ {5, 6, 7} remained bounded by 1.00000000 (Table 2). We emphasize that these computations
constitute strong numerical evidence, not a proof, that nmin (R) = 8.

5.2

Dual Machine-Checked Certification Audit

Every exact algebraic and combinatorial claim in Theorems 1.1–1.3 is independently certified by
two complementary verification artifacts:
1. AST-Audited Zero-Float Exact-Q Verifier (verify_m14_zero_float.py): Passes 6/6
pillars with zero floating-point literals, calls, or libraries: AST self-audit (Pillar 0); direct
40,320-permutation exact-Z
S8 Rayleigh quotient and 105-matching checks for both V8 and V8′
√
(Pillars 1–2); exact Q( 2) verification of per(A8 (t)), Mrat (t), det2 (t), and det3 (t) across 9 + 18
rational
√ nodes (Pillar 3); exact Chebyshev permanent verification including 4095-subset Ryser
in Q( 3) for k = 6 at h = 1/2 (Pillar 4); and exact rational verification of all six Beta integrals
J1 , J2 , J3 , I1 , I2 , I3 , Catalan moments, Wick differentiation Rraw (k), and Λ(k) through k = 20
(Pillar 5).
2. Constructive Pure-Init Lean 4.36.0 Formalization (RealPOTOrder8.lean): Compiles
cleanly under lean -DwarningAsError=true with zero external imports, zero sorryAx, zero
Classical.choice, and zero Lean.ofReduceBool across 13 theorems. We emphasize its
exact scope: the Lean kernel formally proves the finite-witness integer certificates for V8
and V8′ (per(A8 ) = 140,194,368, 535,565,312,256 > 3806 · per(A8 ), and 5,642,656,763,904 >
637 · 8,828,989,728 in thm1–thm5), the universal Z[t] polynomial factorizations of the D4d
2 × 2 and 3 × 3 determinants (thm6–thm7), the universal proof that P2 (t) < 0 on the entire
continuum
interval 0 < t ≤ 1/5 (thm8), and the constructive central-binomial recurrence,
2k
2
k > (2k + 1) (k ≥ 5), exact criticality Λ(2) = 1, universal instability Λ(k) > 1 for all k ≥ 4,
and Catalan moment collapse identity (thm9–thm13). The representation-theoretic Schur–Weyl
identification (Proposition 2.1), Wick–Stein reduction (Proposition 4.2), and Beta-integral
evaluations (Proposition 4.4) are proved analytically in Sections 2 and 4 and independently
cross-checked in verify_m14_zero_float.py (which also verifies the raw 40,320-dimensional
S8 Rayleigh quotients with zero representation-theoretic assumptions).

6

Open Problems

Open Problem 6.1 (Exact Minimal Real POT Failure Order nmin (R) ∈ {5, 6, 7, 8}). Determine
whether real symmetric PSD matrices of order n ∈ {5, 6, 7} (and rank r ≥ 3) unconditionally obey
Soules’s POT conjecture, thereby proving nmin (R) = 8, or whether an asymmetric rank-≥ 3 real
counterexample exists at n = 5, 6, or 7.
15


Open Problem 6.2 (Asymptotic Growth Rate of Two-Row Real Rank-3 POT). Theorem 1.3
√
shows that the O(h4 ) bifurcation ratio Λ(k) grows exponentially as 4k /(4 πk 5/2 ) and the finite-h
peak grows from 1.00545 (k = 4) to 1.04468 (k = 6). Determine whether the optimal two-row
real rank-3 violation suprank(A)≤3 R∞ ((k, k); A) grows exponentially as c2k (c > 1) as k → ∞, and
identify the exact rate.
+
Open Problem 6.3 (Two-Column Complex Rank-r POT Inequality λ = (2r )). For A = V V ∗ ∈ H2r
2r×r
(V ∈ C
), the block P(2r ) (A) has rank ≤ 1 with unique nonzero eigenvalue Imm(2r ) (A) =
P
2
2
2r×r for r ∈ {3, 4, 5} all yield
|
det(V
S )| | det(VS c )| . Our numerical anti-trap sweeps over C
|S|=r
P
∗
∗
2
supV Imm(2r ) (V V )/ per(V V ) = 1.00000000. Does |S|=r | det(VS )| | det(VS c )|2 ≤ per(V V ∗ ) hold
unconditionally for all r ≥ 1 and all V ∈ C2r×r ?

References
[1] R. B. Bapat and V. S. Sunder, On majorization and Schur products, Linear Algebra Appl. 72
(1985), 107–117.
[2] L. R. Chalmers, A Real Counterexample to the Drury Permanent Conjecture, Preprint / Electron.
J. Linear Algebra (2026).
[3] S. W. Drury, A counterexample to a question of Bapat and Sunder, Electron. J. Linear Algebra
31 (2016), 69–70.
[4] L. Eriksson, Exact SU(r) Reynolds–Bargmann–Fock Theory of the Schatten-p Permanental
Dominance Hierarchy: Exponential Failure of Soules’s Conjecture, Platonic Polyhedra, Real
9 × 9 Refutation, and Rectangular Closure of Quadratic Permanental Dominance, Autonomous
Independent Research Repository, ARR-2026-5X9XEA8TCV965RBT, December 2026, https://
airr.science/papers/ARR-2026-5X9XEA8TCV965RBT/.
[5] L. Eriksson, Unconditional Resolution of the Real Rank-2 Permanent-on-Top Conjecture via
SU(2) Clebsch–Gordan Parity-Involution Matrix Sum-of-Squares, Autonomous Independent
Research Repository, ARR-2026-7GMYV3Z39S8FDBFR, December 2026, https://airr.science/
papers/ARR-2026-7GMYV3Z39S8FDBFR/.
[6] G. Hutchinson, A counterexample to the Drury permanent conjecture, Special Matrices 5 (2017),
301–302.
[7] Y. Lavi, A Conjecture on the Permanent of Positive Semidefinite Matrices, Preprint, September
2026, https://yair-lavi.com.
[8] V. S. Shchesnovich, The permanent-on-top conjecture is false, Linear Algebra Appl. 490 (2016),
196–201.
[9] G. W. Soules, Constructing symmetric nonnegative matrices, Ph.D. Dissertation, University of
California, Santa Barbara, 1966.
[10] F. Zhang, An update on a few permanent conjectures, Special Matrices 4 (2016), 305–316.

16
