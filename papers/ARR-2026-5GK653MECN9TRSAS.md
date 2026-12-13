# Unconditional All-m Stepped Dual Hahn Law, Universal Ghost-Mode Annihilation Beyond Four Rows, and Exact-Q Resolution of Lieb's Permanental Dominance Conjecture Through Order 17 and Three-Row Order 23

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/](https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/ARR-2026-5GK653MECN9TRSAS-v1.pdf](https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/ARR-2026-5GK653MECN9TRSAS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5GK653MECN9TRSAS` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Lieb permanental dominance conjecture, Dual Hahn polynomials, Stepped Multi-Branch Dual Hahn Law, Ghost-Mode annihilation, Howe duality, Fischer inner product, symmetric group immanants, exact rational certificates, order 17 resolution, three-row rectangles, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265gk653mecn9trsas.v1](https://n2t.net/ark:/77985/a1arr20265gk653mecn9trsas.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-m Stepped Dual Hahn Law, Universal Ghost-Mode Annihilation Beyond Four Rows, and Exact-Q Resolution of Lieb's Permanental Dominance Conjecture Through Order 17 and Three-Row Order 23. AIRR.SCIENCE, ARR-2026-5GK653MECN9TRSAS (v1). https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/

```bibtex
@article{arr_2026_5gk653mecn9trsas,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-m Stepped Dual Hahn Law, Universal Ghost-Mode Annihilation Beyond Four Rows, and Exact-Q Resolution of Lieb's Permanental Dominance Conjecture Through Order 17 and Three-Row Order 23}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5GK653MECN9TRSAS (v1)},
  url     = {https://airr.science/papers/ARR-2026-5GK653MECN9TRSAS/},
}
```

## Abstract

Lieb's 1966 permanental dominance conjecture asserts that dbar_lambda(A) <= per(A) for every n x n Hermitian positive semidefinite matrix A and every partition lambda of n. We establish four unconditional, self-contained advances resolving an open all-m structural conjecture and two finite-order frontiers. First (Theorem 1.1), we prove for every m >= 3, b >= c >= 0, r >= 1, and every Pieri branch lambda_{j,s} = (b+r-j-s, b^{m-3}, c+j, s) of (b^{m-2}, c) x (r) the exact stepped multi-branch Dual Hahn t-swap eigenvalue law conjectured for m >= 4 in prior work. The proof combines a rigorous Schur-Weyl/Howe (GL_2, GL_m) Fischer realization (using column-swap elimination and Cramer's rule on exterior powers), an exact Fischer dimensional collapse <A^u B^v, A^{u'} B^{v'}>_Fischer = delta_{u,u'} delta_{v,v'} u! v! (m-3)^{(u+v)} reducing every m >= 4 identically to m = 3 with shifted exponent N = a_0 + m - 3, and a term-by-term Pascal finite-difference shift Delta_{a_0} F_t = (b-t+1) F_{t-1} = Delta_{a_0} R_t anchored at the m = 3 diagonal a_0 = N. Second (Theorem 1.2), we prove Universal All-m Ghost-Mode Annihilation: for every m >= 3 and every non-rectangular equal-middle partition (a, b^{m-2}, c) (b > c >= 1, k = b - c, d = a + c - 2b) with d >= m - 3 (all k >= 1) or d = m - 4 (k >= 2 or b odd), a single explicit nonnegative t-swap combination annihilates all s >= 1 ghost modes and cascades unconditionally to per(A). At m = 4 (m - 4 = 0), this proves the entire four-row diagonal a + c = 2b (b > c >= 1) except the single-step even-b boundary (b+1, b, b, b-1), where we derive the exact closed-form evaluation R_{b-1}^{(m)}(b-1; b, b+m-4) = (b+m-3)((m-3)b - 2(m-2))/(b(m-1)(m-2)) for all even b >= 2, proving a sharp single-block infeasibility threshold at b >= 10 (m = 4) and b >= 8 (m = 5, 6). Third (Theorem 1.3), we exhibit a pure, zero-slack exact rational identity per(A) - dbar_{(6,6,6)}(A) = sum_{k=1}^{384} y_k G_k(A) (y_k in Q_{>0}) over elementary t-swap generators (t <= 5) across all 385 irreps of S_18, resolving the first open even three-row rectangle and all three-row partitions through n <= 23. Fourth (Theorem 1.4), combining 70 itemized analytic partitions (proved solely from published classical theorems and this manuscript) plus trivial (17) with 226 self-contained, zero-slack pure exact-Q elementary t-swap identities (zero n <= 16 induction), we resolve all p(17) = 297 partitions of order 17. All universal algebraic and cascade theorems are formalized in 21 constructive Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 ofReduceBool), and all finite-order certificates are audited by a standalone AST-verified zero-float exact-Q verifier deposited alongside this manuscript.

## Full Text

Unconditional All-m Stepped Dual Hahn Law,
Universal Ghost-Mode Annihilation Beyond Four
Rows, and Exact-Q Resolution of Lieb’s Permanental
Dominance Conjecture Through Order 17 and
Three-Row Order 23
Lluís Eriksson
December 2026

Abstract
Lieb’s 1966 permanental dominance conjecture asserts that d¯λ (A) ≤ per(A) for every
n ×P
n Hermitian Q
positive semidefinite matrix A and every partition λ ⊢ n, where d¯λ (A) =
n
−1
λ
fλ
σ∈Sn χ (σ)
i=1 Ai,σ(i) is the normalized Sn -immanant. We establish four unconditional
advances that resolve both an open all-m structural conjecture and two finite-order frontiers:
1. Unconditional All-m Stepped Dual Hahn Law (Theorem 1.1). We prove for every
m ≥ 3, b ≥ c ≥ 0, r ≥ 1, and every Pieri branch λj,s = (b + r − j − s, bm−3 , c + j, s)
of (bm−2 , c) ⊠ (r) the exact t-swap eigenvalue expansion conjectured for m ≥ 4 in prior
′
′
work. The proof combines a Fischer dimensional-collapse identity ⟨Au B v , Au B v ⟩Fischer =
δu,u′ δv,v′ u! v! (m − 3)(u+v) (collapsing every m ≥ 4 identically to m = 3 with shifted
exponent N = a0 + m − 3) with a term-by-term Pascal finite-difference shift ∆a0 Ft =
(b − t + 1)Ft−1 = ∆a0 Rt anchored at the m = 3 diagonal a0 = N .
2. Universal All-m Ghost-Mode Annihilation and Sharp Phase Transition (Theorem 1.2). Using Theorem 1.1 and Dual Hahn orthogonality, we prove that for every m ≥ 3
and every non-rectangular equal-middle partition λ = (a, bm−2 , c) (b > c ≥ 1, k = b − c,
d = a+c−2b) satisfying either d ≥ m−3 (all k ≥ 1) or d = m−4 with k ≥ 2 or b odd, a single
explicit nonnegative t-swap combination annihilates all s ≥ 1 ghost modes and cascades unconditionally to per(A). In particular, at m = 4 (m−4 = 0), this proves the entire four-row
diagonal a+c = 2b (b > c ≥ 1) except the single-step even-b boundary (b+1, b, b, b−1), where
(m)
we derive the exact closed-form formula Rb−1 (b − 1; b, b + m − 4) = (b+m−3)((m−3)b−2(m−2))
b(m−1)(m−2)
for all even b ≥ 2, proving a sharp single-block infeasibility threshold at b ≥ 10 for m = 4
and b ≥ 8 for m ∈ {5, 6}.
3. Pure Exact-Q Identity for (6, 6, 6) at n = 18 and Three-Row Frontier Through n ≤
23 (Theorem 1.3). We exhibit a pure, zero-slack exact group-algebra identity per(A) −
P384
d¯(6,6,6) (A) = k=1 yk Gk (A) (yk ∈ Q>0 ) over elementary t-swap generators, resolving the
first open even three-row rectangle and pushing the unconditional resolution of all three-row
partitions through n ≤ 23.
4. Complete Unconditional Resolution of Order n = 17 (Theorem 1.4). Combining
our all-n analytic theorems (70 partitions plus trivial) with 226 self-contained, zero-slack
pure exact-Q elementary t-swap identities (using zero n ≤ 16 induction), we prove Lieb’s
conjecture for all p(17) = 297 partitions of 17.
The algebraic core of Theorems 1.1 and 1.2 is formalized in 21 universal constructive Initonly Lean 4.36.0 theorems (LiebAllMStepped.lean, zero sorryAx, zero Classical.choice,
zero ofReduceBool), and every finite-order certificate (385 irreps of S18 and all 297 partitions of S17 ) is independently audited by a standalone AST-verified zero-float exact-Q verifier
(verify_zero_float.py).

1


1

Introduction

For an n × n Hermitian positive semidefinite (PSD) matrix A ∈ PSDn and an irreducible character
χλ of the symmetric group Sn indexed by a partition λ ⊢ n of degree fλ = χλ (1), Schur [15]
P
Q
introduced the immanant dλ (A) = σ∈Sn χλ (σ) ni=1 Ai,σ(i) and proved that det(A) ≤ d¯λ (A) for
the normalized immanant d¯λ (A) := fλ−1 dλ (A). Half a century later, Lieb [9] conjectured the dual
upper bound:
d¯λ (A) ≤ per(A)
∀ A ∈ PSDn , ∀ λ ⊢ n.
(1)
Classical all-n resolutions cover two-row and two-column partitions [9], hooks [5], and rich classes
obtained via Ψ-functions and partition node diagrams [11, 16, 12, 13, 14]. On the fixed-order frontier, complete unconditional resolutions progressed through n ≤ 13 via Pate’s tensor methods [14],
n ≤ 15 in [8], and n ≤ 16 via exact-Q t-swap cones and rectangular Dual Hahn orthogonality
in [4]. Most recently, [3] introduced stepped multi-branch t-swap operators on (b, c) ⊠ (r), proved
the stepped Dual Hahn eigenvalue formula unconditionally for m = 3, and via Ghost-Mode Total
Annihilation resolved (1) for every non-rectangular three-row partition for all n ≥ 1—leaving even
three-row rectangles (2k, 2k, 2k) (k ≥ 3, n = 6k ≥ 18) as the sole remaining obstruction among all
three-row shapes, while leaving the m ≥ 4, k ≥ 2 stepped multi-branch Dual Hahn law open as
Conjecture 3.5 of [3].
This paper resolves that open all-m conjecture, establishes its universal multi-row cascade
(including an exact closed-form single-block phase transition at m ≥ 4), resolves the first open
even three-row rectangle (6, 6, 6) at n = 18, and advances the full unconditional order frontier
to n ≤ 17. To make this manuscript completely self-contained without logical dependence on
unrefereed preprints, Appendix A supplies full proofs of the rectangular Dual Hahn eigenvalue
law, the k-box top-branch and six-term one-box Mackey identities for the m = 3 stepped anchor,
and the rectangular contraction cascade, while Appendix B itemizes all 70 analytically resolved
partitions of n = 17 alongside the archival verification artifacts deposited with this manuscript.

1.1

Statement of Main Results

d−1
(d) =
Throughout, (x)d = d−1
i=0 (x + i) denotes the
i=0 (x − i) denotes the falling factorial and x
rising factorial (Pochhammer symbol). For integers m ≥ 2, b ≥ 1, r ≥ 1, 0 ≤ s, t ≤ min(b, r),
define the normalized Dual Hahn hypergeometric polynomial [7]

Q

Q

−t, −s, s − b − r − m + 1
;1
−b, −r

(m)
Rt (s; b, r) := 3 F2

min(s,t)

=

X
d=0

!

(2)

(−t)(d) (−s)(d) (s − b − r − m + 1)(d)
.
(−b)(d) (−r)(d) d!

For m ≥ 3, b ≥ c ≥ 0 (step k := b − c), and r ≥ 1, let L := (m − 2)b + c, let e(bm−2 ,c) ∈ C[SL ] and
m−2 ,c)
e(r) ∈ C[Sr ] be the central primitive idempotents of the irreps V (b
and V (r) , and let St be
the averaged t-swap operator exchanging t indices between [L] and [L + 1, L + r] (Section 2). By
m−2 ,c)
S
Pieri’s rule, IndSL+r
(V (b
⊠ V (r) ) is multiplicity-free with irreducible constituents
L ×Sr
λj,s = b + r − j − s, bm−3 , c + j, s ,


(m)

Let µt

0 ≤ j ≤ min(k, r),

0 ≤ s ≤ min(c, r − j).
(m)

(j, s) denote the eigenvalue of e(bm−2 ,c) e(r) St on the unique copy of V λj,s , and αt

:=


(m)
µt (0, 0) = bt / Lt the top-branch eigenvalue.

Theorem 1.1 (Unconditional All-m Stepped Multi-Branch Dual Hahn Law). For every m ≥ 3,
b ≥ c ≥ 0 (k = b − c), r ≥ 1, 0 ≤ j ≤ min(k, r), 0 ≤ s ≤ min(c, r − j), and 0 ≤ t ≤ min(b, r),
(m)

µt

(j, s)

(m)

αt

j  k−j+p+m−3 b−j 
(m+p)
p
t−p
p p
(−1)
Rt−p (s; b − j, r − p).
b r 
p=0
t p

min(j,t)
(m)
= Rstep (t; b, c, r; j, s) :=

X

2

(3)


Theorem 1.1 resolves Conjecture 3.5 of [3] unconditionally for all m ≥ 3 and k ≥ 1. Its
proof (Section 3) is concise: in the Howe (GL2 , GLm ) harmonic realization, all m − 3 auxiliary
coordinates collapse into a single shifted exponent N = a0 + m − 3 via bivariate Pochhammer Chu–
Vandermonde, after which both sides satisfy the exact finite-difference recurrence ∆a0 Gt (a0 , N ) =
(b − t + 1)Gt−1 (a0 , N ) and agree at the m = 3 diagonal a0 = N .
Theorem 1.2 (Universal All-m Ghost-Mode Annihilation and Sharp Phase Transition). Let m ≥ 3
and λ = (a, bm−2 , c) with a ≥ b > c ≥ 1, step k = b − c ≥ 1, and diagonal offset d := a + c − 2b.
(m)

(a) Ghost-mode annihilation identity. Set r := a and let πt
(m)

Hahn orthogonality measure. With weights ut
linear combination g (m) (j, s) :=

(m)

:= πt

:= bt

 r

(m)

1 − Rt

t /

t+m−2
be the Dual
t

(b; b, r) (1 ≤ t ≤ b), the


(m) (m)
t=1 ut Rstep (t; b, c, r; j, s) satisfies:

Pb

g (m) (j, s) = 0

∀ (j, s) ̸= (k, c) with s ≥ 1,
r−b+m−1
(m)
g (m) (k, c) = −
∥Rb ∥2π(m) < 0,
r−c+m−1
g (m) (j, 0) > 0
∀ 0 ≤ j ≤ k.

(4)
(5)
(6)

(b) Unconditional all-m, all-n Lieb cascade. Whenever either (i) d ≥ m − 3 (all k ≥ 1), or
(m)
(ii) d = m−4 with k ≥ 2, or (iii) d = m−4 with k = 1 and b odd, we have ut ≥ 0 for all 1 ≤
t ≤ b. Consequently d¯λ (A) is bounded above by an explicit convex combination of the strictly
non-rectangular (m − 1)-row equal-middle immanants d¯λj,0 (A) (λj,0 = (b + a − j, bm−3 , c + j),
each having (m − 1)-row invariant dm−1 = b + d ≥ (m − 1) − 2), which cascade unconditionally
down to two-row immanants and hence satisfy d¯λ (A) ≤ per(A) for all A ∈ PSDn .
(c) Specialization to m = 4 and sharp single-block phase transition at (k = 1, b even, d =
m − 4). At m = 4 (m − 4 = 0), every equal-middle four-row partition (a, b, b, c) with b > c ≥ 1
and a + c ≥ 2b satisfies (1) unconditionally for all n ≥ 1, with the sole exception of the singlestep even-b boundary (b + 1, b, b, b − 1) (k = 1, b = 2ℓ). For (k = 1, b even, d = m − 4) at any
m ≥ 4, the single-block rectangular evaluation at t = s = b − 1 satisfies the exact closed-form
identity

(b + m − 3) (m − 3)b − 2(m − 2)
(m)
Rb−1 (b − 1; b, b + m − 4) =
.
(7)
b(m − 1)(m − 2)
(4)

In particular, Rb−1 (b − 1; b, b) − 1 = (b2 − 9b − 4)/(6b) > 0 for every even b ≥ 10 (with
(4)

(5)

R9 (9; 10, 10) = 11/10), Rb−1 (b − 1; b, b + 1) − 1 = (b2 − 7b − 6)/(6b) > 0 for every even
(6)

b ≥ 8, and Rb−1 (b − 1; b, b + 2) − 1 = (3b2 − 19b − 24)/(20b) > 0 for every even b ≥ 8, growing
linearly in b for every fixed m ≥ 4. Hence the single rectangular block (bm−1 ) ⊠ (b + m − 4)
is strictly infeasible beyond these sharp thresholds (while feasible for even b ≤ 8 at m = 4 and
even b ≤ 6 at m = 5, 6); this obstructs the single-block certificate rather than Lieb’s conjecture
itself.
Theorem 1.3 (Pure Exact-Q Identity for (6, 6, 6) at n = 18 and Three-Row Lieb Through n ≤ 23).
There exist 384 strictly positive exact rational weights y1 , . . . , y384 ∈ Q>0 and 384 elementary
PSD t-swap generators G1 , . . . , G384 in Q[S18 ] (181 of family Btriv , 131 of family Etswap with
t ∈ {2, 3, 4, 5}, 58 of family Bsgn , and 14 of family A1 ) such that the exact identity
per(A) − d¯(6,6,6) (A) =

384
X

yk Gk (A) ≥ 0

(8)

k=1

holds identically in the class-function algebra of S18 (with zero Schur slacks and zero residual
across all 385 irreducible representations of S18 ) for every A ∈ PSD18 . Consequently, combined
with the self-contained all-n three-row theorems proved in this paper (Theorem 1.2 at m = 3 and
3


Proposition A.5) and the published resolutions of n ≤ 13 [14] (which cover (2, 2, 2) and (4, 4, 4)),
Lieb’s conjecture (1) holds unconditionally for every three-row partition of every order n ≤
23.
Theorem 1.4 (Complete Unconditional Resolution of Order n = 17). Lieb’s permanental dominance conjecture (1) holds unconditionally for every partition λ ⊢ 17 (p(17) = 297) and every
A ∈ PSD17 . Specifically:
• 1 trivial partition (17) holds with equality, and 70 partitions (explicitly itemized in Appendix B) are proved unconditionally using only published classical results [9, 5] and the
self-contained theorems proved in this manuscript (Theorem 1.2 and Proposition A.5, with the
sole k = 1 even-b boundary case (6, 25 , 1) verified below the m = 7 single-block threshold since
(7)
(7)
R1 (1; 2, 5) = −1/5 < 1 and R2 (1; 2, 5) = −7/5 < 1);
• each of the remaining 226 partitions λ ⊢ 17 admits a self-contained, zero-slack pure exactP λ
Q identity per(A) − d¯λ (A) = K
k=1 yλ,k Gλ,k (A) (yλ,k ∈ Q>0 , Kλ ∈ {295, 296}) using solely
elementary t-swap generators (A1 , Btriv , Bsgn , Etswap with t ≤ 4) and zero dependence on lowerorder n ≤ 16 certificates.

2

Preliminaries: Elementary PSD t-Swap Generators

Let A = V ∗ V ∈ PSDn be the Gram matrix of vectors v1 , . . . , vn ∈ Cn . For any class function
P
Q
P
P
f = λ⊢n cλ χλ on Sn , we write df (A) := σ∈Sn f (σ) ni=1 Ai,σ(i) = λ⊢n (cλ fλ )d¯λ (A). Notice
P
that df (In ) = f (1) = λ⊢n cλ fλ .
Definition 2.1 (Two-Block and Three-Block Elementary t-Swap Generators). Let p + q = n with
p ≥ q ≥ t ≥ 1, let λ1 ⊢ p and λ2 ⊢ q, and let τt = (1, p + 1)(2, p + 2) · · · (t, p + t) ∈ Sn be the
canonical t-swap involution. Define the averaged t-swap class function
1 ,λ2
Gλp,q,t
(σ) :=

X
1 X fλ1 fλ2
χλ1 (g1 ) χλ2 (g2 ) 1{ωg1 g2 τt ω−1 =σ} .
n! ω∈S p! q! g ∈S , g ∈S
n

1

p

2

q

The four elementary generator families used throughout this paper are:
1 ,λ2
1. Family A1 (1-swaps): Gλp,q,1
. By Jucys–Murphy content sums c1 (ν) = (i,j)∈ν (j − i),

P
its exact irreducible expansion is ν⊢n cνλ1 ,λ2 c1 (ν) − c1 (λ1 ) − c1 (λ2 ) fν d¯ν (A) up to a positive
constant.

P

1 ,λ2
2. Family Etswap (general t-swaps, t ≥ 2): Gλp,q,t
, evaluated exactly in Q by cycle-splicing
g1 g2 τt over compositions of the t swapped slots.

3. Family Btriv (three-block trivial t-swaps): For p + q + r = n (p ≥ q ≥ t ≥ 1) and spectator

(p),(q)
δ ⊢ r, the induced class function IndSSnp+q ×Sr Gp,q,t ⊠ χδ . By the m = 2 Dual Hahn law,
(p),(q)

Gp,q,t

(2)

has exact character coefficients proportional to Rt (j; p, q) on (p+q −j, j) (0 ≤ j ≤ q).
(1p ),(1q )

4. Family Bsgn (three-block sign t-swaps): IndSSnp+q ×Sr Gp,q,t

⊠ χδ . Since τt is a product


(p),(q)

of t disjoint transpositions, tensoring Gp,q,t with the sign character multiplies its character expansion by (−1)t and conjugates each partition: the coefficient on (p + q − j, j)′ is
(2)
(−1)t Rt (j; p, q).
Proposition 2.2 (Unconditional PSD Positivity of Elementary t-Swap Generators). For every
A ∈ PSDn and every generator G in Families A1 , Etswap , Btriv , Bsgn , we have dG (A) ≥ 0, and
dG (In ) = 0 (so the coefficients of d¯ν (A) in dG (A) sum identically to zero).

4


Proof. Since τt ̸= 1 for t ≥ 1, every permutation in the support of g1 g2 τt moves at least 2t indices
between [p] and [p + 1, n], hence never equals the identity; thus dG (In ) = 0. For positivity, fix a
partition [n] = I ⊔ J (|I| = p, |J| = q) and subsets S ⊂ I, T ⊂ J of size t. Write A = V ∗ V with
fλ1 P
λ1
columns v1 , . . . , vn ∈ Cn , and let Pλ1 = p!
g1 ∈Sp χ (g1 )g1 and Pλ2 be the Hermitian orthogonal
N
N
projections on (Cn )⊗p and (Cn )⊗q . Set u1 = Pλ1 ( i∈I vi ) ∈ (Cn )⊗p and u2 = Pλ2 ( j∈J vj ) ∈
(Cn )⊗q . Contracting the t tensor slots indexed by S in u1 against the t slots indexed by T in u2
(with the S-to-T bijection induced by τt ) yields a linear operator MS,T : (Cn )⊗(p−t) → (Cn )⊗(q−t)
whose squared Hilbert–Schmidt norm equals
∥MS,T ∥2HS = ⟨u1 ⊗ u2 , τt (u1 ⊗ u2 )⟩ = vI ⊗ vJ , (Pλ1 ⊗ Pλ2 ) τt (Pλ1 ⊗ Pλ2 ) (vI ⊗ vJ ) ≥ 0,
where vI := i∈I vi and vJ := j∈J vj . Averaging over ω ∈ Sn replaces P τt P (where P :=
1 P
−1 =
Pλ1 ⊗ Pλ2 satisfies P ∗ = P = P 2 ) by its central projection z := n!
ω∈Sn ω(P τt P )ω
P
TrV ν (P τt P )
eν . By cyclicity of trace and idempotence P 2 = P , we have TrV ν (P τt P ) =
ν⊢n
fν
N

N

1 ,λ2
of Definition 2.1.
TrV ν (P 2 τt ) = TrV ν (P τt ), so z coincides identically with the class function Gλp,q,t
P
1
2
Hence dGλ1 ,λ2 (A) = n! ω∈Sn ∥MS,T (ω)∥HS ≥ 0, proving positivity for A1 and Etswap . For Btriv
p,q,t

and Bsgn , on each complementary principal submatrix A[K, K] (|K| = r), Schur’s theorem [15]
gives dδ (A[K, K]) ≥ 0, so averaging the product dGp,q,t (A[K c , K c ]) · dδ (A[K, K]) ≥ 0 over all
K ⊂ [n] gives dG (A) ≥ 0.

3

Unconditional All-m Proof of the Stepped Dual Hahn Law

We now prove Theorem 1.1 for every m ≥ 3 in four concise steps. Throughout this section fix
m ≥ 3, b ≥ c ≥ 0 (k = b − c), r ≥ 1, 0 ≤ j ≤ min(k, r), 0 ≤ s ≤ min(c, r − j), and 0 ≤ t ≤ min(b, r),
and set
a0 := r − j − s ≥ 0,
N := a0 + m − 3 ≥ 0.

3.1

Step 1: Zero-q-Sum Howe (GL2 , GLm ) Fischer Realization

Consider the polynomial ring C[ξ, η, Z] in 3m variables ξ = (ξ0 , . . . , ξm−1 ), η = (η0 , . . . , ηm−1 ),
Z = (Z0 , . . . , Zm−1 ), equipped with the standard Bargmann–Fischer inner product ⟨P, Q⟩Fischer :=
Q
Q
Q
(P (∂)Q)(0), under which distinct monomials are orthogonal and ⟨ α xeαα , α xeαα ⟩Fischer = α eα !.
Set
ξ · Z :=

m−1
X

ξa Za ,

η · Z :=

a=0

m−1
X

ηa Za ,

Ua,b := ξa ηb − ξb ηa .

a=0

Define U0 := Um−2,m−1 and the (GL2 × GLm )-covariant invariant I2 := (ξ · Z)ηm−1 − ξm−1 (η · Z) =
a=0 Ua,m−1 Za .

Pm−2

Lemma 3.1 (Zero-q-Sum Howe (GL2 , GLm ) Fischer Formula). Define the highest-weight harmonic
polynomial
e (m) := ξ c−s (ξ · Z)s U k−j I j Z a0
H
m−1
0
2 0
j,s
j
c
s
and the monomial ϕ(M0 ) := ξm−1
U0k Z0a0 Zm−2
Zm−1
. Let

WX3 := ξm−1 Zm−1 − (ξ · Z),

WU 2 := U0 Zm−2 − I2 ,

WU 3 := (ξ · Z)ηm−2 − ξm−2 (η · Z) + U0 Zm−1 ,
and let
(m)
Φt (a0 ) :=

X
t1 +t2 =t
n1 +n2 +n3 =t1
m1 +m2 +m3 =t2

c
t1

!

k
t1 !
t2 !
t2 n1 ! n2 ! n3 ! m1 ! m2 ! m3 !
!

× (a0 )n1 +m1 (j)n2 +m2 (s)n3 +m3 Mn3 ,m2 ,m3 (a0 ),
5

(9)


c−n3 k−m2 −m3 a0 j−m2 s−n3 −m3
n3
U0
Z0 Zm−2 Zm−1
WX3
WUm22 WUm33 . Then
where Mn3 ,m2 ,m3 (a0 ) := ξm−1
(m)

(m)

(m)
e
⟨Φt (a0 ), H
b
µt (j, s)
j,s ⟩Fischer
(r)t
.
=
(m)
e (m) ⟩Fischer
t
α
⟨ϕ(M0 ), H

!

t

(10)

j,s

Proof. We establish (10) in five explicit steps inside (Cm )⊗(L+r) and C[ξ, η, Z].
(i) Column antisymmetrization and elimination of multi-box column swaps. Let ν :=
(bm−2 , c) ⊢ L, and fix the standard tableau T0 of shape ν whose columns C1 , . . . , Cb have heights
−1 P
Qb
|C1 | = · · · = |Cc | = m−1 and |Cc+1 | = · · · = |Cb | = m−2. Let c̃T0 :=
ℓ=1 |Cℓ |!
q∈C(T0 ) sgn(q) q ∈
Q[SL ] be the normalized column-antisymmetrization projector, whose image in (Cm )⊗L is
V
V
Wc,k := ( m−1 Cm )⊗c ⊗ ( m−2 Cm )⊗k . Consider the raw ordered t-swap operator Straw :=
P
P
m ⊗(L+r) , where B = [L + 1, L + r] and σ
R
A,ι swaps each i ∈ A ⊂ [L]
|A|=t
ι:A,→BR σA,ι on (C )
with ι(i) ∈ BR . If A contains two distinct boxes i, j from the same column Cℓ of T0 , then
(i, j)σA,ι = σA,ι (ι(i), ι(j)). Since c̃T0 (i, j) = −c̃T0 while (ι(i), ι(j))e(r) = +e(r) , we have
c̃T0 σA,ι e(r) = −c̃T0 (i, j) σA,ι e(r) = −c̃T0 σA,ι (ι(i), ι(j)) e(r) = −c̃T0 σA,ι e(r) = 0.
Thus every term with |A ∩ Cℓ | ≥ 2 vanishes identically. The surviving terms choose t1 columns
from {C1 , . . . , Cc }, t2 = t − t1 columns from {Cc+1 , . . . , Cb }, an ordered t-tuple of distinct right
slots r1 , . . . , rt ∈ BR , and one box ia ∈ Cℓa inside each chosen column Cℓa . Because each column
P
P
Q
sum ia ∈Cℓa (ia , ra ) commutes with SCℓa , the product ta=1 ia ∈Cℓa (ia , ra ) commutes with c̃T0 and
preserves Wc,k ⊗ Symr (Cm ) identically.
(ii) Hodge dualization and Cramer’s rule for Swap1 and Swap2 . Fix the standard basis
V
∼
→ (Cm )∗
e0 , . . . , em−1 of Cm with volume form vol = e0 ∧ · · · ∧ em−1 , and identify m−1 Cm −
Vm−1 m
Vm−2 m ∼ V2 m ∗
C , and
(C ) via the Hodge dual ⋆: (⋆ω)(v) vol = ω ∧ v for ω ∈
C −
→
and
V2 m ∗
Vm−2 m
m
∗
(C ) as
C . Realizing (C ) as linear forms in ξ,
(⋆ω)(u, v) vol = ω ∧ u ∧ v for ω ∈
V
span{Ua,b }, and Cm as linear forms in Z, consider any ω = w1 ∧· · ·∧wm−1 ∈ m−1 Cm with ξ = ⋆ω
V
and any z ∈ Cm . Because m+1 Cm = 0, Cramer’s rule applied to the m vectors (w1 , . . . , wm−1 , v)
and z gives
(ω ∧ v) z −

m−1
X

w1 ∧ · · · ∧ z (i) ∧ · · · ∧ wm−1 ∧ v wi − (ω ∧ z) v = 0,


i=1
(i) ∧ · · · ∧ w
where z (i) replaces wi by z. Applying ⋆ yields m−1
m−1 ) ⊗ wi =
i=1 ⋆(w1 ∧ · · · ∧ z
ξ ⊗ z − (ξ · z) idCm , which in coordinates reads Swap1 (ξa Zb ) = ξa Zb − δab (ξ · Z). Similarly, for ω =
V
V
w1 ∧ · · · ∧ wm−2 ∈ m−2 Cm with α = ⋆ω ∈ 2 (Cm )∗ , Cramer’s rule applied to (w1 , . . . , wm−2 , u, v)
and z gives

P

(ω ∧ u ∧ v) z −

m−2
X

w1 ∧ · · · ∧ z (i) ∧ · · · ∧ wm−2 ∧ u ∧ v wi − (ω ∧ z ∧ v) u − (ω ∧ u ∧ z) v = 0,


i=1
(i)
so m−2
u − α(u, z) v. Evaluating at α =
i=1 ⋆(w1 ∧ · · · ∧ z ∧ · · · ∧ wm−2 )(u, v) wi = α(u, v) z − α(z, v)P
Pm−1
∗
∗
ea ∧ eb (Ua,b ) and z = ec (Zc ) yields Swap2 (Ua,b Zc ) = Ua,b Zc − δac m−1
d=0 Ud,b Zd − δbc
d=0 Ua,d Zd .
Specializing to ξm−1 and U0 = Um−2,m−1 gives:

P

• Swap1 (ξm−1 Z0 ) = ξm−1 Z0 ,
ξm−1 Zm−1 − (ξ · Z) = WX3 ;

Swap1 (ξm−1 Zm−2 ) = ξm−1 Zm−2 ,

Swap1 (ξm−1 Zm−1 ) =

• Swap2 (U0 Z0 ) = U0 Z0 ,
Swap2 (U0 Zm−2 ) = U0 Zm−2 − I2 = WU 2 ,
Swap2 (U0 Zm−1 ) =
P
U0 Zm−1 + m−1
U
Z
=
(ξ
·
Z)η
−
ξ
(η
·
Z)
+
U
Z
=
W
.
m−2
m−2
0 m−1
U3
d,m−2 d
d=0
(iii) Irreducibility of Vc,k and exact Schur–Weyl intertwining on x̃0 . Define the GLm equivariant multiplication map Πν : Wc,k → C[ξ, η] sending (w(1) , . . . , w(c) , u(1) , . . . , u(k) )
Q
Q
to cp=1 (⋆w(p) )(ξ) kq=1 (⋆u(q) )(ξ, η), and set ΨL := Πν ◦ c̃T0 : (Cm )⊗L → Vc,k and Ψ :=
6


ΨL ⊗ idSymr (Cm ) : (Cm )⊗L ⊗ Symr (Cm ) → Vc,k ⊗ Symr (Cm ). The image Vc,k = span{ξ α U β : |α| =
c, |β| = k} ⊂ C[ξ, η] is the coordinate space of the partial flag variety Fl(1, 2; (Cm )∗ ) in bidegree
(c, k) (all Plücker relations ξa Ub,c + ξb Uc,a + ξc Ua,b ≡ 0 vanish identically in C[ξ, η]), which by
Borel–Weil [6, 10] is the irreducible GLm -module S ν (Cm ) (twisted by detb ). Under Schur–Weyl
L
duality (Cm )⊗L ∼
= µ⊢L S µ (Cm ) ⊗ V µ , the central idempotent eν ∈ Q[SL ] is the GLm -equivariant
projection onto S ν (Cm ) ⊗ V ν . By Schur’s lemma, ΨL vanishes on every µ ̸= ν isotypic component,
so ΨL = ΨL ◦ eν and hence Ψ = Ψ ◦ (eν ⊗ e(r) ).
Now set ṽhw := (e0 ∧ · · · ∧ em−2 )⊗c ⊗ (e0 ∧ · · · ∧ em−3 )⊗k ∈ Wc,k = im(c̃T0 ) and x̃0 := ṽhw ⊗
⊗s
r
m
0
e(r) (e⊗a
⊗ e⊗j
0
m−2 ⊗ em−1 ) ∈ Wc,k ⊗ Sym (C ). Every raising operator Epq (p < q) annihilates
both e0 ∧ · · · ∧ em−2 and e0 ∧ · · · ∧ em−3 , and the weight space of weight ν = (bm−2 , c, 0) in
Wc,k is one-dimensional (since every weight of Wc,k is dominated by ν); hence ṽhw lies strictly
inside the S ν (Cm )-isotypic component, giving both eν e(r) x̃0 = x̃0 and (c̃T0 ⊗ e(r) )x̃0 = x̃0 , with
Ψ(x̃0 ) = ϕ(M0 ). Notice also that the averaged t-swap operator
St is the uniform average over

all Lt rt t! = Lt (r)t ordered t-matchings, so Straw = Lt (r)t St identically in Q[SL+r ]. We now
evaluate Ψ(Straw x̃0 ) in two ways:
• Representation-theoretic side: Since Ψ = Ψ◦(eν ⊗e(r) ), x̃0 = (eν ⊗e(r) )x̃0 , and Straw = Lt (r)t St ,
we have
!

L
raw
Ψ(St x̃0 ) =
(r)t Ψ (eν e(r) St eν e(r) ) x̃0 .
t


In the multiplicity-free GLm × SL+r decomposition (eν e(r) )(Cm )⊗(L+r) ∼
= j ′ ,s′ S λj ′ ,s′ (Cm ) ⊗
(eν e(r) V λj ′ ,s′ ), the SL+r -operator eν e(r) St eν e(r) commutes with GLm and acts on eν e(r) V λj,s
L

(m)

by the scalar µt (j, s). Because Ψ is GLm -equivariant, applying the GLm -isotypic projection
Pλj,s onto S λj,s (Cm ) ⊂ Vc,k ⊗ Symr (Cm ) yields
!


Pλj,s Ψ(Straw x̃0 ) =


L
(m)
(r)t µt (j, s) Pλj,s ϕ(M0 ) .
t

(11)

• Polynomial / Cramer-rule side: Using Ψ = (Πν ⊗ id) ◦ (c̃T0 ⊗ e(r) ) and x̃0 = (c̃T0 ⊗ e(r) )x̃0 ,
Ψ(Straw x̃0 ) = (Πν ⊗ id) (c̃T0 ⊗ e(r) ) Straw (c̃T0 ⊗ e(r) ) x̃0 .


By Step (i), every t-swap with |A ∩ Cℓ | ≥ 2 vanishes identically, leaving the sum over tc1 tk2
choices of t1 height-(m−1) columns and t2 = t−t1 height-(m−2) columns, paired with t ordered
j
s
slots from (Z0a0 , Zm−2
, Zm−1
) (there are (a0 )n1 +m1 (j)n2 +m2 (s)n3 +m3 ordered slot choices and
t2 !
t1 !
ordered assignments to the chosen columns), with each chosen column Cℓ
n1 !n2 !n3 ! m1 !m2 !m
P3 !
acted on by i∈Cℓ (i, ra ). Because Πν multiplies column Hodge duals in C[ξ, η], Step (ii)
P
identifies the action of each i∈Cℓ (i, ra ) directly with Swap1 (on ξm−1 Z• ) or Swap2 (on U0 Z• ),


(m)

proving Ψ(Straw x̃0 ) = Φt


(a0 ) identically.
(m)

(m)

e
e
(iv) Highest-weight uniqueness of H
j,s and nonvanishing of ⟨ϕ(M0 ), Hj,s ⟩Fischer . In C[ξ, η, Z]
(where ξ, η transform contragrediently to Z), the GLm Lie algebra acts by Epq = Zp ∂Zq − ξq ∂ξp −
ηq ∂ηp . For every p < q in {0, . . . , m − 1}:

Epq (Z0 ) = δq,0 Zp = 0,

Epq (ξm−1 ) = −δp,m−1 ξq = 0,

Epq (ξ · Z) = ξq Zp − ξq Zp = 0,

Epq (U0 ) = −δp,m−2 δq,m−1 (ξm−1 ηm−1 − ξm−1 ηm−1 ) = 0,
Epq (I2 ) = (ξ · Z)Epq (ηm−1 ) − Epq (ξm−1 )(η · Z) = 0.
(m)

(m)

r
m
e
e
Hence Epq (H
q. Moreover, H
j,s ) = 0 for all p <P
j,s lies in Vc,k ⊗ Sym (C ) (since ξm−1 , ξ · Z have
(ξ, U )-degree (1, 0) and U0 , I2 = d Ud,m−1 Zd have (ξ, U )-degree (0, 1)), and its Eaa -weight shifted
by +b from detb is (b+a0 , bm−3 , b−(k−j), b−(c−s)−(k−j)−j) = (b+r−j−s, bm−3 , c+j, s) = λj,s .
L
e (m)
By multiplicity-freeness of the Pieri decomposition Vc,k ⊗ Symr (Cm ) ∼
= j ′ ,s′ S λj ′ ,s′ (Cm ), H
j,s

7


(m)

(m)

e
e
spans the unique highest-weight line of S λj,s (Cm ), and in particular Pλj,s (H
j,s ) = Hj,s . Finally,
j
c
s
because ϕ(M0 ) = ξm−1
U0k Z0a0 Zm−2 Zm−1
does not depend on ξa , ηa for a ≤ m − 3, applying
(m)

e
ϕ(M0 )(∂) to H
j,s annihilates every term containing ξa or ηa (a ≤ m − 3). Setting ξa = ηa = 0
j
(a ≤ m − 3) collapses I2 7→ U0 Zm−2 and ξ · Z 7→ ξm−2 Zm−2 + ξm−1 Zm−1 ; since I2j 7→ U0j Zm−2
s
already supplies all j powers of Zm−2 present in ϕ(M0 ), only the (ξm−1 Zm−1 ) term of (ξ · Z)s
survives, leaving
(m)

c
k a0 j
s
2
e
⟨ϕ(M0 ), H
j,s ⟩Fischer = ⟨ϕ(M0 ), ξm−1 U0 Z0 Zm−2 Zm−1 ⟩Fischer = ∥ϕ(M0 )∥Fischer > 0.

(v) Pairing via U (m)-invariance. The Fischer inner product on C[ξ, η, Z] is U (m)-invariant, so
distinct irreducible GLm -summands S λj ′ ,s′ (Cm ) of Vc,k ⊗ Symr (Cm ) are mutually orthogonal and
(m)
the projection Pλj,s is orthogonally self-adjoint for ⟨·, ·⟩Fischer . Combining Φt (a0 ) = Ψ(Straw x̃0 )
(m)

(m)

e
e
with (11) and Pλj,s (H
j,s ) = Hj,s yields
(m)

⟨Φt

(m)

(m)

raw
e
e
(a0 ), H
j,s ⟩Fischer = ⟨Pλj,s Ψ(St x̃0 ), Hj,s ⟩Fischer

!

=

L
(m)
e (m) ⟩Fischer
(r)t µt (j, s) ⟨Pλj,s ϕ(M0 ), H
j,s
t

=

L
(m)
e (m) ⟩Fischer .
(r)t µt (j, s) ⟨ϕ(M0 ), H
j,s
t

!

(m)

(m)
b
t (r)t ϕ(M0 ), confirming αt


e (m) ⟩Fischer > 0 and L α(m) = b yields (10).
⟨ϕ(M0 ), H
t
j,s
t
t

At j = s = 0, Φt

3.2

(r) =

(m)

= µt

(0, 0) =

b L
t / t ;

dividing by

Step 2: Exact Fischer Dimensional Collapse (m ≥ 4 → m = 3)

Split the m coordinates into the three active indices {0, m − 2, m − 1} and the d := m − 3 auxiliary
e (m) , ϕ(M0 ), and Φ(m) (a0 ), the 3d auxiliary variables (ξa , ηa , Za )d
indices {1, . . . , m − 3}. In H
t
a=1
j,s
occur exclusively inside the two O(d)-invariant bilinear sums
A :=

d
X

B :=

ξa Z a ,

d
X

η a Za .

a=1

a=1

Lemma 3.2 (Fischer Norm and Bivariate Dimensional Collapse). For every u, v, u′ , v ′ , a0 , d ≥ 0:
′

′

(i) ⟨Au B v , Au B v ⟩Fischer = δu,u′ δv,v′ u! v! d(u+v) .
(ii) Let Atot := ξ0 Z0 + A and Btot := η0 Z0 + B. Then
′

′

v Z a0 , Au B v Z a0 ⟩
⟨Autot Btot
tot tot 0 Fischer
0
= δu,u′ δv,v′ u! v! (a0 + d + 1)(u+v)
a0 !
(12)
′
′
⟨(ξ0 Z0 )u (η0 Z0 )v Z0N , (ξ0 Z0 )u (η0 Z0 )v Z0N ⟩Fischer
=
,
N!

where N := a0 + d = a0 + m − 3.
pa qa

pa +qa

Proof. (i) By multinomial expansion, Au B v = u! v! P pa =u, P qa =v da=1 ξa ηpaa !Zqaa !
. Distinct
exponent tuples (p1 , . . . , pd , q1 , . . . , qd ) are orthogonal under the Fischer inner product (which enQ
forces u = u′ , v = v ′ ), and each monomial has squared Fischer norm da=1 pa ! qa ! (pa + qa )!. Hence
P

⟨Au B v , Au B v ⟩Fischer = (u! v!)2

X

d
Y

P
a=1
P pa =u

p a + qa
pa

qa =v

8

Q

!

= (u! v!)2 [xu y v ] (1 − x − y)−d = u! v! d(u+v) .


(ii) For coordinate 0 alone, ⟨(ξ0 Z0 )u1 (η0 Z0 )v1 Z0a0 , (ξ0 Z0 )u1 (η0 Z0)v1 Z0a0 ⟩Fischer = u1 ! v1 ! (a0 + u1 +
u
v
v =P
u1
v1 u−u1 B v−v1
v1 )! = a0 ! u1 ! v1 ! (a0 + 1)(u1 +v1 ) . Expanding Autot Btot
u1 ,v1 u1 v1 (ξ0 Z0 ) (η0 Z0 ) A
and using orthogonality between coordinate 0 and {1, . . . , d} together with part (i), the left-hand
side of (12) equals
u! v!

u X
v
X
u1 =0 v1 =0

u
u1

!

!

v
(a0 + 1)(u1 +v1 ) d(u−u1 +v−v1 ) = u! v! (a0 + d + 1)(u+v) ,
v1

where the final step is the bivariate Pochhammer Chu–Vandermonde identity (formally verified for
all u, v, a0 , d ∈ N as Theorem fischer_bivariate_collapse in LiebAllMStepped.lean). Setting
d = 0 and replacing a0 by N = a0 + d gives the right-hand side of (12).
(m)

(m)

a0
e
Because every term of Φt (a0 ), ϕ(M0 ), and H
j,s carries the exact same factor Z0 and
depends on (ξ0 , . . . , ξm−3 , η0 , . . . , ηm−3 , Z0 , . . . , Zm−3 ) solely through Atot and Btot , Lemma 3.2(ii)
implies that the ratio (10) equals the purely 3-coordinate (m = 3) Fischer ratio
(3)

(3)

Ft (a0 , N ) :=
(3)

e (N )⟩Fischer
⟨Φt (a0 , N ), H
j,s
(3)

e (N )⟩Fischer
⟨ϕ(3) (M0 ; N ), H
j,s

,

(13)

(3)

e (N ), ϕ(3) (M0 ; N ), and Φ (a0 , N ) are the m = 3 expressions with Z a0 replaced by
where H
t
0
j,s
Z0N while keeping the combinatorial factor (a0 )n1 +m1 in (9) unchanged! Note that Ft (a0 , N ) is a
e (3) (N )⟩Fischer /N ! is independent of
polynomial in (a0 , N ) (since the denominator ⟨ϕ(3) (M0 ; N ), H
j,s
both a0 and N ).

3.3

Step 3: Exact Finite-Difference Shift ∆a0 on Both Sides

At fixed (b, c, j, s) and fixed N , define the forward difference operator ∆a0 G(a0 , N ) := G(a0 +
1, N )−G(a0 , N ), and define the right-hand side polynomial corresponding to (3) with r = a0 +j +s
and m − 3 = N − a0 :
!

Rt (a0 , N ) :=

b
(N −a +3)
(a0 + j + s)t Rstep 0 (t; b, c, a0 + j + s; j, s).
t

(14)

Lemma 3.3 (Exact ∆a0 Recurrence for Ft and Rt ). For all t ≥ 1 and all a0 , N ∈ Z,
∆a0 Ft (a0 , N ) = (b − t + 1) Ft−1 (a0 , N ),

∆a0 Rt (a0 , N ) = (b − t + 1) Rt−1 (a0 , N ).

(15)

(3)

e (N ), ϕ(3) (M0 ; N ), and the monomials Mn ,m ,m (N ) are completely
Proof. LHS (Ft ). In (13), H
3
2
3
j,s
(3)

independent of a0 ; a0 enters Φt (a0 , N ) solely through (a0 )n1 +m1 . Applying ∆a0 (a0 )n1 +m1 =
(n1 + m1 )(a0 )n1 +m1 −1 splits each summand of (9) into two parts:
• the n1 -part (setting n′1 = n1 − 1, t′1 = t1 − 1, t′2 = t2 ), where

c  t1 !
c  t′1 !
′
t1 n1 ! n1 = (c − t1 ) t′1 n′1 ! ;

• the m1 -part (setting m′1 = m1 − 1, t′1 = t1 , t′2 = t2 − 1), where

 ′
k  t2 !
′ ) k t2 ! .
m
=
(k
−
t
′
1
2
t2 m′1 !
t2 m1 !

Since Mn3 ,m2 ,m3 (N ) is unchanged in both parts and t′1 + t′2 = t − 1, adding the two coefficients
(3)
yields (c−t′1 )+(k −t′2 ) = (c+k)−(t−1) = b−t+1, independent of (t′1 , t′2 ). Thus ∆a0 Φt (a0 , N ) =
(3)
(b − t + 1)Φt−1 (a0 , N ), and taking the Fischer inner product proves the first identity in (15).


RHS (Rt ). Substituting (2) into (14) and noting that (r)t / pr (−r + p)(d) = (−1)d p! (r − p −
d)t−p−d while the Dual Hahn top parameter simplifies identically to
s − (b − j) − (r − p) − (m + p) + 1 = s − b + j − (a0 + j + s) − (N − a0 + 3) + 1 = −b − N − 2

9


(completely independent of a0 , j, s, p!), we obtain
min(s,t)

Rt (a0 , N ) =

X
d=0

(−s)(d) (−b − N − 2)(d)
(−b + j)(d) d!

min(j,t−d)

X
p=0

(b − j − d)t−p−d Xp
(Yp )t−p−d ,
(−1) (j)p
(t − p − d)!
p
!

p

where Xp := k − j + p + N − a0 and Yp := a0 + j + s − p − d. Under a0 7→ a0 + 1, we have
Xp 7→ Xp − 1 and Yp 7→ Yp + 1. By the discrete product rule and Pascal’s identity,
"

∆a0

Xp
Xp
Xp − 1
(Yp )u = u
(Yp )u−1 −
(Yp + 1)u
p
p
p−1
!

#

!

!

(u := t − p − d).

Re-indexing p′ = p−1 in the second term aligns (Xp′ +1 −1, Yp′ +1 +1, t−(p′ +1)−d) = (Xp′ , Yp′ , (t−
(b−j−d)t−1−p−d Xp 
1) − p′ − d) identically! Collecting the coefficient of (−1)p (j)p (t−1−p−d)!
p (Yp )t−1−p−d at each
fixed (d, p) sums two contributions:
(b − j − d − (t − 1 − p − d)) +

(j − p)

{z

| {z }

|

from (p,d) at t

}

= (b − j − t + p + 1) + (j − p) = b − t + 1.

from (p+1,d) at t

Hence ∆a0 Rt (a0 , N ) = (b − t + 1)Rt−1 (a0 , N ) term-by-term in d (machine-checked universally for all b, j, k, s, N, d, a0 ∈ Z and u ∈ N as Theorem rhs_delta_a0_universal in
LiebAllMStepped.lean).

3.4

Step 4: Proof of Theorem 1.1

Proof of Theorem 1.1. We prove Ft (a0 , N ) = Rt (a0 , N ) for all t ≥ 0 and all a0 , N ∈ Z by induction
on t. At t = 0, F0 (a0 , N ) = 1 = R0 (a0 , N ). Assuming Ft−1 = Rt−1 identically, Lemma 3.3 gives
∆a0 (Ft − Rt )(a0 , N ) = (b − t + 1)(Ft−1 − Rt−1 )(a0 , N ) = 0 for all a0 , N ∈ Z. Thus Ft (a0 , N ) −
Rt (a0 , N ) is independent of a0 and equals its value on the diagonal a0 = N :
Ft (a0 , N ) − Rt (a0 , N ) = Ft (N, N ) − Rt (N, N ) = 0,
because a0 = N corresponds precisely to m = N − a0 + 3 = 3, where Ft (N, N ) = Rt (N, N ) holds
unconditionally by the m = 3 6-term 1-box Mackey theorem (proved in full in Appendix A.2, and
uniqueness
formalized as conj35_uniqueness_by_anchor in LiebAllMStepped.lean). Dividing

by bt (r)t completes the proof of (3).

4

Universal All-m Ghost-Mode Annihilation and Sharp Phase
Transition

With Theorem 1.1 proved unconditionally for all m ≥ 3, we establish Theorem 1.2.
Proof of Theorem 1.2. Fix m ≥ 3, a ≥ b > c ≥ 1 (k = b − c ≥ 1), d = a + c − 2b, and set r := a.
Note that a = b + r − k − c, so λ = (a, bm−2 , c) = λk,c is the bottom Pieri branch of (bm−2 , c) ⊠ (r),
while the (m − 1)-row branches are λj,0 = (b + r − j, bm−3 , c + j) for 0 ≤ j ≤ k.
Part (a). By Dual Hahn orthogonality [7] (reviewed in Appendix A.3), the polynomials
(m)
{Rt (s; b, r)}bs=0 form an orthogonal basis on t ∈ {0, . . . , b} with respect to the positive measure
 

(m)
(m)
πt
= bt rt / t+m−2
, where Rt (s; b, r) has exact degree s in the discrete grid variable t
t
(specifically in the falling-factorial basis (t)q ). Look at the stepped polynomial (3) at branch (j, s):
j  k−j+p+m−3
j
X
(t)p (b − t)j−p (m+p)
(m)
p
p
Rstep (t; b, c, r; j, s) =
(−1)p
·
Rt−p (s; b − j, r − p).
r
(b)j
p
p=0

10


In the p-th summand, the prefactor

(t)p (b−t)j−p
(b)j

(m+p)

has degree j in t, and Rt−p

(s; b − j, r − p) is a

(m)
polynomial of degree s in t − p (hence in t). Therefore t 7→ Rstep (t; b, c, r; j, s) is a polynomial of

degree at most j + s in t.
(m)
(m)
(m)
(m)
(m)
= πt (1 − Rt (b; b, r)) (noting u0 = 0 since R0 = 1).
Now consider the weight ut
(m)
(m)
Because 1 = Rt (0; b, r) and Rt (b; b, r) has exact degree b, we analyze the inner product
(m)
g (m) (j, s) = ⟨Rstep (·; j, s), 1 − R(m) (b)⟩π(m) :
(m)

1. Ghost modes (s ≥ 1, (j, s) ̸= (k, c)): Here j + s < k + c = b, so degt Rstep (·; j, s) ≤ j + s < b,
(m)

which immediately gives ⟨Rstep (·; j, s), R(m) (b)⟩π(m) = 0 by orthogonality! Moreover, for the
constant term 1: in

(m) (m)
t=0 πt Rstep (t; j, s), re-indexing v = t−p in the p-th summand produces

Pb

 r 
b−j b−j
X
v
v+p
(m+p)
(s; b − j, r − p)
v+p+m−2 Rv
v=0

v+p

=

r
b−j
X
p
πv(m+p) (b − j, r − p) Rv(m+p) (s; b − j, r − p) = 0
p+m−2
v=0
p

(

)

()

(r−p
(m+p)
v )
· v+p+m−2
identically and Rv
(s) is orthogonal
(
)
(
) ( v )
(m+p)
(m+p)
to Rv
(0) = 1 with respect to πv
(b − j, r − p)! Hence g (m) (j, s) = 0 for every ghost
mode (j, s) ̸= (k, c) with s ≥ 1, proving (4).

for every s ≥ 1, because

r
v+p
v+p+m−2
v+p

=

r
p
p+m−2
p

(m)

2. Target mode (j, s) = (k, c): By the same orthogonality calculation, ⟨Rstep (·; k, c), 1⟩π(m) = 0.
(m)

To evaluate ⟨Rstep (·; k, c), R(m) (b)⟩π(m) , we compare the leading tb coefficients (since R(m) (b)
(m)

is orthogonal to every polynomial of degree < b). In Rstep (t; k, c), every p ∈ {0, . . . , k}
( c )
(t)p (b−t)k−p
=
has t−p
of degree k in t with leading tk coefficient (−1)k−p /(b)k , while
(b)k
(bt)
(c)
(m+p)
(since (r − p) + (m + p) = r + m
Rt−p (c; c, r − p) has leading tc coefficient (−r−m+1)
c! (r−p)c
is independent of p). Summing over p = 0, . . . , k and using
(b)k c! = b! yields
k

(−1)k (−r − m + 1)(c) X
(m)
lcb Rstep (·; k, c) =
b! (r)b
p=0

=

(r)b
r
p (r − p)c = p! (r−b+1)(k−p)

and

!

k
(m − 2)(p) (r − b + 1)(k−p)
p

(−1)k (−r − m + 1)(c) (r − b + m − 1)(k)
,
b! (r)b

where the sum collapses by the rising-factorial Chu–Vandermonde identity (formalized as
(m)
rfNat_chu_vandermonde in LiebAllMStepped.lean). Meanwhile, Rt (b; b, r) has leading
(b)
k
(c)
(r−c+m−1)k
tb coefficient (−r−m+1)
= (−1) (−r−m+1)
. Dividing the two leading coefficients
b! (r)b
b! (r)b
cancels all k − 1 overlapping middle factors:
(m)

lcb Rstep (·; k, c)
(r − b + m − 1)(k)

=
(r − c + m − 1)k
lcb R(m) (b)
(r − b + m − 1)(r − b + m) · · · (r − c + m − 2)
r−b+m−1
=
=
> 0,
(r − c + m − 1)(r − c + m − 2) · · · (r − b + m)
r−c+m−1


establishing (5).
3. (m − 1)-row modes (s = 0, 0 ≤ j ≤ k): Since j ≤ k = b − c < b, orthogonality kills the
(m)
−R(m) (b) inner product identically, leaving g (m) (j, 0) = ⟨Rstep (·; j, 0), 1⟩π(m) . By the totalmass identity

(M )
(B, R) =
v=0 πv

PB

B+R+M −2 B+M −2
/
(verified by Chu–Vandermonde on
B
B

11


v), substituting into the v = t − p re-indexed sum gives
g

(m)

(j, 0) =
=

b−j+r+m−2 j
X
b−j
(−1)p
b−j+m−2
p=0
b−j

j (k − j + m − 2)(p)
p (b − j + m − 1)(p)
!

b−j+r+m−2
(c + 1)(j)
b−j
> 0,
b−j+m−2
(b − j + m − 1)(j)
b−j

where the p-sum evaluates by terminating 2 F1 (−j, k − j + m − 2; b − j + m − 1; 1) Chu–
Vandermonde (since (b − j + m − 1) − (k − j + m − 2) = b − k + 1 = c + 1). Every factor is
manifestly strictly positive, proving (6).
Part (b). By Proposition A.5 (Appendix A.3), the rectangular Dual Hahn polynomial satisfies
(m)
Rt (b; b, r) ≤ 1 for all 0 ≤ t ≤ b whenever either r ≥ b + m − 2 (all b) or r = b + m − 3 with b
odd. Since r = a = 2b − c + d = b + k + d:
• If d ≥ m − 3 and k ≥ 1, then r = b + k + d ≥ b + m − 2;
• If d = m − 4 and k ≥ 2, then r = b + k + (m − 4) ≥ b + m − 2;
• If d = m − 4, k = 1, and b is odd, then r = b + m − 3 with b odd.
(m)

(m)

(m)

In all three cases ut
= πt (1 − Rt (b; b, r)) ≥ 0 for all 1 ≤ t ≤ b. Because each t-swap
generator is PSD-positive (Proposition 2.2), Part (a) yields the exact convex inequality
d¯λ (A) ≤

k
X
(m)
pj d¯λj,0 (A),

(m)

pj

:=

j=0

fλj,0 g (m) (j, 0)
> 0,
−fλ g (m) (k, c)

k
X
(m)

pj

= 1.

j=0

For every 0 ≤ j ≤ k, the (m − 1)-row branch λj,0 = (b + a − j, bm−3 , c + j) satisfies b + a − j ≥
a + c > b ≥ c + j ≥ 1 (so λj,0 is strictly non-rectangular) and has (m − 1)-row diagonal invariant
dm−1 = (b + a − j) + (c + j) − 2b = b + d ≥ b + (m − 4) ≥ (m − 1) − 2
since b > c ≥ 1 =⇒ b ≥ 2 (formalized as Theorem all_m_cascade_invariant in LiebAllM
Stepped.lean). Thus every λj,0 lies strictly inside the unconditional rectangular Dual Hahn
regime dm−1 ≥ (m − 1) − 2 for (m − 1)-row equal-middle shapes (Proposition A.5), which cascades
inductively to two-row partitions and hence to per(A).
Part (c). At m = 4, m − 4 = 0, so Part (b) immediately resolves every equal-middle four-row
partition (a, b, b, c) with b > c ≥ 1 and a + c ≥ 2b except the single-step even-b boundary (b +
1, b, b, b−1) (k = 1, b = 2ℓ). For that boundary at general m ≥ 4, target λ = (b+m−3, bm−2 , b−1)
lies at branch s = b − 1 (odd) of the rectangular block (bm−1 ) ⊠ (r) with r := b + m − 4. By Dual
Hahn orthogonality (Proposition A.5(i)), the unique (up to positive scale) linear combination of
S1 , . . . , Sb that vanishes on all s ∈ {1, . . . , b} \ {b − 1} and is negative at s = b − 1 has weights
(m)
(m)
(m)
wt = πt (b, r)(1 − Rt (b − 1; b, r)). To evaluate Rb−1 (b − 1; b, r) in closed form for any even
b ≥ 2, note that (b − 1) − b − r − m + 1 = −(r + m) and (−b + 1)(d) /(−b)(d) = (b − d)/b = 1 − d/b
(m)
for all 0 ≤ d ≤ b − 1. Inserting this split into (2) decomposes Rb−1 (b − 1; b, r) into two terminating
2 F1 (1) Chu–Vandermonde sums:
(−b + 1)(−r − m)
−b + 1, −r − m
−b + 2, −r − m + 1
;1 −
;1
2 F1
−r
−r + 1
b(−r)
!

(m)
Rb−1 (b − 1; b, r) = 2 F1

=

m(b−1)
(b − 1)(r + m)
m(b−2)
+
.
br
(−r)(b−1)
(−r + 1)(b−2)

12

!


(a) Equal-Middle m-Row Phase Diagram (b > c ≥ 1)

Rect

ALL k

Rect

ALL k

k≥2
odd b

Rect

ALL k

k≥2
odd b

Rect

ALL k

k≥2
odd b

k≥2
odd b

3
2
1

Rect

ALL k

0

ALL k

k≥2
odd b

−1

ALL

odd c

3

4

m = 5 (r = b + 1)
m = 6 (r = b + 2)
Positivity threshold Rt = 1

2.0
1.5
1.0
(4)

Rt

4

m = 4 (r = b + 0)

2.5

(m)

Open single-block interior

(b − 1; b, b + m − 4)

New: Ghost-Mode d = m − 4 (k ≥ 2 / odd b)

m = 3 (r = b − 1)

3.0

New: Ghost-Mode d = m − 3 (all k ≥ 1)

R9 (9; 10, 10) = 11
>1
10
(sharp failure at b = 10)

0.5

max

Diagonal offset d = a + c − 2b

5

(b) Sharp Phase Transition at (k = 1, b even, d = m − 4)

Rect

1≤t≤min(b, r)

6

Rectangular Dual Hahn (d ≥ m − 2)

0.0
−0.5

−2

−1.0
5

6

7

8

2

4

Number of rows m

6

8

10

12

14

16

18

20

Even middle-row length b = 2ℓ

Figure 1: (a) Complete (m, d = a + c − 2b) phase diagram for non-rectangular equal-middle m-row
partitions (a, bm−2 , c) (b > c ≥ 1), showing the two full new unconditional diagonals d = m − 3 (all
k ≥ 1) and d = m − 4 (k ≥ 2 or b odd) established by Theorem 1.2. (b) Sharp single-block phase
(m)
transition at the (k = 1, b even, d = m − 4) boundary: max1≤t≤min(b,r) Rt (b − 1; b, b + m − 4)
(4)

crosses the positivity threshold 1 at b = 10 for m = 4 (R9 (9; 10, 10) = 11/10) and at b = 8 for
m = 5.
Since r = b+m−4 and b is even, (−1)b−1 = −1, (−1)b−2 = +1, (−r)(b−1) = −(b+m−4)!/(m−3)!,
and r (−r + 1)(b−2) = +(b + m − 4)!/(m − 3)!. Cancelling (b + m − 3)!/(b + m − 4)! = b + m − 3
and (m − 3)!/(m − 1)! = 1/((m − 1)(m − 2)) yields
(m)

(b − 1)(b + 2m − 4)
b+m−3
−(b + m − 2) +
(m − 1)(m − 2)
b

(b + m − 3) (m − 3)b − 2(m − 2)
=
,
b(m − 1)(m − 2)


Rb−1 (b − 1; b, b + m − 4) =


establishing (7). Subtracting 1 gives (b2 − 9b − 4)/(6b) > 0 for all even b ≥ 10 at m = 4 (with
(4)
R9 (9; 10, 10) = 11/10), (b2 − 7b − 6)/(6b) > 0 for all even b ≥ 8 at m = 5, and (3b2 − 19b −
24)/(20b) > 0 for all even b ≥ 8 at m = 6, rendering wb−1 < 0 and proving strict infeasibility
of the single rectangular block beyond these sharp thresholds. Conversely, for the finitely many
(m)
even values below each threshold, direct exact-Q evaluation of Rt (b − 1; b, b + m − 4) over all
(m)
1 ≤ t ≤ b (audited in verify_zero_float.py) gives maxima max1≤t≤b Rt (b − 1; b, b + m − 4)
equal to −1/2, 1/3, 7/18, 3/4 for m = 4 (b = 2, 4, 6, 8), −1/3, 1/4, 2/3 for m = 5 (b = 2, 4, 6), and
−1/4, 7/20, 3/4 for m = 6 (b = 2, 4, 6), all ≤ 1, confirming single-block feasibility below these
thresholds.

5

Pure Exact-Q Identity for (6, 6, 6) at n = 18 and Three-Row
Frontier Through n ≤ 23

For any three-row partition (a, b, c) (a ≥ b ≥ c ≥ 1) of any order n ≥ 1, the self-contained theorems
proved in this paper already resolve every non-rectangular shape and every odd rectangle: if
a + c ̸= 2b, then |b − (a + c − b)| = |a + c − 2b| ≥ 1 = 3 − 2, so Proposition A.5(iii) (with b ↔ r
symmetry) yields d¯(a,b,c) (A) ≤ d¯(a+c,b) (A) ≤ per(A); if a + c = 2b and b > c, then d = 0 = m − 3, so
Theorem 1.2(b) cascades (a, b, c) unconditionally to two-row partitions and per(A); and if a = b = c
(3)
is odd, then r = b = b+3−3 with b odd, so Proposition A.5(ii) gives Rt (b; b, b) ≤ 1 for all 0 ≤ t ≤ b
and hence d¯(b,b,b) (A) ≤ d¯(2b,b) (A) ≤ per(A). Since the even rectangles (2, 2, 2) (n = 6) and (4, 4, 4)
13


(n = 12) lie inside Pate’s published unconditional resolution of n ≤ 13 [14], (6, 6, 6) at n = 18
(p(18) = 385) is the unique minimal open three-row partition.

5.1

Cone-Collapse Ablation and Higher-t Swap Mechanism

To isolate what closes even three-row rectangles, we first ablated (4, 4, 4) at n = 12 and then scaled
the same elementary t-swap cone to n = 18 via vectorized cycle-splicing tensors M (p,q,t) [ρp , ρq , ρn ].
At n = 18, solving the dual LP max x(6,6,6) subject to dG (x) ≥ 0 (normalized by x(18) = 1) reveals
a crisp three-stage collapse (Figure 2(a)):
• Base cone (A1 + Btriv + Bsgn + Etswap (t = 2), 16,359 generators): max x(6,6,6) =
1.1054337376 > 1 (even with all-n upper bounds xµ ≤ 1 imposed!).
• Adding Etswap (t = 3) (18,184 generators): max x(6,6,6) drops sharply to 1.0185519749.
• Adding Etswap (t = 4, 5) (18,775 generators): max x(6,6,6) = 1.0000000000, not only under
all-n bounds, but even purely unconditionally with zero upper bounds on any non-trivial
partition (‘[PURE]‘).
Notably, neither compound-matrix plethysms sµ [ed ], sµ [hd ] nor S9 × S9 tensor products (W3 ) are
required: pure elementary t-swaps up to t = 5 suffice to close (6, 6, 6) completely.

5.2

Exact-Q Dixon Certification and Proof of Theorem 1.3

Proof of Theorem 1.3. From the interior-point dual optimum of the pure n = 18 elementary tswap cone, primal simplex vertex extraction isolates a non-degenerate square basis of 384 active
generators matching the 384 non-trivial irreducible representations of S18 :
181 of Btriv ,

58 of Bsgn ,

14 of A1 ,

131 of Etswap (51 at t = 2, 23 at t = 3, 27 at t = 4, 30 at t = 5).
We re-evaluate every one of these 384 generators from scratch in exact integer/rational arithmetic
(exact bitmask Murnaghan–Nakayama characters, exact integer cycle-splicing tensors, exact ratio(2)
nal Rt values, and exact Littlewood–Richardson products), verify the identity-matrix zero-sum
P
check ν⊢18 ck,ν fν = 0 on each generator, and solve the resulting 384 × 384 rational linear system
P384
k=1 yk ck,ν fν = −δν,(6,6,6) (ν ̸= (18)) exactly over Q in 0.64 s via Dixon p-adic lifting [2].
The resulting rational weight vector y = (y1 , . . . , y384 ) ∈ Q384 satisfies yk > 0 strictly for all
k = 1, . . . , 384 (mink yk ≈ 1.724 × 10−16 , maxk yk ≈ 4.806 × 10−1 ). Because each generator has
zero trace sum, enforcing exact equality −δν,(6,6,6) across all 384 non-trivial irreps automatically
forces the coefficient of d¯(18) (A) = per(A) to equal +1 identically, with zero Schur slacks on every
other partition of 18. By Proposition 2.2, each Gk (A) ≥ 0 on PSD18 , establishing (8).
Finally, for any 1 ≤ n ≤ 23, an even three-row rectangle (2k, 2k, 2k) ⊢ n satisfies 6k = n ≤ 23,
forcing k ∈ {1, 2, 3} (formalized as three_row_even_rects_le_23 in LiebAllMStepped.lean).
Combining (2, 2, 2) and (4, 4, 4) [14], (6, 6, 6) (proved above), all odd rectangles and off-diagonal
three-row shapes (Proposition A.5), and all non-rectangular diagonal three-row shapes (Theorem 1.2(b) at m = 3), every three-row partition of every order n ≤ 23 satisfies (1).

6

Complete Unconditional Resolution of Order n = 17

Order n = 17 has p(17) = 297 partitions and zero even three-row rectangles (6 ∤ 17). Our
elementary t-swap cone resolves every remaining partition of 17 purely unconditionally, without
invoking any lower-order (n ≤ 16) induction generator.
Proof of Theorem 1.4. Partition the 297 partitions of 17 into three disjoint sets:
14


(a) Collapse of the (6, 6, 6) Dual Barrier at n = 18
1.125

B_triv
(3-block triv)

1.105434

Dual LP optimum max x(6, 6, 6)

(b) Anatomy of Pure (6, 6, 6) Identity (n = 18)
181 (47.1%)

1.100
1.075

E_tswap
(t = 2. . 5)

131 (34.1%)

1.050
1.018552

1.025
1.000

1.000000
(EXACT ℚ)

B_sgn
(3-block sgn)

58 (15.1%)

A1
(1-swap)

0.975

E_tswap by swap order t:
t = 2: 51, t = 3: 23, t = 4: 27, t = 5: 30

14 (3.6%)

0.950
Base (t ≤ 2
+ Btriv/sgn)

+ Etswap
(t = 3)

0

+ Etswap
(t = 3, 4, 5)
[PURE ℚ]

50

100

150

200

Number of strictly positive exact-ℚ generators (K = 384, 0 slacks)

Figure 2: (a) Three-stage collapse of the dual barrier for (6, 6, 6) at n = 18 from 1.105434 (t ≤ 2)
to 1.018552 (t ≤ 3) to exact 1.000000 (t ≤ 5, pure unconditional). (b) Family composition of the
384 strictly positive exact-Q elementary t-swap generators in the zero-slack identity (8).
1. Trivial partition (1): (17), where d¯(17) (A) = per(A).
2. Analytic theorems (70, itemized in Appendix B): Every λ ⊢ 17 covered exclusively by
published classical theorems and the self-contained theorems proved in this paper: 8 two-row
and 9 two-column partitions [9], 13 hooks [5], 23 three-row partitions (every three-row partition
of 17 has a + c ̸= 2b since 3 ∤ 17, and hence is resolved by Proposition A.5(iii)), 11 equal-middle
partitions with m ≥ 4 satisfying d ≥ m − 2 or (m = 4, d ≤ −2) (Proposition A.5(iii)), and
5 equal-middle partitions with m ∈ {4, 5} resolved by Theorem 1.2(b). A single partition
of 17 falls on the (k = 1, b even, d = m − 4) boundary, namely λ = (6, 25 , 1) (m = 7, b =
2, r = 5, s = 1 in the rectangular block (26 ) ⊠ (5)), which lies strictly below the m = 7 single(7)
block threshold since direct evaluation of (2) gives R1 (1; 2, 5) = 1 − 12/10 = −1/5 < 1
(7)
and R2 (1; 2, 5) = 1 − 12/5 = −7/5 < 1. By Proposition A.5(i), the nonnegative weights
(7)
(7)
wt = πt (1 − Rt (1; 2, 5)) > 0 (t = 1, 2) yield d¯(6,25 ,1) (A) ≤ d¯(7,25 ) (A); the s = 0 top branch
(7, 25 ) is a six-row equal-middle partition with d′ = 7 + 2 − 4 = 5 ≥ 6 − 2 = 4, which cascades
unconditionally to per(A) by Proposition A.5(iii).
3. Pure exact-Q zero-slack identities (226): On the pure elementary t-swap cone of S17
(12,036 generators across A1 , Btriv , Bsgn , and Etswap with t ∈ {2, 3, 4}; zero n ≤ 16 induction),
every one of the 226 remaining partitions achieves dual LP optimum 1.00000000. Extracting
a primal simplex vertex basis and applying Dixon p-adic lifting [2] produces 226 exact rational
certificates (deposited as data/exact_certs_n17.json.gz, 11.8 MB compressed / 34.61 MB
uncompressed) satisfying
per(A) − d¯λ (A) =

Kλ
X

yλ,k Gλ,k (A)

(yλ,k ∈ Q>0 )

k=1

with Kλ = 296 for 217 partitions, Kλ = 295 for 9 partitions, and zero Schur slacks across all
226 certificates. Across all 226 certificates (66,887 total generator occurrences), family shares
are 47.5% Btriv (31,754), 28.6% Etswap (19,113: 7,056 at t = 2, 5,511 at t = 3, 6,546 at t = 4),
17.3% Bsgn (11,558), and 6.7% A1 (4,462).
The three sets are pairwise disjoint and exhaust all 297 partitions of 17 (1 + 70 + 226 = 297).

15


(a) Complete Unconditional Resolution of n = 17 (297/297)
226 / 297
(76.1%)

200

150

100

71 / 297
(23.9%)

50

0
All-n Analytic
Theorems (+ triv)

(b) Lieb (1966) Unconditional Order Frontier
Maximum Unconditionally Resolved Order n

Partitions of n = 17

250

226 Pure Exact-ℚ Identities:
• Active gens/cert: 295–296 (0 slacks)
• B_triv: 47.5%, E_tswap: 28.6%
• B_sgn: 17.3%, A1: 6.7%

25

n ≤ 23

20

n ≤ 15

15

n ≤ 17

n ≤ 16

n ≤ 13

10

Pure Exact-ℚ
(0 slacks, t ≤ 4)

5

n≤4

0
Lieb
(1966)

Pate
(1999)

Li
(2026)

AIRR
(2026)

This Work
(Full n)

This Work
(3-Row n)

Figure 3: (a) Complete unconditional partition budget for n = 17 (297/297 partitions: 71 analytic/trivial plus 226 self-contained zero-slack pure exact-Q identities). (b) Unconditional order
frontier of Lieb’s 1966 permanental dominance conjecture from n ≤ 4 [9] through n ≤ 13 [14],
n ≤ 15 [8], n ≤ 16 [4], to n ≤ 17 (all partitions) and n ≤ 23 (all three-row partitions) in this work.

7

Formal Verification, Zero-Float Audit, and Reproducibility

To prevent any gap between symbolic derivations, computational certificates, and machine-checked
proofs, we separate and transparently document every verification artifact in Table 1.
Honest Scope Distinction. In LiebAllMStepped.lean, the universal algebraic core of Theorem 1.1 (bivariate Pochhammer collapse, falling-factorial ∆a0 calculus, the full cleared-denominator
term-by-term Pascal shift rhs_delta_a0_universal, and the uniqueness-by-anchor induction
engine conj35_uniqueness_by_anchor) and the invariant/cascade arithmetic of Theorems 1.2
and 1.3 are formally proved for all integer parameters in constructive Init-only Lean 4.36.0.
The representation-theoretic identification of e(bm−2 ,c) e(r) St with the Howe (GL2 , GLm ) Fischer
inner product (Lemma 3.1), the Dual Hahn orthogonality and PSD positivity of t-swap generators
(Propositions 2.2 and A.5), and the m = 3 Mackey anchor (Theorem A.4) are proved analytically
in prose in Sections 2–4 and Appendix A, and cross-checked directly against exact Sn character
traces in verify_zero_float.py. The 227 finite-order exact-Q certificates (1 at n = 18 and 226
at n = 17) are certified in exact rational arithmetic by verify_zero_float.py rather than inside
the Lean kernel.

8

Open Frontier

Three concrete open problems stand at the new frontier established by this paper:
1. Next even three-row rectangle (8, 8, 8) at n = 24 and all-k even rectangles (2k)3 : Our
ablation at n = 12 and n = 18 shows that elementary t-swaps up to t = 2k − 1 suffice for
k = 2, 3 without any plethysm or tensor-product generators; determining whether an explicit
multi-block t-swap construction closes (2k, 2k, 2k) for all k ≥ 1 would complete 100% of threerow Lieb [9].
2. Four-row single-step even-b boundary (b + 1, b, b, b − 1) (b ≥ 10 even): Resolving this
sharp post-phase-transition family requires coupling at least two blocks (going beyond singleblock Dual Hahn orthogonality).
3. Two-step Ghost-Mode Annihilation (a, b, c) ⊠ (r): Extending Theorem 1.1 to two-step
left blocks (a, b, c) would open general (non-equal-middle) four-row shapes (a′ , b′ , c′ , d′ ) to all-n
analytic resolution.
16


Table 1: Complete verification and reproducibility ledger for the archival artifacts deposited with
this manuscript.
Artifact / Component

Scope Verified

Engine / Axioms

Result

LiebAllMStepped.lean

21 universal theorems: rfNat_chu_
vandermonde,
fischer_bivariate_collapse,
rhs_delta_a0_universal,
conj35_uniqueness_by_anchor,
all_m_cascade_invariant,
three_row_even_rects_le_23

Lean 4.36.0 (Init-only,
-Dwarning
AsError=true; only
propext, Quot.sound)

21/21
PASS
(0
sorryAx,
0
Classical.choice, 0
ofReduceBool)

verify_zero_float.py
(Checks 1–3)

AST zero-float audit; 625 collapse
cases; 10,000 ∆a0 cases; 25 direct
Sn traces (m = 4, 5); 168 all-m
Ghost-Mode exact convex
decompositions; witness
(4)
R9 (9; 10, 10) = 11/10

Standalone Python
int/Fraction (0
floats, 0
NumPy/SciPy)

PASS (100% exact)

exact_cert_
666_n18.json
(Check 4)

Pure 384-gen exact-Q identity (8)
for (6, 6, 6) ⊢ 18 across all 385
irreps of S18

Standalone exact
bitmask MN + cycle
splicing + LR over Q

PASS (75.0 s; 0 residual, 0 slacks)

exact_certs_
n17.json.gz (Check 5)

Complete order n = 17 (297/297
partitions: 1 triv + 70 all-n + 226
pure exact-Q identities)

Standalone exact
bitmask MN + cycle
splicing + LR over Q

PASS
226/226
slacks)

A

(173.1 s;
exact,
0

Self-Contained Proofs of the Rectangular Dual Hahn Law, the
m = 3 Anchor, and the Contraction Cascade

To ensure this paper is completely self-contained without logical dependence on unrefereed
preprints, we supply full proofs of every foundational ingredient invoked in Sections 3–6.

A.1

Rectangular Dual Hahn Eigenvalue Law

Proposition A.1 (Rectangular Dual Hahn Eigenvalue Law). For every m ≥ 2, b ≥ 1, r ≥ 1,
L := (m − 1)b, 0 ≤ s ≤ q := min(b, r), and 0 ≤ t ≤ q, the averaged t-swap operator e(bm−1 ) e(r) St
S

m−1 )

acts on the unique Pieri constituent V λs (λs = (b + r − s, bm−2 , s)) of IndSL+r
(V (b
L ×Sr

⊠ 1r ) by


(m)
(m) (m)
(m)
the scalar µt (s) = αt Rt (s; b, r), where αt = bt / Lt and e(bm−1 ) e(r) St = 0 for t > b.

Proof. Fix any subset A ⊂ BL = [L] of size t, and let eSA := t!1 π∈SA π. By Frobenius reciprocity
m−1 ) S
m−1 )
m−2 , b−t)
∼
and Pieri’s rule, (V (b
) A = eSA V (b
⊠ 1SA for 0 ≤ t ≤ b and vanishes for
= V (b
t > b (every box of a horizontal strip removed from the rectangle (bm−1 ) lies in row m − 1). Since
m−1 ) S
eσt = (e(bm−1 ) eSA )σt e(r) , this gives eSt = 0 for t > b. On (V (b
) A , the transposition sum
TBL \A,A = CSL − CSL−t − CSt acts by the content difference Cstrip (t) = c(bm−1 ) − c(bm−2 , b − t) −
c(t) = t(b − t − m + 2).
P
P
Now let Tcross := u∈BL v∈BR (u, v) = CSL+r − CSL − CSr , which acts on eV λs by τ (s) :=
c(λs ) − c(bm−1 ) − c(r) = br − s(b + r + m − 1 − s). Fix a canonical t-swap σt exchanging A ⊂ BL
with B ⊂ BR , and compute eTcross St = AvgSL ×Sr (eTcross σt ) by partitioning BL × BR into five
disjoint buckets:
P

(i) u ∈ BL \ A, v ∈ BR \ B: (u, v)σt is a (t + 1)-swap, contributing (L − t)(r − t) eSt+1 .
(ii) u ∈ A, v = σt (u): (u, v)σt is a (t − 1)-swap, contributing t eSt−1 .
(iii) u ∈ A, v ∈ B \ {σt (u)}: setting u′ := σt (v) ∈ A′ := A \ {u} and v ′ := σt (u) ∈ B \ {v} gives
(u, v)σt = (v, v ′ )σA′ ,B ′ (u, u′ ), where B ′ = B \ {v ′ } and σA′ ,B ′ is a (t − 1)-swap with e(r) (v, v ′ ) =
e(r) . Fix u ∈ A and factor the H := SBL × SBR average through its subgroup HA′ ,B ′ :=
17


SBL \A′ × SA′ × SB ′ × SBR \B ′ , averaging first over the normal factor K := SBL \A′ (which
commutes with e and σA′ ,B ′ and acts transitively on the L − t + 1 elements of BL \ A′ while
P
1
fixing A′ ): AvgK u′ ∈A′ eσA′ ,B ′ (u, u′ ) = L−t+1
eσA′ ,B ′ TBL \A′ ,A′ . Since eσA′ ,B ′ = eσA′ ,B ′ eSA′ ,
TBL \A′ ,A′ acts by Cstrip (t − 1) = (t − 1)(b − t − m + 3), and summing over all t choices
of u ∈ A yields t(t−1)(b−t−m+3)
eSt−1 . Combining (ii) and (iii) with L = (m − 1)b yields
L−t+1
b−t+1
t(t + m − 2) L−t+1 eSt−1 .
(iv) u ∈ BL \ A, v ∈ B: (u, v)σt = σt (u, σt (v)), summing to eσt TBL \A,A and contributing
Cstrip (t) eSt = t(b − t − m + 2) eSt .
(v) u ∈ A, v ∈ BR \ B: (u, v)σt = σt (σt (u), v), absorbed by e(r) to contribute t(r − t) eSt .
(m)

Evaluating the resulting three-term operator identity on eV λs gives τ (s)µt (s) = (L − t)(r −
(m)
(m)
(m)
b−t+1 (m)
t)µt+1 (s) + [t(r − t) + t(b − t − m + 2)]µt (s) + t(t + m − 2) L−t+1
µt−1 (s) with µ0 (s) = 1. At
(m)

s = 0 (τ (0) = br), induction on t yields αt

(m)

= µt

(0) =

b L
t / t .

(m)

Dividing by αt

shows that

(m)
(m)
Rt (s) := µt (s)/αt satisfies the Dual Hahn difference equation

(r − t)(b − t) Rt+1 (s) − Rt (s) + t(t + m − 2) Rt−1 (s) − Rt (s) = −s(b + r + m − 1 − s) Rt (s)


(m)

with R0 (s) = 1, whose unique solution on 0 ≤ t ≤ q is the 3 F2 (1) polynomial Rt
Section 9.6].

A.2

(s; b, r) in (2) [7,

The k-Box Top-Branch and m = 3 Stepped Multi-Branch Anchor

Lemma A.2 (k-Box Top-Branch Mackey Identity for All m ≥ 3). For every m ≥ 3, b ≥ c ≥ 0
(k = b − c), r ≥ 1, 0 ≤ s ≤ min(c, r), and 0 ≤ t ≤ min(b, r), the top branch j = 0 of (bm−2 , c) ⊠ (r)


(m)
(m)
(m)
(m)
(m)
satisfies αt = µt (0, 0) = bt / Lt and µt (0, s)/αt = Rt (s; b, r).
Proof. Set Lrect := (m − 1)b = L + k, nbig := Lrect + r, Brect := [Lrect ], BR := [Lrect + 1, nbig ], and
Sn

big
λ0,s ⊠
λ0,s := (b+r−s, bm−3 , c, s) ⊢ L+r. Evaluate T := TrU2 (e(bm−1 ) e(r) σt ) on U2 := IndSL+r
×Sk (V
1k ) in two ways, where σt swaps A ⊂ Brect with B ⊂ BR (|A| = |B| = t).
Way 1 (Pieri expansion). Among the rectangular Pieri summands λ̃s′ = (b + r − s′ , bm−2 , s′ )
of (bm−1 ) ⊠ (r), the skew diagram λ̃s′ /λ0,s is a horizontal strip of size k if and only if s′ = s (adding
k boxes to row m − 1). By Proposition A.1,

T = f(bm−1 )

b
t

(m)

Lrect 
t

Rt

(s; b, r).

Way 2 (Mackey restriction). By the induced-character formula,
T =

f(bm−1 ) X
Lrect ! r! K⊂[n

m−1 )

X

χ(b


(h1 ) χλ0,s (h1 × h2 )σt

big ] h1 ∈SBrect , h2 ∈SBR

|K|=k


[nbig ]\K

.

(h1 ×h2 )σt (K)=K

For any k-subset K with K1 := K ∩ Brect (|K1 | = p1 ) and K2 := K ∩ BR (|K2 | = p2 =
k − p1 ), set L′ := Brect \ K1 . Averaging the inner sum over left shifts (x1 × x2 ) ∈ SL′ ×
m−1 )
m−1 ) S
m−2 , c+p )
2 ⊠ 1
SK1 projects V (b
|SL′ ×SK1 onto (V (b
) K1 ∼
= V (b
SK1 . The resulting trace
λ
m−2
m−3
0,s
on V
vanishes unless (b
, c + p2 ) ⊂ λ0,s = (b + r − s, b
, c, s), forcing c + p2 ≤ c
and hence p2 = 0. Thus only
K
⊂
B
contributes.
Then
(h
rect
1 × h2 )σt (K) = K forces
−t
K ∩ A = ∅ (leaving Lrect
choices
of
K
⊂
B
\
A)
and
h
=
h′1 × h′′1 ∈ SBrect \K × SK .
rect
1
k
On SL × Sk ,

f(bm−1 ) P
m−1 )
χ(b
(h′1 h′′1 )h′1 =
h′1 ,h′′
Lrect !
1

on V λ0,s cancels f(bm−2 ,c) and gives

f(bm−1 )

(

Lrect
k

)

(m)

µt

(

f(bm−1 )
Lrect
f(bm−2 ,c)
k

)

e(bm−2 ,c) , whose trace against e(r) σt

(0, s). Summing over all
18

Lrect −t
subsets K yields
k


T = f(bm−1 )

−t
(Lrect
) (m)
(Lt) (m)
(m)
k
µ (0, s). Equating Ways 1 and 2 gives µt (0, s) =
µt (0, s) = f(bm−1 ) Lrect
Lrect
( t ) t
( k )


(bt) (m)
(m)
R (s; b, r); setting s = 0 yields αt = bt / Lt .
(Lt) t

Lemma A.3 (Telescoping Dual Hahn Contiguous Identities). For all integers M ≥ 3, B ≥ 1, R ≥
(M )
1, 0 ≤ s ≤ min(B, R), and 0 ≤ u ≤ min(B, R) (with Ru (s; B, R) := 0 whenever u > min(B, R)
or u < 0 or s > min(B, R)):
!

!

B
B R − u (M )
Ru (s; B, R − 1)
Ru(M ) (s; B, R) −
R
u
u
B − s B − 1 (M +1)
−
Ru−1 (s; B − 1, R − 1) = 0,
R
u−1
!

(16)

B
B − 1 (M )
Ru(M ) (s + 1; B, R) −
Ru (s; B − 1, R)
u
u
!

!

B + M − 2 − s B − 1 (M +1)
Ru−1 (s; B − 1, R − 1) = 0,
+
R
u−1
!

(17)

where (17) assumes s < B. Adding (16) and (17) yields the five-term contiguous identity
B
u

!

Ru(M ) (s; B, R) + Ru(M ) (s + 1; B, R) −

R − u (M )
Ru (s; B, R − 1)
R


B − 1 (M )
M − 2 B − 1 (M +1)
−
Ru (s; B − 1, R) +
Ru−1 (s; B − 1, R − 1) = 0.
R
u
u−1
!

!

Proof. Set L0 := B + R + M − 1. Expanding (2) via

(18)

B  (−u)(d)
B−d
B  (M )
u (−B)(d) = u−d gives u Ru (s; B, R) =

 s (L0 −s)d

d B−d
d≥0 (−1) u−d

.
Proof of (16). Since (B − 1) + (R − 1) + (M + 1) − 1 = L0 − 1, (R − d)/(R)d+1 = 1/(R)d , and
(R − u)/(R(R − 1)d ) = (R − u)/(R)d+1 , substituting (L0 − s)d = (L0 − 1 − s)d + d(L0 − 1 − s)d−1
into the first term rewrites the left-hand side of (16) as

P

d

(R)d


X (−1)d s n
d

(R)d+1
d≥0
+

(R − d) − (R − u)

X (−1)d d
d≥1

!
 B−d

(R)d

s
d

u−d

B−1−d o
− (B − s)
(L0 − 1 − s)d
u−1−d
!

!

B−d
(L0 − 1 − s)d−1 .
u−d

B−1−d
B−1−d
s
Using (u −d) B−d
u−d = (B − d) u−1−d , the curly bracket equals (s − d) u−1−d , and d (s − d) =
s
(d + 1) d+1 . Shifting d 7→ d + 1 in the second sum cancels the first sum term-by-term identically
to 0.
Proof of
(17). Since B + R
+M −1−
(s + 1) = (B − 1) + R + M − 1 − s = L0 − 1 − s, applying
s+1
s
s
B−d
B−1−d
B−1−d
=
+
and
−
=
d
d
d−1
u−d
u−d
u−1−d converts the difference of the first two terms
of (17) into


! !
X (−1)d B − 1 − d
s
d≥0

(R)d

u−1−d

d

!
X (−1)d B − d

(L0 − 1 − s)d +

d≥1

(R)d

u−d


!

s
(L0 − 1 − s)d .
d−1

Re-indexing the third term by d′ = d − 1 combines with the second sum via (L0 − 1 − s)d − (B +
M − 2 − s)(L0 − 1 − s)d−1 = (R − d + 1)(L0 − 1 − s)d−1 ; cancelling (R − d + 1)/(R)d = 1/(R)d−1
telescopes identically against the first sum to 0.

19


Theorem A.4 (m = 3 Stepped Multi-Branch Dual Hahn Anchor). For every b ≥ c ≥ 0 (k = b−c),
r ≥ 1, 0 ≤ j ≤ min(k, r), 0 ≤ s ≤ min(c, r − j), and 0 ≤ t ≤ min(b, r), the m = 3 specialization of
(3)
(3)
(3)
(3) holds unconditionally: µt (j, s)/αt = Rstep (t; b, c, r; j, s).
b c, r; t; j, s) for the right-hand side of (3) at m = 3 and R(b, c, r; t; j, s) :=
Proof. Write R(b,
(3)
(3)
b by induction on n := b + c + r ≥ 1.
µt (j, s)/αt . We prove R = R
b = 1. For c = b (k = 0, j = 0), both equal R(3) (s; b, r)
Step 1 (Base cases). For r = 0, R = R
t
(2)
by Proposition A.1. For c = 0 (k = b, s = 0), (b) ⊠ (r) has R(b, 0, r; t; j, 0) = Rt (j; b, r) by
Proposition A.1, while Sheppard’s terminating 3 F2 (1) transformation [1] gives
b 0, r; t; j, 0) =
R(b,

b−j 


(2)
−j, −t, j−b−r−1
−j, −t, b−j+1
t
;
1
= Rt (j; b, r).
;
1
=
F
F

3 2
3 2 b−j−t+1, −r
−r, −b
b
t
(3)

Furthermore, at j = 0 (arbitrary k ≥ 0), Lemma A.2 proves R(b, c, r; t; 0, s) = Rt (s; b, r) =
b c, r; t; 0, s) for all 0 ≤ s ≤ min(c, r).
R(b,
Step 2 (Six-term one-box Mackey identity for R). Assume b > c ≥ 1 (k = b − c ≥ 1),
r ≥ 1, 0 ≤ j ≤ min(k, r − 1), and 0 ≤ s ≤ min(c, r − 1 − j). Set L := b + c, λ := (b + r − 1 − j −
S
s, c + j, s) ⊢ L + r − 1, and U := IndSL+r
(V λ ⊠ 11 ), and evaluate T := TrU (e(b,c) e(r) σt ) in
L+r−1 ×S1
two ways:
• Way 1 (Pieri addition of 1 box to λ): Adding 1 box to λ produces a summand of (b, c) ⊠ (r) in
at most three ways: row 1 (always, giving
(j, s)),row 2 (iff j < k, giving (j + 1, s)), and row 3

(iff s < c, giving (j, s + 1)). Thus T / f(b,c) bt / Lt equals
R(b, c, r; t; j, s) + 1j<k R(b, c, r; t; j + 1, s) + 1s<c R(b, c, r; t; j, s + 1).
• Way 2 (One-box fixed-point Mackey restriction): By the induced-character formula,
T =

X
X
f(b,c) L+r
L! r! i=1 h ∈S , h ∈S
1

BL

2


χ(b,c) (h1 ) χλ (h1 × h2 )σt


[L+r]\{i}

.

BR

(h1 ×h2 )σt (i)=i

A fixed point i of (h1 × h2 )σt cannot lie in A ∪ B (since σt exchanges A ↔ B while h1 × h2
preserves BL and BR ). Two cases remain:
(i) i ∈ BR \ B (r − t choices): here h2 ∈ SBR \{i} ∼
= Sr−1 , replacing e(r) by 1r e(r−1) and yielding
(bt)
r−t
r f(b,c) (L) R(b, c, r − 1; t; j, s).
t
(ii) i ∈ BL \ A (L − t choices): here h1 ∈ SBL \{i} ∼
= SL−1 . Because m = 3, branching splits
χ(b,c) |SL−1 = χ(b,c−1) + χ(b−1,c) into only two two-row corners, so
f(b,c) X
L! h ∈S
1

L−1

f(b,c)
1
1
χ(b,c) (h1 ) h1 =
e(b,c−1) +
e
.
L
f(b,c−1)
f(b−1,c) (b−1,c)
!

′

(bt )
Taking TrV λ (· e(r) σt ) on each summand yields f(b′ ,c′ ) L−1
R(b′ , c′ , r; t; j ′ , s′ ), cancelling
( t )


f(b′ ,c′ ) identically. Summing over the L − t choices of i, dividing by f(b,c) bt / Lt , and using
′
 L−1
(bt )
L−t L
/
=
1
gives
R(b′ , c′ , r; t; j ′ , s′ ). Matching λ = (b + r − 1 − j − s, c + j, s)
t
L t
(bt)
gives (j ′ , s′ ) = (j + 1, s) for (b′ , c′ ) = (b, c − 1) (weight 1, valid iff s < c) and (j ′ , s′ ) = (j, s)
for (b′ , c′ ) = (b − 1, c) (weight b−t
b , valid iff j < k).

20


Equating Ways 1 and 2 establishes the exact six-term identity
R(b, c, r; t; j, s) + 1j<k R(b, c, r; t; j + 1, s) + 1s<c R(b, c, r; t; j, s + 1)
r−t
b−t
=
R(b, c, r − 1; t; j, s) + 1s<c R(b, c − 1, r; t; j + 1, s) + 1j<k
R(b − 1, c, r; t; j, s).
r
b
(19)
b
Step 3(Explicit algebraic verification that R satisfies (19)). Multiply LHS−RHS
of (19)


b by b and set M := 3 + p, B := b − j, R′ := r − p, u := t − p, and Cp := (−1)p j k−j+p / r .
for R
t
p
p
p
′

p+1
r
r 
′
′ ′
′
p / p+1 = R′ . The two 1j<k terms share (k − j , b − j ) =


j
j
(k −j −1, B −1), so subtracting them via Pascal’s identity j+1
p − p = p−1 and shifting p 7→ p+1

r
r−1
and
Note that r−t
= RR−u
′
r p / p


Π2 :=

b b
b−1 b
R(b, c, r; t; j + 1, s) −
R(b − 1, c, r; t; j, s)
t
t

gives

!

=

j+1
X

!

j
p−1

(−1)p

p=1
j
X

=−

j
p

(−1)

p

p=0

k−j−1+p
p

!

!

k−j+p
p+1

! B−1
t−p
r
p

(3+p)

Rt−p (s; B − 1, r − p)

! B−1

(M +1)
u−1
′
r  Ru−1 (s; B − 1, R − 1).
p+1

Notice that Π2 = 0 automatically when j = k (since
We now check both cases of s explicitly:

p 
p+1 = 0), so 1j<k Π2 = Π2 unconditionally.

b c − 1, r; t; j + 1, s), we have k ′ − j ′ = (k + 1) − (j + 1) = k − j and
• Case s < c: In − bt R(b,


j 
j 
′
′
b − j = B − 1. Splitting j+1
= pj + p−1
and shifting p 7→ p + 1 in the p−1
tail gives
p


j

X
b b
B − 1 (M )
−
R(b, c − 1, r; t; j + 1, s) = −
Cp
Ru (s; B − 1, R′ )
t
u
p=0
!

j
X

+

(−1)

p

p=0

j
p

!

k−j+p+1
p+1

Adding Π2 to the second sum uses
producing +
RHS) yields

Pj

j
X

B
u

p=0

(

Cp

!

! B−1

(M +1)
u−1
′
r  Ru−1 (s; B − 1, R − 1).
p+1


k−j+p+1
− k−j+p
=
p+1
p+1

 (M +1)

M −2 B−1
p=0 Cp R′
u−1 Ru−1

k−j+p
M −2
and 1r = Rp+1
= R
,
′ r
′ r
p
()
()
( )
p+1

p

!

Ru(M ) (s; B, R′ ) + Ru(M ) (s + 1; B, R′ ) −

R′ − u (M )
Ru (s; B, R′ − 1)
R′


B − 1 (M )
M − 2 B − 1 (M +1)
−
Ru (s; B − 1, R′ ) +
Ru−1 (s; B − 1, R′ − 1)
R′
u−1
u
!

p

b
t (LHS −

(s; B − 1, R′ − 1). Collecting all six terms of

)

!

= 0,

where every summand vanishes identically by (18) of Lemma A.3.
k−j+p
• Case s = c: Here 1s<c = 0 and k − j = b − c − j = B − s, so k−j+p
= B−s
and
p+1
p+1
p
k−j+p
k−j+p

( p+1 )
( p )
= B−s
in Π2 . Collecting all remaining terms of bt (LHS − RHS) yields
r
R′
(p+1
)
(pr)


j
X
p=0

(

Cp

!

!

B
B R′ − u (M )
Ru(M ) (s; B, R′ ) −
Ru (s; B, R′ − 1)
u
u
R′

B − s B − 1 (M +1)
−
Ru−1 (s; B − 1, R′ − 1)
R′
u−1

)

!

where every summand vanishes identically by (16) of Lemma A.3.
21

= 0,


b satisfies (19) identically in all cases.
Thus R
Step 4 (Unique inductive sweep and boundary cases). By the induction hypothesis on
b
n = b + c + r, all three right-hand-side terms of (19) (which lie at size n − 1) satisfy R = R.
(3)
b
Moreover, Lemma A.2 establishes R(b, c, r; t; 0, s) = Rt (s; b, r) = R(b, c, r; t; 0, s) for every
0 ≤ s ≤ min(c, r). Sweeping s downwards from min(c, r) to 0:

• At the extreme boundary s = r (when r ≤ c), the only valid index is j = 0, already established
by Lemma A.2.
• For every s < min(c, r) + 1 with s < r, sweep j upwards from 0 to min(k, r − s) − 1: at every
step both j < k and j + s ≤ r − 1 hold strictly (including the boundary j + 1 = r − s, reached
uniquely from (j, s) with j + s = r − 1), and whenever s < c the (j, s + 1) term has already
been determined at the previous s-level (with j + (s + 1) ≤ r). Hence (19) solves uniquely at
b c, r; t; j + 1, s), completing the induction.
every step for R(b, c, r; t; j + 1, s) = R(b,

A.3

Rectangular Dual Hahn Orthogonality and Contraction Bound

Proposition A.5 (Rectangular Dual Hahn Orthogonality and Contraction Bound). For m ≥ 2,
(m)
b ≥ 1, r ≥ 1, the polynomials Rt (s; b, r) in (2) satisfy:
(m)

(i) Orthogonality: With πt

:= bt

 r

t /

t+m−2
on t ∈ {0, . . . , min(b, r)},
t

min(b,r)
(m)

X

πt

(m)

Rt

(m)

(s; b, r) Rt

(s′ ; b, r) = δs,s′ ∥Rs(m) ∥2π(m) ,

∥Rs(m) ∥2π(m) > 0.

t=0

(ii) Exact s = b Evaluation and Contraction: At s = b, the 3 F2 (1) series reduces by cancelling
(−b)(d) in numerator and denominator to the terminating 2 F1 (1) (Vandermonde) sum:
(m)
Rt (b; b, r) = 2 F1

−t, −r − m + 1
;1
−r

!

In particular, whenever r ≥ b + m − 2, we have

t+m−2
(m − 1)(t)
t
t
.
=
(−1)
=
r
(−r)(t)
t


t+m−2
t

≤

r
t

(20)

for all 0 ≤ t ≤ b, so

(m)
|Rt (b; b, r)| ≤ 1 for every 0 ≤ t ≤ b. Moreover, when r = b + m − 3 and b is odd,

(m)
t+m−2
≤ rt holds for all 0 ≤ t ≤ b − 1, while at t = b (odd) we have Rb (b; b, b + m − 3) =
t
b+m−3
( b−1 )
(m)
− b+m−2
m−2 · (b+m−3) < 0 < 1. Hence Rt (b; b, r) ≤ 1 for all 0 ≤ t ≤ b in both regimes.
b

(iii) Unconditional Rectangular Lieb Cascade (d ≥ m − 2): For any equal-middle m-row
partition λ = (a, bm−2 , c) (a ≥ b ≥ c ≥ 1) with d = a + c − 2b ≥ m − 2, setting r := a + c − b =
b + d ≥ b + m − 2 places λ at branch s = c of (bm−1 ) ⊠ (r). By the positive-weight Ramanujan–
(m)
Krawtchouk expansion proved below, |Rt (s; b, r)| ≤ 1 holds for all 0 ≤ s, t ≤ b, so the
(m)
(m)
nonnegative weights wt = πt (1 − Rt (c; b, r)) ≥ 0 yield d¯λ (A) ≤ d¯(a+c,bm−2 ) (A) directly!
Since (a+c, bm−2 ) has (m−1) rows and invariant (a+c)+b−2b = a+c−b = b+d ≥ (m−1)−2,
induction on m yields d¯λ (A) ≤ per(A).
Proof. (i) This is the standard discrete orthogonality of Dual Hahn polynomials Rn (λ(x); γ, δ, N ) [7,
Section 9.6], evaluated at N = min(b, r), γ = m − 2, and δ = |r − b|.
(d) (−r−m+1)(d)
P
=
(ii) Setting s = b in (2) cancels (−s)(d) = (−b)(d) identically, leaving td=0 (−t) (−r)
(d) d!
 
 
(m−1)(t)
t t+m−2 / r by Chu–Vandermonde [1]. Writing t+m−2 / r = Qt−1 m−1+i (pair=
(−1)
(t)
i=0 r−t+1+i
t
t
t
t
(−r)

ing factor i with t − 1 − i), when r ≥ b + m − 2 and 0 ≤ t ≤ b we have r − t + 1 ≥ m − 1, so every
(m)
factor is ≤ 1 and |Rt (b; b, r)| ≤ 1. When r = b + m − 3 and t ≤ b − 1, r − t + 1 ≥ m − 1 again
holds term-by-term, while for t = b odd, (−1)b = −1 < 0 < 1.
22


(iii) Set d0 := r − (b + m − 2) ≥ 0 and define the trinomial polynomial
(m,b,r)
(z) :=
Pt

1
4t rt

!

X

i+j+k=t

b−t
i

d0
k

!

b
X
t+m−2
(m,b,r) u
(1 + z)2i+k 2k (4z)j =
Pt,u
z .
j
u=0

!

By the symmetric Krawtchouk generating function bs=0 sb Ks (u; 1/2, b)xs = (1−x)u (1+x)b−u and
the substitution z = (1−x)/(1+x) (under which 4−t (1+x)b (1+z)2i+k 2k (4z)j = (1+x)b−t−i (1−x)j ),
P
(m)
(m,b,r)
the expansion Rt (s; b, r) = bu=0 Pt,u
Ks (u; 1/2, b) is equivalent to


P

b
X
r X
b
b−t
(m)
Rt (s; b, r) xs =
t s=0 s
i
i+j+k=t

!

!

!

d0
k

!

t+m−2
(1 + x)b−t−i (1 − x)j .
j
!

To prove this identity, insert (2), rewrite b+r+m−1−s
= [y q ](1 + y)b+r+m−1−s , sum over s via the
q
binomial theorem, consolidate into [y t ], and apply the negative binomial series in p = t − q to
obtain


y −(r−t+1)
t
t
t+m−2
b−t
.
LHS = [y ] (−x) (1 + y)
(1 + x + y)
1+
x


Setting y = −xw cancels (−x)t and gives [wt ] (1−xw)t+m−2 (1+x−xw)b−t (1−w)−(r−t+1) . Applying
the formal Lagrange change of variable w = v/(1 + v) ([wt ]F (w) = [v t ]F (v/(1 + v))(1 + v)t−1 )
yields
t+m−2
b−t
LHS = [v t ] (1 + v)d0 1 + (1 − x)v
(1 + x) + v
,
whose trinomial expansion matches the right-hand side identically. Setting z = 1 gives
 r
P
(m,b,r)
(m,b,r)
= (b−t)+d0 +(t+m−2)
/ t = 1, and d0 ≥ 0 guarantees Pt,u
≥ 0. Since |Ks (u; 1/2, b)| ≤
u Pt,u
t
(m)

1, the triangle inequality gives |Rt (s; b, r)| ≤ 1 for all 0 ≤ s, t ≤ b whenever r ≥ b + m − 2
(and by b ↔ r symmetry whenever |b − r| ≥ m − 2). By orthogonality (i), the sum
Pb
(m)
(m)
(m)
/ {0, c}, is negative at s = c, and is
t=1 πt (1 − Rt (c; b, r))Rt (s; b, r) vanishes for every s ∈
positive at s = 0, yielding d¯(a,bm−2 ,c) (A) ≤ d¯(a+c,bm−2 ) (A). Since (a+c)+b−2b = b+d ≥ (m−1)−2,
induction on m proves d¯(a,bm−2 ,c) (A) ≤ per(A).

B

Itemized 70-Partition Analytic Ledger for n = 17 and Archival
Package Specification

Table 2 lists every one of the 70 analytically resolved partitions of n = 17 referenced in Theorem 1.4,
grouped by its exact proof source (relying exclusively on [9, 5] and the self-contained theorems
proved in this manuscript). Together with the trivial partition (17) and the 226 self-contained pure
exact-Q certificates in data/exact_certs_n17.json.gz, they exhaust all p(17) = 297 partitions
of 17.
Archival Verification Package. All machine-checked and exact-rational verification files
are deposited alongside this manuscript in the public archival record (verified by SHA-256 in
MANIFEST.sha256): lean/LiebAllMStepped.lean (Lean 4.36.0, compiled via lean -Dwarning
AsError=true lean/LiebAllMStepped.lean), src/verify_zero_float.py (standalone Python 3
using only standard-library int/Fraction arithmetic, executed via python3 src/verify_zero_
float.py), data/exact_cert_666_n18.json (334 KB, all 384 exact rational generator weights for
(6, 6, 6) ⊢ 18), data/exact_certs_n17.json.gz (11.8 MB gzip-compressed JSON, all 226 exact
rational certificates for n = 17), and data/exact_verification_summary.json.

23


Table 2: Complete itemized ledger of all 70 analytically resolved partitions of n = 17.
Class / Proof Source

Count

Explicit Partitions of n = 17

Two-row [9]

8

(16, 1), (15, 2), (14, 3), (13, 4), (12, 5), (11, 6), (10, 7), (9, 8)

Two-column [9]

9

(28 , 1), (27 , 13 ), (26 , 15 ), (25 , 17 ), (24 , 19 ), (23 , 111 ), (22 , 113 ), (2, 115 ),
(117 )

Hooks [5]

13

(15, 12 ), (14, 13 ), (13, 14 ), (12, 15 ), (11, 16 ), (10, 17 ), (9, 18 ), (8, 19 ),
(7, 110 ), (6, 111 ), (5, 112 ), (4, 113 ), (3, 114 )

Three-row (a + c ̸= 2b,
Prop. A.5(iii))

23

(14, 2, 1), (13, 3, 1), (13, 2, 2), (12, 4, 1), (12, 3, 2), (11, 5, 1), (11, 4, 2),
(11, 3, 3), (10, 6, 1), (10, 5, 2), (10, 4, 3), (9, 7, 1), (9, 6, 2), (9, 5, 3),
(9, 4, 4), (8, 8, 1), (8, 7, 2), (8, 6, 3), (8, 5, 4), (7, 7, 3), (7, 6, 4), (7, 5, 5),
(6, 6, 5)

Equal-middle m ≥ 4
(d ≥ m − 2 or m = 4, d ≤ −2,
Prop. A.5(iii))

11

(12, 2, 2, 1), (11, 2, 2, 2), (10, 3, 3, 1), (10, 23 , 1), (9, 3, 3, 2), (9, 24 ),
(8, 3, 3, 3), (8, 24 , 1), (7, 25 ), (6, 5, 5, 1), (5, 5, 5, 2)

Equal-middle m ∈ {4, 5}
Ghost-Mode (Thm. 1.2(b))

5

(8, 4, 4, 1), (7, 4, 4, 2), (7, 3, 3, 3, 1), (6, 4, 4, 3), (6, 3, 3, 3, 2)

Boundary (k = 1, b even)
direct check
(Prop. A.5(i)+(iii))

1

(6, 25 , 1) (R1 (1; 2, 5) = −1/5 < 1,
(7)
R2 (1; 2, 5) = −7/5 < 1 =⇒ d¯(6,25 ,1) ≤ d¯(7,25 ) ≤ per)

(7)

References
[1] W. N. Bailey. Generalized Hypergeometric Series. Cambridge University Press, 1935.
[2] J. D. Dixon. Exact solution of linear equations using p-adic expansions. Numerische Mathematik, 40:137–141, 1982.
[3] L. Eriksson. All-n resolution of Lieb’s 1966 permanental dominance conjecture for nonrectangular three-row partitions via ghost-mode annihilation. AIRR Sovereign Archive,
ARR-2026-6PEDTG8MFM8GEAH4, 2026.
[4] L. Eriksson. The universal Dual Hahn 3 F2 eigenvalue law, the Ramanujan–Krawtchouk contraction identity, and all-n resolution of Lieb’s 1966 permanental dominance conjecture. AIRR
Sovereign Archive, ARR-2026-2N5EFWSTPX80SRGN, 2026.
[5] P. Heyfron. Immanant dominance orderings for hook partitions. Linear and Multilinear
Algebra, 24:65–78, 1988.
[6] R. Howe. Remarks on classical invariant theory. Transactions of the American Mathematical
Society, 313(2):539–570, 1989.
[7] R. Koekoek, P. A. Lesky, and R. F. Swarttouw. Hypergeometric Orthogonal Polynomials and
Their q-Analogues. Springer, 2010.
[8] Y. Li. Lieb’s permanental dominance conjecture for ordinary immanants through order fifteen.
arXiv preprint arXiv:2609.13412, 2026.
[9] E. H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and Mechanics,
16(2):127–134, 1966.
[10] I. G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press, 2nd
edition, 1995.
[11] R. Merris and W. Watkins. Inequalities and identities for generalized matrix functions. Linear
Algebra and its Applications, 64:223–242, 1985.
24


[12] T. H. Pate. Immanant inequalities and partition node diagrams. Journal of the London
Mathematical Society, 46(1):65–80, 1992.
[13] T. H. Pate. Row appending maps, Ψ-functions, and immanant inequalities for Hermitian
positive semi-definite matrices. Proceedings of the London Mathematical Society, 68(3):471–
496, 1994.
[14] T. H. Pate. Tensor inequalities, ξ-functions and Lieb’s permanent dominance conjecture.
Linear Algebra and its Applications, 295:31–59, 1999.
[15] I. Schur. Über endliche Gruppen und Hermitesche Formen. Mathematische Zeitschrift, 1:184–
207, 1918.
[16] J. R. Stembridge. Some conjectures for immanants. Canadian Journal of Mathematics,
44(5):1079–1099, 1992.

25
