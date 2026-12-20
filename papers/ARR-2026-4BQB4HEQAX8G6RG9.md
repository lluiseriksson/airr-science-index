# Exact Plucker-Grassmannian L4 and L1 Extremal Laws, Universal Lambda^2(O(m)) Non-Hadamard Ceilings, Hierarchy Inversion on Ad(SU(4)) = Lambda^2(SO(6)), and Lie-Algebraic Realizability Barriers for Two-Qubit Gate Magic

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/](https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/ARR-2026-4BQB4HEQAX8G6RG9-v1.pdf](https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/ARR-2026-4BQB4HEQAX8G6RG9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4BQB4HEQAX8G6RG9` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Differential Geometry, Linear Algebra
- **Keywords:** Grassmannian, Plucker embedding, exterior square, two-qubit gate magic, stabilizer Renyi entropy, SU(4) = Spin(6), sine-distance matrix, Riemannian Hessian, Morse phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.36/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.25001286](https://doi.org/10.5281/zenodo.25001286) · **ARK:** [ark:/77985/a1arr20264bqb4heqax8g6rg9.v1](https://n2t.net/ark:/77985/a1arr20264bqb4heqax8g6rg9.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Plucker-Grassmannian L4 and L1 Extremal Laws, Universal Lambda^2(O(m)) Non-Hadamard Ceilings, Hierarchy Inversion on Ad(SU(4)) = Lambda^2(SO(6)), and Lie-Algebraic Realizability Barriers for Two-Qubit Gate Magic. AIRR.SCIENCE, ARR-2026-4BQB4HEQAX8G6RG9 (v1). https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/ https://doi.org/10.5281/zenodo.25001286

```bibtex
@article{arr_2026_4bqb4heqax8g6rg9,
  author  = {Lluis Eriksson},
  title   = {{Exact Plucker-Grassmannian L4 and L1 Extremal Laws, Universal Lambda^2(O(m)) Non-Hadamard Ceilings, Hierarchy Inversion on Ad(SU(4)) = Lambda^2(SO(6)), and Lie-Algebraic Realizability Barriers for Two-Qubit Gate Magic}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4BQB4HEQAX8G6RG9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4BQB4HEQAX8G6RG9/},
  doi     = {10.5281/zenodo.25001286},
}
```

## Abstract

How flat can a decomposable unit bivector u ^ v in Gr(2, R^m) or an exterior-square orthogonal matrix Lambda^2(Q) in O(C(m,2)) (Q in O(m)) be in entrywise l4 and l1 norms? Via the explicit real-structure basis {i(I x Y), X x Y, Y x I, i(Y x X), i(Y x Z), Z x Y} of Lambda^2(C^4), the 15-dimensional Pauli transfer matrix R_U in Ad(SU(4)) subset SO(15) of every two-qubit unitary U in SU(4) is signed-permutation equivalent, entry by entry, to Lambda^2(Q(U)) for Q(U) in SO(6). We prove four self-contained theorems uniting Plucker-Grassmannian geometry, spectral graph theory on S^1, and Riemannian Morse theory on so(m). First, rotating (u, v) in SO(2) to annihilate sum u_j^3 v_j and pairing centered Cauchy-Schwarz with a two-square SOS certificate proves in five lines that min_{Gr(2,R^m)} ||u ^ v||_4^4 = 3/m^2 for all m >= 3, with complete iff equality characterization and explicit saturators for every m >= 3. Second, deriving the exact cyclic tridiagonal Green inverse of S_ij(theta) = |sin(theta_j - theta_i)| on [0, pi) and combining Fiedler-AM-GM with strict convexity of tan(Delta/2) proves in six lines that lambda_max(S(theta)) <= cot(pi/(2m)) and max_{Gr(2,R^m)} ||u ^ v||_1 = cot(pi/(2m)). Third, summing over all C(m,2) columns proves universal O(1) non-Hadamard gaps on Lambda^2(O(m)) (||Lambda^2(Q)||_4^4 >= (3/2)(1 - 1/m) -> 3/2 > 1 and ||Lambda^2(Q)||_1 <= C(m,2) cot(pi/(2m))), plus the exact Hadamard weighing law Lambda^2(H_m/sqrt(m)) = (2/m) W(C(m,2), m^2/4). At m = 6, every two-qubit gate U in SU(4) obeys ||R_U||_4^4 >= 5/4 > 57/50 = ||O_15*||_4^4 (M_2(U) <= log2(64/9) ~ 2.830075 bits) and ||R_U||_1 <= 30 + 15 sqrt(3) ~ 55.980762 < 57 = ||O_15*||_1, strictly excluding the ambient SO(15) Hadamard-core benchmark in both norms. Fourth, we prove complete l4 and Morse-index hierarchy inversion under SO(6) -> Ad(SU(4)): the explicit six-Pauli gate U_{15,9} = (II + iXI + iYX + iYY - iYZ + iZI)/sqrt(6) lifts D_1 G_6 to W(15,9)/3 (||R||_4^4 = 5/3, ||R||_1 = 45, Hessian {8/9^[10], 32/9^[5]} > 0, index 0), whereas D_1 C_6/sqrt(5) flips from index 0 on SO(6) to a Morse-index-5 saddle point (||R||_4^4 = 219/125, ||R||_1 = 51, Hessian {-64/625^[5], 184/125^[6], 232/125^[4]}). By S_m-Schur decomposition on so(m), we derive the exact universal Hessian spectrum of G_m for all m >= 3, proving an exact Morse phase transition at m = 7 -> 8 (index 0 for 3 <= m <= 7, including non-global local rigidity at m = 7 beaten by Lambda^2(-O_7*), to index C(m-1,2) for all m >= 8), alongside exact SO(4) Hodge reduction. Backed by 34 zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks, and 33 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-4BQB4HEQAX8G6RG9 v1 [Mathematics] 9 Dec 2026

Exact Plücker–Grassmannian ℓ4 and ℓ1 Extremal Laws,
Universal Λ2(O(m)) Non-Hadamard Ceilings,
Hierarchy Inversion on Ad(SU(4)) = Λ2(SO(6)),
and Lie-Algebraic Realizability Barriers for
Two-Qubit Gate Magic
Lluis Eriksson
Independent Researcher, Eriksson Lab
https://airr.science

December 9, 2026

Abstract
How flat can a decomposableunit bivector u ∧ v ∈ Gr(2, Rm ) or an exterior-square
orthogonal matrix Λ2 (Q) ∈ O m
(Q ∈ O(m)) be in entrywise ℓ4 and ℓ1 norms? Beyond
2
classical Grassmannian geometry, this question directly governs two-qubit non-stabilizer
quantum gate magic: via the explicit real-structure basis {i(I⊗Y ), X⊗Y, Y ⊗I, i(Y ⊗X), i(Y ⊗
Z), Z ⊗ Y } of Λ2 (C4 ), the 15-dimensional Pauli transfer matrix RU ∈ Ad(SU(4)) ⊂ SO(15)
of every two-qubit unitary U ∈ SU(4) is signed-permutation equivalent, entry by entry, to
Λ2 (Q(U )) for Q(U ) ∈ SO(6).
We prove four self-contained theorems uniting Plücker–Grassmannian geometry, spectral
graph theory on S 1 , and
P Riemannian Morse theory on so(m). First, by rotating (u, v)
in SO(2) to annihilate j u3j vj and pairing centered Cauchy–Schwarz with a two-square
sum-of-squares certificate, we prove in five lines that for every m ≥ 3,
min

u∧v∈Gr(2,Rm )

∥u ∧ v∥44 =

3
,
m2

P
with equality iff u2j + vj2 = 2/m for all j and j (uj + ivj )4 = 0 (explicitly attained for
every m ≥ 3). Second, we derive the exact cyclic tridiagonal Green inverse of the sinedistance matrix Sij (θ) = | sin(θj − θi )| for arbitrary angle partitions on [0, π) and combine
a Fiedler–AM–GM identity with strict convexity of tan(∆/2) to prove in six lines that
λmax (S(θ)) ≤ cot(π/(2m)) for all m ≥ 3 and all θ ∈ Rm , yielding the sharp Grassmannian
ℓ1 law
 π 
max m ∥u ∧ v∥1 = cot
.
2m
u∧v∈Gr(2,R )

Third, summing both laws over the m
columns of Λ2 (Q) proves universal O(1) non2
2
Hadamard gaps on Λ (O(m)) for all m ≥ 4: ∥Λ2 (Q)∥44 ≥ 32 (1 − 1/m) → 32 > 1 and
√


√
2 2 m 3/2
∥Λ2 (Q)∥1 ≤ m
, alongside the exact weighing law Λ2 (Hm / m) =
2 cot(π/(2m)) ∼ π
2
m
2
2
2 4
mW
2 , m /4 (∥Λ ∥4 = 2 − 2/m). At m = 6, this establishes unconditional Lie-algebraic
57
⋆ 4
∥4 (giving
realizability barriers for every two-qubit gate U ∈ SU(4): ∥RU ∥44 ≥ 54 > 50
= ∥O15
√
⋆
M2 (U ) ≤ log2 (64/9) ≈ 2.830075 bits) and ∥RU ∥1 ≤ 30 + 15 3 ≈ 55.980762 < 57 = ∥O15
∥1 ,
⋆
strictly excluding the rational SO(15) Hadamard-core matrix O15 in both norms. Fourth, we
Λ2

prove a complete ℓ4 hierarchy inversion under SO(6) −−→ Ad(SU(4)): the Grover reflection
5
4
G6 = I6 − 13 J6 (∥G6 ∥44 = 14
9 ) maps to the exact weighing matrix W (15, 9)/3 (∥R∥4 = 3 ,
[10]

[5]

∥R∥1 = 45) with strictly positive-definite Riemannian Hessian { 89 , 32
} > 0 on so(6)
9
√
(Morse index 0), whereas the conference matrix C6 / 5 (strictly locally rigid on SO(6) at

1


6
219
4
5 ) flips to an unstable Morse-index-5 saddle point (∥R∥4 = 125 , ∥R∥1 = 51, exact Hessian
64 [5] 184 [6] 232 [4]
, 125 , 125 }), establishing strict ℓ1 -vs.-ℓ4 bifurcation inside SU(4). We also derive
{− 625
closed-form Grover and O7⋆ exterior laws, exact Hodge self-dual/anti-self-dual reduction on

SO(4), and a universal Sm -Schur Riemannian Hessian formula on so(m) for all Gm (m ≥ 3)

revealing an exact Morse phase transition at m = 7 → 8 (index 0 for 3 ≤ m ≤ 7, index m−1
2
for all m ≥ 8). Backed by 34 zero-import constructive
Lean 4.36.0 theorems (0 sorry, 0
√
Classical.choice), 16 AST-pure exact-Q/Q( d) checks, and 33 adversarial pytest tests.

1

Introduction

For an orthogonal matrix O ∈ O(N ), entrywise delocalization is quantified by the fourth-power
P
4 and the entrywise ℓ1 -norm ∥O∥ = P |O |. By Cauchy–Schwarz,
norm ∥O∥44 = i,j Oij
1
i,j √ij
∥O∥44 ≥ 1 and ∥O∥1 ≤ N 3/2 , with equality in either bound iff N O is a real Hadamard
matrix [5, 6]. Even when N ̸≡ 0 (mod 4), the optimal O(N ) matrices approach flatness
within O(1/N ): for instance, in dimension N = 15, the rational Hadamard-core polar matrix
57
⋆ = 1K − 1 J
⋆ 4
⋆
O15
4 15
20 15 ∈ SO(15, Q) achieves ∥O15 ∥4 = 50 = 1.14 and ∥O15 ∥1 = 57 [3].
A fundamentally sharper obstruction arises when O is constrained to lie inside a proper
Lie subgroup of O(N ). In quantum resource theory, the non-identity Pauli transfer matrix
RU ∈ SO(4n − 1) of an n-qubit unitary gate U ∈ SU(2n ) governs the 2-stabilizer Rényi gate
magic [8, 1]:
!
1 + ∥RU ∥44
M2 (U ) := − log2
.
(1)
4n
For n = 2 qubits, RU lies in the 15-dimensional adjoint image Ad(SU(4)) ⊂ SO(15), whose
dimension is only 15 compared to dim SO(15) = 105. While the explicit two-qubit gate
U15,9 = √16 (II + iXI + iY X + iY Y − iY Z + iZI) ∈ SU(4) (the Clifford-reflection spinor lift of
e 6 = diag(−1, 1, 1, 1, 1, 1)G6 ∈ SO(6)) realizes a weighing matrix W (15, 9)/3 with ∥RU ∥4 = 5
G
15,9 4
3
(M2 = log2 6 ≈ 2.584963 bits; cf. [1]), it remained open whether any two-qubit gate can beat
5
57
⋆ 4
⋆
3 —or even approach the ambient SO(15) benchmark ∥O15 ∥4 = 50 = 1.14 and ∥O15 ∥1 = 57!
The key structural bridge is the classical exceptional isomorphism SU(4)/{±I4 } ∼
= SO(6) [4]
6
2
∼
∼
lifted to the adjoint representation: because su(4) = so(6) = Λ (R ), the adjoint image
Ad(SU(4)) ⊂ SO(15) is precisely the exterior-square subgroup Λ2 (SO(6))! Crucially, in Section 4
we prove explicitly (using the six odd-Y two-qubit Paulis as a real-structure basis of Λ2 (C4 )) that
the 15 non-identity two-qubit Paulis correspond one-to-one, up to signs, with the 15 coordinate
bivectors ea ∧ eb (1 ≤ a < b ≤ 6). Consequently, for every U ∈ SU(4),

RU = Π Λ2 Q(U ) ΠT


Q(U ) ∈ SO(6)


for a fixed signed permutation matrix Π, preserving both ∥RU ∥44 = ∥Λ2 (Q(U ))∥44 and ∥RU ∥1 =
∥Λ2 (Q(U ))∥1 identically!
This identification turns two-qubit gate-magic optimization into a universal geometric problem

on the real Grassmannian Gr(2, Rm ) and the exterior-square subgroup Λ2 (O(m)) ⊂ O m
2 :
every column of Λ2 (Q) is a decomposable unit bivector u ∧ v ∈ Gr(2, Rm ) satisfying the quadratic
Plücker relations!
Summary of main results. We prove four self-contained theorems valid across all m ≥ 3:
• Theorem 2.1 (Universal Grassmannian ℓ4 Law): For every m ≥ 3, every unit bivector
u ∧ v ∈ Gr(2, Rm ) satisfies ∥u ∧ v∥44 ≥ m32 , proved in five lines via SO(2) gauge alignment
P
( u3j vj = 0), centered Cauchy–Schwarz, and a two-square SOS certificate, with complete
equality characterization and explicit saturators for all m ≥ 3.

2


• Theorem 3.1 (Sine-Distance Spectral Bound & Grassmannian ℓ1 Law): Deriving
the exact cyclic tridiagonal inverse of Sij (θ) = | sin(θj − θi )| and applying Fiedler–AM–

π
GM with strict convexity of tan(∆/2) proves in six lines that λmax (S(θ)) ≤ cot 2m
for all m ≥ 3 and θ ∈ Rm (with
strict drop whenever any angles coincide), yielding

π
maxGr(2,Rm ) ∥u ∧ v∥1 = cot 2m .
• Theorem 4.2 (Universal Λ2 (O(m)) Non-Hadamard Ceilings & Ad(SU(4)) TwoQubit
Barriers): For all m ≥ 3 and Q ∈ O(m), ∥Λ2 (Q)∥44 ≥ 32 (1 − 1/m) and ∥Λ2 (Q)∥1 ≤
m
5
57
4
U ∥4 ≥ 4 > 50 =
2 cot(π/(2m)). At m = 6, every two-qubit gate U ∈ SU(4) obeys ∥R
√
⋆ ∥4 (M (U ) ≤ log (64/9) ≈ 2.830075 bits) and ∥R ∥ ≤ 30 + 15 3 ≈ 55.980762 <
∥O15
2
U 1
2
4
⋆ ∥ . Moreover, every real Hadamard matrix H /√m maps to an exact weighing
57 = ∥O15
m
1
 m2 
√
2
2 ∥4 = 2 − 2/m.
matrix Λ2 (Hm / m) = m
W m
,
with
∥Λ
4
2
4
Λ2

• Theorem 5.1 (Hierarchy Inversion on SO(6) −→ Ad(SU(4)), Universal Schur
e 6 = D1 (I6 −
Morse Phase Transition, and Hodge Reduction): Under Λ2 , G
1
5
3 J6 ) ∈ SO(6) maps to W (15, 9)/3 ( 3 , ∥R∥1 = 45) with strictly positive-definite Hes√
[10]
[5]
sian { 89 , 32
} > 0 on so(6) (Morse index 0), while Ce6 = D1 C6 / 5 ∈ SO(6) flips from
9
Morse index 0 on SO(6) to an unstable Morse-index-5 saddle point ( 219
125 , ∥R∥1 = 51, Hessian
[5]

[6]

[4]

64
184
232
{− 625
, 125
, 125
}). By Sm -Schur decomposition on so(m), we further establish the
universal closed-form Hessian spectrum of Gm for all m ≥ 3, proving an exact Morse phase
transition
from index 0 (3 ≤ m ≤ 7, including non-global local rigidity at m = 7) to index
m−1
(m ≥ 8), alongside closed-form Λ2 (Gm ), Λ2 (−O7⋆ ), and SO(4) Hodge reduction.
2

2

Exact Universal ℓ4 Law on the Real Grassmannian Gr(2, Rm )

Identify a point P ∈ Gr(2, Rm ) with a decomposable unit bivector u ∧ v ∈ Λ2 (Rm), where
u, v ∈ Rm form an orthonormal basis of P (∥u∥2 = ∥v∥2 = 1, u · v = 0). Its m
2 Plücker
P
coordinates are pij := ui vj −uj vi (1 ≤ i < j ≤ m), which satisfy i<j p2ij = ∥u∥22 ∥v∥22 −(u·v)2 = 1
and are invariant (up to overall sign) under O(2) changes of orthonormal basis of P .
Theorem 2.1 (Exact Universal Grassmannian ℓ4 Law). For every integer m ≥ 3 and every
orthonormal pair u, v ∈ Rm ,
∥u ∧ v∥44 :=

(ui vj − uj vi )4 ≥

X
1≤i<j≤m

3
.
m2

2
Equality holds if and only if u2j + vj2 = m
for all j = 1, . . . , m and

In particular, equality is attained for every m ≥ 3:
vk =

(2)

4
j=1 (uj +qivj ) = 0.
2
by the regular m-gon uk = m
cos 2πk
m ,

Pm

q

2
2πk
m sin m (k = 0, . . . , m − 1) for all m ̸= 4, and for m = 4 by the rotated semicircle


π
πk
√1
uk = √12 cos π8 + πk
(k = 0, 1, 2, 3).
4 , vk = 2 sin 8 + 4

Proof. Consider the smooth 2π-periodic rotation u(θ) = cos θ u+sin θ v, v(θ) = − sin θ u+cos θ v
inside the 2-plane span(u, v). Because u(θ) ∧ v(θ) = u ∧ v is independent of θ, we may choose θ∗
P
∗ 3
∗
minimizing f (θ) := ∥u(θ)∥44 on [0, 2π]. Differentiating yields f ′ (θ∗ ) = 4 m
j=1 uj (θ ) vj (θ ) = 0.
P
m
∗
∗
3
Renaming (u(θ ), v(θ )) back to (u, v), we have j=1 uj vj = 0.

3


Now expand the double sum directly:
2∥u ∧ v∥44 =

m
X

(ui vj − uj vi )4

i,j=1
m
X

=2

u4i

i=1

m
X


m
X

vj4 − 8

j=1
2

u3i vi

i=1

m
X


uj vj3 + 6

j=1

m
X

u2i vi2

2

i=1

= 2AB + 6C ,

(3)

m
m
4
4
2 2
3
where A := m
j=1 uj , B :=
j=1 vj , C :=
j=1 uj vj , and the cross term vanishes by
i ui vi = 0.
Thus ∥u ∧ v∥44 = AB + 3C 2 .
Define the rescaled variables x := mA, z := mB, and y := mC ≥ 0. By Cauchy–Schwarz on
P 2
P 2
u
j j =
j vj = 1, we have x ≥ 1 and z ≥ 1.

P

P

P

P

1
1
1
2
4
2
• If x = 1, then u2j = m
for all j, so C = m
j vj = m , i.e. y = 1, giving m ∥u ∧ v∥4 =
xz + 3y 2 = z + 3 ≥ 4 > 3. The same holds if z = 1, or more generally whenever y ≥ 1
(since xz + 3y 2 ≥ 1 + 3 = 4 > 3).

P

• Assume now x > 1, z > 1, and y < 1. Set t := x −1 > 0 and w :=
1 − y ∈ (0, 1]. Applying

1
1
and vj2 − m
yields
Cauchy–Schwarz to the centered vectors u2j − m


2

m 
X

1  2
1 
w2 = (1 − y)2 = m
u2j −
≤ (x − 1)(z − 1) = t(z − 1),
vj −
m
m
j=1

(4)

2

so z ≥ 1 + wt . Substituting into xz + 3y 2 − 3 gives the exact two-square sum-of-squares
certificate:


m2 ∥u ∧ v∥44 − 3 ≥ (1 + t) 1 +

w2 
+ 3(1 − w)2 − 3
t

w2
+ 4w2 − 6w + 1
t
√
w 2
=
t− √
+ (2w − 1)2 ≥ 0.
t
= t+

(5)

This proves (2).
For equality in (2), the SOS certificate (5) forces 2w − 1 = 0 and t = w, i.e. w = t = 12
3
1
3
(hence A = 2m
, C = 2m
), together with equality
in (4), which gives z = 1 + w2 /t = 32 (B = 2m
)

1
1
1
2
2
2
and proportionality vj − m = κ uj − m for all j. Taking inner product with uj − m gives
2
−w = κt =⇒ κ = −1, so u2j +vj2 = m
for all j = 1, . . . , m. Conversely, setting zk := uk +ivk ∈ C
P
P
1 P
2
2
4
( k |zk | = 2, k zk = 0), the identity 2∥u ∧ v∥44 = 16
j,k (z̄j zk − zj z̄k ) expands identically as
2∥u ∧ v∥44 =

m
m
m
2
2
2
3 X
1 X
1 X
|zk |4 −
|zk |2 zk2 +
zk4 .
8 k=1
2 k=1
8 k=1

(6)

2
2
2
for all k, the middle term vanishes because k |zk |2 zk2 = m
When |zk |2 = m
k zk = 0, leaving
Pm
3
1 P
3
4
4
2
4
̸ 4 the regular
∥u ∧ v∥4 = m2 + 16 | k zk | , which equals m2 iff k=1 zk = 0. Finally, for m =

P

m-gon zk =

q

P

P
Pm−1 4
2 2πik/m
2
satisfies m−1
k=0 zk = 0 and
k=0 zk = 0 (since 2, 4 ̸≡ 0 (mod m)), while
me
P 2iθ
π
πk
for m = 4 the rotated angles θk = 8 + 4 (k = 0, 1, 2, 3) satisfy 2θk = π4 + πk
e k = 0) and
2 (
P
π
4iθ
k
4θk = 2 + πk ( e
= 0).

4


3

Exact Cyclic Tridiagonal Inverse and the Universal Grassmannian ℓ1 Law

We now establish the sharp dual ℓ1 ceiling on Gr(2, Rm ) via an elementary six-line spectral
theorem for the sine-distance matrix on the circle.
Theorem 3.1 (Sine-Distance Spectral Bound and Universal Grassmannian ℓ1 Law). Let m ≥ 3
be an integer.
(a) Exact cyclic tridiagonal Green inverse: For any r ≥ 2 strictly ordered angles
0 ≤ ϕ1 < ϕ2 < · · · < ϕr < π with consecutive arc lengths ∆k := ϕk+1 − ϕk > 0
P
(1 ≤ k ≤ r − 1) and ∆r := ϕ1 + π − ϕr > 0 ( rk=1 ∆k = π), the r × r symmetric sinedistance matrix Sab (ϕ) := | sin(ϕb − ϕa )| is invertible, and its exact inverse T = S(ϕ)−1 is
cyclic tridiagonal (indices modulo r):
Tk,k = −

cot ∆k−1 + cot ∆k
,
2

1
,
2 sin ∆k

Tk,k+1 = Tk+1,k =

(7)

with all other entries equal to 0 (when r = 2, T1,2 = T2,1 = 2 sin1 ∆1 + 2 sin1 ∆2 = sin1∆1 ).
(b) Universal
spectral ceiling:
For every θ = (θ1 , . . . , θm ) ∈ Rm , the largest eigenvalue of

m
S(θ) = | sin(θj − θi )| i,j=1 satisfies
π
,
λmax S(θ) ≤ cot
2m


(8)

with equality if and only if the angles θ1 , . . . , θm are pairwise distinct modulo π and
π
for all k).
equispaced (∆k = m
(c) Exact universal Grassmannian ℓ1 law: For every orthonormal pair u, v ∈ Rm ,
∥u ∧ v∥1 :=


|ui vj − uj vi | ≤ cot

X
1≤i<j≤m

π
,
2m


(9)

with equality attained uniquely (up to O(2)
q plane rotationqand signed permutations of

coordinates) by the regular semicircle uk =

2
πk
m cos m , vk =

2
πk
m sin m (k = 0, . . . , m − 1).

Proof. (a) Fix j ∈ {1, . . . , r} and set f (a) := | sin(ϕa − ϕj )| = sin(ϕa − ϕj ) for ϕa ∈ [ϕj , ϕj + π].
Because S(ϕ) and T are invariant under simultaneous cyclic shifts ϕa 7→ ϕa + α (mod π), we
may assume ϕj = 0 without loss of generality, so f (a) = sin ϕa (0 = ϕ1 < ϕ2 < · · · < ϕr < π).
For any k ∈ {2, . . . , r − 1}, writing ϕk−1 = ϕk − ∆k−1 and ϕk+1 = ϕk + ∆k gives


sin(ϕk − ∆k−1 ) sin(ϕk + ∆k )
+
= sin ϕk cot ∆k−1 − cos ϕk + sin ϕk cot ∆k + cos ϕk
sin ∆k−1
sin ∆k
= (cot ∆k−1 + cot ∆k ) sin ϕk ,
r −∆r−1 )
so (T S)k,1 = 0. At k = r, using ϕ1 = 0 and ϕr = π − ∆r gives sin(ϕ
− (cot ∆r−1 +
sin ∆r−1
sin 0
cot ∆r ) sin ϕr + sin ∆r = − cos(π − ∆r ) − cos ∆r = 0, so (T S)r,1 = 0. Finally, at k = 1 (ϕ1 = 0,
ϕ2 = ∆1 , ϕr = π − ∆r ),

(T S)1,1 =
(For r = 2, S =


0
sin ∆1
sin ∆1
0


sin ∆1
sin(π − ∆r )
1 1
+
= + = 1.
2 sin ∆1
2 sin ∆r
2 2

and T = sin1∆1 ( 01 10 ) directly.) Hence T S(ϕ) = Ir .
5


(b) Reduce all θj modulo π into [0, π), and let 0 ≤ ϕ1 < · · · < ϕr < π be the r distinct
P
angles occurring with positive integer multiplicities c1 , . . . , cr ≥ 1 ( ra=1 ca = m). If r = 1, then
π
S(θ) = 0 and λmax = 0 < cot( 2m
). Assume r ≥ 2. Since duplicate rows/columns share identical
entries, the nonzero eigenvalues of S(θ) coincide with those of the irreducible positive-off-diagonal
r × r matrix D1/2 S(ϕ)D1/2 , where D = diag(c1 , . . . , cr ). By the Perron–Frobenius theorem [7],
λ := λmax (S(θ)) > 0 admits a strictly positive eigenvector u > 0 satisfying D1/2 S(ϕ)D1/2 u = λu.
Setting w := D−1/2 u > 0 gives S(ϕ)Dw = λw, hence T w = λ−1 Dw where T = S(ϕ)−1 is given
by (7).
Dividing the k-th entry of T w = λ−1 Dw by wk > 0 and summing over k = 1, . . . , r yields
the Fiedler–AM–GM identity:
r
r
r
r
X
X
X
X
m
ck
(T w)k
1
=
=
= −
cot ∆k +
λ
λ
w
2
sin
∆k
k
k=1
k=1
k=1
k=1

≥

r 
X
k=1

1
− cot ∆k
sin ∆k


wk+1
wk
+
wk
wk+1

r
X

=

tan


k=1

∆k
2


(10)

,

wk+1
wk
1
∆
wk + wk+1 ≥ 2 and sin ∆ − cot ∆ = tan( 2 ) on (0, π). Since t 7→ tan(t/2) is strictly convex
d2
1
2
on (0, π) ( dt
2 tan(t/2) = 2 sec (t/2) tan(t/2) > 0), Jensen’s inequality gives

using

r
X
∆k
m
tan
≥
λ
2
k=1


π
≥ r tan
2r


π
≥ m tan
,
2m


(11)

where the final step holds because t 7→ tant t is strictly increasing on (0, π2 ) (as (t sec2 t − tan t) =

2t−sin 2t
π
> 0), so r tan 2r
= π2 · tan(π/(2r))
is strictly decreasing in r ≥ 2! Dividing (11) by m
π/(2r)
2 cos2 t
π
and inverting yields (8). Equality requires r = m (all angles distinct mod π), ∆k = m
for all k
(strict convexity), and w1 = · · · = wm (equality in AM–GM).
pair u, v ∈ Rm , write (uk , vk ) = xk (cos θk , sin θk ) with xk =
q (c) For any orthonormal
P
2
2
2
u2k + vk2 ≥ 0, so m
k=1 xk = ∥u∥2 + ∥v∥2 = 2. Then |ui vj − uj vi | = xi xj | sin(θj − θi )|, and
Rayleigh–Ritz together with (8) yields immediately
∥u ∧ v∥1 =


1 T
1
π
x S(θ) x ≤ λmax S(θ) ∥x∥22 ≤ cot
.
2
2
2m


Equality forces x to be a positive multiple of the constant Perron eigenvector 1 (so xk =
π
for all k) and θk equispaced modulo π (∆k = m
). Conversely, uk =

q

πk
2
m cos m , vk =

q

q

2
m
πk
2
m sin m

P
2πik/m = 0) and achieves equality.
is automatically orthonormal for all m ≥ 3 (since m−1
k=0 e

4

Universal Λ2 (O(m)) Non-Hadamard Ceilings and Ad(SU(4))
Two-Qubit Barriers

For any Q ∈ O(m), the exterior-square matrix Λ2 (Q) ∈ O m
has entries Λ2 (Q)(ij),(kl) =
2
Qik Qjl − Qil Qjk (1 ≤ i < j ≤ m, 1 ≤ k < l ≤ m). Every column (k, l) of Λ2 (Q) is the
decomposable unit bivector q (k) ∧ q (l) ∈ Gr(2, Rm ) formed by columns k and l of Q.
Before stating our universal barriers, we record the explicit entry-by-entry identification
between two-qubit Pauli transfer matrices and Λ2 (SO(6)).


Lemma 4.1 (Exact Entry-by-Entry Identification Ad(SU(4)) = Λ2 (SO(6))). Inside the 6dimensional complex space Λ2 (C4 ) = {A ∈ C4×4 : AT = −A} equipped with the Hodge star
P
(∗A)ij = 12 k,l εijkl Akl and Hermitian inner product ⟨A, B⟩ = 14 Tr(A† B), the real 6-dimensional
subspace V6 := {A ∈ Λ2 (C4 ) : ∗A = Ā} has the orthonormal basis of six odd-Y Pauli matrices:
(e1 , e2 , e3 , e4 , e5 , e6 ) := i I ⊗ Y, X ⊗ Y, Y ⊗ I, i Y ⊗ X, i Y ⊗ Z, Z ⊗ Y .


6

(12)


The spin action A 7→ U AU T defines the double cover Φ : SU(4) → SO(6) via Qab (U ) =
∼
1
†
T
→ so(6) maps the 15
4 Tr(ea U eb U ), and the induced Lie-algebra isomorphism dΦ : su(4) −
skew-Hermitian Pauli generators iP (P ∈ P2 \ {I}) one-to-one onto the 15 coordinate bivectors
±2(ea ∧ eb ), with 12 dΦ(iP ) given explicitly by:
IX ↔ −(e3 ∧e4 )
IY ↔ −(e4 ∧e5 )
IZ ↔ −(e3 ∧e5 )

XI ↔ +(e1 ∧e2 )
XX ↔ +(e5 ∧e6 )
XY ↔ +(e3 ∧e6 )

XZ ↔ −(e4 ∧e6 )
Y I ↔ −(e2 ∧e6 )
Y X ↔ +(e1 ∧e5 )

Y Y ↔ +(e1 ∧e3 )
Y Z ↔ −(e1 ∧e4 )
ZI ↔ +(e1 ∧e6 )

ZX ↔ +(e2 ∧e5 )
ZY ↔ +(e2 ∧e3 )
ZZ ↔ −(e2 ∧e4 )

Consequently, there is a fixed 15×15 signed permutation matrix Π such that RU = Π Λ2 (Q(U )) ΠT
for every U ∈ SU(4), and in particular ∥RU ∥44 = ∥Λ2 (Q(U ))∥44 and ∥RU ∥1 = ∥Λ2 (Q(U ))∥1 .
Proof. Each Pauli tensor with a single factor Y is purely imaginary and skew-symmetric
(Y T = −Y , I T = I, X T = X, Z T = Z). Direct evaluation of ∗P on the six odd-Y Paulis
gives ∗(IY ) = +IY , ∗(Y X) = +Y X, ∗(Y Z) = +Y Z and ∗(XY ) = −XY , ∗(Y I) = −Y I,
∗(ZY ) = −ZY ; multiplying the first three by i ensures ∗ea = ēa for all a = 1, . . . , 6, with
1
†
−1 = U † = U T ,
4 Tr(ea eb ) = δab . Because ∗ is C-linear and U ∈ SU(4) satisfies det U = 1 and U
T

one has ∗(U AU T ) = U (∗A)U ; taking complex conjugates gives ∗(U AU T ) = U (∗A)U T , so
A 7→ U AU T commutes with the anti-linear involution τ (A) := ∗A and preserves both V6 =
{A : τ (A) = A} and ⟨·, ·⟩. Hence Φ : SU(4) → O(6) is a continuous homomorphism, and
itP ) at t = 0
connectedness of SU(4) with Φ(I4 ) = I6 forces Q(U ) ∈ SO(6). Differentiating Φ(e

1
T
†
yields the skew-symmetric 6 × 6 matrix dΦ(iP )ab = 4 Tr ea (iP eb + eb (iP ) ) , whose direct
evaluation on all 15 Paulis produces the single nonzero pair ±2(ea eTb − eb eTa ) tabulated above.
Since Ad(Φ(U ))(dΦ(iP )) = Q(U ) dΦ(iP ) Q(U )T = dΦ(iU P U † ) and conjugation by Q ∈ SO(6)
acts on the orthonormal basis {ea ∧ eb } of so(6) by Λ2 (Q), the Pauli transfer matrix RU equals
Π Λ2 (Q(U )) ΠT entry by entry.
Theorem 4.2 (Universal Λ2 (O(m)) Non-Hadamard Ceilings and Ad(SU(4)) Barriers).
(a) Universal Λ2 (O(m)) ℓ4 and ℓ1 barriers: For every integer m ≥ 3 and every Q ∈ O(m),
4
Λ (Q) 4
2

3
1
≥
1−
,
2
m


!


Λ (Q) 1 ≤
2

m
π
.
cot
2m
2


(13)

m
is strictly separated from Hadamard
2
∥Λ2 (Q)∥1
m−3
1
4
≤
m 3/2
2m → 2 in ℓ , and satisfies

In particular, for every m ≥ 4, Λ2 (O(m)) ⊂ O
flatness by an O(1) gap 32 (1 − 1/m) − 1 =
cot(π/(2m))
p

(m2 )

(2)

√
→ 2 π 2 ≈ 0.900316 < 1 in ℓ1 .

(b) Plücker 3-term parity obstruction and Hadamard weighing law: For every m ≥ 4,
no matrix in Λ2 (O(m)) can have constant entry modulus (each 3-term Plücker relation
w1 + w2 + w3 = 0 forbids ±1 ± 1 ± 1 = 0 and satisfies the Cauchy–Lagrange fourth-moment
law 2(w14 + w24 + w34 ) = (w12 + w22 + w32 )2 ). Moreover, for every real Hadamard matrix
 m2 
√
2
Hm ∈ {±1}m×m (4 | m), Λ2 (Hm / m) = m
is an exact weighing matrix with
W m
2 , 4
√
2
4
Λ2 (Hm / m) 4 = 2 − ,
m

√
m2 (m − 1)
Λ2 (Hm / m) 1 =
.
4

(14)

(c) Unconditional Lie-algebraic realizability barriers for two-qubit gates (m = 6):
For every two-qubit unitary gate U ∈ SU(4),
5
57
⋆ 4
= 1.25 >
= 1.14 = ∥O15
∥4 ,
4
50
√
⋆
∥RU ∥1 ≤ 30 + 15 3 ≈ 55.980762 < 57 = ∥O15
∥1 < 153/2 ≈ 58.094750,
∥RU ∥44 ≥

7

(15)
(16)


and hence two-qubit stabilizer Rényi gate magic obeys the unconditional Lie-algebraic ceiling
max M2 (U ) ≤ log2

U ∈SU(4)


64
9


≈ 2.830075 bits < log2


800
107


≈ 2.902389 bits < 3 bits.
(17)

Proof. (a) Each of the m
of Λ2 (Q) is a decomposable unit bivector q (k)∧q (l) ∈ Gr(2, Rm ).
2 columns
m
m 3
3
2
4
Summing (2) and (9)
over all
2 columns immediately gives ∥Λ (Q)∥4 ≥ 2 m2 = 2 (1 − 1/m)


π
π
2m
−1
and ∥Λ2 (Q)∥1 ≤ m
2 cot 2m . The asymptotic limits follow from cot( 2m ) = π + O(m ) and


q

m
m
√
2 = 2 + O(1).

(b) For any m ≥ 4, any 4-tuple a < b < c < d, and any column (k, l), the Plücker identity
W(ab),(kl) W(cd),(kl) − W(ac),(kl) W(bd),(kl) + W(ad),(kl) W(bc),(kl) = 0 writes w1 + w2 + w3 = 0. If all
entries had equal nonzero modulus c, then wr = ±c2 , contradicting ±1 ± 1 ± 1 ̸= 0 (mod 2).
Moreover, w3 = −(w1 + w2 ) gives 2(w14 + w24 + (w1 + w2 )4 ) = 4(w14 + 2w13 w2 + 3w12 w22 +
2w1 w23 + w24 ) = (2w12 + 2w1 w2 + 2w22 )2 = (w12 + w22 + w32 )2 . For a real Hadamard matrix
Hm ∈ {±1}m×m , every 2 × 2 minor Hik Hjl − Hil Hjk is a difference of two ±1 terms, hence lies
√
2
in {0, ±2}, so every nonzero entry of Λ2 (Hm / m) has modulus m
. Since each row has squared
 m2 
2
m
2
2
ℓ -norm 1, each row has exactly 4 nonzero entries ± m (a weighing matrix W m
2 , 4 ), giving
 m2 16
√
√
m2 (m−1)
m m2
2
2
2
.
∥Λ2 (Hm / m)∥44 = m
4
2 · 4 · m4 = 2 − m and ∥Λ (Hm / m)∥1 = 2 · 4 · m =
6
1
57
3
5
11
π
(c) Apply Lemma 4.1 and set m = 6 in (13): 2 (1 − 6 ) = 4 > 50 (gap 100 ), and 2 cot( 12
)=
√
√
√
4
15(2 + 3) = 30 + 15 3 < 57 (since 15 3 < 27 ⇐⇒ 675 < 729). Substituting ∥RU ∥4 ≥ 45


into (1) at n = 2 gives M2 (U ) ≤ − log2 1+5/4
= log2 64
16
9 .

Figure 1: (a) Universal Λ2 (O(m)) non-Hadamard ℓ4 floor 32 (1 − 1/m) → 23 (Theorem 4.2)
√
compared against Hadamard exterior squares Λ2 (Hm / m) (2 − 2/m), Grover exterior squares
⋆ ( 57 < 5 ). (b) Exact
Λ2 (Gm ), Λ2 (O7⋆ ), and the unreachable SO(15) Hadamard-core point O15
50
4
Grassmannian ℓ1 compression ratio cot(π/(2m))/
⋆ (57).
Ad(SU(4)) (≤ 55.981) from O15

5

q

√
m
2 2
2 → π ≈ 0.900316, strictly separating

Hierarchy Inversion on Ad(SU(4)) = Λ2 (SO(6)) and Exact Rational Riemannian Hessians

On the base group O(6) (and inside SO(6) upon multiplying
by the single-row
sign reflection
√
√
D1 := diag(−1, 1, 1, 1, 1, 1), since det G6 = det(C6 / 5) = det Q6 = det(H2 / 2 ⊗ G3 ) = −1 and
8


left-multiplication by D1 preserves all entry moduli, both ℓ4 /ℓ1 norms, and the full Riemannian
Hessian spectrum on so(6)), we compare four completely explicit 6 × 6 orthogonal benchmarks:


√
T
• the signed symmetric conference matrix Ce6 := D1 C6 / 5 ∈ SO(6), where C6 = 10 1C5
borders the 5 × 5 Paley circulant (C5 )ij = 0 (i = j), +1 (j − i ≡ ±1 mod 5), −1
(j − i ≡ ±2 mod 5), giving ∥Ce6 ∥44 = 65 = 1.20 (strictly locally rigid on SO(6) with Hessian
[5]

4
{ 25
, 85

[10]

} > 0 [2, 3]);

e 6 := D1 Q6 ∈ SO(6), where Q6 = S6 (S T S6 )−1/2 is
• the signed Ehlich–Wojtas polarmatrix Q
6
T S = (4I + 2J ) ⊕ (4I + 2J )),
A B
the polar factor of S6 = B
(A
=
J
−
2I
,
B
=
J
,
S
3
3
3
6
3
3
3
3
6
−A
√

10
≈ 1.220040 and ∥Λ2 (Q6 )∥44 ≈ 1.712949;
achieving ∥Q6 ∥44 = 401−40
225
√
√
• the signed tensor product D1 (H2 / 2⊗G
3 ) ∈ SO(6) (shown in Figure 2(b)), with ∥H2 / 2⊗
√
142
2
4
G3 ∥44 = 11
9 ≈ 1.222222 and ∥Λ (H2 / 2 ⊗ G3 )∥4 = 81 ≈ 1.753086;

e 6 := D1 (I6 − 1 J6 ) ∈ SO(6), far less flat on SO(6) at
• the signed Grover reflection G
3
14
4
e6∥ =
∥G
4
9 ≈ 1.555556.
⋆ := 1 K − 1 J
For reference at N = 15, the ambient Hadamard-core polar benchmark O15
4 15
20 15 ∈
SO(15, Q) (where K15 is the normalized symmetric 15 × 15 core of H16 = H2⊗4 with row sums
⋆ eigenvalues {−1[8] , +1[7] } and det O ⋆ = +1)
−1 and spectrum {−1[1] , +4[7] , −4[7] }, giving O15
15
57
⋆
4
⋆
achieves ∥O15 ∥4 = 50 and ∥O15 ∥1 = 57 [3]. Remarkably, applying the exterior-square functor
∼
e 6 relative to all three flatter SO(6)
Λ2 : SO(6) −
→ Ad(SU(4)) inverts√ the ℓ4 standing of G
e
e
benchmarks (C6 , Q6 , and D1 (H2 / 2 ⊗ G3 )) and reverses the Morse stability index of Ce6 !

Table 1: Exact comparison of base O(m) matrices vs. their exterior squares Λ2 (Q) ∈ O m
2
across m = 3, . . . , 8, showing the universal Plücker floor 32 (1 − 1/m), closed-form Grover /
Hadamard / conference / O7⋆ values, and exact Riemannian Morse indices on so(m).


m

m
2

Matrix Q ∈ O(m)

∥Q∥44

Plücker Floor

∥Λ2 (Q)∥44

∥Λ2 (Q)∥1

3
4
5
6
6
6
7
7
8
8

3
6
10
15
15
15
21
21
28
28

G3 = I3 − 23 J3
H4 /2 ∼ G4
G5 = I5 − 25 J5
1
G6 =
√ I6 − 3 J 6
C6 / 5 (conf.)
Q6 (Ehlich–Wojtas)
G7 = I7 − 72 J7
−O7⋆ ∈ SO(7)
1
G√
8 = I8 − 4 J 8
H8 / 8 (Hadamard)

11/9
1
29/25
14/9
6/5
1.220040
103/49
1.204682
11/4
1

1
9/8 = 1.125
6/5 = 1.200
5/4 = 1.250
5/4 = 1.250
5/4 = 1.250
9/7 ≈ 1.286
9/7 ≈ 1.286
21/16 = 1.3125
21/16 = 1.3125

11/9 ≈ 1.222222
3/2 = 1.500000
194/125 = 1.552000
5/3 ≈ 1.666667
219/125 = 1.752000
1.712949
723/343√≈ 2.107872
72 2
2853
1372 − 343 ≈ 1.782585
49/16 = 3.062500
7/4 = 1.750000

5
12
26
45
51
48.298
69
√
54 + 18 2 ≈ 79.456
98
112

ℓ1 Ceiling
√
3 √
3 ≈ 5.196
6(1 + 2) ≈ 14.485
π
10 cot( 10
√) ≈ 30.777
30 + 15√3 ≈ 55.981
30 + 15√3 ≈ 55.981
30 + 15 3 ≈ 55.981
π
21 cot( 14
) ≈ 92.007
π
21 cot( 14
) ≈ 92.007
π
28 cot( 16
) ≈ 140.766
π
) ≈ 140.766
28 cot( 16

Morse idx
0
0 ({1[6] })
0
0 (rigid)
5 (saddle)
—
0 (local)
—
21 (saddle)
—

Theorem 5.1 (Hierarchy Inversion, Closed-Form Exterior Laws, Hodge Reduction, and Exact
Rational Hessians).
(a) Universal Grover exterior-square law and G6 7→ W (15, 9)/3: For every m ≥ 3, the
2
Grover reflection Gm := Im − m
Jm ∈ O(m) satisfies
(m − 1)(m4 − 16m3 + 96m2 − 224m + 192)
,
2m3
!

4(m − 2)
m
4
Λ2 (Gm ) 1 =
+
.
1−
m
m
2
4

Λ2 (Gm ) 4 =

(18)
(19)

e 6 = D1 G6 ∈ SO(6) lifts in Spin(6) ∼
In particular, at m = 6, G
= SU(4) to the explicit six1
e 6 ) = 1 W (15, 9)
√
Pauli gate U15,9 = 6 (II +iXI +iY X +iY Y −iY Z +iZI) and satisfies Λ2 (G
3
e 6 )∥4 = 5 and ∥Λ2 (G
e 6 )∥1 = 45
(every row has 9 entries ± 13 and 6 zeros), achieving ∥Λ2 (G
4
3

9


(M2 (U15,9 ) = log2 6 bits, + log2 (50/27)-bit surplus over product
gates). By contrast, at
√
√
1−2
2
1
⋆
m = 7, the Hadamard-core polar matrix O7 := 2√2 K7 + 14√2 J7 ∈ O(7, Q( 2)) (where
(K7 )ij = +1 for (j − i) mod 7 ∈ {1, 2, 4} and −1 for (j
√ − i) mod 7 ∈ {0, 3, 5, 6}, including
diagonal −1, so det O7⋆ = −1 and −O7⋆ ∈ SO(7, Q( √2)) with identical exterior square
72 2
723
Λ2 (−O7⋆ ) = Λ2 (O7⋆ )) satisfies ∥Λ2 (−O7⋆ )∥44 = 2853
1372 − 343 ≈ 1.782585 < 343 ≈ 2.107872 =
√
∥Λ2 (G7 )∥44 and ∥Λ2 (−O7⋆ )∥1 = 54 + 18 2 ≈ 79.455844.
(b) Exact conference exterior-square
and SU(4) ℓ1 -vs.-ℓ4 bifurcation: The signed
√
e
conference matrix C6 = D1 C6 / 5 ∈ SO(6) maps under Λ2 to a purely rational orthogonal
matrix Λ2 (Ce6 ) ∈ SO(15, Q) with entry moduli {0[30] , ( 15 )[135] , ( 25 )[60] }, giving
√ 4
219
5
Λ2 (C6 / 5) 4 =
= 1.752 > ,
125
3

√
Λ2 (C6 / 5) 1 = 51 > 45 =

Λ2 (G6 ) 1 ,

√
5
219
reversing the ℓ4 ordering of G6 and C6 / 5 from SO(6) ( 65 < 14
9 ) to Ad(SU(4)) ( 3 < 125 )
and demonstrating strict ℓ1 -vs.-ℓ4 separation inside SU(4).
(c) Universal Sm -Schur Riemannian Hessian law, Morse phase transition at m =
7 → 8, and so(6) stability reversal: Equipping so(m) with the Frobenius inner product
⟨A, B⟩ = Tr(AT B) (orthonormal basis Epq = √12 (epq − eqp ), 1 ≤ p < q ≤ m), the group
2

homomorphism Λ2 (etA Q) = et dΛ (A) Λ2 (Q) yields the exact Riemannian gradient condition
W ◦3 W T ⊥ dΛ2 (so(m)) and Hessian quadratic form (W := Λ2 (Q), DA := dΛ2 (A)):
Hess g(Q)[A, A] = 12

X

2
Wrc
(DA W )2rc + 4

r,c

X

3
2
Wrc
(DA
W )rc .

(20)

r,c

2
For every m ≥ 3, Gm = Im − m
Jm is an exact critical point of g(Q) = ∥Λ2 (Q)∥44
(m−1
(m−1)
2 )
whose Hessian commutes with the Sm -action on so(m) = vstd
⊕ vhook
(where vstd =
{u1T − 1uT : u ⊥ 1} and vhook = {A ∈ so(m) : A1 = 0}) and has exact universal rational
eigenvalues

8(m − 2)(3m2 − 20m + 36)
> 0
m3

4 (m − 4)4 − 12(m − 4)2 − 16
λhook (m) = −
m3
λstd (m) =

(mult. m − 1),

(21)


(22)

mult.

m−1
2


.

Hence
g(Gm ) undergoes an exact Morse phase transition at the critical root m∗ =
q Hess√
4 + 6 + 2 13 ≈ 7.6347:
(

Morse Hess g(Gm ) =


0
m−1
2

if 3 ≤ m ≤ 7,
if m ≥ 8.

In particular:
• G3 on so(3) (dim 3): {( 89 )[2] , 4[1] } > 0 (Morse index 0); H4 /2 ∼ G4 on so(4) (dim 6):
264 [4]
[6]
Hess g = I6 , {1[6] } > 0 (index 0); G5 on so(5) (dim 10): {( 108
125 ) , ( 125 ) } > 0 (index
0);
e 6 on so(6) (dim 15, g = 5 , W (15, 9)/3): {( 8 )[10] , ( 32 )[5] } > 0 (index 0, Tr = 80 ),
• G
3
9
9
3
certifying strict local ℓ4 -rigidity of U15,9 in SU(4);
[15] , ( 1720 )[6] } > 0 (index 0, a strict non-global lo• G7 on so(7) (dim 21): {( 172
343 )
343
cal minimum beaten globally by Λ2 (−O7⋆ )), whereas G8 on so(8) (dim 28) drops to
[7]
{(− 38 )[21] , ( 51
8 ) } (index 21);

10


√

184 [6]
232 [4]
64 [5]
• Ce6 = D1 C6 / 5 on so(6) (dim 15, g = 219
125 ): spectrum (− 625 ) , ( 125 ) , ( 125 )
(Morse index 5, Tr = 1968
125 ), proving complete stability inversion from SO(6) (index
0) to Ad(SU(4)) (index 5).
(d) Exact Hodge self-dual/anti-self-dual reduction on SO(4): Under the orthogonal
Hodge-star splitting Λ2 (R4 ) = Λ2+ ⊕ Λ2− , every Q ∈ SO(4) maps to a pair (RL , RR ) ∈
SO(3) × SO(3) with




3
X
1
4
(RL )2ij (RR )2ij  ,
Λ2 (Q) 4 = ∥RL ∥44 + ∥RR ∥44 + 6
4
i,j=1

(23)

explicitly attaining 32 whenever RL , RR have disjoint 3-element permutation supports (e.g.
Q = H4 /2).
2
Proof. (a) For Gm = Im − m
Jm , every 2 × 2 minor Gik Gjl − Gil Gjk falls into three exact cases:
2 2
2 2
4
• Diagonal (i, j) = (k, l) (1 entry per row): (1 − m
) − (m
) =1− m
.
2
2
2 2
2
• One shared index (2(m − 2) entries per row): ± (1 − m
)(− m
) − (− m
) = ±m
.


2 2
2 2
) − (− m
) = 0.
• Disjoint indices ( m−2
entries per row): (− m
2


m
4 4
2 4
Summing fourth powers and absolute values across all m
2 rows gives 2 (1− m ) +2(m−2)( m )
and (19); expanding (m−4)4 +32(m−2) = m4 −16m3 +96m2 −224m+192 yields (18). At m = 6,
e 6 ) = 1 W (15, 9)
1 − 64 = 13 and 26 = 13 , so every row has 1 + 8 = 9 entries ± 13 and 6 zeros, i.e. Λ2 (G
3
e 6 )∥4 = 5 and ∥Λ2 (G
e 6 )∥1 = 45. In the Clifford real-structure basis (12), e† eb + e† ea =
with ∥Λ2 (G
a
4
b
3
P
2δab I4 , so for any unit vector v ∈ R6 the
A(v) := 6a=1 va ea is skew-symmetric and unitary,
√ matrix
and the product U15,9 = A(e1 )A(1/ 6)† = √16 (II + iXI + iY X + iY Y − iY Z + iZI) ∈ SU(4)


e 6 . Since
acts on V6 by the composition of Householder reflections Re1 R1/√6 = D1 G6 = G
every single-qubit gate U1 ∈ SU(2) satisfies ∥RU1 ∥44 ≥ ∥G3 ∥44 = 11
9 on SO(3) (hence M2 (U1 ) ≤
1+11/9
9
− log2 4 = log2 5 ), every product gate obeys M2 (U1 ⊗ U2 ) ≤ log2 81
25 ≈ 1.6960 bits, giving
√

1−2√ 2
1
⋆
√
U15,9 a + log2 50
27 -bit surplus. For O7 = 2 2 K7 + 14 2 J7 , since (K7 )ij = +1 on {1, 2, 4} mod 7
and −1 on {0, 3, 5, 6} mod 7 (diagonal −1), we have K7 1 = −1 and hence O7⋆ 1 = −1, while the
⊥ form three conjugate unit-modulus pairs of product +1; thus det O ⋆ = −1,
six eigenvalues on 1√
7
√
2 (−O ⋆ ) = Λ2 (O ⋆ ). Exact evaluation in Q( 2) over all 441 entries
so −O7⋆ ∈ SO(7, Q( 2)) with Λ√
7
7
√
72 2
2 (−O ⋆ )∥ = 54 + 18 2.
yields ∥Λ2 (−O7⋆ )∥44 = 2853
−
and
∥Λ
1
7
1372
343
√
√
6×6 has integer entries and C / 5 has denominator
(b) Because
5, every 2 × 2
6
√ C6 ∈ {0, ±1}
1
minor of C6 / 5 lies in 5 {−2, −1, 0, 1, 2}. Direct counting over the 225 pairs gives 30 zeros,
√
135 entries ± 15 , and 60 entries ± 52 (verifying 135+240
= 15 = ∥W ∥22 ), yielding ∥Λ2 (C6 / 5)∥44 =
25
√
135·1+60·16
219
135·1+60·2
2
= 1095
= 255
625
625 = 125 and ∥Λ (C6 / 5)∥1 =
5
5 = 51.
tA
(c) Along the geodesic Q(t) = e Q (A ∈ so(m)), functoriality of Λ2 gives W (t) := Λ2 (Q(t)) =

2
2 + O(t3 ))W , where D = dΛ2 (A) ∈ so m
etDA W = (I + tDA + t2 DA
acts by DA (ea ∧ eb ) =
A
2
P
(Aea ) ∧ eb + ea ∧ (Aeb ). Expanding g(Q(t)) = r,c Wrc (t)4 to second order yields g ′ (0) =
4 Tr((W ◦3 W T )T DA ) and (20).
2
4
2
1
For Gm = Im − m
Jm , write a := 1 − m
and b := m
, and let Pstd := m
BB T be the orthogonal
projector onto vstd = 1 ∧ 1⊥ , where B(ij),k = δik − δjk ; then W = Λ2 (Gm ) = I − 2Pstd .
Permutation symmetry P Gm P T = Gm (P ∈ Sm ) implies that M := W ◦3 W is symmetric and
Sm -invariant, hence orthogonal to every skew-symmetric DA (so Gm is a critical point for
(m−1
(m−1)
2 )
every m ≥ 3), and Hess g(Gm ) commutes with Sm on so(m) = vstd
⊕ vhook
. By Schur’s
lemma, Hess g(Gm ) acts as scalars λstd (m) on vstd and λhook (m) on vhook , each decomposing as
P 2
2 ).
T1 (A)/∥A∥2F + T2 (A)/∥A∥2F with T1 (A) = 12 Wrc
(DA W )2rc and T2 (A) = 4 Tr(M DA

11


Direct counting over the Johnson-J(m, 2) classes of W gives the three distinct entries
4 +32(m−2)
of M = W ◦3 W : diagonal α = a4 + 2(m − 2)b4 = (m−4) m
, one shared index β =
4
2(m−2)(m−4)(m−6)
2
2
4
−ab(a + b ) + (m − 4)b = −
, and disjoint pairs γ = 0 (the four bridging pairs
m4
4
2 ) = −(m − 2)∥A∥2 for every
cancel in ±b signs), so M = (α − 2β)I + mβ Pstd . Because Tr(DA
F
A ∈ so(m):
• For Astd = (e1 − e2 )1T − 1(e1 − e2 )T (∥Astd ∥2F = 4m), DAstd maps vstd into vhook with

T2
m−4
m−2
2 , giving
2
∥A
∥
β
Tr(Pstd DA
)
=
−
=
−4(m
−
2)
α
+
= − 16(m−2)
2
std
F
2
2
m2
std
∥A ∥
std F

(using (m − 4)4 − (m − 4)2 (m − 6)(m − 2) + 32(m − 2) = 4m2 ). Meanwhile, DAstd W has
exactly 4(m − 2)2 entries with (|W |, |DA W |) = (b, 1) and 2(m − 2) with (a, 2), yielding
2 −6m+12)
T1
3
= m
[4(m − 2)2 b2 + 8(m − 2)a2 ] = 24(m−2)(m
. Adding T1 + T2 gives the
m3
∥A ∥2
std F

cubic-numerator law (21).
• For Ahook = (e1 ∧ e2 ) + (e2 ∧ e3 ) + (e3 ∧ e1 ) (∥Ahook ∥2F = 6), Ahook 1 = 0 implies DAhook
2
preserves vstd acting as Ahook |1⊥ , so Tr(Pstd DA
) = Tr(A2hook ) = −∥Ahook ∥2F , giving
hook
T2
∥Ahook ∥2F

3

2

+68m−96)
= −4 (m − 2)α − (m − 4)β = − 4(m−2)(m −14m
. Meanwhile, DAhook W
m3


has exactly 6 entries with (|W |, |DA W |) = (b, |a−b|), 12(m−3) with (b, b), and 6(m−3) with


2
48
2
2 = 48(m −6m+12) .
(b, |a + b|), yielding ∥A T1 ∥2 = m
4 (m − 6) + 8(m − 3) + (m − 3)(m − 2)
m3
hook F

Adding T1 + T2 gives the quartic-numerator law (22).
Since 3(3m2 − 20m + 36) = (3m − 10)2 + 8 > 0, λstd (m) > 0 for all m ≥ 3. For λhook (m),
P (m) := (m−4)4 −12(m−4)√2 −16 = ((m−4)2 −6)2 −52 is strictly negative for m ∈ {3, 4, 5, 6, 7}
(where (m − 4)2 ≤ 9 < 6 + 2 13) and strictly positive for all m ≥ 8, since setting
√ s := m − 8 ≥ 0
4
3
2
e
gives P (m) = s + 16s + 84s + 160s + 48 > 0. Finally, for C6 = D1 C6 / 5, exact rational
evaluation of the 15 × 15 matrix HC6 ∈ Q15×15 confirms g ′ (0) = 0 and the exact minimal
232
64
1968
2
polynomial (HC6 + 625
I)(HC6 − 184
125 I)(HC6 − 125 I) = 0 with Tr(HC6 ) = 125 and Tr(HC6 ) =
64 2
232 2
2
5(− 625
) + 6( 184
125 ) + 4( 125 ) , uniquely fixing multiplicities (5, 6, 4).
(d) Pair the six basis bivectors of Λ2 (R4 ) into dual pairs (e1 ∧ e2 , e3 ∧ e4 ), (e1 ∧ e3 , −e2 ∧ e4 ),
(e1 ∧ e4 , e2 ∧ e3 ), and let U∗ be the orthogonal transformation mapping each dual pair (a, b) to
√1 (a + b) ∈ Λ2 and √1 (a − b) ∈ Λ2 . Since SO(4) commutes with the Hodge star on Λ2 (R4 ),
+
−
2
2


L +RR RL −RR
U∗ Λ2 (Q)U∗T = RL ⊕ RR with RL , RR ∈ SO(3). Inverting U∗ gives Λ2 (Q) = 12 R
RL −RR RL +RR
(up to simultaneous
row and column signed
permutations on the dual pairs), so each (i, j)


1
contributes 16
2(aij + bij )4 + 2(aij − bij )4 = 14 (a4ij + 6a2ij b2ij + b4ij ), proving (23).

6

Formal Lean 4.36.0 and Zero-Float Exact Verification

All algebraic, spectral, combinatorial, and Hessian identities in this paper are archived in an
open-source MIT five-layer verification repository at https://github.com/lluiseriksson/
plucker-grassmannian-exterior-square-two-qubit-magic:
√
1. Layer 1 — AST-audited zero-float exact-Q and Q( d) verifier (verify_plucker_
grassmannian_magic.py): 16/16 passing checks (C01–C16) with 0 float, 0 complex, and
0 ast.Div AST nodes, verifying the Grassmannian SOS identity (C02), exact saturators
at m = 3, 4, 6 (C03), universal Λ2 (O(m)) and Ad(SU(4)) barriers (C04), Plücker 3-term
parity and Cauchy–Lagrange law (C05), cyclic tridiagonal inverses T S = I and SU(4)
ℓ1 gap (C06), Hadamard weighing laws H4 , H8 (C07), universal
Grover exterior formulas
√
m = 3, . . . , 8 (C08), Λ2 (G6 ) = W (15, 9)/3 (C09), Λ2 (C6 / 5) (C10), all four exact rational
Hessians
HH4 , HG5 , HG6 , HC6 (C11–C14), exact Hodge SO(4) reduction (C15), and exact
√
Q( 2) evaluation of Λ2 (O7⋆ ) (C16).
12


Figure 2: (a) Exact (∥RU ∥44 , ∥RU ∥1 ) phase diagram on Ad(SU(4)) = Λ2 (SO(6)) showing 1,200
Haar-random two-qubit gates, our unconditional Plücker barriers (∥RU ∥44 ≥ 45 and ∥RU ∥1 ≤
√
⋆ ( 57 , 57), the strictly rigid ℓ4 30 + 15 3), the forbidden SO(15) Hadamard-core point O15
50
√
5
extremizer Λ2 (G6 ) = W (15, 9)/3 ( 3 , 45), the Morse-index-5 saddle Λ2 (C6 / 5) ( 219
125 , 51), and the
numerical SU(4) ℓ1 -peak (1.855, 52.047). (b) Complete ℓ4 hierarchy inversion from SO(6) to
Ad(SU(4)).
2. Layer 2 — Standalone zero-import Lean 4.36.0 (lean/PluckerGrassmannian
Magic.lean): 34 constructive theorems compiled under -DwarningAsError=true and
audited via #print axioms, confirming 0 sorryAx and 0 Classical.choice across the
homogenized SOS certificate and unique root (t01–t06), Plücker parity, Cauchy–Lagrange,
and SU(4) barriers (t07–t13), Hadamard weighing, Grover exterior expansion, hierarchy
inversion, and O7⋆ bounds (t14–t22), and all Hessian spectra, Hodge identity, two-qubit
magic ordering, and the universal Sm -Schur Morse phase transition at m = 7 → 8
(t23–t34).
3. Layer 3 — Adversarial pytest suite (tests/test_adversarial.py): 33 independent
tests verifying random Grassmannians up to m = 16, cyclic tridiagonal inverses up to
m = 12, repeated-angle spectral drops, Haar Λ2 (O(m)) ensembles, explicit SU(4) gate
e 6 ), finite-difference Riemannian Hessians on so(3)–so(8) (confirming the
U15,9 ↔ Λ2 (G
universal Schur phase transition and Ce6 Morse-index-5 saddle), Hodge reduction on
random SO(4) matrices, and complete 6-decimal Table 1 verification.
4. Layer 4 — Reproducible 300-DPI STIX figures (scripts/generate_figures.py):
Deterministic generation of Figures 1–3.
5. Layer 5 — Typesetting and integrity build (paper/main.tex, MANIFEST.json):
Four-pass pdflatex+bibtex verified with zero warnings and zero overfull boxes.

7

Open Problems for the Research Community

Open Problem 7.1 (Closing the two-qubit gate-magic gap 54 → 53 on Ad(SU(4)) = Λ2 (SO(6))).
Theorem 4.2(c) proves ∥RU ∥44 ≥ 45 for every U ∈ SU(4) by summing the columnwise Grass3
1
mannian floor 36
= 12
independently over all 15 columns, whereas 40 BFGS restarts on SO(6)
[10]

[5]

and Theorem 5.1(c) certify Λ2 (G6 ) = W (15, 9)/3 (∥R∥44 = 53 , Hessian { 89 , 32
} > 0) as the
9
apparent global minimum. Because the 15 columns q (k) ∧ q (l) cannot simultaneously achieve
(k)
(l)
|qj |2 + |qj |2 = 13 without forcing Q to be flat (which is obstructed by 6 ̸≡ 0 (mod 4)), can
13


Figure 3: (a) Exact rational Riemannian Hessian spectra of g(Q) = ∥Λ2 (Q)∥44 on so(4), so(5), and
so(6), highlighting the strict positivity
of H4 /2, G5 , and G6 7→ W (15, 9)/3 versus the five negative
√
64
unstable modes (− 625 ) of C6 / 5. (b) Exact two-qubit stabilizer Rényi gate-magic hierarchy
below the 3-bit Cauchy–Schwarz ceiling, highlighting our unconditional log2 (64/9) ≈ 2.8301-bit
Plücker barrier.
coupled inter-column Plücker or Ehlich–Wojtas constraints close the gap from 54 to 53 (proving
maxU ∈SU(4) M2 (U ) = log2 6)?
Open Problem 7.2 (Unconditional Hodge–Birkhoff closure of minQ∈SO(4) ∥Λ2 (Q)∥44 = 32 ). In
Theorem 5.1(d), the Hodge splitting
reduces minQ∈SO(4) ∥Λ2 (Q)∥44 to minRL ,RR ∈SO(3) 14 ∥RL ∥44 +

P
2
2
4
∥RR ∥4 + 6 i,j (RL )ij (RR )ij . While relaxing SO(3) to the Birkhoff polytope B3 allows the
non-orthostochastic minimum 98 (A = 12 (P1 + P2 ), B = P3 ), the 6-cycle orthostochasticity
obstruction forbids A from being realized by RL ∈ SO(3). Prove unconditionally that the
minimum over SO(3) × SO(3) equals 32 .
Open Problem 7.3 (Exact maxU ∈SU(4) ∥RU ∥1 and higher-qubit Λk (O(m)) non-Hadamard
floors). Our numerical search on SO(6) finds maxU ∈SU(4) ∥RU ∥1 ≈ 52.046987 (strictly above
√
√
51 = ∥Λ2 (C6 / 5)∥1 and below our analytical ceiling 30 + 15 3 ≈ 55.980762). Identify the
exact algebraic extremizer achieving maxSO(6) ∥Λ2 (Q)∥1 , and determine the exact Grassmannian
ℓ4 minimum minP ∈Gr(k,Rm ) ∥u1 ∧ · · · ∧ uk ∥44 for general exterior powers k ≥ 3 (generalizing
Theorem 2.1’s exact law m32 at k = 2).

References
[1] Lluis Eriksson. Hadamard-parity obstructions, exact quaternionic SO(3) ceilings, combinatorial weighing-matrix gates, and Weingarten laws for unitary stabilizer magic. AIRR Preprint
ARR-2026-5S6KZQGD5183JVJ5, 2026.
[2] Lluis Eriksson. SU(4)/{±I} ∼
= SO(6) three-tier ℓ4 -Hadamard obstructions, all-n Clifford Schur–Weyl two-mode decay, and Gowers-U 3 diagonal no-go. AIRR Preprint
ARR-2026-5SAHXW64Q899ETTD, 2026.
[3] Lluis Eriksson. Universal Barba–Ehlich–Wojtas orthogonal ℓ1 ceilings, Pinching–Hermite
nuclear duality, Hadamard-core polar laws, and the N = 6 ℓ1 -vs.-ℓ4 bifurcation on O(N ).
AIRR Preprint ARR-2026-5910YBHXBC9T1S2J, 2026.
[4] William Fulton and Joe Harris. Representation Theory: A First Course, volume 129 of
Graduate Texts in Mathematics. Springer-Verlag, New York, 1991.
14


[5] Jacques Hadamard. Résolution d’une question relative aux déterminants. Bulletin des
Sciences Mathématiques, 17:240–246, 1893.
[6] K. J. Horadam. Hadamard Matrices and Their Applications. Princeton University Press,
Princeton, NJ, 2007.
[7] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.
[8] Lorenzo Leone, Salvatore F. E. Oliviero, and Alioscia Hamma. Stabilizer Rényi entropy.
Physical Review Letters, 128(5):050402, 2022.

15
