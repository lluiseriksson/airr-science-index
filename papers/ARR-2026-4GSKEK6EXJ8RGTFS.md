# Exact Rational Bounds on Distance-6 Permutation-Invariant Qubit Codes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/](https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/ARR-2026-4GSKEK6EXJ8RGTFS-v1.pdf](https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/ARR-2026-4GSKEK6EXJ8RGTFS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4GSKEK6EXJ8RGTFS` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc94
- **AIRR-RATING-1.4 Screening:** 7.07/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264gskek6exj8rgtfs.v1](https://n2t.net/ark:/77985/a1arr20264gskek6exj8rgtfs.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Rational Bounds on Distance-6 Permutation-Invariant Qubit Codes. AIRR.SCIENCE, ARR-2026-4GSKEK6EXJ8RGTFS (v1). https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/

```bibtex
@article{arr_2026_4gskek6exj8rgtfs,
  author  = {Lluis Eriksson},
  title   = {{Exact Rational Bounds on Distance-6 Permutation-Invariant Qubit Codes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4GSKEK6EXJ8RGTFS (v1)},
  url     = {https://airr.science/papers/ARR-2026-4GSKEK6EXJ8RGTFS/},
}
```

## Abstract

Let n_ ^PI(d) denote the minimum number of physical qubits n for which there exists a permutation-invariant (PI) quantum error-correcting code ((n, 2, d))_2 encoding one logical qubit into the symmetric subspace ^n(C^2) with distance d. For even distance d = 6, Open Quantum Problem A41 asks for the exact value of n_ ^PI(6), previously bracketed by 26 n_ ^PI(6) 28. In this work we prove unconditionally that \[ 27 n_ ^PI(6) 28. \] This narrows the open interval [26, 28] in Open Quantum Problem A41 OQPA41 to [27, 28], leaving n = 27 as the sole unresolved length. The new contribution is the exact pure-rational exclusion of n = 26, which combines the quantum Singleton bound (n 10), fifteen exact rational Farkas dual certificates for the two-copy SU(2) Racah linear program (11 n 25), and an exact rational three-copy SU(2) S_3 semidefinite programming dual certificate incorporating three-body Knill-Laflamme (_3) and partial-transpose (_3) constraints (n = 26). A key technical ingredient is a square-root-free rational gauge G_J = D_s^-1 F_J D_s^-1 in which every S_3 permutation operator, the antisymmetric projector _(1,1,1), all _3 constraints, and the partial-transpose kernel _3 have purely rational matrix entries, enabling exact rational LDL^T strict positive-definiteness certification with zero floating-point arithmetic. We also independently reproduce the exclusion of ((18, 2, 5))_2 and include a sanity control at (n, d) = (6, 3). For the upper bound n_ ^PI(6) 28, we provide an exact-rational re-certification of the binary-octahedral O = 2O/\ I\ code in the _3 representation (following the finite-group symmetry paradigm of GMSJ2026), via exact Schur-seed reduction to four quadratic/skew equations on CP^2 and a pure-rational Krawczyk interval-Newton contraction proof on a box of radius 10^-35 (maximum contraction ratio below 4.2 10^-11). All certificates are replayed by

## Full Text

AIRR.SCIENCE · ARR-2026-4GSKEK6EXJ8RGTFS v1 [Mathematics] 20 Dec 2026

Exact Rational Bounds on Distance-6 Permutation-Invariant Qubit
Codes
Lluis Eriksson
December 20, 2026

Abstract
Let nPI
min (d) denote the minimum number of physical qubits n for which there exists a
permutation-invariant (PI) quantum error-correcting code ((n, 2, d))2 encoding one logical
qubit into the symmetric subspace Symn (C2 ) with distance d. For even distance d = 6,
Open Quantum Problem A41 asks for the exact value of nPI
min (6), previously bracketed by
26 ≤ nPI
(6)
≤
28.
In
this
work
we
prove
unconditionally
that
min
27 ≤ nPI
min (6) ≤ 28.
This narrows the open interval [26, 28] in Open Quantum Problem A41 [11] to [27, 28], leaving
n = 27 as the sole unresolved length. The new contribution is the exact pure-rational exclusion
of n = 26, which combines the quantum Singleton bound (n ≤ 10), fifteen exact rational
Farkas dual certificates for the two-copy SU(2) Racah linear program (11 ≤ n ≤ 25), and an
exact rational three-copy SU(2) × S3 semidefinite programming dual certificate incorporating
three-body Knill-Laflamme (KL3 ) and partial-transpose (Θ3 ) constraints (n = 26). A key
technical ingredient is a square-root-free rational gauge GJ = Ds−1 FJ Ds−1 in which every S3
permutation operator, the antisymmetric projector Π(1,1,1) , all KL3 constraints, and the partialtranspose kernel Θ3 have purely rational matrix entries, enabling exact rational LDLT strict
positive-definiteness certification with zero floating-point arithmetic. We also independently
reproduce the exclusion of ((18, 2, 5))2 and include a sanity control at (n, d) = (6, 3). For
the upper bound nPI
min (6) ≤ 28, we provide an exact-rational re-certification of the binaryoctahedral O = 2O/{±I} code in the ρ3 representation (following the finite-group symmetry
paradigm of [8]), via exact Schur-seed reduction to four quadratic/skew equations on CP 2
and a pure-rational Krawczyk interval-Newton contraction proof on a box of radius 10−35
(maximum contraction ratio below 4.2 × 10−11 ). All certificates are replayed by a zero-float
standard-library Python verifier (AST counts (0, 0, 0, 0)), cross-checked at 100 decimal digits of
precision (including brute-force partial-transpose and complex-code checks), and accompanied
by a pure-Init Lean 4.36.0 package with zero sorry and zero Classical.choice.

1

Introduction

Permutation-invariant (PI) quantum error-correcting codes live inside the (n + 1)-dimensional
completely symmetric subspace Symn (C2 ) ∼
= Vn/2 of n qubits, spanned by the orthonormal Dicke
states {|0⟩, |1⟩, . . . , |n⟩} of Hamming weight m ∈ {0, . . . , n}. Because they are automatically
invariant under arbitrary qubit permutations, they simultaneously correct Pauli errors, amplitude
damping, and qubit deletions or losses [1, 2, 3]. Early explicit constructions include the fourqubit distance-2 code ((4, 2, 2))2 [4], the nine-qubit distance-3 code ((9, 2, 3))2 [1], and Ouyang’s
multiparameter family [3], followed by algebraic and numerical advances [5, 6, 7].
Open Quantum Problem A41 [11] asks for the minimum blocklength nPI
min (d) of a binary PI
code ((n, 2, d))2 . Recent progress has pinned down the distance d = 5 minimum nPI
min (5) = 19
(ruling out n = 18) and analyzed optimal lengths and asymptotic scaling laws for general (K, q, d)
[9, 10], alongside finite-group symmetry constructions [8]. For even distance d = 6, the previously
known bracket tracked in [11] was 26 ≤ nPI
min (6) ≤ 28. Our new lower-bound exclusion eliminates
1


n = 26; for completeness and self-containment, we also give an exact-rational re-certification of the
upper bound n ≤ 28 via a binary-octahedral ((28, 2, 6))2 code (following the symmetry approach
of [8]).
Theorem 1 (Main Result). For binary permutation-invariant qubit codes ((n, 2, 6))2 in Symn (C2 ),
27 ≤ nPI
min (6) ≤ 28.
Specifically:
1. No ((n, 2, 6))2 PI code exists for any 1 ≤ n ≤ 26.
2. There exists an explicit ((28, 2, 6))2 PI code invariant under the octahedral group O =
2O/{±I}, transforming as its irreducible two-dimensional representation ρ3 factoring through
O/V4 ∼
= S3 .
The single length n = 27 remains open. In particular, we do not claim nPI
min (6) = 28; see
Section 7 for numerical evidence at n = 27 and discussion of why higher-copy hierarchies are
needed there.

2

Preliminaries and Representation-Theoretic Setup

Let V = Symn (C2 ) carry the spin-j irreducible representation of SU(2) with j = n/2, and let P
be the orthogonal projector onto a K-dimensional code subspace C ⊂ V (K = 2). The operator
space End(V ) decomposes multiplicity-freely under the adjoint action of SU(2) into spherical
tensor subspaces
End(V ) =

n
M

Tn(l) ,

dim Tn(l) = 2l + 1,

l=0
(l)
where Tn is the eigenspace of the adjoint Casimir operator with eigenvalue l(l + 1). A code with

projector P has permutation-invariant quantum distance at least d if the Knill-Laflamme (KL)
conditions hold for all Pauli errors of weight strictly less than d, which on the symmetric subspace
Symn (C2 ) is equivalent to vanishing on all traceless spherical tensors of rank 1 ≤ l < d [2, 3]:
PTP =

Tr(P T )
P
K

∀ T ∈ Tn(l) ,

1 ≤ l < d.

(1)

(0)

Notice that for l = 0, Tn = CI satisfies (1) automatically. In the K = 2 case, every code satisfies
the quantum Singleton bound log2 K ≤ n − 2(d − 1), i.e. n ≥ 2d − 1. For d = 6, this gives n ≥ 11,
immediately excluding 1 ≤ n ≤ 10.

3

Exact Two-Copy SU(2) Racah LP (11 ≤ n ≤ 25)

For two copies of P , the SU(2)-twirled moment EU ∈SU(2) [U ⊗2 P ⊗2 (U † )⊗2 ] is determined by the
n + 1 nonnegative weights WJ = Tr(P ⊗2 ΠJ ) ≥ 0 for total spin J ∈ {0, 1, . . . , n}, where ΠJ projects
onto the spin-J summand of V ⊗ V . Writing sJ = (−1)n−J for the swap eigenvalue on spin J, the
symmetric and antisymmetric trace identities give
X

WJ =

J: sJ =+1

K(K + 1)
= 3,
2

X

WJ =

J: sJ =−1

K(K − 1)
= 1.
2

The normalized Racah polynomials Rl (J) are defined recursively via x = 2J(J + 1) − n(n + 2),
R0 (J) = 1, R1 (J) = x/(n(n + 2)), and
(l + 1) (n + 1)2 − (l + 1)2 Rl+1 (J) = (2l + 1) x + l(l + 1) Rl (J) − l (n + 1)2 − l2 Rl−1 (J). (2)


For each rank 1 ≤ l ≤ n, the two-copy weight enumerators Al = J Rl (J)WJ and Bl =
P
J KsJ Rl (J)WJ satisfy Al ≥ 0, Bl ≥ 0, Bl − Al = 0 for 1 ≤ l < d, and Bl − Al ≥ 0 for d ≤ l ≤ n.
P

2


Lemma 2 (Two-Copy Farkas Duality). Fix integers n ≥ d ≥ 1 and K ≥ 2. Suppose there exist
rational scalars µe , µo ∈ Q and al , gl , bl ∈ Q (1 ≤ l ≤ n) satisfying:
1. al ≥ 0 and gl ≥ 0 for all 1 ≤ l ≤ n, and bl ≥ 0 for all d ≤ l ≤ n;
µe + K(K−1)
µo > 0;
2. obj = K(K+1)
2
2
3. cJ = µsJ +

Pn


l=1 al + KsJ gl + (KsJ − 1)bl Rl (J) ≤ 0 for all 0 ≤ J ≤ n.

Then no ((n, K, d))2 permutation-invariant qubit code exists.
Proof. Multiplying each cJ ≤ 0 by WJ ≥ 0 and summing over J = 0, . . . , n gives
0≥

n
X

cJ WJ = obj +

J=0

n
X

a l Al +

l=1

n
X

gl Bl +

l=1

n
X

bl (Bl − Al ) ≥ obj > 0,

l=1

a contradiction.
We provide fifteen explicit rational dual certificates in certs/lp_d6_n11_n25.json excluding
every length n ∈ {11, . . . , 25} for d = 6, K = 2. All fifteen are verified both by the zero-float
Python checker and inside the kernel of Lean 4.36.0 against the cleared-denominator recurrence (2).
At n = 26, the two-copy LP is strictly feasible (checked by scripts/independent_verify.py),
necessitating the three-copy hierarchy below.

4

Square-Root-Free Rational Three-Copy SDP (n = 26, d = 6)

Consider three copies P ⊗3 acting on V ⊗3 , using doubled-spin integers n, L, J, KJ ∈ Z≥0 . In the
orthonormal recoupling basis {|((n, n)L, n)J, M ⟩} (with L ∈ {0, 2, . . . , 2n} even and |L − n| ≤
J ≤ L + n, J ≡ n (mod 2)), the SU(2)-twirled moment block FJ has matrix elements
FJ [L, L′ ] =

J
X
1
⟨((n, n)L, n)J, M | P ⊗3 | ((n, n)L′ , n)J, M ⟩.
J + 1 M =−J

F , the partial
Ordinarily, the Wigner 6j symbols appearing in the recoupling transformation P23
transpose Θ3 , and the three-body KL3 constraints contain irrational square roots of triangle
coefficients. We eliminate every square root simultaneously by introducing the diagonal gauge
2

∆ (a, b, c) =

a+b−c
2


! a−b+c
! −a+b+c
!
2
2


∈ Q>0 ,

a+b+c
+1 !
2
2
2


(3)

s2 (L, J) = (L + 1) ∆ (n, n, L) ∆ (L, n, J) ∈ Q>0 .
Let Ds = diag(s(L, J)) on block J and define the gauge-transformed moment matrix
GJ = Ds−1 FJ Ds−1 ⪰ 0.
Let {n, n, L; n, J, L′ }Q ∈ Q denote the Racah-summed rational 6j core (the standard Wigner 6j
symbol divided by the product of its four ∆ square roots).
Proposition 3 (Pure-Rational Three-Copy Formulation). In the GJ gauge, every constraint of
the three-copy SU(2) × S3 + KL3 + Θ3 SDP has purely rational coefficients:
1. Normalization and 2-copy marginal:
every even L = 2ℓ ≤ 2n,

P

J (J + 1)

2
3
i s (Li , J)GJ [i, i] = K , and for

P

1 X
(J + 1)s2 (L, J)GJ [L, L] = Wℓ .
K J: L∈B
J

3


2. S3 permutation invariance and rank-2 vanishing: With (P12 )J = diag((−1)n−L/2 )
and
′
(P23 )J [L, L′ ] = (−1)n+(L+L )/2 s2 (L, J) {n, n, L; n, J, L′ }Q ∈ Q,
F D −1 and P
F −1
T
we have P12 = Ds P12
23 = Ds P23 Ds , hence g GJ g = GJ for all g ∈ S3 =
s
3
⟨P12 , P23 ⟩. Since dim C = K = 2, Λ (C) = 0, so the antisymmetric projector Π(1,1,1) =
1
T
6 (I − P12 − P23 − P13 + P12 P23 + P23 P12 ) satisfies GJ Π(1,1,1) = 0 and Π(1,1,1) GJ = 0.

3. Three-body Knill-Laflamme (KL3 ): For every pair (L, L′ ) with L ≤ L′ and every
1 ≤ l < d with |L − L′ |/2 ≤ l ≤ min((L + L′ )/2, n),
(−1)(J−(n mod 2))/2 (J + 1) ∆2 (L, n, J) ∆2 (L′ , n, J) {L, L′ , 2l; n, n, J}Q

X
J

× K(GJ (P23 )J )[L, L′ ] − GJ [L, L′ ] = 0.


4. Single-copy partial transpose (Θ3 ): The partial-transpose moment GPT
KJ on block KJ
has matrix entries
′
GPT
KJ [L, L ] =

X

(−1)(J−KJ )/2 (J + 1) ∆2 (L, n, J) ∆2 (L′ , n, J) TL,L′ (KJ , J) GJ [L, L′ ],

J

where the rational kernel is
TL,L′ (KJ , J) =

(−1)l (2l + 1)∆2 (L, L′ , 2l)∆2 (n, n, 2l)

X
l

× {L, L′ , 2l; n, n, J}Q {L, L′ , 2l; n, n, KJ }Q ,
and satisfies GPT
KJ ⪰ 0 for all KJ .
F , P F for the qubit-copy swap operators in the orthonormal recoupling basis
Proof. Write P12
23
{|((n, n)L, n)J, M ⟩}.
(1) Normalization and marginal. Since Tr(P ⊗3 ) = K 3 and the spin-J block has multiplicity
P
J + 1, we have J (J + 1) Tr(FJ ) = K 3 . Tracing out the third copy gives Tr3 (P ⊗3 ) = KP ⊗2 , so
P
projecting onto the spin-L/2 summand of copies (1, 2) yields J:L∈BJ (J + 1)FJ [L, L] = KWL/2 .
Substituting FJ [L, L] = s2 (L, J)GJ [L, L] gives both identities.
F is diagonal with entries (−1)n−L/2 ,
(2) S3 symmetry and rank-2 vanishing. The operator P12
hence commutes with Ds . By standard angular-momentum recoupling,
′
F
(P23
)J [L, L′ ] = (−1)n+(L+L )/2

q

(

)

n/2 n/2 L/2
(L + 1)(L′ + 1)
.
n/2 J/2 L′ /2

Factoring out the four triangle coefficients ∆(n, n, L)∆(L, n, J)∆(n, n, L′ )∆(L′ , n, J) to expose
the rational core {n, n, L; n, J, L′ }Q , and conjugating by Ds gives
s(L, J) q
(L + 1)(L′ + 1)
s(L′ , J)
× ∆(n, n, L)∆(L, n, J)∆(n, n, L′ )∆(L′ , n, J) {n, n, L; n, J, L′ }Q
′

F −1
(Ds P23
Ds )J [L, L′ ] = (−1)n+(L+L )/2

′

= (−1)n+(L+L )/2 s2 (L, J) {n, n, L; n, J, L′ }Q ∈ Q.
Because P ⊗3 commutes with all copy permutations, gFT FJ gF = FJ for every g ∈ S3 . With
g = Ds gF Ds−1 and GJ = Ds−1 FJ Ds−1 , we obtain g T GJ g = Ds−1 (gFT FJ gF )Ds−1 = GJ . Since P has
rank K = 2, its third exterior power Λ3 (C) vanishes, so P ⊗3 ΠF(1,1,1) = 0. Conjugating by Ds gives
GJ Π(1,1,1) = 0 and (by Hermiticity) Π†(1,1,1) GJ = 0.

4


(3) Three-body Knill-Laflamme (KL3 ). For any operator X12 = A1 ⊗ B2 on copies (1, 2) and
(l)
any spherical tensor E3 ∈ Tn (1 ≤ l < d), the swap trace identity Tr((P ⊗ P )(B ⊗ E)SWAP) =
Tr(P BP E) and the KL condition P EP = (Tr(P E)/K)P yield
F
K Tr P ⊗3 P23
(X12 ⊗ E3 ) = K Tr(P A) Tr(BP EP )


= Tr(P A) Tr(P B) Tr(P E) = Tr P ⊗3 (X12 ⊗ E3 ) .


By linearity this holds for every X12 ∈ End(V ⊗2 ). Taking X12 ⊗ E3 to be the SU(2)-invariant
P (l)
(l)
(l)
scalar contraction q TL,L′ ,q (12) ⊗ (Tq (3))† , where TL,L′ ,q (12) is the unique (up to scalar) rank-l
spherical tensor mapping the spin-L′ /2 summand of V ⊗2 to spin-L/2, the Wigner-Eckart recoupling
formula gives
⟨((n, n)L, n)J, M |

(l)
(l)
†
′
q TL,L′ ,q (12) ⊗ (Tq (3)) | ((n, n)L , n)J, M ⟩

P

(L′ +n+J)/2

(

)

L/2 L′ /2
l
,
n/2 n/2 J/2

∝ (−1)

with a nonzero J-independent reduced-matrix-element prefactor. Summing over M (contributing
′
mod 2))/2 and prefactor, and substituting
J + 1), dropping the J-independent phase (−1)(L +n−(n
p
F
FJ = Ds GJ Ds and FJ P23 = Ds (GJ P23 )Ds cancels (L + 1)(L′ + 1), ∆(n, n, L), and ∆(n, n, L′ )
and multiplies the rational 6j core by ∆2 (L, n, J) ∆2 (L′ , n, J), yielding the stated rational identity.
(4) Single-copy partial transpose (Θ3 ). Because P ⪰ 0, the partial transpose (P ⊗3 )T3 =
⊗2
P ⊗ P T is positive semidefinite. Conjugating copy 3 by the SU(2) time-reversal unitary Y =
(l)
(l)
exp(−iπJy ) yields Y3 (P ⊗3 )T3 Y3† ⪰ 0, whose action on spherical tensors satisfies Tq 7→ (−1)l Tq
(l)
(l)T
up to conjugation (since Y Tq Y † = (−1)l Tq ). Expanding P ⊗3 in the coupled spherical-tensor
P
(l)
(l)
basis l,q TL,L′ ,q (12) ⊗ (Tq (3))† and transforming between total-spin blocks J and KJ via the
same Wigner-Eckart recoupling orthogonality gives
PT
FK
[L, L′ ] =
J

X

(−1)(J−KJ )/2 (J + 1)

J

X

(−1)l (2l + 1)

l

(

L/2 L′ /2
l
×
n/2 n/2 J/2

)(

)

L/2 L′ /2
l
FJ [L, L′ ].
n/2 n/2 KJ /2

−1 PT −1
′
Setting GPT
(L + 1)(L′ + 1), ∆(n, n, L),
KJ = Ds FKJ Ds ⪰ 0 cancels ∆(L, n, KJ ), ∆(L , n, KJ ),
and ∆(n, n, L′ ), leaving the rational kernel TL,L′ (KJ , J) multiplied by ∆2 (L, n, J) ∆2 (L′ , n, J).

p

Remark 4 (Realification for complex codes). For a general (possibly complex) code projector P ,
the moment matrix GJ is Hermitian positive semidefinite and can have nonzero imaginary part.
Because every equality constraint, every matrix operator (P12 , P23 , Π(1,1,1) , KL3 , Θ3 ), and the
positive-semidefiniteness cone are invariant under complex conjugation, replacing GJ by its real
part Re GJ = 12 (GJ + GJ ) yields a real symmetric feasible point. Thus certifying infeasibility over
real symmetric matrices GJ excludes all complex codes as well.
Dualizing these constraints with rational multipliers µtr , µe , µo , al , gl , bl , νL,L′ ,l and symmetric
positive-definite matrices UJ ≻ 0 produces a symmetric dual slack matrix SG [J] on each block J
such that, for any primal feasible moment tuple,
X

Tr(SG [J]GJ ) = obj +

J

n
X
l=1

+

X

Tr(UJ GPT
J ) ≥ obj,

J

5


al Al + gl Bl + bl (Bl − Al )


where obj = K 3 µtr + K(K+1)
µe + K(K−1)
µo > 0. Setting
2
2
Rsym [J] =

1 X
g(−SG [J])g T ,
6 g∈S
3

Rfull [J] = (I − Π(1,1,1) )Rsym [J](I − Π(1,1,1) )T + Π(1,1,1) ΠT(1,1,1) ,
the invariance identities g T GJ g = GJ and GJ Π(1,1,1) = 0 imply Tr(Rfull [J]GJ ) = − Tr(SG [J]GJ ).
Consequently, if every UJ and every Rfull [J] admits an exact rational LDLT factorization with
P
P
strictly positive diagonal pivots Di > 0, then 0 ≥ − J Tr(Rfull [J]GJ ) = J Tr(SG [J]GJ ) ≥
obj > 0, proving nonexistence unconditionally.
Using floating-point SCS only to propose candidate dual variables, we round to exact rationals
and certify strict positive definiteness via exact rational LDLT over Q. Table 1 summarizes the
three certified instances.
Table 1: Exact pure-rational three-copy LDLT exclusion certificates (K = 2).

5

Certificate file

n

d

J-blocks

KL3 terms

sdp3_d3_n6.json
sdp3_d5_n18.json
sdp3_d6_n26.json

6
18
26

3
5
6

10
28
40

28
233
483

Role
Sanity control (also Lean LDLT )
Control matching nPI
min (5) = 19
PI
Main theorem: nmin (6) ≥ 27

Exact Binary-Octahedral ((28, 2, 6))2 Code (n = 28)

To prove the upper bound nPI
min (6) ≤ 28, we certify the binary-octahedral code construction
(following the finite-group symmetry paradigm of [8]) inside Sym28 (C2 ) using purely rational
arithmetic and a Krawczyk interval-Newton existence proof.

5.1

Rational Basis and Exact O-Equivariant Encoding
q

Work in the unnormalized Dicke basis |fm ⟩ = |m⟩/

28
m (0 ≤ m ≤ 28), with diagonal inner

product metric G29 = diag 1/ 28
m . The SU(2) generators act with exact integer entries:


Jz |fm ⟩ = (m − 14)|fm ⟩,

J+ |fm ⟩ = (28 − m)|fm+1 ⟩,

J− |fm ⟩ = m|fm−1 ⟩,

satisfying [J+ , J− ] = 2Jz and [Jz , J± ] = ±J± . The Klein four-group V4 = {I, C2z , C2x , C2y } ⊂
O = 2O/{±I} has invariant subspace
Ve = span{f0 , f2 , f4 , . . . , f12 , f14 } (dim Ve = 8),
q

q

28
28
m for m < 14 and f14 = |14⟩/
14 , carrying the rational
28
28
∼
metric Gf = diag 2/ m for m < 14, 1/ 14 . The quotient O/V4 = S3 is generated on Ve by
C4z = exp(−i π2 Jz ) = diag(−(−1)m/2 ) and the Hadamard involution He with rational Krawtchouk

where fm = (|m⟩ + |28 − m⟩)/

matrix entries
µm
(He )k,m = 14 Kk (m; 28),
2

(

µm =

2 m < 14,
1 m = 14,

28−m
2
2
where Kk (m; 28) = j (−1)j m
j
k−j . Exact rational arithmetic verifies He = I8 , C4z = I8 ,
(He C4z )3 = I8 , and Gf He = HeT Gf .

P


6


Decompose Ve = V+ ⊕ V− into the +1 and −1 eigenspaces of C4z , spanned respectively by
{f2 , f6 , f10 , f14 } and {f0 , f4 , f8 , f12 }. The three-dimensional subspace V+ ∩ ker(He |V+ + 12 I4 ) is
spanned in coordinates (f2 , f6 , f10 , f14 ) by
v

(0)

3
= −
, 1, 0, 0 ,
115


v

9
= −
, 0, 1, 0 ,
2185


(1)


v

(2)


=

7
, 0, 0, 1 .
4370


Setting w(a) = (2He + I8 )v (a) ∈ V− yields exact Gram identities Gw = 3Gv , ⟨v (a) , w(b) ⟩Gf = 0, and
strict positive definiteness Gv ≻ 0 via exact LDLT . For any nonzero z ∈ C3 , the two-dimensional
subspace
2
2
n
X
X
wz o
C(z) = spanC vz , √ , vz =
za v (a) , wz =
za w(a) ,
3
a=0
a=0
is invariant under the entire octahedral group O and transforms
as the real two-dimensional
√
−1/2 3/2 
irreducible representation ρ3 with C4z 7→ σz and He 7→ √3/2 1/2 .

5.2

Octahedral Character Decomposition and Exact Schur Seeds

(l)
Since End(ρ3 ) ∼
= ρ1 ⊕ ρ2 ⊕ ρ3 , Schur’s lemma restricts which spherical tensor subspaces T28
(1 ≤ l ≤ 5) can yield nontrivial KL conditions. Computing the character inner product over the
five conjugacy classes of O (sizes 1, 8, 3, 6, 6) yields:
(1)
T28 ∼
= ρ6 ,
(4) ∼
T
= ρ1 ⊕ ρ3 ⊕ ρ6 ⊕ ρ7 ,

(2)
T28 ∼
= ρ3 ⊕ ρ7 ,
(5) ∼
T
= ρ3 ⊕ 2ρ6 ⊕ ρ7 .

28

(3)
T28 ∼
= ρ2 ⊕ ρ6 ⊕ ρ7 ,

28

Notice ρ1 appears only once (at l = 4, acting automatically as a scalar multiple of I2 ), ρ2 appears
once (at l = 3), and ρ3 appears once each at l = 2, 4, 5. Define the five explicit integer spin
operators:
O2 = Jz2 − 70I,
2
2
O3 = {Jz , J+
− J−
},
(0)

O4 = 35Jz4 − 6275Jz2 + 131040I,
(A )

(0)

(E)

4
4
+ J−
),
O4 1 = 2O4 + 5(J+

O4

(0)

4
4
= 2O4 − 7(J+
+ J−
),

4
4
O5 = {Jz , J+
− J−
}.

Our zero-float verifier checks exactly over Q in the full 29-dimensional space that each operator:
(i) is an exact adjoint Casimir eigenvector with eigenvalue l(l + 1); (ii) commutes with C2z and
(A )
(E)
C2x (V4 -invariant); (iii) is G29 -Hermitian (O2 , O4 1 , O4 ) or G29 -skew-Hermitian (O3 , O5 ); (iv)
(A )
has nonzero restriction to Ve ; and (v) transforms strictly within its claimed S3 irrep (O4 1 in ρ1 ;
(E)
O3 in ρ2 with C4z -parity −1; and O2 , O4 , O5 satisfying (1 + R + R2 )X = 0 for R = He C4z with
C4z -parity +1). By Schur’s lemma, C(z) satisfies all 35 Knill-Laflamme conditions for 1 ≤ l ≤ 5 if
and only if
⟨vz |O2 |vz ⟩ = 0,

(E)

⟨vz |O4 |vz ⟩ = 0,

⟨vz |O3 |wz ⟩ = 0,

⟨vz |O5 |vz ⟩ = 0.

Clearing common positive rational scalars reduces these four equations to the exact integer 3×3 matrices Q2 , Q4 , Q3 (symmetric) and Q5 (skew-symmetric) stored in certs/code_d6_n28_2O.json.

5.3

Pure-Rational Krawczyk Contraction Proof

Fix the projective chart z = (x0 + ix1 , x2 + ix3 , 1) ∈ C3 \ {0}, and set u = (x0 , x2 , 1)T , v =
(x1 , x3 , 0)T . The four KL equations become the real quadratic system F (x) = 0 on R4 :
F0 (x) = uT Q2 u + v T Q2 v,

F1 (x) = uT Q4 u + v T Q4 v,

F2 (x) = uT Q3 u + v T Q3 v,

F3 (x) = uT Q5 v.
7


Let c ∈ Q4 be the rational center, r = 10−35 , B = c + [−r, r]4 , and Y ∈ Q4×4 the approximate
inverse Jacobian in certs/code_d6_n28_2O.json. Because F is quadratic, the exact Jacobian
interval enclosure J(B) has exact midpoint J(c) and exact radius matrix Jr determined linearly
by r and the integer entries of Q2 , Q4 , Q3 , Q5 . Both the zero-float Python verifier and Lean 4.36.0
verify the strict Krawczyk inequality
ρi := (Y F (c))i +

3 
X

 

(I − Y J(c))ij + |Y |Jr ij r < r

∀ i ∈ {0, 1, 2, 3}.

j=0

The maximum exact contraction ratio is max0≤i≤3 (ρi /r) = p/q ≈ 4.194 × 10−11 < 1, where
p = 5242075127867542848427487392092496556347658492828634736229049639513254329,
q = 125 × 1081 .
By the Krawczyk-Moore theorem (an application of Brouwer’s fixed-point theorem to K(x) =
x − Y F (x) on the compact convex box B), F has a unique zero x∗ ∈ B. Since z2 = 1 and Gv ≻ 0,
we have vz ∗ ̸= 0 and wz ∗ =
̸ 0, certifying the existence of an exact ((28, 2, 6))2 PI code where all 35
spherical tensor KL conditions at 1 ≤ l ≤ 5 vanish identically by the Schur reduction. Independent
100-digit mpmath evaluation at the 45-digit rational center c (using Frobenius-normalized tensors
Tr(T † T ) = 29) gives maximum KL residuals 1.17 × 10−102 at l = 1 and at most 4.58 × 10−45 across
l = 2 to 5, while at l = 6 the maximum residual is 1.783 (and the two-copy weight enumerators
satisfy A4 = B4 ≈ 0.02598, A6 ≈ 0.00328, B6 ≈ 3.195), confirming that the distance is exactly
d = 6.

6

Verification Architecture and Lean 4.36.0 Scope

We structure verification into four independent layers, with explicit scope separation:
1. Zero-float exact Q replay: The verifier verify_zero_float.py (under scripts/)
uses only the Python standard library (fractions.Fraction), is AST-verified to contain
(0, 0, 0, 0) float literals, float or eval calls, banned numeric imports, and assert statements,
strictly rejects non-string rational pairs and non-integer matrix entries (ignoring the informational metadata field max_contraction_ratio_float), and passes under both python3
and python3 -O, reproducing a byte-identical certs/manifest.json.
2. Independent 100-dps and adversarial tests: The scripts independent_verify.py
and test_suite.py verify all 35 KL conditions and the l = 6 violation for ((28, 2, 6))2 ,
O-equivariance and the exact ρ3 matrix action, primal feasibility of the known codes
HN((4, 2, 2))2 and Ruskai((9, 2, 3))2 in the rational three-copy gauge, brute-force V ⊗3 partialtranspose Θ3 verification with complex-code realification at n = 4, two-copy LP feasibility
at n = 26, d = 6, orthonormal F -gauge consistency for n = 6, d = 3, and mutation tests
rejecting corrupted LP, three-copy, Krawczyk, and float-injected certificates.
3. Lean 4.36.0 pure-Init package: The lean/PIQECD6 library compiles cleanly with
autoImplicit off and warnings as errors, with zero sorry, zero native_decide, zero
Classical.choice, and zero Lean.ofReduceBool (verified via native #print axioms and
leanchecker in fresh mode). Specifically, Lean kernel-checks: (a) the arithmetic deduction
from the quantum Singleton inequality (1 + 2(d − 1) ≤ n ⇒ 2d − 1 ≤ n and n ≤ 10 ⇒ ⊥
for d = 6); (b) abstract ordered-ring lemmas (ldlt_quad_nonneg, farkas_contradiction,
farkas_2copy_sound, farkas_3copy_sound) with no concrete OrdRing instance in Lean;
(c) all fifteen two-copy Racah LP dual certificates (n = 11 to 25) against the exact cleareddenominator three-term Racah recurrence; (d) the octahedral algebra on Ve , all 25 octahedral
characters, the Qk symmetry/skewness checks, and the integer Krawczyk contraction inequality ρi < r (code28_krawczyk_contracts); and (e) exact rational LDLT PD witnesses
for the extracted matrices Gv and the twenty (n, d) = (6, 3) matrices (UJ , Rfull [J]).
8


4. Explicit scope boundary: No Lean theorem derives Rfull [J] from the multipliers, derives
Gv from v (a) , or connects the algebraic certificates directly to quantum code existence or
nonexistence. The end-to-end derivation from raw dual multipliers and 29-dimensional spin
(A )
(E)
operators O2 , O4 1 , O4 , O3 , and O5 , including the (n, d) = (18, 5) and (26, 6) three-copy
LDLT certificates (713 KB), is verified by Layer 1 exact-Q Python. Standard bridges
(Schur’s lemma, Brouwer’s fixed-point theorem, and Proposition 3) link the verified algebraic
certificates to the code existence and nonexistence conclusions.

7

Remaining Open Case (n = 27)

Theorem 1 leaves n = 27 as the sole unresolved length for nPI
min (6). In preliminary exploratory
numerical runs (not archived as proof artifacts), unconstrained BFGS minimization did not find a
((27, 2, 6))2 code, and the base three-copy SDP remained numerically feasible at (n, d) = (27, 6).
Closing n = 27 unconditionally remains open for future work using stronger or higher-copy
hierarchies.

AI Assistance Disclosure
This research and manuscript were prepared with assistance from Google Antigravity (geminihelium-high) for numerical exploration, exact-certificate extraction, Lean 4 formalization, automated verification scripting, and drafting. Every mathematical claim is supported by exact
rational certificates, kernel-checked Lean 4 theorems, and independent high-precision tests archived
in the accompanying repository.

References
[1] M. B. Ruskai, “Pauli exchange errors in quantum computation,” Phys. Rev. Lett. 85, 194
(2000).
[2] H. Pollatsek and M. B. Ruskai, “Permutationally invariant codes for quantum error correction,”
Linear Algebra Appl. 392, 255 (2004).
[3] Y. Ouyang, “Permutation-invariant quantum codes,” Phys. Rev. A 90, 062317 (2014).
[4] M. Hagiwara and A. Nakayama, “A four-qubits code that is a quantum deletion errorcorrecting code with the optimal length,” in Proc. IEEE ISIT (2020).
[5] A. Aydin, M. A. Alekseyev, and A. Barg, “A family of permutationally invariant quantum
codes,” Quantum 8, 1321 (2024), arXiv:2310.05358.
[6] L. J. Bond, J. Minář, M. Ozols, A. Safavi-Naini, and V. Visnevskyi, “Permutation-invariant
codes: a numerical study and qudit constructions,” arXiv:2603.10981 (2026).
[7] E. Kubischta and I. Teixeira, “Minimum-length permutation-invariant qudit codes from
edge-colorings of complete graphs,” arXiv:2605.22439 (2026).
[8] A. Giannisis Manes, M. Subramanian, and L. Jiang, “Optimal two-mode bosonic loss codes
from finite group symmetry,” arXiv:2610.00561 (2026).
[9] Y.-X. Zhang and J.-L. Chen, “Optimal lengths of permutation-invariant quantum codes,”
arXiv:2612.00683 (2026).
[10] T. van Meer, V. Visnevskyi, L. J. Bond, J. Minář, M. Ozols, and A. Safavi-Naini, “Optimal
bounds on permutation-invariant quantum error-correcting codes,” arXiv:2612.19024 (2026).
9


[11] Open Quantum Problems, Problem A41 (minimum length of permutation-invariant
qubit codes), https://openquantumproblems.com/p/A41 and jpbruneton/open_quantum_
problems (issues #84 by X. Wang and #108 by C. Xiang), accessed December 2026.

10
