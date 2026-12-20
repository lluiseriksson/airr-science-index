# Unconditional Resolution of the Real Rank-2 Permanent-on-Top Conjecture via SU(2) Clebsch-Gordan Parity-Involution Matrix Sum-of-Squares

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/](https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/ARR-2026-7GMYV3Z39S8FDBFR-v1.pdf](https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/ARR-2026-7GMYV3Z39S8FDBFR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7GMYV3Z39S8FDBFR` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** permanent-on-top conjecture, real rank-2 matrices, Lieb permanental dominance, quadratic permanental dominance, SU(2) Clebsch-Gordan coefficients, matrix sum-of-squares, Schur-Weyl duality, Cayley Omega-process, Racah 6j sum rule, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267gmyv3z39s8fdbfr.v1](https://n2t.net/ark:/77985/a1arr20267gmyv3z39s8fdbfr.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional Resolution of the Real Rank-2 Permanent-on-Top Conjecture via SU(2) Clebsch-Gordan Parity-Involution Matrix Sum-of-Squares. AIRR.SCIENCE, ARR-2026-7GMYV3Z39S8FDBFR (v1). https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/

```bibtex
@article{arr_2026_7gmyv3z39s8fdbfr,
  author  = {Lluis Eriksson},
  title   = {{Unconditional Resolution of the Real Rank-2 Permanent-on-Top Conjecture via SU(2) Clebsch-Gordan Parity-Involution Matrix Sum-of-Squares}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7GMYV3Z39S8FDBFR (v1)},
  url     = {https://airr.science/papers/ARR-2026-7GMYV3Z39S8FDBFR/},
}
```

## Abstract

Soules's 1966 Permanent-on-Top (POT) conjecture asks whether the permanent per(A) is always the largest eigenvalue of the n! x n! Schur-Lieb matrix P(A) = (prod_{i=1}^n A_{sigma(i), tau(i)}) for every positive semidefinite matrix A. While Shchesnovich (2016) disproved the complex POT conjecture at order n = 5 and our companion study ARR-2026-5X9XEA8TCV965RBT proved exponential real POT failure for every real rank >= 3 (explicitly at order n >= 9), the real rank-2 regime remained the exact critical boundary of the real POT conjecture. We resolve the entire real rank-2 Permanent-on-Top conjecture unconditionally for all orders n >= 1 and all partitions lambda |- n. For every real symmetric PSD matrix A = V V^T of rank <= 2 and every two-row partition lambda = (n-r, r) (0 <= r <= floor(n/2), d = n - 2r), we establish three interlocking theorems: (1) Real Schur-Weyl Collapse: the nonzero spectrum of P_{(n-r,r)}(A) coincides with a (d+1)x(d+1) operator M_{(n-r,r)}(Phi) = M_{n,r}(|Phi><Phi|) depending solely on the symmetric tensor |Phi> in Sym^n(R^2) with ||Phi||^2 = per(A); M_{n,r} is SL(2,C)-equivariant and maps each real Dicke projector |n,a><n,a| to |d,a-r><d,a-r| (r <= a <= n-r) and 0 otherwise. (2) SU(2) Parity-Involution Identity: using only Clebsch-Gordan parity symmetry, completeness at M = 0, and Schur's lemma on multiplicity-free Sym^2(V_n), the SU(2)-equivariant channel U_{n,r} induced by the spin-parity involution S = sum_{J=r}^{n-r} (-1)^{J-r} Pi_J agrees identically with M_{n,r} on Sym^2(V_n). (3) Exact All-(n,r) Matrix Sum-of-Squares: in the circular SO(2)-eigenbasis, M_{(n-r,r)}(A) = sum_{m=-d}^n D(Phi,m) U_m D(Phi,m)^* with explicit symmetric involutions U_m^2 = I_{act(m)}, yielding per(A) I_{d+1} - M_{(n-r,r)}(A) = 2 sum_{m=-d}^n D(Phi,m) Pi_m^- D(Phi,m)^* >= 0 and the two-sided spectral bound ||M_{(n-r,r)}(Phi)||_op <= ||Phi||^2 = per(A) for all Phi in Sym^n(R^2). We further obtain closed-form elementary-symmetric SOS for (k,k) with complete orthogonal-pair equality classification, zero-remainder 2x2 Matrix-SOS for (k+1,k), a unital Casimir-resolvent Cayley Omega^2 factorization, a closed-form Wallis-product Racah 6j sum rule, and a minimal Gaussian-integer 5x5 complex rank-2 (3,2) counterexample (per(A) = 264 < 268 = M_{(3,2),00}). All identities and certificates through n = 10 are verified in zero-float exact Q(i) arithmetic (6/6 AST-audited pillars) and formalized in constructive pure-Init Lean 4.36.0 (12/12 theorems, zero warnings, zero sorryAx, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-7GMYV3Z39S8FDBFR v1 [Mathematics] 13 Dec 2026

Unconditional Resolution of the Real Rank-2
Permanent-on-Top Conjecture via SU(2)
Clebsch–Gordan Parity-Involution Matrix
Sum-of-Squares
Lluis Eriksson
Eriksson Research Lab

December 10, 2026
Abstract
Soules’s 1966 Permanent-on-Top (POT) conjecture asks whether theQpermanent per(A) is
n
always the largest eigenvalue of the n! × n! Schur–Lieb matrix P (A) = ( i=1 Aσ(i),τ (i) )σ,τ ∈Sn
for every positive semidefinite matrix A. While Shchesnovich (2016) disproved the complex
POT conjecture at order n = 5, the real rank-2 regime has remained open for general n and
general two-row shapes.
We resolve the entire real rank-2 Permanent-on-Top conjecture unconditionally for all orders
n ≥ 1 and all partitions λ ⊢ n. Specifically, for every real symmetric positive semidefinite
matrix A = V V T ∈ Sn+ (R) of rank at most 2 and every two-row partition λ = (n − r, r)
(0 ≤ r ≤ ⌊n/2⌋, d = n − 2r), we establish three interlocking structural theorems:
1. Real Schur–Weyl Collapse: The nonzero spectrum of the Schur–Lieb block P(n−r,r) (A)
coincides with that of a (d + 1) × (d + 1) real symmetric operator M(n−r,r) (Φ) =
Mn,r (|Φ⟩⟨Φ|) depending solely on the symmetric tensor |Φ⟩ ∈ Symn (R2 ) with ∥Φ∥2 =
per(A). Moreover, Mn,r is SL(2, C)-equivariant and maps each real Dicke projector
|n, a⟩⟨n, a| to |d, a − r⟩⟨d, a − r| for r ≤ a ≤ n − r and to 0 otherwise.
Pn−r
2. SU(2) Parity-Involution Identity: Let S = J=r (−1)J−r ΠJ ∈ EndSU(2) (Vn ⊗ Vd ) be the
SU(2)-invariant spin-parity involution (Vk = Symk (C2 )). Using only Clebsch–Gordan
parity symmetry, completeness at M = 0, and Schur’s lemma on Sym2 (Vn )—with no
external 6j-symbol tables—we prove that the induced SU(2)-equivariant channel Un,r
agrees identically with Mn,r on Sym2 (Vn ).
3. Exact All-(n, r) Matrix Sum-of-Squares: In the circular SO(2)-eigenbasis, Un,r decom2
poses into explicit real symmetric orthogonal involutions Um (Um
= Iact(m) ), yielding
the exact operator-valued sum-of-squares identity
per(A) Id+1 − M(n−r,r) (A) = 2

n
X

∗
D(Φ, m) Π−
m D(Φ, m) ⪰ 0,

m=−d
1
where Π−
m = 2 (Iact(m) − Um ) is an orthogonal projector and D(Φ, m) is diagonal in the
circular coordinates of Φ. Consequently, ∥M(n−r,r) (Φ)∥op ≤ ∥Φ∥2 = per(A) holds for all
n
2

Φ ∈ Sym (R ) (including non-real-rooted tensors), resolving both real rank-2 POT and
real rank-2 Lieb permanental dominance for all n ≥ 1.
We further derive closed-form elementary-symmetric SOS factorizations for λ = (k, k) (with
complete orthogonal-pair equality classification) and zero-remainder 2 × 2 Matrix-SOS factorizations for λ = (k + 1, k), deduce a one-step Casimir-resolvent Cayley Ω2 -factorization and a
closed-form Wallis-product Racah 6j sum rule, and contrast the real theorem with a compact
Gaussian-integer 5 × 5 complex rank-2 (3, 2) counterexample (per(A) = 264 < 268 = M(3,2),00 ).
All algebraic identities, rational involution certificates through n = 10, and brute-force Sn
checks through n = 6 are verified in zero-float exact Q(i) arithmetic, and the universal
combinatorial and involution-contraction backbones are formalized in constructive Init-only
Lean 4.36.0.

1


1

Introduction

For an n × n positive semidefinite Hermitian matrix A = (Aij )ni,j=1 ∈ Sn+ (C), let P (A) denote
the n! × n! Schur–Lieb matrix indexed by permutations σ, τ ∈ Sn :
P (A)σ,τ =

n
Y

Aσ(i),τ (i)

(σ, τ ∈ Sn ).

(1)

i=1

Since P (A) is a principal submatrix of the n-fold Kronecker power A⊗n , it is positive semidefinite.
Moreover, P (A) commutes with the right regular action of Sn on C[Sn ], (σ, τ ) 7→ (σπ, τ π), and
therefore decomposes via Maschke’s theorem into isotypic blocks indexed by partitions λ ⊢ n:
P (A) ∼
=

M

Idλ ⊗ Pλ (A) ,


(2)

λ⊢n

where dλ = dim S λ is the dimension of the irreducible Sn -representation S λ and each Pλ (A) is a
dλ × dλ positive semidefinite Hermitian matrix. For the trivial partition λ = (n), d(n) = 1 and
P
Q
P(n) (A) = (per(A)) is the 1 × 1 matrix given by the permanent per(A) = σ∈Sn ni=1 Ai,σ(i) . For
a general partition λ ⊢ n, the normalized trace of Pλ (A) is the normalized immanant
n
Y

1 X
1
χλ (σ)
Ai,σ(i) ,
d¯λ (A) :=
Tr Pλ (A) =
dλ
dλ σ∈S
i=1

(3)

n

where χλ is the irreducible Sn -character of shape λ.
Two foundational conjectures from 1966 govern the spectrum of P (A):
• Lieb’s Permanental Dominance Conjecture (1966) [4]: d¯λ (A) ≤ per(A) for all
A ∈ Sn+ (C) and all λ ⊢ n.
• Soules’s Permanent-on-Top (POT) Conjecture (1966) [9, 5]: λmax (Pλ (A)) ≤ per(A)
for all A ∈ Sn+ (C) and all λ ⊢ n, i.e., per(A) = λmax (P (A)).
Clearly POT implies Lieb’s conjecture, since d¯λ (A) ≤ λmax (Pλ (A)). Despite substantial progress
on low orders and special shapes by Pate [6, 7] and others, Shchesnovich [8] disproved the complex
POT conjecture at order n = 5 (in the partition λ = (3, 2)), motivated by multiphoton quantum
interference; see Zhang [11] for a survey of permanent conjectures including related counterexamples by Drury [1], and Lavi [3] for the quadratic permanental dominance (QPD) hierarchy.
Over R, the real rank-2 regime is a natural fundamental test case because every nonvanishing
Schur–Lieb block corresponds to a two-row partition λ = (n − r, r) and SU(2) representation
theory governs the spectrum; yet whether λmax (Pλ (A)) ≤ per(A) holds unconditionally for all
+
n ≥ 1 and all A ∈ Sn,≤2
(R) has remained open for general n and r. (In a separate working
preprint [2], we also report asymptotic and finite-order violations of real POT at rank ≥ 3 for
n ≥ 9, underscoring the special status of the real rank-2 boundary.)

1.1

Main Results

In this paper we completely and unconditionally resolve the real rank-2 Permanent-on-Top
+
conjecture for all orders n ≥ 1 and all partitions λ ⊢ n. Write Sn,≤2
(R) for the cone of n × n
real symmetric positive semidefinite matrices of rank at most 2. Since Pλ (A) = 0 whenever the
+
number of rows ℓ(λ) exceeds rank(A), the only nonvanishing blocks for A ∈ Sn,≤2
(R) are the
two-row partitions λ = (n − r, r) with 0 ≤ r ≤ ⌊n/2⌋.
Theorem 1.1 (Unconditional Resolution of Real Rank-2 POT). For every integer n ≥ 1, every
+
real symmetric positive semidefinite matrix A ∈ Sn,≤2
(R), and every partition λ ⊢ n,
λmax Pλ (A) ≤ per(A).


2

(4)


In particular, λmax (P (A)) = per(A), and both Lieb’s permanental dominance inequality d¯λ (A) ≤
per(A) and Lavi’s quadratic permanental dominance inequality d1λ Tr(Pλ (A)2 ) ≤ per(A)2 [3] hold
+
unconditionally for all A ∈ Sn,≤2
(R) and all λ ⊢ n.
Theorem 1.1 follows from a stronger operator-level identity extending beyond Gram matrices
to arbitrary real symmetric tensors Φ ∈ Symn (R2 ). Let Vk := Symk (C2 ) denote the (k + 1)dimensional irreducible representation of SU(2) (spin k/2), with its standard real orthonormal
Dicke basis {|k, a⟩}ka=0 and circular SO(2)-eigenbasis {|k, a⟩circ }ka=0 . For A = V V T with rows
v1 , . . . , vn ∈ R2 , define
1 X
|Φ⟩ := √
|vσ(1) ⊗ · · · ⊗ vσ(n) ⟩ ∈ Symn (R2 ),
n! σ∈Sn

(5)

so that ∥Φ∥2 = per(A). For each 1 ≤ r ≤ ⌊n/2⌋, set d := n − 2r, j1 := n/2, and j2 := d/2. For
each shift m ∈ {−d, . . . , n}, define the active index set act(m) := {p ∈ {0, . . . , d} : 0 ≤ m + p ≤ n}
and the explicit real symmetric matrix Um on Cact(m) with entries
(Um )p,q := (−1)p+q

n−r
X

(−1)m+J−r ⟨j1 , m + p − j1 ; j2 , j2 − p | J, m − r⟩

J=max(r,|m−r|)

(6)

× ⟨j1 , m + q − j1 ; j2 , j2 − q | J, m − r⟩,
where ⟨j1 , m1 ; j2 , m2 | J, M ⟩ are the standard real Condon–Shortley SU(2) Clebsch–Gordan
coefficients. By Clebsch–Gordan orthonormality, each Um is immediately a real symmetric
1
T = U , U2 = I
−
orthogonal involution (Um
m
act(m) ), so Πm := 2 (Iact(m) − Um ) is an orthogonal
m
projector onto the odd-parity coupled spins J ≡ m − r + 1 (mod 2).
Theorem 1.2 (All-(n, r) Clebsch–Gordan Involution Matrix Sum-of-Squares). For every n ≥ 2
and 1 ≤ r ≤ ⌊n/2⌋ (d = n − 2r), let M(n−r,r) (A) ∈ End(Vd ) be the (d + 1) × (d + 1) Schur–Weyl
partner of P(n−r,r) (A) (sharing all nonzero eigenvalues with multiplicities). Writing ϕ0 , . . . , ϕn ∈ C
for the coordinates of |Φ⟩ in the circular basis {|n, a⟩circ }na=0 (with ϕk := 0 outside {0, . . . , n}) and
D(Φ, m) := diag(ϕm+p )p∈act(m) , we have in the circular basis {|d, p⟩circ }dp=0 the exact operator
identity
M(n−r,r) (A) =

n
X

D(Φ, m) Um D(Φ, m)∗ ,

(7)

m=−d

and the exact operator-valued Matrix Sum-of-Squares factorization
per(A) Id+1 − M(n−r,r) (A) = 2

n
X

∗
D(Φ, m) Π−
m D(Φ, m) ⪰ 0,

(8)

m=−d
∗
(d+1)×(d+1) on the principal block act(m).
where each matrix D(Φ, m)Π−
m D(Φ, m) is embedded in C
Moreover, the right-hand side of (7) defines a quadratic map M(n−r,r) (Φ) on all of Symn (R2 )
satisfying the two-sided spectral bound ∥M(n−r,r) (Φ)∥op ≤ ∥Φ∥2 for every Φ ∈ Symn (R2 ) (not
merely real-rooted tensors).

The proof of Theorems 1.1 and 1.2 is entirely self-contained. We construct the SU(2)equivariant linear channel Un,r : End(Vn ) → End(Vd ) directly from the spin-parity involution
P
J−r Π ∈ End
S = n−r
J
SU(2) (Vn ⊗Vd ). Evaluating Un,r on the real Dicke projectors |n, a⟩⟨n, a|
J=r (−1)
at the single (M = 0) matrix entry (a − r, d − (a − r)) makes the Clebsch–Gordan reflection
symmetry ⟨j1 , −m1 ; j2 , m1 | J, 0⟩ = (−1)j1 +j2 −J ⟨j1 , m1 ; j2 , −m1 | J, 0⟩ cancel (−1)J identically,
collapsing the sum in two lines to 1. A six-line factorial count shows that the Schur–Lieb map
Mn,r attains the exact same value on every real Dicke projector A = Jn−a ⊕ Ja . Downward
induction on K = d, d − 2, . . . via Schur’s lemma on the multiplicity-free representation Sym2 (Vn )
immediately forces Un,r ≡ Mn,r . Changing to the circular basis diagonalizes the symplectic form
En as in Zn , converting Un,r into (7) and establishing Theorem 1.1 in four lines.
In addition, we establish:
3


(a) Real Rank-2 PSD: Unconditional Ceiling ≤ 1

(b) 5 × 5 Complex Rank-2 (3, 2) Barrier Breakdown
+ 4√ 89
ℤ[i] witness (τ = 1): 236264
≈ 1.0369

1.0

Ratio to per(V(τ)V(τ) * )

∞(λ; A) = λmax (Pλ(A))/per(A)

1.0

0.8

0.6

0.4
Theorem 1.1 universal ceiling (∞ = 1)

0.2

0.9

0.8

0.7

POT threshold (1.000)
Complex POT violation zone

Random real rank-2 max (40 samples)
Dicke extremal Jn − a ⊕ Ja (exact = 1)

λmax (M(3, 2)(V(τ)V(τ) * ))/per

0.6

Random real rank-2 median

M(3, 2), 00/per (first diagonal)

0.0
0.0

)
)
)
)
)
)
)
)
)
)
)
)
,1
,1
,1
,2
,1
,2
,1
,2
,3
,1
,2
,3
(1
(2
(3
(2
(4
(3
(5
(4
(3
(6
(5
(4

0.2

0.4

0.6

0.8

1.0

1.2

Imaginary deformation parameter τ in V(τ)

Figure 1: Sharp Real vs. Complex Rank-2 POT Contrast. (a) Ratio R∞ (λ; A) =
λmax (Pλ (A))/ per(A) across all two-row partitions λ = (n − r, r) (n = 2, . . . , 7): every real
rank-2 PSD matrix obeys the unconditional ceiling R∞ ≤ 1 of Theorem 1.1, attained sharply
at the Dicke extremals A = Jn−a ⊕ Ja (r ≤ a ≤ n − r). (b) Smooth deformation V (τ ) =
[(1, 0), (1, 1), (1, −1), (1, iτ ), (1, −2iτ )] from real (τ = 0, R∞ ≤ 1) to our compact Gaussianinteger 5√× 5 complex rank-2 (3, 2) counterexample (τ = 1, M00 / per = 67/66 and λmax / per =
(236 + 4 89)/264 ≈ 1.0369).
• Closed-form elementary-symmetric SOS for λ = (k, k) and zero-remainder 2 × 2
Matrix-SOS for λ = (k + 1, k) (Section 4), including an if-and-only-if classification of
equality for λ = (k, k) via orthogonal pairs in R2 .
• Sharp real-vs-complex contrast via a compact Z[i] 5 × 5 complex rank-2 counterexample (Section 5): for V = [(1, 0), (1, 1),
(1, −1), (1, i), (1, −2i)] ∈ Z[i]5×2 , we obtain

∗
∗
268
−20i
per(V V ) = 264 and M(3,2) (V V ) = 20i 204 , violating POT already on the first diagonal
√
entry (268 > 264) with λmax = 236 + 4 89 ≈ 273.736.
• One-step Casimir-resolvent Cayley Ω2 -factorization and closed-form Wallisproduct Racah 6j sum rule (Section 6), obtained as direct corollaries of the SU(2)
parity-involution identity.
• Zero-float exact-Q(i) certification and constructive Lean 4.36.0 formalization
(Section 7).

2

Real Rank-2 Schur–Weyl Collapse and Dicke Action

+
Let A = V V T ∈ Sn,≤2
(R) where V ∈ Rn×2 has rows v1 , . . . , vn ∈ R2 . Let {e1 , . . . , en } denote the
standard orthonormal basis of Cn , and {|0⟩, |1⟩} the standard real orthonormal basis of C2 . For
k ≥ 0, let Vk = Symk (C2 ) ⊂ (C2 )⊗k be endowed with the real orthonormal Dicke basis

|k, a⟩ :=

k
a

!−1/2
X

|b1 · · · bk ⟩

(a = 0, 1, . . . , k).

b∈{0,1}k
|b|=a

On (C2 )⊗n , the symmetric group Sn acts unitarily by permuting tensor factors, Uσ |x1 · · · xn ⟩ =
|xσ−1 (1) · · · xσ−1 (n) ⟩, commuting with the diagonal action of GL(2, C). By Schur–Weyl duality,
⌊n/2⌋
2 ⊗n

(C )

=

M

S (n−r,r) ⊗ W(n−r,r) ,

r=0

4

(9)


∼ Vn−2r ⊗ (det)⊗r as a GL(2, C)-representation and W(n−r,r) ∼
where W(n−r,r) =
= Vn−2r as an
SL(2, C)- and SU(2)-representation.
Proposition 2.1 (Bipartite Schmidt Equivalence and Singlet Formula). Let |v⟩ := |v1 ⊗· · ·⊗vn ⟩ ∈
(C2 )⊗n (for any v1 , . . . , vn ∈ C2 , A = V V ∗ ) and define the Sn -invariant positive semidefinite
operator
X

ρ(v) :=
Uσ |v⟩⟨v|Uσ† ∈ End (C2 )⊗n .
σ∈Sn

L⌊n/2⌋

Under (9), ρ(v) = r=0 IS (n−r,r) ⊗ M(n−r,r) (A), where each M(n−r,r) (A) ∈ End(Vn−2r ) is a
positive semidefinite (n − 2r + 1) × (n − 2r + 1) Hermitian matrix (real symmetric when vj ∈ R2 )
sharing the exact nonzero spectrum (with multiplicities) of P(n−r,r) (A). Moreover, for every
0 ≤ r ≤ ⌊n/2⌋ (d = n − 2r) and every unit vector w ∈ Vd ,
1 X
⟨w | M(n−r,r) (A) | w⟩ = r
2 σ∈S

n

r
Y

det(vσ(2t−1) , vσ(2t) )

!

2

⟨w | vσ(2r+1) ⊗ · · · ⊗ vσ(n) ⟩ . (10)

t=1

Proof. Consider the bipartite pure tensor |Ψ⟩ :=
(Cn )⊗n ⊗ (C2 )⊗n . Its partial trace over (C2 )⊗n is
Tr(C2 )⊗n (|Ψ⟩⟨Ψ|) =

2

n
X Y

P

σ∈Sn |eσ(1) · · · eσ(n) ⟩ ⊗ |vσ(1) · · · vσ(n) ⟩

∈


⟨vτ (i) , vσ(i) ⟩ |eσ(1) · · · eσ(n) ⟩⟨eτ (1) · · · eτ (n) |,

σ,τ ∈Sn i=1

which in the multilinear basis {|eσ(1) · · · eσ(n) ⟩}σ∈Sn is the transpose P (A)T (isospectral to P (A)).
P
Its partial trace over (Cn )⊗n is σ∈Sn |vσ(1) · · · vσ(n) ⟩⟨vσ(1) · · · vσ(n) | = ρ(v). Because |Ψ⟩ is
invariant under the diagonal action of Sn , it decomposes along the Sn -isotypic components as
L
|Ψ⟩ = λ⊢n |Ψλ ⟩, where |Ψλ ⟩ = 0 for ℓ(λ) > 2 and |Ψλ ⟩ ∈ (S λ ⊗ S λ )Sn ⊗ (Uλmult ⊗ Wλ ) for
λ = (n − r, r). Since the two reduced operators of any bipartite pure state share identical nonzero
spectra with multiplicities, the nonzero spectrum of P(n−r,r) (A) coincides with that of M(n−r,r) (A)
for every 0 ≤ r ≤ ⌊n/2⌋.
To establish (10), let |ψ − ⟩ := √12 (|01⟩ − |10⟩) ∈ Λ2 (C2 ) be the SU(2) singlet (total spin 0).
For any unit vector w ∈ Vd ⊂ (C2 )⊗d (total spin d/2), the vector

|u0 ⊗ w⟩ := |ψ − ⟩ ⊗ · · · ⊗ |ψ − ⟩ ⊗|w⟩ ∈ (C2 )⊗n
|

{z

r copies

}

is a unit vector of pure total SU(2)-spin d/2, and hence lies strictly inside the isotypic component
S (n−r,r) ⊗ W(n−r,r) , with |u0 ⟩ ∈ S (n−r,r) a unit vector independent of w. Therefore,
⟨w | M(n−r,r) (A) | w⟩ = ⟨u0 ⊗ w | ρ(v) | u0 ⊗ w⟩ =

X

2

⟨u0 ⊗ w | Uσ |v⟩ .

σ∈Sn

Since ⟨ψ − | x ⊗ y⟩ = √12 det(x, y) for any x, y ∈ C2 , replacing σ by σ −1 yields (10).
√
For r = 0, |Φ⟩ = n! ΠVn |v⟩ satisfies ⟨w|M(n) (A)|w⟩ = n!|⟨w|v⟩|2 = |⟨w|Φ⟩|2 , so M(n) (A) =
|Φ⟩⟨Φ| and ∥Φ∥2 = Tr(M(n) (A)) = per(A).
We now prove the real symmetric collapse: when v1 , . . . , vn ∈ R2 are real, the entire block
M(n−r,r) (A) depends solely on |Φ⟩ ∈ Symn (R2 ) and extends to an SL(2, C)-equivariant linear
map on Sym2 (Vn ). 
0 1 , and for k ≥ 0 let E := Symk (E ) ∈ End(V ) be the canonical real
Let E1 := −1
1
k
k
0
orthogonal symplectic matrix in the Dicke basis, with explicit entries
(Ek )a,b = (−1)a δa+b,k
5

(0 ≤ a, b ≤ k).

(11)


Denote by Sk (h) := Symk (h) ∈ End(Vk ) the k-th symmetric power of h ∈ SL(2, C). Since
hT E1 h = (det h)E1 = E1 for all h ∈ SL(2, C), taking the k-th symmetric power yields
Sk (h)T Ek = Ek Sk (h)−1

∀ h ∈ SL(2, C).

(12)

In particular, when g ∈ SU(2) ⊂ SL(2, C), Sk (g) = D(k/2) (g) is unitary and Sk (g)T Ek = Ek Sk (g)∗ ,
so the map X 7→ XEk intertwines the symmetric congruence action X 7→ Sk (g)XSk (g)T on
Sym2 (Vk ) with the adjoint action Y 7→ D(k/2) (g)Y D(k/2) (g)∗ on End(Vk ).
Theorem 2.2 (Real Rank-2 Schur–Weyl Collapse, Equivariance, and Dicke Action). Fix n ≥ 2 and
1 ≤ r ≤ ⌊n/2⌋, with d = n − 2r. There exists a unique linear map Mn,r : Sym2 (Vn ) → Sym2 (Vd )
such that:
(a) For every real rank-≤ 2 Gram matrix A = V V T (v1 , . . . , vn ∈ R2 ) with symmetric tensor
|Φ⟩ ∈ Symn (R2 ) given by (5),
M(n−r,r) (A) = Mn,r (|Φ⟩⟨Φ|).
(b) Mn,r is SL(2, C)-equivariant: Mn,r (Sn (h)XSn (h)T ) = Sd (h)Mn,r (X)Sd (h)T for all X ∈
Sym2 (Vn ) and h ∈ SL(2, C). Equivalently, XEn 7→ Mn,r (X)Ed is SU(2)-equivariant under
the adjoint action.
(c) On every real Dicke projector |n, a⟩⟨n, a| ∈ Sym2 (Vn ) (0 ≤ a ≤ n),
(

Mn,r |n, a⟩⟨n, a| =


|d, a − r⟩⟨d, a − r|
0

if r ≤ a ≤ n − r,
otherwise.

Proof. (a) For any g ∈ SU(2), the Schur–Weyl decomposition (9) gives g ⊗n =
P
D((n−2r)/2) (g). Computing the trace against ρ(v) = σ∈Sn Uσ |v⟩⟨v|Uσ† yields
n!

n
Y

(13)

L⌊n/2⌋
r=0

IS (n−r,r) ⊗

⌊n/2⌋

⟨vj , gvj ⟩ = Tr g ⊗n ρ(v) =


X

d(n−r,r) Tr D((n−2r)/2) (g) M(n−r,r) (A) .


r=0

j=1

By Schur orthogonality on SU(2) (with normalized Haar measure dg),
(d + 1) n!
M(n−r,r) (A) =
d(n−r,r)

Z

D

(d/2)

SU(2)

(g)

∗

n
Y

⟨vj , gvj ⟩ dg.

(14)

j=1

Because v1 , . . . , vn ∈ R2 are real, for each g ∈ SU(2) the quadratic form v 7→ ⟨v, gv⟩ = v T gv
depends only on the complex symmetric matrix gsym := 12 (g + g T ). Over C, every homogeneous
binary quadratic form αx2 + 2βxy + γy 2 factors into two linear forms (u1 x + u2 y)(w1 x + w2 y),
so we may write gsym = 12 (ug wgT + wg ugT ) with ug , wg ∈ C2 . Then vjT gvj = (vjT ug )(vjT wg ) for
every j, and hence
n
Y

(vjT gvj ) =

j=1

since ⟨Φ | u⊗n ⟩ =

√

n
Y
j=1

n!

vjT ug

n
 Y

vjT wg

j=1


=

1
⟨Φ | ug⊗n ⟩⟨Φ | wg⊗n ⟩,
n!

T
j=1 (vj u) from (5). Crucially, the symmetrized kernel

Qn

Kg :=


1  ⊗n ⊗n T
ug (wg ) + wg⊗n (ug⊗n )T ∈ Sym2 (Vn )
2

is invariant under swapping ug ↔ wg and under rescaling (ug , wg ) 7→ (λug , λ−1 wg ); hence by
Vieta’s formulas its matrix entries are explicit homogeneous degree-n polynomials in the entries of
6


gsym (and therefore smooth polynomial functions of g ∈ SU(2), requiring no measurable selection).
Q
1
Substituting nj=1 (vjT gvj ) = n!
Tr(Kg |Φ⟩⟨Φ|) into (14) cancels n! identically and gives
Mn,r (X) :=

d+1
d(n−r,r)

Z
SU(2)

D(d/2) (g)∗ Tr(Kg X) dg

X ∈ Sym2 (Vn ) .


(15)

This defines a linear map Mn,r : Sym2 (Vn ) → End(Vd ) satisfying Mn,r (|Φ⟩⟨Φ|) = M(n−r,r) (A)
for all real-rooted |Φ⟩. Since real-rooted binary forms of degree n contain a nonempty open ball
in Symn (R2 ) (e.g., a small neighborhood of any binary form with n distinct real linear factors),
their symmetric squares |Φ⟩⟨Φ| span all of Sym2 (Vn ); hence Mn,r is unique and maps Sym2 (Vn )
into Sym2 (Vd ) because every M(n−r,r) (A) is real symmetric.
(b) Let h ∈ SL(2, R) and v1 , . . . , vn ∈ R2 . Replacing vj 7→ hvj sends |Φ⟩ 7→ Sn (h)|Φ⟩. In (10),
det(hvi , hvj ) = (det h) det(vi , vj ) = det(vi , vj ) is invariant while ⟨w | (hvσ(2r+1) )⊗· · ·⊗(hvσ(n) )⟩ =
⟨Sd (h)T w | vσ(2r+1) ⊗ · · · ⊗ vσ(n) ⟩. Thus
Mn,r Sn (h)|Φ⟩⟨Φ|Sn (h)T


= Sd (h) Mn,r (|Φ⟩⟨Φ|) Sd (h)T

for all real-rooted |Φ⟩, hence by linearity for all X ∈ Sym2 (Vn ). Since both sides are polynomial
in the entries of h and SL(2, R) is Zariski-dense in SL(2, C), the identity extends to all h ∈
SL(2, C). Multiplying on the right by Ed and using (12) gives Mn,r (Sn (g)XSn (g)T )Ed =
Sd (g) Mn,r (X)Ed Sd (g)∗ for all g ∈ SU(2).
(c) Fix a ∈ {0, 1, . . . , n} and choose v1 = · · · = vn−a = |0⟩ and vn−a+1 = · · · = vn = |1⟩, so
A = Jn−a ⊕ Ja . By (5),
a!(n − a)! n
√
|Φ⟩ =
a
n!

!1/2

|n, a⟩ =

q

a!(n − a)! |n, a⟩.

Evaluate (10) on A = Jn−a ⊕ Ja for any unit w ∈ Vd . Since det(|0⟩, |0⟩) = det(|1⟩, |1⟩) = 0 and
det(|0⟩, |1⟩)2 = det(|1⟩, |0⟩)2 = 1, a permutation σ ∈ Sn contributes a nonzero term if and only if
each of the r pairs (σ(2t − 1), σ(2t)) contains one |0⟩ and one |1⟩. If a < r or n − a < r, no such
permutation exists and Mn,r (|n, a⟩⟨n, a|) = 0. If r ≤ a ≤ n − r, then the remaining d = n − 2r
slots {σ(2r + 1), . . . , σ(n)} contain exactly n − a − r copies of |0⟩ and a − r copies of |1⟩, so for
every such σ,
!−1
d
2
2
⟨w | vσ(2r+1) ⊗ · · · ⊗ vσ(n) ⟩ =
⟨w | d, a − r⟩ .
a−r
The number of contributing permutations σ ∈ Sn is
!

n−a
r! ·
r

!

a
r! · 2r · d!,
r

accounting respectively for assigning r copies of |0⟩ and r copies of |1⟩ to the r singlet pairs,
d −1
ordering within each pair, and permuting the remaining d slots. Multiplying by 2−r a−r
=
, all intermediate factorials cancel identically:
2−r (a−r)!(n−a−r)!
d!
2

⟨w | M(n−r,r) (Jn−a ⊕ Ja ) | w⟩ = a!(n − a)! ⟨w | d, a − r⟩ .
Dividing by ∥Φ∥2 = a!(n − a)! establishes (13).

3

The SU(2) Parity-Involution Identity and Proof of the Main
Theorems

We now prove the central algebraic identity of the paper: the Schur–Lieb map Mn,r coincides on
Sym2 (Vn ) with the SU(2)-equivariant channel induced by the spin-parity involution on Vn ⊗ Vd .
7


Fix n ≥ 2, 1 ≤ r ≤ ⌊n/2⌋, d = n − 2r, j1 = n/2, and j2 = d/2. Under the diagonal
SU(2)-action on Vn ⊗ Vd , the Clebsch–Gordan decomposition is multiplicity-free:
Vn ⊗ Vd =

n−r
M

(16)

V2J ,

J=r

where j1 − j2 = r ∈ Z and j1 + j2 = n − r ∈ Z, so every coupled spin J ∈ {r, r + 1, . . . , n − r}
is an integer. Let ΠJ ∈ EndSU(2) (Vn ⊗ Vd ) be the orthogonal projector onto V2J , and define the
SU(2)-invariant spin-parity involution
S :=

n−r
X

(−1)J−r ΠJ ∈ EndSU(2) (Vn ⊗ Vd ).

(17)

J=r

In the Dicke basis {|n, a⟩}na=0 (weight m1 = a − j1 ) and {|d, b⟩}db=0 (weight m2 = b − j2 ), define
the linear map TS : End(Vn ) → End(Vd ) on matrix units by
′

⟨d, b | TS |n, a⟩⟨n, a′ | | d, b′ ⟩ := (−1)r+b+b ⟨j1 , a − j1 ; j2 , j2 − b | S | j1 , a′ − j1 ; j2 , j2 − b′ ⟩, (18)


and set

Un,r (X) := TS (XEn ) Ed−1

X ∈ End(Vn ) .

(19)


Lemma 3.1 (SU(2)-Equivariance of TS ). For every g ∈ SU(2) and every Y ∈ End(Vn ),
TS D(j1 ) (g) Y D(j1 ) (g)∗

= D(j2 ) (g) TS (Y ) D(j2 ) (g)∗ .


Proof. Define the contravariant basis vectors ẽb := (−1)b |d, d − b⟩ = (−1)b |j2 , j2 − b⟩ ∈ Vd
(0 ≤ b ≤ d). By (11), (Ed )c,b = (−1)c δc+b,d , so (EdT )b,c = (−1)c δb+c,d = (−1)d−b δc,d−b and
hence EdT |d, b⟩ = (−1)d−b |d, d − b⟩ = (−1)d ẽb . For any g ∈ SU(2), the unitarity of D(j2 ) (g)
T

T

gives D(j2 ) (g)−1 = D(j2 ) (g)∗ = D(j2 ) (g) , so (12) reads D(j2 ) (g)T Ed = Ed D(j2 ) (g) . Taking the
transpose of both sides yields EdT D(j2 ) (g) = D(j2 ) (g)EdT , and multiplying on left and right by Ed
(using Ed EdT = Id+1 since Ed is real orthogonal) gives D(j2 ) (g)EdT = EdT D(j2 ) (g). Applying both
sides to |d, b⟩ and canceling (−1)d , we obtain
D(j2 ) (g) ẽb =

d
X

D(j2 ) (g)c,b ẽc =

c=0

d
X

D(j2 ) (g)∗ b,c ẽc .


c=0

In terms of {ẽb }, (18) reads ⟨d, b | TS (|n, a⟩⟨n, a′ |) | d, b′ ⟩ = (−1)r ⟨n, a; ẽb | S | n, a′ ; ẽb′ ⟩. Since
S commutes with D(j1 ) (g) ⊗ D(j2 ) (g), inserting (D(j1 ) (g)∗ ⊗ D(j2 ) (g)∗ )(D(j1 ) (g) ⊗ D(j2 ) (g)) = I
yields
⟨d, b | TS D(j1 ) (g)|n, a⟩⟨n, a′ |D(j1 ) (g)∗ | d, b′ ⟩


= (−1)r ⟨n, a; D(j2 ) (g)ẽb | S | n, a′ ; D(j2 ) (g)ẽb′ ⟩
=

d
X
c,c′ =0

D(j2 ) (g)b,c ⟨d, c | TS (|n, a⟩⟨n, a′ |) | d, c′ ⟩ D(j2 ) (g)∗ c′ ,b′ ,


which equals ⟨d, b | D(j2 ) (g) TS (|n, a⟩⟨n, a′ |) D(j2 ) (g)∗ | d, b′ ⟩.
Theorem 3.2 (SU(2) Parity-Involution Identity). For every n ≥ 2 and 1 ≤ r ≤ ⌊n/2⌋,
Un,r (X) = Mn,r (X)

8

∀ X ∈ Sym2 (Vn ).


Proof. Under the adjoint action of SU(2), the space End(Vk ) decomposes into multiplicity-free
irreducible representations of integer spin K ∈ {0, 1, . . . , k}:
End(Vk ) =

k
M

HK (Vk ) ∼
= V2K ,

HK (Vk ),

K=0
(K)

spanned by the orthonormal spherical tensor operators {Tq (j)}K
q=−K (j = k/2). Under the
−1
T
involution Y 7→ Ek Y Ek (which corresponds via Y = XEk to matrix transposition X 7→ X T
since (XEk )T = EkT X T = (−1)k Ek X T ), the subspace Sym2 (Vk )Ek is precisely the sum of
even-parity irreps:
M
Sym2 (Vk )Ek =
HK (Vk ).
0≤K≤k
K≡k (mod 2)
(K)

(j)

Indeed, the highest-weight spherical tensor T+K (j) ∝ (J+ )K satisfies
(K) T

Ek T+K

(K)

Ek−1 = (−1)k−K T+K ,

(K)

so the matrix T+K Ek−1 is symmetric when k − K is even and skew-symmetric when k − K is odd.
fn,r (Y ) := Mn,r (Y E −1 )Ed on Sym2 (Vn )En . By Lemma 3.1, TS is SU(2)-equivariant
Define M
n
on End(Vn ) and therefore maps each irreducible component HK (Vn ) into HK (Vd ) (for K ≤ d)
and annihilates HK (Vn ) for K > d. Because n − d = 2r is even, K ≡ n (mod 2) ⇐⇒ K ≡ d
(mod 2), so TS automatically restricts to an SU(2)-equivariant map Sym2 (Vn )En → Sym2 (Vd )Ed .
fn,r is likewise an SU(2)-equivariant map Sym2 (Vn )En → Sym2 (Vd )Ed .
By Theorem 2.2(b), M
fn,r acts on each irreducible summand
Therefore, by Schur’s lemma, their difference E := TS − M
HK (Vn ) (0 ≤ K ≤ d, K ≡ d (mod 2)) by a scalar δK ∈ C (and vanishes on all K > d):
E(Y ) =

δK IK (Y ),

X

(20)

0≤K≤d
K≡d (mod 2)

where IK : End(Vn ) → HK (Vd ) is the SU(2)-equivariant projection-isomorphism sending
(K)
(K)
Tq (j1 ) 7→ Tq (j2 ) and annihilating HK ′ (Vn ) for K ′ ̸= K.
Now fix any a ∈ {r, r + 1, . . . , n − r} and consider the real Dicke projector Xa := |n, a⟩⟨n, a|,
with Ya := Xa En = (−1)a |n, a⟩⟨n, n − a|. We evaluate TS (Ya ) at the single matrix entry
(b, b′ ) := (a − r, d − (a − r)). Setting m1 := a − j1 , we have (n − a) − j1 = −m1 , and
m2 := j2 − b =

n − 2r
− (a − r) = −m1 ,
2

m′2 := j2 − b′ =

n − 2r
− (n − r − a) = +m1 .
2

Hence the total magnetic quantum number is M = m1 + m2 = −m1 + m′2 = 0, and b + b′ = d.
Substituting into (17)–(18) gives
⟨d, b | TS (Ya ) | d, b′ ⟩ = (−1)a+r+d

n−r
X

(−1)J−r ⟨j1 , m1 ; j2 , −m1 | J, 0⟩⟨j1 , −m1 ; j2 , m1 | J, 0⟩.

J=r

By the Condon–Shortley parity symmetry of SU(2) Clebsch–Gordan coefficients,
⟨j1 , −m1 ; j2 , m1 | J, 0⟩ = (−1)j1 +j2 −J ⟨j1 , m1 ; j2 , −m1 | J, 0⟩.
Since j1 + j2 = n − r, the J-dependent phases multiply to (−1)J−r (−1)n−r−J = (−1)d , canceling
(−1)J identically! Furthermore, (−1)a+r+d (−1)d = (−1)a−r , and since |m1 | ≤ j2 (as r ≤ a ≤
n − r), Clebsch–Gordan completeness in the M = 0 weight space of Vn ⊗ Vd yields
⟨d, a − r | TS (Ya ) | d, d − (a − r)⟩ = (−1)

a−r

n−r
X
J=r

9

⟨j1 , m1 ; j2 , −m1 | J, 0⟩2 = (−1)a−r .


fn,r (Ya ) = |d, a−r⟩⟨d, a−r|Ed = (−1)a−r |d, a−
On the other hand, by Theorem 2.2(c) and (11), M
r⟩⟨d, d − (a − r)|, whose (a − r, d − (a − r)) entry is likewise (−1)a−r . Consequently,

⟨d, a − r | E(Ya ) | d, d − (a − r)⟩ = 0

∀ a ∈ {r, r + 1, . . . , n − r}.

(21)

We conclude δK = 0 for all K ∈ {d, d − 2, . . . } by downward induction on K. Fix K0 ∈
{0, . . . , d} with K0 ≡ d ≡ n (mod 2), and suppose δK = 0 for every K > K0 . Choose a :=
(n + K0 )/2 ∈ {r, . . . , n − r}. Under ad(Jz ), Ya = (−1)a |n, a⟩⟨n, n − a| is a pure weight vector of
weight 2a − n = K0 . Therefore IK (Ya ) = 0 for every K < K0 (as HK (Vd ) has maximum weight
K < K0 ), while δK = 0 for every K > K0 by induction. Substituting into (20) and (21) leaves
the single term
δK0 ⟨d, a − r | IK0 (Ya ) | d, d − (a − r)⟩ = 0.
(K )

(K )

Finally, because Ya has weight K0 , its projection onto HK0 (Vn ) is ⟨T+K00 (j1 ), Ya ⟩ T+K00 (j1 ), so
⟨d, a − r | IK0 (Ya ) | d, d − (a − r)⟩
(K )

(K )

d+K0
0
0
0
= (−1)a ⟨n, n+K
| T+K00 (j1 ) | n, n−K
| T+K00 (j2 ) | d, d−K
2
2 ⟩ ⟨d,
2
2 ⟩.
(K )

(j)

(j)

0
Since T+K00 (j) is a nonzero scalar multiple of (J+ )K0 , and (J+ )K0 maps |2j, 2j−K
⟩ to a strictly
2
2j+K0
positive multiple of |2j, 2 ⟩ whenever 0 ≤ K0 ≤ 2j, both matrix elements on the right-hand
side are strictly nonzero. Thus δK0 = 0. By induction, E ≡ 0, so Un,r (X) = Mn,r (X) for all
X ∈ Sym2 (Vn ).

3.1

Proof of Theorems 1.2 and 1.1

We now change from the real Dicke basis to the circular SO(2)-eigenbasis via the unitary matrix
1 1 1
W1 := √
2 i −i

!

∈ U(2),

Wk := Symk (W1 ) ∈ U(Vk ).

Observe that det(W1 ) = −i, and a direct 2 × 2 multiplication gives
1 1 −i
=
2 1 i

!

W1∗ E1 W1

0 1
−1 0

!

!

1 1
i −i

=

i 0
0 −i

!

= i Z1 ,

where Z1 := diag(1, −1). Taking the k-th symmetric power immediately diagonalizes Ek in the
circular basis:

Wk∗ Ek Wk = ik Zk ,
Zk := diag 1, −1, 1, . . . , (−1)k .
(22)
Proof of Theorem 1.2 and Theorem 1.1. Let |Φ⟩ ∈ Symn (R2 ) with real-basis projector X :=
|Φ⟩⟨Φ| ∈ Sym2 (Vn ), and write its circular-basis coordinates as |Φcirc ⟩ := Wn∗ |Φ⟩ = (ϕ0 , . . . , ϕn )T
and Xcirc := Wn∗ XWn = |Φcirc ⟩⟨Φcirc |. Note that since W1 is unitary up to the phase det(W1 ) =
−i, the matrix gW := eiπ/4 W1 lies in SU(2) and satisfies D(k/2) (gW ) = eikπ/4 Wk . Therefore,
conjugating (19) by Wd∗ and applying Lemma 3.1 with g = gW ∈ SU(2) (so that the global phases
eikπ/4 cancel identically in the adjoint action D(k/2) (gW )∗ (·)D(k/2) (gW )!) gives
Wd∗ Un,r (X)Wd = Wd∗ TS (XEn )Wd Wd∗ Ed−1 Wd


= TS Wn∗ XWn · Wn∗ En Wn Wd∗ Ed Wd


−1

= TS Xcirc · in Zn · i−d Zd ,


where we used (22) and Zd−1 = Zd . Since n − d = 2r, in−d = i2r = (−1)r . Computing the (p, q)
entry via (Xcirc Zn )a,b = (Xcirc )a,b (−1)b , right-multiplication by (Zd )q,q = (−1)q , and (18) yields
Wd∗ Un,r (X)Wd p,q = (−1)r


n
X

(Xcirc )a,b (−1)b (−1)q (−1)r+p+q

a,b=0

× ⟨j1 , a − j1 ; j2 , j2 − p | S | j1 , b − j1 ; j2 , j2 − q⟩.
10


By Jz -weight conservation of S, the matrix element vanishes unless (a − j1 ) + (j2 − p) =
(b − j1 ) + (j2 − q), i.e., a − p = b − q =: m ∈ {−d, . . . , n}, in which case a = m + p, b = m + q, and
M = (a − j1 ) + (j2 − p) = m − r. Substituting b = m + q, the total sign simplifies explicitly to
(−1)r (−1)m+q (−1)q (−1)r+p+q = (−1)2r+2q+p+q+m = (−1)p+q+m .
Combining this with the factor (−1)J−r from (17) gives (−1)p+q (−1)m+J−r , which matches (6)
identically! Therefore, by Theorem 3.2, in the circular basis {|d, p⟩circ }dp=0 ,
n
X

M(n−r,r) (Φ) p,q =


(Um )p,q ϕm+p ϕm+q ,

m=−d
p,q∈act(m)

which is precisely (7).
Now observe that by Clebsch–Gordan orthonormality in the weight-(m−r) subspace of Vn ⊗Vd ,
(m,J)
the vectors v (m,J) ∈ Ract(m) with entries vp
:= (−1)p ⟨j1 , m + p − j1 ; j2 , j2 − p | J, m − r⟩
for J ∈ {max(r, |m − r|), . . . , n − r} form a real orthonormal basis of Ract(m) . Hence Um =
P
m+J−r v (m,J) (v (m,J) )T is a real symmetric orthogonal involution (U T = U , U 2 = I
m
act(m) ,
m
m
J (−1)
1
−
(m,J)
∥Um ∥op = 1), and Πm := 2 (Iact(m) − Um ) is the orthogonal projector onto span{v
:m+J −
r odd}. Since
n
X

D(Φ, m) Iact(m) D(Φ, m)∗ = diag


X

|ϕm+p |2

m:0≤m+p≤n

m=−d

d
p=0

= ∥Φ∥2 Id+1 ,

subtracting (7) from ∥Φ∥2 Id+1 immediately yields the exact Matrix Sum-of-Squares identity (8):
∥Φ∥2 Id+1 − M(n−r,r) (Φ) = 2

n
X

∗
D(Φ, m) Π−
m D(Φ, m) ⪰ 0.

m=−d

Likewise, adding (7) to ∥Φ∥2 Id+1 gives
∥Φ∥2 Id+1 + M(n−r,r) (Φ) = 2

n
X

∗
D(Φ, m) Π+
m D(Φ, m) ⪰ 0

m=−d
1
2
with Π+
m := 2 (Iact(m) + Um ), proving the two-sided spectral bound ∥M(n−r,r) (Φ)∥op ≤ ∥Φ∥ for
n
2
every Φ ∈ Sym (R ).
+
Finally, for any A = V V T ∈ Sn,≤2
(R) and any partition λ ⊢ n: if ℓ(λ) > 2 then Pλ (A) = 0 ≤
per(A); if λ = (n) then λmax (P(n) (A)) = per(A); and if λ = (n − r, r) with 1 ≤ r ≤ ⌊n/2⌋, then
Proposition 2.1 and (8) give

λmax P(n−r,r) (A) = λmax M(n−r,r) (A) ≤ ∥Φ∥2 = per(A),


proving Theorem 1.1. By Theorem 2.2(c), the Dicke extremals A = Jn−a ⊕ Ja (r ≤ a ≤ n − r)
attain equality λmax (P(n−r,r) (A)) = per(A).

4

Explicit Closed-Form SOS for Rectangular (k, k) and NearRectangular (k + 1, k)

Specializing Theorem 1.2 to the two extremal depths d = 0 (λ = (k, k)) and d = 1 (λ = (k + 1, k))
yields completely explicit closed-form polynomial and 2 × 2 matrix sum-of-squares factorizations
in terms of elementary symmetric polynomials. Write each row of V ∈ Rn×2 in polar form vj =
P
Q
rj (cos θj , sin θj ) (rj ≥ 0), set zj := e2iθj ∈ S 1 , and let em (z) := |S|=m j∈S zj (0 ≤ m ≤ n) be
11


the elementary symmetric polynomials in z = (z1 , . . . , zn ). A direct expansion of |Φcirc ⟩ = Wn∗ |Φ⟩
r
using W1∗ vj = √j2 (e−iθj , eiθj )T gives
ϕm =

Qn

j=1 rj
2n/2

q

n
Y

tm := em (z)

m!(n − m)! tm ,

e−iθj

(0 ≤ m ≤ n),

(23)

j=1

which satisfies the reality symmetry tn−m = tm and per(A) = ∥Φ∥2 = 2−n (
m)!|em (z)|2 .

2 Pn
j=1 rj )
m=0 m!(n −

Qn

Theorem 4.1 (Exact Elementary-Symmetric SOS and Orthogonal-Pair Classification for (k, k)).
+
For every integer k ≥ 1 and every A = V V T ∈ S2k,≤2
(R) with rows vj = rj (cos θj , sin θj ) and
2iθ
j
zj = e , the 1 × 1 block M(k,k) (A) = (λmax (P(k,k) (A))) equals
λmax P(k,k) (A) =


Q2k

2 2k
2
j=1 rj X
(−1)m m!(2k − m)! em (z) ,
22k m=0

(24)

and the permanent gap admits the exact sum-of-squares representation
per(A) − λmax P(k,k) (A) =


Q2k

2 k−1
2
j=1 rj X
(2j + 1)!(2k − 2j − 1)! e2j+1 (z)
2k−1
2
j=0

≥ 0.

(25)

Moreover, when all rj > 0, equality λmax (P(k,k) (A)) = per(A) holds if and only if the 2k vectors
{v1 , . . . , v2k } partition into k orthogonal pairs in R2 .
Proof. Set n = 2k, r = k, d = 0. In (6), j2 = 0, p = q = 0, and the only coupled spin is J = k, so
Um = ((−1)m ) for every m ∈ {0, . . . , 2k}. Substituting (23) into (7) yields (24), and subtracting
P
2
from per(A) = 2k
equality holds iff e2j+1 (z) = 0 for all 0 ≤
m=0 |ϕm | yields (25). When all rj > 0,
Q
P2k
2k−m
m
j ≤ k − 1, which means the monic polynomial f (T ) := 2k
j=1 (T − zj ) =
m=0 (−1) em (z)T
is an even function of T , i.e., f (−T ) = f (T ). Hence the multiset of roots {z1 , . . . , z2k } is closed
under z 7→ −z (with matching multiplicities; no root is 0 since |zj | = 1), so the roots partition
into k antipodal pairs {zaℓ , −zaℓ }. Since za = −zb ⇐⇒ e2i(θa −θb ) = −1 ⇐⇒ θa − θb ≡ π2
(mod π) ⇐⇒ va ⊥ vb , this holds iff {v1 , . . . , v2k } partitions into k orthogonal pairs in R2 .
Theorem 4.2 (Zero-Remainder 2 × 2 Matrix-SOS for (k + 1, k)). Let k ≥ 1, n = 2k + 1, and
Q
+
A = V V T ∈ S2k+1,≤2
(R) with nj=1 rj = 1 (by homogeneity) and tm as in (23). Then in the
circular basis,
22k+1 per(A) I2 − M(k+1,k) (A) =


k−1
X

∗
∗
e k,m v
e k,m
vk,m vk,m
+v


(26)

m=0

+ (k + 1)(k!)

2

tk

!

(−1)k+1 tk+1

T

tk

!∗

(−1)k+1 tk+1

e k,m := bk,m tm+1 , (−1)m+1 ak,m tm
where vk,m := ak,m tm , (−1)m+1 bk,m tm+1 , v
strictly positive weights are given in closed form by

2j + 1
(2j)!(2k + 1 − 2j)!,
k+1
2(k − j)
a2k,2j+1 =
(2j + 1)!(2k − 2j)!,
k+1

⪰ 0,
T

, and the

a2k,2j = b2k,2j =

b2k,2j+1 =

2(j + 1)
(2j + 2)!(2k − 2j − 1)!.
k+1

Proof. Set n = 2k + 1, r = k, d = 1 (j1 = k + 12 , j2 = 12 ). The shift index m in (8) runs over
{−1, 0, 1, . . . , 2k, 2k + 1}. At the two boundary shifts m = −1 and m = 2k + 1, the active set has
−
size 1 and U−1 = U2k+1 = (1), so Π−
−1 = Π2k+1 = 0. For each interior shift m ∈ {0, 1, . . . , 2k},
12


(a) Theorem 4.2 Zero-Remainder (k + 1, k) SOS Weights
1.75

Pair 1: z1 = −z2

2
k = 4: ak,
m /(m! (2k + 1 − m)! )

Pair 2: z3 = −z4

1.0

Pair 3: z5 = −z6

2
k = 6: ak,
m /(m! (2k + 1 − m)! )

1.50

Im(zj) = sin(2θj)

Normalized Matrix-SOS weight

(b) Theorem 4.1 (k, k) Equality Locus: Antipodal zj = e 2iθj

2
k = 2: ak,
m /(m! (2k + 1 − m)! )

1.25
1.00
0.75

0.5

0.0

e1(z) = e3(z) = e5(z) = 0

−0.5

0.50
−1.0

0.25

0.0

0.2

0.4

0.6

0.8

−1.0

−0.5

Normalized mode index m/k (m = 0, … , k − 1)

0.0

0.5

1.0

Re(zj) = cos(2θj)

Figure 2: Explicit Low-Depth Matrix-SOS Weights and Rectangular Equality Locus.
(a) Normalized Theorem 4.2 weights a2k,m /(m!(2k + 1 − m)!) (solid) and b2k,m /((m + 1)!(2k − m)!)
(dashed) for k = 2, 4, 6, showing exact zero-remainder telescoping across all modes. (b) Unit-circle
geometry of Theorem 4.1 equality for λ = (3, 3): λmax (P(k,k) (A)) = per(A) holds iff the squared
phases zj = e2iθj form k antipodal pairs (e2j+1 (z) = 0), i.e., k orthogonal pairs of vectors in R2 .
1
the coupled spins in (6) are J = k and J = k + 1, so Π−
m = 2 (I2 − Um ) has rank 1. Explicit
1
evaluation of the spin- 2 Clebsch–Gordan coefficients

s

⟨k + 12 , m − k − 21 ; 12 , 12 | k, m − k⟩ = −
s

⟨k + 12 , m − k + 12 ; 21 , − 12 | k, m − k⟩ =

2k + 1 − m
,
2k + 2

m+1
2k + 2

1
T
yields the rank-1 projector 2Π−
m = k+1 wm wm , where for every m ∈ {0, 1, . . . , 2k}:
√
√
• if m is even (m = 2j, 0 ≤ 2j ≤ 2k): w2j = ( 2j + 1, − 2k + 1 − 2j)T ;
√
√
• if m is odd (m = 2j + 1, 1 ≤ 2j + 1 ≤ 2k − 1): w2j+1 = ( 2k − 2j, 2j + 2)T .
k+1 )T (1, (−1)k+1 ).
In particular, at the unique central shift m = k, both parities simplify to 2Π−
k = (1, (−1)
Partition the remaining 2k interior shifts into the k disjoint pairs {m, 2k−m} for m = 0, 1, . . . , k−1.
Multiplying 2Π−
m on the left and right by

D(Φ, m) = 2−n/2 diag

q

m!(n − m)! tm ,

q

(m + 1)!(n − m − 1)! tm+1


and using the reality symmetry t2k+1−s = ts on the paired shift 2k − m maps the m-th term to
∗
∗ . Summing over m = 0, . . . , k − 1 together
e k,m v
e k,m
2−n vk,m vk,m
and the (2k − m)-th term to 2−n v
with m = k and multiplying by 22k+1 gives (26) term by term. (Equivalently, direct telescoping
of a2k,m + b2k,m−1 and ak,m bk,m matches every entry of 22k+1 (per(A)I2 − M(k+1,k) (A)), as formally
verified for all k ∈ N in Section 7.)

5

Sharp Real-vs-Complex Contrast: A Compact Z[i] Counterexample

Theorem 1.1 stands in sharp contrast to the complex rank-2 case, where POT already fails at
order n = 5 in λ = (3, 2) [8]. Proposition 2.1 provides a transparent algebraic explanation of this
dichotomy and allows us to exhibit a compact Gaussian-integer witness.
13


Theorem 5.1 (Compact Gaussian-Integer 5 × 5 Complex Rank-2 Counterexample). Let V ∈
Z[i]5×2 have rows
v1 = (1, 0),

v2 = (1, 1),

v3 = (1, −1),

v4 = (1, i),

v5 = (1, −2i),

+
and let A := V V ∗ ∈ S5,2
(C). Then:

!

per(A) = 264,

268 −20i
.
20i 204

M(3,2) (A) =

(27)

In particular, already the first basis vector w = (1, 0)T violates POT with
⟨w | M(3,2) (A) | w⟩
268
67
=
=
> 1,
per(A)
264
66
det(per(A)I2 − M(3,2) (A)) = (264 − 268)(264 − 204) − 202 = −640 < 0, and the exact maximal
eigenvalue is
√


λmax P(3,2) (A) = λmax M(3,2) (A) = 236 + 4 89 ≈ 273.7359 > 264,
giving a strict violation ratio λmax (P(3,2) (A))/ per(A) ≈ 1.03688.
Proof. Direct exact summation over the 5! = 120 permutations in S5 using (10) (independently

−20i
verified in zero-float Q(i) arithmetic in Section 7) gives per(A) = 264 and M(3,2) (A) = 268
20i 204 .
2
Its characteristic
√ polynomial is (λ − 268)(λ − 204) − 400 = (λ − 236) − 1424 = 0, giving
λmax = 236 + 4 89 > 268 > 264.
Remark 5.2 (Exact Structural Mechanism of the Real-vs-Complex Split). Why does our proof of
Theorem 1.1 succeed for all real vj ∈ R2 while failing for complex vj ∈ C2 ? In (14), for complex
vj ∈ C2 the factor ⟨vj , gvj ⟩ = vj∗ gvj is a sesquilinear form in (vj , vj ), which cannot factor as
(vjT ug )(vjT wg ). Consequently, M(n−r,r) (V V ∗ ) does not factor through |Φ⟩⟨Φ| ∈ Sym2 (Vn ) when
V is complex; its real symmetry vj = vj is precisely what triggers the collapse of Theorem 2.2(a)
onto Sym2 (Vn ), where the SU(2) parity-involution representation (7) holds.

6

Structural Corollaries: Cayley Ω2 -Resolvent and Racah 6j Sum
Rule

Theorem 3.2 yields two striking representation-theoretic corollaries connecting the Schur–Lieb
blocks to classical invariant theory (Cayley’s Ω-process) and angular momentum theory (Wigner–
Racah 6j-symbols).
Corollary 6.1 (Exact SU(2) Schur Spectrum and Racah 6j Wallis-Product Sum Rule). For every
n ≥ 2, 1 ≤ r ≤ ⌊n/2⌋ (d = n − 2r, j1 = n/2, j2 = d/2), and every spherical tensor rank K ∈
{0, 1, . . . , d} with n − K even, the Schur eigenvalue βn,r (K) of Mn,r on HK (Vn ) ⊂ Sym2 (Vn )En
equals
(−1) βn,r (K) =
r

n−r
X
J=r

(

n/2 n/2 K
(2J + 1)
d/2 d/2 J

)

=

r−1
Y
s=0

s

(n − 2s + K + 1)(n − 2s − K)
. (28)
(n − 2s + K)(n − 2s − K − 1)

Proof. We first express the Schur eigenvalue γn,r (K) of TS : HK (Vn ) → HK (Vd ) in terms of
Wigner 6j-symbols. By definition of the orthonormal spherical tensor operators,
s

Tq(K) (j) m,m′

j−m′

= (−1)

2K + 1
⟨j, m; j, −m′ | K, q⟩,
2j + 1

14


(K)

(K)

K
1
so γn,r (K) = 2K+1
(j2 )∗ TS (Tq (j1 )) . Expanding TS via (17)–(18) expresses
q=−K Tr Tq
γn,r (K) as a sum over J ∈ {r, . . . , n − r} of (−1)r+(J−r) times the contraction of four Clebsch–
Gordan coefficients: two coupling (j1 , j2 ) → J and two coupling (j1 , j1 ) → K and (j2 , j2 ) → K.
By the defining recoupling identity
for Wigner
6j-symbols [10, §9.1.1], this four-CG contraction
(
)
j j K
equals (2J + 1)(−1)j1 +j2 +J+K 1 1
, whence (−1)J cancels (−1)J identically and
j2 j2 J

P

γn,r (K) = (−1)

r

n−r
X


(

(−1)

J−r

(2J + 1)(−1)

j1 +j2 +J+K

J=r

= (−1)

n−r+K

n−r
X
J=r

(

j1 j1 K
j2 j2 J

)

)

j j K
(2J + 1) 1 1
.
j2 j2 J

When n − K is even, (−1)n−r+K = (−1)r and Theorem 3.2 yields γn,r (K) = βn,r (K).
Next, we prove the one-step factorization
Mn,r = Dn−2r+2 ◦ · · · ◦ Dn−2 ◦ Dn ,

Dm := Mm,1 .

(29)

Both sides of (29) are SL(2, C)-equivariant linear maps Sym2 (Vn ) → Sym2 (Vd ) by Theorem 2.2(b).
Applying Theorem 2.2(c) inductively r times sends each real Dicke projector |n, a⟩⟨n, a| successively
through |n − 2s, a − s⟩⟨n − 2s, a − s| (annihilating the projector whenever a − s < 1 or a − s >
n − 2s − 1), so the composite Dn−2r+2 ◦ · · · ◦ Dn sends |n, a⟩⟨n, a| 7→ |d, a − r⟩⟨d, a − r| 1r≤a≤n−r ,
matching Mn,r on every real Dicke projector. Applying the exact same downward induction
on K ∈ {d, d − 2, . . . } via Y(n+K)/2 as in the proof of Theorem 3.2 forces all Schur-scalar
Q
differences to vanish, proving (29) and hence βn,r (K) = r−1
s=0 βn−2s,1 (K). For a single step r = 1
n−K
(d = n − 2, K ≡ n (mod 2)), evaluating Dn on the highest-weight entry (a, n − a) = ( n+K
2 , 2 )
a
of Ya = (−1) |n, a⟩⟨n, n − a| gives
(K)

βn,1 (K) = −

n−2−K
⟨n − 2, n−2+K
| T+K ( n−2
⟩
2
2 ) | n − 2,
2
(K)

n
n−K
⟨n, n+K
2 | T+K ( 2 ) | n, 2 ⟩

,

where the minus sign comes from (−1)a−1 /(−1)a = −1. The normalized highest-weight spherical
(K)
(j)
(j) K
tensor is T+K (j) = ∥(J+ )K ∥−1
F (J+ ) , where
2
(j)
(J+ )K F

2j−K
X

2j + K + 1
(2j − p)! (p + K)!
= (K!)2
,
=
p!
(2j
−
p
−
K)!
2K + 1
p=0
!

and the central matrix element at p = j − K2 satisfies
(j)
⟨2j, j + K2 | (J+ )K | 2j, j − K2 ⟩2

(j + K2 )!
(j − K2 )!

=

!2

.

Taking the ratio of these two quantities at 2j = n − 2 versus 2j = n yields


n+K+1
n−2+K 2
n−K 2
!
!
2K+1
2
2
βn,1 (K)2 = n−2−K
 · n+K
 · n+K−1
2
2
!
!
2
2
2K+1
2
(n − K) (n + K + 1)(n + K)

=

(n + K)2

·

(n − K)(n − K − 1)

=

(n + K + 1)(n − K)
.
(n + K)(n − K − 1)

Since βn,1 (K) < 0, multiplying over s = 0, . . . , r − 1 establishes (28).

15


Remark 6.2 (Odd-Parity (Λ2 ) Reciprocal Spectrum). For n − K odd (HK (Vn ) ⊂ Λ2 (Vn )En ), our
exact-Q verifier in Section
r 7 certifies through n = 8 that the Racah 6j sum evaluates to the exact
reciprocal product

(n−2s+K)(n−2s−K−1)
r−1 |γ
n,r (K)|
(n−2s+K+1)(n−2s−K) , with Schur eigenvalue γn,r (K) = (−1)

Qr−1
s=0

(Figure 3b).
Corollary 6.3 (Unital Casimir-Resolvent Cayley Ω√2 -Factorization). Let a, b : Vk → Vk−1 be the
√
Schwinger bosonic annihilation operators (a|k, m⟩ = k − m|k−1, m⟩, b|k, m⟩ = m|k−1, m−1⟩)
and let Ω2 (X) := a2 X(b2 )T − 2abX(ab)T + b2 X(a2 )T be Cayley’s second-order Ω-process from
Sym2 (Vn ) to Sym2 (Vn−2 ). Then the one-step map Dn := Mn,1 is unital (Dn (In+1 ) = In−1 ) and
satisfies

−Ω2 (X) = n(n − 1) − Csl2 Dn (X)
∀ X ∈ Sym2 (Vn ),
(30)
where Csl2 is the quadratic sl2 -Casimir operator acting on HK (Vn−2 ) ⊂ Sym2 (Vn−2 )En−2 by the
scalar K(K + 1). In particular, for d ∈ {0, 1} (where Sym2 (Vd ) is irreducible), M(n−r,r) (Φ) =
(−1)r r!(n−2r)! 2r
(2r)!(n−r)! Ω (|Φ⟩⟨Φ|).

Proof. Unitality Dn (In+1 ) = na=0 Dn (|n, a⟩⟨n, a|) = n−1
a=1 |n − 2, a − 1⟩⟨n − 2, a − 1| = In−1 is
immediate from (13). Both −Ω2 and Dn are SL(2, C)-equivariant maps Sym2 (Vn ) → Sym2 (Vn−2 ),
so it suffices to compare their Schur eigenvalues on each HK (Vn ) (K ≡ n (mod 2)). On the
(n/2)
unnormalized highest-weight matrix XKr:= (J+ )K EnT , whose nonzero entries lie on k+ℓ = n+K
P

P

with value (XK )k,n+K−k = (−1)n+K−k

k!(n+K−k)!
2
(k−K)!(n−k)! , evaluating the (n − 2, K) entry of Ω (XK )

sums the three contributions k ∈ {n − 2, n − 1, n}:
Ω2 (XK ) n−2,K = (−1)K (K + 2)(K + 1) + 2(n − 1)(K + 1) + n(n − 1)


s

×

(n − 2)!K!
.
(n − 2 − K)!

Since (K + 2)(K + 1) + 2(n − 1)(K
r + 1) + n(n − 1) = (n + K + 1)(n + K) and the (n − 2, K) entry
((n−2)/2) K

of (J+

T
) En−2
is (−1)K

q

(j) K
(n−2)!K!
(n−2−K)! , normalizing by ∥(J+ ) ∥F = K!

s

µΩ2 (K) = (n + K + 1)(n + K)
=
r

Dividing by βn,1 (K) = −

q

2j+K+1
gives
2K+1

(n − K)(n − K − 1)
(n + K + 1)(n + K)

(n + K + 1)(n + K)(n − K)(n − K − 1).

(n+K+1)(n−K)
(n+K)(n−K−1) from Corollary 6.1 yields


µΩ2 (K)
= −(n + K)(n − K − 1) = − n(n − 1) − K(K + 1) ,
βn,1 (K)

establishing (30).
Remark 6.4 (Why the Polar Sign Um = sgn(Cm ) Preserves M(n−r,r) (Φ)). If one expands Mn,r
P
directly in the circular basis as m D(Φ, m)Cm D(Φ, m)∗ by projecting Mn,r trivially onto Λ2 (Vn )
(setting it to 0 on Λ2 ), the resulting matrices Cm share the exact same Clebsch–Gordan eigenbasis
as Um but possess eigenvalues strictly exceeding 1 (Figure 3a). Extending Mn,r to Λ2 (Vn ) with
the reciprocal Schur eigenvalues (−1)r−1 |βn,r (K)|−1 (i.e., replacing Mn,r by Un,r ) performs the
exact polar-sign snap Cm 7→ Um = sgn(Cm ), reducing every block norm to 1 without changing a
single value on Sym2 (Vn ).

16


(b) SU(2) Schur Spectrum (n = 10): Sym2 vs Λ2 Inversion

(a) Polar-Sign Contraction Cm ↦ Um = sgn(Cm)
Contraction band [−1, + 1]

2.0

Raw C0 eigenvalues (n = 8, r = 1: exceeds 1!)
Polar snap U0 = sgn(C0) ∈ {±1}

2.0

Block eigenvalue

1.5
1.0
0.5
0.0
−0.5
−1.0

Exact Racah 6j sum |Σ(n/2, d/2; K)|

2.5

1.8

Sym2 |β10, 1(K)| (r = 1)

Λ2 |β10, 2(K)| − 1 (r = 2)

Λ2 |β10, 1(K)| − 1 (r = 1)

Sym2 |β10, 3(K)| (r = 3)

Sym2 |β10, 2(K)| (r = 2)

Λ2 |β10, 3(K)| − 1 (r = 3)

1.6
1.4
1.2
1.0
0.8
0.6

−1.5
1

2

3

4

5

6

7

0

1

Coupled SU(2) spin J ∈ {r, … , n − r}

2

3

4

5

6

7

8

Spherical tensor rank K ∈ {0, 1, … , n − 2r}

Figure 3: Polar-Sign Contraction and SU(2) Schur Spectrum Inversion. (a) In the
circular basis, the raw shift-block matrices Cm (obtained from Mn,r without the Λ2 shift) have
n
rational eigenvalues exceeding 1 (e.g., ±( 12 + 2J(J+1)
) for r = 1); snapping Cm 7→ Um = sgn(Cm )
moves every eigenvalue onto {±1} while modifying the channel exclusively on Λ2 (Vn ), which
annihilates |Φ⟩⟨Φ| ∈ Sym2 (Vn ). (b) Exact SU(2) Schur eigenvalues |γ10,r (K)| from Corollary 6.1
for r = 1, 2, 3, illustrating the exact inversion between Sym2 (solid) and Λ2 (dashed).

7

Zero-Float Exact-Q(i) Certification and Lean 4.36.0 Formalization

To provide machine-checked assurance alongside our analytic proofs, we built two independent
verification artifacts (available in the supplementary deposit):

7.1

Zero-Float Exact-Q(i) Verification Suite (verify_m13_zero_float.py)
1/2

1/2

em Λm ,
Every Clebsch–Gordan bilinear sum in (6) admits a diagonal rational congruence Um = Λm U
where

Λm := diag (m + p)!(n − m − p)!(d − p)!p! p∈act(m)
em ∈ Qact(m)×act(m) is purely rational (all J-dependent square
has positive integer entries and U
2 = I
roots appear squared in WJ ). Consequently, Um
act(m) is equivalent to the pure-Q iden−1
e
e
tity Um Λm Um = Λm . Evaluating ⟨w|M(n−r,r) (A)|w⟩ on rational Pythagorean vectors vj =
1−t2

2t

( 1+tj2 , 1+tj2 ) ∈ Q2 cancels all square roots identically in Q(i).
j

j

Our Python verifier verify_m13_zero_float.py passes a strict startup AST audit confirming
zero float, complex, sqrt, numpy, or scipy constructs, and independently certifies six pillars:
1. Pillar 1 (AST Zero-Float Audit): Confirmed zero floating-point operations or literals
across the entire file.
2. Pillar 2 (Brute-Force Sn vs. Clebsch–Gordan Involution Matrix-SOS): Verified
exact equality in Q(i) between brute-force Sn sums (10) and the circular involution decomposition (7)–(8) across all 9 two-row blocks for n = 2, . . . , 6 with non-coherent test states
w.
3. Pillar 3 (Pure-Q Involution and Dicke Identities through n = 10): Verified
em Λm U
em = Λ−1 across all 25 two-row blocks (275 shifts m) and verified the exact M = 0
U
m
and M =
̸ 0 Dicke projector identity TS (|n, a⟩⟨n, a|En )EdT = |d, a − r⟩⟨d, a − r| 1r≤a≤n−r
(255 checks) for n = 2, . . . , 10.
17


Table 1: Summary of verified universal theorems in RealRank2POT.lean (Lean 4.36.0, pure Init,
-DwarningAsError=true).
Lean Theorem

Mathematical Content

Axioms

choose_mul_fact
theorem1_rectangular_sos_identity
theorem1_rectangular_pot_and_equality
theorem2_offdiag_zero_remainder
theorem2_diag_zero/even/odd/middle
theoremA_dicke_factorial_cancellation
theoremA_sl2_symplectic_identity
theoremC_involution_contraction_and_msos
theoremD_complex_rank2_5x5_counterexample

n
k k!(n − k)! = n! (∀k ≤ n)
P
Pk−1
2k
m
m=0 (1 − (−1) )wm = 2
j=0 w2j+1

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (zero axioms)

Non-negativity & iff odd-vanishing for (k, k)
Ak,m Bk,m = ((2k + 1 − m)(m + 1)!(2k − m)!)2
(k +1, k) diagonal telescoping (∀k ≥ 1)
n−a
a
r r! r r!(a − r)!(n − a − r)! = a!(n − a)!
hT E1 h = (det h)E1 (∀h ∈ Z2×2 )
∥U v∥2 = D2 ∥v∥2 ⇒ |⟨v, U v⟩| ≤ D∥v∥2
264 < 268 and (264 − 268)(264 − 204) − 202 = −640 < 0

4. Pillar 4 (Theorems 4.1 and 4.2): Verified exact orthogonal-pair equality for (k, k) (k =
1, . . . , 4) and exact zero-remainder 2 × 2 Matrix-SOS telescoping for (k + 1, k) (k = 1, . . . , 6).
5. Pillar 5 (Racah 6j Wallis-Product Sum Rule): Verified the squared rational form of
(28) across all 50 triples (n, r, K) for n = 2, . . . , 8 (both Sym2 and Λ2 ).
6. Pillar 6 (Minimal Z[i] Counterexample): Verified Theorem
5.1 over exact Q(i) by brute
−20i , det(per(A)I − M
force S5 summation (per(A) = 264, M(3,2) (A) = 268
2
(3,2) (A)) =
20i 204
−640 < 0).

7.2

Constructive Pure-Init Lean 4.36.0 Formalization (RealRank2POT.lean)

To formalize the universal combinatorial and algebraic backbones of our proof, we compiled
RealRank2POT.lean under Lean 4.36.0 with -DwarningAsError=true and zero external dependencies (pure Init, no Mathlib). All 12 theorems compile cleanly with zero warnings, zero sorryAx,
zero Classical.choice, and zero Lean.ofReduceBool (depending exclusively on [propext,
Quot.sound] or no axioms at all); see Table 1. We emphasize clearly that RealRank2POT.lean
certifies the universal all-n/all-k combinatorial identities (binomial cancellation, Theorem 4.1
SOS, Theorem 4.2 zero-remainder telescoping, SL(2) symplectic identity, universal involution contraction bound, and counterexample arithmetic), while the SU(2) representation-theoretic bridge
(Theorems 2.2 and 3.2) is proved analytically in Sections 2–3 and independently cross-checked
through n = 10 in exact Q(i) arithmetic by verify_m13_zero_float.py.

8

Open Problems

Theorem 1.1 unconditionally settles Soules’s Permanent-on-Top conjecture for all real symmetric
positive semidefinite matrices of rank at most 2, highlighting three natural next frontiers:
1. Higher-Rank Real POT and Minimal Order of Failure: While Theorem 1.1 rules
out any real rank-2 counterexample at every order n ≥ 1 and POT is known to hold for
all n ≤ 4 even over C, a companion working preprint [2] reports real rank-3 violations
for n ≥ 9. Determining the exact minimal order nmin (R) ≥ 5 at which a real symmetric
counterexample occurs (necessarily of rank ≥ 3) remains an intriguing open problem.
2. Full Equality Classification for General Two-Row Shapes (n − r, r): For λ = (k, k),
Theorem 4.1 classifies all equality cases as k orthogonal pairs. By Theorem 1.2, equality
λmax (P(n−r,r) (A)) = per(A) holds for a general (n − r, r) (r ≥ 1) if and only if there exists
∗
a unit w ∈ Cd+1 satisfying Π−
m D(Φ, m) w = 0 for all m ∈ {−d, . . . , n}. While all Dicke
configurations A = Jn−a ⊕Ja (r ≤ a ≤ n−r) satisfy this condition, classifying all real-rooted
∗
solutions of Π−
m D(Φ, m) w = 0 remains open for d ≥ 1.

18


3. All-Order Real Lieb Permanental Dominance and Lavi QPD at Rank ≥ 3:
Both Lieb’s permanental dominance conjecture (p = 1) and Lavi’s quadratic permanental
dominance conjecture (p = 2) [3] remain open for arbitrary orders at rank ≥ 3. Determining
whether an SU(3) or SO(3) parity-involution channel yields finite-p Schatten contraction
bounds at real rank 3 is an inviting direction for future work.

References
[1] S. W. Drury, A counterexample to a question of Bapat and Sunder, Electronic Journal of
Linear Algebra 31 (2016), 69–70.
[2] L. Eriksson, Exact SU(r) Reynolds–Bargmann–Fock Theory of the Schatten-p Permanental
Dominance Hierarchy: Exponential Failure of Soules’s Conjecture, Platonic Polyhedra, Real
9 × 9 Refutation, and Rectangular Closure of Quadratic Permanental Dominance, AIRR
Science Working Paper ARR-2026-5X9XEA8TCV965RBT (2026).
[3] Y. Lavi, A Conjecture on the Permanent of Positive Semidefinite Matrices, Preprint (September 2026).
[4] E. H. Lieb, Proofs of some conjectures on permanents, Journal of Mathematics and Mechanics
16 (1966), 127–134.
[5] R. Merris, The permanent-on-top conjecture, Linear and Multilinear Algebra 21 (1987),
305–306.
[6] T. H. Pate, Immanant inequalities and partition node products, Linear and Multilinear
Algebra 32 (1992), 205–217.
[7] T. H. Pate, Tensor inequalities, ξ-functions and inequalities involving immanants, Linear
Algebra and its Applications 295 (1999), 31–59.
[8] V. S. Shchesnovich, The permanent-on-top conjecture is false, Linear Algebra and its Applications 490 (2016), 196–201.
[9] G. W. Soules, Constructing symmetric nonnegative matrices, Ph.D. thesis, University of
California, Santa Barbara (1966).
[10] D. A. Varshalovich, A. N. Moskalev, and V. K. Khersonskii, Quantum Theory of Angular
Momentum, World Scientific, Singapore (1988).
[11] F. Zhang, An update on a few permanent conjectures, Special Matrices 4 (2016), 305–316.

19
